# TCP/IP for engineers: sockets, handshakes, flow and congestion control

How TCP turns lossy packets into a byte stream your services depend on: sockets and framing, handshake and teardown costs, retransmission timers, flow control, congestion control from Reno to CUBIC and BBR, and timeouts.

Systems foundations · Foundation · 16 lessons · about 192 minutes · https://devdump.katkode.com/courses/tcp-ip-networking

Why it matters: Every service talks over TCP/IP; latency, timeouts and throughput problems start here.

Prerequisites: [Operating systems basics: the three easy pieces of OSTEP](https://devdump.katkode.com/courses/study-operating-systems-basics-ostep.md)

## What you will learn

- Write socket code that frames messages correctly over a byte stream and handles partial reads and end of stream
- Compute the round trips and latency a new TCP and TLS connection costs, and when connection reuse pays
- Explain the listen backlog, TIME_WAIT and CLOSE_WAIT, and compute ephemeral port exhaustion
- Trace loss recovery with duplicate ACKs, SACK and RTO, and compute an RFC 6298 retransmission timeout
- Compute window-limited throughput and the bandwidth-delay product, and size buffers for a path
- Explain slow start, AIMD, CUBIC and BBR, and estimate throughput from loss rate and RTT
- Diagnose Nagle stalls, dead peers and slow transfers with timeouts, keepalives and ss fields

## Lesson 1: What TCP promises on top of a best-effort network

Your program calls `send(sock, "GET /index.html", ...)` and, a moment later, a server on another continent reads exactly those bytes, in order, with nothing missing. That feels obvious, but the network underneath promises almost nothing.

Tiny example: you send four packets numbered 1, 2, 3, 4. The network may deliver 1, 3, 2 and lose 4 entirely. Each packet is routed on its own, routers drop packets when their queues are full, and two packets can take different paths. This is what **best effort** means: IP (the Internet Protocol) tries to deliver each packet and gives no guarantee.

**TCP** (Transmission Control Protocol, specified today in [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293)) runs in the operating system kernel at both ends and turns those unreliable packets into a **reliable, ordered byte stream** between two programs. It numbers every byte, has the receiver acknowledge what arrived, resends what did not, and puts bytes back in order before your program sees them.

Three terms first. An **IP address** names a machine's network interface (32 bits in IPv4, written like 10.0.0.7). A **port** is a 16-bit number that picks one program's endpoint on that machine. TCP sits in the transport layer, above IP and below your application protocol. The security course *How networks work, seen by an attacker and a defender* covers these in depth; here we focus on what an engineer building services needs: the socket API, connection setup and teardown costs, timeouts, and how TCP decides how fast to send.

**Animation: Four packets over IP, and what TCP hands the reader**
1. The sender's kernel sends four segments carrying bytes for packets 1 to 4. A segment is TCP's name for one packet's worth of data plus TCP header.
2. The network delivers 1, then 3, then 2, and drops 4. Nothing in IP reports the loss or the reordering.
3. TCP holds 3 until 2 arrives, then hands 1, 2, 3 to the application in order. The reader never sees the reordering.
4. The receiver keeps acknowledging only up to the end of 3, so the sender notices 4 is missing and sends it again. Only then can the reader see byte stream position 4.

TCP promises four things, and it is worth being exact about each:

1. **Reliable**: every byte is delivered or the connection reports an error. Lost data is resent.
2. **Ordered**: bytes come out in the order they went in.
3. **Byte stream**: TCP carries bytes, not messages. Two `send` calls can arrive as one `recv`, or one `send` as three (lesson 3).
4. **Full duplex**: both directions flow independently on one connection.

On top of that TCP does **flow control** (never send more than the receiver has room for, lesson 10) and **congestion control** (never send faster than the network path can carry, lessons 11 to 13).

**Animation: Where a send() actually goes**
1. Your program writes into the socket. The bytes are copied into the kernel's send buffer, and send() returns. Nothing has been transmitted yet.
2. The sending TCP cuts the buffer into segments, adds headers, and hands them to IP and the network card. It keeps a copy until they are acknowledged.
3. The receiving TCP puts bytes in order in its receive buffer and sends acknowledgments back. Your peer's program only sees data when it calls recv().

> **warn:** A successful `send()` means the kernel accepted your bytes into its send buffer, nothing more. The send(2) man page says it plainly: no indication of failure to deliver is implicit in a send(). Even a TCP acknowledgment only means the peer's kernel has the bytes, not that the peer's program read or processed them. If you need to know the work was done, the application protocol must send a reply.

The alternative is **UDP** (User Datagram Protocol): it adds ports and a checksum to IP and nothing else. Each `send` is one datagram that arrives whole or not at all, with no ordering, no retransmission and no rate control. Games, DNS lookups and video calls use UDP when late data is worse than lost data. TCP's strict ordering has a cost: one lost segment holds back every byte behind it, even bytes of unrelated requests sharing the connection (**head-of-line blocking**). QUIC builds TCP-like reliability on top of UDP in user space; the course *QUIC and HTTP/3: streams, 0-RTT and connection migration* picks up where this one ends.

**Quiz:** A client calls `send()` with 500 bytes and it returns 500. Then the client's machine loses power. What do we know about those bytes?
A. They were copied into the client kernel's send buffer; they may never have left the machine
B. They reached the server, because send() returned the full count
C. The server application has processed them
D. They were acknowledged by the server's TCP

*Answer:* A. They were copied into the client kernel's send buffer; they may never have left the machine. send() returns once the bytes are in the local send buffer. Transmission and acknowledgment happen later, inside the kernel. Only an application-level reply proves the server did the work.

**Quiz:** Which of these is NOT something TCP guarantees?
A. Bytes arrive in the order they were sent
B. Lost bytes are retransmitted
C. Each send() call arrives as exactly one recv() call
D. Both directions can carry data at the same time

*Answer:* C. Each send() call arrives as exactly one recv() call. TCP is a byte stream. It keeps order and reliability but not message boundaries, so the receiver may see two sends merged or one send split. Lesson 3 shows how to add framing.

## Lesson 2: The sockets API: socket, bind, listen, accept, connect

Programs reach TCP through **sockets**. A socket is a kernel object that your program refers to by a file descriptor, the same small integer handle you met for files in the operating systems prerequisite. You read and write it with `recv`/`send` (or plain `read`/`write`) and release it with `close`.

Tiny example: a web server on port 8080 and two browser tabs. The server owns one socket that waits for new connections, and one more socket per connected tab.

The calls come in a fixed order. The server side:

1. `socket()` creates a TCP socket.
2. `bind()` attaches it to a local address and port, such as 0.0.0.0:8080.
3. `listen()` marks it **passive**: it will accept connections instead of making them.
4. `accept()` waits until a connection has finished its handshake, then returns a **new** socket for that one connection.

The client side is shorter: `socket()`, then `connect()` to the server's address and port. The kernel picks the client's local port for you (an **ephemeral port**).

**Animation: An echo server and client, step by step**
1. The server creates a socket, binds it to port 8080 on the loopback address, and calls listen(). It can now receive connection requests.
2. The client calls connect(). The kernel picks an ephemeral port and runs the three-way handshake (lesson 4). connect() returns once the handshake completes.
3. accept() hands the server a brand-new socket for this connection. The listening socket stays open for the next client.
4. Data flows over the connected pair: the client sends, the server echoes. Nothing is read from or written to the listening socket.
5. Each side closes its connected socket. The listening socket could keep accepting more clients in a loop.

How does the kernel know which socket an arriving segment belongs to? A TCP connection is identified by four numbers: **local IP, local port, remote IP, remote port** (with the protocol, people call it the 5-tuple). Every connection to a server on port 8080 shares the same local half; the remote half is what makes each one unique.

That is why one listening port can serve a huge number of clients at once: the limit is memory and file descriptors, not port numbers. On Linux the kernel picks client ports from `ip_local_port_range`, which defaults to 32768 to 60999 according to the kernel's ip-sysctl documentation.

```
import socket

srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.bind(("127.0.0.1", 8080))
srv.listen()

clients = [socket.create_connection(("127.0.0.1", 8080)) for _ in range(2)]
for _ in clients:
    conn, peer = srv.accept()                 # a NEW socket per connection
    print("listen fd", srv.fileno(), "| conn fd", conn.fileno(),
          "| local", conn.getsockname(), "| peer", peer)

# Output (run on macOS; your fd numbers and ephemeral ports will differ):
# listen fd 3 | conn fd 6 | local ('127.0.0.1', 8080) | peer ('127.0.0.1', 62368)
# listen fd 3 | conn fd 7 | local ('127.0.0.1', 8080) | peer ('127.0.0.1', 62369)
```
*Two connections to one port: same local address, different peer ports, different file descriptors. macOS draws ephemeral ports from a higher range than Linux does.*

**Animation: The server's connections on port 8080**
1. One listening socket. It has a local address and port but no remote side yet.
2. accept() returns the first connection: same local port, remote 10.0.0.7 port 51000.
3. A second connection from the same client machine differs only in the remote port. The 4-tuples are distinct, so the kernel can tell them apart.

> **key:** A listening socket never carries data. It is a factory: each `accept()` produces a connected socket identified by a unique 4-tuple. Forgetting to close those connected sockets leaks file descriptors, the most common socket bug in long-running servers.

Calling `accept()` and `recv()` in a loop like this blocks one thread per call. Serving thousands of connections from a few threads is the subject of the course *epoll and event loops*; everything in this course applies to each socket either way.

**Quiz:** A server listens on port 443. How many simultaneous TCP connections can it have on that one port?
A. At most 65,535, one per port number
B. Exactly one per client IP address
C. At most the listen backlog
D. Many more than 65,535; each is unique by its remote IP and port, so memory and file descriptor limits decide

*Answer:* D. Many more than 65,535; each is unique by its remote IP and port, so memory and file descriptor limits decide. Connections are identified by the full 4-tuple. All of them share local port 443, and remote IP and port vary. The backlog limits only connections waiting to be accepted (lesson 5).

**Quiz:** What does `accept()` return?
A. The listening socket, now connected to the client
B. A new socket for one connection, while the listening socket keeps listening
C. The client's data
D. A port number for the client to reconnect to

*Answer:* B. A new socket for one connection, while the listening socket keeps listening. accept() creates a fresh connected socket. The listening socket is untouched and can accept again.

## Lesson 3: A byte stream, not messages: partial reads and framing

Here is the single most common TCP bug. A client sends `hello` and then `world` in two calls. The server calls `recv(1024)` once and expects `hello`. What it actually gets depends on timing. Below the client's two writes both arrive before the server reads, and one read returns them glued together.

```
import socket, threading, time

srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.bind(("127.0.0.1", 0))
srv.listen()
port = srv.getsockname()[1]

def client():
    c = socket.create_connection(("127.0.0.1", port))
    c.sendall(b"hello")       # first write
    c.sendall(b"world")       # second write
    c.close()

threading.Thread(target=client).start()
conn, addr = srv.accept()
time.sleep(0.1)               # let both writes arrive before we read
print(conn.recv(1024))        # one read returns both writes
print(conn.recv(1024))        # empty bytes: the peer closed

# Output:
# b'helloworld'
# b''
```
*Two sends, one recv. The second recv returns empty bytes, which means end of stream.*

The opposite happens too. `recv(n)` returns **whatever is available, up to n bytes**: if the peer sent 10,000 bytes, one call might return 1,448 and the next 4,096. And `send` on a non-blocking socket may accept only part of your buffer (a **short write**), which is why Python offers `sendall`, a loop that keeps calling send until everything is queued. Short counts in general are covered in *System calls and mmap*.

So TCP gives you a pipe of bytes. Where one message ends and the next begins is your protocol's job. This is called **framing**.

**Predict:** The peer sends 10,000 bytes with one `sendall`. Your code calls `recv(4096)` once. How many bytes can that call return?

*Answer:* Anything from 1 to 4,096. It returns what has arrived in the receive buffer so far, capped at 4,096. It never waits to fill the whole buffer, and it never returns 10,000 because you asked for at most 4,096. To read a known amount you must loop until you have it.

**Animation: Framing with a 4-byte length prefix**
1. The sender writes two messages, each preceded by a 4-byte big-endian length: 5 then hello, 5 then world. On the wire this is one stream of 18 bytes.
2. The receiver's recv calls return arbitrary chunks, here 7 bytes then 11. The chunk boundaries have nothing to do with message boundaries.
3. The parser reads exactly 4 bytes, learns the body is 5 bytes, reads exactly 5 more. It loops on recv when a chunk runs out, so it recovers hello no matter how the bytes were split.
4. Then it repeats: 4 more bytes give length 5, then world. Messages come out whole and in order.

```
import socket, struct

def send_msg(sock, payload: bytes):
    sock.sendall(struct.pack("!I", len(payload)) + payload)   # 4-byte length, then body

def recv_exact(sock, n: int) -> bytes:
    buf = b""
    while len(buf) < n:
        chunk = sock.recv(n - len(buf))
        if not chunk:
            raise ConnectionError("peer closed mid-message")
        buf += chunk
    return buf

def recv_msg(sock) -> bytes:
    (length,) = struct.unpack("!I", recv_exact(sock, 4))
    return recv_exact(sock, length)

a, b = socket.socketpair()          # two connected stream sockets
for m in [b"hello", b"world", b"x" * 3]:
    send_msg(a, m)
print([recv_msg(b) for _ in range(3)])

# Output:
# [b'hello', b'world', b'xxx']
```
*Length-prefix framing. recv_exact loops until it has exactly n bytes, and treats empty bytes as the peer closing.*

Real protocols use one of three framing styles:

- **Length prefix**: a fixed-size length field before each message, as above. Simple and fast to parse.
- **Delimiter**: messages end with a marker. An HTTP/1.1 header block ends with an empty line (CRLF CRLF), per [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112).
- **Both**: HTTP/1.1 finds the end of the headers by delimiter, then reads a body of exactly `Content-Length` bytes.

Whichever you choose, the receiving code must loop and buffer: keep leftover bytes from one `recv` for the next message.

> **warn:** `recv` returning empty bytes (`b''` in Python, 0 in C) means the peer has closed its sending side: end of stream. It does not mean no data yet. A loop that treats 0 as try again will spin forever at 100 percent CPU.

**Quiz:** This code works on a laptop and fails in production with JSON parse errors on large messages: `msg = sock.recv(65536); obj = json.loads(msg)`. Why?
A. recv may return part of a message, or more than one message, so json.loads sees incomplete or concatenated text
B. The production kernel has a smaller receive buffer, which truncates messages
C. JSON is not allowed over TCP
D. The server must call recv twice for every send

*Answer:* A. recv may return part of a message, or more than one message, so json.loads sees incomplete or concatenated text. On loopback, small messages often arrive whole, which hides the bug. Over a real network a message spans several segments and recv returns whatever has arrived. Add framing and read until a whole message is buffered.

**Quiz:** Which framing would let a receiver skip an unwanted 1 MB message without scanning its bytes?
A. A newline delimiter
B. No framing, rely on recv boundaries
C. A length prefix
D. Sending each message on a new TCP connection

*Answer:* C. A length prefix. A length prefix tells the receiver exactly how many bytes to read or discard. A delimiter forces it to inspect every byte to find the end, and recv boundaries carry no meaning at all.

## Lesson 4: The three-way handshake and the price of a round trip

Before any data flows, the two kernels agree on starting sequence numbers and options. The client sends **SYN** (synchronize), the server answers **SYN-ACK**, the client replies **ACK**. The course *How networks work, seen by an attacker and a defender* walks through the flags and why the initial sequence number is random. Here we care about what the handshake costs and what it negotiates. Most connections then run **TLS** (Transport Layer Security, the encryption layer under HTTPS) on top, which adds its own handshake.

Tiny example: a client 40 ms away from a server, so one **round trip time** (RTT, the time for a packet to go there and a reply to come back) is 80 ms. The SYN takes 40 ms to arrive, the SYN-ACK 40 ms to return: the client can send its first request byte only after 80 ms.

**Animation: One new HTTPS request, round trip by round trip**
1. Round trip 1: the TCP handshake. The SYN carries options: MSS (largest segment the client accepts), window scale, SACK permitted and timestamps.
2. The client's ACK can travel together with the first data. With TLS 1.3, that data is the ClientHello, and the server answers with its handshake messages: round trip 2.
3. Round trip 3: the encrypted HTTP request and the first byte of the response. Three round trips, 240 ms, before any server work is counted.
4. On an already open connection, the next request costs one round trip: 80 ms. Reusing connections removes two thirds of the latency here.

The options in the SYN matter for the rest of the connection, because most can only be agreed during the handshake:

- **MSS** (maximum segment size): the largest payload the sender of the option is willing to receive in one segment (lesson 7).
- **Window scale** ([RFC 7323](https://www.rfc-editor.org/rfc/rfc7323)): lets the 16-bit window field describe windows larger than 64 KiB (lesson 10).
- **SACK permitted** ([RFC 2018](https://www.rfc-editor.org/rfc/rfc2018)): selective acknowledgments, so a receiver can report exactly which pieces it holds (lesson 8).
- **Timestamps** (RFC 7323): better RTT measurement and protection against old sequence numbers wrapping around.

$$
T_{\text{first byte}} \approx \underbrace{1\,\text{RTT}}_{\text{TCP}} + \underbrace{1\,\text{RTT}}_{\text{TLS 1.3}} + \underbrace{1\,\text{RTT}}_{\text{request}} + T_{\text{server}}
$$
*Simplified model for a new HTTPS connection: ignores DNS lookup, transmission time and packet loss. TLS 1.2's full handshake needs two round trips instead of one.*

**Animation: Time to first byte versus round trip time**
1. With 10 ms of server time, a new TLS 1.3 connection costs 3 RTT + 10 ms; at RTT 80 ms that is 250 ms. A reused connection costs 90 ms.
2. Add TLS 1.2's two-round-trip handshake: 4 RTT + 10 ms, 330 ms at 80 ms RTT. The gap widens linearly with distance, which is why far-away clients feel handshakes most.
3. Raise server time to 100 ms: every curve shifts up equally. Handshake round trips are a fixed tax on top of whatever the server does.

Three ways to pay fewer round trips:

1. **Reuse connections.** HTTP/1.1 defaults to persistent connections (RFC 9112), and HTTP clients and database drivers keep **connection pools**. One handshake then serves many requests.
2. **TCP Fast Open** ([RFC 7413](https://www.rfc-editor.org/rfc/rfc7413)) lets a returning client put data in the SYN using a cookie from an earlier visit, saving up to one RTT. The RFC warns that data in a SYN can be replayed to the server, so only idempotent requests are safe, and both ends must opt in.
3. **Merge the handshakes.** QUIC does its transport and TLS handshakes together. TLS details live in *TLS and PKI in practice*.

> **tip:** Measure handshake cost before you blame the server. `curl -w '%{time_connect} %{time_appconnect} %{time_starttransfer}\n' -o /dev/null -s https://example.com` prints the seconds until the TCP connect finished, until the TLS handshake finished, and until the first response byte arrived, per the curl manual.

**Quiz:** RTT is 50 ms and the server needs 10 ms per request. A client opens a new TLS 1.3 connection and sends one request. About when does the first response byte arrive, using the simple model?
A. 60 ms
B. 110 ms
C. 160 ms
D. 210 ms

*Answer:* C. 160 ms. Three round trips (TCP, TLS 1.3, request) is 150 ms, plus 10 ms of server time: 160 ms. A reused connection would take 60 ms.

**Quiz:** A service in Europe calls a service in the same region (RTT 1 ms) and another in Asia (RTT 200 ms), opening a new TLS connection per call. Where does a connection pool help most, and why?
A. Same region, because it makes more calls
B. Neither, pools only save CPU
C. Same region, because short RTTs make handshakes fail more often
D. Asia, because the two saved round trips are worth 400 ms there and only 2 ms locally

*Answer:* D. Asia, because the two saved round trips are worth 400 ms there and only 2 ms locally. Handshake cost scales with RTT. Saving two round trips is 400 ms per call to Asia and 2 ms locally. Pools also save CPU for TLS, but latency is the big win on long paths.

## Lesson 5: Waiting to be accepted: SYN queue, accept queue and backlog

The kernel completes handshakes on its own: your program is not involved until it calls `accept()`. So what happens when connections arrive faster than the program accepts them?

Tiny example: a server's accept loop is stuck for two seconds on a slow database call while 500 clients connect. The kernel answers their SYNs and finishes their handshakes, and the finished connections wait in a queue. If that queue fills, new clients start to suffer even though the server process looks healthy.

Linux keeps two queues per listening socket:

- The **SYN queue** holds half-open connections: a SYN arrived and a SYN-ACK went out, but the final ACK has not come back. These are in state SYN-RECEIVED. In current Linux source it counts as full at the same limit as the accept queue, min(backlog, somaxconn) (`inet_csk_reqsk_queue_is_full` in include/net/inet_connection_sock.h). `tcp_max_syn_backlog` only matters when SYN cookies are off; listen(2) notes that with SYN cookies enabled (the Linux default) it is ignored.
- The **accept queue** holds connections whose handshake is complete, waiting for `accept()`. Its limit is the `backlog` argument of `listen()`.

The listen(2) man page says the backlog is silently capped at `/proc/sys/net/core/somaxconn`, whose default has been 4096 since Linux 5.4 (128 before). So `listen(fd, 10000)` gets 4096 by default, and `listen(fd, 128)` gets 128 no matter how large somaxconn is.

**Animation: From SYN to accept()**
1. A SYN arrives. The kernel replies with SYN-ACK and records a small request entry in the SYN queue. The application knows nothing yet.
2. The client's ACK completes the handshake. The entry becomes a full socket and moves to the accept queue. The client already considers the connection open and may send data.
3. accept() takes the oldest connection off the accept queue and returns its file descriptor to the program.
4. Overflow: the program stops calling accept() and the accept queue reaches its limit. Linux then drops new SYNs and ignores final ACKs, counting each as a listen overflow.

The overflow behavior surprises people. In the Linux source (`tcp_conn_request` in net/ipv4/tcp_input.c and `tcp_check_req` in net/ipv4/tcp_minisocks.c), a full accept queue makes the kernel **silently drop** new SYNs, and drop the final ACK of a handshake it cannot place. No error goes back. The client's SYN is retransmitted after its initial 1 second timeout, so the user sees a connection that takes a second or more to open, or times out.

There is a sharper edge: when the final ACK is dropped, the **client** already thinks it is connected and may send its request, while the server still treats the connection as half-open and resends its SYN-ACK. Setting `tcp_abort_on_overflow` to 1 sends a reset instead, and the kernel documentation warns this can harm clients, since a short burst becomes hard failures.

**Predict:** A server calls `listen(fd, 128)` on a machine where `somaxconn` is 4096. How many completed connections can wait in its accept queue?

*Answer:* About 128. The effective limit is the smaller of the two values: somaxconn is a ceiling, not a default. (Current Linux source treats the queue as full only when its length exceeds the limit, so one extra connection fits.) Many frameworks pass their own backlog value, so check what your server actually passes to listen().

You can see both numbers on a live system. For a listening socket, `ss -lnt` shows the current accept queue length in the **Recv-Q** column and the backlog limit in **Send-Q**; the kernel fills them from `sk_ack_backlog` and `sk_max_ack_backlog` in net/ipv4/tcp_diag.c. Running `nstat -az TcpExtListenOverflows TcpExtListenDrops` shows how many times the queue overflowed since boot.

A Recv-Q that keeps hitting Send-Q means the application is not accepting fast enough. A bigger backlog only absorbs bursts; if the process is too slow on average, the queue fills anyway.

> **tip:** A flood of forged SYNs fills the SYN queue rather than the accept queue. Linux then falls back to **SYN cookies**, which encode the connection state in the SYN-ACK's sequence number. How that attack and defense work is covered in *Network attacks and defences*. The kernel docs stress that SYN cookies are a fallback, not a way to absorb legitimate load.

**Quiz:** During a traffic spike, clients report that connecting to your service sometimes takes just over 1 second, but never fails outright. `ss -lnt` shows Recv-Q equal to Send-Q on the listening socket. What is the most likely cause?
A. The network is losing packets
B. The accept queue is full, so the kernel drops SYNs and clients wait for their 1 second SYN retransmission
C. TLS certificates are slow to verify
D. The SYN queue is full because of a SYN flood

*Answer:* B. The accept queue is full, so the kernel drops SYNs and clients wait for their 1 second SYN retransmission. Recv-Q equal to Send-Q on a listener means the accept queue is at its limit. Dropped SYNs are retried after the initial RTO of 1 second, which matches the delay. Speed up accepting (more workers, shorter accept-loop stalls) or raise the backlog for bursts.

**Quiz:** You raise `somaxconn` to 65535 but the accept queue still overflows at 511 connections. Why?
A. The server passes backlog 511 to listen(), and the effective limit is the smaller value
B. somaxconn only applies to IPv6
C. The SYN queue limits the accept queue
D. A reboot is required

*Answer:* A. The server passes backlog 511 to listen(), and the effective limit is the smaller value. The limit is min(backlog, somaxconn). Servers pass their own value: nginx's documentation gives a default listen backlog of 511 on Linux. Raise the application setting too.

## Lesson 6: Closing a connection: FIN, half-close, TIME_WAIT and CLOSE_WAIT

Each direction of a TCP connection closes separately. A **FIN** segment means: I will send no more data. The other side can keep sending until it also sends FIN. When your program calls `shutdown(fd, SHUT_WR)` it sends FIN but can still read; this is a **half-close**. Calling `close()` gives up both directions on that descriptor.

Tiny example: a client uploads a file and calls `shutdown(SHUT_WR)` to signal it is done. The server sees `recv` return 0 (end of stream), computes a checksum, sends it back, and then closes. The client reads the checksum after its own side was already closed for writing.

**Animation: A normal close, with the states each side passes through**
1. A closes first: it sends FIN and enters FIN-WAIT-1. The side that closes first is called the active closer.
2. B's kernel acknowledges at once. B is now in CLOSE-WAIT: its program will see end of stream on its next recv, and B may still send data.
3. Half-closed: data still flows from B to A. A is in FIN-WAIT-2, waiting for B's FIN.
4. B's program calls close(), so B sends its own FIN and waits in LAST-ACK.
5. A acknowledges and enters TIME-WAIT. B is done when this ACK arrives. A must linger before it forgets the connection.

Why linger? RFC 9293 gives two reasons for **TIME-WAIT**: to be sure the remote side received the final ACK (if it was lost, B resends its FIN and A must still be able to answer), and to keep delayed segments from the old connection from being accepted by a new connection that reuses the same 4-tuple.

The RFC sets the wait to twice the **maximum segment lifetime** (MSL), with MSL taken to be 2 minutes, so 4 minutes. Linux uses a fixed 60 seconds (`TCP_TIMEWAIT_LEN` in include/net/tcp.h). Only the side that closes first gets TIME-WAIT (in a simultaneous close, both do).

```
import socket, time

def listener(port, reuse):
    s = socket.socket()
    if reuse:
        s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.bind(("127.0.0.1", port))
    s.listen()
    return s

srv = listener(0, reuse=False)
port = srv.getsockname()[1]
cli = socket.create_connection(("127.0.0.1", port))
conn, _ = srv.accept()
conn.close()          # the server closes first: its side will sit in TIME_WAIT
time.sleep(0.2)
cli.close()
srv.close()           # "restart" the server
time.sleep(0.2)

for reuse in (False, True):
    try:
        listener(port, reuse).close()
        print(f"reuse={reuse}: bind ok")
    except OSError as e:
        print(f"reuse={reuse}: {type(e).__name__}: {e.strerror}")

# Output (macOS):
# reuse=False: OSError: Address already in use
# reuse=True: bind ok
```
*A restarted server cannot rebind its port while an old connection on it sits in TIME_WAIT, unless it sets SO_REUSEADDR. Server frameworks set it for you.*

The busier problem is on the **client** side. A client that opens a fresh connection for every request to one server, and closes first, leaves a TIME-WAIT socket per request. Each one holds its 4-tuple, including an ephemeral port, for 60 seconds.

With Linux's default port range of 32768 to 60999, there are 28,232 ephemeral ports. Toward one destination address and port, that allows about 28,232 / 60 = **470 new connections per second**, sustained, before `connect()` starts failing with "Cannot assign requested address" (EADDRNOTAVAIL).

**Animation: Sustainable new connections per second to one destination**
1. 28,232 ports divided by how long each stays in TIME-WAIT. At Linux's 60 seconds the ceiling is about 470 per second.
2. Widening the range to 1024 to 65535 gives 64,512 ports and about 1,075 per second at 60 s. Better, but connection reuse removes the problem entirely.

Fixes, in order of preference: **reuse connections** (pools, keep-alive); spread load over more destination addresses or ports; widen `ip_local_port_range` (and reserve your own listening ports with `ip_local_reserved_ports`). Linux's `tcp_tw_reuse` lets a new outgoing connection take over a TIME-WAIT 4-tuple when it is safe; its default (2) enables this only for loopback traffic, and the kernel docs say not to change it without expert advice.

Two other states signal real trouble. **CLOSE-WAIT** means the peer closed and your program has not called `close()` yet: a pile of CLOSE-WAIT sockets is a descriptor leak in your code, and no kernel setting fixes it. A **reset** (RST) aborts a connection instantly; RFC 9293 says a host that closes while received data is still unread should send RST to show data was lost, which the peer sees as connection reset by peer.

> **warn:** TIME-WAIT is normal and protects correctness; thousands of TIME-WAIT sockets on a busy client are expected. Do not force resets with `SO_LINGER` set to zero just to avoid it. CLOSE-WAIT is the opposite: it never goes away on its own, because it waits for your program to call close().

**Quiz:** `ss -tan` on an API server shows 20,000 sockets in CLOSE-WAIT, growing over days. What is wrong?
A. The server closes connections too fast, so TIME-WAIT should be shortened
B. The network is dropping FIN segments
C. Clients close their side but the server's code never calls close() on those sockets
D. somaxconn is too small

*Answer:* C. Clients close their side but the server's code never calls close() on those sockets. CLOSE-WAIT means the peer's FIN arrived and the local application has not closed. Usually an error path forgets to close, or a pool never releases dead connections. Fix the code; kernel tuning cannot.

**Quiz:** A batch job opens a new connection to one database address and port for every query and closes it first. On Linux defaults, roughly what sustained rate will exhaust ephemeral ports?
A. About 47 queries per second
B. About 4,700 queries per second
C. There is no limit, because ports are reused at once
D. About 470 queries per second

*Answer:* D. About 470 queries per second. 28,232 ports, each held in TIME-WAIT for 60 s, gives about 470 new connections per second to one destination. A connection pool avoids it.

## Lesson 7: Segments, sequence numbers and cumulative ACKs

TCP numbers bytes, not packets. Tiny example: your program writes 4,000 bytes. The kernel cuts them into segments no larger than the **MSS** (maximum segment size), the biggest payload the peer said it accepts. With an MSS of 1,460 bytes, the 4,000 bytes travel as 1,460 + 1,460 + 1,080. Counting from 0 for readability, the segments start at sequence numbers 0, 1,460 and 2,920.

Where does 1,460 come from? An Ethernet link carries at most 1,500 bytes of IP packet (its **MTU**, maximum transmission unit). Subtract 20 bytes of IPv4 header and 20 bytes of TCP header: 1,460. Over IPv6, whose header is 40 bytes, it is 1,440. TCP options such as timestamps take a few more bytes from each segment. If a link on the path has a smaller MTU (a VPN tunnel, say), the sender must learn the **path MTU**: classic Path MTU Discovery (RFC 1191) relies on ICMP "fragmentation needed" messages ("packet too big" in IPv6), and firewalls that drop ICMP create black holes where full-sized segments vanish. Packetization Layer PMTUD (RFC 4821) probes instead; Linux supports it via `tcp_mtu_probing`.

The receiver answers with an **acknowledgment number**: the next byte it expects. That one number says I have everything before this byte, so it is called a **cumulative ACK**. RFC 9293 names the sender's two key positions: **SND.UNA**, the oldest byte sent but not yet acknowledged, and **SND.NXT**, the next byte to send. The receiver tracks **RCV.NXT**, the next byte it expects.

Everything between SND.UNA and SND.NXT is **in flight**. The sender must keep a copy of those bytes in its send buffer until they are acknowledged, because it may need to send them again.

**Animation: 4,000 bytes in three segments**
1. Three segments, starting at byte 0, 1,460 and 2,920. The last ends at 4,000. Nothing sent yet: SND.UNA and SND.NXT both point at 0.
2. All three are sent. SND.NXT moves to 4,000. All 4,000 bytes are in flight and must stay in the send buffer.
3. The ACK 1460 arrives: the receiver has bytes 0 to 1,459. SND.UNA advances and the first segment's copy can be freed.
4. A single ACK 4000 acknowledges both remaining segments at once. That is what cumulative means: one number covers everything before it.

Receivers do not acknowledge every segment immediately. A **delayed ACK** waits briefly in case there is reply data to piggyback on, or another segment to cover with the same ACK. RFC 1122 and RFC 9293 require the delay to be less than 0.5 seconds and recommend, in a stream of full-sized segments, an ACK for at least every second segment. Linux's bounds are 40 ms and 200 ms (`TCP_DELACK_MIN` and `TCP_DELACK_MAX` in include/net/tcp.h). Lesson 14 shows how delayed ACKs can stall small requests.

**Predict:** Segments starting at 0, 1,460 and 2,920 are sent. The middle one is lost; the third arrives. What acknowledgment number does the receiver send when the third arrives?

*Answer:* 1460 again. A cumulative ACK can only name the first missing byte, and byte 1,460 is still missing. Repeating the same ACK is called a **duplicate ACK**. The receiver holds bytes 2,920 to 3,999 in its buffer but cannot report them with a plain ACK. That limitation is what SACK fixes in the next lesson.

**Quiz:** Counting from 0 relative to its initial sequence number, a client sends 3 full segments with MSS 1,460, and the receiver gets all of them. What is the ACK number?
A. 1460
B. 2920
C. 4380
D. 4381

*Answer:* C. 4380. 3 x 1,460 = 4,380. The ACK names the next expected byte, which is 4,380 when bytes 0 to 4,379 have arrived.

**Quiz:** Why must the sender keep bytes between SND.UNA and SND.NXT in memory?
A. The receiver may ask to read them twice
B. They are not yet acknowledged, so they may have to be retransmitted
C. IP requires a copy for checksums
D. To compute the congestion window

*Answer:* B. They are not yet acknowledged, so they may have to be retransmitted. Until a cumulative ACK covers them, the sender cannot know they arrived. This is one reason send buffer size matters for fast, long-distance transfers.

## Lesson 8: When a segment is lost: duplicate ACKs, fast retransmit and SACK

A sender learns about loss in two ways. The slow way is a **retransmission timer**: if the oldest unacknowledged byte is not acknowledged within the **RTO** (retransmission timeout), send it again. Lesson 9 covers how the RTO is chosen; it is at least 200 ms on Linux and often more. The fast way uses the duplicate ACKs from the last lesson.

Tiny example: five segments are sent and the second is lost. Segments 3, 4 and 5 each arrive out of order, and each triggers an immediate duplicate ACK for the missing byte. After three duplicates the sender resends segment 2 without waiting for the timer.

**Animation: Fast retransmit after three duplicate ACKs (MSS 1,460)**
1. Segment 1 (bytes 0 to 1,459) arrives and is acknowledged with ACK 1460. Segment 2 is dropped by a router.
2. Segment 3 arrives out of order. RFC 5681 says the receiver should send an immediate duplicate ACK: still 1460.
3. Segments 4 and 5 produce duplicates 2 and 3. Each one also tells the sender that a segment left the network.
4. Third duplicate: the sender retransmits segment 2 at once. The receiver now has bytes 0 to 7,299 and the ACK jumps to 7300.

Why wait for three duplicates rather than one? Because the network can reorder packets, and a reordered segment also produces duplicate ACKs. RFC 5681 uses three as the signal that a segment is really lost. After the fast retransmit, **fast recovery** keeps sending new data at a reduced rate instead of starting over, since the duplicate ACKs prove that packets are still getting through (lesson 11 covers the rate cut).

With plain cumulative ACKs the sender only learns about one hole per round trip. **SACK** (selective acknowledgment, [RFC 2018](https://www.rfc-editor.org/rfc/rfc2018)) adds an option listing the byte ranges the receiver holds beyond the hole: up to 4 blocks, or 3 when the timestamps option is also present. Linux enables SACK by default (`tcp_sack`).

**Animation: A receive buffer with two holes, and what SACK reports**
1. Eight segments were sent. Segments 2, 6 and 8 have not arrived. A plain ACK can only say 1460: everything after the first hole is invisible to the sender.
2. With SACK the same ACK carries blocks 2920 to 7300 and 8760 to 10220: segments 3 to 5 and 7 are safe. The sender resends only 2 and 6, and treats 8 as suspect.
3. Both retransmissions arrive. The cumulative ACK jumps to 10220 (end of segment 7). Only segment 8 remains, recovered by the next ACKs or by a probe.

Duplicate ACKs need segments **after** the lost one. If the very last segment of a response is lost, nothing follows it, no duplicates come back, and the sender waits for the full RTO. This **tail loss** hurts short request and response exchanges most.

[RFC 8985](https://www.rfc-editor.org/rfc/rfc8985) describes **RACK-TLP**, which Linux uses: RACK detects loss from per-segment send times (a segment is lost if one sent later has already been acknowledged, after a short reordering window) instead of counting duplicates, and **TLP** (tail loss probe) sends a probe (new data if any is waiting, otherwise the last segment again) after a probe timeout of about two smoothed RTTs, to provoke an ACK and turn a long timeout into a fast recovery. The kernel's `tcp_recovery` documentation says RACK is now the only loss detection algorithm Linux supports, and `tcp_early_retrans` enables TLP by default.

> **key:** Loss repaired by duplicate ACKs or RACK costs about one extra round trip. Loss repaired by the retransmission timer costs at least 200 ms on Linux, often much more, and also collapses the sending rate (lesson 11). Tail losses and losses on very small windows are the ones that end up waiting for the timer.

**Quiz:** An RPC response fits in 2 segments. The second segment is lost. Without tail loss probes, how does the sender recover?
A. It waits for the retransmission timeout, since no later segment exists to generate duplicate ACKs
B. Three duplicate ACKs trigger fast retransmit
C. The receiver sends a NACK naming the lost segment
D. IP retransmits it automatically

*Answer:* A. It waits for the retransmission timeout, since no later segment exists to generate duplicate ACKs. Duplicate ACKs need later segments to arrive. With nothing after the lost one, only the timer fires. TLP exists to probe early in exactly this case.

**Quiz:** Why does fast retransmit wait for three duplicate ACKs instead of one?
A. To save bandwidth on ACKs
B. Because RFC 9293 forbids retransmitting sooner
C. Because packets can be reordered, and one or two duplicates are often just reordering
D. To let the receiver's buffer drain

*Answer:* C. Because packets can be reordered, and one or two duplicates are often just reordering. Reordering also produces duplicate ACKs. Retransmitting on the first would send many unnecessary copies. Time-based RACK handles reordering more directly with an adaptive window.

## Lesson 9: How long to wait: RTT estimation, RTO and exponential backoff

How long should a sender wait before it decides a segment is lost? Too short and it resends data that was merely slow, wasting bandwidth on a path that is probably congested already. Too long and every loss stalls the connection.

Tiny example: RTT samples of 100, 120 and 80 ms. A timeout of 150 ms looks safe. Then one sample comes back at 300 ms because a queue filled up. A good timer should adapt to both the average and the jitter. [RFC 6298](https://www.rfc-editor.org/rfc/rfc6298) gives the standard recipe, built on Van Jacobson's 1988 work.

$$
\text{RTTVAR} \leftarrow \tfrac{3}{4}\,\text{RTTVAR} + \tfrac{1}{4}\,\lvert \text{SRTT} - R \rvert, \qquad \text{SRTT} \leftarrow \tfrac{7}{8}\,\text{SRTT} + \tfrac{1}{8}\,R
$$
*R is a new RTT sample, SRTT the smoothed RTT and RTTVAR the smoothed deviation. RTTVAR is updated first, using the old SRTT. The first sample sets SRTT = R and RTTVAR = R/2.*

$$
\text{RTO} = \text{SRTT} + \max(G,\ 4\,\text{RTTVAR})
$$
*G is the clock granularity, tiny on modern systems. The deviation term is weighted 4 times, so jitter raises the timeout quickly.*

**Animation: Computing RTO from six RTT samples**
1. First sample 100 ms: SRTT = 100, RTTVAR = 50, so RTO = 100 + 4 x 50 = 300 ms. With little history, the timer is generous.
2. 120 ms: RTTVAR = 0.75 x 50 + 0.25 x 20 = 42.5, SRTT = 102.5, RTO = 272.5 ms.
3. 80 ms: deviation shrinks to 37.5, RTO = 249.7 ms. Stable samples tighten the timer.
4. A 300 ms spike: SRTT moves only to 124.7, but RTTVAR jumps to 78.2, so RTO rises to 437.5 ms. The variance term reacts fast; the average reacts slowly.
5. Two normal samples of 100 ms bring RTO back down to 381.0 then 335.1 ms. The timer forgets the spike gradually.

Three more rules from RFC 6298 matter in practice:

- **Initial RTO** is 1 second, before any sample exists. That is why a lost SYN costs a full second.
- **Karn's algorithm**: never take an RTT sample from a retransmitted segment, because you cannot tell whether the ACK answers the first or the second copy. Timestamps remove that ambiguity.
- **Minimum RTO** should be 1 second. Linux deliberately uses a lower floor of 200 ms (`tcp_rto_min_us`, default 200000) and a ceiling of 120 seconds (`tcp_rto_max_ms`). Its estimator lives in `tcp_rtt_estimator()` in net/ipv4/tcp_input.c and follows the same idea with its own refinements, so its numbers will not match the textbook arithmetic exactly.

When the timer fires again for the same data, the sender doubles the RTO: **exponential backoff**. If the path is congested, the worst thing every sender could do is retry at a fixed rate.

How long until TCP gives up? On Linux, `tcp_retries2` (default 15) sets it. The kernel documentation works it out for a hypothetical connection starting at the 200 ms minimum: 15 retransmissions, with the RTO doubling until it hits the 120 s cap, give a timeout of **924.6 seconds**, about 15 and a half minutes, and that is a lower bound. A connection to a host that vanished keeps retrying for at least that long, unless your application gives up first.

**Animation: Successive RTOs with exponential backoff (starting at 200 ms)**
1. Each timeout doubles: 0.2, 0.4, 0.8 ... 102.4 seconds for the first ten. The next would be 204.8 s, so it is capped at 120 s.
2. Cumulative time waited after each timeout: already 204.6 s after ten. Six more capped timeouts of 120 s bring the total to 924.6 s, matching the kernel docs.

Connection setup has its own limit. `tcp_syn_retries` (default 6) caps SYN retransmissions, and the kernel documentation says that with current defaults the attempt finally times out after 131 seconds. Recent kernels resend the first few SYNs at a fixed 1 second interval before doubling (`tcp_syn_linear_timeouts`, default 4).

> **key:** TCP's own timeouts are measured in minutes because they must work on terrible paths. Your service's timeouts should be measured in what users tolerate. Always set a connect timeout and a request deadline in the application; never rely on TCP to tell you a peer is gone.

**Quiz:** SRTT is 100 ms and RTTVAR is 20 ms. A new sample R = 140 ms arrives. Using RFC 6298 arithmetic (ignore G and the 1 s minimum), what is the new RTO?
A. 180 ms
B. 205 ms
C. 225 ms
D. 260 ms

*Answer:* B. 205 ms. RTTVAR = 0.75 x 20 + 0.25 x |100 - 140| = 15 + 10 = 25. SRTT = 0.875 x 100 + 0.125 x 140 = 105. RTO = 105 + 4 x 25 = 205 ms.

**Quiz:** Why must RTT samples not be taken from retransmitted segments (Karn's algorithm)?
A. Retransmitted segments are smaller
B. Retransmissions skip the network queue
C. The receiver does not acknowledge retransmissions
D. An ACK after a retransmission might answer either copy, so the measured time could be far too short or too long

*Answer:* D. An ACK after a retransmission might answer either copy, so the measured time could be far too short or too long. If the original was merely delayed, the ACK may answer it, and timing from the retransmission gives a tiny RTT. Timestamps echo the send time and remove the ambiguity.

## Lesson 10: Flow control: the receive window and the bandwidth-delay product

A fast sender can overwhelm a slow reader. Tiny example: a server streams a 1 GB file to a client whose program reads 1 MB per second because it is writing to a slow disk. The bytes have to wait somewhere, and TCP's answer is: in the receiver's buffer, and once that is full, in the sender's buffer, with nothing on the wire in between.

Every segment the receiver sends carries a **window** field: how many more bytes it has room for beyond the acknowledgment number. This is the **receive window** (rwnd). The sender must never have more unacknowledged data in flight than the window allows. That is **flow control**.

**Animation: An 8 KB receive buffer and the window it advertises**
1. Empty buffer: the receiver advertises a window of 8 KB.
2. 5 KB arrive but the application has not read yet. The ACK advertises a window of 3 KB.
3. 3 KB more arrive. The buffer is full and the window is 0: a zero window. The sender must stop sending new data.
4. The application reads 4 KB. The receiver sends a window update of 4 KB and the sender resumes. If that update is lost, the sender's periodic zero-window probes discover the open window.

RFC 9293 requires a sender facing a zero window to keep **probing**: send a byte now and then to see if the window has reopened. As long as the receiver keeps acknowledging the probes, the connection stays open indefinitely; the RFC's example is a printer out of paper. So a reader that stops reading does not kill a connection by itself. RFC 9293 also requires **silly window syndrome** avoidance: the receiver does not advertise tiny window openings and the sender does not send tiny segments into them, so a slow reader does not turn the stream into a trickle of few-byte packets.

The window also caps throughput on healthy connections. At most one window of data can be in flight per round trip, so:

$$
\text{throughput} \le \frac{\text{window}}{\text{RTT}} \qquad\qquad \text{BDP} = \text{bandwidth} \times \text{RTT}
$$
*The bandwidth-delay product (BDP) is how many bytes must be in flight to keep a path full. The window must be at least the BDP to use the whole path.*

Worked example. The window field in the TCP header is 16 bits, so without extensions the largest window is 65,535 bytes. At an RTT of 100 ms that caps a connection at 65,535 x 8 / 0.1 = **5.24 Mbit/s**, even on a 10 Gbit/s link.

A 1 Gbit/s path with 100 ms RTT has a BDP of 10^9 x 0.1 / 8 = **12.5 MB** (about 11.9 MiB). To fill it, the receiver must advertise a window, and keep a buffer, of at least 12.5 MB.

**Animation: Throughput ceiling set by the window, versus RTT**
1. A 64 KiB window: 524 Mbit/s at 1 ms, but only 5.24 Mbit/s at 100 ms. Window-limited throughput falls as 1/RTT.
2. A 4 MiB window keeps a 1 Gbit/s link full up to about 33 ms RTT, then the window becomes the limit again.
3. A 32 MiB window fills 1 Gbit/s out to about 268 ms. Long, fast paths need large windows, which is what window scaling provides.

**Window scaling** ([RFC 7323](https://www.rfc-editor.org/rfc/rfc7323)) multiplies the window field by $2^S$, where the shift count S is announced in the SYN. S is limited to 14, giving windows up to 2^30 bytes = 1 GiB. Both sides must send the option in the handshake, or neither scales; a **middlebox** (a firewall, NAT or load balancer in the path that inspects or rewrites packets) that strips it pins the connection at 64 KiB.

Linux sizes buffers automatically. `tcp_rmem` has three values: min, default (131,072 bytes, which the kernel docs say gives an initial window of 65,535) and max (between 131,072 bytes and 32 MB depending on RAM). With `tcp_moderate_rcvbuf` on, the default, the kernel grows each socket's receive buffer toward what the path needs, up to that max.

> **warn:** Setting `SO_RCVBUF` or `SO_SNDBUF` yourself turns that autotuning off for the socket (per the kernel's ip-sysctl docs), and socket(7) notes that the kernel doubles the value you pass to allow for bookkeeping. A hard-coded 64 KB buffer from an old tuning guide can cap a modern long-distance transfer at a few Mbit/s. Measure before overriding.

**Predict:** A reader stops calling `recv()` for 10 minutes while the sender has more data. Does the connection fail?

*Answer:* Not by itself. The receive window drops to zero, the sender stops and sends zero-window probes, and the receiver keeps acknowledging them, so RFC 9293 requires the sender to keep the connection open. The sender's own `send()` calls block (or return EAGAIN) once its send buffer fills. One exception: on Linux, `TCP_USER_TIMEOUT` also counts time spent with data stuck behind a zero window (tcp(7)), so a socket with that option set will be closed with ETIMEDOUT.

**Quiz:** A backup job copies data between data centers 40 ms apart over a 10 Gbit/s link. What receive window is needed to fill the link with one connection?
A. About 64 KB
B. About 5 MB
C. About 50 MB
D. About 500 MB

*Answer:* C. About 50 MB. BDP = 10^10 bit/s x 0.04 s / 8 = 5 x 10^7 bytes = 50 MB. That needs window scaling and a buffer maximum at least that large: Linux's default `tcp_rmem` max (32 MB at most) falls short, so raise it, and `tcp_wmem`'s on the sender (or use several parallel connections).

## Lesson 11: Congestion control: the 1986 collapse, slow start and AIMD

Flow control protects the receiver. Nothing so far protects the **network**. In October 1986 the internet had its first congestion collapse: Van Jacobson's paper *Congestion Avoidance and Control* reports that throughput between LBL (Lawrence Berkeley Laboratory) and UC Berkeley, sites 400 yards apart, dropped from 32 kbit/s to 40 bit/s. Jacobson found that the fault lay in the TCP implementations: the obvious ways to build a window-based protocol do exactly the wrong thing when the network is congested.

His fix rests on **conservation of packets**: a connection running steadily should put a new packet into the network only when an old one leaves. From that came RTT variance estimation, exponential backoff and slow start (lesson 9 and below), still the basis of TCP today. Each sender keeps a **congestion window** (cwnd), its own estimate of how much data the path can hold, and treats loss as a sign it sent too much. The sender may have at most min(cwnd, rwnd) bytes in flight.

The rules are in [RFC 5681](https://www.rfc-editor.org/rfc/rfc5681). Windows are counted in segments here for readability.

1. **Slow start**: begin with a small initial window, then add one segment for each segment acknowledged. That doubles cwnd every round trip, so slow start is not slow: it is exponential. [RFC 6928](https://www.rfc-editor.org/rfc/rfc6928) sets the initial window to min(10 x MSS, max(2 x MSS, 14,600 bytes)), so 10 segments for a 1,460-byte MSS; Linux uses 10 (`TCP_INIT_CWND`).
2. **Congestion avoidance**: once cwnd reaches the slow start threshold (**ssthresh**), add about one segment per round trip instead.
3. **On loss detected by duplicate ACKs**: set ssthresh to half the data in flight (at least 2 segments) and continue from there. This is the **multiplicative decrease**.
4. **On a retransmission timeout**: set cwnd to 1 segment and slow start again.

Additive increase plus multiplicative decrease is called **AIMD**.

**Animation: cwnd per round trip under the RFC 5681 rules (segments)**
1. Slow start from 10 segments: 10, 20, 40, 80. Each round trip doubles the window.
2. Loss in round 4 is detected by duplicate ACKs. ssthresh becomes 40 and cwnd continues from 40: the window halves instead of collapsing.
3. Congestion avoidance: one segment more per round trip, 41, 42 ... 45. Repeat this cycle and you get TCP's sawtooth.
4. Same loss, but detected by a timeout instead: cwnd drops to 1 and slow start runs again up to ssthresh 40 (1, 2, 4, 8, 16, 32). Timeouts are far more expensive.

Slow start explains why short transfers are dominated by round trips, not bandwidth. With an initial window of 10 segments of 1,460 bytes, and no loss, the bytes delivered after each round trip add up as follows.

**Animation: Delivering 1 MB with slow start (IW 10, MSS 1,460)**
1. Round 1 sends 10 segments, 14.6 KB. Round 2 sends 20 more: 43.8 KB in total.
2. By round 5 the window is 160 segments and 452.6 KB have been delivered.
3. Round 6 brings the total to 919.8 KB; 1 MB completes in round 7. A 1 MB response needs 7 round trips after the handshake: 700 ms at 100 ms RTT, whatever the link speed.

> **warn:** An idle connection loses its window. Linux's `tcp_slow_start_after_idle` (default on) shrinks cwnd once the connection has been idle for longer than one RTO, following RFC 2861: it halves cwnd for each RTO of idle time, down to the initial window (`tcp_cwnd_restart`; BBR manages this itself). A pooled connection that sat idle may therefore start the next large response in slow start again. Bulk-transfer services sometimes turn this off; know it exists before you blame the network.

**Quiz:** With initial window 10 segments of 1,460 bytes and no loss, how many round trips of data transfer does a 400 KB response need?
A. 2
B. 3
C. 5
D. 10

*Answer:* C. 5. Cumulative bytes after rounds 1 to 5: 14.6, 43.8, 102.2, 219 and 452.6 KB. 400 KB is first covered in round 5.

**Quiz:** Why does TCP react much more harshly to a retransmission timeout than to three duplicate ACKs?
A. Timeouts are always caused by a broken receiver
B. Duplicate ACKs prove packets are still arriving; a timeout means the sender heard nothing, which suggests heavy congestion
C. RFC 9293 requires it for security
D. Timeouts happen only during the handshake

*Answer:* B. Duplicate ACKs prove packets are still arriving; a timeout means the sender heard nothing, which suggests heavy congestion. Each duplicate ACK means a later segment arrived, so the path still works and halving is enough. Silence until the timer fires suggests the path is badly congested, so TCP restarts from 1 segment.

## Lesson 12: Throughput under loss, and how CUBIC grows the window

If a connection loses one packet in every 10,000, how fast can it go? AIMD gives a clean answer. Tiny example: imagine the window climbs by one segment per round trip from W/2 to W, then a loss halves it, over and over. That sawtooth averages three quarters of W, and the number of packets sent per cycle fixes how often a loss happens.

[RFC 9438](https://www.rfc-editor.org/rfc/rfc9438), which specifies CUBIC, quotes the general result for an AIMD sender that adds $\alpha$ segments per RTT and multiplies by $\beta$ on loss, with packet loss rate p:

$$
\overline{W}_{\text{AIMD}(\alpha,\beta)} = \sqrt{\frac{\alpha\,(1+\beta)}{2\,(1-\beta)\,p}} \qquad \overline{W}_{\text{Reno}} = \sqrt{\frac{1.5}{p}} \approx \frac{1.22}{\sqrt{p}}
$$
*Average window in segments. Reno is AIMD with alpha = 1 and beta = 0.5. Throughput is roughly the average window times MSS divided by RTT.*

Worked numbers with MSS 1,460 bytes and RTT 100 ms:

- p = 1 in 100: average window 12.2 segments, about **1.43 Mbit/s**.
- p = 1 in 10,000: 122.5 segments, about **14.3 Mbit/s**.
- p = 1 in a million: 1,224.7 segments, about **143 Mbit/s**. RFC 9438's own table lists about 1,200 for Reno at this loss rate.

Two lessons hide in the formula. Throughput falls only with the square root of loss, so a small loss rate is tolerable. And throughput is inversely proportional to RTT: double the distance, halve the speed, at the same loss rate.

**Animation: Reno throughput versus packet loss rate**
1. At 100 ms RTT, 1 percent loss caps Reno near 1.4 Mbit/s and 1 in a million allows about 143 Mbit/s. Note both axes are logarithmic.
2. At 10 ms RTT the same loss rates allow ten times more. Short paths forgive loss; long paths do not.
3. At 200 ms, 1 in 10,000 loss gives only about 7 Mbit/s. This is why bulk transfers across oceans struggle with classic Reno.

Reno also recovers slowly on fast long paths. If the window was 1,000 segments when a loss halved it to 500, regaining 1,000 at one segment per round trip takes 500 round trips: **50 seconds** at 100 ms RTT.

**CUBIC** fixes this. It is the default congestion control in the Linux, Windows and Apple stacks, according to RFC 9438. After a loss it remembers the window where the loss happened, $W_{max}$, cuts the window to $\beta = 0.7$ of it (a 30 percent cut, gentler than Reno's 50), and then grows along a cubic curve in **time** rather than per ACK:

$$
W_{\text{cubic}}(t) = C\,(t-K)^3 + W_{\max}, \qquad K = \sqrt[3]{\frac{W_{\max}\,(1-\beta)}{C}}, \quad C = 0.4,\ \beta = 0.7
$$
*t is seconds since the window was reduced; K is when the curve returns to the old maximum. Windows are in segments.*

**Animation: CUBIC's window after a loss, compared with Reno (RTT 100 ms)**
1. Wmax = 1,000 segments. CUBIC restarts at 700 and climbs fast, then flattens as it nears 1,000 (concave region). K = 9.09 s.
2. Past K it accelerates again (convex region) to probe for more bandwidth, carefully at first. Reno, restarting from 500 and adding one segment per 100 ms, is still far below.
3. With Wmax = 100, K is only 4.22 s. The curve depends on time, not on RTT, which makes CUBIC fairer between short-RTT and long-RTT flows.

RFC 9438 adds a safety net: CUBIC also tracks what Reno would have reached (the **Reno-friendly region**) and uses the larger of the two, so on short, low-bandwidth paths it never does worse than Reno. It keeps Reno's fast retransmit and fast recovery unchanged; only the growth function and the reduction factor differ. Linux's CUBIC also leaves slow start before any loss using HyStart, which watches ACK spacing and rising RTT; [RFC 9406](https://www.rfc-editor.org/rfc/rfc9406) standardizes a variant, HyStart++. On Linux, `ss -ti` prints the algorithm per connection, and ss(8) notes the default is cubic.

> **key:** Loss-based congestion control sets throughput from loss rate and RTT. When a long-distance transfer is slow, check RTT and retransmissions before anything else: at 200 ms RTT even a 0.01 percent loss rate keeps Reno under 10 Mbit/s, and CUBIC only partly hides it.

**Quiz:** For CUBIC with C = 0.4 and beta = 0.7, Wmax = 100 segments. How long after the reduction does the window return to 100?
A. About 0.75 s
B. About 4.2 s
C. About 7.5 s
D. About 30 s

*Answer:* B. About 4.2 s. K = cube root of (100 x 0.3 / 0.4) = cube root of 75, about 4.22 seconds.

**Quiz:** A Reno flow gets 20 Mbit/s at 50 ms RTT with some loss rate. The same flow is moved to a 100 ms path with the same loss rate. Roughly what throughput should you expect?
A. 40 Mbit/s
B. 20 Mbit/s
C. 14 Mbit/s
D. 10 Mbit/s

*Answer:* D. 10 Mbit/s. Throughput is about MSS x 1.22 / (RTT x sqrt(p)). With p fixed, doubling RTT halves throughput: about 10 Mbit/s.

## Lesson 13: Bufferbloat, ECN and BBR: congestion signals beyond loss

Loss-based congestion control only backs off when a router drops a packet, and routers drop only when their buffer is full. Tiny example: a home router with a 1 MB buffer in front of a 10 Mbit/s uplink. A single upload fills the buffer before any loss occurs, and every packet then waits behind 1 MB of data: 1,000,000 x 8 / 10,000,000 = **0.8 seconds** of extra delay, for everyone sharing the link.

The BBR specification names this problem: on links with deep buffers, loss-based congestion control can cause **bufferbloat** by repeatedly filling those buffers and causing high queuing delays.

**Animation: A deep buffer at the bottleneck**
1. Below capacity, packets cross the router without waiting. RTT is just the propagation time of the path.
2. A loss-based sender keeps growing cwnd. The link is already full, so the extra packets pile up in the router's queue. Throughput does not rise; only delay does.
3. Only when the 1 MB buffer overflows does a packet drop and the sender back off. By then every flow through this link sees 0.8 s of queuing delay.

**ECN** (Explicit Congestion Notification, [RFC 3168](https://www.rfc-editor.org/rfc/rfc3168)) gives routers a gentler signal than dropping. A router that supports it and sees its queue building sets a **CE** (Congestion Experienced) mark in the IP header instead of discarding the packet. The receiver echoes the mark back with the **ECE** flag in its TCP ACKs, and the sender reduces its window as it would for a loss, then sets **CWR** (Congestion Window Reduced) to confirm. Both ends must negotiate ECN in the handshake, and it only helps if routers on the path mark. Linux by default accepts ECN when the peer asks but does not request it (`tcp_ecn` = 2), and newer kernels support Accurate ECN ([RFC 9768](https://www.rfc-editor.org/rfc/rfc9768)), which reports how many packets were marked, as L4S ([RFC 9330](https://www.rfc-editor.org/rfc/rfc9330)) needs.

**BBR** (Bottleneck Bandwidth and Round-trip propagation time), from Google, takes a different approach: instead of reacting to loss, it builds a model of the path. Per the IETF draft specification, it estimates two numbers:

- **BBR.bw**: the bottleneck bandwidth, from the maximum delivery rate recently measured.
- **BBR.min_rtt**: the round trip time with empty queues, the minimum RTT seen over the last 10 seconds.

Their product is the path's BDP. BBR **paces** packets (spaces them out in time) at about the estimated bandwidth and keeps roughly one BDP in flight: enough to fill the link, not enough to build a queue.

**Animation: Delivery rate and RTT versus data in flight**
1. Below one BDP in flight, more data means more delivery rate and RTT stays at its minimum. The link is not yet full.
2. Past one BDP, delivery rate is flat: the link is full. Every extra byte waits in the queue, so RTT grows. BBR aims for the corner at 1 BDP.
3. A loss-based sender keeps going until the buffer overflows, here at 2 BDP: same throughput, twice the RTT. A deeper buffer (slider) moves that point further right.

A model needs fresh measurements, so BBR cycles through phases defined in the draft:

- **Startup** grows the sending rate fast, with a pacing gain of 2.77 (4 ln 2), the smallest gain that doubles the rate every round trip.
- **Drain** paces below the estimate (gain 0.5) to empty the queue Startup created.
- **ProbeBW** spends most of the time near the estimate, periodically pacing at 1.25 times it to discover new bandwidth, then at 0.9 to drain what that probe queued.
- **ProbeRTT**, entered when no lower RTT sample has been seen for 10 seconds, cuts the data in flight to half the BDP for at least 200 ms, so queues drain and min_rtt can be remeasured.

BBR is an Experimental IETF draft and still changing; its current version also reacts when loss exceeds 2 percent. Mainline Linux ships the original version of BBR as the `bbr` module (net/ipv4/tcp_bbr.c): its gains differ from the current draft, and it largely ignores loss, which lets it crowd out CUBIC flows when buffers are shallow. Select it per socket with `TCP_CONGESTION` or system-wide.

> **warn:** Changing the congestion control algorithm only changes how your sender behaves. It does not fix a bufferbloated home router, and it does not help traffic in the other direction. Measure RTT under load, not just idle RTT, when you want to know whether queues are the problem.

**Quiz:** On a path with a deep router buffer, where does a loss-based sender like CUBIC spend most of its time?
A. Near the point where the buffer overflows, with the link full and the queue large
B. Well below one BDP in flight, so the link is underused
C. Around one BDP, keeping queues empty
D. It alternates between zero and one BDP

*Answer:* A. Near the point where the buffer overflows, with the link full and the queue large. Loss-based control only backs off on a drop, which happens when the buffer is full. So it keeps the queue near full, maximizing delay without adding throughput. BBR targets one BDP instead.

**Quiz:** What does BBR's ProbeRTT phase exist for?
A. To measure the bottleneck bandwidth
B. To negotiate ECN with the receiver
C. To drain queues periodically so the minimum RTT can be measured again
D. To recover from a retransmission timeout

*Answer:* C. To drain queues periodically so the minimum RTT can be measured again. While data is queued, every RTT sample includes queuing delay. Cutting in-flight data to half a BDP for 200 ms lets queues empty, so BBR.min_rtt stays accurate.

## Lesson 14: Small writes: Nagle, delayed ACKs and TCP_NODELAY

Every segment carries at least 40 bytes of IPv4 and TCP headers. Tiny example: a remote terminal sends each keystroke as it is typed. One byte of payload travels in a 41-byte packet: 98 percent overhead. In 1984, RFC 896 by John Nagle described this small-packet problem and a simple cure.

**Nagle's algorithm**, as RFC 9293 states it: if there is unacknowledged data in flight, buffer new small writes until either the outstanding data is acknowledged or there is enough to fill a full-sized segment. While waiting, many keystrokes collect into one segment.

Nagle's algorithm meets the **delayed ACK** from lesson 7 and the two can deadlock briefly. Consider a client that writes a request in two pieces, a 100-byte header and then a 100-byte body, and waits for the reply:

1. The header goes out at once, because nothing was in flight.
2. The body is small and the header is unacknowledged, so Nagle holds it.
3. The server has the header but cannot answer without the body, so it has no reply to piggyback an ACK on. It delays its ACK.
4. Only when the delayed-ACK timer fires does the ACK return, releasing the body.

On Linux the delayed-ACK timer is at least 40 ms (`TCP_DELACK_MIN`), and RFC 1122 allows up to 500 ms. A request that should take one round trip takes 40 ms or more.

**Animation: Write, write, read: the Nagle and delayed ACK stall**
1. Simplified model: RTT 1 ms, server delayed-ACK timer 40 ms. The header leaves at t = 0; the body is held by Nagle; the server waits for the body and delays its ACK.
2. The ACK reaches the client at about 41 ms, the body goes out, and the reply arrives at about 42 ms. 40 ms of the 42 were spent waiting on two timers that each made sense alone.
3. Fix: send header and body in one write (or set TCP_NODELAY). Both go out together, the server replies at once, and the request takes about one RTT.

Ways out, best first:

1. **Write whole messages.** Assemble the request in one buffer, or use `writev`/`sendmsg` with several pieces, so it leaves in one call. This also saves system calls.
2. **`TCP_NODELAY`** disables Nagle on a socket; tcp(7) says segments are then sent as soon as possible. RFC 9293 requires that applications be able to do this. Request and response protocols usually want it; Go sets it by default, while Python and Java do not.
3. **`TCP_CORK`** (Linux only) does the opposite: hold partial segments until uncorked, useful for sending a header before `sendfile`. tcp(7) notes a 200 ms ceiling on corking.
4. **`TCP_QUICKACK`** asks the receiver to ACK immediately, but tcp(7) warns the flag is not permanent: the stack can fall back into delayed-ACK mode.

Why is this bug intermittent? Stacks try to be clever. The comment above Linux's delayed-ACK logic in net/ipv4/tcp_input.c explains that when a connection starts up, it wants to ACK as quickly as possible, so early exchanges may not stall at all and the problem appears only later or under some traffic patterns. A write-write-read loop over loopback may not show the stall at all. Do not trust a quick local test; fix the write pattern.

> **warn:** `TCP_NODELAY` is not free. With Nagle off, a program that makes many tiny writes sends many tiny packets, each with 40 or more bytes of headers. The right fix is usually to batch writes in the application; then setting NODELAY just removes the remaining delay on the last partial segment.

**Quiz:** A Redis-like client writes a command header and then its arguments in two `send()` calls and sees p50 latency around 40 ms on Linux, even within one data center. Which change most directly fixes it?
A. Increase the socket send buffer
B. Enable TCP Fast Open
C. Lower tcp_retries2
D. Assemble the whole command in one buffer and send it with one call (and set TCP_NODELAY)

*Answer:* D. Assemble the whole command in one buffer and send it with one call (and set TCP_NODELAY). This is the Nagle plus delayed-ACK pattern: the second small write waits for an ACK the server is delaying. One write per message removes the wait; NODELAY covers any leftover partial segment.

**Quiz:** Nagle's algorithm holds a small write only under one condition. Which?
A. When the receive window is zero
B. When earlier data is still unacknowledged and the new data is less than a full segment
C. When the congestion window is full
D. Always, for 200 ms

*Answer:* B. When earlier data is still unacknowledged and the new data is less than a full segment. If nothing is in flight, even a 1-byte write goes out immediately. Nagle waits only when unacknowledged data exists and there is not yet a full segment to send.

## Lesson 15: When the other side vanishes: errors, keepalives and timeouts

A connection is just state in two kernels. If one machine loses power, the other side learns nothing until it tries to send. Tiny example: a client holds an idle database connection; overnight the database host is replaced. In the morning the client sends a query on the old connection. Either a reset comes back (the new host does not know this connection) or, if the address no longer answers, the query is retransmitted with backoff for many minutes.

An idle connection sends nothing, so nothing can detect a failure. Let us map failures to the errors your program sees, then look at the tools for finding dead peers sooner.

**Animation: What happened, and the error you get**
1. connect() and a reset comes back: nothing listens on that port. connect(2) calls this ECONNREFUSED. It is fast and definite.
2. connect() and nothing comes back: a firewall dropped the SYN or the host is down. After the SYN retries, connect fails with ETIMEDOUT, by default after about two minutes on Linux.
3. Established, and a reset arrives: the peer aborted, closed with unread data, or rebooted and forgot the connection. recv or send fails with ECONNRESET, connection reset by peer.
4. Established, data sent, no ACKs ever: the peer vanished. After tcp_retries2 is exhausted (at least 924.6 s on Linux), the socket fails with ETIMEDOUT.
5. Writing to a connection that was shut down gives EPIPE, and send(2) notes the process also gets SIGPIPE unless MSG_NOSIGNAL is set. Servers commonly ignore SIGPIPE so one dead client cannot kill them.

**Keepalive** detects dead peers on idle connections. With `SO_KEEPALIVE` set, after a connection has been idle for a while TCP sends an empty probe that a live peer must acknowledge. RFC 9293 makes keepalive optional, off by default, and requires the idle interval to default to no less than two hours.

Linux's defaults follow that: `tcp_keepalive_time` 7,200 s of idle, then `tcp_keepalive_probes` 9 probes spaced `tcp_keepalive_intvl` 75 s apart. A dead peer is detected after 7,200 + 9 x 75 = **7,875 seconds**, about 2 hours 11 minutes. Per socket, `TCP_KEEPIDLE`, `TCP_KEEPINTVL` and `TCP_KEEPCNT` override all three.

**Animation: Default Linux keepalive on an idle connection to a dead peer**
1. The peer dies at t = 0. With nothing to send, the connection looks healthy for two hours.
2. At 7,200 s the first probe goes out, then one every 75 s. None is acknowledged.
3. After the ninth unanswered probe, at 7,875 s, the kernel kills the connection and the next call returns ETIMEDOUT. Two hours eleven minutes is far too slow for most services.

Keepalive only covers idle connections. When data is outstanding, the retransmission rules apply instead, and `tcp_retries2` allows at least 15 minutes. **`TCP_USER_TIMEOUT`** (tcp(7)) bounds that: it sets the maximum time in milliseconds that sent data may stay unacknowledged, or buffered data may wait behind a zero window, before the kernel closes the connection with ETIMEDOUT.

Middleboxes add one more reason for keepalive. NATs (network address translators, which rewrite addresses and ports) and firewalls track connections and expire idle ones. [RFC 5382](https://www.rfc-editor.org/rfc/rfc5382) requires a NAT's idle timeout for established TCP connections to be at least 2 hours 4 minutes, but an expired mapping fails silently, and a keepalive or application heartbeat keeps the mapping fresh. In practice many NATs and cloud load balancers expire idle connections after a few minutes (an AWS NAT gateway after 350 seconds), so heartbeat intervals are usually set well below that.

> **key:** Put explicit timeouts at every layer: a connect timeout, a per-request deadline, and an idle heartbeat for long-lived connections. TCP's defaults (about 2 minutes for connect, at least 15 minutes for unacknowledged data, 2 hours 11 minutes for idle keepalive) are meant to never give up on a slow network, which is the opposite of what an online service needs.

**Quiz:** A client sets TCP_KEEPIDLE 60, TCP_KEEPINTVL 10 and TCP_KEEPCNT 5 on an idle connection whose peer has crashed. After how long is the connection declared dead?
A. 60 s
B. 70 s
C. 110 s
D. 300 s

*Answer:* C. 110 s. 60 s idle, then 5 probes at 10 s intervals: 60 + 5 x 10 = 110 s, the same formula as the defaults (7,200 + 9 x 75).

**Quiz:** A database server reboots. A client then sends a query on a connection it opened before the reboot. What does the client most likely see?
A. ECONNRESET, because the rebooted server has no state for that connection and answers with a reset
B. ECONNREFUSED
C. The query succeeds on the old connection
D. Nothing until keepalive fires two hours later

*Answer:* A. ECONNRESET, because the rebooted server has no state for that connection and answers with a reset. After a reboot the server kernel receives a segment for a connection it does not know and replies with RST. The client gets connection reset by peer and must reconnect.

## Lesson 16: Lab: diagnosing a slow or stuck connection

You now know every piece that can limit a TCP connection. This lab turns them into a method. Tiny example: a service downloads a 500 MB file from another region every hour, and it takes far longer than the 100 Mbit/s link should allow. Is the network losing packets, is a window too small, or is the program itself slow?

There are four candidate ceilings, and the slowest one wins: the **link**, the **receive window** (rwnd / RTT), the **congestion window** (cwnd x MSS / RTT), and the **application** (it does not supply or consume data fast enough).

```
# Linux. Commands to try; output depends entirely on your system.
ss -tin state established '( dport = :443 )'   # per-connection TCP internals
ss -lnt                                        # listeners: Recv-Q = accept queue, Send-Q = backlog
ss -tan state close-wait                       # leaked sockets (lesson 6)
nstat -az TcpRetransSegs TcpExtListenOverflows # retransmissions, accept queue overflows
sudo tcpdump -n -i any 'tcp port 443' -w trace.pcap   # capture for Wireshark
curl -o /dev/null -s -w '%{time_connect} %{time_appconnect} %{time_starttransfer}\n' https://example.com
```
*Every number these tools print is one of the quantities from this course.*

`ss -i` prints a connection's internal state. The ss(8) man page defines the fields you need:

- `rtt:<rtt>/<rttvar>`: smoothed RTT and its deviation in ms (lesson 9).
- `rto:` the current retransmission timeout in ms, and `backoff:` how many times it has doubled.
- `mss:` the segment size, `cwnd:` the congestion window in segments, `ssthresh:` the slow start threshold (lessons 7 and 11).
- `retrans:` retransmission counts. The pending timer (`timer:` field) needs `-o` as well: `ss -tio`.
- `send` and `pacing_rate`: the rate the kernel estimates and the rate it paces at.
- `wscale:` the negotiated window scale factors (lesson 10), and the congestion algorithm name, such as cubic or bbr.

**Animation: Which ceiling binds? A worked example at RTT 100 ms**
1. Example values (computed, not captured): link 100 Mbit/s; peer's window stuck at 64 KiB gives 65,535 x 8 / 0.1 = 5.24 Mbit/s; cwnd 40 x 1,460 bytes gives 4.67 Mbit/s. The transfer runs at 4.6.
2. cwnd is the lowest ceiling, so check retrans and loss first. Suppose the path is clean and cwnd grows to 400: its ceiling becomes 46.7 Mbit/s, but the transfer only reaches 5.2.
3. rwnd was the binding limit: the receiver advertised only 64 KiB, often because of a hard-coded SO_RCVBUF or lost window scaling. With a 4 MiB window (335.5 Mbit/s ceiling), cwnd binds again, and the link only once cwnd grows further.

A diagnosis order that follows the course:

1. **Is it connecting at all, and how long does that take?** Split connect, TLS and first byte with curl (lesson 4). Second-long connects under load point to a full accept queue (lesson 5) or lost SYNs.
2. **What is the RTT?** Everything scales with it: handshakes, slow start, window limits, loss tolerance.
3. **Is it losing packets?** Rising `retrans` and a small, sawtoothing cwnd mean congestion or a lossy link (lessons 8, 11 and 12).
4. **Is the window the cap?** Compare throughput with rwnd / RTT; check `wscale` and any hard-coded buffer sizes (lesson 10).
5. **Is it the application?** A large Recv-Q on the receiving socket means the reader is slow; an empty send queue on the sender means the writer is slow. Small-write stalls show up as round numbers like 40 ms (lesson 14).

> **tip:** Run the course's experiments yourself: the framing, TIME_WAIT and echo server snippets in lessons 2, 3 and 6 work with plain Python on Linux or macOS. Then open the capture in Wireshark and find the SYN options, a duplicate ACK and a window update. Seeing each mechanism in a real trace is the fastest way to remember it.

**Quiz:** `ss -ti` on a slow download shows rtt:50/2, mss:1460, cwnd:10, retrans:0/0, and a large wscale. The transfer runs at about 2.3 Mbit/s on a 1 Gbit/s link. Which ceiling binds?
A. The link
B. The receive window
C. The congestion window: 10 x 1,460 x 8 / 0.05 is about 2.3 Mbit/s
D. TLS encryption speed

*Answer:* C. The congestion window: 10 x 1,460 x 8 / 0.05 is about 2.3 Mbit/s. 10 segments x 1,460 bytes per 50 ms is 2.34 Mbit/s, matching the observed rate. With no retransmissions, ask why cwnd stays at 10. One known cause: an application that sends in bursts with idle gaps, whose idle gaps longer than an RTO shrink cwnd back toward the initial window of 10 (lesson 11).

**Quiz:** A receiver's socket shows a Recv-Q that keeps growing, and the sender sees a zero window. Where is the bottleneck?
A. The network path
B. The sender's congestion control
C. The accept queue
D. The receiving application is not reading fast enough

*Answer:* D. The receiving application is not reading fast enough. Recv-Q on an established socket is data the kernel has received but the program has not read. When it fills, the window goes to zero and the sender stops: flow control is working, and the reader is the bottleneck.

## Sources

- [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 5681: TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681)
- [RFC 6298: Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298)
- [RFC 9438: CUBIC for Fast and Long-Distance Networks](https://www.rfc-editor.org/rfc/rfc9438)
- [RFC 7323: TCP Extensions for High Performance (window scaling, timestamps)](https://www.rfc-editor.org/rfc/rfc7323)
- [RFC 2018: TCP Selective Acknowledgment Options](https://www.rfc-editor.org/rfc/rfc2018)
- [RFC 8985: The RACK-TLP Loss Detection Algorithm for TCP](https://www.rfc-editor.org/rfc/rfc8985)
- [RFC 6928: Increasing TCP's Initial Window](https://www.rfc-editor.org/rfc/rfc6928)
- [RFC 7413: TCP Fast Open](https://www.rfc-editor.org/rfc/rfc7413)
- [RFC 3168: The Addition of Explicit Congestion Notification (ECN) to IP](https://www.rfc-editor.org/rfc/rfc3168)
- [RFC 896: Congestion Control in IP/TCP Internetworks (Nagle)](https://www.rfc-editor.org/rfc/rfc896)
- [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 5382: NAT Behavioral Requirements for TCP](https://www.rfc-editor.org/rfc/rfc5382)
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [Van Jacobson and Michael J. Karels: Congestion Avoidance and Control (1988)](https://ee.lbl.gov/papers/congavoid.pdf)
- [IETF CCWG: BBR Congestion Control (Internet-Draft)](https://datatracker.ietf.org/doc/draft-ietf-ccwg-bbr/)
- [Linux kernel docs: IP sysctl (TCP variables)](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)
- [tcp(7) Linux manual page](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [socket(7) Linux manual page](https://man7.org/linux/man-pages/man7/socket.7.html)
- [listen(2) Linux manual page](https://man7.org/linux/man-pages/man2/listen.2.html)
- [ss(8) Linux manual page](https://man7.org/linux/man-pages/man8/ss.8.html)
- [Linux source: include/net/tcp.h (TCP constants)](https://github.com/torvalds/linux/blob/master/include/net/tcp.h)
- [Linux source: net/ipv4/tcp_input.c](https://github.com/torvalds/linux/blob/master/net/ipv4/tcp_input.c)
- [Python documentation: socket module](https://docs.python.org/3/library/socket.html)
