# End-to-end encrypted messaging: Signal protocol and MLS

How X3DH, PQXDH, the Double Ratchet, sealed sender, key transparency, sender keys and MLS work, and how Matrix, Threema, Telegram, backups, linked devices and Signalgate showed where messaging fails.

Security · Advanced · 22 lessons · about 270 minutes · https://devdump.katkode.com/courses/e2e-encrypted-messaging

Why it matters: Applied crypto niche; university crypto courses cover messaging protocols.

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md), [TLS and PKI in practice](https://devdump.katkode.com/courses/tls-pki.md)

## What you will learn

- Explain what end-to-end encryption protects against (network, server) and what it does not (devices, metadata, backups)
- Compute an X3DH or PQXDH shared key and explain why prekeys are signed, deleted and typed
- Trace the Double Ratchet and show how it gives forward secrecy and post-compromise security, and where it stops
- Explain safety numbers and key transparency and how they detect a key-substituting server
- Compare pairwise fan-out, sender keys and MLS ratchet trees, and explain why membership must be authenticated
- Analyse metadata, multi-device and backup designs, including sealed sender's limits and linked-device phishing
- Explain the root causes of the Matrix, Threema, Telegram and TeleMessage failures and review a messenger systematically

## Lesson 1: What end-to-end encryption promises, and against whom

Alice sends Bob a message through a chat app. The message passes through Alice's phone, the Wi-Fi, an internet provider, the app company's servers, more networks and finally Bob's phone. **Transport encryption** such as TLS (Transport Layer Security, the protocol from tls-pki) protects each hop, but the server at the middle decrypts, stores and re-encrypts. Whoever runs, hacks or subpoenas that server can read everything.

**End-to-end encryption** (E2EE) moves the keys to the two *ends*, the endpoints (the devices of the people talking). Messages are encrypted on Alice's phone with keys only Alice's and Bob's devices hold, and the server only ever handles ciphertext. The name says where encryption starts and stops: end to end, not hop by hop.

A secure messenger is judged against four kinds of attacker. Write them down before reading any protocol:

- **The network**: anyone on the path (a café Wi-Fi owner, an internet provider, a state tapping cables). E2EE plus TLS defeats reading and tampering here.
- **The server**: the provider itself, an insider, a hacker inside it, or a court order served on it. This is the attacker E2EE exists for. The server still routes messages, hands out public keys and keeps group lists, so it stays powerful.
- **The device**: malware, a seized unlocked phone, a linked laptop, a cloud backup. If an attacker controls an endpoint, E2EE has nothing left to protect: the plaintext is right there.
- **Metadata**: who talks to whom, when, how often, from which IP address, in which groups. Encrypting content does not hide any of this by default.

**Animation: Who can read what, with TLS only and with E2EE**
1. TLS only: each hop is encrypted, but the server holds the keys for both hops and sees plaintext (red).
2. E2EE: the message is encrypted on Alice's phone with keys only the two phones hold. The server relays ciphertext it cannot open.
3. The server still sees metadata: sender and recipient accounts, times, sizes and IP addresses, unless the design hides them.
4. Device compromise: spyware on Bob's phone reads messages after decryption. No protocol in this course stops that.

**Two real cases of the device attacker.** In May 2019 WhatsApp disclosed [CVE-2019-3568](https://nvd.nist.gov/vuln/detail/CVE-2019-3568), a buffer overflow in its VoIP (voice over IP) stack: a "specially crafted series of RTCP packets sent to a target phone number" (RTCP is the RTP Control Protocol that accompanies call audio) allowed remote code execution, so a call that was never answered could plant spyware. In September 2021 the [Citizen Lab](https://citizenlab.ca/2021/09/forcedentry-nso-group-imessage-zero-click-exploit-captured-in-the-wild/), a research lab at the University of Toronto, found FORCEDENTRY (CVE-2021-30860) on a Saudi activist's iPhone: a zero-click exploit (one that needs no action from the victim) by NSO Group, an Israeli spyware vendor, against iMessage's image rendering, used to install the Pegasus spyware; Apple fixed it in iOS 14.8.

In both cases the encryption was untouched. The attacker went around it by owning the endpoint, which then read messages like the user does.

> **key:** E2EE protects message content against the network and the server. It does not protect against a compromised device, and by itself it does not hide metadata. Every later lesson either narrows the server's remaining power (keys, membership, metadata) or limits the damage when a device or key is stolen.

> **warn:** Misconception: "the app is end-to-end encrypted, so the conversation is private." Encryption says nothing about who is *in* the conversation, what the devices do with plaintext, where backups go, or who can see that you talk. Most real failures in this course happen in exactly those places.

> **tip:** Defender view: for a high-risk user, the biggest wins are endpoint hygiene (updates, Apple's Lockdown Mode, an optional extreme setting that limits features targeted by mercenary spyware, or similar hardening), checking linked devices, and choosing backup settings deliberately. Protocol choice matters, but spyware and stolen backups are the common path to message content.

**Quiz:** A provider says its messages are "encrypted in transit and at rest". Which attacker can this design still let read messages?
A. Someone sniffing the café Wi-Fi
B. Nobody, since both transit and storage are encrypted
C. Only someone with the user's unlocked phone
D. The provider, or anyone who compromises or compels its servers

*Answer:* D. The provider, or anyone who compromises or compels its servers. In transit and at rest means the provider decrypts at its servers and holds the storage keys. Only end-to-end encryption keeps the keys off the server. The Wi-Fi sniffer is stopped by TLS; the unlocked phone is a device attacker that defeats any design.

**Quiz:** Spyware on a phone reads Signal messages. What failed?
A. The Double Ratchet
B. The endpoint: the device was compromised and reads plaintext after decryption
C. Sealed sender
D. The server's TLS certificate

*Answer:* B. The endpoint: the device was compromised and reads plaintext after decryption. E2EE ends at the device. Malware running there sees what the user sees, as in the WhatsApp VoIP and FORCEDENTRY cases. Protocol properties are intact but irrelevant once the endpoint is owned.

## Lesson 2: Why one long-term key is not enough: forward secrecy and prekeys

The simplest E2EE design: Bob publishes one public key, and Alice encrypts every message to it. It works, and it is how classic email encryption (PGP, Pretty Good Privacy) has long been used. Its weakness is time. Bob keeps that private key for years, on a phone that may be lost, seized or hacked. An attacker who records ciphertext today and steals the key next year can read every recorded message.

The property that prevents this is **forward secrecy** (FS): compromising keys *now* does not reveal messages from *before*. tls-pki showed how TLS 1.3 gets it with ephemeral Diffie-Hellman (DH) keys deleted after the handshake. A messenger needs the same, but with a twist: Bob may be offline when Alice writes.

```
# Toy, not for production: every message is encrypted to Bob's LONG-TERM key.
import os
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey as X
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.hashes import SHA256
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

def kdf(secret):
    return HKDF(SHA256(), 32, None, b"toy-v1").derive(secret)

bob_long_term = X.generate()          # kept on Bob's phone for years

def send(plaintext):                  # Alice: fresh ephemeral key per message
    eph = X.generate()
    key = kdf(eph.exchange(bob_long_term.public_key()))
    nonce = os.urandom(12)
    return eph.public_key(), nonce, AESGCM(key).encrypt(nonce, plaintext, None)

recorded = [send(b"meet at 6"), send(b"door code 4471")]  # an eavesdropper keeps these

# A year later the attacker steals Bob's long-term private key.
for eph_pub, nonce, ct in recorded:
    key = kdf(bob_long_term.exchange(eph_pub))
    print("recovered:", AESGCM(key).decrypt(nonce, ct, None))
```
*Toy, not for production: a fresh ephemeral key per message is not enough when the other half of every DH is Bob's long-term key. Run in a scratch venv with the cryptography package.*

```
recovered: b'meet at 6'
recovered: b'door code 4471'
```
*Output when run. Every recorded message falls to one stolen key.*

**The asynchronous problem.** TLS gets forward secrecy because both sides are online and each sends a fresh ephemeral key. In messaging, Alice's first message must be encrypted while Bob's phone may be switched off. Bob cannot contribute a fresh key at that moment.

The fix is to have Bob generate fresh key pairs *in advance* and upload the public halves to the server: **prekeys**. The X3DH specification explains the name: prekeys "are so named because they are essentially protocol messages which Bob publishes to the server prior to Alice beginning the protocol run". Alice takes one prekey from the server, uses it once, and Bob deletes the matching private key after use. Now the message depends on a key that no longer exists anywhere.

**Animation: Prekeys: Bob's half of the handshake, sent in advance**
1. While online, Bob uploads an identity key, a signed prekey and a stack of one-time prekeys. The server stores only public keys.
2. Bob goes offline. Hours later Alice asks the server for a prekey bundle; the server hands out one one-time prekey and deletes it from its store.
3. Alice derives a key from the bundle plus Alice's own fresh keys, and sends the first encrypted message, which waits on the server.
4. Bob comes online, fetches the message, derives the same key, then deletes the one-time prekey's private half. A later key theft finds nothing to undo this session.

**The server becomes a key directory.** Alice now trusts the server to hand out *Bob's* keys. A malicious server could hand out its own keys instead and sit in the middle, which is the threat lessons 4, 10 and 11 deal with. Prekeys solve forward secrecy for the first message; they do not by themselves solve authentication.

> **key:** Forward secrecy needs keys that are deleted. Prekeys let the offline party contribute a fresh, later-deleted key to the first message, which is what makes asynchronous forward secrecy possible.

**Predict:** The toy code above used a fresh ephemeral key for every message. Why did that not give forward secrecy?

*Answer:* Each shared secret was DH(ephemeral, Bob's long-term key). Alice deletes the ephemeral private key, but Bob's long-term private key survives, and with it plus the ephemeral *public* key (sent in the clear) anyone can recompute the secret. A DH secret can be recomputed by anyone who holds *either* private key plus the other public key, so forward secrecy needs both private keys gone. Alice deleted hers; Bob's long-term key is the half that survives. A one-time prekey, deleted by Bob after use, removes that half too.

**Quiz:** Why can't a messenger simply run a TLS-style handshake for every first message?
A. TLS is too slow on phones
B. The recipient is often offline, so cannot send a fresh ephemeral key when the sender starts
C. TLS cannot use elliptic curves
D. Servers block TLS between phones

*Answer:* B. The recipient is often offline, so cannot send a fresh ephemeral key when the sender starts. A handshake needs both parties online. Prekeys are the recipient's handshake contribution prepared in advance, so the sender can complete key agreement alone.

## Lesson 3: X3DH step by step: four Diffie-Hellman results, one key

**X3DH** (Extended Triple Diffie-Hellman) is the key agreement Signal published in 2016, designed by Moxie Marlinspike and Trevor Perrin, the authors of Signal's protocol specifications. Its specification says it "establishes a shared secret key between two parties who mutually authenticate each other based on public keys" and "provides forward secrecy and cryptographic deniability". The "Triple DH" core comes from a 2005 paper by Caroline Kudla and Kenneth Paterson, which the spec credits.

The keys, all X25519 (Diffie-Hellman over Curve25519, from crypto-building-blocks):

- **IK** identity key: long-term, one per party. Signal also signs with it using **XEdDSA** (Signal's EdDSA-style signature scheme for X25519 keys, so one key pair does both DH and signing).
- **SPK** signed prekey: Bob's medium-term key, replaced "e.g. once a week, or once a month", with a signature by IK.
- **OPK** one-time prekey: used in one run, then deleted.
- **EK** ephemeral key: Alice's fresh key for this run.

**Animation: Which keys meet in each Diffie-Hellman**
1. Alice holds IKA and a fresh EKA. Bob's bundle offers IKB, SPKB and one OPKB.
2. DH1 = DH(IKA, SPKB) and DH2 = DH(EKA, IKB): each involves one party's identity key, so together they authenticate both parties.
3. DH3 = DH(EKA, SPKB) and DH4 = DH(EKA, OPKB) mix in keys that get deleted. The spec: DH3 and DH4 provide forward secrecy.
4. SK = KDF(DH1 || DH2 || DH3 || DH4). Bob computes the same four values from the other side, using private keys only Bob holds.

$$
SK = \mathrm{KDF}(DH_1 \,\|\, DH_2 \,\|\, DH_3 \,\|\, DH_4), \quad \mathrm{KDF}(KM) = \mathrm{HKDF}(\text{salt}=0^{32},\ \text{ikm}=\texttt{0xFF}^{32} \| KM,\ \text{info})
$$
*From the X3DH spec for X25519: HKDF with a zero salt, 32 bytes of 0xFF prepended for domain separation from XEdDSA signatures, and an application name as info. DH4 is left out if no one-time prekey was available.*

```
# Toy X3DH, not for production. Signal signs with XEdDSA using the
# identity key; a separate Ed25519 key stands in for that here.
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey as X
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey as Ed
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.hashes import SHA256
raw = lambda k: k.public_bytes_raw()
def KDF(km):  # spec: F = 32 bytes of 0xFF, salt = zeros, info = app name
    return HKDF(SHA256(), 32, b"\0" * 32, b"MyToyApp").derive(b"\xff" * 32 + km)

# Bob, earlier: identity key, signed prekey, one one-time prekey
ik_b, sig_b, spk_b, opk_b = X.generate(), Ed.generate(), X.generate(), X.generate()
bundle = {"IK": ik_b.public_key(), "SPK": spk_b.public_key(), "OPK": opk_b.public_key(),
          "sig": sig_b.sign(raw(spk_b.public_key()))}

# Alice: verify the signature (raises if bad), then four DH computations
sig_b.public_key().verify(bundle["sig"], raw(bundle["SPK"]))
ik_a, ek_a = X.generate(), X.generate()
dh1 = ik_a.exchange(bundle["SPK"])   # DH(IKA, SPKB)
dh2 = ek_a.exchange(bundle["IK"])    # DH(EKA, IKB)
dh3 = ek_a.exchange(bundle["SPK"])   # DH(EKA, SPKB)
dh4 = ek_a.exchange(bundle["OPK"])   # DH(EKA, OPKB)
sk_alice = KDF(dh1 + dh2 + dh3 + dh4)

# Bob, given IKA and EKA: the same four values, Bob's side
IKA, EKA = ik_a.public_key(), ek_a.public_key()
sk_bob = KDF(spk_b.exchange(IKA) + ik_b.exchange(EKA)
             + spk_b.exchange(EKA) + opk_b.exchange(EKA))
print("same 32-byte SK:", sk_alice == sk_bob)
```
*Both sides of X3DH with the cryptography package's X25519, Ed25519 and HKDF. Toy, not for production: Signal signs the prekey with XEdDSA using the identity key itself, so one key does both jobs.*

```
same 32-byte SK: True
```
*Output when run.*

**The initial message.** Alice deletes EKA's private key and the DH outputs, then sends IKA, EKA, which of Bob's prekeys were used, and a first ciphertext encrypted with an AEAD (authenticated encryption with associated data, from crypto-building-blocks) under SK. The associated data is **AD = Encode(IKA) || Encode(IKB)**, so the ciphertext is bound to both identities.

Bob recomputes SK and tries to decrypt. If decryption fails, Bob aborts and deletes SK. If it succeeds, Bob deletes the one-time prekey's private key. Signal then hands SK to the Double Ratchet (lessons 6 and 7), which keeps renewing keys for the rest of the conversation.

> **key:** X3DH gets authentication from DH (identity keys appear in DH1 and DH2) and forward secrecy from keys that are deleted (EK, OPK, and SPK once it is rotated out). The prekey signature exists for a narrower reason, covered next.

**Quiz:** No one-time prekeys are left on the server for Bob. What changes?
A. DH4 is omitted; forward secrecy of that SK now rests on the signed prekey's lifetime
B. The protocol fails and Alice cannot message Bob
C. Alice reuses an old one-time prekey
D. The server generates a one-time prekey for Bob

*Answer:* A. DH4 is omitted; forward secrecy of that SK now rests on the signed prekey's lifetime. The spec computes SK = KDF(DH1 || DH2 || DH3) when no OPK exists. Until Bob deletes the SPK private key (after rotation), stealing IKB and SPKB would reveal that SK. Rotating signed prekeys often limits the window.

**Quiz:** Which pair of DH values gives X3DH its mutual authentication?
A. DH3 and DH4
B. DH2 and DH4
C. Only DH1
D. DH1 and DH2

*Answer:* D. DH1 and DH2. DH1 uses Alice's identity key and DH2 uses Bob's identity key. Only the holders of those private keys can compute them, so a correct SK implies both took part. DH3 and DH4 use keys that are deleted, giving forward secrecy.

## Lesson 4: X3DH's fine print: signed prekeys, replay, deniability, misbinding

Mutual authentication already comes from DH1 and DH2, so why does Bob sign the prekey at all? The X3DH spec answers in section 4.5: without the signature, "a malicious server could provide Alice a prekey bundle with forged prekeys, and later compromise Bob's IKB to calculate SK". The spec calls this a **weak forward secrecy** attack: the server cannot read the message today, but it has arranged things so that a *later* theft of Bob's identity key unlocks it, which is exactly what forward secrecy is supposed to prevent.

```
# Toy, not for production: why Alice must verify the signed prekey.
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey as X
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey as Ed
from cryptography.exceptions import InvalidSignature
raw = lambda k: k.public_bytes_raw()

ik_b, sig_b, spk_b = X.generate(), Ed.generate(), X.generate()
honest_sig = sig_b.sign(raw(spk_b.public_key()))
fake_spk = X.generate()            # a malicious server makes its own prekey
bundle = {"IK": ik_b.public_key(), "SPK": fake_spk.public_key(), "sig": honest_sig}

def alice_x3dh(bundle, check_sig):
    if check_sig:
        sig_b.public_key().verify(bundle["sig"], raw(bundle["SPK"]))
    ik_a, ek_a = X.generate(), X.generate()
    sk = (ik_a.exchange(bundle["SPK"]) + ek_a.exchange(bundle["IK"])
          + ek_a.exchange(bundle["SPK"]))
    return sk, ik_a.public_key(), ek_a.public_key()

sk, IKA, EKA = alice_x3dh(bundle, check_sig=False)   # VULNERABLE client
# Months later the server also steals Bob's identity private key ik_b:
guess = fake_spk.exchange(IKA) + ik_b.exchange(EKA) + fake_spk.exchange(EKA)
print("unchecked client, past SK recovered:", guess == sk)

try:
    alice_x3dh(bundle, check_sig=True)               # FIXED client
except InvalidSignature:
    print("checked client: forged prekey rejected, no message sent")
```
*Toy, not for production. The vulnerable client skips the signature check; the fixed one verifies before any DH. For brevity the code compares the KDF input (the concatenated DH outputs) rather than SK itself; SK is a deterministic function of it.*

```
unchecked client, past SK recovered: True
checked client: forged prekey rejected, no message sent
```
*Output when run.*

**Animation: The weak forward secrecy attack, and the check that stops it**
1. Bob uploads IKB, SPKB and Sig(IKB, SPKB) as usual.
2. The malicious server swaps in its own prekey SPK' but can only attach Bob's real signature, which is over SPKB.
3. A client that skips the check computes DH1 and DH3 with SPK'. Months later the server steals IKB and recomputes all three DH values.
4. Fixed: Alice verifies Sig(IKB, SPK') first. It fails, so Alice aborts before sending anything.

**Replay.** If Alice's first message used no one-time prekey, an attacker can send Bob the same initial message again and Bob will accept it, deriving the same SK. The spec therefore says any follow-on protocol "MUST randomize the encryption key before Bob sends encrypted data", or there may be "catastrophic key reuse". The Double Ratchet does that by mixing in a fresh DH from Bob.

**Prekey draining.** A server that refuses to hand out one-time prekeys, or another user who fetches them all, pushes sessions onto the signed prekey only. The spec suggests rate limits on fetching prekey bundles.

**Key compromise impersonation** (KCI): stealing Bob's *prekey* private keys lets an attacker impersonate other people *to Bob* until Bob deletes the compromised signed prekey, because the DH values that authenticate Alice can then be computed without Alice.

**Deniability.** X3DH has no signature over the conversation. The spec: it "doesn't give either Alice or Bob a publishable cryptographic proof of the contents of their communication or the fact that they communicated". A transcript could have been produced by either party, so it proves nothing to a third party on its own. The spec also notes that a party collaborating with a third party *during* the protocol can still prove things; this "online" deniability limit "appears to be intrinsic to the asynchronous setting".

**Identity misbinding.** If Charlie convinces Alice that Bob's key fingerprint is Charlie's, Alice may believe a message goes to Charlie while it really reaches Bob (an "unknown key share"). Putting usernames or phone numbers into AD or the fingerprint makes that lie harder, but the spec admits "there is no way to reliably prevent Charlie from lying about additional values".

> **key:** Verify every signature on a bundle before any DH, abort on failure, delete one-time prekey private keys after use, rotate signed prekeys, rate-limit bundle fetches, and make the session's next key depend on fresh randomness from Bob.

> **tip:** Defender view: prekey stock is observable server-side. Sudden draining of one account's one-time prekeys, or bundle fetches from one client for many accounts, is an abuse signal worth alerting on.

**Quiz:** Why is the prekey signature needed, given that DH1 and DH2 already authenticate both parties?
A. To make the message deniable
B. Because X25519 keys cannot be used without signatures
C. To let Bob prove to a judge that Alice wrote the message
D. So a malicious server cannot plant its own prekey and later unlock the session by stealing Bob's identity key

*Answer:* D. So a malicious server cannot plant its own prekey and later unlock the session by stealing Bob's identity key. That is the weak forward secrecy attack in section 4.5 of the spec. Signatures do not help deniability (the opposite), X25519 works fine unsigned, and X3DH deliberately avoids transcripts that prove authorship.

**Quiz:** An initial message that used no one-time prekey is replayed to Bob. What must the post-X3DH protocol do?
A. Nothing; AEAD stops replays
B. Randomize Bob's encryption key with fresh input from Bob before Bob sends
C. Ask the server to delete the message
D. Switch to RSA

*Answer:* B. Randomize Bob's encryption key with fresh input from Bob before Bob sends. A replay makes Bob derive the same SK again. If Bob encrypted under it directly, two sessions would share keys. The spec says the follow-on protocol MUST randomize Bob's key, which the Double Ratchet does with a fresh DH ratchet key.

## Lesson 5: PQXDH: a post-quantum first message, and what formal analysis found

A large quantum computer running Shor's algorithm (Peter Shor's 1994 quantum algorithm for factoring and discrete logarithms) would compute discrete logarithms, so it would turn every recorded X3DH transcript into its SK. The danger is already real for recorded traffic: as tls-pki showed, an adversary can **harvest now, decrypt later** (HNDL), storing ciphertext today for a future machine. Signal's 2023 blog post names exactly this threat.

On 19 September 2023 Signal announced **PQXDH** (Post-Quantum Extended Diffie-Hellman), designed by Ehren Kret and Rolfe Schmidt of Signal. It keeps every X3DH DH and adds one post-quantum **KEM** (key encapsulation mechanism, recalled from the ML-KEM lesson of tls-pki): Bob publishes a signed KEM public key, Alice encapsulates a fresh secret SS to it, and SS joins the KDF input. The blog explains the hybrid choice: "an attacker must break both systems".

$$
(CT, SS) = \mathrm{PQKEM\text{-}ENC}(PQPK_B), \qquad SK = \mathrm{KDF}(DH_1 \| DH_2 \| DH_3 \| DH_4 \| SS)
$$
*PQXDH revision 3. The spec names CRYSTALS-Kyber-1024 as the example KEM and puts all four parameters (info, curve, hash, KEM) into the HKDF info string.*

**Bob's bundle grows.** Besides IKB, SPKB and one-time curve prekeys, Bob uploads signed one-time KEM prekeys and a **last-resort** KEM prekey, "only used when one-time pqkem prekeys are not available" and therefore possibly used in many sessions. That is one reason the KEM must be IND-CCA secure (indistinguishable under chosen-ciphertext attack: safe even when an attacker can submit many ciphertexts to the same key).

**What PQXDH does not do.** The spec is explicit: it "is not designed to provide protection against active quantum attackers". Authentication still rests on X25519 and XEdDSA, so someone with a quantum computer *at the time of the handshake* could impersonate. PQXDH protects recorded sessions; post-quantum authentication was left as future work.

```
# Toy PQXDH key derivation, not for production. ML-KEM-1024 is the
# standardised form of the Kyber-1024 that PQXDH names.
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey as X
from cryptography.hazmat.primitives.asymmetric.mlkem import (
    MLKEM1024PrivateKey as K, MLKEM1024PublicKey as KPub)
EC, KEM = b"\x01", b"\x02"      # type bytes: the encodings must never overlap

def decode(blob, want):          # FIXED decoder: checks the type byte first
    if blob[:1] != want:
        raise ValueError("wrong key type")
    return blob[1:]

pqpk_b = K.generate()            # Bob's signed post-quantum prekey
spk_b = X.generate()
wire_pq = KEM + pqpk_b.public_key().public_bytes_raw()
wire_ec = EC + spk_b.public_key().public_bytes_raw()
print("encoded sizes:", len(wire_ec), "bytes (curve),", len(wire_pq), "bytes (KEM)")

# Alice encapsulates to the KEM prekey: (SS, CT) here, (CT, SS) in the spec
pq = KPub.from_public_bytes(decode(wire_pq, KEM))
ss, ct = pq.encapsulate()
print("ciphertext:", len(ct), "bytes; Bob recovers SS:", pqpk_b.decapsulate(ct) == ss)
# SK = KDF(DH1 || DH2 || DH3 || DH4 || SS): one secret per hard problem

try:
    decode(wire_ec, KEM)         # a server swaps the curve key into the KEM slot
except ValueError as e:
    print("swap rejected:", e)
```
*Toy, not for production, using the cryptography package's ML-KEM-1024. The type byte check is the fix for the encoding confusion found by formal analysis (below).*

```
encoded sizes: 33 bytes (curve), 1569 bytes (KEM)
ciphertext: 1568 bytes; Bob recovers SS: True
swap rejected: wrong key type
```
*Output when run. The KEM key and ciphertext are about 50 times larger than a curve key.*

**Formal analysis.** Karthikeyan Bhargavan and Franziskus Kiefer (Cryspen), Charlie Jacomme (Inria) and Rolfe Schmidt (Signal) modelled PQXDH in ProVerif and CryptoVerif, two tools that check protocols mechanically, and published in October 2023. They "did not find any serious issues in the design of the protocol" but reported three pitfalls:

1. **Public key confusion.** If curve and KEM keys could have the same encoding, a server could put one where the other belongs; with ambiguous formats it could even weaken "3 out of the 4 DH" of the classic X3DH part. Signal was safe (different sizes plus a type byte), and the spec now says the encodings' ranges "must be pairwise disjoint".
2. **KEM re-encapsulation.** For a generic IND-CCA KEM, one stolen KEM key could affect other sessions; Kyber hashes the public key into the secret, which prevents it.
3. **Weak post-quantum forward secrecy**: Alice cannot tell a one-time KEM key from the last-resort one. Distinct signed formats would fix it, as the authors propose in the full USENIX 2024 paper.

**Animation: Bob's PQXDH bundle, and the confusion the type byte prevents**
1. Each public key travels with a one-byte type tag (toy values here: 01 curve, 02 KEM). Sizes are from the code output: 33 and 1569 bytes.
2. A malicious server swaps the curve prekey into the KEM slot. A length-only decoder that happened to see equal sizes would accept it.
3. The fixed decoder reads the tag first: 01 in a KEM slot is rejected before any encapsulation.

> **key:** PQXDH makes recorded first messages safe against a future quantum computer by adding a KEM secret to the X3DH KDF. Hybrids help only if each key is unambiguously typed and every component is bound into the derived key.

**Quiz:** An adversary records PQXDH traffic in 2026 and gets a large quantum computer in 2040. The one-time KEM prekey was deleted. What can they read?
A. Not the SK: they would also need to break ML-KEM/Kyber or have stolen the deleted KEM private key
B. Everything, because X25519 is broken
C. Only the first message
D. Everything, because the signature is XEdDSA

*Answer:* A. Not the SK: they would also need to break ML-KEM/Kyber or have stolen the deleted KEM private key. SK mixes the DH values and SS. A quantum computer recovers the DH values but SS needs the KEM private key, deleted after use. The spec states that recorded sessions stay safe in this case.

**Quiz:** What did the PQXDH formal analysis show about adding a secure KEM to a secure protocol?
A. An encoding ambiguity between curve and KEM keys could weaken even the classical part, so formats must be disjoint
B. It can never make things worse
C. It made the protocol non-deniable
D. It removed the need for prekey signatures

*Answer:* A. An encoding ambiguity between curve and KEM keys could weaken even the classical part, so formats must be disjoint. With ambiguous encodings the attacker can use one primitive against the other. The authors call it a cautionary tale for hybrids; Signal's spec now requires pairwise disjoint encodings.

## Lesson 6: The symmetric ratchet: a new key for every message

After X3DH or PQXDH, Alice and Bob share one 32-byte SK. Using it for every message would be a disaster: one leak reveals the whole conversation, and an AEAD key used for many messages needs careful nonce handling (crypto-building-blocks showed what nonce reuse does to GCM).

The **Double Ratchet** (designed by Trevor Perrin and Moxie Marlinspike; revision 4 of the spec is dated 4 November 2025) instead derives a fresh **message key** for every message from a **KDF chain**: a key that is repeatedly fed through a key derivation function, each step producing an output key and the next chain key. The spec's acknowledgements trace the word: "The term 'ratchet' for forward-secure key updating was introduced by Adam Langley in Pond" (Langley's Pond messaging project). Like a mechanical ratchet, it only turns one way.

$$
(CK_{i+1},\ MK_i) = \big(\mathrm{HMAC}(CK_i, \texttt{0x02}),\ \mathrm{HMAC}(CK_i, \texttt{0x01})\big)
$$
*KDF_CK as recommended in the spec: HMAC-SHA256 keyed by the chain key, with constant inputs 0x01 for the message key and 0x02 for the next chain key.*

**Animation: A sending chain turning: derive, use, forget**
1. The chain starts at CK0 (from the root key; lesson 7). Nothing has been sent yet.
2. Message 1: HMAC(CK0, 0x01) gives MK0 to encrypt it; HMAC(CK0, 0x02) gives CK1. CK0 is deleted.
3. Messages 2 and 3 repeat the step. Each message key is used once and deleted after encryption or decryption.
4. A thief copies CK3 now. HMAC is one-way, so MK0 to MK2 cannot be computed backwards: forward secrecy. But every future key MK3, MK4 and so on can be computed.

Now the bug class. Suppose a developer writes a "ratchet" whose derivation ignores the message number, so every message gets the same key. Combined with a fixed nonce (which the spec allows *only because* each message key is used once), two messages are encrypted with the same keystream. XOR the two ciphertexts and the keystream cancels, leaving the XOR of the plaintexts; knowing one plaintext reveals the other.

```
# Toy symmetric ratchets, not for production. AES-GCM with a FIXED nonce is
# allowed by the Double Ratchet spec only because each message key is used once.
import hmac, hashlib
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
ZERO = b"\0" * 12
chain0 = hashlib.sha256(b"toy shared secret from X3DH").digest()

def broken_key(ck, n):            # BUG: n is ignored, same key every time
    return hmac.new(ck, b"message key", hashlib.sha256).digest()

def kdf_ck(ck):                   # FIX: spec's HMAC with constants 0x01, 0x02
    mk = hmac.new(ck, b"\x01", hashlib.sha256).digest()
    next_ck = hmac.new(ck, b"\x02", hashlib.sha256).digest()
    return next_ck, mk

msgs = [b"attack at dawn!!", b"retreat at noon!"]
bad = [AESGCM(broken_key(chain0, n)).encrypt(ZERO, m, None) for n, m in enumerate(msgs)]
x = bytes(a ^ b for a, b in zip(bad[0], bad[1]))
# Eve knows message 1 and XORs it out of the two ciphertexts:
print("broken:", bytes(a ^ b for a, b in zip(x, msgs[0])))

ck, good = chain0, []
for m in msgs:
    ck, mk = kdf_ck(ck)          # step the chain, then forget the old chain key
    good.append(AESGCM(mk).encrypt(ZERO, m, None))
x = bytes(a ^ b for a, b in zip(good[0], good[1]))
print("fixed: ", bytes(a ^ b for a, b in zip(x, msgs[0])))
```
*Vulnerable and fixed key derivation side by side, in a scratch venv. Toy, not for production.*

```
broken: b'retreat at noon!'
fixed:  b'4;]\x04h\xb8\x97(\x98\x80j\xf5M\x1d\x93F'
```
*Output when run. With the broken chain the attacker recovers message 2 from message 1; with the real chain the same XOR gives noise.*

Why the fix works: each step of KDF_CK yields a different key, so no key and nonce pair ever repeats, and the old chain key is deleted, so earlier keys cannot be recomputed. The spec's recommended AEAD also offers some misuse resistance (SIV, synthetic initialization vector, which derives the IV from the key and message; or CBC with HMAC), chosen because such schemes "provide some misuse-resistance in case a key is mistakenly used multiple times": a second layer in case the first fails.

> **warn:** A symmetric chain alone gives forward secrecy but no recovery: the spec says these chains "don't provide break-in recovery". Steal the current chain key and you can follow the chain forever. The DH ratchet in the next lesson fixes that.

**Quiz:** A thief copies Alice's current sending chain key CK5. Which messages can the thief decrypt?
A. Messages 5 onward in this chain, until new DH input changes the chain
B. Messages 0 to 4
C. All messages ever
D. None, because chain keys are hashed

*Answer:* A. Messages 5 onward in this chain, until new DH input changes the chain. HMAC is one-way, so earlier message keys stay safe (forward secrecy). Later keys in the same chain follow deterministically from CK5, so they are exposed until a DH ratchet step replaces the chain.

**Quiz:** A review finds `mk = HMAC(chain_key, "msg")` with `chain_key` never updated, and AES-GCM with nonce = 0. What is the impact?
A. None; GCM authenticates the messages
B. Only a performance issue
C. Messages arrive out of order
D. Every message reuses one key and nonce, so plaintexts leak by XOR and GCM's authentication key can be recovered

*Answer:* D. Every message reuses one key and nonce, so plaintexts leak by XOR and GCM's authentication key can be recovered. Key plus nonce reuse in GCM is catastrophic: the keystream repeats, and crypto-building-blocks showed repeated nonces also let an attacker recover GCM's authentication key and forge. The fix is a real chain step and deletion of old keys.

## Lesson 7: The DH ratchet: healing after a key theft

**Post-compromise security** (PCS), which the spec calls break-in recovery, is the property the symmetric chain lacks: after an attacker steals the current state, security comes back on its own once the parties exchange fresh, unstolen randomness. The formal analysis of Signal by Katriel Cohn-Gordon, Cas Cremers, Benjamin Dowling, Luke Garratt and Douglas Stebila lists "future secrecy" or "post-compromise security" among Signal's "uncommon security properties".

The mechanism: every message header carries the sender's current **ratchet public key**. When a party sees a new ratchet key from the other side, it performs a **DH ratchet step**: a DH between its own ratchet private key and the new public key is fed into the **root KDF chain**, which outputs a new receiving chain; then it generates a fresh key pair and does it again for a new sending chain. The spec recommends HKDF for this root KDF, with the root key as salt and the DH output as input key material.

$$
(RK',\ CK_{recv}) = \mathrm{KDF\_RK}(RK,\ DH(\text{mine}, \text{theirs}_{new})),\quad (RK'',\ CK_{send}) = \mathrm{KDF\_RK}(RK',\ DH(\text{mine}_{new}, \text{theirs}_{new}))
$$
*One DH ratchet step: two root-chain steps, one for receiving and one with a newly generated key pair for sending.*

**Animation: A toy Double Ratchet, and a thief who copied Bob's state**
1. kdf_rk: HKDF with the root key as salt turns a DH output into a new root key and a new chain key.
2. send(): the symmetric ratchet from lesson 6, plus the current ratchet public key that goes in the header.
3. recv() on a new ratchet key: receiving chain from DH(old mine, new theirs), then a fresh key pair and a sending chain from DH(new mine, new theirs).
4. After message A1, the attacker copies Bob's whole state, including the private ratchet key Bob already generated for Bob's next replies.
5. A2, B1 and A3 all depend only on keys the thief holds, so the thief reads them.
6. Receiving A3 makes Bob generate a brand-new key pair the thief never saw. B2 and A4 use DH results the thief cannot compute: security has healed.

```
A2 thief: True True
B1 thief: True True
A3 thief: True True
B2 thief: False True
A4 thief: False True
```
*Real output (first column: does the thief's copy produce the right key; second: does the honest party). Toy, not for production.*

**Why the thief also read A3.** At the moment of theft, Bob had already generated the ratchet key pair for Bob's next replies, so the thief holds that private key. Healing needs one full round trip of *new* keys generated after the theft. This matches the spec's careful wording: the ratchets "recover security against a passive eavesdropper".

**The limit.** The spec's section 8.2 warns that an *active* attacker with stolen keys can keep substituting its own ratchet keys in a continuous man-in-the-middle attack to stay in the session, or simply impersonate the victim with the stolen identity key. PCS defeats a thief who copied state once and then only listens.

> **key:** Symmetric ratchet: forward secrecy within a chain. DH ratchet: fresh randomness every round trip, giving post-compromise security against a passive attacker. Together they are the Double Ratchet.

**Predict:** Bob's phone is imaged by border officers, then returned. Bob keeps chatting with Alice. Which messages can the officers decrypt if they record all traffic but do nothing else?

*Answer:* Messages until a new ratchet key generated after the imaging has been used by both directions: roughly the rest of the current exchange plus the next round trip. After Bob sends with a fresh key and Alice replies with one, the root key mixes DH results the officers cannot compute. If they also *use* the stolen identity key to sit in the middle (active attack), healing does not happen, and safety numbers will not show it, because the keys are genuine. The remedy is a new identity key (re-registering the device), which contacts see as a safety-number change.

**Quiz:** Why does the Double Ratchet heal after a compromise while the symmetric ratchet alone does not?
A. HMAC is replaced by SHA-512
B. The server resets keys every hour
C. Each DH ratchet step mixes a DH output from freshly generated keys into the root key, which a past thief cannot compute
D. Messages are signed

*Answer:* C. Each DH ratchet step mixes a DH output from freshly generated keys into the root key, which a past thief cannot compute. A symmetric chain is deterministic from the stolen chain key. The DH ratchet injects new secret input every round trip; without the new private keys, the thief cannot follow the root chain.

## Lesson 8: Lost and late messages: skipped keys, limits and header encryption

Mobile networks lose and reorder messages. If message 2 arrives before message 0, Bob must still decrypt it, and later decrypt 0 and 1 when they appear. Each header therefore carries the message number N in the current sending chain and PN, the length of the sender's previous chain. The receiver advances its chain to N and stores the message keys it stepped over in **MKSKIPPED**, a dictionary keyed by (ratchet public key, N).

That dictionary is an attack surface. The spec defines **MAX_SKIP**, "the maximum number of message keys that can be skipped in a single chain", which must be "high enough to tolerate routine lost or delayed messages, but low enough that a malicious sender can't trigger excessive recipient computation", and in section 8.4 suggests per-session limits "e.g. 1000".

```
# Toy receiving chain with skipped message keys. Not for production.
import hmac, hashlib, time
H = lambda k, c: hmac.new(k, c, hashlib.sha256).digest()
MAX_SKIP = 1000                       # toy per-chain skip limit (spec's per-session example: 1000)

class Receiver:
    def __init__(s, ck, limit=None):
        s.ck, s.nr, s.skipped, s.limit = ck, 0, {}, limit
    def key_for(s, n):                # n comes from the (attacker-set) header
        if n in s.skipped:            # late message: use the stored key once
            return s.skipped.pop(n)
        if s.limit is not None and n - s.nr > s.limit:
            raise ValueError("too many skipped messages")
        while s.nr < n:               # store keys for messages not yet seen
            s.ck, s.skipped[s.nr] = H(s.ck, b"\x02"), H(s.ck, b"\x01")
            s.nr += 1
        s.ck, mk = H(s.ck, b"\x02"), H(s.ck, b"\x01")
        s.nr += 1
        return mk

r = Receiver(b"\x01" * 32, limit=MAX_SKIP)
r.key_for(2); r.key_for(0); r.key_for(1)      # message 2 arrives first
print("out of order handled; stored keys left:", len(r.skipped))

for limit in (None, MAX_SKIP):        # header claims n = 300,000
    r, t = Receiver(b"\x01" * 32, limit), time.perf_counter()
    try:
        r.key_for(300_000)
        print("no limit: stored", len(r.skipped), "keys in",
              round(time.perf_counter() - t, 2), "s")
    except ValueError as e:
        print("limit", limit, "|", e)
```
*A receiving chain with and without a skip limit. Toy, not for production.*

```
out of order handled; stored keys left: 0
no limit: stored 300000 keys in 0.52 s
limit 1000 | too many skipped messages
```
*Output from one run; the time varies. One forged header made the unlimited receiver compute and store 300,000 keys.*

**Animation: Message 2 arrives first**
1. Bob's receiving chain is at N = 0. A message with header N = 2 arrives.
2. Bob steps the chain twice, storing MK0 and MK1 in MKSKIPPED, then derives MK2 and decrypts message 2.
3. Message 0 arrives late: its key comes out of MKSKIPPED and is deleted after use. Message 1 follows the same way.
4. A forged header claims N = 300,000. Without MAX_SKIP the receiver would grind through the chain; with it, the message is rejected.

Stored skipped keys have a second cost, from section 8.4: the missing message "may have been seen (and recorded) by an attacker", who can later steal the stored key from the recipient. So skipped keys should be deleted "after an appropriate interval" or after a number of later messages.

**Header encryption.** Headers carry the ratchet public key and the counters in the clear, which lets an observer link messages to a session and count them. Section 4 of the spec defines a variant where headers are encrypted with **header keys** that themselves advance with the root chain (KDF_RK_HE outputs a root key, a chain key and the next header key). The receiver tries the current and next header keys to decide whether a DH ratchet step is due.

> **key:** Every place a protocol stores state for an attacker-chosen number (skip counts, retries, devices) needs a bound and an expiry. MAX_SKIP is the Double Ratchet's version of that rule.

**Quiz:** Why should skipped message keys be deleted after a while, even if the late message never arrives?
A. An attacker who recorded the missing ciphertext can later steal the stored key and decrypt it, undoing forward secrecy for that message
B. They use a lot of disk space
C. They slow down the chain
D. The server asks for them

*Answer:* A. An attacker who recorded the missing ciphertext can later steal the stored key and decrypt it, undoing forward secrecy for that message. A stored key is exactly as sensitive as the message it opens. If the ciphertext was recorded, keeping the key forever turns a lost message into a future decryption opportunity.

**Quiz:** What does header encryption add to the Double Ratchet?
A. Hides ratchet public keys and message numbers from observers, so messages are harder to link and count
B. Forward secrecy for message bodies
C. Post-quantum security
D. Protection against device compromise

*Answer:* A. Hides ratchet public keys and message numbers from observers, so messages are harder to link and count. Bodies already have FS and PCS. Encrypted headers stop an eavesdropper from reading the ratchet keys and counters that otherwise link messages into a session.

## Lesson 9: Post-quantum ratcheting: Signal's SPQR and iMessage PQ3

PQXDH protects the first key, and every later root key depends on it, so recording alone is not enough. The gap is healing, which comes from X25519: an attacker who steals a device's state once and records everything could later use a quantum computer to recompute every DH ratchet step and keep following the root chain. Section 8.11 of the Double Ratchet spec puts it bluntly: against adversaries who compromise devices today, record and wait for quantum computers, "classical Double Ratchet healing provides no protection".

The obvious fix, an ML-KEM exchange on every message, is expensive. Running the toy below: an X25519 ratchet key is 32 bytes, while an ML-KEM-768 public key is 1184 bytes and its ciphertext 1088 bytes.

```
# Toy Triple Ratchet key mixing, not for production: each message key comes
# from BOTH an elliptic-curve ratchet key and a post-quantum ratchet key.
import os
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey as X
from cryptography.hazmat.primitives.asymmetric.mlkem import MLKEM768PrivateKey as K
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.hashes import SHA256

def kdf_hybrid(ec_mk, pq_mk):           # spec: KDF over both 32-byte keys
    return HKDF(SHA256(), 32, None, b"toy-triple-ratchet-v1").derive(ec_mk + pq_mk)

ec_pub = X.generate().public_key().public_bytes_raw()
pq_priv = K.generate()
pq_pub = pq_priv.public_key().public_bytes_raw()
_, pq_ct = pq_priv.public_key().encapsulate()
print("bytes per ratchet step: X25519 key", len(ec_pub),
      "| ML-KEM-768 key", len(pq_pub), "+ ciphertext", len(pq_ct))

ec_mk, pq_mk = os.urandom(32), os.urandom(32)  # from the two ratchets
mk = kdf_hybrid(ec_mk, pq_mk)
print("message key depends on both:",
      mk != kdf_hybrid(ec_mk, os.urandom(32)), mk != kdf_hybrid(os.urandom(32), pq_mk))
```
*Sizes from the cryptography package's real ML-KEM-768, and the Triple Ratchet's way of mixing two message keys. Toy, not for production.*

```
bytes per ratchet step: X25519 key 32 | ML-KEM-768 key 1184 + ciphertext 1088
message key depends on both: True True
```
*Output when run.*

**Animation: Bytes added to messages per ratchet step**
1. Classical DH ratchet: a 32-byte public key in each header.
2. A naive post-quantum ratchet would add an ML-KEM-768 key and ciphertext: 2272 bytes, about 70 times more.

**Signal: SPQR and the Triple Ratchet (October 2025).** Graeme Connell and Rolfe Schmidt announced the **Sparse Post Quantum Ratchet** on 2 October 2025. The spec builds it on a Sparse Continuous Key Agreement protocol (both sides keep producing fresh shared secrets as they chat, but not with every message), meant for bandwidth-limited settings: instead of a full ML-KEM exchange on every message, the large keys and ciphertexts are cut into small chunks spread over ordinary messages. The blog explains the chunking uses **erasure codes**, which let the receiver rebuild the original from *any* N chunks, so a dropped message, even one dropped on purpose by a malicious middleman, cannot block the exchange. The spec calls the underlying exchange the **ML-KEM Braid**.

The **Triple Ratchet** then runs the Double Ratchet and SPQR side by side and, for each message, passes both message keys through a KDF (KDF_HYBRID). The blog: "An attacker has to break both our elliptic curve and ML-KEM to even be able to distinguish this key from random bits."

**Animation: SPQR: one ML-KEM exchange spread over many ordinary messages**
1. Messages flow as usual; each one carries a small chunk of the next post-quantum exchange beside its 32-byte DH key.
2. A chunk is lost. Erasure coding means the receiver needs any N chunks, not specific ones, so the next chunk replaces it.
3. Enough chunks arrived: both sides complete the ML-KEM exchange and start a new post-quantum epoch. Every message key mixes this with the Double Ratchet key.

**Apple: PQ3 (February 2024).** Apple's Security Engineering and Architecture team announced iMessage **PQ3** on 21 February 2024, rolling out with iOS 17.4. Apple defined levels: Level 0 no E2EE by default, Level 1 E2EE without quantum security, Level 2 post-quantum only in initial key establishment (where Apple placed Signal's PQXDH), and Level 3, post-quantum in both key establishment *and* ongoing rekeying, which Apple said made iMessage "the only widely available messaging service" at that level in February 2024 (Signal's Triple Ratchet has since added post-quantum rekeying too). Each device registers a Kyber-1024 and a P-256 key, signed with a Secure Enclave key. The in-conversation ratchet uses Kyber-768 and adds "more than 2 kilobytes", so it runs "approximately every 50 messages" and "at least once every 7 days". Apple reported proofs by Douglas Stebila (University of Waterloo) and by David Basin's team at ETH Zürich using Tamarin, a protocol verification tool.

> **key:** Healing from a key theft against a future quantum adversary needs fresh post-quantum secrets *during* the conversation, not only at the start. Both deployments make it affordable by rekeying sparsely and keeping the classical ratchet as a second, independent layer.

**Quiz:** Why does PQXDH alone not protect a conversation against a recorded-traffic quantum attacker who also stole the device's state once?
A. PQXDH uses a weak KEM
B. PQXDH only covers group chats
C. Healing after the theft comes from X25519 DH ratchet steps, which the quantum attacker can recompute from recorded public keys
D. The server stores the root key

*Answer:* C. Healing after the theft comes from X25519 DH ratchet steps, which the quantum attacker can recompute from recorded public keys. With the state, the attacker knows the root key; recorded ratchet public keys plus discrete logs give every later DH output. Only fresh post-quantum secrets during the conversation (SPQR, PQ3's rekeying) break that chain.

**Quiz:** Why does SPQR spread a KEM exchange across messages with erasure codes rather than just splitting it into fixed pieces?
A. To compress the data
B. Because ML-KEM requires it
C. So any sufficient set of chunks rebuilds it, and a middleman dropping one specific chunk cannot stall the exchange
D. To hide message lengths

*Answer:* C. So any sufficient set of chunks rebuilds it, and a middleman dropping one specific chunk cannot stall the exchange. With fixed pieces, losing piece 3 forever blocks completion. Erasure-coded chunks are interchangeable; the blog notes this covers messages dropped by a malicious middleman too.

## Lesson 10: Safety numbers: checking that the server gave you the right key

Everything so far assumes Alice got *Bob's* identity key from the server. A malicious or compelled server can instead give Alice a key it controls and give Bob one too, then decrypt and re-encrypt in the middle: a **man-in-the-middle** (MITM). The X3DH spec says that without comparing identity keys "the parties receive no cryptographic guarantee as to who they are communicating with".

Most apps start with **TOFU** (trust on first use): accept the first key seen, and warn if it later changes. That catches a swap after first contact, not a server that lied from the start. To catch that, people compare a short code derived from both keys through another channel, in person or on a call.

Signal calls this code a **safety number**. A [2016 Signal post](https://signal.org/blog/safety-number-updates/) explains the name: "fingerprint" is the traditional term, but user studies showed people associate it with sensitive personal data, while this value is "not supposed to be secret". It is numeric because digits localise to every language, it is per conversation (one code for Alice and Bob, not one each), and it is "a sorted concatenation of two 30-digit individual numeric fingerprints": 12 groups of 5 digits, computed as in libsignal's [fingerprint.rs](https://github.com/signalapp/libsignal/blob/main/rust/protocol/src/fingerprint.rs). WhatsApp's equivalent is a QR code and "60-digit number" on each contact's security page.

```
# Safety number display, following libsignal's fingerprint.rs (version 0
# hash input, 5200 SHA-512 iterations, 30 digits per person).
import hashlib

def fingerprint(identifier, key_bytes, iterations=5200):
    buf = hashlib.sha512(b"\x00\x00" + key_bytes + identifier + key_bytes).digest()
    for _ in range(1, iterations):
        buf = hashlib.sha512(buf + key_bytes).digest()
    chunks = [buf[i:i + 5] for i in range(0, 30, 5)]          # 6 x 5 bytes
    return "".join(f"{int.from_bytes(c, 'big') % 100_000:05d}" for c in chunks)

def safety_number(id_a, key_a, id_b, key_b):
    a, b = fingerprint(id_a, key_a), fingerprint(id_b, key_b)
    s = a + b if a < b else b + a                               # sorted: both see the same
    return " ".join(s[i:i + 5] for i in range(0, 60, 5))

# libsignal's own test vector (fingerprint.rs, version 1)
alice = bytes.fromhex("0506863bc66d02b40d27b8d49ca7c09e9239236f9d7d25d6fcca5ce13c7064d868")
bob = bytes.fromhex("05f781b6fb32fed9ba1cf2de978d4d5da28dc34046ae814402b5c0dbd96fda907b")
print(safety_number(b"+14152222222", alice, b"+14153333333", bob))
print(safety_number(b"+14153333333", bob, b"+14152222222", alice))
new_bob = bytes([5]) + bytes(32)     # Bob reinstalls: a different identity key
print(safety_number(b"+14152222222", alice, b"+14153333333", new_bob))
```
*The display algorithm from libsignal's fingerprint.rs re-implemented in Python. The first two lines reproduce libsignal's own test vector for version 1.*

```
30035 44776 92869 39689 28698 76765 45825 75691 62576 84344 09180 79131
30035 44776 92869 39689 28698 76765 45825 75691 62576 84344 09180 79131
30035 44776 92869 39689 28698 76765 89583 39406 88034 42776 92263 09338
```
*Output when run. Both sides see the same 60 digits; after Bob's key changes, Bob's 30-digit half changes completely.*

**Animation: A key-substitution MITM, caught by comparing numbers**
1. Alice asks the server for Bob's keys. A compromised server returns a key it controls (KM) instead of Bob's (KB).
2. It does the same to Bob. Each side has a working session, but both end at the server, which re-encrypts between them.
3. Alice's app computes the safety number from KA and KM; Bob's from KM' and KB. The 60 digits differ.
4. Comparing out of band (in person, or reading digits on a voice call) shows the mismatch, and both stop trusting the session.

**The weak point is people.** Keys change legitimately whenever someone reinstalls or replaces a phone, so most "safety number changed" notices are harmless and users learn to click past them. Apple's 2023 Contact Key Verification post notes that on Signal, if Alice signs in on a new device without the transfer feature, contacts are warned that their "safety number with Alice has changed," even if they never verified it. WhatsApp's key transparency post adds the scale problem: a group of 100 people has 4950 pairs to verify. Lesson 11 shows how key transparency automates the check.

> **key:** A safety number is a hash of both identity keys. Matching numbers prove both apps hold the same two keys; a server that substituted keys cannot make them match without breaking SHA-512 or the curve.

> **tip:** Defender view: for high-risk users, verify safety numbers with key contacts once in person, and treat a change notice for a verified contact as an incident question ("did you get a new phone?") asked over another channel, not as noise.

**Quiz:** Why does Signal sort the two 30-digit halves before joining them?
A. To make the number shorter
B. To hide which key is newer
C. Sorting is needed for SHA-512
D. So both participants see the identical 60 digits, regardless of who is local and who is remote

*Answer:* D. So both participants see the identical 60 digits, regardless of who is local and who is remote. Each app computes its own half and the other person's half. Sorting gives one canonical order, so the two screens show the same number and a single comparison suffices.

**Quiz:** Alice and Bob verified safety numbers last year. Today Alice's app says Bob's number changed. What is the right reading?
A. Definitely an attack
B. A bug; ignore it
C. Either Bob reinstalled or changed device, or someone substituted a key; confirm with Bob over another channel and re-verify
D. The server rotated its TLS certificate

*Answer:* C. Either Bob reinstalled or changed device, or someone substituted a key; confirm with Bob over another channel and re-verify. Identity keys change on reinstall, so a change is often benign, but it is also exactly what a substitution looks like. Only an out-of-band check tells them apart.

## Lesson 11: Key transparency: from CONIKS to WhatsApp and iMessage

**Key transparency** (KT) makes the server's key directory publicly auditable, borrowing the idea of Certificate Transparency from tls-pki: instead of trusting each answer, clients check that it matches a log everyone can see. If the server shows Alice a fake key for Bob, it must either record that fake key where Bob (and auditors) can find it, or show different people different logs, a **split view** that comparison exposes.

The lineage starts with **CONIKS** (Marcela Melara, Aaron Blankstein, Joseph Bonneau, Edward Felten and Michael Freedman, USENIX Security 2015): "an end-user key verification service" in which users "monitor their own key bindings for consistency, downloading less than 20 kB per day", while hiding the list of usernames. Its data structure is a **Merkle tree** (a tree where each parent is the hash of its children, so one root hash commits to every leaf) over user-to-key bindings, with a signed root per epoch.

**Animation: An inclusion proof in a four-user directory**
1. Leaves hash (user, key) pairs; each parent hashes its two children; the root commits to everything. The server publishes the root for this epoch.
2. To prove Bob's key, the server sends only the sibling hashes on the path: Ana's leaf and the node over Cy and Di.
3. Alice hashes Bob's leaf with Ana's, then with the n23 hash, and gets the published root: Bob's key is in the directory everyone sees.
4. A forged key for Bob needs a different leaf, so a different root. Alice's root now differs from the root Bob and auditors see: a split view.

```
# Toy key-transparency directory: a Merkle tree over (user, key) leaves.
# Real systems (CONIKS, AKD) use a sparse prefix tree, VRF-hidden labels
# and signed epochs; this shows only inclusion proofs and split views.
import hashlib
h = lambda *p: hashlib.sha256(b"".join(p)).digest()
leaf = lambda user, key: h(b"\x00", user, key)        # domain-separate leaves
node = lambda l, r: h(b"\x01", l, r)                  # from inner nodes

def build(entries):                                   # 4 users for brevity
    L = [leaf(u, k) for u, k in entries]
    return node(node(L[0], L[1]), node(L[2], L[3])), L

def proof(L, i):                                      # sibling hashes, leaf to root
    pair = node(L[2], L[3]) if i < 2 else node(L[0], L[1])
    return [L[i ^ 1], pair]

def verify(root, user, key, i, path):
    x = leaf(user, key)
    x = node(x, path[0]) if i % 2 == 0 else node(path[0], x)
    x = node(x, path[1]) if i < 2 else node(path[1], x)
    return x == root

honest = [(b"ana", b"KA"), (b"bob", b"KB"), (b"cy", b"KC"), (b"di", b"KD")]
root, L = build(honest)
print("bob's key proven in root:", verify(root, b"bob", b"KB", 1, proof(L, 1)))

# The server shows Ana a forged key for Bob. To prove it, it must commit
# to a different tree, so Ana's root no longer matches the published one.
forged = [(b"ana", b"KA"), (b"bob", b"EVE"), (b"cy", b"KC"), (b"di", b"KD")]
root2, L2 = build(forged)
print("forged key proven in its own root:", verify(root2, b"bob", b"EVE", 1, proof(L2, 1)))
print("roots equal (split view hidden?):", root == root2)
```
*Toy key directory: inclusion proofs and a split view. Toy, not for production.*

```
bob's key proven in root: True
forged key proven in its own root: True
roots equal (split view hidden?): False
```
*Output when run. A proof alone is not enough: the forged key also has a valid proof, against a different root. Security comes from everyone checking the same root.*

**WhatsApp (April 2023).** Meta engineers Sean Lawlor and Kevin Lewi described WhatsApp's **Auditable Key Directory** (AKD): an "append-only" directory of public keys per account plus a public, "privacy-preserving audit record" so anyone can check that history "hasn't been changed". It builds on CONIKS and two later academic key transparency designs, SEEMless and Parakeet; changes are batched into epochs. The post is clear that this complements, not replaces, manual checks: users who want to avoid trusting WhatsApp's servers should still compare security codes.

**iMessage Contact Key Verification (October 2023).** Apple called WhatsApp's AKD "the first to deploy a KT system for messaging" and went further: devices themselves verify consistency proofs, the system detects split views between what the directory shows for your own identifiers and what it shows peers, and users can also compare short contact verification codes. Apple notes AKD uses Verifiable Random Functions (VRFs: a keyed hash that only the key holder can compute but anyone can check with a public key) so auditors cannot read user identifiers. The IETF (Internet Engineering Task Force) now has a [KEYTRANS working group](https://datatracker.ietf.org/wg/keytrans/about/) for a standard.

> **key:** Key transparency turns "trust the server's answer" into "the server must commit publicly to its answer". Inclusion proofs show a key is in the log; consistency checks, self-monitoring and auditors make sure there is only one log.

**Quiz:** In the toy directory, the forged key had a valid inclusion proof. What actually detects the attack?
A. Comparing roots: Alice's root differs from the root Bob, auditors and other clients see
B. The proof's hash function
C. Bob's safety number alone
D. The server's TLS certificate

*Answer:* A. Comparing roots: Alice's root differs from the root Bob, auditors and other clients see. Any key can be proven against a tree that contains it. Detection comes from consistency: one append-only log, checked by the key owner (self-monitoring), by peers and by auditors.

**Quiz:** Why does WhatsApp still recommend manual security-code checks to users who want the strongest assurance?
A. Automatic KT still relies on WhatsApp's directory and audit process; a manual out-of-band comparison needs no trust in WhatsApp's servers at all
B. Key transparency is not deployed
C. Manual checks are post-quantum
D. Codes encrypt messages

*Answer:* A. Automatic KT still relies on WhatsApp's directory and audit process; a manual out-of-band comparison needs no trust in WhatsApp's servers at all. The post says users who want to verify sessions "without utilizing WhatsApp servers at all" should keep using the traditional security code check. KT raises the bar and scales, but its checks still flow through the provider's infrastructure.

## Lesson 12: Metadata: sealed sender and the statistics that undo it

**Metadata** is data about messages rather than their content: who sent to whom, when, how big, from which IP address, in which groups. It can reveal a source, a relationship or a plan without a single decrypted word. A server needs some of it to work: it must know where to deliver.

How little a server can keep is a design choice. Signal [publishes its responses](https://signal.org/bigbrother/) to legal demands. In a [grand jury subpoena](https://signal.org/bigbrother/district-of-columbia/) from the District of Columbia (published 6 March 2026) the government asked about 37 phone numbers, specifically "the account creation date and time, as well as the last connection date and time". Signal's answer: seven accounts did not exist, for 24 it had no responsive information for the period, and for 6 it provided that data. That is roughly the minimum a delivery service can hold.

**Sealed sender (October 2018).** Normally a client logs in to send, so the server learns the sender. Signal's "sealed sender" removes the "from" address from the outside of the envelope, as the blog's postal metaphor puts it:

- Clients fetch a short-lived **sender certificate** (phone number, identity key, expiry) signed by the service and put it *inside* the encrypted envelope, so the recipient can still check who sent it.
- The envelope is encrypted to the recipient's identity key, using an ephemeral X25519 key and then the sender's identity key.
- To limit abuse without knowing the sender, the server requires a 96-bit **delivery token** derived from the recipient's profile key, which only contacts normally have.

The server sees an unauthenticated connection delivering something to Bob.

**Why one-sided anonymity leaks.** Ian Martiny, Gabriel Kaptchuk, Adam Aviv, Dan Roche and Eric Wustrow (NDSS 2021) showed that sealed sender "does not compose over a conversation". Their attack is a **statistical disclosure attack** (SDA): watch who receives messages right after the target does, many times, and the true partner stands out. It is "made particularly effective by delivery receipts", which Bob's phone sends back automatically, and they found Signal "could link sealed sender users in as few as 5 messages", even users behind Tor (an onion-routing anonymity network) or a VPN, because the link happens at the application layer. The toy below is a model, not real traffic.

```
# Toy statistical disclosure: the server never sees senders, only who
# RECEIVES a message in each short window. Model, not real Signal traffic.
import random
from collections import Counter
random.seed(7)
USERS, BUSY = 100_000, 300   # 300 other people receive something per window
ALICE = 4242                 # Alice talks to Bob with sealed sender

counts = Counter()
for msg in range(1, 9):
    # Alice sends to Bob. The server sees only "something for Bob".
    # Bob's phone at once returns a delivery receipt to Alice, also sealed,
    # so in the window just after, the server sees "something for X".
    window = set(random.sample(range(USERS), BUSY)) | {ALICE}
    counts.update(window)
    top = counts.most_common(2)
    print(f"after {msg} messages: top suspect {top[0][0]} "
          f"(seen {top[0][1]}x), runner-up seen {top[1][1]}x")
```
*A toy SDA model: 100,000 users, 300 unrelated deliveries in each short window, plus Alice receiving Bob's delivery receipt.*

```
after 1 messages: top suspect 9216 (seen 1x), runner-up seen 1x
after 2 messages: top suspect 12337 (seen 2x), runner-up seen 2x
after 3 messages: top suspect 4242 (seen 3x), runner-up seen 2x
after 4 messages: top suspect 4242 (seen 4x), runner-up seen 2x
after 5 messages: top suspect 4242 (seen 5x), runner-up seen 2x
after 6 messages: top suspect 4242 (seen 6x), runner-up seen 2x
after 7 messages: top suspect 4242 (seen 7x), runner-up seen 2x
after 8 messages: top suspect 4242 (seen 8x), runner-up seen 2x
```
*Output when run (seed 7). From message 3 on, Alice (user 4242) leads, and the gap widens with every message.*

**Animation: How often each candidate appears just after Bob gets a message**
1. After 1 message: Alice and hundreds of strangers each appear once. No signal yet.
2. After 3 messages: Alice has appeared every time; the best stranger only twice.
3. After 5 messages: Alice 5, best stranger 2. The paper's theoretical and simulation-based models gave as few as 5 messages.
4. After 8 messages: the server has linked the sealed sender without ever seeing a sender field.

**Mitigations.** The paper proposes protocol changes that it proves secure for one-sided anonymity "over any sequence of messages", the simplest reusing much of sealed sender's existing machinery at small extra cost. More generally, traffic padding, delaying or batching receipts, and mixing networks all raise the cost. Signal's own 2018 post already said that resistance to "traffic correlation via timing attacks and IP addresses" was ongoing work. Other metadata, such as group membership, needs separate cryptography: Signal's private group system (lesson 13) keeps member lists encrypted on the server.

> **key:** Hiding a field is not hiding a pattern. Any metadata defence must be judged over many messages and against an observer who sees timing, sizes and automatic replies, not one message at a time.

**Quiz:** Sealed sender hides the sender of each message. Why could the server still link Alice and Bob?
A. It decrypts the sender certificate
B. It reads the delivery token
C. Repeated timing correlation: Bob's automatic delivery receipts go to Alice just after each message reaches Bob
D. Sealed sender only works over Wi-Fi

*Answer:* C. Repeated timing correlation: Bob's automatic delivery receipts go to Alice just after each message reaches Bob. The server never decrypts anything. It counts who receives something right after Bob does; Alice appears every time, strangers rarely. Delivery receipts make the pattern sharper.

**Quiz:** Which change would most directly weaken the statistical disclosure attack described here?
A. Delaying, batching or padding automatic receipts so they stop marking a tight time window
B. Longer safety numbers
C. Using AES-256 instead of AES-128
D. Rotating the signed prekey weekly

*Answer:* A. Delaying, batching or padding automatic receipts so they stop marking a tight time window. The attack lives on timing. Breaking the tight link between delivery and reply (or adopting the paper's provably secure protocol changes) is what helps; stronger ciphers and key rotation do not touch metadata.

## Lesson 13: Group chats: pairwise fan-out, sender keys, and who decides membership

A group of n people could reuse what we have: the sender encrypts each message separately over each pairwise Double Ratchet session (**client fan-out**). That is simple and keeps every pairwise property, but costs n - 1 encryptions and uploads per message.

**Sender keys** cut that cost. WhatsApp's encryption whitepaper (updated 30 October 2026) describes them: the first time a member sends to a group, they generate a random 32-byte chain key and a signature key pair, and send this "Sender Key" to each member over the pairwise sessions. After that, each message key comes from a hash ratchet on the chain key, the message is encrypted once and signed, and "the server ... does server-side fan-out to all group participants". The hash ratchet gives forward secrecy, and "whenever a group member leaves, all group participants clear their Sender Key and start over".

**Animation: Encryptions the sender performs per message in a group of 50**
1. Client fan-out: one encryption per other member, 49 in all, each over a pairwise ratchet.
2. Sender keys: one encryption and one signature; the server copies the ciphertext. The 49 pairwise sends happen only when a sender key is (re)distributed.

The cost of the shortcut is post-compromise security. A sender key is only a symmetric hash ratchet: whoever steals it can follow that sender's chain until the key is replaced, which happens when membership changes, not when time passes. Paul Rösler, Christian Mainka and Jörg Schwenk ("More is Less", EuroS&P 2018) analysed Signal, WhatsApp and Threema groups and found that "the groups' closeness", meaning members' control over who is in the group, was "not end-to-end protected", and that strong properties of one-to-one Signal "do not hold for its group communication".

The membership problem is the dangerous one. If the *server* decides who is in the group, clients will happily hand the next sender key to whoever the server lists.

```
# Toy group with sender keys, not for production. Who gets my sender key?
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey as Ed
from cryptography.exceptions import InvalidSignature
admin = Ed.generate()                           # the group admin's identity key
trusted_admins = [admin.public_key()]           # learned when the group was made

def signed_change(signer, change):
    return change, signer.sign(change)

def vulnerable_members(server_list):
    return server_list                          # BUG: the server decides who is in

def checked_members(current, changes):
    members = set(current)
    for change, sig in changes:
        if not any(_ok(pk, sig, change) for pk in trusted_admins):
            print("  rejected unsigned change:", change.decode())
            continue
        members.add(change.decode().removeprefix("add:"))
    return members

def _ok(pk, sig, msg):
    try:
        pk.verify(sig, msg); return True
    except InvalidSignature:
        return False

current = {"ana", "bob", "cy"}
legit = signed_change(admin, b"add:di")
forged = (b"add:mallory", b"\0" * 64)           # the server cannot sign as admin
print("vulnerable sends key to:", sorted(vulnerable_members(current | {"mallory"})))
print("checked client:")
print("  sends key to:", sorted(checked_members(current, [legit, forged])))
```
*Vulnerable and fixed membership handling. The fix accepts membership changes only when signed by an identity the members already trust. Toy, not for production.*

```
vulnerable sends key to: ['ana', 'bob', 'cy', 'mallory']
checked client:
  rejected unsigned change: add:mallory
  sends key to: ['ana', 'bob', 'cy', 'di']
```
*Output when run. The server could list Mallory but cannot forge an admin's signature.*

Why the fix works: the decision "who receives keys" is bound to a key held only by group members, so the server is demoted to a courier. Real systems do this in different ways. Signal's **private group system** ([paper](https://eprint.iacr.org/2019/1416) by Melissa Chase and Greg Zaverucha of Microsoft Research with Trevor Perrin, ACM CCS 2020) stores the member list on the server as encrypted entries, and members prove with anonymous credentials that they belong, so the server neither sees nor controls the list. MLS (next two lessons) makes every membership change a signed, confirmed step of the group key schedule.

> **warn:** Showing "Mallory joined" in the timeline is not a fix. In large groups nobody reads membership events, as the Matrix researchers point out in lesson 18. Membership must be cryptographically authorised, or at least require explicit acceptance before keys are sent.

**Quiz:** What does a stolen sender key let an attacker do?
A. Read all past group messages
B. Read every member's messages forever
C. Nothing, sender keys are signed
D. Read that member's future group messages until the sender key is replaced, typically at the next membership change

*Answer:* D. Read that member's future group messages until the sender key is replaced, typically at the next membership change. The hash ratchet gives forward secrecy, so past keys are safe. But without a DH ratchet there is no healing; the chain continues until the group resets sender keys, which WhatsApp does when a member leaves.

**Quiz:** In the vulnerable toy, which party really controls the group's confidentiality?
A. The group admin
B. The server, because clients send keys to whatever member list it provides
C. Mallory
D. Nobody

*Answer:* B. The server, because clients send keys to whatever member list it provides. Whoever decides the recipient list of the sender key decides who can read. If that list is unauthenticated server data, the server holds the power E2EE was meant to remove.

## Lesson 14: MLS ratchet trees: updating a big group in log n steps

**MLS** (Messaging Layer Security), RFC 9420 (July 2023), is the IETF's standard for group key agreement. Its abstract promises "efficient asynchronous group key establishment with forward secrecy (FS) and post-compromise security (PCS) for groups in size ranging from two to thousands". The idea at its core was proposed in 2018 by Karthikeyan Bhargavan, Richard Barnes and Eric Rescorla as **TreeKEM**: tree plus KEM (key encapsulation mechanism).

Arrange the members as leaves of a binary tree. Every node has an **HPKE** key pair (Hybrid Public Key Encryption, [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180): a public-key encryption scheme built from a KEM, a KDF and an AEAD). Each member knows the private keys of the nodes on the path from its own leaf to the root. This **tree invariant**, says the RFC, "makes it possible to encrypt to all group members except one, with a number of ciphertexts that is logarithmic in the number of group members".

**Animation: Member A updates: fresh secrets up the path, one ciphertext per level**
1. Eight members A to H. Each knows the private keys on its own leaf-to-root path (A knows A, AB, ABCD and the root).
2. A picks a random path_secret[0] for node AB and derives the next ones by hashing: path_secret[n] = DeriveSecret(path_secret[n-1], "path").
3. A encrypts each path secret to the sibling subtree (the copath): AB's to B, ABCD's to CD, the root's to EFGH. Three ciphertexts for seven members.
4. Each member decrypts the one ciphertext addressed to a node it knows, then hashes upward to the same root secret. A's old keys are gone: healing for the whole group.

**Animation: A toy TreeKEM commit with real X25519 and AES-GCM**
1. Helpers: a DeriveSecret stand-in (HKDF), a node key pair derived from a path secret, and a toy HPKE (ephemeral X25519 plus AES-GCM).
2. A tree of 8 leaves and 7 parent nodes, each with a key pair.
3. A samples path_secret[0] and hashes it twice, giving secrets for AB, ABCD and the root.
4. One sealed box per level, each to the sibling node: leaf B, node CD, node EFGH. A replaces its path keys.
5. Each member opens the box at its level and hashes up the remaining levels. All seven reach A's new root secret.

```
ciphertexts sent: 3 for 7 other members
everyone has A's root secret: True
```
*Real output. Toy, not for production: real MLS uses RFC 9180 HPKE, a full key schedule, signatures, tree hashes and blank-node handling.*

**Removal and blanks.** To remove a member, the committer blanks that member's leaf and the nodes above it, then sends a fresh path that the removed member cannot decrypt, because every ciphertext goes to a node whose private key the removed member never held. Blank nodes are skipped by encrypting to their **resolution** (the non-blank nodes below them), so a tree full of departures costs more ciphertexts until members update again.

In a balanced tree of n members an update costs about log2(n) ciphertexts: 3 for 8, 10 for 1024. Pairwise fan-out needs n - 1.

> **key:** A ratchet tree lets any member inject fresh randomness for the whole group with a logarithmic number of encryptions. That gives groups the post-compromise security that sender keys lack, at a cost that scales to thousands.

**Quiz:** In an 8-member MLS tree, member A commits an update. To which node does A encrypt the new root's path secret?
A. To every leaf E, F, G and H separately
B. To node EFGH, whose private key exactly E, F, G and H hold
C. To the server
D. To node ABCD

*Answer:* B. To node EFGH, whose private key exactly E, F, G and H hold. The root's secret goes to the copath node on that level, EFGH. One ciphertext covers four members because they all know EFGH's private key by the tree invariant.

**Quiz:** Why can a removed member not read the group after the removing commit?
A. The server stops forwarding
B. MLS deletes their app
C. Their signature key expires
D. Every new path secret is encrypted only to nodes whose private keys the removed member never held, since their leaf and path were blanked

*Answer:* D. Every new path secret is encrypted only to nodes whose private keys the removed member never held, since their leaf and path were blanked. The commit rebuilds the path with fresh secrets and encrypts them to the remaining copath nodes. The removed member knows only old, blanked keys.

## Lesson 15: MLS in practice: proposals, commits, epochs and the two services

An MLS group moves through **epochs**. Each epoch has one shared **epoch secret**, from which the key schedule derives message encryption keys, an exporter for applications, and more. To change anything, a member sends **Proposals** (Add, Remove, Update) and then a **Commit** that applies a list of proposals and usually carries a fresh UpdatePath like the one in lesson 14. Everyone who processes the Commit moves to the next epoch.

New members join from a **KeyPackage**, a signed bundle of their HPKE key and credential that they uploaded earlier, playing the role of X3DH prekeys. The committer sends them a **Welcome** message with the secrets they need. Each member also keeps a **GroupContext** with the epoch number, a hash of the tree and a hash of the transcript of commits, which binds the keys to the exact group state.

**Animation: Alice adds Bob and Charlie, then Bob updates**
1. Bob and Charlie publish KeyPackages to the Delivery Service ahead of time, as with prekeys.
2. Alice fetches Bob's KeyPackage, checks its credential with the Authentication Service's rules, and commits an Add. Epoch 1 begins.
3. Adding Charlie: the Commit goes to existing members, the Welcome to Charlie. All three are in epoch 2.
4. Bob sends a Commit with a fresh UpdatePath. Any key stolen from Bob before epoch 3 no longer opens new messages.

**Two services, two kinds of trust.** RFC 9750 (April 2025), the MLS architecture, splits the infrastructure in two:

- The **Authentication Service** (AS) attests "bindings between application-meaningful identifiers and the public key material". It is the key directory of MLS, and RFC 9750 warns that "the compromise of the AS could allow an adversary to, among other things, impersonate group members", recommending HSMs (hardware security modules) for its root keys. Key transparency (lesson 11) is one way to keep it honest.
- The **Delivery Service** (DS) stores KeyPackages and routes messages. It is trusted for availability, not confidentiality: it can drop or delay messages and see metadata, but cannot read content or forge commits.

When handshake messages are encrypted, RFC 9750 notes that "any access control policies must be applied at the client", consistently on every client.

**Checking you share one group.** Every epoch also yields an **epoch_authenticator**. RFC 9420: if a member is impersonated by an active attacker, "the epoch_authenticator computed by their client will differ from those computed by the other group members". Comparing it out of band is a group-sized safety number, valid only for the current epoch.

**Cipher suites.** The mandatory one is MLS_128_DHKEMX25519_AES128GCM_SHA256_Ed25519: X25519 for HPKE, AES-128-GCM, HKDF over SHA-256 and Ed25519 signatures. All are classical; an IETF draft adds ML-KEM and hybrid suites, and NIST IR 8547 disallows ECC after 2035, so plan the move.

**Deployment.** In March 2025 the GSMA (the mobile operators' industry body) announced RCS (Rich Communication Services) Universal Profile 3.0, whose [new specifications](https://www.gsma.com/newsroom/article/rcs-encryption-a-leap-towards-secure-and-interoperable-messaging/) "define how to apply MLS within the context of RCS", aiming at interoperable E2EE between messaging apps from different vendors.

> **key:** MLS replaces ad hoc group logic with one rule: every change to membership or keys is a signed Commit that moves the whole group to a new epoch with a new secret. The AS must be kept honest; the DS only needs to deliver.

**Quiz:** In MLS, which service is trusted with identity, and what happens if it is compromised?
A. The Authentication Service; an attacker could issue credentials and impersonate members
B. The Delivery Service; messages get delayed
C. Neither; MLS needs no identity service
D. The Delivery Service; content can be read

*Answer:* A. The Authentication Service; an attacker could issue credentials and impersonate members. RFC 9750 says a compromised AS can generate and sign new credentials and impersonate group members. The DS is trusted only for delivery and cannot read content.

**Quiz:** A member lost their phone, which held their MLS state. What should happen in the group?
A. Nothing; the epoch secret expires daily
B. Change the group name
C. Remove that leaf (or have the member re-join and update) in a new Commit so later epochs use secrets the lost device cannot derive
D. Ask the DS to delete old messages

*Answer:* C. Remove that leaf (or have the member re-join and update) in a new Commit so later epochs use secrets the lost device cannot derive. The lost device knows the current epoch's secrets and its path keys. A Commit that removes or replaces its leaf, with a fresh path, gives post-compromise security; earlier epochs stay protected by forward secrecy once keys are deleted.

## Lesson 16: Many devices per person: Sesame, fan-out and linked-device phishing

People use a phone, a laptop and a tablet. Each device has its own keys, so "send to Bob" really means "send to each of Bob's devices, and to my own other devices so they show what I sent". Signal's **Sesame** spec (revision 2, 2017) manages these sessions. It notes that Alice and Bob "might each have several devices" and "might add and remove devices", and supports either per-user identity keys (all of a user's devices share one key pair) or per-device identity keys. The server "stores the current record of all users and devices": the **device list** is server data.

WhatsApp's multi-device design (July 2021) uses **client fan-out**: the sending client encrypts "N number of times to N number of different devices", each over its own pairwise session, with up to four companion devices besides the phone. Unlike Sesame's bare server record, the primary phone signs WhatsApp's device list and each companion's key, and security codes cover all devices, so a server cannot silently add a reader.

**Animation: Linked-device phishing: no exploit, just one QR scan**
1. The attacker starts the legitimate 'link a new device' flow on their own machine and gets a linking URI (rendered as a QR code).
2. The QR code is dressed up as a group invite or a security alert and sent to the victim.
3. The victim scans it with the messaging app, which treats it as a request to link a device and approves.
4. From now on the server lists the attacker's device as one of the victim's, and every sender fans out a copy to it.
5. Defence: the victim checks Settings, Linked devices, removes the unknown one, and its sessions stop receiving copies.

**Case: Russia-aligned actors against Signal (February 2025).** Google Threat Intelligence Group (GTIG) reported that the "most novel and widely used technique" was abuse of the "linked devices" feature with malicious QR codes, so that "future messages will be delivered synchronously to both the victim and the threat actor in real-time" without full device compromise. One cluster, UNC5792, altered Signal group-invite pages so that their redirect pointed at the device-linking URI instead of a group. APT44 (APT: advanced persistent threat; also called Sandworm, which governments attribute to the GRU's Main Centre for Special Technologies, unit 74455) worked to link Signal accounts on devices captured on the battlefield to actor infrastructure. GTIG called device linking "a low-signature form of initial access" with a risk of going unnoticed for long periods, and said new Signal releases contained hardened features against these campaigns.

> **key:** Every linked device is a full reader of future messages. The device list is the multi-device equivalent of a group member list: if it can change without the user noticing, E2EE quietly includes the attacker.

> **tip:** Defender view: teach high-risk users that a QR code from a chat or web page should never be scanned with the messaging app's link-device function; review linked devices regularly; prefer apps that notify on new links and show last-active times (WhatsApp's design shows when each companion was last used). In incident response, ask "which devices are linked?" before assuming malware.

**Quiz:** Why does a maliciously linked device not trigger the protocol's cryptographic checks?
A. The attacker breaks X3DH
B. Linked devices bypass encryption
C. It uses an old protocol version
D. The user approved it, so it gets a genuine identity in the user's device list, and senders legitimately encrypt to it

*Answer:* D. The user approved it, so it gets a genuine identity in the user's device list, and senders legitimately encrypt to it. The cryptography works exactly as designed: the device is enrolled through the real flow. That is why GTIG calls it low-signature; detection depends on the device list being visible and reviewed.

**Quiz:** In Sesame's model, who holds the authoritative list of a user's devices?
A. Each contact's phone
B. A blockchain
C. The user's SIM card
D. The server, which senders consult before fanning out

*Answer:* D. The server, which senders consult before fanning out. Sesame assumes a server that stores the current record of users and devices. That makes device-list changes a server-side power unless clients authenticate them: WhatsApp has the primary phone sign the device list, and Automatic Device Verification and security codes cover all devices, so the server cannot silently add one.

## Lesson 17: Backups and cloud copies: the quiet way around E2EE

Ratchets delete keys so that old messages cannot be decrypted. Backups exist to do the opposite: keep old messages readable after a phone is lost. Whatever protects the backup becomes the real protection for the whole history.

**Apple, standard protection.** Apple's [iCloud data security overview](https://support.apple.com/en-us/102651) says that with standard data protection the backup keys are "secured in Apple data centers", and if you use iCloud Backup and Messages in iCloud, "your backup includes a copy of the Messages in iCloud encryption key". So iMessage is E2EE in transit, but a standard iCloud backup lets Apple (or whoever compels Apple) recover the messages. **Advanced Data Protection** (ADP, optional) makes "iCloud Backup and everything inside it" end-to-end encrypted, "including the Messages in iCloud encryption key".

**The UK case.** In February 2025 the BBC and the Washington Post [reported](https://www.bbc.co.uk/news/articles/cgj54eq4vejo) that the UK Home Office had served Apple a notice under the Investigatory Powers Act 2016 seeking access to encrypted iCloud data; neither confirmed it. Apple's [support page](https://support.apple.com/en-us/122234) "Apple can no longer offer Advanced Data Protection in the United Kingdom to new users" says UK users who had not enabled ADP "will no longer have the option to do so", leaving iCloud Backup, iCloud Drive, Photos, Notes and other categories under standard protection, while "iMessage and FaceTime, remain end-to-end encrypted globally, including in the UK". Apple added: "we have never built a backdoor or master key to any of our products or services and we never will". The message content stays E2EE on the wire; the backup copy is where access moved.

**WhatsApp (September 2021)** offered [E2EE backups](https://engineering.fb.com/2021/09/10/security/whatsapp-e2ee-backups/) encrypted with a random key that users either keep themselves (a 64-digit key) or protect with a password. With a password, the key lives in an HSM-based **Backup Key Vault** that enforces "password verification attempts" and renders the key "permanently inaccessible after a limited number of unsuccessful attempts".

**Signal (September 2025)** began rolling out opt-in [secure backups](https://signal.org/blog/introducing-secure-backups/) protected by a 64-character recovery key generated on the device and "never shared with Signal's servers"; losing it means losing the backup.

Why the attempt limit matters: people choose short secrets. If the backup key is wrapped under a key derived only from a password or PIN, anyone who copies the wrapped blob can try every guess offline, as fast as their hardware allows. A slow KDF (key derivation function, from crypto-building-blocks) only multiplies the cost per guess. A vault that counts wrong guesses and erases the key turns the same short PIN into a hard limit.

```
# Toy backup-key protection, not for production. A 4-digit PIN protects
# a random 32-byte backup key in two different ways.
import hashlib, os, hmac
PIN = b"2580"
salt = os.urandom(16)
slow = lambda pin: hashlib.scrypt(pin, salt=salt, n=2**10, r=8, p=1, dklen=32)

# VULNERABLE: the key is wrapped under a key derived only from the PIN, and
# the wrapped blob sits on a server. Whoever copies the blob guesses offline.
check = hmac.new(slow(PIN), b"check", "sha256").digest()
for guess in range(10_000):
    g = f"{guess:04d}".encode()
    if hmac.new(slow(g), b"check", "sha256").digest() == check:
        print("offline attacker found PIN", g.decode(), "after", guess + 1, "guesses")
        break

# FIXED: a hardware-backed vault releases the key only for the right PIN
# and erases it after a fixed number of wrong tries.
class Vault:
    def __init__(s, pin, key, tries=10):
        s.pin, s.key, s.left = pin, key, tries
    def unlock(s, pin):
        if s.key is None:
            return "key erased"
        if hmac.compare_digest(pin, s.pin):
            return s.key
        s.left -= 1
        if s.left == 0:
            s.key = None
        return "wrong PIN"

v = Vault(PIN, os.urandom(32))
results = [v.unlock(f"{g:04d}".encode()) for g in range(12)]
print("vault answers:", results.count("wrong PIN"), "wrong, then", results[-1])
```
*Offline guessing against a PIN-wrapped key, and the attempt-limited vault that fixes it (scrypt at 2^10 for speed; at 2^17 all 10,000 PINs still fall, slower). Toy, not for production: a real vault is an HSM or secure element, and the PIN check itself must be protected in transit.*

```
offline attacker found PIN 2580 after 2581 guesses
vault answers: 10 wrong, then key erased
```
*Output when run. Even with scrypt the 4-digit space fell in a few seconds on a laptop; the vault allowed 10 guesses in total.*

**Animation: Where the message history can be recovered from**
1. Messages are E2EE between the phones. So far only the endpoints can read them.
2. A cloud backup whose key the provider holds: the provider (or a court, or a hacker of it) can decrypt the whole history.
3. E2EE backup, key wrapped under a short password with no attempt limit: anyone who copies the blob can guess offline.
4. E2EE backup with a long recovery key held by the user, or a short PIN behind an attempt-limited HSM: the provider stores only ciphertext.

**Backups can leak through the format, too.** The ETH Zürich analysis of Threema (lesson 18) found that Threema Safe compressed backup data before encrypting it, and since an attacker controls part of that data (their own username in the victim's contact list), the compressed size leaked information, as in the CRIME attack on TLS (where the length of compressed, encrypted traffic let an attacker guess secret HTTP headers). Forcing many backups could let an attacker "extract the victim user's long-term key". Threema has since mitigated the issues.

> **key:** A conversation is only as private as its least protected copy. Ask of every messenger: is the backup on by default, who holds its key, and is a short secret protected by an attempt limit?

**Quiz:** Bob's iMessage threads are E2EE, and Bob uses standard iCloud Backup with Messages in iCloud. Who can recover Bob's message history from Apple's servers?
A. Nobody, iMessage is end-to-end encrypted
B. Only Bob's contacts
C. Apple, because the backup includes the Messages in iCloud key and Apple holds the backup keys under standard protection
D. Only someone with Bob's unlocked phone

*Answer:* C. Apple, because the backup includes the Messages in iCloud key and Apple holds the backup keys under standard protection. Apple's own overview says the backup includes that key and that standard-protection backup keys are held in Apple data centers. Advanced Data Protection changes this by making the backup itself end-to-end encrypted.

**Quiz:** A design wraps the backup key with scrypt(PIN) and stores the wrapped key on the provider's server. What is the core weakness?
A. scrypt is broken
B. The backup is too large
C. AES cannot wrap keys
D. A short PIN can be guessed offline by anyone holding the wrapped key; nothing limits attempts

*Answer:* D. A short PIN can be guessed offline by anyone holding the wrapped key; nothing limits attempts. A slow KDF only raises the cost per guess; 10,000 PINs is still tiny. An HSM or secure element that counts failures (as in WhatsApp's vault) or a long random key held by the user removes offline guessing.

## Lesson 18: When protocols broke: Matrix (2022) and Threema (2023)

**Matrix** is an open, federated messaging standard; its flagship client is Element. Encryption uses **Olm** (a pairwise ratchet protocol) and **Megolm** (a sender-key-style group ratchet) on top of **homeservers**, the servers that hold each user's account and room state. In September 2022 Martin Albrecht and Daniel Jones (Royal Holloway), Sofía Celi (Brave) and Benjamin Dowling (Sheffield) published "Practically-exploitable Cryptographic Vulnerabilities in Matrix". Every attack "require[s] cooperation of the homeserver", which is exactly the attacker E2EE is meant to resist. Their summary: Matrix and Element "provided neither authentication nor confidentiality against homeservers that actively attack the protocol".

What broke, by root cause:

- **Server-controlled membership.** Room management messages "are not authenticated", so a malicious homeserver could add a user it controls, and members would share Megolm keys with it. A second variant added an attacker device to a real user's account. Element shows the event, but "in sufficiently big rooms such an event is likely to go unnoticed".
- **Identifier confusion.** Device IDs and key IDs were "used interchangeably", so a homeserver could get a target to verify a cross-signing identity (the key vouching for a user's devices) it controlled: a lack of **domain separation** (one value meaning two things).
- **Unverified key forwarding** and a **protocol confusion** (a Megolm key accepted if merely encrypted, not encrypted over Olm) let an attacker impersonate devices and steer a victim's key backup to an attacker key.
- **IV not under the MAC** in AES-CTR backups: a theoretical IND-CCA break.

Disclosed between May and July 2022, with fixes from 28 September 2022; Matrix treated server-controlled membership as an accepted risk to mitigate later.

```
# Toy, not for production: one signature, two meanings (no domain separation).
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey as Ed
from cryptography.exceptions import InvalidSignature
alice = Ed.generate()

def vouch_device(device_id, typed):       # "I verified this device"
    return alice.sign((b"device:" if typed else b"") + device_id)

def trusts_identity_key(sig, key_id, typed):   # "I verified this identity key"
    try:
        alice.public_key().verify(sig, (b"identity-key:" if typed else b"") + key_id)
        return True
    except InvalidSignature:
        return False

# A malicious server names a device with the same string as the ID of an
# identity key that the attacker controls, and Alice verifies "the device".
attacker_key_id = b"Q3vX9w...base64"
for typed in (False, True):
    sig = vouch_device(attacker_key_id, typed)
    print("typed labels" if typed else "untyped     ",
          "| device vouch accepted as identity-key vouch:",
          trusts_identity_key(sig, attacker_key_id, typed))
```
*The identifier-confusion bug class in miniature: one signature over an untyped string is accepted for a different purpose. The fix labels what is being signed. Toy, not for production.*

```
untyped      | device vouch accepted as identity-key vouch: True
typed labels | device vouch accepted as identity-key vouch: False
```
*Output when run.*

**Threema** is a Swiss messenger. In January 2023 Kenneth Paterson, Matteo Scarlata and Kien Tuong Truong (ETH Zürich, Applied Cryptography Group) presented seven attacks in three threat models (network attacker, compromised server, compelled access to an unlocked phone). Examples: one compromised client ephemeral key let an attacker impersonate that client to the server "forever"; a **vouch box** forgery used a cross-protocol interaction between the client-to-server protocol and the E2E protocol; a malicious server could reorder and delete messages undetected because timestamps were not integrity-protected; the **Kompromat** attack abused one long-term key being used for both registration and E2E messages, so a malicious server could make a user unwittingly encrypt a message of the server's choosing to another user; and Threema ID export allowed cloning an account from an unlocked phone in seconds. Threema released a new protocol, Ibex, in November 2022 to add forward security; the researchers believed all their findings were mitigated but had not audited Ibex.

**Animation: Matrix 2022: from small server powers to a full confidentiality break**
1. Start: a malicious homeserver, with every user and device verified, the strongest Matrix setting.
2. Design gap: the homeserver adds a member or device to the room. Clients share Megolm keys with it. Confidentiality broken.
3. Implementation gaps: forwarded keys accepted from anyone, then a Megolm/Olm protocol confusion upgrades them to fully trusted. Impersonation.
4. Chained: the attacker answers a new device's request for the backup key with its own key, and the homeserver can decrypt the backed-up Megolm sessions.
5. Fixes: authenticate room membership changes, domain-separate identifiers, accept keys only over verified Olm channels, check authenticity at decryption time, MAC the IV.

> **key:** The Threema authors' lessons apply to every messenger: good libraries do not make a good protocol ("don't roll your own cryptographic protocol"), beware cross-protocol interactions and use separate keys for separate purposes, and analyse a design formally before release rather than patching after breaks.

> **tip:** Defender view for anyone running Matrix or a similar federated service: your homeserver is in the threat model of your own users. Keep clients updated (most fixes were client-side), enable settings that refuse to send to unverified devices, and treat unexpected device or member additions in sensitive rooms as alerts.

**Quiz:** Why did Element showing "Mallory joined the room" not count as a fix for the membership attack?
A. The message was encrypted
B. Mallory could not read messages
C. Element hid the event
D. Membership was still unauthenticated server data; in big rooms a join event goes unnoticed while clients send keys to the new member

*Answer:* D. Membership was still unauthenticated server data; in big rooms a join event goes unnoticed while clients send keys to the new member. Detection by humans reading timelines does not scale. The keys flowed as soon as the server said Mallory was a member; the fix must stop that cryptographically.

**Quiz:** The Threema Kompromat attack and the Matrix identifier confusion share which root cause?
A. A key or signature valid in one context was accepted in another: no key separation or domain separation
B. Weak random numbers
C. Old TLS versions
D. Short passwords

*Answer:* A. A key or signature valid in one context was accepted in another: no key separation or domain separation. Kompromat reused one key across registration and E2E messages; Matrix let one signature serve for device IDs and key IDs. Separate keys per purpose and typed labels in every signed or MACed input prevent both.

## Lesson 19: Telegram's MTProto, and why messengers need proofs

**Telegram** uses its own protocol, **MTProto**, instead of TLS between clients and servers. Default chats and all group chats are protected only by that client-to-server layer, so Telegram's servers can read them; end-to-end encrypted "secret chats" are "only optional and not available for group chats", as the analysis by Martin Albrecht, Lenka Mareková, Kenneth Paterson and Igors Stepanovs puts it ("Four Attacks and a Proof for Telegram", IEEE S&P 2022). Disclosed to Telegram on 16 April 2021:

1. A network attacker could **reorder messages** from client to server (their example turns "yes to pizzas, no to crimes" around).
2. An attacker could tell which of two special messages was encrypted, via resending of acknowledgements (theoretical).
3. Client code on Android, iOS and Desktop could in principle leak plaintext through timing, needing millions of messages: "almost impossible to carry out in practice".
4. An attacker-in-the-middle on the initial key negotiation, needing billions of messages within minutes.

Telegram fixed these, and the authors proved MTProto secure *with their changes*, under unusual assumptions on its building blocks.

```
# Toy, not for production: authenticated encryption alone does not fix ORDER.
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.exceptions import InvalidTag
key = AESGCM(AESGCM.generate_key(128))
msgs = [b"I say yes to", b"all the pizzas", b"I say no to", b"all the crimes"]

def seal(i, m, with_counter):
    n = os.urandom(12)
    ad = i.to_bytes(8, "big") if with_counter else b""
    return i, n, key.encrypt(n, m, ad)

for with_counter in (False, True):
    wire = [seal(i, m, with_counter) for i, m in enumerate(msgs)]
    wire[1], wire[3] = wire[3], wire[1]          # the network swaps two messages
    expected, shown = 0, []
    for _, n, ct in wire:
        ad = expected.to_bytes(8, "big") if with_counter else b""
        try:
            shown.append(key.decrypt(n, ct, ad).decode())
            expected += 1
        except InvalidTag:
            shown.append("<rejected: out of order>")
            break
    print("counter in AD" if with_counter else "no counter   ", "|", " / ".join(shown))
```
*Authenticated encryption alone does not stop reordering. Binding a sequence number into the associated data does. Toy, not for production; real protocols buffer or reject depending on the transport.*

```
no counter    | I say yes to / all the crimes / I say no to / all the pizzas
counter in AD | I say yes to / <rejected: out of order>
```
*Output when run. Each message is individually authentic, but their order is not.*

**Animation: Analyses of messaging protocols, and what each found**
1. 2016 to 2017: Cohn-Gordon, Cremers, Dowling, Garratt and Stebila prove the security of Signal's key exchange core (X3DH plus Double Ratchet), with no major flaws found.
2. 2018: Rösler, Mainka and Schwenk: group closeness and integrity not end-to-end protected in Signal, WhatsApp and Threema groups.
3. 2021 to 2023: Telegram (4 attacks, then a proof of the fixed protocol), Matrix (practical breaks), Threema (7 attacks).
4. 2023 to 2025: proofs arrive before or with deployment: PQXDH (ProVerif and CryptoVerif), iMessage PQ3 (Tamarin and a game-based proof), and SPQR with its own security proofs.

**What a proof buys.** The Telegram authors' "somewhat opinionated" discussion defends the advice "don't roll your own crypto": standard protocols come with a proof that roughly says no adversary with stated capabilities can break stated goals unless a primitive is weak, which "significantly reduces the risk of catastrophic failure". Machine-checked tools make that routine: **ProVerif** works in a symbolic model and "is very efficient and fully automated"; **CryptoVerif** follows computational proof techniques under assumptions like IND-CCA; **Tamarin** was used for PQ3.

Proofs have limits. They cover the model, not the code, and the Matrix and Telegram client bugs were in implementations. They are a floor, not a ceiling.

> **warn:** Common misconception: "Telegram is encrypted, so it is like Signal". By default it is client-to-server encryption, like TLS to a web service: the provider can read cloud chats and all groups. Only optional one-to-one secret chats are end to end.

**Quiz:** Every message in a protocol is protected by AES-GCM. Why could a network attacker still change the meaning of a conversation?
A. GCM is malleable
B. The nonces are random
C. Nothing binds each message to its position, so reordering valid ciphertexts goes undetected
D. GCM hides lengths

*Answer:* C. Nothing binds each message to its position, so reordering valid ciphertexts goes undetected. Authenticity is per message. Order needs a counter or transcript hash inside the authenticated data, as in the fixed toy, the Double Ratchet's message numbers, or MLS's transcript hash.

**Quiz:** A vendor says its new messenger protocol is secure because it uses only libsodium primitives. What is the strongest response?
A. Libsodium is outdated
B. Ask which AES key size it uses
C. Secure primitives do not make a secure protocol; ask for a published specification and a security analysis, ideally machine-checked, of the protocol itself
D. Accept it; libraries cannot be misused

*Answer:* C. Secure primitives do not make a secure protocol; ask for a published specification and a security analysis, ideally machine-checked, of the protocol itself. Threema used NaCl (a well-reviewed crypto library; libsodium is its fork) and Telegram used standard primitives; the breaks were in how they were composed. The Threema authors extend the mantra to "don't roll your own cryptographic protocol".

## Lesson 20: Operational failures: Signalgate and the TeleMessage archive (2025)

Strong protocols do not stop people from adding the wrong person, using an unapproved app, or running a modified client. Two linked cases from 2025 show each failure.

**Signalgate (2025).** Senior US officials discussed airstrikes on Houthi forces in Yemen in a Signal group chat that also included Jeffrey Goldberg, editor-in-chief of The Atlantic, who reported it. After it became public, the Senate Armed Services Committee asked the Department of Defense Office of Inspector General (DoD OIG) on 26 March 2025 to review it.

In December 2025 the OIG released two reports. As reported by [The Register](https://www.theregister.com/2025/12/04/dod_hegseth_broke_pentagon_policy_signal/), the first (DODIG-2026-021) found the messages repeated material from a US Central Command email marked SECRET//NOFORN (classified Secret, not releasable to foreign nationals), and that Secretary of Defense Pete Hegseth did not comply with DoD rules by using a personal device and a non-approved commercial messaging app, risking "potential compromise of sensitive DoD information". It made no recommendation about the Secretary's use because this was "only one instance of a larger, DoD-wide issue", asking Central Command only to review its classification procedures. The [second (DODIG-2026-022)](https://www.oversight.gov/sites/default/files/documents/reports/2025-12/DODIG_2026_022%20-%20Final_Redacted%20SECURE.pdf) summarised seven earlier OIG reports from 2021 to 2024 on unapproved messaging.

Notice what Signal did and did not do. The encryption worked; nobody broke a key. The failure was **membership** (a journalist was in the group), **policy** (classified material on an unapproved app and personal phones, where Signal itself was not the approved system for that information) and **records** (government records-retention rules versus disappearing messages, a setting that deletes messages from every device after a chosen time).

**TeleMessage (May 2025).** 404 Media reported that a Reuters photo showed Mike Waltz, a senior official who had been in that group chat, using **TM SGNL**, a modified Signal client from TeleMessage that archives copies of messages for record keeping. Security researcher and journalist Micah Lee analysed its published Android source and found that its archive server received **plaintext** chat logs. The [NVD entry for CVE-2025-47729](https://nvd.nist.gov/vuln/detail/CVE-2025-47729) states the archiving backend "holds cleartext copies of messages", unlike the vendor's "End-to-End encryption from the mobile phone through to the corporate archive" claim, "as exploited in the wild in May 2025". A second flaw, [CVE-2025-48927](https://nvd.nist.gov/vuln/detail/CVE-2025-48927), exposed a heap dump endpoint (`/heapdump`) of Spring Boot Actuator, a Java framework's management add-on, so attackers could download memory with messages. CISA added CVE-2025-47729 to its Known Exploited Vulnerabilities (KEV) catalog on 12 May 2025 and CVE-2025-48927 on 1 July 2025.

**Animation: TM SGNL: a client that adds a third end**
1. TM SGNL registers with the real Signal service and interoperates, so a Signal user cannot tell a contact is running it.
2. After decrypting, the modified client copies every message to TeleMessage's archive server: plaintext leaves the endpoint.
3. The archive server exposed a heap dump URL. Memory snapshots contained chat content and credentials, and were downloaded by attackers.
4. Defence: approved, audited archiving designs; inventory of which clients are allowed; and the knowledge that any participant's client is an end you do not control.

> **key:** E2EE protects the channel between ends. It cannot decide who the ends are (group membership), what an end does with plaintext (archiving clients, screenshots, backups), or whether that channel is the right one for the information (classification and records policy).

> **tip:** Defender view for organisations: publish which messaging apps are approved for which data, manage them on enrolled devices, audit group membership for sensitive rooms, decide retention deliberately (legal records rules can conflict with disappearing messages), and run archiving through vetted designs. Detection: mobile device management inventories reveal unapproved or modified clients; CISA's KEV listing is a prompt to hunt for TeleMessage use.

**Quiz:** In Signalgate, which security property of Signal failed?
A. Forward secrecy
B. Post-compromise security
C. None of the cryptographic ones; an unintended participant was in the group and the app was used outside policy
D. Sealed sender

*Answer:* C. None of the cryptographic ones; an unintended participant was in the group and the app was used outside policy. The journalist received messages because they were a member. Encryption delivered to every member exactly as designed; the failures were membership and policy, per the OIG findings.

**Quiz:** You use real Signal; your contact uses TM SGNL. Where can your messages to them end up in plaintext?
A. Nowhere; your app encrypts end to end
B. On TeleMessage's archive server, because the contact's modified client copies decrypted messages there
C. On Signal's servers
D. In your own backup only

*Answer:* B. On TeleMessage's archive server, because the contact's modified client copies decrypted messages there. Encryption ends at the recipient's device, and that device's client forwarded plaintext to an archive. Micah Lee also notes Signal users cannot tell when a contact runs TM SGNL.

## Lesson 21: Lawful access and client-side scanning

Governments argue that E2EE hides serious crime, especially child sexual abuse material (CSAM), from investigators. Since E2EE leaves no server-side plaintext, proposals moved to the endpoint: **client-side scanning** (CSS), analysing content on the device before encryption or after decryption. A 2021 report by Hal Abelson and 13 coauthors (security and cryptography researchers including Ross Anderson, Whitfield Diffie and Bruce Schneier), ["Bugs in our Pockets: The Risks of Client-Side Scanning"](https://arxiv.org/abs/2110.07450), describes the pitch: instead of weakening encryption or giving police backdoor keys, CSS "would enable on-device analysis of data in the clear" and report matches. Their conclusion: CSS "neither guarantees efficacious crime prevention nor prevents surveillance" and "creates serious security and privacy risks for all society".

**Animation: Where client-side scanning sits**
1. Normal E2EE: the plaintext exists only inside the two devices.
2. CSS adds a matcher before encryption, with a database of target fingerprints supplied from outside. A match sends a report off the device.
3. The new risks: whoever controls the database controls what is searched for; the matcher can be fooled into false matches or misses; and every device now runs a reporting channel.

**Apple, 2021 to 2022.** In August 2021 Apple announced a plan to scan photos stored in iCloud for CSAM on the device, matching against known images. A perceptual hash called **NeuralHash** (a hash designed so that similar-looking images give the same value, unlike a cryptographic hash) did the matching. [Lukas Struppek and coauthors](https://arxiv.org/abs/2111.06628) showed that "an adversary can manipulate the hash values by applying slight changes in images", "forcing or preventing hash collisions", which permits "from hiding abusive material to framing innocent users". Apple paused in September 2021 and told [WIRED](https://www.wired.com/story/apple-photo-scanning-csam-communication-safety-messages/) in December 2022 that the CSAM-detection tool for iCloud Photos was dead, focusing instead on opt-in Communication Safety features.

**UK, Online Safety Act 2023, [section 121](https://www.legislation.gov.uk/ukpga/2023/50/section/121).** Ofcom (the UK communications regulator) may, if it considers it "necessary and proportionate", give a provider a notice requiring it to "use accredited technology to identify CSEA content, whether communicated publicly or privately" (CSEA: child sexual exploitation and abuse), or to use "best endeavours to develop or source" such technology. For an E2EE service, identifying privately communicated content implies scanning at the endpoint. Separately, as lesson 17 showed, Apple withdrew Advanced Data Protection for new UK users. Access mechanisms become targets themselves: in 2024 the FBI and CISA [said](https://www.cisa.gov/news-events/news/joint-statement-fbi-and-cisa-peoples-republic-china-prc-targeting-commercial-telecommunications) PRC actors inside US telecom networks copied information "subject to U.S. law enforcement requests pursuant to court orders".

**EU.** The Commission's May 2022 proposal for a regulation to combat child sexual abuse online included mandatory **detection orders**, criticised for applying to E2EE services. On 26 November 2025 the Council [adopted a position](https://eucrim.eu/news/csa-regulation-council-position-reached/) without mandatory detection orders, making the existing voluntary scanning regime permanent instead. Trilogue negotiations (three-way talks between Commission, Council and Parliament) started on 9 December 2025; a [Council note](https://data.consilium.europa.eu/doc/document/ST-9139-2026-INIT/en/pdf) records the fourth on 11 May 2026. Meanwhile the interim rule allowing voluntary scanning lapsed on 3 April 2026 after Parliament rejected an extension, then was [reinstated](https://eucrim.eu/news/interim-rules-on-voluntary-csam-detection-reinstated-until-2028/) by Regulation (EU) 2026/1881 until 3 April 2028. Check the current text before relying on any detail.

> **key:** No known design lets a third party inspect E2EE content "only for bad content": either something outside the two ends learns about plaintext, or it does not. Every proposal moves that knowledge somewhere (a key escrow, a scanner, a backup), and that place becomes the new target.

**Quiz:** A proposal says scanning happens "on the device, so encryption is not weakened". What is the strongest technical objection?
A. The plaintext is analysed and results leave the device, so whoever controls the matcher or its database gains a surveillance channel, and the matcher can be fooled
B. Phones are too slow
C. Scanning breaks the Double Ratchet
D. Perceptual hashes are post-quantum

*Answer:* A. The plaintext is analysed and results leave the device, so whoever controls the matcher or its database gains a surveillance channel, and the matcher can be fooled. The cipher is untouched, but the end is no longer private. Bugs in our Pockets argues CSS neither guarantees crime prevention nor prevents surveillance, and NeuralHash research showed collisions can be forced or avoided.

**Quiz:** Why does a NeuralHash-style perceptual hash behave differently from SHA-256 for this purpose?
A. It is longer
B. It uses a key
C. It is designed so similar images collide, which makes deliberate collisions and evasions possible with small image changes
D. It is computed on the server

*Answer:* C. It is designed so similar images collide, which makes deliberate collisions and evasions possible with small image changes. A cryptographic hash changes completely on any change, so it only finds exact copies. A perceptual hash tolerates changes by design, and Struppek et al. showed slight changes can force or prevent matches.

## Lesson 22: Reviewing a secure messenger, and where to practise

Put the course together as questions to ask of any messaging product, protocol or deployment:

1. **Ends**: where is plaintext? Which clients (including modified or archiving ones) and devices are ends?
2. **First key**: X3DH, PQXDH or MLS KeyPackages? Are signatures checked before use, one-time keys deleted, encodings typed?
3. **Ongoing keys**: forward secrecy and post-compromise security? Bounds on skipped keys? Post-quantum rekeying (SPQR, PQ3)?
4. **Who is who**: safety numbers or codes, key-change warnings, key transparency with self-monitoring?
5. **Who is in**: are group and device membership changes authenticated, or does the server decide?
6. **Metadata**: what does the server log; sealed sender or equivalent; private groups; what timing leaks remain?
7. **Copies**: backups on by default? Who holds the key? Attempt limits?
8. **Assurance**: published specification, formal analysis, independent audits, a disclosure record.

**Animation: One review, eight questions, mapped to the course**
1. Keys: questions 2 and 3, the handshake and the ratchets (lessons 2 to 9).
2. Identity and membership: questions 4 and 5 (lessons 10, 11, 13 to 16). Most real breaks lived here.
3. Around the protocol: questions 1, 6 and 7, the ends, metadata and copies (lessons 1, 12, 17, 20).
4. Assurance, question 8: proofs, audits and how past breaks were handled (lessons 5, 18, 19).

```
# A review note template (fill one per product or deployment)
product: "<name and version>"
ends:            # where plaintext exists
  devices_per_user: "<limit, linking flow, alerts>"
  third_party_clients_allowed: "<yes/no, which>"
first_key: "<X3DH | PQXDH | MLS KeyPackage>; signature checked before DH: <yes/no>"
ratchet: "<FS, PCS, MAX_SKIP value, PQ rekeying>"
identity: "<safety numbers, key transparency, change warnings>"
membership: "<who authorises adds and removes; signed or server data>"
metadata: "<server logs, sealed sender, group privacy, receipts>"
backups: "<default on/off, key holder, attempt limit>"
assurance: "<spec link, formal analysis, audits, past advisories>"
```
*A YAML template for writing up a review. Fill every field from documentation or testing on your own accounts and devices.*

**Practise legally.** Everything in this course can be explored without touching anyone else's messages:

- Re-run and extend the toy protocols here in a scratch venv; for example, add header encryption to the toy ratchet or a Remove operation to the toy tree.
- [CryptoHack](https://cryptohack.org/) has free challenges on Diffie-Hellman, elliptic curves and AES misuse.
- [The Cryptopals crypto challenges](https://cryptopals.com/) walk through breaking misused primitives such as repeated-key XOR and CTR nonce reuse, the bug in lesson 6.
- [CyLab Security Academy](https://cylabacademy.org/), the free practice platform that picoCTF now points learners to.
- Read the [Signal specifications](https://signal.org/docs/) and RFC 9420 alongside open-source implementations, and test only on your own accounts and devices: intercepting or decrypting other people's messages is illegal in most countries.

> **key:** A secure messenger is a protocol plus a key directory plus a membership system plus clients plus backups plus people. The cryptography of the best-known protocols is strong and analysed; the failures in this course were nearly all at the joints.

**Quiz:** A messenger uses the Signal protocol for content but lets its server add devices to accounts silently. Which review question exposes the risk?
A. 2, first key
B. 6, metadata
C. 8, assurance
D. 5, who is in (device and group membership)

*Answer:* D. 5, who is in (device and group membership). Server-controlled device lists let the server enrol a reader, as in the Matrix device attack and linked-device phishing. The handshake and ratchet are fine; membership is not authenticated.

**Quiz:** Which finding is the most serious for a high-risk user population?
A. The app uses AES-256 instead of AES-128
B. Safety numbers are 60 digits
C. The app supports MLS
D. Message history is backed up by default to a cloud where the provider holds the key

*Answer:* D. Message history is backed up by default to a cloud where the provider holds the key. A provider-held backup key recreates everything E2EE removed, for the whole history at once. The others are neutral or positive.

## Sources

- [Signal: The X3DH Key Agreement Protocol (Marlinspike, Perrin)](https://signal.org/docs/specifications/x3dh/)
- [Signal: The PQXDH Key Agreement Protocol (Kret, Schmidt)](https://signal.org/docs/specifications/pqxdh/)
- [Signal: The Double Ratchet Algorithm, revision 4 (with SPQR and Triple Ratchet)](https://signal.org/docs/specifications/doubleratchet/)
- [Signal: The Sesame Algorithm (multi-device session management)](https://signal.org/docs/specifications/sesame/)
- [RFC 9420: The Messaging Layer Security (MLS) Protocol](https://www.rfc-editor.org/rfc/rfc9420)
- [RFC 9750: The Messaging Layer Security (MLS) Architecture](https://www.rfc-editor.org/rfc/rfc9750)
- [Signal blog: Quantum Resistance and the Signal Protocol (PQXDH, 2023)](https://signal.org/blog/pqxdh/)
- [Signal blog: Signal Protocol and Post-Quantum Ratchets (SPQR, 2025)](https://signal.org/blog/spqr/)
- [Signal blog: Technology preview: Sealed sender for Signal (2018)](https://signal.org/blog/sealed-sender/)
- [Cryspen: An Analysis of Signal's PQXDH (Bhargavan, Jacomme, Kiefer, Schmidt)](https://cryspen.com/post/pqxdh/)
- [Cohn-Gordon et al.: A Formal Security Analysis of the Signal Messaging Protocol](https://eprint.iacr.org/2016/1013)
- [Apple Security Research: iMessage with PQ3](https://security.apple.com/blog/imessage-pq3/)
- [Apple Security Research: iMessage Contact Key Verification](https://security.apple.com/blog/imessage-contact-key-verification/)
- [Meta Engineering: Deploying key transparency at WhatsApp](https://engineering.fb.com/2023/04/13/security/whatsapp-key-transparency/)
- [Melara et al.: CONIKS: Bringing Key Transparency to End Users (USENIX Security 2015)](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/melara)
- [WhatsApp Encryption Overview technical white paper](https://www.whatsapp.com/security/WhatsApp-Security-Whitepaper.pdf)
- [Meta Engineering: How WhatsApp enables multi-device capability](https://engineering.fb.com/2021/07/14/security/whatsapp-multi-device/)
- [Rösler, Mainka, Schwenk: More is Less: On the End-to-End Security of Group Chats](https://eprint.iacr.org/2017/713)
- [Martiny et al.: Improving Signal's Sealed Sender (NDSS 2021)](https://www.ndss-symposium.org/ndss-paper/improving-signals-sealed-sender/)
- [Albrecht, Celi, Dowling, Jones: Practically-exploitable Cryptographic Vulnerabilities in Matrix](https://nebuchadnezzar-megolm.github.io/)
- [Paterson, Scarlata, Truong: Three Lessons from Threema](https://breakingthe3ma.app/)
- [Albrecht, Mareková, Paterson, Stepanovs: Security Analysis of Telegram (Symmetric Part)](https://mtpsym.github.io/)
- [Google Threat Intelligence Group: Signals of Trouble (linked-device phishing, 2025)](https://cloud.google.com/blog/topics/threat-intelligence/russia-targeting-signal-messenger)
- [Micah Lee: TeleMessage can access plaintext chat logs (TM SGNL analysis)](https://micahflee.com/despite-misleading-marketing-israeli-company-telemessage-used-by-trump-officials-can-access-plaintext-chat-logs/)
