# CXL and memory disaggregation: far memory you can load and store

Why DRAM gets stranded, how CXL.mem loads reach device memory, who keeps caches coherent, what an access costs, how Linux maps a region as a CPU-less node, how pools are built, and how far memory fails.

Concurrency and memory · Advanced · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/cxl-memory-disaggregation

Why it matters: CXL memory behaves like a far NUMA node.

Prerequisites: [NUMA: placing memory and threads on multi-socket machines](https://devdump.katkode.com/courses/numa.md)

## What you will learn

- Explain memory stranding and why neither more DDR channels nor RDMA solves it cleanly
- Trace a load miss to a Type 3 device through CXL.mem Req and DRS messages
- Explain HDM-H, bias-based HDM-D and back-invalidate HDM-DB, and why sharing costs more than pooling
- Compute average miss latency from a latency budget and a link's bandwidth ceiling for a read:write mix
- Decode a host address to a device and DPA, and inspect a region and its CPU-less node in QEMU
- Describe pooling with MLDs, switches, a Fabric Manager and Dynamic Capacity, and what Linux supports
- Choose between tiering, pooling and static placement, and map Pond onto the standard pooling parts
- Size a pool's failure domain and trace poison, surprise removal and link security

## Lesson 1: Why servers strand DRAM and why DDR alone cannot fix it

In the NUMA course you saw that a multi-socket server has several memory nodes and that a CPU pays more to reach a remote node than its local one. This course adds a new kind of node: memory that sits on a card or in a separate box, reached over a PCIe-style cable, but still read and written with ordinary load and store instructions. PCIe is the serial expansion bus that already connects graphics cards and solid-state drives to the CPU. The technology is **CXL** (Compute Express Link). Before the mechanism, the problem it solves.

Memory is expensive. The Pond paper from Microsoft Azure reports that DRAM can be **50% of server cost**. Yet a lot of that DRAM sits idle for a structural reason.

A cloud host rents out virtual machines (VMs), and each VM asks for a fixed vector of resources: some cores and some memory. When every core on a host is rented, any DRAM still free on that host can no longer be sold, because there is no CPU left to pair it with. Pond calls this memory **stranded**: free, paid for, and practically unusable.

**Animation: A toy four-host cluster: where stranded memory comes from**
1. Each host is bought with the same 512 GB of local DRAM (toy numbers, 64 cores per host). Nothing is pooled yet.
2. VMs fill every core on every host. The memory those VMs asked for differs per host: 384, 512, 448 and 320 GB.
3. With all cores rented, the leftover DRAM cannot be sold: 128 + 0 + 64 + 192 = 384 GB, or 18.75% of the 2048 GB bought, is stranded.
4. Pooled design: buy 384 GB per host plus a 192 GB shared pool. B borrows 128 GB and C borrows 64 GB. Total 1728 GB instead of 2048 GB, 15.6% less. D still strands 64 GB.

The toy cluster exaggerates the effect, but the real numbers are large too. Across 100 Azure clusters over 75 days, Pond measured about **6%** of memory stranded when 75% of cores were scheduled, over **10%** at about 85%, and up to **25%** at the 95th percentile during busy periods. Stranding is worst exactly when a cluster is full, which is when you most want the memory.

Why not just put more DIMMs on each CPU? A DIMM (dual in-line memory module) is the stick of DRAM chips that plugs into a slot, and the slots hang off memory channels wired to the CPU package. Those channels speak DDR (double data rate), named so because it moves data on both the rising and the falling edge of its clock. The trouble is that the DDR interface itself is hard to widen. The *Demystifying CXL Memory* study (Sun et al., 2023) points out that a DDR5 channel needs **288 pins**, and CPU packages have a fixed pin budget. 

DDR is a wide, parallel bus: each data pin carries its own bit, and a 64-bit channel moves 8 bytes per transfer. PCIe is serial: a **lane** is one differential pair of wires in each direction, a link bundles several lanes, and x8 means 8 lanes. PCIe 4.0 moves 16 Gbit/s per lane, while DDR4-3200 (3200 million transfers per second, one bit per pin each time) moves 3.2 Gbit/s per pin: one lane carries 5x what one DDR pin does. A serial link gives more bandwidth per pin, so a CXL memory device on a PCIe 5.0 x8 link uses about 3x fewer pins than a DDR5 channel.

The other obvious idea is to borrow memory from another machine over the network, as RDMA-based far-memory systems do. RDMA (remote direct memory access) lets a network card read or write another machine's memory without that machine's CPU taking part. That works, but it changes the programming model: data moves by DMA into local buffers, usually triggered by a page fault or an explicit call, with more latency than CXL. Pond stresses the key difference of CXL: a cache miss to CXL memory becomes a request on a CXL port whose response brings back the missing cache line, so **neither action involves page faults or DMAs**.

> **key:** CXL attacks two problems at once: capacity and bandwidth that DDR pins cannot scale (memory *expansion*), and DRAM that is stuck on the wrong host (memory *pooling*). Both rely on one property: the CPU reaches the memory with plain loads and stores, so applications do not change.

> **warn:** Pooling does not make stranding vanish. In the toy pooled design, host D still has 64 GB of local DRAM it cannot sell. Pooling helps because the *peaks* of different hosts rarely line up, so a shared buffer can be smaller than the sum of per-host slack.

**Quiz:** A host has all 64 cores rented to VMs and 100 GB of DRAM still free. Which statement is correct?
A. The 100 GB is stranded: no core is left to pair with it, so it cannot be rented until a VM leaves
B. The 100 GB is fine: the next VM to arrive can use it
C. The 100 GB will be swapped out to free space for other hosts
D. The 100 GB is lost only if the host is a NUMA machine

*Answer:* A. The 100 GB is stranded: no core is left to pair with it, so it cannot be rented until a VM leaves. VMs need cores and memory together. With zero free cores, no new VM fits on this host, so the free DRAM is paid for but unsellable. That is the definition of stranded memory that motivates pooling.

**Quiz:** Why can't a CPU vendor simply add many more DDR5 channels to every socket?
A. DDR5 does not support more than two channels per socket
B. More channels would make memory non-coherent
C. Each DDR5 channel is a wide parallel interface that needs many pins (Sun et al. cite 288 per channel), and the package pin budget is fixed
D. Linux cannot address more than eight memory channels

*Answer:* C. Each DDR5 channel is a wide parallel interface that needs many pins (Sun et al. cite 288 per channel), and the package pin budget is fixed. DDR is a wide parallel interface. Capacity and bandwidth scale with the number of channels, and each channel eats a lot of pins. A serial CXL link delivers more bandwidth per pin, which is why it is attractive for expansion.

## Lesson 2: CXL protocols, device types and the path of one load

CXL runs on the PCIe physical layer (the same slots and electrical signaling) but adds its own link and transaction layers. On top of that wire it multiplexes three protocols:

- **CXL.io**: PCIe-style discovery, configuration, interrupts and DMA. Every CXL device speaks it.
- **CXL.cache**: lets a *device* coherently cache *host* memory.
- **CXL.mem**: lets the *host CPU* coherently read and write memory that lives on the device.

CXL 1.0 appeared in March 2019 with all three, according to the CXL Consortium's CXL 3.0 white paper.

Devices are classified by which protocols they use (Linux kernel CXL docs):

- **Type 1**: CXL.io + CXL.cache, no device memory. Example: a smart NIC that caches host data.
- **Type 2**: CXL.io + CXL.cache + CXL.mem. An accelerator such as a GPU with its own memory.
- **Type 3**: CXL.io + CXL.mem. A **memory expander**: a controller plus DRAM, no compute.

Memory expansion and pooling are Type 3 territory, so the rest of this course is about CXL.mem. The device memory the host maps is called **HDM** (host-managed device memory). The CPU reaches it through a **root port**: a port on the CPU itself where a PCIe or CXL link begins.

**Animation: The path of a load that misses to CXL memory**
1. A core issues an ordinary load. If the line is in any cache level, CXL is never involved: CXL memory is cached like any other memory.
2. On a last-level cache miss, the physical address decides the target. Addresses in the local DDR range go to the CPU's own memory controller, exactly as in a NUMA machine.
3. Addresses inside a CXL window hit an HDM decoder, which routes the miss to a CXL root port. The request is a CXL.mem message, not a page fault and not a DMA.
4. The device's controller reads its own DRAM and sends the 64-byte line back. The line is filled into the CPU caches, so the next access to it is a cache hit.

CXL.mem has only a handful of message classes. Pond's Figure 1 shows the two flows that matter. A cache **miss** becomes a **Req** (request) from host to device, answered by a **DRS** (data response) carrying the line. A dirty-line **write-back** becomes an **RwD** (request with data), answered by an **NDR** (no-data response) that just says it completed.

**Animation: CXL.mem messages for a read miss and a write-back**
1. A load misses in the last-level cache and its address belongs to a CXL window.
2. The host port sends a Req message over the link. Intel measured the round trip through the CXL port logic at about 25 ns.
3. The device answers with a DRS carrying the 64-byte line, which the host fills into its caches.
4. Later the line is modified and evicted. The write-back is an RwD carrying the data; the device acknowledges with an NDR. No software ran at any point.

**Predict:** A program running on CXL memory does `x = a[i]` twice in a row. How many CXL.mem read requests do you expect?

*Answer:* Usually **one**. The first load misses all caches and becomes a Req/DRS round trip. The line is then cached in L1/L2/LLC like any other memory, so the second load is an ordinary cache hit. This is a real difference from RDMA or swap-based far memory, where data must be copied into a local page before the CPU can touch it.

Versions in brief, from the consortium's CXL 3.0 white paper: **CXL 2.0** (November 2020) added single-level switches (a switch fans one host link out to several devices), persistent memory support, security and **memory pooling**, where pieces of a device can be assigned to different hosts. **CXL 3.0** moved to PCIe 6.0 signaling at 64 GT/s, added **memory sharing** (one region coherently accessible by several hosts at once) and **fabrics** with port-based routing for up to 4096 nodes. GT/s means gigatransfers per second, counted per lane. Through PCIe 5.0 each transfer is one bit, so 32 GT/s is 32 Gbit/s per lane before encoding overhead; PCIe 6.0 keeps the same 32 billion signal steps per second but carries two bits per step with four voltage levels, which is counted as 64 GT/s. Revisions continue: CXL 3.1 added the security protocol of lesson 9, and the [current CXL 4.0 specification](https://computeexpresslink.org/about-cxl/) doubles the rate to 128 GT/s and adds bundled ports.

> **warn:** Pooling and sharing are different. In **pooling** each slice of memory belongs to exactly one host at a time; it just moves between hosts. In **sharing** (CXL 3.0) several hosts map the same bytes at once and hardware keeps them coherent; lesson 3 shows how. Most CXL disaggregation designs, including Pond, use pooling.

**Quiz:** A vendor ships a card with a CXL controller and 256 GB of DRAM and no compute engine. Which protocols must it implement?
A. CXL.cache only
B. CXL.io and CXL.mem
C. CXL.io and CXL.cache
D. CXL.mem only, because CXL.io is optional

*Answer:* B. CXL.io and CXL.mem. This is a Type 3 memory expander. It needs CXL.io for discovery and configuration (every device does) and CXL.mem so the host can load and store its memory. It has no cache of host memory, so CXL.cache is not needed.

**Quiz:** Which statement about a CPU write to CXL memory is correct?
A. The OS takes a page fault and copies the page to the device
B. The device DMA engine pulls the data from host memory
C. Writes must use special non-temporal instructions
D. The store goes into the CPU cache; when the dirty line is later evicted, the host sends an RwD and the device replies with an NDR

*Answer:* D. The store goes into the CPU cache; when the dirty line is later evicted, the host sends an RwD and the device replies with an NDR. CXL.mem is plain cache-coherent memory from the core's point of view. Stores land in the cache; the eviction of a dirty line becomes a request-with-data message, acknowledged by a no-data response.

## Lesson 3: Who keeps caches coherent: host-only memory, bias and back-invalidate

Lesson 2 said CXL.mem is *coherent*. Coherence means every cache that holds a copy of a line sees the latest write to it. The *Cache hierarchy* course (its lesson 7) showed how cores inside one CPU do this: a protocol such as MESI marks each cached line Modified, Exclusive, Shared or Invalid, and a write invalidates the other copies.

Tiny example: a host reads line X from a Type 3 expander. Who else could hold a copy of X? Nobody. The expander has no cache and no compute, so the host's own coherence machinery covers every copy. Now give the device its own cache, or connect a second host to the same bytes, and somebody must track who holds X. This lesson is about who that somebody is.

The CXL specification names three kinds of host-managed device memory (HDM), according to Das Sharma et al.'s survey *An Introduction to the Compute Express Link (CXL) Interconnect*:

- **HDM-H** (host-only coherent): the memory of a host memory expander. Messages carry no coherence state, because only the host caches it.
- **HDM-D** (device-managed coherent): memory of an accelerator that also caches it. Messages carry cache-state attributes, and the device changes the host's cache state with CXL.cache requests (the *bias flip*).
- **HDM-DB** (device-managed coherent with back-invalidate, CXL 3.0): the device can itself tell host caches to drop a line.

CXL 1.1 and 2.0 did not use these names: Type 3 implied HDM-H and Type 2 implied HDM-D. CXL 3.0 removed that tie, so a Type 3 device can expose HDM-DB.

Start with a Type 2 accelerator in CXL 1.1 or 2.0, say a GPU-like device with local memory that both it and the host use. The CXL 2.0 specification gives each page of that memory one of two **bias** states:

- **Host bias**: the memory behaves like host memory. The host reads and writes it at full speed, but the device must send its own accesses to the host first, which resolves coherence and only then lets it touch the line.
- **Device bias**: the device is guaranteed that no host cache holds the line, so it reads and writes its own memory without sending any message to the host. The host can still access it, but the device must first give up ownership, either by resolving the host's request through its own coherence agent or by flipping the page back to host bias, so the host sees lower performance.

The host sees one uniform view of the memory in both states; bias changes who pays the coherence cost.

**Animation: A Type 2 device flips a page from host bias to device bias**
1. Host bias, work submission: the host writes the input buffer into device memory over CXL.mem at full speed. Copies of those lines may now sit in host caches.
2. Still in host bias, the device wants to read its own memory. It cannot know whether the host holds a newer copy, so it must send a CXL.cache request to the host first. Slow for the device.
3. Bias flip: the device sends RdOwnNoData. The host forces every host cache holding the page's lines to Invalid, then confirms with a MemRdFwd on the CXL.mem request channel.
4. Device bias, during the computation: no host cache holds the page, so every device access goes straight to local memory with no message to the host. Full speed for the device.
5. Results are ready and the host reads them. The host still sees ordinary coherent memory, but the device must give up ownership first, so the host pays the cost until the page flips back to host bias.

Bias has a hidden price. To know that no host cache holds a line, the device must track the bias of **every page** of its memory. The CXL 2.0 specification has the device keep a bias table (for example 1 bit per 4 KB page), cache it in a bias cache, and build a transition agent that flushes host caches during a flip. Flips can be driven by software, which knows the phases of the work, or decided autonomously by hardware. Either way, the device's tracking grows with its memory size.

CXL 3.0 replaces bias with **back-invalidate** (BI), which the CXL 3.0 white paper calls enhanced coherency. CXL.mem gains a new channel from device to host, **BISnp** (back-invalidate snoop), and its response channel from host to device, **BIRsp**. Memory used this way is HDM-DB.

Now the device can keep a **snoop filter**: a table of only the lines that some host might be caching, not one entry per page. When the filter is full, or when another requester needs a line, the device sends BISnp to make a host drop its copy (writing back dirty data first), waits for BIRsp, and then proceeds. A small filter can cover a large memory, and the same mechanism lets several independent hosts share one region coherently.

**Animation: Back-invalidate: two hosts share line X in an HDM-DB region**
1. Host A reads line X to share it. The device returns the data and records in its snoop filter that A holds a shared copy.
2. Host B reads X too. Shared copies can coexist, so the device just adds B to the sharer list.
3. Host A wants to write X, so it asks for an exclusive copy. The device cannot grant it while B holds a copy, so it holds A's response.
4. The device back-invalidates B's copy over the new device-to-host BISnp channel. B drops the line and answers on the BIRsp channel.
5. Only now does A get exclusive ownership. One store by A cost an extra round trip to B over the link, on top of A's own miss.
6. B reads X again. A holds it modified, so the device back-invalidates A, A writes the dirty line back, and only then can B get the data.

This is why sharing is much harder than pooling. In **pooling** each slice has one owner at a time, and Pond states that hosts in its pool keep separate cache coherency domains: no host ever needs to know what another host caches. In **sharing**, every write to a line that another host has cached turns into invalidation traffic across the links. There are two ways to get it:

- **Hardware coherence** with HDM-DB and back-invalidate, as above. Das Sharma et al. note it scales for applications that mostly read the shared data.
- **Software coherence** on devices without BI: the hosts agree on a protocol, for example the writer flushes its dirty lines back to the device and fences before signalling, and readers drop their stale copies before reading.

In Linux today both forms of multi-host sharing are listed as a known gap in the kernel's CXL maturity map, and so is enumeration of HDM-D and HDM-DB accelerator memory.

```
# bi.py: toy count of CXL.mem messages for one 64-byte line
def private(writes):              # pooled: one owner, line stays cached
    msgs, owner = 0, None
    for _ in range(writes):
        if owner != "A":
            msgs += 2; owner = "A"    # Req + DRS on first touch
    return msgs
def shared(writes):               # two hosts take turns writing
    msgs, owner = 0, None
    for i in range(writes):
        w = "AB"[i % 2]
        if owner == w: continue
        msgs += 2                     # Req (exclusive) + DRS
        if owner is not None:
            msgs += 4                 # BISnp, RwD + NDR, BIRsp
        owner = w
    return msgs
for n in (1, 2, 10, 1000):
    print(f"{n:5d} writes: pooled line {private(n):5d} msgs, "
          f"shared ping-pong {shared(n):5d} msgs")

$ python3 bi.py
    1 writes: pooled line     2 msgs, shared ping-pong     2 msgs
    2 writes: pooled line     2 msgs, shared ping-pong     8 msgs
   10 writes: pooled line     2 msgs, shared ping-pong    56 msgs
 1000 writes: pooled line     2 msgs, shared ping-pong  5996 msgs
```
*Written for Python 3. Simplified model: it counts one message per flow step, ignores flit packing and assumes the dirty write-back always precedes BIRsp. The point is the shape: a private line costs one miss, a ping-ponged line costs about 6 messages per write.*

> **warn:** CXL.mem being *coherent* does not mean hosts can share memory. With a Type 3 expander (HDM-H), coherence is trivial because only one host caches the data. Multi-host sharing needs HDM-DB with back-invalidate, or a software protocol, and Linux supports neither yet.

One more piece explains the per-port costs in the next lesson. Every protocol travels in **flits** (flow-control units). CXL 1.0 to 2.0 use a **68-byte flit**: a 2-byte protocol ID, a 64-byte payload made of four 16-byte slots, and a 2-byte CRC (cyclic redundancy check) that detects bit errors. CXL.cache and CXL.mem messages fill the slots natively; CXL.io carries PCIe packets inside the payload. A block called the **ARB/MUX** interleaves CXL.io with CXL.cache and CXL.mem on one link and exchanges link-management packets with its partner.

CXL 3.0 at 64 GT/s uses PCIe 6.0's **256-byte flit**, protected by an 8-byte CRC plus FEC (forward error correction, which repairs errors instead of only detecting them). An optional latency-optimized 256-byte flit splits it into two 128-byte halves, each with its own CRC, so the first half can be used without waiting for the second; the white paper puts the saving at 2 to 5 ns. All devices must support the 68-byte flit.

**Quiz:** Match each memory to its CXL coherence model: (a) a 512 GB Type 3 expander used by one host, (b) a CXL 2.0 accelerator's local memory that it and the host both use, (c) a CXL 3.0 region that four hosts read and write at the same time with hardware coherence.
A. (a) HDM-D with bias, (b) HDM-H, (c) HDM-H with software flushes
B. (a) HDM-DB, (b) HDM-DB, (c) HDM-DB
C. (a) HDM-H, (b) HDM-H because the host manages it, (c) HDM-D with bias flips
D. (a) HDM-H, (b) HDM-D with host and device bias, (c) HDM-DB with back-invalidate

*Answer:* D. (a) HDM-H, (b) HDM-D with host and device bias, (c) HDM-DB with back-invalidate. Only the host caches an expander, so HDM-H needs no coherence protocol. A CXL 2.0 Type 2 device caches its own memory and uses bias flips (HDM-D). Hardware sharing across hosts needs the device to invalidate host caches itself, which is the CXL 3.0 back-invalidate flow on HDM-DB memory.

**Quiz:** A CXL 2.0 accelerator runs a long kernel over a 4 GB buffer in its own memory, and the host will not touch the buffer until the kernel finishes. Which bias setting gives the device full-speed access, and what does it cost?
A. Device bias: the device accesses the buffer with no messages to the host; flipping first requires flushing host-cached lines, and host accesses become slower until it flips back
B. Host bias: the host resolves coherence quickly, so the device also gets full speed
C. Device bias: the host can no longer read the buffer at all until the device is reset
D. No bias needed: CXL.mem is coherent, so the device never has to ask the host

*Answer:* A. Device bias: the device accesses the buffer with no messages to the host; flipping first requires flushing host-cached lines, and host accesses become slower until it flips back. In device bias the device is guaranteed that no host cache holds the lines, so it skips the host entirely. Getting there needs a bias flip that invalidates host copies, and while the page is device-biased the host can still read it but the device must give up ownership first, so the host pays.

## Lesson 4: Worked example: what a CXL access costs

If CXL memory is just memory, why not put everything there? Because every miss now crosses extra hardware: the host CXL port, the link, maybe a retimer (a chip that regenerates the signal over long traces) or a switch, and the device's controller. Pond (published at ASPLOS 2023, the conference on Architectural Support for Programming Languages and Operating Systems) gives a component-by-component latency model built from Intel's port measurements. In Pond's design a pool is one **multi-headed** memory controller: a device with several CXL ports (heads), each wired to a different CPU socket, so an 8-socket pool is one controller shared by 8 sockets. The figure below rebuilds it.

**Animation: Pond's latency budget for one read (ns)**
1. NUMA-local read: 40 ns in the core, caches and on-chip fabric, then 45 ns in the memory controller and DRAM. Total 85 ns.
2. 8-socket pool (hosts wired directly to a multi-headed controller): add a host CXL port (25), wire flight time (5), the device port (25) and address check plus on-chip network (15). Total 155 ns, 70 ns more.
3. 16-socket pool: hosts are farther away, so the link needs a retimer (5 + 20 + 5 ns). Total 180 ns, 95 ns more than local, 2.12x the local latency.

Two lessons hide in that budget. First, the DRAM itself is not slower; the extra time is almost all **port crossings**. Each CXL port costs about 25 ns, and a read crosses two of them. Second, distance is expensive: a larger pool needs longer cables, hence retimers, and beyond 16 sockets a switch. Pond estimates more than 270 ns (about 3.2x local) for 32 to 64 socket pools with a switch, which is why it argues for small pools of 8 to 16 sockets.

A program's slowdown depends on *what fraction* of its last-level cache misses go to CXL. With local latency $L_{loc}$, CXL latency $L_{cxl}$ and a fraction $f$ of misses served by CXL, the average miss latency $\bar{L}$ is a weighted average: a share $1-f$ of misses pays $L_{loc}$ and a share $f$ pays $L_{cxl}$. With $L_{loc} = 85$ ns, regrouping gives 85 ns plus $f$ times the extra cost of one CXL miss:

$$
\bar{L} = (1-f)\,L_{loc} + f\,L_{cxl} = 85 + f\,(L_{cxl}-85)\ \text{ns}
$$
*With the 8-socket numbers: f = 0.5 gives 85 + 0.5 x 70 = 120 ns. Simplified: it ignores queuing, prefetching and memory-level parallelism (several misses in flight at once, so their waits overlap), which hide some latency.*

**Animation: Average miss latency vs share of misses served by CXL**
1. 8-socket pool (155 ns). Sending half the misses to CXL raises the average from 85 to 120 ns, a 41% increase in memory latency.
2. 16-socket pool (180 ns). The same f = 0.5 now gives 132.5 ns. The slope of the line is the extra latency per CXL miss.
3. Switched rack-scale pool (about 270 ns). Now even f = 0.25 costs 131 ns on average. Placement policy matters more as the pool grows.

Bandwidth is the more pleasant side. MT/s means million transfers per second, and the 4800 in DDR5-4800 is that rate. Each transfer moves the channel's 64 bits, so a DDR5-4800 channel moves 4800 MT/s x 8 bytes = **38.4 GB/s**, and that one set of data pins carries either reads or writes at any moment. A PCIe 5.0 x8 link at 32 GT/s carries 8 lanes x 32 Gbit/s = 256 Gbit/s = **32 GB/s raw in each direction at once**.

Read data comes back on the device-to-host direction and write data goes out on the other. Let $r$ be the share of traffic that is reads. When $r \ge 1/2$ the read direction fills first, at 32 GB/s, while the whole mix totals $32/r$. Pond's typical 2:1 read:write mix has $r = 2/3$, so the link saturates at 32 / (2/3) = **48 GB/s** of total traffic, above the channel's 38.4. That is the computation behind Pond's statement that an x8 port at 2:1 matches a DDR5-4800 channel. Pure reads get only one direction: 32 GB/s, less than the channel.

$$
B_{link}(r) = \frac{32\ \text{GB/s}}{\max(r,\,1-r)},\qquad B_{link}(2/3) = 48\ \text{GB/s},\qquad B_{link}(1) = 32\ \text{GB/s}
$$
*Raw link ceiling for read share r. The DDR5-4800 channel is 38.4 GB/s at any mix, since reads and writes share its pins (it also loses time turning the bus around, ignored here).*

Raw rate is not usable rate. At 32 GT/s each lane uses 128b/130b encoding (2 sync bits per 128 data bits), and lesson 3 showed that a 68-byte flit carries 64 bytes of slots. Together: 32 x 128/130 x 64/68 = **29.65 GB/s per direction**, and 44.5 GB/s at 2:1, before message headers, which occupy slots of their own.

Measured devices land well below even that, because the controller, not the link, sets the limit. Sun et al. report bandwidth as a share of the DRAM's theoretical peak: for pure reads, their CXL-A device (DDR5-4800 behind the controller) reached 46% of 38.4 GB/s, about 17.7 GB/s, while a remote-socket DDR5 node reached 70%, about 26.9 GB/s. At a 2:1 mix CXL-A's efficiency was 23 percentage points *higher* than the remote DDR5 node's. The link math gives a ceiling; the device decides how close you get.

**Animation: x8 CXL link versus one DDR5-4800 channel**
1. Raw rates. At an even mix both link directions are busy (64 GB/s); at 2:1 the read direction saturates at 48 GB/s total; with only reads the link gives 32 GB/s, below the channel.
2. With 128b/130b encoding and 68-byte flit framing (0.93), the 2:1 ceiling drops to about 44.5 GB/s, still above the channel. The crossover with 38.4 GB/s moves from r = 0.83 to r = 0.77.
3. Simplified: message headers and controller limits cut further. Drag the slider: a device that delivers half the raw link rate falls below one DDR5 channel at every mix.

> **warn:** Do not assume every CXL device behaves like Pond's model. Sun et al. measured three real devices: one had load latency only 35% longer than a remote-socket DDR5 node, while the other two were about 2x and 3x longer. Their bandwidth efficiency also differed widely by controller. Emulating CXL with a remote NUMA socket, as early research did, can mislead in both directions.

How much does all this hurt real programs? Pond emulated a latency of 182% of local (the 8-socket case: 155 / 85 is about 1.82) for 158 cloud workloads with *all* memory on the emulated pool:

**Animation: Pond: slowdown of 158 workloads with all memory at 1.82x latency**
1. 26% of workloads barely notice (under 1% slowdown); another 17% stay under 5%. Together, 43% are fine running entirely on pool memory.
2. But 21% slow down by more than 25% (graph processing was among the worst hit). The remaining 36% fall in between. A blanket 'put everything on CXL' policy is not acceptable.

The *Demystifying CXL Memory* study found the same split from the application side: microsecond-scale services such as a key-value store saw **10 to 82%** higher **tail latency** (the latency of the slowest requests, such as the 99th percentile) with pages on CXL memory, while millisecond-scale microservice applications saw only a marginal increase, because memory latency is a small part of their end-to-end time.

> **key:** Treat CXL memory as a far NUMA node: same instructions, same caching, about 70 to 95 ns more per miss for a nearby device in Pond's model (measured devices range from a little slower than a remote socket to about 3x slower, so measure yours), bandwidth comparable to a DDR channel per x8 link at a 2:1 read-write mix. Whether it is a win depends on how many misses you send there.

**Quiz:** Using Pond's model (local 85 ns, 8-socket pool 155 ns), what is the average miss latency if 25% of misses go to the pool?
A. 102.5 ns
B. 120 ns
C. 155 ns
D. 38.75 ns

*Answer:* A. 102.5 ns. 85 + 0.25 x (155 - 85) = 85 + 17.5 = 102.5 ns. 120 ns would be f = 0.5; 155 ns is all misses on CXL.

**Quiz:** Pond's 16-socket pool adds 25 ns more than the 8-socket pool. Where does that time come from in the model?
A. Slower DRAM chips in the pool
B. A CXL switch with arbitration
C. A retimer to keep the signal clean over a longer distance
D. Software page-table walks on the remote host

*Answer:* C. A retimer to keep the signal clean over a longer distance. The DRAM and controller budget is identical (45 ns). The 16-socket layout needs longer links, so a retimer (5 + 20 + 5 ns) replaces the 5 ns flight time: 30 - 5 = 25 ns more. A switch is only needed for the larger 32 to 64 socket pools.

**Quiz:** A streaming analytics job is 95% reads. Using raw rates only, how does one PCIe 5.0 x8 CXL port compare with one DDR5-4800 channel?
A. The port wins easily: it has 64 GB/s in total
B. The port is slower: reads use only the device-to-host direction, so the ceiling is 32 / 0.95, about 33.7 GB/s, against 38.4 GB/s
C. They are equal, because Pond says an x8 port matches a DDR5-4800 channel
D. The port is faster, because DDR5 must also carry the job's writes

*Answer:* B. The port is slower: reads use only the device-to-host direction, so the ceiling is 32 / 0.95, about 33.7 GB/s, against 38.4 GB/s. With r = 0.95 the read direction saturates first: total = 32 / 0.95 = 33.7 GB/s. The 64 GB/s total only exists when both directions are equally busy, and Pond's match holds at its 2:1 mix, not for read-heavy streams.

## Lesson 5: From device to NUMA node: decoders, interleaving and regions

How does a physical address end up at the right device? CXL uses a hierarchy of **HDM decoders**. Each decoder says: this range of host physical addresses (**HPA**, also called system physical address) belongs to me, split across these targets in this pattern. At the bottom, an endpoint decoder in the device translates the HPA into a **DPA** (device physical address), an offset into the device's own DRAM.

The levels, following the Linux driver's theory of operation:

1. **Root decoders** are fixed by platform firmware. ACPI publishes them in the **CEDT** (CXL Early Discovery Table) as **CFMWS** entries (CXL Fixed Memory Window Structures): a base address, a size, an interleave pattern across host bridges (a host bridge is the CPU-side block that owns a group of root ports), and restriction bits such as Type 3 and volatile.
2. **Switch and host-bridge decoders** split the range further among their downstream ports; each switch is another place where an interleave can be split.
3. **Endpoint decoders** in each memory device map their share of the range to DPA.

A configured set of decoders that maps capacity into the address space is a **region**.

**Interleaving** spreads consecutive chunks of addresses round-robin across devices so that a sequential scan uses all their bandwidth at once. Two parameters define it: the number of **ways** (devices) and the **granularity** (bytes per chunk). The Linux driver accepts power-of-two granularities from 256 bytes to 16 KB, and 1, 2, 4, 8 or 16 ways, plus 3, 6 and 12 ways. Here is the 2-way, 1024-byte layout from the `cxl create-region` documentation example. Two operations do the work: divide and round down to find a chunk number, then take the remainder, called modulo or mod, to pick a device; 5 mod 2 = 1. In the code below, a double slash is the round-down division and a percent sign is mod.

**Animation: 2-way interleave with 1 KB granularity**
1. The region is a contiguous range of host addresses, cut into 1 KB chunks. Which device holds each chunk is not yet decided.
2. Chunk number modulo 2 picks the device: even chunks go to mem0, odd chunks to mem1. A sequential read alternates devices every 1 KB.
3. Inside each device the chunks are packed densely: mem0 stores host chunks 0, 2, 4, 6 at device offsets 0K, 1K, 2K, 3K. No device memory is wasted on the other device's chunks.
4. Byte 5000 of the region sits in chunk 4 (4096 to 5119), so it lives on mem0 at device offset 2048 + 904 = 2952. The trace below computes this step by step.

**Animation: Decoding one host address (flat modulo interleave)**
1. Decode HPA 0x1000001388 in a window based at 0x1000000000, 2 ways, 1024-byte granularity.
2. The offset into the window is 0x1388 = 5000 bytes.
3. 5000 / 1024 = 4.88, rounded down to 4: the address is in chunk 4.
4. 4 mod 2 = 0: interleave position 0, the first device.
5. 4 / 2 = 2 full rounds of chunks happened before this one, so this device already holds 2 chunks.
6. DPA = 2 x 1024 + (5000 mod 1024) = 2048 + 904 = 2952. Simplified: real hardware does this per decoder level, and some platforms use XOR instead of modulo.

**Predict:** You build a 4-way region with 256-byte granularity. A program streams through the first 2 KB of it. How many bytes does each device serve, and how many chunks does each device hold?

*Answer:* 2048 / 256 = 8 chunks, dealt round-robin to 4 devices, so each device gets 2 chunks = **512 bytes**. Device 0 holds host offsets 0 and 1024 at its DPA 0 and 256. Small granularity spreads even short bursts across all devices; large granularity keeps each page on fewer devices.

Once a region exists, Linux has to hand it to software. The region driver creates a DAX device (`/dev/daxN.Y`). DAX stands for direct access: memory that software maps straight into its address space, with no page cache or block layer in between. From there you choose:

- **devdax mode**: applications `mmap()` the device and manage the memory themselves.
- **system-ram mode**: the `dax_kmem` driver hot-plugs the range as memory blocks into the page allocator. For a CXL ram region, current kernels pick it by default.

**Onlining** a hot-plugged block is the step that hands it to the page allocator so ordinary allocations can use it. Onlined memory goes into a **zone**, the kernel's grouping of a node's pages by what may live there: `ZONE_NORMAL` takes any allocation, while `ZONE_MOVABLE` takes only pages the kernel can migrate elsewhere.

In system-ram mode the memory shows up as its own NUMA node with **no CPUs**, usually not local to any core. That is the far NUMA node that the prerequisite course prepared you for.

```
# assemble a 2-way volatile region from two memory devices
cxl create-region -m -t ram -d decoder0.1 -w 2 -g 1024 mem0 mem1

# turn the resulting dax device into ordinary system RAM
daxctl reconfigure-device --mode=system-ram dax0.0

# the capacity now appears as a CPU-less NUMA node
numactl --hardware
```
*Commands from the ndctl project's cxl and daxctl tools. Device and decoder names depend on the platform. Lesson 6 runs them on an emulated machine.*

> **warn:** Pick the memory zone deliberately. Hot-plugged CXL memory can be onlined as `ZONE_MOVABLE` or `ZONE_NORMAL`. Kernel allocations are generally not migratable and can only use `ZONE_NORMAL` or lower, so CXL memory in `ZONE_MOVABLE` serves only user pages and other movable data. `daxctl` onlines as movable by default; that keeps kernel data off the device but means CXL capacity cannot absorb kernel memory pressure.

**Quiz:** A region is 2-way interleaved with 1024-byte granularity. Which device and DPA offset hold host offset 3500?
A. Device 1, DPA 428
B. Device 0, DPA 1452
C. Device 0, DPA 3500
D. Device 1, DPA 1452

*Answer:* D. Device 1, DPA 1452. 3500 / 1024 rounded down = chunk 3; 3 mod 2 = 1, so device 1. Rounds before it: 3 / 2 rounded down = 1, so DPA = 1 x 1024 + (3500 mod 1024) = 1024 + 428 = 1452.

**Quiz:** After `daxctl reconfigure-device --mode=system-ram`, a process with no memory policy calls malloc and touches a new page while local DRAM has plenty of free memory. Where does the page land?
A. On the CXL node, because it is the newest memory
B. Interleaved across DRAM and CXL by default
C. On the local DRAM node; the CXL node is used only when local memory is under pressure or a policy asks for it
D. The allocation fails until the CXL node is bound with numactl

*Answer:* C. On the local DRAM node; the CXL node is used only when local memory is under pressure or a policy asks for it. With no explicit policy the kernel allocates from the local node first and falls back to other nodes only under pressure. The CPU-less CXL node is never local to the running CPU, so it is a fallback target unless you use numactl, mbind or tiering.

## Lesson 6: Lab: build a CXL region in QEMU and inspect the CPU-less node

Lesson 5 named decoders, regions and dax modes. Here you build them on a machine you can create without CXL hardware: a QEMU virtual machine with two emulated Type 3 memory devices. You will list the CXL objects, assemble a 2-way interleaved region, turn it into a NUMA node, check one address against lesson 5's decode formula, and take the memory offline again.

You need a Linux host with QEMU (x86-64 system emulation) and a guest kernel with the CXL drivers. The QEMU documentation lists the options needed as of Linux 5.18: `CONFIG_CXL_BUS`, `CONFIG_CXL_PCI`, `CONFIG_CXL_ACPI`, `CONFIG_CXL_PMEM`, `CONFIG_CXL_MEM`, `CONFIG_CXL_PORT` and `CONFIG_CXL_REGION`, plus the DAX kmem driver for system-ram mode, and the guest needs the `cxl` and `daxctl` tools from the ndctl project. The outputs shown are the example outputs printed in the ndctl and kernel documentation; your device names and addresses will differ.

> **warn:** QEMU emulates CXL *function*, not *timing*. Its documentation describes what software running on the emulated host can see, and notes that QEMU does not emulate a coherency protocol. The device's memory is an ordinary `memory-backend-ram` object in host RAM. Decoders, regions, NUMA nodes, hot-plug and poison flows are real; any latency you measure in the guest is host DRAM plus emulation overhead, not a CXL link.

```
# host: one CXL host bridge, two root ports, two volatile Type 3 devices,
# one 4 GB fixed memory window (CFMW) routed to that host bridge
qemu-system-x86_64 -M q35,cxl=on -m 4G,maxmem=8G,slots=8 -smp 4 \
  -kernel bzImage -append "root=/dev/vda console=ttyS0" \
  -drive file=guest.img,if=virtio -nographic \
  -object memory-backend-ram,id=vmem0,share=on,size=256M \
  -object memory-backend-ram,id=vmem1,share=on,size=256M \
  -device pxb-cxl,bus_nr=12,bus=pcie.0,id=cxl.1 \
  -device cxl-rp,port=0,bus=cxl.1,id=root_port0,chassis=0,slot=2 \
  -device cxl-rp,port=1,bus=cxl.1,id=root_port1,chassis=0,slot=3 \
  -device cxl-type3,bus=root_port0,volatile-memdev=vmem0,id=cxl-vmem0,sn=0x1 \
  -device cxl-type3,bus=root_port1,volatile-memdev=vmem1,id=cxl-vmem1,sn=0x2 \
  -M cxl-fmw.0.targets.0=cxl.1,cxl-fmw.0.size=4G,cxl-fmw.0.interleave-granularity=4k
```
*Built from the QEMU CXL documentation's volatile-device and multi-port examples; the kernel, image and boot arguments are placeholders. pxb-cxl is the host bridge, cxl-rp a root port, cxl-type3 the memory device, and cxl-fmw the window firmware will publish in the CEDT.*

**Animation: The emulated topology, level by level**
1. At boot the guest sees only what firmware published: one fixed window that targets one host bridge. In Linux it is a root decoder under the CXL root port object.
2. The CXL drivers enumerate the PCIe tree: the host bridge, its two root ports and a memdev behind each. Nothing is decoded yet; the HDM decoders are unprogrammed.
3. cxl create-region programs the decoders: the host bridge decoder interleaves the range across its two ports, and each endpoint decoder maps every second chunk to its own DPA.
4. The region becomes a DAX device, and daxctl hot-plugs it as system RAM: 512 MB appears as a new NUMA node with memory and no CPUs.

Inside the guest, walk the objects with `cxl list`. The flags pick object types: `-M` memdevs, `-D` decoders, `-R` regions, `-u` human-readable sizes, and `-d root` limits decoders to root decoders. Decoders are named `decoder<port>.<instance>`, as the kernel's theory-of-operation document explains, so `decoder0.0` is the first decoder of port 0.

`cxl create-region` prints the new region as JSON. The ndctl documentation's example shows the fields to read: `resource` (the region's base HPA), `size`, `interleave_ways`, `interleave_granularity`, and a `mappings` list giving each endpoint decoder's interleave `position`. Position is the number lesson 5's decode formula computes with chunk mod ways.

```
#!/bin/sh
# guest: lab.sh, run as root inside the VM
set -e
cxl list -M -u                      # two memdevs, mem0 and mem1
cxl list -D -d root -u              # the root decoder from the CFMW
cxl create-region -m -t ram -d decoder0.0 -w 2 -g 4096 mem0 mem1
cxl list -R -T -u                   # resource, ways, granularity, mappings
cat /sys/devices/system/memory/auto_online_blocks   # want: offline
daxctl list                         # dax0.0, often already system-ram
N=$(daxctl reconfigure-device --mode=system-ram dax0.0 |
    sed -n 's/.*"target_node":\([0-9]*\).*/\1/p')
numactl --hardware                  # a node with memory and no CPUs
cat /sys/devices/system/node/node$N/meminfo | head -4
for b in /sys/devices/system/node/node$N/memory*; do
  cat $b/valid_zones                # expect Movable
done
```
*Decoder, region and dax names depend on enumeration order: read them from the listings rather than copying these. daxctl onlines the memory as movable by default.*

What to look for. `numactl --hardware` should show one more node than before, with a size near 512 MB and an empty CPU list, and its row in the distance table. That node's `meminfo` shows its MemTotal and MemFree. Each memory block has a `valid_zones` file; the kernel's memory hot-plug guide says an online block reports its zone, and **Movable** means `ZONE_MOVABLE`, which `daxctl` asks for by default.

Then check lesson 5's formula on a real decoder, at the very end, after `daxctl offline-memory`: the kernel warns that poison injected into volatile memory in use can crash the system. If the devices support it, the test-only debugfs file `/sys/kernel/debug/cxl/regionX/inject_poison` takes an offset into the region (the driver in `drivers/cxl/core/region.c` treats it so, although the ABI text says HPA), finds the device and its 64-byte-aligned DPA, and injects poison there. `cxl list -M --media-errors` then shows which memdev holds it, at which DPA.

```
# decode.py: predict position and DPA for an offset into the lab region
ways, gran = 2, 4096          # lab.sh: cxl create-region -w 2 -g 4096
def decode(off):              # off = HPA minus the region's resource
    chunk = off // gran
    pos = chunk % ways
    dpa = (chunk // ways) * gran + off % gran
    return pos, dpa
for off in (0x0, 0x1000, 0x1380, 0x2fc0):
    pos, dpa = decode(off)
    print(f"offset {off:#06x}: position {pos}, DPA {dpa:#x} ({dpa})")

$ python3 decode.py
offset 0x0000: position 0, DPA 0x0 (0)
offset 0x1000: position 1, DPA 0x0 (0)
offset 0x1380: position 1, DPA 0x380 (896)
offset 0x2fc0: position 0, DPA 0x1fc0 (8128)

# guest, after daxctl offline-memory dax0.0:
cxl list -R -T -u               # mappings: which memdev is position 1
echo 0x1380 > /sys/kernel/debug/cxl/region0/inject_poison
cxl list -M --media-errors -u   # expect DPA 0x380 on that memdev
```
*The Python part uses the lab's own layout (2 ways, 4096 bytes). It takes region offsets, as inject_poison does. The memdev listing shows absolute DPA, which adds the decoder's DPA base, 0 for the first volatile decoder of a QEMU device.*

To measure, reuse the pointer-chase harness from the *Cache hierarchy* course's lab (`chase.c`), placed with `numactl` exactly as the NUMA course's lab placed it on a remote node: `--cpunodebind=0 --membind=0` for local DRAM, then `--membind=N` for the CXL node. Confirm the placement by watching MemFree drop in the CXL node's `meminfo`.

In QEMU this proves placement only. For real device latency use published numbers: Sun et al. measured idle latency with Intel MLC's pointer chase over a region larger than the last-level cache on three CXL devices, and found one only 35% slower than a remote-socket DDR5 node while the others were about 2x and 3x slower (lesson 4's callout).

```
# guest: same binary, two placements
cc -O2 chase.c -o chase
numactl --cpunodebind=0 --membind=0  ./chase 64   # local DRAM node
numactl --cpunodebind=0 --membind=$N ./chase 64   # emulated CXL node
grep MemFree /sys/devices/system/node/node$N/meminfo  # 2nd shell, while chase runs

# take the CXL memory away again
daxctl offline-memory dax0.0
# ndctl documentation's example output:
#   dax0.0: 62 sections offlined
#   offlined memory for 1 device
```
*chase.c is the Cache hierarchy course's harness, unchanged. The offline example output is quoted from the daxctl-offline-memory documentation, for a different, 7.87 GiB device.*

Offlining is where `ZONE_MOVABLE` earns its keep. The kernel's memory hot-plug guide says offlining tries to migrate every movable page off the block; most kernel allocations, such as page tables, are unmovable, so offlining can fail, and it may retry for a long time, or forever, until aborted. A failed attempt leaves the block online with an error such as `Device or resource busy`. Long-term pinned pages, as used by RDMA and vfio, cannot live in `ZONE_MOVABLE` at all. The kernel's CXL hot-plug notes add that capacity onlined into `ZONE_NORMAL` should be considered permanently attached.

**Predict:** You onlined the CXL node with `daxctl reconfigure-device --no-movable`, so its blocks are in ZONE_NORMAL, ran a busy workload for an hour, stopped it, and then ran `daxctl offline-memory`. What do you expect, and why?

*Answer:* Expect offlining to **fail or hang**, typically with `Device or resource busy`. In ZONE_NORMAL the kernel was free to put unmovable allocations (page tables, slab objects, other kernel data) on the CXL node while the workload ran. Stopping the workload frees its user pages, but kernel objects may remain, and offlining can only migrate movable pages. That is why `daxctl` defaults to movable onlining: it keeps the capacity removable at the price of serving only user and other movable data.

**Quiz:** Which of these can the QEMU lab tell you reliably?
A. The latency penalty of CXL memory relative to local DRAM
B. Which memdev and DPA a given host physical address decodes to, and whether offlining succeeds
C. The bandwidth of a PCIe 5.0 x8 CXL link
D. Whether hardware back-invalidate keeps two hosts coherent

*Answer:* B. Which memdev and DPA a given host physical address decodes to, and whether offlining succeeds. QEMU emulates the CXL objects and their decode faithfully, so region layout, NUMA node creation, poison lists and hot-plug behave as on hardware. Timing is not emulated (the memory is host RAM), and QEMU does not emulate a coherency protocol, so latency, bandwidth and coherence questions need real devices or published measurements.

**Quiz:** In the lab, which object exists before you run any command, and which one did `cxl create-region` create?
A. Both the root decoder and the region come from firmware; create-region only names them
B. The region comes from the CEDT; create-region creates the root decoder
C. The memdevs are created by create-region; the root decoder by daxctl
D. The root decoder comes from the firmware's CFMW in the CEDT; create-region programs the host-bridge and endpoint decoders and creates the region

*Answer:* D. The root decoder comes from the firmware's CFMW in the CEDT; create-region programs the host-bridge and endpoint decoders and creates the region. Platform firmware (here QEMU's cxl-fmw option) fixes the windows, which Linux shows as root decoders. Everything below is programmable: create-region allocates HPA from the window, programs the HDM decoders along the path, and creates the region, which the DAX layer then exposes as dax0.0.

## Lesson 7: Pooling in the standard: logical devices, switches, Dynamic Capacity

Tiny example: four hosts and one 1 TB CXL memory device. Today host A needs 256 GB of it and host B 384 GB; tomorrow B's job ends and host C needs 512 GB. Three things are needed: a device that can be cut into pieces, a path from every host to it, and someone with the authority to decide who gets which piece. The CXL standard names each of them, and so does the Linux kernel documentation you will read when you deploy one. This lesson gives you the vocabulary, then maps Pond onto it in the next lesson.

The kernel's CXL device-types document separates two independent properties:

- **Logical devices.** A **single-logical device (SLD)** presents one device. A **multi-logical device (MLD)** presents several logical devices (LDs) that can belong to different hosts at the same time.
- **Heads.** A head is a physical CXL port on the device. A **single-headed** device has one, a **multi-headed** device several, each wired to a different host or switch.

Combining them gives an **MHSLD** (multi-headed single-logical device), for example a simple pool configured before boot, and an **MHMLD** (multi-headed multi-logical device), for example a device whose capacity is reassigned at runtime. A plain memory expander card is single-headed and single-logical.

CXL 2.0 introduced MLDs. The CXL 2.0 specification lets an MLD partition its resources into **up to 16 isolated logical devices**, each behaving as an ordinary Type 3 device to the host it is bound to, plus one LD reserved for the Fabric Manager. Each LD has an **LD-ID**. CXL.mem carries only the low 4 bits of it, which is where the limit of 16 comes from ($2^4 = 16$).

Hosts never see LD-IDs. In CXL 2.0 the hosts reach an MLD through a **switch**, which gives each host its own **virtual CXL switch** containing only the devices assigned to it. The switch tags each host's CXL.io and CXL.mem traffic with the right LD-ID based on the port it arrived on.

**Animation: Four hosts, one switch, one MLD split into four logical devices**
1. The hardware is cabled, but no capacity is assigned. Each host sees an empty virtual switch.
2. The Fabric Manager configures the MLD into logical devices with a Set-LD command, which carves capacity at a fixed granularity such as 256 MB.
3. The FM binds LD0 to host 1: the switch connects a virtual bridge in host 1's virtual switch to LD0 and sends host 1 a hot-add indication. Host 1 now sees a new Type 3 device.
4. All four LDs are bound, one per host. Each host's requests are tagged with its LD-ID inside the switch, so the hosts share one device but never each other's capacity.
5. To move LD2 from host 3 to host 4, the FM unbinds it (asking host 3 to release it, or forcing a hot-remove) and binds it again on host 4's side. Host 4 sees a hot-add.

The **Fabric Manager (FM)** is the policy-maker. The CXL 2.0 specification defines it as an entity separate from the switch and host firmware that controls the fabric; Das Sharma et al. note it can be software on a host, firmware in a baseboard management controller or inside the switch, or a dedicated device. It speaks to switches and devices through a command interface, in-band through memory-mapped registers or out-of-band over MCTP (Management Component Transport Protocol, which runs over buses such as SMBus, PCIe or USB).

Assignment uses two commands. **Bind** takes a switch ID, a virtual bridge ID, a physical port ID and an LD-ID (empty for an SLD). **Unbind** takes the switch and virtual bridge plus an option: wait for the host to deactivate the port, hot-remove and wait, or force a hot-remove, which lets the FM reclaim capacity from an uncooperative host. Further FM commands include QoS controls such as bandwidth shares among the LDs of an MLD.

Sharing a device creates a noisy-neighbour problem: one host can saturate a controller that others depend on. CXL 2.0 adds a **DevLoad** field to CXL.mem responses that reports how loaded the device is, and the host is expected to slow its request rate at high load and raise it at light load. With several hosts injecting requests into an MLD, QoS is enforced by throttling each source.

Now the static versus dynamic question. In a **static** pool, the platform decides before boot which portion of the device each host gets and publishes it to each host's firmware tables (the CEDT windows of lesson 5). Simple, but fixed. The kernel's CXL device hot-plug notes add a catch for anything dynamic: hot-add only works if firmware reserved a large enough window at boot. If no window was described, hot-add of that capacity is limited or impossible.

A **dynamic** pool changes ownership at runtime, and in Linux that means memory hot-add on the receiving host and memory hot-remove on the giving host. Lesson 6 showed which of the two is hard: onlining is quick (Pond measured microseconds per GB), but offlining must migrate every page off the capacity first. Pond measured 10 to 100 ms per GB for 1 GB slices even after optimizations, and offlining fails outright if an unmovable page is in the way.

**Animation: Moving 64 GB from host A to host B at runtime (seconds)**
1. Best case at Pond's rate of 10 ms per GB: host A offlines 64 GB in 0.64 s. The FM then reassigns the capacity and host B onlines it in microseconds per GB. FM and onlining times are not to scale.
2. Worst case at 100 ms per GB: offlining alone takes 6.4 s. This is why Pond never offlines on the critical path of a VM start and keeps a buffer of free pool memory instead.
3. Failure: the range was onlined as ZONE_NORMAL and one unmovable page (a page table, or a page pinned for RDMA) sits in it. The kernel keeps retrying, possibly forever, and the FM can only wait or force a hot-remove.

CXL 3.0 adds a cleaner primitive, the **Dynamic Capacity Device (DCD)**. In the kernel's words, a DCD is a Type 3 device with an allocator-like interface for physical memory capacity, driven by the Fabric Manager. It hands out **memory extents** (contiguous ranges of device capacity), volatile or persistent, exclusive to one host or shared by several. Instead of rebinding whole logical devices, the FM adds and releases extents for each host.

QEMU can emulate the device side: its QMP command `cxl-add-dynamic-capacity`, marked unstable, takes a host ID, a region number, a tag and an extent list, with selection policies *free*, *contiguous*, *prescriptive* and *enable-shared-access* from the CXL 3.1 specification ([QEMU's CXL QMP schema](https://gitlab.com/qemu-project/qemu/-/blob/master/qapi/cxl.json)).

What Linux supports is the part that changes fastest, so read the kernel's CXL **maturity map** before you plan. At the time of writing it scores hot-plug of logical devices through PCI hot-plug as *initial*; DCD support, extent add and release handling and DCD-backed DAX regions as *known gap*; and multi-host sharing as *known gap*. The device-types page adds that as of v6.14 Linux has no formal interface for managing DCDs or non-DCD multi-headed devices.

In practice that leaves two working patterns today: partition a pool statically before boot, or hot-plug whole logical devices and online or offline their memory with the tools of lesson 6.

At larger scale, CXL 3.0 fabrics use port-based routing for up to 4096 nodes, and a **GFAM** (Global Fabric Attached Memory) device is like a Type 3 device that up to 4095 nodes can reach.

> **warn:** Do not confuse an MLD with a multi-headed device. An MLD splits capacity into logical devices, and in CXL 2.0 hosts reach it through a switch. A multi-headed device has several physical ports and needs no switch. Pond chose multi-headed controllers partly because, by its estimate, a switch adds at least 70 ns of latency.

**Quiz:** Host A has 64 GB of pool capacity it no longer needs, and host B needs 64 GB more without a reboot. The pool is an MLD behind a CXL 2.0 switch. Which sequence works on Linux today?
A. Write a DCD extent release on A and an extent add on B; Linux handles both automatically
B. Change the CEDT window sizes on both hosts and rescan the PCI bus
C. Offline A's memory blocks for that capacity (they must be ZONE_MOVABLE), have the FM unbind the LD from A and bind it to B, then on B create a region and online it with daxctl
D. Nothing is needed: an MLD lets B read A's capacity directly once A stops using it

*Answer:* C. Offline A's memory blocks for that capacity (they must be ZONE_MOVABLE), have the FM unbind the LD from A and bind it to B, then on B create a region and online it with daxctl. Whole LDs move by FM unbind and bind, which the hosts see as hot-remove and hot-add. A must offline first, which only works reliably for movable memory. DCD extent handling is a known gap in Linux, CEDT windows are fixed by firmware at boot, and LD isolation means B never sees A's capacity until it is rebound.

**Quiz:** Who attaches the LD-ID to a host's CXL.mem request in a CXL 2.0 pooled setup?
A. The switch, based on which host port the request arrived on; the host leaves the field blank
B. The host's CXL driver, which writes its LD-ID into every request
C. The Fabric Manager, which forwards every request to the device
D. Nobody: CXL.mem has no LD-ID field, only CXL.io does

*Answer:* A. The switch, based on which host port the request arrived on; the host leaves the field blank. LD-IDs are only visible on the link between switch and device. The switch knows which host's virtual hierarchy each port belongs to and tags the request accordingly. The FM sets up bindings but is not on the data path, and CXL.mem carries the low 4 bits of the LD-ID.

> **key:** Pooling in the standard is three parts: a device that can be partitioned (MLD, multi-headed, or DCD with extents), a path from each host (direct heads or a switch), and a Fabric Manager that binds capacity to hosts. On the host, every change is still memory hot-add and hot-remove, and hot-remove is the slow, fallible step.

## Lesson 8: Placing pages: tiering in brief, pooling in Pond

Lesson 4 showed that the payoff of CXL depends on which pages live there. Two families of policy exist. **Tiering** runs inside one machine: keep hot pages in local DRAM and cold pages on CXL, moving them as their temperature changes. **Pooling** runs across a cluster: decide how much pool memory each host or VM gets, and take it back later. Linux implements the first; Pond is a published design for the second, built from the parts of lesson 7.

Tiering in brief. Linux ranks NUMA nodes into **memory tiers** from firmware performance data: the ACPI HMAT (Heterogeneous Memory Attribute Table) or the device's own CDAT (Coherent Device Attribute Table, which a CXL device uses to report its latency and bandwidth). Two switches then move pages:

- `/sys/kernel/mm/numa/demotion_enabled`: under memory pressure, reclaim **demotes** cold pages by migrating them to a slower node instead of swapping them to disk or zswap, according to the kernel's CXL reclaim notes.
- `kernel.numa_balancing = 2` (memory-tiering mode): the kernel samples accesses with NUMA hinting faults and **promotes** hot pages found on a slow node.

How tiers are ranked, when reclaim demotes, how upstream Linux decides a page is hot enough to promote, and what Meta's TPP contributed are all taught in the *Tiered memory* course, which follows this one. Here the point is only the shape.

**Animation: Tiering in one picture: demote cold, promote hot**
1. Local DRAM is full and under pressure. Reclaim demotes the coldest pages D, E and F to the CXL node. They stay mapped, so a later access is a slower load, not a page-in from disk.
2. Page E turns hot again. NUMA balancing notices accesses to it on the slow node and promotes it back to DRAM. Deciding when a page is hot enough is the hard part, covered in Tiered memory.

CXL memory can also add **bandwidth**, not just capacity. Lesson 4 showed that each CXL link is a separate path to memory, so spreading pages across DRAM and CXL can raise the total bandwidth a streaming job gets. Linux does this with weighted interleave: under the `MPOL_WEIGHTED_INTERLEAVE` policy, new pages are spread across nodes in proportion to per-node weights from 1 to 255 in `/sys/kernel/mm/mempolicy/weighted_interleave/`, which an auto mode can recompute from the nodes' bandwidth data at boot and hot-plug. The NUMA course defines the policy; choosing weights for a DRAM plus CXL machine belongs to the Tiered memory course.

Pond solves the cluster problem differently, because a cloud provider cannot see inside customer VMs. In lesson 7's terms, its controller is a multi-headed device and its Pool Manager plays the Fabric Manager's role. Its building blocks:

- A multi-headed **external memory controller** (EMC) shared by 8 to 16 sockets, handing out memory in **1 GB slices**. Each slice has one owner; the controller checks ownership on every access. Tracking 1024 slices for 64 hosts takes 1024 x 6 bits = **768 bytes**, since 6 bits name one of 64 owners (2 to the power 6 is 64).
- **zNUMA**: pool memory is shown to the guest as a zero-core NUMA node, so the guest OS naturally fills local memory first.
- **Predictions**: an ML model guesses whether a VM is latency-sensitive and how much memory it will never touch (at the median, half of a VM's memory stays untouched). That untouched share is what goes to the pool.

**Animation: Pond's control plane for one VM**
1. A VM request arrives. The scheduler asks the ML models: is this VM latency-insensitive, and how much memory will it leave untouched? Say the answer is 25% untouched.
2. The Pool Manager assigns free 1 GB slices to the host: the controller records the owner, and the host driver onlines the range. Onlining takes microseconds per GB, so the VM start is not delayed.
3. The VM runs. Its guest sees pool memory as a CPU-less node and touches it only if it needs more than its local share. A QoS monitor watches hardware counters for slowdown.
4. If the prediction was wrong and the VM slows down too much, the mitigation moves the VM to local-only memory. When the VM exits, slices are offlined (10 to 100 ms per GB) asynchronously and returned.

Because offlining a slice is slow, Pond keeps a buffer of free pool memory so VM starts never wait for it. Its evaluation reports performance **within 1 to 5%** of same-NUMA-node allocation while reducing DRAM cost by **7%**, and finds that pools of 8 to 16 sockets capture most of the savings. That is a smaller number than the toy cluster in lesson 1, which is the honest picture: pooling pays, but modestly, and only with careful placement.

> **warn:** Failure modes to watch for:
> 
> - Sending latency-critical memory to CXL: a key-value store can see tens of percent more tail latency.
> - Migration overhead: aggressive promotion and demotion can cost more than it saves; Sun et al. saw a tiering policy *raise* tail latency versus a static split.
> - Isolation: the kernel CXL docs warn that in Linux 6.15 and below, demotion does not respect `cpuset.mems` (the nodes a container may use), so it can end up on CXL memory you meant to keep it off.

> **key:** CXL makes memory placement a policy problem again. The hardware gives you a slower, bigger NUMA tier; the operating system (tiering) or the cluster manager (pooling) must keep hot data local and push only cold or untouched data to it.

**Quiz:** A service has a 200 GB footprint on a host with 128 GB of DRAM and a 256 GB CXL node. Profiling shows 60 GB is touched every second and about 100 GB is touched less than once a day. Which placement is the best starting point?
A. Bind the whole service to the CXL node, since it has the most capacity
B. Interleave all 200 GB evenly across both nodes to use both bandwidths
C. Leave it to swap: the cold 100 GB will go to disk anyway
D. Keep the default local-first allocation and enable demotion, so the hot 60 GB stays in DRAM and the rarely touched pages migrate to CXL under pressure

*Answer:* D. Keep the default local-first allocation and enable demotion, so the hot 60 GB stays in DRAM and the rarely touched pages migrate to CXL under pressure. The goal is to send only cold data to the slower tier. Local-first allocation plus demotion keeps hot pages in DRAM and pushes cold ones to CXL without swapping. Binding everything to CXL puts the hot set on the slow tier, and even interleaving sends half of the hot accesses there.

**Quiz:** Pond allocates a VM's predicted untouched memory from the pool and exposes it as a zero-core NUMA node. Why the zero-core node rather than mixing pool and local memory in one node?
A. Because CXL memory cannot be part of a node that has CPUs
B. Because the guest OS then prefers its local node and touches the pool only when it needs more, so correctly predicted untouched memory costs nothing
C. Because hypervisors cannot map CXL memory into guest page tables
D. Because it makes the pool memory persistent

*Answer:* B. Because the guest OS then prefers its local node and touches the pool only when it needs more, so correctly predicted untouched memory costs nothing. With a uniform address space the guest would scatter allocations across pool and local memory. A CPU-less node is a fallback in Linux's default policy, so the guest fills local memory first; if the untouched-memory prediction is right, the pool slices are never touched.

## Lesson 9: Failure domains, RAS and security for memory outside the box

A load instruction has no error return. If a DIMM inside a host fails, the trouble stays inside that host. If a pooled device fails, every host with live pages on it now has loads that cannot complete with correct data, and the CPU has to raise an exception or the program consumes garbage. Disaggregation therefore changes the **failure domain**: the set of machines that one broken part can take down.

This lesson covers how big that domain is, what happens on the data path when memory goes bad, how links and removal fail, and how the link and the device are secured. RAS stands for reliability, availability and serviceability.

Pond addresses the blast radius directly. Hosts in Pond **only interleave across local memory**, never across external memory controllers (EMCs), which, in the paper's words, minimizes the EMCs' blast radius. An EMC failure affects only VMs with memory on that EMC; a host failure is isolated and its pool memory is reassigned; a Pool Manager failure stops reallocation but not the data path. Toy numbers make the interleaving point concrete: 16 hosts with 20 VMs each, half of the VMs using pool memory, spread over 2 EMCs.

**Animation: Toy cluster: VMs hit by one memory failure**
1. A local DIMM failure is confined to one host, so at most its 20 VMs are affected (toy numbers, 16 hosts x 20 VMs).
2. 160 VMs use pool memory. If each VM's pool memory sits on one EMC, as in Pond, one EMC failure hits about half of them: 80 VMs.
3. If every VM interleaved its pool memory across both EMCs for bandwidth, either failure would hit all 160. Interleaving across failure domains multiplies the blast radius.

Pool size is the other lever. The latency lesson showed Pond preferring 8 to 16 sockets because larger pools need retimers and switches; a smaller pool also means fewer hosts share each controller. Pond adds that the EMC's memory controllers must offer the same reliability features as server memory controllers, including error correction, management and isolation.

Errors that the device cannot correct are marked as **poison**: the device returns the line with an indication that its data is bad instead of silently returning wrong bytes. A CXL memory device keeps a **poison list** of addresses that are poisoned or would return poison if read, each with a source such as External, Internal or Injected (`cxl list --media-errors` shows it; writing to a memdev's `trigger_poison_list` sysfs file makes the driver fetch it and log it as kernel trace events).

When a CPU actually consumes poisoned data, the platform reports a hardware memory error, on x86 a machine check. Linux's memory-failure handler (`mm/memory-failure.c`, described in the kernel's hwpoison document) then stops using the page and kills or signals the processes that map it, with `SIGBUS`. With `vm.memory_failure_recovery` set to 0, every memory failure panics instead.

**Animation: A guest's page on CXL memory returns poison**
1. A guest load misses all caches and goes to the CXL device. The device's ECC cannot correct the line, so it answers with poisoned data.
2. The CPU consumes the poisoned line and raises a machine check. The host kernel's memory-failure handler marks the host page poisoned so it is never handed out again.
3. The page belongs to the VM, so the kernel sends SIGBUS to the hypervisor process. QEMU/KVM uses that signal to inject a machine check into the guest with the guest's address.
4. The guest's own memory-failure handler kills or signals the process that owned the page. Meanwhile the device logs the event; the host driver reads the record and emits a trace event for monitoring.

What happens next is fleet policy, not hardware. A Pond-like control plane could count the event against the device, stop placing new VMs on it, and use Pond's one-time correction (copying a VM's pool memory to local DRAM, about 50 ms per GB) to move affected VMs off a degrading EMC. The paper describes that copy mechanism for mispredicted VMs; using it after errors is our illustration.

The kernel side is still maturing. Its CXL maturity map scores component event handling as *mature* but memory-failure coordination as *initial*, so check it for the kernel you run. Device event records are retrieved, reported as trace events and cleared by the driver, per the theory-of-operation document.

Links and whole devices fail too. For an endpoint that stops responding, CXL defines a containment model: the host generates error responses for the outstanding accesses so the host does not time out, which could otherwise bring down the whole virtual hierarchy (Das Sharma et al.).

Removal is harsher. The kernel's CXL hot-plug notes warn that hard-removing a CXL.mem device without first tearing down its regions and drivers is likely to machine-check the system, or at least deliver `SIGBUS` if only user space was using it. ZONE_MOVABLE makes *planned* removal possible, because pages can be migrated away first; it does nothing for *surprise* removal, where there is no time to migrate. Memory onlined as ZONE_NORMAL can hold kernel data, and the kernel treats it as permanently attached.

**Predict:** A pooled device holds ZONE_MOVABLE memory used by ten VMs on one host. A technician pulls its cable without warning. Does ZONE_MOVABLE protect the VMs?

*Answer:* **No.** ZONE_MOVABLE only guarantees that the pages *could* be migrated elsewhere, which helps a planned offline: migrate first, then remove. A surprise removal leaves no time to migrate, so the next access to any of those pages fails. Per the kernel notes that means a machine check or `SIGBUS`, and the affected VMs lose that memory. The protection against this case is the failure-domain design above: keep pools small and do not interleave a VM's memory across devices.

Persistent CXL memory adds one more failure: power loss with data still in flight. CXL 2.0 defines **Global Persistent Flush (GPF)**, a hardware flow triggered for example by an impending power loss. In phase 1 devices stop injecting new traffic and write back their caches; in phase 2 persistent devices flush their write buffers into the persistence domain, with the host enforcing a barrier between the two. Devices also keep a **dirty shutdown count** of how many times data may have been lost, which Linux exposes in sysfs. How software orders its own flushes and fences on persistent memory is beyond this course.

Security has two layers. **CXL IDE** (Integrity and Data Encryption, added in CXL 2.0) provides confidentiality, integrity and replay protection for data crossing the link, using AES-GCM with 256-bit keys, and reuses PCIe mechanisms for device authentication and key exchange. IDE protects the wire, not the tenants: on a shared device, isolation between hosts comes from capacity ownership, such as an MLD's isolated logical devices or Pond's per-slice owner check, where a disallowed access results in a fatal memory error.

CXL 3.1 adds the **TEE Security Protocol (TSP)**, which, per the CXL 3.1 white paper, brings directly attached memory devices inside the trust boundary of a confidential VM: attestation and authentication, memory encryption, transport security, access control and Dynamic Capacity. The kernel maturity map marks TSP and IDE (subsumed by TSP) as out of scope for kernel enabling or not needing it.

What to watch in production:

- **Media errors per memdev**: corrected and uncorrected counts from the device's event records and the poison list. A rising corrected count is the early warning.
- **Dirty shutdown count** on persistent devices.
- **Link and protocol errors**, reported through PCIe AER; the maturity map scores endpoint protocol error handling as *initial*.
- **Bandwidth per node**. The region's `read_bandwidth` and `write_bandwidth` sysfs files report the device's advertised performance, not live traffic; live counters need the CXL PMU driver, scored *initial*.

> **key:** Far memory turns one host's problem into many hosts' problem. Keep each VM's memory on as few devices as possible, keep pools small, online pool memory as movable so planned removal works, and treat poison as a signal to drain a device, not just to kill one process.

**Quiz:** A VM's page on pool memory returns poison and the guest process using it is killed. Which statement about the layers is correct?
A. The CXL device retries the read until it succeeds, so no software sees the error
B. The host kernel's memory-failure handler poisons the host page and signals the hypervisor with SIGBUS, which injects a machine check into the guest, whose own handler kills the owning process
C. The guest kernel receives the CXL event record directly and offlines the device
D. The Fabric Manager unbinds the device from the host, which kills the VM

*Answer:* B. The host kernel's memory-failure handler poisons the host page and signals the hypervisor with SIGBUS, which injects a machine check into the guest, whose own handler kills the owning process. Poison is consumed by the CPU, so the host takes the machine check first. Its memory-failure handler retires the page and, for a KVM guest, signals QEMU with SIGBUS, and QEMU forwards the error into the guest. Event records go to the host driver, not the guest, and draining or unbinding the device is a later policy decision.

**Quiz:** Tenant A and tenant B have VMs whose memory sits on different slices of one pooled device. CXL IDE is enabled on every link. What does IDE protect against?
A. Tenant A's host reading tenant B's slice through a misprogrammed decoder
B. Data loss when the device loses power
C. Someone snooping or tampering with traffic on the CXL link itself; isolation between the tenants' slices still depends on the device's ownership checks
D. Poisoned lines being returned to the guest

*Answer:* C. Someone snooping or tampering with traffic on the CXL link itself; isolation between the tenants' slices still depends on the device's ownership checks. IDE is link encryption with integrity and replay protection. A host that legitimately owns its end of a link can still issue requests to addresses it should not own; stopping that is the job of per-host capacity ownership, such as logical devices or Pond's per-slice check. Power loss is GPF's job and poison is an error-reporting mechanism.

## Sources

- [CXL Consortium: Compute Express Link 3.0 white paper](https://computeexpresslink.org/wp-content/uploads/2023/12/CXL_3.0_white-paper_FINAL.pdf)
- [Pond: CXL-Based Memory Pooling Systems for Cloud Platforms (Li et al., ASPLOS 2023)](https://arxiv.org/abs/2203.00241)
- [TPP: Transparent Page Placement for CXL-Enabled Tiered-Memory (Al Maruf et al.)](https://arxiv.org/abs/2206.02878)
- [Demystifying CXL Memory with Genuine CXL-Ready Systems and Devices (Sun et al., 2023)](https://arxiv.org/abs/2303.15375)
- [Linux kernel docs: CXL driver theory of operation](https://docs.kernel.org/driver-api/cxl/theory-of-operation.html)
- [Linux kernel docs: CXL devices and protocols](https://docs.kernel.org/driver-api/cxl/devices/device-types.html)
- [Linux kernel docs: CXL memory and the page allocator](https://docs.kernel.org/driver-api/cxl/allocation/page-allocator.html)
- [Linux kernel docs: CXL memory and reclaim (demotion)](https://docs.kernel.org/driver-api/cxl/allocation/reclaim.html)
- [Linux kernel docs: ACPI CEDT and CFMWS](https://docs.kernel.org/driver-api/cxl/platform/acpi/cedt.html)
- [Linux kernel docs: sysctl kernel.numa_balancing](https://docs.kernel.org/admin-guide/sysctl/kernel.html)
- [ndctl: cxl create-region documentation](https://github.com/pmem/ndctl/blob/main/Documentation/cxl/cxl-create-region.txt)
- [Das Sharma et al.: An Introduction to the Compute Express Link (CXL) Interconnect](https://arxiv.org/abs/2306.11227)
- [CXL Consortium: CXL 2.0 Specification (evaluation copy)](https://computeexpresslink.org/wp-content/uploads/2024/02/CXL-2.0-Specification.pdf)
- [CXL Consortium: CXL 3.1 white paper](https://computeexpresslink.org/wp-content/uploads/2023/12/CXL_3.1-White-Paper_FINAL.pdf)
- [QEMU documentation: Compute Express Link (CXL)](https://www.qemu.org/docs/master/system/devices/cxl.html)
- [Linux kernel docs: CXL subsystem maturity map](https://docs.kernel.org/driver-api/cxl/maturity-map.html)
- [Linux kernel docs: CXL memory hotplug](https://docs.kernel.org/driver-api/cxl/linux/memory-hotplug.html)
- [Linux kernel docs: CXL device hotplug](https://docs.kernel.org/driver-api/cxl/platform/device-hotplug.html)
- [Linux kernel docs: memory hot(un)plug admin guide](https://docs.kernel.org/admin-guide/mm/memory-hotplug.html)
- [Linux kernel docs: hwpoison (memory failure handling)](https://docs.kernel.org/mm/hwpoison.html)
- [Linux kernel ABI: debugfs-cxl (poison injection)](https://www.kernel.org/doc/Documentation/ABI/testing/debugfs-cxl)
- [ndctl: daxctl reconfigure-device documentation](https://github.com/pmem/ndctl/blob/main/Documentation/daxctl/daxctl-reconfigure-device.txt)
- [Linux kernel ABI: weighted interleave sysfs](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-kernel-mm-mempolicy-weighted-interleave)
