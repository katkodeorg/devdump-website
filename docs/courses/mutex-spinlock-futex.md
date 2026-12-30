# Mutexes, spinlocks and futexes: how locks really wait

Build locks from atomics up: spin locks, backoff and queue locks, spin-then-sleep, the futex, the three-state mutex, condition variables and rwlocks, then finding and fixing contention.

Concurrency and memory · Core · 8 lessons · about 110 minutes · https://devdump.katkode.com/courses/mutex-spinlock-futex

Why it matters: Locks are built from atomics, and futexes are a system call.

Prerequisites: [Atomics and compare-and-swap (CAS)](https://devdump.katkode.com/courses/atomics-cas.md), [System calls and mmap](https://devdump.katkode.com/courses/system-calls-mmap.md)

## What you will learn

- Explain why a check-then-set flag fails and how an atomic swap with Acquire and Release makes a correct spin lock
- Explain why spinning on loads beats spinning on swap or CAS, and why spinning fails when the holder is preempted
- Trace ticket and MCS locks and count the cache-line transfers each unlock causes
- Compute the cost of spin-then-sleep and show that a spin budget equal to the sleep cost is within 2x of optimal
- Explain how FUTEX_WAIT's expected value prevents lost wake-ups, and trace the 0/1/2 futex mutex and its syscalls
- Build a condition variable and a writer-fair reader-writer lock on a futex without lost wake-ups
- Measure lock contention by total wait, then fix it by shortening critical sections or sharding
- Choose between spin locks, sleeping mutexes and PI mutexes in user space and in the kernel

## Lesson 1: From a racy flag to a correct spin lock

A **critical section** is code that touches shared data and must not run in two threads at once, such as `balance += amount`. A **mutex** (mutual exclusion lock) guarantees that: `lock()` returns in at most one thread at a time, and the others wait until the owner calls `unlock()`.

This course builds locks from the bottom up. From the prerequisites you know that atomic read-modify-write operations like swap and compare-and-swap (CAS) happen indivisibly, and that a system call is a trip into the kernel. Locks are made of exactly those two ingredients.

The obvious first attempt is a boolean flag:

```
while (locked) { }   // wait
locked = true;       // take it
```

It reads well, but it is broken even if every access to `locked` is atomic. Watch two threads run it.

**Predict:** Both threads call this lock at nearly the same time while `locked` is false. Can both of them get past it?

*Answer:* Yes. The check and the update are **two separate steps**. Thread 2 can load the flag after Thread 1 loaded it but before Thread 1 stored true. Both see false, both store true, and both enter the critical section. Making each access atomic does not help: the *pair* must be atomic.

**Animation: Two threads, one plain flag, both get in**
1. The flag starts at false (unlocked). Thread 1 loads it and sees false, so it decides the lock is free.
2. Before Thread 1 writes anything, Thread 2 loads the same flag. It also sees false.
3. Both threads now store true and walk into the critical section. The load and the store were two separate steps, and the other thread fit between them.
4. The fix: one atomic swap that writes true and returns the old value in a single indivisible step. Only the thread that got back false owns the lock.

A **spin lock** fixes this with one atomic read-modify-write. `swap(true)` stores true and returns the previous value as one indivisible step, so exactly one thread can be the one that turned false into true. Everyone else sees true and tries again, which is called **spinning** or busy-waiting.

Here is the minimal spin lock from Mara Bos's *Rust Atomics and Locks*, chapter 4:

```
pub struct SpinLock { locked: AtomicBool }

impl SpinLock {
    pub fn lock(&self) {
        while self.locked.swap(true, Acquire) {
            std::hint::spin_loop();
        }
    }
    pub fn unlock(&self) {
        self.locked.store(false, Release);
    }
}
```
*A minimal spin lock (after Bos, ch. 4). spin_loop() is a CPU hint, covered in the next lesson.*

The memory orderings are not decoration. The lock must also make the *data* safe: writes made inside the critical section by the old owner must be visible to the next owner, but the compiler and CPU may otherwise reorder or delay them. The unlock is a **Release** store and the lock is an **Acquire** swap. Release means no read or write the thread did before the store may be moved after it, so the store is published only once the critical section's writes are done. Acquire means no read or write after the swap may be moved before it, so the new owner cannot peek at the data early. Relaxed, the ordering from the atomics course, keeps each operation indivisible but gives neither promise. When the Acquire reads the value written by the Release, everything the old owner did before unlocking **happens-before** (is guaranteed visible to) everything the new owner does after locking. The memory-ordering course covers the full model.

> **key:** A lock is two things at once: mutual exclusion (one atomic read-modify-write decides a single winner) and visibility (Acquire on lock, Release on unlock, so each unlock happens-before the next lock).

The swap loop is correct but rude to the hardware. Recall from the atomics course: caches hold memory in fixed-size blocks called **cache lines**, many cores may share a read-only copy of a line, but a write needs the only writable copy. A swap is a write even when it fails, so every attempt pulls the line away from every other core. Bos also notes that on most architectures a *failing* compare-and-exchange (Rust's name for compare-and-swap) claims the line exclusively too.

The figure labels each core's copy M (modified: the only copy, writable), S (shared: read-only) or I (invalid: must be fetched again). The false-sharing course covers these coherence states, MESI and its relatives, in full.

**Animation: Where the lock's cache line lives while two cores spin**
1. Core 0 holds the lock, so its cache has the lock's line in state M (modified, the only copy). Cores 1 and 2 want the lock. Simplified MSI model: real CPUs use MESI or MOESI variants.
2. Core 1 spins with swap. A swap is a write, so it needs the line in M even though it fails. The line moves from core 0 to core 1: one transfer.
3. Core 2 swaps too and steals the line from core 1. Every failed attempt drags the line across the chip.
4. Core 1 tries again: another transfer. The lock holder, which must eventually write the line to unlock, also has to fight for it.
5. After 4 failed swaps: 4 line transfers, and none of them did useful work.
6. Now the test-and-test-and-set version, from the same start. Core 1 spins with a plain load. A load only needs a shared copy (S): one transfer.
7. Core 2 loads as well. Both spinners now hold read-only copies in S. Traffic is 2.
8. Further loads hit in each core's own cache. The spinners wait quietly and the counter stays at 2 for as long as the lock is held.
9. Core 0 unlocks with a store: it upgrades its copy to M and the shared copies are invalidated (counted as 3, an invalidation rather than a data transfer). Only now do the spinners reload and race with one swap each.

The standard fix is **test-and-test-and-set**: spin on a plain load until the lock looks free, and only then try the swap. The atomic swap of true is classically called test-and-set, because it tests the old value and sets the flag in one step; the extra plain test in front gives the name. Spinners share a read-only copy and generate no traffic while they wait. Rust's standard library mutex does exactly this in its spin phase; its source comments say it uses only `load` while spinning "to be easier on the caches".

**Animation: 1 billion relaxed loads of one atomic, reported timings**
1. Mara Bos's experiment on an older x86-64 machine: a loop of 1 billion loads takes about 300 ms.
2. A second thread that only loads the same variable changes nothing: both cores keep a shared copy.
3. A second thread that stores to it makes the loads take about 3 seconds, near 10 times slower. Newer chips show a smaller but still clear gap (reported 250 to 650 ms on a recent AMD).

> **warn:** Atomic does not mean cheap. An atomic write to a line that other cores are reading forces cache-line transfers, and in Bos's measurement it made another core's plain loads about 10 times slower on an older x86-64 machine.

**Quiz:** A colleague writes unlock as `locked.store(false, Relaxed)` to save a few cycles. Lock still uses `swap(true, Acquire)`. What can go wrong?
A. The next owner may not see writes made inside the previous critical section
B. Two threads can own the lock at once
C. Nothing: Acquire on the lock side is enough
D. The lock can never be acquired again

*Answer:* A. The next owner may not see writes made inside the previous critical section. Mutual exclusion still holds, because the swap is atomic regardless of ordering. What breaks is visibility: without a Release store there is no happens-before edge from the old owner's writes to the new owner's reads, so the new owner may read stale data.

**Quiz:** Why do good spin locks spin on a load before trying swap or CAS?
A. Loads are atomic and swaps are not
B. A load puts the thread to sleep in the kernel
C. A load keeps a shared read-only copy of the cache line, while each swap or CAS needs exclusive ownership of the line
D. Swap is not allowed while another thread holds the lock

*Answer:* C. A load keeps a shared read-only copy of the cache line, while each swap or CAS needs exclusive ownership of the line. Every swap or CAS, even a failing one, needs the line in an exclusive state, so spinning with it bounces the line between cores. Loads let all spinners share a copy and stay quiet until the unlock store invalidates it.

## Lesson 2: When spinning wastes the CPU, and how much to spin

Spinning is a bet that the lock will be free very soon. Bos sums it up: if a lock is held only briefly *and* the waiting threads run in parallel on other cores, spinning can give lower latency than sleeping. Both conditions matter. If the holder is not running, nothing can release the lock, and the spinner is pure waste.

The worst case is **preemption**: the scheduler takes the CPU away from the lock holder because its time slice (the stretch of CPU time the scheduler grants a thread before it may switch to another) ran out. In user space a program cannot prevent this. Every thread that then spins on the lock burns CPU time that the holder needed to finish.

**Predict:** One CPU, a 4 ms time slice. Thread A's critical section needs 1 ms, but A is preempted 0.5 ms into it; thread B then tries to take the lock. If B spins, when does B get the lock?

*Answer:* Not until after its own slice ends. B spins for all 4 ms, A runs again and finishes its remaining 0.5 ms, and B gets the lock at **5.0 ms**. If B had gone to sleep instead, A would have run immediately and B would have the lock at about **1.2 ms** in this model.

**Animation: One CPU: lock holder preempted while a waiter spins or sleeps**
1. Model: one CPU and a 4 ms time slice (simplified; real schedulers size slices dynamically). Thread A takes the lock and works for 0.5 ms, then its slice ends while it still holds the lock.
2. Spin lock: the scheduler runs B, which spins for its whole 4 ms slice. The lock cannot be released, because the only thread that can release it is not running.
3. Only when B's slice ends does A run again, finish and unlock. B finally gets the lock at 5.0 ms.
4. Sleeping lock: B finds the lock taken and asks the kernel to put it to sleep (block width not to scale). The CPU goes straight back to A.
5. A unlocks and wakes B, which gets the lock at 1.2 ms instead of 5.0 ms. Sleeping cost two kernel calls; spinning cost a whole time slice.

The alternative is a **sleeping lock**: a waiter asks the kernel to block it, and the unlocker asks the kernel to wake it. That costs system calls and context switches (saving one thread's registers and loading another's so the CPU can run it), but it frees the CPU. Neither choice is always right, so real locks combine them: spin a little, then sleep.

How much is "a little"? Use a simple cost model. Let $W$ be how long the lock stays held after you arrive (unknown in advance) and $C$ the fixed cost of sleeping and being woken. Pure spinning costs $W$. Pure sleeping costs $C$. The best you could do with hindsight is $\min(W, C)$. A strategy that spins for a budget $B$ and then sleeps costs:

$$
\text{cost}(W) = \begin{cases} W & W \le B \\ B + C & W > B \end{cases} \qquad \text{ratio} = \frac{\text{cost}(W)}{\min(W, C)}
$$
*If the lock frees within the spin budget B, you pay only the wait W; otherwise you pay the whole budget B and then the sleep cost C. The ratio divides that by the best choice in hindsight, the smaller of W and C.*

**Animation: Waiting cost: spin, sleep, or spin then sleep**
1. Simplified model: spinning burns the whole wait W, sleeping costs a fixed C (system calls plus context switches) no matter how long the wait. Neither wins everywhere.
2. Spin up to a budget B, then sleep. With B = C = 5, short waits cost exactly W (optimal) and a wait of 8 costs B + C = 10 against a best of 5.
3. Shrink the budget to B = 2.5: waits just over 2.5 now cost 7.5 where the best is about 2.5, a ratio near 3.
4. Grow it to B = 10: long waits cost 15 against a best of 5, again 3 times worse. B = C is the sweet spot.

The worst case is a wait just longer than $B$: you paid $B$ spinning and then $C$ to sleep anyway. If $B \le C$, that wait is barely above $B$ and still below $C$, so the best in hindsight was to spin about $B$ and the ratio is $(B + C)/B$. If $B \ge C$, the wait is longer than $C$, so the best was to sleep at once for $C$ and the ratio is $(B + C)/C$. Both equal 2 when $B = C$, and every other budget is worse. This is the classic rent-or-buy argument, from the ski rental puzzle: you do not know how many days you will ski, renting costs a little each day and buying costs a fixed price, and the safe plan is to rent until the rent paid equals the price, then buy. Spinning is renting and sleeping is buying, so spin for about as long as a sleep would cost.

**Animation: Worst-case ratio as a function of the spin budget**
1. The worst case of spin-then-sleep is minimized at B = C, where you never pay more than twice the best possible cost, whatever the wait turns out to be.

> **tip:** Real mutexes pick a fixed spin count rather than measuring C. Rust's standard futex mutex spins up to 100 iterations of a relaxed load before sleeping. Bos calls 100 "chosen mostly arbitrarily": the right number depends on the CPU and the cost of a system call.

Real adaptive locks deal with the unknown $W$ in two ways. The Linux kernel mutex (lesson 7) spins only while the lock's owner is running on another CPU: a running owner suggests $W$ is short, and once the owner sleeps or is preempted $W$ is unbounded, so the waiter sleeps at once, which is what the rent-or-buy rule would pick if it knew $W$. User space cannot cheaply see whether the owner runs, so it approximates $B \approx C$ with a spin budget. glibc's `PTHREAD_MUTEX_ADAPTIVE_NP` goes a step further: it caps each lock's spinning at twice a running average of how long earlier acquisitions spun, plus 10 (and never more than a tunable maximum), so the budget tracks this lock's recent $W$ ([source](https://github.com/bminor/glibc/blob/master/nptl/pthread_mutex_lock.c)).

Inside the spin loop, call a **spin-loop hint**. In Rust that is `std::hint::spin_loop()`, which emits a CPU instruction telling the processor it is busy-waiting (on x86 this is the PAUSE instruction), so it can save power or give a sibling hyper-thread more of the core (hyper-threading is Intel's name for running two hardware threads on one core, sharing its execution units). It does not talk to the operating system. Its documentation strongly recommends ending a spin loop after a finite number of iterations and making a blocking system call, to avoid problems like priority inversion (a high-priority thread stuck behind a lock held by a lower-priority one, covered in lesson 7).

> **warn:** `spin_loop()` is not `yield` (such as Rust's `std::thread::yield_now()`, which asks the operating system scheduler to run another thread for now). It is a hint to the CPU, not to the scheduler: a thread spinning with it still occupies the CPU for its whole time slice.

**Quiz:** Your critical sections take about 50 ns, but the machine runs 32 threads on 8 cores. Should you use a pure spin lock in user space?
A. Yes: 50 ns is shorter than any system call
B. No: with more threads than cores, holders get preempted, and spinners can then burn whole time slices
C. Yes, as long as the spin loop calls spin_loop()
D. No: spin locks do not work with more than 8 threads

*Answer:* B. No: with more threads than cores, holders get preempted, and spinners can then burn whole time slices. Short critical sections are only half of the condition. With 32 threads on 8 cores the holder is often not running, and a spinner cannot make it run. A spin-then-sleep mutex handles the short case nearly as well and the preempted case far better.

**Quiz:** In the cost model, sleeping costs C = 5 units and you spin for a budget B = 5 before sleeping. The lock turns out to be held for W = 3 units. What do you pay?
A. 5 units, because you always sleep eventually
B. 10 units
C. 8 units
D. 3 units: the lock frees up during the spin

*Answer:* D. 3 units: the lock frees up during the spin. W = 3 is within the budget, so you spin 3 units, take the lock, and never sleep. That equals the best in hindsight, min(3, 5) = 3.

## Lesson 3: Fair spin locks: backoff, ticket locks and MCS queue locks

Lesson 1's test-and-test-and-set lock (TTAS) still has two problems. Picture 4 cores waiting on it. At each unlock the store invalidates all 4 cached copies, all 4 reload, all 4 see the lock free, and all 4 race with a swap that only one can win. And nothing decides *who* wins: LWN's account of the Linux change notes that the core that just released the lock already holds its cache line, so it has an edge if it grabs the lock again at once.

This lesson fixes the traffic with backoff, then fixes fairness with a ticket lock, then fixes both with the MCS queue lock, the design inside Linux's spin locks today.

**Backoff** attacks the traffic: after a failed attempt, wait before trying again, and double the wait after each failure up to a cap. This is **exponential backoff**. Fewer threads retry at the same instant, so fewer swaps fight over the line. Mellor-Crummey and Scott (1991) report, citing Anderson, that exponential backoff gave the best test-and-set performance, and that with backoff the extra test is not even needed.

The price is latency: a waiter still sitting out its delay can miss the moment the lock frees, so the lock may sit idle. The cap bounds that overshoot. glibc's adaptive mutex on x86-64 uses this shape before it sleeps: spin rounds whose length doubles up to 16 pause instructions, plus random jitter, until a total budget runs out ([source](https://github.com/bminor/glibc/blob/master/sysdeps/x86_64/nptl/pthread_mutex_backoff.h)). Spin with backoff, then park in the kernel: lesson 2's spin-then-sleep with a gentler spin.

The **ticket lock** fixes fairness with two counters, like the paper tickets at a deli counter: `next_ticket` (the next number in the dispenser) and `now_serving` (the number on the display). To lock, take a ticket with one `fetch_add` on next_ticket (an atomic add that returns the old value), then wait until now_serving equals it. To unlock, add 1 to now_serving.

Threads are served in the order they took tickets, first in, first out (FIFO), so none can starve; the MCS paper calls it "fair in a strong sense". Linux adopted ticket spin locks on x86 in 2.6.25 after Nick Piggin saw up to 2x runtime differences between threads on an 8-core Opteron with the old unfair lock.

**Animation: A ticket lock serving three threads in arrival order**
1. Start: both counters are 0, so the lock is free (a ticket lock is free when now_serving equals next_ticket).
2. T1 locks: fetch_add on next_ticket returns its ticket, 0, and bumps the counter to 1. Ticket 0 equals now_serving, so T1 owns the lock at once.
3. T2 takes ticket 1 and T3 takes ticket 2. Both spin with plain loads of now_serving, waiting for their number. Nobody swaps or CASes while waiting.
4. T1 unlocks by adding 1 to now_serving. The store invalidates both spinners' copies, so both reload, but only T2 holds ticket 1. T2 owns the lock; T3 keeps spinning.
5. T1 wants the lock again right away. It cannot barge in: it takes ticket 3 and lines up behind T3, even though its core just held the lock.
6. T2 unlocks: now_serving becomes 2 and T3 owns the lock, then T1 after it. First come, first served: no thread can be overtaken.

> **warn:** A ticket lock is fair but still noisy: every waiter spins on the same now_serving word, so each unlock invalidates all of them and all of them reload, though only one can proceed. FIFO is also fragile under preemption: if the thread whose number is next is not running, everyone behind it waits too. The MCS paper warns that FIFO spin locks are likely to waste CPU when spinning processes may be preempted.

The **MCS lock**, named for Mellor-Crummey and Scott's initials, gives each waiter its own place to spin. The lock is just a pointer to the **tail** of a queue. Each waiter brings a small node holding a `next` pointer and a `locked` flag.

To lock, a thread swaps its node into tail; the old tail is its predecessor. If that was null, the lock was free. Otherwise it links itself in (`pred.next = me`) and spins on its *own* flag. To unlock, the owner clears its successor's flag: one write that only the successor sees. The paper's headline is O(1) remote references per acquisition, however many processors compete. It needs only an atomic swap, plus compare-and-swap to release cleanly.

**Animation: The MCS lock: a queue of nodes, each waiter spinning on its own**
1. A locks a free lock: swapping its node into tail returns null, so nobody was ahead. A owns the lock with one atomic swap.
2. B arrives: the swap returns A, so B is second. B links itself behind A (A.next = B). Only B can do this, since only B got A back from the swap.
3. B spins on B.locked, a flag in its own node and its own cache line. C arrives, swaps in, links behind B and spins on C.locked. Neither spinner touches the lock word.
4. A unlocks: A.next is B, so it writes B.locked = false. That one write reaches only B's line; C's spinning is not disturbed at all.
5. Later C owns the lock and the queue is otherwise empty, so tail is C. Now D arrives: its swap makes tail = D and returns C, but D is preempted before line 5 links it in.
6. C unlocks. C.next is still null, so it tries cas(tail, C, null). That fails: tail is D. Someone joined but has not linked in yet.
7. So C waits until D finishes line 5, then hands off to D. Skipping this wait would leave D spinning forever on a flag no one will clear: the paper's timing window between swap and link.

**Animation: Cache-line transfers for one hand-off, simplified model**
1. 4 waiters. A script counts each fetch of a line a core lacks and each write by a core without the only copy. TTAS assumes the worst case: every waiter sees free before the first swap lands.
2. 16 waiters: TTAS grows as 3n - 1 and ticket as n + 1, since every waiter reloads the one shared word. MCS stays at 3: read own next, write the successor's flag, successor rereads it.

MCS has one problem for a kernel: size. Its tail is a pointer (8 bytes) and every lock and unlock must carry a node, while Linux's `spinlock_t` is embedded in structures such as `struct page` that cannot grow, and a ticket lock fits in 32 bits. Linux's **qspinlock** (Waiman Long, Peter Zijlstra) packs MCS into one 32-bit word: a locked byte, a pending byte, and a tail made of a CPU number plus a 2-bit index (with fewer than 16K CPUs: bits 0 to 7, 8 to 15, 16 to 17 and 18 to 31).

Each CPU owns 4 queue nodes, one per context that can nest: task (ordinary kernel code), softirq (deferred interrupt work), hardirq (an interrupt handler) and NMI (non-maskable interrupt). The first waiter only sets the pending bit and spins on the lock word; later waiters build the MCS queue. Unlock is a plain store, where LWN notes that releasing Linux's ticket spin lock needed a read-modify-write (the benchmark's ticket lock below keeps its two counters on separate lines, so a load and a store do). Both x86 and arm64 select queued spin locks today.

Does this matter in practice? A C program ran each lock for 0.3 s with 4 and then 8 threads, 5 runs each. Each critical section adds 1 to a shared counter 20 times (the program checks the total afterwards to confirm mutual exclusion held), then the thread does a similar amount of work outside the lock. It is a shared machine with other jobs running, so read the medians as rough and look at the spread.

```
// From the benchmark (C11 atomics, clang -O2 on macOS); relax() is a CPU spin hint
static void bo_lock(void) {              // TTAS with capped exponential backoff
  unsigned d = 1;
  for (;;) {
    if (!atomic_load_explicit(&L.v, memory_order_relaxed) &&
        !atomic_exchange_explicit(&L.v, 1, memory_order_acquire)) return;
    for (unsigned i = 0; i < d; i++) relax();   // back off
    if (d < 1024) d *= 2;                       // double, up to a cap
  }
}
static void ticket_lock(void) {
  unsigned my = atomic_fetch_add_explicit(&T.next, 1, memory_order_relaxed);
  while (atomic_load_explicit(&T.serving, memory_order_acquire) != my) relax();
}
static void ticket_unlock(void) {        // only the owner writes serving
  unsigned s = atomic_load_explicit(&T.serving, memory_order_relaxed);
  atomic_store_explicit(&T.serving, s + 1, memory_order_release);
}
```
*Backoff and ticket locks from the benchmark; MCS follows the trace above. relax() is a CPU spin hint.*

**Animation: One lock, many threads: acquisitions per second**
1. 4 threads, median of 5 runs of 0.3 s on a shared machine. Spreads: TAS 9.9 to 10.4, backoff 34.8 to 40.5, ticket 17.4 to 19.1, MCS 6.4 to 8.6; the rest within 1 M/s.
2. 8 threads: every spin lock lost about half or more of its throughput. The two sleeping locks held about 21 M/s. Spreads stayed within about 1 M/s of each median.

**Animation: Fairness: busiest thread's acquisitions over the idlest's**
1. Same runs, 4 threads, median of 5. 1.0 means every thread got the lock equally often. Plain TAS let one thread get the lock 5 times as often as another (3.3 to 13.6 across runs).
2. 8 threads: TAS 6.9x (4.4 to 9.8), MCS exactly even in every run. The ticket lock is FIFO yet near 2x, because it orders only the threads already waiting.

Three things stand out. Backoff gave the highest throughput of the spin locks, because fewer threads fight at each release, but no better fairness than TTAS. MCS was perfectly even and the slowest. Every acquisition swaps the shared tail and writes into its predecessor's node, and every hand-off reads and writes another core's node, so its fixed cost per hand-off is higher; on 4 to 8 cores of one chip, the broadcast traffic MCS saves is cheap. The paper points the same way: test-and-set and ticket locks have the lowest single-processor latency, and MCS scales best when many processors compete.

The ticket lock's near-2x spread is not a bug: FIFO orders only threads already in line, and a thread still busy outside the lock, perhaps on one of this chip's slower cores, is not in line when its turn would come. A likely reason MCS still shows exactly 1.0 is that its slower hand-offs leave every thread back in the queue before its turn.

> **key:** Spin-lock design trades traffic, fairness and latency. Backoff cuts traffic but can leave the lock idle. A ticket lock is FIFO but every unlock still wakes every spinner's cache. MCS (and Linux's qspinlock) is FIFO with constant traffic per hand-off, at some extra cost when few threads compete.

**Quiz:** Kernel code on a 64-core server has a hot spin lock with a short critical section, held with preemption disabled, and many CPUs contend for it. Which design fits best?
A. Plain test-and-set, because it has the lowest uncontended latency
B. TTAS without backoff, because spinners only read
C. A ticket lock, because it is FIFO
D. An MCS-style queue lock such as qspinlock

*Answer:* D. An MCS-style queue lock such as qspinlock. With 64 contenders, TTAS and ticket locks make every unlock touch every waiter's copy of one line, so hand-off cost grows with the number of waiters. A queue lock makes each waiter spin on its own node and hands off with one write. Preemption is disabled, so the FIFO weakness (a preempted waiter blocking the queue) does not arise.

**Quiz:** A user-space program uses a ticket spin lock with 16 threads on 8 cores. Throughput sometimes collapses for whole time slices. Why?
A. Ticket numbers overflow after 16 threads
B. The thread whose ticket is next may be preempted, and FIFO order forbids anyone behind it from taking the lock
C. fetch_add is slower than swap
D. now_serving is written by every waiter

*Answer:* B. The thread whose ticket is next may be preempted, and FIFO order forbids anyone behind it from taking the lock. With more threads than cores some waiters are not running. A ticket lock can only be taken by the holder of the next number, so if that thread is off the CPU, every thread behind it spins uselessly. An unfair lock would let a running thread take it, and a sleeping lock would free the CPU.

## Lesson 4: The futex: sleep on an address, wake by address

To sleep instead of spin, a waiter needs the kernel's help, and the unlocker needs a way to say "wake whoever is waiting for this lock". Older interfaces made *every* lock operation a system call (System V semaphores, the old Unix interprocess semaphores, and `fcntl` file locks). The goal of a fast user-space lock is the opposite: lock and unlock with plain atomics in user space, and enter the kernel only when there is contention.

The hard part is the hand-off between the two worlds. A waiter checks the lock, sees it taken, and then asks to sleep. Those are two steps again.

**Predict:** Suppose the kernel offered just `sleep()` and `wake_one()`, unrelated to the lock's memory. A waiter checks the lock, sees it held, and calls sleep(). What can go wrong between the check and the sleep?

*Answer:* The holder can unlock and call `wake_one()` in that gap. No one is queued yet, so the wake-up is lost. Then the waiter sleeps on a lock that is already free and nobody will wake it. The check and the decision to sleep must be atomic with respect to wake-ups.

**Animation: A lost wake-up with check-then-sleep**
1. T2 checks the lock word and sees 1 (locked). It decides to go to sleep, but it has not asked the kernel yet.
2. In that gap T1 unlocks: it stores 0 and asks the kernel to wake a waiter. The kernel's queue is empty, so the wake-up goes to nobody.
3. Now T2's sleep request arrives. The lock is free, but T2 sleeps anyway, and nobody will ever wake it. This is a lost wake-up.

A **futex** (fast user-space mutex) solves exactly this. The futex is a 32-bit integer in your memory, called the **futex word**, which must be 4-byte aligned. The `futex()` system call takes its address and an operation. The two core operations:

- `FUTEX_WAIT(uaddr, val)`: if the word at `uaddr` still equals `val`, sleep until woken. Otherwise fail immediately with `EAGAIN`.
- `FUTEX_WAKE(uaddr, n)`: wake at most `n` waiters sleeping on `uaddr` (usually 1 or `INT_MAX`), and return how many were woken.

Here `uaddr` is the user-space address of the futex word and `val` is the value the caller expects to find there. `EAGAIN` is the standard error code meaning "try again", and `INT_MAX`, the largest int, means wake every waiter.

The man page's key sentence: the loading of the futex word's value, the comparison with the expected value, and the actual blocking "will happen atomically and will be totally ordered with respect to concurrent operations performed by other threads on the same futex word". It calls this an atomic **compare-and-block**, the waiting analogue of compare-and-swap. If the word changed after you decided to sleep, the kernel notices and refuses.

**Animation: The same race with FUTEX_WAIT**
1. Same start: T2 loads 1 and decides to wait.
2. Same race: T1 stores 0 and calls FUTEX_WAKE before T2 is queued. It returns 0 waiters woken.
3. T2 passes the value it expects, 1. The kernel atomically rereads the word, finds 0, and refuses to sleep: the call fails at once with EAGAIN.
4. T2 loops back and retries the lock, which now succeeds. The stale decision cost one cheap system call instead of a hang.

> **key:** FUTEX_WAIT says "sleep only if the word still holds the value I based my decision on". That expected-value check, done atomically by the kernel, is what makes lost wake-ups impossible.

On the kernel side, there is nothing to create or destroy. The kernel keeps internal state for a futex only while someone is waiting on it. The original design by Franke, Russell and Kirkwood (Ottawa Linux Symposium 2002) hashes the word's identity to find a wait queue; for a word in shared memory that identity is the backing page and offset, so two processes can share one futex at different virtual addresses.

**Animation: Who touches what: user space versus the kernel**
1. Uncontended: T1 locks with one CAS on a 32-bit word in its own memory. The kernel is not involved and keeps no state for it.
2. T2 finds it locked and calls FUTEX_WAIT with the word's address. The kernel hashes the address to a bucket and checks the word's value there.
3. T3 also waits on the same address and joins the same queue. The queue exists only while someone is waiting on that word.
4. T1 unlocks in user space, then calls FUTEX_WAKE with count 1. The kernel removes one waiter from the queue and makes it runnable; which one is not guaranteed.

A few facts worth knowing:

- Futex support first merged in Linux 2.5.7 with different semantics; the semantics described here date from 2.5.40.
- `FUTEX_PRIVATE_FLAG` (Linux 2.6.22) tells the kernel the futex is not shared between processes, which lets it make extra optimizations. The kernel headers provide shorthand constants such as `FUTEX_WAIT_PRIVATE` and `FUTEX_WAKE_PRIVATE`.
- `FUTEX_WAKE` gives no guarantee about *which* waiter wakes, not even by priority.
- The man page's synopsis calls it through `syscall(SYS_futex, ...)`, as the wrappers below do.

```
#include <linux/futex.h>
#include <stdint.h>
#include <sys/syscall.h>
#include <unistd.h>

static long futex_wait(uint32_t *w, uint32_t expected) {
    // Sleeps only if *w == expected, checked atomically in the kernel.
    return syscall(SYS_futex, w, FUTEX_WAIT_PRIVATE, expected, NULL);
}

static long futex_wake(uint32_t *w, int n) {
    // Returns the number of waiters actually woken.
    return syscall(SYS_futex, w, FUTEX_WAKE_PRIVATE, n);
}
```
*Thin wrappers over the raw system call, as most futex code uses them.*

> **warn:** Returning from FUTEX_WAIT does not mean the lock is yours. The call can fail with EAGAIN, be interrupted by a signal (EINTR), or wake spuriously (return as if woken although no wake was meant for this lock), and another thread may grab the lock first. Always loop and re-check the word.

**Quiz:** A waiter calls `FUTEX_WAIT(&word, 2)`, but by the time the kernel checks, `word` is 0. What happens?
A. The call returns immediately with EAGAIN and the thread does not sleep
B. The thread sleeps until the next FUTEX_WAKE
C. The kernel sets the word to 2 and then sleeps
D. The kernel wakes all other waiters on the word

*Answer:* A. The call returns immediately with EAGAIN and the thread does not sleep. FUTEX_WAIT only sleeps if the word equals the expected value at the moment the kernel checks it. A mismatch means the state changed since the caller decided to wait, so it returns EAGAIN and the caller retries in user space.

**Quiz:** Why does FUTEX_WAIT take an expected value at all, instead of simply sleeping?
A. To pick which waiter FUTEX_WAKE will wake
B. To set the futex word to that value before sleeping
C. So a wake-up that happened after the caller's check but before it was queued is not lost
D. So the kernel can store the lock state between calls

*Answer:* C. So a wake-up that happened after the caller's check but before it was queued is not lost. The waiter decided to sleep based on an earlier load. If an unlock and wake happened after that load, the word has changed, and the atomic compare in FUTEX_WAIT catches it. The kernel never stores the lock state; it just compares.

## Lesson 5: Building a mutex on a futex: the three-state lock

The simplest futex mutex is the spin lock with the spin replaced by a wait. The word is 0 (unlocked) or 1 (locked). Lock does `while swap(1) == 1 { futex_wait(&w, 1) }`. Unlock stores 0 and then calls `futex_wake(&w, 1)`.

It is correct, because the wait's expected value prevents lost wake-ups. But look at unlock: it calls `futex_wake`, a system call, *every time*, even when nobody has ever waited. Most locks in real programs are uncontended most of the time, so this is a tax on the common case.

**Predict:** How could unlock know whether anyone might be sleeping, without asking the kernel?

*Answer:* Record it in the futex word itself. Split "locked" into two states: **1 = locked, no waiters** and **2 = locked, maybe waiters**. A thread that is about to sleep first sets the word to 2. Unlock then only calls wake if it finds a 2.

This is the design from Ulrich Drepper's paper *Futexes Are Tricky*, in the swap form Bos uses, and it is what Rust's standard library uses on Linux today. The three states:

- **0**: unlocked.
- **1**: locked, no other thread waiting.
- **2**: locked, and other threads *may* be waiting.

Lock tries one CAS from 0 to 1. If that fails it swaps in 2 and sleeps with expected value 2 until a swap returns 0. Unlock swaps in 0 and calls wake only if the old value was 2.

**Animation: Stepping through the three-state lock**
1. Uncontended lock: the CAS turns 0 into 1 and succeeds. One atomic instruction, no system call.
2. Uncontended unlock: swap returns 1, not 2, so nobody can be waiting and the wake is skipped.
3. Contended: T1 holds the lock (s = 1). T2's CAS fails because s is not 0.
4. T2 swaps in 2 ("locked, maybe waiters") and gets back 1: still locked, so it must wait.
5. T2 sleeps with expected value 2. If T1 had unlocked in between, s would be 0 and this would return at once.
6. T1 unlocks. Its swap returns 2, which tells it someone may be sleeping, so it calls futex_wake for one thread.
7. T2 wakes and loops: swap(2) returns 0, so it now owns the lock. It leaves s at 2 because other sleepers may exist.

Notice that a thread that wakes up locks with `swap(2)`, not by writing 1. Drepper explains why: when it wins, it cannot know whether other threads are still asleep, and guessing wrong would be fatal. So it errs on the safe side and marks the lock contended. The price is an occasional wasted wake call.

**Predict:** Suppose the woken thread locked by setting the word to 1 instead of 2, while another thread was still asleep in the kernel. What happens at the next unlock?

*Answer:* Unlock's swap returns 1, so it skips `futex_wake`. The sleeping thread is never woken, even though the lock is now free: it can sleep forever. Writing 2 after waking is what keeps the remaining sleepers reachable.

**Animation: Three threads, one futex word: a full trace**
1. Start: unlocked (0), nobody waiting, no system calls yet.
2. T1 locks: CAS 0 to 1 succeeds. Still zero system calls.
3. T2 arrives: CAS fails, swap(2) returns 1, so T2 calls FUTEX_WAIT(&word, 2) and sleeps.
4. T3 arrives: CAS fails, swap(2) returns 2, still locked, so it sleeps too. The word stays 2: a third waiter changes nothing.
5. T1 unlocks: swap(0) returns 2, so it calls FUTEX_WAKE(&word, 1). T2 leaves the queue; the word is 0 for a moment.
6. T2 runs: swap(2) returns 0, so T2 owns the lock. It must write 2, not 1, because T3 is still asleep.
7. T2 unlocks: swap returns 2, wake one: T3 leaves the queue.
8. T3 runs: swap(2) returns 0 and T3 owns the lock, again marking it 2 because it cannot know the queue is empty.
9. T3 unlocks: swap returns 2, so it calls wake, which finds nobody. Total: 2 waits and 3 wakes, one of them wasted. Run without overlap, the same 3 threads make 0 system calls.

The trace shows the costs precisely. With overlap, the three lock/unlock pairs make **2 waits and 3 wakes**, and the last wake is unnecessary because the queue was already empty. Without overlap, they make **zero** system calls: just one CAS and one swap per pair. Drepper's cost tables give the same verdict: compared with Drepper's simpler first mutex, whose unlock always calls futex_wake, the uncontended unlock trades a system call for an atomic operation, while the contended lock pays extra atomic operations, the price of fixing that first version's bug.

**Animation: 5 million lock/unlock pairs on one thread, reported**
1. Bos's uncontended benchmark: the 2-state mutex makes a wake system call on every unlock. About 400 ms on a recent AMD machine, about 1800 ms on an older Intel one.
2. The 3-state mutex skips the wake when the old state was 1: about 40 ms and 60 ms, so 10x and 30x faster. On macOS both took about 50 ms, because the libc++ wake Bos used there already tracks waiters itself (lesson 7 shows how).

> **key:** A good futex mutex makes the uncontended path pure user space: one CAS to lock, one swap to unlock, zero system calls. The kernel is visited only when a thread really has to sleep, and unlock calls wake only if the word says someone might be sleeping.

Why wake only one thread, not all? Only one waiter can win the lock. Drepper notes that waking 100 waiters would send 99 straight back to sleep, after bouncing the futex word's cache line across every CPU. Waking one is enough, because that thread sets the word to 2 when it takes the lock, so its unlock will wake the next sleeper.

Rust's standard library adds the spin phase from lesson 2 in front of the sleep. In `lock_contended`, the slow path called when the first CAS fails, it first spins up to 100 times with a relaxed load while the state is 1. If the spin ended because the lock is free, it tries one CAS from 0 to 1. Otherwise it enters the swap(2) and wait loop, skipping the swap when the state is already 2 and spinning again after every wake-up. It stops spinning early if it sees 2, since another thread already gave up on spinning.

```
fn spin(&self) -> State {
    let mut spin = 100;
    loop {
        // Only load while spinning, to be easier on the caches.
        let state = self.futex.load(Relaxed);
        // Stop when UNLOCKED, or when CONTENDED (someone already sleeps).
        if state != LOCKED || spin == 0 {
            return state;
        }
        crate::hint::spin_loop();
        spin -= 1;
    }
}
```
*The spin phase of Rust's std futex mutex (library/std/src/sys/sync/mutex/futex.rs), lightly trimmed.*

**Animation: 4 threads hammering one lock: does spinning help? (reported)**
1. Bos's contended benchmark (4 threads, 5 million increments each). On the older Intel machine spinning before sleeping helped: 900 ms to 750 ms.
2. On the newer AMD machine it hurt: 650 ms to 800 ms. Spinning is a tuning knob whose value depends on hardware and workload, not a free win.

**Quiz:** A thread calls lock on an unlocked three-state mutex and later unlocks it, with no other thread involved. How many system calls happen?
A. One: the wake in unlock
B. Two: a wait and a wake
C. One: the CAS is a system call
D. Zero

*Answer:* D. Zero. The CAS turns 0 into 1 in user space. At unlock the swap returns 1, not 2, so the wake is skipped. Atomic instructions are not system calls; the kernel never sees an uncontended lock.

**Quiz:** Spot the bug: `unlock() { if (s.load() == 2) futex_wake(s, 1); s.store(0); }`
A. None: it is equivalent to swap(0) then checking the old value
B. A thread can set the word to 2 and sleep after the load saw 1, then the store wipes the 2 and no wake ever comes
C. It wakes too many threads
D. The store must be Acquire instead of Release

*Answer:* B. A thread can set the word to 2 and sleep after the load saw 1, then the store wipes the 2 and no wake ever comes. Reading and resetting must be one atomic swap. If the load sees 1, a waiter may swap in 2 and start sleeping before the store(0). Unlock skipped the wake, the word is now 0, and the sleeper is stranded. Also, waking before unlocking makes the woken thread find the lock still held.

## Lesson 6: Waiting for a condition: condition variables and reader-writer locks

A mutex makes threads take turns. Often a thread must instead wait until some state changes: a consumer waits until a queue is non-empty. A **condition variable** does this. `wait(mutex)` releases the mutex and sleeps, then relocks before returning; `notify_one` wakes one waiter and `notify_all` wakes them all. The OSTEP course covered how to use one; this lesson builds one on a futex, following Bos chapter 9, and then builds a reader-writer lock the same way.

The danger is the lost wake-up from lesson 4 in a new form. The waiter must give up the mutex and then sleep, and a notify that lands between the two must not be lost. The queue itself cannot be the futex word, because it is protected by the mutex, not by atomics.

Bos's trick: make the condition variable a 32-bit counter that every notify changes. `wait` reads the counter *before* unlocking the mutex, unlocks, then calls FUTEX_WAIT with the value it read. If any notify happened after the unlock, the counter differs and the wait returns at once. Rust's standard library condition variable on Linux is this design ([futex.rs](https://github.com/rust-lang/rust/blob/master/library/std/src/sys/sync/condvar/futex.rs)).

```
pub struct Condvar { counter: AtomicU32 }

impl Condvar {
    pub fn notify_one(&self) {
        self.counter.fetch_add(1, Relaxed);   // every notify changes it
        wake_one(&self.counter);
    }
    pub fn notify_all(&self) {
        self.counter.fetch_add(1, Relaxed);
        wake_all(&self.counter);
    }
    pub fn wait<'a, T>(&self, guard: MutexGuard<'a, T>) -> MutexGuard<'a, T> {
        let counter_value = self.counter.load(Relaxed); // before unlocking
        let mutex = guard.mutex;
        drop(guard);                                    // unlock
        wait(&self.counter, counter_value);  // sleeps only if unchanged
        mutex.lock()
    }
}
```
*Bos's minimal condition variable (Rust Atomics and Locks, ch. 9). wait and wake_one/wake_all are the futex-style calls.*

**Animation: The notify that slips in before the sleep**
1. The consumer holds the mutex, sees the queue empty and decides to wait. Still holding the mutex, it reads the condition variable's counter: 7.
2. It unlocks the mutex. Before it reaches the kernel, the producer locks the mutex, pushes an item and unlocks.
3. The producer notifies: the counter goes from 7 to 8, and FUTEX_WAKE finds nobody asleep yet. With a plain sleep and wake, this signal would now be lost.
4. The consumer calls FUTEX_WAIT(&counter, 7). The kernel rereads 8, which is not 7, so it returns at once. The consumer relocks the mutex and finds the item.

Why is Relaxed enough for the counter? The waiter reads it while holding the mutex, and a notifier changes the data under the same mutex before notifying, so the mutex's happens-before edge guarantees the waiter's read sees the value from *before* that notify's increment. Whether the later FUTEX_WAIT sees 7 or 8 does not matter: the kernel compares and blocks atomically, so it either refuses to sleep or sleeps in time to be woken. (Acquire and release themselves are the memory-ordering course's topic.)

> **key:** A condition variable never stores "a signal happened". It stores a counter that changes on every notify, read while the mutex is held and passed as FUTEX_WAIT's expected value. Any notify after that moment changes the counter, so it cannot be lost.

Returning from `wait` does not mean the condition holds. The futex wait can return spuriously. Bos also points out that a notify landing while one waiter sits between its load and its sleep stops that waiter from sleeping *and* wakes a second one. And between waking and relocking, another thread can take the item. So callers always loop: `while (queue empty) wait(...)`, the rule from OSTEP.

To see how often this happens, the same design was written in C on macOS's futex-like `os_sync_wait_on_address`, which Apple's header describes as an atomic compare-and-wait meant for building condition variables and semaphores. One producer pushed 200,000 items to two consumers. In 5 runs, between 4,409 and 7,361 of the 83,213 to 91,474 returns from wait (about 5 to 9 percent; the share moves with machine load) found the queue still empty. Every item was consumed every time.

```
// The same condition variable in C on macOS's os_sync_wait_on_address
typedef struct { atomic_uint c; } cond_t;

static void cwait(cond_t *cv, mutex_t *m) {
  uint32_t v = atomic_load_explicit(&cv->c, memory_order_relaxed); // under m
  munlock(m);
  os_sync_wait_on_address(&cv->c, v, 4, OS_SYNC_WAIT_ON_ADDRESS_NONE);
  mlock(m);
}
static void cnotify_one(cond_t *cv) {
  atomic_fetch_add_explicit(&cv->c, 1, memory_order_relaxed);
  os_sync_wake_by_address_any(&cv->c, 4, OS_SYNC_WAKE_BY_ADDRESS_NONE);
}

// consumer: the loop is required
mlock(&M);
while (items == 0) { waits++; cwait(&NOT_EMPTY, &M); if (items == 0) empty_returns++; }
items--;
munlock(&M);
```
*The C port used for the measurement; mutex_t, mlock and munlock are lesson 5's three-state mutex on the same call. With if instead of while, each of those thousands of empty returns would pop from an empty queue.*

**Quiz:** Spot the bug: `lock(m); if (queue_empty()) wait(cv, m); item = pop(); unlock(m);` with two consumer threads.
A. Nothing: wait relocks the mutex before returning
B. notify_one must be called while holding the mutex
C. wait can return while the queue is still empty (a spurious or stolen wake-up), and pop then runs on an empty queue
D. The counter can overflow after 4 billion notifies

*Answer:* C. wait can return while the queue is still empty (a spurious or stolen wake-up), and pop then runs on an empty queue. wait returning only means "look again". Another consumer may have taken the item between the wake-up and the relock, or the wait returned spuriously. The fix is while instead of if. The counter overflow is real but negligible: it needs exactly 2^32 missed notifies in a tiny window.

`notify_all` has its own cost. All the woken waiters immediately try to lock the same mutex, one wins and the rest block again: the **thundering herd**. Linux's `FUTEX_CMP_REQUEUE` avoids it. It checks that the condvar's futex word still holds an expected value (if not, it fails with EAGAIN), wakes at most `val` waiters (typically 0 or 1), and moves up to `val2` of the rest onto the wait queue of a second futex word, the mutex's, without waking them. It arrived in Linux 2.6.7 as a replacement for the older `FUTEX_REQUEUE`, because the value check closes races.

**Animation: notify_all: wake the herd, or requeue it**
1. Three threads, W1 to W3, sleep on the condition variable's futex word. The mutex is free and its futex queue is empty.
2. FUTEX_WAKE with INT_MAX wakes all three. They race for the mutex; one wins and two block on the mutex's futex at once. Three wake-ups, two wasted: the thundering herd.
3. FUTEX_CMP_REQUEUE instead: check the condvar word still holds the expected value, wake 1 waiter, and move the rest onto the mutex's queue without waking them.
4. When W1 unlocks the mutex, the mutex's normal unlock wakes W2, and later W3. Each thread wakes once, exactly when it can get the lock.

> **warn:** Requeueing is subtle. A requeued thread later wakes from the mutex's futex, so it must lock with state 2 ("maybe waiters"), not the normal path, or it can strand the next sleeper; and the condvar must know which mutex its waiters use. Many skip it: glibc's current [pthread_cond_broadcast](https://github.com/bminor/glibc/blob/master/nptl/pthread_cond_broadcast.c) just calls futex_wake with INT_MAX, as does Rust's notify_all.

A **reader-writer lock** (rwlock) lets many readers hold it at once, or one writer alone. Bos's minimal version is one 32-bit state: the number of readers, or `u32::MAX` when write-locked. A reader CASes the state from s to s + 1 unless it is MAX, in which case it waits on the word. A writer CASes 0 to MAX, otherwise it waits with the value it saw. The last reader out (1 to 0) wakes one writer; a writer's unlock wakes everyone, since it cannot tell waiting readers from writers.

The flaw: if readers keep overlapping, the count never reaches 0 and a writer waits forever. This is **writer starvation**.

Bos's fix stores twice the reader count plus 1 if a writer is waiting. New readers may enter only while the state is even. A waiting writer makes it odd, so new readers queue up, the current ones drain, and the last one out (3 to 1) wakes the writer. The writer sleeps on a separate `writer_wake_counter`, so the reader count changing does not keep waking it.

**Animation: Writer-waiting bit: state = 2 x readers, plus 1 if a writer waits**
1. Bos's starvation-free version. State 0: unlocked. Even states let readers in; odd states make new readers wait. Write-locked is u32::MAX, shown as MAX.
2. R1 and R2 read-lock: each CAS adds 2, so the state goes 0 to 2 to 4. Two readers hold the lock at once.
3. Writer W arrives. State 4 is above 1, so W cannot lock yet. It sets the low bit, 4 to 5, then sleeps on a separate writer_wake_counter.
4. R1 unlocks (5 to 3) and at once wants to read again. State 3 is odd, so R1 must wait. In the naive lock it would walk straight back in.
5. R2 unlocks: its fetch_sub sees 3 and leaves 1, so it was the last reader with a writer waiting. It bumps writer_wake_counter and wakes W.
6. W changes 1 to MAX and owns the lock. R1 keeps waiting.
7. W unlocks: it stores 0, bumps writer_wake_counter for any other writer and wakes all waiters on the state. R1 reads again: 0 to 2.

Both versions were ported to C on `os_sync_wait_on_address` and tested with three reader threads that hold the read lock for a short spin and immediately take it again, so their holds overlap, and a writer that arrives after 20 ms. Five runs of each. These ports are for teaching: Apple's header recommends os_unfair_lock or pthread mutexes for real locks, because os_sync_wait_on_address gives no priority-inversion avoidance.

**Animation: Time for a writer to get in while 3 readers overlap**
1. Five runs each. Naive: in every run the writer was still waiting when the test stopped the readers at 1,000 ms. With the bit, it got in within 2 ms every time (the test polls every millisecond).

One more futex tool: Linux 5.16 added `futex_waitv`, which waits on several futex words at once (up to `FUTEX_WAITV_MAX`). It checks every word against its expected value, failing with EAGAIN on any mismatch, then sleeps until any one of them is woken and returns the index of one woken entry. It lets a thread wait for "whichever of these changes first" without one thread per word. Newer kernels also offer standalone `futex_wait`, `futex_wake` and `futex_requeue` system calls (the futex2 interface, with flags for the word's size and NUMA node); the classic `futex()` call is still what glibc and Rust use.

**Quiz:** Readers R1 and R2 hold a reader-writer lock and writer W is waiting. Reader R3 now arrives. Under Bos's naive design and under the writer-waiting-bit design, does R3 get in before W?
A. Naive: yes, R3 joins at once. Writer-bit: no, the state is odd, so R3 waits until W has had its turn
B. Both: yes, readers never wait for writers
C. Both: no, a waiting writer always blocks new readers
D. Naive: no. Writer-bit: yes

*Answer:* A. Naive: yes, R3 joins at once. Writer-bit: no, the state is odd, so R3 waits until W has had its turn. The naive state is just a reader count, and a reader only waits on MAX, so R3 increments 2 to 3 and joins, which is how a stream of readers starves W. With the bit, W made the state odd (2 x 2 + 1 = 5), and readers may only enter on even states.

## Lesson 7: Locks in real systems: kernels, priorities and choices

The pattern you built, a fast atomic path plus a bounded spin plus a sleep, is everywhere. Inside the Linux kernel, `struct mutex` keeps the owning task pointer (the kernel calls each thread a task) in an atomic `owner` field (NULL when free) and has three acquisition paths, described in the kernel's mutex design document.

Two names in the figure: `cmpxchg` is the kernel's compare-and-swap, named after the x86 compare-and-exchange instruction. An **MCS queue** is lesson 3's queue lock: each spinner waits on a flag in its own node, so a release disturbs only the next one in line.

**Animation: The Linux kernel mutex: three ways to acquire**
1. Fastpath: one cmpxchg swaps the owner field from NULL (0) to the current task pointer. Uncontended locking is a single atomic, just like a futex mutex.
2. Midpath: if the owner is currently running on another CPU, it will probably release soon, so spin. Spinners line up in an MCS queue so only one competes and each spins on its own cache line.
3. Slowpath: if the owner is not running or this task needs to reschedule, stop spinning, join the wait queue and sleep until unlock wakes it.

The kernel docs say this optimistic spinning is what makes its mutexes "more practically a hybrid type", and that it significantly improved a number of workloads. The spin condition is smarter than a fixed count: spin only while the owner is actually running on a CPU. That directly addresses lesson 2's failure mode, which user space cannot see as easily.

The kernel also has true **spin locks** (`spinlock_t`, `raw_spinlock_t`), and their rules show when spinning is the only option:

- Spinning locks implicitly **disable preemption** while held, so a holder cannot be scheduled away, which removes the preempted-holder problem on bare metal.
- Variants such as `spin_lock_irqsave()` also disable interrupts, for data shared with interrupt handlers.
- Sleeping locks (`mutex`, `rw_semaphore` for reader-writer locking, ...) can only be taken in preemptible task context, meaning code running on behalf of a thread rather than in an interrupt handler. An interrupt handler cannot sleep, so it must use a spin lock.

On PREEMPT_RT kernels, the real-time configuration of Linux that makes almost all kernel code preemptible, `spinlock_t` itself becomes a sleeping lock built on RT-mutexes (real-time mutexes, which support the priority inheritance described below).

> **warn:** User-space spin locks lack the kernel's guarantee. A user thread cannot disable preemption, so a pure spin lock in an application can always spin against a preempted holder. Prefer the platform mutex, which already spins briefly before sleeping.

**Priority inversion** is the other classic failure. A high-priority task waits for a lock held by a low-priority task, and, under strict real-time priorities, a medium-priority task keeps preempting the low one, so the lock is never released. The futex man page describes Linux's answer, **priority-inheritance (PI) futexes**: while a high-priority task is blocked on the lock, the holder temporarily runs at that higher priority. PI futexes use a different protocol (`FUTEX_LOCK_PI`, with the owner's thread ID stored in the word) so the kernel knows who to boost.

**Animation: Priority inversion on one CPU, without and with inheritance**
1. Simplified model after the kernel's RT-mutex design doc. Low-priority C takes lock L and works. At 1 ms high-priority A wakes and preempts it.
2. At 1.5 ms A tries to take L, which C holds, and blocks. C resumes to finish its critical section, which needs 1 more ms.
3. Without PI: at 2 ms medium-priority B wakes, outranks C and preempts it. B is a CPU hog, so C never finishes and A, the most important task, waits with no bound.
4. With PI: C inherited A's priority when A blocked, so B cannot preempt it. C finishes at 2.5 ms, drops back to low priority on unlock, A takes L and runs, and B runs only after A.

**Predict:** FUTEX_WAKE(&w, 1) wakes thread T2. Before T2 runs, a brand-new thread T4 calls lock on the now-unlocked mutex. With lesson 5's three-state code, who gets the lock?

*Answer:* Most likely **T4**. The word is 0, so T4's fast-path CAS from 0 to 1 succeeds while T2 is still being scheduled. T2 then finds the lock taken, swaps in 2 and sleeps again. This **barging** is allowed by the code and is good for throughput (the lock is never idle while a woken thread wakes up), but it means the lock is not FIFO-fair (first in, first out) and a waiter can be overtaken repeatedly.

The futex system call started on Linux, but most systems now have a similar wait and wake on an address. [Bos](https://marabos.nl/atomics/os-primitives.html) lists Windows (`WaitOnAddress`, since Windows 8 in 2012), FreeBSD (`_umtx_op`), and NetBSD and OpenBSD, which have a futex system call of their own. Apple added a public C function, `os_sync_wait_on_address`, in macOS 14.4. On Linux, most programs never call `futex()` directly: glibc's NPTL (Native POSIX Thread Library) builds `pthread_mutex_t`, the POSIX threads mutex, and condition variables (lesson 6 built one) on it (its internal [lowlevellock.h](https://github.com/bminor/glibc/blob/master/sysdeps/nptl/lowlevellock.h) documents the same states: 0, 1, and greater than 1), and Rust's `std::sync::Mutex` uses the three-state futex lock from lesson 5.

The same wait-on-address idea is exposed portably. C++20's `std::atomic<T>::wait(old)` blocks while the value still equals old, and `notify_one`/`notify_all` wake waiters. LLVM's libc++ implements wait as spin-then-park: it polls the value 64 times, keeps polling until about 4 microseconds have passed, then parks with the platform call: `FUTEX_WAIT_PRIVATE` on Linux, `os_sync_wait_on_address` on Apple systems when built for macOS 14.4 or later (the private `__ulock_wait` otherwise), `_umtx_op` on FreeBSD and `WaitOnAddress` on Windows ([atomic.cpp](https://github.com/llvm/llvm-project/blob/main/libcxx/src/atomic.cpp)). Like the three-state mutex, it counts waiters (in a 256-entry table hashed by address) and skips the wake system call when the count is 0.

> **key:** Choosing a lock: in application code use the standard mutex, which is already uncontended-fast and spin-then-sleep. Reach for a pure spin lock only where the holder cannot be preempted and sections are tiny, as in a kernel with preemption disabled. Reduce contention itself (shorter sections, or sharding: splitting the data into parts that each have their own lock) before tuning spin counts.

**Quiz:** Kernel code running in an interrupt handler needs to protect a counter shared with a normal kernel thread. Which lock fits?
A. struct mutex, because it spins optimistically first
B. A futex
C. A spin lock taken with interrupts disabled (for example spin_lock_irqsave) on the thread side
D. No lock: interrupts cannot run concurrently with threads

*Answer:* C. A spin lock taken with interrupts disabled (for example spin_lock_irqsave) on the thread side. Interrupt handlers cannot sleep, so sleeping locks like mutex are out. The thread side must also disable interrupts while holding the spin lock, or the interrupt could fire on the same CPU and spin forever on a lock its own CPU holds.

**Quiz:** A real-time audio thread at high priority sometimes misses deadlines waiting on a mutex held by a low-priority logging thread, while medium-priority work is busy. What directly targets this?
A. Increase the mutex's spin count
B. Wake all waiters on every unlock
C. Use a priority-inheritance mutex, such as one built on PI futexes
D. Switch to FUTEX_PRIVATE_FLAG

*Answer:* C. Use a priority-inheritance mutex, such as one built on PI futexes. This is priority inversion. With priority inheritance the logging thread temporarily runs at the audio thread's priority while holding the lock, so the medium-priority work cannot starve it. More spinning only burns more CPU at high priority.

## Lesson 8: Finding and fixing lock contention in a running program

A small service keeps a hash map of 20,000 keys behind one pthread mutex. Each put formats a value, allocates a node and links it in. On one thread it does 1.59 million puts per second. With four threads it does 0.45 million: adding threads made it 3.5 times *slower*. Which lock is the problem, how bad is it, and what is the fix? This lesson measures that case end to end.

For each lock you want three numbers: how often an acquisition had to wait (**contended** count), how long all those waits added up to (**total wait**), and the longest single wait (**max wait**). Total wait is the one that matters most: it is the time threads spent doing nothing. A lock that is rarely contended can still cost the most if each wait is long, as the measurement below shows.

On Linux, `perf lock contention` collects these. With `-b` it uses BPF (small programs the kernel runs at hook points) attached to the kernel's `contention_begin` and `contention_end` tracepoints (fixed hook points compiled into the kernel), so nothing needs recompiling. It sorts by total wait by default; `-t` splits by thread and `-o` by lock owner. Its lock types (spinlock, mutex, rwsem, rwlock and more) are the kernel's, so it measures kernel locks. A contended *user-space* mutex shows up instead as threads blocked in the futex system call, which an off-CPU profile (a record of where threads were blocked rather than running) shows; the perf-flame-graphs course, outside this course's prerequisites, builds one.

```
# Linux only, not run here. Needs perf
# permissions (root or a low perf_event_paranoid).
perf lock contention -a -b -- sleep 5   # kernel locks system wide, sorted by total wait
perf lock contention -b -t -p 1234      # per thread, for process 1234
perf lock contention -b -o -p 1234      # by lock owner (needs -b)

# columns: contended  total wait  max wait  avg wait  type  caller
```
*perf lock contention options, from the perf-lock(1) man page and perf's source. Not run here.*

For a user-space lock you can also count contention yourself, the way the benchmark below does: try the lock first, and only if that fails, time the blocking lock. When the try succeeds nothing is recorded; every contended acquisition is recorded with how long it waited.

```
// Count contention yourself: try first, time only the slow path
static void lock_counted(pthread_mutex_t *m, stat_t *s) {
  if (pthread_mutex_trylock(m) == 0) return;          // got it: not contended
  uint64_t t0 = mach_absolute_time();
  pthread_mutex_lock(m);                              // had to wait
  uint64_t d = mach_absolute_time() - t0;
  s->contended++; s->wait_ticks += d;
  if (d > s->max_ticks) s->max_ticks = d;
}

static void put(uint64_t k, stat_t *s) {
  unsigned b = bucket_of(k);
  pthread_mutex_t *m = &locks[nlocks == 1 ? 0 : b % nlocks];  // 1 or 16 locks
  char v[64]; node *fresh = NULL;
  if (!work_inside) { make_value(v, k); fresh = malloc(sizeof(node)); }
  lock_counted(m, s);
  node *n = find(b, k);
  if (work_inside) { make_value(v, k); if (!n) fresh = malloc(sizeof(node)); }
  if (n) memcpy(n->val, v, 64); else { link_new(b, fresh, k, v); fresh = NULL; }
  pthread_mutex_unlock(m);
  free(fresh);                                        // unused if key existed
}
```
*The measured program (C, pthread mutexes, 4 threads, 0.3 s per run). make_value stands in for formatting and allocation.*

The single lock with the work inside, median of 5 runs: only 7.5 percent of acquisitions (6.6 to 8.2) found the lock busy, yet each thread spent about 228 of its 300 ms waiting. The average contended wait was about 87 microseconds and the worst about 1.4 ms. The contended count alone would have looked harmless; the total wait shows three quarters of the time going nowhere. That is why perf sorts by total wait.

**Animation: Puts per second into one hash map**
1. Each put formats a value and allocates a node inside the lock. One thread: 1.59 M/s. Four threads on one lock: 0.45 M/s, slower than one thread. Median of 5 runs of 0.3 s each, shared machine.
2. Fix 1, shorten the critical section: format and allocate before locking, lock only to find and link. Same single lock: 5.49 M/s (5.10 to 5.54), 12x better.
3. Fix 2, stripe the lock: 16 locks picked by key hash, work still inside: 2.99 M/s. Both fixes: 5.71 M/s, barely above fix 1 alone, because the lock was no longer the bottleneck.

The fixes, in the order to try them:

1. **Shorten the critical section.** Move allocation, formatting, I/O and logging out; lock only to read or link. Here that alone gave 12x, and total wait fell from 228 ms to about 12 ms per thread.
2. **Shard or stripe the lock**: N locks, each guarding the keys whose hash maps to it. With 16 stripes and the work still inside, 2.99 M/s.
3. **A reader-writer lock** if reads dominate (lesson 6). A read lock is still an atomic write to the lock's state, so very short read sections still move its cache line between cores (the false-sharing course prices this).
4. **Change the structure**: per-thread data merged later, or a lock-free structure (the lock-free stacks and queues course, which builds on memory ordering).

> **key:** Measure total wait per lock, not just how often it was contended. Then shrink what happens under the lock before adding locks: here moving work out of the critical section beat 16-way sharding, and sharding added little once the section was short.

Adding locks adds a new hazard. Once data is sharded, some operations need two locks at once, such as moving a key between shards. Two threads that take two locks in opposite orders can **deadlock**: each holds one and waits forever for the other. The OSTEP course covers the four conditions that must all hold for deadlock (the Coffman conditions) and the standard cure, a single global lock order.

**Animation: Two shard locks taken in opposite orders**
1. T1 moves a key from shard 3 to shard 7, so it locks shard 3 first. At the same moment T2, moving a key the other way, locks shard 7.
2. Each now asks for the lock the other holds. Each waits for the other to unlock, which it never will: a deadlock.
3. The fix is one global order: always lock the lower shard number first. T2 must then also start with shard 3, so one of them waits there before holding anything, and no cycle can form.

Tools find order bugs before they hang production. Linux's **lockdep** groups locks into classes (one class for the lock in every inode, say) and records every order in which classes are taken. It reports an inverse order even if no deadlock happened, and its documentation says any single-task locking sequence that occurs at least once is enough for it to prove that no combination of those sequences can deadlock. In user space, ThreadSanitizer reports a lock-order-inversion (potential deadlock) in the same spirit; the concurrency-testing course, which comes after this one, covers it. A two-lock test under Apple clang's ThreadSanitizer printed no such report, even with TSAN_OPTIONS=detect_deadlocks=1, so run that check on Linux.

One last failure: a process dies while holding a lock in shared memory. A default mutex (`PTHREAD_MUTEX_STALLED`) then stays locked forever. With `PTHREAD_MUTEX_ROBUST`, the next `pthread_mutex_lock` succeeds but returns `EOWNERDEAD`; the new owner must repair the data and call `pthread_mutex_consistent`, or after its unlock the mutex is permanently unusable (`ENOTRECOVERABLE`).

Underneath are **robust futexes**. A robust futex word holds the owner's thread ID, with `FUTEX_WAITERS` (0x80000000) set when someone waits. glibc keeps a per-thread list of held robust locks and registers it once with `set_robust_list`. At thread exit the kernel walks the list, sets `FUTEX_OWNER_DIED` (0x40000000) in each lock still held and wakes one waiter. The macOS SDK does not declare the robust attribute at all.

**Quiz:** A Linux service is slow. Lock A shows 310,000 contended acquisitions and 88 ms total wait; lock B shows 9,200 contended acquisitions, 410 ms total wait and a 1.1 ms max wait (hypothetical numbers). What should you do first?
A. Fix A first: it is contended 30 times more often
B. Look at what B's holders do while holding it and move that work out
C. Shard both locks 16 ways right away
D. Raise the mutex spin count so waiters on B spin longer

*Answer:* B. Look at what B's holders do while holding it and move that work out. B costs almost 5 times more waiting in total, and its long average and max waits (about 45 microseconds, up to 1.1 ms) say holders do slow work inside. Shortening that section is the cheapest large win. Spinning longer would burn CPU through millisecond waits; sharding may be needed later, but measure after the first fix.

**Quiz:** Your sharded map has a `move(key, from, to)` that locks shard `from`, then shard `to`. Under load it occasionally hangs forever. What is the standard fix?
A. Use a recursive mutex so a thread can lock a shard twice
B. Wake all waiters on every unlock
C. Add a short sleep between taking the two locks
D. Always lock the two shards in a fixed global order, such as lower index first

*Answer:* D. Always lock the two shards in a fixed global order, such as lower index first. Two concurrent moves in opposite directions each hold one shard and wait for the other: a lock-order cycle. If every thread takes the lower-numbered shard first, a cycle cannot form. Sleeping only makes it rarer, and recursion does not help with two different locks. Also take care when from equals to: lock it once.

## Sources

- [futex(2), Linux manual page](https://man7.org/linux/man-pages/man2/futex.2.html)
- [FUTEX_WAIT(2const), Linux manual page](https://man7.org/linux/man-pages/man2/FUTEX_WAIT.2const.html)
- [futex(7), Linux manual page](https://man7.org/linux/man-pages/man7/futex.7.html)
- [Ulrich Drepper, Futexes Are Tricky](https://www.akkadia.org/drepper/futex.pdf)
- [Franke, Russell, Kirkwood: Fuss, Futexes and Furwocks (OLS 2002)](https://www.kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf)
- [Mara Bos, Rust Atomics and Locks, ch. 4: Building Our Own Spin Lock](https://marabos.nl/atomics/building-spinlock.html)
- [Mara Bos, Rust Atomics and Locks, ch. 7: Understanding the Processor](https://marabos.nl/atomics/hardware.html)
- [Mara Bos, Rust Atomics and Locks, ch. 9: Building Our Own Locks](https://marabos.nl/atomics/building-locks.html)
- [Rust std futex mutex source (futex.rs)](https://github.com/rust-lang/rust/blob/master/library/std/src/sys/sync/mutex/futex.rs)
- [Rust docs: std::hint::spin_loop](https://doc.rust-lang.org/std/hint/fn.spin_loop.html)
- [Linux kernel docs: Generic Mutex Subsystem](https://docs.kernel.org/locking/mutex-design.html)
- [Linux kernel docs: Lock types and their rules](https://docs.kernel.org/locking/locktypes.html)
- [Mellor-Crummey and Scott: Algorithms for Scalable Synchronization on Shared-Memory Multiprocessors (1991)](https://www.cs.rochester.edu/u/scott/papers/1991_TOCS_synch.pdf)
- [LWN: Ticket spinlocks (2008)](https://lwn.net/Articles/267968/)
- [LWN: MCS locks and qspinlocks (2014)](https://lwn.net/Articles/590243/)
- [Linux source: kernel/locking/qspinlock.c](https://github.com/torvalds/linux/blob/master/kernel/locking/qspinlock.c)
- [FUTEX_CMP_REQUEUE(2const), Linux manual page](https://man7.org/linux/man-pages/man2/FUTEX_CMP_REQUEUE.2const.html)
- [futex_waitv(2), Linux manual page](https://man7.org/linux/man-pages/man2/futex_waitv.2.html)
- [Linux kernel docs: RT-mutex implementation design](https://docs.kernel.org/locking/rt-mutex-design.html)
- [perf-lock(1), Linux manual page](https://man7.org/linux/man-pages/man1/perf-lock.1.html)
- [Linux kernel docs: Runtime locking correctness validator (lockdep)](https://docs.kernel.org/locking/lockdep-design.html)
- [Linux kernel docs: robust futexes](https://docs.kernel.org/locking/robust-futexes.html)
- [pthread_mutexattr_setrobust(3), Linux manual page](https://man7.org/linux/man-pages/man3/pthread_mutexattr_setrobust.3.html)
- [LLVM libc++ source: atomic wait and notify (atomic.cpp)](https://github.com/llvm/llvm-project/blob/main/libcxx/src/atomic.cpp)
