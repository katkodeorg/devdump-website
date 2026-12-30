# Kernel bypass: driving NICs and NVMe from user space (DPDK, SPDK)

Why kernel I/O paths run out of cycles at line rate, how DPDK and SPDK hand devices to user space, how flows reach cores, what replaces the kernel's stacks, and when XDP, io_uring or busy polling is enough.

Storage, I/O and distributed · Advanced · 11 lessons · about 165 minutes · https://devdump.katkode.com/courses/kernel-bypass

Why it matters: DPDK and SPDK go past zero-copy to drive NICs and NVMe from user space.

Prerequisites: [Zero-copy I/O: sendfile, splice and MSG_ZEROCOPY](https://devdump.katkode.com/courses/zero-copy-io.md), [NVMe and SSD internals: FTL, garbage collection, write amplification](https://devdump.katkode.com/courses/nvme-ssd-internals.md)

## What you will learn

- Compute the per-packet and per-I/O cycle budget at a given link speed, clock and target rate
- Explain how vfio-pci, BAR mapping, hugepages, SR-IOV and the IOMMU let a process drive a device safely
- Trace a poll-mode receive and transmit burst through descriptor rings, done flags and tail doorbells
- Compute rte_ring occupancy across 32-bit wraparound and doorbell writes per I/O under batching
- Compute the RSS queue for a flow with the Toeplitz hash and explain why replies can land on another core
- Trace a frame through AF_XDP's FILL, RX, TX and COMPLETION rings and say what XDP keeps that bypass gives up
- Choose between an L2/L3 data plane, a user-space stack, SPDK with NVMe-oF and io_uring for a service
- Decide between full bypass, bifurcated drivers, AF_XDP, busy polling and the kernel stack for a workload

## Lesson 1: The per-packet budget: why the kernel path runs out of cycles

Zero-copy I/O (the previous course) removed the data copies, but every packet or disk command still travels through the kernel: an interrupt, the kernel driver, generic bookkeeping structures, a system call to hand data to the program, and locks shared with every other user of the device.

**Kernel bypass** removes the kernel from that path entirely. The device driver runs *inside the application*: the program writes the device's registers itself and the device moves data straight into the program's memory by DMA (direct memory access, where the device reads and writes RAM without the CPU). DPDK (Data Plane Development Kit) does this for network cards, SPDK (Storage Performance Development Kit) for NVMe SSDs.

Why go that far? Count the time per packet. The smallest Ethernet frame is 64 bytes, and on the wire each frame also carries an 8 byte preamble and start delimiter plus a 12 byte gap before the next frame: 84 bytes, or 672 bits.

At 10 Gbit/s that is 10 x 10^9 / 672 = **14.88 million packets per second**, one packet every **67.2 ns**. Sending frames back to back at the link's full speed like this is called **line rate**. The ixy paper (a teaching driver from the Technical University of Munich) benchmarks its forwarder (a program that receives each packet on one port and sends it out of another) and DPDK at exactly this load: 29.76 Mpps (million packets per second) across two 10 Gbit/s ports.

$$
\text{cycles per packet} = f_{\text{CPU}} \cdot \frac{84 \times 8\ \text{bits}}{R_{\text{link}}} = 3.0\,\text{GHz} \cdot \frac{672\ \text{bits}}{10\ \text{Gbit/s}} = 201.6\ \text{cycles}
$$
*Cycles per packet is the core's clock rate times the time one minimum frame occupies the wire: 3.0 billion cycles per second times 67.2 ns = 201.6 cycles. That is the whole budget to receive, process and send it. The ixy paper rounds it to 200 cycles.*

**Animation: Cycle budget per packet versus link speed**
1. At 3.0 GHz the budget is 2016 cycles at 1 Gbit/s but only 201.6 at 10 Gbit/s. ixy measured about 100 cycles per packet just to allocate and free Linux's packet struct (sk_buff) in Open vSwitch (a software switch inside Linux).
2. Read the curve at 100 Gbit/s: 20.2 cycles per packet. No single core keeps up; the NIC spreads flows over several receive queues (receive side scaling, RSS: a hash of addresses and ports picks the queue), each polled by its own core. Lesson 6 shows how.
3. At 2.4 GHz the 10 Gbit/s budget drops to 161.3 cycles. DPDK forwarded a packet in 61 cycles in ixy's test, which leaves room for real work.

Storage hit the same wall once SSDs got fast. SPDK's developers set out to do 10 million 4 KiB reads per second on one core running at 4.0 GHz: 4.0 x 10^9 / 10^7 = **400 cycles (100 ns) per I/O**. In their benchmark a single division instruction, used to pick a random block address, already ate 6% of that budget.

At these budgets, fixed per-operation costs dominate: taking an interrupt, switching into the kernel, initializing a general-purpose metadata struct, grabbing a lock. Kernel bypass is a way to remove each of them.

**Animation: Kernel path versus bypass path for one received packet**
1. The normal path: the NIC raises an interrupt, the kernel driver builds a packet struct, the stack processes it, and the program fetches it with a system call.
2. Each hop costs fixed cycles per packet no matter how small the packet is. Copies are only part of it.
3. Bypass: the NIC writes packets by DMA into buffers the application owns, and the application's own poll-mode driver (PMD) checks for them in a loop. No interrupt, no system call.
4. The kernel still has a small role: a stub driver (vfio-pci) hands the device to the process at startup. After that the data path never enters the kernel.

> **key:** Kernel bypass means the **device driver lives in your process**. Data moves between device and application memory by DMA, the application learns about it by polling memory, and nothing on the per-packet or per-I/O path enters the kernel.

> **warn:** Misconception: bypass is mainly about avoiding copies. The kernel already offers zero-copy paths. At 14.88 Mpps the killers are fixed per-packet costs (interrupts, mode switches, metadata setup, shared locks), which is why minimum-size packets are the benchmark that matters.

**Predict:** A 25 Gbit/s port receives minimum-size frames and your core runs at 2.5 GHz. How many cycles does one core get per packet?

*Answer:* 672 bits / 25 Gbit/s = 26.88 ns per packet, times 2.5 GHz = **67.2 cycles**. That is about the cost of one L2 miss that hits L3 (roughly 20 ns, per SPDK's authors), and a single last-level cache miss to DRAM would blow the whole budget, so even a bypass driver needs several cores and several receive queues to reach line rate with real per-packet work.

**Quiz:** Why do people benchmark packet I/O with 64 byte frames rather than 1500 byte frames?
A. Because they maximize packets per second, so fixed per-packet costs (interrupts, syscalls, metadata) dominate and are exposed
B. Because 64 byte frames are the most common size on real networks
C. Because NICs can only DMA 64 bytes at a time
D. Because larger frames do not fit in a 2 KiB packet buffer

*Answer:* A. Because they maximize packets per second, so fixed per-packet costs (interrupts, syscalls, metadata) dominate and are exposed. Throughput in bits is the same, but small frames mean the most packets per second, and most driver and stack costs are per packet, not per byte. That is the worst case a data plane must survive.

**Quiz:** A design spends 100 cycles per packet allocating and initializing a generic packet struct. At 3.0 GHz, can one core forward 10 Gbit/s of minimum-size frames?
A. Yes, 100 cycles is well under the budget
B. Yes, as long as the copies are removed
C. No: the budget is about 200 cycles, and allocation alone takes half, leaving too little for receive, lookup and transmit
D. It depends only on the link's MTU (maximum transmission unit, the largest payload one frame may carry)

*Answer:* C. No: the budget is about 200 cycles, and allocation alone takes half, leaving too little for receive, lookup and transmit. The budget is 3.0 GHz x 67.2 ns, about 202 cycles. ixy measured DPDK's entire forwarding path at 61 cycles; a 100 cycle metadata step alone eats half of the line-rate budget before any real work.

## Lesson 2: Handing the device to user space: vfio-pci, BARs and DMA memory

A driver needs three things from the hardware: its **registers**, which a PCIe device exposes as memory ranges called BARs (base address registers) so the CPU drives it with MMIO (memory-mapped I/O) loads and stores; **DMA memory** the device can read and write by address; and optionally **interrupts**. Normally only kernel code may touch any of these. Kernel bypass must hand all three to a process, safely.

Step one is taking the device away from its kernel driver. On Linux you *unbind* the device (a write to a file in sysfs, the /sys filesystem through which the kernel exposes devices and drivers) and *bind* it to `vfio-pci` (or the older `uio`, Userspace I/O, drivers). VFIO (Virtual Function I/O) is the kernel framework that hands a device to a user-space process safely, and vfio-pci is its driver for PCI devices. SPDK's docs call these dummy drivers: they do not initialize the hardware, they just mark the device as taken so the kernel does not re-attach its real driver, and they expose it to user space.

Once unbound, the kernel cannot use the device: a port bound to vfio-pci is no longer a Linux network interface (and DPDK in turn ignores ports left under Linux control). For an NVMe SSD, `/dev/nvme0n1` disappears and any filesystem mounted on it goes with it: the whole kernel block stack is out of the picture.

Two more pieces appear in the setup. DMA buffers live in **hugepages**, pages of 2 MiB (or 1 GiB) instead of the usual 4 KiB; you reserve them ahead of time, and the reason comes below. And VFIO leans on the **IOMMU** (I/O memory management unit), a hardware unit that does for devices what the CPU's MMU does for programs: the kernel gives it page tables that translate the addresses a device uses into physical addresses, and it blocks any DMA to an address with no mapping.

```
# load the VFIO driver and see who owns each port
sudo modprobe vfio-pci
./usertools/dpdk-devbind.py --status

# give port 82:00.0 to DPDK (it vanishes from Linux)
sudo ./usertools/dpdk-devbind.py --bind=vfio-pci 0000:82:00.0

# reserve 1024 x 2 MB hugepages (2 GiB) for packet buffers
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# later: hand the port back to the kernel ixgbe driver
sudo ./usertools/dpdk-devbind.py --bind=ixgbe 0000:82:00.0
```
*Commands from DPDK's Linux getting-started guide. Binding needs root; viewing status does not.*

**Animation: How a process takes ownership of a device through VFIO**
1. At boot the kernel's own driver owns the NIC and Linux uses it as a normal network interface.
2. dpdk-devbind unbinds ixgbe (Linux's driver for Intel 10 Gbit/s cards) and binds vfio-pci. vfio-pci does not program the NIC; it only claims it and exposes it under /dev/vfio.
3. The process opens the VFIO device and maps the device's BAR into its address space. Writing to that memory is now a register write on the NIC.
4. The process registers its hugepage buffers with the IOMMU (VFIO_IOMMU_MAP_DMA). The device gets I/O virtual addresses (IOVAs) that the IOMMU translates and checks.
5. Steady state: the device DMAs packets through the IOMMU into the buffers and the process drives registers directly. The kernel is not on the data path.

Now the hard part: DMA. A device does not understand the process's virtual addresses. Without an IOMMU it needs **physical** addresses, and Linux gives no guarantee that a virtual page keeps the same physical page: swapping, compaction (the kernel moving pages to assemble larger free ranges) and memory hot-add can all move it. `mlock`, the call that keeps a page in RAM, only prevents swapping; POSIX has no call that pins a physical address.

DPDK and SPDK solve this with **hugepages** (2 MiB by default). Linux does not swap or compact them (and VFIO pins whatever it maps), they are physically contiguous inside each page, and fewer pages also means fewer TLB misses. The TLB (translation lookaside buffer) is the CPU's small cache of virtual-to-physical page translations; one 2 MiB entry covers what 2 MiB / 4 KiB = 512 entries of 4 KiB pages would. That is why SPDK insists that I/O buffers come from `spdk_dma_malloc()` and friends.

**Animation: Why a moved page breaks DMA, and how the IOMMU fixes it**
1. A buffer of four ordinary 4 KiB pages. The driver looked up their physical frames (for example in /proc/self/pagemap) and gave those addresses to the device.
2. Simplified: the kernel compacts memory and moves v1 to frame p311. The device still holds p903, so its next DMA writes into memory that now belongs to someone else.
3. Hugepages: the same buffer lives inside one 2 MiB page, physically contiguous and never swapped or compacted by Linux, so one lookup stays valid.
4. With an IOMMU the device is given I/O virtual addresses. VFIO maps each IOVA to the buffer's pages and keeps them in place, and a stray DMA outside the mappings is blocked.

The IOMMU (I/O memory management unit) is what makes VFIO safe. VFIO grants devices by **IOMMU group**, the smallest set of devices the hardware can isolate from everything else. The IOMMU tells devices apart by the requester ID stamped on each DMA, and a PCIe-to-PCI bridge (a chip linking an older PCI bus to PCIe) stamps its own ID on traffic from devices behind it. A device behind such a bridge therefore shares a group with the bridge, so all of them must be given to VFIO (or left without a driver) together.

> **warn:** No IOMMU, no safety. `uio_pci_generic`, `igb_uio` and VFIO's `enable_unsafe_noiommu_mode` let the device DMA to any physical address. A bug in the application then corrupts the kernel or other processes: the ixy authors report losing a filesystem to rogue DMA writes on a misconfigured server. DPDK recommends vfio-pci with the IOMMU enabled.

Clouds and VMs rarely hand you a whole NIC: a cloud VM usually gets a VF or a paravirtual device, such as AWS ENA, Azure MANA or Google gVNIC, each with its own DPDK PMD. **SR-IOV** (Single Root I/O Virtualization) is a PCIe capability that makes one physical device appear as several: the real device is the **physical function** (PF) and the copies are **virtual functions** (VFs). Writing a count to the PF's `sriov_numvfs` file in sysfs creates the VFs. Each VF has its own PCIe routing ID and its own register space, so it appears as a separate PCI device that can be bound to vfio-pci for a DPDK process or passed through to a VM.

A VF gets only its own queues. On Intel NICs, DPDK's guide explains, global port resources stay with the PF, and a VF must ask the PF driver through a mailbox to change them, so the host keeps control of the port. And because each VF has its own routing ID, the IOMMU can tell its DMA apart from the PF's.

Without SR-IOV, the paravirtual route works: DPDK's virtio PMD drives a VM's virtio-net device from inside the guest, and on the host DPDK's vhost library serves the VM's virtio rings from user space (vhost-user, set up over a Unix domain socket).

**Animation: SR-IOV: one port, a PF for the host, VFs for processes and VMs**
1. Before SR-IOV is enabled the device is one PCIe function: the PF with its normal kernel driver and one Linux interface.
2. echo 2 > /sys/bus/pci/devices/<PF>/sriov_numvfs: two VFs appear as new PCI devices, each with its own routing ID and registers.
3. VF 0 is bound to vfio-pci and driven by a DPDK process; VF 1 is passed through to a VM. Each gets its own queues on the shared port.
4. VFs reach global settings only through the PF's mailbox, so the host still controls the port. The IOMMU tells VF 0's DMA apart by its routing ID.

**Quiz:** You bind the NVMe SSD that holds a mounted /data filesystem to vfio-pci so an SPDK app can use it. What happens to /data?
A. It keeps working; SPDK and the kernel share the drive
B. The kernel loses the device: /dev/nvme0n1 disappears and the filesystem on it is gone from the kernel's view
C. It becomes read-only until SPDK exits
D. SPDK mounts it in user space automatically

*Answer:* B. The kernel loses the device: /dev/nvme0n1 disappears and the filesystem on it is gone from the kernel's view. Unbinding removes the kernel driver, so the block device and everything built on it vanish. SPDK provides its own user-space storage layers, but not the kernel filesystem you had mounted.

**Quiz:** Why do DPDK and SPDK allocate I/O buffers from hugepages rather than plain malloc memory?
A. Because NICs cannot DMA into 4 KiB pages
B. Because VFIO only accepts 1 GiB pages
C. Because hugepages are faster for the device to read over PCIe
D. Because hugepages give fewer, pinned, physically contiguous mappings, so fewer CPU and I/O translation misses

*Answer:* D. Because hugepages give fewer, pinned, physically contiguous mappings, so fewer CPU and I/O translation misses. The device must be given addresses that stay valid. Linux does not swap or compact hugepages and each one is physically contiguous; with an IOMMU, VFIO pins whatever it maps. Fewer, larger mappings also mean fewer TLB and IOMMU translation misses (lesson 11 measures the IOMMU cost).

## Lesson 3: Poll-mode drivers: descriptor rings, doorbells and bursts

Recall from NVMe that a device and its driver share **rings** in host memory. A NIC works the same way. A receive (RX) ring is an array of small descriptors, 16 bytes each on the Intel 82599 (a 10 Gbit/s Ethernet controller) that ixy drives. At startup the driver fills every descriptor with the physical address of an empty packet buffer from a **memory pool** (mempool) of fixed-size buffers.

Ownership passes between NIC and driver through two indexes: the NIC advances a **head** as it fills buffers, and the driver advances a **tail** register to give descriptors back.

When a packet arrives the NIC DMAs it into the next buffer and sets a *done* flag in that descriptor. The driver can detect this in two ways. Reading the NIC's head register costs a PCIe round trip. Reading the done flag costs almost nothing, because on many servers the device's DMA write lands in the CPU's last-level cache (Intel calls this DDIO, explained below): ixy describes it as the difference between a cache miss and a cache hit for every packet. So poll-mode drivers check flags in memory, and only *write* the tail register, once per batch. That tail write is the NIC's **doorbell**, the same idea as the NVMe doorbell: a register write that tells the device new work (here, fresh empty buffers) is ready, issued after a write barrier so the device never sees the new tail before the descriptors it covers.

Why would a DMA write land in a cache at all? On Intel servers, **DDIO** (Data Direct I/O) sends PCIe writes into the last-level cache instead of DRAM. If the line is already cached it is overwritten in place; otherwise a new line is allocated, but only inside a small slice of the cache, by default two of its ways (a *way* is one column of a set-associative cache), as Farshin et al. ([ATC 2020](https://www.usenix.org/conference/atc20/presentation/farshin)) report from Intel's documents.

That slice is why the done-flag read is usually a hit, and it is also the limit. When more packet buffers are in flight than the slice holds, newly arriving packets evict older ones to DRAM before the core reads them, the *leaky DMA* problem, and the core misses after all. Farshin et al. show that changing how many ways DDIO may use decides whether 2 cores can forward 1500-byte packets at 100 Gbit/s with large rings. It is one more reason huge rings are not free (lesson 11). Other platforms treat device writes differently, so the cache-hit assumption is platform-specific.

**Animation: One receive queue through a burst (8 descriptors)**
1. Simplified 8-slot ring. Every descriptor points at an empty buffer and belongs to the NIC. The driver's next slot to check is 0.
2. Three packets arrive. The NIC DMAs them into the buffers of slots 0 to 2 and sets each done flag. No interrupt is raised; nobody is told.
3. rte_eth_rx_burst() reads the flags in slots 0, 1, 2 (cache hits), returns the 3 buffers to the app, and stops at slot 3, which is not done.
4. The driver puts 3 fresh mempool buffers into slots 0 to 2, then does one MMIO write of the tail register to hand all 3 back. One doorbell for the whole burst.
5. The next poll finds slot 3 not done and returns 0 packets at once: no blocking, no register access. The loop simply polls again.

The application side is a loop that never sleeps. Below is the core of DPDK's [l2fwd example](https://github.com/DPDK/dpdk/blob/main/examples/l2fwd/main.c), lightly trimmed. Each worker core (an *lcore*, a thread DPDK pins to one CPU) polls its port for up to 32 packets, rewrites the MAC addresses, and queues them for transmit (TX). Each packet arrives as an **mbuf**, DPDK's packet buffer: a small header with metadata such as length and port, followed by the packet bytes, all taken from a mempool.

**Animation: The l2fwd main loop, one iteration at a time**
1. Idle link. rx_burst returns 0 and the loop spins straight back. The core shows 100% busy even though no work is done.
2. A burst arrives: rx_burst returns 32 packet pointers (mbufs) in one call, the maximum the loop asked for.
3. Each packet is rewritten in place and added to a transmit buffer. When the buffer reaches 32 packets it is sent as one TX burst with one tail-register write.
4. Only 5 packets trickle in. They sit in the TX buffer until the timer check, about every 100 us, flushes them so a slow trickle is not delayed forever.

**Predict:** Interrupts let a core sleep until a packet arrives. At a light load of 0.1 Mpps, would you expect interrupt-driven receive to have lower or higher latency than busy polling?

*Answer:* **Higher.** ixy measured median forwarding latency of 3.8 us with polling versus 7.7 us with interrupts (no throttling), 11.3 us with 10 us interrupt throttling and 107.4 us with 200 us throttling. An interrupt must wake the CPU from a sleep state, switch into interrupt context and then still poll the NIC. Polling skips all of that, paid for in power.

**Animation: Forwarding latency at 0.1 Mpps: polling versus interrupts (ixy)**
1. Median latency. Interrupt throttling (ITR, a minimum gap between interrupts) makes the NIC wait before signalling, adding delay directly.
2. 99.99th percentile. Tails grow too: 5.8 us polling against 11.0 and 15.3 us with interrupts and 240 us with heavy throttling.
3. Maximum observed. Polling stays at 15.8 us; interrupts reach 76.6 and 78.4 us, and 360 us with 200 us throttling. Measured on one ixy test system with hardware timestamps.

Bursts matter for the same reason. Every receive or transmit ends in an MMIO write of a tail register, which ixy calls a slow operation, so both ixy and DPDK update it once per batch. DPDK's vector (SIMD) transmit path even requires bursts of at least 4. Gains flatten out, though: ixy saw L1 cache misses per packet rise as batches grew, and recommends not making batches too large.

A simple model shows the shape. Say each packet needs w cycles of work and each burst pays a fixed d cycles (the doorbell write and the function call). A burst of B packets then costs w + d/B cycles per packet, so a core at clock f moves f / (w + d/B) packets per second. With f = 2.4 GHz, w = 60 and d = 300, B = 1 gives 2.4 x 10^9 / 360 = 6.7 Mpps, while B = 32 gives 2.4 x 10^9 / 69.4 = 34.6 Mpps.

**Animation: Simplified model: throughput per core versus burst size**
1. Simplified model, not a measurement: a per-burst cost d (doorbell write, function call) is shared by B packets. With an assumed d of 300 cycles, B = 1 gives 6.7 Mpps.
2. At B = 32 the per-burst cost is under 10 cycles per packet and the curve is nearly flat. Beyond that, real systems also pay L1 cache misses the model ignores.
3. At 1.2 GHz no burst size reaches line rate for two 10 Gbit/s ports (29.76 Mpps): per-packet work, not the doorbell, is now the limit. ixy saw the same flattening at 1.2 GHz.

**Quiz:** A new driver checks for received packets by reading the NIC's head register on every poll. What is the main problem?
A. Each read is a PCIe round trip, while the done flag in the descriptor is already in the CPU cache
B. Nothing; it is the standard method
C. Reading the head register disables DMA
D. The head register is only valid after an interrupt

*Answer:* A. Each read is a PCIe round trip, while the done flag in the descriptor is already in the CPU cache. MMIO reads stall the core for a full trip across PCIe. Checking the done flag written by DMA into the last-level cache is far cheaper; drivers only write the tail register, once per burst.

**Quiz:** Your forwarder calls rte_eth_tx_burst with one packet at a time and throughput is poor. Which change helps most?
A. Increase the RX ring from 1024 to 8192 descriptors
B. Switch the port to interrupt mode
C. Collect packets and transmit them in bursts of around 32, so one tail write covers many packets
D. Allocate packet buffers with malloc instead of a mempool

*Answer:* C. Collect packets and transmit them in bursts of around 32, so one tail write covers many packets. Per-call and per-doorbell costs are fixed, so sharing them across a burst divides them by the burst size. Larger rings do not add throughput (ixy found none above 64 descriptors) and interrupts add latency.

## Lesson 4: Lab: run testpmd without a NIC, then read a 100-line receive path

So far every DPDK program in this course has only been read. This lab runs code in three parts: run DPDK's test application on a fake port, measure a toy descriptor ring (its driver loop is shown; it runs on any multicore machine), and read the real receive function of a small user-space driver line by line.

A tiny example first. DPDK can create **virtual devices** in software: `--vdev net_null0` adds a port whose driver, the NULL PMD, hands back the requested number of empty 64-byte packets on every receive call and simply frees every packet you transmit. No NIC, no binding to vfio-pci and, with the option `--no-huge` for the EAL (Environment Abstraction Layer, the DPDK library that sets up cores, memory and devices before the app runs) (use ordinary anonymous memory instead of hugepages), no hugepage reservation.

```
# On a Linux machine with DPDK built (meson + ninja). The null
# ports below need no NIC.
./build/app/dpdk-testpmd -l 0-3 --no-huge -m 1024 \
    --vdev net_null0 --vdev net_null1 -- -i --burst=32

testpmd> start                 # io mode: port 0 to port 1 and back
testpmd> show port stats all   # run twice, a few seconds apart
testpmd> stop                  # prints the forward statistics
testpmd> quit

# experiment: restart with --burst=1, 4, 128 and compare Rx-pps
# experiment: --vdev "net_null0,copy=1" makes the PMD copy packet data
# experiment: set fwd mac   (rewrites MAC addresses: touches every packet)
```
*Options from DPDK's testpmd and EAL guides and the NULL PMD page. Everything before -- is for the EAL (-l picks cores 0 to 3); everything after is for testpmd (-i is the interactive prompt). io forwarding, the default, forwards packets as-is without reading their data.*

`show port stats` prints the port counters from DPDK's `struct rte_eth_stats`. What each one means:

- **RX-packets / TX-packets**: packets received and sent successfully (`ipackets`, `opackets`).
- **RX-missed** (`imissed`): packets the hardware dropped because the RX queue had no free descriptor. The core was too slow or the ring too small.
- **RX-errors / TX-errors**: bad frames received, failed transmits.
- **RX-nombuf** (`rx_nombuf`): times the driver could not get an mbuf from the mempool to refill a descriptor. The pool is too small or something leaks buffers (lesson 5 sizes pools).
- **Rx-pps / Tx-pps**: the rate since the previous `show`.

On null ports there is no wire and no hardware ring, so RX-missed has nothing to count and the rate measures how many packets per second one forwarding core (testpmd's default is one) can push through testpmd and the PMD.

Now vary `--burst` (1 to 512, default 32). Lesson 3's model predicts the shape: a fixed cost per call is shared by B packets, so 1 is slow, the gain flattens out somewhere past 32. The other two experiments separate costs: `copy=1` makes the NULL PMD copy each packet's data, and `set fwd mac` makes testpmd rewrite the Ethernet addresses, so both add per-byte or per-packet work on top of the pure pointer passing of io mode.

What this lab cannot show: `--rxd` and `--txd` set descriptor ring sizes (defaults 128 and 512), but a null port has no hardware ring to fill, so the ring-size and latency effects of lesson 11 need a real NIC and a traffic generator.

**Predict:** Without a NIC, a toy stands in: two threads share a 512-slot ring of 16-byte descriptors. A "nic" thread sets done flags; the "driver" polls them, refills the slot and publishes a tail index once per burst. How much faster would you expect burst 128 to be than burst 1?

*Answer:* Median of 3 runs of 50 million packets, with the operating system picking the cores: **49.0 Mpps** at burst 1, 107.3 at 8, 202.0 at 32 and **355.5 Mpps** at 128, about 7.3 times faster, with doorbells per packet falling from 1 to 0.008. The toy's doorbell is a store to a cache line the other core reads, much cheaper than an MMIO write across PCIe, so only the trend carries over to a real NIC. Unlike lesson 3's model, the toy keeps gaining past 32: it does almost no work per packet, so the per-burst cost stays the larger share for longer.

```
/* driver side of rxring.c: poll done flags, refill, one doorbell */
while (got < total) {
    uint32_t last = rx_index, n;
    for (n = 0; n < burst; n++) {
        struct desc *d = &ring[rx_index];
        if (!(atomic_load_explicit(&d->status, memory_order_acquire) & DD))
            break;                         /* slot not done: stop */
        atomic_store_explicit(&d->status, 0, memory_order_relaxed);
        d->addr = got;                     /* "new buffer" for the slot */
        last = rx_index;
        rx_index = (rx_index + 1) & MASK;  /* RING = 512, a power of two */
    }
    if (n) {                               /* the doorbell: tail store */
        atomic_store_explicit(&tail, last, memory_order_release);
        doorbells++;
        got += n;
    }
}
/* the "nic" thread sets DD on slots up to tail, re-reading tail only
   when it runs out of free slots */
```
*The driver loop of the toy rxring.c (77 lines in all with the nic thread and timing; built with cc -O2 -std=c11 -pthread). It follows ixgbe_rx_batch below: check the done flag, replace the buffer, advance with a power-of-two mask, one tail write per burst.*

**Animation: Toy descriptor ring: throughput by burst size**
1. Median of 3 runs of 50 million packets each (runs ranged 48.8 to 50.0 Mpps at burst 1, 349.4 to 357.3 at burst 128). Real output of rxring on an ARM CPU; a toy, not a NIC.
2. Doorbells per packet in the same runs, times 1000: 1000, 125, 31.3 and 7.8, exactly 1 per burst. Batching cuts the shared-line writes the two cores fight over.

Now the real thing. [ixy](https://github.com/emmericp/ixy) is the teaching driver from lesson 1's measurements: a forwarder including its whole driver for Intel 82599-family NICs in about 1000 lines of C (in 2019 its authors rewrote it in nine high-level languages, from Rust to Python, arguing for memory-safe drivers). Its receive function, `ixgbe_rx_batch` in `src/driver/ixgbe.c`, is the loop from lesson 3's ring figure written out. It is shown below lightly trimmed (its interrupt-mode code and most comments removed). Two ideas from earlier lessons appear directly: each slot gets a fresh buffer from the mempool the moment its packet is taken, and the tail register (RDT) is written once, after the loop.

**Animation: ixy's ixgbe_rx_batch on lesson 3's burst of three packets**
1. Same state as lesson 3's figure: packets sit in slots 0, 1 and 2 with their done (DD) flags set. The function starts at the slot it stopped at last time.
2. Read the status word of slot 0 straight from memory. DD is set, so a packet is there. EOP (end of packet) must also be set: ixy does not chain buffers for frames larger than one buffer.
3. Take the buffer, record its length, then refill the slot at once: a new buffer from the mempool, its physical address written into the descriptor. Writing hdr_addr = 0 clears the old status flags.
4. Advance with wrap_ring, which masks with num_entries - 1: the reason ixy demands power-of-two ring sizes. Slots 1 and 2 repeat the same steps.
5. Slot 3 has no DD flag: the loop stops without touching any device register. If nothing at all had arrived, the function would return 0 right here.
6. One MMIO write: RDT = last_rx_index = 2, the tail in lesson 3's figure. It points at the last refilled slot, not the next one, because with RDT equal to the NIC's head the card would see no free descriptors and drop.

> **tip:** Read ixy before reading a DPDK PMD. DPDK's drivers do the same steps but add vector code, offload flags and dozens of device variants. ixy's comments cite sections of the Intel 82599 datasheet, so each line can be checked against the hardware's own description.

**Predict:** Exercise: open `ixgbe_tx_batch` in the same file. Where does it write the TX tail (TDT), how often, and how does it get sent buffers back into the mempool?

*Answer:* Step 1 reclaims: once at least `TX_CLEAN_BATCH` = 32 descriptors are in flight, it reads the DD flag of only the **last** descriptor of that batch, and if the NIC has set it, frees all 32 buffers with `pkt_buf_free`. Reading one flag per 32 packets keeps cleanup cheap. Step 2 fills one descriptor per packet (buffer address, then flags such as EOP and RS (report status: write back DD when sent) plus the length) and stops if the next slot is still waiting to be reclaimed. Finally it writes the tail **once per call**: `set_reg32(dev->addr, IXGBE_TDT(queue_id), queue->tx_index)`.

> **warn:** What needs real hardware and root: binding a NIC to vfio-pci, reserving hugepages, ixy itself (82599, X540, X550 or virtio NICs; it unbinds the device without checking whether it is in use), and every ring-size or latency effect. The null-port lab only needs a Linux machine with DPDK built; DPDK's guide lists what running without root requires on your system.

**Quiz:** A testpmd run on a real NIC shows RX-nombuf climbing steadily while RX-missed stays at 0. What is the most likely cause?
A. The core is too slow to keep up with the link
B. The RX ring has too few descriptors
C. The mempool runs out of mbufs, because it is too small or the application never frees some buffers
D. The NIC's checksum offload is disabled

*Answer:* C. The mempool runs out of mbufs, because it is too small or the application never frees some buffers. rx_nombuf counts failed mbuf allocations while refilling descriptors. A slow core or a short ring shows up as imissed (hardware drops for lack of descriptors) instead. Size the pool for every ring, burst and cache (lesson 5), and look for leaks.

**Quiz:** ixy's transmit cleanup checks the done flag of only the last descriptor in each batch of 32. Why is that safe?
A. Because the NIC never writes done flags on the other 31 descriptors
B. Because the queue is processed in ring order, so a done flag on the batch's last descriptor means the whole batch has been sent
C. Because the mempool checks each buffer again before reuse
D. It is not safe; ixy accepts occasional corruption

*Answer:* B. Because the queue is processed in ring order, so a done flag on the batch's last descriptor means the whole batch has been sent. ixy's code relies on in-order processing: when the hardware marks the last descriptor of the batch as sent, all 32 buffers go back to the mempool. Its comment says checking every descriptor would cost too much, so one memory read covers 32 frees.

## Lesson 5: Scaling across cores: one queue per core, rings and mempools

One core cannot do 100 Gbit/s, so a bypass application must scale across cores, and at a budget of tens of cycles even an uncontended atomic instruction hurts. The rule in both projects is the same: **give each core its own hardware queue and never share it**.

DPDK's poll-mode driver guide: each receive queue is polled by a single lcore, each core gets its own transmit queue per port, and sharing queues between cores "requires global locks and severely impacts performance". SPDK: a queue pair has no locks or atomics, so only one thread may use it at a time, and the driver does not check this, because checking would need a lock.

Why can a user-space driver do this when the kernel cannot? An application knows exactly how many threads it created. A kernel driver serves every process on the machine with a thread population that changes all the time, so it maps hardware queues to CPU cores and takes a lock to coordinate the threads that run on each core. SPDK's authors call the difference "very minor, but measurable" for NVMe. Most NVMe drives offer 32 to 128 queue pairs, enough for one per thread.

**Animation: Run-to-completion versus pipeline**
1. Run-to-completion: the NIC hashes each flow to one receive queue. lcore 0 owns queue 0, lcore 1 owns queue 1; each receives, processes and transmits its own packets with no shared state.
2. Pipeline: lcore 1 only receives, then passes packet pointers to a worker core through a lockless ring. Useful when processing is heavy or staged.
3. What is never allowed: two lcores polling one queue. That needs a lock around every burst, the exact cost bypass was meant to remove.

Cores that must talk use **rte_ring**, DPDK's fixed-size lockless FIFO of pointers. It keeps a producer head and tail and a consumer head and tail. A producer reserves slots by moving the producer head (one 32-bit compare-and-swap when several producers race), copies its pointers in, then publishes them by moving the producer tail. Consumers do the mirror image. Because whole bursts are reserved in one step, dequeuing 32 objects costs about the same as dequeuing one.

The indexes are free-running unsigned 32-bit counters that are never reset; the slot is the index masked by size - 1 (size is a power of two).

$$
\text{entries} = (\text{prod\_tail} - \text{cons\_head}) \bmod 2^{32}, \qquad \text{free} = (\text{mask} + \text{cons\_tail} - \text{prod\_head}) \bmod 2^{32}
$$
*Unsigned subtraction wraps automatically, so the formulas stay correct when a counter overflows. The ring always keeps between 0 and size - 1 entries.*

**Animation: An 8-slot rte_ring across a 32-bit wraparound**
1. Empty ring, mask 7. Both counters equal 4294967294 (2^32 - 2), which masks to slot 6. entries = 0, free = 7: one slot always stays empty.
2. Enqueue a burst of 4: slots 6, 7, 0, 1. prod becomes 4294967294 + 4, which wraps to 2. entries = (2 - 4294967294) mod 2^32 = 4; free = 3.
3. Dequeue a burst of 3 (pkt1, pkt2, pkt3). cons becomes 1. entries = 2 - 1 = 1; free = 7 + 1 - 2 = 6. No counter was ever reset.

Packet buffers come from a **mempool**, whose free list is itself a ring. Hitting that shared ring for every buffer would mean a compare-and-swap per packet, so each core keeps a small private **cache** (a stack of free pointers) and only moves buffers to or from the shared ring in bulk.

The cost is idle buffers parked in caches, which you must size for. l2fwd sizes its pool as ports x (RX descriptors + TX descriptors + burst + lcores x cache size), with a floor of 8192: per port, every descriptor in both rings can hold a buffer, one burst is in the application's hands, and each core's cache can park a full cache of buffers. With 2 ports, 1024 RX and TX descriptors, a burst of 32, one lcore and a 256-entry cache that is 2 x (1024 + 1024 + 32 + 1 x 256) = 2 x 2336 = 4672, below the floor, so max(4672, 8192) = 8192 buffers.

SPDK pushes the same idea up the whole stack ([message passing and concurrency](https://spdk.io/doc/concurrency.html)). Shared data is owned by one thread; other threads send it a message, a function pointer plus a context pointer, through a lockless ring, and the owner runs it. Lightweight `spdk_thread`s and `spdk_poller`s (functions called repeatedly by a thread) replace blocking calls.

> **key:** Scaling rule for bypass stacks: **one queue, one owner**. Hardware queues give each core a private path to the device, mempool caches give it private buffers, and rings or messages are the only places cores meet, always in bursts.

**Quiz:** To balance load, a developer lets two threads submit I/O to the same SPDK NVMe queue pair. What happens?
A. SPDK detects it and adds a lock automatically
B. It works, but throughput halves
C. The second thread's submissions are rejected with an error
D. Undefined behavior: queue pairs have no locks or atomics, and SPDK does not enforce single-thread use

*Answer:* D. Undefined behavior: queue pairs have no locks or atomics, and SPDK does not enforce single-thread use. SPDK's NVMe docs state that violating the one-thread-per-queue-pair rule is undefined behavior and is not checked, because checking would itself need a lock. Give each thread its own queue pair instead.

**Quiz:** An rte_ring of size 16 has prod_tail = 3 and cons_head = 4294967295. How many entries does it hold?
A. It is corrupted: prod is behind cons
B. 4
C. 4294967292
D. 12

*Answer:* B. 4. (3 - 4294967295) mod 2^32 = 4. The producer counter simply wrapped past 2^32 - 1; unsigned 32-bit subtraction gives the right distance without any special case.

**Quiz:** Why does each lcore get its own mempool cache instead of every core taking buffers straight from the pool's shared ring?
A. To avoid a compare-and-swap on a shared, contended structure for every buffer; the cache refills in bulk
B. Because the shared ring can only be used by one core
C. Because caches are stored in the NIC
D. To make buffers physically contiguous

*Answer:* A. To avoid a compare-and-swap on a shared, contended structure for every buffer; the cache refills in bulk. Every access to the shared ring is an atomic operation on a cache line that all cores fight over. A private cache turns that into a plain array access, touching the shared ring only once per bulk refill or flush.

## Lesson 6: Steering packets to cores: RSS, flow rules and NIC offloads

Lesson 5's rule, one queue per core, only works if the NIC sends every packet of a connection to the same queue. Take a NIC with 4 receive queues polled by 4 lcores. If packet 1 of a TCP connection lands on queue 0 and packet 2 on queue 3, two cores now share that connection's state (a lock) and the packets can be processed out of order.

**Receive side scaling** (RSS) is the NIC feature that prevents this. In the words of the Linux scaling docs, the NIC applies a filter that assigns each packet to one of a small number of flows, typically a hash over the IP addresses and TCP or UDP ports. The low bits of the hash index an **indirection table** (also called the RETA, redirection table) whose entries are queue numbers. Same 4-tuple, same hash, same queue, same core.

The hash is almost always **Toeplitz** (some NICs also offer a simple XOR hash). It takes a secret 40-byte (320-bit) key and an input made of the header fields in packet order: for IPv4 with TCP, the source address, destination address, source port and destination port, 12 bytes. Walk the input bit by bit from the left. Every time a bit is 1, XOR into the result the 32 bits of the key that start at that bit position.

So the hash is a XOR of key windows, one per set input bit. That makes it *linear over GF(2)* (the arithmetic of bits where adding is XOR): the hash of two inputs XORed together is the XOR of their hashes. Linear means cheap in hardware, but also predictable, which is why the key matters.

**Animation: Hashing one TCP flow with Microsoft's verification key**
1. Flow: 66.9.149.187 port 2794 to 161.142.100.80 port 1766, the first IPv4 test vector of Microsoft's RSS verification page, with its published 40-byte key (6d 5a 56 da ...).
2. Bit 0 is 0: nothing happens. Bit 1 is 1: XOR in key bits 1 to 32, the window 0xdab4adb4.
3. Bits 2 to 5 are 0. Bit 6 is 1: XOR in the window starting at bit 6, 0x5695b689. After the first byte the result is 0x8c211b3d.
4. After all 96 input bits the hash is 0x51ccc178, exactly the value Microsoft publishes for this tuple. A short script reproduces all five IPv4 with TCP test vectors.
5. The low 7 bits pick one of 128 RETA entries: 0x51ccc178 & 127 = 120. With the table filled round robin over 4 queues (entry i holds i mod 4), entry 120 says queue 0.

$$
h = \bigoplus_{i\,:\,\text{bit}_i(\text{input}) = 1} K[i \,..\, i+31], \qquad \text{queue} = \text{RETA}[\,h \bmod 128\,]
$$
*K[i..i+31] is the 32-bit window of the key starting at bit i. A 12-byte input uses key bits 0 to 126, so a 40-byte key also covers the 36-byte IPv6 with TCP input.*

**Predict:** The server's reply travels the other way: source 161.142.100.80 port 1766, destination 66.9.149.187 port 2794. Same key, same 128-entry table. Which queue does it land on?

*Answer:* Its hash is 0xfde799b2, low 7 bits 50, so RETA entry 50: **queue 2**, not queue 0. Swapping source and destination changes which input bits are set, and the windows they select are different. For a server that only receives one direction this does not matter. For a box that sees both directions of a connection, such as a NAT, firewall or intrusion detector, the request and the reply now arrive on different cores.

Fixes for both-direction boxes are called **symmetric RSS**. DPDK lists two hash functions for it: `RTE_ETH_HASH_FUNCTION_SYMMETRIC_TOEPLITZ` replaces source and destination with their XOR, and `..._SYMMETRIC_TOEPLITZ_SORT` sorts addresses and ports before hashing. The Linux docs warn that XOR-ing fields reduces input entropy and could be exploited. A third trick needs no special function: a key whose 16-bit pattern repeats. With the key 6d 5a repeated 20 times, the same script gets 0x9fcc9fcc for both directions of the flow above (table entry 76, queue 0 both ways).

The key also matters for balance. The Linux docs note that for a random key, the lowest bits of a header field fail to spread flows over all queues with probability 1/2, so drivers should use the kernel's `netdev_rss_key_fill()`. And the table should be at least 4 times larger than the queue count; 4x gives about 16% imbalance.

**Animation: RSS spreads flows, not packets: four queues, one elephant**
1. 1000 random client flows to port 443, hashed with the Microsoft key into a 128-entry table over 4 queues: 249, 263, 255 and 233 flows, close to 25% each. Computed with the same script.
2. Simplified load model: one of queue 0's flows turns into an elephant sending as many packets as the other 999 together. Queue 0 now carries 62.4% of all packets.
3. Adding queues cannot help: one flow always hashes to one queue, so one core is the ceiling for that flow. Only splitting the flow itself (or a pipeline stage after receive) spreads its work.

RSS is a hash, so you cannot choose where a given flow lands. For exact steering DPDK has **rte_flow**, a generic API for NIC flow rules. A rule is attributes (ingress or egress, group, priority), a **pattern** that matches header fields layer by layer (ETH, then IPV4, then TCP, each with a spec and a mask), and a list of **actions**: `QUEUE` (send to one queue), `RSS` (hash over a chosen set of queues), `DROP`, and `MARK` (attach a 32-bit value the PMD returns in the mbuf), among many others. Call `rte_flow_validate()` first: the PMD says whether this NIC can do the rule in hardware.

In *isolated mode* a port delivers only traffic that matches rules. The bifurcated drivers of lesson 11 use the same idea: rules decide which flows go to the DPDK queues and which stay with the kernel's interface. In testpmd the equivalent of the code below is `flow create 0 ingress pattern eth / ipv4 / tcp dst is 443 / end actions queue index 3 / mark id 7 / end`.

```
#include <stddef.h>
#include <rte_flow.h>

/* Send TCP packets for port 443 to RX queue 3 and tag them with mark 7. */
struct rte_flow *steer_https(uint16_t port, struct rte_flow_error *err)
{
    struct rte_flow_attr attr = { .ingress = 1 };

    struct rte_flow_item_tcp tcp_spec = { .hdr.dst_port = RTE_BE16(443) };
    struct rte_flow_item_tcp tcp_mask = { .hdr.dst_port = RTE_BE16(0xffff) };
    struct rte_flow_item pattern[] = {
        { .type = RTE_FLOW_ITEM_TYPE_ETH },             /* any Ethernet */
        { .type = RTE_FLOW_ITEM_TYPE_IPV4 },            /* any IPv4 */
        { .type = RTE_FLOW_ITEM_TYPE_TCP, .spec = &tcp_spec, .mask = &tcp_mask },
        { .type = RTE_FLOW_ITEM_TYPE_END },
    };

    struct rte_flow_action_queue queue = { .index = 3 };
    struct rte_flow_action_mark mark = { .id = 7 };      /* lands in mbuf hash.fdir.hi */
    struct rte_flow_action actions[] = {
        { .type = RTE_FLOW_ACTION_TYPE_QUEUE, .conf = &queue },
        { .type = RTE_FLOW_ACTION_TYPE_MARK,  .conf = &mark },
        { .type = RTE_FLOW_ACTION_TYPE_END },
    };

    if (rte_flow_validate(port, &attr, pattern, actions, err) != 0)
        return NULL;                                     /* NIC cannot do it */
    return rte_flow_create(port, &attr, pattern, actions, err);
}
```
*Pattern and action layout follow DPDK's flow_filtering example. Field names checked against DPDK's rte_flow.h and rte_tcp.h.*

A bound port also gives up the offloads the kernel driver used to switch on for you. In DPDK every offload is **off unless the application requests it**, per port or per queue, in `rte_eth_dev_configure()` and the queue setup calls, and only if `rte_eth_dev_info_get()` lists it as supported.

- **RX checksums**: with `RTE_ETH_RX_OFFLOAD_CHECKSUM` the NIC verifies IP, TCP and UDP checksums and the PMD reports the result in the mbuf's `ol_flags`, for example `RTE_MBUF_F_RX_IP_CKSUM_GOOD` or `_BAD`. The RSS hash can be delivered too (`RTE_MBUF_F_RX_RSS_HASH`).
- **TX checksums**: set `RTE_MBUF_F_TX_IPV4 | RTE_MBUF_F_TX_IP_CKSUM | RTE_MBUF_F_TX_TCP_CKSUM`, fill `l2_len` and `l3_len`, zero the IP checksum and put the pseudo-header sum in the TCP checksum field.
- **TSO** (TCP segmentation offload, see the zero-copy-io course): add `RTE_MBUF_F_TX_TCP_SEG`, `l4_len` and `tso_segsz`, and the NIC cuts one large send into MSS-sized segments.

**Animation: A 9000-byte jumbo frame as a chain of mbufs**
1. DPDK's default mbuf has 2048 bytes of data room (RTE_MBUF_DEFAULT_DATAROOM). A 9000-byte frame needs ceil(9000 / 2048) = 5 buffers.
2. The buffers are linked through each mbuf's next pointer. Only the first one holds the packet metadata: pkt_len = 9000, nb_segs = 5, the port and the offload flags.
3. Receiving chains needs RTE_ETH_RX_OFFLOAD_SCATTER and sending them RTE_ETH_TX_OFFLOAD_MULTI_SEGS. Code that only reads the first segment sees 2048 of 9000 bytes.

> **warn:** Misconception: the NIC still does what Linux used to make it do. After binding, nothing is enabled until you ask. Forget the TX checksum flags and packets leave with whatever checksum bytes the buffer held; ixy, which never chains buffers, stops with an error on a multi-segment frame. Its receive code even marks the spot: *this would be the place to implement RX offloading*.

> **key:** RSS hashes each flow to a queue: balanced across many flows, fixed for any one flow, and not symmetric by default. Use rte_flow when a flow must go to a specific queue, and request every offload explicitly.

**Quiz:** A DPDK NAT keeps per-connection state on the core that polls each queue. Requests are translated fine, but many replies arrive on a core that has no state for them. Why?
A. The NIC drops RSS for reply packets
B. Toeplitz is not symmetric: the reply's swapped addresses and ports hash to a different table entry and usually a different queue
C. The reply packets are larger, so they use a different queue
D. rte_ring reorders the replies between cores

*Answer:* B. Toeplitz is not symmetric: the reply's swapped addresses and ports hash to a different table entry and usually a different queue. Swapping source and destination selects different key windows, so the hash differs (0x51ccc178 versus 0xfde799b2 in the example). Fix it with a symmetric hash function or key, with rte_flow rules, or by handing packets to the owning core.

**Quiz:** One customer's single bulk-transfer TCP connection saturates one core of your 16-queue DPDK appliance while the other cores idle. What helps?
A. More RX queues, so RSS spreads the connection wider
B. A different RSS key
C. Larger rings on that queue
D. Nothing at the RSS level: one flow maps to one queue, so either the per-packet work on that core gets cheaper or the flow's work is split after receive

*Answer:* D. Nothing at the RSS level: one flow maps to one queue, so either the per-packet work on that core gets cheaper or the flow's work is split after receive. RSS keeps a flow on one queue by design, to keep its packets in order and its state on one core. More queues or keys move the flow but never split it. A pipeline stage after receive (lesson 5) can spread the processing.

## Lesson 7: No kernel, no TCP: user-space network stacks and dataplane designs

Bind a port to vfio-pci, start l2fwd, and from another machine run `ping` to an IP address you meant to give that port. Nothing answers. The ping's first step is an ARP request ("who has this IP address?"), and ARP, IP, ICMP, TCP and the socket API are all parts of the kernel stack that the port has left. The PMD hands your program raw Ethernet frames and nothing else.

That is why most DPDK programs work at layer 2 or 3, where no connection state is needed: switches, routers, firewalls, L4 load balancers, packet generators. Anything that must terminate TCP connections itself has four options, each represented by a well-known system below. The claims quoted are each paper's own headline results, on its own hardware, so they are not comparable with each other.

**1. A TCP stack as a library in the application.** *mTCP* (Jeong et al., [NSDI 2014](https://www.usenix.org/conference/nsdi14/technical-sessions/presentation/jeong)) starts from the observation that even state-of-the-art kernel designs spent 70% to 80% of CPU cycles handling short TCP connections. It runs one TCP thread per application thread on the same core, keeps all flow state per core with RSS providing flow-to-core affinity, batches packet I/O and turns several system calls into one shared-memory reference. On 8 cores it reports up to 25x Linux's rate for small message transactions. Its API stays close to sockets: `accept()` becomes `mtcp_accept()`, plus an epoll-like event interface.

[F-Stack](https://github.com/F-Stack/f-stack), from Tencent Cloud, takes the porting route instead: it runs FreeBSD's TCP/IP stack in user space on top of DPDK and offers an epoll and kqueue style API, with Nginx and Redis already ported to it.

**2. A dataplane operating system.** *IX* (Belay et al., [OSDI 2014](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/belay)) keeps protection, which a library stack gives up: it uses hardware virtualization to separate the kernel's management and scheduling (the control plane) from network processing (the dataplane), dedicates hardware threads and queues to each dataplane, runs bounded batches of packets to completion and avoids cross-core synchronization. It reports up to 3.6x the throughput of a widely deployed key-value store, with tail latency cut by more than 2x. *Arrakis* (Peter et al., [OSDI 2014](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/peter)) gives applications direct access to virtualized I/O devices (hardware such as lesson 2's SR-IOV functions), while the kernel provides protection without mediating every operation, and reports 2x to 5x lower latency and 9x throughput for a persistent NoSQL store.

**3. A purpose-built transport.** *eRPC* (Kalia et al., [NSDI 2019](https://www.usenix.org/conference/nsdi19/presentation/kalia)) skips TCP: it is a general-purpose RPC library over plain datagrams, with its own handling of packet loss and congestion, that runs on DPDK among other transports. It reports up to 10 million small RPCs per second on one core, 75 Gbit/s for large messages, and 5.5 us Raft replication on lossy Ethernet, its argument being that datacenter RPCs need not give up generality to be fast. (RDMA: the rdma course.)

**4. Networking as a separate user-space service.** Google's *Snap* ([SOSP 2019](https://research.google/pubs/snap-a-microkernel-approach-to-host-networking/)) is microkernel-inspired: host networking runs as an ordinary user-space process with exclusive access to the NIC resources it is granted, applications reach it over shared-memory queues, and it can be upgraded without moving applications off the machine. It reports over 3x the Gbit/s per core of a kernel stack for RPC workloads, and was deployed to over half of Google's fleet.

**Animation: Where the TCP stack runs in each design**
1. Linux: the application calls sockets; stack and driver run in the kernel behind system calls and interrupts.
2. mTCP or F-Stack: stack and PMD are libraries in the process, one stack instance per core. The API looks like sockets, but each call is a function call or a shared-memory update.
3. IX: the dataplane runs the stack in a protected domain that the application cannot corrupt, with a native zero-copy API; the Linux kernel stays the control plane.
4. eRPC: no TCP at all. The RPC library sends datagrams through a PMD and handles loss and congestion itself.
5. Snap: the stack is a separate user-space service process. Applications reach it through shared memory, and the service can be upgraded while they keep running.

The price of these designs is usually the **API break**. POSIX sockets copy data into and out of kernel buffers, block, and let any thread use any socket. The fast stacks want the opposite: buffers owned by the stack and lent to the application (zero copy), callbacks or event loops that run each batch to completion, and connections that never leave the core that owns them. mTCP keeps a socket-like API to ease porting, IX exposes a native zero-copy one, eRPC replaces sockets with RPCs. Each step away from POSIX is faster and costs more application rewriting, which is why these stacks show up in appliances and specialised services more than in general software.

Not every bypass breaks the API. [OpenOnload](https://github.com/Xilinx-CNS/onload) is a user-level TCP and UDP stack for unmodified socket programs: a shared library intercepts the network system calls and runs the protocol, and you prefix the command with `onload` (on non-Solarflare NICs it runs over AF_XDP). NVIDIA's [VMA](https://github.com/Mellanox/libvma) does the same via `LD_PRELOAD=libvma.so`. Unlike mTCP, neither needs code changes. [VPP](https://fd.io/technology/) (FD.io) is a user-space switch and router framework: it pushes a whole vector of packets through one node of a packet-processing graph before the next node, so one packet warms the instruction cache for the rest, and it [uses DPDK](https://s3-docs.fd.io/vpp/25.10/aboutvpp/networkstack.html) for NIC support rather than replacing it. [netmap](https://github.com/luigirizzo/netmap) keeps drivers in the kernel and maps rings and buffers into the process, which moves several packets per system call; like AF_XDP (lesson 8) it skips the stack without unbinding the driver, and gives no TCP.

**Connection affinity** is what makes per-core stacks work. A connection's state (sequence numbers, windows, timers) lives in exactly one core's memory, so every packet of that connection must arrive on that core's queue. For connections the server accepts, RSS does it (lesson 6). For connections a core *opens*, the reply's hash must also map back to that core, which ordinary Toeplitz does not promise: use a symmetric hash or key, an rte_flow rule, or pick the local port so that the reply hashes to your own queue (any Toeplitz implementation, like lesson 6's, can check a candidate port).

> **key:** Bypass removes the kernel's TCP/IP stack along with its overhead. Packet-level appliances never needed it. Everything else must bring a stack (mTCP, F-Stack), a dataplane OS (IX, Arrakis), a different transport (eRPC) or a networking service (Snap), and keep each connection on one core.

> **warn:** Misconception: a user-space TCP stack is just the kernel's stack moved, so applications work unchanged. Even with a socket-like API, calls get new names, per-core listen sockets and event loops replace blocking threads, and kernel tools (ss, tcpdump, iptables) no longer see the connections.

**Quiz:** Match each service to the most sensible approach: (a) a trading gateway with a fixed, simple UDP protocol where every microsecond counts, (b) an L4 load balancer forwarding 30 Mpps, (c) a general web service with many libraries and TLS.
A. (a) custom datagram code on a PMD or OpenOnload's ef_vi, (b) an L2/L3 DPDK data plane with no TCP stack, (c) the kernel stack, perhaps with io_uring
B. (a) kernel stack, (b) F-Stack, (c) IX
C. (a) F-Stack, (b) the kernel stack with bigger buffers, (c) mTCP
D. All three should use the kernel stack; bypass never pays off

*Answer:* A. (a) custom datagram code on a PMD or OpenOnload's ef_vi, (b) an L2/L3 DPDK data plane with no TCP stack, (c) the kernel stack, perhaps with io_uring. A fixed datagram protocol needs no TCP, so custom code on a PMD gives the lowest latency. A load balancer rewrites and forwards packets without terminating connections, so it needs no stack at all. A general web service depends on POSIX, TLS libraries and kernel tooling, and its per-request work dwarfs the kernel's per-packet cost.

**Quiz:** In an mTCP-style design, core 2 opens an outgoing connection to a database. The database's replies keep arriving on core 5. What is the underlying problem?
A. mTCP does not support outgoing connections
B. The NIC hashes the reply's 4-tuple to core 5's queue; per-core stacks need the reply steered back to the core that holds the connection's state
C. The database must also run mTCP
D. The RX ring of core 2 is full

*Answer:* B. The NIC hashes the reply's 4-tuple to core 5's queue; per-core stacks need the reply steered back to the core that holds the connection's state. The connection's state lives on core 2, but RSS chose core 5's queue for the reply's tuple. Without symmetric hashing, a flow rule or a deliberately chosen local port, core 5 must forward every reply to core 2, adding the cross-core traffic per-core designs exist to avoid.

## Lesson 8: XDP and AF_XDP: a fast path that keeps the kernel driver

A DNS server is hit by a flood of UDP packets to one port. You want to drop them at millions of packets per second, but the machine must keep its normal network stack, SSH, tcpdump and the DNS service itself. Full bypass would take the port away from Linux. **XDP** (eXpress Data Path) takes the opposite route: it lets you run your own code *inside* the kernel's NIC driver, on each received frame, before the kernel has spent anything on it.

The code is an **eBPF** program: a small program compiled to a kernel bytecode, checked by the kernel's verifier before loading which is designed so it cannot crash or corrupt the running kernel, and compiled just in time to machine code (the ebpf-bpftrace course covers eBPF itself). According to the XDP paper (Høiland-Jørgensen et al., CoNEXT 2018), the hook runs at the earliest point after a packet arrives from the hardware, before the kernel allocates its per-packet `sk_buff` or parses anything.

The program reads the packet through a context `struct xdp_md` (pointers to the frame's start and end, plus the receive interface and queue), may rewrite it, and returns a verdict:

- `XDP_DROP`: free the frame right there.
- `XDP_PASS`: continue into the normal stack, as if XDP were not there.
- `XDP_TX`: send the frame back out of the interface it came in on.
- `XDP_REDIRECT`: send it to a target chosen through a map: another NIC (including the virtual NICs of VMs), another CPU, or an **AF_XDP socket** in user space.

Below is a complete drop filter, about 20 lines of logic. Every pointer is checked against `data_end` before use, because the verifier rejects any program that might read past the frame.

```
#include <linux/bpf.h>
#include <linux/if_ether.h>
#include <linux/ip.h>
#include <linux/udp.h>
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_endian.h>

#define BLOCKED_PORT 9999              /* the UDP port under attack */

SEC("xdp")
int drop_udp_flood(struct xdp_md *ctx)
{
    void *data     = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;

    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > data_end)  /* the verifier insists on this */
        return XDP_PASS;
    if (eth->h_proto != bpf_htons(ETH_P_IP))
        return XDP_PASS;

    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > data_end || ip->protocol != IPPROTO_UDP)
        return XDP_PASS;

    struct udphdr *udp = (void *)ip + ip->ihl * 4;
    if ((void *)(udp + 1) > data_end)
        return XDP_PASS;

    if (udp->dest == bpf_htons(BLOCKED_PORT))
        return XDP_DROP;               /* gone before any sk_buff exists */
    return XDP_PASS;                   /* everything else: normal stack */
}

char LICENSE[] SEC("license") = "GPL";
```
*Compiled for the BPF target with clang -O2 -target bpf against headers that copy enum xdp_action and struct xdp_md from the kernel's UAPI bpf.h. The output object holds 28 eBPF instructions.*

To attach it, iproute2 loads the object file: `ip link set dev eth0 xdp obj xdp_drop.o sec xdp`. If the driver has native XDP support the program runs in the driver (`xdpdrv` forces this and fails otherwise). If not, the kernel falls back to **generic XDP** (`xdpgeneric`), a slower driver-independent mode that runs after the sk_buff already exists, useful for testing but not for speed. A few NICs can even run the program on the card (`xdpoffload`). `ip link set dev eth0 xdp off` removes it.

**Animation: Where XDP sits in the receive path, and its four verdicts**
1. Every frame from the NIC's receive queue runs the XDP program first, inside the kernel driver, before any sk_buff is allocated.
2. XDP_DROP: the flood packet is freed immediately. This is what makes XDP a strong DDoS filter: the expensive part of the stack never runs.
3. XDP_PASS: legitimate traffic continues into the normal stack and reaches its socket. SSH, tcpdump and firewalls keep working.
4. XDP_TX bounces a rewritten frame out of the same NIC (a load balancer or reflector). XDP_REDIRECT sends it elsewhere, for example to an AF_XDP socket.

**AF_XDP** is how XDP hands frames to a user-space program, and it is built from the same parts as a PMD. The application allocates a **UMEM**, a memory area divided into equal-sized frames, and registers it with the kernel. Frames are named by their offset in the UMEM. Four rings, all single-producer single-consumer and mapped into the process, pass ownership of frames:

- **FILL** (app to kernel): empty frames the kernel may receive into.
- **RX** (kernel to app): descriptors (offset, length) of received frames.
- **TX** (app to kernel): descriptors of frames to send.
- **COMPLETION** (kernel to app): frames the kernel has finished sending, free for reuse.

The socket is bound to one device and **one queue id**. The XDP program redirects frames into it through a map of type `XSKMAP`, and without a program and a socket in that map, nothing reaches user space.

**Animation: One frame's round trip through AF_XDP's four rings**
1. An 8 KiB UMEM in 2 KiB frames, named by offset. The app produces the offsets of 3 frames onto FILL: producer 3, consumer 0, entries = 3 - 0 = 3.
2. A frame arrives. The driver takes offset 0 from FILL, the packet lands in frame 0 (by DMA in zero-copy mode, by a copy otherwise) and descriptor (0, 60 bytes) appears on RX.
3. The app consumes the RX descriptor, swaps the MAC addresses in place, and produces the same descriptor on TX. RX and TX share the UMEM, so nothing is copied.
4. The kernel sends the frame and produces offset 0 on COMPLETION. Completion returns ownership of the frame; it does not by itself prove the packet left successfully.
5. The app consumes the completion and puts offset 0 back on FILL. The frame went around FILL, RX, TX and COMPLETION without a copy or a kernel allocation.

$$
\text{entries} = \text{producer} - \text{consumer}, \qquad \text{free} = \text{RING\_SIZE} - (\text{producer} - \text{consumer})
$$
*The ring math in the kernel's AF_XDP docs: free-running 32-bit indexes, slot = index & (RING_SIZE - 1), sizes a power of two. The same unsigned-wraparound idea as rte_ring in lesson 5.*

Two settings decide how close AF_XDP gets to a PMD. **Copy versus zero-copy**: on bind the kernel first tries zero-copy, where the NIC DMAs straight into UMEM frames, which needs explicit driver support. Otherwise it falls back to copy mode and copies each packet into the UMEM; the bind flags `XDP_ZEROCOPY` and `XDP_COPY` force one mode or fail. Without native XDP in the driver at all, AF_XDP runs on generic XDP over sk_buffs, the slowest fallback.

**need_wakeup**: with the `XDP_USE_NEED_WAKEUP` bind flag, the kernel sets a flag on the FILL and TX rings only when it must be woken by a system call. The app then calls `poll()` or `sendto()` only when the flag is set (`if (xsk_ring_prod__needs_wakeup(&tx)) sendto(...)`), so a busy app makes almost no system calls. The kernel docs recommend always enabling it. For scale: the XDP paper, written as the first zero-copy driver support was being merged, reported early results of upwards of 20 Mpps to user space on one core.

DPDK can drive AF_XDP too. Its **AF_XDP PMD** is a virtual device on top of a normal Linux interface: `--vdev net_af_xdp,iface=ens786f1,start_queue=0,queue_count=2` opens sockets on queues 0 and 1, and the application uses the ordinary `rte_eth_rx_burst` API. The port stays a Linux interface the whole time. Traffic only reaches the sockets' queues if you steer it there, for example with a flow rule, or by cutting the NIC to exactly the queues the sockets use: `ethtool -L ens786f1 combined 2` for this two-queue example, or `combined 1` for the default single socket on queue 0, as DPDK's guide shows.

**Animation: Single-core drop rate (XDP paper, CoNEXT 2018)**
1. Packets dropped per second on one core of a 3.6 GHz Xeon E5-1650 v4 with a 100 Gbit/s ConnectX-5. Linux drops in iptables after connection tracking (conntrack) or in the raw table before it. XDP's 24 Mpps is five times raw mode; DPDK reaches 43.5.
2. Nanoseconds per packet: 555.6 and 208.3 (derived from their packet rates), 41.6 for XDP and 22.9 for DPDK (the paper's figures). The 18.7 ns gap is 67 cycles at 3.6 GHz; 10 driver function calls per packet account for 13 ns of it.

**Predict:** The same paper measured forwarding latency at a trickle of 100 packets per second and at 1 Mpps. Which do you expect to have lower average latency at 100 pps, XDP or DPDK?

*Answer:* **DPDK, by far: 2 us against 82 us.** XDP runs when the driver handles an interrupt, and at low rates that interrupt processing dominates its latency, while DPDK's PMD is already spinning on the ring. At 1 Mpps the gap shrinks to 7 us versus 3 us. In exchange, the paper shows XDP's CPU use rising with load, while DPDK sits at 100% even with no traffic.

> **key:** XDP keeps the kernel driver in charge and runs a verified program before the stack: drop, bounce, pass or redirect. AF_XDP adds a UMEM and four single-producer rings to deliver chosen frames to user space. In the XDP paper's tests XDP was slower than DPDK per core, but the NIC remains a Linux interface with all its tools.

**Quiz:** An AF_XDP receiver works for a while, then stops receiving although traffic keeps arriving. Its loop reads RX descriptors and processes them, but never touches the FILL ring. What is wrong?
A. The XSKMAP entry expired
B. Frames are never returned on FILL, so the kernel runs out of empty frames to receive into; no frames on FILL means nothing can appear on RX
C. The socket switched itself from zero-copy to copy mode
D. The NIC's RSS key changed

*Answer:* B. Frames are never returned on FILL, so the kernel runs out of empty frames to receive into; no frames on FILL means nothing can appear on RX. FILL is how user space gives the kernel empty frames. The kernel docs say that if no frames have been passed via FILL, no descriptors will appear on RX. Recycle each frame to FILL after processing (or after its TX completion).

**Quiz:** You bind an AF_XDP socket without any mode flag, on a NIC whose driver has native XDP but no zero-copy support. What happens?
A. The socket silently runs in generic XDP over sk_buffs
B. Packets bypass the XDP program and go straight to the socket
C. bind fails with an error
D. The kernel tries zero-copy, cannot use it, and falls back to copy mode: it works, with one copy per packet into the UMEM

*Answer:* D. The kernel tries zero-copy, cannot use it, and falls back to copy mode: it works, with one copy per packet into the UMEM. Without flags the kernel tries zero-copy and falls back to copy mode. Only the XDP_ZEROCOPY flag would make bind fail. Generic XDP (XDP_SKB) is used when the driver has no native XDP at all, or when it is chosen explicitly.

## Lesson 9: Worked example: how SPDK reaches 10 million IOPS on one thread

Recall from NVMe internals: the host writes 64 byte commands into a **submission queue** (SQ) in memory, rings a **doorbell** register to say how far it has written, and the drive writes 16 byte results into a **completion queue** (CQ), flipping a *phase bit* in each new entry so the host can tell new from old.

SPDK's NVMe driver is a C library that maps the drive's BAR into the process and follows the NVMe specification itself. It spawns no threads. `spdk_nvme_ns_cmd_read()` builds a command in the SQ and returns at once; the app later calls `spdk_nvme_qpair_process_completions()`, which scans the CQ for flipped phase bits and runs your callback for each finished command.

**Animation: Three reads on one queue pair with batched doorbells**
1. With SPDK's deferred-doorbell queue-pair option on, the app submits 3 reads. Each call only writes a 64 byte command into the SQ in memory. Nothing has crossed PCIe yet.
2. One MMIO write to the SQ tail doorbell tells the drive about all 3 commands. MMIO writes are posted: the core does not wait for an answer.
3. The drive fetches the commands by DMA, DMAs the data straight into the app's pinned buffers (zero copy), and writes 3 completion entries with the new phase bit.
4. The app's poll reads CQ memory, sees 3 flipped phase bits, and runs 3 callbacks. No interrupt was involved.
5. One MMIO write of the CQ head doorbell releases all 3 entries. Total: 2 doorbell writes for 3 I/Os instead of 6.

Why count doorbells? SPDK's authors explain that MMIO writes queue up inside the CPU before going out over PCIe, and if that queue overflows the core stalls. A driver that rings a doorbell for every submission and every completion would be **capped below about 4 million I/O per second on most platforms**.

SPDK attacks both sides. Completion: like most NVMe drivers, it rings the CQ head doorbell once per poll call, not once per entry. Submission: an optional queue-pair setting defers the SQ doorbell until the next poll call, so every command submitted since the last poll shares one doorbell.

$$
\text{MMIO writes per I/O} = \frac{1}{B} + \frac{1}{C}
$$
*B = commands submitted per SQ doorbell, C = completions reaped per CQ doorbell. Simplified: SPDK can delay the CQ doorbell even longer, until the drive is about to run out of CQ slots.*

**Animation: Doorbell writes per I/O, and what batching bought SPDK**
1. From the formula: 2 MMIO writes per I/O with no batching, 1.125 and 1.031 with submit batching only, and 0.056 when each poll also reaps about 40 completions (SPDK saw 30 to 50 per poll under load).
2. Per million I/Os that is 2,000,000 versus 56,250 doorbell writes, a 35.6x reduction. Measured on SPDK's test system: 2.89M IOPS without deferred submit doorbells versus 10.39M with them.

Now the budget. The test CPU (a Xeon Platinum 8280L) ran at 4.0 GHz turbo, so 10 million I/Os per second leaves **400 cycles per I/O**. Waiting on main memory even a few times per I/O would blow that, so the rest of the work is cache discipline:

- The driver touches about 5 cache lines per I/O. With 21 SSDs at queue depth 128 that is 128 x 5 x 21 = 13,440 lines, or 840 KiB of hot data.
- Structures are rearranged (checked with the `pahole` tool, which prints a struct's field offsets and the padding holes between fields) so hot-path fields share cache lines and error-path fields move elsewhere, and submission-path and completion-path fields are kept on separate lines.
- Link-time optimization (the compiler optimizing across source files at link time, for example inlining a function from another file) was on; the CPU used one thread on one core.

**Predict:** The benchmark kept 21 SSDs at queue depth 128 busy and completed 10.39 million I/Os per second. Using Little's law (in-flight = rate x time), what was the average time each I/O spent outstanding?

*Answer:* In flight: 21 x 128 = 2,688 I/Os. Time = 2,688 / 10.39 x 10^6 per s = **259 us** (derived from these numbers; SPDK's post does not report it). One core spends only about 100 ns of CPU per I/O; the rest of each I/O's life is the drives working. That is the point: the CPU cost per I/O, not device latency, was the bottleneck being removed.

> **tip:** You rarely need many queue pairs per drive. SPDK's docs note that the full performance of a device is almost always reachable with one queue pair: 4 queue pairs at depth 32 behave like 1 at depth 128. Add queue pairs to add threads, not to add speed.

> **warn:** Measure with the right tool. SPDK reports up to 2.6 times more IOPS per core using its own `perf` example tool than using fio (the Flexible I/O Tester, the standard Linux storage benchmark) with the SPDK plugin for 4 KiB random reads, because fio's flexibility costs cycles. A slow benchmark harness can hide a fast driver.

**Quiz:** With SPDK's deferred-doorbell option on, a thread calls spdk_nvme_ns_cmd_read 16 times and then calls spdk_nvme_qpair_process_completions once. How many SQ tail doorbell writes did those 16 submissions need?
A. 16
B. 8
C. 1
D. 0, NVMe needs no doorbell

*Answer:* C. 1. With the option set, submission only builds commands in the SQ ring; the doorbell is rung inside the poll call, once for everything submitted since the last poll.

**Quiz:** Why does SPDK complete I/O by polling instead of waiting for interrupts?
A. NVMe drives cannot generate interrupts
B. With an I/O finishing every microsecond or less, taking an interrupt (stop, switch stacks, pollute the cache) costs more than a poll, even one delivered to user space
C. Polling uses less power
D. Interrupts are only available to the kernel's io_uring

*Answer:* B. With an I/O finishing every microsecond or less, taking an interrupt (stop, switch stacks, pollute the cache) costs more than a poll, even one delivered to user space. SPDK's docs give both reasons: an interrupt delivered to user space (VFIO signals it through an eventfd) is an extra wake-up per I/O, and interrupt handling adds jitter and forced context switches. When completions arrive constantly, checking CQ memory is cheaper.

## Lesson 10: SPDK above the driver: bdevs, NVMe-oF and io_uring as a rival

Lesson 9 drove an NVMe drive with nothing but queue pairs and callbacks. A real storage service needs more: four drives to split into volumes for many tenants, encryption at rest, and clients on other machines that want ordinary block devices. Without the kernel there is no block layer, no device mapper and no filesystem to provide that. SPDK rebuilds the layers it needs in user space, in the same polled, shared-nothing style.

The base is the **event framework**: one thread per core, called a **reactor**, each with a lock-free queue of incoming *events* (a function pointer plus arguments) that other cores can post to, and a set of **pollers**, functions called on every loop iteration that check hardware instead of waiting for interrupts. It is the message-passing design of lesson 5 turned into an application skeleton.

On top sits the **bdev** (block device) layer, which SPDK describes as the equivalent of the kernel's block layer. Every module presents the same API (read, write, unmap and so on), with request queueing, timeouts, resets and multiple lockless queues for sending I/O:

- **NVMe bdevs** for local PCIe drives through SPDK's own driver, or for remote namespaces reached over NVMe over Fabrics (NVMe-oF, the NVMe command set carried over a network such as TCP or RDMA);
- **malloc** (a RAM disk carved from SPDK's hugepages) and **null** bdevs for testing;
- **AIO** bdevs, which reach a kernel block device or file through Linux AIO with O_DIRECT;
- Ceph RBD, virtio and others.

Virtual bdevs stack on top of other bdevs: logical volumes (lvol), GPT partitions, a **crypto** bdev that encrypts everything written through it, a **delay** bdev that injects latency for testing. Everything is configured at run time with JSON-RPC calls, usually through `scripts/rpc.py`.

**Animation: Building a disaggregated storage target out of bdevs**
1. bdev_nvme_attach_controller binds SPDK's NVMe driver to the drive and creates one bdev per namespace, NVMe1n1.
2. An lvol store on top of NVMe1n1 manages space, and each logical volume in it, like lvs/lvol1, is itself a new bdev.
3. The NVMe-oF target exports the lvol as namespace 1 of subsystem cnode1 and listens on TCP port 4420. Only bdevs are visible to it, so any stack of bdevs can be exported.
4. A remote Linux host connects with its own kernel NVMe-oF driver and sees an ordinary /dev/nvme device. Each I/O crosses the network, then the target's reactors and bdevs, then the SSD.

```
# Needs an NVMe drive bound for SPDK, hugepages and root.
# RPC names and arguments from SPDK's bdev and NVMe-oF target guides.
build/bin/nvmf_tgt &                                   # reactors start

# 1. a bdev on the local drive (namespace 1 becomes bdev NVMe1n1)
scripts/rpc.py bdev_nvme_attach_controller -b NVMe1 -t PCIe -a 0000:01:00.0

# 2. carve it: an lvol store, then logical volume lvol1 (size 25, as in
#    SPDK's own example)
scripts/rpc.py bdev_lvol_create_lvstore NVMe1n1 lvs
scripts/rpc.py bdev_lvol_create lvol1 25 -l lvs

# 3. export it over NVMe/TCP
scripts/rpc.py nvmf_create_transport -t TCP
scripts/rpc.py nvmf_create_subsystem nqn.2016-06.io.spdk:cnode1 -a -s SPDK00000000000001
scripts/rpc.py nvmf_subsystem_add_ns nqn.2016-06.io.spdk:cnode1 lvs/lvol1
scripts/rpc.py nvmf_subsystem_add_listener nqn.2016-06.io.spdk:cnode1 -t tcp -a 192.168.100.8 -s 4420

# on a client running Linux's own NVMe-oF host driver:
nvme connect -t tcp -n nqn.2016-06.io.spdk:cnode1 -a 192.168.100.8 -s 4420
```
*SPDK names each lvol bdev by the alias lvs_name/lvol_name, hence lvs/lvol1. An NVMe-oF subsystem is the exported unit, named by an NQN (NVMe Qualified Name). Swapping -t tcp for -t rdma (with an RDMA NIC) gives an NVMe over RDMA target.*

Lvols are built on **blobstore**, SPDK's minimal storage layer for applications that would otherwise sit on a filesystem. It is a persistent, power-fail-safe block allocator, deliberately not POSIX: no files or directories, only *blobs*, each an ordered list of *clusters* (typically 1 MiB, made of 256 pages of 4 KiB) plus key-value metadata. Blobs are read and written asynchronously in whole pages, without caching. SPDK names databases and key-value stores such as RocksDB, and storage appliances, as the intended users.

The **NVMe over Fabrics target** (`nvmf_tgt`) is a user-space application that presents bdevs over RDMA or TCP (TCP runs on any NIC but costs more CPU per I/O; RDMA needs NICs that support it), and it is tested for interoperability with the Linux kernel's own NVMe-oF host and target. For virtual machines there is the **vhost target**: it exposes bdevs to QEMU guests, and because it polls for the guest's submissions it can tell the VM to skip notifications, avoiding a VM exit on every I/O. (The RDMA transport is the rdma course.)

Is all this still worth it now that the kernel has io_uring, with shared rings, batching and polling? Didona et al. ([SYSTOR 2022](https://atlarge-research.com/pdfs/2022-systor-apis.pdf)) compared SPDK, libaio and three io_uring modes doing 4 KiB random reads with fio, on two 10-core 2.2 GHz Xeon E5-2630 CPUs with 20 Intel P3600 drives rated at 320 KIOPS each. Their io_uring modes: **iou** (submit with a system call, wait with interrupts), **iou+p** (polled completions) and **iou+k** (a kernel thread polls the submission queue, so no system calls at all).

Their findings: SPDK was fastest in every configuration and was the only one that saturated the drive with one core; iou+k came within about 10 to 20% of SPDK but needed twice as many cores; and when iou+k's kernel thread had to share its core with the application, it collapsed to 13 KIOPS.

**Animation: One core, one drive, 4 KiB random reads (Didona et al. 2022)**
1. Peak with one core: SPDK 305 KIOPS, close to the drive's 320 KIOPS rating, so SPDK is limited by the drive here. The best io_uring mode reaches 171 and libaio 145, both limited by the CPU.
2. iou+k on one core: its kernel polling thread and fio take turns on the same CPU, and throughput collapses to 13 KIOPS. With a second core it recovers to 260 KIOPS (SPDK: 313).

Worked example: how many cores would 10 million IOPS of 4 KiB reads take? Divide by each per-core rate, but only where the core, not the drive, was the limit.

- Best io_uring mode, 171 KIOPS per core: 10^7 / 171,000 = 58.5, so **59 cores**.
- libaio, 145 KIOPS: 69.0, so **69 cores**.
- SPDK, 305 KIOPS: at most **33 cores**, but this is only an upper bound, because the drive capped SPDK, not the core.
- SPDK's own one-thread benchmark (lesson 9): 10.39 million IOPS, so **1 core**, on a 4.0 GHz Xeon with SPDK's perf tool instead of fio.

The last two lines differ by more than 30x, and the gap is mostly setup: a core clocked 1.8 times higher (4.0 against 2.2 GHz), many fast drives, and a harness up to 2.6 times cheaper than fio (lesson 9). Compare per-core rates only from CPU-bound runs on comparable machines and tools.

Didona et al. also scaled to 20 drives. There SPDK beat the second-best API by up to 50% in throughput, and iou+k stayed within 90% of SPDK only while it had twice as many cores (20 against 10). Their conclusion sets the decision rule: SPDK for the last bit of per-core efficiency, if you can give up Linux file support and write your application around SPDK's polling API; io_uring with polling when you need a filesystem or cannot dedicate cores.

The kernel keeps closing in. Its I/O Passthru path sends NVMe commands through io_uring to a character device, skipping the block layer; Joshi et al. ([FAST 2024](https://www.usenix.org/conference/fast24/presentation/joshi)) report 16% to 40% more IOPS than the io_uring block path. Its mechanics belong to the io-uring course.

> **key:** SPDK above the driver is a user-space storage stack: reactors and pollers on dedicated cores, stackable bdevs instead of the block layer, blobstore instead of a filesystem, and NVMe-oF or vhost targets to serve other machines and VMs. io_uring with polling now gets within reach, but needs more cores for the same work.

**Quiz:** A team needs 4 KiB random reads at high IOPS for a database that stores its data in ext4 files, on a shared server where they cannot dedicate cores. Which API fits best?
A. SPDK's NVMe driver, binding the drive to vfio-pci
B. io_uring with polled completions (iou+p), which keeps the filesystem and needs no extra polling cores
C. io_uring with SQPOLL and no spare core for its kernel thread
D. SPDK blobstore under ext4

*Answer:* B. io_uring with polled completions (iou+p), which keeps the filesystem and needs no extra polling cores. Binding the drive to SPDK removes ext4 entirely, and blobstore is not a filesystem ext4 can sit on. SQPOLL without its own core collapsed to 13 KIOPS in Didona et al. Polled io_uring keeps the files (opened with O_DIRECT, with NVMe poll queues enabled) and matches SPDK at low to medium queue depth, polling on the application's own thread only while I/O is outstanding.

**Quiz:** A colleague says: SPDK did 305 KIOPS on one core in the SYSTOR study, so 10 million IOPS needs 33 cores. What is wrong with that estimate?
A. Nothing; per-core rates always scale linearly
B. It ignores that NVMe-oF adds a copy
C. 305 KIOPS was limited by the drive (rated 320 KIOPS), not the core, so 33 is only an upper bound; SPDK's own CPU-bound test reached 10.39 million IOPS on one faster core
D. SPDK cannot use more than one core

*Answer:* C. 305 KIOPS was limited by the drive (rated 320 KIOPS), not the core, so 33 is only an upper bound; SPDK's own CPU-bound test reached 10.39 million IOPS on one faster core. A per-core rate measures CPU cost only if the CPU was the bottleneck. With one drive per core the drive saturated first. Lesson 9's benchmark kept 21 drives busy from one 4.0 GHz thread to measure the CPU side.

## Lesson 11: The price of bypass, and when to choose something else

Bypass is not free. The bill comes in four parts:

1. **Burned cores.** A poll loop shows 100% CPU even with no traffic. DPDK's power library can back off after a run of empty polls (pause), sleep until the RX descriptor's memory changes (monitor, on CPUs with the WAITPKG instructions, Intel's user-level waits that let a core doze until a watched address is written), or scale core frequency with load. Some PMDs also support interrupt mode, but this is per-driver.
2. **No kernel services.** A bound port has no kernel TCP/IP stack (lesson 7), and tools like ethtool (which configures and reports NIC settings) and tcpdump (which captures packets) cannot see it; DPDK ships its own replacements, such as dpdk-dumpcap for capture and dpdk-telemetry.py for statistics. An SPDK drive has no kernel filesystem; SPDK supplies its own user-space block layers.
3. **Safety depends on the IOMMU** (lesson 2, and the security notes below).
4. **Tuning traps.** Dedicated cores, hugepage reservations, NUMA-local memory (each CPU socket of a non-uniform memory access server has its own memory and PCIe slots, and the other socket's memory costs extra to reach), and buffer counts all become your job.

**Predict:** A common tuning tip says to raise RX and TX rings to 4096 or 8192 descriptors for more throughput. What did ixy measure when its forwarder was overloaded at 29 Mpps?

*Answer:* No throughput gain above 64 descriptors, and **latency that grows linearly with ring size**: median 8.3 us with 64-entry rings, 50.9 us with 512 and 424.7 us with 4096. A full ring is just a queue: every packet waits behind every buffered packet. Under a non-overloaded 15 Mpps load the ring size barely mattered (5.2 to 5.4 us).

**Animation: Median forwarding latency by ring size (ixy)**
1. At 15 Mpps the forwarder keeps up, rings stay nearly empty, and ring size makes almost no difference.
2. At 29 Mpps the forwarder is overloaded and packets are dropped. Rings fill up, and latency scales with how much they hold.

> **warn:** Two folk beliefs ixy tested and found weak: bigger rings do not add throughput (they add latency), and huge pages inside the driver itself changed throughput by only 1 to 3% at realistic ring sizes (5.5% at the largest). That test ran without the IOMMU. With the IOMMU on, ixy lost 62% of throughput on 4 KiB pages (the IOMMU's small TLB thrashes) and nothing on 2 MiB pages, so hugepages still matter a lot.

There are middle grounds that keep the kernel in charge of the device:

- **Bifurcated driver** (for example NVIDIA ConnectX): the kernel driver keeps controlling the NIC while the DPDK PMD runs the data path, and NIC flow rules decide which traffic goes to DPDK and which to the kernel. ethtool and normal interfaces keep working ([flow bifurcation](https://doc.dpdk.org/guides/howto/flow_bifurcation.html)).
- **AF_XDP** (lesson 8): an XDP program in the kernel driver redirects chosen frames into a user-space UMEM through shared rings, and the NIC stays a Linux interface.
- **io_uring** for storage and sockets: shared rings and batching, with the kernel's filesystems and stack intact (lesson 10 compares it with SPDK).

The cheapest middle ground changes no driver at all: **kernel busy polling**. NAPI is the Linux stack's event mechanism: normally the NIC raises an interrupt and the kernel schedules a NAPI poll of that queue, but a process may also poll the queue itself before the interrupt fires. Set `SO_BUSY_POLL` on a socket (or the `net.core.busy_poll` and `net.core.busy_read` sysctls) and a blocking receive or `epoll_wait` spins on the device queue for up to that many microseconds.

For epoll, all sockets in one epoll set must share a NAPI ID, which `SO_INCOMING_NAPI_ID` reports, so each worker thread should get connections from one queue. The `EPIOCSPARAMS` ioctl sets the poll time, a budget and `prefer_busy_poll` per epoll set. Packets still pass through the kernel stack and arrive on ordinary sockets; only the wait changes.

Two further steps move busy polling closer to a PMD. `SO_PREFER_BUSY_POLL` (or `prefer_busy_poll` in epoll) is a pledge that the application will keep polling, so the driver keeps the device's interrupts masked; the kernel revokes the pledge if no busy poll arrives within `gro_flush_timeout`. *Threaded NAPI* moves the kernel's own queue polling from softirq context (deferred interrupt work) into a kernel thread (`napi/<interface>-<id>`) that you can pin to a CPU.

Like a PMD, all of this spends CPU to cut latency, and the kernel docs are candid that production uses of NAPI busy polling are not well known. Unlike a PMD, the kernel keeps the device, the stack, the firewall and every tool. Where cores, queues and buffers sit relative to the NIC's socket matters for every option here; the numa course covers that placement.

**Animation: Who keeps the device: a spectrum of options**
1. Left to right: more raw packet rate, less kernel. The kernel stack gives every tool and protocol; full bypass gives the most packets per cycle and nothing else.
2. Need line rate on minimum-size packets with dedicated cores and your own protocol code? Full bypass.
3. Need SSH and monitoring on the same port as a fast data plane? A bifurcated driver splits traffic in NIC hardware.
4. Moderate rates, normal TCP, shared machine? Stay in the kernel; io_uring already batches system calls away.
5. Need lower latency but must keep sockets and kernel tools on a shared machine? Kernel busy polling spins on the queue while the stack stays intact.

Bypass also moves a security boundary. On the kernel path, packets can be filtered by the kernel's firewall and every socket call is checked against the calling process's permissions; Didona et al. likewise note that SPDK cannot use kernel storage services such as access control, QoS, scheduling and quotas. Once a device is bound, none of that is on the data path: whoever controls the bypass process controls the port or the drive, and every filter or tenant check must live inside that process.

What still protects the rest of the machine is the IOMMU. Through VFIO the device can reach only the I/O virtual addresses the process mapped, so a bug or an exploit in the data plane can corrupt its own buffers but not the kernel or other processes. That is why DPDK's guide calls VFIO's no-IOMMU mode inherently unsafe.

> **warn:** Defences for a bypass deployment: keep the IOMMU on and use vfio-pci, never UIO or no-IOMMU mode in production; run the data plane without root where VFIO allows it, by giving its user the VFIO device files, the hugepage directory and a higher locked-memory limit (ixy and DPDK both document this); give each tenant or service its own VF rather than the whole PF; and choose a bifurcated driver, AF_XDP or busy polling when the kernel's filtering must stay in the loop.

> **key:** Bypass trades generality for cycles. It wins when per-operation overhead is the bottleneck and you can dedicate cores and devices; it loses when you need the kernel's protocols, tools, filesystems, isolation or power savings.

**Quiz:** A firewall appliance must filter 40 Mpps of mostly small packets, but operators also need SSH and normal monitoring on the same 100 Gbit/s port. Which design fits best?
A. Kernel stack with larger socket buffers
B. Full vfio-pci bypass and a hand-written SSH server inside the DPDK app
C. Interrupt-mode DPDK with 8192-entry rings
D. A bifurcated driver (or flow bifurcation) so the data plane runs in DPDK and control traffic stays with the kernel

*Answer:* D. A bifurcated driver (or flow bifurcation) so the data plane runs in DPDK and control traffic stays with the kernel. Flow bifurcation lets NIC hardware steer data-plane flows to the PMD and the rest to Linux, keeping kernel tools. Full bypass would remove the kernel's view of the port; huge rings only add latency.

**Quiz:** A key-value service handles 50,000 requests per second per machine, shares cores with other services, and runs on laptops for development. Should it adopt DPDK?
A. Probably not: per-request kernel overhead is a tiny part of its budget, and bypass would burn dedicated cores, need root-level device setup and lose kernel tooling
B. Yes, bypass always lowers latency
C. Yes, but only with UIO to avoid needing an IOMMU
D. Yes, because hugepages alone will double its throughput

*Answer:* A. Probably not: per-request kernel overhead is a tiny part of its budget, and bypass would burn dedicated cores, need root-level device setup and lose kernel tooling. At 50k requests per second each request has about 20 us of one core, so saving a microsecond of kernel path is noise. Bypass pays off near line rate, not for ordinary services.

**Quiz:** An epoll-based server on a shared machine needs lower receive latency, and the NIC must stay a normal Linux interface. What is the main difference between enabling kernel busy polling and switching to a DPDK PMD?
A. Busy polling disables interrupts permanently, a PMD does not
B. Only the PMD spins on the receive queue; busy polling still sleeps until an interrupt
C. Both spin on the device queue to cut wake-up latency, but with busy polling the kernel driver, stack and sockets stay in place, while a PMD replaces all of them
D. Busy polling needs hugepages and vfio-pci

*Answer:* C. Both spin on the device queue to cut wake-up latency, but with busy polling the kernel driver, stack and sockets stay in place, while a PMD replaces all of them. SO_BUSY_POLL or epoll busy polling makes the waiting call poll the NIC queue through NAPI, so it trades CPU for latency like a PMD. The packets still go through the kernel stack to ordinary sockets, so tools and the firewall keep working. Interrupts are masked only with prefer_busy_poll, and only while polling continues.

## Sources

- [DPDK Programmer's Guide: Overview](https://doc.dpdk.org/guides/prog_guide/overview.html)
- [DPDK Getting Started Guide: Linux Drivers (VFIO, UIO, bifurcated)](https://doc.dpdk.org/guides/linux_gsg/linux_drivers.html)
- [DPDK Programmer's Guide: Poll Mode Driver](https://doc.dpdk.org/guides/prog_guide/ethdev/ethdev.html)
- [DPDK Programmer's Guide: Ring Library](https://doc.dpdk.org/guides/prog_guide/ring_lib.html)
- [DPDK Programmer's Guide: Memory Pool Library](https://doc.dpdk.org/guides/prog_guide/mempool_lib.html)
- [DPDK Programmer's Guide: Power Management](https://doc.dpdk.org/guides/prog_guide/power_man.html)
- [SPDK: User Space Drivers](https://spdk.io/doc/userspace.html)
- [SPDK: Direct Memory Access (DMA) From User Space](https://spdk.io/doc/memory.html)
- [SPDK: NVMe Driver](https://spdk.io/doc/nvme.html)
- [Walker and Harris, 10.39M Storage I/O Per Second From One Thread (SPDK blog, 2019)](https://spdk.io/news/2019/05/06/nvme/)
- [Emmerich et al., User Space Network Drivers (ixy, ANCS 2019)](https://arxiv.org/abs/1901.10664)
- [Linux kernel docs: VFIO, Virtual Function I/O](https://www.kernel.org/doc/html/latest/driver-api/vfio.html)
- [DPDK Testpmd Application User Guide](https://doc.dpdk.org/guides/testpmd_app_ug/run_app.html)
- [ixy: a user space network driver in 1000 lines of code (source)](https://github.com/emmericp/ixy)
- [DPDK Programmer's Guide: Generic flow API (rte_flow)](https://doc.dpdk.org/guides/prog_guide/ethdev/flow_offload.html)
- [Linux kernel docs: Scaling in the Linux Networking Stack (RSS)](https://www.kernel.org/doc/html/latest/networking/scaling.html)
- [Microsoft: Verifying the RSS hash calculation (Toeplitz test vectors)](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/verifying-the-rss-hash-calculation)
- [Høiland-Jørgensen et al., The eXpress Data Path (CoNEXT 2018, paper repository)](https://github.com/xdp-project/xdp-paper)
- [Linux kernel docs: AF_XDP](https://www.kernel.org/doc/html/latest/networking/af_xdp.html)
- [Linux kernel docs: NAPI (busy polling, threaded NAPI)](https://docs.kernel.org/networking/napi.html)
- [SPDK: Block Device User Guide (bdev)](https://spdk.io/doc/bdev.html)
- [SPDK: NVMe over Fabrics Target](https://spdk.io/doc/nvmf.html)
- [Didona et al., Understanding Modern Storage APIs: libaio, SPDK, and io_uring (SYSTOR 2022)](https://atlarge-research.com/pdfs/2022-systor-apis.pdf)
- [Farshin et al., Reexamining Direct Cache Access to Optimize I/O Intensive Applications for Multi-hundred-gigabit Networks (ATC 2020)](https://www.usenix.org/conference/atc20/presentation/farshin)
