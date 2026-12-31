# RPC in practice: deadlines, retries, hedging and idempotency keys

A remote call can fail without telling you what happened. Learn how gRPC deadlines, retry policies, retry budgets, hedging and idempotency keys let services retry without overload or double effects.

Storage, I/O and distributed · Core · 15 lessons · about 195 minutes · https://devdump.katkode.com/courses/rpc-timeouts-retries-idempotency

Why it matters: Most outages in service-to-service systems come from missing deadlines, retry storms and non-idempotent retries.

Prerequisites: [TCP/IP for engineers: sockets, handshakes, flow and congestion control](https://devdump.katkode.com/courses/tcp-ip-networking.md)

## What you will learn

- Explain why a timed-out RPC may or may not have run, and what that means for retries
- Read a gRPC call on the wire: HTTP/2 headers, length-prefixed messages and status trailers
- Choose a timeout from latency percentiles, and propagate one deadline through a call tree
- Decide which status codes and failure points are safe to retry, and configure a gRPC retry policy
- Compute retry amplification across layers, and limit it with retry budgets and gRPC throttling
- Weigh hedging delay against tail latency and extra load
- Implement an idempotency key store that handles retries, concurrent duplicates, key reuse and crashes

## Lesson 1: A remote call has three outcomes, not two

Start with one call. Ana's checkout service calls `Charge(account="ana", cents=500)` on a payments service. If `Charge` were a local function, it would either return or throw an exception. Either way, the caller would know whether `Charge` ran.

Over a network there is a third outcome: **no answer**. The caller waited, and nothing came back. Now the caller must decide what to do, but it does not know what happened on the other side.

**Animation: Two failures that look the same to the caller**
1. Case 1: the request is lost on the way. The payments service never saw it, so nothing was charged.
2. Case 2: the request arrives, the service debits the account, and the reply is lost on the way back.
3. The caller sees the same thing in both cases: a timeout. If it retries blindly, case 2 becomes a double charge.

This problem is not a gRPC quirk. Andrew Birrell and Bruce Nelson wrote the classic description of how RPC (remote procedure call) works: the 1984 paper *Implementing Remote Procedure Calls*. The paper itself says that people had discussed the idea since at least 1976. The paper also builds on Nelson's thesis.

In their design, a call takes these steps:

1. The caller calls a local **stub** (a generated function with the same signature).
2. The stub packs the arguments into a message.
3. A runtime sends the message.
4. A server-side stub unpacks the message and calls the real procedure.

Their paper states the guarantee plainly. If the call returns, the procedure in the server ran precisely once. Otherwise, the runtime reports an exception. In that case the procedure ran **either once or not at all, and the caller is not told which**.

Every RPC system since then has the same ambiguity. The ambiguity comes from the network, not from the software.

Recall from *TCP/IP for engineers: sockets, handshakes, flow and congestion control* that TCP delivers a reliable byte stream between two kernels. A TCP acknowledgment means that the other kernel received the bytes. The acknowledgment says nothing about the application. The application may have read the bytes, acted on them, or crashed halfway. So reliable transport does not remove the ambiguity. Reliable transport only moves the ambiguity up to the application.

This course is about the three tools that handle the ambiguity:

- **Deadlines and timeouts** decide how long to wait before the caller stops waiting.
- **Retries** try the call again. **Hedging** is a more aggressive form of retry. Retries and hedging help only if they do not overload the server.
- **Idempotency** makes a second try safe, so case 2 above does not charge twice.

gRPC is the concrete system in every lesson, because its specs define each of these tools precisely.

> **key:** A timeout tells you one thing: you stopped waiting. A timeout does not tell you whether the work happened. You must make every retry decision under that uncertainty. For this reason, retries and idempotency are one topic.

**Quiz:** Checkout calls `Charge` and gets no reply before its timeout. What can it conclude?
A. The charge did not happen, so a second call is safe
B. The charge happened, because the server only drops replies, not requests
C. Either may be true; Checkout cannot tell without asking the server or making the retry safe
D. The payments server crashed and needs a restart

*Answer:* C. Either may be true; Checkout cannot tell without asking the server or making the retry safe. A lost request and a lost reply cause the same symptom at the caller. Only two things resolve the question: a way to check (a status query) or a retry that is safe to repeat (idempotency). A crash is one possible cause among several.

**Quiz:** In Birrell and Nelson's RPC system, a call returns normally. What do they guarantee?
A. The server procedure ran precisely once
B. The server procedure ran at least once, maybe more
C. Nothing; a return is as ambiguous as an exception
D. The server procedure ran and its effects are durable on disk

*Answer:* A. The server procedure ran precisely once. Their guarantee is asymmetric. A normal return means exactly one invocation. An exception means once or not at all. Durability is not part of the guarantee: durability depends on what the procedure itself does.

## Lesson 2: What one gRPC call puts on the wire

gRPC describes a service in an **IDL** (interface definition language). The default IDL is Protocol Buffers. A code generator turns the `.proto` file into a client stub and a server base class, as in Birrell and Nelson's design. Here is the payments service that we use in the rest of this course.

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

On the wire, gRPC runs over **HTTP/2**. HTTP/2 multiplexes many independent **streams** on one TCP connection. Each stream has an ID. Each stream carries one request and its response as a sequence of frames. The gRPC spec maps **one call to one stream**:

1. The client sends a HEADERS frame with `:method POST` and `:path /pay.Payments/Charge` (service name, then method). The frame also has `content-type application/grpc+proto`, `te trailers` and an optional `grpc-timeout`. Then come any custom **metadata** (key-value pairs such as an auth token).
2. DATA frames carry the request message. The last DATA frame has the END_STREAM flag.
3. The server answers with HEADERS (`:status 200`) and DATA with the reply message. Last, the server sends a second HEADERS frame called **trailers**. The trailers hold `grpc-status` and an optional `grpc-message`.

The server must send the status in trailers, even when the status is OK. A call that fails before any reply can use a single **Trailers-Only** HEADERS frame.

**Animation: One unary call, success then an immediate error**
1. The request: headers name the method, then one DATA frame with the 13-byte framed message ends the client's side of the stream.
2. The response: headers with HTTP status 200, the reply message, then trailers carrying the gRPC status. grpc-status 0 means OK.
3. A second call that fails at once gets Trailers-Only: one HEADERS frame with :status 200 and grpc-status 14 (UNAVAILABLE). There is no reply message.

Each message in DATA frames is a **Length-Prefixed-Message**. The prefix has one byte that says whether the message is compressed, then a 4-byte big-endian length. The message bytes come after the prefix. The prefix is necessary because HTTP/2 DATA frame boundaries have no relation to message boundaries. The TCP/IP course solved the same framing problem for raw byte streams.

The script below serializes a `ChargeRequest` with the generated class. Then the script adds the prefix by hand.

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
*Protobuf encodes each field as a tag, then the value. Wire type 2 is length-delimited (strings). Wire type 0 is a varint (integers).*

**Animation: Reading the 13 bytes of one framed ChargeRequest**
1. The whole frame: 5 bytes of gRPC prefix, then 8 bytes of protobuf.
2. Byte 0 is the compressed flag: 0 means not compressed.
3. Bytes 1 to 4 are the length, big-endian: 00 00 00 08, so 8 bytes of message follow.
4. 0a is field 1 with wire type 2; 03 is the string length; 61 6e 61 is "ana" in ASCII.
5. 10 is field 2 as a varint. f4 03 holds 7 bits per byte, low group first: 0x74 + 3 x 128 = 116 + 384 = 500 cents.

The `grpc-timeout` header carries the caller's remaining time. The value is a positive integer of at most 8 digits plus a unit: `H` hours, `M` minutes, `S` seconds, `m` milliseconds, `u` microseconds, `n` nanoseconds. For example, `250m` is a 250 ms timeout. The spec says that if the client omits the header, the server should assume an **infinite** timeout. Lesson 6 shows why that default is dangerous.

> **warn:** A failed gRPC call still has HTTP status 200. The outcome is in the `grpc-status` trailer. Think of a proxy, load balancer or dashboard that counts only HTTP status codes. That tool will report a fleet that returns UNAVAILABLE as 100 percent successful.

**Quiz:** A server handler aborts with UNAVAILABLE before sending any reply message. What reaches the client?
A. An HTTP 503 response with an empty body
B. A Trailers-Only HEADERS frame with :status 200 and grpc-status 14
C. An RST_STREAM frame with error code CANCEL
D. An empty DATA frame followed by a GOAWAY

*Answer:* B. A Trailers-Only HEADERS frame with :status 200 and grpc-status 14. Errors before any message use Trailers-Only: one HEADERS frame with HTTP status 200 and the gRPC status in it. RST_STREAM is for broken framing or cancellation. GOAWAY stops new calls on the whole connection.

**Quiz:** An uncompressed protobuf message is 300 bytes long. What are the 5 prefix bytes of its gRPC frame?
A. 01 00 00 01 2c
B. 00 2c 01 00 00
C. 00 00 00 01 2c
D. 00 00 00 03 00

*Answer:* C. 00 00 00 01 2c. The first byte is flag 0 (not compressed). Then comes 300 as a 4-byte big-endian integer: 300 = 0x12c, written as 00 00 01 2c. Little-endian order or a set compression flag would be wrong.

## Lesson 3: Channels, connections and the four kinds of call

gRPC has four kinds of method:

- A **unary** call sends one request and gets one reply, like a function call.
- A **server-streaming** call sends one request and reads a stream of replies.
- A **client-streaming** call writes a stream of requests and gets one reply.
- A **bidirectional** call has two independent streams.

gRPC guarantees message order within one call, not across calls.

Most of this course uses unary calls, because retries and deadlines are simplest there. Lesson 8 shows why streaming calls are harder to retry.

The client does not open a connection for each call. Instead, the client creates a **channel** to a target name such as `dns:///payments.internal:443`. A **resolver** turns the name into addresses. A **load-balancing policy** picks a connection (a **subchannel**) for each call. The gRPC [load-balancing doc](https://github.com/grpc/grpc/blob/master/doc/load-balancing.md) names `pick_first` as the default policy, and `round_robin` as the common alternative. The course *DNS, anycast and load balancing* covers how balancers choose backends.

A channel moves through five [connectivity states](https://github.com/grpc/grpc/blob/master/doc/connectivity-semantics-and-api.md):

- IDLE: no connection, because no calls are pending.
- CONNECTING: resolving, and the TCP, TLS and HTTP/2 handshakes.
- READY.
- TRANSIENT_FAILURE: a connection attempt failed. The channel will try again after a backoff.
- SHUTDOWN.

The design doc proposed an idle timeout of 300 seconds. But gRPC Core, Java and Go now default to 30 minutes.

**Animation: A channel's connectivity states**
1. A new channel sits in IDLE. The first call pushes it to CONNECTING; once the handshakes finish it is READY and calls flow.
2. A connection attempt fails (a refused or timed-out TCP handshake): TRANSIENT_FAILURE. After a backoff the channel tries CONNECTING again.
3. No calls for the idle timeout (30 minutes by default in gRPC Core, Java and Go): READY drops back to IDLE and closes the connection.
4. The application closes the channel: SHUTDOWN. New calls fail at once; pending ones may finish.

What happens to a call that the client makes while the channel is in TRANSIENT_FAILURE? By default the call fails immediately, with UNAVAILABLE.

**Wait-for-ready** changes that default. You can set wait-for-ready on the call or in the service config. Then, as gRPC's [wait-for-ready guide](https://grpc.io/docs/guides/wait-for-ready/) says, gRPC queues the call until the channel becomes READY. The deadline still applies. Fail-fast suits interactive requests. Wait-for-ready suits batch jobs that would rather wait than fail.

Reconnection uses its own backoff (a wait before the next attempt). gRPC's connection backoff doc defines these values:

- INITIAL_BACKOFF: 1 s.
- MULTIPLIER: 1.6.
- JITTER: 0.2. gRPC randomizes each wait by up to 20 percent either way.
- MAX_BACKOFF: 120 s.
- MIN_CONNECT_TIMEOUT: 20 s, the least time that any single connection attempt gets.

The backoff resets when the server's HTTP/2 SETTINGS frame arrives. At that point, the client knows that the server accepted the connection.

The doc requires that alternate implementations make backoffs started at the same time disperse. The jitter is there for that reason. When a server restarts, thousands of clients lose their connection in the same instant. Without jitter, all those clients would reconnect in the same instant too.

**Animation: gRPC connection backoff before each reconnect (nominal, no jitter)**
1. Wait before attempt n: 1 s, then x1.6 each time: 1.6, 2.56, 4.10, 6.55 ... The cap of 120 s is first reached at the 12th wait. Real waits vary by up to 20 percent.
2. Cumulative time since the first failure: after 10 failed attempts a client has spent about 3 minutes waiting, so a long outage costs each client only a handful of attempts.

Two more connection-level signals matter for failures:

- **Keepalive.** gRPC can send HTTP/2 PING frames to detect a dead connection. The idea is like the TCP keepalive in the TCP/IP course, but at the HTTP/2 layer. The gRPC Core [keepalive guide](https://github.com/grpc/grpc/blob/master/doc/keepalive.md) lists these defaults: client pings disabled, server pings every 2 hours, and 20 s to wait for the acknowledgment. A client that pings more often than the server allows gets a GOAWAY with `too_many_pings`.
- **GOAWAY.** A server that is shutting down sends a GOAWAY frame with the ID of the last stream it accepted. The server never processed calls on later streams. So the client treats those calls as UNAVAILABLE and may retry them elsewhere. If a connection breaks without warning, open calls end with UNAVAILABLE at the client and CANCELLED at the server.

**Quiz:** A batch job's calls fail instantly with UNAVAILABLE while its backends restart. Which setting makes the calls wait until the connection is back or the deadline passes?
A. wait-for-ready
B. A larger MAX_BACKOFF
C. A shorter keepalive time
D. The round_robin load-balancing policy

*Answer:* A. wait-for-ready. Without wait-for-ready, a call made during TRANSIENT_FAILURE fails at once. Wait-for-ready queues the call until READY, bounded by the deadline. Backoff, keepalive and balancing change how the channel reconnects. They do not change what happens to the call.

**Quiz:** Why does gRPC's connection backoff randomize each wait by up to 20 percent?
A. To make connection attempts faster on average
B. To spread out clients that lost their connections at the same moment
C. To hide the server's address from attackers
D. Because TCP requires randomized SYN timing

*Answer:* B. To spread out clients that lost their connections at the same moment. The connection backoff doc requires that backoffs started at the same time disperse. After a restart, jitter turns a synchronized wave of reconnects into a spread-out trickle.

## Lesson 4: Status codes: what failed and who said so

Every gRPC call ends with a status: an integer code from 0 to 16, and a message. Retry logic depends entirely on that code. So you need to know what each code means. Equally important, you need to know **who could have produced the code**: your gRPC library, a proxy, or the server application.

The status codes doc lists which codes the libraries generate themselves. The library **never** generates seven codes: INVALID_ARGUMENT, NOT_FOUND, ALREADY_EXISTS, FAILED_PRECONDITION, ABORTED, OUT_OF_RANGE and DATA_LOSS. If you see one of those codes, application code sent it.

The codes that the library does generate are the ambiguous ones:

- **DEADLINE_EXCEEDED** (4): the client or server generates this code when the deadline expires. The doc warns about operations that change state. For those operations, the code may come back **even if the operation completed successfully**. For example, the reply may arrive after the deadline.
- **UNAVAILABLE** (14): the server is shutting down, some data was sent before the connection broke, or the keepalive watchdog fired. The doc calls this code most likely transient and retryable with backoff. The doc adds that it is not always safe to retry non-idempotent operations (operations where a second run can have a different effect than one run).
- **CANCELLED** (1): the caller cancelled. **UNKNOWN** (2): among other cases, the server application threw an exception instead of returning a status.
- **RESOURCE_EXHAUSTED** (8): flow-control limits, or a message larger than the configured limit. **INTERNAL** (13): parse errors and broken invariants.

For the application-chosen codes, the doc gives a rule for three codes that look alike:

1. Return **UNAVAILABLE** if the client can retry only the failing call.
2. Return **ABORTED** if the client should retry at a higher level. An example is a failed test-and-set: the client must restart a whole read-modify-write sequence.
3. Return **FAILED_PRECONDITION** if the client should not retry until someone explicitly fixes the system state. An example is `rmdir` on a non-empty directory.

Google's API design guide AIP-194 turns this rule into retry guidance. Clients should automatically retry only requests with three properties:

- Running the request again would not change anything unintentionally.
- The request is not transactional.
- The request is unary.

For those requests, clients should retry **only UNAVAILABLE**.

**Animation: What a client should do with each status code (AIP-194 guidance)**
1. A call failed. The code, not the error message, decides what happens next.
2. UNAVAILABLE: usually a network hiccup or a restarting server. Retry the same call, with backoff, if repeating it is safe.
3. ABORTED: a concurrency conflict. Retry the whole transaction from the start, not this one call.
4. DEADLINE_EXCEEDED and CANCELLED: a deadline ran out or a caller gave up, here or further down the call tree. AIP-194 says these must be honored, so never retry them automatically.
5. INVALID_ARGUMENT, NOT_FOUND, PERMISSION_DENIED, FAILED_PRECONDITION and similar: the request or state is wrong. The same request fails the same way again.
6. RESOURCE_EXHAUSTED may mean quota, which can take hours, and the retries may be billed; INTERNAL, UNKNOWN and DATA_LOSS should surface to the application.

The transport adds one more useful mapping. When an HTTP/2 stream is reset with the error code REFUSED_STREAM, the gRPC spec maps the reset to UNAVAILABLE. The spec notes that the reset **indicates that no processing occurred**, and that the client can retry the request, possibly elsewhere. In this rare case, the transport proves that the server did nothing. Lesson 8 shows gRPC retrying REFUSED_STREAM automatically.

> **warn:** Servers choose codes for the retry logic of their clients. Suppose a server returns UNAVAILABLE for a validation bug. Then every client retries a request that can never succeed. Suppose a server returns INTERNAL for an overloaded dependency. Then the server hides a retryable condition. Pick the code by what the caller should do next.

**Quiz:** A client-specified compare-and-set fails, because another writer changed the row in between. Which status should the server return?
A. ABORTED
B. UNAVAILABLE
C. FAILED_PRECONDITION
D. INVALID_ARGUMENT

*Answer:* A. ABORTED. The status codes doc gives exactly this example for ABORTED. The client should restart its read-modify-write sequence at a higher level. A retry of only the failed call would use the same stale expected value, so the retry would fail again.

**Quiz:** Your client logs ALREADY_EXISTS from a gRPC call. Where did that code come from?
A. The client library, after a duplicate retry
B. The server application
C. An HTTP/2 RST_STREAM frame
D. The load-balancing policy

*Answer:* B. The server application. ALREADY_EXISTS is one of the seven codes that the gRPC libraries never generate. So the server's application code returned ALREADY_EXISTS.

## Lesson 5: Choosing a timeout from the latency distribution

A dependency usually answers in about 11 ms. Should its timeout be 25 ms or 10 s? Both values are wrong, in opposite directions.

A timeout that is too short declares healthy but slow requests failed. AWS's Builders' Library article on timeouts lists two risks of short timeouts. First, too many retried requests add traffic and latency. Second, a small latency increase in the backend can turn into a complete outage, because clients start to retry **all** requests.

A timeout that is too long has a different cost. The caller holds memory, threads, connections and ports for requests that are not coming back.

AWS gives a method for calls within a region:

1. Choose an acceptable rate of **false timeouts** (timeouts on requests that would have succeeded), such as 0.1 percent.
2. Set the timeout at the matching percentile of the downstream latency. Here that is p99.9 (the 99.9th percentile: 999 of every 1,000 requests are faster).

The article adds three pitfalls:

- Over the internet, add a reasonable worst-case network latency.
- When p99.9 is close to p50, add padding, so that a small shift does not time out everything.
- Check what the timer covers. In one Amazon system, a 20 ms timeout also covered the setup of a new TLS connection. So requests timed out right after every deployment. The problem continued until the system opened connections at startup, before it took traffic.

**Animation: False timeouts for each timeout value (simplified latency model)**
1. Simplified model: 8 ms plus an exponential delay with mean 4 ms, and 2 percent of requests also pause 100 to 400 ms. 200,000 simulated requests: p50 10.8 ms, p99 260 ms, p99.9 398 ms.
2. Between 50 and 100 ms almost nothing changes: there are no requests in that gap, only fast ones and paused ones. Percentiles, not the mean (17 ms), tell you this.
3. A 400 ms timeout, near p99.9, gives about 0.1 percent false timeouts, the AWS target. The price is that a truly dead dependency holds each caller for 400 ms.

Now consider the cost of a timeout that is too long. The Google SRE book's chapter on cascading failures has a worked example. A frontend has 10 servers with 100 worker threads each: 1,000 threads. The frontend serves 1,000 requests per second, and each request takes 100 ms. So normally 100 threads are busy (Little's law: concurrency = arrival rate x time in system).

Then 5 percent of requests start to **never complete**, because some data became unavailable. The deadline is 100 seconds. So those 50 requests per second each hold a thread for 100 s. That load is 5,000 threads' worth of work, plus 95 threads for the healthy requests. The frontend can serve only 1,000 / 5,095 = 19.6 percent of requests. A 5 percent problem causes an 80.4 percent error rate.

$$
\text{servable fraction} = \min\!\left(1,\; \frac{1000}{1000\,s\,D + 1000\,(1-s)\times 0.1}\right)
$$
*The frontend has 1,000 threads and gets 1,000 requests per second. Healthy requests take 0.1 s. A fraction s of requests hang until the deadline of D seconds. With s = 0.05 and D = 100: 1000 / 5095 = 0.196.*

**Animation: How the deadline turns a few hung requests into an outage**
1. With 5 percent of requests hanging, the frontend keeps up until the deadline passes about 18 s (where 50 x D + 95 = 1000), then collapses. At the SRE book's 100 s it serves 19.6 percent.
2. With 20 percent hanging, the knee moves to about 4.6 s. A deadline a few times the normal latency would have kept everything servable.
3. With 1 percent hanging, even a 90 s deadline is survivable here. The danger grows with both the hung fraction and the deadline.

The SRE book draws two conclusions. First, deadlines several orders of magnitude longer than the mean request latency are usually bad. Second, when you know that a backend is unavailable, return an error immediately (fail fast). Do not hold resources until the backend comes back.

A timeout also has a scope. A typical HTTP client has separate connect, read, write and pool timeouts. Each timeout covers only its own phase. (*Calling LLM APIs at scale: concurrency, rate limits, retries, caching* shows them.)

AWS warns that hand-built timeouts often miss part of the call, such as DNS or the TLS handshake. AWS also warns that Linux's `SO_RCVTIMEO` is not an end-to-end socket timeout. AWS prefers the timeouts built into well-tested clients. gRPC's answer is a single deadline that covers the whole call. The next lesson covers that deadline.

> **key:** Set timeouts from the latency percentiles of the dependency and an explicit false-timeout budget. Do not set them from a round number. A timeout that is far longer than the dependency ever legitimately needs is not safe. Such a timeout converts hung requests into exhausted threads.

**Quiz:** A dependency's p50 is 11 ms, and its p99.9 is 398 ms. You accept 0.1 percent false timeouts on calls inside one region. Which timeout follows the AWS method?
A. 15 ms, slightly above the median
B. 10 s, to be safe
C. 30 ms, roughly 3 times the median
D. About 400 ms

*Answer:* D. About 400 ms. A 0.1 percent false-timeout budget points at p99.9, so about 400 ms. The median-based choices would time out at least the 2 percent of slow but successful requests. In this model, 15 ms times out about 19 percent. All of those requests would then trigger retries.

**Quiz:** In the SRE example, why does a 100 s deadline turn 5 percent of hung requests into an 80 percent error rate?
A. The hung requests are retried 16 times each
B. Each hung request holds a worker thread for 100 s, so they need 5,000 threads out of 1,000
C. The deadline is sent to the backend as an absolute time and clocks disagree
D. Long deadlines disable TCP keepalive

*Answer:* B. Each hung request holds a worker thread for 100 s, so they need 5,000 threads out of 1,000. Little's law: 50 hung requests per second x 100 s = 5,000 busy threads. The frontend has only 1,000, so healthy requests cannot get a thread. This collapse needs no retries.

## Lesson 6: Deadlines: one time budget for the whole call tree

gRPC's deadlines guide separates two ideas. A **timeout** is a duration (wait at most 2 s). A **deadline** is a point in time (give up at 13:00:02). You turn a timeout into a deadline when you add the timeout to the current time at the start of the call.

The guide's first warning is this: **by default gRPC sets no deadline**. So a client can wait effectively forever. A service owner can set a default per method in the `timeout` field of the service config. The config proto says the call uses the minimum of that value and the value the application sets. If neither value is set, the call has no deadline.

In a real system, the server that receives a call often calls other servers to answer it. **Deadline propagation** means that every call in that tree shares the original absolute deadline. Here is the SRE book's example. Server A picks a 30 s deadline and works for 7 s before it calls B, so B gets 23 s. B works 4 s and calls C, which gets 19 s.

Clocks on different machines disagree, so gRPC does not send the absolute time. Instead, it subtracts the time already spent and converts the deadline into a timeout. It sends that timeout in `grpc-timeout`. The receiver turns the timeout back into a local deadline. So clock skew between machines never enters the calculation.

**Animation: Propagated versus hard-coded deadlines (SRE book examples)**
1. A sets a 30 s deadline and works for 7 s.
2. A calls B with 30 minus 7 = 23 s left. B works 4 s, then calls C with 19 s left. Every hop ends at the same instant, t = 30.
3. Second example, no propagation. A gives B 10 s. B starts after 8 s and calls C with a hard-coded 20 s. C takes 5 s to pull it off its queue.
4. A gave up at t = 10, but C thinks it has 15 s to spare and keeps working on an answer nobody will read, for up to 15 s more. With propagation C would have received 2 s and dropped the request on arrival at t = 13.

Language support differs. The deadlines guide says that propagation is on by default in Java and Go. In C++, you must enable it explicitly.

In Go, the default holds only if the handler passes its incoming context to the outgoing call. A call made from `context.Background()` silently drops the deadline and cancellation. In Python, as in the script below, the handler reads `context.time_remaining()`. It passes that value as the timeout of its outgoing call.

The script runs three servers in one process:

1. The client calls B with 0.8 s.
2. B works 0.3 s and calls C.
3. C needs 0.6 s.

The script runs twice. The first time, B uses a hard-coded 2 s timeout. The second time, B propagates the deadline.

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

Without propagation, C started at 0.33 s and believed it had 1.99 s left. The client gave up at 0.81 s. C finished its 0.6 s of work at 0.93 s, for nobody. With propagation, C saw 0.49 s left and knew it needed 0.6 s. So C refused at once. The client got its answer at 0.31 s instead of 0.81 s, and the servers wasted no work.

One detail came from a first version of this script, which had no `try` in B. C's DEADLINE_EXCEEDED escaped B's handler as a Python exception. The client then received **UNKNOWN**. The status codes doc lists UNKNOWN as the code for a server application that throws instead of returning a status. Translate downstream errors on purpose.

The SRE book adds practical rules:

- Check the remaining time **before each stage** of a multi-stage request (parse, call backend, process). Stop if there is not enough time left.
- Reduce the outgoing deadline a little to leave time for network transit and post-processing. The book's example uses a few hundred milliseconds.
- Consider an upper bound on outgoing deadlines to noncritical backends. But know your traffic, so that large requests do not always fail.
- Exceptions exist. A long catch-up job that writes checkpoints should check the deadline after it writes the checkpoint.

> **warn:** Retries share the deadline. gRPC's retry design says that the call's deadline applies across all attempts. Envoy's router docs say that its route timeout includes retries. Take a 3 s timeout and a first attempt that took 2.7 s: the retry has 0.3 s. A retry never extends the caller's budget.

**Quiz:** The edge sets an 800 ms deadline and spends 120 ms. It calls B, which spends 300 ms and then calls C. With propagation and negligible network time, how much time does C have?
A. 800 ms
B. 680 ms
C. 500 ms
D. 380 ms

*Answer:* D. 380 ms. 800 minus 120 minus 300 = 380 ms. The answer 680 ms ignores B's own work. The answer 800 ms is what a hard-coded copy of the original timeout gives, and that is exactly the bug that propagation prevents.

**Quiz:** Why does gRPC send the remaining time as a duration (`grpc-timeout`) instead of the absolute deadline?
A. Durations compress better in HTTP/2 header compression
B. Server clocks may not agree with the client's, and a duration avoids clock skew
C. HTTP/2 forbids timestamps in headers
D. Absolute deadlines cannot express milliseconds

*Answer:* B. Server clocks may not agree with the client's, and a duration avoids clock skew. The deadlines guide gives clock skew as the reason. Each hop converts the deadline to a remaining duration. The receiver converts the duration back to a deadline with its own clock.

## Lesson 7: When the caller gives up: cancellation and wasted work

Two things happen when a deadline passes. The client fails the call with DEADLINE_EXCEEDED. And the server, according to the deadlines guide, automatically **cancels** the call. But the guide is careful here: the server application must stop any work that it started. gRPC's cancellation guide explains why. The library has no general way to interrupt a running handler. So a long handler must periodically check whether its call was cancelled.

In the script below, the handler does five steps of 0.1 s work, and the client deadline is 0.25 s. The script runs twice. The first handler never checks. The second handler calls `context.is_active()` after each step.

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

Cancellation should travel down the tree too. Suppose B is cancelled while it waits on C. Then C's work is now useless. The cancellation guide notes that Java, Go and C++ automatically cancel a handler's outgoing calls. In other languages, the handler must cancel its outgoing calls.

The SRE book makes the same point for hedged requests (lesson 12). Once one copy answers, the client cancels the others, and those cancellations must reach every server that the copies fanned out to.

gRPC's core concepts page gives two warnings. First, **changes made before a cancellation are not rolled back**. Cancelling is not undo: if the handler debited an account in step 1, the debit stays. Second, the client and the server decide success independently. So a server can finish and log OK while the client recorded DEADLINE_EXCEEDED.

The same idea applies before a request even starts. The SRE book points out a problem with old requests in a queue. Suppose a server takes a request off its queue after the client's deadline has passed. The server then does work for which no credit will be granted. Servers should drop such requests.

The book mentions LIFO queueing or CoDel as ways to favor requests that the server can still answer in time. Deliberate load shedding is the subject of *Rate limiting, backpressure and load shedding*.

**Predict:** In a variant of the script, step 0 of the handler debits 500 cents from an account. The client's deadline passes during step 2. The handler sees `is_active()` return false and returns. What is the account balance?

*Answer:* **500 cents lower.** The debit in step 0 happened before the cancellation, and gRPC does not roll back changes made before a cancellation. The client saw DEADLINE_EXCEEDED. The status codes doc says that this code can occur even when a state-changing operation completed. This is exactly the ambiguity from lesson 1. It is also why a retry of this call needs idempotency (lessons 13 and 14).

**Quiz:** A Python handler runs a 10 s loop that never looks at its context. The client sets a 1 s deadline. What happens to the loop after 1 s?
A. gRPC raises an exception inside the handler and stops it
B. The keepalive watchdog kills the server process
C. The loop pauses until the client retries
D. The loop runs to the end, and gRPC discards its result

*Answer:* D. The loop runs to the end, and gRPC discards its result. The cancellation guide says that the library cannot generally interrupt the handler. From gRPC's point of view, the call is cancelled. But the loop runs on unless it checks is_active() or time_remaining().

## Lesson 8: Which failures are safe to retry

Here are three failed calls to `Charge`:

1. The TCP connection was refused, so the client sent no request bytes.
2. The server debited the account. Then a later step failed, and the server returned UNAVAILABLE.
3. The server processed the request, but the reply was lost. The client saw DEADLINE_EXCEEDED.

Only the first call is certainly safe to retry. The second call returned the code that usually means retry, yet a retry charges twice. Safety depends on **where** the call failed, not only on the status code.

gRPC's retry design (gRFC A6) lists four places where a call can fail:

1. At the client's load-balancing step, before the client picks a connection.
2. After the client picks a connection, but before the call leaves the client.
3. At the server's gRPC library, before the server application has seen the call. The client knows this happened in two cases. The server resets the stream with REFUSED_STREAM. Or a GOAWAY's last accepted stream ID is lower than the call's stream ID.
4. In the server application, which saw the call and failed.

For places 2 and 3, the client library retries **transparently, regardless of any retry policy**. The reason is that the application never saw the request. For place 2, the library retries without limit until the deadline. For place 3, it retries once, because a retry at that place adds load on the wire. These transparent retries do not count against `maxAttempts` or retry throttling. Only place 4 follows the configurable retry policy.

**Animation: Where a gRPC call can fail, and who may retry it**
1. The path of one call: the client application, the client library's load-balancing pick, the wire, the server's gRPC library, the server application.
2. Place 1, the pick fails: a DROP result fails the call at once; a TRANSIENT_FAILURE result is handled by the configured retry policy.
3. Place 2, the call never leaves the client: always safe, so gRPC retries transparently until the deadline.
4. Place 3, the server library refuses it (REFUSED_STREAM, or GOAWAY below its stream ID): the application never saw it, so gRPC retries once transparently.
5. Place 4, the application saw the call and failed: maybe after side effects. Only the retry policy, written by someone who knows the method, may retry it.

A retry also has to be **possible**. A6 says that a call becomes **committed** in two cases, and a committed call is never retried again:

- The client receives the server's response headers. (Initial metadata may already have changed the state of the client application.)
- The client's outgoing messages no longer fit in the library's retry buffer.

For a client-streaming or bidirectional call, the library must keep the whole outgoing stream in the buffer to replay it. That is why long streams are effectively not retryable.

Then comes the deeper question: is it harmless to repeat the operation? RFC 9110 (HTTP semantics) calls a method **idempotent** if several identical requests have the same intended effect as one request. GET, HEAD, OPTIONS, TRACE, PUT and DELETE are idempotent. POST is not.

The RFC says that a client SHOULD NOT automatically retry a non-idempotent request, with two exceptions. The client knows that the request is actually idempotent, or it knows that the server never applied the original. The RFC also says that **a proxy MUST NOT automatically retry non-idempotent requests**.

All gRPC calls are HTTP POSTs, so the method tells you nothing. The gRPC protocol spec says that calls are not assumed idempotent unless they are explicitly defined to be. A6 says that gRPC retries give no way to mark a method idempotent. Instead, the service owner chooses retryable codes based on the method's semantics, which the owner knows. Protobuf does let you record the fact in the schema with an option:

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
*descriptor.proto defines IDEMPOTENCY_UNKNOWN, NO_SIDE_EFFECTS and IDEMPOTENT. It says that HTTP-based RPC implementations may use GET or PUT for such methods. With a syntax line and the message definitions added, the file compiles with protoc.*

A6 gives the rule for choosing retryable codes. In general, retry only codes that indicate the service **did not process** the request. A more aggressive set is acceptable when the owner knows that the method is idempotent.

Here is A6's example. A delete-user call fails with INTERNAL, but the server may already have deleted the user. The retry is harmless only if a second delete is harmless. The [descriptor.proto](https://github.com/protocolbuffers/protobuf/blob/main/src/google/protobuf/descriptor.proto) option is documentation that tooling can read. gRPC's retry machinery ignores it.

**Predict:** A service returns UNAVAILABLE in two cases. First, its database connection pool is empty (it checks before it does anything). Second, a downstream receipt service fails after the service debited the account. The client retries UNAVAILABLE. Which case is the bug?

*Answer:* **The second.** UNAVAILABLE promises that a plain retry of the call is fine. A6 asks for retryable codes that mean the server did not process the request. The pool check fails before any side effect, so a retry is harmless. The receipt failure happens after the debit, so a retry debits again.

There are two fixes. Make the call idempotent (lesson 13), or return a code that the client does not retry, and reconcile.

**Quiz:** Which of these failures does gRPC retry even when no retry policy is configured?
A. The server's gRPC library resets the stream with REFUSED_STREAM
B. The server application returns UNAVAILABLE
C. The call fails with DEADLINE_EXCEEDED
D. The server returns INTERNAL after sending response headers

*Answer:* A. The server's gRPC library resets the stream with REFUSED_STREAM. REFUSED_STREAM proves that the application never saw the call, so A6 retries it once, transparently. An UNAVAILABLE from the application needs a policy. gRPC never retries deadline failures. And after response headers, the call is committed.

**Quiz:** A bidirectional streaming call has sent several messages and received no response headers. Then the server fails with UNAVAILABLE. The policy lists UNAVAILABLE as retryable. Will gRPC retry the call?
A. Yes, it replays the stream from the start
B. Yes, but only the last message
C. No, streaming calls ignore status codes
D. Only if the messages still fit in the retry buffer

*Answer:* D. Only if the messages still fit in the retry buffer. A6 retries only while the whole outgoing stream is in the buffer. The client has a retry buffer per call (by default 256 KiB in C-core, 1 MiB in Java). Once the stream overflows that buffer, the call is committed, and gRPC makes no further attempts. So in practice, gRPC never retries a long stream.

## Lesson 9: gRPC's retry policy: attempts, backoff and pushback

A retry policy is part of the **service config**. The service config is a JSON document that the service owner publishes, or that the client passes when it creates the channel. (A6 describes delivery through DNS resolution.) Policies apply per method, per service or per server name. A method may have a retry policy or a hedging policy, never both. Retries are enabled by default in gRPC, but there is **no default retry policy**. So without a policy, only transparent retries happen.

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

A6 defines the fields as follows:

- `maxAttempts`: the most attempts **including the original**. So 4 means 1 try plus 3 retries. The value must be above 1. gRPC treats values above 5 as 5, the default client-side maximum. A6 keeps this maximum low because a service config may arrive through DNS.
- `initialBackoff`, `maxBackoff`, `backoffMultiplier`: an exponential schedule. gRPC randomizes each wait by plus or minus 20 percent.
- `retryableStatusCodes`: the codes that trigger a retry. gRPC returns any other code to the application at once.

The call's deadline covers all attempts. A retry policy reacts to statuses, not to silence. Suppose a hung backend loses a request. The call ends in DEADLINE_EXCEEDED, which gRPC never retries. To recover from a lost request, you need a per-attempt timeout (like Envoy's per-try timeout below) or hedging (lesson 12).

Each retry goes through the load-balancing pick again, so a retry can land on a different backend. Each retry attempt also carries the metadata `grpc-previous-rpc-attempts`. The value is absent on the first attempt, then 1, 2 ... So servers can see and count retries.

$$
\text{delay}_n = \min\!\left(\text{initialBackoff} \times \text{backoffMultiplier}^{\,n-1},\; \text{maxBackoff}\right) \times U(0.8,\, 1.2)
$$
*The wait before retry n (n = 1, 2, ...). U(0.8, 1.2) is a uniform random factor, so a wait can be slightly below initialBackoff or above maxBackoff.*

**Animation: Backoff before each retry: gRPC example policy vs Envoy default**
1. gRPC with initialBackoff 0.1 s and multiplier 2: the shortest possible waits are 80, 160 and 320 ms.
2. The longest possible waits are 120, 240 and 480 ms. Plus or minus 20 percent spreads clients out while keeping the exponential shape.
3. Envoy's default is full jitter: retry N waits a random time in [0, (2^N minus 1) x 25 ms), so up to 25, 75 and 175 ms, capped at 250 ms.

The script below configures that policy on a real channel. Its server fails the first N attempts, and the server reads `grpc-previous-rpc-attempts`.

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

The three runs show three behaviors:

- gRPC retried two UNAVAILABLE failures, and the third attempt succeeded. So the application saw only OK.
- Every attempt failed. gRPC stopped at `maxAttempts` = 4 and returned the last status.
- INTERNAL is not in the retryable list, so the call made one attempt and stopped.

The server saw the attempt counter increase on each retry.

A server can also steer retries with **pushback**: the response metadata `grpc-retry-pushback-ms`. A non-negative value tells the client to retry after exactly that many milliseconds. (Later retries go back to `initialBackoff`.) A negative or unparseable value means **do not retry**. That second form is how a server says that it is overloaded, and lesson 10 shows why that matters. HTTP has a looser analog: RFC 9110's `Retry-After` header on a 503 response says how long the client ought to wait.

Proxies retry too. The Envoy router retries only when a retry policy is configured or the request carries an `x-envoy-retry-on` header. Then it retries once by default, unless `x-envoy-max-retries` or the policy says otherwise. Its `5xx` and `gateway-error` policies retry server errors and resets.

The `reset-before-request` policy retries only requests whose headers Envoy never sent upstream. Envoy will not retry a request that exceeded the route timeout, and that timeout includes all retries. A separate per-try timeout bounds each attempt.

Why use jitter at all? And why does full jitter spread a herd better than a fixed delay? *Calling LLM APIs at scale* shows both by simulation, in its backoff lesson. The lessons here concentrate on what is special about service-to-service calls: layers and budgets.

> **warn:** Configure retries in one place. A6 lets an application disable gRPC's retries entirely. Then a wrapper library with its own retry loop does not stack on top. A gRPC retry policy plus an application loop plus a proxy retry makes three layers. Lesson 10 shows what layers do under overload.

**Quiz:** A service config sets `maxAttempts: 7`. How many attempts can a default gRPC client make for one call?
A. 7
B. 8
C. 5
D. 6

*Answer:* C. 5. A6 treats values above 5 as 5, without a validation error. The reason is that a service config can arrive through DNS, and clients cap what the config can ask for. The `maxAttempts` value counts the original attempt, so 5 means 1 try plus 4 retries.

**Quiz:** A call has a 300 ms deadline. Its first attempt fails with UNAVAILABLE at 250 ms. The policy's first backoff is 80 to 120 ms. What does the application see?
A. OK after a retry at about 350 ms
B. UNAVAILABLE immediately, because there is no time left
C. DEADLINE_EXCEEDED at 300 ms, with no second attempt reaching the server
D. A second attempt with a fresh 300 ms deadline

*Answer:* C. DEADLINE_EXCEEDED at 300 ms, with no second attempt reaching the server. The deadline applies across all attempts. The backoff would end at 330 to 370 ms, which is past the deadline. So the call fails with DEADLINE_EXCEEDED when the deadline passes. A retry never gets a fresh budget.

## Lesson 10: Retry storms: how retries multiply across layers

Here is a small example from the SRE book. A browser's JavaScript calls a frontend, the frontend calls a backend, and the backend calls a database. Each of the three layers makes up to 4 attempts (1 try plus 3 retries). The database is overloaded and rejects everything. So the load multiplies:

1. One user click becomes 4 frontend attempts.
2. Each frontend attempt becomes 4 backend attempts.
3. Each backend attempt becomes 4 database queries.

That is $4^3 = 64$ queries for one click. All of them go to the one component that is already overloaded.

AWS's timeouts article gives the same arithmetic for a stack five layers deep, with 3 tries per layer. The result is $3^5 = 243$ times the load on the database. The article calls that database unlikely to ever recover.

Retries are harmless when failures are rare. The danger is how fast the multiplication grows as failures become common. Let $p$ be the chance that one database query fails, independently. With $n$ tries, the expected number of attempts is $1 + p + p^2 + \dots + p^{n-1}$. The reason is that the second try happens only if the first try failed, and so on.

$$
A_n(p) = \frac{1-p^{\,n}}{1-p} \qquad A_n(p)\,A_n(p^{n})\,A_n(p^{n^2}) = \frac{1-p^{\,n^3}}{1-p} = A_{n^3}(p)
$$
*Stacking works out neatly. A backend call fails only if all n queries fail (probability p to the n). The frontend retries those failures, and the product telescopes. So three layers of 4 tries behave exactly like one layer of 64 tries.*

**Animation: Database queries per user request versus database failure rate**
1. At low failure rates, layers barely matter: at p = 0.1 both setups send about 1.11 queries per request.
2. As the database fails more, the curves split. At p = 0.9 one layer sends 3.44 queries per request and three layers send 9.99; at p = 0.99, 3.94 versus 47.4.
3. With 3 tries per layer and 2 layers the worst case is 9 (the two marked points belong to the 4-try, 3-layer setting). The worst case is always tries to the power of layers, reached exactly when the database is most overloaded.

Both sources give a structural fix: **retry at one layer**. The SRE book says that only the layer immediately above the rejecting layer should retry a request. When that layer gives up, it returns one of two things: an error that means *overloaded; do not retry*, or a degraded answer. Every layer above passes that answer along and does not retry. AWS says that its best practice for low-cost control-plane and data-plane operations is to retry at a single point in the stack.

In gRPC, that upward signal has a standard form. Answer with a status that the caller's policy does not retry. Or set `grpc-retry-pushback-ms` to a negative value, which A6 defines as a request to the client not to retry at all.

**Animation: Attempts reaching each layer when the database rejects everything**
1. Every layer retries with 4 tries: 4 frontend calls, 16 backend calls, 64 database queries for one click.
2. Only the backend retries, and it answers upward with a do-not-retry status: 1 frontend call, 1 backend call, 4 database queries.

Multiplication is only half the problem. Retries also **sustain** an overload after its cause is gone. The backlog of retries keeps load above capacity even when the original trigger has passed. The SRE book walks through such a cascade.

*Root cause analysis: from correlated alerts to the actual cause* simulates such a cascade as a **metastable failure**. In a metastable failure, a revert of the trigger does not restore service, and you must cut load instead. The next lesson covers the tools that bound retry load at all times, not only in a known stack.

> **key:** The worst-case load on the bottom of a stack is (tries per layer) to the power (layers that retry). That load arrives exactly when the bottom is failing. Pick one layer to retry. Make every other layer pass failures up with a do-not-retry signal.

**Quiz:** Two layers each make up to 3 attempts, and the bottom service rejects every request. How many requests reach the bottom per user request?
A. 5
B. 6
C. 9
D. 27

*Answer:* C. 9. Each of the 3 upper attempts makes 3 lower attempts: 3 x 3 = 9. Addition (3 + 3 = 6) undercounts, because attempts nest. The answer 27 would need three layers.

**Quiz:** A middle-tier service used up its retries against an overloaded database. What should it return to its own caller?
A. UNAVAILABLE, so the caller tries again later
B. A response that tells the caller not to retry
C. OK with an empty body
D. Nothing, and let the caller's deadline expire

*Answer:* B. A response that tells the caller not to retry. A retryable code invites the caller to multiply the load. The SRE book's rule is to return one of two things: an explicit overloaded, do-not-retry error, or a degraded answer. In gRPC, that error is a non-retryable status or negative pushback. A deadline that expires also wastes the caller's resources.

## Lesson 11: Retry budgets and gRPC retry throttling

A per-request limit is not enough. The SRE book's chapter on handling overload works through the worst case. A datacenter rejects most requests, and clients may make up to three attempts per request. The request rate then grows to a little under **3X**, where X is the rate the clients wanted to send.

The chapter's second mechanism is a **per-client retry budget**: a client retries only while retries are under 10 percent of its requests. With the budget on top of the per-request limit, the growth falls to about **1.1x**.

A budget caps retries as a fraction of real traffic. So the budget behaves the same when failures are rare and when they are universal. When failures are rare, the client retries every failed request. When failures are universal, the client retries almost nothing.

gRPC builds a budget into the client. gRPC calls this budget **retry throttling**, and you configure it once per server name:

- Each client keeps a `token_count` per server name. The count starts at `maxTokens` (at most 1000).
- A failure subtracts 1. Only some failures count: those with a retryable or non-fatal status, or with pushback that says do not retry. So a client that sends malformed requests does not throttle itself.
- A success adds `tokenRatio`.
- The client allows retries only while `token_count` is **above** `maxTokens / 2`. The same rule applies to hedges, the backup copies of a request (lesson 12). Below the threshold, retries do not wait. The client skips them and gives the failure to the application.

Where does throttling switch on in steady state? The tokens drift down when failures outweigh successes times the ratio.

$$
(1-f)\,r - f < 0 \iff f > \frac{r}{1+r} \qquad r = 0.1:\; f > 0.0909
$$
*f is the fraction of attempts that fail, and r is tokenRatio. With r = 0.1, the client keeps retrying while about 9 percent of attempts or fewer fail. A6 describes the same limit as a ratio of failures to successes above about 10 percent (f / (1 minus f) > r).*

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

The run matches the rules if each **failed attempt**, not each failed call, subtracts a token. The first call made 4 attempts, and each of the other seven calls made 1, so 11 in total.

A second experiment with the same settings checked recovery. First, 15 failing calls drove the count to 0. Next, 60 successful calls and then a failing call gave 1 attempt. With 61 successes before it, the failing call made 2 attempts. Sixty-one successes at 0.1 each lift the count to 6.1. The failure takes the count to 5.1, which is above 5, so the client allows one retry.

So a client that sees a burst of failures stops adding retry load within a few calls. The client then needs a run of successes before it retries again.

Other systems use the same idea with different units:

- **Finagle** (Twitter's RPC library) has a `RetryBudget`. By default, the budget allows retries for about 20 percent of requests. On top of that, it allows 10 retries per second, so clients with little traffic can still retry.
- **Envoy** has a cluster `retry_budget`. Its `budget_percent` (default 20 percent) limits concurrent retries as a share of active plus pending requests. Its `min_retry_concurrency` (default 3) sets a floor. Envoy's [circuit-breaking docs](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking) recommend budgets over a fixed maximum number of retries.
- **AWS SDKs**: AWS's timeouts article says the SDK has limited retries locally with a token bucket since 2016. The SRE book also suggests a server-wide budget, for example 60 retries per minute per process.

**Animation: Worst-case request rate when the backend rejects almost everything**
1. Load relative to what clients want to send (X). Four tries per request can quadruple it; the SRE book's three-attempt limit gives just under 3X.
2. A 10 percent per-client budget caps it near 1.1X. gRPC throttling with all attempts failing reaches 0 tokens and stops retrying entirely: about 1X, the original requests alone.

Where do circuit breakers fit? A circuit breaker stops all calls to a dependency after a failure threshold, and it probes the dependency later. *Calling LLM APIs at scale* covers the states of a breaker. AWS's article prefers token buckets. The article warns that breakers add modal behavior that is hard to test and can add time to recovery.

Outlier detection removes individual bad backends from rotation. That job belongs to the load balancer, and *DNS, anycast and load balancing* covers it.

**Quiz:** A service config sets `retryThrottling` with `tokenRatio: 0.5`. About what steady failure rate makes the client stop retrying?
A. 5 percent
B. 10 percent
C. 33 percent
D. 50 percent

*Answer:* C. 33 percent. Throttling starts when f > r / (1 + r) = 0.5 / 1.5, about 33 percent. The answer 50 percent would fit tokenRatio 1.

**Quiz:** A buggy client sends requests that fail with INVALID_ARGUMENT, and the policy retries only UNAVAILABLE. What happens to its token count?
A. Those failures leave it unchanged
B. It drops by 1 per failure and soon throttles retries
C. It resets to maxTokens
D. It drops by maxTokens / 2 at once

*Answer:* A. Those failures leave it unchanged. A6 counts only failures with retryable or non-fatal codes, or with pushback that says do not retry. So a malformed request does not look like server trouble.

## Lesson 12: Hedged requests: paying load for a shorter tail

Retries react to failures. Some requests do not fail; they are only slow. The server they landed on may be collecting garbage or sharing a disk. Jeff Dean and Luiz André Barroso describe the **hedged request** in their paper [*The Tail at Scale*](https://research.google/pubs/the-tail-at-scale/) (2013). The client sends the request. If no reply arrives within a short delay, the client sends a copy to another replica, uses the first answer and cancels the rest.

A hedge delay equal to the 95th-percentile latency limits the extra load to about 5 percent.

The paper also describes **tied requests**. The client sends the request to two servers at once, and tags each copy with the identity of the other server. The server that starts to execute the request first tells the other server to cancel its queued copy.

This lesson covers how gRPC specifies hedging. It also measures the latency and load trade-off in a model.

```
"hedgingPolicy": {
  "maxAttempts": 4,
  "hedgingDelay": "0.5s",
  "nonFatalStatusCodes": ["UNAVAILABLE", "INTERNAL", "ABORTED"]
}
```
*A6's example: up to 4 copies, spaced 0.5 s apart*

A6 and gRPC's hedging guide define the behavior:

- The first attempt goes out at once. After each `hedgingDelay` without a successful reply, the client sends one more copy, up to `maxAttempts` (capped at 5). Without a delay, all copies go out together.
- The first **successful** reply wins. The client cancels every other outstanding copy.
- When a copy fails with a **non-fatal** code, the client sends the next copy immediately and skips the rest of the delay. Any other code cancels everything and returns that error.
- If every copy fails, the client does not retry again. Hedging already retries before it even sees a failure.
- The deadline covers the whole chain. The retry throttling tokens gate every copy after the first. Pushback that says do not retry stops new copies.

**Animation: A6's hedging example, step by step**
1. t = 0: the original attempt is sent.
2. t = 0.5 s and no successful reply: attempt 2 goes to another backend.
3. t = 1.0 s: attempt 3. If the replies kept failing to arrive, attempt 4 would follow at 1.5 s.
4. Suppose attempt 2 succeeds at 1.2 s: its reply goes to the application, attempts 1 and 3 are cancelled, and attempt 4 is never sent. Cancelled copies may already have done work.

Support is uneven. A6's header lists the retry design as implemented in Java, .NET, Node, **Go except hedging** and **C-core except hedging**. C-core is the shared library that gRPC's C++, Python and Ruby implementations use. The hedging guide links a Java example. The guide marks C++ as not yet available and Go as not yet supported. Where your library does not have hedging, a proxy or your own code usually does the hedging.

So the numbers below come from a model, not a gRPC run. In the model, each replica takes 8 ms plus an exponential delay with mean 4 ms. Also, 2 percent of requests pause for an extra 100 to 400 ms. The replicas are independent. The client hedges once to a second replica after a delay. We simulate 200,000 requests per setting.

**Animation: Simulated: hedge delay versus tail latency and extra load**
1. p99 latency in ms. Without hedging it is 260 ms. Hedging at the p95 (21.9 ms) cuts it to 33 ms; hedging at the p99 (260 ms) is too late to help the p99 at all.
2. p99.9 latency in ms: 398 without hedging, 44 when hedging at the p95, and 278 when hedging at the p99.
3. Extra requests sent, in percent: hedging after the pth percentile sends a copy for the slowest (100 minus p) percent. Hedging at the median doubles half of all traffic.

In the model, a hedge at the p95 makes the p99 eight times better for 5 percent more requests. That is the trade the paper describes. Two caveats change the answer in practice.

**Correlated slowness.** Rerun the model so that when one replica pauses, its partner pauses too, as when the whole fleet is overloaded. Hedging at the p95 still costs 5 percent extra requests. But the p99 only falls from 260 to 212 ms, and the p99.9 is 356 ms. Hedging helps with independent bad luck, not with shared overload. In overload, the extra 5 percent lands on servers that have no capacity to spare. That is why A6 makes hedges consume throttling tokens.

**Duplicate execution.** Every copy may run, on different backends. A6 says to enable hedging only for methods that are safe to execute multiple times. When the client cancels the losing copies, the cancellation does not roll back what they did.

**Quiz:** A method uses `hedgingDelay: 0.2s` and `maxAttempts: 3`. The first attempt fails after 0.05 s with UNAVAILABLE, which the policy lists as non-fatal. When does the client send the second attempt?
A. At 0.2 s, on schedule
B. At 0.05 s, immediately
C. At 0.25 s, one delay after the failure
D. Never; a failure ends hedging

*Answer:* B. At 0.05 s, immediately. A non-fatal status sends the next hedged request immediately and skips the rest of its delay. Later copies then go out at hedgingDelay intervals again.

**Quiz:** Why is hedging at the median latency a poor default?
A. It adds about 50 percent more load
B. It cannot reduce the p99
C. gRPC rejects hedging delays below the p90
D. It disables retry throttling

*Answer:* A. It adds about 50 percent more load. Half of all requests are slower than the median, so half of them get a copy. The model shows that this delay gives the best tail, at 50 percent extra load. A p95 delay gets most of the benefit for 5 percent.

## Lesson 13: At-most-once, at-least-once, and an effect that happens once

Back to the double charge from lesson 1. A call can fail ambiguously, so a system can promise one of two things about delivery:

- **At-most-once**: never repeat a request, or recognize repeats and answer them without running them again. After an ambiguous failure, the operation may not have happened.
- **At-least-once**: keep retrying until a reply arrives. The operation happens, perhaps more than once.

A payment wants neither. It wants the operation's **effect** to happen exactly once, even though the request may arrive several times. To build that, combine at-least-once delivery with a server that recognizes repeats and applies the effect once. Google's API design guide AIP-155 states the goal: allow the same request to be issued more than once without subsequent calls having any effect.

Birrell and Nelson already did duplicate suppression in 1984. Each call packet carried a **call identifier**. The identifier had three parts: the calling machine's ID, a process ID and a sequence number that increases with each call. The callee kept a table of the last sequence number seen from each calling process. The callee discarded any call packet whose number was not greater. That rule caught duplicates from retransmission.

The table lived only in memory, so a server that crashed and restarted would forget it. The paper handles crashes with a unique identifier that a server chooses each time it exports its interface. A restart changes the identifier, so calls bound to the old server fail instead of running again. But a failure is not the same as knowing what happened. When the system must remember the effect across crashes, the record of what was done has to be durable. The next lesson covers that record.

**Animation: Duplicate suppression with call identifiers (Birrell and Nelson)**
1. The caller sends call 7. The callee runs it and records 7 as the last sequence number for this caller.
2. No result arrives in time, so the caller retransmits call 7. The callee sees 7 is not greater than 7, discards the duplicate call without running it again, and keeps resending result 7 until the caller acknowledges it.
3. The next new call has sequence number 8 and runs normally. Only the caller's own repeats are dropped.

Some operations need no bookkeeping because they are **naturally idempotent**. `SetLimit(ana, 2000)` leaves the same state whether it runs once or five times. `AddToLimit(ana, 500)` does not. HTTP's PUT (replace the resource) and DELETE are idempotent for the same reason. RFC 9110 notes that the effect is what matters, not the response, which may differ. For example, a second DELETE may return a different status (the resource is already gone) but has the same effect.

If you design an operation as **set to a value** instead of **change by an amount**, you often remove the problem entirely. Some operations are inherently a change, such as charging a card or sending an email. For those operations, the server has to remember which requests it has already applied.

The script below makes lesson 8's bug real. A gRPC retry policy retries UNAVAILABLE. The handler debits the account, and then a receipt step fails once with UNAVAILABLE, so gRPC retries. In the second run, the client adds an **idempotency key** to the metadata. The key is a unique value that the client generates for one logical operation. The handler records the key together with the debit, and on the retry the handler skips the debit and only redoes the failed step.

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

Without a key, both attempts debited. The balance fell by 1,000 cents, and the client got `ch_1000`, the second charge's ID. The client saw no sign that anything went wrong. With a key, the retry found the key, skipped the debit and returned the original charge ID. The balance fell by 500.

Notice that the client generates the key **once per logical operation** and sends it unchanged on every attempt. gRPC's automatic retries replay the same metadata. A key generated inside a retry loop would be a new key on every attempt, and it would protect nothing. In this toy, the record lives in a Python dict. The next lesson stores the record durably.

AWS's article on making retries safe adds a subtlety: **what to answer** on a repeat. Suppose the server answers a retried create with *ResourceAlreadyExists*. That answer has no side effect, so it is technically idempotent. But the caller cannot tell whether its own earlier attempt created the resource or someone else did. AWS prefers a **semantically equivalent response**: an answer with the same meaning as the first answer. Its EC2 `RunInstances` example returns the same instance for the same client token, with the instance's current state (running rather than pending).

**Quiz:** Which operation is naturally idempotent?
A. SendWelcomeEmail(user)
B. AddItemToCart(cart, item)
C. SetShippingAddress(order, address)
D. IncrementRetryCounter(job)

*Answer:* C. SetShippingAddress(order, address). Setting a field to a value leaves the same state however often it runs. Sending, adding and incrementing change state again on every repeat. So they need deduplication before you can retry them safely.

**Quiz:** A client wraps `Charge` in its own loop and creates a fresh UUID idempotency key at the start of each attempt. The first attempt debits and then times out. What does the retry do?
A. It debits again, because the server sees a new key
B. The server recognizes it and returns the first result
C. The server returns 422 because the payload changed
D. gRPC drops it as a duplicate

*Answer:* A. It debits again, because the server sees a new key. The server deduplicates by key, and a new key means a new operation. The client must create the key once per logical operation, outside the retry loop.

## Lesson 14: Building an idempotency key store

The client's side is simple: generate a unique key per logical operation and send it on every attempt. The IETF draft *The Idempotency-Key HTTP Header Field* recommends a UUID or a similar random identifier. Stripe suggests V4 UUIDs and accepts keys up to 255 characters. Stripe also warns against sensitive data, such as email addresses, as keys. Protobuf APIs follow AIP-155. AIP-155 puts an optional `request_id` field in the request message, restricted to 36 ASCII characters, and recommends a random UUID.

The server's side needs more care. The server must answer four kinds of request correctly. It must also record keys so that a crash cannot leave the effect without the record, or the record without the effect.

The draft (version 09) lists the cases:

- **First time** (key and fingerprint not seen): process normally.
- **Retry after completion**: respond consistently with the request having been completed.
- **Concurrent retry**, while the original is still running: a conflict, HTTP **409**.
- **Key missing** where the operation requires one: **400**. **Key reused with a different payload**: **422**.

The **fingerprint** identifies the request content, for example a checksum of the request payload. The server stores the fingerprint with the key. The draft makes the fingerprint optional. But the draft documents that without a fingerprint, the server silently treats a reused key with a different payload as a duplicate. AWS's article takes the same position. If the parameters differ under the same client token, assume a different intent and return a validation error.

**Animation: What an idempotency layer does with each request**
1. A request arrives. The first question: does it carry a key at all?
2. No key on an operation that requires one: reject with 400 and point to the docs.
3. Key never seen: process it, and store the key, fingerprint and response in the same transaction as the effect.
4. Key seen, fingerprint differs: the client reused a key for a different request. Reject with 422.
5. Key seen, same fingerprint, original still running: 409, try again later. Finished: replay the stored response.

Here is that logic over SQLite, with only Python's standard library. The code writes the debit and the key record in **one transaction**. AWS calls the single transaction essential: recording the token and all mutating operations for the request must be atomic, consistent, isolated and durable (ACID). Then a crash can never leave one without the other. `BEGIN IMMEDIATE` takes SQLite's write lock at the start, so two requests with the same key cannot both pass the lookup.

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

Line by line:

- The first attempt debited inside a transaction and then crashed before commit. The rollback undid the debit **and** left no key behind. The balance is unchanged, and the server processes the retry as new.
- The retry charged 500 and stored the response.
- The next retry replayed the response without touching the balance.
- Reusing `k1` with 700 cents got 422, and a missing key got 400.
- For `k2`, a row marked `in_progress` stood in for another request still running. The request for `k2` got 409.

When does `in_progress` occur for real? It occurs when the effect lives **outside** your database, such as a card network or an email provider. An external effect cannot join your transaction. In that case, the server works in three steps:

1. Record the key as in progress, and commit.
2. Call the external system. Pass the same key along if that system accepts one.
3. Record the response.

A crash between the steps leaves the row in progress, so the service needs a recovery path. The service can finish or retry the external step with the same key, or reconcile with the external system. A `GetCharge(key)` status query that returns the stored outcome resolves a lost reply.

How long you keep keys is a contract with clients. Stripe's API v1 saves the status code and body of the first request once endpoint execution begins, **including 500 errors**. Stripe removes keys after they are at least 24 hours old. A key reused after that is a new request. Stripe does not save results when parameters fail validation, or when the request conflicts with another request that runs concurrently. So the client can retry those requests.

AWS keeps EC2 client tokens for the lifetime of the resource plus an interval for late-arriving requests. AWS still answers a late retry with an equivalent response, even after the instance was terminated.

> **warn:** Check-then-insert without a lock or a unique constraint is a race. Two concurrent requests with the same key both see no row, and both charge. Use a transaction that locks, or a unique constraint on the key so that the second insert fails. Store the key together with the caller's identity (account or API key), and look it up by both. Otherwise a guessed or colliding key replays another account's response. *Race conditions and business logic flaws* shows how attackers exploit exactly this window.

**Quiz:** A Stripe API v1 request fails parameter validation. The client fixes the body and retries with the same idempotency key. What happens?
A. Stripe replays the validation error
B. Stripe processes it as a new request
C. Stripe returns a key-reuse error
D. Stripe waits 24 hours before accepting the key

*Answer:* B. Stripe processes it as a new request. Stripe saves results only after endpoint execution begins. A request that fails validation never starts execution, so Stripe stores nothing under the key. Stripe then processes the corrected retry.

**Quiz:** Your service keeps idempotency keys for 1 hour. A client queues failed payments and retries them for up to 24 hours. What can go wrong?
A. Nothing, since the key is still unique
B. Every retry after 1 hour returns 409
C. The fingerprint check rejects the retry
D. A retry after expiry charges the payment again

*Answer:* D. A retry after expiry charges the payment again. After expiry, the server has no memory of the key, exactly as Stripe documents for reuse after removal. Retention has to cover the client's whole retry window.

## Lesson 15: Putting it together: one call path with every safeguard

A checkout request travels from a browser to a checkout service, then to a payments service. The payments service writes a ledger database and calls an external card network. Each safeguard from this course has a specific place on that path. The best test of whether the pieces fit is to walk the path once, hop by hop.

**Animation: A checkout path with deadlines, one retry layer and an idempotency key**
1. The edge sets one deadline for the whole request, here 2 s, and receives the idempotency key from the browser or derives it from the order, so every try of this checkout carries the same key.
2. Checkout spends 150 ms and calls Payments with the remaining budget and the key in metadata. Its own code does not retry; its gRPC channel to Payments carries the retry policy the Payments owner published (UNAVAILABLE only, 3 attempts, jitter, throttling).
3. Payments is the only layer that retries the card network, with the same key.
4. The debit and the key record commit in one ledger transaction, so a retry finds the key and replays instead of debiting again.
5. The card network is outside the transaction: Payments marks the key in progress, sends the same key downstream, then records the result.
6. If the card network is overloaded, Payments gives up within the deadline and answers Checkout with a do-not-retry status. Nothing above multiplies the load.

The most common bug in this picture is not in any server. The bug is in the client code that drives the call. Step through the version below. The code looks careful: it retries only UNAVAILABLE, backs off and gives up after three attempts.

**Animation: Spot the bug: a careful-looking retry loop**
1. The first attempt (attempt 0) starts. A new key is generated inside the loop.
2. The call reaches Payments, which debits under key k-a1f3, but the reply is lost and the deadline passes.
3. DEADLINE_EXCEEDED is not UNAVAILABLE, so the loop raises. Good: AIP-194 says never retry it automatically.
4. Another run, with a new key k-5be2: the first attempt debits and then gets UNAVAILABLE from a failing receipt step, as in lesson 13. The loop backs off and retries.
5. The second attempt (attempt 1) generates a brand new key, k-77c0. The server has never seen it, so it debits again.

There are two fixes. First, move the key above the loop, so that every attempt carries the same key. Second, ask whether this loop should exist at all. If the gRPC channel to Payments already has a retry policy, this loop is a second retry layer. Lesson 10 showed how layers multiply. Use one layer, in one place, configured once.

The first run is still unresolved. The reply was lost, and the loop raised DEADLINE_EXCEEDED. The customer is charged, but the checkout failed. AIP-194's rule is about automatic retries inside the same deadline, which is already spent. With a fixed key, the charge is safe to repeat. So a layer with a fresh budget resolves the first run with the same key.

Examples of such a layer are the user paying again, a lookup by key, or a reconciliation job. That is why the key must be created together with the user's intent, in the browser or derived from the order. The key must also survive reloads.

Here is the whole course as a checklist for every service-to-service call:

1. **Deadline**: set it once at the edge and propagate it to every hop. Check it before expensive stages. Handlers stop on cancellation.
2. **Codes**: servers return UNAVAILABLE only when a retry of the same call is fine. Overloaded servers return a do-not-retry status.
3. **Retries**: use one layer. Retry UNAVAILABLE only, unless the method is idempotent (a keyed Charge is). Make 3 to 5 attempts, with exponential backoff and jitter.
4. **Budget**: retry throttling or a retry budget caps retries as a share of traffic.
5. **Idempotency**: every mutation carries a key, made once per logical operation. The server stores the key atomically with the effect and replays the response.
6. **Hedging**: use it only for idempotent calls, after about the p95, with throttling on.

> **key:** Timeouts decide when to stop waiting. Retries decide whether to try again. Idempotency decides whether another try is safe. A system needs all three, and they meet in one place: the client's handling of an ambiguous failure.

**Quiz:** In the checkout path, Payments makes up to 3 attempts on the card network. When it gives up, it answers Checkout with a do-not-retry status, and nothing above it retries. The card network is down. How many card network calls can one checkout cause?
A. 3
B. 6
C. 9
D. 27

*Answer:* A. 3. Only Payments retries, so the card network sees at most 3 calls. The do-not-retry status stops Checkout's channel and the edge from multiplying them. If three layers each made 3 attempts, the count would be 3 x 3 x 3 = 27.

**Quiz:** Which change most directly prevents the double charge in the code trace?
A. Retry on DEADLINE_EXCEEDED as well
B. Generate the idempotency key once, before the loop
C. Increase the backoff to full jitter
D. Lower maxAttempts to 2

*Answer:* B. Generate the idempotency key once, before the loop. The server deduplicates by key, and a fresh key per attempt defeats it. Backoff and attempt limits change how often the bug fires, not whether it fires. Retrying DEADLINE_EXCEEDED would make the bug worse in this loop, because every attempt has a new key.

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
