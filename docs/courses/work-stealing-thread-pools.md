# Work stealing and thread pools

How thread pools keep every core busy: per-worker deques, continuation and child stealing, the Chase-Lev deque, Tokio and Go run queues, parking without lost wakeups, blocking, and a pool you build and measure.

Concurrency and memory · Advanced · 8 lessons · about 112 minutes · https://devdump.katkode.com/courses/work-stealing-thread-pools

Why it matters: Work-stealing deques are lock-free and pools park threads on futexes.

Prerequisites: [Lock-free stacks and queues: Treiber, Michael-Scott, Vyukov](https://devdump.katkode.com/courses/lock-free-stacks-queues.md), [Mutexes, spinlocks and futexes: how locks really wait](https://devdump.katkode.com/courses/mutex-spinlock-futex.md)

## What you will learn

- Explain why one locked queue caps pool throughput and static sharding wastes cores on uneven work
- Compute speedup bounds from work and span and state when the work-stealing bounds hold
- Compare continuation and child stealing and explain what a worker does at a join whose child was stolen
- Trace Chase-Lev push, take and steal, including the last-task CAS race and why take needs a full fence
- Describe Tokio and Go run queues: 256-slot rings, steal half, LIFO slot, global queue checks
- Explain how searching counts and StoreLoad barriers prevent thundering herds and lost wakeups
- Size a pool with Little's law and pick block_in_place, spawn_blocking or ManagedBlocker for a blocking task
- Build a work-stealing pool on crossbeam-deque and measure grain size and scaling against a locked queue

## Lesson 1: Why a pool needs more than one shared queue

A **thread pool** is a fixed set of worker threads created once and reused for many small jobs called **tasks** (a task is just a function plus its data). From the threads course you know that creating a thread costs a system call and a stack, so paying that per task is wasteful. A pool pays it once.

The question for this course is how the workers find their next task. The answer decides whether 64 cores give you 64 times the throughput or barely more than one.

The obvious design is one shared queue protected by a mutex. Every submit locks it to push, every worker locks it to pop. From the mutex course you know what happens under contention: only one thread is inside at a time, the lock's cache line bounces between cores, and losers end up sleeping on a futex.

That makes the queue a serial section. If each queue operation holds the lock for $c$ microseconds, the whole pool can never hand out more than $1/c$ tasks per microsecond, no matter how many workers you add.

Two more numbers say where it bites: $s$, the time to run one task, and $P$, the number of workers. Each worker spends $c$ in the queue and then $s$ running its task, so it asks for a new task every $s + c$ microseconds, a rate of $1/(s+c)$. $P$ workers ask for $P/(s+c)$ tasks per microsecond, while the queue can supply at most $1/c$. Demand meets supply when $P/(s+c) = 1/c$, that is at the knee $P = (s+c)/c$. With 1 microsecond tasks and $c = 0.2$, the knee is $1.2/0.2 = 6$ workers and the cap is $1/0.2 = 5$ tasks per microsecond; past 6 workers, extra workers only wait.

**Animation: Throughput: one locked queue vs per-worker queues**
1. Simplified model with made-up but plausible costs: 1 microsecond tasks and 0.2 microseconds of serialized queue work. The shared queue caps at 1/c = 5 tasks per microsecond once P passes (s+c)/c = 6 workers.
2. With 10 microseconds tasks the cap is still 5 per microsecond, but 32 workers only demand about 3.1 per microsecond, so one queue is fine. Contention bites when tasks are short.
3. Halve both costs: the cap doubles to 1/c = 10 per microsecond, but the knee stays at P = (0.5 + 0.1)/0.1 = 6, because the ratio s/c sets how many workers one queue can feed. Per-worker queues keep scaling.

> **warn:** Misconception: more workers always means more throughput. With one locked queue, past the knee extra workers only add waiters on the same lock and the same cache line. The model here is deliberately simple, but the cap of 1/c is real for any serial section.

The fix is to **shard**: give each worker its own queue so the common path touches no shared lock. But a static split has its own failure. Suppose 12 tasks arrive and are dealt round-robin to 4 workers. Tasks t0, t4 and t8 take 8, 7 and 6 ms; the other nine take 1 ms each, 30 ms of work in total.

**Predict:** Round-robin puts t0, t4 and t8 all on worker 0. With no way to move tasks, when does the last task finish, and what would a perfect split of 30 ms over 4 workers give?

*Answer:* Worker 0 runs 8 + 7 + 6 = **21 ms** while workers 1 to 3 finish their three 1 ms tasks at 3 ms and then sit idle for 18 ms. A perfect split would be 30 / 4 = 7.5 ms, and no schedule can beat 8 ms because t0 alone takes 8. Static sharding wastes most of the machine whenever task sizes are uneven, which is the normal case.

**Animation: Static sharding vs work stealing on 12 uneven tasks**
1. Static round-robin: worker 0 owns the three big tasks and finishes at 21 ms. Workers 1 to 3 are idle from 3 ms on.
2. Work stealing: each worker pops its newest task first. At 3 ms workers 1 and 2 run dry and steal the oldest tasks (t0, t4) from worker 0. Everything ends at 11 ms.
3. Stealing is not optimal: the lower bound is 8 ms (t0 alone), and 11 ms reflects the thieves starting late. Simplified: thieves here pick the fullest queue; real pools pick victims at random.

**Work stealing** combines both ideas. Each worker owns a **deque** (double-ended queue) of tasks. The owner pushes and pops at one end, the **bottom**. A worker whose deque is empty becomes a **thief**: it picks another worker (the **victim**) and takes a task from the other end, the **top**.

Under load every worker stays on its own deque, so there is almost no sharing. Only when a worker runs dry does it touch someone else's data. Blumofe and Leiserson proved this scheme efficient for Cilk-style programs in the Journal of the ACM (JACM) in 1999. Cilk is an MIT extension of C in which a function can *spawn* a call to run in parallel and later *sync* to wait for it, the fork-join pattern of the next lesson. Arora, Blumofe and Plaxton made the deque non-blocking (1998), and Chase and Lev made it growable (2005).

> **key:** Work stealing moves the cost of load balancing onto idle workers. Busy workers pay almost nothing; the worker with nothing to do is the one that goes looking.

**Quiz:** A pool runs 8 workers on 2 microseconds tasks, and its single locked queue costs 0.5 microseconds of serialized work per task. Using the lesson's model, about how many workers can the queue keep busy?
A. All 8, since 2 us tasks are much longer than 0.5 us
B. About 5, since (s + c)/c = 2.5/0.5 = 5
C. About 2, since only one thread can hold the lock
D. About 4, since half the time is spent in the queue

*Answer:* B. About 5, since (s + c)/c = 2.5/0.5 = 5. The queue hands out at most 1/c = 2 tasks per microsecond, and each worker consumes 1/(s+c) = 0.4 tasks per microsecond, so the queue saturates at 2/0.4 = 5 workers. The other 3 mostly wait on the lock.

**Quiz:** Which workload gains the most from work stealing over static per-worker queues?
A. Millions of identical 1 ms tasks dealt evenly to workers
B. A single long task that cannot be split
C. Tasks that each hold a global lock for their whole run
D. A recursive divide-and-conquer job whose subproblems vary wildly in size

*Answer:* D. A recursive divide-and-conquer job whose subproblems vary wildly in size. Stealing fixes imbalance. Evenly dealt identical tasks have none, one unsplittable task cannot be shared, and a global lock serializes everything anyway. Uneven recursive work is exactly where idle workers find something to steal.

## Lesson 2: Owner pops newest, thief steals oldest: why the ends matter

Most work-stealing pools run **fork-join** code: a task splits its problem, runs the pieces in parallel, then waits for them. Rayon, a widely used data-parallelism library for Rust, provides `join(a, b)`, the canonical API. Its documentation describes what happens inside a worker: the worker starts running closure `a` itself and meanwhile **advertises** `b` on its deque so another thread may steal it. When `a` finishes, the worker runs `b` itself unless it was stolen, in which case it looks for other work while waiting for the thief.

```
fn fib(n: u64) -> u64 {
    if n < 2 {
        return n;
    }
    // push fib(n - 2) onto my deque, run fib(n - 1) myself
    let (a, b) = rayon::join(|| fib(n - 1), || fib(n - 2));
    a + b
}
```
*A toy fork-join program (real code would stop splitting below a size threshold). Every call except the leaves pushes one task.*

Count the work in each pending task as the number of `fib` calls it will make: 1 for `fib(0)` and `fib(1)`, 3 for `fib(2)`, 5 for `fib(3)`, 9 for `fib(4)`, 15 for `fib(5)`. Watch worker 0's deque while it computes `fib(5)` alone, then a thief arrives.

**Animation: Worker 0's deque while computing fib(5)**
1. Worker 0 starts fib(5). The deque is empty: top equals bottom.
2. join(fib(4), fib(3)): push f(3) at the bottom, run fib(4) right away. f(3) is worth 5 calls.
3. Inside fib(4): push f(2) (3 calls), run fib(3).
4. Two more levels push f(1) and f(0). Worker 0 is now running the leaf fib(1). Older entries sit near the top and are bigger: 5, 3, 1, 1 calls.
5. A thief steals from the top and gets f(3): 5 of the 15 calls in one steal. top moves up by one; the owner never touched that end.
6. Worker 0 finishes its leaf and pops f(0) from the bottom: the newest, smallest task, whose data it touched a moment ago.

**Predict:** Why should thieves take the oldest task rather than the newest?

*Answer:* In divide-and-conquer code the oldest pending task was pushed highest in the recursion, so it is the **biggest** piece left (f(3) above, 5 calls versus 1 for f(0)). One steal moves a large chunk of work, so thieves need few steals. Taking from the opposite end also means owner and thief only compete when a single task is left, which is what makes the Chase-Lev deque cheap (lesson 4).

The owner's choice matters too. Popping the newest task (LIFO) makes each worker execute its subtree depth-first, in the same order as the serial program. That keeps recently touched data in cache and bounds memory: Blumofe and Leiserson show that their scheduler, which leaves the rest of the parent for thieves rather than the child (lesson 3), uses at most $S_1 P$ space on $P$ processors, where $S_1$ is the stack space of the serial run. A FIFO owner would instead expand the tree breadth-first and could hold exponentially many pending tasks.

To say how fast this is, two numbers describe any fork-join computation. The **work** $T_1$ is the total time of all instructions (the run time on one processor). The **span** $T_\infty$ is the length of the longest chain of dependencies (the run time with infinitely many processors). Their ratio $T_1/T_\infty$ is the **parallelism**: the most speedup the program could ever get.

Write $T_P$ for the run time on $P$ processors. It can never be below $T_1/P$, because $P$ processors finish at most $P$ units of work per time step, and never below $T_\infty$, because the instructions on the longest dependency chain must run one after another. A sum of two terms is at most twice the larger one, so a schedule that finishes in $T_1/P$ plus a constant times $T_\infty$ is within a constant factor of this lower bound.

$$
T_P \;\ge\; \max\!\left(\frac{T_1}{P},\, T_\infty\right) \qquad \mathbb{E}[T_P] \;=\; \frac{T_1}{P} + O(T_\infty)
$$
*Left: the time on P processors is at least the larger of the work over P and the span. Right: Blumofe and Leiserson's bound for randomized work stealing on fully strict computations (below): the expected time is the work over P plus a constant times the span.*

The bound has conditions. It is proved for **fully strict** computations, where every join edge from a task goes to its parent: a task waits only for its own children, which is exactly what nested `rayon::join` or Cilk's spawn and sync produce. It also assumes each thief picks its victim uniformly at random.

Code that passes futures around and joins them anywhere is not fully strict, and the guarantee no longer applies. The paper restricts itself to these classes because, as it notes, computations with arbitrary dependencies can be impossible to schedule efficiently.

The same paper bounds the expected number of steal attempts by $O(P\,T_\infty)$. Steals are tied to the span, not the work: a program with a lot of work and a short span needs few steals, so the cost of stealing disappears into the $T_1/P$ term.

Worked example: sum $2^{20}$ numbers by splitting in half recursively down to leaves of 1024 numbers, at one time unit per addition. Work $T_1 \approx 2^{20} = 1{,}048{,}576$. There are $2^{20}/1024 = 2^{10}$ leaves, so the halving goes 10 levels deep. The span is one leaf plus 10 levels down and 10 back up: $T_\infty = 1024 + 20 = 1044$, so the parallelism is about 1004.

**Animation: Speedup bound T1 / (T1/P + Tinf) for the 2^20 sum**
1. Taking the hidden constant as 1 for illustration: at P = 64 the bound gives 60.2x, nearly linear, because P is far below the parallelism of about 1004.
2. At P = 1024 (about the parallelism) the span term is about equal to the work term and speedup is only 507x. At 4096 it is 806.6x. Beyond the parallelism, more processors barely help.
3. Leaves of 10240 numbers make the span about 10x longer and parallelism about 100: speedup now flattens near 100. Coarse tasks cut overhead but also cut parallelism.

> **warn:** The bound assumes stealing is cheap relative to tasks. If tasks are a few nanoseconds each, the deque operations themselves dominate. Real libraries stop splitting below a grain size; picking it is a tradeoff between overhead (too small) and parallelism (too large). Rayon's parallel iterators adapt it: a job splits about as many times as there are threads, and splits further only when a piece is actually stolen.

**Quiz:** A worker's deque holds, from top to bottom, tasks of 40, 20, 10 and 5 units pushed by one recursive split. A thief steals once and the owner pops once. Which tasks do they get?
A. Thief 5, owner 40
B. Thief 40, owner 5
C. Thief 40, owner 20
D. Both race for 5

*Answer:* B. Thief 40, owner 5. Thieves take from the top, where the oldest and here largest task (40) sits. The owner pops the bottom, the newest (5). They only contend when exactly one task is left.

**Quiz:** A program has work 10^9 units and span 10^6 units. Roughly how many processors can it use well?
A. About 1,000, its parallelism T1/Tinf
B. About 10^6, the span
C. Any number, since work stealing scales linearly
D. About 30, since the span is log2 of the work

*Answer:* A. About 1,000, its parallelism T1/Tinf. Speedup is limited by T1/Tinf = 1000. Below about 1000 processors the T1/P term dominates and speedup is near linear; above it the span term dominates.

## Lesson 3: Who steals what: continuation stealing, child stealing, and joins

Every fork creates two pieces of work. Take `spawn f(); g(); sync;`. The **child** is the call `f()`. The **continuation** is everything the parent does after the spawn: here `g()` and then waiting at the sync. A worker can run only one of them now, so the other goes on its deque, where a thief may take it.

Which piece stays and which is offered to thieves is the deepest design choice in a work-stealing runtime. It decides the order a worker runs code in, how large deques and stacks grow, and what a worker does at a join whose other half was stolen.

**Continuation stealing** runs the child at once and pushes the continuation. It is the rule in Blumofe and Leiserson's algorithm from lesson 2: when a thread spawns a child, the parent is placed on the bottom of the deque and the processor starts work on the child. A thief steals the rest of a parent.

**Child stealing** pushes the child and lets the parent continue. Rayon's `join(a, b)` treats `b` this way, and Java's `fork()` arranges asynchronous execution of a task while the caller keeps going. A thief steals a child that has not started.

For a binary split like `fib` both push one entry per level, so lesson 2's trace looks the same either way. The difference shows when one function spawns many children, as a loop does.

**Animation: A loop that spawns f0 to f3: what each strategy queues**
1. One worker, no thieves yet. Child stealing pushes child f0 and keeps looping. Continuation stealing pushes K1, the rest of the loop from i = 1, and runs f0 now.
2. Child stealing has pushed f1 too. Under continuation stealing f0 returned, the worker popped K1, resumed the loop, spawned f1 and pushed K2: still one entry.
3. After the loop: child stealing holds all 4 children before any has run. Continuation stealing holds just K4 (sync and return) while f3 runs. With 1,000 iterations that is 1,000 entries versus 1.
4. At the sync, child stealing pops f3 first, then f2, f1, f0: the reverse of the serial order. Continuation stealing ran f0, f1, f2, f3 in serial order and finishes the sync at once.
5. Replay with a thief arriving after the loop. Under child stealing it takes f0, one child. Under continuation stealing a thief earlier would take a K, the rest of the loop, and spawn the next children itself.

Cilk-5 (Frigo, Leiserson and Randall, PLDI 1998, the ACM Conference on Programming Language Design and Implementation) builds continuation stealing into a compiler. Its guiding rule is the **work-first principle**: minimize the scheduling overhead borne by the work of a computation, moving overheads out of the work and onto the critical path (the span). Spawns happen everywhere and steals are rare, so a spawn must cost almost nothing.

The compiler emits a fast clone of every function. At a spawn it saves the parent's live variables and resume point in an activation frame, pushes the frame on the deque and calls the child like an ordinary C function. When the child returns, the clone checks whether its parent frame was stolen; if not, it simply carries on.

The deque follows the same principle. Cilk-5's **THE protocol**, named for its three shared variables T, H and E, lets the worker push and pop at the tail with plain reads and writes (on machines that are not sequentially consistent, plus one full memory fence in pop between lowering T and reading H, so the read of H cannot run before the new T is visible; lesson 4's take needs the same fence), while thieves at the head take a lock among themselves. The worker grabs that lock only when it actually conflicts with a thief over the last frame. The Chase-Lev deque of lesson 4 keeps this shape, a cheap owner and a race only on the last task, but settles the race with a CAS instead of a lock.

> **key:** Continuation stealing keeps each worker in serial order with a deque of one entry per active frame, the discipline under which Blumofe and Leiserson prove their space bound of $S_1 P$. Child stealing needs no compiler support, which is why libraries use it, but a loop can queue all its children before any of them runs.

Why do libraries not steal continuations? Capturing the rest of the parent means saving its stack frame and resuming it on another thread. The OpenJDK ForkJoinPool source says it cannot just reassign the joiner's run-time stack and replace it later, which would be a form of continuation. So Rayon and Java's ForkJoinPool push the child and keep the parent on its own thread's stack, although a library built on C++20 coroutines, such as libfork, can keep the continuation in a heap-allocated coroutine frame and let thieves steal it.

At the join, the parent first checks its own deque: if the child is still there, it pops and runs it, the cheap path. The hard case is a child that a thief took.

**Predict:** A fixed pool of 1 thread runs task T. T submits subtask U to the same pool, then blocks its thread until U's result is ready, say with a plain blocking future get. What happens?

*Answer:* **Deadlock.** U sits in the queue, and the only thread that could run it is blocked waiting for U. With $P$ threads the same thing happens once $P$ tasks block on queued children. That is why work-stealing joins never simply block the thread: Rayon's join keeps the waiting thread working, and Java's ForkJoinPool helps or adds a compensating thread. Rayon's docs still warn that blocking one closure on another through a channel can deadlock, because the scheduler cannot see that dependency.

What a worker does at a join whose child was stolen:

- **Rayon** looks for other work while it waits for the thief to finish. In rayon-core the waiting loop runs jobs from its own deque, then steals from other workers, then takes jobs injected from outside the pool, checking the join's **latch** (a flag the thief sets when the child completes) between jobs. It sleeps only when it finds nothing.
- **Java's ForkJoinPool** combines **helping**, running a task it would have had on its own deque if the steal had not happened (found by recording which queue each worker last stole from), with **compensating**: when helping fails, `tryCompensate` may create or reactivate a spare thread while the joiner is blocked.

**Animation: Waiting by working: a nested join whose half was stolen**
1. Illustrative durations. W0 calls join(A, B), runs A and advertises B. Idle W1 steals B, which calls join(B1, B2): W1 runs B1 and advertises B2 on its own deque.
2. At 4 ms A is done but B was stolen. Instead of blocking, W0 steals B2 from W1 and runs it on top of its own stack, above the frame of join(A, B) that is still waiting.
3. At 6 ms B2 is done but B is not: W1 is still in B1 and nothing is left to steal. Only now does W0 wait, spinning briefly and then sleeping, until B's latch is set.
4. At 7 ms W1 finishes B1, finds B2 already completed, so B is complete and its latch is set. W0 wakes and returns from join(A, B). No thread sat blocked while there was work to run.

> **warn:** Waiting by working has two costs. Stacks nest: the task a waiter picks up runs on top of the waiting join's frame, and if it also joins and waits, another task lands on top of that. And a waiter can pick up an unrelated long task, so its own join returns long after the thief finished. Java's helping limits the second problem by running only tasks that would have been on its own deque without the steal.

**Quiz:** A function spawns 1,000 independent children in a loop and then syncs. It runs on one worker with no thieves. What is the largest number of deque entries under each strategy?
A. 1,000 under both strategies
B. 1,000 under continuation stealing, 1 under child stealing
C. About 10 (log2 of 1,000) under both
D. 1 under continuation stealing, 1,000 under child stealing

*Answer:* D. 1 under continuation stealing, 1,000 under child stealing. Continuation stealing runs each child immediately and keeps only the rest of the loop on the deque, so one entry. Child stealing pushes every child and keeps looping, so all 1,000 are queued before the sync pops the first.

**Quiz:** In Rayon, worker W finishes closure a of join(a, b) and finds that b was stolen. What does W do?
A. Looks for other work (its own deque, then other workers, then injected jobs), checking b's latch between jobs
B. Blocks on a futex until the thief finishes b
C. Runs b again itself in case the thief is slow
D. Spawns a new OS thread to keep the pool at full size

*Answer:* A. Looks for other work (its own deque, then other workers, then injected jobs), checking b's latch between jobs. rayon::join's docs say the thread looks for other work while waiting for the thief. Blocking would waste the core and can deadlock, running b twice would be wrong, and adding threads is Java's compensation, not Rayon's join.

**Quiz:** Which design runs each worker's code in serial order and keeps space within Blumofe and Leiserson's $S_1 P$ bound?
A. Child stealing with a FIFO owner
B. Continuation stealing with a LIFO owner, as in Cilk
C. Child stealing with random victims
D. Any design, since the bound does not depend on what is stolen

*Answer:* B. Continuation stealing with a LIFO owner, as in Cilk. Their algorithm places the parent on the deque and runs the child, which is continuation stealing with the owner working at the bottom. A FIFO owner expands work breadth-first, and child stealing can queue every child of a loop.

## Lesson 4: The Chase-Lev deque: two counters and one CAS

The **Chase-Lev deque** (published at SPAA 2005, the ACM Symposium on Parallelism in Algorithms and Architectures) is the data structure under most work stealers. It has three fields: a circular array whose size is a power of two, and two integer counters. **bottom** is the next free slot, written only by the owner. **top** is the oldest task, and it only ever increases. The deque holds the tasks at positions top up to bottom minus 1, stored at array index position mod size; it is empty when bottom is at most top.

Because top never decreases, a thief's compare-and-swap (CAS) from $t$ to $t+1$ can never be fooled by top leaving and returning to the same value. From the lock-free course you know this as the **ABA problem**; the earlier ABP deque (named for Arora, Blumofe and Plaxton) needed an extra tag field to avoid it, Chase-Lev needs none. The paper notes the only limit on deque size is counter overflow, which a 64-bit counter makes irrelevant in practice.

When a push finds the array full, the owner allocates one twice as large and copies the live positions. Since slots are position mod size, top and bottom stay unchanged; tasks just land at new indices. In the paper's version a push grows the array when it holds size minus 1 tasks, always leaving one cell unused. Lê et al.'s C11 code below waits one push longer: it grows only when all size cells are in use (`b - t > size - 1`).

**Animation: Growing the circular array from 4 to 8 slots**
1. top = 5, bottom = 8: three tasks at positions 5, 6, 7, stored at 5 mod 4 = 1, 2 and 3. Three tasks in a size-4 array is full by the paper's rule.
2. Pushing D triggers grow: copy positions 5, 6, 7 into a size-8 array, where 5 mod 8 = 5, 6 and 7. top and bottom are untouched.
3. D goes to position 8, index 8 mod 8 = 0, and bottom becomes 9. The old array cannot be freed yet: a thief may still be reading from it.

Here are push and steal in portable C11, as published by Lê, Pop, Cohen and Zappa Nardelli at PPoPP 2013 (the ACM Symposium on Principles and Practice of Parallel Programming). C11 is the 2011 C standard, the first with built-in atomics and memory orderings. They formally proved their hand-tuned ARMv7 (32-bit ARM) version correct on a weak memory model, one where other cores may see a thread's loads and stores in a different order than the program wrote them unless fences forbid it, and argue informally that most of that proof carries over to this C11 version.

In the code, relaxed accesses are atomic but promise no ordering. An acquire load keeps later accesses after it, a release fence keeps earlier reads and writes before any later store, and consume is a cheaper acquire that only orders accesses that depend on the loaded value. A seq_cst (sequentially consistent) fence is the strongest, a full fence: no later load may run until earlier stores are visible to all cores. Push needs no atomic read-modify-write at all. Steal needs one CAS on top.

```
void push(Deque *q, int x) {      // owner only
  long b = load_explicit(&q->bottom, relaxed);
  long t = load_explicit(&q->top, acquire);
  Array *a = load_explicit(&q->array, relaxed);
  if (b - t > a->size - 1) {       // full: grow
    resize(q);
    a = load_explicit(&q->array, relaxed);
  }
  store_explicit(&a->buffer[b % a->size], x, relaxed);
  thread_fence(release);           // publish the task before bottom
  store_explicit(&q->bottom, b + 1, relaxed);
}

int steal(Deque *q) {              // any thief
  long t = load_explicit(&q->top, acquire);
  thread_fence(seq_cst);
  long b = load_explicit(&q->bottom, acquire);
  int x = EMPTY;
  if (t < b) {
    Array *a = load_explicit(&q->array, consume);
    x = load_explicit(&a->buffer[t % a->size], relaxed);
    if (!compare_exchange_strong_explicit(&q->top, &t, t + 1,
                                          seq_cst, relaxed))
      return ABORT;                // lost a race: caller retries
  }
  return x;
}
```
*From Lê et al., Figure 1 (atomic_ and memory_order_ prefixes elided as in the paper; indices shown as signed long here so that bottom minus 1 cannot wrap).*

**take** is the owner's pop from the bottom. Its trick is to reserve the slot first by lowering bottom, then read top. If at least one other task remains, no thief can reach slot b, so the owner returns it without any CAS. Only when it is taking the last task does it race the thieves with the same CAS on top that they use. Step through two takes from a deque with top = 4 and bottom = 6.

**Animation: take: the cheap path and the last-task race**
1. First take. Two tasks at positions 4 and 5. The owner lowers bottom to 5, claiming position 5 before looking at top.
2. The full fence orders the store to bottom before the load of top. t = 4.
3. t is less than b, so another task remains and no thief can be reaching for position 5. Return it with no CAS: the common case costs one fence.
4. Second take, one task left at position 4. Now t == b: a thief that read top = 4 may want the same task.
5. Both sides CAS top from 4 to 5 and exactly one wins. Here the thief won, so the owner returns EMPTY.
6. The owner sets bottom = b + 1 = 5, the canonical empty state. Win or lose, top is 5 now, so the deque is consistent.

> **key:** Owner and thieves only ever race for the last task. Every other take is a store, a fence and a load with no CAS, and a push needs no read-modify-write at all.

**Predict:** The full fence in take sits between storing bottom and loading top. On x86 a store can wait in the core's store buffer while a later load already reads memory. Remove the fence. Can a task be run twice?

*Answer:* Yes. Start with tasks A and B at positions 3 and 4 (top = 3, bottom = 5). The owner's store bottom = 4 waits in its store buffer while it loads top = 3, sees two tasks and takes B with no CAS. Meanwhile a thief steals A (top becomes 4), steals again, still reads the old bottom = 5, and its CAS from 4 to 5 succeeds: **B runs twice**. This is the store-buffering pattern; Lê et al. note that x86 needs exactly one mfence (the x86 full fence instruction), in take.

**Animation: Without the fence in take, one task is taken twice**
1. Start: top = 3, bottom = 5, tasks A (3) and B (4). The owner's store of bottom = 4 is buffered, not yet visible to other cores.
2. With no fence the owner's load runs ahead of its own store. It sees two tasks, so it takes B without a CAS.
3. The thief reads top = 3 and bottom = 5, and steals A. So far fine.
4. The thief steals again. bottom still reads 5, so position 4 looks available and its CAS succeeds. Owner and thief both hold B.
5. The buffered store drains. With the seq_cst fence, the store would be visible before the owner read top, and the second steal would have seen an empty deque.

Two more practical problems. First, **reclaiming old arrays**: after a grow, a slow thief may still hold a pointer to the old array, so it cannot be freed immediately. Chase and Lev's basic version relies on a garbage collector. Rust's crossbeam-deque grows (minimum capacity 64) and also shrinks, and frees old buffers through epoch-based reclamation. The blog of Tokio, a Rust async runtime, explains that this reclamation adds atomic work to every operation, which is one reason Tokio dropped growth entirely (next lesson).

Second, **steal can fail spuriously**: losing the CAS returns ABORT (crossbeam calls it `Steal::Retry`), and the thief should retry or move on, not conclude the deque is empty.

**Quiz:** A thief's steal returns ABORT. What is the correct conclusion?
A. Another thread won the CAS on top; the deque may still hold tasks, so retry or try elsewhere
B. The victim's deque is empty, so stop trying it
C. The deque is corrupted and must be reset
D. The owner is resizing, so the thief must wait on a lock

*Answer:* A. Another thread won the CAS on top; the deque may still hold tasks, so retry or try elsewhere. ABORT (Retry in crossbeam) only means this thief lost a race on top, against another thief or the owner taking the last task. Treating it as empty can make a worker park while work remains.

**Quiz:** Why can the owner's take skip the CAS when t < b after lowering bottom?
A. Because thieves only read, they never write top
B. Because the owner holds a lock on the bottom half
C. Because a thief can only claim position top, by CAS, and with t < b position b is not top, so no thief can be reaching for slot b
D. Because x86 makes all loads atomic

*Answer:* C. Because a thief can only claim position top, by CAS, and with t < b position b is not top, so no thief can be reaching for slot b. Thieves only take position top and must win a CAS to move it. With t < b at least two positions remain, so a thief racing now gets position t, never b. The fence guarantees the owner's reservation of b and a thief's view of bottom are ordered.

## Lesson 5: Production run queues: fixed rings, steal half, a LIFO slot

Tokio, Rust's async runtime, first used crossbeam's growable deque. When its scheduler was rewritten in 2019, the author found growth was not worth its cost and adapted the Go runtime's fixed-size queue instead. The current Tokio documentation describes the multi-thread runtime like this: one global queue, plus one local queue per worker that holds **at most 256 tasks**.

An async runtime runs many lightweight tasks on a few threads. Each task is a **future**: a value standing for a computation that can pause while it waits, for example for a network packet. Running a task means calling its poll method, which runs until the task must wait or finishes; the time one such call takes is the poll time.

**Animation: Where a Tokio worker looks for its next task**
1. When a task wakes another (say by sending on a channel), the woken task goes to the LIFO slot and runs next, while the message is still in cache. A task already in the slot is pushed to the local queue.
2. If the 256-slot local queue is full, half of it plus the new task (129 tasks) moves to the global queue under one mutex acquisition.
3. The worker checks the global queue when its local queue is empty, and also every global_queue_interval tasks. By default this is self-tuned from the mean poll time; the source aims for about 200 microseconds between checks, clamped to 2 to 127 tasks.
4. With both queues empty, the worker steals half the tasks of another worker's local queue, starting from a random victim and trying each in turn.

Tokio's ring is single-producer, multi-consumer: the owner pushes at the tail, and both the owner's pop and thieves' steals take from the head with a CAS. Pushing is just an acquire load of head and a release store of tail. On a full queue the owner moves half the tasks to the global queue rather than growing. The Tokio source currently keeps the older half locally and sends the newer half, so a task just pulled from the global queue is not immediately bounced back.

One number to be careful with: the global-queue check interval (the diagram above). The `tokio::runtime` module docs say the self-tuned interval targets 10 ms between checks, but the scheduler source (`stats.rs`) sets the target to 200 microseconds. This course follows the source.

A steal takes $n - \lfloor n/2 \rfloor$ of the victim's $n$ tasks (Go's `runqgrab` uses the same expression), so half rounded up. The thief runs one of them immediately and makes the rest available in its own queue, which other idle workers can then steal from. A thief whose own queue is already more than half full does not steal.

**Animation: Steal half: a victim with 7 tasks (8-slot ring for illustration)**
1. Victim holds 7 tasks at positions 0 to 6. Real Tokio and Go rings have 256 slots; 8 keeps the picture readable.
2. One CAS moves the victim's head from 0 to 4, claiming n - floor(n/2) = 7 - 3 = 4 tasks. Tokio packs two head values into one word so other thieves back off while the copy is in progress.
3. The four tasks are copied into the thief's ring. The thief runs the last one (t3) itself and publishes t0 to t2 by storing its tail, so 3 remain for other thieves.

> **warn:** Tokio's local queue is FIFO, not LIFO: the owner pops from the same end thieves steal from. For servers made of many independent tasks, fairness (no task waits forever behind newer ones) matters more than depth-first order. Locality comes from the LIFO slot instead, which Tokio uses at most 3 times in a row to prevent two tasks from starving the queue by waking each other.

Go's scheduler, the source of this design, has the same shape. Its names are G for a goroutine (a lightweight Go thread, the task here), M for a machine (an OS thread) and P for a processor, a scheduling context that an M must hold to run Go code. There are GOMAXPROCS Ps, a setting that defaults to the number of CPUs the program may use. Each P has a 256-entry `runq` ring plus a `runnext` slot that plays the role of the LIFO slot. Every 61st scheduling tick (a counter the P bumps each time it starts a goroutine on a fresh time slice) a P checks the global run queue first, so goroutines there are not starved. Idle Ms (OS threads) try stealing half of another P's queue, making up to 4 passes over all Ps in a random order.

Libraries without an async-server focus expose the choice. crossbeam-deque offers `Worker::new_lifo()` and `Worker::new_fifo()` plus a global FIFO `Injector`. Java's ForkJoinPool is stack-based (LIFO) by default, and its `asyncMode` flag switches to local FIFO for event-style tasks that are never joined.

**Quiz:** A Tokio worker's local queue is full (256 tasks) when it schedules one more. What happens?
A. The ring doubles to 512 slots
B. The new task waits until a slot frees up
C. 128 queued tasks plus the new one, 129 in total, move to the global queue
D. Only the new task goes to the global queue, always

*Answer:* C. 128 queued tasks plus the new one, 129 in total, move to the global queue. Tokio never grows the ring. push_overflow claims the whole queue with one CAS, keeps the older 128 tasks locally and links the newer 128, plus the new task, into the mutex-protected global queue in one batch. (If a steal is already in progress the new task alone goes to the global queue, since the steal will free space.)

**Quiz:** Why does Tokio steal half of a victim's queue rather than one task?
A. One steal rebalances a lot of work, so fewer steals and fewer cross-core cache misses are needed, and the thief can feed other thieves
B. Stealing one task at a time is not possible with a ring buffer
C. Half is required for the CAS to succeed
D. It guarantees both queues end with exactly equal length

*Answer:* A. One steal rebalances a lot of work, so fewer steals and fewer cross-core cache misses are needed, and the thief can feed other thieves. Each steal touches another core's cache lines, so batching amortizes that cost. The tasks land in the thief's own stealable queue, which lets work spread quickly: the next idle worker can steal from the thief.

**Quiz:** A task keeps waking a partner task, which wakes it back, forever. Without a cap, what goes wrong with the LIFO slot?
A. Nothing, both tasks get CPU time
B. The two tasks could take turns in the LIFO slot and starve everything in the local queue; Tokio disables the slot after 3 uses in a row
C. The tasks are stolen by other workers
D. The global queue overflows

*Answer:* B. The two tasks could take turns in the LIFO slot and starve everything in the local queue; Tokio disables the slot after 3 uses in a row. The LIFO slot always runs before the local queue. Two tasks ping-ponging through it would monopolize the worker, so Tokio disables it after 3 consecutive uses until a task from elsewhere runs.

## Lesson 6: Parking idle workers without lost wakeups or thundering herds

A worker that finds no task anywhere should stop burning CPU and **park**: sleep in the kernel until someone wakes it. From the futex course you know the primitive. Go's `mPark` calls `notesleep`, which on Linux is a loop around `futexsleep`, and waking calls `futexwakeup` on the same word. Tokio parks a worker on its I/O driver (the part that waits for sockets to become ready, on Linux with epoll, a system call that sleeps until any of many file descriptors is ready) or, if another worker holds the driver, on a condition variable.

Parking is cheap; deciding **when to wake** whom is the hard part. Go's runtime comment states the dilemma: scheduler state is spread across per-worker queues, so no fast path can see a global picture, and ideal decisions would require knowing the future.

The naive rule is to wake a sleeper on every new task. Tokio's original scheduler did that, and also had each woken worker that found a task wake yet another. The 2019 rewrite describes the result: very quickly every worker was awake and searching, contending on the same queues, and most found nothing and went back to sleep. That is a **thundering herd**.

Both Go and Tokio now use the same rule, built on a count of **searching** (Go: spinning) workers, ones that are awake, out of local work and looking to steal:

1. When new work is submitted, wake one parked worker **only if no worker is searching** and some worker is idle.
2. A woken worker starts in the searching state.
3. When a searching worker finds work, it leaves the searching state and, if it was the last searcher, **wakes one more**.
4. Cap the searchers: Tokio refuses to start searching when twice the number of searchers is at least the number of workers; Go allows a new spinning thread while twice the spinners is below the number of busy Ps.

**Animation: Wake one, steal half: 64 tasks spreading over 8 workers**
1. A batch of 64 tasks becomes ready on worker 0 (say after one epoll call). The first one triggers one notification: worker 1 wakes and enters the searching state. The rest notify nobody.
2. Worker 1 steals 64 - 32 = 32 tasks, leaves the searching state and notifies one more worker.
3. Worker 2 steals half of worker 0's 32: 16 tasks. It, too, stops searching and wakes the next.
4. Worker 3 steals 16 of worker 1's 32. Note the thief can steal from a previous thief.
5. Worker 4 takes 8 of worker 0's 16. Each wake brings exactly one more worker online.
6. Worker 5 takes 8 of worker 1's 16.
7. Worker 6 takes 8 of worker 2's 16.
8. After 7 wakes and 7 steals all 8 workers have 8 tasks. Simplified: tasks do not finish during the ramp, and thieves here pick the fullest victim; real ones start at a random victim.

> **tip:** The ramp is self-throttling: at most one notification is in flight at a time, so 7 wakes bring up 7 workers with no worker woken for nothing. The Tokio post calls this a smooth ramp up with rapid load balancing.

**Predict:** A searching worker gives up: it decrements the searcher count, checks the queues once more, finds them empty and parks. At the same moment another worker pushes a task, reads the searcher count and, seeing a searcher, wakes nobody. Can the task be stranded?

*Answer:* Yes, unless both sides use a full (StoreLoad) barrier: one that stops a later load from running before an earlier store is visible to other cores, the same full fence that take needs in the Chase-Lev deque. Each side writes one variable and then reads the other's. Without a barrier each read can return the value from before the other's write: the giver-up sees an empty queue, the submitter sees a searcher, and the task sits in a queue while every other worker sleeps. Go's runtime documents exactly this pattern: submit, then barrier, then check spinners; decrement spinners, then barrier, then recheck all queues.

**Animation: The lost wakeup between a submitter and a giving-up searcher**
1. The searcher found nothing and decides to stop. Its decrement of the spinner count sits in its store buffer.
2. Meanwhile a busy worker pushes a new task into its queue. That store is also still buffered.
3. Each reads the other's variable before the other's store is visible: the submitter sees a searcher and wakes nobody; the searcher sees no work.
4. The searcher parks. If every other worker is asleep, the task waits until something unrelated wakes a worker.
5. Fix: a StoreLoad barrier between each side's write and read. Then at least one side sees the other's write: either the submitter sees zero spinners and wakes someone, or the searcher sees the task.

> **key:** The searching count throttles wakeups, and the barrier on both sides of it prevents lost ones. Remove the throttle and you get a thundering herd; remove the barrier and you get stranded tasks with idle cores.

Common ways a work-stealing pool still goes wrong:

- **Blocking a worker.** A task that blocks on I/O or runs a long computation without yielding holds a worker hostage. Tokio's docs say this may prevent the executor (the part of the runtime that polls futures) from driving other futures and point to `spawn_blocking`, which runs the closure on a separate pool of blocking threads. Lesson 7 covers blocking and pool sizing in depth.
- **Tasks too small.** Every push, pop and steal has a cost; split work down to a grain size, not to single elements.
- **NUMA.** On NUMA (non-uniform memory access) machines, memory attached to another socket is slower to reach. Tokio's runtime docs state it is not NUMA aware and suggest starting multiple runtimes instead of one on such systems.
- **Sharing the counters.** top and bottom are hammered by different cores; keeping unrelated hot fields off the same cache line avoids false sharing: cores writing different variables that happen to share one cache line still make that line bounce between them.

Two more decisions every pool makes:

- **Random victims.** In Blumofe and Leiserson's algorithm a thief picks its victim uniformly at random, and the time bound relies on it: the analysis treats steal attempts like balls tossed into bins, so contention at any one deque stays small. A fixed round-robin order starting at worker 0 sends every new thief to the same first victim to fight over one top counter. Tokio and Go start at a random victim and then sweep.
- **Knowing when work is done.** A scope or join_all is finished when no task is outstanding. Finding every deque empty does not prove that: a thief may hold a task it has just taken and not yet run, and that task may spawn more. Pools count outstanding tasks instead, adding one at spawn and subtracting one at completion; Rayon's scope keeps such a counter latch. Lesson 8 measures what that counter costs.

**Quiz:** A Tokio runtime has 8 workers and 4 of them are currently searching. A fifth idle worker tries to start searching. What happens?
A. It starts searching; there is no limit
B. It wakes all other parked workers first
C. It is refused, because 2 x 4 >= 8, so it goes back to parking
D. It steals from the global queue only

*Answer:* C. It is refused, because 2 x 4 >= 8, so it goes back to parking. transition_worker_to_searching returns false when 2 x num_searching >= num_workers, so at most about half the workers search at once. Tokio calls the limit sloppy on purpose: it is a throttle, not an exact bound.

**Quiz:** A pool notifies a parked worker on every single push. A burst of 1,000 tasks arrives on one worker with 15 workers parked. What is the main problem?
A. Tasks are executed twice
B. All 15 workers can be woken at once and pile onto the same victim queue, and many go back to sleep empty-handed
C. Tasks are lost because the futex only wakes one thread
D. Nothing; more wakeups always help

*Answer:* B. All 15 workers can be woken at once and pile onto the same victim queue, and many go back to sleep empty-handed. That is the thundering herd the Tokio 0.1 scheduler suffered. Waking only when nobody is searching, and letting each successful searcher wake the next, brings workers online one at a time as they find work.

**Quiz:** Which change to the giving-up path reintroduces lost wakeups?
A. Removing the barrier between decrementing the searcher count and rechecking the queues
B. Starting the search at a random victim
C. Stealing half instead of one task
D. Capping searchers at half the workers

*Answer:* A. Removing the barrier between decrementing the searcher count and rechecking the queues. The barrier makes the searcher's decrement visible before it rereads the queues, so a concurrent submitter either sees zero searchers (and wakes someone) or its task is seen by the recheck. The other choices affect efficiency, not correctness.

**Quiz:** A pool decides that a scope is finished as soon as one scan finds every worker's deque and the global queue empty. Why is that wrong?
A. Scanning deques requires locking each one, which deadlocks
B. A deque can never be observed as empty while thieves exist
C. It is correct but slow, since the scan touches every deque
D. A thief may hold a task it just stole and has not run yet; that task is in no queue and may spawn more work

*Answer:* D. A thief may hold a task it just stole and has not run yet; that task is in no queue and may spawn more work. Between a successful steal and running the task, the task lives only in the thief's hands. The scan sees empty queues while work still exists. A counter of outstanding tasks, decremented only when a task completes, cannot be fooled this way, which is why Rayon's scope uses a counting latch.

## Lesson 7: Sizing a pool and surviving tasks that block

Start with the easy case: 8 cores, tasks that only compute. Eight workers keep every core busy, and a ninth only adds context switches. That is what the defaults do. Rayon uses the `RAYON_NUM_THREADS` environment variable if set, otherwise the number of logical CPUs. Tokio's `worker_threads` defaults to the number of cores available, as reported by Rust's `available_parallelism`, which on Linux also honors a container's CPU quota. Java's `ForkJoinPool()` constructor defaults its parallelism to `availableProcessors()` (container-aware since JDK 10; the common pool uses one less), and Go uses GOMAXPROCS Ps (lesson 5), which since Go 1.25 default to a container's CPU limit when it is lower than the core count.

The hard case is tasks that wait: on a disk read, a lock, a remote call. While a thread waits it holds no core, so one thread per core leaves cores idle.

**Little's law** says that in any stable system the average number of items inside, $L$, equals the rate they arrive, $\lambda$, times the average time each spends inside, $W$. Here the items are tasks and the system is the set of threads.

Say each task needs $T_c$ of CPU and also waits $T_w$. To keep $C$ cores busy the pool must finish $\lambda = C/T_c$ tasks per unit time, and each task occupies a thread for $T_c + T_w$. By Little's law the threads in use are $\lambda (T_c + T_w)$:

$$
N \;=\; C\left(1 + \frac{T_w}{T_c}\right) \;=\; \frac{C}{1-b}, \qquad b = \frac{T_w}{T_c + T_w}
$$
*Threads needed to keep C cores busy, where b is the fraction of a task's time spent blocked. b = 0 gives one thread per core.*

Worked example: 8 cores, tasks blocked 50 percent of the time, so $N = 8/(1 - 0.5) = 16$ threads. At 75 percent blocked, $N = 8/0.25 = 32$.

Now feed those 16 threads from one locked queue, with lesson 1's model: 1 us of CPU, 1 us blocked and $c = 0.2$ us of serialized queue work per task. Each thread cycles every 2.2 us. The queue supplies at most $1/c = 5$ tasks per microsecond, each needing 1 us of CPU, so at most 5 of the 8 cores can be busy. The cap is reached at $5 \times 2.2 = 11$ threads; threads 12 to 16 only wait on the lock. Per-worker queues remove the cap.

**Animation: Busy cores vs threads, for tasks that block half the time**
1. Simplified model: 1 us of CPU and 1 us blocked per task. With per-worker queues, Little's law's 16 threads keep all 8 cores busy.
2. With one locked queue (c = 0.2 us) the queue hands out at most 5 tasks per microsecond, so at most 5 cores have work; that is reached at 11 threads and more threads only wait.
3. Tasks blocked 75 percent of the time (3 us of 4): per-worker queues need 32 threads for 8 cores. The locked queue still caps at 5 busy cores.
4. Blocked 2 us of 3, and a queue op of 0.1 us: the cap rises to 1/c = 10 tasks per microsecond, above 8 cores, so the locked queue fills them too, at about 25 threads instead of 24.

> **warn:** Little's law sizes threads for throughput, using averages. Real blocked times vary, and a pool sized for the average still leaves cores idle when many tasks block at once. That is why runtimes prefer to replace a blocked worker when it blocks rather than to guess a bigger fixed size.

Blocking inside a work-stealing pool costs more than a core. A worker that blocks inside a task (a synchronous file read, a mutex held elsewhere, a sleep) takes its core with it. Its deque stays stealable, but only workers that run dry steal, and under load none do, so its queued tasks wait. Parts that are not stealable are stuck outright: Tokio's source notes that every task on a worker can be stolen except the one in its LIFO slot.

So the pool needs another thread to take over, and production runtimes provide one in three ways.

**Java: ManagedBlocker.** You wrap the wait in an object with two methods: `isReleasable()` returns true if no blocking is needed, and `block()` does the blocking. `ForkJoinPool.managedBlock(blocker)` calls them and, when running in a pool, possibly arranges for a spare thread to be activated so parallelism stays at its target while this thread is blocked. The class docs warn that the pool makes no such adjustment for blocked I/O or other unmanaged synchronization. Spares are bounded: the common pool allows at most 256 by default (`maximumSpares`); since JDK 21 Java also has virtual threads, which run on a FIFO-mode ForkJoinPool and, when they block on I/O, unmount from their carrier thread instead of holding it (since JDK 24 also inside `synchronized`).

**Tokio: block_in_place.** It tells the executor that this thread is about to block. In the multi-thread scheduler source it moves the LIFO slot task into the stealable run queue, puts the worker's core (its queues and state) back in a shared slot, and starts a thread that runs the worker loop with that core. When the blocking closure returns, the original thread tries to steal the core back. The docs list the limits: other code in the same task, for example under `join!`, is suspended during the call, and it cannot be used on a `current_thread` runtime.

`spawn_blocking` instead sends a `Send + 'static` closure to a separate pool of blocking threads (512 by default).

**Go: handing off the P.** A goroutine entering a system call keeps its P (lesson 5) for a moment. For calls known to block, `entersyscallblock` hands the P off at once. Otherwise **sysmon**, a runtime thread that runs without a P and sleeps 20 us between checks (backing off to 10 ms when idle), retakes a P whose thread has been in the same syscall for more than one tick, and `handoffp` starts another thread on it if it has local or global work. If the P's queue is empty and idle or spinning Ps exist, it waits up to 10 ms first.

The same loop handles tasks that never block but never stop: a goroutine running for `forcePreemptNS` (10 ms) is preempted, even inside a tight loop since Go 1.14 made preemption asynchronous.

**Animation: One blocking task in a 4-worker pool, without and with compensation**
1. Simulated: 2 ms tasks, workers 0, 2, 3 hold 6 each, worker 1 holds b1 to b3 behind a task that blocks for 8 ms. Others are busy, so nobody steals b1 to b3 until late. Done at 14 ms.
2. With compensation a spare thread takes over worker 1's queue at once (Tokio's block_in_place hands it the core; a Java spare would steal the tasks). b1 to b3 finish by 6 ms instead of 10 to 14, and everything ends at 12 ms.

> **key:** Compensation trades threads for cores: a blocked worker is replaced, not waited for. Keep it bounded, as the runtimes do (256 spares in Java's common pool, 512 blocking threads in Tokio), or a burst of blocking calls becomes a burst of thousands of threads.

**Quiz:** A Tokio task in a multi-thread runtime must call a synchronous compression routine for 30 ms on a large buffer it borrows from a local variable. Nothing else runs concurrently inside that task. Which tool fits best?
A. spawn_blocking, passing a reference to the borrowed buffer
B. block_in_place around the call
C. Nothing: Tokio preempts a task after 10 ms
D. ForkJoinPool.managedBlock

*Answer:* B. block_in_place around the call. block_in_place takes any FnOnce, so the closure can borrow the buffer, and the worker's queue is handed to another thread meanwhile. spawn_blocking needs a Send + 'static closure, so it cannot borrow a local. Tokio never preempts a running task (its coop budget only makes Tokio's own resources return Pending); the 10 ms figure is Go's goroutine preemption.

**Quiz:** A Tokio task uses join! to drive a heartbeat future alongside a call into a blocking database driver that takes 200 ms. Which tool fits?
A. block_in_place around the call
B. Raise worker_threads to 2 times the core count
C. Wrap the call in a ManagedBlocker
D. spawn_blocking for the call, then await its JoinHandle

*Answer:* D. spawn_blocking for the call, then await its JoinHandle. block_in_place suspends all other code in the same task, so the heartbeat would stop for 200 ms. spawn_blocking runs the call on a blocking-pool thread while the task keeps polling the heartbeat. Extra workers do not help this task, and ManagedBlocker is Java.

**Quiz:** A Java RecursiveTask in the common ForkJoinPool must wait on BlockingQueue.take() for an item. What keeps the pool's parallelism up?
A. Wrap the wait in a ManagedBlocker and call ForkJoinPool.managedBlock
B. Nothing: the pool detects blocked I/O and adds threads by itself
C. Call Thread.yield() in a loop until an item arrives
D. Call join() on the queue

*Answer:* A. Wrap the wait in a ManagedBlocker and call ForkJoinPool.managedBlock. managedBlock may activate a spare thread while this one blocks; the ManagedBlocker docs even show a QueueTaker for this case. The class docs say no adjustment is guaranteed for unmanaged blocking, and yielding in a loop burns a core.

## Lesson 8: Build it: a small work-stealing pool, measured

Time to assemble the pieces into a pool you can run. It is a few hundred lines of Rust on the crossbeam-deque crate: each worker owns a `Worker` (a Chase-Lev-style deque, LIFO for the owner), the pool has one global `Injector` for submissions from outside, and every worker holds a `Stealer` for every other worker. Idle workers park with `thread::park` using lesson 6's searching count, and completion is tracked by counting, as lesson 6 argued.

The search loop follows the `find_task` example in the crossbeam-deque docs: local pop first, then a batch from the injector, then the other workers, and retry while any steal returned `Retry`.

```
fn steal_any(&self, me: usize, local: &Worker<Task>, seed: &mut u64) -> Option<Task> {
    loop {
        let mut retry = false;
        match self.injector.steal_batch_and_pop(local) {   // outside submissions
            Steal::Success(t) => return Some(t),
            Steal::Retry => retry = true,
            Steal::Empty => {}
        }
        // random starting victim, then each in turn (xorshift for the seed)
        *seed ^= *seed << 13; *seed ^= *seed >> 7; *seed ^= *seed << 17;
        let start = (*seed as usize) % self.n;
        for k in 0..self.n {
            let v = (start + k) % self.n;
            if v == me { continue; }
            match self.stealers[v].steal() {
                Steal::Success(t) => return Some(t),
                Steal::Retry => retry = true,               // lost a race, not empty
                Steal::Empty => {}
            }
        }
        if !retry { return None; }
    }
}
```
*From the pool. Retry means a lost race (lesson 4), so the loop goes around again instead of concluding the pool is empty.*

Parking uses lesson 6's protocol. The submitter pushes, then wakes one idle worker only if nobody is searching. A worker that gives up first registers as idle and stops searching, then rechecks every queue once before it sleeps. Each side writes one variable and then reads the other's, so each needs a StoreLoad fence.

```
// submitter side, after pushing a task
fn notify(&self) {
    if self.use_fence { fence(SeqCst); }          // StoreLoad: push before the reads
    if self.searching.load(Relaxed) != 0 { return; }   // a searcher will find it
    if self.n_idle.load(Relaxed) == 0 { return; }
    let mut idle = self.idle.lock().unwrap();
    if let Some(i) = idle.pop() {
        self.n_idle.fetch_sub(1, Relaxed);
        self.notified[i].store(true, Release);
        drop(idle);
        self.threads.get().unwrap()[i].unpark();
    }
}

// worker side, after a search found nothing
{ let mut idle = sh.idle.lock().unwrap(); idle.push(me); sh.n_idle.fetch_add(1, Relaxed); }
if searching { sh.searching.fetch_sub(1, Relaxed); searching = false; }
if sh.use_fence { fence(SeqCst); }                // StoreLoad: decrement before recheck
let mut found = sh.steal_any(me, &local, &mut seed);
// if still nothing: park (with a 50 ms timeout as a safety net we can count)
```
*Excerpts from the pool's notify and park path; use_fence lets the test below remove both fences.*

The workload is a recursive sum of a hash of every index from 0 to $2^{26}$ (the splitmix64 finalizer, well under a nanosecond of compute per element). A task larger than the **grain** splits at its midpoint, pushes the right half and keeps the left: child stealing, as in lesson 3. The baseline pool runs the same splitting on one `Mutex<VecDeque>` with a condition variable.

Setup: an 18-core ARM CPU with two core types (6 faster and 12 slower cores), shared with other jobs (load average 4 to 6), threads not pinned. Thread counts 1, 2, 4 and 8; 5 runs per point in each of two full sweeps, run one at a time. Numbers are medians of the 10 runs, compared as ratios.

**Predict:** At grain 16 (4.2 million leaf tasks) the mutex pool takes 158 ms on 1 thread and the work-stealing pool takes 110 ms. Predict both on 8 threads.

*Answer:* Work stealing: **16.0 ms**, 6.9 times faster than its own 1-thread run (range 15.4 to 17.2 ms). Mutex pool: **1,437 ms**, 9 times *slower* than its 1-thread run (range 1,281 to 1,575 ms). Each extra thread adds another contender for one lock and its cache line. This is lesson 1's knee, measured: with tasks this short the knee is below 2 threads.

**Animation: Speedup on 8 threads vs grain size (2^26 elements)**
1. Work-stealing pool, median of 10 runs, relative to 25.17 ms on 1 thread. Tiny grains drown in per-task cost; 4 tasks cap speedup near 4. The sweet spot is a wide plateau, 4K to 1M.
2. Mutex<VecDeque> pool, same work and splitting. At grain 16 it is 57 times slower than the 25 ms single-thread baseline. It needs grains of 64K and up, where tasks are long enough that the lock is rarely hit.

The grain curve is lesson 2's tradeoff, measured. On 1 thread, grain 16 takes 110 ms against 25 ms for large grains, so each leaf costs about 20 ns of pool overhead (mostly the per-split latch allocation below: the global-counter variant costs about 7 ns), about three times the 6 ns its 16 elements of work take. At grain 16M there are only 4 tasks, the parallelism is 4, and 8 threads give 3.9x. Between those, grains from 4K to 1M all land within about 12 percent of the best, which is why a grain size only needs to be roughly right.

**Animation: Tasks per microsecond vs threads at grain 4096**
1. Mutex<VecDeque> pool: throughput rises to 4 threads and then falls. Lesson 1's model predicted a flat cap past the knee; a real contended lock gets worse, not just full.
2. Work-stealing pool on the same tasks (about 1.5 us each): near-linear to 4 threads and 6 times one thread at 8, with other jobs running and threads unpinned.

At grain 4096 each task computes for about 1.5 us. From the grain-16 run on 8 threads (343 ns per task) the mutex pool's serialized cost is a few hundred nanoseconds per task, so lesson 1's knee $(s+c)/c$ lands at about 5 threads; the measured peak is at 4. The work-stealing pool has no shared queue on the common path and keeps scaling.

> **warn:** A lock-free counter is still a serial section. The same pool with one global outstanding-task counter (a fetch_add per spawn, a fetch_sub per completion) ran grain 16 in 54 ms on 1 thread but 302 ms on 8, because every task moves that counter's cache line between cores (true sharing of one atomic, as in the atomics-cas course). At grain 4096 it scaled fine. The version measured above uses one small latch per split instead, like Rayon's join.

```
struct Node { count: AtomicUsize, parent: Option<Arc<Node>> }

// split: the pushed right half and the continuing left half share a new node
let c = Arc::new(Node { count: AtomicUsize::new(2), parent: t.node.take() });
t.node = Some(c.clone());
let right = Task { lo: mid, hi: t.hi, node: Some(c) };

// a finished leaf counts down, walking up while it was the last of a pair
fn finish(node: Arc<Node>) -> bool {          // true: the whole sum is done
    let mut n = node;
    loop {
        if n.count.fetch_sub(1, AcqRel) != 1 { return false; }
        match &n.parent { Some(p) => { let p = p.clone(); n = p; } None => return true }
    }
}
```
*Completion as a tree of latches: each atomic is shared by two tasks only, so nothing global is touched per task.*

Last, the fences. Six stress runs of 100,000 rounds each, three with the fences and three without, the main thread submitting one task and waiting for it; one run of each kind adds a random spin of up to 30 us before every submission to land in the give-up window. Without the fences no round took longer than 20 ms and no task was stranded, the same as with them.

The reason is hidden fences: crossbeam's `Injector::push` advances its tail with a SeqCst compare-exchange, and its steal operations, including the `steal_batch_and_pop` this pool calls, run a SeqCst fence before reading the tail. The library ordered both sides for us. (A worker's own pushes to its Worker deque carry no SeqCst operation, but a lost wakeup there cannot strand a task: the pushing worker pops it itself.) The pattern itself is real on ARM hardware: the store-buffering test below, which is exactly the shape of the parking protocol, shows it.

```
// thread 0: x = 1; [fence]; r0 = y      thread 1: y = 1; [fence]; r1 = x
litmus trials=1000000 fence=false both_read_0=893570
litmus trials=1000000 fence=false both_read_0=924914
litmus trials=1000000 fence=false both_read_0=698468
litmus trials=1000000 fence=true  both_read_0=0   (each of 3 runs)
```
*Real output, Relaxed stores and loads. Without the fence most trials see both loads run before the other thread's store; with SeqCst fences, none in 3 million. Rates depend on the harness (lockstep here; the memory-ordering course's random-delay harness caught about 6 percent).*

> **key:** A stress test that passes proves little: here it passed because a library hid the fences. Keep the fences your protocol needs even when a library provides them today, and check the protocol with a model checker such as loom (a later course, concurrency-testing, covers it) rather than with luck.

**Quiz:** Your pool runs a job 7 times faster on 8 threads than on 1, but its 1-thread time is 4 times the plain serial loop. What should you change first?
A. Add more threads, since scaling is good
B. Switch to a Mutex<VecDeque> queue
C. Remove the fences from the parking path
D. Raise the grain size so per-task overhead stops dominating the work
E. Steal one task at a time instead of batches

*Answer:* D. Raise the grain size so per-task overhead stops dominating the work. Good scaling of a slow baseline is overhead scaling. With grain 16 above, 20 ns of pool cost per leaf was about three times the leaf's own work; at grain 4K or more the 1-thread run is within about 7 percent of the 25 ms large-grain time and the speedup is real.

**Quiz:** Why does the mutex pool get slower, not just flat, as threads go from 4 to 8 at grain 4096?
A. Contended lock handoffs cost more than uncontended ones (cache-line transfers, sleeping and waking waiters), so the serialized cost per task grows with the number of contenders
B. The FIFO queue runs tasks in the wrong order and computes a wrong sum
C. VecDeque reallocates on every push
D. Eight threads exceed the number of cores

*Answer:* A. Contended lock handoffs cost more than uncontended ones (cache-line transfers, sleeping and waking waiters), so the serialized cost per task grows with the number of contenders. Lesson 1's model assumes a fixed cost c per queue operation. A real lock's cost rises with contention, so past the knee throughput falls. Eight threads are fewer than the 18 cores, and the sums were checked on every run.

**Quiz:** With the parking fences removed the stress test still never stranded a task. What is the right conclusion?
A. The fences were never needed in any work-stealing pool
B. ARM processors never reorder a store with a later load
C. Here the library's own SeqCst operations happened to order both sides; the protocol still needs them, as the litmus test shows
D. 100,000 rounds prove the protocol correct

*Answer:* C. Here the library's own SeqCst operations happened to order both sides; the protocol still needs them, as the litmus test shows. crossbeam's Injector::push uses a SeqCst compare-exchange and steal runs a SeqCst fence, which supply the StoreLoad ordering. The bare litmus test shows the hardware reorders constantly. A passing stress run is weak evidence; a model checker explores the schedules.

## Sources

- [Chase and Lev, Dynamic Circular Work-Stealing Deque (SPAA 2005)](https://www.dre.vanderbilt.edu/~schmidt/PDF/work-stealing-dequeue.pdf)
- [Lê, Pop, Cohen, Zappa Nardelli, Correct and Efficient Work-Stealing for Weak Memory Models (PPoPP 2013)](https://fzn.fr/readings/ppopp13.pdf)
- [Blumofe and Leiserson, Scheduling Multithreaded Computations by Work Stealing (JACM 1999)](https://cs.utexas.edu/~venkatar/sys_perf_analysis/ws_theory.pdf)
- [Arora, Blumofe, Plaxton, Thread Scheduling for Multiprogrammed Multiprocessors (SPAA 1998)](https://people.cs.umass.edu/~emery/classes/cmpsci691s-fall2004/papers/arora98thread.pdf)
- [Tokio blog: Making the Tokio scheduler 10x faster (2019)](https://tokio.rs/blog/2019-10-scheduler)
- [tokio::runtime documentation (multi-thread runtime behavior)](https://docs.rs/tokio/latest/tokio/runtime/index.html)
- [Tokio source: multi_thread/queue.rs](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/scheduler/multi_thread/queue.rs)
- [Go source: runtime/proc.go (scheduler, parking design comment)](https://github.com/golang/go/blob/master/src/runtime/proc.go)
- [crossbeam-deque documentation](https://docs.rs/crossbeam-deque/latest/crossbeam_deque/)
- [rayon::join documentation](https://docs.rs/rayon/latest/rayon/fn.join.html)
- [Java ForkJoinPool documentation](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinPool.html)
- [Frigo, Leiserson, Randall, The Implementation of the Cilk-5 Multithreaded Language (PLDI 1998)](https://people.cs.umass.edu/~emery/classes/cmpsci691w-spring2006/papers/cilk5.pdf)
- [OpenJDK 21 ForkJoinPool.java (joining, helping and compensation notes)](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java)
- [Java ForkJoinTask documentation](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinTask.html)
- [Java ForkJoinPool.ManagedBlocker documentation](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinPool.ManagedBlocker.html)
- [rayon-core source: registry.rs (waiting at a join)](https://github.com/rayon-rs/rayon/blob/main/rayon-core/src/registry.rs)
- [rayon-core ThreadPoolBuilder documentation](https://docs.rs/rayon-core/latest/rayon_core/struct.ThreadPoolBuilder.html)
- [tokio::task::block_in_place documentation](https://docs.rs/tokio/latest/tokio/task/fn.block_in_place.html)
- [tokio::task::spawn_blocking documentation](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html)
- [Tokio source: multi_thread/worker.rs (block_in_place core handoff)](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/scheduler/multi_thread/worker.rs)
- [Tokio source: multi_thread/stats.rs (global queue interval target)](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/scheduler/multi_thread/stats.rs)
- [Little's law (Wikipedia)](https://en.wikipedia.org/wiki/Little%27s_law)
