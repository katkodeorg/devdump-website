# NVMe and SSD internals: FTL, garbage collection, write amplification

How an SSD hides erase-before-write NAND behind a block interface: the FTL, GC and write amplification, steady state, flash errors and ECC, ZNS and FDP, NVMe queues, the Linux block path and a lab.

Storage, I/O and distributed · Core · 10 lessons · about 200 minutes · https://devdump.katkode.com/courses/nvme-ssd-internals

Why it matters: Block devices and disk I/O are introduced in OS basics.

Prerequisites: [Operating systems basics: the three easy pieces of OSTEP](https://devdump.katkode.com/courses/study-operating-systems-basics-ostep.md)

## What you will learn

- Explain why NAND flash cannot overwrite a page in place and why a direct-mapped layout is slow and wears blocks out
- Trace a page-mapped log-structured FTL through writes, overwrites and garbage collection, and size its mapping table
- Compute write amplification from victim utilization and spare factor, and explain fresh versus steady-state speed
- Explain how voltage drift, ECC, read retry and refresh make worn or old flash slower
- Choose levers that lower write amplification: spare, TRIM, hot/cold separation, FDP or zoned namespaces
- Describe NVMe queues, doorbells and phase tags, and size queue depth with Little's law
- Trace a read through blk-mq and the NVMe driver: tags, PRPs and SGLs, interrupts versus polling
- Measure a drive with nvme-cli and fio and check the results against Little's law

## Lesson 1: Why flash cannot overwrite a page in place

Recall from OS basics that a disk is a **block device**: the OS reads and writes fixed-size sectors by number, the *logical block address* (LBA). A hard disk can rewrite sector 7 by simply writing over it. An SSD offers exactly the same interface, but the chips inside it cannot do that. This course explains what the drive does instead and why that costs throughput and lifetime. Later lessons cover **NVMe** (non-volatile memory express), the command protocol modern SSDs use to talk to the host over the PCIe bus, then the Linux path from a system call to the drive and a lab for measuring your own drive.

An SSD stores bits in **NAND flash**, named after the NAND logic gate because its cells are wired in series strings, the way the transistors of a NAND gate are. Each cell traps electric charge; a single-level cell (SLC) stores 1 bit, multi-level cell (MLC) 2 bits and triple-level cell (TLC) 3 bits per cell. More bits per cell means cheaper capacity but slower, less durable cells.

Flash is organized in two units of different size:

- A **page** (a few KB, for example 4 KB) is the unit of reading and writing.
- An **erase block** (the textbook *Operating Systems: Three Easy Pieces*, OSTEP for short, gives 128 KB to 2 MB) holds many pages and is the unit of erasing.

The Samsung part studied by Agrawal et al. (a 2008 Microsoft Research paper, *Design Tradeoffs for SSD Performance*, that simulated SSDs built from it) has 4 KB pages, 64 pages per block (256 KB), 2048 blocks per plane and 4 planes per die. A **die** is one piece of silicon inside a flash package (the chip you see on the board), and a **plane** is a section of a die with its own page register, so the planes of a die can work on pages at the same time. Note the clash of words: a flash *block* is not a file system block and a flash *page* is not a virtual memory page.

A flash chip supports only three operations:

1. **Read** a page: tens of microseconds (25 microseconds on the Samsung SLC part).
2. **Program** a page: can only change bits from 1 to 0, and only on a page that was erased. 200 microseconds on that part.
3. **Erase** a whole block: sets every bit in it back to 1. 1.5 milliseconds on that part.

OSTEP's table shows reads, programs and erases all get slower as you pack more bits per cell (TLC programs take roughly 900 to 1350 microseconds, erases about 4.5 milliseconds). Pages inside a block must also be programmed in order, low to high, to limit disturbance of neighboring cells.

Those numbers come from a 2008 part, and modern flash is bigger and slower per operation. Cai et al.'s survey of flash errors (2017) gives pages of 8 to 16 kB and, for MLC, 256 to 1024 pages per block, so one erase block is now 2 to 16 MB instead of 256 KB. Controllers also group same-numbered blocks across many dies and planes into a **superblock** and write them together for parallelism.

This lesson keeps the 2008 Samsung part for its arithmetic only because its timings are published in full. Every argument below gets stronger with modern geometry: bigger blocks mean more live pages to rescue per erase.

**Animation: 2008 SLC part versus modern flash geometry**
1. Pages per erase block: 64 on the 2008 part; 256 to 1024 for MLC in Cai et al.'s survey.
2. Erase block size in KB: 256 KB then, 256 x 8 kB = 2 MB to 1024 x 16 kB = 16 MB now. One erase now wipes up to 64 times more data.
3. Page program time in microseconds: 200 for the SLC part, roughly 900 to 1350 for TLC in OSTEP's table. Packing more bits per cell slows every write.

**Animation: Overwriting one page of a 4-page block**
1. OSTEP's toy block: four 8-bit pages, all programmed (shown in hex: 0x18 is 00011000). We want page 0 to hold 0x03 (00000011).
2. Programming can only turn 1s into 0s. Going from 00011000 to 00000011 needs two bits to become 1, so the page cannot be reprogrammed directly.
3. The only way to get 1s back is to erase the whole block. Every page becomes 0xFF (all ones) and ERASED, including pages 1 to 3 we wanted to keep.
4. Now page 0 can be programmed with 0x03. Its neighbours' old contents are gone unless something copied them away before the erase.

> **key:** Flash is **write once per erase**: a page can be programmed once, and the only reset is erasing an entire block of many pages. Everything clever inside an SSD exists to hide this asymmetry from the block interface above it.

Flash also **wears out**. Each program/erase (P/E) cycle leaves a little trapped charge behind until 0 and 1 can no longer be told apart. OSTEP reports manufacturers rating MLC blocks at about 10,000 P/E cycles and SLC at about 100,000, while noting measurements that found real endurance can be much higher. Either way it is finite, so a block that gets erased much more often than its neighbours dies first.

The obvious design, a **direct-mapped** layer, keeps logical page N at physical page N. To overwrite one 4 KB page it must read the other 63 live pages of the 256 KB block, erase the block, then program all 64 pages back. One host write becomes 64 page programs, and the same physical block is erased every time the host rewrites a hot address.

**Animation: Time for one 4 KB overwrite (Samsung SLC timings)**
1. Direct-mapped: read 63 pages (63 x 25 microseconds), erase the block (1500 microseconds), program 64 pages (64 x 200 microseconds). Total 15,875 microseconds. Simplified: ignores the 100 microseconds per page bus transfer.
2. Writing to an already-erased page elsewhere: one 200 microseconds program, plus one 1500 microseconds erase shared by the 64 pages of a block (23.4 microseconds each). Total 223.4 microseconds, about 71x faster.

**Predict:** Given these costs, what should the drive do when the host overwrites logical page 7?

*Answer:* Never overwrite in place. Write the new data to a fresh, already-erased page somewhere else, remember that logical page 7 now lives there, and mark the old copy as stale. The erase is postponed and shared by many writes. That is the idea of the next lesson: a log-structured flash translation layer.

**Quiz:** A drive uses a direct-mapped layout with 256 KB erase blocks of 4 KB pages. The host overwrites a single 4 KB page. How many page programs does the flash perform?
A. 1, because only one page changed
B. 63, the other live pages
C. 64, the whole block is rewritten after the erase
D. 128, one read and one program per page

*Answer:* C. 64, the whole block is rewritten after the erase. After erasing, every page of the block is blank, so all 64 pages (63 preserved plus the new one) must be programmed. That is 64x more flash writing than the host asked for, and the block takes one more P/E cycle per host write.

**Quiz:** The drive wants page 0 to go from 0x18 (00011000) to 0x03 (00000011) without an erase. Why is that impossible?
A. A program takes longer than an erase
B. Programming can only turn 1 bits into 0 bits, and 0x03 needs two 0 bits to become 1
C. The page must first be copied into DRAM
D. Only the last page of a block can be programmed

*Answer:* B. Programming can only turn 1 bits into 0 bits, and 0x03 needs two 0 bits to become 1. Programming only clears bits (1 to 0). Setting bits back to 1 takes a block erase. In practice FTLs never reprogram a programmed page at all: OSTEP's state diagram treats a second program of the same page as an error.

## Lesson 2: The flash translation layer: a log plus a map

Inside an SSD sit several flash packages, a controller running firmware, and some DRAM or SRAM. The firmware layer that turns block reads and writes into flash reads, programs and erases is the **flash translation layer (FTL)**. Its goals: high performance, low **write amplification** (flash bytes written divided by host bytes written) and even wear across blocks.

**Animation: Where an I/O goes inside an SSD**
1. The host only sees logical block addresses. The controller owns the flash and keeps a table mapping each logical page to a physical page.
2. A read: the controller looks up the LBA in the mapping table, then reads that physical page from whichever package holds it.
3. A write: the controller picks the next erased page in its current write block, programs it, and updates the table. Multiple packages let it work on several writes at once.

Most FTLs are **log structured**: every write is appended to the next free page of the block currently being filled, whatever its logical address, and the mapping table records where each logical page now lives. Overwriting a logical page leaves its old physical copy behind as **garbage** (also called stale or dead). Let us replay OSTEP's example: 3 blocks of 4 pages, and writes to logical addresses 100, 101, 2000, 2001.

**Predict:** In the replay that follows, logical 100 is first written to physical page 0. Later the host overwrites logical 100. Where does the new copy go, and what happens to page 0?

*Answer:* The new copy is appended at the next free page of the block being filled, and the map entry for 100 moves there. Page 0 is not erased or rewritten: it stays behind as garbage until its whole block is cleaned.

**Animation: A page-mapped log-structured FTL, step by step**
1. Pages 0 to 11 form blocks 0, 1 and 2 (4 pages each). All start invalid (i): nothing is erased yet. The map is empty.
2. Write(100, a1). The FTL erases block 0 (E), programs page 0, and records 100 to page 0 in the map.
3. Writes to 101, 2000 and 2001 go to the next free pages 1, 2, 3, in order. Random logical addresses became one sequential physical stream.
4. Overwrite 100 and 101 with c1, c2. The FTL erases block 1 and appends to pages 4 and 5; the map moves. Pages 0 and 1 still hold a1, a2 but nothing points to them: garbage.
5. Garbage collection on block 0: copy its live pages (b1, b2) to the end of the log (pages 6, 7), update the map, then erase block 0. Two extra page writes were spent to free 4 pages.

> **tip:** How does the garbage collector (GC) know page 2 is live? Besides its data, every flash page has a few spare bytes, the out-of-band (OOB) area, which also holds error-correcting codes. The FTL writes the page's logical address there. The collector checks the map: if the map still points at this page, it is live. The same OOB data lets the drive rebuild the map after power loss by scanning, which is slow, so higher-end drives also checkpoint the map.

The mapping table lives in volatile DRAM, and so may recently written data: many drives acknowledge a write once it reaches an on-drive **volatile write cache** and program the flash later. NVMe lets a drive report such a cache (the Volatile Write Cache feature) and gives the host a Flush command and a per-write force unit access (FUA) bit to push data to flash. After a power cut the FTL must also rebuild its map, as the tip above describes. Bjorling et al. describe drives carrying power capacitors so that parity data for partly written blocks can still be saved when power fails; a drive with such power-loss protection may count its write cache as non-volatile, so flushes and FUA writes cost it little, while on drives without it every fsync waits for the flash. What the host must do (fsync, FLUSH and FUA) is taught in the fsync-wal-group-commit course.

The second cost of page mapping is the table itself. One entry per 4 KB page, 4 bytes per entry:

$$
\frac{2^{40}\ \text{B}}{2^{12}\ \text{B/page}} \times 4\ \text{B} = 2^{28} \times 4\ \text{B} = 1\ \text{GiB}
$$
*Mapping table for a 1 tebibyte drive (2 to the 40 bytes) with 4 KB pages (2 to the 12 bytes), OSTEP's example: 2 to the 28 pages, about 268 million, each needing a 4-byte entry, which is 1 gibibyte that must sit in DRAM.*

Three ways around that memory bill, all described in OSTEP:

- **Block mapping**: one entry per 256 KB block, 64x smaller (16 MiB for 1 tebibyte). But a 4 KB write must copy the whole block's other pages, the direct-mapped problem again.
- **Hybrid mapping**: most data is block-mapped, while a few *log blocks* are page-mapped and absorb new writes. Log blocks are later merged back: a cheap *switch merge* if a whole block was rewritten in order, a *partial merge* if some pages must be copied, and an expensive *full merge* gathering pages from many blocks.
- **Page mapping plus caching** (DFTL, short for demand-based FTL): keep the full page map on flash and cache the hot part in RAM. Works well with locality; a miss costs an extra flash read.

Drives without DRAM of their own can also borrow host memory through NVMe's optional Host Memory Buffer feature; the spec leaves how the controller uses it vendor specific, and Linux's nvme driver caps it at 128 MiB per controller by default (`max_host_mem_size_mb`).

**Quiz:** A block-mapped FTL stores logical pages 2000 to 2003 in one 4-page physical block. The host overwrites only 2002. How many pages must be programmed?
A. 1
B. 2
C. 3
D. 4

*Answer:* D. 4. With one pointer per block, the block's pages must stay together in order. The FTL reads 2000, 2001 and 2003, then writes all four (with the new 2002) into a fresh block. With real 64-page blocks that is 64 programs for one host page.

**Quiz:** In the log-structured example, right after logical 100 and 101 are overwritten, why can't the FTL reuse physical pages 0 and 1 immediately?
A. They are still referenced by the map
B. Erasing works on whole blocks, and block 0 still holds live pages 2 and 3
C. They must first be overwritten with zeros before they can be programmed again
D. The FTL must wait for the host to send TRIM

*Answer:* B. Erasing works on whole blocks, and block 0 still holds live pages 2 and 3. Pages 0 and 1 are dead, but the only way to make them writable is erasing block 0, which would destroy b1 and b2. Those live pages must be copied out first: that copy is garbage collection, and it is where write amplification comes from. TRIM (lesson 5) is the host saying which data is deleted; it cannot make a block with live pages erasable.

## Lesson 3: Garbage collection and the write amplification formula

The FTL needs a steady supply of erased blocks. When free blocks run low, the garbage collector (also called the cleaner) picks a **victim** block, copies its still-valid pages to the write frontier (the block the log is currently filling), and erases it. The copies are writes the host never asked for. **Write amplification** $A$ is total flash writes divided by host writes, so $A = 1$ means no extra writes.

Suppose every victim has a fraction $u$ of its $N_p$ pages still valid ($N_p$ is the number of pages per block, 64 on the Samsung part). Cleaning it copies $u N_p$ pages and gains $(1-u) N_p$ free pages, which the host then fills. So for every $(1-u) N_p$ host pages the flash programs $N_p$ pages in total:

$$
A = \frac{N_p}{(1-u)\,N_p} = \frac{1}{1-u}
$$
*Steady state: write amplification depends only on how full the victim blocks are when they are cleaned.*

**Animation: Write amplification versus victim utilization**
1. Empty victims (u = 0) are free to clean: A = 1. A victim with 48 of 64 pages valid (u = 0.75) costs 48 copies to free 16 pages: A = 4.
2. The curve explodes near u = 1. At u = 0.9 the drive writes 10 pages of flash per host page; at 0.95 it writes 20.
3. Everything that lowers u at cleaning time lowers A: spare capacity, smart victim choice, TRIM and grouping data that dies together.

Two classic victim policies:

- **FIFO / LRU cleaning**: clean the oldest-written block. Simple, but it may pick a block that is still mostly valid.
- **Greedy cleaning**: clean the block with the fewest valid pages. Agrawal et al. use a greedy cleaner; Desnoyers notes greedy has been proven optimal for uniform random traffic.

Both are bounded by how much free space exists. If the user can fill the whole drive with live data, garbage only exists in the spare area the user cannot see.

That hidden spare is **over-provisioning**. Desnoyers (*Analytic Modeling of SSD Write Performance*, 2012) defines the **spare factor** $S_f = (T-U)/T$ for $T$ physical and $U$ logical blocks, and writes $\alpha = T/U$ for the ratio of physical to logical space. For uniformly random 4 KB overwrites and FIFO cleaning, Desnoyers derives an exact model: a page survives its trip through the queue with probability $e^{-\alpha/A}$.

Here is where that comes from (count $T$ and $U$ in pages; only their ratio matters). FIFO cleaning treats the flash as a circular queue: a page written now reaches the cleaner after the drive has programmed $T$ more pages, one full lap. Each host write costs $A$ flash programs, so the lap takes $T/A$ host writes. Each random host write hits our page's logical address with probability $1/U$, so the chance it is never overwritten during the lap is $(1-1/U)^{T/A}$, which for large $U$ is $e^{-T/(UA)} = e^{-\alpha/A}$. That survival probability is the victim utilization $u$. Substituting $A = 1/(1-u)$ gives $u = e^{-\alpha(1-u)}$: $u$ sits both outside and inside an exponential, so ordinary algebra cannot isolate it. The Lambert W function, defined as the inverse of $x e^x$, exists for exactly this kind of equation, and solving with it gives

$$
A = \frac{\alpha}{\alpha + W\!\left(-\alpha e^{-\alpha}\right)}, \qquad \alpha = \frac{1}{1-S_f}
$$
*W is the Lambert W function (inverse of x e^x). Equivalently u solves u = exp(-alpha (1-u)) and A = 1/(1-u). And alpha = 1/(1-S_f), because U/T = 1 - S_f.*

**Predict:** A drive has 7% spare (S_f = 0.07) and the host overwrites random 4 KB pages across its whole capacity forever. Roughly what write amplification do you expect?

*Answer:* About **7.3** with FIFO cleaning (the formula gives 7.318, matching Desnoyers' simulation) and about **6.6** with greedy cleaning (Desnoyers' Table 2: 6.623; our own 64-page simulation got 6.65). Victims are still about 86% valid when cleaned, because random overwrites spread garbage thinly over every block. Seven percent spare does not mean seven percent overhead.

**Animation: Uniform random writes: write amplification versus spare**
1. FIFO cleaning, from the closed-form model: 10.17, 5.18, 2.69, 1.99. Doubling spare from 5% to 10% halves the extra writing.
2. Greedy cleaning, our simulation (64-page blocks, 192,000 logical pages): 8.91, 4.84, 2.60, 1.94. Better than FIFO, most of all at low spare. Simplified: ignores wear leveling and erase time.

**Animation: One greedy cleaning step**
1. Four sealed blocks of 4 pages hold 3, 1, 4 and 2 live pages.
2. Greedy picks the block with the fewest live pages: block 1.
3. One live page must be copied out before the erase, which frees 3 pages for new host data.
4. Over this cycle the flash programs 4 pages for 3 host pages: A = 4/3, about 1.33. A cleaner that picked block 2 (4 live) would free nothing at all.

Access pattern matters as much as spare. A large **sequential** write fills whole blocks with data that is later overwritten or deleted together, so victims come back almost empty and $A$ stays near 1. In Agrawal et al.'s simulated SSD with cleaning enabled, sequential writes ran at 24,457 IO/s (327 microseconds) and random writes at 18,480 IO/s (433 microseconds), and random-write cost grows with how little locality the workload has.

> **warn:** A drive does not know which LBAs your file system considers free. Unless told (lesson 5), every LBA ever written counts as live. Agrawal et al. put it bluntly: unlike a log-structured file system (one that, like an FTL, appends every write to a log and cleans it, but knows which files were deleted), the disk here is always full, so cleaning pressure is maximal all the time.

**Quiz:** A greedy cleaner finds that the best victim has 60 of its 64 pages valid. What is the write amplification of this cleaning cycle?
A. About 1.07
B. 4
C. 16
D. 60

*Answer:* C. 16. It copies 60 pages to free 4. The flash writes 64 pages (60 copies plus 4 host pages) for 4 host pages: 64/4 = 16. This is what happens on a nearly full drive under random writes.

**Quiz:** Two drives have identical flash. Drive X exposes 960 GB from 1024 GB of flash, drive Y exposes 1000 GB. Under sustained random overwrites, which is true?
A. Same write amplification, since the flash is identical
B. Y has lower write amplification because it has more capacity to spread writes
C. X has higher amplification because GC runs more often
D. X has lower write amplification because more spare means emptier victims

*Answer:* D. X has lower write amplification because more spare means emptier victims. X has S_f = 64/1024, about 6.3%; Y has 24/1024, about 2.3%. Less spare means victims are fuller when cleaned, and A = 1/(1-u) rises steeply as u approaches 1.

## Lesson 4: Why SSD speed changes: fresh drives, SLC caches and GC stalls

Benchmark a brand-new SSD with random 4 KB writes for one minute and it looks superb. Run the same test for an hour and it may deliver a fraction of that. Nothing broke. The last lesson's write amplification is a **steady-state** number: it assumes every block already holds a mix of live and dead pages. A new drive has nothing to clean yet.

The Storage Networking Industry Association (SNIA) Performance Test Specification (PTS) names the phases. A drive taken **fresh out of the box** (FOB) shows a brief period of elevated performance, then a **transition zone**, then **steady state**, which represents its normal working life. The PTS only accepts numbers measured in steady state.

The PTS makes this precise. Before testing it **purges** the drive (returns it to as-if-never-used), then runs **workload-independent preconditioning**: 128 KiB sequential writes covering twice the user capacity. Then it repeats the test workload in rounds of 1-minute measurements until steady state, at most 25 rounds. Steady state means that over a 5-round measurement window the tracked value's range (max minus min) is within 20% of its average, and the best-fit line's rise across the window is within 10% of the average.

**Predict:** A purged drive with 7% spare receives uniformly random 4 KB overwrites. When the host has written exactly one user capacity, is the drive in steady state?

*Answer:* No. Random writes hit some addresses twice and others not at all: after writing $k$ capacities, a fraction $e^{-k}$ of logical pages has still never been written, about 37% after one pass. Never-written pages are not live, so they act like extra spare. In our simulation (64-page blocks, greedy cleaning) $A$ is still 1.00 after one capacity, 2.34 after two, 5.31 after four and 6.63 after eight, against 6.65 in steady state. That slow approach is why the PTS fills the drive sequentially twice before measuring.

$$
\text{never written after } k \text{ capacities} = \left(1-\tfrac{1}{U}\right)^{kU} \approx e^{-k}
$$
*Each of the kU random writes misses a given logical page with probability 1 - 1/U. For k = 1 that is about 0.37, for k = 4 about 0.018.*

**Animation: Write throughput as the drive leaves its fresh state**
1. Purged drive, random 4 KB writes, 7% spare, greedy cleaning (our simulation). Bars are throughput relative to fresh, taken as 1/A, after writing 0.5 to 8 user capacities. It sinks for many capacities.
2. Same drive after the PTS-style preconditioning (two sequential fills): every logical page is live, so random writes reach steady state within half a capacity, about 15% of fresh throughput. Simplified: assumes throughput is set by flash programs alone.

A second, sharper effect lives in TLC and QLC drives. Programming three or four bits per cell is slow, so vendors write incoming data first into part of the flash run as SLC, one bit per cell, which programs quickly. This **SLC cache** is drained into TLC in the background. Advantech describes two kinds: a **static** cache, a fixed region, and a **dynamic** cache, carved from free space, whose size shrinks as the drive fills. When a long write overflows the cache, data goes straight to TLC and speed drops. PCWorld and bit-tech report a Crucial BX200 falling from 400 MB/s to 80 MB/s, with a 12 GB cache on the 960 GB model, 6 GB on the 480 GB and 3 GB on the 240 GB.

$$
t = \frac{12\,000\ \text{MB}}{400\ \text{MB/s}} + \frac{188\,000\ \text{MB}}{80\ \text{MB/s}} = 30 + 2350 = 2380\ \text{s}
$$
*A 200 GB copy to the 960 GB BX200, assuming the PCWorld rates and an empty 12 GB cache: average 200,000 / 2380 = 84 MB/s, not 400. The first 6% of the copy takes 1.3% of the time.*

**Animation: A long copy into an SLC-cached drive**
1. The 960 GB BX200 model with a 12 GB cache: 400 MB/s until 12 GB, then 80 MB/s. The average over a 200 GB copy sinks toward 84 MB/s.
2. The 240 GB model has only 3 GB of cache, so the cliff comes almost immediately. A dynamic cache also shrinks as the drive fills, moving the cliff left.

**Quiz:** You copy 20 GB to an empty 240 GB BX200 (3 GB cache, 400 MB/s into the cache, 80 MB/s after). About how long does it take?
A. 50 seconds, at 400 MB/s throughout
B. About 220 seconds
C. 250 seconds, at 80 MB/s throughout
D. About 7.5 seconds

*Answer:* B. About 220 seconds. 3,000 MB at 400 MB/s is 7.5 s; the other 17,000 MB at 80 MB/s is 212.5 s; total 220 s, an average near 91 MB/s. The cache only helps the first 15% of this copy.

Garbage collection also hurts **read latency**. A flash die does one operation at a time, so a read that lands on a die busy erasing waits. On the 2008 part an erase takes 1.5 milliseconds and a cell read 25 microseconds, a factor of 60; OSTEP's TLC erase is about 4.5 milliseconds. Wu and He (FAST 2012) found in simulation that program and erase operations raise average read latency about 2x. Their fix, now called **program/erase suspend**, pauses the long operation between the small voltage steps it is built from, serves the read, then resumes: read latency fell 75.4% for MLC (71.6% for SLC) versus first-in-first-out scheduling, for under 4% extra write latency.

**Animation: A read arriving at a die that is erasing**
1. Without suspend: GC erases a block from 0 to 1500 microseconds. A host read arrives at 100 and waits; its cell read runs 1500 to 1525 and transfer to 1625. Latency 1525 microseconds for a 125 microsecond job.
2. With erase suspend: the erase pauses at 100, the read runs 100 to 125 and transfers 125 to 225, and the erase resumes, ending at 1525. Read latency 125 microseconds. Simplified: suspend and resume themselves cost a little time.

Field data shows how common such stalls are. Hao et al. (*The Tail at Store*, FAST 2016) studied 4,069 SSDs in NetApp storage systems, about 7 million drive hours, comparing each drive's hourly latency with its peers in the same RAID group. An SSD was at least 2x slower than its peers in 0.58% of drive hours, 29% of SSDs had at least one such slowdown, and RAID groups had at least one slow SSD 2.2% of the time. More than 95% of slowdown periods could not be explained by uneven I/O size or rate, pointing at drive internals; the authors cite garbage collection as a well-known culprit.

> **warn:** A short benchmark on a new or idle drive measures the fresh state and the SLC cache, not the drive you will live with. Precondition first (fill it, then run the workload until results stop drifting) and report which state you measured.

> **key:** What the host controls: keep free space and TRIM on (the next lesson), so victims stay emptier and dynamic caches stay large; avoid long sustained random writes near full capacity; give the drive idle time to clean and drain its cache.

**Quiz:** A latency-sensitive service sees rare 2 ms read spikes on an SSD whose reads normally take about 100 microseconds, mostly while a batch job writes heavily. Which explanation fits best?
A. The PCIe link renegotiates its speed during writes
B. The page cache evicts the service's pages
C. The SSD's dies are busy with programs and erases from writes and GC, and reads queue behind them
D. The NVMe completion queue overflows

*Answer:* C. The SSD's dies are busy with programs and erases from writes and GC, and reads queue behind them. Heavy writes mean more programs and more cleaning, and each die serves one operation at a time. A millisecond-scale erase in front of a read produces exactly this shape. Program/erase suspend, write throttling or moving the batch job elsewhere helps.

## Lesson 5: Wear leveling, TRIM, hot and cold data, endurance

Log structuring already spreads writes: each new write lands in a freshly erased block, wherever it is. But a block full of **cold data** (written once, never overwritten) is never chosen by the cleaner, so it stops aging while the hot blocks absorb all the erases. **Wear leveling** fixes this by periodically moving cold data out of rarely erased blocks so those blocks rejoin the rotation. The moves are extra writes: wear leveling trades a little write amplification for even wear. Agrawal et al. measured the effect with IOzone, a standard file system benchmark tool.

**Animation: Agrawal et al.: wear after an IOzone run**
1. Standard deviation of remaining block lifetime (in cycles, lifetime cut to 50 for the experiment). Mean lifetime was about 43 to 44 in all three; only migrating cold data tightened the spread (13.47 to 5.71).
2. Blocks that exceeded the erase limit: 223 with plain greedy, 153 with rate limiting of worn blocks, 0 with cold-data migration. The migrations added a 4.7% latency overhead.

**TRIM** is the host telling the drive which logical blocks it no longer needs. The FTL can drop their mappings and treat their pages as garbage, so they are never copied during cleaning. In NVMe this is the Dataset Management command with the deallocate attribute; on Linux, `fstrim` discards all unused blocks of a mounted file system, and its man page says once a week is sufficient for most systems (the `discard` mount option trims continuously instead).

**Predict:** A drive has 7% spare. The file system keeps only half of the logical space in use and trims the rest, and overwrites are uniformly random over the live half. What happens to write amplification under the FIFO model?

*Answer:* The trimmed half acts as extra spare. Live data is 0.5 x 0.93 = 46.5% of the flash, so the effective spare factor is 0.535 and the model gives A of about **1.20**, versus **7.32** when all LBAs are live. Agrawal et al. make the same point: a half-full disk has twice the cleaning efficiency of a full one, and every disk is full unless it is told otherwise.

Real workloads are skewed: in some Microsoft Research traces Desnoyers examined, half the writes hit 1% or less of the address space. Mixing hot pages (rewritten often) and cold pages in the same blocks is wasteful: when a block is cleaned, its cold pages are still valid and get copied again and again. **Hot/cold separation** writes the two kinds into different blocks, so hot blocks die almost completely and cold blocks rarely need cleaning. Desnoyers shows that for the paper's hot/cold traffic model, separation removes the loss caused by non-uniform traffic.

**Animation: Skewed writes with 10% spare and greedy cleaning**
1. Our simulation (64-page blocks): uniform random writes give A = 4.84. With 80% of writes to 20% of pages and hot and cold pages mixed in one write stream, greedy gives 5.16 (Desnoyers' model: 5.17). Skew made it worse.
2. Separate write frontiers for hot and cold pages with plain greedy cleaning give 4.85, back to the uniform value: each pool acts like its own uniform FTL with the same spare fraction. Separation removes the loss but gains nothing yet.
3. The gain comes from giving the hot pool a larger share of the spare. Desnoyers' example, 90% of writes to 5% of pages: uniform 4.82, mixed greedy 6.24, separation with the optimal split of free space 1.86.

How should the free space be split? Desnoyers writes the total as $A = r\,A(\alpha_h) + (1-r)\,A(\alpha_c)$, where $r$ is the share of writes going to hot data and $\alpha_h$, $\alpha_c$ are the physical-to-logical ratios each pool gets from its share of the free space, and picks the split that minimizes it. Because most writes are hot, lowering the hot pool's amplification pays more than the cold pool loses. In Desnoyers' example the hot blocks end up cleaned with about 14 of 64 pages valid, the cold ones with 55 valid: the hot pool gets far more spare than its share of the data.

The drive cannot always guess which data dies together, but the host often knows (a log file, a compaction output, a cache). NVMe 2.x adds **Flexible Data Placement (FDP)**: the host tags each write with a placement identifier that steers it, through a reclaim unit handle, into a *reclaim unit*, a region the controller can erase without disturbing others. The spec states the goal directly: let the host reduce write amplification by aligning data to the media. Its FDP Statistics log reports host bytes written and media bytes written, whose ratio is exactly the measured write amplification. Lesson 7 compares FDP with zoned namespaces.

Endurance is where write amplification turns into money. If every block survives $E$ P/E cycles and the drive has capacity $C$, the flash as a whole can absorb about $C \times E$ bytes of programming before it wears out, since each erase lets every page be programmed once more. Every host byte costs $A$ bytes of flash programming, so the host gets only $1/A$ of that budget, roughly as below. A rated cycle count is not a cliff, though: lesson 6 explains why worn cells produce more raw bit errors and what the drive does about it.

$$
\text{lifetime host writes} \approx \frac{C \times E}{A}
$$
*Simplified: ignores spare area, uneven wear and the fact that real endurance differs from the rating. Spec sheets state endurance as terabytes written (TBW) or drive writes per day (DWPD) over the warranty, with the vendor's assumed workload, and so its A, folded in: 1 DWPD for five years on a 1 TB drive is about 1.8 PB.*

**Animation: Lifetime host writes for a 1 TB drive**
1. With OSTEP's 10,000-cycle MLC rating, a 1 TB drive could absorb 10 petabytes of host writes at A = 1 but only 2.5 petabytes at A = 4.
2. Lower-endurance cells shrink everything proportionally. At 3,000 cycles and A = 4, the same drive is rated for 0.75 petabytes.

You can watch this on a real drive. The NVMe SMART / Health log (SMART stands for Self-Monitoring, Analysis and Reporting Technology, a drive health report older than NVMe) reports **Data Units Written** in thousands of 512-byte units (a value of 2,000,000 means about 2,000,000 x 1000 x 512 bytes = 1.024 TB written by the host) and **Percentage Used**, a vendor estimate of life consumed that is allowed to exceed 100. Data Units Written counts host writes only; the extra writes from garbage collection are not included.

> **key:** Lifetime and throughput both scale with 1/A. The levers to lower A are all about making victim blocks emptier: more spare, TRIM of dead data, writes that are large and sequential, and grouping data that will die at the same time.

**Quiz:** A service writes 300 TB per year to a 1 TB drive rated for 10,000 P/E cycles. The drive's FDP statistics show media bytes written are 5x host bytes. Roughly how long until rated wear-out?
A. About 6.7 years
B. About 33 years
C. About 1.3 years
D. Never, wear leveling prevents it

*Answer:* A. About 6.7 years. Lifetime host writes = 1 TB x 10,000 / 5 = 2,000 TB. At 300 TB per year that is 2000/300, about 6.7 years. Halving A to 2.5 would double it.

**Quiz:** A database deletes old SSTable files (the sorted, immutable data files a log-structured merge tree writes and later replaces during compaction) but the file system is mounted without discard and fstrim never runs. What happens inside the SSD?
A. Nothing changes: deleted files free their flash pages automatically
B. The FTL still considers those LBAs live, so cleaning keeps copying dead data and write amplification rises
C. The drive becomes read-only
D. The data is erased immediately to free space

*Answer:* B. The FTL still considers those LBAs live, so cleaning keeps copying dead data and write amplification rises. Deleting a file only updates file system metadata. Until the LBAs are trimmed (deallocated), the drive must preserve their contents and copies them during every cleaning of their blocks.

## Lesson 6: Reading flash reliably: voltage levels, ECC, read retry and refresh

A flash cell stores bits as an amount of trapped charge, which sets the cell's **threshold voltage**. SLC needs 2 voltage levels, MLC 4 and TLC 8, called ER (erased) and P1 to P7. Reading compares the cell against **read reference voltages** placed between neighboring levels. Programming uses incremental step pulse programming (ISPP): small pulses that can only raise a cell's voltage. Lowering it takes an erase, and because all cells of a block share one substrate, the erase must hit the whole block (Cai et al.). That is the physics behind lesson 1.

Cells programmed to the same level do not all land on the same voltage; they form a distribution. Cai et al. measured real TLC chips on a normalized scale where 512 is the maximum voltage. One day after programming, level P5 had mean 318.3 and standard deviation 9.1, and P6 had mean 384.3 and standard deviation 9.5, with a reference voltage between them. Errors happen when distributions widen and shift until their tails cross the reference.

**Animation: Two TLC levels drifting apart and together (Cai et al., Table 5)**
1. One day after programming. Treating each level as a normal curve with the measured mean and spread, the best reference sits at 350.7 and about 1.9 in 10,000 cells of these two levels read wrong.
2. One month: charge leaks, P6 slides down to 380.9 and both widen (10.8, 11.2). With the reference left at 350.7, the misread rate rises to about 2.0 in 1,000, ten times worse.
3. One year: P6 at 379.6 with spread 12.3, P5 at 316.0 with 11.9. At the old reference 5.6 in 1,000 cells misread, mostly P6 cells that sank below it (9.3 in 1,000 of P6 versus 1.8 in 1,000 of P5).
4. Read retry: re-read with the reference moved down to 347.4, the best spot for one-year data. Misreads drop to 4.3 in 1,000. Shifting helps, but the widened tails still overlap.

```
from math import erfc, sqrt
Q = lambda z: 0.5 * erfc(z / sqrt(2))          # normal upper tail
# Cai et al. Table 5, TLC: (P5 mean, P5 sd, P6 mean, P6 sd)
T = {'1 day': (318.3, 9.1, 384.3, 9.5),
     '1 month': (315.8, 10.8, 380.9, 11.2),
     '1 year': (316.0, 11.9, 379.6, 12.3)}
def err(m5, s5, m6, s6, v):   # misread share, equal numbers of P5 and P6 cells
    return 0.5 * (Q((v - m5) / s5) + Q((m6 - v) / s6))
def best(m5, s5, m6, s6):
    return min((m5 + i / 100 for i in range(int((m6 - m5) * 100))),
               key=lambda v: err(m5, s5, m6, s6, v))
v0 = best(*T['1 day'])
for k, t in T.items():
    print(k, 'fixed %.2e' % err(*t, v0), 'retry %.2e' % err(*t, best(*t)))
# 1 day fixed 1.94e-04 retry 1.94e-04
# 1 month fixed 2.04e-03 retry 1.54e-03
# 1 year fixed 5.55e-03 retry 4.29e-03
```
*The numbers in the figure, with the real output as comments. Simplified: real distributions are not exactly normal, and a page's raw bit error rate also depends on how bits map to levels.*

Cai et al. list the error sources:

- **P/E cycling (wear)**: every program and erase traps electrons in the thin tunnel oxide, so distributions shift right and widen. In their TLC chips the ER level's mean moved from -110.0 to -84.1 between 0 and 3,000 P/E cycles. This is what wearing out means physically.
- **Retention**: charge leaks over time, the dominant source of flash errors. High levels drift down, low levels drift up.
- **Read disturb**: reading a page applies a pass-through voltage (about +6 V) to the other cells of the block, weakly programming them; low levels move most.
- **Program interference**: programming the next row of cells in the block (a wordline) nudges a cell upward.

The controller corrects raw errors with an **error-correcting code** (ECC): each chunk of a page is stored with extra check bits as a *codeword*. Older drives use BCH codes; newer ones use LDPC (low-density parity-check) codes, which can also decode *soft* information: extra reads at several reference voltages tell the decoder how confident each bit is. In Cai et al.'s example at similar code rates (about 0.94), BCH handles a raw bit error rate (RBER) up to 1.0 x 10^-3 at the target of one uncorrectable bit in 10^16, while soft LDPC reaches 5.0 x 10^-3, at the price of more reads. A five-level soft decode needs up to 480 microseconds; the last resort, rebuilding from parity stored across a superpage (the same-numbered page on every die of a superblock), takes around 10 milliseconds.

**Animation: What the controller tries when a page read fails ECC**
1. The common case: one read, one hard decode, done. Cai et al.'s example targets 99.99% of reads finishing here.
2. Old or worn data: decoding fails, so the controller re-reads with shifted reference voltages and decodes again, possibly several times. Each retry is another full flash read.
3. Soft decoding reads the page at extra reference levels to rate each bit's confidence. Strong, but slow.
4. Last resorts: rebuild the page from parity kept across a superpage, and only if that fails report an uncorrectable error. Each step down the ladder costs latency, which is why old data can read slowly.

**Predict:** Using the figure's simplified numbers: data written once and read a year later without read retry shows a misread rate near 5.6 x 10^-3. Compare that with the ECC limits above. What must the controller do?

*Answer:* It is above BCH's 1.0 x 10^-3 and even above soft LDPC's 5.0 x 10^-3 example limit, so a plain read with hard decoding would fail. The controller must read retry (which brings it to 4.3 x 10^-3, within soft LDPC's reach) and decode softly, several extra reads. Better still, it should not let data age that far: it **refreshes** it first. Treat this as an order-of-magnitude check; the per-pair misread rate is a stand-in for a page's RBER.

**Refresh** is how the drive keeps errors from accumulating. Remapping-based refresh periodically reads a block, corrects it, and writes the data to a fresh block; Cai et al. report it extending lifetime 9x on average across their workloads. **Read reclaim** does the same for blocks read too often, since read disturb builds with every read; some vendors specify a maximum number of reads per block. Controllers adapt both to wear and temperature. These are writes the host never issued, so they add to write amplification and to GC-like interference. Blocks that fail are retired: in Google's fleet a drive declares a block bad after a final read, write or erase error and remaps it.

Schroeder et al. (FAST 2016) studied six years of flash drives in Google's data centers, ten models, MLC, eMLC (enterprise-grade MLC) and SLC. Raw bit error rates grew with P/E cycles, but linearly rather than exponentially, with no sudden spike once drives passed the vendor's cycle limit within the ranges observed. Depending on the model, 20 to 63% of drives had at least one final read error (a read that still failed after retries) in their first four years, and 30 to 80% developed bad blocks in the field. Drives tended to have either a handful of bad blocks or very many, the latter suggesting a failing chip. Age mattered independently of wear, and SLC drives were not more reliable than MLC ones.

> **key:** Wearing out is not a sudden stop at the rated cycle count. Charge-trapping widens the voltage distributions, so raw errors climb, reads need more retries and soft decoding, and refresh rewrites more often, until correction no longer fits the drive's latency and reliability budget.

> **warn:** Do not judge a drive by one error-rate number. Schroeder et al. found raw bit error rate a poor predictor of uncorrectable errors, and saw no correlation between uncorrectable errors and the number of reads, so dividing errors by bits read (UBER) can mislead.

**Quiz:** A drive's media-write counter (in its FDP statistics or a vendor log) keeps growing even on a server that only reads. What is the most likely reason?
A. Read disturb and retention trigger read reclaim and refresh, which rewrite data to new blocks
B. Reads are logged to flash as writes
C. The file system updates access times on every read
D. TRIM commands count as writes

*Answer:* A. Read disturb and retention trigger read reclaim and refresh, which rewrite data to new blocks. Reads disturb the other cells of a block and data decays with time, so the FTL periodically rewrites it. Those internal writes consume P/E cycles and add write amplification. (Access-time updates are real host writes too, but they show up as host writes, not only media writes.)

**Quiz:** With a fixed read reference, one-year-old TLC data in the figure misreads mostly in one direction. Which, and why?
A. P5 cells read as P6, because read disturb pushes them up
B. Both equally, because the widening is symmetric
C. P6 cells read as P5, because retention loss drags high levels down
D. Neither, because ECC hides it

*Answer:* C. P6 cells read as P5, because retention loss drags high levels down. Retention leaks charge from high levels fastest, so P6's mean falls from 384.3 to 379.6 while P5 barely moves. At the old reference about 9.3 in 1,000 P6 cells fall below it, versus 1.8 in 1,000 P5 cells above it. Read retry lowers the reference to follow.

**Quiz:** Why can an old, rarely touched file read noticeably slower than a freshly written one on the same SSD?
A. Old pages are moved to a slower region of the drive
B. Retention errors make hard decoding fail more often, forcing read retries and soft decoding with extra flash reads
C. The mapping entries for old pages are evicted from DRAM
D. Old data still sits in the SLC cache and must be moved to TLC before it is read

*Answer:* B. Retention errors make hard decoding fail more often, forcing read retries and soft decoding with extra flash reads. Each retry or soft-decoding level is another read of the page. Cai et al. note read retry can significantly increase read latency, which is one more source of SSD tail latency next to GC. A DFTL-style map miss would add a read too, but the cause tied to the data's age is retention.

## Lesson 7: Letting the host place data: zoned namespaces versus FDP

Picture a log-structured merge tree (LSM tree, the design behind RocksDB) with four compaction threads, each writing a new sorted file at the same time. A conventional FTL appends their pages to one write stream, so every erase block holds pieces of four files. When compaction later deletes one file, each of those blocks still holds three quarters live data that the cleaner must copy. The host knew which pages would die together; the block interface gave it no way to say so.

Lesson 5 introduced one fix, Flexible Data Placement (FDP). This lesson adds the other standardized design, the **Zoned Namespace** (ZNS) command set, and compares the two.

A ZNS namespace is split into **zones**. Any block of a zone can be read in any order, but writes must land exactly at the zone's **write pointer**, which advances with each write, and a zone is reused only after the host **resets** it, which discards its contents. The zone docs list the states: Empty, Implicit Open, Explicit Open, Closed, Full, plus Read Only and Offline for failures. A zone has a *size* (a power of two of logical blocks, which Linux requires, to make address arithmetic easy) and a *capacity* (how many of them are writable), so the capacity can match the flash erase blocks without forcing those to be a power of two.

**Animation: One zone and its write pointer**
1. An empty zone of 8 logical blocks. The write pointer is at block 0.
2. The host writes 3 blocks at the write pointer. The zone becomes Implicit Open and the pointer advances to 3.
3. A write aimed at block 6 is rejected: it does not start at the write pointer. Random writes are not allowed in a sequential-write-required zone.
4. Five more blocks fill the zone, which becomes Full. Reads may hit any block in any order.
5. Once all of its data is dead, the host resets the zone: it is Empty again with the pointer at 0. The drive can erase the flash behind it without copying anything.

Zones cost the drive resources while they are being written: buffers, parity state and capacitor energy for each partly written erase block. So the spec lets a drive limit how many zones may be open and how many may be **active** (open or closed but not full). Bjorling et al. expect 8 to 32 active zones; their test drive allowed 14, with a zone size of 2048 MiB and a zone capacity of 1077 MiB. A zone spans flash blocks on many dies, so zones are large: hundreds of megabytes to a few gigabytes.

There is a catch with queues. NVMe lets a controller execute commands from its queues in any order, so two writes sent to the same zone back to back may arrive reversed and violate the write pointer rule. Host software can keep only one write per zone in flight, which is slow for small writes. **Zone Append** solves it: the command names only the zone, the drive writes at the current write pointer, and the completion tells the host which logical block it chose. Many writers can append to one zone at once. Linux requires ZNS drives to support it. On Linux the block layer itself keeps writes to each zone in order (zone write plugging since kernel 6.10, mq-deadline zone locking before that), so the rule bites when you bypass it with passthrough or SPDK.

**Animation: Two writers appending to one zone**
1. Both writers send Zone Append to zone 7 at once, with no coordination and no write pointer of their own: A sends 8 KB, B sends 4 KB.
2. The drive happens to run B's command first: it lands at the write pointer, LBA 0 of the zone, and the pointer moves to 1 (4 KB blocks).
3. A's 8 KB goes next at LBA 1 and 2. Each writer learns its data's address from the completion and records it in its own index. Order was decided by the drive, not by a lock on the host.

What does the drive gain? Bjorling et al. (USENIX ATC 2021) list it. A page-level map needs about 1 GB of DRAM per TB of flash; with sequential zones the FTL can map whole erase blocks. With no device garbage collection the drive needs no over-provisioning: on identical 2 TiB hardware the ZNS drive exposed 2 TB, versus 1.92 TB at 7% and 1.60 TB at 28% spare for the block-interface versions. In a test overwriting the capacity four times, the block drives' throughput fell sharply after the first 2 TB as in-device GC began, while the ZNS drive kept its throughput. The cost moves to the host: f2fs (the Linux Flash-Friendly File System) and ZenFS (a RocksDB storage backend for zoned drives) now choose zones and do their own cleaning. RocksDB on ZenFS reached up to 2x the write throughput, and RocksDB on ZNS had at least 2 to 4x lower 99.9th percentile random read latency.

**Animation: Device write amplification: random pages versus whole files**
1. Our simulation, 7% spare, greedy, TRIM on delete, 99% of LBAs live. Random overwrites: A = 5.96. Four writers make 8 MB files at once, interleaved in one stream, deleted at random: 2.11. Each writer in its own blocks: 1.00.
2. Same, but the host keeps only 90% of the LBAs live: 3.13, 1.66 and 1.00. A file written alone into blocks or zones dies whole, so cleaning copies nothing. Simplified: files exactly fill blocks and die whole.

The right-hand bar is what ZNS gives an LSM tree that writes each file into its own zones: deleting the file lets the host reset whole zones, and the device copies nothing, so device write amplification is 1. That does not make the system free: compaction itself rewrites data (that cost is taught in the btree-vs-lsm-compaction course), and if files do not fill zones exactly, the host must clean partly dead zones, moving garbage collection into the host. ZenFS reduces that by grouping files with similar expected lifetimes into the same zones.

FDP solves the same problem with hints instead of rules. A write may carry a *placement identifier* that selects a reclaim unit through a reclaim unit handle; writes without the directive use placement handle 0, so unmodified software keeps working. Random writes and overwrites are still allowed, and the drive still runs its own garbage collection, so wrong hints only cost write amplification, never errors. ZNS, by contrast, rejects writes that break the rules, but in exchange lets the drive drop most of its mapping DRAM and spare flash.

- Choose **ZNS** for software that already writes sequentially and can manage zones: LSM trees, log-structured file systems, caches.
- Choose **FDP** to keep the block interface and its tools while still separating data by lifetime, accepting the drive's spare and DRAM costs.

> **key:** Write amplification falls when data that dies together is stored together. ZNS makes the host place data into erase-block-sized zones and clean them itself; FDP lets the host label data and leaves placement and cleaning in the drive. Both move knowledge of lifetimes from the host to where erases happen.

**Quiz:** A ZNS-aware database sends two ordinary Write commands to the same zone without waiting, one for blocks 0 to 1 and one for blocks 2 to 3. What can go wrong?
A. The controller may execute them in either order, so the second may arrive first, miss the write pointer and fail
B. Nothing: the drive buffers and reorders zone writes
C. The zone turns Full, because two writes in flight exceed its active zone limit
D. Both succeed, but the drive puts each at the write pointer, so their blocks may swap

*Answer:* A. The controller may execute them in either order, so the second may arrive first, miss the write pointer and fail. NVMe does not order commands across or within queues. Ordinary zone writes must start exactly at the write pointer, so the host must either keep one write per zone in flight or use Zone Append and learn each block's address from the completion.

**Quiz:** A team runs an existing database that updates pages in place on a fleet of SSDs and wants lower write amplification without rewriting the storage engine. Which fits better?
A. ZNS, since it removes device garbage collection
B. Neither: in-place updates cannot benefit from placement
C. Over-provisioning is the only option
D. FDP, tagging writes by expected lifetime, since in-place writes remain legal

*Answer:* D. FDP, tagging writes by expected lifetime, since in-place writes remain legal. ZNS forbids overwriting a block before a zone reset, so an in-place engine would need major changes or a host-side translation layer. FDP keeps the normal write semantics and accepts placement hints, which can separate, say, log writes from table pages.

**Quiz:** RocksDB on ZenFS writes each SSTable into zones of its own and resets them after compaction. The device's write amplification is about 1. Is the system's total write amplification therefore 1?
A. Yes, ZNS removes all extra writes
B. No: compaction rewrites data, and partly dead zones must be cleaned by the host
C. No, because Zone Append doubles every write
D. Yes, but only with 0% over-provisioning

*Answer:* B. No: compaction rewrites data, and partly dead zones must be cleaned by the host. ZNS removes the device's copying, not the LSM tree's own. Compaction rewrites each key several times across levels, and any zone holding a mix of live and dead files needs host-side cleaning. The gain is that the copying now happens where the lifetimes are known.

**Quiz:** Lesson 3's formula gives A = 1/(1 - u), where u is the fraction of a victim block still valid. Why does a file stored in erase blocks of its own clean for free once it is deleted and trimmed?
A. Its blocks are half valid on average, so u = 0.5 and A = 2
B. Spare area absorbs the file, so A depends only on over-provisioning
C. Its blocks hold no live pages, so u = 0 and A = 1: they are erased with no copying
D. Its blocks stay fully live until the delete, so u = 1 and the formula does not apply

*Answer:* C. Its blocks hold no live pages, so u = 0 and A = 1: they are erased with no copying. After the delete and TRIM every page in those blocks is dead, so the victim's u is 0 and A = 1/(1 - 0) = 1: the drive erases them without copying anything. That is the 1.00 bar in this lesson's simulation, and the reason ZNS and FDP try to keep data that dies together in the same blocks.

## Lesson 8: Parallel flash and the NVMe queue interface

A single flash package is slow by itself. In Agrawal et al.'s Samsung part, reading a page takes 25 microseconds from the cells to the on-chip register and then about 100 microseconds to shift 4 KB across the package's 8-bit bus. Done back to back that is 125 microseconds per page: 8,000 reads per second, about 32 MB/s. Writes take 100 microseconds of transfer plus 200 microseconds of programming: about 3,330 per second. The trick is overlap.

**Predict:** One die alone reads 8,000 pages per second: 25 microseconds in the cells, then 100 microseconds on the bus. Now two dies share that bus, and one die can read its next page while the other's page crosses the bus. How many reads per second can the pair reach?

*Answer:* About 10,000, not 16,000. Even with one die the bus is busy 100 of every 125 microseconds, so a second die can only fill the 25-microsecond gap: one page per 100 microseconds. On this part the shared bus is the limit.

**Animation: Interleaving two dies behind one shared bus**
1. One die, no overlap: read 25 microseconds, transfer 100 microseconds, repeat. Three pages finish at 125, 250 and 375 microseconds.
2. Two dies share the bus. While one page crosses the bus, the other die reads the next page into its own register. After the first 25 microseconds the bus never idles: one page per 100 microseconds, 10,000 reads per second. On current flash the picture flips: the bus moves a page in a few microseconds while the cell read takes tens, so one channel can keep eight or more dies busy.

A real SSD multiplies this across many packages on several channels, each running independently. That parallelism is only useful if the host keeps **many requests outstanding**. By **Little's law**, outstanding requests = throughput x latency. The reason: each request stays inside the drive for its latency, so if throughput requests start every second and each stays latency seconds, throughput times latency of them overlap at any moment. John Little proved the general form, for any stable queue, in 1961. Agrawal et al.'s simulated SSD reads 4 KB in 130 microseconds at 61,255 IO/s: 61,255 x 0.000130 is about 8 requests in flight at all times. A program that issues one synchronous read at a time gets one package's worth of speed.

On the host side, Linux feeds these queues from its multi-queue block layer, **blk-mq**, which keeps per-CPU staging queues and maps its hardware dispatch queues onto the device's own submission queues. The next lesson follows a read through it; here we look at the queues on the drive's side of the PCIe link.

**NVMe** is the host interface designed for that model. Host and controller communicate through pairs of ring buffers in host memory:

- A **Submission Queue (SQ)** of 64-byte commands. A 4 KB read fits entirely in one command.
- A **Completion Queue (CQ)** of 16-byte completion entries, each carrying the command identifier, a status, the SQ head pointer (how far the controller has read the SQ, so the host knows which slots it may reuse), and a **phase tag** bit that marks the entry as new (explained below).

The spec allows up to 65,535 I/O queues, each with up to 65,536 slots (one slot always stays empty), plus one admin queue pair of up to 4,096 slots, used for management commands such as creating the I/O queues. Each core can own its own queue pair, so submissions need no locks.

In each ring the producer adds entries at the **tail** and the consumer removes them at the **head**. Because the rings live in host memory, the controller needs a signal that something changed: each queue has a **doorbell**, a device register the host writes to report a new SQ tail (commands are waiting) or a new CQ head (entries were consumed and those slots are free).

**Animation: Life of three NVMe reads**
1. The driver writes three 64-byte commands into the next free SQ slots. These are ordinary memory stores, invisible to the device so far.
2. One MMIO write to the SQ tail doorbell register announces all three at once. The spec needs at most one such register write per submission.
3. The controller fetches the commands by DMA, executes them in any order across its flash, and DMAs the data into the host buffers.
4. For each finished command it writes a 16-byte entry into the CQ with the phase tag flipped, then may raise an MSI-X interrupt: the device interrupts by writing a small message to a memory address, with a separate vector per queue, so each core gets its own.
5. The driver reads entries from memory until the phase tag no longer matches, then writes the CQ head doorbell to hand those slots back.

How does the host know a CQ slot holds a *new* entry without reading a device register? The host first zeroes every phase tag. On its first pass around the ring the controller writes entries with phase tag 1; after it wraps to slot 0 it writes 0, then 1 again, and so on. The host remembers which phase it expects and stops when it sees the old value. The queue is empty when head equals tail, and full when head is one past tail, so a 6-slot queue holds at most 5 entries.

**Animation: Phase tags in a 6-slot completion queue (NVMe spec example)**
1. Time 0: the host clears every phase tag to 0 and creates the queue. Head = tail = 0: empty.
2. Time 1: one command completes. The controller writes slot 0 with phase 1 and advances its internal tail to 1. The host sees 1 where it expected 1: a new entry.
3. Time 2: 6 completions in total fill slots 0 to 5 with phase 1; the tail wraps to 0. The host has consumed 2, so head = 2.
4. Time 3: completion 7 lands in slot 0 after the wrap, so its phase tag is now 0. Tail = 1, head = 2: head is one past tail, the queue is full.
5. Time 5: 11 completions (slots 1 to 4 now also phase 0), 8 consumed. Head = 2, tail = 5. The host is on its second pass and expects 0: slots 2 to 4 are new, slot 5 still shows 1, so it stops there.
6. Time 6: the host has consumed all 11. Head = tail = 5: empty. Slot 5 still shows phase 1, which the host now treats as old, since it expects 0 on this pass.

```
/* Reap completions from one NVMe CQ (phase starts at 1). */
unsigned n = 0;
while (((cq[head].dw3 >> 16) & 1) == phase) {
    uint16_t cid    = cq[head].dw3 & 0xffff;   /* command id   */
    uint16_t status = cq[head].dw3 >> 17;      /* 0 = success  */
    complete(cid, status);
    if (++head == qsize) { head = 0; phase ^= 1; }
    n++;
}
if (n) mmio_write32(cq_head_doorbell, head);   /* free the slots */
```
*Completion loop following the completion queue entry (CQE) layout: DW3, the entry's fourth 32-bit double word, holds the command id in bits 15:0, the phase tag in bit 16 and the status in bits 31:17. One doorbell write covers the whole batch.*

Because finding a new completion is a read of host memory for a flipped bit, with no device register read, software can also poll the queue instead of waiting for an interrupt. The kernel-bypass course shows how SPDK (Storage Performance Development Kit) drives NVMe queues this way from user space.

> **warn:** NVMe queue depth does not make flash faster; it lets the controller keep many dies busy. One synchronous 4 KB read at a time pays the full read latency per request no matter how many queues the drive has. Use async I/O (io_uring, the Linux asynchronous I/O interface built on shared submission and completion rings, taught in the io-uring course; SPDK; or many threads) to keep enough requests in flight.

**Quiz:** An NVMe I/O completion queue was created with 256 slots. What is the maximum number of completion entries it can hold before the controller must stop posting?
A. 256
B. 255
C. 128
D. 65,535

*Answer:* B. 255. The queue is full when head equals tail plus one, so one slot is always unused: 256 - 1 = 255. The spec says so explicitly: one slot in each queue is not available due to the head and tail pointer definition.

**Quiz:** A host driver reaps completions by checking the phase tag. After the CQ wraps from the last slot back to slot 0, what must the driver do?
A. Nothing: new entries always have phase tag 1
B. Reset every phase tag in the queue to 0
C. Read the controller's CQ tail register
D. Flip the phase value it expects, because the controller now writes the opposite bit

*Answer:* D. Flip the phase value it expects, because the controller now writes the opposite bit. On each wrap the controller inverts the phase tag it writes. The host tracks the expected value and flips it when its head wraps. The CQ tail is internal to the controller and not visible to the host.

**Quiz:** A drive delivers 500,000 random 4 KB reads per second at 100 microseconds average latency. How many reads must the application keep outstanding to reach that rate?
A. 1
B. 5
C. 50
D. 500

*Answer:* C. 50. Little's law: outstanding = throughput x latency = 500,000 x 0.0001 s = 50. With fewer in flight, the drive's dies sit idle and throughput drops in proportion.

## Lesson 9: From read() to flash: the Linux block layer and NVMe driver

Follow one call: a program opens `/dev/nvme0n1` with `O_DIRECT` and calls `pread` for 4 KiB. The name already says something: `nvme0` is the controller and `n1` is its namespace 1, a range of logical blocks the controller exposes (one controller can expose several). `O_DIRECT` skips the page cache that OS basics described, so the data moves straight between the drive and the program's buffer; the buffer address, file offset and length must then be aligned to the device's logical block size, or the call fails with EINVAL. Without it, a read that misses the cache goes the same way, but into a page-cache page.

**Animation: The path of one 4 KiB read through Linux**
1. The system call becomes a bio, the kernel's description of an I/O: a starting sector plus the memory pages involved. Buffered reads go via the page cache first.
2. With no I/O scheduler and nothing to merge, blk-mq takes the shortest path and sends the request straight to a hardware queue.
3. With a scheduler or a chance to merge adjacent sectors, the request waits briefly in the per-CPU software staging queue first.
4. The nvme driver turns the request into a 64-byte command in the matching NVMe submission queue and rings the doorbell. The command id carries the request's tag.
5. The completion entry returns that command id, the driver maps it back to the request in one step, and the bio completes upward to the waiting process.

The kernel's blk-mq documentation describes two kinds of queues. **Software staging queues** exist per CPU or per NUMA node, each with its own lock, so CPUs do not contend. A request there is built from one or more bios, and adjacent ones can merge: requests for sectors 3 to 6, 6 to 7 and 7 to 9 become one request for 3 to 9. **Hardware dispatch queues** map onto the device's submission queues; if the device has no room, requests wait on a dispatch list and are sent first next time. The number of hardware queues depends on the device and driver: usually one per core, plus any separate write or poll queues. Neither the block layer nor NVMe promises completion order.

**Predict:** Three reads are outstanding and the drive finishes the second one first. Its completion entry carries a 16-bit command id. How can the driver find the waiting request without searching a list?

*Answer:* Make the command id an index: give every request a small integer when it is issued and send that integer as the command id. The completion then points straight at its request, whatever the order.

Every request gets a **tag**, an integer from 0 to the queue size minus 1, allocated by the block layer. The nvme driver reuses it as the NVMe command identifier: the low 12 bits hold the tag and the top 4 bits a generation counter that catches stale or duplicate completions. When a completion entry arrives, its command id indexes the request directly, with no search. The number of tags is also the queue depth: when all are in use, new requests wait.

**Animation: Tags on one hardware queue of depth 8**
1. Eight tags, all free. The queue can hold at most 8 requests in flight.
2. Three reads, R1 to R3, get tags 0, 1, 2. Their NVMe commands carry those tags as command ids.
3. The drive completes R2 first (any order is allowed). The completion's command id says tag 1, so the driver finds R2 at once and frees the tag.
4. Tag 1 is reused by a new write W4. Tags, not positions in a list, track what is outstanding.

At start-up the driver uses the **admin queue** for management commands: Identify (what the controller and each namespace support), creating I/O queues, and Set Features with Number of Queues (feature 07h) to ask for as many queue pairs as it wants. Linux's nvme PCI driver asks for one per possible CPU, plus any extra queues requested through its `write_queues` and `poll_queues` module parameters, and the controller may grant fewer. The driver's default I/O queue depth is 1024 entries (the `io_queue_depth` parameter accepts 2 to 4095).

A command must also say where the data lives in host memory. The NVMe spec offers two forms. A **PRP** (physical region page) entry is an 8-byte address of one memory page (at least 4 KiB, set by the controller configuration) plus an offset. The command holds two, PRP1 and PRP2; a longer transfer puts a pointer to a **PRP list** of further entries in PRP2. A **scatter gather list** (SGL) instead uses 16-byte descriptors of address and length, so one descriptor can cover any contiguous buffer. Over PCIe, admin commands must use PRPs; NVMe over Fabrics must use SGLs. Linux's driver uses SGLs, when the drive supports them, for requests whose average segment is at least `sgl_threshold`, 32 KiB by default.

$$
\frac{128\ \text{KiB}}{4\ \text{KiB}} = 32 \text{ pages} \;\Rightarrow\; \text{PRP1} + \text{PRP2 pointing to a list of } 31 \times 8\ \text{B} = 248\ \text{B}
$$
*A page-aligned 128 KiB buffer with 4 KiB memory pages. A page-aligned 4 KiB buffer needs only PRP1; an aligned 8 KiB buffer uses PRP1 and PRP2 directly. One SGL data block descriptor would cover a contiguous 128 KiB buffer.*

**Quiz:** A 4 KiB read targets a buffer that starts 512 bytes into a 4 KiB memory page. How is the data described with PRPs?
A. PRP1 alone, since it is one page of data
B. PRP1 with offset 512 and PRP2 holding the second page's address, because the transfer crosses one page boundary
C. A PRP list is required for any unaligned buffer
D. It cannot be done; buffers must be aligned

*Answer:* B. PRP1 with offset 512 and PRP2 holding the second page's address, because the transfer crosses one page boundary. The spec says PRP2 holds the second page's base address when the transfer crosses exactly one page boundary, for example a one-page transfer with a non-zero offset. A list is needed only when it crosses more than one boundary.

Completions come back by **interrupt** (one MSI-X vector per queue, as in the last lesson) or by **polling**. NVMe's Interrupt Coalescing feature lets the host ask the controller to delay an interrupt until a threshold number of completions or an aggregation time (in 100 microsecond units) is reached, trading latency for fewer interrupts. **Polled queues** have no interrupt at all: the submitting CPU spins on the completion queue. Linux creates them only when the nvme module's `poll_queues` parameter is set (default 0), and io_uring's polled mode uses them; the io-uring course covers that side.

Disks needed I/O schedulers to sort requests by head position. Linux still offers `none`, `mq-deadline`, `kyber` and `bfq`, selectable per device through `/sys/block/<disk>/queue/scheduler`. The kernel picks a default in `block/elevator.c`: mq-deadline for devices with a single hardware queue, and none when there are several, which is the usual NVMe case. With many queues and no seek penalty, a scheduler mostly adds locking and CPU time, and the drive reorders work across its dies anyway.

One more thing travels this path: flushes. Lesson 2's volatile write cache appears here too: the kernel marks requests that need a Flush first or must be written with FUA as REQ_PREFLUSH and REQ_FUA. When that matters and what fsync really waits for is taught in the fsync-wal-group-commit course.

```
# not run here: inspect a Linux NVMe setup (read-only)
cat /sys/block/nvme0n1/queue/scheduler     # e.g. [none] mq-deadline kyber
ls /sys/block/nvme0n1/mq/                  # one directory per hardware queue
cat /sys/block/nvme0n1/queue/nr_requests   # requests per tag set
cat /sys/block/nvme0n1/queue/io_poll       # 1 if polling is possible
cat /sys/module/nvme/parameters/poll_queues
cat /sys/module/nvme/parameters/io_queue_depth
```
*Not run here (this course was written on a Mac). Paths from the kernel's sysfs-block ABI document (the mq directory is created by blk-mq itself and is not listed there) and the nvme driver's module parameters; the comment on the first line shows the documented format, not a captured output.*

**Quiz:** You add a second identical NVMe drive to a 32-core Linux server and look at its scheduler file. What will most likely be selected by default, and why?
A. none, because the device has many hardware queues and the kernel defaults multi-queue devices to none
B. mq-deadline, because all SSDs default to it
C. bfq, for fairness between processes
D. kyber, because it was designed for fast devices

*Answer:* A. none, because the device has many hardware queues and the kernel defaults multi-queue devices to none. block/elevator.c picks mq-deadline only for single-queue devices (or shared tag sets) and none otherwise. An NVMe drive with one queue per CPU gets none.

**Quiz:** Why does the nvme driver put the blk-mq tag into the NVMe command identifier?
A. The spec requires command ids to be sequential
B. So a completion entry identifies its request directly, with no search, even though completions arrive in any order
C. To encrypt the command
D. So the drive can merge commands with the same tag

*Answer:* B. So a completion entry identifies its request directly, with no search, even though completions arrive in any order. Completions can arrive in any order. Using the tag (plus a small generation counter) as the command id turns each completion into a direct array lookup of the waiting request.

## Lesson 10: Lab: measure your own drive with nvme-cli and fio

> **warn:** Read-only commands are safe. Write tests destroy the data on the target and consume its endurance: run them only on a spare drive or a scratch file you can lose. The commands here were **not run** for this course (it was written on a Mac with an internal Apple SSD, without Linux NVMe tools), so no drive measurements are shown; run them on your own Linux machine and compare with the models.

Start by asking the drive about itself with nvme-cli, the standard Linux NVMe management tool. `nvme list` shows controllers and namespaces with model, firmware and capacity, and `nvme id-ns` lists the LBA formats a namespace supports (often 512 and 4096 bytes) and marks the one in use. `nvme id-ctrl` dumps the Identify Controller data, including the spec's VWC field (whether a volatile write cache exists) and SQES and CQES (submission and completion entry sizes, stored as powers of two with the maximum in the high 4 bits and the required size in the low 4, so nvme-cli usually prints 0x66 and 0x44: 2^6 = 64 and 2^4 = 16 bytes). `nvme get-feature -f 7` reads the Number of Queues feature. `nvme smart-log` prints the SMART / Health log from lesson 5, including the drive's temperature and how long it has spent above its warning and critical limits.

```
# not run here: read-only inspection with nvme-cli (needs root)
nvme list
nvme id-ctrl /dev/nvme0               # Identify Controller: VWC, SQES, CQES, ...
nvme get-feature /dev/nvme0 -f 7        # Number of Queues
nvme smart-log /dev/nvme0              # Data Units Written, Percentage Used, ...
nvme fdp stats /dev/nvme0 -e 1         # only on drives with FDP enabled
```
*Not run here. Command names from the nvme-cli documentation; the newest development tree also spells the SMART command `nvme log smart`.*

Turn the SMART counters into units you can reason about. **Data Units Written** counts thousands of 512-byte units, so host bytes = value x 512,000. Divide by capacity for full-drive writes, and compare **Percentage Used** with lesson 5's endurance formula. **Media and Data Integrity Errors** counts unrecovered errors the controller detected. Remember that these are host writes: SMART does not show the drive's garbage-collection writes. On an FDP drive, lesson 5's FDP Statistics log gives the measured write amplification directly; some vendors expose media writes in their own logs.

**Quiz:** A 2 TB drive's smart-log reads Data Units Written = 7,812,500. How many full-drive writes has the host done?
A. About 4
B. About 0.4
C. About 7.8
D. About 2

*Answer:* D. About 2. 7,812,500 x 512,000 bytes = 4.0 x 10^12 bytes, 4 TB, which is 2 full writes of a 2 TB drive. (Example value for practice, not a measurement.)

Now test Little's law from lesson 8 on real hardware. Run 4 KiB random reads, which are safe for the data, at queue depths 1, 4, 16, 64 and 128, using `direct=1` so the page cache stays out of the way and an asynchronous engine (`io_uring` or `libaio`, the older Linux native asynchronous I/O library) so the depth is really reached. fio's documentation warns that Linux may only support queued behavior with libaio for non-buffered I/O, so `direct=1` matters. A `ramp_time` drops the first seconds, and JSON output gives exact numbers. Check Little's law with fio's total latency (lat, not clat), and remember that numjobs multiplies the requests in flight.

```
# not run here: queue-depth sweep, 4 KiB random reads (read-only)
for qd in 1 4 16 64 128; do
  fio --name=qd$qd --filename=/dev/nvme0n1 --readonly --direct=1 \
      --ioengine=io_uring --rw=randread --bs=4k --iodepth=$qd \
      --time_based --runtime=30 --ramp_time=5 \
      --output-format=json --output=qd$qd.json
done

# then check Little's law on every point
python3 - <<'EOF'
import json
for qd in (1, 4, 16, 64, 128):
    r = json.load(open(f'qd{qd}.json'))['jobs'][0]['read']
    iops, lat_us = r['iops'], r['lat_ns']['mean'] / 1000
    print(qd, round(iops), round(lat_us, 1), 'IOPS x latency =', round(iops * lat_us / 1e6, 2))
EOF
```
*Not run here; reading the raw device needs root. fio options and the JSON fields read and lat_ns come from the fio documentation and source. lat_ns is the total time from submission to completion.*

**Animation: What the sweep should look like: a toy model, not a drive**
1. Simulated, not measured: 16 dies, each read holds a random die 80 microseconds plus 20 of fixed overhead. Thousands of IOPS: 10.0, 37.6, 111.1, 175.8, 187.6, flattening toward the 200 thousand ceiling.
2. Same model, mean latency in microseconds: 100, 106.5, 144, 364.1, 682.2. Past the knee, more depth only adds queueing delay. In every point IOPS x latency equals the queue depth.

**Predict:** In the model at QD 64, 175,788 IOPS x 364.1 microseconds is 64.0. Suppose your real sweep at iodepth=64 gives 20,000 IOPS at 50 microseconds mean latency. What does Little's law tell you?

*Answer:* 20,000 x 0.00005 s = 1, not 64: only about one request was actually in flight. The drive never saw the depth you asked for. Typical causes: buffered I/O with libaio (missing `direct=1`), a synchronous engine, or a filesystem path that serializes. Fix the harness before drawing conclusions about the drive.

The write experiment shows lesson 4's phases on your own drive, and costs endurance, so use a spare drive. Follow the PTS idea: purge the drive first (`blkdiscard` on the whole device discards every block), fill the device sequentially twice, then run sustained 4 KiB random writes, logging bandwidth every second with `write_bw_log` and `log_avg_msec`. The fills leave every logical page live, so garbage collection starts almost at once (lesson 4's simulation reached steady state within half a capacity). Any fast start comes mostly from an SLC cache that drained while the drive sat idle; expect a drop when it overflows, then a stable garbage-collection-bound rate, and log the temperature as well, because a hot drive throttles itself and that drop can look like a cache cliff. fio can stop on its own once results settle: `steadystate=iops_slope:0.1%` together with a rolling window such as `ss_dur=300` (its default of 0 turns the check off) ends the job when the regression slope of IOPS over that window falls below 0.1% of the mean. Skip the fills and you see the fresh-drive shape instead, as in Bjorling et al.'s Figure 1 on 2 TB-raw drives: high throughput for the first 2 TB written, then a sharp drop as device GC starts.

```
# not run here: DESTROYS ALL DATA on the target and uses up endurance
DEV=/dev/nvme1n1   # a spare drive
fio --name=fill --filename=$DEV --direct=1 --ioengine=io_uring \
    --rw=write --bs=128k --iodepth=32 --loops=2
fio --name=sustained --filename=$DEV --direct=1 --ioengine=io_uring \
    --rw=randwrite --bs=4k --iodepth=32 --numjobs=4 --group_reporting \
    --time_based --runtime=3600 --steadystate=iops_slope:0.1% --ss_dur=300 \
    --write_bw_log=sustained --log_avg_msec=1000
```
*Not run here. The sequential fill mirrors the PTS preconditioning of 2x user capacity with 128 KiB writes; the bandwidth log is a time series to plot.*

To exercise the Linux block layer without any drive, load the null_blk driver (as root, `modprobe null_blk`): it creates `/dev/nullb0`, which completes requests without doing I/O. Its parameters choose the multi-queue path (`queue_mode=2`, the default), the number of submission queues (`submit_queues`), the queue depth (`hw_queue_depth`, default 64) and how completions arrive (`irqmode`, with `completion_nsec` setting a fixed delay in timer mode). Running the same fio sweep against it measures the kernel's own per-I/O overhead.

> **key:** Report every SSD number with its conditions: drive state (fresh or steady), block size, read/write mix, queue depth, direct or buffered, engine and runtime. Then sanity-check it: IOPS x mean latency should equal the queue depth you set.

**Quiz:** Which result best represents how a drive will perform under a database's sustained random writes?
A. A 60-second 4 KiB random write test on the new, empty drive
B. The vendor's peak sequential write speed
C. A sequential read test at QD 128
D. A random write run after two full sequential fills, measured once IOPS stopped drifting

*Answer:* D. A random write run after two full sequential fills, measured once IOPS stopped drifting. Only the preconditioned run measures steady state, after the SLC cache and the fresh, all-erased blocks are used up. The 60-second test on a new drive measures the fresh state, which lesson 4 showed can be several times faster than steady state.

**Quiz:** At iodepth=16 fio reports 160,000 IOPS with a mean latency of 100 microseconds. Is the measurement self-consistent?
A. No: 160,000 x 0.0001 s is 16 requests in flight, but it should be 1
B. Yes: 160,000 x 0.0001 s = 16, matching the queue depth
C. No: IOPS can never exceed 100,000 at this latency
D. It cannot be checked without the drive's die count

*Answer:* B. Yes: 160,000 x 0.0001 s = 16, matching the queue depth. Little's law for a closed loop: requests in flight = throughput x latency = 160,000 x 0.0001 = 16. The harness really kept 16 outstanding.

## Sources

- [OSTEP chapter 44: Flash-based SSDs (Arpaci-Dusseau)](https://pages.cs.wisc.edu/~remzi/OSTEP/file-ssd.pdf)
- [Agrawal et al., Design Tradeoffs for SSD Performance (USENIX ATC 2008)](https://www.usenix.org/legacy/event/usenix08/tech/full_papers/agrawal/agrawal.pdf)
- [Desnoyers, Analytic Modeling of SSD Write Performance (SYSTOR 2012)](https://www.ccs.neu.edu/home/pjd/papers/pjd-systor12.pdf)
- [NVM Express Base Specification, Revision 2.1](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.1-2024.08.05-Ratified.pdf)
- [Linux kernel docs: Multi-Queue Block IO Queueing Mechanism (blk-mq)](https://docs.kernel.org/block/blk-mq.html)
- [SPDK: User Space Drivers](https://spdk.io/doc/userspace.html)
- [fstrim(8) Linux manual page](https://man7.org/linux/man-pages/man8/fstrim.8.html)
- [SNIA Solid State Storage Performance Test Specification (PTS)](https://www.snia.org/tech_activities/standards/curr_standards/pts)
- [Hao et al., The Tail at Store (FAST 2016)](https://www.usenix.org/conference/fast16/technical-sessions/presentation/hao)
- [Wu and He, Reducing SSD Read Latency via NAND Flash Program and Erase Suspension (FAST 2012)](https://www.usenix.org/legacy/event/fast12/tech/full_papers/Wu.pdf)
- [PCWorld: TLC NAND SSDs and the SLC cache (BX200 measurements)](https://www.pcworld.com/article/2998497/tlc-nand-ssds-the-crippling-problem-storage-makers-dont-advertise.html)
- [Advantech: Maximizing SSD Performance with SLC Cache](https://us.advantech.com/en/resources/news/maximizing-ssd-performance-with-slc-cache)
- [Cai et al., Error Characterization, Mitigation, and Recovery in Flash Memory Based Solid-State Drives](https://arxiv.org/abs/1706.08642)
- [Schroeder et al., Flash Reliability in Production (FAST 2016)](https://www.usenix.org/conference/fast16/technical-sessions/presentation/schroeder)
- [Bjorling et al., ZNS: Avoiding the Block Interface Tax for Flash-based SSDs (USENIX ATC 2021)](https://www.usenix.org/conference/atc21/presentation/bjorling)
- [Zoned Storage docs: NVMe Zoned Namespaces](https://zonedstorage.io/docs/introduction/zns)
- [Zoned Storage docs: zone states and Zone Append](https://zonedstorage.io/docs/introduction/zoned-storage)
- [Linux source: block/elevator.c (default I/O scheduler)](https://github.com/torvalds/linux/blob/master/block/elevator.c)
- [Linux source: drivers/nvme/host/pci.c (queues, PRP/SGL, module parameters)](https://github.com/torvalds/linux/blob/master/drivers/nvme/host/pci.c)
- [Linux source: drivers/nvme/host/nvme.h (command id from tag)](https://github.com/torvalds/linux/blob/master/drivers/nvme/host/nvme.h)
- [Linux sysfs-block ABI documentation](https://github.com/torvalds/linux/blob/master/Documentation/ABI/stable/sysfs-block)
- [nvme-cli](https://github.com/linux-nvme/nvme-cli)
- [fio documentation](https://fio.readthedocs.io/en/latest/fio_doc.html)
- [Linux kernel docs: null block device driver](https://docs.kernel.org/block/null_blk.html)
