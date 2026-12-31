# TLS and PKI in practice

How the padlock really works: the TLS 1.3 handshake and key schedule, certificates and chains, CAs, ACME, CT, revocation, and the bugs and CA failures that broke them.

Security · Core · 18 lessons · about 200 minutes · https://devdump.katkode.com/courses/tls-pki

Why it matters: How the padlock works: the handshake, certificate chains, CAs and the bugs that broke them.

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md), [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md)

## What you will learn

- Trace a TLS 1.3 handshake message by message and say what each message proves
- Explain the key schedule, the replay risk of 0-RTT, and why RSA key exchange lost forward secrecy
- Read an X.509 certificate and validate a chain step by step, including hostname matching
- Explain how CAs check domains with ACME, and how CT, revocation and short lifetimes limit mis-issuance
- Trace Heartbleed, goto fail, POODLE and DigiNotar to the missing check and the fix
- Spot code that turns off verification and replace it with a correct private CA or mTLS setup
- Explain the defences against downgrade attacks and why TLS now uses hybrid ML-KEM key exchange

## Lesson 1: What TLS promises, and what it does not

You type `https://bank.example` on café Wi-Fi. Between your laptop and the bank are the café router, an internet provider and a dozen other machines. Any of them could read or change your packets. TLS is the reason that this risk mostly does not matter. This course opens TLS up: the handshake, the keys, the certificates, the organisations behind them, and the bugs that broke each part.

**TLS** stands for Transport Layer Security. TLS secures a transport connection (a byte stream such as a TCP connection) for whatever protocol runs on top. HTTP is the most common of these protocols. The protocol before TLS was **SSL** (Secure Sockets Layer, designed at Netscape). [RFC 6101](https://www.rfc-editor.org/rfc/rfc6101) records SSL 3.0. [RFC 7568](https://www.rfc-editor.org/rfc/rfc7568) deprecated SSL 3.0 in 2015, but people still say "SSL certificate".

The current version is TLS 1.3. RFC 8446 (2018) first specified TLS 1.3. In July 2026 the IETF (Internet Engineering Task Force, the body that writes internet standards) replaced that document with **RFC 9846**.

RFC 9846 is a minor update that keeps the version number. It forbids the negotiation of TLS 1.0 and 1.1. It also renames the "master secret" to the "main secret". This course follows RFC 9846.

The specification promises three things between a client and a server:

- **Authentication**: the server always proves who it is. The client can optionally prove who it is too.
- **Confidentiality**: only the two endpoints can see the data on the wire.
- **Integrity**: an attacker cannot change the data without detection.

TLS defends against an **active network attacker**. This attacker can read, drop, change, replay and inject any packet. A **passive** attacker, in contrast, only listens.

**Animation: Where TLS protects you, and where it cannot**
1. Without TLS, anyone on the path (a rogue Wi-Fi access point, a compromised router, an internet provider) can read and rewrite everything between you and the server.
2. With TLS the path carries only ciphertext with integrity tags. The attacker can still drop or delay packets, but any change is detected and the content stays secret.
3. To read the traffic the attacker would have to pose as the server. That needs a certificate for bank.example from an authority your device trusts, plus the matching private key.
4. Outside TLS's reach: malware on your laptop reads data before encryption, a breached server leaks its database, and a look-alike domain can get its own perfectly valid certificate.
5. The weakest link is often the trust in the middle: if a certificate authority signs a certificate for the wrong party, authentication breaks for everyone who trusts it. Lessons 10 to 13 are about that.

TLS does **not** do the things below. Each one comes back later in the course.

- TLS does not hide **metadata**: addresses, timing, sizes and usually the server name. The networking course showed that SNI (server name indication) travels in clear unless the client uses Encrypted Client Hello ([RFC 9849](https://www.rfc-editor.org/rfc/rfc9849)).
- TLS does not make the server **honest**. It does not protect data after decryption at either end.
- TLS does not check that the name is the one you **meant**. TLS proves "this is bank-example.com". TLS cannot know that you wanted bank.example.
- TLS is only as good as the **implementation** (Heartbleed, goto fail) and the **configuration**. A client with verification turned off authenticates nobody.
- The authentication in TLS rests on a **PKI** (public key infrastructure). A PKI is the certificate authorities, certificates, trust stores and rules that bind public keys to names. The "infrastructure" is organisational as much as technical.

```
import socket, ssl

ctx = ssl.create_default_context()        # verify chain + hostname
with socket.create_connection(("example.com", 443)) as raw:
    with ctx.wrap_socket(raw, server_hostname="example.com") as tls:
        print(tls.version())              # TLSv1.3
        print(tls.cipher()[0])            # TLS_AES_256_GCM_SHA384
        print(tls.group())                # X25519MLKEM768 (Python 3.15+)
        print(tls.getpeercert()["subjectAltName"])
        # (('DNS', 'example.com'), ('DNS', '*.example.com'))
```
*Runnable (needs network; output from one run in November 2026). The output shows the version, the cipher suite, the key-exchange group and the names that the certificate covers. Each line is a lesson in this course.*

> **key:** TLS gives you an encrypted, tamper-evident channel to **whoever holds the private key for a certificate naming that host**. Other questions are separate: is that the right host, is the CA (certificate authority) trustworthy, is the code free of bugs?

> **warn:** The padlock icon means "this connection is encrypted to the named site". The padlock does not mean "this site is safe". Phishing sites get valid certificates for their own domains in seconds.

**Quiz:** A user connects over HTTPS to a phishing site, `paypa1-login.example`. The site has a valid certificate for that exact name. Which TLS promise failed?
A. None: TLS authenticated paypa1-login.example correctly; whether it is the wrong site is outside TLS
B. Authentication, because the certificate is fake
C. Confidentiality, because the attacker can read the traffic
D. Integrity, because someone changed the page content

*Answer:* A. None: TLS authenticated paypa1-login.example correctly; whether it is the wrong site is outside TLS. TLS binds the connection to the name that the client asked for. The certificate is genuine for that name. Look-alike domains are a human and policy problem, not a protocol failure. They are also a reason that CT (Certificate Transparency) monitoring exists.

**Quiz:** Which attacker does TLS assume?
A. Only a passive eavesdropper who records traffic
B. An attacker with malware on the client machine
C. An attacker who controls the server
D. An active network attacker who can read, drop, modify, replay and inject packets

*Answer:* D. An active network attacker who can read, drop, modify, replay and inject packets. TLS is designed for a fully active attacker on the network path. Malware on an endpoint and a compromised server are outside its threat model. Both see the data before encryption or after decryption.

## Lesson 2: The TLS 1.3 handshake, message by message

The client and server must do three things before any application data can flow:

1. Agree on a protocol version and algorithms.
2. Create fresh shared keys.
3. Check the server's identity (the client does this step).

This negotiation is the **handshake**. TLS 1.3 does it in one **round trip** (1-RTT). A round trip here is one message from the client and one reply from the server, before the client can send its request.

The crypto course showed the outline. Here is each message with its important contents, with the names from RFC 9846. In the figure, braces `{ }` mark messages encrypted with handshake keys. Brackets `[ ]` mark messages encrypted with application keys.

**(EC)DHE** means ephemeral Diffie-Hellman (DHE) or its elliptic-curve form (ECDHE, for example X25519 or P-256). Each connection makes a fresh DH key pair and throws it away afterwards. Lesson 5 shows why that matters.

**Animation: A full TLS 1.3 handshake (1-RTT)**
1. ClientHello, in clear: 32 random bytes, supported versions, cipher suites, supported groups, a key share for its guessed group, signature algorithms, the server name (SNI) and the application protocols it speaks (ALPN).
2. ServerHello, still in clear: its own random, the chosen cipher suite and its key share in the same group. Both sides can now compute the same (EC)DHE shared secret and the handshake keys.
3. EncryptedExtensions: everything else the server chose (for example the ALPN result, h2, the ALPN name for HTTP/2). In TLS 1.2 these sat in the clear ServerHello; TLS 1.3 encrypts every handshake message after ServerHello.
4. Certificate: the server's certificate chain (leaf first, then intermediates). Encrypted, so a passive observer no longer sees which certificate was sent.
5. CertificateVerify: a signature, made with the certificate's private key, over a hash of every handshake message so far. It proves possession of the key and binds it to these exact key shares.
6. Finished: an HMAC over the whole transcript under a key derived from the handshake secret. The server may already send application data after it (sometimes called 0.5-RTT).
7. The client validates the certificate chain and name, checks the signature and the server's Finished, then sends its own Finished. It can send its HTTP request right behind it: one round trip in total.
8. Application data in both directions, each direction with its own key. Messages are carried in TLS records, each protected by the AEAD from the chosen cipher suite.

**ClientHello details worth knowing:**

- `legacy_version` always holds the TLS 1.2 value (0x0303). The real offer is in the `supported_versions` extension. The reason: many servers rejected ClientHellos with a version number higher than they knew ("version intolerance"). Also, some middleboxes (network devices that inspect traffic) failed on new values.
- A TLS 1.3 **cipher suite** names only the AEAD (authenticated encryption with associated data) and the hash, for example `TLS_AES_128_GCM_SHA256` or `TLS_CHACHA20_POLY1305_SHA256`. The two sides negotiate key exchange and signature separately (`supported_groups`, `signature_algorithms`).
- **SNI** (Server Name Indication) tells a server that hosts many sites which certificate to send. **ALPN** (Application-Layer Protocol Negotiation) agrees on HTTP/2 or HTTP/1.1 inside the handshake.

**CertificateVerify** signs four items in order: 64 spaces, the context string `TLS 1.3, server CertificateVerify`, a zero byte, and the transcript hash. The context string stops an attacker from replaying a signature made for one purpose in another purpose.

**Predict:** The client guessed X25519 for its key share, but this server accepts only P-256. What happens?

*Answer:* The server replies with a **HelloRetryRequest** (a special ServerHello) that names the group it wants. The client sends a second ClientHello with a P-256 key share, and the handshake continues. The retry costs one extra round trip. For this reason, clients send shares for the groups that servers pick most often. The transcript still includes the first ClientHello. So an attacker cannot quietly force a retry to a weaker group: the Finished check would fail.

```
echo | openssl s_client -connect example.com:443 -servername example.com -brief
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=example.com
Hash used: SHA256
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
```
*Real output (OpenSSL 4.1, November 2026). `openssl s_client` is the OpenSSL test client. The cipher suite, the CertificateVerify signature type (ECDSA on P-256 with SHA-256) and the key-exchange group match the messages above.*

> **key:** Two messages carry the security. The **key shares** create a secret that no eavesdropper can compute. **CertificateVerify** ties that secret to the certificate's key. Without the signature, a man in the middle could run one DH exchange with each side. A man in the middle is an attacker who sits between the two sides and relays messages.

**Quiz:** Which TLS 1.3 handshake messages can a passive observer read in plaintext?
A. ClientHello, ServerHello and Certificate
B. Only ClientHello and ServerHello
C. None; everything is encrypted from the first byte
D. All of them; only application data is encrypted

*Answer:* B. Only ClientHello and ServerHello. RFC 9846 encrypts every handshake message after ServerHello. The two Hello messages must be in clear. The keys do not exist until both sides have exchanged their key shares.

**Quiz:** Why does CertificateVerify sign a hash of the whole transcript, not only the server's key share?
A. Hashing makes the signature shorter
B. Certificates cannot sign raw key shares
C. The transcript includes the client's offers and both key shares, so any tampering with the negotiation makes the signature fail
D. It lets the server skip the Finished message

*Answer:* C. The transcript includes the client's offers and both key shares, so any tampering with the negotiation makes the signature fail. The signature covers everything that the client sent and received. So the signature binds the server's identity to this exact negotiation. Suppose an attacker removed strong options from the ClientHello. The transcript would change, and the signature would not verify.

## Lesson 3: The key schedule: one shared secret, many keys

After the key shares, both sides hold one shared secret. But TLS needs many keys:

- one key per direction, so that nobody can ever reflect a message back to its sender
- separate keys for the handshake and for application data
- a key for each Finished MAC (message authentication code)
- secrets for resumption and for exporting keys to other protocols

TLS derives all of them from one secret, and each key has exactly one job. We call this design **key separation**.

The tool is **HKDF** (HMAC-based Extract-and-Expand Key Derivation Function, RFC 5869), from the crypto course. *Extract* uses a salt to concentrate a secret's randomness into a fixed-size key. *Expand* stretches a key into as many labelled outputs as needed. TLS 1.3 wraps Expand as `HKDF-Expand-Label`. This function prefixes every label with `tls13 ` and mixes in a context.

$$
\text{Derive-Secret}(S, \text{label}, M) = \text{HKDF-Expand-Label}\big(S,\ \text{label},\ \text{Hash}(M),\ L\big)
$$
*M is the list of handshake messages so far, and Hash(M) is the transcript hash. L is the hash length (32 bytes for SHA-256). So every traffic secret depends on the exact conversation that produced it.*

**Animation: TLS 1.3 key schedule (RFC 9846, simplified)**
1. Start: HKDF-Extract with a zero salt and the pre-shared key, or 32 zero bytes when there is none. The result is the Early Secret, used only for resumption and 0-RTT (next lesson).
2. The Early Secret is expanded with the label "derived" and used as the salt for a second Extract whose input is the (EC)DHE shared secret. That gives the Handshake Secret.
3. From the Handshake Secret, two traffic secrets keyed to the transcript up to ServerHello: one for client-to-server, one for server-to-client. They encrypt EncryptedExtensions to Finished.
4. A third Extract (input: zeros) gives the Main Secret. Its traffic secrets are keyed to the transcript through the server's Finished, so they depend on the certificate and signature too.
5. The Main Secret also yields the exporter secret and the resumption secret (for future tickets). Finally each traffic secret is expanded with labels "key" and "iv" into the AEAD key and nonce base.

Two details give the schedule its security value:

- The **transcript hash** goes into every traffic secret. Suppose an attacker changed even one byte of the ClientHello. Then the two sides would derive different keys, and nothing would decrypt.
- **Finished** uses `finished_key = HKDF-Expand-Label(BaseKey, "finished", "", L)`. BaseKey is the sender's handshake traffic secret. The sender then sends `HMAC(finished_key, transcript hash)`. Only someone who computed the same shared secret and saw the same transcript can produce this value.

The code below implements the schedule in plain Python. It runs the schedule on the published test inputs of RFC 8448 (Example Handshake Traces for TLS 1.3). Every value matches the RFC.

**Animation: Running the key schedule on RFC 8448 inputs**
1. HKDF-Extract is a single HMAC with the salt as key. The first call, with zero salt and zero input, gives the Early Secret of every handshake without a PSK.
2. Salt = Derive-Secret(early, "derived", hash of nothing); input = the X25519 shared secret from the trace. Result: the Handshake Secret, exactly as printed in RFC 8448.
3. Two traffic secrets with labels "c hs traffic" and "s hs traffic" and the transcript hash of ClientHello..ServerHello. Same secret, different labels, unrelated outputs.
4. Third Extract with zeros as input: the Main Secret, from which the application traffic secrets will come once the server's Finished is in the transcript.
5. The server's handshake traffic secret expands into a 16-byte AES-128-GCM key and a 12-byte IV. These encrypt EncryptedExtensions, Certificate, CertificateVerify and Finished.

> **tip:** After the handshake, either side can send **KeyUpdate**. KeyUpdate derives the next application secret with the label "traffic upd" and deletes the old one. RFC 9846 says that a peer MUST update before it reaches an AEAD's usage limits. RFC 9846 also caps how many KeyUpdates a peer may send.

**Quiz:** Client and server compute the same (EC)DHE secret. But a middlebox altered one extension in the ClientHello in transit. What happens?
A. Nothing; extensions are not covered by the keys
B. Only the application keys differ, so the handshake completes and then data fails
C. The server's certificate is rejected
D. The handshake keys differ because they include the transcript hash, so decryption or the Finished check fails

*Answer:* D. The handshake keys differ because they include the transcript hash, so decryption or the Finished check fails. The handshake traffic secrets already include Hash(ClientHello..ServerHello). The two sides saw different ClientHellos. So they derive different keys, and the first encrypted message fails to decrypt.

**Quiz:** Why does TLS 1.3 derive separate client-to-server and server-to-client keys?
A. So that a record sent by one side can never be reflected back and accepted as coming from the other
B. To double the encryption strength
C. Because AES cannot encrypt in both directions
D. To let the server use a different cipher suite

*Answer:* A. So that a record sent by one side can never be reflected back and accepted as coming from the other. With one shared key, an attacker could bounce a client's record back to the client, and the record would decrypt correctly. Keys for each direction make this attack fail. This is an example of key separation.

## Lesson 4: Resumption and 0-RTT: faster, and replayable

A full handshake costs a round trip and a signature. Suppose the same client returns a minute later. TLS 1.3 then lets both sides skip most of the handshake with **resumption**. After a handshake, the server sends a **NewSessionTicket**. This ticket is an opaque blob, typically the resumption secret encrypted under a key that only the server knows. On the next connection, the client offers that ticket as a **PSK** (pre-shared key) in its ClientHello.

Resumption normally still includes a fresh (EC)DHE key share (the `psk_dhe_ke` mode). So the new connection keeps forward secrecy: a later leak of long-term keys does not reveal its session keys (lesson 5 explains this property). The handshake skips the certificate and signature, because the PSK already proves that both sides are the same parties as before.

**0-RTT** goes further. Together with that ClientHello, the client sends application data at once. The client encrypts this data with `client_early_traffic_secret`, which comes only from the PSK (the top of the key schedule). The request arrives with the very first packet: zero round trips before data.

RFC 9846 states the two costs plainly:

1. Early data is **not forward secret**. Early data depends only on the PSK, so anyone who later gets the ticket-encryption key can decrypt it.
2. There are **no guarantees of non-replay** between connections. The server has not added any fresh randomness yet. So a copy of the same flight (the group of messages that the client sends together) looks exactly like the original.

**Animation: Replaying 0-RTT early data**
1. Yesterday: a full handshake, after which the server issued a ticket. The client stored it with the resumption secret.
2. Today the client sends ClientHello with the ticket and, in the same flight, early data: a request to make a payment.
3. The attacker on the path cannot decrypt the request, but can copy the bytes. It forwards the original to one server instance...
4. ...and a byte-for-byte copy to another instance. Without shared anti-replay state, both accept the early data, and the payment runs twice.
5. Defence: in TLS, servers remember recent ClientHellos or use single-use tickets so each 0-RTT flight is accepted at most once; in HTTP, unsafe early requests get 425 Too Early.

The specification asks for defence at two levels:

- **In TLS**: a server MUST accept 0-RTT for the same handshake at most once per server instance. A server instance is a machine, a thread or anything else that holds state. For example, the server can remember recent ClientHellos or make tickets single-use.
- **In the application**: clients MUST send as early data only data that is safe to replay. This rule is necessary because TLS cannot stop a second class of attack at all: a client that retries after a dropped response.

For HTTP, [RFC 8470](https://www.rfc-editor.org/rfc/rfc8470) (Using Early Data in HTTP) adds two things:

- The `Early-Data: 1` request header. A front end such as a CDN sets this header when it forwards a request that arrived as early data. A CDN (content delivery network) is a set of caching servers in front of the origin.
- The **425 Too Early** status code. This code tells the client to retry after the handshake completes.

```
# What the origin server receives from a CDN that accepted early data
POST /api/payments HTTP/1.1
Host: shop.example
Early-Data: 1
Content-Type: application/json

{"to": "acct-42", "amount": 100}

# Origin refuses to act on a non-idempotent request sent early
HTTP/1.1 425 Too Early

# Client automatically retries after its handshake completes,
# without the Early-Data header, and the request is processed once.
```
*HTTP messages per RFC 8470. A GET for a static page is fine as early data. Payments, logins and anything that changes state are not.*

**Predict:** A news site enables 0-RTT. Which request is safe to accept as early data: `GET /front-page` or `POST /comments`?

*Answer:* **GET /front-page.** A few replays of this request only return the same page again. A replayed **POST /comments** posts the comment twice, and a replayed payment or password change is worse. Even a GET can be risky if it has side effects (a link that unsubscribes you, a counter). RFC 9846 also notes that massive replays of harmless requests can still leak timing or exhaust resources. If you leave 0-RTT off, the question does not arise at all.

> **tip:** Defender view.
> 
> - **Prevent**: leave 0-RTT disabled unless you need it. If you enable it, allow it only for idempotent routes (routes where a repeated request has the same effect as one request). Honour `Early-Data` with 425.
> - **Detect**: log whether each request arrived as early data. Alert on identical early-data requests from different connections.
> - **Respond**: rotate the ticket-encryption keys. Rotation also limits how much early data a stolen key exposes.

**Quiz:** Why can a server not tell a replayed 0-RTT flight from the original by looking at it?
A. The attacker re-encrypts it with a new key
B. Early data is sent without encryption
C. The flight depends only on the PSK and the client's values; the server has not yet added fresh randomness, so a copy is byte-identical and decrypts correctly
D. The ticket has expired

*Answer:* C. The flight depends only on the PSK and the client's values; the server has not yet added fresh randomness, so a copy is byte-identical and decrypts correctly. In a full handshake, the server's random and key share make every connection unique. Early data comes before the server says anything. So nothing in early data can be specific to the connection from the server's side.

**Quiz:** Which statement about TLS 1.3 resumption is correct?
A. Resumption always skips the key exchange, so it never has forward secrecy
B. With the psk_dhe_ke mode, a resumed connection still does a fresh (EC)DHE exchange, so its main traffic keeps forward secrecy; only 0-RTT data lacks it
C. 0-RTT data is protected against replay by the Finished message
D. Tickets contain the server's certificate private key

*Answer:* B. With the psk_dhe_ke mode, a resumed connection still does a fresh (EC)DHE exchange, so its main traffic keeps forward secrecy; only 0-RTT data lacks it. The `psk_dhe_ke` mode mixes a new (EC)DHE secret into the Handshake Secret. So later keys do not depend only on the ticket. Early data comes before that exchange, so early data depends on the PSK alone.

## Lesson 5: TLS 1.2, RSA key exchange and forward secrecy

TLS 1.2 ([RFC 5246](https://www.rfc-editor.org/rfc/rfc5246), 2008) is still in wide use. Many of the bugs in this course live in TLS 1.2. RFC 9846 now obsoletes RFC 5246 and adds requirements for TLS 1.2 implementations.

The main differences from 1.3:

- A full handshake takes **two round trips**, and the certificate travels **in clear**.
- A cipher suite name bundles everything. `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` means key exchange ECDHE, authentication RSA, cipher AES-128-GCM and hash SHA-256.

Two more differences:

- With (EC)DHE suites, the server signs only its DH parameters and the two randoms, in a **ServerKeyExchange** message. The server does not sign the whole transcript. Only Finished checks the transcript, at the end.
- TLS 1.2 allowed **static RSA key exchange**, many older ciphers, compression and renegotiation. The older ciphers include RC4 (a stream cipher with exploitable keystream biases) and CBC with MAC-then-encrypt. RFC 8446 removed all of these from 1.3.

**Static RSA key exchange** works in three steps:

1. The client picks a random 48-byte *premaster secret* (RFC 9846 renames it the *preliminary secret*).
2. The client encrypts the premaster secret with the RSA public key from the server's certificate. The client sends it in ClientKeyExchange.
3. Both sides derive the session keys from the premaster secret.

There is no Diffie-Hellman at all.

The problem is the server's long-term private key. This key decrypts *every* premaster secret that the server ever received. An attacker can record traffic today and get the key next year (by a breach, a legal order, or a bug like Heartbleed). That attacker can then decrypt all of the recorded traffic.

**Forward secrecy** (also called perfect forward secrecy) is the property that a compromise of long-term keys does not reveal past session keys. Ephemeral (EC)DHE gives forward secrecy for two reasons. Each side throws away the DH private values of each session after use. Also, the certificate key only *signs*.

**Animation: Record now, decrypt later: static RSA versus ECDHE**
1. An attacker records three sessions in 2013. With static RSA key exchange, each premaster secret is encrypted to the same long-term RSA key.
2. In 2014 the attacker steals the RSA private key, for example through a memory-disclosure bug. Every recorded premaster secret decrypts, and so every past session.
3. With ECDHE, each session uses a fresh DH key pair that is deleted at the end (short blocks). The certificate key only signed. Stealing it later allows impersonation from then on, but past sessions stay secret.

```
echo | openssl s_client -connect example.com:443 -servername example.com \
       -tls1_2 -brief
CONNECTION ESTABLISHED
Protocol version: TLSv1.2
Ciphersuite: ECDHE-ECDSA-CHACHA20-POLY1305
Peer certificate: CN=example.com
Hash used: SHA256
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Supported Elliptic Curve Point Formats: uncompressed
Peer Temp Key: X25519, 253 bits
```
*Real output, with TLS 1.2 forced by `-tls1_2`. The suite name uses OpenSSL's own format. "Peer Temp Key" is the server's ephemeral X25519 share. This share is what gives this TLS 1.2 connection forward secrecy.*

[RFC 8996](https://www.rfc-editor.org/rfc/rfc8996) (2021) formally deprecates TLS 1.0 and 1.1. For TLS 1.2, the IETF gives its current recommendations in [RFC 9325](https://www.rfc-editor.org/rfc/rfc9325), also known as BCP 195 (Best Current Practice 195). In short:

- Offer TLS 1.3.
- Keep 1.2 only with ECDHE or DHE key exchange and AEAD ciphers.
- Turn off everything else.

> **tip:** Defender view.
> 
> - **Prevent**: disable static RSA key exchange and non-AEAD suites. Prefer TLS 1.3.
> - **Detect**: TLS scanners list the protocols and suites that your servers accept. One example is the open-source [testssl.sh](https://testssl.sh/). Your own server logs can record the negotiated version and suite for each connection.
> - **Respond**: if a private key leaks from a server that ever allowed RSA key exchange, assume that recorded traffic from that period is readable.

**Quiz:** A bank's server used TLS 1.2 with `TLS_RSA_WITH_AES_128_GCM_SHA256` for five years. Its private key leaks today. An attacker recorded traffic for those five years. What can the attacker do?
A. Decrypt the recorded sessions, because each premaster secret was encrypted to that key
B. Nothing, because AES-GCM is still secure
C. Only impersonate the bank from now on
D. Decrypt only sessions from the last 24 hours

*Answer:* A. Decrypt the recorded sessions, because each premaster secret was encrypted to that key. `TLS_RSA_` suites use RSA key exchange. The client RSA-encrypted the premaster secret of every session to the leaked key. A strong AES-GCM does not help when the key that protects its keys is gone.

**Quiz:** Why does ECDHE give forward secrecy while the server still has a long-term certificate key?
A. The long-term key only signs; session keys come from ephemeral DH values deleted after use, so the long-term key never decrypts anything
B. The certificate key is rotated every connection
C. ECDHE uses a longer key
D. The certificate is encrypted

*Answer:* A. The long-term key only signs; session keys come from ephemeral DH values deleted after use, so the long-term key never decrypts anything. Forward secrecy comes from separate roles: signing proves identity, and ephemeral DH creates the secret. A stolen signing key lets you forge future handshakes. The stolen key cannot recompute past DH secrets.

## Lesson 6: Downgrade attacks: POODLE, BEAST, Logjam and the fixes

A **downgrade attack** makes two parties use a weaker version or algorithm than both of them support. Then the attacker attacks the weak one. TLS negotiates everything, so every negotiation is a target. Two routes have worked in practice:

1. **Tamper with the negotiation** itself. This route works when the protocol does not authenticate the negotiation messages well enough.
2. **Abuse the fallback dance.** For years, browsers that failed to connect retried with older versions: TLS 1.2, then 1.1, 1.0 and SSL 3.0. They did so to cope with buggy servers. An attacker who can drop packets can trigger those retries on purpose.

**Animation: The fallback dance, and how TLS_FALLBACK_SCSV stops it**
1. The browser offers TLS 1.2. Anyone on the path can make that handshake fail, and to the browser a failure caused by interference looks the same as a buggy server.
2. To cope with buggy servers, old browsers retried with lower versions after a failure. Nothing in a retry proved the failure was genuine, so interference could end in SSL 3.0.
3. The server also speaks TLS 1.2 but completes an SSL 3.0 handshake, because it cannot tell a forced retry from a real one. The session now relies on SSL 3.0's unchecked CBC padding.
4. Fix (RFC 7507): on a fallback retry the client adds TLS_FALLBACK_SCSV (signalling cipher suite value: a fake suite used as a flag). A server that supports something higher answers inappropriate_fallback and aborts.

**POODLE** (Padding Oracle On Downgraded Legacy Encryption, CVE-2014-3566) is an attack that Bodo Möller, Thai Duong and Krzysztof Kotowicz of Google published in 2014. The flaw is in the CBC record format of SSL 3.0.

CBC (cipher block chaining) is a block cipher mode that pads the last block to full size. In SSL 3.0, the MAC (message authentication code) does not cover the padding. The standard also does not specify the padding content. So the receiver cannot check the padding. A receiver that accepts records it cannot fully verify leaks information about the plaintext: it becomes a **padding oracle**.

Their [paper](https://www.openssl.org/~bodo/ssl-poodle.pdf) showed the impact. An attacker on the path could recover secret HTTP cookies from SSL 3.0 traffic. Because of the fallback dance, the attacker could push up-to-date browsers and servers into SSL 3.0 ([Adam Langley's explanation](https://www.imperialviolet.org/2014/10/14/poodle.html)).

The fixes:

- TLS_FALLBACK_SCSV ([RFC 7507](https://www.rfc-editor.org/rfc/rfc7507)) blocks forced fallback.
- [RFC 7568](https://www.rfc-editor.org/rfc/rfc7568) (2015) deprecates SSL 3.0 outright.
- AEAD suites such as AES-GCM authenticate every byte of the record. AEAD (authenticated encryption with associated data) encrypts and authenticates in one step. These suites are available in TLS 1.2 and are the only option in TLS 1.3.

**BEAST** (Browser Exploit Against SSL/TLS, CVE-2011-3389) is an attack that security researchers Juliano Rizzo and Thai Duong showed in 2011. BEAST used the predictable CBC initialisation vectors of TLS 1.0 to decrypt parts of HTTPS cookies. [RFC 7457](https://www.rfc-editor.org/rfc/rfc7457) summarises both POODLE and BEAST. Both attacks depend on CBC mode with the old record format, which TLS 1.3 removed entirely.

**Logjam** (CVE-2015-4000, [weakdh.org](https://weakdh.org/)) tampered with the negotiation directly. Some servers still supported 1990s "export-grade" DHE_EXPORT suites. These suites were deliberately weakened to comply with US export restrictions on cryptography. A man in the middle pushed those servers into 512-bit Diffie-Hellman, which attackers can break. The researchers found 8.4% of the top one million domains initially vulnerable.

**How TLS 1.3 resists downgrade:**

- CertificateVerify signs the **whole transcript**, and Finished MACs it. The transcript includes the client's original offer. If an attacker removes options from a ClientHello, both checks fail.
- A **downgrade sentinel** lets the client detect a downgrade. A TLS 1.3 server that negotiates TLS 1.2 must set the last 8 bytes of its ServerHello random to `44 4F 57 4E 47 52 44 01` (ASCII "DOWNGRD" then 01). For TLS 1.1 and below, the server uses `...00`. With (EC)DHE suites, the TLS 1.2 ServerKeyExchange signature covers that random, so an attacker cannot erase the sentinel. Static RSA has no such signature, so it gives no protection. A TLS 1.3 client that sees the sentinel aborts.
- The weak options are **gone**. TLS 1.3 has no SSL 3.0, export suites, CBC or static RSA to fall back to.

```
DOWNGRD_12 = bytes.fromhex("444f574e47524401")   # "DOWNGRD" + 0x01
DOWNGRD_11 = bytes.fromhex("444f574e47524400")   # "DOWNGRD" + 0x00

def check_server_random(server_random: bytes, negotiated: str) -> None:
    """What a TLS 1.3-capable client does when a server picks an older version."""
    if negotiated != "TLSv1.3" and server_random[-8:] in (DOWNGRD_12, DOWNGRD_11):
        raise ConnectionError("illegal_parameter: server supports TLS 1.3, "
                              "someone forced a downgrade")

print(DOWNGRD_12[:7].decode())                     # DOWNGRD
check_server_random(bytes(24) + b"\x8a" * 8, "TLSv1.2")   # genuine 1.2-only server: ok
try:
    check_server_random(bytes(24) + DOWNGRD_12, "TLSv1.2")
except ConnectionError as e:
    print(e)
```
*Runnable. This is the check from RFC 9846 section 4.2.3, reduced to its logic. Real clients do this check inside the TLS library.*

> **key:** Downgrade defence has two halves. First, **authenticate the negotiation** with transcript signatures, the sentinel and SCSV. Second, **delete the weak options**, so there is nothing to downgrade to. The second half is the one that always works.

> **tip:** Defender view.
> 
> - **Prevent**: disable SSL 3.0, TLS 1.0 and 1.1, export and CBC suites and small DH groups on servers and clients.
> - **Detect**: alert on clients or servers that negotiate anything below TLS 1.2. Proxy and IDS (intrusion detection system) logs record the version and suite, such as Zeek's ssl.log. The fallback pattern: repeated failed handshakes from one client, then a success at a lower version.
> - **Respond**: find and upgrade the legacy peer. Do not re-enable old versions.

**Quiz:** A server supports TLS 1.2 and SSL 3.0 and implements TLS_FALLBACK_SCSV. Interference on the path makes a browser fall back and retry with SSL 3.0. What happens?
A. The server accepts SSL 3.0, because the client asked for it
B. The browser detects the attacker's TCP reset and alerts the user
C. The server silently upgrades the connection to TLS 1.2
D. The server sees the SCSV, knows it supports a higher version than offered, and aborts with inappropriate_fallback

*Answer:* D. The server sees the SCSV, knows it supports a higher version than offered, and aborts with inappropriate_fallback. The SCSV tells the server "this is a fallback retry". If the server could have done better, the fallback means that someone interfered. So the server refuses the connection.

**Quiz:** Why can a man in the middle not erase the DOWNGRD sentinel from the ServerHello random?
A. The random is encrypted
B. The server's signature covers the server random (ServerKeyExchange in TLS 1.2), so a change breaks the signature check
C. The CA checks the sentinel
D. Every record repeats the sentinel

*Answer:* B. The server's signature covers the server random (ServerKeyExchange in TLS 1.2), so a change breaks the signature check. In a TLS 1.2 (EC)DHE handshake, the randoms are inputs to what the server signs. A change to any byte invalidates the signature. The client verifies that signature with the key in the certificate.

## Lesson 7: Reading an X.509 certificate field by field

A **certificate** is a signed statement: "this public key belongs to this name, for these purposes, between these dates". A certificate authority (CA) signs the statement. Your browser checks the CA's signature. So the browser can trust the key without ever having met the server.

The format is **X.509**. The name comes from its ITU-T recommendation number. ITU-T is the standards arm of the International Telecommunication Union, formerly CCITT. X.509 was first published in 1988 as part of the X.500 series of directory standards. The internet uses a profile of X.509 called **PKIX** (PKI using X.509), which RFC 5280 defines.

Certificates are written in **ASN.1** (Abstract Syntax Notation One, a language for describing data structures). They are encoded with **DER** (Distinguished Encoding Rules). DER has exactly one valid byte encoding for each value, so a signature over the bytes is unambiguous. The familiar `-----BEGIN CERTIFICATE-----` text is **PEM**: base64 of the DER bytes. PEM is named after Privacy-Enhanced Mail, a 1990s email standard whose text armour outlived it.

```
openssl x509 -in leaf.pem -noout -text        # trimmed
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: 01:ee:e6:aa:bb:52:1d:5e:14:fc:31:5f:d9:98:56:90
        Signature Algorithm: ecdsa-with-SHA256
        Issuer: C=US, O=SSL Corporation, CN=Cloudflare TLS Issuing ECC CA 3
        Validity
            Not Before: Sep 26 22:49:11 2026 GMT
            Not After : Dec 25 22:56:35 2026 GMT
        Subject: CN=example.com
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey   (P-256)
        X509v3 extensions:
            X509v3 Basic Constraints: critical
                CA:FALSE
            Authority Information Access:
                CA Issuers - URI:http://i.cf-i.ssl.com/Cloudflare-TLS-I-E3.cer
                OCSP - URI:http://o.cf-i.ssl.com
            X509v3 Subject Alternative Name:
                DNS:example.com, DNS:*.example.com
            X509v3 Certificate Policies:
                Policy: 2.23.140.1.2.1
            X509v3 Extended Key Usage:
                TLS Web Server Authentication
            X509v3 CRL Distribution Points:
                URI:http://c.cf-i.ssl.com/ae801ed1...a208.crl
            X509v3 Key Usage: critical
                Digital Signature
            CT Precertificate SCTs:
                Signed Certificate Timestamp: (2 of them, from 2 logs)
    Signature Algorithm: ecdsa-with-SHA256
    Signature Value: 30:44:02:20:34:69:57:c5:...
```
*A real leaf certificate that example.com served in November 2026, saved with openssl s_client -showcerts. Values change at every renewal. This certificate is valid for 90 days.*

**Animation: The parts of a certificate and what each is for**
1. A certificate has three parts: the to-be-signed body (tbsCertificate), the algorithm the CA used, and the CA's signature over the body. Every field you rely on is inside the signed body.
2. Who: Issuer names the CA that signed; Subject and, crucially, Subject Alternative Name list who the certificate is for. Clients match the hostname against SAN only.
3. What key and when: the subject's public key (here an ECDSA P-256 key) and a validity window. Serial number is unique per CA, so a CA can name this exact certificate in a revocation.
4. What the key may do: Basic Constraints CA:FALSE (cannot sign other certificates), Key Usage (digital signature) and Extended Key Usage (TLS server authentication).
5. Where to look things up: Authority Information Access (the issuer's URL and the OCSP, Online Certificate Status Protocol, URL), CRL (certificate revocation list) Distribution Points, and SCTs proving CT logging (lessons 12, 13).
6. The CA's signature covers all of it. Change one byte, such as adding a name to the SAN, and the signature no longer verifies with the issuer's public key.

Field notes:

- **Subject Alternative Name (SAN)**: the list of names (DNS names, IP addresses) that the certificate is valid for. The name says "alternative" because X.509 originally identified subjects by a directory-style distinguished name. Today SAN is the only place a client should look. [RFC 9525](https://www.rfc-editor.org/rfc/rfc9525) says the Common Name (CN) "MUST NOT be used to identify a service".
- **Wildcards**: `*.example.com` matches exactly one label (one dot-separated part of the name) in the leftmost position. It matches `www.example.com`, but not `example.com` or `a.b.example.com`.

- **Basic Constraints** says whether this certificate is a CA. `pathlen` limits how many CA certificates may follow below it.
- **Key Usage** restricts the key: `keyCertSign` for CAs, `digitalSignature` for TLS servers. **Extended Key Usage** names purposes, here `serverAuth`.
- **Certificate Policies** `2.23.140.1.2.1` is the CA/Browser Forum's identifier for a *domain-validated* certificate (lesson 10).
- **critical** means: a client that does not understand this extension must reject the certificate. The client must not ignore the extension.

> **warn:** A common misconception is "the CN must match the hostname". Modern clients ignore CN for name matching and check SAN only. A certificate with the right CN but no matching SAN entry fails in browsers and in Python's ssl module.

**Quiz:** A certificate has `Basic Constraints: CA:FALSE` and `Key Usage: Digital Signature`. Its owner uses its key to sign another certificate for `bank.example`. What should a client do with the new certificate?
A. Trust it, because it chains to a trusted root
B. Trust it only if bank.example is in the original SAN
C. Reject it: the issuer says CA:FALSE and lacks keyCertSign, so it may not issue certificates
D. Ask the user

*Answer:* C. Reject it: the issuer says CA:FALSE and lacks keyCertSign, so it may not issue certificates. Basic Constraints and Key Usage exist exactly to stop leaf certificates from acting as CAs. Path validation must check them on every issuer in the chain. Code that skips this check is a classic class of bug.

**Quiz:** Which name does `*.shop.example` cover?
A. shop.example
B. api.shop.example
C. v2.api.shop.example
D. All three

*Answer:* B. api.shop.example. The wildcard stands for exactly one whole label on the left. It does not match the bare domain, and it does not span two labels (RFC 9525).

## Lesson 8: Chains and roots: how a browser validates a certificate

Your device ships with a **trust store** (or root store). A trust store is a list of a few hundred **root certificates**: self-signed CA certificates that the operating system or browser vendor decided to trust. Mozilla, Apple, Microsoft and Google each run a **root program**. A root program sets the rules that a CA must follow to be included.

Roots almost never sign server certificates directly. CAs keep the root private keys offline. Roots sign **intermediate** CA certificates, and intermediates sign the **leaf** (end-entity) certificate for your site. If an intermediate is compromised, the CA can revoke it without replacing a root that is built into billions of devices. The server sends the leaf and the intermediates. RFC 9846 lets the server omit the root, because the client must already have it.

**Animation: The chain example.com actually sends, and how the client links it**
1. The server sends its leaf for example.com and two intermediates, plus a cross-signed copy of the root (scene 3). It never needs to send the self-signed root that clients already hold.
2. The client links each certificate's Issuer to the next one's Subject and checks each signature with the issuer's public key: leaf by Issuing CA 3, Issuing CA 3 by Transit CA R2.
3. Transit CA R2 was issued by SSL.com TLS ECC Root CA 2022. That root is in the local trust store, so the path ends at a trust anchor and validation can succeed.
4. Cross-signing: the same root key also exists as a certificate signed by an older root (AAA Certificate Services). Old devices that lack the new root can build the longer path instead.
5. So one leaf can have several valid paths. Clients do path building and pick one; OpenSSL here stopped at the 2022 root because it trusts it directly. Lesson 11 shows the outage this caused in 2021.

**What validation checks, step by step.** The steps are RFC 5280 path validation plus the browser's extra policy.

1. **Build a path** from the leaf to a certificate in the trust store, with the certificates the server sent. Some clients also fetch a missing intermediate from the AIA "CA Issuers" URL. Many libraries do not.
2. **Verify every signature** along the path with the issuer's public key. The algorithm must be acceptable: no MD5 or SHA-1, and adequate key sizes.
3. **Check the validity dates** of every certificate against the current time.
4. **Check CA permissions** on every issuer: Basic Constraints CA:TRUE, `pathlen` not exceeded, and Key Usage includes keyCertSign. Also respect any **name constraints** (limits on the names a CA may issue for).
5. **Check the purpose**: the leaf's Extended Key Usage must allow serverAuth.
6. **Match the hostname** against the leaf's SAN (next lesson).
7. **Check revocation** according to the client's policy (lesson 13). **Check Certificate Transparency**: Chrome and Apple platforms require valid SCTs (lesson 12).

```
import ssl, socket, datetime
from cryptography import x509     # pip install cryptography

host = "example.com"
ctx = ssl.create_default_context()
with socket.create_connection((host, 443)) as raw:
    with ctx.wrap_socket(raw, server_hostname=host) as tls:
        # Python 3.13+: the chain exactly as the server sent it
        chain = [x509.load_der_x509_certificate(c)
                 for c in tls.get_unverified_chain()]

now = datetime.datetime.now(datetime.timezone.utc)
for child, parent in zip(chain, chain[1:]):
    print("cert  :", child.subject.rfc4514_string())
    assert child.issuer == parent.subject        # names link up
    child.verify_directly_issued_by(parent)      # signature checks out
    bc = parent.extensions.get_extension_for_class(x509.BasicConstraints)
    assert bc.value.ca                           # parent may sign certs
    assert child.not_valid_before_utc <= now <= child.not_valid_after_utc
    print("  ok: signed by the next cert, a CA, and in date")

# Output (November 2026):
# cert  : CN=example.com
#   ok: signed by the next cert, a CA, and in date
# cert  : CN=Cloudflare TLS Issuing ECC CA 3,O=SSL Corporation,C=US
#   ok: signed by the next cert, a CA, and in date
# cert  : CN=SSL.com TLS Transit ECC CA R2,O=SSL Corporation,C=US
#   ok: signed by the next cert, a CA, and in date
```
*Runnable with the cryptography package. This code walks steps 2 to 4 by hand to show the mechanism. Real code must leave all of this work to the TLS library, which also does path building, name constraints and policy.*

```
openssl verify -show_chain -untrusted intermediates.pem leaf.pem
leaf.pem: OK
Chain:
depth=0: CN=example.com (untrusted)
depth=1: C=US, O=SSL Corporation, CN=Cloudflare TLS Issuing ECC CA 3 (untrusted)
depth=2: C=US, O=SSL Corporation, CN=SSL.com TLS Transit ECC CA R2 (untrusted)
depth=3: C=US, O=SSL Corporation, CN=SSL.com TLS ECC Root CA 2022

openssl verify -untrusted intermediates.pem -verify_hostname example.org leaf.pem
error 62 at 0 depth lookup: hostname mismatch
```
*Real output. The server also sent the cross-signed root certificate, but OpenSSL ended the path at the root it already trusts. "untrusted" means "supplied by the server, trusted only through the chain".*

> **key:** Trust flows down from the trust store, never up from the server. Everything the server sends is only a candidate. A certificate becomes trusted when a signature path connects it to a root you already had.

**Quiz:** A server sends only its leaf certificate, without the intermediate. Browsers on some laptops work, but a Python script fails with "unable to get local issuer certificate". Why?
A. Python does not support ECDSA certificates
B. The leaf certificate has expired
C. Python needs the server to send the root certificate
D. Some browsers fetch or cache the missing intermediate (for example from the AIA URL); Python's ssl module does not, so it cannot build a path to a root

*Answer:* D. Some browsers fetch or cache the missing intermediate (for example from the AIA URL); Python's ssl module does not, so it cannot build a path to a root. Path building needs every link. Browsers often compensate for a missing intermediate, and that hides the misconfiguration. Fix the server so that it sends the full chain (leaf plus intermediates).

**Quiz:** Why do CAs issue leaf certificates from intermediates instead of directly from the root?
A. So the root key can stay offline, and a compromised or retired intermediate can be replaced without changing trust stores on every device
B. Roots cannot sign leaf certificates
C. Intermediates are faster to verify
D. Because browsers ignore root signatures

*Answer:* A. So the root key can stay offline, and a compromised or retired intermediate can be replaced without changing trust stores on every device. Roots are expensive to replace: they live in operating systems and devices that update slowly. CAs keep roots offline and delegate day-to-day issuance to intermediates. This design limits the damage that a compromise can do.

## Lesson 9: Hostname checks and the code that turns verification off

Chain validation answers "is this a genuine certificate?". It does not answer "is it a certificate **for the server I meant**?". A valid certificate for `attacker.example` passes chain validation perfectly. The **hostname check** closes that gap. The name that the client intended (the reference identity) must match a SAN entry in the leaf.

In 2012, Martin Georgiev, Dan Boneh, Vitaly Shmatikov and colleagues wrote a paper titled [The most dangerous code in the world](https://crypto.stanford.edu/~dabo/pubs/abstracts/ssl-client-bugs.html). They were security researchers at the University of Texas at Austin and Stanford University. They found that certificate validation was "completely broken" in payment SDKs, cloud libraries and banking apps. The main cause was confusing APIs, which let developers skip chain or hostname checks without noticing.

**Animation: Matching a hostname against SAN entries (RFC 9525 rules)**
1. Split both names into labels and compare case-insensitively. Different label counts can never match, because a wildcard covers exactly one label.
2. www.example.com against *.example.com: three labels each, leftmost is the wildcard, the rest (example, com) match. True.
3. example.com: it matches the exact SAN entry example.com, but the wildcard alone would not cover it (2 labels against 3).
4. a.b.example.com has four labels; neither entry has four. False: wildcards do not span dots.
5. example.com.evil.test: a naive check like host.startswith(name) or substring search would say yes. Label-by-label comparison says no.

Hostname matching is subtle enough that you should never write it yourself. The hard cases include internationalised names, IP addresses and wildcard rules. This sketch exists only to show the rules. The real danger is code that turns checking off. Every popular stack has a switch for it:

- Python: `ssl.CERT_NONE`, `check_hostname = False`, `requests.get(url, verify=False)`
- curl: `-k` / `--insecure`; Node.js: `rejectUnauthorized: false` or `NODE_TLS_REJECT_UNAUTHORIZED=0`
- Go: `InsecureSkipVerify: true`; Java: a TrustManager whose check methods do nothing

All of these switches keep the encryption and drop the authentication. A man in the middle then presents its own certificate and reads everything. The usual reason for a switch is an internal service with a private CA. The right fix is to trust that CA, not to trust everyone.

```
import socket, ssl

def connect(host, ctx):
    with socket.create_connection((host, 443), timeout=10) as raw:
        with ctx.wrap_socket(raw, server_hostname=host) as tls:
            return tls.version()

good = ssl.create_default_context()      # CERT_REQUIRED, check_hostname=True
for host in ["expired.badssl.com", "wrong.host.badssl.com",
             "self-signed.badssl.com"]:
    try:
        connect(host, good)
    except ssl.SSLCertVerificationError as e:
        print(host, "->", e.verify_message)

# VULNERABLE: what "make the error go away" code looks like
bad = ssl.create_default_context()
bad.check_hostname = False               # Python requires this first
bad.verify_mode = ssl.CERT_NONE          # accepts ANY certificate
print("self-signed.badssl.com ->", connect("self-signed.badssl.com", bad))

# FIXED for an internal service: trust your CA, keep every check on
# internal = ssl.create_default_context(cafile="internal-root-ca.pem")
# (needs your own CA file; lesson 15 builds one)
```
*Runnable against badssl.com, a public site that serves deliberately broken certificates. Output: "certificate has expired", "Hostname mismatch...", "self-signed certificate", then TLSv1.2. The insecure context connected to a certificate that nobody vouched for.*

**Expired certificates** are the other everyday failure. They usually cause an outage rather than a breach. Someone renews a certificate by hand once a year. One year they forget, and every client starts to refuse the site. As maximum lifetimes shrink (lesson 10), manual renewal stops being viable. The fix is automation and expiry monitoring.

Do not "temporarily" disable verification during the outage, because temporary flags tend to stay in the code.

> **tip:** Defender view.
> 
> - **Prevent**: ban the switches above in code review and with linters. Bandit, a Python security linter, flags `verify=False`. Pass a CA bundle for private services.
> - **Detect**: search repositories and container images for the flags. Test clients in CI (continuous integration) against broken endpoints like those on badssl.com. Monitor certificate expiry on every endpoint.
> - **Respond**: treat traffic from a client that had verification off as exposed to anyone on its path.

**Quiz:** A developer gets `CERTIFICATE_VERIFY_FAILED` talking to `https://billing.internal`, whose certificate comes from the company's private CA. What is the right fix?
A. Set verify=False for that one call
B. Set check_hostname=False but keep CERT_REQUIRED
C. Load the company root CA into the client's trust settings (for example cafile=...) and keep both checks on
D. Switch to plain HTTP inside the network

*Answer:* C. Load the company root CA into the client's trust settings (for example cafile=...) and keep both checks on. The error is correct: the client does not know the private CA. If you teach the client that CA, it keeps full authentication. If you disable either check, any machine on the path can impersonate billing.internal.

**Quiz:** Why is `check_hostname = False` dangerous even when the chain is still verified (CERT_REQUIRED)?
A. It disables encryption
B. The client would accept any valid certificate for any domain, and an attacker can get one for their own domain in minutes
C. It makes the handshake slower
D. It turns off forward secrecy

*Answer:* B. The client would accept any valid certificate for any domain, and an attacker can get one for their own domain in minutes. Chain validation proves that a CA vouched for some name. Without the hostname check, the attacker presents a genuine certificate for a domain they own.

## Lesson 10: Certificate authorities, the CA/Browser Forum and ACME

A **certificate authority** is an organisation whose signatures your trust store accepts. Policy gives a CA that power, not technology. Each root program (Mozilla, Apple, Microsoft, the Chrome Root Program) decides which CAs to include, and it can remove them.

The root programs and the CAs meet in the **CA/Browser Forum** (CA/B Forum), an association of certificate issuers and browser and platform vendors. Its **Baseline Requirements** for TLS server certificates set the minimum rules that every publicly trusted CA must follow. The forum adopted version 1.0 in November 2011. It took effect in July 2012. The rules cover how to validate a domain, which fields certificates may contain, key sizes, maximum lifetimes, logging and audits. Root programs require annual audits against the Baseline Requirements.

CAs sell three validation levels. **DV** (domain validated) proves only control of the domain name. **OV** (organisation validated) and **EV** (extended validation) also check the company's legal identity. But TLS gives the same cryptographic protection for all three.

Domain validation means proof of control of the name *right now*. The Baseline Requirements list the allowed methods. The common methods put a random value where only the domain's controller could put it. The value goes in a file on the website, a DNS record, or a special certificate served on port 443.

**ACME** (Automatic Certificate Management Environment) automates exactly that proof. RFC 8555 defined ACME in 2019. Its authors came from Cisco, the EFF (Electronic Frontier Foundation), Let's Encrypt and the University of Michigan. ACME was built for **Let's Encrypt**, a free CA run by the nonprofit ISRG (Internet Security Research Group). Many CAs now support ACME.

**Animation: Getting a certificate with ACME (http-01 challenge)**
1. The ACME client on the web server has an account key pair. It asks the CA for a new order for example.com.
2. The CA replies with challenges. For http-01 it hands over a random token that the client must publish over plain HTTP.
3. The client writes token.thumbprint (the key authorization, binding the token to its account key) to /.well-known/acme-challenge/<token> on its own web server.
4. The CA fetches that URL, from several network vantage points at once so that a single local hijack of routing or DNS is not enough to fool it.
5. Domain proven. The client sends a CSR (certificate signing request) with its server's public key. The CA logs a precertificate to CT logs and returns the signed certificate.

```
# http-01: the CA requests this over plain HTTP, port 80
GET /.well-known/acme-challenge/LoqXcYV8...jxAjEuX0 HTTP/1.1
Host: example.com
# body returned: <token>.<base64url SHA-256 thumbprint of the account key>

# dns-01: a TXT record instead (works for wildcards and for hosts with no web server)
_acme-challenge.example.com. 300 IN TXT "gfj9Xq...Rg85nM"

# CAA records: which CAs may issue for this domain at all
example.com. IN CAA 0 issue "letsencrypt.org"
example.com. IN CAA 0 iodef "mailto:security@example.com"   # where to report policy violations
```
*Formats from RFC 8555 and RFC 8659 (token values truncated as in the RFCs). CAA lets a domain owner restrict issuance. CAs must check CAA before they issue.*

**CAA** (Certification Authority Authorization, [RFC 8659](https://www.rfc-editor.org/rfc/rfc8659)) is a DNS record that lists which CAs may issue for a domain. The Baseline Requirements have required CAs to check CAA since 2017. CAA does not stop a compromised CA, but it stops attackers from tricking honest CAs into issuing.

Certificate lifetimes keep shrinking because a certificate is a snapshot. The longer a certificate lives, the more likely its facts have changed: who controls the domain, and whether the key is safe. Renewal at that rate only works with automation. ACME clients can ask the CA when to renew with ARI (ACME Renewal Information, [RFC 9773](https://www.rfc-editor.org/rfc/rfc9773)). CA/B Forum ballot SC-081 (2025) set this schedule for the maximum validity of new certificates:

**Animation: Maximum TLS certificate lifetime (CA/B Forum Baseline Requirements)**
1. Certificates issued before 15 March 2026 could be valid for up to 398 days, roughly 13 months.
2. From 15 March 2026: 200 days. From 15 March 2027: 100 days. From 15 March 2029: 47 days, and domain validation results may then be reused for only 10 days.

> **key:** Domain validation proves control of a name at one moment, nothing more. Anyone who can control your DNS or your web server's port 80 for a few minutes can get a valid certificate for your domain. CAA, multi-perspective validation and CT monitoring exist for that reason.

**Quiz:** An attacker briefly hijacks example.com's DNS records at the registrar. What can they most likely do?
A. Get a valid DV certificate for example.com through a DNS or HTTP challenge, because they now control the name
B. Nothing, because certificates require company paperwork
C. Only read existing traffic
D. Revoke example.com's current certificate

*Answer:* A. Get a valid DV certificate for example.com through a DNS or HTTP challenge, because they now control the name. DV issuance trusts whoever controls the domain at validation time. CAA does not help if the attacker can also change the CAA record. CT monitoring is how the real owner finds out (lesson 12).

**Quiz:** Why does ACME's key authorization include a thumbprint of the client's account key, and not only the token?
A. It binds the proof to one ACME account, so a different account cannot reuse someone else's published token to get authorized
B. To make the file larger
C. Because the CA cannot generate random tokens
D. To encrypt the token

*Answer:* A. It binds the proof to one ACME account, so a different account cannot reuse someone else's published token to get authorized. The CA checks that the published value matches the token AND the account that requests the order. So the proof of control is tied to a specific requester.

## Lesson 11: When CAs fail: DigiNotar, Symantec and an expired root

Every trusted CA can sign for **every** domain. So your HTTPS site is only as secure as the weakest CA that your users' devices trust. Three cases show the three ways this trust breaks: a CA is hacked, a CA stops following the rules, or a CA's root expires.

**DigiNotar, 2011.** DigiNotar was a Dutch CA. It also issued Dutch government certificates.

The security firm Fox-IT investigated the attack (code name Operation Black Tulip). Fox-IT found that an intruder first entered DigiNotar's web servers on 17 June 2011. On 1 July the intruder reached the network segment that held the CA servers, and then controlled every CA server. Investigators identified **531 rogue certificates** in a list that was not exhaustive. The list included a wildcard `*.google.com`.

**Animation: DigiNotar 2011 (days from 1 June)**
1. 17 June: first entry through web servers in DigiNotar's external DMZ (a network zone between the internet and internal systems). 1 July: the secure network with the CA servers is compromised.
2. Between 10 and 20 July the intruder issues rogue certificates for Google and other domains, including Skype, Mozilla add-ons and Microsoft update (as reported from Fox-IT's preliminary findings).
3. July and August: the fake Google certificate is used to intercept Gmail, mostly in Iran. DigiNotar's OCSP logs later suggested over 300,000 users, primarily Iranian.
4. Late August: Chrome's built-in key pins for Google reject the certificate and a user in Iran reports the error. Google announces it on 29 August; browsers begin distrusting DigiNotar.
5. 3 September: Google rejects all DigiNotar CAs; Microsoft moves them to its untrusted store (updates of 6 and 13 September). DigiNotar later went bankrupt.

Sources for the timeline: Fox-IT's findings as quoted by [Threatpost](https://threatpost.com/final-report-diginotar-hack-shows-total-compromise-ca-servers-103112) and [The Register](https://www.theregister.com/2011/09/06/diginotar_audit_damning_fail/), the [EFF's post-mortem](https://www.eff.org/deeplinks/2011/09/post-mortem-iranian-diginotar-attack) (which confirms that Chrome's pinning detected the attack), [Google's announcement](https://security.googleblog.com/2011/08/update-on-attempted-man-in-middle.html) and [Microsoft advisory 2607712](https://learn.microsoft.com/en-us/security-updates/securityadvisories/2011/2607712). The start and end dates of the interception in the timeline are approximate.

Note what caught the attack. It was not the CA, and it was not revocation. It was a browser that had hard-coded which keys Google uses (lesson 14).

**Symantec, 2015 to 2018.** Symantec ran a large CA business under several brands (Thawte, VeriSign, GeoTrust, RapidSSL). In 2015, Symantec turned out to have issued test certificates for google.com without Google's knowledge. Google then [searched Certificate Transparency logs](https://security.googleblog.com/2015/10/sustaining-digital-certificate-security.html) and found more. Symantec's own audit added 164 certificates over 76 domains and 2,458 for unregistered domains.

In January 2017, more non-compliant issuance became known. It included organisations that Symantec had allowed to issue without proper oversight.

Chrome responded with a staged distrust. Chrome 66 (2018) stopped trusting Symantec certificates issued before 1 June 2016. Chrome 70 (October 2018) removed trust in the old infrastructure entirely. Symantec sold the business to DigiCert.

The pattern repeated in 2024. After years of compliance failures, Chrome [stopped trusting](https://security.googleblog.com/2024/06/sustaining-digital-certificate-security.html) new Entrust certificates from 12 November 2024.

**Let's Encrypt root expiry, 30 September 2021.** This case was not an attack. It was an operational lesson. Let's Encrypt's own root, ISRG Root X1, was new. For compatibility, Let's Encrypt also chained its certificates through a **cross-signature** from an older, widely trusted root, DST Root CA X3.

DST Root CA X3 expired on 30 September 2021. Devices that never received ISRG Root X1 (unpatched older phones, embedded devices) then began to fail. A subtler failure hit clients that used OpenSSL 1.0.x. Even when these clients *did* trust ISRG Root X1, a quirk in their path building could pick the expired path and fail anyway. Let's Encrypt documented this risk months ahead in its [expiration notice](https://letsencrypt.org/docs/dst-root-ca-x3-expiration-september-2021/). The notice advised API and IoT operators to check exactly these two conditions.

> **tip:** Defender view. **Prevent**: set CAA so that only your chosen CAs can issue. Keep certificate issuance automated, so you can switch CA within days if root programs distrust your CA.
> 
> **Detect**: monitor CT logs for certificates on your domains (next lesson). Watch root program announcements for your CA.
> 
> **Respond**: when root programs distrust a CA or a root expires, replace certificates before the browser deadline. Test old clients that depend on a cross-sign.

**Quiz:** A CA in another country, which your company never uses, is compromised. It issues a certificate for your domain. Why are your users at risk?
A. They are not, because your certificate is from a different CA
B. Because CAs share private keys
C. Only if your CAA record allows that CA
D. Because browsers accept a certificate from any trusted CA for any domain, unless something else (pinning, CT enforcement, distrust) stops it

*Answer:* D. Because browsers accept a certificate from any trusted CA for any domain, unless something else (pinning, CT enforcement, distrust) stops it. The Web PKI has no built-in link between a domain and its CA. CAA only instructs honest CAs at issuance time. A compromised CA ignores CAA. CT logging requirements and monitoring are what make such certificates visible.

**Quiz:** Why did some clients fail after 30 September 2021 even though they trusted ISRG Root X1?
A. ISRG Root X1 was revoked that day
B. Their path building (for example OpenSSL 1.0.x) chose the chain through the expired DST Root CA X3 cross-sign instead of the valid path to ISRG Root X1
C. Let's Encrypt changed signature algorithms
D. Their system clocks were wrong

*Answer:* B. Their path building (for example OpenSSL 1.0.x) chose the chain through the expired DST Root CA X3 cross-sign instead of the valid path to ISRG Root X1. Two valid-looking paths existed. Modern libraries try alternatives. OpenSSL 1.0.x had a quirk that made it fail on the expired path. Path building is part of validation, and bugs in path building cause outages.

## Lesson 12: Certificate Transparency: logging every certificate

DigiNotar's rogue certificates stayed invisible until one happened to hit a pinned site. Ben Laurie, Adam Langley and Emilia Kasper designed **Certificate Transparency** (CT) at Google (RFC 6962, 2013). The idea has two parts:

- Every publicly trusted certificate appears in public, append-only **logs**.
- Browsers refuse certificates that are missing from the logs.

A CA can still mis-issue, but it can no longer do so secretly.

Each CT log uses a **Merkle tree**: a hash tree in which each parent node is the hash of its children. So one root hash commits to every entry. The tree is named after its inventor, the cryptographer Ralph Merkle.

The log can prove two things. First, that it includes a certificate. Second, that today's tree extends yesterday's without rewriting history. Anyone can audit both proofs. (Newer logs serve the same tree as static tiles, the [Static CT API](https://github.com/C2SP/C2SP/blob/main/static-ct-api.md), which Chrome accepts.)

**Animation: How a certificate gets logged, checked and watched**
1. Before issuing, the CA builds a precertificate: the final certificate plus a critical poison extension so it cannot be used for TLS itself.
2. The CA submits it to several logs. Each returns an SCT (signed certificate timestamp): a signed promise to add it to the log within its Maximum Merge Delay (MMD).
3. The CA embeds the SCTs in the final certificate as an extension (the "CT Precertificate SCTs" seen in lesson 7) and signs it.
4. The browser checks the SCT signatures against logs it knows. Chrome requires SCTs from 2 logs for certificates valid up to 180 days, 3 for longer, from at least two log operators.
5. Monitors read every log entry. A domain owner's monitor alerts on any certificate for their names that they did not request: the mis-issuance becomes visible within hours.

RFC 6962 allows three ways to deliver SCTs:

- embedded in the certificate (by far the most common)
- in a TLS extension during the handshake
- inside a stapled OCSP response

The [Chrome CT policy](https://googlechrome.github.io/CertificateTransparency/ct_policy.html) is explicit: a certificate that fails the policy is not a root program violation. The certificate only fails to validate in Chrome.

CT has already proved its value. Google used CT to find the extent of Symantec's test certificates in 2015, "using only the Certificate Transparency logs and a few minutes of work".

Plan for one side effect: **every name in a publicly trusted certificate becomes public**. Attackers read CT logs to discover hostnames such as `vpn-staging.corp.example`. For internal names, use a private CA (lesson 15) or a wildcard.

```
import json, urllib.request

domain = "example.com"
url = f"https://crt.sh/?q={domain}&output=json&exclude=expired"
with urllib.request.urlopen(url, timeout=60) as r:
    entries = json.load(r)

issuers = {}
for e in entries:
    issuers[e["issuer_name"]] = issuers.get(e["issuer_name"], 0) + 1
print(len(entries), "unexpired log entries for", domain)
for name, n in sorted(issuers.items(), key=lambda x: -x[1]):
    print(f"{n:4}  {name}")

# Output (November 2026, abridged):
# 16 unexpired log entries for example.com
#    6  C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication CA OV R36
#    3  C=NL, O=eMudhra BV, CN=EM DV TLS CA - G3B
#    3  C=US, O=SSL Corporation, CN=Cloudflare TLS Issuing ECC CA 3
```
*Runnable. crt.sh is a free CT search service that the CA Sectigo runs. Precertificates and final certificates usually appear as separate entries. A monitor runs this script on a schedule and alerts on any issuer you do not use. Add retries, because crt.sh often answers 502. Counts change daily.*

> **tip:** Defender view. **Prevent**: CT does not prevent issuance, so pair CT with CAA.
> 
> **Detect**: subscribe to a CT monitor for every domain you own. Use crt.sh queries, or a commercial or open-source monitor. Alert on unknown issuers, unknown names and sudden bursts.
> 
> **Respond**: treat an unexpected certificate as an incident. Ask the CA to revoke it. Find out how someone passed validation (DNS hijack? stale web server?), and fix that path.

**Quiz:** A trusted CA issued a rogue certificate for your domain but never logged it to CT. What happens when an attacker uses it against a current Chrome user?
A. It works, because the CA signature is valid
B. Chrome shows it with a warning the user can click through
C. Chrome rejects it because it lacks the required SCTs
D. It works only on HTTP/1.1

*Answer:* C. Chrome rejects it because it lacks the required SCTs. Chrome enforces CT. In Chrome, publicly trusted certificates without enough valid SCTs fail validation. To pass, the certificate must be in the logs, and the logs make it visible to the domain owner.

**Quiz:** What does an SCT prove at the moment the browser sees it?
A. That the certificate is already in the Merkle tree
B. That the domain owner approved the certificate
C. That the certificate is not revoked
D. That a log signed a promise to include the certificate within its maximum merge delay; auditors later check that the log kept the promise

*Answer:* D. That a log signed a promise to include the certificate within its maximum merge delay; auditors later check that the log kept the promise. An SCT is a timestamped promise. Auditors check inclusion afterwards through Merkle proofs. Browsers distrust a log that breaks its promises.

## Lesson 13: Revocation: CRL, OCSP, stapling, and why short-lived certs won

Suppose your server's private key leaks. Your certificate is still valid for months. The thief can use the certificate to impersonate you. **Revocation** means the CA declares "do not trust this certificate any more" before the certificate expires. Two mechanisms carry that message:

- A **CRL** (certificate revocation list, RFC 5280) is a list of revoked serial numbers. The CA signs the CRL and publishes it at the URL in the certificate's CRL Distribution Points extension. Clients download the CRL periodically.
- **OCSP** (Online Certificate Status Protocol, [RFC 6960](https://www.rfc-editor.org/rfc/rfc6960)): the client asks the CA's responder about one serial number. The responder returns a signed "good", "revoked" or "unknown" answer, valid for some days.

**OCSP stapling** (the TLS `status_request` extension, RFC 6066) moves the lookup to the *server*. The server fetches its own OCSP response and attaches ("staples") it to the handshake. So the client does not need to contact the CA.

**Must-Staple** ([RFC 7633](https://www.rfc-editor.org/rfc/rfc7633)) is a certificate extension. It tells clients to reject the certificate if no staple arrives.

**Animation: Why soft-fail revocation checking does not stop an attacker**
1. The attacker holds a stolen key and its certificate, which the CA has already revoked. Sitting on the victim's network path, it answers the victim's TLS connection with that certificate.
2. The browser asks the CA's OCSP responder whether the certificate is revoked. That request crosses the same network the attacker controls.
3. The attacker drops it. To the browser this looks like any flaky network or captive portal (a Wi-Fi login page that blocks traffic until you sign in).
4. Soft-fail: no answer means "accept". The revoked certificate is trusted. Hard-fail would break on every flaky network and make the OCSP service a single point of failure, so clients do not do it.
5. Stapling does not fix it either: the attacker can staple an old "good" response captured before revocation, valid until its Next Update. Only expiry is certain, hence short-lived certificates.

Adam Langley of Google set out this argument in 2014 ([No, don't enable revocation checking](https://www.imperialviolet.org/2014/04/19/revchecking.html)). Everyone soft-fails. An attacker who can use a stolen certificate is almost always in a position to block the revocation check too. That fact makes online soft-fail checking "completely useless".

OCSP also leaks privacy: the responder learns which site each IP address is visiting. Browsers now download compact revocation lists in the background instead (Chrome's CRLSets, Firefox's CRLite). Since March 2024, CAs may drop OCSP (ballot SC-063).

The ecosystem followed. **Let's Encrypt ended OCSP**:

1. It dropped OCSP URLs from certificates on 7 May 2025.
2. It turned off its responders on 6 August 2025.
3. It now publishes revocation only through CRLs.

Let's Encrypt cited privacy as the first reason ([announcement](https://letsencrypt.org/2024/12/05/ending-ocsp/)).

Lifetimes also shrink. Let's Encrypt's **six-day certificates** (generally available since January 2026) contain no OCSP or CRL URL at all. The reason: a stolen key is useful for days at most.

```
openssl x509 -in leaf.pem -noout -ocsp_uri
http://o.cf-i.ssl.com

echo | openssl s_client -connect example.com:443 -servername example.com -status
OCSP Response Data:
    OCSP Response Status: successful (0x0)
    Responder Id: C = US, O = SSL Corporation, CN = Cloudflare TLS Issuing ECC CA 3
    Produced At: Nov 11 19:41:00 2026 GMT
    Certificate ID:
      Serial Number: 01EEE6AABB521D5E14FC315FD9985690
    Cert Status: good
    This Update: Nov 11 19:41:00 2026 GMT
    Next Update: Nov 18 19:41:00 2026 GMT
```
*Real output (trimmed). example.com staples a signed OCSP response that is valid for seven days. A stolen copy would keep saying "good" until 18 November, even if the CA revoked the certificate on the 12th.*

> **tip:** Defender view. **Prevent**: automate issuance with short lifetimes, so a leaked key ages out quickly. Where possible, keep private keys in an HSM (hardware security module) or a managed key service.
> 
> **Detect**: watch for key exposure, such as secrets in repositories or memory-disclosure CVEs on your TLS stack. Watch CT for unexpected certificates.
> 
> **Respond**: on key compromise, revoke AND generate a new key. A reissue with the old key changes nothing. Then find every server that held the key.

> **warn:** "We revoked the certificate, so we are safe" is a hope, not a fact. Revocation reaches clients slowly and unreliably. Assume that an attacker can use a compromised certificate until it expires. Choose your certificate lifetimes with that in mind.

**Quiz:** Why do browsers treat a failed OCSP lookup as "good" (soft-fail) instead of rejecting the site?
A. Because hard-fail would break sites on every flaky network or captive portal, and would make OCSP responders single points of failure
B. Because OCSP responses are never signed
C. Because the CA/B Forum abolished revocation
D. Because OCSP only works for EV certificates

*Answer:* A. Because hard-fail would break sites on every flaky network or captive portal, and would make OCSP responders single points of failure. Availability forced soft-fail. The unfortunate consequence: the attacker who matters, one on your network path, can block the lookup and get the soft-fail outcome.

**Quiz:** A company's server key leaks. Its certificate has 300 days left. Which plan limits the damage most?
A. Revoke the certificate and keep using the same key with a new certificate
B. Do nothing until expiry
C. Revoke the certificate, generate a new key pair, get a new certificate, and move to automated short-lived certificates
D. Turn on OCSP stapling

*Answer:* C. Revoke the certificate, generate a new key pair, get a new certificate, and move to automated short-lived certificates. The thief can still use a new certificate on the old key. Revocation helps where clients check CRLs. But short lifetimes bound the exposure, however clients check.

## Lesson 14: HSTS, preloading and why browsers dropped pinning headers

TLS only helps if the connection uses TLS. When a user types `bank.example`, the browser may first try plain `http://`. The server then redirects to HTTPS. An attacker on the path can intercept that first plain request and keep the victim on HTTP. Meanwhile, the attacker proxies the traffic to the real HTTPS site. This attack is **SSL stripping**: nobody forges a certificate, and the victim never gets to TLS.

**HSTS** (HTTP Strict Transport Security, [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797)) is a response header. It tells the browser "for the next max-age seconds, only ever use HTTPS for this host". HSTS also removes the click-through. RFC 6797 requires "no user recourse", so the user cannot bypass certificate errors on an HSTS host.

**Animation: SSL stripping, and what HSTS changes**
1. First visit, no HSTS: the browser sends plain HTTP. The attacker in the middle intercepts it.
2. The attacker talks HTTPS to the real bank, so the bank sees a normal secure session...
3. ...and serves the page back over plain HTTP, rewriting https links to http. The victim types a password into an unencrypted page.
4. With HSTS remembered from an earlier visit, or preloaded in the browser, the browser rewrites the URL to https:// before sending anything. There is no plain request to intercept.

```
# Sent on every HTTPS response
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload

# max-age            seconds the browser remembers the policy (here 2 years)
# includeSubDomains  every subdomain is HTTPS-only too
# preload            consent to be added to browsers' built-in list
```
*Example header from hstspreload.org, the site that manages Chrome's preload list. Raise max-age in stages (5 minutes, a week, a month). Check for broken subdomains first.*

HSTS has a first-visit gap: before the browser has seen the header once, nothing protects it. The **preload list** closes that gap, because browsers ship with the preloaded HSTS domains built in. [hstspreload.org](https://hstspreload.org/) requires three things:

- a valid certificate
- HTTPS on every subdomain
- a header with `max-age` of at least one year, plus `includeSubDomains` and `preload`

The site now says preloading is **not recommended** for most sites. Browsers such as Chrome and Safari upgrade navigations to HTTPS by default. Also, removal from the list is slow and painful.

**Pinning** answered a different problem: any trusted CA can sign for your domain. A **pin** is a list of public keys (as hashes) that may appear in your certificate chain. The browser rejects a chain without a pinned key, even if a trusted CA signed the chain. Chrome shipped static pins for Google's domains, and exactly those pins exposed DigiNotar in 2011.

**HPKP** (HTTP Public Key Pinning, [RFC 7469](https://www.rfc-editor.org/rfc/rfc7469), 2015) let any site set pins with a header. HPKP failed in practice, for two reasons:

- A site that lost its keys or changed CA locked out its own users for the whole max-age. The result was a self-inflicted denial of service.
- An attacker who briefly controlled a site could set a **hostile pin** to the attacker's own key.

Chrome [deprecated HPKP in Chrome 67](https://developer.chrome.com/blog/chrome-67-deps-rems) (2018). Chrome cited "very low adoption" and the "risks of denial of service and hostile pinning". Chrome pointed to the Expect-CT header (Certificate Transparency enforcement) instead. Expect-CT itself became obsolete once Chrome required CT for every public certificate.

> **warn:** Mobile apps still pin. If you pin, follow these rules:
> 
> - Pin to more than one key (RFC 7469 itself required a backup pin).
> - Prefer to pin a CA or intermediate key that you control, not a leaf.
> - Have a way to ship new pins before old keys retire.
> - Remember that pinning cannot help against bugs like goto fail. In such bugs the chain is genuine, but the code never checks the handshake signature.

> **tip:** Defender view. **Prevent**: redirect HTTP to HTTPS. Send HSTS with includeSubDomains once every subdomain works over HTTPS. Against mis-issuance, use CT monitoring, not pins.
> 
> **Detect**: look for login forms or cookies served over HTTP, and for Set-Cookie without the Secure flag.
> 
> **Respond**: if a bad HSTS or pin policy locks users out, you cannot undo the policy from the server before max-age expires. So keep max-age short while you experiment.

**Quiz:** A site sends HSTS with a max-age of one year. A user visited last week. Now the user is on a malicious Wi-Fi and types `site.example`. What happens?
A. The first request goes out over HTTP and can be stripped
B. The browser upgrades to HTTPS internally before sending anything, so there is no plain request to strip
C. The browser asks the user whether to use HTTPS
D. HSTS does not apply to typed URLs

*Answer:* B. The browser upgrades to HTTPS internally before sending anything, so there is no plain request to strip. The stored policy makes the browser rewrite the scheme itself. The remaining gap is a user who has never visited, or whose policy expired. Preloading closes that gap.

**Quiz:** Why did Chrome remove HPKP?
A. Low adoption plus real risks: sites could lock out their own users, and attackers could set hostile pins. CT gave mis-issuance detection without those risks
B. Because it slowed down handshakes
C. Because CAs refused to support it
D. Because it only worked over HTTP/1.1

*Answer:* A. Low adoption plus real risks: sites could lock out their own users, and attackers could set hostile pins. CT gave mis-issuance detection without those risks. Pinning's strength was also its danger: the hard rejection of unexpected keys. A mistake or a malicious pin could make a site unreachable for months.

## Lesson 15: Mutual TLS and running your own internal CA

So far only the server proved its identity. In **mutual TLS** (mTLS) the client proves its identity too. In TLS 1.3 the server adds a **CertificateRequest** message after EncryptedExtensions. The client then sends its own Certificate and CertificateVerify before its Finished. The client signs CertificateVerify with the context string `TLS 1.3, client CertificateVerify`. Both sides then hold a verified certificate of the other side.

Browsers rarely use client certificates, but machines do:

- service-to-service calls inside a company or a cloud cluster
- devices that talk to their backend
- partner APIs

Those certificates should not come from a public CA. Public certificates appear in CT logs for the world to read. They must follow public validation rules, and they cannot name internal hosts. Instead, you run a **private PKI**: your own root and your own intermediates, trusted only by your own machines. You become the CA, with a CA's duties.

These are the duties of a private CA:

- **Protect the root**: keep it offline (or in an HSM) and use it only to sign intermediates.
- **Constrain it**: a **name constraints** extension (RFC 5280) limits which names the CA may ever issue for. So a stolen internal CA cannot impersonate your bank.
- **Short lifetimes and automation**: issue certificates valid for days, renewed automatically (ACME also works for internal CAs). Then revocation matters less.
- **Distribute trust carefully**: every machine that trusts your root trusts everything the root signs. TLS-intercepting corporate proxies require a root on employee laptops. That root lets the proxy read all their HTTPS traffic. Guard such a CA as your most valuable secret.

**Animation: An internal PKI for service-to-service mTLS**
1. An offline root signs one issuing CA. The root's certificate is installed only on company machines; it is never in public trust stores.
2. The issuing CA (online, ideally HSM-backed) hands each service a short-lived certificate naming it, for example billing.internal.example, usable for both server and client authentication.
3. Services call each other over mTLS. Each verifies the other's chain back to the internal root and checks the name: billing accepts calls from orders because orders proved who it is.
4. An attacker on the network without a certificate from this CA cannot connect at all: the server's CertificateRequest demands one, and the handshake fails.
5. If the issuing CA is stolen, name constraints stop it signing for anything outside .internal.example; short lifetimes mean its existing certificates soon expire.

```
# 1. internal root CA: may only issue for *.internal.example
#    (10 years of P-256 runs past 2035, when NIST IR 8547 disallows ECC:
#    plan a post-quantum successor root before then)
openssl req -x509 -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout ca.key -out ca.pem -days 3650 -subj "/CN=Example Internal Root" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -addext "nameConstraints=critical,permitted;DNS:.internal.example"

# 2. a 7-day certificate for one service, usable as server and client
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout svc.key -out svc.csr -subj "/CN=billing"
openssl x509 -req -in svc.csr -CA ca.pem -CAkey ca.key -days 7 -out svc.pem \
  -extfile <(printf "subjectAltName=DNS:billing.internal.example
extendedKeyUsage=serverAuth,clientAuth
keyUsage=critical,digitalSignature
authorityKeyIdentifier=keyid
subjectKeyIdentifier=hash")

openssl verify -CAfile ca.pem svc.pem      # svc.pem: OK
# A cert from this CA for www.bank.example fails:
#   error 47 at 0 depth lookup: permitted subtree violation
```
*Runnable (bash, OpenSSL 3 or later). A toy internal CA with name constraints, and one service certificate. The authority and subject key identifiers matter. Without them, Python 3.13+ rejects the chain with "Missing Authority Key Identifier", because its default context enables strict X.509 checks.*

```
import socket, ssl, threading

# Server: present our cert AND demand one from the client
srv = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
srv.load_cert_chain("svc.pem", "svc.key")
srv.load_verify_locations("ca.pem")      # trust only the internal CA
srv.verify_mode = ssl.CERT_REQUIRED      # no client cert, no connection

listener = socket.create_server(("127.0.0.1", 8443))
def serve():
    conn, _ = listener.accept()
    with srv.wrap_socket(conn, server_side=True) as tls:
        peer = tls.getpeercert()
        print("server sees client:", dict(x[0] for x in peer["subject"]))
        tls.sendall(b"hello, billing")
threading.Thread(target=serve).start()

# Client: verify the server against the internal CA, send our cert
cli = ssl.create_default_context(cafile="ca.pem")
cli.load_cert_chain("svc.pem", "svc.key")
with socket.create_connection(("127.0.0.1", 8443)) as raw:
    with cli.wrap_socket(raw, server_hostname="billing.internal.example") as tls:
        print("client got:", tls.recv(100), tls.version())

# server sees client: {'commonName': 'billing'}
# client got: b'hello, billing' TLSv1.3
```
*Runnable after the script above. Server and client use the same toy certificate to keep the example short; real services each get their own. Remove load_cert_chain from the client, and the server's handshake fails with a certificate-required alert.*

> **key:** mTLS answers "which service is calling?". It does not answer "is this service allowed to do this?". Authorization is still your application's job, based on the verified identity. For example, orders may charge, but not refund.

**Quiz:** Why should a company's internal root CA include a name constraints extension?
A. So that if the CA or one of its subordinates is misused, it cannot issue certificates trusted for names outside the company's domains, such as public banking sites
B. To make certificates smaller
C. Because public CAs require it
D. To enable mTLS

*Answer:* A. So that if the CA or one of its subordinates is misused, it cannot issue certificates trusted for names outside the company's domains, such as public banking sites. Every machine that installs the root trusts what the root signs. Name constraints cap that trust to the names you actually own, which limits the damage of a compromise. OpenSSL rejected the out-of-scope certificate with a permitted subtree violation.

**Quiz:** In TLS 1.3 mTLS, which message tells the client it must present a certificate?
A. ClientHello
B. NewSessionTicket
C. Finished
D. CertificateRequest from the server

*Answer:* D. CertificateRequest from the server. The server sends CertificateRequest after EncryptedExtensions. The client answers with Certificate and CertificateVerify before its Finished.

## Lesson 16: Heartbleed: trusting a length field in OpenSSL

A TLS specification can be perfect, and the code that implements it can still break it. The most famous example is **Heartbleed** (CVE-2014-0160). The bug was in OpenSSL, the library that then terminated TLS for a large share of the web.

The bug lived in the **heartbeat extension** ([RFC 6520](https://www.rfc-editor.org/rfc/rfc6520)), a keep-alive feature. One side sends a HeartbeatRequest with a payload and its length. The other side echoes the payload back. The name combines heartbeat with "bleed": a heartbeat that bleeds memory.

OpenSSL believed the length that the peer *claimed*, not the number of bytes that it actually received. OpenSSL copied that many bytes from memory into the reply. The claimed length is a 16-bit field, so one heartbeat can return up to 64 KB. The attacker can repeat the heartbeat as often as they like.

The bug is a **buffer over-read** (CWE-125, out-of-bounds read). CWE is MITRE's Common Weakness Enumeration, a catalogue of bug classes.

**Animation: Heartbleed in miniature (toy sizes, padding omitted)**
1. The attacker's heartbeat record arrives: type 01 (request), a length field claiming 16 bytes (0x0010), but only 4 bytes of payload: "bird". Beyond it in memory sit other data, here a session ID and key material.
2. Vulnerable code: memcpy(bp, pl, payload) copies 16 bytes starting at the payload. The first 4 are the real payload; the next 12 are whatever the heap held next.
3. The response is usually encrypted, so monitors see only its size, but the attacker reads it: "bird" plus a session ID and fragments of other secrets. Every repeat returns a different slice.
4. Fixed code: before copying, check 1 + 2 + payload + 16 (header, claimed payload, minimum padding) against the record length actually received. 16 bytes claimed but 4 present: discard silently, reply with nothing.

```
/* OpenSSL 1.0.1f, ssl/t1_lib.c, tls1_process_heartbeat() */
/* p points at the received heartbeat record */
hbtype = *p++;
n2s(p, payload);      /* read the 16-bit length the PEER claims */
pl = p;               /* start of the peer's payload */
...
buffer = OPENSSL_malloc(1 + 2 + payload + padding);
bp = buffer;
*bp++ = TLS1_HB_RESPONSE;
s2n(payload, bp);
memcpy(bp, pl, payload);   /* copies 'payload' bytes, however few arrived */
```
*Vulnerable code (C), trimmed from OpenSSL 1.0.1f. The fix inserted two bounds checks between these lines. The value payload comes straight from the attacker. Nothing compares it with the record length.*

```
/* OpenSSL 1.0.1g: the fix (commit 96db902) */
/* Read type and payload length first */
if (1 + 2 + 16 > s->s3->rrec.length)
    return 0;          /* silently discard */
hbtype = *p++;
n2s(p, payload);
if (1 + 2 + payload + 16 > s->s3->rrec.length)
    return 0;          /* silently discard per RFC 6520 sec. 4 */
pl = p;
/* now memcpy(bp, pl, payload) stays inside the received record */
```
*Fixed code (C), from the OpenSSL commit. Adam Langley and Bodo Möller prepared the fix. Two bounds checks against `s->s3->rrec.length`, the number of bytes really received, make the later memcpy safe. The same fix went into the DTLS (Datagram TLS, TLS over UDP) code path.*

**Timeline and impact.** The bug entered OpenSSL in December 2011. It shipped in 1.0.1 on 14 March 2012. OpenSSL fixed it in 1.0.1g on 7 April 2014 ([OpenSSL advisory](https://www.openssl.org/news/secadv/20140407.txt)).

Two teams found the bug independently. One was Neel Mehta of Google Security. The other was a group of engineers at Codenomicon, a Finnish security testing company. Codenomicon's site [heartbleed.com](https://heartbleed.com/) remains a clear explainer.

Leaked memory could contain passwords, session cookies and, worst, the server's **private key**. At first, Cloudflare doubted that an attacker could reach keys. So Cloudflare set up a challenge server that was vulnerable on purpose. Fedor Indutny, a software engineer, and Ilkka Mattila of NCSC-FI (the National Cyber Security Centre of Finland) [extracted its private key](https://blog.cloudflare.com/answering-the-critical-question-can-you-get-private-ssl-keys-using-heartbleed/) within about nine hours.

That result turned Heartbleed into a revocation and re-keying event for much of the web. It is the scenario that lesson 5 warned about: recorded traffic to servers that used RSA key exchange became decryptable.

> **tip:** Defender view.
> 
> - **Prevent**: patch TLS libraries fast and track them in your inventory; appliances embed them too. Compile out unused features (`-DOPENSSL_NO_HEARTBEATS`). Fuzz parsers with malformed input, as Codenomicon's tools did.
> - **Detect**: IDS rules can compare heartbeat request and response sizes. The signature: a small request gets a huge response.
> - **Respond**: patch, then make new keys. Revoke and reissue certificates; invalidate sessions. Then have users change passwords.

**Quiz:** What single missing check caused Heartbleed?
A. A check that the peer's certificate was valid
B. A check that the payload length claimed in the heartbeat message was no larger than the data actually received
C. A check on the heartbeat message type
D. A check that encryption was enabled

*Answer:* B. A check that the payload length claimed in the heartbeat message was no larger than the data actually received. The code trusted a length that the attacker supplied, and it copied that many bytes. Check every length field from the network against the real buffer size before you use it.

**Quiz:** After operators patched OpenSSL, why did they also have to replace the private keys of their certificates?
A. The patch changed the key format
B. Certificates expired at the same time
C. The key may already have leaked in heartbeat responses, and a patch does not undo a leak. The only safe assumption was a new key and a revoked old certificate
D. Browsers required new keys for TLS 1.2

*Answer:* C. The key may already have leaked in heartbeat responses, and a patch does not undo a leak. The only safe assumption was a new key and a revoked old certificate. Exploitation left no trace in normal logs. So operators could not prove that nobody had read their key. They had to rekey, not only reissue the certificate.

## Lesson 17: goto fail: one duplicated line that skipped the signature check

In February 2014, Apple shipped iOS 7.0.6 with a terse note. The note said that SecureTransport, Apple's TLS library, "failed to validate the authenticity of the connection" (CVE-2014-1266). The next day, Adam Langley of Google published the cause ([Apple's SSL/TLS bug](https://www.imperialviolet.org/2014/02/22/applebug.html)): two identical lines in a row.

The buggy function checks the signature in an SSL 3.0 to TLS 1.1 **ServerKeyExchange** message. (TLS 1.2 used a different function.) The server makes this signature with its certificate key. The signature covers the client random, the server random and the server's ephemeral DH parameters (lesson 5). The signature is the link between the certificate and the key exchange. It is the TLS 1.2-era equivalent of CertificateVerify.

**Animation: Tracing SSLVerifySignedServerKeyExchange with a forged signature**
1. An attacker in the middle sends a genuine certificate chain for the real site (copied from it) but signs the key exchange with a key of its own. The function starts hashing.
2. The hash update succeeds, so err is 0 and the first goto fail on line 10 is skipped, as intended.
3. Line 11 is not inside any if: C's if without braces controls only the next statement, whatever the indentation says. This goto always runs.
4. Execution jumps straight to fail:, skipping the final hash and sslRawVerify. The forged signature is never examined.
5. The function returns err, which is still 0: success. The client accepts the attacker's key exchange and talks to the man in the middle, padlock and all.

```
/* Security-55471   (iOS 7.0.4 / OS X 10.9.1 era): VULNERABLE */
if ((err = SSLHashSHA1.update(&hashCtx, &signedParams)) != 0)
    goto fail;
    goto fail;                         /* always runs, err == 0 */
if ((err = SSLHashSHA1.final(&hashCtx, &hashOut)) != 0)
    goto fail;

/* Security-55471.14 (the patched release): FIXED */
if ((err = SSLHashSHA1.update(&hashCtx, &signedParams)) != 0)
    goto fail;
if ((err = SSLHashSHA1.final(&hashCtx, &hashOut)) != 0)
    goto fail;
err = sslRawVerify(ctx, ctx->peerPubKey, dataToSign, dataToSignLen,
                   signature, signatureLen);   /* now actually reached */

/* Braces make each if's scope explicit (Langley noted a stray line can still slip in) */
if ((err = SSLHashSHA1.update(&hashCtx, &signedParams)) != 0) {
    goto fail;
}
/* and compile with -Wunreachable-code, which flags code after an unconditional goto */
```
*Vulnerable and fixed versions from Apple's published Security source (tags Security-55471 and Security-55471.14). The patch only deletes the duplicated line. So execution reaches sslRawVerify, and the function returns its error.*

Why the fix works: with one `goto fail`, control jumps only when a hash step actually fails. Otherwise control falls through to `sslRawVerify`. A forged signature then produces a non-zero `err`. The caller treats that non-zero `err` as a failed handshake.

Langley noted the reach of the bug. It affected iOS before 7.0.6, OS X before 10.9.2, and anything built on SecureTransport. Chrome and Firefox used their own TLS library instead, NSS (Mozilla's Network Security Services). Langley also noted that an attacker could choose the cipher suite and version needed to reach this function. Pinning would not have helped, because the certificate chain was genuine.

Langley also discussed the cures:

- the `-Wunreachable-code` warning in Clang (the C compiler of the LLVM project), which is not part of `-Wall`
- review of every change
- tests that feed deliberately invalid handshakes

Langley found mandatory braces less convincing, because indentation can mislead with braces too. Langley put up a test server on port 1266 (the CVE number). The server sent valid certificates but signed with the wrong key.

**A sibling from the crypto course: CurveBall** (CVE-2020-0601). Windows CryptoAPI matched a certificate's root by public key. It did not check the curve parameters. So an attacker could pick a generator for which they knew a private key, and "own" a trusted root.

The lesson is the same as goto fail: verify every input to a signature check. A check that silently does not run is worse than no check, because everyone believes that it ran.

> **tip:** Defender view.
> 
> - **Prevent**: enable compiler warnings for unreachable code and require braces. Add negative tests to the CI of the TLS stack: a handshake signed with the wrong key must fail. One example is a suite of known-bad handshakes.
> - **Detect**: this bug is invisible on the wire; the handshake looks normal. Test clients against servers that misbehave on purpose.
> - **Respond**: patch every platform, including slow updaters. Macs stayed unpatched for days after Apple fixed iOS.

**Quiz:** Why did certificate pinning not protect against goto fail?
A. Pins were stored in the wrong format
B. Pinning only works on Android
C. goto fail disabled pinning
D. The attacker showed the site's genuine certificate chain, which matched any pin. The broken part was the check that the certificate's key signed the handshake

*Answer:* D. The attacker showed the site's genuine certificate chain, which matched any pin. The broken part was the check that the certificate's key signed the handshake. Pinning checks which keys appear in the chain. goto fail let the attacker show the real chain without any proof that they held its key.

**Quiz:** Which change, applied alone, would have prevented this bug from shipping?
A. A test that connects to a server signing its key exchange with the wrong key and expects the handshake to fail
B. Switching from SHA-1 to SHA-256
C. Using longer RSA keys
D. Enabling OCSP

*Answer:* A. A test that connects to a server signing its key exchange with the wrong key and expects the handshake to fail. The code passed every test with valid servers, because valid signatures and skipped checks look the same. Only a negative test (a test where the code must reject bad input) exposes a check that never runs.

## Lesson 18: Post-quantum key exchange: ML-KEM hybrids in TLS

Every key exchange in this course (finite-field DH, X25519, P-256) rests on math problems, and so does RSA. A large enough quantum computer could solve those problems efficiently. Nobody has such a machine yet. The Chrome team [wrote in 2023](https://blog.chromium.org/2023/08/protecting-chrome-traffic-with-hybrid.html) that it might arrive in "5, 10, possibly even 50 years". So why change TLS now?

The reason is **harvest now, decrypt later**. An adversary records encrypted traffic today. They decrypt it once the capability exists. The symmetric ciphers that protect the data are considered safe against quantum attacks. The way TLS agrees on their keys is not safe. Data that must stay secret for a decade is already exposed if its key exchange can be broken in a decade.

Authentication is less urgent in this sense. A forged signature is useful only during a live handshake. So an attacker must break the signature at the time of the connection, not years later.

The replacement for the key exchange is a **KEM** (key encapsulation mechanism). In DH, both sides contribute a public value. A KEM works differently:

1. One side publishes an *encapsulation key*.
2. The other side runs *Encaps* on that key. Encaps produces a shared secret plus a *ciphertext*.
3. The first side runs *Decaps* on the ciphertext and recovers the same secret.

NIST (the US National Institute of Standards and Technology) standardised **ML-KEM** (Module-Lattice-Based Key-Encapsulation Mechanism) in FIPS 203 in August 2024. Its security rests on the Module Learning With Errors problem. That problem is believed hard even for quantum computers.

ML-KEM is the standardised form of the earlier Kyber design, which Chrome had already tested. ML-KEM has three parameter sets in increasing strength: ML-KEM-512, -768 and -1024.

Signatures have to move too, and they have a deadline. [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) (final, October 2026) deprecates RSA, finite-field DH and ECC after 2030. It disallows them after 2035. So certificate chains need post-quantum signatures such as ML-DSA (FIPS 204).

**Animation: Hybrid key exchange X25519MLKEM768 in the TLS 1.3 handshake**
1. ClientHello's key_share for group X25519MLKEM768 (code point 0x11EC) is an ML-KEM-768 encapsulation key (1184 bytes) followed by an X25519 public key (32 bytes): 1216 bytes.
2. The server runs ML-KEM Encaps on the client's key, getting a 32-byte secret and a 1088-byte ciphertext, and does a normal X25519 with its own fresh key.
3. ServerHello's key_share: the ML-KEM ciphertext plus the server's X25519 public key, 1120 bytes in total.
4. The client runs Decaps and X25519. Both sides now hold the ML-KEM secret and the X25519 secret; concatenated (64 bytes) they are the input to HKDF-Extract that produces the Handshake Secret.
5. Everything after that is the unchanged TLS 1.3 handshake: EncryptedExtensions, Certificate, a classical CertificateVerify signature, Finished.

Why use a **hybrid** and not ML-KEM alone? Post-quantum algorithms are young. The Chrome team noted that in 2022 and 2023, several leading candidate algorithms were broken on ordinary hardware.

A hybrid combines a traditional exchange and a post-quantum exchange. The result stays secure as long as **either** exchange holds ([RFC 9954](https://www.rfc-editor.org/rfc/rfc9954), July 2026). [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024) (August 2026) defines the groups X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024.

Chrome moved from the draft Kyber hybrid to ML-KEM in Chrome 131 ([announcement](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html)). The openssl and Python outputs earlier in this course show example.com negotiating X25519MLKEM768 today.

The cost is size: the ClientHello grows by over a kilobyte. The Chrome team [reported in 2023](https://blog.chromium.org/2023/08/protecting-chrome-traffic-with-hybrid.html) on its earlier post-quantum experiments. Those experiments had found some middleboxes that broke on larger ClientHellos because of hard-coded size limits.

**Animation: Key share sizes on the wire (bytes)**
1. Classical X25519: each side sends a 32-byte public key.
2. Hybrid X25519MLKEM768 (RFC 10024): 1216 bytes from the client and 1120 from the server, about 35 to 38 times larger. Still small next to a typical certificate chain, but enough to trip fragile middleboxes.

```
echo | openssl s_client -connect example.com:443 -servername example.com \
       -groups X25519MLKEM768 -brief 2>&1 | grep -E "Protocol|group"
Protocol version: TLSv1.3
Negotiated TLS1.3 group: X25519MLKEM768

# Python 3.15+: see which group your connection used
#   tls.group()  ->  'X25519MLKEM768'
# and restrict the groups a context will offer
#   ctx.set_groups("X25519MLKEM768:X25519")
```
*Real output from OpenSSL 4.1. The -groups option restricts what the client offers. If the server did not support the hybrid, this handshake would fail. It would not silently fall back.*

> **tip:** Defender view.
> 
> - **Prevent**: enable hybrid groups on servers and load balancers. OpenSSL and Google's BoringSSL both implement X25519MLKEM768. Also inventory the places where long-lived secrets cross TLS.
> - **Detect**: log the negotiated group for each connection, as you log version and cipher. The log measures how much traffic has this protection.
> - **Respond**: if middleboxes reject large ClientHellos, fix or replace them. Do not disable the post-quantum group across the whole fleet.

**Practice legally.** You can explore everything in this course on systems you own or on services built for testing:

- [badssl.com](https://badssl.com/): public endpoints with expired, self-signed, wrong-host and other broken certificates. Point your own client code at them and confirm that each one fails.
- [Let's Encrypt staging](https://letsencrypt.org/docs/staging-environment/): run an ACME client against the staging CA for a domain you own. Staging has generous rate limits, and no browser trusts its certificates.
- [crt.sh](https://crt.sh/): check the CT history of your own domains and set up monitoring.
- [CryptoHack](https://cryptohack.org/): free cryptography challenges, including a Crypto on the Web category.
- [testssl.sh](https://testssl.sh/) and the [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/): scan your own servers and generate a modern configuration.

Only scan or test servers that you own or have written permission to test.

**Quiz:** Why does TLS use a hybrid (X25519 plus ML-KEM) instead of ML-KEM alone?
A. ML-KEM cannot produce a 32-byte secret
B. Because X25519 is quantum-safe
C. So the connection stays secure if either algorithm holds: ML-KEM against quantum attackers, and X25519 against a future classical break of the young ML-KEM
D. To make the ClientHello smaller

*Answer:* C. So the connection stays secure if either algorithm holds: ML-KEM against quantum attackers, and X25519 against a future classical break of the young ML-KEM. A hybrid protects against both risks. The combined secret feeds the key schedule. So an attacker must break both components to recover the keys.

**Quiz:** A government agency records your TLS 1.3 traffic today. Plain X25519 protects the traffic. Which threat does the recording create?
A. None, because TLS 1.3 has forward secrecy
B. A future quantum computer could solve X25519's discrete logarithm from the recorded key shares and decrypt the traffic (harvest now, decrypt later)
C. Only that your certificate could be forged today
D. Only metadata exposure

*Answer:* B. A future quantum computer could solve X25519's discrete logarithm from the recorded key shares and decrypt the traffic (harvest now, decrypt later). Forward secrecy protects against later theft of long-term keys. It does not protect against a break of the ephemeral exchange itself. A quantum attacker breaks the recorded key shares directly. The hybrid prevents exactly that attack.

## Sources

- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3 (2026, obsoletes RFC 8446)](https://www.rfc-editor.org/rfc/rfc9846)
- [RFC 8448: Example Handshake Traces for TLS 1.3](https://www.rfc-editor.org/rfc/rfc8448)
- [RFC 8470: Using Early Data in HTTP](https://www.rfc-editor.org/rfc/rfc8470)
- [RFC 5280: Internet X.509 PKI Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280)
- [RFC 9525: Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525)
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962)
- [RFC 8555: Automatic Certificate Management Environment (ACME)](https://www.rfc-editor.org/rfc/rfc8555)
- [RFC 7507: TLS Fallback Signaling Cipher Suite Value (SCSV)](https://www.rfc-editor.org/rfc/rfc7507)
- [RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024)
- [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final)
- [CA/Browser Forum: TLS Baseline Requirements](https://cabforum.org/working-groups/server/baseline-requirements/requirements/)
- [Chrome Certificate Transparency Policy](https://googlechrome.github.io/CertificateTransparency/ct_policy.html)
- [Let's Encrypt: How It Works](https://letsencrypt.org/how-it-works/)
- [Let's Encrypt: DST Root CA X3 Expiration (September 2021)](https://letsencrypt.org/docs/dst-root-ca-x3-expiration-september-2021/)
- [Let's Encrypt: Ending OCSP Support in 2025](https://letsencrypt.org/2024/12/05/ending-ocsp/)
- [Let's Encrypt: Six Day and IP Address Certificate Options](https://letsencrypt.org/2025/01/16/6-day-and-ip-certs/)
- [Adam Langley: No, don't enable revocation checking](https://www.imperialviolet.org/2014/04/19/revchecking.html)
- [Adam Langley: Apple's SSL/TLS bug (goto fail)](https://www.imperialviolet.org/2014/02/22/applebug.html)
- [OpenSSL: Heartbleed fix commit (CVE-2014-0160)](https://github.com/openssl/openssl/commit/96db9023b881d7cd9f379b0c154650d6c108e9a3)
- [Codenomicon: The Heartbleed Bug](https://heartbleed.com/)
- [EFF: A Post Mortem on the Iranian DigiNotar Attack](https://www.eff.org/deeplinks/2011/09/post-mortem-iranian-diginotar-attack)
- [Google: Chrome's Plan to Distrust Symantec Certificates](https://security.googleblog.com/2017/09/chromes-plan-to-distrust-symantec.html)
- [Moller, Duong, Kotowicz: This POODLE Bites (Google)](https://www.openssl.org/~bodo/ssl-poodle.pdf)
- [Python docs: ssl, TLS/SSL wrapper for socket objects](https://docs.python.org/3/library/ssl.html)
