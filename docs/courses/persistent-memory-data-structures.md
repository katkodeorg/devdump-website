# Persistent memory data structures: crash consistency per cache line

How stores to byte-addressable persistent memory become durable, and how flushes, fences, 8-byte publishes, logs, crash-state testing and persistent B+tree and hash designs keep data consistent across power loss.

Storage, I/O and distributed · Advanced · 9 lessons · about 150 minutes · https://devdump.katkode.com/courses/persistent-memory-data-structures

Why it matters: Persistence needs flush ordering, like fsync and memory fences.

Prerequisites: [fsync, write-ahead logs and group commit](https://devdump.katkode.com/courses/fsync-wal-group-commit.md), [Memory ordering (acquire/release, seq_cst) and the C++/Rust model](https://devdump.katkode.com/courses/memory-ordering.md)

## What you will learn

- Explain why a completed store to persistent memory may or may not survive a power failure, and what ADR and eADR change
- Order durability with CLWB, CLFLUSHOPT and SFENCE (or DC CVAP and DSB on Arm), and enumerate the crash states a sequence can leave
- Build a crash-state simulator, and choose between pmemcheck and pmreorder to catch a missing or misplaced fence
- Design an update that is crash-consistent by writing out of place and publishing it with one aligned 8-byte store
- Trace libpmemobj undo and redo logs through a crash at every step, including how recovery finishes an allocation
- Judge whether a concurrent persistent object is durably linearizable, and place the reader-side flush
- Compare wB+tree, NV-Tree and FAST&FAIR by flushes per insert, search cost and recovery work
- Apply RECIPE's conditions and the measured Optane behavior (256 B XPLine, 2x to 3x read latency) to index and hash table design

## Lesson 1: Why a finished store is not yet durable

In the prerequisite course, durability meant a system call: you wrote into the page cache, then `fsync` pushed whole pages to the device. **Persistent memory** (PM) removes that layer. It is non-volatile memory that sits on the memory bus and is byte-addressable, like DRAM. The best-known product was Intel Optane DC Persistent Memory, built on 3D XPoint media, a non-volatile memory technology Intel developed with Micron; Intel began winding the product line down in 2022.

On Linux you reach it through a **DAX** (direct access) file system. In the kernel's words, for file mappings "the storage device is mapped directly into userspace", so `mmap` gives you a pointer and plain loads and stores read and write the media. No page cache and no system call sit in the data path.

That sounds like durability for free: the store instruction retires (the core counts it as finished and moves on), and the bytes are in non-volatile memory. They are not. Between the core and the media sit the CPU caches, which are volatile, and the memory controller's **write pending queue** (WPQ), a buffer where writes wait their turn to go out to the memory module.

Intel's **ADR** (asynchronous DRAM refresh) feature guarantees that anything already in the WPQ reaches the media on power failure, using stored energy. Yang et al., a 2020 study that measured real Optane hardware (lesson 9 returns to it), quote a hold-up time, the window that stored energy must cover, under 100 microseconds. The caches are outside what ADR protects. So the **persistence domain**, the set of places from which data survives power loss, starts at the memory controller, not at the core.

**Animation: Where a store lives on its way to persistent memory**
1. Simplified Optane-era platform with ADR. Only the write pending queue and the media are inside the power-fail protected domain. The caches are volatile.
2. The core executes store x = 42. The instruction completes as soon as the line is written in L1, where it sits marked dirty. Other threads can already read 42.
3. Power fails now. The dirty line in L1 is lost, and after reboot the media still holds the old value. The store was visible but never durable.
4. Rerun with a cache-line write-back (CLWB) and a fence. The dirty line is written back toward the memory controller and reaches the WPQ.
5. Once the line is in the WPQ, it is durable: on power failure ADR drains it to the media. The fence is what lets software know this has happened before it continues.
6. With eADR (extended ADR) the platform also flushes the caches on power failure, so the protected domain grows to include them. Cache flushes become unnecessary, but fences can still be needed for ordering.

**Predict:** A program on an ADR-only machine stores x = 42 to a DAX-mapped persistent memory file, reads it back (gets 42), and does nothing else. Then the power fails. After reboot, what does x hold?

*Answer:* **You cannot know.** It may be the old value: the line was still dirty in a volatile cache. It may also be 42: caches evict dirty lines whenever they need the space, and an evicted line goes to memory.

The manual of PMDK (the Persistent Memory Development Kit, Intel's open-source libraries for programming persistent memory) warns about exactly this: stores "can become persistent at any time" before you ask for persistence. A crash-consistent design therefore has to be correct for every combination of which unflushed lines happened to reach the media.

> **warn:** Common misconception: "unflushed stores are lost on a crash." Some are, some are not, and the hardware chooses. Treat each dirty cache line as independently maybe-persisted. Flushes give you a lower bound on what is durable, never an upper bound.

PMDK's `libpmem2` library names three cases, which it calls **granularities**:

- `PMEM2_GRANULARITY_PAGE`: the mapping is not real PM (or lacks `MAP_SYNC`, an `mmap` flag explained just below), so you must use `msync` (which flushes a mapped range) or `fsync` as with any file.
- `PMEM2_GRANULARITY_CACHE_LINE`: the protected domain covers the memory controller, so you flush cache lines (CLWB, CLFLUSHOPT or CLFLUSH on x86: instructions that write a cache line back toward memory, compared in the next lesson) and fence.
- `PMEM2_GRANULARITY_BYTE`: the protected domain also covers the CPU caches (eADR), so no flushes are needed.

In PMDK's source, the choice is mechanical: without a working `MAP_SYNC` mapping it picks PAGE; otherwise it reads the region's `persistence_domain` in sysfs (the `/sys` files where the Linux kernel reports device properties) and picks BYTE only if it says `cpu_cache`.

Why does `MAP_SYNC` matter? Even if your data reaches the media, the file system's own metadata (which block backs which file offset) must be durable too. The `mmap` man page says a `MAP_SYNC` mapping guarantees that writable mapped memory "will be visible in the same file at the same offset even after the system crashes". It requires `MAP_SHARED_VALIDATE` (a variant of `MAP_SHARED` that makes the kernel reject flags it does not support instead of silently ignoring them) and a DAX file; other files fail with `EOPNOTSUPP`, the "operation not supported" error.

> **tip:** Will this carry over to CXL? CXL-attached persistent memory has the same problem of data still in flight at power loss, and the CXL standard answers it with **Global Persistent Flush** (GPF), a hardware flow that writes back caches and flushes device buffers into the persistence domain when power is about to fail. The CXL and memory disaggregation course covers GPF; this course stays with the software side: flushes, fences and the data structures built on them.

**Quiz:** A server has ADR but not eADR. You map a file on a DAX file system with MAP_SHARED_VALIDATE | MAP_SYNC. Which granularity does libpmem2 report for the mapping?
A. PMEM2_GRANULARITY_CACHE_LINE: flush the touched cache lines, then fence
B. PMEM2_GRANULARITY_PAGE: you still need msync for durability
C. PMEM2_GRANULARITY_BYTE: every retired store is already durable
D. It depends on whether you use CLWB or CLFLUSHOPT

*Answer:* A. PMEM2_GRANULARITY_CACHE_LINE: flush the touched cache lines, then fence. MAP_SYNC succeeded, so the mapping is real persistent memory and PAGE is not needed. Without eADR the caches are outside the protected domain, so the result is CACHE_LINE. BYTE requires the persistence_domain to include cpu_cache. The flush instruction choice does not change the granularity.

**Quiz:** Which statement about the persistence domain on an ADR platform is correct?
A. Data is durable once the store instruction retires
B. Data is durable only once the 3D XPoint media has finished writing it
C. Data is durable once it reaches the memory controller's write pending queue
D. Data is durable once another core has read the new value

*Answer:* C. Data is durable once it reaches the memory controller's write pending queue. ADR includes the WPQ: anything that reaches it is drained to the media on power failure. Retirement and visibility to other cores both happen while the line is still in a volatile cache. Waiting for the media itself is stronger than needed.

> **key:** Visibility and durability are different events. A store becomes visible when it reaches the coherent cache, and durable only when its line reaches the persistence domain. On ADR platforms, software must close that gap explicitly.

## Lesson 2: Flushes, fences and the order things become durable

In the memory-ordering course you controlled **visibility order**: the order in which other threads see your stores. Persistent memory adds a second order, the **persistence order**: the order in which cache lines reach the persistence domain. The two can differ, because eviction and write-back happen per cache line, at times the hardware picks.

On x86 you control persistence with three cache-line instructions and a fence.

- **CLFLUSH** writes back a dirty line and invalidates it. Executions are ordered with each other and with writes, so a run of them is effectively serialized.
- **CLFLUSHOPT** (an optimized CLFLUSH) does the same but is weakly ordered: it is not ordered with other CLFLUSHOPT or CLWB, nor with younger (later in program order) writes to the same line.
- **CLWB** writes back a modified line and *may* keep it in the cache in a clean state, so a later read can still hit. Same weak ordering as CLFLUSHOPT.
- **SFENCE** (store fence) makes every prior store, and every prior CLWB/CLFLUSHOPT, globally ordered before any later store.

PMDK picks CLWB when the CPU has it, else CLFLUSHOPT, else CLFLUSH, and implements "drain" as SFENCE.

x86 also has **non-temporal stores** (MOVNTI and its relatives, labeled ntstore in later charts). Non-temporal means the data is not expected to be reused soon, so these stores bypass the caches and head straight toward memory. They are weakly ordered too, so they also need an SFENCE.

```
void persist(const void *addr, size_t len)
{
    uintptr_t end = (uintptr_t)addr + len;
    uintptr_t p = (uintptr_t)addr & ~(uintptr_t)63;
    for (; p < end; p += 64)
        _mm_clwb((void *)p);   /* write back one 64 B line */
    _mm_sfence();              /* order: all write-backs done */
}
```
*Simplified from PMDK's x86 flush loop (src/libpmem2/x86_64/flush.h) plus its drain. PMDK calls this flush plus drain pmem_persist.*

**Animation: Persisting a 100-byte record that starts at offset 40**
1. The record covers bytes 40 to 139 (addr 0x28 is 40 in hexadecimal) of a 64-byte-aligned region. Flushes work on whole lines, so first compute where the range ends: 40 plus 100 is 140, or 0x8c.
2. Round addr down to its cache line by clearing the low 6 bits, which hold the offset inside a 64-byte line (64 is 2 to the 6th): 0x28 becomes 0x00. The record starts in the middle of that line.
3. Write back line 0x00. It holds bytes 40 to 63 of the record (plus 40 bytes of neighbors, which get written back too).
4. Next line, 0x40, is fully inside the record.
5. Line 0x80 holds the last 12 bytes (128 to 139). A 100-byte record touched 3 lines because it was not aligned.
6. p = 0xc0 is past end = 0x8c, so the loop exits. The three write-backs may still be in flight and in any order.
7. SFENCE: no later store becomes visible until the three write-backs are ordered. After this line, the record is durable on an ADR platform.

Arm has the same shape under different names. Armv8.2 added **DC CVAP**, "clean data cache by address to Point of Persistence" (feature FEAT_DPB): it writes a dirty line back to the point the platform declares safe from power loss, and if the memory system identifies no Point of Persistence it behaves as DC CVAC, a clean to the point of coherency. Armv8.5's **DC CVADP** (FEAT_DPB2) cleans to a Point of Deep Persistence. Like CLWB, the clean is asynchronous: the Linux kernel's arm64 helper for persistent memory issues DC CVAP for each line, then **DSB SY** (a data synchronization barrier that waits for the cleans to finish), and falls back to DC CVAC on CPUs without the feature.

Do not hard-code 64 bytes: read the line size from the CTR_EL0 register, which Linux lets user code read (macOS does not: the read traps). Some Arm laptop chips report 128-byte lines and both FEAT_DPB and FEAT_DPB2 but have no persistent memory, so the code below was compiled, not run.

```
#include <stdint.h>
#include <stddef.h>

/* Smallest data cache line, from CTR_EL0.DminLine (log2 of words). */
static size_t dcache_line(void)
{
    uint64_t ctr;
    __asm__ volatile("mrs %0, ctr_el0" : "=r"(ctr));
    return (size_t)4 << ((ctr >> 16) & 0xf);
}

/* Clean every line of [addr, addr+len) to the Point of Persistence,
 * then wait for completion. Needs FEAT_DPB (Armv8.2 DC CVAP). */
void persist_arm64(const void *addr, size_t len)
{
    size_t line = dcache_line();
    uintptr_t end = (uintptr_t)addr + len;
    uintptr_t p = (uintptr_t)addr & ~(uintptr_t)(line - 1);
    for (; p < end; p += line)
        __asm__ volatile("dc cvap, %0" : : "r"(p) : "memory");
    __asm__ volatile("dsb sy" : : : "memory");
}
```
*Arm64 version of persist(), following the kernel's dcache_clean_pop. Compiled with clang for arm64; not run (it needs persistent memory).*

Back to the non-temporal stores from the list above: they leave no dirty line behind, so there is nothing to CLWB, but being weakly ordered they still need the SFENCE. When does it win? Yang et al. (FAST 2020, the USENIX Conference on File and Storage Technologies) measured that ntstores had lower latency than store plus clwb for accesses over 512 B and the highest bandwidth over 256 B, which the authors attribute to a store plus clwb first having to read the line into the cache. Lesson 9 turns this into their design guideline. PMDK's `pmem_memcpy` family exposes the choice as the flags `PMEM_F_MEM_NONTEMPORAL` and `PMEM_F_MEM_TEMPORAL`, and without a flag it guesses from the size.

```
#include <immintrin.h>
#include <stdint.h>
#include <stddef.h>

/* Copy n bytes (dst and n 8-byte aligned) with non-temporal stores:
 * the data bypasses the caches, so no CLWB is needed, but the
 * stores are weakly ordered, so one SFENCE makes them durable
 * (on ADR) before anything that depends on them. */
void nt_copy_persist(void *dst, const void *src, size_t n)
{
    long long *d = dst;
    const long long *s = src;
    for (size_t i = 0; i < n / 8; i++)
        _mm_stream_si64(&d[i], s[i]);   /* MOVNTI */
    _mm_sfence();
}
```
*x86-64 sketch of a large persistent copy with MOVNTI. Syntax-checked with clang for an x86-64 target; not run (it needs an x86 machine with persistent memory).*

Now the classic pattern. You append a node to a persistent linked list: first fill the node, then point `head` at it. The node and `head` live in different cache lines, so each line is independently maybe-persisted at a crash. Let us count the possible states of the media after a crash at any point during this sequence.

**Predict:** Without any flush or fence, how many of the 4 combinations (node persisted or not, head persisted or not) are possible after a crash, and which one is dangerous?

*Answer:* All 4 are possible, because either line can be evicted at any time. The dangerous one is **head persisted, node not**: after reboot `head` points at garbage.

If you persist the node (CLWB on its lines, then SFENCE) before storing `head`, the state "head only" becomes impossible and the remaining 3 states are all consistent.

**Animation: Reachable crash states for: fill node, then set head**
1. No flushes: every combination of the two cache lines is reachable after a crash, including head only, where head points at an unwritten node.
2. Flush the node lines but omit the SFENCE: CLWB is not ordered with younger stores, so head can still reach memory first. Still 4 states.
3. CLWB the node, SFENCE, then store head: head cannot become durable before the node. 3 reachable states, all consistent (the first two simply lose the append).

One more hardware fact makes this work: the store to `head` itself must not tear. A torn write is one where, after a crash, part of it holds the new bytes and part the old. The guarantee persistent designs build on is that an **aligned** 8-byte word is written all or nothing even if power fails mid-write. Chen and Jin (VLDB 2015) assume exactly that, and explicitly not whole cache lines; the FAST&FAIR authors (FAST 2018) say failure-atomicity is "guaranteed in the granularity of 8 bytes rather than cache lines".

Alignment is part of the deal. An 8-byte store at an address that is not a multiple of 8 covers two words, and one that crosses a line boundary covers two lines that are written back independently, so both can tear (the next lesson's simulator shows it). RECIPE, a 2019 SOSP paper on converting concurrent in-memory indexes into persistent ones, states the size limit: "If the write is larger than eight bytes, a crash could lead to a torn write."

> **warn:** A fence without a flush does nothing for durability on ADR platforms, and a flush without a fence gives no ordering: CLWB and CLFLUSHOPT are not ordered with each other or with later stores. You need both, in the order store, flush, fence, then the dependent store.

**Quiz:** Spot the bug: `n->key = k; n->next = old; clwb(n); head = n; clwb(&head); sfence();` (n fits in one line; head is in another line).
A. Nothing: the final sfence orders everything before it
B. CLWB should be CLFLUSH, because CLWB keeps the line in cache so it is not durable
C. The sfence must come between clwb(n) and head = n; otherwise head can be durable before the node
D. head must be written with a non-temporal store

*Answer:* C. The sfence must come between clwb(n) and head = n; otherwise head can be durable before the node. The single trailing fence only guarantees both lines are durable at the end. Before it, head = n may be evicted or written back first, giving the head-only crash state. CLWB keeping a clean copy in cache is fine: the data was written back.

**Quiz:** A record has two 8-byte fields, version and value, in different cache lines, and you update both in place with two ordinary stores, then persist both. A crash happens before the persist completes. How many of the 4 combinations of old and new fields can appear after reboot?
A. Only 2: all old or all new
B. 3: the hardware never persists value before version
C. 1: the persist call makes the update atomic
D. 4, two of which are torn mixes of old and new

*Answer:* D. 4, two of which are torn mixes of old and new. Each 8-byte field is failure-atomic on its own, but together they are 16 bytes: old/old, new/new, old/new and new/old are all reachable, so 2 of the 4 are torn. pmem_persist is explicitly not atomic. You need an out-of-place copy or a log.

## Lesson 3: Build it: emulate persistent memory and enumerate crash states

Every claim in the last lesson was a claim about which states a crash can leave. Take the list append: fill the node, flush, fence, swing `head`. We argued that 3 combinations of the two lines are reachable and none is broken. Arguing by hand works for 2 lines and 6 instructions. It does not work for a B+tree split that touches 20 lines.

So let a program do it. Write the operation as a list of events (store, clwb, sfence), pick a crash point after any event, and compute every state the medium could hold. Then run a recovery checker on each one. This lesson builds that simulator in about 70 lines of Python, needs no persistent memory, and then shows the real tools that do the same job for real programs.

The model follows the rules of lessons 1 and 2, simplified to x86 with ADR:

- A store changes only the cache. Each **unit** of memory may be written back at any moment, so after a crash each unit holds some **prefix** of its own store history: the first k stores to it, for some k.
- Why a prefix: stores to one line take effect in program order, and a write-back copies the line's current contents.
- A CLWB records how many stores its line had at that moment. A later SFENCE makes that count a **lower bound**: crashes after the fence must keep at least those stores.
- The unit is either a 64-byte line (lines are written back whole) or an aligned 8-byte word, the only unit the hardware promises is failure-atomic. Running both shows which designs lean on the stronger assumption.

Units are independent of each other, so the reachable states are the product of each unit's allowed prefixes.

```
def states(tr, p, unit):
    """Every media state a crash after event p can leave."""
    g = tr.line if unit == 'line' else 8   # failure-atomic unit
    hist, pend, guar = {}, {}, {}
    for e in tr.ev[:p]:
        if e[0] == 'st':                   # split at unit edges
            for u, a, d in split(e[1], e[2], g):
                hist.setdefault(u, []).append((a, d))
        elif e[0] == 'clwb':               # remember what it covers
            for u in units_of_line(e[1], g, tr.line):
                pend[u] = len(hist.get(u, []))
        else:                              # sfence: now guaranteed
            for u, k in pend.items():
                guar[u] = max(guar.get(u, 0), k)
            pend = {}
    units = sorted(hist)
    ranges = [range(guar.get(u, 0), len(hist[u]) + 1) for u in units]
    for choice in itertools.product(*ranges):  # each unit: a prefix
        m = bytearray(tr.init)
        for u, k in zip(units, choice):
            for a, d in hist[u][:k]:
                m[a:a + len(d)] = d
        yield bytes(m)
```
*The heart of pmsim.py, written and run for this lesson (Python 3, no dependencies). split cuts a store at unit boundaries, so a misaligned or line-crossing store becomes two independent pieces. explore() calls this for every crash point and runs a checker on each state.*

**Animation: Crashing after every event of the buggy list append**
1. A crash before any event leaves the start state: 1 state, consistent. This is the quiz bug from lesson 2: flush the node, store head, flush head, one trailing fence.
2. After the first store, line 1 holds either nothing new or the key: 2 states. The node is half written, but head still points at the old list, so recovery is fine.
3. After both node stores, line 1 holds a prefix of length 0, 1 or 2: 3 states. The clwb adds a pending write-back but no guarantee yet, so the count stays at 3.
4. Now head is stored. Line 0 has 2 possible prefixes and line 1 still has 3, because no fence has run: 3 x 2 = 6 states. Two are broken: head points at a node whose key or next never arrived.
5. The sfence turns both pending write-backs into guarantees: only the final state remains. The bug lives entirely in the window before the fence, which is why testing only the end state never finds it.

**Predict:** Move the sfence so it sits right after `clwb(node)` (the correct order from lesson 2) and add one more `sfence()` at the end. How many distinct media states does the simulator report across all crash points, and how many are bad?

*Answer:* **4 states, 0 bad.** Across the 8 crash points the simulator finds: the old list, the node half written, the node complete but unpublished, and the published list. The state "head new, node garbage" can no longer be built, because after the first fence line 1 must hold both node stores before line 0 changes at all.

The same counts give the 4 versus 3 combinations of lesson 2 once a half-written node is counted as "node not durable".

```
list append: none           unit=line states=   6 bad=  2
list append: fence-at-end   unit=line states=   6 bad=  2
list append: correct        unit=line states=   4 bad=  0
log append x3: unordered    unit=line states=  72 bad= 35
log append x3: unordered    unit=word states=2048 bad=1463
log append x3: ordered      unit=line states=  15 bad=  0
log append x3: ordered      unit=word states=  25 bad=  0
bucket x2: same-line, no fence  unit=line states=7  bad=0
bucket x2: same-line, no fence  unit=word states=15 bad=6
bucket x2: fenced               unit=word states=9  bad=0
misaligned 8-byte store at +4   unit=word states=4  bad=2
aligned 8-byte pointer store    unit=word states=2  bad=0
16-byte handle, one store       unit=line states=2  bad=0
16-byte handle, one store       unit=word states=4  bad=2
8-byte store across a line      unit=line states=4  bad=2
sorted leaf shift: fence-before-count  unit=line states=22 bad=19
bitmap leaf insert: fenced      unit=line states=3  bad=0
```
*Real output of experiments.py (trimmed and aligned; each run takes well under a second). The full file also covers the directory doubling of lesson 9 and the dirty read of lesson 6.*

Three results are worth reading slowly.

- **Ordering, not flushing, is what matters.** The unordered log flushes every line once at the end and still has 35 bad states out of 72; persisting each record before bumping the count leaves none.
- **Same-line tricks depend on the model.** Writing a bucket's slot and then its valid bit in the same line, with no fence, is safe if lines are written back whole (0 bad) and unsafe if only 8-byte words are atomic (6 bad). Some published designs rely on the stronger assumption; know when you do.
- **Wider than 8 bytes tears.** A 16-byte handle written by one SSE store, a misaligned 8-byte store, and an 8-byte store across a line all produce mixed old and new bytes. Only the aligned 8-byte store has 0 bad states in both models.

> **warn:** The simulator is a model, not a proof about hardware. It assumes one thread, stores to one line taking effect in program order (true for x86 stores, not for every Arm store pair), no compiler reordering, and that a crash only loses cache contents. It also treats the persistence domain as ADR. Its value is that it is exhaustive within those rules, and small enough to read.

To run real code against a persistent memory programming model without Optane, Linux can **emulate** it: the `memmap=nn!ss` kernel parameter reserves a range of ordinary RAM (for example `memmap=4G!12G`, 4 GB starting at 12 GB), the kernel shows it as a `/dev/pmem0` device, and you put a DAX file system on it. Your program then uses `mmap`, MAP_SYNC, flushes and fences exactly as on real hardware.

What you do not get is persistence or realistic speed. The range is DRAM, so its contents do not survive a power cycle, and Yang et al. found every emulation method they tried, including "pretending DRAM is persistent", inaccurate for performance. Use emulation to test code paths, not to measure.

```
# kernel command line (GRUB), then reboot
memmap=4G!12G

# a /dev/pmem0 device appears; give it a DAX file system
sudo mkfs.ext4 /dev/pmem0
sudo mount -o dax /dev/pmem0 /pmem
mount -v | grep /pmem    # the options must include dax
```
*From the pmem.io guide to the memmap option. Not run: the commands need a Linux host with root access.*

For real programs, PMDK's toolchain has two tools.

**pmemcheck** is a Valgrind tool that tracks every store to registered persistent memory regions and checks for the store, flush, fence pattern. At exit it reports each store that was never made durable, with its state: DIRTY (never flushed) or FLUSHED (flushed but never fenced). PMDK's libraries register their mappings, flushes and fences with it automatically; hand-written code uses macros such as `VALGRIND_PMC_REGISTER_PMEM_MAPPING`, `VALGRIND_PMC_DO_FLUSH` and `VALGRIND_PMC_DO_FENCE`. Its manual warns that a clean report "does NOT make your program fail-safe".

**pmreorder** takes a store log recorded by pmemcheck and replays it, reordering the stores between persistence barriers (a flush plus fence) and running a consistency checker you supply on every resulting file. Its engines range from `ReorderFull` (every permutation, expensive) to `ReorderPartial` and the accumulative engines. The checker is a program that returns 0 for a consistent file and 1 otherwise, which is exactly the role of `ll_ok` in our simulator.

```
# 1. record every store to persistent memory
valgrind --tool=pmemcheck -q --log-stores=yes \
    --print-summary=no --log-file=store_log.log \
    --expect-fence-after-clflush=yes ./list_append /pmem/pool

# 2. replay with reordering; check_list exits 0 if consistent
python pmreorder.py -l store_log.log -r ReorderFull \
    -o pmreorder_out.log -c prog -p ./check_list
```
*Command shapes from the pmreorder man page. Not run: pmemcheck needs PMDK's modified Valgrind.*

> **key:** Two different bugs need two different tools. A missing flush or fence at the end is visible in the final state, so pmemcheck reports it. A fence in the wrong place, like lesson 2's quiz bug, leaves a clean final state: only a tool that reorders stores inside the unsafe window and checks each result, pmreorder or the simulator above, catches it.

**Quiz:** The code is `n->key = k; n->next = old; clwb(n); head = n; clwb(&head); sfence();` (lesson 2's quiz bug) and the program exits normally. What do the two PMDK tools report?
A. pmemcheck reports the head store as FLUSHED but not fenced; pmreorder finds nothing
B. Both report it: pmemcheck flags the store order and pmreorder flags the crash state
C. pmemcheck reports nothing, because every store was flushed and fenced by exit; pmreorder with ReorderFull and a list checker finds the head-before-node state
D. Neither can find it, because reordering tools only look at stores within one cache line

*Answer:* C. pmemcheck reports nothing, because every store was flushed and fenced by exit; pmreorder with ReorderFull and a list checker finds the head-before-node state. At exit every store has gone through flush and the final SFENCE, so pmemcheck has nothing to report. pmreorder replays the stores between barriers in reordered sequences; one of them persists head before the node, and the checker rejects it. That is the 6-state window in the codetrace above.

**Quiz:** A bucket stores a key-value slot and its 1-bit valid flag in the same 64-byte line, and the insert writes the slot then the flag with no fence between them. Which statement matches the simulator's results?
A. It is unsafe in every model, because no fence separates the two stores
B. It is safe if a line is always written back whole, but not under the 8-byte guarantee the hardware documents, where the flag's word can persist without the slot's words
C. It is safe in every model, because stores to one line are ordered
D. It is safe only if the flag is written with a non-temporal store

*Answer:* B. It is safe if a line is always written back whole, but not under the 8-byte guarantee the hardware documents, where the flag's word can persist without the slot's words. With whole-line write-back, any persisted prefix that includes the flag includes the earlier slot stores: 0 bad states. If only aligned 8-byte words are atomic, each word is an independent unit and the flag's word can reach the media alone: 6 bad states. The designs in later lessons say which assumption they make.

**Quiz:** Trace: `st x` (line 0); `clwb(x)`; `st y` (line 1); `sfence()`. How many media states can a crash right after the sfence leave?
A. 1: the fence makes everything durable
B. 4: the two lines are independent
C. 3: x may still be lost
D. 2: x is guaranteed, y may or may not have been written back

*Answer:* D. 2: x is guaranteed, y may or may not have been written back. The sfence turns the pending write-back of line 0 into a guarantee, so x is always durable. y was never flushed: line 1 may or may not have been evicted, so 2 states. A fence orders and completes earlier flushes; it does not flush anything by itself.

## Lesson 4: Publishing an update with one 8-byte store

The torn-field quiz at the end of lesson 2 leads to the core recipe for updates that do not fit in 8 bytes: **never overwrite live data in place**. Write the new version somewhere unreachable, persist it, then make it reachable with one aligned 8-byte store (a pointer), and persist that.

At every crash point the structure is either the old version or the new one, because the only store that changes what is reachable cannot tear. This is the same copy-on-write idea file systems use for metadata, applied at cache-line scale.

The rest of this lesson uses libpmemobj, which keeps your objects in a **pool**: a file on persistent memory that the library manages as a heap.

**Animation: Crash-consistent insert at the front of a persistent list**
1. Starting state, fully durable: head points at node 1, which points at node 2.
2. Allocate the new node and fill key and next. Nothing reachable has changed, so a crash here leaves the old list intact.
3. Persist the new node: CLWB its line, SFENCE. It is now durable but still unreachable.
4. Swing head with one aligned 8-byte store. Readers now see key 3 first. The head line is dirty, so a crash may still revert to the old list, which is consistent.
5. Persist head (CLWB, SFENCE). The insert is durable. At no point could a crash expose a half-written node.

**Predict:** A crash hits after the new node is durable but before head is swung. The list is consistent. Is anything wrong with the persistent state?

*Answer:* Yes: the new node's memory is allocated but unreachable, a **persistent memory leak**. In DRAM a leak dies with the process. Here the heap is itself persistent, so the leak survives every reboot.

The allocator and the link must therefore be one failure-atomic step. libpmemobj's `pmemobj_alloc` does this: if the destination handle (the persistent pointer that will hold the new object) lives in the pool, it is "modified atomically", and an allocation interrupted before its constructor finishes is reclaimed. Internally the allocator uses a small **redo log**: it persists the new values first and applies them after, so recovery can finish a half-done step.

How does a redo log finish or discard a half-done allocation? PMDK's source shows the steps. The allocator collects its changes as redo entries, each one sets an 8-byte word to a value or sets or clears bits in it (for example a bit in the heap's allocation metadata and the destination handle). It then writes all entries plus a **checksum** over them into a small redo log in log space that the calling thread holds while the call runs (PMDK calls it a lane, lesson 5) in one persistent copy. The checksum is the commit mark: a log whose checksum verifies is complete, a torn one is not. Next it applies the entries in place, and finally clears the log's header.

On restart, recovery checks each lane's redo log. If the checksum verifies, it applies the entries again and clears the log; if not, it ignores the log. Applying twice is harmless, because setting a word to a fixed value, or setting or clearing the same bits, gives the same result again.

**Animation: Allocator redo log: commit by checksum, then apply**
1. Simplified: 2 entries, set the allocation bit for new object B and set head to B. A crash while the log is being written leaves a checksum that does not verify, so recovery ignores the log. Nothing was allocated.
2. The entries and a matching checksum are durable: this is the commit point. A crash now makes recovery verify the checksum and apply both entries, so the allocation and the link happen together.
3. Apply in place. A crash after the bit is set but before head changes looks half done on the media, yet recovery reapplies both entries from the still-valid log. Setting a word twice changes nothing.
4. Both entries applied and persisted, then the log header is zeroed. Recovery finds an empty log and keeps bit = 1, head = B. No crash point leaves an allocated but unreachable object.

```
#include <libpmemobj.h>

struct node { uint64_t key; PMEMoid next; };
struct root { PMEMoid head; };
struct args { uint64_t key; PMEMoid old_head; };

/* Runs on the new, still unreachable object; must persist it. */
static int node_init(PMEMobjpool *pop, void *ptr, void *arg)
{
    struct node *n = ptr;
    struct args *a = arg;
    n->key = a->key;
    n->next = a->old_head;
    pmemobj_persist(pop, n, sizeof *n);
    return 0;
}

/* r->head lives in the pool, so pmemobj_alloc allocates the node,
 * runs node_init, and changes r->head as one fail-safe step. */
int push_front(PMEMobjpool *pop, struct root *r, uint64_t key)
{
    struct args a = { key, r->head };
    return pmemobj_alloc(pop, &r->head, sizeof(struct node), 1,
                         node_init, &a);
}
```
*Single-threaded sketch with the real libpmemobj calls. pmemobj_alloc writes the new PMEMoid into `r->head` as part of its fail-safe step. Syntax-checked against a stub of the libpmemobj header; not run.*

A second surprise: you cannot store raw virtual addresses in persistent memory. The pool is mapped at whatever address `mmap` returns on this run, which can differ on the next run (and address space layout randomization makes it likely). A pointer saved last time may point into nothing.

libpmemobj stores a 16-byte handle, `PMEMoid`, holding `pool_uuid_lo` (8 bytes of the pool's universally unique identifier, so it names which pool) and `off` (byte offset inside it). `pmemobj_direct` turns it into a pointer by adding the offset to the pool's current base address.

$$
\texttt{ptr} = \texttt{base}_{\text{this run}} + \texttt{off}
$$
*Example: off = 0x1f40. Run 1 maps the pool at 0x7f3a00000000, giving 0x7f3a00001f40. Run 2 maps it at 0x7f9c40000000, giving 0x7f9c40001f40. The stored offset never changes.*

> **tip:** Because a PMEMoid is 16 bytes, it is wider than the 8-byte failure-atomic unit. That is why libpmemobj changes handles inside the pool through its logs rather than with a bare store. If you design your own structures, an 8-byte offset (with the pool implied) keeps the single-store publish possible.

The same principle explains which concurrent DRAM indexes are easy to make persistent. RECIPE's **Condition #1** covers indexes whose writes become visible to other threads through "a single hardware-atomic store", such as CLHT (the cache-line hash table, which packs each bucket into one 64-byte cache line) and HOT (the height optimized trie). Their conversion is only: add a cache-line flush and a fence after each store. For CLHT that took 30 changed lines out of a 2.8K-line core.

**Quiz:** Why does libpmemobj store object references as (pool id, offset) instead of virtual addresses?
A. The pool may be mapped at a different virtual address on the next run, so a saved address may be invalid
B. Offsets are smaller, so more fit in a cache line
C. Virtual addresses cannot be written with an 8-byte store
D. The CPU cannot flush cache lines that contain pointers

*Answer:* A. The pool may be mapped at a different virtual address on the next run, so a saved address may be invalid. Mapping addresses are chosen per run. A base-relative offset stays valid wherever the pool lands; pmemobj_direct adds the current base. PMEMoid is actually larger than a raw pointer (16 vs 8 bytes), so size is not the reason.

**Quiz:** You update a 48-byte record that readers find through a pointer. Which sequence is crash-consistent without a log?
A. Overwrite the record in place, then persist it with one pmem_persist call
B. Write a new copy elsewhere, persist it, store the 8-byte pointer to it, persist the pointer, and free the old copy safely afterwards
C. Store the new pointer first so readers move quickly, then write and persist the new copy
D. Overwrite in place using six 8-byte stores, each one followed by CLWB but with no fences

*Answer:* B. Write a new copy elsewhere, persist it, store the 8-byte pointer to it, persist the pointer, and free the old copy safely afterwards. Only the out-of-place copy keeps every crash state old or new. In-place overwrite can tear across 48 bytes. Publishing the pointer first can make it durable before the data. The free must also be crash-safe, or you get a leak or a double free.

## Lesson 5: Transactions: how libpmemobj's undo log survives a crash

Some updates cannot be one pointer swing. Move 30 units from account A (100) to account B (50): two separate fields must change, and the invariant is that A + B = 150 at every crash point.

libpmemobj's answer is a **transaction**: a series of changes that "either all occur, or nothing occurs". If power fails mid-transaction, then on restart "all the changes made as a part of the uncompleted transaction will be rolled back". The mechanism is an **undo log**: before you modify a range, the library copies its old contents into a persistent log.

```
TX_BEGIN(pop) {
    TX_ADD_FIELD(acct, a);   /* snapshot old a into undo log */
    TX_ADD_FIELD(acct, b);   /* snapshot old b */
    D_RW(acct)->a -= 30;     /* now modify in place */
    D_RW(acct)->b += 30;
} TX_ONABORT {
    /* the library has already rolled the changes back */
} TX_END
```
*libpmemobj C macros. TX_ADD_FIELD snapshots one field into the undo log; after that, the code may write the field directly.*

**Animation: Undo log for A = 100, B = 50, move 30**
1. Before the transaction. The log is empty. A crash here recovers the original state.
2. TX_ADD_FIELD(a): the old value 100 is written to the log and persisted before A may change. A crash now finds a valid log and restores A = 100, harmlessly.
3. A = 70 in place. The line may or may not be durable yet. Either way recovery copies 100 back from the log. Sum after recovery: 150.
4. Snapshot B = 50, persisted, then B = 80 in place. A crash anywhere here restores both fields from the log: A = 100, B = 50.
5. Commit, step 1: flush every modified range and fence. Now 70 and 80 are durable, but the log is still valid, so a crash here still rolls back to 100 and 50. Consistent, just not committed.
6. Commit, step 2: the undo log is invalidated and that is persisted. This is the commit point: recovery finds no valid log and keeps A = 70, B = 80. Sum: 150.

**Predict:** Suppose a buggy library wrote A = 70 in place before its snapshot of A was durable, and the crash happened right then with A's line already written back. What does recovery produce?

*Answer:* The log may hold no valid entry for A, so recovery has nothing to restore: A = 70 and B = 50, a sum of 120. Thirty units vanished.

That is why the rule for undo logging is strict: **the log entry must be durable before the in-place write**. Each snapshot costs a flush and a fence before the program may touch the data.

The commit sequence above follows PMDK's code: `pmemobj_tx_commit` first flushes all snapshotted ranges, then drains (fences), then publishes any allocations and frees through a redo log, and finally finishes the undo log. Logs live in per-thread **lanes**: a lane is a fixed slot of log space that a thread holds while its transaction or allocation runs, so concurrent operations never share a log. In PMDK's source a lane is 3072 bytes: a 2048-byte undo log, a 640-byte redo log for transactions, a 192-byte internal redo log for allocator operations, and three 64-byte log headers (2048 + 640 + 192 + 3 x 64 = 3072). Log headers and entries carry checksums, so recovery can tell a complete log from a torn one.

The alternative is a **redo log**: write the *new* values to the log, persist the log and a commit mark, then apply them in place, then clear the log. Count fences under a simple model where each persist barrier is one fence:

- undo, $k$ ranges: for each range, write the old value to the log, flush, fence ($k$ fences, each before its data may change); at commit, flush the modified data and fence (1); invalidate the log, flush, fence (1). Total $k + 2$.
- redo: write all $k$ new values to the log and flush them. With a checksum as the commit mark, as in PMDK, the mark shares their fence (1); apply in place, flush, fence (1); clear the log, flush, fence (1). Total 3, whatever $k$ is. Without a checksum, the mark needs its own fence after the entries, so 4.

The price of redo is that the program's own reads must find new values in the log until they are applied, which adds indirection to every read inside the transaction.

**Animation: Fences per transaction, simplified model**
1. Simplified model counting persist barriers only. Real libraries batch work (PMDK's ulog, its unified log code, for example, checksums whole logs), so treat these as shapes, not measurements.
2. Redo logging's fence count does not grow with k, which is why it wins for transactions that touch many small ranges. Undo logging lets reads go straight to the data and needs no log lookup.

> **warn:** A libpmemobj transaction is about crash atomicity, not isolation. The manual is explicit: "transactions do not provide atomicity with respect to other threads". Changes are visible to other threads immediately, so you still need locks (libpmemobj offers persistent-memory-resident mutexes for this).

**Quiz:** In an undo-log transaction, which ordering is required for correctness?
A. Modify the data in place, then write the undo entry, then fence
B. Make the undo entry durable, then modify the data in place
C. Invalidate the log, then flush the modified data
D. Flush the data only after the log has been invalidated, to save a fence

*Answer:* B. Make the undo entry durable, then modify the data in place. Recovery can only roll back what the log holds. If the data change could become durable first, a crash leaves new data with no old copy. Invalidating the log is the commit point, so it must come after the data is durable.

**Quiz:** A transaction updates 12 small, scattered fields and is on a hot path. Under the course's simple fence model, which logging style and why?
A. Undo: it needs 3 fences regardless of size
B. Redo: about 3 fences instead of 14, at the cost of reads inside the transaction checking the log
C. Neither: 12 fields is small enough to update with 12 independent 8-byte stores safely
D. Undo: its reads go to the log, which is faster

*Answer:* B. Redo: about 3 fences instead of 14, at the cost of reads inside the transaction checking the log. With k = 12, undo costs k + 2 = 14 fences in the model and redo costs 3. Twelve independent 8-byte stores are each atomic but not atomic together, so the transaction could tear. Undo reads go to data in place; redo is the one with log lookups.

> **key:** Undo log: old value durable before new value is written; commit point is invalidating the log. Redo log: new values durable in the log first; commit point is the commit mark. Either way, one durable event decides old versus new: an 8-byte store, or a log whose checksum verifies, as in PMDK's redo log.

## Lesson 6: Durable linearizability and log-free persistent data structures

A persistent set, two threads, one crash. Thread A calls `insert(5)` and it returns. Thread B calls `contains(5)` and gets true. The power fails, the machine reboots, and `contains(5)` now says false. Is that a bug? Obviously yes, but to judge designs you have not seen before you need a rule that says why.

The usual correctness rule for concurrent objects is linearizability: a concurrent history is linearizable if every operation appears to take effect at one instant between its call and its return, in an order that respects real time. Persistent memory adds a crash, after which every thread is gone and only the media remain.

Izraelevitz, Mendes and Scott (DISC 2016) assume a **full-system crash**: all threads and all volatile state are lost together, which is how real machines fail. Their condition, **durable linearizability**, says: remove the crash events from the history, and what remains must be linearizable. In their words, "if a crash happens, all previously completed operations remain completed, with their effects visible". An operation that was still running at the crash may or may not take effect.

That is costly, because every operation must persist before it returns. So they also define **buffered durable linearizability**: after a crash the state must be a consistent cut of the history, a prefix that respects happens-before, but not necessarily up to date. Objects built this way offer an explicit `sync` that guarantees, on return, that everything ordered before it has reached persistent memory, which an application calls before, say, replying over the network.

Concurrency adds a trap that single-threaded code never meets. Thread 1 stores `x = 1` and has not yet flushed it. Thread 2 reads `x = 1` (it is visible in the coherent cache), and based on it writes and persists `y = 1`. Power fails. After reboot `y = 1` is durable but `x` may still be 0: a durable state built on a value that never became durable.

This is a **dirty read** across the visibility/durability gap, and locks alone do not prevent it (the warning at the end of this lesson says why).

**Animation: A dirty read turns into durable inconsistency**
1. Thread 1 stores x = 1. It is visible through the coherent cache but not flushed.
2. Thread 2 reads x = 1 and decides to set y = 1, which depends on it.
3. Thread 2 persists its own write: CLWB and SFENCE on y. y is durable.
4. Power fails before thread 1's flush. The line holding x never reached the media.
5. Fix: the reader persists what it observed before acting on it, flushing and fencing x after the load. This is rule T3 below, and the same step RECIPE adds after loads (lesson 8). The simulator finds 1 bad state without it, 0 with it.

**Predict:** Pending operations may be dropped, so is this history durably linearizable? Thread A's `insert(5)` is still running at the crash. Before the crash, thread B's `contains(5)` returned true. After recovery, 5 is absent.

*Answer:* **No.** Dropping the pending insert is allowed on its own, but B's `contains(5)` completed, and it returned true. With the crash removed, the history needs an order in which `contains(5)` sees an insert that never takes effect, and no legal sequential order does that.

This is exactly the dirty read above. To prevent it, an operation must make sure everything it depends on is persistent before it takes effect. In the paper's words, every operation must ensure "that any predecessor on which it depends has persisted" before it linearizes.

The paper gives an automatic transform for any linearizable, nonblocking, data-race-free object. Its persistence instructions are pwb (write a line back), pfence (order write-backs) and psync (wait for them); on x86, CLWB and SFENCE are the closest equivalents. In brief:

- after every store to shared persistent data, write it back (T1);
- before a releasing store, fence; after it, write it back (T2);
- after an acquiring load, write back the value you loaded, then fence (T3): the reader shares responsibility for what it saw;
- treat a CAS as a load plus a store: fence before, write back and fence after (T4);
- take no persistence action on plain (non-acquiring) loads (T5);
- for full durable linearizability, psync before returning (T6).

With T6 the transformed object is durably linearizable; replacing T6 with a cheaper ordering step through one shared variable (T7 and T8) gives the buffered variant. Either way it needs a **null recovery procedure**: nothing has to be repaired before threads restart.

The transform is correct but expensive for readers: under T3, a search through a lock-free list writes back every link it reads, because any link might be one another thread has not persisted yet.

David, Dragojevic, Guerraoui and Zablotchi (USENIX ATC 2018) remove most of that with **link-and-persist**. When a writer changes a link, it sets a **mark** in the link meaning "this may not be durable yet". Aligned pointers have spare low bits, so the mark costs no space and the pointer plus mark is still one 8-byte store. The writer persists the link, then clears the mark. A reader that depends on a link checks the mark: an unmarked link is already durable, so no flush; a marked one it persists and unmarks itself, helping the slow writer.

**Animation: Link-and-persist: inserting b between a and c**
1. Step 1 (from the paper's Figure 1): create b, pointing at c, and make sure the links next to the predecessor a are durable. b is invisible, so a crash here simply loses the insert.
2. Step 2: one CAS swings a.next to b with the mark bit set. Other threads can now see b, but the mark says the link may still be only in the cache.
3. A reader that wants to rely on a.next finds the mark. Instead of trusting it, the reader writes the line back and fences, then clears the mark: it helps rather than waits.
4. Step 3: the writer (or the helper) has persisted a.next. A crash from now on keeps b in the list, so the insert may return.
5. Step 4: clear the mark. Later readers see an unmarked link and skip the flush. Clearing needs no flush of its own: if the cleared mark is lost, a reader just flushes an already durable line once more.

**Animation: Write-backs for one search that reads 8 links (simple count)**
1. Counting rule applications, not measurements: under T3 every acquiring load of a link is followed by a write-back and a fence, so 8 links cost 8 of each, even in a quiet list where all links are durable.
2. With link-and-persist, a search pays only for links a writer has not finished persisting. In a quiet list that is zero; with one insert in flight, it is one. The paper's link cache goes further by batching writers' flushes.

> **warn:** Two things that sound alike are not. A libpmemobj transaction (lesson 5) gives **crash atomicity**: after a crash, all of its changes or none. It gives no isolation, since other threads see its changes at once. Durable linearizability is about concurrent histories and needs both halves: locks or a lock-free algorithm for isolation, and persistence rules so nothing another thread saw is lost. In particular, releasing a lock makes data visible, not durable: persist before you unlock.

**Quiz:** A lock-free set's `contains()` reads `pred->next`, finds the key and returns true. Which change makes the result safe to report under durable linearizability, at the lowest cost?
A. Fence once at the start of contains(), so all earlier writes are ordered
B. Nothing: contains() writes nothing, so it cannot break persistence
C. Before returning, make sure the links it relied on are durable: under link-and-persist, flush only if the link it found is marked
D. Flush every link of the list before each contains()

*Answer:* C. Before returning, make sure the links it relied on are durable: under link-and-persist, flush only if the link it found is marked. A read-only operation can still return a value that a crash later takes away, as in the dirty read. It must persist what it depends on. Link-and-persist makes that a check of one bit, flushing only links still marked. Flushing the whole list is correct but wasteful, and a fence alone flushes nothing.

**Quiz:** A buffered durably linearizable queue acknowledges `enqueue(7)`, and power fails before anyone calls `sync()`. After recovery 7 is missing, but every element enqueued before it is present. Is that allowed?
A. Yes: buffered durable linearizability allows losing a suffix of completed operations, as long as the state is a consistent cut; only sync() promises durability
B. No: completed operations must always survive
C. Yes, but only if 7 was the only element in the queue
D. No: elements before 7 would have to be lost too

*Answer:* A. Yes: buffered durable linearizability allows losing a suffix of completed operations, as long as the state is a consistent cut; only sync() promises durability. That is the relaxation: the post-crash state must respect happens-before (a consistent prefix), but recently completed operations may be lost. Plain durable linearizability forbids it. Losing elements before 7 while keeping later ones would break the consistent cut.

> **key:** Durable linearizability: everything that completed before a crash survives, and nothing that survives depends on something that did not. The practical rules: persist your own writes before returning, and persist what you read before you act on it. Link-and-persist makes the second rule nearly free for readers.

## Lesson 7: Persistent B+trees: unsorted leaves, bitmaps and FAST&FAIR

Insert 15 into a sorted leaf holding 10, 20, ..., 80 and a count of 8. A DRAM B+tree shifts 20 through 80 one slot right, writes 15 into the gap and sets the count to 9: eight stores, nothing to think about.

On persistent memory each of those stores lands in a line the hardware may write back at any moment. Chen and Jin (VLDB 2015) describe the result: a crash in the middle of the shift can leave a key twice, or lose one, depending on which lines happened to reach the media. The simulator from lesson 3 agrees: with one fence at the end, 21 of 24 reachable states are broken.

**Animation: In-place shift: what a crash can leave on the media**
1. Slot 0 holds the count; slots 1 to 7 share line 0 with it and slots 8 and 9 are in line 1 (8-byte keys, simplified). Start: cache and media agree.
2. Shift 80 then 70 right. Both stores hit line 1. If line 1 is evicted now, the media say n = 8 with keys 10 to 70, then 70 again: 80 is gone and 70 appears twice.
3. The shift finishes and 15 goes into slot 2. The media can hold any prefix of each line, so mixes like 10, 20, 20, 30 are reachable too. The simulator found 22 states, 19 of them wrong, even with a fence before the count update.
4. Flush both lines and fence: every key is durable, but the count still says 8, so a crash now shows 10, 15, ..., 70 and loses 80. No placement of fences fixes this: the reader trusts the count while the keys move under it.
5. Only after n = 9 is persisted are the media right. A correct design must make every intermediate state readable, or make the change invisible until one 8-byte commit.

The shift is also expensive. With 16-byte entries (8-byte key, 8-byte pointer), four fit in a 64-byte line, so a 64-entry leaf spans 16 lines. An insert at position p rewrites every entry from p to the end, and every dirtied line must be flushed. Averaged over all insert positions (computed by a short script, plus 1 line for the count):

- leaf with 32 entries: 6.36 lines flushed on average, 10 at worst;
- leaf with 63 entries: 9.5 on average, 17 at worst.

An unsorted leaf writes the new entry into a free slot and changes one 8-byte word: 2 lines, whatever the leaf holds. That difference is why several early persistent B+trees gave up sorted leaves.

**Animation: Lines flushed per leaf insert (computed, 16-byte entries)**
1. Sorted leaves pay for the shift: on average half the entries move, and each dirtied line is a flush. The worst case is an insert at the front of a full leaf.
2. The unsorted leaf flushes the new entry and the bitmap: 2 lines and 2 fences, which is the cost Chen and Jin report for a bitmap-only leaf insert. The price moves to search, which can no longer binary-search the leaf.

**wB+tree** (write-atomic B+tree, Chen and Jin, VLDB 2015) makes every in-node insert or delete commit with one 8-byte store. A leaf keeps its entries unsorted with holes, plus a **bitmap** with one bit per slot saying which entries are valid. To insert, write the entry into a slot whose bit is 0, flush and fence, then set the bit with one 8-byte store and persist it. A crash before the bitmap store leaves the original node intact, because only an unused slot was touched; after it, the insert is complete. Deleting is a single bitmap store.

Unsorted entries make search a scan, so wB+tree adds a small **slot array**, 1-byte indexes that record the sorted order. The bitmap's lowest bit says whether the slot array is valid; an insert clears it first, and after a crash an invalid slot array is rebuilt from the bitmap. An 8-byte bitmap covers up to 63 entries. Splits change several nodes at once, so they still use a redo log.

**Animation: Bitmap-only leaf: write a free slot, then flip one bit**
1. Eight valid entries, unsorted; slot 8 is free and holds junk from an old delete. Readers ignore any slot whose bit is 0.
2. Write 15 into slot 8. Its bit is still 0, so whether or not the line reaches the media, no reader and no recovery ever looks at it.
3. Flush the slot and fence: 15 is durable but invisible. Skipping this fence is the one bug the simulator finds here (1 bad state): the bit could reach the media before the key.
4. Commit: one aligned 8-byte store sets bit 8, then flush and fence. Before it persists, recovery sees the old 8 keys; after, 9. Both are consistent, so no log is needed.

**NV-Tree** (Yang et al., FAST 2015) takes a different cut. It splits the tree into leaves, which it treats as critical data, and internal nodes, which it treats as reconstructable: only leaves are kept consistent, and internal nodes are rebuilt from the leaves during recovery. Leaves are unsorted and append-only. An insert appends an entry, then increments the leaf's element count as the atomic commit; a delete appends a copy of the key with a NEGATIVE flag. Internal nodes sit in one preallocated array located by arithmetic instead of pointers. The costs are a rebuild of the internal nodes after a restart and a scan of every leaf visited.

**FAST&FAIR** (Hwang et al., FAST 2018) keeps leaves sorted, so search stays cheap, and makes the shift itself safe. Its insight: make every intermediate state readable. Entries are stored as key and pointer pairs, and a B+tree never holds the same pointer twice in a row. So a reader that finds two equal adjacent pointers ignores the key between them.

**FAST** (failure-atomic shift) shifts from the right with 8-byte stores, pointer before key, and flushes each line as the shift crosses into the next one. x86 keeps stores in order, so no fences are needed inside a line, if a line's stores also persist in order (lesson 3's whole-line model, not the 8-byte guarantee). Arm reorders stores, so for keys wider than 8 bytes the paper adds a fence per shift. The final pointer store acts as the commit. **FAIR** (failure-atomic in-place rebalance) splits a node without a log: copy half the entries into a new sibling, persist it, link it through a sibling pointer, then cut the old node. Readers tolerate the duplicate entries in between because a right sibling always holds larger keys.

**Animation: FAST inserting (25, Ptr): every 8-byte store leaves a readable node**
1. From the paper's Figure 1, simplified: keys 10 to 40 with child pointers P1 to P5, and null marking the end. Goal: insert 25 between 20 and 30.
2. Move the null sentinel two cells right, then copy P5 next to it. The cell between the two equal P5s is ignored by readers, so the node still reads 10, 20, 30, 40.
3. Copy 40 right. It sits between the two P5s, so it is still ignored: a crash here is harmless.
4. Overwrite P5 with P4, one 8-byte store. Now the old 40 sits between two P4s and is ignored, and the copied 40 is valid. The pointer store moved the key atomically.
5. Same two steps for 30: copy 30 over the ignored 40, then overwrite P4 with P3. The old 30 is now the ignored cell, between two P3s.
6. Write 25 into the ignored cell. It is between two P3s, so it is invisible even if half-written keys were possible.
7. Commit: overwrite the right-hand P3 with Ptr. Now 25 is valid, and the node reads 10, 20, 25, 30, 40. Each line is flushed as the shift leaves it, so a crash anywhere shows the old or the new node.

Hand-made designs like these are hard to get right. RECIPE's authors (lesson 8) tested FAST&FAIR and found a design bug and an implementation bug. When two threads insert into the same internal node and one splits it, the other can insert its key into the wrong node, where readers never find it (the standard fix is a high-key field per node). And two consecutive crashes during a split and a merge lost keys in the right node. They also saw that repeated crashes mid-split, though recovered correctly, can degrade the tree into a linked list.

The trade-offs in one list:

- **Sorted, in place, with a log**: binary search, but many flushes and a log per insert.
- **wB+tree**: 2 flushes and 2 fences for a bitmap-only leaf insert; with the slot array that keeps binary search, about 3 flushes and 3 fences.
- **NV-Tree**: cheapest leaf writes; leaf scans, and internal nodes rebuilt after restart.
- **FAST&FAIR**: sorted leaves and lock-free readers; flushes grow with the shift, and correctness rests on subtle reader rules.

**Quiz:** After a restart, which design must rebuild part of its index before it can answer queries at full speed?
A. wB+tree, because its bitmaps must be recomputed
B. FAST&FAIR, because duplicate keys must be removed
C. None of them: all three commit with 8-byte stores
D. NV-Tree, because its internal nodes are reconstructable data rebuilt from the leaves

*Answer:* D. NV-Tree, because its internal nodes are reconstructable data rebuilt from the leaves. NV-Tree keeps only leaves consistent and rebuilds internal nodes during recovery. wB+tree's bitmaps are always valid (only an invalid slot array is rebuilt, per node, when found). FAST&FAIR readers tolerate transient duplicates, so no rebuild is needed.

**Quiz:** A persistent hash bucket borrows the wB+tree leaf design: eight 16-byte slots in one cache line and an 8-byte validity bitmap in another. Which insert sequence is crash-consistent without a log?
A. Set the slot's bit first, so readers find the slot quickly, then write the slot, flush both lines and fence once
B. Write the slot, flush it and fence; then set the bit with one 8-byte store, flush it and fence
C. Write the slot and set the bit, then flush both lines and fence once, which saves a fence per insert
D. Write the slot and the bit with non-temporal stores, which leave nothing to flush, then fence once

*Answer:* B. Write the slot, flush it and fence; then set the bit with one 8-byte store, flush it and fence. Same rule as the wB+tree leaf: the slot must be durable before the bit that makes it valid, so it gets its own flush and fence, and then the 8-byte bitmap store commits: 2 flushes and 2 fences. With one fence for both stores, flushed or non-temporal, the bit can reach the media before the slot. Setting the bit first exposes a junk slot to readers and to recovery.

> **key:** On persistent memory a B+tree insert is designed around one question: which single 8-byte store makes the change visible? Unsorted leaves with a bitmap make it the bitmap word; FAST makes it the last pointer of the shift. Everything before that store must be invisible or tolerable to readers, and durable before it.

## Lesson 8: RECIPE: converting concurrent DRAM indexes into PM indexes

Lessons 6 and 7 designed persistent structures by hand, and RECIPE found bugs in one of them. Its authors ask a different question: decades of work produced concurrent DRAM indexes whose readers already cope with half-finished writers. Can those be made persistent with small, mechanical changes?

Take a hash table whose insert, done under the bucket's lock, is one atomic store of a bucket pointer. A thread that stops right before the store leaves the table as it was; one that stops right after leaves the insert done. A crash looks the same as a thread that stopped (RECIPE assumes every lock is reset on restart, so a crash leaves none held), so the table is already crash-consistent if every store is flushed and fenced in order. Without the lock, a writer could build on another writer's unflushed store, so loads need flushes too: lesson 6's dirty read.

**RECIPE** (Lee et al., SOSP 2019) turns that observation into three conditions, each with its own conversion action (Condition #1 first appeared in lesson 4):

1. **Updates via a single atomic store** (CLHT, HOT): add flush and fence after each store.
2. **Writers fix inconsistencies**, using helper mechanisms that complete another thread's half-done operation (BwTree, a lock-free B+ tree from Microsoft Research): add flushes and fences after stores and after loads.
3. **Writers do not fix inconsistencies** but can detect them (ART, the adaptive radix tree, and Masstree, a trie of B+ trees): add a helper mechanism, which turns the index into a Condition #2 index, then add flushes and fences.

**Animation: RECIPE: lines changed to convert each DRAM index**
1. Lines modified per index, from RECIPE's Table 1. Condition #1 indexes needed the fewest changes.
2. As a share of each core codebase (tests and helper libraries excluded): RECIPE's Table 1 reports 1%, 2%, 1.6%, 3.4% and 9%. Masstree, which combines tries and B+ trees, was by far the most complicated to convert.

The paper reports that the converted indexes beat hand-crafted PM indexes by up to 5.2x in multi-threaded workloads, and that P-CLHT (their converted, persistent CLHT) ran YCSB (the Yahoo Cloud Serving Benchmark, standard key-value workloads mixing reads, inserts and updates) up to 2.4x faster than CCEH (cacheline-conscious extendible hashing), a hand-built persistent hash table. While testing, the authors also found two crash bugs in CCEH's directory doubling, which lesson 9 explains and traces. Hand-rolled persistence code is easy to get wrong, which is the case for principled conversions and for tools that enumerate crash states (lesson 3).

Condition #3 is the hard case, and ART shows what "add a helper mechanism" means. ART compresses a chain of single-child nodes by storing their shared key bytes, the **prefix**, in a node's 8-byte header, together with its length. Each node also has a **level** field, the full prefix length up to this node, which never changes after creation. When an insert splits a compressed path, it does two ordered steps: install a new node that points to the key, then update the old node's header to the shorter, correct prefix.

DRAM readers already tolerate the state between the steps. A reader compares level with its own depth plus the stored prefix length; on a mismatch it skips the stale prefix bytes and checks the full key at the leaf. DRAM writers also detect the mismatch but do not fix it: in DRAM, the writer that caused it finishes moments later. After a crash, nobody ever will.

**Animation: P-ART's helper: tell a crash from a busy writer, then finish the job**
1. Simplified from RECIPE's description of P-ART, not ART's source. The write path descends one level and reads the next node's header.
2. Consistent case: level 5 equals depth 3 plus prefix length 2. The helper is skipped and the insert continues as in DRAM.
3. Now a crash hit between the split's two steps on another node: its header still has the old prefix length 4, but its level is 5. 3 + 4 is not 5, so the writer has found an inconsistency.
4. Is a writer in the middle of this split right now? Try the node's lock. RECIPE uses exactly this test: if the lock is free, no write is in progress, so the state must be left over from a crash (locks are reset on restart).
5. The helper finishes step 2: compute the correct prefix for this depth and persist the header with one 8-byte store. It reuses the write path's own code, which is why RECIPE calls the change small.
6. If the lock is held, a live writer is mid-split and will finish it, so this thread restarts. With the helper, ART becomes a Condition #2 index; flushes and fences after stores complete the conversion, 52 lines in a 1.5K-line core.

**Quiz:** A lock-free DRAM B+ tree's writers complete any half-finished split they encounter before doing their own work. Which RECIPE condition fits, and what does conversion need?
A. Condition #1: flush and fence after each store only
B. Condition #3: add a helper mechanism, then flushes and fences
C. Condition #2: add flushes and fences after stores, and after loads so observed state is persisted first
D. It cannot be converted, because lock-free indexes never satisfy RECIPE's conditions

*Answer:* C. Condition #2: add flushes and fences after stores, and after loads so observed state is persisted first. Writers that fix inconsistencies they find are Condition #2, like BwTree. The helper already exists, so recovery after a crash is just another writer finishing the job; conversion adds flushes and fences after stores and loads.

**Quiz:** A converted index's writer finds a node whose header disagrees with its level field. Why does P-ART try the node's lock before repairing it?
A. To block readers while the header is rewritten
B. Because flushing a header requires holding its lock on x86
C. To decide whether the inconsistency belongs to a live writer that will finish it, or to a crash that nobody will finish
D. To force all other threads to restart from the root

*Answer:* C. To decide whether the inconsistency belongs to a live writer that will finish it, or to a crash that nobody will finish. Readers never take the lock; they already tolerate the state. Locks are reset on restart, so a free lock means no writer is active on that node, and the half-done split must be a crash leftover and the helper completes it. A held lock means a writer is mid-split, so the thread retries instead of racing it.

> **key:** RECIPE's test for a DRAM index: can readers tolerate a half-finished write, and can some writer finish it? If both, a crash is just a writer that stopped, and the conversion is flushes and fences after stores (and after loads, for Condition #2 and for Condition #1 indexes whose writers do not lock). If writers only tolerate, add a helper that uses the lock to tell a crash from a live writer.

## Lesson 9: Persistent hashing on real Optane: level hashing, CCEH and Dash

A hash table looks easy to make persistent: put a key in a slot, then mark the slot valid. Lesson 3's simulator already showed that insert works with one fence in the right place. The hard parts are elsewhere: growing the table without rewriting all of it, keeping its metadata consistent, and not wasting the memory's limited bandwidth on reads.

Three designs show how the answers changed as real hardware arrived. First, what the hardware turned out to be.

Persistent hash tables were redesigned more than once because real hardware overturned assumptions made in emulation, where researchers had imitated persistent memory with DRAM plus added delays. Yang et al. (FAST 2020) measured Optane DC PMem directly:

- Read latency was 2x to 3x DRAM's, and much more sensitive to access pattern (random versus sequential gap: 20% for DRAM, 80% for Optane).
- Writes complete once they reach ADR at the memory controller, so store plus CLWB plus fence latency was close to DRAM's.
- The media works in 256-byte units, which the paper calls an **XPLine**. Smaller writes become internal read-modify-write cycles: the module reads the whole 256-byte line, merges in the new bytes, and writes all 256 back.

**Animation: Idle latency, DRAM versus Optane (Yang et al., Fig. 2)**
1. Idle latency means one access at a time with no other load. DRAM on the same machine. Write latency is measured to the point where the fence completes, i.e. when data reaches the memory controller.
2. Optane: reads are 2.09x (sequential) and 3.02x (random) slower than DRAM, but writes are within 10%, because they are durable on reaching the ADR domain, not the media.

An earlier report from UC San Diego (Izraelevitz et al., 2019) on the same hardware gives close numbers and adds bandwidth. Random loads took 305 ns against 81 ns for DRAM (a lower DRAM figure than the 101 ns in the bars), sequential loads 169 ns, and a store plus flush plus fence 94 ns against 86 ns. Six Optane DIMMs (dual inline memory modules, the sticks in memory slots; each Optane module was one) peaked at 39.4 GB/s for sequential reads, while writes saturated at 13.9 GB/s with just four threads; a single DIMM topped out at 6.6 GB/s read and 2.3 GB/s write. They also found 256 B to be the smallest efficient access size.

So reads are the expensive operation, and wasted bytes are expensive too. That reverses the instinct of earlier designs, which mostly counted writes.

The 256-byte XPLine explains the paper's first guideline, "avoid random accesses smaller than 256 B". Its metric is the **effective write ratio** (EWR): bytes issued by the memory controller divided by bytes written to the media. One thread doing random 64-byte non-temporal stores measured an EWR of 0.25, i.e. 4x write amplification (exactly 256 / 64), while random 256-byte stores measured 0.98. The other guidelines: use non-temporal stores for large transfers, limit concurrent threads per DIMM, and avoid remote NUMA (non-uniform memory access) accesses, to memory attached to the other processor socket.

**Level hashing** (Zuo et al., OSDI 2018) was designed before those measurements and focuses on writes. Its table has two levels: a top level of N addressable buckets and a bottom level of N/2 standby buckets, each shared by two top buckets. Every key has two hash locations, so a lookup probes at most 4 buckets. An insert moves at most one existing item; the paper measured that only 1.2% of inserts needed even that.

Each slot has a 1-bit **token** in the bucket header. Insert writes the item into an empty slot, then sets its token with an atomic write, ordered by a fence, so no log is needed. To resize, it allocates a new top level of 2N buckets, the old top becomes the bottom, and only the old bottom level is rehashed. With N = 4 that is 2 of 6 buckets, the paper's 1/3, and the table doubles from 6 to 12 buckets.

**Animation: Level hashing: rehashing one item with two tokens**
1. During a resize, an item in the interim level (the old bottom) moves to the new top two levels. Its old slot is valid; the target slot is empty.
2. Copy the item into the new slot. Its token is still 0, so a crash here leaves the table as it was: the copy is invisible.
3. Fence, then set the new token to 1. A crash now leaves the item in both places. The paper accepts this: only the first item of the rehash can be duplicated, so recovery checks just that one key and deletes the extra copy.
4. Fence, then clear the old token. The move is complete with three ordered writes and no log, because a slot whose token is 0 is free whatever bytes it holds.

**CCEH** (Nam et al., FAST 2019) makes extendible hashing cache-line aware. Extendible hashing finds a bucket through a **directory** indexed by the top G bits of the hash, the global depth. CCEH adds a middle level: the directory points to **segments**, groups of cache-line-sized buckets, so the directory stays small. A full segment splits; if its local depth, the number of hash bits that select it, already equals G, the directory must double first.

RECIPE (lesson 8) found that doubling updates three pieces of metadata that must change together: the pointer to the directory, the directory's width, and the global depth. If a crash comes before the global depth is updated, inserts loop forever; if it comes after the pointer swap, recovery loops forever. Both bugs were acknowledged by CCEH's authors. It is the lesson-4 rule broken: three words published with three stores instead of one.

**Animation: Directory doubling: three metadata words, simulated**
1. Before doubling: the directory pointer, its capacity and the global depth agree (4 = 2 to the 2nd). In the simulator, the pointer is in one line and the other two words in another.
2. The new 8-entry directory D8 is built and persisted, then the pointer is swung. A crash that persists only the pointer leaves capacity 4 and depth 2 with an 8-entry directory: one of the 4 bad states.
3. Capacity is written but the depth is not yet durable: capacity 8 with G = 2 is another bad state, the kind that sent CCEH inserts into an endless loop.
4. The simulator counts 7 reachable states, 4 bad, with whole-line write-back (6 of 9 if only words are atomic). The hazard is not a missing flush: every word is persisted. It is that three words must change as one.
5. One fix in the spirit of lesson 4 (not CCEH's own patch): store capacity and depth inside the new directory, persist it, and publish it with one 8-byte pointer store. The simulator then finds 4 states, 0 bad.

**Dash** (Lu et al., VLDB 2020) was designed on real Optane and attacks reads. Its buckets are 256 bytes, the XPLine size: 32 bytes of metadata and 14 slots of 16 bytes. The metadata holds 18 one-byte **fingerprints**, hashes of the stored keys (14 for the slots and 4 for keys that overflowed into a stash bucket). A lookup compares fingerprints first and reads a slot only on a match, so a lookup for a missing key usually touches only metadata.

Inserts use **balanced insert** (place the key in the less full of buckets b and b+1), then displacement, then a small stash, which delays segment splits. For concurrency Dash uses an **optimistic version lock**: a reader snapshots the lock word, reads without locking, then checks the version did not change, so a read writes nothing. A reader-writer lock would write the lock word twice per bucket on every lookup, and on PM those are media writes. Recovery is constant work (a clean marker and a version number), measured at 57 ms; segments are repaired lazily on first access.

**Animation: Cache lines read for one negative lookup in Dash (computed)**
1. Without fingerprints, proving a key absent means reading both candidate buckets whole: 2 x 256 B = 8 lines of 64 B.
2. With fingerprints, read each bucket's first line (its metadata), plus a slot only on a 1-in-256 false match: 28 slots / 256 = 0.11 extra lines expected. Simplified: ignores the stash, which is probed only after overflow.

**Quiz:** A PM hash table does random 64-byte updates to buckets spread over a huge table, and write bandwidth is far below the DIMM's rating. Based on Yang et al., what is the most likely cause and remedy?
A. Too few threads; add more writer threads per DIMM
B. 64-byte writes cause read-modify-write of 256-byte XPLines (EWR near 0.25); group updates so each touches whole 256-byte units
C. CLWB is slower than CLFLUSH for small writes; switch to CLFLUSH
D. eADR is disabled; enabling it removes write amplification

*Answer:* B. 64-byte writes cause read-modify-write of 256-byte XPLines (EWR near 0.25); group updates so each touches whole 256-byte units. The media writes 256-byte XPLines, so scattered 64-byte writes amplify about 4x. Adding threads per DIMM is the opposite of the paper's advice. eADR changes what must be flushed, not the media's internal write size.

**Quiz:** Why do Dash's fingerprints pay off more on Optane than the same trick would on DRAM?
A. Reads are the scarce resource on Optane: 2 to 3 times DRAM's latency and much lower bandwidth per DIMM, so each slot read avoided saves more
B. Fingerprints make writes failure-atomic, which DRAM does not need
C. Optane cannot compare 8-byte keys in hardware
D. Fingerprints reduce the number of fences per insert

*Answer:* A. Reads are the scarce resource on Optane: 2 to 3 times DRAM's latency and much lower bandwidth per DIMM, so each slot read avoided saves more. Fingerprints save reads, and Optane reads are slow (305 ns for a random read versus 101 ns for DRAM in Yang et al.'s Figure 2) with low bandwidth (6.6 GB/s per DIMM). On DRAM the saved reads are cheap, so the benefit shrinks. They do nothing for write atomicity or fences.

**Quiz:** Which change fixes the CCEH-style doubling hazard without a log?
A. Flush each of the three metadata words immediately after writing it
B. Write the global depth first, then the capacity, then the pointer
C. Use a non-temporal store for each word
D. Keep capacity and depth inside the new directory object, persist it, then publish it with one aligned 8-byte pointer store

*Answer:* D. Keep capacity and depth inside the new directory object, persist it, then publish it with one aligned 8-byte pointer store. Any order of three separate stores leaves mixed states, because each word persists independently; flushing each one shortens the window but does not close it. Moving the related fields behind one pointer makes the pointer store the single commit, which the simulator confirms with 0 bad states.

> **tip:** Status check: Intel announced the wind-down of its Optane business in 2022 and stopped new PMDK feature work; PMDK's repository has since moved to daos-stack/pmdk. Intel's support page for discontinued Optane products lists the Persistent Memory 100 Series end of life as June 29, 2023 and the 200 Series as June 26, 2024. The ideas outlive the product: persistence domains, flush and fence ordering, 8-byte publishes and logs apply to any byte-addressable durable memory, CXL included.

> **key:** Design for the hardware you measure. On Optane, avoid small random accesses, make reads cheap (fingerprints, lookups that write nothing) and make every structural change commit with one 8-byte store. Level hashing, CCEH and Dash differ mostly in which of these they got right.

## Sources

- [RECIPE: Converting Concurrent DRAM Indexes to Persistent-Memory Indexes (Lee et al., SOSP 2019)](https://arxiv.org/abs/1909.13670)
- [An Empirical Guide to the Behavior and Use of Scalable Persistent Memory (Yang et al., FAST 2020)](https://arxiv.org/abs/1908.03583)
- [PMDK man page: pmem_flush, pmem_drain, pmem_persist](https://pmem.io/pmdk/manpages/linux/master/libpmem/pmem_flush.3/)
- [PMDK man page: libpmem2 (granularity, persistence domains)](https://pmem.io/pmdk/manpages/linux/master/libpmem2/libpmem2.7/)
- [PMDK man page: pmemobj_tx_begin (transaction semantics)](https://pmem.io/pmdk/manpages/linux/master/libpmemobj/pmemobj_tx_begin.3/)
- [PMDK man page: pmemobj_alloc (fail-safe atomic allocation)](https://pmem.io/pmdk/manpages/linux/master/libpmemobj/pmemobj_alloc.3/)
- [PMDK source code (now at daos-stack/pmdk)](https://github.com/daos-stack/pmdk)
- [x86 reference: CLWB (from the Intel SDM)](https://www.felixcloutier.com/x86/clwb)
- [Linux kernel docs: Direct Access for files (DAX)](https://docs.kernel.org/filesystems/dax.html)
- [pmem.io: Update on PMDK and our long-term support strategy (2022)](https://pmem.io/blog/2022/11/update-on-pmdk-and-our-long-term-support-strategy/)
- [Linearizability of Persistent Memory Objects Under a Full-System-Crash Failure Model (Izraelevitz, Mendes and Scott, DISC 2016)](https://www.cs.rochester.edu/u/scott/papers/2016_DISC_persistence.pdf)
- [Log-Free Concurrent Data Structures (David et al., USENIX ATC 2018)](https://www.usenix.org/conference/atc18/presentation/david)
- [Persistent B+-Trees in Non-Volatile Main Memory (Chen and Jin, VLDB 2015)](https://www.vldb.org/pvldb/vol8/p786-chen.pdf)
- [NV-Tree: Reducing Consistency Cost for NVM-based Single Level Systems (Yang et al., FAST 2015)](https://www.usenix.org/conference/fast15/technical-sessions/presentation/yang)
- [Endurable Transient Inconsistency in Byte-Addressable Persistent B+-Tree (Hwang et al., FAST 2018)](https://www.usenix.org/conference/fast18/presentation/hwang)
- [Write-Optimized and High-Performance Hashing Index Scheme for Persistent Memory (level hashing, Zuo et al., OSDI 2018)](https://www.usenix.org/conference/osdi18/presentation/zuo)
- [Write-Optimized Dynamic Hashing for Persistent Memory (CCEH, Nam et al., FAST 2019)](https://www.usenix.org/conference/fast19/presentation/nam)
- [Dash: Scalable Hashing on Persistent Memory (Lu et al., VLDB 2020)](https://arxiv.org/abs/2003.07302)
- [Basic Performance Measurements of the Intel Optane DC Persistent Memory Module (Izraelevitz et al., 2019)](https://arxiv.org/abs/1903.05714)
- [PMDK man page: pmreorder](https://pmem.io/pmdk/manpages/linux/master/pmreorder/pmreorder.1/)
- [pmemcheck manual (pmem/valgrind)](https://github.com/pmem/valgrind/blob/master/pmemcheck/docs/pmc-manual.xml)
- [pmem.io docs: Using the memmap kernel option](https://docs.pmem.io/persistent-memory/getting-started-guide/creating-development-environments/linux-environments/linux-memmap)
- [Arm system register reference: DC CVAP (mirror of Arm XML)](https://df.lth.se/~getz/ARM/SysReg/AArch64-dc-cvap.html)
- [Linux arm64 cache maintenance (dcache_clean_pop with DC CVAP)](https://github.com/torvalds/linux/blob/master/arch/arm64/mm/cache.S)
