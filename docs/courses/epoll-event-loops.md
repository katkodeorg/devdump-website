# epoll and event loops: serving many sockets from one thread

Why thread-per-connection and select or poll stop scaling, how epoll works inside, edge triggering, a complete server with backpressure, loop timers, multi-core accept, and kqueue and IOCP.

Storage, I/O and distributed · Core · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/epoll-event-loops

Why it matters: epoll is a syscall interface and event loops replace thread-per-connection.

Prerequisites: [System calls and mmap](https://devdump.katkode.com/courses/system-calls-mmap.md), [Processes, threads and the real cost of a context switch](https://devdump.katkode.com/courses/processes-threads-context-switches.md)

## What you will learn

- Explain why thread-per-connection and busy-polling waste resources on mostly idle connections
- Compute the per-call cost of select and poll versus epoll_wait for n watched and k ready descriptors
- Trace how a packet reaches epoll_wait and why level-triggered items are re-queued but edge-triggered ones are not
- Build an edge-triggered server that handles partial reads and writes, backpressure and safe teardown
- Predict event loop latency when callbacks block, measure loop lag, and decide what belongs on a thread pool
- Choose a timer structure (heap, timing wheel, lazy reset) for many per-connection timeouts
- Compare accept-distribution designs across cores and explain thundering herds and LIFO imbalance
- Contrast epoll with kqueue and IOCP, and readiness (reactor) with completion (proactor) APIs

## Lesson 1: Why one thread per connection stops scaling

A network server spends most of its life waiting. A chat client sends a message every few seconds, a browser keeps an idle keep-alive connection open, a slow phone uploads a request over a bad link. Each connection is a **socket**, which the program sees as a file descriptor (a small integer such as 5).

By default `read` on a socket is **blocking**: if no bytes have arrived, the kernel puts the calling thread to sleep until some do. That makes the simplest server design obvious: accept a connection, start a thread for it, and let that thread call `read`, handle the request, `write` the reply and loop.

Thread-per-connection is easy to write because each thread's code is a straight line, and the OS scheduler gives every client a fair turn. The cost shows up when connections are many and mostly idle. Each thread is a kernel task with its own stack (under glibc the default stack size comes from the `RLIMIT_STACK` limit, or 2 MB on most architectures when that limit is unlimited, per [pthread_create(3)](https://man7.org/linux/man-pages/man3/pthread_create.3.html)), and every hand-off between threads is a context switch, which you met in the prerequisite course. `RLIMIT_STACK` is the per-process limit on stack size, the value the shell command `ulimit -s` reports.

Dan Kegel's page on the **C10K problem** (the name means ten thousand concurrent connections) asked exactly this: how should one server handle ten thousand clients at once, when the hardware clearly could?

**Animation: Three clients over 100 ms: three threads versus one loop**
1. Thread-per-connection: each client gets a thread. Data for A, B and C arrives at 10, 40 and 70 ms, and each request takes 2 ms of CPU. The rest of the time every thread sleeps inside read.
2. Event loop: one thread asks the kernel to wait on all three sockets at once, then runs a short handler for whichever socket is ready. Same work, one thread.
3. Side by side: the loop thread is busy for 6 ms out of 100 (6 percent). The three-thread design does the same 6 ms of work but keeps three sleeping threads, and at 10,000 clients it keeps 10,000.

The first idea for using one thread is **nonblocking I/O**. Set the `O_NONBLOCK` flag on each socket and `read` never sleeps: if no data is queued it fails at once with the error `EAGAIN` (also spelled `EWOULDBLOCK`). The kernel's own comment for `EAGAIN` reads "try again": nothing is there yet, so come back later. Then loop over every socket and try to read from each one.

**Predict:** A naive single-thread server keeps 10,000 nonblocking sockets and calls read on each of them in turn. Right now 5 of them have data. How many system calls does one pass make, and what happens when no client sends anything for a minute?

*Answer:* One pass makes **10,000** `read` calls, and **9,995** of them fail with `EAGAIN`. When nobody sends anything, the loop keeps spinning through all 10,000 sockets, burning a full CPU core to learn nothing.

What is missing is a way to ask the kernel *which* sockets can make progress, and to sleep until at least one can.

**Animation: System calls per pass with 10,000 connections**
1. 5 sockets have data. Spinning costs 10,000 reads. Asking the kernel first costs 1 wait call plus 5 reads, so 6 system calls.
2. 500 sockets have data. Spinning still costs 10,000. Asking first costs 1 plus 500, so 501: the work now follows the number of active sockets, not the number of open ones.

> **key:** **Readiness notification**: you give the kernel a set of file descriptors and it tells you which ones can do I/O right now without blocking. You still perform the `read` or `write` yourself. An **event loop** is a thread that repeatedly waits for readiness, then runs a short handler (a *callback*) for each ready descriptor.

Readiness is not only "bytes arrived". A server meets four kinds; the build-it lesson (lesson 5) relies on the first three, and the fourth matters when the server itself connects out, as a proxy does:

- **Readable**: bytes are queued, or the peer closed its side, in which case `read` returns 0.
- **Writable**: the socket's send buffer has room, so `write` will take at least some bytes.
- **Listener readable**: a listening socket counts as readable when a new connection waits to be taken, so `accept` will not block ([accept(2)](https://man7.org/linux/man-pages/man2/accept.2.html)).
- **Connect finished**: a nonblocking `connect` to another server returns `EINPROGRESS` at once. The socket turns writable when the attempt ends, and `getsockopt` with `SO_ERROR` then says whether it worked (0) or which error it hit ([connect(2)](https://man7.org/linux/man-pages/man2/connect.2.html)).

Linux has three readiness interfaces. `select` and `poll` are old and portable; **epoll** is Linux specific, added in kernel 2.5.44, and designed to scale to large numbers of watched descriptors. Other systems have their own: FreeBSD and macOS have `kqueue`, Solaris had `/dev/poll` and event ports. The next lesson shows why `select` and `poll` were not enough.

> **warn:** Readiness is a hint, not a promise. The [select(2)](https://man7.org/linux/man-pages/man2/select.2.html) page warns that a socket can be reported readable and a following read can still block, for example when the arrived packet had a bad checksum and was dropped. That is why event loops always use nonblocking sockets.

**Quiz:** A server handles 20,000 mostly idle WebSocket connections with one thread per connection. Which cost grows directly with the number of *idle* connections?
A. CPU time spent parsing requests
B. A sleeping thread, with its own stack and kernel task, for every connection
C. Network bandwidth used by the replies
D. The number of bytes each request contains

*Answer:* B. A sleeping thread, with its own stack and kernel task, for every connection. Parsing and bandwidth scale with *active* traffic. An idle connection does no work, but in thread-per-connection it still owns a whole thread: a stack, a kernel task, and a place in the scheduler. An event loop keeps only a small per-connection record instead. Goroutines and Java virtual threads keep the thread-per-connection style in your code, but a waiting one parks on an epoll loop inside the runtime.

**Quiz:** Why do event loops set O_NONBLOCK on every socket even though they only read sockets the kernel reported as ready?
A. Because epoll refuses to watch blocking sockets
B. Because nonblocking reads are faster to copy
C. Because readiness can be spurious, and one blocking read would stall every other client on the loop
D. Because blocking sockets cannot be written to

*Answer:* C. Because readiness can be spurious, and one blocking read would stall every other client on the loop. epoll watches blocking sockets just fine. But a readiness report is only a hint: the data may have been discarded, or another thread may have consumed it. With a blocking socket that read would put the only loop thread to sleep, and every other connection would wait with it.

## Lesson 2: select and poll: readiness that costs O(n) per call

`select(nfds, readfds, writefds, exceptfds, timeout)` takes three **fd_sets**: `readfds` holds descriptors to watch for reading, `writefds` for writing, and `exceptfds` for exceptional conditions such as urgent TCP data, while `timeout` caps the wait. An fd_set is a bitmap: bit *i* set means "watch descriptor *i*". `nfds` is the highest descriptor you care about plus one, so the kernel knows how many bits to look at. On return, the kernel **overwrites** each set so that only the ready descriptors keep their bit. The man page calls this value-result design an error: because your input is destroyed, you must rebuild every set before each call.

**Animation: One select call on a 16-bit readfds**
1. Before the call: the program sets bits 3, 5, 8 and 12 (four sockets) and passes nfds = 13, one more than the highest descriptor.
2. Inside the kernel: it walks every bit from 0 to 12 and asks each watched file whether it is readable. The work follows nfds, not the number of ready sockets.
3. On return: only socket 8 had data, so select returns 1 and the set now holds a single bit. The record of what you were watching is gone.
4. Before the next call the program must set bits 3, 5, 8 and 12 again. A server watching thousands of sockets rebuilds and re-sends the whole bitmap on every loop iteration.

> **warn:** glibc fixes `FD_SETSIZE`, the number of bits in an fd_set, at **1024**, and passing a descriptor of 1024 or higher to the `FD_SET` macros (`FD_SET`, `FD_CLR` and `FD_ISSET` set, clear and test one bit) is undefined behavior. A busy server easily has descriptors above 1023, so select can corrupt memory there (or abort, in fortified builds). The man page says all modern applications should use poll or epoll instead.

`poll(fds, nfds, timeout)` replaces bitmaps with an array of `struct pollfd` entries, one per descriptor. Each entry holds a 4-byte `fd`, a 2-byte `events` mask of what to watch for, and a 2-byte `revents` mask of what actually happened, so 4 + 2 + 2 = 8 bytes each. You fill `events`, the kernel fills `revents`, so the input survives and there is no 1024 limit.

The cost per call is still linear. Reading the kernel's `fs/select.c`, one `poll` call copies the whole array into the kernel, calls the poll check (each file's own function that reports whether it is ready right now) of **every** entry, and, during that same scan, adds the thread to the wait queue (the kernel's per-file list of sleepers to wake when its state changes) of every one of the files, so it can sleep if nothing is ready. On return it writes `revents` back for every entry. Nothing is remembered between calls.

Write $n$ for the number of watched descriptors and $k$ for how many are ready on a given call. A busy server has large $n$ but, at any instant, small $k$: most connections are idle. The next lesson's epoll splits poll in two: `epoll_ctl` registers a descriptor with the kernel once, and `epoll_wait` returns only the ready ones.

$$
W_{\text{poll}} \propto n \qquad\qquad W_{\text{epoll\_wait}} \propto k
$$
*W is the work the kernel does for one call. poll pays for every watched descriptor on every call. epoll (next lesson) pays for registration once, then each wait pays only for the ready ones.*

**Animation: Descriptors examined per wait call**
1. 1 in 1,000 connections is ready per call. At 10,000 connections poll examines 10,000 entries; epoll_wait hands back 10. Simplified model: it counts entries, not nanoseconds.
2. 10 percent ready: the gap shrinks to 10x. The more connections are active at once, the less a ready list saves.
3. Everything ready on every call: the two curves meet. With few or always-busy descriptors poll is not slower in this model, and epoll adds an epoll_ctl system call for every change of interest.

**Predict:** A server polls 10,000 sockets and 5 are ready. How many bytes does one poll call copy into the kernel, and how many bytes of results does epoll_wait copy out for the same 5 ready sockets on x86-64?

*Answer:* poll copies the full array in: 10,000 x 8 bytes = **80,000 bytes**, then writes `revents` back for all 10,000 entries.

`epoll_wait` copies out only the ready events. The kernel's `struct epoll_event` is a 4-byte event mask plus an 8-byte data field, packed to **12 bytes** on x86-64, so 5 events are **60 bytes**. Packed means the compiler adds no padding: normally it would align the 8-byte field to an 8-byte boundary, insert 4 empty bytes, and make the struct 16 bytes. The interest set never crosses the boundary again after `epoll_ctl` registered it.

**Quiz:** A server uses select and keeps a single fd_set variable that it fills once at startup and passes to every call. What goes wrong?
A. Nothing, select remembers the interest set inside the kernel
B. After the first return the set holds only the ready descriptors, so later calls stop watching the others
C. select returns EINVAL because the set is reused
D. The kernel doubles the set size on each call

*Answer:* B. After the first return the set holds only the ready descriptors, so later calls stop watching the others. fd_sets are value-result arguments: select overwrites them with the ready subset. Reusing the same variable means each call watches only what was ready last time, and idle connections silently drop out. You must copy the master set before every call, which is part of why per-call cost is O(n).

**Quiz:** A proxy holds 50,000 mostly idle connections and wakes about 1,000 times per second. Which change cuts per-wakeup kernel work the most?
A. Switch from poll to select
B. Raise FD_SETSIZE to 65536 and keep select
C. Move to epoll so the kernel keeps the interest set and returns only ready descriptors
D. Call poll with a timeout of 0

*Answer:* C. Move to epoll so the kernel keeps the interest set and returns only ready descriptors. With poll every wakeup copies and scans 50,000 entries, so the scan repeats 1,000 times a second. epoll stores the interest set in the kernel once and each wait touches only ready items. select is worse (bitmap rebuilds, 1024 limit), and a zero timeout only turns waiting into spinning.

## Lesson 3: Inside epoll: interest list, ready list, epoll_wait

epoll splits poll's single call into a setup step and a wait step. An **epoll instance** is a kernel object that you reach through its own file descriptor. The [epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html) page describes it as a container for two lists:

- the **interest list**: every descriptor you registered, with the events you want;
- the **ready list**: references to the subset that are ready for I/O, filled in by the kernel as I/O happens.

Three system calls manage it:

1. `epoll_create1(0)` creates an instance and returns its descriptor, which the other two calls take as `epfd`. The 0 means no flags; the 1 marks the newer version of `epoll_create`, whose size argument is now ignored.
2. `epoll_ctl(epfd, op, fd, &ev)` with `op` = `EPOLL_CTL_ADD`, `EPOLL_CTL_MOD` or `EPOLL_CTL_DEL` edits the interest list. `ev.events` is a bit mask such as `EPOLLIN` (readable) or `EPOLLOUT` (writable); `ev.data` is 8 bytes the kernel stores and hands back untouched, usually a pointer to your connection struct.
3. `epoll_wait` takes `epfd`, an `events` array to fill, its length `maxevents`, and a `timeout`. It blocks until something is on the ready list, then copies up to `maxevents` entries into your array. `timeout` is in milliseconds: -1 waits forever, 0 returns immediately. Two variants exist: `epoll_pwait` also takes a signal mask applied atomically for the wait, and `epoll_pwait2` (Linux 5.11) takes a nanosecond `timespec` timeout.

**Animation: How a packet reaches epoll_wait**
1. epoll_ctl ADD registers sockets 5, 6 and 7. Each becomes an entry in the interest list, and epoll hooks a callback onto each socket's wait queue (dashed). This is paid once per socket, not per wait.
2. The thread calls epoll_wait. The ready list is empty, so the thread sleeps. No socket is scanned while it sleeps.
3. A packet arrives for socket 6. The network stack wakes the socket's wait queue, which runs epoll's callback: it appends socket 6 to the ready list and wakes the sleeping thread.
4. epoll_wait copies the one ready entry (events = EPOLLIN, plus the stored data field) to user space and returns 1. The other two sockets cost nothing.
5. Data arrives on sockets 5 and 7 together. Both callbacks queue entries. A call with maxevents = 1 returns one of them; the next call returns the other, because epoll_wait round-robins through ready items that do not fit.

The diagram follows the kernel source, [fs/eventpoll.c](https://github.com/torvalds/linux/blob/master/fs/eventpoll.c): each instance holds a red-black tree of `epitem` structs (the interest list, keyed by the descriptor and its open file) and a linked list `rdllist` (the ready list). `ep_poll_callback` runs when a watched file wakes its waiters and links the item onto the ready list. `epoll_wait` re-checks each item on that list and copies out the ones that still have events. A level-triggered item that was copied out is then put back on the ready list, so the next `epoll_wait` checks it again; an edge-triggered item is not. Lesson 4 shows what that one difference does.

That is the whole trick: the expensive part, noticing readiness, happens at the moment a socket's state changes, driven by the device, instead of the waiting thread scanning everything.

```
int ep = epoll_create1(0);
struct epoll_event ev = { .events = EPOLLIN };
ev.data.ptr = conn;            /* returned verbatim by epoll_wait */
epoll_ctl(ep, EPOLL_CTL_ADD, conn->fd, &ev);

struct epoll_event evs[64];
int n = epoll_wait(ep, evs, 64, timeout_ms);
for (int i = 0; i < n; i++) {
    struct conn *c = evs[i].data.ptr;
    if (evs[i].events & (EPOLLERR | EPOLLHUP)) close_conn(c);
    else if (evs[i].events & EPOLLIN) on_readable(c);
}
```
*Storing a pointer in data lets the loop find its per-connection state with no lookup. EPOLLERR (an error on the descriptor) and EPOLLHUP (hang up, for example the connection was fully closed) are always reported, even if you did not ask for them.*

**Animation: A tiny epoll server, step by step**
1. Setup. A fresh process has descriptors 0 to 2, the listening socket got 3, so the epoll instance gets 4. The listening socket is registered for EPOLLIN, which fires when a connection is waiting.
2. The loop blocks in epoll_wait with timeout -1. A client connects, the listener becomes readable, and the call returns 1.
3. The ready descriptor is the listener, so accept4 takes the new connection and makes it nonblocking in the same call. It gets descriptor 5, the lowest free number.
4. The new socket joins the interest list. From now on the kernel watches it with no further work from the loop.
5. Back in epoll_wait. Client 5 sends 100 bytes and a second client connects in the same instant, so one call returns 2 events.
6. Event 0 is socket 5: read returns the 100 queued bytes and the handler runs. A return of 0 would mean the peer closed.
7. Event 1 is the listener again: the second client is accepted as descriptor 6 and registered. One wakeup served two unrelated events.

> **warn:** epoll cannot help with disk files. `epoll_ctl` fails with `EPERM` (operation not permitted) for a regular file or directory, and poll reports such files as always ready, because a disk read never becomes "ready" in advance: it just has to wait for the device. Event loops send file I/O to a thread pool (next lessons) or use io_uring, a newer Linux interface that accepts whole I/O operations and reports when they finish.

Each registration costs kernel memory: epoll(7) says roughly 160 bytes per watched descriptor on a 64-bit kernel, so 10,000 sockets take about 1.6 MB. The per-user cap `/proc/sys/fs/epoll/max_user_watches` defaults to 4 percent of low memory divided by that cost. Low memory is the RAM the kernel keeps permanently mapped in its own address space: under 1 GiB on a typical 32-bit x86 kernel, but all of it on a 64-bit kernel. On a 64-bit machine with 16 GiB of RAM (all of it counts as low memory there) the man page's estimate gives roughly 4 million watches (the exact default depends on the kernel's real per-item size and usable RAM). The arithmetic: 16 GiB is about 17.2 billion bytes, 4 percent of that is about 687 million bytes, and 687 million divided by 160 bytes is about 4.3 million.

**Quiz:** A loop calls epoll_wait(ep, evs, 64, -1). 200 sockets are ready. What happens to the 136 that do not fit?
A. They are dropped and will not be reported again until new data arrives
B. They stay ready; later epoll_wait calls round-robin through them
C. epoll_wait fails with EINVAL because maxevents is too small
D. The kernel grows the evs array to 200 entries

*Answer:* B. They stay ready; later epoll_wait calls round-robin through them. maxevents only limits how many entries one call copies out. The epoll_wait(2) notes say successive calls round-robin through the ready set, precisely so a few busy descriptors cannot starve the rest.

**Quiz:** Why can epoll_wait cost O(ready) while poll costs O(watched)?
A. epoll uses a faster hash function for file descriptors
B. epoll caches socket data in user space
C. The kernel keeps the interest set between calls and a per-socket callback adds an item to the ready list when its state changes
D. epoll checks only the first 1024 descriptors

*Answer:* C. The kernel keeps the interest set between calls and a per-socket callback adds an item to the ready list when its state changes. poll is stateless: each call re-sends and re-scans everything. epoll is stateful: registration happens once with epoll_ctl, and readiness is pushed onto a ready list by a wait-queue callback at the moment it happens. epoll_wait only drains that list.

## Lesson 4: Level-triggered versus edge-triggered, and reading until EAGAIN

epoll can report readiness in two ways. **Level-triggered** (LT, the default) reports a descriptor on every `epoll_wait` for as long as the condition holds: while unread bytes sit in the buffer, the socket keeps being reported. It has the same semantics as poll. **Edge-triggered** (ET, set with the `EPOLLET` flag) reports only when the state *changes*, for example when a new chunk of data arrives. The terms come from hardware interrupts: a level signal stays high, an edge is the moment it rises.

The epoll(7) page uses a five-step example with a pipe. Its read end `rfd` is registered, a writer writes 2 kB, the reader calls `epoll_wait`, reads only 1 kB, then calls `epoll_wait` again. Watch both modes side by side.

**Animation: The epoll(7) pipe example, LT and ET**
1. Step 1: rfd is added to the interest list. The pipe is empty, so neither mode has anything to report.
2. Step 2: the writer puts 2048 bytes into the pipe. For ET this arrival is the edge that generates an event.
3. Step 3: epoll_wait returns rfd in both modes. In ET mode this consumes the event that step 2 created.
4. Step 4: the reader reads 1024 bytes and stops. 1024 bytes are still queued. Nothing new arrived, so there is no new edge.
5. Step 5: LT sees 1024 unread bytes and returns rfd again. ET saw no change since step 3, so epoll_wait may block forever while data sits in the buffer and the peer waits for a reply.

Why does LT report the pipe again in step 5? The answer is a few lines in the loop that copies events out in [fs/eventpoll.c](https://github.com/torvalds/linux/blob/master/fs/eventpoll.c). For each item it takes off the ready list, the kernel first re-polls the file (`ep_item_poll`). If none of the requested events remain, the item simply stays off the list until the socket's wakeup callback, `ep_poll_callback`, queues it again.

If events remain, it copies them to user space and then branches on the item's flags. A level-triggered item is put straight back with `list_add_tail(&epi->rdllink, &ep->rdllist)`, and the source comment says why: "re-queue so the next epoll_wait() rechecks availability". An `EPOLLET` item is not re-added, and an `EPOLLONESHOT` item has its event mask cleared.

**Animation: What epoll_wait does with an item after copying it out**
1. Data arrives. The socket wakes its waiters, epoll's callback runs and links the item onto the ready list. Apart from epoll_ctl, which queues an item that is already ready when you add or modify it, this callback is the only way an item gets onto the list.
2. epoll_wait takes the item off the list and re-polls the socket. If the requested events are gone (someone already drained it), nothing is copied and the item stays off the list.
3. Events remain, so the item's event is copied into your array. For a level-triggered item the kernel then appends it to the ready list again: the next wait re-polls it and reports it while it stays ready.
4. An edge-triggered item is copied once and left off the list. Only a fresh wakeup from the socket, such as new bytes arriving, runs the callback and brings it back. That is the pipe example's step 5.
5. Cost: every still-ready LT item is re-polled on every wait, so LT costs grow with the number of descriptors that stay ready. Simplified: the kernel also parks callbacks that arrive mid-scan on a side list (ovflist).

So the man page gives two rules for edge-triggered use: use **nonblocking** descriptors, and wait for the next event **only after** `read` or `write` has returned `EAGAIN`. Until you see `EAGAIN`, assume the descriptor is still ready. For stream sockets (byte streams such as TCP) and pipes, a short read (fewer bytes than you asked for) also shows the buffer was drained, which saves the final call.

**Animation: Draining an edge-triggered socket**
1. One edge event arrived; 2500 bytes are queued. The first read takes 1024.
2. Still ready, so read again: another 1024 bytes.
3. The third read gets only 452 bytes. On a stream socket this short read already shows the buffer was drained.
4. The fourth read fails with EAGAIN: drained. Now it is safe to return to epoll_wait. Total: 4 reads, or 3 if you trust the short read on a stream socket.

Why choose ET at all? LT is forgiving but reports every still-ready descriptor on every wait. The classic trap is `EPOLLOUT`: a socket's send buffer usually has room, so in LT mode a socket registered for `EPOLLOUT` with nothing to send is reported on every call and the loop spins. LT code therefore adds `EPOLLOUT` with `EPOLL_CTL_MOD` only while output is pending. With ET, epoll(7) notes you can register `EPOLLIN | EPOLLOUT` once and skip those MOD calls.

> **warn:** Draining one busy descriptor to `EAGAIN` can starve the others, since a fast sender may never let the buffer empty. epoll(7) suggests keeping your own ready list: mark the connection ready, process a bounded chunk, and round-robin across all ready connections before waiting again.

More flags from [epoll_ctl(2)](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html), each with the failure it prevents:

- `EPOLLONESHOT`: after one event the descriptor is disabled until you re-arm it with `EPOLL_CTL_MOD`. Without it, two threads waiting on one epoll instance can each be handed the same socket and read different pieces of one request at once. Lesson 8 traces that race.
- `EPOLLRDHUP`: the peer closed or shut down its writing half. The peer's close still wakes the socket and produces an `EPOLLIN` event, but that event looks the same as new data, so code must `read` until it gets 0 to find out. With `EPOLLRDHUP` the event itself says the peer is done writing, which epoll_ctl(2) calls especially useful for detecting peer shutdown under edge triggering.
- `EPOLLEXCLUSIVE` (Linux 4.5): when several epoll instances watch one listening socket, a new connection wakes one or more of them instead of all. Without it you get a thundering herd: every waiter wakes, one wins `accept`, the rest find nothing. Lesson 8 covers it.

> **warn:** Closing a descriptor removes it from the interest list only when **every** descriptor referring to the same open file is closed. If a `dup` or a `fork` left another copy open, events can keep arriving for a number you already closed. Call `EPOLL_CTL_DEL` before closing when duplicates may exist.

> **key:** Level-triggered asks "is it ready now?" on every wait. Edge-triggered says "it just became ready" once. With ET you own the state: read or write until `EAGAIN`, or remember that the connection is still ready. Go's runtime, Rust's mio (under Tokio) and nginx register sockets edge-triggered, so their code reads until `EAGAIN`; Python's asyncio and Redis use level-triggered epoll.

**Quiz:** An ET server reads one 4096-byte chunk per event and then returns to epoll_wait. A client uploads 10,000 bytes in one burst and waits for a reply. What happens?
A. The server reads all 10,000 bytes over three wakeups
B. epoll_wait returns EAGAIN
C. The kernel splits the burst into three separate edge events
D. The server reads 4096 bytes and may never be woken for the remaining 5904, so the client hangs

*Answer:* D. The server reads 4096 bytes and may never be woken for the remaining 5904, so the client hangs. Once all the bytes are queued, nothing new arrives after the first 4096 are read, so there is no new edge, and epoll_wait can block forever with 5904 bytes in the buffer. This is exactly step 5 of the epoll(7) example. Fix: read until EAGAIN, or until a short read on a stream socket.

**Quiz:** A level-triggered server registers every connection with EPOLLIN | EPOLLOUT and leaves it that way. CPU sits at 100 percent even with no traffic. Why?
A. EPOLLOUT is invalid without EPOLLET
B. Idle sockets almost always have send-buffer space, so each one is reported writable on every epoll_wait and the loop never sleeps
C. epoll_wait ignores the timeout when EPOLLOUT is set
D. The kernel rescans the interest list on every call

*Answer:* B. Idle sockets almost always have send-buffer space, so each one is reported writable on every epoll_wait and the loop never sleeps. Level-triggered means "report while the condition holds". Writable is true for nearly every idle socket, so every wait returns immediately with work that is not real. Register EPOLLOUT only while you have unsent data (EPOLL_CTL_MOD), or use ET.

## Lesson 5: Build it: an edge-triggered echo server with buffers and backpressure

Each mechanism so far was shown alone. A real server needs them together, and most epoll bugs live in the seams: messages split across reads, replies that do not fit, clients that send but never read, and connections closed in the middle of a batch.

The goal is a **line echo server**: every line a client sends (bytes up to a newline) comes back unchanged. A tiny example shows the first problem. A client sends `hel`, then `lo\nwor`, then `ld\n`. TCP is a byte stream, so reads return whatever has arrived, not whole messages, and the server must stitch `hello` and `world` together itself.

Each connection gets a small struct, pointed to by `data.ptr`: an **input buffer** holding a partial line, an **output buffer** holding bytes the kernel has not yet accepted, and two flags. The full program is about 130 lines of C for Linux; it was syntax-checked against the man-page declarations but **not run**, because the runs for this course were on macOS, which has no epoll. A kqueue twin (lesson 9) with the same buffers, framing and water marks was run on macOS against local test clients, and the outputs below come from it. It differs in details: it pauses by disabling its read filter, and it skips later events for a closed connection instead of keeping a dead list.

```
struct conn {
    int fd, closed, paused;          /* paused: stopped reading */
    char in[16384]; size_t inlen;    /* partial line kept between reads */
    char *out; size_t outlen, outcap;
    struct conn *next_dead;          /* freed after the batch */
};

static int spare_fd = -1;  /* startup: spare_fd = open("/dev/null", O_RDONLY) */

static void accept_all(int lfd) {    /* lfd is registered EPOLLIN | EPOLLET */
    for (;;) {
        int fd = accept4(lfd, NULL, NULL, SOCK_NONBLOCK | SOCK_CLOEXEC);
        if (fd < 0) {
            if (errno == EAGAIN || errno == EWOULDBLOCK) return; /* drained */
            if (errno == EINTR || errno == ECONNABORTED || errno == EPROTO ||
                errno == ENETDOWN || errno == ENETUNREACH ||
                errno == EHOSTUNREACH) continue;   /* take the next one */
            if ((errno == EMFILE || errno == ENFILE) && spare_fd >= 0) {
                close(spare_fd);                 /* out of descriptors: */
                int s = accept(lfd, NULL, NULL); /* free the spare, take one */
                if (s >= 0) close(s);            /* connection and drop it */
                spare_fd = open("/dev/null", O_RDONLY | O_CLOEXEC);
                continue;
            }
            return;                  /* other errors: log and stop */
        }
        struct conn *c = calloc(1, sizeof *c);
        c->fd = fd;
        struct epoll_event ev = {
            .events = EPOLLIN | EPOLLOUT | EPOLLRDHUP | EPOLLET,
            .data.ptr = c };
        epoll_ctl(ep, EPOLL_CTL_ADD, fd, &ev);   /* registered once */
    }
}
```
*Stage 1, accepting. The listener must be nonblocking too, or the final accept4, the one that should return EAGAIN, blocks the whole loop. accept4 makes each new socket nonblocking in the same call; on Linux it does not inherit O_NONBLOCK from the listener (accept(2)). IN and OUT are registered once. When the process runs out of descriptors (EMFILE), the waiting connection produces no new edge and the listener would stall, so the spare descriptor is given up to accept that connection and close it at once. Also raise the open-file limit, whose usual default of 1,024 is far below 10,000 connections.*

**Predict:** The listener is edge-triggered and the handler calls accept4 once per event. Three clients finish their handshakes in the same instant, then nobody connects for a minute. How many get served during that minute?

*Answer:* Only **one**. The three connections sit in one accept queue and produce one edge. One `accept4` takes the first; the other two wait in the queue, and with ET no new event arrives until a fourth client connects. That is why `accept_all` loops until `EAGAIN`.

accept(2) adds two more cases: `ECONNABORTED` means one queued connection died before you took it, so try the next; and on Linux, network errors already pending on the new socket (such as `EPROTO` or `ENETUNREACH`) come back from `accept` itself, and the man page says to retry, so call `accept4` again instead of stopping.

Stage 2 is **framing**: turning a byte stream into lines. The read handler reads into the space left in `in`, cuts off every complete line into the output buffer, and slides the leftover partial line to the front for next time. With ET it keeps reading until `EAGAIN`, as lesson 4 required.

**Animation: Framing three reads into two lines**
1. First event: read returns the 3 bytes hel. No newline yet, so nothing is queued and all 3 bytes stay in the input buffer.
2. The next read fails with EAGAIN: drained. The handler returns with a partial line kept in the struct, not lost.
3. Second event: lo, newline, wor arrives (6 bytes). The buffer now holds hello, newline, wor: 9 bytes.
4. memchr finds the newline at offset 5, so the 6-byte line hello plus newline goes to the output buffer. The search continues after it and finds no more newlines.
5. The 3-byte tail wor slides to the front, and flush_out sends the queued line.
6. Third event: ld plus newline completes world. The kqueue twin sent back exactly hello and world, one per line.

Stage 3 is the **write path**. `send` on a nonblocking socket takes only what fits in the socket's send buffer and returns that count; when nothing fits it fails with `EAGAIN` ([send(2)](https://man7.org/linux/man-pages/man2/send.2.html)). So `flush_out` keeps the unsent remainder in `out` and returns, and the next `EPOLLOUT` edge, which fires when buffer space frees up, calls it again.

This is where ET pays off: `EPOLLOUT` was registered once and needs no changes. With LT you must add `EPOLLOUT` with `EPOLL_CTL_MOD` only while `out` is non-empty and remove it when it drains, or the loop spins (lesson 4).

**Animation: A 10,000-byte reply into a 4,096-byte send buffer**
1. The echo of one 10,000-byte line is queued. The first send takes 4,096 bytes and returns that short count; 5,904 stay in the output buffer.
2. The loop tries again at once and gets EAGAIN: the send buffer is full because the client has not read yet. Return to epoll_wait with 5,904 bytes pending.
3. The client reads, buffer space frees up, and an EPOLLOUT edge arrives. on_writable flushes: send takes 4,096 more, then hits EAGAIN with 1,808 left.
4. A second writable edge sends the last 1,808 bytes and the buffer is empty. Total: 3 successful sends, 2 EAGAINs, 2 writable wakeups after the first try.

> **tip:** The trace above is the real log of the kqueue twin, with `SO_SNDBUF` set to 4,096 and a client that waited 0.5 s before reading. Two of three runs matched exactly; one had an extra `EAGAIN` wakeup (6 calls). On Linux the same setting gives other counts, because the kernel doubles the `SO_SNDBUF` value you set ([socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html)). The shape, not the numbers, is the lesson.

Stage 4 is **backpressure**. A client can send requests quickly and never read the replies. The server's `out` buffer then grows with every line, and nothing in the kernel stops it, because the server, not the kernel, owns that memory.

The fix is two thresholds. Above the **high-water mark** (64 KiB here) the server stops reading that client; below the **low-water mark** (16 KiB) it resumes. Stopping reads makes the client's bytes pile up in kernel socket buffers, which are bounded, so TCP flow control eventually blocks the client's sends. Under ET, "stop" just means do not call `read`. On resume, `on_writable` calls `on_readable` directly, because bytes already queued will not produce a new edge.

**Animation: A client that sends for 3 s and never reads (measured)**
1. Peak bytes in the server's output buffer, measured on the kqueue twin. Without a limit the server buffered 1,310,990,539 bytes (1,250.3 MiB) in 3 s. With the mark the peak was 76,643 bytes, less than one 16 KiB read past 64 KiB.
2. Server resident memory (ps) after the run: 1,253.4 MiB versus 1.6 MiB. With backpressure the client managed to send only 1.6 to 2.8 MB in 3 s (two runs): its own sends hit EAGAIN once kernel buffers filled.

Stage 5 is **teardown**. A connection ends in several ways, and each needs the same cleanup:

- `read` returns 0: the peer closed its writing side. It may still be reading, so a server that must deliver every reply stops reading and closes only after `out` drains; this echo server simply drops unsent output.
- `EPOLLRDHUP` arrives with `EPOLLIN`: the same news, without one more `read`.
- `EPOLLHUP` or `EPOLLERR`: reported even if you did not ask for them.
- `send` fails with `EPIPE` (the local end was shut down) or `ECONNRESET` (the peer reset the connection).

Sending with `MSG_NOSIGNAL` (or ignoring `SIGPIPE`) matters here: otherwise a send to a closed peer raises `SIGPIPE`, whose default action kills the whole server. `kill_conn` removes the descriptor from the interest list, closes it and puts the struct on a **dead list**, but does not free it yet.

```
for (;;) {
    int n = epoll_wait(ep, evs, 64, -1);
    for (int i = 0; i < n; i++) {
        struct conn *c = evs[i].data.ptr;
        if (c == NULL) { accept_all(lfd); continue; }  /* listener */
        if (c->closed) continue;        /* killed earlier in this batch */
        uint32_t e = evs[i].events;
        if (e & (EPOLLERR | EPOLLHUP)) { kill_conn(c); continue; }
        if (e & EPOLLOUT) on_writable(c);
        if ((e & (EPOLLIN | EPOLLRDHUP)) && !c->paused) on_readable(c);
    }
    while (dead) {                      /* batch finished: now free */
        struct conn *d = dead; dead = d->next_dead;
        free(d->out); free(d);
    }
}
/* kill_conn(c): c->closed = 1; EPOLL_CTL_DEL; close(c->fd); push c on dead */
```
*Stage 6, the loop. The listener was registered with data.ptr = NULL. Structs die only after the whole batch, so a later event that names one finds closed set instead of freed memory.*

> **warn:** Why the dead list: one `epoll_wait` batch can hold events for several connections, and handling one may close another (a chat server's broadcast hits `EPIPE` on a peer, a proxy closes both halves). epoll(7) gives the example: in a batch of 100 events, event 47 closes the descriptor of event 13. If you `free` the struct at once, any later event in the batch that names it points at freed memory.

Stage 7 is **testing**. `nc 127.0.0.1 PORT` gives an interactive client: type lines and watch them come back. The two harder cases need a script: send a line in pieces with pauses between them (framing), and open a socket with a small receive buffer that sends for seconds without reading (backpressure). That is how the numbers above were produced, against 127.0.0.1 only.

> **key:** An epoll server is a set of small state machines: per connection, a partial input line, pending output and a paused flag. Read and write until `EAGAIN`, keep what did not fit, bound what you buffer with high and low water marks, and free connection state only after the batch that might still name it.

**Quiz:** A chat server handles a message from client A by writing it to every other client. The write to client B fails with EPIPE, so the handler calls `close(B->fd); free(B);` and the batch loop continues. B also has an EPOLLIN event later in the same batch. What happens?
A. Nothing: closing B's descriptor removed its pending event from the batch
B. epoll_wait returns EBADF on the next call
C. The kernel delays the event to the next batch
D. The loop reads evs[j].data.ptr, which still points at B's freed struct: a use-after-free

*Answer:* D. The loop reads evs[j].data.ptr, which still points at B's freed struct: a use-after-free. The events were already copied into your array before the handler ran; closing the descriptor cannot reach into that array. The later entry still holds B's old pointer. Mark B closed, skip events for closed connections, and free dead structs only after the batch, as the loop above does.

**Quiz:** A level-triggered server implements backpressure by simply not calling read once a client's output buffer passes 64 KiB, but leaves EPOLLIN registered. The client keeps sending. What happens?
A. epoll_wait reports the socket readable on every call, so the loop spins at full CPU without reading
B. It works the same as under ET
C. The kernel drops the client's extra bytes
D. epoll_wait blocks until the client stops sending

*Answer:* A. epoll_wait reports the socket readable on every call, so the loop spins at full CPU without reading. LT reports a descriptor while unread bytes remain, and the server is deliberately leaving them unread. Every epoll_wait returns at once with the same event. Under LT, pausing means removing EPOLLIN with EPOLL_CTL_MOD and adding it back below the low-water mark; under ET, not reading is enough.

## Lesson 6: Event loops in practice: libuv, timers, thread pools

An event loop wraps epoll in a few more ideas: **timers**, work that cannot use readiness, and wakeups from other threads. [libuv](https://docs.libuv.org/en/v1.x/design.html), the C library under Node.js, is a well documented example. It polls nonblocking sockets with the best mechanism on each platform: epoll on Linux, kqueue on macOS and the BSDs, event ports on SunOS, and IOCP (I/O completion ports) on Windows (a completion-based API: it reports finished operations rather than readiness).

libuv has two kinds of object. A **handle** is long-lived, such as a TCP socket or a timer, and does work while it is active; a **request** is a short-lived operation, such as one write or one file read. Idle, prepare and check handles are callbacks you attach to run once per loop iteration at fixed points, and Node's `setImmediate` queues its callbacks on a check handle. `uv_run` is the call that runs the loop.

**Animation: One iteration of the libuv loop**
1. Pending callbacks: I/O callbacks that the previous iteration deferred run first. Then idle and prepare handles run (prepare runs right before blocking).
2. The loop decides how long it may sleep: 0 if there is immediate work, otherwise until the nearest timer is due, or forever if there are no timers.
3. Poll: the thread blocks in epoll_wait for at most that timeout, then runs the callbacks of the I/O handles whose sockets became ready.
4. Check handles run right after polling (Node runs setImmediate callbacks here), then close callbacks for handles closed with uv_close.
5. The loop updates its notion of now and runs timers that are due. If the loop still has active handles or requests, it starts the next iteration; otherwise uv_run returns. uv_run also runs due timers once before the first iteration, which is why Node's event-loop guide draws the same cycle starting from timers. process.nextTick callbacks and promise microtasks are not a phase: Node runs them after each callback.

$$
\text{timeout} = \begin{cases} 0 & \text{stopping, nothing active, idle handles, or handles closing} \\ \min_i (t_i^{\text{due}}) - \text{now} & \text{if any timer is active} \\ \infty & \text{otherwise} \end{cases}
$$
*The libuv poll timeout: 0 if the loop is stopping, has no active handles or requests, has active idle handles, or has handles closing; else the earliest timer deadline minus now if a timer is active; else infinite. Timers need no extra kernel object: the loop sleeps no longer than the next deadline.*

The loop is **one thread running one callback at a time**. Every callback runs to completion before the loop can poll again, so a slow callback delays every other client and every timer. Node's guide "Don't Block the Event Loop" puts it as: Node is fast when the work for each client at any given time is small, and fair scheduling is now *your* job, because the OS no longer preempts one client in favor of another.

**Animation: One slow callback delays everything behind it**
1. epoll_wait returns 3 ready sockets at t = 0. Each callback takes 2 ms, the loop sleeps until the timer deadline and runs it on time at 10 ms.
2. Callback B parses a large request body for 40 ms. C waits until 42 ms, and the timer due at 10 ms runs at 44 ms: 34 ms late. Every other connection waits too.
3. Partitioned: B does 10 ms of work, then schedules the rest with setImmediate. C now finishes at 14 ms and the timer runs at 24 ms. Simplified: assumes one chunk per check phase and ignores other phases.

**Animation: Head-of-line delay inside one wakeup**
1. Simplified model: one wakeup returns k events and each callback costs c ms, so the last one waits (k - 1) x c. At k = 100 and c = 1 ms that is 99 ms.
2. With only 10 events per wakeup the same 1 ms callbacks add at most 9 ms. Latency on an event loop depends on how much work arrives together, not only on the slowest request.
3. At 200 events and 5 ms each the last callback waits 995 ms. Keeping c small (microseconds, not milliseconds) is what lets one loop serve many clients.

Some work cannot be made nonblocking. Disk files have no readiness (see the lesson on epoll internals), and `getaddrinfo`, the C library call that turns a host name into network addresses, blocks. libuv runs these on a **thread pool**: filesystem operations, DNS lookups (`getaddrinfo`, `getnameinfo`) and user work queued with `uv_queue_work`. The pool is global, shared by all loops, has **4 threads by default**, and can be resized at startup with the `UV_THREADPOOL_SIZE` environment variable up to 1024. Node also runs async `crypto.pbkdf2` and `crypto.scrypt` (deliberately slow password hashing functions; PBKDF2 stands for Password-Based Key Derivation Function 2) and zlib compression calls on it.

When a worker finishes, the result still has to reach the loop thread, as the next figure shows.

Why not let the worker run the callback itself? Because everything the callback touches (handles, buffers, in Node your JavaScript objects) belongs to the loop thread, and the loop is not thread-safe. The [libuv docs](https://docs.libuv.org/en/v1.x/threadpool.html) say `work_cb` runs on a pool thread and, once it completes, `after_work_cb` "will be called on the loop thread". Node's guide says the same from the other side: only the event loop may see your application's JavaScript state.

So the worker only hands the result back. In libuv's Linux source (`src/unix/async.c`) the wakeup is a write of the 8-byte value 1 to an [eventfd](https://man7.org/linux/man-pages/man2/eventfd.2.html), a kernel counter whose descriptor sits in the loop's epoll set and turns readable. Lesson 7 covers eventfd itself.

**Animation: How a thread-pool result gets back to the loop**
1. A callback on the loop calls uv_queue_work (or Node calls fs.readFile). The request goes on the pool's queue and the loop goes straight back to polling sockets.
2. A worker runs work_cb: the blocking file read or DNS lookup. It may block for milliseconds; only this worker waits.
3. Done. The worker puts the finished request on a done queue and writes 1 to the eventfd. It does not touch loop state or run the user's callback.
4. The eventfd counter is now nonzero, so it is readable, and epoll_wait on the loop thread returns it like any socket.
5. The loop drains the done queue and runs after_work_cb on its own thread, in order with every other callback. No locks are needed around connection state.

**Animation: 8 file reads of 10 ms each on the libuv pool**
1. Simplified model: 8 independent 10 ms reads submitted at once finish in ceil(8 / workers) rounds of 10 ms. With the default 4 threads that is 2 rounds, 20 ms, even though the loop thread is idle.

How do you see whether a loop is in trouble? Measure **event-loop lag**: schedule a timer and record how late it fires. The loop can only run the timer between callbacks, so lateness is a direct reading of how long callbacks hold the thread. Node has two built-ins in [perf_hooks](https://nodejs.org/api/perf_hooks.html):

- `monitorEventLoopDelay({ resolution })` samples that delay on a timer (10 ms by default) into a histogram reported in nanoseconds.
- `performance.eventLoopUtilization()` returns **ELU**: the share of time the loop spent outside its event provider, such as `epoll_wait`. ELU near 1 means the loop never sleeps.

On a Linux server you can also count system calls with [strace](https://man7.org/linux/man-pages/man1/strace.1.html): `strace -c -f -p PID` attaches and prints calls, errors and time per system call. A loop that makes many `epoll_wait` calls for few reads is waking for little work; many `EAGAIN` errors on `read` mean it reads more often than data arrives.

```
const { monitorEventLoopDelay, performance } = require('node:perf_hooks');
const BLOCK = Number(process.argv[2] || 0);   // ms of sync work every 100 ms
const h = monitorEventLoopDelay({ resolution: 10 }); h.enable();
const elu0 = performance.eventLoopUtilization();
const lags = []; let expected = performance.now() + 50;
const probe = setInterval(() => {             // how late does a 50 ms timer fire?
  const now = performance.now(); lags.push(now - expected); expected = now + 50;
}, 50);
const work = setInterval(() => {              // a callback that hogs the loop
  const end = performance.now() + BLOCK; while (performance.now() < end) {}
}, 100);
setTimeout(() => {
  clearInterval(probe); clearInterval(work); h.disable();
  const elu = performance.eventLoopUtilization(elu0).utilization;
  lags.sort((a, b) => a - b);
  console.log(BLOCK, lags.at(-1).toFixed(1), (h.percentile(99) / 1e6).toFixed(1), elu.toFixed(2));
}, 3000);
```
*Measured on macOS (Node 22, 3 s per run, five runs per setting). Prints BLOCK, worst lag, delay p99 (ms), ELU. BLOCK 0: 2.6 to 2.8, 12.3 to 12.6, 0.00 to 0.01. BLOCK 40: 40.0 to 41.2, 43.8 to 45.2, 0.39. Idle delay already reads about 12 ms at 10 ms sampling, so compare to that baseline.*

**Predict:** A Node service shows ELU 0.95 and a monitorEventLoopDelay p99 of 180 ms, while the machine's CPUs are 30 percent busy overall. Is the box overloaded? What is wrong?

*Answer:* Not the box: the **loop thread**. ELU counts only that thread, and 0.95 means it almost never waits in `epoll_wait`; a 180 ms p99 delay means callbacks hold it that long, so every timer and every other client waits behind them. Spare cores do not help a single thread. Split the long callbacks, or move CPU work to the thread pool or a worker thread.

To use more cores you run **several loops, one per thread**, because a libuv loop is not thread-safe. How connections get spread across those loops, and what goes wrong, is lesson 8. A readiness loop also still pays one system call per `read` or `write`; io_uring, covered in its own course, replaces that with shared submission and completion rings.

> **key:** An event loop scales because idle connections cost only a kernel watch and a small struct, and readiness is pushed to a ready list instead of scanned. It stays fast only if every callback is short: push disk I/O, DNS and CPU-heavy work to a pool, and split long jobs into chunks.

**Quiz:** A Node service handles 4 slow password hashes (crypto.pbkdf2, about 100 ms each) at the same moment that 4 requests call fs.readFile. With the default pool, what do the file reads experience?
A. They queue behind the hashes on the 4-thread pool, so they finish roughly 100 ms later than they otherwise would
B. Nothing, file reads use epoll and never touch the pool
C. They run on the loop thread and block it
D. Node starts 4 extra threads automatically for file I/O

*Answer:* A. They queue behind the hashes on the 4-thread pool, so they finish roughly 100 ms later than they otherwise would. Both async pbkdf2 and fs calls run on libuv's shared thread pool, which has 4 threads by default. The hashes occupy all 4, so the file reads wait about one hash duration. Raising UV_THREADPOOL_SIZE or moving hashing elsewhere fixes it. Disk files cannot use epoll at all.

**Quiz:** The only active timer is due in 250 ms, no idle handles are active and nothing is closing. What timeout does libuv pass to the poll step?
A. 0, so it can check the timer often
B. -1 (infinite), since timers are handled separately
C. 250 ms: sleep until the nearest timer is due unless I/O arrives first
D. 10 ms, a fixed tick

*Answer:* C. 250 ms: sleep until the nearest timer is due unless I/O arrives first. The libuv rules give 0 only when the loop is stopping, has nothing active, has idle handles, or is closing handles. Otherwise the timeout is the time until the closest timer, and infinity only when there are no timers. The I/O wait and the timer wait are one blocking call.

**Quiz:** A team runs one libuv loop and wants to use 8 cores. Which plan matches libuv's design?
A. Call uv_run on the same loop from 8 threads
B. Run 8 loops in 8 threads, each with its own listening socket via SO_REUSEPORT
C. Set UV_THREADPOOL_SIZE=8 so network I/O spreads across threads
D. Register the listening socket 8 times in one epoll instance

*Answer:* B. Run 8 loops in 8 threads, each with its own listening socket via SO_REUSEPORT. A libuv loop must be tied to one thread and is not thread-safe, so you run one loop per thread. The thread pool only runs file, DNS and queued work; network I/O stays on each loop's thread. SO_REUSEPORT gives each loop its own listener on the shared port. Lesson 8 compares the ways to spread connections.

## Lesson 7: Timers, signals and wakeups for 100,000 connections

Lesson 6 showed that the loop sleeps until its nearest timer. It did not say where the timers live. Every connection on a real server has at least one: an **idle timeout** that closes it after, say, 30 s of silence, reset every time a byte arrives.

Take three connections with timeouts due at 30, 70 and 10 ms from now. The loop needs two operations to be cheap: find the nearest deadline (to compute the `epoll_wait` timeout), and move a deadline later when its connection is active. With 100,000 busy connections the second happens 100,000 times a second, and most of those timers never fire.

George Varghese and Tony Lauck's 1987 SOSP paper, "Hashed and Hierarchical Timing Wheels", frames a timer module as four routines: START_TIMER, STOP_TIMER, PER_TICK_BOOKKEEPING (work each clock tick) and EXPIRY_PROCESSING. They note that failure-recovery timers, the kind an idle timeout is, rarely expire when failures are rare. The usual structures:

- **Sorted list** (their Scheme 2): the head is the next deadline, but start costs O(n) to find the insert position.
- **Binary min-heap**: an array where each parent is no later than its children. Insert and remove cost O(log n); the root is the minimum. libuv keeps its timers in one ([src/timer.c](https://github.com/libuv/libuv/blob/v1.x/src/timer.c)), ordering equal deadlines by start order.
- **Balanced tree**: also O(log n). nginx keeps timers in a red-black tree.
- **Timing wheel**: O(1) start, stop and per-tick work, at the price of a fixed tick.

**Animation: Eight deadlines in a binary min-heap (ms from now)**
1. Insert 30, 70, 10. Each insert goes at the end and swaps upward while smaller than its parent (parent of i is (i - 1) / 2). 10 rose past 30 to the root.
2. Insert 50, 90, 20. 50 swapped above 70; 20 swapped above 30. The array is not sorted, only ordered along each parent-child path.
3. Insert 140 and 60. The root is still the earliest deadline, so the loop's poll timeout is root minus now with no search. Eight timers fit in a tree 4 levels deep; 100,000 need 17.
4. Time is now 35 ms. The loop pops 10, 20 and 30: each pop moves the last element to the root and sifts it down, O(log n). The new root is 50, so epoll_wait gets a 15 ms timeout.

A **timing wheel** trades precision for constant time. It is a circular array of N slots, each a list of timers, and a pointer that advances one slot per tick. A timer due $j$ ticks from now goes into slot (current + $j$) mod N. Varghese and Lauck's Scheme 4 needs every interval to fit within N ticks. Scheme 6 hashes any interval into the table and keeps a count of remaining rotations in each entry, so N need not cover the whole range; with doubly linked lists, stop is O(1) too.

Scheme 7 is **hierarchical**: wheels of different granularity, like a clock's hands. Their example covers 100 days with arrays of 100 days, 24 hours, 60 minutes and 60 seconds: 244 slots instead of 8.64 million. A timer cascades to a finer wheel as its time approaches.

**Animation: The same eight deadlines on an 8-slot wheel, 10 ms per tick**
1. Each deadline d goes to slot (d / 10) mod 8. 90 and 140 are beyond one turn of 80 ms, so they share slots with 10 and 60 and carry a rotation count of 1 (Scheme 6). Every insert is one list append.
2. Tick 1 (10 ms): the pointer moves to slot 1. 10 fires. 90 has rotations left, so its count drops to 0 and it stays for the next turn.
3. Ticks 2 and 3: 20 and 30 fire, matching the heap. A deadline of 35 ms would round to a whole tick: the wheel's resolution is its tick, and a tick with an empty slot still costs one step.
4. Resetting a connection's timeout is unlink plus append into another slot: two pointer updates, no matter how many timers exist. That is what makes wheels attractive for millions of idle timeouts.

The cheapest reset is no reset. **Lazy deletion** stores `last_active` in the connection on every read, a single write, and leaves the timer alone. When the timer fires, the handler checks `now - last_active`: if the connection was active, it re-arms for `last_active + timeout`; only a truly idle connection is closed. With a 60 s timeout each connection's timer fires at most about once a minute, so 100,000 connections cost about 1,667 timer operations per second instead of one per read.

nginx uses a softer form in [ngx_event_timer.h](https://github.com/nginx/nginx/blob/master/src/event/ngx_event_timer.h): if a new deadline is within `NGX_TIMER_LAZY_DELAY` (300 ms) of the old one, it keeps the old timer, which the source says minimizes "rbtree operations for fast connections".

**Animation: Timer work for 100,000 resets per second (simplified count)**
1. Worst-case steps per second, n = 100,000 timers (17 heap levels). A heap reset is a remove plus an insert, up to 34 steps: 3.4 million. A wheel reset is 2 list operations: 200,000.
2. Lazy reset with a 60 s timeout: about 1,667 expiries per second, each a pop plus a re-insert of up to 34 steps, about 56,700, while each read only stores a timestamp. Counts ignore constants and cache effects.

Linux can also turn time and signals into descriptors that sit in the same interest list as sockets:

- **timerfd** ([timerfd_create(2)](https://man7.org/linux/man-pages/man2/timerfd_create.2.html), Linux 2.6.25): a kernel timer that becomes readable when it expires; `read` returns an 8-byte count of expirations since the last read. Useful for one periodic tick, with the per-connection timers kept in user space.
- **signalfd** ([signalfd(2)](https://man7.org/linux/man-pages/man2/signalfd.2.html)): block the signals with `sigprocmask`, then read them as `signalfd_siginfo` records from a descriptor. A child after `fork` should create its own; epoll will not report the inherited one ready.
- The older **self-pipe trick**: the signal handler writes a few bytes to a pipe whose read end the loop watches. libuv's Unix signal code does exactly this.
- **eventfd** ([eventfd(2)](https://man7.org/linux/man-pages/man2/eventfd.2.html), Linux 2.6.22): a 64-bit counter; one descriptor instead of a pipe's two, with lower kernel overhead.

```
int tfd = timerfd_create(CLOCK_MONOTONIC, TFD_NONBLOCK | TFD_CLOEXEC);
struct itimerspec tick = { .it_interval = { 1, 0 }, .it_value = { 1, 0 } };
timerfd_settime(tfd, 0, &tick, NULL);           /* every 1 s */
int efd = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC);  /* cross-thread wakeup */

struct epoll_event ev = { .events = EPOLLIN, .data.fd = tfd };
epoll_ctl(ep, EPOLL_CTL_ADD, tfd, &ev);
ev.data.fd = efd;
epoll_ctl(ep, EPOLL_CTL_ADD, efd, &ev);

/* in the loop */
uint64_t n;
if (fd == tfd && read(tfd, &n, 8) == 8) expire_wheel_slots(n);  /* n ticks passed */
if (fd == efd && read(efd, &n, 8) == 8) drain_done_queue();     /* n wakes, one read */
/* another thread: uint64_t one = 1; write(efd, &one, 8); */
```
*Linux only, not run here. A 1 s timerfd drives a timing wheel; an eventfd collects wakeups from worker threads. Both reads return 8-byte counters, so ticks or wakeups that pile up while the loop is busy are counted, not lost.*

**Predict:** Three worker threads each write the value 1 to the same eventfd before the loop thread gets around to reading it. How many times does epoll report it, and what does the single read return?

*Answer:* The counter goes 0, 1, 2, 3. While it is above 0 the descriptor is readable, so the loop sees one readiness event, and one `read` returns **3** and resets the counter to 0 (eventfd(2), without `EFD_SEMAPHORE`). Wakeups coalesce: the loop must drain its whole done queue on each wakeup, not one item per wakeup. With `EFD_SEMAPHORE` each read would return 1 and decrement instead.

> **key:** The loop needs "what is next" and "push this later" to be cheap. A heap gives O(1) next and O(log n) updates; a timing wheel gives O(1) everything at the cost of tick resolution; lazy reset avoids most updates. Rust's Tokio has its own timer driver, covered in the async runtimes course.

**Quiz:** A gateway holds 1 million mostly idle connections, each with a 5-minute idle timeout that only needs 1 s precision. Most connections send a few bytes every few seconds. Which timer design fits best?
A. A timing wheel with 1 s ticks (hashed or hierarchical), or a heap with lazy reset
B. A sorted linked list, reset on every read
C. One timerfd per connection
D. A binary heap, removing and re-inserting on every read

*Answer:* A. A timing wheel with 1 s ticks (hashed or hierarchical), or a heap with lazy reset. 1 s precision suits a wheel's coarse tick, and O(1) start and stop survive millions of resets. Lazy reset avoids most timer operations altogether. A sorted list pays O(n) per insert; a heap with eager resets pays O(log n) on every read; a million timerfds means a million kernel timers and descriptors.

**Quiz:** A loop uses one periodic 10 ms timerfd to drive its timer wheel. A callback blocks for 55 ms. What does the next read of the timerfd return, and what should the loop do?
A. 1, so the loop advances one tick and falls 45 ms behind
B. Nothing: the timerfd drops expirations while the loop is blocked
C. 5: the expirations since the last read, so the loop should advance the wheel 5 ticks
D. 55, the number of milliseconds late

*Answer:* C. 5: the expirations since the last read, so the loop should advance the wheel 5 ticks. timerfd counts expirations since the last read: five full 10 ms periods passed in 55 ms. A loop that advances only one tick per wakeup drifts further behind with every slow callback; advance by the count returned.

## Lesson 8: Using many cores: accept distribution, thundering herds, shared epoll

One loop uses one core. To use eight, run eight loops, one per thread or process, and decide how new connections reach them. Marek Majkowski's Cloudflare post "Why does one NGINX worker take all the load?" (2017) and the man pages give three designs:

1. **One acceptor**: a single thread accepts every connection and hands the descriptor to a worker loop, for example by pushing it on a queue and writing that loop's eventfd.
2. **Shared listener**: every worker's epoll instance watches the same listening socket and calls `accept` when it fires.
3. **`SO_REUSEPORT`** (Linux 3.9): each worker binds its own listening socket to the same port, and the kernel spreads new connections across them. [socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) says this improves `accept` load distribution in a multi-threaded server.

**Animation: Three ways to feed connections to three loops**
1. Design 1: one acceptor. Balance is whatever the acceptor decides (round robin, least loaded), but every connection passes through one thread and costs a hand-off and a wakeup.
2. Design 2: a shared listener in every loop's epoll set. By default one new connection wakes every instance that watches it: a thundering herd. One accept wins, the others get EAGAIN.
3. Design 2 with EPOLLEXCLUSIVE: each instance adds the listener with that flag, and a connection wakes one or more of them instead of all.
4. Design 3: SO_REUSEPORT. Each loop owns a listener and its own accept queue on the same port, and the kernel picks a listener for each new connection from a hash. No herd, no shared queue.

The thundering herd has a kernel fix. [epoll_ctl(2)](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html) says that without `EPOLLEXCLUSIVE` all epoll instances attached to a file receive the event; with it, "one or more" do. In `fs/eventpoll.c` the flag makes epoll's entry on the listener's wait queue exclusive. Through Linux 7.3 it is added with `add_wait_queue_exclusive`, so a wakeup stops at the first exclusive epoll entry that has a thread waiting in `epoll_wait`. A change merged into mainline in late November 2026, after 7.4-rc4, marks the entry `WQ_FLAG_POLL_EXCLUSIVE` instead: still only one such epoll entry is woken, but the walk goes on, so other exclusive waiters on the queue, such as a thread blocked in `accept`, are no longer skipped. Its rules: only with `EPOLL_CTL_ADD`, never with `EPOLL_CTL_MOD` (`EINVAL`), and only together with `EPOLLIN`, `EPOLLOUT`, `EPOLLWAKEUP` and `EPOLLET`. "One or more" is the promise, not exactly one, so `accept` must still tolerate `EAGAIN`.

Even without a herd, balance can be bad. Majkowski ran three workers on one shared listener. With workers blocked in `accept`, Linux served waiters in order, "FIFO-like round robin": six connections went exactly two per worker. With workers in `epoll_wait`, it chose "the last added process, a LIFO-like behavior": all six went to worker 0, and the others got nothing. In a dump from one of Cloudflare's synthetic NGINX tests the busiest worker used 30 percent CPU while the last had almost no load.

Majkowski calls this LIFO. In the kernel source the order is fixed when each worker registers the listener: a wakeup tries the exclusive epoll entries on the listener's queue in that order (oldest registration first through Linux 7.3, newest first after the 7.4 change) and stops at the first whose worker is sleeping in `epoll_wait`. A worker that finishes quickly is back in `epoll_wait` before the next connection, so the same worker keeps winning and the busiest stays busiest.

**Animation: Connections per worker, 4 workers (simplified model)**
1. Shared listener, 1,000 connections, each finished before the next arrives: the first worker in the wakeup order is always idle again in time and gets them all, as all six went to one worker in Cloudflare's test.
2. FIFO wakeup (blocking accept): waiters take turns, exactly 250 each. Simplified: real arrival overlap blurs both models.
3. SO_REUSEPORT: a hash of each connection's addresses picks the listener. Seeded simulation with CRC32 standing in for the kernel's hash: 261, 263, 235, 241. Statistically even, never exact.

`SO_REUSEPORT` has its own costs. In the kernel, `reuseport_select_sock` picks the socket with `reciprocal_scale(hash, num_socks)` unless a BPF program is attached to choose ([net/core/sock_reuseport.c](https://github.com/torvalds/linux/blob/master/net/core/sock_reuseport.c)). The hash ignores load, so a worker stuck on a slow request keeps receiving its share, and those connections wait in its queue. In Majkowski's test with 100,000 CPU-heavy requests, one shared queue gave average 30.39 ms, max 72.65 ms, deviation 1.58 ms; separate queues gave average 31.37 ms, max 144.55 ms, deviation 25.27 ms. Closing one of the listeners also drops the connections already waiting in its queue, unless the `net.ipv4.tcp_migrate_req` sysctl (off by default) lets the kernel move them to another listener in the group.

A different multi-core design shares **one epoll instance** among several threads, each calling `epoll_wait` on it. Now two threads can be handed the same connection. Majkowski's "Epoll is fundamentally broken 1/2" (2017) walks through it with level triggering: a 2,047-byte chunk wakes thread A, a 2-byte chunk arrives and wakes thread B, and both read the same socket at once. The cure is `EPOLLONESHOT`: after one event the descriptor is disabled until the thread that owns it finishes and re-arms it with `EPOLL_CTL_MOD`.

**Animation: Two threads, one socket: the race and the EPOLLONESHOT fix**
1. Both threads sleep in epoll_wait on one shared instance. 2,047 bytes arrive and the socket is handed to thread A.
2. Before A reads, 2 more bytes arrive. Level-triggered and still ready, the same socket is handed to thread B.
3. Both read. Which bytes each gets, and which thread finishes first, is up to the scheduler: one request is now split across two threads and may be processed out of order.
4. With EPOLLONESHOT the first event disables the socket. Only A is woken; A reads to EAGAIN, getting all 2,049 bytes, and re-arms with EPOLL_CTL_MOD. B never sees this socket in between.

The same post names the deeper problem from lesson 4's warning and leaves the details to [part 2](https://idea.popcount.org/2017-03-20-epoll-is-fundamentally-broken-22/), which shows it with `dup`. epoll registers interest in an **open file description** (the kernel object a descriptor points to), not in the descriptor number. After `dup` or `fork`, closing "your" descriptor leaves the registration alive and events keep arriving for a number you no longer own. Majkowski's advice: avoid sharing an epoll descriptor across threads, avoid sharing registered descriptors, and `EPOLL_CTL_DEL` before `dup` or `close`.

nginx shows the choices in practice. Its [accept_mutex](https://nginx.org/en/docs/ngx_core_module.html) makes workers take turns accepting; the default became `off` in 1.11.3, and the docs say it is unnecessary with `EPOLLEXCLUSIVE` or `reuseport`. `multi_accept` (default off) makes a worker accept all waiting connections at once rather than one per event.

> **key:** Spreading load across loops is a policy choice. One acceptor is simple and fair but serial; a shared listener needs `EPOLLEXCLUSIVE` and still piles connections onto whichever idle worker comes first in the wakeup order; `SO_REUSEPORT` balances connection counts by hash but ignores load and loses queued connections on close. Never let two threads handle one connection at once: use one loop per connection, or `EPOLLONESHOT`.

**Quiz:** A service has short-lived HTTP requests of similar cost and also long-lived WebSocket connections that stay open for hours with very uneven traffic. Which statement about accept distribution is right?
A. Only the WebSocket case needs care; HTTP connections never imbalance
B. EPOLLEXCLUSIVE guarantees exactly one worker per connection, so both cases are solved
C. A LIFO shared listener is best for WebSockets because it keeps hot workers busy
D. SO_REUSEPORT spreads connection counts evenly, which suits short similar requests; for WebSockets equal counts can still mean unequal load, so per-connection hand-off or rebalancing may be needed

*Answer:* D. SO_REUSEPORT spreads connection counts evenly, which suits short similar requests; for WebSockets equal counts can still mean unequal load, so per-connection hand-off or rebalancing may be needed. A hash balances the number of connections, not their cost. For short, similar requests that is close to balancing load. Long-lived connections lock a worker into whatever traffic they later carry, so placement needs load-aware hand-off. EPOLLEXCLUSIVE promises one or more wakeups, not exactly one, and LIFO concentrates work.

**Quiz:** A worker adds the shared listening socket with EPOLLIN | EPOLLEXCLUSIVE. Later it calls epoll_ctl(EPOLL_CTL_MOD) on the same listener to add EPOLLET. What happens?
A. The call fails with EINVAL: once EPOLLEXCLUSIVE is set on that epfd and fd pair, MOD is not allowed
B. The listener switches to edge-triggered mode
C. EPOLLEXCLUSIVE is silently dropped
D. The kernel converts the MOD into a DEL and ADD

*Answer:* A. The call fails with EINVAL: once EPOLLEXCLUSIVE is set on that epfd and fd pair, MOD is not allowed. epoll_ctl(2) lists both cases under EINVAL: MOD with EPOLLEXCLUSIVE in events, and MOD on a pair that already has it. The kernel comment says why: epoll joins the wait queue only at ADD time. To change flags, DEL and ADD again.

**Quiz:** Four threads share one epoll instance. Each connection is registered EPOLLIN | EPOLLET without EPOLLONESHOT. Under load, some requests are processed with their bytes out of order. What is the cause?
A. Edge-triggered mode reorders bytes in the socket buffer
B. A new edge can hand a socket to a second thread while the first is still reading it, so two threads read one stream
C. epoll_wait returns events in random order
D. The threads need a larger maxevents

*Answer:* B. A new edge can hand a socket to a second thread while the first is still reading it, so two threads read one stream. Each new chunk of data is a new edge, and any waiting thread may receive it, even while another thread is mid-read on the same socket. TCP keeps the bytes in order inside the buffer, but two readers split them. EPOLLONESHOT plus re-arm after EAGAIN makes one thread own the socket at a time.

## Lesson 9: Beyond Linux: kqueue, IOCP, and reactor versus proactor

epoll was not the first answer to C10K. Gaurav Banga, Jeffrey Mogul and Peter Druschel's 1999 USENIX paper, "A Scalable and Explicit Event Delivery Mechanism for UNIX", proposed `declare_interest(fd, mask, ...)` to register interest once and `get_next_event(...)` to collect events: the stateful split you met in lesson 3. Jonathan Lemon's 2001 kqueue paper says that API "motivated the author" to build a FreeBSD version, which grew into **kqueue**, used today on FreeBSD and macOS. The kqueue twin of lesson 5's server ran on macOS.

kqueue has two calls. `kqueue()` returns a descriptor. `kevent(kq, changelist, nchanges, eventlist, nevents, timeout)` both **applies changes** and **returns events** in one system call; per the [FreeBSD man page](https://man.freebsd.org/cgi/man.cgi?query=kqueue) all changes are applied before pending events are read. Each event is a `struct kevent` naming an identifier and a **filter**: `EVFILT_READ`, `EVFILT_WRITE`, `EVFILT_TIMER`, `EVFILT_SIGNAL`, `EVFILT_PROC` (process exits and forks), `EVFILT_VNODE` (file changes) and more. Timers and signals need no extra descriptors.

Flags select behaviour: `EV_ADD`, `EV_DELETE`, `EV_ENABLE`, `EV_DISABLE`, `EV_ONESHOT`, and `EV_CLEAR`, which resets the event's state after you retrieve it: kqueue's edge-triggered mode. Like poll, kqueue is level-triggered by default. And `udata` comes back untouched, like epoll's `data.ptr`.

```
int kq = kqueue();
struct kevent ch[2];                       /* two interest changes ... */
EV_SET(&ch[0], fd, EVFILT_READ,  EV_ADD | EV_CLEAR, 0, 0, c);
EV_SET(&ch[1], fd, EVFILT_WRITE, EV_ADD | EV_CLEAR, 0, 0, c);
kevent(kq, ch, 2, NULL, 0, NULL);          /* ... in one system call */

struct kevent evs[64];
int n = kevent(kq, NULL, 0, evs, 64, NULL);   /* or pass changes here too */
for (int i = 0; i < n; i++) {
    struct conn *c = evs[i].udata;
    if (evs[i].filter == EVFILT_READ)  on_readable(c);   /* evs[i].data: bytes readable */
    if (evs[i].filter == EVFILT_WRITE) on_writable(c);   /* evs[i].data: space to write */
}
```
*From the kqueue twin, run on macOS. READ and WRITE are separate filters, so one socket can appear twice in one batch: the deferred-free rule of lesson 5 is not optional here.*

kqueue also returns more information. For a socket, `data` holds the number of bytes readable or the space left to write; for a listening socket, the size of the accept backlog. Lemon's paper wanted exactly this, so a server can skip extra `read` calls or adapt to load. The twin's log showed it: the listener event arrived with `data=1` (one connection waiting), a read event with `data=10000` for the 10,000-byte line, and, with `SO_SNDBUF` at 4,096, write events with `data=4096`.

nginx uses that backlog count: its docs say `multi_accept` is ignored with kqueue because kqueue reports how many connections are waiting.

**Animation: Event-system calls when 2 interests change per iteration**
1. One iteration: 3 sockets are ready and the loop must change 2 interests (say, add write interest to one socket and remove it from another). epoll needs epoll_wait plus 2 epoll_ctl calls; kevent takes the 2 changes and returns the events in 1 call.
2. Over 1,000 such iterations: 3,000 versus 1,000 calls. The reads and writes are the same in both and are not counted. With ET registered once (lesson 5), epoll's count drops back to 1 per iteration.

Windows took another path. **I/O completion ports** (IOCP) do not report readiness at all. You start an operation, such as `WSARecv` or `ReadFile` with an `OVERLAPPED` structure and your buffer, on a handle associated with a port; when the operation **finishes**, a completion packet is queued to the port, and threads collect packets with `GetQueuedCompletionStatus`. [Microsoft's documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/i-o-completion-ports) adds that waiting threads are released in LIFO order, and that the best concurrency value is usually the number of CPUs. It works for files too, which readiness cannot do.

These are two design patterns, named by Douglas Schmidt and colleagues. In the **reactor** ([Schmidt, 1995](https://www.dre.vanderbilt.edu/~schmidt/PDF/reactor-siemens.pdf)) a synchronous event demultiplexer waits until handles are *ready*, and the dispatcher calls handlers, which then perform the I/O themselves. epoll, kqueue, poll and select are reactors. In the **proactor** (Pyarali, Harrison, Schmidt and Jordan, 1997) the application *initiates* asynchronous operations and handlers are "triggered by the completion of asynchronous events". IOCP is the paper's example, and io_uring is one too.

The practical difference is **buffer ownership**. In a reactor your buffer is involved only during your own `read` call. In a proactor you hand the buffer over when you start the operation, and the kernel may write into it at any time until the completion arrives.

**Animation: Reading 512 bytes: reactor versus proactor**
1. Reactor: the application asks which handles are ready and sleeps until one is.
2. The kernel reports readiness only. No bytes have moved; the buffer is still free.
3. The application performs the read itself, into a buffer it chooses now, and the data is copied during that call.
4. Proactor: the application starts the read and hands over the buffer up front. From now until the completion, the buffer belongs to the kernel.
5. Later a completion arrives: the bytes are already in buf. Freeing or reusing buf before this point is a bug the reactor never had.

libuv hides the difference behind a completion-style API. `uv_read_start` asks for an allocation callback and a read callback, and [libuv's stream docs](https://docs.libuv.org/en/v1.x/stream.html) say the read callback "will be made several times until there is no more data to read". The callback receives bytes already read. On Linux and macOS libuv gets there by waiting for readiness with epoll or kqueue and calling `read` itself; on Windows it uses IOCP. The io_uring course picks up the proactor side on Linux, and the async runtimes course shows how Rust futures sit on top of either.

> **key:** Readiness (reactor: epoll, kqueue) tells you when an operation will not block, and you do it. Completion (proactor: IOCP, io_uring) does the operation and tells you when it finished, which needs the buffer to stay alive meanwhile. kqueue is the readiness API with batched changes, more event types and richer event data.

**Quiz:** A program ported from epoll to a completion API starts a receive with a stack buffer inside a function, then returns from that function while the receive is still pending. What can go wrong?
A. The kernel later writes the received bytes into stack memory that now belongs to other calls, corrupting it
B. Nothing: completion APIs copy data only when you ask for it
C. The receive is cancelled automatically when the function returns
D. The kernel returns EAGAIN because the buffer was on the stack

*Answer:* A. The kernel later writes the received bytes into stack memory that now belongs to other calls, corrupting it. In a proactor the buffer is lent to the kernel from submission until completion. Returning frees that stack frame while the kernel still holds its address, so the eventual write lands in someone else's memory. Buffers for pending operations must outlive the operation: heap memory or memory owned by the runtime.

**Quiz:** A readiness server watches 3 descriptors per iteration and changes the interest of 2 of them each time. How many event-system calls per iteration does kqueue need, and why?
A. Three, one per watched descriptor
B. One: kevent applies the 2 changes and returns ready events in the same call
C. Two, one per change
D. Zero: kqueue never needs changes

*Answer:* B. One: kevent applies the 2 changes and returns ready events in the same call. kevent takes a changelist and an eventlist together. epoll needs one epoll_ctl per change plus the epoll_wait, so 3 calls here. Edge-triggered epoll with IN and OUT registered once avoids most changes, which is the trick lesson 5 used.

## Sources

- [epoll(7) Linux manual page](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [epoll_ctl(2) Linux manual page](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html)
- [epoll_wait(2) Linux manual page](https://man7.org/linux/man-pages/man2/epoll_wait.2.html)
- [select(2) Linux manual page](https://man7.org/linux/man-pages/man2/select.2.html)
- [poll(2) Linux manual page](https://man7.org/linux/man-pages/man2/poll.2.html)
- [Linux kernel source: fs/eventpoll.c](https://github.com/torvalds/linux/blob/master/fs/eventpoll.c)
- [Linux kernel source: fs/select.c (select and poll)](https://github.com/torvalds/linux/blob/master/fs/select.c)
- [libuv documentation: Design overview](https://docs.libuv.org/en/v1.x/design.html)
- [libuv documentation: Thread pool work scheduling](https://docs.libuv.org/en/v1.x/threadpool.html)
- [Node.js: Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)
- [Node.js: The Node.js Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [Dan Kegel: The C10K problem](https://www.kegel.com/c10k.html)
- [accept(2) Linux manual page](https://man7.org/linux/man-pages/man2/accept.2.html)
- [send(2) Linux manual page](https://man7.org/linux/man-pages/man2/send.2.html)
- [timerfd_create(2) Linux manual page](https://man7.org/linux/man-pages/man2/timerfd_create.2.html)
- [eventfd(2) Linux manual page](https://man7.org/linux/man-pages/man2/eventfd.2.html)
- [Varghese and Lauck: Hashed and Hierarchical Timing Wheels (SOSP 1987)](https://www.cs.columbia.edu/~nahum/w6998/papers/sosp87-timing-wheels.pdf)
- [libuv source: src/timer.c (timer heap)](https://github.com/libuv/libuv/blob/v1.x/src/timer.c)
- [Cloudflare (Marek Majkowski): Why does one NGINX worker take all the load?](https://blog.cloudflare.com/the-sad-state-of-linux-socket-balancing/)
- [Marek Majkowski: Epoll is fundamentally broken 1/2](https://idea.popcount.org/2017-02-20-epoll-is-fundamentally-broken-12/)
- [Jonathan Lemon: Kqueue, a generic and scalable event notification facility](https://people.freebsd.org/~jlemon/papers/kqueue.pdf)
- [Banga, Mogul, Druschel: A Scalable and Explicit Event Delivery Mechanism for UNIX (USENIX 1999)](https://www.usenix.org/legacy/event/usenix99/full_papers/banga/banga.pdf)
- [Pyarali, Harrison, Schmidt, Jordan: Proactor (PLoP 1997)](https://www.dre.vanderbilt.edu/~schmidt/PDF/proactor.pdf)
- [Microsoft Learn: I/O Completion Ports](https://learn.microsoft.com/en-us/windows/win32/fileio/i-o-completion-ports)
