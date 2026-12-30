# Thread caches and magazines

Why a locked allocator stops scaling, how magazines and a depot bound shared traffic at 1/M, how SLUB sheaves and rseq per-CPU caches use the idea today, what private heaps can break, and a C lab.

Concurrency and memory · Advanced · 9 lessons · about 130 minutes · https://devdump.katkode.com/courses/thread-caches-magazines

Why it matters: Thread caches avoid the lock on a shared slab allocator.

Prerequisites: [Slab, bump/arena and buddy allocators](https://devdump.katkode.com/courses/slab-bump-buddy-allocators.md), [Mutexes, spinlocks and futexes: how locks really wait](https://devdump.katkode.com/courses/mutex-spinlock-futex.md)

## What you will learn

- Explain why a single allocator lock caps throughput at 1/c and how per-CPU magazines remove it from the common path
- Trace the magazine algorithm (loaded, previous, depot, slab layer) for a given sequence of allocs and frees
- Prove why keeping a previous magazine bounds depot traffic at 1/M and compute depot trips for a workload
- Compute the idle memory a cache layer can hold and explain how Bonwick, TCMalloc and SLUB size and reclaim it
- Map SLUB sheaves and barns onto magazines and the depot, and trace a sheaf exchange
- Explain how the kernel restarts an rseq critical section, apply the commit rule, and size caches by concurrency ID
- Explain allocator blowup and active and passive false sharing, and how Hoard and magazines bound them
- Build a per-thread magazine cache in C and measure its scaling against a locked pool

## Lesson 1: One lock, many cores: why a shared slab cache stops scaling

From the slab allocator course you know the shape of an object cache: slabs of equal-size chunks, a freelist of free objects, and `kmem_cache_alloc` / `kmem_cache_free` that just move an object on or off that list. Once a cache is warm those calls are only a handful of instructions.

The catch is the word *a*. There is one freelist per cache, so there is one lock per cache. Jeff Bonwick, who designed the slab allocator, and Jonathan Adams put it bluntly in their 2001 USENIX paper, *Magazines and Vmem: Extending the Slab Allocator to Many CPUs and Arbitrary Resources*: to allocate an object the allocator must take the lock that protects the cache's slab list, which serializes all allocations.

Serializing a 20-instruction operation (give or take) sounds harmless. It is not, for two reasons you met in the mutex course:

- **Queueing.** While one CPU holds the lock, every other CPU that wants an object waits. The lock turns N cores into a single-file line.
- **Cache line traffic.** The lock word and the freelist head are written by every CPU, so the cache lines holding them bounce between cores on every call, and each handoff costs far more than the work done under the lock.

**Animation: Three threads, one allocator lock vs local caches**
1. Simplified model: each thread does 100 ns of its own work, then a 100 ns malloc that must hold the cache lock. All three reach malloc at 100 ns, but only Thread 0 gets the lock.
2. The lock is FIFO here, so threads 1 and 2 take turns behind Thread 0. Thread 2 waits 200 ns for a 100 ns operation.
3. After two rounds each, the shared-lock run ends at 700 ns. The waiting (red) grows with every thread you add, while the useful work per thread stays the same.
4. Same work, but each thread allocates from its own local stash with no shared lock. Everyone finishes at 400 ns. (Simplified: the local path is also cheaper in reality, which only widens the gap.)

A tiny model makes the ceiling explicit. Let each operation spend $a$ ns outside the lock and $c$ ns holding it. With $N$ threads there are two limits. If nobody ever waited, one thread would finish an operation every $a + c$ ns, so $N$ threads would finish $N/(a+c)$ operations per ns. But the lock is held for $c$ ns per operation and admits one holder at a time, so at most $1/c$ operations per ns can pass through it, however large $N$ gets. Throughput $X(N)$ is the smaller of the two:

$$
X(N) = \min\left(\frac{N}{a+c},\ \frac{1}{c}\right)
$$
*The smaller of N over (a plus c) and 1 over c, in operations per ns. With a = 300 ns and c = 100 ns the terms meet where N over 400 equals 1 over 100, at N = 4: a ceiling of 10 M ops/s. Contention collapse, where each handoff slows as more threads fight for the lock, makes reality worse.*

**Animation: Throughput ceiling of a single allocator lock**
1. With a = 300 and c = 100 the shared lock caps throughput at 10 M/s from 4 threads on. Private state keeps rising linearly.
2. Shrinking the critical section to 40 ns raises the ceiling to 25 M/s, but it is still a ceiling. Only removing the shared lock from the common path removes it.

Bonwick and Adams measured exactly this on a 333 MHz 16-CPU Sun Starfire (the Sun Enterprise 10000, a large shared-memory multiprocessor server). The original slab allocator took 743 ns per alloc/free pair on one CPU. As threads were added its total throughput did not just flatten, it *fell*, due to what they called increasingly pathological lock contention.

**Animation: Starfire microbenchmark (derived from the paper)**
1. Single-CPU throughput from the reported latencies: 1/743 ns = 1.35 M pairs/s for the original slab allocator.
2. With 16 threads the paper reports magazines at 340 times the original allocator. Working back from the magazine figure gives about 0.13 M pairs/s: ten times worse than one CPU.
3. The magazine layer: 356 ns per pair on one CPU (2.81 M/s), and the same 356 ns per CPU at 16 threads, so 16 x 2.81 = 44.9 M pairs/s. Perfect linear scaling.

Why not simply give each CPU its own freelist of objects? Because allocations and frees are not balanced per CPU. A network driver may allocate packet buffers on one CPU and free them on another. The freeing CPU's list grows without bound while the allocating CPU's list is always empty, so it falls through to the locked slab layer on every call. A per-CPU cache needs a cheap, batched way to move objects between CPUs. That is what magazines and the depot provide.

> **key:** A shared lock caps allocator throughput at $1/c$ no matter how many cores you add. The fix is not a faster lock but keeping the common path on state that only one CPU (or thread) touches, and going to shared state rarely and in batches.

**Quiz:** A service spends 50 ns per malloc inside a global allocator lock. Ignoring everything else, what is the most mallocs per second the whole machine can do through that lock?
A. 20 million per second, regardless of core count
B. 20 million per second per core
C. It depends only on how fast each core runs application code
D. Unlimited, since a mutex costs nothing when uncontended

*Answer:* A. 20 million per second, regardless of core count. One holder at a time, 50 ns each: $1/(50 \text{ ns}) = 2 \times 10^7$ per second for the whole machine. More cores add waiters, not throughput.

**Quiz:** Why did the original slab allocator get *slower* in total when going from 1 to 16 threads, rather than just staying flat?
A. Each thread ran its constructors twice
B. Contention made each lock handoff more expensive (cache line transfers, waiting, wakeups), so the serialized work itself took longer
C. The Starfire had only one memory controller
D. The slab layer disabled interrupts

*Answer:* B. Contention made each lock handoff more expensive (cache line transfers, waiting, wakeups), so the serialized work itself took longer. A flat ceiling assumes the critical section costs the same under load. Under contention the lock and freelist lines move between CPUs on every acquisition and waiters spin or sleep, so each serialized operation gets slower. The paper calls this increasingly pathological lock contention.

## Lesson 2: The magazine: a per-CPU stack of object pointers

Bonwick and Adams' answer is named by analogy with automatic weapons. A **magazine** is an array of M pointers to free objects, plus a count of how many slots hold a valid pointer. Each valid pointer is a **round**. Each CPU has its own loaded magazine, so it can serve up to M allocations before it needs to reload.

The magazine is used as a stack. Allocation pops the top round, free pushes onto the top:

```
obj = magazine[--rounds];   /* allocate: pop  */
magazine[rounds++] = obj;   /* free: push     */
```
*The two operations from section 3.1 of the paper. No shared data is touched.*

**Animation: One CPU's loaded magazine, M = 4**
1. The loaded magazine holds 3 rounds: pointers to free objects A, B, C. rounds = 3, so the next pop reads slot 2.
2. malloc pops C and returns it. rounds = 2. Nothing outside this CPU's own structure was read or written.
3. free(D) pushes D into slot 2. rounds = 3.
4. free(C) pushes C. The magazine is now full (rounds = M = 4). The next free cannot be served locally.
5. LIFO means the next malloc gets C back, the object freed most recently. Its cache lines are likely still in this CPU's cache, a bonus the paper points out.

Why an array of pointers instead of linking free objects together through their own memory, as a classic freelist does? The paper gives two reasons. First, writing a link into a free object would overwrite its **constructed state**: slab caches hand out objects whose locks and invariant fields are already initialized. (The original slab allocator got around this by spending one extra word per constructed buffer on the link, as the slab allocator course showed. A magazine needs no word inside the object at all, and once construction moves up into the magazine layer (lesson 4) the slab layer holds only raw buffers.) Second, the same allocator manages resources that are not writable memory at all (such as integer ID ranges), so it cannot assume it may store anything inside an object.

When the loaded magazine is empty on alloc or full on free, the CPU must reload. Falling straight through to the slab layer would put a long run of allocations back on the global lock. So each cache keeps a **depot**: a global stockpile of full magazines and empty magazines, protected by its own lock. A CPU trades an empty magazine for a full one (or the reverse) in a single depot visit. The per-CPU part is the **CPU layer**; the CPU layer plus the depot is the **magazine layer**.

**Animation: Layers of one object cache**
1. Each CPU owns its magazines. Allocs and frees that hit them touch no shared state at all.
2. The depot holds whole magazines, not single objects. Its lock is taken once per M objects at most, not once per object.
3. CPU 0 mostly allocates: it hands back an empty magazine and loads a full one. CPU 1 mostly frees: it hands back a full one and loads an empty. Objects flow between CPUs M at a time.
4. Only when the depot has no full magazine does an alloc go to the slab layer, for one object, constructing it on the way up. Only when no empty magazine can be allocated does a free go back down.

Each CPU's magazines are still protected by a lock, but a **per-CPU lock** that is almost never contended. The paper chose this over disabling interrupts because some operations (like resizing magazines) must reach into every CPU's state, because disabling interrupts hurts dispatch latency in a real-time kernel, and because on most processors an uncontended lock was cheaper than changing the interrupt level. **Dispatch latency** is the delay between a high-priority thread becoming ready and actually running. Changing the interrupt level means raising the processor's interrupt priority to hold interrupts off, then lowering it again.

One more detail matters for speed: **false sharing**. Hardware moves memory between cores in whole cache lines (64 bytes on most current processors, 128 on some ARM chips). If two CPUs write two different variables that happen to sit in the same line, the line still bounces between them on every write, exactly as if they shared one variable. So each CPU's structure is padded to fill its own line. The whole hot path is this short:

**Animation: kmem_cache_alloc hot path (Figure 3.1c)**
1. Index the cache's per-CPU array with this CPU's id. Each element is padded to its own cache line, so CPUs never false-share it.
2. Take this CPU's lock. Nobody else wants it, so it is acquired without waiting and its cache line is already local.
3. Rounds available: pop one. Decrement the count, then read that slot.
4. Release and return. The common case never touches the depot or slab locks.

> **warn:** Per-CPU does not automatically mean scalable. The paper found that padding and aligning each CPU's structure to its own cache line was critical for linear scaling. Without it, the per-CPU counters of neighbouring CPUs share a line and you are back to cache line ping-pong through false sharing.

**Quiz:** Why does a magazine store an array of pointers instead of threading a linked list through the free objects themselves?
A. Arrays are always faster to traverse than linked lists
B. Writing a link into a free object would destroy its constructed state, and some managed resources are not writable memory
C. Linked lists cannot be used as stacks
D. The depot needs to sort the objects by address

*Answer:* B. Writing a link into a free object would destroy its constructed state, and some managed resources are not writable memory. Object caches keep free objects in their constructed state (locks initialized, fields set). A freelist link would clobber part of the object. And the slab and magazine code also manage non-memory resources, where there is nowhere to store a link.

**Quiz:** CPU 2 only frees packet buffers; CPU 5 only allocates them. With magazines and a depot, how do buffers get from CPU 2 to CPU 5?
A. Each buffer goes back to the slab layer, then CPU 5 takes it from there
B. CPU 5 steals single objects from CPU 2's magazine under CPU 2's lock
C. CPU 2 returns full magazines to the depot and CPU 5 loads them, moving M buffers per depot visit
D. They cannot: each CPU's objects are private forever

*Answer:* C. CPU 2 returns full magazines to the depot and CPU 5 loads them, moving M buffers per depot visit. Whole magazines are the unit of exchange. The freeing CPU fills magazines and swaps them for empties at the depot; the allocating CPU swaps empties for those full ones. The depot lock is taken about once per M objects on each side.

## Lesson 3: Thrashing at the boundary, and why two magazines bound it at 1/M

With one loaded magazine of M rounds, you might expect at most one depot visit per M operations: after a reload you have M rounds (or M free slots) to spend. That intuition is wrong for an unlucky but realistic pattern.

**Predict:** Take M = 4 and a single loaded magazine holding exactly 1 round. The workload loops forever: alloc, alloc, free, free. What fraction of these operations visit the globally locked depot?

*Answer:* **Half of them, for any M.** The first alloc takes the last round, leaving the magazine empty. The second alloc must swap at the depot for a full magazine and takes one round (M minus 1 left). The first free fills it back to M. The second free finds it full and must swap at the depot for an empty one. Now it holds 1 round again and the cycle repeats: 2 depot trips per 4 operations. The paper calls this **thrashing at a magazine boundary**, and making M bigger does not help.

The fix is one more slot per CPU: keep the **previously loaded magazine** too. The full rules (Figure 3.1b of the paper) are almost symmetric:

1. If the loaded magazine can serve the request (not empty for alloc, not full for free), do it.
2. Else, if the previous magazine can (full for alloc, empty for free), swap loaded and previous and retry.
3. Else go to the depot: return previous to the depot, move loaded to previous, load a full (alloc) or empty (free) magazine, retry.
4. If the depot has none: an alloc takes one object from the slab layer and constructs it; a free allocates a new empty magazine, or, failing that, destructs the object and returns it to the slab layer.

**Animation: Loaded + previous, M = 4, loop of alloc, alloc, free, free**
1. Start at the boundary: loaded holds 1 round (A), previous is empty.
2. alloc returns A. Loaded is now empty; previous is empty too.
3. alloc: neither magazine has a round, so go to the depot once. Previous (empty) goes back, the empty loaded becomes previous, a full magazine P Q R S is loaded and S is popped.
4. free(A) pushes A. Loaded is full.
5. free(S): loaded is full but previous is empty, so just swap them. S goes into the now-loaded empty magazine. No depot trip.
6. alloc pops S. Loaded is empty again, previous is full.
7. alloc: previous is full, so swap and pop A. We are back to the state right after the depot trip (third scene). The loop now runs forever with zero depot trips.

Why does this bound the worst case? The paper's key observation: you only ever go to the depot to replace an empty with a full or a full with an empty. So right after any depot trip the CPU holds one full and one empty magazine (in some order). From there it can do at least M allocations (drain the full one) or at least M frees (fill the empty one) before needing the depot again. Every depot trip therefore buys at least M local operations. Call a request the CPU layer cannot serve from its two magazines a **miss**; the **miss rate** is misses divided by all allocs and frees. One miss per at least M operations means:

$$
\text{CPU-layer miss rate} \;\le\; \frac{1}{M}\quad\text{for any sequence of allocs and frees}
$$
*The fraction of allocs and frees that miss the CPU layer and go to the depot is at most 1 over M: one depot trip per M transactions in the worst case. Balanced alloc/free pairs do much better than this bound.*

**Animation: Simulated depot trips per operation (4,000 ops)**
1. One loaded magazine, M = 4, starting with 1 round. Pairs never cross the boundary, but the 2-and-2 loop thrashes at 50%. Long runs pay 1/M = 25%.
2. Loaded plus previous, same M = 4. The 2-and-2 loop costs one depot trip in 4,000 ops (0.03%). Long runs still pay 1/M: 24.9%, the bound is tight for them.
3. Loaded plus previous with M = 8. Only the long-run pattern, which really does consume M objects per depot visit, is affected: it halves to 12.4%.

The numbers above come from a direct simulation of the Figure 3.1b rules (a script, not measurements). They show the two separate effects: the previous magazine removes boundary thrashing entirely, and M sets the price of genuinely one-sided runs, where an allocating CPU has to fetch a new batch every M objects no matter what.

> **key:** Two magazines per CPU, one loaded and one previous, guarantee that after every depot trip the CPU holds one full and one empty magazine. That alone bounds depot traffic at 1/M for any workload. Without the previous magazine, an alloc-alloc-free-free loop can send half of all calls to the depot.

**Quiz:** A CPU with loaded-plus-previous magazines (M = 10) runs a burst of 1,000 allocations with no frees, starting with a full loaded magazine and an empty previous one. About how many depot visits does it make?
A. About 1, the previous magazine absorbs the rest
B. About 100
C. About 500
D. About 1,000

*Answer:* B. About 100. One-sided runs are exactly the case the 1/M bound describes. Each depot trip delivers one full magazine of 10 rounds, so 1,000 allocations need roughly 1,000 / 10 = 100 trips (the first 10 come from the magazine already loaded).

**Quiz:** A colleague proposes a single-magazine design with M = 64 instead of two magazines with M = 32, arguing it uses the same memory and has a lower 1/M. What is wrong with that?
A. Nothing, a bigger M always lowers depot traffic
B. Magazine size must be a power of two smaller than 64
C. A single magazine can still thrash at its boundary: an alloc-alloc-free-free loop hits the depot on half the calls whatever M is
D. Two magazines double the number of locks taken per alloc

*Answer:* C. A single magazine can still thrash at its boundary: an alloc-alloc-free-free loop hits the depot on half the calls whatever M is. The 1/M argument only holds when a depot trip leaves you with one full and one empty magazine. With one magazine, a loop straddling the empty/full boundary pays a depot trip every second operation, independent of M.

## Lesson 4: Sizing M, filling the depot, and the memory you pay

A magazine layer has to start empty and come to life, choose M, and avoid hoarding memory. The paper handles each with a small rule.

**Populating.** Full magazines are never allocated explicitly. Frees create empty magazines when the depot has none, and full magazines emerge as frees fill them. An alloc that finds no full magazine just takes a single object from the slab layer. (Allocating full magazines on the alloc path would recurse forever the first time the cache that holds magazines themselves needed a magazine.)

**Construction moves up a layer.** The original slab allocator ran constructors when it created a slab. The paper's extreme example: an 8-byte object whose constructor attaches a 1 KB buffer. With 8 KB pages one slab holds about 1,000 such objects (8192 / 8 = 1,024), so constructing the whole slab pins about 1 MB even if only a few objects are ever used. With magazines, the slab layer keeps raw buffers; a buffer is constructed when it moves up into the magazine layer and destructed when it moves back down.

**Choosing M dynamically.** Bigger M means fewer depot trips but more idle objects. Instead of a magic constant, each cache starts with a small M and watches its depot lock. It acquires the depot lock with a non-blocking *trylock* first; if that fails, it takes the lock normally and bumps a contention counter. When the contention rate crosses a fixed threshold, the cache increases M, up to an enforced maximum. The paper reports this settles after several minutes of load, at depot lock contention of less than once per second, on machines from desktops to 64-CPU Starfires.

**Animation: Depot contention grows the magazine size**
1. CPU 3's magazines are exhausted, so it visits the depot. It first tries the lock without blocking.
2. Under heavier load the trylock fails: another CPU is in the depot. CPU 3 falls back to the blocking lock and records one contention event.
3. When the contention rate passes the threshold, the cache raises M (never above its maximum). Bigger magazines mean each CPU returns to the depot less often.

**The memory bill.** Every round in a magazine is a free object that nobody else can use. Each CPU can hold two magazines, so in the worst case the CPU layer of one cache pins $2 \cdot M \cdot N_{cpu}$ objects, where $N_{cpu}$ is the number of CPUs: two full magazines of M rounds on each of them, before counting whatever sits in the depot. For 64 CPUs, M = 15 and 512-byte objects that is 64 x 2 x 15 x 512 bytes = 960 KiB for a single cache. A kernel has hundreds of caches, so this is why M should be as small as scalability allows.

**Animation: Worst-case idle memory in one cache's CPU layer**
1. 64 CPUs, 512-byte objects: the worst case grows linearly in M, 960 KiB at M = 15. This upper bound assumes every CPU sits on two full magazines.
2. On 16 CPUs the same M costs a quarter as much (240 KiB at M = 15). Idle memory scales with the number of caches, CPUs and M together.

**Reclaiming via the depot working set.** In steady state, allocs and frees roughly balance, so the depot's full-magazine count wanders within a band. The paper treats the size of that band as a **working set**, a term from Peter Denning's 1968 model of program memory, where a program's working set is the pages it actually touched during the most recent time window. Here it means the number of full magazines the cache actually cycled through during the period; the rest sat untouched. Its example: if the full list varies between 37 and 47 magazines over a period, the working set is 10 magazines and the other 37 can be reclaimed. The kernel depot tracks this continuously but frees the excess only when memory runs low; the user-level port, libumem, returns excess to the slab layer whenever it visits the depot, because userland has no memory pressure signal.

> **warn:** A per-CPU or per-thread cache is a deliberate trade of memory for scalability. Idle rounds look like a leak in heap profiles and in RSS (resident set size, the physical memory a process currently holds), and they multiply by the number of CPUs (or threads) and caches. Every production design pairs its caches with a sizing policy and a way to give memory back.

**Sizing today.** Bonwick and Adams grow M when the depot lock is contended. Modern caches chase the same goal, few trips to shared state and little idle memory, but watch other signals. TCMalloc, Google's malloc (lesson 6 covers it), can keep one cache per CPU. In that per-CPU mode each size class has a *static* maximum capacity, fixed at start-up by where its pointer array ends and the next class's begins, and a smaller *dynamic* capacity that moves at run time. When a class runs out of objects and fetches a batch from the middle-end (its shared layer behind the caches, in the depot's role), it may also raise its capacity. Growth stops when the CPU's cache could exceed its byte limit or the class reaches its static maximum; below that maximum, a class can **steal** capacity from another size class on the same CPU. Capacity also grows when a class keeps alternating between underflows and overflows, and shrinks when it has not grown for a while.

The per-CPU byte limit is `kMaxCpuCacheSize`, 1.5 MiB in the default build (`tcmalloc/common.h`). It caps what *could* be cached; the design doc expects about half of it to be in use on average. Two background actions handle imbalance and idleness. A periodic shuffle picks the CPUs with the most misses in the last interval and moves capacity to them from CPUs with fewer than 0.8 times as many underflows and overflows as the CPU receiving it. And caches whose used bytes and miss counts did not change over an interval are drained; `MallocExtension::ReleaseCpuMemory` drains a chosen CPU on request.

Per-thread mode uses a simpler rule: a free list's maximum length grows when it has to fetch from the middle-end and shrinks when the thread caches too many objects. jemalloc's tcache runs incremental garbage collection triggered by allocation activity, so a thread that stops allocating keeps its cache until it calls `thread.tcache.flush` or exits.

How much does sizing matter at scale? Zhou and colleagues at Google characterized TCMalloc across their fleet ([ASPLOS 2024](https://research.google/pubs/characterizing-a-memory-allocator-at-warehouse-scale/)) and redesigned each level of its cache hierarchy, including *usage-based* dynamic sizing of the caches. Together with their other changes (topology-aware placement, better packing), fleet-wide A/B experiments showed 1.4 percent more throughput and 3.4 percent less RAM. That total covers several changes, so it is not the gain of cache sizing alone. The later jemalloc-mimalloc-tcmalloc course shows how these caches sit inside each allocator.

**Quiz:** Why are full magazines only ever created as a side effect of frees, never allocated directly on the alloc path?
A. Allocating a full magazine needs M objects, which would mean M slab-layer trips, and for the magazine cache itself it would recurse forever
B. Full magazines are larger than empty ones
C. The depot lock forbids allocation
D. Frees are rarer than allocs

*Answer:* A. Allocating a full magazine needs M objects, which would mean M slab-layer trips, and for the magazine cache itself it would recurse forever. Allocating empty magazines on the free path is cheap and safe. Pre-filling a magazine on the alloc path would need many objects at once, and since magazines are themselves allocated from an object cache, the first magazine allocation would need a magazine: infinite recursion. The paper notes this explicitly.

**Quiz:** Over the last interval a cache's depot held between 120 and 128 full magazines. Using the paper's working-set rule, how many could be reclaimed if memory runs low?
A. 8
B. 120
C. 128
D. 0, magazines are never reclaimed

*Answer:* B. 120. The working set is the variation, 128 minus 120 = 8 magazines. The 120 magazines that were never touched during the interval are eligible for reclaiming, just as in the paper's 37 to 47 example where 37 are reclaimable.

**Quiz:** On CPU 7, TCMalloc's cache for one small size class keeps underflowing. The CPU's total capacity already sits at the 1.5 MiB limit, and the class is below its static maximum. What can TCMalloc do to give that class more room?
A. Let the CPU's cache grow past 1.5 MiB until misses stop
B. Double M for the whole cache, as Bonwick's rule does on depot contention
C. Take objects directly out of CPU 8's array on the fast path
D. Steal capacity from another size class on the same CPU, which keeps the CPU's total under the limit

*Answer:* D. Steal capacity from another size class on the same CPU, which keeps the CPU's total under the limit. Growth is bounded twice: by the per-CPU byte limit and by the class's static maximum. Below its static maximum, a class may steal capacity from another class on the same CPU, so the total stays at or under the limit. Moving capacity between CPUs happens in the periodic shuffle, never by touching another CPU's array on the fast path.

## Lesson 5: Magazines in today's kernel: SLUB's per-CPU slabs, then sheaves

The slab allocator course left Linux with one slab allocator, **SLUB**, "the unqueued slab allocator". *Unqueued* meant no magazines. Until Linux 7.0, each CPU allocated straight from its own **current slab**, one slab it had taken for itself, by popping that slab's free list.

Two decades after Bonwick and Adams, the kernel put magazines back. This lesson shows what the old design cost, and how closely the new one follows lessons 2 to 4.

**The old fast path** (before Linux 7.0; quoted here from 6.17) was lockless but still had sharp edges. Each CPU's `struct kmem_cache_cpu` held a `freelist` pointer and a `tid`, a transaction id that changes on every operation. Allocation read both, then replaced them together with one double-width compare-and-exchange, `this_cpu_try_cmpxchg_freelist` (16 bytes on a 64-bit machine): the free list now starts at the next object and the tid moves on. If the thread was preempted or moved to another CPU in between, the tid no longer matches, the exchange fails and the operation retries.

Free was fast only when the object belonged to this CPU's current slab. Any other free went to the slow path: a compare-and-exchange on that slab's own free list and counters, a cache line other CPUs also write, and it could take the node's `list_lock` (the lock on its list of partial slabs) when the slab went from full to partial or became empty. A producer CPU and a consumer CPU, lesson 1's packet buffers, pay this on every free.

**Sheaves.** Vlastimil Babka, the slab maintainer, added them in Linux 6.18. A **sheaf** (`struct slab_sheaf`) is an array of object pointers, `objects[]`, and a count, `size`. Each CPU has a `main` sheaf and a `spare` sheaf, and on each NUMA node (a group of CPUs with their own local memory) the cache has a **barn** (`struct node_barn`): a list of full sheaves and a list of empty sheaves behind a spinlock.

In 6.18 a cache opted in by setting `sheaf_capacity` in the `kmem_cache_args` it passes to `kmem_cache_create()`; the patch that converted the maple tree (the kernel's tree of a process's memory mappings) set 32. Linux 7.0 replaced the per-CPU slabs with sheaves. In current mainline source nearly every cache gets them; the exceptions are bootstrap caches, debug caches, caches that kmemleak (the kernel's leak detector) must not track (SLAB_NOLEAKTRACE) and the tiny build configuration.

The mapping to the 2001 paper is almost one to one:

- sheaf = magazine, `size` = rounds, `sheaf_capacity` = M
- `main` = loaded, `spare` = previous
- barn = depot, but each cache has one per NUMA node instead of a single one
- slabs and their partial lists = the slab layer

The free rules from `free_to_pcs` and `__pcs_replace_full_main`:

1. Main not full: store the pointer, `size++`.
2. Main full, spare has room: swap them.
3. Both full: give main to the barn in exchange for an empty sheaf.
4. Barn already holds 10 full sheaves: flush the spare's objects back to their slabs and reuse it as the empty one. Barn has no empty sheaf: allocate a new one.

Allocation mirrors this: main empty and spare non-empty, swap; else trade main for a full sheaf from the barn; barn has none, fill an empty sheaf from the slabs in one batch (`refill_sheaf`).

**Animation: SLUB with sheaves: per-CPU arrays, a barn per node**
1. Each CPU allocates from and frees to its own two sheaves. The guard is local_trylock, which on a non-realtime kernel disables preemption and sets a per-CPU flag: no atomic instruction, no shared cache line.
2. CPU 1 mostly frees, so it hands full sheaves to the cache's barn on its node and takes empty ones. CPU 0 mostly allocates and takes those full sheaves: whole arrays move between CPUs under one spinlock.
3. Below the barn: an allocation with no full sheaf available fills a whole sheaf from the slabs in one batch. A free that finds 10 full sheaves already in the barn flushes a sheaf's objects back to their slabs.
4. An object from another node's memory is normally not cached in a local sheaf. It is freed straight to its own slab, so local sheaves hold local memory and allocations on this node stay fast.

**Animation: A CPU that only frees (capacity 4, simplified)**
1. Simplified: capacity 4 (real defaults are 4 to 60). Four frees are four array stores into main. No lock is taken and no other CPU's memory is touched.
2. The fifth free finds main full and spare empty: swap them and store into the new main. This is lesson 3's previous magazine at work, still with no shared state.
3. Three more frees fill the new main, and the next finds both sheaves full. Only now does CPU 2 take the barn's spinlock, trading its full main for an empty sheaf.
4. Much later the barn already holds MAX_FULL_SHEAVES = 10 full sheaves and refuses another. SLUB flushes the full spare's objects back to their slabs and reuses it as the empty sheaf.
5. The flushed sheaf becomes main and the full one becomes spare: again one full and one empty, so lesson 3's argument still bounds barn trips at one per capacity frees.

Where the kernel departs from Bonwick:

- **Guard.** A per-CPU `local_trylock` rather than a per-CPU mutex. If other code on the same CPU, such as an interrupt handler, tries to take it while it is held, the trylock fails and that call takes the slower path instead of deadlocking.
- **NUMA.** One barn per node in each cache, and remote-node objects bypass the sheaves (`can_free_to_pcs`).
- **Refill.** Bonwick never builds a full magazine on the allocation path, because the magazine cache would recurse. SLUB does fill whole sheaves from slabs, and avoids the recursion by giving bootstrap caches no sheaves (`SLAB_NO_SHEAVES`).
- **Reclaim.** A fixed cap of 10 full and 10 empty sheaves per barn instead of a working-set estimate.
- **RCU.** A third per-CPU sheaf, `rcu_free`, batches `kfree_rcu()` frees. RCU lets readers run without locks, so such an object may be freed only after a grace period, once every reader that could still see it has finished (the optional memory-reclamation course covers RCU). A full sheaf waits for one grace period as a whole, then goes back to the barn if there is room.

**How big is a sheaf?** `calculate_sheaf_capacity` starts from 4 pointers for objects of a page or more, 12 from 1 KiB, 26 from 256 bytes and 60 below that, then rounds up so the sheaf exactly fills a kmalloc size. On 64-bit the sheaf header is 32 bytes, so 60 pointers make exactly 512 bytes and stay 60, while 26 pointers make 240 bytes, which rounds up to the 256-byte kmalloc size and holds 28.

Lesson 4's bill applies unchanged. A cache of 128-byte objects on 64 CPUs can hold 2 x 60 x 64 = 7,680 idle objects in its sheaves, 960 KiB, plus up to 10 full sheaves (600 objects, 75 KiB) in the cache's barn on each node.

The same idea runs one layer down. The buddy allocator keeps per-CPU page lists (`struct per_cpu_pages`) with a `count`, a `high` watermark at which pages go back, and a `batch` size for moving pages to and from the buddy lists in chunks.

> **key:** Linux's slab allocator re-adopted the magazine design rule for rule: two pointer arrays per CPU, a shared store of full and empty arrays, and whole arrays exchanged under a lock. What changed is the setting: a barn per cache on each NUMA node, a preemption-only guard, fixed caps instead of working-set reclaim.

**Quiz:** On CPU 4, both sheaves of a cache are empty and the node's barn has no full sheaf. A `kmem_cache_alloc` for that cache arrives. What does current SLUB do?
A. Returns NULL, because sheaves can only be refilled from the barn
B. Takes a full sheaf from CPU 5, which shares the node
C. Takes an empty sheaf, fills it from the node's slabs in one batch, installs it and pops an object
D. Takes exactly one object from the slab layer, as Bonwick's rule says

*Answer:* C. Takes an empty sheaf, fills it from the node's slabs in one batch, installs it and pops an object. When the barn cannot supply a full sheaf, `__pcs_replace_empty_main` takes an empty sheaf (the spare, one from the barn, or a newly allocated one), calls `refill_sheaf` to fill it from slabs, and installs it. Bonwick's allocator would take a single object here; SLUB refills a batch and avoids the recursion problem by giving bootstrap caches no sheaves.

**Quiz:** A CPU has been freeing for a while: main is full, spare is full and its barn already holds 10 full sheaves. What happens on the next free?
A. SLUB flushes the spare's objects back to their slabs, reuses that sheaf as an empty one and stores the object
B. The free waits until another CPU takes a full sheaf from the barn
C. The barn accepts an eleventh full sheaf
D. The object is dropped onto the main sheaf, past its capacity

*Answer:* A. SLUB flushes the spare's objects back to their slabs, reuses that sheaf as an empty one and stores the object. The barn caps full sheaves at `MAX_FULL_SHEAVES` (10), so the exchange returns -E2BIG. SLUB then flushes the full spare to the slabs (`sheaf_flush_unused`) and installs it as the empty main, with the old main becoming spare. Bonwick's version of this step is the working-set reclaim of lesson 4.

## Lesson 6: User space today: per-thread caches and per-CPU caches

The magazine idea spread into user-space malloc, where there is a twist: a user program can ask which CPU it is on, but the answer may be stale by the next instruction, and it cannot disable preemption. When Bonwick and Adams ported magazines to user level (libumem), they noted there was no cheap CPU ID in the thread library, and their prototype simply hashed on the thread ID. Modern allocators pick one of two answers:

- **Per-thread caches**: one cache per thread, reached through thread-local storage (variables of which every thread has its own private copy). No CPU ID needed and no lock on the hot path, since only that thread touches it.
- **Per-CPU caches**: one cache per logical CPU (each hardware thread the operating system can schedule on, so a core with two hyperthreads counts as two), made safe without locks or atomics by Linux **restartable sequences** (rseq).

Per-thread caches are everywhere:

- **TCMalloc** (Thread-Caching Malloc) started with per-thread caches: one singly linked free list per size class, refilled from and drained to a shared **middle-end**. TCMalloc's design splits the allocator in three: a *front-end* of small private caches that serve most calls, a shared *middle-end* that refills and drains those caches in batches, and a *back-end* that gets whole pages from the operating system. The middle-end plays the depot's role.
- **jemalloc** has a *tcache* per thread, enabled by default, caching size classes up to `opt.tcache_max` (32 KiB by default per its manual). Its manual states the trade plainly: no synchronization for most allocations, at the cost of increased memory use.
- **glibc malloc** has a per-thread *tcache*: an array of small *bins* (a bin is a list of free chunks of one size), each a singly linked list capped at a small count (tunable as `glibc.malloc.tcache_count`).

TCMalloc's documentation explains why it moved on: per-thread caches give a memory footprint that scales with the number of threads, and modern applications can have large thread counts. You either hold a lot of memory in aggregate or give each thread a minuscule cache. In per-CPU mode the number of caches is bounded by the number of logical CPUs, however many threads exist.

**Animation: How many caches can hold idle memory (simplified)**
1. Simplified: every cache may fill to TCMalloc's default per-CPU limit of 1.5 MiB. Per-thread caches grow with thread count; per-CPU caches stop at 64 CPUs (96 MiB). Real allocators also cap the total, which instead shrinks each thread's cache.
2. On a 192-CPU host the per-CPU bound is 192 x 1.5 MiB = 288 MiB. TCMalloc also reserves a 256 KiB slab per CPU for headers and pointer arrays: metadata, separate from the 1.5 MiB limit on cached objects.

TCMalloc's per-CPU cache is a magazine in spirit. Each CPU has a slab of memory with a header per size class (a `current` and an `end` offset) and an array of object pointers. Allocation reads the pointer at `current - 1` and decrements `current`; free stores at `current` and increments it. Underflow refills a *batch* of objects from the middle-end, and overflow returns a batch, like a depot trade. The middle-end's **transfer cache** (one per size class, behind a spinlock) is an array of pointers whose stated purpose is to let memory flow quickly from a CPU that frees to a CPU that allocates, which is the depot's job.

The hard part is safety without a lock. A thread can be preempted in the middle of a pop, and another thread can then run on the same CPU and pop too. Linux **restartable sequences** (rseq) solve this: a short block of instructions that ends in one committing store, which the kernel restarts from an abort handler if the thread is preempted, migrated or signalled while inside it. The next lesson takes rseq apart: how a thread tells the kernel where its sequence is, the commit rule, how another CPU's cache can be changed safely, and why concurrency IDs shrink the number of caches.

> **tip:** Per-thread caches need no CPU ID and work on any OS, but cost memory per thread and strand objects in threads that sleep or block (TCMalloc does return a thread's cache to the middle-end when the thread exits). Per-CPU caches bound the number of caches by CPU count but need kernel support (rseq) and careful assembly. Both keep a magazine-like batch exchange with shared state behind them.

> **key:** Every modern malloc fast path is the same idea as the 2001 magazine layer: a small, private stack of free objects per thread or CPU, refilled and drained in batches from a locked shared layer, with sizing policies to cap the memory that sits idle.

**Quiz:** An application runs 4,000 threads on a 32-CPU machine, most of them blocked most of the time. Which allocator front-end is the better fit for memory footprint, and why?
A. Per-thread caches, because blocked threads release their caches automatically
B. Per-CPU caches, because the number of caches is bounded by the 32 CPUs rather than the 4,000 threads
C. Neither: a global lock is best when threads are mostly blocked
D. Per-thread caches, because rseq does not work with more threads than CPUs

*Answer:* B. Per-CPU caches, because the number of caches is bounded by the 32 CPUs rather than the 4,000 threads. Per-thread caches keep idle objects in every thread's cache, including the thousands of sleeping ones, or must shrink each cache until it is useless. Per-CPU caches exist only per logical CPU, so at most 32 hold memory, and the running threads share them.

## Lesson 7: Restartable sequences in depth: the ABI, the commit rule and CPU IDs

Take the smallest per-CPU operation there is: add 1 to `counter[cpu]`. A lock or an atomic add makes it safe but pays for synchronization every time. Without either, two threads that share a CPU can interleave: thread A loads 41 and is preempted, thread B stores 42, A resumes and stores 42 too, and one increment is lost.

A **restartable sequence** keeps the plain load, add and store and lets the kernel throw away A's half-done attempt. To do that the kernel must know which thread is inside a sequence, where the sequence starts and ends, and where to send the thread instead.

**Registration.** Each thread shares one `struct rseq` with the kernel, registered with the `rseq` system call (Linux 4.18) together with a 32-bit **signature**. Since glibc 2.35, glibc allocates and registers this area for every thread, and code finds it at the thread pointer (the register that locates the current thread's thread-local storage) plus `__rseq_offset`. Only one registration per thread is allowed, so libraries share glibc's. The kernel keeps these fields current:

- `cpu_id_start` and `cpu_id`: the CPU the thread runs on. `cpu_id_start` always holds a valid CPU number; `cpu_id` may hold an error value such as "registration failed".
- `node_id` (Linux 6.3): the current NUMA node.
- `mm_cid` (Linux 6.3): the thread's concurrency ID, explained below.

The thread writes one field itself: `rseq_cs`, a pointer to a descriptor of the sequence it is entering, or NULL.

**The descriptor.** `struct rseq_cs` is 32 bytes, usually constant data next to the code: `version` and `flags` (both 0), `start_ip` (the first instruction), `post_commit_offset` (the distance from `start_ip` to just past the committing instruction) and `abort_ip` (where to go on abort, which must lie outside the range).

The 4 bytes right before `abort_ip` must hold the registered signature. The kernel checks it before redirecting, so a corrupted `rseq_cs` pointer cannot send the thread to an arbitrary address: an attacker would need executable code that happens to follow those 4 bytes. TCMalloc's notes describe it as a guard against turning a buffer overflow into arbitrary code execution. The glibc manual warns that a missing signature may terminate the process with a segmentation fault.

**The check.** Preemption, migration to another CPU and signal delivery all end on the kernel's return-to-user path, and that is where rseq is enforced. Before the thread resumes, the kernel reads its `rseq_cs`. NULL: nothing to do. Otherwise it loads the descriptor and tests whether the saved instruction pointer lies in `[start_ip, start_ip + post_commit_offset)`. Inside: it clears `rseq_cs` and sets the return address to `abort_ip`. Outside: it only clears `rseq_cs`, since the sequence has finished or not begun.

Either way the thread never resumes in the middle of a sequence after another thread may have run on its CPU.

**Animation: A per-CPU counter increment as a restartable sequence**
1. Thread A reads its CPU number from the rseq area: CPU 3, whose counter holds 41. Nothing is armed yet, so the kernel would not restart anything here.
2. One store arms the sequence: rseq_cs now points at incr_cs, the constant descriptor at the bottom with the range and the abort address.
3. Inside the range. The first check catches a migration between lines 3 and 4, before the sequence was armed. Then A loads 41 into a register.
4. A is preempted at line 8 and thread B, also on CPU 3, increments counter[3] to 42. A's v = 41 is now stale, but A has written nothing.
5. On A's return to user space the kernel finds its instruction pointer inside [start, post_commit): it clears rseq_cs and resumes A at abort, which jumps to retry.
6. Meanwhile A was moved to CPU 5. The retry rereads the CPU number, rearms, reloads and commits with one store. Both increments survive: 42 + 8 = 41 + 7 + 2.

**The commit rule.** Any instruction before the commit may run more than once, so it may only read memory, compute in registers, or write memory that nobody reads until the commit publishes it. The commit is a single store and the last instruction in the range. Anything after it lies outside the range and is never restarted, so it must not be needed to make the commit correct.

TCMalloc's per-CPU pop from lesson 6 is exactly this shape: read `current`, load the pointer at `current - 1`, and commit with one store of `current - 1`.

**Predict:** Thread A on CPU 2 reads `current = 5` and loads the pointer in slot 4. Before its committing store, it is preempted and thread B runs on CPU 2 and pops slot 4. What goes wrong if A simply continues where it stopped, and what does rseq do instead?

*Answer:* If A continued, it would return the slot-4 object that B already returned (a double allocation) and store `current = 4`, a stale value. With rseq the kernel sees A's instruction pointer inside `[start, commit)` and resumes A at its abort handler. A restarts from the top, rereads `current = 4`, pops slot 3 and commits `current = 3`. No lock or atomic instruction was needed, because only threads on CPU 2 ever touch CPU 2's slab and the kernel serializes them.

**Animation: A restartable pop on CPU 2**
1. Thread A enters the pop sequence on CPU 2 and reads the header: current = 5, so the top object is in slot 4.
2. Before A's single committing store, the kernel preempts it and schedules thread B on the same CPU.
3. B performs a full pop: it returns slot 4's object and commits current = 4.
4. When A runs again the kernel sees its instruction pointer was inside the sequence and resumes it at the abort handler, which restarts from the top.
5. A rereads current = 4, takes slot 3 and commits current = 3 with one store. Both threads got distinct objects.

**Quiz:** In TCMalloc's rseq push (free), the code writes the object pointer into the slot and then stores the incremented `current`. Why is it fine if the thread is preempted between those two stores?
A. Preemption is disabled during free
B. The slot write is atomic
C. Nothing is published until the store to current commits; a restarted sequence just overwrites the same slot
D. The kernel replays the first store for it

*Answer:* C. Nothing is published until the store to current commits; a restarted sequence just overwrites the same slot. Only the final store to `current` makes the new object visible. If the thread is interrupted after writing the slot but before committing, the sequence restarts, recomputes the slot from the current header and rewrites it. TCMalloc's rseq notes describe exactly this: preempted sequences overwrite the deallocated object until one commits.

```
// WRONG: per-CPU push that commits too early
start:
  hdr  = &slab->header[size_class];
  cur  = hdr->current;
  if (cur >= hdr->end) goto overflow;
  hdr->current = cur + 1;     // the commit store
post_commit:
  slot[cur] = item;           // after the commit, outside the range
  return;
```
*A push with the two stores in the wrong order. Compare TCMalloc's push, which writes the slot first and commits with the store to current.*

**Quiz:** Why is the push above wrong, even though it ends its range right after a single store?
A. Writing `current` needs an atomic increment instead of a plain store
B. The kernel restarts it after the commit and pushes the item twice
C. `post_commit` must point at the return instruction
D. If the thread is preempted after the commit, another thread on that CPU can pop slot[cur] before the item is written, and gets a stale pointer

*Answer:* D. If the thread is preempted after the commit, another thread on that CPU can pop slot[cur] before the item is written, and gets a stale pointer. The commit publishes slot `cur` as occupied, but the slot still holds whatever pointer was there before, often an object that was already handed out. The store to the slot lies outside the range, so a preemption there is not restarted, and a thread that runs on the CPU in between pops the stale pointer: a double allocation. Writes the commit depends on must come before it.

**Reaching into another CPU's cache.** The fast path is safe only because a CPU's cache is touched only by threads running on that CPU. But TCMalloc must sometimes change another CPU's slab: growing or shrinking capacity, or draining an idle cache (lesson 4). It first sets a per-CPU `stopped` flag so no new fast-path operation starts there, then **fences** that CPU with `membarrier(MEMBARRIER_CMD_PRIVATE_EXPEDITED_RSEQ, MEMBARRIER_CMD_FLAG_CPU, cpu)` (Linux 5.10). The kernel restarts any rseq critical section running on that CPU in a thread of the same process, so when the call returns, every sequence that was running there has committed or aborted. A process must register first with `MEMBARRIER_CMD_REGISTER_PRIVATE_EXPEDITED_RSEQ`. Cross-CPU work is rare, so making it expensive keeps the common path free.

**Concurrency IDs.** Indexing caches by `cpu_id` means one cache for every CPU the process ever runs on. On a 192-CPU host, a service with 8 threads migrates across many CPUs over time and can populate up to 192 caches, though at most 8 are in use at any moment. A cpuset (a kernel setting, used by containers, that limits which CPUs a process may run on) helps only partly: if it allows CPUs 184 to 191, only 8 caches fill, but an array indexed by `cpu_id` must still span 192 slots.

`mm_cid` gives each thread that is currently running in a process a small ID, unique within that process at that moment and close to 0 when the process has few threads or few allowed CPUs. With 8 threads at most 8 IDs are in use at once, all near 0, so about 8 caches are enough. TCMalloc has experimental support for indexing its caches this way (it calls them virtual CPUs). The price: with virtual IDs it cannot tell which physical CPU to fence, so it fences all of them.

**Animation: 8 threads on a 192-CPU host: idle memory by cache index**
1. Worst case with TCMalloc's 1.5 MiB per-cache limit: 192 populated caches hold up to 192 x 1.5 = 288 MiB, against 8 x 1.5 = 12 MiB when caches are indexed by concurrency ID.
2. The design doc expects about half the limit to be cached on average: 144 MiB against 6 MiB. Same code, same threads; only the index changed.

> **key:** An rseq critical section is a range of instructions that the kernel will never resume in the middle. The thread arms it by storing a descriptor pointer, everything before the single committing store must be safe to redo, and the abort handler is guarded by a signature. Cross-CPU changes need a membarrier fence.

**Quiz:** A job runs 8 threads on a 192-CPU machine with no cpuset. Its allocator keeps per-CPU caches indexed by `cpu_id`, each allowed 1.5 MiB. After a day of uptime, what is the worst-case idle memory, and what would `mm_cid` indexing change?
A. 12 MiB either way, since only 8 threads exist
B. Up to 288 MiB, because migrations can populate all 192 caches; indexing by `mm_cid` keeps it to about 8 caches, about 12 MiB
C. Up to 288 MiB either way, because `mm_cid` values range over all possible CPUs
D. 1.5 MiB, because per-CPU caches are shared by all threads

*Answer:* B. Up to 288 MiB, because migrations can populate all 192 caches; indexing by `mm_cid` keeps it to about 8 caches, about 12 MiB. A cache is populated for every CPU id a thread has run on, and over a day 8 migrating threads can touch all 192. Concurrency IDs are assigned only to threads currently running in the process, so with 8 threads at most 8 IDs are in use at once, all near 0, and only about 8 caches fill.

## Lesson 8: Blowup and allocator-induced false sharing: what private heaps break

A producer thread allocates a message buffer and hands it to a consumer thread, which frees it after processing. Never more than 100 messages are in flight. A single locked heap needs about 100 buffers forever.

Now give each thread a private heap with no way to exchange memory. Each of the consumer's frees lands in the consumer's own heap, which the consumer never allocates from. The producer finds its heap empty on every call and asks the operating system for more. Live data stays at 100 messages while the footprint grows by one buffer per message, forever.

Berger, McKinley, Blumofe and Wilson named this in the Hoard paper (ASPLOS 2000). **Blowup** is the maximum memory an allocator obtains from the operating system divided by the maximum an ideal uniprocessor allocator would need for the same program. They describe two bad cases in real allocators of the time: *unbounded* blowup, where memory grows without limit while the requirement is fixed (the trace above; they cite the Cilk and STL allocators), and blowup that grows *linearly with P*, the number of processors, because each of P heaps keeps its own idle memory (they cite Ptmalloc and LKmalloc).

**Animation: Producer-consumer footprint, 100 objects live (simulation)**
1. Simplified model, after 1,000 messages. Private heaps have taken 1,000 objects from the OS. Magazines (M = 16) settle at 133, Hoard-style superblocks of 8 objects at 104.
2. After 5,000 messages: private heaps hold 5,000 objects for the same 100 live ones. The other two have not grown at all.
3. After 10,000 messages: 10,000 against 133 and 104. Footprint without a way back grows with time, not with live data.

**Hoard's fix.** Hoard keeps per-processor heaps but adds ownership and a way back. Memory comes in **superblocks**, fixed-size chunks (8 KiB in the paper's experiments) of equal-size blocks, each owned by exactly one heap at a time. A free returns the block to its own superblock wherever the freeing thread runs, so the consumer's frees go back to the producer's heap.

Each heap $i$ tracks $u_i$, the bytes in use, and $a_i$, the bytes it holds. When a heap is more than a fraction $f$ empty *and* holds more than $K$ superblocks' worth of free memory, Hoard moves one of its superblocks that is at least $f$ empty to a **global heap** that every thread can draw from. That keeps this invariant on every per-processor heap:

$$
\left(u_i \ge a_i - K\,S\right)\ \lor\ \left(u_i \ge (1-f)\,a_i\right)
$$
*Either heap i has at most K superblocks (each S bytes) of free space, or at least a fraction 1 minus f of what it holds is in use.*

Each heap meets one inequality or the other, and either way $a_i \le u_i/(1-f) + K\,S$. Summed over the $P$ per-processor heaps, they hold at most $U(t)/(1-f) + P\,K\,S$ at any moment, $U(t)$ being peak live memory; all global-heap memory came from those heaps, so (the paper's Lemma 1) this also bounds $A(t)$, the most Hoard ever held. The paper's Theorem 1 claims $A(t) = O(U(t) + P)$, which holds, but its proof sums only the first inequality and writes $A(t) \le U(t) + P\,K\,S$, which the OR does not give: with $K$ = 4, a heap of 40 superblocks with 30 in use passes the second test yet has 10 free. With $S$ = 8 KiB, $f$ = 1/4, $K$ = 4 and 16 heaps: at most 4/3 of peak live memory plus 512 KiB per size class.

A small case, like the paper's Figure 1 with $f$ = 1/4 and $K$ = 0: a heap holds 4 superblocks of 8 blocks ($a$ = 32 blocks), so it must keep $u \ge 24$. A free that drops $u$ to 23 crosses the threshold, and Hoard moves a superblock that is at least a quarter empty, here a completely free one, to the global heap. Now $a$ = 24, the threshold is 18, and $u$ = 23 satisfies it.

**Magazines bound blowup another way.** The depot plays the global heap's role: a full magazine freed on the consumer's CPU is loaded by the producer's CPU, so the pair settles at live data plus a few magazines (133 objects for 100 live in the simulation, M = 16). Lesson 4's $2 \cdot M \cdot N_{cpu}$ worst case is a blowup bound for the CPU layer, and the working-set rule bounds the depot. SLUB's barn caps (lesson 5) and TCMalloc's per-CPU limit (lesson 4) are the same kind of bound.

**Allocator-induced false sharing.** The second thing a multithreaded allocator decides is which objects share a cache line. False sharing (lesson 2) is when processors write different words of one line and the line bounces between them anyway. The Hoard paper separates two ways an allocator causes it:

- **Active**: malloc hands pieces of one line to different threads. A single heap that splits a line into 8-byte chunks and serves requests in turn gives consecutive chunks to different threads.
- **Passive**: the program passes objects from one line to other threads, they free them, and the allocator lets each thread reuse the piece it freed, so the line stays split across threads.

**Animation: Who writes each 8-byte object in one 64-byte line**
1. Active: one shared heap serves 8-byte requests from threads 1 and 2 in turn, so line A is split between them. Every write by one thread invalidates the other's copy of the line.
2. Per-thread superblocks: each heap carves objects from its own memory, so simultaneous requests come from different superblocks. Thread 1 fills line A, thread 2 fills line B.
3. The program itself passes objects 4 to 7 of line A to thread 2. That false sharing is the program's doing, and no allocator can prevent it short of padding every object.
4. Passive: thread 2 frees them. A cache that keeps each freed piece for the freeing thread hands those slots back to thread 2's next mallocs, and line A stays split.
5. Hoard returns each freed block to the superblock that owns it, thread 1's. Thread 2's next mallocs come from its own superblock, and line A is written by thread 1 alone again.

Hoard avoids the active kind because only one heap allocates from a superblock at a time, and most of the passive kind because a free goes back to the owning superblock. It is not perfect: a superblock moved to the global heap may still hold live blocks when another heap starts using it, though the paper observed that released superblocks were often completely empty.

Why not pad every object to a full line? The paper's answer: padding would multiply memory use (an 8-byte object would take 64 bytes on their SPARC machines) and hurt spatial locality and cache use. With the 128-byte lines of lesson 9's lab, an 8-byte object would take 16 times its size.

By the paper's definition, a pure magazine cache invites the passive kind: a freed object goes into the freeing CPU's magazine, whichever line it lives on. The optional false-sharing course measured neighbouring 16-byte heap counters on macOS running about 4 times slower than separated ones, and shows how to find such lines with Linux's perf c2c tool.

> **warn:** Private per-thread state is fast but can break memory. Private free lists with no path back to the allocating thread give unbounded blowup under producer-consumer traffic, and per-thread reuse of freed pieces keeps lines split between threads. Every scalable allocator needs both a way to move memory between threads and a bound on how much each one may hold.

**Quiz:** A server's acceptor thread allocates request buffers and 8 worker threads free them, with about 200 requests in flight. Under an hour of steady load, which allocator's resident memory keeps climbing?
A. Private heaps where frees go to the freeing thread's heap and are never exchanged
B. Magazines with a depot, because the workers' magazines fill up
C. Hoard, because the acceptor's heap owns every superblock
D. All three level off once the queue depth reaches 200

*Answer:* A. Private heaps where frees go to the freeing thread's heap and are never exchanged. Only the design with no way back grows: the workers' heaps fill with buffers that only the acceptor would ever use, and the acceptor keeps asking the OS for more. The depot moves full magazines from workers to the acceptor; Hoard returns every block to its owning superblock in the acceptor's heap. Both level off at live data plus a bounded overhead.

**Quiz:** Two threads take turns calling `malloc(16)` on an allocator with one shared heap that carves lines in address order, then each increments its own counter in a tight loop. Throughput is far below two independent loops. What is the cause, and which allocator property removes it?
A. The heap lock: switching to a faster lock fixes it
B. Passive false sharing: freeing the counters to their owner fixes it
C. TLB misses: using huge pages fixes it
D. Active false sharing: the two counters share a line; per-thread superblocks or pages put them on different lines

*Answer:* D. Active false sharing: the two counters share a line; per-thread superblocks or pages put them on different lines. No allocation happens inside the loop, so the lock is irrelevant. The shared heap handed adjacent 16-byte blocks of one line to two threads, which is the paper's active false sharing. An allocator whose threads carve objects from their own superblocks or pages gives the counters different lines.

## Lesson 9: Build it: a per-thread magazine cache and its scaling curve

Every number so far came from the paper or a simulation. Here you build lessons 1 to 3 in about 130 lines of C and measure them. The program manages one fixed-size 64-byte object three ways: a pool behind one `pthread_mutex` (the slab layer), a per-thread loaded magazine of M = 16 in front of a mutex-protected depot, and loaded plus previous. Each thread loops alloc, work, free, work, where *work* is a short xorshift loop standing in for application code.

The results are from an 18-core ARM CPU (two core types, 6 and 12 cores, 128-byte cache lines, macOS, `cc -O2`). Each configuration ran 3 times; ranges are the spread over those runs. macOS cannot pin threads to cores; the optional microbenchmarking-pitfalls course covers that along with warm-up and repetition.

```
typedef struct { mag_t *loaded, *prev; int rounds, prounds; } cc_t;

void *mag_alloc(int t) {
  cc_t *c = cc_of(t);                 /* this thread's entry, padded */
  for (;;) {
    if (c->rounds > 0)                /* 1. loaded has a round */
      return c->loaded->round[--c->rounds];
    if (c->prounds == M) {            /* 2. previous full: swap */
      mag_t *m = c->loaded; c->loaded = c->prev; c->prev = m;
      c->prounds = c->rounds; c->rounds = M;
      continue;
    }
    trips[t]++;                       /* 3. depot trip */
    pthread_mutex_lock(&depot_lock);
    mag_t *f = full_list;
    if (f) {
      full_list = f->next;
      if (c->prev) { c->prev->next = empty_list; empty_list = c->prev; }
      c->prev = c->loaded; c->prounds = c->rounds;
      c->loaded = f; c->rounds = M;
      pthread_mutex_unlock(&depot_lock);
      continue;
    }
    pthread_mutex_unlock(&depot_lock);
    return pool_get();                /* 4. one raw object, locked pool */
  }
}
```
*The loaded-plus-previous allocation path, lesson 3's rules in C. Free mirrors it. The per-thread entries sit in an array indexed by thread id, like Bonwick's per-CPU array.*

**Step 1: measure a and c, then predict.** Single-threaded, the work alone runs at 36.4 to 37.7 M pairs/s, so $a \approx 27$ ns per alloc-free pair. The locked pool with no work runs at 101 to 104 M pairs/s, so its two critical sections cost $c \approx 9.8$ ns per pair. Lesson 1's model $X(N) = \min(N/(a+c),\ 1/c)$ predicts linear growth to a ceiling of about 102 M pairs/s, reached near 4 threads.

One surprise first: with one thread, the locked pool plus work runs as fast as the work alone (32.5 to 37.6 M pairs/s). The out-of-order core runs the lock's instructions alongside the dependent xorshift chain, so $a + c$ overstates the cost at N = 1.

**Animation: Locked pool: lesson 1's model against measurement**
1. Measured medians (points) against the model with single-thread a = 27 ns and c = 9.8 ns. The model promises 102 M pairs/s; the pool already falls to half its 1-thread rate at 2 threads.
2. Under contention c is not 9.8 ns. A ceiling of about 14 M pairs/s means each pair occupies the lock for about 70 ns: the lock word and the pool's top-of-stack line now move between cores on every handoff.

That is lesson 1's contention collapse on a current machine: 18.0 to 18.6 M pairs/s at 2 threads, 15.5 to 16.2 at 4, 13.0 to 13.8 at 8 and 13.8 to 14.1 at 16. The fixed-$c$ model is an upper bound; reality falls below it once lock handoffs start crossing cores, by how much depends on the lock (macOS's default mutex hands the lock off fairly, which is especially costly).

**Step 2: add magazines.** With loaded plus previous the same loop runs at 35.6 to 37.5 M pairs/s on one thread, 72.6 to 74.1 on two, 138.7 to 141.0 on four, 281.3 to 282.1 on eight and 555.7 to 565.5 on sixteen: linear, as the Starfire showed. The depot trip counter reads 2 per thread for the whole run, one on the first alloc and one on the first free. Balanced pairs never cross a magazine boundary.

**Animation: Measured throughput, M alloc-free pairs/s (medians of 3)**
1. One shared mutex: the total falls from 37 to about 14 M pairs/s as threads are added. More cores make the whole program slower.
2. Per-thread magazines with padded entries: 36, 74, 141, 281 and 564 M pairs/s. At 16 threads that is 41 times the locked pool.
3. Same code with the per-thread entries packed together: 38, 63, 107, 163 and 284 M pairs/s. Still far better than the lock, but half the padded rate at 16 threads.

**Step 3: replay the boundary trap.** One thread frees M + 1 objects, which leaves its loaded magazine holding 1 round, then runs alloc, alloc, free, free 10 million times. With a single loaded magazine the counter reads exactly 20,000,000 depot trips in 40,000,000 operations, 50.0 percent, at 2.65 to 2.73 ns per operation. With loaded plus previous it reads 0 trips, at 1.36 to 1.40 ns. Lesson 3's proof, on real code.

The depot lock here is uncontended, so each trip costs only about 2.6 ns. With many threads thrashing, every one of those trips would also queue on the depot lock.

**Predict:** Each thread's entry (`loaded`, `prev` and two counts, 24 bytes) is padded to its own 128-byte line. Remove the padding so the entries are packed in one array. What happens to throughput at 16 threads?

*Answer:* **It halves**: 283.1 to 293.5 M pairs/s packed against 555.7 to 565.5 padded. About five 24-byte entries share each 128-byte line, and every alloc and free writes `rounds` in its entry, so each line bounces between the cores of its threads. At 2 threads the loss is smaller (61.5 to 63.7 against 72.6 to 74.1) because fewer writers share each line. This is the padding the paper calls critical for linear scaling (lesson 2), and the optional false-sharing course shows how to find it with Linux's perf c2c tool.

```
typedef struct { mag_t *loaded, *prev; int rounds, prounds; } cc_t;    /* 24 bytes */
typedef struct { cc_t c; char pad[128 - sizeof(cc_t)]; } cc_padded_t;

static cc_padded_t cc_pad[MAXT] __attribute__((aligned(128)));  /* one line each */
static cc_t        cc_packed[MAXT] __attribute__((aligned(128))); /* about 5 per line */
```
*The only difference between the padded and packed runs. 128 is the lab CPU's cache line size (`sysctl hw.cachelinesize`).*

> **tip:** Extensions worth trying: a producer and a consumer thread to watch full magazines flow through the depot (lesson 2's quiz, live); M = 4 against M = 64 with bursts of 1,000 allocations then 1,000 frees, to see the 1/M cost of one-sided runs; and on Linux, the same packed run under Linux's perf c2c tool (see the optional false-sharing course) to see the bouncing lines by address.

**Quiz:** In the lab, packing the per-thread entries costs about 15 percent at 2 threads but about 50 percent at 16. Why does the gap grow with thread count?
A. The depot lock is taken more often when entries are packed
B. The magazines themselves move closer together in memory
C. More threads write entries that share each 128-byte line, so each line bounces among more cores
D. macOS schedules packed threads on the slower cores

*Answer:* C. More threads write entries that share each 128-byte line, so each line bounces among more cores. Packing does not change the algorithm or the depot traffic (2 trips per thread either way). It changes which writes share a line: with 2 threads at most two writers fight over a line, with 16 threads every line holds about five writers' entries, all writing `rounds` on every call.

**Quiz:** Your locked pool measured c = 9.8 ns per pair on one thread, so the model promised 102 M pairs/s. At 8 threads you measured 13.8. What is the right conclusion?
A. Under contention each critical section costs far more than 9.8 ns, so the fix is to keep the common path off the shared lock
B. The measurement is wrong, because a mutex cannot be slower than the model's ceiling
C. A faster mutex would restore the 102 M pairs/s ceiling at 8 threads
D. The machine needs more cores for the lock to scale

*Answer:* A. Under contention each critical section costs far more than 9.8 ns, so the fix is to keep the common path off the shared lock. The ceiling $1/c$ assumes $c$ is the same under load. Contended handoffs move cache lines between cores and wake waiters, so the effective $c$ grows to about 70 ns. A cheaper lock raises the ceiling a little, but only private per-thread state, here magazines, removes it.

## Sources

- [Bonwick and Adams: Magazines and Vmem (USENIX 2001)](https://www.usenix.org/legacy/event/usenix01/full_papers/bonwick/bonwick.pdf)
- [TCMalloc design: front-end, middle-end and back-end](https://google.github.io/tcmalloc/design.html)
- [TCMalloc: restartable sequence mechanism](https://google.github.io/tcmalloc/rseq.html)
- [jemalloc manual (tcache and arenas)](https://jemalloc.net/jemalloc.3.html)
- [glibc malloc.c source (tcache), GitHub mirror](https://github.com/bminor/glibc/blob/master/malloc/malloc.c)
- [Linux mm/slub.c (sheaves and barns)](https://github.com/torvalds/linux/blob/master/mm/slub.c)
- [LWN: Slabs, sheaves, and barns (2025)](https://lwn.net/Articles/1010667/)
- [KernelNewbies: Linux 6.18 (slub sheaves)](https://kernelnewbies.org/Linux_6.18)
- [KernelNewbies: Linux 7.0 (sheaves replace per-CPU slabs)](https://kernelnewbies.org/Linux_7.0)
- [Linux include/uapi/linux/rseq.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/rseq.h)
- [Linux kernel/rseq.c (critical section algorithm)](https://github.com/torvalds/linux/blob/master/kernel/rseq.c)
- [rseq(2) manual page (librseq)](https://github.com/compudj/librseq/blob/master/doc/man/rseq.2)
- [glibc manual: Restartable Sequences](https://sourceware.org/glibc/manual/latest/html_node/Restartable-Sequences.html)
- [membarrier(2) manual page](https://man7.org/linux/man-pages/man2/membarrier.2.html)
- [KernelNewbies: Linux 6.3 (rseq node_id and mm_cid)](https://kernelnewbies.org/Linux_6.3)
- [TCMalloc tcmalloc/common.h (kMaxCpuCacheSize)](https://github.com/google/tcmalloc/blob/master/tcmalloc/common.h)
- [TCMalloc tcmalloc/cpu_cache.h (capacity, stealing, draining)](https://github.com/google/tcmalloc/blob/master/tcmalloc/cpu_cache.h)
- [TCMalloc tcmalloc/internal/percpu.cc (FenceCpu, virtual CPUs)](https://github.com/google/tcmalloc/blob/master/tcmalloc/internal/percpu.cc)
- [Zhou et al.: Characterizing a Memory Allocator at Warehouse Scale (ASPLOS 2024)](https://research.google/pubs/characterizing-a-memory-allocator-at-warehouse-scale/)
- [Berger et al.: Hoard, a Scalable Memory Allocator (ASPLOS 2000)](https://people.cs.umass.edu/~emery/pubs/berger-asplos2000.pdf)
- [Hoard source repository](https://github.com/emeryberger/Hoard)
- [pthread_mutex_lock(3p) manual page](https://man7.org/linux/man-pages/man3/pthread_mutex_lock.3p.html)
