# Real-time multiplayer networking: WebSockets and state sync

How a server keeps many clients in sync at low latency: WebSocket frames, fixed ticks and clocks, prediction, lockstep and rollback, interpolation, lag compensation, delta sync, UDP acks, interest management, operations.

Storage, I/O and distributed · Core · 11 lessons · about 165 minutes · https://devdump.katkode.com/courses/realtime-multiplayer-networking

Why it matters: Game servers run event loops over many sockets.

Prerequisites: [epoll and event loops: serving many sockets from one thread](https://devdump.katkode.com/courses/epoll-event-loops.md)

## What you will learn

- Compute a Sec-WebSocket-Accept value, decode a masked frame byte by byte and read FIN and opcodes of fragments
- Explain why an authoritative server with a fixed tick adds input delay, and estimate that delay
- Trace a fixed-timestep accumulator loop and estimate server time from ping samples
- Trace client-side prediction and server reconciliation with sequence numbers, including a misprediction
- Compare lockstep, rollback and snapshot models, and size a rollback from latency and frame delay
- Explain interpolation and lag compensation, including how far back and from whose clock the server rewinds
- Estimate bandwidth with quantization, interest management and packet budgets, and decode a UDP ack bitfield
- Run WebSocket servers in production: backpressure, heartbeats, reconnects, sticky routing and Origin checks

## Lesson 1: WebSocket: one HTTP upgrade, then a two-way framed stream

A multiplayer game, a shared editor or a live dashboard all need the **server to push** updates the moment state changes. Plain HTTP is request then response: the client must ask. Polling every 100 ms wastes a full request per poll and still adds up to 100 ms of staleness.

**WebSocket** (RFC 6455, 2011) fixes this. An RFC, short for Request for Comments, is a numbered document in the series that publishes internet standards; 6455 is the one that defines WebSocket. It starts as an ordinary HTTP/1.1 request on a TCP connection, asks to *upgrade*, and from then on both sides send **frames** on that same connection whenever they like. One TCP connection per client, full duplex (both sides can send at the same time), no per-message HTTP headers.

**Animation: Opening, using and closing a WebSocket**
1. The client sends a normal HTTP GET with `Upgrade: websocket`, `Sec-WebSocket-Version: 13` and a random 16-byte nonce (a number used once), base64-encoded, in `Sec-WebSocket-Key`.
2. The server answers `101 Switching Protocols` with `Sec-WebSocket-Accept`, a hash of the client key. That proves it really speaks WebSocket rather than being a confused HTTP server.
3. From now on the bytes are frames. Client-to-server frames are always masked with a fresh 4-byte key; server-to-client frames are never masked.
4. Either side may send a ping (opcode 0x9, the frame type code decoded below) at any time; the receiver must answer with a pong (0xA). This is the keepalive and liveness check.
5. Closing is a handshake too: a close frame (0x8) with an optional status code, echoed by the other side, then the TCP connection is shut down.

The accept value is computed, not chosen. The server appends the fixed GUID (globally unique identifier, a 128-bit ID written in hex) `258EAFA5-E914-47DA-95CA-C5AB0DC85B11` to the key string exactly as received, takes the SHA-1 of that, and base64-encodes the 20-byte digest. The RFC's own example key `dGhlIHNhbXBsZSBub25jZQ==` gives `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`. The script below reproduces it.

```
import hashlib, base64

GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
key = "dGhlIHNhbXBsZSBub25jZQ=="   # from the client request

digest = hashlib.sha1((key + GUID).encode()).digest()
print(base64.b64encode(digest).decode())
# s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```
*Computing Sec-WebSocket-Accept for the example in RFC 6455 section 1.3.*

Every frame starts with a 2-byte header. Byte 0 holds the **FIN** bit (last fragment of a message) and a 4-bit **opcode**: 0x1 text, 0x2 binary, 0x0 continuation, 0x8 close, 0x9 ping, 0xA pong. Byte 1 holds the **MASK** bit and a 7-bit length. Lengths 0 to 125 fit there; 126 means a 16-bit length follows, 127 means a 64-bit length follows. A masked frame then carries the 4-byte masking key, then the payload.

**Animation: Decoding the RFC's masked "Hello" frame**
1. The client sent these 11 bytes (RFC 6455 section 5.7). Byte 0 is 0x81: FIN = 1 and opcode 0x1, a complete text message.
2. Byte 1 is 0x85: MASK = 1 and length 5. Because the mask bit is set, the next 4 bytes are the masking key 37 fa 21 3d.
3. Payload byte i is XORed with key byte i mod 4. The fifth byte wraps back to key byte 0.
4. 0x7f XOR 0x37 = 0x48 ('H'), 0x9f XOR 0xfa = 0x65 ('e'), and so on. The same XOR both masks and unmasks.

**Predict:** A server sends a 200-byte binary patch (a message carrying the latest game state changes) to a client, and the client sends a 200-byte input message back. How many header bytes does each frame carry?

*Answer:* **Server to client: 4 bytes.** 2 base bytes plus a 2-byte extended length (200 is over 125), no mask.

**Client to server: 8 bytes.** The same 4, plus the 4-byte masking key, because every client frame must be masked. For payloads of 125 bytes or less the totals are 2 and 6.

> **warn:** Masking is **not encryption**: the key travels in the same frame. RFC 6455 requires it (even over TLS) so that a script in the browser cannot choose the exact bytes on the wire. Without it, an attacker could craft upgraded traffic that a broken proxy reads as an HTTP request and caches, then serves that forged response to other users: the cache-poisoning attack in section 10.3. Use `wss://` (TLS) for confidentiality.

A message does not have to fit in one frame. RFC 6455 lets a sender **fragment** it so it can start sending before it knows the total size: the first frame has FIN = 0 and the real opcode (0x1 text or 0x2 binary), any middle frames have FIN = 0 and opcode 0x0 (continuation), and the last has FIN = 1 and opcode 0x0. **Control frames** (close, ping, pong) may be injected between fragments, so a ping is never stuck behind a large message; they must carry 125 bytes of payload or less and must never be fragmented themselves. A text message may split a UTF-8 character across fragments, but the reassembled message must be valid UTF-8.

The close frame's status code says why a connection ended. The common ones: **1000** normal closure, **1001** going away (server shutting down, tab closed), **1002** protocol error, **1009** message too big to process. **1006** means the connection closed abnormally without a close frame; it is reserved for applications to report and must never be sent on the wire.

**Animation: One text message in three fragments, with a ping in between**
1. The first fragment: FIN = 0 and opcode 0x1. The opcode fixes the type (text) for the whole message.
2. A ping (opcode 0x9) is a control frame, so it may be sent in the middle of the fragmented message. The browser answers with a pong right away.
3. Middle fragment: FIN = 0, opcode 0x0 (continuation). Fragments of one message must arrive in order and may not interleave with another message's fragments.
4. Final fragment: FIN = 1, opcode 0x0. Only now does the browser deliver one text message, the concatenation of all three payloads, and check that it is valid UTF-8.

On the server, each WebSocket is just a TCP socket. A single event loop with `epoll` (the prerequisite course) can wait on thousands of them, read whatever frames are ready, and write patches back without a thread per player. Real game servers add one more thing to that loop: a clock. That is the next lesson.

**Quiz:** A server receives a client frame whose MASK bit is 0. What does RFC 6455 require?
A. Close the connection, optionally with close code 1002 (protocol error)
B. Unmask it with a zero key and process it normally
C. Reply with a ping to ask the client to resend it masked
D. Accept it only if the connection is over TLS

*Answer:* A. Close the connection, optionally with close code 1002 (protocol error). Section 5.1: the server MUST close the connection on an unmasked client frame and MAY send close code 1002. Masking is required whether or not TLS is used, so TLS does not make it optional.

**Quiz:** Why does the server compute Sec-WebSocket-Accept from the client's key instead of sending any fixed token?
A. To encrypt the rest of the session with the derived key
B. To choose the masking key for server frames
C. To prove the response came from a server that understood the WebSocket handshake, not a cache or plain HTTP server
D. To compress later frames

*Answer:* C. To prove the response came from a server that understood the WebSocket handshake, not a cache or plain HTTP server. The accept value is SHA-1 of key plus a fixed GUID, base64-encoded. Only a server that parsed the WebSocket request can produce it, so a stale cached response or an unaware server cannot accidentally complete the handshake. It is not used for encryption or masking.

**Quiz:** A server wants to attach a 300-byte diagnostic payload to a ping. What does RFC 6455 allow?
A. Send it as a ping, since ping payloads have no limit
B. Fragment the ping into three 100-byte frames
C. Send it as a 300-byte text frame with FIN = 0
D. Not as a ping: control frames carry at most 125 bytes and cannot be fragmented, so send the data in a normal data message

*Answer:* D. Not as a ping: control frames carry at most 125 bytes and cannot be fragmented, so send the data in a normal data message. Section 5.5: all control frames MUST have a payload of 125 bytes or less and MUST NOT be fragmented. Larger data belongs in a text or binary message, which may itself be fragmented.

## Lesson 2: The authoritative server and its fixed tick

Rule one of competitive multiplayer: **don't trust the client**. If a client could say "I am at (20, 10)" or "I have 10000 health", a hacked client could walk through walls. So in an **authoritative server** design, clients send only *inputs* ("move right", "fire at angle 30"), the server runs the game simulation, and clients render the state the server sends back.

Gabriel Gambetta's *Fast-Paced Multiplayer* article series, a widely read online tutorial on these techniques, calls these *dumb clients*: privileged spectators of a game that happens on the server.

A server with many clients cannot re-simulate and broadcast every time any input arrives; that would burn CPU and bandwidth. Instead it **queues inputs** as they arrive and advances the world on a fixed **tick** (time step), say every 100 ms. Each tick applies all queued inputs, steps physics, then sends the new state to every client. The world updates at a predictable rate regardless of how many inputs came in.

**Animation: One server process: event loop plus tick**
1. Between ticks the loop just reads ready sockets and appends inputs to per-client queues. Nothing is simulated yet.
2. The tick fires on the clock, not on input arrival. It drains every queue and steps the world once.
3. Only properties that changed this tick are encoded and the same patch goes to every client. Clients never write world state directly.

```
TICK_MS = 100
next_tick = now_ms() + TICK_MS
while True:
    timeout = max(0, next_tick - now_ms())
    for fd, ev in epoll.poll(timeout / 1000):  # wake on I/O or tick
        for msg in read_frames(fd):
            queues[fd].append(msg)              # queue, don't simulate
    if now_ms() >= next_tick:
        for fd, q in queues.items():
            apply_inputs(world, players[fd], q); q.clear()
        step_physics(world, TICK_MS)
        broadcast(encode_changes(world))
        next_tick += TICK_MS
```
*Sketch of a tick loop on top of epoll (Python's select.epoll takes seconds). The poll timeout is the time left until the next tick.*

One case the sketch ignores: a tick that takes longer than `TICK_MS`. Then `next_tick` is already in the past when the tick ends, the poll timeout is 0, and the loop runs the missed ticks back to back with no limit. If ticks stay slow, it never catches up. Lesson 3 shows the standard fix, a fixed-timestep accumulator with a cap on catch-up steps, and how the client and server agree on which tick is "now".

The price is latency. Assume one-way latency 50 ms and a 100 ms tick. An input waits for the network (50 ms), then for the next tick (0 to 100 ms), then the result travels back (50 ms). Without any tricks, the player sees their own key press take effect 100 to 200 ms later, 150 ms on average for inputs pressed at random times. The average is 150 because a press is equally likely to land anywhere between two ticks, so its wait for the next tick is spread evenly from 0 to 100 ms, and the average of an even spread is its midpoint, half a tick: 50 ms. Add the two network trips: 50 + 50 + 50 = 150 ms.

**Animation: Two key presses, one-way 50 ms, tick every 100 ms**
1. Press A at t = 10. The input reaches the server at 60 ms, but the next tick is at 100 ms, so it waits 40 ms in the queue.
2. At the 100 ms tick the server applies A and broadcasts. The client sees A at 150 ms: 140 ms after the press.
3. Press B at t = 55. It arrives at 105 ms, just after a tick, waits 95 ms for the 200 ms tick, and appears at 250 ms: 195 ms of lag. Same network, very different feel.

$$
\text{input delay} \approx 2\,d_{\text{one-way}} + U(0, T_{\text{tick}}),\qquad \mathbb{E}[\text{delay}] = 2\,d + \tfrac{T}{2}
$$
*U(0, T) means a wait spread evenly between 0 and one tick, whose average is T/2. So the delay is two one-way trips plus, on average, half a tick. Simplified model: server processing and render time are ignored. With d = 50 ms, T = 100 ms the mean is 150 ms.*

**Animation: Average own-input delay without prediction**
1. At 50 ms one-way and a 100 ms tick, a dumb client waits 150 ms on average for its own input.
2. A faster tick only removes the T/2 term. At T = 20 ms the mean is still 110 ms because the 2d round trip dominates.
3. Client-side prediction (lesson 4) shows the player's own input immediately, so the felt delay for their own movement drops to about zero. Simplified: real clients still have a frame or two of render latency.

> **tip:** Real frameworks expose both rates. In Colyseus (an open-source multiplayer game server framework for Node.js, which this course uses as its running example), the optional game loop (`setTimestep`, formerly `setSimulationInterval`) defaults to 16.6 ms (60 per second) and `patchRate` defaults to 50 ms (20 patches per second): the world steps faster than it is sent. Sending less often than you simulate is a cheap bandwidth lever.

> **key:** An authoritative server makes the server state the only truth. Every latency trick in the next lessons changes only what the *client displays*; none of them lets a client decide the outcome.

**Quiz:** You raise the tick rate from 10 to 50 per second. One-way latency is 80 ms. Roughly how much does a dumb client's average own-input delay drop?
A. From about 210 ms to about 170 ms
B. From about 160 ms to about 32 ms
C. It does not change; only bandwidth changes
D. From about 210 ms to about 42 ms

*Answer:* A. From about 210 ms to about 170 ms. Mean delay is 2d + T/2. At T = 100 ms: 160 + 50 = 210 ms. At T = 20 ms: 160 + 10 = 170 ms. The round trip of 160 ms is untouched by tick rate, which is why prediction is needed.

**Quiz:** A client sends "my position is (20, 10)" every frame and the server copies it into the world. What is the core problem?
A. It uses too much bandwidth
B. The server cannot interpolate it
C. WebSocket frames cannot carry positions
D. The client is authoritative over its own position, so a modified client can teleport or move through walls

*Answer:* D. The client is authoritative over its own position, so a modified client can teleport or move through walls. Trusting client-reported state defeats the authoritative design. The client should send intents (move right) and the server should compute the resulting position and reject impossible moves.

## Lesson 3: The game clock: fixed timesteps and estimating server time

The tick loop in lesson 2 says "every 100 ms", but real machines never wake exactly on time. One frame takes 7 ms, the next 21 ms, the next 9 ms. If the simulation simply used each measured frame time as its time step, the same game would play differently on a fast and a slow machine.

Glenn Fiedler's article *Fix Your Timestep!* explains why: a physics step's result depends on the delta time (dt) passed in. Small changes alter the feel; large ones make springs explode, fast objects tunnel through walls and players fall through floors. The cure is to always step the simulation by the **same** dt, whatever the frame rate.

Fiedler (a game network programmer who writes the Gaffer On Games blog, cited throughout this course) flips the point of view: the renderer *produces* real time, and the simulation *consumes* it in fixed dt-sized steps. Each frame adds the elapsed real time to an **accumulator** (a running total of time not yet simulated). While the accumulator holds at least one dt, the loop takes a step and subtracts dt. Whatever is left, less than one step, is carried into the next frame instead of being thrown away.

If a step costs more real time than it simulates, the loop falls further behind every frame and takes ever more steps to catch up. Fiedler calls this the **spiral of death**. Fiedler's loop clamps a single frame's time at 0.25 s; the alternative the article gives is a cap on steps per frame, so the game visibly slows under load instead of spiralling.

**Animation: The accumulator loop at 60 Hz with frames of 7, 21 and 9 ms**
1. Frame 1 took 7 ms. The accumulator holds 7 ms, less than one 16.667 ms step, so no step runs.
2. With no step taken, the renderer draws 42% of the way from the previous state to the current one: alpha = 7 / 16.667 = 0.42.
3. Frame 2 took 21 ms. The accumulator reaches 28 ms, so exactly one fixed step runs and 11.333 ms carry over.
4. The remainder sets the blend: alpha = 11.333 / 16.667 = 0.68. Rendering lags the newest physics state by under one step, but moves smoothly.
5. Frame 3 took 9 ms: 11.333 + 9 = 20.333, one step, 3.667 left, alpha 0.22. Three uneven frames gave two identical 16.667 ms steps.
6. A 300 ms hitch (a disk stall, say) is clamped to 250 ms: 3.667 + 250 = 253.667, so 15 steps run and 3.667 ms carry over. The other 50 ms of real time is never simulated, instead of a spiral of ever longer catch-ups.

The last two lines are the **final touch** in Fiedler's article. Because the accumulator usually holds a remainder, the newest physics state is slightly ahead of render time. Rendering it directly makes motion stutter, so the loop keeps the previous state too and blends them with **alpha = accumulator / dt**, a number from 0 to 1. It is the same idea as entity interpolation in lesson 6: draw a point between two real states.

> **warn:** Lesson 2's server loop catches up with `next_tick += TICK_MS` and no limit: after a long stall it runs every missed tick back to back, which is the spiral of death on a busy server. Cap the steps per wake-up (the lab in lesson 11 uses 4) and drop the backlog when the cap is hit. Colyseus offers `setFixedTimestep(step, tickRate)`, which runs this accumulator loop for you; its docs warn that the variable-step `setTimestep` cannot be replayed deterministically.

A fixed step gives the game its own unit of time: the **tick number**. Tick k of a 30 Hz server is simulated time k x 33.3 ms, on every machine. So inputs, **snapshots** (the server's record of the world after a tick) and acknowledgements (messages saying what was received) name ticks, not wall-clock times: "input for tick 1205", "state after tick 1210". Colyseus passes a monotonic `ctx.tick` to each step, and Valve's Source engine stamps every client command with a `tick_count` that the server compares with its own `tickcount`. Only one question is left: which tick is the server on *right now*, as seen from the client?

The client cannot read the server's clock directly, but it can ask. It sends a time request (an application message, not lesson 1's ping frame, whose pong must echo the ping's payload) at its local time $t_0$; the server replies with its current time $t_s$; the reply arrives at local time $t_1$. The round trip time is $RTT = t_1 - t_0$. If the reply took half of it, the server's clock read $t_s + RTT/2$ at the moment of arrival, so the **offset** to add to the local clock is $t_s + RTT/2 - t_1$.

This is the Network Time Protocol (NTP) formula from RFC 5905 with the server's receive and send stamps equal. NTP itself is beyond this course (lamport-hybrid-logical-clocks, not a prerequisite, explains why clocks drift); here we only need one consequence: the estimate is wrong by half the difference between the two one-way delays, and that error can never exceed RTT/2.

$$
\theta = \tfrac{1}{2}\big[(T_2 - T_1) + (T_3 - T_4)\big], \quad \text{and with } T_2 = T_3 = t_s,\; T_1 = t_0,\; T_4 = t_1: \quad \theta = t_s + \tfrac{RTT}{2} - t_1
$$
*RFC 5905's offset with client send T1, server receive T2, server send T3 and client receive T4. A game server that stamps once has T2 = T3 = ts, which gives the simpler form.*

**Animation: Five clock samples (simulated true offset 5000 ms)**
1. A toy run: the server clock is exactly 5000 ms ahead, and each ping's two one-way delays differ (40 up and 60 down for sample 0). The client sees only these three times per sample.
2. RTT = received minus sent: 100, 70, 110, 120 and 92 ms. Sample 1 had the quietest network.
3. Offset = ts + RTT/2 minus received. Sample 0: 6040 + 50 - 1100 = 4990. The estimates range from 4970 to 5025 ms.
4. Errors against the true 5000: -10, -3, +25, -30, -1 ms, each equal to half of (up delay minus down delay). The slow, lopsided samples 2 and 3 are the worst.
5. NTP's clock filter sorts its last 8 samples by delay and uses the lowest-delay one: 4997 here. The median of all five is also 4997. Either rule rejects the 25 and 30 ms outliers.

Two more rules keep the estimate usable. **Smooth it**: when a new estimate differs from the current one, move part of the way toward it each update rather than jumping, much as NTP slews a clock instead of stepping it. **Never let estimated server time run backwards**: render time, interpolation and input stamps are all derived from it, and a backward jump would replay motion in reverse or stamp an input earlier than the one before it. Read local time from a monotonic clock (`performance.now()`, not `Date.now()`, which jumps when the system clock is set), and keep sampling, because the two clocks drift apart.

This clock is what the later lessons build on. Entity interpolation (lesson 6) renders at *estimated server time minus the buffer delay*, and lag compensation (also lesson 6) needs the instant the shooter saw, expressed on the server's timeline. Both are only as good as this clock estimate, which is why Colyseus syncs its client `room.clock` from the same acknowledgements its input system already sends.

The server has its own jitter problem. Inputs leave the client one per tick but arrive unevenly, because each packet's network delay varies (**jitter**), so the server keeps a small **input buffer** per client and consumes one input per tick. Colyseus' `defineInput` buffers up to 32 inputs per client by default and lets the step take one with `next()`. Lesson 2's sketch drained the whole queue each tick instead; Colyseus offers that too (`drain()`), but one input per tick is the fit when the client sends one input per tick. Each tick of buffering adds one tick of delay: 2 ticks at 30 Hz cost 66.7 ms.

**Predict:** A client sends one input per 33.3 ms tick. One input is delayed 20 ms by the network and the server keeps **no** input buffer. What happens on the server over the next two ticks?

*Answer:* The input misses its tick, so that tick runs with **no input** from this client, and the next tick finds **two**. The server must pick an idle policy for the empty tick: skip, synthesize a default, or hold the last input (Colyseus documents all three). The player stutters, and the client's prediction (lesson 4) disagrees with the server, causing a correction. A one-tick buffer absorbs a 20 ms late arrival at the cost of 33.3 ms of extra input delay.

> **key:** Simulate in fixed steps and name time in ticks. The client never knows server time exactly: it estimates an offset from pings, trusts the lowest-delay samples, smooths the estimate and never lets it go backwards.

**Quiz:** A client's pings give RTTs of 140, 60, 210 and 95 ms with offset estimates of 4930, 4988, 5061 and 4975 ms. Following NTP's clock filter, which estimate should it use?
A. The mean of all four, 4988.5 ms
B. The newest sample, 4975 ms
C. The sample with the largest RTT, since it averages more network time
D. The 60 ms sample, 4988 ms: its error is at most 30 ms

*Answer:* D. The 60 ms sample, 4988 ms: its error is at most 30 ms. The error of a sample is at most RTT/2, so the lowest-delay sample has the tightest bound: 60/2 = 30 ms. The 210 ms sample could be off by up to 105 ms. Averaging lets the noisy samples pull the result away.

**Quiz:** A 60 Hz simulation (dt = 16.667 ms) has 5 ms left in its accumulator when a 40 ms frame arrives. How many steps run, and what alpha is used to render?
A. 3 steps, alpha 0
B. 2 steps, alpha 0.3
C. 2 steps, alpha 0.70
D. 1 step, alpha 0.40

*Answer:* C. 2 steps, alpha 0.70. The accumulator becomes 45 ms. Two steps consume 33.333 ms, leaving 11.667 ms, and alpha = 11.667 / 16.667 = 0.70. Three steps would need 50 ms.

## Lesson 4: Client-side prediction and server reconciliation

Most inputs are valid and the movement rules are deterministic: if you are at x = 10 and press right, you end at x = 11. So the client can **predict**: apply its own input locally the instant it is pressed, and send the same input to the server. The player sees no delay, yet the server stays authoritative, because only the server's result affects what other players see.

Prediction alone breaks when several inputs are in flight. Setup for the rest of this lesson: one-way latency 100 ms (round trip 200 ms), the server applies each input as soon as it arrives (a simplification: with lesson 2's fixed tick an input waits in the queue for the next tick, and the ack then names the last input applied in that tick; the replay logic below is unchanged), and the client presses right 4 times, at t = 0, 50, 100 and 150 ms, each moving 1 unit. Locally the client is at x = 4 by t = 150. At t = 200 the first server reply arrives saying x = 1, because the server has only seen input #1 so far.

**Predict:** At t = 200 the client is showing x = 4 and receives the authoritative x = 1. If it simply snaps to the server value, what does the player see over the next 150 ms?

*Answer:* The character **jumps back to 1**, then creeps forward to 2, 3, 4 as replies for inputs #2 to #4 arrive at t = 250, 300 and 350. Each server message describes the world **in the past** (it only reflects inputs the server had seen), so blindly applying it rewinds the player. Players call this snapping back *rubber-banding*.

The fix is **server reconciliation**. The client tags each input with a sequence number and keeps a copy of every input not yet acknowledged, that is, not yet confirmed by the server as processed (an *ack* for short). Each server state includes the last input sequence it processed. On receipt, the client resets to the server state, discards acknowledged inputs, and **replays** the remaining ones on top. The result is the server's truth plus the client's still-unconfirmed intent.

**Animation: Four inputs in flight, round trip 200 ms**
1. t = 0 to 150: the client sends inputs #1 to #4 and predicts each locally. Its screen shows x = 4 at t = 150 without waiting.
2. t = 200: state x = 1, last processed #1 arrives. Client sets x = 1, drops #1, replays #2, #3, #4: x = 4. No visible change.
3. t = 250 and 300: x = 2 ack #2, then x = 3 ack #3. Each time the replay of the remaining inputs lands on 4 again.
4. t = 350: x = 4, ack #4. Nothing is left to replay; prediction and authority agree.

**Animation: Reconciliation, including a misprediction**
1. t = 200, normal case. Before: pending holds #1 to #4 and the screen shows 4. The message says x = 1, last processed #1.
2. Acknowledged input #1 is discarded. Three inputs remain unconfirmed.
3. Replaying #2, #3 and #4 brings x back to 4, matching what is on screen.
4. Variant: another player stepped onto x = 3 before input #3 reached the server, so the server blocked #3. At t = 300 it reports x = 2, last processed #3.
5. Only #4 is unacknowledged. Replaying it against the new world, where x = 3 is occupied, leaves x at 2.
6. The client had predicted 4, the truth is 2. This is a real misprediction, caused by another player the client could not foresee. The correction is visible.

> **warn:** Reconciliation does not prevent all corrections. With a single player and a deterministic simulation the replay always matches; with other players acting at the same time the server can legitimately disagree. Games usually smooth the correction over a few frames rather than snapping.

Prediction is for things whose outcome the client can safely guess. Gambetta's advice: you can play a hit effect immediately, but don't remove the enemy's health or kill them until the server says so, since the target may have healed in a message you have not received yet. The Colyseus tutorial series for Phaser (a JavaScript 2D game framework) takes the same path: linear interpolation of other players (lesson 6), then client-predicted input, then a fixed tick rate.

> **key:** Each server state is a statement about the past: "here is the world after your input #n". Reset to it, then replay inputs after #n. Sequence numbers are what make that subtraction possible.

**Quiz:** A client implements prediction but its server messages do not include the last processed input sequence. What symptom appears on a 200 ms round trip?
A. Other players stutter but the local player is smooth
B. The local player rubber-bands backward every time a server state arrives while inputs are in flight
C. Nothing; prediction alone is enough
D. The server rejects every input

*Answer:* B. The local player rubber-bands backward every time a server state arrives while inputs are in flight. Without an ack the client cannot tell which of its inputs the state already includes, so it either snaps to the stale server value (jumping back) or replays the wrong set. That is the jump in the predict block above.

**Quiz:** At t = 300 in the variant, the server reports x = 2 and last processed #3. Pending before filtering is [#3, #4]. What should the client do?
A. Keep showing 4 because its prediction is newer
B. Set x = 2, drop #3, replay #4 against the latest world
C. Set x = 2 and drop all pending inputs
D. Resend #3 and #4 to the server

*Answer:* B. Set x = 2, drop #3, replay #4 against the latest world. Inputs up to #3 are already reflected in x = 2, so #3 is dropped. #4 is still unconfirmed, so it is replayed on top of the authoritative state. Dropping #4 would lose a real input; resending would apply it twice.

## Lesson 5: Sending only inputs: deterministic lockstep and rollback netcode

Everything so far sends **state**: positions, health, the changed fields of each entity. Picture instead 8 players commanding 1500 archers. Sending every archer's position many times a second is expensive, yet the players themselves only click a few times a second.

**Deterministic lockstep** sends only the inputs. Every peer starts from the same state and runs the same simulation with the same inputs in the same order, so every peer computes the same world. Fiedler puts the payoff plainly: bandwidth is proportional to the size of the input, not the number of objects, so a simulation of one million objects needs the same bandwidth as one.

The classic account is *1500 Archers on a 28.8*, a published postmortem of a late-1990s real-time strategy (RTS) engine by its developers. The targets were 8 players, a 28.8 kbit/s modem and 15 frames per second on the minimum machine. A quick calculation had shown that sending each unit's x and y, status, action, facing and damage would cap the game at about 250 moving units, so every machine ran the same simulation and exchanged only the commands players issued.

To hide latency, a command issued in **communication turn** 1000 was scheduled to execute in turn 1002. Turns were typically 200 ms long, so while one turn executed, the next turn's commands were already received and acknowledged in the background.

**Animation: Commands run two communication turns after they are issued**
1. Turns are 200 ms. During turn 1000, player A clicks "attack" at t = 80 ms. The command is tagged for execution in turn 1002, not now.
2. The command travels to every peer and is acknowledged during turn 1001, while all machines keep simulating commands issued back in turn 999.
3. At the start of turn 1002 (t = 400) both peers execute it in the same turn, so the worlds stay identical. A felt 320 ms of command latency; the postmortem found 250 ms unnoticed and 250 to 500 ms very playable for RTS.

A worked comparison with the snapshot model. The cheapest update lesson 7 works out, a 16-bit quantized x and y plus 4 bytes of framing, costs 8 bytes per entity. For 1500 units sent once per 200 ms turn that is 1500 x 8 x 5 = 60,000 bytes per second, or 480 kbit/s: about 17 times what a 28.8 kbit/s modem carries, and 1.92 Mbit/s at 20 updates per second. The postmortem measured players issuing a command about every 1.5 to 2 seconds, with spikes of 3 to 4 per second in battles, so the input stream is tiny by comparison.

The same article describes **speed control**: each peer reported the frame rate it could sustain and its worst ping, and the host adjusted the turn length so it rose quickly when latency spiked and settled back slowly.

The price is **determinism**: given the same initial state and the same inputs, the result must be exactly the same, down to the bit. Fiedler stresses that close is not enough; a checksum of the whole state should match after every frame. The postmortem's team seeded and synchronized their random number generator and had to make every machine call it the same number of times; even a random terrain sound inside the simulation would desynchronize the game.

Floating point is the usual culprit. Fiedler's survey of the question, [Floating Point Determinism](https://gafferongames.com/post/floating_point_determinism/), concludes "yes, if": results can match across machines with the same compiled binary and CPU architecture, but different compilers, instruction sets, or even debug and release builds of the same code can give different answers. A compiler that reorders a sum is enough, as the script below shows.

```
import hashlib, struct

a, b, c = 0.1, 0.2, 0.3
left = (a + b) + c        # peer 1 adds in this order
right = a + (b + c)       # peer 2's compiler reassociated the sum
print(left, right, left == right)

def checksum(xs):          # what peers exchange to detect a desync
    return hashlib.sha1(struct.pack(f"<{len(xs)}d", *xs)).hexdigest()[:8]

print(checksum([left]), checksum([right]))

# output:
# 0.6000000000000001 0.6 False
# 4089604c d23b3b12
```
*Floating-point addition is not associative: two peers that add the same three numbers in a different order disagree in the last bit, and their state checksums differ completely.*

Peers detect a **desync** (state divergence) by exchanging checksums of their state. In the postmortem, any simulation that ran differently was tagged "out of sync" and the game stopped. The bugs were hard because tiny differences compound: a deer placed slightly differently foraged differently, and minutes later a villager missed with a spear. GGPO, discussed next, ships a *sync test* mode that runs a one-frame rollback every frame and compares checksums, to catch such bugs as soon as they are written.

> **warn:** Lockstep's weakness is waiting: a peer can only simulate a frame once it has every player's input for that frame. GGPO's documentation puts typical broadband one-way times at 5 to 150 ms, which is 1 to 9 frames at 60 frames per second of added input lag. Over TCP it also stalls on every loss; Fiedler shows hitches every few seconds at 100 ms and 1% loss, and fixes it by resending all unacknowledged inputs in every UDP packet (lesson 8) (inputs are tiny: 120 inputs of 6 bits is 90 bytes).

**Rollback netcode** removes that wait. GGPO, a library created in 2009 and open-sourced in 2019, built for fast-paced peer-to-peer games such as fighting games, calls it *speculative execution*. When a remote input has not arrived, GGPO predicts it (its input queue assumes the player will do the same thing they did last frame), runs the frame immediately and saves the game state. When the real input arrives and differs, it loads the saved state from before the wrong frame and resimulates every frame since with the corrected inputs, without rendering them, then carries on.

The game must therefore save, load and advance its state cheaply. GGPO keeps up to 8 frames of prediction (`GGPO_MAX_PREDICTION_FRAMES`); past that, `ggpo_add_local_input` returns `GGPO_ERRORCODE_PREDICTION_THRESHOLD` and the game must not advance that frame.

**Animation: A two-frame rollback (the remote input arrives 2 frames late)**
1. Frames 0 to 4 run on time. The remote inputs for frames 3 and 4 have not arrived, so they are guessed as +1 (the last input seen), and the state before each guessed frame is saved.
2. During frame 5 the real input for frame 3 arrives: -1, not the +1 that was guessed. Frames 3 and 4 were simulated wrongly.
3. Roll back: load the state saved before frame 3, then resimulate frames 3 and 4 with the real -1 (and -1 as the new guess for 4). This happens inside one frame and is not drawn.
4. Frame 5 then runs on the corrected state. The player sees the remote character snap to where it really is: a 2-frame correction instead of 2 frames of waiting on every input.

```
def step(state, local, remote):           # deterministic: same inputs, same result
    return (state[0] + local, state[1] + remote)

LAG = 2                                     # remote input arrives 2 frames late
remote_real = [1, 1, 1, -1, -1, -1, 0, 0]   # what the other player really pressed
local = [1] * 8
saved, used, state, confirmed = {}, {}, (0, 0), -1
for f in range(8):
    arrived = f - LAG                       # remote input for this frame just arrived
    if arrived >= 0:
        confirmed = arrived
        if used[arrived] != remote_real[arrived]:      # misprediction: roll back
            state = saved[arrived]
            for g in range(arrived, f):                 # resimulate, not rendered
                used[g] = remote_real[g] if g <= confirmed else remote_real[confirmed]
                saved[g] = state
                state = step(state, local[g], used[g])
            print(f"frame {f}: input for {arrived} was {remote_real[arrived]}, "
                  f"predicted wrong, rolled back {f - arrived} frames")
    saved[f] = state
    used[f] = remote_real[confirmed] if confirmed >= 0 else 0   # repeat last known
    state = step(state, local[f], used[f])
print("after frame 7:", state, "confirmed through frame", confirmed, "speculative:", [used[6], used[7]])

# output:
# frame 2: input for 0 was 1, predicted wrong, rolled back 2 frames
# frame 5: input for 3 was -1, predicted wrong, rolled back 2 frames
# after frame 7: (8, -2) confirmed through frame 5 speculative: [-1, -1]
```
*A toy rollback loop with a 2-frame input lag. The first rollback, at frame 2, corrects the startup guess of 0 for frames 0 and 1. Frames 6 and 7 are still speculative: their real remote input is 0, so another rollback will come when it arrives.*

GGPO combines the two approaches with a dial: a **frame delay** applied to local input, with speculative execution hiding whatever latency the delay does not cover. Its developer guide gives the arithmetic: with 1 frame of delay and a 4-frame transit time, rollbacks are around 4 - 1 = 3 frames. More delay means shorter rollbacks and fewer visible glitches (a 2-frame screen flash can vanish entirely inside a 3-frame rollback), but more input lag. The guide notes that in a fighting game most intermediate players notice more than 1 frame of delay, while board or puzzle games can use 4 or 5.

**Animation: Rollback length vs one-way latency at 60 frames per second**
1. Simplified model: transit frames = ceil(latency x 60 / 1000), rollback = transit minus frame delay. With 0 delay, 150 ms one-way means 9-frame rollbacks.
2. One frame of delay, the fighting-game choice: rollbacks shrink by one frame everywhere, and short links of 16 ms or less never roll back.
3. Four frames suits a puzzle game: 4 frames (67 ms) of input lag, but no rollbacks at all up to about 66 ms one-way.

When does each model fit? Lockstep suits RTS games: thousands of units, few inputs, and players who tolerate a few hundred milliseconds of command latency. Rollback suits two-player fighting games: frame-exact inputs and small states that can be saved and restored every frame. The authoritative snapshot model of lessons 2 to 4, 6 and 7 suits shooters with many players joining mid-match and untrusted clients. Peer-to-peer models also have to connect two players who sit behind home routers: a rendezvous server introduces them, hole punching (with STUN) tries to open a direct path, and a relay (TURN, or the platform's own) carries the traffic when that fails.

Lockstep has a security upside and downside. A tampered client simply goes out of sync, so cheating on state is hard; but every peer holds the entire world, so revealing hidden information locally (seeing through fog of war) stays possible, as the postmortem admits. Only a server that never sends hidden data can stop that (lesson 9).

> **key:** Lockstep and rollback send inputs, not state, and bet everything on determinism. Lockstep waits for inputs; rollback guesses them and repairs mistakes by restoring a saved state and resimulating.

**Quiz:** An RTS has 8 players and 2000 units; a shooter has 64 players who join and leave mid-match. Which pairing of network models fits best?
A. Snapshots for the RTS, lockstep for the shooter
B. Lockstep for the RTS, authoritative snapshots for the shooter
C. Rollback for both
D. Lockstep for both, since inputs are always smaller

*Answer:* B. Lockstep for the RTS, authoritative snapshots for the shooter. State for 2000 units is large while RTS inputs are rare, so lockstep wins there. A 64-player shooter with late joiners and untrusted clients needs an authoritative server sending state; lockstep would need every peer to replay the whole match and wait for the slowest of 64 players.

**Quiz:** A GGPO game uses 2 frames of local input delay, and packets take 6 frames to arrive. About how long are its rollbacks?
A. 0 frames: the delay hides it
B. 8 frames
C. 6 frames
D. About 4 frames

*Answer:* D. About 4 frames. GGPO's guide: rollback is roughly transit time minus frame delay, here 6 - 2 = 4 frames. Raising the delay to 6 would remove rollbacks but add 100 ms of input lag at 60 frames per second.

**Quiz:** A lockstep game stays in sync between two release builds but desyncs when one player runs a debug build. What is the most likely cause?
A. Packet loss on the debug machine
B. The debug build seeds the random number generator differently
C. Different floating-point code generation between debug and release builds
D. The debug build renders more frames per second

*Answer:* C. Different floating-point code generation between debug and release builds. Fiedler warns that even debug and release builds of the same code can produce different floating-point results because optimizations reorder operations. Frame rate alone does not matter if the simulation uses a fixed step.

## Lesson 6: Showing other players: interpolation and lag compensation

Prediction works for *your* character because you know your own inputs. You do not know other players' inputs, and the server only sends their positions once per patch, every 100 ms in our running example. Drawing each new position as it arrives makes everyone else teleport in 100 ms hops.

**Dead reckoning** extrapolates: keep moving the entity with its last known velocity until the next update corrects it. That works for things that cannot turn quickly, such as fast cars or ships. In a shooter, players stop and strafe (sidestep) instantly, so extrapolation is often wrong.

**Entity interpolation** instead renders other entities slightly **in the past**, between two **snapshots** that have already arrived (a snapshot is a server message recording each entity's state at one tick time). With snapshots at t = 900 and 1000, the client spends t = 1000 to 1100 replaying the movement from 900 to 1000. Everything shown is real server data, just 100 ms late.

To draw a point between two snapshots, the client computes **alpha**, the same kind of blend as lesson 3's render alpha: the fraction of the way render time has moved from the older snapshot's time to the newer one: alpha = (render time minus 900) / (1000 minus 900). The drawn position is the old x plus alpha times the gap from old x to new x: alpha 0 gives the old position, 1 the new one, 0.5 the midpoint.

**Animation: Interpolation buffer, render time = now minus 100 ms**
1. now = 1000. Snapshots for 900 (x = 10) and 1000 (x = 20) are in the buffer. Render time is 900, so the enemy is drawn at x = 10.
2. now = 1050, render time 950, halfway between the two snapshots: x = 10 + 0.5 x (20 - 10) = 15.
3. now = 1075: alpha = 0.75, x = 17.5. Smooth motion between real samples instead of a jump.
4. The 1100 snapshot (x = 24) arrives. now = 1150, render time 1050, interpolating 1000 to 1100: x = 22.
5. If the 1100 snapshot had been lost, at render time 1050 there would be nothing to interpolate toward. The buffer must be deeper than one interval to survive loss and jitter.

How much delay should the buffer add? Fiedler (lesson 3) gives a rule of thumb from his experiments: hold enough to survive **two lost packets in a row**, which at 2 to 5% loss worked out to about 3 send intervals, plus a frame or two for jitter (variation in how long each packet takes, so snapshots arrive unevenly spaced). At 10 snapshots per second that is 300 + 50 = 350 ms. Raising the send rate is the real cure: about 150 ms at 30 per second and 85 ms at 60 per second.

**Animation: Interpolation buffer delay vs snapshot send rate**
1. Fiedler's settings: 3 intervals plus about 50 ms of jitter allowance at 10 and 30 per second (Fiedler's 85 ms figure at 60 per second implies about 35 ms).
2. Buffering only 1 interval cuts delay to 150 ms at 10 per second, but a single lost snapshot then causes a visible hitch.
3. Delay falls as 1/rate, so the steep part is at low rates. Going from 10 to 30 snapshots per second saves 200 ms; going from 30 to 60 saves only 50 ms more on this curve (65 ms with Fiedler's measured 85 ms).

Interpolation creates a new problem: you now see enemies about 100 ms in the past. If you aim perfectly at an enemy's head on your screen and fire, the server's *present* has them somewhere else. An enemy running at 5 m/s has moved 0.5 m in those 100 ms.

**Lag compensation** fixes aiming. The client sends the shot with the time it was rendered, expressed on the server's timeline using the clock estimate from lesson 3 (in practice its estimate of the current server tick minus its interpolation delay), and the aim direction. Because the server keeps a short history of world states, it can **rewind** other players to where that client saw them at that moment, test the hit there, then apply the result in the present.

**Animation: Lag compensation: the server checks the shot in the shooter's past**
1. The shooter sees the target 100 ms in the past (interpolation) and fires at its head, tagging the shot with that render time.
2. The server rewinds the target to its recorded position at t = 950 and tests the ray there: hit. Then it restores the present.
3. The result is broadcast. The target may already have stepped behind a wall on their own screen and still take the hit: the accepted cost of the technique.

How far back may the server rewind, and whose clock does it trust? A history buffer needs one saved pose per entity per tick: keeping 1 s at 60 Hz is 60 poses per player, 3,840 for a 64-player match. Valve's Source SDK lag compensation code keeps a record per player for the last `sv_maxunlag` seconds (default 1.0, also the cap) and deletes older ones.

It does not simply trust the shooter's timestamp. The server computes the rewind from **its own** measurement of that client's latency plus the client's interpolation delay, clamps it to between 0 and `sv_maxunlag`, and uses the tick the client claims only if it lies within 200 ms of that estimate; otherwise it falls back to its own figure. Colyseus' lag compensation does the same kind of clamp: rewinds are limited to `[now - maxRewindMs, now]`, with `maxRewindMs` defaulting to 500, which its docs call an anti-spoof and clock-skew bound.

A worked case at 60 Hz. The server measures a shooter's latency at 80 ms and the client interpolates 100 ms behind, so it rewinds 180 ms, which is 180 / 16.667 = 10.8, about 11 ticks. If a modified client claims its shot was rendered 900 ms ago, hoping to hit a target that was exposed back then, the claim differs from the server's 180 ms estimate by 720 ms, more than 200 ms, so the Source logic ignores it and rewinds 180 ms. A Colyseus room would clamp the claim to 500 ms. Either way, a cheater cannot reach arbitrarily far into the past.

> **warn:** Interpolation is not prediction. It never invents a position: it only blends two snapshots the server really sent. The cost is that every remote entity is shown late by the buffer delay, which is why aiming needs lag compensation.

> **key:** The local player lives in the **present** (prediction); everyone else is shown in the **past** (interpolation); the server reconciles the two when it matters (lag compensation).

**Quiz:** Snapshots arrive at 20 per second and you buffer 3 intervals plus 50 ms of jitter allowance. What interpolation delay do other players get?
A. 50 ms
B. 100 ms
C. 200 ms
D. 350 ms

*Answer:* C. 200 ms. One interval at 20 per second is 50 ms. Three intervals is 150 ms, plus 50 ms of jitter allowance gives 200 ms. 350 ms is the figure for 10 per second.

**Quiz:** A racing game with heavy, fast cars shows remote cars stuttering. Which technique fits best before adding interpolation delay?
A. Dead reckoning from last known speed and heading, corrected by each update
B. Lag compensation
C. Server reconciliation of remote cars
D. Masking WebSocket frames

*Answer:* A. Dead reckoning from last known speed and heading, corrected by each update. A fast car cannot change direction instantly, so its position is predictable from speed and heading: the classic case for dead reckoning. Lag compensation is about hit tests; reconciliation applies to your own inputs.

**Quiz:** After adding lag compensation, players complain they get shot just after diving behind cover. What is happening?
A. The server is validating the shot against the shooter's slightly older view, where the target was still exposed
B. A bug in interpolation on the target's client
C. The target's prediction is wrong
D. TCP retransmission delayed the hit message

*Answer:* A. The server is validating the shot against the shooter's slightly older view, where the target was still exposed. This is the documented tradeoff: hits are judged in the shooter's past. Gambetta calls it somewhat unfair but the most agreeable option, since missing a shot that was dead-on from your own screen feels worse.

**Quiz:** A server rewinds by its own latency estimate plus the client's interpolation delay, capped at 1 s, and trusts the client's claimed tick only within 200 ms of that estimate. Its estimate for a player is 150 ms and the player claims 400 ms. How far does it rewind?
A. 400 ms, the client's claim
B. 1000 ms, the cap
C. 0 ms: the shot is rejected
D. 150 ms, its own estimate

*Answer:* D. 150 ms, its own estimate. The claim differs from the estimate by 250 ms, more than the 200 ms tolerance, so the server uses its own 150 ms. Within tolerance it would use the client's exact tick, which is more precise than a latency estimate.

## Lesson 7: Delta-encoded state, quantization and acked baselines

Every patch costs bytes per client. Sending the **whole** world each tick wastes most of them: the majority of entities did not change. **Delta encoding** sends only what changed relative to something the receiver already has.

Colyseus does this at property level. A Colyseus *room* is one running game session, and its state is declared as **Schema** classes with typed fields, such as a Player with x and y. Each object, such as one player, is a schema instance, and lists of them live in an ArraySchema or MapSchema. The server records which fields of which instances changed since the last patch, keeps only the latest value per field, and every `patchRate` interval encodes just those. Re-assigning a field to the value it already holds is not a change. Without per-client views, the patch is encoded once and the same buffer goes to everyone.

Colyseus documents the wire cost. Per changed instance: 1 byte to switch to it plus its `refId`, the number Colyseus gives each instance so the client knows which object a change belongs to (1 byte below 128, 2 below 256, more after that). Per changed field: 1 byte (the operation, meaning the kind of change, and the field index share it) plus the value. A position update of x and y therefore costs 2 + 2 x (1 + value bytes). The value size depends on the declared type: `t.number()` stores a non-integer in 5 bytes: a tag byte saying which number format follows, plus 4 bytes of float32 (9, a tag plus 8 bytes of float64, if float32 cannot hold it exactly). `t.float32()` takes 4, and a 16-bit `t.quantized()` takes 2. Quantizing means you declare a min and a max, and the value is stored as one of 65,536 evenly spaced steps in that range: 16 bits, at the cost of rounding to the nearest step.

A worked quantization example. Declare `t.quantized({ min: 0, max: 1000 })` for a coordinate in metres: 16 bits give 65,536 levels, so one step is 1000 / 65,535 = 0.01526 m, about **1.5 cm**, and rounding to the nearest step is off by at most half of that, 0.76 cm. For an on-screen position that is invisible; for a 10 km map the same 16 bits would give 15 cm steps, which is why the bounds should be as tight as the game allows. The Colyseus docs point out a second win: the quantized setter snaps a value to its step *before* comparing it, so a drift smaller than one step is not a change and costs no bytes at all.

**Animation: Bytes for one entity's x, y update (quantized)**
1. 2 bytes say which instance changed: a switch marker and its refId (small while fewer than 128 instances have ever been created).
2. Field x: 1 header byte (operation plus field index) and 2 value bytes for a 16-bit quantized float.
3. Field y the same way. Total 8 bytes. With float32 values it would be 12, with t.number() 14.

**Animation: 60 moving entities at 20 patches per second**
1. One client's download when all 60 entities move every patch: 14, 12 or 8 bytes x 60 x 20, in KB/s of 1024 bytes. Matches the Colyseus docs table.
2. Server upload for 16 clients receiving the same patch: 16 times as much. Field types matter at scale: 262.5 vs 150 KB/s.
3. Delta encoding's main win: if only 10 of the 60 entities moved, only they are encoded. Quantized, one client drops from 9.38 to 1.56 KB/s.

Fiedler's snapshot compression article shows the same idea at a lower level. The article's physics demo sent 901 cubes at 60 snapshots per second: about 17.37 Mbps uncompressed, against a 256 kbps target (under 1.5% of that). The biggest step was delta compression against a **baseline**: "snapshot 110 encoded relative to snapshot 100". Unchanged cubes cost almost nothing. The catch: the sender may only use a baseline the receiver has confirmed, so the receiver keeps sending acks of the latest snapshot it got.

The steps before delta compression are all **bound and quantize**, chosen by experiment. Fiedler's uncompressed cube was 321 bits: position and linear velocity as three 32-bit floats each, orientation as a 128-bit quaternion, plus one bit. Orientation then used **smallest three**: a unit quaternion's largest component can be rebuilt from the other three, which all lie within plus or minus 0.707, so it sends a 2-bit index plus three 9-bit values: 29 bits. Velocity was bounded to 32 m/s at 32 values per m/s (11 bits per axis, 33 bits), behind a 1-bit **at rest** flag that skips it for stationary cubes. Position was bounded to [-256, 255] m horizontally and [0, 32] m vertically at 512 values per metre, about 2 mm: 18 + 18 + 14 = 50 bits. Velocity was then dropped entirely (linear interpolation at 60 Hz looked as good), so a cube cost 50 + 29 + 1 = 80 bits, about 10 bytes.

Only then did delta encoding against acked baselines deliver the order-of-magnitude win, followed by small gains (sending indices of changed cubes, relative positions) that brought an idle scene to around 15 kbit/s.

**Animation: Fiedler's 901 cubes at 60 snapshots per second**
1. Computed from the article's bit counts, sending all 901 cubes every snapshot plus a 32-byte header: 17.37 Mbit/s uncompressed, matching the article. The target is 0.256.
2. Smallest-three orientation saves 99 bits per cube, over 5 Mbit/s as the article says; bounding velocity (160 bits for a moving cube), then dropping velocity and bounding position (80 bits), roughly halve it twice more.
3. Even fully quantized, sending every cube costs 4.34 Mbit/s, 17 times the target. Only delta compression, which stops sending unchanged cubes, closes that gap.

> **warn:** Delta against an *unacknowledged* baseline breaks on loss: if the receiver never got snapshot 100, it cannot decode snapshot 110. Over UDP (user datagram protocol: independent packets with no retransmission and no ordering, so any one can be lost) you need acked baselines. Over a WebSocket, TCP delivers every patch in order, so a patch of changes since the previous patch always applies cleanly, but that guarantee has a latency cost (lesson 8).

> **key:** Bandwidth is set by what changes, how it is encoded and how often it is sent: quantize to the precision the game needs, send only changes, and delta only against a state the receiver has confirmed.

**Quiz:** A Colyseus room has 200 entities and you call `sort()` on their ArraySchema every tick to keep a leaderboard ordered. Bandwidth spikes. Why?
A. Sorting changes refIds, which forces a full resync
B. Schemas cannot hold more than 63 entities
C. sort() marks every index as changed, so the whole array is re-sent every patch
D. Sorted arrays disable delta encoding for the whole room

*Answer:* C. sort() marks every index as changed, so the whole array is re-sent every patch. The Colyseus optimization docs: sort() re-sends every element because every index is marked changed. Sort a plain copy on the client, or sort a separate array of indexes, instead.

**Quiz:** A UDP sender delta-encodes snapshot 110 against snapshot 100, but the client never received 100. What design prevents this?
A. Always delta against the immediately previous snapshot
B. Send each snapshot twice
C. Use larger packets
D. Delta only against the most recent snapshot the receiver has acked, falling back to a known initial state

*Answer:* D. Delta only against the most recent snapshot the receiver has acked, falling back to a known initial state. Fiedler's scheme: the receiver acks the latest snapshot it has, and the sender encodes against the newest acked baseline. Before any ack, it encodes against the initial state both sides know.

**Quiz:** A racing game quantizes positions to 16 bits over a 0 to 4000 m track. What is the largest rounding error in a position coordinate?
A. About 3 cm
B. About 6 cm
C. About 0.8 cm
D. About 1.5 cm

*Answer:* A. About 3 cm. One step is 4000 / 65,535 = 6.1 cm, and rounding to the nearest step is off by at most half a step, about 3.05 cm. 6 cm is the full step; 0.8 cm is the 1000 m case.

## Lesson 8: Reliability on UDP: sequence numbers, ack bitfields and channels

Lesson 7 ended with a rule: over UDP, delta-encode only against a snapshot the receiver has acknowledged. But UDP has no acknowledgements at all. A datagram is sent once and either arrives or does not. So game networking libraries build their own small protocol on top, and they deliberately do *not* force all data through one ordered stream the way TCP does. First, why TCP itself is the wrong tool for snapshots.

WebSocket runs on **TCP**, a reliable, ordered byte stream. When a packet is lost, TCP holds back everything after it until the retransmission arrives: **head-of-line blocking**. Detecting loss takes at least a round trip: the sender learns of it from three duplicate acknowledgments (the receiver re-acknowledging its last in-order byte each time a later packet arrives), on modern stacks from selective acknowledgments and RACK-TLP timing, or, failing that, from a retransmission timeout. The resend then needs another one-way trip. Fiedler's example: at 125 ms ping (the round-trip time, RTT), roughly a fifth of a second stall at best, longer if the resend is lost or TCP backs off for congestion. Nagle's algorithm holds back small writes while earlier data is unacknowledged so they can go out together. Disabling it (`TCP_NODELAY`) does not help with this, because the stall comes from retransmission, not batching.

**Animation: Snapshot at 50 ms is lost. RTT 125 ms (one-way 62.5)**
1. 20 snapshots per second at 0, 50, 100, 150, 200 ms. The packet carrying snapshot 50 is dropped by the network.
2. Over UDP (or WebTransport datagrams, the browser's UDP-like option, below), each surviving snapshot is usable 62.5 ms after it was sent. The interpolation buffer skips the missing one.
3. Over TCP, the resend of s50 arrives about 237.5 ms (send + RTT + one-way, best case). s100 and s150 were already there but are held until then, so three snapshots land at once. Best case: TCP needs 3 duplicate ACKs or a timeout, so often longer.

Fiedler's alternative starts from a different goal: not "deliver every byte in order" but "tell the sender which packets arrived". Each packet carries a **sequence number** that increases by one per packet and is **never resent**. If data in a lost packet still matters, the application puts it in a *new* packet with a new sequence number.

The header in Fiedler's *Reliable Ordered Messages* article is a 16-bit `sequence`, a 16-bit `ack` (the newest sequence number received from the other side) and a 32-bit `ack_bits`: the lowest bit (bit 0) set means packet ack - 1 also arrived, the next bit ack - 2, and so on up to ack - 32. So every packet acknowledges 33 packets, and each acknowledgement is repeated in up to 32 later packets, which is why acks survive heavy loss without ever being resent.

**Animation: Decoding an 8-byte packet header**
1. Bytes 0 and 1 are the sequence: 0x03e8 = 1000, this packet's own number (big-endian here, a choice of this example).
2. Bytes 2 and 3 are ack: 0x01f4 = 500, the newest packet this sender has received from the other side. Packet 500 is acknowledged.
3. Bytes 4 to 7 are ack_bits = 0xfffffffe. Bit 0 stands for 500 - 1 = 499 and is clear; bits 1 to 31 cover 498 down to 468 and are all set.
4. So 32 packets are confirmed and 499 is not: either it was lost or every packet acking it was. If 499 held data that still matters, the sender re-sends that data in a new packet.

```
import struct

def sequence_greater_than(s1, s2):          # Fiedler's 16-bit rule
    return (s1 > s2 and s1 - s2 <= 32768) or (s1 < s2 and s2 - s1 > 32768)

hdr = bytes.fromhex("03e8 01f4 fffffffe".replace(" ", ""))
seq, ack, bits = struct.unpack(">HHI", hdr)  # big-endian, our choice
acked = [ack] + [(ack - n) % 65536 for n in range(1, 33) if bits >> (n - 1) & 1]
print("seq", seq, "ack", ack, "bits", hex(bits))
print("acked", len(acked), "packets:", acked[:3], "...", acked[-1])
print("missing in window:", [(ack - n) for n in range(1, 33) if not bits >> (n - 1) & 1])
print(sequence_greater_than(2, 65530), sequence_greater_than(65530, 2))
print(sequence_greater_than(0, 65535), sequence_greater_than(40000, 1))

# output:
# seq 1000 ack 500 bits 0xfffffffe
# acked 32 packets: [500, 498, 497] ... 468
# missing in window: [499]
# True False
# True False
```
*Decoding the header above, plus Fiedler's wraparound-safe comparison for 16-bit sequence numbers.*

Loss is inferred, not observed. Fiedler's rule: at 30 packets per second each ack is repeated about 30 times, so a packet not acked within about one second was almost certainly lost. An ack *proves* arrival, but a missing ack only *suggests* loss, so any data you resend needs its own message id for the receiver to discard duplicates.

**Wraparound**: a 16-bit sequence counts to 65535 and then wraps to 0; at 30 packets per second that takes about 36 minutes. Fiedler's `sequence_greater_than` treats two numbers within half the range (32768) as normally ordered, and two numbers further apart as wrapped, so 2 counts as newer than 65530.

**Quiz:** Using the half-range rule for 16-bit sequence numbers, which statement is true?
A. 40000 is newer than 1, because it is larger
B. 0 is older than 65535, because it is smaller
C. 1 is newer than 40000, because they are more than 32768 apart and so the smaller one wrapped
D. Two sequence numbers can never be compared after a wrap

*Answer:* C. 1 is newer than 40000, because they are more than 32768 apart and so the smaller one wrapped. 40000 - 1 = 39999 exceeds 32768, so the rule assumes the counter wrapped and the smaller value is the more recent. The script above prints False for 40000 newer than 1, and True for 0 newer than 65535.

The same bookkeeping measures the network. Store each packet's send time by sequence number; when its ack arrives, the difference is an RTT sample, smoothed by moving 10% of the way toward each new sample (an exponentially weighted moving average). Because UDP has no congestion control, Fiedler adds a deliberately simple one: send 256-byte packets 30 times a second (about 64 kbit/s) in *good* mode and 10 times a second (about 20 kbit/s) in *bad* mode, and switch to bad when RTT exceeds a threshold such as 250 ms.

Going back to good requires a quiet period t. If the link drops back to bad within 10 s, t doubles (up to 60 s); every 10 s spent in good mode halves it (down to 1 s). The asymmetry backs off fast and recovers cautiously.

**Channels** sit on top. Snapshots go unreliable: a lost one is superseded by the next. Chat, kills and other events need **reliable-ordered** delivery. In Fiedler's design each message gets an increasing id and waits in a send queue; every outgoing packet carries some of the unacknowledged messages (each one at most every 0.1 s), and a map from packet sequence to message ids turns packet acks into message acks. The receiver buffers out-of-order messages by id and hands them up in order.

Because packets are never held back, a lost reliable message delays only later messages on *its own* channel; snapshots in the same packets keep flowing. That is the property TCP cannot offer.

**Animation: A reliable message rides packets until one is acked**
1. Packet 101 carries snapshot 101 plus reliable message m7 ("player 3 joined"). It is lost.
2. 0.1 s later m7 is still unacked, so packet 104 carries it again next to the newest snapshot. Packets 102 and 103 carried snapshots only.
3. The client's next packet acks 104 (with 102 and 103 in ack_bits). The server maps packet 104 to m7 and removes it from the send queue. Snapshots never waited for m7.

So when is WebSocket the right choice? For turn-based games, collaborative editors, chat, live dashboards and token-streaming UIs, TCP's ordering is exactly what you want and a rare stall is acceptable. For fast action games, Fiedler argues time-critical snapshots should go over UDP, where a lost snapshot is simply skipped. In browsers, **WebTransport** (over HTTP/3, which runs on QUIC, a transport protocol built on UDP that carries many independent streams in one encrypted connection) offers both reliable streams and unreliable, UDP-like datagrams, and a loss on one QUIC stream does not block the others. A custom UDP protocol must also do its own security, since source addresses can be spoofed and nothing is encrypted: netcode.io, for example, hands each client a connect token from a web backend and encrypts and authenticates every packet, which QUIC and WebTransport do for you.

WebRTC data channels are a second browser option: created with `ordered: false` and `maxRetransmits: 0` (see [createDataChannel](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDataChannel)), a data channel sends messages unordered and without retransmission, like UDP (though it still runs over SCTP and DTLS with congestion control, and needs a signaling server plus ICE to connect two browsers). Either way, the reliability layer above is still yours to build.

> **key:** Acks tell the sender what arrived without ever waiting for a resend. Latency under loss is set by the transport: an ordered stream turns one lost packet into a stall for every later update.

**Quiz:** Your game streams 20 snapshots per second over WebSocket at 150 ms RTT on a lossy mobile link. Players see enemies freeze then jump. Which change addresses the root cause?
A. Enable TCP_NODELAY on the server
B. Move snapshots to an unreliable channel such as WebTransport datagrams, keeping reliable messages on a stream
C. Lower the patch rate to 5 per second
D. Switch from t.float32() to t.number()

*Answer:* B. Move snapshots to an unreliable channel such as WebTransport datagrams, keeping reliable messages on a stream. The freeze-then-burst pattern is head-of-line blocking: a lost packet holds back later snapshots until retransmission. TCP_NODELAY only disables Nagle batching. An unreliable channel lets newer snapshots through, and the interpolation buffer skips the gap.

**Quiz:** A packet arrives with ack = 200 and the lowest three bits of ack_bits equal to 1, 0, 1 (bit 0 first). Which of packets 199, 198 and 197 are confirmed?
A. All three
B. 199 and 197; 198 is not confirmed
C. Only 198
D. 197 and 198; 199 is not confirmed

*Answer:* B. 199 and 197; 198 is not confirmed. Bit n stands for ack - (n + 1) when numbered from 0: bit 0 is 199 (set), bit 1 is 198 (clear), bit 2 is 197 (set). 198 may have been lost, or its acks may all have been lost; the sender treats it as lost after about a second without an ack.

## Lesson 9: Interest management and packet budgets: only what each client needs

Lesson 7 priced one moving entity at 8 bytes per patch. If every client receives every player, each of N clients gets N updates per patch, so the server's total upload grows as $N^2$. At 20 patches per second: 100 players cost 100 x 100 x 8 x 20 = 1.6 MB/s (12.8 Mbit/s); 1000 players cost 160 MB/s (1.28 Gbit/s), more than a whole 1 Gbit/s network card, for position updates alone.

Most of that is waste. A player cannot see or affect most of the map. **Interest management** (also called area of interest, AOI) sends each client only the entities relevant to it.

**Animation: Server upload for position updates (8 bytes, 20 per second)**
1. Everyone sees everyone: upload = N x N x 8 x 20 bytes per second. Going from 100 to 1000 players multiplies it by 100, not 10.
2. If interest management caps each client at about 30 nearby entities (an assumed figure), upload is N x 30 x 8 x 20: linear in N. 1000 players need 38.4 Mbit/s instead of 1280.

The simplest AOI is a **spatial grid**. Split the map into square cells at least as wide as the view distance, and keep each entity in the cell that holds it. A client then receives the entities in its own cell and the 8 neighbouring cells, and nothing else. Finding them costs 9 cell lookups instead of a scan of every entity.

When an entity enters a client's view, the server sends its full state (the client has no baseline for it); when it leaves, the server sends a removal. Moving the player one cell changes which entities are in view, and only those changes cost extra bytes.

**Animation: A 5 by 6 grid: you receive your cell and its 8 neighbours**
1. You stand in row 2, column 2. The 3 by 3 block around you is your area of interest. Entities A and C are inside it and are sent; B and D are not.
2. You move one cell right, to column 3. B now enters the view: the server sends B's full state. C leaves: the server sends a removal. A stays and keeps getting normal deltas.
3. D, two cells away in the corner, was never sent. A modified client cannot draw an enemy it has never received, which is why interest management doubles as an anti-cheat measure.

Colyseus implements per-client visibility with [StateView](https://docs.colyseus.io/state/view). You assign `client.view = new StateView()`, tag fields or collections with `.view()`, and `add()` or `remove()` schema instances per client; area-based data is one of the documented uses. The optimization docs list the costs. A single `.view()` field anywhere changes the cost model for the whole room: lesson 7's encode-once patch becomes encoding per client. Clients that see the same slice should share one StateView, since the encoded buffer is cached per view. And re-adding an instance re-sends all its fields, so an AOI radius needs hysteresis (a larger radius to leave than to enter) or entities near the edge will flicker in and out, each time at full price. The docs also warn that StateView is not yet optimized for large datasets.

```
import { StateView } from "@colyseus/schema";

// state: players is a map tagged with .view(), so each client
// sees only the players its own StateView contains
onJoin(client) {
  client.view = new StateView();
  client.view.add(this.state.players.get(client.sessionId));
}

updateViews() {                       // once per tick, after the step
  for (const client of this.clients) {
    const me = this.state.players.get(client.sessionId);
    for (const [id, other] of this.state.players) {
      if (other === me) continue;
      const d = Math.hypot(other.x - me.x, other.y - me.y);
      const seen = client.view.has(other);
      if (!seen && d < ENTER_RADIUS) client.view.add(other);    // enter: full state
      else if (seen && d > LEAVE_RADIUS) client.view.remove(other);
    }
  }
}
```
*Sketch of radius-based interest management with Colyseus StateView (not run here). ENTER_RADIUS is smaller than LEAVE_RADIUS to give the hysteresis the docs recommend.*

AOI decides *who* may receive an entity; a **packet budget** decides *how much* fits now. Fiedler's state synchronization demo caps each packet at 64 state updates while 901 cubes exist, sized to a 256 kbit/s target, and fills it with a **priority accumulator**: one number per object, kept from frame to frame. Each frame, every object's current priority is *added* to its accumulator; objects are sorted by accumulator and the ones that fit are sent, and only those reset to zero. Objects that did not fit keep their total and rise in the queue.

Fiedler's priorities were 1,000,000 for the player's own cube (always sent), 100 for cubes being interacted with and 1 for cubes at rest. Sorting by current priority alone would never send a resting cube while anything else moved; the accumulator guarantees every object is eventually sent.

**Animation: Priority accumulator: 4 objects, room for 2 per packet**
1. Toy numbers (not Fiedler's): P is the player (priority 10), A is moving (3), B and C are at rest (1). Frame 1 adds priorities: 10, 3, 1, 1. P and A are sent and reset.
2. Frames 2 and 3 repeat that, while B and C quietly accumulate: after frame 3 they hold 3 each, tied with A (ties go to list order, so A still wins).
3. Frame 4: B and C reach 4, above A's 3. P and B are sent. A keeps its 3 and C its 4.
4. Frame 5: A climbs to 6 and is sent; C reaches 5 and waits. Frame 6: C reaches 6, beats A's 3 and is sent. Every object got through within 6 frames, and higher-priority objects more often.

The budget can move with the network: if the congestion avoidance from lesson 8 drops to its bad mode, shrink the budget and the accumulator automatically spends the smaller space on the most important objects. Fiedler adds one refinement worth copying: an object that has just come to rest gets a temporary priority boost until a packet carrying its final position is acked, so its resting place is not lost to a single dropped packet.

> **warn:** Interest management is only an anti-cheat measure if the visibility test runs on the server with server data. Make it slightly generous (send enemies a little before they can be seen), or they pop into view late, especially with interpolation delay. And remember lag compensation (lesson 6) still needs history for every entity, visible or not.

> **key:** Send each client only what it can use (area of interest), then spend a fixed per-packet budget on the most important of those (priority accumulator). Bandwidth then grows with what a player can see, not with the size of the world.

**Quiz:** A battle royale server has 200 players who all see each other, with 8-byte updates at 20 patches per second. What is the server's total upload for positions?
A. About 0.26 Mbit/s
B. About 2.6 Mbit/s
C. About 51 Mbit/s
D. About 512 Mbit/s

*Answer:* C. About 51 Mbit/s. 200 x 200 x 8 x 20 = 6,400,000 bytes per second, which is 51.2 Mbit/s. 0.26 Mbit/s would be the cost of only 200 updates per patch, as if each client saw a single player; 512 Mbit/s counts ten times too much.

**Quiz:** A developer replaces the priority accumulator with "each frame, send the 64 objects with the highest current priority". What goes wrong?
A. Bandwidth exceeds the budget
B. Low-priority objects can starve: a resting object may never be sent while 64 higher-priority ones exist
C. High-priority objects are sent less often
D. Nothing; the two rules are equivalent

*Answer:* B. Low-priority objects can starve: a resting object may never be sent while 64 higher-priority ones exist. Without accumulation, priorities do not grow while an object waits, so the same top 64 win every frame. The accumulator lets waiting objects build up priority until they win a slot.

**Quiz:** A Colyseus room adds one `.view()` field to hide each player's inventory from others. CPU use per patch jumps. Why?
A. StateView disables delta encoding
B. Hidden fields are sent anyway and filtered on the client
C. The room must now store a copy of the state per client
D. With any view field the patch is encoded per client (or per view) instead of once for everyone

*Answer:* D. With any view field the patch is encoded per client (or per view) instead of once for everyone. The optimization docs: without views the server encodes the patch once and sends the same buffer to every client; a single .view() field anywhere makes encoding per view. Sharing one StateView between clients that see the same slice caches the encoded buffer.

## Lesson 10: Running WebSocket servers in production

A tiny example first. A server sends a 2 KB patch 20 times a second, 40 KB/s, to a phone whose link only drains 30 KB/s. TCP will not drop anything, so the extra 10 KB/s piles up in the server's socket buffers. After 10 seconds 100 KB is queued, and the newest patch waits behind it: the player now sees the world about 100 / 30 = 3.3 s late, and it keeps getting worse. Nothing crashed, yet the game is unplayable for that player, and the server is spending memory on data that is already stale.

This is the **slow consumer** problem, and the fix is **backpressure**: noticing that a receiver cannot keep up and changing what you send. The prerequisite epoll-event-loops course stopped reading from a client whose output buffer passed a high-water mark; for game state there is a better option, because newer state makes older state worthless.

**Animation: How stale the newest patch is when a client cannot keep up**
1. Simplified model: queued bytes grow at (send - drain) per second, and the newest patch waits queued / drain seconds. At 40 vs 30 KB/s that is 3.3 s after 10 s and 10 s after 30 s.
2. Coalescing keeps at most one 2 KB message in flight, so the newest state is always about 2 / 30 = 0.07 s old, however long the link stays slow. That holds only if the kernel's own send buffer is kept small too, with a socket option such as SO_SNDBUF or TCP_NOTSENT_LOWAT, or stale patches still queue below the application.
3. When the link recovers (drain 50 KB/s), the queued curve stops at zero: nothing is wrong. The danger is only the slow phase.

For **game state**, never queue stale snapshots: newer state supersedes older state. Skip patches while the socket is backed up and send the latest state once it drains. With delta patches that needs care, because the client must still apply changes in order: either send a full state after skipping, or a delta against what the client last received. In Node, `socket.write()` returns false once the stream's buffer is full, `writableNeedDrain` reports it, and the [`'drain'` event](https://nodejs.org/api/stream.html#event-drain) says when to resume.

In the browser the same information is [`WebSocket.bufferedAmount`](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket/bufferedAmount): bytes queued by `send()` but not yet transmitted. MDN notes it does not reset when the connection closes, so a client that keeps calling `send()` on a dead socket sees it climb. Clients that stay behind for too long should be disconnected.

```
// Node server: never queue stale game state behind a slow socket
function sendPatch(client, buildPatch) {
  if (client.sock.writableNeedDrain) {   // write buffer past highWaterMark
    client.dirty = true;                 // remember that something changed
    return;                              // and skip this patch
  }
  const msg = client.dirty
    ? buildFullState(client)             // missed patches: resync in one message
    : buildPatch(client);
  client.dirty = false;
  client.sock.write(msg);
}
// sock.write() returns false once its buffer passes the highWaterMark;
// 'drain' fires when writing can resume.
```
*Sketch of patch coalescing for one client over a Node socket (not run here). The lab in lesson 11 writes unconditionally, which is fine on 127.0.0.1.*

**Liveness.** A TCP connection can die silently: the README of [ws](https://github.com/websockets/ws), the Node.js WebSocket library that Colyseus' transport is built on, gives pulling the network cable as the example, after which neither side learns anything until it next sends. So servers ping. The README's heartbeat pings every client every 30 s and terminates any that did not answer the previous ping; Colyseus' [WebSocket transport](https://docs.colyseus.io/server/transport/ws) defaults to a ping every 3000 ms and disconnects after 2 unanswered pings.

Pings also keep proxies happy. nginx's [WebSocket proxying docs](https://nginx.org/en/docs/http/websocket.html) state that by default the connection is closed if the proxied server sends nothing for 60 seconds; you can raise `proxy_read_timeout` or, as the docs suggest, have the server send periodic ping frames. A turn-based game or a quiet chat room hits this limit easily.

**Reconnect and resync.** Mobile clients drop constantly: network switches, tunnels, app switches. Colyseus separates an unexpected drop from a deliberate leave. In `onDrop` (any non-consented close, such as abnormal closure 1006, which lesson 1 noted is never sent on the wire) the room can call `allowReconnection(client, 30)` to hold the player's seat for 30 seconds; the client SDK retries with exponential backoff, or rejoins later with a stored reconnection token. On success the server sends a **full state snapshot**, because the client missed an unknown number of patches, and the session id, auth data and StateView are preserved while the token is new. If the window expires, `onLeave` runs and the seat is freed. See the [Colyseus reconnection docs](https://docs.colyseus.io/room/reconnection).

**Animation: Dropping and rejoining a room**
1. Patches flow normally, then the phone switches from Wi-Fi to cellular and the TCP connection dies without a close frame.
2. The server sees an abnormal closure (1006: no close frame) and calls onDrop. It marks the player disconnected and holds the seat for 30 s.
3. The client retries with backoff on the new network, presenting its reconnection token.
4. The server accepts, sends the full current state rather than the patches the client missed, and normal patches resume. A fresh token is issued for the next drop.

**Scaling out.** A room's state lives in one process's memory, so every player of that room must connect to that same process. Colyseus' scalability docs spell this out: each room belongs to one process, and clients connect directly to the process that created it. Joining takes two requests: any process can reserve a seat, coordinating through a shared Presence and Driver (Redis, via pub/sub), and then the client opens its WebSocket to the room's own public address. A round-robin load balancer may route the first request, never the second: that is **sticky routing** for games.

Capacity, from lesson 7: a 16-player room with 60 quantized moving entities at 20 patches per second uploads 150 KB/s. A 1 Gbit/s network card carries 125,000,000 B/s, so bandwidth allows about 813 such rooms (about 13,000 players). If one room's tick costs 2 ms of CPU (an assumed figure: measure yours), 20 ticks per second use 4% of a core, so a core holds 25 rooms at 100% or about 12 with 50% headroom. A 16-core machine then runs about 200 rooms: CPU, not bandwidth, sets the limit.

**Compression.** permessage-deflate ([RFC 7692](https://www.rfc-editor.org/rfc/rfc7692)) is negotiated during the handshake and compresses each message with DEFLATE, marking compressed messages with the RSV1 header bit. Endpoints may keep the LZ77 sliding window (up to $2^{15}$ bytes, 32 KiB) between messages, *context takeover*, for a better ratio, or negotiate `no_context_takeover` to save memory. zlib's [zconf.h](https://github.com/madler/zlib/blob/develop/zconf.h) puts default deflate memory at 256 KB plus 32 KB for inflate, per connection with a retained context: roughly 2.7 GiB for 10,000 connections.

The ws README calls the extension a significant overhead in performance and memory and leaves it disabled on the server by default; Colyseus also defaults `perMessageDeflate` to false. The measurement below shows why: it shrinks verbose JSON a lot and dense binary patches not at all. RFC 7692 also warns about combining history-based compression with encryption (the CRIME attack: an attacker who can inject text next to a secret learns it from the compressed size).

```
import json, random, struct, zlib
random.seed(1)
N, PATCHES = 60, 100
pos = [[random.uniform(0, 1000), random.uniform(0, 1000)] for _ in range(N)]
q = lambda v: round(min(max(v, 0), 1000) / 1000 * 65535)   # 16-bit, 0..1000 m

def patches():
    for _ in range(PATCHES):
        for p in pos: p[0] += random.uniform(-1, 1); p[1] += random.uniform(-1, 1)
        js = json.dumps([{"id": i, "x": round(x, 2), "y": round(y, 2)} for i, (x, y) in enumerate(pos)]).encode()
        bi = b"".join(struct.pack(">BHH", i, q(x), q(y)) for i, (x, y) in enumerate(pos))
        yield js, bi

def deflate(msgs, takeover):
    total, c = 0, None
    for m in msgs:
        if c is None or not takeover:
            c = zlib.compressobj(6, zlib.DEFLATED, -15)  # raw deflate, 32 KiB window
        out = c.compress(m) + c.flush(zlib.Z_SYNC_FLUSH)
        total += len(out) - 4                          # RFC 7692 strips 00 00 ff ff
    return total / len(msgs)

js, bi = zip(*patches())
for name, msgs in (("json", js), ("binary", bi)):
    raw = sum(map(len, msgs)) / len(msgs)
    print(f"{name:6} raw {raw:7.1f} B  deflate fresh {deflate(msgs, False):7.1f} B"
          f"  with context takeover {deflate(msgs, True):7.1f} B")

# output:
# json   raw  2244.2 B  deflate fresh   673.7 B  with context takeover   475.7 B
# binary raw   300.0 B  deflate fresh   306.0 B  with context takeover   301.9 B
```
*60 entities over 100 patches: deflate cuts JSON to 30% (fresh context) or 21% (context takeover) of its size, while 5-byte binary records grow slightly. Run with Python 3 zlib.*

**Security.** RFC 6455 section 10.2: a server meant only for certain sites SHOULD check the `Origin` header in the handshake and answer 403 Forbidden for unexpected origins. That stops a script on someone else's web page from opening a WebSocket to your server inside a logged-in user's browser, where cookies would be attached automatically. Origin is not authentication, though: section 10.1 notes that non-browser clients can send any Origin they like. So authenticate in the handshake (a token or session checked before upgrading), cap message sizes (Colyseus' default `maxPayload` is 4096 bytes), rate-limit, and validate every input. The Colyseus input docs give concrete cases: an int8 movement axis arriving as 127 is a speed hack, and a float arriving as NaN can poison every calculation it touches.

Two pointers to finish. Non-game real-time apps such as collaborative editors face a different problem, merging concurrent edits rather than simulating, and use CRDTs (conflict-free replicated data types, whose concurrent updates merge to the same result) or operational transformation; the consistency-models course introduces CRDTs. And WebSockets need not use their own TCP connection: [RFC 8441](https://www.rfc-editor.org/rfc/rfc8441) runs one over a single stream of an HTTP/2 connection using Extended CONNECT, and [RFC 9220](https://www.rfc-editor.org/rfc/rfc9220) does the same over HTTP/3. Event loops for many sockets are covered in the prerequisite epoll-event-loops course, and measuring latency percentiles correctly in tail-latency-coordinated-omission.

> **warn:** A server that buffers without limit for slow clients turns one bad phone connection into rising memory for everyone. Bound per-client queues (including the kernel's send buffer), coalesce state, and disconnect clients that stay behind.

> **key:** Production WebSocket servers live on four habits: coalesce state instead of queueing it, ping to detect dead peers and keep proxies open, give dropped players a bounded window and a full resync, and route every player of a room to the one process that owns it.

**Quiz:** A turn-based game behind nginx loses connections whenever both players think for more than a minute. What is the cleanest fix?
A. Enable permessage-deflate
B. Send each move twice
C. Have the server send WebSocket pings more often than every 60 s (or raise proxy_read_timeout)
D. Switch to WebTransport datagrams

*Answer:* C. Have the server send WebSocket pings more often than every 60 s (or raise proxy_read_timeout). nginx closes a proxied WebSocket that carries no data for 60 s by default. Periodic pings reset that timer, as the nginx docs suggest; raising proxy_read_timeout also works. Compression and duplicate moves do nothing for an idle link.

**Quiz:** A spectator on a slow link falls 5 seconds behind live action in a state-sync game. Which response is best?
A. Queue every patch so none is lost
B. Skip patches while the socket is backed up, then send the latest full state
C. Increase the server's TCP send buffer
D. Lower the patch rate for every client in the room

*Answer:* B. Skip patches while the socket is backed up, then send the latest full state. State supersedes state, so old patches are worthless; skipping and resyncing keeps the newest view fresh. A bigger buffer only lets the backlog (and the delay) grow larger, and slowing everyone punishes healthy clients.

**Quiz:** A WebSocket game server checks that `Origin` is its own site and otherwise rejects the handshake. What does this protect against?
A. All cheating clients
B. Packet sniffing on public Wi-Fi
C. Replay of old WebSocket frames
D. Other websites' scripts opening sockets from a victim's browser; it does not stop custom clients, which can send any Origin

*Answer:* D. Other websites' scripts opening sockets from a victim's browser; it does not stop custom clients, which can send any Origin. RFC 6455 section 10.2 describes Origin checks against untrusted scripts running in a trusted browser. Section 10.1 warns that non-browser clients can fake Origin, so authentication and input validation are still required. TLS (wss://) is what protects against sniffing.

## Lesson 11: Lab: build a tiny game server and break it with latency and loss

Time to see the course's effects with your own eyes. You will build, with no libraries, a WebSocket server with a 20 Hz authoritative tick, plus two clients: a **mover** that presses "right" at random moments and an **observer** that draws the mover. Both clients sit behind a fake network layer with a configurable one-way delay D, jitter J and loss rate. Everything runs on 127.0.0.1 with Node.js 22, which has a built-in WebSocket client.

All numbers below come from real 15-second runs. Your means will differ by a few milliseconds, and counts (backward moves, starved frames, bursts) by tens of percent from run to run, since press times, jitter and loss are random.

```
// server.mjs: a minimal WebSocket game server (node:http upgrade, no libraries)
import http from 'node:http';
import crypto from 'node:crypto';
const GUID = '258EAFA5-E914-47DA-95CA-C5AB0DC85B11';
export const clients = new Map();
let nextId = 0;
export function send(c, obj) {            // server frames: FIN + text, unmasked
  const p = Buffer.from(JSON.stringify(obj));
  const h = p.length < 126 ? [0x81, p.length] : [0x81, 126, p.length >> 8, p.length & 255];
  c.sock.write(Buffer.concat([Buffer.from(h), p]));
  return p.length;
}
```
*server.mjs, part 1: the server's frame writer. Payloads under 126 bytes use the 2-byte header; longer ones add a 16-bit length (lesson 1).*

```
const srv = http.createServer().listen(8765, '127.0.0.1');
srv.on('upgrade', (req, sock) => {
  const accept = crypto.createHash('sha1')
    .update(req.headers['sec-websocket-key'] + GUID).digest('base64');
  sock.write('HTTP/1.1 101 Switching Protocols\r\nUpgrade: websocket\r\n' +
    'Connection: Upgrade\r\nSec-WebSocket-Accept: ' + accept + '\r\n\r\n');
  sock.setNoDelay(true);
  const id = nextId++, c = { sock, x: 0, ack: 0, q: [], buf: Buffer.alloc(0) };
  clients.set(id, c);
  send(c, { hello: id });
  sock.on('data', d => {                  // client frames: small, always masked
    c.buf = Buffer.concat([c.buf, d]);
    while (c.buf.length >= 6) {
      const op = c.buf[0] & 15, len = c.buf[1] & 127;
      if (c.buf.length < 6 + len) break;
      const key = c.buf.subarray(2, 6);
      const p = Buffer.from(c.buf.subarray(6, 6 + len).map((b, i) => b ^ key[i % 4]));
      c.buf = c.buf.subarray(6 + len);
      if (op === 0x8) return sock.end();
      if (op === 0x1) c.q.push(JSON.parse(p));  // queue the input, do not simulate
    }
  });
  sock.on('close', () => clients.delete(id)).on('error', () => clients.delete(id));
});
export function close() { srv.close(); for (const c of clients.values()) c.sock.destroy(); }
```
*server.mjs, part 2: the upgrade handshake with Sec-WebSocket-Accept, and a frame reader that unmasks client frames and queues inputs instead of simulating them (lesson 2). It assumes small, unfragmented client frames.*

```
// tick.mjs: fixed 20 Hz tick with a catch-up clamp, broadcasting full state
import { clients, send, close } from './server.mjs';
const TICK = 50, MAX_STEPS = 4;
let tick = 0, next = performance.now(), patches = 0, bytes = 0;
function loop() {
  const now = performance.now();
  let steps = 0;
  while (now >= next && steps < MAX_STEPS) {      // consume elapsed time in fixed steps
    next += TICK; steps++; tick++;
    for (const c of clients.values()) {
      for (const i of c.q) { c.x += i.dx; c.ack = i.seq; }   // ack = last input applied
      c.q.length = 0;
    }
    const st = { tick, p: [...clients].map(([id, c]) => ({ id, x: c.x, ack: c.ack })) };
    for (const c of clients.values()) { bytes += send(c, st); patches++; }
  }
  if (steps === MAX_STEPS) next = now;            // fell far behind: drop the backlog
  timer = setTimeout(loop, Math.max(0, next - performance.now()));
}
let timer = setTimeout(loop, 0);
export function stop() {
  clearTimeout(timer); close();
  return { ticks: tick, avgPatchBytes: +(bytes / patches).toFixed(1) };
}
```
*tick.mjs: the authoritative loop. It consumes elapsed time in fixed 50 ms steps, caps catch-up at 4 steps (lesson 3), acks the last input applied, and broadcasts the full state as JSON.*

```
// net.mjs: a WebSocket client behind a fake network (one-way delay D, jitter J, loss)
const D = +(process.env.D ?? 50), J = +(process.env.J ?? 0), LOSS = +(process.env.LOSS ?? 0);
function orderedPipe() {                  // delivers in send order, like TCP
  const q = []; let last = 0, armed = false;
  const drain = () => {
    while (q.length && q[0].t <= performance.now()) q.shift().fn();
    armed = q.length > 0;
    if (armed) setTimeout(drain, q[0].t - performance.now());
  };
  return fn => {
    let t = performance.now() + D + Math.random() * J;
    if (Math.random() < LOSS) t += 2 * D; // lost: resend arrives one RTT later (best case)
    t = Math.max(t, last); last = t;      // later messages wait behind it
    q.push({ t, fn });
    if (!armed) { armed = true; setTimeout(drain, t - performance.now()); }
  };
}
export function connect(onState) {
  const ws = new WebSocket('ws://127.0.0.1:8765');
  const up = orderedPipe(), down = orderedPipe();
  const me = { id: -1, ws, send: o => up(() => ws.readyState === 1 && ws.send(JSON.stringify(o))) };
  ws.onmessage = ev => down(() => {
    const m = JSON.parse(ev.data);
    if ('hello' in m) me.id = m.hello; else onState(m);
  });
  return new Promise(r => ws.onopen = () => r(me));
}
```
*net.mjs: the fake network. Messages keep their order like TCP; a "lost" message is delivered one RTT late (a best-case retransmission, lesson 8) and everything behind it waits.*

```
// lab.mjs: one moving player and one observer, both behind the fake network
import { stop } from './tick.mjs';
import { connect } from './net.mjs';
const RUN_MS = +(process.env.RUN ?? 15000), BUF = +(process.env.BUF ?? 100), TICK = 50;
let seq = 0, predicted = 0, naive = 0, snapBacks = 0, reconBacks = 0;
const pending = [], pressedAt = new Map(), delays = [];
const mover = await connect(st => {
  const s = st.p.find(p => p.id === mover.id); if (!s) return;
  for (const [q, t] of pressedAt) if (q <= s.ack) { delays.push(performance.now() - t); pressedAt.delete(q); }
  if (s.x < naive) snapBacks++;           // prediction without reconciliation: snap to server
  naive = s.x;
  while (pending.length && pending[0].seq <= s.ack) pending.shift();
  const before = predicted;               // reconciliation: server x plus unacked replays
  predicted = s.x + pending.reduce((a, i) => a + i.dx, 0);
  if (predicted < before) reconBacks++;
});
(function press() {                        // key presses at random gaps of 80 to 160 ms
  const i = { seq: ++seq, dx: 1 };
  pending.push(i); pressedAt.set(i.seq, performance.now());
  predicted += 1; naive += 1; mover.send(i);
  setTimeout(press, 80 + Math.random() * 80);
})();
```
*lab.mjs, part 1: the mover. It measures each press's delay until the server acks it, and runs two displays side by side: snap-to-server (prediction without reconciliation) and full reconciliation (lesson 4).*

```
// lab.mjs, part 2: the observer, drawing the mover raw and BUF ms in the past
const snaps = [];                          // { t: tick x TICK, x } for the mover
let offset = Infinity, lastAt = 0, maxGap = 0, bursts = 0;
await connect(st => {
  const now = performance.now(), s = st.p.find(p => p.id === mover.id); if (!s) return;
  if (lastAt) {
    const gap = now - lastAt;
    if (gap > maxGap) maxGap = gap;
    if (gap < 5) bursts++;                 // a patch landing right behind another one
  }
  lastAt = now;
  offset = Math.min(offset, now - st.tick * TICK);   // fastest delivery sets the clock
  snaps.push({ t: st.tick * TICK, x: s.x });
});
let frames = 0, rawMoves = 0, rawMax = 0, intMax = 0, starved = 0, lastRaw, lastInt;
const render = setInterval(() => {         // 60 frames per second
  if (snaps.length < 2) return;
  frames++;
  const raw = snaps.at(-1).x;              // no interpolation: newest snapshot as is
  if (lastRaw !== undefined && raw !== lastRaw) { rawMoves++; rawMax = Math.max(rawMax, Math.abs(raw - lastRaw)); }
  lastRaw = raw;
  const rt = performance.now() - offset - BUF;       // render time, in server time
  while (snaps.length > 2 && snaps[1].t <= rt) snaps.shift();
  const [a, b] = snaps;
  if (snaps.at(-1).t < rt) starved++;     // nothing newer to blend toward: freeze
  const f = Math.min(1, Math.max(0, (rt - a.t) / (b.t - a.t)));
  const x = a.x + (b.x - a.x) * f;
  if (lastInt !== undefined) intMax = Math.max(intMax, Math.abs(x - lastInt));
  lastInt = x;
}, 1000 / 60);
```
*lab.mjs, part 2: the observer. It stamps each patch with its tick time, draws the mover 60 times a second both raw and interpolated BUF milliseconds in the past, and counts raw moves, starved frames, the longest gap between patches and bursts (patches landing within 5 ms of the previous one).*

```
// lab.mjs, part 3: stop after RUN_MS and print the counters
setTimeout(() => {
  clearInterval(render); const srv = stop(); delays.sort((a, b) => a - b);
  const mean = delays.reduce((a, b) => a + b, 0) / delays.length;
  console.log(JSON.stringify({ presses: seq, meanDelay: +mean.toFixed(1), max: +delays.at(-1).toFixed(1),
    snapBacks, reconBacks, frames, rawMoves, rawMax, intMax: +intMax.toFixed(2), starved,
    maxGap: +maxGap.toFixed(1), bursts, ...srv }));
  process.exit(0);
}, RUN_MS);
```
*lab.mjs, part 3: the end of the file. With it the four files run as shown; every number in this lesson comes from this JSON line.*

**Step 1: the dumb client's input delay.** Lesson 2's model says the mean delay is $2d + T/2$. With a 50 ms tick, that predicts 125 ms at D = 50 and 225 ms at D = 100. One run measured 127.4 ms and 226.7 ms (three runs: 127 to 131 and 227 to 230). With J = 40 (each one-way delay uniform between 50 and 90 ms, mean 70) the model gives 2 x 70 + 25 = 165 ms; runs measured 166 to 171 ms. In-order delivery adds nothing here: inputs are at least 80 ms apart and patches 50 ms apart, more than the 40 ms jitter, so no message ever waits behind a slower one. In every configuration the mean sat 2 to 6 ms above the model: timer and event-loop scheduling.

**Animation: Mean own-input delay: model 2d + T/2 vs measured**
1. Each pair is the formula from lesson 2 against a 15-second run with about 125 presses. The tick term T/2 = 25 ms is the same in all three.
2. Doubling the one-way delay from 50 to 100 ms added about 100 ms, the 2d term, exactly as the model says. A faster tick could only remove part of the 25 ms.

**Step 2: prediction and reconciliation.** In the same runs, the snap-to-server display moved the player *backwards* 57 times during 301 patches at D = 50 and 77 times at D = 100 (three runs: 57 to 67, and 75 to 82): rubber-banding, every time a patch arrived while inputs were in flight. The reconciled display moved backwards **0** times in every run, including the runs with jitter and loss.

**Predict:** Why did snapping to the server cause more backward jumps at D = 100 than at D = 50?

*Answer:* At D = 100 the round trip is 200 ms, so with a press every 80 to 160 ms there is usually at least one unacknowledged input when a patch lands, and the server's position is behind the predicted one. At D = 50 more patches arrive with nothing in flight and match the prediction. Reconciliation replays exactly the in-flight inputs, so it never moves backwards, whatever the delay.

**Step 3: interpolation.** Drawn raw, the remote player changed position in only about 14% of render frames (118 to 122 of about 854 across runs), each time jumping a whole unit. Interpolated with a 100 ms buffer it moved at most 0.37 units per frame: smooth motion, 100 ms late.

Then jitter. With J = 40 and a 50 ms buffer, one patch interval, the observer had no newer snapshot to blend toward in about 40% of frames (343 to 361 of about 862 across runs), and froze on each. A 100 ms buffer brought that to 0, which is Fiedler's advice from lesson 6 in miniature: buffer more than one interval.

**Animation: Render frames with nothing newer to interpolate toward**
1. Jitter 0 to 40 ms: a one-interval buffer starves in 344 of 862 frames; two intervals starve in none.
2. 5% loss on an ordered channel: each loss holds patches back one extra RTT (100 ms). A 100 ms buffer starved 42 of 853 frames in this run (42 to 52 across runs); 200 ms starved none, at the price of 100 ms more delay for every remote entity.

**Step 4: head-of-line blocking.** With 5% of messages lost and delivered one RTT late, everything behind them waited too. The longest gap between patches at the observer grew from about 52 ms to 151 ms (the same in every run), followed by bursts of patches arriving together: 13 to 35 per 15-second run, a count that moved a lot between runs. The mover's mean input delay rose from about 128 ms to between 138 and 142 ms, and its worst case from about 153 ms to anywhere between 245 and 340 ms, depending on where the losses fell. This is the freeze-then-jump pattern from lesson 8, produced by ordering alone; real TCP recovers more slowly than this best case.

On Linux you can inject real loss instead with netem, for example `tc qdisc add dev lo root netem delay 50ms 20ms loss 5%` as root; the runs above used only the fake network layer.

**Step 5: bytes.** The tick broadcasts the whole state as JSON: 65.9 bytes per patch for two players, plus the 2-byte frame header, about 1.4 KB/s per client at 20 patches per second. Lesson 7's quantized delta would spend 8 bytes per *changed* player, at most 16 bytes here. Swapping the JSON for a binary, delta-encoded patch is the natural next exercise, followed by lag compensation (keep a history of states in tick.mjs) and an unreliable UDP channel with acks (lesson 8) using `node:dgram`.

> **tip:** Change one knob at a time: D, J, LOSS and BUF are environment variables, for example `D=100 J=40 LOSS=0.05 BUF=150 node lab.mjs`. Predict the delay from $2d + T/2$ before each run, then compare.

> **key:** Every symptom in this lab has a cause you can name: input delay is 2d + T/2, rubber-banding is missing reconciliation, teleporting remote players is missing interpolation, freezes under loss are an ordered transport, and buffer depth trades smoothness for delay.

**Quiz:** In step 3's loss run, why did raising the interpolation buffer from 100 to 200 ms remove the starved frames?
A. Loss went down with the bigger buffer
B. The server sent more patches
C. A held-back patch arrives up to one RTT (100 ms) late, and a 200 ms buffer still has a later snapshot to blend toward while waiting
D. Interpolation stops using the clock offset

*Answer:* C. A held-back patch arrives up to one RTT (100 ms) late, and a 200 ms buffer still has a later snapshot to blend toward while waiting. With D = 50 a lost message arrives 100 ms late and blocks those behind it. Rendering 200 ms in the past leaves enough buffered snapshots to cover that gap; 100 ms is not quite enough. The cost is that every remote entity is shown 100 ms later.

**Quiz:** You change TICK in tick.mjs from 50 ms to 1000/60 ms and rerun with D = 50. What mean input delay should the dumb client measure?
A. About 117 ms
B. About 108 ms
C. About 25 ms
D. About 158 ms

*Answer:* B. About 108 ms. 2d + T/2 = 100 + 8.3 = 108.3 ms, plus the few ms of scheduling overhead every run showed (two 60 Hz runs measured about 112 ms). 117 ms forgets to halve the tick. Tick rate only shrinks the T/2 term; the 100 ms round trip remains, which is why prediction matters.

## Sources

- [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455)
- [Gambetta: Client-Server Game Architecture](https://www.gabrielgambetta.com/client-server-game-architecture.html)
- [Gambetta: Client-Side Prediction and Server Reconciliation](https://www.gabrielgambetta.com/client-side-prediction-server-reconciliation.html)
- [Gambetta: Entity Interpolation](https://www.gabrielgambetta.com/entity-interpolation.html)
- [Gambetta: Lag Compensation](https://www.gabrielgambetta.com/lag-compensation.html)
- [Gaffer On Games: Snapshot Interpolation](https://gafferongames.com/post/snapshot_interpolation/)
- [Gaffer On Games: Snapshot Compression](https://gafferongames.com/post/snapshot_compression/)
- [Gaffer On Games: UDP vs. TCP](https://gafferongames.com/post/udp_vs_tcp/)
- [Colyseus docs: State Synchronization](https://docs.colyseus.io/state)
- [Colyseus docs: Optimizing State](https://docs.colyseus.io/state/optimization)
- [Colyseus docs: Room (patchRate, simulation interval)](https://docs.colyseus.io/room)
- [MDN: WebTransport API](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API)
- [Gaffer On Games: Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/)
- [RFC 5905: Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905)
- [Gaffer On Games: Deterministic Lockstep](https://gafferongames.com/post/deterministic_lockstep/)
- [Game Developer: 1500 Archers on a 28.8 (RTS lockstep postmortem)](https://www.gamedeveloper.com/programming/1500-archers-on-a-28-8-network-programming-in-age-of-empires-and-beyond)
- [GGPO: rollback networking SDK (docs and source)](https://github.com/pond3r/ggpo)
- [Gaffer On Games: Reliability and Congestion Avoidance over UDP](https://gafferongames.com/post/reliability_ordering_and_congestion_avoidance_over_udp/)
- [Gaffer On Games: Reliable Ordered Messages](https://gafferongames.com/post/reliable_ordered_messages/)
- [Gaffer On Games: State Synchronization](https://gafferongames.com/post/state_synchronization/)
- [Valve Source SDK 2013: player_lagcompensation.cpp](https://github.com/ValveSoftware/source-sdk-2013/blob/master/src/game/server/player_lagcompensation.cpp)
- [Colyseus docs: Server Input and Fixed Timestep](https://docs.colyseus.io/netcode/server-input)
- [Colyseus docs: Lag Compensation](https://docs.colyseus.io/netcode/lag-compensation)
- [Colyseus docs: Scalability](https://docs.colyseus.io/scalability)
