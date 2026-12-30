# QUIC and HTTP/3: streams, 0-RTT and connection migration

Why HTTP moved off TCP, and how QUIC works: packets and frames, the TLS 1.3 handshake, 0-RTT, streams and flow control, loss recovery, connection migration, HTTP/3 and QPACK.

Storage, I/O and distributed · Core · 19 lessons · about 195 minutes · https://devdump.katkode.com/courses/quic-http3

Why it matters: QUIC moves transport into user space to fix head-of-line blocking and slow handshakes.

Prerequisites: [TCP/IP for engineers: sockets, handshakes, flow and congestion control](https://devdump.katkode.com/courses/tcp-ip-networking.md)

## What you will learn

- Explain why HTTP/2 over TCP suffers head-of-line blocking and how per-stream delivery in QUIC limits it
- Count the round trips before the first response byte for TCP with TLS, QUIC 1-RTT and 0-RTT
- Decode varints, packet numbers, stream IDs and ACK ranges, and derive QUIC Initial keys
- Explain the anti-amplification limit, Retry, 0-RTT resumption and why early data can be replayed
- Compute flow-control limits, RTT estimates and the probe timeout from RFC 9000 and RFC 9002
- Describe how connection IDs and path validation let a connection survive an address change
- Explain how HTTP/3 maps requests to streams and how QPACK avoids HPACK's ordering problem
- Plan a deployment around UDP blocking, NAT timeouts, CPU cost and reduced network visibility

## Lesson 1: One lost packet stalls every stream: HTTP/2 over TCP

A web page needs three files: a stylesheet **A**, a script **B** and an image **C**. With HTTP/2 the browser asks for all three at once over a single TCP connection, and the server interleaves their bytes. Say the server sends six packets in this order: A1, B1, C1, A2, B2, C2. Packet B1 is lost on the way.

Which files can the browser use before B1 is resent? Your intuition probably says "A and C, they arrived complete". With TCP the answer is: only A1, the bytes before the hole.

Recall from *TCP/IP for engineers: sockets, handshakes, flow and congestion control*: TCP gives the application **one ordered byte stream**. When a segment is missing, the kernel keeps every later byte in its receive buffer and hands nothing past the gap to the application until the retransmission fills it.

HTTP/2 multiplexes many requests as **streams** (numbered, interleaved request and response pairs) inside that one byte stream, but TCP cannot see them. RFC 9114 puts it plainly: because HTTP/2's multiplexing "is not visible to TCP's loss recovery mechanisms, a lost or reordered packet causes all active transactions to experience a stall regardless of whether that transaction was directly impacted by the lost packet." This is **head-of-line (HOL) blocking** at the transport layer.

**Predict:** In the six-packet example, packets arrive 50 ms after they are sent (one per millisecond), and the lost B1 is resent once the sender sees three later packets acknowledged, arriving at 154 ms. Over TCP, when does the browser get all of the stylesheet A?

*Answer:* At **154 ms**, the same moment as B. A2 arrived at 53 ms, but it sits behind the hole left by B1 in TCP's single byte stream. The stylesheet was complete in the kernel's buffer for about 100 ms and the browser could not read it.

**Animation: When each file becomes usable: TCP versus QUIC (simplified model)**
1. Simplified model: 6 packets sent 1 ms apart, 50 ms one way. A1 arrives at 50 ms and is delivered. B1 is lost, so the TCP stream now has a hole at 51 ms.
2. C1, A2, B2 and C2 arrive by 55 ms. TCP buffers all of them behind the hole: none can be delivered, even though A and C are complete.
3. The ack for B2, the third packet after the hole, reaches the sender at 104 ms, B1 is declared lost and resent, and arrives at 154 ms. Only then does TCP release everything at once.
4. Same packets over QUIC, where each file is its own transport stream. A completes at 53 ms and C at 55 ms. Only B, which actually lost data, waits until 154 ms.

QUIC's fix is to move streams **into the transport**. Each stream is reassembled separately, so in the words of the Google team that built the first version, "loss of a single packet blocks only streams with data in that packet" ([Langley et al., SIGCOMM 2017](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/46403.pdf)).

Some things are still shared across the whole connection. Congestion control is per connection: RFC 9114 describes QUIC as "providing reliability at the stream level and congestion control across the entire connection." A loss still slows the sending rate for every stream, it just no longer freezes delivery of data that already arrived.

> **warn:** QUIC does not remove every kind of head-of-line blocking. Bytes **within** one stream are still delivered in order. A packet that carries frames from three streams blocks all three if it is lost. And header compression can reintroduce blocking between streams; the QPACK lesson shows how HTTP/3 limits that.

Why not just open several TCP connections, as browsers did for HTTP/1.1? RFC 9114 notes that this "has a negative impact on congestion control and network efficiency, since TCP does not share congestion control across multiple connections." Each connection also pays for its own handshakes, which is the next lesson's topic.

> **key:** TCP's single ordered byte stream turns one lost packet into a stall for every multiplexed request. QUIC makes streams a transport concept, so a loss only delays the streams whose data was in the lost packet.

**Quiz:** An HTTP/2 connection carries streams 5 and 7. A packet holding only stream 5 data is lost; the next packet, holding the rest of stream 7, arrives. What does the browser see for stream 7?
A. Stream 7 is delivered immediately, because HTTP/2 frames carry stream IDs
B. Stream 7 is discarded and must be re-requested
C. Nothing until stream 5's packet is retransmitted, because TCP holds every byte after the gap
D. TCP reorders the bytes so stream 7 is delivered first

*Answer:* C. Nothing until stream 5's packet is retransmitted, because TCP holds every byte after the gap. TCP does not know about HTTP/2 streams. It only knows byte positions, and it will not deliver any byte past a missing one. The stream 7 bytes wait in the kernel buffer until the retransmission fills the gap.

**Quiz:** Over QUIC, a single packet carried STREAM frames for streams 0, 4 and 8, and it was lost. Which streams are delayed?
A. Streams 0, 4 and 8, since each had data in the lost packet
B. Only stream 0, the lowest ID
C. None, QUIC streams never block
D. Every stream on the connection

*Answer:* A. Streams 0, 4 and 8, since each had data in the lost packet. Per-stream delivery means a loss delays exactly the streams that had data in the lost packet. Here that is all three. Streams with no data in that packet keep flowing.

## Lesson 2: Round trips, middleboxes and kernels: three more reasons

Head-of-line blocking was one problem. The second is **setup latency**. Count the round trips (RTTs) before the first byte of a response arrives over TCP with TLS 1.3:

1. TCP handshake: SYN, SYN-ACK. One RTT.
2. TLS 1.3 handshake: ClientHello, then the server's flight. One RTT (message by message in *TLS and PKI in practice*).
3. The HTTP request and the start of its response. One RTT.

That is **3 RTTs**; with TLS 1.2, which needs two round trips, it is 4. At a 100 ms RTT that is 300 ms or 400 ms before the first useful byte.

QUIC merges the transport and cryptographic handshakes into one exchange, so a new connection needs **1 RTT** of setup and the response starts arriving after 2 RTTs. Returning clients can use **0-RTT** and send the request in the very first flight, so the response begins after 1 RTT. Move the slider below: the gap grows linearly with RTT, which is why long, lossy mobile paths gain the most.

**Animation: Time to first response byte versus round-trip time**
1. Each handshake round trip adds one RTT before the request can leave. At 100 ms, TCP with TLS 1.3 needs 300 ms to the first response byte.
2. A new QUIC connection folds transport and crypto setup into one RTT: 200 ms at a 100 ms RTT.
3. With 0-RTT resumption the request rides in the first flight: 100 ms. At a 300 ms RTT the saving over TCP with TLS 1.3 is 600 ms.

These are idealised counts (no loss, no server think time, and ignoring TLS 1.3 0-RTT over TCP and TCP Fast Open, which RFC 9308 notes some middleboxes block). Google's 2017 measurements of its pre-standard QUIC found that over 20% of connections had a minimum RTT above 150 ms and 10% above 300 ms, so the tail is long.

The third problem is **ossification**: middleboxes (firewalls, NATs, load balancers, traffic shapers) inspect and sometimes rewrite TCP headers, so a change to TCP breaks on paths that expect the old format. The same paper reports that simple TCP changes "are now expected to take upwards of a decade to see significant deployment."

QUIC's answer is to **encrypt and authenticate almost everything**, including transport fields such as packet numbers and acknowledgements. A middlebox cannot depend on fields it cannot read, and cannot change them without the packet failing authentication.

The fourth problem is **entrenchment**: TCP lives in operating system kernels, so improving it waits on OS updates on billions of devices. QUIC runs in user space as a library on top of UDP, which "enabled iterative changes to occur at application update timescales" (Langley et al.). UDP is chosen because middleboxes already pass it, and because the OS only has to deliver datagrams.

> **warn:** The SIGCOMM 2017 numbers describe Google's pre-standard QUIC (gQUIC), which used its own crypto handshake. The IETF QUIC of RFC 9000 uses TLS 1.3 instead. The motivations carried over; the exact measurements do not transfer.

> **key:** QUIC exists for four reasons: per-stream loss recovery, one combined handshake, encrypted headers that middleboxes cannot ossify, and a user-space implementation that can ship with the application.

**Quiz:** At an 80 ms RTT, how much sooner does the first response byte arrive with a new QUIC connection than with TCP plus TLS 1.3, under the idealised round-trip count?
A. 40 ms
B. 160 ms
C. 240 ms
D. 80 ms

*Answer:* D. 80 ms. TCP plus TLS 1.3 needs 3 RTT = 240 ms; a new QUIC connection needs 2 RTT = 160 ms. The difference is one RTT, 80 ms. 0-RTT would save another 80 ms.

**Quiz:** Why does QUIC encrypt transport-level fields such as packet numbers and ACKs, not just the application data?
A. Encryption makes packets smaller
B. So middleboxes cannot inspect or modify them and the protocol can keep evolving
C. Because UDP requires encrypted payloads
D. To speed up congestion control

*Answer:* B. So middleboxes cannot inspect or modify them and the protocol can keep evolving. Middleboxes that parse and rewrite TCP headers are why TCP is so hard to change. If the fields are encrypted and authenticated, no box can come to depend on them, which protects QUIC's ability to change.

## Lesson 3: QUIC in one picture: datagrams, packets, frames and streams

Before any detail, here is the whole shape. An HTTP/3 request travels like this:

- The **application** (HTTP/3) writes bytes to a **stream**.
- QUIC cuts stream bytes into **frames**. A STREAM frame says "stream 4, bytes 0 to 999".
- Frames are packed into a **QUIC packet**: a small header, then an encrypted payload holding one or more frames.
- One or more packets go into a **UDP datagram**, which travels in an IP packet.

A **connection** is the shared state between client and server. It is identified by **connection IDs** chosen by each endpoint, not by the IP address and port pair (the 4-tuple) that identifies a TCP connection.

**Animation: The HTTPS stack over TCP versus over QUIC**
1. Today's HTTPS over TCP: three separate layers. HTTP/2 multiplexes streams, TLS encrypts records, TCP in the kernel provides one reliable byte stream.
2. HTTP/3 over QUIC: QUIC takes over streams, reliability, congestion control and packet encryption. UDP only carries datagrams.
3. TLS 1.3 still performs the handshake, but its messages ride inside QUIC and QUIC uses the resulting keys. TLS records are not used: QUIC replaces the record layer.

RFC 9001 describes the TLS relationship: "instead of carrying TLS records over QUIC (as with TCP), TLS handshake and alert messages are carried directly over the QUIC transport, which takes over the responsibilities of the TLS record layer." The two cooperate rather than strictly layering: QUIC uses the TLS handshake, and TLS uses QUIC's reliable, ordered delivery.

Everything in a packet's payload is a **frame**. The frames you will meet most often (type values from RFC 9000):

- `0x00` PADDING and `0x01` PING
- `0x02`-`0x03` ACK: which packets arrived
- `0x06` CRYPTO: TLS handshake bytes
- `0x08`-`0x0f` STREAM: application bytes for one stream
- `0x10` MAX_DATA, `0x11` MAX_STREAM_DATA, `0x12`-`0x13` MAX_STREAMS: flow control
- `0x18` NEW_CONNECTION_ID, `0x1a` PATH_CHALLENGE, `0x1b` PATH_RESPONSE: migration
- `0x1c`-`0x1d` CONNECTION_CLOSE, `0x1e` HANDSHAKE_DONE

**Animation: Nesting: one UDP datagram, two QUIC packets, several frames**
1. The outer unit is one UDP datagram. QUIC never splits a packet across datagrams.
2. Several QUIC packets can be coalesced into one datagram. Here a server sends an Initial packet and a Handshake packet together, which saves datagrams during the handshake.
3. Each packet is a header plus encrypted frames. The Initial packet carries an ACK and a CRYPTO frame; the Handshake packet carries more CRYPTO bytes.

Two rules keep this simple. A short-header packet has no length field, so it must be the last packet in a datagram. And frames are what get retransmitted, not packets: if a packet is lost, the information in its frames is sent again in **new** frames inside **new** packets, as the loss-detection lesson explains.

> **key:** Datagram holds packets; packet holds encrypted frames; STREAM frames carry pieces of streams. The connection is named by connection IDs, not by addresses.

**Quiz:** Which statement about QUIC and TLS 1.3 is correct?
A. QUIC carries TLS handshake messages in CRYPTO frames and protects packets itself with keys from the handshake
B. QUIC sends TLS records inside STREAM frames, exactly as HTTPS does over TCP
C. QUIC uses its own cryptographic handshake and does not use TLS
D. TLS encrypts the UDP header

*Answer:* A. QUIC carries TLS handshake messages in CRYPTO frames and protects packets itself with keys from the handshake. RFC 9001: TLS handshake and alert messages go directly over QUIC (in CRYPTO frames), and QUIC takes over the record layer's job of protecting data, using keys derived by TLS. The UDP header stays in the clear.

**Quiz:** Why can a 1-RTT (short header) packet only be the last packet in a UDP datagram?
A. It is always the largest packet
B. Short headers are not encrypted
C. It has no Length field, so the receiver cannot tell where it ends except at the end of the datagram
D. The spin bit must be at the end

*Answer:* C. It has no Length field, so the receiver cannot tell where it ends except at the end of the datagram. Long-header packets carry a Length field, which lets the receiver find the next coalesced packet. The short header omits it to save bytes, so it must run to the end of the datagram.

## Lesson 4: Reading the wire: variable-length integers and two header forms

QUIC writes almost every number (stream IDs, offsets, lengths, frame types) as a **variable-length integer**, or varint. Small numbers take one byte; huge ones take eight.

The rule from RFC 9000: the **top two bits** of the first byte give the length. `00` means 1 byte, `01` means 2, `10` means 4, `11` means 8. The remaining bits, read big-endian (network byte order), are the value. So the usable bits are 6, 14, 30 or 62.

Tiny example: the byte `0x25` is `00100101`. The top bits are `00`, so it is one byte, and the value is `100101` in binary, which is 37.

$$
\text{length} = 2^{\,b_7 b_6} \text{ bytes},\qquad \max = 2^{62}-1 = 4{,}611{,}686{,}018{,}427{,}387{,}903
$$
*The two-bit prefix is the base-2 logarithm of the length. The largest varint is also the largest packet number and stream ID.*

**Animation: Decoding the two-byte varint 0x7bbd**
1. Start with the first byte 0x7b, binary 01111011.
2. Shift right by 6 to get the two prefix bits: 01, which is 1.
3. Length is 2 to the power 1: two bytes in total.
4. Mask off the prefix bits: 0x7b AND 0x3f is 0x3b (59).
5. Append the second byte: 0x3b shifted left 8, plus 0xbd, is 0x3bbd.
6. The result is 15293, matching the example in RFC 9000 Appendix A.1.

```
def enc(v):
    for n, pre in ((1, 0), (2, 1), (4, 2), (8, 3)):
        if v < (1 << (8 * n - 2)):
            return ((pre << (8 * n - 2)) | v).to_bytes(n, "big")

def dec(b):
    n = 1 << (b[0] >> 6); v = b[0] & 0x3f
    for x in b[1:n]: v = (v << 8) | x
    return v

for v in (37, 15293, 494878333, 151288809941952652):
    print(v, enc(v).hex())
print(dec(bytes.fromhex("4025")))
```
*A varint encoder and decoder in Python, checked against RFC 9000's sample values.*

Output:
```
37 25
15293 7bbd
494878333 9d7f3e7d
151288809941952652 c2197c5eff14e88c
37
```
The last line shows that a value does not have to use the shortest form: `0x4025` is a two-byte encoding of 37. RFC 9000 allows that everywhere except the frame type, which must use the minimum length.

Packets come in two header forms, told apart by the top bit of the first byte.

- **Long header** (top bit 1): used before 1-RTT keys exist. It carries a 4-byte **Version**, then the Destination and Source Connection IDs, each preceded by a 1-byte length (at most 20 bytes in version 1). The two type bits name the packet: `0x00` Initial, `0x01` 0-RTT, `0x02` Handshake, `0x03` Retry.
- **Short header** (top bit 0): used for 1-RTT packets once the handshake is done. It has no version and no source connection ID, only the Destination Connection ID, whose length the receiver already knows because it chose it.

The second bit, the **fixed bit**, is always 1 in version 1, which lets QUIC share a port with other UDP protocols.

**Animation: First byte of a short-header (1-RTT) packet, bit by bit**
1. Bit 7 is the header form: 0 for short. Bit 6 is the fixed bit, always 1 in QUIC version 1.
2. Bit 5 is the latency spin bit, the one bit left visible on purpose so networks can estimate RTT. More in the production lesson.
3. Reserved bits, the key phase bit (which 1-RTT key generation is in use) and the 2-bit packet number length are all hidden by header protection.

RFC 8999, *Version-Independent Properties of QUIC*, freezes only a few things for every future version: the header form bit, the version field and connection ID fields of the long header, and the destination connection ID of the short header. Everything else may change between versions. That short list is deliberate: it is all a middlebox may rely on.

**Quiz:** What value does the single byte 0x3f encode, and what about 0x40 0x40?
A. 63 and 16448
B. 63 and 64
C. -1 and 64
D. 0x3f is invalid

*Answer:* B. 63 and 64. 0x3f has prefix 00 (one byte) and value 111111 = 63, the largest one-byte varint. 0x4040 has prefix 01 (two bytes); masking gives 0x0040 = 64.

**Quiz:** A middlebox wants to classify QUIC traffic in a way that keeps working for future QUIC versions. Which field can it safely rely on?
A. The spin bit
B. The packet number length bits
C. The long packet type bits
D. The long header's Version and connection ID fields

*Answer:* D. The long header's Version and connection ID fields. Only the invariants in RFC 8999 are promised across versions. Spin bit and type bits are version specific; QUIC version 2 even changed the long-header type codes.

## Lesson 5: Packet numbers: three spaces, never reused, sent truncated

Every QUIC packet (except Version Negotiation and Retry) has a **packet number**, an integer from 0 to $2^{62}-1$. Two rules make it different from TCP's sequence numbers:

1. It counts **packets**, not bytes. Stream positions are tracked separately, by the Offset field in STREAM frames.
2. It is **never reused**. A retransmission gets a fresh, higher packet number.

Tiny example: packet 7 carried bytes 0 to 999 of stream 4 and was lost. The same bytes are sent again in packet 12. When an ACK for 12 arrives, the sender knows exactly which transmission arrived. TCP, which resends the same sequence numbers, cannot always tell.

There are three **packet number spaces**, each starting at 0:

- **Initial** space: Initial packets.
- **Handshake** space: Handshake packets.
- **Application data** space: 0-RTT and 1-RTT packets.

Each space uses different encryption keys, and a packet can only be acknowledged by a packet in the same space. RFC 9000 says this "enforces cryptographic separation between the data sent in the different packet number spaces." 0-RTT and 1-RTT share a space to make loss recovery simpler.

**Animation: Three packet number spaces during a client's handshake**
1. The client's first packet is Initial 0 (ClientHello). After the server replies, it acknowledges with Initial 1.
2. Handshake packets restart at 0 in their own space, protected with Handshake keys. Handshake 0 carries the client's Finished.
3. 1-RTT packets restart at 0 again in the application data space. Three packets can share the number 0 because they live in different spaces with different keys.

Sending a full 62-bit number in every header would waste bytes, so the header carries only the **low 1 to 4 bytes**. The sender must use enough bits to cover more than twice the range between the packet it is sending and the largest packet the peer has acknowledged. RFC 9000's example: largest acknowledged is `0xabe8b3`, sending `0xac5c02`. That is 29,519 packets apart; twice that is 59,038, which fits in 16 bits, so 2 bytes are sent.

The receiver reconstructs the full number by choosing the value **closest to the next expected packet number** (largest received plus one) that ends in the received bits.

```
def decode_pn(largest, trunc, nbits):
    exp = largest + 1
    win = 1 << nbits; hwin = win // 2; mask = win - 1
    cand = (exp & ~mask) | trunc
    if cand <= exp - hwin and cand < (1 << 62) - win:
        return cand + win
    if cand > exp + hwin and cand >= win:
        return cand - win
    return cand

print(hex(decode_pn(0xa82f30ea, 0x9b32, 16)))
```
*RFC 9000 Appendix A.3's decoding algorithm. Output: 0xa82f9b32, the RFC's worked answer.*

**Predict:** The largest packet received is 0xa82f30ea. A packet arrives whose 16-bit truncated number is 0x9b32. Why is the answer 0xa82f9b32 and not 0xa82e9b32, one window lower?

*Answer:* The receiver expects about `0xa82f30eb`. Replacing the low 16 bits gives the candidate `0xa82f9b32`, which is `0x6a47` (27,207) above expected, inside the half window of `0x8000` (32,768). `0xa82e9b32` would be 38,329 below expected, just outside the half window of 32,768, so it cannot be right. This is why the sender must use twice the outstanding range: it guarantees exactly one candidate in the window.

> **tip:** No reuse also means no **retransmission ambiguity**: every ACK maps to exactly one transmission, so every ACK can give a clean RTT sample. RFC 9002 says this design "eliminates significant complexity from QUIC's interpretation of TCP loss detection mechanisms."

> **key:** Packet numbers count packets, never repeat, live in three separate spaces, and travel as 1 to 4 low-order bytes that the receiver expands relative to the largest number it has seen.

**Quiz:** A QUIC sender detects that packet 41, carrying stream 0 bytes 4000 to 4999, was lost. What does it send?
A. Packet 41 again, byte for byte
B. Nothing: QUIC streams are unreliable
C. A new packet with a higher number containing a new STREAM frame for stream 0 at offset 4000
D. A RESET_STREAM for stream 0

*Answer:* C. A new packet with a higher number containing a new STREAM frame for stream 0 at offset 4000. QUIC never reuses packet numbers and does not retransmit packets whole. The lost information, here stream bytes at offset 4000, goes out again in a new STREAM frame inside a new packet.

**Quiz:** Why does a server acknowledge a client's Initial packet in an Initial packet, rather than in a 1-RTT packet?
A. Acknowledgements must stay in the same packet number space, protected by that space's keys
B. 1-RTT packets cannot carry ACK frames
C. Initial packets are smaller
D. The client has no 1-RTT keys yet, so it is arbitrary

*Answer:* A. Acknowledgements must stay in the same packet number space, protected by that space's keys. Each packet number space is a separate context for processing and acknowledging packets, with its own keys. An Initial packet can only be acknowledged by an Initial packet.

## Lesson 6: Packet protection: Initial keys anyone can compute

QUIC encrypts each packet's payload with an **AEAD** (authenticated encryption with associated data) cipher such as AES-128-GCM: the payload is encrypted, and the header is authenticated so any change is detected. The packet number feeds into the **nonce** (the per-message value an AEAD needs), which is another reason a packet number must never repeat.

There are four sets of keys, one per encryption level: Initial, 0-RTT, Handshake and 1-RTT. The last three come from the TLS 1.3 key schedule, covered in *TLS and PKI in practice*. The Initial keys are different, and worth seeing up close.

The client's very first packet must be protected, but no keys have been agreed yet. RFC 9001 derives **Initial keys** from a public value: the Destination Connection ID the client picked for its first packet, combined with a fixed salt published in the RFC:

`initial_secret = HKDF-Extract(0x38762cf7f55934b34d179ae6a4c80cadccbb7f0a, client_dcid)`

Then HKDF-Expand-Label with the labels "client in" and "server in" gives one secret per direction, and the labels "quic key", "quic iv" and "quic hp" turn each secret into an AEAD key, an IV and a header protection key. (HKDF is a standard key-derivation function built from HMAC.)

```
import hmac, hashlib
def extract(salt, ikm): return hmac.new(salt, ikm, hashlib.sha256).digest()
def expand_label(secret, label, n):
    full = b"tls13 " + label.encode()
    info = n.to_bytes(2, "big") + bytes([len(full)]) + full + b"\x00"
    out, t, i = b"", b"", 1
    while len(out) < n:
        t = hmac.new(secret, t + info + bytes([i]), hashlib.sha256).digest()
        out += t; i += 1
    return out[:n]

salt = bytes.fromhex("38762cf7f55934b34d179ae6a4c80cadccbb7f0a")
dcid = bytes.fromhex("8394c8f03e515708")   # RFC 9001 Appendix A
cs = expand_label(extract(salt, dcid), "client in", 32)
print("client secret", cs.hex()[:32], "...")
print("key", expand_label(cs, "quic key", 16).hex())
print("iv ", expand_label(cs, "quic iv", 12).hex())
print("hp ", expand_label(cs, "quic hp", 16).hex())
```
*Deriving a client's Initial keys with only the Python standard library.*

Output:
```
client secret c00cf151ca5be075ed0ebfb5c80323c4 ...
key 1f369613dd76d5467730efcbe3b1a22d
iv  fa044b2f42a3fd3b46fb255c
hp  9f50449e04a0e810283a1e9933adedd2
```
Every value matches RFC 9001 Appendix A.1. So **anyone who sees the first packet can decrypt Initial packets**, including any on-path observer. That is by design: Initial protection is not about secrecy. It stops off-path attackers from injecting packets (they must see the connection ID) and stops middleboxes from reading or rewriting packets without doing deliberate work. The TLS handshake itself then provides the real confidentiality and authentication.

**Animation: From connection ID to protected Initial packet**
1. Both inputs are visible on the wire or in the RFC: the client's first Destination Connection ID and the version 1 salt.
2. HKDF-Extract mixes them into initial_secret. The server, and any observer, can compute the same value from the first packet.
3. HKDF-Expand-Label with "client in" and "server in" gives a secret for each direction, then key, IV and header protection key.

**Header protection** is the second layer. After the payload is encrypted, the sender takes a 16-byte sample of the ciphertext (starting 4 bytes after the packet number begins), encrypts it with the hp key, and XORs the result into the packet number bytes and the low bits of the first byte. On a short header that hides the reserved bits, key phase and packet number length.

The point is again anti-ossification and privacy: an observer cannot read packet numbers, so it cannot track loss or correlate packets across paths by their numbers. QUIC version 2 (RFC 9369) uses a different salt, so a box built to parse version 1 Initial packets cannot parse version 2.

> **warn:** Initial packets look encrypted but are readable by anyone. Do not assume a ClientHello inside QUIC is hidden from the network: the server name (SNI) in it is visible unless Encrypted Client Hello (ECH, RFC 9849) is used, just as over TCP.

**Quiz:** An attacker on the same Wi-Fi network captures a client's first QUIC Initial packet. What can they do with it?
A. Nothing, because Initial packets are encrypted with keys from the TLS handshake
B. Decrypt all later 1-RTT traffic as well
C. Forge the server's certificate
D. Decrypt it, because Initial keys derive from the visible Destination Connection ID and a public salt

*Answer:* D. Decrypt it, because Initial keys derive from the visible Destination Connection ID and a public salt. Initial keys are deliberately computable by anyone who sees the packet. Handshake and 1-RTT keys come from the TLS (EC)DHE exchange, so the attacker cannot read later traffic.

**Quiz:** Why is the packet number hidden with header protection rather than left in the clear?
A. To save bytes
B. So observers cannot track losses or link packets by their numbers, and cannot come to depend on the field
C. Because AEAD cannot authenticate it otherwise
D. Header protection replaces payload encryption

*Answer:* B. So observers cannot track losses or link packets by their numbers, and cannot come to depend on the field. Header protection keeps packet numbers away from on-path observers, which helps privacy (no correlation across migrations) and keeps middleboxes from relying on them.

## Lesson 7: The 1-RTT handshake: TLS 1.3 carried in CRYPTO frames

Here is the whole handshake, packet by packet, from RFC 9000's Figure 5. Notation: `Initial[0]` is an Initial packet with packet number 0; `CRYPTO[CH]` is a CRYPTO frame carrying the TLS ClientHello. CRYPTO frames have their own offsets, starting at 0 in each packet number space, so TLS gets an ordered byte stream per encryption level.

The client's ClientHello carries its key share, the ALPN list (Application-Layer Protocol Negotiation, the TLS extension in which the client names the application protocols it speaks, for example `h3`) and a TLS extension holding QUIC's **transport parameters**: limits such as `initial_max_data` and `max_idle_timeout`. Because they travel inside the TLS handshake, they are authenticated.

**Animation: QUIC 1-RTT handshake, after RFC 9000 Figure 5**
1. Flight 1: an Initial packet with the ClientHello, padded so the datagram is at least 1200 bytes. It includes the client's key share and transport parameters.
2. The server answers in one flight, usually coalesced into few datagrams: an Initial with ServerHello and an ACK, then a Handshake packet with the rest of TLS: EncryptedExtensions (EE), Certificate, CertificateVerify (CV) and Finished (FIN).
3. The server can already send 1-RTT data (0.5-RTT data), for example its HTTP/3 SETTINGS on stream 3 (the RFC figure shows a generic stream), before hearing back from the client.
4. One RTT in, the client has verified the certificate and sends its Finished. In the same flight it sends its first request on stream 0.
5. The server confirms the handshake with HANDSHAKE_DONE and returns the response. Handshake keys can now be thrown away; Initial keys were dropped as soon as Handshake packets started flowing.

Compare with TCP plus TLS 1.3: the request cannot leave until the TCP handshake (1 RTT) and the TLS handshake (1 more RTT) are done. QUIC's first flight is both at once, so the request leaves after 1 RTT. RFC 9000 notes the whole handshake "could consist of as few as four UDP datagrams."

**Handshake confirmed** is a precise state in RFC 9001: the server considers the handshake confirmed when TLS completes, and must then send HANDSHAKE_DONE; the client considers it confirmed when HANDSHAKE_DONE arrives (or, optionally, when one of its 1-RTT packets is acknowledged). Several rules key off this moment. For example, an endpoint must not start connection migration before the handshake is confirmed.

Transport parameters worth knowing (RFC 9000 Section 18.2):

- `initial_max_data`, `initial_max_stream_data_bidi_local` and friends: starting flow-control credit.
- `initial_max_streams_bidi` and `initial_max_streams_uni`: how many streams the peer may open.
- `max_idle_timeout`: close the connection after this many milliseconds of silence.
- `max_ack_delay`: how long this endpoint may delay ACKs (default 25 ms); `ack_delay_exponent` (default 3).
- `active_connection_id_limit`: how many connection IDs it will store (at least 2).
- `disable_active_migration`: asks the peer not to migrate.

> **tip:** The server must authenticate the connection IDs too. Both sides put the connection IDs they used (`initial_source_connection_id`, and on the server `original_destination_connection_id`) into their transport parameters, so an attacker who rewrote IDs in the clear headers is caught by the authenticated handshake.

> **key:** One flight from the client carries the transport hello and the TLS ClientHello together. After one round trip both sides have keys, so the client's Finished and its first request travel in the same flight.

**Quiz:** Why are QUIC transport parameters sent inside the TLS handshake instead of in a separate QUIC frame?
A. So they are authenticated by the handshake and an attacker cannot tamper with limits or connection IDs
B. TLS compresses them
C. Because CRYPTO frames are faster
D. They are not: they are sent in STREAM frames

*Answer:* A. So they are authenticated by the handshake and an attacker cannot tamper with limits or connection IDs. RFC 9000 requires authenticated exchange of transport parameters. Carrying them in a TLS extension puts them under the handshake transcript, so any modification makes the handshake fail.

**Quiz:** In a fresh 1-RTT handshake, when can the client send its first HTTP request?
A. In its very first Initial packet
B. After 2 RTTs, once HANDSHAKE_DONE arrives
C. After 1 RTT, in the same flight as its TLS Finished
D. After 3 RTTs, as with TCP and TLS

*Answer:* C. After 1 RTT, in the same flight as its TLS Finished. Once the server's flight arrives the client has 1-RTT keys, so it sends Finished and the request together. Sending a request in the first flight needs 0-RTT, which requires a previous connection.

## Lesson 8: Anti-amplification, Retry and address validation

UDP has no handshake of its own, so a server cannot tell whether a packet's source address is real. An attacker could send a small spoofed Initial with the **victim's** address as the source, and the server would send its large handshake flight (certificates are big) to the victim. That is an **amplification attack**: the attacker spends little bandwidth to aim much more at someone else.

QUIC's rule, from RFC 9000 Section 8: until a peer's address is validated, an endpoint "MUST limit the amount of data it sends to the unvalidated address to three times the amount of data received from that address." This is the **anti-amplification limit**.

This is also why clients pad: "Clients MUST ensure that UDP datagrams containing Initial packets have UDP payloads of at least 1200 bytes." A 1200-byte Initial gives the server a budget of 3 x 1200 = 3600 bytes before validation.

Tiny example: suppose the server's first flight (ServerHello, certificate chain, CertificateVerify, Finished) is 5000 bytes. It can send 3600 bytes, then must stop with 1400 bytes still to go, until another datagram arrives from the client. The client's ACK arrives one RTT later, raising the budget, but the handshake now takes an extra round trip. Smaller certificate chains avoid this.

**Animation: Server bytes allowed before the client's address is validated**
1. The client's padded Initial is 1200 bytes, so the server may send at most 3600 bytes to that address.
2. Hypothetical 5000-byte server flight: 3600 bytes fit, 1400 bytes must wait for the client to send more.
3. One RTT later the client's next flight (here 1200 more bytes) raises the budget to 7200, and processing its Handshake packet validates the address. The last 1400 bytes went out a round trip late.

How does validation happen? Receiving a packet protected with Handshake keys proves the peer processed the server's Initial, so "once an endpoint has successfully processed a Handshake packet from the peer, it can consider the peer address to have been validated."

A server under attack can validate **before** doing any expensive work by sending a **Retry** packet containing a **token**. The client must repeat its Initial with that token. Only a client that really receives packets at its claimed address can return the token, and the server can keep no state until then (the token can encode the address and a timestamp, protected by a key only the server knows). The cost is one extra round trip.

**Animation: Address validation with a Retry packet**
1. The client sends its padded Initial with the ClientHello.
2. A server that wants proof of address replies with Retry: a token and a new connection ID. It keeps no per-connection state.
3. The client resends its Initial, now carrying the token. This costs one extra RTT.
4. The token checks out, so the address is validated and the handshake continues with no amplification limit.

To avoid paying that round trip on every visit, a server can hand the client a token for next time with a **NEW_TOKEN** frame. The client includes it in the Initial of a later connection, and the server can treat the address as validated straight away.

The 3x rule also applies later, when a client migrates to a new address, and a server **must** count all bytes it receives from the address, even in packets it discards.

> **warn:** Retry adds a full round trip. Servers typically send it only when under load or attack, not for every connection; a fresh NEW_TOKEN from a previous visit gives similar assurance for free.

> **key:** Before an address is proven, send at most three times what you received. Padding the client Initial to 1200 bytes raises that budget, and Retry or NEW_TOKEN tokens prove an address without extra server state.

**Quiz:** A client sends a single 1200-byte Initial. The server's handshake flight is 4000 bytes. What happens?
A. The server sends all 4000 bytes immediately
B. The server sends up to 3600 bytes and waits for more data from the client before sending the rest
C. The server must send a Retry
D. The server drops the connection

*Answer:* B. The server sends up to 3600 bytes and waits for more data from the client before sending the rest. Before validation the server may send three times what it received: 3600 bytes. The remaining 400 bytes wait until the client sends again, typically an ACK, which costs extra time.

**Quiz:** Why must a client pad its first Initial datagram to at least 1200 bytes?
A. To fill the path MTU exactly
B. Because TLS requires 1200-byte records
C. To confuse traffic analysis
D. So the server's 3x anti-amplification budget is large enough for a typical handshake flight, and to check the path carries 1200-byte datagrams

*Answer:* D. So the server's 3x anti-amplification budget is large enough for a typical handshake flight, and to check the path carries 1200-byte datagrams. A larger client datagram lets the server send more before validation. It also confirms the path supports QUIC's minimum datagram size of 1200 bytes, which every QUIC path must carry.

## Lesson 9: 0-RTT resumption: the request in the first flight

A returning client can skip the wait entirely. At the end of an earlier connection the server sent a TLS **NewSessionTicket**. Next time, the client offers that ticket in its ClientHello and, in the same datagram, sends **0-RTT packets** carrying its request, encrypted with keys derived from the ticket. The response can start arriving after a single round trip.

QUIC does not use TLS's own early data records. RFC 9001 repurposes the ticket's `max_early_data_size` field: it must be the sentinel `0xffffffff` to say "QUIC 0-RTT accepted", and the amount of early data is limited by the server's `initial_max_data` transport parameter instead. The lab at the end of this course prints exactly that value from a real ticket.

**Animation: Time to the first response byte at a 100 ms RTT**
1. TCP plus TLS 1.3: a TCP round trip, a TLS round trip, then the request round trip. The first response byte arrives at 300 ms.
2. New QUIC connection: one combined handshake round trip, then the request. 200 ms.
3. 0-RTT: the request travels with the ClientHello, so the response starts after one round trip, 100 ms. The handshake finishes in parallel.

0-RTT only works if the client sends within limits the server will still honour. So the client **remembers** the server's transport parameters from the earlier connection and obeys them for its 0-RTT data. RFC 9000 lists the ones that must **not** be remembered because they are path or connection specific: `ack_delay_exponent`, `max_ack_delay`, the connection ID parameters, `preferred_address` and `stateless_reset_token`.

HTTP/3 adds the same rule one level up: the client uses the server's remembered HTTP/3 SETTINGS, and "if the server cannot determine that the settings remembered by a client are compatible with its current settings, it MUST NOT accept 0-RTT data."

The server can **reject** 0-RTT: it simply sends EncryptedExtensions without the early_data extension. Then RFC 9001 says the client "MUST reset the state of all streams" and send everything again as 1-RTT data. Nothing is lost except the time saved.

The real cost is **replay**. Early data depends only on the ticket and the client's values; the server has not yet contributed anything fresh, so an attacker can copy the flight and send it again. *TLS and PKI in practice* walks through the attack and TLS-level defences. RFC 9001 adds that QUIC's own frames are safe to replay (their processing is idempotent), so the risk is entirely in what the **application** does with the request.

> **warn:** RFC 9114 requires HTTP/3 servers to apply the anti-replay rules of RFC 8470 when accepting 0-RTT: only accept early requests that are safe to repeat, and answer anything else with 425 Too Early so the client retries after the handshake. A POST that moves money must never be processed from 0-RTT data.

**Predict:** A shop enables 0-RTT. Which requests should its server accept as early data: GET /products, GET /cart, POST /checkout?

*Answer:* **GET /products** is the clear case: a replay just returns the same page. **GET /cart** is safe if it has no side effects, though a replayed request can still leak timing or load. **POST /checkout** must be refused with 425 Too Early, because an attacker who captures and resends the flight could place the order twice. The rule is about side effects, not about the method name.

> **key:** 0-RTT sends the request with the ClientHello using keys from a saved ticket and remembered limits. It saves a full RTT but the data can be replayed, so only safe requests with no side effects, such as GET, belong in it; servers can answer others with 425 Too Early.

**Quiz:** A server rejects a client's 0-RTT attempt. What happens to the request the client sent as early data?
A. It is lost; the user sees an error
B. The server processes it anyway because it was already decrypted
C. The client resets its streams and resends the request after the handshake, as 1-RTT data
D. The client must open a new connection over TCP

*Answer:* C. The client resets its streams and resends the request after the handshake, as 1-RTT data. Rejection is a normal outcome. RFC 9001: the server must not process 0-RTT packets it rejected, and the client must reset stream state and send again with 1-RTT keys.

**Quiz:** Why must a client not reuse the remembered max_ack_delay from a previous connection when sending 0-RTT?
A. It describes timing on the old connection and path, so RFC 9000 requires the server's new value or the default
B. It is too large to store
C. max_ack_delay is secret
D. 0-RTT packets are never acknowledged

*Answer:* A. It describes timing on the old connection and path, so RFC 9000 requires the server's new value or the default. RFC 9000 Section 7.4.1 lists ack_delay_exponent and max_ack_delay among parameters that must not be remembered: the client uses the value from the new handshake, or the default if absent.

## Lesson 10: Streams: IDs, offsets and independent delivery

A **stream** is an ordered, reliable byte sequence inside a connection. Either side can open one just by sending data on it: no handshake, no extra round trip. A single STREAM frame can open a stream, carry data and close it.

Streams are **bidirectional** (both sides send) or **unidirectional** (only the opener sends). Each has a 62-bit **stream ID**, and the two lowest bits say what kind it is:

- bit 0 (`0x01`): who opened it. 0 for the client, 1 for the server.
- bit 1 (`0x02`): direction. 0 for bidirectional, 1 for unidirectional.

So client bidirectional streams are 0, 4, 8, 12 and so on; server bidirectional are 1, 5, 9; client unidirectional 2, 6, 10; server unidirectional 3, 7, 11.

**Animation: Decoding stream IDs from their two low bits**
1. Bit 0 picks the opener: even IDs are client streams, odd IDs are server streams.
2. Bit 1 picks the direction: IDs 2, 3, 7 and 10 have it set, so they are unidirectional.
3. HTTP/3 puts each request on a client bidirectional stream: 0, 4, 8. The lab at the end shows exactly these IDs.

A STREAM frame's type byte is `0x08` to `0x0f`. Its three low bits are flags: **OFF** (`0x04`, an Offset field is present), **LEN** (`0x02`, a Length field is present) and **FIN** (`0x01`, this frame ends the stream). The body is:

`Stream ID (varint), [Offset (varint)], [Length (varint)], Stream Data`

The receiver places data by stream ID and offset, buffers anything that arrives early, and delivers bytes in order per stream. If the same offset arrives twice the bytes must be identical; a sender that changes them is committing a protocol violation. The **final size** of a stream is offset plus length of the FIN frame, and once known it can never change.

**Animation: Reassembling stream 4 from out-of-order STREAM frames**
1. Each cell is 100 bytes. A frame with offset 200, length 200 arrives first (packet order is not stream order). It is buffered: there is a hole at 0 to 199.
2. Offset 0, length 200 arrives. Bytes 0 to 399 are now contiguous and are delivered to the application.
3. Offset 400, length 200 with FIN arrives. Final size is 400 + 200 = 600 bytes; the stream is complete. Other streams were never held up by stream 4's hole.

Streams can also be cut short, one direction at a time:

- **RESET_STREAM**: the sender abandons its side and states the final size, so both ends agree on how much flow-control credit was used.
- **STOP_SENDING**: the receiver asks the peer to stop; the peer answers with RESET_STREAM.

This is how HTTP/3 cancels a single request (a user clicks away) without touching other requests on the connection. RFC 9000 deliberately gives no way to exchange stream **priorities**; it leaves that to the application, which HTTP/3 does with RFC 9218 (a later lesson).

> **key:** The two low bits of a stream ID give opener and direction. STREAM frames carry an offset, so each stream is reassembled on its own and a gap in one never blocks another.

**Quiz:** A client receives a STREAM frame for stream ID 5. What kind of stream is it?
A. Client-initiated, unidirectional
B. Server-initiated, unidirectional
C. Client-initiated, bidirectional
D. Server-initiated, bidirectional

*Answer:* D. Server-initiated, bidirectional. 5 is binary 101. Bit 0 is 1, so the server opened it. Bit 1 is 0, so it is bidirectional. Note that HTTP/3 itself does not use server-initiated bidirectional streams.

**Quiz:** A receiver holds stream 8 bytes 0 to 999. A frame with offset 1000, length 1000 and FIN arrives, then later a frame with data at offset 2000. What should the receiver do?
A. Append it: a later frame can extend a stream
B. Treat it as a FINAL_SIZE_ERROR, because the final size is fixed at 2000 bytes
C. Ignore the FIN and wait for more data
D. Reset every stream on the connection

*Answer:* B. Treat it as a FINAL_SIZE_ERROR, because the final size is fixed at 2000 bytes. Final size is offset plus length of the FIN frame: 1000 + 1000 = 2000, and once known it cannot change. RFC 9000 says a receiver SHOULD treat data at or beyond the final size as a FINAL_SIZE_ERROR.

## Lesson 11: Flow control at two levels, plus limits on stream count

Flow control protects the **receiver's memory**: a fast or malicious sender must not make it buffer without limit. (Congestion control, recalled from *TCP/IP for engineers: sockets, handshakes, flow and congestion control*, protects the **network**; it comes later.) QUIC does flow control at two levels at once:

- **Stream level**: a limit on the highest byte offset the sender may send on each stream, raised with MAX_STREAM_DATA.
- **Connection level**: a limit on the sum of bytes across all streams, raised with MAX_DATA.

A sender must respect both. Initial limits come from the transport parameters in the handshake.

Tiny example: each stream may receive up to 10,000 bytes, and the whole connection up to 16,000 bytes. The client wants to send 8,000 bytes on each of streams 0, 4 and 8. Streams 0 and 4 fit (16,000 total), but stream 8 gets nothing: the connection limit is used up even though stream 8's own limit is untouched.

The limits are **absolute offsets**, not windows that slide automatically. As the application reads data, the receiver sends a new, larger limit. A limit that is lower than one already advertised has no effect.

**Animation: Bytes sent under stream and connection limits**
1. Stream limit 10,000 bytes each, connection limit 16,000. Stream 0 sends its 8,000 bytes.
2. Stream 4 sends 8,000. The connection total reaches 16,000, exactly the MAX_DATA limit.
3. Stream 8 is blocked by the connection limit, not its own. The sender should send DATA_BLOCKED so the receiver knows.
4. The application reads; the receiver sends MAX_DATA 24,000. Stream 8 can now send its 8,000 bytes.

How big should the limits be? RFC 9000 Section 4.3: if the peer's credit is not always larger than the **bandwidth-delay product** (BDP), "its receive throughput will be limited by flow control." To fill a 100 Mbit/s path with a 50 ms RTT you need 100,000,000 / 8 x 0.050 = **625,000 bytes** in flight. A fixed 64 KiB limit at 50 ms caps throughput at 65,536 x 8 / 0.050 = about **10.5 Mbit/s**, no matter how fast the link is.

Implementations therefore **autotune**: grow the advertised credit based on the RTT and how fast the application consumes data, as TCP stacks do. RFC 9000 also warns that a receiver "MUST NOT wait for a STREAM_DATA_BLOCKED or DATA_BLOCKED frame" before sending more credit, or it could stall the sender for good.

$$
\text{throughput} \le \frac{\text{flow-control credit}}{\text{RTT}},\qquad \frac{65{,}536 \times 8\ \text{bit}}{0.050\ \text{s}} \approx 10.5\ \text{Mbit/s}
$$
*A sender can have at most one credit's worth of unacknowledged data per round trip.*

The third limit is on **how many streams** a peer may open, separately for bidirectional and unidirectional streams. Only stream IDs below `max_streams x 4 + first_id_of_type` may be opened. With `initial_max_streams_bidi` = 100, a client may open bidirectional streams 0 to 396. RFC 9114 asks HTTP/3 servers to allow "at least 100 request streams" at a time, and to let each peer open at least 3 unidirectional streams (control plus the two QPACK streams). MAX_STREAMS raises the limit as streams finish.

> **warn:** Stream count limits are a defence, not just tuning. *Network attacks and defences* covers HTTP/2 Rapid Reset, where clients opened and cancelled streams as fast as possible. MAX_STREAMS bounds how many streams are open at once, but a server still has to watch how fast a client opens and cancels them.

> **key:** QUIC limits bytes per stream, bytes per connection and the number of streams. To avoid capping throughput, credit must stay above the bandwidth-delay product.

**Quiz:** A receiver advertises 64 KiB of connection credit and only raises it once per RTT. The RTT is 100 ms. What is the best throughput the sender can reach?
A. About 5.2 Mbit/s
B. About 0.64 Mbit/s
C. About 52 Mbit/s
D. Unlimited, flow control does not affect throughput

*Answer:* A. About 5.2 Mbit/s. At most 65,536 bytes per 100 ms: 65,536 x 8 / 0.1 = 5.24 Mbit/s. That is why receivers autotune their credit toward the bandwidth-delay product.

**Quiz:** initial_max_streams_uni from the server is 3. Which client unidirectional stream IDs may the client open?
A. 0, 4, 8
B. 2, 6, 10, 14
C. 2, 6, 10
D. 1, 2, 3

*Answer:* C. 2, 6, 10. Client unidirectional IDs start at 2 and go up by 4. With a limit of 3, only IDs below 3 x 4 + 2 = 14 are allowed: 2, 6 and 10. HTTP/3 uses exactly three: the control stream and the two QPACK streams.

## Lesson 12: ACK ranges and loss detection without ambiguity

A receiver reports what arrived with **ACK frames**. An ACK frame gives the **Largest Acknowledged** packet number (in full, not truncated), an **ACK Delay** (how long the receiver held the ACK, in microseconds scaled by $2^{\text{ack\_delay\_exponent}}$), and a list of ranges of received packets, newest first.

Tiny example: packets 6 to 20 were sent and 11, 15 and 16 never arrived. The ACK frame encodes: Largest 20, First ACK Range 3 (so 17 to 20), then Gap 1 and Range 2 (12 to 14), then Gap 0 and Range 4 (6 to 10).

**Animation: Decoding an ACK frame's ranges**
1. Largest Acknowledged 20, First ACK Range 3: packets 20 down to 20 - 3 = 17 arrived.
2. Gap 1: the next range's largest is 17 - 1 - 2 = 14, so 15 and 16 are missing. Range 2 covers 14 down to 12.
3. Gap 0: largest is 12 - 0 - 2 = 10, so only 11 is missing. Range 4 covers 10 down to 6. Missing overall: 11, 15, 16.

QUIC ACKs are like TCP SACK without the limits: there is no fixed cap on the number of ranges, ACKs cannot **renege** (an acknowledged packet stays acknowledged), and because packet numbers are never reused, each ACK refers to exactly one transmission.

**Loss detection** (RFC 9002) declares an unacknowledged packet lost when a **later** packet has been acknowledged and either:

- **Packet threshold**: it was sent at least `kPacketThreshold` = 3 packets before the acknowledged one; or
- **Time threshold**: it was sent more than `kTimeThreshold x max(smoothed_rtt, latest_rtt)` ago, with `kTimeThreshold` = 9/8 and at least `kGranularity` = 1 ms.

These follow TCP's fast retransmit, SACK recovery and RACK, adapted. The thresholds tolerate some reordering, so a packet that merely arrives late is not resent.

**Predict:** In the ACK above, the largest acknowledged is 20 and the smoothed RTT is 100 ms. Which of the missing packets 11, 15 and 16 does the packet threshold declare lost right away?

*Answer:* **All three.** The packet threshold asks whether a packet acknowledged later is at least 3 numbers higher: 20 - 16 = 4, 20 - 15 = 5 and 20 - 11 = 9, all at least 3. (Packet 19, had it been missing, would not qualify by count, since 20 - 19 = 1; it would wait for the time threshold of 9/8 x 100 = 112.5 ms after it was sent.) Their contents go out again in new frames in new packets.

What is resent depends on the frame, not the packet (RFC 9000 Section 13.3): stream data goes in new STREAM frames (unless the stream was reset); CRYPTO data is resent until acknowledged; flow-control frames carry the **current** limit, not the old one; ACK frames are never resent, a fresh ACK replaces them; PING and PADDING are not resent at all.

Because each ACK maps to exactly one transmission, an ACK gives a clean RTT sample whenever its largest acknowledged packet is newly acknowledged and at least one newly acknowledged packet was ack-eliciting. The sample is measured from that largest packet only, the one the ACK Delay refers to. That feeds the next lesson: the RTT estimator and the probe timeout.

> **tip:** RFC 9002 notes reordering may be more common for QUIC than for TCP, because network elements that can observe TCP packets and put them back in order cannot do that for QUIC, and because QUIC packet numbers are encrypted. Implementations may raise their thresholds after detecting spurious retransmissions.

> **key:** ACK frames list ranges of received packet numbers. A packet is lost when something sent at least 3 packets later, or 9/8 of an RTT later, has been acknowledged. Lost information is resent in new frames.

**Quiz:** An ACK frame has Largest Acknowledged 50, First ACK Range 0, one Gap of 2 and an ACK Range of 5. Which packets does it acknowledge?
A. 50 and 42 to 47
B. 50 and 41 to 46
C. 48 to 50 and 40 to 45
D. 45 to 50

*Answer:* B. 50 and 41 to 46. First range: 50 down to 50 - 0 = 50. The next range's largest is previous smallest - gap - 2 = 50 - 2 - 2 = 46, and its smallest is 46 - 5 = 41. Packets 47 to 49 (gap + 1 = 3 packets) are unacknowledged.

**Quiz:** Why does QUIC never have TCP's retransmission ambiguity (not knowing whether an ACK is for the original or the resend)?
A. QUIC timestamps every packet
B. QUIC never retransmits
C. ACK frames include a checksum of the data
D. Retransmitted data always gets a new, higher packet number

*Answer:* D. Retransmitted data always gets a new, higher packet number. Packet numbers are never reused within a space, so the original and the resend have different numbers and the ACK says which one arrived.

## Lesson 13: RTT estimates, the probe timeout and congestion control

QUIC keeps three RTT numbers per path (RFC 9002 Section 5): **min_rtt**, the lowest sample seen; **smoothed_rtt**, an exponentially weighted average; and **rttvar**, the mean deviation. Before any sample, smoothed_rtt starts at `kInitialRtt` = 333 ms.

Unlike TCP, the receiver tells the sender how long it held each ACK (the ACK Delay field). The sender subtracts that delay, capped at the peer's `max_ack_delay`, but never so far that the sample drops below min_rtt. The first sample sets smoothed_rtt = sample and rttvar = sample / 2; after that:

$$
\text{srtt} \leftarrow \tfrac{7}{8}\,\text{srtt} + \tfrac{1}{8}\,\text{adj},\quad \text{rttvar} \leftarrow \tfrac{3}{4}\,\text{rttvar} + \tfrac{1}{4}\,\lvert \text{srtt} - \text{adj} \rvert
$$
*adj is the RTT sample minus the acknowledgement delay. Same weights as TCP's RTO estimator (RFC 6298). RFC 9002 Section 5.3 updates srtt first and uses the new value in the rttvar term; its Appendix A.7 pseudocode updates rttvar first, as RFC 6298 does.*

If ACKs stop coming (the last packets of a burst were lost, or every ACK was), no later packet can trigger the thresholds of the last lesson. The **probe timeout (PTO)** handles that:

`PTO = smoothed_rtt + max(4 x rttvar, kGranularity) + max_ack_delay`

When it fires, the sender sends one or two **probe** packets to elicit an ACK; a PTO does **not** by itself declare anything lost. Each consecutive PTO doubles the period (exponential backoff). For Initial and Handshake packets max_ack_delay counts as 0. With no samples yet, 333 + 4 x 166.5 = 999 ms: "handshakes starting with a PTO of 1 second", as RFC 9002 notes.

**Animation: Updating the RTT estimator and PTO, sample by sample**
1. First sample, 100 ms: srtt = 100, rttvar = 50, so PTO = 100 + 200 + 25 = 325 ms.
2. 120 ms with 10 ms of ACK delay: adjusted to 110. srtt moves 1/8 of the way: 101.25. rttvar shrinks to 39.69. PTO 285 ms.
3. 90 ms with 5 ms delay: min_rtt becomes 90, and 90 is not at least 90 + 5, so the delay is not subtracted. srtt 99.84, PTO 253.75 ms.
4. A 300 ms spike (20 ms delay, adjusted 280): srtt only rises to 122.36, but rttvar jumps to 63.58, so PTO grows to 401.68 ms. Variance reacts faster than the mean.

**Congestion control** keeps the sender from overloading the network. RFC 9002 specifies a default "similar to TCP NewReno" (slow start, recovery, congestion avoidance, recalled from the prereq course), counted in bytes:

- Initial window: `min(10 x max_datagram_size, max(14720, 2 x max_datagram_size))`. With 1200-byte datagrams that is 12,000 bytes; from 1472 bytes up it is capped at 14,720 until datagrams exceed 7360 bytes.
- On loss or an ECN congestion mark: halve the window (`kLossReductionFactor` = 0.5).
- Minimum window: 2 x max_datagram_size.
- **Persistent congestion**: if all packets across a period of 3 x PTO (`kPersistentCongestionThreshold`) are lost, collapse to the minimum window, like a TCP RTO.

Packets carrying only ACKs are not congestion controlled. ECN (Explicit Congestion Notification) marks set by routers are reported back in ACK frames of type `0x03`.

**Animation: Initial congestion window versus maximum datagram size**
1. At the 1200-byte minimum datagram size the initial window is 10 x 1200 = 12,000 bytes.
2. From 1472 bytes the 14,720-byte cap applies (a TCP-like 10-segment budget, adjusted for UDP's smaller header). Past 7360 bytes the 2-datagram floor takes over.

Because QUIC runs in user space, a sender can choose any controller that follows the IETF's congestion control guidelines; RFC 9002 names CUBIC as an example, and implementations commonly offer others such as BBR. The controller and RTT estimator are **per path**: when a connection migrates to a new address, they are reset, which the next lesson covers.

> **key:** smoothed_rtt and rttvar track the path, with ACK delay removed. PTO = srtt + max(4 rttvar, 1 ms) + max_ack_delay elicits ACKs when they stop. The default controller is NewReno-like in bytes, starting at about 10 datagrams.

**Quiz:** smoothed_rtt is 80 ms, rttvar is 10 ms and the peer's max_ack_delay is 25 ms. What is the PTO for an application-data packet?
A. 105 ms
B. 115 ms
C. 145 ms
D. 120 ms

*Answer:* C. 145 ms. PTO = 80 + max(4 x 10, 1) + 25 = 80 + 40 + 25 = 145 ms. For Initial or Handshake packets max_ack_delay is 0, giving 120 ms.

**Quiz:** A PTO fires. What does the sender do?
A. Sends one or two probe packets to elicit an ACK, and doubles the next PTO period
B. Declares all unacknowledged packets lost and halves the window
C. Closes the connection
D. Resets the congestion window to the minimum

*Answer:* A. Sends one or two probe packets to elicit an ACK, and doubles the next PTO period. RFC 9002: a PTO expiration does not indicate loss and must not mark packets lost. It sends probes; loss is then decided by the normal thresholds when ACKs return.

## Lesson 14: Connection IDs and connection migration

Walk out of the house while a video call is running. Your phone moves from Wi-Fi to mobile data, its IP address changes, and every TCP connection dies, because TCP identifies a connection by its 4-tuple (source and destination address and port). A NAT can cause the same problem even without moving, by giving the flow a new port after a quiet period (**NAT rebinding**).

QUIC identifies connections by **connection IDs** (CIDs). Each endpoint picks the IDs its **peer** puts in the Destination Connection ID field when sending to it. A packet arriving from a new address but carrying a known CID still reaches the right connection.

Each side keeps a **supply** of IDs for the other. The first one comes from the handshake (sequence number 0); more come in **NEW_CONNECTION_ID** frames, each with a sequence number and a **stateless reset token**: a value that lets the endpoint that issued the ID end the connection with a stateless reset, a packet it can send even after losing all connection state (for example after a crash). The peer's `active_connection_id_limit` caps how many of its IDs, including the one in use, it stores. A side that is done with an ID sends **RETIRE_CONNECTION_ID**.

Why many IDs instead of one? **Privacy.** If the same CID appeared on Wi-Fi and then on mobile data, an observer could link the two. So RFC 9000 says an endpoint "MUST NOT reuse a connection ID when sending from more than one local address", and IDs must not contain anything that lets an outsider correlate them. Header protection hides packet numbers for the same reason.

**Animation: Migrating from Wi-Fi to mobile data**
1. Early in the connection the server gives the client spare connection IDs it will accept.
2. Traffic flows over Wi-Fi using the server's CID number 0.
3. Wi-Fi drops. The client sends from its new mobile address, using a fresh CID (number 1) so the two paths cannot be linked.
4. The server sees a non-probing packet from an unknown address. It must validate the address: PATH_CHALLENGE with 8 random bytes.
5. The client echoes the bytes in PATH_RESPONSE. The path is validated; the server resets its congestion window and RTT estimate for the new path.
6. The connection continues without a new handshake. The client retires CID 0, and the server can issue another.

**Path validation** proves the peer really is at the new address: a PATH_CHALLENGE frame carries 8 bytes of unpredictable data, and only someone receiving packets there can echo them in a PATH_RESPONSE. Both must be sent in datagrams of at least 1200 bytes, which also checks that the new path carries QUIC's minimum size. Until validation succeeds, the 3x anti-amplification limit applies to the new address.

The new path may be slower or faster, so on validating it the endpoint **resets its congestion controller and RTT estimator**, unless only the port changed (likely a NAT rebinding), in which case it may keep them.

Rules that keep migration safe:

- Only the **client** initiates migration, and not before the handshake is confirmed. A server can offer a `preferred_address` for clients to move to after the handshake.
- A server can forbid migration with `disable_active_migration`.
- An endpoint switches its sending address only on the **highest-numbered** non-probing packet, so reordered old packets cannot drag it back.
- If validation fails (for example an on-path attacker forwarded a spoofed copy), it **reverts** to the last validated address.

Load balancers are the operational catch: one that routes by 4-tuple sends a migrated client to the wrong server. RFC 9308 suggests servers agree with their load balancer on CIDs that encode routing information, so packets reach the right backend after an address change.

> **warn:** Migration does not happen by default in every deployment. RFC 9308 notes some connections are not robust to NAT rebinding because load balancers or firewalls key on the 4-tuple. Test what your infrastructure does with an address change before relying on it. RFC 9000 uses one active path at a time; the Multipath QUIC extension (RFC 10069, November 2026) lets a connection use several paths at once if both endpoints negotiate it.

> **key:** Connection IDs, not addresses, name a QUIC connection. A client moving networks switches to a fresh CID, the server validates the new address with PATH_CHALLENGE, and congestion state restarts for the new path.

**Quiz:** Why does a migrating client switch to a new connection ID instead of keeping the old one?
A. The old ID is cryptographically bound to the old IP address
B. Servers reject old IDs after any address change
C. Connection IDs expire every minute
D. So an observer cannot link its activity on the old and new networks

*Answer:* D. So an observer cannot link its activity on the old and new networks. RFC 9000 Section 9.5: using a stable CID on multiple paths would let a passive observer correlate them. Fresh IDs from NEW_CONNECTION_ID, plus header protection, prevent that linking.

**Quiz:** An on-path attacker copies one of the client's packets and forwards it with a spoofed source address, so the copy arrives before the original. What happens?
A. The connection permanently moves to the attacker
B. The server sends PATH_CHALLENGE to the spoofed address; the attacker cannot answer without keys, validation fails, and the server reverts to the last validated address
C. The server closes the connection
D. Nothing, QUIC ignores source addresses

*Answer:* B. The server sends PATH_CHALLENGE to the spoofed address; the attacker cannot answer without keys, validation fails, and the server reverts to the last validated address. The server starts validating the new address but cannot complete it, since the attacker cannot decrypt the challenge. RFC 9000 requires reverting to the last validated address, and later packets from the real client also move it back.

## Lesson 15: HTTP/3: requests on streams, control streams and discovery

HTTP/3 (RFC 9114) is HTTP's semantics (methods, status codes, header fields) mapped onto QUIC. Because QUIC already provides streams, flow control and stream cancellation, HTTP/3 is much thinner than HTTP/2.

Tiny example: a browser fetches `/a`, `/b` and `/c`. Each request goes on its own **client-initiated bidirectional stream**: 0, 4, then 8. On each stream the client sends a HEADERS frame (and DATA frames if there is a body), then closes its side with FIN. The server sends back HEADERS and DATA on the same stream, then FIN. One request per stream, never reused.

HTTP/3 frames have a simple layout: `Type (varint), Length (varint), Payload`. Compared with HTTP/2 (whose binary framing *HTTP request smuggling and web cache attacks* covers), there is no stream ID in the frame (the QUIC stream already says which request it is), no END_STREAM flag (QUIC's FIN ends it) and no flags field at all.

The main frame types: `0x00` DATA, `0x01` HEADERS, `0x03` CANCEL_PUSH, `0x04` SETTINGS, `0x05` PUSH_PROMISE, `0x07` GOAWAY, `0x0d` MAX_PUSH_ID. Transfer-Encoding is not allowed: every frame carries its own length, so there is no chunked encoding and none of the framing ambiguities behind request smuggling, as long as no hop downgrades to HTTP/1.1.

**Animation: What runs on which stream in one HTTP/3 connection**
1. Requests use client bidirectional streams 0, 4, 8 and so on. Each carries one request and its response.
2. Each side opens one unidirectional control stream (type byte 0x00). Its first frame must be SETTINGS. GOAWAY travels here too.
3. QPACK adds an encoder stream and a decoder stream in each direction (types 0x02 and 0x03); only the client's are drawn. IDs assume each side opens control first, so the server's QPACK streams are 7 and 11.

Every **unidirectional** stream starts with a varint **stream type**: `0x00` control, `0x01` push, `0x02` QPACK encoder, `0x03` QPACK decoder. A receiver must ignore unknown stream types rather than fail, which leaves room for extensions. Closing a control stream is a connection error (H3_CLOSED_CRITICAL_STREAM).

**GOAWAY** on the control stream starts a graceful shutdown: it carries the first request stream ID the server will **not** process, so the client knows which requests can safely be retried on a new connection. **Server push** exists but is opt-in: a server cannot push until the client sends MAX_PUSH_ID. In practice push is rare: Chrome disabled HTTP/2 push by default in Chrome 106, noting that push was not implemented in many HTTP/3 servers and clients.

How does a client know a site speaks HTTP/3? It cannot just try UDP port 443 blindly. There are two main ways:

- The **Alt-Svc** response header, sent over an earlier HTTP/1.1 or HTTP/2 connection: `Alt-Svc: h3=":443"` says "the same origin is also reachable over HTTP/3 on UDP port 443". The client may switch for later requests.
- An **HTTPS DNS record** (RFC 9460) with `alpn=h3`, which lets a client try HTTP/3 on the very first connection. *DNS, anycast and load balancing* covers the DNS side.

In the TLS handshake, the client offers ALPN `h3`. And because some networks block UDP, "clients SHOULD attempt to use TCP-based versions of HTTP in this case."

```
HTTP/2 200
content-type: text/html
alt-svc: h3=":443"; ma=86400

; and in DNS (zone file syntax, RFC 9460):
example.com. 3600 IN HTTPS 1 . alpn=h3,h2
```
*Two ways to advertise HTTP/3. ma is the advertisement's lifetime in seconds (RFC 7838).*

> **key:** HTTP/3 puts one request per client bidirectional stream and uses unidirectional streams for control and QPACK. Frames are just type, length and payload. Clients find HTTP/3 through Alt-Svc or HTTPS DNS records, and fall back to TCP when UDP fails.

**Quiz:** Why does an HTTP/3 DATA frame not need a stream ID, while an HTTP/2 DATA frame does?
A. Each HTTP/3 request has its own QUIC stream, so the stream already identifies the request
B. HTTP/3 only allows one request per connection
C. HTTP/3 puts the stream ID in the Length field
D. The stream ID is in the QPACK header block

*Answer:* A. Each HTTP/3 request has its own QUIC stream, so the stream already identifies the request. HTTP/2 multiplexes all requests over one TCP byte stream, so every frame must say which stream it belongs to. In HTTP/3 the multiplexing happens below, in QUIC, so the frame can omit it.

**Quiz:** A server sends GOAWAY with stream ID 8 to a client that has requests open on streams 0, 4, 8 and 12. What can the client conclude?
A. All four requests were processed
B. Only stream 8 failed
C. Requests on 0 and 4 may be processed; requests on 8 and 12 were not and can be retried on a new connection
D. The connection closes immediately and all requests fail

*Answer:* C. Requests on 0 and 4 may be processed; requests on 8 and 12 were not and can be retried on a new connection. GOAWAY carries the first stream ID that will not be processed. Lower IDs (0 and 4) may complete; 8 and above were not processed and are safe to retry elsewhere.

## Lesson 16: QPACK: header compression that tolerates reordering

HTTP headers repeat a lot: the same `:authority`, `user-agent` and cookies on every request. HTTP/2 compresses them with **HPACK**, which keeps a **dynamic table** of recent header fields on both ends and refers to entries by index. HPACK updates that table as a side effect of decoding each header block, so blocks must be decoded in exactly the order they were sent.

Over TCP that order is guaranteed. Over QUIC, streams arrive independently. RFC 9204 explains that if HPACK were used for HTTP/3, "it would induce head-of-line blocking for field sections due to built-in assumptions of a total ordering across frames on all streams." **QPACK** (a name, not an abbreviation) is the redesign.

QPACK keeps two tables:

- A **static table** of 99 common fields (indexes 0 to 98), fixed in the RFC. For example 0 is `:authority` with no value, 1 is `:path /`, 17 is `:method GET`, 23 is `:scheme https`, 25 is `:status 200`.
- A **dynamic table** built during the connection, holding up to `SETTINGS_QPACK_MAX_TABLE_CAPACITY` bytes. Each entry costs name length + value length + 32 bytes.

The key change: dynamic table **insertions** do not happen inside header blocks. They travel on a dedicated **encoder stream**, and the decoder reports progress back on a **decoder stream**. Header blocks on request streams only **reference** entries.

```
def prefix_int(v, n, flags):        # HPACK/QPACK prefixed integer
    m = (1 << n) - 1
    if v < m: return bytes([flags | v])
    out = [flags | m]; v -= m
    while v >= 128: out.append((v & 127) | 128); v >>= 7
    return bytes(out + [v])

def literal_static_name(idx, value):   # 01NT pattern, T=1 static
    return prefix_int(idx, 4, 0x50) + prefix_int(len(value), 7, 0) + value.encode()

print(bytes([0, 0]).hex() + literal_static_name(1, "/index.html").hex())
req = (bytes([0, 0])                   # Required Insert Count 0, Base 0
       + prefix_int(17, 6, 0xC0)       # indexed static 17  :method GET
       + prefix_int(23, 6, 0xC0)       # indexed static 23  :scheme https
       + literal_static_name(0, "example.com")   # :authority
       + literal_static_name(1, "/style.css"))   # :path
print(req.hex(), len(req), "bytes")
```
*Encoding header fields with only the static table (no Huffman coding).*

Output:
```
0000510b2f696e6465782e68746d6c
0000d1d7500b6578616d706c652e636f6d510a2f7374796c652e637373 29 bytes
```
The first line matches RFC 9204 Appendix B.1 byte for byte. The second is a whole request in 29 bytes; the names and values alone are 58 bytes. `:method GET` became the single byte `0xd1` (pattern `1`, then T=1 for static, then index 17). Static references and literals need no shared state, so they can never block.

Dynamic references can block. Each header block starts with a **Required Insert Count**: how many insertions the decoder must have processed to decode it. If the encoder stream's insertions have not arrived yet (lost or reordered), the request stream is **blocked** until they do.

The decoder bounds that risk with `SETTINGS_QPACK_BLOCKED_STREAMS`: the encoder may let at most that many streams risk blocking. Both QPACK settings default to **zero**, so by default there is no dynamic table and nothing can block. An encoder can also play safe by referring only to entries the decoder has acknowledged.

**Animation: A dynamic table reference blocks until its insert arrives**
1. On the encoder stream: set capacity 220, then insert :authority www.example.com and :path /sample/path. Table size 57 + 49 = 106 bytes.
2. On request stream 4: Required Insert Count 2, then two one-byte references (0x10, 0x11). The encoder stream packet was lost, so the decoder's insert count is 0.
3. The insertions are retransmitted on the encoder stream. Insert count reaches 2 and stream 4 unblocks. Other streams with only static references were never affected.
4. The decoder acknowledges with Section Acknowledgment (0x84 for stream 4). The encoder now knows both entries are safe to reference without blocking.

> **tip:** This is a dial, not a switch. A large table and many blocked streams compress best but can stall requests under loss; a table of zero never blocks but sends more bytes. RFC 9204's stated goal is to "closely approach the compression ratio of HPACK with substantially less head-of-line blocking."

> **key:** QPACK moves dynamic table updates onto their own stream, so header blocks only reference entries. A Required Insert Count tells the decoder when it may decode, and a setting caps how many streams may wait.

**Quiz:** Why would HPACK cause head-of-line blocking if used over QUIC?
A. HPACK uses Huffman coding, which is slow
B. HPACK changes the dynamic table while decoding each block, so every block must be decoded in sending order across all streams
C. HPACK blocks are too large for QUIC packets
D. HPACK requires TCP checksums

*Answer:* B. HPACK changes the dynamic table while decoding each block, so every block must be decoded in sending order across all streams. HPACK's table updates are embedded in header blocks and assume a total order. Over QUIC, a late block on one stream would block decoding of every later block on every stream.

**Quiz:** A decoder sends SETTINGS_QPACK_MAX_TABLE_CAPACITY = 4096 and SETTINGS_QPACK_BLOCKED_STREAMS = 0. What may the encoder do?
A. Nothing: QPACK is disabled
B. Reference any entry, since 0 means unlimited
C. Use only Huffman coding
D. Use the dynamic table, but only reference entries the decoder has already acknowledged

*Answer:* D. Use the dynamic table, but only reference entries the decoder has already acknowledged. Zero blocked streams means no header block may risk blocking. The encoder can still insert entries and use them once acknowledged; until then it uses static references or literals.

## Lesson 17: Prioritising responses, and unreliable datagrams

With many requests sharing a connection, order matters. A page renders faster if its CSS arrives before a large image. HTTP/2's original scheme let clients build a weighted **priority tree**, but RFC 9218 records that it had shortcomings in design and implementation, and HTTP/2 deprecated it.

RFC 9218, *Extensible Prioritization Scheme for HTTP*, replaces it with two simple parameters, sent in a `priority` request header or a PRIORITY_UPDATE frame:

- **urgency** `u`: 0 to 7, lower is more important, default 3. Level 7 is for background work like software updates.
- **incremental** `i`: whether the response is useful in pieces (a progressive image) or only when complete (a script). Default false.

Tiny example: a page requests `style.css` with `priority: u=0`, `app.js` with the default `u=3`, and two images with `priority: u=5, i`. RFC 9218 suggests serving the most urgent first; within the same urgency, non-incremental responses one at a time in request order, and incremental ones interleaved. The PRIORITY_UPDATE frame (type `0xF0700` for request streams) goes on the client's control stream so the client can reprioritise, for example when an image scrolls into view.

**Animation: Serving four responses with RFC 9218 urgency (illustrative units)**
1. Illustrative sizes: CSS 2 units of link time, script 3, hero image 3, thumbnail 2. Plain round robin splits the link four ways, so the render-blocking CSS finishes at 8.
2. By urgency: CSS (u=0) first, then the script (u=3) alone since it is not incremental, then both images interleaved because they are incremental.

> **warn:** Priority signals are hints. RFC 9218 lets the server decide; the server may know better (for example from the page structure), and an intermediary may ignore them. Do not build correctness on them.

Some traffic does not want reliability at all: a game state update or a voice frame is worthless once a newer one exists. **RFC 9221** adds a **DATAGRAM** frame: data that is encrypted and congestion controlled with the rest of the connection, but **never retransmitted**. Support is announced with the `max_datagram_frame_size` transport parameter (default 0, meaning unsupported; RFC 9221 recommends 65535 to accept any datagram that fits in a packet).

Datagrams are still acknowledged (they are ack-eliciting, so congestion control sees them), but a lost one is simply gone. The motivation in RFC 9221 lists real-time media and games, and tunnelling IP packets for VPNs, all sharing one handshake with reliable streams. In browsers, the WebTransport API, which runs over HTTP/3, exposes such datagrams to web pages; *Real-time multiplayer networking (WebSockets, state sync)* discusses when a game would use it.

**Animation: Streams versus DATAGRAM frames when one packet is lost**
1. Illustrative: 10 game updates on a reliable stream, one packet lost. All 10 are delivered, the lost one is resent, and later updates wait about one extra RTT behind it.
2. Same 10 updates as DATAGRAM frames: 9 delivered, nothing resent, no waiting. The next update replaces the lost one.

> **key:** RFC 9218 priorities are an urgency from 0 to 7 plus an incremental flag, sent as hints. RFC 9221 DATAGRAM frames give encrypted, congestion-controlled but unreliable delivery inside the same connection.

**Quiz:** A browser fetches a large progressive JPEG and wants it drawn as it arrives, at lower importance than the page's script. Which priority header fits?
A. priority: u=0
B. priority: u=7
C. priority: u=5, i
D. priority: i=false

*Answer:* C. priority: u=5, i. A higher urgency number than the script's default 3 means lower importance, and i marks the response as usable incrementally. u=7 is reserved for background work that does not affect the user.

**Quiz:** Which statement about QUIC DATAGRAM frames is true?
A. They are encrypted and congestion controlled, but a lost one is not retransmitted
B. They bypass congestion control to keep latency low
C. They are retransmitted at most once
D. They require a separate DTLS handshake

*Answer:* A. They are encrypted and congestion controlled, but a lost one is not retransmitted. RFC 9221: datagrams share the connection's encryption and congestion control. They are acknowledged, but the sender takes no recovery action when one is lost.

## Lesson 18: QUIC in production: UDP blocking, CPU cost and visibility

QUIC's design choices have operational costs. Four come up in every deployment.

**1. UDP is not always allowed.** RFC 9308 cites measurement studies finding that between 3% and 5% of networks block all UDP traffic. Google's 2016 data found QUIC worked for 95.3% of video clients that tried it; 4.4% could not use it (UDP or QUIC blocked, or the path MTU too small), mostly behind corporate firewalls. Clients therefore keep TCP as a fallback, and commonly race or quickly fall back rather than wait for a UDP timeout.

**2. Middlebox state times out sooner for UDP.** RFC 9308 notes that UDP applications "can assume that any NAT binding or other state entry can expire after just thirty seconds of inactivity." A quiet connection may need keep-alive packets (PING frames), or must rely on migration to survive a rebinding.

**3. CPU cost.** TCP has decades of kernel and NIC offloads; QUIC encrypts and header-protects every packet in user space, where those offloads mostly do not reach, and makes a system call per datagram unless batched. Google reported its server CPU use was initially about 3.5 times that of TLS over TCP, reduced to about twice after optimising crypto, packet I/O and data structures. Linux helps with **UDP GSO** (generic segmentation offload, `UDP_SEGMENT`, since Linux 4.18): one send call passes many same-sized datagrams, split as late as possible, in hardware if supported. `UDP_GRO` (Linux 5.0) does the reverse on receive. *Zero-copy I/O* explains the segmentation offloads underneath.

**Animation: Sending 10 QUIC datagrams: one call each versus one GSO call**
1. Without offload, each 1200-byte datagram is its own system call and its own trip down the stack.
2. With UDP GSO the library passes one large buffer and a segment size. The stack splits it into datagrams as late as possible, in the NIC if it supports it.

**4. Less visibility for operators.** With TCP, a network team can read sequence numbers and ACKs to measure loss and RTT. QUIC encrypts them. RFC 9312, *Manageability of the QUIC Transport Protocol*, lists what stays visible: the long header's version and connection IDs, the handshake packets' timing, and the **spin bit**. The client flips the spin bit once per round trip and the server reflects it, so an observer can estimate the RTT from the time between flips. It is optional, and RFC 9000 requires endpoints to disable it on at least one in every 16 paths or connection IDs, so its absence is not a fingerprint.

For debugging the endpoints themselves, implementations commonly write **qlog** files (structured event logs) and can export TLS secrets for Wireshark, which decodes QUIC.

**Versions keep the protocol from freezing.** QUIC version 2 (RFC 9369, 2023) is deliberately almost identical to version 1: a random-looking version number (`0x6b3343cf`), a new Initial salt, and reshuffled long-header type codes. Its stated purpose is "to mitigate ossification concerns and exercise the version negotiation mechanisms", so middleboxes learn they cannot hard-code version 1. Similarly, endpoints use **reserved versions** of the form `0x?a?a?a?a` to exercise **Version Negotiation** (the packet a server sends, listing the versions it supports, when a client uses a version it does not support), a practice known as greasing.

> **warn:** The most common production surprise is not a QUIC bug but a network that drops or rate-limits UDP. Measure how often clients fall back to TCP, and alert when that rate jumps for one network or region.

> **key:** Plan for UDP blocking (keep TCP fallback), short NAT timeouts (keep-alives), higher CPU (batching with UDP GSO and GRO), and reduced passive visibility (spin bit, qlog, key logs). Versions and greasing keep middleboxes from ossifying QUIC.

**Quiz:** An enterprise network blocks all outbound UDP. What happens to a browser trying to load an HTTP/3-capable site?
A. The page fails to load
B. QUIC switches to TCP mode internally
C. The browser tunnels QUIC over DNS
D. The browser falls back to HTTP/2 or HTTP/1.1 over TCP, as RFC 9114 recommends

*Answer:* D. The browser falls back to HTTP/2 or HTTP/1.1 over TCP, as RFC 9114 recommends. RFC 9114 says clients SHOULD try TCP-based HTTP when QUIC cannot connect. Sites must keep serving HTTP/2 or HTTP/1.1 because a few percent of networks block UDP.

**Quiz:** Why does RFC 9000 require the spin bit to be disabled on a random fraction of connections?
A. To save bandwidth
B. So connections that do not spin are common and disabling it does not single anyone out
C. Because it leaks the encryption key
D. The spin bit only works over IPv6

*Answer:* B. So connections that do not spin are common and disabling it does not single anyone out. If almost everyone spun the bit, the few who turned it off would stand out. Requiring at least 1 in 16 paths or CIDs to disable it (about 1 in 8 connections overall) makes non-spinning traffic ordinary.

## Lesson 19: Lab: run HTTP/3 locally, then resume with 0-RTT

Time to see the pieces work together. This lab uses **aioquic**, an open-source Python implementation of QUIC and HTTP/3, to run a server and a client on 127.0.0.1 in one process. Install it with `pip install aioquic` in a virtual environment.

The script makes a throwaway self-signed certificate, starts a server that answers every request with `hello from <path>`, then:

1. **Run 1**: opens a fresh connection and sends three GET requests.
2. Saves the TLS session ticket the server issued.
3. **Run 2**: connects again with that ticket and sends the same three requests **without waiting for the handshake**, so they go as 0-RTT data.

```
from aioquic.asyncio import connect
from aioquic.asyncio.protocol import QuicConnectionProtocol
from aioquic.h3.connection import H3_ALPN, H3Connection
from aioquic.quic.configuration import QuicConfiguration

class Client(QuicConnectionProtocol):          # excerpt
    def get(self, path):
        sid = self._quic.get_next_available_stream_id()
        self.h3.send_headers(sid, [(b":method", b"GET"), (b":scheme", b"https"),
                             (b":authority", b"localhost"), (b":path", path.encode())],
                             end_stream=True)
        ...

# run 1: fresh connection; keep the ticket
async with connect("127.0.0.1", 4433, configuration=ccfg, create_protocol=Client,
                   session_ticket_handler=saved.append) as c:
    reqs = [c.get(p) for p in ("/a", "/b", "/c")]

# run 2: resume; wait_connected=False lets requests leave as 0-RTT
ccfg2 = QuicConfiguration(is_client=True, alpn_protocols=H3_ALPN,
                          server_name="localhost", session_ticket=saved[0])
async with connect("127.0.0.1", 4433, configuration=ccfg2, create_protocol=Client,
                   wait_connected=False) as c:
    reqs = [c.get(p) for p in ("/a", "/b", "/c")]
```
*Excerpt of the client side (the full script, about 110 lines, also builds the certificate and the server).*

Output from running it (aioquic 1.10, Python 3.15):
```
  client: ALPN = h3
run 1: fresh connection
  server: handshake done, early data accepted=False, resumed=False
  client: stream 0 got b'hello from /a'
  client: stream 4 got b'hello from /b'
  client: stream 8 got b'hello from /c'
  client: stored 1 session ticket(s), max_early_data_size=0xffffffff
run 2: resumed, requests sent as 0-RTT
  client: ALPN = h3
  client: stream 0 got b'hello from /a'
  client: stream 4 got b'hello from /b'
  server: handshake done, early data accepted=True, resumed=True
  client: stream 8 got b'hello from /c'
```
Exact interleaving of lines can vary from run to run, since client and server share one event loop.

**Animation: Matching the lab output to the course**
1. ALPN h3: the TLS handshake inside QUIC negotiated HTTP/3, as in the HTTP/3 lesson.
2. Streams 0, 4, 8: each request went on the next client-initiated bidirectional stream, exactly the stream ID rule.
3. max_early_data_size = 0xffffffff: the sentinel RFC 9001 requires in a ticket to say QUIC 0-RTT is accepted.
4. Run 2 reports resumed and early data accepted, so the server took the requests from 0-RTT packets.
5. Responses for streams 0 and 4 were printed before the server's handshake-done line: the server answered 0-RTT requests before the client's Finished arrived.

**Predict:** In run 2, what would change if the server had rejected 0-RTT (for example because its settings changed since the ticket was issued)?

*Answer:* The output would show `early data accepted=False`, but the three responses would **still arrive**. The client would reset its streams and resend the requests with 1-RTT keys after the handshake, costing one extra round trip. On localhost that round trip is far below a millisecond, so you would only see the difference in the flag. Over a 100 ms path it is the 100 ms that 0-RTT was meant to save.

To reproduce both runs without writing the full script, use the example programs in a checkout of the aioquic repository (after `pip install . -r requirements/examples.txt`): make a self-signed localhost certificate as its examples README shows, start `python examples/http3_server.py --certificate cert.pem --private-key key.pem`, then run `python examples/http3_client.py --ca-certs cert.pem --session-ticket ticket.bin https://localhost:4433/` twice, adding `--zero-rtt` the second time.

Things to try, one at a time:

- Add `quic_logger=QuicFileLogger("logs")` (from `aioquic.quic.logger`) to both configurations to write qlog files, then open them in a qlog viewer and find the Initial, Handshake and 1-RTT packets and the stream frames.
- Set `max_datagram_frame_size` on both sides and send a DATAGRAM frame with `self._quic.send_datagram_frame(b"ping")`.
- Make the server's handler sleep for a second on `/b` only and watch `/a` and `/c` complete first, independent streams in action.

> **key:** A local HTTP/3 run makes the rules visible: ALPN h3, request streams 0, 4, 8, a ticket with the 0xffffffff sentinel, and a resumed connection whose requests are answered from 0-RTT data before the handshake completes.

**Quiz:** In run 2 the client opened streams 0, 4 and 8 again. Why are the IDs the same as in run 1?
A. Stream IDs belong to a connection, and each new connection starts numbering again from 0
B. The ticket stores the old stream IDs
C. 0-RTT requires reusing stream IDs
D. aioquic hard-codes them

*Answer:* A. Stream IDs belong to a connection, and each new connection starts numbering again from 0. Stream IDs are unique only within one connection. Run 2 is a new connection (resumed, but new), so client bidirectional streams again start at 0 and go up by 4.

**Quiz:** Why did the client in run 2 have to pass wait_connected=False to send 0-RTT data?
A. aioquic cannot resume otherwise
B. To skip certificate verification
C. Otherwise it would wait for the handshake to finish, and the requests would be sent as 1-RTT data
D. It disables congestion control

*Answer:* C. Otherwise it would wait for the handshake to finish, and the requests would be sent as 1-RTT data. 0-RTT means sending before the handshake completes. Waiting for connected first would make the requests go out after the handshake, as ordinary 1-RTT data, and the early-data path would not be used.

## Sources

- [RFC 9000: QUIC, a UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000.html)
- [RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001.html)
- [RFC 9002: QUIC Loss Detection and Congestion Control](https://www.rfc-editor.org/rfc/rfc9002.html)
- [RFC 8999: Version-Independent Properties of QUIC](https://www.rfc-editor.org/rfc/rfc8999.html)
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)
- [RFC 9204: QPACK, Field Compression for HTTP/3](https://www.rfc-editor.org/rfc/rfc9204.html)
- [RFC 9218: Extensible Prioritization Scheme for HTTP](https://www.rfc-editor.org/rfc/rfc9218.html)
- [RFC 9221: An Unreliable Datagram Extension to QUIC](https://www.rfc-editor.org/rfc/rfc9221.html)
- [RFC 9308: Applicability of the QUIC Transport Protocol](https://www.rfc-editor.org/rfc/rfc9308.html)
- [RFC 9312: Manageability of the QUIC Transport Protocol](https://www.rfc-editor.org/rfc/rfc9312.html)
- [RFC 9369: QUIC Version 2](https://www.rfc-editor.org/rfc/rfc9369.html)
- [RFC 8470: Using Early Data in HTTP](https://www.rfc-editor.org/rfc/rfc8470.html)
- [RFC 7838: HTTP Alternative Services](https://www.rfc-editor.org/rfc/rfc7838.html)
- [RFC 9460: Service Binding and Parameter Specification via the DNS (SVCB and HTTPS RRs)](https://www.rfc-editor.org/rfc/rfc9460.html)
- [Langley et al.: The QUIC Transport Protocol, Design and Internet-Scale Deployment (SIGCOMM 2017)](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/46403.pdf)
- [udp(7) Linux man page: UDP_SEGMENT and UDP_GRO](https://man7.org/linux/man-pages/man7/udp.7.html)
- [aioquic: QUIC and HTTP/3 for Python (source)](https://github.com/aiortc/aioquic)
- [RFC 10069: Managing Multiple Paths for a QUIC Connection](https://www.rfc-editor.org/rfc/rfc10069.html)
- [RFC 9849: TLS Encrypted Client Hello](https://www.rfc-editor.org/rfc/rfc9849.html)
