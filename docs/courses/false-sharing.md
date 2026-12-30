# False sharing and cache-line padding

Why threads writing different variables can still slow each other down: the cache line is the unit of coherence. Learn MESI in full, measure the transfer cost, find false sharing with perf c2c, and fix it.

Concurrency and memory · Core · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/false-sharing

Why it matters: False sharing is threads contending on one cache line.

Prerequisites: [Cache hierarchy (L1/L2/L3) and cache lines](https://devdump.katkode.com/courses/cache-hierarchy.md), [Processes, threads and the real cost of a context switch](https://devdump.katkode.com/courses/processes-threads-context-switches.md)

## What you will learn

- Explain why writes to different variables on one cache line force the line to move between cores
- Trace every MESI transition for local and remote events, and say what MOESI, MESIF and directories change
- Compute the slowdown of a shared line versus padded data with a simple ownership-transfer model
- Measure core-to-core latency with a ping-pong benchmark and relate it to placement and topology
- Choose between privatizing, thread-local data, sharding and padding with alignment, and spot padding that fails to align
- Find false sharing in structs, arrays, allocators and locks, and check layouts with offsetof or pahole
- Read a perf c2c report to tell false sharing from true sharing, and prove a fix by re-recording

## Lesson 1: Four independent counters that refuse to scale

From the cache hierarchy course you know that caches never move single bytes: they move whole **cache lines**, 64 bytes on typical x86-64 parts. From the threads course you know that threads of one process share one address space, so two threads can write to neighboring addresses.

This course is about what happens when those two facts meet.

Here is the setup. Four threads each count events in their own slot of a shared array. No thread ever reads or writes another thread's slot, so there is no data race and no lock. An **atomic add** (`fetch_add`) is a read-modify-write that no other thread can interrupt halfway; with `memory_order_relaxed` it adds no ordering rules, just the indivisible update.

```
#include <atomic>
#include <thread>
#include <vector>

std::atomic<long> counts[4];          // 4 x 8 bytes = 32 bytes, contiguous

void worker(int id, long n) {
    for (long i = 0; i < n; ++i)
        counts[id].fetch_add(1, std::memory_order_relaxed);  // only my slot
}

int main() {
    std::vector<std::thread> ts;
    for (int id = 0; id < 4; ++id) ts.emplace_back(worker, id, 500'000'000L);
    for (auto& t : ts) t.join();
}
```
*Each thread touches only counts[id]. The code is correct; the question is how fast it runs.*

**Predict:** Each thread does the same amount of work on its own core. Compared with one thread doing one slot, how long should four threads take to finish?

*Answer:* Logic says about the same time, since the work runs in parallel. Measurements say otherwise. Ulrich Drepper ran exactly this experiment in What every programmer should know about memory: threads that only increment their own location 500 million times, each pinned to its own processor on a 4-socket Pentium 4 machine (a socket holds one processor chip, so four separate chips). When each thread's location was on its own cache line, the program scaled with no penalty. When the locations were moved onto **one** cache line, he reported an overhead of 390%, 734% and 1,147% for 2, 3 and 4 threads, computed by dividing the one-line run time by the separate-line run time.

**Animation: Drepper's measured penalty for sharing one line**
1. Separate cache lines: the blue baseline in Drepper's figure scales with no penalty. Drepper's percentages below are the one-line time divided by this baseline time.
2. Same work, all counters on one line: reported overhead grows with every thread added. Nothing in the source code changed except where the counters live.

Why would location matter? Put the addresses through the cache. Suppose `counts` starts at address `0x1000`. Each counter is 8 bytes, so they sit at `0x1000`, `0x1008`, `0x1010` and `0x1018`. The line number is the address divided by 64: all four give line `0x40`. To the cache, the four counters are one object.

**Animation: Four 8-byte counters inside 64-byte lines**
1. Each row is one 64-byte line split into eight 8-byte slots. All four counters (c0 to c3) land in line 0x40, at offsets 0, 8, 16 and 24.
2. Thread 0 writes c0. To write, its core must hold the entire line 0x40, so it takes all 64 bytes, including c1, c2 and c3.
3. Thread 1 now writes c1. Its core must take line 0x40 away from core 0. The line moves even though c0 and c1 are unrelated.
4. Threads 2 and 3 join, and the single line keeps moving between four cores. Every move stalls the core that wants it.
5. Fix preview: space the counters 64 bytes apart. Now c0 to c3 sit in lines 0x40 to 0x43, and each core keeps its own line.

This is **false sharing**: threads access *different* variables that happen to share a cache line, and at least one of them writes. The hardware cannot tell the variables apart, so it behaves as if the threads shared data.

Compare **true sharing**, where threads really access the same variable (a shared counter or a lock). True sharing needs coordination by design. False sharing is pure accident of layout.

> **key:** The unit of sharing between cores is the cache line, not the variable. Two variables in one line are shared as far as the hardware is concerned, whatever the source code says.

> **warn:** Correct code can still have false sharing. Tests pass, there is no race for a sanitizer (a race detector such as ThreadSanitizer, which flags conflicting unsynchronized accesses to the same memory) to report, and the profile only shows a slow, innocent-looking loop. It is found by measuring, not by reading for bugs.

**Quiz:** With 64-byte lines, which pair of 8-byte variables can falsely share a line?
A. A at 0x2000 and B at 0x2040
B. A at 0x2038 and B at 0x2040
C. A at 0x2010 and B at 0x2030
D. A at 0x2000 and B at 0x2080

*Answer:* C. A at 0x2010 and B at 0x2030. Divide by 64: 0x2010 and 0x2030 are both in line 0x80 (offsets 16 and 48). 0x2038 is in line 0x80 but 0x2040 starts line 0x81, so adjacent addresses can still be on different lines. Distance alone does not decide it; the line boundary does.

**Quiz:** Two threads write different fields of one struct that fits in a single cache line. A colleague says this cannot be slow because nothing is shared. What is the best reply?
A. Right, the compiler places each field on its own line automatically
B. Right, only atomic variables can cause cache contention
C. Wrong, but only because the struct needs a mutex
D. Wrong, the fields share one cache line, so each write forces the line to move between cores

*Answer:* D. Wrong, the fields share one cache line, so each write forces the line to move between cores. Compilers pack fields together to save space; they do not spread them across lines. Any write needs the whole line, so the two cores fight over it. No mutex is needed for correctness here, because the fields are distinct; the problem is purely performance.

## Lesson 2: Why a write steals the whole line: MESI and ownership

Each core has a private L1 data cache, so the same line can be cached in several places at once. A **cache coherence protocol** keeps those copies consistent. Drepper sums up its rules in two lines: a dirty (modified) line is present in only one cache, and clean copies can live in any number of caches.

The classic protocol is **MESI**, named for the four states a line can be in, per cache:

- **Modified (M)**: this core changed the line, and it is the only copy in any cache.
- **Exclusive (E)**: unchanged, and known not to be in any other cache.
- **Shared (S)**: unchanged, and maybe also in other caches.
- **Invalid (I)**: the slot holds nothing usable.

**Animation: MESI states of one line in one core's cache**
1. Every line starts Invalid. The interesting question is what a core must do before it may write.
2. A core reads a line nobody else holds: it becomes Exclusive. A later write needs no announcement, because no other copy exists.
3. If other cores also hold the line, a read leaves it Shared. Many readers can sit in Shared at once at no extra cost.
4. Writing a Shared line requires a Request For Ownership (RFO): all other copies are invalidated before this core goes to Modified.
5. The flip side: when another core issues an RFO for a line this core holds Modified, this core hands over the data and drops to Invalid. Its next access misses.
6. Another core reads a line this core holds Modified. This core sends the data, memory takes a copy too (Drepper's MESI), and both copies end Shared. Lesson 3 gives every transition.

The expensive step is the **Request For Ownership (RFO)**. Drepper describes it plainly: if a second processor wants to write a line that the first holds Modified, the first sends the line's contents and marks its own copy Invalid. Drepper calls RFO messages the point where things are going to be slow, and notes the cost is somewhat smaller, but still there, between cores on the same chip.

**Animation: Two cores ping-pong line 0x40**
1. Core 0 wants to write c0 and has no copy of line 0x40. It sends an RFO and receives the line in Modified state.
2. Core 1 wants to write c1, a different variable in the same line. It must also own the line, so it sends its own RFO.
3. Core 0 ships the whole 64 bytes over and drops to Invalid. Core 1 gets the line in Modified state and does its write.
4. Core 0's next increment of c0 misses. The RFO goes back the other way and the line returns to core 0. This cycle repeats for as long as both loops run.

> **tip:** Simplified: real processors implement more elaborate versions of MESI and track lines with on-chip structures rather than snooping one shared bus. Snooping means every cache watches a shared bus for other caches' requests and reacts to those for lines it holds; with many cores that bus becomes a bottleneck. The rule that matters here holds everywhere: only one core can hold a line in a writable state at a time. Lesson 3 shows the full rule table and how directories replace the shared bus.

**Predict:** Change the experiment: thread 0 keeps writing c0, while threads 1 to 3 only *read* c1, c2 and c3 in the same line. Is there still a problem?

*Answer:* Yes. Each write by core 0 needs ownership, which invalidates the readers' Shared copies, so their next reads miss and must fetch the line again, which in turn moves core 0's copy out of Modified. Reads alone are harmless (any number of Shared copies can coexist, which is why Drepper says constants can be grouped freely), but **one writer is enough** to make neighbors on the same line pay. OpenJDK is the open-source implementation of Java, and a JEP (JDK Enhancement Proposal) is its design document for a change. JEP 142 defines the problem exactly this way: two locations used by different cores on one line, with at least one core writing.

> **key:** False sharing needs three things at once: two or more cores, one cache line, and at least one writer. Remove any one (single thread, separate lines, or read-only data) and the line stops bouncing.

**Quiz:** Which access pattern causes the most coherence traffic on one 64-byte line?
A. Eight threads each read a different 8-byte field
B. One thread repeatedly writes all eight fields
C. Two threads on different cores each write their own field
D. Eight threads read the same field

*Answer:* C. Two threads on different cores each write their own field. Reads leave the line Shared in every cache with no ongoing traffic. A single writer keeps the line Modified in its own cache with no one to invalidate. Two writers on different cores each need an RFO before each write after the other one wrote, so the line ping-pongs.

**Quiz:** Core 0 holds line L in Exclusive state and writes to it. What must happen first?
A. Nothing: Exclusive means no other copy exists, so the line silently becomes Modified
B. An RFO is broadcast to invalidate other copies
C. The line is written back to main memory
D. Core 0 must first move the line to Shared

*Answer:* A. Nothing: Exclusive means no other copy exists, so the line silently becomes Modified. That is the whole point of the Exclusive state: Drepper notes a local write in E does not have to be announced, and that E to M is much faster than S to M. Trouble starts only once another core also wants the line.

## Lesson 3: MESI in full: every transition, plus MOESI, MESIF and directories

Lesson 2 followed one line through writes. A cache controller actually reacts to two kinds of event. **Local** events come from its own core: a read (load) or a write (store). **Remote** events are requests from other cores that it observes: a *read request* (another core wants a copy) and a *Request For Ownership* (another core wants to write). Add **eviction**, when the cache drops the line to make room, and every row of the state machine is covered.

One more message type matters. A core that already holds a line Shared and wants to write it does not need the data again, only the other copies gone. The *Primer on Memory Consistency and Cache Coherence* (Nagarajan, Sorin, Hill and Wood) calls this an **Upgrade**: it invalidates all shared copies, and it is faster than a full ownership request because the requester waits only for the request to be ordered, not for data to arrive.

Here are all the rules for one line in one cache, following Drepper's MESI for a snooping system, with the Primer's Upgrade for S to M, which Drepper calls an RFO message (each row is the current state):

```
     local read   local write     remote read          remote RFO        evict
M    hit          hit             send data, memory    send data, to I   write back
                                  takes it too, to S
E    hit          silent, to M    to S                 to I              drop
S    hit          Upgrade, to M   stay S               to I              drop
I    miss: E if   RFO, to M       ignore               ignore            -
     no copy, else S
```

Only M must write data back when evicted, because only M is dirty (newer than memory). E and S are clean and can be dropped, although some protocols still send a notice so a directory knows.

**Animation: What each event costs this cache (0 none, 1 message, 2 data)**
1. Each cell scores the work this cache does: 0 a state change only, 1 a control message, 2 a 64-byte line moves in or out. E scores 1 on a remote read because it must answer that it held a copy. Simplified: some designs let E supply data.
2. The M row is the costly one: any remote access forces this cache to ship the line, and evicting it means a write-back. False sharing keeps a line in M somewhere almost all the time.
3. E to M is free (a 0) while S to M needs an Upgrade message (a 1). That is why the E state exists: read-then-write by one core needs no coherence traffic at all.
4. The I row pays 2 on any local access: a miss must fetch the line. A false-sharing victim lives here, invalidated by the other writer and paying a full fetch on its next write.

Now a worked trace with three cores and one line X, starting with X only in memory. Assume a simple snooping MESI where memory answers requests for clean lines and a cache answers for a line it holds Modified.

**Animation: Three cores, one line X, five accesses**
1. C0 reads X. Nobody else has it, so memory sends the line marked exclusive: C0 goes from I to E. One data transfer, from memory.
2. C1 reads X. C0 sees the request and drops from E to S (it is no longer the only copy). The line is clean, so memory sends it. Both now hold S.
3. C1 writes X. It already has the data, so it sends an Upgrade: C0 invalidates its copy and C1 goes from S to M. Messages, but no data moved.
4. C0 reads X and misses. C1 holds it Modified, so C1 must supply the line, memory takes a copy as it passes, and C1 drops to S. Linux's perf profiler names this a HITM (hit Modified), as lesson 9 shows.
5. C2 writes X: an RFO. C0 and C1 both invalidate their S copies. Memory is up to date after step 4, so memory supplies the data and C2 ends in M.

Count the trace: five accesses, four data transfers (three from memory, one cache to cache) plus one write-back, and three invalidations (one in step 3, two in step 5). Step 3 is the cheap way to get write permission (no data), step 4 the expensive way to read (a dirty line elsewhere), and step 5 shows that an RFO on a widely shared line has to reach every sharer.

**Predict:** Replay step 4 with **MOESI** instead of MESI. What changes when C0 reads the line that C1 holds Modified, and what changes in step 5?

*Answer:* MOESI adds **Owned (O)**. The AMD64 Architecture Programmer's Manual defines it as holding the most recent data while other processors may hold copies, with main memory possibly stale; only one processor can hold a line in O, and all others must hold it Shared. So in step 4, C1 goes from M to **O** instead of S and sends the data only to C0, with no write-back. The Primer gives exactly these two benefits: no extra data message to update memory, and no needless memory write if the line is written again soon. In step 5 the owner C1, not memory, supplies the data to C2, because memory is stale.

Intel's variant is **MESIF**. The Primer's case study of Intel's QuickPath Interconnect (QPI) describes the **Forward (F)** state: a clean, read-only copy that, unlike S, may answer requests with data, and only one cache may hold a line in F at a time. F looks like O except that it is clean, so it can be dropped silently, while an O line must be copied back to memory before eviction. The point of F is to let read-only data come from a cache, usually faster than memory, with one designated responder instead of every sharer.

So far every request was broadcast and **snooped**: every cache checks every request. The Primer states the limit plainly: snooping is logically simple, but it does not scale to many cores because broadcasting does not scale.

The replacement is a **directory**: a structure that tracks which caches hold each line and in what state. A request goes to the directory (unicast), and the directory forwards it only to the caches that need it, for example to the single owner of a Modified line. The cost is an extra hop when the directory is not the owner. Many chips keep an *inclusive directory cache* with an entry for every line cached on the chip, so a miss in it proves the line is cached nowhere. AMD's HyperTransport Assist, a Primer case study, added such a directory cache to stop broadcasting every request between Opteron chips.

**Animation: Snooping broadcast versus a directory**
1. Snooping: the request goes to every cache, and each must look it up, even the two that do not hold X. With n cores every miss costs n lookups.
2. Directory: the request goes to X's directory entry, which knows core 2 is the owner, and is forwarded only there. Cores 1 and 3 never see it.
3. Core 2 sends the data straight to core 0: three hops (request, forward, data) instead of a broadcast. Real directories also track sharers so an RFO invalidates only them.

> **key:** The two expensive events this course keeps measuring: an **access that finds the line Modified in another cache** (the owner must supply it; for a load, perf calls it a HITM), and an **RFO or Upgrade on a line other cores hold** (every copy must be invalidated). Two writers on one line pay for an RFO to a Modified line on every hand-off; a reader next to a writer adds HITMs.

> **warn:** Misconception: "an Upgrade is free because no data moves". The writer still waits until every other copy is invalidated, and every sharer loses its copy and misses on its next read. Only E to M is truly free.

**Quiz:** Lines start in memory only. C0 reads X, C1 reads X, C0 writes X, C1 reads X (plain MESI as in Drepper). What are the final states, and how many cache-to-cache data transfers happened?
A. C0 M, C1 I; zero transfers
B. C0 S, C1 S; one transfer
C. C0 E, C1 S; two transfers
D. C0 O, C1 S; one transfer

*Answer:* B. C0 S, C1 S; one transfer. C0 E, then both S, then C0 Upgrades to M (C1 invalidated, no data). C1's read finds X Modified in C0, so C0 supplies it (one cache-to-cache transfer), memory takes the copy and both end Shared. O exists only in MOESI.

**Quiz:** Why does a write by a core holding a line Exclusive cost nothing, while the same write from Shared costs a message?
A. E lines are always in L1, S lines are in L3
B. S lines are dirty and must be written back first
C. E means no other cache can hold a copy, so nobody needs to be told; S means copies may exist and must be invalidated
D. Writes to E lines are buffered and never reach memory

*Answer:* C. E means no other cache can hold a copy, so nobody needs to be told; S means copies may exist and must be invalidated. That is Drepper's point that E to M is much faster than S to M. Neither state is dirty, and both can be in any cache level; the difference is only whether other copies might exist.

## Lesson 4: Putting a price on the ping-pong

To reason about how bad false sharing gets, build a small cost model. It is deliberately simple; the goal is to see which knobs matter, not to predict a real chip to the cycle.

- $k$ threads, each doing $n$ writes to its own variable.
- A write to a line the core already owns costs $h$ cycles.
- Moving ownership of a line to another core costs $C$ cycles.
- While a core owns the line, it gets $b$ writes in before another core takes it away.

With padding, every core owns its own line forever, so the threads run fully in parallel and finish in $n h$ cycles. With all variables on one line, only one core can write at a time. Every write is serialized, and every $b$ writes also pay one transfer. So each write costs $h$ plus its share of a transfer, $C$ divided by $b$. All $k$ threads push their $n$ writes through the line one at a time, so the shared run takes $k$ times $n$ times ($h$ plus $C$ over $b$) cycles. Divide that by the padded time $n h$ and the slowdown is $k$ times (1 plus $C$ over $b h$).

$$
T_{\text{padded}} = n\,h, \qquad T_{\text{shared}} = k\,n\left(h + \frac{C}{b}\right), \qquad S = \frac{T_{\text{shared}}}{T_{\text{padded}}} = k\left(1 + \frac{C}{b\,h}\right)\ \ (k \ge 2)
$$
*Slowdown S of shared versus padded under the simplified model: S equals k times (1 plus C over b h). With k = 1 there is nobody to steal the line, so S = 1.*

Worked example, with illustrative values (lesson 5 measures real ones) $h = 1$ cycle and $C = 100$ cycles, $k = 4$ threads, $n = 10^8$ writes each:

- Padded: $T = 10^8$ cycles.
- Shared, worst case $b = 1$ (the line moves on every write): $T = 4 \times 10^8 \times 101 = 4.04 \times 10^{10}$ cycles, so $S = 404$.
- Shared, $b = 50$ (each core batches 50 writes per visit): $T = 4 \times 10^8 \times 3 = 1.2 \times 10^9$ cycles, so $S = 12$.

**Animation: Two cores sharing one line versus owning their own**
1. Model with h = 1, C = 100, b = 4. Core 0 owns the line and does 4 writes in 4 cycles. Core 1 has asked for the line and waits.
2. After a 100-cycle transfer, core 1 writes 4 times while core 0, now Invalid, waits its turn.
3. Over 420 cycles the two cores complete 20 writes together. Most of the timeline is waiting for the line to arrive.
4. Padded: each core owns its line and writes every cycle. In the same 420 cycles the pair completes 840 writes, 42 times more. Over a long run the ratio approaches the model's S = 2 x (1 + 100/4) = 52.

**Animation: Slowdown from sharing one line, by thread count**
1. With b = 50 and C = 100 the model gives S = 6, 12 and 24 at 2, 4 and 8 threads: the shared version gets slower in total as you add threads, while padded stays flat.
2. Worst case b = 1: every write moves the line, and S reaches 404 at 4 threads. Real cores usually get several writes in per visit before the line is taken away, which is why measured penalties are smaller.
3. Lower C models cores that share a cache close by. In this model the penalty shrinks but still grows linearly with k, as writes to one line are serialized; real chips can do better (next block). Lesson 5 measures C: 7.4 to 136 ns on one Xeon Gold 6242 system.

Two consequences fall out of the model. First, in the model the shared version is not just slower than padded, it is slower than **one thread**, because $k$ threads push $k$ times the work through a single serial point; lesson 5 measures exactly that on a real chip. It is a model prediction, not a law: on a single-package quad-core Core 2, Drepper saw only a slight overhead that did *not* grow with the number of cores, even though its cores were split across two separate L2 caches, while the 4-socket Pentium 4 machine showed the large penalties of lesson 1. Second, the transfer cost $C$ depends on distance. Many multi-socket machines are NUMA (non-uniform memory access): each socket, or node, has its own local memory, and reaching another node's memory or caches takes longer. The guide by Joe Mario to perf c2c (a Linux tool for finding false sharing, covered in lesson 9) calls out HITMs (lesson 3's step 4) that cross NUMA nodes, remote HITMs, as the most expensive kind.

> **warn:** Simplified model: real chips overlap work with store buffers (queues that hold a core's writes while it keeps running) and out-of-order execution (running later independent instructions while an earlier one waits), prefetch lines before they are asked for, and have varying transfer latency by core distance. Use the model for direction and scaling, and measure the actual number on your hardware.

**Quiz:** Under the model with h = 1, C = 100 and b = 50, what is the slowdown S for 8 threads sharing one line?
A. 24
B. 3
C. 8
D. 808

*Answer:* A. 24. S = k(1 + C/(b h)) = 8 x (1 + 100/50) = 8 x 3 = 24. The 808 answer is the b = 1 worst case, and 3 forgets to multiply by k: all k threads' writes go through one line, one at a time.

**Quiz:** A team moves the threads in a false-sharing benchmark from two sockets onto two cores of one socket and the slowdown drops a lot. What does that show?
A. False sharing is fixed
B. The compiler removed the shared writes
C. Same-socket cores do not use cache coherence
D. The transfer cost C fell because the cores are closer, but writes are still serialized

*Answer:* D. The transfer cost C fell because the cores are closer, but writes are still serialized. Only C changed. The line still moves between two private L1 caches, and the k factor in S remains. Placement can hide the problem on one machine and expose it on another, which is why Drepper recommends testing on real SMP (symmetric multiprocessing: several processors sharing one memory) machines.

## Lesson 5: Measure C yourself: core-to-core latency and placement

Lesson 4's model has one number you cannot look up: $C$, the cost of moving a line from one core's cache to another's. You can measure it with a game of ping-pong. Two threads share one atomic integer on its own line. Thread A waits until the value is even and writes the next odd number; thread B waits for odd and writes the next even one. Every write must travel to the other core before that core can see it, so N round trips take $2N$ one-way transfers.

That is exactly how Erik Rigtorp's `c2clat` and the Rust tool `core-to-core-latency` by Nicolas Viennot work: pin the two threads to cores i and j, time many round trips, divide by two. `c2clat` keeps the fastest of 1,000 samples of 100 round trips; `core-to-core-latency` reports the median and uses compare-and-swap.

```
alignas(128) std::atomic<long> flag{0};   // starts its own 128-byte block

double one_way_ns(long n) {
    flag.store(0);
    std::chrono::steady_clock::time_point t0, t1;
    std::thread b([&] {                    // Linux: pin here with
        for (long i = 0; i < n; ++i) {     // pthread_setaffinity_np
            while (flag.load(std::memory_order_acquire) != 2 * i + 1) {}
            flag.store(2 * i + 2, std::memory_order_release);
        }
    });
    std::thread a([&] {
        t0 = std::chrono::steady_clock::now();
        for (long i = 0; i < n; ++i) {
            while (flag.load(std::memory_order_acquire) != 2 * i) {}
            flag.store(2 * i + 1, std::memory_order_release);
        }
        while (flag.load(std::memory_order_acquire) != 2 * n) {}
        t1 = std::chrono::steady_clock::now();
    });
    a.join(); b.join();
    return std::chrono::duration<double, std::nano>(t1 - t0).count() / (2.0 * n);
}
```
*The ping-pong core used here (clang++ -O2). A waits for even and writes odd, B the reverse; total time over 2n is the one-way latency.*

Pinning is the part a Mac cannot do. macOS has no `sched_setaffinity`. Its `THREAD_AFFINITY_POLICY` is documented in the SDK header as an experimental hint to share an L2, and in one run the call returned `46 ((os/kern) service not supported)`. So the scheduler picks the cores, and the result is a sample of wherever it put the pair. Measured on a shared machine, 3 runs of 40 trials of 200,000 round trips each:

```
thread_policy_set(AFFINITY) returned 46 ((os/kern) service not supported)
min 53.7  median 55.0  max 63.6 ns one-way
min 53.5  median 54.6  max 57.4 ns one-way
min 54.0  median 55.1  max 56.9 ns one-way
```

The same program with both threads at background QoS (a macOS quality-of-service class, a priority hint that steers them toward the slower of the chip's two core types; on the chip measured, 12 Performance cores next to 6 Super cores) gave medians of 191.5 and 172.0 ns. Which cores those were cannot be checked from user space.

**Animation: Example c2clat latency matrix, ns one-way (CPU not named)**
1. The example output in the c2clat README: entry (i, j) is the one-way latency between logical CPUs i and j. The README does not say which processor produced it.
2. Four pairs stand out at 13 to 16 ns: (0,4), (1,5), (2,6), (3,7). That pattern fits SMT siblings, two hardware threads of one core sharing its L1, numbered n and n+4.
3. Everything else is 48 to 66 ns: the line crosses between two physical cores through a shared cache. One outlier, CPU 0 to 1 at 92 ns, is a reminder that one sample can be noisy.

Bigger machines show more clusters. The `core-to-core-latency` README reports medians such as these:

- Intel Xeon Gold 6242: 7.4 ns between hyperthreads of one core, 48 ns within one socket, 136 ns across two sockets.
- AMD Ryzen 9 5950X: 17 ns inside each group of 8 cores and 85 ns between the two groups.
- Apple M1 Pro: 40 ns inside each group of 3 performance cores, 53 ns between the 2 efficiency cores, and about 145 ns across groups, which the README compares to multi-socket latency.

To name the clusters on Linux, read the topology recalled from cache-hierarchy: `shared_cpu_list` in each cache's sysfs directory, and `core_cpus_list` (old name `thread_siblings_list`) under `/sys/devices/system/cpu/cpuN/topology/` for SMT siblings.

**Animation: Lesson 4's slowdown with measured C values (Xeon Gold 6242)**
1. Illustrative h = 1 ns per write and b = 10, so S = k(1 + C/10). Hyperthreads of one core, C = 7.4 ns: S = 3.5 at k = 2. Sharing an L1 keeps transfers cheap.
2. Two cores of one socket, C = 48 ns: S = 11.6 at k = 2. Same bug, same code, more than three times worse.
3. Two sockets, C = 136 ns: S = 29.2 at k = 2. This is Drepper's 4-socket result versus the mild Core 2 result in lesson 4, now as numbers you can measure.

Now measure the bug itself. Lesson 1's program, cut to 20 million relaxed `fetch_add`s per thread on its own counter, run with 1, 2 or 4 threads, with the counters either 8 bytes apart or 128 bytes apart. Five runs each, threads not pinned:

```
threads  spacing  ms (5 runs)                        median
1        128      30.8 30.9 31.4 32.7 36.1           31.4
2        8        216.6 222.5 225.5 227.5 227.6      225.5
2        128      31.4 31.4 31.4 31.4 31.5           31.4
4        8        470.1 470.7 470.8 470.9 472.5      470.8
4        128      32.8 33.0 33.1 33.1 33.4           33.1
```

Packed is 7.2 times slower than padded with 2 threads (range 6.9 to 7.2 across runs) and 14.2 times with 4 (range 14.1 to 14.4). With 4 threads the packed version is also about 3.8 times slower than one thread doing all 80 million adds (123 ms when run).

**Predict:** Fit lesson 4's model to those numbers. The padded write costs $h = 33.1 \text{ ms} / 2 \times 10^7 = 1.655$ ns, the measured $C$ is about 55 ns and $k = 4$ gives $S = 14.2$. How many writes $b$ does a core get per visit of the line?

*Answer:* Solve $S = k(1 + C/(b h))$ for $b$: $14.2 / 4 = 3.55 = 1 + 55 / (1.655\, b)$, so $b = 55 / (1.655 \times 2.55) \approx 13$. The 2-thread run gives $b \approx 13.5$ the same way. So each core gets about 13 atomic adds in before the line is taken away. The worst case $b = 1$ would predict $S = 137$, ten times what was measured. This is a fit of a simplified model on an unpinned, shared machine, not a hardware constant.

One more measurement is surprising. On the ARM CPU measured, `sysctl hw.cachelinesize` reports 128 bytes, and cache-hierarchy's lab on the same chip used 128. Yet with two threads, counters 8, 40 or 48 bytes apart were slow (about 230 ms) while counters 64, 72, 80, 96, 136 or 192 bytes apart were fast (about 33 ms), in three runs of each. The boundary for this atomic test was 64 bytes. No Apple documentation found for this course explains it. The separate atomics-cas course saw the same 64-byte granule on the same chip from another angle: unaligned 8-byte reads tore only where they crossed a 64-byte boundary. Treat it as a measured fact about one test on one chip, and keep padding to 128 on aarch64 as crossbeam does: it is cheap insurance, and other Arm cores differ.

> **tip:** Rigor for these numbers (warm-up, repetition, reporting spread, frequency changes) is in the separate microbenchmarking-pitfalls course (not a prerequisite); here, the first trial of a ping-pong run was sometimes slower (up to about 65 ns against a median of 55) before the cores settled. Pin threads where the OS allows it, and say so when it does not.

> **key:** C is not one number per machine. It depends on how far apart the two cores are: same core (SMT), same cluster or cache, another cluster, another socket. Measure it, and remember that the same false-sharing bug can cost several times more on a bigger machine than on your laptop.

**Quiz:** A ping-pong between CPUs 3 and 7 reports 13 ns, and between CPUs 3 and 4 reports 53 ns. What is the most likely explanation?
A. CPU 4 is overheating
B. CPUs 3 and 7 are two hardware threads of one core and share its L1; 3 and 4 are separate cores
C. The benchmark measured memory latency, not cache-to-cache latency
D. CPUs 3 and 7 are on different sockets

*Answer:* B. CPUs 3 and 7 are two hardware threads of one core and share its L1; 3 and 4 are separate cores. Hardware threads of one core share the L1, so the line never leaves the core and the hand-off is fastest. Cross-socket would be the slowest pair, not the fastest. Check core_cpus_list (old name thread_siblings_list) to confirm.

**Quiz:** You measure your false-sharing fix on a laptop and see a 2x gain. Production runs on two sockets. What should you expect there?
A. The same 2x, because the bug is in the code
B. No gain, because sockets do not share caches
C. A larger gain, because the transfer cost C across sockets is several times larger, so the unfixed version is worse there
D. A smaller gain, because cross-socket lines are never shared

*Answer:* C. A larger gain, because the transfer cost C across sockets is several times larger, so the unfixed version is worse there. S grows with C. The core-to-core-latency data shows cross-socket transfers about 2 to 3 times slower than within a socket on the Xeons it lists, so the bug costs more there and the fix gains more.

## Lesson 6: Fixing it: pad, align, or stop sharing writes

There are four standard fixes, in roughly the order you should consider them:

1. **Do not share writes at all.** Accumulate in a local variable (a register or the thread's stack) and combine results once at the end.
2. **Thread-local storage.** Drepper notes that `__thread` variables get a separate area per thread, so false sharing is not a problem unless the program creates one artificially.
3. **Pad and align** each hot per-thread item to its own line.
4. **Group by access pattern.** Keep read-only and read-mostly data away from data that is written often.

```
// Fix 1: keep the hot loop's writes private, publish once.
void worker(int id, long n) {
    long local = 0;                 // lives in a register
    for (long i = 0; i < n; ++i)
        ++local;
    counts[id].store(local, std::memory_order_relaxed);  // one shared write
}
```
*The cheapest fix, when the algorithm allows it. The shared line is touched once per thread instead of n times.*

When threads really must update shared memory as they go (statistics read live, queue indices), give each hot item its own line. C++17 added a constant in namespace `std` for exactly this, `hardware_destructive_interference_size`: the minimum offset between two objects to avoid false sharing. The name comes from the proposal that added it, P0154: two objects that slow each other down by sharing a line interfere destructively, so the constant is how far apart to keep them. `alignas` makes the object start on a boundary of that size, and the compiler rounds the object's size up to a multiple of its alignment, which supplies the padding. In Rust, the crossbeam library, a widely used set of concurrency tools, provides `CachePadded<T>`, a wrapper that pads and aligns any value to its own line.

```
#include <atomic>
#include <new>

struct alignas(std::hardware_destructive_interference_size) Slot {
    std::atomic<long> count{0};
};
Slot counts[4];   // each Slot starts on its own boundary

// Rust: crossbeam_utils::CachePadded<T> pads and aligns T
// struct Queue<T> {
//     head: CachePadded<AtomicUsize>,
//     tail: CachePadded<AtomicUsize>,
//     buffer: *mut T,
// }
```
*C++ uses alignas on the type; crossbeam's documentation uses the head and tail of a queue as its example of fields to keep apart.*

**Predict:** Instead of alignas, someone writes `struct Slot { long count; long sum; char pad[48]; };` (exactly 64 bytes) and puts 3 of them in an array that happens to start 56 bytes into a cache line. Is each thread's data now on its own line?

*Answer:* No. Padding fixes the **size** but not the **start address**. With the array at offset 56, thread 0's `count` sits in the last 8 bytes of one line and its `sum` in the first 8 bytes of the next line, which also holds thread 1's `count`. Every boundary is shared between two neighbors, so the false sharing is back. Size and alignment are both needed, which is why `alignas` and `CachePadded` set the alignment, not just the size.

**Animation: Padding without alignment straddles lines**
1. Aligned: three 64-byte slots start at a line boundary (0x2000). Thread t's count and sum sit together in line 0x80 + t, and no line holds two threads' data.
2. Same 64-byte slots starting at 0x2038, offset 56. Thread 0's count is at the end of line 0x80 and its sum at the start of line 0x81.
3. Line 0x81 now holds t0.sum and t1.cnt; line 0x82 holds t1.sum and t2.cnt. Each boundary line has two writers, so it ping-pongs exactly as before.

Padding has a price, and Drepper names it: putting every variable on its own line would blow up the program's footprint, so be selective. The numbers grow fast. 64 per-thread 8-byte counters packed together take 512 bytes, which is 8 lines. Padded to 64 bytes they take 4,096 bytes; padded to 128 bytes, 8,192 bytes. For a queue with two `CachePadded` indices and a buffer pointer, the struct grows from 24 bytes to 384 bytes on x86-64, where `CachePadded` uses 128 (lesson 8 explains why): two 128-byte padded indices take 256 bytes, the 8-byte pointer brings it to 264, and rounding up to a multiple of the 128-byte alignment gives 384.

**Animation: Memory for 64 per-thread 8-byte counters**
1. Packed: 64 x 8 = 512 bytes, only 8 cache lines, but every line has 8 writers.
2. Padding to 64 bytes gives each counter a private line: 64 x 64 = 4,096 bytes, 8 times more.
3. Padding to 128 bytes, the conservative choice for x86-64 discussed in lesson 8: 8,192 bytes, 16 times the packed size.

> **key:** A fix needs both size and alignment: each hot item must start on a line boundary and be at least a line long. And pad only data that different threads write often; group everything else tightly.

**Quiz:** Eight threads update a shared histogram with 1,000,000 buckets of 8 bytes; updates land on random buckets. What is the best fix?
A. Give each thread a private histogram and merge them at the end
B. Pad every bucket to 64 bytes
C. Align the histogram array to 64 bytes
D. Use a bigger cache line size constant

*Answer:* A. Give each thread a private histogram and merge them at the end. Padding every bucket would turn 8 MB into 64 MB and wreck cache use for little gain, since random buckets rarely collide. Per-thread histograms (fix 1) remove shared writes entirely, at the cost of 8 copies and one merge. Aligning the array only moves where the boundaries fall.

**Quiz:** Spot the bug: `struct Stats { std::atomic<long> hits; std::atomic<long> misses; };` with `alignas(64) Stats per_thread[8];`. Each thread writes only its own element. What is wrong?
A. Nothing: the array is aligned, so elements are on separate lines
B. Each element is only 16 bytes, so four threads' elements share each 64-byte line
C. alignas cannot be used on arrays
D. The two atomics in one element will falsely share

*Answer:* B. Each element is only 16 bytes, so four threads' elements share each 64-byte line. alignas on the array aligns only its start. Each element is 16 bytes, so elements 0 to 3 share the first line and 4 to 7 the second. Put alignas on the struct type (so sizeof becomes 64) instead. Fields inside one element are written by the same thread, so they do not cause false sharing.

## Lesson 7: Where false sharing hides: structs, arrays, allocators and locks

So far the culprit was a toy array of counters. In real code false sharing hides in layouts that look harmless. This lesson is a catalogue of five places it turns up, each with its fix, and a way to see a struct's line boundaries before you ever run a profiler.

**1. A per-thread results array.** A parallel loop where thread `tid` accumulates into `results[tid]` is lesson 1's bug in disguise: `results` is a packed array of 8-byte slots, so 8 threads share each 64-byte line (16 per 128-byte line). The fix is lesson 6's fix 1: accumulate into a local variable inside the loop and write `results[tid]` once at the end.

```
// Hidden: every iteration writes a shared, packed array
for (long i = begin; i < end; ++i)
    results[tid] += f(data[i]);

// Fixed: the loop touches only a local; one shared write per thread
double local = 0;
for (long i = begin; i < end; ++i)
    local += f(data[i]);
results[tid] = local;
```
*The same algorithm, with the shared write moved out of the hot loop.*

**2. Read-mostly fields next to a hot counter.** A config struct holds `port`, `max_conn` and `timeout`, read by every request, plus a `requests` counter incremented by every request. All of it fits in one line, so every increment invalidates the config in every other core, and readers who never write anything miss on fields that never change. This is Drepper's grouping advice: separate read-only and read-mostly variables from read-write ones, group read-write variables used together, and give variables written often by different threads their own line.

Measured with 4 threads: one thread increments a counter while three threads read three neighbouring config words 50 million times each. With the counter 24 bytes from the config (same line), the readers took 33 to 55 ms, median 45 ms, across 5 runs; with it 64 or 128 bytes away they took 24 ms in every run. The readers ran about 1.9 times slower for a write they never made.

```
struct Config {                    // before: one 32-byte block
    const char* name;              // read by every request
    int port;
    int max_conn;
    std::atomic<long> requests;    // written by every request
    double timeout_s;
};
struct ConfigFixed {               // after: hot field in its own block
    const char* name;
    int port;
    int max_conn;
    double timeout_s;
    alignas(128) std::atomic<long> requests;
};
static_assert(offsetof(ConfigFixed, requests) % 128 == 0);

// prints, for each field: offset, offset / 64, offset / 128
Config: sizeof 32
  requests   offset  16  64B line 0  128B block 0
  timeout_s  offset  24  64B line 0  128B block 0
ConfigFixed: sizeof 256, alignof 128
  timeout_s  offset  16  64B line 0  128B block 0
  requests   offset 128  64B line 2  128B block 1
```
*offsetof plus static_assert makes the layout a compile-time check. Output from clang++ (other fields omitted). The fix costs 224 bytes per struct.*

On Linux, **pahole** (from the dwarves tools) prints a compiled struct's layout from its debug information: each field's offset and size, holes left by alignment, and markers such as `/* --- cacheline 1 boundary (64 bytes) was 24 bytes ago --- */`, with `--cacheline_size` to change the line size. It is not run here (it reads DWARF debug info from ELF files, the Linux binary format, while macOS uses Mach-O, and this course was built on macOS). In Rust, `std::mem::offset_of!` (stable since Rust 1.77) gives the same offsets; with `#[repr(C)]` and a `#[repr(align(128))]` wrapper, a std-only version of `ConfigFixed` printed `size 256, align 128, requests at 128` here.

**3. A lock beside unrelated hot data.** A mutex is a word that every acquiring thread writes. If it shares a line with a counter that other threads update without the lock, the two fight. The opposite case is fine and often good: a lock and the data it protects, always used together by the same thread, belong in one line, since whoever holds the lock writes both and one line transfer brings both. That holds while the lock is lightly contended; if many waiters spin on the lock word while the holder works, they keep pulling the line away, so a hot lock is better on a line of its own. Joe Mario's perf c2c guide also lists hot locks that are misaligned and spill across two lines as something its report makes easy to spot.

**4. Small heap objects.** Two threads that each `malloc` 16 bytes can receive neighbouring blocks of one line. The Hoard paper (Berger and colleagues, 2000) calls this *active* false sharing, induced by the allocator itself, and *passive* false sharing when `free` lets pieces of a line handed to different threads be reused by different threads. Measured with macOS's default allocator: four threads each allocated one 16-byte counter and incremented it 20 million times. In 5 of 6 runs two of the four objects landed in one 64-byte line and the run took 224 to 236 ms; in the run where all four were on separate lines it took 59 ms. How per-thread allocator caches avoid this is the subject of the separate thread-caches-magazines course.

**5. Kernel per-CPU data.** The Linux kernel marks hot shared structures with `____cacheline_aligned_in_smp` (lesson 8) and keeps per-CPU copies where it can. Its `percpu_counter` (include/linux/percpu_counter.h) is the counter version: each CPU adds to its own small counter, and only when that local value reaches a batch size (by default the larger of 32 and twice the number of online CPUs, in lib/percpu_counter.c) does it take a lock and fold it into the shared total. `percpu_counter_read` returns that approximate total cheaply; `percpu_counter_sum` adds up every CPU for a more accurate but much slower one.

**Animation: Hot and read-mostly fields: before and after**
1. Before: the Config fields in one block (simplified: one cell per field; port and max_conn are 4-byte ints, so the real struct is 32 bytes). Four are read-mostly (blue); reqs (red) is written by every request on every core.
2. A writer on core 1 increments reqs: the whole block becomes Modified in core 1. Readers on other cores lose name, port, max and tmout too, and miss on their next request.
3. After: reqs moves to its own 128-byte block. The read-mostly block stays Shared in every cache, and only the counter's block moves between writers.

> **warn:** The fix for one hot counter that many threads really must update is not padding: padding cannot separate threads that write the same variable. That is true sharing, and the fix is to shard it, as percpu_counter above does; lesson 8 adds Java's equivalent.

**Quiz:** `struct Stats { std::atomic<long> hits; int shard_id; int flags; std::atomic<long> misses; };` One `Stats` per shard; each shard's thread writes `hits` and `misses`, while a monitor thread reads `shard_id` and `flags` of every shard once a second. Is there false sharing worth fixing?
A. Yes, between hits and misses in one struct
B. Hardly: each struct's writes come from one thread, and the monitor reads rarely; check neighbouring structs in the array instead
C. Yes, the monitor's reads cause RFOs
D. No, ints and atomics never share a line

*Answer:* B. Hardly: each struct's writes come from one thread, and the monitor reads rarely; check neighbouring structs in the array instead. hits and misses are written by the same thread, which is not false sharing. A reader that comes once a second causes one miss per second. The real risk is the array: 24-byte structs from different shards share lines, so align the struct type.

**Quiz:** A per-request `std::mutex m` is placed in the same struct as `int bytes_in_flight` that it protects and that is only changed under the lock, and the lock is rarely contended. Should they be split onto separate lines?
A. No: whoever holds the lock writes both, so keeping them together means one line moves per critical section
B. Yes, a lock must always have its own line
C. Yes, because mutexes are larger than a cache line
D. Only on x86-64

*Answer:* A. No: whoever holds the lock writes both, so keeping them together means one line moves per critical section. Splitting them would turn one line transfer per critical section into two. Separate a lock from data written by threads that do not hold it, not from the data it protects. A heavily contended lock is different: waiters spinning on it pull the line from the holder, so it deserves its own line.

## Lesson 8: How big is a line, and how real systems pad

Every fix depends on a number: the line size. Linux exposes it per cache in sysfs, the virtual file system under /sys where the kernel publishes hardware details as small files, as `coherency_line_size`, documented as the minimum amount of data transferred from memory to cache. Hardcoding 64 is common, but the right padding is not always the line size.

crossbeam's `CachePadded` documents its choices per architecture, and they show the variety. On x86-64 it uses 128, with the comment that starting from Intel's Sandy Bridge (its processor design from 2011), the **spatial prefetcher** pulls pairs of 64-byte lines at a time, so it pessimistically assumes 128-byte lines. A prefetcher is hardware that loads lines before the code asks for them; Intel's optimization manual describes this one as completing each line fetched into L2 with its neighbor in the same 128-byte aligned pair, so two 64-byte lines travel together. Folly, Facebook's open-source C++ library, reaches the same conclusion: its microbenchmarks showed pairs of lines seeing destructive interference under heavy atomic increments on Sandy Bridge, so its fallback value (used when the standard library does not provide the C++17 constant) is 128 on x86-64.

**Animation: crossbeam CachePadded alignment by architecture**
1. crossbeam's per-architecture N. The docs say N is just a reasonable guess, not guaranteed to match the machine you run on.
2. x86-64 lines are 64 bytes, yet the padding is 128 because the prefetcher couples adjacent lines. aarch64 is 128 because some big cores have 128-byte lines.

C++ has a portability trap here. GCC's documentation for `-Winterference-size` explains that the value of `hardware_destructive_interference_size` depends on the `-mtune` setting, the flag that picks which processor to optimize for. A translation unit is one source file plus the headers it includes, compiled on its own, so translation units built with different tuning can disagree on a struct's layout. It advises not using these constants in library headers where ABI stability matters (the application binary interface is the binary contract, such as struct layouts, that separately compiled code relies on), and warns about such uses by default. A fixed constant you choose yourself (often 64 or 128) avoids that. Measured here with Apple clang 21, the constant is 256 on arm64 but 64 for an x86-64 target, half the 128 crossbeam and folly use against paired-line prefetch. Its sibling `hardware_constructive_interference_size` (64 on both) is the opposite: the most bytes likely to share one line, for data you want together.

Real systems bake these fixes into their APIs:

- **Linux kernel**: `____cacheline_aligned_in_smp` aligns a field or struct to the cache line size in SMP (symmetric multiprocessing) builds and expands to nothing on uniprocessor builds.
- **Java**: JEP 142 (JDK 8) added padding for fields marked `@Contended`. HotSpot, the standard OpenJDK virtual machine, pads 128 bytes by default (`ContendedPaddingWidth`), and `RestrictContended` limits the annotation to trusted classes by default. `LongAdder` is a Java counter that spreads its sum over several cells, which threads add to separately and a read adds up. Its cells are `@Contended`, so threads that collide spread over padded cells.
- **Rust**: crossbeam's queues keep head and tail in separate `CachePadded` fields.
- **Rust std**: there is no `CachePadded` in std; `#[repr(align(128))]` on a wrapper struct gives the same alignment and size rounding with no dependency.

Padding separates *different* variables. When many threads write the *same* counter, that is true sharing and padding cannot help; the general fix is to **shard the hot write**. Linux's `percpu_counter` (lesson 7) keeps one small counter per CPU and folds into a shared total only every batch; Java's `LongAdder` spreads adds over `@Contended` cells and sums them on read. Both trade an exact, cheap read for writes that stay on the writer's own line.

> **warn:** Do not pad on a hunch. Padding costs memory and can push other hot data out of cache, which is why Drepper calls padding every variable unacceptable. Confirm with perf c2c (next lesson) or a before-and-after benchmark that the line is really contended.

**Quiz:** Why might a library avoid the C++17 constant `hardware_destructive_interference_size` in a public header?
A. Its value can change with compiler tuning flags, so separately built code may disagree on struct layout
B. It is not defined in C++17
C. It is always 64, which is too small
D. It only works with std::atomic members

*Answer:* A. Its value can change with compiler tuning flags, so separately built code may disagree on struct layout. GCC sets it from -mtune, and its documentation warns that all translation units relying on it must use the same tuning. In a public header that is an ABI hazard, so libraries often use a fixed constant such as 128 instead.

**Quiz:** A Rust crate wants per-worker counters without false sharing on x86-64 and aarch64, using only the standard library. What works?
A. `#[repr(align(64))]` on a wrapper struct, because both lines are 64 bytes
B. `#[repr(align(128))]` on a wrapper struct, so each counter starts a 128-byte block and the size rounds up to 128
C. `std::sync::atomic::CachePadded<AtomicU64>`
D. `#[repr(packed)]` to remove padding

*Answer:* B. `#[repr(align(128))]` on a wrapper struct, so each counter starts a 128-byte block and the size rounds up to 128. repr(align(N)) sets the alignment and rounds the size up to a multiple of N, exactly what CachePadded does. 128 matches crossbeam's choice for both architectures (adjacent-line prefetch on x86-64, 128-byte lines on some Arm cores). std has no CachePadded, and packed removes the separation you want.

## Lesson 9: perf c2c end to end: reading a real report and proving the fix

You suspect false sharing. `perf c2c` (cache to cache) on Linux answers three questions: which cache lines are contended, which offsets inside them are touched, and by which code on which CPUs. Its unit of evidence is the **HITM**, which Joe Mario's guide defines as a load that hit a modified cache line in another cache: lesson 3's step 4. Remote HITMs cross NUMA nodes (sockets with their own memory) and cost the most.

How it gets the data depends on the CPU, per the perf-c2c man page. On Intel it uses load-latency sampling and precise store sampling: the default load event is `cpu/mem-loads,ldlat=30/P`, so only loads slower than 30 cycles are sampled. On AMD it uses IBS op sampling, and the man page says it is not supported on Zen 3. On Arm64 it uses SPE, where not every memory operation is sampled and the default display is *peer snooping* instead of HITM. `perf c2c record` also turns on data addresses, physical addresses and the sample CPU (`-W -d --phys-data --sample-cpu`). How these precise memory samples work underneath (PEBS, IBS, SPE, the data source field) is covered in the separate hardware-performance-counters course (not a prerequisite), in its lesson on precise memory sampling.

> **warn:** Two blind spots follow from that design. Loads faster than the ldlat threshold are never sampled, and sampling is statistical, so rare or brief contention can be missed. Mario also advises recording for only 3 to 10 seconds: longer windows mix accesses that were never concurrent.

```
# Linux, not run here (this course was built on macOS, which has no perf)
perf c2c record -- ./counter_bench             # sample loads and stores
perf c2c record -F 60000 -a --all-user sleep 5  # whole system, user code, 5 s
perf c2c report -NN -c pid,iaddr --stdio        # node info, coalesce by code address
perf c2c report -NN -d lcl -c pid,iaddr --stdio # sort by local HITMs
perf c2c report --stdio --double-cl             # pair adjacent lines (prefetch)
perf c2c record --call-graph dwarf,8192 -F 60000 -a --all-user sleep 5
perf c2c report -NN -g --call-graph -c pid,iaddr --stdio   # who called it
```
*Commands from the man page and Joe Mario's guide. Mario finds the line first without call graphs, then re-records with them.*

The stdio report has four parts, per the man page: **Trace Event Information** (totals of every load and store sampled, by where it was served), **Global Shared Cache Line Event Information**, the **Shared Data Cache Line Table** (the most contended lines) and the **Shared Cache Line Distribution Pareto** (each line broken down by offset). In Mario's example run, the trace table showed 12,757 remote and 3,402 local HITMs, and 57.3% of loads that missed the local node's caches were served by a modified line in a remote cache. Mario's rule: if that remote HITM figure is not close to zero, there is likely false sharing worth fixing.

A row of the Shared Data Cache Line Table, from Mario's example:

```
Index  Cacheline  records  Rmt Hitm  LLC Load Hitm      Store Reference
                                     Total  Lcl   Rmt  Total   L1Hit   L1Miss
0      0x602180   149904   77.09%    12103  2269  9834 109504  109036  468
1      0x602100    12128   22.20%     3951  1119  2832      0       0    0
```

Line 0 holds 77% of all remote HITMs, so start there. Rmt and Lcl split HITMs by whether the owning cache was on another node; Store Reference counts sampled stores that hit or missed L1. Line 1 has HITMs but no sampled stores, so its writes went unsampled, a reminder that the numbers are samples.

The Pareto table for line 0x602180, trimmed to the columns that decide the case (HITM and store shares are per offset within the line; cycles are averages, which perf's source computes as means):

```
 Rmt    Lcl   St L1Hit Offset Code addr cycles rmt hitm cpu cnt Line
65.51% 55.88% 75.20%   0x0    0x400b4f  27161           9       144
 0.41%  0.35%  0.00%   0x0    0x400b56  18088           9       145
 0.00%  0.00% 24.80%   0x0    0x400b61      0           9       145
 7.50%  9.92%  0.00%   0x20   0x400ba7   2470           2       154
17.61% 20.89%  0.00%   0x28   0x400bc1   2294           2       158
 8.97% 12.96%  0.00%   0x30   0x400bdb   2325           2       162
```

Line is the source line in false_sharing_example.c. Every sampled store hit offset 0x0 (75.20% plus 24.80%); the readers at 0x20 to 0x30 stored nothing. The last column of the real report, Node{cpu list}, shows offset 0x0 touched from CPUs on all four nodes.

**Animation: Reading the Pareto table for line 0x602180**
1. Each cell is one 8-byte offset in the 64-byte line. Four offsets were sampled: 0x0, 0x20, 0x28 and 0x30.
2. Offset 0x0: the lock word, touched from lines 144 and 145 on 9 CPUs; remote HITM loads from line 144 average 27,161 cycles. The lock threads truly share it, and padding cannot remove that part.
3. Offsets 0x20, 0x28, 0x30: three read-only fields, three source lines, 2 CPUs each, no sampled stores. They take HITMs only because 0x0 is written in the same line: false sharing.
4. The fix is layout: put the written lock word at 0x0 on its own line, as the example's NO_FALSE_SHARING build does with padding; the read-only fields can stay grouped. Then re-record.

Options worth knowing, from the man page:

- `-d rmt`, `-d lcl` or `-d peer` picks what to sort and display by; the default is total HITMs, except peer on Arm64.
- `-c` chooses how offsets are coalesced: `tid`, `pid`, `iaddr` (code address), `dso`; the default in current perf is `iaddr` (older man pages say `pid,iaddr`).
- `-N` adds node information, `--show-all` shows lines below the default HITM-share cutoff (0.1% in current perf), and `--full-symbols` stops truncating names.
- `--double-cl` groups lines in pairs for CPUs whose adjacent-line prefetcher makes sharing behave as if the line were twice as long; perf's source simply doubles the line size when computing a line's address and offset.

Close the loop. Apply the fix (alignas, a padded wrapper, or a local accumulator), rebuild, and record again under the same load. The proof is two-sided: the line's share of HITMs in the Shared Data Cache Line Table falls or the line disappears, *and* the benchmark or service gets faster. Lines that did not change are a useful control. If the HITMs merely move to the neighbouring line, suspect adjacent-line prefetch and try `--double-cl` and 128-byte padding.

> **key:** Read the Pareto table by asking: how many offsets, how many code addresses, how many CPUs? One offset hit by many CPUs from the same code is true sharing. Several offsets from different code on different CPUs, with at least one of them written (check the Store Refs columns), is false sharing.

**Quiz:** A queue pads head and tail to 64 bytes each, yet still scales badly on x86-64. `perf c2c report --double-cl` shows heavy HITMs on one line pair: offset 0x0 written by `push` threads and 0x40 by `pop` threads. Likely cause?
A. True sharing on one variable
B. A compiler bug
C. False sharing caused by adjacent-line prefetching, since 0x0 and 0x40 are neighboring 64-byte lines
D. The two functions are on the same core

*Answer:* C. False sharing caused by adjacent-line prefetching, since 0x0 and 0x40 are neighboring 64-byte lines. Offsets 0x0 and 0x40 are 64 bytes apart, so with 64-byte lines they are different lines. When they still show up together, the adjacent-line (spatial) prefetcher pairing is the suspect; perf c2c's --double-cl option groups lines in pairs for exactly this. Padding to 128, as crossbeam and folly do on x86-64, is the usual fix.

**Quiz:** A perf c2c Pareto table shows one line with a single offset 0x18, touched from one code address in `stats_inc` on 24 CPUs, with long remote HITM cycles. What fix fits?
A. Pad the struct so offset 0x18 is on its own line
B. Use --double-cl and pad to 128 bytes
C. Nothing: HITMs on one offset are harmless
D. Shard the counter per thread or per CPU and sum on read, since all CPUs write the same variable

*Answer:* D. Shard the counter per thread or per CPU and sum on read, since all CPUs write the same variable. One offset, one code address, many CPUs: that is true sharing of one variable. Padding cannot separate threads that write the same word. Shard it as percpu_counter or LongAdder do.

**Quiz:** On an Intel machine perf c2c shows no HITMs, yet the program still scales badly with threads. Which explanation is consistent with how perf c2c samples?
A. perf c2c only works on AMD
B. HITMs only exist on multi-socket machines
C. The contention could be in stores or in loads below the 30-cycle ldlat threshold, or rare enough that sampling missed it; or the bottleneck is not coherence at all
D. No HITMs proves the threads share no cache lines

*Answer:* C. The contention could be in stores or in loads below the 30-cycle ldlat threshold, or rare enough that sampling missed it; or the bottleneck is not coherence at all. Only loads slower than ldlat are sampled, and sampling is statistical. An empty table is weak evidence. Confirm with a before-and-after benchmark, and check other bottlenecks (locks, memory bandwidth) with the tools in hardware-performance-counters.

## Sources

- [Drepper, What every programmer should know about memory, part 2: CPU caches (LWN)](https://lwn.net/Articles/252125/)
- [Drepper, part 6: More things programmers can do, concurrency (LWN)](https://lwn.net/Articles/256433/)
- [cppreference: hardware_destructive_interference_size](https://en.cppreference.com/w/cpp/thread/hardware_destructive_interference_size)
- [P0154R1: hardware interference size (Bastien, Giroux)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0154r1.html)
- [GCC warning options: -Winterference-size](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)
- [crossbeam-utils CachePadded docs](https://docs.rs/crossbeam-utils/latest/crossbeam_utils/struct.CachePadded.html)
- [folly/lang/Align.h (interference size rationale)](https://github.com/facebook/folly/blob/main/folly/lang/Align.h)
- [perf-c2c(1) Linux manual page](https://man7.org/linux/man-pages/man1/perf-c2c.1.html)
- [Joe Mario: C2C, false sharing detection in Linux perf](https://joemario.github.io/blog/2016/09/01/c2c-blog/)
- [JEP 142: Reduce Cache Contention on Specified Fields](https://openjdk.org/jeps/142)
- [OpenJDK Contended annotation source](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/jdk/internal/vm/annotation/Contended.java)
- [Linux include/linux/cache.h](https://github.com/torvalds/linux/blob/master/include/linux/cache.h)
- [Nagarajan, Sorin, Hill, Wood: A Primer on Memory Consistency and Cache Coherence, 2nd ed. (PDF)](https://pages.cs.wisc.edu/~markhill/papers/primer2020_2nd_edition.pdf)
- [AMD64 Architecture Programmer's Manual Vol. 2, rev 3.38: memory coherency and MOESI (PDF)](https://www.scs.stanford.edu/~zyedidia/docs/x86/amd-manual.pdf)
- [rigtorp/c2clat: core-to-core latency tool](https://github.com/rigtorp/c2clat)
- [nviennot/core-to-core-latency: results by CPU](https://github.com/nviennot/core-to-core-latency)
- [Linux kernel docs: CPU topology in sysfs](https://docs.kernel.org/admin-guide/cputopology.html)
- [pahole(1) manual page](https://man.archlinux.org/man/pahole.1.en)
- [Rust std::mem::offset_of](https://doc.rust-lang.org/std/mem/macro.offset_of.html)
- [Rust reference: type layout and repr(align)](https://doc.rust-lang.org/reference/type-layout.html)
- [Linux include/linux/percpu_counter.h](https://github.com/torvalds/linux/blob/master/include/linux/percpu_counter.h)
- [Linux lib/percpu_counter.c](https://github.com/torvalds/linux/blob/master/lib/percpu_counter.c)
- [Berger et al.: Hoard, a scalable memory allocator (ASPLOS 2000)](https://people.cs.umass.edu/~emery/pubs/berger-asplos2000.pdf)
- [Linux tools/perf/builtin-c2c.c](https://github.com/torvalds/linux/blob/master/tools/perf/builtin-c2c.c)
