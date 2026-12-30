# jemalloc, mimalloc and tcmalloc internals

How three production allocators turn size classes and caches into fast, scalable malloc: jemalloc's arenas and extents, mimalloc's per-page free lists, tcmalloc's per-CPU slabs and its hugepage-aware page heap.

Concurrency and memory · Advanced · 8 lessons · about 118 minutes · https://devdump.katkode.com/courses/jemalloc-mimalloc-tcmalloc

Why it matters: Production allocators combine size classes, thread caches and anti-fragmentation.

Prerequisites: [Thread caches and magazines](https://devdump.katkode.com/courses/thread-caches-magazines.md), [Memory fragmentation: why freed memory stays used](https://devdump.katkode.com/courses/memory-fragmentation.md)

## What you will learn

- Map jemalloc, mimalloc and tcmalloc onto one skeleton: size classes, local cache, shared middle, page back-end
- Compute jemalloc slab sizes and trace how a freed large extent is coalesced and reused
- Trace mimalloc's free, local_free and thread_free lists through local and cross-thread frees
- Explain how tcmalloc's per-CPU slab header and cached slab pointer make push and pop one rseq commit
- Route a page-heap request through Temeraire and say where its slack goes
- Explain how Temeraire's filler, HugeCache and subrelease trade RAM against hugepage coverage
- Read jemalloc, mimalloc and tcmalloc statistics by layer and tune each one's return-to-OS knob

## Lesson 1: One skeleton, three allocators: size classes and caches

A general-purpose `malloc` has to serve requests from 8 bytes to gigabytes, from one thread or hundreds, and it never knows what the program will do next. Three open-source allocators are common drop-in replacements for the C library's: **jemalloc**, **mimalloc** (from Microsoft Research) and **tcmalloc** (from Google). Linking one in changes nothing in your code, yet it can change throughput, tail latency and resident memory, though preloading cannot reach a statically linked binary and glibc-only calls such as `malloc_trim` stop having any effect.

From the prerequisites you already know the two forces they balance. A **thread cache** (or magazine) lets most calls skip shared, locked state, but every cached object is memory nobody is using. **Fragmentation** is memory the allocator holds but cannot use for the request at hand: *internal* (rounding a request up) and *external* (free space split into unusable pieces).

This course shows that the three allocators share one skeleton and differ in a few precise decisions. Learn the skeleton first and each allocator becomes a short list of differences; even glibc's malloc, the default these replace on Linux, fits it, with a per-thread cache since version 2.26 and up to 8 arenas per core on 64-bit systems, a cap that `MALLOC_ARENA_MAX` lowers.

**Animation: The shared skeleton, and what each allocator calls its layers**
1. Four layers sit between your call and the kernel. Each layer is slower and more shared than the one to its left, and each one exists to make the layer to its left rarer.
2. The common case: round the size to a class, pop a cached object from the local cache, return. No lock, no atomic read-modify-write, a handful of instructions.
3. A miss moves a whole batch from the shared middle, which may carve new pages from the back-end, which may ask the OS. Freeing runs the same path in reverse when a cache overflows.
4. jemalloc: a per-thread tcache in front of one of many arenas; each arena has a locked bin per size class and manages page extents, purging unused pages after a decay time.
5. mimalloc: no separate cache layer. Each thread owns pages, and each page keeps its own free lists; other threads hand objects back with one atomic push.
6. tcmalloc: a per-CPU (or legacy per-thread) cache, a middle-end of transfer cache plus central free list per size class, and a hugepage-aware page heap.

**Size classes** come first. Instead of tracking every possible size, the allocator keeps a fixed menu and rounds each request up to the next entry. Objects of one class can be packed side by side in a run of pages, so the allocator needs no per-object header to know an object's size: the size is a property of the page or span the object sits in.

jemalloc's manual states its rule (64-bit, 4 KiB pages, 16-byte quantum). The quantum is the alignment malloc must guarantee on that platform, 16 bytes, and it is also the step between the smallest classes. The rule: tiny class 8, then multiples of 16 up to 128, then **four classes per doubling**: 160, 192, 224, 256, then 320, 384, 448, 512, and so on. mimalloc's bins follow the same four-per-doubling shape in machine words. tcmalloc instead uses a hand-tuned table chosen to minimize measured waste, so its spacing is irregular (for example 144, 176, 208, then later 3456, 4096, 4736).

Why those spacings matter: with $n$ classes per doubling the worst rounding waste approaches $1/(n+1)$, so four per doubling gives the 20 percent bound that jemalloc's manual states. The *Memory fragmentation* course derives that bound; here we only compare the three tables.

The rounding also has to be fast, because it runs on every call. None of the three searches its table. jemalloc keeps a byte array, `sz_size2index_tab`, for sizes up to 4 KiB, indexed by `(size + 7) >> 3`, and computes larger classes from the position of the highest set bit. tcmalloc indexes its `class_array_` by `(size + 7) / 8` up to 1,024 bytes and by `(size + 127 + 120 x 128) / 128` up to `kMaxSize`. mimalloc skips the class entirely for requests up to 1,024 bytes: its per-thread heap's `pages_free_direct` array, indexed by `(size + 7) >> 3`, points straight at a page with free blocks of the right size.

```
// malloc(200): one shift and one load in each allocator
jemalloc:  sz_size2index_tab[(200 + 7) >> 3]   // entry 25: the 224-byte class
tcmalloc:  class_array_[(200 + 7) / 8]         // entry 25: the 208-byte class
mimalloc:  heap->pages_free_direct[(200 + 7) >> 3]  // entry 25: a page of 224-byte blocks

// tcmalloc above 1,024 bytes: 128-byte steps continue the same array
// malloc(3000): (3000 + 127 + 15360) / 128 = 144, the entry for class 3456
```
*Tables are filled once at startup, so the fast path never loops. Simplified: each allocator wraps these lines in checks for its own limits.*

**Animation: Bytes wasted by rounding the same request**
1. malloc(200): jemalloc and mimalloc round to 224 (24 B wasted, 10.7 percent). tcmalloc has a 208-byte class, so it wastes only 8 B.
2. malloc(520): 640 for jemalloc and mimalloc (120 B, 18.8 percent, close to the 20 percent bound). tcmalloc's table has 576, wasting 56 B.
3. malloc(3000): now the irregular table loses. jemalloc and mimalloc have 3072 (72 B); tcmalloc's next class is 3456, wasting 456 B (13.2 percent).
4. malloc(4100): just past 4096, the worst spot for regular spacing. jemalloc and mimalloc jump to 5120 (1020 B, 19.9 percent); tcmalloc's 4736 wastes 636 B.

> **tip:** Numbers above assume x86-64 defaults: jemalloc with 4 KiB pages and a 16-byte quantum, tcmalloc's default 16-byte-aligned table for its default 8 KiB pages, and a release build of mimalloc. Other builds use other tables.

**Predict:** A request for 24 bytes: mimalloc counts sizes in 8-byte words, so 24 bytes is exactly 3 words. Does mimalloc hand back a 24-byte block?

*Answer:* No, it hands back 32 bytes, like the other two. `malloc` must return memory aligned for any type, which is 16 bytes on x86-64. mimalloc's bin function rounds sizes of up to 8 words to an even number of words when the maximum alignment is two words, so 3 words become 4. All three allocators waste 8 bytes here (25 percent): small requests pay the most for alignment.

> **key:** Every production allocator is the same four layers: size classes, a lock-free local fast path (a thread or CPU cache, or in mimalloc the thread's own pages), a shared per-size-class middle, and a page-level back-end that talks to the OS. The interesting differences are *who owns the local cache* (thread, CPU, or page), *how objects freed by another thread get home*, and *when idle pages go back to the OS*.

**Quiz:** Why can a size-class allocator answer free(p) without a header word in front of each object?
A. The C standard requires callers to pass the size to free
B. All objects in one page or span share a size class, so the allocator finds the page's metadata from the address and reads the class there
C. The allocator scans its free lists until it finds the neighbour of p
D. Each object stores its size in its last 8 bytes

*Answer:* B. All objects in one page or span share a size class, so the allocator finds the page's metadata from the address and reads the class there. Segregating by size means size is a property of the container. jemalloc looks up the extent for the address, tcmalloc consults its pagemap radix tree, and mimalloc computes the page from the address. C's free does not take a size (C23's free_sized and C++ sized delete can pass one as an optimization).

**Quiz:** A service mostly allocates 4,100-byte buffers. Which statement is right?
A. Rounding waste is under 1 percent with any of the three allocators
B. tcmalloc wastes the most because its classes are irregular
C. Size classes only affect objects smaller than 1 KiB
D. jemalloc and mimalloc round to 5,120 and waste about 20 percent; tcmalloc's default table rounds to 4,736

*Answer:* D. jemalloc and mimalloc round to 5,120 and waste about 20 percent; tcmalloc's default table rounds to 4,736. 4,100 is just above 4,096, the worst spot for four-classes-per-doubling spacing: the next class is 5,120. tcmalloc's tuned table happens to have 4,736 (636 bytes wasted). Irregular tables win or lose depending on the size; at 3,000 bytes tcmalloc was the worst.

## Lesson 2: jemalloc: arenas, tcache, bitmap slabs and decay purging

jemalloc attacks lock contention with **arenas**: independent allocators, each with its own locks, bins and pages. A thread is bound to one arena, so threads on different arenas never contend. The default maximum, `opt.narenas`, is **four times the number of CPUs** (one if there is a single CPU): a 16-CPU machine gets up to 64 arenas.

Which arena does a new thread get? In the source (`arena_choose_hard`), a thread's first allocation scans the arenas: if one has no threads it takes it, if an uninitialized slot remains it creates a new arena there, and once all exist it picks the first arena with the fewest bound threads.

**Animation: Binding threads to arenas (toy setting: narenas = 3)**
1. Arena 0 always exists. The main thread binds to it. Arenas 1 and 2 are slots that have not been created yet.
2. T1 arrives. Arena 0 already has a thread and slot 1 is empty, so jemalloc creates arena 1 for T1.
3. T2 gets a brand-new arena 2 the same way. With narenas threads or fewer, every thread has a private arena and no arena lock is ever shared.
4. T3: all arenas exist and all have 1 thread. The scan keeps the first arena with the strictly lowest count, so T3 shares arena 0.
5. T4: arena 0 has 2, arena 1 has 1, arena 2 has 1. Arena 1 is the first with the minimum, so T4 joins it. Load stays balanced by thread count, not by bytes.

Inside an arena, every small size class has a **bin**: a mutex, a current slab (a run of pages cut into equal slots for that class, described below) and a heap of non-full slabs, a priority queue that hands out the oldest, lowest-addressed slab first. In front of the arena each thread has a **tcache** (short for thread cache) (`opt.tcache`, on by default) holding stacks of cached pointers per size class up to `opt.tcache_max`, **32 KiB** by default. A hit pops a pointer without any lock. A miss takes the bin's lock once and fills a batch; an overflow flushes a batch back.

Small classes (below 4 pages, so up to 14 KiB with 4 KiB pages: four pages is 16 KiB, and with four classes per doubling the classes between 8 and 16 KiB are 10, 12, 14 and 16 KiB, so 14 KiB is the last one below it) live in **slabs**: a page-aligned run of pages split into equal regions, plus a **bitmap** with one bit per region. Larger classes get their own page-aligned **extent** each; an extent is jemalloc's name for any contiguous run of pages it manages, and a slab is one kind of extent.

How many pages per slab? jemalloc's size-class generator (`src/sc.c`) picks the **smallest whole number of pages that the region size divides exactly**, so the slab has zero tail waste. That is the least common multiple of the page size and the region size:

$$
\text{slab bytes} = \operatorname{lcm}(4096,\ s), \qquad \text{regions} = \frac{\operatorname{lcm}(4096,\ s)}{s}
$$
*s = 48 gives 12,288 bytes: 3 pages holding 256 regions. s = 80 gives 5 pages, s = 112 gives 7 pages (256 regions each), and s = 2,560 gives 5 pages holding 8 regions.*

**Animation: A 2,560-byte slab: 5 pages, 8 regions, one bitmap**
1. lcm(4096, 2560) = 20,480 bytes = 5 pages, exactly 8 regions. A 0 bit means the region is free. The slab's metadata lives outside the slab, so all 20,480 bytes are usable.
2. Three mallocs. Each one finds the first unset bit, sets it and returns slab base + index x 2,560. Regions 0, 1, 2 are now in use.
3. free(base + 2,560): the offset divided by 2,560 gives index 1, so bit 1 is cleared. A hole now sits in the middle.
4. The next malloc again takes the first unset bit: index 1. Reusing low addresses first keeps live data packed toward the start of the slab, so the tail is more likely to stay untouched.
5. When all 8 bits are set the slab is full and leaves the bin. The bin then takes a non-full slab from its heap, which prefers the oldest slab and then the lowest address.

Objects freed by a *different* thread go into the freeing thread's tcache first. When that tcache flushes, jemalloc groups the pointers by the arena that owns each slab and takes **that** arena's bin lock to clear the bits. So cross-thread frees are cheap per call but eventually touch the owner's locked bin.

Freed pages go back to the OS gradually. The *Memory fragmentation* course explains dirty, muzzy and clean pages and what `MADV_DONTNEED` and `MADV_FREE` do; jemalloc's version is two timers. A dirty page is purged after about `opt.dirty_decay_ms` (default **10 seconds**). `opt.muzzy_decay_ms` governs the lazy `MADV_FREE` stage, and its default of 0 means decayed pages go straight to clean.

The purge rate follows a smooth S-shaped curve, the smootherstep polynomial $6t^5 - 15t^4 + 10t^3$, where $t$ is the fraction of the decay time that has passed: it rises from 0 to 1 with zero slope at both ends, so a burst of frees does not become a burst of system calls.

**Animation: Share of a burst of dirty pages jemalloc still keeps**
1. Default 10 s: the source weights the backlog of recently dirtied pages by a smootherstep table. Simplified model: 89.6 percent is still kept at 2.5 s, 50 percent at 5 s, 10.4 percent at 7.5 s, none at 10 s.
2. 1 s decay returns memory fast, but a program that frees and reallocates every few seconds now pays page faults to get the same memory back.
3. 30 s decay keeps memory around for bursty workloads. Resident memory stays near the recent peak for half a minute, which looks like a leak on dashboards.

> **warn:** Without `background_thread`, purging runs inside your application threads as they call into jemalloc, which adds to their tail latency, and an inactive application delays purging. jemalloc's tuning guide suggests `background_thread:true` where extra jemalloc-managed threads are acceptable.

So far everything was small. Requests above the largest small class (14 KiB with 4 KiB pages) are **large**: the classes continue four per doubling (16, 20, 24, 28, 32, 40 KiB and so on) and each large allocation gets an extent of its own, one page bigger than the class by default (`opt.cache_oblivious`, which the manual says avoids page-aligning every large object, a layout that can harm CPU cache use). Requests above `opt.oversize_threshold`, **8 MiB** by default, go to a dedicated arena so that huge allocations do not share extents with small ones.

Freed extents are cached, not unmapped. Each arena keeps three extent caches by state: **dirty** (just freed), **muzzy** (purged lazily) and **retained** (no physical memory, address range kept). A new extent is looked for in the dirty cache first, then muzzy, then retained, and only then does jemalloc map fresh memory.

Within one cache, free extents sit in bins by size, each bin a heap ordered by age (a serial number) and then address. `eset_first_fit` takes the **oldest, lowest-addressed extent that is big enough**, scanning upward from the request's size, and splits off what the request does not need. Old, low extents are reused first, so young, high ones are the ones left to decay.

Two rules limit the damage that splitting does. From the dirty cache, jemalloc will not split an extent more than 64 times larger than the request (`opt.lg_extent_max_active_fit`, default 6), so a small request cannot carve up a big free extent. And a freed **large** extent is merged at once with free neighbours in the same cache, forward and then backward (`extent_try_coalesce`), while smaller freed extents, which are mostly slabs, delay merging because they are likely to be reused soon.

**Animation: A large free merges with its dirty neighbour, then is split again**
1. X is a 16 KiB large allocation, so its extent is 20 KiB: pages 0 to 4, counting the extra cache-oblivious page. Pages 5 to 9 are a 20 KiB dirty extent freed earlier. Z is live. Assume tcache:false; by default the tcache would catch these 16 KiB frees.
2. free(X): its extent goes to the dirty cache and is merged at once with the free extent to its right, because large extents coalesce eagerly. Pages 0 to 9 are now one 40 KiB dirty extent; nothing was returned to the OS.
3. malloc(16 KiB) needs a 20 KiB extent again. First fit finds the 40 KiB one (well under 64 times the request), takes its low 5 pages and puts the 20 KiB remainder back in the dirty cache.
4. If nobody reuses the remainder before dirty_decay_ms runs out, it is purged. With opt.retain it becomes retained: still reserved address space, but no RAM.

What does a purge leave behind? With `opt.retain`, jemalloc keeps the purged range as **retained** virtual memory instead of calling `munmap`, and reuses it before mapping anything new. The manual says this is on by default on 64-bit Linux, whose virtual-memory allocator otherwise leaves semi-permanent holes in the address map. The build configuration also turns it on for macOS, which is why the lab in lesson 8 shows retained bytes there. `stats.retained` reports these bytes: they count toward virtual size, not RAM, which is why a jemalloc process can show a large VSS and a small RSS.

**Quiz:** Using jemalloc's rule, how big is the slab for the 96-byte class with 4 KiB pages?
A. 3 pages, 128 regions, no waste
B. 1 page, 42 regions, 64 bytes wasted
C. 2 pages, 85 regions
D. 96 pages, 4,096 regions

*Answer:* A. 3 pages, 128 regions, no waste. lcm(4096, 96) = 12,288 bytes = 3 pages, and 12,288 / 96 = 128 regions exactly. A 1-page slab would leave 4096 - 42 x 96 = 64 bytes unusable; jemalloc avoids that by growing the slab until the region size divides it.

**Quiz:** Thread A allocates objects that thread B frees, and the two are bound to different arenas. Where does contention appear?
A. Nowhere, because each thread only ever touches its own arena
B. On every free, because B must lock A's arena per object
C. When B's tcache flushes: the batch is grouped by owning arena and B takes A's bin lock, the same lock A takes to refill
D. Only in the kernel, when pages are purged

*Answer:* C. When B's tcache flushes: the batch is grouped by owning arena and B takes A's bin lock, the same lock A takes to refill. free goes into B's own tcache without a lock, so the per-call cost is low. But the bits live in A's slabs, so the flush must lock A's bin. Batching amortizes that, yet the lock is shared between the producer's refills and the consumer's flushes.

**Quiz:** With default settings and 4 KiB pages, a program frees a 64 KiB large allocation (a 68 KiB extent, counting the extra page) whose right-hand neighbour is a 32 KiB dirty extent, then calls malloc(80 KiB). What happens?
A. jemalloc maps 80 KiB of fresh memory, because freed extents are never reused for a different size
B. The two free extents stay separate until they are purged, so the request still needs a new mapping
C. The free merges them into one 100 KiB dirty extent; the request needs 84 KiB, which is split off its low end, and 16 KiB stays dirty
D. The 64 KiB extent is reused and grown in place into the neighbour's 16 KiB

*Answer:* C. The free merges them into one 100 KiB dirty extent; the request needs 84 KiB, which is split off its low end, and 16 KiB stays dirty. Large extents coalesce eagerly on free, forward and backward, so the dirty cache holds one 100 KiB extent. An 80 KiB request needs 84 KiB with the extra page, and 100 KiB is far below 64 times that, so first fit splits it: the request takes the low 84 KiB and the 16 KiB remainder returns to the dirty cache.

## Lesson 3: mimalloc: three free lists per page

mimalloc's starting observation (Leijen, Zorn and de Moura, Microsoft Research technical report MSR-TR-2019-18): one free list per size class lets a program's consecutive allocations land all over the heap, which hurts locality. Its fix is **free list sharding**: a free list *per mimalloc page*, where a page holds blocks of one size and is usually **64 KiB** for small objects. malloc keeps allocating inside one page until it is exhausted, so things allocated close in time sit close in memory.

The report says that in the compiler for Lean (a theorem prover and functional programming language whose runtime allocates many small objects), replacing a single free list with a free list per page alone gave over 25 percent speedups on some benchmarks with a 1 GiB heap.

Each page then shards its free list once more, into **three lists**:

1. `free`: blocks malloc pops from. Only the owning thread touches it.
2. `local_free`: blocks the owning thread frees. They are *not* pushed onto `free`.
3. `thread_free`: blocks other threads free, pushed with an atomic compare-and-swap (CAS): the processor replaces the list head with the new block only if the head still holds the value the thread read, and otherwise the thread rereads and retries.

Pages belong to one thread's heap, so the owner never needs a lock. Splitting off `local_free` looks pointless until you see what it buys: `free` is guaranteed to run empty after a bounded number of allocations, which forces a visit to the slow path on a regular **cadence**.

**Animation: One mimalloc page with 6 blocks, three free lists**
1. A fresh page: every block is on free. (Simplified: real small pages hold hundreds or thousands of blocks; 64 KiB of 48-byte blocks is 1,365.)
2. The owner mallocs 3 times. Each malloc is one load, one null test and one pop from free. b0, b1, b2 are in use.
3. The owner frees b1. It goes on local_free, not free, with a plain store: no atomics.
4. Another thread frees b0. It cannot touch the owner's lists, so it pushes b0 onto thread_free with one CAS. Threads freeing into different pages never contend.
5. Three more mallocs take b3, b4, b5. free is now empty even though two blocks are reusable: they sit on the other lists.
6. The next malloc finds free empty and takes the slow path: thread_free is swapped out atomically and put in front of local_free, and the combined list becomes free. b0 is returned; b1 waits on free.

```
// Fast paths, after the mimalloc technical report (simplified)
void* malloc_small(size_t n) {               // 0 < n <= 1024
  heap_t*  heap  = tlb;                      // thread-local heap
  page_t*  page  = heap->pages_direct[(n + 7) >> 3];
  block_t* block = page->free;
  if (block == NULL) return malloc_generic(heap, n);  // slow path
  page->free = block->next;
  page->used++;
  return block;
}

void free(void* p) {
  segment_t* seg  = (segment_t*)((uintptr_t)p & ~(SEGMENT_SIZE - 1));
  page_t*    page = &seg->pages[((uintptr_t)p - (uintptr_t)seg) >> seg->page_shift];
  block_t*   b    = (block_t*)p;
  if (thread_id() == seg->thread_id) {       // local free: plain stores
    b->next = page->local_free;
    page->local_free = b;
    page->used--;
  } else {                                   // remote free: one CAS loop
    atomic_push(&page->thread_free, b);
  }
}
```
*One branch on each fast path. The segment is found by masking the pointer, the page by a shift. The report's pages_direct is today's pages_free_direct (lesson 1).*

`free` must find a page's metadata from a bare pointer. In the report's layout (mimalloc v1), pages live in **segments** of 4 MiB aligned to 4 MiB, and the segment header holds the page descriptors. Clearing the low 22 bits of any pointer gives its segment; the offset shifted right by 16 (64 KiB pages) gives the page index.

Worked example: `p = 0x7f3a12c4d3a0`. Masking gives segment `0x7f3a12c00000`; the offset is `0x4d3a0`, and `0x4d3a0 >> 16 = 4`, so `p` is in page 4. Large and huge pages use shift 22, so their index is always 0: one formula with no special case.

Later versions keep the three lists but changed the OS layer: v2 uses 32 MiB segments built from 64 KiB slices, and v3 drops segments for arenas plus a **page map** that maps each arena slice of address space (64 KiB by default) to its page.

**Quiz:** The report prints the segment computation as `(uintptr_t)p & ~(4*MB)`. For `p = 0x7f3a12c4d3a0`, what goes wrong?
A. Nothing, it equals 0x7f3a12c00000
B. It clears only bit 22, giving 0x7f3a1284d3a0, an address in the middle of the segment rather than its start
C. It clears every bit above bit 22
D. It rounds p up to the next segment

*Answer:* B. It clears only bit 22, giving 0x7f3a1284d3a0, an address in the middle of the segment rather than its start. `~(4*MB)` is all ones except bit 22. Masking with it clears one bit, and p happens to have bit 22 set, so the result is 0x7f3a1284d3a0: not even aligned. The intended mask is `~(4*MB - 1)`, which clears the low 22 bits and gives 0x7f3a12c00000. Alignment masks are always size minus one.

The slow path, `malloc_generic`, does all the batched work in one place. It atomically swaps `thread_free` to empty, links those blocks in front of `local_free`, moves the combined list to `free`, frees pages whose blocks are all free, calls an optional deferred-free hook, and if needed takes a fresh page. Because `local_free` guarantees `free` empties regularly, this runs on a predictable cadence even in a loop that frees and reallocates the same block forever. The report's authors use that cadence for deferred reference-count decrements in the Lean and Koka runtimes (Koka is a research functional language from Microsoft Research) and as a deterministic heartbeat.

Remote frees are batched for free as well: the owner collects the whole `thread_free` list with a single atomic swap, however many threads pushed onto it.

**Animation: A cross-thread free in mimalloc**
1. Thread A allocates from its own page by popping free. No atomics are involved.
2. Thread B frees two of those blocks. Each free is a CAS loop on this page's thread_free head, the only contended word, and only for frees into this page.
3. A's free list runs dry. In the slow path A swaps thread_free to NULL in one atomic step and appends both blocks to free: two remote frees cost A one atomic.

One more case: if a page is **full**, mimalloc moves it to a separate full list so the slow path does not rescan it (the report describes a run of the gcc benchmark, the GNU C compiler, from SPEC CPU, the standard processor benchmark suite, with over 18,000 full pages). A remote free into a full page must then tell the owner the page has space again. mimalloc encodes a small state in the low bits of the `thread_free` pointer; in the delayed state the first remote free goes onto the owning heap's delayed-free list instead, and the state then returns to normal, so only one free per page pays that extra cost. That is the report's design. In v3 a full page is usually **abandoned** instead: its thread gives up ownership and the page waits in the arena, where a later free or a search for a fresh page reclaims it (by default only for its original heap). That is why the lab in lesson 8 counts many abandoned pages while every thread is still alive.

> **key:** mimalloc replaces a per-thread cache with ownership: the thread that owns a page allocates and frees into it with plain loads and stores, and everyone else uses a per-page atomic list that the owner drains in batches.

**Quiz:** A loop does `p = malloc(48); free(p);` a billion times on one thread. Without `local_free` (frees pushed straight onto `free`), what would mimalloc lose?
A. The guarantee that the slow path runs regularly, so remote frees and deferred work could wait forever
B. Correctness: blocks would be handed out twice
C. Locality, because blocks would come from other pages
D. Nothing; local_free exists only for debugging

*Answer:* A. The guarantee that the slow path runs regularly, so remote frees and deferred work could wait forever. With one list, the same block is pushed and popped forever and free never empties, so malloc_generic never runs. thread_free would never be collected and deferred-free callbacks would never fire. local_free makes free run dry after a bounded number of allocations.

## Lesson 4: tcmalloc: per-CPU slabs, the middle-end and spans

tcmalloc splits into a **front-end** (a cache with no locks), a **middle-end** that refills it, and a **back-end** (the page heap) that gets memory from the OS. To find which span a freed pointer belongs to, tcmalloc keeps a **pagemap**: a radix tree indexed by page number (the address shifted right by 13 bits for 8 KiB pages) whose leaves point to the span and its size class. Requests above `kMaxSize`, **256 KiB** in the default build, skip the caches and go straight to the page heap.

The front-end began as per-thread caches, hence the name Thread-Caching Malloc. The design doc explains why it moved to **per-CPU** caches: with per-thread caches, total cached memory grows with the thread count, and modern applications can have very large thread counts. A per-CPU cache bounds caching by the number of logical CPUs instead; that is the google/tcmalloc this course follows, which supports Linux only, while the libtcmalloc in gperftools packages is the older per-thread design without Temeraire.

**Animation: tcmalloc's three layers**
1. A thread running on CPU 3 allocates. Its size class's slot array in CPU 3's cache has objects, so one pop finishes the call.
2. A thread on CPU 7 frees many objects and CPU 7's array overflows. A batch (32 objects for small classes in the default table) moves to the transfer cache under its mutex.
3. CPU 3 runs dry and takes a batch from the transfer cache: objects freed on CPU 7 flow to CPU 3 without touching spans. That cross-CPU hand-off is where the name comes from.
4. If the transfer cache is empty, the central free list pulls objects out of spans. Returned objects are mapped to their span through the pagemap; a span whose objects are all back goes to the page heap.
5. The page heap supplies spans and talks to the OS. In tcmalloc it is the hugepage-aware allocator, Temeraire, which the next two lessons take apart.

Recall from the *Thread caches and magazines* course: a restartable sequence (rseq) is a short run of code that the kernel restarts from the top if the thread is preempted, migrated or signalled before its single committing store. That is what lets tcmalloc use the current CPU's cache with plain loads and stores. This lesson is about what tcmalloc builds on top of it.

All CPUs' caches live in one region, cut into an equal power-of-two chunk per CPU (16 to 256 KiB by default, growing as needed). Each chunk starts with a 4-byte **header** per size class, followed by the arrays of object pointers. A header packs two 16-bit fields: `current`, the index of the next empty slot, and `remaining_capacity`, how many more objects the class may take before it hits its current capacity. Where each class's array begins is kept in one shared `begins_` array, and the slot just before each array holds a pointer with its low bit set: a marker that pop recognises as empty.

Finding the current CPU's chunk would cost a load of the CPU number, a shift and an add on every call. tcmalloc caches the chunk's address in a thread-local word, `tcmalloc_slabs`, and places that word so that its top 4 bytes overlap `cpu_id_start` in the thread's rseq area. Bit 63 of the cached address is set to mean valid.

Whenever the kernel reschedules the thread, and in particular when it moves it to another CPU, it rewrites `cpu_id_start` with the current CPU number. Real CPU numbers never have the top bit set, so that write clears bit 63 as a side effect. The next push or pop sees an invalid cache, takes the slow path and recomputes the address. A reschedule costs one slow call, and no fast-path instruction ever asks which CPU it is on.

**Animation: tcmalloc's per-CPU push, from its x86-64 rseq assembly**
1. The thread loads its cached chunk address. Bit 63 is set, so the cache is valid for the CPU it is running on.
2. Had the thread been rescheduled since its last call, for example onto another CPU, the kernel's write to cpu_id_start would have cleared bit 63 and the push would leave here for the slow path.
3. Valid: strip the flag and load this class's header word. current = 37 (0x25) and remaining_capacity = 4, packed as 0x00040025.
4. One add updates both fields: 0x00040025 + 0xffff0001 = 0x1_00030026. The low half becomes 38, the high half 3, and the bit that falls off the top is the carry that says capacity was not zero.
5. Had remaining been 0, 0x00000025 + 0xffff0001 = 0xffff0026 with no carry: the push gives up and the slow path moves a batch to the transfer cache. (current may never be 0xffff, or its carry would fool this test.)
6. Write the pointer into slot 37, then commit with a single 32-bit store of the new header. If the thread was preempted anywhere before this store, rseq restarts it from start and the slot write is simply redone.

Pop is the mirror image. It reads `current`, loads the pointer in slot `current - 1`, and if that pointer carries the low marker bit the class is empty and it takes the underflow path. Otherwise one instruction subtracts 0xffff0001 from the header, lowering `current` and raising `remaining_capacity` together; the commit is that single read-modify-write of the header word. How capacity moves between size classes and between busy and idle CPUs is the *Thread caches and magazines* course's subject.

Google's 2024 study of tcmalloc across its fleet (Zhou, Gogte, Vaish and colleagues, ASPLOS 2024) reworked both middle layers. On chiplet processors, which have several last-level cache (LLC) domains per socket, they measured that sharing data between cores in different domains takes 2.07 times as long as within one domain. So the transfer cache became **NUCA-aware** (non-uniform cache access): one transfer cache per LLC domain, so objects freed by cores in one domain are reused there, still backed by the old central transfer cache. They report LLC load misses down 4.37 percent and fleet throughput up 0.32 percent; the stats call these the sharded transfer caches.

The central free list now keeps its spans on 8 lists by how many objects are allocated from each, and allocates from the spans with the most live objects first, since a span goes back to the page heap only when every object has come home. The paper measured 1.41 percent less fleet memory.

The middle-end manages memory in **spans**: runs of tcmalloc pages (8 KiB by default, unrelated to the hardware page size). A span used for small objects is cut into objects of one class, at most $2^{16}$ of them, so free objects are tracked with 2-byte indices. With 8 KiB spans, the 48-byte class holds 170 objects with 32 bytes left over, and the 80-byte class holds 102.

Behind the central free list sits the page heap, Temeraire (filler, regions, hugepage cache), which the figure above already pointed to; the next two lessons take it apart.

> **tip:** tcmalloc reserves address space in large chunks (1 GiB at a time by default, not to be confused with HugeRegions) without backing it, so virtual size (VSS) can be far above resident size (RSS). Limiting a tcmalloc process with a VSS limit such as `ulimit -v` fails long before it actually uses that much memory.

**Quiz:** A thread frees an object on CPU 3, is migrated to CPU 5, and frees another. What makes the second free land in CPU 5's slab rather than CPU 3's?
A. The push reads the CPU number from the kernel on every call
B. The rseq abort handler looks up the new CPU and patches the cached address
C. Nothing: the object goes to CPU 3's slab and is moved later by the background thread
D. The kernel's write of the new CPU number into cpu_id_start clears bit 63 of the overlapping cached slabs address, so the push takes the slow path and recomputes it

*Answer:* D. The kernel's write of the new CPU number into cpu_id_start clears bit 63 of the overlapping cached slabs address, so the push takes the slow path and recomputes it. tcmalloc_slabs overlaps cpu_id_start. Real CPU numbers have the top bit clear, so the kernel's update when it reschedules the thread invalidates the cached address as a side effect. The fast path only tests one bit; the slow path does the full computation once and caches it again.

**Quiz:** A size class's header on this CPU holds current = 200 and remaining_capacity = 0. A thread calls free on an object of that class. What does the fast path do?
A. Adds 0xffff0001, sees no carry out of bit 31, and leaves for the slow path, which hands a batch to the transfer cache
B. Stores the pointer in slot 200 and sets current to 201
C. Waits for another thread on the same CPU to pop an object
D. Grows the capacity by one with an atomic add

*Answer:* A. Adds 0xffff0001, sees no carry out of bit 31, and leaves for the slow path, which hands a batch to the transfer cache. remaining_capacity = 0 means the class is at its capacity. 0x000000c8 + 0xffff0001 = 0xffff00c9 does not carry, which is the full test. The overflow path moves a batch of objects to the middle-end (and may ask for more capacity), so the fast path never needs a branch on the two fields separately.

## Lesson 5: Why page heaps break hugepages, and how Temeraire routes requests

Take one 2 MiB hugepage holding 256 tcmalloc pages of 8 KiB. The program frees 200 of them, scattered across the hugepage, and the allocator, trying to be a good citizen, calls `madvise(MADV_DONTNEED)` on those 200 pages. Releasing part of a huge mapping splits it (the kernel swaps its single 2 MiB page-table entry for 512 entries of 4 KiB, the two page sizes from the *Stack vs heap, virtual memory, paging and TLB* course): the kernel can no longer map the range with one 2 MiB translation, so the 56 pages still in use (448 KiB) now need 112 translations of 4 KiB each.

Worse, the split is sticky. The Temeraire paper notes that Linux keeps small entries for those pages even if the released space is reused later (khugepaged can collapse them back into a hugepage, but slowly and not reliably). Every partial release trades a little RAM for permanently slower access to whatever stays.

That is what tcmalloc's old page heap did. Its release path ran `madvise` on free spans wherever they were, with no thought for hugepages, and Temeraire's design doc says this kept most fleet RAM from remaining intact hugepages; some services saw substantial gains simply from **disabling release**, paying in memory instead.

**Temeraire** (Andrew Hunter, Chris Kennelly and colleagues, from work at Google, OSDI 2021) replaced the page heap with one whose goal is to pack live data into as few hugepages as possible, keep those fully backed, and return completely empty hugepages whole. It accepts slower page-heap operations to get there, because, as the paper puts it, mistakes are costly but work is not: very few allocations reach the page heap, yet a bad placement is paid for as long as it lives.

Four terms first. A range is **backed** once the OS has given it physical memory and **unbacked** while it is only reserved address space; **releasing** memory makes it unbacked again. **Hugepage coverage** is the share of heap memory backed by hugepages; on Linux, `AnonHugePages` in `/proc/PID/smaps_rollup` shows it for one process, and there is none unless `/sys/kernel/mm/transparent_hugepage/enabled` says `always`, or `madvise` for memory marked with `MADV_HUGEPAGE`. **Slack** is the gap between a request's size and the next whole hugepage: a 2.1 MiB request placed on whole hugepages takes 4 MiB and leaves 1.9 MiB of slack.

Temeraire has four parts. The **HugeAllocator** gets address space from the OS and hands out unbacked hugepage-aligned ranges. The **HugeCache** holds backed, completely empty hugepages. The **HugeFiller** holds partly used single hugepages and packs small requests into them. A **HugeRegion** is a 1 GiB range in which requests may cross hugepage boundaries, backed only where touched.

**Animation: Temeraire's parts and where each request size goes**
1. Requests arrive in tcmalloc pages of 8 KiB; one hugepage is 256 of them. Behind everything, the HugeAllocator reserves address space from the OS, and the HugeCache keeps empty hugepages that are still backed.
2. 1 page (8 KiB), or anything up to 128 pages (1 MiB, half a hugepage): always the filler. If no partly used hugepage has room, the filler takes a fresh hugepage from the cache.
3. 150 pages (1.17 MiB): still under a hugepage, so try the filler, but do not grow it. If no hugepage has a 150-page gap, fall through to the larger-request path.
4. Larger requests take whole hugepages from the cache. The unused tail of the last hugepage, the slack, is donated to the filler so small requests can use it.
5. Only in a binary whose slack has outgrown its small allocations does Temeraire open a 1 GiB region and best-fit such requests across hugepage boundaries, backing hugepages as they are touched.
6. Exact multiples of a hugepage come straight from the cache as whole hugepages with no slack. Requests above 1 GiB also take whole hugepages; their tail is donated as usual, but it is tiny next to the request.

**Animation: The routing rule, simplified from huge_page_aware_allocator.h**
1. n = 1 (8 KiB): at most 128 pages, so AllocSmall. The filler packs it into a partly used hugepage, taking a new one from the cache only if none has a free page.
2. n = 150 (1.17 MiB): too big for AllocSmall, not a multiple of 256, under one hugepage, so ask the filler for a 150-page gap without letting it grow.
3. No gap and no region, and this binary's slack is small, so take 1 whole hugepage. slack = 256 - 150 = 106 pages (0.83 MiB), donated to the filler.
4. n = 300 (2.34 MiB): over a hugepage, so the filler is skipped. 2 hugepages (4 MiB); slack = 512 - 300 = 212 pages (1.66 MiB); the filler sees the last hugepage as holding 44 used pages.
5. n = 576 (4.5 MiB), the paper's example: 3 hugepages = 6 MiB, slack 192 pages = 1.5 MiB. Without donation that would be 33 percent overhead on this request.
6. n = 512 (exactly 4 MiB): a multiple of 256, so 2 whole hugepages and nothing to donate.
7. In a slack-heavy binary (slack over 64 MiB and larger than its small allocations), the same 300-page request opens a 1 GiB region and is best-fit there instead.

Donation is how Temeraire avoids wasting the 1.5 MiB tail of a 4.5 MiB request. The tail hugepage joins the filler marked as already holding one allocation of 64 pages, the part the big span really uses, so the other 192 pages can serve small requests. The paper calls it a fictitious leading allocation.

When the 4.5 MiB span is freed, its first two hugepages go straight back to the HugeCache and the fictitious 64-page allocation is freed in the filler. If nothing else used the slack, the tail hugepage is now empty and follows them. If small allocations did land there, the tail hugepage stays in the filler until they are freed; the stats call those pages abandoned.

**Animation: A 4.5 MiB span on 3 hugepages, with its tail donated**
1. New(576 pages): 3 hugepages from the HugeCache. HP0 and HP1 are wholly the span. HP2 holds the span's last 64 pages and 192 pages of slack, which go to the filler as a donated hugepage.
2. Later the filler runs out of ordinary hugepages and puts 40 pages of small allocations into HP2's slack. HP2 now has two kinds of tenant.
3. The span is freed. HP0 and HP1 return to the HugeCache at once, whole and still hugepage-backed. HP2 keeps its 40 small pages, so it stays in the filler as an abandoned donation.
4. Had nothing used the slack, freeing the span would have emptied HP2 too, and all three hugepages would be back in the cache, ready to be reused whole or released whole.

Donation fails for one pattern: many requests just over a hugepage. A 1.1 MiB request placed on a single hugepage leaves 0.9 MiB of slack, and a binary that makes few small allocations never fills it. The paper reports a fleet-wide byte ratio of small allocations to slack of 15 to 1, so most binaries are fine; the code opens a region only once a binary's slack passes 64 MiB and exceeds its small allocations.

A **HugeRegion** tracks a 1 GiB range page by page with the same kind of bitmap the filler uses and best-fits requests across hugepage boundaries, so 1.1 MiB requests pack end to end. The paper says 8.8 percent of the fleet's programs ever use regions, and in those programs 53.2 percent of allocations are served from them; its example is a key-value store that loads long-lived data in large chunks.

Why 1 GiB? Temeraire's design doc gives the argument. Suppose a binary makes many requests of size $S$ that do not divide the region size $M$. Each region holds $\lfloor M/S \rfloor$ of them, and if the last one barely touches the region's final hugepage, nearly a whole hugepage per region is wasted. That loss is a fixed amount per region, so a bigger region wastes a smaller fraction: one 2 MiB hugepage is 6.25 percent of a 32 MiB region, the size regions started at (the doc says the effect was very noticeable then), but 0.2 percent of 1 GiB.

**Animation: Tail waste per region, as a share of the region**
1. Requests of 2.1 MiB: a 32 MiB region holds 15 (31.5 MiB) touching 16 hugepages, wasting 0.5 MiB (1.56 percent). A 1 GiB region holds 487, wasting 1.3 MiB (0.13 percent).
2. Move S: the jagged curve jumps whenever the last request just crosses into a new hugepage, but it never exceeds the bound of one hugepage per region, which falls as 2 MiB divided by M.
3. At 1 GiB the bound is about 0.2 percent for any S, which is why Temeraire's regions are so large; few regions also means the set of regions needs little organising.

> **key:** Temeraire routes by size: up to 1 MiB always into the filler, just under a hugepage into the filler only if a gap exists, larger requests onto whole hugepages with the tail donated to the filler as slack, and 1 GiB regions only for binaries whose slack outgrows their small allocations.

**Quiz:** In a binary with no regions, three page-heap requests arrive: 64 KiB, 3 MiB and 8 MiB (tcmalloc pages of 8 KiB). Where do they go?
A. All three go to the filler, which packs them into partly used hugepages
B. 64 KiB to the filler; 3 MiB and 8 MiB each to a new 1 GiB region
C. 64 KiB to the HugeCache; 3 MiB and 8 MiB to the filler
D. 64 KiB to the filler; 3 MiB to 2 hugepages with 1 MiB of slack donated to the filler; 8 MiB to exactly 4 hugepages with no slack

*Answer:* D. 64 KiB to the filler; 3 MiB to 2 hugepages with 1 MiB of slack donated to the filler; 8 MiB to exactly 4 hugepages with no slack. 64 KiB is 8 pages, under the 128-page limit, so the filler. 3 MiB is 384 pages: 2 hugepages (512 pages) with 128 pages (1 MiB) of slack donated. 8 MiB is 1,024 pages, an exact multiple of 256, so 4 whole hugepages. Regions open only once slack exceeds 64 MiB and the binary's small allocations.

**Quiz:** A 4.5 MiB span is freed. Earlier, the filler had placed small allocations in its donated tail hugepage. What happens to the three hugepages?
A. All three return to the HugeCache, and the small allocations are moved elsewhere
B. The first two return to the HugeCache; the tail stays in the filler, counted as an abandoned donation, until its small allocations are freed
C. None return until the small allocations are freed
D. The tail hugepage is subreleased at once so the small allocations keep only small pages

*Answer:* B. The first two return to the HugeCache; the tail stays in the filler, counted as an abandoned donation, until its small allocations are freed. Only the first N - 1 hugepages are returned with the span. The fictitious leading allocation on the tail is freed, but the real small allocations keep that hugepage in the filler. Temeraire never moves live objects, and it does not break the hugepage up just because the large span went away.

## Lesson 6: Temeraire's filler and release policy, and what it bought

Most requests end up in the HugeFiller: the paper reports that on average 78 percent of the page heap is backed by it. Its job is bin packing with a twist: keep some hugepages as full as possible and let others drain to completely empty, so they can be returned whole.

The placement rule orders hugepages first by their **longest free range** (the largest request each could still serve) and allocates from the hugepage with the *smallest* such range that still fits, so long free ranges are saved for requests that need them and can grow as their neighbours are freed. Among hugepages with an equal longest free range it prefers the one with **more allocations**.

$$
C = \max\left(0,\ 7 - \lceil \log_2 A \rceil\right), \qquad I = 8L + C
$$
*A is the hugepage's allocation count, L its longest free range in pages, C its chunk (0 for 65 or more allocations, 7 for exactly one). A k-page request may use any list with I at least 8k, and takes the lowest nonempty one, found in constant time with a bitmap.*

Why count allocations rather than used pages? The design doc's argument: to first order, every allocation, of any size, is equally likely to be freed at any moment, with some probability $P$, and a hugepage empties only when all of its allocations are gone. One 10-page allocation leaves with probability $P$; five 1-page allocations all leave with probability $P^5$, which is far smaller (0.03 if $P$ = 0.5). So a hugepage with few allocations is precious: keep new allocations off it and it may drain. The doc adds that this is false in its empirical data, but true to first order, and experiments still favoured counting allocations.

The chunks are logarithmic because the difference between 150 and 200 allocations hardly matters: neither hugepage is going to drain. Inside the chosen hugepage, `RangeTracker` does a best fit over a 256-bit bitmap with a low-address bias.

**Animation: The filler's choice, as list indices (256 pages per hugepage)**
1. Four partly used hugepages and H5, the donated tail of a 4.5 MiB span. Each list index is I = 8 L + C: H2 has L = 2 and 30 allocations (chunk 2), so I = 18. Every request below starts from this snapshot.
2. Request: 1 page. Search the regular lists from I = 8 x 1 = 8 upward. The first nonempty one is 18: H2. H3 has the same longest range but fewer allocations (I = 20), so H2 wins, and H1's 8-page and H4's 40-page runs stay intact.
3. Request: 6 pages. Lists from 48 upward: H2 and H3 (18, 20) are too short. The first fit is H1 at 67; H4's 40-page run is saved for bigger requests.
4. Request: 30 pages. Lists from 240 upward: only H4 (325) qualifies. Had small requests been placed on H4 earlier, its run would be broken and a new hugepage needed here.
5. Request: 50 pages. No regular list at 400 or above is nonempty, so only now does the filler look at donated hugepages. H5's 192-page slack takes it, and H5 becomes a regular hugepage.

Notice what the filler is *not* doing: a global best fit, which would place each request in the single tightest gap of any hugepage. The paper tried it on a synthetic trace with a large one-time drop in usage: after the drop best fit recovered almost no memory and finished close to 100 percent overhead, while the longest-free-range rule tracked real demand closely. Fragmented hugepages are the best targets precisely because they are the least likely to drain.

Donated hugepages, like H5 above, rank below every regular one, even with a better-fitting range. The reason is a pathological loop from the paper.

**Predict:** A program loops forever: `L = New(100 MiB + 1 page); S = New(1 page); Delete(L);`. L takes 51 hugepages and donates the tail, which has 255 free pages. What happens to memory if the filler happily puts S into that donated slack?

*Answer:* Each iteration leaks a hugepage. S lands on L's tail hugepage, so when L is freed only its first 50 hugepages go back; the tail stays in the filler holding just S. Net usage grows by one page per iteration, but footprint grows by a whole hugepage (256 pages) per iteration. Refusing donated hugepages while any regular one fits puts every S on the same ordinary hugepage instead, and each tail empties again when its L is freed.

Now the other half: when does memory go back? Consider the paper's loop `while (true) Delete(New(512 KB));`. Each `New` needs a fresh hugepage in the filler and each `Delete` empties it, so releasing every empty hugepage eagerly would cost a system call and page faults on every iteration. Holding everything, on the other hand, means a program that shrinks for good never gives memory back.

The paper's rule: track demand over a **2-second sliding window**, and when memory comes back to the HugeCache, return hugepages to the OS only if the cache would exceed $\text{demand}_{\max} - \text{demand}_{\min}$, the swing seen in that window. In oscillating usage it frees memory wrongly once, then keeps it from then on. Today's code is more careful: it grows the cache limit on a miss to the largest recent dip, plus 10 percent, using a 1-second cache time and 2 seconds of history, and shrinks it again when the cache sits unused.

**Animation: A sawtooth demand meets the HugeCache (simplified model)**
1. Demand rises to 100 hugepages, all faulted in from the OS. The cache is empty and its limit is the minimum, 10.
2. Demand drops to 20. 80 empty hugepages come back, but the limit is only 10, so 70 go to the OS. This is the wrong guess the paper mentions.
3. Demand returns to 100. 10 hugepages come from the cache, 70 miss and fault in again. The miss grows the limit to the observed dip, 80, plus 10 percent: 88.
4. Demand drops to 20 again. 80 hugepages fit under the limit of 88, so all stay in the cache: no system calls.
5. Demand rises to 100. All 80 come from the cache, still backed and still hugepages: no faults. From now on the sawtooth costs nothing.
6. If demand then stays at 20, 80 hugepages sit unused. At the next periodic release the code sees the cache never fell below 80 in 2 seconds, cuts the limit by half of that, to 48, and 32 go back.

What if the HugeCache is not enough? `Release(N)` is called by tcmalloc's background thread at the configured release rate. Temeraire first frees hugepages from the HugeCache. Only if that cannot supply N pages does the filler **subrelease**: it releases just the free small pages of its emptiest hugepages.

The paper calls subrelease the last resort because it is largely irreversible: the kernel replaces the hugepage's single entry with small entries for the pages still in use, and keeps them even if the freed space is reused. Subreleased hugepages go on separate lists and receive new allocations only when no other hugepage fits, giving them a chance to drain completely. Newer tcmalloc also skips a subrelease when recent demand peaks suggest the pages will be needed again soon; its stats report these skipped subreleases.

> **warn:** A faster release rate does not lower peak memory (tcmalloc's tuning guide makes this point), and once the HugeCache is empty every extra byte it frees comes from subrelease, which breaks hugepages. So the knob from the next lesson, the background release rate, is a trade between RSS and hugepage coverage, not a free saving.

Did it work? These are Google's measurements, from the paper. In a fleet experiment (1 percent of machines with Temeraire, 1 percent as control), heap memory backed by hugepages rose from 11.8 to 23 percent for applications that periodically release memory, and from 44.3 to 67.3 percent for those that had turned release off to protect hugepages. During the rollout to all tcmalloc users, cycles stalled on TLB misses fell from 21.6 to 20.3 percent and page-heap overhead from 14.3 to 10.6 percent. On 8 key applications, requests per second per CPU rose 7.7 percent on average and RAM fell 2.4 percent.

**Animation: Temeraire's fleet results, as reported by Google (OSDI 2021)**
1. Before: the old page heap. Applications that release memory had only 11.8 percent of their heap on hugepages; those that turned release off had 44.3 percent.
2. With Temeraire: coverage 23 and 67.3 percent. Even binaries that never release gained, because their neighbours stopped breaking up the machine's hugepages. TLB stalls 20.3 percent, page-heap overhead 10.6.

```
HugePageAware: filler  38825.2 MiB used,  938.8 MiB free,    0.0 MiB unmapped
HugePageAware: filler donations 120 (384 pages from abandoned donations)
HugePageFiller: Overall, 19882 total, 8083 full, 11799 partial, 0 released (0 partially), 0 quarantined
HugePageFiller: 120168 pages free in 19882 hugepages, 0.0236 free
HugePageFiller: Since startup, 26159 pages subreleased, 345 hugepages broken
HugeCache: 0 / 10 hugepages cached / cache limit (0.053 hit rate, 0.436 overflow rate)
```
*Excerpt of the example in tcmalloc's stats documentation. total, full, partial and released count the filler's hugepages; released ones have been subreleased. The free fraction, broken hugepages and the cache limit are this lesson's quantities.*

Others followed. The paper notes that jemalloc was building a hugepage allocator based on Temeraire: jemalloc's source now has an **HPA** (hugepage allocator, `opt.hpa`, off by default and not yet in the manual) that keeps hugepage-sized page slabs in a set which, its header says, is to the HPA what the extent cache of lesson 2 is to the classic page allocator. tcmalloc itself kept going: hot/cold hints let code mark allocations as cold, and the cold ones go to a separate page heap marked `MADV_NOHUGEPAGE`, so they stop taking space on hugepages. The 2024 fleet study added a lifetime-aware filler that puts spans with room for more than 16 objects on different hugepages from spans with room for 16 or fewer, using capacity as a proxy for lifetime (the stats call them densely and sparsely accessed), reporting 1.02 percent more throughput and 0.82 percent less memory fleet-wide.

**Quiz:** A service's tcmalloc stats show thousands of partially released hugepages and a steadily rising count of broken hugepages, while its HugeCache is almost always empty. What is the likely cause, and what does fixing it cost?
A. The release rate is high enough that the cache is drained and the filler keeps subreleasing; lowering it keeps hugepages intact at the cost of holding more RSS between peaks
B. Too few size classes; adding classes reduces fragmentation at no cost
C. The filler prefers donated hugepages; there is nothing to tune
D. Regions are disabled; enabling them stops all subrelease

*Answer:* A. The release rate is high enough that the cache is drained and the filler keeps subreleasing; lowering it keeps hugepages intact at the cost of holding more RSS between peaks. Subrelease happens only when the HugeCache cannot supply the requested release. A busy release rate empties the cache and then breaks partly used hugepages, which is one-way. Releasing less often preserves hugepage coverage and TLB reach, but memory freed by the service stays resident longer.

**Quiz:** Temeraire's filler has hugepage X with a 50-page free range and hugepage Y with a 3-page free range. A 2-page request arrives. Where does it go and why?
A. X, because it has the most free space
B. A fresh hugepage, to avoid fragmentation
C. Y, because it is the tightest fit, which keeps X's long range available for large requests
D. Whichever was used most recently

*Answer:* C. Y, because it is the tightest fit, which keeps X's long range available for large requests. The filler allocates from the hugepage with the smallest longest-free-range that fits. Placing small requests on X would break up its 50-page run, and a later large request would then need a new hugepage.

## Lesson 7: Cross-thread frees, idle caches and returning memory

Now compare the three on the patterns that separate them in production. The first is a **producer-consumer** workload: one thread allocates messages and another frees them. Every object crosses threads, so the cheap local paths alone cannot handle it.

**Animation: Producer allocates, consumer frees: how objects get home**
1. jemalloc: T2's frees land in T2's tcache. On overflow T2 flushes a batch grouped by owning arena, locking T1's bin; T1 refills from the same locked bin.
2. tcmalloc: T2's CPU cache overflows into the size class's transfer cache; T1's CPU cache underflows and takes a batch from it. Spans are never touched while objects keep circulating.
3. mimalloc: each free by T2 is one CAS onto the block's page thread_free list; T1 collects a whole list with one atomic swap in its slow path. Contention is spread over many pages.

The second pattern is **many threads**. Caching memory per thread multiplies by thread count; caching per CPU multiplies by CPU count. tcmalloc's constants make this concrete (default 8 KiB page build): in legacy per-thread mode the total thread-cache budget is 32 MiB, but each thread's cache may grow to at least 512 KiB, so the design doc warns the total can exceed the budget. In per-CPU mode the default per-CPU limit is 1.5 MiB, and the number of per-CPU caches, like jemalloc's arena count, follows the CPUs the process can see, which under a container CPU quota (unlike a cpuset) is usually every CPU of the host. jemalloc's tcache is also per thread, while mimalloc keeps no separate cache: free blocks stay in the owning thread's pages.

**Animation: Upper bound on tcmalloc's front-end cached memory**
1. 16 CPUs: per-CPU mode caps the front-end at 24 MiB however many threads run. Per-thread mode stays at the 32 MiB budget until 64 threads, then grows by 512 KiB per thread: 200 threads allow 100 MiB.
2. 128 CPUs: the per-CPU bound is now 192 MiB, about what 384 threads allow in per-thread mode. On huge machines, idle CPUs' caches are what tcmalloc's background actions release.

The third pattern is **returning memory**. All three keep freed pages for a while because faulting them back in costs time, and each exposes the delay:

- jemalloc: `dirty_decay_ms` (10 s default) and `muzzy_decay_ms`, plus `background_thread` to purge without waiting for allocator calls.
- mimalloc: `MIMALLOC_PURGE_DELAY`, 1000 ms by default in v3, which arenas multiply by `arena_purge_mult` (4). Purging decommits (gives the physical memory back while keeping the address range reserved) with `MADV_DONTNEED` by default, or resets with `MADV_FREE` if `MIMALLOC_PURGE_DECOMMITS=0`.
- tcmalloc: `ReleaseMemoryToSystem` on demand, or a background thread running `ProcessBackgroundActions` that releases from the page heap at the configured release rate.

tcmalloc's tuning guide lists the cost of releasing aggressively: memory released and then needed again must be faulted back in, and releasing at small granularity breaks up hugepages, raising TLB misses. Lesson 6 showed how Temeraire handles both: it returns whole empty hugepages first and breaks one up only as a last resort.

```
# jemalloc: options are a comma-separated list of option:value pairs
MALLOC_CONF="background_thread:true,dirty_decay_ms:5000,narenas:8" ./server

# mimalloc: dynamic override plus environment options
LD_PRELOAD=/usr/lib/libmimalloc.so MIMALLOC_PURGE_DELAY=250 MIMALLOC_SHOW_STATS=1 ./server

# tcmalloc: linked at build time (the malloc attribute of a Bazel binary);
# release rate and per-CPU cache size are set via tcmalloc::MallocExtension
```
*How each allocator is configured. jemalloc reads MALLOC_CONF at startup; mimalloc reads MIMALLOC_ environment variables.*

**Predict:** You switch a 64-CPU service from 64 worker threads to 1,000 threads mostly blocked on I/O, all using jemalloc with default settings. What happens to the arenas and to cached memory?

*Answer:* narenas defaults to 4 x 64 = 256 arenas, so after the first 256 threads each new thread shares an arena with the least load: about 4 threads per arena. Contention stays low because most threads are idle. The bigger cost is that every thread that has allocated has its own tcache, so idle threads hold cached objects. jemalloc's incremental tcache GC (garbage collection: a periodic pass that flushes cached objects a thread has not used) trims bins over time, but per-thread caching still scales with thread count. That is the problem tcmalloc's per-CPU mode was built for.

> **warn:** Published benchmarks (including those in mimalloc's README and report) measure specific workloads. Rankings change with object sizes, thread counts and cross-thread patterns. Measure throughput, p99 latency (the time 99 percent of requests beat) and RSS (resident set size, the memory actually held in RAM) on your own service; the lab in the next lesson shows what to read, and replaying a recorded trace against each allocator is the fair comparison.

Two more things decide real choices. **Heap profiling in production**: jemalloc (built with `--enable-prof`, then `opt.prof`, read with `jeprof`, sampling every 512 KiB of allocation on average by default) and tcmalloc (sampled heap profiles, every 2 MiB on average by default) sample allocations rather than tracing them all, so they can show which call stacks hold memory in a running service; the optional *Allocation tracing and replay* course covers how the sampling works.

**Hardening**: mimalloc's secure build adds guard pages, randomized allocation and encrypted free lists, which its README puts at about 10 percent slower on its benchmarks, and tcmalloc's GWP-ASan (a sampling cousin of AddressSanitizer, the compiler-based memory error detector) places a small sample of allocations on guarded pages to catch use-after-free and overflows in production, with negligible CPU cost at its default rate. Why allocator metadata is worth protecting is a subject of the *Advanced memory exploitation concepts* course.

> **key:** Choose by the hard constraint. Many threads and a tight memory budget favour per-CPU caching (tcmalloc). Heavy cross-thread freeing and allocation-heavy runtimes suit mimalloc's per-page lists. Fine-grained control over arenas, decay and introspection (`mallctl`, its function for reading and setting internal parameters, and its statistics) is jemalloc's strength; its original repository was archived in 2025 and unarchived in March 2026, when Meta announced renewed investment, so check who maintains a project you will depend on for years. Then tune the return-to-OS delay against page-fault cost.

**Quiz:** A latency-sensitive service shows p99 spikes every few seconds, and a profile shows time in page faults right after memory was purged. Which change targets this most directly?
A. Increase the number of size classes
B. Disable the thread cache
C. Lengthen the purge delay (jemalloc dirty_decay_ms or MIMALLOC_PURGE_DELAY) so freed pages stay mapped longer between bursts
D. Lower jemalloc's opt.narenas to 1

*Answer:* C. Lengthen the purge delay (jemalloc dirty_decay_ms or MIMALLOC_PURGE_DELAY) so freed pages stay mapped longer between bursts. The spikes come from returning pages to the OS and faulting them back in. A longer delay keeps them resident across bursts, at the cost of higher RSS. Disabling caches or arenas adds contention without fixing the faults.

**Quiz:** Which statement about cross-thread frees is correct?
A. mimalloc takes the owning thread's heap lock on every remote free
B. jemalloc returns a remotely freed object straight to its slab with no lock
C. All three forbid freeing memory allocated by another thread
D. tcmalloc's transfer cache lets objects freed on one CPU refill another CPU's cache without going through spans

*Answer:* D. tcmalloc's transfer cache lets objects freed on one CPU refill another CPU's cache without going through spans. tcmalloc's transfer cache is a per-size-class array of pointers that one front-end fills and another drains. mimalloc uses a lock-free CAS onto the page's thread_free list. jemalloc caches the object in the freeing thread's tcache, then locks the owner's bin when flushing.

## Lesson 8: Lab: swap allocators and read each one's statistics

One program, three allocators, no code changes. The program is a small C file: two producer threads send 800,000 messages of 32 to 511 bytes through a locked queue to two consumer threads, which free them. Then four worker threads each allocate 12,000 objects cycling through 48, 200, 1,000, 4,100 and 20,000 bytes (232 MiB in all), free six of every seven (33 MiB survive), keep running a light allocation loop, and at 2 seconds free the survivors too.

We swap the allocator underneath by preloading it, read what each one reports by layer, then turn one release knob per allocator and watch memory over time.

```
static void *burst(void *arg) {               // one of 4 worker threads
  int t = (int)(uintptr_t)arg;
  for (int i = 0; i < 12000; i++)              // 48, 200, 1000, 4100, 20000 B
    objs[t][i] = malloc(sizes[i % 5]), memset(objs[t][i], 1, sizes[i % 5]);
  done++; wait_phase(1);
  for (int i = 0; i < 12000; i++)              // free 6 of every 7
    if (i % 7) free(objs[t][i]);
  done++; wait_phase(2);
  while (phase < 4) {                          // keep allocating lightly
    if (phase == 3 && !freed_rest) {           // t = 2 s: survivors die
      for (int i = 0; i < 12000; i += 7) free(objs[t][i]);
      freed_rest = 1;
    }
    for (int i = 0; i < 256; i++) tick[i] = malloc(64 + 16 * (i % 8));
    for (int i = 0; i < 256; i++) free(tick[i]);
    for (int i = 0; i < 4; i++) free(malloc(65536));  // also 1 x 1 MiB
    usleep(10000);
  }
  return NULL;
}
// main samples memory every 0.5 s: task_vm_info phys_footprint on macOS,
// /proc/self/statm elsewhere, plus mallctl() or mi_process_info() if present
```
*The burst worker from lab.c (abridged). The program never names an allocator; it looks for je_mallctl, mallctl and mi_process_info with dlsym and prints them when found.*

```
# Linux
LD_PRELOAD=/usr/lib/libjemalloc.so.2 MALLOC_CONF=stats_print:true ./lab
LD_PRELOAD=/usr/lib/libmimalloc.so MIMALLOC_SHOW_STATS=1 ./lab

# macOS (the runs below): macOS builds of jemalloc prefix the API and variable with je_ / JE_
DYLD_INSERT_LIBRARIES=$PWD/libjemalloc.2.dylib JE_MALLOC_CONF=dirty_decay_ms:1000 ./lab
DYLD_INSERT_LIBRARIES=$PWD/libmimalloc.3.dylib MIMALLOC_PURGE_DELAY=0 ./lab

# tcmalloc (not run: its platforms page lists Linux only)
#   link with tcmalloc, then print tcmalloc::MallocExtension::GetStats()
```
*Swapping allocators. Preloading works because the program calls the ordinary malloc and free symbols.*

**What ran where.** macOS 26 (16 KiB pages), Apple clang 21, jemalloc 5.4.0 and mimalloc 3.7.1 built from source and injected with `DYLD_INSERT_LIBRARIES`. The baseline is macOS's own malloc, because macOS has no glibc; tcmalloc was not run, since its platforms page lists Linux only. Each configuration ran three times, one run at a time; numbers below are medians with the range in brackets. Memory is the process footprint, the `phys_footprint` counter that `task_info` reports on macOS.

Note the page size: with 16 KiB pages jemalloc's slabs are built from 16 KiB pages, so its 20,480-byte class uses 5-page (80 KiB) slabs of 4 regions, as its own stats confirm.

**jemalloc by layer.** Right after the workers freed six of every seven objects, `mallctl` reported (MiB): `stats.allocated` 36.8, live bytes as jemalloc counts them; `stats.arenas.4096.tcache_bytes` 1.3, the part of that sitting in thread caches (arena 4096 means all arenas merged), so the program itself holds about 35.5; `stats.active` 167.3, pages that hold at least one live object, so about 130 MiB of free slots are pinned inside them; 79.7 MiB of dirty pages, wholly free and waiting for decay; and `stats.retained` 7.0, address space already given back. `stats.resident` was 253.1, matching the footprint of 252.1.

The same layers exist in tcmalloc's summary, under different names, as the figure shows using the example from its documentation.

**Animation: The same five layers in two allocators' reports (MiB)**
1. Five places a byte can be: in use by the program, in a front-end cache, free inside a partly used slab or span, in a wholly free page the allocator keeps, or returned to the OS. The tcmalloc row is its stats doc's example, not this run.
2. app: jemalloc's stats.allocated minus tcache_bytes (allocated counts cached objects too); tcmalloc's Bytes in use by application. Everything else is overhead.
3. cache: jemalloc's tcache_bytes; tcmalloc's per-CPU, transfer and thread cache freelists added up (100.5 + 8.7 + 0.6). Small, and bounded by thread or CPU count.
4. slabs: free slots in pages that still hold live objects. jemalloc's active minus allocated; tcmalloc's central cache freelist. No purge can return this: the survivors pin it.
5. pages: wholly free memory the allocator still holds. jemalloc's dirty pages, tcmalloc's page heap freelist. This is what the decay and release knobs act on.
6. OS: address space kept but memory returned. jemalloc's retained; tcmalloc's released to OS (unmapped). It counts toward virtual size only.

**Predict:** Same workload, same survivors. jemalloc could have returned 79.7 MiB right after the first free. mimalloc's footprint stayed at 257.5 MiB, even with `MIMALLOC_PURGE_DELAY=0`, until the survivors died. Why the difference?

*Answer:* Container size. Every seventh object survives, and for the 20,000-byte requests that is every seventh 20 KiB block. jemalloc packs that class 4 to an 80 KiB slab, so a slab has no survivor whenever its 4 blocks miss the pattern: a script over the allocation order gives 257 of 600 slabs per thread, 80.3 MiB in all, against 79.7 MiB measured. mimalloc v3 puts 20 KiB blocks in 512 KiB medium pages of about 25 blocks, and the same script finds 0 of 96 pages without a survivor. Bigger containers mean fewer to manage, but each survivor pins more memory. (Simplified: it assumes blocks of one class fill containers in allocation order.)

**mimalloc by layer.** `MIMALLOC_SHOW_STATS=1` prints a table at exit: one line per bin with peak, total and current bytes and a note such as not all freed, then pages, abandoned pages, and arena lines for reserved, committed and purged memory. In this run the arena had reserved 1.0 GiB of address space and committed 259.9 MiB, and nothing had been purged at the after-free point.

Two cautions from the run. The per-bin current figures printed mid-run still showed 241.3 MiB live, because each thread keeps its own statistics and they are merged into the process totals only when that thread's heap is collected or the thread ends. And `mi_process_info` and the footprint are the numbers to trust for what the process holds right now.

**One knob each.** jemalloc's `dirty_decay_ms`, with the `arena.4096.decay` stand-in described below: at the default 10 s, footprint fell only from 252.1 to 149.3 MiB [140.0 to 152.5] by 6 s, four seconds after the last free. At 1 s it reached 172.9 MiB by 1.5 s and 8.2 MiB by 3.5 s; at 0 it dropped at once, to 172.3 MiB after the first free and 7.0 MiB after the second. mimalloc's `MIMALLOC_PURGE_DELAY`: at 0 the footprint fell to 6.8 MiB within half a second of the survivors' death; at the default 1,000 ms it stayed at 257.5 MiB through 6 s.

Why? v3 arenas multiply the delay by `arena_purge_mult` (4) and keep one purge deadline per arena, set by the earliest pending free and never pushed later. Due purges run only in a full heap collect: every 10,000 slow-path allocations (`generic_collect`, checked every 1,000) or on `mi_collect`, and this loop rarely leaves the fast path. With `MIMALLOC_GENERIC_COLLECT=100` the purge came 3 to 3.5 s after the frees, sooner than 4 s, because earlier frees in the light loop had already set the deadline.

**Animation: Footprint over time with each knob (median of 3 runs, MiB)**
1. t = 0, just after six of every seven objects were freed (232 MiB allocated, 33 MiB live). Only jemalloc with decay 0 has already purged; everyone else still holds about 250 MiB. jemalloc decay runs used the stand-in below.
2. t = 2.0 s. jemalloc with 1 s decay has now returned the 80 MiB of empty slabs (172.9), as decay 0 did at once (171.8). The rest is pinned by survivors until they die at 2 s.
3. t = 2.5 s, half a second after the survivors were freed. mimalloc with delay 0 (6.8) and jemalloc with decay 0 (7.0) are near the floor; macOS malloc returned part (150.9).
4. t = 4.0 s. jemalloc at 1 s decay has finished (8.2). At 10 s it has barely started (220.3), following the slow start of the smootherstep curve.
5. t = 6.0 s. jemalloc 10 s: 149.3. mimalloc's default delay has still not fired, but with generic_collect set to 100 it has (6.8, in all 3 runs by 5.5 s).

> **warn:** Three platform quirks. macOS builds of jemalloc lack `background_thread`, so in the decay runs the sampler called `mallctl("arena.4096.decay")` every 0.5 s, as such a thread would; without it, nothing decayed until the frees at 2 s ran jemalloc's decay in the app threads. mimalloc purges on macOS with `MADV_FREE_REUSABLE`, which lowered the footprint while `resident_size` stayed at 257.9 MiB. And 16 KiB pages change slab shapes. Check which counter your platform reports and limits.

The producer-consumer phase also printed a time: 220 ms [208 to 223] with macOS malloc, 104 ms [99 to 152] with jemalloc and 164 ms [116 to 187] with mimalloc. Treat that as a smoke test, not a ranking: one short phase, wide ranges, a single lock-protected queue, and a shared machine. For a real comparison, replay a recorded allocation trace against each allocator (the *Allocation tracing and replay* course) and follow the optional *Microbenchmarking pitfalls* course on warm-up, repetitions and noise.

```
// tcmalloc (not run: Linux only)
#include "tcmalloc/malloc_extension.h"
std::string s = tcmalloc::MallocExtension::GetStats();  // summary + Temeraire
tcmalloc::MallocExtension::SetBackgroundReleaseRate(
    tcmalloc::MallocExtension::BytesPerSecond{10 << 20});  // 10 MiB/s
std::thread([] {  // never returns; releases at the rate above
  tcmalloc::MallocExtension::ProcessBackgroundActions();
}).detach();
```
*The tcmalloc version of the same experiment. Zero release rate disables the background release path, so set one explicitly and read the summary and HugePageFiller lines from GetStats.*

> **key:** Read every allocator's report as the same five layers: live bytes, front-end caches, free slots pinned by survivors, wholly free pages, and memory given back. Release knobs only move the fourth into the fifth; survivors decide how big the third is.

**Quiz:** After the first free, jemalloc reported allocated 36.8 MiB, active 167.3 MiB, dirty 79.7 MiB and retained 7.0 MiB. Which number is memory that no decay setting can return while the survivors live?
A. The 79.7 MiB of dirty pages
B. About 130 MiB: active minus allocated, free slots inside slabs that still hold a live object
C. The 7.0 MiB retained
D. The 36.8 MiB allocated

*Answer:* B. About 130 MiB: active minus allocated, free slots inside slabs that still hold a live object. Decay purges whole free pages (the dirty 79.7 MiB), and retained is already returned. Free slots inside a slab with even one live object cannot be purged without moving that object, which a C allocator never does. Only freeing the survivors (or allocating long-lived objects elsewhere) recovers it.

**Quiz:** With mimalloc's default 1,000 ms purge delay, the footprint stayed high for 4 seconds after every object was freed, yet with `MIMALLOC_GENERIC_COLLECT=100` it fell about 3 seconds after the frees. What explains this?
A. The delay is in seconds, not milliseconds
B. mimalloc never purges on macOS
C. The survivors were still alive
D. Delayed purges run during a full heap collect, which by default happens every 10,000 slow-path allocations, and this workload rarely took the slow path

*Answer:* D. Delayed purges run during a full heap collect, which by default happens every 10,000 slow-path allocations, and this workload rarely took the slow path. A purge delay says when memory may be purged, not that a timer will purge it. In v3 the purge runs inside a heap collect, triggered once generic_collect slow-path allocations have passed (checked every 1,000) or by mi_collect. The arena deadline (1,000 ms x arena_purge_mult 4) had passed by 5.5 s, as the collect-100 run shows, yet with no collect nothing purged. With delay 0 the purge happens as soon as the pages become free, which is why that run dropped at once.

## Sources

- [jemalloc manual (implementation notes, size classes, options)](https://jemalloc.net/jemalloc.3.html)
- [jemalloc source: size class and slab computation (src/sc.c)](https://github.com/jemalloc/jemalloc/blob/dev/src/sc.c)
- [jemalloc source: thread to arena binding (arena_choose_hard)](https://github.com/jemalloc/jemalloc/blob/dev/src/arenas_management.c)
- [mimalloc README (design, versions, options)](https://github.com/microsoft/mimalloc)
- [Leijen, Zorn and de Moura, Mimalloc: Free List Sharding in Action (MSR-TR-2019-18)](https://www.microsoft.com/en-us/research/uploads/prod/2019/06/mimalloc-tr-v1.pdf)
- [jemalloc TUNING.md (background threads, decay, arenas)](https://github.com/jemalloc/jemalloc/blob/dev/TUNING.md)
- [TCMalloc design](https://google.github.io/tcmalloc/design.html)
- [TCMalloc: restartable sequences](https://google.github.io/tcmalloc/rseq.html)
- [TCMalloc: Temeraire hugepage-aware allocator](https://google.github.io/tcmalloc/temeraire.html)
- [TCMalloc tuning guide](https://google.github.io/tcmalloc/tuning.html)
- [TCMalloc size class table (size_classes.cc)](https://github.com/google/tcmalloc/blob/master/tcmalloc/size_classes.cc)
- [Hunter et al., Beyond malloc efficiency to fleet efficiency (OSDI 2021)](https://www.usenix.org/conference/osdi21/presentation/hunter)
- [Hunter et al., Beyond malloc efficiency to fleet efficiency (OSDI 2021 paper PDF)](https://www.usenix.org/system/files/osdi21-hunter.pdf)
- [TCMalloc source: hugepage-aware allocator routing (huge_page_aware_allocator.h)](https://github.com/google/tcmalloc/blob/master/tcmalloc/huge_page_aware_allocator.h)
- [TCMalloc source: HugePageFiller (huge_page_filler.h)](https://github.com/google/tcmalloc/blob/master/tcmalloc/huge_page_filler.h)
- [TCMalloc source: HugeCache limit (huge_cache.cc)](https://github.com/google/tcmalloc/blob/master/tcmalloc/huge_cache.cc)
- [TCMalloc source: per-CPU slab layout and rseq push/pop (percpu_tcmalloc.h)](https://github.com/google/tcmalloc/blob/master/tcmalloc/internal/percpu_tcmalloc.h)
- [TCMalloc: understanding malloc stats](https://google.github.io/tcmalloc/stats.html)
- [TCMalloc: GWP-ASan](https://google.github.io/tcmalloc/gwp-asan.html)
- [Zhou et al., Characterizing a Memory Allocator at Warehouse Scale (ASPLOS 2024)](https://research.google/pubs/characterizing-a-memory-allocator-at-warehouse-scale/)
- [jemalloc source: extent cache first fit (src/eset.c)](https://github.com/jemalloc/jemalloc/blob/dev/src/eset.c)
- [jemalloc source: extent recycling and coalescing (src/extent.c)](https://github.com/jemalloc/jemalloc/blob/dev/src/extent.c)
- [jemalloc source: hugepage allocator page-slab set (psset.h)](https://github.com/jemalloc/jemalloc/blob/dev/include/jemalloc/internal/psset.h)
- [mimalloc v3.7.1 source: options and defaults (src/util/options.c)](https://github.com/microsoft/mimalloc/blob/v3.7.1/src/util/options.c)
