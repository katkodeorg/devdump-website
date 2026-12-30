# RPC in practice: deadlines, retries, hedging and idempotency keys

Why a remote call can fail without telling you what happened, and how gRPC deadlines, retry policies, retry budgets, hedging and idempotency keys let services retry without overload or double effects.

Storage, I/O and distributed · Core · 15 lessons · about 195 minutes · https://devdump.katkode.com/courses/rpc-timeouts-retries-idempotency

Why it matters: Most outages in service-to-service systems come from missing deadlines, retry storms and non-idempotent retries.

Prerequisites: [TCP/IP for engineers: sockets, handshakes, flow and congestion control](https://devdump.katkode.com/courses/tcp-ip-networking.md)

## What you will learn

- Explain why a timed-out RPC may or may not have executed, and what that means for retries
- Read a gRPC call on the wire: HTTP/2 headers, length-prefixed messages and status trailers
- Choose a timeout from latency percentiles and propagate one deadline through a call tree
- Decide which status codes and failure points are safe to retry, and configure a gRPC retry policy
- Compute retry amplification across layers and bound it with retry budgets and gRPC throttling
- Weigh hedging delay against tail latency and extra load
- Implement an idempotency key store that handles retries, concurrent duplicates, key reuse and crashes

## Lesson 1: A remote call has three outcomes, not two

Start with one call. Ana's checkout service calls `Charge(account="ana", cents=500)` on a payments service. If `Charge` were a local function, it would either return or throw, and either way the caller would know whether it ran.

Over a network there is a third outcome: **no answer**. The caller waited, nothing came back, and now it has to decide what to do without knowing what happened on the other side.

**Animation: Two failures that look the same to the caller**
1. Case 1: the request is lost on the way. The payments service never saw it, so nothing was charged.
2. Case 2: the request arrives, the service debits the account, and the reply is lost on the way back.
3. The caller sees the same thing in both cases: a timeout. If it retries blindly, case 2 becomes a double charge.

This is not a gRPC quirk. Andrew Birrell and Bruce Nelson's 1984 paper *Implementing Remote Procedure Calls* is the classic description of how RPC works (the paper itself says the idea had been discussed since at least 1976, and it builds on Nelson's thesis): the caller calls a local **stub** (a generated function with the same signature), the stub packs the arguments into a message, a runtime sends it, and a server-side stub unpacks it and calls the real procedure.

Their paper states the guarantee plainly. If the call returns, the procedure in the server was invoked precisely once. Otherwise an exception is reported and the procedure was invoked **either once or not at all, and the caller is not told which**. Every RPC system since inherits that ambiguity, because it comes from the network, not from the software.

Recall from *TCP/IP for engineers: sockets, handshakes, flow and congestion control* that TCP delivers a reliable byte stream between two kernels. A TCP acknowledgment means the other kernel received the bytes. It says nothing about whether the application read them, acted on them, or crashed halfway. So reliable transport does not remove the ambiguity; it only moves it up to the application.

This course is about the three tools that deal with it:

- **Deadlines and timeouts** decide how long to wait before giving up.
- **Retries** (and their aggressive cousin, **hedging**) try again, which only helps if they do not overload the server.
- **Idempotency** makes trying again safe, so case 2 above does not charge twice.

gRPC is the concrete system throughout, because its specs define each of these precisely.

> **key:** A timeout tells you one thing: you stopped waiting. It does not tell you whether the work happened. Every retry decision has to be made under that uncertainty, which is why retries and idempotency are one topic.

**Quiz:** Checkout calls `Charge` and gets no reply before its timeout. What can it conclude?
A. The charge did not happen, so it is safe to call again
B. The charge happened, because the server only drops replies, not requests
C. Either may be true; it cannot tell without asking the server or making the retry safe
D. The payments server crashed and must be restarted

*Answer:* C. Either may be true; it cannot tell without asking the server or making the retry safe. A lost request and a lost reply produce the same symptom at the caller. Only a way to check (a status query) or a retry that is safe to repeat (idempotency) resolves it. A crash is one possible cause among several.

**Quiz:** In Birrell and Nelson's RPC system, a call returns normally. What do they guarantee?
A. The server procedure ran precisely once
B. The server procedure ran at least once, maybe more
C. Nothing; a return is as ambiguous as an exception
D. The server procedure ran and its effects are durable on disk

*Answer:* A. The server procedure ran precisely once. Their guarantee is asymmetric: a normal return means exactly one invocation; an exception means once or not at all. Durability is not part of it: that depends on what the procedure itself does.

## Lesson 2: What one gRPC call puts on the wire

gRPC describes a service in an **IDL** (interface definition language), by default Protocol Buffers. A code generator turns the `.proto` file into a client stub and a server base class, as in Birrell and Nelson's design. Here is the payments service used in the rest of this course.

```
syntax = "proto3";
package pay;
service Payments {
  rpc Charge (ChargeRequest) returns (ChargeReply);
}
message ChargeRequest {
  string account = 1;
  int64 cents = 2;
}
message ChargeReply {
  string charge_id = 1;
}
```
*pay.proto: one method, one request type, one reply type*

On the wire, gRPC runs over **HTTP/2**. HTTP/2 multiplexes many independent **streams** on one TCP connection; each stream has an ID and carries one request and its response as a sequence of frames. The gRPC spec maps **one call to one stream**:

1. The client sends a HEADERS frame: `:method POST`, `:path /pay.Payments/Charge` (service name, then method), `content-type application/grpc+proto`, `te trailers`, an optional `grpc-timeout`, then any custom **metadata** (key-value pairs such as an auth token).
2. DATA frames carry the request message, and the last one has the END_STREAM flag.
3. The server answers with HEADERS (`:status 200`), DATA with the reply message, and finally a second HEADERS frame called **trailers** holding `grpc-status` and an optional `grpc-message`.

The status must be sent in trailers even when it is OK. A call that fails before any reply can use a single **Trailers-Only** HEADERS frame.

**Animation: One unary call, success then an immediate error**
1. The request: headers name the method, then one DATA frame with the 13-byte framed message ends the client's side of the stream.
2. The response: headers with HTTP status 200, the reply message, then trailers carrying the gRPC status. grpc-status 0 means OK.
3. A second call that fails at once gets Trailers-Only: one HEADERS frame with :status 200 and grpc-status 14 (UNAVAILABLE). There is no reply message.

Each message in DATA frames is a **Length-Prefixed-Message**: one byte that says whether the message is compressed, a 4-byte big-endian length, then the message bytes. The prefix matters because HTTP/2 DATA frame boundaries have no relation to message boundaries, the same framing problem the TCP/IP course solved for raw byte streams.

The script below serializes a `ChargeRequest` with the generated class and adds the prefix by hand.

```
import struct
import pay_pb2

msg = pay_pb2.ChargeRequest(account="ana", cents=500)
body = msg.SerializeToString()
frame = struct.pack(">BI", 0, len(body)) + body   # flag, 4-byte length, message
print("protobuf bytes:", body.hex(" "))
print("gRPC frame    :", frame.hex(" "))
print("sizes:", len(body), "message,", len(frame), "framed")
```
*wire.py (grpcio-tools 1.86 generated pay_pb2)*

```
protobuf bytes: 0a 03 61 6e 61 10 f4 03
gRPC frame    : 00 00 00 00 08 0a 03 61 6e 61 10 f4 03
sizes: 8 message, 13 framed
```
*Output*

$$
\text{tag} = (\text{field number} \ll 3) \;|\; \text{wire type} \qquad (1 \ll 3)|2 = 10 = \texttt{0x0a} \qquad (2 \ll 3)|0 = 16 = \texttt{0x10}
$$
*Protobuf encodes each field as a tag, then the value. Wire type 2 is length-delimited (strings); wire type 0 is a varint (integers).*

**Animation: Reading the 13 bytes of one framed ChargeRequest**
1. The whole frame: 5 bytes of gRPC prefix, then 8 bytes of protobuf.
2. Byte 0 is the compressed flag: 0 means not compressed.
3. Bytes 1 to 4 are the length, big-endian: 00 00 00 08, so 8 bytes of message follow.
4. 0a is field 1 with wire type 2; 03 is the string length; 61 6e 61 is "ana" in ASCII.
5. 10 is field 2 as a varint. f4 03 holds 7 bits per byte, low group first: 0x74 + 3 x 128 = 116 + 384 = 500 cents.

The `grpc-timeout` header carries the caller's remaining time as a positive integer of at most 8 digits plus a unit: `H` hours, `M` minutes, `S` seconds, `m` milliseconds, `u` microseconds, `n` nanoseconds. A 250 ms timeout can be written `250m`. The spec says that if the header is omitted, the server should assume an **infinite** timeout; lesson 6 shows why that default is dangerous.

> **warn:** A failed gRPC call still has HTTP status 200. The outcome lives in the `grpc-status` trailer. A proxy, load balancer or dashboard that counts only HTTP status codes will report a fleet returning UNAVAILABLE as 100 percent successful.

**Quiz:** A server handler aborts with UNAVAILABLE before sending any reply message. What reaches the client?
A. An HTTP 503 response with an empty body
B. A Trailers-Only HEADERS frame with :status 200 and grpc-status 14
C. An RST_STREAM frame with error code CANCEL
D. An empty DATA frame followed by a GOAWAY

*Answer:* B. A Trailers-Only HEADERS frame with :status 200 and grpc-status 14. Errors before any message use Trailers-Only: one HEADERS frame with HTTP status 200 and the gRPC status in it. RST_STREAM is for broken framing or cancellation, and GOAWAY stops new calls on the whole connection.

**Quiz:** An uncompressed protobuf message is 300 bytes long. What are the 5 prefix bytes of its gRPC frame?
A. 01 00 00 01 2c
B. 00 2c 01 00 00
C. 00 00 00 01 2c
D. 00 00 00 03 00

*Answer:* C. 00 00 00 01 2c. Flag 0 (not compressed), then 300 as a 4-byte big-endian integer: 300 = 0x12c, written as 00 00 01 2c. Little-endian order or a set compression flag would be wrong.

## Lesson 3: Channels, connections and the four kinds of call

gRPC has four kinds of method. A **unary** call sends one request and gets one reply, like a function call. A **server-streaming** call sends one request and reads a stream of replies. A **client-streaming** call writes a stream of requests and gets one reply. A **bidirectional** call has two independent streams. gRPC guarantees message order within one call, not across calls.

Most of this course uses unary calls, because retries and deadlines are simplest there; lesson 8 shows why streaming calls are harder to retry.

The client does not open a connection per call. It creates a **channel** to a target name such as `dns:///payments.internal:443`. A **resolver** turns the name into addresses, and a **load-balancing policy** picks a connection (a **subchannel**) for each call. The gRPC [load-balancing doc](https://github.com/grpc/grpc/blob/master/doc/load-balancing.md) names `pick_first` as the default policy, with `round_robin` as the common alternative; how balancers choose backends is covered in *DNS, anycast and load balancing*.

A channel moves through five [connectivity states](https://github.com/grpc/grpc/blob/master/doc/connectivity-semantics-and-api.md): IDLE (no connection, because no calls are pending), CONNECTING (resolving, TCP, TLS and HTTP/2 handshakes), READY, TRANSIENT_FAILURE (a connection attempt failed; it will try again after a backoff) and SHUTDOWN. The design doc proposed an idle timeout of 300 seconds, but gRPC Core, Java and Go now default to 30 minutes.

**Animation: A channel's connectivity states**
1. A new channel sits in IDLE. The first call pushes it to CONNECTING; once the handshakes finish it is READY and calls flow.
2. A connection attempt fails (a refused or timed-out TCP handshake): TRANSIENT_FAILURE. After a backoff the channel tries CONNECTING again.
3. No calls for the idle timeout (30 minutes by default in gRPC Core, Java and Go): READY drops back to IDLE and closes the connection.
4. The application closes the channel: SHUTDOWN. New calls fail at once; pending ones may finish.

What happens to a call made while the channel is in TRANSIENT_FAILURE? By default it fails immediately, with UNAVAILABLE. With **wait-for-ready** set on the call or in the service config, gRPC's [wait-for-ready guide](https://grpc.io/docs/guides/wait-for-ready/) says it is queued until the channel becomes READY, and the deadline still applies. Fail-fast suits interactive requests; wait-for-ready suits batch jobs that would rather wait than fail.

Reconnecting uses its own backoff, defined in gRPC's connection backoff doc: INITIAL_BACKOFF 1 s, MULTIPLIER 1.6, JITTER 0.2 (each wait is randomized by up to 20 percent either way), MAX_BACKOFF 120 s, and MIN_CONNECT_TIMEOUT 20 s, the least time any single connection attempt is given. The backoff resets when the server's HTTP/2 SETTINGS frame arrives, the point where the connection is known to be accepted.

The doc requires that alternate implementations make backoffs started at the same time disperse. That is what the jitter is for: when a server restarts, thousands of clients lose their connection in the same instant, and without jitter they would all reconnect in the same instant too.

**Animation: gRPC connection backoff before each reconnect (nominal, no jitter)**
1. Wait before attempt n: 1 s, then x1.6 each time: 1.6, 2.56, 4.10, 6.55 ... The cap of 120 s is first reached at the 12th wait. Real waits vary by up to 20 percent.
2. Cumulative time since the first failure: after 10 failed attempts a client has spent about 3 minutes waiting, so a long outage costs each client only a handful of attempts.

Two more connection-level signals matter for failures:

- **Keepalive.** gRPC can send HTTP/2 PING frames to detect a dead connection, like the TCP keepalive in the TCP/IP course but at the HTTP/2 layer. In gRPC Core the [keepalive guide](https://github.com/grpc/grpc/blob/master/doc/keepalive.md) lists client pings as disabled by default, server pings every 2 hours, and 20 s to wait for the acknowledgment. A client that pings more often than the server allows gets a GOAWAY with `too_many_pings`.
- **GOAWAY.** A server that is shutting down sends a GOAWAY frame with the ID of the last stream it accepted. Calls on later streams were never processed, so the client treats them as UNAVAILABLE and may retry them elsewhere. If a connection simply breaks, open calls end with UNAVAILABLE at the client and CANCELLED at the server.

**Quiz:** A batch job's calls fail instantly with UNAVAILABLE while its backends restart. Which setting makes them queue until the connection is back or the deadline passes?
A. wait-for-ready
B. A larger MAX_BACKOFF
C. A shorter keepalive time
D. The round_robin load-balancing policy

*Answer:* A. wait-for-ready. Without wait-for-ready, a call made during TRANSIENT_FAILURE fails at once. Wait-for-ready queues it until READY, bounded by the deadline. Backoff, keepalive and balancing change how the channel reconnects, not what happens to the call.

**Quiz:** Why does gRPC's connection backoff randomize each wait by up to 20 percent?
A. To make connection attempts faster on average
B. To spread out clients that lost their connections at the same moment
C. To hide the server's address from attackers
D. Because TCP requires randomized SYN timing

*Answer:* B. To spread out clients that lost their connections at the same moment. The connection backoff doc requires that backoffs started at the same time disperse. Jitter turns a synchronized reconnect wave after a restart into a spread-out trickle.

## Lesson 4: Status codes: what failed and who said so

Every gRPC call ends with a status: an integer code from 0 to 16 and a message. Retry logic is driven entirely by that code, so it pays to know what each one means and, just as important, **who could have produced it**: your gRPC library, a proxy, or the server application.

The status codes doc lists which codes the libraries generate themselves. Seven are **never** generated by the library: INVALID_ARGUMENT, NOT_FOUND, ALREADY_EXISTS, FAILED_PRECONDITION, ABORTED, OUT_OF_RANGE and DATA_LOSS. If you see one of those, application code sent it.

The codes the library does generate are the ambiguous ones:

- **DEADLINE_EXCEEDED** (4): generated at client or server when the deadline expires. The doc warns that for operations that change state it may be returned **even if the operation completed successfully**, for example when the reply was delayed past the deadline.
- **UNAVAILABLE** (14): server shutting down, some data sent before the connection broke, or the keepalive watchdog fired. The doc calls it most likely transient and retryable with backoff, and adds that it is not always safe to retry non-idempotent operations.
- **CANCELLED** (1): the caller cancelled. **UNKNOWN** (2): among other cases, the server application threw an exception instead of returning a status.
- **RESOURCE_EXHAUSTED** (8): flow-control limits, or a message larger than the configured limit. **INTERNAL** (13): parse errors and broken invariants.

For the application-chosen codes, the doc gives a rule for three that look alike:

1. **UNAVAILABLE** if the client can retry just the failing call.
2. **ABORTED** if the client should retry at a higher level, for example when a test-and-set fails and it must restart a whole read-modify-write sequence.
3. **FAILED_PRECONDITION** if the client should not retry until the system state is explicitly fixed, such as `rmdir` on a non-empty directory.

Google's API design guide AIP-194 turns this into retry guidance: clients should automatically retry only requests that repeated runs would not change unintentionally, that are not transactional, and that are unary, and for those, retry **only UNAVAILABLE**.

**Animation: What a client should do with each status code (AIP-194 guidance)**
1. A call failed. The code, not the error message, decides what happens next.
2. UNAVAILABLE: usually a network hiccup or a restarting server. Retry the same call, with backoff, if repeating it is safe.
3. ABORTED: a concurrency conflict. Retry the whole transaction from the start, not this one call.
4. DEADLINE_EXCEEDED and CANCELLED: a deadline ran out or a caller gave up, here or further down the call tree. AIP-194 says these must be honored, so never retry them automatically.
5. INVALID_ARGUMENT, NOT_FOUND, PERMISSION_DENIED, FAILED_PRECONDITION and similar: the request or state is wrong. The same request fails the same way again.
6. RESOURCE_EXHAUSTED may mean quota, which can take hours, and the retries may be billed; INTERNAL, UNKNOWN and DATA_LOSS should surface to the application.

The transport adds one more useful mapping. When an HTTP/2 stream is reset with the error code REFUSED_STREAM, the gRPC spec maps it to UNAVAILABLE and notes that it **indicates that no processing occurred** and the request can be retried, possibly elsewhere. That is the rare case where the transport proves the server did nothing, and lesson 8 shows gRPC retrying it automatically.

> **warn:** Servers choose codes for their clients' retry logic. Returning UNAVAILABLE for a validation bug makes every client retry a request that can never succeed; returning INTERNAL for an overloaded dependency hides a retryable condition. Pick the code by what the caller should do next.

**Quiz:** A client-specified compare-and-set fails because another writer changed the row in between. Which status should the server return?
A. ABORTED
B. UNAVAILABLE
C. FAILED_PRECONDITION
D. INVALID_ARGUMENT

*Answer:* A. ABORTED. The status codes doc gives exactly this example for ABORTED: the client should restart its read-modify-write sequence at a higher level. Retrying only the failed call with the same stale expected value would fail again.

**Quiz:** Your client logs ALREADY_EXISTS from a gRPC call. Where did that code come from?
A. The client library, after a duplicate retry
B. The server application
C. An HTTP/2 RST_STREAM frame
D. The load-balancing policy

*Answer:* B. The server application. ALREADY_EXISTS is one of the seven codes the gRPC libraries never generate, so the server's application code returned it.

## Lesson 5: Choosing a timeout from the latency distribution

A dependency usually answers in about 11 ms. Should its timeout be 25 ms or 10 s? Both are wrong, in opposite directions.

Too short, and healthy-but-slow requests are declared failed. AWS's Builders' Library article on timeouts lists the two risks: more traffic and latency because too many requests are retried, and a small latency increase in the backend turning into a complete outage because **all** requests start being retried. Too long, and the caller holds memory, threads, connections and ports for requests that are not coming back.

AWS's method for calls within a region: choose an acceptable rate of **false timeouts** (timeouts on requests that would have succeeded), such as 0.1 percent, then set the timeout at the matching percentile of the downstream latency, here p99.9 (the 99.9th percentile: 999 of every 1,000 requests are faster).

The article adds three pitfalls. Over the internet, add a reasonable worst-case network latency. When p99.9 is close to p50, add padding so that a small shift does not time out everything. And check what the timer covers: in one Amazon system a 20 ms timeout also covered setting up a new TLS connection, so requests timed out right after every deployment until connections were opened at startup, before taking traffic.

**Animation: False timeouts for each timeout value (simplified latency model)**
1. Simplified model: 8 ms plus an exponential delay with mean 4 ms, and 2 percent of requests also pause 100 to 400 ms. 200,000 simulated requests: p50 10.8 ms, p99 260 ms, p99.9 398 ms.
2. Between 50 and 100 ms almost nothing changes: there are no requests in that gap, only fast ones and paused ones. Percentiles, not the mean (17 ms), tell you this.
3. A 400 ms timeout, near p99.9, gives about 0.1 percent false timeouts, the AWS target. The price is that a truly dead dependency holds each caller for 400 ms.

Now the cost of a timeout that is too long. The Google SRE book's chapter on cascading failures has a worked example. A frontend has 10 servers with 100 worker threads each: 1,000 threads. It serves 1,000 requests per second that take 100 ms, so normally 100 threads are busy (Little's law: concurrency = arrival rate x time in system).

Then 5 percent of requests start to **never complete**, because some data became unavailable. With a 100-second deadline, those 50 requests per second each hold a thread for 100 s: 5,000 threads' worth of work, plus 95 for the healthy ones. The frontend can serve only 1,000 / 5,095 = 19.6 percent of requests: an 80.4 percent error rate caused by a 5 percent problem.

$$
\text{servable fraction} = \min\!\left(1,\; \frac{1000}{1000\,s\,D + 1000\,(1-s)\times 0.1}\right)
$$
*1,000 threads, 1,000 requests per second, healthy requests take 0.1 s, a fraction s hang until the deadline D seconds. With s = 0.05 and D = 100: 1000 / 5095 = 0.196.*

**Animation: How the deadline turns a few hung requests into an outage**
1. With 5 percent of requests hanging, the frontend keeps up until the deadline passes about 18 s (where 50 x D + 95 = 1000), then collapses. At the SRE book's 100 s it serves 19.6 percent.
2. With 20 percent hanging, the knee moves to about 4.6 s. A deadline a few times the normal latency would have kept everything servable.
3. With 1 percent hanging, even a 90 s deadline is survivable here. The danger grows with both the hung fraction and the deadline.

The SRE book draws two conclusions. Deadlines several orders of magnitude longer than the mean request latency are usually bad. And when a backend is known to be unavailable, return an error immediately (fail fast) instead of holding resources until it comes back.

A timeout also has a scope. A typical HTTP client has separate connect, read, write and pool timeouts, each covering only its own phase (*Calling LLM APIs at scale: concurrency, rate limits, retries, caching* shows them). AWS warns that hand-built timeouts often miss part of the call, such as DNS or the TLS handshake, and that Linux's `SO_RCVTIMEO` is not an end-to-end socket timeout; it prefers the timeouts built into well-tested clients. gRPC's answer is a single deadline covering the whole call, the next lesson.

> **key:** Set timeouts from the dependency's latency percentiles and an explicit false-timeout budget, not from a round number. A timeout that is far longer than the dependency ever legitimately needs is not safe; it converts hung requests into exhausted threads.

**Quiz:** A dependency's p50 is 11 ms and its p99.9 is 398 ms. You accept 0.1 percent false timeouts on calls inside one region. Which timeout follows the AWS method?
A. 15 ms, just above the median
B. 10 s, to be safe
C. 30 ms, roughly 3 times the median
D. About 400 ms

*Answer:* D. About 400 ms. A 0.1 percent false-timeout budget points at p99.9, so about 400 ms. The median-based choices would time out at least the 2 percent of slow-but-successful requests (about 19 percent at 15 ms in this model) and trigger retries for all of them.

**Quiz:** In the SRE example, why does a 100 s deadline turn 5 percent of hung requests into an 80 percent error rate?
A. The hung requests are retried 16 times each
B. Each hung request holds a worker thread for 100 s, so they need 5,000 threads out of 1,000
C. The deadline is sent to the backend as an absolute time and clocks disagree
D. Long deadlines disable TCP keepalive

*Answer:* B. Each hung request holds a worker thread for 100 s, so they need 5,000 threads out of 1,000. Little's law: 50 hung requests per second x 100 s = 5,000 threads busy. The frontend only has 1,000, so healthy requests cannot get a thread. No retries are needed for this collapse.

## Lesson 6: Deadlines: one time budget for the whole call tree

gRPC's deadlines guide separates two ideas. A **timeout** is a duration (wait at most 2 s). A **deadline** is a point in time (give up at 13:00:02). A timeout becomes a deadline by adding it to the current time when the call starts.

The guide's first warning: **by default gRPC sets no deadline**, so a client can wait effectively forever. A service owner can set a default per method in the service config's `timeout` field; the config proto says the call uses the minimum of that value and the one the application sets, and if neither is set, the call has no deadline.

In a real system the server that receives a call often calls other servers to answer it. **Deadline propagation** means every call in that tree shares the original absolute deadline. The SRE book's example: server A picks a 30 s deadline and works for 7 s before calling B, so B gets 23 s. B works 4 s and calls C, which gets 19 s.

Clocks on different machines disagree, so gRPC does not send the absolute time. It converts the deadline into a timeout with the time already spent subtracted, and sends that in `grpc-timeout`. The receiver turns it back into a local deadline. Clock skew between machines never enters the calculation.

**Animation: Propagated versus hard-coded deadlines (SRE book examples)**
1. A sets a 30 s deadline and works for 7 s.
2. A calls B with 30 minus 7 = 23 s left. B works 4 s, then calls C with 19 s left. Every hop ends at the same instant, t = 30.
3. Second example, no propagation. A gives B 10 s. B starts after 8 s and calls C with a hard-coded 20 s. C takes 5 s to pull it off its queue.
4. A gave up at t = 10, but C thinks it has 15 s to spare and keeps working on an answer nobody will read, for up to 15 s more. With propagation C would have received 2 s and dropped the request on arrival at t = 13.

Language support differs. The deadlines guide says propagation is on by default in Java and Go and must be enabled explicitly in C++. In Go that default holds only if the handler passes its incoming context to the outgoing call; a call made from `context.Background()` silently drops the deadline and cancellation. In Python, as in the script below, the handler reads `context.time_remaining()` and passes it as the timeout of its outgoing call. The script runs three servers in one process: the client calls B with 0.8 s, B works 0.3 s and calls C, and C needs 0.6 s. It runs once with B using a hard-coded 2 s timeout and once with B propagating the deadline.

```
import time, grpc
from concurrent import futures

def log(*a): print(f"{time.monotonic() - T0:4.2f}s", *a)

def serve(name, handler):
    s = grpc.server(futures.ThreadPoolExecutor(4))
    s.add_generic_rpc_handlers([grpc.method_handlers_generic_handler(
        name, {"Call": grpc.unary_unary_rpc_method_handler(handler)})])
    port = s.add_insecure_port("127.0.0.1:0"); s.start(); SERVERS.append(s)
    return grpc.insecure_channel(f"127.0.0.1:{port}").unary_unary(f"/{name}/Call")

def c_handler(req, ctx):                 # C needs 0.6 s of work
    left = ctx.time_remaining()
    log(f"C: start, {left:.2f}s left")
    if left < 0.6:
        log("C: cannot finish in time, refusing")
        ctx.abort(grpc.StatusCode.DEADLINE_EXCEEDED, "not enough time")
    time.sleep(0.6); log("C: finished work"); return b"c"

def b_handler(req, ctx):                 # B works 0.3 s, then calls C
    log(f"B: start, {ctx.time_remaining():.2f}s left")
    time.sleep(0.3)
    timeout = ctx.time_remaining() if PROPAGATE else 2.0
    try:
        return call_c(b"", timeout=timeout)
    except grpc.RpcError as e:           # pass C's status upward
        ctx.abort(e.code(), "from C: " + e.details())

SERVERS = []
call_c = serve("demo.C", c_handler)
call_b = serve("demo.B", b_handler)
for PROPAGATE in (False, True):
    print("--- B propagates the deadline:", PROPAGATE)
    T0 = time.monotonic()
    try:
        call_b(b"", timeout=0.8); log("client: OK")
    except grpc.RpcError as e:
        log("client:", e.code().name)
    time.sleep(0.8)
```
*propagate.py, run with grpcio 1.86 on macOS*

```
--- B propagates the deadline: False
0.00s B: start, 0.80s left
0.33s C: start, 1.99s left
0.81s client: DEADLINE_EXCEEDED
0.93s C: finished work
--- B propagates the deadline: True
0.00s B: start, 0.80s left
0.31s C: start, 0.49s left
0.31s C: cannot finish in time, refusing
0.31s client: DEADLINE_EXCEEDED
```
*Output (one run; timings vary by a few milliseconds)*

Without propagation, C started at 0.33 s believing it had 1.99 s left. The client gave up at 0.81 s, and C finished its 0.6 s of work at 0.93 s for nobody. With propagation, C saw 0.49 s left, knew it needed 0.6 s, and refused at once; the client got its answer at 0.31 s instead of 0.81 s, and no work was wasted.

One detail came from a first version of this script that had no `try` in B. C's DEADLINE_EXCEEDED escaped B's handler as a Python exception, and the client received **UNKNOWN**, the code the status codes doc lists for a server application that throws instead of returning a status. Translate downstream errors on purpose.

The SRE book adds practical rules:

- Check the remaining time **before each stage** of a multi-stage request (parse, call backend, process), and stop if there is not enough left.
- Reduce the outgoing deadline a little, a few hundred milliseconds in its example, to leave time for network transit and post-processing.
- Consider an upper bound on outgoing deadlines to noncritical backends, but know your traffic so that large requests do not always fail.
- Exceptions exist: a long catch-up job that checkpoints should check the deadline after writing the checkpoint.

> **warn:** Retries share the deadline. gRPC's retry design says the call's deadline applies across all attempts, and Envoy's router docs say its route timeout includes retries: with a 3 s timeout and a first attempt that took 2.7 s, the retry has 0.3 s. A retry never extends the caller's budget.

**Quiz:** The edge sets an 800 ms deadline and spends 120 ms. It calls B, which spends 300 ms and then calls C. With propagation and negligible network time, how much time does C have?
A. 800 ms
B. 680 ms
C. 500 ms
D. 380 ms

*Answer:* D. 380 ms. 800 minus 120 minus 300 = 380 ms. 680 ms ignores B's own work; 800 ms is what a hard-coded copy of the original timeout would give, which is exactly the bug propagation prevents.

**Quiz:** Why does gRPC send the remaining time as a duration (`grpc-timeout`) instead of the absolute deadline?
A. Durations compress better in HTTP/2 header compression
B. Server clocks may not agree with the client's, and a duration avoids clock skew
C. HTTP/2 forbids timestamps in headers
D. Absolute deadlines cannot express milliseconds

*Answer:* B. Server clocks may not agree with the client's, and a duration avoids clock skew. The deadlines guide gives clock skew as the reason: each hop converts the deadline to a remaining duration, and the receiver converts it back using its own clock.

## Lesson 7: When the caller gives up: cancellation and wasted work

When a deadline passes, two things happen. The client fails the call with DEADLINE_EXCEEDED. The server, according to the deadlines guide, automatically **cancels** the call. But the guide is careful: the server application is responsible for stopping any work it started. gRPC's cancellation guide explains why: the library has no general way to interrupt a running handler, so a long handler must periodically check whether its call was cancelled.

The script below gives a handler five steps of 0.1 s work and a client deadline of 0.25 s, once with a handler that never checks and once with one that calls `context.is_active()` after each step.

```
import time, grpc
from concurrent import futures

def log(*a): print(f"{time.monotonic() - T0:4.2f}s", *a)

def slow(request, context):            # five steps of 0.1 s of work
    log("server: got call, time left", round(context.time_remaining(), 2))
    for step in range(5):
        time.sleep(0.1)
        if CHECK and not context.is_active():
            log("server: caller gone, stopping after step", step)
            return b""
        log("server: finished step", step)
    return b"done"

server = grpc.server(futures.ThreadPoolExecutor(2))
server.add_generic_rpc_handlers([grpc.method_handlers_generic_handler(
    "demo.Slow", {"Work": grpc.unary_unary_rpc_method_handler(slow)})])
port = server.add_insecure_port("127.0.0.1:0"); server.start()
call = grpc.insecure_channel(f"127.0.0.1:{port}").unary_unary("/demo.Slow/Work")

for CHECK in (False, True):
    print("--- server checks is_active():", CHECK)
    T0 = time.monotonic()
    try:
        call(b"x", timeout=0.25)
    except grpc.RpcError as e:
        log("client:", e.code().name)
    time.sleep(0.5)
```
*deadline.py, grpcio 1.86*

```
--- server checks is_active(): False
0.00s server: got call, time left 0.25
0.11s server: finished step 0
0.21s server: finished step 1
0.26s client: DEADLINE_EXCEEDED
0.31s server: finished step 2
0.42s server: finished step 3
0.53s server: finished step 4
--- server checks is_active(): True
0.00s server: got call, time left 0.25
0.10s server: finished step 0
0.21s server: finished step 1
0.26s client: DEADLINE_EXCEEDED
0.32s server: caller gone, stopping after step 2
```
*Output (one run)*

**Animation: Measured: the server's work after the client gave up**
1. The client waits 0.25 s, then fails with DEADLINE_EXCEEDED (logged at 0.26 s).
2. A handler that never checks keeps going: steps 2 to 4 finish at 0.31, 0.42 and 0.53 s, three of its five steps done for a caller that had already left.
3. A handler that checks is_active() after each step notices at its next check, 0.32 s, and returns. Checks bound the waste to one step.

Cancellation should travel down the tree too. If B is cancelled while waiting on C, C's work is now useless. The cancellation guide notes that Java, Go and C++ automatically cancel a handler's outgoing calls; in other languages the handler is responsible. The SRE book makes the same point for hedged requests (lesson 12): once one copy answers, the others are cancelled, and those cancellations must reach everything the copies fanned out to.

Two warnings from gRPC's core concepts page. First, **changes made before a cancellation are not rolled back**. Cancelling is not undo: if the handler debited an account in step 1, the debit stays. Second, client and server decide success independently, so a server can finish and log OK while the client recorded DEADLINE_EXCEEDED.

The same idea applies before a request even starts. The SRE book points out that a server that pulls a request off its queue after the client's deadline has passed is doing work for which no credit will be granted. Servers should drop such requests, and the book mentions LIFO queueing or CoDel as ways to favor requests that can still be answered in time. Deliberate load shedding is the subject of *Rate limiting, backpressure and load shedding*.

**Predict:** In a variant of the script, step 0 of the handler debits 500 cents from an account. The client's deadline passes during step 2, the handler sees `is_active()` return false and returns. What is the account balance?

*Answer:* **500 cents lower.** The debit in step 0 happened before cancellation, and gRPC does not roll back changes made before a cancellation. The client saw DEADLINE_EXCEEDED, which the status codes doc says can occur even when a state-changing operation completed. This is exactly the ambiguity from lesson 1, and why a retry of this call needs idempotency (lessons 13 and 14).

**Quiz:** A Python handler runs a 10 s loop that never looks at its context. The client sets a 1 s deadline. What happens to the loop after 1 s?
A. gRPC raises an exception inside the handler and stops it
B. The server process is killed by the keepalive watchdog
C. The loop pauses until the client retries
D. It keeps running to the end, and its result is discarded

*Answer:* D. It keeps running to the end, and its result is discarded. The cancellation guide says the library cannot generally interrupt the handler. The call is cancelled from gRPC's point of view, but the loop runs on unless it checks is_active() or time_remaining().

## Lesson 8: Which failures are safe to retry

Three failed calls to `Charge`:

1. The TCP connection was refused, so no request bytes were sent.
2. The server debited the account, then a later step failed and it returned UNAVAILABLE.
3. The request was processed and the reply was lost; the client saw DEADLINE_EXCEEDED.

Only the first is certainly safe to retry. The second returned the code that usually means retry, yet retrying it charges twice. Safety depends on **where** the call failed, not just on the status code.

gRPC's retry design (gRFC A6) lists four places a call can fail:

1. At the client's load-balancing step, before a connection is picked.
2. After a connection is picked but before the call leaves the client.
3. At the server's gRPC library, before the server application has seen it. The client knows this happened when the stream is reset with REFUSED_STREAM, or when a GOAWAY's last accepted stream ID is lower than the call's stream ID.
4. In the server application, which saw the call and failed.

For places 2 and 3 the client library retries **transparently, regardless of any retry policy**, because the application never saw the request: without limit until the deadline for place 2, and once for place 3, since that one adds load on the wire. These transparent retries do not count against `maxAttempts` or retry throttling. Only place 4 is governed by the configurable retry policy.

**Animation: Where a gRPC call can fail, and who may retry it**
1. The path of one call: the client application, the client library's load-balancing pick, the wire, the server's gRPC library, the server application.
2. Place 1, the pick fails: a DROP result fails the call at once; a TRANSIENT_FAILURE result is handled by the configured retry policy.
3. Place 2, the call never leaves the client: always safe, so gRPC retries transparently until the deadline.
4. Place 3, the server library refuses it (REFUSED_STREAM, or GOAWAY below its stream ID): the application never saw it, so gRPC retries once transparently.
5. Place 4, the application saw the call and failed: maybe after side effects. Only the retry policy, written by someone who knows the method, may retry it.

A retry also has to be **possible**. A6 says a call becomes **committed**, and is never retried again, once the client receives the server's response headers (initial metadata may already have changed the client application's state) or once the client's outgoing messages no longer fit in the library's retry buffer. For a client-streaming or bidirectional call, the whole outgoing stream must stay buffered to be replayed, which is why long streams are effectively not retryable.

Then the deeper question: is repeating the operation harmless? RFC 9110 (HTTP semantics) calls a method **idempotent** if the intended effect of several identical requests is the same as the effect of one. GET, HEAD, OPTIONS, TRACE, PUT and DELETE are idempotent; POST is not. The RFC says a client SHOULD NOT automatically retry a non-idempotent request unless it knows the request is actually idempotent or that the original was never applied, and that **a proxy MUST NOT automatically retry non-idempotent requests**.

gRPC calls are all HTTP POSTs, so the method says nothing. The gRPC protocol spec says calls are not assumed idempotent unless explicitly defined to be, and A6 says gRPC retries provide no mechanism to mark a method idempotent: the service owner chooses retryable codes knowing the method's semantics. Protobuf does let you record the fact in the schema with an option:

```
service Accounts {
  rpc GetBalance(BalanceRequest) returns (Balance) {
    option idempotency_level = NO_SIDE_EFFECTS;  // safe, like GET
  }
  rpc SetLimit(SetLimitRequest) returns (Limit) {
    option idempotency_level = IDEMPOTENT;       // repeatable, like PUT
  }
  rpc Charge(ChargeRequest) returns (ChargeReply); // IDEMPOTENCY_UNKNOWN
}
```
*descriptor.proto defines IDEMPOTENCY_UNKNOWN, NO_SIDE_EFFECTS and IDEMPOTENT; it says HTTP-based RPC implementations may use GET or PUT for such methods. With a syntax line and the message definitions added, the file compiles with protoc.*

A6 gives the rule for choosing retryable codes: in general retry only codes that indicate the service **did not process** the request. A more aggressive set is acceptable when the owner knows the method is idempotent. Its example: a delete-user call that fails with INTERNAL may already have deleted the user, which is harmless only if deleting twice is harmless. The [descriptor.proto](https://github.com/protocolbuffers/protobuf/blob/main/src/google/protobuf/descriptor.proto) option is documentation that tooling can read; gRPC's retry machinery ignores it.

**Predict:** A service returns UNAVAILABLE in two situations: when its database connection pool is empty (it checks before doing anything), and when a downstream receipt service fails after the account was debited. The client retries UNAVAILABLE. Which case is the bug?

*Answer:* **The second.** UNAVAILABLE promises that just retrying the call is fine, and A6 asks for retryable codes that mean the request was not processed. The pool check fails before any side effect, so a retry is harmless. The receipt failure happens after the debit, so a retry debits again. Fix it either by making the call idempotent (lesson 13) or by returning a code the client does not retry and reconciling.

**Quiz:** Which of these failures does gRPC retry even when no retry policy is configured?
A. The server's gRPC library resets the stream with REFUSED_STREAM
B. The server application returns UNAVAILABLE
C. The call fails with DEADLINE_EXCEEDED
D. The server returns INTERNAL after sending response headers

*Answer:* A. The server's gRPC library resets the stream with REFUSED_STREAM. REFUSED_STREAM proves the application never saw the call, so A6 retries it once transparently. Application-returned UNAVAILABLE needs a policy; deadline failures are never retried; and after response headers the call is committed.

**Quiz:** A bidirectional streaming call has sent several messages and received no response headers when the server fails with UNAVAILABLE. The policy lists UNAVAILABLE as retryable. Will gRPC retry it?
A. Yes, it replays the stream from the start
B. Yes, but only the last message
C. No, streaming calls ignore status codes
D. Only if the messages still fit in the retry buffer

*Answer:* D. Only if the messages still fit in the retry buffer. A6 retries only while the entire outgoing stream is buffered. Once it overflows the client's per-call retry buffer (by default 256 KiB in C-core, 1 MiB in Java), the call is committed and no further attempts are made, so a long stream is in practice never retried.

## Lesson 9: gRPC's retry policy: attempts, backoff and pushback

A retry policy is part of the **service config**, a JSON document that the service owner publishes (A6 describes delivery through DNS resolution) or that the client passes when it creates the channel. Policies apply per method, per service or per server name; a method may have a retry policy or a hedging policy, never both. Retries are enabled by default in gRPC, but there is **no default retry policy**, so without one only transparent retries happen.

```
{"methodConfig": [{
  "name": [{"service": "pay.Payments", "method": "GetCharge"}],
  "timeout": "2s",
  "retryPolicy": {
    "maxAttempts": 4,
    "initialBackoff": "0.1s",
    "maxBackoff": "1s",
    "backoffMultiplier": 2,
    "retryableStatusCodes": ["UNAVAILABLE"]
  }
}]}
```
*A6's example policy, applied to a read-only method*

The fields, as A6 defines them:

- `maxAttempts`: the most attempts **including the original**, so 4 means 1 try plus 3 retries. It must be above 1; values above 5 are treated as 5, the default client-side maximum, which A6 keeps low because a service config may arrive through DNS.
- `initialBackoff`, `maxBackoff`, `backoffMultiplier`: an exponential schedule, randomized by plus or minus 20 percent.
- `retryableStatusCodes`: the codes that trigger a retry. Anything else is returned to the application at once.

The call's deadline covers all attempts. A retry policy reacts to statuses, not to silence: a request lost into a hung backend ends in DEADLINE_EXCEEDED, which is never retried, so recovering from a lost request takes a per-attempt timeout (like Envoy's per-try timeout below) or hedging (lesson 12). Each retry goes through the load-balancing pick again, so it can land on a different backend. Each retry attempt also carries the metadata `grpc-previous-rpc-attempts` (absent on the first attempt, then 1, 2 ...) so servers can see and count retries.

$$
\text{delay}_n = \min\!\left(\text{initialBackoff} \times \text{backoffMultiplier}^{\,n-1},\; \text{maxBackoff}\right) \times U(0.8,\, 1.2)
$$
*The wait before retry n (n = 1, 2, ...). U(0.8, 1.2) is a uniform random factor, so a wait can be slightly below initialBackoff or above maxBackoff.*

**Animation: Backoff before each retry: gRPC example policy vs Envoy default**
1. gRPC with initialBackoff 0.1 s and multiplier 2: the shortest possible waits are 80, 160 and 320 ms.
2. The longest possible waits are 120, 240 and 480 ms. Plus or minus 20 percent spreads clients out while keeping the exponential shape.
3. Envoy's default is full jitter: retry N waits a random time in [0, (2^N minus 1) x 25 ms), so up to 25, 75 and 175 ms, capped at 250 ms.

The script below configures that policy on a real channel and a server that fails its first N attempts. It reads `grpc-previous-rpc-attempts` on the server.

```
import json, grpc
from concurrent import futures

CONFIG = json.dumps({"methodConfig": [{
    "name": [{"service": "demo.Pay"}],
    "retryPolicy": {"maxAttempts": 4, "initialBackoff": "0.1s",
                    "maxBackoff": "1s", "backoffMultiplier": 2,
                    "retryableStatusCodes": ["UNAVAILABLE"]}}]})

state = {"attempts": 0, "fail_first": 0, "code": None}

def charge(req, ctx):
    state["attempts"] += 1
    md = dict(ctx.invocation_metadata())
    print("  server: attempt", state["attempts"],
          "previous =", md.get("grpc-previous-rpc-attempts"))
    if state["attempts"] <= state["fail_first"]:
        ctx.abort(state["code"], "try again")
    return b"ok"

server = grpc.server(futures.ThreadPoolExecutor(2))
server.add_generic_rpc_handlers([grpc.method_handlers_generic_handler(
    "demo.Pay", {"Charge": grpc.unary_unary_rpc_method_handler(charge)})])
port = server.add_insecure_port("127.0.0.1:0"); server.start()
ch = grpc.insecure_channel(f"127.0.0.1:{port}",
                           options=[("grpc.service_config", CONFIG)])
call = ch.unary_unary("/demo.Pay/Charge")

for fail_first, code in [(2, grpc.StatusCode.UNAVAILABLE),
                         (9, grpc.StatusCode.UNAVAILABLE),
                         (9, grpc.StatusCode.INTERNAL)]:
    state.update(attempts=0, fail_first=fail_first, code=code)
    print(f"fail first {fail_first} with {code.name}:")
    try:
        call(b"", timeout=5); print("  client: OK")
    except grpc.RpcError as e:
        print("  client:", e.code().name)
```
*retry.py, grpcio 1.86*

```
fail first 2 with UNAVAILABLE:
  server: attempt 1 previous = None
  server: attempt 2 previous = 1
  server: attempt 3 previous = 2
  client: OK
fail first 9 with UNAVAILABLE:
  server: attempt 1 previous = None
  server: attempt 2 previous = 1
  server: attempt 3 previous = 2
  server: attempt 4 previous = 3
  client: UNAVAILABLE
fail first 9 with INTERNAL:
  server: attempt 1 previous = None
  client: INTERNAL
```
*Output*

Three runs, three behaviors. Two UNAVAILABLE failures were retried and the third attempt succeeded, so the application saw only OK. With every attempt failing, gRPC stopped at `maxAttempts` = 4 and returned the last status. INTERNAL is not in the retryable list, so one attempt and done. The server saw the attempt counter increase on each retry.

A server can also steer retries with **pushback**: the response metadata `grpc-retry-pushback-ms`. A non-negative value tells the client to retry after exactly that many milliseconds (later retries go back to `initialBackoff`); a negative or unparseable value means **do not retry**. That second form is how a server says it is overloaded, and lesson 10 shows why that matters. HTTP has a looser analog: RFC 9110's `Retry-After` header on a 503 response says how long the client ought to wait.

Proxies retry too. In Envoy, the router retries only when a retry policy is configured or the request carries an `x-envoy-retry-on` header, and then once by default unless `x-envoy-max-retries` or the policy says otherwise. Its `5xx` and `gateway-error` policies retry server errors and resets; `reset-before-request` retries only requests whose headers were never sent upstream. Envoy will not retry a request that exceeded the route timeout, which includes all retries; a separate per-try timeout bounds each attempt.

Why jitter at all, and why full jitter spreads a herd better than a fixed delay, is shown by simulation in *Calling LLM APIs at scale* (its backoff lesson). The lessons here concentrate on what is special about service-to-service calls: layers and budgets.

> **warn:** Configure retries in one place. A6 lets an application disable gRPC's retries entirely so that a wrapper library with its own retry loop does not stack on top. A gRPC retry policy plus an application loop plus a proxy retry is three layers, and lesson 10 shows what layers do under overload.

**Quiz:** A service config sets `maxAttempts: 7`. How many attempts can a default gRPC client make for one call?
A. 7
B. 8
C. 5
D. 6

*Answer:* C. 5. A6 treats values above 5 as 5 without a validation error, because a service config can arrive through DNS and clients cap what it can ask for. maxAttempts counts the original attempt, so that is 1 try plus 4 retries.

**Quiz:** A call has a 300 ms deadline. Its first attempt fails with UNAVAILABLE at 250 ms, and the policy's first backoff is 80 to 120 ms. What does the application see?
A. OK after a retry at about 350 ms
B. UNAVAILABLE immediately, because there is no time left
C. DEADLINE_EXCEEDED at 300 ms, with no second attempt reaching the server
D. A second attempt with a fresh 300 ms deadline

*Answer:* C. DEADLINE_EXCEEDED at 300 ms, with no second attempt reaching the server. The deadline applies across all attempts. The backoff would end at 330 to 370 ms, past the deadline, so the call fails with DEADLINE_EXCEEDED when the deadline passes. A retry never gets a fresh budget.

## Lesson 10: Retry storms: how retries multiply across layers

A small example from the SRE book. A browser's JavaScript calls a frontend, which calls a backend, which calls a database. Each of the three layers makes up to 4 attempts (1 try plus 3 retries). The database is overloaded and rejects everything. One user click becomes 4 frontend attempts, each of those becomes 4 backend attempts, and each of those 4 database queries: $4^3 = 64$ queries for one click, aimed at the one component that is already overloaded.

AWS's timeouts article gives the same arithmetic for a five-deep stack with 3 tries per layer: $3^5 = 243$ times the load on the database, which it calls unlikely to ever recover.

Retries are harmless when failures are rare. The danger is how fast the multiplication grows as failures become common. Let $p$ be the chance that one database query fails, independently. With $n$ tries, the expected number of attempts is $1 + p + p^2 + \dots + p^{n-1}$: the second try happens only if the first failed, and so on.

$$
A_n(p) = \frac{1-p^{\,n}}{1-p} \qquad A_n(p)\,A_n(p^{n})\,A_n(p^{n^2}) = \frac{1-p^{\,n^3}}{1-p} = A_{n^3}(p)
$$
*Stacking works out neatly: a backend call fails only if all n queries fail (probability p to the n), the frontend retries those, and the product telescopes. Three layers of 4 tries behave exactly like one layer of 64 tries.*

**Animation: Database queries per user request versus database failure rate**
1. At low failure rates, layers barely matter: at p = 0.1 both setups send about 1.11 queries per request.
2. As the database fails more, the curves split. At p = 0.9 one layer sends 3.44 queries per request and three layers send 9.99; at p = 0.99, 3.94 versus 47.4.
3. With 3 tries per layer and 2 layers the worst case is 9 (the two marked points belong to the 4-try, 3-layer setting). The worst case is always tries to the power of layers, reached exactly when the database is most overloaded.

The fix both sources give is structural: **retry at one layer**. The SRE book says a request should be retried only at the layer immediately above the one rejecting it. When that layer gives up, it returns an error meaning *overloaded; do not retry*, or a degraded answer, and every layer above passes that along instead of retrying. AWS says that for low-cost control-plane and data-plane operations its best practice is to retry at a single point in the stack.

In gRPC that upward signal has a standard form: answer with a status the caller's policy does not retry, or set `grpc-retry-pushback-ms` to a negative value, which A6 defines as asking the client not to retry at all.

**Animation: Attempts reaching each layer when the database rejects everything**
1. Every layer retries with 4 tries: 4 frontend calls, 16 backend calls, 64 database queries for one click.
2. Only the backend retries, and it answers upward with a do-not-retry status: 1 frontend call, 1 backend call, 4 database queries.

Multiplication is only half the problem. Retries also **sustain** an overload after its cause is gone: the backlog of retries keeps load above capacity even when the original trigger has passed. The SRE book walks through such a cascade, and *Root cause analysis: from correlated alerts to the actual cause* simulates it as a **metastable failure**, where reverting the trigger does not restore service and load has to be cut instead. The next lesson is about the tools that bound retry load at all times, not only in a known stack.

> **key:** Worst-case load on the bottom of a stack is (tries per layer) to the power (layers that retry), and it arrives exactly when the bottom is failing. Pick one layer to retry, and make every other layer pass failures up with a do-not-retry signal.

**Quiz:** Two layers each make up to 3 attempts, and the bottom service rejects every request. How many requests reach the bottom per user request?
A. 5
B. 6
C. 9
D. 27

*Answer:* C. 9. Each of the 3 upper attempts makes 3 lower attempts: 3 x 3 = 9. Adding (3 + 3 = 6) undercounts because attempts nest; 27 would be three layers.

**Quiz:** A middle-tier service exhausted its retries against an overloaded database. What should it return to its own caller?
A. UNAVAILABLE, so the caller tries again later
B. A response telling the caller not to retry
C. OK with an empty body
D. Nothing; let the caller's deadline expire

*Answer:* B. A response telling the caller not to retry. Returning a retryable code invites the caller to multiply the load. The SRE book's rule is an explicit overloaded, do-not-retry error (in gRPC, a non-retryable status or negative pushback) or a degraded answer; letting the deadline expire also wastes the caller's resources.

## Lesson 11: Retry budgets and gRPC retry throttling

A per-request limit is not enough. The SRE book's chapter on handling overload works through the worst case: a datacenter rejecting most requests, clients allowed up to three attempts per request. The request rate grows to just below **3X**, where X is the rate the clients wanted to send. Its second mechanism is a **per-client retry budget**: retry only while retries are under 10 percent of requests. Layered on top, that reduces the growth to about **1.1x**.

A budget caps retries as a fraction of real traffic, so it behaves the same whether failures are rare (every failed request can be retried) or universal (almost nothing is retried).

gRPC builds a budget into the client as **retry throttling**, configured once per server name:

- Each client keeps a `token_count` per server name, starting at `maxTokens` (at most 1000).
- A failure subtracts 1. Only failures with a retryable or non-fatal status, or pushback saying do not retry, count, so a client sending malformed requests does not throttle itself.
- A success adds `tokenRatio`.
- Retries, and the backup copies called hedges (lesson 12), are allowed only while `token_count` is **above** `maxTokens / 2`. Below that, retries do not wait; they are skipped and the failure goes to the application.

Where does throttling switch on in steady state? Tokens drift down when failures outweigh successes times the ratio.

$$
(1-f)\,r - f < 0 \iff f > \frac{r}{1+r} \qquad r = 0.1:\; f > 0.0909
$$
*f is the fraction of attempts that fail, r is tokenRatio. With r = 0.1 the client keeps retrying while about 9 percent or less fail, which A6 describes as a ratio of failures to successes above about 10 percent (f / (1 minus f) > r).*

```
import json, grpc
from concurrent import futures

CONFIG = json.dumps({
  "methodConfig": [{"name": [{"service": "demo.Pay"}],
    "retryPolicy": {"maxAttempts": 4, "initialBackoff": "0.01s",
      "maxBackoff": "0.05s", "backoffMultiplier": 2,
      "retryableStatusCodes": ["UNAVAILABLE"]}}],
  "retryThrottling": {"maxTokens": 10, "tokenRatio": 0.1}})
seen = [0]
def always_down(req, ctx):
    seen[0] += 1
    ctx.abort(grpc.StatusCode.UNAVAILABLE, "down")

server = grpc.server(futures.ThreadPoolExecutor(2))
server.add_generic_rpc_handlers([grpc.method_handlers_generic_handler(
    "demo.Pay", {"Charge": grpc.unary_unary_rpc_method_handler(always_down)})])
port = server.add_insecure_port("127.0.0.1:0"); server.start()
call = grpc.insecure_channel(f"127.0.0.1:{port}",
    options=[("grpc.service_config", CONFIG)]).unary_unary("/demo.Pay/Charge")

per_call = []
for i in range(8):
    before = seen[0]
    try: call(b"", timeout=5)
    except grpc.RpcError: pass
    per_call.append(seen[0] - before)
print("attempts per call:", per_call, "total", sum(per_call))
```
*throttle.py: a server that always fails, maxTokens 10, tokenRatio 0.1*

```
attempts per call: [4, 1, 1, 1, 1, 1, 1, 1] total 11
```
*Output*

**Animation: Measured: the token count after each failed attempt**
1. Start: 10 tokens. The threshold is maxTokens / 2 = 5; retries need more than 5.
2. Call 1: four attempts fail, 10 to 9, 8, 7, 6. After each of the first three, tokens are still above 5, so gRPC retried; the fourth stops at maxAttempts.
3. Call 2: one failure takes the count to 5, which is not above 5, so no retry. Calls 3 to 8 each fail once: 4, 3, 2, 1, 0, then it stays at 0.

The run matches the rules if each **failed attempt**, not each failed call, subtracts a token: 4 attempts on the first call and 1 on each of the other seven, 11 in total. A second experiment with the same settings checked recovery: after 15 failing calls drove the count to 0, 60 successful calls followed by a failing one gave 1 attempt, and 61 successes gave 2. Sixty-one successes at 0.1 each lift the count to 6.1, the failure takes it to 5.1, which is above 5, so one retry is allowed.

So a client that sees a burst of failures stops adding retry load within a few calls, and needs a run of successes before it retries again.

Other systems use the same idea with different units:

- **Finagle** (Twitter's RPC library): a `RetryBudget` that by default allows about 20 percent of requests to be retried, on top of 10 retries per second so that clients with little traffic can still retry.
- **Envoy**: a cluster `retry_budget` whose `budget_percent` (default 20 percent) limits concurrent retries as a share of active plus pending requests, with `min_retry_concurrency` (default 3) as a floor. Envoy's [circuit-breaking docs](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking) recommend budgets over a fixed maximum number of retries.
- **AWS SDKs**: AWS's timeouts article says the SDK has limited retries locally with a token bucket since 2016. The SRE book also suggests a server-wide budget, for example 60 retries per minute per process.

**Animation: Worst-case request rate when the backend rejects almost everything**
1. Load relative to what clients want to send (X). Four tries per request can quadruple it; the SRE book's three-attempt limit gives just under 3X.
2. A 10 percent per-client budget caps it near 1.1X. gRPC throttling with all attempts failing reaches 0 tokens and stops retrying entirely: about 1X, the original requests alone.

Where do circuit breakers fit? A breaker stops all calls to a dependency after a failure threshold and probes it later; its states are covered in *Calling LLM APIs at scale*. AWS's article prefers token buckets, warning that breakers add modal behavior that is hard to test and can add time to recovery. Removing individual bad backends from rotation, outlier detection, belongs to the load balancer and is covered in *DNS, anycast and load balancing*.

**Quiz:** A service config sets `retryThrottling` with `tokenRatio: 0.5`. Roughly what steady failure rate makes the client stop retrying?
A. 5 percent
B. 10 percent
C. 33 percent
D. 50 percent

*Answer:* C. 33 percent. Throttling engages when f > r / (1 + r) = 0.5 / 1.5, about 33 percent. 50 percent would be the answer for tokenRatio 1.

**Quiz:** A buggy client sends requests that fail with INVALID_ARGUMENT, and the policy retries only UNAVAILABLE. What happens to its token count?
A. It is unchanged by those failures
B. It drops by 1 per failure and soon throttles retries
C. It is reset to maxTokens
D. It drops by maxTokens / 2 at once

*Answer:* A. It is unchanged by those failures. A6 counts only failures with retryable or non-fatal codes, or pushback saying do not retry, so a malformed request does not look like server trouble.

## Lesson 12: Hedged requests: paying load for a shorter tail

Retries react to failures. Some requests do not fail; they are just slow, because the server they landed on is collecting garbage or sharing a disk. Jeff Dean and Luiz André Barroso's paper [*The Tail at Scale*](https://research.google/pubs/the-tail-at-scale/) (2013) describes the **hedged request**: send the request, and if no reply arrives within a short delay, send a copy to another replica, use the first answer and cancel the rest. Waiting until the 95th-percentile latency before hedging limits the extra load to about 5 percent. The paper also describes **tied requests**: the client sends the request to two servers at once, each tagged with the other's identity, and whichever starts executing it first tells the other to cancel its queued copy.

This lesson covers how gRPC specifies hedging, and measures the latency and load trade-off in a model.

```
"hedgingPolicy": {
  "maxAttempts": 4,
  "hedgingDelay": "0.5s",
  "nonFatalStatusCodes": ["UNAVAILABLE", "INTERNAL", "ABORTED"]
}
```
*A6's example: up to 4 copies, spaced 0.5 s apart*

A6 and gRPC's hedging guide define the behavior:

- The first attempt goes out at once. Every `hedgingDelay` without a successful reply, one more copy is sent, up to `maxAttempts` (capped at 5). Without a delay, all copies go out together.
- The first **successful** reply wins; every other outstanding copy is cancelled.
- A copy failing with a **non-fatal** code sends the next copy immediately, skipping the rest of its delay. Any other code cancels everything and returns that error.
- If every copy fails, there is no further retry: hedging is retrying before a failure is even seen.
- The deadline covers the whole chain, the retry throttling tokens gate every copy after the first, and pushback saying do not retry stops new copies.

**Animation: A6's hedging example, step by step**
1. t = 0: the original attempt is sent.
2. t = 0.5 s and no successful reply: attempt 2 goes to another backend.
3. t = 1.0 s: attempt 3. If the replies kept failing to arrive, attempt 4 would follow at 1.5 s.
4. Suppose attempt 2 succeeds at 1.2 s: its reply goes to the application, attempts 1 and 3 are cancelled, and attempt 4 is never sent. Cancelled copies may already have done work.

Support is uneven. A6's header lists it as implemented in Java, .NET, Node, **Go except hedging** and **C-core except hedging**; C-core is the shared library under gRPC's C++, Python and Ruby implementations. The hedging guide links a Java example and marks C++ as not yet available and Go as not yet supported. Where your library lacks it, hedging is usually done by a proxy or by hand.

So the numbers below come from a model, not a gRPC run. Each replica takes 8 ms plus an exponential delay with mean 4 ms, and 2 percent of requests also pause 100 to 400 ms; replicas are independent. The client hedges once to a second replica after a delay, and 200,000 requests are simulated per setting.

**Animation: Simulated: hedge delay versus tail latency and extra load**
1. p99 latency in ms. Without hedging it is 260 ms. Hedging at the p95 (21.9 ms) cuts it to 33 ms; hedging at the p99 (260 ms) is too late to help the p99 at all.
2. p99.9 latency in ms: 398 without hedging, 44 when hedging at the p95, and 278 when hedging at the p99.
3. Extra requests sent, in percent: hedging after the pth percentile sends a copy for the slowest (100 minus p) percent. Hedging at the median doubles half of all traffic.

The model's p95 hedge buys an eightfold better p99 for 5 percent more requests, the trade the paper describes. Two caveats change the answer in practice.

**Correlated slowness.** Rerun the model so that when one replica pauses, its partner pauses too, as when the whole fleet is overloaded. Hedging at the p95 still costs 5 percent extra requests, but the p99 only falls from 260 to 212 ms and the p99.9 is 356 ms. Hedging helps with independent bad luck, not with shared overload, and in overload the extra 5 percent lands on servers that have none to spare; that is why A6 makes hedges consume throttling tokens.

**Duplicate execution.** Every copy may run, on different backends. A6 says hedging should be enabled only for methods that are safe to execute multiple times, and cancellation of the losers does not roll back what they did.

**Quiz:** A method uses `hedgingDelay: 0.2s` and `maxAttempts: 3`. The first attempt fails with UNAVAILABLE, listed as non-fatal, after 0.05 s. When is the second attempt sent?
A. At 0.2 s, on schedule
B. At 0.05 s, immediately
C. At 0.25 s, one delay after the failure
D. Never; a failure ends hedging

*Answer:* B. At 0.05 s, immediately. A non-fatal status sends the next hedged request immediately, shortcutting its delay. Later copies then resume at hedgingDelay intervals.

**Quiz:** Why does hedging at the median latency make a poor default?
A. It adds roughly 50 percent more load
B. It cannot reduce the p99
C. gRPC rejects hedging delays below the p90
D. It disables retry throttling

*Answer:* A. It adds roughly 50 percent more load. Half of all requests are slower than the median, so half get a copy. The model shows it gives the best tail, at 50 percent extra load; a p95 delay gets most of the benefit for 5 percent.

## Lesson 13: At-most-once, at-least-once, and an effect that happens once

Back to the double charge. Given that a call can fail ambiguously, a system can promise one of two things about delivery:

- **At-most-once**: never repeat a request, or recognize repeats and answer them without running them again. An ambiguous failure may mean the operation did not happen.
- **At-least-once**: keep retrying until a reply arrives. The operation happens, perhaps more than once.

What a payment wants is neither: the operation's **effect** should happen exactly once even though the request may arrive several times. The way to build that is at-least-once delivery plus a server that recognizes repeats and applies the effect once. AIP-155 states the goal: allow the same request to be issued more than once without subsequent calls having any effect.

Birrell and Nelson already did duplicate suppression in 1984. Each call packet carried a **call identifier**: the calling machine's ID, a process ID and a sequence number that increases with each call. The callee kept a table of the last sequence number seen from each calling process and discarded any call packet whose number was not greater, which caught duplicates from retransmission.

That table lived only in memory, so a server that crashed and restarted would forget it. The paper handles this with a unique identifier chosen each time a server exports its interface: a restart changes it, so calls bound to the old server fail instead of running again. Failing is not the same as knowing what happened, though. When the effect must be remembered across crashes, the record of what was done has to be durable, which is the next lesson.

**Animation: Duplicate suppression with call identifiers (Birrell and Nelson)**
1. The caller sends call 7. The callee runs it and records 7 as the last sequence number for this caller.
2. No result arrives in time, so the caller retransmits call 7. The callee sees 7 is not greater than 7, discards the duplicate call without running it again, and keeps resending result 7 until the caller acknowledges it.
3. The next new call has sequence number 8 and runs normally. Only the caller's own repeats are dropped.

Some operations need no bookkeeping because they are **naturally idempotent**. `SetLimit(ana, 2000)` leaves the same state whether it runs once or five times; `AddToLimit(ana, 500)` does not. HTTP's PUT (replace the resource) and DELETE are idempotent for this reason. RFC 9110 notes that the effect is what matters, not the response, which may differ: a second DELETE, for example, may return a different status (the resource is already gone) while having the same effect.

Designing an operation as **set to a value** instead of **change by an amount** often removes the problem entirely. Where the operation is inherently a change, such as charging a card or sending an email, the server has to remember which requests it has already applied.

The script below makes lesson 8's bug real. A gRPC retry policy retries UNAVAILABLE. The handler debits the account, then a receipt step fails once with UNAVAILABLE, so gRPC retries. With a client-generated **idempotency key** in the metadata, the handler records the key together with the debit, and on the retry it skips the debit and only redoes the failed step.

```
import json, grpc, uuid
from concurrent import futures

CONFIG = json.dumps({"methodConfig": [{"name": [{"service": "demo.Pay"}],
    "retryPolicy": {"maxAttempts": 3, "initialBackoff": "0.1s",
        "maxBackoff": "1s", "backoffMultiplier": 2,
        "retryableStatusCodes": ["UNAVAILABLE"]}}]})
balance = {"ana": 10000}
done = {}                                  # key -> charge id

def charge(req, ctx):
    key = dict(ctx.invocation_metadata()).get("idempotency-key")
    if key in done:
        charge_id = done[key]              # already debited: skip
    else:
        balance["ana"] -= 500              # the side effect
        charge_id = "ch_%d" % (10000 - balance["ana"])
        if key: done[key] = charge_id
    if receipt_down[0]:                    # later step fails once
        receipt_down[0] = False
        ctx.abort(grpc.StatusCode.UNAVAILABLE, "receipt service down")
    return charge_id.encode()

server = grpc.server(futures.ThreadPoolExecutor(2))
server.add_generic_rpc_handlers([grpc.method_handlers_generic_handler(
    "demo.Pay", {"Charge": grpc.unary_unary_rpc_method_handler(charge)})])
port = server.add_insecure_port("127.0.0.1:0"); server.start()
call = grpc.insecure_channel(f"127.0.0.1:{port}", options=[
    ("grpc.service_config", CONFIG)]).unary_unary("/demo.Pay/Charge")

for use_key in (False, True):
    balance["ana"], receipt_down = 10000, [True]
    md = [("idempotency-key", str(uuid.uuid4()))] if use_key else []
    reply = call(b"", timeout=5, metadata=md)
    print(f"key={use_key}: reply {reply.decode()}, balance {balance['ana']}")
```
*double.py, grpcio 1.86: the same retry policy, with and without an idempotency key*

```
key=False: reply ch_1000, balance 9000
key=True: reply ch_500, balance 9500
```
*Output*

Without a key, both attempts debited: the balance fell by 1,000 cents and the client got `ch_1000`, the second charge's ID, with no sign that anything went wrong. With a key, the retry found the key, skipped the debit and returned the original charge ID; the balance fell by 500.

Notice that the key is generated **once per logical operation** and sent unchanged on every attempt; gRPC's automatic retries replay the same metadata. A key generated inside a retry loop would be a new key on every attempt and would protect nothing. In this toy the record lives in a Python dict; the next lesson stores it durably.

AWS's article on making retries safe adds a subtlety about **what to answer** on a repeat. Answering a retried create with *ResourceAlreadyExists* has no side effect, so it is technically idempotent, but the caller cannot tell whether its own earlier attempt created the resource or someone else did. AWS prefers a **semantically equivalent response**: the same meaning as the first answer. Its EC2 `RunInstances` example returns the same instance for the same client token, with the instance's current state (running rather than pending).

**Quiz:** Which operation is naturally idempotent?
A. SendWelcomeEmail(user)
B. AddItemToCart(cart, item)
C. SetShippingAddress(order, address)
D. IncrementRetryCounter(job)

*Answer:* C. SetShippingAddress(order, address). Setting a field to a value leaves the same state however often it runs. Sending, adding and incrementing each change state again on every repeat, so they need deduplication to be retried safely.

**Quiz:** A client wraps `Charge` in its own loop and creates a fresh UUID idempotency key at the top of each attempt. The first attempt debits and then times out. What does the retry do?
A. It debits again, because the server sees a new key
B. The server recognizes it and returns the first result
C. The server returns 422 because the payload changed
D. gRPC drops it as a duplicate

*Answer:* A. It debits again, because the server sees a new key. The server deduplicates by key, and a new key means a new operation. The key must be created once per logical operation, outside the retry loop.

## Lesson 14: Building an idempotency key store

The client's side is simple: generate a unique key per logical operation and send it on every attempt. The IETF draft *The Idempotency-Key HTTP Header Field* recommends a UUID or a similar random identifier; Stripe suggests V4 UUIDs, accepts keys up to 255 characters and warns against using sensitive data such as email addresses as keys. Protobuf APIs follow AIP-155: an optional `request_id` field in the request message, restricted to 36 ASCII characters, with a random UUID recommended.

The server's side is where the care goes. It must answer four kinds of request correctly, and record keys so that a crash cannot leave the effect without the record or the record without the effect.

The draft (version 09) lists the cases:

- **First time** (key and fingerprint not seen): process normally.
- **Retry after completion**: respond consistently with the request having been completed.
- **Concurrent retry**, while the original is still running: a conflict, HTTP **409**.
- **Key missing** where the operation requires one: **400**. **Key reused with a different payload**: **422**.

The **fingerprint** is, for example, a checksum of the request payload, stored with the key; the draft makes it optional but documents that without it, a reused key with a different payload is silently treated as a duplicate. AWS's article takes the same position: if the parameters differ under the same client token, assume a different intent and return a validation error.

**Animation: What an idempotency layer does with each request**
1. A request arrives. The first question: does it carry a key at all?
2. No key on an operation that requires one: reject with 400 and point to the docs.
3. Key never seen: process it, and store the key, fingerprint and response in the same transaction as the effect.
4. Key seen, fingerprint differs: the client reused a key for a different request. Reject with 422.
5. Key seen, same fingerprint, original still running: 409, try again later. Finished: replay the stored response.

Here is that logic over SQLite, using only Python's standard library. The debit and the key record are written in **one transaction**, which AWS describes as essential: recording the token and all mutating operations for the request must be atomic, consistent, isolated and durable (ACID), so that a crash can never leave one without the other. `BEGIN IMMEDIATE` takes SQLite's write lock up front, so two requests with the same key cannot both pass the lookup.

```
import hashlib, json, sqlite3
db = sqlite3.connect(":memory:", isolation_level=None)
db.executescript("""
CREATE TABLE accounts (id TEXT PRIMARY KEY, cents INTEGER);
CREATE TABLE idem (key TEXT PRIMARY KEY, fingerprint TEXT,
                   status TEXT, response TEXT);
INSERT INTO accounts VALUES ('ana', 10000);""")

def fingerprint(body):
    return hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()

def charge(key, body, crash=False):
    if key is None:
        return 400, "Idempotency-Key is missing"
    fp = fingerprint(body)
    db.execute("BEGIN IMMEDIATE")              # one writer
    try:
        row = db.execute("SELECT fingerprint, status, response FROM idem "
                         "WHERE key = ?", (key,)).fetchone()
        if row:
            db.execute("ROLLBACK")
            if row[0] != fp:
                return 422, "key reused with a different payload"
            if row[1] == "in_progress":
                return 409, "original request still running"
            return 200, row[2] + " (replayed)"
        db.execute("UPDATE accounts SET cents = cents - ? WHERE id = ?",
                   (body["cents"], body["account"]))
        if crash:
            raise RuntimeError("process died before commit")
        resp = "charged %d" % body["cents"]
        db.execute("INSERT INTO idem VALUES (?, ?, 'done', ?)",
                   (key, fp, resp))
        db.execute("COMMIT")                   # debit and key together
        return 200, resp
    except RuntimeError:
        db.execute("ROLLBACK")
        return 503, "crashed"
```
*idem_store.py: the idempotency layer and the effect in one transaction*

```
from idem_store import db, charge, fingerprint

def bal(): return db.execute("SELECT cents FROM accounts").fetchone()[0]
b = {"account": "ana", "cents": 500}
for label, args in [("first try, crashes", ("k1", b, True)),
                    ("retry", ("k1", b)),
                    ("retry again", ("k1", b)),
                    ("same key, 700 cents", ("k1", dict(b, cents=700))),
                    ("no key", (None, b))]:
    print(f"{label:20}", charge(*args), "balance", bal())

# another request holds key k2 and has not finished yet
db.execute("INSERT INTO idem VALUES ('k2', ?, 'in_progress', NULL)",
           (fingerprint(b),))
print(f"{'k2 while running':20}", charge("k2", b), "balance", bal())
```
*idem_demo.py: drive it through each case*

```
first try, crashes   (503, 'crashed') balance 10000
retry                (200, 'charged 500') balance 9500
retry again          (200, 'charged 500 (replayed)') balance 9500
same key, 700 cents  (422, 'key reused with a different payload') balance 9500
no key               (400, 'Idempotency-Key is missing') balance 9500
k2 while running     (409, 'original request still running') balance 9500
```
*Output*

Line by line: the first attempt debited inside a transaction and then crashed before commit, so the rollback undid the debit **and** left no key behind; the balance is unchanged and the retry is processed as new. The retry charged 500 and stored the response. The next retry replayed it without touching the balance. Reusing `k1` with 700 cents got 422, and a missing key got 400. For `k2`, a row marked `in_progress` stood in for another request still running, and got 409.

When does `in_progress` occur for real? When the effect lives **outside** your database, such as a card network or an email provider, it cannot join your transaction. Then the server records the key as in progress and commits, calls the external system (passing the same key along if that system accepts one), and finally records the response. A crash in between leaves the row in progress, so the service needs a recovery path: finish or retry the external step using the same key, or reconcile with the external system. A `GetCharge(key)` status query that returns the stored outcome resolves a lost reply.

How long to keep keys is a contract with clients. Stripe's API v1 saves the status code and body of the first request once endpoint execution begins, **including 500 errors**, and removes keys after they are at least 24 hours old; a key reused after that is a new request. It does not save results when parameters fail validation or the request conflicts with another one running concurrently, so those can be retried. AWS keeps EC2 client tokens for the lifetime of the resource plus an interval for late-arriving requests, and still answers a late retry with an equivalent response even after the instance was terminated.

> **warn:** Check-then-insert without a lock or a unique constraint is a race: two concurrent requests with the same key both see no row and both charge. Use a transaction that locks, or a unique constraint on the key so the second insert fails. Store the key together with the caller's identity (account or API key) and look it up by both; otherwise a guessed or colliding key replays another account's response. *Race conditions and business logic flaws* shows how attackers exploit exactly this window.

**Quiz:** A Stripe API v1 request fails parameter validation. The client fixes the body and retries with the same idempotency key. What happens?
A. Stripe replays the validation error
B. Stripe processes it as a new request
C. Stripe returns a key-reuse error
D. Stripe waits 24 hours before accepting the key

*Answer:* B. Stripe processes it as a new request. Stripe saves results only after endpoint execution begins; a request that fails validation never starts execution, so nothing is stored under the key and the corrected retry is processed.

**Quiz:** Your service keeps idempotency keys for 1 hour. A client queues failed payments and retries them for up to 24 hours. What can go wrong?
A. Nothing, since the key is still unique
B. Every retry after 1 hour returns 409
C. The fingerprint check rejects the retry
D. A retry after expiry charges the payment again

*Answer:* D. A retry after expiry charges the payment again. After expiry the server has no memory of the key, exactly as Stripe documents for reuse after removal. Retention has to cover the client's whole retry window.

## Lesson 15: Putting it together: one call path with every safeguard

A checkout request travels from a browser to a checkout service, then to a payments service, which writes a ledger database and calls an external card network. Each safeguard from this course has a specific place on that path. Walking it once, hop by hop, is the best test of whether the pieces fit.

**Animation: A checkout path with deadlines, one retry layer and an idempotency key**
1. The edge sets one deadline for the whole request, here 2 s, and receives the idempotency key from the browser or derives it from the order, so every try of this checkout carries the same key.
2. Checkout spends 150 ms and calls Payments with the remaining budget and the key in metadata. Its own code does not retry; its gRPC channel to Payments carries the retry policy the Payments owner published (UNAVAILABLE only, 3 attempts, jitter, throttling).
3. Payments is the only layer that retries the card network, with the same key.
4. The debit and the key record commit in one ledger transaction, so a retry finds the key and replays instead of debiting again.
5. The card network is outside the transaction: Payments marks the key in progress, sends the same key downstream, then records the result.
6. If the card network is overloaded, Payments gives up within the deadline and answers Checkout with a do-not-retry status. Nothing above multiplies the load.

The most common bug in this picture is not in any server. It is in the client code that drives the call. Step through the version below, which looks careful: it retries only UNAVAILABLE, backs off and gives up after three attempts.

**Animation: Spot the bug: a careful-looking retry loop**
1. The first attempt (attempt 0) starts. A new key is generated inside the loop.
2. The call reaches Payments, which debits under key k-a1f3, but the reply is lost and the deadline passes.
3. DEADLINE_EXCEEDED is not UNAVAILABLE, so the loop raises. Good: AIP-194 says never retry it automatically.
4. Another run, with a new key k-5be2: the first attempt debits and then gets UNAVAILABLE from a failing receipt step, as in lesson 13. The loop backs off and retries.
5. The second attempt (attempt 1) generates a brand new key, k-77c0. The server has never seen it, so it debits again.

Two fixes. Move the key above the loop so that every attempt carries the same key. And ask whether this loop should exist at all: if Payments' gRPC channel already has a retry policy, this loop is a second retry layer, and lesson 10 showed how layers multiply. One layer, in one place, configured once.

The first run is still unresolved: the reply was lost, the loop raised DEADLINE_EXCEEDED, and the customer is charged while the checkout failed. AIP-194's rule is about automatic retries inside the same, already spent deadline; with a fixed key the charge is safe to repeat, so a layer with a fresh budget resolves it with the same key: the user paying again, a lookup by key, or a reconciliation job. That is why the key must be born with the user's intent, in the browser or derived from the order, and survive reloads.

Here is the whole course as a checklist for every service-to-service call:

1. **Deadline**: set once at the edge, propagated to every hop, checked before expensive stages; handlers stop when cancelled.
2. **Codes**: servers return UNAVAILABLE only when retrying the same call is fine, and a do-not-retry status when overloaded.
3. **Retries**: one layer, UNAVAILABLE only unless the method is idempotent (a keyed Charge is), 3 to 5 attempts, exponential backoff with jitter.
4. **Budget**: retry throttling or a retry budget caps retries as a share of traffic.
5. **Idempotency**: every mutation carries a key made once per logical operation; the server stores it atomically with the effect and replays the response.
6. **Hedging**: only for idempotent calls, after about the p95, with throttling on.

> **key:** Timeouts decide when to stop waiting, retries decide whether to try again, and idempotency decides whether trying again is safe. A system needs all three, and they meet in one place: the client's handling of an ambiguous failure.

**Quiz:** In the checkout path, Payments makes up to 3 attempts on the card network. When it gives up, it answers Checkout with a do-not-retry status, and nothing above it retries. The card network is down. How many card network calls can one checkout cause?
A. 3
B. 6
C. 9
D. 27

*Answer:* A. 3. Only Payments retries, so the card network sees at most 3 calls. The do-not-retry status keeps Checkout's channel and the edge from multiplying them; if three layers each made 3 attempts, it would be 3 x 3 x 3 = 27.

**Quiz:** Which change most directly prevents the double charge in the code trace?
A. Retry on DEADLINE_EXCEEDED as well
B. Generate the idempotency key once, before the loop
C. Increase the backoff to full jitter
D. Lower maxAttempts to 2

*Answer:* B. Generate the idempotency key once, before the loop. The server deduplicates by key; a fresh key per attempt defeats it. Backoff and attempt limits change how often the bug fires, not whether it does, and retrying DEADLINE_EXCEEDED would make it worse in this loop, because every attempt has a new key.

## Sources

- [Birrell and Nelson, Implementing Remote Procedure Calls (ACM TOCS, 1984)](https://web.eecs.umich.edu/~mosharaf/Readings/RPC.pdf)
- [gRPC over HTTP2 protocol specification](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)
- [gRPC status codes and their use](https://github.com/grpc/grpc/blob/master/doc/statuscodes.md)
- [gRFC A6: gRPC retry design (retries, hedging, throttling, pushback)](https://github.com/grpc/proposal/blob/master/A6-client-retries.md)
- [gRPC guide: Deadlines](https://grpc.io/docs/guides/deadlines/)
- [gRPC guide: Cancellation](https://grpc.io/docs/guides/cancellation/)
- [gRPC guide: Retry](https://grpc.io/docs/guides/retry/)
- [gRPC guide: Request hedging](https://grpc.io/docs/guides/request-hedging/)
- [gRPC core concepts, architecture and lifecycle](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [gRPC connection backoff protocol](https://github.com/grpc/grpc/blob/master/doc/connection-backoff.md)
- [gRPC service config proto (timeout, waitForReady)](https://github.com/grpc/grpc-proto/blob/master/grpc/service_config/service_config.proto)
- [Protocol Buffers: encoding](https://protobuf.dev/programming-guides/encoding/)
- [Google AIP-194: Automatic retry configuration](https://google.aip.dev/194)
- [Google AIP-155: Request identification](https://google.aip.dev/155)
- [RFC 9110: HTTP Semantics (safe and idempotent methods)](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF draft: The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Stripe API reference: Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Amazon Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Amazon Builders' Library: Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [Google SRE book: Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE book: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Envoy router filter: retries and timeouts](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/router_filter)
- [Envoy circuit breaker and retry budget configuration](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/circuit_breaker.proto)
- [Finagle clients guide: retries and retry budgets](https://twitter.github.io/finagle/guide/Clients.html)
