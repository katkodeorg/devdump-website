# QUIC and HTTP/3: streams, 0-RTT and connection migration

Why HTTP moved off TCP, and how QUIC works: packets and frames, the TLS 1.3 handshake, 0-RTT, streams and flow control, loss recovery, connection migration, HTTP/3 and QPACK.

Storage, I/O and distributed · Core · 19 lessons · about 195 minutes · https://devdump.katkode.com/courses/quic-http3

Why it matters: QUIC moves transport into user space to fix head-of-line blocking and slow handshakes.

Prerequisites: [TCP/IP for engineers: sockets, handshakes, flow and congestion control](https://devdump.katkode.com/courses/tcp-ip-networking.md)

## What you will learn

- Explain why HTTP/2 over TCP suffers head-of-line blocking, and how per-stream delivery in QUIC limits it
- Count the round trips before the first response byte for TCP with TLS, QUIC 1-RTT and 0-RTT
- Decode varints, packet numbers, stream IDs and ACK ranges, and derive the QUIC Initial keys
- Explain the anti-amplification limit, Retry and 0-RTT resumption, and why an attacker can replay early data
- Compute flow-control limits, RTT estimates and the probe timeout from RFC 9000 and RFC 9002
- Describe how connection IDs and path validation keep a connection alive when its address changes
- Explain how HTTP/3 maps requests to streams, and how QPACK avoids the ordering problem of HPACK
- Plan a deployment around UDP blocking, NAT timeouts, CPU cost and reduced network visibility

## Lesson 1: One lost packet stalls every stream: HTTP/2 over TCP

A web page needs three files: a stylesheet **A**, a script **B** and an image **C**. With HTTP/2 the browser asks for all three at once over a single TCP connection. The server interleaves their bytes. Say the server sends six packets in this order: A1, B1, C1, A2, B2, C2. The network loses packet B1 on the way.

Which files can the browser use before the server resends B1? Your intuition probably says "A and C, they arrived complete". With TCP the answer is: only A1, the bytes before the hole.

Recall from *TCP/IP for engineers: sockets, handshakes, flow and congestion control*: TCP gives the application **one ordered byte stream**. When a segment is missing, the kernel keeps every later byte in its receive buffer. The kernel hands nothing past the gap to the application until the retransmission fills the gap.

HTTP/2 multiplexes many requests as **streams** (numbered, interleaved request and response pairs) inside that one byte stream. But TCP cannot see the streams. RFC 9114 puts it plainly: because HTTP/2's multiplexing "is not visible to TCP's loss recovery mechanisms, a lost or reordered packet causes all active transactions to experience a stall regardless of whether that transaction was directly impacted by the lost packet." This stall is **head-of-line (HOL) blocking** at the transport layer.

**Predict:** In the six-packet example, the server sends one packet per millisecond, and each packet arrives 50 ms after it leaves. The server resends the lost B1 when it sees three later packets acknowledged. The new B1 arrives at 154 ms. Over TCP, when does the browser get all of the stylesheet A?

*Answer:* At **154 ms**, the same moment as B. A2 arrived at 53 ms, but A2 sits behind the hole that B1 left in TCP's single byte stream. The stylesheet was complete in the kernel's buffer for about 100 ms, and the browser could not read it.

**Animation: When each file becomes usable: TCP versus QUIC (simplified model)**
1. Simplified model: 6 packets sent 1 ms apart, 50 ms one way. A1 arrives at 50 ms and is delivered. B1 is lost, so the TCP stream now has a hole at 51 ms.
2. C1, A2, B2 and C2 arrive by 55 ms. TCP buffers all of them behind the hole: none can be delivered, even though A and C are complete.
3. The ack for B2, the third packet after the hole, reaches the sender at 104 ms, B1 is declared lost and resent, and arrives at 154 ms. Only then does TCP release everything at once.
4. Same packets over QUIC, where each file is its own transport stream. A completes at 53 ms and C at 55 ms. Only B, which actually lost data, waits until 154 ms.

QUIC's fix is to move streams **into the transport**. QUIC reassembles each stream separately. In the words of the Google team that built the first version, "loss of a single packet blocks only streams with data in that packet" ([Langley et al., SIGCOMM 2017](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/46403.pdf)).

Some things are still shared across the whole connection. Congestion control is per connection. RFC 9114 describes QUIC as "providing reliability at the stream level and congestion control across the entire connection." A loss still slows the sending rate for every stream. But the loss no longer freezes delivery of data that already arrived.

> **warn:** QUIC does not remove every kind of head-of-line blocking. QUIC still delivers the bytes **within** one stream in order. Some packets carry frames (pieces of data) from three streams. If the network loses such a packet, the loss blocks all three streams. Header compression can also bring back blocking between streams. The QPACK lesson shows how HTTP/3 limits that problem.

Why not open several TCP connections, as browsers did for HTTP/1.1? RFC 9114 notes that this approach "has a negative impact on congestion control and network efficiency, since TCP does not share congestion control across multiple connections." Each connection also pays for its own handshakes. Handshakes are the topic of the next lesson.

> **key:** TCP has a single ordered byte stream, so one lost packet stalls every multiplexed request. QUIC makes streams a transport concept. A loss then delays only the streams whose data was in the lost packet.

**Quiz:** An HTTP/2 connection carries streams 5 and 7. The network loses a packet that holds only stream 5 data. The next packet, which holds the rest of stream 7, arrives. What does the browser see for stream 7?
A. TCP delivers stream 7 at once, because HTTP/2 frames carry stream IDs
B. TCP discards stream 7, and the browser must request it again
C. Nothing until the server resends the stream 5 packet, because TCP holds every byte after the gap
D. TCP reorders the bytes so that it delivers stream 7 first

*Answer:* C. Nothing until the server resends the stream 5 packet, because TCP holds every byte after the gap. TCP does not know about HTTP/2 streams. TCP only knows byte positions, and it will not deliver any byte past a missing one. The stream 7 bytes wait in the kernel buffer until the retransmission fills the gap.

**Quiz:** Over QUIC, a single packet carried STREAM frames for streams 0, 4 and 8. The network lost that packet. Which streams does the loss delay?
A. Streams 0, 4 and 8, since each had data in the lost packet
B. Only stream 0, the lowest ID
C. None, QUIC streams never block
D. Every stream on the connection

*Answer:* A. Streams 0, 4 and 8, since each had data in the lost packet. With per-stream delivery, a loss delays exactly the streams that had data in the lost packet. Here, that is all three streams. Streams with no data in that packet continue to receive data.

## Lesson 2: Round trips, middleboxes and kernels: three more reasons

Head-of-line blocking was one problem. The second problem is **setup latency**. A round trip (RTT, round-trip time) is the time for a message to reach the peer and for the reply to come back. Count the round trips before the first byte of a response arrives over TCP with TLS 1.3:

1. TCP handshake: SYN, SYN-ACK. One RTT.
2. TLS 1.3 handshake: ClientHello, then the server's flight. One RTT (*TLS and PKI in practice* shows each message).
3. The HTTP request and the start of its response. One RTT.

That is **3 RTTs**. TLS 1.2 needs two round trips, so with TLS 1.2 the count is 4. At a 100 ms RTT, you wait 300 ms or 400 ms before the first useful byte.

QUIC merges the transport and cryptographic handshakes into one exchange. So a new connection needs **1 RTT** of setup, and the response starts to arrive after 2 RTTs. Returning clients can use **0-RTT** and send the request in the very first flight. Then the response begins after 1 RTT. Move the slider below. The gap grows linearly with RTT, so long, lossy mobile paths gain the most.

**Animation: Time to first response byte versus round-trip time**
1. Each handshake round trip adds one RTT before the request can leave. At 100 ms, TCP with TLS 1.3 needs 300 ms to the first response byte.
2. A new QUIC connection folds transport and crypto setup into one RTT: 200 ms at a 100 ms RTT.
3. With 0-RTT resumption the request rides in the first flight: 100 ms. At a 300 ms RTT the saving over TCP with TLS 1.3 is 600 ms.

These are idealised counts. They assume no loss and no server think time. They also ignore TLS 1.3 0-RTT over TCP and TCP Fast Open, which RFC 9308 notes some middleboxes block. Google measured its pre-standard QUIC in 2017. Over 20% of connections had a minimum RTT above 150 ms, and 10% had one above 300 ms. So the tail is long.

The third problem is **ossification**: the protocol becomes hard to change in practice. Middleboxes (firewalls, NATs, load balancers, traffic shapers) inspect and sometimes rewrite TCP headers. So a change to TCP breaks on paths that expect the old format. The same paper reports that simple TCP changes "are now expected to take upwards of a decade to see significant deployment."

QUIC's answer is to **encrypt and authenticate almost everything**, including transport fields such as packet numbers and acknowledgements. A middlebox cannot depend on fields that it cannot read. It also cannot change those fields, because the changed packet then fails authentication.

The fourth problem is **entrenchment**. TCP lives in operating system kernels, so an improvement to TCP waits on OS updates on billions of devices. QUIC runs in user space as a library on top of UDP. Langley et al. write that this design "enabled iterative changes to occur at application update timescales". QUIC uses UDP for two reasons. Middleboxes already pass UDP, and the OS only has to deliver datagrams.

> **warn:** The SIGCOMM 2017 numbers describe Google's pre-standard QUIC (gQUIC), which used its own crypto handshake. The IETF QUIC of RFC 9000 uses TLS 1.3 instead. The motivations carried over. The exact measurements do not transfer.

> **key:** QUIC exists for four reasons:
> 
> - per-stream loss recovery
> - one combined handshake
> - encrypted headers that middleboxes cannot ossify
> - a user-space implementation that can ship with the application

**Quiz:** At an 80 ms RTT, how much sooner does the first response byte arrive with a new QUIC connection than with TCP plus TLS 1.3? Use the idealised round-trip count.
A. 40 ms
B. 160 ms
C. 240 ms
D. 80 ms

*Answer:* D. 80 ms. TCP plus TLS 1.3 needs 3 RTT = 240 ms. A new QUIC connection needs 2 RTT = 160 ms. The difference is one RTT, 80 ms. 0-RTT would save another 80 ms.

**Quiz:** Why does QUIC encrypt transport-level fields such as packet numbers and ACKs, and not only the application data?
A. Encryption makes packets smaller
B. So middleboxes cannot inspect or modify them and the protocol can keep evolving
C. Because UDP requires encrypted payloads
D. To speed up congestion control

*Answer:* B. So middleboxes cannot inspect or modify them and the protocol can keep evolving. TCP is so hard to change because middleboxes parse and rewrite its headers. QUIC encrypts and authenticates its transport fields, so no box can come to depend on them. That protection keeps QUIC able to change.

## Lesson 3: QUIC in one picture: datagrams, packets, frames and streams

Before any detail, here is the whole shape. An HTTP/3 request travels like this:

- The **application** (HTTP/3) writes bytes to a **stream**.
- QUIC cuts stream bytes into **frames**. A STREAM frame says "stream 4, bytes 0 to 999".
- QUIC packs frames into a **QUIC packet**: a small header, then an encrypted payload that holds one or more frames.
- One or more packets go into a **UDP datagram**, which travels in an IP packet.

A **connection** is the shared state between client and server. Each endpoint chooses **connection IDs**, and these IDs identify the connection. TCP identifies a connection by the IP address and port pair (the 4-tuple). QUIC does not.

**Animation: The HTTPS stack over TCP versus over QUIC**
1. Today's HTTPS over TCP: three separate layers. HTTP/2 multiplexes streams, TLS encrypts records, TCP in the kernel provides one reliable byte stream.
2. HTTP/3 over QUIC: QUIC takes over streams, reliability, congestion control and packet encryption. UDP only carries datagrams.
3. TLS 1.3 still performs the handshake, but its messages ride inside QUIC and QUIC uses the resulting keys. TLS records are not used: QUIC replaces the record layer.

RFC 9001 describes the TLS relationship: "instead of carrying TLS records over QUIC (as with TCP), TLS handshake and alert messages are carried directly over the QUIC transport, which takes over the responsibilities of the TLS record layer." The two protocols cooperate, but they are not strict layers. QUIC uses the TLS handshake, and TLS uses QUIC's reliable, ordered delivery.

Everything in a packet's payload is a **frame**. Here are the frames you will meet most often, with type values from RFC 9000:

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

Two rules keep this design simple:

1. A short-header packet (the compact form used after the handshake) has no length field. So it must be the last packet in a datagram.
2. QUIC retransmits frames, not packets. If the network loses a packet, QUIC sends the information from its frames again. That information goes in **new** frames inside **new** packets.

The loss-detection lesson explains the second rule.

> **key:** A datagram holds packets. A packet holds encrypted frames. STREAM frames carry pieces of streams. Connection IDs name the connection, not addresses.

**Quiz:** Which statement about QUIC and TLS 1.3 is correct?
A. QUIC carries TLS handshake messages in CRYPTO frames and protects packets itself with keys from the handshake
B. QUIC sends TLS records inside STREAM frames, exactly as HTTPS does over TCP
C. QUIC uses its own cryptographic handshake and does not use TLS
D. TLS encrypts the UDP header

*Answer:* A. QUIC carries TLS handshake messages in CRYPTO frames and protects packets itself with keys from the handshake. RFC 9001 says that TLS handshake and alert messages go directly over QUIC, in CRYPTO frames. QUIC takes over the record layer's job of protecting data, and it uses keys that TLS derives. The UDP header stays unencrypted.

**Quiz:** Why can a 1-RTT (short header) packet only be the last packet in a UDP datagram?
A. It is always the largest packet
B. QUIC does not encrypt short headers
C. It has no Length field, so the receiver cannot tell where it ends except at the end of the datagram
D. The spin bit must be at the end

*Answer:* C. It has no Length field, so the receiver cannot tell where it ends except at the end of the datagram. Long-header packets carry a Length field. The receiver uses that field to find the next coalesced packet. The short header omits the field to save bytes, so the packet must run to the end of the datagram.

## Lesson 4: Reading the wire: variable-length integers and two header forms

QUIC writes almost every number (stream IDs, offsets, lengths, frame types) as a **variable-length integer**, or varint. Small numbers take one byte. Huge numbers take eight.

The rule from RFC 9000: the **top two bits** of the first byte give the length. `00` means 1 byte, `01` means 2, `10` means 4, `11` means 8. The remaining bits are the value, read big-endian (network byte order). So the usable bits are 6, 14, 30 or 62.

Tiny example: the byte `0x25` is `00100101`. The top bits are `00`, so the varint is one byte long. The value is `100101` in binary, which is 37.

$$
\text{length} = 2^{\,b_7 b_6} \text{ bytes},\qquad \max = 2^{62}-1 = 4{,}611{,}686{,}018{,}427{,}387{,}903
$$
*The two-bit prefix is the base-2 logarithm of the length. The largest varint is also the largest packet number and the largest stream ID.*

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
*A varint encoder and decoder in Python. We check them against the sample values in RFC 9000.*

Output:
```
37 25
15293 7bbd
494878333 9d7f3e7d
151288809941952652 c2197c5eff14e88c
37
```
The last line shows that a value does not have to use the shortest form: `0x4025` is a two-byte encoding of 37. RFC 9000 allows longer forms everywhere except the frame type. The frame type must use the minimum length.

Packets come in two header forms. The top bit of the first byte tells them apart.

- **Long header** (top bit 1): QUIC uses this form before 1-RTT keys exist. It carries a 4-byte **Version**, then the Destination and Source Connection IDs. A 1-byte length comes before each connection ID, and each ID is at most 20 bytes in version 1. The two type bits name the packet: `0x00` Initial, `0x01` 0-RTT, `0x02` Handshake, `0x03` Retry.
- **Short header** (top bit 0): QUIC uses this form for 1-RTT packets after the handshake is complete. It has no version and no Source Connection ID. It has only the Destination Connection ID. The receiver already knows the length of that ID, because the receiver chose it.

The second bit is the **fixed bit**. It is always 1 in version 1, so QUIC can share a port with other UDP protocols.

**Animation: First byte of a short-header (1-RTT) packet, bit by bit**
1. Bit 7 is the header form: 0 for short. Bit 6 is the fixed bit, always 1 in QUIC version 1.
2. Bit 5 is the latency spin bit, the one bit left visible on purpose so networks can estimate RTT. More in the production lesson.
3. Reserved bits, the key phase bit (which 1-RTT key generation is in use) and the 2-bit packet number length are all hidden by header protection.

RFC 8999, *Version-Independent Properties of QUIC*, freezes only a few things for every future version:

- the header form bit
- the version field and connection ID fields of the long header
- the destination connection ID of the short header

Everything else may change between versions. The short list is deliberate: it is all that a middlebox may rely on.

**Quiz:** What value does the single byte 0x3f encode, and what about 0x40 0x40?
A. 63 and 16448
B. 63 and 64
C. -1 and 64
D. 0x3f is invalid

*Answer:* B. 63 and 64. 0x3f has prefix 00 (one byte) and value 111111 = 63, the largest one-byte varint. 0x4040 has prefix 01 (two bytes). Masking gives 0x0040 = 64.

**Quiz:** A middlebox wants to classify QUIC traffic, and the method must keep working for future QUIC versions. Which field can it safely rely on?
A. The spin bit
B. The packet number length bits
C. The long packet type bits
D. The long header's Version and connection ID fields

*Answer:* D. The long header's Version and connection ID fields. RFC 8999 promises only its invariants (the properties that stay the same) across versions. The spin bit and the type bits are version specific. QUIC version 2 even changed the long-header type codes.

## Lesson 5: Packet numbers: three spaces, never reused, sent truncated

Every QUIC packet (except Version Negotiation and Retry) has a **packet number**, an integer from 0 to $2^{62}-1$. Two rules make packet numbers different from TCP's sequence numbers:

1. Packet numbers count **packets**, not bytes. The Offset field in STREAM frames tracks stream positions separately.
2. A packet number is **never reused**. A retransmission gets a fresh, higher packet number.

Tiny example: packet 7 carried bytes 0 to 999 of stream 4, and the network lost it. The sender sends the same bytes again in packet 12. When an ACK for 12 arrives, the sender knows exactly which transmission arrived. TCP resends the same sequence numbers, so TCP cannot always tell.

A **packet number space** is a separate sequence of packet numbers. There are three spaces, and each one starts at 0:

- **Initial** space: Initial packets.
- **Handshake** space: Handshake packets.
- **Application data** space: 0-RTT and 1-RTT packets.

Each space uses different encryption keys. The ACK for a packet must travel in a packet of the same space. RFC 9000 says this rule "enforces cryptographic separation between the data sent in the different packet number spaces." 0-RTT and 1-RTT share a space to make loss recovery simpler.

**Animation: Three packet number spaces during a client's handshake**
1. The client's first packet is Initial 0 (ClientHello). After the server replies, it acknowledges with Initial 1.
2. Handshake packets restart at 0 in their own space, protected with Handshake keys. Handshake 0 carries the client's Finished.
3. 1-RTT packets restart at 0 again in the application data space. Three packets can share the number 0 because they live in different spaces with different keys.

A full 62-bit number in every header would waste bytes. So the header carries only the **low 1 to 4 bytes**. The sender must use enough bits to cover more than twice a certain range. That range runs from the largest packet the peer has acknowledged to the packet the sender is sending now.

RFC 9000's example: the largest acknowledged packet is `0xabe8b3`, and the sender is sending `0xac5c02`. The two are 29,519 packets apart. Twice that is 59,038, which fits in 16 bits, so the sender sends 2 bytes.

The receiver reconstructs the full number. It chooses the value that ends in the received bits and is **closest to the next expected packet number**. The next expected number is the largest received plus one.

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
*The decoding algorithm from RFC 9000 Appendix A.3. Output: 0xa82f9b32, the worked answer in the RFC.*

**Predict:** The largest packet received is 0xa82f30ea. Then a packet arrives whose 16-bit truncated number is 0x9b32. Why is the answer 0xa82f9b32 and not 0xa82e9b32, one window lower?

*Answer:* The receiver expects about `0xa82f30eb`. Replace the low 16 bits to get the candidate `0xa82f9b32`. That candidate is `0x6a47` (27,207) above expected, inside the half window of `0x8000` (32,768). `0xa82e9b32` would be 38,329 below expected. That is slightly outside the half window of 32,768, so it cannot be right. That is why the sender must use twice the outstanding range: the rule guarantees exactly one candidate in the window.

> **tip:** No reuse also means no **retransmission ambiguity** (doubt about which copy of resent data an ACK refers to). Every ACK maps to exactly one transmission, so every ACK can give a clean RTT sample. RFC 9002 says this design "eliminates significant complexity from QUIC's interpretation of TCP loss detection mechanisms."

> **key:** Packet numbers count packets and never repeat. They live in three separate spaces. They travel as 1 to 4 low-order bytes, and the receiver expands those bytes relative to the largest number it has seen.

**Quiz:** A QUIC sender detects the loss of packet 41, which carried stream 0 bytes 4000 to 4999. What does it send?
A. Packet 41 again, byte for byte
B. Nothing: QUIC streams are unreliable
C. A new packet with a higher number containing a new STREAM frame for stream 0 at offset 4000
D. A RESET_STREAM for stream 0

*Answer:* C. A new packet with a higher number containing a new STREAM frame for stream 0 at offset 4000. QUIC never reuses packet numbers, and it does not retransmit whole packets. The lost information, here stream bytes at offset 4000, goes out again in a new STREAM frame inside a new packet.

**Quiz:** Why does a server acknowledge a client's Initial packet in an Initial packet, and not in a 1-RTT packet?
A. Acknowledgements must stay in the same packet number space, protected by that space's keys
B. 1-RTT packets cannot carry ACK frames
C. Initial packets are smaller
D. The client has no 1-RTT keys yet, so it is arbitrary

*Answer:* A. Acknowledgements must stay in the same packet number space, protected by that space's keys. Each packet number space is a separate context for processing and acknowledging packets, with its own keys. Only an Initial packet can acknowledge an Initial packet.

## Lesson 6: Packet protection: Initial keys anyone can compute

QUIC encrypts the payload of each packet with an **AEAD** (authenticated encryption with associated data) cipher such as AES-128-GCM. The cipher encrypts the payload. It also authenticates the header, so the receiver detects any change to the header. The packet number feeds into the **nonce** (the per-message value an AEAD needs). So the nonce gives another reason why a packet number must never repeat.

There are four sets of keys, one per encryption level: Initial, 0-RTT, Handshake and 1-RTT. The last three come from the TLS 1.3 key schedule, covered in *TLS and PKI in practice*. The Initial keys are different, and they are worth a close look.

The very first packet of the client must be protected, but the two sides have not agreed on any keys yet. So RFC 9001 derives **Initial keys** from a public value. That value is the Destination Connection ID that the client picked for its first packet, combined with a fixed salt published in the RFC:

`initial_secret = HKDF-Extract(0x38762cf7f55934b34d179ae6a4c80cadccbb7f0a, client_dcid)`

Next, HKDF-Expand-Label with the labels "client in" and "server in" gives one secret per direction. Then the labels "quic key", "quic iv" and "quic hp" turn each secret into an AEAD key, an IV and a header protection key. (HKDF is a standard key-derivation function built from HMAC.)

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
*The code derives the Initial keys of a client with only the Python standard library.*

Output:
```
client secret c00cf151ca5be075ed0ebfb5c80323c4 ...
key 1f369613dd76d5467730efcbe3b1a22d
iv  fa044b2f42a3fd3b46fb255c
hp  9f50449e04a0e810283a1e9933adedd2
```
Every value matches RFC 9001 Appendix A.1. So **anyone who sees the first packet can decrypt Initial packets**. That includes any on-path observer (a device that sees the packets as they pass). QUIC does this by design: Initial protection is not about secrecy. It has two jobs:

- It stops off-path attackers (who cannot see the packets) from injecting packets, because they must see the connection ID.
- It stops middleboxes from reading or rewriting packets unless they do deliberate work.

The TLS handshake itself then gives the real confidentiality and authentication.

**Animation: From connection ID to protected Initial packet**
1. Both inputs are visible on the wire or in the RFC: the client's first Destination Connection ID and the version 1 salt.
2. HKDF-Extract mixes them into initial_secret. The server, and any observer, can compute the same value from the first packet.
3. HKDF-Expand-Label with "client in" and "server in" gives a secret for each direction, then key, IV and header protection key.

**Header protection** is the second layer. The sender applies it after it encrypts the payload:

1. Take a 16-byte sample of the ciphertext, starting 4 bytes after the packet number begins.
2. Encrypt the sample with the hp key.
3. XOR the result into the packet number bytes and the low bits of the first byte.

On a short header, the XOR hides the reserved bits, the key phase and the packet number length.

The goal is again anti-ossification and privacy. An observer cannot read packet numbers, so it cannot track loss or correlate packets across paths by their numbers. QUIC version 2 (RFC 9369) uses a different salt. So a box built to parse version 1 Initial packets cannot parse version 2.

> **warn:** Initial packets look encrypted, but anyone can read them. Do not assume that a ClientHello inside QUIC is hidden from the network. The server name (SNI) in the ClientHello is visible unless the client uses Encrypted Client Hello (ECH, RFC 9849). The same is true over TCP.

**Quiz:** An attacker on the same Wi-Fi network captures the first QUIC Initial packet of a client. What can the attacker do with it?
A. Nothing, because Initial packets are encrypted with keys from the TLS handshake
B. Decrypt all later 1-RTT traffic as well
C. Forge the server's certificate
D. Decrypt it, because Initial keys derive from the visible Destination Connection ID and a public salt

*Answer:* D. Decrypt it, because Initial keys derive from the visible Destination Connection ID and a public salt. By design, anyone who sees the packet can compute the Initial keys. Handshake and 1-RTT keys come from the TLS (EC)DHE exchange, so the attacker cannot read later traffic.

**Quiz:** Why does header protection hide the packet number, and not leave it in the clear?
A. To save bytes
B. So observers cannot track losses or link packets by their numbers, and cannot come to depend on the field
C. Because AEAD cannot authenticate it otherwise
D. Header protection replaces payload encryption

*Answer:* B. So observers cannot track losses or link packets by their numbers, and cannot come to depend on the field. Header protection keeps packet numbers away from on-path observers. This helps privacy, because nobody can correlate packets across migrations. It also keeps middleboxes from relying on packet numbers.

## Lesson 7: The 1-RTT handshake: TLS 1.3 carried in CRYPTO frames

Here is the whole handshake, packet by packet, from Figure 5 of RFC 9000. The notation works like this:

- `Initial[0]` is an Initial packet with packet number 0.
- `CRYPTO[CH]` is a CRYPTO frame that carries the TLS ClientHello.

CRYPTO frames have their own offsets, which start at 0 in each packet number space. So TLS gets an ordered byte stream for each encryption level.

The ClientHello carries the client's key share, the ALPN list and a TLS extension with QUIC's **transport parameters**. ALPN (Application-Layer Protocol Negotiation) is the TLS extension in which the client names the application protocols it speaks, for example `h3`. Transport parameters are limits such as `initial_max_data` and `max_idle_timeout`. They travel inside the TLS handshake, so the handshake authenticates them.

**Animation: QUIC 1-RTT handshake, after RFC 9000 Figure 5**
1. Flight 1: an Initial packet with the ClientHello, padded so the datagram is at least 1200 bytes. It includes the client's key share and transport parameters.
2. The server answers in one flight, usually coalesced into few datagrams: an Initial with ServerHello and an ACK, then a Handshake packet with the rest of TLS: EncryptedExtensions (EE), Certificate, CertificateVerify (CV) and Finished (FIN).
3. The server can already send 1-RTT data (0.5-RTT data), for example its HTTP/3 SETTINGS on stream 3 (the RFC figure shows a generic stream), before hearing back from the client.
4. One RTT in, the client has verified the certificate and sends its Finished. In the same flight it sends its first request on stream 0.
5. The server confirms the handshake with HANDSHAKE_DONE and returns the response. Handshake keys can now be thrown away; Initial keys were dropped as soon as Handshake packets started flowing.

Compare QUIC with TCP plus TLS 1.3. Over TCP, the request cannot leave until the TCP handshake (1 RTT) and the TLS handshake (1 more RTT) are done. QUIC's first flight does both at once, so the request leaves after 1 RTT. RFC 9000 notes the whole handshake "could consist of as few as four UDP datagrams."

**Handshake confirmed** is a precise state in RFC 9001:

- The server considers the handshake confirmed when TLS completes. The server must then send HANDSHAKE_DONE.
- The client considers the handshake confirmed when HANDSHAKE_DONE arrives. Optionally, the client can also do so when the server acknowledges one of its 1-RTT packets.

Several rules depend on this moment. For example, an endpoint must not start connection migration before the handshake is confirmed.

Here are the transport parameters worth knowing (RFC 9000 Section 18.2):

- `initial_max_data`, `initial_max_stream_data_bidi_local` and related parameters: the starting flow-control credit.
- `initial_max_streams_bidi` and `initial_max_streams_uni`: how many streams the peer may open.
- `max_idle_timeout`: close the connection after this many milliseconds of silence.
- `max_ack_delay`: how long this endpoint may delay ACKs (default 25 ms). `ack_delay_exponent` (default 3).
- `active_connection_id_limit`: how many connection IDs the endpoint will store (at least 2).
- `disable_active_migration`: asks the peer not to migrate.

> **tip:** The server must authenticate the connection IDs too. Both sides put the connection IDs they used into their transport parameters: `initial_source_connection_id`, and on the server also `original_destination_connection_id`. If an attacker rewrites IDs in the clear headers, the authenticated handshake catches the change.

> **key:** One flight from the client carries the transport hello and the TLS ClientHello together. After one round trip, both sides have keys. So the client's Finished and its first request travel in the same flight.

**Quiz:** Why does QUIC send transport parameters inside the TLS handshake, and not in a separate QUIC frame?
A. So they are authenticated by the handshake and an attacker cannot tamper with limits or connection IDs
B. TLS compresses them
C. Because CRYPTO frames are faster
D. They are not: they are sent in STREAM frames

*Answer:* A. So they are authenticated by the handshake and an attacker cannot tamper with limits or connection IDs. RFC 9000 requires an authenticated exchange of transport parameters. A TLS extension puts them under the handshake transcript, so any change to them makes the handshake fail.

**Quiz:** In a fresh 1-RTT handshake, when can the client send its first HTTP request?
A. In its very first Initial packet
B. After 2 RTTs, once HANDSHAKE_DONE arrives
C. After 1 RTT, in the same flight as its TLS Finished
D. After 3 RTTs, as with TCP and TLS

*Answer:* C. After 1 RTT, in the same flight as its TLS Finished. When the server's flight arrives, the client has 1-RTT keys. So the client sends Finished and the request together. A request in the first flight needs 0-RTT, which requires a previous connection.

## Lesson 8: Anti-amplification, Retry and address validation

UDP has no handshake of its own, so a server cannot tell whether the source address of a packet is real. An attacker could send a small spoofed Initial with the **victim's** address as the source. The server would then send its large handshake flight to the victim (certificates are big). That is an **amplification attack**: the attacker spends little bandwidth to aim much more traffic at someone else.

QUIC's rule comes from RFC 9000 Section 8. Until a peer's address is validated, an endpoint "MUST limit the amount of data it sends to the unvalidated address to three times the amount of data received from that address." This rule is the **anti-amplification limit**.

The same rule is why clients pad: "Clients MUST ensure that UDP datagrams containing Initial packets have UDP payloads of at least 1200 bytes." A 1200-byte Initial gives the server a budget of 3 x 1200 = 3600 bytes before validation.

A small example: suppose the server's first flight (ServerHello, certificate chain, CertificateVerify, Finished) is 5000 bytes. The server can send 3600 bytes. Then it must stop, with 1400 bytes still to go, until another datagram arrives from the client. The client's ACK arrives one RTT later and raises the budget. But the handshake now takes an extra round trip. Smaller certificate chains avoid this delay.

**Animation: Server bytes allowed before the client's address is validated**
1. The client's padded Initial is 1200 bytes, so the server may send at most 3600 bytes to that address.
2. Hypothetical 5000-byte server flight: 3600 bytes fit, 1400 bytes must wait for the client to send more.
3. One RTT later the client's next flight (here 1200 more bytes) raises the budget to 7200, and processing its Handshake packet validates the address. The last 1400 bytes went out a round trip late.

How does validation happen? A packet protected with Handshake keys proves that the peer processed the server's Initial. So "once an endpoint has successfully processed a Handshake packet from the peer, it can consider the peer address to have been validated."

A server under attack can validate **before** it does any expensive work. It sends a **Retry** packet that contains a **token**, and the client must repeat its Initial with that token. Only a client that actually receives packets at its claimed address can return the token. The server does not need to keep any state until then, because the token can encode the address and a timestamp, protected by a key that only the server knows. The cost is one extra round trip.

**Animation: Address validation with a Retry packet**
1. The client sends its padded Initial with the ClientHello.
2. A server that wants proof of address replies with Retry: a token and a new connection ID. It keeps no per-connection state.
3. The client resends its Initial, now carrying the token. This costs one extra RTT.
4. The token checks out, so the address is validated and the handshake continues with no amplification limit.

A server can avoid that round trip on every visit. It gives the client a token for next time in a **NEW_TOKEN** frame. The client includes the token in the Initial of a later connection. The server can then treat the address as validated at once.

The 3x rule also applies later, when a client migrates to a new address. A server **must** count all bytes it receives from the address, even in packets it discards.

> **warn:** Retry adds a full round trip. Servers typically send Retry only when they are under load or attack, not for every connection. A fresh NEW_TOKEN from a previous visit gives similar assurance for free.

> **key:** Before an address is proven, send at most three times what you received. A client Initial padded to 1200 bytes raises that budget. Retry or NEW_TOKEN tokens prove an address without extra server state.

**Quiz:** A client sends a single 1200-byte Initial. The server's handshake flight is 4000 bytes. What happens?
A. The server sends all 4000 bytes immediately
B. The server sends up to 3600 bytes and waits for more data from the client before sending the rest
C. The server must send a Retry
D. The server drops the connection

*Answer:* B. The server sends up to 3600 bytes and waits for more data from the client before sending the rest. Before validation, the server may send three times what it received: 3600 bytes. The remaining 400 bytes wait until the client sends again, typically an ACK. That wait costs extra time.

**Quiz:** Why must a client pad its first Initial datagram to at least 1200 bytes?
A. To fill the path MTU exactly
B. Because TLS requires 1200-byte records
C. To confuse traffic analysis
D. So the server's 3x anti-amplification budget is large enough for a typical handshake flight, and to check the path carries 1200-byte datagrams

*Answer:* D. So the server's 3x anti-amplification budget is large enough for a typical handshake flight, and to check the path carries 1200-byte datagrams. A larger client datagram lets the server send more before validation. It also confirms that the path supports QUIC's minimum datagram size of 1200 bytes, which every QUIC path must carry.

## Lesson 9: 0-RTT resumption: the request in the first flight

A returning client can skip the wait entirely. At the end of an earlier connection, the server sent a TLS **NewSessionTicket**. On the next visit, the client offers that ticket in its ClientHello. In the same datagram, the client sends **0-RTT packets** that carry its request, encrypted with keys derived from the ticket. The response can start to arrive after a single round trip.

QUIC does not use the early data records of TLS. Instead, RFC 9001 gives a new job to the ticket's `max_early_data_size` field. The field must hold the sentinel `0xffffffff` to say "QUIC 0-RTT accepted". The server's `initial_max_data` transport parameter then limits the amount of early data. The lab at the end of this course prints exactly that `max_early_data_size` value from a real ticket.

**Animation: Time to the first response byte at a 100 ms RTT**
1. TCP plus TLS 1.3: a TCP round trip, a TLS round trip, then the request round trip. The first response byte arrives at 300 ms.
2. New QUIC connection: one combined handshake round trip, then the request. 200 ms.
3. 0-RTT: the request travels with the ClientHello, so the response starts after one round trip, 100 ms. The handshake finishes in parallel.

0-RTT only works if the client sends within limits that the server will still honour. So the client **remembers** the server's transport parameters from the earlier connection and obeys them for its 0-RTT data. Some parameters are specific to a path or a connection, so RFC 9000 says the client must **not** remember them: `ack_delay_exponent`, `max_ack_delay`, the connection ID parameters, `preferred_address` and `stateless_reset_token`.

HTTP/3 adds the same rule one level up. The client uses the server's remembered HTTP/3 SETTINGS. The rule for the server is: "if the server cannot determine that the settings remembered by a client are compatible with its current settings, it MUST NOT accept 0-RTT data."

The server can **reject** 0-RTT. To do so, it sends EncryptedExtensions without the early_data extension. Then RFC 9001 says the client "MUST reset the state of all streams". The client sends everything again as 1-RTT data. Nothing is lost except the time saved.

The real cost is **replay**. Early data depends only on the ticket and the client's values. The server has not yet added anything fresh, so an attacker can copy the flight and send it again.

*TLS and PKI in practice* explains the attack and the TLS-level defences. RFC 9001 adds that QUIC's own frames are safe to replay. Their processing is idempotent (a second copy has the same effect as the first). So the risk is entirely in what the **application** does with the request.

> **warn:** RFC 9114 requires HTTP/3 servers to apply the anti-replay rules of RFC 8470 when they accept 0-RTT. Under those rules, a server accepts only early requests that are safe to repeat. It answers anything else with 425 Too Early, so the client retries after the handshake. If a POST that moves money arrives in 0-RTT data, the server must never process it.

**Predict:** A shop enables 0-RTT. Which requests should its server accept as early data: GET /products, GET /cart, POST /checkout?

*Answer:* **GET /products** is the clear case: a replay returns the same page. **GET /cart** is safe if it has no side effects, though a replayed request can still leak timing or load. The server must refuse **POST /checkout** with 425 Too Early. An attacker who captures and resends the flight could place the order twice. The rule is about side effects, not about the method name.

> **key:** 0-RTT sends the request with the ClientHello. It uses keys from a saved ticket and remembered limits. 0-RTT saves a full RTT, but an attacker can replay the data. So only safe requests with no side effects, such as GET, belong in 0-RTT data. Servers can answer other requests with 425 Too Early.

**Quiz:** A server rejects a client's 0-RTT attempt. What happens to the request the client sent as early data?
A. It is lost; the user sees an error
B. The server processes it anyway because it was already decrypted
C. The client resets its streams and resends the request after the handshake, as 1-RTT data
D. The client must open a new connection over TCP

*Answer:* C. The client resets its streams and resends the request after the handshake, as 1-RTT data. Rejection is a normal outcome. RFC 9001 says the server must not process 0-RTT packets it rejected. The client must reset stream state and send again with 1-RTT keys.

**Quiz:** Why must a client not reuse the remembered max_ack_delay from a previous connection when sending 0-RTT?
A. It describes timing on the old connection and path, so RFC 9000 requires the server's new value or the default
B. It is too large to store
C. max_ack_delay is secret
D. 0-RTT packets are never acknowledged

*Answer:* A. It describes timing on the old connection and path, so RFC 9000 requires the server's new value or the default. RFC 9000 Section 7.4.1 lists ack_delay_exponent and max_ack_delay among the parameters that must not be remembered. The client uses the value from the new handshake, or the default if the value is absent.

## Lesson 10: Streams: IDs, offsets and independent delivery

A **stream** is an ordered, reliable byte sequence inside a connection. To open a stream, either side only needs to send data on it: no handshake, no extra round trip. A single STREAM frame can open a stream, carry data and close it.

Streams are **bidirectional** (both sides send) or **unidirectional** (only the opener sends). Each stream has a 62-bit **stream ID**, and the two lowest bits of the ID give the kind of stream:

- bit 0 (`0x01`): who opened it. 0 for the client, 1 for the server.
- bit 1 (`0x02`): direction. 0 for bidirectional, 1 for unidirectional.

So client bidirectional streams are 0, 4, 8, 12 and so on; server bidirectional are 1, 5, 9; client unidirectional 2, 6, 10; server unidirectional 3, 7, 11.

**Animation: Decoding stream IDs from their two low bits**
1. Bit 0 picks the opener: even IDs are client streams, odd IDs are server streams.
2. Bit 1 picks the direction: IDs 2, 3, 7 and 10 have it set, so they are unidirectional.
3. HTTP/3 puts each request on a client bidirectional stream: 0, 4, 8. The lab at the end shows exactly these IDs.

The type byte of a STREAM frame is `0x08` to `0x0f`. Its three low bits are flags: **OFF** (`0x04`, an Offset field is present), **LEN** (`0x02`, a Length field is present) and **FIN** (`0x01`, this frame ends the stream). The body is:

`Stream ID (varint), [Offset (varint)], [Length (varint)], Stream Data`

The receiver places data by stream ID and offset. It buffers anything that arrives early and delivers bytes in order for each stream. If the same offset arrives twice, the bytes must be identical. A sender that changes them commits a protocol violation. The **final size** of a stream is the offset plus the length of the FIN frame. Once the final size is known, it can never change.

**Animation: Reassembling stream 4 from out-of-order STREAM frames**
1. Each cell is 100 bytes. A frame with offset 200, length 200 arrives first (packet order is not stream order). It is buffered: there is a hole at 0 to 199.
2. Offset 0, length 200 arrives. Bytes 0 to 399 are now contiguous and are delivered to the application.
3. Offset 400, length 200 with FIN arrives. Final size is 400 + 200 = 600 bytes; the stream is complete. Other streams were never held up by stream 4's hole.

Either side can also end a stream early, one direction at a time:

- **RESET_STREAM**: the sender abandons its side and states the final size. Then both ends agree on how much flow-control credit was used.
- **STOP_SENDING**: the receiver asks the peer to stop. The peer answers with RESET_STREAM.

HTTP/3 uses these frames to cancel a single request (for example, when a user clicks away) without touching other requests on the connection. RFC 9000 deliberately gives no way to exchange stream **priorities**. It leaves priorities to the application, and HTTP/3 handles them with RFC 9218 (a later lesson).

> **key:** The two low bits of a stream ID give the opener and the direction. STREAM frames carry an offset, so the receiver reassembles each stream on its own. A gap in one stream never blocks another.

**Quiz:** A client receives a STREAM frame for stream ID 5. What kind of stream is it?
A. Client-initiated, unidirectional
B. Server-initiated, unidirectional
C. Client-initiated, bidirectional
D. Server-initiated, bidirectional

*Answer:* D. Server-initiated, bidirectional. 5 is binary 101. Bit 0 is 1, so the server opened it. Bit 1 is 0, so it is bidirectional. Note that HTTP/3 itself does not use server-initiated bidirectional streams.

**Quiz:** A receiver holds bytes 0 to 999 of stream 8. A frame with offset 1000, length 1000 and FIN arrives. Later, a frame with data at offset 2000 arrives. What should the receiver do?
A. Append it: a later frame can extend a stream
B. Treat it as a FINAL_SIZE_ERROR, because the final size is fixed at 2000 bytes
C. Ignore the FIN and wait for more data
D. Reset every stream on the connection

*Answer:* B. Treat it as a FINAL_SIZE_ERROR, because the final size is fixed at 2000 bytes. The final size is the offset plus the length of the FIN frame: 1000 + 1000 = 2000. Once known, the final size cannot change. RFC 9000 says a receiver SHOULD treat data at or beyond the final size as a FINAL_SIZE_ERROR.

## Lesson 11: Flow control at two levels, plus limits on stream count

Flow control protects the **receiver's memory**. A fast or malicious sender must not make the receiver buffer data without limit. Congestion control protects the **network** instead. You met congestion control in *TCP/IP for engineers: sockets, handshakes, flow and congestion control*, and this course covers it later. QUIC does flow control at two levels at once:

- **Stream level**: a limit on the highest byte offset the sender may send on each stream. MAX_STREAM_DATA raises this limit.
- **Connection level**: a limit on the sum of bytes across all streams. MAX_DATA raises this limit.

A sender must respect both limits. The initial limits come from the transport parameters in the handshake.

Here is a tiny example. Each stream may receive up to 10,000 bytes, and the whole connection up to 16,000 bytes. The client wants to send 8,000 bytes on each of streams 0, 4 and 8. Streams 0 and 4 fit (16,000 total). Stream 8 gets nothing: the connection limit is used up, even though stream 8's own limit is untouched.

The limits are **absolute offsets**, not windows that slide automatically. As the application reads data, the receiver sends a new, larger limit. A limit that is lower than one already advertised has no effect.

**Animation: Bytes sent under stream and connection limits**
1. Stream limit 10,000 bytes each, connection limit 16,000. Stream 0 sends its 8,000 bytes.
2. Stream 4 sends 8,000. The connection total reaches 16,000, exactly the MAX_DATA limit.
3. Stream 8 is blocked by the connection limit, not its own. The sender should send DATA_BLOCKED so the receiver knows.
4. The application reads; the receiver sends MAX_DATA 24,000. Stream 8 can now send its 8,000 bytes.

How big should the limits be? Call the amount that a sender may still send its **credit**. RFC 9000 Section 4.3 says that if the peer's credit is not always larger than the **bandwidth-delay product** (BDP), "its receive throughput will be limited by flow control." The BDP is the link rate times the RTT: the amount of data in flight on a full path.

Here is an example. To fill a 100 Mbit/s path with a 50 ms RTT, you need 100,000,000 / 8 x 0.050 = **625,000 bytes** in flight. A fixed 64 KiB limit at 50 ms caps throughput at 65,536 x 8 / 0.050 = about **10.5 Mbit/s**. The speed of the link does not change that cap.

So implementations **autotune**: they grow the advertised credit based on the RTT and on how fast the application consumes data. TCP stacks do the same. RFC 9000 also warns that a receiver "MUST NOT wait for a STREAM_DATA_BLOCKED or DATA_BLOCKED frame" before it sends more credit. A receiver that waits could stall the sender for good.

$$
\text{throughput} \le \frac{\text{flow-control credit}}{\text{RTT}},\qquad \frac{65{,}536 \times 8\ \text{bit}}{0.050\ \text{s}} \approx 10.5\ \text{Mbit/s}
$$
*A sender can have at most one credit's worth of unacknowledged data per round trip.*

The third limit is on **how many streams** a peer may open, set separately for bidirectional and unidirectional streams. A peer may open only stream IDs below `max_streams x 4 + first_id_of_type`. With `initial_max_streams_bidi` = 100, a client may open bidirectional streams 0 to 396. RFC 9114 asks HTTP/3 servers to allow "at least 100 request streams" at a time. It also asks each peer to let the other open at least 3 unidirectional streams (control plus the two QPACK streams). MAX_STREAMS raises the limit as streams finish.

> **warn:** Stream count limits are a defence, not just tuning. *Network attacks and defences* covers HTTP/2 Rapid Reset, an attack where clients opened and cancelled streams as fast as possible. MAX_STREAMS bounds how many streams are open at once. But a server still has to watch how fast a client opens and cancels streams.

> **key:** QUIC limits bytes per stream, bytes per connection and the number of streams. To avoid a cap on throughput, credit must stay above the bandwidth-delay product.

**Quiz:** A receiver advertises 64 KiB of connection credit and raises it only once per RTT. The RTT is 100 ms. What is the best throughput the sender can reach?
A. About 5.2 Mbit/s
B. About 0.64 Mbit/s
C. About 52 Mbit/s
D. Unlimited, flow control does not affect throughput

*Answer:* A. About 5.2 Mbit/s. The sender can send at most 65,536 bytes per 100 ms: 65,536 x 8 / 0.1 = 5.24 Mbit/s. For this reason, receivers autotune their credit toward the bandwidth-delay product. The last option is wrong: credit below the BDP does cap throughput.

**Quiz:** The server sends initial_max_streams_uni = 3. Which unidirectional stream IDs may the client open?
A. 0, 4, 8
B. 2, 6, 10, 14
C. 2, 6, 10
D. 1, 2, 3

*Answer:* C. 2, 6, 10. Client unidirectional IDs start at 2 and go up by 4. With a limit of 3, the client may use only IDs below 3 x 4 + 2 = 14: 2, 6 and 10. HTTP/3 uses exactly three such streams: the control stream and the two QPACK streams.

## Lesson 12: ACK ranges and loss detection without ambiguity

A receiver reports what arrived with **ACK frames**. An ACK frame has three parts:

- **Largest Acknowledged**: the largest packet number that the frame acknowledges, written in full, not truncated.
- **ACK Delay**: how long the receiver held the ACK, in microseconds scaled by $2^{\text{ack\_delay\_exponent}}$.
- A list of ranges of received packets, newest first.

Here is a tiny example. The sender sent packets 6 to 20, and 11, 15 and 16 never arrived. The ACK frame encodes Largest 20 and First ACK Range 3 (so 17 to 20). Then it encodes Gap 1 and Range 2 (12 to 14), then Gap 0 and Range 4 (6 to 10).

**Animation: Decoding an ACK frame's ranges**
1. Largest Acknowledged 20, First ACK Range 3: packets 20 down to 20 - 3 = 17 arrived.
2. Gap 1: the next range's largest is 17 - 1 - 2 = 14, so 15 and 16 are missing. Range 2 covers 14 down to 12.
3. Gap 0: largest is 12 - 0 - 2 = 10, so only 11 is missing. Range 4 covers 10 down to 6. Missing overall: 11, 15, 16.

QUIC ACKs are like TCP SACK (selective acknowledgement) without its limits:

- There is no fixed cap on the number of ranges.
- ACKs cannot **renege**: an acknowledged packet stays acknowledged.
- Packet numbers are never reused, so each ACK refers to exactly one transmission.

**Loss detection** (RFC 9002) declares an unacknowledged packet lost when the peer has acknowledged a **later** packet and one of these conditions is true:

- **Packet threshold**: the sender sent the packet at least `kPacketThreshold` = 3 packets before the acknowledged one.
- **Time threshold**: the sender sent the packet more than `kTimeThreshold x max(smoothed_rtt, latest_rtt)` ago, with `kTimeThreshold` = 9/8 and at least `kGranularity` = 1 ms.

These rules adapt TCP's fast retransmit, SACK recovery and RACK. The thresholds tolerate some reordering, so the sender does not resend a packet that only arrives late.

**Predict:** In the ACK above, the largest acknowledged is 20 and the smoothed RTT is 100 ms. Which of the missing packets 11, 15 and 16 does the packet threshold declare lost right away?

*Answer:* **All three.** The packet threshold asks whether a later acknowledged packet is at least 3 numbers higher. Here 20 - 16 = 4, 20 - 15 = 5 and 20 - 11 = 9, and all are at least 3. Suppose packet 19 had been missing: the count would not qualify it, since 20 - 19 = 1. Packet 19 would wait for the time threshold, 9/8 x 100 = 112.5 ms after the sender sent it. The sender puts the contents of the lost packets into new frames in new packets.

What the sender resends depends on the frame, not the packet (RFC 9000 Section 13.3):

- Stream data goes in new STREAM frames, unless the stream was reset.
- The sender resends CRYPTO data until the peer acknowledges it.
- Flow-control frames carry the **current** limit, not the old one.
- The sender never resends ACK frames. A fresh ACK replaces them.
- The sender does not resend PING and PADDING at all.

Each ACK maps to exactly one transmission, so an ACK gives a clean RTT sample when two conditions are true. First, its largest acknowledged packet is newly acknowledged. Second, at least one newly acknowledged packet is ack-eliciting. An ack-eliciting packet has frames other than ACK, PADDING or CONNECTION_CLOSE, so the receiver must send an ACK for it. The sender measures the sample from that largest packet only, the one the ACK Delay refers to. The next lesson uses these samples for the RTT estimator and the probe timeout.

> **tip:** RFC 9002 notes that reordering may be more common for QUIC than for TCP, for two reasons. Network elements that can observe TCP packets can put them back in order, but they cannot do that for QUIC. Also, QUIC packet numbers are encrypted. Implementations may raise their thresholds after they detect spurious retransmissions (resends of packets that the network did not lose).

> **key:** ACK frames list ranges of received packet numbers. A packet is lost when the peer has acknowledged a packet sent at least 3 packets later, or 9/8 of an RTT later. The sender resends lost information in new frames.

**Quiz:** An ACK frame has Largest Acknowledged 50, First ACK Range 0, one Gap of 2 and an ACK Range of 5. Which packets does it acknowledge?
A. 50 and 42 to 47
B. 50 and 41 to 46
C. 48 to 50 and 40 to 45
D. 45 to 50

*Answer:* B. 50 and 41 to 46. The first range covers 50 down to 50 - 0 = 50. The next range's largest is the previous smallest - gap - 2 = 50 - 2 - 2 = 46. Its smallest is 46 - 5 = 41. Packets 47 to 49 (gap + 1 = 3 packets) stay unacknowledged.

**Quiz:** TCP has retransmission ambiguity: it cannot tell whether an ACK is for the original or the resend. Why does QUIC never have this problem?
A. QUIC timestamps every packet
B. QUIC never retransmits
C. ACK frames include a checksum of the data
D. Retransmitted data always gets a new, higher packet number

*Answer:* D. Retransmitted data always gets a new, higher packet number. QUIC never reuses packet numbers within a space. So the original and the resend have different numbers, and the ACK says which one arrived.

## Lesson 13: RTT estimates, the probe timeout and congestion control

QUIC keeps three RTT numbers per path (RFC 9002 Section 5):

- **min_rtt**: the lowest sample seen.
- **smoothed_rtt**: an exponentially weighted average.
- **rttvar**: the mean deviation.

Before any sample, smoothed_rtt starts at `kInitialRtt` = 333 ms.

Unlike in TCP, the receiver tells the sender how long it held each ACK (the ACK Delay field). The sender subtracts that delay, capped at the peer's `max_ack_delay`. But the sender never subtracts so much that the sample drops below min_rtt. The first sample sets smoothed_rtt = sample and rttvar = sample / 2. After that, the sender updates both values like this:

$$
\text{srtt} \leftarrow \tfrac{7}{8}\,\text{srtt} + \tfrac{1}{8}\,\text{adj},\quad \text{rttvar} \leftarrow \tfrac{3}{4}\,\text{rttvar} + \tfrac{1}{4}\,\lvert \text{srtt} - \text{adj} \rvert
$$
*adj is the RTT sample minus the acknowledgement delay. The weights are the same as in TCP's RTO estimator (RFC 6298). RFC 9002 Section 5.3 updates srtt first and uses the new value in the rttvar term. Its Appendix A.7 pseudocode updates rttvar first, as RFC 6298 does.*

Sometimes ACKs stop coming: the last packets of a burst were lost, or every ACK was lost. Then no later packet can trigger the thresholds from the last lesson. The **probe timeout (PTO)** handles that case:

`PTO = smoothed_rtt + max(4 x rttvar, kGranularity) + max_ack_delay`

When the PTO fires, the sender sends one or two **probe** packets to elicit an ACK. A PTO does **not** by itself declare anything lost. Each consecutive PTO doubles the period (exponential backoff). For Initial and Handshake packets, max_ack_delay counts as 0. With no samples yet, the PTO is 333 + 4 x 166.5 = 999 ms. RFC 9002 describes this as "handshakes starting with a PTO of 1 second".

**Animation: Updating the RTT estimator and PTO, sample by sample**
1. First sample, 100 ms: srtt = 100, rttvar = 50, so PTO = 100 + 200 + 25 = 325 ms.
2. 120 ms with 10 ms of ACK delay: adjusted to 110. srtt moves 1/8 of the way: 101.25. rttvar shrinks to 39.69. PTO 285 ms.
3. 90 ms with 5 ms delay: min_rtt becomes 90, and 90 is not at least 90 + 5, so the delay is not subtracted. srtt 99.84, PTO 253.75 ms.
4. A 300 ms spike (20 ms delay, adjusted 280): srtt only rises to 122.36, but rttvar jumps to 63.58, so PTO grows to 401.68 ms. Variance reacts faster than the mean.

**Congestion control** keeps the sender from overloading the network. RFC 9002 specifies a default controller "similar to TCP NewReno", counted in bytes. It uses slow start, recovery and congestion avoidance, which you know from the prereq course:

- Initial window: `min(10 x max_datagram_size, max(14720, 2 x max_datagram_size))`. With 1200-byte datagrams, the initial window is 12,000 bytes. From 1472 bytes up, it is capped at 14,720 bytes until datagrams exceed 7360 bytes.
- On loss or on an ECN (Explicit Congestion Notification) congestion mark set by a router: halve the window (`kLossReductionFactor` = 0.5).
- Minimum window: 2 x max_datagram_size.
- **Persistent congestion**: if all packets across a period of 3 x PTO (`kPersistentCongestionThreshold`) are lost, collapse to the minimum window, like a TCP RTO.

Packets that carry only ACKs are not congestion controlled. The receiver reports ECN marks back in ACK frames of type `0x03`.

**Animation: Initial congestion window versus maximum datagram size**
1. At the 1200-byte minimum datagram size the initial window is 10 x 1200 = 12,000 bytes.
2. From 1472 bytes the 14,720-byte cap applies (a TCP-like 10-segment budget, adjusted for UDP's smaller header). Past 7360 bytes the 2-datagram floor takes over.

QUIC runs in user space, so a sender can choose any controller that follows the IETF's congestion control guidelines. RFC 9002 names CUBIC as an example, and implementations commonly offer others such as BBR. The controller and the RTT estimator are **per path**. When a connection migrates to a new address, the endpoint resets them. The next lesson covers migration.

> **key:** smoothed_rtt and rttvar track the path, with ACK delay removed. When ACKs stop, the PTO (srtt + max(4 rttvar, 1 ms) + max_ack_delay) elicits them. The default controller is NewReno-like and counts bytes. It starts at about 10 datagrams.

**Quiz:** smoothed_rtt is 80 ms, rttvar is 10 ms and the peer's max_ack_delay is 25 ms. What is the PTO for an application-data packet?
A. 105 ms
B. 115 ms
C. 145 ms
D. 120 ms

*Answer:* C. 145 ms. PTO = 80 + max(4 x 10, 1) + 25 = 80 + 40 + 25 = 145 ms. For Initial or Handshake packets, max_ack_delay is 0, which gives 120 ms.

**Quiz:** A PTO fires. What does the sender do?
A. Sends one or two probe packets to elicit an ACK, and doubles the next PTO period
B. Declares all unacknowledged packets lost and halves the window
C. Closes the connection
D. Resets the congestion window to the minimum

*Answer:* A. Sends one or two probe packets to elicit an ACK, and doubles the next PTO period. RFC 9002 says that a PTO expiration does not indicate loss and must not mark packets lost. The sender sends probes. The normal thresholds then decide loss when ACKs return.

## Lesson 14: Connection IDs and connection migration

Imagine that you walk out of the house during a video call. Your phone moves from Wi-Fi to mobile data, and its IP address changes. Every TCP connection dies, because TCP identifies a connection by its 4-tuple (source and destination address and port). A NAT can cause the same problem even when you do not move. After a quiet period, the NAT can give the flow a new port (**NAT rebinding**).

QUIC identifies connections by **connection IDs** (CIDs). Each endpoint picks the IDs that its **peer** puts in the Destination Connection ID field when the peer sends to it. Suppose a packet arrives from a new address but carries a known CID. The packet still reaches the right connection.

Each side keeps a **supply** of IDs for the other side. The first ID comes from the handshake (sequence number 0). More IDs come in **NEW_CONNECTION_ID** frames. Each frame has a sequence number and a **stateless reset token**. The endpoint that issued the ID can use this token to end the connection with a stateless reset. A stateless reset is a packet that the endpoint can send even after it loses all connection state (for example after a crash).

An endpoint's `active_connection_id_limit` caps how many IDs from the other side it stores, including the one in use. A side that is done with an ID sends **RETIRE_CONNECTION_ID**.

Why many IDs instead of one? The reason is **privacy**. If the same CID appeared on Wi-Fi and then on mobile data, an observer could link the two. So RFC 9000 says an endpoint "MUST NOT reuse a connection ID when sending from more than one local address". IDs also must not contain anything that lets an outsider correlate them. Header protection hides packet numbers for the same reason.

**Animation: Migrating from Wi-Fi to mobile data**
1. Early in the connection the server gives the client spare connection IDs it will accept.
2. Traffic flows over Wi-Fi using the server's CID number 0.
3. Wi-Fi drops. The client sends from its new mobile address, using a fresh CID (number 1) so the two paths cannot be linked.
4. The server sees a non-probing packet from an unknown address. It must validate the address: PATH_CHALLENGE with 8 random bytes.
5. The client echoes the bytes in PATH_RESPONSE. The path is validated; the server resets its congestion window and RTT estimate for the new path.
6. The connection continues without a new handshake. The client retires CID 0, and the server can issue another.

**Path validation** proves that the peer really is at the new address. A PATH_CHALLENGE frame carries 8 bytes of unpredictable data. Only someone who receives packets at that address can echo the bytes in a PATH_RESPONSE. Both frames must travel in datagrams of at least 1200 bytes. This size rule also checks that the new path carries QUIC's minimum datagram size. Until validation succeeds, the 3x anti-amplification limit applies to the new address.

The new path may be slower or faster. So when the endpoint validates the path, it **resets its congestion controller and RTT estimator**. There is one exception: if only the port changed (likely a NAT rebinding), the endpoint may keep them.

These rules keep migration safe:

- Only the **client** starts migration, and not before the handshake is confirmed. A server can offer a `preferred_address` for clients to move to after the handshake.
- A server can forbid migration with `disable_active_migration`.
- An endpoint switches its sending address only on the **highest-numbered** non-probing packet. So reordered old packets cannot move it back to the old address.
- If validation fails, the endpoint **reverts** to the last validated address. For example, validation fails when an on-path attacker forwarded a spoofed copy.

Load balancers are the operational difficulty. A load balancer that routes by 4-tuple sends a migrated client to the wrong server. RFC 9308 suggests that servers agree with their load balancer on CIDs that encode routing information. Then packets reach the right backend after an address change.

> **warn:** Migration does not happen by default in every deployment. RFC 9308 notes that some connections are not robust to NAT rebinding, because load balancers or firewalls use the 4-tuple as their key. Test what your infrastructure does with an address change before you rely on migration. RFC 9000 uses one active path at a time. The Multipath QUIC extension (RFC 10069, November 2026) lets a connection use several paths at once, if both endpoints negotiate it.

> **key:** Connection IDs, not addresses, name a QUIC connection. A client that moves networks switches to a fresh CID. The server validates the new address with PATH_CHALLENGE, and congestion state restarts for the new path.

**Quiz:** Why does a migrating client switch to a new connection ID instead of keeping the old one?
A. The old ID is cryptographically bound to the old IP address
B. Servers reject old IDs after any address change
C. Connection IDs expire every minute
D. So an observer cannot link its activity on the old and new networks

*Answer:* D. So an observer cannot link its activity on the old and new networks. RFC 9000 Section 9.5 gives the reason. A stable CID on multiple paths would let a passive observer correlate the paths. Fresh IDs from NEW_CONNECTION_ID, plus header protection, prevent that linking. The old ID is not bound to the old IP address.

**Quiz:** An on-path attacker copies one of the client's packets and forwards the copy with a spoofed source address. The copy arrives before the original. What happens?
A. The connection permanently moves to the attacker
B. The server sends PATH_CHALLENGE to the spoofed address. The attacker cannot answer without keys, so validation fails and the server reverts to the last validated address
C. The server closes the connection
D. Nothing, QUIC ignores source addresses

*Answer:* B. The server sends PATH_CHALLENGE to the spoofed address. The attacker cannot answer without keys, so validation fails and the server reverts to the last validated address. The server starts to validate the new address but cannot complete the validation, because the attacker cannot decrypt the challenge. RFC 9000 requires the server to revert to the last validated address. Later packets from the real client also move the connection back.

## Lesson 15: HTTP/3: requests on streams, control streams and discovery

HTTP/3 (RFC 9114) maps HTTP's semantics (methods, status codes, header fields) onto QUIC. QUIC already provides streams, flow control and stream cancellation, so HTTP/3 is much thinner than HTTP/2.

In this tiny example, a browser fetches `/a`, `/b` and `/c`. Each request goes on its own **client-initiated bidirectional stream**: 0, 4, then 8. On each stream, the client sends a HEADERS frame (and DATA frames if there is a body), then closes its side with FIN. The server sends back HEADERS and DATA on the same stream, then FIN. Each stream carries one request and is never reused.

HTTP/3 frames have a simple layout: `Type (varint), Length (varint), Payload`. Compare this layout with HTTP/2, whose binary framing *HTTP request smuggling and web cache attacks* covers. An HTTP/3 frame has no stream ID, because the QUIC stream already says which request the frame belongs to. It has no END_STREAM flag, because QUIC's FIN ends the stream. And it has no flags field at all.

The main frame types are `0x00` DATA, `0x01` HEADERS, `0x03` CANCEL_PUSH, `0x04` SETTINGS, `0x05` PUSH_PROMISE, `0x07` GOAWAY and `0x0d` MAX_PUSH_ID. HTTP/3 does not allow Transfer-Encoding. Every frame carries its own length, so there is no chunked encoding. There are also none of the framing ambiguities behind request smuggling, as long as no hop downgrades to HTTP/1.1.

**Animation: What runs on which stream in one HTTP/3 connection**
1. Requests use client bidirectional streams 0, 4, 8 and so on. Each carries one request and its response.
2. Each side opens one unidirectional control stream (type byte 0x00). Its first frame must be SETTINGS. GOAWAY travels here too.
3. QPACK adds an encoder stream and a decoder stream in each direction (types 0x02 and 0x03); only the client's are drawn. IDs assume each side opens control first, so the server's QPACK streams are 7 and 11.

Every **unidirectional** stream starts with a varint **stream type**: `0x00` control, `0x01` push, `0x02` QPACK encoder, `0x03` QPACK decoder. A receiver must ignore unknown stream types and not fail, which leaves room for extensions. Closing a control stream is a connection error (H3_CLOSED_CRITICAL_STREAM).

**GOAWAY** on the control stream starts a graceful shutdown. GOAWAY carries the first request stream ID that the server will **not** process. So the client knows which requests it can safely retry on a new connection. **Server push** exists but is opt-in: a server cannot push until the client sends MAX_PUSH_ID. In practice, push is rare. Chrome disabled HTTP/2 push by default in Chrome 106, noting that push was not implemented in many HTTP/3 servers and clients.

How does a client know that a site speaks HTTP/3? It cannot try UDP port 443 blindly. There are two main ways:

- The **Alt-Svc** response header, sent over an earlier HTTP/1.1 or HTTP/2 connection. `Alt-Svc: h3=":443"` says "the same origin is also reachable over HTTP/3 on UDP port 443". The client may switch for later requests.
- An **HTTPS DNS record** (RFC 9460) with `alpn=h3`. This record lets a client try HTTP/3 on the very first connection. *DNS, anycast and load balancing* covers the DNS side.

In the TLS handshake, the client offers ALPN `h3`. Some networks block UDP, and the spec says that "clients SHOULD attempt to use TCP-based versions of HTTP in this case."

```
HTTP/2 200
content-type: text/html
alt-svc: h3=":443"; ma=86400

; and in DNS (zone file syntax, RFC 9460):
example.com. 3600 IN HTTPS 1 . alpn=h3,h2
```
*Two ways to advertise HTTP/3. ma is the lifetime of the advertisement in seconds (RFC 7838).*

> **key:** HTTP/3 puts one request on each client bidirectional stream. It uses unidirectional streams for control and QPACK. Frames are only type, length and payload. Clients find HTTP/3 through Alt-Svc or HTTPS DNS records, and they fall back to TCP when UDP fails.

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

*Answer:* C. Requests on 0 and 4 may be processed; requests on 8 and 12 were not and can be retried on a new connection. GOAWAY carries the first stream ID that the server will not process. Lower IDs (0 and 4) may complete. The server did not process 8 and above, so the client can safely retry them elsewhere.

## Lesson 16: QPACK: header compression that tolerates reordering

HTTP headers repeat a lot: the same `:authority`, `user-agent` and cookies appear on every request. HTTP/2 compresses them with **HPACK**. HPACK keeps a **dynamic table** of recent header fields on both ends and refers to entries by index. HPACK updates that table as a side effect of decoding each header block. So the decoder must decode blocks in exactly the order the sender sent them.

TCP guarantees that order. Over QUIC, streams arrive independently. RFC 9204 explains why HPACK does not fit HTTP/3: "it would induce head-of-line blocking for field sections due to built-in assumptions of a total ordering across frames on all streams." **QPACK** (a name, not an abbreviation) is the redesign.

QPACK keeps two tables:

- A **static table** of 99 common fields (indexes 0 to 98), fixed in the RFC. For example, 0 is `:authority` with no value, 1 is `:path /`, 17 is `:method GET`, 23 is `:scheme https`, and 25 is `:status 200`.
- A **dynamic table** that the endpoints build during the connection. It holds up to `SETTINGS_QPACK_MAX_TABLE_CAPACITY` bytes. Each entry costs name length + value length + 32 bytes.

The key change is where dynamic table **insertions** happen. They do not happen inside header blocks. They travel on a dedicated **encoder stream**. The decoder reports its progress back on a **decoder stream**. Header blocks on request streams only **reference** entries.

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
The first line matches RFC 9204 Appendix B.1 byte for byte. The second line is a whole request in 29 bytes. The names and values alone are 58 bytes. `:method GET` became the single byte `0xd1`: pattern `1`, then T=1 for static, then index 17. Static references and literals need no shared state, so they can never block.

Dynamic references can block. Each header block starts with a **Required Insert Count**: the number of insertions the decoder must process before it can decode the block. The insertions on the encoder stream can be late (lost or reordered). Then the request stream is **blocked** until they arrive.

The decoder limits that risk with `SETTINGS_QPACK_BLOCKED_STREAMS`. The encoder may let at most that many streams risk blocking. Both QPACK settings default to **zero**. So by default there is no dynamic table and nothing can block. An encoder can also play safe: it can refer only to entries that the decoder has acknowledged.

**Animation: A dynamic table reference blocks until its insert arrives**
1. On the encoder stream: set capacity 220, then insert :authority www.example.com and :path /sample/path. Table size 57 + 49 = 106 bytes.
2. On request stream 4: Required Insert Count 2, then two one-byte references (0x10, 0x11). The encoder stream packet was lost, so the decoder's insert count is 0.
3. The insertions are retransmitted on the encoder stream. Insert count reaches 2 and stream 4 unblocks. Other streams with only static references were never affected.
4. The decoder acknowledges with Section Acknowledgment (0x84 for stream 4). The encoder now knows both entries are safe to reference without blocking.

> **tip:** The QPACK settings are a dial, not a switch. A large table and many blocked streams compress best, but they can stall requests under loss. A table of zero never blocks, but it sends more bytes. RFC 9204's stated goal is to "closely approach the compression ratio of HPACK with substantially less head-of-line blocking."

> **key:** QPACK moves dynamic table updates onto their own stream, so header blocks only reference entries. A Required Insert Count tells the decoder when it may decode a block. A setting limits how many streams may wait.

**Quiz:** Why would HPACK cause head-of-line blocking if HTTP/3 used it over QUIC?
A. HPACK uses Huffman coding, which is slow
B. HPACK changes the dynamic table while it decodes each block, so the decoder must process every block in sending order across all streams
C. HPACK blocks are too large for QUIC packets
D. HPACK requires TCP checksums

*Answer:* B. HPACK changes the dynamic table while it decodes each block, so the decoder must process every block in sending order across all streams. HPACK puts its table updates inside header blocks and assumes a total order. Over QUIC, a late block on one stream would block the decoding of every later block on every stream.

**Quiz:** A decoder sends SETTINGS_QPACK_MAX_TABLE_CAPACITY = 4096 and SETTINGS_QPACK_BLOCKED_STREAMS = 0. What may the encoder do?
A. Nothing: QPACK is off
B. Reference any entry, since 0 means unlimited
C. Use only Huffman coding
D. Use the dynamic table, but only reference entries the decoder has already acknowledged

*Answer:* D. Use the dynamic table, but only reference entries the decoder has already acknowledged. Zero blocked streams means that no header block may risk blocking. The encoder can still insert entries and use them after the decoder acknowledges them. Until then, it uses static references or literals.

## Lesson 17: Prioritising responses, and unreliable datagrams

With many requests on one connection, order matters. A page renders faster if its CSS arrives before a large image. HTTP/2's original scheme let clients build a weighted **priority tree**. RFC 9218 records that this tree had shortcomings in design and implementation, and HTTP/2 deprecated it.

RFC 9218, *Extensible Prioritization Scheme for HTTP*, replaces the tree with two simple parameters. A client sends them in a `priority` request header or a PRIORITY_UPDATE frame:

- **urgency** `u`: 0 to 7, lower is more important, default 3. Level 7 is for background work like software updates.
- **incremental** `i`: whether the response is useful in pieces (a progressive image) or only when complete (a script). Default false.

Here is a tiny example. A page requests `style.css` with `priority: u=0`, `app.js` with the default `u=3`, and two images with `priority: u=5, i`. RFC 9218 suggests this order:

- Serve the most urgent responses first.
- Within the same urgency, serve non-incremental responses one at a time, in request order.
- Within the same urgency, interleave incremental responses.

The client sends the PRIORITY_UPDATE frame (type `0xF0700` for request streams) on its control stream. With this frame the client can change a priority later, for example when an image scrolls into view.

**Animation: Serving four responses with RFC 9218 urgency (illustrative units)**
1. Illustrative sizes: CSS 2 units of link time, script 3, hero image 3, thumbnail 2. Plain round robin splits the link four ways, so the render-blocking CSS finishes at 8.
2. By urgency: CSS (u=0) first, then the script (u=3) alone since it is not incremental, then both images interleaved because they are incremental.

> **warn:** Priority signals are hints. RFC 9218 lets the server decide. The server may know better (for example from the page structure), and an intermediary may ignore the signals. Do not build correctness on them.

Some traffic does not want reliability at all. A game state update or a voice frame is worthless once a newer one exists. **RFC 9221** adds a **DATAGRAM** frame for this traffic. QUIC encrypts and congestion-controls these frames with the rest of the connection, but it **never retransmits** them.

An endpoint announces support with the `max_datagram_frame_size` transport parameter. The default is 0, meaning unsupported. RFC 9221 recommends 65535, so the endpoint accepts any datagram that fits in a packet.

The receiver still acknowledges datagrams. They are ack-eliciting, so congestion control sees them. But a lost datagram is gone. RFC 9221 lists these motivations, all sharing one handshake with reliable streams:

- real-time media and games
- tunnelling IP packets for VPNs

In browsers, the WebTransport API runs over HTTP/3 and exposes these datagrams to web pages. *Real-time multiplayer networking (WebSockets, state sync)* discusses when a game would use it.

**Animation: Streams versus DATAGRAM frames when one packet is lost**
1. Illustrative: 10 game updates on a reliable stream, one packet lost. All 10 are delivered, the lost one is resent, and later updates wait about one extra RTT behind it.
2. Same 10 updates as DATAGRAM frames: 9 delivered, nothing resent, no waiting. The next update replaces the lost one.

> **key:** RFC 9218 priorities are an urgency from 0 to 7 plus an incremental flag. These parameters are hints. RFC 9221 DATAGRAM frames give delivery that is encrypted and congestion-controlled but unreliable, inside the same connection.

**Quiz:** A browser fetches a large progressive JPEG and wants it drawn as it arrives, at lower importance than the page's script. Which priority header fits?
A. priority: u=0
B. priority: u=7
C. priority: u=5, i
D. priority: i=false

*Answer:* C. priority: u=5, i. A higher urgency number than the script's default 3 means lower importance. The i flag marks the response as usable incrementally. RFC 9218 reserves u=7 for background work that does not affect the user.

**Quiz:** Which statement about QUIC DATAGRAM frames is true?
A. QUIC encrypts and congestion-controls them, but does not retransmit a lost one
B. They bypass congestion control to keep latency low
C. QUIC retransmits them at most once
D. They require a separate DTLS handshake

*Answer:* A. QUIC encrypts and congestion-controls them, but does not retransmit a lost one. RFC 9221: datagrams share the connection's encryption and congestion control. The receiver acknowledges them, but the sender takes no recovery action when one is lost.

## Lesson 18: QUIC in production: UDP blocking, CPU cost and visibility

QUIC's design choices have operational costs. Four costs come up in every deployment.

**1. UDP is not always allowed.** RFC 9308 cites measurement studies: between 3% and 5% of networks block all UDP traffic. Google's 2016 data found that QUIC worked for 95.3% of video clients that tried it. The other 4.4% could not use it (UDP or QUIC blocked, or the path MTU too small). Most of those clients were behind corporate firewalls.

Clients therefore keep TCP as a fallback. They commonly race TCP against QUIC or fall back quickly. They do not wait for a UDP timeout.

**2. Middlebox state times out sooner for UDP.** RFC 9308 gives this guide for UDP applications. They "can assume that any NAT binding or other state entry can expire after just thirty seconds of inactivity." A quiet connection may need keep-alive packets (PING frames). Otherwise, it must rely on migration to survive a rebinding.

**3. CPU cost.** TCP has decades of kernel and NIC offloads. QUIC encrypts and header-protects every packet in user space, where those offloads mostly do not reach. QUIC also makes a system call per datagram unless it batches them. Google reported that its server CPU use was at first about 3.5 times that of TLS over TCP. Optimised crypto, packet I/O and data structures reduced the cost to about twice.

Linux helps with **UDP GSO** (generic segmentation offload, `UDP_SEGMENT`, since Linux 4.18). One send call passes many same-sized datagrams. The kernel splits them as late as possible, in hardware if the NIC supports it. `UDP_GRO` (Linux 5.0) does the reverse on receive. *Zero-copy I/O* explains the segmentation offloads underneath.

**Animation: Sending 10 QUIC datagrams: one call each versus one GSO call**
1. Without offload, each 1200-byte datagram is its own system call and its own trip down the stack.
2. With UDP GSO the library passes one large buffer and a segment size. The stack splits it into datagrams as late as possible, in the NIC if it supports it.

**4. Less visibility for operators.** With TCP, a network team can read sequence numbers and ACKs to measure loss and RTT. QUIC encrypts them. RFC 9312, *Manageability of the QUIC Transport Protocol*, lists what stays visible:

- the long header's version and connection IDs
- the timing of the handshake packets
- the **spin bit**

The client flips the spin bit once per round trip, and the server reflects it. So an observer can estimate the RTT from the time between flips. The spin bit is optional. RFC 9000 requires endpoints to disable it on at least one in every 16 paths or connection IDs. So a missing spin bit is not a fingerprint.

To debug the endpoints themselves, implementations commonly write **qlog** files (structured event logs). They can also export TLS secrets for Wireshark, which decodes QUIC.

**Versions keep the protocol from freezing.** QUIC version 2 (RFC 9369, 2023) is deliberately almost identical to version 1. It changes three things:

- a random-looking version number (`0x6b3343cf`)
- a new Initial salt
- reshuffled long-header type codes

Its stated purpose is "to mitigate ossification concerns and exercise the version negotiation mechanisms". So middleboxes learn that they cannot hard-code version 1.

Similarly, endpoints use **reserved versions** of the form `0x?a?a?a?a` to exercise **Version Negotiation**. Version Negotiation is the packet a server sends when a client uses a version that the server does not support. The packet lists the versions the server supports. The name for this practice is greasing.

> **warn:** The most common production surprise is not a QUIC bug. It is a network that drops or rate-limits UDP. Measure how often clients fall back to TCP. Alert when that rate jumps for one network or region.

> **key:** Plan for four costs:
> 
> - UDP blocking: keep a TCP fallback.
> - Short NAT timeouts: send keep-alives.
> - Higher CPU: batch with UDP GSO and GRO.
> - Reduced passive visibility: use the spin bit, qlog and key logs.
> 
> Versions and greasing keep middleboxes from ossifying QUIC.

**Quiz:** An enterprise network blocks all outbound UDP. What happens to a browser trying to load an HTTP/3-capable site?
A. The page fails to load
B. QUIC switches to TCP mode internally
C. The browser tunnels QUIC over DNS
D. The browser falls back to HTTP/2 or HTTP/1.1 over TCP, as RFC 9114 recommends

*Answer:* D. The browser falls back to HTTP/2 or HTTP/1.1 over TCP, as RFC 9114 recommends. RFC 9114 says clients SHOULD try TCP-based HTTP when QUIC cannot connect. Sites must keep serving HTTP/2 or HTTP/1.1 because a few percent of networks block UDP.

**Quiz:** Why does RFC 9000 require endpoints to disable the spin bit on a random fraction of connections?
A. To save bandwidth
B. So connections that do not spin are common and disabling it does not single anyone out
C. Because it leaks the encryption key
D. The spin bit only works over IPv6

*Answer:* B. So connections that do not spin are common and disabling it does not single anyone out. If almost everyone spun the bit, the few who turned it off would stand out. RFC 9000 requires at least 1 in 16 paths or CIDs to disable it (about 1 in 8 connections overall). That rule makes non-spinning traffic ordinary.

## Lesson 19: Lab: run HTTP/3 locally, then resume with 0-RTT

Now you can see the pieces work together. This lab uses **aioquic**, an open-source Python implementation of QUIC and HTTP/3. The lab runs a server and a client on 127.0.0.1 in one process. Install aioquic with `pip install aioquic` in a virtual environment.

The script makes a throwaway self-signed certificate. It starts a server that answers every request with `hello from <path>`. Then the script does three steps:

1. **Run 1**: open a fresh connection and send three GET requests.
2. Save the TLS session ticket that the server issued.
3. **Run 2**: connect again with that ticket. Send the same three requests **without waiting for the handshake**, so they go as 0-RTT data.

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
*Excerpt of the client side. The full script, about 110 lines, also builds the certificate and the server.*

Here is the output from one run (aioquic 1.10, Python 3.15):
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
The exact interleaving of lines can vary from run to run, because the client and the server share one event loop.

**Animation: Matching the lab output to the course**
1. ALPN h3: the TLS handshake inside QUIC negotiated HTTP/3, as in the HTTP/3 lesson.
2. Streams 0, 4, 8: each request went on the next client-initiated bidirectional stream, exactly the stream ID rule.
3. max_early_data_size = 0xffffffff: the sentinel RFC 9001 requires in a ticket to say QUIC 0-RTT is accepted.
4. Run 2 reports resumed and early data accepted, so the server took the requests from 0-RTT packets.
5. Responses for streams 0 and 4 were printed before the server's handshake-done line: the server answered 0-RTT requests before the client's Finished arrived.

**Predict:** In run 2, what would change if the server had rejected 0-RTT? For example, the server's settings might have changed since it issued the ticket.

*Answer:* The output would show `early data accepted=False`, but the three responses would **still arrive**. The client would reset its streams and resend the requests with 1-RTT keys after the handshake. That costs one extra round trip. On localhost that round trip is far below a millisecond, so you would only see the difference in the flag. Over a 100 ms path, the extra round trip is the 100 ms that 0-RTT aims to save.

You can reproduce both runs without writing the full script. Use the example programs in a checkout of the aioquic repository (after `pip install . -r requirements/examples.txt`):

1. Make a self-signed localhost certificate, as the examples README shows.
2. Start `python examples/http3_server.py --certificate cert.pem --private-key key.pem`.
3. Run `python examples/http3_client.py --ca-certs cert.pem --session-ticket ticket.bin https://localhost:4433/` twice. Add `--zero-rtt` the second time.

Things to try, one at a time:

- Add `quic_logger=QuicFileLogger("logs")` (from `aioquic.quic.logger`) to both configurations to write qlog files. Open them in a qlog viewer. Find the Initial, Handshake and 1-RTT packets and the stream frames.
- Set `max_datagram_frame_size` on both sides. Send a DATAGRAM frame with `self._quic.send_datagram_frame(b"ping")`.
- Make the server's handler sleep for a second on `/b` only. Watch `/a` and `/c` complete first: independent streams in action.

> **key:** A local HTTP/3 run makes the rules visible:
> 
> - ALPN h3
> - request streams 0, 4, 8
> - a ticket with the 0xffffffff sentinel
> - a resumed connection, where the server answers requests from 0-RTT data before the handshake completes

**Quiz:** In run 2 the client opened streams 0, 4 and 8 again. Why are the IDs the same as in run 1?
A. Stream IDs belong to a connection, and each new connection starts numbering again from 0
B. The ticket stores the old stream IDs
C. 0-RTT requires reusing stream IDs
D. aioquic hard-codes them

*Answer:* A. Stream IDs belong to a connection, and each new connection starts numbering again from 0. Stream IDs are unique only within one connection. Run 2 is a new connection (resumed, but new). So client bidirectional streams again start at 0 and go up by 4.

**Quiz:** Why did the client in run 2 have to pass wait_connected=False to send 0-RTT data?
A. aioquic cannot resume otherwise
B. To skip certificate verification
C. Otherwise the client would wait for the handshake to finish, and send the requests as 1-RTT data
D. It disables congestion control

*Answer:* C. Otherwise the client would wait for the handshake to finish, and send the requests as 1-RTT data. 0-RTT means sending before the handshake completes. If the client waited for the connection first, the requests would go out after the handshake as ordinary 1-RTT data. The client would not use the early-data path.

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
