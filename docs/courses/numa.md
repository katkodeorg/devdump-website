# NUMA: placing memory and threads on multi-socket machines

How memory distance works on multi-socket and split-socket servers, first touch, memory policies and numactl, measuring local and remote cost, and NUMA-aware design and production failures.

Performance · Advanced · 8 lessons · about 112 minutes · https://devdump.katkode.com/courses/numa

Why it matters: NUMA is about which cores access which memory, beyond the cache.

Prerequisites: [Cache hierarchy (L1/L2/L3) and cache lines](https://devdump.katkode.com/courses/cache-hierarchy.md), [Processes, threads and the real cost of a context switch](https://devdump.katkode.com/courses/processes-threads-context-switches.md)

## What you will learn

- Explain why NUMA exists and read a node distance table from numactl --hardware
- Read a modern topology with SNC or NPS nodes, lscpu, sysfs and lstopo, and spot same-socket siblings
- Predict which node a page lands on under first touch and fix a serial initialization bug
- Choose between local, bind, preferred and interleave policies with numactl or mbind
- Compute average miss latency and bottleneck bandwidth for different page placements
- Measure local and remote latency and bandwidth, and the remote fraction with counters
- Diagnose placement with numa_maps, numastat and balancing counters, and decide when to use NUMA balancing
- Design per-node sharding, replication and locks, and diagnose node exhaustion and bind-policy OOM kills

## Lesson 1: Why some memory is farther away than other memory

From the cache hierarchy course you know that a miss in the last-level cache (L3) goes to DRAM and costs far more than a hit. This course asks the next question: on a big server, *which* DRAM? On a machine with several CPU sockets, the answer changes the cost of every cache miss. A socket is the slot on the motherboard that holds one processor chip, and each chip carries many cores.

The old design is **UMA** (uniform memory access), also called SMP (symmetric multiprocessing, because every CPU has the same view and the same cost to memory): every CPU reaches all memory through one shared memory controller, the circuit that turns the CPU's reads and writes into commands for the DRAM chips, so every address costs the same. That shared controller becomes the bottleneck as you add CPUs.

The fix is to give each socket its own memory controller and its own DRAM. Total bandwidth now grows with the number of sockets. The price is **NUMA** (non-uniform memory access): a CPU still sees all memory, but memory attached to its own socket is faster than memory attached to another socket.

Linux calls each group of CPUs plus the memory closest to them a **node**. Memory on the CPU's own node is **local**; memory on any other node is **remote** and is reached over the socket interconnect, a point-to-point link between the processor chips that carries requests and data from one socket to another. The kernel docs stress that these are *cache-coherent* NUMA (ccNUMA) machines: hardware keeps caches coherent across sockets, so programs stay correct no matter where data lives. Only speed changes.

**Animation: A two-node machine: local and remote paths to DRAM**
1. Two sockets, each with its own cores, L3 cache, memory controller and DRAM. Linux calls each socket-plus-memory group a node. The sockets are joined by a cache-coherent interconnect.
2. Local access: a core on node 0 misses in L3 and its own memory controller serves the line from node 0 DRAM. No interconnect hop.
3. Remote access: the same core reads an address that lives in node 1 DRAM. The request crosses the interconnect and is served by the other socket's controller, which adds latency.
4. The hotspot: if all data sits on node 0, every core on both sockets queues at memory controller 0 while controller 1 idles, and node 1's traffic also loads the interconnect.

The kernel docs give the reason vendors accept this complexity: NUMA exists to provide scalable memory bandwidth, and that only works if the large majority of cache misses go to local memory. Placement is therefore a software problem, shared by the kernel and your program.

How far is far? Firmware describes it in the ACPI **SLIT** (System Locality Information Table). ACPI, the Advanced Configuration and Power Interface, is the standard set of tables the firmware hands the operating system at boot to describe the hardware, and the SLIT is the one that gives a relative distance for every pair of nodes. Linux exposes it as `/sys/devices/system/node/nodeN/distance`, and `numactl --hardware` prints it as a matrix; `numactl` is the Linux command-line tool for NUMA placement that lesson 4 covers. A node's distance to itself is defined as 10; other entries are scaled relative to that.

The example machine below comes from Ulrich Drepper's 2007 paper *What Every Programmer Should Know About Memory*, the same source the cache hierarchy course used: a server with four AMD Opteron processor chips, one node each. One node per socket is the classic layout, not a rule: lesson 2 shows how one modern socket can be several nodes.

**Animation: Node distance table from firmware (SLIT)**
1. The distance table Drepper shows for a 4-socket Opteron server, read from /sys/devices/system/node/node*/distance. Row i, column j is the relative cost for node i to reach node j's memory.
2. ACPI normalizes the diagonal (a node to itself) to 10 and scales the rest relative to it, so 20 means roughly twice the local cost. Values 0 to 9 are reserved and 255 means unreachable.
3. Drepper points out this table was wrong: each chip has three coherent links and at least one chip must also connect to the Southbridge (the input/output hub), so some pair must be two hops apart. Hop counts for a 4-node square (0-1, 0-2, 1-3, 2-3 linked):
4. So treat the firmware table as a hint. Measure if placement matters: on this AMD design, 2-hop reads cost 30 percent more than local reads but 1-hop reads only 9 percent more.

**Animation: Access cost by hop count (4-socket Opteron, AMD data)**
1. Cost relative to a local (0-hop) read, as reported by Drepper from AMD's measurements. Start with reads: local is the 100 percent baseline.
2. One hop adds 9 percent to a read, two hops add 30 percent. The relative position of core and memory matters, not just local versus remote.
3. Writes cost more than reads, and distance hurts them too: a 2-hop write is 49 percent slower than a local read and 32 percent slower than a local write (so a local write is about 113 percent).

Drepper also measured this directly: streaming reads from memory one hop away ran about 20 percent slower than from local memory. The exact penalty depends on the machine, but the pattern holds: the more traffic crosses the interconnect, the more you pay in latency, and the more you load a shared link.

> **warn:** Remote memory is not slow like disk. It is the same DRAM, reached through one more hop, typically tens of percent slower per miss. The bigger danger is usually *bandwidth*: when all hot data sits on one node, one memory controller serves every socket while the others idle.

> **key:** NUMA means the cost of a cache miss depends on which node holds the page. Keep each thread's data on the node where the thread runs.

**Quiz:** A program's working set fits entirely in each core's L1 and L2 caches. How much does NUMA placement of its data matter during the steady state?
A. A lot: every load must check the home node of the address first
B. It matters only for writes, since reads are always served locally
C. Very little: cache hits never leave the core, so the node only matters on misses

*Answer:* C. Very little: cache hits never leave the core, so the node only matters on misses. Placement only changes the cost of requests that go out to DRAM. Hits in private caches are served inside the core no matter which node owns the page. NUMA effects show up when the working set misses the caches, or when cores on different sockets share written cache lines.

**Quiz:** A 4-node server's distance table shows 10 on the diagonal and 20 everywhere else. What is the safest reading?
A. Every remote access costs exactly twice a local one
B. Remote access is roughly twice as costly as local, but firmware tables can be inaccurate, so measure
C. The machine is actually UMA because all remote entries are equal

*Answer:* B. Remote access is roughly twice as costly as local, but firmware tables can be inaccurate, so measure. SLIT values are relative estimates normalized to 10 for local access. Drepper shows a real table that reported 20 for every pair even though some pairs had to be two hops apart. Use the table as a hint and benchmark when placement matters.

## Lesson 2: Modern topologies: sub-NUMA clusters, NPS and reading a machine

Lesson 1's example had one node per socket. Here is a real `numactl --hardware` output, posted to the Beowulf cluster mailing list in 2016, from a server with two Intel Xeon E5-2650 v4 chips and 48 hardware threads. Count the nodes: there are four, not two.

```
$ numactl --hardware        # Beowulf list, December 2016
available: 4 nodes (0-3)
node 0 cpus: 0 1 2 3 4 5 24 25 26 27 28 29
node 0 size: 32673 MB
node 0 free: 31712 MB
node 1 cpus: 6 7 8 9 10 11 30 31 32 33 34 35
node 1 size: 32768 MB
node 1 free: 31926 MB
node 2 cpus: 12 13 14 15 16 17 36 37 38 39 40 41
node 2 size: 32768 MB
node 2 free: 31972 MB
node 3 cpus: 18 19 20 21 22 23 42 43 44 45 46 47
node 3 size: 32768 MB
node 3 free: 31953 MB
node distances:
node   0   1   2   3
  0:  10  11  21  21
  1:  11  10  21  21
  2:  21  21  10  11
  3:  21  21  11  10
$ lscpu                      # same post, NUMA lines
Socket(s):             2
NUMA node(s):          4
NUMA node0 CPU(s):     0-5,24-29
NUMA node1 CPU(s):     6-11,30-35
```
*Quoted from the Beowulf mailing-list post. numactl prints sizes in MiB (its source shifts bytes right by 20).*

**Predict:** Two sockets, four nodes. Using only the distance table, which nodes share a socket?

*Answer:* Nodes 0 and 1 share one socket and nodes 2 and 3 the other: siblings are 11 apart, while every cross-socket pair is 21. The poster had enabled **Cluster-on-Die** (COD) in firmware; with it disabled, one of the poster's servers of the same model reported two nodes (distance 21). Intel's Memory Latency Checker page describes the same mode on Haswell as 4 NUMA nodes on a 2-socket system. A node is a group of CPUs and the memory nearest them, and that group can be smaller than a socket.

**Animation: Four nodes on two sockets: the published distance table**
1. The table from the 4-node, 2-socket Xeon E5-2650 v4 output above. The diagonal is 10, as ACPI requires for a node to itself.
2. Pairs at 11 are sibling nodes on the same socket: 0 with 1, 2 with 3. The firmware rates them barely more costly than local.
3. Pairs at 21 cross the socket link. The table groups nodes into sockets for you, but like every SLIT it is a relative estimate, not a measurement.

Why split a socket? A server chip has several memory controllers, each driving a few DRAM channels (independent paths to memory modules), spread around the package. Firmware can report each part of the socket, together with its own controllers and channels, as a separate node.

Intel's current name for this is **Sub-NUMA Clustering** (SNC). The kernel's resctrl documentation notes that sub-NUMA nodes share the same L3 cache, so Linux may load-balance tasks between them much more readily than between regular nodes, and the system may report the distance between them with a lower value. KU Leuven's wICE cluster lists its Sapphire Rapids servers as 4 NUMA domains and 1 L3 cache per CPU: several nodes inside one socket sharing one L3.

AMD exposes the same choice as **NPS** (NUMA nodes per socket). For 4th-generation EPYC (9004), Lenovo's tuning guide lists:

- **NPS0**: interleave both sockets together, a non-NUMA mode.
- **NPS1** (default): one node per socket, interleaving across all 12 channels.
- **NPS2**: two nodes per socket, one per half, 6-channel interleaving.
- **NPS4**: four nodes per socket, one per quadrant, 3-channel interleaving.

A separate option, **L3 cache as NUMA domain**, makes each Core Complex (CCX, a group of cores sharing one L3) its own NUMA domain in the ACPI **SRAT** (System Resource Affinity Table), the firmware table that assigns processors and memory ranges to proximity domains, which Linux turns into nodes.

**Animation: One socket as one node (NPS1) or four (NPS4)**
1. A simplified 12-channel server socket (the layout of AMD EPYC 9004 in Lenovo's tuning guide): four quadrants of cores, each next to 3 memory channels, joined by the on-package fabric.
2. NPS1, the default: one NUMA node per socket. Memory is interleaved across all 12 channels, so a core in quadrant 0 spreads its misses over every channel, near and far.
3. NPS4: four nodes per socket, one per quadrant, each interleaving only its own 3 channels. A thread whose pages are local now uses only the nearest channels.
4. The catch: under NPS4, a quadrant-0 thread reading pages that first touch put on node 3 makes a remote access inside one chip, and one node's 3 channels are a quarter of the socket's.

The trade-off follows from the interleaving. More nodes per socket means each node's memory is spread over fewer channels, so a thread with local pages uses only the nearest controllers, and NUMA-aware software keeps its traffic within a quadrant. Software that ignores placement gets the opposite: most of its memory is now on *other* nodes, and anything confined to one node has a quarter of the socket's channels. Lenovo's guide keeps NPS1 as the general default and suggests trying NPS2 or NPS4 for NUMA-optimized workloads; its low-latency tuning suggests testing the highest available NPS.

The split is a configuration, not a property of the chip: wICE lists servers with the same two Xeon Platinum 8360Y CPUs as 1 NUMA domain per CPU in one partition (thin nodes) and 2 in another (big memory nodes).

> **warn:** Node is not a synonym for socket. A two-socket box can show 2, 4 or 8 nodes depending on firmware settings, and two nodes can share one L3. Read the topology on the machine you run on instead of assuming one node per chip.

Reading a machine:

- `numactl --hardware`: nodes, their CPUs, size, free memory and the SLIT distances.
- `lscpu`: among sockets, cores and caches, the number of NUMA nodes and which CPUs belong to each.
- `/sys/devices/system/node/`: one `nodeN` directory per node with `cpulist`, `distance`, `meminfo` and `numastat`, plus `has_cpu` listing the nodes that have CPUs.
- [hwloc](https://www.open-mpi.org/projects/hwloc/)'s `lstopo`: the whole tree of packages, NUMA nodes (DRAM, HBM, CXL and others), shared caches, cores and hardware threads, and which node each network card, GPU or drive is attached to. Each PCI device also reports its node in `/sys/bus/pci/devices/.../numa_node` (-1 if unknown), taken from the firmware's `_PXM` proximity data.

```
numactl --hardware                     # nodes, CPUs, size, free, distances
lscpu | grep -i numa                   # node count and CPUs per node
ls /sys/devices/system/node/           # node0 node1 ... has_cpu online
cat /sys/devices/system/node/has_cpu   # nodes that have CPUs
cat /sys/devices/system/node/node1/cpulist
cat /sys/devices/system/node/node1/distance
grep MemFree /sys/devices/system/node/node*/meminfo
lstopo-no-graphics                     # hwloc: the whole tree as text
cat /sys/bus/pci/devices/0000:3b:00.0/numa_node   # a device's node
```
*Commands for reading a Linux machine's topology (the PCI address is a placeholder; list yours with lspci). Run them on a Linux server with several NUMA nodes to see a real topology.*

Some nodes have memory and no CPUs at all. The kernel's NUMA performance documentation calls a node that can issue memory requests (CPUs, or I/O devices) an **initiator** and a node holding memory a **target**; memory-only nodes are targets that provide no CPUs. Platforms that describe memory performance in the ACPI **HMAT** (Heterogeneous Memory Attribute Table) let Linux publish rated figures under `/sys/devices/system/node/nodeY/access0/initiators/`: `read_latency` and `write_latency` in nanoseconds, `read_bandwidth` and `write_bandwidth` in MiB/s. CXL memory expanders and on-package HBM appear this way. When a platform provides both tables, ACPI tells the OS to prefer HMAT's latency data over the SLIT. How Linux ranks such nodes into tiers and moves pages between them belongs to the *Tiered memory* and *CXL and memory disaggregation* courses.

> **key:** A NUMA node is whatever the firmware groups as CPUs plus nearest memory: a socket, half or a quarter of one, one L3 complex, or memory with no CPUs. Read numactl --hardware, lscpu and lstopo first; distances of 11 or 12 usually mean siblings in one socket.

**Quiz:** A two-socket server runs with SNC2, so it has four nodes. A thread on node 1 reads memory on node 0. What kind of access is that?
A. Cross-socket: every node other than your own is on the other chip
B. Local: SNC nodes share one memory controller
C. Same socket, sibling cluster: remote to node 1 but without crossing the socket link
D. Impossible: SNC forbids access between clusters

*Answer:* C. Same socket, sibling cluster: remote to node 1 but without crossing the socket link. With two clusters per socket, nodes 0 and 1 are the two halves of the first socket. The access leaves node 1's own memory but stays on the chip; the firmware typically rates it just above local (11 in the Beowulf table) rather than 21. Coherence still works everywhere, so no access is forbidden.

**Quiz:** A single-socket EPYC 9004 server is switched to NPS4. An unmodified program starts one loader thread that fills all its data, then runs threads on every core. What is the likely result?
A. No change: NUMA only matters with two sockets
B. Pages stay interleaved over all 12 channels as in NPS1
C. The kernel rejects NPS4 for programs that do not call libnuma
D. Most data lands on the loader's node, so 3 of 12 channels serve every core

*Answer:* D. Most data lands on the loader's node, so 3 of 12 channels serve every core. First touch still decides placement, now per quadrant. The loader's node gets the pages (while it has room), so every core's misses go to that quadrant's 3 channels, three quarters of them remote. NPS1 would have spread the same pages over all 12 channels.

## Lesson 3: First touch: the thread that writes a page first picks its node

Recall from the processes course that threads share one address space, and from OS basics (virtual memory) that `malloc` or `mmap` hands out *virtual* addresses. A physical page frame (a 4 KiB block of real memory) is attached only when the page is first accessed. That first access finds no physical page behind the virtual address, so the CPU raises a **page fault**: a trap into the kernel, which picks a free frame, maps it in, and lets the instruction run again. That moment is when Linux picks a node.

The rule comes from the kernel's default policy, **local allocation**: allocate the page on the node of the CPU that triggered the allocation. If that node has no free memory, fall back to other nodes in order of distance. The `set_mempolicy(2)` man page is explicit about timing (the number in parentheses is the manual section: 2 for system calls, 3 for library functions, 8 for administration commands). For anonymous memory, meaning memory not backed by a file (heap, stack, `MAP_ANONYMOUS`), the policy is applied when the page is *first touched* by a thread. This is widely called the **first-touch** rule.

**Predict:** An 8 GiB array is allocated with mmap. The main thread fills it with zeros, then 32 worker threads spread across both nodes each process a slice. Where do the pages live?

*Answer:* All of them on the main thread's node. Allocation (mmap) placed nothing; the main thread's writes caused every page fault, and local allocation put each page on the main thread's node. Half the workers now read remote memory for their whole run. The memory was placed by the *initializer*, not the *user*.

**Animation: Who writes first decides the node**
1. mmap only reserves 8 GiB of virtual address space. No physical page has been allocated, so no node has been chosen for any of it yet.
2. Version A: the main thread runs on node 0. Each first write to a page faults, and the default local policy allocates the page on the faulting CPU's node: node 0.
3. All 2,097,152 pages (8 GiB / 4 KiB) now sit on node 0. Later, workers on node 1 that process the second half will miss to remote memory on every cache miss.
4. Version B: each worker first pins itself to its node with numa_run_on_node, a libnuma call that limits the calling thread to one node's CPUs, so the scheduler will keep it on that node's CPUs.
5. Each worker writes its own half first. Faults now come from both nodes, so pages land where they will later be used.

**Animation: Page placement of an 8 GiB array (one cell = 1 GiB)**
1. After mmap: nothing is placed (dash). Worker T0 runs on node 0 and will process GiB 0 to 3; worker T1 runs on node 1 and will process GiB 4 to 7.
2. Serial init (Version A): the main thread on node 0 touches everything first, so every page lands on node 0.
3. Now the compute phase runs. T0's half is local, but all of T1's 4 GiB are remote: T1 pays the extra hop on every miss, and both workers share controller 0.
4. Parallel init (Version B): each pinned worker writes its own half first. Placement now matches use, and both memory controllers share the load.

The fix is to make the initialization look like the computation: same threads, same slices, same CPUs. Two details make it work.

- **Pin the threads.** If the scheduler moves the initializing thread to the other node mid-loop, pages follow the CPU it happened to be on. Pinning with `numa_run_on_node` (from libnuma, the NUMA helper library covered in lesson 4), `sched_setaffinity` or `numactl --cpunodebind` keeps placement predictable.
- **Use the same partition** in both phases, so each worker touches first exactly the pages it later uses.

> **warn:** Reading is not touching. The `mbind(2)` man page notes that a first *read* of an anonymous page maps a shared page of zeros held by the kernel; no page is allocated on your node until the first *write*. A warm-up loop that only reads does not place anything.

Two more consequences of the rule:

- Placement is sticky. A page stays on its node after it is allocated, even if every later user is on another node, unless something migrates it (lesson 7).
- Pages are the unit. A 4 KiB page is placed as a whole, so two threads on different nodes writing adjacent halves of one page share a node for it. With 2 MiB huge pages, which the kernel can use instead of 4 KiB pages so that one address translation covers more memory, the unit is 2 MiB / 4 KiB = 512 times bigger, so per-thread slices need to be larger to land on separate nodes.

> **key:** malloc chooses addresses, the first write chooses the node. Initialize data in parallel with the same pinned threads and the same partitioning that will later use it.

**Quiz:** A server allocates a large buffer pool at startup and fills it from a single loader thread. Benchmarks show workers on node 1 are slower than workers on node 0. Which change fixes placement with the least code?
A. Call malloc from each worker thread instead of the loader
B. Add a read-only warm-up pass on each worker after loading
C. Increase the size of the pool so it spans both nodes
D. Have each pinned worker write its own share of the pool during startup

*Answer:* D. Have each pinned worker write its own share of the pool during startup. Placement happens on the first write, not on malloc and not on a read (a first read of anonymous memory maps the shared zero page). Having each pinned worker write its share first puts those pages on the worker's node.

**Quiz:** Thread A (node 0) and thread B (node 1) each write half of the same 4 KiB page first, at nearly the same moment. Where does the page live?
A. On whichever node's thread faulted first; the other thread's half is remote
B. Split: 2 KiB on each node
C. On both nodes, as a coherent copy per node

*Answer:* A. On whichever node's thread faulted first; the other thread's half is remote. A page is the smallest unit of placement. The first fault allocates the whole page on the faulting CPU's node, and the second thread then accesses it remotely. Give each thread page-aligned slices to avoid this.

## Lesson 4: Memory policies: local, bind, preferred and interleave

First touch is just the default. Linux lets you override it with a **memory policy**: a *mode* plus an optional set of nodes. The policy is consulted only when a new page is allocated, so it decides where future pages go, not where existing pages are.

The modes, as described in the kernel's NUMA memory policy guide and `set_mempolicy(2)`:

Each mode is a constant whose MPOL prefix stands for memory policy.

- **MPOL_DEFAULT**: no policy at this scope; fall back to the next one (for a task, the system default). numa_maps prints it as `default`.
- **MPOL_LOCAL**: allocate on the faulting CPU's node; fall back to other nodes if it is full. This is what the system default does.
- **MPOL_BIND**: allocate only from the given nodes. If they are full, the allocation fails instead of using another node.
- **MPOL_PREFERRED**: try one node first, then fall back by increasing distance. **MPOL_PREFERRED_MANY** does the same with a set of nodes.
- **MPOL_INTERLEAVE**: spread pages round-robin across the given nodes. **MPOL_WEIGHTED_INTERLEAVE** (Linux 6.9) uses per-node weights from `/sys/kernel/mm/mempolicy/weighted_interleave/`.

**Animation: Where 8 pages land under each policy (2 nodes)**
1. A fresh 8-page range, faulted in by a thread running on node 1. Each policy below places the same 8 page faults differently.
2. Local (default, MPOL_LOCAL): every page goes to the faulting CPU's node, node 1, as long as node 1 has free memory.
3. Bind to node 0 (MPOL_BIND, numactl --membind=0): pages must come from node 0 even though the thread runs on node 1. If node 0 runs out, the allocation fails rather than spill over.
4. Preferred node 0 (MPOL_PREFERRED): try node 0 first. Here node 0 fills up after 5 pages, so the kernel falls back to the nearest node with free memory.
5. Interleave over nodes 0 and 1 (MPOL_INTERLEAVE): node chosen by page offset modulo 2 (for a range set with mbind; a process-wide interleave rotates per allocation). Which node gets the first page depends on the address; the alternation is what matters.
6. Weighted interleave with weights 5 and 2 (MPOL_WEIGHTED_INTERLEAVE): node 0 gets 5 pages for every 2 on node 1. Useful when nodes have unequal bandwidth.

Policies also have a **scope**. From most to least specific: a **VMA policy** on an address range, where a VMA (virtual memory area) is one contiguous mapping such as a heap or an mmap region (set with `mbind`), a **task policy** for a thread and the threads it later creates (set with `set_mempolicy`, inherited across `fork` and `exec`), and the **system default**. Shared memory objects (System V shared memory, the older `shmget` interface, or shared anonymous mappings) can carry a **shared policy** that every attaching process obeys. A fault uses the most specific policy that exists.

**Animation: Which policy decides a page fault**
1. When a page fault needs a new page, the kernel looks for the most specific policy that covers the address. Most programs set none, so the walk ends at the system default.
2. A process started under numactl --interleave gets a task policy. It covers every allocation of that thread and its children, so the walk stops there.
3. mbind on an address range installs a VMA policy, the most specific scope for private anonymous memory. It wins over the task policy for that range only.
4. For System V shared memory or shared anonymous mappings, mbind sets a shared policy on the object itself, so every process that faults pages in obeys it.

The `numactl` command sets a task policy and then runs your program, so it works on unmodified binaries:

- `numactl --cpunodebind=0 --membind=0 ./app` runs on node 0's CPUs and allocates only from node 0.
- `numactl --interleave=all ./bigdatabase` interleaves the whole process across all nodes (an example from the man page).
- `numactl --preferred=1 ./app` prefers node 1 and falls back elsewhere.
- `numactl --hardware` lists nodes, their CPUs, free memory and the distance table.

Inside a program, `mbind` applies a policy to one range, which is how you interleave just a large shared table while keeping per-thread data local. The libnuma library (`numa(3)`) wraps these calls, for example `numa_alloc_onnode` and `numa_alloc_interleaved`.

```
#include <numaif.h>      /* link with -lnuma */
#include <sys/mman.h>
#include <stdio.h>
#include <string.h>

size_t len = 1UL << 30;                        /* 1 GiB */
void *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
               MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);

unsigned long nodes = (1UL << 0) | (1UL << 1); /* nodes 0 and 1 */
/* VMA policy for this range only; install before first touch */
if (mbind(p, len, MPOL_INTERLEAVE, &nodes, 8 * sizeof nodes, 0) != 0)
    perror("mbind");

memset(p, 0, len);  /* faults pages in, alternating nodes 0 and 1 */
```
*Interleave one 1 GiB region across nodes 0 and 1 while the rest of the process keeps the default local policy.*

> **warn:** Setting a policy does not move pages that already exist. `mbind(2)` affects only new allocations unless you pass the flag `MPOL_MF_MOVE` (or `MPOL_MF_MOVE_ALL`, which also moves pages that other processes share, and so needs CAP_SYS_NICE, a Linux capability: one of the slices of root privilege a process can hold). Install the policy before the first touch, or ask for migration explicitly.

To move pages that already exist, Linux has two explicit tools.

- `move_pages(2)` works on a list of individual pages: give it the page addresses and a target node for each, and it reports the result per page in a `status` array. If the `nodes` argument is NULL it moves nothing and instead returns the node where each page currently lives, which is a precise per-page alternative to the per-mapping totals in `numa_maps`.
- `migratepages(8)` moves a whole running process: `migratepages PID from-nodes to-nodes`. Without administrative privileges it moves only pages not shared with other processes.

Huge pages add one wrinkle. The hugetlbfs pool of reserved huge pages is kept per node (`/sys/devices/system/node/nodeN/hugepages/`), so a bind policy can fail because *that node* has no free huge pages left even when other nodes do. The *Huge pages* course covers the pools.

```
# move every unshared page of process 4242 from node 0 to node 1
migratepages 4242 0 1

/* C: ask which node holds the page at p (link with -lnuma) */
#include <numaif.h>
void *pages[1] = { p };
int status[1];
move_pages(0, 1, pages, NULL, status, 0);   /* nodes NULL: query only */
printf("page %p is on node %d\n", p, status[0]);

# huge pages free on each node
cat /sys/devices/system/node/node*/hugepages/hugepages-2048kB/free_hugepages
```
*Explicit migration and per-page queries. pid 0 means the calling process. They need a Linux machine with at least two nodes.*

Interleave trades latency for bandwidth. With two nodes, half of every thread's misses are remote, but the traffic is spread over both memory controllers. The man page adds a limit: accesses to any *single* page are still served by one node, so a hot small structure gains nothing. Interleave suits large structures shared by all threads with no natural owner, such as a big hash table or a database buffer pool.

> **key:** Policy = mode + nodes + scope, applied at allocation time. Use bind for strict isolation, preferred when spilling over is acceptable, interleave for big shared data, and leave private per-thread data on the default local policy.

**Quiz:** A service is started with `numactl --membind=0` on a 2-node box. Node 0 has 64 GiB, node 1 has 64 GiB, and the service grows to 80 GiB. What happens?
A. The extra 16 GiB is allocated on node 1 automatically
B. The kernel switches the process to interleave mode
C. Allocations that node 0 cannot satisfy fail, because bind never falls back to node 1

*Answer:* C. Allocations that node 0 cannot satisfy fail, because bind never falls back to node 1. MPOL_BIND restricts allocation to the listed nodes. numactl(8) says allocation will fail when there is not enough memory on them. In practice a page fault the node cannot satisfy first reclaims or swaps on node 0, then the OOM killer acts within node 0 (lesson 8). If spilling to node 1 is acceptable, use --preferred=0 instead.

**Quiz:** You call `mbind(p, len, MPOL_INTERLEAVE, ...)` with flags 0 on a range that the program already filled with data from one thread on node 0. What changes?
A. Existing pages are rebalanced across both nodes immediately
B. Nothing for existing pages; only pages allocated later in the range are interleaved
C. The call fails because the range is already populated

*Answer:* B. Nothing for existing pages; only pages allocated later in the range are interleaved. Policies apply at allocation time. Without MPOL_MF_MOVE the existing pages stay on node 0. With MPOL_MF_MOVE the kernel tries to migrate them, though pages already on a listed node are not reshuffled into an interleave.

**Quiz:** Which data is the best candidate for interleaving?
A. A 40 GiB hash table read by threads on every node
B. Each worker thread's private 64 KiB scratch buffer
C. A 4 KiB counter page updated by all threads

*Answer:* A. A 40 GiB hash table read by threads on every node. Interleave helps big structures with no natural owner by spreading their traffic over all controllers. Private buffers belong on their owner's node, and a single page is always on one node, so interleaving a 4 KiB object does nothing.

**Quiz:** A process has run for an hour and you want to know exactly which node holds one specific hot page, without moving anything. What do you use?
A. numastat, which counts pages per node for each address
B. mbind with MPOL_MF_MOVE and the current node as the target
C. migratepages PID 0 0
D. move_pages with nodes set to NULL, which fills status with each page's current node

*Answer:* D. move_pages with nodes set to NULL, which fills status with each page's current node. With a NULL nodes array, move_pages(2) moves nothing and reports where each listed page lives. numastat's counters count allocations, and numastat -p only sums a process's memory per node, never per page; the other two are migration requests, not queries.

## Lesson 5: Worked example: what placement costs in latency and bandwidth

Now put numbers on the choices. Two effects matter, and they pull in different directions:

- **Latency**: each remote miss waits longer.
- **Bandwidth**: each memory controller and each interconnect direction can only move so many bytes per second, so where pages live decides which resource saturates first.

Start with latency. If a fraction $f$ of DRAM accesses are remote and remote accesses cost $r$ times the local latency $L$, the average miss latency is a weighted mean. A share 1 minus f of misses pays L, a share f pays r times L, and adding the two and factoring out L gives the formula below. For example, with half the misses remote (f = 0.5) and remote 20 percent slower (r = 1.2), the average is L times 1.1, so 100 ns becomes 110 ns.

$$
\bar{t} = (1-f)\,L + f\,rL = L\,\bigl(1 + f\,(r-1)\bigr)
$$
*Average DRAM latency when a fraction f of misses go to a node r times slower: L times 1 plus f times r minus 1, where f times (r minus 1) is the extra cost remote misses add.*

**Animation: Average miss latency vs fraction of remote accesses**
1. Model with L = 100 ns and remote 20 percent slower (Drepper's measured one-hop read penalty). Interleaving on 2 nodes makes half the misses remote: 110 ns on average.
2. A machine with a bigger remote penalty, ratio 2.0 (like a distance of 20 taken literally): interleave now averages 150 ns and all-remote 200 ns.
3. Simplified: this counts only latency per miss. Real cores overlap many misses, so throughput often depends more on bandwidth, which the next figure models.

For bandwidth, use a simple bottleneck model. The job finishes when the busiest resource finishes, so time is the maximum of bytes divided by capacity over every controller and link direction.

Assumed machine (round numbers, not a specific product): 2 nodes, 16 threads per node, each memory controller delivers 100 GiB/s, the interconnect carries 40 GiB/s in each direction. The job: 32 threads each stream their own 2 GiB slice, 64 GiB in total, 32 GiB per node's threads.

$$
T = \max_{\text{resource } k} \frac{\text{bytes through } k}{\text{capacity of } k}
$$
*Bottleneck model: controllers and each link direction are the resources.*

**Predict:** Under serial init (everything on node 0), which resource limits the run: controller 0 or the interconnect? Compute both times.

*Answer:* Controller 0 serves all 64 GiB: 64 / 100 = 0.64 s. Node 1's threads pull their 32 GiB across the link: 32 / 40 = 0.8 s. The **link** is the bottleneck at 0.8 s, an effective 80 GiB/s. The machine has 200 GiB/s of controller bandwidth, and this placement uses 40 percent of it.

**Animation: Time to stream 64 GiB under four placements (model)**
1. Serial init: all pages on node 0. Controller 0 must serve 64 GiB (0.64 s), and node 1's 32 GiB must cross the link at 40 GiB/s (0.8 s). The link is the bottleneck: 0.8 s.
2. Parallel first touch: each node's controller serves its own 32 GiB in 0.32 s, and nothing crosses the link. 0.32 s, an effective 200 GiB/s.
3. Interleave: controllers each serve 32 GiB (0.32 s), but half of every thread's data is remote, so 16 GiB crosses each link direction (0.4 s). 0.4 s: good, with no code change.
4. Run only on node 0 (cpunodebind=0, membind=0): all accesses local, but one controller serves 64 GiB (0.64 s) and half the cores sit idle. Local is not enough; you also need both controllers.

The four results, effective bandwidth = 64 GiB / time:

1. Serial init: 0.8 s, 80 GiB/s.
2. Parallel first touch: 0.32 s, 200 GiB/s.
3. Interleave: 0.4 s, 160 GiB/s.
4. Node 0 only: 0.64 s, 100 GiB/s.

The fix from lesson 3 is worth 2.5x here, and it costs a few lines of code. Interleave recovers most of it without touching code, which is why `numactl --interleave=all` is a common first step for software that cannot be changed.

> **warn:** Simplified model: it ignores caches, assumes perfect overlap, symmetric links and that threads can saturate their controller. Real numbers differ by machine, so measure with your workload: lesson 6 shows how, and reruns this model with published measurements. The *ordering* of the options is what the model teaches.

> **key:** Good NUMA placement does two things at once: it keeps misses local (latency) and it spreads traffic over every memory controller (bandwidth). Losing either one can cost more than the latency penalty alone suggests.

**Quiz:** In the model, the interconnect is upgraded to 80 GiB/s per direction. What is the new time for the interleave placement?
A. 0.2 s
B. 0.4 s
C. 0.64 s
D. 0.32 s

*Answer:* D. 0.32 s. Each link direction now carries 16 GiB at 80 GiB/s = 0.2 s, but each controller still needs 32 / 100 = 0.32 s. The maximum is 0.32 s, so interleave now matches parallel first touch in bandwidth (its misses are still slower on average).

**Quiz:** A latency-bound service (pointer chasing, one outstanding miss at a time) runs one thread per node. Which placement is best for it?
A. Keep each thread's data on its own node
B. Interleave all memory, to use both controllers
C. Bind everything to node 0 for predictability

*Answer:* A. Keep each thread's data on its own node. With one outstanding miss at a time, bandwidth is not the limit; every miss pays the latency. Local placement gives f = 0, the lowest average latency. Interleave would make half the misses remote.

## Lesson 6: Lab: measuring local and remote latency and bandwidth

Lesson 5 priced placements with assumed numbers. This lab shows how to measure them. The tiny version: run the same pointer chase twice on the same core, once with its memory on node 0 and once on node 1. Nothing else changes, so the difference in nanoseconds per load is the remote penalty.

Running this lab needs a Linux server with several NUMA nodes, numactl, libnuma and Linux perf. Every command here is what you would run on such a server, and the results are published measurements from named machines.

**Latency.** Reuse the pointer-chase harness from the *Cache hierarchy* course's lab: one random cycle with one list element per cache line, so each load depends on the last and prefetchers have no pattern. Run it under `numactl`: `--cpunodebind=0` keeps the thread on node 0's CPUs and `--membind=0` or `--membind=1` sets the task policy before the program allocates, so its pages fault in on the chosen node. Read the largest working set, far beyond the L3.

**Bandwidth.** A small libnuma program pins N threads to one node, gives each its own 1 GiB buffer on the chosen node (`numa_alloc_onnode`) or interleaved (`numa_alloc_interleaved`), writes it once so the pages are placed, waits until every thread is ready and then streams it. Sweep N: GB/s grows with threads until the controller or the link saturates.

```
# latency: the Cache hierarchy course's chase.c, placed by numactl
cc -O2 chase.c -o chase
numactl --cpunodebind=0 --membind=0 ./chase 64    # local
numactl --cpunodebind=0 --membind=1 ./chase 64    # remote

# bandwidth: sweep threads, memory local, remote, interleaved
cc -O2 numabw.c -o numabw -lnuma -lpthread
for t in 1 2 4 8 16 32; do
  ./numabw 0 0 $t; ./numabw 0 1 $t; ./numabw 0 -1 $t
done

# remote share from generic counters, if this CPU maps them
perf stat -e node-loads,node-load-misses ./numabw 0 1 16

# Intel's tool measures all of this; as root it turns prefetchers off
mlc --latency_matrix
mlc --bandwidth_matrix
```
*Shown as you would run it on a two-node Linux server with numactl installed. Read chase's last row (262144 KB, that is 256 MiB): far past any L3.*

```
// numabw.c: read bandwidth, threads on CPU_NODE, data on MEM_NODE
// ./numabw CPU_NODE MEM_NODE THREADS   (MEM_NODE -1: interleave all)
#include <numa.h>
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#define BYTES (1UL << 30)            /* 1 GiB per thread, far past L3 */
static int cpu_node, mem_node, nt;
static atomic_int ready;
static double ns(void) { struct timespec t;
  clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec * 1e9 + t.tv_nsec; }
static void *reader(void *out) {
  numa_run_on_node(cpu_node);        /* pin before touching memory */
  long *a = mem_node < 0 ? numa_alloc_interleaved(BYTES)
                         : numa_alloc_onnode(BYTES, mem_node);
  for (size_t i = 0; i < BYTES / 8; i++) a[i] = i;  /* place pages */
  atomic_fetch_add(&ready, 1);
  while (atomic_load(&ready) < nt) ; /* stream together */
  long s = 0; double t0 = ns();
  for (int r = 0; r < 4; r++)
    for (size_t i = 0; i < BYTES / 8; i++) s += a[i];
  *(double *)out = 4.0 * BYTES / (ns() - t0);     /* GB/s */
  numa_free(a, BYTES); return (void *)s;
}
int main(int argc, char **argv) {
  if (argc < 4 || numa_available() < 0) return 1;
  cpu_node = atoi(argv[1]); mem_node = atoi(argv[2]); nt = atoi(argv[3]);
  pthread_t th[256]; double gbs[256], sum = 0;
  for (int i = 0; i < nt; i++) pthread_create(&th[i], 0, reader, &gbs[i]);
  for (int i = 0; i < nt; i++) { pthread_join(th[i], 0); sum += gbs[i]; }
  printf("%d threads, cpu node %d, mem %d: %.1f GB/s\n",
         nt, cpu_node, mem_node, sum);
}
```
*Build with cc -O2 numabw.c -o numabw -lnuma -lpthread. It needs libnuma and at least two nodes; the code is syntax-checked against the numa(3) declarations.*

Published runs exist for exactly this. KU Leuven's VSC documents Intel's Memory Latency Checker (MLC) v3.10 on its clusters. On [wICE](https://docs.vscentrum.be/leuven/tier2_hardware/memory_bandwidth_and_latency_wice.html) the servers have two Xeon Platinum 8360Y (Ice Lake) chips with 36 cores and one NUMA node each; on [Genius](https://docs.vscentrum.be/leuven/old_hardware/genius/memory_bandwidth_and_latency_genius.html), two Xeon Gold 6240 (Cascade Lake) with 18 cores each. MLC could not switch off the hardware prefetchers (that needs root and the msr driver), so it measured latency with random access, the same defence the pointer chase uses.

**Animation: Measured idle latency, local vs remote (Intel MLC)**
1. wICE, two Xeon Platinum 8360Y (Ice Lake): node 0 reading its own memory takes 89.2 ns, node 1's memory 142.7 ns. Remote is 1.60 times local.
2. Genius, two Xeon Gold 6240 (Cascade Lake): 80.8 ns local, 140.4 ns remote, a ratio of 1.74. Both are random-access idle latencies from MLC v3.10.
3. Compare lesson 1's 2007 Opteron: one hop cost 9 percent more (AMD's figure) to 20 percent (Drepper's streaming test). A cross-socket miss on these machines costs 60 to 74 percent more.

**Predict:** On wICE, remote latency is 1.60 times local. All threads of node 0 now stream from node 1's memory instead of their own. Predict the bandwidth ratio.

*Answer:* About 3.2 times less: 55.7 GB/s remote against 175.7 GB/s local. Bandwidth from another socket is capped by the socket link, which carries far less than one node's memory controllers deliver, so the latency ratio says nothing about it. Cascade Lake shows the same: 1.74x latency, 3.3x bandwidth.

**Animation: Measured read bandwidth from one node's threads (Intel MLC)**
1. wICE, all threads on node 0 reading: 175.7 GB/s from node 0's memory, 55.7 GB/s from node 1's. Remote gets 32 percent of local.
2. Genius: 113.1 GB/s local, 34.3 GB/s remote, 30 percent. MLC counts 1 MB/s as 10^6 bytes per second; the figures are its read-only bandwidth matrix.
3. Lesson 5's model assumed a link at 40 percent of a controller (40 vs 100 GiB/s). These machines measure 30 to 32 percent: the model's ordering holds, and its link was optimistic.

How does this compare with the firmware's estimate? The VSC pages do not publish their SLIT tables, but the two-socket machines elsewhere in this course report 21 for the other socket (the Beowulf box in lesson 2, and Jeremy Cole's 2010 server from lesson 8, whose post prints distances 10 and 21). Read literally, 21 promises 2.1 times the local cost. The measured idle-latency ratios are 1.60 and 1.74, and the bandwidth ratios above 3: one number cannot describe both, which is why lesson 1 called the table a hint.

**Animation: Loaded latency on wICE: the controller saturating**
1. MLC's loaded-latency test on wICE: background threads generate read traffic while one thread measures latency. At light load, latency sits near the 89 ns idle value.
2. Up to about 170 GB/s latency rises only to 110 ns. Past 300 GB/s it climbs steeply, reaching 264 ns at 352 GB/s, the system's peak: requests now queue at the memory controllers.
3. This is why lesson 5's bandwidth model matters: a saturated controller raises every miss's latency far more than the remote penalty does. Loaded latency is covered in depth by the Prefetching course.

**Animation: Lesson 5's four placements with wICE's measured capacities**
1. Same 64 GB job as lesson 5, now with each controller at 175.7 GB/s and the link at 55.7 GB/s per direction. Serial init: the link carries node 1's 32 GB in 0.575 s.
2. Parallel first touch: 32 GB per controller, 0.182 s, an effective 351 GB/s. Interleave: 16 GB per link direction, 0.287 s. Node 0 only: 64 GB on one controller, 0.364 s.
3. Simplified: the link figure was measured with one direction busy and controllers also serve remote readers. The fix is worth 3.2x here, against 2.5x in the round-number model.

**Counters.** `perf_event_open(2)` defines a generic *node* cache "for measuring local memory accesses", which `perf` names `node-loads` and `node-load-misses`. Each CPU model maps them in the kernel's [Intel event tables](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/x86/events/intel/core.c): for Golden Cove cores, `node-loads` is OCR.DEMAND_DATA_RD.LOCAL_DRAM and `node-load-misses` is OCR.DEMAND_DATA_RD.REMOTE_DRAM, demand data reads served by local and by remote DRAM. The mapping differs by model: on Nehalem and Sandy Bridge `node-loads` counts all DRAM reads (then $f$ = misses / loads), and some tables list the pair as unsupported; then use the vendor's remote-DRAM event from `perf list`. The remote fraction is $f = \text{misses} / (\text{loads} + \text{misses})$, and lesson 5's formula turns it into an average: with wICE's $L = 89.2$ ns and remote 142.7 ns, $f = 0.5$ gives the midpoint, about 116 ns. Sampling individual loads with their data source (`perf mem`) belongs to the *Hardware performance counters* course.

> **warn:** Pitfalls. Automatic NUMA balancing can migrate a remote buffer placed by first touch to the local node mid-run (MLC disables balancing to measure remote latency); a bind policy such as --membind keeps it in place. Prefetchers hide latency unless disabled or defeated. Frequency changes and THP, which alters TLB costs (*Huge pages* course), shift results between runs. Repetitions and noise: the *Microbenchmarking pitfalls* course.

> **key:** Measure both numbers: dependent-load latency with a pointer chase, and streaming bandwidth with many threads, each with memory local, remote and interleaved. On these two Intel two-socket servers remote latency is about 1.6 to 1.7x local while remote bandwidth is about a third.

**Quiz:** On wICE, remote latency is 1.6 times local but node 0's threads get only 55.7 GB/s from node 1's memory against 175.7 GB/s locally. Why is the bandwidth penalty so much larger?
A. The DRAM on node 1 is a slower memory type
B. The socket link carries less than one node's controllers deliver, so it caps cross-socket bandwidth whatever the latency
C. MLC measured the remote case with prefetchers disabled
D. Remote reads must be written back to node 0 first

*Answer:* B. The socket link carries less than one node's controllers deliver, so it caps cross-socket bandwidth whatever the latency. Both nodes use the same DRAM. With many threads streaming, throughput is limited by the narrowest resource on the path, and for remote reads that is the inter-socket link. Latency and bandwidth are separate limits, as the worked example's model said.

**Quiz:** One thread streams an array with a fixed number of cache misses in flight. By Little's law (the *Prefetching* course), bandwidth = lines in flight x line size / latency. Moved from local to remote memory on wICE, about what fraction of its bandwidth does it keep?
A. All of it: one thread cannot saturate the link
B. About a third, the same as the all-threads ratio
C. About 62 percent, since 89.2 / 142.7 = 0.625
D. About 16 percent, the latency ratio squared

*Answer:* C. About 62 percent, since 89.2 / 142.7 = 0.625. With the same lines in flight, bandwidth scales with 1 / latency: 89.2 / 142.7 = 0.625. One thread is limited by its own misses in flight, not by the link; the one-third ratio appears only when enough threads saturate the link. Prefetchers that put more lines in flight would raise both cases.

**Quiz:** A thread on node 1 first-touches a buffer, then a thread pinned to node 0 chases through it. The time per load starts at 140 ns and drifts down to about 90 ns over a minute, with nothing else changed. What is the most likely cause?
A. Automatic NUMA balancing migrated the buffer's pages to the local node
B. The pointer chase's cycle got shorter
C. The CPU warmed up and its clock rose by 50 percent
D. The SLIT table was updated at run time

*Answer:* A. Automatic NUMA balancing migrated the buffer's pages to the local node. Balancing samples accesses with hinting faults and moves pages toward the CPU that uses them, so a deliberately remote buffer becomes local. MLC disables balancing for remote measurements for this reason; do the same (kernel.numa_balancing=0) while measuring, or place the buffer with a bind policy, which balancing does not override.

## Lesson 7: Keeping threads near their data: pinning, balancing and diagnosis

Placement is half the problem. The other half is that threads move. The kernel's NUMA overview explains that the scheduler knows the topology through scheduling domains: it groups CPUs into nested levels, such as the cores of one socket and then all sockets, and balances load more reluctantly across the outer levels, where a move costs more. It tries not to migrate tasks to distant nodes, but under enough load imbalance a task can still move to another node, away from the memory it already allocated.

There are two ways to keep threads and data together.

- **Pin**: restrict the thread to one node's CPUs with `taskset` (a command that sets which CPUs a process may run on), `numactl --cpunodebind`, `sched_setaffinity(2)` or `numa_run_on_node`. Placement becomes predictable. The cost is flexibility: the scheduler can no longer move work to idle CPUs elsewhere.
- **Let the kernel move memory**: **automatic NUMA balancing** (the sysctl `kernel.numa_balancing`, a kernel setting you change at run time through `/proc/sys`) watches which node accesses each page and migrates pages toward their users.

Automatic NUMA balancing, per the kernel sysctl docs, works by sampling: it periodically unmaps pages of a task and traps the resulting page faults (NUMA *hinting* faults). At fault time it knows which CPU touched which page, and decides whether the page should be migrated to the local node. Scan rate is tunable through `scan_delay_ms`, `scan_period_min_ms`, `scan_period_max_ms` and `scan_size_mb` under `/sys/kernel/debug/sched/numa_balancing/`.

Balancing also moves threads. The scheduler records which node holds most of each task's hinting faults, its *preferred node*, and periodically tries to move the task to a CPU there; tasks that fault on the same pages are joined into a *NUMA group* and placed together (`numa_migrate_preferred` and `struct numa_group` in [kernel/sched/fair.c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/kernel/sched/fair.c)).

**Animation: Automatic NUMA balancing with hinting faults**
1. The thread runs on node 1, but its page P sits on node 0 (placed by an earlier first touch). Every miss on P is remote.
2. Periodically the kernel scans the next chunk (scan size) of the task's address space and unmaps those pages so the next access traps.
3. The thread touches P again and takes a NUMA hinting fault. This fault exists only to sample who accesses what.
4. The handler sees the access came from node 1 while P lives on node 0, and decides P should move. Simplified: real kernels apply heuristics before migrating.
5. The mapping is restored and the access completes. Later misses on P are local. The cost was a fault plus a page copy.
6. If pages are found well placed, the scan delay grows and sampling slows; if not, it shrinks. Overhead tracks how wrong placement is.

> **warn:** Balancing is not free. The kernel docs say the unmapping and extra faults cost overhead that is *ideally* offset by better locality, with no universal guarantee, and that it should be disabled when the workload is already bound to NUMA nodes. Workloads that are already pinned and carefully placed are the natural candidates to turn it off.

Is automatic balancing helping? `/proc/vmstat` counts its work (names from the kernel's `mm/vmstat.c`; the cgroup v2 docs describe all but the `_local` one):

- `numa_pte_updates`: pages whose page table entries were changed to produce hinting faults.
- `numa_hint_faults`: hinting faults taken.
- `numa_hint_faults_local`: those where the page was already on the faulting CPU's node.
- `numa_pages_migrated`: pages balancing moved.

The ratio `numa_hint_faults_local / numa_hint_faults` is the share of sampled accesses that were already local. If it stays high while faults keep arriving, balancing is paying overhead to confirm good placement; if it rises after start-up while `numa_pages_migrated` levels off, it fixed something. Setting `kernel.numa_balancing=2` selects a different mode, memory tiering, which the *Tiered memory* course owns.

To diagnose placement, read what the kernel already counts.

- `numactl --hardware`: nodes, CPUs per node, free memory per node, distances.
- `/proc/PID/numa_maps`: one line per memory range with its policy and `N0=`, `N1=` page counts per node. This is the ground truth for *where a process's pages are*.
- `numastat` or `/sys/devices/system/node/node*/numastat`: per-node allocation counters.

A worked `numa_maps` line, taken from the kernel's proc documentation:

`3206800000 default file=/lib64/libc-2.12.so mapped=59 mapmax=21 active=55 N0=41 N3=18 kernelpagesize_kB=4`

- `3206800000`: start address of the mapping.
- `default`: its memory policy (here none was set, so the task or system default applies).
- `file=...`: the mapping is backed by libc's file; a line without `file=` is anonymous memory, and an `anon=` count gives anonymous pages (copy-on-write pages of a private file mapping count too).
- `mapped=59`: 59 pages are mapped; `mapmax=21` is the most processes mapping any one page; `active=55` pages are on the active list.
- `N0=41 N3=18`: 41 pages are on node 0 and 18 on node 3, so about 69 percent of this mapping is on node 0.
- `kernelpagesize_kB=4`: the pages are 4 KiB, so multiply counts by 4 KiB for bytes. A hugetlbfs mapping shows 2048 and counts huge pages; a THP mapping still shows 4 and counts 4 KiB pages.

The numastat counters, from the kernel docs:

- `numa_hit`: a process wanted this node and got it.
- `numa_miss`: a process wanted another node but got memory from this node.
- `numa_foreign`: a process wanted this node but got memory from another node.
- `local_node` / `other_node`: the allocating process ran on this node / on another node.
- `interleave_hit`: interleaving wanted this node and succeeded.

All of them count **allocations**, not memory accesses.

**Predict:** Recall the serial-init example: the main thread on node 0 allocates 64 GiB (16,777,216 pages of 4 KiB), then threads on both nodes read it. What do node 0's numastat counters show for those pages?

*Answer:* 16,777,216 more `numa_hit` and `local_node`, and zero `numa_miss`. Every allocation was local *to the allocating thread*, so the counters look perfect. Yet half the later reads are remote. numastat cannot see this; `numa_maps` (all pages on N0) plus knowing where the workers run can, and so can hardware performance counters for remote DRAM accesses.

> **tip:** Writes shared across nodes are costly even with perfect page placement: each write moves the cache line between sockets through the coherence protocol. The kernel's own memory policy code avoids atomic reference counting on hot paths for exactly this reason (cache lines bouncing between CPUs and NUMA nodes). Keep frequently written data, like counters and locks, per node: lesson 8 shows a per-node counter and NUMA-aware locks.

A practical checklist for a NUMA server:

1. Check the topology with `numactl --hardware` and `lstopo` (lesson 2): how many nodes per socket, and which are siblings.
2. Decide ownership: private data stays with its thread; big shared data is interleaved.
3. Initialize in parallel from the threads that will use the data, and pin those threads.
4. Verify with `numa_maps` and measure (lesson 6). Turn automatic balancing off only if the workload is bound and placement is already right.

> **key:** Locality needs both halves: pages on the right node, and threads that stay there. Pin, or let NUMA balancing migrate pages, and verify placement with numa_maps rather than allocation counters.

**Quiz:** A database pins each worker to one node and places every buffer by first touch from those pinned workers. Profiling shows time spent in page faults on pages that never move. What is the most likely fix?
A. Enable MPOL_INTERLEAVE on all buffers
B. Use smaller pages so faults are cheaper
C. Disable automatic NUMA balancing for this workload

*Answer:* C. Disable automatic NUMA balancing for this workload. These are NUMA hinting faults from automatic balancing sampling pages that are already correctly placed. The kernel docs recommend disabling balancing when the workload is already bound to NUMA nodes.

**Quiz:** numastat shows numa_miss = 0 and numa_foreign = 0 on every node, yet threads on node 1 see slow memory. Which explanation fits?
A. Allocations were local to the allocating thread, but the pages are used by threads on another node
B. The counters are broken on this kernel
C. Node 1 has no memory, so its CPUs never miss

*Answer:* A. Allocations were local to the allocating thread, but the pages are used by threads on another node. numastat counts where allocations were satisfied relative to the allocator's preference. A single initializer thread produces perfect counters while the consumers on node 1 read remotely. Check /proc/PID/numa_maps for page locations.

**Quiz:** An API server's threads are spread over both nodes and the scheduler often moves them. Each request touches small, short-lived data. What is a reasonable default?
A. Pin every thread and bind all memory to node 0
B. Leave the default local policy, and consider automatic NUMA balancing rather than hand placement
C. Interleave all memory with numactl --interleave=all

*Answer:* B. Leave the default local policy, and consider automatic NUMA balancing rather than hand placement. Short-lived per-request data is usually allocated and used by the same thread, so local allocation already places it well. Hard pinning removes scheduler flexibility, and binding to one node wastes the other controller. Hand tuning pays off for large, long-lived data.

**Quiz:** Over a minute, a pinned and carefully placed service shows numa_hint_faults growing by about 2 million, numa_hint_faults_local by nearly the same amount, and numa_pages_migrated barely moving. What does that say?
A. Balancing is migrating most of the hot pages, so leave it on
B. The service's memory is mostly remote and needs interleaving
C. The counters only count allocations, so nothing can be concluded
D. Placement is already local; balancing is spending faults to confirm it, a case for turning it off

*Answer:* D. Placement is already local; balancing is spending faults to confirm it, a case for turning it off. A local-fault ratio near 1 with almost no migrations means the sampled pages were already on the right node. The kernel docs advise disabling balancing when a workload is already bound to nodes; these counters are how you confirm that it is.

## Lesson 8: Designing NUMA-aware software, and how placement fails in production

So far each lesson tuned one program's placement. Real servers are built around it. Tiny example: a key-value server on 2 nodes with one shared request queue. Any worker can pick any request, so a request for a key stored on node 0 lands on a node 1 worker about half the time, and every miss on that key is remote.

The structural fix is to **partition by node**: one worker pool, request queue and memory arena per node, and a router that sends each request to the node that owns its data. You shard by node rather than by thread. The *Tail latency* course has a measured case: Memcached spread over two sockets had a worse tail because its memory sat on one node, and one instance per node fixed it.

**Animation: Shard by node: one pool, queue and arena per node**
1. Common naive layout: one shared queue, workers on both nodes, and data placed by whichever thread touched it first. Any worker may touch any shard, so about half the misses are remote.
2. Shard by node: the router sends each request to the node that owns its key. Each node has its own queue, pinned workers and memory arena, so a request's misses stay local.
3. The cost moves to the router: a skewed key distribution overloads one node while the other idles, which a shared queue would have absorbed. Sharding trades load balance for locality.

Data that every node reads needs a decision: **replicate** or **interleave**. Take a 2 GiB read-mostly routing table on a 2-node server.

- **Replicate**: one copy per node, 4 GiB in total, so it costs 2 GiB extra and every miss is local. Writes must update every copy.
- **Interleave** (lesson 4): one 2 GiB copy, but half of each thread's misses are remote, and that half also uses link bandwidth.

With wICE's measured latencies, interleaving raises the average miss from 89.2 to 115.9 ns, 30 percent. For read-mostly data that fits several times over in RAM, replicas usually win; interleave what is large, written often, or both.

**Animation: Read-mostly table: replicate or interleave (wICE latencies)**
1. Average miss latency from lesson 5's formula with wICE's L = 89.2 ns and r = 1.60. A replica on every node makes every miss local: 89.2 ns.
2. Interleaving over 2 nodes makes half the misses remote: (89.2 + 142.7) / 2 = 115.9 ns. Over 4 nodes, three quarters are remote: 129.3 ns.
3. All remote: 142.7 ns. Simplified: the 4-node bar assumes every remote node costs the same r, which sub-NUMA siblings do not, and it ignores the link bandwidth the remote half uses.

**Locks and counters.** A lock taken by threads on both sockets moves its cache line across the link on many handoffs. On wICE, MLC measured a cache-to-cache transfer of a modified line at 127 ns between sockets against 64 ns within one. A **NUMA-aware lock** reduces those trips by handing the lock to a waiter on the holder's socket first. Earlier designs were hierarchical, one sub-lock per socket, so they need space that grows with the socket count. Dave Dice and Alex Kogan's [Compact NUMA-Aware Locks](https://arxiv.org/abs/1810.05600) (CNA) fit in one word: a variant of the MCS lock (a queue lock where each waiter spins on its own queue entry; see the *Mutexes, spinlocks and futexes* course) whose waiters form two queues, those on the holder's socket and the rest. The authors built it into qspinlock, the kernel's spinlock, for their evaluation; mainline [kernel/locking](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/kernel/locking) has no CNA code. Preferring local waiters trades fairness for locality, so such a lock must eventually serve the other queue.

Counters follow the same idea without a lock: give each node its own slot, in that node's memory and on its own cache line, add to the local slot and sum the slots only when someone reads the total. Writes stay on one node; the rare reader pays the remote reads. Why one shared line is slow, in coherence terms, is the *False sharing* course's subject.

```
#define _GNU_SOURCE
#include <numa.h>
#include <sched.h>
#include <stdatomic.h>
#define MAX_NODES 64
struct slot { _Alignas(64) atomic_long n; };
static struct slot *slot[MAX_NODES];

void counter_init(void) {       /* each node's slot in that node's memory */
  for (int i = 0; i <= numa_max_node(); i++)
    slot[i] = numa_alloc_onnode(sizeof(struct slot), i); /* a page each */
}
void counter_add(long v) {      /* writers touch only their own node */
  int node = numa_node_of_cpu(sched_getcpu());
  atomic_fetch_add_explicit(&slot[node]->n, v, memory_order_relaxed);
}
long counter_read(void) {       /* the rare reader pays the remote reads */
  long s = 0;
  for (int i = 0; i <= numa_max_node(); i++)
    s += atomic_load_explicit(&slot[i]->n, memory_order_relaxed);
  return s;
}
```
*A per-node counter with libnuma. A thread may migrate between reading its CPU and adding; the atomic add keeps the total correct either way. It needs libnuma on a multi-node Linux machine; syntax-checked only.*

**Runtimes and databases** build these choices in. [JEP 345](https://openjdk.org/jeps/345) (JDK 14) made Java's G1 collector NUMA-aware under `-XX:+UseNUMA`: heap regions are spread evenly over the nodes at start-up, and a thread allocating new objects preferentially gets a free region on the node it is bound to, so young objects stay local; the old generation is not kept node-local. The JEP notes the parallel collector had been NUMA-aware for many years. MySQL's `innodb_numa_interleave` (MySQL 8.4 manual, InnoDB options) sets MPOL_INTERLEAVE for mysqld while the InnoDB buffer pool is allocated, then restores MPOL_DEFAULT; it defaults to on where MySQL was built with NUMA support.

**Devices** sit on one node too. Each PCI device reports its node in `/sys/bus/pci/devices/.../numa_node`. A network card's DMA buffers, the CPU that takes its interrupt and the thread that consumes its packets should share that node. The kernel's networking scaling guide suggests at least one RSS receive queue per memory domain (a set of CPUs sharing a memory level such as a NUMA node), and pointing RPS at CPUs in the interrupting CPU's memory domain; interrupt CPUs are set in `/proc/irq/N/smp_affinity`. The *Kernel bypass* course owns RSS itself. In Kubernetes, the kubelet's Topology Manager aligns CPU, memory (with the Memory Manager enabled) and device allocations per container (per pod with the pod scope); with the `single-numa-node` policy it rejects a pod whose resources cannot all come from one node.

Now the failures. **Node-local exhaustion**: under the default local policy, one node can fill up while another has free memory. What happens next is set by `vm.zone_reclaim_mode`. At 0, the default, allocations are satisfied from other nodes. Nonzero bits make the allocator reclaim locally first: 1 turns zone reclaim on, 2 lets it write out dirty pages, 4 lets it swap. The kernel docs say to leave it disabled for file servers and workloads that benefit from cached data, since caching matters more than locality, and to consider it only when each partition of the workload fits within one node.

The classic case is Jeremy Cole's 2010 *MySQL swap insanity* post. A server with 64 GB of RAM in two nodes ran MySQL with a 48 GB InnoDB buffer pool, and Linux swapped out large amounts of memory, buffer pool pages included, though the system was never short of memory overall. `numa_maps` showed why: under the default policy the pool's single big allocation filled node 0 first and spilled the rest to node 1. With node 0 out of free memory, allocations on node 0 swapped pages out instead of the kernel freeing cache on node 1. Cole notes that zone_reclaim_mode did not seem to help. The fix was one line: start mysqld under `numactl --interleave all`. DBT2 benchmarks showed identical performance in the normal case, and the repeatable swapping stopped.

```
# before: default policy (lines joined; Cole wrapped them)
2aaaaad3e000 default anon=13240527 dirty=13223315 swapcache=3440324 active=13202235 N0=7865429 N1=5375098
# after: numactl --interleave all
2aaaaad3e000 interleave=0-1 anon=13359067 dirty=13359067 N0=6679535 N1=6679532

# numamaps.py: GiB per node for each mapping in a numa_maps file
import re, sys
for line in open(sys.argv[1]):
    f = line.split()
    if len(f) < 2 or f[0].startswith('#'): continue
    m = re.search(r'kernelpagesize_kB=(\d+)', line)
    kb = int(m.group(1)) if m else 4    # Cole's lines omit it
    nodes = re.findall(r'\b(N\d+)=(\d+)', line)
    print(f[0], f[1], {k: round(int(v) * kb / 2**20, 2) for k, v in nodes})

$ python3 numamaps.py cole.txt     # GiB per node, 4 KiB pages assumed
2aaaaad3e000 default {'N0': 30.0, 'N1': 20.5}
2aaaaad3e000 interleave=0-1 {'N0': 25.48, 'N1': 25.48}
```
*The buffer pool's numa_maps lines from Jeremy Cole's post, saved as cole.txt, a 9-line parser and its output: parsing text needs no NUMA machine. The lines show no page size, so 4 KiB is assumed.*

**Animation: MySQL swap insanity: buffer pool pages per node**
1. Cole's server: 64 GB in two nodes, 32276 and 32320 MiB as numactl printed them (31.5 and 31.6 GiB). The InnoDB buffer pool is configured at 48 GB.
2. Default policy: the pool's mapping holds 30.0 GiB on node 0 and 20.5 GiB on node 1. Node 0 is nearly full with one allocation and, per Cole, ran out of free memory once other processes took the rest.
3. With node 0 exhausted, a local allocation there made the kernel swap out pages, including buffer pool pages, although node 1 still held memory used only for caches.
4. Fix: start mysqld under numactl --interleave all. The pool splits 25.5 / 25.5 GiB, both nodes keep room for caches, and in Cole's repeatable tests the swapping stopped.

**Bind policies and containers.** `numactl --membind` and a cgroup's `cpuset.mems` (the nodes a container's tasks may allocate from) both make the allowed nodes a wall. When they fill, `numactl(8)` says allocation fails, and the kernel's OOM killer looks only at the allowed nodes: [mm/oom_kill.c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/mm/oom_kill.c) classifies the event as CONSTRAINT_MEMORY_POLICY or CONSTRAINT_CPUSET, sizes it by the allowed nodes' memory plus swap, and logs `oom-kill:constraint=...,nodemask=...`. A process can be killed while `free` shows plenty: check that constraint field first.

> **warn:** Interleaving everything is not a cure-all. Cole's post also suggests keeping per-query memory on the local policy and interleaving only the shared pool. Interleave big shared structures, keep private data local, and keep headroom on every node so no single node runs dry.

> **key:** Design for nodes: shard work and memory per node, replicate read-mostly data when RAM allows, keep written lines and device paths node-local. In production, watch per-node free memory, not just the total, and read the OOM constraint before blaming a leak.

**Quiz:** A service pinned with numactl on a 2-node server is OOM-killed while the machine shows 60 GiB free. What is the most likely cause?
A. A memory leak that free does not see
B. Its memory is bound to one node (--membind or cpuset.mems) and that node filled up
C. Interleaving put half its pages on a node that was full
D. Automatic NUMA balancing migrated too many pages

*Answer:* B. Its memory is bound to one node (--membind or cpuset.mems) and that node filled up. With a bind policy or cpuset, only the allowed nodes count. The OOM killer reports constraint=CONSTRAINT_MEMORY_POLICY or CONSTRAINT_CPUSET and sizes the event by those nodes. The free memory sits on the other node, which the service may not use. Interleave and preferred policies fall back instead of failing.

**Quiz:** A read-only 1 GiB lookup table is hit by threads on all 4 nodes of a server with 256 GiB of RAM. Replicate or interleave?
A. Replicate: 3 GiB extra (about 1.2 percent of RAM) makes every lookup local
B. Interleave: replication always wastes memory
C. Interleave: three quarters remote is the same cost as local
D. Neither: bind the table to node 0 so it has one home

*Answer:* A. Replicate: 3 GiB extra (about 1.2 percent of RAM) makes every lookup local. Four copies cost 3 GiB more, about 1.2 percent of 256 GiB, and nothing has to keep them in sync because the table is read-only. Interleaving over 4 nodes makes about 75 percent of misses remote and sends that traffic over the links. Binding to node 0 makes three nodes all-remote and loads one controller.

**Quiz:** A file server's throughput drops after someone sets vm.zone_reclaim_mode=1, though the machine as a whole is not short of memory. What best explains it?
A. Zone reclaim moves every page to node 0
B. The setting turns off the page cache
C. Nodes now reclaim their own page cache before allocating remotely, so cached file data is thrown away for locality
D. It enables swapping, which was off before

*Answer:* C. Nodes now reclaim their own page cache before allocating remotely, so cached file data is thrown away for locality. With zone reclaim on, the allocator reclaims locally before going off node, discarding page cache that the file server depends on. The kernel docs say to leave it disabled for file servers and workloads that benefit from caching. Swapping needs bit 4, which value 1 does not set.

## Sources

- [Linux kernel docs: What is NUMA?](https://docs.kernel.org/mm/numa.html)
- [Linux kernel docs: NUMA Memory Policy](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html)
- [numa(7) man page](https://man7.org/linux/man-pages/man7/numa.7.html)
- [set_mempolicy(2) man page](https://man7.org/linux/man-pages/man2/set_mempolicy.2.html)
- [mbind(2) man page](https://man7.org/linux/man-pages/man2/mbind.2.html)
- [numactl(8) man page](https://man7.org/linux/man-pages/man8/numactl.8.html)
- [numa(3) libnuma man page](https://man7.org/linux/man-pages/man3/numa.3.html)
- [Linux kernel docs: sysctl kernel.numa_balancing](https://docs.kernel.org/admin-guide/sysctl/kernel.html)
- [Linux kernel docs: Scheduler debugfs (NUMA balancing scan)](https://docs.kernel.org/scheduler/sched-debug.html)
- [Linux kernel docs: NUMA policy hit/miss statistics](https://docs.kernel.org/admin-guide/numastat.html)
- [ACPI 6.5 spec, section 5.2.17: SLIT](https://uefi.org/specs/ACPI/6.5/05_ACPI_Software_Programming_Model.html)
- [Drepper: What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf)
- [Linux kernel docs: resctrl (Sub-NUMA Clustering)](https://docs.kernel.org/filesystems/resctrl.html)
- [Linux kernel docs: NUMA memory performance (HMAT)](https://docs.kernel.org/admin-guide/mm/numaperf.html)
- [Lenovo Press: tuning UEFI settings for 4th Gen AMD EPYC (NPS)](https://lenovopress.lenovo.com/lp1977-tuning-uefi-settings-4th-gen-amd-epyc-processor-servers)
- [Beowulf list: numactl --hardware with Cluster-on-Die (2016)](https://www.beowulf.org/pipermail/beowulf/2016-December/034056.html)
- [VSC wICE hardware (NUMA domains per CPU)](https://docs.vscentrum.be/leuven/tier2_hardware/wice_hardware.html)
- [VSC wICE: memory bandwidth and latency (Intel MLC)](https://docs.vscentrum.be/leuven/tier2_hardware/memory_bandwidth_and_latency_wice.html)
- [perf_event_open(2) man page](https://man7.org/linux/man-pages/man2/perf_event_open.2.html)
- [Linux kernel docs: sysctl vm (zone_reclaim_mode)](https://docs.kernel.org/admin-guide/sysctl/vm.html)
- [Jeremy Cole: MySQL swap insanity and the NUMA architecture](https://blog.jcole.us/2010/09/28/mysql-swap-insanity-and-the-numa-architecture/)
- [Linux kernel docs: cgroup v2 (cpuset.mems, NUMA stats)](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Linux kernel docs: scaling in the networking stack](https://docs.kernel.org/networking/scaling.html)
- [Kubernetes: Topology Manager](https://kubernetes.io/docs/tasks/administer-cluster/topology-manager/)
