# Tiered memory: placing pages across DRAM, CXL and SSD

How Linux ranks DRAM and CXL into tiers, demotes cold pages, finds and promotes hot ones, what migration costs, when bandwidth beats latency, and a lab that shows pages move.

Concurrency and memory · Advanced · 9 lessons · about 128 minutes · https://devdump.katkode.com/courses/tiered-memory

Why it matters: Tiering moves pages between DRAM and CXL tiers.

Prerequisites: [CXL and memory disaggregation: far memory you can load and store](https://devdump.katkode.com/courses/cxl-memory-disaggregation.md), [Huge pages: 2 MiB and 1 GiB mappings, hugetlbfs and THP](https://devdump.katkode.com/courses/huge-pages.md)

## What you will learn

- Explain why tiering pays off only when the hot working set is served from the fast tier
- Compute a node's abstract distance and memory tier from HMAT or CDAT latency and bandwidth
- Trace how reclaim demotes a cold page to CXL and what happens when migration fails
- Explain how hint fault latency, the adaptive threshold and rate limits decide promotion
- Compare hint faults, accessed-bit scanning, DAMON and PEBS sampling by signal, cost and who pays
- Estimate what migrating pages costs in CPU and why 4 KiB pages cost more than THPs per byte
- Choose between tiering and weighted interleave when the fast tier is bandwidth-bound
- Estimate average access cost for a placement and diagnose thrashing from /proc/vmstat

## Lesson 1: Why memory is becoming a hierarchy of tiers

From the CXL course you know that CXL-attached memory shows up in Linux as a **CPU-less NUMA node**: plain load/store memory, cache-coherent, but farther away than the DRAM wired to the CPU socket. This course asks what the operating system should *do* with such a node.

The motivation is cost. The main source here is Meta's **TPP** paper, short for Transparent Page Placement (ASPLOS 2023): a kernel policy that moves pages between DRAM and CXL with no application changes, which is what *transparent* means here. In that paper, memory is a growing share of rack cost and power, and the authors measured that **55 to 80 percent** of an application's allocated memory sits idle in any two-minute window. Paying local-DRAM prices for idle bytes is waste.

**Tiered memory** treats several kinds of memory as one hierarchy and moves pages between them by how hot they are:

- **Fast tier**: DRAM attached to the CPU socket (the *local* node).
- **Capacity tier**: CXL memory, a CPU-less NUMA node that is slower but still byte-addressable.
- **Lowest tier**: swap, either compressed in RAM by **zswap** or written to an SSD.

A page is *hot* if it is accessed often, *cold* if it is not. Moving a page to a slower tier is **demotion**; moving it back up is **promotion**. Demotion happens during **reclaim**, the kernel's routine for freeing page frames when a node runs short of free memory. Without tiering, reclaim frees a frame by writing its page to swap or by dropping a clean file-cache page; lesson 3 walks through it.

**Animation: The tiers and the two directions pages move**
1. The CPU reaches both DRAM and CXL memory with ordinary loads and stores. CXL is just a NUMA node with no CPUs, so no code changes are needed to use it.
2. When DRAM fills up, reclaim can migrate cold pages to the CXL node instead of swapping them. They stay byte-addressable; an access just costs more.
3. Pages that turn hot while sitting on CXL are 'trapped'. Promotion moves them back to DRAM so the hot working set is served locally.
4. Below CXL sits swap. zswap compresses pages into a RAM pool; when the pool hits its limit it writes the oldest entries to the SSD swap device.
5. The crucial difference: a page on CXL is still mapped and read in place by a load. A swapped page is unmapped, so touching it takes a page fault and a whole-page read before the load can finish.

How big are the gaps? The TPP paper (Figure 2) gives rough ranges: CPU-attached main memory 80 to 140 ns, CXL memory 170 to 250 ns, and SSD 10 to 40 microseconds. It summarizes CXL as adding about 50 to 100 ns over normal DRAM, similar to a remote socket on a dual-socket server. So CXL is roughly 2x DRAM when directly attached (a switch or pooling adds more), while an SSD is about 100x to 400x.

A simple model makes the stakes concrete. Let $h$ be the fraction of memory accesses served from the fast tier. If a DRAM access costs $L_f$ and a CXL access costs $L_s$, the average cost of an access that misses the CPU caches is:

$$
\bar{L} = h\,L_f + (1-h)\,L_s
$$
*A first-order model with unloaded latencies: it ignores bandwidth limits, queueing (a busy DRAM tier gets slower, see lesson 8) and the cost of migrating pages (lesson 6).*

**Animation: Average memory latency vs fraction served locally**
1. With DRAM at 100 ns and CXL at 200 ns (values inside the paper's ranges), the average falls in a straight line as more accesses hit DRAM.
2. TPP's Web1 workload on default Linux served only 22% of accesses locally: 0.22 x 100 + 0.78 x 200 = 178 ns. With TPP, 90% were local: 110 ns.
3. Slide CXL latency to 250 ns. At 22% local the average rises from 178 to 217 ns, at 90% only from 110 to 115 ns (the dots still mark the 200 ns values). Good placement makes the slow tier's speed matter less.

> **key:** Tiering wins only if the *hot* pages live in the fast tier. The capacity of each tier matters less than the fraction of accesses it serves. Everything in this course is machinery for keeping $h$ high cheaply. The one exception, a fast tier so busy that its queues make it slower than CXL, is lesson 8.

Why not let Linux handle it as a plain NUMA node? Default Linux allocates on the local node first and falls back to the CXL node when local memory is full. TPP found that whatever lands on CXL tends to stay there. Web1 is one of the paper's production workloads: a web-serving service built on the HipHop Virtual Machine (HHVM), Meta's runtime for PHP and Hack code. In Web1, file cache (the page cache: file contents kept in RAM) filled DRAM during startup, later heap (*anonymous*) allocations spilled to CXL and stayed, and throughput dropped 16.5% versus all-local. With TPP the drop was 0.5%; both runs used the other socket's memory standing in for CXL.

**Or let the hardware place data.** Some platforms tier below the OS. Intel Optane persistent memory in **Memory Mode** made DRAM a [direct-mapped write-back cache](https://arxiv.org/abs/1903.05714) with 64-byte lines, run by the memory controller; the OS saw only one larger pool of volatile memory. In **App Direct** mode the modules appeared as separate persistent memory with no DRAM cache. Intel **Flat Memory Mode** on Xeon 6 does it for CXL with a 1:1 DRAM to CXL ratio and [exclusive placement](https://www.usenix.org/system/files/osdi24-zhong-yuhong.pdf): a line lives in one tier, so software sees both capacities, and a miss swaps the line into DRAM. Neither needs this course's hotness tracking or migration, and both work per cache line. The costs: no policy control, conflict misses in a direct-mapped cache, and with Optane's inclusive cache the DRAM added no capacity. Zhong et al. (OSDI 2024) found more than 82% of 115 workloads within 5% of all-DRAM, with outliers up to 34%.

**Predict:** The paper's Cache1 and Cache2 are two instances of Meta's distributed in-memory object cache, which sits between the web servers and the databases. The paper ran them with only 1 GB of DRAM per 4 GB of CXL (a 1:4 ratio). Can any placement policy reach all-DRAM speed there?

*Answer:* Not if the hot working set is bigger than DRAM: the paper chose 1:4 as a stress test where only part of the hot set fits. Placement still matters a lot. For Cache1, default Linux let file cache fill DRAM, 85% of anonymous pages were trapped on CXL and throughput fell 14%. TPP promoted 97% of the hot anonymous pages within a minute by pushing less latency-sensitive file pages down. Placement chooses *which* pages get DRAM; it cannot make a hot set fit.

**Quiz:** A service has 200 GB allocated, of which 40 GB is touched every few seconds and the rest is idle for minutes. Which configuration best fits tiered memory?
A. 64 GB DRAM and 160 GB CXL, with the OS demoting idle pages to CXL
B. 160 GB DRAM and 40 GB CXL, so hot pages are guaranteed to fit
C. 200 GB of CXL only, since CXL is cheaper per GB
D. 64 GB DRAM and 160 GB of SSD swap, since swap is cheapest

*Answer:* A. 64 GB DRAM and 160 GB CXL, with the OS demoting idle pages to CXL. The hot 40 GB fits in 64 GB of DRAM with headroom, and idle pages go to cheaper CXL where they remain directly addressable. All-CXL puts hot data 2x farther away, and swap-only makes every access to a cold page a fault plus an SSD read.

**Quiz:** Using the model with DRAM 100 ns and CXL 200 ns, what fraction of accesses must hit DRAM to get an average of 120 ns?
A. 60%
B. 90%
C. 80%
D. 96%

*Answer:* C. 80%. 120 = 100h + 200(1 minus h) = 200 minus 100h, so h = 0.8. Each 1% of accesses moved to CXL adds 1 ns here.

## Lesson 2: How Linux ranks nodes into tiers: abstract distance

Before the kernel can demote or promote, it must know which nodes are fast and which are slow. Plain NUMA distance (the SLIT, System Locality Information Table, the firmware table from the NUMA course that gives a relative distance for every pair of nodes) cannot answer this: it describes how far a node is, not what kind of memory it holds. A CXL node and a remote-socket DRAM node may look equally far.

This machinery predates CXL. In the device-dax pull for Linux 5.1, the kernel gained a way to hand persistent memory (Intel Optane) to the page allocator as ordinary "System RAM" through the **dax kmem** driver, for users who wanted it as extra volatile memory. The patch series "Migrate Pages in lieu of discard" (merged for Linux 5.15) then let reclaim move pages to that slower node instead of dropping them; its cover letter talks about DRAM paired with persistent memory. The explicit memory tiers below arrived in Linux 6.1. CXL memory set up by the kernel's CXL driver reuses the same path: it is onlined through dax kmem, which is why a CXL node with no performance data gets a fixed DAX default adistance, five times DRAM's.

Linux groups nodes into **memory tiers** in `mm/memory-tiers.c`. Each node gets an **abstract distance** (adistance): a number where smaller means faster. Nodes whose adistance falls in the same chunk of 128 share a tier. Tiers appear in sysfs as `/sys/devices/virtual/memory_tiering/memory_tierN/nodelist`, where a smaller N is a faster tier.

Where does adistance come from? Firmware describes memory performance: ACPI **HMAT** (Heterogeneous Memory Attribute Table) for platform memory and **CDAT** (Coherent Device Attribute Table) for CXL devices. Linux exports the rated numbers per node under `/sys/devices/system/node/nodeY/access0/initiators/` as `read_latency`, `write_latency` (nanoseconds) and `read_bandwidth`, `write_bandwidth` (MiB/s). An **initiator** is a node whose devices issue memory requests, such as CPUs or a GPU. Access class 0 (`access0`) holds the numbers for the best-performing initiator of any kind; access class 1 (`access1`) counts only CPU initiators. For adistance the kernel uses the numbers for the nearest CPU initiator (access class 1, under `access1/initiators/`), relative to the CPU-attached DRAM nodes:

$$
\text{adist} = 576 \times \frac{L_r + L_w}{L_r^{\text{dram}} + L_w^{\text{dram}}} \times \frac{B_r^{\text{dram}} + B_w^{\text{dram}}}{B_r + B_w}
$$
*In words: adistance is 576, times the node's read plus write latency divided by DRAM's, times DRAM's read plus write bandwidth divided by the node's. From mt_perf_to_adistance(): proportional to latency, inversely proportional to bandwidth. 576 is MEMTIER_ADISTANCE_DRAM.*

Why 576? The header defines `MEMTIER_CHUNK_SIZE` as 128 and the DRAM default as $4 \times 128 + 64 = 576$. So default DRAM sits in the middle of chunk 4 (adistance 512 to 639) and becomes `memory_tier4`. The 64 offset lets a device that is slightly faster than DRAM still land in the same tier, and the comment in `memory_tier_init()` notes there is room for 4 faster tiers below it.

**Animation: Mapping adistance to a memory tier (chunks of 128)**
1. Five hypothetical nodes. The reference DRAM node has read and write latency 100 ns and 100,000 MiB/s each way. We compute each node's adistance from its rated numbers (illustrative values, not a real product).
2. Reference DRAM: both ratios are 1, so adistance = 576, tier 576 / 128 = 4 (rounded down).
3. A slightly faster node (90 and 95 ns, 110,000 MiB/s each way): 576 x 185/200 = 532, then x 200,000/220,000 = 483. Chunk 384 to 511, so tier 3: a faster tier than DRAM.
4. CXL A at 170 ns and 64,000 MiB/s each way: 576 x 340/200 = 979, then x 200,000/128,000 = 1529. Tier 11. Note that lower bandwidth pushes it down just as much as higher latency.
5. CXL B (200 ns, 50,000 MiB/s) lands at 2304, tier 18. CXL C (250 ns, 30,000 MiB/s) lands at 4800, tier 37. Each distinct tier becomes one level of the hierarchy.

Two rules then follow from the tier list, both in `establish_demotion_targets()`:

1. **Demotion targets**: each node's *preferred* targets are the nodes of the *next lower* tier with the smallest NUMA distance (ties are all kept; one is picked at random). If the preferred node has no free frame, the allocation falls back to any node in any lower tier.
2. **Top tier**: walking up from the slowest tier, the first tier that contains a node with CPUs marks the top. Every tier at or above it is top tier, and promotion only happens from lower tiers into it.

**Animation: Demotion chain on a two-socket box with two CXL devices**
1. Both DRAM nodes compute adistance 576 and join memory_tier4. Both CXL nodes (same device type) land in memory_tier11.
2. Each DRAM node demotes to the lower-tier node with the smallest NUMA distance: node 0 to node 2, node 1 to node 3. Tier 4 contains CPUs, so it is the top tier.
3. The CXL nodes are in the lowest tier, so they have no demotion target. When they are under pressure, normal reclaim applies: swap (or zswap) or dropping clean file pages.

> **warn:** Tiers are not the same as NUMA distance. A remote-socket DRAM node is far, but it has CPUs and DRAM-class performance, so it sits in the top tier and is never a demotion target for the other socket. Only slower memory types form lower tiers.

**Predict:** A CXL device reports exactly DRAM's latency but half its bandwidth. Which tier does it land in?

*Answer:* adist = 576 x 1 x 2 = 1152, and 1152 / 128 = 9, so `memory_tier9`, a lower tier than DRAM's tier 4. The formula treats halving bandwidth exactly like doubling latency, so this device is a demotion target even though each individual access is as fast as DRAM.

**Quiz:** A CXL device is onlined through the dax kmem driver, but firmware provides no HMAT or CDAT performance data. Which tier does its node join?
A. memory_tier4, DRAM's tier
B. memory_tier22
C. memory_tier18
D. memory_tier37

*Answer:* B. memory_tier22. drivers/dax/kmem.c starts from MEMTIER_DEFAULT_DAX_ADISTANCE (5 x 576 = 2880) and only overrides it if a performance-based algorithm can compute one. 2880 / 128 = 22.5, so tier 22. Memory the firmware lists as normal memory at boot, instead of handing it to dax kmem, starts from the DRAM default of 576 and, on kernels before 6.10, shares tier 4 with DRAM.

**Quiz:** Why does the kernel compute a single *top tier* boundary instead of letting every node promote to any faster node?
A. Because pages can only migrate between nodes in adjacent tiers
B. Because sysfs can only show one tier
C. Because the top tier is always exactly one node
D. Because memory near CPUs is where hot pages should end up; promoting between DRAM nodes is NUMA balancing's normal job, not tiering

*Answer:* D. Because memory near CPUs is where hot pages should end up; promoting between DRAM nodes is NUMA balancing's normal job, not tiering. Tier promotion moves hot pages out of slow, CPU-less memory into memory that has CPUs. Between two DRAM nodes, ordinary NUMA balancing moves pages toward the CPU that uses them. The top-tier boundary separates the two cases (node_is_toptier()).

## Lesson 3: Demotion: reclaim that migrates instead of swapping

Recall how Linux reclaims memory. Each zone has watermarks `min`, `low` and `high`. When free pages drop below `low`, the background thread **kswapd** wakes and reclaims until free pages are back above `high`. If free pages hit `min`, allocating threads must reclaim synchronously (**direct reclaim**), which stalls them. The gap between watermarks is set by `vm.watermark_scale_factor`, default 10. Its unit is one ten-thousandth of the node's memory, so 10 means 10 / 10,000 = 0.1%.

Reclaim picks victims from LRU lists. Linux keeps separate lists for anonymous pages (heap, stack) and file-cache pages, each split into an *active* (recently used) and an *inactive* (candidates) list. Without tiering, an inactive anonymous page must be written to swap and an inactive clean file page is dropped. Kernels using the multi-gen LRU (`/sys/kernel/mm/lru_gen/enabled`) sort pages into generations instead of two lists, but evicted pages still pass through the same `shrink_folio_list()`, so demotion works the same way.

**Demotion** changes the last step. With `/sys/kernel/mm/numa/demotion_enabled` set to 1, reclaim on a node that has a lower tier first tries to *migrate* each victim to the demotion target (`demote_folio_list()` in `mm/vmscan.c`). A **folio** is the kernel's unit for one or more physically contiguous pages handled as a single object, so a huge page migrates as one folio. The virtual address does not change and no I/O happens, but during the move the page's page table entries (PTEs) are swapped for *migration entries*, so a thread that touches it waits until the copy finishes; lesson 6 shows the steps and their cost. The kernel docs for CXL say the same thing: with demotion enabled, vmscan prefers distant NUMA nodes to swap or zswap when capacity is available.

**Animation: One reclaim pass on node 0 with demotion enabled**
1. Node 0 (DRAM) is below its low watermark. Pages A to D were used recently; E to H have not been touched since they moved to the inactive list.
2. kswapd scans the inactive list. E, F and G are unreferenced, so they become reclaim victims. H was referenced since the last scan, so it is spared and moved to the active list (not drawn in later scenes).
3. Because demotion is enabled and node 2 is node 0's target, the victims are migrated with an asynchronous page migration. No I/O, and the virtual addresses do not change; each page is briefly locked while it is copied.
4. Migration failed for G. Common causes: an extra reference, for example the page is pinned for DMA or under I/O, or no lower-tier node has a free frame. The fallback is normal reclaim: swap if anonymous, drop if clean file cache.
5. Node 0 regained three frames for new allocations. E and F are still one load away; G will cost a major page fault and an I/O if it is touched again.

> **tip:** Demotion counts as reclaim from the fast node's point of view: `nr_reclaimed += nr_demoted` in `shrink_folio_list()`. You can watch it in `/proc/vmstat` as `pgdemote_kswapd`, `pgdemote_direct`, `pgdemote_khugepaged` and `pgdemote_proactive`. There is one counter per reclaim path: kswapd, direct reclaim, khugepaged (the thread that collapses small pages into huge pages), and proactive reclaim requested ahead of need, for example through a cgroup's `memory.reclaim` file.

TPP added a second idea: keep **headroom** on the fast node. If kswapd stops as soon as free memory reaches `high`, a burst of new allocations (often short-lived, hot request data) quickly drives the node back below `low` and the overflow lands on CXL. TPP decouples the two decisions: reclaim keeps demoting until a higher *demotion watermark* is reached, while allocations only need the normal *allocation watermark*. In the paper this was a sysctl `demote_scale_factor` with an empirical default of 2% of node capacity.

Upstream Linux has an equivalent: a fourth watermark, `promo`, set one more gap above `high` (`setup_per_zone_wmarks()` in `mm/page_alloc.c`). When `kernel.numa_balancing` (the sysctl that turns on NUMA balancing, whose memory-tiering mode lesson 4 covers) has the memory-tiering bit set, kswapd balances a node to the `promo` watermark instead of `high` (`pgdat_balanced()` in `mm/vmscan.c`), so the fast tier keeps room for promotions and bursts.

**Animation: Free memory on a 64 GiB DRAM node versus watermarks**
1. Simplified: watermark gaps of 0.1% of 64 GiB = 16,777 pages = 65.5 MiB each (default scale factor; real min depends on min_free_kbytes). Shown above an assumed min of 100 MiB.
2. An allocation burst drops free memory below low. kswapd wakes.
3. Without tiering mode, kswapd sleeps once free memory passes high. The next burst arrives with only about 69 MiB of slack before low (a little over one gap, since kswapd overshoots high slightly).
4. With memory tiering enabled, kswapd keeps demoting until free memory passes promo, leaving a whole extra gap of headroom for bursts and for incoming promotions.

**Predict:** A workload's hot set is 70 GiB, and the DRAM node is 64 GiB. You turn on demotion and the memory-tiering mode. What happens over time?

*Answer:* Thrashing. Reclaim must demote some hot pages because nothing colder is left, and promotion keeps pulling them back, so pages ping-pong between tiers and burn bandwidth on migration. TPP's paper warns that if the frequently accessed set exceeds the local node, aggressive reclamation will thrash hot memory across NUMA nodes. Tiering cannot fix a hot set larger than the fast tier.

> **warn:** Demotion does not follow normal memory policies. The source comment says it ignores mempolicy, and in Linux 6.15 and earlier it also ignored `cpuset.mems_allowed`, the set of memory nodes that a cgroup's cpuset controller allows its processes to use. Newer kernels filter demotion targets by the cgroup's allowed nodes, but shared memory such as libc can still be demoted outside them. The sysfs ABI says not to enable it on systems that need strict cpuset placement guarantees.

**Quiz:** With demotion enabled, reclaim on the DRAM node selects an inactive anonymous page and the CXL node has free space. What happens to the page?
A. It is compressed into zswap first, then moved to CXL
B. It is migrated to the CXL node and stays mapped; the process can still read it with a normal load
C. It is written to the swap device and its CXL copy is kept as a cache
D. It is dropped and re-read from disk on the next access

*Answer:* B. It is migrated to the CXL node and stays mapped; the process can still read it with a normal load. Demotion is a page migration: same contents, new physical frame on the lower tier, page tables updated. Only if migration fails does the page fall back to ordinary reclaim (swap or zswap).

**Quiz:** Why does TPP keep reclaiming past the normal high watermark on the fast node?
A. To reduce the number of pages on the CXL node
B. Because reclaim is cheaper when done in larger batches
C. To make room for short-lived hot allocations and incoming promotions so they land in DRAM instead of spilling to CXL
D. To keep the inactive list empty

*Answer:* C. To make room for short-lived hot allocations and incoming promotions so they land in DRAM instead of spilling to CXL. New allocations go to CXL only when the local node is short of free pages. Headroom keeps those bursts local, and promotions need free local frames too. Upstream implements this with the promo watermark.

## Lesson 4: Promotion: hint-fault latency, thresholds and rate limits

Demotion handles cold pages in DRAM. The harder problem is the reverse: noticing that a page *on CXL* has become hot. The CPU's cache misses to CXL do not tell the kernel which pages they hit. Linux needs a cheap way to sample accesses.

The mechanism is borrowed from **NUMA balancing**. Periodically, a task's page tables are scanned and some pages are made inaccessible (set to `PROT_NONE`, the protection value that allows no access at all), by default 256 MB per scan step. The next access to such a page takes a minor fault (a fault the kernel resolves without any disk I/O), the **NUMA hint fault**; only memory mapped into a process can take one, so file data reached only through read() is never promoted this way. The handler learns which CPU touched which page, restores access, and may migrate the page. Setting `kernel.numa_balancing` to 2 (`NUMA_BALANCING_MEMORY_TIERING`) uses the same unmap-and-fault trick to place hot pages in fast memory; 3 enables both behaviors. This is one of three ways to find hot pages, and it has a cost: every sample is a minor fault taken on the application's own thread. Lesson 5 compares it with accessed-bit scanning and hardware sampling.

In tiering mode, how does a single fault tell the kernel a page is *hot*? When the scanner protects a slow-tier page it records the scan time in the page. When the fault arrives, the kernel computes the **hint fault latency**: fault time minus scan time. A hot page is touched soon after it was protected; a cold page waits a long time. Pages whose latency is below a threshold (default 1000 ms, `sysctl_numa_balancing_hot_threshold`) are promotion candidates.

**Animation: Promoting a page from CXL via a hint fault**
1. At t = 0 ms the scanner walks the task's address space and marks a range PROT_NONE. For pages on the CXL node it also stores the scan time.
2. At t = 40 ms the app loads from page P. The PTE is not accessible, so the CPU raises a fault.
3. Latency = 40 minus 0 = 40 ms, below the 1000 ms threshold, and the promotion rate limit is not exceeded. P is a candidate.
4. The page is migrated to the DRAM node of the faulting CPU and the PTE is made accessible again. Future loads hit DRAM.
5. A second page Q, protected in the same scan, is not touched until t = 4000 ms. Its latency of 4000 ms is above threshold, so it stays on CXL.

Two refinements keep this from doing harm:

- **Free space shortcut**: if the fast node has plenty of free memory (more than the `promo` watermark plus `max(1 GiB, node size / 16)`), any faulting slow page is promoted with neither the threshold check nor the rate limit (recent kernels count these in `pgpromote_candidate_nrl`, not `pgpromote_candidate`). For a 64 GiB DRAM node that margin is 4 GiB.
- **Rate limit**: `kernel.numa_balancing_promote_rate_limit_MBps` caps promotion per node. The default in the source is 65536 MB/s, effectively unlimited; the kernel docs suggest under one tenth of the slow memory's write bandwidth.

The threshold is not fixed. Every `numa_balancing_scan_period_max` (60,000 ms by default), `numa_promotion_adjust_threshold()` compares how many candidates appeared against what the rate limit would allow over that window, and nudges the threshold by one sixteenth of twice the default (125 ms), keeping it between 125 ms and 2000 ms. The comparison uses a band around the budget: more than 110% of the budgeted candidates lowers the threshold by 125 ms, fewer than 90% raises it by 125 ms, and anything in between leaves it alone.

**Animation: Adapting the hot threshold to the rate limit**
1. Simplified from kernel/sched/fair.c. With the limit set to 1000 MB/s, the budget for one 60 s window is 256,000 x 60 = 15,360,000 candidate pages.
2. Window 1: 20,000,000 candidates, above the 16,896,000 upper band. The threshold tightens to 875 ms, so a page must be touched sooner after scanning to count as hot.
3. Window 2: 18,000,000, still above the band. Threshold 750 ms.
4. Window 3: 16,000,000 is inside the band (13,824,000 to 16,896,000). No change; the system has found a threshold that matches the budget.
5. Window 4: the workload calms to 10,000,000 candidates, below the lower band. The threshold loosens to 875 ms, then to 1000 ms, and on toward 2000 ms while it stays low.

Why so much care? TPP describes the **ping-pong** problem. Default NUMA balancing promoted a page on its first hint fault, as TPP describes it. A page touched once in a long while would be promoted, fill scarce DRAM, become the coldest page there, and be demoted again, wasting migration bandwidth in both directions. TPP's fix was to promote only pages already on the *active* LRU list: on the first fault an inactive page is just marked accessed and moved to the active list, and only a second fault promotes it. Upstream reached the same goal with the hint-fault-latency test and the adaptive threshold above.

> **key:** Promotion needs two signals: *is this page hot* (recency of access) and *can we afford to move it* (free space, rate limit). Missing either one turns tiering into a migration storm.

> **tip:** Huge pages from the prerequisite course move as one unit. A 2 MiB transparent huge page (THP) is a single folio of 512 base pages, and the rate limiter counts all 512 (`folio_nr_pages()`). TPP also notes that production apps keep code and hot pools in pre-allocated 2 MB and 1 GB pages that should never be demoted.

**Predict:** In tiering mode, why does the scanner bother protecting pages that already sit on DRAM?

*Answer:* With mode 2 alone, it does not: the scan code skips pages on top-tier nodes when the normal NUMA balancing bit is off (`mm/mempolicy.c`). With mode 3 they are scanned again, for ordinary cross-socket balancing. TPP made the same choice, limiting sampling to CXL nodes because hint faults on local pages cost overhead with nothing to promote. Fewer protected pages means fewer minor faults on the hot path.

**Quiz:** A CXL page was protected at t = 2000 ms and the app touches it at t = 3500 ms. The current threshold is 1000 ms and DRAM is nearly full. What happens?
A. It is promoted because any hint fault on a CXL page triggers promotion
B. It stays on CXL because its hint fault latency, 1500 ms, is not below the 1000 ms threshold
C. It is promoted because 3500 ms is greater than the threshold
D. It is demoted to swap

*Answer:* B. It stays on CXL because its hint fault latency, 1500 ms, is not below the 1000 ms threshold. Latency is fault time minus scan time: 3500 minus 2000 = 1500 ms, which is not below 1000 ms. Only with plenty of free DRAM (the free-space shortcut) would the threshold be skipped.

**Quiz:** After you lower numa_balancing_promote_rate_limit_MBps, what does the kernel do to the hot threshold over the next windows?
A. Raises it, so more pages qualify
B. Lowers it step by step, so only pages touched sooner after scanning qualify
C. Leaves it unchanged; the rate limit only drops excess promotions
D. Resets it to 1000 ms every window

*Answer:* B. Lowers it step by step, so only pages touched sooner after scanning qualify. A lower limit shrinks ref_cand. If candidates exceed 110% of that, the threshold drops by 125 ms per window (to a floor of 125 ms), so the candidate stream shrinks to match the budget instead of being cut off at random.

## Lesson 5: Finding hot pages: hint faults, accessed bits and hardware sampling

Say eight pages sit on CXL and two of them are hot. You can find the two in three ways: make the next access trap into the kernel (a hint fault, lesson 4), read a bit that the memory management unit (MMU) sets on every access (the Accessed bit), or ask the CPU to report the addresses of a sample of its loads (hardware sampling). Each gives a different signal at a different price, and each pays it on a different thread. DAMON in the kernel uses the second; the research systems HeMem and Memtis use the third.

**Hint faults**, recapped: the scanner protects pages, and the fault time minus the scan time measures recency exactly for each page. The price is that every sample is a minor fault on the application's own thread, and a promotion then runs inside that fault handler (`do_numa_page()` calls `migrate_misplaced_folio()` in `mm/memory.c`). The Memtis paper (SOSP 2023) puts it as: tracking memory access using page faults incurs high latency on the critical path.

**The Accessed (A) bit**: each page table entry has a bit that the MMU sets when the page is used. Software clears it, waits, and checks whether it came back. Reclaim's LRU aging already does this. **Idle page tracking** (`CONFIG_IDLE_PAGE_TRACKING=y`) exposes it to user space in `/sys/kernel/mm/page_idle/bitmap`: one bit per physical page, in 8-byte words, so the page at page frame number (PFN) $i$ is bit $i \bmod 64$ of word $\lfloor i/64 \rfloor$. Writing a 1 marks a page idle (writes are OR-ed in); any later access clears it. To find your pages' PFNs, read `/proc/<pid>/pagemap`: one 64-bit entry per virtual page, PFN in bits 0 to 54. Since Linux 4.2 the PFN reads as zero without CAP_SYS_ADMIN, because PFNs help Rowhammer attacks (flipping bits in a DRAM row by rapidly reading the rows next to it).

```
// idle.c: which pages of a buffer were touched in 1 s? Run as root.
#include <fcntl.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <unistd.h>
#define N 16384                        /* 64 MiB of 4 KiB pages */

int main(void) {
    char *buf = aligned_alloc(4096, (size_t)N * 4096);
    madvise(buf, (size_t)N * 4096, MADV_NOHUGEPAGE); /* idle bit is per head page for THP */
    memset(buf, 1, (size_t)N * 4096);   /* fault every page in */
    int pm = open("/proc/self/pagemap", O_RDONLY);
    int bm = open("/sys/kernel/mm/page_idle/bitmap", O_RDWR);
    if (pm < 0 || bm < 0) { perror("open"); return 1; }
    uint64_t *pfn = malloc(N * sizeof *pfn), e, one;
    for (int i = 0; i < N; i++) {      /* virtual page to PFN, bits 0-54 */
        off_t vpn = (uintptr_t)(buf + (size_t)i * 4096) / 4096;
        pread(pm, &e, 8, vpn * 8);
        pfn[i] = e & ((1ULL << 55) - 1);
        one = 1ULL << (pfn[i] % 64);    /* writes are OR-ed into the bitmap */
        pwrite(bm, &one, 8, pfn[i] / 64 * 8);
    }
    for (int i = 0; i < N / 4; i++)    /* the workload: touch a quarter */
        buf[(size_t)i * 4096]++;
    sleep(1);
    int touched = 0;
    for (int i = 0; i < N; i++) {
        pread(bm, &e, 8, pfn[i] / 64 * 8);
        touched += !((e >> (pfn[i] % 64)) & 1);  /* idle bit cleared */
    }
    printf("touched %d of %d pages\n", touched, N);
}
```
*It needs Linux with /proc and /sys. Run it as root with CONFIG_IDLE_PAGE_TRACKING=y. It marks 16,384 pages idle, touches the first quarter, and counts cleared idle bits, so expect at least 4,096 touched.*

Two limits follow from the design. One bit per interval gives *recency*, not *frequency*: a page touched once and a page touched a million times look the same. And the work grows with memory size. HeMem's authors (SOSP 2021) measured that checking accessed bits over terabytes of base pages takes on the order of seconds, and that such long scans *overestimate* the hot set because most bits are found set by the time the scan ends. They also list the TLB shootdowns that come with clearing bits as part of the cost (lesson 6 explains shootdowns).

**DAMON** (Data Access MONitor) bounds that cost by sampling regions instead of pages. It groups adjacent pages assumed to have similar access frequency into a **region**. Every *sampling interval* it picks one random page per region, clears that page's A bit, checks it one interval later, and if it was set adds one to the region's counter `nr_accesses`. Every *aggregation interval* it reports and resets the counters, merges adjacent regions with similar counts, and splits each region in two or three if the total stays under the maximum. Defaults are 5 ms sampling and 100 ms aggregation (the docs recommend keeping that 1/20 ratio), and the minimum number of regions must be 3 or more. A kernel thread, **kdamond**, does the work.

The payoff in numbers: 1 TiB holds 268,435,456 pages of 4 KiB. A full A-bit scan touches every one of them. DAMON with at most 1,000 regions checks at most 1,000 pages per sampling interval, whatever the memory size. The cost is accuracy: the result is only as good as the assumption that pages in a region behave alike.

**Animation: One DAMON region splitting until the hot pages stand out**
1. Pages 0 and 1 are touched every interval; the rest never. As one region, DAMON checks one random page per interval: expected nr_accesses is 20 x 2/8 = 5 of 20. One simulated run (seed 7) gave 10.
2. The region looks lukewarm, so a policy might move all eight pages or none. The counter is noisy too: 5 expected, 10 seen. Mixed regions are where DAMON loses accuracy.
3. Aggregation ends and A splits into B (pages 0 to 3) and C (4 to 7). Next window: B expects 20 x 2/4 = 10 (the run gave 14), C gives 0.
4. B splits into D (pages 0 and 1) and E (2 and 3). D scores 20 of 20, E scores 0. The hot pages are now found exactly.
5. E and C are adjacent with equal counts, so they merge into one cold region F (simplified: real DAMON also caps a merged region at total size divided by the minimum region count, at least 3). The budget is spent where access differs.

How much does the region assumption cost in practice? The Memtis paper ran DAMON on SPEC's 654.roms (Figure 1). With 5 ms sampling and 10 to 1,000 regions it used 2.15% CPU but lumped pages with different frequencies together. With 500 ms sampling and 10,000 to 20,000 regions it used 3.18% but could not tell regions apart. Only 5 ms with 10,000 to 20,000 regions was accurate, at 72.85% CPU.

DAMON can also act. **DAMOS** (DAMON-based Operation Schemes) applies an *action* to regions that match an *access pattern* (ranges of size, `nr_accesses` and age). Two actions are tiering: `migrate_hot` and `migrate_cold`, which move matching regions to a `target_nid`. A *quota* caps how many bytes per interval an action may touch, and a *quota goal* auto-tunes that quota toward a metric such as `node_mem_used_bp` or `node_mem_free_bp`, a node's used or free memory in basis points (1 bp = 1/10,000).

**Animation: samples/damon/mtier.c: tiering built from two DAMOS schemes**
1. The sample module starts two DAMON contexts on physical addresses (paddr). One samples node 1, the other node 0. Both auto-tune their intervals toward 4% observed accesses, with sampling kept between 5 ms and 10 s.
2. Context 1 matches regions on node 1 with nr_accesses of at least 1 and runs migrate_hot to node 0, at most 200 MiB per second.
3. Context 2 matches regions on node 0 with nr_accesses of 0 and runs migrate_cold to node 1, also capped at 200 MiB per second.
4. Quota goals close the loop: promote harder while node 0 is below 9970 bp (99.7%) used; demote harder while node 0 has under 50 bp (0.5%) free. Both are module parameters.

**Hardware sampling**: Intel's PEBS (Processor Event-Based Sampling) and AMD's IBS (Instruction-Based Sampling) make the CPU write a record, including the data address, for one in every N chosen events such as loads that miss the last-level cache. No faults and no page-table walks, and repeated samples of the same page give *frequency*. **HeMem** samples NVM loads, DRAM loads and all stores about once per 5,000 accesses on a separate thread, counts per huge page, and halves every count when any page reaches 18 samples (cooling).

**Memtis** runs a kernel thread, ksampled, that keeps its own CPU use under 3% by adapting the sampling period. It keeps a histogram of pages by access count in 16 bins of exponential width (bin $n$ covers counts $[2^n, 2^{n+1})$). To set the hot threshold it walks from the hottest bin down, adding bins while their total still fits in the fast tier (Algorithm 1). If that hot set is at most 90% of the fast tier, the next bin is *warm* and its pages are left where they are. Memtis also splits huge pages whose subpages are accessed unevenly. The paper reports up to 169.0% over prior systems, and up to 33.6% over the best of them.

**Animation: Memtis-style threshold from a toy histogram (12 GB fast tier)**
1. Toy numbers, 8 bins instead of 16: GB of pages per access-count bin. Higher bins are hotter. The fast tier holds 12 GB.
2. Walk down from bin 7: 1, then 3, 6, 10 GB. Adding bin 3 would make 16 GB, over 12, so the hot threshold is bin 4 and the hot set is 10 GB.
3. 10 GB is not above 0.9 x 12 = 10.8 GB, so bin 3 becomes warm: those 6 GB stay wherever they are. Bins 0 to 2 are cold and go to the capacity tier.
4. Cooling halves every count. With exponential bins that is a shift one bin left, so no rescan is needed. Recomputed: hot from bin 3, bin 2 warm, bins 0 and 1 cold.

Side by side:

- **Hint faults** (TPP, upstream NUMA balancing): recency, exact per page. Cost grows with pages scanned and pages touched; the application thread pays in faults.
- **A-bit scanning** (idle page tracking, reclaim aging): recency, one bit per interval. Cost grows with memory size; a kernel or user scanner thread pays, plus TLB flushes.
- **DAMON regions**: frequency per region. Cost is bounded by the number of regions; kdamond pays. Precision depends on how uniform each region is.
- **PEBS/IBS** (HeMem, Memtis): frequency, exact addresses even inside a huge page. Cost grows with the sampling rate; a sampling thread pays. Needs CPU support; HeMem and Memtis are research code outside the mainline kernel.

> **key:** Every hotness signal is a sample. Choose by which question you need answered (recently touched, or touched often), how the cost scales with memory size, and whose thread pays for it.

**Quiz:** A 2 TiB in-memory cache has a 50 GB hot set on a DRAM plus CXL machine running a mainline kernel. You may spend about 1% of the CPU on tracking. Which approach fits best?
A. Hint faults over the whole address space with a short scan period, so every page's recency is exact
B. Mark all 2 TiB idle through idle page tracking every second and count cleared bits
C. DAMON on physical addresses with a bounded number of regions and DAMOS migrate_hot/migrate_cold with quotas
D. PEBS with a sample taken on every load so no access is missed

*Answer:* C. DAMON on physical addresses with a bounded number of regions and DAMOS migrate_hot/migrate_cold with quotas. Region sampling keeps the cost bounded by the region count, not by 2 TiB (536,870,912 pages), and quotas cap the migration work. Short-period hint faults put faults on the cache's own threads; a full idle-bit pass over 2 TiB every second costs work proportional to memory; and sampling every load is no longer sampling.

**Quiz:** Why does DAMON's adaptive split and merge matter for tiering decisions?
A. Because a region that mixes hot and cold pages reports an in-between count, so splitting is what separates the hot pages from the cold
B. Because merging regions makes the A bit more accurate
C. Because DAMON can only migrate whole regions of exactly 2 MiB
D. Because splitting reduces the number of pages DAMON checks

*Answer:* A. Because a region that mixes hot and cold pages reports an in-between count, so splitting is what separates the hot pages from the cold. DAMON checks one page per region, so a mixed region of 2 hot and 6 cold pages looks like 5 of 20: lukewarm. Splitting where counts differ and merging where they agree spends a fixed region budget where access actually varies. Splitting increases checks, not reduces them.

## Lesson 6: What moving a page costs: migration step by step

In lesson 3, page E moved from DRAM to CXL and kept its virtual address. That sentence hides real work. For a moment the page belongs to no one: the kernel must stop every thread from writing it, copy it, repoint every mapping, and make every CPU forget the old translation. This lesson walks those steps from the kernel's page migration document, then turns them into a cost model.

A migration starts by taking the folio off its LRU list with `folio_isolate_lru()`, which also raises its reference count so it cannot be freed mid-move, and by allocating a destination folio on the target node. Demotion allocates with `GFP_NOWAIT` and no direct reclaim, so a full target simply fails; promotion allocates on the target DRAM node. Then `migrate_pages()` does the move.

**Animation: Migrating one anonymous page**
1. Lock the old page and wait for any writeback, then lock the new page so anyone who finds it early blocks.
2. Every PTE that maps the page is replaced with a migration entry, a non-present entry that names the page. This changes PTEs, so the CPUs' cached translations must be flushed.
3. The app touches the page now. The migration entry makes it fault, and the fault handler waits until the migration entry is removed.
4. Check the reference count. If anyone else still holds a reference, back out: restore the PTEs and give up (EAGAIN). Otherwise copy the contents and flags.
5. Replace the migration entries with real PTEs pointing at the new frame, unlock both pages and put the new one on the LRU. The waiting thread retries its fault and finds the new frame.

For file pages there is one more step: the page cache (the `i_pages` tree) is locked and repointed at the new page, and the move backs out if that tree changed underneath. The reference-count check is a common place for migrations to fail. Any extra reference means someone could still read or write the old frame: a page under I/O, or a page pinned for a device. `move_pages(2)` reports this case as `-EBUSY`.

**TLB shootdown**: the huge-pages course showed that each CPU caches translations in its TLB. Once a PTE changes, a CPU that still caches the old translation could keep using the old frame, so the kernel must flush that entry on every CPU that may hold it. On x86 that means sending the other CPUs an inter-processor interrupt (IPI) and waiting for the flush. `mm/rmap.c` defers this flush "to the end of a batch of unmap operations to reduce IPIs".

That is why the kernel batches. `migrate_pages_batch()` in `mm/migrate.c` first unmaps as many folios as it can, then flushes TLBs once with `try_to_unmap_flush()`, then copies them all. A batch holds up to `NR_MAX_BATCHED_MIGRATION` pages (512 on x86-64), and batching only happens in asynchronous mode. Demotion hands reclaim's whole victim list to `migrate_pages()` asynchronously, so it batches. Promotion from a hint fault moves one folio, from inside the fault handler, on the faulting thread.

$$
\text{CPU time per second} = \underbrace{\frac{R}{S}}_{\text{folios/s}} \times \Big(o + \frac{S}{B}\Big)
$$
*R: migration rate in bytes/s. S: folio size. o: fixed cost per folio (fault or scan, locks, rmap walk, TLB flush). B: copy bandwidth. A simplified model: o and B here are assumptions, not measurements.*

**Animation: CPU time spent migrating: 4 KiB pages versus 2 MiB THPs**
1. Assume 20 GB/s copy bandwidth and 5 us of fixed cost per folio (assumptions to be measured). At 1000 MiB/s, 256,000 small pages cost 1.33 CPU-seconds per second: more than one core.
2. The same 1000 MiB/s as 500 THPs costs 0.055 CPU-seconds per second. Copying is the same bytes; the fixed cost is paid 512 times less often.
3. Even at an optimistic 1 us per folio the 4 KiB curve stays far above the THP curve. The gap is set by the per-folio overhead, not by the copy.

The worked numbers: copying 4 KiB at an assumed 20 GB/s takes 204.8 ns, and 2 MiB takes 104.9 us. Next to an assumed 5 us of fixed cost, the small page is almost all overhead, the huge page almost all copy. So a promotion rate limit in MB/s bounds memory traffic but says little about CPU: the same MB/s costs far more CPU in 4 KiB pages. Measure o on your own machine before trusting any of these figures.

Some pages cannot move at all. Kernel allocations such as page tables, `kmalloc()` memory and the memory map are unmovable. A long-term pin (`pin_user_pages()` with `FOLL_LONGTERM`, used for RDMA buffers and vfio) keeps a reference for as long as the device needs the page. The memory-hotplug docs say pinned pages cannot reside in ZONE_MOVABLE, so they are migrated off it while being pinned. CXL capacity can be onlined as ZONE_MOVABLE so it stays removable (the cxl-memory-disaggregation course covers zones and onlining), which keeps such buffers off it.

Huge pages add one twist. If no destination folio can be found for a THP, `migrate_pages_batch()` may split it and retry with its 512 base pages, counted as `thp_migration_split`. Migration from a NUMA hint fault is the exception: the source says "Large folio NUMA faulting doesn't split to retry", so a THP promotion that finds no free 2 MiB on DRAM simply fails and the THP stays on CXL.

```
# Sample twice and compare deltas.
grep -E '^(pgmigrate_success|pgmigrate_fail|thp_migration_success|thp_migration_fail|thp_migration_split) ' /proc/vmstat
```
*pgmigrate_success and pgmigrate_fail count base pages: one migrated 2 MiB THP adds 512. thp_migration_* count THPs. A THP failure bumps both thp_migration_fail and pgmigrate_fail.*

> **warn:** Misconception: "migration is a memcpy". The copy is the cheap part. Each folio also pays for isolation, locks, a reverse-map walk to find every PTE, a TLB flush that may interrupt other CPUs, and a window in which threads that touch it wait.

**Predict:** An RDMA application registered a 1 GiB buffer on DRAM with a long-term pin. The buffer goes idle and reclaim picks its pages for demotion. What happens?

*Answer:* Migration backs out: the pin is an extra reference, so the kernel cannot be sure nobody uses the old frame (for an anonymous page, the unmap step already refuses to swap the PTE of a possibly pinned page). The page goes back to the list, `pgmigrate_fail` grows, and the buffer stays on DRAM. That is the reason long-term pins are kept out of ZONE_MOVABLE: a pinned page is unmovable for as long as the pin lasts.

**Quiz:** Why is the promotion limit `numa_balancing_promote_rate_limit_MBps` given in MB/s, and why can the same MB/s cost far more CPU with 4 KiB pages than with THPs?
A. Because migration is limited only by CPU cycles, and 4 KiB pages need more cycles per byte to copy
B. Because MB/s is the unit of firmware HMAT data; THPs are copied by the device, not the CPU
C. Because THPs are never migrated, only remapped
D. Because migration traffic competes with the application for memory bandwidth, which MB/s measures, while CPU cost is mostly a fixed cost per folio, paid 512 times as often in 4 KiB pages

*Answer:* D. Because migration traffic competes with the application for memory bandwidth, which MB/s measures, while CPU cost is mostly a fixed cost per folio, paid 512 times as often in 4 KiB pages. Each migration reads and writes the bytes on both tiers, so a bandwidth unit bounds that interference (the kernel docs suggest under a tenth of the slow tier's write bandwidth). CPU cost tracks the number of folios: locks, rmap walk and TLB flush per folio, so 256,000 small pages per second cost far more than 500 THPs.

## Lesson 7: The SSD tier, zswap, and running tiering in production

The lowest tier is swap. Pages there are *unmapped*: an access raises a major page fault, the kernel reads the whole page back, maps it, and only then does the load complete. This is why TPP chose not to use CXL as a swap device. With swap semantics every access to a page on CXL would fault and copy a full page, pushing effective latency far above 200 ns and losing CXL's cache-line load/store access.

**zswap** sits in front of the swap device as a compressed cache in RAM. Pages being swapped out are compressed into a pool; reads that hit the pool avoid device I/O. When the pool reaches its limit (`max_pool_percent`), zswap evicts entries in LRU order to the backing swap device. Its docs note the main trade: CPU cycles for less swap I/O, which also reduces writes that wear SSDs, while the pool itself takes RAM, so it pays off only when pages compress well.

How bad is an SSD access in our latency model? Extend it with a fraction $s$ of accesses that must go to SSD-backed swap at cost $L_{ssd}$:

$$
\bar{L} = (1-s)\,L_f + s\,L_{ssd}
$$
*Simplified: all non-swap accesses hit DRAM at L_f = 100 ns; ignores the CPU cost of handling the fault and of readahead (reading neighbouring swap pages along with the one that faulted).*

**Animation: Average access cost when a small share goes to SSD swap**
1. Baseline: every access hits DRAM at 100 ns.
2. One access in a thousand going to swap at 10 to 40 us (the paper's SSD range) adds 10 to 40 ns: averages of 109.9 and 139.9 ns.
3. At 1% the average becomes 199, 299 or 499 ns. Compare: putting 100% of accesses on 200 ns CXL gives 200 ns. A tiny swap rate can cost as much as no DRAM at all.

> **key:** CXL can hold *warm* data because a miss there costs about 2x DRAM. Swap can only hold *cold* data because a miss there costs about 100x to 400x. That is why demotion tries CXL first and swap last.

TPP pairs well with its sibling, **TMO** (Transparent Memory Offloading). TMO runs in user space, watches pressure stall information (PSI), a kernel metric of the share of time tasks spend stalled waiting for memory, and keeps pushing reclaim so truly idle memory leaves RAM; TPP decides *which tier* the remaining pages live in. The paper calls them complementary layers: TMO removes the cold tail, TPP places the warm and hot pages.

**Animation: TPP paper results: share of accesses served from local DRAM**
1. From the TPP paper (2:1 DRAM to CXL ratio, CXL emulated by a remote socket). Default Linux served 22% of Web1's accesses locally and 78% of Cache2's.
2. With TPP, local share rose to 90% and 91%. Throughput loss versus all-local fell from 16.5% to 0.5% (Web1) and from 2% to 0.4% (Cache2).

A practical bring-up checklist, using only interfaces described in the kernel docs:

1. Check tiers: `cat /sys/devices/virtual/memory_tiering/memory_tier*/nodelist`. If the CXL node shares a tier with DRAM, fix firmware performance data first.
2. Enable demotion: `echo 1 > /sys/kernel/mm/numa/demotion_enabled`.
3. Enable promotion: `sysctl kernel.numa_balancing=2` (or 3 to also keep normal NUMA balancing).
4. Optionally cap promotion with `kernel.numa_balancing_promote_rate_limit_MBps`.
5. Watch `/proc/vmstat`: `pgdemote_*`, `pgpromote_success`, `pgpromote_candidate`, `numa_hint_faults`.

The checklist above is system-wide. To steer one workload, combine it with interfaces you already know or that the kernel docs describe:

- **Allocation policy**: `numactl --preferred-many=0` (MPOL_PREFERRED_MANY, from the NUMA course) asks for DRAM first and falls back elsewhere only when DRAM is short.
- **Explicit moves**: `move_pages(2)` moves chosen pages to chosen nodes; `mbind()` with `MPOL_MF_MOVE` moves a range that no longer matches its policy.
- **Proactive reclaim per cgroup**: writing a size to a cgroup's `memory.reclaim` reclaims from that cgroup only. With demotion enabled its DRAM pages are demoted first, counted in `pgdemote_proactive`.
- **Per-cgroup placement**: `memory.numa_stat` gives each memory type's bytes per node (`anon N0=... N1=...`).

```
# Needs NUMA nodes and the cgroup v2 memory controller.
# Latency-critical service: prefer DRAM node 0 for every allocation.
numactl --preferred-many=0 ./api-server &

# Assumes the batch job runs in cgroup batch and the service in cgroup api.
# Batch job: push 20 GiB of its cold memory down.
echo 20G > /sys/fs/cgroup/batch/memory.reclaim

# Check where each cgroup's anonymous memory sits, per node.
grep '^anon ' /sys/fs/cgroup/batch/memory.numa_stat
grep '^anon ' /sys/fs/cgroup/api/memory.numa_stat
```
*Worked example. The batch job's reclaim demotes its pages to CXL and frees DRAM that the service's preferred-many policy then gets. In proactive reclaim, pages that fail to demote are not then swapped from the DRAM node (a comment in shrink_folio_list()).*

> **warn:** A preferred policy only decides where a page is *allocated*. Demotion ignores mempolicy, so a service's cold pages can still be demoted, and NUMA balancing only scans memory whose policy allows it (lesson 8), so preferred-many pages that spilled to CXL are not promoted back unless the policy was set with the `MPOL_F_NUMA_BALANCING` flag.

```
# Is tiering doing anything?
grep -E 'pgdemote_kswapd|pgdemote_direct|pgpromote_success|pgpromote_candidate|numa_hint_faults ' /proc/vmstat

# Per-node memory use: is the hot process mostly on node 0?
numastat -p <pid>
```
*Sample twice a minute apart and compare deltas; absolute counters since boot hide the current trend.*

> **warn:** Symptoms of thrashing: `pgdemote_*` and `pgpromote_success` both climbing fast at the same time. Pages are moving down and back up. Either the hot set is larger than DRAM, or headroom is too small. Migration itself consumes memory bandwidth on both tiers.

**Predict:** You see high `pgdemote_direct` but low `pgdemote_kswapd`. What does that suggest?

*Answer:* Demotion is happening mostly in **direct reclaim**: allocating threads hit the min watermark and had to demote pages themselves, adding latency to the requests that allocated. kswapd is not keeping up with the allocation rate. More headroom (a higher `watermark_scale_factor`, which also widens the promo gap) lets background reclaim start earlier.

**Quiz:** DRAM holds a job's hot pages and CXL is full of warm pages touched every few seconds. Another 50 GB of pages are touched about once per hour. Where should those 50 GB go?
A. SSD swap (with zswap in front): one major fault per page per hour is negligible
B. Move warm CXL pages to SSD swap so the hourly pages fit on CXL
C. DRAM, by demoting some hot pages to CXL
D. Nowhere: tiering cannot help this job

*Answer:* A. SSD swap (with zswap in front): one major fault per page per hour is negligible. Cost is access rate times miss cost. An hourly page pays one 10 to 40 us fault per hour, which is nothing; a warm page on swap would fault every few seconds. The coldest pages belong in the lowest tier.

**Quiz:** Why does TPP not use CXL memory as a fast swap device instead of a NUMA node?
A. Swap cannot be placed on byte-addressable memory
B. CXL devices do not support writes
C. Swap semantics turn every access into a major fault and a full-page copy, losing CXL's direct cache-line loads
D. The kernel cannot migrate pages to CXL

*Answer:* C. Swap semantics turn every access into a major fault and a full-page copy, losing CXL's direct cache-line loads. The value of CXL is that warm pages can be read in place with a load at roughly 2x DRAM latency. Treating it as swap would add a fault and a 4 KiB copy to every access to a swapped page.

## Lesson 8: When bandwidth decides: loaded latency and weighted interleave

Lesson 1's model used *unloaded* latency: the time for one request when nothing else is in flight. Real cores keep many misses in flight, and then each request queues behind others. That is *loaded* latency. A tiny example: if DRAM's queues double its latency from 100 ns to 200 ns while CXL sits idle at 200 ns, moving one more hot page to DRAM no longer helps. The rule "hot pages in the fast tier" assumes the fast tier is not busy.

$$
L(\rho) = \frac{L_0}{1-\rho}
$$
*Illustrative only: L0 is unloaded latency, rho the share of the tier's bandwidth in use. It is the simplest queueing model, where waiting grows without bound as rho nears 1.*

With $L_0 = 100$ ns this gives 200 ns at $\rho = 0.5$ and 500 ns at $\rho = 0.8$. Real memory is messier. In the Colloid paper (SOSP 2024), latency also rose well before saturation, from contention among DRAM banks. Its setup: a dual-socket Xeon Platinum 8362, local DDR4 as the default tier (70 ns unloaded) and the other socket's memory as the alternate tier (135 ns). A memory antagonist on 5, 10 or 15 cores used 51%, 65% or 70% of bandwidth when run alone. The default tier's latency then grew 2.5x, 3.8x and 5x, ending 1.2x, 1.8x and 2.4x above the alternate tier's.

**Animation: Colloid's measurement: default tier versus alternate tier latency**
1. No contention: the unloaded latencies from the paper, 70 and 135 ns. Here the hot set belongs in the default tier.
2. 1x contention: default tier 2.5x its unloaded latency, about 175 ns, now 1.2x the alternate's (about 146 ns). Derived from the paper's rounded ratios.
3. 2x contention: about 266 ns versus 148 ns (3.8x unloaded; 1.8x the alternate). The 'fast' tier is now the slow one.
4. 3x contention: about 350 ns versus 146 ns. HeMem, TPP and MEMTIS still packed hot pages into the default tier and ran up to 2.3x, 2.36x and 2.46x slower than the best placement.

Colloid's principle: place pages so the tiers' *loaded* latencies balance. Let $p$ be the share of accesses served by the default tier. If its latency $L_D$ is below the alternate tier's $L_A$, raise $p$ (move hot pages up); if above, lower $p$; if equal, stop. The argument: each core keeps a bounded number of requests in flight, so its throughput is inversely proportional to average latency $pL_D + (1-p)L_A$. When the default tier is idle the rule reduces to "hot in fast". Colloid measures each tier's latency with Little's law at the Caching and Home Agent (CHA), the on-chip unit, split into slices beside the L3 cache, that sits between the cores and the memory controllers: queue occupancy divided by arrival rate.

**Animation: Toy model: where the best split moves as load rises**
1. Toy model, illustrative numbers: DRAM 100 ns and 100 GB/s, CXL 200 ns and 50 GB/s, each slowing as L0/(1 - rho). At 10 GB/s the average is lowest at h = 1: hot in fast.
2. At 40 GB/s the best split is h = 0.89 (162 ns), slightly better than h = 1 (167 ns). The curves have not crossed yet.
3. At 70 GB/s, h = 1 gives 333 ns. Balancing the two latencies (h = 0.86) gives 250 ns; this toy's minimum is 235 ns at h = 0.76. The balance point gets most of the gain.

> **tip:** Why the toy's minimum is not exactly at the crossing: it is an open-loop model where load does not react to latency. Colloid derives the balance rule for cores with a bounded number of requests in flight, and uses it as a feedback target it can measure, not as a formula.

For **streaming, bandwidth-bound** work the question changes: spread pages so each tier carries traffic in proportion to its bandwidth. Assume illustrative peaks: 8 channels of DDR5-4800 give 4800 MT/s x 8 bytes x 8 = 307.2 GB/s, and take a x16 CXL link as 64 GB/s per direction. If a share $f$ of pages is on CXL and accesses are uniform, the stream is limited by whichever tier saturates first: $\min(307.2/(1-f),\ 64/f)$. The ideal $f$ is $64/371.2 \approx 17\%$, giving 371.2 GB/s.

**Animation: Streaming bound for weighted interleave DRAM:CXL (illustrative peaks)**
1. DRAM alone: 307.2 GB/s. Every other bar adds the CXL link's bandwidth, but only if the split is right.
2. 5:1 puts 1/6 of pages on CXL: min(368.6, 384) = 368.6 GB/s, 20% above DRAM alone. 6:1 gives 358.4 (DRAM is the limit).
3. 4:1 sends 20% of traffic to CXL: min(384, 320) = 320 GB/s; the CXL link saturates. 3:1 gives 256, worse than DRAM alone.

Linux mechanics: `MPOL_WEIGHTED_INTERLEAVE` (defined in the NUMA course) places pages in proportion to per-node weights in `/sys/kernel/mm/mempolicy/weighted_interleave/nodeN`, from 1 to 255. Weights affect only new allocations; changing them does not migrate pages. The `auto` file (ABI dated May 2025) selects auto mode, in which the kernel recalculates every weight from firmware bandwidth data at boot and on hotplug. Writing any node's weight switches to manual mode. `numactl --weighted-interleave=nodes` applies the policy to one program.

```
# Needs a NUMA system with a CXL node.
cat /sys/kernel/mm/mempolicy/weighted_interleave/auto      # true: weights from bandwidth data
cat /sys/kernel/mm/mempolicy/weighted_interleave/node0 node1

# Manual 5:1 for the example above (switches auto mode off)
echo 5 > /sys/kernel/mm/mempolicy/weighted_interleave/node0
echo 1 > /sys/kernel/mm/mempolicy/weighted_interleave/node1
numactl --weighted-interleave=0,1 ./scan-job
```
*Weights only shape new allocations: start the job after setting them.*

Interleaving and tiering pull in different directions. NUMA balancing only scans memory whose policy carries the `MPOL_F_MOF` flag: the default policy a task has when it sets none, or bind and preferred-many set with `MPOL_F_NUMA_BALANCING` (`vma_policy_mof()` in the scanner). Weighted-interleaved memory is never hint-faulted, so its CXL share is never promoted. Demotion ignores mempolicy, though (lesson 3), so under DRAM pressure reclaim can still push the DRAM share down and skew the ratio. Decide per workload: latency-bound and skewed, tier it; bandwidth-bound and streaming, interleave it and leave DRAM headroom.

> **key:** Hot pages belong in the fastest tier only while that tier is not congested. Once queues build, the goal is balanced loaded latency, or for streams, traffic in proportion to bandwidth.

**Quiz:** An analytics job scans its data sequentially and runs DRAM at 85% of its bandwidth. The CXL tier is nearly idle and both tiers have room. What should you do?
A. Tier it harder: lower the hot threshold so more of its pages are promoted to DRAM
B. Interleave its data across DRAM and CXL in proportion to their bandwidths, and check it is not also being demoted
C. Move all of it to CXL, since CXL has spare bandwidth
D. Nothing: placement cannot change a bandwidth-bound job

*Answer:* B. Interleave its data across DRAM and CXL in proportion to their bandwidths, and check it is not also being demoted. At 85% utilization DRAM's loaded latency is high and promotion would add load to it. A bandwidth-proportional split uses both links: with the example peaks, 5:1 gives about 20% more streaming bandwidth than DRAM alone. All-CXL caps the job at the link's bandwidth.

**Quiz:** With the example peaks (DRAM 307.2 GB/s, CXL 64 GB/s), why does weighted interleave 3:1 stream slower than DRAM alone?
A. Because weights above 2 are rounded down by the kernel
B. Because interleaving disables the CPU caches
C. Because CXL then serves 25% of accesses, and 64/0.25 = 256 GB/s is the bound
D. Because DRAM must serve 75%, and 307.2/0.75 is too low

*Answer:* C. Because CXL then serves 25% of accesses, and 64/0.25 = 256 GB/s is the bound. With a quarter of pages on CXL, CXL must carry a quarter of the stream, so total throughput is at most 64 / 0.25 = 256 GB/s. DRAM's bound would be 307.2 / 0.75 = 409.6 GB/s, so CXL is the bottleneck.

## Lesson 9: Lab: watch demotion and promotion on an emulated CXL node

Every knob so far stays abstract until a counter moves. This lab builds a two-node virtual machine whose node 1 has memory but no CPUs, tells the guest through ACPI HMAT that node 1 is slower, and runs a program whose hot pages start on node 1. These steps need an x86 Linux host with KVM, and they were not run for this course. The expected results come from the kernel source, not from a measured run, so check them against your own counters.

You need an x86-64 Linux host with QEMU, and a guest kernel of Linux 6.10 or later built with `CONFIG_ACPI_HMAT`, `CONFIG_NUMA_BALANCING` and `CONFIG_MIGRATION`. Why 6.10: the commit "memory tier: create CPUless memory tiers after obtaining HMAT info" added `memory_tier_late_init()`, which places CPU-less nodes present at boot into tiers from HMAT data. Its message notes that before it, emulated memory such as CXL 1.1 type 3 memory was treated as normal DRAM. An older guest will put node 1 in `memory_tier4`.

```
# Options as documented in the QEMU manual (-numa, hmat-lb).
qemu-system-x86_64 -accel kvm -cpu host -nographic \
  -machine hmat=on -m 6G -smp 2,sockets=2,maxcpus=2 \
  -object memory-backend-ram,size=2G,id=m0 \
  -object memory-backend-ram,size=4G,id=m1 \
  -numa node,nodeid=0,memdev=m0 \
  -numa node,nodeid=1,memdev=m1,initiator=0 \
  -numa cpu,node-id=0,socket-id=0 -numa cpu,node-id=0,socket-id=1 \
  -numa hmat-lb,initiator=0,target=0,hierarchy=memory,data-type=access-latency,latency=100 \
  -numa hmat-lb,initiator=0,target=0,hierarchy=memory,data-type=access-bandwidth,bandwidth=100G \
  -numa hmat-lb,initiator=0,target=1,hierarchy=memory,data-type=access-latency,latency=250 \
  -numa hmat-lb,initiator=0,target=1,hierarchy=memory,data-type=access-bandwidth,bandwidth=32G \
  -kernel bzImage -append 'console=ttyS0 root=/dev/vda' -drive file=rootfs.img,if=virtio
```
*Node 0: 2 GiB and both CPUs. Node 1: 4 GiB, no CPUs, initiator 0. The hmat-lb lines are what the guest reads as rated latency and bandwidth.*

Predict the tiers before booting. An HMAT *access* latency or bandwidth sets both the read and the write value (`hmat_update_target_access()`), so with lesson 2's formula: $576 \times \frac{250+250}{100+100} = 1440$, then $1440 \times \frac{100+100}{32+32} = 4500$. Node 1 should join `memory_tier35` (4500 / 128 = 35.2, rounded down) and node 0 `memory_tier4`. Node 0 is the top tier and demotes to node 1.

```
# Inside the guest, as root.
grep . /sys/devices/virtual/memory_tiering/memory_tier*/nodelist
grep . /sys/devices/system/node/node1/access1/initiators/*_latency
echo 1 > /sys/kernel/mm/numa/demotion_enabled
sysctl kernel.numa_balancing=2

# In a second shell: counters every 5 s
while sleep 5; do grep -E '^(pgdemote_kswapd|pgpromote_candidate|pgpromote_success|numa_hint_faults) ' /proc/vmstat | tr '\n' ' '; echo; done
```
*If node 1 shows up in memory_tier4, the guest kernel is older than 6.10 or HMAT was not parsed: fix that first.*

```
// tierlab.c: fill 3 GiB once, then keep the last 10% hot.
// Build: gcc -O2 tierlab.c -o tierlab -lnuma
#include <numaif.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <time.h>

#define GIB (1UL << 30)

int main(void) {
    size_t size = 3 * GIB, pg = 4096;
    size_t npages = size / 10 / pg, hot_len = npages * pg;
    size_t hot_off = size - hot_len;      /* the last 10%, page aligned */
    char *buf = mmap(NULL, size, PROT_READ | PROT_WRITE,
                     MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (buf == MAP_FAILED) { perror("mmap"); return 1; }
    madvise(buf, size, MADV_NOHUGEPAGE);  /* count 4 KiB pages */
    memset(buf, 1, size);                 /* first touch, in address order */

    void **pages = malloc(npages * sizeof(void *));
    int *status = malloc(npages * sizeof(int));
    for (size_t i = 0; i < npages; i++)
        pages[i] = buf + hot_off + i * pg;

    for (int sec = 0; ; sec++) {
        time_t end = time(NULL) + 1;
        while (time(NULL) < end)          /* touch every hot page */
            for (size_t off = 0; off < hot_len; off += pg)
                buf[hot_off + off]++;
        /* nodes == NULL: query only, status[i] = node of page i */
        if (move_pages(0, npages, pages, NULL, status, 0) != 0) {
            perror("move_pages"); return 1;
        }
        size_t on0 = 0;
        for (size_t i = 0; i < npages; i++)
            on0 += (status[i] == 0);
        printf("t=%3ds hot pages on node0: %zu of %zu\n", sec, on0, npages);
        fflush(stdout);
    }
}
```
*Run it inside the guest. Fills 3 GiB in address order, then touches the last 10% (78,643 pages, 307.2 MiB) in a loop and, once a second, asks move_pages(2) with nodes = NULL where each hot page lives.*

Why the *last* 10%: first touch fills node 0 first. Once node 0 drops below its low watermark, later pages either fall back to node 1 at allocation (default Linux, as TPP observed) or push earlier pages down through demotion. Either way the region written last ends up mostly on node 1, so promotion has work to do. THP is turned off for the buffer so the counts are in 4 KiB pages, and the guest's own memory use shifts exactly how much of node 0 is free.

**Animation: Expected shape of the run (phases, not measured times)**
1. Fill: 3 GiB written in order. Node 0 runs out; later pages land on node 1 or older pages are demoted. pgdemote_kswapd may rise here. The hot region starts mostly on node 1.
2. Hot loop: the scanner protects node 1 pages, the hot ones fault within milliseconds, and pgpromote_candidate and numa_hint_faults climb.
3. Exchange: node 0 is full, so a promotion fails and wakes kswapd, which demotes the coldest pages (the untouched 90%) up to the promo watermark. Promotions and demotions rise together.
4. Steady: the hot region is on node 0, which mode 2 does not scan, so hint faults, promotions and demotions all flatten. Flat counters with the hot set on DRAM are success.

The exchange phase comes straight from `mm/migrate.c`: before a promotion, `migrate_misplaced_folio_prepare()` checks that the DRAM node stays above its high watermark plus the folio's pages. If not, it returns `-EAGAIN` and, in tiering mode, wakes kswapd, which (lesson 3) demotes until free memory passes the `promo` watermark. On this 2 GiB node a watermark gap is only about 2 MiB (0.1%), so each kswapd round makes room for roughly 500 promotions, and a hot page whose promotion failed waits for the next scan pass; raising `vm.watermark_scale_factor` widens the gap. Then knobs to try, one at a time: `sysctl kernel.numa_balancing_promote_rate_limit_MBps=10`, and the starting hot threshold in `/sys/kernel/debug/sched/numa_balancing/hot_threshold_ms`.

**Animation: Lower bound on time to promote the 307.2 MiB hot region**
1. The rate limit alone: 307.2 MiB at 10 MB/s needs at least 30.7 s, at 5 MB/s 61.4 s, at 100 MB/s 3.07 s (the kernel's MB here is 2^20 bytes). At the 65536 default it is no limit at all.
2. The scanner is a floor too. scan_period_min (1000 ms) is spread over one pass: 3 GiB resident is 12 steps of 256 MB at no less than 100 ms each, so up to about 1.2 s (ranges already on node 0 use no step budget). Passes can slow toward 60 s.

> **warn:** Emulated nodes are the same physical DRAM, so this lab shows the *mechanism*, not the performance. To measure performance the way TPP did, use a two-socket machine, treat the remote socket's memory as the slow tier, and time accesses with the pointer-chasing benchmark from the cache-hierarchy course.

**Quiz:** Hypothetical 60 s deltas from three runs. Run 1: pgpromote_success 0, pgdemote_kswapd 0. Run 2: pgpromote_success 70,000 and pgdemote_kswapd 72,000, the same in every later window. Run 3: 78,000 promoted and 80,000 demoted, then near 0 later. Which is which?
A. Run 1 thrashing, run 2 promoting, run 3 idle
B. Run 1 promoting, run 2 idle, run 3 thrashing
C. Run 1 idle, run 2 thrashing, run 3 promoting then settled
D. All three are healthy; only pgdemote_direct matters

*Answer:* C. Run 1 idle, run 2 thrashing, run 3 promoting then settled. Run 1 moves nothing: idle, or the hot set already sits on DRAM. Run 2 moves as many pages down as up, window after window: pages ping-pong, the thrashing pattern from lesson 7. Run 3 exchanges about one hot region's worth (78,643 pages is the lab's 307.2 MiB) once and then goes quiet.

**Quiz:** After boot, memory_tier4 lists nodes 0 and 1, and no other tier exists. What does that tell you?
A. Node 1 is treated as DRAM, so it has no demotion target and nothing will be promoted from it; check the guest kernel version and that HMAT was parsed
B. Everything is correct: CPU-less nodes always share the DRAM tier
C. Demotion will still work because node 1 has no CPUs
D. The hmat-lb latencies were too close to each other to separate the tiers

*Answer:* A. Node 1 is treated as DRAM, so it has no demotion target and nothing will be promoted from it; check the guest kernel version and that HMAT was parsed. With 250 ns and 32G against 100 ns and 100G, the formula gives 4500, tier 35. Seeing node 1 in tier 4 means the default DRAM adistance was used, as kernels before 6.10 did for boot-time CPU-less nodes, or the HMAT data never arrived. With one tier there is no lower tier, so no demotion and no promotion.

## Sources

- [TPP: Transparent Page Placement for CXL-Enabled Tiered-Memory (arXiv)](https://arxiv.org/abs/2206.02878)
- [Linux kernel docs: CXL reclaim and demotion](https://docs.kernel.org/driver-api/cxl/allocation/reclaim.html)
- [Linux ABI: /sys/kernel/mm/numa/demotion_enabled](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-kernel-mm-numa)
- [Linux kernel docs: sysctl kernel (numa_balancing, promote rate limit)](https://docs.kernel.org/admin-guide/sysctl/kernel.html)
- [Linux kernel docs: sysctl vm (watermark_scale_factor)](https://docs.kernel.org/admin-guide/sysctl/vm.html)
- [Linux kernel docs: NUMA memory performance (HMAT attributes)](https://docs.kernel.org/admin-guide/mm/numaperf.html)
- [Linux source: mm/memory-tiers.c](https://github.com/torvalds/linux/blob/master/mm/memory-tiers.c)
- [Linux source: kernel/sched/fair.c (tiering promotion)](https://github.com/torvalds/linux/blob/master/kernel/sched/fair.c)
- [Linux source: mm/vmscan.c (demote_folio_list)](https://github.com/torvalds/linux/blob/master/mm/vmscan.c)
- [Linux kernel docs: zswap](https://docs.kernel.org/admin-guide/mm/zswap.html)
- [Linux kernel docs: DAMON design](https://docs.kernel.org/mm/damon/design.html)
- [Linux source: samples/damon/mtier.c](https://github.com/torvalds/linux/blob/master/samples/damon/mtier.c)
- [Linux kernel docs: idle page tracking](https://docs.kernel.org/admin-guide/mm/idle_page_tracking.html)
- [Linux kernel docs: page migration](https://docs.kernel.org/mm/page_migration.html)
- [Linux source: mm/migrate.c](https://github.com/torvalds/linux/blob/master/mm/migrate.c)
- [Linux kernel docs: memory hotplug (ZONE_MOVABLE, pinning)](https://docs.kernel.org/admin-guide/mm/memory-hotplug.html)
- [HeMem: Scalable Tiered Memory Management for Big Data Applications and Real NVM (SOSP 2021)](https://par.nsf.gov/servlets/purl/10337601)
- [Memtis: Efficient Memory Tiering with Dynamic Page Classification and Page Size Determination (SOSP 2023)](https://cosmoss-jigu.github.io/pages/pubs/memtis-lee-sosp23.pdf)
- [Colloid: Tiered Memory Management: Access Latency is the Key! (SOSP 2024)](https://www.cs.cornell.edu/~ragarwal/pubs/colloid.pdf)
- [Linux ABI: weighted interleave sysfs](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-kernel-mm-mempolicy-weighted-interleave)
- [Linux kernel docs: cgroup v2 (memory.reclaim, memory.numa_stat)](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [QEMU manual: -numa and HMAT options](https://www.qemu.org/docs/master/system/qemu-manpage.html)
- [move_pages(2) man page](https://man7.org/linux/man-pages/man2/move_pages.2.html)
- [Linux commit: create CPUless memory tiers after obtaining HMAT info](https://github.com/torvalds/linux/commit/cf93be18fa1b)
