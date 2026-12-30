# Memory fragmentation: why freed memory stays used

Internal vs external fragmentation, size classes, placement, page pinning and lifetimes, purging, a hands-on jemalloc lab with glibc's tools, and how Redis, Mesh and Linux fix fragmentation.

Concurrency and memory · Core · 7 lessons · about 104 minutes · https://devdump.katkode.com/courses/memory-fragmentation

Why it matters: Fragmentation is a property of allocator strategies.

Prerequisites: [Slab, bump/arena and buddy allocators](https://devdump.katkode.com/courses/slab-bump-buddy-allocators.md)

## What you will learn

- Explain internal vs external fragmentation and compute fragmentation over live data for a heap
- Compute the internal waste of a request under power-of-two and jemalloc size classes
- Explain why address-ordered first fit and best fit fragment far less than next fit on real programs
- Explain why a few live objects pin pages, and how decay-based purging returns the rest
- Diagnose a fragmentation report by layer and choose between purging, defragmentation and compaction
- Explain how long-lived objects allocated at a peak pin pages, and fix it by giving them their own arena or pool
- Measure fragmentation in a running process with allocator statistics and RSS, and test the effect of arena limits

## Lesson 1: Free memory you cannot use: two kinds of fragmentation

Picture a cache service that holds about 8 GiB of live objects, day after day. Yet its resident memory climbs from 9 GiB to 14 GiB over a week until the container is killed for running out of memory. Resident memory, the **resident set size** (RSS), is the physical RAM a process occupies right now: only pages actually backed by RAM count, not address space it has merely reserved. Nothing leaked: every object that was freed really was freed. The memory went to **fragmentation**, space the allocator holds but cannot use for the requests that arrive.

From the prerequisite course you know how allocators carve big regions into blocks using free lists, slabs and buddies. This course is about the waste those choices leave behind, how to measure it, and what real allocators and kernels do about it.

Mel Gorman's book on the Linux memory manager gives the two classic definitions:

- **External fragmentation** is the inability to service a request because the available memory exists only in small blocks. The free bytes are there, just not in one piece.
- **Internal fragmentation** is wasted space inside a block, where a large block had to be assigned to serve a small request.

Both make the **footprint**, the memory the allocator holds from the operating system, bigger than the **live data**, the bytes in objects the program still uses. They have different causes, so they need different fixes.

**Animation: External fragmentation in a 12 KiB heap**
1. Twelve 1 KiB objects a to l fill a 12 KiB heap. The two cells marked - are address space the heap has not grown into yet.
2. Every second object is freed. 6 KiB is now free, but it sits in six separate 1 KiB holes, each between two live objects, so no two holes can merge.
3. A 2 KiB request X arrives. 6 KiB is free, yet no hole is 2 KiB long. This is external fragmentation: free memory in pieces too small for the request.
4. The allocator must grow the heap to 14 KiB to place X. Live data is 8 KiB (six objects plus X), so 6 KiB of the footprint is fragmentation.

Internal fragmentation looks different. Suppose an allocator hands out only 1 KiB chunks and the program asks for 600 bytes. It gets a whole chunk, and the other 424 bytes are unusable by anyone until the object is freed: 41.4% of that chunk is waste. No free list shows it, because the allocator considers the chunk in use.

To compare allocators you need one number. Johnstone and Wilson's 1998 study expresses fragmentation as the memory the allocator uses *over and above* the live data, as a percentage of the live data. A perfect allocator scores 0%.

$$
\text{frag} = \frac{\text{footprint} - \text{live}}{\text{live}} = \frac{14 - 8}{8} = 75\%
$$
*The 12 KiB heap example after it grows. The ratio form, footprint / live = 1.75, is what tools like Redis report.*

When you measure matters as much as what. The paper works from **traces**: a trace records every allocation and free a program made, in order and with sizes, so the same run can be replayed through any allocator. It defines four measures on one trace: averaged over time, at the moment of peak live data, at the moment of peak footprint, and peak footprint against peak live data. For the GCC trace under a simple power-of-two allocator, the four give wildly different answers.

**Animation: One trace, four fragmentation numbers (Johnstone and Wilson)**
1. GCC compiling one program with the simple segregated 2^N allocator. Same run, same allocator: 39.8% to 462% depending on where you look.
2. The paper reports measures #3 and #4. #4 (peak footprint against peak live, here 100%) answers the provisioning question: how much RAM must I buy?

> **warn:** Fragmentation is not a leak. In a leak, *live* data grows because the program forgets to free. With fragmentation, live data is flat while the *footprint* grows. Tell them apart by comparing the bytes the allocator says are allocated with the memory it holds: a leak raises both, fragmentation widens the gap.

> **key:** Internal fragmentation is waste inside handed-out blocks (a rounding cost). External fragmentation is free memory split into holes too small to use (a placement and lifetime cost). Both are measured against live data, and the number depends on when you measure.

**Quiz:** A service's allocator reports 2.0 GiB allocated to the application at every sample for a week, while resident memory rises from 2.4 GiB to 3.6 GiB. What is the best first hypothesis?
A. Fragmentation: the gap between held and live memory is growing
B. A memory leak in the application
C. The kernel is counting page cache as resident
D. Internal fragmentation from size classes, which grows over time

*Answer:* A. Fragmentation: the gap between held and live memory is growing. Allocated bytes are flat, so live data is not growing: that rules out a leak. The growing gap is memory the allocator holds but cannot reuse or return. Size-class rounding is fixed per object, so it cannot grow while the same objects stay live.

**Quiz:** A heap has 6 KiB free in six 1 KiB holes and gets a 2 KiB request. Which change would let the request succeed without growing the heap?
A. Rounding the request up to 4 KiB
B. Switching to a faster free-list search
C. Freeing one more object that sits between two holes, so they coalesce
D. Adding a second free list for 1 KiB holes

*Answer:* C. Freeing one more object that sits between two holes, so they coalesce. The request fails because no two free bytes are adjacent. Freeing an object between two holes lets the allocator coalesce them into a 3 KiB hole. Search speed and extra lists do not create contiguity, and rounding up makes the request harder to fit.

## Lesson 2: Size classes: buying speed with internal waste

Most modern allocators do not keep one free list of arbitrary blocks. They round every request up to a **size class** and keep separate storage per class (segregated free lists or slabs, from the prerequisite). Within one class every free slot fits every request, so allocation is a pop from a list with no searching and no splitting.

The price is rounding. If a 129-byte request is served from a 256-byte class, 127 bytes are internal fragmentation for the whole life of that object.

How much rounding costs depends on how closely the classes are spaced. With pure **powers of two**, a request just above $2^k$ gets a $2^{k+1}$ block, so almost half the block is waste. Johnstone and Wilson note that binary buddy systems, which round this way, usually have internal fragmentation of about 25%. That is the average, not the worst case: if requests land evenly between $2^k$ and $2^{k+1}$, the waste falls from almost half the block just above $2^k$ to nothing at $2^{k+1}$, so it averages about a quarter.

**jemalloc**, the general-purpose malloc written by Jason Evans that FreeBSD uses as its system allocator and Redis bundles, spaces classes more finely. Its manual says classes are spaced so that there are four size classes for each doubling, which limits internal fragmentation to approximately 20% for all but the smallest classes. Between 128 and 256 bytes the classes are 160, 192, 224 and 256.

Here is how to compute the waste for any spacing. Split each doubling, from $2^k$ to $2^{k+1}$, into n equal steps of $s = 2^k/n$ bytes. A request of x bytes is rounded up to the next multiple of s, its class c(x), and the waste fraction is the unused part, c(x) minus x, over c(x). The worst request is one byte past a power of two. It is rounded up to the first class above that power, one step of s higher, so the class is n + 1 steps of s long and s minus 1 of its bytes are wasted: a fraction just under 1/(n + 1). With n = 4 the bound is 1/5, the manual's 20%: 1,025 bytes gets the 1,280-byte class (s = 256) and wastes 255 bytes, or 19.9%.

$$
w(x) = \frac{c(x) - x}{c(x)}, \quad c(x) = s\left\lceil \frac{x}{s} \right\rceil, \quad s = \frac{2^{k}}{n} \text{ for } 2^k < x \le 2^{k+1}
$$
*Waste fraction w for a request of x bytes with n classes per doubling and spacing s. The worst request is 2^k + 1, giving w = (s - 1)/(s(n + 1)), just under 1/(n + 1).*

**Animation: Waste fraction vs request size, n classes per doubling**
1. n = 1 is pure powers of two: both curves coincide. Just above each power of two (129, 257, 513, 1025) almost 50% of the block is wasted.
2. n = 2 adds a class halfway (192, 384, 768, 1536). Worst case drops to about 33%.
3. n = 4 is jemalloc's spacing. The sawtooth peaks just under 20% (1,025 bytes gets 1,280: 19.9%), matching the manual's approximately 20%.
4. n = 8 halves the spacing again and caps waste near 11%. Finer classes cut rounding waste, but each class needs its own slabs and caches.

**Predict:** With jemalloc's classes (4 KiB pages, 16-byte quantum, the smallest spacing between classes), a program calls `malloc(4097)`. How many bytes does it really get, and how many would a power-of-two allocator hand out?

*Answer:* jemalloc's next class above 4,096 is **5 KiB** (5,120 bytes), so 1,023 bytes (19.98% of the block) are wasted. A power-of-two allocator returns **8,192** bytes and wastes 4,095 (49.99%). One byte over a boundary costs a lot under either scheme, which is why it pays to know where the boundaries are.

**Animation: Six objects: bytes requested vs bytes handed out**
1. Requested sizes: 2,250 bytes in total across six objects.
2. jemalloc classes: 112, 160, 224, 320, 640, 1024. Total 2,480 bytes, so 9.3% of the footprint is internal waste.
3. Power-of-two classes: 128, 256, 256, 512, 1024, 1024. Total 3,200 bytes, 29.7% waste. The 130 and 520 byte objects are the worst hit.

Finer classes are not free. Every class keeps its own slabs, and each class can have a partly filled slab at any moment, so more classes means more partly empty memory. **Thread caches**, small per-thread stashes of freed objects that a thread can reuse without taking a lock, multiply this per thread: the jemalloc manual warns that thread-specific caching increases memory usage and fragmentation, since a bounded number of objects can remain allocated in each thread cache. Size-class design trades internal waste against this spread.

You can see and use the class boundaries:

- `malloc_usable_size(p)` returns the real size of the block, class rounding included.
- jemalloc's manual notes that `realloc` growth or shrinkage trivially succeeds in place when the old and new sizes round up to the same class.
- Hot structs just over a boundary are worth trimming. A 130-byte record lands in the 160 class; shaving it to 128 bytes moves it to the 128 class and saves 20% of the memory per object.

> **warn:** `sizeof` is not what you pay. With a million 130-byte records you might budget 124 MiB, but jemalloc hands out 160 bytes each (153 MiB) and a power-of-two allocator 256 (244 MiB). Measure with `malloc_usable_size` or allocator stats, not by multiplying `sizeof`.

**Quiz:** Under jemalloc, which request wastes the largest fraction of its block?
A. 1,000 bytes
B. 33 bytes
C. 300 bytes
D. 2,048 bytes

*Answer:* B. 33 bytes. 33 bytes rounds to the 48-byte class (16-byte spacing among small classes), wasting 31.25%. The manual's 20% bound holds for all but the smallest classes. 1,000 goes to 1,024 (2.3%), 300 to 320 (6.25%), and 2,048 is exactly a class (0%).

**Quiz:** A team patches their allocator from 4 to 8 classes per doubling. Which outcome should they expect?
A. Total memory always falls by about 9%
B. External fragmentation disappears because rounding is smaller
C. Allocation becomes slower because each request must search all classes
D. Worst-case internal waste falls from about 20% to about 11%, with more partly empty slabs to offset part of the gain

*Answer:* D. Worst-case internal waste falls from about 20% to about 11%, with more partly empty slabs to offset part of the gain. Worst-case waste is just under 1/(n+1): 20% for n = 4, 11% for n = 8. But twice as many classes means twice as many places for partly filled slabs and cached objects to sit, so the net saving depends on the workload. Class lookup stays a computation, not a search.

## Lesson 3: Placement policy: where a block goes decides what survives

External fragmentation is decided at allocation time. When several free holes fit a request, the **placement policy** picks one:

- **First fit**: scan the free list from the start, take the first hole big enough.
- **Next fit**: like first fit, but resume the scan where the last one stopped (a roving pointer).
- **Best fit**: take the smallest hole that fits.

The order of the free list matters too: LIFO (most recently freed first), FIFO, or address-ordered (AO). After placing a block, the leftover part of the hole stays free, and freed blocks are **coalesced** with free neighbours.

**Animation: First fit vs best fit on the same 16-cell heap**
1. Both heaps hold A (2 cells), B (5), C (1), D (2), E (6). Same contents, two policies.
2. B and D are freed. Each heap has a 5-cell hole at 2 and a 2-cell hole at 8: 7 free cells.
3. X needs 2 cells. First fit takes the first hole that fits, splitting the 5-hole. Best fit takes the exact 2-cell hole at 8 and leaves the big hole intact.
4. Y needs 5 cells. First fit has 5 free cells, but as holes of 3 and 2: it must grow the heap. Best fit puts Y in the untouched 5-hole and the heap stays 16 cells.

Do not over-learn this toy. A different request sequence can make best fit lose, and in theory every allocator that cannot move objects has bad cases. Robson's classic result, as summarised by the Mesh paper, is that the memory blow-up (the footprint as a multiple of the live memory) can reach the log of the ratio between the largest and smallest object sizes.

Why can every non-moving allocator be cornered? Here is a simplified sketch of the idea, not Robson's proof. An adversary watches where the allocator put each object. It frees most of the small objects but keeps a few, spaced so that every gap between survivors is shorter than the next, doubled size. Live data has dropped, so it allocates objects of the doubled size until live data is back to M. None fits in an old gap, so every one needs fresh memory. Then it repeats with the next doubling.

We ran this toy against address-ordered first fit and best fit with M = 1,024 units and sizes 1 to 64 (six doublings). Both grew by M/2 per doubling, ending at 4,096 units: 4x the live data. The Wilson et al. survey gives the proven range: the best possible allocator's worst case lies between about $0.5\,M\log_2 n$ and $0.84\,M\log_2 n$, where n is the ratio of largest to smallest size.

$$
\log_2 \frac{128\,\text{KiB}}{16\,\text{B}} = \log_2 8192 = 13
$$
*Robson's scale for a program that allocates 16-byte and 128 KiB objects: the Mesh paper's example of up to 13x the live memory. Even the best possible non-moving policy can be forced to about 6.5x (0.5 x 13).*

So the real question is empirical: how do policies behave on real programs? Johnstone and Wilson traced every allocation and free of eight real C and C++ programs (including GCC; Ghostscript, a PostScript interpreter; Perl; and Espresso, a logic-circuit optimizer), then replayed the traces through many policies. They removed header overhead (the bookkeeping bytes, such as the block size, that an allocator stores next to each block) and alignment overhead (padding that rounds sizes so addresses are multiples of 8 or 16), so that only the policy itself was measured. Earlier studies had used synthetic random traces, which the authors argue do not predict behaviour on real programs.

**Predict:** Next fit was introduced as an "optimization" of first fit: by starting each search where the last ended, it avoids piling small leftover holes at the front of the list. Will it fragment less or more than address-ordered first fit on real programs?

*Answer:* **More, by a lot.** The paper says this "optimization" generally increases fragmentation. Averaged over the eight traces (measure #4), next fit LIFO wasted 38.4% while address-ordered first fit with 8K sbrk (the heap grown in 8 KiB steps through `sbrk`, the Unix call that moves the heap's top edge) wasted 0.78% (2.30% without the 8K sbrk). Spreading allocations across the whole heap stops old free regions from resting long enough for their neighbours to die and coalesce with them.

**Animation: Average fragmentation on 8 real programs (measure #4)**
1. Johnstone and Wilson, Table 4: fragmentation over live memory, averaged over the eight programs. AO = address-ordered; 8K = heap grown in 8 KiB sbrk steps. Both are under 1%.
2. Same placement idea, different free-list order: first fit with a LIFO list jumps to 36.3%, and next fit LIFO to 38.4%. The paper singles out a disastrous result on Ghostscript (179% for first fit LIFO).
3. Binary buddy (53.4%) and simple segregated storage with power-of-two classes and no coalescing (73.6%) trade extra internal waste for less external fragmentation and pay for it.

Why do the good policies win? The paper's answer: they all coalesce freed memory immediately, and they all prefer to reuse memory that was freed *recently* or that sits at one end of the heap. That leaves other free regions alone long enough for their neighbours to die too, so those regions merge into ever larger holes.

This works because programs are kind: objects allocated at about the same time tend to die at about the same time. On average across the traces, after just 32K of further allocation, 90% of freed bytes had both temporal neighbours (the objects allocated just before and after) free as well. Lea's allocator (Doug Lea's dlmalloc 2.6.1, the ancestor of glibc malloc) uses segregated fit: one free list per range of sizes, so a search starts among holes of about the right size. It approximates best fit with these fast per-size lists and scored 2.28%.

> **key:** Separate policy from mechanism. Good policies (address-ordered first fit, best fit, segregated fit approximating best fit) gave near-zero fragmentation on real traces once implementation overheads were removed. The remaining job is to implement such a policy fast, which is what size-classed allocators do.

> **warn:** "Fragmentation is solved" is not the lesson. The study covers eight single-threaded C and C++ programs from the 1990s, and the authors call for more work on unusual program behaviour. Long-running servers with phase changes, many threads and per-thread caches are exactly that kind of workload, as the next two lessons show.

**Quiz:** Which allocator change is most likely to raise fragmentation, based on Johnstone and Wilson's results?
A. Switching from address-ordered first fit to next fit with a roving pointer
B. Switching from best fit to address-ordered first fit
C. Coalescing freed blocks immediately
D. Using segregated free lists that approximate best fit

*Answer:* A. Switching from address-ordered first fit to next fit with a roving pointer. Next fit spreads allocation over the whole heap, which interrupts the "let old regions rest and merge" effect. AO first fit and best fit (with 8K sbrk) were both under 1% on average, immediate coalescing is a shared trait of the good policies, and segregated fit (Lea) approximates best fit.

**Quiz:** A program allocates objects from 16 bytes to 128 KiB. A colleague says Robson's bound proves it will use 13x its live memory. What is wrong?
A. Nothing; the bound applies to every program with that size range
B. Robson's bound only applies to garbage-collected languages
C. The bound is a worst case over adversarial sequences; real traces with good policies were near 0%
D. The bound is log base 10, so it is about 4x

*Answer:* C. The bound is a worst case over adversarial sequences; real traces with good policies were near 0%. Robson's result says some request sequence can force that blow-up on any non-moving allocator. It does not say typical programs reach it. Johnstone and Wilson measured near-zero fragmentation for good policies on real programs.

## Lesson 4: Why freed memory does not go back: pages, arenas, purging

A size-classed allocator can reuse a freed slot instantly for the same class. Giving memory back to the operating system is harder: the kernel works in pages, so a page can be returned only when **no live object at all** sits on it. One survivor pins the whole page.

The docs of Redis, the in-memory key-value store, describe the result: fill an instance with 5 GB of data, delete 2 GB, and resident memory will probably still be around 5 GB, because most removed keys were allocated on the same pages as keys that still exist.

**Predict:** Simplified model: 1 GiB of 64-byte objects, packed 64 per 4 KiB page (262,144 pages). The program frees 90% of the objects at random, keeping 102.4 MiB live. How much of the 1 GiB can be returned to the OS?

*Answer:* Almost none. A page is empty only if all 64 of its objects were freed: $0.9^{64} \approx 0.0012$. That is about 309 of 262,144 pages, so roughly **1,022.8 MiB stays resident** to hold 102.4 MiB of live data, a footprint 10x the live data: the free slots still serve new 64-byte objects, but the operating system and other size classes cannot use them. Real slabs may span several pages, which makes it even harder for one to empty.

**Animation: 64 pages, live objects per page (64 slots each)**
1. 64 pages, each full with 64 live 64-byte objects: 4,096 objects.
2. 90% of objects freed at random (simulated, seed 7): 409 live objects remain, but every page still holds between 2 and 13 of them. Zero pages can be returned.
3. If the same 409 objects could be moved, they would fill 7 pages (6 full plus 25 objects) and 57 pages could go back to the OS. C and C++ allocators cannot move objects, because pointers to them would break.

**Animation: Fraction of pages that become empty**
1. With one object per page (k = 1), the empty fraction equals the freed fraction: memory returns as fast as it is freed.
2. k = 8 (512-byte objects): keeping 20% live already pins 83% of pages, since 1 minus 0.8^8 is 0.83.
3. k = 64: the curve hugs zero. Even at 5% live, only 3.8% of pages are empty, assuming objects die at random.
4. Simplified: real programs free objects in correlated batches (born together, die together), which empties pages far more often than random death does.

Huge pages push the same curve to its limit. A 2 MiB page holds 32,768 objects of 64 bytes, so even with only 0.01% of objects live at random, $0.9999^{32768}$ is about 0.038: just 3.8% of huge pages empty, while 99.4% of 4 KiB pages would. Allocators that place objects with huge pages in mind are taught in *jemalloc, mimalloc and tcmalloc internals* (tcmalloc's Temeraire), and the THP memory bloat this causes in *Huge pages*.

Allocators differ in how they return memory:

- **glibc malloc** grows the main heap with `sbrk` and, per the `mallopt(3)` manual page, can trim it only when enough contiguous free memory sits at the **top** (`M_TRIM_THRESHOLD`, initially 128 KiB). A single live chunk near the top pins everything below it. Large requests, at least `M_MMAP_THRESHOLD` (initially 128 KiB, raised dynamically), get their own `mmap` and can always be returned independently. `malloc_trim` has, since glibc 2.8, released whole free pages in all arenas (separate heaps, explained just below).
- **jemalloc** manages **extents** (page-aligned runs of contiguous pages) and **purges** unused pages anywhere, rather than only trimming from the top. To purge, it calls `madvise`, the system call that gives the kernel advice about a range of memory. With the `MADV_DONTNEED` flag the kernel takes back the physical pages while the addresses stay reserved, and the next touch of such a page causes a **page fault**, a trap into the kernel, which then maps in a fresh zero-filled page.

Concurrency adds more waste. To avoid lock contention, allocators keep several **arenas** that manage memory completely independently. jemalloc's default is four arenas per CPU, and its manual says this costs "a small fixed increase in overall memory fragmentation": a page freed in one arena cannot serve a request in another. **Thread caches** (tcache, by default up to 32 KiB classes) keep freed objects parked per thread. glibc's `M_ARENA_MAX` documents the same trade: more arenas, less contention, more memory. One line of arithmetic shows the worst case: every arena holds one mostly empty slab per small size class. On an 18-core arm64 machine with 16 KiB pages (jemalloc 5.3.0), `mallctl` reports 44 small classes whose slabs sum to 2,672 KiB; times 72 arenas that is 188 MiB, which as few as 3,168 objects (one per class per arena) could hold.

**Animation: Life of a jemalloc page after its last object is freed**
1. Live objects sit on active pages. stats.allocated counts their bytes; stats.active counts whole pages, so active minus allocated is the slack inside partly used pages.
2. When the last object on a page is freed, the page becomes dirty: unused but still resident, and still counted in RSS.
3. If a request arrives soon, a dirty page is reused with no system call and no page fault. Keeping dirty pages for a while is a speed choice.
4. Otherwise they decay: opt.dirty_decay_ms (default 10 s) sets roughly how long until a set of dirty pages is purged, along a sigmoidal curve.
5. With the default opt.muzzy_decay_ms of 0, dirty pages are purged straight to clean. If muzzy decay is enabled, they first become muzzy via MADV_FREE: the kernel may take them when it needs memory, until then they count in RSS; RSS falls once pages are purged.

jemalloc exposes each layer through `mallctl`, its function for reading and setting internal values by name. Read `stats.*` after bumping `epoch`, which refreshes the statistics:

- `stats.allocated`: bytes the application holds.
- `stats.active`: bytes in active pages (a multiple of the page size, at least `allocated`).
- `stats.resident`: physically resident pages, including unused dirty ones.
- `stats.retained`: virtual memory kept instead of unmapped, with no strong tie to physical memory.

```
#include <stdio.h>
#include <stdint.h>
#include <jemalloc/jemalloc.h>

void print_frag(void) {
    uint64_t epoch = 1;
    size_t sz = sizeof(epoch);
    mallctl("epoch", &epoch, &sz, &epoch, sz);   /* refresh stats */

    size_t allocated, active, resident;
    sz = sizeof(size_t);
    mallctl("stats.allocated", &allocated, &sz, NULL, 0);
    mallctl("stats.active", &active, &sz, NULL, 0);
    mallctl("stats.resident", &resident, &sz, NULL, 0);

    printf("allocated %zu  active %zu  resident %zu\n",
           allocated, active, resident);
    printf("page slack (active/allocated) %.2f\n",
           (double)active / allocated);
    printf("dirty+meta (resident/active) %.2f\n",
           (double)resident / active);
}
```
*Requires jemalloc built with stats (the default). Two ratios separate fragmentation inside pages from unused pages waiting to be purged.*

> **warn:** Setting `dirty_decay_ms` to 0 is not a free fix. The manual says it purges dirty pages immediately when they are created, so every page that empties pays for a purge, and every later reuse pays a page fault. It lowers RSS that is merely waiting; it does nothing for pages pinned by live objects.

**Quiz:** A jemalloc process shows allocated 3.0 GiB, active 3.1 GiB, resident 5.0 GiB. What is most of the gap?
A. Pages pinned by a few live objects each
B. Internal fragmentation from size classes
C. A memory leak
D. Unused dirty pages that have not been purged yet

*Answer:* D. Unused dirty pages that have not been purged yet. active is only 0.1 GiB above allocated, so pages that hold objects are nearly full: little slack between objects (class rounding is already inside allocated and cannot be seen here). resident is 1.9 GiB above active, and resident includes unused dirty pages (plus metadata). That memory will drop as decay purges it, or can be purged explicitly.

**Quiz:** In the 64-objects-per-page model, a workload frees 95% of its objects at random. What fraction of pages becomes returnable?
A. About 95%
B. About 3.8%
C. About 50%
D. Exactly 0%

*Answer:* B. About 3.8%. A page is empty only if all 64 objects died: 0.95^64 is about 0.0375, so about 3.8% of pages. The other 96% each hold at least one survivor and stay resident. Correlated lifetimes in real programs do better than this random model.

## Lesson 5: Lifetimes are the cause: peaks, survivors and segregating by lifetime

The page-pinning model in the previous lesson killed objects at random. Real programs are not random, and that cuts both ways.

Picture a web server during a traffic spike. Each request allocates a few dozen short-lived objects (parsed headers, buffers, a response) and, now and then, one object that outlives it: a cache entry, a session record, a connection's state. When the spike passes, the temporaries die together, which is good news. But if every page also received one cache entry, no page empties, and the resident memory of the spike stays with the process.

Wilson, Johnstone, Neely and Boles's survey of allocators names the common shapes of memory use. A **ramp** accumulates data steadily, a **plateau** builds data quickly and keeps it, and a **peak** builds a lot of data for one phase and then discards most of it. They call phase behavior the major cause of fragmentation: if many small objects are freed at the end of a phase but scattered objects survive, a later phase must work in the gaps; if the survivors happened to be placed together, large contiguous areas come free.

Google's LLAMA paper (Maas et al., ASPLOS 2020) reports the same thing in modern C++ servers: persistent heap fragmentation of up to 2x from long-lived objects allocated during peak memory usage.

**Animation: 64 pages after a load peak: one heap vs a long-lived arena**
1. Peak: 4,096 objects of 64 bytes, 64 per page, placed in allocation order. 1 in every 32 allocations is long-lived (a cache entry), the rest are request temporaries.
2. The peak ends and every temporary dies. Each page keeps exactly 2 long-lived objects (64 / 32), so 0 of 64 pages can be returned: 128 objects (8 KiB) pin 256 KiB.
3. Same peak, but long-lived objects come from their own arena. The two highlighted pages hold all 128 of them; the other 62 pages hold only temporaries.
4. After the peak the 62 request pages are completely empty and can be purged. Survivors pin 2 pages instead of 64: 1/32 as many. Simplified model, computed by a script.

**Predict:** In the one-heap model (64 objects per page, allocation order), how many of the 64 pages empty after the peak if 1 in every 64 allocations is long-lived? And if 1 in every 128?

*Answer:* **1 in 64: still 0.** Each page gets exactly one survivor, and one is enough to pin it.

**1 in 128: 32 pages**, because survivors land only on every second page. Pages start emptying only when the gap between long-lived allocations is longer than a page's worth of objects. A rare long-lived allocation is not harmless; it is the spacing against the page size that matters.

We ran the same pattern for real on arm64 macOS (16 KiB pages) with jemalloc 5.3.0 built from source: 1,048,576 allocations of 64 bytes, every 32nd one long-lived, then all the others freed and all arenas purged. The only change in the second run is that long-lived objects come from an arena created with `arenas.create` and are allocated with `mallocx` and `MALLOCX_ARENA`. The jemalloc manual describes `arenas.create` as making an arena outside the range of automatically managed arenas, and `MALLOCX_TCACHE_NONE` skips the thread cache, which would otherwise be used under many circumstances. It is not optional: rerun without it, the long-lived objects still landed on the shared pages and active stayed at 64.1 MiB.

```
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <jemalloc/jemalloc.h>
#define N (1 << 20)                       /* allocations during the peak */
static void *p[N];
void print_frag(void);                    /* epoch + stats.allocated/active/resident */

int main(int argc, char **argv) {
    int split = argc > 1;                 /* any argument: long-lived get their own arena */
    unsigned arena = 0; size_t sz = sizeof arena;
    if (split) je_mallctl("arenas.create", &arena, &sz, NULL, 0);
    for (int i = 0; i < N; i++) {
        int long_lived = (i % 32 == 31);  /* 1 in every 32 allocations */
        p[i] = (split && long_lived)
             ? je_mallocx(64, MALLOCX_ARENA(arena) | MALLOCX_TCACHE_NONE)
             : je_malloc(64);
        memset(p[i], 1, 64);
    }
    for (int i = 0; i < N; i++)           /* the peak ends: temporaries die */
        if (i % 32 != 31) je_free(p[i]);
    je_mallctl("arena.4096.purge", NULL, NULL, NULL, 0);   /* all arenas */
    print_frag();
}
```
*The heart of the experiment (`print_frag` is the stats function from the pages, arenas and purging lesson, with its calls renamed je_mallctl). Built with jemalloc's je_ prefix; with a normal build drop the prefix.*

**Animation: Measured: jemalloc after the peak and a purge (MiB)**
1. One arena: 32,768 long-lived objects (2.0 MiB, 2.1 MiB allocated) keep 64.1 MiB of pages active, and purging finds nothing to return (resident 69.4 MiB). Same in 3 of 3 runs.
2. Long-lived objects in an explicit arena: active falls to 2.1 MiB and resident to 7.6 MiB (the rest is jemalloc metadata and base). Same in 3 of 3 runs.

Fixes, in rough order of cost:

1. **Give long-lived objects their own memory.** An explicit jemalloc arena as above, a slab cache per long-lived type (the slab allocator from the prerequisite course), or an **arena per request**: everything a request allocates goes into one region that is dropped at once when it ends (jemalloc's `arena.<i>.reset` discards all allocations of an explicit arena).
2. **Copy survivors out.** If a request object turns out to need a longer life, copy it into long-lived storage and free the original with the rest of the request.
3. **Predict lifetimes automatically.** Use heap profiles by allocation site (jemalloc's built-in profiler, heaptrack) to decide where each allocation site's objects should go.

LLAMA is the research example of the third option. A neural-network language model predicts a **lifetime class** from the symbolized calling context of each allocation (the chain of function names that led to `malloc`), trained on previous runs. Instead of size classes, LLAMA's heap is organized by lifetime classes on huge pages, divided into blocks and lines, and adjusted when observed behavior disagrees. The paper reports up to 78% less fragmentation on several production servers while using only huge pages.

The idea is older: the Wilson survey calls it **death time discrimination**, noting that you only need to predict which objects will die at similar times, not when, and cites Barrett and Zorn's profile-based separation of long-lived from short-lived objects.

Huge pages make lifetime mixing worse. A 2 MiB page is 512 times a 4 KiB page, so in the one-heap model each 2 MiB page holds 32,768 objects and 1,024 survivors. One survivor is enough to keep all of it, and if the allocator keeps whole huge pages, each pinned page now costs 2 MiB instead of 4 KiB.

> **warn:** Shrinking the long-lived objects does not help much. A 64-byte cache entry pins a page exactly as firmly as a 1 KiB one. What frees memory is changing **where** survivors land, not how big they are.

> **key:** Group objects by when they will die, not only by size. Size classes keep same-sized objects together; lifetime segregation keeps the objects that will outlive a peak away from the pages that should empty after it.

**Quiz:** After a traffic peak, a profile of pages that stay resident shows which call site owns the live objects on them: cache_insert() on 70% of pinned pages, session_new() on 20%, log_buffer() on 10%. Which single change frees the most memory?
A. Move log_buffer() allocations to their own arena
B. Set dirty_decay_ms to 0 so freed pages go back at once
C. Move cache_insert() allocations to their own arena
D. Trim the request structs so more fit on a page

*Answer:* C. Move cache_insert() allocations to their own arena. cache_insert() objects pin 70% of the stuck pages, so moving them out lets those pages empty when the requests die. Purging faster does nothing for pages that still hold a live object, and fitting more request objects per page does not stop one cache entry from pinning each page.

**Quiz:** The one-heap model is moved from 4 KiB pages to 2 MiB pages with the same objects and the same 1-in-32 long-lived pattern. What happens to the number of pages that can be returned after the peak?
A. It rises, because huge pages hold more objects
B. It drops to half, because each 2 MiB page has 1,024 survivors
C. It depends on the TLB size
D. It stays at 0: every page, small or huge, keeps survivors

*Answer:* D. It stays at 0: every page, small or huge, keeps survivors. With 4 KiB pages each page keeps 2 survivors; with 2 MiB pages each keeps 1,024. Either way none empties. What changed is the cost of each pinned page: 2 MiB instead of 4 KiB.

## Lesson 6: Measuring and fixing fragmentation in production

Diagnose fragmentation by splitting the gap between live data and RSS into layers, from the inside out: application bytes, bytes the allocator handed out, pages that hold objects, pages the allocator keeps resident, and everything else in the process. Redis reports exactly these layers in the output of its `INFO memory` command, using jemalloc's statistics.

$$
\underbrace{\frac{\text{rss}}{\text{used}}}_{\text{mem\_fragmentation\_ratio}} = \underbrace{\frac{\text{active}}{\text{allocated}}}_{\text{allocator\_frag\_ratio}} \times \underbrace{\frac{\text{resident}}{\text{active}}}_{\text{allocator\_rss\_ratio}} \times \underbrace{\frac{\text{rss}}{\text{resident}}}_{\text{rss\_overhead\_ratio}}
$$
*In words: RSS over used memory (bytes Redis says its allocator handed out) equals active over allocated, times resident over active, times RSS over resident. The inner terms cancel; each factor is one layer. It holds when used equals allocated (the Redis docs say they normally do).*

The Redis docs say `allocator_frag_ratio` (active over allocated) is the true external fragmentation metric, not `mem_fragmentation_ratio`. `allocator_rss_ratio` usually shows pages the allocator can and probably will soon release. The headline ratio also counts code, shared libraries and stacks, so the docs add that a high ratio such as 1.5 means little when the absolute difference is only a few megabytes.

**Animation: A Redis instance, layer by layer (illustrative numbers)**
1. The headline: 4.7 GiB RSS for 3.0 GiB of data, mem_fragmentation_ratio 1.57.
2. allocator_frag_ratio = 4.2 / 3.0 = 1.40: 1.2 GiB of slack inside pages that still hold objects. This is the external fragmentation.
3. allocator_rss_ratio = 4.6 / 4.2 = 1.10: 0.4 GiB of unused pages waiting to be purged. rss_overhead = 4.7 / 4.6 = 1.02: 0.1 GiB outside the heap.

**Predict:** In that instance, which action targets the biggest share of the 1.7 GiB gap: waiting for decay, `MEMORY PURGE` (the Redis command that asks jemalloc to purge unused pages now), or enabling `activedefrag`?

*Answer:* **activedefrag.** Purging (or waiting for decay) can only return the 0.4 GiB of unused pages. The 1.2 GiB sits on pages that still hold live values, and only moving those values onto fewer pages frees them. That is what active defragmentation does.

**Redis active defragmentation** (added in Redis 4.0) is the classic relocation fix. When fragmentation passes a threshold, Redis creates new copies of values in better places, using jemalloc features to tell whether an allocation is causing fragmentation, then frees the old copies, incrementally across all keys. Redis can do this because it knows every pointer to its values. Defaults in `redis.conf`: off (`activedefrag no`), ignore waste below 100 MB, start at 10% fragmentation, full effort at 100%, using 1% to 25% of CPU. It requires Redis's bundled jemalloc, the default on Linux builds.

General C and C++ programs cannot move objects, since any pointer could refer to them. **Mesh** (Powers, Tench, Berger and McGregor, 2019) compacts without relocation. If two pages of the same size class have live objects at **non-overlapping offsets**, Mesh copies one page's objects into the other page at the same offsets, points both virtual pages at that one physical page, and returns the other physical page. Every pointer stays valid. Randomized placement within pages makes non-overlapping pairs likely, and the paper reports memory reductions of 16% for Firefox and 39% for Redis.

**Animation: Meshing two pages (8 slots each)**
1. Page A has live objects at slots 0, 3, 5; page B at 1 and 6. Two physical pages hold 5 objects: 5 of 16 slots used (31.25%).
2. No slot is live in both pages, so they can mesh. B's objects are copied into P1 at the same offsets (1 and 6).
3. Virtual page B is remapped to P1 and P2 goes back to the OS. Addresses never changed. 5 objects now use 8 slots of physical memory (62.5%).

Why are meshable pairs common? Mesh allocates each object at a random free offset in its **span** (Mesh's slab: one or more pages holding 8 to 256 objects of one size class), using a **shuffle vector**, a randomly ordered list of the span's free slots. Its analysis treats a span as a bit string, one bit per slot, and two spans mesh if no bit is set in both. If one span has r live objects among b slots, the chance that another span with r live objects avoids all of them is $\binom{b-r}{r} / \binom{b}{r}$. We computed it for b = 256 slots: spans 3% full mesh 77% of the time, 6% full 34%, 12.5% full only 1.0%, and 25% full about 4 in 10 billion. Meshing rescues sparse spans and never half-full ones.

**Animation: Chance a random pair of spans meshes (256 slots each)**
1. One random pair: C(256 - r, r) / C(256, r). At 25% occupancy the chance is 3.8 x 10^-10, which draws as zero.
2. SplitMesher probes each span against up to t = 64 partners. Treating probes as independent (simplified), a 12.5%-full span finds a partner 48% of the time; a 25%-full one still almost never.

How Mesh searches: **SplitMesher** shuffles a size class's spans, splits the list into two halves, and checks each span on the left against up to t spans on the right (t = 64 in the implementation). Testing a pair is a bitmap check: the AND of the two occupancy bitmaps must be zero. The paper proves that, when many spans can mesh, this finds with high probability close to half of the best possible meshing.

What it costs: copying the objects of one span into the other; a **write barrier** during the copy, made by `mprotect`ing the source page read-only so a writer traps and waits; and remapping with `mmap`, which works because Mesh's heap is a memory file (`memfd_create`) that can be mapped at two addresses. On Redis the paper measured 0.23 s of meshing in total (longest pause 22 ms) against 1.49 s for activedefrag.

Some managed runtimes have the general cure. **Compacting and copying garbage collectors**, a feature of LISP and Java for decades and part of HotSpot, .NET and SpiderMonkey per the Mesh paper, move live objects together and update every pointer to them, so external fragmentation does not last; not every collector moves objects, though (Go's does not, and neither does CPython's allocator). C and C++ cannot: a program may hide addresses in integers, tag them with spare bits or write them to disk, so no runtime can find every reference. Redis activedefrag is the same idea in one application that does know all its pointers. Moving is not free: the program must be paused or must run with barriers so it never sees a half-moved object, which is exactly the trick Mesh borrows.

The kernel has the same problem one level down. Linux's buddy allocator hands out physical blocks of $2^{\text{order}}$ pages, and `/proc/buddyinfo` lists the free blocks of each order per zone. The proc docs call it a useful tool for diagnosing external fragmentation: it shows how big an area you can safely allocate. (The buddy allocator you built in the prerequisite course showed the same thing: 113 pages free, largest block 16 pages.) A **huge page** is a single 2 MiB page: one entry in the processor's cache of address translations (the TLB, translation lookaside buffer) then covers what would take 512 entries with 4 KiB pages. With **transparent huge pages** (THP) the kernel hands them out on its own. A huge page is 2 MiB / 4 KiB = 512 = $2^9$ base pages, so it needs an order-9 block, which can be missing even when hundreds of MiB are free.

**Animation: Free blocks per order in one zone (illustrative buddyinfo)**
1. Free memory = sum of count x 2^order pages = 65,796 pages = 257 MiB, in 37,985 free blocks.
2. The largest free block is order 6 (256 KiB). An order-9 request (2 MiB) fails despite 257 MiB free: external fragmentation in physical memory.

$$
F = 1 - \frac{1 + P/2^{o}}{B} = 1 - \frac{1 + 65796/512}{37985} \approx 0.997
$$
*The fragmentation index from mm/vmstat.c for order o = 9, with P free pages and B free blocks (the kernel computes it in integer thousandths: 997).*

Read the formula like this. $P/2^o$ is how many order-o blocks the free pages would make if they were all in one piece: 65,796 / 512 is about 128.5. Add 1 and divide by B, the number of free blocks actually present: 129.5 / 37,985 is about 0.0034, so F is about 0.997. When there is little free memory, $P/2^o$ is small and so is B, the ratio is close to 1 and F is close to 0. When the free pages could make plenty of order-o blocks but are scattered over far more small blocks, B dwarfs the top and F approaches 1. So near 0 the failure is a lack of memory; near 1 it is fragmentation.

The `extfrag_threshold` sysctl, a kernel tunable under /proc/sys/vm (default 500), uses this: the kernel will not compact a zone whose index is at or below the threshold and reclaims instead, freeing pages by dropping file cache or swapping out unused data. Here 997 says compaction, which moves pages to rebuild contiguous blocks. To make that possible, the kernel groups pages by mobility into page blocks (2 MiB on x86-64), so movable pages are not scattered among unmovable kernel pages. `compaction_proactiveness` (default 20) also compacts in the background, and recent kernels add `defrag_mode`, which makes the page allocator try harder to keep high-order blocks and is best enabled right after boot.

> **key:** Fix the layer the numbers point at. Slack inside pages (active over allocated) needs objects moved or lifetimes grouped. Unused resident pages (resident over active) need purging or decay. Missing high-order physical blocks need compaction. Reaching for the wrong tool spends CPU and changes nothing.

**Quiz:** A Redis instance reports mem_fragmentation_ratio 2.1, with used_memory 4 MB and RSS 8.4 MB. What should you do?
A. Probably nothing: 4.4 MB of absolute overhead is small and includes code and libraries
B. Enable activedefrag immediately
C. Restart the instance to reset fragmentation
D. Lower dirty_decay_ms to 0

*Answer:* A. Probably nothing: 4.4 MB of absolute overhead is small and includes code and libraries. The Redis docs warn that a high ratio with only a few megabytes of difference is not an issue: the ratio also counts code, shared libraries and stacks, which dominate a small instance. Check allocator_frag_bytes before acting.

**Quiz:** Why can Mesh return memory from a C++ program without updating any pointers?
A. It copies objects to new addresses and patches pointers found by scanning the stack
B. It only frees pages that have no live objects
C. It merges two physical pages whose live objects sit at different offsets and maps both virtual pages to one
D. It relies on the kernel's compaction to move pages

*Answer:* C. It merges two physical pages whose live objects sit at different offsets and maps both virtual pages to one. Objects keep their virtual addresses and offsets. Only the virtual-to-physical mapping changes: two virtual pages share one physical page whose slots now hold both sets of objects. Scanning for pointers is impossible in C/C++ because pointers can be hidden or disguised.

**Quiz:** A host has 30 GiB free, but 2 MiB transparent huge page allocations keep falling back, and the order-9 fragmentation index is 980. Which statement is right?
A. The host is out of memory; add RAM
B. The free memory is scattered in small blocks; compaction, not reclaim, is the useful response
C. Raising extfrag_threshold to 990 will make compaction run more often
D. buddyinfo will show many free order-9 blocks

*Answer:* B. The free memory is scattered in small blocks; compaction, not reclaim, is the useful response. An index near 1000 means the request fails because of fragmentation, not a lack of memory. Direct compaction runs only when the index is above extfrag_threshold, so raising the threshold to 990 would suppress compaction here. If order-9 blocks were free, the index would not apply (the request would succeed).

## Lesson 7: Lab: fragment a heap on purpose, measure it, fix it

Time to make fragmentation happen in a process you control and read it with the allocator's own numbers. The plan: allocate a million small objects, kill 90% of them at random, and see what purging returns; read glibc's statistics and what `malloc_trim` can do; then add threads and watch arenas multiply memory.

The runs use jemalloc 5.3.0 built from source on an 18-core arm64 macOS machine with 16 KiB pages. glibc malloc is Linux-only, so its program is shown but was **not run**, and its expected result is computed from glibc's source instead.

**Predict:** With 16 KiB pages, jemalloc puts 64-byte objects in one-page slabs of 256 slots. After a random 90% of 1,000,000 objects are freed, how much will purging all arenas return?

*Answer:* **Nothing.** A slab empties only if all 256 of its objects died: $0.9^{256} \approx 2 \times 10^{-12}$, so out of a few thousand slabs, none empties. Live data drops by 90% while active pages stay put. This is the page-pinning model from the pages, arenas and purging lesson, with k = 256; on x86-64 Linux with 4 KiB pages a 64-byte slab has 64 slots, and $0.9^{64} \approx 0.0012$, so only about 18 of 15,625 slabs empty, still next to nothing.

```
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <jemalloc/jemalloc.h>   /* built with --with-jemalloc-prefix=je_ */
#define N 1000000
static void *p[N]; static int idx[N]; static uint64_t s = 42;

static size_t get(const char *k) { size_t v, n = sizeof v; je_mallctl(k, &v, &n, NULL, 0); return v; }
static void show(const char *tag) {
    uint64_t e = 1; size_t n = sizeof e; je_mallctl("epoch", &e, &n, &e, n);
    printf("%-18s allocated %5.1f  active %5.1f  resident %5.1f MiB\n", tag,
        get("stats.allocated") / 1048576.0, get("stats.active") / 1048576.0,
        get("stats.resident") / 1048576.0);
}
int main(int argc, char **argv) {
    int oldest = argc > 1;                      /* any argument: free in allocation order */
    for (int i = 0; i < N; i++) { p[i] = je_malloc(64); memset(p[i], 1, 64); idx[i] = i; }
    show("1M x 64 B live");
    for (int i = N - 1; i > 0 && !oldest; i--) {             /* Fisher-Yates, fixed seed */
        s ^= s << 13; s ^= s >> 7; s ^= s << 17;
        int j = s % (i + 1), t = idx[i]; idx[i] = idx[j]; idx[j] = t;
    }
    for (int i = 0; i < N / 10 * 9; i++) je_free(p[idx[i]]);  /* 90% die */
    show(oldest ? "oldest 90% freed" : "random 90% freed");
    je_mallctl("arena.4096.purge", NULL, NULL, NULL, 0);      /* 4096 = MALLCTL_ARENAS_ALL */
    show("after purge");
}
```
*Build: `cc -O2 -I je/include show_frag.c je/lib/libjemalloc.a`, where je/ is the local install prefix. On Linux with a normal jemalloc build, drop the je_ prefix and link with -ljemalloc: the program calls mallctl, so preloading the library alone is not enough.*

**Animation: Measured: 1,000,000 objects of 64 B in jemalloc (MiB)**
1. All objects live: 61.1 MiB allocated, 61.1 active, 66.4 resident (metadata and base on top).
2. A random 90% freed: allocated falls to 6.2 MiB but active stays 61.1. active / allocated = 9.92, the slack inside slabs that still hold live objects.
3. Purge all arenas: nothing changes. No slab is empty, so there are no dirty pages to purge. Identical in 3 of 3 runs.
4. Control: free the oldest 90% instead (allocation order). Whole slabs empty, active drops to 6.2, and the purge takes resident from 66.4 to 11.5 MiB.

Read it with the two jemalloc ratios from the pages, arenas and purging lesson. `active / allocated` went from 1.00 to 9.92: that is page slack, memory pinned by survivors, and purging cannot touch it. `resident / active` stayed near 1.09, so there were no idle dirty pages to purge. The control run shows the purge works fine when whole slabs empty. The macOS allocator behaved the same way: after random frees its physical footprint stayed at about 73.9 MiB; after freeing the oldest 90% it fell to about 26 MiB. Read the footprint there, not RSS: RSS stayed at 74 MiB in both runs, since macOS marks freed pages reusable instead of unmapping them.

glibc reports the same layers in different words. `mallinfo2()` (glibc 2.33 and later; the older `mallinfo` uses int fields that can wrap) returns totals summed over **all arenas** (the man page's note that it covers only the main arena is out of date: `__libc_mallinfo2` in malloc.c loops over every arena):

- `uordblks`: bytes in in-use allocations, the live layer.
- `fordblks`: bytes in free chunks the arena still holds (`malloc_trim` may already have returned some of their pages to the kernel), the fragmentation layer.
- `arena`: bytes obtained other than by `mmap`, in use plus free.
- `hblkhd`: bytes in large blocks that got their own `mmap`.
- `keepcost`: free space at the top of the main heap that `malloc_trim` could release.

`malloc_info(0, stream)` prints XML with one `<heap>` element per arena, so it shows which arena holds the free space. RSS comes from `/proc/self/statm` or `/proc/self/smaps_rollup`.

```
#define _GNU_SOURCE
#include <gnu/libc-version.h>
#include <malloc.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#define N 1000000
static void *p[N]; static int idx[N]; static uint64_t s = 42;

static void show(const char *tag) {
    struct mallinfo2 m = mallinfo2();                 /* summed over all arenas */
    long pages = 0, res = 0; FILE *f = fopen("/proc/self/statm", "r");
    if (f) { if (fscanf(f, "%ld %ld", &pages, &res) != 2) res = 0; fclose(f); }
    printf("%-18s uordblks %5.1f  fordblks %5.1f  arena %5.1f MiB  keepcost %zu  RSS %5.1f MiB\n",
        tag, m.uordblks / 1048576.0, m.fordblks / 1048576.0, m.arena / 1048576.0,
        m.keepcost, res * (double)sysconf(_SC_PAGESIZE) / 1048576.0);
}
int main(void) {
    printf("glibc %s\n", gnu_get_libc_version());
    for (int i = 0; i < N; i++) { p[i] = malloc(64); memset(p[i], 1, 64); idx[i] = i; }
    show("1M x 64 B live");
    for (int i = N - 1; i > 0; i--) {                /* same shuffle as the jemalloc run */
        s ^= s << 13; s ^= s >> 7; s ^= s << 17;
        int j = s % (i + 1), t = idx[i]; idx[i] = idx[j]; idx[j] = t;
    }
    for (int i = 0; i < N / 10 * 9; i++) free(p[idx[i]]);
    show("random 90% freed");
    printf("malloc_trim returned %d\n", malloc_trim(0));
    show("after malloc_trim");
    malloc_info(0, stdout);                          /* XML: one <heap> per arena */
}
```
*Not run (needs Linux and glibc). Same workload and shuffle as the jemalloc run; prints the glibc version first, because malloc's behavior changes between releases.*

What will `malloc_trim(0)` give back? Its man page says that since glibc 2.8 it frees memory in all arenas and in all chunks with whole free pages. The source (`mtrim` in malloc.c) walks the free lists that can hold page-sized chunks and calls `madvise(MADV_DONTNEED)` on every page-aligned page that lies entirely inside a free chunk. We modelled that rule: `malloc(64)` takes an 80-byte chunk (64 bytes plus an 8-byte header, rounded to 16), freed neighbours coalesce, 4 KiB pages. Over 3 random seeds, only 60 to 70 of 19,531 pages (0.31% to 0.36%) lie inside free runs. A model, not a measurement, but the conclusion matches jemalloc: trimming returns free pages, and random deaths leave almost none.

Now threads. Each arena is a separate heap, so memory one thread's arena frees cannot serve another arena. On Linux, glibc hands threads extra arenas up to a limit, recalled from *Stack vs heap, virtual memory, paging and TLB* (on 64-bit, 8 per core through glibc 2.43; since glibc 2.44, the larger of 8 and the number of online cores, so 18 rather than 144 on an 18-core machine). `MALLOC_ARENA_MAX=2` or `GLIBC_TUNABLES=glibc.malloc.arena_max=2` caps it. jemalloc's knob is `narenas` (default four per CPU, 72 here), set with `MALLOC_CONF=narenas:2` (`JE_MALLOC_CONF` for this prefixed build).

The program: 32 threads, each doing 8 bursts of 32,768 objects of 16 to 256 bytes and keeping 1 in 64 forever.

```
#include <pthread.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#ifdef USE_JE                      /* jemalloc 5.3.0 built with prefix je_ */
#include <jemalloc/jemalloc.h>
#define malloc je_malloc
#define free je_free
#endif
#define T 32
#define ROUNDS 8
#define K 32768                    /* objects per burst */

static void *worker(void *arg) {
    uint64_t s = 1234567 + (long)arg * 7919;
    void **p = malloc(K * sizeof *p);
    for (int r = 0; r < ROUNDS; r++) {
        for (int i = 0; i < K; i++) {                /* burst: K objects of 16..256 B */
            s ^= s << 13; s ^= s >> 7; s ^= s << 17;
            size_t n = 16 + s % 241;
            p[i] = malloc(n); memset(p[i], 1, n);
        }
        for (int i = 0; i < K; i++)
            if (i % 64 != 0) free(p[i]);             /* 1 in 64 survives forever */
    }
    return NULL;
}
void print_stats(void);   /* jemalloc: purge + stats.*; glibc: statm RSS + malloc_info */

int main(void) {
    struct timespec a, b; pthread_t th[T];
    clock_gettime(CLOCK_MONOTONIC, &a);
    for (long t = 0; t < T; t++) pthread_create(&th[t], NULL, worker, (void *)t);
    for (int t = 0; t < T; t++) pthread_join(th[t], NULL);
    clock_gettime(CLOCK_MONOTONIC, &b);
    printf("%.0f ms\n", (b.tv_sec - a.tv_sec) * 1e3 + (b.tv_nsec - a.tv_nsec) / 1e6);
    print_stats();
}
```
*Run with -DUSE_JE as `./a.out` and `JE_MALLOC_CONF=narenas:2 ./a.out`. On Linux with glibc (not run): build without USE_JE and compare `./a.out` with `MALLOC_ARENA_MAX=2 ./a.out`.*

**Animation: Measured: 32 threads, resident after purge by arena count (MiB)**
1. Threads run at once. Median of 5 runs: 151, 151, 133, 110, 110 MiB (default ranged 136 to 192 over 11 runs). Run time 17 to 20 ms down to 8 arenas, 23 to 25 ms at 2, 37 ms at 1.
2. Same program with each burst waiting its turn on a condition variable (variant not shown), so peaks never overlap: 191.5, 119.2, 71.3, 42.1, 37.3 MiB (3 runs each). Each arena keeps the pages its own threads' survivors pin.

What the runs show. With threads running at once, cutting 72 arenas to 2 cut resident memory by about a quarter and cost about 5 ms on a 20 ms run; 1 arena was no smaller and nearly twice as slow. When bursts took turns, the gap became 4.5x, because each thread had an arena of its own, so space one thread freed could not serve the next thread's burst. One more run shows where the speed comes from: with 2 arenas and the thread cache off (`tcache:false`), the same work took about half a second (477 to 513 ms over 9 runs, including a recheck), since every call went to a shared arena and its locks. In this run the thread cache hid most of the contention that more arenas are meant to avoid.

> **warn:** These numbers belong to this program on 18 cores with 16 KiB pages. glibc arenas, jemalloc arenas and macOS's allocator differ in detail, and a real server's mix of sizes and lifetimes will give its own curve. Run the experiment on your workload before copying a setting.

> **key:** The debugging loop: read live (allocated or uordblks), held (active in jemalloc; arena plus hblkhd in glibc), and resident (RSS) together. If resident stays far above live after a purge or trim, survivors pin memory: change placement or lifetimes (on glibc judge by RSS, since `malloc_trim` releases pages inside the heap without shrinking `arena`). If resident is far above held, purge or trim. If many threads, try fewer arenas or another allocator such as jemalloc, and measure both memory and time.

**Quiz:** A glibc service after a peak: uordblks 0.5 GiB, arena 4.0 GiB, fordblks 3.5 GiB, keepcost 2 MiB, and the free space is spread in small chunks between live ones. What can malloc_trim(0) close?
A. Nearly all 3.5 GiB, because fordblks counts free memory
B. Only whole free pages inside free chunks plus the top: little here, since free space is in small chunks
C. Nothing, because malloc_trim only works on the main arena
D. All of it, if MALLOC_ARENA_MAX is set to 1 first

*Answer:* B. Only whole free pages inside free chunks plus the top: little here, since free space is in small chunks. malloc_trim madvises whole pages that lie inside free chunks and trims the top (keepcost, 2 MiB here). Free space scattered in chunks smaller than a page contains no whole page, so it stays. Since glibc 2.8 it covers all arenas, and capping arenas later does not move existing objects.

**Quiz:** A 64-thread service on glibc has RSS growing with thread count while allocated bytes stay flat. What is the best next experiment?
A. Rerun with MALLOC_ARENA_MAX=2 (or 4) and compare RSS and latency
B. Call malloc_trim(0) after every request
C. Set M_MMAP_THRESHOLD to 0 so every allocation uses mmap
D. Switch to 2 MiB transparent huge pages

*Answer:* A. Rerun with MALLOC_ARENA_MAX=2 (or 4) and compare RSS and latency. Growth with threads while live data is flat points at per-arena memory. Capping arenas tests that directly; measure latency too, since fewer arenas means more lock contention. Trimming per request costs system calls and cannot free pinned pages, forcing mmap turns every allocation into a system call and a page-sized mapping, and huge pages raise the cost of each pinned page.

## Sources

- [Johnstone and Wilson, The Memory Fragmentation Problem: Solved? (ISMM 1998)](https://www.cs.tufts.edu/~nr/cs257/archive/paul-wilson/fragmentation.pdf)
- [jemalloc manual (size classes, arenas, tcache, decay, stats)](https://jemalloc.net/jemalloc.3.html)
- [Powers et al., Mesh: Compacting Memory Management for C/C++ Applications](https://arxiv.org/abs/1902.04738)
- [Gorman, Understanding the Linux Virtual Memory Manager, ch. 6 Physical Page Allocation](https://www.kernel.org/doc/gorman/html/understand/understand009.html)
- [mallopt(3), Linux man-pages (M_TRIM_THRESHOLD, M_MMAP_THRESHOLD, M_ARENA_MAX)](https://man7.org/linux/man-pages/man3/mallopt.3.html)
- [malloc_trim(3), Linux man-pages](https://man7.org/linux/man-pages/man3/malloc_trim.3.html)
- [Redis docs: INFO command (memory fragmentation fields)](https://redis.io/docs/latest/commands/info/)
- [Redis docs: Memory optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
- [redis.conf: active defragmentation settings](https://github.com/redis/redis/blob/unstable/redis.conf)
- [Linux docs: /proc filesystem (buddyinfo, pagetypeinfo)](https://docs.kernel.org/filesystems/proc.html)
- [Linux docs: vm sysctls (extfrag_threshold, compaction_proactiveness)](https://docs.kernel.org/admin-guide/sysctl/vm.html)
- [Linux mm/vmstat.c (fragmentation index)](https://github.com/torvalds/linux/blob/master/mm/vmstat.c)
- [Wilson, Johnstone, Neely and Boles, Dynamic Storage Allocation: A Survey and Critical Review (1995)](https://www.cs.northwestern.edu/~pdinda/icsclass/doc/dsa.pdf)
- [Maas et al., Learning-based Memory Allocation for C++ Server Workloads (ASPLOS 2020)](https://research.google/pubs/learning-based-memory-allocation-for-c-server-workloads/)
- [mallinfo(3), Linux man-pages (mallinfo2 fields)](https://man7.org/linux/man-pages/man3/mallinfo.3.html)
- [malloc_info(3), Linux man-pages](https://man7.org/linux/man-pages/man3/malloc_info.3.html)
- [GNU C Library manual: Memory Allocation Tunables (arena_max, arena_test)](https://sourceware.org/glibc/manual/latest/html_node/Memory-Allocation-Tunables.html)
- [glibc malloc/malloc.c (mtrim, request2size, mallinfo2), read-only mirror](https://github.com/bminor/glibc/blob/master/malloc/malloc.c)
- [jemalloc 5.3.0 release (source built for the lab)](https://github.com/jemalloc/jemalloc/releases/tag/5.3.0)
- [glibc 2.44 release source (malloc/arena.c arena limit)](https://ftp.gnu.org/gnu/glibc/glibc-2.44.tar.xz)
