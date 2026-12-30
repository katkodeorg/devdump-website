# Slab, bump/arena and buddy allocators

How allocators carve big regions into small blocks: bump arenas freed all at once, buddy blocks that merge with one XOR, slab caches of ready-made objects, two built in C, and how Linux stacks them.

Concurrency and memory · Core · 6 lessons · about 95 minutes · https://devdump.katkode.com/courses/slab-bump-buddy-allocators

Why it matters: Allocators carve aligned blocks out of memory obtained via mmap.

Prerequisites: [Pointers, memory layout, struct padding and alignment](https://devdump.katkode.com/courses/pointers-layout-alignment.md), [System calls and mmap](https://devdump.katkode.com/courses/system-calls-mmap.md)

## What you will learn

- Explain internal vs external fragmentation and which freedom each of bump, buddy and slab gives up
- Compute bump-allocator addresses and padding for a sequence of aligned requests
- Trace buddy splits and merges, finding a buddy with p XOR 2^k and checking it is free at the same order
- Compute objects per slab, leftover bytes and slab colors, and explain where a free list link can live
- Build a slab pool that finds its slab by masking and a buddy allocator whose harness catches double handouts
- Choose an allocator for a workload, weigh the evidence on custom allocators and reason about kmalloc waste

## Lesson 1: Why a general-purpose heap wastes memory

From the mmap course you know how a process gets memory from the kernel: `mmap` (or the older `brk`, which moves the top edge of the process's heap) hands back a large, page-aligned region, at the cost of a system call and at least one whole page. A program that builds a million 24-byte list nodes cannot afford one system call and one 4 KiB page per node.

So every runtime puts an **allocator** in between: a library (or kernel subsystem) that grabs big regions rather rarely and **carves** them into the small blocks that code actually asks for.

The hardest version of the job is a general-purpose `malloc`: any size, in any order, freed in any order. The classic design keeps a **free list** of holes. To allocate, it searches the list for a hole that is big enough (for example the first one, *first fit*), **splits** off what it needs, and keeps the rest as a smaller hole. On free it tries to **coalesce** the block with free neighbors so holes grow back.

The figure uses a tiny 128-byte heap drawn as 8 slots of 16 bytes.

**Animation: A 128-byte heap that has 32 free bytes but cannot give out 32**
1. An empty 128-byte heap. Simplified: real allocators also store a small header per block, which we ignore here.
2. Five requests arrive: A 32 B, B 16 B, C 32 B, D 16 B, E 32 B. Each is placed right after the previous one, and the heap is now full.
3. The program frees B and D. Their neighbors (A, C, E) are still in use, so there is nothing to coalesce with: we have two separate 16-byte holes.
4. Now a 32-byte request arrives. 32 bytes are free in total, but no single hole is 32 bytes long, so the request fails (or the allocator must ask the OS for more memory).

Two kinds of waste show up in every allocator, and this course measures each design against both:

- **Internal fragmentation**: space wasted *inside* a block because the allocator handed out more than was asked for (rounding, alignment padding).
- **External fragmentation**: free memory that exists but is split into pieces too small to satisfy a request, as in the last scene.

On top of that, a general free list costs *time*: finding a fit can mean walking many list nodes scattered across memory, which Jeff Bonwick (who designed the slab allocator of lesson 4) notes also causes cache and TLB misses. A cache miss means the data was not in the CPU's fast caches and had to come from slower main memory; a TLB miss is the same thing for the translation lookaside buffer (TLB), the small cache of recent virtual-to-physical address translations. Nodes scattered over many pages cause both.

**Predict:** Suppose instead the allocator only ever had to serve *one* size, say 16-byte objects. Could the failure in the last scene happen?

*Answer:* No. If every block is 16 bytes, every hole is exactly one usable block, so any free slot satisfies any request. External fragmentation of the kind shown here needs *different* sizes competing for the same space. That observation is the heart of the slab allocator in lesson 4.

The three designs in this course each win by **refusing part of the general problem**:

1. **Bump / arena**: objects can only be freed all at once. Allocation becomes a pointer add.
2. **Buddy**: sizes are rounded up to powers of two and blocks are aligned to their size, so a block's neighbor can be found with one bit flip and merged cheaply.
3. **Slab**: each cache serves exactly one object size (often one type), so fitting is trivial and objects can even stay initialized between uses.

Real systems stack them: the Linux kernel runs a buddy allocator for pages with a slab allocator on top, and many programs add arenas for short-lived data.

> **key:** Allocators are not just faster or slower `malloc`s. Each design gives up a freedom (free in any order, any size, any type) and gets speed or lower fragmentation in return. Ask which freedom your workload can give up.

**Quiz:** In the last scene, 32 bytes are free yet a 32-byte request fails. Which term names this problem?
A. Internal fragmentation, because the blocks are too large for their contents
B. External fragmentation, because the free space is split into holes smaller than the request
C. A memory leak, because B and D were never returned to the allocator
D. Alignment padding, because 32-byte blocks must start on a 32-byte boundary

*Answer:* B. External fragmentation, because the free space is split into holes smaller than the request. B and D were freed correctly, so it is not a leak. The free bytes exist but are scattered into two 16-byte holes, which is external fragmentation. Internal fragmentation is waste *inside* a handed-out block.

**Quiz:** Why does a program not simply call `mmap` for every 24-byte object?
A. mmap cannot return memory smaller than a page, and each call is a system call, so it is both wasteful and slow
B. mmap memory cannot be written to until it is passed through malloc
C. mmap always returns memory on a different NUMA node
D. mmap regions are freed automatically after one function returns

*Answer:* A. mmap cannot return memory smaller than a page, and each call is a system call, so it is both wasteful and slow. mmap works in whole pages (4 KiB on typical x86-64) and costs a kernel entry per call. An allocator amortizes both costs by carving many small objects out of one mapping. (A NUMA node, a group of CPUs with its own local memory on a non-uniform memory access machine, has nothing to do with it.)

## Lesson 2: Bump allocation: a bounds check and a pointer add

The simplest allocator owns one **chunk** of memory and one **bump pointer** inside it. Everything before the pointer is allocated; everything after it is free. To allocate, check that the request still fits before the end of the chunk and move the pointer forward by the request size. That is the whole algorithm, as both the documentation of bumpalo (a widely used Rust bump-allocation library) and Nick Fitzgerald's write-up (a blog post by bumpalo's author) put it.

The catch: there is no general way to free one object in the middle. Instead you free *everything at once* by moving the pointer back to the start. A chunk used this way is often called an **arena** or **region**.

One real-world detail the pseudo-code skips is **alignment** (from the pointers and alignment course: a `u64` must start at an address divisible by 8). Before bumping, the pointer is rounded up to the requested alignment with the usual power-of-two trick $(p + a - 1) \mathbin{\&} \lnot(a - 1)$. In words: add a minus 1, then AND with NOT (a minus 1), which clears the low bits. Because a is a power of two, say $2^k$, its multiples are exactly the numbers whose low $k$ bits are zero. Adding a minus 1 pushes an address that is not already a multiple past the next multiple but never past the one after, and clearing the low $k$ bits drops it back onto that next multiple; an address that is already a multiple stays put. For $p$ = 0x1001 and $a$ = 8: 0x1001 + 7 = 0x1008, whose low 3 bits are already zero, so the object starts at 0x1008.

The bytes skipped by rounding are **padding**, the bump allocator's only internal fragmentation.

```
// Simplified upward bump allocator (no overflow checks)
typedef struct { uintptr_t start, end, ptr; } Bump;

void *bump_alloc(Bump *b, size_t size, size_t align) {
    uintptr_t aligned = (b->ptr + align - 1) & ~(align - 1);
    uintptr_t new_ptr = aligned + size;
    if (new_ptr > b->end)
        return NULL;            // chunk full: caller grabs a new chunk
    b->ptr = new_ptr;
    return (void *)aligned;
}

void bump_reset(Bump *b) { b->ptr = b->start; }  // free everything
```
*Same logic as the upward-bumping Rust example in Fitzgerald's post, written in C. A real version also checks the additions for overflow.*

Let us run it on a 64-byte chunk at address `0x1000` (so `end = 0x1040`) with six requests: `a` a 1-byte `u8`, `b` an 8-byte `u64` (align 8), `c` a 4-byte `u32` (align 4), `d` a 3-byte array of `u8`, `e` another `u64`, and `f` a 32-byte array of four `u64`. The figure draws the chunk as eight 8-byte words.

**Animation: Six allocations bumped into one 64-byte chunk**
1. Fresh chunk: ptr = start = 0x1000. All 64 bytes are on the free side of the pointer.
2. a (1 byte, align 1) lands at 0x1000. ptr moves to 0x1001, in the middle of word 0.
3. b needs 8-byte alignment, so 0x1001 rounds up to 0x1008: 7 bytes of padding are skipped. b occupies 0x1008 to 0x100F and ptr becomes 0x1010.
4. c (4 bytes, align 4) fits at 0x1010 with no padding, then d (3 bytes, align 1) at 0x1014. ptr is now 0x1017.
5. e (u64) rounds 0x1017 up to 0x1018 (1 byte of padding) and ends at 0x1020. Total padding so far: 8 bytes out of 32 used.
6. f (32 bytes, align 8) starts exactly at 0x1020 and ends at 0x1040 = end. The chunk is full; the next request, even 1 byte, makes bump_alloc return NULL.
7. bump_reset sets ptr back to 0x1000. All six objects are freed in one store, no matter how many there were. Any pointer to them is now dangling.

**Animation: Tracing bump_alloc on the same chunk**
1. Allocate b: size 8, align 8, with ptr = 0x1001 left over from a.
2. Round up: 0x1001 + 7 = 0x1008, and clearing the low 3 bits (AND NOT 7) leaves 0x1008. The 7 bytes in between are padding.
3. The new end of the allocation is 0x1008 + 8 = 0x1010, which is not past end (0x1040), so the request fits.
4. Commit the new pointer and return the aligned address. That is one add, one mask, one add, one compare, one store.
5. Later, with the chunk full (ptr = 0x1040), a 1-byte request computes new_ptr = 0x1041, which is past end, and gets NULL.
6. bump_reset frees everything at once by restoring ptr to start.

**Predict:** Fitzgerald's post argues you should start the pointer at the **end** of the chunk and bump **downwards** (subtract the size, then round *down* to the alignment). Using the same six requests, where does `a` land and how much padding is used in total?

*Answer:* Bumping down, `a` lands at `0x103F` (the last byte). Then `b` computes 0x103F minus 8 = 0x1037, rounds down to 0x1030, wasting 7 bytes; `c` at 0x102C, `d` at 0x1029, `e` rounds 0x1021 down to 0x1020 (1 byte), and `f` fills 0x1000 to 0x101F. Same 8 bytes of padding, same 64 bytes used. The win is speed, not space: rounding down cannot overflow, so one of the checks goes away and the compiled code has one fewer branch.

**What happens when the chunk is full?** Growable arenas do not fail. bumpalo allocates a new chunk from the global allocator (the program's ordinary heap) and keeps bumping there; the LLVM compiler framework's `BumpPtrAllocator` does the same with backing slabs (4096 bytes by default in its template) and puts allocations above a size threshold into their own slab. Resetting or dropping the arena releases all chunks together.

**What about destructors?** Resetting the pointer does not run them. bumpalo's docs say this explicitly: objects' `Drop` implementations (`Drop` is Rust's destructor hook) are not invoked unless you wrap them in its arena-aware `Box` (bumpalo's version of Rust's owning pointer, which runs `Drop` when it goes away).

**Animation: Why arenas fit phase-shaped lifetimes**
1. Handling one request (or compiling one function): many objects are created during the phase...
2. ...and with malloc each one would need its own free, at its own time. Every free is bookkeeping and a chance for a leak or double free.
3. With an arena, every phase-local object simply lives until the phase ends, and one reset frees them all. Anything that must outlive the phase (the result) is copied out first.

> **warn:** "Arena" means different things in different allocators. In this lesson it is a bump region freed all at once. In jemalloc (a general-purpose malloc used by FreeBSD and, as a fork, by Firefox) and in glibc malloc (the GNU C library's allocator, the default on most Linux systems) an *arena* is an independent general-purpose heap with its own locks, used so threads contend less; you still free objects one by one there.

> **key:** Bump allocation costs a few instructions and has no per-object free. It is ideal when a group of objects share one lifetime (a request, a frame, a compiler pass) and wrong when objects die at unrelated times, because one long-lived object keeps the whole arena alive.

**Quiz:** A server bump-allocates parsed headers into a per-request arena and resets it when the response is sent. A cache stores a pointer to one parsed header so later requests can reuse it. What goes wrong?
A. Nothing, because resetting the arena only moves a pointer and does not change the bytes
B. Memory leaks, because the header is never freed
C. The cached pointer dangles: after reset the next request bump-allocates over the same bytes
D. The arena must be locked, because a bump pointer cannot be reset while other pointers exist

*Answer:* C. The cached pointer dangles: after reset the next request bump-allocates over the same bytes. Reset makes the whole chunk free again, and the very next request reuses those addresses. The cached pointer now aliases unrelated data. Objects that outlive the phase must be copied out (or allocated elsewhere).

**Quiz:** A bump pointer sits at offset 13 in a chunk. The next request is 16 bytes with alignment 8. At which offset does the object start, and where does the pointer end up (bumping upwards)?
A. Starts at 13, pointer ends at 29
B. Starts at 16, pointer ends at 32
C. Starts at 8, pointer ends at 24
D. Starts at 16, pointer ends at 29

*Answer:* B. Starts at 16, pointer ends at 32. Round 13 up to a multiple of 8: 13 + 7 = 20, and clearing the low 3 bits (20 AND NOT 7) gives 16. Then add the size: 16 + 16 = 32. The 3 bytes at offsets 13 to 15 are padding.

## Lesson 3: The buddy allocator: split in halves, merge with one XOR

The **binary buddy** system (first published by Knowlton in 1965 and described by Knuth) attacks the slowest part of a general allocator: coalescing. It makes two rules:

1. Every block is a power of two in size: $2^k$ units for some **order** $k$.
2. Every block of order $k$ starts at an offset that is a multiple of $2^k$.

The allocator keeps one free list per order. In the Linux page allocator the unit is a page, so an order-3 block is 8 contiguous pages. Linux names each physical page by its **page frame number** (pfn): the physical address divided by the page size, so pfn 0, 1 and 2 are the first three pages of physical memory. The offsets in this lesson are pfns.

**Allocate** order $k$: take a block from the order-$k$ list. If it is empty, take a block from the next higher non-empty order and **split** it in half repeatedly. Each split produces two **buddies**; one half continues down, the other goes on the free list one order lower.

**Free** a block of order $k$: if its buddy is also free and of the same order, remove the buddy from its list, **merge** the two into one block of order $k+1$, and repeat one level up. Stop when the buddy is in use or the top order is reached.

**Animation: Splitting and merging in a 16-page buddy region**
1. A 16-page region managed as one free block of order 4 (2^4 = 16 pages). Cell numbers are page frame numbers (pfn). Free lists: order 4 holds pfn 0. A label fK means free, inside a block of order K: that per-block state is what the merge check reads.
2. Allocate A, 1 page (order 0). No order-0 block exists, so the order-4 block is halved four times. Each split puts the unused half on a lower free list: order 3 at pfn 8, order 2 at 4, order 1 at 2, order 0 at 1.
3. Allocate B, 2 pages (order 1). The order-1 list already has pfn 2, so no split is needed: B gets pages 2 and 3.
4. Allocate C, 3 pages. Buddy blocks are powers of two, so 3 rounds up to 4 (order 2): C gets pfn 4 to 7 and page 7 is wasted inside the block. Free lists: order 0 at 1, order 3 at 8.
5. Free B (pfn 2, order 1). Its buddy is 2 XOR 2 = pfn 0, but pages 0 and 1 are not a free order-1 block (A holds page 0). No merge: pfn 2 goes on the order-1 list.
6. Free A (pfn 0, order 0). Buddy 0 XOR 1 = 1 is free at order 0: merge into an order-1 block at 0. Its buddy 0 XOR 2 = 2 is free at order 1: merge again into an order-2 block at pfn 0. The next buddy (pfn 4) is C, so we stop.
7. Free C (pfn 4, order 2). Buddy 4 XOR 4 = 0 is a free order-2 block: merge to order 3 at 0. Buddy 0 XOR 8 = 8 is a free order-3 block: merge to order 4. The region is whole again.

Why can the allocator find a buddy so cheaply? Because of rule 2. A block of order $k$ at offset $p$ has its low $k$ bits zero. Its buddy is the other half of the order-$(k+1)$ block that contains it, and the two halves differ only in bit $k$. So the buddy's offset is $p$ with bit $k$ flipped, and the merged block starts at whichever of the two is lower.

$$
\text{buddy}(p, k) = p \oplus 2^k \qquad \text{merged start} = p \mathbin{\&} \text{buddy}(p, k)
$$
*In words: the buddy is p with bit k flipped (p XOR 2 to the k), and p AND buddy clears bit k, which leaves the lower of the two, the start of the merged block. Linux computes exactly this: __find_buddy_pfn returns page_pfn ^ (1 << order), and __free_one_page sets combined_pfn = buddy_pfn & pfn.*

```
/* Linux mm/page_alloc.h */
static inline unsigned long
__find_buddy_pfn(unsigned long page_pfn, unsigned int order)
{
        return page_pfn ^ (1 << order);
}

/* inside __free_one_page(), once the buddy is known to be free: */
        combined_pfn = buddy_pfn & pfn;
        page = page + (combined_pfn - pfn);
        pfn = combined_pfn;
        order++;
```
*Excerpts from the kernel source. Before merging, Linux also checks that the buddy really is a free block of the same order (page_is_buddy).*

**How does the allocator know the buddy is free?** The XOR only gives an address. The block there might be in use, or free but split into smaller pieces, and merging with either would hand out memory twice. So each free block records its state in the metadata of its first page: the kernel keeps a small record, `struct page`, for every physical page. When Linux puts a block on a free list, `set_buddy_order` stores the order in that record's private field and sets its PageBuddy flag; taking it off a list clears both.

Before merging, `page_is_buddy` checks that the buddy page has PageBuddy set, that its stored order equals the order being freed, and that it is in the same zone. Only then is the XOR result a buddy that can merge. Lesson 5 builds the same check in C and shows what breaks without the order test.

In Linux, physical memory is split into **zones**, ranges with different limits (for example ZONE_DMA for the low addresses that old devices can reach, and ZONE_NORMAL for ordinary memory), and each zone has an array `free_area[NR_PAGE_ORDERS]`, one entry per order. `MAX_PAGE_ORDER` defaults to 10 (an architecture can override it), so there are 11 orders and the largest block is $2^{10} = 1024$ pages, which is 4 MiB with 4 KiB pages.

**Animation: Inside one zone: orders, migrate types and per-CPU lists**
1. Each zone keeps free_area[0] to free_area[10]: one entry per order, each holding free blocks of 2^k pages. Only three of the eleven entries are drawn.
2. Every order's entry is split again by migrate type, so movable and unmovable blocks of the same size sit on different lists. Simplified: there are also high-atomic, CMA and isolate lists.
3. In front of the zone sit per-CPU lists. A single-page allocation is usually served there without taking zone->lock.
4. When a CPU's list is empty it takes zone->lock once and moves a batch of blocks from the buddy lists, so the shared lock is paid per batch, not per page.

Each order's entry holds one free list per *migrate type* (movable, unmovable, reclaimable, and a few special ones) to fight long-term fragmentation. A movable page, such as most user-space memory, can be relocated by copying it and updating the page tables; an unmovable one, such as most kernel data, cannot. Keeping the two kinds apart stops one unmovable page from pinning a block that could otherwise be emptied.

Per-CPU lists of small blocks sit in front, so most single-page allocations skip the zone's shared lock. When a CPU's list runs dry it refills a batch of pages from the zone in one locked trip.

You can see the free counts per order in `/proc/buddyinfo`: each column is the number of free blocks of order 0, 1, 2, and so on, which tells you the largest contiguous allocation that can currently succeed.

**Predict:** A caller asks the buddy allocator for 65 pages. What block size does it get, and what fraction of that block is wasted?

*Answer:* 65 is just above 64, so it rounds up to the next power of two: 128 pages (order 7). The waste is (128 minus 65) / 128 = 49.2 percent. With binary buddy rounding, any request of $2^k + 1$ units wastes just under half its block. This is the internal fragmentation price paid for cheap merging.

The kernel's answer for a caller that really needs 65 contiguous pages is `alloc_pages_exact`. It still takes an order-7 block of 128 pages from the buddy lists, then splits it into single pages and frees the 63 pages past the 65th straight back, one at a time.

Run through the merge rule (a script with lesson 5's toy allocator), those 63 pages settle as six free blocks starting 65, 66, 68, 72, 80 and 96 pages into the block, of orders 0 to 5. The rounding waste is gone, but the tail now sits on the free lists as smaller blocks, and the order-7 block cannot form again until the 65 pages come back through `free_pages_exact`.

**Animation: Rounding waste: powers of two vs finer size classes**
1. A size class is a fixed block size that requests round up to; c counts the classes per doubling of size. c = 1 is binary buddy: every request rounds up to a power of two. Waste is zero at exact powers and jumps to almost 50 percent just above them.
2. c = 2 adds one class halfway (in this geometric model, about 1.41 times each power of two). Worst-case waste falls to about 29 percent.
3. c = 4 cuts worst-case waste to about 16 percent. Simplified model: real allocators pick integer class sizes, but the tradeoff is the same: more classes means less rounding waste but more free lists to keep stocked.

> **warn:** The buddy allocator does not eliminate external fragmentation. A single allocated page in the middle of an otherwise free region blocks every merge above it, so a system can have plenty of free pages and still fail an order-9 request. That is why Linux tracks migrate types and can compact memory: compaction moves movable pages out of a mostly free region so the freed buddies can merge into a large block.

> **key:** Buddy trades internal fragmentation (power-of-two rounding, up to about 50 percent) for fast, simple coalescing: the buddy is one XOR away. It suits page-granular, physically contiguous memory, which is why Linux uses it for its page allocator and builds smaller allocators on top.

**Quiz:** A free block of order 2 starts at pfn 12. Where is its buddy, and if the buddy is also free, where does the merged order-3 block start?
A. Buddy at pfn 16; merged block starts at 12
B. Buddy at pfn 14; merged block starts at 12
C. Buddy at pfn 8; merged block starts at 8
D. Buddy at pfn 4; merged block starts at 4

*Answer:* C. Buddy at pfn 8; merged block starts at 8. 12 in binary is 1100. Order 2 means flip bit 2 (value 4): 1100 XOR 0100 = 1000 = 8. The merged block starts at 12 AND 8 = 8, and covers pfn 8 to 15. Note that 16 is wrong: 12 to 19 would not be aligned to 8.

**Quiz:** `/proc/buddyinfo` shows thousands of free order-0 and order-1 blocks but zero free blocks at order 4 and above. A driver needs 64 KiB of physically contiguous memory (16 pages with 4 KiB pages). What is the most likely outcome?
A. It succeeds immediately, because enough pages are free in total
B. It fails or must wait for reclaim or compaction, because no free block of order 4 or higher exists
C. The buddy allocator merges non-adjacent order-1 blocks into one order-4 block
D. It succeeds, because buddy allocators have no external fragmentation

*Answer:* B. It fails or must wait for reclaim or compaction, because no free block of order 4 or higher exists. 16 pages is order 4. Only buddies can merge, and only when both are free, so scattered small blocks cannot be combined. The kernel would have to reclaim or migrate pages (compaction) to create a large enough free block. When only virtual contiguity is needed, vmalloc avoids the problem by mapping scattered pages; a driver that needs physically contiguous memory cannot use it.

## Lesson 4: The slab allocator: caches of ready-made objects

Jeff Bonwick designed the **slab allocator** for the kernel of SunOS 5.4 (Sun's Unix, sold as Solaris 2.4) and described it in a 1994 USENIX conference paper. Bonwick's starting observation: for many kernel objects, *initializing and destroying* the object costs more than allocating its memory. An object with an embedded mutex, a condition variable and some list heads has to have them set up every time with `malloc`, and torn down every time with `free`.

The fix is **object caching**: keep freed objects in their *constructed* state, so the next allocation of that type can skip the setup. A client creates one cache per object type and gives it a constructor and destructor:

- `kmem_cache_create(name, size, align, constructor, destructor)` creates the cache.
- `kmem_cache_alloc(cache, flags)` returns an object that is already constructed.
- `kmem_cache_free(cache, obj)` returns it, still constructed.

The constructor runs only when memory first enters the cache; the destructor only when memory leaves it (Linux kept these names but dropped destructors, and most Linux caches have no constructor either).

**Animation: Bonwick: frequent kernel allocations with and without object caching**
1. Without caching (SPARCstation-2 timings in microseconds, from the 1994 paper). Each operation pays for constructing the object every time.
2. With caching. Speedups range from 1.4x (allocb) to 5.1x (shalloc): the more setup an object needs, the more caching saves. (The paper's table also lists makepipe, 126 to 98 microseconds, left out here for scale.)

Under each cache sits the data structure that gave the allocator its name. A **slab** is one or more pages carved into equal-size objects, plus a **reference count** of how many are allocated and a free list of the rest.

For small objects (under 1/8 of a page) Bonwick stores the slab's bookkeeping at the end of the page itself, and each free object holds its free-list link inside its own memory. The link sits at the *end* of the buffer, not the start, to make debugging easier: the start of a structure is usually its busiest part, so a buffer modified after free more often leaves the list intact. For objects that are kept constructed, the allocator reserves one extra word per buffer for the link, so linking a free object never overwrites its constructed state. Finding the slab of an object is pure address arithmetic, and one TLB entry covers the objects and their metadata.

Objects of 1/8 of a page or more get a different layout (section 3.2.3 of the paper). Embedded slab data would waste too much (only one 2 KiB buffer would fit on a 4 KiB page), and a slab of several pages loses the trick of finding the slab data from a buffer's address.

So a large-object slab's pages hold only buffers. The slab data and one **bufctl** (buffer control record) per buffer are allocated elsewhere, from their own small-object caches, and a per-cache hash table maps a buffer's address to its bufctl. Freeing a large object therefore needs a hash lookup where a small object needed only address arithmetic.

**Animation: Two ways kmem_cache_free finds a buffer's slab**
1. Small objects: the slab data sits at the end of the buffer's own page, so rounding the address down to the page start finds it. No extra memory, no lookup.
2. Large objects: the slab's pages hold only buffers, so the address says nothing about where the metadata is. A hash lookup turns p into its bufctl.
3. The bufctl points to its slab data, where the refcount drops. The paper notes the same table doubles as a debug check: freeing an address it does not know is caught at once.

Take a cache of 400-byte objects on 4096-byte pages, ignoring the small metadata as Bonwick's example does. One slab holds $\lfloor 4096 / 400 \rfloor = 10$ objects and leaves 96 bytes over, that is 9.6 bytes per object, or 2.4 percent waste. In general, if a slab holds $n$ objects the waste is at most $1/n$. The reason: the leftover is smaller than one object (otherwise one more object would fit), so it is less than one n-th of the space the $n$ objects fill. So the allocator controls internal fragmentation by choosing the slab size; SunOS capped it at 1/8, that is 12.5 percent.

**Animation: One slab of 400-byte objects: allocate, free, reuse**
1. The cache grows: it takes a page from the page allocator, cuts it into 10 objects and runs the constructor on each. 96 bytes at the end are left over. refcount = 0.
2. Three kmem_cache_alloc calls pop objects 0, 1, 2 off the slab's free list. No constructor runs: they were built when the slab was created. refcount = 3.
3. Object 1 is freed. It goes back on the free list still constructed (its lock is still initialized). refcount = 2. Simplified: here the freed object becomes the head of the list.
4. The next allocation gets object 1 back immediately, with no construction cost. This is the whole point of object caching. refcount = 3.
5. After seven more allocations all 10 objects are in use (refcount = 10). The next allocation must use another slab, or grow the cache with a new page.

A cache usually owns many slabs, kept in three groups: slabs with every object allocated, slabs with some free, and slabs with every object free. (Linux's old SLAB allocator called these *full*, *partial* and *free*; Bonwick's paper confusingly calls a fully allocated slab "empty" and a fully free one "complete".) Allocation prefers partial slabs, so completely free slabs accumulate where they can be handed back. Reclaiming is trivial: when a slab's refcount reaches zero, its pages can return to the page supplier. No neighbor search or coalescing is needed.

**Animation: Slabs moving between lists as a cache grows and shrinks**
1. An empty cache: no slabs yet. The back end (grow, reap) is the only link to real memory.
2. First allocation: the cache grows by one slab from the page allocator. S1 now has 1 of 10 objects in use, so it sits on the partial list.
3. Nine more allocations fill S1. With nothing free it moves to the all-allocated list, where the allocator ignores it until something is freed.
4. The 11th allocation finds no partial slab, so the cache grows again: S2 joins the partial list.
5. All 10 objects in S1 are freed. Its refcount hits 0 and it moves to the all-free list. It is not returned at once: the next burst may need it (Bonwick kept a 15-second working set).
6. Memory pressure: the virtual memory system asks caches to give memory back, and S1's page goes back to the page allocator in one step. Only a refcount was needed, no coalescing.

Two more reasons slabs fragment less. First, a cache only ever holds one size, so it can never pile up useless slivers left over from splitting bigger blocks. Second, objects of one type tend to have similar lifetimes, so a slab is less likely to be pinned by a single long-lived object.

Bonwick also noticed a hardware effect. Power-of-two allocators place every object at the start of a 512-byte (or 256, 1024) boundary. A CPU cache is divided into **sets**, and some address bits pick the set that may hold a line. Buffers that all start on 512-byte boundaries share their low 9 address bits, so the bytes at the same offset in every buffer compete for the same sets. If the hot fields are the first 48 bytes of a 512-byte buffer, all objects hit the same cache sets and only 48/512, about 9 percent, of the cache is useful. **Slab coloring** shifts each new slab's first object by a different small offset, using the slab's leftover bytes. For 200-byte objects with 8-byte alignment, 20 objects use 4000 bytes, metadata 32, leaving 64: the colors are 0, 8, 16, ..., 64, then repeat.

**Predict:** Bonwick's alloc + free benchmark (no construction costs), in microseconds: `kmem_cache_alloc` 3.8, slab-backed `kmem_alloc` 4.7, the 4.4BSD (Berkeley Unix) power-of-two allocator 4.1, SVr4's (AT&T System V) buddy allocator 9.4. Why might `kmem_cache_alloc` beat `kmem_alloc` from the same allocator?

*Answer:* Because `kmem_cache_alloc` is handed the cache directly, while `kmem_alloc(size)` first has to work out which of its roughly 30 generic size caches (8 bytes to 9 KiB) to use. The paper also notes a mutex enter and exit pair cost 1.0 microseconds, so locking alone set a 2.0 microsecond floor for alloc plus free; the segregated-storage designs (those that keep a separate free list per size, like slab and the power-of-two allocator) were close to it.

> **key:** Slab = one cache per object size or type, slabs of whole pages cut into equal objects, a refcount per slab for trivial reclaim, and objects kept constructed between uses. It keeps rounding waste small and removes most external fragmentation for small, frequent objects, though partly used slabs remain (lesson 5 shows this).

**Quiz:** A slab holds 31 objects of 128 bytes in a 4096-byte page, with 32 bytes of in-page metadata. Without coloring, every slab's objects start at offset 0. What does coloring change?
A. It fits a 32nd object into the page by moving the metadata elsewhere
B. It uses the 96 leftover bytes to start each new slab's objects at a different offset, so hot fields of objects in different slabs map to different cache sets
C. It rounds the objects up to 256 bytes so each one is cache-line aligned
D. It marks freed objects with a pattern so use-after-free is detected

*Answer:* B. It uses the 96 leftover bytes to start each new slab's objects at a different offset, so hot fields of objects in different slabs map to different cache sets. 31 x 128 = 3968 bytes, plus 32 metadata leaves 96 spare bytes. Coloring spends that otherwise wasted space on an offset that varies per slab. (Filling freed memory with 0xdeadbeef is a separate debugging feature.)

**Quiz:** Why can the slab allocator reclaim memory without the coalescing step a buddy allocator needs?
A. Because it never returns memory to the system
B. Because objects are always freed in the order they were allocated
C. Because a slab is a whole page-sized unit with a refcount: when the count reaches zero the entire slab goes back, no matter where its neighbors are
D. Because slab objects are always 2^k bytes and aligned like buddies

*Answer:* C. Because a slab is a whole page-sized unit with a refcount: when the count reaches zero the entire slab goes back, no matter where its neighbors are. The slab, not the object, is the unit exchanged with the page allocator. Freeing an object only decrements its slab's count; when it hits zero the slab's pages return in one step.

**Quiz:** One cache holds 64-byte objects, another 3 KiB objects, both on 4 KiB pages. In Bonwick's design, which cache needs a hash table to free an object, and why?
A. The 3 KiB cache: its slab data and bufctls live off the slab, and a multi-page slab's buffer address no longer tells you where that data is
B. The 64-byte cache: so many buffers share a page that they must be told apart by hashing
C. Both caches, because every free must look up the object's constructor
D. Neither: the hash table exists only as a debugging aid and can be switched off

*Answer:* A. The 3 KiB cache: its slab data and bufctls live off the slab, and a multi-page slab's buffer address no longer tells you where that data is. 3 KiB is above 1/8 of a page, so it uses the large-object layout: buffers only on the slab pages, metadata elsewhere, and a hash from buffer address to bufctl. The 64-byte cache finds its slab data by rounding the address down to its page. The paper does use the table for debugging, but large caches need it to work at all.

## Lesson 5: Build it: a user-space slab pool and a buddy allocator in C

The last two lessons traced buddy and slab allocators through figures. This lesson writes both in C, small enough to read in one sitting, with a test harness that catches the classic bugs.

Start with a tiny version of the problem: a pool of 48-byte objects. `pool_alloc` pops an object off a free list, which is easy. The interesting part is `pool_free(p)`: it gets nothing but the pointer and has to find which slab `p` came from. Both programs below build with `cc -O2`; every output shown is from a real run.

**The slab pool.** Each slab is 64 KiB, starts at an address that is a multiple of 64 KiB, and keeps a 64-byte header at its start: the owning pool, the head of the free list, the number of objects in use (the refcount), the capacity, and links into the pool's list of slabs that still have room. Objects follow the header. With 48-byte objects, $(65536 - 64) / 48 = 1364$ exactly, with no spare bytes; 80-byte objects would fit 818 with 32 bytes over.

The alignment is what makes free cheap. Every address inside a slab shares the slab's upper bits, so `p & ~(SLAB_SIZE - 1)` clears the low 16 bits and lands on the header. It is the bump allocator's rounding trick from lesson 2, rounding down instead of up.

`mmap` only promises page alignment (4 KiB on typical x86-64, 16 KiB on Apple Silicon macOS), so `slab_new` maps twice the slab size, finds the 64 KiB boundary inside the mapping and unmaps the pieces before and after it. Then it threads the free list: each free object's first word points to the next free object.

Writing the link into the object's first word is fine here because the pool has no constructors. A pool that kept objects constructed would put the link in an extra word, as Bonwick does.

**Animation: One 64 KiB slab of 48-byte objects in the pool**
1. slab_new maps 64 KiB on a 64 KiB boundary, writes the 64-byte header and threads all 1364 objects onto the free list in address order. o0 is at offset 64. inuse = 0.
2. Three pool_alloc calls pop o0, o1 and o2 from the head of the list. The header's free pointer now holds o3 (0x1047e00d0). inuse = 3.
3. pool_free(0x1047e0070), which is o1. Clearing the low 16 bits gives 0x1047e0000, the header: no lookup, no size argument.
4. o1's first word is set to the old head (o3) and o1 becomes the new head. inuse = 2. The next pool_alloc returns o1 again, warm in cache.
5. When the last object comes back, inuse hits 0 and the slab leaves the list. With no spare yet it becomes the spare; a second empty slab would be unmapped.

```
#define SLAB_SIZE 65536
#define HDR 64
typedef struct Pool Pool;
typedef struct Slab {             /* lives in the first 64 bytes of each slab */
    Pool *pool; void *free;       /* free list threaded through free objects */
    struct Slab *next, *prev;     /* links in the pool's list of slabs with room */
    unsigned inuse, cap;          /* refcount and objects per slab */
} Slab;
struct Pool { size_t size; Slab *avail, *spare; int mapped; };

static Slab *slab_new(Pool *p) {  /* map 2x, keep the 64 KiB-aligned middle */
    char *raw = mmap(NULL, 2 * SLAB_SIZE, PROT_READ | PROT_WRITE,
                     MAP_PRIVATE | MAP_ANON, -1, 0);
    if (raw == MAP_FAILED) return NULL;
    char *s = (char *)(((uintptr_t)raw + SLAB_SIZE - 1) & ~(uintptr_t)(SLAB_SIZE - 1));
    if (s > raw) munmap(raw, s - raw);
    if (raw + 2 * SLAB_SIZE > s + SLAB_SIZE)
        munmap(s + SLAB_SIZE, raw + 2 * SLAB_SIZE - (s + SLAB_SIZE));
    Slab *sl = (Slab *)s;
    sl->pool = p; sl->inuse = 0; sl->cap = (SLAB_SIZE - HDR) / p->size;
    sl->free = NULL;
    for (unsigned i = sl->cap; i-- > 0;) {   /* thread the free list */
        void **obj = (void **)(s + HDR + i * p->size);
        *obj = sl->free; sl->free = obj;
    }
    p->mapped++;
    return sl;
}

```
*slab.c, part 1: the header and slab_new. MAP_ANON and MAP_ANONYMOUS are synonyms; Linux and macOS accept both.*

```
static void unlink_slab(Pool *p, Slab *s) {
    if (s->prev) s->prev->next = s->next; else p->avail = s->next;
    if (s->next) s->next->prev = s->prev;
}
static void push_slab(Pool *p, Slab *s) {
    s->prev = NULL; s->next = p->avail;
    if (p->avail) p->avail->prev = s;
    p->avail = s;
}
void *pool_alloc(Pool *p) {
    if (!p->avail) {
        Slab *s = p->spare ? p->spare : slab_new(p);
        if (!s) return NULL;
        p->spare = NULL; push_slab(p, s);
    }
    Slab *s = p->avail;
    void **obj = s->free;
    s->free = *obj; s->inuse++;
    if (!s->free) unlink_slab(p, s);         /* slab now full: off the list */
    return obj;
}
void pool_free(void *ptr) {
    Slab *s = (Slab *)((uintptr_t)ptr & ~(uintptr_t)(SLAB_SIZE - 1));
    Pool *p = s->pool;
    if (!s->free) push_slab(p, s);           /* was full: has room again */
    *(void **)ptr = s->free; s->free = ptr;
    if (--s->inuse == 0) {                   /* refcount 0: whole slab free */
        unlink_slab(p, s);
        if (!p->spare) p->spare = s;         /* keep one empty slab */
        else { munmap(s, SLAB_SIZE); p->mapped--; }
    }
}

```
*slab.c, part 2: the slab list, pool_alloc and pool_free. One empty slab is kept as a spare; any further empty slab is unmapped.*

**Animation: Tracing pool_free on o1**
1. Free o1. The pointer is all pool_free gets: no size, no pool.
2. Mask off the low 16 bits (SLAB_SIZE is 65536) to reach the header at the slab's start, and read the owning pool from it.
3. The slab still had free objects (head is o3), so it is already on the pool's list and no push is needed.
4. Push o1: its first word takes the old head, then the head points at o1.
5. Drop the refcount from 3 to 2. Not zero, so the slab stays where it is.
6. Much later the last object is freed: inuse goes from 1 to 0, the slab is unlinked and, since there is no spare, kept as the spare.

The harness allocates 5000 objects, shuffles the pointers, frees them all and counts mapped slabs along the way. 5000 objects need 4 slabs ($3 \times 1364 = 4092$ is too few). After half the frees all 4 slabs are still mapped: random frees leave every slab partly used, the slab-level version of the fragmentation from lesson 1. After the last free exactly one slab stays mapped, a one-slab version of Bonwick's working set.

```
48 B: 1364 objects, 0 spare bytes
80 B: 818 objects, 32 spare bytes
after 5000 allocs: 4 slabs mapped
objs[0]=0x1047e0040 slab=0x1047e0000 offset=64
after 2501 frees: 4 slabs mapped
after all frees: 1 slab mapped (the spare)
```
*Output of ./slab (clang -O2, also clean under -fsanitize=address). AddressSanitizer sees only the pool's mappings, not the objects inside them.*

Real allocators find an object's metadata in different ways. Bonwick puts small-object slab data at the end of the page; SLUB keeps it in the kernel's per-page metadata (lesson 6). mimalloc's original design masks a pointer down to a 4 MiB-aligned segment, exactly this trick at a larger size, while jemalloc and tcmalloc look the address up in a radix tree (a tree indexed by successive groups of the address bits) instead. jemalloc-mimalloc-tcmalloc covers those.

**The buddy allocator.** The second program manages a 1 MiB region as 256 pages of 4 KiB, orders 0 to 8, so the top block is all 256 pages. It only does the bookkeeping and never touches the memory, which is also true of the kernel's page allocator: it hands out page numbers and their metadata.

Two arrays carry the state. `state[pfn]` holds the order k when pfn is the first page of a free block of order k, and `NOT_FREE` otherwise: the PageBuddy flag and stored order from lesson 3 in one byte. The free lists are doubly linked through the index arrays `nxt` and `prv`, because a merge must unlink the buddy from the middle of its list, which Linux does with a list node inside each page's metadata.

```
#define NPAGES 256                 /* 1 MiB region of 4 KiB pages */
#define MAX_ORDER 8                /* orders 0..8, top block = 256 pages */
#define NOT_FREE 0xFF
static unsigned char state[NPAGES];   /* order if pfn heads a free block */
static int head[MAX_ORDER + 1], nxt[NPAGES], prv[NPAGES]; /* free lists */

static void list_add(int pfn, int k) {
    prv[pfn] = -1; nxt[pfn] = head[k];
    if (head[k] >= 0) prv[head[k]] = pfn;
    head[k] = pfn; state[pfn] = k;
}
static void list_del(int pfn, int k) {
    if (prv[pfn] >= 0) nxt[prv[pfn]] = nxt[pfn]; else head[k] = nxt[pfn];
    if (nxt[pfn] >= 0) prv[nxt[pfn]] = prv[pfn];
}
int buddy_alloc(int order) {
    int k = order;
    while (k <= MAX_ORDER && head[k] < 0) k++;    /* smallest order with a block */
    if (k > MAX_ORDER) return -1;
    int pfn = head[k];
    list_del(pfn, k); state[pfn] = NOT_FREE;
    while (k > order) {                           /* split, keep the low half */
        k--;
        list_add(pfn + (1 << k), k);              /* high half goes on list k */
    }
    return pfn;
}
void buddy_free(int pfn, int order) {
    while (order < MAX_ORDER) {
        int b = pfn ^ (1 << order);               /* the buddy's pfn */
        if (state[b] != order) break;             /* buddy in use or split */
        list_del(b, order);
        state[b] = NOT_FREE;                      /* b is no longer a free head */
        pfn &= b;                                 /* merged block starts lower */
        order++;
    }
    list_add(pfn, order);
}

```
*buddy.c without buddy_init (which empties every list and adds pfn 0 at order 8) and without the harness.*

**Animation: The state bytes during one buddy_free (first 16 pages)**
1. Setup: x (order 2) at pfn 0 and y (order 1) at 4 were freed; z (order 1) at 6 and w (order 3) at 8 are held. A dash is NOT_FREE. Pages 16 to 255 are free blocks of orders 4 to 7.
2. buddy_free(6, 1): the buddy is 6 XOR 2 = 4, and state[4] is 1, the same order. Unlink it, clear its byte, merge: pfn = 4 AND 6 = 4, order 2.
3. Next buddy: 4 XOR 4 = 0, and state[0] is 2. Merge again: pfn = 0, order 3. The bytes at 0 and 4 are both cleared because neither heads a list entry any more.
4. Next buddy: 0 XOR 8 = 8, held by w, so state[8] is NOT_FREE and the loop stops. list_add(0, 3) writes 3 into state[0]: one free order-3 block covering pages 0 to 7.

**Animation: Tracing buddy_free(6, 1)**
1. Free z: pfn 6, order 1.
2. Buddy at order 1: 6 XOR 2 = 4. state[4] is 1, equal to order, so it is a free block of the same size.
3. Unlink 4 from list 1, clear its byte, and move to the merged block: 4 AND 6 = 4, order 2.
4. Buddy at order 2: 4 XOR 4 = 0, state[0] is 2. Merge: 0 AND 4 = 0, order 3.
5. Buddy at order 3: 0 XOR 8 = 8. state[8] is NOT_FREE (255), so break.
6. Put the merged block on list 3 and mark its head.

The harness runs 50 rounds. Each round makes 200 attempts to allocate a random order from 0 to 3, then frees a random half of what is held. An `owner` array records which pages are held, and every allocation checks that none of its pages is already taken. At the end it frees everything and asserts that the region is again one order-8 block with every lower list empty. It passed for 30 different seeds, and under AddressSanitizer and UndefinedBehaviorSanitizer (compiler options, `-fsanitize=address,undefined`, that stop the program on an out-of-bounds or freed-memory access or on undefined behavior).

```
free blocks/order     o0  o1  o2  o3  o4  o5  o6  o7  o8
half freed, round 0:   3   9   9   5   1   0   0   0   0  (113 pages free)
all freed:             0   0   0   0   0   0   0   0   1  (256 pages free)
OK: region is one order-8 block again
```
*Output of ./buddy (seed 1). The columns are free blocks per order, the same layout as /proc/buddyinfo.*

Read the middle line the way you would read `/proc/buddyinfo`: 113 of 256 pages are free, 44 percent, yet the largest free block is a single order-4 block of 16 pages. Any request for 32 contiguous pages would fail. That is lesson 3's external fragmentation, in miniature.

**Predict:** Suppose `buddy_free` checks only that the buddy is free (`state[b] != NOT_FREE`) and not that its order matches. On a fresh region: allocate x at order 1 (pfn 0 and 1), then c and d at order 0 (pfn 2 and 3). Free c, then free x. What does the next order-2 allocation return?

*Answer:* x's buddy at order 1 is 0 XOR 2 = pfn 2. That page is free, but only as an order-0 block: pfn 3 still belongs to d. The buggy check merges anyway. The higher buddies (4, 8, 16, 32, 64, 128) really are free at matching orders, so the merge keeps climbing and the whole 256-page region lands on the order-8 list while d still holds page 3. Real output of the bugged build:

`free x then alloc order 2: got pfn 0 (pages 0 to 3), d still holds pfn 3`

The correct build returns pfn 4 instead. With the same bug the random harness stops at once with `DOUBLE ALLOC: page 10 handed out twice`. That is why `page_is_buddy` compares the stored order with the order being freed.

> **warn:** Timing this pool against malloc is easy to get wrong (microbenchmarking-pitfalls covers the traps). Here, 1 million 48-byte allocations then 1 million frees, 6 timed repeats after a warm-up in each of 4 runs: macOS malloc took 1.6 to 2.2 times as long per pair as the pool. The pool has no locks, one size and no size lookup, and objects were freed in a friendly order. Lesson 6 shows what such wins tend to be worth in whole programs.

> **key:** Both allocators are short because their layout does the work. An aligned slab turns "which slab is this?" into one AND. A per-block state of free plus order turns "can I merge?" into one XOR and one compare. Drop the alignment or the order check and you get silent memory corruption, not a crash.

**Quiz:** A teammate simplifies `slab_new` to a plain `mmap(NULL, SLAB_SIZE, ...)` with no trimming, since mmap already returns page-aligned memory. What breaks?
A. Nothing, because every page-aligned address is also 64 KiB aligned
B. pool_alloc, because the free list can no longer be threaded through the objects
C. Only performance, because unaligned slabs cost extra TLB misses
D. pool_free: masking a pointer to a 64 KiB boundary can land below the slab, so the code reads some other memory as the header

*Answer:* D. pool_free: masking a pointer to a 64 KiB boundary can land below the slab, so the code reads some other memory as the header. Page alignment (4 or 16 KiB) is weaker than 64 KiB alignment. If the slab starts at, say, 0x...4000, then p & ~0xFFFF rounds down to 0x...0000, which is not this slab's header. The pool reads a bogus pool pointer and free list. The 2x map-and-trim step exists to make the mask valid.

**Quiz:** Why does the toy buddy allocator keep its free lists doubly linked (`nxt` and `prv`) rather than as simple singly linked stacks?
A. Doubly linked lists use less memory per page
B. So that allocation can pick the lowest-address block first
C. Because a merge must remove the buddy from wherever it sits in its order's list, and that needs O(1) unlinking from the middle
D. Because the harness walks the lists backwards to print buddyinfo

*Answer:* C. Because a merge must remove the buddy from wherever it sits in its order's list, and that needs O(1) unlinking from the middle. Allocation only pops the head, which a stack handles. But when a block is freed its buddy can be anywhere in its list, and the merge must take it out. With a predecessor link that is constant time; a singly linked list would need a walk. Linux uses a list node in each struct page for the same reason.

## Lesson 6: How Linux stacks them, and how to choose

The three designs are rarely used alone. The Linux kernel is the clearest example. At the bottom, the **buddy page allocator** manages physical memory in blocks of $2^k$ pages. On top of it, the **slab layer** asks for whole slabs of pages and carves them into objects. Kernel code calls `kmem_cache_create` for frequently used types (the kernel's proc documentation cites network buffers and the directory entry cache of recently looked-up path names), and calls `kmalloc(size)` for everything else, which is served from a set of generic caches, one per size class.

**Animation: Where a kernel allocation actually comes from**
1. kmalloc(100) picks the smallest generic cache that fits. On a typical x86-64 build the classes are 8, 16, 32, 64, 96, 128, 192, 256, then powers of two, so 100 bytes come from kmalloc-128.
2. Usually a partial slab has a free object and the call ends here. Only when the cache has none does it request pages from the buddy allocator to build a new slab.
3. Hot types get their own cache via kmem_cache_create, so objects are exactly the right size. By default SLUB may still merge caches of similar size and flags into one; the slab_nomerge boot option turns that off.
4. Large buffers that only need to look contiguous to the CPU use vmalloc, which maps scattered single pages into one virtual range and so avoids high-order buddy requests.

The size-class rounding in `kmalloc` is internal fragmentation, measured in the same way as for buddy blocks. Using the class list from the kernel's `__kmalloc_index` (with an 8-byte minimum, as on x86-64):

- `kmalloc(100)` gets 128 bytes: 28 wasted (21.9 percent).
- `kmalloc(129)` gets 192: 63 wasted (32.8 percent).
- `kmalloc(300)` gets 512: 212 wasted (41.4 percent), because there is no class between 256 and 512.

The 96 and 192 classes exist precisely to soften the worst power-of-two cases. A type you allocate millions of times deserves its own cache.

A note on names. The kernel's slab layer has had several implementations. The original **SLAB** followed Bonwick's design with per-CPU and per-node queues (a node is a group of CPUs with its own local memory on a NUMA machine). **SLUB**, "the unqueued slab allocator" (Christoph Lameter, 2007), dropped most of those queues and moved per-slab metadata out of the slab and into the kernel's per-page metadata, keeping only a free list threaded through the free objects. SLOB ("simple list of blocks", a tiny allocator for very small systems) was removed in Linux 6.4 and SLAB in 6.8, so SLUB is now the kernel's only slab allocator, even though the interface is still called "slab". To inspect caches, read `/proc/slabinfo`.

SLUB has since grown queues again. Linux 6.18 added **sheaves**, which a cache could opt into: per-CPU arrays of pointers to free objects, refilled from and returned to a per-NUMA-node **barn** of full and empty sheaves, so most allocations and frees stay on the local CPU. In Linux 7.0 sheaves replaced SLUB's per-CPU slabs as its per-CPU caching layer. This is the magazine idea of Bonwick and Adams (2001), and thread-caches-magazines teaches it.

SLUB keeps each free object's free pointer inside the object: near the middle of the object by default, away from its edges where small overflows from neighbors land. If the cache has a constructor, SLUB moves the pointer just past the object (unless the cache names a field that may be overwritten), so linking never destroys constructed state, the same fix as Bonwick's extra word.

With `CONFIG_SLAB_FREELIST_HARDENED` the stored pointer is XORed with a per-cache random value and the byte-swapped address where it is stored, so a forged pointer written by a bug decodes to garbage. advanced-memory-exploitation explains why attackers go after this pointer.

**Animation: Bonwick 1994: total fragmentation under one workload sequence**
1. After boot on a 16 MB SPARCstation-1, each allocator ported into the same SunOS 5.4 kernel. Sequential fit (SunOS 4.1.3's free-list search, as in lesson 1) starts best here.
2. After a spike: 256 processes each open a socket, then exit. The power-of-two and buddy designs jump past 40 percent waste.
3. After a find over /usr: almost unchanged.
4. After the kenbus benchmark, a standard timesharing benchmark that creates heavy demand for user and kernel memory. Results are cumulative: slab ends at 14 percent, about half of the next best. One 1994 setup; your workload will differ.

**Choosing a design** comes down to what your objects look like:

- **Many objects with one shared lifetime** (per request, per frame, per compiler pass): an arena. Fastest possible allocation, free is a reset, but no individual frees and no destructors unless you add them.
- **Many objects of one type or size, freed individually**: a slab-style cache or pool. Constant-time alloc and free, low waste, objects can stay initialized.
- **Power-of-two chunks that must be contiguous and merge back** (pages, DMA buffers that a device reads or writes directly without the CPU, a GPU or shared-memory pool): a buddy allocator.
- **Anything else**: a general-purpose malloc. Modern ones such as jemalloc and tcmalloc (Google's thread-caching malloc) are mostly size classes (slab-like) on top of page-level management.

**Does a custom allocator pay off?** Berger, Zorn and McKinley (OOPSLA 2002) studied eight programs that use their own allocators, including the Apache web server and three programs from SPECint2000, a standard CPU benchmark suite (one of them GCC). For six of the eight, the general-purpose Lea allocator (Doug Lea's malloc, on which glibc malloc is based) was as fast or faster, and one custom allocator was actually slower.

The two that won both used regions (arenas), by up to 44 percent. But regions retained up to 230 percent more memory, because nothing in them can be freed individually. The authors' answer was **reaps**: regions that also allow freeing single objects. Measure before writing a pool; lesson 5's 2x tight-loop win says little about a whole program.

If the arena pattern fits, use an existing one: bumpalo in Rust, LLVM's `BumpPtrAllocator`, or C++17's `std::pmr::monotonic_buffer_resource`. Its deallocate does nothing; memory is released all at once when the resource is destroyed or `release()` is called. When its first buffer runs out it takes more from an upstream resource, in sizes that grow geometrically, and it is not thread-safe.

> **warn:** A pool or arena that never returns memory looks like a leak from the outside. Bonwick's caches give memory back under memory pressure, when the virtual memory system runs short of free pages; your custom pool should have some way to shrink (reset, trim, or a size cap).

> **tip:** Next in this track: memory fragmentation in depth, then thread caches and magazines (how per-CPU front ends remove the lock from slab allocation, and how allocators avoid false sharing), then how jemalloc, mimalloc and tcmalloc combine all of these. Related: huge-pages for the 2 MiB pages behind large arenas, and memory-reclamation for freeing objects that lock-free readers may still hold.

**Quiz:** A game allocates thousands of temporary objects while building each frame, and none of them is needed after the frame is drawn. Which allocator fits best?
A. A buddy allocator, so the temporary objects can merge back into big blocks
B. A slab cache per object type, so each object can be freed individually
C. The general-purpose malloc, because the objects have different sizes
D. A per-frame bump arena that is reset after the frame is drawn

*Answer:* D. A per-frame bump arena that is reset after the frame is drawn. All objects share one lifetime that ends at a known point, which is exactly the phase-oriented pattern bump allocation is built for: each allocation is a pointer add and freeing the whole frame is one reset.

**Quiz:** A driver calls `kmalloc(260)` a million times. Roughly how much memory is lost to size-class rounding, and what is the usual fix?
A. About 0.25 GB lost, since 260 rounds to 512; give the type its own kmem_cache
B. Nothing, because kmalloc returns exactly the requested size
C. About 0.06 GB lost, since 260 rounds to 320; use vmalloc instead
D. About 0.5 GB lost, since 260 rounds to 1024; allocate whole pages with alloc_pages

*Answer:* A. About 0.25 GB lost, since 260 rounds to 512; give the type its own kmem_cache. The classes go 256 then 512, so each 260-byte request occupies 512 bytes: 252 bytes x 1,000,000 = 252 MB, about 0.25 GB. A dedicated cache sized for the object (kmem_cache_create) removes almost all of that waste.

**Quiz:** In the kernel stack above, which layer is responsible for merging freed memory back into larger contiguous blocks?
A. The kmalloc size classes
B. The buddy page allocator
C. Each slab's free list
D. vmalloc

*Answer:* B. The buddy page allocator. Slabs reclaim by refcount and hand whole pages back; the buddy allocator then merges those pages with their buddies into higher-order blocks.

**Quiz:** A profile shows 2 percent of a service's CPU time inside malloc and free. A teammate's custom pool is 2x faster than malloc in a microbenchmark. What is the best case, and what should the team do?
A. About 50 percent less CPU, because allocation time halves
B. About 2 percent less CPU, because a pool makes allocation cost disappear
C. At most about 1 percent less CPU directly (half of 2 percent), so a custom pool is rarely worth its bugs; try a different general-purpose malloc, or an arena only if lifetimes really are phase-shaped
D. Nothing can be estimated without first rewriting the service

*Answer:* C. At most about 1 percent less CPU directly (half of 2 percent), so a custom pool is rarely worth its bugs; try a different general-purpose malloc, or an arena only if lifetimes really are phase-shaped. Only the 2 percent spent allocating can shrink. Halving it saves 1 percent; even an infinitely fast allocator saves 2, and layout effects elsewhere can go either way, so measure the whole program. Berger, Zorn and McKinley found general-purpose allocators matched most custom ones anyway; the real wins came from regions where lifetimes fit.

## Sources

- [Bonwick: The Slab Allocator, an Object-Caching Kernel Memory Allocator (USENIX 1994)](https://www.usenix.org/legacy/publications/library/proceedings/bos94/full_papers/bonwick.a)
- [Gorman: Understanding the Linux VM, ch. 6 Physical Page Allocation](https://www.kernel.org/doc/gorman/html/understand/understand009.html)
- [OSTEP: Free-Space Management (Arpaci-Dusseau)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf)
- [Linux source: mm/page_alloc.h (__find_buddy_pfn)](https://github.com/torvalds/linux/blob/master/mm/page_alloc.h)
- [Linux source: include/linux/slab.h (kmalloc size classes)](https://github.com/torvalds/linux/blob/master/include/linux/slab.h)
- [Linux kernel docs: Memory allocation guide](https://docs.kernel.org/core-api/memory-allocation.html)
- [Linux kernel docs: /proc filesystem (buddyinfo, slabinfo)](https://docs.kernel.org/filesystems/proc.html)
- [LWN: The SLUB allocator (2007)](https://lwn.net/Articles/229984/)
- [Kernelnewbies: Linux 6.8 (SLAB allocator removed)](https://kernelnewbies.org/Linux_6.8)
- [bumpalo documentation: bump allocation](https://docs.rs/bumpalo/latest/bumpalo/)
- [Fitzgerald: Always Bump Downwards (2019)](https://fitzgen.com/2019/11/01/always-bump-downwards.html)
- [LLVM BumpPtrAllocatorImpl reference](https://llvm.org/doxygen/classllvm_1_1BumpPtrAllocatorImpl.html)
- [Berger, Zorn, McKinley: Reconsidering Custom Memory Allocation (OOPSLA 2002)](https://people.cs.umass.edu/~emery/pubs/berger-oopsla2002.pdf)
- [Linux source: mm/page_alloc.c (set_buddy_order, alloc_pages_exact)](https://github.com/torvalds/linux/blob/master/mm/page_alloc.c)
- [Linux source: include/linux/mmzone.h (free_area, migrate types, per-CPU pages)](https://github.com/torvalds/linux/blob/master/include/linux/mmzone.h)
- [Linux source: mm/slub.c (sheaves, barn, free pointer placement)](https://github.com/torvalds/linux/blob/master/mm/slub.c)
- [LWN: Slab allocator: sheaves and any-context allocations](https://lwn.net/Articles/1016001/)
- [Kernelnewbies: Linux 6.18 (SLUB sheaves)](https://kernelnewbies.org/Linux_6.18)
- [Kernelnewbies: Linux 7.0 (per-CPU slabs replaced with sheaves)](https://kernelnewbies.org/Linux_7.0)
- [cppreference: std::pmr::monotonic_buffer_resource](https://en.cppreference.com/w/cpp/memory/monotonic_buffer_resource)
