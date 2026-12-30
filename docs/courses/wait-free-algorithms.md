# Wait-free algorithms: bounded progress for every thread

Why lock-free CAS loops can starve a thread, which primitives can build wait-free objects and how to prove it, and how helping makes wait-free snapshots and queues.

Concurrency and memory · Advanced · 8 lessons · about 112 minutes · https://devdump.katkode.com/courses/wait-free-algorithms

Why it matters: Wait-freedom is a stronger guarantee than lock-freedom.

Prerequisites: [Lock-free stacks and queues: Treiber, Michael-Scott, Vyukov](https://devdump.katkode.com/courses/lock-free-stacks-queues.md)

## What you will learn

- Place a design on the progress ladder (blocking, obstruction-free, lock-free, wait-free) with a schedule that starves or livelocks
- Use consensus numbers to decide whether a primitive can implement an object wait-free for n threads
- Prove with a valency argument that registers, test&set or queues cannot solve consensus beyond their level
- Trace Herlihy's universal construction and compute when a stalled thread's operation gets helped in
- Trace a wait-free atomic snapshot from registers and explain why a scanner may borrow an updater's view
- Walk through the Kogan-Petrank queue's phases, descriptors and three-step helping scheme
- Explain how the fetch-and-add queue's fast path, slow path and peer helping bound every operation
- Weigh wait-free against lock-free designs, including fast-path-slow-path, the square-root latency and reclamation

## Lesson 1: Why a lock-free CAS loop can starve one thread

In the prerequisite course you built Treiber stacks and Michael-Scott queues out of compare-and-swap (CAS) retry loops. Those structures are **lock-free**: whenever threads keep taking steps, *some* thread finishes an operation in a finite number of steps. Nothing in that definition promises that *your* thread finishes.

Maurice Herlihy's 1991 paper, *Wait-Free Synchronization*, defines the stronger property. It says **process** where we say thread: one sequential stream of steps that shares memory with the others. An implementation is **wait-free** if any process can complete any operation in a finite number of its own steps, regardless of the execution speeds of the other processes. It is **bounded wait-free** if there is a fixed number $N$ such that no operation stays pending across $N$ of its caller's own steps.

```
std::atomic<long> counter{0};

void incr() {
    long old = counter.load();
    // On failure, compare_exchange_weak writes the current value into old.
    while (!counter.compare_exchange_weak(old, old + 1)) {
        // retry with the fresh value
    }
}
```
*The classic lock-free increment: a CAS retry loop. Every failed CAS means some other thread's CAS succeeded.*

**Predict:** Two threads call `incr()` over and over. Is there a schedule in which thread A keeps finishing increments while thread B never finishes even one, even though B keeps running?

*Answer:* Yes. If the scheduler always lets A do its CAS between B's read of the value and B's CAS, B's CAS fails every time, and each failure hands B a value that is already stale by the time it retries. The system makes progress (A's increments), so the loop is lock-free, but B starves. Nothing about B's code bounds how many times it retries.

**Animation: An adversarial schedule starves thread B**
1. B loads 0, then A loads 0 and its CAS wins (counter 1). B's CAS expected 0, so it fails and refreshes old to 1.
2. The pattern repeats: each time, A's load and CAS slip in just before B's retry. After 10 steps the counter is 3, A finished 3 increments, B spent 4 steps and finished none.
3. Same 10 steps with an atomic add that the hardware executes as one step: each call finishes in exactly one of its caller's steps, so A and B each finish 5 and the counter is 10.

Wait-freedom is a worst-case promise against *any* scheduler, so an adversarial interleaving like this is fair game. Herlihy motivates it with ordinary events: a thread can be delayed by a page fault, a cache miss, an exhausted scheduling quantum (its time slice ran out), or being swapped out, and some processors may simply be faster than others. A wait-free operation still finishes in a bounded number of its own steps when those things happen to the other threads.

**Animation: CAS loop under a random scheduler (simulation)**
1. Simplified model: each step a uniformly random thread acts; an attempt is a load then a CAS, and a failed CAS reloads (unlike the code above). Mean CAS attempts per increment over 400,000 increments: 1.43, 2.00, 2.77, 3.83.
2. Most attempts observed for a single increment in the same runs: 13, 20, 35, 51. More samples would raise these; the model has no finite worst case.
3. Percent of increments that needed 5 or more attempts: 1.29, 6.81, 16.96, 29.79. The tail grows with contention even though the average stays small.

> **warn:** "It almost never retries more than a few times" is not a bound. The averages above are small, but the per-operation maximum keeps growing with threads and with how long you run, and an adversarial scheduler can make it infinite. Lock-free code gives you throughput, not per-operation latency guarantees.

Is `fetch_add` wait-free, then? `fetch_add` atomically adds a number to a shared variable and returns the value it held before: the whole `incr()` loop as one operation. It depends on the target. Where the CPU has a single atomic add instruction, each call is one step of the calling thread. Rust's standard library is explicit that its atomic types are guaranteed lock-free when available but **not** guaranteed wait-free: operations like `fetch_or` (atomically OR bits into the variable and return its old value) may be implemented with a compare-and-swap loop. So the progress guarantee of a primitive is a property of the platform, not of the API name.

Recall the rung the prerequisite course placed between blocking and lock-free. Herlihy, Luchangco and Moir (2003) call an implementation **obstruction-free** if it guarantees progress for any thread that eventually executes in isolation, meaning the other threads take no steps (in practice it is enough to run long enough without a synchronization conflict). Like lock-free and wait-free code, it cannot be stopped by a thread that is delayed or has failed. Unlike them, it promises nothing while conflicting threads keep running: they can **livelock**, each undoing the other's work forever while both stay busy.

Yang and Mellor-Crummey give a tiny example, the array queue that lesson 8 builds on. An enqueuer E takes a ticket for cell t with fetch-and-add on a tail index T, then CASes its value into the empty cell. A dequeuer D takes a ticket h on a head index H; if cell h is still empty, D CASes it to an unusable mark and, since T is past h, tries the next cell.

**Animation: Obstruction-free, not lock-free: an enqueuer and a dequeuer livelock**
1. T = H = 0. E takes ticket 0, D takes ticket 0, D finds cell 0 empty and marks it unusable, so E's CAS on cell 0 fails. T is 1, past 0, so D moves on too. Nobody finished.
2. Same order again on cell 1, and it can repeat forever. Both threads take steps and neither completes an operation, so the queue is not lock-free.
3. Now D pauses and E runs in isolation: ticket 2, CAS succeeds, enqueue done. Then D alone takes ticket 2, finds the value and returns it. Each finishes when alone: obstruction-free.

Because obstruction-freedom gives no progress under contention, it is paired with a **contention manager**: something that reduces conflicts, such as randomized exponential backoff (wait a random, growing time before retrying), so that one thread gets to run alone long enough. The authors note that contention managers can be designed to guarantee progress to every operation that takes enough steps, under very weak assumptions about the system, while the data structure itself stays simple and correct whatever the manager does. Their example is a deque, and they used the same approach for software transactional memory.

> **key:** The progress ladder, weakest to strongest: **blocking** (a stalled lock holder can stop everyone), **obstruction-free** (a thread that runs in isolation completes), **lock-free** (some thread always completes), **wait-free** (every thread completes in finitely many of its own steps), **bounded wait-free** (every thread completes within a fixed number of its own steps).

**Quiz:** A thread holds a spinlock and gets preempted for 10 ms. During that time the other 7 threads spin on the lock. Which progress class does a spinlock-protected counter belong to?
A. Blocking, because one delayed thread stops every other thread from completing
B. Wait-free, because each spin iteration is a bounded number of instructions
C. Lock-free, because the spinning threads are still executing steps
D. Bounded wait-free, because the preemption lasts a fixed 10 ms

*Answer:* A. Blocking, because one delayed thread stops every other thread from completing. Lock-freedom requires that some thread completes an operation whenever threads take steps. Here 7 threads take steps and none completes, because progress depends on the preempted holder. That is the defining weakness of blocking synchronization, and the reason both lock-free and wait-free designs exist.

**Quiz:** In the simulation, a CAS-loop increment at 16 threads averaged 3.83 attempts and the worst observed was 51. What can you conclude about its worst case?
A. It is at most 51 attempts
B. It is about 4 attempts on average, so it is wait-free in practice
C. No finite bound exists: some schedule makes a thread retry forever
D. It is bounded by 16 attempts, one per competing thread

*Answer:* C. No finite bound exists: some schedule makes a thread retry forever. The simulation only samples schedules. The adversarial timeline shows a schedule where B fails every time, so the operation is lock-free but not wait-free. Observed maxima are a property of the sample, not of the algorithm.

**Quiz:** Classify each design by its strongest guarantee. (A) A counter protected by a mutex. (B) The array queue above, where E and D can undo each other forever but either one finishes when running alone. (C) The CAS-loop counter, where every failed CAS means some other CAS succeeded.
A. A lock-free, B obstruction-free, C wait-free
B. A blocking, B lock-free, C wait-free
C. A blocking, B blocking, C lock-free
D. A blocking, B obstruction-free, C lock-free

*Answer:* D. A blocking, B obstruction-free, C lock-free. A stalled mutex holder stops everyone, so A is blocking. B never waits for a stalled thread, so it is not blocking, but the livelock schedule shows two busy threads completing nothing, so it is only obstruction-free. C always lets some thread finish, but the starving schedule in this lesson shows one thread can lose forever, so it is lock-free, not wait-free.

## Lesson 2: Consensus numbers: which primitives can build wait-free objects

Which hardware primitives are strong enough to build wait-free data structures at all? Herlihy answers this with **consensus**. In $n$-process consensus, each process starts with an input value and must decide on a value so that the decisions are **consistent** (no two processes decide differently), **valid** (the decided value was some process's input), and **wait-free** (each process decides after a finite number of its own steps).

Here a **register** is not a CPU register: it is a shared memory word that supports only atomic read and atomic write. The **consensus number** of an object $X$, written cons($X$), is the largest $n$ for which $X$, together with any number of read/write registers, solves $n$-process consensus. If no largest $n$ exists, it is infinite.

$$
\text{cons}(X)=n,\ \text{cons}(Y)=m<n \;\Longrightarrow\; \text{no wait-free implementation of } X \text{ from } Y \text{ for more than } m \text{ processes}
$$
*Herlihy's Theorem 1. In words: if Y's consensus number m is below X's consensus number n, Y cannot implement X wait-free for more than m processes. Why: X solves consensus for n processes, so an X built from Y would let Y solve it for more than m, contradicting cons(Y) = m.*

The hierarchy below names several primitives. Most are **read-modify-write** operations: in one atomic step they read a word, write a new value computed from the old one, and return the old value. **test&set** writes 1 and returns the old bit; **swap** writes a given value and returns the old one; **fetch&add** adds a number and returns the old value; **compare&swap** writes only if the word still holds an expected value. The top level also lists **fetch&cons**, which atomically adds an item to the front of a linked list; a queue with **peek**, which returns the first item without removing it; and memory-to-memory **move**, which atomically copies one register into another (memory-to-memory swap exchanges two registers).

**Animation: Herlihy's wait-free hierarchy**
1. Bottom level: atomic read/write registers have consensus number 1. They cannot even let two processes agree wait-free.
2. Level 2: test&set, swap, fetch&add, FIFO queues and stacks solve 2-process consensus but not 3-process consensus.
3. Atomic assignment to n registers at once reaches 2n-2. The edges mean: objects below cannot implement objects above, wait-free, for that many processes.
4. Top: compare&swap, fetch&cons, a queue with a peek operation, and memory-to-memory move or swap have infinite consensus number. These are the universal primitives.

Why can registers not do even this much? Herlihy's proof finds a moment when the outcome is still open but the very next step of either process would settle it, then shows that registers cannot record which process moved first. The next lesson builds that argument step by step and reuses it for test&set and for queues.

**Animation: Two-process consensus from test&set**
1. Each process first publishes its input in its own entry of an array prefer (prefer[P], prefer[Q]), so the other can read it later.
2. Q's test&set reaches the bit first and gets back the initial value 0, so Q knows it won and decides its own input, 9.
3. P's test&set returns 1, so P lost. With only two processes, the winner must be Q, so P reads prefer[Q] and also decides 9.

**Predict:** Add a third process R with input 7. Its test&set returns 1. Whose prefer entry should R read?

*Answer:* R cannot know. A losing return value says only "someone else won", not who. With two processes the loser can infer the winner; with three it cannot, and Herlihy proves no cleverer protocol fixes this (next lesson). That is why test&set, swap and fetch&add stop at consensus number 2.

**Animation: n-process consensus from compare&swap**
1. Herlihy's protocol: r starts empty. Each process runs first = CAS(r, empty, input). P2 gets there first; the CAS returns empty, so P2 decides 9.
2. P1's CAS fails, but a failed CAS returns the value it found. That value is the winner's input, so P1 decides 9.
3. The same works for any number of processes, each in exactly one CAS. Unlike test&set, the loser learns who won, which is why CAS has infinite consensus number.

> **key:** Compare&swap is **universal**: an object with consensus number at least $n$ can implement any object wait-free for $n$ processes (lesson 4). Fetch&add, swap and test&set are not, so Herlihy proves you cannot build a wait-free compare&swap out of them plus registers for three or more processes.

Two consequences are worth memorizing. First, from read/write registers alone you cannot build a wait-free queue, stack, priority queue, set or list. Second, a FIFO queue has consensus number exactly 2: it solves consensus for two processes, but not for three. The next lesson shows the two-process queue protocol and the case analysis that rules out three.

> **warn:** The hierarchy is about deterministic wait-free algorithms. Herlihy notes that if the guarantee may be probabilistic (finite *expected* steps), the hierarchy collapses: randomized consensus from atomic registers exists. And a high consensus number says nothing about speed; it only says what is possible.

**Quiz:** You need a wait-free multi-word CAS object (it atomically compares several memory words and, if all match, writes new values to all of them) shared by 8 threads. Your platform offers only atomic loads, stores, swap and fetch&add. What does the hierarchy tell you?
A. It is possible but slow, because fetch&add needs helping
B. It is impossible: those primitives have consensus number at most 2, while CAS has consensus number infinity
C. It is possible because 8 threads are below fetch&add's consensus number
D. It is possible with enough registers, since registers have unbounded capacity

*Answer:* B. It is impossible: those primitives have consensus number at most 2, while CAS has consensus number infinity. Anything built from objects of consensus number 2 can solve consensus for at most 2 processes. A wait-free multi-word CAS would solve consensus for 8, so Theorem 1 rules it out. You would need a stronger primitive such as CAS.

**Quiz:** Why does a failed compare&swap make the consensus protocol work for any number of processes, while a lost test&set does not?
A. CAS is faster than test&set on modern hardware
B. CAS uses more memory, so it can store all inputs
C. test&set is not atomic
D. A failed CAS returns the stored value, which is the winner's input; a lost test&set returns only a bit

*Answer:* D. A failed CAS returns the stored value, which is the winner's input; a lost test&set returns only a bit. The losers' problem is identifying the winner. CAS writes the winner's value into the shared word and hands it back to every loser. test&set returns 1 to every loser and carries no identity.

## Lesson 3: Proving it impossible: the valency argument step by step

Lesson 2 claimed that registers cannot solve 2-process consensus, and that test&set and queues cannot solve it for 3. This lesson proves those claims with the method Herlihy uses for all of them, so you can apply it to a primitive that is not on the list.

First, vocabulary. Every object is linearizable, so it is enough to consider runs where steps happen one at a time. A **protocol state** is everything at one instant: the contents of every shared object plus each process's local variables. Herlihy calls a state **bivalent** if either decision value is still possible (some continuation decides 0 and another decides 1), and **univalent** otherwise. An **x-valent** state is a univalent state whose eventual decision is x. A **decision step** is one operation that carries the protocol from a bivalent state to a univalent one.

**Animation: Steering a protocol into a critical state**
1. Inputs differ. P running alone sees nothing from Q, exactly as if Q's input were also 0, so validity forces it to decide 0; likewise Q alone decides 1. Both outcomes are reachable: the start is bivalent.
2. Build one run: whenever some process has a next step that keeps the state bivalent, take it. Wait-freedom makes every run finite, so this cannot go on forever.
3. It stops at a critical state s: still bivalent, but P's next step makes it 0-valent and Q's next step makes it 1-valent. Both pending steps are decision steps.
4. The rest of the proof asks what those two steps can be. If in every case some process cannot tell a 0-valent state from a 1-valent one, it decides the same in both: a contradiction.

Why must the critical state exist? Herlihy's construction runs P until its next step would make the state univalent, then Q until the same holds for Q, and alternates. Each stage ends, because a wait-free process cannot run forever without deciding and cannot block. The whole run cannot go on forever either, for the same reason. So it reaches a bivalent state s in which every next step of either process is a decision step. Textbooks call s a **critical** state. Because s is bivalent and only P or Q can move, their steps lead to different decisions: P's to an x-valent state, Q's to a y-valent one, with x different from y.

> **key:** The recipe: (1) reach a critical state; (2) ask what the two pending steps are; (3) for each case, find a process that cannot tell the x-valent state from the y-valent one. Running alone, it decides the same value from both, which contradicts their different valences. Only step 3 depends on the primitive.

For read/write registers there are three cases, depending on what the two decision steps do. Each case ends with a process running alone (a **solo run**) from two states that look identical to it. Notice what the proof leans on: a process that runs alone must still decide, which is exactly the wait-free promise.

**Animation: Registers: the three cases at the critical state**
1. Case 1: P's decision step reads a register. A read changes only P's local state, so Q running alone after it sees exactly what it sees from s and decides 1. But the state after P's read is 0-valent.
2. Case 2: they write different registers. P then Q and Q then P leave identical memory and identical local states, yet one state is 0-valent and the other 1-valent.
3. Case 3: both write the same register r. After Q then P, P's write has erased Q's. Only Q's local state differs, so P running alone decides 0 from both states, but the right one is 1-valent.

```
# Try two register-only consensus protocols on every schedule.
INPUT, OTHER = {'P': 0, 'Q': 1}, {'P': 'Q', 'Q': 'P'}

def step(me, reg, pc, wait):          # one atomic step: (reg, pc, decision)
    if pc == 0:                       # write my input to my register
        return {**reg, me: INPUT[me]}, 1, None
    v = reg[OTHER[me]]                # read the other register
    if v is None:
        return (reg, 1, None) if wait else (reg, 2, INPUT[me])
    return reg, 2, min(v, INPUT[me])

def explore(wait, depth=12):
    bad, undecided = [], []
    def go(reg, pcs, dec, sched):
        live = [p for p in 'PQ' if pcs[p] < 2]
        if not live:
            if dec['P'] != dec['Q']: bad.append((sched, dec))
        elif len(sched) >= depth:
            undecided.append(sched)
        else:
            for p in live:
                r, pc, d = step(p, reg, pcs[p], wait)
                go(r, {**pcs, p: pc}, {**dec, p: d} if d is not None else dec, sched + p)
    go({'P': None, 'Q': None}, {'P': 0, 'Q': 0}, {}, '')
    return bad, undecided

for wait in (False, True):
    bad, und = explore(wait)
    print('wait' if wait else 'no wait', 'disagree:', bad, 'undecided:', len(und), und[:1])
```
*A small Python checker. Two attempts at register-only 2-process consensus, checked on every schedule up to 12 steps.*

Output:

```
no wait disagree: [('QQPP', {'Q': 1, 'P': 0})] undecided: 0 []
wait disagree: [] undecided: 8 ['PPPPPPPPPPPP']
```

The protocol that never waits disagrees when Q writes and reads before P starts: Q sees an empty register and keeps its 1, then P sees Q's 1 and takes the minimum, 0. The protocol that waits for the other register always agrees, but P running alone spins forever, so it is not wait-free. Theorem 2 says every register protocol fails somehow: some schedule disagrees, decides a value nobody proposed, or never lets a process decide.

A read-modify-write primitive returns the old value, so P and Q themselves can tell who went first; that is why any nontrivial one (one that is not just a read, which Herlihy models as the identity function) solves 2-process consensus (Theorem 3). For three processes, Herlihy's Theorem 4 covers any set of functions that is **interfering**: every pair either **commutes** (applying them in either order gives the same value) or one **overwrites** the other (applying f then g gives the same value as g alone). test&set always writes 1 and swap writes a fixed value, so they overwrite; fetch&add commutes.

At a critical state, P and Q must be about to apply their operations to the same register. Bring in the third process R and let it run alone. If the functions commute, P then Q and Q then P leave the same register value. If Q's overwrites P's, P then Q leaves the same value as Q alone. Either way R faces identical memory in an x-valent and a y-valent state.

**Animation: Three processes: R cannot see who went first**
1. Critical state with three processes. P and Q are both about to apply test&set to the same bit r = 0 (steps on different objects would commute, as in case 2). Columns: r, P's result, Q's result, what R reads.
2. P then Q: P gets 0 and Q gets 1. Q then P: the opposite. The returned bits differ, but they sit in P's and Q's local state, not in shared memory.
3. R runs alone and can read only shared memory: r = 1 in both. It must decide the same value from both states, yet one is x-valent and the other y-valent. Contradiction.
4. fetch&add commutes instead. From r = 0, P adds 1 and Q adds 2: P then Q returns 0 to P and 1 to Q, Q then P returns 2 to P and 0 to Q, and r = 3 either way. R again cannot tell.

**Quiz:** Can fetch&increment (add 1, return the old value) plus registers solve 3-process consensus? At a critical state, P and Q are about to apply it to the same word. Which case of the argument settles it?
A. Overwrite: the second increment erases the first, so the answer is no
B. Commute: both orders leave the same value in the word, so a solo R cannot tell them apart and the answer is no
C. Neither case applies: the two return values differ, so it solves 3-process consensus
D. Case 1 of the register proof, because an increment is just a read

*Answer:* B. Commute: both orders leave the same value in the word, so a solo R cannot tell them apart and the answer is no. Two increments from v leave v + 2 in either order, so the functions commute. P and Q get different return values, but only in their local state; R running alone sees v + 2 either way. So fetch&increment has consensus number exactly 2: at least 2 by Theorem 3, and no more by Theorem 4.

Queues reach 2 the same way. Herlihy's protocol for P and Q (Theorem 6): initialize the queue with 0 followed by 1, and give each process a slot in a shared array `prefer`. Each process writes its input to its slot, then dequeues once. Whoever dequeues 0 is the winner and decides its own input; whoever dequeues 1 knows the other got the 0 and decides the other's preference. There are no loops, so it is wait-free, and the queue hands out 0 exactly once, so they agree.

**Animation: Two-process consensus from a FIFO queue**
1. The queue starts holding 0 then 1. Each process first publishes its input in its own prefer slot.
2. Q dequeues first and gets 0, the winner's token, so it decides its own input, 9.
3. P dequeues 1, so it knows the other process got the 0. It reads prefer[Q] and also decides 9. No loops: each process takes at most three steps (the winner needs only two).

With a third process R, Herlihy's Theorem 7 walks the cases at the critical state:

1. **Both dequeue.** Either order removes the same two items, only to different processes, so the queue ends the same and R cannot tell.
2. **One enqueues, one dequeues.** On a nonempty queue the two steps touch opposite ends and commute. On an empty queue, the dequeue returns empty and changes nothing, so dequeue then enqueue looks to R exactly like the enqueue alone.
3. **Both enqueue.** Now the order is visible to anyone who dequeues, so the proof makes P and Q erase the evidence before R looks, as the figure shows.

**Animation: Both enqueue: erasing the evidence (Theorem 7)**
1. Simplified: the queue is empty at the critical state. Run 1: P enqueues p, then Q enqueues q. Run 2: the opposite order. R could tell these apart by dequeuing, so the proof keeps going.
2. P runs alone until it dequeues: p in run 1, q in run 2. It cannot decide before seeing one of them, so its steps were identical up to that dequeue, and it is halted right after.
3. Q runs alone until it dequeues the other item. Its steps were identical too. Now both queues are empty and all shared memory matches, so R running alone cannot tell the x-valent run from the y-valent one.

This proof style was not new in 1991. Herlihy cites Fischer, Lynch and Paterson, who showed that no deterministic consensus protocol over asynchronous message channels can tolerate even one crashed process (the FLP result). Note also where wait-freedom did the work: it forced every run to end, which produced the critical state, and it forced solo runs to decide. Drop it and the argument fails. Herlihy, Luchangco and Moir point out that obstruction-free consensus (obstruction-freedom is the rung from lesson 1) can be solved with read/write registers alone, so there is no obstruction-free hierarchy.

**Quiz:** The register proof ends with a process running alone from two states that look identical to it. Why is it a contradiction that this process decides the same value in both?
A. Because registers always return the most recent write
B. Because the solo runner could have crashed instead
C. Because the solo run might never decide, which is allowed
D. Because one state is x-valent and the other y-valent, so their only possible decisions differ; the wait-free promise guarantees the solo run does decide

*Answer:* D. Because one state is x-valent and the other y-valent, so their only possible decisions differ; the wait-free promise guarantees the solo run does decide. Valency is a statement about every continuation: from an x-valent state, every run decides x. A wait-free process running alone must decide in finitely many steps, and seeing identical states it decides the same value in both, which cannot be both x and y. If solo runs could spin forever, as in the waiting protocol above, there would be no contradiction.

## Lesson 4: Herlihy's universal construction: announce, then help

Knowing compare-and-swap strength primitives are *possible* is not the same as knowing *how* to use them. Herlihy's universal construction turns any **sequential object** (one defined by what each operation does when operations run one at a time: given a state and an operation, it returns a new state and a result) into a bounded wait-free one for $n$ processes, given consensus objects (which CAS provides, as lesson 2 showed).

The object is represented as a **log**: a linked list of cells, one per operation. Each cell holds a sequence number `seq` (0 while not yet in the list), the invocation `inv` (the operation and its arguments), a consensus object `new` that fixes the state and result after the operation, and a consensus object `after` that fixes which cell comes next. A consensus object has one operation, `decide(v)`: each caller proposes a value and all of them get back the same winning value. Applying operations in log order to the initial state gives every result.

Two shared arrays drive it. `announce[P]` points to the cell process P is trying to append. `head[P]` points to the last cell P has seen. To run an operation, P allocates a cell, **announces** it, scans `head` for the newest cell, then loops until its own cell has a nonzero `seq`. In each round P looks at the newest cell $c$ it knows and checks whose announcement is due next. If that process has an unthreaded cell (one not yet linked into the log; appending a cell is called threading it), P proposes *that* cell instead of its own.

$$
\text{help} = \text{announce}\big[(c.\mathit{seq} \bmod n) + 1\big]
$$
*The round-robin rule: the cell after sequence number s gives priority to process (s mod n) + 1.*

```
def apply_op(P, inv):
    mine = Cell(seq=0, inv=inv)
    announce[P] = mine
    head[P] = max_seq(head)               # newest cell anyone has seen
    while announce[P].seq == 0:
        c = head[P]
        help = announce[(c.seq % n) + 1]
        prefer = help if help.seq == 0 else announce[P]
        d = c.after.decide(prefer)        # consensus: one winner per slot
        d.new.decide(apply(d.inv, c.new.state))
        d.seq = c.seq + 1
        head[P] = d
    return announce[P].new.result
```
*Simplified from Herlihy 1991, Figure 14 (processes numbered 1 to n; memory reclamation omitted).*

**Animation: Round-robin helping threads a stalled process's cell**
1. n = 4. Cells 1 to 5 are in the log. P4 announces its cell now, while the newest cell has seq 5, and then stalls forever. P1 to P3 keep running operations, so their announcements are always pending too.
2. Whoever wins slot 6 had to propose announce[(5 mod 4) + 1] = announce[2], because P2 has a pending cell. Cell 6 is P2's operation.
3. Slot 7 belongs to announce[(6 mod 4) + 1] = announce[3]: P3's cell.
4. Slot 8 goes to announce[(7 mod 4) + 1] = announce[4]. Some running process threads P4's cell for it. P4 took no step after announcing, yet its operation is in the log, 3 cells after it announced.

Herlihy proves that P's loop runs at most $n + 1$ times: within that many new cells, the round-robin rule must reach P's slot, and every process appending there must propose P's cell. That makes the construction **bounded wait-free**. Herlihy also notes that without the helping step the protocol would be non-blocking (lock-free) but not wait-free: a slow process could lose every consensus round forever.

**Predict:** Every round, each `after.decide()` call has several proposers, but only one cell wins. Why must `new` also be a consensus object instead of a plain field that each helper writes?

*Answer:* Several processes may thread and initialize the same cell concurrently, and the operation may be nondeterministic, so they could compute different states and results. Making `new` a consensus object forces all of them to agree on one (state, result) pair. The `seq` field (and a `before` back-pointer Herlihy uses only for memory reclamation) is computed deterministically, so plain writes are enough.

> **key:** The template for almost every wait-free algorithm since: **announce** your operation in a per-thread slot, then **help** pending operations in an order that guarantees each announced operation gets its turn within a bounded number of steps.

> **warn:** Universal does not mean practical. Every cell carries a full object state, and every operation contends on the single end of one log, so operations on different parts of the object (a queue's head and tail) still conflict. Kogan and Petrank point to these two costs, state copying and no disjoint-access parallelism, as why universal constructions are hardly considered practical.

**Quiz:** Same construction, n = 4. P3 announces its cell when the newest cell has seq 9, then stalls. Under constant contention from the others, what seq will P3's cell get?
A. 11
B. 10
C. 13
D. No bound, because P3 is stalled

*Answer:* A. 11. The cell after seq 9 is due to announce[(9 mod 4) + 1] = announce[2], so seq 10 is P2's. The cell after seq 10 is due to announce[(10 mod 4) + 1] = announce[3], so P3's cell becomes seq 11, helped in by whoever wins that slot.

**Quiz:** A teammate removes the `help` lookup so each process always proposes its own cell. Which property is lost?
A. Linearizability: operations might be applied twice
B. Lock-freedom: the system might stop making progress
C. Wait-freedom: a slow process can lose every consensus round, though the system still progresses
D. Nothing: consensus still picks one cell per slot

*Answer:* C. Wait-freedom: a slow process can lose every consensus round, though the system still progresses. Each consensus round still threads exactly one cell, so the system progresses and nothing is applied twice. But nothing forces a slow process's cell to win, so that process can starve. Herlihy states this directly: without helping the protocol is non-blocking but not wait-free.

## Lesson 5: What registers can do: wait-free atomic snapshots

Registers sit at the bottom of the hierarchy, but consensus number 1 does not mean useless. Some objects that seem to need agreement have wait-free implementations from plain registers. The classic one is the **atomic snapshot** of Afek, Attiya, Dolev, Gafni, Merritt and Shavit, first presented in 1990.

Memory is split into n **segments**, one per process. `update_i(v)` writes v into process i's segment, and only process i ever writes it (single-writer). `scan()` returns all n values as if read in one instant: it is linearizable, so its result equals the memory contents at some moment between the scan's call and its return.

Why not just read the n segments one after another? Call that a **collect**. A collect can return a combination of values that was never in memory at any instant, as the figure shows. A counter whose slots can go down as well as up could report a total that was never true.

**Animation: Reading segments one by one returns a state that never existed**
1. Two segments, A and B, hold a0 and b0. The scanner reads segment A first and gets a0.
2. Process A writes a1. Memory is now (a1, b0).
3. Only after that, process B writes b1. Memory is now (a1, b1).
4. The scanner reads B and returns (a0, b1). Memory went (a0, b0), (a1, b0), (a1, b1): the pair it returned was never in memory at any instant.

The paper's first observation fixes the reading: give every update a unique, indelible mark, here a sequence number that the writer increments on each write and stores in the same register as the value. Collect twice. If the two collects show the same sequence numbers everywhere, nothing was written in between, so the second collect equals the memory contents at the instant between the two: a true snapshot. This **double collect** is correct but not wait-free. An updater that writes between every pair of collects makes the scanner retry forever.

The second observation is the way out: if a scanner sees the same process move (change its sequence number) in two different double collects, that process ran a complete update inside the scan's interval. So every update helps scanners. Before writing, `update_i` runs a scan of its own (an **embedded scan**) and writes the result into its register along with the value and sequence number. A scanner that sees process j move twice returns the view j stored with its latest write. The paper's Lemma 3.2 shows that write came from an update that began after the first of those four collects started, so its embedded scan happened entirely inside the scanner's own interval.

```
def scan(i):
    moved = [0] * n
    while True:
        a = collect()                    # read r[0..n-1]: (data, seq, view)
        b = collect()
        if all(a[j].seq == b[j].seq for j in range(n)):
            return [x.data for x in b]   # clean double collect
        for j in range(n):
            if a[j].seq != b[j].seq:     # process j moved
                if moved[j] == 1:        # moved twice during this scan
                    return b[j].view     # borrow its embedded scan
                moved[j] += 1

def update(i, v):
    view = scan(i)                       # embedded scan
    r[i] = (v, r[i].seq + 1, view)       # one atomic write
```
*Python sketch of the unbounded single-writer algorithm (Afek et al., Figure 3). Each r[j] is one atomic register holding (data, seq, view).*

**Animation: Three processes: P1's scan borrows P2's embedded scan**
1. P1 starts a scan and does collect a: every seq is 0. An adversarial scheduler will now run a whole update between P1's two collects, every time.
2. P2 runs update(a): its embedded scan is a clean double collect (0,0,0), then one write. P1's collect b sees P2's seq change: P2 moved once. Collects so far: 2.
3. Next round: collect a, then P3 runs update(b) with embedded view (0,a,0), then collect b. P3 moved once. Collects: 4.
4. Third round: P2 runs update(c), whose embedded scan saw (0,a,b). Collect b shows P2 moved again. moved[P2] was already 1, so P1 returns P2's stored view (0,a,b). Collects: 6, reads: 18.
5. Check: memory went (0,0,0), (0,a,0), (0,a,b), (0,c,b). The returned (0,a,b) held between P3's write and P2's second write, both inside P1's scan. A real instant.

Why this is wait-free: every failed double collect blames at least one process that moved, and blaming the same process a second time ends the scan. The paper's pigeonhole argument gives at most n + 1 double collects per scan, so O(n) collects of n reads each, O(n^2) reads in all. (The scanner's own segment does not change during its scan, so at most n - 1 processes can be blamed once each; the trace above hit that worst case for n = 3 with 3 double collects, 6 collects and 18 reads.) An update is one scan plus one write, so it is wait-free too.

A step-level simulation checked the algorithm: 3 processes, every register read or write one step, 2,000 random schedules in which each process runs 30 operations, each a scan or an update. All 180,000 scans, embedded ones included, returned a vector that was in memory at some instant inside the scan, no scan needed more than 3 double collects, and 11,872 of them returned a borrowed view. Changing the rule to borrow after a single move broke it: 18,028 of the 180,000 scans returned a state that never existed during the scan.

> **key:** This is announce-and-help again (lesson 4) in miniature: the updater that could starve a scanner leaves behind exactly the result the scanner needs. Helping, not a stronger primitive, buys wait-freedom here. Registers are enough because a scanner does not have to agree with anyone, only return some state that really existed.

The paper lists what snapshots simplify: exclusion problems, building multi-writer registers from single-writer ones, concurrent time-stamp systems, approximate agreement, randomized consensus and wait-free data structures. It also gives a version with bounded registers (no ever-growing sequence numbers) and a multi-writer version, each with O(n^2) reads and writes per operation in the worst case. The contrast is **multiple assignment**, which writes several words in one atomic step: the paper notes it has no wait-free implementation from registers, matching its rung in lesson 2's hierarchy.

**Quiz:** P1's first failed double collect blames P2; its second blames P3. Why may P1 not return P3's stored view yet?
A. P3's write may come from an update whose embedded scan started before P1's scan did, so that view could predate P1's interval
B. P3's view is always older than P2's view
C. Borrowing is allowed only after all n processes have moved
D. A view can only be borrowed from a process whose double collect was clean

*Answer:* A. P3's write may come from an update whose embedded scan started before P1's scan did, so that view could predate P1's interval. Seeing P3 move once proves only that some P3 write landed between P1's two collects. The update that made it may have begun, and run its embedded scan, long before P1 started, so its view may be stale. Seeing a process move twice proves a whole update, embedded scan included, ran inside P1's scan. The simulation shows the difference: borrowing after one move returned 18,028 impossible states.

**Quiz:** A wait-free snapshot exists from registers, which have consensus number 1. Why does that not contradict lesson 2?
A. It does: the snapshot secretly needs CAS
B. Each scan returns a state that really existed, but two concurrent scans may return different states, so processes still do not agree on one value
C. Snapshots only work for 2 processes
D. Snapshots are only lock-free, not wait-free

*Answer:* B. Each scan returns a state that really existed, but two concurrent scans may return different states, so processes still do not agree on one value. Consensus needs every process to decide the same value. A snapshot only promises that each scan is consistent with some instant; two scans by different processes can see different instants. That weaker promise is within reach of registers, and helping through embedded scans makes it wait-free.

## Lesson 6: A practical wait-free queue: phases and helping (Kogan-Petrank)

Kogan and Petrank (PPoPP 2011, the ACM Symposium on Principles and Practice of Parallel Programming) gave the first practical wait-free queue that supports multiple concurrent enqueuers and dequeuers, using only CAS. Earlier wait-free queues either came from impractical universal constructions or allowed only one enqueuer or one dequeuer. Their starting point is the Michael-Scott queue from the prerequisite course: a singly linked list with a sentinel (the dummy node at the front), plus `head` and `tail` references.

Two additions make it wait-free:

1. A `state` array with one **operation descriptor** per thread: `phase`, `pending`, `enqueue` (the type), and `node`.
2. A **phase number** chosen as `maxPhase() + 1`, the largest phase in `state` plus one, an idea borrowed from Lamport's Bakery algorithm. That is a lock in which each arriving thread takes a ticket one larger than every ticket it sees, like the numbered tickets at a bakery counter, and threads are served in ticket order; the ticket-taking step is called the doorway. Here the phase plays the ticket. A thread publishes its descriptor and then calls `help(phase)`, which walks the whole `state` array and helps every pending operation whose phase is less than or equal to its own, including its own operation.

```
void enq(int value) {
    long phase = maxPhase() + 1;
    state.set(TID, new OpDesc(phase, true, true, new Node(value, TID)));
    help(phase);
    help_finish_enq();
}

void help(long phase) {
    for (int i = 0; i < state.length(); i++) {
        OpDesc desc = state.get(i);
        if (desc.pending && desc.phase <= phase) {
            if (desc.enqueue) help_enq(i, phase);
            else help_deq(i, phase);
        }
    }
}
```
*Java, abridged from Kogan and Petrank 2011, Figures 1 and 4.*

Helping is only safe if an operation cannot be applied twice. The paper splits each operation into three atomic steps that different threads may execute, but that cannot interleave with another operation of the same type: (1) change the list so everyone sees an operation in progress, which is where it linearizes; (2) mark the owner's descriptor `pending = false`; (3) finish fixing `tail` or `head`. Enqueue reuses the Michael-Scott lazy tail: at most one dangling node can sit past `tail`, and each node records its enqueuer's thread id in an `enqTid` field so any helper can find whose descriptor to mark done. Dequeue adds a `deqTid` field to each node; writing a thread id into the sentinel's `deqTid` claims it.

**Animation: Enqueue 400 then dequeue, step by step (paper's Figures 3 and 5)**
1. Figure 3a of the paper. The list holds sentinel 100, then 200 and 300; head points at 100, tail at 300. The state array has one descriptor per thread; threads 0 to 3 last used phases 7, 5, 5, 6.
2. Thread 3 calls enq(400). Its phase is maxPhase() + 1 = 8. It writes a descriptor: phase 8, pending, enqueue, node 400 (drawn faded: allocated but not yet linked). Then it calls help(8).
3. Step 1: a CAS sets 300.next from null to node 400. This is the linearization point. Tail lags, and other enqueuers that see the dangling node must help finish it first.
4. Step 2: help_finish_enq reads enqTid = 3 from the new node and CASes thread 3's descriptor to pending = false.
5. Step 3: CAS tail from 300 to 400. The enqueue is complete. Any thread could have done steps 1 to 3 for thread 3.
6. Figure 5a. Thread 1 calls deq() with phase maxPhase() + 1 = 9 and publishes a pending dequeue descriptor with node = null.
7. Stage 1: a helper CASes thread 1's descriptor so node points at the current first node, sentinel 100. This guards against a race with a helper who saw an empty queue.
8. Stage 2: CAS the sentinel's deqTid from -1 to 1. This logically locks the sentinel for thread 1 and is the dequeue's linearization point.
9. Stage 3: help_finish_deq reads deqTid = 1 and CASes thread 1's descriptor to pending = false.
10. Stage 4: CAS head from 100 to 200, which becomes the new sentinel. Thread 1 returns node.next.value, the value after 100: 200.

Now the point of all this: helping a stalled thread. Suppose thread 1 publishes an enqueue and is descheduled before touching the list. Every thread that starts a later operation picks a larger phase, and its `help()` call walks the whole array, so it must complete thread 1's operation before it can return from its own.

**Animation: Thread 3 finishes stalled thread 1's enqueue**
1. Simplified scenario. All descriptors are idle with phases 7, 5, 5, 6. Thread 1 picks phase 8, publishes enqueue 400, and is descheduled.
2. Thread 3 starts enqueue 500 with phase 9, publishes it, and calls help(9), which scans entries 0 to 3.
3. Entry 1 is pending with phase 8, which is at most 9, so thread 3 runs help_enq(1, 9): link node 400, mark thread 1 done, swing tail.
4. Only then does the scan reach entry 3 and apply thread 3's own enqueue after 400.
5. Thread 1 wakes, runs help(8), finds its descriptor no longer pending, skips entry 3 because 9 is greater than 8, and returns. Its 400 was enqueued without its help.

> **key:** Why the bound holds: once thread i has chosen phase p and written it into `state`, any operation that starts later reads it in maxPhase() and chooses a phase above p and helps every pending operation with phase at most its own before returning, so i's operation cannot be overtaken indefinitely. Each `help` call visits each of the n descriptors once and every helping loop it runs is bounded, so its cost is bounded by a function of n, not by how unlucky the scheduler is.

> **warn:** Two checks in `help_enq` look redundant but are not. The paper shows that replacing `while (isStillPending(tid, phase))` with `while (true)` breaks wait-freedom, and dropping the second `isStillPending` check just before the CAS on `last.next` breaks linearizability, because a thread that was suspended there could insert a node another helper already inserted.

Practical details from the paper: the base version's `maxPhase()` and `help()` scans make even uncontended operations cost O(n); the phase counter is a 64-bit integer, so wraparound is impractical; and the Java code relies on garbage collection. For environments without garbage collection, such as C++, the authors propose hazard pointers, which are themselves wait-free, so the queue stays wait-free (lesson 7).

**Quiz:** Thread 1's enqueue was linearized by a helper, but a different helper is still suspended between marking thread 1 not pending and swinging tail. Thread 1 returns immediately and starts a new operation. What does the paper say goes wrong if `enq()` skips its final `help_finish_enq()` call?
A. Nothing, because tail is only a hint
B. The node is enqueued twice
C. Thread 1's next dequeue returns the wrong value
D. Further enqueues can be blocked until the suspended helper resumes, which breaks wait-freedom

*Answer:* D. Further enqueues can be blocked until the suspended helper resumes, which breaks wait-freedom. help_finish_enq checks that the owner's descriptor still points at the dangling node. Once thread 1 has published a new descriptor that check fails, so no one fixes tail and every later enqueue waits on the suspended helper. The final call ensures tail is past your node before you return.

**Quiz:** A thread on an otherwise idle 64-thread system calls `enq()` on the base Kogan-Petrank queue. Roughly how much work does it do?
A. Constant work, like the Michael-Scott queue
B. Work proportional to 64, because maxPhase() and help() each scan the whole state array
C. Unbounded work, since helping can repeat forever
D. Work proportional to the queue length

*Answer:* B. Work proportional to 64, because maxPhase() and help() each scan the whole state array. Even with no contention the base version reads every descriptor twice: once to compute the phase and once in help(). The paper's optimizations replace maxPhase() with an atomic counter and make help() check one or a few entries per call in cyclic order, which keeps the bound but cuts the uncontended cost.

## Lesson 7: Making wait-free fast: fast path, slow path, and when to bother

Wait-freedom costs throughput. Kogan and Petrank measured their queue against the Michael-Scott queue in Java on three 8-core Xeon configurations. It was typically slower: on one system the optimized wait-free version stayed around 3x slower, on another the gap shrank toward 2x as threads increased, and on a third it actually beat the lock-free queue once the thread count approached the core count. Most of the optimized version's gain came from helping at most one other thread per operation, chosen in cyclic order.

Their follow-up (PPoPP 2012) names the root cause: the **helping mechanism**. Typical wait-free algorithms help immediately on entry, interfering with operations that would have finished alone, and all threads help in the same order, duplicating each other's work and adding expensive CAS operations even at low contention. The fix is the **fast-path-slow-path** methodology.

**Animation: Fast-path-slow-path (Kogan and Petrank 2012, Figure 1)**
1. Before its own work, a thread checks its helping record: is the thread it last noted still stuck on the same slow-path phase? Usually not, so it skips straight to the fast path.
2. The fast path is a customized lock-free algorithm (here the Michael-Scott queue). Low contention: it succeeds on the first try and returns, with no announcing and no helping.
3. High contention: after MAX_FAILURES failed tries, the thread switches to the slow path, a customized Kogan-Petrank queue. It publishes its operation with a phase and keeps trying until done.
4. The slow path is bounded because other threads eventually help it: each checks its helping record once every HELPING_DELAY operations and moves to the next thread in cyclic order, so helpers spread out.

Two properties make the helping cheap. It is **delayed**: a thread notes a contending operation and checks only on a later operation whether it still needs help, in the hope that it finished by itself. It is **parallel**: each thread's helping record points to a different thread, advancing modulo the thread count, so helpers do not all pile onto the same operation. In the paper's evaluation the resulting queue performed like the Michael-Scott queue and substantially better than the original Kogan-Petrank queue, while keeping a bound on each operation's steps.

The last lesson applies the same methodology to a queue built on fetch-and-add instead of CAS, where the patience loop plays the role of MAX_FAILURES and the dequeuers that collide with a slow enqueuer do the helping.

Memory reclamation must not quietly weaken the guarantee. A garbage collector is a dependency: Kogan and Petrank note that no wait-free garbage collector was known when they wrote. Michael's **hazard pointers** are described in Michael's paper as wait-free and applicable to wait-free algorithms without weakening their progress guarantee: a thread publishes the pointers it is about to dereference in single-writer slots, and a retired node is freed only when no slot holds it. One caution: the *protect* step (publish, then re-read the source to validate) can retry, so the surrounding algorithm must bound those retries too.

When is plain lock-free good enough? Alistarh, Censor-Hillel and Shavit analyze a broad class of lock-free algorithms (a preamble of $q$ steps, then a scan-and-validate loop of $s$ steps) under a **uniform stochastic scheduler**: at every step each thread is equally likely to be the one that moves, the same model as lesson 1's simulation. There, such algorithms are wait-free with probability 1.

They count system steps (steps by all threads). **System latency** is the expected number of system steps until some operation completes; **individual latency** is the expected number until one specific thread completes its operation. The paper proves the system latency is $O(q + s\sqrt{n})$ and each process's expected latency is exactly $n$ times that. The intuition: with a symmetric scheduler each thread gets 1 in $n$ of the completions, so its completions are $n$ times further apart, and it takes 1 in $n$ of those steps itself, so a thread's own expected steps per operation match the system latency. Lesson 1's simulation fits: a thread's own steps per increment (2 x the mean attempts, a load and a CAS each) went 2.86, 3.99, 5.53, 7.66 for 2 to 16 threads, close to $2\sqrt{n}$, with no hard ceiling on any one operation.

Where does the $\sqrt{n}$ come from? Take lesson 1's model at a moment when every thread is about to load. The next success needs one thread to take two of its own steps, a load then a CAS, before any other CAS succeeds. Other threads' loads change nothing, so the first thread to be scheduled twice wins. With n equally likely threads, how many picks until some thread repeats is the **birthday problem**: the chance that the first k picks are all different is $\frac{n!}{(n-k)!\,n^k}$, and summing those chances gives the expected number of picks until the first repeat. The paper's proof uses this birthday-paradox count inside a balls-into-bins game: each thread is a bin and each scheduled step drops a ball into a random bin.

$$
E[\text{steps to first success}] = \sum_{k=0}^{n} \frac{n!}{(n-k)!\,n^k} \approx \sqrt{\pi n/2} + \tfrac{2}{3}
$$
*Expected picks until some thread is picked twice. Exact sums, computed by script: 2.50, 3.22, 4.25, 5.70, 10.71 for n = 2, 4, 8, 16, 64. The approximation is within 0.07 of each.*

**Animation: System steps per completion grow like the square root of n**
1. From a fresh start, where every thread is about to load, the expected wait for the first success follows the birthday curve. A simulation of 200,000 fresh starts gave 2.50, 3.22, 4.24, 5.70 for 2 to 16 threads.
2. The points are steady-state system steps per completion from lesson 1's simulation (400,000 increments each). They sit near 2 times sqrt(n): slower than a fresh start, but still a square root, not linear in n.
3. Drag c to fit: about 2.0 fits 2 to 8 threads and about 1.85 fits 64. Linear growth would need 30.6 steps at 64 threads, four times the 16-thread value.

Steady state is slower than a fresh start because threads that loaded the old value must first spend a step on a CAS that fails, then load again; the paper's game models them as needing three steps instead of two and still gets $O(\sqrt{n})$. Those steady-state points are about 2.0, 2.0, 1.96 and 1.91 times $\sqrt{n}$. The paper extends the argument to a scan of $s$ steps and a preamble of $q$ steps to get $O(q + s\sqrt{n})$. The intuition for the square root: a success needs only *one* thread to be lucky twice in a row, and among n threads the first such repeat comes after about $\sqrt{n}$ picks.

> **key:** Choose wait-free when you need a **per-operation** bound: real-time threads, operations with a deadline or a service-level agreement, or heterogeneous systems where fast threads could keep starving slow ones. Otherwise lock-free usually suffices on real schedulers. Fast-path-slow-path lets you have both, and its authors note it can even give real-time threads a predictable maximum response time while other threads use only the fast path.

> **warn:** Check every layer. A wait-free algorithm is only as wait-free as its primitives and helpers: a `fetch_or` that compiles to a CAS loop, an allocator that takes a lock, or a reclamation scheme that can block will each reintroduce unbounded waiting.

**Quiz:** In a fast-path-slow-path queue, the fast path is only lock-free. Why is each operation still wait-free?
A. Because the fast path is tried at most MAX_FAILURES times, and the slow path completes in a bounded number of steps thanks to helping
B. Because the fast path almost always succeeds in practice
C. Because fast and slow paths cannot run at the same time
D. Because MAX_FAILURES is set to the number of threads

*Answer:* A. Because the fast path is tried at most MAX_FAILURES times, and the slow path completes in a bounded number of steps thanks to helping. Wait-freedom is a worst-case property. The bound comes from capping the fast-path attempts and then relying on the wait-free slow path, whose bound comes from helping. It does not depend on the fast path usually succeeding, and the paper explicitly lets both paths run in parallel.

**Quiz:** You port a wait-free queue from Java to C++ for a hard real-time control thread. Which reclamation choice keeps operations wait-free?
A. Free nodes through a global mutex-protected free list
B. Never free nodes, but allocate each one with a malloc that may take a lock
C. Hazard pointers, as Kogan and Petrank propose
D. Defer frees until all threads pass a quiescent point, waiting if one is delayed

*Answer:* C. Hazard pointers, as Kogan and Petrank propose. A mutex, a locking allocator, or waiting for every thread to reach a quiescent point all let one delayed thread stall others. Michael describes hazard pointers as wait-free and usable inside wait-free algorithms without weakening their guarantee, which is why the paper suggests them.

**Quiz:** In lesson 1's model, 16 threads measured 7.66 system steps per completed increment. What does the analysis predict for 64 threads?
A. About 8, the same as at 16 threads, since only one thread needs to win
B. About 31, four times as many, since there are four times as many threads
C. About 490, since each thread waits for all 63 others
D. About 15, twice as many, since 64 is 4 times 16 and the square root of 4 is 2

*Answer:* D. About 15, twice as many, since 64 is 4 times 16 and the square root of 4 is 2. System latency grows like the square root of n, so quadrupling n roughly doubles it. A simulation at 64 threads measured 14.80. Individual latency is n times larger, about 64 x 14.80, or 947 system steps between two completions by one particular thread, but the thread's own steps per operation still match the system latency.

## Lesson 8: Fetch-and-add queues: Yang and Mellor-Crummey's wait-free queue

The Kogan-Petrank queue and its fast-path-slow-path version are built from CAS, and CAS designs share a weakness under contention: every failed CAS is wasted work (the atomics-cas course measures it). Morrison and Afek call this the CAS retry problem. **Fetch-and-add** (FAA) always succeeds: threads that FAA the same counter at the same time each get a different old value, in one step each. A queue can use that as a ticket dispenser that hands every enqueuer its own cell.

Yang and Mellor-Crummey (PPoPP 2016) built the first wait-free FIFO queue on this idea. Morrison and Afek's LCRQ uses FAA the same way but is only lock-free and needs a double-width CAS (one CAS over two adjacent words); the lock-free-stacks-queues course sketches it. The new queue starts from a simple obstruction-free design and makes it wait-free with the previous lesson's fast-path-slow-path method.

```
// Listing 1 of the paper: infinite array Q, indices T and H start at 0,
// every cell starts empty (BOT). TOP marks a cell unusable.
void enqueue(void *x) {
    long t;
    do t = FAA(&T, 1);                       // take a ticket
    while (!CAS(&Q[t], BOT, x));             // cell spoiled? take another
}

void *dequeue(void) {
    long h;
    do h = FAA(&H, 1);
    while (CAS(&Q[h], BOT, TOP) && T > h);   // still empty: spoil it, move on
    return Q[h] == TOP ? EMPTY : Q[h];
}
```
*C-style pseudocode after Listing 1 of Yang and Mellor-Crummey 2016. The real queue uses this as its fast path.*

Read it as tickets. An enqueuer takes ticket t and tries to put its value in Q[t]. A dequeuer takes ticket h; if Q[h] is still empty it cannot wait for the enqueuer (that would be blocking), so it CASes the cell to TOP, a reserved unusable value, which makes the late enqueuer's CAS fail and sends it for a new ticket. If T is not past h, no enqueuer holds a ticket for this cell or a later one, so the dequeuer returns EMPTY. This is lesson 1's livelock example: either side alone finishes, so it is obstruction-free, but an enqueuer and a dequeuer in lockstep can spoil and miss forever.

There is no infinite array, so the queue emulates one with a singly linked list of equal-sized **segments**: cell Q[i] lives in segment i / N at position i mod N. Each thread keeps its own pointers to the segments it last used for enqueues and for dequeues, so the shared state stays small. `find_cell` walks forward from there and, if it runs off the end, appends a new segment with a CAS on the last segment's `next`. The paper's pseudocode frees the loser's segment; the repository keeps it as a spare for next time. The experiments used N = 2^10, and the repository's default `WFQUEUE_NODE_SIZE` is 2^10 - 2 = 1022 cells.

Each cell is a triple (val, enq, deq). `val` holds a value, BOT (empty) or TOP (unusable). `enq` and `deq` can point to a slow-path request that reserved the cell, or hold their own BOT and TOP markers. Every cell starts as all BOT.

**Animation: Fast path: two enqueuers, one dequeuer, one 8-cell segment**
1. Simplified: one 8-cell segment, T = H = 0. E1 and E2 take tickets with FAA on T and get cells 0 and 1. Neither has written its value yet.
2. D takes ticket 0 with FAA on H. Cell 0 is still empty and D will not wait, so it CASes val from BOT to TOP. T = 2 is past 0, so the queue is not empty: this fast attempt fails and D tries again.
3. E1's CAS on cell 0 expected BOT and fails. E2's CAS on cell 1 succeeds: b is in the queue.
4. D's second attempt takes ticket 1 and finds b. It claims b by CASing the cell's deq field from BOT to TOP, so no slow-path helper can take it too, and returns b.
5. E1 spent one unit of patience. Its second attempt takes ticket 2 and succeeds: a is in cell 2, T = 3, H = 2. Every step was one FAA or one CAS, and no thread waited for another.

In the source, a dequeuer that finds an empty cell first spins briefly (up to `MAX_SPIN` = 100 more reads) in case the enqueuer is about to write, and only then marks it TOP. If an enqueuer keeps losing cells, its patience runs out (`MAX_PATIENCE` = 10 in the source, `PATIENCE` in the paper, allows at most 11 fast attempts, traced below) and it runs `enq_slow`. That **publishes a request** in its handle, (val, pending, id), where id is the index of its last failed ticket. Then it keeps taking tickets itself, but each attempt is now two CASes: **reserve** cell i by CASing `Q[i].enq` from BOT to its request and checking that `val` is still BOT, then **claim** the request for that cell by CASing the request's state from (pending, id) to (done, i). Whoever claims it, the value is then written to that cell.

The contenders become the helpers. A dequeuer that marks a cell TOP next reads its `enq` field. If that is BOT, it looks at its **enqueue peer**, one other thread's handle; all handles are linked in a ring. If the peer has a pending request whose id is at most i, the dequeuer reserves this cell for it, claims the request and writes the value. Writing TOP then reading `enq` on one side, and writing `enq` then reading `val` on the other, is Dijkstra's protocol: at least one side sees the other's write, so a reserved cell is never silently spoiled. That guarantee is the store-buffering pattern from the memory-ordering course and needs sequentially consistent ordering. The paper assumes sequential consistency, and the source uses sequentially consistent CAS (`CAScs`) on both sides. The id rule keeps the queue linearizable: a request may only land in a cell at or after its last failed ticket, so the cell was handed out after the enqueue began.

**Animation: A dequeuer helps a slow-path enqueue into its own cell**
1. Simplified scenario. E's fast attempts all failed, the last one at cell 12. E publishes its request in its handle: value v, pending, id 12.
2. D holds ticket 14. The cell is empty, so D marks it TOP, then reads its enq field: BOT, nobody has reserved it.
3. D's enqueue peer is E. Its request is pending and its id 12 is at most 14, so D reserves cell 14 for it and claims the request for that cell.
4. D advances T past 14 if needed, writes v over the TOP, and then, as a dequeuer, claims v from the cell. A helper may fill a spoiled cell because it will consume the value itself.
5. E's loop finds its request no longer pending, looks up cell 14 from the claimed id and commits v there too, the same value. The enqueue took effect at cell 14.

Why it ends: every time a slow-path enqueuer loses a cell, the dequeuer that took it offers help to its peer and then moves its peer pointer to the next thread, and a helper does not help the same thread twice before it has offered help to all the others. The paper's proof sketch concludes that after an enqueue fails (n - 1)^2 times on the slow path, all other threads have become its helpers and it completes. Dequeues get the same treatment through a **dequeue peer**: after every successful dequeue, a thread helps one peer's pending dequeue request, and a slow-path dequeue completes after visiting at most (n - 1)^4 cells.

**Animation: The patience loop in wfqueue.c**
1. An operation first publishes a hazard pointer for the segment it will touch, so a concurrent reclaimer cannot free it.
2. Patience defaults to MAX_PATIENCE = 10 in the source.
3. Fast path: enq_fast claims a cell index with one fetch-and-add on the enqueue counter, then CASes the cell's value from empty to v. It fails if the cell is no longer empty, for example because a dequeuer got there first and marked it unusable.
4. Each failure costs one unit of patience. The loop condition calls enq_fast before testing p, so a thread makes at most 11 fast attempts: the first plus 10 retries.
5. p is now below zero, so the thread publishes its request and takes the slow path, where dequeuers that reach its cells help complete it.
6. Done: the hazard pointer is released. In the common case the first enq_fast succeeds and the slow path never runs.

For memory, the paper describes a custom scheme that is essentially Harris's epoch-based reclamation (the epoch scheme the prerequisite course sketches, there credited to Fraser). Each handle has a hazard pointer naming the segment it is using. After a dequeue, if enough retired segments have piled up (the source's threshold is `MAX_GARBAGE(n)` = 2n segments), one thread wins a CAS that marks cleanup in progress, scans every handle for the oldest segment still in use and frees everything before it. Others see the mark and return at once, so cleanup never makes anyone wait, and the paper proves it bounded. The catch: a thread that stays suspended in the middle of an operation pins its segment, and memory can grow without bound.

How fast is it? The paper tested four machines (Intel Haswell, Intel Knights Corner Xeon Phi, AMD Magny-Cours and IBM Power7) with 10^7 operations (or enqueue-dequeue pairs) per run and 50 to 100 ns of random work between operations. The patience-10 version performed almost the same as LCRQ for enqueue-dequeue pairs on Haswell and Magny-Cours, and close to a loop that only does FAA on Haswell, Magny-Cours and Power7. With 228 threads on the Xeon Phi it reached about 150x the throughput of the Michael-Scott queue. Even with patience 0, in the 50%-enqueue benchmark on Haswell more than 99% of enqueues and more than 95% of dequeues succeeded on their first fast-path attempt. LCRQ still won the 50%-enqueue benchmark at high thread counts, by about 50% on Haswell and 35% on Magny-Cours, because a dequeue from an empty queue costs more here.

> **warn:** Wait-free on paper is not wait-free on every CPU. Power7 has no FAA instruction, so the authors emulated it with a load-linked/store-conditional retry loop, and they note this gives up the queue's wait-freedom because those retries are unbounded. It is lesson 7's check-every-layer rule, in a published evaluation.

**Quiz:** A dequeuer marks cell 9 TOP and then reads `Q[9].enq`. A slow-path enqueuer CASes `Q[9].enq` to its request and then reads `Q[9].val`. Why does each side write first and then read the other's field?
A. To make the two fields of the cell change in one atomic step
B. So that at least one side sees the other: either the enqueuer sees TOP and moves on, or the dequeuer sees the request and helps it
C. Because FAA cannot be applied to a cell
D. To prevent the ABA problem on the cell's value

*Answer:* B. So that at least one side sees the other: either the enqueuer sees TOP and moves on, or the dequeuer sees the request and helps it. With both sides writing before they read, it is impossible for both reads to miss the other's write. If the enqueuer's check sees TOP it abandons the cell and tries another; if the dequeuer sees the reservation it completes the request. Either way the enqueue is not lost in a spoiled cell. The two fields still change in separate steps.

**Quiz:** With MAX_PATIENCE = 10, at most how many times does wfqueue's `enqueue` call `enq_fast` before switching to the slow path?
A. 9
B. 10
C. 11
D. Unbounded

*Answer:* C. 11. The loop calls enq_fast first and only then tests and decrements p. Calls 1 to 10 fail with p at 10 down to 1, each passing the test; call 11 fails with p at 0, the test fails and p drops to -1. So 11 fast attempts, then enq_slow.

**Quiz:** A thread is suspended forever in the middle of a dequeue on this queue. What happens to everyone else?
A. Their operations still finish in a bounded number of their own steps, but segments from the one it pinned onward can never be freed, so memory can grow without bound
B. Every other operation blocks until it resumes
C. The value it was dequeuing is lost from the queue
D. The next cleanup spins until the suspended thread releases its hazard pointer

*Answer:* A. Their operations still finish in a bounded number of their own steps, but segments from the one it pinned onward can never be freed, so memory can grow without bound. Helping keeps everyone else's operations bounded, and cleanup gives up instead of waiting: it frees only segments older than the oldest one in use. The paper names the cost directly: a thread that fails or is suspended indefinitely during an operation can cause unbounded memory leakage.

## Sources

- [Herlihy: Wait-Free Synchronization, ACM TOPLAS 1991 (PDF)](https://cs.brown.edu/~mph/Herlihy91/p124-herlihy.pdf)
- [Kogan and Petrank: Wait-Free Queues With Multiple Enqueuers and Dequeuers, PPoPP 2011 (PDF)](https://www.cs.technion.ac.il/~erez/Papers/wfquque-ppopp.pdf)
- [Kogan and Petrank: A Methodology for Creating Fast Wait-Free Data Structures, PPoPP 2012 (PDF)](https://www.cs.technion.ac.il/~erez/Papers/wf-methodology-ppopp12.pdf)
- [Michael: Hazard Pointers, IEEE TPDS 2004 (PDF, Wayback Machine copy)](https://web.archive.org/web/20241126235718/https://www.cs.otago.ac.nz/cosc440/readings/hazard-pointers.pdf)
- [Alistarh, Censor-Hillel, Shavit: Are Lock-Free Concurrent Algorithms Practically Wait-Free?](https://arxiv.org/abs/1311.3200)
- [Yang and Mellor-Crummey: fast-wait-free-queue source (wfqueue.c)](https://github.com/chaoran/fast-wait-free-queue)
- [Rust std::sync::atomic: portability notes on lock-free vs wait-free](https://doc.rust-lang.org/std/sync/atomic/index.html)
- [Afek, Attiya, Dolev, Gafni, Merritt, Shavit: Atomic Snapshots of Shared Memory (PDF)](https://people.csail.mit.edu/shanir/publications/AADGMS.pdf)
- [Herlihy, Luchangco, Moir: Obstruction-Free Synchronization, ICDCS 2003 (PDF)](https://cs.brown.edu/~mph/HerlihyLM03/main.pdf)
- [Yang and Mellor-Crummey: A Wait-free Queue as Fast as Fetch-and-Add, PPoPP 2016 (PDF, Papers We Love archive)](https://github.com/papers-we-love/papers-we-love/blob/main/non_blocking_algorithms/a-wait-free-queue-as-fast-as-fetch-and-add.pdf)
