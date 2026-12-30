# Lock-free stacks and queues: Treiber, Michael-Scott, Vyukov

Build concurrent stacks and queues without locks: the progress ladder, the Treiber stack and elimination, checking linearizability, the Michael-Scott queue in real C++, SPSC and MPMC rings.

Concurrency and memory · Advanced · 9 lessons · about 130 minutes · https://devdump.katkode.com/courses/lock-free-stacks-queues

Why it matters: Lock-free structures depend on CAS with correct ordering.

Prerequisites: [Memory ordering (acquire/release, seq_cst) and the C++/Rust model](https://devdump.katkode.com/courses/memory-ordering.md)

## What you will learn

- Place an algorithm on the progress ladder: blocking, obstruction-free, lock-free or wait-free
- Trace Treiber push and pop, pick their acquire and release orders, and explain elimination backoff
- Check a small concurrent stack or queue history for linearizability and name linearization points
- Explain how the Michael-Scott queue uses a dummy node, counted pointers and helping to stay lock-free
- Write the Michael-Scott queue in C++ with a 16-byte atomic and justify every memory ordering
- Build an SPSC ring with acquire and release and explain why cached indices make it fast
- Compute Vyukov ring sequence numbers and explain why a stalled producer blocks consumers

## Lesson 1: Why a preempted lock holder stalls everyone

In the memory-ordering course you used atomics with acquire and release to publish data between threads. The simplest way to share a stack or queue is still a mutex: take the lock, change the structure, release it. That works, but it has one ugly failure mode.

If the thread holding the lock is **preempted** (the OS scheduler takes its core away), takes a page fault, or simply runs slowly, every other thread that wants the structure waits. Maged Michael and Michael Scott, whose 1996 queue paper is the subject of lesson 5, list exactly these sources of delay (scheduler preemption, page faults, cache misses) as the reason blocking algorithms degrade on multiprogrammed machines. A multiprogrammed machine runs more threads than it has processors, so the scheduler keeps switching threads on and off the cores, and any of them can be paused at any instruction.

**Animation: Three threads, one stalled: lock versus lock-free**
1. With a lock: T1 takes the lock and is preempted at tick 1. T2 and T3 can do nothing until T1 runs again and unlocks at tick 10. Zero operations complete during the stall. (Illustrative schedule, 1 tick per operation.)
2. Lock-free: T1 is preempted in the middle of its operation, but it holds nothing. T2 and T3 keep completing operations, 8 of them by tick 9. When T1 wakes up, its CAS fails because the structure changed, and it simply retries.

**Lock-free** is a progress guarantee, not an implementation style. Michael and Scott define a non-blocking algorithm as one that guarantees: if one or more active processes are trying to operate on the structure, *some* operation completes within a finite number of steps. Maged Michael's 2004 paper on hazard pointers (a scheme for freeing memory safely, sketched in lesson 9) phrases it the same way: whenever a thread takes a finite number of steps, some thread (possibly a different one) has made progress.

Lock-free is one rung on a **progress ladder**. From weakest to strongest:

- **Blocking**: a delayed thread can stop everyone (any lock).
- **Obstruction-free**: a thread finishes if it eventually runs *in isolation*, meaning the others take no steps for long enough (Herlihy, Luchangco and Moir, 2003). Two threads running together may keep undoing each other's work forever.
- **Lock-free**: whenever threads keep taking steps, *some* operation completes. An individual thread may starve.
- **Wait-free**: *every* thread finishes within a bounded number of its own steps.

Each rung implies the ones below it. The separate wait-free-algorithms course covers the top rung and obstruction-freedom in depth.

**Animation: One schedule per rung of the progress ladder**
1. Blocking: T1 holds a lock and is descheduled at tick 1. T2 can take steps but cannot finish anything until T1 runs again at tick 8. (Illustrative schedules, not measurements.)
2. Obstruction-free: both threads run and each one's write aborts the other's attempt, so nothing completes while they overlap. Once T1 stops at tick 6, T2 runs alone and finishes.
3. Lock-free: every failed CAS of T1 means T2's CAS succeeded. T2 finishes four operations while unlucky T1 finishes none. The system progresses; T1 starves.
4. Wait-free: each operation has a bound on its own steps, whatever the other thread does, so T1 and T2 both finish every operation they start.

> **warn:** "No mutex in the code" does not make an algorithm lock-free. If one stalled thread can prevent all others from completing, it is blocking, even if it only uses atomic instructions. Michael and Scott call out published queues that are "lock-free but not non-blocking" for exactly this reason (they use "lock-free" to mean only "uses no locks"; in this course those queues are blocking), and Vyukov says the same of his own bounded queue (lesson 8).

The tool behind every structure here is the compare-and-swap (CAS) retry loop from the atomics-cas course: read the shared word, compute a new value privately, and CAS it in only if the word still holds what you read; on failure, retry with the value the CAS reported. That course covers `compare_exchange_weak` versus `_strong`, LL/SC and what the hardware does; this course only uses the loop.

```
// The universal lock-free update pattern: read, compute, CAS, retry.
std::atomic<int> x{0};

void update() {
    int seen = x.load(std::memory_order_relaxed);
    int desired;
    do {
        desired = f(seen);              // pure computation on a private copy
    } while (!x.compare_exchange_weak(seen, desired));
    // on failure, 'seen' now holds the current value: recompute and retry
}
```
*Every algorithm in this course is a variation of this loop. A failed CAS means another thread's CAS succeeded, which is exactly why the system as a whole makes progress.*

**Predict:** Simplified model: 8 threads each want to push one item and all start at the same instant. In every round, each remaining thread reads `top` and tries its CAS; exactly one CAS wins. How many CAS attempts happen in total before all 8 pushes are done?

*Answer:* **36.** Round 1 has 8 attempts, round 2 has 7, and so on down to 1: $8+7+\dots+1 = 36$. That is 4.5 attempts per completed push. In general $N(N+1)/2$ attempts for $N$ pushes. Lock-free guarantees progress, not efficiency: under heavy contention most CASes fail, and each failure costs a cache-line transfer. A cache line is the block of memory (commonly 64 bytes) that caches move between cores as a unit; a CAS needs its core to own the line exclusively, so every attempt, won or lost, drags the line away from whichever core had it.

**Animation: CAS attempts per completed operation (lockstep model)**
1. Simplified model: everyone retries immediately and exactly one CAS per round wins. Wasted attempts grow linearly with the number of contenders.
2. At 32 contenders it takes 16.5 attempts per success. Real systems add backoff (Michael and Scott used it in their experiments) or spread contention over many locations.

**Backoff** is the standard cure. A thread whose CAS fails waits a little before retrying, so the contenders stop colliding every round. Exponential backoff doubles the waiting limit after each failure (each wait is usually a random amount up to that limit), and bounded means the limit stops growing at a fixed maximum, so no thread ever sleeps for too long.

> **key:** Lock-free means a stalled thread can never stop the others: some operation always completes. It does not promise that any particular thread finishes, and it does not promise speed under contention.

**Quiz:** A queue uses only atomic fetch-add and CAS, no mutex. If a producer is preempted between two of its steps, consumers can never dequeue anything past its slot until it resumes. Is the queue lock-free?
A. Yes, because it uses no locks
B. Yes, because consumers still return (they report empty)
C. No, because one stalled thread can delay the other threads' operations indefinitely
D. No, because fetch-add is not a CAS

*Answer:* C. No, because one stalled thread can delay the other threads' operations indefinitely. The definition is about progress: some operation must complete in finite steps no matter which threads stall. Here other producers can still finish for a while, but every dequeue waits on the stalled one, and an "empty" result is no escape: later enqueues have already returned, so reporting empty would not be linearizable. Using atomics instead of mutexes is irrelevant to the definition.

**Quiz:** A stack's pop works like this: if two threads run pop at the same time they may abort each other's attempts indefinitely, but a pop that runs with no interference always finishes. Which rung is it on, at least?
A. Wait-free
B. Lock-free
C. Obstruction-free, but not necessarily lock-free
D. Blocking

*Answer:* C. Obstruction-free, but not necessarily lock-free. Finishing when run in isolation is exactly obstruction-freedom. Lock-freedom would require that *some* pop completes even while they interfere, which mutual aborting forever violates. It is not blocking, because a descheduled thread cannot stop the others: it cannot prevent another thread from finishing when that thread runs alone.

## Lesson 2: The Treiber stack: one CAS on the top pointer

The oldest and simplest lock-free structure is a stack built as a singly linked list with one shared pointer, `top`. Michael and Scott credit it to Treiber, in IBM research report RJ 5118 (1986), and Michael's hazard-pointer paper traces the same free-list algorithm back to the IBM System/370 documentation. A **free list** is a pool of unused nodes kept for reuse instead of being handed back to the memory allocator; Michael and Scott use a Treiber stack as the lock-free free list for their queue nodes.

The whole state of the stack is one word, so one CAS on that word can push or pop atomically.

```
struct Node { T value; Node* next; };
std::atomic<Node*> top{nullptr};

void push(Node* n) {                    // n is private until the CAS succeeds
    Node* old = top.load(std::memory_order_relaxed);
    do {
        n->next = old;                     // link to the top we saw
    } while (!top.compare_exchange_weak(old, n,
                 std::memory_order_release,    // publish n's fields
                 std::memory_order_relaxed));
}

Node* pop() {
    Node* old = top.load(std::memory_order_acquire);
    while (old && !top.compare_exchange_weak(old, old->next,
                 std::memory_order_acquire,
                 std::memory_order_acquire))
        ;                                  // old was refreshed: retry
    return old;   // DANGER: see lesson 4 before freeing or reusing old
}
```
*Treiber stack in C++. Correct only if popped nodes are never freed or reused while another thread might still be inside pop (lessons 4 and 9).*

**Animation: Push under contention: the CAS catches a lost race**
1. T1 wants to push node X onto a stack whose top is A. It reads top into the private variable old.
2. T1 links X in front of what it saw. X is still private, so this plain store races with nobody.
3. Meanwhile T2 pushes B, so top is now B. T1's CAS compares top (B) with old (A): mismatch, nothing is written, and old is refreshed to B.
4. Back to the loop body: X.next is re-pointed at B, the top T1 now believes in.
5. This time top still equals old, so the CAS installs X. The successful CAS is the instant the push takes effect.

A concurrent structure is **linearizable** if every operation appears to take effect instantaneously at some point between its call and its return (Herlihy and Wing's definition, as quoted by Michael and Scott). That point is the **linearization point**. For the Treiber stack it is the successful CAS on `top`, for both push and pop. Failed CASes change nothing, so they cannot be observed.

For pop, an empty stack is observed at the load that returns null. The next lesson shows how to check a whole history against this definition by hand.

**Why these memory orders.** Push writes `n->value` and `n->next` with plain stores, then publishes `n` with the CAS. Making the successful CAS a *release* and pop's loads of `top` *acquire* creates the happens-before edge from the prerequisite course: a thread that pops `n` is guaranteed to see the fields written before it was pushed.

Pop needs acquire on the failure path too, because a failed CAS reloads `old` and the very next thing pop does is read `old->next`, which another thread wrote before publishing that node.

> **warn:** Pop reads `old->next` after loading `old` but before its CAS. If another thread pops `old` and frees it in that gap, the read touches freed memory. Worse, if the node is reused before the CAS, the CAS can still succeed with a stale `next`. That is the ABA problem, and it is the subject of lesson 4.

**Scaling past one hot word: elimination.** Every Treiber operation CASes the same `top`, so adding threads adds failed CASes, not throughput. Hendler, Shavit and Yerushalmi (SPAA 2004) start from an observation of Shavit and Touitou: a push immediately followed by a pop leaves the stack unchanged. So a push and a pop that meet do not need the stack at all: the pop can take the pusher's value directly.

Their **elimination-backoff stack** uses a side array as the backoff step. A thread whose CAS on `top` fails picks a random slot in a collision array and waits there briefly. If a push and a pop land in the same slot, they exchange the value and both return without touching `top`; otherwise the thread goes back and retries the stack. The range of slots grows or shrinks with load.

**Animation: Elimination backoff: a push and a pop cancel out off the stack**
1. Under contention T1's push and T2's pop both CAS top, and both fail because other threads won those rounds.
2. Instead of retrying top at once, each picks a random slot in the collision array. Both happen to pick slot 1.
3. They collide: T2 takes x straight from T1 and both return. top was never touched, so this pair cost no traffic on the hot word. It is linearized as a push immediately followed by its pop.
4. A thread that meets nobody, or meets a same-type operation (two pushes cannot cancel), goes back and retries its CAS on top. At low load the stack behaves like plain Treiber.

The paper shows the result is still lock-free and linearizable: a stack operation is linearized at its CAS, and an eliminated pair is linearized at the moment they meet, push first. On a 14-node shared-memory machine its synthetic benchmarks showed almost three times the throughput of the Treiber stack at peak load, and the same performance as the simple stack at low load, since elimination is only tried as a backoff after a failed CAS.

**Quiz:** In `push`, T1's CAS fails. What does that tell T1?
A. Its node was lost and must be reallocated
B. Another thread's CAS on top succeeded since T1 read it, so the system made progress and T1 should relink and retry
C. The stack is full
D. A spurious failure always, because compare_exchange_weak never fails otherwise

*Answer:* B. Another thread's CAS on top succeeded since T1 read it, so the system made progress and T1 should relink and retry. In this algorithm, top only changes through a successful CAS. If T1's CAS fails (ignoring rare spurious failures), some other push or pop completed. That is the lock-free argument in one sentence. T1's node is still private and simply gets relinked.

**Quiz:** A colleague changes push's successful CAS to `memory_order_relaxed` to "save a fence". What can go wrong?
A. Nothing, CAS is always sequentially consistent on every CPU
B. Two pushes can both succeed on the same top
C. A popping thread may see the new node pointer but stale or uninitialized value and next fields
D. Pop will spin forever

*Answer:* C. A popping thread may see the new node pointer but stale or uninitialized value and next fields. Atomicity of the CAS is unaffected, so two pushes cannot both win. What is lost is ordering: without release (paired with pop's acquire), the plain stores to n->value and n->next are not guaranteed visible to the thread that pops n. Some CPUs happen to be strongly ordered, but the C++ model allows the bug and compilers may reorder too.

**Quiz:** Why does the elimination array help most exactly when the Treiber stack is at its worst?
A. It makes each CAS on top cheaper
B. It turns the stack into a FIFO queue under load
C. It removes the need for memory ordering on top
D. More contention means more failed CASes and more threads in the array, so more push and pop pairs meet and finish without touching top

*Answer:* D. More contention means more failed CASes and more threads in the array, so more push and pop pairs meet and finish without touching top. Elimination is a backoff path. Few threads in the array rarely meet, so at low load it costs almost nothing. Under heavy load many pushes and pops are waiting at once, collisions become common, and every eliminated pair is one less CAS on the contended top word.

## Lesson 3: Linearizability: checking a concurrent history by hand

A sequential stack is easy to specify: push then pop returns what you pushed. With threads, operations **overlap** in time, so "then" stops being obvious. Suppose T1 calls push(1) and T2 calls push(2) at nearly the same moment, and later T3 pops 1. Is that a correct stack?

To answer, record a **history**: each operation is an interval from its **invocation** (the call) to its **response** (the return, with its result). Two operations whose intervals overlap are **concurrent**; if one returns before the other is invoked, the first **precedes** the second in real time.

Herlihy and Wing (1990) define the condition. A history is **linearizable** if you can pick a single point inside each operation's interval so that, read in the order of those points, the operations form a legal *sequential* history of the object. Formally the order must:

1. **(L1)** be a legal sequential history: every result matches what the sequential stack or queue would return in that order;
2. **(L2)** respect real time: if operation a returns before b is invoked, a comes first.

The chosen order is a **linearization**, and there may be several. An operation still pending at the end may be counted as having taken effect or dropped, whichever makes the history legal.

**Animation: Finding a linearization point inside every interval**
1. The history: T1 push(1) over [0,4], T2 push(2) over [2,6], T3 pop() returns 1 over [5,8], then T1 pop() returns 2 over [7,10]. Overlapping intervals may be ordered either way.
2. Try push(1) at 1, push(2) at 3, then T3's pop at 5.5. The stack is 2 on top of 1, so T3's pop would get 2, but it got 1. This order fails. (Placing T1's overlapping pop first, at 7.2, would rescue this push order.)
3. Order push(2) at 2.5, push(1) at 3.5, T3's pop at 5.5, T1's pop at 7.5. The stack goes [2], [2,1], pops 1, pops 2. Every point lies in its interval: linearizable.
4. Change one result: T1's pop returns empty. Both pushes return by time 6, before T1's pop starts at 7, and only T3's pop can come between. At least one item is left, so no order works: not linearizable.

A brute-force check over all 24 orders of these four operations (a short script) finds exactly three linearizations of the original history, and none once T1's pop returns empty. The search is the whole method: enumerate orders that respect real-time precedence, replay each against the sequential object, and accept if any replay matches every result. It is exponential in the number of overlapping operations, which is why real checkers prune cleverly; the separate jepsen-fault-testing course, which is not a prerequisite here, covers Knossos and the Wing-Gong-Lowe search.

**Proving an implementation, not one history.** For code you cannot enumerate every run, so you name a **linearization point** for each operation: one atomic step, inside the operation, where its effect appears to everyone. For the Treiber stack:

- push: the successful CAS that installs the node on `top`.
- pop that returns a node: the successful CAS that swings `top` to `old->next`.
- pop that returns empty: the read of `top` that saw null, either the first load or a failed CAS that refreshed `old` to null. At that instant the stack really was empty.

A failed CAS that sees a non-null `top` has no linearization point: it changes no shared state, so no other thread can observe it. The operation simply has not taken effect yet.

**Predict:** In the Treiber pop, why can't the linearization point of a successful pop be the *first* load of `top`, the one that read `old`?

*Answer:* Because between that load and the CAS, other threads may push or pop, and the pop's result is fixed only by the CAS. If T1 loads `top` = A, then T2 pushes B, T1's CAS fails and it later pops B. Linearizing at the first load would claim T1 popped A, contradicting its result. The point must be a step after which the result can no longer change, and that is the successful CAS.

> **key:** Herlihy and Wing prove linearizability is **local** (also called composable): a system is linearizable if and only if each object in it is. You can verify the stack and the queue separately and use them together. Sequential consistency, a weaker condition, lacks this property, one reason linearizability is the condition usually expected of concurrent library stacks and queues.

The Michael-Scott paper argues correctness the same way: an enqueue takes effect at the CAS that links its node (E9), a dequeue at the CAS that swings Head (D13). The paper names no point for a dequeue that finds the queue empty; the natural one is its D4 read of a null next pointer, confirmed by D5. Lesson 5 walks through those steps. For catching bugs in real code by running many schedules, see the separate concurrency-testing course, which is not a prerequisite here (loom and ThreadSanitizer).

**Quiz:** A queue history: T1 enq(x) over [0,2]; T2 enq(y) over [3,5]; T1 deq() returns y over [6,8]; T2 deq() returns x over [7,9]. Is it linearizable?
A. No: x was enqueued first, so the first dequeue must return x
B. No: a queue history with two dequeuers is never linearizable
C. Yes, but only if enq(y) is linearized before enq(x)
D. Yes: the two dequeues overlap, so T2's dequeue (x) can be linearized before T1's (y)

*Answer:* D. Yes: the two dequeues overlap, so T2's dequeue (x) can be linearized before T1's (y). enq(x) precedes enq(y) in real time, so x is first in the queue. But the dequeues overlap ([6,8] and [7,9]), so either order is allowed: T2's deq at 7.2 returns x, T1's deq at 7.5 returns y. Exactly one linearization exists. Moving enq(y) earlier is not allowed, because enq(x) returned before enq(y) began.

**Quiz:** Same history, but T2's dequeue now runs over [8.5,10]. Is it linearizable?
A. Yes, the dequeues can still be reordered
B. Yes, because each thread's own operations are in order
C. No: T1's dequeue returns before T2's begins, so it must be linearized first and return x, but it returned y
D. No, because T2's dequeue overlaps no other operation

*Answer:* C. No: T1's dequeue returns before T2's begins, so it must be linearized first and return x, but it returned y. Now deq() = y precedes deq() = x in real time (8 is before 8.5), so the order is forced: enq(x), enq(y), deq, deq. A FIFO queue returns x first, so the history is illegal. It is the same violation as history H2 in Herlihy and Wing's paper: x's enqueue completes before y's begins, yet y comes out first.

## Lesson 4: The ABA problem: when a matching CAS is still wrong

CAS answers one question: *does this word hold the same bits I read earlier?* It cannot answer the question we actually care about: *has anything changed since I read it?*

Michael's hazard-pointer paper defines the **ABA problem**: a thread reads value A from a shared location, other threads change it to B and then back to A, and the first thread's CAS then succeeds as if nothing happened. Michael notes it was first reported in the documentation of CAS on the IBM System/370 and that it affects almost all lock-free algorithms. Pointers are the classic victims, because a freed node's memory is often handed straight back by the allocator.

**Predict:** Stack is A, B, C (A on top). T1 starts a pop: it reads old = A and next = A.next = B, then stalls. T2 pops A, pops B (and frees B), then pushes A back. T1 wakes and runs `CAS(top, A, B)`. What happens?

*Answer:* The CAS **succeeds**, because top holds A again. T1 sets top to B, a node that has been freed. Node C, which was really the second element, is no longer reachable: it is leaked, and the next pop reads freed memory. Nothing in T1's check could tell it that the A it sees now is a different stack state from the A it read.

**Animation: ABA in a Treiber stack pop**
1. Start: top points to A, and the list is A, B, C.
2. T1 begins pop: it reads old = A and next = B into private variables, then is preempted before its CAS.
3. T2 pops A: CAS(top, A, B) succeeds. A is off the stack, but T1 still holds a pointer to it.
4. T2 pops B and frees it: top now points to C. T1's saved next (B) now refers to freed memory.
5. T2 pushes A again (the same node, or a new node the allocator placed at A's old address). The stack is A, C. Its top word holds the same bits it held at the start.
6. T1 wakes: CAS(top, A, B) compares top with A, they match, so top becomes B. The stack now starts at freed memory and C is lost. The CAS was right about the bits and wrong about the state.

**Fix 1: counted (tagged) pointers.** Michael and Scott describe the most common solution: pair the pointer with a **modification counter**, read both together, and increment the counter on every successful CAS. A CAS that expects (A, 0) now fails against (A, 3). Their queue (next lesson) uses exactly this `<ptr, count>` pair for Head, Tail and every next pointer, and lesson 6 shows how the pair becomes one 16-byte atomic in C++.

Counters make ABA very unlikely rather than impossible (a counter can wrap), and there are other ways to get room for a tag. How wide the tag must be, spare pointer bits, array indices and LL/SC are the subject of the separate aba-problem course.

**Animation: The same interleaving with a tag next to the pointer**
1. top holds (pointer A, tag 0). T1 reads the pair and remembers next = B, then stalls.
2. T2 pops A: the CAS writes (B, 1). Every successful CAS bumps the tag.
3. T2 pops B: (C, 2). Then T2 pushes A back: (A, 3). The pointer matches T1's again, the tag does not.
4. T1's CAS expects (A, 0) and finds (A, 3): it fails, reloads (A, 3), reads next = C, and its retry writes (C, 4). The stack is correct.

**Fix 2: never reuse a node while anyone may still hold a reference to it.** If B cannot be freed while T1 holds it, and A cannot come back while T1 holds it, T1's CAS cannot be fooled by recycled memory. That is safe memory reclamation (hazard pointers, epochs, RCU); lesson 9 sketches the options and the separate memory-reclamation course teaches them. Next, counted pointers build a queue.

> **key:** CAS compares bits, not history. Any lock-free algorithm that frees or reuses nodes must either version its pointers or guarantee that no thread can still hold a reference to a node that gets reused.

**Quiz:** Which change, on its own, prevents the ABA failure shown in the diagram?
A. Use compare_exchange_strong instead of compare_exchange_weak
B. Make every load and CAS seq_cst
C. Store a counter next to top that every successful CAS increments, and CAS the pair
D. Read old->next twice and check it did not change

*Answer:* C. Store a counter next to top that every successful CAS increments, and CAS the pair. Strong versus weak only affects spurious failures, and stronger memory ordering does not change what bits the CAS compares. Re-reading next does not close the hole: the reuse can happen between the re-check and the CAS, and the re-read itself may touch freed memory. Only versioning the word (or preventing reuse) makes the stale CAS fail.

## Lesson 5: The Michael-Scott queue: a dummy node and helping

A FIFO queue has two ends, so a single CAS on one word is no longer enough. An enqueue must do two things: link the new node after the last node, *and* move `Tail` to it. No ordinary CAS can update two separate words at once.

Michael and Scott's 1996 paper at PODC (the ACM Symposium on Principles of Distributed Computing), *Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms*, solves this with three ideas:

1. A **dummy node**: `Head` always points to a dummy, which is the first node of the list, so the list is never truly empty, which removes the special cases for empty and single-item queues (a technique they credit to Valois and, earlier, Sites).
2. **Tail may lag**: `Tail` points to the last *or second to last* node.
3. **Helping**: any thread that finds `Tail` lagging advances it before continuing.

The paper numbers every line of its pseudocode, with labels starting E for enqueue and D for dequeue, and this lesson uses the same labels. Three matter most: **E9** is the CAS that links the new node after the last node, **E13** is the CAS a thread uses to help a lagging `Tail` forward, and **E17** is the CAS that swings `Tail` to the node it just linked. The code in this lesson is the paper's pseudocode with an untyped CAS on a `<ptr, count>` pair and no memory orderings; lesson 6 turns it into C++ with an ordering on every access.

**Animation: Two enqueues and a dequeue, step by step**
1. Empty queue: Head and Tail both point to the dummy D, whose next is NULL. Pointers carry a modification count, shown as <ptr, count>.
2. T1 enqueues A. Its CAS on D.next (E9) changes <NULL,0> to <A,1>. This CAS is the moment A is in the queue (the linearization point).
3. T1 is preempted before E17, so Tail still points at D: it lags one node behind. The queue is correct but Tail is stale.
4. T2 enqueues B. It reads Tail = D and D.next = A, which is not NULL, so it helps: CAS Tail from <D,0> to <A,1> (E13). T1 being asleep does not block T2.
5. T2 retries: Tail = A and A.next is NULL, so its E9 CAS links B. Then its E17 CAS swings Tail to <B,2>.
6. T1 wakes and runs its E17: CAS(Tail, <D,0>, <A,1>). Tail is <B,2>, so the CAS fails, and that is fine: someone already did the work.
7. A dequeue reads next = A, copies A's value out first (D12), then CASes Head from D to A (D13). A becomes the new dummy, and its value slot is no longer meaningful. The old dummy D is freed.

**Animation: T2's enqueue of B, with helping**
1. T2 allocates B from the free list with next = <NULL,0>. The node is private.
2. It reads Tail and then Tail's next. Tail points at D, but D.next is A: Tail is lagging because T1 stalled.
3. Re-reading Tail confirms tail and next form a consistent snapshot.
4. next is not NULL, so T2 helps: CAS Tail from <D,0> to <A,1>. Then it loops.
5. Second pass: tail = <A,1>, and A.next is <NULL,0>.
6. Tail is the last node, so T2 tries to link B. The CAS succeeds: B is now in the queue.
7. Finally T2 tries to swing Tail to B. If this CAS failed it would not matter: the next operation would help.

```
bool dequeue(Queue* Q, T* out) {
  Ptr head, tail, next;
  for (;;) {
    head = Q->Head;                         // D2
    tail = Q->Tail;                         // D3
    next = head.ptr->next;                  // D4
    if (head != Q->Head) continue;          // D5: consistent?
    if (head.ptr == tail.ptr) {             // D6: empty or Tail lagging
      if (next.ptr == NULL) return false;   // D7-D8: really empty
      CAS(&Q->Tail, tail, {next.ptr, tail.count + 1}); // D10: help
    } else {
      *out = next.ptr->value;               // D12: read BEFORE the CAS
      if (CAS(&Q->Head, head, {next.ptr, head.count + 1})) // D13
        break;
    }
  }
  free_node(head.ptr);   // D19: old dummy (to a free list)
  return true;
}
```
*Dequeue, transcribed from Figure 1 of the paper (labels D2 to D19 match the paper). Head always points to the dummy; the value lives in the node after it.*

**Why it is correct.** The paper proves five invariants hold at all times (assuming no ABA): the list is connected, nodes are inserted only after the last node, deleted only from the front, Head points to the first node, and Tail points to some node in the list. An enqueue takes effect at the E9 CAS that links its node; a dequeue takes effect at the D13 CAS that swings Head.

**Why it is lock-free.** Every way a loop can repeat (E7 or D5 fails, E8 fails, a CAS fails) implies another thread completed an enqueue or dequeue. A thread that stalls between E9 and E17 leaves Tail lagging by one, and every other thread knows how to fix that.

> **key:** Helping is the general trick for multi-step lock-free updates: leave the structure in a state that any thread can recognise as half-finished and complete on the owner's behalf. Then no thread ever needs to wait for a specific other thread.

**Predict:** Why does dequeue copy `next.ptr->value` at D12 *before* its CAS on Head, instead of after it succeeds?

*Answer:* Once the CAS succeeds, `next` becomes the new dummy and another dequeuer may immediately dequeue past it and free it (D19 frees the *old* dummy). Reading the value afterwards could read a freed or recycled node. The paper's own comment: "Read value before CAS, otherwise another dequeue might free the next node." If the CAS fails, the copied value is simply discarded.

**Measured results.** On a 12-processor SGI Challenge (a Silicon Graphics shared-memory multiprocessor), the paper reports that the new non-blocking queue consistently outperformed the best known alternatives, and that blocking algorithms fared much worse under multiprogramming because an inopportune preemption can block every process. The same paper also gives a **two-lock queue** (separate head and tail locks, made safe by the same dummy node) as the choice for machines without a universal primitive like CAS or LL/SC. A primitive is universal, in Herlihy's sense, when it is strong enough to build a non-blocking version of any shared data structure; plain atomic loads, stores and test-and-set are not.

Note the paper's memory model: nodes come from a Treiber-stack free list and are never returned to the OS, and the `<ptr, count>` pairs need either a double-word CAS or array indices small enough to share one word with the count (lesson 6 builds the double-word version). Freeing nodes to the system allocator safely needs the reclamation schemes sketched in lesson 9.

**Quiz:** A thread in enqueue reads Tail = X and finds X.next is not NULL. What does the algorithm do?
A. Wait until the thread that linked X.next swings Tail
B. Try to CAS Tail forward to X.next, then retry its own enqueue
C. Link its node after X anyway
D. Return failure because the queue is full

*Answer:* B. Try to CAS Tail forward to X.next, then retry its own enqueue. That is E13: Tail is lagging, so the thread helps advance it and loops. Waiting would make the algorithm blocking, and linking after X would break the list because X is not the last node.

**Quiz:** Why does a dequeuer at D6 check `head.ptr == tail.ptr` and, if the queue is non-empty, advance Tail before moving Head?
A. To keep Tail from ever pointing at a dequeued node, so dequeued nodes can be safely reused
B. Because Head and Tail must always be equal
C. To save one CAS in enqueue
D. Because Tail must be moved under a lock

*Answer:* A. To keep Tail from ever pointing at a dequeued node, so dequeued nodes can be safely reused. The paper: the dequeue ensures Tail does not point to the dequeued node or any predecessor, which is what lets dequeued nodes be reused. Valois's earlier algorithm let Tail lag behind Head and could not safely free nodes for exactly this reason.

## Lesson 6: Michael-Scott in real C++: atomics, orderings and counted pointers

The last lesson's pseudocode leaves three things open that a compiler will not: how a `<ptr, count>` pair is read and CASed as one unit, which memory ordering each access needs, and what happens to fields of a node that another thread may be recycling. This lesson answers all three with C++ that compiles and passes a stress test on an arm64 CPU with 128-byte cache lines.

```
#include <atomic>
#include <cstdint>
struct Node;
struct alignas(16) Ptr {                  // the paper's pointer_t
  Node* ptr; uintptr_t count;
  bool operator==(const Ptr& o) const { return ptr == o.ptr && count == o.count; }
};
static_assert(std::atomic<Ptr>::is_always_lock_free, "need a 16-byte CAS");

struct Node {
  std::atomic<uint64_t> value{0};          // atomic on purpose: see the TSan report
  std::atomic<Ptr> next{Ptr{nullptr, 0}};
  std::atomic<Node*> free_next{nullptr};   // free-list link; next keeps its count
};
struct MSQueue {
  alignas(128) std::atomic<Ptr> Head;      // 128: line size on some arm64 CPUs
  alignas(128) std::atomic<Ptr> Tail;      // keeps Head and Tail off one line
  FreeList fl;   // Treiber stack with a counted top; nodes never go back to the OS
};
```
*The types. A 16-byte struct in std::atomic, with a static_assert so the build fails instead of silently falling back to a lock. FreeList is the Treiber stack from lesson 2 with a counted top, linked through free_next so a recycled node keeps the count on next.*

`is_always_lock_free` is a compile-time constant that is true only if this atomic type is lock-free on every machine the build can target (cppreference). For 16 bytes that depends on the target. On arm64 with the Armv8.1 atomics (LSE, as on Apple M-series chips) clang emits a single compare-and-swap-pair instruction. On x86-64 the instruction is `CMPXCHG16B`, which compares RDX:RAX with a 16-byte memory operand and must be used with LOCK to be atomic (Intel's manual, via felixcloutier.com). The original x86-64 baseline does not guarantee it, so without `-mcx16` clang calls a library routine instead. GCC routes a 16-byte `std::atomic` through its libatomic library even with that flag, and MSVC does not treat it as always lock-free by default, so this `static_assert` fails with both. The output below is real; the atomics-cas course explains lock-free checks and the aba-problem course covers spare-bit and index alternatives to a wide CAS.

```
$ clang++ -std=c++20 -O2 lf16.cpp -o lf16 && ./lf16   # arm64, Apple clang 21
is_always_lock_free=1 is_lock_free=1 sizeof=16
$ clang++ -std=c++20 -O2 -S lf16.cpp     # the release CAS on a Ptr becomes
	caspl	x2, x3, x4, x5, [x8]

# the same 16-byte CAS via __atomic builtins, cross-compiled for x86-64 Linux:
$ clang -O2 -S --target=x86_64-linux-gnu w16.c
	callq	__atomic_compare_exchange_16@PLT        # always_lock_free(16) = 0
$ clang -O2 -S --target=x86_64-linux-gnu -mcx16 w16.c
	lock		cmpxchg16b	word(%rip)             # always_lock_free(16) = 1
```
*Real output from an arm64 build. The x86 lines are clang -S only (nothing was run on x86); a C file with __atomic builtins is used because no Linux C++ headers were installed.*

```
void enqueue(uint64_t v) {
  Node* node = fl.pop();                                        // E1
  node->value.store(v, relaxed);                                // E2
  Ptr old = node->next.load(relaxed);                           // E3: ptr = NULL,
  node->next.store({nullptr, old.count}, relaxed);              //     keep the count
  Ptr tail;
  for (;;) {
    tail = Tail.load(acquire);                                  // E5
    Ptr next = tail.ptr->next.load(acquire);                    // E6
    if (!(tail == Tail.load(acquire))) continue;                // E7
    if (next.ptr == nullptr) {                                  // E8
      if (tail.ptr->next.compare_exchange_strong(next,
              {node, next.count + 1}, release, relaxed))       // E9: link
        break;
    } else {
      Tail.compare_exchange_strong(tail,
              {next.ptr, tail.count + 1}, release, relaxed);   // E13: help
    }
  }
  Tail.compare_exchange_strong(tail,
          {node, tail.count + 1}, release, relaxed);           // E17: swing
}
```
*Enqueue with the paper's labels, as tested, except that the tested file spells out memory_order_acquire, memory_order_release and memory_order_relaxed. E3 resets only the pointer, as in the paper, so the count on next keeps growing across reuse.*

**Why these orderings.** E9 is the publication: the enqueuer wrote `value` and reset `next` with relaxed stores, so the successful E9 CAS must be a **release**, and every load that later reads a `next` pointer (E6, D4) must be an **acquire**. Then a dequeuer that sees the new node also sees its value: the message-passing pattern from the memory-ordering course.

The Tail and Head CASes (E13, E17, D10, D13) look like bookkeeping, but they too must be release, and their loads (E5, D2, D3) acquire. A thread that reads `Tail = X` immediately reads `X->next`. Only if the CAS that installed X in Tail was a release, by a thread that itself acquired X from its predecessor's `next`, does a happens-before chain lead back to X's E3 reset. Without that chain the reader may see `X->next` from X's previous life on the free list, helping-CAS Tail onto a stale node, and corrupt the queue.

**Animation: The happens-before chain that makes reading Tail safe**
1. The owner resets X->next to NULL (E3, relaxed), then links X after the last node with a release CAS (E9). The release orders the reset before the link.
2. Before the owner reaches E17, a helper acquire-loads P->next and sees X. Acquire pairs with the owner's release, so the helper now also sees the reset.
3. The helper swings Tail to X with a release CAS (E13). Everything the helper had seen, including X's reset, travels with it.
4. A reader acquire-loads Tail and gets X, then reads X->next. Release-acquire is transitive here, so it is guaranteed to see NULL or something newer, never X's stale next from its last life.
5. Counterfactual: make E13 relaxed and the chain breaks at the helper. The C++ model then lets the reader see an old X->next instead of the NULL above, and its own E13 can swing Tail to a node that is no longer in the queue.

```
bool dequeue(uint64_t* out) {
  Ptr head;
  for (;;) {
    head = Head.load(acquire);                                  // D2
    Ptr tail = Tail.load(acquire);                              // D3
    Ptr next = head.ptr->next.load(acquire);                    // D4
    if (!(head == Head.load(acquire))) continue;                // D5
    if (head.ptr == tail.ptr) {                                 // D6
      if (next.ptr == nullptr) return false;                    // D7-D8
      Tail.compare_exchange_strong(tail,
              {next.ptr, tail.count + 1}, release, relaxed);   // D10
    } else {
      *out = next.ptr->value.load(relaxed);                     // D12
      if (Head.compare_exchange_strong(head,
              {next.ptr, head.count + 1}, release, relaxed))   // D13
        break;
    }
  }
  fl.push(head.ptr);        // D19: release CAS; fl.pop() loads with acquire
  return true;
}
```
*Dequeue. Failure orderings are relaxed: a failed CAS's result is thrown away and the loop reloads everything with acquire. (The lesson 2 stack's pop differs: it reuses the value a failed CAS returns, so it needs acquire on failure.)*

**Why `value` is atomic.** At D12 a dequeuer reads the value of `next` before its D13 CAS. If it stalls there, other dequeuers can move Head past that node twice, so the node itself becomes the old dummy and goes to the free list, and an enqueuer can pop it and write a new value at E2, all before the first dequeuer reads. Its D13 then fails and the value is discarded, so the algorithm is right, but in C++ a plain read racing with a plain write is a data race, which is undefined behaviour. ThreadSanitizer finds it at once. With `value` as a plain `uint64_t`, every one of 3 runs of a 2-producer, 2-consumer test reported the race below; with `std::atomic<uint64_t>` and relaxed accesses, 0 warnings in 3 runs.

```
$ clang++ -std=c++20 -O1 -g -fsanitize=thread stress_plain.cpp   # value is a plain uint64_t
$ ./stress_plain_tsan 2 2 20000
WARNING: ThreadSanitizer: data race
  Write of size 8 at 0x00010b202040 by thread T1:
    #0 MSQueue::enqueue(unsigned long long) msq_plain.hpp:42     // E2: node->value = v
  Previous read of size 8 at 0x00010b202040 by thread T4:
    #0 MSQueue::dequeue(unsigned long long*) msq_plain.hpp:74    // D12: *out = next.ptr->value
  Location is heap block of size 48 ... allocated by thread T1:
    #1 FreeList::pop() msq_plain.hpp:31
```
*Real ThreadSanitizer output (trimmed; comments added). The write is E2 reusing a node; the earlier read is a stale D12 whose CAS will fail.*

**The baseline: the two-lock queue.** The same paper gives a blocking queue with a lock for Head and a lock for Tail, made safe by the same dummy node, so one enqueuer and one dequeuer can run in parallel. In their measurements on a 12-processor SGI Challenge, the non-blocking queue beat all alternatives once three or more processors were active; the two-lock queue beat a single lock above 5 processors on a dedicated machine, and the authors recommend it for machines that are not multiprogrammed and lack a universal primitive such as CAS or LL/SC.

Measure before choosing. The bars below are one run of both queues with no work between operations.

**Animation: Measured: Michael-Scott vs two-lock (median of 5 runs)**
1. 200,000 items per producer, consumers polling an often-empty queue. MS: 13.1, 9.3, 5.9 Mops/s (spread 11.4-14.5, 9.0-9.4, 5.8-6.0). Two-lock: 85.4, 20.5, 33.3 (53.5-86.0, 20.0-26.0, 32.6-34.1).
2. Here the two-lock queue won at every size: a briefly held lock costs little more than one atomic, while MS does several 16-byte loads and two CASes per enqueue on lines the other side keeps writing. Its win is under preemption, not shown here, and these numbers are noisy: the two-lock runs vary widely, and consumers often poll an empty queue.

> **warn:** "Lock-free" is a progress guarantee, not a speed guarantee. On a dedicated machine with threads that are never descheduled, a well-built lock can win, as it did here. The 1996 paper's blocking queues collapsed under multiprogramming, where a preempted lock holder stalls everyone; that is the case lock-freedom pays for. Morrison and Afek (2013) also report that both Michael-Scott queues stop scaling past low concurrency because every thread contends on Head and Tail.

**Testing it.** The stress test runs P producers that each enqueue the numbers 0 to N-1 tagged with their id, and C consumers that record what they get. It then checks two properties that any linearizable FIFO queue must have: every value is dequeued **exactly once**, and each consumer sees each producer's values in **increasing order** (per-producer FIFO). Run it both optimized and under ThreadSanitizer.

```
$ ./stress_tsan 4 4 10000 m        # value atomic, built with -fsanitize=thread
ms P=4 C=4 N=10000 total=40000 dup=0 fifo_violations=0 missing=0
(0 ThreadSanitizer warnings in each of 3 runs)
$ ./stress 4 4 200000 m             # optimized build, 5 runs
ms P=4 C=4 N=200000 total=800000 dup=0 fifo_violations=0 missing=0  6.0 Mops/s
(dup=0 fifo_violations=0 missing=0 in all 5 runs)
```
*Real output. Passing proves only that these schedules on one machine found no bug.*

A stress test samples a few schedules on one machine, and an arm64 or x86 chip shows only some of the reorderings the C++ model allows; x86 hardware already gives plain loads acquire and plain stores release behaviour, so a relaxed E13 would likely pass every test there. The separate concurrency-testing course, which is not a prerequisite here, covers exploring schedules systematically with loom and what ThreadSanitizer can and cannot see.

**Quiz:** A reviewer wants E17 (swing Tail after linking) to be relaxed, arguing "if it fails, someone helps anyway". What is the real risk?
A. A thread that later acquire-loads Tail and gets the new node has no happens-before edge to that node's reset of next, so it may read a stale next and swing Tail to a bogus node
B. None: E17's success or failure never matters
C. The CAS may succeed twice
D. Relaxed CAS is not atomic on arm64

*Answer:* A. A thread that later acquire-loads Tail and gets the new node has no happens-before edge to that node's reset of next, so it may read a stale next and swing Tail to a bogus node. Atomicity is unaffected by ordering, and a failed E17 is indeed harmless. The problem is a *successful* relaxed E17: readers of Tail then inherit nothing from the owner, so their read of X->next is unordered with the E3 reset and can return X's previous-life pointer.

**Quiz:** Why can the dequeuer's read of `value` at D12 be a relaxed atomic load rather than an acquire?
A. Because values are never shared
B. Because the CAS at D13 is a full fence
C. Because the acquire load of next at D4 already synchronizes with the enqueuer's E9 release, which was ordered after the E2 write of value
D. It cannot: it must be seq_cst

*Answer:* C. Because the acquire load of next at D4 already synchronizes with the enqueuer's E9 release, which was ordered after the E2 write of value. D4 reads next with acquire; if it reads the node linked by E9 (release), everything that thread wrote before E9, including E2, is visible. The value load only needs to be atomic so that a racing reuse is not undefined behaviour; a stale value is thrown away when D13 fails.

## Lesson 7: The SPSC ring buffer: one producer, one consumer, no CAS at all

Most real queues have exactly one writer and one reader: a network thread handing packets to a worker, an audio callback feeding a mixer. With a **single producer and single consumer (SPSC)**, a fixed array used as a ring needs no CAS at all.

Tiny example, capacity 4: the producer writes items into slots 0, 1, 2, 3, 0, 1, ... and advances `tail`; the consumer reads them in the same order and advances `head`. The trick is ownership: **only the producer ever writes `tail` and only the consumer ever writes `head`**. Each index has one writer, so plain atomic loads and stores are enough; no read-modify-write is needed.

Lamport described this queue in 1983 (*Specifying Concurrent Program Modules*, ACM TOPLAS): an array Q of m slots and two integers HEAD and TAIL, both starting at 0. PUT waits while TAIL minus HEAD equals m, writes `Q[TAIL mod m]` and then increments TAIL; GET waits while TAIL minus HEAD is 0, reads `Q[HEAD mod m]` and then increments HEAD. Because the indices count forever and are only reduced to a slot when used, TAIL minus HEAD is the number of items, and all m slots are usable. (Many implementations instead wrap the indices and leave one slot empty to tell full from empty, as Rigtorp's article does.)

```
// One producer thread calls try_push, one consumer thread calls try_pop.
// head and tail only grow; slot = index & mask (capacity is a power of 2).
struct Ring {
  std::vector<uint64_t> buf; size_t mask;          // buf.size() == capacity
  alignas(128) std::atomic<size_t> head{0};        // written only by the consumer
  alignas(128) std::atomic<size_t> tail{0};        // written only by the producer

  bool try_push(uint64_t v) {
    size_t t = tail.load(std::memory_order_relaxed);       // own index
    size_t h = head.load(std::memory_order_acquire);       // slot really free?
    if (t - h == buf.size()) return false;                 // full
    buf[t & mask] = v;                                     // plain write
    tail.store(t + 1, std::memory_order_release);          // publish the slot
    return true;
  }
  bool try_pop(uint64_t& v) {
    size_t h = head.load(std::memory_order_relaxed);       // own index
    size_t t = tail.load(std::memory_order_acquire);       // pairs with push
    if (h == t) return false;                              // empty
    v = buf[h & mask];
    head.store(h + 1, std::memory_order_release);          // give the slot back
    return true;
  }
};
```
*A Lamport ring in C++ with try_ operations, as tested. Unsigned subtraction t - h stays correct even after the counters wrap around 2 to the 64.*

**Animation: Capacity 4: head and tail chase each other around the ring**
1. Empty: head = tail = 0. tail - head = 0 items.
2. Push a, b, c: each writes slot tail & 3, then stores tail + 1 with release. tail = 3, head = 0, so 3 items.
3. Pop returns a and stores head = 1 with release, handing slot 0 back to the producer.
4. Push d into slot 3 (t = 4), then e: 4 - 1 = 3 < 4, so e goes to slot 4 & 3 = 0. The ring has wrapped; tail = 5.
5. Push f: tail - head = 5 - 1 = 4 = capacity, so the ring is full and try_push returns false without writing anything.
6. Pop returns b (head = 2). Now 5 - 2 = 3, so f fits in slot 5 & 3 = 1 and tail = 6. Order out is a, b, then c, d, e, f.

**The orderings, both directions.** The producer's release store of `tail` pairs with the consumer's acquire load of `tail`: a consumer that sees tail = t + 1 also sees the item written to slot t. That is the publish direction.

The other direction is easy to miss. The consumer's release store of `head` pairs with the producer's acquire load of `head`, so the consumer's *read* of a slot happens before the producer *overwrites* it on the next lap. Each side loads its own index relaxed, because only it ever writes that index. The SPSCQueue library uses exactly this pattern (acquire loads of the other side's index, release stores of its own).

**Wait-free.** `try_push` and `try_pop` each run a fixed number of steps and never retry, whatever the other thread is doing, so both are **wait-free**: the top rung of lesson 1's ladder. Rigtorp's SPSCQueue documents itself as a wait-free SPSC queue. The waiting versions are different: Lamport's PUT spins while the ring is full, and SPSCQueue's `push` loops until a slot frees up. Those wait for the other thread to act, so they are blocking by definition, which is usually what you want at the edge of a pipeline.

**Making it fast.** Rigtorp's article explains why the plain ring still moves cache lines on every operation: each push writes `tail` and reads `head`, each pop writes `head` and reads `tail`, so the two index lines bounce between the cores about once per item. Two fixes:

1. **Pad** `head` and `tail` onto separate cache lines (the separate false-sharing course, not a prerequisite here, goes deeper) so a write to one does not invalidate the other; lines are 64 bytes on most x86 chips and 128 bytes on Apple's arm64 chips, which is why this code pads to 128.
2. **Cache the other side's index.** The producer keeps a private copy of `head` and reloads the shared one only when the ring *looks* full; the consumer does the same with `tail` when it looks empty. If the consumer sees 100 items available, the next 99 pops never read `tail`, and their stores to `head` stay in the consumer's own cache until the producer next refreshes its copy.

```
alignas(128) size_t head_cache = 0;   // producer-private copy of head
alignas(128) size_t tail_cache = 0;   // consumer-private copy of tail

bool try_push(uint64_t v) {
  size_t t = tail.load(std::memory_order_relaxed);
  if (t - head_cache == buf.size()) {                 // looks full: refresh
    head_cache = head.load(std::memory_order_acquire);
    if (t - head_cache == buf.size()) return false;
  }
  buf[t & mask] = v;
  tail.store(t + 1, std::memory_order_release);
  return true;
}   // try_pop mirrors it with tail_cache, reloading tail only when h == tail_cache
```
*The cached-index version (as tested). The cached copies are private, so they are plain variables, each on its own padded line that only its owner touches.*

**Animation: Measured: what padding and caching buy (median of 5 runs)**
1. 20 million items through a 1,024-slot ring, rerun in review. Unpadded 16.2 (10.2-16.6), padded 13.2 (13.1-13.2), padded plus cached 63.6 (53.8-69.1) million items per second.
2. Padding alone did not help here: each side still reads the other's index every operation, so a line moves per item either way. Caching removes most of those reads: about 5x the padded ring. An earlier run on a busy machine gave only 29.

Rigtorp's own measurement on an AMD Ryzen 9 3900X, with the two threads on different core complexes, went from 5.5 million items per second for a padded ring to 112 million with cached indices, and roughly 3 cache misses per item fell to a small fraction. The size of the gain depends on the machine, but the direction is the same.

The LMAX Disruptor applies a related idea: a consumer that finds the producer's cursor several steps ahead processes all of those entries before touching the shared sequence again, and each sequence has a single writer.

**Where you meet it.** Linux io_uring is built from two of these rings shared between an application and the kernel. For the submission ring the application is the producer: it fills the entry at `tail & ring_mask` and then stores the tail with `memory_order_release`; for the completion ring the kernel produces and the application loads the tail with acquire, reads entries and stores the head with release (io_uring(7) man page). The separate io-uring course, not a prerequisite here, covers the rings in depth.

**Predict:** Two producer threads share this ring. Both load tail = 7 at the same moment and the ring has room. What happens?

*Answer:* Both write slot 7 & mask, so one item overwrites the other, and both store tail = 8. One item is lost and the consumer may read a half-old slot. The single-writer rule is the whole correctness argument: with two producers, **claiming** a slot needs an atomic read-modify-write (a CAS or fetch-and-add on the position), and because claiming and filling are now separate steps, each slot needs its own "ready" mark so a consumer does not read a claimed but unfilled slot. That is exactly Vyukov's per-cell sequence number in the next lesson.

**Quiz:** In try_push, what is the weakest ordering on the store to `tail` that is still correct?
A. release, so the slot write is visible to a consumer that acquire-loads the new tail
B. relaxed, because only the producer writes tail
C. seq_cst, because two threads are involved
D. acq_rel, because it is a read-modify-write

*Answer:* A. release, so the slot write is visible to a consumer that acquire-loads the new tail. Single-writer makes relaxed enough for *atomicity* of tail, but not for the data: without release, a consumer could see tail advance and read the slot before the item's bytes arrive. It is a plain store, not a read-modify-write, so acq_rel does not apply, and nothing here needs a single global order.

**Quiz:** A developer makes the consumer's store to `head` relaxed, reasoning that the consumer only reads the slots. What can break?
A. Nothing, reads never race
B. The consumer may see stale items
C. tail may go backwards
D. The producer may see the new head, reuse the slot and overwrite it before the consumer's read of that slot has completed

*Answer:* D. The producer may see the new head, reuse the slot and overwrite it before the consumer's read of that slot has completed. Release on head orders the consumer's read of the slot before the hand-back. Without it the producer's write on the next lap is not ordered after that read, which is a data race in C++ and can return the new value instead of the old one on weakly ordered hardware.

## Lesson 8: Vyukov's bounded MPMC queue: a sequence number per cell

Linked queues allocate a node per item and must solve reclamation. If you know the maximum size up front, an array **ring buffer** avoids both. The last lesson's SPSC ring worked because each index had one writer. With many producers and many consumers (**MPMC**) two threads can claim the same slot, and a claimed slot may not be filled yet.

Dmitry Vyukov's bounded MPMC queue (published on the 1024cores site) gives every cell its own atomic **sequence number**. Two counters, `enqueue_pos_` and `dequeue_pos_`, only ever increase; a position maps to a cell with `pos & mask`, which is why the capacity must be a power of two. The mask is capacity minus 1: for capacity 4 it is binary 11, so `pos & mask` keeps the low two bits of `pos`, which is `pos` mod 4 (positions 0, 4 and 8 all land in cell 0). That bit trick equals the remainder only when the capacity is a power of two. One pass of the positions around the ring is called a **lap**. The cell's sequence number says whose turn it is.

$$
\text{enqueue at } pos:\ \ d = seq - pos \;\begin{cases} 0 & \text{free: try CAS on enqueue\_pos}\\ <0 & \text{full}\\ >0 & \text{another producer took it: reload} \end{cases} \qquad \text{dequeue: } d = seq - (pos+1)
$$
*Initially cell i has seq = i. A producer that fills position pos sets seq = pos + 1. A consumer that empties it sets seq = pos + capacity, which is exactly the position the next lap's producer will hold.*

From those rules each side computes a difference. A producer at position `pos` reads the cell's `seq` and takes the difference d, which is seq minus pos. If d is 0 the cell is free for exactly this position, so it tries a CAS on `enqueue_pos_` to claim it. If d is negative the cell still holds an item from the previous lap, so the queue is full. If d is positive another producer already claimed this position, so it reloads `pos` and tries again. A consumer does the same with d equal to seq minus (pos plus 1), because a full cell holds pos plus 1.

```
bool enqueue(T const& data) {
  cell_t* cell;
  size_t pos = enqueue_pos_.load(memory_order_relaxed);
  for (;;) {
    cell = &buffer_[pos & buffer_mask_];
    size_t seq = cell->sequence_.load(memory_order_acquire);
    intptr_t dif = (intptr_t)seq - (intptr_t)pos;
    if (dif == 0) {                       // cell is free for this pos
      if (enqueue_pos_.compare_exchange_weak(pos, pos + 1,
                                             memory_order_relaxed))
        break;                            // claimed it
    } else if (dif < 0) {
      return false;                       // full
    } else {
      pos = enqueue_pos_.load(memory_order_relaxed); // lost race
    }
  }
  cell->data_ = data;
  cell->sequence_.store(pos + 1, memory_order_release); // publish
  return true;
}
```
*Vyukov's enqueue (dequeue mirrors it with dif = seq - (pos + 1) and stores pos + capacity). From the 1024cores page; the original also pads the two counters onto separate 64-byte cache lines.*

**Animation: Capacity 4: sequence numbers drive every decision**
1. Fresh queue: cell i has sequence i, both counters are 0. Empty cells are shown as -.
2. Enqueue a at pos 0: cell 0 has seq 0, so d = 0. CAS enqueue_pos 0 to 1, write a, then store seq = 1 with release.
3. Enqueue b, c, d the same way. Each cell's seq is now pos + 1, meaning "full, ready for the consumer of that pos". enqueue_pos is 4.
4. Enqueue e at pos 4: it maps to cell 0, whose seq is 1. d = 1 - 4 = -3 < 0, so the queue is full and enqueue returns false without any CAS.
5. Dequeue at pos 0: d = 1 - (0 + 1) = 0. CAS dequeue_pos to 1, read a, then store seq = 0 + 4 = 4: the seq that the lap-2 producer at pos 4 expects.
6. Enqueue e at pos 4 now sees seq 4, d = 0, and succeeds. Cell 0 becomes seq 5. The ring has wrapped once.
7. Two dequeues take b and c, leaving their cells at seq 5 and 6, ready for pos 5 and pos 6.
8. Producer P1 claims pos 5 (cell 1) with its CAS, so enqueue_pos is 6, and then is preempted before it writes data or stores seq.
9. Producer P2 enqueues g at pos 6 (cell 2) and completes: seq[2] = 7. P2 was not blocked by P1.
10. Consumers take d and e. At pos 5 they find cell 1 with seq 5: d = 5 - 6 = -1, so dequeue returns false, looking empty, even though g is committed in cell 2. Nobody can get past P1's slot.
11. P1 resumes, writes f and stores seq = 6. The cell is ready again.
12. Dequeues at pos 5 and 6 now return f and then g, in order. Both counters are 7 and the queue is empty.

**Predict:** While P1 was stalled, before it resumed and published f, could any amount of retrying by consumers have delivered g?

*Answer:* No. Consumers take positions strictly in order through `dequeue_pos_`, and position 5 belongs to P1 until it publishes. A stalled producer that has claimed a slot blocks every consumer behind it. Producers are fine (P2 finished), but the system as a whole cannot dequeue, which is why the queue is not lock-free in the formal sense.

> **warn:** Vyukov is explicit: the queue is "not lockfree in the official meaning, just implemented by means of atomic RMW operations w/o mutexes" (RMW is read-modify-write: an instruction such as CAS or fetch-add that reads and writes a location in one indivisible step) and classifies it as having blocking producers and consumers. It is still excellent in practice; just do not cite it as a lock-free progress guarantee.

**Why it is fast.** Vyukov states the cost is exactly one CAS per enqueue or dequeue, with no dynamic allocation, and that producers and consumers do not touch the same data while the queue is not empty. Vyukov reports about 75 cycles per operation on average in a synthetic multi-threaded benchmark on a dual-core laptop (one machine, one benchmark).

**Why relaxed is enough on the counters.** The CAS on `enqueue_pos_` only decides *who* owns a position. The data handoff goes through the cell: the producer's release store of `seq` pairs with the consumer's acquire load of `seq`, so the consumer sees `data_`. Same pattern as the prerequisite course, applied per cell. The 64-byte padding keeps the two counters off a shared cache line; Apple's arm64 chips use 128-byte lines, and C++17's `std::hardware_destructive_interference_size` names the right padding for the target. If both counters sat in one line, every producer CAS on `enqueue_pos_` would pull the line away from the consumers and every consumer CAS would pull it back, even though they touch different variables; this ping-pong is called **false sharing**.

**In production.** Rust's `crossbeam_queue::ArrayQueue` says in its source that it is based on Vyukov's bounded MPMC queue. It packs a *lap* number into the high bits of each index stamp (a stamp is the integer stored in a counter or slot: its low bits give the cell index and its high bits count laps), with `one_lap` set to the smallest power of two greater than the capacity, so the capacity itself need not be a power of two: capacity 4 gives one_lap = 8, capacity 100 gives 128. Its unbounded sibling `SegQueue` is a linked list of small array segments, which crossbeam documents as somewhat slower because segments must be allocated.

**Beyond one CAS per operation.** Vyukov's claim step is a CAS loop on `enqueue_pos_`, so under heavy contention many claims fail and retry, the same waste the atomics-cas course measures for CAS loops. Morrison and Afek's LCRQ (PPoPP 2013) instead claims ring slots with **fetch-and-add**, which always succeeds, and links full rings in a Michael-Scott style list so the queue is unbounded and lock-free. They argue it is the work wasted by failed CASes, more than the cost of synchronizing, that hurts CAS-based queues, and report LCRQ outperforming earlier queues by 1.5 to 2.5 times on a four-socket x86 server. The x86 in its title is about fetch-and-add: in the paper's survey of 2013 architectures only x86 had it as an always-succeeding instruction. Its cells also use a double-width CAS.

**Quiz:** Capacity 8. A consumer at dequeue_pos 13 reads cell 13 & 7 = 5 and sees seq = 13. What does it conclude?
A. The cell holds the item for pos 13, so try the CAS
B. The producer for pos 13 has not published yet: from this consumer's view the queue is empty (return false)
C. Another consumer already took pos 13, reload
D. The queue is full

*Answer:* B. The producer for pos 13 has not published yet: from this consumer's view the queue is empty (return false). Dequeue computes d = seq - (pos + 1) = 13 - 14 = -1 < 0, which means empty (or the producer for 13 has claimed but not finished). The cell becomes ready when the producer stores seq = 14.

**Quiz:** Why must the capacity be a power of two in Vyukov's original code?
A. Because CAS only works on power-of-two addresses
B. So that the cell index is pos & buffer_mask_, a cheap mask that stays consistent as pos grows forever
C. So that sequence numbers never wrap
D. Because cache lines are 64 bytes

*Answer:* B. So that the cell index is pos & buffer_mask_, a cheap mask that stays consistent as pos grows forever. The constructor asserts buffer_size is a power of two and stores buffer_size - 1 as the mask. Masking only equals pos mod capacity for powers of two. crossbeam lifts the restriction by splitting stamps into an index and a lap instead.

## Lesson 9: Freeing removed nodes, and choosing a queue

Every linked structure in this course removes nodes that another thread may still be reading: the Treiber pop reads `old->next`, the Michael-Scott dequeue reads `head.ptr->next`. With a lock, the remover knows nobody else is inside, so it can call `free`. Without one it cannot know, and freeing early causes use-after-free and ABA (lesson 4).

The 1996 queue sidestepped this with a free list that reuses nodes only as queue nodes and never returns memory to the system. Valois's earlier reference-counting scheme had a worse problem: Michael and Scott report that a queue holding at most 12 items ran out of a 64,000-node free list several times in runs of ten million enqueues and dequeues, because one delayed reader pins every node after the one it references.

Three families of answers, each taught in full by the separate memory-reclamation course:

- **Hazard pointers** (Michael, 2004): before dereferencing a node a reader publishes its address in a per-thread slot, then re-reads the shared pointer to confirm the node is still reachable. A remover **retires** nodes into a private list and frees only those no hazard slot names. A stalled reader pins just the few nodes it names.
- **Epoch-based reclamation** (Fraser): readers announce the global epoch on entry; retired nodes wait until every active reader has moved on, which crossbeam-epoch treats as two epochs later. Reads are cheap, but one reader stalled inside its critical region stops all reclamation.
- **RCU** (the Linux kernel's read-copy-update): an update is split into a removal phase and a reclamation phase, and reclamation waits for a grace period in which every reader that was active during the removal has finished (`synchronize_rcu()` or `call_rcu()`).

**Animation: A protected pop racing a remover**
1. T1 loads top = A and publishes A in its hazard slot.
2. T1 re-reads top. It is still A, so A was in the stack after the hazard became visible: T1 may now read A->next safely.
3. T2 pops A and retires it. Its scan finds A in T1's hazard slot, so A stays in T2's retired list instead of being freed.
4. T1's own CAS now fails (top is B). It clears its hazard and retries from the top.
5. On T2's next scan nothing points at A, so it is freed. A stalled reader can delay only the few nodes its hazard pointers name, never the whole retired list.

> **warn:** The tradeoff in one line: hazard pointers bound how much garbage can wait, at the cost of a publish and re-check on every pointer a reader follows; epochs and RCU make reads nearly free, but a reader that stalls in its critical region holds back every retired node.

**What ships today.** crossbeam-epoch provides `pin()`, `Atomic`, `Shared` and deferred destruction for Rust. Meta's Folly library ships hazard pointers, and proposal P2530 (Hazard Pointers for C++26) brought a `<hazard_pointer>` header into C++26, alongside proposal P2545's `<rcu>` header for read-copy-update.

A practical decision guide that follows from this course:

- Exactly one producer and one consumer: the SPSC ring of lesson 7, wait-free and with no CAS at all (Boost.Lockfree `spsc_queue` and Folly `ProducerConsumerQueue` in C++, JCTools `SpscArrayQueue` in Java).
- Many producers, one consumer: a list that producers push onto with a CAS loop and whose single consumer takes the whole chain with one exchange, then reverses it to restore arrival order (the separate aba-problem course shows why it needs no tag).
- Known maximum size: an array ring in the Vyukov style (crossbeam `ArrayQueue`, or Folly `MPMCQueue` in C++), with no allocation per item, accepting its blocking corner case.
- Unbounded MPMC FIFO: Michael-Scott or a segmented variant (crossbeam `SegQueue`), plus EBR or hazard pointers; Java's `ConcurrentLinkedQueue` is based on the Michael-Scott queue.
- LIFO free lists and work pools: Treiber stack plus tags or reclamation (Boost.Lockfree `stack` uses tags).
- Low contention and no preemption worries: a plain mutex is simpler and often fine.

> **key:** Lock-free data structures are two problems: the CAS protocol that keeps the structure consistent, and the reclamation scheme that keeps removed nodes alive until no thread can still be reading them. Get both right, or use a library that has; in a garbage-collected language such as Java or Go, the collector never reuses a node while any thread still holds a reference, so reclamation, and the ABA that comes from reuse, mostly go away.

**Quiz:** A service uses epoch-based reclamation. One worker thread pins, then blocks on a slow network call while still pinned. What happens?
A. Nothing: EBR is lock-free
B. Other threads deadlock immediately
C. The global epoch stops advancing past one step beyond that thread's epoch, so retired memory grows without bound until it unpins
D. The stalled thread's reads become unsafe

*Answer:* C. The global epoch stops advancing past one step beyond that thread's epoch, so retired memory grows without bound until it unpins. Advancement requires every pinned participant to be in the current epoch. The stalled thread is fine and other threads keep operating, but garbage bags can no longer age by 2 epochs, so memory grows. Keep pinned regions short and never block inside them.

**Quiz:** You need a fixed-capacity MPMC queue between 16 producers and 16 consumers, and producers may be preempted. Which statement is accurate?
A. A Vyukov-style ring has one CAS per operation and no per-item allocation, but a producer preempted after claiming a slot can delay consumers behind it
B. A Vyukov-style ring is wait-free
C. Only a Michael-Scott queue can be bounded
D. A Treiber stack gives FIFO order if you pop twice

*Answer:* A. A Vyukov-style ring has one CAS per operation and no per-item allocation, but a producer preempted after claiming a slot can delay consumers behind it. That is the tradeoff from lesson 8 exactly: cheap and allocation-free, blocking in the corner case where a claimant stalls. If that corner case is unacceptable, use a truly lock-free design and pay for reclamation.

## Sources

- [Michael and Scott, Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms (PODC 1996)](https://www.cs.rochester.edu/~scott/papers/1996_PODC_queues.pdf)
- [Vyukov, Bounded MPMC queue (1024cores)](https://sites.google.com/site/1024cores/home/lock-free-algorithms/queues/bounded-mpmc-queue)
- [Michael, Hazard Pointers: Safe Memory Reclamation for Lock-Free Objects (IEEE TPDS 2004)](https://web.archive.org/web/20241126235718/https://www.cs.otago.ac.nz/cosc440/readings/hazard-pointers.pdf)
- [Fraser, Practical lock-freedom (Cambridge tech report UCAM-CL-TR-579)](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-579.pdf)
- [cppreference: std::atomic compare_exchange_weak / strong](https://en.cppreference.com/w/cpp/atomic/atomic/compare_exchange)
- [crossbeam-queue ArrayQueue source](https://github.com/crossbeam-rs/crossbeam/blob/master/crossbeam-queue/src/array_queue.rs)
- [crossbeam-queue SegQueue docs](https://docs.rs/crossbeam-queue/latest/crossbeam_queue/struct.SegQueue.html)
- [crossbeam-epoch docs](https://docs.rs/crossbeam-epoch/latest/crossbeam_epoch/)
- [crossbeam-epoch internals (epoch advance and bag expiry)](https://github.com/crossbeam-rs/crossbeam/blob/master/crossbeam-epoch/src/internal.rs)
- [P2530R3: Hazard Pointers for C++26](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2530r3.pdf)
- [Herlihy and Wing, Linearizability: A Correctness Condition for Concurrent Objects (TOPLAS 1990)](https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf)
- [Herlihy, Luchangco and Moir, Obstruction-Free Synchronization (ICDCS 2003)](https://cs.brown.edu/~mph/HerlihyLM03/main.pdf)
- [Hendler, Shavit and Yerushalmi, A Scalable Lock-free Stack Algorithm (SPAA 2004)](https://people.csail.mit.edu/shanir/publications/Lock_Free.pdf)
- [Michael and Scott, queue pseudocode (non-blocking and two-lock)](https://www.cs.rochester.edu/research/synchronization/pseudocode/queues.html)
- [CMPXCHG8B/CMPXCHG16B instruction reference (felixcloutier.com)](https://www.felixcloutier.com/x86/cmpxchg8b:cmpxchg16b)
- [cppreference: std::atomic is_always_lock_free](https://en.cppreference.com/w/cpp/atomic/atomic/is_always_lock_free)
- [Lamport, Specifying Concurrent Program Modules (TOPLAS 1983)](https://lamport.azurewebsites.net/pubs/spec.pdf)
- [Rigtorp, SPSCQueue (source and README)](https://github.com/rigtorp/SPSCQueue)
- [Rigtorp, Optimizing a ring buffer for throughput](https://rigtorp.se/ringbuffer/)
- [Thompson et al., Disruptor technical paper (LMAX)](https://lmax-exchange.github.io/disruptor/disruptor.html)
- [io_uring(7) Linux manual page](https://man7.org/linux/man-pages/man7/io_uring.7.html)
- [Morrison and Afek, Fast Concurrent Queues for x86 Processors (PPoPP 2013)](https://www.cs.tau.ac.il/~mad/publications/ppopp2013-x86queues.pdf)
- [Linux kernel docs: What is RCU?](https://docs.kernel.org/RCU/whatisRCU.html)
