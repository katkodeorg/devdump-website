# Atomics and compare-and-swap (CAS)

Why counter++ loses updates across threads, how fetch_add and compare-and-swap make updates indivisible, how CPUs implement them, which types can be atomic, and what contention costs.

Concurrency and memory · Core · 7 lessons · about 90 minutes · https://devdump.katkode.com/courses/atomics-cas

Why it matters: Atomics exist because threads share memory.

Prerequisites: [Processes, threads and the real cost of a context switch](https://devdump.katkode.com/courses/processes-threads-context-switches.md)

## What you will learn

- Explain why a non-atomic counter++ loses updates and why a data race is undefined behavior in C++ and Rust
- Use fetch_add and other fetch-and-modify operations and predict the value they return
- Write a compare-and-swap retry loop and trace it when another thread interferes
- Choose between weak and strong compare-exchange from how LOCK CMPXCHG and LL/SC work
- Estimate the cost of contended atomics and prefer a single fetch_add over a CAS loop when possible
- Decide whether std::atomic<T> is lock-free from its size, alignment and target, and spot torn, misaligned or split-lock accesses
- Write CAS-loop updates such as saturating add, max and float add, and measure shared versus sharded counters under contention

## Lesson 1: Why counter++ from two threads loses updates

Threads of one process share the same memory (you saw this in the threads course). That is what makes them useful, and also what makes them dangerous: two threads can update the same variable at the same moment.

Take the simplest shared update there is, `counter++`. It looks like one step, but the CPU does three: **read** the value from memory into a register, **add** 1 in the register, and **write** the register back. This is called a *read-modify-write*. If another thread writes between your read and your write, your write overwrites its update.

```
// Rust source:  *x += 10;   (x: &mut i32)

// x86-64
add dword ptr [rdi], 10

// ARM64
ldr w8, [x0]        // read
add w8, w8, #10     // modify (in a register)
str w8, [x0]        // write
```
*Compiler output shown in Rust Atomics and Locks, a book by Mara Bos, ch. 7. On ARM64 the three steps are visible. The single x86 add is still split into a load and a store inside the core, so it is not atomic across cores either.*

**Animation: Two threads run counter++ once each**
1. counter starts at 0. Thread A reads it into a register.
2. Before A writes back, thread B also reads counter. It still sees 0, because A's new value exists only in A's register.
3. A writes 1. So far so good: memory holds 1.
4. B writes the 1 it computed from its stale read. Two increments ran, counter is 1: A's update is lost. No error, no crash, just a wrong number.
5. With an atomic increment, each read-modify-write is one indivisible step. Whatever the order, the second one sees the first one's result and counter ends at 2.

How often does this go wrong? We can count. Model each increment as two steps that touch memory, a read and a write (the add happens in a register). If thread A and thread B each run $n$ such steps, the number of ways to interleave them is a binomial coefficient, because a schedule is just a choice of which of the $2n$ slots belong to A.

$$
\#\text{schedules} = \binom{2n}{n}:\quad \binom{4}{2}=6,\;\; \binom{8}{4}=70,\;\; \binom{12}{6}=924
$$
*One, two and three increments per thread (n = 2, 4, 6 memory steps). A script ran every schedule and recorded the final counter.*

**Predict:** Two threads each run counter++ three times, non-atomically, starting from 0. The right answer is 6. What is the smallest final value some schedule can produce?

*Answer:* **2**, not 3. One schedule (found by enumerating all 924): A and B both read 0. A writes 1, then reads 1 and writes 2. B now writes its stale 1, erasing A's two increments. A reads 1 for its last increment. B runs its other two increments cleanly up to 3. Finally A writes 2 from its old read, erasing all of B's work. A thread that holds a stale value can overwrite any amount of progress.

**Animation: Final counter over every schedule (two threads, non-atomic)**
1. One increment each: 6 schedules. Only the 2 schedules where one thread finishes before the other starts give the right answer, 2.
2. Two increments each: 70 schedules. Only 6 of them reach 4. Note these are counts of schedules, not probabilities; real timing makes some far likelier than others.
3. Three increments each: 924 schedules, and only 20 reach the correct 6. Some schedules end at 2, as in the predict above. More increments make a correct result rarer.

The C++ standard gives this situation a name. Two accesses **conflict** if they touch the same memory location and at least one modifies it. A program has a **data race** if two conflicting actions in different threads are not both atomic and neither *happens before* the other (no synchronization orders them). A data race is **undefined behavior**: not merely a wrong count, but a program the compiler may transform in any way, because it was allowed to assume no other thread touches that variable.

Rust adopts the same rule (its atomics follow the C++20 model), and makes data races impossible without `unsafe` code.

> **warn:** `volatile` does not fix this. In C and C++ it stops the compiler from removing volatile accesses or reordering them against each other within one thread, which suits signal handlers and memory-mapped I/O, but cppreference states it is not suitable for communication between threads. A volatile `counter++` is still a separate read and write. Java's `volatile` is different: it makes each read and write visible to other threads, but a volatile `count++` still loses updates, so Java code uses `AtomicInteger`.

> **key:** The bug is the gap between the read and the write. Any fix must make the whole read-modify-write indivisible, either with a lock around it or with an atomic operation.

**Quiz:** Two threads each run a plain (non-atomic) `counter++` once on a shared counter that starts at 0. Which statement is right?
A. The result is always 2, because each increment is one machine instruction on x86
B. In practice the result is 1 or 2, and in C or C++ the program has undefined behavior
C. The result is always 1, because both threads read 0
D. It is safe as long as the counter is declared volatile

*Answer:* B. In practice the result is 1 or 2, and in C or C++ the program has undefined behavior. Depending on the schedule, both reads can happen before either write (result 1) or not (result 2). Being one x86 instruction does not help: the core still loads and stores separately. And since the accesses conflict without synchronization, the C++ standard calls this a data race, which is undefined behavior. volatile does not make it atomic.

## Lesson 2: Atomic operations: indivisible load, store and fetch_add

An **atomic** operation is indivisible: every other thread sees it either not started or fully done, never half-way. Conflicting atomic accesses are not a data race, so they are well defined.

C++ provides `std::atomic<T>`; Rust provides types such as `AtomicU32`, `AtomicUsize` and `AtomicBool` in `std::sync::atomic`; Java has `AtomicInteger` and `AtomicLong`, Go the `sync/atomic` package, and C11 `<stdatomic.h>`. All expose the same three families: plain **load** and **store**, **fetch-and-modify** operations, and **compare-and-exchange** (next lesson).

A fetch-and-modify operation changes the variable and returns (fetches) the value it had **before**, all as one atomic step. Rust's list: `fetch_add`, `fetch_sub`, `fetch_and`, `fetch_or`, `fetch_xor`, `fetch_nand`, `fetch_max`, `fetch_min`, plus `swap`, which stores a new value and returns the old one. C++ has `fetch_add`, `fetch_sub`, `fetch_and`, `fetch_or`, `fetch_xor` and `exchange` (C++26 adds `fetch_max` and `fetch_min`), and its `++` and `+=` on an atomic are atomic too.

```
use std::sync::atomic::{AtomicI32, Ordering::Relaxed};

let a = AtomicI32::new(100);
let b = a.fetch_add(23, Relaxed); // returns the OLD value
let c = a.load(Relaxed);

assert_eq!(b, 100);
assert_eq!(c, 123);
```
*From Rust Atomics and Locks, ch. 2. Note the method takes &self: atomics are modified through a shared reference.*

> **tip:** Every Rust atomic operation takes an `Ordering` argument (C++: `std::memory_order`, default `seq_cst`, short for sequentially consistent: every such operation appears in one single order that all threads agree on). This course uses `Relaxed`, which still guarantees that operations on **one** atomic variable are indivisible and consistent, but promises nothing about the order of operations on **different** variables. That is enough for counters and IDs; an atomic that publishes other data (a pointer, a ready flag, a lock) needs `Acquire` and `Release`. Ordering gets its own course next.

Because the returned value is the one *before* your add, `fetch_add` hands each caller a distinct number. That makes a unique ID allocator a one-liner. Below, four threads call it in an order chosen by the scheduler.

```
fn allocate_new_id() -> u32 {
    static NEXT_ID: AtomicU32 = AtomicU32::new(0);
    NEXT_ID.fetch_add(1, Relaxed)
}
```

**Animation: Four threads call allocate_new_id()**
1. NEXT_ID starts at 0. No thread has an ID yet.
2. T2 happens to run first. Its fetch_add reads 0, writes 1, and returns 0, all in one indivisible step.
3. T0 runs next and gets 1. It cannot see the 0 again: T2's update is already part of the value it reads.
4. T3 gets 2 and T1 gets 3. The order depends on scheduling, but the IDs are always 0, 1, 2, 3 with no duplicates and NEXT_ID ends at 4.

> **warn:** Need to wait until an atomic changes? Do not spin on `load` forever. C++20 adds `wait(old)`, which blocks while the value still equals old (it may wake spuriously inside but only returns once the value differs), plus `notify_one` and `notify_all`. Rust's standard atomics have no wait method; the `atomic-wait` crate offers wait and wake on an `AtomicU32` for Linux, FreeBSD, Windows and macOS. Implementations of both typically use futex-style kernel waits, which mutex-spinlock-futex teaches.

Two details matter in practice. First, `fetch_add` and `fetch_sub` **wrap around** on overflow. A `u32` counter wraps after $2^{32} = 4{,}294{,}967{,}296$ calls and hands out 0 again, which a fast machine can reach in seconds. Second, several atomics updated one after another are **not** one atomic update: a reader can see the new item count with the old total time, for example. If several values must change together, use a lock or pack them into one atomic.

```
// This version is problematic.
fn allocate_new_id() -> u32 {
    static NEXT_ID: AtomicU32 = AtomicU32::new(0);
    let id = NEXT_ID.fetch_add(1, Relaxed);
    assert!(id < 1000, "too many IDs!");
    id
}
```
*From Rust Atomics and Locks, ch. 2.*

**Quiz:** The allocator above panics once id reaches 1000. Why is it still wrong if callers keep calling it after the panic (say, other threads)?
A. The assert itself is not atomic, so two threads can both pass it with id 999
B. fetch_add already incremented NEXT_ID before the check, so each later call keeps incrementing it and it eventually wraps back to 0
C. Relaxed ordering lets a thread read an old NEXT_ID and return a duplicate
D. Panicking inside a static initializer poisons NEXT_ID

*Answer:* B. fetch_add already incremented NEXT_ID before the check, so each later call keeps incrementing it and it eventually wraps back to 0. The check happens after the increment has been committed. Every failing call still bumps NEXT_ID, so after about four billion more calls it wraps to 0 and duplicates appear. Relaxed does not allow duplicates: all fetch_adds on one variable are totally ordered. Fixing this properly needs an operation that can decide not to write, which is what compare-and-swap gives you.

**Quiz:** Four threads each add their item count to `done` and their elapsed time to `total_us`, both with fetch_add. A monitor thread loads both and prints total_us / done. What can it observe?
A. Always an exact average, because both variables are atomic
B. A torn value in done, half old and half new
C. A crash, because reading two atomics in a row is a data race
D. A briefly inaccurate average, since the two updates are separate atomic operations

*Answer:* D. A briefly inaccurate average, since the two updates are separate atomic operations. Each variable is updated atomically, so neither is torn and there is no data race. But nothing makes the pair change together: the monitor can load done after a thread bumped it and total_us before that thread added its time. Mara Bos uses exactly this example; if it matters, put both numbers behind one mutex.

## Lesson 3: Compare-and-swap: write only if nothing changed, else retry

Fetch-and-modify covers add, or, max and a few more. What about "increment, but not past 1000", or "multiply by 2"? For arbitrary updates you need **compare-and-swap** (CAS), which C++ and Rust call *compare-exchange*.

CAS takes an **expected** value and a **new** value. Atomically, it reads the variable; if it equals expected it writes new and reports success; otherwise it writes nothing and reports failure. Either way it tells you the value it actually found. In Rust the answer comes back as a `Result`: `Ok(old)` on success, or `Err(current)` on failure, where current is the value CAS found instead of expected.

```
// What compare_exchange does, as ONE indivisible operation:
fn compare_exchange(&self, expected: u32, new: u32) -> Result<u32, u32> {
    let v = self.load();
    if v == expected {
        self.store(new);
        Ok(v)      // success: v is the old value (== expected)
    } else {
        Err(v)     // failure: nothing written, here is what was there
    }
}
```
*Simplified from Rust Atomics and Locks, ch. 2 (memory orderings omitted). The real one is a single atomic operation.*

The standard way to use it is the **CAS retry loop**: load the current value, compute the new value from it as if you were alone, then CAS it in. If CAS fails, some other thread changed the variable in between; CAS hands you the value it saw, so you recompute from that and try again. Step through it while thread B interferes:

**Animation: Thread A increments with a CAS loop while B also increments**
1. Thread A loads a and sees 5.
2. A computes new = 6 in a register. Nothing is published yet.
3. Meanwhile thread B increments a from 5 to 6. A's computation is now based on a stale value.
4. A's CAS expects 5 but finds 6, so it writes nothing and returns Err(6). This is exactly where plain counter++ would have overwritten B's work.
5. A loops, recomputing from the value CAS gave it: new = 7.
6. This time a still holds 6, so the CAS succeeds and a becomes 7. Both increments counted.

**Animation: The same race as messages to the memory word**
1. Both threads load a and see 5.
2. B's CAS(5, 6) wins: a held 5, so it now holds 6.
3. A's CAS(5, 6) fails because a is no longer 5. The failure carries the current value, so A does not need another load.
4. A retries with CAS(6, 7) and succeeds. Every failure of a strong CAS means some other thread's write landed, so the system as a whole always makes progress.

**Predict:** Earlier, two threads doing 2 non-atomic increments each reached the right answer in only 6 of 70 schedules. Now both use the CAS loop above (load once, then CAS until success). In how many schedules does the counter end at 4?

*Answer:* **All of them.** A script that explores every interleaving of the loads and CAS attempts finds 126 distinct executions (more than 70, because failed CAS attempts add retry steps), and every one ends at 4. A thread can only publish a value computed from what is currently in memory.

The loop works for any pure function of the old value, so CAS can implement every other atomic operation. Here is the ID allocator from the last lesson, now checking **before** it writes, so it can never pass the limit:

```
fn allocate_new_id() -> u32 {
    static NEXT_ID: AtomicU32 = AtomicU32::new(0);
    let mut id = NEXT_ID.load(Relaxed);
    loop {
        assert!(id < 1000, "too many IDs!");
        match NEXT_ID.compare_exchange_weak(id, id + 1, Relaxed, Relaxed) {
            Ok(_) => return id,
            Err(v) => id = v,
        }
    }
}
```
*From Rust Atomics and Locks, ch. 2. Rust also packages this loop as a helper method (fetch_update, renamed try_update in recent releases) that takes a closure.*

In C++ the call looks different but does the same thing. `compare_exchange_strong(expected, desired)` returns a `bool`, and on failure it **overwrites your `expected` variable** with the value it found, so the loop body can be empty. The comparison is bitwise, like memcmp, not via `operator==`. Lesson 5 shows what bitwise means for floating-point values and struct padding.

```
#include <atomic>
std::atomic<int> counter{0};

void increment() {
    int expected = counter.load();
    // On failure, expected is overwritten with the current value.
    while (!counter.compare_exchange_weak(expected, expected + 1)) {
    }
}
```
*C++ version of the retry loop. With no ordering argument, both operations default to memory_order_seq_cst.*

> **key:** CAS turns "read, compute, write" into "read, compute, write *only if what I read is still there*". The retry loop is the general recipe: load, compute from the loaded value, CAS, and on failure recompute from the value CAS returned.

> **warn:** CAS compares values, not history. If the value goes from A to B and back to A between your load and your CAS, the CAS succeeds as if nothing happened. For a counter that is harmless. For pointers in lock-free data structures (structures built from atomics instead of locks) it can be a real bug, the **ABA problem**, which has its own course later.

Two progress guarantees name what a CAS loop promises. An algorithm is *lock-free* if, however threads are scheduled, some thread always finishes its operation in a finite number of steps. It is *wait-free* if every thread finishes in a finite number of its own steps, so no thread can starve.

The CAS loop is lock-free but not wait-free. A failed CAS means another thread's CAS succeeded, so the system advanced, but nothing stops the same rival from winning every round:

```
round 1: A and B load 5; B's CAS(5, 6) wins, A's fails
round 2: A and B load 6; B's CAS(6, 7) wins, A's fails ...
```

Herlihy (1991) ranked primitives by *consensus number*, how many threads can use one to agree on a single value without waiting, and showed that CAS can build a wait-free version of any shared object. The wait-free-algorithms course proves that ranking and builds the construction.

**Quiz:** From cppreference: `std::atomic<int> ai = 3; int tst_val = 4, new_val = 5;` then `bool ok = ai.compare_exchange_strong(tst_val, new_val);`. What are ai, tst_val and ok afterwards?
A. ai = 5, tst_val = 4, ok = true
B. ai = 3, tst_val = 4, ok = false
C. ai = 3, tst_val = 3, ok = false
D. ai = 4, tst_val = 3, ok = false

*Answer:* C. ai = 3, tst_val = 3, ok = false. ai (3) differs from tst_val (4), so nothing is stored and the call returns false. On failure the C++ API copies the value it found into the expected argument, so tst_val becomes 3. Calling it again now succeeds: ai becomes 5 and ok is true.

**Quiz:** A teammate writes a CAS loop to double a shared value but calls `a.load()` again inside the loop and ignores the Err value. Is it correct?
A. Yes, it is correct; using the Err value only saves a redundant load
B. No: reloading reintroduces the lost-update race
C. No: a CAS loop must use the Err value or it can livelock forever
D. Yes, but only with SeqCst ordering

*Answer:* A. Yes, it is correct; using the Err value only saves a redundant load. Correctness comes from the CAS: it only writes if the variable still equals the expected value you computed from. Where that expected value came from (a fresh load or the Err payload) does not matter. Using the returned value just avoids an extra memory access.

## Lesson 4: Inside the CPU: LOCK CMPXCHG, LL/SC, and weak versus strong

**x86.** Intel added a `lock` instruction prefix (an extra byte placed in front of an instruction) that makes certain read-modify-write instructions atomic. Intel's manual lists the instructions it may prefix, all with a memory destination: ADD, ADC, AND, BTC, BTR, BTS, CMPXCHG, CMPXCHG8B, CMPXCHG16B, DEC, INC, NEG, NOT, OR, SBB, SUB, XOR, XADD and XCHG. The less obvious names: ADC and SBB are add with carry and subtract with borrow, BTC, BTR and BTS are bit test and complement, reset or set, NEG negates, XADD is exchange and add, XCHG is exchange, and CMPXCHG is compare and exchange (the 8B and 16B forms work on 8 or 16 bytes). XCHG is always locked, prefix or not.

Early processors asserted a bus-wide LOCK# signal, a wire on the shared bus between processors and memory that kept every other processor off the bus for that instruction. Since the P6 family (the Intel design that began with the Pentium Pro in 1995), if the data is cached the processor only locks that cache line and relies on cache coherence to keep the operation atomic. A *cache line* is the block, typically 64 bytes (some ARM chips use 128), that caches load and store as a unit, and *cache coherence* is the hardware protocol that keeps every core's copy of a line in agreement, so only one core can be modifying a line at a time; lesson 6 shows what that costs.

`cmpxchg` is CAS in one instruction: it compares the accumulator register (EAX or RAX) with memory; if equal it stores the source register and sets the zero flag, otherwise it loads memory into the accumulator. `xadd` is fetch-and-add. When an operation has no matching instruction, such as `fetch_or` whose old value you use, the compiler emits a CAS loop:

```
; x.fetch_add(10, Relaxed), result used
    mov  eax, 10
    lock xadd dword ptr [rdi], eax   ; eax = old value

; x.fetch_or(10, Relaxed), result used
    mov  eax, dword ptr [rdi]
.L1:
    mov  ecx, eax
    or   ecx, 10
    lock cmpxchg dword ptr [rdi], ecx ; expected in eax, new in ecx
    jne  .L1                          ; ZF clear: failed, eax = current
```
*x86-64 output for Rust code, from Rust Atomics and Locks, ch. 7. A hand-written compare_exchange loop doing the same OR compiles to identical code on x86-64.*

**ARM64 and other RISC (reduced instruction set computer) designs** use a pair of instructions instead: **load-linked / store-conditional** (LL/SC). On ARM64 they are `ldxr` (load exclusive) and `stxr` (store exclusive). The load starts watching the address; the store only happens if nothing has written there since, and it reports success (0) or failure (1) in a register. That watch is called a *reservation*, and ARM calls the hardware that keeps it the exclusive monitor. Two rules keep the hardware simple: a core watches one address at a time, and the store may **fail even if nobody wrote the value** (a false negative), for instance because the hardware tracks a whole block of memory rather than one variable, or the reservation was lost. ARMv8.1 later added single instructions such as `cas` and `ldadd`.

**Animation: A strong compare_exchange(5, 6) on ARM64 (LL/SC)**
1. The new value 6 goes into register w8 (w registers are ARM64's 32-bit registers) once, outside the loop, to keep the watched window short.
2. ldxr reads 5 and starts watching the address (the exclusive monitor is armed).
3. 5 equals the expected value, so no branch to .L2.
4. Suppose the reservation is lost before the store, which LL/SC allows even when nobody wrote the value. stxr refuses to write and sets w9 = 1, even though the value is still 5: a spurious failure.
5. Strong CAS must not report a failure the value did not cause, so cbnz (compare and branch if nonzero) jumps back and the whole attempt restarts.
6. Second try: ldxr reads 5 again, the comparison passes, and stxr succeeds (w9 = 0). Memory now holds 6.
7. Success, return. compare_exchange_weak compiles to the same code without the retry branch: it would have returned the spurious failure to you instead of retrying.

That is why two CAS flavors exist. `compare_exchange_weak` **may fail spuriously**: it can report failure even when the value matched. That lets it map straight onto one LL/SC attempt. `compare_exchange` (C++: `compare_exchange_strong`) only fails if the value really differed, so on LL/SC machines it hides an inner retry loop.

On x86-64, and on ARM64 when the `cas` instruction is used, both compile to the same single instruction. GCC's builtin documentation adds that many targets only offer the strong variation and ignore the weak flag.

**Animation: What common atomic operations compile to**
1. fetch_add has a dedicated instruction on x86-64 (xadd) and on ARMv8.1 (ldadd). On ARMv8.0 it is a short LL/SC loop.
2. compare_exchange is one instruction on x86-64 (cmpxchg) and ARMv8.1 (cas); there weak and strong are identical. With LL/SC, strong adds a retry branch.
3. x86-64 has no instruction for a multi-bit fetch_or that returns the old value (single-bit cases can use lock bts), so the compiler writes a CAS loop for you. Rust's atomic types are lock-free, but not every operation is a single step.

> **tip:** Rule of thumb from the docs: use `compare_exchange_weak` inside a loop that retries anyway (a spurious failure just costs one more iteration), and `compare_exchange` (strong) for a single attempt whose failure you act on. When in doubt, GCC's manual says to use strong.

**Quiz:** get_key() lazily creates a random key: if KEY is 0, generate one and CAS it from 0 to the new key; if the CAS fails, use the key another thread stored. There is no loop. Which CAS should it use?
A. compare_exchange_weak, because it is faster on ARM
B. Either, since x86 and ARM compile them identically
C. compare_exchange (strong), because a spurious failure would make it return 0 as the key
D. Neither; it needs fetch_add

*Answer:* C. compare_exchange (strong), because a spurious failure would make it return 0 as the key. With weak, the CAS could fail even though KEY was still 0, and the Err would carry 0, which the function would return as the key. Strong only fails if another thread really installed a key. Weak is for loops where a spurious failure just means one more iteration. And on LL/SC targets (ARMv8.0) the two do compile differently.

**Quiz:** Rust's docs say atomic types are lock-free but not guaranteed wait-free. What does that mean for `x.fetch_or(mask, Relaxed)` with the result used, on x86-64?
A. It may take a hidden global mutex if the CPU lacks an instruction
B. It is always exactly one instruction, so it is wait-free
C. It may return a torn, half-updated value
D. It may run as a CAS loop, so under contention one call can take several attempts

*Answer:* D. It may run as a CAS loop, so under contention one call can take several attempts. Lock-free here means no thread ever waits on a hidden lock, the sense is_lock_free reports; the lock-free of lesson 3 is a progress guarantee for a whole algorithm. But x86-64 has no single instruction for fetch_or that returns the old value, so it compiles to a lock cmpxchg loop, and a thread can lose several rounds to others. The result is never torn: each attempt is atomic.

## Lesson 5: What can be atomic: size, alignment, lock-free checks, split locks

Suppose you write `std::atomic<Point3>` for a struct of three doubles. It compiles, and it is correct: C++ accepts `std::atomic<T>` for any trivially copyable `T` (a type that can be copied byte by byte). But no CPU has a 24-byte CAS instruction, so every operation on it calls a library routine that takes a lock. Nothing in the code tells you.

This lesson gives the rules for when an atomic really is a hardware atomic: its size, its alignment, and what happens when either is wrong.

```
#include <atomic>
#include <cstdint>
#include <cstdio>
struct P16 { int64_t a, b; };      // 16 bytes
struct P24 { int64_t a, b, c; };   // 24 bytes
int main() {
  std::printf("int64_t: %d\n", std::atomic<int64_t>::is_always_lock_free);
  std::printf("P16:     %d\n", std::atomic<P16>::is_always_lock_free);
  std::printf("P24:     %d\n", std::atomic<P24>::is_always_lock_free);
  std::printf("align of atomic<P16>: %zu\n", alignof(std::atomic<P16>));
}

// clang++ -std=c++20 -O2, run on arm64:
// int64_t: 1
// P16:     1
// P24:     0
// align of atomic<P16>: 16
```
*Run on arm64. P16 alone has 8-byte alignment; wrapping it in std::atomic raised that to 16, which the 16-byte instructions require (casp on arm64, CMPXCHG16B on x86-64).*

Two checks exist. `is_always_lock_free` (C++17) is a compile-time constant: true if the type is always lock-free, false if it is never or only sometimes lock-free. `is_lock_free()` is the run-time member function. cppreference explains how *sometimes* can happen: for example when only aligned accesses are naturally atomic, so a misaligned object of the same type must use a lock. Put a `static_assert(std::atomic<T>::is_always_lock_free)` next to any atomic whose speed you depend on. The only type the standard has always guaranteed to be lock-free is `std::atomic_flag` (C++20 adds two lock-free integer aliases, `std::atomic_signed_lock_free` and `std::atomic_unsigned_lock_free`).

Rust takes the other route. It has no generic atomic for arbitrary types, only fixed-width ones (`AtomicBool`, signed and unsigned integers from `AtomicI8` to `AtomicU64`, `AtomicUsize`, `AtomicPtr`), and its docs guarantee each is lock-free wherever it exists. A type a target cannot support is simply missing; `#[cfg(target_has_atomic = "64")]` tests for it.

**Animation: Is std::atomic<T> always lock-free? (clang, 1 = yes)**
1. Read from is_always_lock_free, compiled with clang for each target (compile only for x86-64). An 8-byte integer is lock-free everywhere: every 64-bit target has an 8-byte CAS.
2. 16 bytes depends on the CPU. arm64 has 16-byte pair instructions (casp, ldxp/stxp). Baseline -march=x86-64 cannot assume CMPXCHG16B, so the answer is no until -mcx16 (or x86-64-v2 and later) allows it. That is clang: GCC routes every 16-byte atomic through libatomic and reports false even then.
3. 24 bytes has no instruction anywhere. std::atomic still compiles and still works, but every operation calls a library routine that takes a lock.

Where is the hidden lock? clang sends oversized atomics to `__atomic_compare_exchange` and friends, which LLVM's compiler-rt (its low-level runtime support library) implements in `atomic.c`. Its comments describe the design: rather than one lock per object, it allocates an array of locks (1,024 by default) and hashes the object's address to pick one. So two unrelated big atomics can contend on the same lock, and since the table lives inside one process, such an atomic placed in memory shared between processes is not protected. cppreference notes the standard recommends, but does not require, that lock-free operations also be address-free, usable between processes through shared memory; a per-process lock table cannot be.

```
// compare_exchange_strong(e, d, memory_order_relaxed) on each type, clang -O2 -S

// arm64 (Apple default, ARMv8.1 atomics available)
cas64:   cas   x8, x2, [x0]                 // 8 bytes: one instruction
cas128:  casp  x4, x5, x2, x3, [x0]         // 16 bytes: register pair
cas192:  bl    ___atomic_compare_exchange   // 24 bytes: library, takes a lock

// x86-64 baseline (-march=x86-64), compile only
cas64:   lock cmpxchg qword ptr [rdi], rdx
cas128:  call ___atomic_compare_exchange_16

// x86-64 with -mcx16
cas128:  lock cmpxchg16b xmmword ptr [rdi]
```
*Real compiler output, trimmed to the atomic instruction. With -mcpu=generic (a plain ARMv8.0 core, no cas or casp) the 16-byte case becomes an ldxp/stxp loop instead of casp. -march=armv8-a alone changes nothing here, because the Apple target keeps the apple-m1 CPU.*

The 16-byte instructions are **double-width CAS**. Intel's `CMPXCHG16B` compares RDX:RAX with 16 bytes of memory and, if equal, stores RCX:RBX; the manual requires the operand to be 16-byte aligned. ARM's `casp` does the same with a pair of registers. Their main customer is a pointer plus a version tag swapped together, which the aba-problem course builds.

**Alignment** is the second rule. A value is *naturally aligned* when its address is a multiple of its size, which keeps it inside one cache line and inside one bus transfer. Atomic types enforce this for you: Rust documents that an atomic's alignment always equals its size, even on targets where the plain integer is less aligned, and `std::atomic<P16>` above got 16 although `P16` has 8. A plain `uint64_t` gets no such help, and on a 32-bit target it is not even one instruction:

```
// unsigned long long shared;  shared = v;     clang -O2, armv7a (32-bit ARM)
str    r1, [r2, #4]        // high half
str    r0, [r2]            // low half: a reader between them sees half old, half new

// _Atomic unsigned long long shared_at; atomic store of v
.LBB2_1:
ldrexd r4, r5, [r2]
strexd r3, r0, r1, [r2]    // one 8-byte exclusive store, retried until it succeeds
cmp    r3, #0
bne    .LBB2_1
```
*A torn 64-bit value without atomics, compiled with clang -target armv7a-linux-gnueabihf (compile only). The atomic version (a relaxed store) uses the 8-byte exclusive pair; seq_cst would add dmb barriers around it.*

**Animation: An 8-byte value at offset 124 straddles two cache lines**
1. The value occupies bytes 124 to 131. Its low 4 bytes are the last bytes of line L0 and its high 4 bytes are the first bytes of line L1.
2. The value is 0 in both halves. A writer thread now stores all ones.
3. Simplified: the two halves are updated separately. A reader between them gets one new half and one old half, a value nobody ever stored. On an ARM processor with 128-byte lines, the split also happens at 64-byte boundaries inside a line.
4. Both halves now hold the new value. The torn read already happened, and nothing reported it.
5. The fix is natural alignment: at offset 120 (a multiple of 8) the value sits inside L0 and is read and written as one piece.

**Predict:** On a 64-bit ARM processor, one thread flips a plain 8-byte value between 0 and all ones while another reads it 20 million times and counts reads that are neither. The value sits at offset 0, 4, 8, 12, 60 or 124 of a 128-byte-aligned buffer. Which offsets show torn reads?

*Answer:* Only **60 and 124**, the two where the value crosses a 64-byte boundary. Offsets 0, 4, 8 and 12 showed 0 torn reads in every run. Offset 124 showed 3.1 to 6.3 million torn reads per 20 million across five runs; offset 60 19.0 to 19.8 million in three. Arm only promises an untorn plain access if it is aligned or, with FEAT_LSE2 (an Armv8.4 feature this processor has), fits in one 16-byte aligned block: 4 qualifies, 12 (bytes 12 to 19) does not and just happened not to tear. The tears sit at 64-byte boundaries although sysctl reports 128-byte lines; the false-sharing course finds the same 64-byte boundary for atomics. Rely on natural alignment, not on one chip.

```
static _Alignas(128) unsigned char buf[256];
static volatile uint64_t *p;     // points at buf + offset
static volatile int stop;

static void *writer(void *a) {
  while (!stop) { *p = 0; *p = ~0ull; }
  return 0;
}
// main: p = (volatile uint64_t *)(buf + offset); start writer; then
//   for 20,000,000 reads: v = *p; if (v != 0 && v != ~0ull) torn++;

// offset   0: 0 torn reads out of 20000000
// offset  12: 0 torn reads out of 20000000
// offset  60: 19778872 torn reads out of 20000000
// offset 124: 4535576 torn reads out of 20000000
```
*The experiment behind the predict, a deliberate data race in C (clang -O2, arm64). Only real output is shown; volatile stops the compiler from merging the accesses, nothing more.*

x86 handles a LOCK-prefixed instruction whose operand crosses two cache lines, but at a price. The Linux kernel's documentation calls this a **split lock**: because the operation must be atomic across two lines, the system locks the bus, which is typically thousands of cycles slower than an atomic within one line and disrupts every other core. Newer CPUs can trap on it (an alignment-check exception, starting with Intel's Tremont Atom cores), and the kernel's `split_lock_detect` parameter picks the response: `warn` (the default) warns once per task and slows the offender, `fatal` sends it SIGBUS (the bus-error signal, which kills the process by default), `ratelimit:N` caps bus locks per second.

```
#include <stdint.h>
struct __attribute__((packed)) Rec { uint8_t tag; uint64_t hits; };  // hits at offset 1
uint64_t bump(struct Rec *r) {
  return __atomic_fetch_add(&r->hits, 1, __ATOMIC_RELAXED);
}

// clang -O2:
// warning: misaligned atomic operation may incur significant performance
//   penalty; the expected alignment (8 bytes) exceeds the actual alignment
//   (1 bytes) [-Watomic-alignment]
// arm64 and x86-64 both emit a CAS loop around a call to
//   ___atomic_compare_exchange instead of ldadd or lock xadd
```
*How a misaligned atomic usually sneaks in: a packed struct. clang cannot prove alignment, so it falls back to the locked library path; GCC emits the LOCK instruction anyway, a real split lock whenever the field crosses a line.*

Sometimes the data already exists as a plain variable and only some phases of the program share it. C++20's `std::atomic_ref<T>` wraps a reference: while any `atomic_ref` to an object exists, the object counts as atomic and must be accessed only through `atomic_ref`s, and it must meet `atomic_ref<T>::required_alignment`. Rust's `AtomicU64::from_ptr` (unsafe) does the same from a raw pointer; its safety rules say the pointer must be aligned to `align_of::<AtomicU64>()`, which can be larger than `u64`'s, and you must not mix conflicting atomic and non-atomic accesses, or atomic accesses of different sizes, without synchronization. In C, `_Atomic` declares an atomic type and GCC's `__atomic` builtins work directly on plain integers and pointers of 1, 2, 4 or 8 bytes (16 with `__int128`).

```
int hist[16];                             // plain ints

void count(int bucket) {
  std::atomic_ref<int> h(hist[bucket]);   // atomic while h exists
  h.fetch_add(1, std::memory_order_relaxed);
}
// 4 threads x 100,000 calls to count(i % 16), then join and read hist plainly:
// hist[0] = 25000, total = 400000   (also clean under -fsanitize=thread)
```
*atomic_ref on a plain array, built with clang++ -std=c++20 and run here. After every thread has joined, plain reads are safe again.*

The last rule: CAS compares **bits**, not values. For floats that matters twice. `-0.0 == 0.0` is true, but their bit patterns differ, so a CAS expecting `0.0` fails on `-0.0`. And a NaN is never `==` to itself, but a CAS whose expected value has the same bits succeeds. For structs, padding bytes used to take part in the comparison, so a CAS could fail on two structs that were equal field by field because their padding bytes differed; paper P0528 (adopted in C++20) made compare-exchange ignore padding bits that are never part of the value.

```
std::atomic<double> x{-0.0};
double expected = 0.0;
bool ok = x.compare_exchange_strong(expected, 1.0);
// -0.0 == 0.0 is 1; CAS(expect 0.0) ok=0, expected now -0

double nan = std::nan("");
std::atomic<double> y{nan};
double e2 = nan;
bool ok2 = y.compare_exchange_strong(e2, 2.0);
// nan == nan is 0; CAS(expect same nan) ok=1, y now 2
```
*Real output from clang++ -std=c++20. The CAS disagrees with == in both directions.*

> **key:** `std::atomic<T>` always compiles, but only types of a size the CPU can swap in one instruction (typically up to 8 bytes, 16 with double-width CAS), naturally aligned, are hardware atomics. Check with `static_assert(std::atomic<T>::is_always_lock_free)`, keep atomics aligned (avoid packed structs), and remember the comparison is bitwise.

**Quiz:** Compiled with clang for plain `-march=x86-64` (no `-mcx16`), what is `std::atomic<Pair>::is_always_lock_free` for `struct Pair { int64_t a, b; }`?
A. true, because 16 bytes fits in one SSE register
B. true, because every std::atomic is lock-free by definition
C. false: without CMPXCHG16B the compiler calls a library routine, which may take a lock
D. It does not compile, since std::atomic needs an integer type

*Answer:* C. false: without CMPXCHG16B the compiler calls a library routine, which may take a lock. The baseline x86-64 target cannot assume CMPXCHG16B, so clang emits a call to __atomic_compare_exchange_16 and reports false. With -mcx16 it emits lock cmpxchg16b and reports true (GCC still reports false and calls libatomic). std::atomic accepts any trivially copyable type, and SSE loads are not a 16-byte compare-and-swap.

**Quiz:** A packed struct `Rec { uint8_t tag; uint64_t hits; }` is updated with `__atomic_fetch_add(&r->hits, 1, ...)` by many threads. What is the problem?
A. Nothing; the __atomic builtins work at any address with the same speed
B. hits sits at offset 1, so it is misaligned: clang warns and calls a locked library routine, and an x86 LOCK instruction on it could be a split lock
C. The atomic add also overwrites the tag byte next to it
D. It is a data race, because tag is not atomic

*Answer:* B. hits sits at offset 1, so it is misaligned: clang warns and calls a locked library routine, and an x86 LOCK instruction on it could be a split lock. Packing removed the padding that would have put hits at offset 8. A misaligned 8-byte value can cross a cache line; clang cannot prove it does not, so it falls back to __atomic_compare_exchange (a hashed lock), while GCC emits the LOCK instruction anyway. A LOCK instruction on such an operand would be a split lock. tag is a separate memory location, so it does not race with hits.

**Quiz:** `std::atomic<double> x` holds -0.0. A thread runs `double e = 0.0; x.compare_exchange_strong(e, 1.0);`. What happens?
A. It succeeds, because -0.0 == 0.0, and x becomes 1.0
B. It is undefined behavior to CAS a floating-point atomic
C. It retries forever, because the values are equal but the bits are not
D. It fails: the bits differ, so x stays -0.0 and e becomes -0.0

*Answer:* D. It fails: the bits differ, so x stays -0.0 and e becomes -0.0. compare_exchange compares bit patterns, and -0.0 has the sign bit set. So it fails like any other mismatch, copies the current bits into e, and returns false; a CAS loop would succeed on its next try with e = -0.0. Strong CAS does not loop on a real mismatch, and std::atomic<double> and its compare-exchange have been well defined since C++11 (C++20 only added fetch_add and fetch_sub).

## Lesson 6: What atomics cost: cache lines, contention and real uses

Atomics are not free, and the cost comes mostly from caches, not from the instruction. Recall from lesson 4: caches move memory in lines, and coherence lets many cores hold a clean copy of a line for reading but only one core at a time hold a copy it may write, which invalidates every other copy. An atomic read-modify-write must own the line for its duration, so when several cores hammer one atomic, the line bounces from core to core. The false-sharing course covers the MESI states (Modified, Exclusive, Shared, Invalid) behind this and prices each transfer.

Mara Bos measured this in *Rust Atomics and Locks*: one thread does a billion relaxed loads of an `AtomicU64` while a background thread touches the same variable. A background thread that only **loads** made no significant difference (about 300 ms either way on an older x86-64 machine). A background thread that **stores** made the loads about ten times slower, because every store steals the line.

**Animation: A billion loads, alone and with another core storing to the line**
1. Older x86-64 machine: about 300 ms alone, about 3 s while another core stores to the same variable. Approximate figures as reported by Mara Bos; yours will differ.
2. Newer chips suffer less but still visibly: an Apple M1 went from 350 to 500 ms, and a recent AMD processor from 250 to 650 ms.

**Predict:** Replace the background thread's store with a compare_exchange(10, 20) that never succeeds, because the variable is always 0. It never writes anything. Do the main thread's loads stay fast?

*Answer:* **No.** On most architectures a CAS claims exclusive access to the cache line whether or not the comparison succeeds, so a failing CAS slows other cores much like a store. Intel's manual even says that with LOCK CMPXCHG the destination receives a write cycle regardless of the comparison result (it writes back the old value on failure). This is why spin loops (loops that keep re-checking a value instead of sleeping) should **load** the value first and only attempt the CAS when it looks like it can succeed.

Contention also multiplies attempts. Consider a simplified model: $N$ threads each want to add 1 using a CAS loop, and they move in lockstep. In each round, all remaining threads load the same value and try to CAS; exactly one wins and the rest fail and retry. So the first round costs N attempts, the second N minus 1, and so on down to the last thread's single attempt, which sums to $N(N+1)/2$. Only N of those attempts win, so the other $N(N-1)/2$ are failures. With fetch_add, each thread needs exactly one operation.

$$
\text{CAS attempts} = N + (N-1) + \dots + 1 = \frac{N(N+1)}{2},\qquad \text{fetch\_add operations} = N
$$
*For N = 4: 10 attempts versus 4. For N = 8: 36 versus 8, of which 28 are failures that still grabbed the cache line.*

**Animation: Lockstep model: CAS attempts versus fetch_add operations**
1. With fetch_add every operation succeeds, so work grows linearly with the number of threads.
2. A CAS loop wastes the failed attempts, and they grow quadratically in this worst-case lockstep model: 136 attempts for 16 threads. Simplified: real threads are not in lockstep, so the waste is usually smaller, but the trend under heavy contention is real.

> **key:** Use the most specific operation that does the job. If a fetch_add, fetch_or or swap expresses your update, prefer it to a hand-written CAS loop: it never fails, and on ARM the compiler turns it into a tight instruction sequence, which (as of Mara Bos's tests) it does not do for a hand-written CAS loop.

When one counter is the bottleneck, stop sharing it. **Sharding** gives each thread or CPU its own counter on its own cache line (padding helpers: C++17's `std::hardware_destructive_interference_size`, Rust's `crossbeam_utils::CachePadded`) and computes the total by summing the shards when someone reads it. Java's `LongAdder` does this: under contention it grows a set of cells, and `sum()` adds them up; its docs say it beats `AtomicLong` for statistics under high contention, at the cost of more space. Linux's `percpu_counter` keeps a per-CPU delta and folds it into the shared count under a spinlock only when the delta reaches a batch size, so `percpu_counter_read` is cheap but approximate, while `percpu_counter_sum` adds in every CPU's delta.

Waiting on a lock flag needs different fixes (load before CAS, backoff), which mutex-spinlock-futex covers. The next lesson measures sharding against one shared atomic.

Where you meet these operations in real code:

- **Reference counts.** Rust's `Arc`, short for atomically reference counted, is a pointer to a value that many threads share; `Arc::clone` increments its count with an atomic add and aborts the process if the count would overflow.
- **Counters, IDs and statistics**, as in lesson 2.
- **Lazy one-time initialization**: CAS a pointer or key from "empty" to a value; the loser uses the winner's value. Publishing a pointer this way needs `Release` on the CAS and `Acquire` on the read, not `Relaxed`. In real code prefer `std::sync::OnceLock` or `std::call_once`.
- **Locks.** A mutex or spinlock (a lock whose waiters keep re-checking the flag in a loop instead of sleeping) is acquired by atomically changing a flag from unlocked to locked, typically with CAS or swap, with `Acquire` ordering (and `Release` when unlocking); the mutex-spinlock-futex course builds them.
- **Lock-free data structures**, such as a stack whose `push` CASes the head pointer from the old node to the new one.

**Quiz:** Eight threads spin waiting for a lock flag to become 0, each running `while lock.compare_exchange(0, 1, ...).is_err() {}`. The lock is held for a long time. What is the main performance problem?
A. Each failing CAS still takes exclusive ownership of the flag's cache line, so the waiters keep stealing it from each other and from the holder
B. compare_exchange cannot fail, so the loop never ends
C. The CAS writes 1 even when it fails, so it corrupts the lock
D. Nothing; failed CAS attempts are as cheap as loads

*Answer:* A. Each failing CAS still takes exclusive ownership of the flag's cache line, so the waiters keep stealing it from each other and from the holder. A failed CAS does not change the value, but it still demands exclusive access to the line, so eight spinners bounce it between cores and slow down the holder too. The usual fix is to spin on a plain load until the flag reads 0 and only then try the CAS (test and test-and-set).

**Quiz:** 32 worker threads each take a unique request ID from one shared counter. Which choice fits best?
A. A CAS loop, because CAS is the most general primitive
B. A mutex around a plain integer, because atomics are undefined behavior with more than two threads
C. fetch_add(1, Relaxed), because it never retries and hands each caller a distinct old value
D. A volatile integer with ++

*Answer:* C. fetch_add(1, Relaxed), because it never retries and hands each caller a distinct old value. fetch_add does the whole read-modify-write in one operation that cannot fail and returns a different old value to every caller, so IDs are unique with no wasted attempts. A CAS loop is correct but retries under contention. A mutex works but costs more. volatile ++ is a data race and can hand out duplicates. Per-thread counters would not give one shared sequence.

## Lesson 7: Build it yourself: CAS-loop recipes and a contention benchmark

So far every CAS loop computed `+1`. Real updates are richer: a ticket counter that must stop at 1,000 seats, a running maximum, a floating-point total. Each is the same four-step recipe from lesson 3 (load, compute, CAS, recompute on failure) with a different compute step, and sometimes a decision not to write at all. Part 1 writes four of them; part 2 measures what contention does to them on a real machine.

```
use std::sync::atomic::{AtomicU32, Ordering::Relaxed};

// Saturating increment: never past cap. Returns whether a slot was taken.
fn inc_saturating(a: &AtomicU32, cap: u32) -> bool {
    let mut cur = a.load(Relaxed);
    loop {
        if cur >= cap { return false; }          // decide BEFORE writing
        match a.compare_exchange_weak(cur, cur + 1, Relaxed, Relaxed) {
            Ok(_) => return true,
            Err(v) => cur = v,
        }
    }
}
```
*Recipe 1, lesson 3's checked allocator as a reusable function. Unlike the fetch_add allocator of lesson 2, the counter can never exceed cap, even for a moment.*

**Quiz:** To cap a counter at 1000, a teammate writes `if c.fetch_add(1, Relaxed) >= 1000 { c.fetch_sub(1, Relaxed); return false; }`. Other threads also release slots with fetch_sub. What can go wrong?
A. Nothing; the fetch_sub always undoes the overshoot before anyone can notice
B. fetch_add wraps around at 1000, so the counter returns to 0
C. It has the ABA problem, because the counter can return to an old value
D. Others see values above the cap, and a request can be refused while real usage is below the cap

*Answer:* D. Others see values above the cap, and a request can be refused while real usage is below the cap. Between the fetch_add and the fetch_sub the counter really holds 1001 or more, and any thread can read that. If a slot is released meanwhile, the counter can read 1000 or more although fewer than 1000 slots are in use, so a request is refused for no reason. The CAS recipe decides before it writes, so neither can happen.

**Atomic max.** The loop below keeps a running maximum. Its compute step can conclude that no write is needed: if the stored value is already at least `v`, it returns without touching memory. Rust has had this built in as `fetch_max` since 1.45, and C++26 adds `fetch_max` too. On arm64, rustc compiles `fetch_max` on an `AtomicU64` to a single `ldumax` instruction (an ARMv8.1 atomic unsigned max), which beats any loop. Hand-write the loop only for a variant the library lacks, such as a maximum by some key.

```
use std::sync::atomic::{AtomicU64, Ordering::Relaxed};

fn max_by_cas(a: &AtomicU64, v: u64) -> u64 {
    let mut cur = a.load(Relaxed);
    while v > cur {                              // already big enough: no write
        match a.compare_exchange_weak(cur, v, Relaxed, Relaxed) {
            Ok(_) => break,
            Err(now) => cur = now,
        }
    }
    cur                                          // old value, like fetch_max
}
```
*Recipe 2. Skipping the write when it is not needed also avoids taking the cache line in exclusive mode.*

**Atomic floating-point add.** Rust has no `AtomicF64`, so store the number's bits in an `AtomicU64`: `f64::to_bits` gives the 64-bit pattern and `f64::from_bits` turns it back. The CAS compares bit patterns, which is what we want here, since we only need to know the value did not change since we read it (lesson 5 showed where bits and `==` disagree). C++20 gave `std::atomic<double>` a `fetch_add`, and clang compiles it to exactly this loop: on arm64 it is `fadd` then `cas` then a branch back on failure.

```
fn add_f64(a: &AtomicU64, x: f64) {
    let mut cur = a.load(Relaxed);
    loop {
        let new = (f64::from_bits(cur) + x).to_bits();
        match a.compare_exchange_weak(cur, new, Relaxed, Relaxed) {
            Ok(_) => return,
            Err(v) => cur = v,
        }
    }
}

// Four threads x 100,000 calls of add_f64(sum, 0.5), five runs:
// f64 sum = 200000 (expected 200000)
//
// Four threads x 100,000 adds alternating 0.1 and 1e6, five runs:
// 200000020000.7272644043   (three runs)
// 200000020000.7272338867   (two runs)
```
*Recipe 3, run here with rustc -O. Adding 0.5 is exact in binary, so the sum is exact. Adding 0.1 is not, and the result depends on the order threads won their CAS.*

> **warn:** Atomic float sums are atomic, not deterministic. Floating-point addition is not associative, so a different interleaving rounds differently: the same program printed two different totals in five runs. If results must be reproducible, sum per thread and combine in a fixed order.

**The closure helper.** Rust packages the loop as `fetch_update(set_order, fetch_order, f)` (renamed `try_update` in recent releases, with `update` for closures that always write). The closure gets the current value and returns `Some(new)` to write or `None` to give up. The docs warn that it may call the closure several times when other threads change the value in between, though only one result is stored. So the closure must be a pure function of its input: no logging, no counters, no I/O.

```
// Recipe 4: recipe 1 again, as a closure
let ok = sat.fetch_update(Relaxed, Relaxed, |c| if c < 1000 { Some(c + 1) } else { None });

// All four recipes, 4 threads x 100,000 iterations each, three runs, every run:
// slots = 1000, granted = 1000
// fetch_update saturating counter = 1000
// max by CAS = 1000002, fetch_max = 1000002
// f64 sum = 200000 (expected 200000)
```
*The test harness ran all recipes together (rustc 1.90, where the method is still called fetch_update).*

To check a recipe for races, build it with ThreadSanitizer (`-fsanitize=thread` in clang), a compiler mode that watches every memory access at run time and reports conflicting accesses that are not ordered by synchronization. Below, the same two-thread float sum written as a CAS on `std::atomic<uint64_t>` runs clean, while a plain `double +=` is reported at once.

```
// clang++ -std=c++20 -O1 -g -fsanitize=thread tsan_demo.cpp
// CAS on the bits of a double (std::bit_cast), 2 threads x 1000 adds of 1.0:
atomic total 2000                  (no report)

// plain_total += 1.0 from the same 2 threads:
WARNING: ThreadSanitizer: data race (pid=63745)
  Read of size 8 at 0x000104434000 by thread T2:
  Previous write of size 8 at 0x000104434000 by thread T1:
    #0 main::$_0::operator()() const tsan_demo.cpp:15
  Location is global 'plain_total' at 0x000104434000
```
*Real ThreadSanitizer output, trimmed to the key lines. It finds data races only: a check-then-act built from two separate atomic operations is race-free to it and can still be wrong.*

**Quiz:** A CAS-based update logs every value it sees: `x.fetch_update(Relaxed, Relaxed, |c| { seen.push(c); Some(c * 2) })`. Under contention, what can `seen` contain?
A. More entries than successful updates, with the same value possibly logged more than once, because the closure can run again after a failed CAS
B. Exactly one entry per successful update, because fetch_update is atomic
C. Only values that were finally stored, since failed attempts are rolled back
D. Nothing; fetch_update runs the closure only when there is no contention

*Answer:* A. More entries than successful updates, with the same value possibly logged more than once, because the closure can run again after a failed CAS. fetch_update is a CAS loop: each failed CAS calls the closure again with the newer value. The stored result is applied once, but the side effect happens on every attempt. Keep closures pure and do the logging after the call returns Ok.

**Part 2: measure contention.** Three ways to count to N x 10 million with N threads (1, 2, 4, 8): (a) `fetch_add` on one shared atomic, (b) the hand-written CAS loop on one shared atomic, (c) **sharded**: each thread does `fetch_add` on its own counter, padded to 128 bytes so no two share a cache line, and the total is the sum at the end. Each configuration ran 5 times, one process at a time, on a shared arm64 machine. We report the median and the spread.

```
use std::sync::atomic::{AtomicU64, Ordering::Relaxed};
use std::{env, sync::Barrier, thread, time::Instant};

#[repr(align(128))] // room for 128-byte cache lines
struct Padded(AtomicU64);

fn main() {
  let a: Vec<String> = env::args().collect(); // variant, threads, ops
  let (v, n, ops) = (a[1].as_str(), a[2].parse().unwrap(), a[3].parse::<u64>().unwrap());
  let (shared, fails) = (AtomicU64::new(0), AtomicU64::new(0));
  let slots: Vec<Padded> = (0..n).map(|_| Padded(AtomicU64::new(0))).collect();
  let go = Barrier::new(n + 1);
  let mut t0 = Instant::now();
  thread::scope(|s| {
    for t in 0..n {
      let (shared, fails, mine, go) = (&shared, &fails, &slots[t].0, &go);
      s.spawn(move || {
        go.wait();
        let mut f = 0;
        for _ in 0..ops {
          match v {
            "fetch_add" => { shared.fetch_add(1, Relaxed); }
            "cas_loop" => {
              let mut c = shared.load(Relaxed);
              while let Err(x) = shared.compare_exchange_weak(c, c + 1, Relaxed, Relaxed) {
                c = x; f += 1;
              }
            }
            _ => { mine.fetch_add(1, Relaxed); } // sharded
          }
        }
        fails.fetch_add(f, Relaxed);
      });
    }
    go.wait();
    t0 = Instant::now();
  }); // joins all threads
  let ns = t0.elapsed().as_nanos() as f64;
  let total = slots.iter().map(|p| p.0.load(Relaxed)).sum::<u64>() + shared.load(Relaxed);
  assert_eq!(total, n as u64 * ops);
  println!("{v} {n}: {:.2} ns/op/thread, {:.3} fails/op",
       ns / ops as f64, fails.load(Relaxed) as f64 / total as f64);
}

```
*The whole benchmark (rustc -O bench.rs; ./bench cas_loop 8 10000000). The assert checks that no increment was lost. Timing starts when every thread has passed the barrier.*

**Predict:** Before looking: with 8 threads, how should the three compare in time per increment per thread? Think about who owns the cache line in each case.

*Answer:* **Sharded stays flat near 1.6 ns, fetch_add grows to about 51 ns, and the CAS loop is worst at about 234 ns.** With sharding no line is ever shared, so each core keeps its counter in its own cache. With one shared atomic every increment must first take the line from whichever core had it. The CAS loop pays that for a load and then for a CAS, and pays again each time the CAS fails.

**Animation: Time per increment per thread (median of 5 runs)**
1. 1 thread: all three take about 1.54 ns. With no other core touching the line, it stays in this core's cache and an atomic add is cheap.
2. 2 threads: fetch_add 10.8 ns, the CAS loop 40 ns (runs spread from 23 to 52 ns), sharded 1.58 ns. Every shared increment now has to pull the line from the other core.
3. 4 threads: fetch_add 23 ns, CAS loop 104 ns, sharded 1.64 ns. Per-thread time on the shared atomic roughly doubles with each doubling of threads: the line is a serial resource.
4. 8 threads: fetch_add 51 ns, CAS loop 234 ns, sharded 1.67 ns. Totals: about 157, 34 and 4,790 million increments per second. Shared arm64 machine; your numbers will differ, and on chips that mix performance and efficiency cores they also depend on which cores the threads run on.

**Animation: Failed CAS per successful increment: measured versus lockstep**
1. The lockstep model from lesson 6 predicts N(N-1)/2 failures for N successes, so (N-1)/2 per increment: 0.5, 1.5 and 3.5.
2. Measured medians: 0.51, 1.11 and 1.16. Two threads match the model on median (runs ranged 0.31 to 0.77); beyond that the real count flattens near 1, because threads drift out of lockstep. The model's worst case is a bound, not a forecast.

Read the bars the way lesson 6 predicted. A single `fetch_add` cannot fail, yet its per-thread time still grows roughly in proportion to the thread count, because the total rate is capped by how fast one cache line can move between cores (about 150 to 185 million per second here). The CAS loop is 3.7 to 4.6 times slower than fetch_add. Part of that is the extra attempts (about 2.2 CAS attempts per increment at 8 threads); the rest plausibly comes from the separate load, which can also find the line gone. Sharding removes the shared line and scales almost perfectly. Why the padding matters, and what a line transfer costs, is the subject of false-sharing; how to make a benchmark like this trustworthy is microbenchmarking-pitfalls.

> **key:** Contention, not the instruction, is the cost. Prefer the most specific atomic (fetch_add, fetch_max) over a hand-written CAS loop, and when many threads update one counter, give each thread its own counter on its own line and sum them on read.

**Quiz:** 32 worker threads count handled requests, and a metrics thread reads the total once per second. Which design fits best?
A. A CAS loop on one shared AtomicU64, since CAS never loses an update
B. One padded counter per worker, each updated with fetch_add, summed when the metrics thread reads
C. One shared AtomicU64 with fetch_add, which never retries and so does not contend
D. A mutex around a plain u64, so each increment is protected

*Answer:* B. One padded counter per worker, each updated with fetch_add, summed when the metrics thread reads. Updates vastly outnumber reads, which is the case sharding is for (LongAdder and percpu_counter make the same trade). A single shared fetch_add never retries, but it still moves the line between cores on every increment, so its per-thread cost grows with thread count, as the benchmark showed. A CAS loop is worse, and a mutex adds lock traffic on top.

## Sources

- [Mara Bos: Rust Atomics and Locks, ch. 2 Atomics](https://mara.nl/atomics/atomics.html)
- [Mara Bos: Rust Atomics and Locks, ch. 7 Understanding the Processor](https://mara.nl/atomics/hardware.html)
- [cppreference: std::atomic compare_exchange_weak/strong](https://en.cppreference.com/w/cpp/atomic/atomic/compare_exchange)
- [cppreference: std::atomic fetch_add](https://en.cppreference.com/w/cpp/atomic/atomic/fetch_add)
- [cppreference: cv (const and volatile) type qualifiers](https://en.cppreference.com/w/cpp/language/cv)
- [C++ working draft: [intro.races] Data races](https://eel.is/c++draft/intro.races)
- [Rust std::sync::atomic module documentation](https://doc.rust-lang.org/std/sync/atomic/)
- [Intel SDM extract: CMPXCHG (felixcloutier.com)](https://www.felixcloutier.com/x86/cmpxchg)
- [Intel SDM extract: LOCK prefix (felixcloutier.com)](https://www.felixcloutier.com/x86/lock)
- [GCC manual: __atomic builtins](https://gcc.gnu.org/onlinedocs/gcc/_005f_005fatomic-Builtins.html)
- [Herlihy 1991: Wait-Free Synchronization (TOPLAS)](https://cs.brown.edu/~mph/Herlihy91/p124-herlihy.pdf)
- [cppreference: std::atomic is_always_lock_free](https://en.cppreference.com/w/cpp/atomic/atomic/is_always_lock_free)
- [cppreference: std::atomic is_lock_free](https://en.cppreference.com/w/cpp/atomic/atomic/is_lock_free)
- [cppreference: std::atomic (floating-point specializations)](https://en.cppreference.com/w/cpp/atomic/atomic)
- [cppreference: std::atomic_ref](https://en.cppreference.com/w/cpp/atomic/atomic_ref)
- [cppreference: std::atomic wait](https://en.cppreference.com/w/cpp/atomic/atomic/wait)
- [Intel SDM extract: CMPXCHG8B/CMPXCHG16B (felixcloutier.com)](https://www.felixcloutier.com/x86/cmpxchg8b:cmpxchg16b)
- [Linux kernel docs: Bus lock detection and handling (split locks)](https://www.kernel.org/doc/html/latest/arch/x86/buslock.html)
- [P0528R3: The Curious Case of Padding Bits, Featuring Atomic Compare-and-Exchange](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0528r3.html)
- [LLVM compiler-rt: atomic.c (lock-based fallback for large atomics)](https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/builtins/atomic.c)
- [Rust std: Atomic<T> methods (from_ptr, fetch_update, try_update, fetch_max)](https://doc.rust-lang.org/std/sync/atomic/struct.Atomic.html)
- [Java SE 21: LongAdder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html)
- [Linux: lib/percpu_counter.c](https://github.com/torvalds/linux/blob/master/lib/percpu_counter.c)
- [atomic-wait crate documentation](https://docs.rs/atomic-wait/latest/atomic_wait/)
