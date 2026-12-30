# Prefetching, memory bandwidth versus latency

Why pointer chasing and streaming hit different memory walls, where peak bandwidth comes from, how to measure latency and misses in flight, and how prefetching, batching and streaming stores help.

Performance · Core · 8 lessons · about 104 minutes · https://devdump.katkode.com/courses/prefetching-bandwidth-latency

Why it matters: Prefetching hides cache-miss latency.

Prerequisites: [Cache hierarchy (L1/L2/L3) and cache lines](https://devdump.katkode.com/courses/cache-hierarchy.md)

## What you will learn

- Explain why a dependent pointer chase is latency-bound while an array scan is bandwidth-bound
- Compute single-core bandwidth from latency and lines in flight with Little's law
- Compute peak DRAM bandwidth from channels and transfer rate, and explain why achieved bandwidth and loaded latency fall short
- Measure latency, misses in flight and bandwidth with a pointer chase, interleaved chains and a STREAM triad
- Predict where hardware prefetchers succeed and fail, including at 4 KB page boundaries
- Choose a software prefetch distance from miss latency and work per iteration, and spot harmful prefetches
- Overlap independent lookups with group prefetching, software pipelining or coroutines, and judge when it pays
- Decide when non-temporal stores cut memory traffic and when they make things worse

## Lesson 1: Latency versus bandwidth: two different walls

Recall from the cache hierarchy course: data moves between memory and the CPU in 64-byte **cache lines**, and an access that misses every cache level has to wait for main memory. This course is about what that wait costs and how to hide it.

Two words describe a memory system. **Latency** is the time from issuing one load until its data arrives (measured in nanoseconds or CPU cycles). **Bandwidth** is how many bytes per second the memory system can deliver when it is kept busy. They are different limits, and code usually runs into only one of them at a time.

```
// A: streaming. Addresses are known in advance.
long sum_array(const long *a, size_t n) {
    long s = 0;
    for (size_t i = 0; i < n; i++) s += a[i];
    return s;
}

// B: pointer chasing. The next address is inside the current node.
struct node { struct node *next; long val; };
long sum_list(const struct node *p) {
    long s = 0;
    while (p) { s += p->val; p = p->next; }
    return s;
}
```
*Both loops read every element once. Only loop A lets the hardware know the next address before the current load finishes.*

In loop A the address of `a[i+1]` is `a + i + 1`, computable right now. The CPU and its prefetchers (cache logic that spots a pattern in recent miss addresses and requests the next lines early) can request many future lines at once, so the loop is limited by how fast bytes arrive: it is **bandwidth-bound**.

In loop B the address of the next node is the value being loaded. Nothing can start until the current load returns, so each node pays a full memory round trip. That loop is **latency-bound**.

**Predict:** Ulrich Drepper timed a list walk on a Pentium 4 whose main memory takes 200 to 300 cycles per access. The nodes were 8 bytes and the working set far bigger than the 1 MB L2. Layout 1: nodes in address order. Layout 2: same nodes, random order. Guess cycles per node for each.

*Answer:* **Sequential layout: about 9 cycles per node**. **Random layout: 450 cycles and more**.

Both programs follow pointers, but in the sequential layout the next node is in the same or the next cache line, so the hardware prefetcher already has the line on its way. In the random layout every node is a fresh miss, plus TLB misses for address translation. Drepper notes the hardware prefetching even works against the random case, pushing it above the raw memory latency.

The translation part of that cost is the *Huge pages* course's subject. The gap has not closed: on an ARM processor the *Cache hierarchy* course's lab measured 113 ns per hop for a random cycle at 256 MB, 8.6 ns for a sequential one.

**Animation: Cycles per list node on a Pentium 4 (Drepper, 2007)**
1. Reference latencies on that Pentium 4: an L1d hit costs about 4 cycles, an L2 access about 14, and main memory 200 to 300 (the low end, 200, is shown). The two walks are not run yet.
2. Sequential walk with a working set far beyond L2: about 9 cycles per node, cheaper than even one L2 access. The prefetcher fetched each line before the loop asked for it.
3. Same walk with nodes in random order: 450 cycles and more. No pattern to detect, so every node waits for a full miss plus address translation. Same instructions, about 50 times slower.

> **key:** **The one thing to remember:** ask whether the next address is known before the current load finishes. If not, you are latency-bound and more bandwidth will not help. If yes, you are probably bandwidth-bound and the question becomes how many bytes you move.

> **warn:** Common misconception: "faster RAM will speed up my tree or hash-chain lookups." Faster transfer rates raise peak bandwidth, but a dependent chain of misses uses a tiny fraction of it. Its cost is set by latency, which has improved far more slowly.

**Quiz:** Which workload is most likely latency-bound once its data is far larger than the caches?
A. Summing a large float array
B. Copying a 2 GB buffer with memcpy
C. Descending a pointer-based binary search tree with random keys
D. Adding two large vectors element by element

*Answer:* C. Descending a pointer-based binary search tree with random keys. Each tree level's child pointer comes from the node just loaded, so misses happen one after another. The other three compute every address from a loop index, so many lines can be requested in parallel and the limit is bytes per second.

**Quiz:** Drepper's random list walk cost more cycles per node (450+) than the machine's raw memory latency (200 to 300). Which explanation matches Drepper's measurements?
A. The random walk executes more instructions per node
B. Every node also needs an address translation (TLB miss), and the hardware prefetcher wastes effort on useless lines
C. Random addresses bypass the cache entirely
D. The CPU runs at a lower clock speed during random access

*Answer:* B. Every node also needs an address translation (TLB miss), and the hardware prefetcher wastes effort on useless lines. The loop body is identical in both layouts. Drepper attributes the extra cost to TLB misses, which add translation time to each access, and to automatic prefetching that works to a disadvantage when the pattern is random.

## Lesson 2: Little's law: how many misses must be in flight

A modern out-of-order core does not have to wait for one miss before issuing the next, as long as the addresses are independent. Out-of-order means the core runs each instruction as soon as its inputs are ready rather than strictly in program order, so a later load whose address is already known can go to memory while an earlier one is still waiting. Each outstanding L1 miss occupies a **fill buffer** (Intel's name for the slot that tracks a line on its way in). Intel's optimization manual lists 16 fill buffers for its Golden Cove cores (the performance cores of Intel's 12th-generation Core processors). The L2 has its own, deeper miss queues (48 entries on Golden Cove).

How much bandwidth do you get from a given number of misses in flight? Queueing theory answers with **Little's law**: the average number of items inside a system equals arrival rate times time spent inside. Why it holds: if items enter at rate B and each stays for time L, then the items inside at any moment are exactly those that arrived during the last L, and there are B times L of them. For memory, the items are cache lines: a line enters when its miss is issued and leaves when its data arrives, so lines in flight equal line arrival rate times miss latency. Each line carries 64 bytes, so bandwidth in bytes per second is lines in flight times 64, divided by latency. David Bailey's note applies it to memory, in a form Bailey credits to Burton Smith: concurrency equals bandwidth times latency.

$$
C = B \times L \quad\Longleftrightarrow\quad B = \frac{C \times 64\ \text{bytes}}{L}
$$
*C is the number of cache lines in flight, B the bandwidth, L the latency of one miss. The right form counts C in 64-byte lines.*

Worked example on a **model machine** (round numbers chosen for clarity, not a specific CPU): memory latency $L = 80$ ns, 64-byte lines.

- One miss at a time: $64 / 80 = 0.8$ GB/s (64 bytes every 80 ns is 0.8 bytes per nanosecond, and one byte per nanosecond is one gigabyte per second).
- 10 lines in flight: $10 \times 64 / 80 = 8.0$ GB/s.
- 16 lines in flight (one core's fill buffers): $12.8$ GB/s.

Bandwidth grows linearly with concurrency until something else saturates, such as the DRAM channels (the independent data paths between the memory controller and the memory modules, each with its own peak rate).

One caution: $L$ here is the **idle latency**, measured with nothing else running. Under heavy traffic the memory queues fill and the latency of each miss grows, so a Little's law estimate near peak must use the loaded latency (the next lesson shows how much it grows).

**Animation: Four misses: dependent versus independent**
1. Pointer chasing: line 1's address is inside line 0, so each 80 ns miss starts only when the previous one ends. 4 lines take 320 ns: 0.8 GB/s.
2. Array walk: all four addresses are known, so the core issues one miss per ns and they overlap. Done at 83 ns: 3.08 GB/s, almost 4 times the serial rate (simplified: one issue per ns).

**Predict:** Same model: latency 80 ns, 64-byte lines. Suppose the DRAM can deliver 40 GB/s (a round number; the next lesson shows how to compute a real machine's peak). How many lines must be in flight to reach it, and can one core with 16 fill buffers do it from L1 misses alone?

*Answer:* $C = B \times L / 64 = 40 \times 80 / 64 = 50$ lines. Sixteen fill buffers give at most $12.8$ GB/s, about a third of peak.

This is why L2 hardware prefetchers matter for bandwidth: they issue requests from the L2's deeper miss queues, adding concurrency beyond what the core's own demand loads can hold. It is also why a single thread often cannot saturate a memory system that many threads together can.

**Animation: Bandwidth from lines in flight (Little's law)**
1. Model: 80 ns latency, 40 GB/s peak. Bandwidth climbs by 0.8 GB/s per extra line in flight and flattens at 50 lines. At 16 lines a core reaches 12.8 GB/s.
2. Raise latency to 120 ns (a busier memory system, or a remote node: memory attached to another processor socket) with the same peak. The same 16 lines now give only 8.53 GB/s: higher latency directly cuts single-core bandwidth.
3. Raise the peak to 80 GB/s at 80 ns. The 16-line point does not move at all: buying faster DRAM does nothing for code that cannot keep more lines in flight.

> **key:** **Prefetching is a way to raise concurrency.** A prefetch is a miss started early, before the program's own load. Anything that lets more independent misses overlap (prefetchers, unrolled loops, several independent lists walked at once, more threads) moves you up the curve. A later lesson measures this curve and another shows how to batch independent lookups.

**Quiz:** A core keeps 16 lines in flight and memory latency rises from 80 ns to 120 ns. Peak DRAM bandwidth is not the limit. What happens to this core's bandwidth?
A. It stays at 12.8 GB/s because peak bandwidth did not change
B. It drops to about 8.5 GB/s
C. It rises, because longer latency means more lines are in flight
D. It drops to 0.8 GB/s

*Answer:* B. It drops to about 8.5 GB/s. With concurrency capped at 16 lines, $B = 16 \times 64 / 120 \approx 8.53$ GB/s. Little's law says bandwidth is concurrency divided by latency, so longer latency at fixed concurrency means less bandwidth.

**Quiz:** You move a linked-list walk to a CPU with twice as many fill buffers. The list nodes are in random order. Roughly how does the walk's speed change?
A. About the same
B. About 2 times faster
C. About half as fast
D. Faster only if the list fits in L1

*Answer:* A. About the same. A single pointer chase has concurrency 1: the next address is unknown until the current miss returns. Extra fill buffers sit empty. To benefit you would need several independent chains walked at the same time.

## Lesson 3: Where the bandwidth ceiling comes from: channels, banks and rows

So far main memory has been a box with a latency (80 ns) and a peak (40 GB/s). This lesson opens the box, because both numbers come from how DRAM is wired.

A tiny picture first. Think of one DRAM bank as a filing cabinet with one reading desk. To read a word, the clerk first copies a whole drawer (a **row**) onto the desk (the **row buffer**), then reads the word you asked for (a **column**). If your next word is in the same drawer it is fast. If it is in another drawer, the clerk must put the first one back before fetching the second. Real DRAM behaves exactly like this, and the clerk's waiting time is where much of memory latency goes.

The names come from the SALP (subarray-level parallelism) paper by Kim et al. (ISCA 2012). The **memory controller**, on the processor die, sends commands over a **channel**: a command, address and data bus shared by every bank on it. A **rank** is a set of DRAM chips on a module (a DIMM) that work in lockstep. A **bank** is the smallest unit that can work independently of others, and each bank has one row buffer that acts as a one-entry cache of the last row opened.

Serving a request takes up to three commands. **ACTIVATE** copies a row into the row buffer (it waits $t_{RCD}$, about 13 to 15 ns in the DDR3 parts the paper tabulates, before a column can be read). **READ** or **WRITE** picks a column; the first data appears after the CAS latency CL, also 13 to 15 ns. **PRECHARGE** closes the row so another can open ($t_{RP}$, 13 to 15 ns), but only once the row has been open $t_{RAS}$, about 35 ns, so one bank can open a new row only every $t_{RC} = t_{RAS} + t_{RP}$, about 50 ns. Drepper describes the first two steps by their signals, RAS and CAS: row and column address strobe.

**Animation: One channel's banks and row buffers (simplified)**
1. Misses that leave the caches queue at the memory controller. It picks a channel and a bank from the physical address. Bank 0 has row 7 open in its row buffer; bank 1 is closed (precharged).
2. Row hit: the next line is also in row 7. Only a READ is needed, so the data starts after the CAS latency, about 15 ns (DDR3 timings from the SALP paper), plus the burst.
3. Row conflict: the next line is in row 9 of the same bank. PRECHARGE, then ACTIVATE row 9, then READ: about 15 + 15 + 15 = 45 ns before data, three times the hit.
4. Bank-level parallelism: while bank 0 is busy, bank 1 can ACTIVATE its own row. Two requests to different banks overlap; two to different rows of one bank must wait for each other.
5. Banks on another channel share nothing with channel 0, not even the data bus. That is why peak bandwidth grows with the number of channels.

Where does the peak come from? Each transfer on a DDR channel carries 64 bits, 8 bytes, and DDR (double data rate) moves data on both edges of the clock. Module names count transfers: DDR4-3200 means 3200 million transfers per second (MT/s). Drepper shows the naming rule with DDR3-1600, sold as PC3-12800 because $1600 \times 8 = 12{,}800$ MB/s. A 64-byte cache line is one burst of 8 transfers.

So peak bandwidth is channels times transfer rate times 8 bytes. It is the burst speed with the bus never idle, a number Drepper calls "the maximum speed which will never be surpassed".

$$
B_{\text{peak}} = \text{channels} \times \text{MT/s} \times 8\ \text{bytes}
$$
*One 64-bit (8-byte) data path per channel. Count channels populated with modules, not slots.*

```
# peak.py: peak DRAM bandwidth = channels x transfers/s x 8 bytes
def peak(channels, mts):               # mts: mega-transfers per second
    return channels * mts * 1e6 * 8 / 1e9   # GB/s
for name, ch, mts in [("DDR3-1600, 1 channel", 1, 1600),
                      ("DDR4-3200, 2 channels", 2, 3200),
                      ("DDR5-4800, 2 channels", 2, 4800),
                      ("DDR4-3200, 8 channels", 8, 3200)]:
    print(f"{name:24s} {peak(ch, mts):6.1f} GB/s")
line = 64
print(f"one 64-byte burst on DDR3-1600: {line / peak(1, 1600):.1f} ns")
print(f"one bank, every access a row conflict (tRC 50 ns): {line / 50:.2f} GB/s")
print(f"banks needed to fill DDR3-1600 that way: {peak(1, 1600) / (line / 50):.0f}")

$ python3 peak.py
DDR3-1600, 1 channel       12.8 GB/s
DDR4-3200, 2 channels      51.2 GB/s
DDR5-4800, 2 channels      76.8 GB/s
DDR4-3200, 8 channels     204.8 GB/s
one 64-byte burst on DDR3-1600: 5.0 ns
one bank, every access a row conflict (tRC 50 ns): 1.28 GB/s
banks needed to fill DDR3-1600 that way: 10
```
*Run as shown. A typical desktop has 2 channels; servers have 8 or more per socket. The last two lines are the bank arithmetic used below.*

DDR5 changes the plumbing but not the formula. Each 64-bit DIMM channel is split into two independent 32-bit **subchannels**, and the burst length doubles to 16, so one burst on one subchannel is $4 \times 16 = 64$ bytes: still exactly one cache line. Per DIMM there are still 64 data bits, so two DIMM channels of DDR5-4800 give 76.8 GB/s, as computed above.

Some systems publish only the total. Apple's specification page lists 307 GB/s of memory bandwidth for the ARM processor measured in these lessons, shared by the CPU and GPU, without the channel count.

**Animation: Two lines from one bank versus two banks (DDR3 timings, simplified)**
1. Two lines in different rows of bank 0. Row A opens (15 ns), CL passes (15 ns), 5 ns of data. The bank may close a row only 35 ns after opening it, so row B starts at 50 ns. The data bus is busy 10 of 85 ns.
2. Same two lines, but B lives in bank 1. Its ACTIVATE overlaps bank 0's work, so both lines are out by 40 ns and the bus is busy 10 of 40 ns. Simplified: real controllers also obey spacing rules between commands.

**Predict:** A DDR3-1600 channel can move one 64-byte line every 5 ns (12.8 GB/s). Suppose every request is a row conflict in its bank, so a bank can start a new row only every $t_{RC} \approx 50$ ns. How many banks must be busy at once to keep the channel full?

*Answer:* **About 10.** One bank delivers 64 bytes per 50 ns, 1.28 GB/s, and $12.8 / 1.28 = 10$. The SALP paper notes a DDR3 rank has only 8 independent banks, so a single rank cannot do it with conflicts alone.

This is why random access wastes bandwidth as well as time: the channel sits idle while rows open and close. Controllers interleave the address space across channels and banks, so a sequential stream keeps several rows open, mostly hits them and overlaps their activations.

Even well-behaved traffic stays below the peak, for documented reasons:

- **Refresh.** Every DRAM cell must be refreshed every 64 ms (JEDEC, the Joint Electron Device Engineering Council that writes the DRAM standards). Drepper works out that with 8,192 rows the controller issues a refresh command about every 7.8 microseconds, and a row being refreshed cannot be read.
- **Row switches.** Every row conflict leaves the data bus idle for precharge and activate, as in the timeline.
- **Read and write turnarounds.** The data bus changes direction between reads and writes, and each switch costs idle cycles (the SALP paper's bus-turnaround penalty; its DDR3 table gives 7.5 ns from write to read). Algorithmica measured a loop that reads and writes RAM at about half the bandwidth of one that only reads, and attributes it to these mode switches.

Remote memory on another socket adds its own latency and bandwidth limits: that is the *NUMA* course's subject.

Latency also depends on load. Requests queue at the memory controller, and the closer traffic gets to the peak, the longer each one waits. Intel's Memory Latency Checker (MLC) reports an **idle latency** and a **loaded latency**: one thread issues dependent reads through a chain of pointers while other threads generate traffic, so it measures "how latency changes as b/w demand increases."

The same experiment is easy to write: the *Cache hierarchy* course's pointer chase on one thread, plus triad threads (the measurement lesson after next) streaming in the background. On that ARM processor, measured on a shared machine (median of 3 runs), the chase took 115 ns per hop alone, 143 ns beside one streaming thread, 192 ns beside four, and 220 ns beside sixteen, while the loaders moved roughly 250 GB/s. Why waiting grows so steeply near full load is queueing theory: the *Tail latency* course's lesson "Where the tail comes from: queueing and utilization" works it out.

**Animation: Pointer-chase latency while other threads stream (measured)**
1. Idle latency: one dependent chase over 256 MB with nothing else running, 115 ns per hop (median of 3 runs on a shared machine).
2. Each loader runs a triad. One loader (about 121 GB/s) already adds 28 ns; from four loaders (about 250 GB/s) latency is 1.7 times idle. Little's law near the peak must use these loaded numbers.

> **key:** **Peak bandwidth is arithmetic:** channels x transfer rate x 8 bytes. Achieved bandwidth is lower because of refresh, row switches and bus turnarounds, and latency rises as traffic approaches the peak. Random lines are doubly expensive: each pays a row activation, which also leaves the bus idle.

> **warn:** Common misconception: "random access only costs latency, bandwidth is still there for others." Every random line can force a precharge and an activate, keeping a bank busy far longer than the 5 ns its data takes on the bus, so random traffic lowers the bandwidth everyone on that channel can get.

**Quiz:** A server socket has 8 channels of DDR4-3200. What is its peak bandwidth, and why can one core on the model machine of the Little's law lesson (80 ns, 16 fill buffers) not reach it?
A. 25.6 GB/s; one core uses all of it
B. 102.4 GB/s; DDR transfers once per clock
C. 409.6 GB/s; each channel has two 64-bit paths
D. 204.8 GB/s; one core with 16 lines in flight gets at most 12.8 GB/s from demand misses

*Answer:* D. 204.8 GB/s; one core with 16 lines in flight gets at most 12.8 GB/s from demand misses. $8 \times 3200 \times 10^6 \times 8$ bytes is 204.8 GB/s. Little's law caps one core at $16 \times 64 / 80 = 12.8$ GB/s from L1 misses, about 6% of the peak; prefetchers and many cores are needed to approach it.

**Quiz:** Two threads each read a large array sequentially, but the controller maps both arrays to the same bank in different rows, and their requests alternate. What happens compared with one thread alone?
A. Each switch between the threads is a row conflict, so both lose row hits and the bank spends much of its time precharging and activating
B. Nothing changes: row buffers hold one row per thread
C. Both threads get twice the bandwidth because two streams are in flight
D. The requests are served from the L1 cache instead

*Answer:* A. Each switch between the threads is a row conflict, so both lose row hits and the bank spends much of its time precharging and activating. A bank has one row buffer. Alternating requests to two rows force a precharge and activate each time, the row-buffer thrashing the SALP paper describes. Mapping the arrays to different banks, or batching each stream's requests, restores row hits.

## Lesson 4: Hardware prefetchers: patterns, training and the page wall

A **hardware prefetcher** is logic in the cache that watches miss addresses and requests lines it predicts you will need. The program's own loads are called demand loads, to tell them apart from prefetches. Drepper describes the trigger: usually a sequence of **two or more misses** in a recognizable pattern, to adjacent lines or with a fixed stride. One miss is not enough, because isolated misses (globals, hash lookups) are common and prefetching after each would mostly waste bandwidth.

**Animation: Where the prefetchers sit (Intel, as documented)**
1. Demand loads flow from the core through L1 and L2 to DRAM. Each miss level is watched by its own prefetch logic.
2. The IP-based stride prefetcher (IP: instruction pointer, the running instruction's address) keys on the load instruction's address, so it can spot a stride per load even when several loads interleave. Intel notes it uses only the low 8 bits of that address.
3. The L2 streamer and data prefetch logic (DPL) fetch from DRAM into L2. On Intel Core they trigger only for normal write-back memory and stay inside one 4 KB page. L1 prefetches and software prefetches can trigger them too.

A page is the unit, 4 KB by default on x86, in which the operating system maps a program's virtual addresses to physical memory. A page fault is the trap the processor takes when the page being touched is not mapped or has been moved out to disk. Classic prefetchers do not cross page boundaries. Intel's manual states its hardware prefetcher will not prefetch across a 4 KB page boundary; a demand load must touch the new page first. Drepper gives the reason: the next virtual page might be unmapped or swapped out, and a prefetch that caused a page fault would be a fault the program never asked for. So every new page costs at least one ordinary miss before the prefetcher can retrain. Newer cores soften this: the same manual describes a next-page prefetcher, and on Redwood Cove, the performance core of Intel's Core Ultra Meteor Lake chips, the LLC page prefetcher fetches two pages ahead, so measure on your target.

**Animation: A stream through two pages (simplified to 8 lines per page)**
1. The loop reads line A0: a miss. One miss is not a pattern, so nothing else is fetched. (Simplified: a real 4 KB page holds 64 lines, not 8.)
2. A1 also misses. Two misses to consecutive lines: the prefetcher now has a pattern and starts requesting ahead.
3. Steady state: the prefetcher stays ahead (Intel describes two lines ahead for its last-level prefetcher). Loads of A2 to A5 find their lines already arriving.
4. At A7 the next lines B0 and B1 are on a different page. The prefetcher stops at the boundary instead of risking a fault.
5. B0 and B1 are ordinary misses again; only after them does the prefetcher retrain and run ahead to B2 and B3. Every page pays this startup cost.

**Predict:** You loop over an array of 4096-byte records and read only one 8-byte field from each. Will the hardware prefetcher hide the misses once the array is much bigger than the caches?

*Answer:* **Mostly no.** Each access lands on a new 4 KB page, and the classic stream and stride prefetchers never cross a page, so there is never a second miss on the same page to train on. Intel adds that constant strides only work when the stride is under half the prefetcher's trigger distance (the largest gap between two successive misses that it still treats as one pattern), and Drepper cites a stride-detection window of about 512 bytes as common. Fix the layout instead: put the hot field of every record into its own dense array.

Two more documented costs. First, a startup penalty: the prefetcher needs a couple of misses before it starts, which hurts short arrays. Second, it overshoots: it requests lines past the end of an array that are never used, wasting bandwidth. And it mostly recognizes linear patterns; Drepper (2007) notes prefetch units then did not attempt non-linear ones, which are usually random anyway. Newer cores add a few special cases, such as Redwood Cove's array-of-pointers prefetcher.

> **warn:** Hardware prefetching is not free: every useless prefetch costs memory bandwidth and can evict a line you still needed. That is how it can make a random walk slower than raw memory latency. Drepper describes Intel's model-specific register switch (a model-specific register is a control register whose meaning varies by processor model and which only the operating system can write) for disabling it (bit 9 of IA32_MISC_ENABLE on many processors of that time) for workloads that measurably suffer.

**Quiz:** You process particles in a loop and read only `x`, `y`, `z` of each. Which layout gives the hardware prefetcher the easiest job once the data exceeds the caches?
A. An array of 256-byte particle structs, reading three fields per struct
B. Separate dense arrays `x[]`, `y[]`, `z[]`
C. A linked list of particle structs allocated in loop order
D. A hash map from particle id to struct

*Answer:* B. Separate dense arrays `x[]`, `y[]`, `z[]`. Dense arrays give three unit-stride streams where every byte fetched is used. The 256-byte structs also form a stride, but each 64-byte line fetched carries only the three fields you read (24 bytes if they are doubles), so most bytes moved are wasted. The list and hash map add dependent or scattered addresses.

**Quiz:** A loop reads two cache lines sequentially, then jumps to a random place and reads two lines again, and so on. Why does the hardware prefetcher help very little here?
A. Prefetchers only work on writes
B. The prefetcher requires 64 consecutive lines before starting
C. Random jumps disable the cache
D. After the two misses that train it, the stream ends, so its predictions point at lines that will never be read

*Answer:* D. After the two misses that train it, the stream ends, so its predictions point at lines that will never be read. Training takes about two misses, and by then this short run is over. The prefetcher's guesses past the end become wasted bandwidth, the same overshoot Intel's manual warns about for short arrays.

## Lesson 5: Measure it: latency, misses in flight and bandwidth on your machine

Little's law needs three numbers: latency $L$, lines in flight $C$, bandwidth $B$. This lab measures all three on one machine, an ARM processor with 128-byte cache lines that other jobs were sharing, so every timing here is a median of 3 runs and comparisons are made as ratios.

Latency you already have: the *Cache hierarchy* course's pointer-chase lab, one random cycle with one node per line, measured about 113 ns per hop at 256 MB. Now a tiny twist. Walk two separate random cycles in the same loop: one hop on chain A, one hop on chain B. Neither load depends on the other, so the two misses overlap and the loop should do 2 hops per 113 ns. With $k$ chains, ns per hop should fall like $L / k$ until the core runs out of miss slots. Where it stops falling tells you $C$.

```
// mlp.c: k random chains walked together, 256 MB in total
// cc -O2 mlp.c -o mlp && ./mlp 128    (argument: cache line size)
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
static double ns(void) { struct timespec t;
  clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec * 1e9 + t.tv_nsec; }
int main(int argc, char **argv) {
  size_t line = atoi(argv[1]), n = (256u << 20) / line;
  char *mem = aligned_alloc(4096, n * line);
  size_t *q = malloc(n * sizeof *q), ks[] = {1,2,4,8,12,16,24,32,48,64};
  for (int t = 0; t < 10; t++) {
    size_t k = ks[t], m = n / k; void *p[64];
    for (size_t c = 0; c < k; c++) {      // chain c: Sattolo cycle on its slice
      size_t *s = q + c * m;
      for (size_t i = 0; i < m; i++) s[i] = c * m + i;
      for (size_t i = m - 1; i > 0; i--) {
        size_t j = rand() % i, x = s[i]; s[i] = s[j]; s[j] = x; }
      for (size_t i = 0; i < m; i++)
        *(void **)(mem + (c * m + i) * line) = mem + s[i] * line;
      p[c] = mem + c * m * line;
    }
    size_t rounds = (1u << 23) / k;       // same total hops for every k
    for (size_t r = 0; r < rounds; r++)   // warm-up
      for (size_t c = 0; c < k; c++) p[c] = *(void **)p[c];
    double t0 = ns();
    for (size_t r = 0; r < rounds; r++)   // k independent loads per round
      for (size_t c = 0; c < k; c++) p[c] = *(void **)p[c];
    double el = ns() - t0; size_t x = 0;
    for (size_t c = 0; c < k; c++) x ^= (size_t)p[c];
    printf("k=%2zu %6.2f ns/hop %6.1f ns/round (%zx)\n",
           k, el / (rounds * k), el / rounds, x & 0xf);
  }
}
```
*The k-chain lab, extending the Cache hierarchy course's harness. Each chain is its own Sattolo cycle inside its own slice, so the total working set stays 256 MB for every k.*

Design notes. All chains together always cover the same 256 MB, so only the overlap changes with $k$, not the cache behavior. Every $k$ runs the same total number of hops. The `p[c]` array lives in registers or the stack, which hits L1, so its cost is small next to a memory miss. Warm-up, repetition and when a difference is real are the *Microbenchmarking pitfalls* course's job; this harness is deliberately minimal. Algorithmica's memory-level parallelism chapter runs the same experiment.

```
$ cc -O2 mlp.c -o mlp && ./mlp 128
k= 1 112.88 ns/hop  112.9 ns/round (0)
k= 2  57.30 ns/hop  114.6 ns/round (0)
k= 4  29.62 ns/hop  118.5 ns/round (0)
k= 8  15.09 ns/hop  120.7 ns/round (0)
k=12  10.31 ns/hop  123.7 ns/round (0)
k=16   7.87 ns/hop  125.9 ns/round (0)
k=24   6.11 ns/hop  146.7 ns/round (0)
k=32   5.84 ns/hop  186.8 ns/round (0)
k=48   6.07 ns/hop  291.4 ns/round (0)
k=64   6.06 ns/hop  387.9 ns/round (0)
```
*One real run (run 2 of 3), measured on a shared machine. ns/round is the time for one hop on every chain.*

**Animation: ns per hop versus independent chains (ARM processor, median of 3)**
1. One chain: 113 ns per hop, the latency from the Cache hierarchy lab. Without overlap every chain would stay on the flat grey line.
2. Up to 16 chains each doubling halves the cost: 57, 29.6, 15.1, 7.9 ns. The misses really overlap, exactly as Little's law says.
3. From 24 chains on the curve is flat at about 5.9 ns. 113 / 5.84 is about 19: this loop keeps roughly 19 demand misses in flight, and more chains only wait for a slot.
4. Move C to 12 to see a core with fewer miss slots: the knee moves left and the floor rises to 9.4 ns. Algorithmica's x86 machine flattened between 13 and 17.

Reading the plateau: about 19 lines in flight and $128 / 5.84 \approx 21.9$ GB/s from one core's demand misses. Two cautions. Apple does not publish this core's miss-buffer count, so 19 is an effective number inferred from timing, not a hardware spec. And ns per round grows from 113 at $k = 1$ to 126 at $k = 16$ and 187 at $k = 32$: past the limit, extra chains just queue, the loaded latency of the DRAM lesson in miniature. Algorithmica adds a software limit: past about 15 chains its x86 code ran out of registers and spilled chain pointers to memory.

Now bandwidth. STREAM, John McCalpin's benchmark, measures sustainable memory bandwidth with four simple kernels; the **triad** is `a[i] = b[i] + s * c[i]`.

**Predict:** From the k-chain lab, Little's law predicts one core can pull about 21.9 GB/s from memory using demand misses. A single-threaded triad over three 256 MB arrays: will it measure about 22 GB/s, much less, or much more?

*Answer:* **Much more: about 121 GB/s, 5.5 times the prediction.** At 113 ns that needs more than 100 lines in flight, far beyond the 19 the chains found.

The extra concurrency comes from the hardware prefetchers, which run ahead of a sequential stream and issue requests from the cache's own deeper queues, the point of the Little's law lesson's 40 GB/s question. A pointer chase gets none of that help, so it sees only the core's demand slots.

```
// triad.c: cc -O3 triad.c -o triad && ./triad
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#define N (1u << 25)  // 256 MB per array
static double *a, *b, *c, out[18]; static int T, sum;
static double ns(void) { struct timespec t;
  clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec * 1e9 + t.tv_nsec; }
static void *run(void *v) {  // thread v: one chunk
  size_t id = (size_t)v, lo = N / T * id, hi = N / T * (id + 1);
  if (!sum) for (size_t i = lo; i < hi; i++) a[i] = b[i] + 3.0 * c[i];
  else { double x[8] = {0};  // 8 sums: no add chain
    for (size_t i = lo; i + 8 <= hi; i += 8)
      for (int j = 0; j < 8; j++) x[j] += b[i + j];
    for (int j = 0; j < 8; j++) out[id] += x[j]; }
  return 0;
}
static int up(const void *x, const void *y) {
  return *(double *)x > *(double *)y ? 1 : -1; }
int main(void) {
  a = malloc(N * 8); b = malloc(N * 8); c = malloc(N * 8);
  for (size_t i = 0; i < N; i++) { a[i] = 0; b[i] = 1; c[i] = 2; }
  int ts[] = {1, 2, 4, 6, 8, 12, 18};
  for (sum = 0; sum < 2; sum++) for (int k = 0; k < 7; k++) {
    T = ts[k]; double t[11]; pthread_t th[18];
    for (int r = 0; r < 11; r++) {
      double t0 = ns();
      for (size_t i = 0; i < T; i++) pthread_create(&th[i], 0, run, (void *)i);
      for (int i = 0; i < T; i++) pthread_join(th[i], 0);
      t[r] = ns() - t0;
    }
    qsort(t, 11, sizeof *t, up);  // STREAM bytes: triad 24, sum 8
    printf("%s T=%2d %6.1f GB/s\n", sum ? "sum  " : "triad", T,
           (sum ? 8.0 : 24.0) * N / t[5]);  // median of 11
  }
  printf("check %.0f %.0f\n", a[N / 2], out[0]);
}
```
*The bandwidth lab: triad and a read-only sum on 1 to 18 threads, each array 256 MB. Threads are not pinned (macOS does not offer it), so where they run is up to the scheduler.*

Counting bytes correctly matters as much as timing. STREAM counts only what the program asks for: the triad reads `b` and `c` and writes `a`, 24 bytes per element. The STREAM site warns that hardware may move more: most caches **write-allocate**, reading a line before a store overwrites it (a read for ownership, covered in the last lesson), which would make the hardware traffic 32 bytes per element. Streaming stores, which write whole lines without reading them first (also the last lesson), remove it. STREAM's rule is that each array must be at least 4 times all last-level caches combined; 256 MB is far beyond this chip's caches.

A first version of the sum kernel added into one variable and measured only 16 GB/s: every add waited for the one before, so the loop was bound by add latency, not memory. Eight accumulators fixed it. Spotting that kind of trap is the *Microbenchmarking pitfalls* course's subject.

**Animation: Measured bandwidth by thread count (median of 3 runs)**
1. Triad, STREAM byte count. One thread reaches 121 GB/s, 40% of the published 307 GB/s. Adding threads helps, unevenly (likely where the scheduler put them), up to 238 GB/s with all 18 cores.
2. Read-only sum: 82 GB/s on one thread, 225 GB/s on 18. Neither kernel reaches the peak, which is shared with the GPU and, as the DRAM lesson showed, never fully reachable.
3. If every triad store also read its line, the 18-thread run would really have moved 238 x 4/3 = 317 GB/s, more than the published peak. That suggests this core skips the read for whole-line overwrites. No counters were read here, so treat it as an inference.

Spread across runs was small for the triad: 120 to 128 GB/s on one thread and 237 to 240 GB/s on 18. Middle thread counts are less stable: rerunning 4 threads gave anywhere from about 150 to 230 GB/s, and the DRAM lesson's four loaders moved about 250, so read those bars as one sample of a placement-dependent number. The shape matches the prediction of the Little's law lesson: one thread gets a large share but not all of the memory system, and more cores add miss slots until the memory system itself saturates.

On a Linux x86 server, Intel MLC does this whole lesson in one tool: `--idle_latency`, `--loaded_latency` and `--max_bandwidth`. Its documentation notes it disables the hardware prefetchers while measuring latency, or falls back to random access when it cannot. To see *why* a loop is slow (misses per instruction, fill-buffer occupancy, prefetch accuracy) read hardware counters: the *Hardware performance counters* course covers which events and how.

> **key:** **Measure all three numbers before reasoning about memory:** latency with one random chain, concurrency with k interleaved chains, bandwidth with a STREAM-style kernel on 1 and all threads. Count the bytes the way STREAM does, and remember the hardware may move more.

**Quiz:** On another machine the k-chain curve starts at 80 ns per hop and flattens at 12 chains (64-byte lines). Using Little's law, what is the core's effective concurrency and its bandwidth bound for demand misses?
A. 80 lines and 64 GB/s
B. 12 lines and 9.6 GB/s
C. 12 lines and 0.8 GB/s
D. 6.7 lines and 5.3 GB/s

*Answer:* B. 12 lines and 9.6 GB/s. The curve flattens where adding chains no longer adds overlap, so $C \approx 12$. Then $B = 12 \times 64 / 80 = 9.6$ GB/s. A sequential stream can still beat this with prefetcher help, as the triad did here.

**Quiz:** A triad over arrays of $2^{27}$ doubles takes 0.1 s. What bandwidth does STREAM report, and what would the hardware traffic be if every store write-allocated?
A. 10.7 GB/s and 10.7 GB/s
B. 32.2 GB/s and 24.2 GB/s
C. 1.3 GB/s and 1.7 GB/s
D. 32.2 GB/s and 42.9 GB/s

*Answer:* D. 32.2 GB/s and 42.9 GB/s. STREAM counts 24 bytes per element: $24 \times 2^{27} / 0.1 \approx 32.2$ GB/s. A write-allocate adds a 64-bit read of `a` per element, 32 bytes: 42.9 GB/s. Comparing either number with peak needs to say which count it is.

## Lesson 6: Software prefetch: distance, hints and the kernel's lesson

When the pattern is irregular but you can compute future addresses, you can issue the prefetch yourself. GCC and Clang expose `__builtin_prefetch(addr, rw, locality)`. `rw` is 0 for a read (the default), 1 for a write, or 2 for a shared read in recent GCC. `locality` runs from 0 (no temporal locality, no need to keep it) to 3 (keep it in all cache levels, the default). If the target has prefetch instructions GCC emits them; otherwise it emits nothing.

On x86 the intrinsic (a built-in function the compiler turns directly into one machine instruction) `_mm_prefetch(p, hint)` maps to `prefetcht0`, `prefetcht1`, `prefetcht2` and `prefetchnta`. In these names T means temporal, data you expect to reuse, and the digit roughly says how close to the core to keep it, 0 being closest. NTA stands for non-temporal with respect to all cache levels: data you will use once, so it should disturb the caches as little as possible. Intel's table for Skylake: T0 fills L1 and L2, T1 and T2 fill L2 but not L1, NTA fills L1 but not L2. Intel stresses these hints are implementation specific, so measure on your target.

A prefetch is only a hint. It does not change program results, and GCC documents that it does not fault on an invalid address. It still has a cost: Intel says a prefetch to an unmapped address, such as NULL, can cause long delays.

The key tuning knob is the **prefetch distance** $d$: how many iterations ahead you prefetch. Too short and the data is still in flight when you need it. Too long and it may be evicted before use. If one iteration takes $W$ cycles of work and a miss takes $L$ cycles, the prefetch must be issued at least $L$ cycles early. In $d$ iterations the loop does $d \times W$ cycles of work, so a prefetch issued $d$ iterations ahead is early enough when $d \times W$ is at least $L$. Divide by $W$ and round up, because $d$ counts whole iterations: $d$ is at least $L / W$, rounded up. With $L = 300$ and $W = 40$ that is 7.5, so $d = 8$. When $d$ is too small, the loop still keeps $d$ misses overlapping, so it completes at most $d$ lines every $L$ cycles: each iteration takes about $L / d$ cycles, or $W$ if the work takes longer. That gives the second formula.

$$
d \ge \left\lceil \frac{L}{W} \right\rceil, \qquad T_{\text{iter}}(d) \approx \max\!\left(W,\ \frac{L}{d}\right)
$$
*Simplified model: it assumes enough fill buffers for d misses in flight and that prefetched lines are not evicted early.*

**Animation: Time per iteration versus prefetch distance**
1. Model: L = 300 cycles, W = 40. With d = 1 each iteration waits 300 cycles; d = 2 gives 150, d = 4 gives 75. From d = 8 on, the miss is fully hidden and the loop runs at 40 cycles per iteration.
2. Cheaper work per iteration (W = 20) means you must look further ahead: the knee moves to d = 15. Small loop bodies need large distances.
3. Heavy work per iteration (W = 160) hides most of the latency by itself: d = 2 is already enough. Large loop bodies can prefetch just one or two iterations ahead.

Software prefetch shines on **indirect access**, where addresses come from an index array. The hardware prefetcher sees random lines in `table`, but the program can read `idx[i + d]` early because `idx` itself streams sequentially.

**Animation: Prefetching a gather loop with distance 8**
1. Iteration 0. The prefetch requests the table line needed 8 iterations from now. The load of table[idx[0]] itself still misses: nothing prefetched it.
2. Iterations 0 to 7 only warm the pipeline. Their loads miss, but each one also launched a future prefetch, so up to 8 misses overlap.
3. Iteration 8: the line for table[idx[8]] was requested during iteration 0. If 8 iterations take longer than one miss, it has arrived and this load hits.
4. Near the end the guard stops prefetching past the array. Without it, idx[i + D] would read beyond idx: the prefetch never faults, but that out-of-bounds read of idx is ordinary code and can fault.

> **tip:** GCC's docs make the subtle point in the last scene: the prefetch instruction never faults, but the **address expression** is ordinary code. Prefetching `p->next` is safe even if `p->next` is garbage; evaluating it when `p` itself is invalid crashes.

Linked lists are the hard case: to prefetch the node 5 hops ahead you must already have walked there. Drepper's test could prefetch 5 list elements ahead (each node took about 160 cycles of work, and by Drepper's count two cache lines had to be prefetched per node). Beyond the 512 KB L2, prefetching saved 50 to 60 cycles per node, up to 8%, and cost nothing measurable when the data fit in cache.

The Linux kernel learned the other side. Its list macros prefetched `pos->next` on every step. In 2011 Linus Torvalds found those prefetches at the top of a kernel-build profile; Ingo Molnar measured about a 0.5% loss and about 20 cycles for each prefetch of the NULL pointer that ends a list. The hardware prefetcher was already issuing about the same number of prefetches, so the prefetches were removed from the list traversals.

You will also meet prefetches you did not write. GCC's `-fprefetch-loop-arrays` asks the compiler to insert prefetch instructions in loops over large arrays, where the target supports them. GCC's manual is blunt about it: the option "may generate better or worse code; results are highly dependent on the structure of loops within the source code." The compiler cannot know your miss latency or how much the hardware prefetcher already covers, so treat it like a hand-written prefetch: something to measure, not to assume.

> **key:** **Rule:** add a software prefetch only where profiling shows misses, one site at a time. Then run the same input with and without it and compare time, cycles and last-level cache misses: keep it only if misses or stall cycles fall and the time improves. Which counter events to read, and how, is the *Hardware performance counters* course's job. Drepper and the kernel developers reached the same conclusion from opposite results.

**Quiz:** A loop does about 30 cycles of work per iteration and each miss costs about 250 cycles. Using the simple model, what is the smallest prefetch distance that hides the miss?
A. 1
B. 8
C. 9
D. 250

*Answer:* C. 9. $d \ge \lceil 250 / 30 \rceil = \lceil 8.33 \rceil = 9$. With d = 8 the prefetch is issued only 240 cycles ahead, 10 cycles short, so the miss is not fully hidden: the model gives $\max(30, 250/8) = 31.25$ cycles per iteration instead of 30.

**Quiz:** Spot the problem: `for (p = head; p; p = p->next) { __builtin_prefetch(p->next); work(p); }` on a list of 3 nodes that is walked millions of times.
A. It can crash when p->next is NULL
B. The prefetch needs locality 0 to be legal
C. Nothing: the hardware ignores prefetches of NULL at no cost
D. Distance 1 is too short to hide a miss behind `work`, and on every walk the last prefetch targets NULL, which Intel says can cause long delays

*Answer:* D. Distance 1 is too short to hide a miss behind `work`, and on every walk the last prefetch targets NULL, which Intel says can cause long delays. This is the kernel's list pattern. A prefetch never faults, so there is no crash, but one hop ahead hides little latency on a short list, and the NULL prefetch at the end of every walk was measured at about 20 cycles. The kernel removed these prefetches.

## Lesson 7: Pointer-heavy code: batching and interleaving independent lookups

A pointer chase is latency-bound because each address comes out of the previous load. But real pointer-heavy code rarely does just one lookup. A database hash join probes a hash table once per row; an index join searches a sorted array once per key. Each probe is a short chain of dependent misses, yet *different probes do not depend on each other*.

Tiny example: four probes into a big hash table, each needing two dependent misses (the bucket, then the node it points to). Done one after another that is 8 misses in a row. Done together, the four bucket misses can overlap, then the four node misses: 2 miss times instead of 8. This lesson shows the three standard ways to get that overlap.

**Animation: Four probes, two dependent misses each (model, 80 ns per miss)**
1. One probe at a time: bucket miss, then node miss, then the next probe. 8 misses in a row take 640 ns, 160 ns per probe (simplified: assumes the core does not overlap probes on its own).
2. Grouped: stage 1 hashes all four keys and prefetches the four buckets; stage 2 reads them and prefetches the four nodes. Each probe's two misses still run in order, but probes overlap: done at 166 ns.

**Group prefetching** comes from Chen, Ailamaki, Gibbons and Mowry (ICDE 2004), who found the standard GRACE hash join (the partition-then-join algorithm of disk-based databases: split both tables by hash into pieces that fit in memory, then join piece by piece) spending over 73% of its user time stalled on cache misses. Take $G$ probes at a time and split the probe code into **stages** at each dependent memory access. Each stage does its step for all $G$ probes and issues a prefetch for the next stage's address. In the paper's words, the dependent memory operations of one probe still run one after another, but those of different probes now overlap.

The model: with $m$ dependent misses per probe and latency $L$, a group costs about $m$ miss times as long as $G$ misses fit in flight, so each probe costs about $mL/G$. Past the core's concurrency $C$, a stage needs more than one miss time and the cost per probe stops falling at $mL/C$.

$$
T_{\text{probe}}(G) \approx \max\!\left(\frac{mL}{G},\ \frac{mL}{C}\right)
$$
*Simplified model: ignores compute and the stall when one group ends and the next begins. m dependent misses per probe, latency L, C lines in flight.*

**Animation: Model cost per probe versus group size**
1. Model machine: 80 ns, 16 fill buffers, 2 misses per probe. G = 1 costs 160 ns; G = 8 costs 20 ns; from G = 16 the floor is 10 ns.
2. With the chain lab's numbers (113 ns, about 19 lines in flight) the model floor is 11.9 ns per probe. The measured probes below reach 6.9 ns, so C from one benchmark is an estimate, not a hard limit.

```
struct node { uint64_t key, val, pad[6]; };       // 64 bytes
uint32_t *bucket;      // 32M buckets: index of a node, 128 MB
struct node *nodes;    // 4M nodes, 256 MB

uint64_t grouped(const uint64_t *keys, size_t n, size_t G) {
  uint64_t s = 0; uint32_t h[256], idx[256];
  for (size_t i = 0; i < n; i += G) {
    for (size_t g = 0; g < G; g++) {      // stage 1: hash, prefetch bucket
      h[g] = hash(keys[i + g]); __builtin_prefetch(&bucket[h[g]]);
    }
    for (size_t g = 0; g < G; g++) {      // stage 2: read bucket, prefetch node
      idx[g] = bucket[h[g]]; __builtin_prefetch(&nodes[idx[g]]);
    }
    for (size_t g = 0; g < G; g++)        // stage 3: use the node
      s += work(nodes[idx[g]].val);
  }
  return s;
}
// naive: for (i...) s += work(nodes[bucket[hash(keys[i])]].val);
// work(v): R rounds of v = (v * K) ^ (v >> 29), each needing the last
```
*Group prefetching for a two-miss probe, adapted from the lab program measured below (which keeps the arrays in globals). hash() is a multiplicative hash; the program also times the naive loop and a chained variant.*

**Predict:** Run on the same ARM processor over 4M probes (bucket array 128 MB, nodes 256 MB), with no extra work per probe (R = 0). The naive loop does one probe per iteration. Guess its ns per probe, and how much group prefetching with G = 64 improves it.

*Answer:* **Naive: 7.4 ns per probe**. **Grouped, G = 64: 6.9 ns**. **Almost no gain** (median of 3, shared machine).

7.4 ns for two misses means the naive loop already had about 30 misses in flight, more than the 19 the chain lab found: that 19 was an effective number for one loop, not a hardware maximum. The probes are independent and the loop body is tiny, so the out-of-order core runs ahead into later iterations and starts their misses by itself. Make the next key depend on the last result and the same loop takes 218 ns per probe: two misses back to back, the pure chase.

So when does grouping pay? When the work per probe is large enough that the out-of-order window, the instructions the core can hold while waiting, fills up before it reaches the next probe's loads. Real probe code (comparing keys, following overflow chains, producing output rows) is like that; Chen et al. point to the hash join's dependencies, multiple code paths and randomness as what defeats simple prefetching.

To model it, the lab adds 16 rounds of dependent multiply and xor per probe (R = 16). Now the naive loop takes 46 ns per probe and group prefetching recovers the overlap: 18 ns at G = 16 and 9.2 ns at G = 64, 5 times faster. G = 128 is slightly worse (9.5 ns), a hint of the cache pressure large groups cause.

**Animation: Measured ns per probe on the ARM processor (median of 3 runs)**
1. No extra work (R = 0): the out-of-order core already overlaps independent probes, so grouping changes little, 7.4 to 6.9 ns.
2. 16 rounds of dependent work per probe (R = 16): naive rises to 46 ns because the window fills with one probe's work. Grouping moves many probes' misses ahead of that work: 9.2 ns at G = 64.

Group prefetching still stalls at every group boundary: the last stage of one group waits before the first misses of the next have started. Chen et al.'s second technique, **software-pipelined prefetching**, removes the boundary: every loop iteration runs a different stage for a different probe, a fixed distance apart (the prefetch-distance idea of the software prefetch lesson, applied per stage). In their hash-join study group prefetching was nonetheless 1 to 15% faster, because the join code was too complex to pipeline cleanly, and both schemes sped up the join phase 2.0 to 2.9 times over the baselines.

Both techniques rewrite the code into stages, which is hard to maintain. Psaropoulos, Legler, May and Ailamaki (PVLDB 2017) keep the original code and **interleave with coroutines**: functions that can suspend and later resume where they stopped. Each lookup is a stackless C++ coroutine that issues a prefetch just before the access likely to miss, then suspends; a small scheduler resumes a group of lookups round-robin, so one lookup's miss is covered by the others' work. The same function runs non-interleaved when you pass `interleave = false`.

Switching must be cheap: the paper asks for a few tens of cycles, where an OS thread switch takes several thousand. For binary searches over integer arrays larger than the last-level cache it measured speedups of 2.0 to 2.4 times for coroutines and 2.7 to 3.7 times for group prefetching, whose static schedule has the least overhead.

```
// Pseudocode after Psaropoulos et al., Listing 5: binary search as a coroutine
coroutine lookup(table, size, value, interleave) {
  low = 0
  while size / 2 > 0:
    half = size / 2; probe = low + half
    if interleave:
      prefetch(&table[probe])
      co_await suspend_always()     // let another lookup run meanwhile
    if table[probe] < value: low = probe
    size -= half
  co_return low
}
// Scheduler: start G lookups, then resume them round-robin;
// when one finishes, store its result and start the next value.
```
*Pseudocode, paraphrased from the paper. The prefetch and the suspension are the only additions to an ordinary binary search.*

Where batching cannot help: a single dependent chain, such as one linked-list walk or one tree descent, has nothing to interleave with; the batch must contain independent work. Bigger groups are not always better: once misses no longer stall, Psaropoulos et al. note that more streams can only hurt, through cache conflicts. A related trick for search is to change the layout instead: Khuong and Morin found that for large sorted arrays the fastest combination was the Eytzinger (breadth-first) layout with a branch-free search that explicitly prefetches a node's descendants; the *Branch prediction and branchless code* course covers it.

> **key:** **A pointer chase is slow only if it is alone.** Find independent lookups, then overlap their misses: let the out-of-order core do it when the per-lookup code is short, group prefetching or software pipelining when it is not, coroutines when the code must stay readable. Check the gain by measuring; the core may already be doing it.

**Quiz:** A batch of 8 lookups goes into a 4 GB hash table. Each lookup needs 2 dependent misses (bucket, then node), each 80 ns, and the core has 16 fill buffers. With group prefetching at G = 8, how many misses are in flight per stage and what is the model time per lookup?
A. 8 misses per stage; 2 x 80 ns per batch, so 20 ns per lookup
B. 16 misses per stage; 10 ns per lookup
C. 1 miss per stage; 160 ns per lookup
D. 8 misses per stage; 80 ns per lookup

*Answer:* A. 8 misses per stage; 2 x 80 ns per batch, so 20 ns per lookup. Each stage issues one miss per lookup, 8 in all, which fits in 16 fill buffers, so a stage costs one miss time. Two stages make 160 ns per batch, 20 ns per lookup, against 160 ns per lookup one at a time.

**Quiz:** You add group prefetching to a tight probe loop on a large out-of-order core and see no speedup at all. Which explanation fits best?
A. Group prefetching only works on linked lists
B. The prefetches were compiled away because they cannot fault
C. The probes were already independent and the loop body small, so the core overlapped their misses itself
D. The hash table fits in L1

*Answer:* C. The probes were already independent and the loop body small, so the core overlapped their misses itself. That is the measured R = 0 case: the naive loop already had about 30 misses in flight. Grouping pays when per-probe work fills the out-of-order window, or when each probe depends on the last result and you can restructure so it does not.

## Lesson 8: Bandwidth-bound code: count the bytes, skip the reads

Once enough misses are in flight, a streaming loop hits the other wall: bytes per second. Then the only lever is to **move fewer bytes**: fuse loops that pass over the same data, block loops so data is reused while it is still cached, use narrower types or a structure-of-arrays layout so every fetched byte is used, and for large outputs avoid the extra reads that stores cause. A hidden source of extra bytes is the store. On most cores, writing to normal (write-back) memory first reads the whole line into the cache (the measurement lesson found hints that the ARM processor it measured skips this for whole-line overwrites), called a **read for ownership** (RFO), then modifies it, then later writes it back. Writing a large buffer that you never read still reads it.

**Animation: Memory traffic to copy 1 GB (model)**
1. Ordinary stores: the destination is read before it is overwritten, so a 1 GB copy moves 3 GB. At a model 20 GB/s that is 150 ms.
2. Non-temporal stores write full lines straight to memory with no RFO: 2 GB moved, 100 ms at the same 20 GB/s. A third less time for a bandwidth-bound copy (simplified: ignores other traffic).

**Non-temporal** (streaming) stores, such as `_mm_stream_si128` (the `movntdq` instruction), tell the CPU the data will not be reused soon: non-temporal is the opposite of temporal locality. The si128 means a 128-bit integer value, and movntdq reads as move, non-temporal, double quadword: one 16-byte store. Intel lists two benefits: no RFO bus requests when all 64 bytes of a line are written consecutively and combined into one write, and less eviction of useful cached data.

The rules: write each line completely and back to back so the write-combining buffer (a small buffer that collects stores to one line and sends the finished line to memory as a single 64-byte write) can merge it. These stores are also weakly ordered: other cores may see them in a different order than the program issued them. So issue an `sfence` (store fence, which makes every earlier store visible before any later one) before another thread or device relies on the data.

```
#include <emmintrin.h>

/* Fill one 64-byte line with byte c, bypassing the cache.
   p must be 16-byte aligned; ideally 64-byte aligned. */
void setline(char *p, int c) {
    __m128i v = _mm_set1_epi8((char)c);
    _mm_stream_si128((__m128i *)&p[0],  v);
    _mm_stream_si128((__m128i *)&p[16], v);
    _mm_stream_si128((__m128i *)&p[32], v);
    _mm_stream_si128((__m128i *)&p[48], v);
}
/* After the last line: _mm_sfence(); before publishing the buffer. */
```
*Adapted from Drepper's setbytes example: four back-to-back 16-byte streaming stores fill one whole line, so write combining emits a single 64-byte write with no read.*

**Predict:** Drepper initialized a 3000 by 3000 matrix of 4-byte values (36 MB) four ways: normal or non-temporal stores, walking along rows (sequential) or down columns. Predict which combination is slowest.

*Answer:* Non-temporal stores down columns: 0.160 s (about 225 MB/s). Along rows, non-temporal stores tied normal stores at 0.048 s (750 MB/s). Down columns, normal stores took 0.127 s (283 MB/s), but non-temporal ones could not combine anything: each 4-byte store became its own memory write. Streaming stores pay off only when you write whole lines in order.

**Animation: Drepper: initializing a 36 MB matrix**
1. Normal stores: sequential rows reach 750 MB/s; column order drops to 283 MB/s because consecutive stores land in different cache lines.
2. Non-temporal stores match the cached run in row order thanks to write combining, and fall to 225 MB/s in column order where no combining is possible. (Measured on 2007 hardware; the ratios are the lesson.)

> **warn:** Do not sprinkle streaming stores everywhere. Intel recommends them for memset-style fills larger than about half the last-level cache when the data is not read soon after. On Skylake server it warns that overusing them on smaller blocks evicts lines you need and can hit a per-core limit on non-temporal write bandwidth. On x86, glibc's `memcpy` and `memmove` already switch to non-temporal stores above a size threshold (the `glibc.cpu.x86_non_temporal_threshold` tunable), so hand-written streaming stores are mostly for your own loops.

Can you tell from the code alone whether a loop *should* be bandwidth-bound? Count bytes and work per element. The STREAM triad `a[i] = b[i] + s * c[i]` requests 24 bytes (two 8-byte loads, one 8-byte store) for 2 flops (floating-point operations: one multiply, one add), and 32 bytes if the store also triggers a read for ownership: at most 1/12 flop per byte. That ratio is the **arithmetic intensity**.

Compare it with the machine. The measurement lesson's single thread moved about 121 GB/s, about 5 G triad elements per second, which is only 10 GFLOP/s, while one 128-bit vector fused multiply-add instruction (a multiply and an add in one instruction, on 2 doubles at once) already does 4 double-precision flops: at the 4.5 GHz of the cache hierarchy lab, even one such instruction per cycle is 18 GFLOP/s. A loop this light is bandwidth-bound on any modern core. The *Roofline model* course turns this comparison into a full model.

Putting the course together: first find which wall you are hitting, then pick the matching fix.

**Animation: Diagnose, then choose the fix**
1. Start from a profile showing memory stalls. The first question is about dependence, not size: does each address come out of the previous load?
2. Yes: a pointer chase is latency-bound. Bandwidth is idle. Shrink and densify nodes, walk several independent chains together, or prefetch when you can know addresses ahead.
3. No, addresses are known: measure achieved bandwidth. Near the DRAM peak means bandwidth-bound: move fewer bytes by fusing loops, blocking for cache, narrowing the data, or streaming large outputs past the cache. Far below means too few misses in flight: unroll, add threads, or software prefetch.

**Quiz:** A single-threaded loop streams through a 4 GB array and achieves 11 GB/s on a server whose memory system delivers 150 GB/s across all cores. Adding software prefetches does not help. What is the most promising next step?
A. Switch to non-temporal stores, since it must be bandwidth-bound
B. Convert the array to a linked list
C. Split the work across several threads so more lines are in flight in total
D. Disable the hardware prefetcher

*Answer:* C. Split the work across several threads so more lines are in flight in total. 11 of 150 GB/s is far from peak, so this is not the bandwidth wall. A single core's concurrency (fill buffers plus L2 queues) caps it, as Little's law predicts; the measurement lesson shows the same shape, with more threads adding bandwidth until the memory system saturates. Non-temporal stores reduce bytes, which matters only near the peak.

**Quiz:** A function zeroes a 256 MB buffer that will be filled with new data by a different stage minutes later. The machine has a 32 MB last-level cache. What does switching from ordinary stores to full-line non-temporal stores mainly save?
A. The read for ownership of every destination line, and the eviction of useful cached data
B. Nothing, because stores never read memory
C. The final sfence
D. Address translation for each page

*Answer:* A. The read for ownership of every destination line, and the eviction of useful cached data. Ordinary stores read each line before overwriting it (RFO), so zeroing moves about twice the bytes. Full-line streaming stores skip that read and avoid flushing the cache with 256 MB of data nobody needs soon. This matches Intel's guidance for fills larger than half the LLC.

## Sources

- [Drepper: What Every Programmer Should Know About Memory (PDF, 2007)](https://www.akkadia.org/drepper/cpumemory.pdf)
- [Drepper: Memory part 2, CPU caches (LWN)](https://lwn.net/Articles/252125/)
- [Drepper: Memory part 5, what programmers can do (LWN)](https://lwn.net/Articles/255364/)
- [Intel 64 and IA-32 Architectures Optimization Reference Manual, Vol. 1](https://cdrdv2.intel.com/v1/dl/getContent/671488)
- [Bailey: Little's Law and High Performance Computing](https://www.davidhbailey.com/dhbpapers/little.pdf)
- [GCC manual: __builtin_prefetch (Other Builtins)](https://gcc.gnu.org/onlinedocs/gcc/Other-Builtins.html)
- [LWN: The problem with prefetch (2011)](https://lwn.net/Articles/444336/)
- [Drepper: Memory part 1, RAM hardware (LWN)](https://lwn.net/Articles/250967/)
- [Kim et al.: A Case for Exploiting Subarray-Level Parallelism (SALP) in DRAM, ISCA 2012](https://users.ece.cmu.edu/~omutlu/pub/salp-dram_isca12.pdf)
- [Ke: Single 32-bit Sub-Channel DDR5 DIMMs (arXiv 2605.08725)](https://arxiv.org/abs/2605.08725)
- [Apple: MacBook Pro technical specifications (M5 Pro memory bandwidth)](https://www.apple.com/macbook-pro/specs/)
- [Algorithmica: Memory-Level Parallelism](https://en.algorithmica.org/hpc/cpu-cache/mlp/)
- [Algorithmica: Memory Bandwidth](https://en.algorithmica.org/hpc/cpu-cache/bandwidth/)
- [McCalpin: STREAM benchmark](https://www.cs.virginia.edu/stream/)
- [STREAM reference: run rules and byte counting](https://www.cs.virginia.edu/stream/ref.html)
- [GCC manual: Optimize Options (-fprefetch-loop-arrays)](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- [Chen, Ailamaki, Gibbons, Mowry: Improving Hash Join Performance through Prefetching (ICDE 2004)](https://www.cs.cmu.edu/~chensm/papers/hashjoin_icde04.pdf)
- [Psaropoulos et al.: Interleaving with Coroutines (PVLDB 11(2), 2017)](https://www.vldb.org/pvldb/vol11/p230-psaropoulos.pdf)
- [Khuong and Morin: Array Layouts for Comparison-Based Searching (arXiv 1509.05053)](https://arxiv.org/abs/1509.05053)
