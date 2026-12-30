# Buffer pools and page eviction: CLOCK, LRU-K, 2Q, ARC and S3-FIFO

How a database caches disk pages: the buffer manager and its latches, Belady's optimum and miss-ratio curves, LRU, CLOCK, LRU-K, 2Q, ARC, LIRS and S3-FIFO, write-back and pool sizing, and a simulator lab.

Storage, I/O and distributed · Core · 11 lessons · about 153 minutes · https://devdump.katkode.com/courses/buffer-pool-eviction

Why it matters: Buffer pools cache B-tree pages in memory.

Prerequisites: [B-trees vs LSM-trees and compaction](https://devdump.katkode.com/courses/btree-vs-lsm-compaction.md)

## What you will learn

- Explain how a buffer manager serves fetch and unpin with a page table, pins, dirty flags and partitioned latches
- Trace LRU, CLOCK, clock-sweep and Belady's MIN by hand and read a miss-ratio curve from stack distances
- Explain sequential flooding and why recency alone cannot protect a hot set from a scan
- Compute backward K-distances, including the correlated reference period, and pick the LRU-K victim
- Trace 2Q, ARC, LIRS, S3-FIFO and SIEVE and say which workload shapes each one handles
- Explain how background writers keep clean victims ready and size a pool next to the OS page cache
- Build a policy simulator, plot miss-ratio curves and check a real pool with pg_buffercache

## Lesson 1: The buffer pool: frames, a page table, pins and dirty pages

In the prerequisite course a B-tree was a tree of fixed-size **pages** on disk, and every lookup walks root to leaf, reading one page per level. Reading a page from disk is far slower than reading it from RAM, so a database keeps recently used pages in memory and serves repeat reads from there.

That in-memory cache is the **buffer pool**. CMU's 15-445 notes (Carnegie Mellon's introductory database systems course) describe it as an array of fixed-size **frames**, each able to hold one page, managed by the database itself rather than by the operating system.

Three pieces of bookkeeping make it work:

- The **page table**: an in-memory hash table from page id to the frame that holds it. Not to be confused with the on-disk page directory, which maps page ids to file locations.
- A **pin count** per frame: how many threads are using the page right now. A thread pins before it touches the page and unpins when done. A page with pin count above zero must not be evicted.
- A **dirty flag** per frame: set when a thread modifies the page. A dirty page must be written back to disk before its frame can be reused.

When a new page must come in and no frame is free, a component called the **replacer** picks a frame to free.

**Animation: What happens when a query asks for page 42**
1. The thread looks up page 42 in the page table. This is a hash lookup in memory, no disk involved.
2. Hit: the page is already in a frame. The thread pins it, uses it, and unpins it. Cost: a few memory accesses.
3. Miss and the pool is full: the replacer must choose a victim frame. Only unpinned frames qualify; the policy that picks among them is the subject of this course.
4. If the victim is dirty it must be written to disk first (the slow path). A clean victim is simply dropped (the fast path).
5. The page is read from disk into the freed frame, the page table now maps 42 to it, and the thread pins it. One miss cost one read and possibly one write.

The *replacement policy* (also called the eviction policy) decides which unpinned page leaves when a new page needs a frame. It matters because the **hit rate**, the fraction of page requests served from memory, decides how often queries wait on disk.

The 2Q paper opens with the observation that fetching from disk takes at least a factor of 1000 more time than fetching from a RAM buffer. Use that ratio in a simple model: the average cost of one page access, in units of one memory access, is $h + (1-h)R$ for hit rate $h$ and miss penalty $R$.

**Animation: Average page access cost vs hit rate**
1. With R = 1000, going from 90% to 99% hits cuts the average cost from 100.9 to 10.99, about 9x. Misses dominate the average long before the hit rate looks bad.
2. From 99% to 99.9% is another drop, to 1.999. Each extra nine matters, which is why a policy that wins a few percent of hit rate is worth real engineering. Simplified model: real costs also include writes of dirty victims.
3. R = 100 here: a faster device lowers the curve, and the labeled points (computed for R = 1000) no longer sit on it. Whenever R is much larger than 1, the miss term dominates.

> **key:** A buffer pool is a write-back page cache owned by the database. On a miss it must evict some *unpinned* page, and write it out first if it is *dirty*. Everything else in this course is about choosing that page well.

Why not just use the operating system's page cache through `mmap`? That system call maps a file into a process's virtual memory: reading an address whose page is not in memory triggers a **page fault**, and the OS loads the page from disk behind the scenes. The CMU notes list the problems: the OS can flush dirty pages at any time (bad for transaction safety), a thread can stall on a page fault the database did not expect, I/O errors surface as signals, and OS data structures add contention and TLB shootdowns. The notes add that the database knows its access patterns better than the OS. Owning the pool lets the database choose its own replacement policy, which is exactly what the rest of this course is about.

What would the operating system have to offer to fix this? The CMU notes list the partial remedies, `madvise` (access-pattern hints), `mlock` (keep pages resident) and `msync` (force dirty pages to be written now), and conclude that using them to make the OS behave correctly is just as onerous as managing memory yourself.

Some engines accept the tradeoff anyway. [LMDB](http://www.lmdb.tech/doc/) exposes its entire database in a memory map and returns data directly from the mapped memory, so it needs no page caching layer of its own; it pairs this with copy-on-write pages and a single writer at a time. When mmap wins and when it hurts is covered in system-calls-mmap; this course follows the engines that own their pool.

**Quiz:** A pool has 4 frames. All 4 pages are pinned by running queries, and a fifth query misses on a new page. What should a correct buffer manager do?
A. Evict the least recently used page anyway, since it is the best guess
B. Report that no frame is available, or make the request wait, because pinned pages cannot be evicted
C. Evict any dirty page after writing it back, because writing makes eviction safe
D. Pick a random page, since all are equally valid victims

*Answer:* B. Report that no frame is available, or make the request wait, because pinned pages cannot be evicted. Pinned means some thread is reading or writing that frame right now; evicting it would pull memory out from under that thread. PostgreSQL 17 and 18 raise the error "no unpinned buffers available" when the clock-sweep finds every buffer pinned (lessons 2 and 3). Writing a dirty page back does not make it unpinned.

**Quiz:** Two victims are equally old. Page X is clean, page Y is dirty. Why do many buffer managers prefer X?
A. Evicting X needs no disk write; evicting Y needs a write before the frame can be reused
B. Dirty pages are more likely to be accessed again soon
C. Clean pages take more memory than dirty pages
D. Y cannot be evicted until the transaction that dirtied it commits

*Answer:* A. Evicting X needs no disk write; evicting Y needs a write before the frame can be reused. The clean page is the fast path: drop it and reuse the frame. The dirty page needs a write first, which is why systems run a background writer that cleans dirty pages ahead of eviction (PostgreSQL's bgwriter, for example, the subject of lesson 10).

## Lesson 2: Building the buffer manager: fetch, pin, unpin and latches

Lesson 1 listed the bookkeeping: a page table, a pin count and a dirty flag per frame. Now turn it into code. A B-tree search that needs page 7 calls `fetch_page(7)`, reads the page, then calls `unpin_page(7, is_dirty)` to say it is done and whether it changed anything.

CMU 15-445's Fall 2023 project spells out this interface: `FetchPage(page_id)`, `UnpinPage(page_id, is_dirty)`, `NewPage`, `FlushPage`, `DeletePage` and `FlushAllPages`. `FetchPage` returns a null pointer when no frame is free and every other page is pinned, and `is_dirty` records whether the page was modified while it was pinned. The Fall 2024 version replaces manual unpinning with page guards (`CheckedReadPage` and `CheckedWritePage` return a `ReadPageGuard` or `WritePageGuard` that unpins when it goes out of scope).

**Animation: fetch_page and unpin_page on a 3-frame pool**
1. Start: page 4 in frame 0 (clean, unpinned), page 7 in frame 1 (dirty, unpinned), page 9 in frame 2 (pinned by a running query). A thread fetches 7: the page table has it.
2. Hit: pin it and tell the replacer frame 1 is not evictable. No disk I/O. When the thread finishes it calls unpin_page(7, False); the pin count returns to 0 and frame 1 is evictable again, now the most recently unpinned.
3. fetch_page(5) misses. There is no free frame, so the replacer (LRU over unpinned frames here) offers frame 0, holding page 4, the least recently unpinned.
4. Page 4 is clean: skip the write (the fast path) and remove 4 from the page table, so no other thread can find the old page in this frame.
5. Read page 5 into frame 0, set pins to 1 and the dirty flag to false, and publish the mapping. The caller now holds a pin on page 5.
6. fetch_page(6) misses. The only unpinned frame is frame 1, holding dirty page 7, so the slow path runs: write 7 back, then read 6.
7. fetch_page(8): pages 9, 5 and 6 are all pinned, so the replacer has nothing to offer and the call returns None. The caller must wait or report an error.

The trace is real output from a 60-line Python pool (one latch, an LRU replacer that tracks only unpinned frames, a fake disk that logs reads and writes). Note the order on a miss: choose a victim, write it if dirty, drop its old mapping, read, then publish the new mapping.

Two words that sound alike mean different things in a database. A **latch** protects an in-memory data structure, such as the page table, for the few instructions of one operation and needs no rollback. A **lock** protects logical database contents (rows, tables) for a transaction and must be able to roll back changes. The CMU notes draw this line; a buffer manager uses latches.

The project allows one latch held from the start to the end of every call. That is correct but serializes every page access in the system, hits included. PostgreSQL's buffer README records the same history: before release 8.1 one system-wide `BufMgrLock` protected everything and "unsurprisingly proved to be a source of contention".

Today the mapping from page tag (relation, fork and block number) to buffer is guarded by `NUM_BUFFER_PARTITIONS` locks, 128 in `lwlock.h`, chosen by the low-order bits of the tag's hash. A **backend** (PostgreSQL's per-connection server process) looking up a page takes its partition in shared mode, and the buffer must be pinned before that lock is released. Only reading in a page that is not yet cached needs a partition in exclusive mode, and that path waits on I/O anyway. Each buffer header has its own state word (pin count, usage count, flags), which current source updates with atomic compare-and-swap; a separate per-buffer content lock gives the right to read or modify the page itself.

**Animation: How a PostgreSQL backend finds and pins a buffer**
1. The backend hashes the page's tag (relation, fork, block number). The low-order bits of the hash choose one of 128 mapping partitions, so lookups of different pages rarely touch the same lock.
2. Holding that partition in shared mode, it looks the tag up in the shared hash table. Many backends can do this at once in the same partition.
3. Found: it pins the buffer by atomically incrementing the pin count (and the usage count) in the header, and only then releases the partition lock. A pinned buffer cannot be recycled.
4. To read tuples it takes the buffer's content lock in shared mode; to change them, exclusive. Content locks are short, and the pin is what keeps the page in memory between them.

**Predict:** Two backends miss on the same page at the same moment. Both looked it up under the shared partition lock, found nothing, released it and picked victim buffers. Does PostgreSQL read the page from disk twice?

*Answer:* **No.** Each backend then takes the partition lock in exclusive mode and calls `BufTableInsert`. The second one finds an entry already there (the source comment says "Got a collision. Someone has already done what we were about to do"), unpins its own victim and pins the existing buffer instead.

That buffer is not valid yet, because the first backend is still reading it. The reader set the `BM_IO_IN_PROGRESS` flag before starting the read, so the second backend waits for the flag to clear (it sleeps on the buffer's condition variable) and then uses the page. One read, one copy of the page in memory.

```
/* src/backend/storage/buffer/bufmgr.c, BufferAlloc (trimmed; not run here) */
newHash = BufTableHashCode(&newTag);
newPartitionLock = BufMappingPartitionLock(newHash);   /* 1 of 128 */

LWLockAcquire(newPartitionLock, LW_SHARED);
existing_buf_id = BufTableLookup(&newTag, newHash);
if (existing_buf_id >= 0) {
    buf = GetBufferDescriptor(existing_buf_id);
    valid = PinBuffer(buf, strategy, false);   /* pin before unlocking */
    LWLockRelease(newPartitionLock);
    ...
}
LWLockRelease(newPartitionLock);           /* miss: do not hold it while evicting */

victim_buffer = GetVictimBuffer(strategy, io_context);  /* clock-sweep, maybe a write */

LWLockAcquire(newPartitionLock, LW_EXCLUSIVE);
existing_buf_id = BufTableInsert(&newTag, newHash, victim_buf_hdr->buf_id);
if (existing_buf_id >= 0) {
    /* Got a collision. Someone has already done what we were about to do. */
    UnpinBuffer(victim_buf_hdr);
    existing_buf_hdr = GetBufferDescriptor(existing_buf_id);
    valid = PinBuffer(existing_buf_hdr, strategy, false);
    LWLockRelease(newPartitionLock);
    ...
}
```
*Source excerpt from PostgreSQL's development branch, trimmed: the shared-mode lookup, the unlocked victim search and the collision check. Shown for reading, not run here.*

**Pin bugs** are the classic buffer manager failure. A pin that is never released makes its frame permanently unevictable. The Fall 2023 Project 2 page (its page-guard task) describes the symptom: the pool keeps running with effectively fewer frames, more pages swap in and out of disk, and the bug is hard to detect. Leak enough pins and every frame is pinned: `FetchPage` returns null, and PostgreSQL 17 and 18 raise the error "no unpinned buffers available" (the development source words it "could not find an unpinned shared buffer").

Page guards in the Fall 2024 project and resource owners in PostgreSQL exist to make leaks impossible or loud. PostgreSQL also allows long pins on purpose (a sequential scan holds a pin on its current page while it works through the tuples) but forbids holding pins across transaction boundaries.

**Quiz:** A code path in your engine fetches an index page on an error branch and returns without unpinning it. Each call leaks one pin, and the pool has 1000 frames. What do users see first?
A. An immediate crash on the first leaked pin
B. Corrupted pages, because the leaked page is written while pinned
C. A slowly falling hit rate as fewer frames can be evicted, then, once every frame is pinned, fetches that fail or wait
D. Nothing, because the replacer evicts pinned pages when it runs out of choices

*Answer:* C. A slowly falling hit rate as fewer frames can be evicted, then, once every frame is pinned, fetches that fail or wait. A pinned frame is just excluded from eviction, so the pool silently shrinks. Performance degrades first; only when all frames are pinned does FetchPage return null or PostgreSQL raise its no-unpinned-buffers error. A correct replacer never evicts a pinned page.

When the whole working set fits in memory, misses are rare and the cost moves to hits. LeanStore (Leis et al., ICDE 2018) points out that in the canonical design every page access needs a hash table lookup to turn a page id into a pointer, and that the latches involved do not scale on many cores. Its answer is **pointer swizzling**: once a child page is in memory, the parent's reference holds a raw pointer instead of a page id, so a hit is a well-predicted branch. Eviction picks random pages to unswizzle into a cooling FIFO (about 10% of the pool); a page touched while cooling is swizzled back with no I/O.

vmcache (Leis et al., SIGMOD 2023) instead reserves anonymous virtual memory for the whole database, reads pages into it with `pread`, and evicts with `madvise(MADV_DONTNEED)`, so the CPU's page table and TLB do the translation while the database keeps control of faulting and eviction. Unlike swizzling it supports pages with several incoming references, such as graphs.

> **key:** Pin before touching a page, unpin when done, and mark it dirty if you changed it. Hold latches for microseconds and never across I/O: PostgreSQL looks up under a shared partition latch, releases it before searching for a victim, and rechecks for a collision before installing the new page.

**Quiz:** Why does PostgreSQL release the mapping partition lock before calling GetVictimBuffer on a miss, instead of holding it in exclusive mode throughout?
A. Victim search may write a dirty page to disk; holding the partition lock would block every lookup in that partition for the whole I/O
B. The partition lock cannot be held by two backends at once in any mode
C. GetVictimBuffer needs the same partition lock in shared mode and would deadlock
D. Releasing it lets the bgwriter evict the page being read

*Answer:* A. Victim search may write a dirty page to disk; holding the partition lock would block every lookup in that partition for the whole I/O. Choosing a victim can involve flushing a dirty buffer. Holding an exclusive partition lock across that write would stall every backend whose page hashes to the same partition. The cost of releasing it is the race the code then handles: another backend may insert the same tag first, which the collision check detects.

## Lesson 3: LRU, CLOCK and PostgreSQL clock-sweep on a 4-frame pool

**LRU** (least recently used) evicts the page whose last access is oldest. The idea: a page used recently will probably be used again soon (temporal locality). Implement it with a doubly linked list plus the page table: on every hit, unlink the page and move it to the most-recent end; on eviction, take the page at the least-recent end.

Watch it on a pool of 4 frames and the reference string A B C D A E B F A G.

**Animation: LRU on 4 frames (left = least recent)**
1. Step 1: A is a miss. A free frame takes it.
2. Step 2: B is a miss. A free frame takes it.
3. Step 3: C is a miss. A free frame takes it.
4. Step 4: D is a miss. A free frame takes it.
5. Step 5: A is a hit. A moves to the most recent end (right). Every hit reorders the list.
6. Step 6: E is a miss. The pool is full, so the least recently used page B (leftmost) is evicted.
7. Step 7: B is a miss. The pool is full, so the least recently used page C (leftmost) is evicted.
8. Step 8: F is a miss. The pool is full, so the least recently used page D (leftmost) is evicted.
9. Step 9: A is a hit. A moves to the most recent end (right). Every hit reorders the list.
10. Step 10: G is a miss. The pool is full, so the least recently used page E (leftmost) is evicted. Total: 2 hits out of 10.

LRU's weakness in a database is first its cost; lesson 5 shows its choices failing under scans. Every hit, even a read, rewrites the shared list. With many threads hitting the pool, they all contend for the latch (lesson 2) that protects that list.

**CLOCK** approximates LRU without the list. Frames sit in a circle, each with one **reference bit**, and a **clock hand** remembers its position between evictions. A hit sets the bit to 1. To evict, the hand sweeps: a frame with bit 1 gets a second chance (bit cleared to 0, move on); the first frame with bit 0 is the victim.

**Predict:** Same 4 frames, same string. After A B C D every bit is 1, and step 5 hits A (its bit stays 1). At step 6, E misses. Which page does CLOCK evict?

*Answer:* **A**, the page that was just hit. The hand starts at frame 0 and finds A, B, C, D all with bit 1. It clears all four, wraps around, and frame 0 (A) now has bit 0. When every bit is set, CLOCK cannot tell pages apart and degrades to FIFO. LRU would evict B here. One bit is a coarse summary of recency.

**Animation: CLOCK on 4 frames, same reference string**
1. Step 1: A is a miss. It fills a free frame with its bit set to 1.
2. Step 2: B is a miss. It fills a free frame with its bit set to 1.
3. Step 3: C is a miss. It fills a free frame with its bit set to 1.
4. Step 4: D is a miss. It fills a free frame with its bit set to 1.
5. Step 5: A is a hit. Its reference bit is set to 1. Nothing moves: a hit is just one bit write.
6. Step 6: E misses. All four bits are 1, so the hand clears A, B, C, D in turn, wraps to frame 0, and evicts A, even though A was just hit. With every bit set, CLOCK behaves like FIFO.
7. Step 7: B is a hit. Its reference bit is set to 1. Nothing moves: a hit is just one bit write.
8. Step 8: F misses. The hand is at frame 1: B has bit 1 (it was hit at step 7), so B gets a second chance and its bit is cleared. C has bit 0 and is evicted.
9. Step 9: A is a miss. The hand finds D with bit 0 and evicts it.
10. Step 10: G misses. The hand is at frame 0: E has bit 1, so it is cleared and spared. B has bit 0 and is evicted. Total: 2 hits, same count as LRU here, but different victims.

PostgreSQL's buffer manager uses a generalization called **clock-sweep**. Instead of one bit, each buffer has a `usage_count`. Pinning a buffer increments it, up to `BM_MAX_USAGE_COUNT`, which is 5 in the source. The sweep decrements a nonzero count and moves on; it takes the first unpinned buffer whose count is already 0.

The source comment explains the cap: a large maximum would approximate LRU better, but finding a victim can take as many as `BM_MAX_USAGE_COUNT + 1` complete cycles of the hand, so the value is kept small.

**Animation: Clock-sweep picks a victim for E (usage counts capped at 5)**
1. Same string with usage counts. After A B C D and the hit on A, the counts are A=2, B=1, C=1, D=1 (a load sets 1, the hit on A adds 1). E misses; the hand is at frame 0.
2. Frame 0 holds A with usage 2. Not 0, so it is decremented to 1 and the hand moves on.
3. B, C and D each go from 1 to 0 as the hand passes. One full revolution done, nothing evicted yet.
4. Second lap: A goes from 1 to 0. A survives this eviction because its extra hit bought it one more lap.
5. B is unpinned with usage 0: it is the victim. Unlike plain CLOCK (which evicted A), the count remembered that A was used twice.

```
/* src/backend/storage/buffer/freelist.c, StrategyGetBuffer (trimmed) */
trycounter = NBuffers;
for (;;)
{
    buf = GetBufferDescriptor(ClockSweepTick());   /* atomic fetch-add on the hand */
    old_buf_state = pg_atomic_read_u64(&buf->state);
    for (;;)
    {
        local_buf_state = old_buf_state;
        if (BUF_STATE_GET_REFCOUNT(local_buf_state) != 0)
        {
            if (--trycounter == 0)
                ereport(ERROR, ... errmsg("could not find an unpinned shared buffer"));
            break;                                 /* pinned: skip */
        }
        if (BUF_STATE_GET_USAGECOUNT(local_buf_state) != 0)
        {
            local_buf_state -= BUF_USAGECOUNT_ONE; /* second chance */
            if (pg_atomic_compare_exchange_u64(&buf->state, &old_buf_state,
                                               local_buf_state))
            {
                trycounter = NBuffers;
                break;
            }
        }
        else
        {
            local_buf_state += BUF_REFCOUNT_ONE;   /* usage 0: pin it, victim */
            if (pg_atomic_compare_exchange_u64(&buf->state, &old_buf_state,
                                               local_buf_state))
                return buf;
        }
    }
}
```
*The real loop, trimmed from StrategyGetBuffer in PostgreSQL's freelist.c (development branch; shown for reading, not run here). The hand is an atomic counter, and a compare-and-swap either decrements the usage count or pins the victim, so no buffer header lock is taken.*

> **warn:** CLOCK is not "LRU but cheaper" in every case. It only approximates recency, and when all bits are set it evicts in plain circular order. Its win is that a hit costs one bit or counter update with no shared list to reorder.

**Quiz:** Why does PostgreSQL cap `usage_count` at a small number like 5 rather than letting it grow without limit?
A. A larger cap would use too much memory per buffer header
B. With a larger cap, pinned buffers could be evicted
C. The sweep may need up to cap + 1 full laps to find a victim, so a large cap makes eviction slow
D. Counts above 5 overflow and wrap to 0

*Answer:* C. The sweep may need up to cap + 1 full laps to find a victim, so a large cap makes eviction slow. The source comment says exactly this tradeoff: a large maximum approximates LRU, but each lap only decrements every count by one, so eviction could take as many as BM_MAX_USAGE_COUNT + 1 complete cycles of the hand.

**Quiz:** A pool serves 64 threads doing mostly read hits. Which policy causes the most contention, and why?
A. CLOCK, because every hit moves the hand
B. LRU with a shared linked list, because every hit must relink the page at the head under a latch
C. Clock-sweep, because every hit sweeps all buffers
D. None; replacement policies only run on misses

*Answer:* B. LRU with a shared linked list, because every hit must relink the page at the head under a latch. Under LRU a hit is a write to a shared structure. Under CLOCK or clock-sweep a hit only sets a bit or bumps a per-buffer counter; the hand moves only on misses. Option D is the misconception: LRU's bookkeeping runs on every hit.

## Lesson 4: The yardstick: Belady's optimal policy and miss-ratio curves

Lesson 3 traced LRU and CLOCK on the string A B C D A E B F A G with 4 frames and got 2 hits each. Is 2 good? You cannot tell without knowing the best possible score.

The operating systems course introduced **Belady's MIN** (Laszlo Belady, 1966): on a miss, evict the page whose next use is furthest in the future. OSTEP calls it the optimal policy because it leads to the fewest misses overall. It needs the future, so no real buffer pool can run it, but a simulator replaying a recorded trace can, and that turns it into a yardstick: it bounds how much any policy could ever gain on that trace.

**Animation: Belady's MIN on 4 frames, same string**
1. Same 4 frames and string as lesson 3. After A B C D the pool is full. The bottom row shows the time of each page's next use (times 1 to 10).
2. Time 5: A hits. Its next use is now time 9.
3. Time 6: E misses. MIN evicts the page used furthest in the future. C and D are never used again, so either is a perfect victim; take the leftmost, C.
4. Time 7: B hits (CLOCK also hits here; LRU had evicted B at time 6). B is never used again after this.
5. Time 8: F misses. Only A will be used again (time 9), so MIN keeps A and evicts the leftmost never-used page, B. LRU evicted D here, but at time 6 it had evicted B.
6. Time 9: A hits. Time 10: G misses (no page is used again, any victim works). MIN: 3 hits out of 10. LRU and CLOCK: 2. No policy can do better than 3 on this string with 4 frames.

So on this string LRU reached 2 of the 3 hits any policy could get. Reporting "LRU gets 20% hits and the optimum is 30%" is far more informative than either number alone, which is exactly OSTEP's argument for always computing the optimum in a study.

The second tool answers a different question: how does the hit rate change with pool size? Mattson, Gecsei, Slutz and Traiger (1970) noticed that some policies have an **inclusion property**: a cache of size $z+1$ always holds everything a cache of size $z$ holds. SHARDS (Waldspurger et al., FAST 2015) lists LRU, LFU (least frequently used) and MRU (most recently used: evict the newest page) among these **stack algorithms**; OSTEP calls it the stack property and notes that FIFO and Random lack it, which is why FIFO can show Belady's anomaly (more frames, more misses).

For LRU, keep one stack of every page ever seen, most recent on top. On each reference, the **stack distance** is the page's depth in that stack (1 = top), or infinity on a first reference; then move the page to the top. Equivalently, it is one more than the number of distinct other pages referenced since the previous access (SHARDS calls that count the reuse distance).

The rule that makes it powerful: a reference hits in an LRU cache of $c$ frames exactly when its stack distance is at most $c$. So one pass over a trace, recording a histogram of distances, gives the hit count for every cache size at once.

**Animation: Stack distances for A B C D A E B F A G**
1. The LRU stack lists pages from most recent (left) to least recent. The first four references are first-time misses: distance infinite (shown as inf).
2. Time 5: A is at depth 4 in the stack, so its stack distance is 4. It moves to the top. A cache of 4 or more frames hits here; 3 or fewer misses.
3. Time 7: B is at depth 5 (E, A, D and C were used since). Only a cache of at least 5 frames hits. Time 6 (E) was a first-time miss.
4. Times 8 to 10: F is new, A is at depth 4, G is new. The distances are inf x4, 4, inf, 5, inf, 4, inf. One pass, and every cache size can be read off.

Read the histogram: two references at distance 4, one at distance 5, seven infinite. LRU therefore has 0 hits with 1 to 3 frames, 2 hits with 4 frames and 3 hits with 5 or more. Divide misses by references to get the **miss ratio**, and plot it against cache size: that is a **miss-ratio curve** (MRC). The chart compares it with MIN, computed by simulating each size.

**Animation: Miss ratio by number of frames (computed)**
1. LRU on A B C D A E B F A G, read straight from the stack distances: 100% misses up to 3 frames, 80% at 4, 70% from 5 on. Seven of the ten references are first uses, so 70% is the floor for any policy.
2. Belady's MIN, simulated per size: 100%, 80%, 70%, 70%, 70%, 70%. It reaches the 70% floor with only 3 frames; LRU needs 5. The gap between the curves is what a smarter policy could win.

**Predict:** Take a loop over five pages, A B C D E repeated three times (15 references; lesson 5 returns to it as a repeated scan). It has a stack distance of 5 for every reference after the first lap. Sketch LRU's miss-ratio curve for 1 to 6 frames.

*Answer:* **A cliff.** Five first-time misses, then ten references at distance 5. With 1 to 4 frames every reference misses (100%). With 5 or more frames only the five first uses miss: 5 / 15 = 33.3%. Nothing in between.

MIN, simulated, degrades gracefully instead: 100% at 1 frame, then 80%, 60%, 46.7% (8 hits at 4 frames) and 33.3% at 5. A pool one page short of a repeated scan is the worst place to be under LRU.

**Animation: The loop of 5 pages: LRU's cliff (computed)**
1. LRU on A B C D E x3: every reuse is at distance 5, so the curve is flat at 100% until 5 frames, then drops straight to the 33.3% floor of five first-time misses.
2. MIN on the same loop: 100%, 80%, 60%, 46.7%, 33.3%, 33.3%. At 4 frames it still gets 8 hits by keeping some loop pages instead of evicting the one needed next.

Reading a real MRC: a **knee** is where adding memory stops paying (the curve flattens), and a **cliff** is a sudden drop at the size where a repeated working set or loop finally fits. To size a pool, find the knee, or the first size past a cliff, and check what the remaining misses cost. Being just short of a cliff is the worst choice under LRU: you pay for nearly the whole loop's memory and get nothing for it.

Exact MRCs are expensive on long traces: the balanced-tree method takes $O(N \log M)$ time and $O(M)$ space for $N$ references to $M$ distinct blocks. SHARDS samples instead: it keeps only references to locations with $\text{hash}(L) \bmod P < T$, a sampling rate $R = T/P$, and scales each measured distance by $1/R$. The paper reports that $R = 0.001$ gives very accurate curves for most workloads, and that a fixed 1 MB footprint gave mean absolute miss-ratio errors below 0.01.

> **warn:** One stack pass only gives the MRC of a stack algorithm. CLOCK is not one: on the same string, simulation gives CLOCK 2 hits with 5 frames while LRU gets 3. For CLOCK, ARC or any policy in lessons 8 and 9, simulate each size (SHARDS also scales down whole simulations: a cache of $R$ times the size on the sampled trace).

**Quiz:** A trace has these LRU stack distances, each counted once: 1, 2, 2, 3, 6, 6, 6, inf, inf, inf. How many hits does an LRU pool of 4 frames get, and of 6 frames?
A. 4 frames: 3 hits; 6 frames: 6 hits
B. 4 frames: 4 hits; 6 frames: 7 hits
C. 4 frames: 4 hits; 6 frames: 4 hits
D. 4 frames: 7 hits; 6 frames: 7 hits

*Answer:* B. 4 frames: 4 hits; 6 frames: 7 hits. A reference hits in a pool of c frames when its distance is at most c. Distances 1, 2, 2, 3 are at most 4: 4 hits. Adding 6, 6, 6 gives 7 hits at 6 frames. The three infinite distances are first uses and miss at every size.

**Quiz:** Your measured MRC for a reporting workload drops from 60% to 8% misses between 20 GB and 22 GB of pool and is flat after that. The server can give the pool 21 GB. What is the right reading?
A. 21 GB is fine: it is halfway, so expect about 34% misses
B. The curve is wrong, because MRCs never have cliffs
C. Use 10 GB: the curve says memory does not matter below 20 GB
D. Buy more memory or shrink the working set: at 21 GB you are just short of a cliff and likely to see close to the 60% side

*Answer:* D. Buy more memory or shrink the working set: at 21 GB you are just short of a cliff and likely to see close to the 60% side. A cliff means a reused set (often a loop or repeated scan) fits only past a threshold. Under LRU, being slightly short behaves like being far short, as with the loop above. Interpolating linearly across a cliff is the misconception. Getting past 22 GB, or a scan-resistant policy, is what helps.

## Lesson 5: Sequential flooding: how one scan wipes out the hot set

LRU and CLOCK both assume that a page touched recently will be touched again. A large **sequential scan** breaks that assumption: it reads many pages exactly once, and each one becomes the most recently used page in the pool. The CMU notes call the result **sequential flooding**: the scan fills the pool with pages nobody will reread and pushes out the hot pages other queries need. Those pages, the ones queries read again and again, are called the **hot set**.

The chart below also includes two scan-resistant policies taught in lessons 6 and 7: LRU-2, which ranks pages by their second most recent reference, and 2Q, which lets a page into its main queue only after a second reference.

**Predict:** Back to lesson 4's loop: 4 frames, LRU, A B C D E three times. Lesson 4's chart said every reference misses. Which page does each miss evict, and how does that differ from what MIN evicts?

*Answer:* **Each miss evicts exactly the page needed soonest**: E evicts A, then A evicts B, and so on, so 0 hits out of 15; CLOCK also gets 0. MIN evicts the page needed furthest ahead and gets 8 hits. A loop just one page larger than the pool is LRU's worst case, and it is the shape of a repeated scan over a table slightly bigger than memory.

**Animation: Hot-page hit rate before and during a scan (simulated)**
1. Simplified model: 100 frames, a hot set of 60 pages read uniformly at random, plus 10% one-off reads of cold pages; 2,000 references to warm up, then 2,000 measured. Every policy keeps the hot set: 98.1% to 100.0% hits.
2. Now a 600-page scan runs, alternating one scan page with one hot read. LRU drops to 67.3% and CLOCK to 61.7%: each scan page enters as most recent and pushes out hot pages. Clock-sweep's counts help (75.0%).
3. LRU-2 and 2Q keep 100.0% of hot reads as hits: a page seen only once is the first to go, so scan pages evict each other. Averages over 5 random seeds; LRU-2 here keeps unlimited history, a simplification.

```
import random
from policies import LRU, Clock, LRU2, TwoQ

def trace(seed):
    rng, cold, t = random.Random(seed), 10**6, []
    def hot(): return ('hot', rng.randrange(60))      # hot set: 60 pages
    def mixed():                                      # 10% one-off cold reads
        nonlocal cold
        if rng.random() < 0.1:
            cold += 1; return ('cold', cold)
        return hot()
    t += [('warm',) + mixed() for _ in range(2000)]
    t += [('before',) + mixed() for _ in range(2000)]
    for i in range(600):                              # scan of 600 new pages,
        t.append(('during', 'scan', 10**8 + i))       # alternating with hot reads
        t.append(('during',) + hot())
    return t

policies = {'LRU': lambda: LRU(100), 'CLOCK': lambda: Clock(100),
            'Clock-sweep': lambda: Clock(100, cap=5),
            'LRU-2': lambda: LRU2(100), '2Q': lambda: TwoQ(100, kin=25, kout=50)}
for name, make in policies.items():
    hits = {'before': 0, 'during': 0}; reads = {'before': 0, 'during': 0}
    for seed in range(5):
        p = make()
        for phase, kind, page in trace(seed):
            hit = p.access(page)
            if kind == 'hot' and phase in hits:
                reads[phase] += 1; hits[phase] += hit
    print(f"{name:12s} before {100*hits['before']/reads['before']:5.1f}%"
          f"  during scan {100*hits['during']/reads['during']:5.1f}%")
```
*The simulation behind the chart. Its output is the chart's numbers (averaged over 5 seeds). The policy classes come from lesson 11's lab, where you can vary the hot set, the scan length or the pool size.*

Why does clock-sweep with a cap of 5 do better than one-bit CLOCK? A hot page hit several times accumulates a count of up to 5, and the hand must pass it that many times before it can be evicted. A scan page enters with a count of 1 and is never touched again, so it becomes evictable after one pass. Frequency, not just recency, protects the hot set.

The CMU notes list three families of fixes:

1. **Track more history**, as LRU-K does: rank pages by their K-th most recent access, so a page touched once ranks below any page touched twice.
2. **Localize per query**: give a scan its own small set of frames so it recycles them instead of the whole pool. PostgreSQL's ring buffers (lesson 7) do this.
3. **Priority hints**: let the query executor tell the pool whether a page is worth keeping, for example index inner nodes versus table pages read by a scan.

> **key:** Recency alone cannot tell a hot page from a page that was just read once. Every scan-resistant policy adds some second signal: a count, a second reference, or knowledge of which query read the page.

**Quiz:** In the simulation, LRU loses more hot hits during the scan than clock-sweep with a cap of 5. What is the main reason?
A. Hot pages build up usage counts, so the hand must pass them several times before evicting them, while scan pages are evictable after one pass
B. Clock-sweep evicts scan pages first because it knows they are sequential
C. Clock-sweep has more frames than LRU in the simulation
D. LRU evicts dirty pages first

*Answer:* A. Hot pages build up usage counts, so the hand must pass them several times before evicting them, while scan pages are evictable after one pass. Both policies have 100 frames and neither knows about scans. The difference is the counter: a page hit repeatedly survives several sweeps, while a page loaded once with count 1 is evictable after one sweep. It is still not perfect, which is why its bar does not reach 100%.

**Quiz:** A nightly report scans a 50 GB table on a server whose buffer pool is 32 GB, under plain LRU. What happens to the next morning's OLTP queries (online transaction processing: many short reads and writes of individual rows)?
A. Nothing; LRU keeps their pages because they were used more often
B. They get faster, because the pool is now warm
C. The scan fails because it does not fit in the pool
D. They see a burst of misses, because the scan's pages displaced their hot pages

*Answer:* D. They see a burst of misses, because the scan's pages displaced their hot pages. LRU only knows the time of the last reference. After the scan, the pool holds the most recent 32 GB of the scan, and the OLTP hot set has to be read back from disk. Frequency is invisible to plain LRU.

## Lesson 6: LRU-K: evict by the K-th most recent reference

O'Neil, O'Neil and Weikum (SIGMOD 1993, a leading database research conference) pinned LRU's problem down precisely: it decides what to drop based on too little information, only the time of the last reference. Their Example 1.1: random customer lookups through a B-tree, with 100 index leaf pages and 10,000 record pages, alternating leaf then record.

Each lookup hits one random leaf and one random record, so a given leaf page receives a fraction $0.5/100 = 0.005$ of all references, and a given record page only $0.5/10000 = 0.00005$, a hundred times less. With 101 frames the right choice is obvious: keep the root and all 100 leaves.

LRU keeps the hundred or so most recently referenced pages. References alternate leaf, record, leaf, record, so the last 100 distinct pages touched are, to a first approximation, 50 leaves and 50 records; the paper adds that there will even be slightly more record pages, since a leaf touched twice recently gets no extra credit and simply takes up one slot. Half the pool goes to pages that are almost never reused.

$$
b_t(p,K) = t - (\text{time of the } K\text{-th most recent reference to } p), \qquad b_t(p,K)=\infty \text{ if } p \text{ has fewer than } K \text{ references}
$$
*Backward K-distance at time t. LRU-K evicts the page in the pool with the largest b_t(p,K). In words: b of p and K at time t is how far back you must look from now to find the K-th most recent reference to page p, and it is infinite if p has fewer than K references. K = 1 is plain LRU.*

Ties at infinity, pages seen fewer than K times, are broken by a subsidiary policy; the paper suggests classical LRU. The key effect: with K = 2 a page referenced once has infinite distance, so it is evicted before any page that has shown it gets reused.

Worked example: 3 frames, references A B A B C D E A B at times 1 to 9.

**Animation: LRU-2 on 3 frames: computing b(p,2)**
1. After A B A B C (times 1 to 5) the pool holds A, B and C. A and B each have two references; C has one.
2. Time 6: D misses. b(A,2) = 6 minus 1 = 5, b(B,2) = 6 minus 2 = 4, b(C,2) is infinite because C has only one reference. Largest distance wins: evict C.
3. Plain LRU would have evicted A here (its last use, time 3, is the oldest). LRU-2 instead keeps both pages that showed reuse.
4. Time 7: E misses. b(A,2) = 6, b(B,2) = 5, b(D,2) is infinite. D goes. Pages referenced once leave first, like scan pages.
5. Times 8 and 9: A and B both hit. Totals for this string: LRU-2 gets 4 hits, LRU gets 2 (LRU evicted A at time 6 and B at time 7).

Two refinements make LRU-K usable on real traces:

- **Correlated Reference Period**: several references in quick succession (one transaction reading a page, then updating it) are collapsed into one, so a burst does not masquerade as long-term popularity.
- **Retained Information Period**: the history of a page is kept for a while *after* it is evicted, so a page that returns can be recognized as reused. The paper suggests about 200 seconds, derived from the **Five Minute Rule** (Gray and Putzolu, 1987). That rule weighs the price of memory to hold a page against the price of the disk access capacity (disk arms) needed to re-read it each time it is requested: a page re-referenced more often than the break-even interval is cheaper to keep in memory. The retained period is twice the roughly 100-second interarrival time that the Five Minute Rule gives for a 4 KB page.

**Animation: Why LRU-2 needs a correlated reference period**
1. 3 frames. Hot pages H and G are each referenced twice, 60 s apart. Then one transaction reads page X and updates it 1 ms later (300 and 300.001 s). At 320 s, page Y misses.
2. No correlated period: X's two references count, so b(X,2) = 320 minus 300 = 20 s, the smallest. H has b = 120, G has 90. LRU-2 evicts H, a genuinely hot page, and H misses again at 330 s.
3. Correlated period of 5 s (the paper's canonical value): the update 1 ms after the read collapses into one reference, so X has only one and b(X,2) is infinite. X is evicted; H and G hit at 330 and 340 s. Simulated with the paper's Figure 2.1.

The results: in the two-pool experiment (a simulation of Example 1.1: 100 leaf pages and 10,000 record pages referenced alternately) with 60 buffer pages, LRU-2 reaches a hit ratio of 0.291, and LRU-1 needs about 140 pages to match it, a ratio of 140 / 60 = 2.3. LRU-3 comes even closer to the optimal policy (one that knows each page's true reference probability and keeps the most likely pages; not Belady's MIN from lesson 4, which knows the actual future) on stable patterns but adapts more slowly when access frequencies change, so the authors advocate K = 2.

The price is bookkeeping. Choosing the page with the largest backward distance needs a priority queue, which the 2Q paper describes as log N work per access for a pool of N pages, plus history entries for evicted pages.

> **warn:** LRU-K is not "keep the last K timestamps and you are done". Without a correlated reference period, a transaction that touches a page twice in a millisecond makes it look hot; without retained history, every page re-entering the pool starts at infinite distance and is evicted first.

**Quiz:** At time 20 a pool holds P (references at 4, 15, 19), Q (references at 12, 17) and R (one reference at 18). Under LRU-2, which page is evicted?
A. P, because its oldest reference (time 4) is the oldest in the pool
B. Q, because b(Q,2) = 8 is larger than b(P,2) = 5
C. R, because it has only one reference, so b(R,2) is infinite
D. Q, because its last reference is the oldest

*Answer:* C. R, because it has only one reference, so b(R,2) is infinite. b(P,2) = 20 minus 15 = 5 (second most recent is 15, not 4). b(Q,2) = 20 minus 12 = 8. R has one reference, so its distance is infinite and it goes first. Option B would be right if R were not in the pool.

**Quiz:** Why do O'Neil et al. recommend K = 2 rather than K = 3 for general use?
A. K = 3 never beats K = 2 on any workload
B. K = 3 cannot be implemented with a priority queue
C. K = 3 turns into plain LRU when the pool is large
D. K = 3 needs more references before it adapts when access frequencies change

*Answer:* D. K = 3 needs more references before it adapts when access frequencies change. The paper reports that LRU-3 comes closer to the optimal policy on stable patterns, but it needs more references to adapt to changing frequencies. K = 2 is the practical balance.

## Lesson 7: 2Q, InnoDB midpoint insertion and PostgreSQL ring buffers

Johnson and Shasha (VLDB 1994, the Very Large Data Bases conference) asked whether LRU-2's benefit could be had at constant cost per access, like LRU. Their answer is **2Q**. Instead of cleaning cold pages out of the main buffer, 2Q only *admits* pages that have proven themselves.

The full version keeps three queues:

- **A1in**: a FIFO of pages seen once recently, holding real pages (at most Kin of them).
- **A1out**: a FIFO of *identifiers* of pages recently paged out of A1in (at most Kout of them). No page data, only a few bytes each.
- **Am**: an LRU queue of pages that were referenced again after leaving A1in.

On a miss for a page in A1out, the page goes to Am. A hit while still in A1in does nothing, because a quick second access may just be a correlated reference. When a frame is needed, 2Q pages out the tail of A1in if A1in is larger than Kin, otherwise the tail of Am.

The paper's suggested values: Kin = 25% of the page slots, and Kout = identifiers for as many pages as would fit in 50% of the buffer. For a 1000-frame pool that is Kin = 250 pages and Kout = 500 remembered ids.

**Animation: 2Q on 4 frames with Kin = 1, Kout = 2**
1. A misses and fills a free frame. Every first-time page enters A1in, a FIFO; B, C and D will follow the same way.
2. The pool (4 frames) is full. All four pages sit in A1in, which is far above Kin = 1.
3. E misses. A1in is over Kin, so its oldest page A is paged out, and only A's identifier goes to A1out. E enters A1in.
4. A is requested again. It is a miss, but A is found in A1out: it was reused after leaving, so it is promoted to Am. B is paged out of A1in to make room.
5. A scan begins: W enters A1in and pushes C out of A1in.
6. X enters A1in; D is paged out, and the oldest id B is dropped because A1out holds at most Kout = 2. Scan pages only ever replace other A1in pages while A1in is over Kin.
7. Y enters and E is paged out; again the oldest id (C) is dropped from A1out.
8. Z enters. Four scan pages have passed through, yet Am still holds A.
9. A hits in Am. 2Q: 1 hit on this string. LRU on the same 4 frames gets 0: the four scan pages pushed A out.

> **tip:** A1out is cheap memory for a strong signal. Remembering that a page was here recently costs a few bytes, yet it is exactly what lets 2Q (and LRU-K's retained history) recognize the second reference that separates hot pages from one-off reads.

**InnoDB**, MySQL's default storage engine (the layer that stores and caches table data), uses a related idea, midpoint insertion. Its LRU list is split into a *new* (young) sublist and an *old* sublist. Pages read from disk are inserted at the head of the old sublist, not at the head of the whole list. The system variable `innodb_old_blocks_pct` sets the old share; its default in the source is `100 * 3 / 8`: 100 times 3 is 300, and 300 divided by 8 is 37.5, which integer arithmetic truncates to 37.

A page in the old sublist is moved to the young end on access only if its first access was at least `innodb_old_blocks_time` milliseconds ago, default 1000. A scan that touches a page several times in a burst therefore does not promote it.

**Animation: InnoDB midpoint insertion (simplified)**
1. A new page enters at the midpoint: the head of the old sublist. It never jumps straight to the most-recent end of the whole list.
2. Pages of a scan that are not touched again simply drift to the tail of the old sublist and are evicted. The young sublist, where the hot set lives, is untouched.
3. A page re-accessed while old is made young only if its first access was at least innodb_old_blocks_time (default 1000 ms) earlier. Rapid repeat reads by one scan do not count.

```
/* storage/innobase/include/buf0buf.ic, buf_page_peek_if_too_old (trimmed) */
if (buf_pool->freed_page_clock == 0) {
  /* If eviction has not started yet, do not update the
  statistics or move blocks in the LRU list. */
  return false;
} else if (get_buf_LRU_old_threshold() != std::chrono::seconds::zero() &&
           bpage->old) {
  const auto access_time = buf_page_is_accessed(bpage);   /* first access */
  if (access_time != std::chrono::steady_clock::time_point{} &&
      (std::chrono::steady_clock::now() - access_time) >=
          get_buf_LRU_old_threshold()) {                   /* innodb_old_blocks_time */
    return true;                                           /* make it young */
  }
  buf_pool->stat.n_pages_not_made_young++;
  return false;
} else {
  /* young page: move it only if it is no longer near the MRU end */
  return (!buf_page_peek_if_young(bpage));
}
```
*From MySQL's buf0buf.ic (trimmed; not run here). An old page is made young only after innodb_old_blocks_time; a young page near the MRU end is not moved at all, so most hits on hot pages change nothing.*

**PostgreSQL** keeps clock-sweep for normal access and adds *buffer access strategies* (ring buffers) for operations that touch many pages once. Its buffer README describes a 256 KB ring for large sequential scans, which is 32 buffers of 8 KB; the scan recycles its own ring instead of flooding `shared_buffers`, PostgreSQL's name for its main buffer pool (and for the setting that sizes it). Pins through a ring raise `usage_count` to 1 at most, so ring pages stay easy to evict. Current source can enlarge the scan ring to leave room for asynchronous I/O.

VACUUM, PostgreSQL's maintenance command that reclaims space left by deleted and updated rows, uses a ring sized by `vacuum_buffer_usage_limit` (default 2 MB), and bulk writes such as `COPY IN` (loading many rows at once) use 16 MB, capped at 1/8 of `shared_buffers`.

```
/* freelist.c, GetBufferFromRing (trimmed) */
if (++strategy->current >= strategy->nbuffers)
    strategy->current = 0;
bufnum = strategy->buffers[strategy->current];
if (bufnum == InvalidBuffer)
    return NULL;              /* slot empty: caller uses clock-sweep, then
                                 AddBufferToRing fills the slot */
/* usage_count 0 or 1 is fair game; higher means someone else touched it */
if (BUF_STATE_GET_REFCOUNT(local_buf_state) != 0
    || BUF_STATE_GET_USAGECOUNT(local_buf_state) > 1)
    break;                    /* give the buffer up, get another via clock-sweep */

/* bufmgr.c, PinBuffer (trimmed) */
if (strategy == NULL)
{
    /* Default case: increase usagecount unless already max. */
    if (BUF_STATE_GET_USAGECOUNT(buf_state) < BM_MAX_USAGE_COUNT)
        buf_state += BUF_USAGECOUNT_ONE;
}
else
{
    /* Ring buffers shouldn't evict others from pool.  Thus we
       don't make usagecount more than 1. */
    if (BUF_STATE_GET_USAGECOUNT(buf_state) == 0)
        buf_state += BUF_USAGECOUNT_ONE;
}
```
*From PostgreSQL's freelist.c and bufmgr.c (development branch, trimmed; not run here): the ring slot is reused if nobody else touched it, and a pin through a ring never raises usage_count above 1. Lesson 11's lab shows the effect on a real server.*

Dirty pages interact with the ring. If a scan dirties a ring buffer, reusing it would first require flushing WAL, the write-ahead log from the prerequisite course: a dirty page may be written to disk only after the log records describing its change are on disk. To avoid forcing log flushes that often, the scan drops that buffer from the ring and gets a replacement from the normal clock-sweep. The README notes the consequence: for a bulk `UPDATE` or `DELETE` that dirties every page, the ring strategy effectively degrades to the normal strategy.

Who writes dirty pages out ahead of eviction, PostgreSQL's background writer and InnoDB's page cleaners, is the subject of lesson 10.

> **key:** Real systems combine a cheap recency approximation with a second signal: PostgreSQL uses counts plus per-operation rings, InnoDB uses a two-segment list with a time threshold, and 2Q and LRU-2 use a remembered first reference. The common goal: a page must prove reuse before it can displace the hot set.

**Quiz:** In 2Q, a page in A1in is referenced a second time while still in A1in. What happens?
A. Nothing: it stays in A1in, because a quick second reference may be correlated
B. It moves to the head of Am, since two references prove it is hot
C. Its identifier is copied to A1out
D. It is evicted, because A1in only holds pages seen once

*Answer:* A. Nothing: it stays in A1in, because a quick second reference may be correlated. The full 2Q algorithm deliberately ignores hits in A1in. Only a reference after the page has been paged out to A1out, that is after some time has passed, promotes it to Am. This is 2Q's version of LRU-K's correlated reference period.

**Quiz:** A PostgreSQL job runs `UPDATE big_table SET flag = true` over every row of a table much larger than shared_buffers. Why can it still pollute the buffer pool despite ring buffers?
A. Ring buffers are only used for indexes
B. UPDATE always bypasses shared_buffers
C. Each ring buffer it uses gets dirtied, and a dirtied scan buffer is dropped from the ring and replaced through normal clock-sweep, so the ring degrades to the normal strategy
D. The ring is larger than shared_buffers

*Answer:* C. Each ring buffer it uses gets dirtied, and a dirtied scan buffer is dropped from the ring and replaced through normal clock-sweep, so the ring degrades to the normal strategy. The README says this directly: a scan that modifies every page dirties every ring buffer, and rather than flushing WAL to reuse it, the buffer is discarded from the ring and a replacement comes from the normal clock-sweep. On full pages the new row versions also go to new pages through the normal strategy (lesson 11).

**Quiz:** You are designing a page cache for a key-value store whose workload mixes point lookups with frequent full scans, and you want O(1) work per access. Which policy fits best?
A. Plain LRU
B. LRU-2 with a priority queue
C. 2Q, or a midpoint-insertion LRU like InnoDB's
D. CLOCK with one reference bit

*Answer:* C. 2Q, or a midpoint-insertion LRU like InnoDB's. Plain LRU and one-bit CLOCK flood on scans. LRU-2 resists scans but costs log N per access for the priority queue. 2Q and midpoint insertion both admit pages to the hot region only after evidence of reuse, at constant cost per access.

## Lesson 8: Adaptive policies: ARC and LIRS

2Q from lesson 7 works, but its sizes are fixed: Kin = 25% and Kout = 50% of the pool are the paper's suggestions, not values derived from your workload. The CLOCK-Pro paper (Jiang, Chen and Zhang, 2005) notes that 2Q's performance has been shown to be very sensitive to its parameters and could be much worse than LRU.

Two later policies remove the tuning. **ARC**, the Adaptive Replacement Cache by Megiddo and Modha of IBM Almaden (FAST 2003), has no tunable parameters, constant work per request and is scan-resistant. **LIRS** by Jiang and Zhang ([SIGMETRICS 2002](https://ranger.uta.edu/~sjiang/pubs/papers/jiang02_LIRS.pdf)) replaces recency with a different measure of locality.

ARC keeps four LRU lists for a cache of $c$ pages:

- **T1**: pages in the cache seen once recently.
- **T2**: pages in the cache seen at least twice recently.
- **B1** and **B2**: ghost lists, ids of pages recently evicted from T1 and T2. No page data.

The cache holds $|T1| + |T2| \le c$ pages, and the four lists together hold at most $2c$ entries, which is why the paper says ARC must remember twice the number of pages that fit. A target $p$ says how big T1 should be. A hit on a ghost id is evidence that the list it was evicted from was too small, and $p$ moves toward it.

$$
\text{hit in } B1:\; p \leftarrow \min\!\left(p + \max\!\left(1, \tfrac{|B2|}{|B1|}\right),\, c\right) \qquad \text{hit in } B2:\; p \leftarrow \max\!\left(p - \max\!\left(1, \tfrac{|B1|}{|B2|}\right),\, 0\right)
$$
*ARC's adaptation rule (Figure 4 of the paper). A ghost hit in B1 grows the target for T1, by more when B1 is the smaller ghost list; a ghost hit in B2 shrinks it the same way.*

The rest of the algorithm, from the paper's Figure 4:

1. **Hit in T1 or T2**: move the page to the MRU end of T2.
2. **Hit in B1 or B2** (a miss in the cache): adjust $p$, run REPLACE, then bring the page in at the MRU end of T2.
3. **Miss everywhere**: if T1 plus B1 already hold $c$ entries, drop B1's oldest id and run REPLACE (or, if T1 alone holds $c$ pages, evict T1's LRU page outright, with no ghost). Otherwise, if the cache is full, first drop B2's oldest id when all four lists hold $2c$ entries, then run REPLACE. Finally put the page at the MRU end of T1.

**REPLACE** evicts T1's LRU page into B1 if T1 is larger than $p$ (or equal to $p$ when the request hit in B2); otherwise it evicts T2's LRU page into B2.

**Animation: ARC on 4 frames: watch the target p**
1. c = 4, target p = 0. A and B miss and enter T1, the list of pages seen once recently. Left is the LRU end, right the MRU end.
2. A and B hit (Case I): a hit anywhere moves the page to the MRU end of T2, the list of pages seen at least twice. p = 0.
3. C and D miss and enter T1. The cache now holds 4 pages: |T1| + |T2| = c.
4. E misses (Case IV). REPLACE: |T1| = 2 is above p = 0, so T1's LRU page C is evicted, and its id goes to ghost list B1.
5. F misses: same rule, D is evicted and remembered in B1. B1 holds only ids, no page data.
6. C is requested: a miss, but a hit in ghost list B1 (Case II). T1 was too small to keep C, so p grows by 1 (|B1| is not smaller than |B2|): p = 1. REPLACE evicts E to B1; C enters T2.
7. G misses. Now |T1| = 1 equals p = 1, so REPLACE takes the LRU page of T2 instead: A goes to ghost list B2.
8. H misses. T1 plus B1 already hold c = 4 entries, so the oldest ghost D is dropped first; then F leaves T1 for B1 (|T1| = 2 > p).
9. A is requested: a hit in B2 (Case III). T2 was too small to keep A, so p shrinks by |B1| / |B2| = 2 / 1 = 2, clamped at 0. G is evicted to B1 and A returns to T2.
10. B hits in T2. Totals on this string: ARC 3 hits, LRU 3, LRU-2 4, MIN 5 (all simulated). The point is the mechanism: p moved up on a B1 ghost hit and down on a B2 ghost hit, with no tuning knob.

Why ARC resists scans: a page read once only ever enters T1, and pages in T2 leave only when REPLACE picks T2, which happens when T1 is at or below its target. A long scan of new pages generates no ghost hits in B1 (each page is new), so $p$ does not grow, and the scan churns through T1 while T2 keeps the hot set. Each request does a constant amount of list work.

The best-known production descendant is OpenZFS. The header of its `arc.c`, "DVA-based Adjustable Replacement Cache", says the design is based on Megiddo and Modha's paper with significant differences: blocks that have outstanding references cannot be evicted (pins, in this course's terms), the cache grows and shrinks with system memory pressure, and blocks vary in size (512 bytes to 128 KB in that comment; up to 16 MiB with the large_blocks feature today), so eviction frees a set of blocks rather than one page.

> **warn:** ARC is not universally better than LRU. The CLOCK-Pro paper points out that a page regularly accessed with a reuse distance a little more than the memory size can have no hits at all in ARC. The simulator agrees: on the 5-page loop over 4 frames ARC gets 0 hits, the same as LRU.

LIRS uses **inter-reference recency** (IRR): for a page, the number of other distinct pages accessed between its last two references. **Recency** is the number of other distinct pages accessed since its last reference. The idea, in the CLOCK-Pro paper's words: a page with a large reuse distance will be replaced even if it has a small recency, so a one-time scan page (infinite IRR) goes quickly however recent it is.

Pages with low IRR are **LIR** blocks and get almost all frames; the rest are **HIR** blocks, and only a small slice of frames holds resident HIR blocks (1% of memory in the CLOCK-Pro paper's LIRS experiments). LIRS keeps a stack S ordered by recency, holding LIR blocks plus recently seen HIR blocks (resident or not), and a queue Q of resident HIR blocks:

- Evict the front of Q, never a LIR block.
- An HIR block referenced while it is still in S has shown an IRR smaller than the oldest LIR block's recency: it becomes LIR, and the LIR block at the bottom of S becomes HIR.
- After the bottom of S changes, pop HIR entries until a LIR block is at the bottom (stack pruning).

**Animation: LIRS on the 5-page loop with 4 frames**
1. 4 frames: 3 for LIR blocks, 1 for HIR blocks. The first three pages become LIR; D becomes a resident HIR block and also sits in queue Q. Stack S runs from bottom (left) to top.
2. E misses. The victim is always the front of Q, the resident HIR block D. D's entry stays in S as non-resident (n): if it comes back soon, that will show a small IRR. E enters as HIR.
3. A hits: it is LIR, so it moves to the top of S. LRU had evicted A at the previous step; LIRS never risked it, because only HIR blocks are evicted.
4. B and then C hit. C was at the bottom, so after it moves up, the HIR entries below the new bottom LIR block (D and E) are pruned from S. E is still resident and still in Q.
5. D misses and evicts E (front of Q); then E misses and evicts D. D and E take turns in the one HIR frame and always miss. A, B and C stay LIR.
6. End of three laps: LIRS 6 hits out of 15 (A, B, C on laps 2 and 3). LRU and CLOCK get 0, MIN gets 8 (all simulated). Three of the five loop pages were protected permanently.

**CLOCK-Pro** (Jiang, Chen and Zhang, USENIX ATC 2005) brings the LIRS principle to CLOCK, so it can run where the cost of a policy must stay tied to page faults rather than to every access, as in an operating system's virtual memory. Pages sit on one circular list marked hot or cold; a new cold page gets a test period, and a re-access during that period turns it hot. Three hands do the work: one searches for a resident cold page to replace, one turns the hot page with the largest recency cold, and one ends test periods and removes non-resident entries. Unlike LIRS, the split between hot and cold memory adapts by itself. The paper's implementation in Linux 2.4.21 reduced the execution times of some commonly used programs by up to 47%.

> **key:** Ghost entries are the shared trick. 2Q's A1out, ARC's B1 and B2, LIRS's non-resident HIR entries and CLOCK-Pro's test periods all remember ids of evicted pages, so a page that comes back can be recognized as reused. ARC uses that signal to resize its lists; LIRS uses it to measure reuse distance.

**Quiz:** An ARC cache has p = 10. A request misses in the cache but its id is found in B1, and |B1| = 4, |B2| = 12. What is the new p?
A. 11
B. 13
C. 7
D. 10, because ghost hits only change p in B2

*Answer:* B. 13. A B1 ghost hit grows p by max(1, |B2| / |B1|) = max(1, 12 / 4) = 3, so p becomes 13 (capped at c). The step is larger when B1 is the smaller ghost list. A B2 ghost hit would shrink p instead.

**Quiz:** A job loops over a table about 10% larger than the cache, again and again. Which policy keeps hitting on most of the table?
A. LRU
B. ARC
C. CLOCK
D. LIRS

*Answer:* D. LIRS. Every page's reuse distance is slightly larger than the cache, so LRU and CLOCK always evict the page needed next, and ARC can also get no hits on such a loop, as the CLOCK-Pro paper notes. LIRS keeps most pages as LIR blocks and lets a small HIR slice absorb the misses; in the lab, LIRS at 900 frames on a 1000-page loop misses 15.4%, close to MIN's 14.5%.

## Lesson 9: Admission and FIFO-based caches: TinyLFU, S3-FIFO and SIEVE

Every policy so far answers one question: which page leaves? **Admission** asks a different one first: should the new page come in at all? If the newcomer is less popular than the page it would push out, refusing it is the better trade.

**TinyLFU** (Einziger, Friedman and Manes; arXiv 1512.00727) does this. The eviction policy picks a victim as usual, and TinyLFU admits the new item only if its estimated frequency over a recent sample of requests is higher than the victim's. Counting every key exactly would cost too much memory, so it keeps an approximate counter structure.

A **count-min sketch** is a small grid of counters: $d$ rows, each with its own hash function. Adding a key increments one counter per row, the one its hash selects. Estimating a key's count reads those $d$ counters and takes the minimum, because collisions can only make a counter too big, never too small. (The paper also describes a minimal-increment variant that bumps only the smallest counters, and a Bloom filter "doorkeeper" in front so one-time keys do not occupy counters.)

Freshness comes from the **reset** operation: every addition also increments one global counter, and when it reaches the sample size $W$, every counter is divided by 2. Old popularity fades, and the only extra memory is that one counter.

**Animation: A 2 x 8 count-min sketch with reset (W = 8)**
1. Two rows of 8 counters. Row 1 uses h1(x) = x mod 8, row 2 uses h2(x) = floor(x / 2) mod 8. Page 3 is added twice: counter 3 of row 1 and counter 1 of row 2 each reach 2.
2. Page 11 is added. h1(11) = 3 collides with page 3, so row 1 counter 3 becomes 3. h2(11) = 5 does not collide. Estimate of 11 = min(3, 1) = 1, correct.
3. After 3, 5, 11, 3 more: the stream so far is 3 3 11 3 5 11 3. Row 1 counter 3 says 6 (3 and 11 together), but the minimum over rows gives 3: 4, 11: 2, 5: 1, the true counts.
4. Admission: the cache is full, the eviction policy offers victim 11, and new page 5 asks to come in. Estimated frequency 1 for 5 versus 2 for 11: TinyLFU rejects 5 and keeps 11.
5. Page 7 is the 8th addition, and the sample size W is 8 here, so every counter is halved (integer division). 3 now estimates 2, 11 estimates 1, and 5 and 7 fade to 0: old history decays.

Pure admission has a weakness: a page that is suddenly popular (a burst) has no history yet and gets rejected. **W-TinyLFU** adds a small LRU **window** in front: every new item enters the window, and only the window's victim must pass TinyLFU to get into the main cache, which runs segmented LRU with 80% of its space for items seen again. The paper describes the window as 1% of the cache in Caffeine 2.0. Caffeine's efficiency page now says the window size is set adaptively by hill climbing, the sketch uses 4-bit counters (about 8 bytes per cache entry), and unlike ARC and LIRS it keeps no evicted keys.

**Quiz:** A TinyLFU-guarded cache is full. The eviction policy offers victim V, estimated frequency 9. A new item N arrives with estimated frequency 9. What should happen, and why?
A. Reject N: admission needs the newcomer to be strictly more frequent than the victim
B. Admit N, because newer items are more likely to be used
C. Evict both, since equal counts mean the sketch is unreliable
D. Admit N and halve all counters

*Answer:* A. Reject N: admission needs the newcomer to be strictly more frequent than the victim. TinyLFU admits the new item only if it is estimated to be more frequent than the victim. A tie does not justify replacing a page that has already earned its place. W-TinyLFU's window is what gives brand-new items a chance before this test.

**S3-FIFO** (Yang, Zhang, Qiu, Yue and Rashmi, SOSP 2023) starts from a measurement. In 6594 production traces the median fraction of **one-hit wonders** (objects requested once) is 26% over the whole trace, but 72% over sequences containing 10% of the trace's unique objects. A cache only ever sees such a short window, so most objects it holds will never be requested again. The fix is **quick demotion**: evict new objects early unless they prove themselves.

It uses three FIFO queues: a small queue **S** (10% of the space), a main queue **M** (90%) and a ghost queue **G** holding as many ids as M. Each object has a 2-bit counter capped at 3; a hit only increments it. A new object enters S, or M if its id is in G. When S must shrink, its tail moves to M if it was hit more than once, otherwise to G. M evicts like CLOCK: a tail object with a nonzero counter is reinserted at the head with the counter decremented.

**Animation: S3-FIFO on 4 frames: a small queue absorbs the scan**
1. 4 frames: S targets 10%, rounded up to 1 frame; M gets 3; G remembers 3 ids. Rows run from head (newest, left) to tail. While M is empty, new pages simply fill S.
2. E needs room. S is over its target, so its tail A is examined: A was not hit while in S, so it leaves and only its id goes to the ghost queue G.
3. A, B and C return while their ids are in G, so each goes straight into M. Each insertion evicts the tail of S to G (B, then C, then D). M now holds pages that proved reuse.
4. The scan W X Y Z begins. Each scan page enters S and pushes the previous one out to G. S is the only queue the scan touches; M is untouched.
5. A and B hit in M: each hit just bumps a 2-bit counter, nothing moves. S3-FIFO: 2 hits. LRU, CLOCK, ARC, SIEVE 0; 2Q 1; LRU-2 2; LIRS 5, equal to MIN (all simulated).

**SIEVE** (Zhang, Yang, Yue, Vigfusson and Rashmi, NSDI 2024) is even simpler: one FIFO queue, one visited bit per object and one hand. A hit sets the bit. On a miss the hand, moving from the tail toward the head, clears visited bits until it finds an unvisited object and evicts it; new objects always enter at the head with the bit clear. The difference from CLOCK (which the paper calls FIFO-Reinsertion) is where a survivor goes: SIEVE leaves it in place, CLOCK effectively moves it back among the newest. New and retained objects never mix, so new objects reach the hand quickly: lazy promotion plus quick demotion.

**Animation: SIEVE on lesson 3's string, compared with CLOCK**
1. SIEVE keeps one FIFO queue, head (newest) on the left, with a visited bit (shown as *). New pages enter with the bit clear. A hits at time 5: only its bit is set, nothing moves.
2. E misses. The hand starts at the tail: A is visited, so its bit is cleared and A stays where it is. B, next toward the head, is unvisited: evict B. CLOCK evicted A at this step.
3. B misses. The hand continues from where it stopped: C is unvisited and is evicted. The hand moves on toward the head, onto D.
4. F evicts D, A hits again, G evicts E. SIEVE victims: B, C, D, E. CLOCK victims: A, C, D, B. Both get 2 hits here; the difference is that SIEVE never moves A, while the hand sweeps past it toward the newest pages.

Why these designs scale: on a hit, nothing is reordered. S3-FIFO's paper says it performs an atomic write on the first and second request to an object and nothing after that, and reports 6x the throughput of an optimized LRU at 16 threads in its prototype in CacheLib, Meta's caching library. That is the same argument lesson 3 made for CLOCK over LRU.

They came from web, CDN (content delivery network) and key-value caches, and moving them into a database buffer pool changes the rules. Frames can be pinned, so a victim chosen by the queue may be unusable (OpenZFS's ARC had to adapt for the same reason). Dirty pages make some victims expensive. And the executor often knows a scan is a scan, so it can use a ring buffer instead of trusting any policy. SIEVE's own paper warns that SIEVE is not scan-resistant and sometimes misses more than LRU on block cache workloads.

> **key:** Modern caches separate three decisions: let the newcomer in (admission, TinyLFU), demote it quickly if it is not reused (S3-FIFO's small queue, SIEVE's hand), and promote lazily on hits (a bit or a counter, no list reordering).

**Quiz:** In S3-FIFO, an object leaves the small queue S without being hit and its id goes to G. It is requested again while its id is still in G. Where does it go?
A. Back into S, since it is a miss
B. Straight into M, the main queue
C. Into G with a higher counter
D. Nowhere: it is rejected as a one-hit wonder

*Answer:* B. Straight into M, the main queue. Algorithm 1 of the paper inserts a missed object into M if its id is in G, and into S otherwise. The ghost queue is how a page that was demoted too quickly gets a second, longer stay.

**Quiz:** You want to replace PostgreSQL-style clock-sweep with SIEVE in a database whose workload has frequent large sequential scans and no ring buffers. What is the main risk?
A. SIEVE needs a priority queue, so eviction becomes O(log N)
B. SIEVE cannot handle pinned pages at all
C. SIEVE is not scan-resistant: its paper reports it sometimes misses more than LRU on block workloads with scans
D. SIEVE reorders the queue on every hit, so it will not scale

*Answer:* C. SIEVE is not scan-resistant: its paper reports it sometimes misses more than LRU on block workloads with scans. SIEVE's hits only set a bit, and eviction is a hand moving along a FIFO, so options A and D are false. Pins can be skipped by the hand as clock-sweep does. The authors themselves say SIEVE is not scan-resistant, so scans still need a ring buffer or an executor hint.

## Lesson 10: Writing pages back and sizing the pool

A query misses on page 42 and the victim the clock hand picks is dirty. Before page 42 can be read, the query's own backend has to write the victim out: two I/Os on the query's critical path instead of one. Lesson 1 called this the slow path. Most of a buffer manager's write machinery exists so that, when a victim is needed, a clean one is already waiting.

PostgreSQL's **background writer** (bgwriter) is that machinery. Per the buffer README, it scans forward circularly from the clock hand's current position, without moving the hand, looking for buffers that are dirty, unpinned and have usage count 0, the ones clock-sweep will reach and reuse soonest, and writes them out. Backends (lesson 2) then usually find clean victims.

**Animation: A miss with a dirty victim versus a clean one (simplified)**
1. Simplified model: time in units of one page I/O. Without a background writer, the backend finds a dirty victim, writes it, then reads its page: the query waits for 2 I/Os.
2. With a bgwriter that cleaned the victim earlier, off the critical path, the miss costs 1 read. The write still happens; it just is not something the query waits for.

Three settings shape it (defaults from the current docs):

- `bgwriter_delay`, 200 ms: the sleep between rounds.
- `bgwriter_lru_maxpages`, 100: at most this many writes per round; 0 disables background writing.
- `bgwriter_lru_multiplier`, 2.0: the recent average number of buffers backends needed per round is multiplied by this to estimate next round's need, and dirty buffers are written until that many clean, reusable buffers are available. The docs call 1.0 "just in time"; larger values leave a cushion for spikes.

Worked numbers: at most 100 writes every 200 ms is 500 buffers per second, 500 x 8 KB = 4000 KB/s. If backends suddenly allocate 50 buffers per round, the estimate jumps to 50 at once (fast attack) and the target becomes 50 x 2.0 = 100 clean buffers. If allocation then drops to 0, the average declines by 1/16 of the gap per round: 50 to 46.875.

```
/* src/backend/storage/buffer/bufmgr.c, BgBufferSync (trimmed; not run here) */
float smoothing_samples = 16;
float scan_whole_pool_milliseconds = 120000.0;

/* fast attack, slow decline: follow any increase at once */
if (smoothed_alloc <= (float) recent_alloc)
    smoothed_alloc = recent_alloc;
else
    smoothed_alloc += ((float) recent_alloc - smoothed_alloc) /
        smoothing_samples;

upcoming_alloc_est = (int) (smoothed_alloc * bgwriter_lru_multiplier);

/* always make some progress, so the whole pool is visited in ~2 minutes */
min_scan_buffers = (int) (NBuffers / (scan_whole_pool_milliseconds / BgWriterDelay));
if (upcoming_alloc_est < (min_scan_buffers + reusable_buffers_est))
    upcoming_alloc_est = min_scan_buffers + reusable_buffers_est;

/* write dirty, unpinned, usage-0 buffers ahead of the clock hand
   until enough are reusable, or bgwriter_lru_maxpages writes */
while (num_to_scan > 0 && reusable_buffers < upcoming_alloc_est)
    ...  /* SyncOneBuffer(next_to_clean, true, ...) */
```
*PostgreSQL development source, trimmed to the estimate. With a 16 GB pool (2,097,152 buffers of 8 KB) and the 200 ms delay, min_scan_buffers = 2,097,152 / 600 = 3495 buffers per round. Not run here.*

The bgwriter is not the only writer. **Checkpoints** periodically write every dirty buffer so that recovery can start from a recent point in the WAL; how they work and why they cause write bursts is covered in fsync-wal-group-commit. When the bgwriter falls behind, backends write their own victims.

InnoDB uses **page cleaner** threads (`innodb_page_cleaners`, by default the number of buffer pool instances in MySQL 8.4). Flushing starts when dirty pages reach `innodb_max_dirty_pages_pct_lwm` (default 10%) and becomes aggressive at `innodb_max_dirty_pages_pct` (default 90). **Adaptive flushing** sets the rate from the speed of redo log generation (the redo log is InnoDB's WAL) and the current flushing rate, averaged over `innodb_flushing_avg_loops` iterations (default 30). Separately, once per second a cleaner looks `innodb_lru_scan_depth` pages (default 1024) down each instance's LRU list for dirty pages to flush, which is InnoDB's version of keeping clean victims ready.

Why may a buffer pool write a page that an uncommitted transaction changed, and why may it keep a committed change only in memory? CMU's [logging notes](https://15445.courses.cs.cmu.edu/fall2024/notes/20-logging.pdf) name the two choices. **STEAL** allows uncommitted changes to reach disk (the pool may evict any unpinned dirty page). **NO-FORCE** does not require a transaction's updates to be on disk at commit. Most systems choose STEAL plus NO-FORCE for runtime performance; the price is that recovery must undo stolen uncommitted changes and redo committed ones that never reached disk, which is the job of the WAL and of the aries-crash-recovery course. The write-ahead rule is what keeps it safe: a dirty page goes to disk only after the log records describing its change.

**Quiz:** PostgreSQL shows many writes done by backends themselves (not by the bgwriter or checkpointer) during a burst of new buffer allocations. Which change targets that most directly?
A. Lower bgwriter_lru_multiplier to 1.0
B. Raise bgwriter_lru_maxpages and possibly bgwriter_lru_multiplier, so each round can clean more buffers ahead of the hand
C. Raise BM_MAX_USAGE_COUNT
D. Lower shared_buffers so the hand moves faster

*Answer:* B. Raise bgwriter_lru_maxpages and possibly bgwriter_lru_multiplier, so each round can clean more buffers ahead of the hand. Backend writes mean victims were still dirty when needed. More writes allowed per round (maxpages) and a larger cushion (multiplier) let the bgwriter keep more clean victims ready. Lowering the multiplier does the opposite: the docs say smaller values intentionally leave writes to server processes. The usage-count cap is a compile-time constant.

**Read-ahead** fetches pages before a query asks for them. InnoDB's [linear read-ahead](https://dev.mysql.com/doc/refman/8.4/en/innodb-performance-read_ahead.html) triggers when at least `innodb_read_ahead_threshold` pages of an extent (a group of consecutive pages) have been read sequentially, default 56 of a possible 64, and asynchronously reads the whole next extent. **Random read-ahead**, off by default, prefetches the rest of an extent once 13 consecutive pages of it are in the pool. Read-ahead pages enter at the midpoint like any other read, so unused prefetched pages drift out of the old sublist without touching the hot set.

PostgreSQL issues asynchronous reads ahead of scans: per the current docs, `effective_io_concurrency` (default 16) sets how many I/Os a session tries to keep in flight, `io_combine_limit` (default 128 kB) the largest combined read. Its README notes that the bulk-read ring is enlarged to hold `io_combine_limit` x `effective_io_concurrency` buffers while I/O is in progress (from version 18), within the backend's pin limit and at most 1/8 of shared_buffers.

**How big should the pool be?** The two engines answer differently because of **double buffering**. PostgreSQL reads through the operating system's page cache, so a page can sit in both shared_buffers and the OS cache. Its docs give 25% of RAM as a reasonable starting value on a dedicated server with 1 GB or more, and say that because PostgreSQL also relies on the OS cache, more than 40% is unlikely to work better. CMU's notes contrast this with most systems, which open files with `O_DIRECT` to bypass the OS cache. Since MySQL 8.4, InnoDB does so by default where supported (its startup code picks `O_DIRECT` when `innodb_flush_method` is unset; on 8.0 you set it yourself), and the [MySQL manual](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html) says up to 80% of physical memory is often assigned to the buffer pool on dedicated servers.

**Animation: Starting points for a dedicated 64 GB server (computed)**
1. PostgreSQL: start at 25% = 16 GB of shared_buffers. The remaining 48 GB holds the OS page cache (which also caches PostgreSQL's files), per-query memory and the OS itself.
2. The docs' bound: beyond 40% = 25.6 GB, a larger shared_buffers is unlikely to help, since the OS cache shrinks and pages end up cached twice. Larger values also need a larger max_wal_size.
3. InnoDB with O_DIRECT: the OS does not cache data files, so the pool itself should be large: 80% = 51.2 GB is the manual's figure for dedicated servers, leaving 12.8 GB for everything else.

When the OS cache is part of the design, the kernel's own replacement policy matters too. Linux reclaims page cache from active and inactive lists, and newer kernels can use the [multi-gen LRU](https://docs.kernel.org/admin-guide/mm/multigen_lru.html); how that works is covered in stack-heap-virtual-memory. A large pool also means a large page table: PostgreSQL's `huge_pages` setting (default `try`) requests huge pages for the shared memory area, see the huge-pages course.

To see what is actually in the pool, PostgreSQL ships the `pg_buffercache` extension. The `pg_buffercache` view lists every buffer with its relation, block, `usagecount` and `isdirty`; `pg_buffercache_summary()` returns one row (used, unused, dirty, pinned buffers and the average usage count); `pg_buffercache_usage_counts()` gives a histogram by usage count. The summary functions take no buffer manager locks, so they are cheap but may be slightly inconsistent under load. The lab queries the view before and after scans.

> **key:** Eviction is only fast if a clean victim exists. Background writers and page cleaners spend write bandwidth ahead of time to keep the miss path at one read, and the pool size must be chosen together with the OS cache: about a quarter of RAM when the OS caches too (PostgreSQL), most of RAM when it does not (InnoDB with O_DIRECT).

**Quiz:** You move a database from PostgreSQL to InnoDB on the same 64 GB machine and keep the pool at 16 GB. Why is that likely too small?
A. InnoDB pages are 16 KB, so it needs four times as many frames
B. InnoDB caps its pool at 25% of RAM
C. With O_DIRECT the OS no longer caches the data files, so the 48 GB that served as PostgreSQL's second-level cache now caches nothing
D. InnoDB keeps the WAL in the buffer pool

*Answer:* C. With O_DIRECT the OS no longer caches the data files, so the 48 GB that served as PostgreSQL's second-level cache now caches nothing. PostgreSQL's 25% starting point assumes the OS page cache holds much of the rest of the working set. InnoDB with O_DIRECT (its default since MySQL 8.4) bypasses it, so its pool is the only cache and is sized much larger, up to about 80% on a dedicated server per the MySQL manual.

## Lesson 11: Lab: simulate replacement policies on a trace

Every comparison in this course so far was a hand trace or a chart you could not rerun. In this lab you build the simulator: nine policies and Belady's MIN behind one interface, three synthetic traces, and miss-ratio curves. It needs only Python 3 and the standard library. Put the policy classes in `policies.py` and the driver in `lab.py`.

The interface is one method: `policy.access(page)` returns `True` on a hit and updates the policy's state. A policy holds at most `c` pages; it has no pins and no dirty pages, which keeps the comparison about replacement alone. Every number below is real output from these files, from one run.

```
"""Page replacement policies behind one interface: p.access(page) -> True on hit."""
from collections import OrderedDict, deque


class LRU:
    def __init__(s, c): s.c, s.d = c, OrderedDict()
    def access(s, x):
        if x in s.d:
            s.d.move_to_end(x); return True
        if len(s.d) >= s.c: s.d.popitem(last=False)
        s.d[x] = 1; return False


class Clock:
    """GCLOCK: cap=1 is CLOCK with one bit; cap=5 is PostgreSQL-style clock-sweep."""
    def __init__(s, c, cap=1):
        s.c, s.cap, s.fr, s.cnt, s.pos, s.hand = c, cap, [], [], {}, 0
    def access(s, x):
        if x in s.pos:
            i = s.pos[x]; s.cnt[i] = min(s.cnt[i] + 1, s.cap); return True
        if len(s.fr) < s.c:               # free frame
            s.pos[x] = len(s.fr); s.fr.append(x); s.cnt.append(1); return False
        while s.cnt[s.hand] > 0:          # second chance(s)
            s.cnt[s.hand] -= 1; s.hand = (s.hand + 1) % s.c
        i = s.hand; del s.pos[s.fr[i]]
        s.fr[i], s.cnt[i], s.pos[x] = x, 1, i
        s.hand = (s.hand + 1) % s.c; return False


def run(policy, trace):
    return sum(policy.access(x) for x in trace)
```
*policies.py, part 1: LRU, CLOCK and clock-sweep (one class with a usage-count cap) and the run helper. Clock follows lesson 3: a load sets the count to 1, a hit adds 1 up to the cap.*

```
class LRU2:
    """LRU-K with K=2, unlimited history (simplification), LRU tie-break at infinity."""
    def __init__(s, c): s.c, s.res, s.h, s.t = c, set(), {}, 0
    def access(s, x):
        s.t += 1; hit = x in s.res
        if not hit:
            if len(s.res) >= s.c:
                inf = [p for p in s.res if len(s.h[p]) < 2]
                v = (min(inf, key=lambda p: s.h[p][-1]) if inf
                     else min(s.res, key=lambda p: s.h[p][-2]))
                s.res.remove(v)
            s.res.add(x)
        s.h.setdefault(x, []).append(s.t); s.h[x] = s.h[x][-2:]
        return hit


class TwoQ:
    """Full 2Q (Johnson and Shasha 1994): A1in FIFO, A1out ghost ids, Am LRU."""
    def __init__(s, c, kin=None, kout=None):
        s.c = c; s.kin = kin if kin is not None else max(1, c // 4)
        s.kout = kout if kout is not None else max(1, c // 2)
        s.a1in, s.a1out, s.am = OrderedDict(), OrderedDict(), OrderedDict()
    def _reclaim(s):
        if len(s.a1in) + len(s.am) < s.c: return
        if len(s.a1in) > s.kin or not s.am:
            y, _ = s.a1in.popitem(last=False); s.a1out[y] = 1
            if len(s.a1out) > s.kout: s.a1out.popitem(last=False)
        else:
            s.am.popitem(last=False)
    def access(s, x):
        if x in s.am: s.am.move_to_end(x); return True
        if x in s.a1in: return True       # correlated: do nothing
        s._reclaim()
        if x in s.a1out: del s.a1out[x]; s.am[x] = 1
        else: s.a1in[x] = 1
        return False
```
*Part 2: LRU-2 with unlimited history (a simplification of lesson 6, no correlated or retained periods) and full 2Q with Kin = 25% and Kout = 50% of the pool by default, as in lesson 7.*

```
class ARC:
    """ARC (Megiddo and Modha, FAST 2003), following Figure 4 of the paper."""
    def __init__(s, c):
        s.c, s.p = c, 0.0
        s.t1, s.t2, s.b1, s.b2 = OrderedDict(), OrderedDict(), OrderedDict(), OrderedDict()
    def _replace(s, x):
        if s.t1 and ((x in s.b2 and len(s.t1) == s.p) or len(s.t1) > s.p):
            y, _ = s.t1.popitem(last=False); s.b1[y] = 1
        else:
            y, _ = s.t2.popitem(last=False); s.b2[y] = 1
    def access(s, x):
        if x in s.t1: del s.t1[x]; s.t2[x] = 1; return True       # Case I
        if x in s.t2: s.t2.move_to_end(x); return True
        if x in s.b1:                                              # Case II
            d = 1 if len(s.b1) >= len(s.b2) else len(s.b2) / len(s.b1)
            s.p = min(s.p + d, s.c); s._replace(x)
            del s.b1[x]; s.t2[x] = 1; return False
        if x in s.b2:                                              # Case III
            d = 1 if len(s.b2) >= len(s.b1) else len(s.b1) / len(s.b2)
            s.p = max(s.p - d, 0); s._replace(x)
            del s.b2[x]; s.t2[x] = 1; return False
        l1 = len(s.t1) + len(s.b1)                                 # Case IV
        if l1 == s.c:
            if len(s.t1) < s.c: s.b1.popitem(last=False); s._replace(x)
            else: s.t1.popitem(last=False)
        else:
            tot = l1 + len(s.t2) + len(s.b2)
            if tot >= s.c:
                if tot == 2 * s.c: s.b2.popitem(last=False)
                s._replace(x)
        s.t1[x] = 1; return False
```
*Part 3: ARC, case by case from Figure 4 of the paper (lesson 8).*

```
class LIRS:
    """LIRS (Jiang and Zhang 2002): stack S of recency, list Q of resident HIR blocks."""
    def __init__(s, c, hir_frac=0.01):
        s.c = c; s.lhirs = max(1, int(c * hir_frac)); s.llirs = c - s.lhirs
        s.S, s.Q = OrderedDict(), OrderedDict()   # S: last = top (most recent)
        s.lir, s.res = set(), set()
    def _prune(s):
        while s.S:
            b = next(iter(s.S))
            if b in s.lir: break
            del s.S[b]
    def _demote_bottom(s):
        b = next(iter(s.S)); s.lir.discard(b); del s.S[b]; s.Q[b] = 1; s._prune()
    def access(s, x):
        if x in s.lir:                       # LIR hit
            bottom = next(iter(s.S)) == x
            s.S.move_to_end(x)
            if bottom: s._prune()
            return True
        if x in s.res:                       # resident HIR hit
            if x in s.S:
                s.S.move_to_end(x); del s.Q[x]; s.lir.add(x); s._demote_bottom()
            else:
                s.S[x] = 1; s.Q.move_to_end(x)
            return True
        # miss
        if len(s.res) >= s.c:
            v, _ = s.Q.popitem(last=False); s.res.discard(v)   # stays in S if there
        s.res.add(x)
        if len(s.lir) < s.llirs:
            s.S[x] = 1; s.S.move_to_end(x); s.lir.add(x); return False
        if x in s.S:                         # non-resident HIR with small IRR
            s.S.move_to_end(x); s.lir.add(x); s._demote_bottom()
        else:
            s.S[x] = 1; s.Q[x] = 1
        return False
```
*Part 4: LIRS with 1% of frames (at least 1) for resident HIR blocks. Simplification: the stack S is not bounded, so non-resident entries can accumulate.*

```
class S3FIFO:
    """S3-FIFO (Yang et al., SOSP 2023), Algorithm 1: S is 10%, G holds as many ids as M."""
    def __init__(s, c, small=0.1):
        s.c = c; s.sc = max(1, int(c * small)); s.mc = c - s.sc
        s.S, s.M, s.G, s.f = deque(), deque(), OrderedDict(), {}
    def _evict_m(s):
        while s.M:
            t = s.M.pop()
            if s.f[t] > 0: s.f[t] -= 1; s.M.appendleft(t)
            else: del s.f[t]; return
    def _evict_s(s):
        while s.S:
            t = s.S.pop()
            if s.f[t] > 1:
                s.M.appendleft(t); s.f[t] = 0
                if len(s.M) > s.mc: s._evict_m()
            else:
                del s.f[t]; s.G[t] = 1
                if len(s.G) > s.mc: s.G.popitem(last=False)
                return
    def access(s, x):
        if x in s.f: s.f[x] = min(s.f[x] + 1, 3); return True
        while len(s.S) + len(s.M) >= s.c:
            if len(s.S) >= s.sc: s._evict_s()
            else: s._evict_m()
        if x in s.G: del s.G[x]; s.M.appendleft(x)
        else: s.S.appendleft(x)
        s.f[x] = 0; return False
```
*Part 5: S3-FIFO from Algorithm 1 of the paper (lesson 9). The 'freq > 1' test when leaving S follows the paper's pseudo-code.*

```
class SIEVE:
    """SIEVE (Zhang et al., NSDI 2024), Algorithm 1. List index 0 = head (newest)."""
    def __init__(s, c): s.c, s.q, s.vis, s.hand = c, [], {}, None
    def access(s, x):
        if x in s.vis: s.vis[x] = 1; return True
        if len(s.q) >= s.c:
            i = len(s.q) - 1 if s.hand is None else s.hand
            while s.vis[s.q[i]]:
                s.vis[s.q[i]] = 0; i = i - 1 if i > 0 else len(s.q) - 1
            v = s.q.pop(i); del s.vis[v]
            s.hand = i - 1 if i > 0 else None    # hand moves toward the head
            if s.hand is not None: s.hand += 1   # account for insert at head below
        s.q.insert(0, x); s.vis[x] = 0; return False


def opt_hits(trace, c):
    """Belady's MIN: on a miss evict the resident page used furthest in the future."""
    nxt, last = [0] * len(trace), {}
    for i in range(len(trace) - 1, -1, -1):
        nxt[i] = last.get(trace[i], float('inf')); last[trace[i]] = i
    res, hits = {}, 0
    for i, x in enumerate(trace):
        if x in res: hits += 1
        elif len(res) >= c:
            v = max(res, key=res.get); del res[v]
        res[x] = nxt[i]
    return hits
```
*Part 6: SIEVE from Algorithm 1 of its paper, and Belady's MIN, which precomputes each reference's next use (needs the whole trace up front).*

```
import random, bisect, itertools, sys, time
from policies import LRU, Clock, LRU2, TwoQ, ARC, LIRS, S3FIFO, SIEVE, opt_hits, run

def zipf_trace(n_pages, n_refs, alpha, seed=1):
    rng = random.Random(seed)
    w = [1 / (k ** alpha) for k in range(1, n_pages + 1)]
    cum = list(itertools.accumulate(w))
    perm = list(range(n_pages)); rng.shuffle(perm)     # popular pages scattered
    return [perm[bisect.bisect(cum, rng.random() * cum[-1])] for _ in range(n_refs)]

def scan_trace(seed=1):             # hot set of 600 plus 10% cold, then a scan
    rng, cold, t = random.Random(seed), 10**6, []
    for i in range(60000):
        if i % 20000 == 10000:      # every 20,000 refs a 6,000-page scan starts
            t += [10**8 + i * 10 + j for j in range(6000)]
        if rng.random() < 0.1: cold += 1; t.append(cold)
        else: t.append(rng.randrange(600))
    return t

def loop_trace(n_pages, laps): return list(range(n_pages)) * laps
```
*lab.py, part 1: three trace generators. Zipf with exponent 0.9, the hot-set-plus-scan model of lesson 5 at 10x scale, and a loop.*

```
POLICIES = {'LRU': LRU, 'CLOCK': Clock, 'Clock-sweep': lambda c: Clock(c, cap=5),
            'LRU-2': LRU2, '2Q': TwoQ, 'ARC': ARC, 'LIRS': LIRS,
            'S3-FIFO': S3FIFO, 'SIEVE': SIEVE}

def mrc(trace, sizes):
    print(f"{'policy':12s}" + ''.join(f"{c:>7d}" for c in sizes))
    for name, make in POLICIES.items():
        row = [1 - run(make(c), trace) / len(trace) for c in sizes]
        print(f"{name:12s}" + ''.join(f"{m:7.3f}" for m in row))
    row = [1 - opt_hits(trace, c) / len(trace) for c in sizes]
    print(f"{'OPT':12s}" + ''.join(f"{m:7.3f}" for m in row))

if __name__ == '__main__':
    which = sys.argv[1]; t0 = time.time()
    if which == 'zipf': mrc(zipf_trace(10000, 100000, 0.9), [100, 200, 400, 800, 1600])
    if which == 'loop': mrc(loop_trace(1000, 20), [500, 900, 1000, 1100])
    if which == 'scan': mrc(scan_trace(), [200, 400, 600, 800, 1000])
    print(f"({time.time() - t0:.0f} s)", file=sys.stderr)
```
*lab.py, part 2: the miss-ratio table. Run python3 lab.py zipf, loop or scan; each run took from a few seconds to under a minute.*

First check the simulator against the hand traces. On A B C D A E B F A G with 4 frames, LRU, CLOCK and clock-sweep must give 2 hits and MIN 3 (lessons 3 and 4); LRU-2 on A B A B C D E A B with 3 frames must give 4 against LRU's 2 (lesson 6); 2Q with Kin = 1 and Kout = 2 must give 1 on lesson 7's string. The loop of 5 on 4 frames must give LRU 0, LIRS 6 and MIN 8 (lessons 5 and 8). The same file also regenerates lesson 5's scan chart.

```
$ python3 check.py
LRU 2; CLOCK 2; sweep 2; LRU2 2; 2Q 2; ARC 2; LIRS 3; S3 2; SIEVE 2; OPT 3
lru2 ex 4 2
2q ex 1 0
LRU 0; CLOCK 0; sweep 0; LRU2 0; 2Q 3; ARC 0; LIRS 6; S3 3; SIEVE 0; OPT 8

$ python3 scan_shown.py        # lesson 5's chart, now reproducible
LRU          before  99.7%  during scan  67.3%
CLOCK        before  98.1%  during scan  61.7%
Clock-sweep  before 100.0%  during scan  75.0%
LRU-2        before 100.0%  during scan 100.0%
2Q           before 100.0%  during scan 100.0%
```
*Real output. check.py runs the hand-traced strings through policies.py; scan_shown.py is the script printed in lesson 5.*

```
$ python3 lab.py zipf      # 10,000 pages, 100,000 refs, alpha 0.9  (9 s)
policy          100    200    400    800   1600
LRU           0.737  0.659  0.572  0.476  0.371
CLOCK         0.749  0.671  0.585  0.489  0.382
Clock-sweep   0.730  0.651  0.564  0.467  0.362
LRU-2         0.638  0.567  0.493  0.413  0.324
2Q            0.637  0.567  0.495  0.418  0.336
ARC           0.624  0.554  0.484  0.408  0.327
LIRS          0.640  0.569  0.496  0.416  0.328
S3-FIFO       0.615  0.547  0.474  0.399  0.319
SIEVE         0.613  0.548  0.481  0.406  0.321
OPT           0.527  0.450  0.371  0.289  0.210
```
*Real output: miss ratio (misses / references) by cache size on a Zipf trace. 9,280 distinct pages appear, so 0.093 of the miss ratio at every size is first uses that no policy can avoid.*

**Animation: Miss ratio at one cache size, three traces (simulated)**
1. Zipf, 400 frames (4% of the pages): 2Q, ARC, LIRS, S3-FIFO and SIEVE beat LRU's 57.2% by 7.6 to 9.8 points; clock-sweep gains under 1. MIN's 37.1% is another 10 points below the best online policy.
2. Loop over 1,000 pages, 900 frames: LRU, clock-sweep, ARC and SIEVE miss every reference. LIRS (15.4%) nearly matches MIN (14.5%); 2Q (25.5%) and S3-FIFO (27.1%) also escape the cliff.
3. Hot set of 600 pages plus three 6,000-page scans, 600 frames: LRU 45.3%, clock-sweep 44.0%; ARC (31.9%) and SIEVE (32.2%) sit near MIN's 31.6% floor of first-time misses.

```
$ python3 lab.py loop      # pages 0..999 in order, 20 laps
policy          500    900   1000   1100
LRU           1.000  1.000  0.050  0.050
CLOCK         1.000  1.000  0.050  0.050
Clock-sweep   1.000  1.000  0.050  0.050
LRU-2         1.000  1.000  0.050  0.050
2Q            1.000  0.255  0.050  0.050
ARC           1.000  1.000  0.050  0.050
LIRS          0.530  0.154  0.050  0.050
S3-FIFO       1.000  0.271  0.050  0.050
SIEVE         1.000  1.000  0.050  0.050
OPT           0.525  0.145  0.050  0.050

$ python3 lab.py scan      # hot set 600 + 10% cold, three 6,000-page scans
policy          200    400    600    800   1000
LRU           0.797  0.611  0.453  0.360  0.340
Clock-sweep   0.797  0.608  0.440  0.344  0.339
2Q            0.778  0.581  0.419  0.324  0.324
ARC           0.774  0.546  0.319  0.316  0.316
S3-FIFO       0.774  0.559  0.368  0.317  0.316
OPT           0.528  0.387  0.316  0.316  0.316
(CLOCK, LRU-2, LIRS and SIEVE rows omitted here; see the text)
```
*Real output for the loop and scan traces (some rows of the scan table trimmed for length; CLOCK 0.474, LRU-2 0.319, LIRS 0.325 and SIEVE 0.322 at 600 frames).*

What the tables say. No policy wins everywhere: the shape of the workload decides. On Zipf the gains are steady but modest, and MIN stays far ahead because a skewed workload has many one-time pages that only knowledge of the future can skip. On loops, the policies that judge pages by reuse distance (LIRS) or that make new pages prove themselves (2Q, S3-FIFO) keep most of the loop; LRU-like policies get nothing below 1,000 frames and everything at or above it, the cliff from lesson 4. On scans, almost every scan-resistant policy approaches the floor once the 600-page hot set fits. SIEVE does well on this synthetic scan even though its paper warns it is not scan-resistant on real block traces, a reminder that a synthetic trace is a test of mechanisms, not a benchmark.

**Predict:** Change the loop trace to 1,100 pages and keep 1,000 frames. Which rows of the loop table change from 0.05 to 1.000, and what happens to LIRS?

*Answer:* LRU, CLOCK, clock-sweep, LRU-2, ARC and SIEVE jump to 1.000: every reuse distance (1,100) is now above the cache size. The rest keep most of the loop resident and cycle the excess through a small queue. Running `mrc(loop_trace(1100, 20), [1000])` gives 2Q 0.240, S3-FIFO 0.255, LIRS 0.145 and MIN 0.136. If your numbers disagree, look for a bug in the policy, not in the theory.

Now the real thing. On a throwaway PostgreSQL 17 cluster with `shared_buffers = 16MB` (2,048 buffers), a 177-page table `hot` is scanned six times so its buffers reach usage count 5. Then a 5,883-page table `big` is read twice: once by a sequential scan, which uses the bulk-read ring because the table is larger than a quarter of the pool, and once through an index scan, which uses the normal strategy. Finally, after a restart and the same warm-up, `UPDATE big SET pad = upper(pad)` dirties every page of big.

```
-- throwaway cluster: initdb -D ./data; start with
--   -c shared_buffers=16MB -c fsync=off -c autovacuum=off
-- and SET max_parallel_workers_per_gather = 0 in the session
CREATE EXTENSION pg_buffercache;
CREATE TABLE hot (id int PRIMARY KEY, pad text);       -- 177 pages
INSERT INTO hot SELECT g, repeat('h', 200) FROM generate_series(1, 6000) g;
CREATE TABLE big (id int PRIMARY KEY, pad text);       -- 5883 pages
INSERT INTO big SELECT g, repeat('b', 200) FROM generate_series(1, 200000) g;
VACUUM ANALYZE hot; VACUUM ANALYZE big; CHECKPOINT;
-- restart the server, then: run this 6 times to warm the hot set
SELECT count(pad) FROM hot;
-- phase 2: a sequential scan of big (uses the bulk-read ring)
SELECT count(pad) FROM big;
-- phase 3: the same pages through an index scan (normal strategy)
SET enable_seqscan = off; SET enable_bitmapscan = off;
SELECT count(pad) FROM big WHERE id > 0;
-- after each phase:
SELECT c.relname, count(*) AS buffers, round(avg(b.usagecount), 2) AS avg_usage,
       sum((b.usagecount = 5)::int) AS at_5, sum(b.isdirty::int) AS dirty
FROM pg_buffercache b JOIN pg_class c ON b.relfilenode = pg_relation_filenode(c.oid)
WHERE c.relname IN ('hot', 'big') GROUP BY c.relname ORDER BY c.relname;
```
*The experiment, run on PostgreSQL 17.11 in a private data directory, then deleted. Parallel workers were disabled so one backend did each scan; effective_io_concurrency was 0, the macOS default. Measured twice with the same counts.*

**Animation: Buffers held by each table in a 2,048-buffer pool (measured)**
1. After 6 scans of hot: all 177 of its pages are cached, every one with usage count 5. big has not been read.
2. After SELECT count(pad) FROM big, a sequential scan that read all 5,883 pages: big holds only 32 buffers (the 256 KB ring at 8 KB each), all with usage count 1. hot still has 177 buffers, all at usage count 5.
3. After reading the same pages through an index scan, which uses the normal clock-sweep strategy: big holds 1,874 buffers (average usage 0.59) and hot holds none. Same pages, different strategy, and the hot set is gone.
4. Separate run, same warm-up, then UPDATE big SET pad = upper(pad): big holds 1,801 buffers, all dirty, and hot none. Dirtied ring buffers leave the ring, and new row versions go to new pages through the normal strategy (big grows to 11,765 pages).

**Quiz:** In the PostgreSQL run, why did the sequential scan of big leave exactly 32 of its buffers in the pool?
A. PostgreSQL caches only the last 32 pages of any table
B. The pool had only 32 free buffers
C. The bgwriter evicted all other pages of big
D. The scan used a bulk-read ring of 256 KB, which is 32 buffers of 8 KB, and recycled it for all 5,883 pages

*Answer:* D. The scan used a bulk-read ring of 256 KB, which is 32 buffers of 8 KB, and recycled it for all 5,883 pages. A table larger than a quarter of shared_buffers is scanned with the bulk-read strategy. The ring is 256 KB (32 buffers here, below the 1/8 of shared_buffers cap of 256), and pins through a ring raise usage counts only to 1, so the scan recycles its own buffers and never takes the hot table's.

> **tip:** Extend the lab: add the lesson 6 correlated reference period to LRU2, add TinyLFU admission in front of LRU with a count-min sketch, sample the Zipf trace with SHARDS (keep pages with hash mod 1000 < 10 and scale distances by 100), or record a real trace from pg_buffercache snapshots and replay it.

## Sources

- [CMU 15-445 Fall 2024 notes: Buffer Pools](https://15445.courses.cs.cmu.edu/fall2024/notes/06-bufferpool.pdf)
- [O'Neil, O'Neil, Weikum: The LRU-K Page Replacement Algorithm for Database Disk Buffering (SIGMOD 1993)](https://www.cs.cmu.edu/~natassa/courses/15-721/papers/p297-o_neil.pdf)
- [Johnson, Shasha: 2Q, A Low Overhead High Performance Buffer Management Replacement Algorithm (VLDB 1994)](https://www.vldb.org/conf/1994/P439.PDF)
- [PostgreSQL source: src/backend/storage/buffer/README](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/README)
- [PostgreSQL source: freelist.c (clock-sweep and ring sizes)](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/freelist.c)
- [PostgreSQL source: buf_internals.h (BM_MAX_USAGE_COUNT)](https://github.com/postgres/postgres/blob/master/src/include/storage/buf_internals.h)
- [PostgreSQL docs: Resource Consumption (shared_buffers, bgwriter, vacuum_buffer_usage_limit)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [MySQL source: ha_innodb.cc (innodb_old_blocks_pct and innodb_old_blocks_time)](https://github.com/mysql/mysql-server/blob/trunk/storage/innobase/handler/ha_innodb.cc)
- [MySQL source: buf0buf.ic (when an old page is made young)](https://github.com/mysql/mysql-server/blob/trunk/storage/innobase/include/buf0buf.ic)
- [CMU 15-445 Fall 2024 Project 1: Buffer Pool Manager](https://15445.courses.cs.cmu.edu/fall2024/project1/)
- [CMU 15-445 Fall 2023 Project 1 (FetchPage and UnpinPage API)](https://15445.courses.cs.cmu.edu/fall2023/project1/)
- [PostgreSQL source: bufmgr.c (BufferAlloc, PinBuffer, BgBufferSync)](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/bufmgr.c)
- [Leis et al.: LeanStore, In-Memory Data Management Beyond Main Memory (ICDE 2018)](https://db.in.tum.de/~leis/papers/leanstore.pdf)
- [Leis et al.: Virtual-Memory Assisted Buffer Management (SIGMOD 2023)](https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/papers/vmcache.pdf)
- [OSTEP chapter 22: Beyond Physical Memory, Policies (MIN, stack property)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf)
- [Waldspurger et al.: Efficient MRC Construction with SHARDS (FAST 2015)](https://www.usenix.org/conference/fast15/technical-sessions/presentation/waldspurger)
- [Megiddo, Modha: ARC, A Self-Tuning, Low Overhead Replacement Cache (FAST 2003)](https://www.usenix.org/conference/fast-03/arc-self-tuning-low-overhead-replacement-cache)
- [Jiang, Chen, Zhang: CLOCK-Pro (USENIX ATC 2005), also describes LIRS](https://www.usenix.org/legacy/events/usenix05/tech/general/full_papers/jiang/jiang.pdf)
- [Einziger, Friedman, Manes: TinyLFU, A Highly Efficient Cache Admission Policy](https://arxiv.org/abs/1512.00727)
- [Yang et al.: FIFO Queues are All You Need for Cache Eviction (S3-FIFO, SOSP 2023)](https://jasony.me/publication/sosp23-s3fifo.pdf)
- [Zhang et al.: SIEVE is Simpler than LRU (NSDI 2024)](https://www.usenix.org/conference/nsdi24/presentation/zhang-yazhuo)
- [OpenZFS source: arc.c (differences from Megiddo and Modha's ARC)](https://github.com/openzfs/zfs/blob/master/module/zfs/arc.c)
- [PostgreSQL docs: pg_buffercache](https://www.postgresql.org/docs/current/pgbuffercache.html)
- [MySQL 8.4 manual: Configuring Buffer Pool Flushing](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-flushing.html)
