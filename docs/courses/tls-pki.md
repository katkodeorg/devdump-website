# TLS and PKI in practice

How the padlock really works: the TLS 1.3 handshake and key schedule, certificates and chains, CAs, ACME, CT and revocation, and the bugs and CA failures that broke them.

Security · Core · 18 lessons · about 200 minutes · https://devdump.katkode.com/courses/tls-pki

Why it matters: How the padlock works: the handshake, certificate chains, CAs and the bugs that broke them.

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md), [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md)

## What you will learn

- Trace a TLS 1.3 handshake message by message and say what each message proves
- Explain the key schedule, 0-RTT replay risk and why RSA key exchange lost forward secrecy
- Read an X.509 certificate and validate a chain step by step, including hostname matching
- Explain how CAs validate domains with ACME and how CT, revocation and short lifetimes limit mis-issuance
- Trace Heartbleed, goto fail, POODLE and DigiNotar to the check that was missing and the fix
- Spot code that disables verification and replace it with a correct private CA or mTLS setup
- Explain downgrade defences and why TLS now uses hybrid ML-KEM key exchange

## Lesson 1: What TLS promises, and what it does not

You type `https://bank.example` on café Wi-Fi. Between your laptop and the bank sit the café router, an internet provider and a dozen other machines, any of which could read or change your packets. TLS is the reason that mostly does not matter. This course opens it up: the handshake, the keys, the certificates and the organisations behind them, and the bugs that broke each part.

**TLS** stands for Transport Layer Security: it secures a transport connection (a byte stream such as a TCP connection) for whatever protocol rides on top, HTTP being the most common. Its predecessor was **SSL** (Secure Sockets Layer, designed at Netscape; SSL 3.0 is recorded in [RFC 6101](https://www.rfc-editor.org/rfc/rfc6101)); SSL 3.0 was deprecated in 2015 by [RFC 7568](https://www.rfc-editor.org/rfc/rfc7568), but people still say "SSL certificate".

The current version is TLS 1.3. It was first specified in RFC 8446 (2018); in July 2026 the IETF (Internet Engineering Task Force, the body that writes internet standards) replaced that document with **RFC 9846**, a minor update that keeps the version number, forbids negotiating TLS 1.0 and 1.1, and renames the "master secret" to the "main secret". This course follows RFC 9846.

The specification promises three things between a client and a server:

- **Authentication**: the server always proves who it is; the client can optionally prove who it is too.
- **Confidentiality**: data on the wire is visible only to the two endpoints.
- **Integrity**: data cannot be modified by an attacker without detection.

The attacker it is designed against is an **active network attacker**: someone who can read, drop, change, replay and inject any packet, as opposed to a **passive** one who only listens.

**Animation: Where TLS protects you, and where it cannot**
1. Without TLS, anyone on the path (a rogue Wi-Fi access point, a compromised router, an internet provider) can read and rewrite everything between you and the server.
2. With TLS the path carries only ciphertext with integrity tags. The attacker can still drop or delay packets, but any change is detected and the content stays secret.
3. To read the traffic the attacker would have to pose as the server. That needs a certificate for bank.example from an authority your device trusts, plus the matching private key.
4. Outside TLS's reach: malware on your laptop reads data before encryption, a breached server leaks its database, and a look-alike domain can get its own perfectly valid certificate.
5. The weakest link is often the trust in the middle: if a certificate authority signs a certificate for the wrong party, authentication breaks for everyone who trusts it. Lessons 10 to 13 are about that.

What TLS does **not** do, each of which comes back later in the course:

- It does not hide **metadata**: addresses, timing, sizes and usually the server name (the networking course showed SNI, server name indication, travels in clear unless Encrypted Client Hello, [RFC 9849](https://www.rfc-editor.org/rfc/rfc9849), is used).
- It does not make the server **honest** or protect data once decrypted at either end.
- It does not check that the name is the one you **meant**. TLS proves "this is bank-example.com"; it cannot know you wanted bank.example.
- It is only as good as the **implementation** (Heartbleed, goto fail) and the **configuration** (a client with verification turned off authenticates nobody).
- Its authentication rests on a **PKI** (public key infrastructure: the certificate authorities, certificates, trust stores and rules that bind public keys to names). The "infrastructure" is organisational as much as technical.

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
*Runnable (needs network; output from one run in November 2026). Version, cipher suite, key-exchange group and the names the certificate covers: each line is a lesson in this course.*

> **key:** TLS gives you an encrypted, tamper-evident channel to **whoever holds the private key for a certificate naming that host**. Everything else (is that the right host, is the CA trustworthy, is the code bug-free) is a separate question.

> **warn:** The padlock icon means "this connection is encrypted to the named site", not "this site is safe". Phishing sites get valid certificates for their own domains in seconds.

**Quiz:** A user connects over HTTPS to a phishing site, `paypa1-login.example`, which has a valid certificate for that exact name. Which TLS promise failed?
A. None: TLS authenticated paypa1-login.example correctly; deciding it is the wrong site is outside TLS
B. Authentication, because the certificate is fake
C. Confidentiality, because the attacker can read the traffic
D. Integrity, because the page content was changed

*Answer:* A. None: TLS authenticated paypa1-login.example correctly; deciding it is the wrong site is outside TLS. TLS binds the connection to the name the client asked for. The certificate is genuine for that name. Look-alike domains are a human and policy problem (and a reason CT monitoring exists), not a protocol failure.

**Quiz:** Which attacker does TLS assume?
A. Only a passive eavesdropper who records traffic
B. An attacker with malware on the client machine
C. An attacker who controls the server
D. An active network attacker who can read, drop, modify, replay and inject packets

*Answer:* D. An active network attacker who can read, drop, modify, replay and inject packets. TLS is designed for a fully active attacker on the network path. Malware on an endpoint or a compromised server is outside its threat model, because those see the data before encryption or after decryption.

## Lesson 2: The TLS 1.3 handshake, message by message

Before any application data can flow, client and server must agree on a protocol version and algorithms, create fresh shared keys, and the client must check the server's identity. That negotiation is the **handshake**. TLS 1.3 does it in one **round trip** (1-RTT: one message from the client and one reply from the server, before the client can send its request).

The crypto course showed the outline. Here is each message with its important contents, using the names from RFC 9846. In the figure, messages in braces `{ }` are encrypted with handshake keys and `[ ]` with application keys.

**(EC)DHE** means ephemeral Diffie-Hellman (DHE) or its elliptic-curve form (ECDHE, for example X25519 or P-256): each connection makes a fresh DH key pair and throws it away afterwards (lesson 5 shows why that matters).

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

- `legacy_version` is frozen at the TLS 1.2 value (0x0303); the real offer is in the `supported_versions` extension, because many servers rejected ClientHellos with a version number higher than they knew ("version intolerance") and some middleboxes (network devices that inspect traffic) failed on new values.
- A TLS 1.3 **cipher suite** names only the AEAD and the hash, for example `TLS_AES_128_GCM_SHA256` or `TLS_CHACHA20_POLY1305_SHA256`. Key exchange and signature are negotiated separately (`supported_groups`, `signature_algorithms`).
- **SNI** (Server Name Indication) tells a server hosting many sites which certificate to send. **ALPN** (Application-Layer Protocol Negotiation) agrees on HTTP/2 or HTTP/1.1 inside the handshake.

**CertificateVerify** signs 64 spaces, then the context string `TLS 1.3, server CertificateVerify`, a zero byte, and the transcript hash. The context string stops a signature made for one purpose from being replayed in another.

**Predict:** The client guessed X25519 for its key share, but this server only accepts P-256. What happens?

*Answer:* The server replies with a **HelloRetryRequest** (a special ServerHello) naming the group it wants. The client sends a second ClientHello with a P-256 key share, and the handshake continues. It costs one extra round trip, which is why clients send shares for the groups servers most often pick. The first ClientHello is still included in the transcript, so an attacker cannot quietly force a retry to a weaker group without the Finished check failing.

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
*Real output (OpenSSL 4.1, November 2026). openssl s_client is OpenSSL's test client. Cipher suite, the CertificateVerify signature type (ECDSA on P-256 with SHA-256) and the key-exchange group map onto the messages above. The group, X25519MLKEM768, combines X25519 with a post-quantum key exchange; it is now the default in major browsers, and lesson 18 explains it.*

> **key:** Two messages carry the security: the **key shares** create a secret no eavesdropper can compute, and **CertificateVerify** ties that secret to the certificate's key. Without the signature, a man in the middle could run one DH exchange with each side.

**Quiz:** Which handshake messages in TLS 1.3 can a passive observer read in plaintext?
A. ClientHello, ServerHello and Certificate
B. Only ClientHello and ServerHello
C. None; everything is encrypted from the first byte
D. All of them; only application data is encrypted

*Answer:* B. Only ClientHello and ServerHello. RFC 9846 encrypts every handshake message after ServerHello. The two Hello messages must be in clear because the keys do not exist until both key shares have been exchanged.

**Quiz:** Why does CertificateVerify sign a hash of the whole transcript rather than just the server's key share?
A. Hashing makes the signature shorter
B. Certificates cannot sign raw key shares
C. The transcript includes the client's offers and both key shares, so any tampering with the negotiation makes the signature fail
D. It lets the server skip the Finished message

*Answer:* C. The transcript includes the client's offers and both key shares, so any tampering with the negotiation makes the signature fail. Signing everything the client sent and received binds the server's identity to this exact negotiation. An attacker who removed strong options from the ClientHello would change the transcript, and the signature would not verify.

## Lesson 3: The key schedule: one shared secret, many keys

After the key shares, both sides hold one shared secret. But TLS needs many keys: one per direction (so a message can never be reflected back to its sender), separate ones for the handshake and for application data, a key for each Finished MAC, and secrets for resumption and for exporting keys to other protocols. Deriving them all from one secret, each for exactly one job, is called **key separation**.

The machinery is **HKDF** (HMAC-based Extract-and-Expand Key Derivation Function, RFC 5869), from the crypto course. *Extract* concentrates a secret's randomness into a fixed-size key using a salt; *Expand* stretches a key into as many labelled outputs as needed. TLS 1.3 wraps Expand as `HKDF-Expand-Label`, which prefixes every label with `tls13 ` and mixes in a context.

$$
\text{Derive-Secret}(S, \text{label}, M) = \text{HKDF-Expand-Label}\big(S,\ \text{label},\ \text{Hash}(M),\ L\big)
$$
*M is the list of handshake messages so far and Hash(M) the transcript hash; L is the hash length (32 bytes for SHA-256). Every traffic secret is tied to the exact conversation that produced it.*

**Animation: TLS 1.3 key schedule (RFC 9846, simplified)**
1. Start: HKDF-Extract with a zero salt and the pre-shared key, or 32 zero bytes when there is none. The result is the Early Secret, used only for resumption and 0-RTT (next lesson).
2. The Early Secret is expanded with the label "derived" and used as the salt for a second Extract whose input is the (EC)DHE shared secret. That gives the Handshake Secret.
3. From the Handshake Secret, two traffic secrets keyed to the transcript up to ServerHello: one for client-to-server, one for server-to-client. They encrypt EncryptedExtensions to Finished.
4. A third Extract (input: zeros) gives the Main Secret. Its traffic secrets are keyed to the transcript through the server's Finished, so they depend on the certificate and signature too.
5. The Main Secret also yields the exporter secret and the resumption secret (for future tickets). Finally each traffic secret is expanded with labels "key" and "iv" into the AEAD key and nonce base.

Two details make the schedule more than plumbing:

- The **transcript hash** goes into every traffic secret. If an attacker changed even one byte of the ClientHello, the two sides would derive different keys and nothing would decrypt.
- **Finished** uses `finished_key = HKDF-Expand-Label(BaseKey, "finished", "", L)`, where BaseKey is the sender's handshake traffic secret, and sends `HMAC(finished_key, transcript hash)`. Only someone who computed the same shared secret and saw the same transcript can produce it.

The code below implements the schedule in plain Python and runs it on the published test inputs of RFC 8448 (Example Handshake Traces for TLS 1.3). Every value matches the RFC.

**Animation: Running the key schedule on RFC 8448 inputs**
1. HKDF-Extract is a single HMAC with the salt as key. The first call, with zero salt and zero input, gives the Early Secret of every handshake without a PSK.
2. Salt = Derive-Secret(early, "derived", hash of nothing); input = the X25519 shared secret from the trace. Result: the Handshake Secret, exactly as printed in RFC 8448.
3. Two traffic secrets with labels "c hs traffic" and "s hs traffic" and the transcript hash of ClientHello..ServerHello. Same secret, different labels, unrelated outputs.
4. Third Extract with zeros as input: the Main Secret, from which the application traffic secrets will come once the server's Finished is in the transcript.
5. The server's handshake traffic secret expands into a 16-byte AES-128-GCM key and a 12-byte IV. These encrypt EncryptedExtensions, Certificate, CertificateVerify and Finished.

> **tip:** After the handshake either side can send **KeyUpdate**, which derives the next application secret with the label "traffic upd" and deletes the old one. RFC 9846 makes updating before an AEAD's usage limits a MUST and caps how many KeyUpdates a peer may send.

**Quiz:** Client and server compute the same (EC)DHE secret, but a middlebox altered one extension in the ClientHello in transit. What happens?
A. Nothing; extensions are not covered by the keys
B. Only the application keys differ, so the handshake completes and then data fails
C. The server's certificate is rejected
D. The handshake keys differ because they include the transcript hash, so decryption or the Finished check fails

*Answer:* D. The handshake keys differ because they include the transcript hash, so decryption or the Finished check fails. The handshake traffic secrets already include Hash(ClientHello..ServerHello). The two sides saw different ClientHellos, so they derive different keys and the first encrypted message fails to decrypt.

**Quiz:** Why does TLS 1.3 derive separate client-to-server and server-to-client keys?
A. So that a record sent by one side can never be reflected back and accepted as coming from the other
B. To double the encryption strength
C. Because AES cannot encrypt in both directions
D. To let the server use a different cipher suite

*Answer:* A. So that a record sent by one side can never be reflected back and accepted as coming from the other. With one shared key an attacker could bounce a client's record back to the client, and it would decrypt correctly. Direction-specific keys make that fail. This is key separation in action.

## Lesson 4: Resumption and 0-RTT: faster, and replayable

A full handshake costs a round trip and a signature. If the same client comes back a minute later, TLS 1.3 lets both sides skip most of it with **resumption**. After a handshake the server sends a **NewSessionTicket**: an opaque blob, typically the resumption secret encrypted under a key only the server knows. Next time the client offers that ticket as a **PSK** (pre-shared key) in its ClientHello.

Resumption normally still includes a fresh (EC)DHE key share (the `psk_dhe_ke` mode), so the new connection keeps forward secrecy. The certificate and signature are skipped, because the PSK already proves both sides are the same parties as before.

**0-RTT** goes further: alongside that ClientHello the client sends application data immediately, encrypted with `client_early_traffic_secret`, derived only from the PSK (the top of the key schedule). The request arrives with the very first packet, zero round trips before data.

RFC 9846 states the two costs plainly:

1. Early data is **not forward secret**: it depends only on the PSK, so whoever later obtains the ticket-encryption key can decrypt it.
2. There are **no guarantees of non-replay** between connections. The server has not contributed any fresh randomness yet, so a copy of the same flight is indistinguishable from the original.

**Animation: Replaying 0-RTT early data**
1. Yesterday: a full handshake, after which the server issued a ticket. The client stored it with the resumption secret.
2. Today the client sends ClientHello with the ticket and, in the same flight, early data: a request to make a payment.
3. The attacker on the path cannot decrypt the request, but can copy the bytes. It forwards the original to one server instance...
4. ...and a byte-for-byte copy to another instance. Without shared anti-replay state, both accept the early data, and the payment runs twice.
5. Defence: in TLS, servers remember recent ClientHellos or use single-use tickets so each 0-RTT flight is accepted at most once; in HTTP, unsafe early requests get 425 Too Early.

The specification asks for defence at two levels. In TLS: a server MUST accept 0-RTT for the same handshake at most once per server instance (machine, thread or anything else holding state), for example by remembering recent ClientHellos or making tickets single-use. In the application: clients MUST send early only data that is safe to replay, because they cannot know how well a server blocks replays; and a second class of attack (a client retrying after a dropped response) must be handled by the application, because TLS cannot stop it.

For HTTP, [RFC 8470](https://www.rfc-editor.org/rfc/rfc8470) (Using Early Data in HTTP) adds the `Early-Data: 1` request header, which a front end such as a CDN (content delivery network: caching servers in front of the origin) sets when it forwards a request that arrived as early data, and the **425 Too Early** status code, which tells the client to retry after the handshake completes.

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
*HTTP messages per RFC 8470. GET for a static page is fine as early data; payments, logins and anything that changes state are not.*

**Predict:** A news site enables 0-RTT. Which request is safe to accept as early data: `GET /front-page` or `POST /comments`?

*Answer:* **GET /front-page.** Replaying it a few times only returns the same page again. A replayed **POST /comments** posts the comment twice, and a replayed payment or password change is worse. Even a GET can be risky if it has side effects (a link that unsubscribes you, a counter), and RFC 9846 notes that massive replays of harmless requests can still leak timing or exhaust resources. Leaving 0-RTT off avoids the question entirely.

> **tip:** Defender view. **Prevent**: leave 0-RTT disabled unless you need it; if enabled, allow it only for idempotent routes and honour `Early-Data` with 425. **Detect**: log whether each request arrived as early data and alert on identical early-data requests from different connections. **Respond**: rotate the ticket-encryption keys, which also limits how much early data a stolen key exposes.

**Quiz:** Why can a server not tell a replayed 0-RTT flight from the original by looking at it?
A. The attacker re-encrypts it with a new key
B. Early data is sent without encryption
C. The flight depends only on the PSK and the client's values; the server has not yet contributed fresh randomness, so a copy is byte-identical and decrypts correctly
D. Because the ticket has expired

*Answer:* C. The flight depends only on the PSK and the client's values; the server has not yet contributed fresh randomness, so a copy is byte-identical and decrypts correctly. In a full handshake, the server's random and key share make every connection unique. Early data is sent before the server says anything, so nothing in it can be connection-specific from the server's side.

**Quiz:** Which statement about TLS 1.3 resumption is correct?
A. Resumption always skips the key exchange, so it never has forward secrecy
B. With the psk_dhe_ke mode, a resumed connection still performs a fresh (EC)DHE exchange, so its main traffic keeps forward secrecy; only 0-RTT data lacks it
C. 0-RTT data is protected against replay by the Finished message
D. Tickets contain the server's certificate private key

*Answer:* B. With the psk_dhe_ke mode, a resumed connection still performs a fresh (EC)DHE exchange, so its main traffic keeps forward secrecy; only 0-RTT data lacks it. psk_dhe_ke mixes a new (EC)DHE secret into the Handshake Secret, so later keys do not depend only on the ticket. Early data comes before that exchange and so depends on the PSK alone.

## Lesson 5: TLS 1.2, RSA key exchange and forward secrecy

TLS 1.2 ([RFC 5246](https://www.rfc-editor.org/rfc/rfc5246), 2008; RFC 9846 now obsoletes that document and adds requirements for TLS 1.2 implementations) is still widely deployed, and many of the bugs in this course live in it. The main differences from 1.3:

- A full handshake takes **two round trips**, and the certificate travels **in clear**.
- A cipher suite name bundles everything: `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` means key exchange ECDHE, authentication RSA, cipher AES-128-GCM, hash SHA-256.
- With (EC)DHE suites, the server signs only its DH parameters and the two randoms, in a **ServerKeyExchange** message, not the whole transcript. The transcript is checked only at the end by Finished.
- It allowed **static RSA key exchange**, many older ciphers (RC4, a stream cipher with exploitable keystream biases, and CBC with MAC-then-encrypt), compression and renegotiation. RFC 8446 removed all of these from 1.3.

**Static RSA key exchange** works like this: the client picks a random 48-byte *premaster secret* (RFC 9846 renames it the *preliminary secret*), encrypts it with the RSA public key from the server's certificate, and sends it in ClientKeyExchange. Both sides derive the session keys from it. There is no Diffie-Hellman at all.

The problem: the server's long-term private key decrypts *every* premaster secret it ever received. An attacker who records traffic today and obtains the key next year (by a breach, a legal order, or a bug like Heartbleed) can decrypt all of it. **Forward secrecy** (also called perfect forward secrecy) is the property that compromising long-term keys does not reveal past session keys. Ephemeral (EC)DHE provides it, because each session's DH private values are thrown away after use and the certificate key only *signs*.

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
*Real output, forcing TLS 1.2 with -tls1_2. OpenSSL's own suite name format; "Peer Temp Key" is the server's ephemeral X25519 share, which is what gives this TLS 1.2 connection forward secrecy.*

TLS 1.0 and 1.1 are formally deprecated ([RFC 8996](https://www.rfc-editor.org/rfc/rfc8996), 2021). For TLS 1.2, the IETF's current recommendations ([RFC 9325](https://www.rfc-editor.org/rfc/rfc9325), also known as BCP 195, Best Current Practice 195) boil down to: offer TLS 1.3, keep 1.2 only with ECDHE or DHE key exchange and AEAD ciphers, and turn off everything else.

> **tip:** Defender view. **Prevent**: disable static RSA key exchange and non-AEAD suites; prefer TLS 1.3. **Detect**: TLS scanners (for example the open-source [testssl.sh](https://testssl.sh/)) list the protocols and suites your servers accept; your own server logs can record the negotiated version and suite per connection. **Respond**: if a private key leaks from a server that ever allowed RSA key exchange, assume recorded traffic from that period is readable.

**Quiz:** A bank's server used TLS 1.2 with `TLS_RSA_WITH_AES_128_GCM_SHA256` for five years. Its private key leaks today. What can an attacker who recorded traffic for those five years do?
A. Decrypt the recorded sessions, because each premaster secret was encrypted to that key
B. Nothing, because AES-GCM is still secure
C. Only impersonate the bank from now on
D. Decrypt only sessions from the last 24 hours

*Answer:* A. Decrypt the recorded sessions, because each premaster secret was encrypted to that key. TLS_RSA_ suites use RSA key exchange: the premaster secret of every session was RSA-encrypted to the leaked key. AES-GCM being strong does not help when the key that protects its keys is gone.

**Quiz:** Why does ECDHE give forward secrecy while the server still has a long-term certificate key?
A. The long-term key only signs; session keys come from ephemeral DH values deleted after use, so the long-term key never decrypts anything
B. The certificate key is rotated every connection
C. ECDHE uses a longer key
D. The certificate is encrypted

*Answer:* A. The long-term key only signs; session keys come from ephemeral DH values deleted after use, so the long-term key never decrypts anything. Forward secrecy comes from separating the roles: signing proves identity, ephemeral DH creates the secret. A stolen signing key lets you forge future handshakes but cannot recompute past DH secrets.

## Lesson 6: Downgrade attacks: POODLE, BEAST, Logjam and the fixes

A **downgrade attack** makes two parties use a weaker version or algorithm than both actually support, then attacks the weak one. TLS negotiates everything, so every negotiation is a target. Two routes have worked in practice:

1. **Tamper with the negotiation** itself, when the messages that carry it are not authenticated well enough.
2. **Abuse the fallback dance.** For years browsers that failed to connect would retry with older versions (TLS 1.2, then 1.1, 1.0, SSL 3.0) to cope with buggy servers. An attacker who can drop packets can trigger those retries on purpose.

**Animation: The fallback dance, and how TLS_FALLBACK_SCSV stops it**
1. The browser offers TLS 1.2. Anyone on the path can make that handshake fail, and to the browser a failure caused by interference looks the same as a buggy server.
2. To cope with buggy servers, old browsers retried with lower versions after a failure. Nothing in a retry proved the failure was genuine, so interference could end in SSL 3.0.
3. The server also speaks TLS 1.2 but completes an SSL 3.0 handshake, because it cannot tell a forced retry from a real one. The session now relies on SSL 3.0's unchecked CBC padding.
4. Fix (RFC 7507): on a fallback retry the client adds TLS_FALLBACK_SCSV (signalling cipher suite value: a fake suite used as a flag). A server that supports something higher answers inappropriate_fallback and aborts.

**POODLE** (Padding Oracle On Downgraded Legacy Encryption, CVE-2014-3566) was published in 2014 by Bodo Möller, Thai Duong and Krzysztof Kotowicz of Google. The flaw is in SSL 3.0's CBC record format: the padding is not covered by the MAC and its content is not specified, so the receiver cannot check it. A receiver that accepts records it cannot fully verify leaks information about the plaintext, a **padding oracle**. Their [paper](https://www.openssl.org/~bodo/ssl-poodle.pdf) showed the impact: an attacker on the path could recover secret HTTP cookies from SSL 3.0 traffic, and the fallback dance meant up-to-date browsers and servers could be pushed into SSL 3.0 ([Adam Langley's explanation](https://www.imperialviolet.org/2014/10/14/poodle.html)). The fixes: TLS_FALLBACK_SCSV ([RFC 7507](https://www.rfc-editor.org/rfc/rfc7507)) blocks forced fallback, [RFC 7568](https://www.rfc-editor.org/rfc/rfc7568) (2015) deprecates SSL 3.0 outright, and AEAD suites such as AES-GCM, available in TLS 1.2 and the only option in TLS 1.3, authenticate every byte of the record.

**BEAST** (Browser Exploit Against SSL/TLS, CVE-2011-3389), shown by security researchers Juliano Rizzo and Thai Duong in 2011, used TLS 1.0's predictable CBC initialisation vectors to decrypt parts of HTTPS cookies ([RFC 7457](https://www.rfc-editor.org/rfc/rfc7457) summarises both). Both depend on CBC mode with the old record format, which TLS 1.3 removed entirely.

**Logjam** (CVE-2015-4000, [weakdh.org](https://weakdh.org/)) tampered with negotiation directly: a man in the middle pushed servers that still supported 1990s "export-grade" DHE_EXPORT suites (deliberately weakened to comply with US export restrictions on cryptography) into 512-bit Diffie-Hellman, which can be broken. The researchers found 8.4% of the top one million domains initially vulnerable.

**How TLS 1.3 resists downgrade:**

- CertificateVerify signs, and Finished MACs, the **whole transcript**, including the client's original offer. Removing options from a ClientHello breaks both.
- A **downgrade sentinel**: a TLS 1.3 server that ends up negotiating TLS 1.2 must set the last 8 bytes of its ServerHello random to `44 4F 57 4E 47 52 44 01` (ASCII "DOWNGRD" then 01), or `...00` for 1.1 and below. With (EC)DHE suites that random is covered by the TLS 1.2 ServerKeyExchange signature, so an attacker cannot erase it (static RSA has no such signature, so no protection). A TLS 1.3 client that sees it aborts.
- The weak options are simply **gone**: no SSL 3.0, export suites, CBC or static RSA to fall back to.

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
*Runnable. The check from RFC 9846 section 4.2.3, reduced to its logic. Real clients do this inside the TLS library.*

> **key:** Downgrade defence has two halves: **authenticate the negotiation** (transcript signatures, the sentinel, SCSV) and **delete the weak options** so there is nothing to downgrade to. The second is the one that always works.

> **tip:** Defender view. **Prevent**: disable SSL 3.0, TLS 1.0 and 1.1, export and CBC suites and small DH groups on servers and clients. **Detect**: alert on clients or servers negotiating anything below TLS 1.2 (version and suite are in TLS-aware proxy and IDS logs, for example Zeek's ssl.log); repeated failed handshakes followed by a lower-version success from one client is the fallback pattern. **Respond**: find and upgrade the legacy peer rather than re-enabling old versions.

**Quiz:** A server supports TLS 1.2 and SSL 3.0 and implements TLS_FALLBACK_SCSV. Interference on the path causes a browser to fall back and retry with SSL 3.0. What happens?
A. The server accepts SSL 3.0, because the client asked for it
B. The browser detects the attacker's TCP reset and alerts the user
C. The server silently upgrades the connection to TLS 1.2
D. The server sees the SCSV, knows it supports a higher version than offered, and aborts with inappropriate_fallback

*Answer:* D. The server sees the SCSV, knows it supports a higher version than offered, and aborts with inappropriate_fallback. The SCSV tells the server "this is a fallback retry". If the server could have done better, a fallback means someone interfered, so it refuses.

**Quiz:** Why can a man in the middle not simply erase the DOWNGRD sentinel from the ServerHello random?
A. The random is encrypted
B. The server random is covered by the server's signature (ServerKeyExchange in TLS 1.2), so changing it breaks the signature check
C. The sentinel is checked by the CA
D. The sentinel is repeated in every record

*Answer:* B. The server random is covered by the server's signature (ServerKeyExchange in TLS 1.2), so changing it breaks the signature check. The randoms are inputs to what the server signs in a TLS 1.2 (EC)DHE handshake. Altering any byte invalidates the signature, which the client verifies with the certificate's key.

## Lesson 7: Reading an X.509 certificate field by field

A **certificate** is a signed statement: "this public key belongs to this name, for these purposes, between these dates", signed by a certificate authority (CA). Your browser checks the CA's signature, so it can trust the key without ever having met the server.

The format is **X.509**, named after its ITU-T recommendation number (ITU-T, the standards arm of the International Telecommunication Union, formerly CCITT). It was first published in 1988 as part of the X.500 series of directory standards. The internet uses a profile of it called **PKIX** (PKI using X.509), defined in RFC 5280. Certificates are written in **ASN.1** (Abstract Syntax Notation One, a language for describing data structures) and encoded with **DER** (Distinguished Encoding Rules: exactly one valid byte encoding for each value, so a signature over the bytes is unambiguous). The familiar `-----BEGIN CERTIFICATE-----` text is **PEM**, base64 of the DER bytes, named after Privacy-Enhanced Mail, a 1990s email standard whose text armour outlived it.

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
*Real leaf certificate served by example.com in November 2026, saved with openssl s_client -showcerts. Values change at every renewal (this one is valid for 90 days).*

**Animation: The parts of a certificate and what each is for**
1. A certificate has three parts: the to-be-signed body (tbsCertificate), the algorithm the CA used, and the CA's signature over the body. Every field you rely on is inside the signed body.
2. Who: Issuer names the CA that signed; Subject and, crucially, Subject Alternative Name list who the certificate is for. Clients match the hostname against SAN only.
3. What key and when: the subject's public key (here an ECDSA P-256 key) and a validity window. Serial number is unique per CA, so a CA can name this exact certificate in a revocation.
4. What the key may do: Basic Constraints CA:FALSE (cannot sign other certificates), Key Usage (digital signature) and Extended Key Usage (TLS server authentication).
5. Where to look things up: Authority Information Access (the issuer's URL and the OCSP, Online Certificate Status Protocol, URL), CRL (certificate revocation list) Distribution Points, and SCTs proving CT logging (lessons 12, 13).
6. The CA's signature covers all of it. Change one byte, such as adding a name to the SAN, and the signature no longer verifies with the issuer's public key.

Field notes:

- **Subject Alternative Name (SAN)**: the list of names (DNS names, IP addresses) the certificate is valid for. It is "alternative" because X.509 originally identified subjects by a directory-style distinguished name; today SAN is the only place a client should look. [RFC 9525](https://www.rfc-editor.org/rfc/rfc9525) says the Common Name (CN) "MUST NOT be used to identify a service".
- **Wildcards**: `*.example.com` matches exactly one label in the leftmost position: `www.example.com` yes, `example.com` and `a.b.example.com` no.
- **Basic Constraints** says whether this certificate is a CA, and `pathlen` limits how many CA certificates may follow below it. **Key Usage** restricts the key (`keyCertSign` for CAs, `digitalSignature` for TLS servers), and **Extended Key Usage** names purposes, here `serverAuth`.
- **Certificate Policies** `2.23.140.1.2.1` is the CA/Browser Forum's identifier for a *domain-validated* certificate (lesson 10).
- **critical** means: a client that does not understand this extension must reject the certificate rather than ignore it.

> **warn:** Common misconception: "the CN must match the hostname". Modern clients ignore CN for name matching and check SAN only; a certificate with the right CN but no matching SAN entry fails in browsers and in Python's ssl module.

**Quiz:** A certificate has `Basic Constraints: CA:FALSE` and `Key Usage: Digital Signature`. Its owner uses its key to sign another certificate for `bank.example`. What should a client do with the new certificate?
A. Trust it, because it chains to a trusted root
B. Trust it only if bank.example is in the original SAN
C. Reject it: the issuer is marked as not a CA and lacks keyCertSign, so it may not issue certificates
D. Ask the user

*Answer:* C. Reject it: the issuer is marked as not a CA and lacks keyCertSign, so it may not issue certificates. Basic Constraints and Key Usage exist exactly to stop leaf certificates acting as CAs. Path validation must check them on every issuer in the chain; skipping that check is a classic bug class.

**Quiz:** Which name does `*.shop.example` cover?
A. shop.example
B. api.shop.example
C. v2.api.shop.example
D. All three

*Answer:* B. api.shop.example. The wildcard stands for exactly one whole label on the left. It does not match the bare domain and does not span two labels (RFC 9525).

## Lesson 8: Chains and roots: how a browser validates a certificate

Your device ships with a **trust store** (or root store): a list of a few hundred **root certificates**, self-signed CA certificates that the operating system or browser vendor decided to trust. Mozilla, Apple, Microsoft and Google each run a **root program** with rules a CA must follow to be included.

Roots almost never sign server certificates directly. Their private keys are kept offline, and they sign **intermediate** CA certificates, which sign the **leaf** (end-entity) certificate for your site. If an intermediate is compromised it can be revoked without replacing a root baked into billions of devices. The server sends the leaf and the intermediates; RFC 9846 lets it omit the root, since the client must already have it.

**Animation: The chain example.com actually sends, and how the client links it**
1. The server sends its leaf for example.com and two intermediates, plus a cross-signed copy of the root (scene 3). It never needs to send the self-signed root that clients already hold.
2. The client links each certificate's Issuer to the next one's Subject and checks each signature with the issuer's public key: leaf by Issuing CA 3, Issuing CA 3 by Transit CA R2.
3. Transit CA R2 was issued by SSL.com TLS ECC Root CA 2022. That root is in the local trust store, so the path ends at a trust anchor and validation can succeed.
4. Cross-signing: the same root key also exists as a certificate signed by an older root (AAA Certificate Services). Old devices that lack the new root can build the longer path instead.
5. So one leaf can have several valid paths. Clients do path building and pick one; OpenSSL here stopped at the 2022 root because it trusts it directly. Lesson 11 shows an outage that cross-signing caused in 2021.

**What validation checks, step by step** (RFC 5280 path validation plus the browser's extra policy):

1. **Build a path** from the leaf to a certificate in the trust store, using the certificates the server sent (some clients also fetch a missing intermediate from the AIA "CA Issuers" URL; many libraries do not).
2. **Verify every signature** along the path with the issuer's public key, using an acceptable algorithm (no MD5 or SHA-1, adequate key sizes).
3. **Check validity dates** of every certificate against the current time.
4. **Check CA permissions** on every issuer: Basic Constraints CA:TRUE, `pathlen` not exceeded, Key Usage includes keyCertSign, and any **name constraints** respected.
5. **Check purpose**: the leaf's Extended Key Usage allows serverAuth.
6. **Match the hostname** against the leaf's SAN (next lesson).
7. **Revocation**, according to the client's policy (lesson 13), and **Certificate Transparency**: Chrome and Apple platforms require valid SCTs (lesson 12).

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
*Runnable with the cryptography package. This walks steps 2 to 4 by hand to show the mechanism; real code must leave all of this to the TLS library, which also does path building, name constraints and policy.*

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

> **key:** Trust flows down from the trust store, never up from the server. Everything the server sends is just a candidate until a signature path connects it to a root you already had.

**Quiz:** A server is configured to send only its leaf certificate, without the intermediate. Browsers on some laptops work, but a Python script fails with "unable to get local issuer certificate". Why?
A. Python does not support ECDSA certificates
B. The leaf certificate has expired
C. Python needs the root certificate to be sent by the server
D. Some browsers fetch or cache the missing intermediate (for example via the AIA URL); Python's ssl module does not, so it cannot build a path to a root

*Answer:* D. Some browsers fetch or cache the missing intermediate (for example via the AIA URL); Python's ssl module does not, so it cannot build a path to a root. Path building needs every link. Browsers often paper over a missing intermediate, which hides the misconfiguration. Fix the server to send the full chain (leaf plus intermediates).

**Quiz:** Why do CAs issue leaf certificates from intermediates instead of directly from the root?
A. So the root key can stay offline, and a compromised or retired intermediate can be replaced without changing trust stores on every device
B. Roots cannot sign leaf certificates
C. Intermediates are faster to verify
D. Because browsers ignore root signatures

*Answer:* A. So the root key can stay offline, and a compromised or retired intermediate can be replaced without changing trust stores on every device. Roots are expensive to replace: they live in operating systems and devices that update slowly. Keeping them offline and delegating day-to-day issuance to intermediates limits the blast radius of a compromise.

## Lesson 9: Hostname checks and the code that turns verification off

Chain validation answers "is this a genuine certificate?". It does not answer "is it a certificate **for the server I meant**?". A valid certificate for `attacker.example` passes chain validation perfectly. The **hostname check** closes that gap: the name the client intended (the reference identity) must match a SAN entry in the leaf.

In 2012 Martin Georgiev, Dan Boneh, Vitaly Shmatikov and colleagues, security researchers at the University of Texas at Austin and Stanford University, titled their paper [The most dangerous code in the world](https://crypto.stanford.edu/~dabo/pubs/abstracts/ssl-client-bugs.html): certificate validation was "completely broken" in payment SDKs, cloud libraries and banking apps, mostly because confusing APIs let developers skip chain or hostname checks without noticing.

**Animation: Matching a hostname against SAN entries (RFC 9525 rules)**
1. Split both names into labels and compare case-insensitively. Different label counts can never match, because a wildcard covers exactly one label.
2. www.example.com against *.example.com: three labels each, leftmost is the wildcard, the rest (example, com) match. True.
3. example.com: it matches the exact SAN entry example.com, but the wildcard alone would not cover it (2 labels against 3).
4. a.b.example.com has four labels; neither entry has four. False: wildcards do not span dots.
5. example.com.evil.test: a naive check like host.startswith(name) or substring search would say yes. Label-by-label comparison says no.

Hostname matching is subtle enough (internationalised names, IP addresses, wildcard rules) that you should never write it yourself; this sketch exists only to show the rules. The real danger is code that turns checking off. Every popular stack has a switch for it:

- Python: `ssl.CERT_NONE`, `check_hostname = False`, `requests.get(url, verify=False)`
- curl: `-k` / `--insecure`; Node.js: `rejectUnauthorized: false` or `NODE_TLS_REJECT_UNAUTHORIZED=0`
- Go: `InsecureSkipVerify: true`; Java: a TrustManager whose check methods do nothing

All of these keep the encryption and drop the authentication, which means a man in the middle simply presents its own certificate and reads everything. The usual reason is an internal service with a private CA, and the right fix is to trust that CA, not to trust everyone.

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
*Runnable against badssl.com, a public site serving deliberately broken certificates. Output: "certificate has expired", "Hostname mismatch...", "self-signed certificate", then TLSv1.2: the insecure context connected to a certificate nobody vouched for.*

**Expired certificates** are the other everyday failure, usually as an outage rather than a breach: a certificate renewed by hand once a year is forgotten, and every client starts refusing the site. As maximum lifetimes shrink (lesson 10), manual renewal stops being viable; automation and expiry monitoring are the fix. Resist the temptation to "temporarily" disable verification during the outage, because temporary flags tend to stay in the code.

> **tip:** Defender view. **Prevent**: ban the switches above in code review and with linters (Bandit, a Python security linter, flags `verify=False`); pass a CA bundle for private services. **Detect**: search repositories and container images for the flags; test clients against badssl.com-style broken endpoints in CI (continuous integration); monitor certificate expiry dates on every endpoint. **Respond**: treat traffic from a client that had verification off as exposed to anyone on its path.

**Quiz:** A developer gets `CERTIFICATE_VERIFY_FAILED` talking to `https://billing.internal`, whose certificate comes from the company's private CA. What is the right fix?
A. Set verify=False for that one call
B. Set check_hostname=False but keep CERT_REQUIRED
C. Load the company root CA into the client's trust settings (for example cafile=...) and keep both checks on
D. Switch to plain HTTP inside the network

*Answer:* C. Load the company root CA into the client's trust settings (for example cafile=...) and keep both checks on. The error is correct: the client does not know the private CA. Teaching it that CA keeps full authentication. Disabling either check lets any machine on the path impersonate billing.internal.

**Quiz:** Why is `check_hostname = False` dangerous even when the chain is still verified (CERT_REQUIRED)?
A. It disables encryption
B. Any valid certificate for any domain, which an attacker can get for their own domain in minutes, would be accepted for this host
C. It makes the handshake slower
D. It turns off forward secrecy

*Answer:* B. Any valid certificate for any domain, which an attacker can get for their own domain in minutes, would be accepted for this host. Chain validation proves a CA vouched for some name. Without the hostname check, the attacker simply presents a genuine certificate for a domain they own.

## Lesson 10: Certificate authorities, the CA/Browser Forum and ACME

A **certificate authority** is an organisation whose signatures your trust store accepts. What gives it that power is not technology but policy: each root program (Mozilla, Apple, Microsoft, the Chrome Root Program) decides which CAs to include and can remove them.

Those programs and the CAs meet in the **CA/Browser Forum** (CA/B Forum), an association of certificate issuers and browser and platform vendors. Its **Baseline Requirements** for TLS server certificates, version 1.0 adopted in November 2011 and effective from July 2012, set the minimum rules every publicly trusted CA must follow: how to validate a domain, which fields certificates may contain, key sizes, maximum lifetimes, logging and audits. Root programs require annual audits against them.

CAs sell three validation levels. **DV** (domain validated) proves only control of the domain name. **OV** (organisation validated) and **EV** (extended validation) also check the company's legal identity, but TLS gives the same cryptographic protection for all three.

Domain validation means proving control of the name *right now*. The Baseline Requirements list the allowed methods; the common ones put a random value somewhere only the domain's controller could: a file on the website, a DNS record, or a special certificate served on port 443.

**ACME** (Automatic Certificate Management Environment, RFC 8555, 2019, by authors from Cisco, the EFF (Electronic Frontier Foundation), Let's Encrypt and the University of Michigan) automates exactly that. It was built for **Let's Encrypt**, a free CA run by the nonprofit ISRG (Internet Security Research Group), and is now supported by many CAs.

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
*Formats from RFC 8555 and RFC 8659 (token values truncated as in the RFCs). CAA lets a domain owner restrict issuance; CAs must check it before issuing.*

**CAA** (Certification Authority Authorization, [RFC 8659](https://www.rfc-editor.org/rfc/rfc8659)) is a DNS record listing which CAs may issue for a domain; the Baseline Requirements have required CAs to check it since 2017. It does not stop a compromised CA, but it stops honest CAs being tricked into issuing.

Certificate lifetimes keep shrinking because a certificate is a snapshot: the longer it lives, the more likely its facts (who controls the domain, whether the key is safe) have changed. Renewing that often only works when automated; ACME clients can ask the CA when to renew with ARI (ACME Renewal Information, [RFC 9773](https://www.rfc-editor.org/rfc/rfc9773)). CA/B Forum ballot SC-081 (2025) set this schedule for the maximum validity of new certificates:

**Animation: Maximum TLS certificate lifetime (CA/B Forum Baseline Requirements)**
1. Certificates issued before 15 March 2026 could be valid for up to 398 days, roughly 13 months.
2. From 15 March 2026: 200 days. From 15 March 2027: 100 days. From 15 March 2029: 47 days, and domain validation results may then be reused for only 10 days.

> **key:** Domain validation proves control of a name at one moment, nothing more. Anyone who can control your DNS or your web server's port 80 for a few minutes can get a valid certificate for your domain. That is why CAA, multi-perspective validation and CT monitoring exist.

**Quiz:** An attacker briefly hijacks example.com's DNS records at the registrar. What can they most likely do?
A. Obtain a valid DV certificate for example.com via a DNS or HTTP challenge, since they now control the name
B. Nothing, because certificates require company paperwork
C. Only read existing traffic
D. Revoke example.com's current certificate

*Answer:* A. Obtain a valid DV certificate for example.com via a DNS or HTTP challenge, since they now control the name. DV issuance trusts whoever controls the domain at validation time. CAA does not help if the attacker can also change the CAA record. CT monitoring is how the real owner finds out (lesson 12).

**Quiz:** Why does ACME's key authorization include a thumbprint of the client's account key rather than just the token?
A. It binds the proof to one ACME account, so a different account cannot reuse someone else's published token to get authorized
B. To make the file larger
C. Because the CA cannot generate random tokens
D. To encrypt the token

*Answer:* A. It binds the proof to one ACME account, so a different account cannot reuse someone else's published token to get authorized. The CA checks that the published value matches the token AND the account requesting the order. Proof of control is tied to a specific requester.

## Lesson 11: When CAs fail: DigiNotar, Symantec and an expired root

Every trusted CA can sign for **every** domain. So the security of your HTTPS site is limited by the weakest CA your users' devices trust. Three cases show the three ways that breaks: a CA hacked, a CA that stops following the rules, and a CA whose root simply expires.

**DigiNotar, 2011.** DigiNotar was a Dutch CA that also issued Dutch government certificates. The investigation by the security firm Fox-IT (code-named Operation Black Tulip) found that an intruder first entered DigiNotar's web servers on 17 June 2011, reached the network segment holding the CA servers on 1 July and controlled every CA server. A non-exhaustive list of **531 rogue certificates** was identified, including a wildcard `*.google.com`.

**Animation: DigiNotar 2011 (days from 1 June)**
1. 17 June: first entry through web servers in DigiNotar's external DMZ (a network zone between the internet and internal systems). 1 July: the secure network with the CA servers is compromised.
2. Between 10 and 20 July the intruder issues rogue certificates for Google and other domains, including Skype, Mozilla add-ons and Microsoft update (as reported from Fox-IT's preliminary findings).
3. July and August: the fake Google certificate is used to intercept Gmail, mostly in Iran. DigiNotar's OCSP logs later suggested about 300,000 unique IP addresses, almost all in Iran.
4. Late August: Chrome's built-in key pins for Google reject the certificate and a user in Iran reports the error. Google announces it on 29 August; browsers begin distrusting DigiNotar.
5. 3 September: Google rejects all DigiNotar CAs; Microsoft moves them to its untrusted store (updates of 6 and 13 September). DigiNotar later went bankrupt.

Sources for the timeline: Fox-IT's findings as quoted by [Threatpost](https://threatpost.com/final-report-diginotar-hack-shows-total-compromise-ca-servers-103112) and [The Register](https://www.theregister.com/2011/09/06/diginotar_audit_damning_fail/), the [EFF's post-mortem](https://www.eff.org/deeplinks/2011/09/post-mortem-iranian-diginotar-attack) (which confirms detection by Chrome's pinning), [Google's announcement](https://security.googleblog.com/2011/08/update-on-attempted-man-in-middle.html) and [Microsoft advisory 2607712](https://learn.microsoft.com/en-us/security-updates/securityadvisories/2011/2607712). The timeline's start and end dates of the interception are approximate. Note what caught it: not the CA, not revocation, but a browser that had hard-coded which keys Google uses (lesson 14).

**Symantec, 2015 to 2018.** Symantec ran a large CA business under several brands (Thawte, VeriSign, GeoTrust, RapidSSL). In 2015 it was found to have issued test certificates for google.com without Google's knowledge; Google then [searched Certificate Transparency logs](https://security.googleblog.com/2015/10/sustaining-digital-certificate-security.html) and found more, and Symantec's own audit added 164 certificates over 76 domains and 2,458 for unregistered domains. In January 2017 further non-compliant issuance came to light, including organisations Symantec had allowed to issue without proper oversight. Chrome's response was a staged distrust: Chrome 66 (2018) stopped trusting Symantec certificates issued before 1 June 2016, and Chrome 70 (October 2018) removed trust in the old infrastructure entirely. Symantec sold the business to DigiCert. The pattern repeated in 2024: after years of compliance failures, Chrome [stopped trusting](https://security.googleblog.com/2024/06/sustaining-digital-certificate-security.html) new Entrust certificates from 12 November 2024.

**Let's Encrypt root expiry, 30 September 2021.** Not an attack, an operational lesson. Let's Encrypt's own root, ISRG Root X1, was new, so for compatibility its certificates were also chained through a **cross-signature** from an older, widely trusted root, DST Root CA X3. When DST Root CA X3 expired on 30 September 2021, devices that never received ISRG Root X1 (unpatched older phones, embedded devices) began failing. A subtler failure hit clients using OpenSSL 1.0.x: even when they *did* trust ISRG Root X1, a quirk in their path building could pick the expired path and fail anyway. Let's Encrypt documented this months ahead in its [expiration notice](https://letsencrypt.org/docs/dst-root-ca-x3-expiration-september-2021/), which advised API and IoT operators to check exactly these two conditions.

> **tip:** Defender view. **Prevent**: set CAA so only your chosen CAs can issue; keep certificate issuance automated so you can switch CA within days if one is distrusted. **Detect**: monitor CT logs for certificates on your domains (next lesson); watch root program announcements for your CA. **Respond**: when a CA is distrusted or a root expires, replace certificates before the browser deadline, and test old clients that depend on a cross-sign.

**Quiz:** A CA in some other country, which your company never uses, is compromised and issues a certificate for your domain. Why are your users at risk?
A. They are not, because your certificate is from a different CA
B. Because CAs share private keys
C. Only if your CAA record allows that CA
D. Because browsers accept a certificate from any trusted CA for any domain unless something else (pinning, CT enforcement, distrust) stops it

*Answer:* D. Because browsers accept a certificate from any trusted CA for any domain unless something else (pinning, CT enforcement, distrust) stops it. The Web PKI has no built-in link between a domain and its CA. CAA only instructs honest CAs at issuance time; a compromised CA ignores it. CT logging requirements and monitoring are what make such certificates visible.

**Quiz:** Why did some clients fail after 30 September 2021 even though they trusted ISRG Root X1?
A. ISRG Root X1 was revoked that day
B. Their path building (for example OpenSSL 1.0.x) chose the chain through the expired DST Root CA X3 cross-sign instead of the valid path to ISRG Root X1
C. Let's Encrypt changed signature algorithms
D. Their system clocks were wrong

*Answer:* B. Their path building (for example OpenSSL 1.0.x) chose the chain through the expired DST Root CA X3 cross-sign instead of the valid path to ISRG Root X1. Two valid-looking paths existed. Modern libraries try alternatives; OpenSSL 1.0.x had a quirk that made it fail on the expired one. Path building is part of validation, and its bugs cause outages.

## Lesson 12: Certificate Transparency: logging every certificate

DigiNotar's rogue certificates were invisible until one happened to hit a pinned site. The idea behind **Certificate Transparency** (CT), designed at Google by Ben Laurie, Adam Langley and Emilia Kasper (RFC 6962, 2013): make every publicly trusted certificate appear in public, append-only **logs**, and make browsers refuse certificates that were not logged. A CA can still mis-issue, but it can no longer do so secretly.

A CT log is built on a **Merkle tree** (named after its inventor, the cryptographer Ralph Merkle; a hash tree: each parent node is the hash of its children, so one root hash commits to every entry). The log can prove that a certificate is included, and that today's tree extends yesterday's without rewriting history. Anyone can audit both proofs. (Newer logs serve the same tree as static tiles, the [Static CT API](https://github.com/C2SP/C2SP/blob/main/static-ct-api.md), which Chrome accepts.)

**Animation: How a certificate gets logged, checked and watched**
1. Before issuing, the CA builds a precertificate: the final certificate plus a critical poison extension so it cannot be used for TLS itself.
2. The CA submits it to several logs. Each returns an SCT (signed certificate timestamp): a signed promise to add it to the log within its Maximum Merge Delay (MMD).
3. The CA embeds the SCTs in the final certificate as an extension (the "CT Precertificate SCTs" seen in lesson 7) and signs it.
4. The browser checks the SCT signatures against logs it knows. Chrome requires SCTs from 2 logs for certificates valid up to 180 days, 3 for longer, from at least two log operators.
5. Monitors read every log entry. A domain owner's monitor alerts on any certificate for their names that they did not request: the mis-issuance becomes visible within hours.

RFC 6962 allows three ways to deliver SCTs: embedded in the certificate (by far the most common), in a TLS extension during the handshake, or inside a stapled OCSP response. The [Chrome CT policy](https://googlechrome.github.io/CertificateTransparency/ct_policy.html) is explicit that a certificate failing it is not a root program violation; it simply does not validate in Chrome.

CT already earned its place: it is how Google found the extent of Symantec's test certificates in 2015 "using only the Certificate Transparency logs and a few minutes of work".

A side effect to plan for: **every name in a publicly trusted certificate becomes public**. Attackers read CT logs to discover hostnames such as `vpn-staging.corp.example`. For internal names, use a private CA (lesson 15) or a wildcard.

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
*Runnable. crt.sh is a free CT search service run by the CA Sectigo. Precertificates and final certificates usually appear as separate entries. A monitor runs this on a schedule (with retries: crt.sh often answers 502) and alerts on any issuer you do not use. Counts change daily.*

> **tip:** Defender view. **Prevent**: CT does not prevent issuance; pair it with CAA. **Detect**: subscribe to a CT monitor (crt.sh queries, or a commercial or open-source monitor) for every domain you own, and alert on unknown issuers, unknown names and sudden bursts. **Respond**: an unexpected certificate is an incident: ask the CA to revoke it, find out how validation was passed (DNS hijack? stale web server?) and fix that path.

**Quiz:** A rogue certificate for your domain was issued by a trusted CA but never logged to CT. What happens when an attacker uses it against a current Chrome user?
A. It works, because the CA signature is valid
B. Chrome shows it with a warning the user can click through
C. Chrome rejects it because it lacks the required SCTs
D. It works only on HTTP/1.1

*Answer:* C. Chrome rejects it because it lacks the required SCTs. In CT-enforcing Chrome, publicly trusted certificates without enough valid SCTs fail validation. To be accepted the certificate has to be logged, which makes it visible to the domain owner.

**Quiz:** What does an SCT actually prove at the moment the browser sees it?
A. That the certificate is already in the Merkle tree
B. That the domain owner approved the certificate
C. That the certificate is not revoked
D. That a log signed a promise to include the certificate within its maximum merge delay; auditing later checks the promise was kept

*Answer:* D. That a log signed a promise to include the certificate within its maximum merge delay; auditing later checks the promise was kept. An SCT is a timestamped promise. Inclusion is checked afterwards by auditors through Merkle proofs; a log that breaks its promises is distrusted.

## Lesson 13: Revocation: CRL, OCSP, stapling, and why short-lived certs won

Suppose your server's private key leaks. Your certificate is still valid for months, and the thief can use it to impersonate you. **Revocation** is the CA declaring "do not trust this certificate any more" before it expires. Two mechanisms carry that message:

- A **CRL** (certificate revocation list, RFC 5280): a list of revoked serial numbers, signed by the CA and published at the URL in the certificate's CRL Distribution Points extension. Clients download it periodically.
- **OCSP** (Online Certificate Status Protocol, [RFC 6960](https://www.rfc-editor.org/rfc/rfc6960)): the client asks the CA's responder about one serial number and gets a signed "good", "revoked" or "unknown", valid for some days.

**OCSP stapling** (the TLS `status_request` extension, RFC 6066) has the *server* fetch its own OCSP response and attach ("staple") it to the handshake, so the client need not contact the CA. **Must-Staple** ([RFC 7633](https://www.rfc-editor.org/rfc/rfc7633)) is a certificate extension telling clients to reject the certificate if no staple arrives.

**Animation: Why soft-fail revocation checking does not stop an attacker**
1. The attacker holds a stolen key and its certificate, which the CA has already revoked. Sitting on the victim's network path, it answers the victim's TLS connection with that certificate.
2. The browser asks the CA's OCSP responder whether the certificate is revoked. That request crosses the same network the attacker controls.
3. The attacker drops it. To the browser this looks like any flaky network or captive portal (a Wi-Fi login page that blocks traffic until you sign in).
4. Soft-fail: no answer means "accept". The revoked certificate is trusted. Hard-fail would break on every flaky network and make the OCSP service a single point of failure, so browsers generally do not do it.
5. Stapling does not fix it either: the attacker can staple an old "good" response captured before revocation, valid until its Next Update. Only expiry is certain, hence short-lived certificates.

Adam Langley of Google set out this argument in 2014 ([No, don't enable revocation checking](https://www.imperialviolet.org/2014/04/19/revchecking.html)): everyone soft-fails, and an attacker able to use a stolen certificate is almost always in a position to block the revocation check too, which makes online soft-fail checking "completely useless". OCSP also leaks privacy: the responder learns which site each IP address is visiting. Browsers now download compact revocation lists in the background instead (Chrome's CRLSets, Firefox's CRLite), and since March 2024 CAs may drop OCSP (ballot SC-063).

The ecosystem has moved accordingly. **Let's Encrypt ended OCSP**: it dropped OCSP URLs from certificates on 7 May 2025, turned off its responders on 6 August 2025, and publishes revocation only through CRLs, citing privacy first ([announcement](https://letsencrypt.org/2024/12/05/ending-ocsp/)). And lifetimes shrink: Let's Encrypt's **six-day certificates** (generally available since January 2026) contain no OCSP or CRL URL at all, because a stolen key is useful for days at most.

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
*Real output (trimmed). example.com staples a signed OCSP response valid for seven days. A stolen copy would keep saying "good" until 18 November even if the certificate were revoked on the 12th.*

> **tip:** Defender view. **Prevent**: automate issuance with short lifetimes so a leaked key ages out quickly; keep private keys in an HSM (hardware security module) or a managed key service where possible. **Detect**: watch for key exposure (secrets in repositories, memory-disclosure CVEs on your TLS stack) and CT for unexpected certificates. **Respond**: on key compromise, revoke AND generate a new key; reissuing with the old key changes nothing. Then find every server that held it.

> **warn:** "We revoked the certificate, so we are safe" is wishful thinking. Revocation reaches clients slowly and unreliably. Assume a compromised certificate is usable until it expires, and size your lifetimes accordingly.

**Quiz:** Why do browsers treat a failed OCSP lookup as "good" (soft-fail) rather than rejecting the site?
A. Because hard-fail would break sites on every flaky network or captive portal and turn OCSP responders into single points of failure
B. Because OCSP responses are never signed
C. Because revocation was abolished by the CA/B Forum
D. Because OCSP only works for EV certificates

*Answer:* A. Because hard-fail would break sites on every flaky network or captive portal and turn OCSP responders into single points of failure. Availability forced soft-fail. The unfortunate consequence is that the attacker who matters, one on your network path, can block the lookup and get the soft-fail outcome.

**Quiz:** A company's server key leaks. Its certificate has 300 days left. Which plan actually limits the damage most?
A. Revoke the certificate and keep using the same key with a new certificate
B. Do nothing until expiry
C. Revoke the certificate, generate a new key pair, get a new certificate, and move to automated short-lived certificates
D. Turn on OCSP stapling

*Answer:* C. Revoke the certificate, generate a new key pair, get a new certificate, and move to automated short-lived certificates. A new certificate on the old key is still usable by the thief. Revocation helps where clients check CRLs, but short lifetimes bound the exposure regardless of how clients check.

## Lesson 14: HSTS, preloading and why key pinning fell out of favour

TLS only helps if the connection uses it. When a user types `bank.example`, the browser may first try plain `http://`, and the server redirects to HTTPS. An attacker on the path can intercept that first plain request and keep the victim on HTTP, proxying to the real HTTPS site behind the scenes. This is **SSL stripping**: no certificate is ever forged, the victim simply never gets to TLS.

**HSTS** (HTTP Strict Transport Security, [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797)) is a response header telling the browser "for the next max-age seconds, only ever use HTTPS for this host". It also removes the click-through: RFC 6797 requires "no user recourse", so certificate errors on an HSTS host cannot be bypassed by the user.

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
*Example header from hstspreload.org, the site that manages Chrome's preload list. Ramp max-age up in stages (5 minutes, a week, a month) and check for broken subdomains first.*

HSTS has a first-visit gap: before the browser has ever seen the header, nothing protects it. The **preload list** closes that gap by building HSTS domains into the browser; [hstspreload.org](https://hstspreload.org/) requires a valid certificate, HTTPS on every subdomain, and a header with `max-age` of at least one year plus `includeSubDomains` and `preload`. The site now says preloading is **not recommended** for most sites, because browsers such as Chrome and Safari upgrade navigations to HTTPS by default and removal from the list is slow and painful.

**Pinning** answered a different problem: any trusted CA can sign for your domain. A **pin** is a list of public keys (as hashes) allowed in your certificate chain; a chain without a pinned key is rejected even if a trusted CA signed it. Chrome shipped static pins for Google's domains, and that is exactly what exposed DigiNotar in 2011.

**HPKP** (HTTP Public Key Pinning, [RFC 7469](https://www.rfc-editor.org/rfc/rfc7469), 2015) let any site set pins with a header. It failed in practice. A site that lost its keys or changed CA locked out its own users for the whole max-age (self-inflicted denial of service), and an attacker who briefly controlled a site could set a **hostile pin** to its own key. Chrome [deprecated it in Chrome 67](https://developer.chrome.com/blog/chrome-67-deps-rems) (2018) citing "very low adoption" and the "risks of denial of service and hostile pinning", pointing to the Expect-CT header (Certificate Transparency enforcement) instead. Expect-CT itself became obsolete once Chrome required CT for every public certificate.

> **warn:** Mobile apps still pin. If you pin, pin to more than one key (RFC 7469 itself required a backup pin), prefer pinning a CA or intermediate key you control over a leaf, have a way to ship new pins before old keys retire, and remember that pinning cannot help against bugs like goto fail, where the chain is genuine but the handshake signature is never checked.

> **tip:** Defender view. **Prevent**: redirect HTTP to HTTPS and send HSTS with includeSubDomains once every subdomain works over HTTPS; use CT monitoring rather than pins against mis-issuance. **Detect**: login forms or cookies served over HTTP, and Set-Cookie without the Secure flag. **Respond**: if a bad HSTS or pin policy locks users out, there is no server-side undo before max-age expires, so keep max-age short while experimenting.

**Quiz:** A site sends HSTS with max-age of one year. A user who visited last week is now on a malicious Wi-Fi and types `site.example`. What happens?
A. The first request goes out over HTTP and can be stripped
B. The browser upgrades to HTTPS internally before sending anything, so there is no plain request to strip
C. The browser asks the user whether to use HTTPS
D. HSTS does not apply to typed URLs

*Answer:* B. The browser upgrades to HTTPS internally before sending anything, so there is no plain request to strip. The stored policy makes the browser rewrite the scheme itself. The remaining gap is a user who has never visited (or whose policy expired), which preloading closes.

**Quiz:** Why did Chrome remove HPKP?
A. Low adoption plus real risks: sites could lock out their own users, and attackers could set hostile pins; CT gave mis-issuance detection without those risks
B. Because it slowed down handshakes
C. Because CAs refused to support it
D. Because it only worked over HTTP/1.1

*Answer:* A. Low adoption plus real risks: sites could lock out their own users, and attackers could set hostile pins; CT gave mis-issuance detection without those risks. Pinning's strength (hard rejection of unexpected keys) was also its danger. A mistake or a malicious pin could make a site unreachable for months.

## Lesson 15: Mutual TLS and running your own internal CA

So far only the server proved its identity. In **mutual TLS** (mTLS) the client does too. In TLS 1.3 the server adds a **CertificateRequest** message after EncryptedExtensions; the client then sends its own Certificate and CertificateVerify (signed with the context string `TLS 1.3, client CertificateVerify`) before its Finished. Both sides end up holding a verified certificate of the other.

Browsers rarely use client certificates, but machines do: service-to-service calls inside a company or a cloud cluster, devices talking to their backend, partner APIs.

Those certificates should not come from a public CA. Public certificates are logged in CT for the world to read, must follow public validation rules and cannot name internal hosts. Instead you run a **private PKI**: your own root, your own intermediates, trusted only by your own machines. That makes you the CA, with a CA's duties:

- **Protect the root**: keep it offline (or in an HSM) and use it only to sign intermediates.
- **Constrain it**: a **name constraints** extension (RFC 5280) limits which names the CA may ever issue for, so a stolen internal CA cannot impersonate your bank.
- **Short lifetimes and automation**: issue certificates valid for days, renewed automatically (ACME also works for internal CAs), so revocation matters less.
- **Distribute trust carefully**: every machine that trusts your root trusts everything it signs. Installing a root on employee laptops, as TLS-intercepting corporate proxies require, means that proxy can read all their HTTPS traffic; guard such a CA like the crown jewels.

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
*Runnable (bash, OpenSSL 3 or later). A toy internal CA with name constraints, and one service certificate. The authority and subject key identifiers matter: without them, Python 3.13+ rejects the chain with "Missing Authority Key Identifier", because its default context enables strict X.509 checks.*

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
*Runnable after the script above. Server and client use the same toy certificate for brevity; real services each get their own. Remove load_cert_chain from the client and the server's handshake fails with a certificate-required alert.*

> **key:** mTLS answers "which service is calling?". It does not answer "is this service allowed to do this?". Authorization (orders may charge, but not refund) is still your application's job, keyed on the verified identity.

**Quiz:** Why should a company's internal root CA include a name constraints extension?
A. So that if the CA or one of its subordinates is misused, it cannot issue certificates trusted for names outside the company's domains, such as public banking sites
B. To make certificates smaller
C. Because public CAs require it
D. To enable mTLS

*Answer:* A. So that if the CA or one of its subordinates is misused, it cannot issue certificates trusted for names outside the company's domains, such as public banking sites. Every machine that installs the root trusts what it signs. Name constraints cap that trust to the names you actually own, which limits the damage of a compromise. OpenSSL rejected the out-of-scope certificate with a permitted subtree violation.

**Quiz:** In TLS 1.3 mTLS, which message tells the client it must present a certificate?
A. ClientHello
B. NewSessionTicket
C. Finished
D. CertificateRequest from the server

*Answer:* D. CertificateRequest from the server. The server sends CertificateRequest after EncryptedExtensions. The client answers with Certificate and CertificateVerify before its Finished.

## Lesson 16: Heartbleed: trusting a length field in OpenSSL

TLS can be specified perfectly and still be broken by the code that implements it. The most famous example is **Heartbleed** (CVE-2014-0160), in OpenSSL, the library that then terminated TLS for a large share of the web.

The bug lived in the **heartbeat extension** ([RFC 6520](https://www.rfc-editor.org/rfc/rfc6520)), a keep-alive feature: one side sends a HeartbeatRequest with a payload and its length, the other echoes the payload back. The name combines heartbeat with "bleed": a heartbeat that bleeds memory. OpenSSL believed the length the peer *claimed*, not the number of bytes it actually received, and copied that many bytes from memory into the reply. The claimed length is a 16-bit field, so up to 64 KB per heartbeat, repeatable as often as the attacker likes. It is a **buffer over-read** (CWE-125, out-of-bounds read, in MITRE's Common Weakness Enumeration catalogue of bug classes).

**Animation: Heartbleed in miniature (toy sizes, padding omitted)**
1. The attacker's heartbeat record arrives: type 01 (request), a length field claiming 16 bytes (0x0010), but only 4 bytes of payload: "bird". Beyond it in memory sit other data, here a session ID and key material.
2. Vulnerable code: memcpy(bp, pl, payload) copies 16 bytes starting at the payload. The first 4 are the real payload; the next 12 are whatever the heap held next.
3. If sent after the handshake, the response is encrypted, so monitors see only its size, but the attacker reads it: "bird" plus a session ID and fragments of other secrets. Every repeat returns a different slice.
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
*Vulnerable (C), trimmed from OpenSSL 1.0.1f; the fix inserted two bounds checks between these lines. payload comes straight from the attacker; nothing compares it with the record length.*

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
*Fixed (C), from the OpenSSL commit (fix prepared by Adam Langley and Bodo Möller). Two bounds checks against `s->s3->rrec.length`, the number of bytes really received, make the later memcpy safe. The same fix went into the DTLS (Datagram TLS, TLS over UDP) code path.*

**Timeline and impact.** The bug entered OpenSSL in December 2011, shipped in 1.0.1 on 14 March 2012, and was fixed in 1.0.1g on 7 April 2014 ([OpenSSL advisory](https://www.openssl.org/news/secadv/20140407.txt)). It was found independently by Neel Mehta of Google Security and by engineers at Codenomicon, a Finnish security testing company; their site [heartbleed.com](https://heartbleed.com/) remains a clear explainer.

Leaked memory could contain passwords, session cookies and, worst, the server's **private key**. Cloudflare at first doubted keys were reachable and set up a deliberately vulnerable challenge server; Fedor Indutny, a software engineer, and Ilkka Mattila of NCSC-FI (the National Cyber Security Centre of Finland) [extracted its private key](https://blog.cloudflare.com/answering-the-critical-question-can-you-get-private-ssl-keys-using-heartbleed/) within about nine hours. That turned Heartbleed into a revocation and re-keying event for much of the web, and it is the scenario lesson 5 warned about: recorded traffic to servers using RSA key exchange became decryptable.

> **tip:** Defender view. **Prevent**: patch TLS libraries fast and track them in your inventory (appliances embed them too); compile out unused features (-DOPENSSL_NO_HEARTBEATS); fuzz parsers with malformed input, as Codenomicon's testing tools did. **Detect**: IDS rules can compare heartbeat request and response sizes; a small request answered by a huge response is the signature. **Respond**: patch, then new keys, revoke and reissue certificates, invalidate sessions, then ask users to change passwords.

**Quiz:** What single missing check caused Heartbleed?
A. A check that the peer's certificate was valid
B. A check that the payload length claimed in the heartbeat message was no larger than the data actually received
C. A check on the heartbeat message type
D. A check that encryption was enabled

*Answer:* B. A check that the payload length claimed in the heartbeat message was no larger than the data actually received. The code trusted an attacker-supplied length and copied that many bytes. Every length field from the network must be checked against the real buffer size before use.

**Quiz:** After patching OpenSSL, why did operators also have to replace their certificates' private keys?
A. The patch changed the key format
B. Certificates expired at the same time
C. The private key may already have leaked through heartbeat responses, and patching does not un-leak it; a new key (and revoking the old certificate) was the only safe assumption
D. Browsers required new keys for TLS 1.2

*Answer:* C. The private key may already have leaked through heartbeat responses, and patching does not un-leak it; a new key (and revoking the old certificate) was the only safe assumption. Exploitation left no trace in normal logs, so operators could not prove their key had not been read. Rekeying, not just reissuing, was required.

## Lesson 17: goto fail: one duplicated line that skipped the signature check

In February 2014 Apple shipped iOS 7.0.6 with a terse note that SecureTransport, its TLS library, "failed to validate the authenticity of the connection" (CVE-2014-1266). Adam Langley of Google published the cause the next day ([Apple's SSL/TLS bug](https://www.imperialviolet.org/2014/02/22/applebug.html)): two identical lines in a row.

The function checks the signature in an SSL 3.0 to TLS 1.1 **ServerKeyExchange** (TLS 1.2 used a different function): the server's signature, made with its certificate key, over the client random, server random and its ephemeral DH parameters (lesson 5). It is the link between the certificate and the key exchange, the TLS 1.2-era equivalent of CertificateVerify.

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
*Vulnerable and fixed versions from Apple's published Security source (tags Security-55471 and Security-55471.14): the patch simply deletes the duplicated line, so execution reaches sslRawVerify and its error is returned.*

Why the fix works: with one `goto fail`, control only jumps when a hash step actually fails; otherwise it falls through to `sslRawVerify`, and a forged signature produces a non-zero `err` that the caller treats as a failed handshake.

Langley noted it affected iOS before 7.0.6 and OS X before 10.9.2 and anything built on SecureTransport (Chrome and Firefox used their own TLS library, NSS, Mozilla's Network Security Services), and that an attacker could choose the cipher suite and version needed to reach this function. Pinning would not have helped, because the certificate chain was genuine. Langley also discussed the cures: the `-Wunreachable-code` warning in Clang (the C compiler of the LLVM project), which is not part of `-Wall`, review of every change, and tests that feed deliberately invalid handshakes. Langley found mandatory braces less convincing, since indentation can mislead with braces too. Langley put up a test server on port 1266 (the CVE number) that sent valid certificates but signed with the wrong key.

**A sibling from the crypto course: CurveBall** (CVE-2020-0601). Windows CryptoAPI matched a certificate's root by public key without checking the curve parameters, so an attacker could pick a generator for which they knew a private key and "own" a trusted root. Same lesson as goto fail: every input to a signature check must be verified, and a check that silently does not run is worse than no check, because everyone believes it ran.

> **tip:** Defender view. **Prevent**: compiler warnings for unreachable code, mandatory braces, negative tests (a handshake signed with the wrong key must fail) in the TLS stack's CI, such as a test suite of known-bad handshakes. **Detect**: you cannot see this on the wire, since the handshake looks normal; test clients against servers that misbehave on purpose. **Respond**: patch every platform, including the ones that update slowly (Macs stayed unpatched for days after iOS was fixed).

**Quiz:** Why did certificate pinning not protect against goto fail?
A. Pins were stored in the wrong format
B. Pinning only works on Android
C. goto fail disabled pinning
D. The attacker presented the site's genuine certificate chain, which matched any pin; the broken part was the check that the handshake was signed by that certificate's key

*Answer:* D. The attacker presented the site's genuine certificate chain, which matched any pin; the broken part was the check that the handshake was signed by that certificate's key. Pinning checks which keys appear in the chain. goto fail let the attacker show the real chain while proving nothing about possessing its key.

**Quiz:** Which change, applied alone, would have prevented this bug from shipping?
A. A test that connects to a server signing its key exchange with the wrong key and expects the handshake to fail
B. Switching from SHA-1 to SHA-256
C. Using longer RSA keys
D. Enabling OCSP

*Answer:* A. A test that connects to a server signing its key exchange with the wrong key and expects the handshake to fail. The code passed every test with valid servers because valid signatures and skipped checks look the same. Only a negative test (bad input must be rejected) exposes a check that never runs.

## Lesson 18: Post-quantum key exchange: ML-KEM hybrids in TLS

Every key exchange in this course (finite-field DH, X25519, P-256) and RSA rests on problems that a large enough quantum computer could solve efficiently. Nobody has such a machine yet; the Chrome team [wrote in 2023](https://blog.chromium.org/2023/08/protecting-chrome-traffic-with-hybrid.html) that it might arrive in "5, 10, possibly even 50 years". So why change TLS now?

**Harvest now, decrypt later**: an adversary records encrypted traffic today and decrypts it once the capability exists. The symmetric ciphers protecting the data are considered safe against quantum attacks; the way their keys are agreed is not. Data that must stay secret for a decade is already exposed if its key exchange can be broken in a decade. Authentication is less urgent in this sense: a forged signature is only useful during a live handshake, so it has to be broken at the time of the connection, not years later.

The replacement for the key exchange is a **KEM** (key encapsulation mechanism). Instead of both sides contributing a public value, as in DH, one side publishes an *encapsulation key*; the other side runs *Encaps* on it, producing a shared secret plus a *ciphertext*; the first side runs *Decaps* on the ciphertext to recover the same secret.

NIST (the US National Institute of Standards and Technology) standardised **ML-KEM** (Module-Lattice-Based Key-Encapsulation Mechanism) in FIPS 203 in August 2024. Its security rests on the Module Learning With Errors problem, believed hard even for quantum computers. It is the standardised form of the earlier Kyber design, which Chrome had already tested. There are three parameter sets, ML-KEM-512, -768 and -1024, in increasing strength.

Signatures have to move too, on a deadline: [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) (final, October 2026) deprecates RSA, finite-field DH and ECC after 2030 and disallows them after 2035, so certificate chains need post-quantum signatures such as ML-DSA (FIPS 204).

**Animation: Hybrid key exchange X25519MLKEM768 in the TLS 1.3 handshake**
1. ClientHello's key_share for group X25519MLKEM768 (code point 0x11EC) is an ML-KEM-768 encapsulation key (1184 bytes) followed by an X25519 public key (32 bytes): 1216 bytes.
2. The server runs ML-KEM Encaps on the client's key, getting a 32-byte secret and a 1088-byte ciphertext, and does a normal X25519 with its own fresh key.
3. ServerHello's key_share: the ML-KEM ciphertext plus the server's X25519 public key, 1120 bytes in total.
4. The client runs Decaps and X25519. Both sides now hold the ML-KEM secret and the X25519 secret; concatenated (64 bytes) they are the input to HKDF-Extract that produces the Handshake Secret.
5. Everything after that is the unchanged TLS 1.3 handshake: EncryptedExtensions, Certificate, a classical CertificateVerify signature, Finished.

Why **hybrid** rather than ML-KEM alone? Post-quantum algorithms are young; the Chrome team noted that in 2022 and 2023 several leading candidate algorithms were broken on ordinary hardware. A hybrid combines a traditional and a post-quantum exchange so the result stays secure as long as **either** holds ([RFC 9954](https://www.rfc-editor.org/rfc/rfc9954), July 2026). [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024) (August 2026) defines the groups X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024.

Chrome moved from the draft Kyber hybrid to ML-KEM in Chrome 131 ([announcement](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html)), and the openssl and Python outputs earlier in this course show example.com negotiating X25519MLKEM768 today. The cost is size: the ClientHello grows by over a kilobyte, and the Chrome team [reported in 2023](https://blog.chromium.org/2023/08/protecting-chrome-traffic-with-hybrid.html) that its earlier post-quantum experiments had found some middleboxes that broke on larger ClientHellos because of hard-coded size limits.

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
*Real output from OpenSSL 4.1. -groups restricts what the client offers; if the server did not support the hybrid, this handshake would fail instead of silently falling back.*

> **tip:** Defender view. **Prevent**: enable hybrid groups on servers and load balancers (OpenSSL and Google's BoringSSL both implement X25519MLKEM768) and inventory where long-lived secrets cross TLS. **Detect**: log the negotiated group per connection, as you log version and cipher, to measure how much traffic is protected. **Respond**: if middleboxes reject large ClientHellos, fix or replace them rather than disabling the post-quantum group fleet-wide.

**Practice legally.** Everything in this course can be explored on systems you own or on services built for testing:

- [badssl.com](https://badssl.com/): public endpoints with expired, self-signed, wrong-host and other broken certificates; point your own client code at them and confirm each one fails.
- [Let's Encrypt staging](https://letsencrypt.org/docs/staging-environment/): run an ACME client against the staging CA for a domain you own, with generous rate limits and certificates no browser trusts.
- [crt.sh](https://crt.sh/): look up the CT history of your own domains and set up monitoring.
- [CryptoHack](https://cryptohack.org/): free cryptography challenges, including a Crypto on the Web category.
- [testssl.sh](https://testssl.sh/) and the [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/): scan your own servers and generate a modern configuration.

Only scan or test servers you own or have written permission to test.

**Quiz:** Why does TLS use a hybrid (X25519 plus ML-KEM) instead of ML-KEM alone?
A. ML-KEM cannot produce a 32-byte secret
B. Because X25519 is quantum-safe
C. So the connection stays secure if either algorithm holds: against quantum attackers via ML-KEM, and against a future classical break of the young ML-KEM via X25519
D. To make the ClientHello smaller

*Answer:* C. So the connection stays secure if either algorithm holds: against quantum attackers via ML-KEM, and against a future classical break of the young ML-KEM via X25519. Hybrids hedge both risks. The combined secret feeds the key schedule, so an attacker must break both components to recover the keys.

**Quiz:** A government agency records your TLS 1.3 traffic today, protected by plain X25519. Which threat does that create?
A. None, because TLS 1.3 has forward secrecy
B. A future quantum computer could solve X25519's discrete logarithm from the recorded key shares and decrypt the traffic (harvest now, decrypt later)
C. Only that your certificate could be forged today
D. Only metadata exposure

*Answer:* B. A future quantum computer could solve X25519's discrete logarithm from the recorded key shares and decrypt the traffic (harvest now, decrypt later). Forward secrecy protects against later theft of long-term keys, not against breaking the ephemeral exchange itself. A quantum attacker breaks the recorded key shares directly, which is exactly what the hybrid prevents.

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
