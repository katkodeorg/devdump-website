# TCP/IP for engineers: sockets, handshakes, flow and congestion control

How TCP turns lossy packets into a byte stream your services depend on: sockets and framing, handshake and teardown costs, retransmission timers, flow control, congestion control from Reno to CUBIC and BBR, and timeouts.

Systems foundations · Foundation · 16 lessons · about 192 minutes · https://devdump.katkode.com/courses/tcp-ip-networking

Why it matters: Every service talks over TCP/IP; latency, timeouts and throughput problems start here.

Prerequisites: [Operating systems basics: the three easy pieces of OSTEP](https://devdump.katkode.com/courses/study-operating-systems-basics-ostep.md)

## What you will learn

- Write socket code that frames messages correctly over a byte stream and handles partial reads and end of stream
- Compute the round trips and latency that a new TCP and TLS connection costs, and when connection reuse is worth it
- Explain the listen backlog, TIME_WAIT and CLOSE_WAIT, and compute ephemeral port exhaustion
- Trace loss recovery with duplicate ACKs, SACK and RTO, and compute an RFC 6298 retransmission timeout
- Compute window-limited throughput and the bandwidth-delay product, and size buffers for a path
- Explain slow start, AIMD, CUBIC and BBR, and estimate throughput from loss rate and RTT
- Diagnose Nagle stalls, dead peers and slow transfers with timeouts, keepalives and ss fields

## Lesson 1: What TCP promises on top of a best-effort network

Your program calls `send(sock, "GET /index.html", ...)`. A moment later, a server on another continent reads exactly those bytes, in order, with nothing missing. That feels obvious, but the network below TCP promises almost nothing.

Tiny example: you send four packets numbered 1, 2, 3, 4. The network may deliver 1, 3, 2 and lose 4 entirely. The network routes each packet on its own. Routers drop packets when their queues are full, and two packets can take different paths. This is what **best effort** means: IP (the Internet Protocol) tries to deliver each packet and gives no guarantee.

**TCP** (Transmission Control Protocol) runs in the operating system kernel at both ends. [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) specifies TCP today. TCP turns those unreliable packets into a **reliable, ordered byte stream** between two programs. TCP numbers every byte, and the receiver acknowledges what arrived. TCP resends what did not arrive. It puts bytes back in order before your program sees them.

Three terms matter here. An **IP address** names a machine's network interface (32 bits in IPv4, written like 10.0.0.7). A **port** is a 16-bit number that picks one program's endpoint on that machine. TCP sits in the transport layer, above IP and below your application protocol.

The security course *How networks work, seen by an attacker and a defender* covers these terms in depth. This course focuses on what an engineer who builds services needs. That means the socket API, the costs of connection setup and teardown, timeouts, and how TCP decides how fast to send.

**Animation: Four packets over IP, and what TCP hands the reader**
1. The sender's kernel sends four segments carrying bytes for packets 1 to 4. A segment is TCP's name for one packet's worth of data plus TCP header.
2. The network delivers 1, then 3, then 2, and drops 4. Nothing in IP reports the loss or the reordering.
3. TCP holds 3 until 2 arrives, then hands 1, 2, 3 to the application in order. The reader never sees the reordering.
4. The receiver keeps acknowledging only up to the end of 3, so the sender notices 4 is missing and sends it again. Only then can the reader see byte stream position 4.

TCP promises four things. Each one is worth knowing exactly:

1. **Reliable**: TCP delivers every byte, or the connection reports an error. TCP resends lost data.
2. **Ordered**: bytes come out in the order they went in.
3. **Byte stream**: TCP carries bytes, not messages. Two `send` calls can arrive as one `recv`, or one `send` as three (lesson 3).
4. **Full duplex**: both directions flow independently on one connection.

On top of these promises, TCP does two kinds of rate control:

- **Flow control**: never send more than the receiver has room for (lesson 10).
- **Congestion control**: never send faster than the network path can carry (lessons 11 to 13).

**Animation: Where a send() actually goes**
1. Your program writes into the socket. The bytes are copied into the kernel's send buffer, and send() returns. Nothing has been transmitted yet.
2. The sending TCP cuts the buffer into segments, adds headers, and hands them to IP and the network card. It keeps a copy until they are acknowledged.
3. The receiving TCP puts bytes in order in its receive buffer and sends acknowledgments back. Your peer's program only sees data when it calls recv().

> **warn:** A successful `send()` means only one thing: the kernel accepted your bytes into its send buffer. The send(2) man page says it plainly: no indication of failure to deliver is implicit in a send(). Even a TCP acknowledgment only means that the peer's kernel has the bytes. It does not mean that the peer's program read or processed them. If you need to know that the peer did the work, the application protocol must send a reply.

The alternative is **UDP** (User Datagram Protocol). UDP adds ports and a checksum to IP and nothing else. Each `send` is one datagram that arrives whole or not at all. UDP has no ordering, no retransmission and no rate control. Games, DNS lookups and video calls use UDP when late data is worse than lost data.

TCP's strict ordering has a cost. One lost segment holds back every byte behind it, even bytes of unrelated requests that share the connection. The name for this delay is **head-of-line blocking**. QUIC builds TCP-like reliability on top of UDP in user space. The course *QUIC and HTTP/3: streams, 0-RTT and connection migration* starts where this course ends.

**Quiz:** A client calls `send()` with 500 bytes and it returns 500. Then the client's machine loses power. What do we know about those bytes?
A. The client kernel copied them into its send buffer; they may never have left the machine
B. They reached the server, because send() returned the full count
C. The server application has processed them
D. The server's TCP acknowledged them

*Answer:* A. The client kernel copied them into its send buffer; they may never have left the machine. send() returns once the bytes are in the local send buffer. Transmission and acknowledgment happen later, inside the kernel. Only an application-level reply proves that the server did the work.

**Quiz:** Which of these is NOT something TCP guarantees?
A. Bytes arrive in the order the sender sent them
B. TCP retransmits lost bytes
C. Each send() call arrives as exactly one recv() call
D. Both directions can carry data at the same time

*Answer:* C. Each send() call arrives as exactly one recv() call. TCP is a byte stream. It keeps order and reliability but not message boundaries. So the receiver may see two sends merged or one send split. Lesson 3 shows how to add framing.

## Lesson 2: The sockets API: socket, bind, listen, accept, connect

Programs reach TCP through **sockets**. A socket is a kernel object. Your program refers to it by a file descriptor, the same small integer handle you met for files in the operating systems prerequisite. You read and write a socket with `recv`/`send` (or plain `read`/`write`). You release it with `close`.

Tiny example: a web server on port 8080 and two browser tabs. The server owns one socket that waits for new connections. It also owns one more socket for each connected tab.

The calls come in a fixed order. On the server side:

1. `socket()` creates a TCP socket.
2. `bind()` attaches the socket to a local address and port, such as 0.0.0.0:8080.
3. `listen()` marks the socket **passive**: it will accept connections instead of making them.
4. `accept()` waits until a connection finishes its handshake. Then it returns a **new** socket for that one connection.

The client side is shorter: `socket()`, then `connect()` to the server's address and port. The kernel picks the client's local port for you. The name for this port is an **ephemeral port**.

**Animation: An echo server and client, step by step**
1. The server creates a socket, binds it to port 8080 on the loopback address, and calls listen(). It can now receive connection requests.
2. The client calls connect(). The kernel picks an ephemeral port and runs the three-way handshake (lesson 4). connect() returns once the handshake completes.
3. accept() hands the server a brand-new socket for this connection. The listening socket stays open for the next client.
4. Data flows over the connected pair: the client sends, the server echoes. Nothing is read from or written to the listening socket.
5. Each side closes its connected socket. The listening socket could keep accepting more clients in a loop.

How does the kernel know which socket an arriving segment belongs to? Four values identify a TCP connection: **local IP, local port, remote IP, remote port**. Together they are the 4-tuple. With the protocol added, people call the set the 5-tuple. Every connection to a server on port 8080 shares the same local half. The remote half makes each connection unique.

So one listening port can serve a huge number of clients at once. The limit is memory and file descriptors, not port numbers. On Linux the kernel picks client ports from `ip_local_port_range`. The kernel's ip-sysctl documentation gives the default range as 32768 to 60999.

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
*Two connections to one port. They share the local address but have different peer ports and different file descriptors. macOS takes ephemeral ports from a higher range than Linux does.*

**Animation: The server's connections on port 8080**
1. One listening socket. It has a local address and port but no remote side yet.
2. accept() returns the first connection: same local port, remote 10.0.0.7 port 51000.
3. A second connection from the same client machine differs only in the remote port. The 4-tuples are distinct, so the kernel can tell them apart.

> **key:** A listening socket never carries data. It works like a factory: each `accept()` produces a connected socket with a unique 4-tuple. If a server forgets to close those connected sockets, it leaks file descriptors. This leak is the most common socket bug in long-running servers.

A loop that calls `accept()` and `recv()` like this blocks one thread per call. The course *epoll and event loops* shows how to serve thousands of connections from a few threads. Everything in this course applies to each socket either way.

**Quiz:** A server listens on port 443. How many simultaneous TCP connections can it have on that one port?
A. At most 65,535, one per port number
B. Exactly one per client IP address
C. At most the listen backlog
D. Many more than 65,535; each is unique by its remote IP and port, so memory and file descriptor limits decide

*Answer:* D. Many more than 65,535; each is unique by its remote IP and port, so memory and file descriptor limits decide. The full 4-tuple identifies each connection. All of the connections share local port 443, and the remote IP and port vary. The backlog limits only connections that wait for accept() (lesson 5).

**Quiz:** What does `accept()` return?
A. The listening socket, now connected to the client
B. A new socket for one connection, while the listening socket keeps listening
C. The client's data
D. A port number for the client to reconnect to

*Answer:* B. A new socket for one connection, while the listening socket keeps listening. accept() creates a new connected socket. The listening socket does not change and can accept again.

## Lesson 3: A byte stream, not messages: partial reads and framing

Here is the single most common TCP bug. A client sends `hello` and then `world` in two calls. The server calls `recv(1024)` once and expects `hello`. What the server gets depends on timing. In the example below, both of the client's writes arrive before the server reads. One read returns them glued together.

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

The opposite happens too. `recv(n)` returns **whatever is available, up to n bytes**. If the peer sent 10,000 bytes, one call might return 1,448 and the next 4,096. Also, `send` on a non-blocking socket may accept only part of your buffer (a **short write**). So Python offers `sendall`, a loop that keeps calling send until the kernel has queued everything. The course *System calls and mmap* covers short counts in general.

So TCP gives you a pipe of bytes. Your protocol must mark where one message ends and the next begins. The name for this job is **framing**.

**Predict:** The peer sends 10,000 bytes with one `sendall`. Your code calls `recv(4096)` once. How many bytes can that call return?

*Answer:* Anything from 1 to 4,096. The call returns what has arrived in the receive buffer so far, capped at 4,096. It never waits to fill the whole buffer. It never returns 10,000, because you asked for at most 4,096. To read a known amount, you must loop until you have it.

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
*Length-prefix framing. recv_exact loops until it has exactly n bytes. It treats empty bytes as the peer closing.*

Real protocols use one of three framing styles:

- **Length prefix**: a fixed-size length field comes before each message, as above. This style is simple and fast to parse.
- **Delimiter**: a marker ends each message. An HTTP/1.1 header block ends with an empty line (CRLF CRLF), per [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112).
- **Both**: HTTP/1.1 finds the end of the headers by the delimiter. Then it reads a body of exactly `Content-Length` bytes.

Whichever style you choose, the receiving code must loop and buffer. Keep leftover bytes from one `recv` for the next message.

> **warn:** When `recv` returns empty bytes (`b''` in Python, 0 in C), the peer has closed its sending side: end of stream. Empty bytes do not mean no data yet. A loop that treats 0 as try again will spin forever at 100 percent CPU.

**Quiz:** This code works on a laptop and fails in production with JSON parse errors on large messages: `msg = sock.recv(65536); obj = json.loads(msg)`. Why?
A. recv may return part of a message, or more than one message, so json.loads sees incomplete or concatenated text
B. The production kernel has a smaller receive buffer, which truncates messages
C. JSON is not allowed over TCP
D. The server must call recv twice for every send

*Answer:* A. recv may return part of a message, or more than one message, so json.loads sees incomplete or concatenated text. On loopback, small messages often arrive whole, which hides the bug. Over a real network, a message spans several segments, and recv returns whatever has arrived. Add framing, and read until a whole message is in the buffer.

**Quiz:** Which framing would let a receiver skip an unwanted 1 MB message without scanning its bytes?
A. A newline delimiter
B. No framing, rely on recv boundaries
C. A length prefix
D. Sending each message on a new TCP connection

*Answer:* C. A length prefix. A length prefix tells the receiver exactly how many bytes to read or discard. A delimiter forces the receiver to inspect every byte to find the end. Recv boundaries carry no meaning at all.

## Lesson 4: The three-way handshake and the price of a round trip

Before any data flows, the two kernels agree on starting sequence numbers and options. The client sends **SYN** (synchronize), the server answers **SYN-ACK**, and the client replies **ACK** (acknowledge). The course *How networks work, seen by an attacker and a defender* walks through the flags and explains why the initial sequence number is random. Here we care about what the handshake costs and what it negotiates. Most connections then run **TLS** (Transport Layer Security, the encryption layer under HTTPS) on top. TLS adds its own handshake.

Tiny example: a client is 40 ms away from a server. So one **round trip time** (RTT: the time for a packet to go there and a reply to come back) is 80 ms. The SYN takes 40 ms to arrive, and the SYN-ACK takes 40 ms to return. So the client can send its first request byte only after 80 ms.

**Animation: One new HTTPS request, round trip by round trip**
1. Round trip 1: the TCP handshake. The SYN carries options: MSS (largest segment the client accepts), window scale, SACK permitted and timestamps.
2. The client's ACK can travel together with the first data. With TLS 1.3, that data is the ClientHello, and the server answers with its handshake messages: round trip 2.
3. Round trip 3: the encrypted HTTP request and the first byte of the response. Three round trips, 240 ms, before any server work is counted.
4. On an already open connection, the next request costs one round trip: 80 ms. Reusing connections removes two thirds of the latency here.

The two ends can agree most SYN options only during the handshake. So the options in the SYN matter for the rest of the connection:

- **MSS** (maximum segment size): the largest payload that the sender of the option is willing to receive in one segment (lesson 7).
- **Window scale** ([RFC 7323](https://www.rfc-editor.org/rfc/rfc7323)): lets the 16-bit window field describe windows larger than 64 KiB (lesson 10).
- **SACK permitted** ([RFC 2018](https://www.rfc-editor.org/rfc/rfc2018)): selective acknowledgments, so a receiver can report exactly which pieces it holds (lesson 8).
- **Timestamps** (RFC 7323): better RTT measurement and protection against old sequence numbers that wrap around.

$$
T_{\text{first byte}} \approx \underbrace{1\,\text{RTT}}_{\text{TCP}} + \underbrace{1\,\text{RTT}}_{\text{TLS 1.3}} + \underbrace{1\,\text{RTT}}_{\text{request}} + T_{\text{server}}
$$
*A simplified model for a new HTTPS connection. It ignores DNS lookup, transmission time and packet loss. The full handshake of TLS 1.2 needs two round trips instead of one.*

**Animation: Time to first byte versus round trip time**
1. With 10 ms of server time, a new TLS 1.3 connection costs 3 RTT + 10 ms; at RTT 80 ms that is 250 ms. A reused connection costs 90 ms.
2. Add TLS 1.2's two-round-trip handshake: 4 RTT + 10 ms, 330 ms at 80 ms RTT. The gap widens linearly with distance, which is why far-away clients feel handshakes most.
3. Raise server time to 100 ms: every curve shifts up equally. Handshake round trips are a fixed tax on top of whatever the server does.

Three ways to need fewer round trips:

1. **Reuse connections.** HTTP/1.1 uses persistent connections by default (RFC 9112). HTTP clients and database drivers keep **connection pools** (sets of open connections ready for reuse). One handshake then serves many requests.
2. **TCP Fast Open** ([RFC 7413](https://www.rfc-editor.org/rfc/rfc7413)) lets a returning client put data in the SYN. The client uses a cookie from an earlier visit, which saves up to one RTT. The RFC warns that data in a SYN can be replayed to the server. So only idempotent requests are safe, and both ends must enable Fast Open.
3. **Merge the handshakes.** QUIC does its transport and TLS handshakes together. The course *TLS and PKI in practice* covers the TLS details.

> **tip:** Measure the handshake cost before you blame the server. `curl -w '%{time_connect} %{time_appconnect} %{time_starttransfer}\n' -o /dev/null -s https://example.com` prints three times in seconds, per the curl manual. The times mark when the TCP connect finished, when the TLS handshake finished, and when the first response byte arrived.

**Quiz:** RTT is 50 ms, and the server needs 10 ms per request. A client opens a new TLS 1.3 connection and sends one request. With the simple model, about when does the first response byte arrive?
A. 60 ms
B. 110 ms
C. 160 ms
D. 210 ms

*Answer:* C. 160 ms. Three round trips (TCP, TLS 1.3, request) take 150 ms. Add 10 ms of server time: 160 ms. A reused connection would take 60 ms.

**Quiz:** A service in Europe calls a service in the same region (RTT 1 ms) and another in Asia (RTT 200 ms). It opens a new TLS connection per call. Where does a connection pool help most, and why?
A. Same region, because it makes more calls
B. Neither, pools only save CPU
C. Same region, because short RTTs make handshakes fail more often
D. Asia, because the two saved round trips are worth 400 ms there and only 2 ms locally

*Answer:* D. Asia, because the two saved round trips are worth 400 ms there and only 2 ms locally. Handshake cost scales with RTT. Two saved round trips are worth 400 ms per call to Asia and 2 ms locally. Pools also save CPU for TLS, but on long paths, latency is the big win.

## Lesson 5: Waiting to be accepted: SYN queue, accept queue and backlog

The kernel completes handshakes on its own. Your program is not involved until it calls `accept()`. So what happens when connections arrive faster than the program accepts them?

Tiny example: a server's accept loop is stuck for two seconds on a slow database call. During those two seconds, 500 clients connect. The kernel answers their SYNs and finishes their handshakes. The finished connections wait in a queue. If that queue fills, new clients start to suffer, even though the server process looks healthy.

Linux keeps two queues for each listening socket:

- The **SYN queue** holds half-open connections. A half-open connection has received a SYN and sent a SYN-ACK, but the final ACK has not come back yet. These connections are in state SYN-RECEIVED. In current Linux source, the SYN queue counts as full at the same limit as the accept queue: min(backlog, somaxconn) (`inet_csk_reqsk_queue_is_full` in include/net/inet_connection_sock.h). `tcp_max_syn_backlog` matters only when SYN cookies are off. listen(2) notes that the kernel ignores it when SYN cookies are on (the Linux default).
- The **accept queue** holds connections with a complete handshake that wait for `accept()`. Its limit is the `backlog` argument of `listen()`.

The listen(2) man page says that the kernel silently caps the backlog at `/proc/sys/net/core/somaxconn`. The default value of somaxconn has been 4096 since Linux 5.4 (128 before). So `listen(fd, 10000)` gets 4096 by default. And `listen(fd, 128)` gets 128, no matter how large somaxconn is.

**Animation: From SYN to accept()**
1. A SYN arrives. The kernel replies with SYN-ACK and records a small request entry in the SYN queue. The application knows nothing yet.
2. The client's ACK completes the handshake. The entry becomes a full socket and moves to the accept queue. The client already considers the connection open and may send data.
3. accept() takes the oldest connection off the accept queue and returns its file descriptor to the program.
4. Overflow: the program stops calling accept() and the accept queue reaches its limit. Linux then drops new SYNs and ignores final ACKs, counting each as a listen overflow.

The overflow behavior surprises people.

A full accept queue makes the kernel **silently drop** new SYNs. The kernel also drops the final ACK of a handshake that it cannot place. You can see this behavior in the Linux source: `tcp_conn_request` in net/ipv4/tcp_input.c and `tcp_check_req` in net/ipv4/tcp_minisocks.c.

No error goes back. The client retransmits its SYN after its initial timeout of 1 second. So the user sees a connection that takes a second or more to open, or times out.

There is a sharper problem. When the kernel drops the final ACK, the **client** already thinks it is connected and may send its request. The server still treats the connection as half-open and resends its SYN-ACK. If you set `tcp_abort_on_overflow` to 1, the kernel sends a reset instead. The kernel documentation warns that this setting can harm clients, because a short burst becomes hard failures.

**Predict:** A server calls `listen(fd, 128)` on a machine where `somaxconn` is 4096. How many completed connections can wait in its accept queue?

*Answer:* About 128. The effective limit is the smaller of the two values. somaxconn is a ceiling, not a default. (Current Linux source treats the queue as full only when its length exceeds the limit. So one extra connection fits.) Many frameworks pass their own backlog value. So check the value that your server passes to listen().

You can see both numbers on a live system. For a listening socket, `ss -lnt` shows the current accept queue length in the **Recv-Q** column. It shows the backlog limit in the **Send-Q** column. The kernel fills these columns from `sk_ack_backlog` and `sk_max_ack_backlog` in net/ipv4/tcp_diag.c. The command `nstat -az TcpExtListenOverflows TcpExtListenDrops` shows how many times the queue overflowed since boot.

If Recv-Q keeps reaching Send-Q, the application does not accept connections fast enough. A bigger backlog only absorbs bursts. If the process is too slow on average, the queue fills anyway.

> **tip:** A flood of forged SYNs fills the SYN queue, not the accept queue. Linux then falls back to **SYN cookies**. SYN cookies encode the connection state in the sequence number of the SYN-ACK. The course *Network attacks and defences* explains how that attack and defense work. The kernel docs stress that SYN cookies are a fallback, not a way to absorb legitimate load.

**Quiz:** During a traffic spike, clients report that a connection to your service sometimes takes slightly more than 1 second to open. It never fails outright. `ss -lnt` shows Recv-Q equal to Send-Q on the listening socket. What is the most likely cause?
A. The network is losing packets
B. The accept queue is full: the kernel drops SYNs, and clients wait 1 second to retransmit them
C. TLS certificates are slow to verify
D. The SYN queue is full because of a SYN flood

*Answer:* B. The accept queue is full: the kernel drops SYNs, and clients wait 1 second to retransmit them. Recv-Q equal to Send-Q on a listener means that the accept queue is at its limit. Clients retry dropped SYNs after the initial RTO (retransmission timeout) of 1 second, which matches the delay. Accept connections faster (more workers, shorter stalls in the accept loop), or raise the backlog for bursts.

**Quiz:** You raise `somaxconn` to 65535 but the accept queue still overflows at 511 connections. Why?
A. The server passes backlog 511 to listen(), and the effective limit is the smaller value
B. somaxconn only applies to IPv6
C. The SYN queue limits the accept queue
D. A reboot is required

*Answer:* A. The server passes backlog 511 to listen(), and the effective limit is the smaller value. The limit is min(backlog, somaxconn). Servers pass their own backlog value. nginx's documentation gives a default listen backlog of 511 on Linux. So raise the application setting too.

## Lesson 6: Closing a connection: FIN, half-close, TIME_WAIT and CLOSE_WAIT

Each direction of a TCP connection closes separately. A **FIN** segment means: I will send no more data. The other side can keep sending until it also sends FIN. When your program calls `shutdown(fd, SHUT_WR)`, it sends FIN but can still read. This is called a **half-close**.

A call to `close()` gives up both directions on that descriptor.

Tiny example: a client uploads a file. Then the client calls `shutdown(SHUT_WR)` to signal that it is done. The server sees `recv` return 0 (end of stream). The server computes a checksum, sends it back, and then closes. The client reads the checksum, although its own side was already closed for writing.

**Animation: A normal close, with the states each side passes through**
1. A closes first: it sends FIN and enters FIN-WAIT-1. The side that closes first is called the active closer.
2. B's kernel acknowledges at once. B is now in CLOSE-WAIT: its program will see end of stream on its next recv, and B may still send data.
3. Half-closed: data still flows from B to A. A is in FIN-WAIT-2, waiting for B's FIN.
4. B's program calls close(), so B sends its own FIN and waits in LAST-ACK.
5. A acknowledges and enters TIME-WAIT. B is done when this ACK arrives. A must linger before it forgets the connection.

Why linger? RFC 9293 gives two reasons for **TIME-WAIT**:

- To make sure that the remote side received the final ACK. If that ACK was lost, B resends its FIN, and A must still be able to answer.
- To keep a new connection that reuses the same 4-tuple from accepting delayed segments of the old connection.

The RFC sets the wait to twice the **maximum segment lifetime** (MSL). It takes MSL to be 2 minutes, so the wait is 4 minutes. Linux uses a fixed 60 seconds (`TCP_TIMEWAIT_LEN` in include/net/tcp.h). Only the side that closes first gets TIME-WAIT. In a simultaneous close, both sides do.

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
*A restarted server cannot bind its port again while an old connection on the port sits in TIME_WAIT. With SO_REUSEADDR, the bind succeeds. Server frameworks set SO_REUSEADDR for you.*

On a busy system, the bigger problem is on the **client** side. Suppose a client opens a fresh connection for every request to one server, and the client closes first. The client then leaves one TIME-WAIT socket per request. Each socket holds its 4-tuple, including an ephemeral port, for 60 seconds.

Linux's default port range is 32768 to 60999, which gives 28,232 ephemeral ports. Toward one destination address and port, that range allows about 28,232 / 60 = **470 new connections per second**, sustained. Above that rate, `connect()` starts failing with "Cannot assign requested address" (EADDRNOTAVAIL).

**Animation: Sustainable new connections per second to one destination**
1. 28,232 ports divided by how long each stays in TIME-WAIT. At Linux's 60 seconds the ceiling is about 470 per second.
2. Widening the range to 1024 to 65535 gives 64,512 ports and about 1,075 per second at 60 s. Better, but connection reuse removes the problem entirely.

Here are the fixes, in order of preference:

1. **Reuse connections** (pools, keep-alive).
2. Spread load over more destination addresses or ports.
3. Widen `ip_local_port_range`. Also reserve your own listening ports with `ip_local_reserved_ports`.

Linux's `tcp_tw_reuse` lets a new outgoing connection take over a TIME-WAIT 4-tuple when that is safe. Its default value (2) enables this reuse only for loopback traffic. The kernel docs say not to change it without expert advice.

Two other states signal real trouble. **CLOSE-WAIT** means that the peer closed and your program has not called `close()` yet. A pile of CLOSE-WAIT sockets is a descriptor leak in your code, and no kernel setting fixes it.

A **reset** (RST) aborts a connection instantly. RFC 9293 says that a host should send RST if it closes while received data is still unread. The RST shows that data was lost. The peer sees it as connection reset by peer.

> **warn:** TIME-WAIT is normal and protects correctness. Thousands of TIME-WAIT sockets on a busy client are expected. Do not force resets with `SO_LINGER` set to zero only to avoid TIME-WAIT. CLOSE-WAIT is the opposite: it never goes away on its own. A CLOSE-WAIT socket waits for your program to call close().

**Quiz:** `ss -tan` on an API server shows 20,000 sockets in CLOSE-WAIT, growing over days. What is wrong?
A. The server closes connections too fast, so TIME-WAIT should be shortened
B. The network is dropping FIN segments
C. Clients close their side but the server's code never calls close() on those sockets
D. somaxconn is too small

*Answer:* C. Clients close their side but the server's code never calls close() on those sockets. CLOSE-WAIT means that the peer's FIN arrived and the local application has not closed the socket. Usually an error path forgets to close, or a pool never releases dead connections. Fix the code, because kernel tuning cannot fix this leak.

**Quiz:** A batch job opens a new connection to one database address and port for every query. It closes each connection first. On Linux defaults, roughly what sustained rate will exhaust the ephemeral ports?
A. About 47 queries per second
B. About 4,700 queries per second
C. There is no limit, because ports are reused at once
D. About 470 queries per second

*Answer:* D. About 470 queries per second. There are 28,232 ports, and each port stays in TIME-WAIT for 60 s. That gives about 470 new connections per second to one destination. A connection pool avoids the limit.

## Lesson 7: Segments, sequence numbers and cumulative ACKs

TCP numbers bytes, not packets. Tiny example: your program writes 4,000 bytes. The kernel cuts them into segments no larger than the **MSS** (maximum segment size). The MSS is the biggest payload that the peer said it accepts. With an MSS of 1,460 bytes, the 4,000 bytes travel as 1,460 + 1,460 + 1,080. If we count from 0 for readability, the segments start at sequence numbers 0, 1,460 and 2,920.

Where does 1,460 come from? An Ethernet link carries at most 1,500 bytes of IP packet. That limit is the link's **MTU** (maximum transmission unit). Subtract 20 bytes of IPv4 header and 20 bytes of TCP header, and you get 1,460. IPv6 has a 40-byte header, so over IPv6 the number is 1,440. TCP options such as timestamps take a few more bytes from each segment.

A link on the path can have a smaller MTU (a VPN tunnel, for example). Then the sender must learn the **path MTU**. Classic Path MTU Discovery (RFC 1191) relies on ICMP "fragmentation needed" messages ("packet too big" in IPv6). Firewalls that drop ICMP create black holes, where full-sized segments vanish. Packetization Layer PMTUD (RFC 4821) sends probes instead. Linux supports it through `tcp_mtu_probing`.

The receiver answers with an **acknowledgment number**: the next byte that it expects. That one number says: I have everything before this byte. So it is called a **cumulative ACK**.

RFC 9293 names the two key positions of the sender. **SND.UNA** is the oldest byte sent but not yet acknowledged. **SND.NXT** is the next byte to send. The receiver tracks **RCV.NXT**, the next byte that it expects.

All bytes between SND.UNA and SND.NXT are **in flight**. The sender must keep a copy of those bytes in its send buffer until the receiver acknowledges them. The reason is that the sender may need to send them again.

**Animation: 4,000 bytes in three segments**
1. Three segments, starting at byte 0, 1,460 and 2,920. The last ends at 4,000. Nothing sent yet: SND.UNA and SND.NXT both point at 0.
2. All three are sent. SND.NXT moves to 4,000. All 4,000 bytes are in flight and must stay in the send buffer.
3. The ACK 1460 arrives: the receiver has bytes 0 to 1,459. SND.UNA advances and the first segment's copy can be freed.
4. A single ACK 4000 acknowledges both remaining segments at once. That is what cumulative means: one number covers everything before it.

Receivers do not acknowledge every segment immediately. A **delayed ACK** waits briefly, in case there is reply data to piggyback on, or another segment to cover with the same ACK. RFC 1122 and RFC 9293 require the delay to be less than 0.5 seconds. In a stream of full-sized segments, they recommend an ACK for at least every second segment. Linux's bounds are 40 ms and 200 ms (`TCP_DELACK_MIN` and `TCP_DELACK_MAX` in include/net/tcp.h). Lesson 14 shows how delayed ACKs can stall small requests.

**Predict:** The sender sends segments that start at 0, 1,460 and 2,920. The network loses the middle one, and the third arrives. What acknowledgment number does the receiver send when the third arrives?

*Answer:* 1460 again. A cumulative ACK can only name the first missing byte, and byte 1,460 is still missing. A repeat of the same ACK is called a **duplicate ACK**. The receiver holds bytes 2,920 to 3,999 in its buffer, but it cannot report them with a plain ACK. SACK fixes that limitation in the next lesson.

**Quiz:** A client sends 3 full segments with MSS 1,460, and the receiver gets all of them. Count from 0, relative to the initial sequence number. What is the ACK number?
A. 1460
B. 2920
C. 4380
D. 4381

*Answer:* C. 4380. 3 x 1,460 = 4,380. The ACK names the next expected byte. That byte is 4,380 when bytes 0 to 4,379 have arrived.

**Quiz:** Why must the sender keep bytes between SND.UNA and SND.NXT in memory?
A. The receiver may ask to read them twice
B. They are not yet acknowledged, so they may have to be retransmitted
C. IP requires a copy for checksums
D. To compute the congestion window

*Answer:* B. They are not yet acknowledged, so they may have to be retransmitted. The sender cannot know that the bytes arrived until a cumulative ACK covers them. This need is one reason why send buffer size matters for fast, long-distance transfers.

## Lesson 8: When a segment is lost: duplicate ACKs, fast retransmit and SACK

A sender learns about loss in two ways. The slow way is a **retransmission timer**. If the receiver does not acknowledge the oldest unacknowledged byte within the **RTO** (retransmission timeout), the sender sends that byte again. Lesson 9 covers how TCP chooses the RTO. The RTO is at least 200 ms on Linux and often more. The fast way uses the duplicate ACKs from the last lesson.

Tiny example: the sender sends five segments, and the network loses the second. Segments 3, 4 and 5 each arrive out of order. Each one triggers an immediate duplicate ACK for the missing byte. After three duplicates, the sender resends segment 2 without waiting for the timer.

**Animation: Fast retransmit after three duplicate ACKs (MSS 1,460)**
1. Segment 1 (bytes 0 to 1,459) arrives and is acknowledged with ACK 1460. Segment 2 is dropped by a router.
2. Segment 3 arrives out of order. RFC 5681 says the receiver should send an immediate duplicate ACK: still 1460.
3. Segments 4 and 5 produce duplicates 2 and 3. Each one also tells the sender that a segment left the network.
4. Third duplicate: the sender retransmits segment 2 at once. The receiver now has bytes 0 to 7,299 and the ACK jumps to 7300.

Why wait for three duplicates and not one? The network can reorder packets, and a reordered segment also produces duplicate ACKs. RFC 5681 uses three as the signal that a segment is really lost. After the fast retransmit, **fast recovery** keeps sending new data at a reduced rate. It does not start over, because the duplicate ACKs prove that packets still get through. Lesson 11 covers the rate cut.

With plain cumulative ACKs, the sender learns about only one hole per round trip. **SACK** (selective acknowledgment, [RFC 2018](https://www.rfc-editor.org/rfc/rfc2018)) adds an option that lists the byte ranges the receiver holds beyond the hole. The option holds up to 4 blocks, or 3 when the timestamps option is also present. Linux enables SACK by default (`tcp_sack`).

**Animation: A receive buffer with two holes, and what SACK reports**
1. Eight segments were sent. Segments 2, 6 and 8 have not arrived. A plain ACK can only say 1460: everything after the first hole is invisible to the sender.
2. With SACK the same ACK carries blocks 2920 to 7300 and 8760 to 10220: segments 3 to 5 and 7 are safe. The sender resends only 2 and 6, and treats 8 as suspect.
3. Both retransmissions arrive. The cumulative ACK jumps to 10220 (end of segment 7). Only segment 8 remains, recovered by the next ACKs or by a probe.

Duplicate ACKs need segments that come **after** the lost one. Suppose that the very last segment of a response is lost. Nothing follows it, so no duplicates come back, and the sender waits for the full RTO. This **tail loss** hurts short request and response exchanges most.

[RFC 8985](https://www.rfc-editor.org/rfc/rfc8985) describes **RACK-TLP**, which Linux uses. RACK-TLP has two parts:

- **RACK** detects loss from the send time of each segment, not by counting duplicates. A segment is lost if a segment sent later has already been acknowledged, after a short reordering window.
- **TLP** (tail loss probe) sends a probe after a probe timeout of about two smoothed RTTs. The probe is new data if any is waiting, otherwise the last segment again. The probe provokes an ACK and turns a long timeout into a fast recovery.

The kernel's `tcp_recovery` documentation says that RACK is now the only loss detection algorithm Linux supports. `tcp_early_retrans` enables TLP by default.

> **key:** Loss that duplicate ACKs or RACK repair costs about one extra round trip. Loss that the retransmission timer repairs costs at least 200 ms on Linux, often much more. Timer recovery also collapses the sending rate (lesson 11). Tail losses and losses on very small windows are the ones that wait for the timer.

**Quiz:** An RPC response fits in 2 segments, and the second segment is lost. Without tail loss probes, how does the sender recover?
A. It waits for the retransmission timeout, since no later segment exists to generate duplicate ACKs
B. Three duplicate ACKs trigger fast retransmit
C. The receiver sends a NACK naming the lost segment
D. IP retransmits it automatically

*Answer:* A. It waits for the retransmission timeout, since no later segment exists to generate duplicate ACKs. Duplicate ACKs need later segments to arrive. With nothing after the lost segment, only the timer fires. TLP exists to probe early in exactly this case.

**Quiz:** Why does fast retransmit wait for three duplicate ACKs instead of one?
A. To save bandwidth on ACKs
B. Because RFC 9293 forbids retransmitting sooner
C. Because packets can be reordered, and one or two duplicates are often just reordering
D. To let the receiver's buffer drain

*Answer:* C. Because packets can be reordered, and one or two duplicates are often just reordering. Reordering also produces duplicate ACKs. A retransmit on the first duplicate would send many unnecessary copies. Time-based RACK handles reordering more directly, with an adaptive window.

## Lesson 9: How long to wait: RTT estimation, RTO and exponential backoff

How long should a sender wait before it decides that a segment is lost? If the wait is too short, the sender resends data that was only slow. That resend wastes bandwidth on a path that is probably congested already. If the wait is too long, every loss stalls the connection.

Tiny example: RTT samples of 100, 120 and 80 ms. A timeout of 150 ms looks safe. Then one sample comes back at 300 ms because a queue filled up. A good timer should adapt to both the average and the **jitter** (how much the RTT changes from sample to sample). [RFC 6298](https://www.rfc-editor.org/rfc/rfc6298) gives the standard recipe for this timer, the **retransmission timeout** (RTO). The recipe builds on Van Jacobson's 1988 work.

$$
\text{RTTVAR} \leftarrow \tfrac{3}{4}\,\text{RTTVAR} + \tfrac{1}{4}\,\lvert \text{SRTT} - R \rvert, \qquad \text{SRTT} \leftarrow \tfrac{7}{8}\,\text{SRTT} + \tfrac{1}{8}\,R
$$
*R is a new RTT sample, SRTT is the smoothed RTT and RTTVAR is the smoothed deviation. TCP updates RTTVAR first, with the old SRTT. The first sample sets SRTT = R and RTTVAR = R/2.*

$$
\text{RTO} = \text{SRTT} + \max(G,\ 4\,\text{RTTVAR})
$$
*G is the clock granularity, which is tiny on modern systems. The deviation term has a weight of 4, so jitter raises the timeout quickly.*

**Animation: Computing RTO from six RTT samples**
1. First sample 100 ms: SRTT = 100, RTTVAR = 50, so RTO = 100 + 4 x 50 = 300 ms. With little history, the timer is generous.
2. 120 ms: RTTVAR = 0.75 x 50 + 0.25 x 20 = 42.5, SRTT = 102.5, RTO = 272.5 ms.
3. 80 ms: deviation shrinks to 37.5, RTO = 249.7 ms. Stable samples tighten the timer.
4. A 300 ms spike: SRTT moves only to 124.7, but RTTVAR jumps to 78.2, so RTO rises to 437.5 ms. The variance term reacts fast; the average reacts slowly.
5. Two normal samples of 100 ms bring RTO back down to 381.0 then 335.1 ms. The timer forgets the spike gradually.

Three more rules from RFC 6298 matter in practice:

- **Initial RTO** is 1 second, before any sample exists. This 1 second start is why a lost SYN costs a full second.
- **Karn's algorithm**: never take an RTT sample from a retransmitted segment. You cannot tell whether the ACK answers the first copy or the second copy. Timestamps remove that ambiguity.
- **Minimum RTO** should be 1 second. Linux deliberately uses a lower floor of 200 ms (`tcp_rto_min_us`, default 200000). It also uses a ceiling of 120 seconds (`tcp_rto_max_ms`). The Linux estimator is `tcp_rtt_estimator()` in net/ipv4/tcp_input.c. It follows the same idea with its own refinements, so its numbers will not match the textbook arithmetic exactly.

When the timer fires again for the same data, the sender doubles the RTO. This rule is **exponential backoff**. If the path is congested, the worst thing every sender could do is to retry at a fixed rate.

How long does TCP keep trying? On Linux, `tcp_retries2` (default 15) sets the limit. The kernel documentation works out the time for a hypothetical connection that starts at the 200 ms minimum. The connection makes 15 retransmissions, and the RTO doubles until it hits the 120 s cap. The result is a timeout of **924.6 seconds**, about 15 and a half minutes, and that is a lower bound. A connection to a host that vanished keeps retrying for at least that long, unless your application stops waiting first.

**Animation: Successive RTOs with exponential backoff (starting at 200 ms)**
1. Each timeout doubles: 0.2, 0.4, 0.8 ... 102.4 seconds for the first ten. The next would be 204.8 s, so it is capped at 120 s.
2. Cumulative time waited after each timeout: already 204.6 s after ten. Six more capped timeouts of 120 s bring the total to 924.6 s, matching the kernel docs.

Connection setup has its own limit. `tcp_syn_retries` (default 6) caps SYN retransmissions. The kernel documentation says that with current defaults, the attempt finally times out after 131 seconds. Recent kernels resend the first few SYNs at a fixed 1 second interval before they start to double the wait (`tcp_syn_linear_timeouts`, default 4).

> **key:** TCP's own timeouts last minutes, because they must work on terrible paths. Set your service's timeouts by what users tolerate. Always set a connect timeout and a request deadline in the application. Never rely on TCP to tell you that a peer is gone.

**Quiz:** SRTT is 100 ms and RTTVAR is 20 ms. A new sample R = 140 ms arrives. What is the new RTO with RFC 6298 arithmetic? Ignore G and the 1 s minimum.
A. 180 ms
B. 205 ms
C. 225 ms
D. 260 ms

*Answer:* B. 205 ms. RTTVAR = 0.75 x 20 + 0.25 x |100 - 140| = 15 + 10 = 25. SRTT = 0.875 x 100 + 0.125 x 140 = 105. RTO = 105 + 4 x 25 = 205 ms.

**Quiz:** Karn's algorithm says: never take RTT samples from retransmitted segments. Why?
A. Retransmitted segments are smaller
B. Retransmissions skip the network queue
C. The receiver does not acknowledge retransmissions
D. An ACK after a retransmission might answer either copy, so the measured time could be far too short or too long

*Answer:* D. An ACK after a retransmission might answer either copy, so the measured time could be far too short or too long. Suppose the original segment was only delayed. The ACK may answer the original, so timing from the retransmission gives a tiny RTT. Timestamps echo the send time and remove the ambiguity.

## Lesson 10: Flow control: the receive window and the bandwidth-delay product

A fast sender can overwhelm a slow reader. Tiny example: a server streams a 1 GB file to a client. The client's program reads 1 MB per second because the program writes to a slow disk. The bytes have to wait somewhere. TCP's answer: they wait in the receiver's buffer. Once that buffer is full, they wait in the sender's buffer, with nothing on the wire in between.

Every segment that the receiver sends carries a **window** field. The field says how many more bytes the receiver has room for, beyond the acknowledgment number. This value is the **receive window** (rwnd). The sender must never have more unacknowledged data in flight than the window allows. This rule is **flow control**.

**Animation: An 8 KB receive buffer and the window it advertises**
1. Empty buffer: the receiver advertises a window of 8 KB.
2. 5 KB arrive but the application has not read yet. The ACK advertises a window of 3 KB.
3. 3 KB more arrive. The buffer is full and the window is 0: a zero window. The sender must stop sending new data.
4. The application reads 4 KB. The receiver sends a window update of 4 KB and the sender resumes. If that update is lost, the sender's periodic zero-window probes discover the open window.

RFC 9293 requires a sender that faces a zero window to keep **probing**. The sender sends a byte now and then to see if the window has reopened. The connection stays open indefinitely, as long as the receiver keeps acknowledging the probes. The RFC's example is a printer that is out of paper. So a reader that stops reading does not kill a connection by itself.

RFC 9293 also requires **silly window syndrome** avoidance. The receiver does not advertise tiny window openings. The sender does not send tiny segments into them. So a slow reader does not turn the stream into a trickle of few-byte packets.

The window also caps throughput on healthy connections. At most one window of data can be in flight per round trip, so:

$$
\text{throughput} \le \frac{\text{window}}{\text{RTT}} \qquad\qquad \text{BDP} = \text{bandwidth} \times \text{RTT}
$$
*The bandwidth-delay product (BDP) is the number of bytes that must be in flight to keep a path full. The window must be at least the BDP to use the whole path.*

Worked example. The window field in the TCP header is 16 bits. Without extensions, the largest window is 65,535 bytes. At an RTT of 100 ms, that window caps a connection at 65,535 x 8 / 0.1 = **5.24 Mbit/s**, even on a 10 Gbit/s link.

A 1 Gbit/s path with 100 ms RTT has a BDP of 10^9 x 0.1 / 8 = **12.5 MB** (about 11.9 MiB). To fill that path, the receiver must advertise a window of at least 12.5 MB. The receiver must also keep a buffer of at least that size.

**Animation: Throughput ceiling set by the window, versus RTT**
1. A 64 KiB window: 524 Mbit/s at 1 ms, but only 5.24 Mbit/s at 100 ms. Window-limited throughput falls as 1/RTT.
2. A 4 MiB window keeps a 1 Gbit/s link full up to about 33 ms RTT, then the window becomes the limit again.
3. A 32 MiB window fills 1 Gbit/s out to about 268 ms. Long, fast paths need large windows, which is what window scaling provides.

**Window scaling** ([RFC 7323](https://www.rfc-editor.org/rfc/rfc7323)) multiplies the window field by $2^S$. The SYN announces the shift count S. The largest allowed S is 14, which gives windows up to 2^30 bytes = 1 GiB. Both sides must send the option in the handshake, or neither side scales. A **middlebox** is a firewall, NAT or load balancer in the path that inspects or rewrites packets. A middlebox that strips the option pins the connection at 64 KiB.

Linux sizes buffers automatically. `tcp_rmem` has three values:

- min
- default: 131,072 bytes, which the kernel docs say gives an initial window of 65,535
- max: between 131,072 bytes and 32 MB, depending on RAM

With `tcp_moderate_rcvbuf` on (the default), the kernel grows each socket's receive buffer toward what the path needs, up to that max.

> **warn:** If you set `SO_RCVBUF` or `SO_SNDBUF` yourself, the kernel turns autotuning off for that socket (per the kernel's ip-sysctl docs). Also, socket(7) notes that the kernel doubles the value you pass, to allow for bookkeeping. A hard-coded 64 KB buffer from an old tuning guide can cap a modern long-distance transfer at a few Mbit/s. Measure before you override the defaults.

**Predict:** A reader stops calling `recv()` for 10 minutes while the sender has more data. Does the connection fail?

*Answer:* Not by itself. The receive window drops to zero, and the sender stops and sends zero-window probes. The receiver keeps acknowledging the probes, so RFC 9293 requires the sender to keep the connection open. The sender's own `send()` calls block (or return EAGAIN) once its send buffer fills. One exception: on Linux, `TCP_USER_TIMEOUT` also counts time spent with data stuck behind a zero window (tcp(7)). So a socket with that option set will close with ETIMEDOUT.

**Quiz:** A backup job copies data between data centers 40 ms apart over a 10 Gbit/s link. What receive window does one connection need to fill the link?
A. About 64 KB
B. About 5 MB
C. About 50 MB
D. About 500 MB

*Answer:* C. About 50 MB. BDP = 10^10 bit/s x 0.04 s / 8 = 5 x 10^7 bytes = 50 MB. That window needs window scaling and a buffer maximum at least that large. Linux's default `tcp_rmem` max (32 MB at most) falls short, so raise it. Also raise the `tcp_wmem` max on the sender (or use several parallel connections).

## Lesson 11: Congestion control: the 1986 collapse, slow start and AIMD

Flow control protects the receiver. Nothing so far protects the **network**. In October 1986 the internet had its first congestion collapse. Van Jacobson's paper *Congestion Avoidance and Control* reports that throughput between LBL (Lawrence Berkeley Laboratory) and UC Berkeley dropped from 32 kbit/s to 40 bit/s. The two sites were 400 yards apart.

Jacobson found that the fault lay in the TCP implementations. The obvious ways to build a window-based protocol do exactly the wrong thing when the network is congested.

His fix rests on **conservation of packets**. A connection that runs steadily should put a new packet into the network only when an old one leaves. That principle produced RTT variance estimation, exponential backoff and slow start (lesson 9 and below), which are still the basis of TCP today. Each sender keeps a **congestion window** (cwnd), its own estimate of how much data the path can hold. The sender treats loss as a sign that it sent too much. The sender may have at most min(cwnd, rwnd) bytes in flight.

The rules are in [RFC 5681](https://www.rfc-editor.org/rfc/rfc5681). Here we count windows in segments, for readability.

1. **Slow start**: begin with a small initial window. Then add one segment for each segment acknowledged. That rule doubles cwnd every round trip, so slow start is not slow: it is exponential. [RFC 6928](https://www.rfc-editor.org/rfc/rfc6928) sets the initial window to min(10 x MSS, max(2 x MSS, 14,600 bytes)). That gives 10 segments for a 1,460-byte MSS. Linux uses 10 (`TCP_INIT_CWND`).
2. **Congestion avoidance**: once cwnd reaches the slow start threshold (**ssthresh**), add about one segment per round trip instead.
3. **On loss detected by duplicate ACKs**: set ssthresh to half the data in flight (at least 2 segments) and continue from there. This cut is the **multiplicative decrease**.
4. **On a retransmission timeout**: set cwnd to 1 segment and slow start again.

The name for additive increase plus multiplicative decrease is **AIMD**.

**Animation: cwnd per round trip under the RFC 5681 rules (segments)**
1. Slow start from 10 segments: 10, 20, 40, 80. Each round trip doubles the window.
2. Loss in round 4 is detected by duplicate ACKs. ssthresh becomes 40 and cwnd continues from 40: the window halves instead of collapsing.
3. Congestion avoidance: one segment more per round trip, 41, 42 ... 45. Repeat this cycle and you get TCP's sawtooth.
4. Same loss, but detected by a timeout instead: cwnd drops to 1 and slow start runs again up to ssthresh 40 (1, 2, 4, 8, 16, 32). Timeouts are far more expensive.

Slow start explains why round trips, not bandwidth, dominate short transfers. Take an initial window of 10 segments of 1,460 bytes, and no loss. The bytes delivered after each round trip add up as follows.

**Animation: Delivering 1 MB with slow start (IW 10, MSS 1,460)**
1. Round 1 sends 10 segments, 14.6 KB. Round 2 sends 20 more: 43.8 KB in total.
2. By round 5 the window is 160 segments and 452.6 KB have been delivered.
3. Round 6 brings the total to 919.8 KB; 1 MB completes in round 7. A 1 MB response needs 7 round trips after the handshake: 700 ms at 100 ms RTT, whatever the link speed.

> **warn:** An idle connection loses its window. Linux's `tcp_slow_start_after_idle` (default on) follows RFC 2861 and shrinks cwnd once the connection has been idle for longer than one RTO. It halves cwnd for each RTO of idle time, down to the initial window (`tcp_cwnd_restart`; BBR manages this itself). So a pooled connection that sat idle may start the next large response in slow start again.
> 
> Bulk-transfer services sometimes disable this behavior. Know that it exists before you blame the network.

**Quiz:** The initial window is 10 segments of 1,460 bytes, and there is no loss. How many round trips of data transfer does a 400 KB response need?
A. 2
B. 3
C. 5
D. 10

*Answer:* C. 5. Cumulative bytes after rounds 1 to 5 are 14.6, 43.8, 102.2, 219 and 452.6 KB. Round 5 is the first round that covers 400 KB.

**Quiz:** Why does TCP react much more harshly to a retransmission timeout than to three duplicate ACKs?
A. Timeouts are always caused by a broken receiver
B. Duplicate ACKs prove that packets still arrive. A timeout means the sender heard nothing, which suggests heavy congestion
C. RFC 9293 requires it for security
D. Timeouts happen only during the handshake

*Answer:* B. Duplicate ACKs prove that packets still arrive. A timeout means the sender heard nothing, which suggests heavy congestion. Each duplicate ACK means that a later segment arrived. So the path still works, and halving is enough. Silence until the timer fires suggests that the path is badly congested, so TCP restarts from 1 segment.

## Lesson 12: Throughput under loss, and how CUBIC grows the window

If a connection loses one packet in every 10,000, how fast can it go? AIMD gives a clean answer. Tiny example: imagine that the window climbs by one segment per round trip from W/2 to W. Then a loss halves the window, over and over. That sawtooth averages three quarters of W. The number of packets sent per cycle fixes how often a loss happens.

[RFC 9438](https://www.rfc-editor.org/rfc/rfc9438) specifies the CUBIC congestion control algorithm. The RFC quotes the general result for an AIMD sender with packet loss rate p. The sender adds $\alpha$ segments per RTT and multiplies the window by $\beta$ on loss:

$$
\overline{W}_{\text{AIMD}(\alpha,\beta)} = \sqrt{\frac{\alpha\,(1+\beta)}{2\,(1-\beta)\,p}} \qquad \overline{W}_{\text{Reno}} = \sqrt{\frac{1.5}{p}} \approx \frac{1.22}{\sqrt{p}}
$$
*Average window in segments. Reno (the classic AIMD rules from lesson 11) is AIMD with alpha = 1 and beta = 0.5. Throughput is roughly the average window times MSS divided by RTT.*

Worked numbers with MSS 1,460 bytes and RTT 100 ms:

- p = 1 in 100: average window 12.2 segments, about **1.43 Mbit/s**.
- p = 1 in 10,000: 122.5 segments, about **14.3 Mbit/s**.
- p = 1 in a million: 1,224.7 segments, about **143 Mbit/s**. RFC 9438's own table lists about 1,200 for Reno at this loss rate.

The formula holds two lessons. First, throughput falls only with the square root of loss, so a small loss rate is tolerable. Second, throughput is inversely proportional to RTT. At the same loss rate, double the distance and you halve the speed.

**Animation: Reno throughput versus packet loss rate**
1. At 100 ms RTT, 1 percent loss caps Reno near 1.4 Mbit/s and 1 in a million allows about 143 Mbit/s. Note both axes are logarithmic.
2. At 10 ms RTT the same loss rates allow ten times more. Short paths forgive loss; long paths do not.
3. At 200 ms, 1 in 10,000 loss gives only about 7 Mbit/s. This is why bulk transfers across oceans struggle with classic Reno.

Reno also recovers slowly on fast long paths. Suppose the window was 1,000 segments when a loss halved it to 500. Regaining 1,000 at one segment per round trip takes 500 round trips. That is **50 seconds** at 100 ms RTT.

**CUBIC** fixes this slow recovery. According to RFC 9438, CUBIC is the default congestion control in the Linux, Windows and Apple stacks. After a loss, CUBIC remembers the window where the loss happened, $W_{max}$. CUBIC cuts the window to $\beta = 0.7$ of that value, a 30 percent cut, which is gentler than Reno's 50. Then CUBIC grows the window along a cubic curve in **time**, not per ACK:

$$
W_{\text{cubic}}(t) = C\,(t-K)^3 + W_{\max}, \qquad K = \sqrt[3]{\frac{W_{\max}\,(1-\beta)}{C}}, \quad C = 0.4,\ \beta = 0.7
$$
*t is the number of seconds since the window cut. K is the time when the curve returns to the old maximum. Windows are in segments.*

**Animation: CUBIC's window after a loss, compared with Reno (RTT 100 ms)**
1. Wmax = 1,000 segments. CUBIC restarts at 700 and climbs fast, then flattens as it nears 1,000 (concave region). K = 9.09 s.
2. Past K it accelerates again (convex region) to probe for more bandwidth, carefully at first. Reno, restarting from 500 and adding one segment per 100 ms, is still far below.
3. With Wmax = 100, K is only 4.22 s. The curve depends on time, not on RTT, which makes CUBIC fairer between short-RTT and long-RTT flows.

RFC 9438 adds a safety net. CUBIC also tracks the window that Reno would have reached (the **Reno-friendly region**) and uses the larger of the two. So on short, low-bandwidth paths, CUBIC never does worse than Reno. CUBIC keeps Reno's fast retransmit and fast recovery unchanged. Only the growth function and the reduction factor differ.

Linux's CUBIC also leaves slow start before any loss, with HyStart. HyStart watches ACK spacing and rising RTT. [RFC 9406](https://www.rfc-editor.org/rfc/rfc9406) standardizes a variant, HyStart++. On Linux, `ss -ti` prints the algorithm per connection, and ss(8) notes that the default is cubic.

> **key:** Loss-based congestion control sets throughput from loss rate and RTT. When a long-distance transfer is slow, check RTT and retransmissions before anything else. At 200 ms RTT, even a 0.01 percent loss rate keeps Reno under 10 Mbit/s, and CUBIC only partly hides that limit.

**Quiz:** Take CUBIC with C = 0.4, beta = 0.7 and Wmax = 100 segments. How long after the reduction does the window return to 100?
A. About 0.75 s
B. About 4.2 s
C. About 7.5 s
D. About 30 s

*Answer:* B. About 4.2 s. K = cube root of (100 x 0.3 / 0.4) = cube root of 75, about 4.22 seconds.

**Quiz:** A Reno flow gets 20 Mbit/s at 50 ms RTT with some loss rate. You move the same flow to a 100 ms path with the same loss rate. Roughly what throughput should you expect?
A. 40 Mbit/s
B. 20 Mbit/s
C. 14 Mbit/s
D. 10 Mbit/s

*Answer:* D. 10 Mbit/s. Throughput is about MSS x 1.22 / (RTT x sqrt(p)). With p fixed, doubling RTT halves throughput: about 10 Mbit/s.

## Lesson 13: Bufferbloat, ECN and BBR: congestion signals beyond loss

Loss-based congestion control backs off only when a router drops a packet. A router drops packets only when its buffer is full. Tiny example: a home router has a 1 MB buffer in front of a 10 Mbit/s uplink. A single upload fills the buffer before any loss occurs. Every packet then waits behind 1 MB of data: 1,000,000 x 8 / 10,000,000 = **0.8 seconds** of extra delay, for everyone who shares the link.

The BBR specification names this problem. On links with deep buffers, loss-based congestion control can cause **bufferbloat**: it fills those buffers again and again and causes high queuing delays.

**Animation: A deep buffer at the bottleneck**
1. Below capacity, packets cross the router without waiting. RTT is just the propagation time of the path.
2. A loss-based sender keeps growing cwnd. The link is already full, so the extra packets pile up in the router's queue. Throughput does not rise; only delay does.
3. Only when the 1 MB buffer overflows does a packet drop and the sender back off. By then every flow through this link sees 0.8 s of queuing delay.

**ECN** (Explicit Congestion Notification, [RFC 3168](https://www.rfc-editor.org/rfc/rfc3168)) gives routers a gentler signal than a drop. Suppose a router supports ECN and sees its queue grow. The router then sets a **CE** (Congestion Experienced) mark in the IP header, and it does not discard the packet. Then:

1. The receiver echoes the mark back with the **ECE** flag in its TCP ACKs.
2. The sender reduces its window as it would for a loss.
3. The sender sets **CWR** (Congestion Window Reduced) to confirm.

Both ends must negotiate ECN in the handshake. ECN helps only if routers on the path mark packets. By default, Linux accepts ECN when the peer asks, but does not request it (`tcp_ecn` = 2). Newer kernels support Accurate ECN ([RFC 9768](https://www.rfc-editor.org/rfc/rfc9768)). Accurate ECN reports how many packets carried the mark, as L4S ([RFC 9330](https://www.rfc-editor.org/rfc/rfc9330)) needs.

**BBR** (Bottleneck Bandwidth and Round-trip propagation time) comes from Google and takes a different approach. BBR does not react to loss. Instead, it builds a model of the path. Per the IETF draft specification, BBR estimates two numbers:

- **BBR.bw**: the bottleneck bandwidth, from the maximum delivery rate measured recently.
- **BBR.min_rtt**: the round trip time with empty queues. This is the minimum RTT seen over the last 10 seconds.

Their product is the path's BDP. BBR **paces** packets (spaces them out in time) at about the estimated bandwidth. BBR keeps roughly one BDP in flight. That amount is enough to fill the link, but not enough to build a queue.

**Animation: Delivery rate and RTT versus data in flight**
1. Below one BDP in flight, more data means more delivery rate and RTT stays at its minimum. The link is not yet full.
2. Past one BDP, delivery rate is flat: the link is full. Every extra byte waits in the queue, so RTT grows. BBR aims for the corner at 1 BDP.
3. A loss-based sender keeps going until the buffer overflows, here at 2 BDP: same throughput, twice the RTT. A deeper buffer (slider) moves that point further right.

A model needs fresh measurements. So BBR cycles through phases that the draft defines:

- **Startup** grows the sending rate fast, with a pacing gain of 2.77 (4 ln 2). 2.77 is the smallest gain that doubles the rate every round trip.
- **Drain** paces below the estimate (gain 0.5). Drain empties the queue that Startup created.
- **ProbeBW** spends most of the time near the estimate. Periodically, it paces at 1.25 times the estimate to discover new bandwidth. Then it paces at 0.9 to drain what that probe queued.
- **ProbeRTT** starts when BBR has seen no lower RTT sample for 10 seconds. ProbeRTT cuts the data in flight to half the BDP for at least 200 ms. The queues drain, so BBR can measure min_rtt again.

BBR is an Experimental IETF draft and still changes. Its current version also reacts when loss exceeds 2 percent.

Mainline Linux ships the original version of BBR as the `bbr` module (net/ipv4/tcp_bbr.c). The gains of this version differ from the current draft. This version also largely ignores loss. So it can take bandwidth away from CUBIC flows when buffers are shallow. Select it per socket with `TCP_CONGESTION` or system-wide.

> **warn:** Changing the congestion control algorithm changes only how your sender behaves. It does not fix a bufferbloated home router. It also does not help traffic in the other direction. Measure RTT under load, not only idle RTT, to find out whether queues are the problem.

**Quiz:** On a path with a deep router buffer, where does a loss-based sender like CUBIC spend most of its time?
A. Near the point where the buffer overflows, with the link full and the queue large
B. Well below one BDP in flight, so it underuses the link
C. Around one BDP, keeping queues empty
D. It alternates between zero and one BDP

*Answer:* A. Near the point where the buffer overflows, with the link full and the queue large. Loss-based control backs off only on a drop. A drop happens when the buffer is full. So the sender keeps the queue near full. That maximizes delay and adds no throughput. BBR targets one BDP instead.

**Quiz:** Why does BBR's ProbeRTT phase exist?
A. To measure the bottleneck bandwidth
B. To negotiate ECN with the receiver
C. To drain queues periodically so BBR can measure the minimum RTT again
D. To recover from a retransmission timeout

*Answer:* C. To drain queues periodically so BBR can measure the minimum RTT again. While data waits in a queue, every RTT sample includes queuing delay. ProbeRTT cuts in-flight data to half a BDP for 200 ms. The queues empty, so BBR.min_rtt stays accurate.

## Lesson 14: Small writes: Nagle, delayed ACKs and TCP_NODELAY

Every segment carries at least 40 bytes of IPv4 and TCP headers. Tiny example: a remote terminal sends each keystroke as the user types it. One byte of payload travels in a 41-byte packet: 98 percent overhead. In 1984, RFC 896 by John Nagle described this small-packet problem and a simple cure.

**Nagle's algorithm** works as follows, as RFC 9293 states it. Suppose unacknowledged data is in flight. Then the sender buffers new small writes until one of two things happens:

- the outstanding data is acknowledged, or
- there is enough data to fill a full-sized segment.

While the sender waits, many keystrokes collect into one segment.

Nagle's algorithm meets the **delayed ACK** from lesson 7, and the two can deadlock briefly. Consider a client that writes a request in two pieces: a 100-byte header, then a 100-byte body. The client then waits for the reply:

1. The header goes out at once, because nothing was in flight.
2. The body is small, and the server has not acknowledged the header yet. So Nagle holds the body.
3. The server has the header but cannot answer without the body. So the server has no reply to piggyback an ACK on. The server delays its ACK.
4. The ACK returns only when the delayed-ACK timer fires. The ACK releases the body.

On Linux, the delayed-ACK timer is at least 40 ms (`TCP_DELACK_MIN`). RFC 1122 allows up to 500 ms. A request that should take one round trip takes 40 ms or more.

**Animation: Write, write, read: the Nagle and delayed ACK stall**
1. Simplified model: RTT 1 ms, server delayed-ACK timer 40 ms. The header leaves at t = 0; the body is held by Nagle; the server waits for the body and delays its ACK.
2. The ACK reaches the client at about 41 ms, the body goes out, and the reply arrives at about 42 ms. 40 ms of the 42 were spent waiting on two timers that each made sense alone.
3. Fix: send header and body in one write (or set TCP_NODELAY). Both go out together, the server replies at once, and the request takes about one RTT.

Ways out, best first:

1. **Write whole messages.** Assemble the request in one buffer, or use `writev`/`sendmsg` with several pieces. The request then leaves in one call. One call also saves system calls.
2. **`TCP_NODELAY`** disables Nagle on a socket. tcp(7) says the kernel then sends segments as soon as possible. RFC 9293 requires that applications be able to disable Nagle. Request and response protocols usually want `TCP_NODELAY`. Go sets it by default; Python and Java do not.
3. **`TCP_CORK`** (Linux only) does the opposite. It holds partial segments until you uncork the socket. Corking is useful to send a header before `sendfile`. tcp(7) notes a 200 ms ceiling on corking.
4. **`TCP_QUICKACK`** asks the receiver to ACK immediately. But tcp(7) warns that the flag is not permanent: the stack can return to delayed-ACK mode.

Why is this bug intermittent? Stacks try to be clever. Linux's delayed-ACK logic is in net/ipv4/tcp_input.c. The comment above that logic explains that a connection wants to ACK as quickly as possible when it starts. So early exchanges may not stall at all. The problem then appears only later, or under some traffic patterns.

A write-write-read loop over loopback may not show the stall at all. Do not trust a quick local test; fix the write pattern.

> **warn:** `TCP_NODELAY` is not free. With Nagle off, a program that makes many tiny writes sends many tiny packets. Each packet carries 40 or more bytes of headers. The right fix is usually to batch writes in the application. Then setting NODELAY only removes the remaining delay on the last partial segment.

**Quiz:** A Redis-like client writes a command header and then its arguments in two `send()` calls. On Linux, the client sees p50 latency around 40 ms, even within one data center. Which change most directly fixes the latency?
A. Increase the socket send buffer
B. Enable TCP Fast Open
C. Lower tcp_retries2
D. Assemble the whole command in one buffer and send it with one call (and set TCP_NODELAY)

*Answer:* D. Assemble the whole command in one buffer and send it with one call (and set TCP_NODELAY). This is the Nagle plus delayed-ACK pattern. The second small write waits for an ACK that the server delays. One write per message removes the wait. NODELAY covers any leftover partial segment.

**Quiz:** Nagle's algorithm holds a small write only under one condition. Which condition?
A. When the receive window is zero
B. When earlier data is still unacknowledged and the new data is less than a full segment
C. When the congestion window is full
D. Always, for 200 ms

*Answer:* B. When earlier data is still unacknowledged and the new data is less than a full segment. If nothing is in flight, even a 1-byte write goes out immediately. Nagle waits only when unacknowledged data exists and there is not yet a full segment to send.

## Lesson 15: When the other side vanishes: errors, keepalives and timeouts

A connection is only state in two kernels. If one machine loses power, the other side learns nothing until it tries to send. Tiny example: a client holds an idle database connection. Overnight, a new machine replaces the database host. In the morning, the client sends a query on the old connection. One of two things happens:

- A reset comes back, because the new host does not know this connection.
- The address no longer answers. Then the kernel retransmits the query with backoff for many minutes.

An idle connection sends nothing, so nothing can detect a failure. First we map failures to the errors your program sees. Then we look at the tools that find dead peers sooner.

**Animation: What happened, and the error you get**
1. connect() and a reset comes back: nothing listens on that port. connect(2) calls this ECONNREFUSED. It is fast and definite.
2. connect() and nothing comes back: a firewall dropped the SYN or the host is down. After the SYN retries, connect fails with ETIMEDOUT, by default after about two minutes on Linux.
3. Established, and a reset arrives: the peer aborted, closed with unread data, or rebooted and forgot the connection. recv or send fails with ECONNRESET, connection reset by peer.
4. Established, data sent, no ACKs ever: the peer vanished. After tcp_retries2 is exhausted (at least 924.6 s on Linux), the socket fails with ETIMEDOUT.
5. Writing to a connection that was shut down gives EPIPE, and send(2) notes the process also gets SIGPIPE unless MSG_NOSIGNAL is set. Servers commonly ignore SIGPIPE so one dead client cannot kill them.

**Keepalive** detects dead peers on idle connections. Set `SO_KEEPALIVE`, and TCP sends an empty probe after the connection has been idle for a while. A live peer must acknowledge the probe. RFC 9293 makes keepalive optional and off by default. RFC 9293 also requires the idle interval to default to no less than two hours.

Linux's defaults follow that rule. After `tcp_keepalive_time` (7,200 s) of idle time, the kernel sends `tcp_keepalive_probes` (9) probes. The probes are `tcp_keepalive_intvl` (75 s) apart. The kernel detects a dead peer after 7,200 + 9 x 75 = **7,875 seconds**, about 2 hours 11 minutes. Per socket, `TCP_KEEPIDLE`, `TCP_KEEPINTVL` and `TCP_KEEPCNT` override all three.

**Animation: Default Linux keepalive on an idle connection to a dead peer**
1. The peer dies at t = 0. With nothing to send, the connection looks healthy for two hours.
2. At 7,200 s the first probe goes out, then one every 75 s. None is acknowledged.
3. After the ninth unanswered probe, at 7,875 s, the kernel kills the connection and the next call returns ETIMEDOUT. Two hours eleven minutes is far too slow for most services.

Keepalive covers only idle connections. When data is outstanding, the retransmission rules apply instead. `tcp_retries2` then allows at least 15 minutes. **`TCP_USER_TIMEOUT`** (tcp(7)) bounds that time. It sets the maximum time in milliseconds before the kernel closes the connection with ETIMEDOUT. The limit covers two cases:

- sent data stays unacknowledged, or
- buffered data waits behind a zero window.

Middleboxes add one more reason for keepalive. NATs (network address translators, which rewrite addresses and ports) and firewalls track connections and expire idle ones.

[RFC 5382](https://www.rfc-editor.org/rfc/rfc5382) requires a NAT's idle timeout for established TCP connections to be at least 2 hours 4 minutes. But an expired mapping fails silently. A keepalive or application heartbeat keeps the mapping fresh. In practice, many NATs and cloud load balancers expire idle connections after a few minutes (an AWS NAT gateway after 350 seconds). So people usually set heartbeat intervals well below that timeout.

> **key:** Put explicit timeouts at every layer: a connect timeout, a per-request deadline, and an idle heartbeat for long-lived connections. TCP's defaults are about 2 minutes for connect, at least 15 minutes for unacknowledged data, and 2 hours 11 minutes for idle keepalive. The goal of these defaults is to never stop trying on a slow network. That goal is the opposite of what an online service needs.

**Quiz:** A client sets TCP_KEEPIDLE 60, TCP_KEEPINTVL 10 and TCP_KEEPCNT 5 on an idle connection. The peer has crashed. After how long does the kernel declare the connection dead?
A. 60 s
B. 70 s
C. 110 s
D. 300 s

*Answer:* C. 110 s. 60 s idle, then 5 probes at 10 s intervals: 60 + 5 x 10 = 110 s. The formula is the same as for the defaults (7,200 + 9 x 75).

**Quiz:** A database server reboots. A client then sends a query on a connection it opened before the reboot. What does the client most likely see?
A. ECONNRESET, because the rebooted server has no state for that connection and answers with a reset
B. ECONNREFUSED
C. The query succeeds on the old connection
D. Nothing until keepalive fires two hours later

*Answer:* A. ECONNRESET, because the rebooted server has no state for that connection and answers with a reset. After a reboot, the server kernel receives a segment for a connection that it does not know. The kernel replies with RST. The client gets connection reset by peer and must reconnect.

## Lesson 16: Lab: diagnosing a slow or stuck connection

You now know every piece that can limit a TCP connection. This lab turns those pieces into a method. Tiny example: a service downloads a 500 MB file from another region every hour. The download takes far longer than the 100 Mbit/s link should allow. Is the network losing packets, is a window too small, or is the program itself slow?

There are four candidate ceilings, and the slowest one wins:

- the **link**
- the **receive window** (rwnd / RTT)
- the **congestion window** (cwnd x MSS / RTT)
- the **application** (it does not supply or consume data fast enough)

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
2. **What is the RTT?** Everything scales with the RTT: handshakes, slow start, window limits, loss tolerance.
3. **Is it losing packets?** Rising `retrans` and a small, sawtoothing cwnd mean congestion or a lossy link (lessons 8, 11 and 12).
4. **Is the window the cap?** Compare throughput with rwnd / RTT. Check `wscale` and any hard-coded buffer sizes (lesson 10).
5. **Is it the application?** A large Recv-Q on the receiving socket means the reader is slow. An empty send queue on the sender means the writer is slow. Small-write stalls appear as round numbers like 40 ms (lesson 14).

> **tip:** Run the course's experiments yourself. The framing, TIME_WAIT and echo server snippets in lessons 2, 3 and 6 work with plain Python on Linux or macOS. Then open the capture in Wireshark. Find the SYN options, a duplicate ACK and a window update. A real trace that shows each mechanism is the fastest way to remember it.

**Quiz:** `ss -ti` on a slow download shows rtt:50/2, mss:1460, cwnd:10, retrans:0/0, and a large wscale. The transfer runs at about 2.3 Mbit/s on a 1 Gbit/s link. Which ceiling binds?
A. The link
B. The receive window
C. The congestion window: 10 x 1,460 x 8 / 0.05 is about 2.3 Mbit/s
D. TLS encryption speed

*Answer:* C. The congestion window: 10 x 1,460 x 8 / 0.05 is about 2.3 Mbit/s. 10 segments x 1,460 bytes per 50 ms is 2.34 Mbit/s, which matches the observed rate. There are no retransmissions, so ask why cwnd stays at 10. One known cause is an application that sends in bursts with idle gaps. Idle gaps longer than an RTO shrink cwnd back toward the initial window of 10 (lesson 11).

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
