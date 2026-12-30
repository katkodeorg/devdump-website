# io_uring: asynchronous I/O through shared rings

How Linux io_uring works: shared SQ and CQ rings, a complete echo server, registered resources, SQPOLL, buffer rings and multishot, zero-copy send and receive, task_work and io-wq, fio and NVMe passthrough.

Storage, I/O and distributed · Advanced · 9 lessons · about 140 minutes · https://devdump.katkode.com/courses/io-uring

Why it matters: io_uring is best understood as a fix for readiness-based epoll I/O.

Prerequisites: [epoll and event loops: serving many sockets from one thread](https://devdump.katkode.com/courses/epoll-event-loops.md)

## What you will learn

- Explain why epoll plus read and Linux AIO both cost a syscall per I/O, and how a completion model removes it
- Compute ring slots and pending counts from free-running head and tail counters, including wraparound
- Write a correct io_uring server: user_data state, short sends, re-armed requests, cancel before close and free
- Choose between links, drains, linked timeouts and app-side waiting, and size the CQ so completions never overflow
- Size provided buffer rings for many connections and handle multishot, bundles, ENOBUFS and zero-copy notifications
- Pick setup flags (DEFER_TASKRUN, SINGLE_ISSUER, SQPOLL, IOPOLL) and predict io-wq behaviour for a workload
- Benchmark storage with fio and read the results against queue depth, polling and passthrough measurements
- Explain io_uring's security record and restrict it with the sysctl, seccomp or ring restrictions

## Lesson 1: Why epoll plus read still costs a syscall per I/O

Recall the epoll event loop: `epoll_wait` tells you *which* file descriptors are ready, and then you call `read` or `recv` on each one yourself. This is a **readiness** model. The kernel answers "can this be done now without blocking?" and your program still performs every transfer with its own system call.

Two costs fall out of that. First, a wakeup that reports 50 ready sockets turns into 51 system calls. Second, readiness only exists for things like sockets and pipes. `epoll_ctl` refuses regular files with `EPERM` (the "operation not permitted" error code) ([epoll_ctl(2)](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html)), because a disk read is never "ready" in advance: it may simply have to wait for the device.

So programs that read files asynchronously used private thread pools: hand the blocking `pread` (a read at an explicit file offset) to a worker, wait for the answer. Linux also had a native async interface, **Linux AIO**, short for asynchronous I/O (`io_setup`, `io_submit`, `io_getevents`).

Two terms decide where AIO works. Normal **buffered** I/O goes through the **page cache**, the kernel's in-memory copy of recently used file data: a read is served from RAM when the data is cached and only touches the disk on a miss. Opening a file with `O_DIRECT` (direct I/O) skips that cache, so data moves straight between the device and your own buffer.

Jens Axboe's io_uring paper lists why AIO never became the general answer:

- It is only asynchronous for `O_DIRECT` (unbuffered) I/O. Normal buffered I/O behaves synchronously.
- Even then submission can block, for example waiting for file metadata or for a free request slot on the device.
- Each I/O copies 64 + 8 bytes at submission and 32 bytes at completion (104 bytes) and needs at least two system calls: one to submit, one to reap. The numbers are AIO's structures: each request is a 64-byte `struct iocb`, `io_submit` also copies in the 8-byte pointer to it, and each result comes back as a 32-byte `struct io_event`, so 64 + 8 + 32 = 104.

**Animation: Reading 3 ready sockets: epoll versus io_uring**
1. The epoll program asks which descriptors are ready. The kernel answers with 3 ready sockets but no data yet.
2. Now it must fetch the data: one read per socket, each a separate trip into the kernel. That is 4 system calls for 3 transfers.
3. The io_uring program first writes 3 receive requests into memory it shares with the kernel. Writing to shared memory is not a system call.
4. One io_uring_enter both submits the 3 requests and waits for 3 results. The kernel writes the results into the shared completion ring, where the app reads them directly.

> **key:** epoll is a **readiness** API: it tells you when an operation *could* succeed, then you do it. io_uring is a **completion** API: you describe the operation (read these bytes into this buffer), and the kernel tells you when it is *done* and what it returned. These are the reactor and proactor patterns from lesson 9 of the epoll course.

**Animation: System calls per wakeup as the batch grows**
1. 1 ready socket: epoll_wait plus one read is 2 system calls; io_uring needs 1 io_uring_enter. SQPOLL (lesson 6) lets a kernel thread pick up requests, so it can need 0. Simplified: one batch, data already there.
2. 8 ready sockets per wakeup: epoll needs 1 epoll_wait plus 8 read calls = 9; io_uring submits 8 receives and waits in 1 io_uring_enter; an awake SQPOLL thread with a busy-polled CQ needs 0.
3. 64 ready sockets per wakeup: epoll needs 1 epoll_wait plus 64 read calls = 65; io_uring submits 64 receives and waits in 1 io_uring_enter; an awake SQPOLL thread with a busy-polled CQ needs 0.

**Predict:** A thread-pool server serves buffered file reads. Most requested blocks are already in the page cache. What does each cached read cost in the thread-pool design?

*Answer:* Still a round trip through another thread. The application cannot know whether a block is cached (asking needs more system calls and the answer is racy), so it must bounce **every** request to a worker: at least two context switches even when the data was in memory all along.

The io_uring paper calls this out: io_uring first tries the operation inline, so a cached read completes during the submit call itself and its completion is already waiting when `io_uring_enter` returns.

io_uring, merged in Linux 5.1 (May 2019), was designed around these complaints. Axboe's stated goals were no memory copies for submissions or completions, no shared locks between the application and the kernel, and one interface for files, sockets and more. The solution is a pair of **single-producer, single-consumer ring buffers** in memory shared by your process and the kernel. The rest of this course is about how those rings work and what you can build on them.

**Quiz:** An epoll-based proxy wakes up and `epoll_wait` reports 50 readable sockets. How many system calls does it take to read all of them, and how many with io_uring if it submits 50 receives and waits for 50 completions in one call?
A. 50 with epoll, 50 with io_uring
B. 51 with epoll, 1 with io_uring
C. 2 with epoll, 2 with io_uring
D. 51 with epoll, 51 with io_uring because each receive still enters the kernel

*Answer:* B. 51 with epoll, 1 with io_uring. epoll needs the `epoll_wait` plus one `read` per socket: 51. With io_uring the 50 requests are plain memory writes into the submission ring, and a single `io_uring_enter` submits them and waits for 50 completions. The receives still run in the kernel, but they no longer each need their own system call.

**Quiz:** Why could a server not just add its data files to epoll to get asynchronous buffered file reads?
A. epoll only supports up to 1024 descriptors
B. epoll works for files but only with O_DIRECT
C. epoll reports files as ready but read() on them returns EAGAIN
D. Regular files are not pollable: epoll_ctl rejects them, and a file read can block on the disk however ready the descriptor looks

*Answer:* D. Regular files are not pollable: epoll_ctl rejects them, and a file read can block on the disk however ready the descriptor looks. Readiness has no meaning for a regular file, and `epoll_ctl` returns `EPERM` for one. A read that misses the page cache must wait for the device, so the only pre-io_uring options were a thread pool or Linux AIO with its `O_DIRECT` restriction.

## Lesson 2: Two shared rings: SQEs, CQEs, head and tail

`io_uring_setup(entries, &params)` creates an instance and returns a file descriptor for it. The application then `mmap`s three regions through that descriptor (`mmap` maps kernel-owned pages into the process's address space, so the app and the kernel read and write the same memory): the **submission queue (SQ) ring**, the **completion queue (CQ) ring**, and the array of **submission queue entries (SQEs)**. Constant names tell you where each one goes: names starting `IORING_SETUP_` are flags you pass to `io_uring_setup`, `IORING_FEAT_` names a feature the kernel reports back, `IORING_OP_` names an opcode, `IOSQE_` names a flag inside one SQE, and `IORING_ENTER_` a flag for `io_uring_enter`. On kernels that report `IORING_FEAT_SINGLE_MMAP` the two rings share one mapping, so two `mmap` calls suffice. The `params` struct comes back filled with the real ring sizes and the offsets of each field inside the mappings.

The offsets are worth seeing once, because hand-written ring code (like the trace later in this lesson) depends on them. io_uring_setup(2) fills `p.sq_off` and `p.cq_off` with the byte position of each field (head, tail, ring_mask, flags, the SQ index `array`, the `cqes`) inside its mapping. The SQ mapping's length is `sq_off.array` plus 4 bytes per entry, because the index array sits at the end; the CQ mapping's is `cq_off.cqes` plus 16 bytes per CQE.

```
struct io_uring_params p = { 0 };
int ring_fd = io_uring_setup(8, &p);             /* raw syscall wrapper */
size_t sq_len = p.sq_off.array + p.sq_entries * sizeof(__u32);
size_t cq_len = p.cq_off.cqes + p.cq_entries * sizeof(struct io_uring_cqe);
int single = p.features & IORING_FEAT_SINGLE_MMAP;
if (single && cq_len > sq_len) sq_len = cq_len;   /* one map, both rings */
char *sq = mmap(0, sq_len, PROT_READ | PROT_WRITE,
                MAP_SHARED | MAP_POPULATE, ring_fd, IORING_OFF_SQ_RING);
char *cq = single ? sq : mmap(0, cq_len, PROT_READ | PROT_WRITE,
                MAP_SHARED | MAP_POPULATE, ring_fd, IORING_OFF_CQ_RING);
struct io_uring_sqe *sqes = mmap(0, p.sq_entries * sizeof *sqes,
                PROT_READ | PROT_WRITE, MAP_SHARED | MAP_POPULATE,
                ring_fd, IORING_OFF_SQES);
/* every shared field is a base address plus an offset from params */
unsigned *sq_tail  = (unsigned *)(sq + p.sq_off.tail);
unsigned *sq_mask  = (unsigned *)(sq + p.sq_off.ring_mask);
unsigned *sq_array = (unsigned *)(sq + p.sq_off.array);
unsigned *cq_head  = (unsigned *)(cq + p.cq_off.head);
unsigned *cq_tail  = (unsigned *)(cq + p.cq_off.tail);
unsigned *cq_mask  = (unsigned *)(cq + p.cq_off.ring_mask);
struct io_uring_cqe *cqes = (struct io_uring_cqe *)(cq + p.cq_off.cqes);
```
*Mapping the rings by hand, following io_uring_setup(2); liburing's io_uring_queue_init does the same. The pointers at the bottom are the ones the codetrace below uses. Linux only, not run here; syntax-checked with clang against a stub header.*

A submission queue entry, **SQE** for short, is a 64-byte request: an `opcode` (such as `IORING_OP_READ`), `flags`, the `fd`, a file offset `off`, a buffer `addr` and `len`, and a 64-bit `user_data` tag. A **CQE** (completion queue event) is 16 bytes: the same `user_data` copied back untouched, a result `res`, and `flags`.

`res` is what the equivalent system call would have returned: the byte count for a read, or **minus the errno** on failure (a read that fails with `EIO`, the generic I/O error, gives `res = -EIO`). `errno` is never used, since nothing synchronous happened.

```
struct io_uring_cqe {          /* 16 bytes */
    __u64 user_data;           /* copied from the SQE */
    __s32 res;                 /* bytes, or -errno */
    __u32 flags;               /* IORING_CQE_F_* */
};

struct io_uring_sqe {          /* 64 bytes, field order from io_uring(7) */
    __u8  opcode;              /* IORING_OP_READ, ... */
    __u8  flags;               /* IOSQE_*: IO_LINK, FIXED_FILE, ... */
    __u16 ioprio;              /* priority; recv/send modifiers (lesson 7) */
    __s32 fd;                  /* fd, or registered-file index (lesson 6) */
    union { __u64 off;         /* file offset */
            __u64 addr2; /* ... */ };
    union { __u64 addr;        /* buffer or iovec array */
            __u64 splice_off_in; /* ... */ };
    __u32 len;                 /* bytes or iovec count */
    union { __kernel_rwf_t rw_flags;   /* one flags word per op family: */
            __u32 fsync_flags; __u32 msg_flags; __u32 timeout_flags;
            __u32 accept_flags; __u32 cancel_flags; /* ... */ };
    __u64 user_data;           /* returned in the CQE */
    union { __u16 buf_index;   /* registered buffer (lesson 6) */
            __u16 buf_group;   /* provided-buffer group (lesson 7) */
          } __attribute__((packed));
    __u16 personality;         /* registered credentials to run as */
    union { __s32 splice_fd_in; __u32 file_index; /* ... */ };
    union { struct { __u64 addr3; __u64 __pad2[1]; };
            __u8 cmd[0];       /* 80-byte command area with SQE128 (lesson 9) */
          };
};
```
*The real layout from io_uring(7), with long unions shortened to their first members (marked ...). Each union reuses the same bytes for different opcodes; the lesson numbers show where a field is used later.*

Each ring has a **head** and a **tail**, and exactly one side writes each. On the SQ, the app produces (writes the tail) and the kernel consumes (writes the head). On the CQ the roles flip. Because each index has a single writer, no lock is needed, only memory ordering.

Head and tail are **free-running 32-bit counters**: they only ever increase and wrap naturally at $2^{32}$. The slot is the counter masked by the ring size, which is why ring sizes are powers of two.

Why powers of two: when N is a power of two, N - 1 in binary is all ones in the low bits. For N = 4, N - 1 = 3 = binary 11, so counter AND 3 keeps the counter's lowest two bits, which is exactly the remainder of counter divided by 4. The mask is a cheap modulo. It also survives the wrap: $2^{32}$ is a multiple of N, so the slots run 2, 3, 0, 1 straight across the point where the counter rolls over to 0.

The number of entries waiting is tail minus head: 0 means empty and N means full. Since a full ring and an empty ring are told apart by the counter difference, every slot can be used without a separate "full" flag.

$$
\text{slot} = \text{counter} \;\&\; (N - 1), \qquad \text{pending} = (\text{tail} - \text{head}) \bmod 2^{32}
$$
*In words: the slot is the counter ANDed with N minus 1, and the pending count is tail minus head, modulo 2 to the 32. N is the number of ring entries (a power of two). Unsigned 32-bit subtraction gives the mod for free.*

**Animation: A 4-entry SQ and 8-entry CQ in motion**
1. Empty rings. SQ has 4 slots (mask 3), CQ has 8 (mask 7, twice the SQ, the default). On both rings head equals tail, which means empty.
2. The app fills 3 SQEs (reads A, B, C) at slots 0, 1, 2 and only then advances the SQ tail to 3. Nothing has been sent to the kernel yet.
3. io_uring_enter(to_submit=3): the kernel consumes the 3 SQEs and moves the SQ head to 3. The slots may be reused now, even though the reads are still in flight.
4. Completions arrive out of order: B, then C, then A, each 4096 bytes. The kernel writes each CQE at the CQ tail and bumps the tail to 3.
5. The app reads 2 CQEs and stores CQ head = 2. Those 2 slots are now free for the kernel to overwrite. A's CQE at slot 2 is still pending.
6. 3 new SQEs at tail values 3, 4, 5. Masking wraps them to slots 3, 0, 1 (4 & 3 = 0). The counter just keeps growing; only the slot index wraps.

**Predict:** An 8-entry CQ has head = 4294967294 and tail = 1 (the tail counter has wrapped past $2^{32}$). How many CQEs are pending, and in which slots?

*Answer:* Three. $(1 - 4294967294) \bmod 2^{32} = 3$. The pending counters are 4294967294, 4294967295 and 0, which mask to slots 6, 7 and 0. Plain `unsigned` arithmetic in C gets this right without any special case, which is exactly why the counters are allowed to wrap.

One asymmetry: the CQ ring holds the CQEs directly, but the SQ ring holds **indices into the separate SQE array** (the `array` field). The paper explains this lets applications keep SQEs inside their own data structures and still submit several in one go. Newer kernels offer `IORING_SETUP_NO_SQARRAY`, which drops the indirection and submits SQEs in ring order.

**Memory ordering.** CPUs and compilers may reorder plain stores. Publishing a request is two steps: fill the SQE, then advance the tail. The tail store must be a *release* store. A release store forbids any earlier write from being reordered after it, and its partner, an *acquire* load, forbids any later read from being reordered before it. Together they guarantee that a reader whose acquire load sees the new tail also sees every SQE field written before the release. The CPU instructions or compiler fences that enforce this are called memory barriers. The kernel *acquire*-loads the tail before reading SQEs. On the CQ side the app acquire-loads the CQ tail before reading CQEs, and release-stores the head after it is done with them.

**Animation: One read through the raw rings**
1. Read our own tail (6) and mask it with 3 (a 4-entry SQ). 6 & 3 = 2, so this request goes in slot 2.
2. Fill the SQE: a 4096-byte read at offset 0, tagged with user_data 42 so we can recognise its completion later.
3. Put the slot number in the SQ index array, then publish with a release store of tail 7. Release ordering guarantees the kernel sees the whole SQE before it sees the new tail.
4. One system call: submit 1 SQE and wait for at least 1 completion (IORING_ENTER_GETEVENTS).
5. Acquire-load the CQ tail. Our head is 10, the tail is now 11, so one CQE is waiting at slot 10 & 7 = 2 (8-entry CQ).
6. The CQE carries back user_data 42 and res 4096 (bytes read). Releasing head 11 hands the slot back to the kernel.

> **warn:** If the tail update becomes visible before the SQE fields, the kernel can read a half-written request (say, the right opcode with a stale fd). This is a real bug class in hand-rolled ring code. liburing (Axboe's helper library, lesson 3) does the barriers for you, which is the main reason to use it even if you want raw control elsewhere.

**Quiz:** A 4-entry SQ has tail counter 9. Which slot does the next SQE go into?
A. Slot 1, because 9 & 3 = 1
B. Slot 9, the tail value
C. Slot 0, because the ring is full after 4
D. Slot 2, because the next SQE goes one past the tail: 10 & 3 = 2

*Answer:* A. Slot 1, because 9 & 3 = 1. The slot is `tail & (entries - 1)` = 9 & 3 = 1. The tail counter itself is never reset; it just keeps counting and the mask wraps it onto the 4 slots.

**Quiz:** A hand-written submit path does: `*sq_tail = tail + 1;` then fills `sqe->fd`, `sqe->addr` and `sqe->len`, then calls `io_uring_enter`. What is wrong?
A. Nothing, since io_uring_enter is what actually submits
B. The tail must be decremented, not incremented
C. The kernel may read the SQE as soon as the tail moves (an SQPOLL thread can do so at any moment), so it can see stale fields; fill first, then release-store the tail
D. user_data must be set before fd

*Answer:* C. The kernel may read the SQE as soon as the tail moves (an SQPOLL thread can do so at any moment), so it can see stale fields; fill first, then release-store the tail. The tail is the publication point. Once it moves, the SQE belongs to the kernel, and with SQPOLL a kernel thread may consume it without waiting for any system call. Always fill the SQE completely and then advance the tail with release semantics.

## Lesson 3: Submitting, waiting and how the kernel runs a request

The system call that drives everything is `io_uring_enter(fd, to_submit, min_complete, flags, sig)`. Its arguments are the ring's file descriptor, `to_submit`, `min_complete`, `flags`, and `sig`, an optional signal mask to apply while the call waits. `to_submit` says how many new SQEs to consume. With `IORING_ENTER_GETEVENTS` in `flags`, the call also waits until at least `min_complete` CQEs are available. One call can therefore submit a batch **and** wait for results.

The return value is the number of SQEs consumed. Errors belonging to an individual request (bad fd, I/O error) are not returned by the syscall: they arrive as a CQE whose `res` is negative.

Almost nobody writes the barrier code by hand. **liburing**, Axboe's helper library, wraps setup (`io_uring_queue_init`), SQE preparation (`io_uring_get_sqe` plus `io_uring_prep_*` helpers), submission (`io_uring_submit`, `io_uring_submit_and_wait`) and completion handling (`io_uring_wait_cqe`, `io_uring_peek_cqe`, `io_uring_cqe_seen`).

**Animation: Three reads with liburing**
1. liburing's io_uring_queue_init does io_uring_setup plus all the mmap work. Asking for 8 entries gives an 8-entry SQ and, by default, a 16-entry CQ.
2. Grab a free SQE, prepare a 4096-byte read at offset 0, tag it with user_data 0. Nothing has entered the kernel.
3. Same for blocks 1 and 2 (offsets 4096 and 8192). Three SQEs now sit in the SQ, still invisible until submit advances the tail.
4. io_uring_submit_and_wait publishes the tail and makes one io_uring_enter call: submit 3, wait for 3. It returns the number of SQEs submitted.
5. Walk the CQEs. They come back in completion order, not submission order: here block 2 finished first. user_data is how we tell them apart.
6. Advance the CQ head by 3 in one store, returning all three slots to the kernel, then tear the ring down.

> **key:** Completions can arrive in **any order**. The ring preserves the order in which requests are *attempted*, not the order in which they *finish*. Always identify a CQE by its `user_data` (often a pointer to your per-request state), never by its position.

**Animation: System calls per I/O versus batch size**
1. Readiness model: each batch costs one epoll_wait plus one read per request, so the cost per I/O never drops below 1 system call.
2. Completion model with submit-and-wait: one io_uring_enter per batch, so the cost per I/O is 1/batch. At 8 requests it is 0.125. Simplified: assumes all results arrive within the wait.

**How a request executes.** Submission does not hand every request to a thread. The kernel first tries the operation inline in non-blocking mode. If it would block, a pollable file (socket, pipe) gets an internal poll registration and the operation retries when the file is ready; other work runs asynchronously, for example on **io-wq**, a pool of kernel worker threads io_uring starts on demand for the submitting process (lesson 8 covers its two kinds of workers, their limits, and why writes to one file run one at a time there). That inline-first design is why cached buffered reads cost no more than a plain `read`.

**Animation: What the kernel does with one SQE**
1. Every request is first attempted inline, without blocking, inside the submitting call.
2. Fast path: a read whose data is in the page cache, or a recv on a socket that already has bytes, completes right there. The CQE is waiting before io_uring_enter returns.
3. Socket with no data yet: instead of parking a thread, io_uring arms an internal poll (IORING_FEAT_FAST_POLL) and retries the recv when data arrives. This is epoll's readiness, used inside the kernel.
4. Work that cannot be polled and would block is executed asynchronously, for example on io_uring's kernel worker threads. IOSQE_ASYNC skips the inline attempt. Simplified: storage I/O can also complete from the device's own completion path.

**Lifetimes.** Once the kernel has consumed an SQE, its slot can be reused immediately: the kernel keeps a private copy of anything it still needs. That is not true of the memory the SQE *points to*. A read's destination buffer, or a write's source buffer, is used while the operation is in flight and must stay valid until its CQE arrives. With SQPOLL, io_uring(7) says every pointer you pass must stay valid until completion.

> **warn:** A classic bug: `char buf[4096];` on the stack of a function that preps a read, submits, and returns. The kernel later writes 4096 bytes into a stack frame that now belongs to someone else. Buffers belong to the kernel from submission until the matching CQE.

**Quiz:** A helper function declares `char buf[4096]` locally, prepares an `IORING_OP_READ` into it, calls `io_uring_submit`, and returns. The caller later waits for the CQE. What happens?
A. Safe: the kernel copied the SQE at submit time, buffer included
B. The submit fails with -EFAULT because stack buffers are rejected
C. Safe as long as the read hits the page cache
D. Undefined behaviour: the read may complete after the function returned and write into a dead stack frame

*Answer:* D. Undefined behaviour: the read may complete after the function returned and write into a dead stack frame. The kernel copies the SQE, not the buffer it points to. If the read does not complete inline it finishes later and writes into memory that may now hold another function's locals. Even the page-cache case is not guaranteed to complete inline. Keep buffers alive until their CQE arrives.

**Quiz:** `io_uring_enter(fd, 4, 4, IORING_ENTER_GETEVENTS, NULL)` returns 4, but one of the four reads used a closed file descriptor. Where does the application learn about it?
A. In the CQE for that request, which has res = -EBADF
B. io_uring_enter returns -1 with errno = EBADF
C. Nowhere: invalid requests are silently dropped
D. io_uring_enter returns 3 instead of 4

*Answer:* A. In the CQE for that request, which has res = -EBADF. Per-request errors travel in the CQE's `res` as a negative errno. The syscall return only covers how many SQEs were consumed and errors not tied to a single request.

## Lesson 4: Links, drains, timeouts and a CQ that never overflows

By default SQEs are independent: the kernel may run them in parallel and they finish in any order. That is what makes io_uring fast, but some work has dependencies. The textbook case is data integrity: write some blocks, then `fsync`, the system call that forces a file's written data out of the page cache onto the storage device and returns once it is durable. The `fsync` must not start before the writes are done, or it may not cover them.

io_uring offers two tools, set in the SQE `flags` field.

- `IOSQE_IO_DRAIN`: this SQE does not start until **every previously submitted** SQE has completed, and later SQEs do not start until it completes. Simple, but it is a barrier for the whole ring.
- `IOSQE_IO_LINK`: the **next** SQE does not start until this one completes successfully. A chain runs from the first linked SQE to the first one without the flag. Chains run independently of other SQEs and of each other, and they do not span separate submissions.
- If a linked request fails, the rest of the chain is completed with `-ECANCELED`. A **short** read or write counts as failure. `IOSQE_IO_HARDLINK` keeps the chain going regardless of the result.

**Animation: Two writes and an fsync, four ways**
1. No flags: all four requests start together. The fsync may finish before write B has even reached the file, so it does not cover B. Illustrative timings.
2. IOSQE_IO_LINK on A and B: A then B then fsync run as one chain. Correct, but A and B are now serialized. Reads X and Y are outside the chain and run freely.
3. IOSQE_IO_DRAIN on the fsync: it waits for everything submitted before it (including unrelated read X), and read Y, submitted after, waits for the fsync. A full pipeline barrier.
4. A broken chain: write B comes back short (fewer bytes than asked). io_uring treats that as failure, so the linked fsync never runs and completes with -ECANCELED.

**Predict:** You link a 4096-byte `IORING_OP_READ` to an `IORING_OP_WRITE` that copies the same buffer to another file. The read hits end-of-file and returns 1000. What does the write's CQE say?

*Answer:* `res = -ECANCELED`. io_uring considers any unexpected result an error, and a read that returned fewer bytes than requested breaks the chain, so the linked write never runs. A copy loop must handle short reads itself, or use `IOSQE_IO_HARDLINK` and check each result.

**Timeouts and cancellation.** `IORING_OP_TIMEOUT` completes after a time or after a given number of other completions, waking any waiter. `IORING_OP_LINK_TIMEOUT`, linked after a request, cancels that request if it is still running when the timer fires (the timeout's CQE then reads `-ETIME`). `IORING_OP_ASYNC_CANCEL` cancels an in-flight request by its `user_data`; socket I/O is usually cancellable, disk I/O that has already started usually is not.

**Animation: A recv with a 5 s linked timeout, two ways**
1. One submission, two SQEs: a recv on fd 7 with IOSQE_IO_LINK set, followed by IORING_OP_LINK_TIMEOUT for 5 s. The timeout guards the request linked before it.
2. Case 1: the peer stays silent. After 5 s the timer fires and cancels the recv. Two CQEs arrive: the timeout's with res = -ETIME and the recv's with res = -ECANCELED.
3. Case 2, same two SQEs: 120 bytes arrive after 1 s. The recv completes normally and the now useless timer is cancelled, so its CQE reads -ECANCELED. Either way, expect two CQEs.

**Closing is not cancelling.** A request that has started holds its own reference to the file (lesson 6 shows that reference count). close(2) explains the consequence for blocking calls on Linux: an operation holding such a reference keeps the open file alive until it completes. So `close(fd)` with a recv pending need not end that recv; it can stay armed, still holding your buffer and `user_data`.

Cancel by descriptor first: `io_uring_prep_cancel_fd(sqe, fd, IORING_ASYNC_CANCEL_ALL)` matches every request using that fd, and its own CQE counts how many it found (0 if none, because they already finished; a cancel without that flag reports `-ENOENT` instead). Each cancelled request still posts its CQE. Close and free state only after those have arrived; lesson 5 builds this into a server.

**Flow control.** The SQ size limits how many requests you can hand over **in one batch**, not how many can be in flight: once the kernel consumes an SQE the slot is free again. Every in-flight request still needs room for its CQE, though. By default the kernel makes the CQ twice the SQ, which suits storage but may be too small for network servers.

If completions arrive with the CQ full, kernels with `IORING_FEAT_NODROP` keep the extra CQEs on an internal overflow list and set `IORING_SQ_CQ_OVERFLOW`. That avoids losing events (unless the kernel cannot allocate the list entry; `io_uring_enter` then reports `-EBADR`), but it is a slow path, and on older kernels `io_uring_enter` can return `-EBUSY` if it cannot flush the backlog.

**Animation: 100 receives in flight, 64-entry CQ**
1. SQ has 32 entries, so the default CQ has 64. The app submitted in batches of up to 32 and now has 100 receives in flight. The SQ size never limited that.
2. A burst: all 100 complete before the app looks. 64 CQEs fill the ring; with IORING_FEAT_NODROP the other 36 go to an internal overflow list and IORING_SQ_CQ_OVERFLOW is set.
3. The app reaps 64; the kernel then flushes the 36 overflowed CQEs into the freed slots. Nothing was lost, but the overflow path is slower, and on older kernels io_uring_enter may return -EBUSY until the backlog is flushed.
4. The fix is sizing: with IORING_SETUP_CQSIZE and cq_entries = 256, the whole burst of 100 fits in the ring and overflow never happens.

> **key:** Size the **CQ** for the maximum number of completions that can be outstanding (including several per request for multishot operations, which post many completions from one request, lesson 7), not the SQ. Use `IORING_SETUP_CQSIZE` with `cq_entries`, and reap promptly.

**Quiz:** Your app writes 4 blocks then needs an fsync, while unrelated reads stream through the same ring. Which option keeps the 4 writes parallel and never stalls the unrelated reads?
A. Set IOSQE_IO_DRAIN on the fsync
B. Link write 1 to write 2 to write 3 to write 4 to fsync with IOSQE_IO_LINK
C. Submit the 4 writes, wait for their 4 CQEs, then submit the fsync (or use a separate ring for integrity writes)
D. Set IOSQE_ASYNC on the fsync

*Answer:* C. Submit the 4 writes, wait for their 4 CQEs, then submit the fsync (or use a separate ring for integrity writes). A drain stalls everything else in the ring, and a link chain serializes the writes. Waiting for the 4 write CQEs before submitting the fsync keeps the writes parallel and leaves the other traffic alone. The paper also suggests a separate ring for integrity writes if drains are frequent.

**Quiz:** A ring was created with 64 SQ entries (so 128 CQ entries). Can the application have 500 operations in flight?
A. No, the SQ size is a hard limit on in-flight requests
B. Yes, the SQ only limits batch size, but it must size the CQ (or reap fast enough) for 500 completions or it hits the slow overflow path
C. Yes, and the CQ size does not matter because CQEs are never dropped
D. No, io_uring_enter returns -EINVAL above 128 in flight

*Answer:* B. Yes, the SQ only limits batch size, but it must size the CQ (or reap fast enough) for 500 completions or it hits the slow overflow path. Consumed SQE slots are reused immediately, so in-flight count is not capped by the SQ. The real constraint is CQ space: overflowed completions go to a slow kernel list, and on older kernels `-EBUSY` can appear while it drains.

## Lesson 5: Build it: an io_uring echo server, one completion at a time

Lessons 2 to 4 gave the rules one at a time. Now they meet in one program: a TCP **echo server** that sends back every byte a client sends. It is the completion-based twin of the edge-triggered server in the epoll course's build lesson, and it is about 120 lines of C on liburing.

A tiny example sets the goal. A client connects and sends `hello`. The server must accept, receive 5 bytes, send 5 bytes back, then wait for more. In epoll terms that was: wait for readable, then `read`. In io_uring terms it is three requests in a row: an accept, then a recv, then a send, each one submitted when the previous one's CQE arrives.

Everything the kernel hands back is a CQE with a `user_data` tag, so the design starts with what that tag points to. Each connection gets one `struct req` on the heap: which step it is waiting for (`kind`), the socket, a 16 KiB buffer, and how many bytes of the current reply are already sent. Its address is the `user_data` of every request the connection submits.

One rule keeps this simple: **each connection has exactly one request in flight**, either a recv or a send. That is not just tidiness. io_uring(7) warns that two outstanding recvs, or two outstanding sends, on one TCP socket may execute out of order, so one at a time per direction is the safe default (lesson 7 shows the features that relax it).

```
#define BUF_SZ 16384
enum kind { ACCEPT, RECV, SEND };

struct req {              /* one per connection, plus one for accept */
    enum kind kind;
    int fd;
    size_t len;           /* bytes in buf to echo */
    size_t off;           /* bytes of them already sent */
    int closing;          /* server-side close in progress */
    char buf[BUF_SZ];
};

static struct io_uring ring;

static struct io_uring_sqe *get_sqe(void) {
    struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
    if (!sqe) {           /* SQ full: hand this batch over, retry */
        io_uring_submit(&ring);
        sqe = io_uring_get_sqe(&ring);
    }
    return sqe;
}

static void queue_recv(struct req *r) {
    r->kind = RECV;
    struct io_uring_sqe *sqe = get_sqe();
    io_uring_prep_recv(sqe, r->fd, r->buf, BUF_SZ, 0);
    io_uring_sqe_set_data(sqe, r);        /* user_data = &state */
}

static void queue_send(struct req *r) {
    r->kind = SEND;
    struct io_uring_sqe *sqe = get_sqe();
    io_uring_prep_send(sqe, r->fd, r->buf + r->off, r->len - r->off,
                       MSG_NOSIGNAL);
    io_uring_sqe_set_data(sqe, r);
}

static void close_conn(struct req *r) {
    struct io_uring_sqe *sqe = get_sqe();
    io_uring_prep_close(sqe, r->fd);
    io_uring_sqe_set_data(sqe, NULL);     /* nothing to look up later */
    free(r);              /* safe: its only request just completed */
}
/* queue_accept is the same shape with io_uring_prep_accept */
```
*Part 1 of the server: state and the helpers that queue SQEs. MSG_NOSIGNAL makes a send to a closed peer fail with EPIPE instead of raising SIGPIPE. Linux only and not run here; the whole program was syntax-checked with clang against a stub of the liburing declarations.*

**Animation: One connection's request state machine**
1. The listener has one accept request. Its CQE carries the new socket in res; the handler allocates a req, queues a recv for it and re-arms the accept, because a plain accept completes once.
2. A recv CQE with res greater than 0 means res bytes are in buf. The handler queues a send of exactly those bytes on the same req.
3. A send can complete short: res smaller than what was asked. The req records the offset and sends the rest, still with only one request in flight.
4. When everything is sent, the req goes back to waiting in a recv. The loop recv, send, recv continues for the life of the connection.
5. A recv with res 0 means the peer closed; a negative res is an error. The handler queues a close and frees the req. That is safe only because the CQE just handled was the req's only request.

**Animation: Part 2, handle(): one CQE at a time**
1. Iteration 1. The CQ holds one CQE: the accept, res = 5 (the new socket). A req for fd 5 is created and a recv queued; the accept is re-armed. Both SQEs go out in the next submit_and_wait.
2. Iteration 2. The client sent 10,000 bytes; the recv CQE has res = 10000. The req switches to SEND for all 10,000 bytes from offset 0.
3. Iteration 3. The send comes back short: res = 6144 (illustrative: the socket send buffer had room for 6,144 bytes). off becomes 6144, so the handler sends the remaining 3,856.
4. Iteration 4. res = 3856 brings off to 10,000, equal to len, so the reply is complete and the req goes back to RECV.
5. Iteration 5. The client closed: recv res = 0. close_conn queues an IORING_OP_CLOSE with user_data NULL and frees the req.
6. Iteration 6. The close's CQE has user_data NULL, so handle returns at once. Nothing anywhere still points at the freed req.

**Predict:** Iteration 3 above sent 6,144 of 10,000 bytes. What would go wrong if the handler treated every send CQE as the end of the reply?

*Answer:* The client would silently lose the last 3,856 bytes: the server would go back to RECV with them unsent. A send through io_uring has the same short-count rule as `send(2)` on a socket.

There are two fixes. Re-submit the remainder, as `handle` does. Or pass `MSG_WAITALL`: the kernel's send path (`io_send` in [io_uring/net.c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/net.c)) then retries a partial send on a stream socket itself and posts one CQE with the total. The man page adds that linking a send needs `MSG_WAITALL`, because a short send is not an error without it.

```
int main(void) {
    int lfd = listen_on_loopback(9000);          /* socket, bind, listen */
    struct io_uring_params p = { .flags = IORING_SETUP_CQSIZE,
                                 .cq_entries = 4096 };
    if (io_uring_queue_init_params(256, &ring, &p) < 0) return 1;

    struct req *acc = calloc(1, sizeof *acc);
    acc->kind = ACCEPT;
    acc->fd = lfd;
    queue_accept(acc);

    for (;;) {
        int ret = io_uring_submit_and_wait(&ring, 1);  /* 1 syscall */
        if (ret < 0 && ret != -EINTR) break;
        struct io_uring_cqe *cqe;
        unsigned head, n = 0;
        io_uring_for_each_cqe(&ring, head, cqe) {      /* batch */
            handle(cqe);                 /* may queue new SQEs */
            n++;
        }
        io_uring_cq_advance(&ring, n);   /* one store frees all n */
    }
    return 0;
}
```
*Part 3: the event loop. One io_uring_submit_and_wait per iteration submits everything the previous batch queued and waits for at least one CQE; one io_uring_cq_advance returns the whole batch. Not run here.*

Two details in `main` come straight from lesson 4. The CQ is sized with `IORING_SETUP_CQSIZE` to 4,096 entries: with one request per connection plus the accept, up to 4,095 connections can all complete at once without overflow. And `get_sqe` copes with a full SQ by submitting what it has, because the SQ limits a batch, not the number in flight.

The loop handles every CQE in the batch before advancing the head once. While `handle` runs, it queues new SQEs; they are not submitted until the next `io_uring_submit_and_wait`, which is exactly the batching that lesson 3 promised.

> **warn:** Never reuse or free a request's state until its CQE has been seen. The kernel holds `user_data` and the buffer pointer until then. A `struct req` declared as a local variable, or a buffer reused for a second recv while the first is still pending, is the io_uring version of a use-after-free.

**Closing safely.** The server above only frees a req when it handles that req's only CQE. A server that closes connections on its own initiative (an idle timeout, shutdown) has a recv pending at that moment, and that recv's CQE will still arrive carrying the req pointer.

As lesson 4 explained, a plain `close` does not end requests that already hold the file. The fix is to cancel first with `io_uring_prep_cancel_fd(sqe, fd, IORING_ASYNC_CANCEL_ALL)`, mark the req as closing, and free it only when the pending request's own CQE arrives, as `-ECANCELED` or, if it won the race, with real data.

```
/* Server-side close (idle timeout, shutdown) while a recv may be pending */
static void start_close(struct req *r) {
    r->closing = 1;
    struct io_uring_sqe *sqe = get_sqe();
    io_uring_prep_cancel_fd(sqe, r->fd, IORING_ASYNC_CANCEL_ALL);
    io_uring_sqe_set_data(sqe, NULL);
    /* do NOT free r yet: the recv's CQE still carries its pointer */
}

/* in handle(), before the switch: */
    if (r->closing) {        /* -ECANCELED, or data that won the race */
        close_conn(r);       /* now the last CQE for r has been seen */
        return;
    }
```
*A server-initiated close: cancel by fd, then free on the last CQE. The cancel request posts its own CQE (here with user_data NULL), counting the requests it found. Not run here.*

**Counting system calls.** On Linux, `strace -c -f ./server` prints a table of calls per syscall; run it against this server and the epoll server while a client echoes messages. It sees only `io_uring_enter`, never the recvs and sends inside the ring. The bars below are a simplified count, not a measurement (nothing was run here): per round in which N connections each echo one message.

The epoll server does one `epoll_wait`, then for each connection a `read`, a second `read` that returns `EAGAIN` (edge-triggered loops read until then) and a `send`: $1 + 3N$. The io_uring server needs about two `io_uring_submit_and_wait` calls per round, one that submits the N sends and one that submits the N recvs, whatever N is.

**Animation: System calls per echo round (simplified count)**
1. One active connection: epoll needs 1 + 3 = 4 calls, io_uring about 2. Simplified: assumes every send completes in one go and all clients send at the same moment.
2. 8 connections echoing in the same round: 1 + 24 = 25 calls for epoll; io_uring still about 2, because each call carries 8 SQEs and returns 8 CQEs.
3. 64 connections: 193 versus about 2. The work inside the kernel still grows with N; what disappears is the per-operation entry and exit.

> **key:** An io_uring server is a set of per-connection state machines driven by CQEs. The `user_data` pointer is the connection; every CQE must be handled to completion (re-submit the rest of a short send, re-arm a one-shot accept); and state may be freed only when no request still names it.

**Quiz:** A refactor moves request state onto the stack: `void start_read(int fd) { struct req r = { .kind = RECV, .fd = fd }; queue_recv(&r); io_uring_submit(&ring); }`. The server works in a quick test with one client. What is wrong?
A. Nothing: the kernel copies the struct into the SQE when queue_recv runs
B. The submit fails with -EFAULT because user_data must point to heap memory
C. `r` dies when start_read returns, but the recv's CQE later hands back its address and the kernel writes into r.buf: a use-after-free that a quick test can miss
D. Only the buffer is a problem; the user_data pointer is fine because it is just a number

*Answer:* C. `r` dies when start_read returns, but the recv's CQE later hands back its address and the kernel writes into r.buf: a use-after-free that a quick test can miss. The SQE copies `user_data` as a 64-bit number and the buffer address, not the memory behind them. When the recv completes, the kernel writes up to 16 KiB into a stack frame that may now belong to another function, and `handle` dereferences the stale pointer. With one idle client the frame may happen to survive, which is why the bug hides.

**Quiz:** The server decides to drop an idle client. It submits `io_uring_prep_cancel_fd` for that socket and immediately calls `free(r)`. What can happen next?
A. The pending recv's CQE (-ECANCELED, or data that arrived first) still carries r's address, so handle() reads freed memory
B. Nothing: the cancel removes the pending recv's CQE from the ring
C. The cancel fails with -EBUSY until the struct is freed
D. The kernel closes the socket automatically, so freeing is safe

*Answer:* A. The pending recv's CQE (-ECANCELED, or data that arrived first) still carries r's address, so handle() reads freed memory. Cancellation is itself asynchronous. The cancelled request still posts a CQE, either `-ECANCELED` or a real result if it completed before the cancel found it, and that CQE has the original `user_data`. Free the state only when that last CQE has been handled.

## Lesson 6: Registered files and buffers, SQPOLL, and the security cost

Once the system-call cost is gone, per-request kernel overheads show up. Two opt-in features remove them, both set up with `io_uring_register(2)`:

- **Registered files.** Every request with a plain fd makes the kernel look up the fd and atomically increment the file's reference count, so the file cannot be freed mid-operation, then decrement it when done. Those atomic updates on a shared counter add up at millions of requests per second. `IORING_REGISTER_FILES` registers an fd array once; requests then set `IOSQE_FIXED_FILE` and put the array **index** in `sqe->fd`.
- **Registered buffers.** For `O_DIRECT` I/O the kernel must map your pages for each request and unmap them afterwards (the next paragraph explains what mapping means here). `IORING_REGISTER_BUFFERS` maps a set of buffers once; `IORING_OP_READ_FIXED` and `IORING_OP_WRITE_FIXED` then do I/O within them, picked by `buf_index`.

**What pinning costs.** With O_DIRECT the device moves data by **DMA** (direct memory access: the device reads or writes RAM itself, without the CPU copying). It needs physical addresses, but your buffer is a range of virtual addresses whose pages the kernel could otherwise move, swap out or free. So for each I/O the kernel walks your page tables to find the pages and **pins** them: the kernel's [pin_user_pages](https://docs.kernel.org/core-api/pin_user_pages.html) family (the `FOLL_PIN` flavour of get_user_pages) adds a special reference count to each page so it stays put while the device uses it, and the pins are dropped when the I/O completes.

Registered buffers are pinned once. io_uring_register(2) adds the costs: the memory is locked and charged against `RLIMIT_MEMLOCK`, each buffer is limited to 1 GiB, and with huge pages the whole huge page stays pinned even if you use part of it.

**A worked estimate.** Count the work these two features remove, at rates where it matters:

- Plain fds: one atomic increment and one decrement of the file's reference count per request. At 1,000,000 requests per second that is 2,000,000 atomic updates per second, all on counters that every CPU submitting I/O to the same file shares. With registered files: none per request.
- Plain buffers: a 64 KiB O_DIRECT read covers 65,536 / 4,096 = 16 pages of 4 KiB, so 16 pins and 16 unpins per I/O. At 100,000 such reads per second that is 3,200,000 page reference updates per second, plus the page-table walks. With registered buffers: none per I/O.

How many nanoseconds each update costs depends on the CPU and on contention, so measure rather than assume: the `fixedbufs` and `registerfiles` options of fio, the Flexible I/O Tester benchmark (lesson 9), switch exactly these two features on and off.

One setup flag trades a CPU for submission cost:

- `IORING_SETUP_SQPOLL` starts a kernel thread that polls the SQ, so submissions need no system call while it is awake. `sq_thread_idle` (milliseconds) sets how long it spins before sleeping; the paper gives one second as the default. Early kernels required privileges for SQPOLL; recent ones do not.

Its sibling `IORING_SETUP_IOPOLL`, which polls the storage device for completions instead, only works for O_DIRECT storage and is covered with the storage measurements in lesson 9.

**Animation: SQPOLL: submission without a system call**
1. With IORING_SETUP_SQPOLL a kernel thread watches the SQ tail. The app writes an SQE and release-stores the tail: an ordinary memory write.
2. The poll thread notices the new tail, consumes the SQE and issues the I/O. When it completes, the CQE lands in the shared CQ, where the app can see it by reading memory.
3. After sq_thread_idle milliseconds with nothing to do, the thread goes to sleep and sets IORING_SQ_NEED_WAKEUP in the SQ ring flags.
4. Now a tail store alone is not enough. The app must check the flag after publishing, with a full memory barrier in between (release and acquire do not keep a store ahead of a later load), and call io_uring_enter with IORING_ENTER_SQ_WAKEUP. liburing's io_uring_submit does this check for you.

> **warn:** SQPOLL is not a free "go faster" switch. The poll thread consumes a CPU while it spins. io_uring_sqpoll(7) warns it can hurt low-IOPS (few I/O operations per second), bursty or CPU-bound workloads and that it only speeds up submission, not completion handling. Benchmark with and without it.

**Animation: Cores spent entering the kernel versus one SQPOLL thread**
1. With submit-and-wait, syscalls per second = IOPS / batch. At 1M IOPS and batch 32 that is 31,250 per second; at an assumed 1 us per call it costs about 0.03 of a core. Set the sliders to your own numbers.
2. Batch 1, with the same assumed cost: 1M syscalls per second is a whole core, where SQPOLL breaks even. Simplified: an SQPOLL thread spins a full core only while busy, and also does submission work itself.

**Tradeoffs and failure modes.**

- *Complexity.* Buffer lifetimes, CQ sizing and re-arming requests are your problem now (lesson 5 showed all three in one server).
- *Spare CPU.* SQPOLL's kernel thread needs a core of its own; lesson 9 shows a published case where sharing one core cost an order of magnitude.
- *Security surface.* Google reported in 2023 that 60% of submissions to its kCTF program (a capture-the-flag style reward program that pays for working Linux kernel exploits) exploited io_uring, and in response disabled it on ChromeOS and made it unreachable to Android apps.

**Why io_uring is a large attack surface.** Any unprivileged process can create a ring and reach dozens of opcodes, each running in several contexts (inline, task_work, io-wq workers) against objects whose lifetimes cross threads and system calls. The bugs follow the features of this course. The descriptions in the US National Vulnerability Database name three examples:

- [CVE-2022-29582](https://nvd.nist.gov/vuln/detail/CVE-2022-29582): a use-after-free caused by a race in io_uring **timeouts**.
- [CVE-2023-2598](https://nvd.nist.gov/vuln/detail/CVE-2023-2598): out-of-bounds access to physical memory in **fixed buffer registration**, "full local privilege escalation".
- [CVE-2024-0582](https://nvd.nist.gov/vuln/detail/CVE-2024-0582): registering a **provided buffer ring**, mapping it and freeing it could let a local user crash or escalate privileges.

Google's post adds that io_uring "provides strong exploitation primitives" and that Google considered it safe only for trusted components; in 2023 it was also disabled on Google's production servers.

**Defences, from coarse to fine.**

- **The sysctl.** `kernel.io_uring_disabled` ([kernel docs](https://docs.kernel.org/admin-guide/sysctl/kernel.html)): 0 allows everyone (the default); 1 makes `io_uring_setup` fail with `-EPERM` for unprivileged processes outside the group named by `kernel.io_uring_group` (by default only `CAP_SYS_ADMIN`); 2 disables creation for all. Existing rings keep working.
- **seccomp.** A system-call filter can block the three io_uring syscalls per process. Android does this for apps, and Docker's default seccomp profile blocks them ([moby PR 46762](https://github.com/moby/moby/pull/46762)), so io_uring code inside a default container gets an error.
- **Per-ring restrictions.** Create a ring with `IORING_SETUP_R_DISABLED`, register an allowlist of opcodes and SQE flags with `IORING_REGISTER_RESTRICTIONS`, then enable it, before handing it to less trusted code.

For software you ship: treat a failing `io_uring_setup` (for example `-EPERM`) as normal and fall back to epoll; on a working ring, `io_uring_get_probe` lists supported opcodes.

> **key:** io_uring turns I/O into **messages in shared memory**: batch them to amortize system calls, register files and buffers to cut per-request work, and use polling modes only where a spare CPU is worth the latency. The price is that correctness (lifetimes, ordering, CQ space) moves into your code.

**Quiz:** A configuration service does about 50 small reads per second in short bursts, on a 2-core VM that is already busy. A teammate proposes `IORING_SETUP_SQPOLL` to save system calls. Good idea?
A. Yes, SQPOLL always lowers latency
B. Yes, but only with IORING_SETUP_IOPOLL as well
C. No: at 50 I/O per second the syscalls saved are negligible, and the poll thread competes for one of only 2 busy CPUs and keeps going to sleep between bursts
D. No, because SQPOLL requires root on all kernels

*Answer:* C. No: at 50 I/O per second the syscalls saved are negligible, and the poll thread competes for one of only 2 busy CPUs and keeps going to sleep between bursts. SQPOLL pays off when a stream of submissions keeps the thread busy. Here it would mostly spin or sleep and wake, costing CPU on a constrained machine for almost no saved work. Privilege is no longer required on recent kernels, so that is not the reason.

**Quiz:** Your service uses io_uring and runs fine on a developer laptop, but inside a container started with Docker's default settings, `io_uring_queue_init` returns `-EPERM`. What is the most likely cause and the right response?
A. The kernel is too old; upgrade it inside the container
B. Docker's default seccomp profile blocks the io_uring system calls; ship an epoll fallback, or have operators allow io_uring deliberately with a custom profile
C. The SQ size is too large for containers; use 8 entries
D. SQPOLL needs root; drop the flag and retry

*Answer:* B. Docker's default seccomp profile blocks the io_uring system calls; ship an epoll fallback, or have operators allow io_uring deliberately with a custom profile. Containers share the host kernel, so a version check inside the container is meaningless. Docker's default profile denies the io_uring syscalls (moby PR 46762), and Android, ChromeOS and the io_uring_disabled sysctl can do the same elsewhere. Robust software detects the error and falls back; enabling io_uring is a security decision for the operator.

## Lesson 7: Networking at scale: buffer rings, multishot, bundles and zero copy

The echo server of lesson 5 gives every connection its own 16 KiB buffer, because a completion-based recv must name its buffer when it is submitted. That is fine for 10 clients. For 100,000 mostly idle connections it is $100{,}000 \times 16\text{ KiB} = 1{,}638{,}400{,}000$ bytes, about 1,562.5 MiB, sitting in recvs that are waiting for data that may not come for minutes.

A readiness loop never had this problem: epoll said a socket was readable, and only then did the program pick a buffer. The liburing networking guide names this as the reason io_uring added **provided buffers**: let the kernel pick the buffer at the moment data arrives.

**Two ideas fix this.** With **provided buffer rings** the app registers a pool (a buffer group), sets `IOSQE_BUFFER_SELECT`, and the kernel picks a buffer only when data actually arrives, reporting its id in the CQE.

**Multishot** requests post many CQEs from one SQE. One multishot accept yields a CQE per new connection; one multishot recv yields a CQE per arrival. `IORING_CQE_F_MORE` on a CQE means the request is still armed; a CQE without it means it ended (error, cancel, or buffers exhausted) and must be resubmitted.

**Animation: Receive memory for 100,000 connections, 16 KiB buffers**
1. One buffer per pending recv: 100,000 x 16 KiB = 1,562.5 MiB, almost all of it idle.
2. A shared pool of 1,024 x 16 KiB = 16 MiB, about 98 times less. It is enough as long as at most 1,024 receives hold data the app has not yet handed back.

A **buffer ring** is a third ring, shared like the SQ and CQ. The app is the producer: it writes buffer descriptors (address, length, a 16-bit **buffer id** or bid) and advances the tail. The kernel is the consumer: it takes the buffer at the head when a request needs one. Each ring belongs to a **buffer group** id (bgid), and an SQE names the group, not a buffer.

io_uring_provided_buffers(7) gives the rules: the entry count is a power of two up to 32,768, buffer ids are 16 bits, the chosen bid comes back in the upper 16 bits of `cqe->flags` with `IORING_CQE_F_BUFFER` set, and a request that finds the ring empty fails with `-ENOBUFS`. The older interface that added buffers with `IORING_OP_PROVIDE_BUFFERS` SQEs still exists, but the ring version replaces it.

```
#define NBUFS 1024                /* power of two, <= 32768 */
#define BUFSZ 16384
#define BGID  1
static struct io_uring_buf_ring *br;
static char *pool;                /* 16 MiB */

static int setup_pool(void) {
    int err;
    br = io_uring_setup_buf_ring(&ring, NBUFS, BGID, 0, &err);
    if (!br) return err;
    pool = malloc((size_t)NBUFS * BUFSZ);
    for (int bid = 0; bid < NBUFS; bid++)
        io_uring_buf_ring_add(br, pool + (size_t)bid * BUFSZ, BUFSZ, bid,
                              io_uring_buf_ring_mask(NBUFS), bid);
    io_uring_buf_ring_advance(br, NBUFS);   /* publish all */
    return 0;
}

static void arm_recv(int fd) {              /* once per conn */
    struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
    io_uring_prep_recv_multishot(sqe, fd, NULL, 0, 0);
    io_uring_sqe_set_flags(sqe, IOSQE_BUFFER_SELECT);
    sqe->buf_group = BGID;
    io_uring_sqe_set_data(sqe, (void *)(long)fd);
}

static void on_recv(struct io_uring_cqe *cqe) {
    int fd = (int)(long)io_uring_cqe_get_data(cqe);
    if (cqe->res > 0) {
        int bid = cqe->flags >> IORING_CQE_BUFFER_SHIFT;
        char *p = pool + (size_t)bid * BUFSZ;
        on_data(fd, p, cqe->res);           /* use, then return */
        io_uring_buf_ring_add(br, p, BUFSZ, bid,
                              io_uring_buf_ring_mask(NBUFS), 0);
        io_uring_buf_ring_advance(br, 1);
    }
    if (!(cqe->flags & IORING_CQE_F_MORE)) {   /* it ended */
        if (cqe->res == -ENOBUFS || cqe->res > 0) arm_recv(fd);
        else close_conn(fd);                   /* EOF or error */
    }
}
```
*A 1,024-buffer pool and a multishot recv that draws from it, using liburing's helpers. Linux only and not run here; syntax-checked with clang against a stub of the liburing declarations.*

**Animation: Multishot recv drawing from a provided buffer ring**
1. The app registers a 4-entry buffer ring (buffer group 1) holding buffers b0 to b3, and submits one multishot recv per connection with IOSQE_BUFFER_SELECT. No buffer is tied to any connection yet.
2. Data arrives on connection 7. Only now does the kernel pick a buffer (b0). The CQE has res = bytes, IORING_CQE_F_BUFFER with buffer id 0 in the upper 16 bits of flags, and IORING_CQE_F_MORE.
3. Connection 9 then connection 7 again: b1 and b2 are consumed, one CQE each. Still a single SQE per connection, because F_MORE means the recv stays armed.
4. The app finishes with b0's data and adds b0 back to the ring. Ownership of a buffer passes to the kernel when added and back to the app when its CQE is posted.
5. Two more arrivals take b3 and b0. Then connection 9 gets data with the ring empty: its recv fails with -ENOBUFS and that CQE has no F_MORE, so the multishot recv has ended and must be re-armed after replenishing.

**When the pool runs dry.** `-ENOBUFS` ends a multishot recv, so the next bytes on that socket wait until the app re-arms it. It happens when buffers come back more slowly than data arrives: a burst on many connections, or an app that holds buffers while it waits on something else. The man page and the networking guide give the remedies:

- Return each buffer as soon as its data is consumed (copy out what you must keep). `io_uring_buf_ring_cq_advance` returns buffers and advances the CQ in one step.
- Size the pool for the burst, not the average, and size the CQ too: one multishot request can post many CQEs.
- Keep two or more groups and switch to the next when one runs dry, re-arming on it while you refill the first.
- With `IOU_PBUF_RING_INC` a large buffer is consumed in pieces across completions (`IORING_CQE_F_BUF_MORE` says it is not finished).

**Quiz:** A multishot recv posts a CQE with `res = -ENOBUFS` and no `IORING_CQE_F_MORE` flag. What should the server do?
A. Nothing: the recv stays armed and retries automatically
B. Close the socket, since ENOBUFS means the peer disconnected
C. Increase the SQ size
D. Return buffers to the provided buffer ring, then submit a new multishot recv for that socket

*Answer:* D. Return buffers to the provided buffer ring, then submit a new multishot recv for that socket. The missing `F_MORE` says the multishot request has terminated, here because the buffer group ran dry. Replenish the ring (the app must keep returning consumed buffers) and re-arm the recv. The connection itself is fine.

**Ordering and bundles.** io_uring(7) warns that more than one outstanding recv, or more than one outstanding send, on one TCP socket is generally unsafe: the kernel may run them out of order when poll arming is involved, and the bytes of a stream would be scrambled. A single multishot recv per socket is safe, because one request delivers the data in order.

A **bundle** (`IORING_RECVSEND_BUNDLE` in the SQE's `ioprio`) lets one recv or send move data through several provided buffers in one trip through the network stack. The CQE's `res` is the total byte count and its bid is the **first** buffer; the rest follow contiguously in ring order. The CQE does not say how many, so the app keeps its own cached head per ring and walks forward until `res` bytes are accounted for.

**Animation: One bundle recv of 40 KiB through 16 KiB buffers**
1. The app's cached head is 2: buffers b2 to b7 are available in the ring. 40,960 bytes are waiting on the socket.
2. One bundle recv fills b2 (16,384), b3 (16,384) and part of b4 (8,192). One CQE: res = 40960, bid = 2 in the flags.
3. The app walks from bid 2: 16,384 + 16,384 + 8,192 = 40,960, so the bundle was 3 buffers. It moves its cached head to 5 and hands b2 to b4 back when done.

**Upgrading the echo server.** Replace the one-shot accept with `io_uring_prep_multishot_accept` (since 5.19) and the per-connection recv with one multishot recv from the pool (since 6.0). Count SQEs for a connection that echoes 100 messages: before, 1 accept + 101 recvs (the last one returns 0) + 100 sends + 1 close = 203. After, the accept is shared by every connection, one multishot recv lasts the whole connection, and the sends and close remain: 102.

Sends still take one SQE each, and only one may be outstanding per socket. Sends can also use provided buffers and bundles: queue outgoing chunks in a group and one send request keeps sending from it in order, which the send man page says prevents reordering without manual serialization.

**Animation: SQEs for one connection that echoes 100 messages**
1. One-shot requests: 1 accept, 101 recvs, 100 sends, 1 close = 203 SQEs. Counted from the code, not measured.
2. Multishot accept and multishot recv with a buffer ring: 0 (shared accept) + 1 + 100 + 1 = 102. The recv side drops from 101 SQEs to 1.

**Zero-copy send.** A normal send copies your bytes into kernel socket buffers, after which your buffer is free. `IORING_OP_SEND_ZC` (`io_uring_prep_send_zc`, since 6.0) instead lets the network stack send from your pages, so the buffer stays in use until the data has left, which for TCP can mean waiting for the peer to acknowledge it.

So one request usually posts **two** CQEs with the same `user_data`. The first is the send result (bytes sent, or an error) with `IORING_CQE_F_MORE`. The second, flagged `IORING_CQE_F_NOTIF` with `res` 0, says the memory may be reused. io_uring_enter(2) stresses that the notification is only about buffer lifetime, not delivery, and that even a failed send may produce one: check `F_MORE`, not the result. Zero copy is not guaranteed; the kernel may copy (`IORING_SEND_ZC_REPORT_USAGE` reports it) or return `-EOPNOTSUPP`.

**Animation: A 64 KiB zero-copy send and its two CQEs**
1. The app submits SEND_ZC for a 64 KiB buffer. From now on the kernel may read those pages at any time.
2. The data is queued for transmission from the app's pages. The first CQE reports res = 65536 with F_MORE: the send is done, a notification will follow.
3. Once the stack no longer needs the pages (for TCP, after the ACKs), it drops its references. Then the second CQE arrives: F_NOTIF, res 0. Now the buffer may be rewritten.

With `io_uring_prep_send_zc_fixed` the bytes come from a registered buffer (lesson 6), so the pages are already pinned and the per-send pinning cost disappears. Whether zero copy pays depends on message size and path; sendfile, splice, `MSG_ZEROCOPY` and their break-even points are in the optional zero-copy-io course.

**Zero-copy receive (zcrx)** goes further: payloads land directly in app memory. The [kernel documentation](https://docs.kernel.org/networking/iou-zcrx.html) lists what it needs. The NIC must split headers from data, so headers go to kernel memory for the normal TCP stack and payloads go to a registered user area. Flow steering and RSS (receive side scaling: the NIC hashing flows onto queues) must send only the chosen flows to the receive queue given to io_uring. The ring needs `IORING_SETUP_SINGLE_ISSUER`, `IORING_SETUP_DEFER_TASKRUN` (lesson 8) and 32-byte CQEs (`CQE32` or, newer, `CQE_MIXED`), because each `IORING_OP_RECV_ZC` completion carries an extra offset into the area. The app returns consumed chunks through a separate refill ring.

> **key:** For many connections: one multishot accept, one multishot recv per socket drawing from a shared buffer ring, prompt buffer return, a CQ sized for bursts, and at most one send in flight per socket (or a send bundle). Zero-copy send and receive only change who owns the bytes and when: the notification or refill ring tells you when memory is yours again.

**Quiz:** A server keeps two multishot recvs armed on each TCP socket, so data is never left waiting while one is being re-armed. What does io_uring(7) warn about this?
A. Nothing: multishot requests are always delivered in order
B. It doubles CQ usage but is otherwise fine
C. Two outstanding recvs on one stream socket may run out of order, so the app can see the byte stream's pieces swapped
D. The second recv will always fail with -EBUSY

*Answer:* C. Two outstanding recvs on one stream socket may run out of order, so the app can see the byte stream's pieces swapped. The man page says it is generally unsafe to have more than one outstanding recv (or send) on a stream socket, because poll arming and other background activity can reorder them. One multishot recv per socket already stays armed; the gap only appears when it ends, and the fix is a deep enough buffer pool, not a second recv.

**Quiz:** After `io_uring_prep_send_zc`, the first CQE says `res = 65536` with `IORING_CQE_F_MORE`. The app immediately writes the next message into the same buffer. What is the risk?
A. None: res = 65536 means every byte was sent and acknowledged
B. The kernel may still send from those pages (for example a retransmission), so the peer can receive the new bytes in place of the old ones; wait for the F_NOTIF CQE
C. The second CQE will report -EFAULT
D. The send is cancelled and the first CQE is revoked

*Answer:* B. The kernel may still send from those pages (for example a retransmission), so the peer can receive the new bytes in place of the old ones; wait for the F_NOTIF CQE. The first CQE reports the send operation; the pages are still referenced by the network stack until the notification CQE (`IORING_CQE_F_NOTIF`). Only then may the buffer be modified. That is the whole price of not copying.

## Lesson 8: Who runs completions: task_work, io-wq and one ring per thread

Lesson 3 said a request is tried inline, then either waits on an internal poll or runs "asynchronously". This lesson opens that box, because most io_uring performance surprises live there.

Start with one recv. The data arrives in the network stack's interrupt-time code, on some CPU, while your thread is busy elsewhere. Copying the bytes into your buffer and posting the CQE needs your process's context: its memory map, its open files. So io_uring queues a small piece of deferred work, called **task_work**, on the task (the kernel's name for a thread) that submitted the request, and that task runs it the next time it passes between kernel and user mode. The liburing networking guide describes it this way: by default, if the task is running in user space, the kernel forces that transition with an **IPI** (inter-processor interrupt), much like delivering a signal.

**Animation: Three completions while the app is busy computing**
1. Default: each completion interrupts the running app with an IPI to run its task_work. Three interruptions, each a kernel entry and exit plus lost cache warmth. Illustrative timings.
2. COOP_TASKRUN: no IPI. The work waits for the next kernel/user transition, here an unrelated write syscall at 60 us, which runs two of them. The third waits for the next one.
3. DEFER_TASKRUN: all completion work waits until the app itself calls io_uring_enter to wait for events. Unrelated syscalls no longer run it, so the app gets one batch of 3, exactly when it is ready.

Three setup flags control this, all from io_uring_setup(2):

- `IORING_SETUP_COOP_TASKRUN` (5.19): do not interrupt the task; run the work at its next transition. The man page says most applications do not need the forced interruption and that this flag improves performance for most, except when one thread waits on completions that another thread submitted.
- `IORING_SETUP_SINGLE_ISSUER` (6.0): a promise that one task submits. The kernel enforces it, failing violators with `-EEXIST`, and uses it for internal optimizations.
- `IORING_SETUP_DEFER_TASKRUN` (6.1): run the work only inside an `io_uring_enter` with `IORING_ENTER_GETEVENTS`, from the submitting thread. It requires `SINGLE_ISSUER`.

The guide's reason for DEFER_TASKRUN: with COOP_TASKRUN, every unrelated syscall of a busy server still runs task_work, which spoils batching. Deferring gives the app full control over when completions are processed.

```
struct io_uring_params p = {
    .flags = IORING_SETUP_SINGLE_ISSUER     /* only this thread submits */
           | IORING_SETUP_DEFER_TASKRUN     /* run completion work when I wait */
           | IORING_SETUP_CQSIZE,
    .cq_entries = 4096,
};
int ret = io_uring_queue_init_params(256, &ring, &p);
if (ret == -EINVAL) {                       /* older kernel: fall back */
    p.flags = IORING_SETUP_COOP_TASKRUN | IORING_SETUP_CQSIZE;
    ret = io_uring_queue_init_params(256, &ring, &p);
}
io_uring_register_ring_fd(&ring);           /* skip the fd lookup per enter */

unsigned limits[2] = { 8, 64 };             /* bounded, unbounded io-wq workers */
io_uring_register_iowq_max_workers(&ring, limits);
```
*A one-thread-per-ring setup: SINGLE_ISSUER plus DEFER_TASKRUN, falling back to COOP_TASKRUN where the kernel rejects the flags, then the two registrations this lesson explains. Not run here.*

> **warn:** DEFER_TASKRUN moves a duty to you. The man page says it becomes the application's responsibility to trigger the work periodically, for example by any of the CQE waiting functions, "or else completions may not be delivered". A loop that only peeks at the CQ, or waits from another thread, can stall forever.

**io-wq, the worker pool.** Some work can neither finish inline nor wait on a poll: a buffered write that would block on the filesystem, an `fsync`, a read from a device that has no poll support. io_uring hands such requests to **io-wq**, a pool of kernel threads it creates for the submitting task on demand (the threads look like regular threads of your process on kernels that report `IORING_FEAT_NATIVE_WORKERS`).

io_uring_register_iowq_max_workers(3) splits workers into two kinds. **Bounded** work has a bounded run time, like regular file I/O; by default the pool runs at most the SQ size or 4 times the online CPUs, whichever is smaller. **Unbounded** work may wait forever, like I/O on sockets, pipes and other non-regular files; those workers are capped only by the process limit `RLIMIT_NPROC`. Both caps can be lowered with `io_uring_register_iowq_max_workers`, and `IORING_REGISTER_IOWQ_AFF` pins workers to chosen CPUs.

One more rule hides in the kernel source. When a write to a regular file is prepared for io-wq, `io_prep_async_work` in [io_uring/io_uring.c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c) **hashes** it by the file's inode (write, writev, write_fixed, fallocate, splice and a few others carry a `hash_reg_file` flag). In [io-wq.c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io-wq.c), work with the same hash runs one item at a time, and there are 64 hash buckets on 64-bit kernels. Buffered writes to one file therefore serialize in io-wq, however many workers exist. The exception in the code: `O_DIRECT` writes on a filesystem that declares parallel direct writes are not hashed.

**Animation: 1,000 punted 4 KiB writes, each taking time T in a worker (model)**
1. Setup for the model: SQ of 256 entries on 8 CPUs, so at most min(256, 4 x 8) = 32 bounded workers. Every write is assumed to need a worker. One file: all 1,000 share one hash, so they run one after another: 1,000 T.
2. 1,000 different files: the inodes hash into the 64 buckets, and 32 workers drain them in parallel. A simulation with three random hashings finished in 33 to 38 T. The ideal split, 1,000 / 32, is 31.25 T.

**Predict:** A logging service submits 1,000 buffered 4 KiB writes to **one** log file, all with `IOSQE_ASYNC` so they skip the inline attempt, hoping the 32 workers will run them in parallel. What happens?

*Answer:* They run one at a time. All 1,000 are writes to the same regular file, so they hash to the same io-wq bucket and serialize; extra workers sit idle. `IOSQE_ASYNC` only made sure every write paid for a worker hand-off.

Parallelism needs writes to different files (different inodes), or `O_DIRECT` on a filesystem that allows parallel direct writes. The opposite trap is unbounded work: requests that block in workers on non-regular files are limited only by `RLIMIT_NPROC`, so a large backlog can create a matching number of threads. That is what the unbounded cap of `io_uring_register_iowq_max_workers` is for.

**Designing around rings.** The networking guide's advice is direct: not sharing a ring between threads is the recommended way to use rings, as it avoids unnecessary synchronization, and it is what SINGLE_ISSUER and DEFER_TASKRUN assume. So a multi-core server runs **one ring per thread**, and threads talk through the rings themselves.

`IORING_OP_MSG_RING` (`io_uring_prep_msg_ring`, since 5.18) posts a CQE on another ring: its `len` becomes the target CQE's `res` and its `data` the target's `user_data`, 32 + 64 bits that io_uring does not interpret. That can wake a sleeping thread or hand over a connection; since 6.0 a direct descriptor (an entry in the ring's registered file table, lesson 6) can be passed too. And `io_uring_register_ring_fd` (5.18) registers the ring's own fd, because the kernel takes a reference to it on every `io_uring_enter`, which costs more in threaded programs where the fd table is shared.

**Animation: One acceptor ring feeding per-thread worker rings**
1. The acceptor thread owns one ring with a multishot accept. Each worker thread owns its own ring, created with SINGLE_ISSUER and DEFER_TASKRUN.
2. A new connection arrives. The acceptor sends a MSG_RING SQE to worker 1's ring carrying the fd. No shared queue and no lock: the message is a CQE on the target ring.
3. Worker 1 handles that CQE in its own loop and arms a multishot recv for fd 17 on its own ring. From now on only worker 1 touches that connection.
4. The acceptor round-robins: the next connections go to workers 2 and 0. Each ring keeps its single issuer.

```
/* acceptor thread: hand a new connection to worker ring w */
struct io_uring_sqe *sqe = io_uring_get_sqe(&acceptor_ring);
io_uring_prep_msg_ring(sqe, worker_ring_fd[w],
                       0,                  /* len: lands in the target CQE's res */
                       (__u64)conn_fd,     /* data: lands in its user_data */
                       0);
io_uring_submit(&acceptor_ring);
/* worker w sees a CQE with user_data = conn_fd on its own ring,
   and arms a recv for it there; no locks, no shared queue */
```
*Handing a connection to another thread's ring with io_uring_prep_msg_ring. Not run here.*

Language runtimes face the same choices. Rust runtimes built on io_uring are typically thread-per-core and pass buffers by ownership, because a completion API keeps using memory after a future is dropped; that story is told in the optional async-runtimes-coroutines course, which this course does not repeat.

> **key:** Completions cost work in your thread's context. For a thread that owns its ring, set SINGLE_ISSUER and DEFER_TASKRUN and always reap by waiting through io_uring_enter. Know which requests fall to io-wq: same-file writes serialize there, and blocking work on non-regular files can grow threads up to RLIMIT_NPROC unless you cap it.

**Quiz:** A ring is created with `IORING_SETUP_SINGLE_ISSUER | IORING_SETUP_DEFER_TASKRUN` by thread A. To spread load, thread B also starts calling `io_uring_submit` on it. What should they expect?
A. It works, just a little slower because of locking
B. B's submissions are rejected: SINGLE_ISSUER is enforced and violations fail with -EEXIST
C. The kernel silently switches the ring to COOP_TASKRUN
D. Completions for B's requests are delivered to A's buffer pool

*Answer:* B. B's submissions are rejected: SINGLE_ISSUER is enforced and violations fail with -EEXIST. SINGLE_ISSUER is not just a hint; io_uring_setup(2) says the kernel enforces it with `-EEXIST`. DEFER_TASKRUN additionally requires that waiting happens on the submitting thread. To use two threads, give each its own ring and connect them with MSG_RING.

**Quiz:** A database flushes 64 table files by submitting one buffered write per file, while a second job appends 64 records to a single log file. Both are punted to io-wq. Which finishes with more parallelism?
A. The 64 table files: writes to different inodes hash to different buckets and can run on separate workers, while the log writes share one hash and run one at a time
B. The log: appends to one file are merged into one large write
C. Both run 64-wide, since the bounded cap is at least 64 on any machine
D. Neither: io-wq runs one request at a time per ring

*Answer:* A. The 64 table files: writes to different inodes hash to different buckets and can run on separate workers, while the log writes share one hash and run one at a time. io_uring hashes writes to a regular file by inode, and io-wq runs same-hash work serially. Different files spread across the 64 buckets (with occasional collisions). The bounded cap is min(SQ entries, 4 x CPUs), which may be well under 64.

## Lesson 9: Storage with io_uring: fio, real polling and NVMe passthrough

For files, the first question is the one lesson 1 started with: is the data in the page cache? A **buffered** read of cached data completes inline, inside the submitting `io_uring_enter`. Anything else follows the rule the fio documentation states for its io_uring engine: "try and issue an sqe as non-blocking first, and if that fails, execute it in an async manner", which for a buffered miss can mean an io-wq worker (lesson 8).

**O_DIRECT** reads skip the cache, so every one goes to the device. It comes with alignment rules: open(2) says the buffer address, length and file offset may have to be aligned, that the rules vary by filesystem and kernel, and that since Linux 6.1 `statx` with `STATX_DIOALIGN` reports them. Misaligned direct I/O can fail with `EINVAL` or quietly fall back to buffered I/O. Storage benchmarks almost always use O_DIRECT, so they measure the device path, not the cache.

Only O_DIRECT I/O can use the polling mode lesson 6 left for here. `IORING_SETUP_IOPOLL` busy-polls the device for completions instead of waiting for an interrupt. io_uring_setup(2) says the filesystem and block device must support polling, it is usable only with O_DIRECT reads and writes, most non-polled requests are forbidden on such a ring, and completions do not arrive on their own: the app reaps them by calling `io_uring_enter`. For NVMe (the protocol fast solid-state drives speak), the driver must have poll queues configured (the `poll_queues` module parameter; blk-mq is the kernel's multi-queue block layer, which hands requests to the device's hardware queues; the optional nvme-ssd-internals course covers both in depth).

**Measuring with fio.** fio's `ioengine=io_uring` exposes each feature of this course as an option, per its documentation:

- `iodepth`: requests kept in flight.
- `fixedbufs`: registered buffers, so pages are mapped once instead of per I/O.
- `registerfiles`: registered files.
- `hipri`: polled completions (IOPOLL).
- `sqthread_poll` and `sqthread_poll_cpu`: SQPOLL and the CPU its thread runs on; fio then reports no submission latency.
- `force_async=N`: every Nth SQE with `IOSQE_ASYNC`.
- `ioengine=io_uring_cmd` with `cmd_type=nvme`: the passthrough path at the end of this lesson.

To reproduce without fast hardware, use **null_blk**, a kernel block device made for benchmarking that completes I/O without touching data. With `irqmode=2` it waits `completion_nsec` (default 10,000 ns) before completing each request, a device with a fixed 10 us latency.

```
# Linux only, needs root; not run here.
# A test device that completes every I/O after 10 us (null_blk docs):
#   modprobe null_blk queue_mode=2 irqmode=2 completion_nsec=10000 gb=4
#
# qd-sweep.fio
[global]
filename=/dev/nullb0
direct=1              ; O_DIRECT, bypass the page cache
rw=randread
bs=4k
time_based=1
runtime=15
ioengine=io_uring
fixedbufs=1           ; registered buffers (lesson 6)
registerfiles=1       ; registered files
; hipri=1             ; IOPOLL, needs a pollable device and driver
; sqthread_poll=1     ; SQPOLL, costs a CPU

[qd1]
iodepth=1

[qd16]
stonewall             ; wait for the previous job to finish
iodepth=16

[qd128]
stonewall
iodepth=128
```
*A queue-depth sweep on null_blk. To compare APIs, run it again with ioengine=libaio and ioengine=psync in [global] (drop fixedbufs and registerfiles for those). Not run here.*

**Reading the output.** For each job fio prints IOPS, bandwidth and latency: `slat` (submission), `clat` (completion: from submission to completion) and `lat` (total), with percentiles such as the 99th and 99.9th for `clat`. Check the "IO depths" distribution too: the fio docs warn that an engine can fail to reach the requested depth, for example libaio (fio's engine for the Linux AIO of lesson 1) with buffered I/O, since buffered I/O is not async there. If the achieved depth is wrong, the IOPS number answers a different question.

**Predict:** On null_blk with a fixed 10 us completion time, what is the most IOPS one fio job can reach at iodepth 1, and at iodepth 16, if the CPU were infinitely fast?

*Answer:* Little's law: throughput = requests in flight / time each one takes. At depth 1 that is 1 / 10 us = 100,000 IOPS. At depth 16 it is 16 / 10 us = 1.6 million.

Real runs stop climbing well before the second bound, because the CPU work per I/O (submit, complete, fio's own bookkeeping) caps the job. The plot below combines both limits. Where the curve flattens tells you whether you are measuring the device or the software stack, and the software part is what fixedbufs, registerfiles and polling shrink.

**Animation: IOPS bound: queue depth versus CPU cost per I/O (model)**
1. Device-bound part: IOPS = depth / latency. With 10 us latency, depth 1 gives 100K and depth 16 gives 1.6M; the device-only curve is clipped there to fit the plot. Simplified model, not a measurement.
2. With an assumed 2 us of CPU per I/O, one core caps at 500K IOPS: beyond depth 5 more depth adds latency, not throughput. Move the cpu slider to your own measured cost.
3. Halve the CPU cost (registered buffers and files, polling) and the plateau doubles to 1M. On a slow device the same savings hardly show, because the left part of the curve is unchanged.

**Animation: Peak 4 KiB random-read IOPS (paper, 2019)**
1. From Axboe's paper: Linux AIO hit a cliff at 608K IOPS on the paper's test box, while io_uring drove about 1.2M without polling, roughly twice as much.
2. With IORING_SETUP_IOPOLL (busy-polling the NVMe device instead of waiting for interrupts) io_uring reached about 1.7M. AIO cannot poll, so this part is not like for like. One 2019 machine: read the ratios, not the absolute numbers.

**What polling really buys.** Didona and colleagues (IBM Research and VU Amsterdam, [SYSTOR 2022](https://atlarge-research.com/pdfs/2022-systor-apis.pdf)) benchmarked io_uring against libaio and SPDK with fio doing 4 KiB random O_DIRECT reads on Intel P3600 NVMe drives, kernel 5.13. They ran io_uring three ways: plain (`iou`), with completion polling (`iou+p`, fio's hipri) and with SQPOLL plus polling (`iou+k`, sqthread_poll).

The result that matters for this course is SQPOLL's. On **one core** it collapsed to about 13 KIOPS with an 8 ms median latency: the fio thread and the kernel poller fought over the single CPU. With **two cores**, one for each, it recovered to 260 KIOPS. The full comparison with SPDK (per-core rates for every API and when leaving the kernel pays) is lesson 10 of the optional kernel-bypass course.

Their scaling runs used one fio job per drive with twice as many cores as drives. Up to 10 drives, SQPOLL stayed 9% to 16% below SPDK and 27% to 45% above plain and polled io_uring. Once 2 cores per drive no longer fit in their 20 cores, pollers had to share CPUs: SQPOLL fell below plain io_uring at 12 drives and at 14 was the slowest of all, 5% below libaio. Their guidance: SQPOLL can approach SPDK while keeping the kernel's file systems and services, but budget a spare core per poller; without spare cores, `iou+p` is the safer choice. Read the shapes, not the absolute numbers: one drive model and a 5.13 kernel.

**NVMe passthrough.** The normal path turns a read into a block-layer request: split to device limits, possibly merged with neighbours, scheduled, then turned into an NVMe command. Joshi and colleagues (Samsung and Meta, [FAST 2024](https://www.usenix.org/conference/fast24/presentation/joshi)) upstreamed another path, **I/O Passthru**. Each NVMe namespace also gets a character device, `/dev/ngXnY` (ng for NVMe generic) next to the block device `/dev/nvmeXnY`, and an `IORING_OP_URING_CMD` SQE carries a raw NVMe command to it.

The passthrough command structure carried in the SQE is 72 bytes (the paper's "about 80 bytes" is the older ioctl structure) and a normal SQE has 16 spare, so the ring is created with `IORING_SETUP_SQE128` (128-byte SQEs, the `cmd` area at the end of the struct in lesson 2), and `IORING_SETUP_CQE32` for commands that return extra results. The paper stresses that this does not bypass the block layer: passthrough still uses blk-mq queues, tag management and timeouts, but skips splitting, merging and I/O scheduling.

**Animation: Two io_uring paths to the same NVMe drive**
1. Block path: IORING_OP_READ on /dev/nvme0n1 builds a block request that may be split, merged and scheduled before the driver turns it into an NVMe command.
2. Passthrough: IORING_OP_URING_CMD on /dev/ng0n1 carries the NVMe command itself in a 128-byte SQE. It skips split, merge and scheduling but still uses blk-mq tags and timeouts.

Their numbers: one CPU core running `t/io_uring` (fio's small io_uring benchmark tool), 512-byte random reads at depth 128 in batches of 32, registered buffers plus polling, on an SSD rated for 5M IOPS. With the default kernel configuration the block path reached 2.9M IOPS and passthrough 3.9M. With the Spectre and Meltdown mitigations (retpolines, page table isolation) turned off, block reached 3.83M and passthrough saturated the drive at 5M. The submission handler took 209 ns on the block path and 144 ns for passthrough. The paper's abstract summarizes fio peak workloads as 16% to 40% higher IOPS than the block path; fio's `io_uring_cmd` engine (since fio 3.31) runs the same path.

**Animation: Single-core 512 B random-read peak (Joshi et al. 2024)**
1. Default kernel config, registered buffers plus polling, one core: block path 2.9M IOPS, passthrough 3.9M, about 35% more.
2. Same test with CONFIG_RETPOLINE and CONFIG_PAGE_TABLE_ISOLATION off: 3.83M versus 5M, where the SSD itself is the limit. Mitigation settings move these numbers a lot.

> **key:** Benchmark storage with fio on O_DIRECT and check the achieved depth. Depth hides device latency until the CPU per I/O becomes the cap; registered buffers and files, polling and passthrough all lower that cap. SQPOLL needs a spare core per poller, or it is the slowest option.

**Quiz:** A storage node has 8 NVMe drives and 8 cores, all busy with application threads. A benchmark blog shows `sqthread_poll=1` beating every other io_uring mode. What does the SYSTOR 2022 study suggest for this node?
A. Use plain io_uring or completion polling (hipri): SQPOLL needs a spare core per poller thread, and without one it collapsed below libaio in their tests
B. Use SQPOLL everywhere: zero system calls always wins
C. Use libaio, since io_uring is slower on NVMe
D. Use SQPOLL with registerfiles off

*Answer:* A. Use plain io_uring or completion polling (hipri): SQPOLL needs a spare core per poller thread, and without one it collapsed below libaio in their tests. SQPOLL's advantage came from dedicating cores to kernel pollers: within 9% to 16% of SPDK with 2 cores per drive, but the slowest library once pollers had to share cores. With no spare cores here, polled completions (`iou+p`) avoid the extra threads and matched SPDK at low and medium load in their runs.

**Quiz:** A fio run on a drive with about 80 us read latency shows 12K IOPS at iodepth=1 and 95K at iodepth=8. A colleague concludes the software stack must be slow at depth 1. What does Little's law say?
A. The colleague is right: depth should not change IOPS
B. Depth 1 can never exceed 1 / 80 us = 12,500 IOPS, so 12K is the device latency bound; depth 8 allows up to 100,000, and 95K is near that
C. IOPS should grow with the square of the depth
D. The difference proves the drive caches reads at higher depth

*Answer:* B. Depth 1 can never exceed 1 / 80 us = 12,500 IOPS, so 12K is the device latency bound; depth 8 allows up to 100,000, and 95K is near that. Throughput is in-flight requests divided by latency: 1 / 80 us is 12,500 per second and 8 / 80 us is 100,000. Both results sit near their bounds, so the device latency, not the software, sets them. Software cost only shows once the curve flattens below depth / latency.

## Sources

- [Jens Axboe, Efficient IO with io_uring (paper, 2019)](https://web.archive.org/web/2023/https://kernel.dk/io_uring.pdf)
- [io_uring(7) man page](https://man7.org/linux/man-pages/man7/io_uring.7.html)
- [io_uring_setup(2) man page](https://man7.org/linux/man-pages/man2/io_uring_setup.2.html)
- [io_uring_enter(2) man page](https://man7.org/linux/man-pages/man2/io_uring_enter.2.html)
- [io_uring_register(2) man page](https://man7.org/linux/man-pages/man2/io_uring_register.2.html)
- [io_uring_queue_init(3) liburing man page](https://man7.org/linux/man-pages/man3/io_uring_queue_init.3.html)
- [io_uring_sqpoll(7) man page](https://man7.org/linux/man-pages/man7/io_uring_sqpoll.7.html)
- [io_uring_multishot(7) man page](https://man7.org/linux/man-pages/man7/io_uring_multishot.7.html)
- [io_uring_provided_buffers(7) man page](https://man7.org/linux/man-pages/man7/io_uring_provided_buffers.7.html)
- [liburing wiki: io_uring and networking in 2023](https://github.com/axboe/liburing/wiki/io_uring-and-networking-in-2023)
- [LWN: The rapid growth of io_uring (2020)](https://lwn.net/Articles/810414/)
- [Google Security Blog: Learnings from kCTF VRP's 42 Linux kernel exploits](https://security.googleblog.com/2023/06/learnings-from-kctf-vrps-42-linux.html)
- [io_uring_register_iowq_max_workers(3) man page](https://man7.org/linux/man-pages/man3/io_uring_register_iowq_max_workers.3.html)
- [io_uring_prep_send(3) man page (bundles, provided-buffer sends)](https://man7.org/linux/man-pages/man3/io_uring_prep_send.3.html)
- [io_uring_prep_send_zc(3) man page](https://man7.org/linux/man-pages/man3/io_uring_prep_send_zc.3.html)
- [io_uring_prep_cancel(3) man page](https://man7.org/linux/man-pages/man3/io_uring_prep_cancel.3.html)
- [io_uring_prep_link_timeout(3) man page](https://man7.org/linux/man-pages/man3/io_uring_prep_link_timeout.3.html)
- [io_uring_prep_msg_ring(3) man page](https://man7.org/linux/man-pages/man3/io_uring_prep_msg_ring.3.html)
- [Linux kernel docs: io_uring zero copy Rx](https://docs.kernel.org/networking/iou-zcrx.html)
- [Linux kernel source: io_uring/ (io_uring.c, io-wq.c, net.c)](https://github.com/torvalds/linux/tree/master/io_uring)
- [fio documentation](https://fio.readthedocs.io/en/latest/fio_doc.html)
- [Linux kernel docs: null block device driver](https://docs.kernel.org/block/null_blk.html)
- [Didona et al., Understanding Modern Storage APIs: libaio, SPDK, and io_uring (SYSTOR 2022)](https://atlarge-research.com/pdfs/2022-systor-apis.pdf)
- [Joshi et al., I/O Passthru: Upstreaming a flexible and efficient I/O Path in Linux (FAST 2024)](https://www.usenix.org/conference/fast24/presentation/joshi)
