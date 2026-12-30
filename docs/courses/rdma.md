# RDMA: kernel-bypass networking with verbs

How RDMA lets a NIC read and write remote memory: queue pairs, registration and keys, connecting with rdma_cm, ordering and recovery, design choices, RoCE at scale, GPUs, and a lab.

Storage, I/O and distributed · Advanced · 14 lessons · about 185 minutes · https://devdump.katkode.com/courses/rdma

Why it matters: RDMA is zero-copy networking done by the NIC.

Prerequisites: [Zero-copy I/O: sendfile, splice and MSG_ZEROCOPY](https://devdump.katkode.com/courses/zero-copy-io.md)

## What you will learn

- Explain which per-message costs of TCP sockets RDMA removes and why the kernel stays on the control path
- Trace a work request from ibv_post_send through doorbell, execution and completion, and spot buffer-reuse bugs
- Compute how a NIC resolves a remote address through a registration, and explain the limits of rkeys as capabilities
- Connect two machines with rdma_cm or a manual exchange, and diagnose GID, MTU and RNR setup failures
- Use SRQs, completion events, fences and the signaling rule correctly, and recover a QP after an error
- Choose between one-sided READs and RPCs for a design, using the round-trip and QP-state arguments of Pilaf, HERD and FaSST
- Explain why RoCEv2 needs PFC, how PFC fails at scale, and how DCQCN and loss-tolerant transports respond
- Explain how GPUDirect RDMA and NCCL use verbs and why GPU-to-NIC topology matters

## Lesson 1: Why sockets cost microseconds and cores, and what RDMA removes

In the zero-copy I/O course you removed user-to-kernel copies with tools like `sendfile` and `splice`. The kernel is still on the data path, though: every send and receive is a system call, the TCP stack runs on a host CPU for every packet, and the receiver usually takes an interrupt and copies bytes out of a kernel buffer into the application's buffer.

NVIDIA's RDMA programming manual puts it bluntly: TCP/IP *requires operating system intervention for every operation*, including buffer copying on both ends, and because TCP is a byte stream the message boundaries are lost on the way.

**Remote Direct Memory Access (RDMA)** changes who does the work. The operating system is used once, to *set up a channel*: create the queues, register memory, connect to the peer. After that the application hands work straight to the network card, and the card runs the transport protocol (segmentation, acknowledgements, retransmission) in hardware and places the data directly into the destination application's memory.

Two words you will see everywhere:

- **Kernel bypass**: the data path (posting work, collecting results) does not enter the kernel.
- **HCA** (host channel adapter) or **RNIC**: an RDMA-capable network card. The InfiniBand name is HCA; this course just says NIC.

Three network families carry RDMA, and lesson 11 compares them: **InfiniBand**, a network built for RDMA with its own cards and switches; **RoCE**, which carries the same protocol over Ethernet; and **iWARP**, which runs RDMA over TCP. The most common way to use them is a **Reliable Connection (RC)**: like a TCP connection, it links exactly two endpoints, numbers every packet with a sequence number, and the receiving card acknowledges what arrived so the sending card can resend what was lost.

**Animation: Who touches a message: TCP versus RDMA**
1. Sockets: App A makes a system call, the kernel runs TCP and copies or pins the data, then the NIC sends it. Every message crosses the kernel twice, once per host.
2. RDMA data path: App A writes a work request the NIC reads directly. NIC B places the bytes in App B's registered buffer by DMA. Neither kernel runs per message.
3. The kernel did not disappear: it ran the control path earlier (open device, register memory, create and connect queues). After setup it is off the data path.

How much does this buy? Microsoft and Mellanox measured it on 40 Gbps NICs when deploying RDMA (the DCQCN paper, SIGCOMM 2015; DCQCN stands for Data Center Quantized Congestion Notification, the congestion control scheme it introduced, which lesson 11 explains). With connections pre-established, warmed up and Nagle disabled (Nagle's algorithm makes TCP hold back a small send until earlier data is acknowledged, so it can be merged into one bigger packet; that saves packets but adds delay, so latency tests turn it off), transferring a 2 KB message took 25.4 µs over TCP, 2.8 µs with RDMA SEND and 1.7 µs with RDMA READ or WRITE. To drive full throughput with 4 MB messages, TCP used over 20% of CPU cycles across all cores; the RDMA client used under 3% and the server almost none.

**Animation: User-level latency of a 2 KB transfer (40 Gbps, unloaded)**
1. Measured averages from the DCQCN paper. TCP is about 15x slower than a one-sided RDMA operation for the same 2 KB.
2. SEND is slower than READ or WRITE because the receiver's NIC must also match the message to a posted receive buffer and report it. Lesson 6 explains these operations.

> **warn:** RDMA is not "the OS is gone". The kernel driver still creates queues, pins and maps memory, and handles errors. What disappears is per-message kernel work. That split between a slow **control path** and a fast **data path** is the design of the whole API.

**Predict:** Client A issues an RDMA READ of 2 KB from server B's memory. How much CPU work does server B's processor do for this request?

*Answer:* Essentially none. The NVIDIA manual says RDMA reads are performed *with no notification whatsoever* to the remote host, and the DCQCN measurements show the RDMA server consuming almost no CPU. NIC B looks up the memory registration, DMAs the bytes out of RAM and sends them back. B's application learns nothing unless the protocol tells it. That is the power of RDMA, and also (as later lessons show) its main programming difficulty.

**Quiz:** You already use `sendfile` so the server never copies file bytes into user space. Which cost does RDMA remove that `sendfile` still pays?
A. Running the transport protocol and a system call on the host CPU for each message
B. The copy from the page cache into a socket buffer
C. The DMA from host memory to the NIC
D. The need to know the destination address

*Answer:* A. Running the transport protocol and a system call on the host CPU for each message. `sendfile` already avoids the user-space copy, and DMA between memory and the NIC happens in both designs. What stays with sockets is the kernel: a system call per operation and the TCP stack running on a CPU per packet. RDMA moves the transport into the NIC and lets the application post work without entering the kernel.

**Quiz:** In an RDMA Reliable Connection, which component retransmits a lost packet?
A. The application, after a timeout
B. The kernel TCP stack on the sender
C. The sender's NIC hardware
D. The network switch

*Answer:* C. The sender's NIC hardware. The NIC implements the transport. For RC the hardware tracks packet sequence numbers and acknowledgements and retries on timeout; only when retries are exhausted does the application see an error completion. There is no TCP stack involved in InfiniBand or RoCE.

## Lesson 2: Queue pairs, work requests and the completion queue

Applications talk to an RDMA NIC through the **verbs** API (the InfiniBand specification describes what a card must do as a list of abstract actions it calls verbs, such as "post send" or "poll completion queue", and the API is named after them), implemented on Linux by `libibverbs` in the rdma-core project. Three objects carry all traffic:

- **Queue pair (QP)**: a send queue plus a receive queue. The manual calls it roughly equivalent to a socket.
- **Work request (WR)**: one operation you post, such as "send these 64 bytes". `ibv_post_send` posts to the send queue, `ibv_post_recv` to the receive queue.
- **Completion queue (CQ)**: a FIFO of **completion queue entries (CQEs)**, one per finished WR, successful or not. Many QPs may share one CQ.

Posting does not enter the kernel. The library writes a **work queue element (WQE)**, the NIC's own format of your WR, into a ring buffer in host memory, then writes to a NIC register mapped into the process (a memory-mapped I/O, or MMIO, write called a **doorbell**). The NIC fetches the WQE by DMA, executes it, and DMAs a CQE (completion queue entry) into the CQ. `ibv_poll_cq` just reads that memory: polling is a function call, not a system call.

```
struct ibv_sge sge = { .addr = (uintptr_t)buf, .length = 64, .lkey = mr->lkey };
struct ibv_send_wr wr = {
    .wr_id = 7, .sg_list = &sge, .num_sge = 1,
    .opcode = IBV_WR_SEND, .send_flags = IBV_SEND_SIGNALED };
struct ibv_send_wr *bad;
if (ibv_post_send(qp, &wr, &bad)) die("post");

struct ibv_wc wc;
int n;
do { n = ibv_poll_cq(cq, 1, &wc); } while (n == 0);
if (n < 0 || wc.status != IBV_WC_SUCCESS) die("completion");
/* only now may buf be reused: wc.wr_id == 7 */
```
*Post one signaled SEND and spin until its completion arrives (setup and error handling elided).*

**Animation: One SEND from post to completion**
1. The scatter/gather entry names local memory by address, length and the lkey from its registration (lesson 3).
2. wr_id is your own tag. The NIC never interprets it; it is copied into the matching completion so you know which request finished.
3. ibv_post_send writes a WQE into the send ring and rings the doorbell. It returns as soon as the WQE is queued, long before the bytes leave.
4. Busy-poll the CQ. ibv_poll_cq returns 0 while nothing has completed, so this loop spins in user space.
5. The NIC has the remote acknowledgement and DMAs a CQE. Poll returns 1 and wc carries our wr_id and status.
6. Only after the completion is it safe to overwrite buf. Before this point the NIC may still be reading it by DMA.

> **warn:** The rdma-core man page is explicit: buffers used by a WR may only be reused after the request completes and its completion has been polled. The one exception is `IBV_SEND_INLINE` (SEND and RDMA WRITE only), which copies the payload into the WQE itself, so the buffer is reusable as soon as `ibv_post_send` returns.

A completion costs the NIC a DMA write and costs you a poll. If the QP is created with `sq_sig_all = 0`, only WRs with `IBV_SEND_SIGNALED` produce a send-side CQE. Kalia et al. (Anuj Kalia, Michael Kaminsky and David Andersen, whose 2016 paper Design Guidelines for High Performance RDMA Systems measured these options in depth and is cited throughout this course) call the rest **unsignaled**: they generate no CQE, and the application detects their completion by other, application-specific means. One rule keeps this safe: HERD (lesson 10) states that on a send queue of size S at most S - 1 consecutive WRs can be unsignaled, because a slot is known to be free only when a later signaled WR completes. Lesson 8 shows what goes wrong without it.

The figure below shows four WRs posted to an 8-slot send queue where only two are signaled.

**Animation: Send queue and CQ with signaled and unsignaled WRs**
1. Empty rings. The application owns the producer index of the send queue; the NIC owns the consumer side.
2. Post WRs 1 to 4 in one call (a linked list). WR 2 and WR 4 are signaled, WR 1 and WR 3 are not. One doorbell covers all four.
3. The NIC executes WR 1 and WR 2 in order. Only WR 2 produces a CQE.
4. All four done, two CQEs. A send queue completes in order, so the CQE for wr2 also tells you wr1 has finished. The usual rule: free unsignaled slots and buffers when a later signaled WR completes.

Before a QP can carry traffic it walks a state machine with `ibv_modify_qp`: **RESET** to **INIT** to **RTR** (ready to receive) to **RTS** (ready to send). For a Reliable Connection the man page lists the attributes each step needs. RTR is where the QP learns its peer: the remote QP number, the address (an address vector), the path MTU (maximum transmission unit: the largest packet payload every link on the route can carry) and the starting receive packet sequence number (PSN), so both sides agree which number the first packet carries. The INIT step also takes a partition key index: a partition key is InfiniBand's way of splitting one fabric into isolated groups, much like a VLAN on Ethernet, and two queue pairs can talk only if their keys match. Those values must reach you out of band, for example over a TCP socket, or by using the `rdma_cm` connection manager library. Lesson 5 shows both.

**Animation: Bringing up a Reliable Connection QP**
1. A new QP starts in RESET. It can do nothing yet.
2. INIT sets the port, partition key index and which remote accesses (read, write, atomic) the QP allows. Receives may now be posted but are not processed.
3. RTR needs the remote side's identity, exchanged out of band: destination QP number, address vector, path MTU, receive PSN, plus RC limits for incoming reads and the RNR timer.
4. RTS adds the send PSN, the ACK timeout and the retry counts. Only now can ibv_post_send run. Lesson 8 shows what those timeouts mean.

**Quiz:** This code posts a signaled SEND of `buf`, then immediately does `memcpy(buf, next_msg, 64)` and posts another SEND of `buf`, and only then polls the CQ. What is wrong?
A. Nothing: ibv_post_send copies the payload before it returns
B. The first message may go out containing bytes of next_msg, because the NIC may still be reading buf
C. The second post fails because only one WR may be outstanding
D. The CQ will overflow after two posts

*Answer:* B. The first message may go out containing bytes of next_msg, because the NIC may still be reading buf. Posting only queues a WQE that points at buf; the NIC reads the payload later by DMA. Overwriting buf before the first completion is a race. Either wait for the completion, use a second buffer, or (for small payloads) set IBV_SEND_INLINE so the data is copied into the WQE at post time.

**Quiz:** A program posts receive buffers and sends but never calls `ibv_poll_cq` on a busy CQ. What happens according to the verbs documentation?
A. Old CQEs are silently overwritten and traffic continues
B. The NIC stops sending until the CQ has room, like TCP flow control
C. The kernel enlarges the CQ automatically
D. The CQ overruns: IBV_EVENT_CQ_ERR is raised and the CQ can no longer be used

*Answer:* D. The CQ overruns: IBV_EVENT_CQ_ERR is raised and the CQ can no longer be used. The ibv_poll_cq man page warns that you must consume completions fast enough to avoid overrun; an overrun triggers IBV_EVENT_CQ_ERR and the CQ becomes unusable, and the manual adds that its QPs get a fatal event. Size the CQ for the maximum number of outstanding signaled WRs and receives.

**Quiz:** Your QP is in RTR. Which is true?
A. It can process incoming messages but cannot yet post sends
B. It can post sends but not receive
C. It can do both; RTS only enables atomics
D. It cannot do anything until RTS

*Answer:* A. It can process incoming messages but cannot yet post sends. RTR means ready to receive: receive processing starts at RTR. The transition to RTS adds the send-side parameters (send PSN, timeout, retry counts), after which ibv_post_send works.

## Lesson 3: Memory registration: pinning, translation and keys

A NIC moves data with DMA, which uses physical (bus) addresses. Your program only knows virtual addresses, and the kernel is free to swap a page out or move it. If the NIC is to write into your buffer without asking the kernel each time, three things must be settled in advance: the pages must stay put, the NIC must know where they are, and somebody must decide who may touch them.

That is **memory registration**. The NVIDIA manual describes it: registration *pins* the pages (no swapping, fixed virtual-to-physical mapping), the OS checks permissions, and the virtual-to-physical table is written to the network adapter.

```
struct ibv_pd *pd = ibv_alloc_pd(ctx);
void *buf = aligned_alloc(4096, 1 << 20);           /* 1 MiB */
struct ibv_mr *mr = ibv_reg_mr(pd, buf, 1 << 20,
        IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_REMOTE_WRITE |
        IBV_ACCESS_REMOTE_READ);
if (!mr) die("reg_mr");
/* local work requests use mr->lkey in their ibv_sge;
   send (uintptr_t)buf and mr->rkey to the peer out of band */
```
*Register 1 MiB for local writes and remote read and write. The returned MR carries the two keys.*

`ibv_reg_mr` returns an **MR** (memory region: the registered buffer, as the NIC knows it) with two keys:

- **lkey**: goes in `ibv_sge.lkey` of your own WRs, so the local NIC knows the buffer is registered.
- **rkey**: you send it, together with the buffer's address, to a peer. The peer puts both into `wr.rdma.remote_addr` and `wr.rdma.rkey` of its RDMA READ, WRITE or atomic.

A **protection domain (PD)** groups objects that may work together: a QP can only use MRs from its own PD. Access flags are checked too. If you ask for `IBV_ACCESS_REMOTE_WRITE` or `IBV_ACCESS_REMOTE_ATOMIC`, the man page requires `IBV_ACCESS_LOCAL_WRITE` as well; local read is always enabled.

Concrete example. A buffer of 8 pages (4 KB each) starts at virtual address `0x10000`. A peer issues an RDMA WRITE of 64 bytes to `remote_addr = 0x12100` with our rkey. The NIC checks the rkey and the bounds, then computes the offset `0x12100 - 0x10000 = 0x2100 = 8448` bytes. That is page $8448 / 4096 = 2$ (rounded down) at offset $8448 - 2 \cdot 4096 = 256$, and the NIC writes to that page's physical frame plus 256.

**Animation: How the NIC resolves remote_addr 0x12100**
1. Before registration: 8 virtual pages (hex addresses). Their physical frames are known only to the kernel and could change at any time.
2. ibv_reg_mr pins all 8 pages and writes their frame numbers into the NIC's translation table (frame numbers here are illustrative). The MR now has an lkey and an rkey.
3. An RDMA WRITE arrives for 0x12100. Offset 0x2100 = 8448 bytes, so page index 2, byte 256. The NIC DMAs 64 bytes into frame c19 at offset 256. No host CPU is involved.
4. A WRITE to 0x18000 is past the end of the 32 KB region. The NIC rejects it and the requester gets a remote access error completion. Bounds are enforced in hardware.

> **key:** An (address, rkey) pair is a capability: whoever holds it, on a QP in the same protection domain, can read or write that memory with no further check by your CPU. Grant the narrowest access flags you need, and revoke by deregistering (`ibv_dereg_mr`) or with memory windows, which the manual describes as a cheaper way to grant and revoke remote access dynamically. Lesson 4 tests how far that capability can be trusted on real NICs, and shows memory windows in code.

The NIC cannot hold unlimited translations. The FaRM paper (Microsoft, NSDI 2014) reports that its NICs keep page tables in system memory and use on-NIC memory as a cache, so a miss costs a fetch across PCIe (the bus that connects the NIC to the CPU and main memory; every NIC access to host memory is a transaction over it). With ordinary pages, their 64-byte RDMA read rate dropped by a factor of 4 once more than 16 MB was registered. FaRM's fix was a kernel driver (PhyCo) allocating physically contiguous 2 GB regions so the NIC could use 2 GB pages.

$$
\text{entries} = \frac{\text{region size}}{\text{page size}}, \qquad \frac{2\,\text{GiB}}{4\,\text{KiB}} = 524{,}288, \quad \frac{2\,\text{GiB}}{2\,\text{MiB}} = 1024, \quad \frac{2\,\text{GiB}}{2\,\text{GiB}} = 1
$$
*Entries equal region size divided by page size: 2 GiB over 4 KiB is 524,288, over 2 MiB is 1024, and over 2 GiB is 1. So FaRM's "more than half a million" entries per region dropped to one. 16 MB at 4 KB pages is already 4096 entries.*

**Animation: Translation entries the NIC must cache**
1. For one 2 GiB region: half a million entries with 4 KiB pages, 1024 with 2 MiB huge pages, 1 with 2 GiB pages.
2. FaRM registered up to 100 GiB. With 4 KiB pages that is 26.2 million entries, hopeless for an on-NIC cache; with 2 GiB pages it is 50.

Registration is control-path work: a call into the kernel that walks, pins and maps every page. Systems therefore register big pools up front and carve buffers out of them instead of registering per message. Two newer variants from the same man page are worth knowing: `IBV_ACCESS_ON_DEMAND` creates an on-demand paging MR whose pages need not be pinned in advance, and `ibv_reg_dmabuf_mr` registers memory exported as a dma-buf, which is how device memory such as a GPU's can be registered. Lesson 13 shows how GPU memory is registered that way. One old trap: fork() in a process with registered memory could corrupt data; older kernels need `ibv_fork_init` (or `RDMAV_FORK_SAFE`) before any registration, newer ones copy DMA pages on fork.

**What on-demand paging costs.** An ODP MR skips pinning, so a page the NIC touches may not be mapped yet. Lesokhin et al. ([Page Fault Support for Network Controllers](https://courses.physics.illinois.edu/ece598ms/fa2019/papers/paper254.pdf), ASPLOS 2017) built this on a Mellanox Connect-IB NIC: the NIC raises a *network page fault*, the driver asks the OS for the physical pages, updates the NIC's tables, and the NIC resumes. A minor fault (no disk access) took about 220 µs for a 4 KB message, 90% of it in NIC firmware. On the receive side their firmware sent the sender an RNR NACK (lesson 6), so it paused and retransmitted instead of losing data.

So ODP trades registration time for first-touch latency. It suits huge, sparsely used regions; keep pinned, preregistered pools for hot paths. `ibv_advise_mr` can prefetch an ODP range before the I/O to hide the fault.

**Animation: First touch of an on-demand paging MR (prototype numbers)**
1. Pinned MR: the translation already exists, so the NIC places the data at once. The pinned cost was paid earlier, at registration time.
2. ODP MR, page not present: the NIC raises a fault interrupt and sends an RNR NACK so the sender pauses instead of streaming into a stalled pipeline.
3. The driver gets the physical pages from the OS and updates the NIC's page table. Lesokhin et al. measured about 220 µs for a minor fault when sending 4 KB; this figure assumes a receive-side fault costs about the same.
4. The sender retransmits and the NIC places the data. Later accesses to that page are fast. Numbers are from one prototype; real NICs differ, but a fault is always far slower than a hit.

**Quiz:** A peer's RDMA WRITE targets `remote_addr = 0x15040` in the 8-page region starting at `0x10000` (4 KB pages). Which page index and byte offset does the NIC write?
A. Page 4, offset 0x40
B. Page 5, offset 0x400
C. Page 5, offset 64
D. Page 21, offset 64

*Answer:* C. Page 5, offset 64. Offset = 0x15040 - 0x10000 = 0x5040 = 20544 bytes. 20544 / 4096 = 5 remainder 64. So page index 5 at byte 64 (0x40). Page 21 comes from forgetting to subtract the base.

**Quiz:** `ibv_reg_mr(pd, buf, len, IBV_ACCESS_REMOTE_WRITE)` returns NULL. Most likely cause?
A. Remote write requires IBV_ACCESS_REMOTE_READ
B. The buffer must be registered by the peer, not locally
C. Remote write is only allowed once a QP is in RTS
D. Remote write also requires IBV_ACCESS_LOCAL_WRITE

*Answer:* D. Remote write also requires IBV_ACCESS_LOCAL_WRITE. The ibv_reg_mr man page states that if IBV_ACCESS_REMOTE_WRITE or IBV_ACCESS_REMOTE_ATOMIC is set, IBV_ACCESS_LOCAL_WRITE must be set too. Remote read is independent, and registration does not depend on any QP's state.

**Quiz:** A cache server registers each 4 KB request buffer just before using it and deregisters it after. Throughput is poor. What is the best fix?
A. Use RDMA READ instead of WRITE
B. Register one large pool at startup, preferably on huge pages, and reuse buffers from it
C. Disable the protection domain
D. Use more QPs

*Answer:* B. Register one large pool at startup, preferably on huge pages, and reuse buffers from it. Registration enters the kernel and pins pages, so per-request registration puts the slow control path back on the data path. Registering a pool once fixes that, and large pages keep the NIC's translation cache small (FaRM's lesson).

## Lesson 4: Protecting remote memory: predictable keys and memory windows

Lesson 3 called an (address, rkey) pair a capability: whoever holds it, on a QP in the same protection domain, can read or write that memory with no check by your CPU. This lesson asks how strong that capability is on real NICs, and how to grant and revoke narrower ones with memory windows.

**Where the capability model leaks.** ReDMArk (Rothenberger, Taranov, Perrig and Hoefler, USENIX Security 2021) tested how real NICs generate keys. An rkey travels in plaintext in every READ or WRITE packet, it is not used in any cryptographic computation, and RDMA packets carry no source authentication: anyone who sees or guesses the QP number, the current PSN, an address and an rkey can inject a valid access.

Guessing was easy. Broadcom NICs and Soft-RoCE (Linux's software RoCE driver, lesson 14) stepped each new rkey by 0x100; Mellanox ConnectX-3 NICs (driver mlx4) stepped by 0x100 and, after a deregistration, derived the next key from the freed one (plus 0x80000); ConnectX-4 to 6 keys were random but low in entropy. QP numbers were sequential on every device tested, and the key generator was shared by all processes on a NIC. They also note that librdmacm uses one PD per process by default, so all of its QPs can reach all of its MRs.

**Animation: Why sequential rkeys are a problem (illustrative values)**
1. Six MRs registered back to back on a NIC whose generator steps by 0x100, the pattern ReDMArk found on Broadcom NICs and Soft-RoCE. The starting value here is made up.
2. An attacker who legitimately registers MR 4 and learns its key 1d00 can predict the victim's keys on either side, because the generator is shared across processes.
3. Randomizing breaks the pattern. ReDMArk's software fix preregisters a pool of MRs and hands out a random one, re-pointing it with ibv_rereg_mr; type 2 memory windows let the owner pick the low 8 bits.

**Defences, mechanisms only.** ReDMArk's list, all usable today:

- **Narrow the grant**: one PD per client, so a client's QPs cannot touch other clients' MRs; the narrowest access flags.
- **Type 2 memory windows**: a window is a sub-range of an MR, created with `ibv_alloc_mw`, that is bound to one QP by posting an `IBV_WR_BIND_MW` work request. Only that QP may use its rkey, and the owner chooses the low 8 bits of the key. It is revoked with `IBV_WR_LOCAL_INV` (or the peer's `IBV_WR_SEND_WITH_INV`), so short-lived grants are cheap.
- **Randomize** QP numbers and keys (pools), and use rdma_cm, which picks a random starting PSN.
- **Watch counters** such as `resp_remote_access_errors` for guessing, and filter spoofed packets at the network edge.
- **Encrypt at another layer**: IPsec for RoCE where NICs support it; TLS cannot protect one-sided verbs because no CPU sees the data.

```
void grant_and_revoke(void) {
    /* mr was registered with IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_MW_BIND */
    struct ibv_mw *mw = ibv_alloc_mw(pd, IBV_MW_TYPE_2);
    if (!mw) die("alloc_mw");
    uint32_t key = (mw->rkey & ~0xffu) | random_byte(); /* we pick the low 8 bits */
    struct ibv_send_wr bind = { .wr_id = 10, .opcode = IBV_WR_BIND_MW,
        .send_flags = IBV_SEND_SIGNALED };
    bind.bind_mw.mw = mw; bind.bind_mw.rkey = key;
    bind.bind_mw.bind_info = (struct ibv_mw_bind_info){ .mr = mr,
        .addr = (uintptr_t)pool + 4096, .length = 4096,
        .mw_access_flags = IBV_ACCESS_REMOTE_WRITE };    /* one page, write only */
    struct ibv_send_wr give = { .wr_id = 11, .sg_list = &key_sge, .num_sge = 1,
        .opcode = IBV_WR_SEND };       /* SEND after BIND on one QP is ordered */
    bind.next = &give;
    struct ibv_send_wr *bad;
    ibv_post_send(qp, &bind, &bad);
    /* ... the peer WRITEs into that page with key ... */
    struct ibv_send_wr inv = { .wr_id = 12, .opcode = IBV_WR_LOCAL_INV,
        .send_flags = IBV_SEND_SIGNALED, .invalidate_rkey = key };
    ibv_post_send(qp, &inv, &bad);    /* after its CQE, key is dead */
}
```
*Grant one page by binding a type 2 window, send its key, then revoke it (syntax-checked against stub headers; not run on RDMA hardware).*

**Animation: A worked revoke with a type 2 memory window**
1. The owner posts BIND_MW for one page, then a SEND carrying the new key on the same QP. The bind man page allows this because a send after a bind on one QP is ordered.
2. The peer WRITEs into the page. The NIC checks that the key belongs to this QP's window, that the range fits and that write is allowed.
3. The owner revokes: LOCAL_INV on the key. Once its completion arrives the window is unbound; no deregistration or kernel call was needed.
4. The next WRITE with the old key fails the check. The requester gets IBV_WC_REM_ACCESS_ERR, a remote protection error, and its QP goes to the error state (lesson 8).

> **warn:** A memory window narrows who may use a key, but it does not authenticate packets. ReDMArk points out that an attacker who can inject packets can still impersonate the bound QP. An rkey is a capability only on a network where nobody untrusted can see or forge traffic.

**Quiz:** A server hands each client an (address, rkey) for a 64 KB MR and wants to cut one client off immediately without disturbing the others. Which design makes that cheap?
A. Deregister and re-register the shared MR, then send every remaining client its new key
B. Lower the client's QP timeout so its accesses expire
C. Give each client its own type 2 memory window over the MR, bound to that client's QP, and invalidate just that window
D. Ask the client to stop using the key

*Answer:* C. Give each client its own type 2 memory window over the MR, bound to that client's QP, and invalidate just that window. A type 2 window is bound to one QP and revoked by posting IBV_WR_LOCAL_INV, with no kernel call. Deregistering the MR revokes everyone and is control-path work. A timeout does not revoke anything, and asking politely does not stop a malicious client.

**Quiz:** A team wants to encrypt and authenticate one-sided RDMA WRITEs between RoCE hosts. Which option does ReDMArk describe as workable today?
A. Run TLS on the connection, since it protects any traffic
B. IPsec for RoCE, on NICs that support it
C. Type 2 memory windows, which encrypt the window's contents
D. One protection domain per client

*Answer:* B. IPsec for RoCE, on NICs that support it. Recent NICs such as ConnectX-6 Dx can carry RoCE inside IPsec, which authenticates the end points; IPsec does not apply to InfiniBand. TLS needs a CPU to see the data, which one-sided verbs avoid. Windows and per-client PDs narrow who may use a key but neither encrypts nor authenticates packets.

## Lesson 5: Connecting two machines: rdma_cm and a complete program

Lesson 2 left a promise open: before a QP reaches RTR it must learn its peer's QP number, starting PSN and address, values that "reach you out of band". Lesson 3 added two more for one-sided verbs: the buffer's address and rkey.

The smallest real answer is rdma-core's example `ibv_rc_pingpong`. Each side formats one line, `LID:QPN:PSN:GID` written with `%04x:%06x:%06x:%s`, sends it over an ordinary TCP socket and parses the peer's line. That is the whole exchange: four numbers, then `ibv_modify_qp` to RTR and RTS.

What each side must learn, and why:

- **QP number (QPN)**: which queue pair on the remote NIC the packets are for. The example prints it as 6 hex digits, a 24-bit value.
- **Starting PSN**: the sequence number of the first packet, so the receiver knows what to expect. The example draws a random one with `lrand48() & 0xffffff`.
- **Address**: the port's LID on InfiniBand, or its GID on RoCE (lesson 11 explains both).
- **Path MTU**: both ends must agree; the example defaults to 1024 bytes.
- **For one-sided access**: the buffer's virtual address and rkey.

**Animation: ibv_rc_pingpong: bringing up a connection over TCP**
1. Both sides open the device, create PD, CQ, MR and QP, move the QP to INIT and post receives. Nothing has been exchanged yet.
2. The client connects a TCP socket (default port 18515) and sends its line: LID, QPN, PSN and GID.
3. The server moves its QP to RTR and RTS using the client's values first, and only then replies. So by the time the client knows the server, the server's QP can already receive.
4. The client answers done and closes the socket, then moves its QP to RTR and RTS, and the ping-pong of SENDs begins over RDMA. TCP carried one line each way and nothing else.

Writing that exchange yourself is fine for experiments. The standard tool is **rdma_cm**, the connection manager in librdmacm. Its man page calls the API *based on sockets, but adapted for queue pair semantics*: you name peers by IP address and port, and it finds the RDMA device, resolves the route and runs the connection handshake.

Three details matter. `rdma_resolve_addr` maps the destination IP to a local RDMA device using the routing tables or ARP (on InfiniBand it maps IPs to GIDs, which needs IPoIB, IP over InfiniBand, running on the port). A QP made with `rdma_create_qp` is moved through RESET, INIT, RTR and RTS for you. And `rdma_connect` and `rdma_accept` carry **private_data**, bytes copied to the other side inside the connection messages: the natural place to ship (address, rkey). On InfiniBand the limit is 56 bytes in a connect request and 196 in an accept.

**Animation: rdma_cm event sequence for one connection**
1. The server creates an id, binds an IP address and port, and listens. Like a listening socket, this id never carries data.
2. The client resolves the address, gets ADDR_RESOLVED (its id is now bound to a device), creates its QP, then resolves the route and gets ROUTE_RESOLVED.
3. rdma_connect sends a connection request with the client's private_data. The server gets CONNECT_REQUEST with a brand new id bound to a device, like the socket accept returns.
4. The server creates a QP on the new id, posts receives and calls rdma_accept with its own private_data. Both sides then see ESTABLISHED; their QPs are in RTS.
5. Teardown: rdma_disconnect moves the QP to the error state, which flushes posted WRs to the CQ, and both sides get DISCONNECTED. Simplified: the wire messages are shown as one request and one reply.

**Animation: A complete rdma_cm client, step by step**
1. wait_ev pulls the next event from the channel and insists it is the one expected. Real code would also handle ADDR_ERROR, REJECTED, UNREACHABLE and the rest.
2. An event channel and an id: the id is the socket-like handle. RDMA_PS_TCP selects reliable connected service, an RC QP.
3. Resolve the server's IP address to a local RDMA device. After ADDR_RESOLVED, id->verbs is a device context we can allocate on.
4. PD, CQ and an RC QP made through rdma_create_qp, so librdmacm owns the QP state transitions. Then resolve the route to the server.
5. Register the buffer for remote READ and post one receive before connecting, so the server's first SEND finds a buffer and never triggers RNR.
6. Our (address, rkey) rides in private_data, 16 bytes, well under the 56-byte InfiniBand limit. Read and atomic depths must be nonzero to allow READs.
7. ESTABLISHED arrives with the server's private_data. Copy it before acking: rdma_ack_cm_event frees that buffer.
8. Teardown: disconnect, then destroy the QP first, because the NIC may still hold queued work that uses the MR. Only then deregister the MR, destroy the CQ and free the PD.

```
struct peer_info { uint64_t addr; uint32_t rkey; };
int server(void) {
    struct rdma_event_channel *ec = rdma_create_event_channel();
    struct rdma_cm_id *listen_id; struct rdma_cm_event *ev;
    rdma_create_id(ec, &listen_id, NULL, RDMA_PS_TCP);
    rdma_bind_addr(listen_id, listen_addr);          /* IP address and port */
    rdma_listen(listen_id, 8);
    rdma_get_cm_event(ec, &ev);                      /* CONNECT_REQUEST */
    struct rdma_cm_id *id = ev->id;                  /* new id, bound to a device */
    struct peer_info cli = *(const struct peer_info *)ev->param.conn.private_data;
    rdma_create_qp(id, pd, &qa);                     /* pd, cq made on id->verbs */
    struct ibv_mr *mr = ibv_reg_mr(pd, buf, sizeof buf,
        IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_REMOTE_WRITE);
    struct ibv_sge sge = { (uintptr_t)buf, sizeof buf, mr->lkey };
    struct ibv_recv_wr rwr = { .wr_id = 1, .sg_list = &sge, .num_sge = 1 }, *bad;
    ibv_post_recv(id->qp, &rwr, &bad);               /* before accepting */
    struct peer_info me = { (uintptr_t)buf, mr->rkey };
    struct rdma_conn_param cp = { .private_data = &me, .private_data_len = sizeof me,
        .responder_resources = 1, .initiator_depth = 1, .rnr_retry_count = 7 };
    rdma_accept(id, &cp);
    rdma_ack_cm_event(ev);                           /* only after accept returns */
    rdma_get_cm_event(ec, &ev);                      /* ESTABLISHED */
    rdma_ack_cm_event(ev);
    (void)cli; return 0;
}
```
*The matching server (syntax-checked against stub headers of verbs.h and rdma_cma.h; not run on RDMA hardware).*

> **key:** The NVIDIA manual gives the teardown order: destroy QPs, then CQs, then deregister MRs, then free the PD and close the device. Its own example deregisters the MR before destroying the CQ, as the client above does; those two do not depend on each other. A QP is destroyed before its MRs because the NIC may still be using those MRs for work queued on it. `ibv_dereg_mr` also fails while a memory window is still bound to the MR.

Setup failures and what they look like:

1. **Wrong GID index on RoCE**: NCCL's troubleshooting guide shows it as `ibv_modify_qp failed with error Invalid argument`. The index must name the RoCEv2 GID for the right IP (lesson 11).
2. **MTU**: use the same path MTU on both sides and no more than the port's `active_mtu` from `ibv_devinfo`, which is what perftest (the standard RDMA benchmark suite, lesson 14) uses by default.
3. **Read depths left at zero**: the NVIDIA manual lists `IBV_WC_LOC_QP_OP_ERR` for forgetting `responder_resources` and `initiator_depth` in `rdma_conn_param`.
4. **SEND before the peer posted receives**: the responder answers Receiver Not Ready and the sender backs off and retries (lesson 6). With rdma_cm (on InfiniBand and RoCE) the minimum RNR timer is set to a 655 ms delay, so one early SEND can cost most of a second (kernel users can lower it with `rdma_set_min_rnr_timer()` before connecting or accepting). Post receives before connecting or accepting.
5. **No connection at all**: rdma_cm reports `ADDR_ERROR`, `ROUTE_ERROR`, `UNREACHABLE` or `REJECTED` events instead of an error return.

**Quiz:** A RoCE program that exchanges QP information over TCP fails in `ibv_modify_qp` to RTR with Invalid argument, while the same binary works between two InfiniBand hosts. What is the first thing to check?
A. The QP number was sent in the wrong byte order
B. The CQ is too small
C. RDMA READ needs IBV_ACCESS_REMOTE_READ
D. The GID index: on RoCE it must select a valid GID (normally the RoCEv2 entry for the right IP), because RoCE has no LIDs

*Answer:* D. The GID index: on RoCE it must select a valid GID (normally the RoCEv2 entry for the right IP), because RoCE has no LIDs. On InfiniBand the address vector can use the LID alone. On RoCE the global routing header (GRH, lesson 11) is mandatory and the GID is the address, so a missing or wrong GID index breaks the RTR transition. NCCL documents exactly this error for a wrong GID index.

**Quiz:** In ibv_rc_pingpong the server moves its QP to RTR and RTS before it sends its own QPN and PSN back to the client. What would go wrong if it replied first and connected its QP afterwards?
A. The client's QP could reach RTS and send while the server's QP was still in INIT, so those packets would not be accepted and the client would have to retry or fail
B. Nothing; ordering between the two steps never matters
C. The TCP connection would close
D. The PSNs would no longer match

*Answer:* A. The client's QP could reach RTS and send while the server's QP was still in INIT, so those packets would not be accepted and the client would have to retry or fail. A QP processes incoming packets only from RTR on. Replying only after its own QP is ready guarantees that the client cannot start sending into a QP that is not yet listening. rdma_cm solves the same race inside its handshake.

**Quiz:** A server reads the client's (address, rkey) from `event->param.conn.private_data`, calls `rdma_ack_cm_event(event)`, and then copies the values. Sometimes the key is garbage. Why?
A. private_data is only valid for UD
B. The client must send it in a SEND instead
C. rdma_ack_cm_event frees the private_data buffer, so it must be copied before the ack
D. private_data is limited to 4 bytes

*Answer:* C. rdma_ack_cm_event frees the private_data buffer, so it must be copied before the ack. The rdma_get_cm_event man page says the private_data buffer is deallocated when calling rdma_ack_cm_event. Copy what you need (or call rdma_accept, which must happen before the ack if you pass the event's conn_param) and only then ack.

## Lesson 6: Two-sided SEND versus one-sided READ, WRITE and atomics

Verbs come in two families (Kalia et al. call them messaging verbs and memory verbs):

- **Two-sided**: SEND on one side consumes a RECEIVE posted earlier on the other. The receiver's CPU decides where data lands by posting buffers, and it gets a completion.
- **One-sided**: RDMA WRITE, RDMA READ and atomics name a remote address plus rkey. The remote NIC executes them against registered memory and the remote CPU is not told.

The sequence below runs all three on a Reliable Connection.

**Animation: SEND, WRITE and READ on one RC connection**
1. Two-sided needs preparation: App B posts a receive buffer first. Without it an incoming SEND has nowhere to go.
2. A posts a SEND. NIC B places the payload in the next posted buffer, acknowledges, and both sides get a completion.
3. RDMA WRITE carries remote_addr and rkey. NIC B writes memory and acknowledges. App B is never notified.
4. RDMA READ: NIC B reads the bytes from registered memory and returns them. Again B's CPU is untouched; only A gets a completion.

If a SEND (or a WRITE with immediate) arrives on an RC QP and no receive is posted, the responder returns **Receiver Not Ready (RNR)**. The sender's NIC waits and retries up to `rnr_retry` times (the value 7 means retry forever); if that runs out, the WR completes with `IBV_WC_RNR_RETRY_EXC_ERR`. Keeping enough receives posted is the receiver's job.

The transport you pick limits which verbs exist (rdma-core `ibv_post_send` man page and NVIDIA manual):

- **RC** (Reliable Connected): SEND, WRITE, READ, atomics. One QP talks to exactly one remote QP, in order and acknowledged, much like TCP. Messages up to the device's maximum message size, typically 1 GiB.
- **UC** (Unreliable Connected): SEND and WRITE, no READ or atomics, no retransmission.
- **UD** (Unreliable Datagram): SEND only, each message at most one MTU, but one QP can reach any other UD QP, much like UDP.

**Programming UD.** With no connection, every UD send names its destination. Create one **address handle** per peer with [`ibv_create_ah`](https://man7.org/linux/man-pages/man3/ibv_create_ah.3.html)`(pd, &ah_attr)`: `ah_attr` holds the destination LID, service level and port, plus `is_global = 1` with `grh.dgid` and `grh.sgid_index` when a GRH is needed, as on RoCE (lesson 11). Each send WR then fills `wr.ud.ah`, `wr.ud.remote_qpn` (the destination QP number) and `wr.ud.remote_qkey`, the Q_Key the receiver gave its QP with `IBV_QP_QKEY` in `ibv_modify_qp` (rdma-core's ud_pingpong.c uses 0x11111111 on both sides). On receive, [`ibv_post_recv`](https://man7.org/linux/man-pages/man3/ibv_post_recv.3.html) puts the 40-byte GRH, or 40 undefined bytes if there was none, at the start of every UD buffer, so post `size + 40` bytes and read data at offset 40; `ibv_create_ah_from_wc` builds a reply AH from the completion and that GRH. A UD message is limited to the path MTU: ud_pingpong refuses sizes above `1 << (active_mtu + 7)` bytes.

**Predict:** App B must react when App A's RDMA WRITE lands, but a plain WRITE produces no completion on B. How can B find out?

*Answer:* Two common answers:

1. **WRITE with immediate**: the data is placed as usual, and a 4-byte immediate value is delivered in a completion on B. It consumes one posted receive, just like a SEND.
2. **Poll memory**: B's CPU repeatedly reads a word in the target buffer until it changes. This is how FaRM implements messaging, shown next. It avoids receive posting entirely but costs a polling core and depends on the order in which the NIC writes bytes.

FaRM builds a message channel out of RDMA WRITEs into a ring buffer that lives on the receiver, one ring per sender and receiver pair. Free space is kept zeroed. The receiver polls the word at its head: a non-zero value L means a message of length L has started, and it then polls the message trailer to know the whole message has arrived. The sender keeps a lagging copy of the receiver's head, which the receiver refreshes with an RDMA WRITE only after processing at least half the buffer, so the sender never overwrites unprocessed data.

**Animation: FaRM-style ring: messages by RDMA WRITE plus polling**
1. Simplified 12-slot ring, all zero. The receiver polls slot 0 (its head). The sender writes at its tail, also slot 0.
2. Sender issues one RDMA WRITE: length 3, three payload words, then a trailer marker. The receiver CPU was not involved in placing it.
3. Receiver sees a non-zero head, polls the trailer at slot 4, then processes the message and zeroes the slots so they read as free again.
4. A second message lands at slot 5. The sender's copy of head still says 0 (it lags), which is safe: it only limits how far ahead the sender may write.

> **warn:** Polling the trailer only works if the NIC writes the message in increasing address order. FaRM notes that many NICs, including theirs, guarantee this for RDMA writes but not reads. It is a hardware property, not a verbs promise: registering memory with `IBV_ACCESS_RELAXED_ORDERING` explicitly gives up write-after-write ordering.

Why may the receiving CPU trust what it polls? Two properties combine. First, DMA is cache coherent on FaRM's servers (the paper states it for its hardware platform): the NIC's writes land in the coherent memory system, so the receiver's loads see them without flushing any cache. Second, if the NIC places the message in increasing address order, then by the time the trailer is visible the body before it is too.

On other architectures, or to be portable, put a read barrier between seeing the trailer and reading the body. The Linux [memory-barriers document](https://github.com/torvalds/linux/blob/master/Documentation/memory-barriers.txt) shows exactly this pattern for device rings: read the status word the device wrote, call `dma_rmb()`, and only then read the data; `dma_rmb()` is a kernel primitive, and in user space rdma-core's providers use `udma_from_device_barrier()`, a load barrier on x86 and Arm, for the same step. Lesson 8 covers what the verbs themselves promise about ordering.

**Atomics** (RC only) are fetch-and-add and compare-and-swap on a remote 8-byte word: the NIC returns the old value. They look like a perfect distributed counter, but Kalia et al. (USENIX ATC 2016) found NICs implement them with internal locks and a read-modify-write over PCIe. On ConnectX-3 (a Mellanox NIC model; Connect-IB, below, is a newer one) total atomic throughput stayed at 2.7 million ops/s regardless of how many counters were used (2016 measurements; newer cards differ). A **sequencer** is a service that hands out increasing numbers, for example to order transactions. One built on fetch-and-add reached 2.24 million requests/s, while their sequencer built on remote procedure calls, where the client sends a request message and a server CPU runs code that increments the counter and replies, reached 122 million.

**Animation: Networked sequencer throughput (Kalia et al., Connect-IB)**
1. One-sided atomics bypass the server CPU, yet lose: every request contends for the same NIC-internal lock on one counter.
2. The best design is about 54x faster. The CPU can batch increments in its cache; the NIC cannot. One-sided is not automatically fastest.

**Quiz:** You want one server to accept requests from 10,000 clients with as little NIC state as possible. Which transport fits, and what does it give up?
A. UD: one QP can talk to every client, but only SEND/RECV of at most one MTU per message
B. RC: it supports every verb
C. UC: it is unreliable, so it needs no state
D. UD: it supports RDMA READ without connections

*Answer:* A. UD: one QP can talk to every client, but only SEND/RECV of at most one MTU per message. A connected QP (RC or UC) talks to exactly one peer, so 10,000 clients need 10,000 QPs. A UD QP can exchange datagrams with any UD QP, which is why designs like HERD use it for responses. The price: no RDMA READ/WRITE or atomics, no reliability, and single-MTU messages.

**Quiz:** A key-value store uses RDMA WRITE (no immediate) for requests into a server buffer. The server's CPU never notices new requests. Why?
A. WRITE requires an RNR retry first
B. A plain RDMA WRITE generates no completion or notification on the responder; the server must poll memory or the client must use WRITE with immediate
C. The rkey is wrong
D. WRITE only works on UD

*Answer:* B. A plain RDMA WRITE generates no completion or notification on the responder; the server must poll memory or the client must use WRITE with immediate. One-sided WRITE is invisible to the responder's CPU by design. Either poll a flag or length word in the buffer (FaRM style, relying on in-order placement) or use WRITE with immediate, which consumes a posted receive and produces a CQE.

**Quiz:** Why did the fetch-and-add sequencer lose to an RPC design even though it never touches the server CPU?
A. Atomics are not supported on RC
B. All requests serialize on a lock inside the NIC, held for a PCIe round trip each
C. Atomics use UD and drop packets
D. The CPU is interrupted for each atomic

*Answer:* B. All requests serialize on a lock inside the NIC, held for a PCIe round trip each. Kalia et al. explain that NIC processing units take an internal lock for the target address and do a read-modify-write over PCIe, holding it for hundreds of nanoseconds. One hot counter turns into a serial queue.

## Lesson 7: Receives at scale and waiting for completions without spinning

Picture a server with 1000 clients, each on its own RC QP. A SEND that finds no posted receive triggers Receiver Not Ready (lesson 6), so each receive queue must hold enough buffers for its client's largest burst, say 64 buffers of 4 KiB. That is $1000 \cdot 64 \cdot 4\,\text{KiB} = 250\,\text{MiB}$ of pinned, registered memory, almost all of it idle at any moment because few clients are busy at once.

The fix is to stop giving every QP its own receive ring.

A **shared receive queue (SRQ)** is, in the NVIDIA manual's words, a queue that holds receive WQEs for incoming messages from any RC, UC or UD QP associated with it. You create it in a PD with `ibv_create_srq`, create each QP with `.srq` set, and post buffers with `ibv_post_srq_recv`. A SEND arriving on any of those QPs takes the next buffer from the shared pool.

Size it for the aggregate load rather than the sum of worst cases: 4096 buffers of 4 KiB is 16 MiB. Then arm a **low watermark**: setting `srq_limit` with `ibv_modify_srq` makes the device raise the asynchronous event `IBV_EVENT_SRQ_LIMIT_REACHED` once fewer receives than that remain, so a thread can refill before senders hit RNR. The NVIDIA manual describes the event as the cue to post more receives and re-arm the limit.

**Animation: Registered receive memory for 1000 connections**
1. Per-QP receive queues: 1000 x 64 x 4 KiB = 250 MiB, sized for every client bursting at once.
2. One SRQ sized for the aggregate (4096 buffers, an example choice): 16 MiB. The cost is that one noisy client can drain the shared pool for everyone, which the low watermark helps catch.

```
void setup(void) {
struct ibv_srq_init_attr sa = { .attr = { .max_wr = 4096, .max_sge = 1 } };
struct ibv_srq *srq = ibv_create_srq(pd, &sa);   /* one receive ring for many QPs */
if (!srq) die("create_srq");

struct ibv_qp_init_attr qa = { .send_cq = cq, .recv_cq = cq, .srq = srq,
    .qp_type = IBV_QPT_RC, .cap = { .max_send_wr = 64, .max_send_sge = 1 } };
/* every QP created with .srq = srq takes its receive buffers from the SRQ */

struct ibv_srq_attr lim = { .srq_limit = 512 };   /* low watermark */
if (ibv_modify_srq(srq, &lim, IBV_SRQ_LIMIT)) die("arm limit");
/* when fewer than 512 receives remain, the device raises the asynchronous
   event IBV_EVENT_SRQ_LIMIT_REACHED; refill with ibv_post_srq_recv and re-arm */
(void)qa;
}
```
*Create an SRQ, attach QPs to it, and arm the low watermark (syntax-checked against stub headers; not run on RDMA hardware).*

Two further designs cut per-peer state, and this course only names them: **XRC** (extended reliable connection; rdma-core's QP types `IBV_QPT_XRC_SEND` and `IBV_QPT_XRC_RECV`) and **DCT**, Mellanox's Dynamically Connected Transport, which sets connections up on demand. FaRM expected DCT to solve its QP scaling problem (each connected QP costs NIC state; lesson 9 counts it), but FaSST, an RPC-based transaction system that lesson 10 covers, measured READs over DCT (on 2016 hardware) reaching only 22.9 million requests/s per machine, 55.3% below ordinary RC READs: a DCT QP cannot read from several machines at once, and switching its target costs extra connection packets.

So far every program busy-polled: one core spins in `ibv_poll_cq` whether or not anything arrives. The alternative is to sleep until the NIC signals:

1. `ibv_create_comp_channel` gives a **completion channel**, backed by a file descriptor, and the CQ is created with that channel.
2. `ibv_req_notify_cq` **arms** the CQ: the next new CQE adds an event to the channel. The man page stresses that the request is one-shot.
3. `ibv_get_cq_event` blocks until an event arrives (or use `poll()` on the channel's fd).
4. Every event must be acknowledged with `ibv_ack_cq_events`, which takes a mutex, so the man page suggests acknowledging in batches.

With `solicited_only` set, only receives of messages carrying the solicited bit (and errors) raise events.

> **warn:** Re-arm before you drain, not after. If you poll the CQ empty and then arm it, a CQE that lands between your last poll and the arm raises no event, and you sleep with work waiting. The man page's order is: get the event, ack it, re-arm, then poll until empty. The price is an occasional event that finds the CQ already empty, which the man page tells you to expect.

**Animation: An event-driven completion loop**
1. Arm once before the first wait, so the very first CQE raises an event.
2. Sleep in the kernel until a CQE arrives on an armed CQ. No core spins meanwhile.
3. Acknowledge events in batches of 64: each ack takes a mutex, and destroying the CQ waits until every event has been acked.
4. Re-arm before draining. Any CQE that arrives from here on raises a new event, so nothing can slip through.
5. Drain everything now in the CQ, 16 at a time. If the drain also consumed the entry behind the next event, that event will find the CQ empty, which is harmless.

**Animation: Busy polling, event mode and poll-then-arm (schematic)**
1. Schematic, not measured: a CQE arrives at time 10. The busy-poll core has spun since time 0 and sees it almost at once: lowest latency, one full core burned.
2. Event mode: the core sleeps (free for other work), then pays for an interrupt, a wakeup and a poll before it handles the CQE.
3. Hybrid: poll for a short while after each completion (traffic tends to come in bursts), and arm and sleep only when the CQ stays empty. Latency stays low under load and the core rests when idle.

How much does sleeping cost? FaRM's authors found that using interrupts and blocking could increase RDMA latency by a factor of four, so FaRM pins threads and polls in user space. That is the usual choice for latency-critical servers; event mode suits mostly idle connections, and both `ibv_rc_pingpong -e` and perftest's `-e` flag let you compare the two on your own hardware.

**Quiz:** An event loop does: poll the CQ until it is empty, call `ibv_req_notify_cq`, then block in `ibv_get_cq_event`. Under light traffic it occasionally hangs with completions sitting in the CQ. Why?
A. ibv_get_cq_event must be called twice per CQE
B. The completion channel overflowed
C. CQ events require solicited_only to be set
D. A CQE that arrived after the last poll but before the arm raised no event, because arming only reports CQEs added after it

*Answer:* D. A CQE that arrived after the last poll but before the arm raised no event, because arming only reports CQEs added after it. Notification is one-shot and covers only new CQEs after arming. Draining first and arming second leaves a window in which a completion is neither polled nor signaled. Re-arm first, then drain; tolerate the occasional event that finds the CQ empty.

**Quiz:** A storage target has 2000 RC connections that are mostly idle and receive bursts of small requests. Memory for receive buffers is tight, and request latency of tens of microseconds is acceptable. Which setup fits best?
A. One SRQ sized for aggregate load with a low watermark to trigger refills, and a completion channel so threads sleep when idle
B. Per-QP receive queues of 256 buffers each and a dedicated busy-polling core per QP
C. UD QPs with no receive buffers
D. Unsignaled receives

*Answer:* A. One SRQ sized for aggregate load with a low watermark to trigger refills, and a completion channel so threads sleep when idle. An SRQ removes the per-connection worst-case sizing, the srq_limit event tells you when to refill, and event mode frees the cores while connections are idle. Receives cannot be unsignaled, and UD still needs posted receives.

## Lesson 8: Ordering, fences, timeouts and recovering from errors

App A writes a 4 KB record into B's memory with RDMA WRITE and then wants B to process it. B gets no completion for a WRITE (lesson 6), so A follows it with a small SEND. Could B see the SEND and still read a stale record?

On a Reliable Connection, no. The NVIDIA manual says RC packets are delivered in order, and a send queue executes its WRs in order, so the SEND's data cannot be placed before the WRITE's. The `ibv_reg_mr` man page adds the visibility half: a completion ensures that all data is visible, *including data from prior transfers*. So when B polls the receive CQE for the SEND, the record is already in memory. This "data, then notify" pattern underlies most RDMA protocols. A WRITE completion at the requester means the responder acknowledged the data, not that it is durable: for persistent memory the InfiniBand specification (release 1.5) added RDMA FLUSH and ATOMIC WRITE (rdma-core `ibv_wr_flush` and `ibv_wr_atomic_write`), and the older workaround is a READ after the WRITE.

```
void data_then_notify(void) {
    struct ibv_send_wr note = { .wr_id = 2, .sg_list = &note_sge, .num_sge = 1,
        .opcode = IBV_WR_SEND, .send_flags = IBV_SEND_SIGNALED };
    struct ibv_send_wr data = { .wr_id = 1, .next = &note, .sg_list = &data_sge,
        .num_sge = 1, .opcode = IBV_WR_RDMA_WRITE };      /* unsignaled */
    data.wr.rdma.remote_addr = remote_buf; data.wr.rdma.rkey = remote_rkey;
    struct ibv_send_wr *bad;
    ibv_post_send(qp, &data, &bad);   /* WRITE then SEND, one doorbell */
}
```
*Data then notify: an unsignaled WRITE chained to a signaled SEND in one ibv_post_send call (syntax-checked against stub headers; not run on RDMA hardware).*

Ordering has one important gap: **RDMA READ** (and atomics, which return data the same way). A READ's data comes back in its response, and the NIC may start the next WR on the send queue before that response has fully arrived. The Linux kernel's RDS (Reliable Datagram Sockets, a socket protocol that runs over RDMA) code carries the comment *sometimes you want to put a fence between an RDMA READ and the following SEND*, and its patch discussion cites the InfiniBand specification's warning that a SEND can interfere with a preceding READ of the same memory.

The tool is `IBV_SEND_FENCE`, valid only on RC QPs. The `ibv_wr_post` man page defines it in one line: *do not start this work request until prior work has completed* (`ibv_wr_post` belongs to the extended `ibv_qp_ex` posting API, the one where newer operations are added; `ibv_post_send` takes the same flag). Fence the SEND that depends on a READ, for example one whose payload is the READ's destination buffer, or one that tells the peer it may now overwrite the bytes being read.

**Animation: READ then SEND, without and with a fence (schematic)**
1. Schematic. A posts READ (fetch a record into buf) then SEND (send buf to a third party). The READ request goes out at once; its response takes a while to come back.
2. Without a fence the NIC may start the SEND while the response is still landing, so the SEND can gather buf before it holds the record. Nothing reports an error: the data is just wrong.
3. With IBV_SEND_FENCE on the SEND, it waits until the READ has completed. Cost: the pipeline stalls for one response, so fence only the WRs that truly depend on a READ.

```
void read_then_release(void) {
    struct ibv_send_wr rel = { .wr_id = 4, .sg_list = &note_sge, .num_sge = 1,
        .opcode = IBV_WR_SEND,
        .send_flags = IBV_SEND_SIGNALED | IBV_SEND_FENCE }; /* wait for the READ */
    struct ibv_send_wr rd = { .wr_id = 3, .next = &rel, .sg_list = &rd_sge,
        .num_sge = 1, .opcode = IBV_WR_RDMA_READ };
    rd.wr.rdma.remote_addr = remote_buf; rd.wr.rdma.rkey = remote_rkey;
    struct ibv_send_wr *bad;
    ibv_post_send(qp, &rd, &bad);     /* READ a record, then SEND "slot free" */
}
```
*READ a record, then SEND a release message that must not overtake it (syntax-checked against stub headers; not run on RDMA hardware).*

**Quiz:** A client posts, in one list on an RC QP: RDMA READ of a 64 KB remote record into `buf`, then a SEND whose payload is `buf`, with no flags except signaled. The receiver sometimes gets old bytes. What is the fix?
A. Make the READ signaled
B. Use a UC QP
C. Set IBV_SEND_FENCE on the SEND so it does not start until the READ has completed
D. Post the READ with IBV_SEND_INLINE

*Answer:* C. Set IBV_SEND_FENCE on the SEND so it does not start until the READ has completed. The SEND does not wait for the READ's response unless it is fenced, so it may gather buf before the data arrives. Signaling the READ only produces a CQE; the WR order is unchanged. UC has no READ, and inline applies only to SEND and WRITE payloads.

Unsignaled WRs (lesson 2) rely on ordering too: the CQE of a signaled WR also proves that every earlier WR on that send queue is done, which is how the application frees their slots. That is why lesson 2's rule from HERD (at most S - 1 consecutive unsignaled WRs on a queue of size S) exists. If none is ever signaled, no CQE ever arrives, the application cannot know that any slot is free, and once S WRs are outstanding the queue is full for good. Receive queues cannot be selectively signaled at all: every receive produces a CQE.

**Animation: An unsignaled send queue that can never drain**
1. A 4-slot send queue. The program posts WRs 1 to 4, none signaled. The NIC executes them all, but writes no CQE.
2. The NIC is done, yet nothing tells the application. Its view: 4 outstanding, 0 free. Posting WR 5 fails because the queue is full, forever.
3. The rule: signal at least one WR in every S. With WR 4 signaled, its CQE proves WRs 1 to 4 complete, and all four slots and buffers are reclaimed.

**Timeouts and failure.** On an RC QP, the `timeout` attribute set at RTS is an exponent: the InfiniBand specification defines the ACK timeout as $4.096 \cdot 2^{\text{timeout}}$ µs. The 4.096 µs base unit is 4096 nanoseconds, and each step of the exponent doubles the wait: 4.096 µs times 2 to the 14th, 16,384, is 67.1 ms. NVIDIA's manual recommends `timeout = 14`, `retry_cnt = 7` and `rnr_retry = 7`. NCCL's documentation counts the total wait before an error as timeout times retry_cnt, so 14 and 7 give about 470 ms, and counting the first try as well, 8 timeouts or about 537 ms. If the peer never acknowledges and the retries run out, the WR completes with `IBV_WC_RETRY_EXC_ERR`, and the QP moves to the error state; the manual's recovery path is to modify it back to RESET or destroy and recreate it. FaRM puts it simply: network failures are exposed as a terminated connection.

**Animation: Local ACK timeout: 4.096 µs times 2 to the power timeout**
1. Each step doubles the timeout. timeout = 14 gives 67.1 ms; timeout = 8 gives about 1.05 ms. The value 0 is special: it means wait forever, not 4 µs.
2. Total wait before the error, counted as NCCL's documentation does: timeout times retry_cnt, about 470 ms at timeout 14 and retry_cnt 7 (3.8 s at timeout 17). Simplified: real hardware timing varies.

> **warn:** A short timeout detects dead peers fast but turns a transient congestion spike into a fatal QP error; a long one can stall an application for seconds. Pick it from your fabric's real round-trip and queueing delays, not from habit.

**Recovering after an error.** Once a WR completes with an error status the QP is in the error state, and the NVIDIA manual warns that the remaining completions will all be bad too. Every WR still queued completes with `IBV_WC_WR_FLUSH_ERR`: it never ran, or its result is unknown. The same flush happens when `rdma_disconnect` moves a QP to the error state.

The recovery sequence: (1) treat the first error CQE as the cause; (2) poll until every outstanding WR has come back, flushed or not, and release its buffers; (3) know when you are done, which the Linux kernel's `ib_drain_qp` does by moving the QP to the error state, posting a marker WR on each queue and waiting for its completion, since a marker is flushed last; (4) destroy the QP or modify it to RESET; (5) reconnect, exchange keys again, and resend whatever the protocol cannot prove was applied.

**Animation: A dead peer, flushed WRs and a reconnect**
1. Three WRs are queued. WR 1 goes out and no ACK comes back; the NIC retries after each ACK timeout.
2. Retries exhausted: WR 1 completes with IBV_WC_RETRY_EXC_ERR and the QP enters the error state.
3. WR 2 and WR 3 never ran. They come back as IBV_WC_WR_FLUSH_ERR, followed by the drain marker, so the app knows it has every WR back.
4. The app destroys the QP, builds a new one, reconnects (for example with rdma_cm once B is back) and resends WRs 1 to 3.

```
void on_error(struct ibv_qp *qp, struct ibv_cq *cq) {
    struct ibv_qp_attr a = { .qp_state = IBV_QPS_ERR };
    ibv_modify_qp(qp, &a, IBV_QP_STATE);       /* flush everything still queued */
    struct ibv_send_wr marker = { .wr_id = 0xD0E, .opcode = IBV_WR_RDMA_WRITE,
        .send_flags = IBV_SEND_SIGNALED }, *bad;
    ibv_post_send(qp, &marker, &bad);          /* completes last, as a flush */
    struct ibv_wc wc;
    for (;;) {
        if (ibv_poll_cq(cq, 1, &wc) < 1) continue;
        /* wc.status == IBV_WC_WR_FLUSH_ERR for each WR that never ran:
           release its buffer, remember to resend it if it mattered */
        if (wc.wr_id == 0xD0E) break;          /* everything before it is out */
    }
    ibv_destroy_qp(qp);                        /* or modify to RESET and reuse */
    reconnect();                               /* new QP, new exchange, resend */
}
```
*Drain a failed QP with a marker WR, the same idea as the kernel's ib_drain_qp (syntax-checked against stub headers; not run on RDMA hardware).*

**Quiz:** Your RC QP has `timeout = 14` and `retry_cnt = 7`. A peer machine loses power mid-transfer. What does the sender see, and roughly when?
A. Nothing; the WR stays pending forever
B. An IBV_WC_RETRY_EXC_ERR completion after on the order of half a second, with the QP in an error state
C. An RNR error immediately
D. A TCP reset

*Answer:* B. An IBV_WC_RETRY_EXC_ERR completion after on the order of half a second, with the QP in an error state. With no ACKs, the NIC retries after each 67.1 ms timeout; once retry_cnt is exhausted the WR completes with IBV_WC_RETRY_EXC_ERR (about 7 x 67.1 ms = 470 ms, counting the total as timeout times retry_cnt as NCCL's documentation does). RNR is about missing receive buffers on a live peer, not a dead one.

**Quiz:** After a peer reboots, your sender sees one CQE with `IBV_WC_RETRY_EXC_ERR` and then 31 CQEs with `IBV_WC_WR_FLUSH_ERR`. What do the 31 mean, and what should the code do with them?
A. They are 31 more peers that died
B. They mean the CQ overflowed
C. They are duplicates of the first error and can be ignored without bookkeeping
D. They are WRs that were still queued when the QP entered the error state; they did not complete, so release their buffers, then reconnect and resend those that matter

*Answer:* D. They are WRs that were still queued when the QP entered the error state; they did not complete, so release their buffers, then reconnect and resend those that matter. An error moves the QP to the error state and every outstanding WR is flushed back with WR_FLUSH_ERR. None of them is known to have been applied remotely, so the protocol must decide which to resend after reconnecting, and their buffers are now free.

## Lesson 9: Scaling RDMA: NIC caches, QP state and doorbells

Lessons 2 to 8 covered what the verbs do. This lesson counts what they cost inside the NIC, which the design arguments of lesson 10 rely on.

RDMA's raw numbers are easy to lose. Kalia et al. measured the best and worst choices of RDMA options differing by 70x in throughput (on 2016 cards; read the numbers as a guide to the trade-offs, not as current specs). Three hidden resources usually decide the outcome:

1. **NIC caches**: the NIC caches address translations, QP state and WQEs in on-chip SRAM. Every miss is a read across PCIe.
2. **PCIe transactions**: each doorbell, WQE fetch, payload fetch and CQE write is a PCIe transaction with roughly 20 to 26 bytes of header overhead.
3. **Contention inside the NIC**: operations that need cross-QP synchronization, like atomics on one address, serialize.

**QP state.** A connected QP talks to one peer, so the QP count grows with the cluster. FaRM counted QPs per machine for m machines with t threads each: one QP per pair of threads needs $2mt^2$ (FaRM does not explain the 2; one consistent reading is that each of a machine's $t$ threads opens its own connection to each of the $mt$ remote threads and also accepts one from each of them, and every connection needs its own QP at this end); one QP per thread per remote machine needs $2mt$; sharing a QP among q threads needs $2mt/q$. FaRM measured the best q depends on cluster size: sharing reduces NIC state but costs parallelism and locking.

**Animation: QPs per machine: 20 machines, 16 threads each**
1. 2 x 20 x 16 x 16 = 10,240 QPs per machine if every thread connects to every remote thread.
2. One QP from each thread to each remote machine: 2 x 20 x 16 = 640.
3. Four threads share each QP: 640 / 4 = 160. Less QP state to cache, more contention per QP. UD avoids per-peer QPs entirely, at UD's limits.

**Doorbells and WQE size.** There are two ways to hand WQEs to the NIC. With *WQE-by-MMIO* (the work queue element itself is sent by memory-mapped I/O) the CPU writes the whole WQE into the NIC's mapped memory, in 64-byte write-combined chunks (the CPU gathers stores into a 64-byte buffer and sends each full buffer as one PCIe write). With a *Doorbell* the CPU writes a small doorbell and the NIC fetches the WQEs by DMA. If you post several WRs at once, one doorbell covers the batch (**Doorbell batching**). For 10 WQEs of 65 bytes on PCIe 3.0, Kalia et al. compute 1800 bytes of PCIe traffic with WQE-by-MMIO versus 1534 with one doorbell, and 20 MMIO writes become 1. Here is how. Each 65-byte WQE spans two 64-byte chunks, and each chunk travels as a PCIe write with a 26-byte header, so MMIO costs 10 times 2 times 90, which is 1800 bytes. With a doorbell, the CPU sends one 8-byte doorbell plus its 26-byte header, 34 bytes, and the NIC reads each WQE from its 128-byte slot, which comes back with a 22-byte completion header: 10 times 150 is 1500, plus 34 is 1534.

$$
T_{\text{MMIO}} = N \left\lceil \tfrac{D}{64} \right\rceil (64 + P_r) = 10 \cdot 2 \cdot 90 = 1800, \qquad T_{\text{db}} = (d + P_r) + N\,(128 + P_c) = 34 + 1500 = 1534
$$
*N = 10 WQEs of D = 65 bytes, PCIe 3.0 request header P_r = 26 B, completion header P_c = 22 B, doorbell d = 8 B; 65-byte WQEs occupy 128-byte slots. From Kalia et al., Appendix A.*

**Animation: PCIe bytes to hand N WQEs (65 B each) to the NIC**
1. At D = 65 the doorbell method moves fewer bytes once N is 2 or more, and needs one MMIO instead of 2N. For N = 1 it costs slightly more (184 versus 180 bytes) plus an extra round of latency.
2. Shrink the WQE to 64 bytes (one cache line): at N = 10, MMIO moves 900 bytes and the doorbell path 784, and the CPU issues 10 MMIOs instead of 1. Simplified: extends the paper's PCIe model to other sizes; real NICs also differ in DMA and MMIO throughput.

Related tricks from the same paper: **inline** small payloads in the WQE (saves the NIC a DMA read of the payload; on Mellanox NICs an RC WRITE WQE is a 36-byte header plus the inlined bytes, so 28 bytes of payload still fit in one 64-byte cache line), use **unsignaled** WRs to skip CQE writes, and keep WQEs to as few cache lines as possible: shrinking a WQE from 129 to 128 bytes cuts MMIOs from 3 to 2.

> **key:** In practice: register big pools on huge pages, keep the number of connected QPs bounded (share, or use UD for fan-out), batch posts behind one doorbell, inline small payloads, signal selectively, avoid hot atomics, and handle error completions by draining and recreating the connection (lesson 8).

**Quiz:** A 64-node cluster with 24 threads per node uses one RC QP between every pair of threads. Using FaRM's formula, how many QPs does each machine hold, and what is the likely symptom?
A. 2 x 64 x 24 = 3072; none, QPs are free
B. 64 x 24 = 1536; the CQ overflows
C. 24 x 24 = 576; RNR errors
D. 2 x 64 x 24 x 24 = 73,728; throughput drops from QP-state cache misses on the NIC

*Answer:* D. 2 x 64 x 24 x 24 = 73,728; throughput drops from QP-state cache misses on the NIC. 2mt squared = 2 x 64 x 576 = 73,728. QP state lives in host memory with the NIC caching it; FaRM saw request rates fall as the cluster grew for exactly this reason. One QP per thread per machine (3072) or sharing among q threads cuts it.

**Quiz:** You post 16 small WRITEs per loop iteration, each with its own `ibv_post_send` call. Which change most directly reduces CPU MMIO work?
A. Make every WR signaled
B. Chain the 16 WRs in one linked list and post them with a single call so one doorbell covers them
C. Use RDMA READ instead
D. Increase the CQ size

*Answer:* B. Chain the 16 WRs in one linked list and post them with a single call so one doorbell covers them. ibv_post_send accepts a linked list of WRs. Posting them together lets the driver ring one doorbell and have the NIC fetch all WQEs by DMA (Doorbell batching), instead of one MMIO sequence per WR. Signaling every WR adds CQE writes instead of removing work.

## Lesson 10: Designing with RDMA: one-sided reads or RPCs?

The central design question of the RDMA literature fits in one example: a client wants the value of key k from a hash table on a server. It can walk the table itself with one-sided READs, never waking the server's CPU. Or it can send a request and let the server's CPU look k up and reply. Count the network round trips, and the work on each side.

Four published systems answer differently. HERD reminds us of the stakes: crossing the network takes roughly 1 to 3 µs, while a memory lookup takes 60 to 120 ns, so every extra round trip costs more than many lookups.

**Pilaf** (Mitchell, Geng and Li, USENIX ATC 2013) went one-sided for reads. A GET is two RDMA READs: first a fixed-size hash table entry, then the variable-size key-value extent it points to. PUTs go to the server CPU as messages, which avoids write races between clients.

The hard part is that the server may be writing while a client reads. Pilaf's answer is *self-verifying* data structures: each entry carries a CRC64 checksum, and each pointer carries a checksum of the data it points to, so a client that reads a half-written entry sees a mismatch and retries. With 3-way cuckoo hashing at 75% fill, a lookup needs 1.6 probes on average and 3 at most. Pilaf served over 1.3 million operations per second (90% GETs) on a single server core. FaRM takes the same path: it stores a version in every cache line of an object, so a READ that races a write sees mismatched versions and retries.

**Animation: One GET, two ways**
1. Pilaf style: READ the hash entry. The server CPU is not involved.
2. Second round trip: READ the extent the entry points to. The client verifies both checksums; on a mismatch (a concurrent PUT) it retries.
3. HERD style: one WRITE (over UC) places the request in the client's slot in server memory. The server CPU, polling that region, sees it.
4. The server replies with a SEND over UD. One round trip in total, paid for with server CPU work.

**HERD** (Kalia, Kaminsky and Andersen, SIGCOMM 2014) made the opposite bet: no READs at all. Clients WRITE requests into per-client regions of server memory, over UC, which generates no ACK packets; the server CPU polls those regions, does the lookup in its own cache, and sends the reply as a SEND over UD, because outbound WRITE performance does not scale with the number of connections. One round trip per request: up to 26 million key-value operations per second with 5 µs average latency, which for small items is similar to native RDMA READ throughput and over 2x that of earlier RDMA key-value systems. HERD also notes that an unsignaled WRITE has about half the latency of a READ, so replacing one READ with two WRITEs costs little.

**FaSST** (OSDI 2016) went further: distributed transactions built only on RPCs over two-sided UD. The argument is QP state. A connected transport needs about $N \cdot T$ QPs per machine for N machines and T threads, which can overflow the NIC's QP cache: as with lesson 3's translations, the NIC caches QP state and a miss costs a PCIe read (lesson 9 counted QPs). Sharing QPs among threads cut per-core READ throughput by up to 5.4x, and FaRM's WRITE-based RPCs with QP sharing became CPU-bound at 5 million requests/s per machine. FaSST's UD RPCs need no QP sharing, reached 40.9 million per machine and were limited by the NIC, not the CPU.

UD gives up reliability, so they measured: about 100 trillion RPC packets over 46 hours with zero lost and about 1500 reordered. FaSST beat FaRM on the TATP benchmark (a read-mostly OLTP workload) by almost 2x on about half the hardware.

**Animation: Per-machine request rate as reported in the FaSST paper**
1. FaRM's one-sided-WRITE RPCs hit a CPU bottleneck at 5 million requests/s per machine once threads share QPs; FaSST's datagram RPCs reach 40.9 million.
2. Raw one-sided READs can be faster still (51.2 M/s on RC in a small cluster that needs no QP sharing), but a scalable connectionless variant, DCT, managed 22.9. Different setups, all from the FaSST paper.

When does one-sided still win? When the remote CPU must not be spent: Pilaf's point was serving reads at low server CPU cost, and a one-sided READ costs the server's processor nothing (lesson 1). And FaSST's own closing argument is that if scalable one-sided RDMA becomes common, the best design is likely a hybrid: RPCs for walking data structures during a transaction, one-sided WRITEs for logging and replication at commit. Remember lesson 6's sequencer too: bypassing the CPU does not help if the NIC serializes the work.

Kalia et al. later took the RPC argument off RDMA entirely: [eRPC](https://www.usenix.org/system/files/nsdi19-kalia.pdf) (NSDI 2019) is a general RPC library over plain UDP on lossy Ethernet without PFC, handling up to 10 million small RPCs per second on one core. It belongs to the kernel-bypass course, which covers it.

> **key:** Count round trips and remote CPU work for your common operation. One-sided READs win when a lookup takes one READ and the server CPU is scarce; RPCs win when a lookup needs several dependent READs, when many peers would need many connected QPs, or when the server must do work anyway.

**Quiz:** A metadata service answers path lookups that need 4 dependent pointer chases in a tree, from 500 client machines. The server has idle cores. Which design fits best?
A. One-sided READs: 4 dependent READs per lookup, one RC QP per client thread
B. RDMA atomics for every node visited
C. RPCs: one request and one reply per lookup, served by the server CPU, over UD or with a small number of connections
D. UC WRITEs with no reply

*Answer:* C. RPCs: one request and one reply per lookup, served by the server CPU, over UD or with a small number of connections. Four dependent READs mean four round trips, plus consistency checks, plus many connected QPs for 500 machines. With spare server cores, a single-round-trip RPC is faster and needs less QP state, which is the HERD and FaSST argument.

**Quiz:** Why does HERD send its responses with SEND over UD rather than RDMA WRITE back to each client?
A. UD supports larger messages than WRITE
B. WRITE cannot carry data to a client
C. Outbound WRITE performance does not scale with the number of connections, while one UD QP can reach every client
D. UD retransmits lost replies

*Answer:* C. Outbound WRITE performance does not scale with the number of connections, while one UD QP can reach every client. HERD measured that outbound WRITEs scale poorly as connections grow, because each needs its own connected QP. A single UD QP can send to any client. UD does not retransmit; HERD accepts that, as FaSST later justified with loss measurements.

**Quiz:** In Pilaf, a client READs a hash entry while the server is in the middle of updating it. How does the client avoid using a torn entry?
A. Each entry carries a CRC64 checksum, so the client detects the mismatch and retries the READ
B. The server locks the entry with an RDMA atomic
C. The NIC refuses READs during writes
D. The client sends an RPC first to pause the server

*Answer:* A. Each entry carries a CRC64 checksum, so the client detects the mismatch and retries the READ. Pilaf's self-verifying data structures checksum each entry and each pointed-to extent. A READ racing with a write fails the check and is retried. No coordination with the server is needed, which keeps GETs one-sided.

## Lesson 11: InfiniBand, RoCEv2 and iWARP: what carries the packets

All three RDMA networks expose the same verbs API; they differ below it.

- **InfiniBand (IB)**: its own switches, link and network layers. The link layer uses hop-by-hop credit-based flow control so switches never drop packets for lack of buffer, and a **subnet manager** assigns addresses (LIDs, local identifiers) and computes routes.
- **RoCEv2** (RDMA over Converged Ethernet): keeps the IB transport, but carries it in UDP over IP over Ethernet. Its UDP destination port is 4791, the port registered for RoCEv2. The IP header allows routing; the UDP header lets switches spread flows across paths with ECMP (equal-cost multi-path) hashing.
- **iWARP**: a stack standardized by the IETF (Internet Engineering Task Force) in RFCs, its numbered standards documents. RDMAP, the RDMA Protocol (RFC 5040), runs on DDP, Direct Data Placement (RFC 5041), which runs on MPA framing over TCP; MPA marks message boundaries inside the TCP byte stream. Remote buffers are named by a Steering Tag (STag), the counterpart of an rkey.

ECMP hashing works like this: a switch with several equally short routes to a destination hashes each packet's header fields (addresses and ports) to pick one, so all packets of one flow take the same path while different flows spread out. The UDP source port gives RoCEv2 a field to vary per flow.

**Addresses: LID and GID.** To connect you must name the peer's port, and the two fabrics name it differently.

- **LID** (local identifier): a 16-bit address the subnet manager assigns to each InfiniBand port, unique only within one subnet.
- **GID** (global identifier): a 128-bit identifier in IPv6 format, carried in the global routing header (GRH). On RoCE the GRH is mandatory and there are no LIDs, so the GID *is* the address.

On RoCE the kernel builds each port's GID table from the IP addresses of the Ethernet interface: an IPv4 address becomes an IPv4-mapped IPv6 GID (`::ffff:a.b.c.d`), and each address gets one entry per supported GID type, RoCE v1 and RoCE v2. That is why you pass a GID index: it picks both the address and the protocol version.

**Animation: A RoCE port GID table (one possible layout)**
1. Each address appears twice, once per GID type. Here 0 and 1 come from the IPv6 link-local address (fe80), 2 and 3 from the IPv4 address (v4map: ::ffff:a.b.c.d). Order varies by system: always look it up.
2. To talk RoCEv2 over the routed IPv4 network you want index 3. The kernel shows the type in /sys/class/infiniband/<dev>/ports/1/gid_attrs/types/<index>, and ibv_query_gid reads the value.
3. Pick index 2 by mistake and the QP speaks RoCEv1, which has no IP header and cannot be routed; NCCL documents a wrong GID index as a common RoCE failure.

**Animation: Same verbs, three wire stacks**
1. Applications program against verbs. Everything below is chosen by the hardware and network you deploy.
2. InfiniBand: purpose-built from transport to link. Losslessness comes from credit-based flow control on every link.
3. RoCEv2: the same IB transport, wrapped in UDP/IP so it runs on routed Ethernet. Ethernet drops when buffers fill, so deployments add Priority Flow Control to make it lossless.
4. iWARP: reliability comes from a TCP stack implemented in the NIC, so it tolerates loss like TCP does, at the cost of TCP's complexity in hardware.

Why does RoCE care so much about loss? The IB transport was designed for a fabric that does not drop packets, so its recovery is simple. The DCQCN paper notes that ConnectX-3 Pro NICs use **go-back-N**: on a gap in sequence numbers the sender resends everything from the lost packet onward. They measured throughput falling rapidly once the loss rate exceeded 0.1%.

So RoCEv2 is deployed with **Priority-based Flow Control (PFC)**: when a switch ingress queue passes a threshold it sends a PAUSE upstream, and the upstream device stops sending on that link for that priority class (up to eight classes) until resumed. No buffer overflow, no drops. The trouble shows up under **incast**: many senders transmit to one receiver at once, so the switch queue facing that receiver fills and PAUSE frames start to spread.

**Animation: PFC pauses links, not flows: the victim flow**
1. Simplified from the DCQCN paper. H1 and H2 (and in the paper, many more senders) send to R through T4. The victim flow, from sender VS to receiver VR, shares only switch T1 with them.
2. Incast: T4's queue toward R fills. T4 sends PAUSE to T1 for that priority. T1's queue for the T4 port now grows.
3. T1's ingress buffers fill, so T1 pauses its upstream ports, including the port the victim sender uses. PAUSE is per port and priority, not per flow.
4. The victim flow never touches the congested T4, yet its throughput collapses. This is congestion spreading; the DCQCN paper also shows unfair sharing among senders.

The fix in the DCQCN paper is per-flow congestion control so PFC rarely fires. Switches mark packets with ECN (Explicit Congestion Notification, a congestion bit in the IP header) when a queue is long. The receiving NIC (notification point) sends a **Congestion Notification Packet (CNP)** back, at most one per flow every 50 µs in their deployment. The sending NIC (reaction point) cuts its rate using a running estimate of congestion, α:

$$
R_T \leftarrow R_C, \qquad R_C \leftarrow R_C\left(1 - \frac{\alpha}{2}\right), \qquad \alpha \leftarrow (1-g)\,\alpha + g
$$
*On each CNP: R_T takes R_C, R_C is multiplied by one minus alpha over two, and alpha moves a step g toward 1. R_C is the current rate, R_T the target rate it later recovers toward. With no CNP for K = 55 µs, alpha decays to (1 - g) alpha. The paper uses g = 1/256, and alpha starts at 1.*

**Animation: DCQCN: how hard the next CNP cuts the rate**
1. Right after congestion alpha is near 1, so a CNP halves the rate. After 256 quiet periods of 55 µs (14.08 ms), alpha is 0.367 and a CNP keeps 81.6% of the rate.
2. Larger g (here 1/16) forgets congestion much faster, so cuts become gentle within a millisecond. Smaller g reacts more steadily; the paper tunes g with a fluid model.

> **key:** RoCEv2 gets RDMA onto ordinary routed Ethernet only by making that Ethernet (nearly) lossless with PFC, then taming PFC's side effects with end-to-end congestion control such as DCQCN. Loss is still possible from corruption or misconfiguration, and go-back-N recovery makes it expensive. Lesson 12 shows what happened when Microsoft ran this at scale.

**Quiz:** Why does RoCEv2 put a UDP header in front of the IB transport header?
A. UDP provides retransmission for RDMA
B. UDP is required for PFC to work
C. To make RoCEv2 compatible with iWARP
D. So routers and switches can hash flows across equal-cost paths (ECMP); IP provides routing

*Answer:* D. So routers and switches can hash flows across equal-cost paths (ECMP); IP provides routing. The DCQCN paper: the IP header is needed for routing, while the UDP header is needed for ECMP. Reliability still comes from the IB transport in the NIC, not from UDP.

**Quiz:** In the victim-flow scenario, why is VS to VR slowed even though it never crosses the congested switch?
A. Because PFC pauses a whole port and priority, so every flow behind that port stops
B. Because ECN marks are broadcast to every flow
C. Because RoCE has no per-flow sequence numbers
D. Because DCQCN halves every flow's rate

*Answer:* A. Because PFC pauses a whole port and priority, so every flow behind that port stops. PFC is coarse: PAUSE frames apply per port and priority class. Cascading pauses reach ports that carry unrelated flows. Per-flow congestion control (DCQCN) keeps queues short so PAUSE is rarely needed.

**Quiz:** A team runs RoCEv2 on a network that drops 1% of packets and sees awful throughput. Given go-back-N in the NIC, what is the best first move?
A. Increase message size so fewer messages are sent
B. Make the fabric lossless for RDMA traffic (PFC on its priority, ECN-based congestion control) or use a transport that recovers loss better
C. Switch from RC to UC to avoid retransmissions
D. Raise the ACK timeout

*Answer:* B. Make the fabric lossless for RDMA traffic (PFC on its priority, ECN-based congestion control) or use a transport that recovers loss better. With go-back-N, each loss resends everything after it, and the paper shows throughput degrading rapidly above 0.1% loss; bigger messages make it worse. UC simply loses data. The fix is to remove loss for RDMA traffic or choose a loss-tolerant transport such as iWARP's TCP.

## Lesson 12: RoCE at scale: deadlocks, pause storms and loss-tolerant transports

Lesson 11 ended with PFC plus DCQCN as the recipe for RoCE. Guo et al. (*RDMA over Commodity Ethernet at Scale*, SIGCOMM 2016) describe what happened when Microsoft ran that recipe across its data centers: a multi-layer Clos network (top-of-rack, leaf and spine tiers, each switch linked to every switch in the tier above) of IP-routed switches, mostly 40 Gb/s links, 20 to 40 servers per top-of-rack switch.

A first surprise was buffers. Each lossless priority needs *headroom*, reserved buffer that absorbs what is still in flight while a PAUSE travels upstream; it grows with MTU, reaction time and cable length, up to 300 m in their network. With shallow 9 or 12 MB switch buffers they could afford only two lossless classes of the eight PFC offers: one for real-time traffic, one for bulk transfer.

**DSCP-based PFC.** Original PFC reads a packet's priority from the VLAN tag, which forces switch ports into VLAN trunk mode. That broke PXE boot (the NIC of a server being installed sends untagged frames), and in a routed layer-3 network there is no standard way to keep the VLAN priority across subnets. Their observation: the PAUSE frame itself has no VLAN tag; only data packets need a priority. So they moved the priority into the DSCP (Differentiated Services Code Point) field of the IP header, which routing preserves, and left the PAUSE format unchanged. All major switch and NIC vendors adopted the scheme.

**Transport livelock.** PFC removes congestion drops, not all drops: corrupted frames and switch bugs still lose packets. Their NICs then used *go-back-0*: on a NAK for packet i, restart the whole message from packet 0. In a test with a switch dropping every packet whose IP ID ended in 0xff (a loss rate of 1/256), 4 MB messages of 4000 packets never finished: the link ran at line rate and goodput was zero. Moving to go-back-N fixed it, though go-back-N can still waste up to RTT times link capacity per loss.

The simulation below compares go-back-N with selective repeat for the same 4000-packet message, with 110 packets in flight.

```
# Simplified model: windows of W packets; a loss is noticed when its window ends.
import random
def send(N, W, p, mode, rng):
    sent = base = 0
    if mode == "sr":                      # selective repeat: resend only losses
        for _ in range(N):
            sent += 1
            while rng.random() < p: sent += 1
        return sent
    while base < N:                       # go-back-N: resend from the loss on
        end, lost = min(base + W, N), None
        for k in range(base, end):
            sent += 1
            if lost is None and rng.random() < p: lost = k
        base = end if lost is None else lost
    return sent

rng, N, W = random.Random(1), 4000, 110   # 4 MB of 1 KB packets; IRN's BDP cap
for p in [0.001, 0.004, 0.01]:
    g = [N * 200 / sum(send(N, W, p, m, rng) for _ in range(200)) for m in ("gbn", "sr")]
    print(f"loss {p:.1%}: useful share of packets sent, go-back-N {g[0]:.2f}, selective {g[1]:.2f}")

# output (Python 3):
# loss 0.1%: useful share of packets sent, go-back-N 0.95, selective 1.00
# loss 0.4%: useful share of packets sent, go-back-N 0.81, selective 1.00
# loss 1.0%: useful share of packets sent, go-back-N 0.61, selective 0.99
```
*A simplified model of loss recovery, run with Python 3. It ignores RTT stalls and timeouts, so real goodput falls faster than this.*

**Animation: Useful share of packets sent, 4000-packet message, 110 in flight**
1. At 0.1% loss go-back-N already resends about 5% of all packets: in this model every loss repeats the rest of its window, about half a window on average, a lower bound, since a real sender keeps sending until the NAK returns. Selective repeat resends just the lost ones.
2. At 1% loss go-back-N spends almost 40% of the wire on repeats, before counting the time lost waiting. This model is simplified; the DCQCN paper measured real throughput falling fast above 0.1%.

**PFC deadlock.** They believed a Clos network with up-down routing (packets climb to a common ancestor switch, then only go down) could not deadlock, then hit one in a stress test. Two servers had died. Their switches kept the IP-to-MAC (ARP) entry for 4 hours but the MAC-to-port entry for only 5 minutes, so packets for the dead servers had a MAC but no port, and the switch flooded them out of every port, including ports where they could never drain. Flooded lossless packets filled queues that sent PAUSE upstream, and four switches ended up pausing each other in a cycle: a *cyclic buffer dependency*. It survived even a restart of all servers.

The fix: drop lossless packets whose ARP entry is incomplete instead of flooding them. The general lesson: never put broadcast or multicast traffic into a lossless class.

**Animation: How four switches paused each other into a deadlock**
1. Simplified from Guo et al. Traffic to dead server S3 has no MAC-to-port entry at T1, so T1 floods it to all ports. Copies queue on a port where they will be dropped, but only once they reach the head.
2. Those queues fill, so T1 pauses Leaf La; La's queues fill and it pauses T0. A chain of pauses like this is normal PFC behaviour under congestion.
3. Meanwhile traffic to dead S2 is flooded at T0 onto the already paused port, so T0 pauses Leaf Lb, and Lb pauses T1.
4. Every switch now waits for the next one in the cycle. No queue can drain, so the pauses never lift: a deadlock that persists after the original congestion is gone.

**NIC pause storms.** A bug in one NIC's receive pipeline stopped it from processing packets, so its buffer filled and it sent PAUSE frames continuously. Its ToR paused all its other ports, the leaves paused the spines, and the pauses spread until a single bad NIC could stop the whole network; this happened in production several times. The defence was two watchdogs: the NIC's microcontroller stops it sending pauses once its receive pipeline has been stuck for 100 ms, and the ToR stops honouring lossless mode on a server port that keeps pausing while its queue cannot drain, re-enabling it after 200 ms without pauses.

A milder cousin is the **slow receiver**: their NIC's translation table had only 2K entries, which covers 8 MB of 4 KB pages, so misses slowed the receive pipeline until it paused the switch. They moved to 2 MB pages, the same idea as FaRM's 2 GB pages in lesson 3.

**Measuring a fabric.** Their monitoring tracked PFC pause frames sent and received per switch and server, pause intervals at the servers (a better severity signal than counts), packets and bytes per port and priority, and drops at ingress and egress, where normally no RDMA packet is ever dropped. On the NICs the matching signals are CNPs (lesson 11) and out-of-sequence and retry counters; lesson 14 reads Soft-RoCE's. An active probe service, RDMA Pingmesh, sent 512-byte RDMA pings between servers and logged round-trip times or error codes. The payoff for one latency-sensitive service: 99th percentile latency of 90 µs over RDMA against 700 µs over TCP.

**Removing the need for losslessness.** Mittal et al. (*Revisiting Network Support for RDMA*, SIGCOMM 2018) asked whether PFC is needed at all and concluded that it is an artifact of NIC design. Their IRN makes two changes. **Selective retransmission**: the receiver keeps out-of-order packets and each NACK carries both the cumulative acknowledgement and the sequence number that triggered it, so the sender resends only what is missing. **BDP-FC**: a static cap on packets in flight equal to the bandwidth-delay product of the longest path, 120 KB or about 110 packets of 1 KB in their topology. In simulation IRN without PFC beat RoCE with PFC by 6 to 83%, for an estimated 3 to 10% more NIC resources.

**Animation: One lost packet, two recovery schemes**
1. Ten packets in flight; packet 3 is lost. Packets 4 to 9 arrive behind the gap.
2. Go-back-N: the receiver discards 4 to 9 and NAKs 3; the sender resends 3 to 9, seven packets for one loss. With IRN's 110 packets in flight, it would be up to 110.
3. Selective repeat (IRN): the receiver keeps 4 to 9 and its NACK names packet 3; the sender resends one packet.

Where the industry went, in durable terms:

- **Delay as the congestion signal.** [TIMELY](https://conferences.sigcomm.org/sigcomm/2015/pdf/papers/p537.pdf) (Mittal et al., SIGCOMM 2015) showed that round-trip times measured by NIC timestamps, with microsecond accuracy, are enough to control rates using RTT gradients, without switch feedback; over a PFC fabric it cut 99th percentile latency 9x.
- **Multipath, out-of-order transports.** AWS's SRD (Shalev et al., IEEE Micro 2020) runs in the Nitro card, sprays each flow's packets over many paths while avoiding overloaded ones by per-path RTT, retransmits fast, and delivers *reliably but out of order*, leaving ordering to the layer above, which knows what really needs it. It is exposed through EFA with an interface resembling verbs.
- **Ultra Ethernet.** The [Ultra Ethernet Consortium](https://ultraethernet.org/), a Joint Development Foundation project affiliated with the Linux Foundation, publishes an open specification for an Ethernet stack for AI and HPC; its goals include multipathing, fast congestion reaction and tail latency.
- **Lossy RoCE on newer NICs.** Go-back-N is still the default on NVIDIA ConnectX NICs, but newer models can use selective repeat, and from ConnectX-6 Dx a Zero Touch RoCE mode runs without PFC or ECN, using RTT-based congestion control, so PFC is no longer required for every RoCE deployment.

> **key:** PFC turns Ethernet into a lossless fabric, but losslessness couples flows: pauses spread, cycles deadlock, a broken NIC can pause everything. Deployments survive with DSCP-based PFC, no flooding in lossless classes, watchdogs and congestion control. The newer direction is to make the transport tolerate loss and reordering instead.

**Quiz:** A RoCE NIC uses go-back-0 recovery. A switch bug drops 1 packet in 256, and the application sends 4 MB messages of 4000 packets. What do Guo et al. report?
A. Goodput falls to zero: almost every attempt hits a loss before finishing, so the message restarts forever while the link runs at line rate
B. Throughput drops by about 1/256
C. PFC stops the drops
D. The NIC switches to selective repeat automatically

*Answer:* A. Goodput falls to zero: almost every attempt hits a loss before finishing, so the message restarts forever while the link runs at line rate. Restarting from packet 0 means a message finishes only if all 4000 packets survive in one attempt; with a loss every 256 packets that never happens. That is a livelock, and it is why they moved the NIC to go-back-N.

**Quiz:** What caused the PFC deadlock in Microsoft's Clos network, which in theory could not deadlock?
A. DCQCN set the rates to zero
B. A bug in the NIC receive pipeline
C. Too many lossless priorities
D. Switches flooding lossless packets for dead servers (no MAC-to-port entry) onto ports where they could not drain, creating a cyclic buffer dependency

*Answer:* D. Switches flooding lossless packets for dead servers (no MAC-to-port entry) onto ports where they could not drain, creating a cyclic buffer dependency. Up-down routing prevents cycles only if packets follow it. Flooding broke that assumption. The fix was to drop lossless packets with incomplete ARP entries and keep broadcast and multicast out of lossless classes. The NIC bug caused pause storms, a different failure.

**Quiz:** SRD delivers packets reliably but out of order. Why is that an advantage rather than a defect?
A. Out-of-order delivery uses fewer packets
B. It lets the transport spray a flow over many paths and retransmit around failures without head-of-line blocking; the layer above restores order only where it actually needs it
C. It removes the need for congestion control
D. Verbs require out-of-order delivery

*Answer:* B. It lets the transport spray a flow over many paths and retransmit around failures without head-of-line blocking; the layer above restores order only where it actually needs it. Enforcing strict order would make every packet wait for the slowest path or the next retransmission. SRD's authors argue many protocols, such as MPI with distinct tags, need ordering only partially, so the message layer handles it.

## Lesson 13: RDMA for GPUs: GPUDirect RDMA and how NCCL uses verbs

A training job on two nodes must move a gradient shard from GPU 0 on node A to GPU 0 on node B. Without help, the path is long: the GPU copies the shard over PCIe into a pinned host buffer, the NIC reads that buffer over PCIe again, and on node B the same happens in reverse. That is a staging copy on each side and twice the PCIe traffic through the CPU's root complex, the part of the CPU that connects it and memory to the PCIe tree.

GPU clusters are now among the largest RDMA deployments, so this path matters.

**Animation: Moving GPU memory to the network: bounce buffer versus GPUDirect**
1. Without GPUDirect: the GPU copies the data up through the switch and root complex into a host buffer.
2. Then the NIC reads the host buffer back down the same links. The data crossed the root complex twice, waited for a copy, and used host memory bandwidth.
3. GPUDirect RDMA: the NIC reads and writes GPU memory directly with PCIe peer-to-peer transactions. Under a shared PCIe switch the data never reaches the CPU.

NVIDIA's documentation describes **GPUDirect RDMA** as a direct data path between the GPU and a third-party device such as a NIC using standard PCI Express features. The GPU exposes windows of its memory as PCI BARs (base address registers, the address ranges a PCIe device claims), and the NIC issues reads and writes to those addresses exactly as it would to system memory.

For the NIC to do that, GPU memory must be registered like any MR (lesson 3). Two routes exist. The **nvidia-peermem** kernel module plugs the GPU into the InfiniBand stack's peer-memory interface, so the InfiniBand stack can register GPU memory as an MR. Or the GPU buffer is exported as a **dma-buf** and registered with `ibv_reg_dmabuf_mr`; NCCL uses dma-buf by default when the kernel and drivers support it. Pinning GPU memory into the BAR can take up to milliseconds, so, as with host memory, register once and cache registrations.

**Topology decides whether it pays.** The two devices must share an upstream PCIe root complex, and NVIDIA distinguishes three cases: only PCIe switches between GPU and NIC (best); a path through one CPU (works, but peer-to-peer read bandwidth can be severely limited on some processors); a path across the link between two CPU sockets (may be extremely slow or not work reliably).

NCCL encodes the same distances in `NCCL_NET_GDR_LEVEL`, the farthest GPU-to-NIC path on which it will use GPUDirect RDMA: `PIX` (same PCIe switch), `PXB` (through several switches), `PHB` (same NUMA node, through the CPU), `SYS` (across sockets), or `LOC` (never). NCCL reads the topology from /sys and can dump what it found with `NCCL_TOPO_DUMP_FILE`. One trap: PCIe Access Control Services, used with IOMMUs, can redirect all peer-to-peer traffic up to the root complex, which NCCL's guide says can cut performance severely or hang; the kernel-bypass course covers the IOMMU.

**Animation: Where a GPU sits relative to each NIC, in NCCL terms**
1. A simplified two-socket node: each CPU has a PCIe switch with one GPU and one NIC below it.
2. GPU 0 with NIC 0: same PCIe switch, path type PIX. The best case: GPUDirect traffic stays below the switch.
3. GPU 0 with NIC 1: the path crosses both CPUs and the socket link, type SYS. With the level set to PXB or PHB, NCCL would not use GPUDirect RDMA on this path.
4. Pairing each GPU with its own NIC under a shared switch gives every GPU a PIX path to the network.

**What NCCL does with verbs.** NCCL (NVIDIA's collective communication library) drives the NICs through verbs: it opens the devices named by `NCCL_IB_HCA`, creates queue pairs for each connection between two ranks (a rank is one process of the job, usually driving one GPU), registers buffers, and uses GPUDirect RDMA when the topology allows. The knobs map onto this course:

- `NCCL_IB_HCA`: which HCAs and ports. Entries are prefixes unless they start with `=`, so `mlx5_1` also matches `mlx5_10` to `mlx5_19`.
- `NCCL_IB_GID_INDEX`: the RoCE GID index (lesson 11); recent versions pick the RoCEv2 GID automatically.
- `NCCL_IB_TIMEOUT` and `NCCL_IB_RETRY_CNT`: the QP's ACK timeout exponent and retry count (lesson 8).
- `NCCL_IB_QPS_PER_CONNECTION` (default 1): more QPs per connection give multi-level fabrics more ECMP routing entropy (lesson 11).
- `NCCL_CROSS_NIC`: whether rings and trees may use different NICs on different nodes, which matters on **rail-optimized** fabrics where each NIC of a node connects to a different switch (a rail).

How collectives such as ring and tree all-reduce move data over these connections is out of scope here; the GPU training courses cover them (megatron-core walks through ring all-reduce step by step), and two newer layers are worth knowing by name: SHARP, in-network reduction where InfiniBand switches combine the data as it passes, and GPU-initiated networking (IBGDA, InfiniBand GPUDirect Async, used by NVSHMEM), where GPU threads post work requests and ring the NIC's doorbell themselves instead of going through a CPU proxy. What this lesson adds is the layer beneath: every NCCL transfer between nodes is verbs work on registered memory, so registration, ordering, error recovery and the fabric lessons all apply to it.

**Animation: Network bandwidth per GPU on an 8-GPU node (assumed 400 Gb/s NICs)**
1. Arithmetic with an assumed 400 Gb/s per NIC, which is 50 GB/s. Shared by 8 GPUs: 50 / 8 = 6.25 GB/s each, before any PCIe or topology loss.
2. One NIC per GPU, each on the GPU's PCIe switch: 50 GB/s per GPU and 400 GB/s for the node, with every GPU on a PIX path. Rail-optimized fabrics build on this layout by wiring NIC i of every node to rail switch i.

> **warn:** A completed RDMA WRITE into GPU memory is not yet safe for a running GPU kernel. NVIDIA warns that a kernel running concurrently with the NIC's writes may see stale, partial or out-of-order data; the writes become consistent only with respect to the CPU thread, which must then launch the dependent work. It is lesson 6's polling question again, with the GPU as the reader.

**Quiz:** On a node where GPU 2 and NIC 3 sit under different CPU sockets, NCCL is run with `NCCL_NET_GDR_LEVEL=PIX`. What happens to GPU 2's network traffic through NIC 3?
A. GPUDirect RDMA is used anyway
B. The job fails to start
C. GPUDirect RDMA is not used on that path, because PIX allows it only when GPU and NIC share a PCIe switch; data is staged through host memory instead
D. NCCL switches to TCP

*Answer:* C. GPUDirect RDMA is not used on that path, because PIX allows it only when GPU and NIC share a PCIe switch; data is staged through host memory instead. The level is the farthest path type on which GPUDirect RDMA is used. GPU 2 to NIC 3 is a SYS path, well beyond PIX, so NCCL falls back to staging through host memory (or picks a closer NIC if one exists).

**Quiz:** A cluster sets `NCCL_IB_HCA=mlx5_1` to use one specific HCA, but traffic also appears on `mlx5_12`. Why?
A. mlx5_12 is a port of mlx5_1
B. NCCL load-balances across all NICs regardless
C. Without a leading = the entry is a prefix match, so mlx5_1 selects mlx5_10 to mlx5_19 as well; write =mlx5_1
D. The GID index is wrong

*Answer:* C. Without a leading = the entry is a prefix match, so mlx5_1 selects mlx5_10 to mlx5_19 as well; write =mlx5_1. NCCL's documentation warns about exactly this and recommends the = prefix for an exact match.

**Quiz:** Why does the bounce-buffer path cost more than GPUDirect RDMA even when the CPU does no copying itself?
A. Because GPU memory cannot be read by the GPU
B. Because the data crosses PCIe to host memory and back, through the root complex, and waits for the staging copy, instead of going GPU to NIC directly
C. Because the NIC must run TCP
D. Because host memory has no rkey

*Answer:* B. Because the data crosses PCIe to host memory and back, through the root complex, and waits for the staging copy, instead of going GPU to NIC directly. Staging doubles the PCIe traffic through the root complex, consumes host memory bandwidth and adds a copy step to every transfer. Peer-to-peer DMA under a shared switch avoids all three.

## Lesson 14: Lab: RDMA on any Linux machine with Soft-RoCE and perftest

Everything in this course can run without RDMA hardware. **Soft-RoCE**, the kernel's `rdma_rxe` driver, *implements the InfiniBand RDMA transport over the Linux network stack* (its Kconfig help text), on top of any Ethernet interface. It speaks real RoCEv2, so it can even talk to a hardware RoCE NIC, and libibverbs programs run on it unchanged through the `librxe` provider. The kernel also has **siw** (Soft-iWARP), which runs the TCP-based family from lesson 11 the same way: `rdma link add siw0 type siw netdev eth0` creates one.

The catch is the point of lesson 1: rxe runs the transport in the kernel, on the CPU, through the IP stack. Its latencies show what RDMA *does*, not what RDMA hardware *costs*. Treat every number you get as one machine's software result.

**Animation: Where the transport runs: Soft-RoCE versus a RoCE NIC**
1. Same program, same verbs. What differs is who runs the transport.
2. Soft-RoCE: the provider hands work to the rdma_rxe kernel driver, which builds RoCEv2 packets in software and sends them through UDP/IP on an ordinary NIC. Every packet costs host CPU.
3. A RoCE NIC: the library writes WQEs and rings a doorbell; the NIC runs the transport. This is the path whose costs lessons 1 and 9 measured.

```
# Linux, root needed. Replace eth0 with your interface.
sudo modprobe rdma_rxe
sudo rdma link add rxe0 type rxe netdev eth0
rdma link                      # rxe0 should appear, bound to eth0
ibv_devices                    # lists rxe0
ibv_devinfo -d rxe0 -v         # ports, active_mtu, limits, GID table
cat /sys/class/infiniband/rxe0/ports/1/gid_attrs/types/1
#   prints the GID type; rxe makes only "RoCE v2" entries, so pick the index
#   whose GID is your interface's IP address for -g / -x
```
*Step 1: create a Soft-RoCE device (commands from rdma-core's rxe guide and the kernel's sysfs documentation).*

```
# Step 2: ping-pong. Two terminals on one machine, or two VMs.
ibv_rc_pingpong -d rxe0 -g 1              # server
ibv_rc_pingpong -d rxe0 -g 1 SERVER_IP    # client
ibv_rc_pingpong -d rxe0 -g 1 -e SERVER_IP # client again, sleeping on CQ events

# Step 3: perftest latency and bandwidth over all sizes (-a: 2 B to 8 MB).
ib_send_lat  -d rxe0 -x 1 -a              # server; client adds SERVER_IP
ib_write_lat -d rxe0 -x 1 -a
ib_read_lat  -d rxe0 -x 1 -a
ib_write_bw  -d rxe0 -x 1 -a
```
*Same options on both sides (perftest requires it). Record your own results.*

**Predict:** Lesson 1 quoted hardware results for a 2 KB transfer: RDMA READ or WRITE 1.7 µs, SEND 2.8 µs. On Soft-RoCE, predict two things: roughly how the absolute numbers compare, and whether SEND will still be slower than WRITE.

*Answer:* Expect the absolute numbers to be far higher, because every post now goes through a system call, and every packet through the kernel transport and the UDP/IP stack: exactly the per-message work lesson 1 said RDMA hardware removes. The ordering between SEND and WRITE may or may not survive, because the extra cost of matching a posted receive is small next to the software path. perftest's latency tests report minimum, median and maximum (median is the robust one) and measure a round trip, reporting half for SEND and WRITE (ib_read_lat reports the whole READ round trip). Write down your numbers and the machine they came from.

Experiments that tie the lab back to the lessons:

1. **Inline** (lesson 2): `ib_write_lat -s 32 -I 0` versus `-I 64` toggles inlining of small payloads.
2. **Doorbell batching** (lesson 9): `ib_write_bw -l 1` versus `-l 16`. The `-l` (post list) option chains WRs into one `ibv_post_send`; perftest's README explains it exists because software posting, not the NIC, limits the message rate of single posts (it quotes about 500 ns between posts), so a long post list reveals the hardware's real rate.
3. **Queue depth**: `ib_write_bw -t 16` versus `-t 128` (the default tx depth) to see how many outstanding WRs it takes to fill the pipe.
4. **Events versus polling** (lesson 7): add `-e` and watch CPU use in `top`.
5. **rdma_cm** (lesson 5): add `-R` to connect the QPs through rdma_cm instead of perftest's own exchange.

```
# Step 4 (optional): inject loss and watch recovery. Root needed.
sudo tc qdisc add dev eth0 root netem loss 1%
ib_write_bw -d rxe0 -x 1 -s 65536 -D 10 SERVER_IP      # client, 10 seconds
grep -H . /sys/class/infiniband/rxe0/ports/1/hw_counters/{out_of_seq_request,rcvd_seq_err,completer_retry_err,retry_exceeded_err}
sudo tc qdisc del dev eth0 root                         # remove the loss
```
*Counter names come from the kernel's rxe driver (rxe_hw_counters.c); netem drops packets in the IP layer below rxe.*

What to look for with loss: bandwidth falling much faster than the loss rate, sequence-error and retry counters climbing, and at high loss `retry_exceeded_err` as WRs exhaust their retries (lesson 8). The iproute2 `rdma` tool shows the same state without sysfs paths: `rdma statistic show` prints the counters and `rdma resource show qp` lists each QP and its state. Compare it with lesson 12's simulation, which predicts the shape: with go-back-N each loss repeats everything sent after it. Measure, do not assume: rxe is a software transport whose recovery details are its own.

One more reason to keep rxe on a lab network: ReDMArk found that Soft-RoCE stepped each new rkey by 0x100 and randomized only the last 8 bits with a linear-feedback shift register whose seed is known, giving just 15 distinct values; current kernels draw that byte at random, but the upper bits still follow the MR index, so keys remain easy to guess (lesson 4).

Beyond the lab: most applications do not call verbs directly. They use libraries built on them, such as UCX, libfabric, MPI implementations or NCCL, and rdma-core ships Python bindings, pyverbs, for quick experiments.

> **warn:** Numbers from Soft-RoCE describe your CPU, kernel and Ethernet NIC, not RDMA hardware. Use them to compare options on the same machine (inline or not, batched or not, events or polling), never as the absolute latency of RDMA.

**Quiz:** On Soft-RoCE, `ib_write_lat` reports latencies many times higher than published hardware RDMA numbers. What is the main reason?
A. perftest is misconfigured
B. Soft-RoCE uses TCP
C. The transport runs in the kernel on the host CPU and every post goes through a system call and every packet through the UDP/IP stack, the per-message work RDMA NICs remove
D. Soft-RoCE lacks RDMA WRITE

*Answer:* C. The transport runs in the kernel on the host CPU and every post goes through a system call and every packet through the UDP/IP stack, the per-message work RDMA NICs remove. rxe implements the IB transport in software over the Linux network stack. It is faithful to the protocol, so programs behave the same, but it pays all the per-message CPU costs that hardware offload exists to avoid.

**Quiz:** Which perftest option most directly tests lesson 9's Doorbell batching?
A. -l (post list), which chains several WRs into one ibv_post_send call
B. -a (all sizes)
C. -e (CQ events)
D. -x (GID index)

*Answer:* A. -l (post list), which chains several WRs into one ibv_post_send call. perftest's README describes -l as chaining list-size WQEs so that one post instructs the hardware to process all of them, exactly the batched post that lets one doorbell cover many WQEs.

## Sources

- [NVIDIA RDMA Aware Networks Programming User Manual (v1.7)](https://docs.nvidia.com/rdma-aware-networks-programming-user-manual-1-7.pdf)
- [ibv_post_send(3), rdma-core man page](https://man7.org/linux/man-pages/man3/ibv_post_send.3.html)
- [ibv_reg_mr(3), rdma-core man page](https://man7.org/linux/man-pages/man3/ibv_reg_mr.3.html)
- [ibv_modify_qp(3), rdma-core man page](https://man7.org/linux/man-pages/man3/ibv_modify_qp.3.html)
- [ibv_poll_cq(3), rdma-core man page](https://man7.org/linux/man-pages/man3/ibv_poll_cq.3.html)
- [Kalia, Kaminsky, Andersen: Design Guidelines for High Performance RDMA Systems (USENIX ATC 2016)](https://www.usenix.org/system/files/conference/atc16/atc16_paper-kalia.pdf)
- [Dragojevic et al.: FaRM, Fast Remote Memory (NSDI 2014)](https://www.usenix.org/system/files/conference/nsdi14/nsdi14-paper-dragojevic.pdf)
- [Zhu et al.: Congestion Control for Large-Scale RDMA Deployments (DCQCN, SIGCOMM 2015)](https://conferences.sigcomm.org/sigcomm/2015/pdf/papers/p523.pdf)
- [RFC 5040: A Remote Direct Memory Access Protocol Specification (iWARP RDMAP)](https://www.rfc-editor.org/rfc/rfc5040)
- [Linux kernel include/rdma/ib_verbs.h (RoCEv2 UDP port)](https://github.com/torvalds/linux/blob/master/include/rdma/ib_verbs.h)
- [Linux kernel drivers/infiniband/core/cma.c (ACK timeout encoding)](https://github.com/torvalds/linux/blob/master/drivers/infiniband/core/cma.c)
- [NVIDIA GPUDirect RDMA documentation](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html)
- [rdma_cm(7), librdmacm man page](https://man7.org/linux/man-pages/man7/rdma_cm.7.html)
- [rdma-core example libibverbs/examples/rc_pingpong.c](https://github.com/linux-rdma/rdma-core/blob/master/libibverbs/examples/rc_pingpong.c)
- [ibv_get_cq_event(3), rdma-core man page](https://man7.org/linux/man-pages/man3/ibv_get_cq_event.3.html)
- [Rothenberger et al.: ReDMArk, Bypassing RDMA Security Mechanisms (USENIX Security 2021)](https://www.usenix.org/system/files/sec21-rothenberger.pdf)
- [Mitchell, Geng, Li: Using One-Sided RDMA Reads to Build a Fast, CPU-Efficient Key-Value Store (Pilaf, USENIX ATC 2013)](https://www.usenix.org/system/files/conference/atc13/atc13-mitchell.pdf)
- [Kalia, Kaminsky, Andersen: Using RDMA Efficiently for Key-Value Services (HERD, SIGCOMM 2014)](https://www.pdl.cmu.edu/ftp/Storage/herd-sigcomm2014.pdf)
- [Kalia, Kaminsky, Andersen: FaSST, Two-sided (RDMA) Datagram RPCs (OSDI 2016)](https://www.usenix.org/system/files/conference/osdi16/osdi16-kalia.pdf)
- [Guo et al.: RDMA over Commodity Ethernet at Scale (SIGCOMM 2016)](https://courses.grainger.illinois.edu/cs598hpn/fa2019/papers/microsoftrdma.pdf)
- [Mittal et al.: Revisiting Network Support for RDMA (IRN, SIGCOMM 2018)](https://arxiv.org/abs/1806.08159)
- [Shalev et al.: A Cloud-Optimized Transport Protocol for Elastic and Scalable HPC (SRD, IEEE Micro 2020)](https://cdn.amazon.science/a6/34/41496f64421faafa1cbe301c007c/a-cloud-optimized-transport-protocol-for-elastic-and-scalable-hpc.pdf)
- [NCCL environment variables (NVIDIA NCCL User Guide)](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html)
- [perftest README (linux-rdma/perftest)](https://github.com/linux-rdma/perftest)
