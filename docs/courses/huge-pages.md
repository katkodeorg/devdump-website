# Huge pages: 2 MiB and 1 GiB mappings, hugetlbfs and THP

How one page-table entry maps 2 MiB or 1 GiB, what that buys on a real multi-level TLB, and how Linux supplies huge pages to heaps, shared memory and code through hugetlbfs or THP.

Performance · Core · 7 lessons · about 97 minutes · https://devdump.katkode.com/courses/huge-pages

Why it matters: Huge pages are a fix for TLB pressure in virtual memory.

Prerequisites: [Stack vs heap, virtual memory, paging and TLB](https://devdump.katkode.com/courses/stack-heap-virtual-memory.md)

## What you will learn

- Compute page counts, page-table size and page-walk loads for 4 KiB, 2 MiB and 1 GiB pages
- Compute TLB reach per level and page size from a CPU's TLB table, and measure walk cost as a share of cycles
- Explain why huge pages need aligned virtual addresses and physically contiguous, compactable memory
- Predict HugePages_Free and HugePages_Rsvd as a program maps and touches hugetlb memory
- Explain how THP faults, defrag modes and khugepaged collapse work, and how max_ptes_none causes bloat
- Pick the switch and the counter for huge pages in shared memory, tmpfs, program text and hugetlb mappings
- Choose hugetlbfs, THP madvise or THP off for a workload and verify the result from /proc counters

## Lesson 1: What 4 KiB pages cost a 16 GiB working set

The prerequisite course left you with one rule: TLB reach is entries times page size, and huge pages raise it 512 times. This course opens up that sentence, including the 512: lesson 2 shows that real TLBs hold fewer large-page entries at some levels, so the gain there is smaller. What exactly is a huge page in the page table, where does Linux get the physically contiguous memory for one, and why does the automatic version sometimes make servers slower?

Start with a concrete workload: a 16 GiB hash table probed at random. With 4 KiB pages it spans 4,194,304 pages, and each one needs its own translation. With 2 MiB pages it spans 8,192; with 1 GiB pages, just 16. Using the prerequisite's model TLB of 1,024 entries, any of which can hold a translation of any page size (real TLBs cannot, lesson 2), 4 KiB pages cover about 0.024% of the table at once, 2 MiB pages cover 12.5%, and 1 GiB pages cover all of it.

$$
N_{\text{pages}} = \frac{W}{P}:\quad \frac{16\,\text{GiB}}{4\,\text{KiB}} = 4{,}194{,}304,\quad \frac{16\,\text{GiB}}{2\,\text{MiB}} = 8{,}192,\quad \frac{16\,\text{GiB}}{1\,\text{GiB}} = 16
$$
*Translations needed to map a working set W with page size P.*

**Predict:** Page tables live in memory too. Roughly how much memory do the page tables need to map this 16 GiB table with 4 KiB pages, and with 2 MiB pages?

*Answer:* Each 4 KiB last-level table holds 512 page table entries (PTEs) and so maps 2 MiB. One level up, a page middle directory (PMD) table points to 512 of them and maps 1 GiB; a page upper directory (PUD) table maps 512 GiB. 16 GiB needs 8,192 of them, which is 32 MiB, plus 16 PMD tables and one PUD table: **32,836 KiB** in total. With 2 MiB pages the PMD entries point straight at data, so only the 16 PMD tables and the PUD table remain: **68 KiB**. With 1 GiB pages one PUD table does it: **4 KiB**. (Assumes a 1 GiB-aligned region and ignores the shared top-level table.) PostgreSQL's docs cite exactly this: huge pages mean smaller page tables and less CPU time on memory management.

Huge pages also make each TLB miss cheaper. On x86-64 the walk normally reads four entries: PGD (the page global directory, the top level), PUD, PMD, PTE, or five with 5-level paging, which adds a level on top for a larger address space. A 2 MiB page is mapped by a PMD entry with the **PS** (page size) bit set, bit 7, which Linux calls `_PAGE_BIT_PSE` (PSE stands for page size extension, the x86 feature that first added large pages). That bit says "this entry maps memory, not another table", so the walk stops after three loads. A 1 GiB page is a PUD entry with PS set: two loads. The kernel's memory concepts doc puts it as mapping 2M and 1G pages with entries in the second and third level page tables.

Virtual machines multiply the cost. Inside a virtual machine, the guest operating system manages what it believes is physical memory, while the host (the hypervisor) decides where that memory really sits in RAM. With nested paging, the hardware support that translates through both sets of tables, the guest's page tables hold *guest-physical* addresses, and each of those must itself be translated through the host's page tables. A guest walk with $g$ levels touches $g$ table entries plus the final data address, $g+1$ guest-physical addresses, and each costs a host walk of $h$ loads before it can be read. Adding it up: $g+1$ host walks of $h$ loads is $(g+1)h$, plus the $g$ guest entries themselves, and $(g+1)h + g$ rearranges to $(g+1)(h+1) - 1$. The kernel's THP doc notes that a TLB miss "will run faster", especially with virtualization using nested pagetables but almost always also on bare metal, meaning a machine running directly on the hardware with no hypervisor.

$$
\text{loads per miss} = (g+1)(h+1) - 1:\qquad (4{+}1)(4{+}1){-}1 = 24,\quad (3{+}1)(3{+}1){-}1 = 15,\quad (2{+}1)(2{+}1){-}1 = 8
$$
*Counting dependent loads for a two-dimensional walk with empty caches: g guest levels and h host levels (4 for 4 KiB pages, 3 for 2 MiB, 2 for 1 GiB). The count is g plus 1, times h plus 1, minus 1: 24 with small pages on both sides, 15 with 2 MiB pages, 8 with 1 GiB pages.*

**Animation: Dependent loads per TLB miss (model with no paging caches)**
1. Bare metal: every level a huge page skips is one dependent memory load removed from the miss. 4, 3 and 2 loads.
2. In a VM with 4 KiB pages on both sides, one miss can cost 24 loads: each of the 5 guest-physical addresses needs a 4-load host walk, plus the 4 guest entries themselves.
3. Huge pages on only one side already help: a 2 MiB guest page over 4 KiB host pages costs (3+1)(4+1)-1 = 19. That is the THP doc's point that a speedup happens even if only the guest or only the host uses them.
4. Both sides huge: 15 loads with 2 MiB pages and 8 with 1 GiB pages, a third of the 4 KiB case. Simplified: real CPUs cache upper-level entries, so measured costs are lower.

> **warn:** These are load counts, not latencies. CPUs keep paging-structure caches and multiple TLB levels with model-specific sizes, so a real miss usually skips some loads. The ratios show the direction of the effect; only a measurement on your hardware gives the size. Lesson 2 shows how to measure it.

> **key:** Huge pages pay off three ways: one TLB entry covers 512 (or 262,144) times more memory, each miss walks fewer levels, and the page tables shrink. The kernel's THP doc calls the fourth effect, one page fault per 2 MiB instead of 512, almost irrelevant because it only happens on first touch.

**Quiz:** A guest kernel backs its heap with 2 MiB THP, but the host maps the guest's memory with 4 KiB pages. Using the model above, how many dependent loads does a TLB miss with empty caches cost?
A. 24, because the host still uses 4 KiB pages
B. 19
C. 15
D. 3, because the guest uses 2 MiB pages

*Answer:* B. 19. The guest walk has 3 levels, so it touches 3 + 1 = 4 guest-physical addresses. Each needs a 4-load host walk (16 loads), and the 3 guest entries are read themselves (3 loads): 16 + 3 = 19, the same as (3+1)(4+1) - 1. Huge pages on one side help (24 to 19) but both sides are needed to reach 15, and the TLB still caches translations at the smaller page size, 4 KiB. Ignoring the host entirely (3) is the common mistake.

**Quiz:** A service builds a 4 GiB in-memory index at startup, then serves random lookups for weeks. Which benefit of backing the index with 2 MiB pages stops mattering after warm-up?
A. Each TLB entry covering 2 MiB instead of 4 KiB
B. Page walks of three levels instead of four
C. Smaller page tables that stay cached more easily
D. Taking one page fault per 2 MiB instead of 512

*Answer:* D. Taking one page fault per 2 MiB instead of 512. Page faults happen only on first touch of each page, so after warm-up there are none to save. Reach, walk length and page-table size affect every lookup for the lifetime of the mapping, which is why the kernel docs call them the important factors.

## Lesson 2: TLB reach on a real CPU: levels, per-size entries and walk cycles

The prerequisite's TLB lesson gave the rule reach = entries x page size, and a lab, `tlb.c`, that counted `dTLB-load-misses` with and without `MADV_HUGEPAGE`. Its 1,024-entry TLB was a model in which any entry holds any page size. Real TLBs are not built that way.

A tiny example: a TLB with 64 entries for 4 KiB pages but only 32 for 2 MiB pages reaches 256 KiB with small pages and 64 MiB with huge ones. That is 256 times more, not 512.

Intel's optimization reference manual lists the TLBs of each core design. For the Skylake client core (its Table 2-17) there are three groups:

- an **instruction TLB** (ITLB) for code: 128 entries for 4 KiB pages, 8 per thread for 2 MiB pages
- a **first-level data TLB** (DTLB), checked on every load and store: 64 entries for 4 KiB pages, 32 for 2 MiB and 4 for 1 GiB, each set aside for its size
- a **second-level TLB** (STLB), looked up when a first-level TLB misses and shared by code and data: 1,536 entries that 4 KiB and 2 MiB translations share, plus 16 for 1 GiB pages

Only when the STLB misses too does the hardware walk the page table; these counts are for one thread per core, and with Hyper-Threading on, Intel's table splits the data TLBs between the two threads.

$$
\begin{aligned}\text{L1 DTLB:}\;& 64 \times 4\,\text{KiB} = 256\,\text{KiB},\;\; 32 \times 2\,\text{MiB} = 64\,\text{MiB},\;\; 4 \times 1\,\text{GiB} = 4\,\text{GiB}\\ \text{STLB:}\;& 1536 \times 4\,\text{KiB} = 6\,\text{MiB},\;\; 1536 \times 2\,\text{MiB} = 3\,\text{GiB},\;\; 16 \times 1\,\text{GiB} = 16\,\text{GiB}\end{aligned}
$$
*Reach per level and page size on the Skylake client core, from the entry counts in Intel's Table 2-17.*

**Animation: Skylake client TLB reach per level and page size**
1. Intel's Table 2-17 lists separate first-level data TLB structures per page size: 64 entries for 4 KiB, 32 for 2 MiB, 4 for 1 GiB. Reach is entries times page size in each column.
2. The STLB's 1,536 entries are shared by 4 KiB and 2 MiB translations, so both sizes can use all of them; 1 GiB pages get a separate 16 entries.
3. Compare the 2 MiB column with the 4 KiB one. First level: 64 MiB over 256 KiB is 256 times. STLB: 3 GiB over 6 MiB is the full 512 times, because the entries are shared.

**Animation: How much 2 MiB pages raise reach, per TLB level**
1. The prerequisite's model lets every entry hold any size, so reach rises by the page-size ratio, 2 MiB / 4 KiB = 512.
2. Skylake's first-level DTLB has half as many 2 MiB entries as 4 KiB ones (32 vs 64): 256 times. Its STLB shares 1,536 entries between both sizes: 512 times.
3. Ice Lake's STLB has 2,048 entries, but 2 MiB pages may use only 1,024 of them (Table 2-10, note 1): 8 MiB of 4 KiB reach becomes 2 GiB, 256 times.

> **warn:** "Huge pages raise reach 512 times" holds only at a TLB level that gives 2 MiB translations as many entries as 4 KiB ones, like Skylake's shared STLB. The real rule is per level: that level's entries for the page size, times the page size.

When the STLB misses, a hardware **page walker** reads the page-table entries; Intel calls it the page miss handler (PMH), and Skylake can run two walks at once. The walker's loads go through the ordinary data caches, so a walk costs whatever those loads cost. Ulrich Drepper's arithmetic in *What Every Programmer Should Know About Memory* gives the floor: four dependent L1d hits take at least 12 cycles at the 3 cycles per hit of his time, or 16 to 20 at the 4 to 5 cycles of current cores. Intel's manual gives the other end: walk durations of hundreds of cycles indicate that the page tables have been thrown out of the last-level cache (LLC). Cheaper still is a first-level miss that hits the STLB, 7 cycles on Sandy Bridge per the same manual. This is why lesson 1 warned that load counts are not latencies.

**Animation: Share of random reads that miss the STLB (simple model)**
1. With 4 KiB pages Skylake's STLB reaches 6 MiB. Past that, a uniform random read lands on an uncached translation with probability 1 - reach / working set, so nearly every read in a few hundred MiB walks.
2. 2 MiB pages move the knee to 3 GiB. A 4 GiB working set still walks on about 1 - 3/4 = 25% of reads; 1 GiB pages (16 GiB of reach) remove walks entirely there.
3. At Ice Lake's 2,048 entries read only the 4 KiB curve: 2 MiB pages may use just 1,024, so drag to 1,024 for them. Simplified: real TLBs are set-associative, and code, stack and page-table pages compete for entries.

To see the cost, count cycles, not misses. In the kernel's Skylake event list, `dtlb_load_misses.walk_active` counts cycles in which at least one page walk for a load is in progress, so dividing it by `cycles` gives the fraction of time with a walk running. `walk_pending` adds 1 per cycle for each busy walker. `walk_completed_4k`, `walk_completed_2m_4m` and `walk_completed_1g` count finished walks by the page size they found, which tells you which pages are missing.

Other CPUs name and scope these events differently. The kernel's AMD Zen 4 list counts walks per page size (`ls_l1_d_tlb_miss.tlb_reload_4k_l2_miss`, and the same with `2m` and `1g`) but lists no event for cycles spent walking, so there you learn how often, not how long. Arm's Neoverse V3 has `DTLB_WALK` (walks) and `DTLB_WALK_PERCYC` (walks in progress per cycle), plus `DTLB_WALK_LARGE` and `DTLB_WALK_SMALL` split at 2 MiB. How events are programmed and multiplexed is the *Hardware performance counters* course's subject.

$$
\text{walk fraction} = \frac{\texttt{dtlb\_load\_misses.walk\_active}}{\texttt{cycles}}
$$
*Intel's manual gives the same ratio for Sandy Bridge with that generation's event name, WALK_DURATION. Loads only; stores and code have their own walk events.*

```
/* hp.c: ns per random 8-byte read over N GiB, backed four ways */
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <sys/mman.h>

int main(int argc, char **argv) {
    size_t n = (size_t)atol(argv[1]) << 30;        /* GiB */
    const char *m = argv[2];                       /* 4k, thp, 2m or 1g */
    int fl = MAP_PRIVATE | MAP_ANONYMOUS;
    if (!strcmp(m, "2m")) fl |= MAP_HUGETLB | MAP_HUGE_2MB;
    if (!strcmp(m, "1g")) fl |= MAP_HUGETLB | MAP_HUGE_1GB;
    unsigned long *a = mmap(NULL, n, PROT_READ | PROT_WRITE, fl, -1, 0);
    if (a == MAP_FAILED) { perror("mmap"); return 1; }   /* pool too small? */
    if (!strcmp(m, "thp")) madvise(a, n, MADV_HUGEPAGE);
    if (!strcmp(m, "4k")) madvise(a, n, MADV_NOHUGEPAGE);  /* opt out */
    memset(a, 1, n);                               /* fault it all in */
    size_t words = n / 8;
    unsigned long x = 1, sum = 0;
    struct timespec t0, t1;
    clock_gettime(CLOCK_MONOTONIC, &t0);
    for (long k = 0; k < 200000000; k++) {         /* 2e8 random reads */
        x = x * 6364136223846793005UL + 1442695040888963407UL;
        sum += a[(x >> 20) % words];
    }
    clock_gettime(CLOCK_MONOTONIC, &t1);
    double ns = (t1.tv_sec - t0.tv_sec) * 1e9 + (t1.tv_nsec - t0.tv_nsec);
    printf("%s: %.2f ns per read (%lu)\n", m, ns / 2e8, sum);
    return 0;
}
```
*hp.c, a Linux benchmark: random reads over N GiB backed by 4 KiB pages (THP opted out), THP (madvise), a 2 MiB hugetlb pool or 1 GiB pages. The reads are independent, so the CPU overlaps several misses; ns per read measures throughput, not one miss's latency.*

```
# needs Linux on an Intel Skylake-family CPU
cc -O2 hp.c -o hp
# 4 GiB of 2 MiB pages, and four 1 GiB pages (runtime may fall short;
# booting with hugepagesz=1G hugepages=4 is the reliable way)
echo 2048 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
echo 4 | sudo tee /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages
for m in 4k thp 2m 1g; do
  perf stat -e cycles,dtlb_load_misses.walk_active,\
dtlb_load_misses.walk_completed_4k,dtlb_load_misses.walk_completed_2m_4m,\
dtlb_load_misses.walk_completed_1g ./hp 4 $m
done
# during a run: did the backing take? (thp mode: AnonHugePages near 4 GiB)
grep -E 'AnonHugePages|HugePages_Free' /proc/meminfo
```
*A lab for you to run: it needs Linux with hugetlbfs and THP, and an Intel CPU for these events. Event names come from the kernel's Skylake list. THP mode needs enabled set to always or madvise.*

**Predict:** Run hp.c over 4 GiB on the Skylake client core. Using the reach table, which of the four modes still does many page walks?

*Answer:* **4 KiB**: 1,048,576 pages against 1,536 STLB entries, so nearly every read walks (`walk_completed_4k`).

**THP and hugetlb 2 MiB**: 2,048 pages, still more than the 1,536 shared STLB entries. A uniform random model gives 1 - 1536/2048 = 25% of reads still walking, now counted in `walk_completed_2m_4m`, though each walk is one level shorter (lesson 1).

**1 GiB**: 4 pages, exactly the first-level DTLB's four 1 GiB entries, so walks nearly vanish. Simplified: associativity and code and stack pages also compete for entries.

What can be measured under macOS on an Arm CPU with 16 KiB base pages? Not huge pages: macOS's SDK header marks its superpage flags "not supported on any current hardware", and an `mmap` asking for 2 MiB superpages fails with EINVAL (invalid argument). What can be measured is the cost of translation itself. The program below builds a random pointer cycle over n 64-byte nodes twice: **packed**, nodes back to back so they share few pages, and **spread**, one node per page. Both layouts touch the same cache lines in number, so the difference is the price of translating n pages.

```
#include <stdio.h>
#include <stdlib.h>
#include <sys/mman.h>
#include <time.h>
#include <unistd.h>
/* ns per hop of a random pointer cycle over n 64-byte nodes, placed
   one per page (stride = page size) or packed (stride = 64) */
static double hop_ns(size_t n, size_t stride) {
    char *b = mmap(NULL, n * stride, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANON, -1, 0);
    size_t *o = malloc(n * sizeof *o);
    for (size_t i = 0; i < n; i++) o[i] = i;
    for (size_t i = n - 1; i > 0; i--) {         /* shuffle */
        size_t j = random() % (i + 1), t = o[i]; o[i] = o[j]; o[j] = t;
    }
    /* vary the line inside each page so lines spread over L1 sets */
#define NODE(i) (b + (i) * stride + (i) % (stride / 64) * 64)
    for (size_t k = 0; k < n; k++)
        *(void **)NODE(o[k]) = NODE(o[(k + 1) % n]);
    void **p = (void **)NODE(o[0]);
    for (long h = 0; h < 2 * (long)n + 100000; h++) p = *p;  /* warm */
    struct timespec t0, t1;
    clock_gettime(CLOCK_MONOTONIC, &t0);
    for (long h = 0; h < 20000000; h++) p = *p;
    clock_gettime(CLOCK_MONOTONIC, &t1);
    munmap(b, n * stride); free(o);
    return p ? ((t1.tv_sec - t0.tv_sec) * 1e9 + (t1.tv_nsec - t0.tv_nsec)) / 2e7 : 0;
}
int main(int argc, char **argv) {
    size_t pg = getpagesize();
    for (int i = 1; i < argc; i++) {
        size_t n = atol(argv[i]);
        double a = hop_ns(n, 64), s = hop_ns(n, pg);
        printf("%6zu pages  packed %5.2f  spread %5.2f  extra %5.2f ns\n",
               n, a, s, s - a);
    }
}
```
*walkc.c, built with cc -O2 and run with n = 128 to 65,536, three runs each. A dependent pointer chase, so each hop waits for the previous one: ns per hop is latency.*

**Animation: Measured: ns per hop, packed vs one node per 16 KiB page**
1. Packed nodes: the same number of cache lines, but few pages. The rise from 2,560 nodes on is the 128 KiB L1d overflowing into L2, not translation.
2. Spread nodes, one per page: same lines, now n pages. Medians of 3 runs.
3. Extra cost of translation (spread minus packed, median of the 3 paired differences): 0 up to 160 pages, about 1.3 ns to 2,048, about 2 ns at 2,560 to 3,072, then 5.5, 8 and 12.5 ns (the last point is noisy: 8.5 to 18 ns across runs).

Up to 160 pages the spread layout costs nothing extra: every translation hits the first-level TLB. From 192 to 2,048 pages each hop pays about 1.3 ns, a first-level miss that hits the second level. Between 3,072 and 3,584 pages the extra jumps to about 5.5 ns and keeps rising, to 12.5 ns at 65,536 pages (1 GiB of address space; 8.5 to 18 ns across a dozen runs, median about 10 ns, so this point is noisy). That fits a first-level data TLB of about 160 entries (2.5 MiB of reach) and a second level of between 3,072 and 3,584 entries (48 to 56 MiB). The chip vendor publishes neither size and no counters were read, so treat both as inferences.

Even 12.5 ns is small next to a random hop to DRAM, about 113 ns in a separate pointer chase over 256 MB: 65,536 last-level entries of 8 bytes are only 512 KiB, so the walks hit in the caches.

Code misses too. Instruction fetches go through the ITLB, and Intel's appendix on large code pages reports that language runtimes such as Node.js stall on ITLB misses because their text sits on 4 KiB pages. It measures the stall as `ICACHE_64B.IFTAG_STALL` over cycles; `itlb_misses.walk_active` counts cycles with a code page walk running. In its Ghost.js case study, large pages for the text cut the ITLB miss stall from 6.47% to 2.87% of cycles and raised performance by 5%. Lesson 6 shows how programs get huge pages for their code.

Page sizes themselves vary. Arm's 64-bit architecture lets the kernel choose a 4, 16 or 64 KiB base page, called the **granule**, and the huge sizes follow from it. The kernel's arm64 huge page doc lists them: with 4 KiB pages, 64 KiB (contiguous PTEs), 2 MiB (PMD), 32 MiB (contiguous PMD entries) and 1 GiB (PUD); with 16 KiB pages, 2 MiB, 32 MiB (PMD) and 1 GiB; with 64 KiB pages, 2 MiB, 512 MiB (PMD) and 16 GiB. The **contiguous bit** marks a run of aligned entries that the TLB may cache as one. AMD Zen 4 merges entries on its own: its event list counts coalesced pages, 16 KiB entries built from four adjacent 4 KiB pages.

> **key:** Get reach per level and per page size from your CPU's TLB table, and measure walk cost as a share of cycles (`walk_active / cycles` on Intel). Huge pages pay when walks take a real share of cycles; a miss count alone cannot tell you that.

**Quiz:** On the Skylake client core, a service does uniform random reads over a 3 GiB table backed by 2 MiB pages. Which statement is right?
A. It fits in first-level DTLB reach, so translation is free
B. It exceeds STLB reach, so most reads still need page walks
C. It just fits the STLB (1,536 x 2 MiB = 3 GiB), but the first-level DTLB covers only 64 MiB, so nearly every read pays a first-level miss that hits the STLB
D. Reach is 512 times the 4 KiB case at every level, so the first level covers 128 MiB

*Answer:* C. It just fits the STLB (1,536 x 2 MiB = 3 GiB), but the first-level DTLB covers only 64 MiB, so nearly every read pays a first-level miss that hits the STLB. 3 GiB / 2 MiB = 1,536 pages, exactly the STLB's shared entries, so walks become rare on paper; at the edge, set conflicts and code or stack pages will still cause some. The first level holds 32 two-MiB entries, 64 MiB, so about 98% of reads miss it. Its 2 MiB reach is 256 times its 4 KiB reach, not 512.

**Quiz:** Before trying THP, a profile shows a high `dtlb_load_misses.walk_completed_4k` count, but `walk_active` is only 1.5% of `cycles`. What should you expect from 2 MiB pages?
A. A large speedup, because the walk count is high
B. A speedup of about a quarter, because walks lose one of four levels
C. No effect on walks at all, because THP does not change the page table
D. Little gain from walks: they are in progress in only 1.5% of cycles, so removing every one saves about that much

*Answer:* D. Little gain from walks: they are in progress in only 1.5% of cycles, so removing every one saves about that much. walk_active counts cycles with at least one walk running. At 1.5% of cycles the walks are cheap (their entries are cached) or overlapped with other work, so eliminating them saves roughly that share. A high count with a low cycle fraction is the case where huge pages buy little. THP does change the table: a PMD entry maps the page directly.

## Lesson 3: Anatomy of a 2 MiB mapping: offset bits, alignment, contiguity

A huge page is not a bigger PTE at the bottom of the tree. It is an entry one level up (PMD, 2 MiB) or two levels up (PUD, 1 GiB) that maps memory directly. Everything below the level where the walk stops becomes part of the **page offset**, the bits that pass through translation unchanged. That one fact explains both the alignment rules and the memory-allocation problem in this lesson.

**Animation: Slicing 0x00007f3a12345678 with 4 KiB, 2 MiB and 1 GiB pages**
1. The 4 KiB case from the prerequisite: four 9-bit indices (254, 232, 145, 325) pick four table entries, and only the low 12 bits are offset. Bit ranges read high to low, so 11:0 means bits 11 down to 0.
2. 2 MiB page: the PMD entry (index 145) has PS set and points at a 2 MiB frame. Bits 20 down to 12 stop being a table index and join the offset: 0x145678, 21 bits in all.
3. 1 GiB page: the walk stops at PUD entry 232. Bits 29 down to 0 are all offset: 0x12345678, 30 bits. The page's virtual base is the address with those bits cleared, 0x7f3a00000000; the PUD entry supplies the physical frame.

Because the low 21 bits are offset, a 2 MiB mapping must start at a virtual address whose low 21 bits are zero and must point at a physical frame whose low 21 bits are zero. In other words both sides are **2 MiB-aligned**. A memory region can therefore use 2 MiB pages only for the aligned 2 MiB chunks it fully contains; the ragged ends stay on 4 KiB pages.

**Animation: Which parts of a 10 MiB region can be 2 MiB pages?**
1. Slots are the aligned 2 MiB windows starting at 0x7f3a12200000. A 10 MiB region starts at 0x7f3a12345000, 1,300 KiB past a boundary.
2. Only the 4 slots the region fully covers can be huge pages. The 748 KiB head and 1300 KiB tail need 512 small pages: 8 MiB of 10 gets the benefit.
3. Start the same 10 MiB at 0x7f3a12200000 instead and all 5 slots are full: 5 huge pages, no small ones. Current kernels pick such an address for anonymous mmaps whose length is a 2 MiB multiple.

The last scene is real kernel behaviour on recent kernels: in [mm/mmap.c](https://github.com/torvalds/linux/blob/master/mm/mmap.c), an anonymous mapping with no address hint and a length that is a multiple of `PMD_SIZE` (2 MiB, the span of one PMD entry) goes through `thp_get_unmapped_area` so that it is THP aligned. The THP doc gives the general rule for applications: to be guaranteed a huge page in a region, make the region naturally aligned, for example with `posix_memalign()`, the C library call that allocates memory starting at a multiple of an alignment you choose.

The physical side is harder. A 2 MiB frame is 512 contiguous 4 KiB frames starting on a 2 MiB boundary. Linux hands out physical memory with the **buddy allocator**. It keeps free memory in blocks of $2^{\text{order}}$ pages, that is 2 to the power order: order 0 is one page, order 1 two pages, order 2 four. Each block starts at a multiple of its own size. To serve a smaller request it splits a block into two halves, called buddies, and when both buddies are free again it merges them back. A 2 MiB page is 512 pages, and 512 is 2 to the 9th, so it is an **order-9** block. On a machine that has been running for days, freed memory is scattered: there may be gigabytes free and still no aligned run of 512 free frames.

**Predict:** Toy model: 16 physical frames, and a "huge page" is 4 aligned frames (frames 0-3, 4-7, 8-11, 12-15). 9 of the 16 frames are free. How many huge pages can be allocated right now?

*Answer:* Possibly **zero**. In the figure below, every aligned group of 4 contains at least one used frame, so no huge page fits even though more than half the memory is free. Free memory and huge-page-able memory are different numbers.

**Animation: Compaction in miniature (huge page = 4 frames, real = 512)**
1. 7 used frames (A to G) are spread so every aligned group of 4 has one. 9 frames free, 0 huge pages possible.
2. Compaction runs two scanners: a migrate scanner from the low end finds used pages, a free scanner from the high end finds free frames. A moves to 15, B to 14. Frames 0-3 are now a free huge page.
3. C moves to 12, D to 10, E to 9. The scanners meet and stop. Frames 0-7 hold two free huge pages; the same 9 frames are free as before, just in one place.

The kernel's concepts doc describes exactly this: compaction moves occupied pages from the lower part of a memory zone (a range of physical memory the kernel manages as one unit) to free pages in the upper part, and it runs either in the background in the `kcompactd` thread or synchronously inside an allocation that needs it. Moving a page means copying it and fixing every page table that maps it, so compaction costs real CPU time, and a synchronous one stalls whoever asked; unmovable kernel pages (slab, page tables, pinned pages) cannot be moved at all, so one of them spoils a whole 2 MiB block.

1 GiB pages are an extreme case: 1 GiB divided by 4 KiB is 262,144 contiguous frames, and 262,144 is 2 to the 18th, so order 18. The buddy allocator's largest block is order 10 by default (`MAX_PAGE_ORDER` in `include/linux/mmzone.h`, 4 MiB with 4 KiB pages), so the hugetlb code cannot ask it directly and instead searches for a free contiguous physical range or uses a CMA (Contiguous Memory Allocator) area set aside at boot. A CMA area is a physical range reserved at boot that the kernel lends out only for movable pages, so it can later empty a contiguous stretch by migrating those pages away. The hugetlb docs call boot-time allocation the most reliable method because memory has not yet become fragmented.

> **warn:** Misconception: "the box has 40 GiB free, so it can provide 40 GiB of huge pages." Huge pages need aligned, physically contiguous free runs. After fragmentation, requests can come up short or have to wait for compaction.

**Quiz:** A 7 MiB anonymous region starts at 0x7f0000100000, 1 MiB past a 2 MiB boundary. How many 2 MiB pages can map part of it?
A. 4, because 7 MiB rounds up to four 2 MiB pages
B. 3, the aligned slots from 0x7f0000200000 to 0x7f0000800000
C. 2, because both ends are misaligned
D. 0, because the start is not aligned

*Answer:* B. 3, the aligned slots from 0x7f0000200000 to 0x7f0000800000. The region ends at 0x7f0000800000, which is aligned. The first aligned boundary inside it is 0x7f0000200000, so slots at 0x...200000, 0x...400000 and 0x...600000 are fully covered: 3 huge pages. The 1 MiB head stays on 256 small pages. A misaligned start only loses the partial slot, not the whole region.

**Quiz:** A server with 40 GiB of free memory runs `echo 10000 > /proc/sys/vm/nr_hugepages` (2 MiB pages, 19.5 GiB) and the pool only reaches 3,100 pages. What is the most likely cause?
A. nr_hugepages is capped at 3,100 by default
B. Huge pages count against swap, which is full
C. Free memory is fragmented, so few aligned 2 MiB runs of free frames exist
D. The kernel only allows huge pages up to 10% of RAM

*Answer:* C. Free memory is fragmented, so few aligned 2 MiB runs of free frames exist. Allocation success depends on physically contiguous memory at the time of the request, as the hugetlb docs state. Retrying after compaction (writing 1 to /proc/sys/vm/compact_memory compacts all memory) or allocating at boot (hugepages=N) works better. There is no default cap of that kind, and hugetlb pages are not swappable at all.

## Lesson 4: hugetlbfs: a reserved pool you map on purpose

Linux's first huge-page mechanism, **HugeTLB** (named for the TLB it relieves), sidesteps fragmentation by allocating huge pages ahead of time into a pool. The administrator sets the pool size, `nr_hugepages`, either on the kernel command line (`hugepagesz=2M hugepages=512`), which is most reliable, or at runtime with `echo 20 > /proc/sys/vm/nr_hugepages`. Each supported size has its own pool under `/sys/kernel/mm/hugepages/hugepages-2048kB/` and `hugepages-1048576kB/`.

Pool pages are taken out of general use: the docs say they "cannot be used for other purposes" and "cannot be swapped out under memory pressure". Programs map them on purpose, in one of three ways:

- `mmap` with `MAP_HUGETLB`, no mount needed
- a file on a mounted `hugetlbfs` filesystem, mapped with `mmap`
- System V shared memory, the older Unix interface for memory segments that several processes attach, with `shmget(..., SHM_HUGETLB)`

To pick a non-default size, `mmap(2)` encodes $\log_2$ of the page size in the flag bits starting at `MAP_HUGE_SHIFT` (bit 26). 2 MiB is $2^{21}$ bytes and 1 GiB is $2^{30}$, so `MAP_HUGE_2MB` is `21 << MAP_HUGE_SHIFT` and `MAP_HUGE_1GB` is `30 << MAP_HUGE_SHIFT`.

The pool is described by four counters in `/proc/meminfo`. **HugePages_Total** is the pool size. **HugePages_Free** counts pool pages not yet allocated to anyone. **HugePages_Rsvd** counts pages promised to a mapping but not yet faulted in. **HugePages_Surp** counts surplus pages above `nr_hugepages`. The key rule is that a reservation is made at `mmap` time, so reserved pages still show as free until touched.

$$
\text{available to a new mapping} = \texttt{HugePages\_Free} - \texttt{HugePages\_Rsvd}
$$
*Reserved pages are only available to the mapping that reserved them (resv_huge_pages in the kernel's reservation doc).*

**Animation: Watching the pool counters**
1. An 8-page pool of 2 MiB pages, nothing mapped yet.
2. mmap with MAP_HUGETLB reserves 3 pages but allocates none. Free stays 8; Rsvd becomes 3, so only 5 remain for anyone else.
3. The first write faults. The kernel takes a page from the pool and consumes one reservation: Free 7, Rsvd 2.
4. Touching the other two pages consumes the remaining reservations. Note available never changed: it was committed at mmap time.
5. A second mapping wants 6 pages but only 5 are unreserved. hugetlb_reserve_pages fails, so mmap fails now, returning MAP_FAILED with errno ENOMEM (not enough memory), instead of the program dying later from SIGBUS, the bus-error signal.
6. munmap returns the 3 pages to the pool. The length must be a multiple of the huge page size; munmap(p, 4096) would fail with EINVAL (invalid argument).

```
#define _GNU_SOURCE
#include <stdio.h>
#include <sys/mman.h>

/* Map len bytes on hugetlb pages if the pool can reserve them,
   otherwise on normal pages with a THP hint. */
void *map_big(size_t len, int one_gib, int *huge) {
    size_t pg = one_gib ? 1UL << 30 : 1UL << 21;
    int size_flag = one_gib ? MAP_HUGE_1GB : MAP_HUGE_2MB;
    len = (len + pg - 1) & ~(pg - 1);            /* whole huge pages */
    void *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS | MAP_HUGETLB | size_flag,
                   -1, 0);                       /* reserves, allocates nothing */
    if (p != MAP_FAILED) { *huge = 1; return p; }
    perror("MAP_HUGETLB");                       /* ENOMEM: Free - Rsvd too small */
    *huge = 0;
    p = mmap(NULL, len, PROT_READ | PROT_WRITE,
             MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) return NULL;
    madvise(p, len, MADV_HUGEPAGE);              /* best effort, may be ignored */
    return p;
}

/* Free with the same rounded length: for hugetlb, munmap needs a
   multiple of the huge page size or it fails with EINVAL. */
void unmap_big(void *p, size_t len, int one_gib) {
    size_t pg = one_gib ? 1UL << 30 : 1UL << 21;
    munmap(p, (len + pg - 1) & ~(pg - 1));
}
```
*The codetrace as a function. The MAP_HUGETLB mmap is scene 2 (reserve, allocate nothing); its failure is scene 5 (ENOMEM when Free minus Rsvd is too small), and the fallback trades the guarantee for THP's best effort. unmap_big is scene 6: mmap rounds the length up, munmap does not.*

> **tip:** Why reserve at all? The kernel's reservation doc explains that without reservations, a shortage was discovered at page-fault time, where the only option is to send SIGBUS and the task "often dies an unhappy death". Reserving moves the failure to `mmap`, where the program can handle it (mostly: a private mapping's copy-on-write after fork, or a hugetlb cgroup limit, can still fail at fault time). `MAP_NORESERVE` skips the reservation and brings the SIGBUS risk back.

Two refinements. First, `nr_overcommit_hugepages` lets the pool grow beyond `nr_hugepages` with **surplus** pages taken from normal memory when the persistent pool runs out; surplus pages go back to normal memory once unused, and HugePages_Surp counts them. Second, a NUMA (non-uniform memory access) machine splits memory into nodes, each attached to one CPU socket, and a CPU reaches its own node faster than the others. Reservations are global, so on such a machine a memory policy or cpuset (a setting that confines a process to chosen CPUs and memory nodes) that restricts allocation to one node can still fail even with enough reservations in total, as the reservation doc warns.

PostgreSQL is the textbook user. Its `huge_pages` setting defaults to `try`: request huge pages for the main shared memory area and fall back to normal pages on failure; `on` refuses to start without them. To size the pool, run `postgres -D $PGDATA -C shared_memory_size_in_huge_pages`. The docs' example prints 3170, so with 2 MiB pages the pool needs 3170 x 2 MiB = 6,340 MiB, about 6.2 GiB.

```
$ postgres -D $PGDATA -C shared_memory_size_in_huge_pages
3170
$ grep ^Hugepagesize /proc/meminfo
Hugepagesize:       2048 kB
# sysctl -w vm.nr_hugepages=3170
# then in postgresql.conf:
huge_pages = on
```
*Sizing a hugetlb pool for PostgreSQL, following its kernel resources documentation. sysctl sets kernel parameters such as vm.nr_hugepages at runtime; persist the setting in /etc/sysctl.conf so it survives a reboot. From PostgreSQL 14, huge_page_size can select another size the kernel offers, such as 1 GiB.*

> **warn:** A pool is memory you have given away. Those 3170 pages hold 6.2 GiB out of the page cache (the kernel's in-memory cache of file data) and away from every other process whether or not PostgreSQL is running. Over-sizing `nr_hugepages` is a common way to cause out-of-memory kills on a box that looks half empty.

**Quiz:** A pool has 10 free pages and no reservations. Process A maps 8 huge pages with MAP_HUGETLB and touches 2 of them. Process B then tries to mmap 4 huge pages with MAP_HUGETLB. What happens?
A. B's mmap succeeds because HugePages_Free is 8
B. B's mmap succeeds, but B gets SIGBUS when it touches its third page
C. B's mmap fails with ENOMEM: Free is 8 but 6 are reserved for A, leaving 2
D. The kernel reclaims A's untouched reserved pages and gives them to B

*Answer:* C. B's mmap fails with ENOMEM: Free is 8 but 6 are reserved for A, leaving 2. After A: Free = 10 - 2 = 8 and Rsvd = 8 - 2 = 6. Only Free - Rsvd = 2 pages are available, so B's 4-page reservation fails at mmap time. Reservations are not stolen back, and failing in mmap rather than at fault time is the whole point of reserving.

**Quiz:** A team sets nr_hugepages so the pool covers 90% of RAM "to be safe", and their app uses half of it. What goes wrong?
A. Nothing: unused huge pages are lent to the page cache
B. The unused pool pages are unavailable to the page cache and other processes, so the rest of the system runs short of memory
C. The kernel converts unused huge pages back to 4 KiB pages after a minute
D. khugepaged splits the unused pages and swaps them

*Answer:* B. The unused pool pages are unavailable to the page cache and other processes, so the rest of the system runs short of memory. Persistent pool pages are reserved inside the kernel and cannot be used for other purposes or swapped, per the HugeTLB docs. Only surplus pages (from nr_overcommit_hugepages) are returned when unused. The pool should be sized to what the application needs.

## Lesson 5: Transparent Huge Pages: faults, khugepaged and memory bloat

**Transparent Huge Pages** (THP) need no pool and no code changes. The kernel itself decides to back anonymous memory (and tmpfs, the in-memory filesystem, plus other shared memory, which the kernel calls shmem, each with its own switch covered in lesson 6) with 2 MiB pages, falls back to 4 KiB pages when it cannot, and can later split huge pages for reclaim or swap. Reclaim is how the kernel frees memory under pressure: it drops cached file pages and writes other pages out to swap. The policy lives in `/sys/kernel/mm/transparent_hugepage/enabled`: `always`, `madvise` (only regions marked with `madvise(MADV_HUGEPAGE)`), or `never`. The build-time default in the kernel's Kconfig (its compile-time configuration) is `always`; distributions choose their own.

THP gets huge pages in two ways. **At fault time**: on the first touch of an anonymous region, if the aligned 2 MiB window around the address lies inside the mapping and THP is allowed there, the kernel tries to allocate a 2 MiB page, zero it, and install one PMD entry. Read faults may instead map the huge zero page, one read-only 2 MiB page of zeros that every reader shares until it writes. If no 2 MiB page is available it maps a 4 KiB page and counts `thp_fault_fallback` in `/proc/vmstat`. **Later**: the `khugepaged` thread scans for runs of small pages and collapses them.

What happens when no free 2 MiB block exists depends on `/sys/kernel/mm/transparent_hugepage/defrag`:

- `always`: stall, directly reclaim and compact memory (the faulting thread does the work itself), then retry
- `defer`: wake `kswapd` (background reclaim) and `kcompactd` in the background, use small pages now, and let khugepaged collapse later
- `defer+madvise`: stall like `always` in MADV_HUGEPAGE regions, defer elsewhere
- `madvise`: stall only in MADV_HUGEPAGE regions (the default)
- `never`: just fall back

**Animation: A THP fault with no free 2 MiB block (not to scale)**
1. defrag=always: the faulting thread itself reclaims and compacts until a 2 MiB block frees up, zeroes all 512 frames, then continues. It gets the huge page right away but takes the whole stall in its own latency.
2. defrag=defer: the fault maps a 4 KiB page at once and the thread keeps running. kcompactd compacts in the background so a 2 MiB block will exist later.
3. Later khugepaged finds the range, allocates a 2 MiB page, copies the small pages in and swaps 512 PTEs for one PMD. Low fault latency, but the huge page arrives late.

> **warn:** The synchronous stall is the classic THP latency spike. `/proc/vmstat` counts it: `compact_stall` increments every time a process stalls to run compaction, with `compact_success` and `compact_fail` alongside. A rising `compact_stall` next to tail-latency spikes is a strong hint. Tail latency is the time of the slowest requests, such as the 99th percentile, called p99.

**khugepaged** walks the address spaces of processes eligible for THP. For each aligned 2 MiB range it inspects the 512 PTEs; if they qualify it allocates a fresh huge page, copies the data in, and replaces the PTE table with one PMD entry. Its defaults, from `mm/khugepaged.c`: `pages_to_scan` = 4096 (512 x 8), `scan_sleep_millisecs` = 10000 and `alloc_sleep_millisecs` = 60000 after an allocation failure. That is 16 MiB of fully populated address space per 10-second pass.

**Animation: How long one full khugepaged pass takes (simple model)**
1. Model: every range holds 512 small pages, each pass scans exactly P pages, and scan time is negligible next to the sleep. With defaults, 64 GiB (16,777,216 small pages) needs 4,096 passes of 4,096 pages; 4,096 x 10 seconds = 40,960 seconds, about 11.4 hours.
2. Raising pages_to_scan to 32768 cuts that 8 times, to about 1.4 hours, at the price of more background CPU and more traffic on the mmap lock, the per-process lock that guards its memory map.
3. Simplified: the kernel counts progress per PTE inspected, ranges already huge cost one unit, and failures trigger the longer alloc sleep. Treat this as the order of magnitude, not a prediction.

Which ranges qualify? `max_ptes_none` sets how many of the 512 PTEs may be empty. Its default is 511 (`HPAGE_PMD_NR - 1`): a range with a **single** resident small page can be collapsed, and the 511 missing pages become zero-filled memory. `max_ptes_swap` (default 64) and `max_ptes_shared` (default 256) limit swapped-out and shared pages in the same way.

**Predict:** With enabled=always, a program mmaps 1 GiB (2 MiB-aligned) and writes one byte into each 2 MiB range. How much memory does it consume?

*Answer:* **1 GiB**. Each of the 512 ranges faults in a full 2 MiB page on first write. With 4 KiB pages it would be 512 x 4 KiB = **2 MiB**, a 512 times difference. The madvise(2) man page gives the one-byte version of this example. Even if the faults had fallen back to small pages, khugepaged with max_ptes_none = 511 could later inflate every range anyway.

**Animation: Memory used by one 2 MiB range vs pages touched**
1. Default max_ptes_none = 511: any range with one resident page can be collapsed to a full 2 MiB. Touching 8 pages (32 KiB) can end up as 2,048 KiB, 64 times more.
2. max_ptes_none = 256: only ranges with at least 256 touched pages collapse, so memory at most doubles.
3. max_ptes_none = 0: only fully populated ranges collapse. No bloat from khugepaged, but sparse ranges never get huge pages.

Newer kernels push back on bloat. With `shrink_underused` enabled, THPs whose zero-filled subpages exceed `max_ptes_none` are queued and split under memory pressure. Kernels also support **multi-size THP** (mTHP): blocks such as 16K, 32K or 64K, still mapped by PTEs, configured per size under `hugepages-<size>kB/enabled`. By default only the PMD size inherits the top-level setting and other sizes are `never`. `AnonHugePages` counts only PMD-size THP; other sizes have counters under `hugepages-<size>kB/stats/`.

> **key:** `enabled=madvise` turns THP into an opt-in: only regions the application marks with `madvise(MADV_HUGEPAGE)` get huge pages at fault time. The THP doc recommends it where wasted memory matters, and `madvise(MADV_COLLAPSE)` (Linux 6.1+) lets a program request a synchronous collapse of a range.

**Quiz:** A latency-critical service shows p99 spikes on allocation-heavy requests and a fast-rising compact_stall. THP is enabled=always, defrag=always. Which change targets the spikes while keeping most THP benefit?
A. Set defrag to defer so faults fall back to small pages and khugepaged collapses later
B. Set max_ptes_none to 0
C. Raise khugepaged pages_to_scan
D. Switch enabled to madvise and defrag to always

*Answer:* A. Set defrag to defer so faults fall back to small pages and khugepaged collapses later. The spikes come from direct compaction inside page faults. defer stops faults from stalling and leaves the work to kcompactd and khugepaged. max_ptes_none and pages_to_scan only affect khugepaged, not fault stalls, and madvise mode with defrag=always still stalls in any region the app marks.

**Quiz:** With the defaults, what does setting khugepaged/max_ptes_none to 0 trade away?
A. Faults no longer allocate huge pages
B. khugepaged will not collapse any range with even one unpopulated PTE, so sparse regions stay on 4 KiB pages but never bloat
C. Huge pages can no longer be swapped
D. khugepaged stops running

*Answer:* B. khugepaged will not collapse any range with even one unpopulated PTE, so sparse regions stay on 4 KiB pages but never bloat. max_ptes_none only governs collapse: at 0, a range must have all 512 PTEs populated. That removes collapse-induced bloat but fewer ranges become huge. Fault-time allocation is controlled by enabled and defrag, not this knob.

## Lesson 6: Huge pages beyond the anonymous heap: shmem, files, code, allocators

Everything so far was anonymous memory, the heap kind. Real processes map more. Take a cache server with an 8 GiB heap and a 16 GiB System V shared-memory segment on a host with THP `enabled=always`. `AnonHugePages` grows to cover the heap while the shared segment stays on 4 KiB pages. Nothing failed: shared memory has its own switch and its own counters, and files and code have their own counters too.

**Animation: One process, five kinds of mapping, five switches**
1. Each kind of mapping has its own switch, shown under its name. Setting enabled=always reaches the heap and, through khugepaged, file-backed text, but not shared memory, tmpfs or the hugetlb pool.
2. The anonymous heap: enabled, and MADV_HUGEPAGE in madvise mode. Proof: AnonHugePages in smaps and meminfo.
3. Shared memory on the kernel's internal shmem mount, and files on tmpfs mounts: shmem_enabled and huge=. Proof: ShmemPmdMapped and ShmemHugePages in meminfo, thp_file_alloc in vmstat.
4. Executable text: with enabled=always (or madvise plus MADV_HUGEPAGE) khugepaged may collapse it if the filesystem supports 2 MiB folios; BOLT's hugify or MADV_COLLAPSE ask directly. Proof: FilePmdMapped in smaps.
5. hugetlb, from lesson 4: a reserved pool and an explicit mapping, the only kind with a guarantee. Proof: HugePages_Free and HugePages_Rsvd.

The kernel backs System V shared memory, memfds (anonymous files from `memfd_create` that processes share by descriptor), shared anonymous mappings (`MAP_SHARED | MAP_ANONYMOUS`) and GPU driver buffers with an internal tmpfs mount called **shmem**. Its THP policy is `/sys/kernel/mm/transparent_hugepage/shmem_enabled`, not `enabled`. The values are `always`; `within_size`, huge pages only where they fit fully inside the file size, plus madvise hints; `advise`, only ranges marked with `madvise`; `never`; and two leftovers for emergencies and testing, `deny` to force huge pages off on every mount and `force` to force them on. The kernel's build-time default ([mm/Kconfig](https://github.com/torvalds/linux/blob/master/mm/Kconfig)) is `never`.

Ordinary tmpfs mounts, such as `/dev/shm` (where POSIX `shm_open` puts its objects) or a RAM-backed cache directory, use the `huge=` mount option instead, with the values `always`, `never`, `within_size` and `advise`; the tmpfs doc gives `never` as the default. `mount -o remount,huge=...` works on a live mount, but remounting with `huge=never` does not break up existing huge pages, it only stops new ones.

```
# Linux only
cat /sys/kernel/mm/transparent_hugepage/shmem_enabled
#   always within_size advise [never] deny force
echo advise | sudo tee /sys/kernel/mm/transparent_hugepage/shmem_enabled
# a tmpfs cache directory that may use huge pages for its files
sudo mount -t tmpfs -o size=16G,huge=within_size tmpfs /mnt/cache
grep -E 'ShmemHugePages|ShmemPmdMapped|FileHugePages' /proc/meminfo
grep -E 'thp_file_(alloc|fallback|mapped)' /proc/vmstat
# per mapping: shared memory and program text
grep -E '^[0-9a-f]|FilePmdMapped|ShmemPmdMapped' /proc/<pid>/smaps
```
*Linux only. Checking and setting the shmem and tmpfs switches, then reading the counters that prove the result. In the first output line the bracketed word is the active setting.*

> **warn:** Read the right counter. `AnonHugePages` never counts shared memory, so 0 kB there says nothing about a shm segment; use `ShmemPmdMapped` and `ShmemHugePages`. And `thp_file_alloc` and `thp_file_fallback`, despite the names, count only shmem huge pages, as the THP doc notes.

Regular file-backed mappings are the newest area. The THP doc's overview still says THP works for anonymous memory and tmpfs/shmem, yet the same doc notes that khugepaged collapses file and shmem ranges, only to PMD size, and that `thp_file_mapped` counts every file or shmem huge page mapped into user space. `madvise(MADV_COLLAPSE)` accepts file-backed pages too. khugepaged considers a file mapping only when `enabled` is `always`, or `madvise` with the range marked `MADV_HUGEPAGE`, and, on current kernels, only if the filesystem can hold 2 MiB folios (older kernels used the CONFIG_READ_ONLY_THP_FOR_FS option instead, for files not open for writing). For the read-only text of a large executable this means it may end up on 2 MiB mappings, but nothing promises it: check `FilePmdMapped` for the text mapping in `/proc/PID/smaps`.

Why bother with code? Lesson 2 showed that large binaries miss in the ITLB. Huge pages for code help only if the hot code is dense, because a 2 MiB page of mostly cold functions spends an entry on code nobody runs. That is the job of BOLT, LLVM's post-link optimizer: it rewrites a binary's layout from a profile so hot functions sit together (the *Compilers and optimization levels* course covers it). Its `--hugify` option, documented as "Automatically put hot code on 2MB page(s) (hugify) at runtime", adds a small runtime library that runs at the program's entry point, before `main`.

**Animation: BOLT hugify at startup (simplified)**
1. BOLT placed the hot functions together, here from 0x600400 to 0xb1f000. Rounding out to 2 MiB boundaries gives 0x600000 to 0xc00000: 6 MiB, three huge pages.
2. If THP reads [always] or [madvise] and the kernel is 5.10 or newer, which hugify's source takes to mean page-cache THP works, it only marks the range and lets the kernel back the file's text with huge pages.
3. Otherwise it copies the 6 MiB of hot code into a temporary anonymous buffer.
4. It maps fresh anonymous memory over the text at the same address (MAP_FIXED discards the file mapping there) and marks it MADV_HUGEPAGE, so faults in it can get 2 MiB anonymous pages.
5. The code goes back, the range becomes read-only and executable again, and the buffer is freed. The hot text is now anonymous memory: check AnonHugePages for it, not FilePmdMapped.

Allocators decide whether THP survives a long-running heap. Freeing part of a 2 MiB range, by `munmap` or by `madvise(MADV_DONTNEED)`, splits its PMD into 512 PTEs ([mm/memory.c](https://github.com/torvalds/linux/blob/master/mm/memory.c), `zap_pmd_range`), and lesson 7 lists the counters that record it. An allocator that returns memory in small pieces therefore breaks huge pages all over the heap. A **hugepage-aware** allocator lays memory out to keep huge pages whole; glibc's malloc, from version 2.35, only offers a tunable, `glibc.malloc.hugetlb=1`, that marks its memory for THP. Google's Temeraire, built into TCMalloc (Google's malloc implementation) and published at OSDI 2021 (the USENIX operating systems conference), reported 7.7% more requests per second and 2.4% less RAM across 8 applications, and fleet-wide 6% fewer TLB miss stalls and 26% less memory wasted to fragmentation. How it works is the *jemalloc, mimalloc and tcmalloc internals* course's subject.

1 GiB pages have a narrow niche. Hypervisors back guest RAM with them: the domain XML of libvirt, a toolkit for managing virtual machines, has a `memoryBacking` element whose `hugepages` list can ask for `page size="1" unit="G"`. Packet-processing frameworks use them for buffer pools: the guide for DPDK (Data Plane Development Kit, a library for processing packets in user space) calls hugepages required for its packet buffers and recommends 1 GB pages for 64-bit applications where supported, reserved at boot (`default_hugepagesz=1G hugepagesz=1G hugepages=4`) because some kernels cannot reserve them at run time. General heaps rarely use them: THP stops at PMD size, so every 1 GiB page comes from a pool reserved in advance, and lesson 3 showed it needs an order-18 contiguous run that a fragmented machine seldom has.

> **key:** Each kind of mapping has its own switch: `enabled` and `madvise` for the anonymous heap, `shmem_enabled` for System V, memfd and shared anonymous memory, `huge=` for tmpfs mounts, a reserved pool for hugetlb, and for code `enabled` through khugepaged (where the filesystem allows) or tools such as BOLT's hugify. Each has its own counter too, so verify the one that matches the mapping.

**Quiz:** A service keeps its cache in a System V shared-memory segment. THP `enabled` is `always`, and `AnonHugePages` for the segment's mapping shows 0 kB. What is going on?
A. The segment is on the internal shmem mount, governed by shmem_enabled (build default never), and AnonHugePages never counts shmem anyway: check ShmemPmdMapped
B. defrag must be set to always so faults can compact
C. khugepaged's pages_to_scan is too low to reach the segment
D. The /dev/shm mount needs huge=always

*Answer:* A. The segment is on the internal shmem mount, governed by shmem_enabled (build default never), and AnonHugePages never counts shmem anyway: check ShmemPmdMapped. System V segments live on the kernel's internal shmem mount, whose policy is shmem_enabled, not enabled. And AnonHugePages only counts anonymous THP, so it reads 0 for shmem even when huge pages are in use. huge= applies to tmpfs mounts such as /dev/shm, which POSIX shm_open uses, not to System V segments.

**Quiz:** A binary optimized by BOLT with `--hugify` starts on a host whose THP `enabled` reads `[never]`. Following the hugify code above, what happens to its hot text?
A. It is moved onto pages from the hugetlb pool
B. The program refuses to start
C. hugify takes the copy path and marks the new anonymous range MADV_HUGEPAGE, but THP in never mode ignores that hint, so the text stays on base pages
D. khugepaged collapses it later anyway

*Answer:* C. hugify takes the copy path and marks the new anonymous range MADV_HUGEPAGE, but THP in never mode ignores that hint, so the text stays on base pages. The first check needs [always] or [madvise], so hugify copies the text into anonymous memory and marks it MADV_HUGEPAGE. In never mode that hint does nothing and khugepaged does not collapse, so faults get small pages. hugify never touches hugetlb pools. Only MADV_COLLAPSE ignores the never setting.

## Lesson 7: Choosing, verifying and debugging huge pages in production

The two mechanisms make opposite trades. **hugetlbfs** is explicit: an administrator reserves memory, the application maps it, and in return the pages are guaranteed, never swapped and not moved by background compaction. **THP** is automatic: no setup, pages can be swapped and reclaimed, but whether you get a huge page depends on alignment, fragmentation and policy, and getting one may cost a stall or extra memory.

**Animation: Picking a huge-page strategy**
1. First question: is there a problem to solve? Look up your CPU's reach per page size and measure the share of cycles spent walking (lesson 2). If the hot data fits, or walks take few cycles, huge pages buy little.
2. Databases' shared buffers and VM guest memory want certainty: a boot-time pool cannot fragment away. PostgreSQL's huge_pages = on refuses to start without it.
3. General heaps can use THP. madvise mode limits it to regions the program marks, such as the guest RAM of QEMU, the open-source virtual machine emulator, or an allocator's big arenas.
4. Sparse or fork-heavy processes risk bloat and copy-on-write cost. Redis and PostgreSQL both advise against THP for themselves.

Redis, the in-memory key-value database, is the well-known THP casualty. To snapshot, Redis forks: parent and child share every page copy-on-write, and the parent keeps serving writes. Redis's latency guide says that with THP enabled, a few event loops of writes cause copy-on-write of almost the whole process memory, giving big latency and big memory use, and tells operators to set `enabled` to `never`.

**Animation: Writing to a shared THP after fork (current kernel source)**
1. fork gives the child the same physical pages. Each 2 MiB PMD entry is made read-only in both processes so the first write traps.
2. The parent writes one byte in a shared 2 MiB page and takes a write fault. do_huge_pmd_wp_page, the kernel's write-protect fault handler for a PMD-mapped page, sees the page is not exclusive to the parent.
3. Current source splits the PMD into 512 PTEs and falls back to the normal 4 KiB copy-on-write. The parent copies 4 KiB, not 2 MiB.
4. That range is now mapped by small PTEs, so its TLB benefit is gone until khugepaged collapses it again. Every written range pays a split.

> **warn:** Do not over-learn the Redis story as "THP copy-on-write always copies 2 MiB". In current `mm/huge_memory.c`, a write to a shared anonymous THP splits the mapping and copies one 4 KiB page. What remains true is that fork-heavy writers churn their huge mappings, and the projects' own guidance (Redis: disable THP, which Redis 6.2 and later do for their own process through the `disable-thp` setting; PostgreSQL: THP currently discouraged, explicit huge_pages recommended) is what to follow.

Other operations also break huge mappings. `munmap` or `mprotect` (which changes a range's access permissions) on part of a 2 MiB range must split the PMD into PTEs (counted as `thp_split_pmd`); the page itself may be queued for a deferred split (`thp_deferred_split_page`) and broken up under memory pressure. Lesson 6 showed why this makes the allocator matter.

Verify instead of assuming:

- THP in use: `AnonHugePages` in `/proc/meminfo`, and per mapping in `/proc/PID/smaps`, the per-mapping memory breakdown (reading smaps is expensive)
- THP success rate: `thp_fault_alloc` vs `thp_fault_fallback` in `/proc/vmstat`; collapse progress in `thp_collapse_alloc`
- Stalls: `compact_stall`, `compact_fail`
- hugetlb pools: `HugePages_Total/Free/Rsvd/Surp`, per size under `/sys/kernel/mm/hugepages/`; in Kubernetes a pod requests them as `hugepages-2Mi` or `hugepages-1Gi` resources
- The effect: compare the share of cycles spent on page walks before and after, `dtlb_load_misses.walk_active` divided by `cycles` with `perf stat` (the Linux profiler) on Intel (inside a virtual machine it leaves out the host's part of the walk); lesson 2 gives the AMD and Arm events. A generic miss count such as `dTLB-load-misses` says how often the data TLB missed, not what it cost. If misses fall but run time does not, the walks were already cheap, served from cached page-table entries, and huge pages bought little

```
cat /sys/kernel/mm/transparent_hugepage/enabled   # e.g. always [madvise] never
cat /sys/kernel/mm/transparent_hugepage/defrag
grep -E 'AnonHugePages|HugePages_|Hugepagesize' /proc/meminfo
grep -E 'thp_fault_alloc|thp_fault_fallback|compact_stall' /proc/vmstat
grep AnonHugePages /proc/<pid>/smaps   # one line per mapping
perf stat -e cycles,dtlb_load_misses.walk_active -p <pid> -- sleep 10   # Intel names
```
*A huge-page health check. The bracketed word is the active setting. Settings only affect future allocations, so restart the application after changing them. walk_active / cycles is the fraction of cycles with a page walk in progress.*

> **key:** Huge pages are a trade: TLB reach and shorter walks against contiguity, alignment and memory overhead. Use a hugetlbfs pool when you need certainty, THP in madvise mode when the hot regions are known, and check the counters, because both mechanisms fall back silently.

**Quiz:** A JVM's 32 GiB heap shows AnonHugePages: 0 kB in smaps. THP enabled is set to madvise and defrag to madvise. What is the most likely explanation?
A. The heap is too large for THP
B. AnonHugePages only counts hugetlbfs pages
C. khugepaged has not had time to scan 32 GiB yet
D. The JVM did not mark the heap with madvise(MADV_HUGEPAGE), so THP never applies to it

*Answer:* D. The JVM did not mark the heap with madvise(MADV_HUGEPAGE), so THP never applies to it. In madvise mode only regions marked with MADV_HUGEPAGE are eligible, at fault time or for khugepaged. An unmarked heap gets zero THP no matter how long you wait; HotSpot marks it only when started with -XX:+UseTransparentHugePages. AnonHugePages counts PMD-mapped anonymous THP, not hugetlbfs, and there is no size limit.

**Quiz:** /proc/vmstat shows thp_fault_fallback growing almost as fast as thp_fault_alloc on a host that has run for months, with defrag set to never. What does this most directly indicate?
A. Faults often find no free 2 MiB block and fall back to 4 KiB pages
B. The application calls munmap on partial huge pages
C. The hugetlb pool is exhausted
D. khugepaged is splitting pages

*Answer:* A. Faults often find no free 2 MiB block and fall back to 4 KiB pages. thp_fault_fallback counts faults that could not allocate a huge page or charge it to the process's memory control group (count it against that group's limit) and used small pages instead. With defrag=never the kernel never compacts at fault time, so a fragmented long-running host falls back often. Partial munmap shows up as thp_split_pmd, and the hugetlb pool is a separate mechanism.

**Quiz:** You run a 64 GiB database buffer pool on a dedicated host. It must always be backed by 2 MiB pages and must never be swapped. Which setup fits?
A. THP enabled=always with defrag=always
B. A hugetlb pool allocated at boot (hugepagesz=2M hugepages=N) with the database mapping it explicitly
C. THP madvise mode plus MADV_COLLAPSE at startup
D. Raise khugepaged pages_to_scan so the pool is collapsed quickly

*Answer:* B. A hugetlb pool allocated at boot (hugepagesz=2M hugepages=N) with the database mapping it explicitly. Only hugetlb gives a guarantee: pages are reserved up front, boot allocation avoids fragmentation, and hugetlb pages are not swappable. THP, including MADV_COLLAPSE, is best-effort and its pages can be swapped or split.

## Sources

- [Linux kernel docs: HugeTLB Pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)
- [Linux kernel docs: Transparent Hugepage Support](https://docs.kernel.org/admin-guide/mm/transhuge.html)
- [Linux kernel docs: Concepts overview (huge pages, compaction)](https://docs.kernel.org/admin-guide/mm/concepts.html)
- [Linux kernel docs: Hugetlbfs Reservation](https://docs.kernel.org/mm/hugetlbfs_reserv.html)
- [mmap(2), Linux man-pages (MAP_HUGETLB, MAP_HUGE_2MB)](https://man7.org/linux/man-pages/man2/mmap.2.html)
- [madvise(2), Linux man-pages (MADV_HUGEPAGE, MADV_COLLAPSE)](https://man7.org/linux/man-pages/man2/madvise.2.html)
- [Linux mm/khugepaged.c (scan defaults, max_ptes_none)](https://github.com/torvalds/linux/blob/master/mm/khugepaged.c)
- [Linux mm/huge_memory.c (THP faults, copy-on-write split)](https://github.com/torvalds/linux/blob/master/mm/huge_memory.c)
- [Linux arch/x86/include/asm/pgtable_types.h (PSE bit)](https://github.com/torvalds/linux/blob/master/arch/x86/include/asm/pgtable_types.h)
- [PostgreSQL docs: Managing Kernel Resources (Linux huge pages)](https://www.postgresql.org/docs/current/kernel-resources.html)
- [PostgreSQL docs: Resource Consumption (huge_pages)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [Redis docs: Diagnosing latency issues (transparent huge pages)](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/)
- [Intel 64 and IA-32 Architectures Optimization Reference Manual, Vol. 1 (TLB tables, STLB costs, large code pages)](https://cdrdv2.intel.com/v1/dl/getContent/671488)
- [Linux perf pmu-events: Skylake virtual-memory events (walk_active, walk_completed_*)](https://github.com/torvalds/linux/blob/master/tools/perf/pmu-events/arch/x86/skylake/virtual-memory.json)
- [Linux perf pmu-events: AMD Zen 4 memory events (TLB reloads per page size)](https://github.com/torvalds/linux/blob/master/tools/perf/pmu-events/arch/x86/amdzen4/memory.json)
- [Linux perf pmu-events: Arm Neoverse V3 TLB events (DTLB_WALK_PERCYC)](https://github.com/torvalds/linux/blob/master/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/tlb.json)
- [Ulrich Drepper: What Every Programmer Should Know About Memory (section 4.3)](https://www.akkadia.org/drepper/cpumemory.pdf)
- [Linux kernel docs: HugeTLBpage on ARM64 (sizes per granule, contiguous bit)](https://docs.kernel.org/arch/arm64/hugetlbpage.html)
- [Linux kernel docs: Tmpfs (huge= mount option)](https://docs.kernel.org/filesystems/tmpfs.html)
- [BOLT command-line reference (--hugify)](https://github.com/llvm/llvm-project/blob/main/bolt/docs/CommandLineArgumentReference.md)
- [BOLT runtime: hugify.cpp](https://github.com/llvm/llvm-project/blob/main/bolt/runtime/hugify.cpp)
- [Hunter et al.: Beyond malloc efficiency to fleet efficiency, a hugepage-aware memory allocator (OSDI 2021)](https://www.usenix.org/conference/osdi21/presentation/hunter)
- [DPDK Getting Started Guide for Linux: System Requirements (hugepages)](https://doc.dpdk.org/guides/linux_gsg/sys_reqs.html)
- [libvirt Domain XML format (memoryBacking hugepages)](https://libvirt.org/formatdomain.html)
