# Secure network protocols: IPsec, WireGuard, SSH, RADIUS and friends

Learn how IPsec, IKEv2, WireGuard, SSH, RADIUS, TACACS+, SNMPv3, NTS, S/MIME and OpenPGP protect traffic. Then see how the Terrapin, Blast-RADIUS, TunnelVision and EFAIL attacks broke them.

Security · Core · 17 lessons · about 210 minutes · https://devdump.katkode.com/courses/secure-network-protocols-vpn

Why it matters: Security+ (secure protocols), CISSP Domain 4 and CCNA Security all expect IPsec/IKE and VPN choices; 'ipsec' has 0 hits and WireGuard 1 in the existing 38.

Prerequisites: [TLS and PKI in practice](https://devdump.katkode.com/courses/tls-pki.md), [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md)

## What you will learn

- Explain IPsec security associations, ESP and AH, transport and tunnel mode, and the ESP anti-replay window
- Trace an IKEv2 exchange, and find weak IPsec configurations such as aggressive mode, group PSKs and NULL
- Explain WireGuard's cryptokey routing and Noise IK handshake, and configure allowed IPs safely
- Explain the SSH transport layer, and how Terrapin and the Erlang/OTP bug abused sequence numbers and states
- Compute RADIUS authenticators, and explain how Blast-RADIUS forged an Accept and how Message-Authenticator stops it
- Choose secure settings for SNMPv3, NTP with NTS, S/MIME and OpenPGP, and explain EFAIL
- Explain how DHCP option 121 leaks VPN traffic, and test and audit VPNs, including a post-quantum plan

## Lesson 1: Secure channels at every layer: what each protocol protects

Most network protocols from the 1980s and 1990s sent everything in the clear, without encryption. Examples are telnet and rlogin for remote login, SNMP for managing routers, and plain NTP for setting clocks. Anyone on the path could read and change their traffic. This course is about their secure replacements. It is also about the places where those replacements still break.

Tiny example: you sit in a cafe and type an administrator password into the login prompt of a router. The protocol at each hop decides whether that password stays safe. The hops are the Wi-Fi, the internet, the router, and the link from the router to the server that checks passwords.

The protocols in this course sit at different layers, so they protect different things:

- **IPsec** (Internet Protocol Security) and **WireGuard** protect whole IP packets between two machines or networks. This is a VPN tunnel.
- **TLS** (from the prerequisite course) and **SSH** protect one connection between two programs. In the words of [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251), SSH (Secure Shell) is a protocol "for secure remote login and other secure network services over an insecure network". SSH gives much more security than older tools such as telnet and rlogin.
- **RADIUS** and **TACACS+** carry login decisions from network devices to a central server.
- **SNMPv3** manages devices. **NTS** secures the clock.
- **S/MIME** and **OpenPGP** protect an email message itself, wherever it is stored.

**Animation: One path, many protections**
1. No protection: anyone on the cafe Wi-Fi or on the internet path can read and change every packet between the laptop and the office.
2. A VPN (IPsec or WireGuard) wraps every packet from the laptop to the VPN gateway. Past the gateway, inside the office, packets travel as they were before.
3. SSH or TLS protects one connection end to end, from the program on the laptop to the program on the server, including the stretch inside the office.
4. S/MIME or OpenPGP protects the message object. It stays encrypted while it sits on the mail server, which channel security alone does not give you.
5. The management plane: the router asks a RADIUS or TACACS+ server whether an admin login is allowed, is managed over SNMPv3, and sets its clock with NTP or NTS.

Two kinds of protection run through the whole course:

- **Channel security** protects data while the data moves between two endpoints. Examples are IPsec, WireGuard, TLS, SSH, RADIUS over TLS and NTS. At the far endpoint, the data is plaintext again.
- **Object security** protects the data item itself. S/MIME and OpenPGP encrypt and sign the email, so the mail servers that store it never see the content.

Every protocol here also has the same three jobs that TLS has:

1. Agree on keys, usually with Diffie-Hellman.
2. Authenticate the other side with certificates, public keys or a pre-shared key.
3. Protect each message with authenticated encryption and a counter against replay.

Most attacks in this course break one of those three jobs.

> **key:** Ask two questions of any secure protocol. Between which two points does the protection start and stop? What happens to the data outside those points? A VPN stops at the gateway. SSH stops at the server process. S/MIME never stops while the message stays encrypted.

Well-known ports help you recognise these protocols in firewall rules and packet captures. Each number below comes from the RFC of the protocol:

- SSH: TCP 22.
- IKE (the key exchange for IPsec): UDP 500. IKE uses UDP 4500 when NAT (network address translation: a router rewrites the addresses in packets) is in the path.
- RADIUS: UDP 1812 (authentication) and 1813 (accounting). RADIUS over TLS: TCP 2083.
- TACACS+: TCP 49, and TCP 300 for TACACS+ over TLS.
- SNMP: UDP 161 (agents) and 162 (notifications). NTP: UDP 123. NTS key establishment: TCP 4460.

WireGuard has no fixed port. Each interface listens on the UDP port that its configuration names.

The same pattern, a secure replacement for a cleartext original, appears again in protocols that this course does not cover in depth:

- SFTP (file transfer over SSH) or FTPS (FTP over TLS) instead of FTP.
- LDAPS (LDAP over TLS, TCP 636) instead of LDAP.
- SRTP (Secure Real-time Transport Protocol) for voice and video.
- IMAP, POP3 and SMTP over TLS for mail.

**Quiz:** A company encrypts all staff email with S/MIME. An attacker steals a backup of the mail server's disk. What can the attacker read?
A. Everything, because the server stored the messages after TLS decrypted them
B. The headers such as sender, recipients and subject, but not the encrypted message bodies
C. Nothing at all, because S/MIME also encrypts the headers and the subject line
D. Only messages sent in the last 24 hours, because older keys rotate

*Answer:* B. The headers such as sender, recipients and subject, but not the encrypted message bodies. S/MIME is object security. The body stays encrypted at rest, so a disk backup does not reveal it. The mail system needs some headers for delivery: From, To, and usually the Subject. These headers are outside the encrypted part, so they leak. With TLS alone, the backup would expose every message, because TLS protects messages only in transit.

**Quiz:** An employee connects to the office through a VPN and then opens an old telnet session to a router inside the office. Who can read the telnet password?
A. Nobody, because the VPN encrypts the whole session end to end
B. Only the VPN provider, which can see inside the tunnel
C. Anyone who can capture traffic on the office network between the VPN gateway and the router
D. Nobody, because telnet hashes passwords before sending them

*Answer:* C. Anyone who can capture traffic on the office network between the VPN gateway and the router. The VPN protects only the stretch from the laptop to the gateway. After the gateway, the telnet packets travel in the clear across the office network. SSH would protect the session all the way to the router. Telnet sends the password as typed. It does not hash the password.

## Lesson 2: IPsec building blocks: SAs, SPIs, ESP, AH and two modes

IPsec adds security to IP itself. So every application on a machine gets protection without any change to the application. NIST's [Guide to IPsec VPNs (SP 800-77 Rev. 1)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-77r1.pdf) calls IPsec "a widely used network layer security control". The architecture is [RFC 4301](https://www.rfc-editor.org/rfc/rfc4301).

Tiny example: two offices, Paris (192.0.2.1) and Lyon (198.51.100.1), have the internal networks 10.1.0.0/16 and 10.2.0.0/16. They want these networks to talk over the internet as if they shared one private network. A security gateway at each office will encrypt every packet that crosses between the two ranges.

The unit of IPsec is the **security association** (SA). RFC 4301 defines an SA as "a simplex 'connection' that affords security services to the traffic carried by it". *Simplex* means one direction only. So Paris and Lyon need a pair of SAs, one for each direction. An SA holds the algorithms, keys, sequence counter and lifetime.

A 32-bit **SPI** names each SA. SPI means Security Parameters Index: the index that the receiver uses to look up the parameters. The receiver chooses the SPI. The SPI travels in every packet, so the receiver knows which keys to use.

Three databases decide what happens:

- **SPD** (Security Policy Database): for each packet, PROTECT, BYPASS or DISCARD.
- **SAD** (Security Association Database): the live SAs and their keys.
- **PAD** (Peer Authorization Database): which peers may claim which identities.

IPsec has two packet formats:

- **ESP** (Encapsulating Security Payload, IP protocol 50) encapsulates (wraps) the payload and encrypts it. ESP also adds an **ICV** (Integrity Check Value, a MAC over the packet). See [RFC 4303](https://www.rfc-editor.org/rfc/rfc4303).
- **AH** (Authentication Header, IP protocol 51) gives integrity only, with no encryption. AH also covers "as much of the IP header as possible". That coverage breaks when NAT rewrites addresses.

NIST discourages AH. When you want integrity without secrecy, use ESP with NULL encryption or with AES-GMAC instead. In practice, IPsec means ESP.

Each format runs in one of two **modes**:

- **Transport mode** protects the payload of the original packet. The original IP header stays outside. Two hosts use transport mode between them.
- **Tunnel mode** wraps the entire original packet, header included, inside a new IP packet between the gateways. VPNs such as Paris to Lyon use tunnel mode.

**Animation: Where ESP goes in each mode**
1. The original packet from 10.1.0.5 in Paris to 10.2.0.9 in Lyon: an IP header, a TCP header and data.
2. Transport mode: the ESP header goes after the original IP header. TCP and data are encrypted; an ESP trailer (padding, next header) and the ICV follow. The original addresses stay visible.
3. Tunnel mode: a new outer IP header from gateway 192.0.2.1 to 198.51.100.1, then ESP, then the whole original packet encrypted. Internal addresses are hidden.
4. ESP's ICV covers the ESP header (SPI, sequence number) through the trailer, not the outer IP header. So ESP can cross NAT (wrapped in UDP); RFC 3948 calls AH "inherently incompatible with NAT".
5. AH in transport mode for comparison: no encryption at all, but the integrity check reaches into the outer IP header's fixed fields, so a NAT that rewrites an address breaks it.

The SPD is the part that people most often get wrong, so follow one packet through the Paris gateway. Its SPD might say:

1. From 10.1.0.0/16 to 10.2.0.0/16: **PROTECT** with ESP tunnel mode to 198.51.100.1.
2. IKE traffic to and from 198.51.100.1 on UDP 500 and 4500: **BYPASS**. IKE traffic must flow before any SA exists.
3. Everything else from 10.1.0.0/16 to the internet: whatever the company's policy says, often BYPASS to the normal firewall.

A packet from 10.1.0.5 to 10.2.0.9 matches rule 1. The gateway looks in the SAD for an SA for that rule. If there is none yet, the gateway asks IKE (next lessons) to create one, then encrypts. Sometimes a policy says PROTECT but has no working SA. Then the gateway drops the packet and does not send it in the clear. That is the safe failure.

> **warn:** A common misconception: tunnel mode is not more encrypted than transport mode. Both modes use the same ESP encryption. Tunnel mode also hides the inner addresses and lets a gateway protect traffic for a whole network. Transport mode is for two hosts that protect their own traffic.

**Quiz:** Paris's gateway receives an ESP packet. Which field tells the gateway which keys to decrypt with?
A. The SPI in the ESP header, which names one security association that the gateway created
B. The source IP address of the outer header
C. The TCP destination port inside the packet
D. The ICV at the end of the packet

*Answer:* A. The SPI in the ESP header, which names one security association that the gateway created. The receiver picked the SPI when the two sides set up the SA. The receiver looks up the SPI in its SAD. The outer source address can change (NAT, roaming), and the TCP port is inside the encryption. So the receiver cannot use either one to find the keys. The receiver checks the ICV with the keys after it finds them.

**Quiz:** A site wants integrity protection only, without encryption, for traffic that crosses a NAT router. What does NIST SP 800-77 recommend?
A. AH in tunnel mode, because AH is designed for integrity
B. AH plus ESP with NULL encryption, for two layers of integrity
C. No IPsec, because integrity without encryption is pointless
D. ESP with NULL encryption and an integrity algorithm, or ESP with AES-GMAC

*Answer:* D. ESP with NULL encryption and an integrity algorithm, or ESP with AES-GMAC. NIST discourages AH. When encryption is not wanted, NIST recommends ESP with NULL encryption (plus an integrity algorithm) or AES-GMAC. ESP's integrity check does not cover the outer IP header, so a NAT that rewrites addresses does not break the check. The combined AH+ESP mode is no longer recommended.

## Lesson 3: ESP up close: sequence numbers and the anti-replay window

Encryption and an ICV stop an attacker from reading or changing a packet. They do not stop the attacker from recording a valid packet and sending it again later. A replayed "transfer 100 euros" packet is still perfectly encrypted and authenticated.

ESP's answer is a 32-bit **sequence number** in every packet. RFC 4303 sets the rules. The sender's counter starts at 0 for a new SA, so the first packet carries 1. The counter goes up by one for every packet. The receiver remembers which numbers it has already accepted.

Packets on the internet can arrive out of order. So the receiver cannot demand "the next number". Instead, the receiver keeps a **sliding window**. The right edge is the highest sequence number that the receiver has validated so far. The window covers the last W numbers below the right edge. The rules from RFC 4303 section 3.4.3:

1. A number left of the window (too old): drop.
2. A number inside the window that the receiver already saw: drop as a replay.
3. Otherwise (inside and new, or right of the window): check the ICV first. Only a valid ICV lets the receiver move the window and mark the number as seen.

A receiver MUST support a window of at least 32 packets. The recommended default is 64. The order in rule 3 matters. Suppose the window moved before the ICV check. Then a forged packet with a huge sequence number would push the window forward and make every genuine packet look old.

```
# ESP anti-replay check (RFC 4303 section 3.4.3), toy window of 8.
# Real receivers use 64 by default (32 is the minimum).
W = 8
top = 0            # highest validated sequence number so far
seen = set()       # validated numbers inside the window

def receive(seq, icv_ok=True):
    global top
    if seq <= top - W:
        return "drop: left of window"
    if seq in seen:
        return "drop: replay"
    if not icv_ok:                     # integrity checked BEFORE
        return "drop: bad ICV"         # the window is updated
    seen.add(seq)
    top = max(top, seq)
    seen.intersection_update(range(top - W + 1, top + 1))
    return "accept"

for seq, ok in [(1, True), (2, True), (5, True), (3, True),
                (5, True), (12, True), (4, True), (13, False), (13, True)]:
    print(f"seq {seq:>2}: {receive(seq, ok):<22} window {max(1, top-W+1)}..{top}")
```
*A toy receiver with a window of 8, following the RFC 4303 rules. The last two lines test a forged packet (bad ICV) and then the genuine packet with the same number.*

```
seq  1: accept                 window 1..1
seq  2: accept                 window 1..2
seq  5: accept                 window 1..5
seq  3: accept                 window 1..5
seq  5: drop: replay           window 1..5
seq 12: accept                 window 5..12
seq  4: drop: left of window   window 5..12
seq 13: drop: bad ICV          window 5..12
seq 13: accept                 window 6..13
```
*Output when run (Python 3.15).*

**Animation: The receive window, packet by packet (window of 8)**
1. Packets 1, 2 and 5 arrive and pass the ICV check. The right edge is 5. Packets 3 and 4 have not arrived yet, which is normal on the internet.
2. Packet 3 arrives late but inside the window and unseen: accepted. Then a second copy of 5 arrives: already marked, so it is dropped as a replay.
3. Packet 12 arrives with a valid ICV. The right edge jumps to 12, so the window now covers 5 to 12. Numbers 1 to 4 have fallen off the left.
4. Packet 4 finally arrives. It is left of the window, so it is dropped even though it was never seen. Too-late packets are lost; the upper layer (TCP) retransmits.
5. A forged packet claims number 13. Its ICV fails, so it is dropped and the window does NOT move. Then the genuine 13 arrives, passes, and the window slides to 6 to 13.

**Predict:** You can configure ESP with encryption but no integrity. RFC 4303 calls this setup "confidentiality-only" and makes it a MAY. Predict: can such an SA have anti-replay protection?

*Answer:* No. RFC 4303 says anti-replay "MUST NOT be enabled unless the ESP integrity service also is enabled for the SA, because otherwise the Sequence Number field has not been integrity protected." Without an ICV, an attacker can rewrite the sequence number of a recorded packet to any fresh value. The receiver cannot detect the change. That is one reason why confidentiality-only ESP is a configuration trap. The lesson after next returns to this trap.

**Extended sequence numbers.** A 32-bit counter allows about 4.3 billion packets per SA. A fast link reaches that number in minutes. The counter must never wrap under one key. **ESN** (Extended Sequence Numbers) uses a 64-bit counter but sends only the low 32 bits. Both sides track the high half.

In any case, IKE rekeys the SA (gives the SA new keys) well before the counter or the configured lifetime runs out.

**Defender view.** RFC 4303 calls a failed ICV check "an auditable event". The log entry should include the SPI, time, source and destination address and sequence number. A burst of ICV failures or replay drops on one SA points to one of three causes: corrupted links, a misbehaving peer, or someone who injects packets. Check the IPsec counters and logs on your gateway for such bursts.

**Quiz:** A receiver has validated up to sequence number 200 with a window of 64. If its ICV is valid, which arriving packet does the receiver accept?
A. Sequence 130, never seen before
B. Sequence 150, already received once
C. Sequence 180, never seen before
D. Sequence 136, already received once

*Answer:* C. Sequence 180, never seen before. With a window of 64 and a right edge of 200, the window covers 137 to 200. 180 is inside and new, so the receiver accepts it. 130 and 136 are left of the window (too old). 150 is a replay.

**Quiz:** Why must the receiver check the ICV before moving the window?
A. Because checking the ICV is faster than updating the window
B. Otherwise a forged packet with a very high sequence number could move the window and make the receiver reject genuine packets as too old
C. Because the ICV contains the window size
D. It does not matter; RFC 4303 lets implementations choose either order

*Answer:* B. Otherwise a forged packet with a very high sequence number could move the window and make the receiver reject genuine packets as too old. If the window moves on an unverified packet, anyone can advance the window. RFC 4303 states that the receiver updates the receive window only if the integrity verification succeeds.

## Lesson 4: IKEv2: four messages to build the keys and the first tunnel

ESP needs keys, SPIs and agreed algorithms before the first packet. You can type them in by hand ("manual keying"), but then the keys never rotate and you get no forward secrecy. **IKE** (Internet Key Exchange) negotiates all of these values automatically. The current version, **IKEv2**, is [RFC 7296](https://www.rfc-editor.org/rfc/rfc7296). NIST recommends IKEv2 and lists IKEv1 as legacy.

Tiny example: the Lyon gateway (the initiator) wants to protect traffic to Paris (the responder). IKE builds two kinds of SA:

- one **IKE SA**, a protected control channel between the two gateways;
- one or more **Child SAs**, the ESP SA pairs that carry the actual traffic.

IKE runs over UDP port 500. Every IKE exchange is a request and a response.

**IKE_SA_INIT** (messages 1 and 2) travels in the clear. The initiator sends `SAi1` (the algorithms it supports), `KEi` (its Diffie-Hellman public value) and `Ni` (a random nonce). The responder picks one algorithm set (`SAr1`) and sends its own `KEr` and `Nr`.

Both sides now compute the same Diffie-Hellman secret. From that secret, they compute a value that RFC 7296 calls **SKEYSEED**. All keys derive from SKEYSEED:

- `SK_e` (encryption) and `SK_a` (integrity) for each direction of the IKE SA;
- `SK_d`, used only to derive keys for Child SAs;
- `SK_pi` and `SK_pr`, used only when the peers compute the AUTH payloads.

**IKE_AUTH** (messages 3 and 4) is encrypted and integrity protected inside `SK{...}`. Each side sends:

- its identity (`IDi`, `IDr`);
- optionally, a certificate;
- an `AUTH` payload. AUTH proves that the side knows its private key or the pre-shared key. AUTH also binds that proof to the earlier messages.

The initiator also proposes the first Child SA (`SAi2`) and the **traffic selectors** `TSi` and `TSr`. The traffic selectors say which address ranges and ports this tunnel carries.

```
Initiator                                    Responder
HDR, SAi1, KEi, Ni                      -->
                                        <--  HDR, SAr1, KEr, Nr, [CERTREQ]
   (both compute SKEYSEED, then SK_d, SK_ai/SK_ar, SK_ei/SK_er)
HDR, SK {IDi, [CERT,] [CERTREQ,] [IDr,]
         AUTH, SAi2, TSi, TSr}          -->
                                        <--  HDR, SK {IDr, [CERT,] AUTH,
                                                      SAr2, TSi, TSr}
   (IKE SA and the first Child SA, an ESP pair, now exist)
```
*The initial exchanges, as RFC 7296 section 1.2 writes them. HDR carries both SPIs and a message ID. SK {...} means encrypted and integrity protected with keys from SKEYSEED. Brackets mark optional payloads.*

**Animation: IKE_SA_INIT, a cookie under load, then IKE_AUTH**
1. Message 1 in the clear: proposals, a Diffie-Hellman public value and a nonce. The responder's SPI field is still zero.
2. Under load (many half-open IKE SAs) the responder keeps no state and returns a COOKIE derived from a secret and the initiator's address. A spoofed source never receives it.
3. The real initiator repeats message 1 with the cookie first, proving it can receive packets at its claimed address.
4. Message 2: the chosen algorithms, the responder's Diffie-Hellman value and nonce. Both sides can now compute SKEYSEED and the keys.
5. Message 3, encrypted: the initiator's identity, AUTH proof, the first Child SA proposal and traffic selectors. A passive eavesdropper cannot see the identities.
6. Message 4, encrypted: the responder's identity and AUTH. If the initiator's AUTH had failed, this would instead carry only AUTHENTICATION_FAILED.
7. ESP traffic now flows on the new Child SA. Later, CREATE_CHILD_SA exchanges rekey or add Child SAs, and INFORMATIONAL exchanges delete SAs and check liveness.

**Cookies against floods.** IKE_SA_INIT forces the responder to do Diffie-Hellman work for anyone who asks. A half-open IKE SA is an exchange that started but did not finish. RFC 7296 gives the rule. When a responder sees many half-open IKE SAs, it SHOULD answer with a COOKIE notification (1 to 64 octets) and keep no state. The initiator must then resend with the cookie.

The SYN cookies of the prerequisite course use the same idea. The client must prove that it can receive at its address before the server spends resources.

**NAT.** ESP has no ports, so home routers that do NAT cannot track ESP. IKEv2 detects NAT during IKE_SA_INIT. Then IKE moves to UDP port 4500, and the peers wrap ESP packets in UDP too ([RFC 3948](https://www.rfc-editor.org/rfc/rfc3948)). So the ESP packets look like ordinary UDP to the NAT.

**Lifetimes.** The peers rekey SAs with CREATE_CHILD_SA. NIST SP 800-77 notes a common default of 24 hours for IKE SAs and 8 hours for IPsec SAs. NIST also says that the lifetimes of the two peers must be compatible.

> **key:** IKE_SA_INIT agrees on keys but proves nothing about who is on the other end. A man-in-the-middle (an attacker who sits between the two peers) could complete IKE_SA_INIT. Authentication happens only in IKE_AUTH, where AUTH binds the credential of each peer to the earlier messages. If AUTH is weak (a guessable pre-shared key), the whole tunnel is weak, however strong the Diffie-Hellman group is.

**Quiz:** A responder receives thousands of IKE_SA_INIT requests per second from spoofed source addresses. Which mechanism lets the responder avoid the Diffie-Hellman work for these requests?
A. The anti-replay window on the Child SA
B. Traffic selectors in IKE_AUTH
C. Switching IKE to UDP port 4500
D. Returning a COOKIE notification and processing only requests that echo it back

*Answer:* D. Returning a COOKIE notification and processing only requests that echo it back. The responder computes the cookie from its own secret and the initiator's address. So only an initiator that really receives packets at that address can echo the cookie. The anti-replay window protects ESP data. Traffic selectors define what a tunnel carries. Port 4500 is for NAT traversal.

**Quiz:** At which point can both IKEv2 peers compute the encryption keys for the IKE SA?
A. After message 2, once both Diffie-Hellman values and nonces have been exchanged
B. After message 4, once both AUTH payloads have been verified
C. Before message 1, from the pre-shared key alone
D. Only after the first ESP packet arrives

*Answer:* A. After message 2, once both Diffie-Hellman values and nonces have been exchanged. SKEYSEED depends on the Diffie-Hellman secret and both nonces. Both peers know all of these values after IKE_SA_INIT. That is why messages 3 and 4 can already be encrypted. Authentication comes later, in IKE_AUTH.

## Lesson 5: IPsec traps: weak PSKs, aggressive mode, NULL and old algorithms

IPsec's cryptography is sound. Most real weaknesses are configuration choices that the standards still allow for compatibility. NIST SP 800-77 Rev. 1 (2020) sorts the options into recommended and legacy:

- **Recommended:** IKEv2; AES-GCM, AES-CTR, AES-CBC or AES-CCM; HMAC-SHA-256 or stronger; Diffie-Hellman groups 14 to 21; RSA, DSA or ECDSA keys with 128-bit security strength.
- **Legacy:** IKEv1, its aggressive mode, Triple DES, HMAC-SHA-1.

IKE gives a number to each set of Diffie-Hellman parameters. Groups 14 to 18 are finite-field groups of 2048 to 8192 bits. Groups 19, 20 and 21 are the elliptic curves P-256, P-384 and P-521, and they are the preferred ones.

Group 22 "is not a NIST-approved option because it provides less than 112 bits of security". For ESP, [RFC 8221](https://www.rfc-editor.org/rfc/rfc8221) says DES MUST NOT be used and 3DES SHOULD NOT. AES-GCM MUST be implemented, and ChaCha20-Poly1305 SHOULD be.

**Trap 1: a weak pre-shared key.** With PSK authentication, IKEv2 computes the AUTH value like this (RFC 7296 section 2.15):

`AUTH = prf(prf(PSK, "Key Pad for IKEv2"), signed octets)`

Here *prf* is the negotiated pseudorandom function, for example HMAC-SHA-256. The signed octets are values from the exchange.

Anyone who takes part in an exchange knows its keys. With those keys and one AUTH value, they can test PSK guesses offline, at full speed, with no lockout. NIST: "PSKs are often derived from dictionary words and are less than 32 characters long. Such insecure deployments are vulnerable to offline dictionary attacks." A good PSK "is pseudorandomly created and has at least 128 bits of entropy".

**Trap 2: one PSK for everyone.** Some sites give all remote-access clients one shared group PSK. Any holder of that group PSK can impersonate any client or the VPN server itself. NIST says group PSKs are "strongly discouraged". Use certificates or EAP (Extensible Authentication Protocol) for remote users.

```
import hmac, hashlib, math, secrets

def prf(key, data):                     # PRF negotiated in IKE_SA_INIT,
    return hmac.new(key, data, hashlib.sha256).digest()  # here HMAC-SHA-256

def ikev2_psk_auth(psk, signed_octets):
    # RFC 7296 section 2.15
    return prf(prf(psk, b"Key Pad for IKEv2"), signed_octets)

# signed_octets = the peer's first message + the other side's nonce
# + a MAC of its identity: all things a peer in the exchange can see.
signed = b"<IKE_SA_INIT message>" + b"<Nr>" + b"<prf(SK_pi, IDi')>"
print(ikev2_psk_auth(b"Summer2024!", signed).hex()[:32], "...")

# The only unknown is the PSK, so its entropy is the whole defence.
words = 20_000            # a modest wordlist
weak = math.log2(words * 10_000 * 32)   # word + 4 digits + 1 symbol
strong = 8 * len(secrets.token_bytes(32))
print(f"word+digits+symbol PSK: about {weak:.0f} bits")
print(f"32 random bytes:        {strong} bits")
print("NIST SP 800-77r1: a good PSK has at least 128 bits of entropy")
```
*The AUTH formula, plus the entropy arithmetic that decides whether offline guessing is hopeless or trivial. The wordlist size is a simplified model, not a measurement.*

```
cbbc769e2050cd63bfa015e79eca2983 ...
word+digits+symbol PSK: about 33 bits
32 random bytes:        256 bits
NIST SP 800-77r1: a good PSK has at least 128 bits of entropy
```
*Output when run (Python 3.15).*

**Trap 3: IKEv1 aggressive mode.** IKEv1 ([RFC 2409](https://www.rfc-editor.org/rfc/rfc2409), 1998) had two phase 1 exchanges (the exchanges that build the first protected channel). Main mode takes six messages and encrypts the identities and hashes. Aggressive mode takes three messages.

In aggressive mode, the first message of the initiator already carries its identity. The reply of the responder carries its identity and `HASH_R`, the proof derived from the pre-shared key. That reply is **not encrypted**. RFC 2409 says plainly that "the second message authenticates the responder". This happens before the initiator has proved anything.

So aggressive mode with a PSK gives the exact value that Trap 1 needs to anyone who asks. NIST says that if a site uses IKEv1 at all, aggressive mode "should be avoided because it provides much weaker security compared to the main mode".

**Animation: Who receives a value derived from the PSK?**
1. IKEv1 aggressive mode, message 1: anyone on the internet sends proposals, a Diffie-Hellman value, a nonce and a claimed identity. Nothing is proven yet.
2. Message 2, unencrypted: the gateway answers with its identity and HASH_R, a value computed with the PSK over values the requester now knows.
3. The requester never sends message 3. It walks away with HASH_R and can test PSK guesses offline; the gateway sees only one abandoned exchange.
4. IKEv2 for contrast: IKE_SA_INIT reveals only algorithms, Diffie-Hellman values and nonces. No value derived from the PSK.
5. To get the gateway's AUTH, the requester must first send a valid AUTH of its own. With a wrong PSK the gateway returns only an encrypted AUTHENTICATION_FAILED.

> **warn:** IKEv2 does not make a weak PSK safe. Suppose a client connects to a rogue gateway, for example on hostile Wi-Fi with a spoofed address. The client completes IKE_SA_INIT with the rogue and sends its own AUTH to the rogue. RFC 7296 states that dictionary attacks on user-chosen PSKs "are not prevented in this authentication method". The fix is strong random PSKs, or certificates.

**Trap 4: NULL.** ESP has a NULL encryption algorithm (for integrity-only use) and a NULL integrity algorithm. RFC 4303 allows either one to be NULL but says "they MUST NOT both be NULL". A policy with encryption but NULL integrity loses anti-replay. That policy also lets an attacker flip bits in the ciphertext.

NULL *authentication* in IKE is a separate setting. It means no peer authentication at all, so it protects only against passive eavesdroppers. NIST says that for small deployments, NULL authentication "should never be used".

**Case: Juniper ScreenOS, December 2015.** During an internal code review, Juniper found "unauthorized code" in ScreenOS. ScreenOS is the firmware of Juniper's NetScreen firewalls and VPN gateways. CERT/CC's note [VU#640184](https://kb.cert.org/vuls/id/640184) lists two issues:

- CVE-2015-7755 was a hidden administrator password.
- CVE-2015-7756 "may allow a knowledgeable attacker who can monitor VPN traffic to decrypt that traffic". It affected ScreenOS 6.2.0r15 to 6.2.0r18 and 6.3.0r12 to 6.3.0r20.

Juniper said "there is no way to detect that this vulnerability was exploited".

Matthew Green, a cryptographer at Johns Hopkins, [summarised the analysis](https://blog.cryptographyengineering.com/2015/12/22/on-juniper-backdoor/) by researchers including Ralf-Philipp Weinmann and Stephen Checkoway. ScreenOS generated random numbers with **Dual_EC_DRBG** (Dual Elliptic Curve Deterministic Random Bit Generator). Anyone who knows a secret relationship to one of the generator's constants, a curve point called Q, can predict the generator's output. In the affected versions, someone had changed Q in 2012, "presumably to a value that the hacker(s) generated themselves". That change "would likely have allowed these individuals to passively decrypt ScreenOS VPN sessions". The fix set Q back to the original value.

Lesson for VPN owners: the tunnel is only as strong as the random numbers in the gateway. A gateway compromise can also be silent. Keep gateway firmware patched and verified. Prefer products with a public record of security fixes.

**Quiz:** An auditor finds a site-to-site VPN that uses IKEv1 aggressive mode with the pre-shared key "Paris2024". What is the most direct risk?
A. The ESP packets use a weak cipher
B. Anyone who sends one aggressive mode request receives HASH_R and can guess the PSK offline, then impersonate a peer
C. The anti-replay window is disabled
D. Traffic selectors are too broad, so the tunnel carries too much traffic

*Answer:* B. Anyone who sends one aggressive mode request receives HASH_R and can guess the PSK offline, then impersonate a peer. Aggressive mode sends the responder's PSK-derived hash in an unencrypted reply to an unauthenticated requester. A dictionary attack breaks "Paris2024" quickly. The other options may also be problems in some configurations, but they do not follow from what the auditor found.

**Quiz:** Which ESP setting is forbidden outright by RFC 4303?
A. AES-GCM with a 16-byte ICV
B. NULL encryption with HMAC-SHA-256 integrity
C. Both encryption and integrity set to NULL
D. Tunnel mode between two hosts

*Answer:* C. Both encryption and integrity set to NULL. RFC 4303 allows NULL encryption (integrity only). As a MAY, RFC 4303 also allows confidentiality-only ESP. But encryption and integrity "MUST NOT both be NULL". Tunnel mode between hosts is unusual but legal.

## Lesson 6: WireGuard: one interface, public keys and cryptokey routing

**WireGuard** is a VPN protocol by Jason A. Donenfeld. Donenfeld published it at NDSS 2017 (the Network and Distributed System Security Symposium). The [whitepaper](https://www.wireguard.com/papers/wireguard.pdf) states its goal: to "replace both IPsec for most use cases, as well as popular user space and/or TLS-based solutions like OpenVPN" (an open-source VPN built on TLS). It says the Linux implementation fits in "less than 4,000 lines of code, making it easily audited".

The paper argues against IPsec on complexity, not on cryptography. It calls IPsec's layering (IKE, the SPD and SAD, transforms) "correct and sound ... to academic perfection". But it also says "there is a profound lack of usability, and a verifiably safe implementation is very difficult to achieve".

WireGuard makes four opinionated choices:

- **One virtual interface.** You get `wg0`, and you manage it with ordinary tools (`ip`, firewall rules). Key exchanges, rekeying and reconnection happen invisibly.
- **No cipher agility.** Cipher agility is the ability to negotiate between several algorithms. WireGuard has exactly one suite: Curve25519 for Diffie-Hellman, ChaCha20-Poly1305 for authenticated encryption, BLAKE2s for hashing, and HKDF (HMAC-based Key Derivation Function) for deriving keys. If a primitive breaks, everyone upgrades. There is nothing to negotiate or downgrade.
- **Peers are public keys.** A 32-byte Curve25519 public key identifies each peer. You distribute these keys out of band (through a separate trusted channel), like SSH keys.
- **Layer 3 only, over UDP.** WireGuard carries IPv4 and IPv6 packets inside UDP.

The central idea is **cryptokey routing**: "an association between peers and the IP addresses each is allowed to use as source IPs". Each peer has a list of **allowed IPs**. WireGuard uses the same list in both directions:

- **Sending:** the destination address of an outgoing packet selects the peer (the longest prefix wins). The peer in turn selects the session keys that encrypt the packet. If no peer matches, WireGuard drops the packet.
- **Receiving:** first the packet must decrypt and authenticate. Then its inner source address must map back to the same peer whose keys decrypted it. Otherwise WireGuard drops the packet.

So when a packet arrives on `wg0` from 10.10.10.230, WireGuard guarantees that it comes from the holder of that peer's private key. A firewall rule on `wg0` can therefore trust source addresses.

```
from ipaddress import ip_address, ip_network

# Configuration 1 from the WireGuard paper (keys shortened)
allowed = {
    "xTIB...p8Dg": ["10.192.122.3/32", "10.192.124.0/24"],
    "TrMv...WXX0": ["10.192.122.4/32", "192.168.0.0/16"],
    "gN65...z6EA": ["10.10.10.230/32"],
}

def peer_for(ip):                 # longest-prefix match over all peers
    best = None
    for peer, nets in allowed.items():
        for n in map(ip_network, nets):
            if ip_address(ip) in n and (not best or n.prefixlen > best[1]):
                best = (peer, n.prefixlen)
    return best[0] if best else None

# Sending: the destination address picks the peer (and its keys)
for dst in ["192.168.87.21", "10.10.10.230", "8.8.8.8"]:
    print(f"send to {dst:<14} encrypt for {peer_for(dst)}")

# Receiving: after decryption, the inner SOURCE must map back
# to the same peer whose keys decrypted the packet
def accept(decrypted_by, inner_src):
    return peer_for(inner_src) == decrypted_by

print(accept("TrMv...WXX0", "192.168.31.28"))   # paper's example
print(accept("TrMv...WXX0", "10.192.122.3"))    # claims xTIB's address
```
*Configuration 1 from the WireGuard paper as a lookup table. The receive check asks which peer the inner source address routes to. Then it compares that peer with the peer whose keys decrypted the packet.*

```
send to 192.168.87.21  encrypt for TrMv...WXX0
send to 10.10.10.230   encrypt for gN65...z6EA
send to 8.8.8.8        encrypt for None
True
False
```
*Output when run (Python 3.15).*

**Animation: Cryptokey routing on wg0**
1. wg0 holds a private key and three peers, each a public key with allowed IPs. This is the whole configuration: no policy database, no transforms.
2. Send: a packet to 192.168.87.21 matches 192.168.0.0/16, so it is encrypted with TrMv's session keys and sent over UDP to TrMv's endpoint.
3. Receive: a packet decrypts with TrMv's keys and its inner source is 192.168.31.28, inside TrMv's allowed IPs. Accepted.
4. Spoof attempt: a packet decrypts with TrMv's keys but claims source 10.192.122.3, which routes to xTIB. Wrong peer, so it is dropped: TrMv cannot pose as xTIB.
5. A destination such as 8.8.8.8 matches no peer, so the packet is not sent into the tunnel at all. A peer with 0.0.0.0/0 would instead receive all traffic: a full-tunnel VPN.

```
[Interface]
PrivateKey = <base64 private key of this host>
ListenPort = 41414

[Peer]
PublicKey = <base64 public key of the peer>
PresharedKey = <optional base64 key, mixed in for post-quantum resistance>
AllowedIPs = 10.192.122.4/32, 192.168.0.0/16
Endpoint = 192.95.5.70:54421
PersistentKeepalive = 25
```
*A configuration in the wg(8) file format. AllowedIPs is the security policy. PersistentKeepalive is off by default, and you need it only behind NAT.*

**Roaming and silence.** Each peer can have a fixed endpoint. If a peer has none, WireGuard learns the endpoint from the outer source address of the last authenticated packet. So a laptop can move from Wi-Fi to mobile data without a reconnect. An on-path attacker (one who sits on the network path between the peers) can change those outer addresses. But the paper notes that this change "merely amounts to a denial-of-service attack".

WireGuard sends nothing in reply to unauthenticated packets, so it is "invisible to illegitimate peers and network scanners". A port scan gets no reply at all. So the port looks filtered (nmap reports open|filtered), not closed. A closed UDP port answers with an ICMP port unreachable error.

**Common mistake:** an `AllowedIPs` entry that is too broad for a peer. An example is `0.0.0.0/0` on a server's entry for a laptop. That entry lets the laptop send packets with any source address into the server's network.

**Quiz:** A server's peer entry for Ana's laptop has AllowedIPs = 10.0.0.2/32. The laptop is compromised and sends a tunnel packet with inner source address 10.0.0.1, the router peer's address. What happens?
A. The server drops it, because 10.0.0.1 routes to a different peer than the one whose keys decrypted it
B. The server accepts it, because the packet decrypted correctly
C. The server forwards it and logs a warning
D. The server replies with an ICMP error to the laptop

*Answer:* A. The server drops it, because 10.0.0.1 routes to a different peer than the one whose keys decrypted it. Decryption proves which peer sent the packet. The allowed-IPs check then requires the inner source to belong to that same peer. 10.0.0.1 belongs to the router's entry, so the server drops the packet.

**Quiz:** Why does WireGuard have no algorithm negotiation?
A. To make the handshake fit in one UDP packet
B. Because ChaCha20 can never be broken
C. Because the Linux kernel supports only one cipher
D. To remove the complexity and downgrade risk of cipher agility. If a primitive breaks, all endpoints upgrade

*Answer:* D. To remove the complexity and downgrade risk of cipher agility. If a primitive breaks, all endpoints upgrade. The paper calls WireGuard "cryptographically opinionated". It says cipher agility "increases complexity monumentally", and it cites the long run of SSL/TLS vulnerabilities. The cost: a broken primitive means a new protocol version for everyone.

## Lesson 7: Inside WireGuard's handshake: Noise IK, four DH results and cookies

WireGuard's handshake comes from the **Noise Protocol Framework** by Trevor Perrin. The [specification](https://noiseprotocol.org/noise.html) describes Noise as "a framework for crypto protocols based on Diffie-Hellman key agreement". Noise writes a handshake as a short pattern of tokens:

- `e`: send a fresh ephemeral public key. An ephemeral key is a key pair that one handshake makes and then deletes.
- `s`: send your static (long-term) public key. Noise encrypts it if a key exists at that point.
- `ee`, `es`, `se`, `ss`: do a Diffie-Hellman between the initiator's key (first letter, e or s) and the responder's key (second letter). Then mix the result into the running keys.

Pattern names describe the static keys. In **IK**, "I" means the initiator's static key is "Immediately transmitted to responder". "K" means the responder's static key is "Known to initiator" beforehand.

WireGuard uses `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s`. The name gives pattern IK, an optional pre-shared key mixed in at position 2, and the fixed algorithms.

```
IKpsk2:
  <- s                      (pre-message: initiator already knows
  ...                        the responder's static public key)
  -> e, es, s, ss           (message 1, initiator to responder)
  <- e, ee, se, psk         (message 2, responder to initiator)
```
*The IKpsk2 pattern from the Noise specification (section 9). Each arrow is one message. Each side processes the tokens from left to right.*

Read message 1 token by token:

1. The initiator sends a fresh ephemeral key `e`.
2. The initiator computes `es` (its ephemeral key with the responder's static key). Only the real responder can also compute `es`.
3. The `es` result encrypts the initiator's static key `s`. The encryption hides the initiator's identity from eavesdroppers.
4. `ss` (static with static) authenticates the initiator to the responder. The `ss` result encrypts a timestamp.

In message 2, the responder sends its ephemeral key `e` and computes `ee` (ephemeral with ephemeral). `ee` gives forward secrecy: once both sides delete their ephemeral keys, nobody can decrypt recorded traffic, even if static keys leak later. The responder also computes `se` and mixes in the optional pre-shared key. The handshake takes two messages and one round trip. After it, both sides share transport keys.

```
# The four Diffie-Hellman results of Noise IK, as WireGuard uses them.
# pip install cryptography (X25519 = Curve25519 Diffie-Hellman)
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey

def keypair():
    k = X25519PrivateKey.generate()
    return k, k.public_key()

s_i, S_i = keypair()   # initiator static (its long-term identity)
s_r, S_r = keypair()   # responder static (initiator knows it: the K)
e_i, E_i = keypair()   # initiator ephemeral, fresh per handshake
e_r, E_r = keypair()   # responder ephemeral, fresh per handshake

# Each side computes with ITS private key and the OTHER's public key
initiator = {"es": e_i.exchange(S_r), "ss": s_i.exchange(S_r),
             "ee": e_i.exchange(E_r), "se": s_i.exchange(E_r)}
responder = {"es": s_r.exchange(E_i), "ss": s_r.exchange(S_i),
             "ee": e_r.exchange(E_i), "se": e_r.exchange(S_i)}

for t in ["es", "ss", "ee", "se"]:
    same = initiator[t] == responder[t]
    print(t, "equal on both sides:", same, "| 32 bytes:", len(initiator[t]))
```
*Each side computes the four Diffie-Hellman results from its own private keys and the other side's public keys, and the results agree. The code uses X25519 from the Python cryptography package.*

```
es equal on both sides: True | 32 bytes: 32
ss equal on both sides: True | 32 bytes: 32
ee equal on both sides: True | 32 bytes: 32
se equal on both sides: True | 32 bytes: 32
```
*Output when run (Python 3.15).*

**Animation: WireGuard's 1-RTT handshake and the cookie reply**
1. Handshake initiation, 148 bytes: sender index, ephemeral key, encrypted static key, encrypted timestamp, mac1 and mac2.
2. The responder checks mac1, a MAC keyed with its own public key: a sender who does not know whom it is talking to gets no reply at all.
3. Under load it may answer a valid-mac1 initiation with a cookie reply: an encrypted MAC of the sender's IP address under a secret that changes every two minutes.
4. The initiator resends with mac2 keyed by the cookie, proving it owns its IP address. The responder can rate-limit per address without storing state for strangers.
5. Handshake response, 92 bytes: e, ee, se and the pre-shared key. Both sides derive one sending and one receiving key.
6. The initiator sends data first; the responder starts sending only after it receives that first transport message, which confirms the initiator holds the keys.

**Replay of message 1.** The first message already authenticates the initiator, so a recorded copy could make the responder recompute keys and disrupt a live session. To prevent that, message 1 carries an encrypted **TAI64N** timestamp (12 bytes; TAI: Temps Atomique International). The responder "keeps track of the greatest timestamp received per peer and discards packets containing timestamps less than or equal to it".

**Timers.** The whitepaper's table sets two limits: a new handshake every **Rekey-After-Time** of 120 seconds, and no use of a session key after **Reject-After-Time**, 180 seconds. Data packets carry a 64-bit counter that serves as the nonce. The receiver keeps a window of "roughly 2000 prior values, checked after verifying the authentication tag". ESP uses the same order of checks.

**Post-quantum.** The optional pre-shared key exists because "adversaries may be recording encrypted traffic on a long term basis, in hopes of someday being able to break Curve25519". A random 256-bit PSK (pre-shared key) per pair of peers keeps recorded traffic safe even then. But the peers must share those keys securely.

**Predict:** A WireGuard server's static private key is stolen. Can the thief decrypt traffic they recorded last month?

*Answer:* No, not from the static key alone. Transport keys depend on `ee`, the Diffie-Hellman between two ephemeral keys. Both peers deleted those keys long ago. A new handshake runs every 120 seconds. If no new keys arrive, WireGuard zeroes ephemeral and session keys after three times Reject-After-Time. That protection is forward secrecy.

With the static key, the thief *can* impersonate the server in new handshakes. So every peer must replace the key. The whitepaper notes a second reason. The thief could also send an initiation with a maximal timestamp, which blocks future handshakes with that key. That timestamp forces exactly the same replacement.

**Quiz:** In WireGuard's message 1, which Diffie-Hellman result encrypts the initiator's static public key?
A. ss, the static-static result
B. es, the initiator's ephemeral key with the responder's static key
C. ee, the ephemeral-ephemeral result
D. None; the static key is sent in the clear

*Answer:* B. es, the initiator's ephemeral key with the responder's static key. The pattern is `e, es, s, ss`. After `es` a key exists, so the initiator sends `s` encrypted. Only the responder, who holds the static private key, can compute es and see who is connecting. `ee` cannot happen yet, because the responder has not sent an ephemeral key.

**Quiz:** Why does WireGuard not answer packets with an invalid mac1?
A. To save bandwidth on busy servers
B. Because mac1 carries the session key
C. Because UDP cannot carry replies
D. So that scanners that do not know the server's public key get no response and cannot even confirm the service exists

*Answer:* D. So that scanners that do not know the server's public key get no response and cannot even confirm the service exists. The sender must key mac1 with the responder's public key. So only senders who know whom they are addressing can get any reply. The paper calls this rule "silence is a virtue": no state and no response for unauthenticated packets.

## Lesson 8: SSH's transport layer: version, KEXINIT, key exchange and host keys

**SSH** is a stack of three protocols, as RFC 4251 describes:

- the **Transport Layer Protocol** ([RFC 4253](https://www.rfc-editor.org/rfc/rfc4253)): server authentication, confidentiality and integrity, normally over TCP port 22;
- the **User Authentication Protocol** ([RFC 4252](https://www.rfc-editor.org/rfc/rfc4252)): the client proves who the user is (public key, password and so on);
- the **Connection Protocol** ([RFC 4254](https://www.rfc-editor.org/rfc/rfc4254)): many logical channels (shells, commands, port forwards) inside one encrypted connection.

This lesson covers the transport layer, because the bugs of the next two lessons live there. This course does not cover the choice of user keys or the hardening of the `sshd` server configuration.

A connection opens in four steps:

1. **Version exchange.** Each side sends a line such as `SSH-2.0-OpenSSH_10.3`.
2. **KEXINIT.** Each side sends `SSH_MSG_KEXINIT` (message 20) with its preference lists. The lists cover key exchange, host key type, cipher, MAC and compression. For each list, the first client choice that the server also supports wins.
3. **Key exchange**, for example ECDH (elliptic-curve Diffie-Hellman). The client sends its ephemeral public value. The server replies with its own value, its **host key** and a signature.
4. **NEWKEYS** (message 21) from each side switches on the new keys.

The server signs the **exchange hash** H. H is a hash over both version strings, both KEXINIT payloads, the host key, both Diffie-Hellman values and the shared secret. The first H becomes the **session identifier**.

Suppose a man-in-the-middle altered the KEXINIT lists. Then H would change, and the signature would fail.

**Animation: An SSH transport handshake (OpenSSH 10.3, strict KEX)**
1. Both sides send identification strings in plain text. They are hashed into H later, so tampering is caught.
2. KEXINIT lists, sent in the clear. The pseudo-algorithms kex-strict-c/s-v00 announce support for strict KEX, the Terrapin fix of the next lesson.
3. Hybrid key exchange: mlkem768x25519-sha256 combines ML-KEM with X25519. The reply carries the server's host key and its signature over H.
4. The client checks the host key against known_hosts, then both send NEWKEYS. With strict KEX both reset their sequence numbers to 0 here.
5. Now encrypted: EXT_INFO tells the client which signature algorithms the server accepts (server-sig-algs). Then user authentication starts.

**The binary packet protocol.** After NEWKEYS, each side encrypts every packet and adds a MAC, which RFC 4253 defines as `mac = MAC(key, sequence_number || unencrypted_packet)`. The **sequence number** is a 32-bit counter that starts at 0 for the first packet and increases by one per packet. The counter is *implicit*: it never goes on the wire, and each side counts for itself. RFC 4253 says it "is never reset, even if keys/algorithms are renegotiated later". Remember that sentence.

**Host keys.** RFC 4251 offers two trust models: a local database that maps host names to keys (OpenSSH's `known_hosts`), or host keys that a CA certifies. The common practice is **TOFU** (trust on first use): the client accepts the key the first time, remembers it, and refuses a different key later. The first connection is the weak point. Verify the fingerprint out of band, or use SSH host certificates.

```
$ ssh -vv -p 22422 nobody@127.0.0.1 true     # a throwaway sshd on localhost
Remote protocol version 2.0, remote software version OpenSSH_10.3
SSH2_MSG_KEXINIT sent
KEX algorithms: mlkem768x25519-sha256,...,ext-info-c,kex-strict-c-v00@openssh.com
KEX algorithms: mlkem768x25519-sha256,...,ext-info-s,kex-strict-s-v00@openssh.com
kex: algorithm: mlkem768x25519-sha256
kex: host key algorithm: ssh-ed25519
kex: server->client cipher: chacha20-poly1305@openssh.com MAC: <implicit> compression: none
Server host key: ssh-ed25519 SHA256:WfLx0T6Y0NGLh55Y8HMWD8Ncg6x4TR3OTJM2w81T0fA
ssh_packet_send2_wrapped: resetting send seqnr 3
SSH2_MSG_NEWKEYS sent
Sending SSH2_MSG_EXT_INFO
ssh_packet_read_poll2: resetting read seqnr 3
SSH2_MSG_NEWKEYS received
SSH2_MSG_EXT_INFO received
kex_ext_info_client_parse: server-sig-algs=<ssh-ed25519,...
Authentications that can continue: publickey,password,keyboard-interactive
```
*Real debug output from OpenSSH 10.3 against a test sshd on the same machine. We kept only the handshake lines, removed the debug prefixes and shortened long algorithm lists to "...". Note the hybrid post-quantum key exchange and the sequence number resets.*

**Post-quantum key exchange.** OpenSSH 9.0 (April 2022) made a hybrid of Streamlined NTRU Prime and X25519 (`sntrup761x25519-sha512`) its default. OpenSSH 9.9 added `mlkem768x25519-sha256`, which combines X25519 with ML-KEM (the NIST-standardised Module-Lattice-Based Key-Encapsulation Mechanism). OpenSSH 10.0 (April 2025) made the ML-KEM hybrid the default. The [OpenSSH post-quantum page](https://www.openssh.com/pq.html) says 10.1 warns when a connection does not use one of them, because of "store now, decrypt later" attacks. The ML-KEM method is now RFC 10042 (August 2026).

Hybrids keep the classic X25519 too: the session stays secure if either half holds. The same reasoning is behind NIST IR 8547. It deprecates RSA, finite-field Diffie-Hellman and elliptic-curve algorithms after 2030, and it disallows them after 2035. The SSH host key signature is still classical today. That signature protects only the live handshake, not recorded traffic.

> **key:** The two sides negotiate everything in the KEXINIT lists in the clear. The exchange hash authenticates those lists only later. Anything the hash does not cover (extra messages, the implicit sequence numbers) is a place where an active attacker can interfere.

**Quiz:** Why does changing a KEXINIT list in transit not let a man-in-the-middle downgrade SSH's cipher choice?
A. Because KEXINIT is encrypted
B. Because the client ignores the server's KEXINIT
C. Because both KEXINIT payloads are part of the exchange hash H that the server signs, so the client's check of the signature fails
D. Because sequence numbers prevent any message from being changed

*Answer:* C. Because both KEXINIT payloads are part of the exchange hash H that the server signs, so the client's check of the signature fails. Each side sends KEXINIT in the clear, but H covers both payloads. The client computes H from what it sent and received. If the attacker changed either payload, the server's signature over its own H will not verify on the client.

**Quiz:** In OpenSSH 10.3's debug output, what does "kex: algorithm: mlkem768x25519-sha256" tell an auditor?
A. The session uses a hybrid of ML-KEM-768 and X25519 for key agreement, so recorded traffic resists a future quantum computer
B. The host key is a post-quantum signature key
C. The connection uses no Diffie-Hellman at all
D. The MAC algorithm is SHA-256 based on ML-KEM

*Answer:* A. The session uses a hybrid of ML-KEM-768 and X25519 for key agreement, so recorded traffic resists a future quantum computer. The kex line names only the key agreement method. OpenSSH reports host keys separately (here ssh-ed25519, still classical). The hybrid includes X25519 Diffie-Hellman alongside ML-KEM.

## Lesson 9: Terrapin (CVE-2023-48795): deleting SSH messages by shifting a counter

In December 2023, Fabian Bäumer, Marcus Brinkmann and Jörg Schwenk of Ruhr University Bochum published **Terrapin** ([terrapin-attack.com](https://terrapin-attack.com/); paper at USENIX Security 2024). They explain that the name started as an acronym, which they dropped. They kept the name because "SSH and terrapins have one thing in common: Shells."

Terrapin is a **prefix truncation** attack. An active man-in-the-middle deletes messages from the very start of SSH's encrypted channel, and neither side notices. The attack needs no key and breaks no cipher. It uses two facts from the previous lesson:

1. Sequence numbers are implicit and, per RFC 4253, "never reset".
2. The exchange hash H covers the KEXINITs and key exchange values, but not every message of the handshake. H does not cover `SSH_MSG_IGNORE` (message 2). Every implementation "MUST understand (and ignore) ... at any time" that message.

The trick, in OpenSSH's words: the attacker sends "extra messages prior to the commencement of encryption, and deleting an equal number of consecutive messages immediately after encryption starts".

Here is a tiny example with the server's messages to the client. Normally the server sends KEXINIT (seq 0), ECDH reply (1) and NEWKEYS (2). Then it sends, encrypted, EXT_INFO (3) and SERVICE_ACCEPT (4). The client counts the same numbers as it receives the messages. The client checks each MAC with its own count.

The attack has four steps:

1. The attacker injects one IGNORE into the unencrypted part, before NEWKEYS.
2. The client counts the IGNORE, so its counter is now one ahead of the server's.
3. The attacker drops the first encrypted message, EXT_INFO (server seq 3).
4. The server MACed the next message, SERVICE_ACCEPT, with seq 4. The client is one ahead, so it also expects 4.

The MAC verifies. One message has vanished, and neither side can tell.

**Animation: Sequence numbers during a Terrapin attack (server to client)**
1. Normal handshake: the server numbers its messages 0 to 4 and the client counts the same numbers as they arrive. Every MAC after NEWKEYS uses matching numbers.
2. Step 1: before encryption starts, the attacker slips an IGNORE message to the client. It is legal at any time and not covered by the exchange hash, so the client simply counts it.
3. Step 2: the first encrypted message, EXT_INFO with server seq 3, is dropped by the attacker. The client's counter is already at 4 for its next packet.
4. SERVICE_ACCEPT arrives, MACed with seq 4; the client checks it with seq 4. It verifies. The client never learns EXT_INFO existed.
5. Strict KEX: the injected IGNORE during key exchange ends the connection. And both counters reset to 0 at NEWKEYS, so in a normal session EXT_INFO is numbered 0 and no earlier offset survives.

**Which connections are affected.** The attack works in practice when the connection uses **ChaCha20-Poly1305** or a **CBC cipher with Encrypt-then-MAC** (MAC names ending `-etm@openssh.com`). The paper explains why AES-GCM is not affected. The AES-GCM nonce is a separate invocation counter derived from the keys, and "the sequence number is not used". The paper's internet-wide scan found that 71.6% of SSH servers supported an affected mode and 63.2% preferred one.

**What deleting EXT_INFO costs.** EXT_INFO ([RFC 8308](https://www.rfc-editor.org/rfc/rfc8308)) carries `server-sig-algs`. `server-sig-algs` is the list of signature algorithms the server accepts for user authentication. Without the list, a client may fall back to a weaker choice for RSA keys. OpenSSH's release notes add a second effect. The deletion could disable part of the keystroke timing obfuscation introduced in OpenSSH 9.5.

OpenSSH judged the impact "very limited", because deleting most other early messages only stalls the connection. The researchers also showed that the attack helped exploit state machine bugs in AsyncSSH, a Python SSH library (CVE-2023-46445 and CVE-2023-46446).

**The fix: strict KEX.** OpenSSH 9.6 (18 December 2023) added a protocol extension called strict KEX. Endpoints advertise it as the pseudo-algorithms `kex-strict-c-v00@openssh.com` and `kex-strict-s-v00@openssh.com`. Strict KEX makes two changes:

1. Endpoints "terminate the connection if any unnecessary or unexpected message is received during key exchange", including IGNORE and DEBUG.
2. The sequence number is reset "at the conclusion of each key exchange". So inserted messages cannot leave a lasting offset.

Strict KEX applies only when **both** client and server support it. A patched server that talks to an old client is still vulnerable. Look again at the previous lesson's debug output. Both KEXINIT lists end with a kex-strict entry. The lines "resetting send seqnr 3" and "resetting read seqnr 3" are the reset at NEWKEYS.

```
# sshd_config / ssh_config: temporary workaround for peers that lack strict KEX
# (the Terrapin authors' advice: disable the affected modes, prefer AES-GCM)
Ciphers -chacha20-poly1305@openssh.com
MACs -*-etm@openssh.com
```
*The leading minus removes entries from OpenSSH's default lists (see the sshd_config manual). The better fix is to upgrade both ends. The authors warn that a wrong cipher list can lock you out of a remote server.*

> **tip:** **Defender view.** *Prevent*: upgrade every SSH client, server and library (OpenSSH 9.6 or later). Check embedded SSH stacks in network devices too. *Detect*: the Terrapin authors' scanner and [ssh-audit](https://github.com/jtesta/ssh-audit) report whether a server offers affected modes and strict KEX. *Respond*: some devices cannot be patched. Restrict SSH on those devices to a management network, so no one can sit in the middle.

**Quiz:** A server runs OpenSSH 9.6 with strict KEX. An administrator connects from an old client without strict KEX, using chacha20-poly1305. Is the connection protected against Terrapin?
A. Yes, because the server is patched
B. Yes, because ChaCha20-Poly1305 is an AEAD cipher
C. No, because strict KEX takes effect only when both sides support it
D. No, because OpenSSH 9.6 disabled ChaCha20-Poly1305

*Answer:* C. No, because strict KEX takes effect only when both sides support it. Strict KEX is negotiated: each side advertises it in KEXINIT, and the endpoints use it only if both do. ChaCha20-Poly1305 is an AEAD cipher (authenticated encryption with associated data), but that does not help. Its nonce comes from the implicit sequence number, and that is exactly why it is affected.

**Quiz:** Why is a connection using aes256-gcm@openssh.com not affected by Terrapin?
A. AES-256 has a longer key than ChaCha20
B. GCM derives its nonce from a separate invocation counter, not from the shifted sequence number
C. GCM encrypts the IGNORE message so the attacker cannot inject it
D. GCM connections do not send EXT_INFO

*Answer:* B. GCM derives its nonce from a separate invocation counter, not from the shifted sequence number. The attacker shifts the implicit sequence number. ChaCha20-Poly1305 and EtM MACs use that number in their integrity check, so the shift is invisible. GCM's nonce starts from a key-derived value and counts invocations independently. So the GCM nonce does not line up after the shift.

## Lesson 10: When the state machine forgets: Erlang/OTP SSH (CVE-2025-32433)

A protocol is a **state machine**: a set of states and rules about which messages are legal in which state. Example states are version exchange, key exchange, user authentication and connected. Terrapin abused a weakness in the SSH specification. This case is the opposite: the specification is clear, and one implementation did not enforce it.

RFC 4252 section 6 sets the rule. User authentication messages have the numbers 50 to 79. "Message numbers of 80 and higher are reserved for protocols running after this authentication protocol, so receiving one of them before authentication is complete is an error, to which the server MUST respond by disconnecting." Connection protocol messages are in that range, for example `SSH_MSG_CHANNEL_OPEN` (90) and `SSH_MSG_CHANNEL_REQUEST` (98). A client uses a channel request to ask for a command to run.

In April 2025 the Erlang/OTP project published [advisory GHSA-37cp-fgq5-7wc2](https://github.com/erlang/otp/security/advisories/GHSA-37cp-fgq5-7wc2). The advisory says that its SSH server "may allow an attacker to perform unauthenticated remote code execution (RCE)". The cause is "a flaw in SSH protocol message handling". The CVSS (Common Vulnerability Scoring System) score is 10.0.

Erlang/OTP (OTP stands for Open Telecom Platform) is the set of libraries for the Erlang programming language. It includes its own SSH server, so this was not an OpenSSH bug.

The finders were Fabian Bäumer, Marcel Maehren, Marcus Brinkmann and Jörg Schwenk, the same Bochum group as Terrapin.

Konstantin Lazarev studied the patch and wrote about it on the GreyNoise Labs blog of the security company GreyNoise Intelligence. Lazarev found that the fix added exactly the RFC 4252 check: a message of 80 or higher while not authenticated causes a disconnect. Lazarev concluded that before the patch, the server "had no state machine case that would handle out-of-order protocol messages".

```
# Toy SSH server message dispatcher (message numbers from RFC 4250-4254)
USERAUTH_REQUEST, CHANNEL_OPEN, CHANNEL_REQUEST = 50, 90, 98

class Session:
    def __init__(self):
        self.authenticated = False
        self.log = []

def handle_vulnerable(s, msg):
    # dispatches purely on the message number: no state check
    if msg == USERAUTH_REQUEST:
        s.log.append("try login")
    elif msg == CHANNEL_OPEN:
        s.log.append("open channel")
    elif msg == CHANNEL_REQUEST:
        s.log.append("RUN COMMAND")

def handle_fixed(s, msg):
    # RFC 4252 section 6: numbers 80 and up before auth is complete
    # are an error; the server MUST disconnect
    if msg >= 80 and not s.authenticated:
        s.log.append("disconnect: protocol error")
        raise ConnectionAbortedError
    handle_vulnerable(s, msg)

for name, handler in [("vulnerable", handle_vulnerable),
                      ("fixed", handle_fixed)]:
    s = Session()                     # attacker never logs in
    try:
        for m in [CHANNEL_OPEN, CHANNEL_REQUEST]:
            handler(s, m)
    except ConnectionAbortedError:
        pass
    print(f"{name:<10}", s.log)
```
*A toy dispatcher, not Erlang's code. The vulnerable version picks a handler from the message number alone. The fixed version first checks the session state, as RFC 4252 requires.*

```
vulnerable ['open channel', 'RUN COMMAND']
fixed      ['disconnect: protocol error']
```
*Output when run (Python 3.15).*

**Animation: Connection messages before authentication**
1. Version exchange and key exchange complete normally. The session is encrypted, but nobody has logged in yet.
2. The client skips user authentication entirely and sends CHANNEL_OPEN (90), a connection protocol message that is only legal after login.
3. The vulnerable server dispatches on the number alone and opens the channel. The patched server checks its state and disconnects, as RFC 4252 says it MUST.
4. On the vulnerable server a CHANNEL_REQUEST (98) then reaches the command handler, running code as the SSH service's user. No password or key was ever checked.

> **key:** Default deny applies to protocol states as much as to firewall rules. For each state, list the allowed messages and reject everything else. A dispatcher that looks only at the message type is an authentication bypass. The bypass only needs someone to send messages out of order.

**Defender view.**

- *Prevent*: upgrade to OTP-27.3.3, OTP-26.2.5.11 or OTP-25.3.2.20 or later. The advisory's workaround is to disable the SSH server or to block access with firewall rules. Many products embed Erlang/OTP. Ask vendors whether their product includes the Erlang/OTP SSH server. Also inventory which hosts expose an SSH port that is not your standard OpenSSH.
- *Detect*: the attack happens inside encrypted SSH, so the network shows only short sessions to the SSH port. Watch the host instead. Look for new processes that the Erlang runtime spawns, or outbound connections from the runtime.
- *Test*: you can test a state machine by sending every message type in every state. Then check that the machine rejects the illegal ones. The dispatcher above would fail such a test immediately.

**Quiz:** Which RFC rule did the Erlang/OTP SSH server fail to enforce?
A. The sequence number must never be reset
B. SSH_MSG_IGNORE must be accepted at any time
C. The server must send EXT_INFO after NEWKEYS
D. Messages numbered 80 and above received before authentication completes must cause a disconnect

*Answer:* D. Messages numbered 80 and above received before authentication completes must cause a disconnect. RFC 4252 section 6 reserves 80 and up for protocols that run after authentication. It says that receiving one of these messages before authentication is complete is an error that requires disconnection. The patch added that check.

**Quiz:** A vendor says: "We fixed it by blocking the CHANNEL_REQUEST message type before login." What is the weakness of that fix?
A. It is a blocklist; other post-authentication messages (80 and up) could still reach handlers. The robust fix allows only authentication-phase messages until login succeeds
B. None; CHANNEL_REQUEST is the only dangerous message
C. Blocking messages violates the SSH RFCs
D. It should block CHANNEL_OPEN instead

*Answer:* A. It is a blocklist; other post-authentication messages (80 and up) could still reach handlers. The robust fix allows only authentication-phase messages until login succeeds. A block on one message type leaves every other out-of-order message reachable. RFC 4252's rule is an allow-list by state. Before authentication, only the authentication protocol (and transport-layer messages) are legal.

## Lesson 11: RADIUS and TACACS+: central logins for network devices

A company with 500 switches, 20 VPN gateways and a Wi-Fi network cannot keep a user list on every device. Instead, each device asks a central server. That job is **AAA**:

- **authentication**: who are you;
- **authorization**: what may you do;
- **accounting**: a record of what you did.

**RADIUS** (Remote Authentication Dial In User Service, [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865), 2000) was designed when users dialled in to modem banks. The name stayed when RADIUS spread to VPNs, 802.1X port authentication (from the prerequisite course) and Wi-Fi. The device that asks is the **NAS** (Network Access Server): a switch, VPN gateway or Wi-Fi controller. RADIUS runs over UDP. It uses port 1812 for authentication and port 1813 for accounting.

Here is a tiny example from RFC 2865 section 7.1. User `nemo` logs in on port 3 of the NAS 192.168.1.16 with password `arctangent`. The NAS and the RADIUS server share a secret. In the RFC's examples, the secret is `xyzzy5461`.

1. The NAS sends an **Access-Request**. It carries a 16-byte random **Request Authenticator** and these attributes: User-Name, the User-Password (hidden), NAS-IP-Address, NAS-Port.
2. The server replies with **Access-Accept**, **Access-Reject** or **Access-Challenge**. A challenge asks the user for more, such as a one-time code. Each reply carries a **Response Authenticator**:

`ResponseAuth = MD5(Code + ID + Length + RequestAuth + Attributes + Secret)`

MD5 (Message Digest 5) is a hash from 1992. Its collision resistance has been broken since 2004. The NAS hides the password with an XOR against `MD5(Secret + RequestAuth)`. That is all of the cryptography in RADIUS: everything except the password travels in the clear.

```
import hashlib
# RFC 2865 section 7.1: NAS 192.168.1.16 asks about user "nemo".
# The RFC's sample packets use the shared secret "xyzzy5461".
secret = b"xyzzy5461"
access_request = bytes.fromhex(
    "01000038" "0f403f9473978057bd83d5cb98f4227a"   # header + Request Auth
    "01066e656d6f"                                   # User-Name "nemo"
    "02120dbe708d93d413ce3196e43f782a0aee"           # User-Password (hidden)
    "0406c0a80110" "050600000003")    # NAS-IP, NAS-Port
request_auth = access_request[4:20]

# Server's Access-Accept: Code 2, ID 0, Length 38, three attributes
accept_header = bytes.fromhex("02000026")
accept_attrs = bytes.fromhex("060600000001" "0f0600000000" "0e06c0a80103")

# Response Authenticator = MD5(Code+ID+Length+RequestAuth+Attributes+Secret)
resp = hashlib.md5(accept_header + request_auth + accept_attrs + secret)
print("computed:", resp.hexdigest())
print("RFC says: 86fe220e7624ba2a1005f6bf9b55e0b2")

# User-Password hiding: c1 = p1 XOR MD5(secret + RequestAuth)
c1 = access_request[28:44]
b1 = hashlib.md5(secret + request_auth).digest()
print("password:", bytes(x ^ y for x, y in zip(c1, b1)).rstrip(b"\0"))
```
*This code recomputes the sample packets from RFC 2865. With the shared secret, anyone who captured the Access-Request can also recover the password. That is why the secret must be long and random.*

```
computed: 86fe220e7624ba2a1005f6bf9b55e0b2
RFC says: 86fe220e7624ba2a1005f6bf9b55e0b2
password: b'arctangent'
```
*Output when run (Python 3.15).*

**Animation: A RADIUS login, then accounting**
1. A user connects to a switch port or VPN gateway (the NAS) and types a name and password.
2. Access-Request over UDP 1812: Request Authenticator (16 random bytes), User-Name in clear, User-Password XORed with MD5(secret + RequestAuth).
3. The server checks the password and returns Access-Accept with attributes (here: telnet to 192.168.1.3), signed by the MD5 Response Authenticator.
4. The NAS checks the Response Authenticator with the shared secret, then lets the user in. A wrong authenticator means the reply is discarded.
5. Accounting on UDP 1813: start and stop records for the session, the audit trail investigators later rely on.

**Message-Authenticator.** [RFC 3579](https://www.rfc-editor.org/rfc/rfc3579) (2003, for EAP over RADIUS) added attribute 80, **Message-Authenticator**. This attribute is an HMAC-MD5 over the whole packet, keyed with the shared secret.

HMAC (hash-based message authentication code) puts the key *before* the message, inside two nested hashes. So HMAC does not depend on the collision resistance of MD5. For non-EAP logins, Message-Authenticator stayed optional for 20 years. The next lesson shows why that mattered.

**RADIUS over TLS.** [RFC 6614](https://www.rfc-editor.org/rfc/rfc6614) (Experimental, 2012), known as **RadSec**, carries RADIUS inside TLS on TCP port 2083. TLS protects every attribute. RFC 9765 (Experimental, April 2025) goes further. It defines a "RADIUS/1.1" profile that the two sides negotiate inside TLS. In this profile, "all MD5-based packet authentication and attribute obfuscation methods are removed".

**TACACS+** (Terminal Access Controller Access-Control System Plus, [RFC 8907](https://www.rfc-editor.org/rfc/rfc8907), 2020) solves a narrower problem: **device administration**. Device administration covers three things:

- who may log in to a router's command line;
- which commands each admin may run;
- a record of the commands they ran.

TACACS+ puts the three A's in different exchanges. So a router can ask the server to authorize each command that an admin types. TACACS+ runs over TCP port 49.

The protection in TACACS+ is weak too. TACACS+ XORs the packet body with a pad. The pad comes from MD5 over the session ID, the key, the version and the sequence number. RFC 8907 itself says this XOR is "best referred to as 'obfuscation' and not 'encryption', since they provide no meaningful integrity, privacy, or replay protection". **RFC 9887** (December 2025) defines TACACS+ over TLS 1.3 on TCP port 300. RFC 9887 also declares the old obfuscation obsolete.

> **warn:** RADIUS and TACACS+ secrets are often short. They are often reused across hundreds of devices and left in device configuration backups. Anyone with the secret and a packet capture can recover RADIUS passwords and forge replies. Treat the secret like the key to a password database: long, random, unique per device or site, and rotated.

**Quiz:** An attacker on the network between a switch and its RADIUS server captures an Access-Request. The attacker does not have the shared secret. What can they read?
A. Nothing, because RADIUS packets are encrypted
B. The User-Name and other attributes in clear, but not the password, which is XORed with an MD5 of the secret
C. Only the password, because RADIUS encrypts everything else
D. Everything, because RADIUS sends the shared secret in the packet

*Answer:* B. The User-Name and other attributes in clear, but not the password, which is XORed with an MD5 of the secret. RADIUS hides only the User-Password attribute. User names, the NAS address and port, and every reply attribute travel in the clear. The secret itself never travels in a packet.

**Quiz:** A network team wants per-command authorization. They also want a log of every command that their admins type on routers. Which protocol is designed for that?
A. TACACS+
B. RADIUS accounting
C. SNMPv3
D. IKEv2 with EAP

*Answer:* A. TACACS+. TACACS+ is aimed at device administration. Its separate authorization exchanges can approve each command, and its accounting records list the commands. RADIUS combines authentication and authorization in one reply. Networks use RADIUS mainly for network access.

## Lesson 12: Blast-RADIUS (CVE-2024-3596): MD5 collisions turn Reject into Accept

**Blast-RADIUS** became public on 9 July 2024, the day CVE-2024-3596 was published. The paper was "RADIUS/UDP Considered Harmful" (USENIX Security 2024). Its authors were Sharon Goldberg (Boston University and Cloudflare), and Miro Haller, Nadia Heninger and Adam Suhl (UC San Diego). The other authors were Mike Milano (BastionZero), Dan Shumow (Microsoft Research) and Marc Stevens (Centrum Wiskunde & Informatica, CWI). The team had reported the attack to the IETF and CERT/CC on 2 February 2024.

Here is the result, from the [Blast-RADIUS site](https://www.blastradius.fail/): "a man-in-the-middle attacker between the RADIUS client and server" can "forge a valid protocol accept message in response to a failed authentication request". The attacker does not need to know the password or the shared secret. The attack affects "all RADIUS implementations using non-EAP authentication methods over UDP".

Two ingredients make the attack work.

**1. A secret at the end does not help.** MD5 processes its input in 64-byte blocks. It carries a 16-byte internal state from block to block.

Suppose two different inputs of the same length leave MD5 in the same internal state. Then *any* identical suffix keeps the outputs equal. RADIUS appends the shared secret at the very end of the Response Authenticator input. So a collision that the attacker finds without the secret still holds after RADIUS appends the secret.

**2. The attacker can make the server echo chosen bytes.** RFC 2865 requires a server to copy any **Proxy-State** attributes from a request into its response, unchanged. Proxies use these attributes to route replies back. So bytes that the attacker puts into the request appear inside the response that the server authenticates.

```
import hashlib
# Wang and Yu's 2005 collision pair (as published by Peter Selinger):
# two 128-byte blocks that differ in 6 bytes but have the same MD5.
a = bytes.fromhex(
 "d131dd02c5e6eec4693d9a0698aff95c2fcab58712467eab4004583eb8fb7f89"
 "55ad340609f4b30283e488832571415a085125e8f7cdc99fd91dbdf280373c5b"
 "d8823e3156348f5bae6dacd436c919c6dd53e2b487da03fd02396306d248cda0"
 "e99f33420f577ee8ce54b67080a80d1ec69821bcb6a8839396f9652b6ff72a70")
b = bytearray(a)
for i in (19, 45, 59, 83, 109, 123):
    b[i] ^= 0x80          # flip the top bit of 6 bytes
b = bytes(b)

print("same input?   ", a == b)
print("MD5(a)        ", hashlib.md5(a).hexdigest())
print("MD5(b)        ", hashlib.md5(b).hexdigest())

# RADIUS puts the shared secret at the END of the hashed bytes.
secret = b"xyzzy5461"
print("MD5(a+secret) ", hashlib.md5(a + secret).hexdigest())
print("MD5(b+secret) ", hashlib.md5(b + secret).hexdigest())

# HMAC (used by Message-Authenticator) puts the key in FIRST.
import hmac
print("HMAC(a)       ", hmac.new(secret, a, "md5").hexdigest())
print("HMAC(b)       ", hmac.new(secret, b, "md5").hexdigest())
```
*A public identical-prefix MD5 collision (Wang and Yu, 2005) shows ingredient 1. The two inputs still collide after a secret is appended. The HMAC lines show why Message-Authenticator does not inherit the collision: it keys the hash first.*

```
same input?    False
MD5(a)         79054025255fb1a26e4bc422aef54eb4
MD5(b)         79054025255fb1a26e4bc422aef54eb4
MD5(a+secret)  a6b6a9a9f174f8537f92f333a7ae2ae8
MD5(b+secret)  a6b6a9a9f174f8537f92f333a7ae2ae8
HMAC(a)        43b9f4ddc3033c1a73146de61003799f
HMAC(b)        678017be603e90992bdc49d42ac67602
```
*Output when run (Python 3.15).*

**Animation: What the server signs, and what the attacker swaps in**
1. The server computes the Reject's Response Authenticator over: header, the Request Authenticator, the reply's attributes, then the secret. The attacker on the path sees all but the secret.
2. The attacker wants an Accept with the same authenticator. Its prefix differs from the Reject's, so this needs a chosen-prefix collision (two different chosen starts, each extended by computed blocks to one MD5 state). The team needed 3 to 6 minutes.
3. The collision gives two blocks of gibberish, gR and gA, so that MD5's state after Reject-prefix + gR equals the state after Accept-prefix + gA.
4. The attacker puts gR into Proxy-State attributes of the user's Access-Request. The server rejects the bad password and echoes gR in its Reject, as RFC 2865 requires.
5. Same state, same suffix (the secret): the authenticators are equal. The attacker sends the NAS an Accept carrying the Reject's authenticator, and the NAS lets the user in.

**How practical?** The attacker must compute the collision live for each login. The reason is that the Request Authenticator of the intercepted request is part of the hashed prefix. The paper's proof of concept computed the collision in "less than five minutes". The site gives 3 to 6 minutes. That time is longer than the 30 to 60 second timeouts that NAS devices commonly use.

But every step can run in parallel. The authors "expect a well-resourced attacker could obtain running times that are tens or hundreds of times faster" with GPUs or dedicated hardware. They did not publish end-to-end attack code.

The attacker must already sit between the NAS and the server. That position can be on the same network segment. It can also be on a path between sites when RADIUS is proxied across the internet, as in roaming federations.

**Not affected in practice:** EAP authentication, accounting-only traffic, and RADIUS inside TLS. EAP is safe because RFC 3579 already makes Message-Authenticator mandatory on packets that carry EAP.

**The fixes** come from the site and from Alan DeKok of FreeRADIUS (an open-source RADIUS server). Alan DeKok wrote the mitigation guidance.

- *Short term*: servers and clients must "always send and require Message-Authenticator attributes for all requests and responses". For Access-Accept and Access-Reject, Message-Authenticator should be "the first attribute". HMAC-MD5 is keyed first, so the collision trick does not transfer. As the first attribute, Message-Authenticator sits before any bytes that the attacker controls. All major RADIUS implementations shipped patches. On each side, the "require Message-Authenticator" setting must be switched on.
- *Long term*: run RADIUS inside TLS (RadSec, or RADIUS/1.1 from RFC 9765), and stop relying on MD5 at all.

**Detect:**

- Access-Requests that carry Proxy-State attributes from a NAS that does not proxy;
- Proxy-State values far larger than normal;
- replies that arrive unusually long after their request, because the collision takes minutes to compute.

Keep RADIUS on an isolated management network, so that few hosts can get a position in the middle.

> **key:** The bug had two parts. First, MD5 sat in a construction that let a collision survive the secret (the secret at the end). Second, a protocol rule let the attacker plant bytes inside the authenticated reply. So the bug was not "MD5 is old" alone. Keyed constructions like HMAC remove both parts. Authentication of the whole channel with TLS also removes both.

**Quiz:** The shared secret comes at the end of the hashed data. Why does that position fail to stop the collision?
A. Because the secret is sent in the clear
B. Because MD5 ignores the last 16 bytes of its input
C. Because once two equal-length inputs reach the same MD5 internal state, any identical suffix, including the secret, produces the same final hash
D. Because the NAS does not know the secret

*Answer:* C. Because once two equal-length inputs reach the same MD5 internal state, any identical suffix, including the secret, produces the same final hash. MD5 is iterative: its output depends only on the internal state and the remaining input. The attacker makes the states equal before MD5 processes the secret. So the unknown suffix cannot separate them. The code example shows this with a real collision.

**Quiz:** A patched RADIUS server sends Message-Authenticator in every reply. But the switches (the NAS devices) are not configured to require it. Is Blast-RADIUS mitigated?
A. Yes, the server-side patch is enough
B. Only for EAP logins
C. Yes, because the switches will see a Message-Authenticator and reject replies without it automatically
D. Not fully: a NAS that does not require Message-Authenticator can still accept a forged reply that lacks one

*Answer:* D. Not fully: a NAS that does not require Message-Authenticator can still accept a forged reply that lacks one. The forged Accept does not include Message-Authenticator. Unless the NAS requires the attribute, the NAS checks only the MD5 Response Authenticator, and the collision defeats that check. The site advises you to upgrade servers first, then clients, and to set the require flags on both sides.

## Lesson 13: SNMPv3: managing devices without a password in every packet

**SNMP** (Simple Network Management Protocol) lets a management station read counters from devices, such as interface traffic, CPU and temperatures. The station reads with GET requests and changes configuration with SET requests. Devices also send unsolicited notifications, called traps. Agents (the SNMP software on each device) listen on UDP 161. Notification receivers listen on UDP 162.

Versions 1 and 2c authenticate with a **community string**: a shared name sent in each message. RFC 3410 calls it "a trivial authentication scheme based on community strings" and "a known fundamental weakness". Versions 1 and 2c have no encryption. So anyone who captures one packet learns the community. With a read-write community, they can change the device's configuration.

**SNMPv3** adds the **USM** (User-based Security Model, [RFC 3414](https://www.rfc-editor.org/rfc/rfc3414)). USM has named users. Each user has an authentication key and a privacy (encryption) key, both derived from passwords. RFC 3414 lists the threats that USM addresses:

- modification of messages;
- **masquerade** (pretending to be another user);
- disclosure;
- message stream modification (replay, delay, reordering).

RFC 3414 explicitly does not address denial of service or traffic analysis.

Each message uses one of three **security levels**:

- `noAuthNoPriv`: no authentication, no encryption (no better than v2c);
- `authNoPriv`: authenticated with an HMAC, but readable;
- `authPriv`: authenticated and encrypted.

The original algorithms were HMAC-MD5-96 and HMAC-SHA-96 for authentication, and DES for privacy. RFC 3826 added AES, and [RFC 7860](https://www.rfc-editor.org/rfc/rfc7860) added HMAC-SHA-2. Choose `authPriv` with SHA-2 and AES.

**Timeliness.** USM uses two counters to stop replay. The authoritative engine (normally the managed device) keeps them:

- `snmpEngineBoots`: how many times the engine has restarted;
- `snmpEngineTime`: seconds since the last restart.

Authenticated messages carry both values. The device rejects a message as `notInTimeWindow` in two cases. Either the message's boot count differs, or its time differs from the local time by more than **150 seconds**. So a captured SET request expires two and a half minutes after it was sent. It never survives a reboot.

```
# RFC 3414 section 3.2 step 7a: is an authenticated SNMPv3 message
# fresh enough? (checked by the authoritative engine, e.g. a router)
MAX_BOOTS = 2147483647

def in_time_window(msg_boots, msg_time, local_boots, local_time):
    if local_boots == MAX_BOOTS:
        return False                     # engine must be reconfigured
    if msg_boots != local_boots:
        return False                     # sent before a reboot
    return abs(msg_time - local_time) <= 150

local_boots, local_time = 7, 86_400      # router: 7th boot, up 1 day
tests = {
    "fresh request":          (7, 86_390),
    "replayed 10 min later":  (7, 86_400 - 600),
    "captured before reboot": (6, 86_395),
}
for name, (b, t) in tests.items():
    ok = in_time_window(b, t, local_boots, local_time)
    print(f"{name:<24} {'accept' if ok else 'notInTimeWindow'}")
```
*This function implements the time window check of RFC 3414. Replayed or pre-reboot messages fail, even though their authentication is valid.*

```
fresh request            accept
replayed 10 min later    notInTimeWindow
captured before reboot   notInTimeWindow
```
*Output when run (Python 3.15).*

**Animation: SNMPv2c versus SNMPv3 authPriv**
1. SNMPv2c: the management station reads a counter. The community string travels in the clear in every request.
2. Anyone who captured that packet now has the community. If it is the read-write community, they can send SET requests that change the device configuration.
3. SNMPv3 authPriv: the request carries a user name, boots and time, an HMAC over the message and an encrypted payload. No reusable secret is on the wire.
4. A replay of a captured SNMPv3 SET a few minutes later is outside the 150 second window, so the device refuses it and counts it in usmStatsNotInTimeWindows.

**Defender view.**

- *Prevent*: disable SNMPv1 and v2c on every device. Use v3 `authPriv`. Use device access lists to restrict which addresses may reach UDP 161. Prefer read-only access. For changes, use configuration management over SSH or NETCONF (Network Configuration Protocol, [RFC 6241](https://www.rfc-editor.org/rfc/rfc6241)). Remove the default communities.
- *Detect*: alert on SNMP from addresses that are not your management stations. Alert on SET requests that you did not schedule. Alert on rising `usmStatsNotInTimeWindows` or authentication failure counters. Internet scans for open UDP 161 are constant, so someone will find an exposed agent.
- An alternative to USM is SNMP over TLS or DTLS ([RFC 6353](https://www.rfc-editor.org/rfc/rfc6353)). DTLS (Datagram TLS) is the variant of TLS for UDP. SNMP over TLS or DTLS uses certificates instead of per-user passwords.

**Quiz:** An auditor finds SNMPv3 configured at the authNoPriv level. What does that level protect, and what does it not protect?
A. It encrypts the data but does not authenticate the sender
B. It authenticates messages and blocks replays, but the values (configurations, counters) travel unencrypted
C. It gives no protection and is the same as SNMPv2c
D. It protects everything, because authentication implies encryption

*Answer:* B. It authenticates messages and blocks replays, but the values (configurations, counters) travel unencrypted. authNoPriv adds an HMAC and the timeliness check, so the device rejects forged and replayed messages. But authNoPriv has no privacy: anyone on the path can read the payload. authPriv adds encryption.

**Quiz:** An attacker captures a valid SNMPv3 SET request and replays it to the same router 10 minutes later. The router has not rebooted. What happens?
A. The router rejects it as outside the time window: its engine time is more than 150 seconds from the router's
B. The router accepts it because the HMAC is valid
C. The router accepts it only if the user has write access
D. The router rejects it because SNMPv3 sequence numbers never repeat

*Answer:* A. The router rejects it as outside the time window: its engine time is more than 150 seconds from the router's. The replay defence in USM is time-based, not a sequence counter. The authoritative engine rejects messages that are more than 150 seconds away from its time, or that come from an earlier boot. It rejects them even when their HMAC is correct.

## Lesson 14: Time is a security input: NTP, delay attacks and NTS

Security decisions depend on the clock more often than people expect. A certificate is valid only between its `notBefore` and `notAfter` times (from the prerequisite course). So a client whose clock was pushed back years could accept a long-expired, possibly compromised certificate. Time-based one-time codes assume roughly correct clocks. So does the 150 second SNMPv3 window from the previous lesson. Investigators also correlate logs from many machines by timestamp.

**NTP** (Network Time Protocol, version 4 in [RFC 5905](https://www.rfc-editor.org/rfc/rfc5905)) sets clocks over UDP port 123. Plain NTP has no protection that a client can rely on. An on-path attacker can rewrite the times in a reply.

NTP's arithmetic comes from RFC 5905. It uses four timestamps:

1. The client records **T1** when it sends a request.
2. The server stamps **T2** when the request arrives.
3. The server stamps **T3** when it replies.
4. The client records **T4** when the reply arrives.

From these timestamps, NTP computes two values:

- offset $\theta = \frac{1}{2}[(T_2 - T_1) + (T_3 - T_4)]$: how far the client's clock is from the server's;
- round-trip delay $\delta = (T_4 - T_1) - (T_3 - T_2)$.

The offset formula assumes that the network delay is the same in both directions. That assumption opens the way for an attack that no cryptography can close.

```
# NTP offset and delay (RFC 5905 section 8), times in milliseconds.
def offset_delay(t1, t2, t3, t4):
    theta = ((t2 - t1) + (t3 - t4)) / 2
    delta = (t4 - t1) - (t3 - t2)
    return theta, delta

# Client clock is exactly right (true offset 0). Server takes 1 ms.
def exchange(out_ms, back_ms):
    t1 = 0                    # client sends
    t2 = t1 + out_ms          # server receives
    t3 = t2 + 1               # server replies
    t4 = t3 + back_ms         # client receives
    return offset_delay(t1, t2, t3, t4)

print("symmetric 20/20 ms:  offset %+.1f ms, delay %d ms" % exchange(20, 20))
print("attacker holds the request 80 ms:")
print("           100/20 ms: offset %+.1f ms, delay %d ms" % exchange(100, 20))
print("attacker holds the reply 80 ms:")
print("           20/100 ms: offset %+.1f ms, delay %d ms" % exchange(20, 100))
```
*The client's clock is exactly right. An attacker only delays packets in one direction and does not change a single bit. That delay shifts the computed offset by half the extra delay.*

```
symmetric 20/20 ms:  offset +0.0 ms, delay 40 ms
attacker holds the request 80 ms:
           100/20 ms: offset +40.0 ms, delay 120 ms
attacker holds the reply 80 ms:
           20/100 ms: offset -40.0 ms, delay 120 ms
```
*Output when run (Python 3.15).*

**Animation: Delay attack: offset error versus one-way delay added**
1. With 20 ms each way, an attacker who holds the request for x ms makes the client compute an offset error of x/2. At x = 80 the error is 40 ms, matching the script.
2. The error can never exceed half the measured round trip, (2 x base + x)/2. Clients reject servers whose round trip exceeds MAXDIST (by default one second), so the error stays under half a second per source.
3. On a slower path (base 60 ms each way) the bound is larger for the same x. More, and closer, independent time sources limit how far one delayed path can pull the clock.

**NTS** (Network Time Security, [RFC 8915](https://www.rfc-editor.org/rfc/rfc8915), 2020) adds cryptography to client-server NTP. NTS has two parts:

1. **NTS-KE** (NTS Key Establishment) on TCP port 4460. A TLS handshake authenticates the server with an ordinary X.509 certificate. Implementations "MUST NOT negotiate TLS versions earlier than 1.3". Keys are extracted from the TLS session. The server hands over a supply of **cookies** (it SHOULD send eight). Then the TLS connection closes.
2. **NTP with NTS extension fields** on UDP 123. Each request carries one cookie and an authentication tag computed with the extracted keys. Each reply is authenticated and carries a fresh encrypted cookie.

The cookie contains the keys, encrypted under a key that only the server knows. So the server keeps no per-client state. The client uses each cookie once, and that also gives **unlinkability**: nobody can track a phone that moves between networks by the cookie it presents.

**Animation: NTS: one TLS handshake, then authenticated NTP**
1. NTS-KE over TLS 1.3 on TCP 4460. The client verifies the server certificate like any TLS client.
2. Inside TLS: protocol and algorithm agreed (AES-SIV-CMAC-256 is mandatory to support), and eight cookies plus the NTP server's address are delivered. Both sides export keys from TLS.
3. Time request on UDP 123 with one cookie and an authentication tag. The server opens the cookie with its secret key to recover the client's keys.
4. The reply is authenticated and includes a new cookie, encrypted so an observer cannot link it to the old one. A forged or altered reply fails the tag check.
5. NTS stripping: an attacker blocks NTS-KE or sends fake NAK replies, hoping the client falls back to plain NTP. RFC 8915 says clients SHOULD NOT revert without explicit user action.

> **warn:** NTS stops forged and altered time replies. NTS cannot stop delay attacks, because a delayed packet is still authentic. RFC 8915 limits the damage to at most MAXDIST/2. The RFC suggests several time sources or several network paths. Combine NTS with multiple servers, and alert on large clock steps.

**Bootstrapping.** NTS-KE uses TLS. But TLS checks certificate validity against the clock that NTS is trying to set. RFC 8915 section 8.5 lists these mitigations:

- Check whether trusted software has already set the time.
- Allow administrators to require strict validation (for devices with a battery-backed clock).
- Periodically save the current time. Then never accept a certificate whose `notAfter` is earlier than the last saved time.

**Defender view.**

- Use NTS-capable servers where your clients support NTS.
- Keep at least three independent sources.
- Restrict who can query or control your own NTP servers. Old NTP management queries such as monlist were a source of DDoS amplification, as the amplification table in the prerequisite course showed.
- Alert on large step changes of system time in host logs.

**Quiz:** An attacker sits on the path between a client and its NTS server. The attacker cannot break the cryptography. What can they still do to the client's clock?
A. Nothing, because NTS makes time synchronisation fully secure
B. Replace the time in the reply with any value
C. Replay an old reply to set the clock back by days
D. Delay packets asymmetrically, shifting the computed offset by up to half the round-trip delay

*Answer:* D. Delay packets asymmetrically, shifting the computed offset by up to half the round-trip delay. Delays leave packets authentic, so NTS cannot detect them. Half the round trip is the limit on the offset error (MAXDIST/2 at most). If the attacker rewrites the time or replays an old reply, the packet fails NTS's authentication and request-response matching.

**Quiz:** Why does an NTS server not need to store anything per client after NTS-KE?
A. The server derives each client's keys from the client's IP address
B. NTP has no keys, only TLS does
C. The client stores the session keys inside cookies that are encrypted under a key only the server knows, and sends one back with each request
D. The server keeps the TLS session open forever

*Answer:* C. The client stores the session keys inside cookies that are encrypted under a key only the server knows, and sends one back with each request. RFC 8915 puts all state on the client. Each cookie carries the keys, encrypted for the server. So one server can serve huge numbers of clients. Fresh cookies in each reply also prevent the tracking of a moving client.

## Lesson 15: Encrypting email itself: S/MIME, OpenPGP and EFAIL (2018)

TLS protects a message only while it travels. As the EFAIL authors put it, "the emails are processed and stored in plaintext on the servers". To protect the message itself, the sender encrypts it for each recipient's public key. The sender also signs it with their own private key. Two standards do this:

- **S/MIME** (Secure/Multipurpose Internet Mail Extensions, version 4.0 in [RFC 8551](https://www.rfc-editor.org/rfc/rfc8551)): adds security to MIME, the format that lets email carry attachments and HTML. Keys come in X.509 certificates from certificate authorities, as in the prerequisite course.
- **OpenPGP** ([RFC 9580](https://www.rfc-editor.org/rfc/rfc9580), 2024): the open standard based on **PGP** (Pretty Good Privacy), a family of software systems developed by Philip R. Zimmermann. OpenPGP requires no certificate authority. Users exchange public keys themselves. They can vouch for each other's keys with certification signatures.

Both standards use **hybrid encryption**. A random symmetric key encrypts the message. Then that key is encrypted to each recipient's public key and to the sender's own.

**EFAIL** (2018) showed how to make a victim's own mail client leak the plaintext of encrypted emails. Its authors were Damian Poddebniak, Christian Dresen, Jens Müller, Fabian Ising, Sebastian Schinzel, Simon Friedberger, Juraj Somorovsky and Jörg Schwenk (USENIX Security 2018, [efail.de](https://efail.de/)).

The attacker must first get an encrypted email, possibly years earlier. For example, they can take it from a compromised mailbox or server, or intercept it in traffic. They then modify the email and send it to the victim. The victim's client decrypts it, then "loads any external content, thus exfiltrating the plaintext to the attacker". Exfiltration means that stolen data leaves the victim's system.

There were two variants:

1. **Direct exfiltration**: bugs in how Apple Mail, iOS Mail and Thunderbird joined decrypted parts with HTML parts from the attacker. The plaintext ended up inside the address of an external image that the client fetched. This variant was a client bug, and vendors fixed it.
2. **CBC/CFB gadgets**: a flaw in the standards themselves. The encryption modes that the standards use are malleable: CBC in S/MIME, and CFB (Cipher Feedback, a CBC-like chained mode) in OpenPGP.

**Malleability** means that an attacker can change ciphertext so that the plaintext changes in a predictable way. In CBC (from the prerequisite course), each plaintext block is $P_i = D_K(C_i) \oplus C_{i-1}$. If the attacker flips bits in $C_{i-1}$, the same bits flip in $P_i$. The attacker does not need the key. If the attacker knows one plaintext block, they can turn it into any block they choose.

S/MIME messages usually begin with a predictable header such as "Content-type: multipart/signed". That header gives exactly the known block. The EFAIL authors used it to build blocks of their choice inside the encrypted message. These blocks injected HTML that sends the rest of the decrypted message to the authors' server. In tests, one crafted S/MIME email could break up to 500 encrypted emails at once. Exfiltration channels existed in 25 of 35 S/MIME clients and 10 of 28 OpenPGP clients.

```
# Why EFAIL's gadgets work on CBC and fail on AEAD (pip install cryptography)
import os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key, iv = os.urandom(16), os.urandom(16)
known = b"Content-type: mu"            # 16 bytes the attacker can guess
msg = known + b"ltipart/signed; secret text...."

enc = Cipher(algorithms.AES(key), modes.CBC(iv)).encryptor()
ct = enc.update(msg[:32]) + enc.finalize()        # two blocks

# P1 = Decrypt(C1) XOR IV. Changing the IV changes P1 the same way.
wanted = b"<harmless-text!>"                     # any 16 bytes
new_iv = bytes(i ^ k ^ w for i, k, w in zip(iv, known, wanted))

dec = Cipher(algorithms.AES(key), modes.CBC(new_iv)).decryptor()
print("CBC decrypts to:", dec.update(ct) + dec.finalize())

# The same edit on AES-GCM ciphertext is detected and nothing is released
nonce = os.urandom(12)
g = AESGCM(key).encrypt(nonce, msg, None)
tampered = bytes([g[0] ^ 1]) + g[1:]
try:
    AESGCM(key).decrypt(nonce, tampered, None)
except Exception as e:
    print("GCM decrypt:", type(e).__name__)
```
*This code shows the textbook CBC property behind the gadgets. With a known first block, an edit to the IV rewrites that block to any 16 bytes, here a harmless string. The same edit on AES-GCM ciphertext fails authentication, and nothing is released.*

```
CBC decrypts to: b'<harmless-text!>ltipart/signed; '
GCM decrypt: InvalidTag
```
*Output when run (Python 3.15).*

**Animation: A CBC block pair as a gadget (simplified)**
1. Ciphertext blocks C0 (acting as IV) and C1. The attacker does not know the key but guesses that P1 is "Content-type: mu", the usual start of the message.
2. XOR C0 with the known text and with chosen text: P1 now decrypts to the chosen text. In the real attack the pair (C0', C1) is copied wherever a chosen block is needed; the block before each copy decrypts to garbage, which EFAIL hides in the HTML.
3. Chosen blocks spell an HTML image tag whose address is left open; the original blocks follow. In the rendered email, the secret text becomes part of the image address.
4. With authenticated encryption (AES-GCM in S/MIME 4.0, v2 SEIPD in OpenPGP) any edit fails the tag check, and the client must show an error, not the plaintext.

**Why OpenPGP was partly protected.** OpenPGP already had an **MDC** (Modification Detection Code): a hash over the plaintext that detects changes. But the researchers found clients that only *warned* about a bad MDC. These clients still showed the modified plaintext, and that let the attack through. The lesson is about release: never show, parse or act on decrypted data before its integrity is confirmed.

**What changed in the standards:**

- S/MIME 4.0 (RFC 8551) added **AuthEnvelopedData** with AES-GCM and ChaCha20-Poly1305: authenticated encryption for messages.
- OpenPGP (RFC 9580) defines the **v2 SEIPD** packet (Symmetrically Encrypted and Integrity Protected Data, version 2) with AEAD modes. The old unprotected packet type "is deprecated and MUST NOT be generated". If an AEAD tag fails, implementations "MUST NOT attempt to parse nor release decrypted data to the user".

> **key:** The root cause of EFAIL was the release of unauthenticated plaintext into an active renderer (HTML that fetches URLs). Authenticated encryption plus a strict rule (verify first, show nothing on failure) removes the gadget attack. If you disable remote content in the client, you remove the easiest exfiltration channel.

**Defender view.** The authors gave advice for three time frames:

- Short term: decrypt outside the mail client, or at least disable HTML rendering and remote content.
- Medium term: patch clients.
- Long term: fix the standards. RFC 8551 and RFC 9580 made those fixes.

Here is a sign of attempted EFAIL in a mailbox: malformed emails with unclosed image tags followed by encrypted content. Note that signatures do not help. Clients displayed decrypted content whether or not a signature was valid. Also, an attacker can re-sign the altered ciphertext under their own name.

**Post-quantum.** Encrypted email is stored for years, so it is exposed to "store now, decrypt later". RFC 9936 (March 2026) defines ML-KEM in CMS (Cryptographic Message Syntax, the message format under S/MIME). RFC 9980 (June 2026) adds post-quantum algorithms to OpenPGP. NIST IR 8547 sets dates of 2030 and 2035 for RSA and elliptic curves. Those dates apply to long-lived email keys too.

**Quiz:** DKIM (DomainKeys Identified Mail) and DMARC (Domain-based Message Authentication, Reporting and Conformance) are email checks. They let a receiver check that an email really comes from the domain it names. Why does a valid DKIM or DMARC result not protect against EFAIL?
A. Because the attacker sends the altered ciphertext in a new email from their own domain, which can pass DKIM and DMARC for that domain
B. Because DKIM uses MD5
C. Because DMARC only applies to S/MIME, not OpenPGP
D. It does protect: EFAIL emails always fail DMARC

*Answer:* A. Because the attacker sends the altered ciphertext in a new email from their own domain, which can pass DKIM and DMARC for that domain. DKIM and DMARC authenticate the sending domain, not the encrypted content. The EFAIL FAQ explains the attack: the attacker copies the ciphertext into a new message. The attacker sends that message under their own name with valid SPF, DKIM and DMARC. SPF (Sender Policy Framework) lists the servers allowed to send for a domain.

**Quiz:** An OpenPGP library decrypts an AEAD-protected message and the authentication tag fails on the final chunk. According to RFC 9580, what must it do?
A. Show the plaintext with a warning banner
B. Not parse or release the decrypted data, and halt with an error
C. Show only the first half of the plaintext
D. Retry decryption with CFB mode

*Answer:* B. Not parse or release the decrypted data, and halt with an error. RFC 9580 says: if the AEAD authentication tag fails, the implementation "MUST NOT attempt to parse nor release decrypted data to the user, and it MUST halt with an error". A warning with the plaintext is exactly the behaviour that let EFAIL through the MDC. (In streaming mode, an implementation may release chunks that it authenticated before a truncation, with a clear error.)

## Lesson 16: VPN leaks and TunnelVision (CVE-2024-3661): routes beat tunnels

A VPN client does not encrypt traffic automatically. It creates a virtual network interface (often `tun0` or `wg0`). Then it adds **routes** that send traffic to that interface. If the operating system routes a packet somewhere else, that packet leaves unencrypted. A **VPN leak** is traffic that you expected inside the tunnel, but that went out another way.

Routing picks the **most specific** matching route: the route with the longest prefix. A full-tunnel VPN typically installs one of two route sets:

- a default route `0.0.0.0/0` through the tunnel, or
- two half-routes `0.0.0.0/1` and `128.0.0.0/1`. Together they cover all addresses, and they beat the network's `/0` default route.

The VPN also adds an exception route. This route sends traffic for the VPN server's own address through the physical interface.

In May 2024, Dani Cronce and Lizzie Moratti of Leviathan Security Group published [TunnelVision](https://www.leviathansecurity.com/blog/tunnelvision), CVE-2024-3661. Leviathan Security Group is a security consultancy. NVD's description: "DHCP can add routes to a client's routing table via the classless static route option (121). VPN-based security solutions that rely on routes to redirect traffic can be forced to leak traffic over the physical interface."

**DHCP option 121** ([RFC 3442](https://www.rfc-editor.org/rfc/rfc3442), 2002) lets a DHCP server push static routes to clients. An example route is "reach 10.20.0.0/16 via 192.168.1.5". The option names a network and a router, but no interface. So the client installs the route on the interface where it heard DHCP: the physical interface.

The prerequisite course showed how a rogue DHCP server gets clients to accept its leases. The rogue server races the real server, or it starves the real server first.

```
from ipaddress import ip_address, ip_network

# A full-tunnel VPN's routes (example from Leviathan's TunnelVision post)
routes = [
    ("0.0.0.0/0",      "eth0, gateway 192.168.1.1"),   # DHCP default route
    ("0.0.0.0/1",      "tun0 (VPN)"),
    ("128.0.0.0/1",    "tun0 (VPN)"),
    ("12.34.56.78/32", "eth0, gateway 192.168.1.1"),   # the VPN server itself
]

def lookup(dst):                    # most specific (longest) prefix wins
    hits = [(ip_network(n).prefixlen, out) for n, out in routes
            if ip_address(dst) in ip_network(n)]
    return max(hits)[1]

def show(title):
    print(title)
    for dst in ["93.184.215.14", "203.0.113.9", "12.34.56.78"]:
        print(f"  {dst:<14} uses {lookup(dst)}")

show("Before:")
# A rogue DHCP server answers a lease renewal with option 121 routes.
# The client installs them on the interface it heard DHCP on: eth0.
routes += [("0.0.0.0/2",   "eth0, attacker gateway"),
           ("64.0.0.0/2",  "eth0, attacker gateway"),
           ("128.0.0.0/2", "eth0, attacker gateway"),
           ("192.0.0.0/2", "eth0, attacker gateway")]
show("After option 121 pushes four /2 routes:")
```
*A toy routing table with longest-prefix matching. The four /2 routes are more specific than the VPN's /1 routes. So ordinary traffic leaves through the physical interface. The exception route for the VPN server keeps the tunnel itself up.*

```
Before:
  93.184.215.14  uses tun0 (VPN)
  203.0.113.9    uses tun0 (VPN)
  12.34.56.78    uses eth0, gateway 192.168.1.1
After option 121 pushes four /2 routes:
  93.184.215.14  uses eth0, attacker gateway
  203.0.113.9    uses eth0, attacker gateway
  12.34.56.78    uses eth0, gateway 192.168.1.1
```
*Output when run (Python 3.15).*

**Animation: The client's routing decision for 93.184.215.14**
1. VPN connected. Routes that match the destination: the DHCP default /0 via eth0 and the VPN's 0.0.0.0/1 via tun0. The /1 is longer, so the packet enters the tunnel.
2. The attacker's DHCP server answers a lease renewal with option 121 routes: 0/2, 64/2, 128/2 and 192/2, all via its own gateway (192/2 is not drawn). The client installs them on eth0.
3. 93.184.215.14 now matches 64.0.0.0/2, longer than any VPN route. The packet goes out eth0 unencrypted, through the attacker's gateway.
4. The VPN's control channel to its server still works, so the client shows Connected and its kill switch (a client setting that blocks all traffic when the tunnel drops) does not trip. Leviathan stresses that users "continue to show as connected".

**Who was affected.** Leviathan observed that TunnelVision affects any operating system whose DHCP client implements option 121. This includes Windows, Linux, iOS and macOS. Android was "uniquely unaffected" because it does not implement option 121. VPNs that "solely rely on routing rules" are vulnerable, whatever their tunnel protocol, because the tunnel only receives what the host routes into it.

Leviathan believes the behaviour may have been possible since 2002. Others had noted the effect of option 121 on VPNs as far back as 2015.

**The leaked traffic** loses the protection of the VPN, but application encryption still holds. Leviathan notes that most traffic is already inside TLS. So the attacker mainly learns destinations and protocols. Many VPN users want to hide exactly that information.

**Fixes and mitigations, with their limits (from Leviathan's write-up):**

- **Network namespaces** (Linux): put the physical interface in a separate namespace that applications cannot route into. Then only the VPN interface is reachable. [WireGuard's documentation](https://www.wireguard.com/netns/) describes this setup. Leviathan calls it a complete fix, but it is Linux-specific.
- **Host firewall rules** that drop all traffic on the physical interface, except DHCP and the VPN server. These rules stop the leak. But the pushed routes now cause a selective denial of service. Also, the pattern of dropped traffic is a side channel that reveals destinations.
- **Ignoring option 121 while the VPN is up.** This works (it is why Android was unaffected), but it can break legitimate networks. It must also be mandatory. Otherwise an attacker only needs to block connectivity until the user turns option 121 back on.

NIST SP 800-77 adds the enterprise view. It says that split tunnelling is "strongly discouraged". Split tunnelling sends only some traffic through the VPN. NIST also says that hosts should support enabling only the IPsec interface while IPsec is in use.

> **tip:** **Defender view.** *Prevent*: on networks you control, DHCP snooping (prerequisite course) stops rogue DHCP servers. On untrusted networks, use VPN clients with namespace isolation or strict firewall lockdown, and test them.
> 
> *Detect*: compare `ip route` (or `route print` on Windows) before and after you join a network. Two signs are a warning:
> 
> - unexpected /1 to /4 routes on the physical interface while a VPN is up
> - DHCP leases with option 121 on guest Wi-Fi

**Quiz:** A laptop's VPN installs 0.0.0.0/1 and 128.0.0.0/1 through tun0. A DHCP server pushes 0.0.0.0/1 and 128.0.0.0/1 through the cafe gateway on wlan0. Which statement is right?
A. The VPN routes always win because the VPN installed them first
B. DHCP cannot install routes that overlap a VPN's routes
C. The host drops the traffic because the routes conflict
D. Both sets have the same prefix length. Route metric or order breaks the tie, an unreliable defence. Pushed /2 routes would win outright.

*Answer:* D. Both sets have the same prefix length. Route metric or order breaks the tie, an unreliable defence. Pushed /2 routes would win outright.. The longest prefix wins. When lengths are equal, secondary rules such as metrics decide, and these rules vary by operating system. An attacker who wants certainty pushes routes more specific than the VPN's routes. So the fix is isolation (namespaces or firewall), not route tricks.

**Quiz:** Why does a VPN kill switch typically not trigger during TunnelVision?
A. Because kill switches only watch DNS
B. Because DHCP disables the kill switch
C. Because the VPN's control channel and the route to the VPN server keep working, so the client still sees a healthy connection
D. Because the attacker stops the VPN process

*Answer:* C. Because the VPN's control channel and the route to the VPN server keep working, so the client still sees a healthy connection. Kill switches react when the tunnel goes down. TunnelVision leaves the tunnel up and steers other traffic around it. The exception route for the VPN server still uses the physical interface, as intended.

## Lesson 17: Choosing and auditing secure protocols, and the post-quantum plan

This final lesson turns the course into decisions and checks you can run. Start with the choice of VPN protocol. The guidance below comes from NIST SP 800-77 Rev. 1 and the WireGuard paper:

- **IPsec with IKEv2**: the IETF standard. It is the usual choice for site-to-site links between gateways from different vendors. It has many options, so audit the configuration (lesson 5).
- **WireGuard**: a small code base, one fixed cipher suite and very little to configure. Peers are raw public keys, so you need your own way to distribute and revoke keys at scale.
- **TLS-based VPNs** such as OpenVPN: they run in user space on top of TLS and its certificates. The WireGuard paper criticises their size and complexity.
- **Never** PPTP (Point-to-Point Tunneling Protocol). NIST says it "should not be used" and, if used anyway, "should be considered a plaintext protocol". L2TP (Layer 2 Tunneling Protocol) depends on IPsec for confidentiality and integrity. So L2TP is acceptable only as L2TP/IPsec.

**The gateway is the target.** A remote-access VPN gateway accepts connections from the whole internet before anyone has logged in. Attackers have repeatedly taken over VPN appliances through their software. In January 2024, Volexity found attackers chaining two bugs in Ivanti Connect Secure gateways: an authentication bypass (CVE-2023-46805) and command injection (CVE-2024-21887). The chain let them run commands with no login.

The protocol may be sound while the web login page in front of it is not. Patch gateways first, and restrict their management interfaces. Send their logs somewhere that attackers cannot erase them.

Then audit every secure protocol you run with the same five questions:

1. **Version**: IKEv2 not IKEv1, SNMPv3 not v2c, TLS 1.3 for RADIUS, TACACS+ and NTS, OpenSSH 9.6 or later.
2. **Algorithms**: no DES, 3DES, MD5-based authentication or tiny DH groups; AEAD where available.
3. **Authentication**: certificates or long random keys; no group PSKs; host keys verified.
4. **Leaks and fallbacks**: does it fail closed (strict KEX, no NTS stripping, no VPN leaks)?
5. **Logs**: are failures recorded and watched?

```
# Which key exchange will this ssh client offer first, and is it
# post-quantum hybrid? Reads the effective config with `ssh -G`.
import subprocess

PQ = ("mlkem768x25519-sha256", "sntrup761x25519-sha512")
cfg = subprocess.run(["ssh", "-G", "example.com"], capture_output=True,
                     text=True).stdout
opts = dict(line.split(" ", 1) for line in cfg.splitlines() if " " in line)

kex = opts["kexalgorithms"].split(",")
print("first choice:", kex[0], "| PQ hybrid:", kex[0].startswith(PQ))
print("non-PQ fallbacks still offered:", len([k for k in kex
                                              if not k.startswith(PQ)]))
cbc = [c for c in opts["ciphers"].split(",") if c.endswith("-cbc")]
print("CBC ciphers offered:", cbc or "none")
print("strict host key checking:", opts["stricthostkeychecking"])
```
*A tiny check of what this machine's ssh client offers. It uses `ssh -G` to print the client's effective configuration. Real audits use dedicated tools such as ssh-audit; this code only shows the idea.*

```
first choice: mlkem768x25519-sha256 | PQ hybrid: True
non-PQ fallbacks still offered: 9
CBC ciphers offered: none
strict host key checking: ask
```
*Output on the author's machine (OpenSSH 10.3). The nine classical fallbacks are why OpenSSH warns when a server negotiates one of them.*

**Animation: An audit pass over one site's secure protocols**
1. Start with an inventory: every VPN gateway, SSH endpoint, AAA server, SNMP agent and time source, including ones embedded in appliances.
2. Versions and algorithms: nmap's ssh2-enum-algos and ike-version scripts, ssh-audit and the Terrapin scanner show what each service offers. Defenders run them against their own systems.
3. Authentication: PSK strength, group PSKs, RADIUS and TACACS+ secrets, Message-Authenticator required on both sides, SNMPv3 authPriv only.
4. Fail-closed behaviour: VPN leak tests on hostile networks (TunnelVision lab), strict KEX on both ends, NTS without silent fallback.
5. Logs: IKE authentication failures, ESP integrity and replay drops, RADIUS rejects, SNMP auth and time window failures, clock steps. Forwarded off the device.
6. Post-quantum plan: list every long-lived key exchange and key, and record which already use hybrids (SSH) and which still need them (IKE, email).

**Tools, and what their output means.** The [nmap](https://nmap.org/) scripts [ssh2-enum-algos](https://nmap.org/nsedoc/scripts/ssh2-enum-algos.html) and [ike-version](https://nmap.org/nsedoc/scripts/ike-version.html) list a server's SSH algorithms and identify IKE implementations. [ssh-audit](https://github.com/jtesta/ssh-audit) grades SSH algorithms and flags Terrapin exposure. On a WireGuard host, `wg show` prints each peer's endpoint, allowed IPs and latest handshake. Peers that exchange traffic handshake again about every two minutes. So a latest handshake that is hours old means the peer has sent nothing since then.

Defenders see these scans as bursts of short connections to UDP 500 and TCP 22. Run the scans only against systems you own or have written permission to test.

**The post-quantum to-do list.** NIST IR 8547 (final, October 2026) deprecates RSA, finite-field Diffie-Hellman and elliptic-curve cryptography after 2030 and disallows them after 2035. Recorded VPN traffic is the obvious "store now, decrypt later" target.

- **SSH**: already done if both ends run OpenSSH 9.0 or later; hybrids are the default (lesson 8).
- **IKEv2**: [RFC 9370](https://www.rfc-editor.org/rfc/rfc9370) (2023) lets IKE_INTERMEDIATE exchanges add extra key exchanges, such as a post-quantum KEM, to the classic Diffie-Hellman. Until vendors deploy those, RFC 8784 and RFC 9867 mix in a **PPK** (post-quantum pre-shared key), which NIST SP 800-77 also describes.
- **WireGuard**: the optional PresharedKey per peer.
- **TLS VPNs, RADIUS/TLS, NTS**: follow TLS's ML-KEM hybrids (RFC 10024, from the prerequisite course).
- **Email**: RFC 9936 and RFC 9980 (lesson 15).

**Practise legally.** Test only systems you own or have written permission to test.

- The Wireshark wiki's [sample captures](https://wiki.wireshark.org/SampleCaptures) include IKEv2 and ESP exchanges (with decryption keys), authenticated and encrypted SNMPv3 packets, and RADIUS and SSH sessions. Open them and find every field this course named.
- Build a lab with two virtual machines: a WireGuard tunnel, then an IPsec tunnel, and watch both with Wireshark. Push an option 121 route from your own DHCP server in the lab, and see whether your VPN client leaks.
- You play [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) entirely over SSH. [Blue Team Labs Online](https://blueteamlabs.online/) and [CyLab Security Academy](https://cylabacademy.org/) offer free defensive and network challenges.

**Quiz:** A company runs a strong IKEv2 configuration with certificates, but its VPN gateway's web login page has an unpatched authentication bypass. Which statement is right?
A. The gateway is at risk: attackers can compromise an internet-facing appliance through its software, whatever protocol it speaks
B. The VPN is safe because the IPsec cryptography is strong
C. Only users who log in through the web page are at risk
D. IKEv2 encrypts the web login page, so attackers cannot reach the bug

*Answer:* A. The gateway is at risk: attackers can compromise an internet-facing appliance through its software, whatever protocol it speaks. The protocol and the product are separate. Attackers have repeatedly taken over VPN appliances through bugs in their web components, then harvested credentials and moved inward. Patch and monitor the appliance itself.

**Quiz:** Which change protects recorded IKEv2 VPN traffic against a future quantum computer soonest, without waiting for vendors to deploy new key exchange methods?
A. Moving from Diffie-Hellman group 14 to group 21
B. Mixing a high-entropy post-quantum pre-shared key (PPK) into IKEv2, per RFC 8784
C. Switching ESP from AES-CBC to AES-GCM
D. Shortening the IKE SA lifetime to one hour

*Answer:* B. Mixing a high-entropy post-quantum pre-shared key (PPK) into IKEv2, per RFC 8784. A quantum computer would break any Diffie-Hellman group, classic or elliptic-curve. A PPK mixed into the key derivation keeps session keys secret as long as the PPK stays secret. AES-GCM and shorter lifetimes do not change the key exchange.

## Sources

- [RFC 4301: Security Architecture for the Internet Protocol](https://www.rfc-editor.org/rfc/rfc4301)
- [RFC 4303: IP Encapsulating Security Payload (ESP)](https://www.rfc-editor.org/rfc/rfc4303)
- [RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)](https://www.rfc-editor.org/rfc/rfc7296)
- [NIST SP 800-77 Rev. 1: Guide to IPsec VPNs](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-77r1.pdf)
- [CERT/CC VU#640184: Juniper ScreenOS administrative access and VPN decryption](https://kb.cert.org/vuls/id/640184)
- [Jason A. Donenfeld: WireGuard, Next Generation Kernel Network Tunnel (whitepaper)](https://www.wireguard.com/papers/wireguard.pdf)
- [WireGuard: Protocol and Cryptography](https://www.wireguard.com/protocol/)
- [Trevor Perrin: The Noise Protocol Framework](https://noiseprotocol.org/noise.html)
- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253)
- [Terrapin Attack (Baumer, Brinkmann, Schwenk)](https://terrapin-attack.com/)
- [Terrapin Attack: Breaking SSH Channel Integrity By Sequence Number Manipulation (arXiv)](https://arxiv.org/abs/2312.12422)
- [OpenSSH 9.6 release notes (strict KEX)](https://www.openssh.com/txt/release-9.6)
- [OpenSSH: Post-Quantum Cryptography](https://www.openssh.com/pq.html)
- [Erlang/OTP advisory GHSA-37cp-fgq5-7wc2 (CVE-2025-32433)](https://github.com/erlang/otp/security/advisories/GHSA-37cp-fgq5-7wc2)
- [RFC 2865: Remote Authentication Dial In User Service (RADIUS)](https://www.rfc-editor.org/rfc/rfc2865)
- [Blast-RADIUS (CVE-2024-3596): site, FAQ and paper](https://www.blastradius.fail/)
- [RFC 9887: TACACS+ over TLS 1.3](https://www.rfc-editor.org/rfc/rfc9887)
- [RFC 3414: User-based Security Model (USM) for SNMPv3](https://www.rfc-editor.org/rfc/rfc3414)
- [RFC 8915: Network Time Security for the Network Time Protocol](https://www.rfc-editor.org/rfc/rfc8915)
- [EFAIL: Breaking S/MIME and OpenPGP Email Encryption using Exfiltration Channels](https://efail.de/)
- [RFC 9580: OpenPGP](https://www.rfc-editor.org/rfc/rfc9580)
- [Leviathan Security: TunnelVision (CVE-2024-3661)](https://www.leviathansecurity.com/blog/tunnelvision)
- [NVD: CVE-2024-3661](https://nvd.nist.gov/vuln/detail/CVE-2024-3661)
- [NIST IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final)
