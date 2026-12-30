# Zero-copy I/O: sendfile, splice and MSG_ZEROCOPY

Why read plus write copies every byte twice, and how Linux avoids it: sendfile, sk_buff page frags and TSO, splice, MSG_ZEROCOPY, zero-copy receive, kernel TLS, and a measured lab.

Storage, I/O and distributed · Advanced · 9 lessons · about 130 minutes · https://devdump.katkode.com/courses/zero-copy-io

Why it matters: Zero-copy avoids buffer copies across the syscall boundary.

Prerequisites: [System calls and mmap](https://devdump.katkode.com/courses/system-calls-mmap.md), [epoll and event loops: serving many sockets from one thread](https://devdump.katkode.com/courses/epoll-event-loops.md)

## What you will learn

- Explain where the CPU copies happen in a read and write loop, and which ones each zero-copy call removes
- Write a correct sendfile loop that handles short transfers, EAGAIN, the 0x7ffff000 cap and a header via TCP_CORK
- Trace how sk_buff page frags, scatter-gather, checksum offload and TSO let packets carry pages the CPU never touches
- Use splice and tee with pipes to forward data between sockets, and compute the calls needed for a given pipe size
- Implement MSG_ZEROCOPY send and error-queue reaping with inclusive id ranges, and know when a deferred copy happens
- Explain why receive-side zero copy needs header split and page-sized payloads, and what TCP_ZEROCOPY_RECEIVE can remap
- Set up kernel TLS after a user-space handshake and count the CPU passes per byte for software and NIC offload
- Measure a file server three ways and decide from message size and data path whether zero-copy beats copying

## Lesson 1: Where the copies go in a read and write loop

A static file server, a Kafka broker and a video CDN all do the same thing millions of times a day: take bytes that sit in a file and push them out of a socket. Kafka is a message-streaming system whose brokers keep messages in log files on disk and hand them to the programs that read them, and a CDN, a content delivery network, is a fleet of servers that caches files close to viewers and streams them out. The obvious code is a loop of `read(file, buf, n)` then `write(sock, buf, n)`. It works, and it is correct. The problem is what it costs.

Recall from the system calls course that every `read` and `write` crosses from user mode into the kernel and back, and that the kernel keeps recently used file data in the **page cache**, a pool of kernel memory holding file pages. Each socket also has a **send buffer**, kernel memory where outgoing bytes wait until the network stack puts them in packets. Let us follow one chunk of the file through that loop.

**Animation: One chunk through read() then write()**
1. The chunk starts on disk. The disk controller copies it into the page cache by DMA (direct memory access: the device writes memory without the CPU). If the page was already cached, this step is skipped.
2. read() makes the CPU copy the bytes from the page cache into your buffer. The data does not change; it is just duplicated across the user/kernel boundary.
3. write() makes the CPU copy the same bytes back into kernel memory, this time into the socket's send buffer. Your program never looked at them.
4. Finally the network card pulls the data out of the socket buffer by DMA and puts it on the wire.
5. Totals per chunk: 4 copies (2 by DMA, 2 by the CPU) and 2 system calls, so 4 user/kernel mode switches. The 2 CPU copies are pure overhead: the bytes leave exactly as they arrived.

This is exactly how the [Kafka design document](https://kafka.apache.org/42/design/design/) describes the common file-to-socket path: four copies and two system calls. **Zero-copy I/O** is the family of techniques that removes the CPU copies (the DMA copies are unavoidable, a device has to move the bytes). Nothing is literally copied zero times; the name means *zero copies by the CPU between kernel and user memory*.

Why care? A CPU copy costs cycles and memory bandwidth on every byte, and it evicts useful data from the CPU caches. Willem de Bruijn's MSG_ZEROCOPY paper profiled netperf, a standard network benchmarking tool, streaming TCP with 1 MB writes and found **79%** of its cycles inside `copy_user_generic_string`, the kernel's user-to-kernel copy routine. When the program does almost nothing but move data, copying *is* the program.

The syscall count grows too. Sending a 1 MiB file with a 64 KiB buffer takes 16 reads and 16 writes, plus one final read that returns 0 at end of file: 33 system calls and 2 MiB of CPU copying to ship 1 MiB.

**Predict:** You already know mmap from the prerequisite course. If you `mmap` the file and call `write(sock, mapped_ptr, len)`, how many CPU copies remain per chunk?

*Answer:* **One.** mmap maps the page cache pages straight into your address space, so the copy into a user buffer disappears. But `write` still copies from those pages into the socket buffer, because the socket API takes a user pointer and must assume you may change that memory right after the call returns.

mmap also brings its own costs: page faults on first touch, and a SIGBUS if another process truncates the file while you are sending it.

**Animation: CPU copies and mode switches per chunk**
1. CPU copies of each byte. sendfile keeps data inside the kernel, and on a NIC that supports scatter-gather and checksum offload even the copy into the socket buffer disappears (lesson 2 explains why).
2. User/kernel mode switches per chunk (2 per system call). Simplified: mmap + write can add page-fault entries into the kernel, and sendfile can move many chunks in one call.
3. DMA copies are the same everywhere: one from disk into the page cache (skipped on a cache hit) and one from memory to the NIC. Zero-copy never removes these.

> **key:** Zero-copy means removing the **CPU copies between the page cache, user memory and socket buffers**. Device DMA still happens. The win scales with bytes moved, so it matters when a program mostly shovels data it does not inspect.

> **warn:** Zero-copy does not mean faster for every request. It removes per-byte work but adds per-call and per-page bookkeeping. For small messages the copy is cheap and the bookkeeping can cost more, as lesson 8 measures.

**Quiz:** A server reads each file with read() into a 64 KiB buffer, then write()s it to a TCP socket. Hot files are always in the page cache. Which costs does the read/write loop add that an in-kernel transfer would avoid?
A. The DMA from disk into the page cache
B. Two CPU copies per byte and two system calls per chunk
C. The DMA from the socket buffer to the NIC
D. Nothing: the page cache already makes it zero-copy

*Answer:* B. Two CPU copies per byte and two system calls per chunk. With hot files there is no disk DMA at all, and the NIC DMA is needed by every method. What the loop adds is the copy page cache to user buffer, the copy user buffer to socket buffer, and a read plus a write per chunk. The page cache avoids disk reads, not memory copies.

**Quiz:** How many CPU copies per byte does mmap + write leave, and why not zero?
A. Zero, because the mapped pages are the page cache
B. Two, because mmap copies the file into anonymous memory
C. One, because write() must copy from the user pointer into the socket buffer
D. One, because mmap copies the file on the first page fault

*Answer:* C. One, because write() must copy from the user pointer into the socket buffer. mmap removes the page cache to user copy: the mapping points at page cache pages. But write() is a copying interface. Once it returns you may modify the buffer, so the kernel copies the bytes into the socket buffer during the call.

## Lesson 2: sendfile: from the page cache straight to the socket

`sendfile(out_fd, in_fd, offset, count)` asks the kernel to move `count` bytes from `in_fd` to `out_fd` itself. Because the copy happens inside the kernel, the [sendfile(2) man page](https://man7.org/linux/man-pages/man2/sendfile.2.html) says it is more efficient than `read` plus `write`, which would move data to and from user space. Your process never gets a pointer to the bytes, so the kernel never has to protect against you changing them mid-flight.

The rules, from the man page:

- `in_fd` must support mmap-like operations, so it is typically a regular file. It **cannot be a socket**. (Since Linux 5.12, if `out_fd` is a pipe, sendfile is turned into a splice and splice's rules apply.)
- `out_fd` can be any file since Linux 2.6.33; before that it had to be a socket.
- If `offset` is not NULL, reading starts there, `*offset` is advanced, and the file's own offset is left alone. This lets many connections share one open file.
- One call transfers at most 0x7ffff000 bytes (2,147,479,552), and like `write` it may transfer fewer than asked. That cap is the limit Linux puts on every read and write: the largest signed 32-bit integer, 2^31 minus 1, rounded down to a whole 4 KiB page, which is 2,147,483,648 minus 4,096 (a kernel with bigger pages rounds down further).

**Animation: What sendfile does inside the kernel**
1. Your process makes one call and passes two file descriptors, not a buffer. Nothing is copied into user memory.
2. If the pages are not cached yet, they are read from disk into the page cache by DMA, exactly as for read().
3. Instead of copying, the kernel builds packet buffers (sk_buffs, lesson 3) whose payload fragments point at the page cache pages, and takes a reference on each page so it cannot be evicted mid-send.
4. A scatter-gather NIC assembles each packet itself: headers from the kernel buffer, payload straight from page cache memory. The CPU never touches the payload bytes.
5. Simplified: if the NIC cannot scatter-gather or compute checksums, the kernel must read the payload anyway, so it makes a private copy. That is the one remaining CPU copy in the bars of lesson 1.

Two hardware features make the CPU copy disappear. **Scatter-gather DMA** lets the NIC build one packet from several memory pieces, so kernel-made headers and page cache payload need not be contiguous. The TCP checksum is a 16-bit sum over the header and every payload byte, which the receiver recomputes to detect corrupted data, so computing it in software means reading the whole payload. **Checksum offload** lets the NIC compute it instead, so the CPU never has to read the payload. de Bruijn's paper describes this sendfile path: page cache fragments are linked into the packet's fragment array, with a reference on each page, and are replaced by private copies wherever the payload must be read, such as software checksumming.

Inside Linux, sendfile is built on the splice machinery you will meet in lesson 4: `do_sendfile` in `fs/read_write.c` calls `do_splice_direct`, which uses an internal pipe to hold page references between the file and the socket.

**Animation: A sendfile loop on a 3 GiB file**
1. Start: offset 0, 3 GiB (3,221,225,472 bytes) to send on a blocking socket.
2. The first call asks for all 3 GiB but the kernel caps one transfer at 0x7ffff000 bytes, so it returns 2,147,479,552.
3. The short return is not an error. The loop subtracts what was sent; 1,073,745,920 bytes remain. The kernel advanced pos for us.
4. Second call sends the rest. Two calls move 3 GiB with no user-space copy at all.
5. On a non-blocking socket, a full send buffer gives EAGAIN: wait for writability with epoll and retry. EINVAL or ENOSYS means sendfile cannot handle these descriptors, and the man page suggests falling back to read and write.

Real responses need a header in front of the file. If you `write` the HTTP header and then `sendfile` the body, TCP may send the small header in its own packet. The man page recommends **TCP_CORK** ([tcp(7)](https://man7.org/linux/man-pages/man7/tcp.7.html)): while it is set, TCP holds partial frames, and clearing it flushes them, with a 200 ms ceiling after which corked data goes out anyway.

```
int on = 1, off = 0;
setsockopt(sock, IPPROTO_TCP, TCP_CORK, &on, sizeof on);
write(sock, hdr, hdr_len);               // small header, copied
sendfile(sock, fd, &pos, body_len);      // body, no user copy
setsockopt(sock, IPPROTO_TCP, TCP_CORK, &off, sizeof off);  // flush
```
*Header and file body in full packets. nginx's tcp_nopush directive turns on TCP_CORK on Linux when sendfile is used.*

Production servers use exactly this. nginx has `sendfile on;` (off by default), `tcp_nopush` for corking, and `sendfile_max_chunk`, which defaults to 2m (2 megabytes) because, in nginx's words, without a limit one fast connection may seize the worker process entirely ([nginx core module docs](https://nginx.org/en/docs/http/ngx_http_core_module.html)). Kafka stores its log on disk in the same binary format consumers read, so the broker can sendfile log chunks straight from the page cache; when consumers are caught up, the docs note, the disks may see no reads at all.

> **warn:** sendfile shares page cache pages with the network stack. The man page warns that the transferred part of the file must stay unmodified until the reader on the other end has consumed it. If another process rewrites the file mid-send, the bytes on the wire can be a mix of old and new.

> **warn:** sendfile cannot encrypt. Kafka's docs say sendfile is not used when SSL is enabled (SSL is the older name for TLS, the encryption protocol under HTTPS), because TLS runs in user space. Kernel TLS (kTLS) changes this: with the TLS key installed on the socket, the kernel encrypts sendfile data into TLS records of at most 2^14 bytes (16 KiB, the largest record payload the TLS standard allows). Encryption reads every byte, so only NIC crypto makes it copy-free (lesson 7).

**Quiz:** Your proxy receives bytes on one TCP socket and forwards them to another. A teammate suggests `sendfile(out_sock, in_sock, NULL, n)`. What happens?
A. It works and is zero-copy end to end
B. It fails, because in_fd must support mmap-like operations and a socket does not
C. It works but copies through user space
D. It fails, because out_fd may not be a socket

*Answer:* B. It fails, because in_fd must support mmap-like operations and a socket does not. sendfile reads from something with page-cache-like pages, a regular file. A socket is not that, so the call fails with EINVAL. Forwarding between sockets needs splice with a pipe in the middle (lesson 4). out_fd being a socket is the classic use case, so the last option is wrong.

**Quiz:** sendfile(sock, fd, &pos, 3221225472) on a blocking socket returns 2147479552. What should the code do?
A. Treat it as an error and close the connection
B. Reset pos to 0 and retry the whole file
C. Switch to read and write for the rest of the file
D. Call sendfile again with the remaining 1073745920 bytes; pos was already advanced

*Answer:* D. Call sendfile again with the remaining 1073745920 bytes; pos was already advanced. A short count is normal: one call moves at most 0x7ffff000 bytes, and a socket can also accept less. Because a non-NULL offset pointer is updated by the kernel, the loop just calls again with what is left.

## Lesson 3: How a packet points at your pages: sk_buff, frags and TSO

Lesson 2 said sendfile builds packets whose payload points at page cache pages. Picture the smallest case: you send one 4 KiB page of a file. On the wire it must become Ethernet, IP and TCP headers followed by the 4,096 payload bytes. The headers are new bytes the kernel writes; the payload already exists in the page cache. A packet that can say "headers here, then 4,096 bytes from page P at offset 0" never needs the payload copied. Linux's packet structure says exactly that.

The [sk_buff documentation](https://docs.kernel.org/networking/skbuff.html) describes it. `struct sk_buff` (skb for short) is metadata only; it holds no packet data. `head` points at a buffer with two parts: a **data buffer** for headers and sometimes payload, and a `struct skb_shared_info` that holds an array of **frags**, pointers to read-only data in (page, offset, length) form. Inside the data buffer, `data` and `tail` mark the bytes in use; the gap before `data` is **headroom**, kept free so lower layers can prepend their headers, and `end` marks where the shared info begins. `nr_frags` counts the frags in use.

**Animation: One skb: linear headers plus page frags**
1. TCP allocates an skb and reserves headroom. No packet bytes exist yet; data and tail both sit after the reserved room. Simplified: real headroom is sized in bytes, not cells.
2. sendfile attaches the payload as frags: references to page cache pages P0 to P15, nr_frags = 16 (P15 only in part: the skb holds 45 x 1448 = 65,160 bytes). Each page's reference count goes up; no payload byte is copied.
3. TCP writes its header into the headroom just before the old data pointer, and data moves back to cover it.
4. IP and Ethernet prepend theirs the same way on the way down. The linear part now holds only headers; all payload lives in frags.
5. MSG_ZEROCOPY fills frags the same way, but with your pinned pages U0 to U15, and the shared info's destructor_arg points at a ubuf_info that notifies you when the last skb using it is freed.

Why 17 frag slots? An older version of [include/linux/skbuff.h](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/skbuff.h?h=v6.1) explains: to pack a 64 KiB frame into one skb you need 64K/PAGE_SIZE pages, plus one more for buffers that do not start on a page boundary. Today the default is set by `CONFIG_MAX_SKB_FRAGS`, still 17, configurable from 17 to 45 because more frags help GRO (receive-side merging) for BIG TCP, at some memory cost for small packets.

$$
\text{MAX\_SKB\_FRAGS} = \frac{65536}{4096} + 1 = 16 + 1 = 17
$$
*One slot per 4 KiB page of a 64 KiB packet, plus one for a buffer that starts mid-page and so spans an extra page.*

The docs also explain why your pages stay referenced until the peer acknowledges them: transport layers send out **clones** of the payload skbs they keep for retransmission. `skb_clone` makes a new metadata struct without copying any data buffer, so TCP holds the original and the clone goes down to the driver.

The two zero-copy senders differ in bookkeeping. Splice and sendfile mark the skb `SKBFL_SHARED_FRAG`, which the header comments as "at least one fragment might be overwritten (as in vmsplice(), sendfile() ...)", so any software checksum must copy the frags first. MSG_ZEROCOPY (lesson 5: sending from your own memory, with a notification once the kernel lets go of it) also stores a `ubuf_info` pointer in `destructor_arg`; its completion callback, run when the last skb referencing it goes away, is what queues that notification.

Building one big skb is only half the trick; the wire needs MSS-sized packets. The **MSS** (maximum segment size) is the largest TCP payload per packet: a 1,500-byte Ethernet MTU minus 20 bytes of IP, 20 of TCP and 12 of timestamp option gives 1,448. The [segmentation offloads doc](https://docs.kernel.org/networking/segmentation-offloads.html) describes the two ways a large skb gets cut:

- **TSO** (TCP segmentation offload): the NIC splits one frame into many with payload `gso_size`, copying and fixing the headers for each. It depends on checksum offload.
- **GSO** (generic segmentation offload): the same split done in software, late, just before the driver, for devices that cannot do it. Devices take GSO skbs of up to 64 KiB by default (`GSO_LEGACY_MAX_SIZE` in `netdevice.h`); TCP leaves room for headers and rounds down to whole MSS (`tcp_xmit_size_goal` in `net/ipv4/tcp.c`).

$$
\left\lceil \frac{65536}{1448} \right\rceil = 46 \text{ segments } (45 \times 1448 + 376), \qquad 46 \times (14 + 20 + 32) = 3036 \text{ header bytes}
$$
*A 64 KiB sendfile chunk at MSS 1448: 45 full segments plus one of 376 bytes, each with 14 bytes of Ethernet, 20 of IP and 32 of TCP with timestamps. TCP sizes skbs in whole MSS, so one skb carries 45 x 1448 = 65,160 bytes and the 376-byte tail starts the next.*

**Animation: One 64 KiB chunk at MSS 1448, three ways**
1. Trips through TCP, IP and the qdisc (the queueing layer before the driver). With GSO disabled on the socket (TCP-MD5 does this), TCP builds 46 MSS-sized skbs. Otherwise the chunk is 2 skbs sized in whole MSS: 65,160 bytes plus a 376-byte tail.
2. Packets the driver handles. GSO splits just before the driver, so it still hands over 46 skbs; TSO gives the NIC the 2 skbs (65,160 and 376 bytes) and the NIC cuts them into 45 and 1 segments.
3. Header sets the CPU writes. Software segmentation writes all 46; with TSO the CPU writes one template per skb and the NIC replicates it. In all three, the 65,536 payload bytes stay in frags.

This also explains a cap you will meet in lesson 5: `msg_zerocopy_realloc` stops merging sends into one notification at `1 << 19` bytes with the source comment "limit to a few TSO", that is, eight 64 KiB skbs.

`ethtool -k` prints a device's offload features and `ethtool -K` changes them, with names such as `sg` (scatter-gather), `tx` (TX checksumming), `tso` and `gso`, per the [ethtool man page](https://man7.org/linux/man-pages/man8/ethtool.8.html). The kernel enforces dependencies in `netdev_fix_features` ([net/core/dev.c](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/core/dev.c)): it drops TSO if scatter-gather is off, and drops TSO if no checksum offload is on.

What happens to zero copy when a feature is missing? A TCP socket normally builds frag skbs: `sk_setup_caps` in `net/core/sock.c` grants it scatter-gather and checksum capability whenever GSO is possible, because software can finish the job (a socket that disables GSO, as TCP-MD5 does, copies at send time on a device without scatter-gather). The copy is just paid later, in `validate_xmit_skb` in `dev.c`: a device without scatter-gather gets the skb **linearized** (all frags copied into one buffer), and a device without checksum offload gets a software checksum, which for shared frags linearizes first because the pages could change under the sum. Lesson 5 meets these again as the deferred copies of MSG_ZEROCOPY. (Simplified: the 65,160-byte skb is the ceiling; `tcp_tso_autosize` sends smaller TSO skbs on slow flows.)

```
# Linux only: inspect and toggle offloads on eth0
ethtool -k eth0                   # list offload features and their state
sudo ethtool -K eth0 tso off      # GSO in software takes over
sudo ethtool -K eth0 sg off       # also drops TSO; frags get linearized
sudo ethtool -K eth0 sg on tso on # restore
```
*Toggle offloads only on a test machine; the -K names are from the ethtool man page.*

> **key:** Zero copy means packets whose frags point at pages the CPU never touches. It survives only if the device can gather those frags (scatter-gather) and compute the checksum; otherwise the kernel still copies, just later, just before the driver.

**Quiz:** A NIC has scatter-gather on but TX checksum offload off. A server sends a file with sendfile. What happens?
A. The kernel drops TSO for that device, and before transmit it linearizes the packets (copying the frags) and computes the checksum in software
B. sendfile fails with EINVAL because the device cannot checksum
C. Nothing changes: the checksum only covers the headers, which are already in the linear area
D. The NIC computes the checksum anyway, because scatter-gather implies checksum offload

*Answer:* A. The kernel drops TSO for that device, and before transmit it linearizes the packets (copying the frags) and computes the checksum in software. netdev_fix_features drops TSO when no checksum feature is on. The TCP checksum covers every payload byte, and sendfile frags are marked shared, so skb_checksum_help linearizes the skb first: a copy plus a read of every byte. sendfile still succeeds; the cost just moves into the transmit path.

**Quiz:** TCP queues one skb of 45 x 1448 = 65,160 payload bytes for a NIC with TSO. How many skbs reach the driver, and how many packets go on the wire?
A. 45 skbs and 45 packets
B. 1 skb and 1 packet of 65,160 bytes
C. 16 skbs (one per frag) and 45 packets
D. 1 skb and 45 packets

*Answer:* D. 1 skb and 45 packets. With TSO the stack hands the driver one large skb and the NIC cuts it into 65,160 / 1448 = 45 segments, replicating the headers. TCP sizes TSO skbs in whole MSS (tcp_xmit_size_goal), so no segment is short. Frags describe where payload lives, not packet boundaries, and no Ethernet link carries a 64 KiB frame.

## Lesson 4: splice and tee: pipes as buffers of page references

sendfile covers file to socket. What about socket to socket (a proxy), or tapping a stream to two places? Linux's general tool is a trio of calls built around the **pipe**. From the [splice(2) man page](https://man7.org/linux/man-pages/man2/splice.2.html):

- splice, `splice(fd_in, off_in, fd_out, off_out, size, flags)`, moves data between two descriptors **where at least one is a pipe**, without copying between kernel and user address space.
- `tee(fd_in, fd_out, size, flags)` duplicates data from one pipe into another without consuming it.
- `vmsplice(fd, iov, nr_segs, flags)` maps ranges of user memory into a pipe.

The trick is what a pipe is inside the kernel. The man page explains that a pipe buffer is a set of **reference-counted pointers to pages**. To "copy" a page into another buffer, the kernel creates a new pointer to the same page and increments its reference count. Only pointers move, not page contents. A pipe has a fixed number of slots: the default capacity is 16 pages, 65,536 bytes with 4 KiB pages ([pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html)).

**Animation: Six file pages through splice and tee**
1. A 24 KiB file region sits in the page cache as 6 pages, A to F. Both pipes are empty: 16 slots each (simplified: real refcounts also count other holders).
2. splice(file, pipe1, 24576): six slot pointers now refer to the page cache pages, and each page's count goes up. No byte of A to F was copied.
3. tee(pipe1, pipe2, 24576): pipe 2 gets its own pointers to the same pages. Pipe 1 is not consumed, so the data can now go two places.
4. splice(pipe1, sock): the socket takes over pipe 1's page references for its packets and pipe 1 empties. Counts stay 3 until the network stack frees those packets.
5. The peer acknowledges receipt (a TCP ACK) and TCP frees the packets: counts drop to 2. Pipe 2 still holds the data for its second consumer, for example a log file.

A zero-copy TCP proxy uses a pipe as the middle stage:

1. Splice from the client socket into the pipe's write end, `splice(client_sock, NULL, pipe_w, NULL, 65536, SPLICE_F_MOVE | SPLICE_F_NONBLOCK)`, to pull received data into the pipe.
2. Splice from the pipe's read end into the server socket, `splice(pipe_r, NULL, server_sock, NULL, n, SPLICE_F_MOVE | SPLICE_F_MORE)`, to push it out.

Every transfer is two system calls, and each round is bounded by the pipe capacity. Moving 1 MiB through a default 64 KiB pipe takes 16 rounds, so 32 splice calls, with zero bytes copied into user space. HAProxy, a widely used open-source load balancer and proxy, offers exactly this as `option splice-auto`, and its docs warn that each spliced connection needs spare pipes and that early kernels had buggy implementations (2.6.29 is the first it calls properly working).

Inside an event loop the two splices become a small state machine per direction. Both sockets are non-blocking and registered with epoll in edge-triggered mode (from the epoll course), and each direction owns one pipe. The state worth tracking is `in_pipe`: bytes that left the source socket but have not yet reached the destination. They live in the pipe as page references, so the pipe also caps how much the proxy holds for a slow receiver.

**Animation: One direction of a splice proxy in an epoll loop**
1. One struct per direction: source socket, destination socket, the pipe's two ends, bytes held in the pipe, and whether the source has closed. Byte counts in this trace are illustrative.
2. EPOLLIN on the client. The first splice pulls received data into the pipe, asking for at most the free pipe space. Say it returns 65,536.
3. The second splice pushes from the pipe into the server socket. Its send buffer takes only 40,000 bytes; the rest stays in the pipe.
4. Something moved, so loop. The client had 100,000 bytes in total, so the next pull gets the remaining 34,464.
5. The server socket is full: splice out fails with EAGAIN. Next pass, splice in also gets EAGAIN (no data) and nothing moves, so return 0 and wait for EPOLLOUT. 60,000 bytes stay parked in the pipe.
6. EPOLLOUT arrives. Splice in returns 0, so the client has closed; splice out drains all 60,000 bytes. With eof set and the pipe empty, half-close the server side and finish.

The loop never reads from the source while the pipe is full, which is backpressure for free: TCP flow control then slows the client. The price is per connection. A two-way proxy needs one pipe per direction, so each connection holds 2 sockets plus 4 pipe descriptors, and up to 2 x 64 KiB of pages can sit in its pipes. Pipe capacity really counts slots, not bytes: splicing from a socket fills one slot per received fragment, so with 1,448-byte payloads a default pipe holds about 23 KB, and payload that sits in a packet's linear area is copied into a fresh page first. The trace's byte counts and the 16 rounds above are the best case. HAProxy's [configuration manual](https://docs.haproxy.org/3.2/configuration.html) notes that a pipe contains two file descriptors, so `maxpipes` raises the descriptor limit; it defaults to maxconn/4 and HAProxy falls back to plain copying when it runs out of pipes.

The flags are mostly hints:

- `SPLICE_F_MOVE` asks to move pages instead of copying. Its first implementation was buggy, so since Linux 2.6.21 it is a no-op that is still accepted.
- `SPLICE_F_NONBLOCK` makes the pipe side non-blocking; the other descriptor can still block unless it is `O_NONBLOCK`. This is what you want inside an epoll loop.
- `SPLICE_F_MORE` tells a socket more data follows, like `MSG_MORE`, the send flag that asks TCP to hold back a partial packet because more data is coming.
- `SPLICE_F_GIFT` (vmsplice only) gives your pages to the kernel; you may never modify them again.

**Predict:** vmsplice puts *your own* memory into a pipe without copying. Then you splice the pipe to a socket and reuse the buffer for the next message. What can go wrong?

*Answer:* The socket may still be holding references to your pages when you overwrite them, so **the new bytes can go out on the wire** in place of the old ones, including in TCP retransmissions. vmsplice gives no notification of when the kernel is done with the pages. de Bruijn's paper notes that programs worked around this by polling the socket's queue size (SIOCOUTQ), which is imprecise: an empty send queue does not mean the data has left the machine. This gap is exactly what MSG_ZEROCOPY (lesson 5) fills.

One more relative is copy_file_range: `copy_file_range(fd_in, off_in, fd_out, off_out, size, 0)` copies between two regular files inside the kernel. Its [man page](https://man7.org/linux/man-pages/man2/copy_file_range.2.html) notes it lets filesystems use **reflinks** (two files sharing the same copy-on-write disk blocks) or server-side copy on NFS (the Network File System, where files live on a remote server, which can then copy a file without sending its bytes to the client and back), so a "copy" may not move data at all. Since Linux 5.19, cross-filesystem copies work only if both filesystems are the same type and support it; otherwise it fails with EXDEV, the error for an operation that crosses two different filesystems.

> **key:** Pipes are the kernel's zero-copy buffer: slots of reference-counted page pointers. splice moves those pointers between a pipe and any descriptor, tee duplicates them, and sendfile itself runs on this machinery with a hidden internal pipe.

**Quiz:** A proxy splices 1 MiB from one socket to another through a pipe with the default capacity. Each splice moves a full pipe's worth. How many splice calls does it make?
A. 2
B. 16
C. 32
D. 256

*Answer:* C. 32. Default capacity is 16 pages, 65,536 bytes. 1,048,576 / 65,536 = 16 rounds, and each round is one splice into the pipe and one out of it: 32 calls. Two would need a 1 MiB pipe (settable with F_SETPIPE_SZ); 256 is the number of 4 KiB pages.

**Quiz:** Which call fails with EINVAL?
A. splice(file_fd, &off, pipe_w, NULL, n, 0)
B. splice(sock_fd, NULL, pipe_w, NULL, n, SPLICE_F_NONBLOCK)
C. tee(pipe1_r, pipe2_w, n, 0)
D. splice(file_fd, &off, sock_fd, NULL, n, 0)

*Answer:* D. splice(file_fd, &off, sock_fd, NULL, n, 0). splice requires that at least one side is a pipe; file to socket has none, so it returns EINVAL. For file to socket use sendfile, which builds the internal pipe for you. The other three each involve a pipe on the correct side.

## Lesson 5: MSG_ZEROCOPY: sending from your own memory safely

sendfile only helps when the data is already in a file. Most servers build responses in memory: an RPC reply, a compressed block, a tensor. For those, `send(sock, buf, len, 0)` has to copy, and the reason is a promise in the API: when `send` returns, you may immediately overwrite `buf`. The kernel can only keep that promise by taking its own copy.

**MSG_ZEROCOPY**, added by Willem de Bruijn at Google and described in the [kernel documentation](https://www.kernel.org/doc/html/latest/networking/msg_zerocopy.html), changes the promise for TCP (and, on newer kernels, UDP and VSOCK) sockets. The kernel **pins** your pages (takes references on them so they stay in memory until it is done), links them into packets just as sendfile links page cache pages, and tells you later when you may reuse them.

Three pieces make it work:

1. **Opt in per socket** by setting the `SO_ZEROCOPY` socket option to 1: `setsockopt(fd, SOL_SOCKET, SO_ZEROCOPY, &one, sizeof one)`. The kernel ignores unknown send flags, so a legacy program might already pass the flag by accident; the socket option shows real intent.
2. **Flag per call**: `send(fd, buf, len, MSG_ZEROCOPY)`. Mixing flagged and unflagged sends on one socket is allowed.
3. **Completion notifications** on the socket's **error queue**, read with `recvmsg(fd, &msg, MSG_ERRQUEUE)`. The error queue is a second queue on each socket, separate from received data, where the kernel posts status messages about earlier operations; it was built to report errors, hence the name, and the `MSG_ERRQUEUE` flag makes `recvmsg` read from it instead of from incoming data. Each socket keeps a 32-bit counter. Every flagged send that sends data takes the next id, starting at 0. Failed and zero-length sends take no id. The counter counts calls, not bytes.

**Animation: Three zero-copy sends and their completion**
1. Opt in once per socket. Without SO_ZEROCOPY, the MSG_ZEROCOPY flag would simply be ignored.
2. Each send pins the buffer's pages and returns at once. The kernel assigns ids 0, 1 and 2 in call order. The app must not touch those buffers yet.
3. The NIC DMAs the payload directly out of the app's pages. TCP keeps the packets for possible retransmission until the peer acknowledges them.
4. When the last packet referencing ids 0 to 2 is freed, the kernel queues a notification. Consecutive ids merge into one range while unread.
5. The app reads the error queue without blocking and recycles all three buffers in one step.

A notification is a `sock_extended_err` with `ee_origin = SO_EE_ORIGIN_ZEROCOPY`, `ee_errno = 0`, and an **inclusive range** `[ee_info, ee_data]` of completed ids. The zero errno is deliberate: a normal pending socket error would block other operations until read, and these must not. Errors are always signalled, so poll reports POLLERR (and epoll EPOLLERR) without you asking for it; the docs recommend reading without blocking every few sends rather than waiting after each one.

**Animation: Ids, pinned buffers and coalesced ranges**
1. Six MSG_ZEROCOPY sends have returned. Ids 0 to 5 are all pinned: their memory belongs to the network stack for now.
2. Packets for ids 0 to 3 are acknowledged and freed. TCP completes in order, so 4 completions merge into one queued notification: [0, 3].
3. The app reads [0, 3] and reuses those 4 buffers. The queue is now empty.
4. Id 4 completes: a new notification [4, 4]. Then id 5 completes before the app reads; the kernel sees 5 = 4 + 1 and extends it to [4, 5] instead of queueing another.

**Animation: Reaping completions**
1. The error queue holds one notification. Reads from it never block.
2. It is a zero-copy notification with range 0 to 3: four sends completed.
3. ee_code does not have ZEROCOPY_COPIED set, so the kernel really sent from our pages.
4. Release ids 0, 1, 2 and 3. The loop uses id != hi + 1 so it still terminates when the 32-bit counter wraps.
5. The next recvmsg fails with EAGAIN: nothing pending, so return to the event loop.

Passing MSG_ZEROCOPY is a **hint**, not a guarantee. The kernel may still copy deeper in the stack (lesson 3 shows where), for example when the device cannot scatter-gather, when a checksum must be computed in software, or when IPsec (IP security, which encrypts packets inside the kernel's network layer) must encrypt the payload. It still sends a notification, and sets `SO_EE_CODE_ZEROCOPY_COPIED` in `ee_code`. Such a deferred copy can cost more than copying during the call, because the data is no longer warm in cache, so the docs suggest a process may stop passing the flag on that socket.

Packets looped back to a local socket **always** take a deferred copy, because a local receiver that never reads would otherwise keep your pages pinned forever. Benchmarks over loopback therefore show no improvement.

> **warn:** A notification means "the kernel has released your pages", **not** "the data was delivered". With a deferred copy it can arrive before the copied data is even transmitted. Never use it as a transmit or delivery acknowledgement.

> **warn:** Writing into a buffer before its id completes does not crash anything, but it corrupts your own stream: the modified bytes may go out on the wire or in a retransmission. The kernel docs: kernel integrity is not affected, but a buggy program can corrupt its own data stream.

Pinned memory is limited. A send fails with `ENOBUFS` when the socket exceeds its option-memory limit (`optmem_max`, the per-socket budget the kernel charges for pending notification records) or the user exceeds the locked-pages limit (`ulimit -l`). The kernel also caps how many bytes one completion record can cover: `msg_zerocopy_realloc` in `net/core/skbuff.c` stops merging sends into one record past 512 KiB (`1 << 19`), after the paper observed a case where 75 calls merged into one record and the first buffer's completion was delayed far too long.

What does pinning cost the rest of the system? Two things. **Accounting**: `mm_account_pinned_pages` in `net/core/skbuff.c` charges each zero-copy send (length in pages) plus 2 pages, a worst case for a buffer that does not start on a page boundary, to a per-user `locked_vm` counter that all of that user's processes share (`mlock` keeps a separate per-process count), and fails with ENOBUFS once it would pass `RLIMIT_MEMLOCK` (`ulimit -l`). Processes with CAP_IPC_LOCK or an unlimited limit are not charged. The paper's reason: an unprivileged user must not be able to pin unlimited memory.

**Mobility**: [page migration](https://docs.kernel.org/mm/page_migration.html) examines a page's reference count and backs out if references remain, so a page the network stack still holds cannot be moved to another NUMA node (the memory attached to a different CPU socket), or by compaction, which builds free contiguous memory (for huge pages, for example) by migrating pages. Long-lived pinned buffers therefore fragment physical memory.

**Quiz:** A process without CAP_IPC_LOCK has `ulimit -l` 8192 KiB and a send buffer raised to 16 MiB, and tries to keep 200 MSG_ZEROCOPY sends of 64 KiB (page-aligned) in flight. What happens?
A. All 200 succeed: pinned pages are charged to the socket's send buffer, not to locked memory
B. The kernel silently copies the sends that do not fit and sets SO_EE_CODE_ZEROCOPY_COPIED
C. The process is killed for exceeding its memory lock limit
D. Each send is charged 16 + 2 = 18 pages against a limit of 2,048 pages, so with 113 sends in flight further sends fail with ENOBUFS until earlier sends complete

*Answer:* D. Each send is charged 16 + 2 = 18 pages against a limit of 2,048 pages, so with 113 sends in flight further sends fail with ENOBUFS until earlier sends complete. 8192 KiB / 4 KiB = 2,048 pages, and floor(2048 / 18) = 113. The charge is dropped when the last packet using a send's pages is freed, after the peer's ACK, at the moment its notification is queued, not when the program reads it. So the limit caps bytes in flight; reaping is how the program learns which buffers it may reuse. The copy-and-notify path is for device and loopback limits, not the memlock limit.

**Quiz:** A program sends with MSG_ZEROCOPY and gets notification [7, 9] with SO_EE_CODE_ZEROCOPY_COPIED set. What does it know?
A. Sends 7, 8 and 9 were delivered to the peer
B. Buffers for sends 7, 8 and 9 may be reused, and the kernel ended up copying their data
C. Only send 9 completed; 7 and 8 are still pinned
D. Sends 7 to 9 failed and must be retried

*Answer:* B. Buffers for sends 7, 8 and 9 may be reused, and the kernel ended up copying their data. The range is inclusive, so ids 7, 8 and 9 are released. The COPIED code says the data went out via a copy, so zero-copy brought no benefit for them; it does not signal failure. Neither part means delivery: a notification is about page ownership, not about the peer.

**Quiz:** An engineer benchmarks MSG_ZEROCOPY between two processes on one machine over 127.0.0.1 and sees no gain. Most likely reason?
A. MSG_ZEROCOPY only works for UDP
B. The SO_ZEROCOPY option resets on loopback
C. Packets looped to a local socket always incur a deferred copy
D. Loopback has no error queue

*Answer:* C. Packets looped to a local socket always incur a deferred copy. The kernel converts zero-copy packets to private copies on paths that loop back to local sockets, to bound how long pages stay pinned. The docs warn that such a test will not show any improvement; benchmark between two hosts.

## Lesson 6: Zero copy on receive: why it is harder, and how TCP does it

Sending is the easy direction: the bytes exist before the call, so the kernel can point packets at them. Receiving runs backwards. The driver hands the NIC empty buffers *in advance*, and only after a packet lands does the kernel learn which socket it belongs to. Three packets for three different connections can sit side by side in one ring of driver buffers. So the kernel cannot have placed them in your buffer; the only way to avoid a copy is to hand you the page they landed in.

[LWN's article on zero-copy TCP receive](https://lwn.net/Articles/752188/) lists what that requires. Memory is mapped one page at a time, so payload must be **page-sized and page-aligned**. Packets start with headers, so the NIC must support **header/data split**: writing headers into one buffer and payload into another. And the MTU must make each packet's payload a whole number of pages. Eric Dumazet's test program set the MTU to 61,512: fifteen 4,096-byte pages plus 40 bytes of IPv6 header and 32 of TCP header with timestamps.

**Animation: 64 KiB of received payload: what can be remapped**
1. Ordinary 1,500-byte MTU: each packet carries 1,448 payload bytes behind its headers (16 of the 46 packets shown). No frag is a whole page at offset 0.
2. getsockopt(TCP_ZEROCOPY_RECEIVE) can map nothing: it returns length 0 and points recv_skip_hint at bytes to read normally. All 65,536 bytes (46 packets) are copied.
3. Header split with a page-multiple MTU: each payload frag is exactly 4,096 bytes at offset 0 of its own page. Sixteen frags cover 64 KiB.
4. Now the kernel remaps the 16 pages into your region instead of copying: length = 65,536, recv_skip_hint = 0. The data is consumed from the socket as if read.

Eric Dumazet first posted the series in 2018 as `mmap()` on a TCP socket ([cover letter](https://lwn.net/Articles/752046/)), and LWN reports it was applied for the 4.18 merge window. The interface in use today, shown by the kernel's `tcp_mmap` selftest, maps a region on the socket once, then calls `getsockopt(fd, IPPROTO_TCP, TCP_ZEROCOPY_RECEIVE, &zc, &len)` with the region's address and length. The kernel swaps receive-queue pages into the region and reports `zc.length`, the bytes mapped, and `zc.recv_skip_hint`, bytes that could not be mapped and must be read the ordinary way. In `net/ipv4/tcp.c`, `can_map_frag` accepts a frag only if it is exactly one page long at offset 0.

```
void consume(const char *p, size_t n);
/* Receive with TCP_ZEROCOPY_RECEIVE, condensed from tools/testing/selftests/net/tcp_mmap.c */
void rx(int fd, size_t chunk, char *copybuf) {
    char *addr = mmap(NULL, chunk, PROT_READ, MAP_SHARED, fd, 0); /* region on the socket */
    for (;;) {
        struct tcp_zerocopy_receive zc = { .address = (uint64_t)(unsigned long)addr,
                                           .length = chunk };
        socklen_t len = sizeof zc;
        if (getsockopt(fd, IPPROTO_TCP, TCP_ZEROCOPY_RECEIVE, &zc, &len) == -1)
            break;
        if (!zc.length && !zc.recv_skip_hint)
            break;                             /* nothing queued, or EOF */
        if (zc.length) {                       /* whole pages remapped into addr */
            consume(addr, zc.length);
            madvise(addr, zc.length, MADV_DONTNEED);  /* unmap them now */
        }
        if (zc.recv_skip_hint) {               /* bytes that could not be mapped */
            ssize_t n = read(fd, copybuf, zc.recv_skip_hint);
            if (n <= 0) break;
            consume(copybuf, n);               /* these were copied */
        }
    }
}

```
*Linux only. Condensed from the kernel selftest tools/testing/selftests/net/tcp_mmap.c.*

Remapping is not free. Each call unmaps the previous pages and maps new ones, which edits page tables, and stale TLB entries must be flushed (see the virtual memory course). Dumazet's cover letter warns that mmap and munmap add contention on the per-process memory-map lock (mmap_sem), so threaded processes may see no gain. It pays for long, fast flows into a few big buffers, not for small messages.

**Animation: Published tcp_mmap runs: read() versus zero-copy receive**
1. Receiver CPU in microseconds per MB, as published in the tcp_mmap.c header (IPv6 loopback, MTU 61512, 32,768 MB per run). Mean 235.5 with read(), 100.0 with zero copy.
2. Same runs, throughput in Gbit/s: mean 20.3 with read() and 37.9 with zero copy, with 99.99% of bytes mapped. A tuned single-flow test, not a typical server.

Newer paths avoid the remapping altogether by choosing where payload lands *before* it arrives:

- **io_uring zero-copy receive** ([kernel docs](https://docs.kernel.org/networking/iou-zcrx.html); io_uring is Linux's shared-ring async I/O interface, lesson 8) puts payload straight into user memory registered with io_uring, with no per-packet page-alignment rule and no remapping. Headers still go to kernel memory and the kernel TCP stack processes them normally. You return used buffers through a refill ring. The io_uring course covers the API.
- **Devmem TCP** ([kernel docs](https://docs.kernel.org/networking/devmem.html)) lands payload in device memory such as a GPU's (a dmabuf), avoiding the device-to-host copy, host transfer and host-to-device copy that strain host memory and PCIe bandwidth. `recvmsg` with `MSG_SOCK_DEVMEM` returns control messages giving each frag's offset in the dmabuf and a token to free it.

Both need three NIC features, configured by hand with ethtool:

- **Header/data split**, as above.
- **Flow steering**: an n-tuple filter, a rule matching a flow's addresses and ports, sends the chosen connection to a dedicated hardware receive queue whose buffers are your memory.
- **RSS** (receive side scaling): per the [scaling doc](https://www.kernel.org/doc/html/latest/networking/scaling.html), the NIC hashes each packet's addresses and ports and indexes an indirection table to pick a queue. You set the table so every other flow avoids the zero-copy queue. The kernel bypass course covers RSS hashing in depth.

**Animation: Steering one flow into zero-copy memory**
1. Every packet first meets the NIC's classifier.
2. Ordinary flows hash through the RSS indirection table, which is configured to skip queue 1, and land in kernel buffers as usual.
3. The chosen connection matches an n-tuple rule and goes to queue 1, whose payload buffers are your registered memory or a GPU dmabuf.
4. Header split: headers go to kernel memory and payload to your memory. The TCP stack still runs on the headers (ACKs, ordering, windows); only the payload copy disappears.

Contrast this with what other courses own. RDMA (the rdma course) lets the NIC write into pre-registered memory with no remote CPU or kernel TCP stack involved. AF_XDP and DPDK (the kernel bypass course) give packets to user space and skip the kernel stack. The receive paths here keep kernel TCP and remove only the payload copy.

> **key:** Receive zero copy is about making the NIC put payload where the application wants it. Without header split and page-multiple payloads, the kernel can only copy; with them, it can remap pages (TCP_ZEROCOPY_RECEIVE) or steer payload into user or device memory (io_uring zcrx, devmem TCP).

**Quiz:** Which workload is the best fit for receive-side zero copy?
A. An RPC server handling millions of 200-byte requests
B. An HTTP proxy that parses each request's headers and rewrites them
C. A training job pulling 100 Gbit/s of bulk tensor data from remote hosts into GPU memory
D. A chat server with 100,000 mostly idle connections

*Answer:* C. A training job pulling 100 Gbit/s of bulk tensor data from remote hosts into GPU memory. Bulk transfers into device memory are devmem TCP's stated use case: payload never needs to touch host memory. Small RPCs and idle connections carry too little payload per packet to fill pages, and a proxy that parses and rewrites headers needs the bytes in its own memory anyway.

**Quiz:** A receiver on a standard 1,500-byte MTU calls TCP_ZEROCOPY_RECEIVE with a 64 KiB region and gets `length = 0` with a nonzero `recv_skip_hint`. Why?
A. Each frag holds 1,448 payload bytes behind headers, so no frag is a whole page at offset 0 and nothing can be remapped
B. The region was not page-aligned, so the call failed
C. The socket has fewer than 64 KiB queued, and the call only maps full regions
D. Zero-copy receive works only over loopback

*Answer:* A. Each frag holds 1,448 payload bytes behind headers, so no frag is a whole page at offset 0 and nothing can be remapped. can_map_frag requires a frag of exactly PAGE_SIZE at offset 0. With 1,448-byte payloads that never happens, so the kernel maps nothing and tells you how many bytes to read normally. A misaligned address returns EINVAL rather than length 0, and partial regions are fine: the call maps whatever whole pages are queued.

## Lesson 7: Kernel TLS: keeping sendfile when traffic is encrypted

Lesson 2 ended with a problem: TLS runs in a user-space library, so the bytes must come up into the process to be encrypted, and sendfile cannot be used. Kafka's design doc says exactly that about SSL. Netflix met it serving video: in their [2015 paper](https://people.freebsd.org/~rrs/asiabsd_2015_tls.pdf), Randall Stewart, John-Mark Gurney and Scott Long report that losing sendfile on top of TLS's processing cost cut serving capacity by 2.5x to 3x in their first tests.

The fix splits TLS in two. The **handshake** (certificates, key exchange, see the TLS and PKI course) is complex and rare, so it stays in the library. The **record layer**, which frames application data into records and encrypts each one with the agreed keys, is simple and runs on every byte, so it moves into the kernel. The [kernel TLS docs](https://docs.kernel.org/networking/tls.html) call kTLS a replacement for the record layer of a user-space TLS library. After the handshake you set the TLS upper layer protocol on the TCP socket, then hand over the keys, separately for each direction.

```
/* After the handshake, the TLS library hands over the write-direction secrets. */
int ktls_sendfile(int sock, int file, const unsigned char *iv, const unsigned char *key,
                  const unsigned char *salt, const unsigned char *seq) {
    struct tls12_crypto_info_aes_gcm_128 ci = {0};
    ci.info.version = TLS_1_2_VERSION;
    ci.info.cipher_type = TLS_CIPHER_AES_GCM_128;
    memcpy(ci.iv, iv, TLS_CIPHER_AES_GCM_128_IV_SIZE);
    memcpy(ci.key, key, TLS_CIPHER_AES_GCM_128_KEY_SIZE);
    memcpy(ci.salt, salt, TLS_CIPHER_AES_GCM_128_SALT_SIZE);
    memcpy(ci.rec_seq, seq, TLS_CIPHER_AES_GCM_128_REC_SEQ_SIZE);
    if (setsockopt(sock, SOL_TCP, TCP_ULP, "tls", sizeof("tls")))
        return -1;                       /* no tls module: stay in user space */
    if (setsockopt(sock, SOL_TLS, TLS_TX, &ci, sizeof ci))
        return -1;                       /* cipher or version not supported */
    struct stat st; fstat(file, &st);
    off_t off = 0;                       /* kernel now frames and encrypts */
    while (off < st.st_size)
        if (sendfile(sock, file, &off, st.st_size - off) < 0) return -1;
    return 0;
}

```
*Linux only. The setsockopt calls and crypto_info fields follow the kernel's tls.rst documentation.*

**Animation: From user-space handshake to kernel records**
1. The handshake runs in the library over an ordinary TCP socket. When it ends, the library knows each direction's key, IV, salt and record sequence number.
2. Install the TLS upper layer protocol, then the transmit keys. From now on the kernel owns the record layer for sending.
3. sendfile now works: the kernel cuts file data into records of at most 2^14 bytes, encrypts them and hands them to TCP.
4. Non-data records (alerts are type 21, handshake messages type 22) go through sendmsg with a TLS_SET_RECORD_TYPE control message. The kernel encrypts them too.
5. TLS 1.3 key update: the library passes the new transmit key with TLS_TX again. On receive, the kernel pauses decryption after a KeyUpdate until the new TLS_RX key arrives; reads fail with EKEYEXPIRED meanwhile.

A few rules from the docs. A record is created after each `send` unless MSG_MORE is passed, which delays the record until it fills or a send without the flag arrives; sendfile produces records of the maximum length, 2^14 bytes. On receive, a full record must arrive before it can be decrypted, and data is decrypted straight into your buffer when it is large enough. The kernel does not check for key or nonce reuse, so the library must supply correct crypto_info.

kTLS runs in two modes, chosen automatically from the device ([TLS offload docs](https://docs.kernel.org/networking/tls-offload.html)):

- **Software (TLS_SW)**: the CPU encrypts. The two user/kernel copies disappear, but encryption still reads every byte and writes the ciphertext into a kernel buffer, so one pass over the data remains.
- **NIC offload (TLS_HW)**: the TLS layer frames records and the NIC encrypts packet by packet (ethtool features tls-hw-tx-offload and tls-hw-rx-offload). If offload setup fails, that direction falls back to software as if offload had never been tried.

Even with offload, sendfile data gets an in-kernel copy unless you opt into `TLS_TX_ZEROCOPY_RO`, which lets it go to the NIC directly and promises the file will not change.

**Animation: CPU passes over each payload byte when serving a file**
1. All CPU passes (a copy or an encryption, each reading every byte). User-space TLS: copy to user, encrypt, copy to kernel. Simplified model; AES-GCM encrypts and authenticates in one pass.
2. Of those, plain copies. kTLS send encrypts from your buffer straight into kernel memory, which OpenSSL's docs give as the reason kTLS improves throughput. Offload without the RO option still makes one in-kernel copy.

How much does it buy? Netflix's FreeBSD design kept OpenSSL for the handshake and rekeying and did bulk encryption inside the sendfile pipeline. On one of their servers serving real traffic, they report about 19 to 20 Gbps at peak without TLS, about 8.5 Gbps with OpenSSL TLS, and about 9 Gbps with in-kernel TLS sendfile. The authors give several reasons: encryption dominates the TLS workload, so saving copies matters less; their crypto framework encrypted in place, forcing an extra copy of the read-only sendfile pages; and the in-kernel AES-NI code had to save and restore floating point state on every request.

**Animation: Netflix 2015: one server, real traffic (reported)**
1. Throughput as reported in the paper (no TLS is given as 19 to 20 Gbps, plotted at 19.5). In-kernel TLS gained about 6% over OpenSSL, far from closing the gap to unencrypted serving. Netflix went on to build its production HTTPS serving on in-kernel TLS, and then moved the encryption itself onto the NIC.

On Linux today the pieces are in common libraries. OpenSSL 3.0 added `SSL_sendfile`, which is available only when kernel TLS is in use for sending (check with `BIO_get_ktls_send`). You enable kTLS with the `SSL_OP_ENABLE_KTLS` option or the `KTLS` configuration option; per the [OpenSSL docs](https://docs.openssl.org/3.0/man3/SSL_CTX_set_options/), OpenSSL must be compiled with support and the negotiated cipher suite must be supported by the kernel. nginx 1.21.4 added SSL_sendfile support with OpenSSL 3.0, and nginx's `ssl_conf_command` directive passes such options through. What to check: the kernel tls module is available (TCP_ULP fails otherwise), the cipher suite, and that some crypto now bypasses OpenSSL's providers, which matters if you require a FIPS provider.

> **warn:** With TLS_TX_ZEROCOPY_RO, modifying the file during a send is worse than with plain sendfile: a retransmission can carry different bytes than the original, and the receiver sees TLS records that fail authentication. Use it only for data that is truly read-only while being sent.

**Quiz:** A broker serves log segments with sendfile on a socket using software kTLS. How many CPU passes over each payload byte remain?
A. Zero: sendfile is zero-copy, so the bytes are never touched
B. One: the kernel's encryption reads each byte from the page cache and writes ciphertext into kernel memory
C. Two: one copy into user space for encryption and one back
D. Three, as with read and SSL_write

*Answer:* B. One: the kernel's encryption reads each byte from the page cache and writes ciphertext into kernel memory. Software kTLS removes both user/kernel copies but not the cipher, which must read every byte. Only NIC offload with TLS_TX_ZEROCOPY_RO gets to zero CPU passes. Going through user space is what kTLS avoids.

**Quiz:** Netflix's in-kernel TLS sendfile served about 9 Gbps versus 8.5 Gbps with OpenSSL, while the same server model did 19 to 20 Gbps without TLS. What does that teach?
A. sendfile has no benefit on FreeBSD
B. The kernel's TLS code was slower than OpenSSL's
C. TLS records are too small for sendfile to help
D. Once encryption must read every byte, removing copies saves a small share of the work; the cipher itself is the bottleneck

*Answer:* D. Once encryption must read every byte, removing copies saves a small share of the work; the cipher itself is the bottleneck. The authors note that encryption is a large part of the TLS workload, so the copies that sendfile saves are a smaller share than without TLS, and their crypto framework still forced one copy. Closing more of the gap takes cipher offload to the NIC.

## Lesson 8: When zero-copy pays: measurements, limits and choices

Copy avoidance swaps a per-byte cost (copying) for per-call and per-page costs: pinning pages, building fragment lists, tracking references and processing notifications. Which side wins depends on message size. de Bruijn measured it with netperf streaming one 10 gigabit per second TCP flow at different send sizes, counting cycles with perf (the Linux profiler, which reads the CPU's hardware cycle counters), with the process and the network interrupts on separate CPUs.

**Animation: MSG_ZEROCOPY cycles as a percent of copying**
1. Cycles in the sending process, zero-copy divided by copy, computed from the paper's table of cycle counts in millions. At 1 MB sends the process does only 8% of the work: a 92% saving.
2. Cycles on both CPUs (process plus interrupt handling). The saving is smaller, 20% to 39% (the paper's text truncates 79.6% to 79): the interrupt CPU's work does not shrink, and in the paper's table it even grows by 12% to 29% with zero-copy.

A simple model fits these numbers. If a send of $s$ KB costs $c\,s$ cycles to copy ($c$ cycles per kilobyte), and zero-copy costs a fixed $F$ cycles per call plus $p\,s$ for pinning and linking the pages, the ratio $r(s)$ is zero-copy cost over copy cost: $(F + p\,s)/(c\,s)$. Splitting that fraction gives $r(s) = p/c + (F/c)/s$: a floor $p/c$ that every byte pays, plus a fixed part that shrinks as sends grow. $F/c$ is measured in KB: it is the per-call cost expressed as how many KB you could have copied with the same cycles. A least-squares fit to the paper's 5 points, which picks the two constants that minimize the sum of squared errors (a fit made for this lesson, not the paper's), gives:

$$
r_{\text{proc}}(s) \approx 0.090 + \frac{1.27}{s}, \qquad r_{\text{sys}}(s) \approx 0.621 + \frac{0.706}{s} \quad (s \text{ in KB})
$$
*Break-even is where r = 1. Setting r to 1 and solving for s gives s = (F/c) divided by (1 minus p/c): 1.27 divided by 0.91, about 1.4 KB, for process cycles and 0.706 divided by 0.379, about 1.9 KB, system-wide, in this microbenchmark. Both are extrapolated below the smallest measured size, 4 KB.*

**Animation: Fitted cost model: zero-copy versus copy**
1. System-wide fit with the paper's measured points. Below about 1.9 KB the zero-copy curve rises above 1: bookkeeping costs more than the copy it saves.
2. Process-only fit: the copy dominated, so the floor drops to 0.09. Points still show system-wide data.
3. A real application pays more per call (notification handling, keeping buffers alive). For example, quadrupling the fixed cost to 2.8 KB pushes break-even past 7 KB, the same order as the docs' rule of thumb of around 10 KB.

Simplified: a microbenchmark that only streams data is the best case. The [kernel docs](https://www.kernel.org/doc/html/latest/networking/msg_zerocopy.html) say MSG_ZEROCOPY is generally only effective for writes over around 10 KB. The paper's real workloads agree. An internal RPC benchmark *regressed* by 15% with 2-byte RPCs and improved by 23% with 98 KB RPCs. A mixed machine-learning workload ran 7.5% faster, a content delivery system gained 5% in peak queries per second, and a remote block device gained under 2%, which the paper attributes to it already hashing all data for integrity before sending.

> **key:** Zero-copy pays when messages are large, the CPU is the bottleneck and the program does not touch the bytes. Any step that reads every byte (software checksums, encryption, hashing, compression) brings the copy back almost for free and erases most of the win.

The same ideas appear in newer interfaces. io_uring is Linux's newer asynchronous I/O interface: the program and the kernel share two ring buffers, a submission queue where the program posts requests and a completion queue where the kernel posts a completion queue entry (CQE) for each finished one.

- **io_uring zero-copy send** (`io_uring_prep_send_zc`, see the [liburing man page](https://man7.org/linux/man-pages/man3/io_uring_prep_send_zc.3.html)) usually posts **two** completions. The first carries the send result with `IORING_CQE_F_MORE`; the second, flagged `IORING_CQE_F_NOTIF`, says the buffer may be reused. With registered buffers, memory handed to io_uring once in advance, the pinning is paid once, at registration. The io_uring course covers send_zc and its notification rules in depth.

Two other paths have their own lessons:

- **Receive side**: TCP_ZEROCOPY_RECEIVE needs page-sized payloads behind a header split, and io_uring zero-copy receive and devmem TCP also need the flow steered to a dedicated queue (lesson 6).
- **Encrypted traffic**: kernel TLS keeps sendfile usable under HTTPS, and with NIC offload `TLS_TX_ZEROCOPY_RO` removes the last in-kernel copy (lesson 7).

**Animation: Choosing a zero-copy path**
1. Start from where the bytes already live. Each source has its own copy-free path.
2. Static files and log segments: sendfile from the page cache, corked so the header shares a packet with the body. Under HTTPS, kernel TLS keeps this path (lesson 7).
3. Proxies: splice socket to pipe to socket. sendfile cannot read from a socket.
4. Generated data: MSG_ZEROCOPY with notifications, or io_uring send_zc, for large sends only. Small sends, loopback traffic and software-checksummed paths are cheaper to just copy.

> **warn:** Common failure modes: modifying a buffer or file before the kernel is done with it (silent corruption on the wire), forgetting to drain the error queue (the program never learns which buffers are free, so it overwrites pages still in flight or keeps allocating new ones), benchmarking MSG_ZEROCOPY over loopback (always copied there), and assuming a notification means the peer received the data.

**Quiz:** A service sends 200-byte RPC replies at high rate and spends 30% of CPU in copies. Should it switch to MSG_ZEROCOPY?
A. Yes, any copy removed is a pure win
B. Yes, but only over loopback
C. No, at 200 bytes per send the per-call pinning and notification costs exceed the copy; batch replies into larger sends first
D. No, MSG_ZEROCOPY only supports UDP

*Answer:* C. No, at 200 bytes per send the per-call pinning and notification costs exceed the copy; batch replies into larger sends first. Per-call cost dominates small sends: the paper saw a 15% regression with 2-byte RPCs, and the docs say it is generally only effective above about 10 KB. Coalescing many small replies into large writes attacks the overhead first; zero-copy can follow once sends are big.

**Quiz:** Kafka serves fetches with sendfile. A cluster enables TLS between clients and brokers. What happens to the zero-copy path?
A. Kafka stops using sendfile, since TLS runs in user space and the bytes must be encrypted there
B. Nothing, sendfile encrypts automatically
C. sendfile switches to splice
D. The broker uses MSG_ZEROCOPY instead

*Answer:* A. Kafka stops using sendfile, since TLS runs in user space and the bytes must be encrypted there. Kafka's design docs say sendfile is not used when SSL is enabled, because the TLS library lives in user space. Kernel TLS (lesson 7) can restore an in-kernel path in servers that support it (Kafka's docs say Kafka does not yet), but encryption still reads every byte unless a NIC offloads it.

## Lesson 9: Lab: a file server three ways, measured

Time to measure the copies instead of counting them. One small C program serves a file over TCP using any of three send paths: `read` plus `write` with a 64 KiB buffer, `mmap` plus `write`, and a `sendfile` loop. To keep it self-contained it forks a client that connects over 127.0.0.1, reads with a 256 KiB buffer and throws the bytes away. The server sends a 256 MiB file 32 times (8 GiB) per run, takes its CPU time from `getrusage`, and counts its own system calls and page faults.

```
#define CHUNK 65536
static void write_all(int s, const char *p, size_t n) {
    while (n) {
        ssize_t w = write(s, p, n);
        if (w < 0) { if (errno == EINTR) continue; perror("write"); exit(1); }
        p += w; n -= w;
    }
}
static void send_rw(int s, int fd) {                /* 2 CPU copies per byte */
    static char buf[CHUNK]; ssize_t n;
    while ((n = read(fd, buf, CHUNK)) > 0) write_all(s, buf, n);
}
static void send_mmap(int s, int fd, off_t size) {  /* 1 copy, plus page faults */
    char *p = mmap(NULL, size, PROT_READ, MAP_SHARED, fd, 0);
    for (off_t o = 0; o < size; o += CHUNK)
        write_all(s, p + o, size - o < CHUNK ? size - o : CHUNK);
    munmap(p, size);
}
static void send_sf(int s, int fd, off_t size) {    /* no user-space copy */
    off_t pos = 0;
    while (pos < size) {
        ssize_t n = sendfile(s, fd, &pos, size - pos);
        if (n == 0) break;                          /* file shrank */
        if (n < 0 && errno != EINTR) { perror("sendfile"); exit(1); }
    }
}

```
*The three send paths (Linux version). The measured run used the same program built for macOS, whose sendfile(fd, s, offset, &len, NULL, 0) returns the bytes sent in len.*

On Linux, measure each path with the tools from earlier courses. `strace -c` gives calls per path, `perf stat` gives cycles, instructions and cache misses, and `perf record` shows where the cycles go. The expected shape, from lessons 1 and 2: read plus write shows about two calls per 64 KiB and the kernel's user-copy routines at the top of the profile (de Bruijn's netperf profile had 79% of cycles in `copy_user_generic_string`); mmap plus write halves the calls and adds page faults; sendfile makes a handful of calls and the copy routines vanish, leaving TCP and page reference work.

```
# Linux only
perf stat -e cycles,instructions,cache-misses ./serve3 rw   data.bin 32
perf stat -e cycles,instructions,cache-misses ./serve3 mmap data.bin 32
perf stat -e cycles,instructions,cache-misses ./serve3 sf   data.bin 32
strace -c -f ./serve3 rw data.bin 4          # system calls per path
perf record -g ./serve3 rw data.bin 32 && perf report --no-children
```
*The commands for a Linux machine. The measured numbers in this lesson come from macOS, where these tools do not exist, so no Linux numbers are shown.*

**Animation: Measured on macOS: 8 GiB over 127.0.0.1**
1. Server CPU seconds (user plus system), median of 3 runs on macOS 26. sendfile used 0.41 s, under half of read plus write's 0.90 s: about 50 versus 110 microseconds per MiB.
2. System calls in thousands. read plus write: 32 x (4,096 reads + 4,096 writes + 1 EOF read) = 262,176. mmap plus write: half that. sendfile: 32 calls in total, one per pass, because macOS sent all 256 MiB in each blocking call.
3. Minor page faults in thousands. Mapping the file afresh each pass faulted on every 16 KiB page: 32 x 16,384 = 524,288 faults (plus one). Mapping once faulted only on the first pass: 16,386.
4. Client CPU seconds. The receiver also got cheaper with sendfile (0.38 versus 0.64 s), but both ends share one machine and one loopback path, so this run cannot say why.

Reading the results: the shape from lesson 1 shows up, with one surprise. Server CPU fell by 55% with sendfile, consistent with removing both user copies and nearly all system calls, though this run cannot say how much each contributed. mmap plus write removed one copy and half the calls yet saved nothing, because each pass paid a page fault per 16 KiB page; that is the fault cost lesson 1's predict warned about. Reusing one mapping cut the faults 32-fold and CPU to 0.67 s, still well above sendfile, since the copy into the socket buffer remains.

> **warn:** These are one machine's numbers: macOS's kernel, its own sendfile implementation, 16 KiB pages, loopback (no NIC, so no scatter-gather or checksum offload story) and a cached file. Linux on a server will differ in every absolute number. Trust the shape (sendfile far ahead, mmap hurt by faults) and rerun on your own hardware. Loopback is fine for comparing sendfile with read plus write on the sender; it is MSG_ZEROCOPY that loopback always copies, which is why the second part needs two hosts.

For data you generate in memory, the lab's second part is a MSG_ZEROCOPY sender. It keeps a pool of 64 buffers of 64 KiB; send number i uses buffer i % 64, so a buffer is reusable once its id completes. It reaps the error queue without blocking every 8 sends, blocks in `poll` (POLLERR needs no request) only when all 64 buffers are pinned, and treats ENOBUFS (option memory or `ulimit -l` exhausted, lesson 5) as a signal to reap and retry.

```
/* reap(): lesson 5's loop, plus: for each id in [lo, hi], freed[id % NBUF] = 1;
   then while (freed[done_id % NBUF]) clear it and done_id++ */
void stream(int fd, long nsends) {    /* fd: connected, blocking TCP socket */
    int one = 1;
    setsockopt(fd, SOL_SOCKET, SO_ZEROCOPY, &one, sizeof one);
    for (long i = 0; i < nsends; ) {
        if (next_id - done_id == NBUF) {               /* pool exhausted */
            struct pollfd p = { .fd = fd, .events = 0 }; /* POLLERR is implicit */
            poll(&p, 1, -1);
            reap(fd);
            continue;
        }
        char *b = pool[next_id % NBUF];
        fill(b, BUFSZ);                                /* safe: its last id completed */
        if (send(fd, b, BUFSZ, MSG_ZEROCOPY) == -1) {
            if (errno != ENOBUFS) { perror("send"); exit(1); }
            if (next_id == done_id) exit(1);           /* nothing in flight to wait for */
            struct pollfd p = { .fd = fd, .events = 0 };
            poll(&p, 1, -1);                           /* over optmem or ulimit -l: wait */
            reap(fd);
            continue;                                  /* a failed send takes no id */
        }
        next_id++; i++;
        if ((i & 7) == 0) reap(fd);                    /* every 8 sends */
    }
}

```
*Linux only. The full reap() is the completion loop from lesson 5 plus the freed[] bookkeeping in the comment.*

**Predict:** You run this sender on Linux against a receiver on 127.0.0.1, then against one in a second network namespace joined by a veth pair. What will the completions say, and where must you test instead?

*Answer:* In both cases every notification has `SO_EE_CODE_ZEROCOPY_COPIED` set. Packets looped to a local socket always take a deferred copy, and the [MSG_ZEROCOPY docs](https://www.kernel.org/doc/html/latest/networking/msg_zerocopy.html) warn that even the selftest run between a veth pair across namespaces shows no improvement, because the receiver is still local. Test between two hosts. (The docs mention relaxing the loopback rule in a test kernel, which is not something to do in production.)

Interpreting a two-host run against lesson 8's model: 64 KiB sends sit far above the roughly 10 KB rule of thumb, so a CPU-bound sender should see its process cycles fall while the interrupt CPU's work does not shrink (in the paper it grew). Expect your ratios to differ from de Bruijn's: the paper measured one 10 Gbit/s flow with the process and interrupts on separate CPUs, on 2017 hardware. A faster copy routine raises the fixed cost relative to the per-byte cost in the model, which pushes the break-even size up; a slower network hides CPU savings entirely.

**Quiz:** In the lab, mmap plus write made half the system calls of read plus write and removed one copy, but used the same server CPU. Which measurement explains it?
A. The client was slower, so the server waited
B. macOS's write copies twice from mapped memory
C. 524,289 minor page faults: a fresh mapping each pass faulted on every 16 KiB page, which ate the savings
D. sendfile was running in the background

*Answer:* C. 524,289 minor page faults: a fresh mapping each pass faulted on every 16 KiB page, which ate the savings. The fault counter is the evidence: 32 passes x 16,384 pages. With one mapping reused, faults dropped to 16,386 and CPU fell from 0.90 to 0.67 s. Waiting does not consume CPU, and nothing else ran in that mode.

**Quiz:** A teammate reports MSG_ZEROCOPY 'does nothing' after testing between two containers on one host linked by veth. What do you tell them?
A. Traffic between namespaces on one host is still delivered to a local socket, so every send takes a deferred copy; test across two hosts
B. veth does not support scatter-gather, so the kernel refuses MSG_ZEROCOPY
C. Containers cannot pin memory, so the sends fail with ENOBUFS
D. They forgot TCP_CORK

*Answer:* A. Traffic between namespaces on one host is still delivered to a local socket, so every send takes a deferred copy; test across two hosts. The kernel's MSG_ZEROCOPY doc names exactly this setup (msg_zerocopy.sh over a veth pair across namespaces) as one that shows no improvement, because looped packets are always copied to bound how long pages stay pinned. ENOBUFS would show up as failed sends, not as no gain.

## Sources

- [sendfile(2) man page](https://man7.org/linux/man-pages/man2/sendfile.2.html)
- [splice(2) man page](https://man7.org/linux/man-pages/man2/splice.2.html)
- [vmsplice(2) man page](https://man7.org/linux/man-pages/man2/vmsplice.2.html)
- [tee(2) man page](https://man7.org/linux/man-pages/man2/tee.2.html)
- [copy_file_range(2) man page](https://man7.org/linux/man-pages/man2/copy_file_range.2.html)
- [Linux kernel docs: MSG_ZEROCOPY](https://www.kernel.org/doc/html/latest/networking/msg_zerocopy.html)
- [Willem de Bruijn, sendmsg copy avoidance with MSG_ZEROCOPY (netdev 2.1 paper)](https://netdevconf.info/2.1/papers/netdev.pdf)
- [LWN: Zero-copy networking (2017)](https://lwn.net/Articles/726917/)
- [io_uring_prep_send_zc(3) liburing man page](https://man7.org/linux/man-pages/man3/io_uring_prep_send_zc.3.html)
- [Linux kernel docs: io_uring zero copy Rx](https://docs.kernel.org/networking/iou-zcrx.html)
- [Apache Kafka design: efficiency and sendfile](https://kafka.apache.org/42/design/design/)
- [nginx ngx_http_core_module (sendfile, tcp_nopush)](https://nginx.org/en/docs/http/ngx_http_core_module.html)
- [Linux kernel docs: struct sk_buff](https://docs.kernel.org/networking/skbuff.html)
- [Linux kernel docs: segmentation offloads](https://docs.kernel.org/networking/segmentation-offloads.html)
- [Linux source: include/linux/skbuff.h](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/skbuff.h)
- [LWN: Zero-copy TCP receive (2018)](https://lwn.net/Articles/752188/)
- [Linux selftest: tcp_mmap.c (TCP_ZEROCOPY_RECEIVE)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/tools/testing/selftests/net/tcp_mmap.c)
- [Linux kernel docs: Device memory TCP](https://docs.kernel.org/networking/devmem.html)
- [Linux kernel docs: scaling in the networking stack (RSS)](https://www.kernel.org/doc/html/latest/networking/scaling.html)
- [Linux kernel docs: Kernel TLS](https://docs.kernel.org/networking/tls.html)
- [Linux kernel docs: Kernel TLS offload](https://docs.kernel.org/networking/tls-offload.html)
- [Stewart, Gurney, Long: Optimizing TLS for high-bandwidth applications in FreeBSD (2015)](https://people.freebsd.org/~rrs/asiabsd_2015_tls.pdf)
- [OpenSSL 3.0: SSL_write and SSL_sendfile](https://docs.openssl.org/3.0/man3/SSL_write/)
- [HAProxy configuration manual (maxpipes, splice)](https://docs.haproxy.org/3.2/configuration.html)
