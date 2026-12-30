# Using cryptography safely: how real systems got it wrong

Why sound primitives fail in real systems: unauthenticated encryption, padding oracles, nonce reuse, signature nonces, timing, weak randomness, bad MACs, unchecked parameters and protocol confusion, with fixes in code.

Security · Advanced · 13 lessons · about 165 minutes · https://devdump.katkode.com/courses/cryptographic-attacks

Why it matters: Most real crypto failures are misuse of sound primitives (nonce reuse, unauthenticated encryption, non-constant-time checks, weak randomness, wrong padding). Security engineers are expected to spot and fix these in review.

Prerequisites: [TLS and PKI in practice](https://devdump.katkode.com/courses/tls-pki.md)

## What you will learn

- Explain why decrypting unauthenticated ciphertext creates oracles, and fix it with an AEAD or encrypt-then-MAC
- Describe how padding oracles, Lucky Thirteen and ROBOT worked and why removing RSA key exchange beats patching
- Design a nonce scheme for AES-GCM with a message budget, or choose XChaCha20-Poly1305 or AES-GCM-SIV
- Explain why ECDSA's k must be unique, unpredictable and secret, and use deterministic or Ed25519 signing
- Spot non-constant-time comparisons, weak randomness and homemade MACs in code review, and write the fixes
- Validate keys, points, signature values and algorithms against configuration rather than the message
- Prevent downgrade and cross-protocol attacks with one key per purpose, context labels and mandatory options

## Lesson 1: Sound primitives, broken systems: how crypto use fails

A shop encrypts its session cookies with AES (the Advanced Encryption Standard), which nobody has broken. The cookie format leaks nothing. Yet an attacker reads every cookie, because the server answers "bad padding" for one kind of broken cookie and "bad data" for another. AES was never attacked; the **way it was used** was.

This course is about that gap. The prerequisite *Cryptography for engineers* ended with nine rules for using crypto; *TLS and PKI in practice* showed how the TLS protocol applies them. Here we take each failure class in turn, see how real systems got it wrong, and write the correct version in code next to the misuse. It is a defensive course: we explain why each misuse is dangerous and describe what attackers achieved in words, without attack code.

How often is the maths the problem? In 2014 David Lazar, Haogang Chen, Xi Wang and Nickolai Zeldovich, systems security researchers at MIT CSAIL (the Computer Science and Artificial Intelligence Laboratory), sorted the 269 cryptographic vulnerabilities in the CVE database from January 2011 to May 2014 (CVE, Common Vulnerabilities and Exposures, is the public list of known vulnerabilities). Only 17% were bugs inside cryptographic libraries; the remaining 83% were applications **misusing** libraries. They also sorted each bug by layer: the primitive itself (AES, Diffie-Hellman), the protocol that combines primitives (TLS), or the application.

**Animation: Where 269 crypto CVEs lived (Lazar et al., 2011 to 2014)**
1. Counts from the paper's Figure 2. Bugs in primitives and libraries are rare but hit every user of that library at once.
2. Most bugs (223 of 269) sit in application code that calls a sound library wrongly: plaintext storage, hard-coded keys, weak randomness, skipped certificate checks.
3. Protocol bugs (39) include padding oracles and timing leaks in TLS implementations, which lessons 3, 4 and 8 cover.

The failure classes this course covers, one or two lessons each:

1. **Unauthenticated encryption and padding errors** (lessons 2 to 4): decrypting data nobody has checked, and error messages that reveal what went wrong.
2. **Nonce and IV reuse** (lessons 5 and 6): a value that must be unique per message, repeated.
3. **Signature nonces** (lesson 7): the per-signature secret in ECDSA (the Elliptic Curve Digital Signature Algorithm) reused, predictable or leaked.
4. **Secret-dependent timing** (lesson 8): code whose running time depends on a secret.
5. **Weak or shared randomness** (lesson 9).
6. **Homemade MAC constructions** (lesson 10): hash(key + message), ambiguous encodings, replays.
7. **Attacker-chosen parameters** (lesson 11): curves, points, signature values, algorithm names.
8. **Downgrade and protocol confusion** (lesson 12): one key or one negotiation shared by a strong and a weak mode.

One word recurs. In cryptography an **oracle** is anything an attacker can query that answers a question about secret data without revealing the key: a server that says "padding invalid", a login that takes slightly longer when the first byte is right, a device that signs whatever it is sent. One answer leaks little. An attacker who can ask thousands of times, choosing each question from the previous answers, can turn those leaks into a decryption or a stolen key. Many failures in this course are oracles nobody meant to build.

**Animation: Five questions a reviewer asks of every crypto call**
1. Every crypto call has the same shape: a key, some input, some randomness, and results somebody can observe.
2. 1. What can the attacker choose? Ciphertexts, public keys, curve parameters, signature values and algorithm names all arrive from outside and must be checked.
3. 2. What can the attacker observe? Distinct error messages, timing differences and accept or reject decisions are all answers an oracle can give.
4. 3. What must never repeat, and where does randomness come from? Nonces, IVs and signature secrets come from here; so do keys.
5. 4. Is anything secret compared? Tags, tokens and hashes of secrets need constant-time comparison.
6. 5. Is this key used for exactly one purpose, in exactly one protocol? Shared keys let the weakest use break the strongest.

A practical first pass over a codebase is a search for patterns that should prompt those questions. The script below is a teaching sketch, not a scanner you should rely on: every hit is a question for a human reviewer, and many real bugs will not match any pattern. Linters such as **Bandit** (an open-source tool that scans Python code for common security problems) ship similar rules; its check B311, for example, flags every use of the `random` module, which is unsafe for secrets.

```
import re

# A first-pass review aid: each pattern is a QUESTION for a human,
# not proof of a bug. Linters such as Bandit go further.
CHECKS = [
    (r"modes\.(CBC|CTR|CFB8?)\(", "unauthenticated mode: where is the MAC?"),
    (r"PKCS1v15\(\)", "RSA v1.5 padding: encryption or signature?"),
    (r"nonce\s*=\s*(b['\"]|bytes\()", "constant nonce?"),
    (r"\brandom\.(random|randint|choice|getrandbits)\(", "non-crypto RNG"),
    (r"(sig|tag|mac|digest)\w*\s*==", "== on a secret value: timing"),
    (r"sha(1|256|512)\(\s*(key|secret)\s*\+", "hash(key + msg): use HMAC"),
    (r"alg(orithm)?\s*=\s*(header|token|request)", "attacker picks algorithm?"),
]

def review(source: str):
    for n, line in enumerate(source.splitlines(), 1):
        for pat, why in CHECKS:
            if re.search(pat, line):
                print(f"line {n}: {why}")

review('''
iv = os.urandom(16)
enc = Cipher(algorithms.AES(k), modes.CBC(iv)).encryptor()
token = "%x" % random.getrandbits(64)
if sig_received == expected: grant()
alg = header["alg"]
''')
# line 3: unauthenticated mode: where is the MAC?
# line 4: non-crypto RNG
# line 5: == on a secret value: timing
# line 6: attacker picks algorithm?
```
*Run on the five-line sample, it prints four questions. Line 2 (a random IV) is fine and is not flagged; line 3 is, because CBC alone gives no integrity.*

> **key:** Strong algorithms fail through their callers. When reviewing crypto, ask what the attacker can choose, what they can observe, what must never repeat, what is compared, and whether each key has one job. The rest of this course is those five questions applied to real failures.

**Quiz:** A code review finds `if request_sig == expected_sig:` in a webhook handler that uses HMAC-SHA-256. Which reviewer question does this line raise?
A. What must never repeat?
B. Is anything secret compared?
C. Where does randomness come from?
D. Is the key used for one purpose?

*Answer:* B. Is anything secret compared?. The expected HMAC tag is secret until the attacker has it, and `==` may stop at the first differing byte, so response time can leak how much of a guess is right. Lesson 8 covers the fix, `hmac.compare_digest`. Nothing here repeats or draws randomness.

**Quiz:** According to Lazar and colleagues' study of 269 crypto CVEs from 2011 to 2014, where did most of the bugs sit?
A. In the cryptographic primitives such as AES
B. In protocol implementations such as TLS libraries
C. In applications calling crypto libraries incorrectly
D. Spread evenly across the three layers

*Answer:* C. In applications calling crypto libraries incorrectly. 223 of 269 were application bugs (83%), such as hard-coded keys, plaintext storage, weak seeds and skipped certificate checks. Primitive bugs were 7. That is why this course focuses on how crypto is used.

## Lesson 2: Unauthenticated encryption: why decryption must refuse first

Start with a tiny experiment. Encrypt the 16-byte cookie `role=user;id=42;` with AES-CBC (Cipher Block Chaining, from the prerequisite course), change one bit of the ciphertext in transit, and decrypt. What happens? No error. This demo skips padding removal, so you get all 32 bytes back: 16 of garbage and a padding block with one bit flipped, and your code carries on with them. Had it removed the padding, that flipped bit would raise "bad padding", the one error CBC can give, and lesson 3 shows why that error is dangerous.

That is the core problem with **unauthenticated** modes (CBC, CTR, and CFB, cipher feedback, which lesson 6 meets in Zerologon): decryption is a pure function that turns *any* bytes into *some* plaintext. It cannot fail except, sometimes, on padding. So every decryption of attacker-supplied ciphertext hands the attacker a machine that processes plaintext they shaped, and every difference in how your code reacts to that plaintext becomes something they can measure.

```
import os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives import padding
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.exceptions import InvalidTag

key = os.urandom(32)

# MISUSE: CBC with no authentication. decrypt() returns whatever
# the bytes turn into, so the caller cannot tell tampering from data.
def cbc_encrypt(pt: bytes) -> bytes:
    iv = os.urandom(16)
    p = padding.PKCS7(128).padder()
    enc = Cipher(algorithms.AES(key), modes.CBC(iv)).encryptor()
    return iv + enc.update(p.update(pt) + p.finalize()) + enc.finalize()

def cbc_decrypt(blob: bytes) -> bytes:
    dec = Cipher(algorithms.AES(key), modes.CBC(blob[:16])).decryptor()
    return dec.update(blob[16:]) + dec.finalize()   # no integrity check

blob = bytearray(cbc_encrypt(b"role=user;id=42;"))
blob[20] ^= 0x01                         # one bit changed in transit
out = cbc_decrypt(bytes(blob))
print(len(out), out[:16] != b"role=user;id=42;")  # 32 True: corrupted, no error

# CORRECT: an AEAD refuses before returning a single byte.
aead = AESGCM(AESGCM.generate_key(bit_length=256))
nonce = os.urandom(12)
ct = bytearray(aead.encrypt(nonce, b"role=user;id=42;", b"cookie-v1"))
ct[4] ^= 0x01
try:
    aead.decrypt(nonce, bytes(ct), b"cookie-v1")
except InvalidTag:
    print("rejected: nothing decrypted")
```
*Real output. CBC returns corrupted data without complaint; AES-GCM (an AEAD, authenticated encryption with associated data) raises InvalidTag and returns nothing.*

Before AEADs existed, protocols bolted a MAC (message authentication code) onto a cipher. There are three ways to order the two, and the order decides what the receiver does with forged data:

- **MAC-then-encrypt**: MAC the plaintext, append the tag, encrypt both. The receiver must **decrypt and remove padding first**, before it can check anything. TLS up to version 1.2 does this for its CBC cipher suites.
- **Encrypt-and-MAC**: encrypt the plaintext and separately MAC the plaintext. The tag is computed on plaintext, so the receiver still decrypts before checking.
- **Encrypt-then-MAC**: encrypt, then MAC the ciphertext (including the IV). The receiver checks the tag on the bytes it received and **rejects forgeries before decrypting anything**.

**Animation: What the receiver does with a forged ciphertext**
1. A forged or modified ciphertext arrives. The question is how much of your code runs on it before it is rejected.
2. MAC-then-encrypt: decryption and padding removal run on the forgery first. If padding errors look or time differently from MAC errors, the receiver has become an oracle (lesson 3).
3. Encrypt-then-MAC: the tag over the received bytes is checked first, in constant time. A forgery never reaches decryption or padding code.
4. An AEAD such as AES-GCM or ChaCha20-Poly1305 does the encrypt-then-MAC ordering inside one call: decrypt either returns the plaintext or raises, with nothing in between.

TLS learned this the hard way (lessons 3 and 4). [RFC 9325](https://www.rfc-editor.org/rfc/rfc9325), the IETF's current TLS recommendations, now says a CBC cipher suite SHOULD NOT be used unless the `encrypt_then_mac` extension (RFC 7366) is negotiated, and TLS 1.3 has no CBC suites at all.

If you are stuck with CBC in your own code, use a ready-made encrypt-then-MAC format rather than assembling one. The `cryptography` library's **Fernet** format is exactly that: per its documentation, AES in CBC mode with a 128-bit key and PKCS7 padding for encryption, HMAC-SHA256 for authentication, and IVs from a CSPRNG (cryptographically secure pseudorandom number generator). For new designs, prefer an AEAD directly, and use its associated data to bind each ciphertext to its context (purpose, version, record or user id, like `cookie-v1` above), so a valid ciphertext cut from one record and pasted into another fails to decrypt.

> **warn:** Common misconception: "we check that the decrypted data is valid JSON, so tampering is detected". Parsing is not authentication. The parser runs on attacker-shaped plaintext, and its success or failure is one more signal the attacker can observe.

> **tip:** Defender view. **Prevent**: AEAD or Fernet for new code; for CBC in existing protocols, encrypt-then-MAC with separate keys. **Detect**: count authentication failures per client and per key; a stream of failures from one source is probing or a broken deployment. **Respond**: treat a confirmed integrity bypass as a key compromise for the affected data: patch, rotate keys, re-encrypt.

**Quiz:** A service encrypts records with AES-CTR and no MAC, and decrypts whatever the client sends back. What does the attacker gain by modifying a ciphertext?
A. The server processes plaintext the attacker shaped, and its reactions can be observed
B. Nothing, because without the key the result is random noise
C. The attacker immediately learns the AES key
D. Only the ability to crash the server

*Answer:* A. The server processes plaintext the attacker shaped, and its reactions can be observed. Unauthenticated decryption never refuses, so the server acts on modified plaintext. In CTR a bit flip in the ciphertext flips the same plaintext bit, and the server's reaction (accept, reject, which error) leaks information. The key itself is not revealed; that is not needed for damage.

**Quiz:** Why is encrypt-then-MAC the safe order for combining a cipher with a MAC?
A. The MAC hides the plaintext length
B. It is faster because the MAC runs on shorter data
C. It lets the receiver skip the MAC when the padding is valid
D. The receiver verifies the tag on the received bytes before any decryption or padding code runs

*Answer:* D. The receiver verifies the tag on the received bytes before any decryption or padding code runs. With encrypt-then-MAC the tag covers the ciphertext and IV, so forgeries are rejected before decryption, and padding errors can never be observed for data the sender did not create. It does not hide length, and the MAC must always be checked.

## Lesson 3: Padding oracles: when an error message decrypts your data

Here is the shop's cookie handler from lesson 1, in miniature. It decrypts a CBC cookie, removes PKCS7 padding (the scheme where the last byte says how many padding bytes were added, from the prerequisite course), then parses JSON. Two different failures, two different answers: "bad padding" and "bad json".

```
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives import padding
import json

KEY = bytes(32)  # demo only

# MISUSE: decrypt first, then report WHICH step failed.
def handle_cookie(blob: bytes):
    dec = Cipher(algorithms.AES(KEY), modes.CBC(blob[:16])).decryptor()
    padded = dec.update(blob[16:]) + dec.finalize()
    u = padding.PKCS7(128).unpadder()
    try:
        data = u.update(padded) + u.finalize()
    except ValueError:
        return 400, "bad padding"        # answer 1
    try:
        return 200, json.loads(data)
    except ValueError:
        return 400, "bad json"           # answer 2: different!
```
*The misuse: the response tells the caller whether padding removal or parsing failed. That one bit of difference is the oracle.*

In 2002 the cryptographer Serge Vaudenay published "Security Flaws Induced by CBC Padding" at the EUROCRYPT conference (the annual European cryptography conference of the IACR, the International Association for Cryptologic Research). Vaudenay showed that a **padding oracle**, anything that tells an attacker whether the padding of a ciphertext they submitted was correctly formatted, can be turned into a way to **decrypt** CBC ciphertexts without the key.

Why it matters, in outline: in CBC, each plaintext block is the decryption of its ciphertext block XORed with the previous ciphertext block, so a change to one ciphertext block changes the next plaintext block predictably (the bit flip of lesson 2), and at most 256 queries recover each byte. The server's "padding valid" or "padding invalid" answer to a modified ciphertext therefore says a little about the real plaintext, and enough answers add up to all of it. The attacker never learns the key and never needs it. The root cause is lesson 2's: padding was checked on bytes nobody had authenticated.

**Animation: Two servers, the same modified cookies**
1. The attacker sends a modified copy of a captured cookie. The leaky server's decryption produced invalid padding, and it says so.
2. Another modified copy happens to decrypt to valid padding but garbage JSON. A different answer: the attacker has learned a fact about the plaintext.
3. The fixed server checks a MAC over the whole cookie first. Both modified cookies fail that check, so both get the same answer and no decryption runs at all.

**Real case: ASP.NET, 2010.** On 17 September 2010 Microsoft published Security Advisory 2416728 after a public report of a padding oracle in ASP.NET, its web application framework, and fixed it on 28 September in bulletin [MS10-070](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-070) (CVE-2010-3332). The bulletin explains the cause as "improper error handling during encryption padding verification". The impact: an attacker could read data the server had encrypted, such as the view state (page data ASP.NET round-trips through the browser), tamper with it, and on .NET Framework 3.5 SP1 and later retrieve any file in the application, including `web.config`, which often holds secrets.

The interim workaround was to map every error to one generic page, with a random delay. The actual fix, in Microsoft's words, was "additionally signing all data that is encrypted by ASP.NET": adding a MAC.

**Real case: Lucky Thirteen, 2013.** Uniform error messages are not enough if the *timing* differs. On 4 February 2013 Nadhem AlFardan and Kenny Paterson of Royal Holloway, University of London, published [Lucky Thirteen](https://www.isg.rhul.ac.uk/tls/Lucky13.html) (CVE-2013-0169). TLS 1.1 and 1.2 CBC suites use MAC-then-encrypt, and implementations computed the MAC over slightly different lengths depending on the padding, so error alerts appeared on the network at slightly different times. With many sessions (the authors give about $2^{23}$ to recover a full block from the same local network, with HMAC-SHA1) plaintext could be recovered. The name: the TLS MAC covers 13 bytes of header (5 bytes of record header plus an 8-byte sequence number), and that 13 is part of what makes the attack work, so it is lucky for the attacker.

The authors noted that adding random delays does not work, because averaging more samples removes them. Fixes were constant-time CBC processing in the OpenSSL, NSS and GnuTLS TLS libraries and others, and in the long term, AEAD cipher suites.

**Animation: Same error message, different timing (simplified model)**
1. Simplified model of MAC-then-encrypt processing, not a measurement. Both records end in the same alert, but the work done before it differs.
2. The alert leaves one unit later when the padding was invalid. Over the network the difference is tiny and noisy, but averaging many sessions recovers it; that is what Lucky Thirteen measured.
3. The patched implementations do the same amount of MAC work whatever the padding was, so the alert leaves at the same time. AEAD suites remove the problem by design.

```
import hmac, hashlib, os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives import padding

ENC_KEY, MAC_KEY = os.urandom(32), os.urandom(32)   # two keys, two jobs

def seal(pt: bytes) -> bytes:                       # encrypt-then-MAC
    iv = os.urandom(16)
    p = padding.PKCS7(128).padder()
    e = Cipher(algorithms.AES(ENC_KEY), modes.CBC(iv)).encryptor()
    body = iv + e.update(p.update(pt) + p.finalize()) + e.finalize()
    return body + hmac.new(MAC_KEY, body, hashlib.sha256).digest()

def open_(blob: bytes):
    body, tag = blob[:-32], blob[-32:]
    good = hmac.new(MAC_KEY, body, hashlib.sha256).digest()
    if len(blob) < 64 or not hmac.compare_digest(tag, good):
        return 400, "invalid token"     # checked BEFORE any decryption
    d = Cipher(algorithms.AES(ENC_KEY), modes.CBC(body[:16])).decryptor()
    u = padding.PKCS7(128).unpadder()
    pt = u.update(d.update(body[16:]) + d.finalize()) + u.finalize()
    return 200, pt

tok = bytearray(seal(b'{"user": 42}'))
print(open_(bytes(tok)))          # (200, b'{"user": 42}')
tok[5] ^= 1
print(open_(bytes(tok)))          # (400, 'invalid token')
```
*The fix when CBC must stay: encrypt-then-MAC with two separate keys, a constant-time tag check before decryption, and one error for every failure. Real output shown.*

> **key:** A padding oracle needs two things: decryption of unauthenticated ciphertext, and any observable difference (message, status code, timing, log line, connection reset) between padding failures and other failures. Remove the first and the second cannot matter: authenticate before you decrypt.

> **tip:** Defender view. **Prevent**: AEAD, Fernet, or encrypt-then-MAC; disable TLS CBC suites unless encrypt_then_mac is negotiated (RFC 9325). **Detect**: a padding oracle attack needs many decryption failures from one client; alert on bursts of 4xx errors or TLS bad_record_mac alerts. **Respond**: patch, rotate the encryption and MAC keys, and treat data encrypted under the old key as readable by the attacker.

**Quiz:** A team fixes a padding oracle by making both failure paths return the same 400 message. Their decrypt code still unpads before checking anything. What risk remains?
A. None: identical messages remove the oracle
B. The AES key can now be brute forced
C. Timing differences between the two failure paths can still leak which one happened
D. Only a denial of service risk

*Answer:* C. Timing differences between the two failure paths can still leak which one happened. Lucky Thirteen showed that identical alerts still leaked through processing time. The robust fix is to verify a MAC over the ciphertext first, so padding is never processed for data the sender did not create.

**Quiz:** Why did Microsoft's MS10-070 fix work, where the custom-error workaround only made the attack harder?
A. It added a signature (MAC) over encrypted data, so modified ciphertexts are rejected before padding is examined
B. It switched ASP.NET from AES to Triple DES
C. It added a random delay to every error page
D. It encrypted the error messages

*Answer:* A. It added a signature (MAC) over encrypted data, so modified ciphertexts are rejected before padding is examined. Microsoft described the fix as additionally signing all data encrypted by ASP.NET. Once modified ciphertexts fail an integrity check first, there is no padding answer to observe. Uniform errors and random delays reduce the signal but do not remove it.

## Lesson 4: Bleichenbacher and ROBOT: retiring RSA key exchange

The same failure appears in public-key encryption. Recall TLS 1.2's static RSA key exchange from *TLS and PKI in practice*: the client encrypts a random premaster secret under the server's RSA key, using the PKCS #1 v1.5 padding format (PKCS: Public-Key Cryptography Standards, the series RSA Laboratories published). The server decrypts it and checks the padding.

In 1998 the cryptographer Daniel Bleichenbacher showed that if a server's response reveals whether that padding was valid, an attacker can mount an **adaptive chosen-ciphertext attack**: submit many crafted ciphertexts, each chosen using the answers to the earlier ones, and eventually decrypt a target ciphertext, such as a recorded premaster secret, without the private key. The server's own private key does the work, one yes-or-no answer at a time.

TLS did not drop RSA encryption. It added countermeasures: the server must behave identically on bad padding, generating a random premaster secret and continuing as if nothing happened. TLS 1.2's section 7.4.7.1 describing this became, in the words of the ROBOT researchers, "incredibly complex".

**Real case: ROBOT, 2017.** Hanno Böck, Juraj Somorovsky and Craig Young named their result [ROBOT](https://www.usenix.org/conference/usenixsecurity18/presentation/bock), the Return Of Bleichenbacher's Oracle Threat. Testing at internet scale, they found the 19-year-old attack still worked against subdomains of 27 of the top 100 domains in the Alexa ranking (Amazon's former list of the most visited websites), including Facebook and PayPal, and against products from vendors including F5, Citrix, Radware, Palo Alto Networks, IBM and Cisco. The oracles were new side channels: TCP resets, timeouts, duplicated alert messages. As proof, they signed a message with the private key of facebook.com's certificate. The key itself was not extracted; the server could be made to decrypt or sign with it.

**Animation: Three ways one RSA certificate key gets used**
1. A typical server certificate key. In modern TLS it only signs: the session key comes from ephemeral (EC)DHE, so there is no decryption to turn into an oracle.
2. If the server also accepts TLS_RSA suites, the same key decrypts attacker-supplied ciphertexts. Any distinguishable reaction to bad padding is a Bleichenbacher oracle, and the attacker can make the key decrypt or sign.
3. Even if this server is perfect, the same key on a weaker server (another product, an obsolete protocol) gives the attacker the oracle there. Lesson 12 returns to this cross-protocol case, DROWN.
4. The fix ROBOT's authors recommended: disable RSA encryption suites everywhere the key is used, keeping RSA for signatures only. Cloudflare told them about one percent of its connections still used those suites.

The defences, from most to least effective:

1. **Do not use RSA encryption for key exchange.** TLS 1.3 removed it, and [RFC 10015](https://www.rfc-editor.org/rfc/rfc10015) (July 2026) now says TLS 1.2 clients MUST NOT offer and servers MUST NOT select RSA key exchange suites (RFC 9325 had said SHOULD NOT). ROBOT's authors went further and recommended deprecating RSA PKCS #1 v1.5 encryption.
2. **If you must encrypt to an RSA key, use OAEP.** RFC 8017, the PKCS #1 standard, says RSAES-OAEP "is REQUIRED to be supported for new applications" and v1.5 encryption is "included only for compatibility". Even with OAEP, RFC 8017 warns that decryption must not reveal which check failed, by message or by timing.
3. **Better still, encrypt to an elliptic-curve key** with an ephemeral key exchange and authenticated encryption, as PyNaCl's `SealedBox` (PyNaCl is the Python binding to libsodium) and [HPKE](https://www.rfc-editor.org/rfc/rfc9180) (Hybrid Public Key Encryption, RFC 9180) do.

```
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from nacl.public import PrivateKey, SealedBox

rsa_key = rsa.generate_private_key(public_exponent=65537, key_size=3072)
secret = b"32-byte session key goes here..."

# MISUSE in new code: PKCS #1 v1.5 encryption padding
legacy = rsa_key.public_key().encrypt(secret, padding.PKCS1v15())

# If RSA encryption is unavoidable: OAEP (RFC 8017 requires it for new apps)
oaep = padding.OAEP(mgf=padding.MGF1(hashes.SHA256()),
                    algorithm=hashes.SHA256(), label=None)
ct = rsa_key.public_key().encrypt(secret, oaep)
print(rsa_key.decrypt(ct, oaep) == secret)          # True

# Better: no RSA encryption at all. PyNaCl's SealedBox encrypts to an
# X25519 public key with an ephemeral key pair and XSalsa20-Poly1305.
recipient = PrivateKey.generate()
sealed = SealedBox(recipient.public_key).encrypt(secret)
print(len(sealed) - len(secret))                    # 48 bytes overhead
print(SealedBox(recipient).decrypt(sealed) == secret)   # True
```
*Real output. The v1.5 call still works (that is the danger); it simply has no place in new code.*

```
import ssl

ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.minimum_version = ssl.TLSVersion.TLSv1_2
# TLS 1.2 suites: ephemeral ECDHE key exchange + AEAD only.
# (TLS 1.3 suites are configured separately and are all AEAD.)
ctx.set_ciphers("ECDHE+AESGCM:ECDHE+CHACHA20")

names = [c["name"] for c in ctx.get_ciphers()]
print(len(names))                                            # 9
print(any(c["kea"] == "kx-rsa" for c in ctx.get_ciphers()))  # False: no static RSA
print(all(c["aead"] for c in ctx.get_ciphers()))             # True: no CBC
print(names[3])                    # ECDHE-ECDSA-AES256-GCM-SHA384
```
*A Python TLS server context limited to ECDHE and AEAD suites for TLS 1.2. In one run with Python 3.15 and OpenSSL, the default server context already excluded static RSA but still offered six CBC suites; this list removes those too.*

> **warn:** "We patched the oracle" is weaker than "we removed RSA key exchange". ROBOT found new oracles in implementations that already had Bleichenbacher countermeasures, because a single timing or TCP behaviour difference is enough.

> **tip:** Defender view. **Prevent**: no `TLS_RSA_*` suites on any endpoint holding the key, OAEP or no RSA encryption in applications, and plan the move off RSA entirely (NIST IR 8547 deprecates it after 2030, lesson 13). **Detect**: TLS scanners such as testssl.sh report the suites each endpoint accepts; servers can log negotiated suites. **Respond**: ROBOT did not leak the key, so revocation was not needed, but traffic recorded while static RSA was accepted should be treated as decryptable.

**Quiz:** ROBOT's authors could make facebook.com's key sign a message. Why did they say the certificate did not need to be revoked?
A. Because Facebook's certificate had already expired
B. Because the attack used the server as an oracle to perform operations, without extracting the private key
C. Because signatures made with a Bleichenbacher oracle are invalid
D. Because RSA keys cannot be revoked

*Answer:* B. Because the attack used the server as an oracle to perform operations, without extracting the private key. A Bleichenbacher oracle makes the server's key decrypt or sign attacker-chosen values one step at a time, but the key never leaves the server. Fixing the server (or removing RSA key exchange) closes the oracle; the key stays secret.

**Quiz:** A legacy appliance only supports TLS_RSA_WITH_AES_128_CBC_SHA and the vendor will not patch it. Which action addresses the risk best?
A. Add a random delay to its TLS error handling
B. Switch the appliance to a 4096-bit RSA key
C. Enable more cipher suites so clients avoid RSA
D. Move the service behind a TLS terminator that offers only ECDHE with AEAD suites, using a key the appliance never holds

*Answer:* D. Move the service behind a TLS terminator that offers only ECDHE with AEAD suites, using a key the appliance never holds. Random delays average out, and a longer key does not change the padding oracle. Terminating TLS in front of the appliance with modern suites, and a key the appliance does not share, removes the vulnerable code path. ROBOT noted some appliances could not be used securely at all.

## Lesson 5: Nonce budgets for AEAD: counters, random nonces, XChaCha, GCM-SIV

Four web servers share one AES-GCM key and each picks a random 12-byte nonce per message. Is that safe? The prerequisite course showed what happens if a GCM nonce ever repeats under one key: the two messages lose confidentiality, and SP 800-38D warns the attacker can likely recover the internal authentication key and forge tags. So the real question is not "should nonces be unique" but **how do I guarantee it**, across restarts, servers and years.

NIST SP 800-38D (Special Publication 800-38D, the GCM standard) gives two ways to build a 96-bit nonce, which it calls an IV:

- **Deterministic construction**: a *fixed field* that names the device or context, plus an *invocation field*, a counter that goes up by one per message.
- **RBG-based construction**: at least 96 bits from a random bit generator (RBG).

And a hard cap. Unless you use only 96-bit nonces from the deterministic construction, "the total number of invocations of the authenticated encryption function shall not exceed $2^{32}$" for a given key, counting every server that shares the key. With the deterministic construction, the cap is the size of the counter: an $s$-bit invocation field allows $2^s$ messages.

Why $2^{32}$ for random nonces? The birthday bound from the prerequisite course: among $q$ random 96-bit values, the chance that any two collide is about

$$
p \approx \frac{q(q-1)}{2} \cdot \frac{1}{2^{96}} \approx \frac{q^2}{2^{97}}, \qquad q = 2^{32} \;\Rightarrow\; p \approx 2^{-33}
$$
*At four billion messages under one key the collision chance is about one in 8.6 billion. Each further doubling of q multiplies it by four.*

**Animation: Chance of any nonce collision, random nonces (log scale)**
1. With 96-bit random nonces the log-probability rises by 2 for every doubling of messages. At the SP 800-38D cap of 2^32 messages it is about 2^-33.
2. Past the cap the risk grows fast: around 2^48 messages a collision is likely (the simple estimate reaches 0 on this scale, probability 1, at about 2^48.5, where the real chance is about 0.63).
3. XChaCha20-Poly1305 uses 192-bit nonces. At 2^64 messages its collision probability is still about 2^-65, so random nonces are safe for any realistic volume.

Four designs that meet the rule in practice:

1. **A counter per key, in durable state.** The fixed field names the sender, the counter never goes backwards. The danger is state: a restart, a restored backup or a cloned virtual machine that resets the counter repeats nonces.
2. **Random 96-bit nonces with a message cap**, counted across every server sharing the key, and key rotation before the cap.
3. **XChaCha20-Poly1305**, a ChaCha20-Poly1305 variant with a 192-bit nonce. The libsodium documentation says its "large nonce size (192-bit) allows random nonces to be safely used" and recommends it when interoperability is not a concern. PyNaCl's `Aead` class uses it.

4. **AES-GCM-SIV** (RFC 8452, by Shay Gueron, Adam Langley and Yehuda Lindell). SIV stands for synthetic initialization vector: the effective IV is computed from the key, nonce and message. It is **nonce misuse resistant**: if a nonce repeats, "the only security loss is that identical plaintexts will produce identical ciphertexts". The cost is two passes over the data; the RFC measured encryption at about two-thirds the speed of AES-GCM and decryption within 5%. The RFC still recommends random nonces; misuse resistance is a safety net, not a licence to reuse.

```
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, AESGCMSIV
from nacl.secret import Aead
import nacl.utils

# MISUSE: a constant nonce. Every message after the first reuses it.
gcm = AESGCM(AESGCM.generate_key(bit_length=256))
FIXED = bytes(12)
c1 = gcm.encrypt(FIXED, b"transfer 100", None)
c2 = gcm.encrypt(FIXED, b"transfer 900", None)   # same key, same nonce

# CORRECT 1: XChaCha20-Poly1305 (PyNaCl). 24-byte random nonces are
# long enough that a collision is not a practical worry.
box = Aead(nacl.utils.random(Aead.KEY_SIZE))
msg = box.encrypt(b"transfer 100", b"acct=7")       # random nonce inside
print(Aead.NONCE_SIZE, box.decrypt(msg, b"acct=7"))   # 24 b'transfer 100'

# CORRECT 2: AES-GCM-SIV (RFC 8452) when uniqueness cannot be promised.
siv = AESGCMSIV(AESGCMSIV.generate_key(bit_length=256))
n = os.urandom(12)
a = siv.encrypt(n, b"transfer 100", None)
b = siv.encrypt(n, b"transfer 100", None)   # nonce repeated by mistake
c = siv.encrypt(n, b"transfer 900", None)
print(a == b, a == c)   # True False: a repeat only reveals "same message"
```
*Real output. The fixed-nonce lines are the misuse; the two correct designs follow. With AES-GCM-SIV a repeated nonce only reveals that two plaintexts were equal.*

```
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

class GcmSender:
    """96-bit nonce = 4-byte sender id (fixed field) + 8-byte counter
    (invocation field), the deterministic construction of SP 800-38D."""
    LIMIT = 2**32            # policy: rotate far below the 2**64 field limit

    def __init__(self, key: bytes, sender_id: int, start: int):
        self.aead = AESGCM(key)
        self.fixed = sender_id.to_bytes(4, "big")
        self.counter = start   # loaded from durable storage, never reset

    def seal(self, pt: bytes, aad: bytes) -> bytes:
        if self.counter >= self.LIMIT:
            raise RuntimeError("nonce budget spent: rotate the key")
        nonce = self.fixed + self.counter.to_bytes(8, "big")
        self.counter += 1      # real code: persist BEFORE using the nonce
        return nonce + self.aead.encrypt(nonce, pt, aad)

s = GcmSender(AESGCM.generate_key(bit_length=256), sender_id=7, start=0)
m1, m2 = s.seal(b"a", b""), s.seal(b"b", b"")
print(m1[:12].hex())   # 000000070000000000000000
print(m2[:12].hex())   # 000000070000000000000001
```
*The deterministic construction as a small class. The counter must be loaded from, and saved to, storage that survives restarts; the next figure shows why.*

**Animation: Why an in-memory counter is not enough**
1. Axis: nonce counter values. Run 1 encrypts with counters 0 to 1199, then crashes. The counter lived only in memory.
2. Run 2 starts again at 0 and reuses counters 0 to 699 under the same key: 700 repeated nonces.
3. Fix: before encrypting, a process reserves a block of 1000 counters in durable storage. Run 1 reserves 0 to 999 and crashes after 642 messages.
4. Run 2 reserves the next block, 1000 to 1999. Counters 642 to 999 are wasted, which is harmless; no counter is ever used twice.

**Real case: KRACK, 2017.** Nonce reuse does not need a careless programmer; a protocol can cause it. In October 2017 Mathy Vanhoef of KU Leuven published the Key Reinstallation Attacks (KRACK) on WPA2 (Wi-Fi Protected Access 2, the security protocol of almost every Wi-Fi network then). The [CERT/CC advisory](https://www.kb.cert.org/vuls/id/228519) (the CERT Coordination Center at Carnegie Mellon University) describes it: handshake messages could be manipulated or replayed so that a device reinstalled a key it was already using, which reset its packet number, the nonce, and its replay counter. Depending on the cipher, that allowed decryption, injection and replay of frames. Ten CVEs were assigned, because the flaw was in the standard, so any correct implementation was likely affected. The principle behind the patches, in the words of the researchers' KRACK website: a key "should only be installed and used once", so its nonce can never go backwards.

> **warn:** "Each server picks random nonces, so we are fine" is only true while the total across all servers stays under the cap. Ten servers each sending a billion messages a year under one key pass 2^32 in under six months. Count per key, not per server.

> **tip:** Defender view. **Prevent**: prefer XChaCha20-Poly1305 or AES-GCM-SIV where you control both ends; otherwise counters in durable state or random nonces with a key-wide message budget and automatic rotation. **Detect**: export a per-key encryption counter as a metric and alert well before the budget; for stored data, scan for duplicate (key id, nonce) pairs. **Respond**: if a nonce repeated under AES-GCM, treat that key's messages as readable and forgeable, rotate it and re-encrypt.

**Quiz:** A queue consumer encrypts messages with AES-GCM using `counter += 1` held in memory, starting at 0 each time the container starts. Containers are restarted on every deploy. What is wrong?
A. Each restart reuses nonces 0, 1, 2 and so on under the same key
B. Nothing: counters guarantee uniqueness
C. Counters are predictable, and GCM nonces must be secret
D. AES-GCM cannot use counter nonces

*Answer:* A. Each restart reuses nonces 0, 1, 2 and so on under the same key. GCM nonces only need to be unique, not secret or unpredictable, so a counter is fine in principle. The bug is that the counter resets while the key does not. Persist the counter (or reserve blocks of it), give each container a distinct fixed field, or use random nonces with a budget or a misuse-resistant AEAD.

**Quiz:** Your team cannot guarantee nonce uniqueness because several independent writers share one key and keep no shared state. Which choice fits best?
A. AES-GCM with a fixed nonce, since it is fast
B. AES-CTR with an HMAC
C. AES-GCM-SIV or XChaCha20-Poly1305 with random nonces
D. AES-ECB, which needs no nonce

*Answer:* C. AES-GCM-SIV or XChaCha20-Poly1305 with random nonces. RFC 8452 suggests AES-GCM-SIV wherever nonce uniqueness cannot be guaranteed, including multiple encryptors sharing a key, and XChaCha20's 192-bit random nonces make collisions negligible. ECB leaks patterns, and a fixed GCM nonce is the exact failure to avoid.

## Lesson 6: Fixed IVs in homemade protocols: Zerologon

Some designs do not reuse an IV by accident; they fix it in the specification. "IV = sixteen zero bytes" looks harmless when the protocol also mixes fresh random challenges into the key. Zerologon shows how that assumption fails.

The setting: in a Windows network run by **Active Directory** (Microsoft's directory service), every member computer has a machine account with a password, shared with the **domain controller** (DC), the server that runs the directory. The **Netlogon Remote Protocol** lets a computer prove to the DC that it knows that password. Netlogon has its own cryptographic handshake rather than Windows' usual login protocols, Kerberos and NTLM (NT LAN Manager). Client and server exchange random 8-byte challenges, both derive a session key from the challenges and the shared secret, and the client proves knowledge of the session key by sending a **credential**: its challenge encrypted under the session key.

The encryption mode was **AES-CFB8**: cipher feedback mode with 8-bit segments, which encrypts one byte at a time by running AES over the IV and the previous ciphertext bytes. Like CBC, its security properties hold only if the IV is random (unpredictable) for each message encrypted under a key. Netlogon's `ComputeNetlogonCredential` function fixed the IV at sixteen zero bytes.

In 2020 Tom Tervoort of the security firm Secura examined the protocol and published the consequences in a whitepaper (CVE-2020-1472). With the IV fixed, CFB8 has a property that a random IV would hide: for about 1 in 256 session keys, a particular input encrypts to a predictable output. The client chooses its own challenge, and the DC did not limit failed authentication attempts. Together, those meant an attacker with only network access to a DC, and no credentials, could keep retrying until the check passed and authenticate as any computer in the domain, including the DC itself, which led to full domain takeover.

Microsoft rated it 10.0 on CVSS (the Common Vulnerability Scoring System), the maximum score. Nothing in AES was broken; the mode's one requirement, a unique random IV, was written out of the specification.

**Animation: Four design choices that added up to Zerologon**
1. The root cause: a mode that needs a unique random IV was specified with a constant one. On its own this creates a 1 in 256 weakness for chosen inputs.
2. The client controls the plaintext of its own credential, so it can choose exactly the input for which the fixed IV misbehaves.
3. No lockout or rate limit meant a 1 in 256 chance per attempt was enough: Secura's paper puts the average at 256 tries.
4. Netlogon's transport protection (RPC signing and sealing: a MAC and encryption on each later call) was negotiable, so the attacker could proceed without it. Each fix below removes one of these boxes.

Microsoft's fix, described in its [guidance for CVE-2020-1472](https://support.microsoft.com/en-us/topic/how-to-manage-the-changes-in-netlogon-secure-channel-connections-associated-with-cve-2020-1472-f7e8cc17-0309-1d6a-304e-5ba73cd1a11e), came in two phases. The update of 11 August 2020 made DCs require **secure RPC** (RPC: Remote Procedure Call; here, Netlogon signing and sealing) for Windows devices and added events to find non-compliant devices; the enforcement phase from 9 February 2021 required it for all devices unless an administrator explicitly allowed an exception. The security option that had been negotiable became mandatory, which also closes the downgrade route (lesson 12).

On 18 September 2020 CISA (the US Cybersecurity and Infrastructure Security Agency) issued [Emergency Directive 20-04](https://www.cisa.gov/news-events/directives/ed-20-04-mitigate-netlogon-elevation-privilege-vulnerability-august-2020-patch-tuesday), ordering federal agencies to patch every domain controller by 11:59 PM EDT on Monday 21 September, citing exploit code available in the wild.

**Animation: Zerologon from patch to enforcement**
1. 11 August 2020: the Patch Tuesday update fixes Netlogon and enforces secure RPC for Windows devices.
2. September 2020: Secura publishes the whitepaper. CISA's emergency directive, citing exploit code in the wild, gives agencies until 21 September.
3. Between the phases, defenders watch event 5829 on patched DCs: each one is a vulnerable connection still being allowed, a device to fix before enforcement.
4. 9 February 2021: enforcement phase. Vulnerable connections are denied (events 5827 and 5828) unless explicitly allowed by group policy.

```
import hmac, hashlib, os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

# MISUSE (the shape of the Netlogon design): the credential is the
# client's own challenge encrypted under AES-CFB8 with a FIXED zero IV.
def credential_bad(session_key: bytes, challenge: bytes) -> bytes:
    enc = Cipher(algorithms.AES(session_key), modes.CFB8(bytes(16))).encryptor()
    return enc.update(challenge) + enc.finalize()

# CORRECT: a MAC over BOTH fresh challenges, a direction label,
# a constant-time check, and a limit on failed attempts.
MAX_FAILS = 5
fails = {}

def credential(key: bytes, client_ch: bytes, server_ch: bytes) -> bytes:
    msg = b"client-proof|" + client_ch + server_ch
    return hmac.new(key, msg, hashlib.sha256).digest()

def server_check(account, key, client_ch, server_ch, proof) -> bool:
    if fails.get(account, 0) >= MAX_FAILS:
        return False                         # locked: alert a human
    ok = hmac.compare_digest(credential(key, client_ch, server_ch), proof)
    fails[account] = 0 if ok else fails.get(account, 0) + 1
    return ok

key = os.urandom(32)
c_ch, s_ch = os.urandom(8), os.urandom(8)   # server's challenge is fresh
print(server_check("PC-17$", key, c_ch, s_ch, credential(key, c_ch, s_ch)))  # True
print(server_check("PC-17$", key, c_ch, s_ch, os.urandom(32)))  # False
```
*The misuse is the shape of the Netlogon credential. The correct version proves knowledge of the key with a MAC over both parties' fresh challenges, compares in constant time, and locks out after repeated failures. Real output.*

> **key:** An IV or nonce is an input with a contract (unique, sometimes unpredictable), not a constant. When a design fixes it, ask what the mode's security proof assumes, who controls the plaintext, and how many attempts an attacker gets. Better: use a standard authenticated protocol instead of designing one.

> **tip:** Defender view. **Prevent**: patch every DC, including read-only and backup ones, and run in enforcement mode. **Detect**: Windows System log events 5827 and 5828 (connections denied), 5829 (vulnerable connection allowed), and 5830 and 5831 (allowed by the exception policy); also alert on unexpected password changes of DC machine accounts. **Respond**: if exploitation is suspected, treat the whole domain as compromised and run your Active Directory recovery plan.

**Quiz:** Netlogon also mixed fresh random challenges into the session key. Why did that not save the fixed-IV design?
A. Because the challenges were only 4 bytes long
B. Because the weakness held for about 1 in 256 keys, the client chose its own input, and unlimited retries let an attacker keep trying fresh keys
C. Because AES-CFB8 is broken regardless of IV
D. Because the session key was sent in plaintext

*Answer:* B. Because the weakness held for about 1 in 256 keys, the client chose its own input, and unlimited retries let an attacker keep trying fresh keys. Fresh challenges give a fresh session key per attempt, but with a constant IV and an attacker-chosen plaintext, about one key in 256 produces the predictable output. Without a limit on attempts, a few hundred tries suffice. AES-CFB8 with unique random IVs is not known to be broken.

**Quiz:** Which change in Microsoft's fix also removed a downgrade route?
A. Requiring secure RPC (signing and sealing) instead of letting clients negotiate it
B. Switching from AES to Triple DES
C. Lengthening the machine account password
D. Moving Netlogon to a new port

*Answer:* A. Requiring secure RPC (signing and sealing) instead of letting clients negotiate it. Optional protection lets an attacker simply not ask for it. Making signing and sealing mandatory removed that choice; the enforcement phase in February 2021 extended it to all devices.

## Lesson 7: Signature nonces: reuse, weak randomness and deterministic signing

Recall ECDSA from the prerequisite course: every signature needs a fresh secret number $k$, the per-message secret, and the PlayStation 3 showed that signing two messages with the same $k$ gives away the private key. This lesson goes further. Reuse is only the most extreme case. The $k$ value must also be **unpredictable** and **completely secret**: if an attacker can guess it, or learns even a few bits of it for each of many signatures, the private key can be computed.

The researchers behind Minerva (lesson 8) list four ways $k$ goes wrong: reuse, bias in its randomness (some values more likely than others), leaks of its bit-length, and other partial leaks. Each one can lead to private key recovery, using what cryptographers call **lattice techniques**: mathematical methods that combine many signatures, each leaking a little about its own $k$, into the full key.

**Real case: Android SecureRandom and Bitcoin wallets, 2013.** On 11 August 2013 the Bitcoin project's website [warned](https://bitcoin.org/en/alert/2013-08-11-android) that a component of Android "responsible for generating secure random numbers contains critical weaknesses" that made every Bitcoin wallet generated on Android vulnerable to theft, naming apps such as Bitcoin Wallet, blockchain.info, BitcoinSpinner and Mycelium. Ars Technica reported that about USD 5,720 in bitcoins had been taken, and that Symantec researchers said the affected apps may have signed multiple transactions with an identical number the apps presumed was random. Bitcoin transactions are public, so attackers could scan the blockchain for repeated values.

Three days later Alex Klyubin of the Android security team [confirmed the cause](https://android-developers.googleblog.com/2013/08/some-securerandom-thoughts.html): apps using the JCA (Java Cryptography Architecture) for key generation, signing or random numbers "may not receive cryptographically strong values" because the underlying generator was improperly initialized. Google sent patches to Android device makers, published a workaround for apps, and said apps should consider regenerating keys. Wallet apps rotated keys: generate a new address with the repaired generator and move the funds to it.

**Animation: Where the signature secret k comes from**
1. Classic ECDSA: k is drawn fresh for each signature from a random generator. The signature lands somewhere public, such as a blockchain or a firmware archive.
2. If the generator is badly seeded, k values repeat or become predictable. Anyone reading the public signatures can spot the repeat and compute d. Nothing on the signer's side looks wrong.
3. RFC 6979: k is derived from the private key and the message hash with HMAC. No random generator is involved, so a broken random generator cannot break it; different messages still get different k.
4. Ed25519 builds the same idea into the algorithm. Either way the caller never supplies k, which is the property to look for in a signing API.

The fixes, in order of preference:

1. **Use a signing API that never asks you for $k$.** Every mainstream library works this way; trouble starts with home-made ECDSA code (PuTTY's own deterministic $k$ for P-521 keys was biased, CVE-2024-31497 in 2024, and about 60 signatures gave away the key) and with libraries whose random source is broken underneath, as on Android.
2. **Deterministic ECDSA**, RFC 6979 by Thomas Pornin (2013): $k$ is derived from the private key and the message hash with HMAC, and the signatures verify with unmodified verifiers. FIPS 186-5 includes it, and RFC 9325 recommends it for TLS.
3. **Ed25519** (EdDSA, RFC 8032) is deterministic by design.

Determinism is not a cure for everything. The Minerva authors point out that it fixes reuse and bias but not side-channel leaks of $k$ (lesson 8), and RFC 9325 notes deterministic signatures can be more exposed to some side-channel and fault attacks precisely because the same input always repeats the same computation, which is why some libraries now mix fresh randomness into the derived $k$ (hedged signing).

```
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives.asymmetric.utils import decode_dss_signature
from nacl.signing import SigningKey

key = ec.generate_private_key(ec.SECP256R1())
det = ec.ECDSA(hashes.SHA256(), deterministic_signing=True)   # RFC 6979

s1 = key.sign(b"release 1.0", det)
s2 = key.sign(b"release 1.0", det)
s3 = key.sign(b"release 1.1", det)
r = lambda s: decode_dss_signature(s)[0]
print(s1 == s2, r(s1) == r(s3))   # True False: k depends on the message

key.public_key().verify(s3, b"release 1.1", det)   # raises if invalid

# Ed25519 (PyNaCl): deterministic by design, no k for the caller to supply
sk = SigningKey.generate()
signed = sk.sign(b"release 1.1")
print(len(signed.signature))                         # 64
sk.verify_key.verify(signed)                         # raises if invalid

# Defender check: one r under one key, for two DIFFERENT messages,
# means k repeated. (Same message twice is fine with RFC 6979.)
def k_reuse(log):                      # log: [(message, signature)]
    first = {}
    for msg, sig in log:
        if first.setdefault(r(sig), msg) != msg:
            return True
    return False
print(k_reuse([(b"release 1.0", s1), (b"release 1.0", s2),
               (b"release 1.1", s3)]))               # False
```
*Real output. Deterministic ECDSA from the cryptography library (deterministic_signing needs version 43 or later and a recent OpenSSL) and Ed25519 from PyNaCl, plus a defender's check for repeated r values in a signature log.*

> **warn:** Two identical signatures of the same message are harmless with RFC 6979. The alarm is the same r value on two different messages under one key: that means k repeated, and the private key must be considered public.

> **tip:** Defender view. **Prevent**: library signing APIs only, Ed25519 or deterministic ECDSA, keys in an HSM (hardware security module) or a KMS (key management service) where possible. **Detect**: for keys whose signatures you can collect (code signing, tokens, blockchain addresses), check for repeated r values across different messages. **Respond**: a repeated k means the key is gone: revoke, rotate, re-sign artifacts, and for wallets move funds to keys generated with a repaired generator.

**Quiz:** A firmware team signs releases with ECDSA through a library and wants to rule out k reuse completely. Which change does that?
A. Use a longer curve such as P-521
B. Sign each release twice and compare
C. Seed the random generator with the release number
D. Switch to deterministic ECDSA (RFC 6979) or Ed25519

*Answer:* D. Switch to deterministic ECDSA (RFC 6979) or Ed25519. Deterministic signing derives k from the key and the message, so no random generator can repeat it. A longer curve does not help if k repeats, and seeding with the release number makes k predictable.

**Quiz:** In the 2013 Android case, what did wallet users have to do after updating their apps?
A. Nothing, the update fixed old signatures
B. Change their wallet password
C. Move funds to new keys generated with the repaired random generator
D. Re-sign their old transactions

*Answer:* C. Move funds to new keys generated with the repaired random generator. Keys or signatures made with the broken generator stayed weak after the patch. Bitcoin.org told users to rotate: generate a new address with a repaired generator and send the funds there. Passwords and re-signing do not fix exposed keys.

## Lesson 8: Secret-dependent timing: comparisons, Minerva and TPM-Fail

A webhook server checks a 32-byte HMAC tag with `==`. A wrong tag whose first byte is right takes a few nanoseconds longer to reject than one whose first byte is wrong. That difference is an oracle: it answers "how much of my guess is correct?". The prerequisite course introduced the fix, `hmac.compare_digest`. This lesson generalises it.

Code is **constant time** when, in the words of the libsodium documentation, "the time needed to perform the comparison is the same for all data of the same size". More generally: running time, memory access pattern and branches must not depend on secret values. Four common leaks:

- **Early exit**: loops that stop at the first difference (`==`, `memcmp`, `strcmp`).
- **Branches on secret data**: `if secret_bit: do_extra_work()`.
- **Secret-dependent memory lookups**: table indexes derived from key bytes, which leave traces in CPU caches.
- **Variable-length arithmetic**: work that depends on the size of a secret number, such as its bit-length.

**Animation: Early exit versus constant time**
1. Secret tag de ad be ef. Guess 00 00 00 00: eq_early stops after looking at one byte.
2. Guess de ad 00 00: two bytes match, so eq_early runs two more steps before returning. Longer runtime means a longer correct prefix.
3. eq_const on the first guess: it visits all four bytes and only ORs the differences together. No branch depends on the data.
4. eq_const on the second guess: also four steps. The answer is the same False, after the same work, so time says nothing about the prefix.

```
import hmac, hashlib, secrets
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.hmac import HMAC
from cryptography.exceptions import InvalidSignature

KEY = secrets.token_bytes(32)

def expected_tag(body: bytes) -> bytes:
    return hmac.new(KEY, body, hashlib.sha256).digest()

# MISUSE: == may stop at the first differing byte, so the time it
# takes depends on how much of a guessed tag is right.
def check_bad(body, tag):
    return expected_tag(body) == tag

# CORRECT (standard library): no content-based short circuit
def check_good(body, tag):
    return hmac.compare_digest(expected_tag(body), tag)

# CORRECT (cryptography): verify() compares in constant time and raises
def check_lib(body, tag):
    h = HMAC(KEY, hashes.SHA256())
    h.update(body)
    try:
        h.verify(tag)
        return True
    except InvalidSignature:
        return False

body = b'{"event": "paid", "id": 991}'
t = expected_tag(body)
print(check_good(body, t), check_lib(body, t))          # True True
print(check_good(body, bytes(32)), check_lib(body, bytes(32)))  # False False
```
*Real output. hmac.compare_digest is documented to avoid content-based short circuiting; the cryptography library's HMAC.verify compares in constant time and raises on failure.*

```
#include <stdio.h>
#include <string.h>

/* MISUSE for secrets: memcmp may return at the first difference. */
int tag_ok_bad(const unsigned char *a, const unsigned char *b, size_t n) {
    return memcmp(a, b, n) == 0;
}

/* CORRECT: always touches every byte; no branch on secret data. */
int tag_ok(const unsigned char *a, const unsigned char *b, size_t n) {
    unsigned char diff = 0;
    for (size_t i = 0; i < n; i++)
        diff |= a[i] ^ b[i];        /* stays 0 only if all bytes match */
    return diff == 0;
}

int main(void) {
    unsigned char t[4] = {0xde, 0xad, 0xbe, 0xef};
    unsigned char g[4] = {0xde, 0xad, 0x00, 0xef};
    printf("%d %d\n", tag_ok(t, t, 4), tag_ok(t, g, 4));   /* 1 0 */
    return 0;
}
```
*The same idea in C. Compiled and run with cc -O2. Hand-written loops are easy to get subtly wrong, so production code should call a vetted function such as libsodium's sodium_memcmp, documented for exactly this job.*

**Real case: Minerva, 2019.** Jan Jancar, Vladimir Sedlacek, Petr Svenda and Marek Sys found ECDSA implementations whose signing time depended on the **bit-length** of $k$: the scalar multiplication loop did less work when $k$ happened to have leading zero bits. Affected were an Athena IDProtect smart card on an Atmel AT90SC chip, certified to FIPS 140-2 (the US government standard for validating cryptographic modules), and the libraries libgcrypt, wolfSSL, MatrixSSL, SunEC/OpenJDK/Oracle JDK and Crypto++. Their [paper](https://eprint.iacr.org/2020/728) reports private key recovery from 500 signatures with simulated leakage, 1,200 with real library data and 2,100 from the smart card. Fixes went out as, for example, libgcrypt 1.8.5 (CVE-2019-13627); the card is CVE-2019-15809.

A leaked bit-length sounds tiny. It is enough because the lattice techniques of lesson 7 combine many small leaks.

**Animation: How a scalar's length leaks through time (simplified)**
1. Simplified model of a 256-bit scalar multiplication that starts at the highest set bit of k. A k with its top bit set takes all 256 steps.
2. A k whose top 8 bits are zero (about 1 in 256 of them) finishes 8 steps early. So signing time reveals which signatures used a short k: a tiny leak each time, which lattice techniques can combine across many signatures.
3. The fix: always run the full fixed number of steps with formulas that cost the same for every bit, so every k takes the same time. Minerva notes this is harder than it looks.

**Real case: TPM-Fail, 2019.** A **TPM** (Trusted Platform Module) is a chip, or firmware inside the processor (an **fTPM**), meant to keep keys safe even from a compromised operating system. Daniel Moghimi, Berk Sunar, Thomas Eisenbarth and Nadia Heninger [timed TPM 2.0 devices](https://www.usenix.org/conference/usenixsecurity20/presentation/moghimi-tpm) and found secret-dependent execution time during elliptic-curve signing in Intel's firmware TPM and a hardware TPM from STMicroelectronics certified under Common Criteria, the international evaluation scheme, at Evaluation Assurance Level 4+. They recovered 256-bit ECDSA keys after about 1,300 observations on the Intel fTPM and fewer than 40,000 on the ST chip, and a VPN server's authentication key remotely by timing 45,000 handshakes with a strongSwan IPsec VPN (strongSwan is open-source software for IPsec, Internet Protocol Security, virtual private networks). The CVEs were CVE-2019-11090 (Intel) and CVE-2019-16863 (STMicroelectronics), fixed by firmware updates. Their conclusion: certified devices still need independent testing.

> **key:** Any secret that influences control flow, memory addresses or loop lengths can leak through time, over a network or from another process. Use library functions built to be constant time, keep crypto libraries and firmware patched, and never write your own comparison or scalar multiplication.

> **tip:** Defender view. **Prevent**: hmac.compare_digest or library verify() for every secret comparison; vetted crypto libraries rather than custom arithmetic. **Detect**: timing attacks need many requests or signatures; rate-limit signing and verification endpoints and alert on high volumes from one client. **Respond**: apply library and TPM firmware updates, then rotate keys that were used on the vulnerable implementation, because past signatures may already have leaked them.

**Quiz:** A team replaces `==` with this check: `return sum(x != y for x, y in zip(a, b)) == 0`. It visits every byte. Is it a good fix for comparing HMAC tags?
A. Yes, it is exactly as good as hmac.compare_digest
B. No: summing is slower than ==
C. No: zip silently stops at the shorter input, and hand-written loops are not guaranteed constant time; use hmac.compare_digest
D. Yes, as long as tags are hex strings

*Answer:* C. No: zip silently stops at the shorter input, and hand-written loops are not guaranteed constant time; use hmac.compare_digest. zip stops at the shorter argument, so a short or empty tag can compare equal to a prefix (an empty tag passes). Interpreter and compiler details can also reintroduce timing differences. The standard library function is designed for this job.

**Quiz:** Why did a leak of only the bit-length of k, a few bits per signature, lead to full key recovery in Minerva?
A. Because lattice techniques combine small leaks from hundreds or thousands of signatures into the full key
B. Because the bit-length reveals the private key directly
C. Because the smart card also reused k
D. Because the leak let the attacker read memory

*Answer:* A. Because lattice techniques combine small leaks from hundreds or thousands of signatures into the full key. Each signature known to have a short k carries a little information about the private key; lattice methods combine many such signatures to solve for it. The paper reports 500 to 2,100 signatures, depending on the noise.

## Lesson 9: Randomness in practice: weak, shared and first-boot keys

Two home routers of the same model leave the factory with the same firmware. On first power-up each generates its TLS and SSH keys. Neither has a keyboard, a mouse or a disk with varied timing, so the kernel's entropy pool holds almost nothing unpredictable yet. Run the same deterministic code on the same near-empty pool and you can get the same key, or keys that share secret parts.

The prerequisite course covered the basics: a CSPRNG is only as good as its seed, Python's `random` module is not for secrets, and Debian's 2006 to 2008 OpenSSL bug cut the possible keys to about 32,767. This lesson is about the ways good code still ends up with bad randomness in real deployments: too early, too shared, or from the wrong layer.

**Real case: Mining Your Ps and Qs, 2012.** Nadia Heninger, Zakir Durumeric, Eric Wustrow and J. Alex Halderman (UC San Diego and University of Michigan) scanned the whole IPv4 internet for TLS and SSH keys and published the results at [USENIX Security 2012](https://www.usenix.org/conference/usenixsecurity12/technical-sessions/presentation/heninger), where it won best paper. From 5.8 million unique TLS certificates and 6.2 million SSH host keys they found:

- 0.75% of TLS certificates shared keys because of insufficient entropy at key generation;
- RSA private keys computable for 0.50% of TLS hosts and 0.03% of SSH hosts, because different RSA moduli shared a prime factor, which the greatest common divisor reveals;
- DSA (Digital Signature Algorithm) private keys for 1.03% of SSH hosts, from weak signature randomness (the k of lesson 7).

Nearly all were headless or embedded devices (routers, firewalls, server management cards) that generate keys automatically on first boot. They traced vulnerable devices to 54 manufacturers, notified them, and found a boot-time entropy hole in the Linux random number generator.

**Animation: Where a device's randomness comes from at first boot**
1. On a desktop, keystrokes, mouse movement and disk timing keep feeding the kernel pool, and the OS interface serves well-mixed output.
2. A headless device on first boot has few events and maybe no hardware RNG. If key generation runs before the pool is initialised, identical devices can produce identical or related keys.
3. On Linux, the getrandom system call (which os.urandom uses when available) blocks until the pool is initialised with 128 bits of entropy, per Python's documentation. Generating keys through it closes the first-boot hole.
4. The other trap: a library keeps its own PRNG on top and seeds it badly or once. Debian's OpenSSL and Android's 2013 JCA bug both failed at this layer, above a working kernel.

Practical rules that follow:

1. **Ask the operating system, every time.** `secrets` and `os.urandom` in Python, `getrandom` on Linux, `BCryptGenRandom` on Windows. Avoid libraries that run their own generator unless you know how it is seeded.
2. **Do not generate long-term keys before the system is ready.** A blocking `getrandom` waits until the pool is initialised; a non-blocking read does not.
3. **Never ship one key in every device.** The Ps and Qs authors found 5.23% of TLS hosts using manufacturer default keys that their owners never changed.
4. **Beware cloning.** A virtual machine snapshot or container image that contains a generated key, or the internal state of a user-space generator, gives every copy the same secret.
5. **Do not use time-based or structured identifiers as secrets.** A UUID (universally unique identifier) of version 1 contains its creation time and a host identifier; a random UUID is an identifier, not an authentication token: not every language promises a secure generator for version 4 UUIDs, and `secrets.token_urlsafe` says what you mean.

```
import random, secrets, os, time, uuid

# MISUSE 1: the random module (Mersenne Twister) for a secret
random.seed(time.time_ns())
reset_token_bad = "%032x" % random.getrandbits(128)

# MISUSE 2: uuid1 as a secret; it is built from a timestamp and host id
u = uuid.uuid1()
print(u.version, u.time > 0)        # 1 True: the creation time is inside

# CORRECT: the operating system's CSPRNG, through secrets or os.urandom
reset_token = secrets.token_urlsafe(32)   # 32 random bytes, URL-safe
api_key = secrets.token_hex(32)
aes_key = os.urandom(32)
print(len(reset_token), len(api_key), len(aes_key))   # 43 64 32
```
*Real output. Bandit's rule B311 flags the random module calls; uuid1 carries a timestamp. The secrets and os.urandom lines are the correct versions.*

```
import hashlib
from collections import defaultdict

def fingerprint(public_key_der: bytes) -> str:
    return hashlib.sha256(public_key_der).hexdigest()[:16]

def shared_keys(inventory):
    """inventory: {hostname: public key bytes} collected from your fleet.
    Two devices with the same key usually means a factory default key or
    a generator that ran with too little entropy."""
    by_fp = defaultdict(list)
    for host, der in inventory.items():
        by_fp[fingerprint(der)].append(host)
    return {fp: hosts for fp, hosts in by_fp.items() if len(hosts) > 1}

fleet = {"cam-01": b"keyA", "cam-02": b"keyA", "router-1": b"keyB"}
print(shared_keys(fleet))   # {'8a197f6f60e55bf2': ['cam-01', 'cam-02']}
```
*A defender's fleet check: hash every collected public key and list fingerprints that appear on more than one device. Shared keys mean default keys or broken randomness, and both need new keys.*

> **warn:** A random-looking key tells you nothing about how many keys were possible. Weak keys from Debian, Android and the Ps and Qs devices all looked perfectly random one at a time; the problem only shows when you compare many.

> **tip:** Defender view. **Prevent**: OS randomness only, key generation after the entropy pool is ready, per-device keys created on first use rather than baked into images. **Detect**: inventory public keys across your fleet and look for duplicates; scanners and certificate transparency logs show the same for internet-facing hosts. **Respond**: regenerate affected keys on a fixed system, revoke certificates issued for the old ones, and rotate any secrets those keys protected.

**Quiz:** A company builds a golden virtual machine image with the SSH host key already generated, then clones it 500 times. What is the risk?
A. None, because SSH keys are 3072 bits long
B. All 500 servers share one private key, so stealing it from any one breaks all of them, and clients cannot tell the servers apart
C. The servers will refuse to start
D. Only the first clone can use the key

*Answer:* B. All 500 servers share one private key, so stealing it from any one breaks all of them, and clients cannot tell the servers apart. A key in an image is copied, not regenerated. Every clone holds the same private key. Generate host keys on first boot (after the entropy pool is ready) and remove keys from images.

**Quiz:** Why did different RSA keys in the Ps and Qs study become breakable even though no two keys were identical?
A. They used tiny primes
B. The devices published their private keys
C. They used MD5 in the certificate
D. Pairs of moduli shared one prime factor because of low entropy at generation, and a greatest common divisor reveals that shared prime

*Answer:* D. Pairs of moduli shared one prime factor because of low entropy at generation, and a greatest common divisor reveals that shared prime. Two moduli n1 = p q1 and n2 = p q2 built from the same p look unrelated, but their greatest common divisor is p, a cheap computation that factors both. The cause was poor randomness during key generation on embedded devices.

## Lesson 10: MAC constructions: length extension, ambiguity and replay

Recall the Flickr case from the prerequisite course: its API signed requests as MD5(secret + parameters), and because MD5's digest is its full internal state, anyone could extend a signed request without the secret. The fix there was HMAC. But a correct MAC function is only one of four things an authenticated request needs. The others are an **unambiguous encoding** of what is signed, **freshness** so old messages cannot be replayed, and **context** (key id, purpose, version) so a tag for one thing cannot be reused for another.

**Animation: Why hash(key + message) is extendable and HMAC is not**
1. SHA-256 and MD5 process input block by block from a fixed starting state. The digest of key + message is simply the final state.
2. So the published tag is a valid starting point for hashing more blocks. Without the key, anyone can compute the digest of the message plus padding plus extra data.
3. HMAC hashes twice with two derived keys. The inner digest is never published; the tag is the output of a second, keyed hash, so there is no exposed state to resume.
4. Also safe: SHA-3 (designed against length extension), and keyed BLAKE2 (a fast modern hash function with a built-in key input), which Python's documentation says can be used securely in prefix-MAC mode.

**Ambiguous encoding.** Suppose a scheme signs the string formed by sorting parameters and gluing each name to its value with no separators. Then the parameter sets `{"ab": "c"}` and `{"a": "bc"}` produce the same string, `abc`, and therefore the same tag: two different requests, one signature. The MAC is fine; the input to it was ambiguous. The fix is an encoding where every message maps to exactly one byte string and back: length-prefixed fields, or canonical JSON with sorted keys and fixed separators, as below.

**Replay.** A valid tag stays valid forever unless the signed data says when it was made. Put a timestamp (and, for one-time actions, a unique request id the server remembers) inside the signed data, and reject anything outside a short window.

**Context.** Include a version and purpose label (`api-sig-1`) and a key id (`kid`). The label stops a tag made for one message type being accepted as another; the key id makes key rotation possible without guessing.

```
import hashlib, hmac, json, secrets, time

KEY = secrets.token_bytes(32)

# MISUSE 1: a hash of secret || message (length extension with SHA-2/MD5)
# MISUSE 2: gluing fields together with no boundaries, so two different
# requests can produce the same signed string
def sign_bad(params: dict) -> str:
    s = "".join(k + v for k, v in sorted(params.items()))
    return hashlib.sha256(KEY + s.encode()).hexdigest()

# CORRECT: HMAC over an unambiguous encoding that also carries
# a purpose label, a key id and a timestamp
def canonical(params: dict, ts: int) -> bytes:
    return json.dumps({"v": "api-sig-1", "kid": "k1", "ts": ts,
                       "p": params}, sort_keys=True,
                      separators=(",", ":")).encode()

def sign(params: dict, ts: int) -> str:
    return hmac.new(KEY, canonical(params, ts), hashlib.sha256).hexdigest()

def verify(params, ts, sig, now, max_age=300) -> bool:
    if abs(now - ts) > max_age:
        return False                      # stale: refuse replays
    return hmac.compare_digest(sign(params, ts), sig)

now = int(time.time())
sig = sign({"photo": "123", "perm": "read"}, now)
print(verify({"photo": "123", "perm": "read"}, now, sig, now))   # True
print(verify({"photo": "123", "perm": "write"}, now, sig, now))  # False

# Also correct: keyed BLAKE2b, safe in prefix-MAC mode
print(len(hashlib.blake2b(b"msg", key=KEY, digest_size=32).digest()))  # 32
```
*Real output. The two misuses share one function; the correct version is HMAC-SHA-256 over canonical JSON that carries a label, key id and timestamp, checked with compare_digest and a 5-minute window.*

> **key:** Authenticate exactly the bytes you will act on, in an encoding with one meaning, including who signed it, for what purpose and when. HMAC (or keyed BLAKE2) answers "was this made with the key"; only your encoding answers "was it made for this".

> **tip:** Defender view. **Prevent**: HMAC or a vetted signing format (for example a JWT, JSON Web Token, library with a pinned algorithm) instead of a custom string; canonical encoding; timestamps and request ids. **Detect**: log MAC failures and stale timestamps per client; many stale but valid tags means someone is replaying captured requests. **Respond**: rotate the key (old tags die with it) and, if the encoding was ambiguous, ship a new version label and stop accepting the old one.

**Quiz:** A payment webhook signs `HMAC(key, amount + currency + account)` with plain string concatenation. Which problem remains even though HMAC is correct?
A. Length extension
B. Field boundaries are ambiguous, so different field values can produce the same signed string
C. HMAC-SHA-256 is too short
D. The tag reveals the key

*Answer:* B. Field boundaries are ambiguous, so different field values can produce the same signed string. HMAC resists length extension, but without separators or length prefixes `amount=10, currency=0USD` and `amount=100, currency=USD` glue into the same bytes. Sign a canonical encoding with explicit boundaries.

**Predict:** The code above accepts a correctly signed request with a timestamp 200 seconds old, and rejects one 400 seconds old. An attacker captures a valid request and replays it 60 seconds later. What happens, and what extra step stops it?

*Answer:* It is **accepted**: the signature is valid and 60 seconds is inside the 300-second window. Timestamps bound replays in time but do not prevent them within the window. For actions that must happen once (payments, password changes), include a unique request id in the signed data and have the server store ids it has seen until they age out of the window, rejecting duplicates.

## Lesson 11: Never trust parameters: invalid curves, blank signatures, pinning

In an elliptic-curve Diffie-Hellman exchange (ECDH), the other side sends you its public key: a point $(x, y)$. Your code multiplies that point by your private key. What if the point is not on your curve at all? Point arithmetic that does not check its inputs can end up computing on a different curve (the standard addition formulas never use the curve's $b$ coefficient), one the sender chose because it is weak, and the result, sent back or used as a key, then leaks information about your private key. This is an **invalid-curve attack**. A close relative, the **small-subgroup attack**, sends a valid-looking point of tiny order so the shared secret can take only a few values.

The rule is in NIST SP 800-56A, the standard for key establishment. Its **ECC full public-key validation** (ECC: elliptic-curve cryptography) checks a received point $Q$ in four steps:

1. $Q$ is not the identity element (the "point at infinity").
2. Its coordinates are in the valid range, 0 to $p-1$.
3. $Q$ satisfies the curve equation.
4. $nQ$ is the identity, where $n$ is the order of the base point $G$ (the size of the subgroup that keys live in): so $Q$ is in that subgroup, not a small one. On P-256 every curve point has order $n$, so step 3 already implies this; on curves with a cofactor, such as Curve25519, it does not.

Signatures have the same rule. FIPS 186-5's ECDSA verification starts: "Verify that both r and s are integers in the interval [1, n - 1]", and rejects otherwise.

**Real case: Bluetooth pairing, 2018 (CVE-2018-5383).** Lior Neumann and Eli Biham of the Technion (Israel Institute of Technology) reported that Bluetooth implementations "may not sufficiently validate elliptic curve parameters" received during the ECDH pairing exchange. According to the [CERT/CC note](https://www.kb.cert.org/vuls/id/304725), an attacker within radio range in a man-in-the-middle position could inject an invalid public key and determine the session key with high probability, then decrypt and forge traffic. The Bluetooth SIG (Special Interest Group, the body behind the standard) updated the specification to require validation of every received public key and added a test to its qualification program.

The prerequisite course's CurveBall (CVE-2020-0601) is the same lesson for certificates: Windows accepted a certificate's own curve parameters instead of binding the key to the standard curve.

**Real case: Psychic Signatures, 2022 (CVE-2022-21449).** Neil Madden, a security researcher at ForgeRock, found that Java 15 to 18 skipped the very first ECDSA verification step. Zero is outside the allowed range for r and s, and with both set to zero the verification equation reduces to $0 = 0$ whatever the message and key, so an unpatched Java verifier accepted such a signature for anything. The FIPS 186-5 range check in the figure below is the line that was missing. Madden named it after the "psychic paper" of the BBC series *Doctor Who*, a blank card that shows each viewer whatever its holder wants. Affected were ECDSA-signed TLS handshakes, JWTs (JSON Web Tokens), SAML assertions (Security Assertion Markup Language), OpenID Connect ID tokens (OpenID Connect is the identity layer on top of OAuth 2.0 that issues signed ID tokens) and WebAuthn (the Web Authentication standard behind security keys and passkeys) messages.

Madden reported it to the OpenJDK security team on 11 November 2021, and the fix shipped in the [April 2022 Critical Patch Update](https://www.oracle.com/security-alerts/cpuapr2022.html) on 19 April. Oracle scored it 7.5 on CVSS; ForgeRock, Madden's employer, graded it 10.0 for access-management systems. In Madden's write-up, the bug came with a rewrite of the elliptic-curve code from C++ to Java in Java 15, and Project Wycheproof, an open collection of test vectors that checks crypto libraries against known attacks, found it immediately when run against Java 17.

**Animation: The checks a verifier must run before any maths**
1. Everything that arrives from outside passes three gates before the equation runs: the algorithm and curve are the ones configured for this key, the point is valid, and signature values are in range.
2. CurveBall (2020): Windows let the certificate supply its own curve parameters. The algorithm-and-curve gate was missing.
3. Bluetooth pairing (2018): received public keys were not fully validated, so a point from a weak curve reached the key computation.
4. Psychic Signatures (2022): Java skipped the range check, and r = s = 0 made the equation true for any message.

**Algorithm pinning.** The most common parameter an attacker chooses is the algorithm itself: a JWT header field `alg`, an X.509 certificate's explicit curve, a protocol message naming a cipher. The rule: the **key** decides the algorithm, never the message. Store each key together with the one algorithm and curve it is for, and reject anything else. The course *API security, OAuth and JWT* shows the JWT forms of this bug.

Prefer designs that leave nothing to validate. **X25519** (RFC 7748) accepts any 32-byte string as a public key and its specification says implementations MUST accept non-canonical values, so there is no "is this point on the curve" step to forget; RFC 7748 does let implementations check for an all-zero shared secret, which small-order inputs produce.

```
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives.asymmetric.x25519 import (
    X25519PrivateKey, X25519PublicKey)

# 1. Points must be on the curve. The library checks when it builds a key.
bad_point = b"\x04" + (1).to_bytes(32, "big") + (1).to_bytes(32, "big")
try:
    ec.EllipticCurvePublicKey.from_encoded_point(ec.SECP256R1(), bad_point)
except ValueError as e:
    print("rejected:", e)                 # rejected: Invalid EC key.

# 2. ECDSA verification starts with a range check on r and s
N = 0xFFFFFFFF00000000FFFFFFFFFFFFFFFFBCE6FAADA7179E84F3B9CAC2FC632551
def sig_in_range(r: int, s: int) -> bool:
    return 1 <= r < N and 1 <= s < N        # FIPS 186-5 verification step
print(sig_in_range(0, 0), sig_in_range(5, N))   # False False

# 3. X25519: any 32 bytes is a usable public key, so there is no
# point-validation step to forget (RFC 7748 Section 5)
peer = X25519PublicKey.from_public_bytes(bytes(range(32)))
shared = X25519PrivateKey.generate().exchange(peer)
print(len(shared))                                    # 32
```
*Real output. The cryptography library validates a P-256 point when building the key and rejects one that is not on the curve; the ECDSA range check from FIPS 186-5; X25519 taking arbitrary 32-byte input. The same library also refuses an all-zero X25519 result with ValueError.*

> **warn:** "The library checks that" is a claim to test, not assume. Java's verifier was a mainstream library. Run published test vectors such as Project Wycheproof against the exact library versions you ship.

> **tip:** Defender view. **Prevent**: pin algorithm, curve and key together; use X25519 and Ed25519 where you can; use library key-loading functions that validate. **Detect**: log verification failures and the algorithm and curve named in rejected inputs; a token with an unexpected `alg` or explicit curve parameters is a probe. **Respond**: for a verifier bug like CVE-2022-21449, patch, then review what was accepted during the exposure window (tokens, assertions, sessions) and force re-authentication.

**Quiz:** Your service receives P-256 public keys from clients as raw (x, y) integers and builds them with `ec.EllipticCurvePublicNumbers(x, y, ec.SECP256R1())`. The library documentation warns this object is not validated until `.public_key()` is called. What should the code do?
A. Call .public_key() (which validates the point) and reject on error before any key agreement
B. Use the numbers directly in the multiplication for speed
C. Check only that x and y are less than 2^256
D. Hash the point before using it

*Answer:* A. Call .public_key() (which validates the point) and reject on error before any key agreement. The cryptography documentation says EllipticCurvePublicNumbers is not validated until public_key() succeeds. A range check alone does not test the curve equation or subgroup; SP 800-56A's full validation needs all four checks.

**Quiz:** A JWT library reads the `alg` field from the token header and picks the verification algorithm from it. What is the root problem?
A. JWT headers are base64url encoded
B. HS256 is weaker than RS256
C. The attacker, not the key, chooses how the token is checked
D. The header should be encrypted

*Answer:* C. The attacker, not the key, chooses how the token is checked. Whoever writes the token writes its header. Pinning means the verifier looks up the algorithm configured for the key and rejects tokens that name anything else.

## Lesson 12: Downgrade and protocol confusion: one key, one purpose

A company's web server speaks TLS 1.2 and 1.3 and still accepts RSA key exchange for a few old clients. An old mail server in the same company still accepts SSLv2, and to save effort it uses the **same RSA certificate and key**. Is the web server safe?

*TLS and PKI in practice* covered downgrade attacks inside TLS (POODLE, Logjam) and TLS 1.3's defences: the transcript is signed, the downgrade sentinel, and weak options deleted. This lesson generalises in two directions. **Downgrade** happens wherever security is negotiable. **Protocol confusion** happens wherever one key or one signature can be accepted in two different places: then the weakest place decides the security of all of them.

**Real case: DROWN, 2016 (CVE-2016-0800).** DROWN (Decrypting RSA with Obsolete and Weakened eNcryption) was published by Nimrod Aviram and fourteen co-authors at [USENIX Security 2016](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/aviram). It is a **cross-protocol** attack: a server that supports SSLv2 is used as a Bleichenbacher oracle (lesson 4) to decrypt modern TLS connections made to *another* server that shares its RSA key. The victim's browser never speaks SSLv2. The authors found 33% of all HTTPS servers vulnerable at the time, largely because of key and certificate reuse, and concluded that SSLv2 is "not only weak, but actively harmful to the TLS ecosystem". The fix was to disable SSLv2 everywhere a key was used; the [OpenSSL advisory of 1 March 2016](https://www.openssl.org/news/secadv/20160301.txt) disabled SSLv2 by default and noted the oracle could be a server speaking another protocol entirely, such as the mail protocols SMTP, IMAP or POP (Simple Mail Transfer Protocol, Internet Message Access Protocol, Post Office Protocol).

**Animation: One key in three places**
1. One key, reused to save effort: a modern web server, an old mail server and a code-signing job.
2. The attacker never touches the web server's TLS. They use the SSLv2 mail server as a Bleichenbacher oracle for the shared key, and decrypt recorded web sessions that used RSA key exchange.
3. The same logic applies to signing: a key that signs both code and something an attacker can influence lets a signature from one context be presented in the other.
4. Fix: one key per service and purpose, SSLv2 disabled everywhere, and labels that bind every signature to its context. Now the weakest system can only hurt itself.

Three habits prevent protocol confusion:

1. **One key, one purpose.** The `cryptography` library's documentation says that although elliptic-curve keys "can be used for both signing and key exchange, this is bad cryptographic practice"; generate separate keys. The same goes for one RSA key across protocols, or one HMAC key across message types.
2. **Bind signatures and MACs to their context.** TLS 1.3's CertificateVerify signs a context string naming the protocol and direction (from *TLS and PKI in practice*); HKDF labels separate derived keys. Do the same in your own formats with a fixed prefix naming application, version and purpose.
3. **Make security non-negotiable.** Zerologon (lesson 6) let clients decline signing and sealing; the fix made them mandatory. Every "optional" protection is a downgrade target, and the defence that always works is deleting the weak option.

```
from nacl.signing import SigningKey
from nacl.exceptions import BadSignatureError

# One key per purpose, and every signature bound to its purpose with
# a context label, so a signature made for one job never verifies
# for another.
PURPOSES = {b"invoice", b"login-challenge"}

def sign(sk: SigningKey, purpose: bytes, msg: bytes) -> bytes:
    if purpose not in PURPOSES:
        raise ValueError("unknown purpose")
    return sk.sign(b"acme/v1/" + purpose + b"\x00" + msg).signature

def verify(vk, purpose: bytes, msg: bytes, sig: bytes) -> bool:
    try:
        vk.verify(b"acme/v1/" + purpose + b"\x00" + msg, sig)
        return True
    except BadSignatureError:
        return False

invoice_key = SigningKey.generate()       # used for invoices only
msg = b"nonce=8f2a91"
sig = sign(invoice_key, b"invoice", msg)
print(verify(invoice_key.verify_key, b"invoice", msg, sig))          # True
print(verify(invoice_key.verify_key, b"login-challenge", msg, sig))  # False
```
*Real output with PyNaCl's Ed25519. The signature made for an invoice does not verify as a login challenge, because the purpose label is part of the signed bytes.*

> **key:** Security is set by the weakest place a key is accepted and the weakest option a negotiation allows. Give each key one job in one protocol, put the job's name inside everything it signs, and remove options rather than defending them.

> **tip:** Defender view. **Prevent**: a key inventory that records each key's single purpose; key reuse checks in deployment; SSLv2, SSLv3, TLS 1.0 and 1.1 disabled everywhere. **Detect**: certificate transparency and internal scans that find the same public key on several hosts, especially on old protocols; TLS logs showing legacy versions. **Respond**: replace the shared key with per-service keys, revoke the old certificate, and treat traffic decryptable through the weakest service as exposed.

**Quiz:** Your API gateway is fully patched, never speaks SSLv2, and still offers TLS 1.2 RSA key exchange for legacy clients. Its recorded sessions can still be at DROWN-style risk if which is true?
A. The gateway uses ECDSA certificates
B. Clients use HTTP/2
C. The gateway enables session resumption
D. Another server that still accepts SSLv2 holds the same RSA key

*Answer:* D. Another server that still accepts SSLv2 holds the same RSA key. DROWN is cross-protocol: the oracle can be any SSLv2 server holding the same key, even a mail server. Sessions that used RSA key exchange with the gateway become decryptable. Certificate type, HTTP/2 and resumption are unrelated. Remove SSLv2 everywhere and stop sharing keys.

**Quiz:** A team signs both webhook payloads and password-reset links with one Ed25519 key and no labels. What is the risk?
A. A signature produced for one message type may be accepted where the other is expected, if an attacker can get suitable bytes signed
B. Ed25519 cannot sign URLs
C. The key will wear out twice as fast
D. None, signatures are always bound to their purpose

*Answer:* A. A signature produced for one message type may be accepted where the other is expected, if an attacker can get suitable bytes signed. Signatures bind to bytes, not to meaning. Separate keys, or a purpose label inside the signed data, ensure a webhook signature can never be presented as a reset link signature.

## Lesson 13: Reviewing crypto code: safe APIs, tests and migration

Every failure in this course had the same shape: a programmer was handed a choice (a mode, a nonce, a padding, a comparison, an algorithm name, a random source) and made it wrongly, or let an attacker make it. The strongest defence is to use APIs that do not offer the choice.

- **Encrypting data**: an AEAD with nonces handled for you (Fernet, PyNaCl's `SecretBox` or `Aead`), or AES-GCM-SIV if nonces might repeat. Standard AEADs do not commit to the key, so if one ciphertext could be tried under several keys (password-derived keys, multi-recipient formats), add a key commitment.
- **Encrypting to someone's public key**: PyNaCl's `SealedBox` or HPKE, not RSA.
- **Authenticating messages between your own services**: HMAC via the library's `verify`, over a canonical encoding with a label, key id and timestamp.
- **Signatures**: Ed25519, or deterministic ECDSA, through a library that never asks for k.
- **Connections**: TLS 1.3 through your platform's default context, with verification on.
- **Randomness**: `secrets` or `os.urandom`, nothing else.

Google's **Tink**, a multi-language library created and maintained by cryptographers and security engineers at Google, follows the same philosophy: callers pick a primitive (AEAD, MAC, signature), not modes and nonces.

**Animation: From the job to the safe default**
1. Start from the job, not from a primitive. Each job has a default that removes the choices this course showed going wrong.
2. Encrypting data: an AEAD whose API generates or tolerates nonces. Lessons 2, 3 and 5.
3. Encrypting to a public key: an ephemeral key exchange plus an AEAD, with no padding oracle to build. Lesson 4.
4. Message authentication between your own services: HMAC, a constant-time verify, and an unambiguous encoding. Lessons 8 and 10.
5. Signatures: no k for anyone to reuse, and a pinned algorithm on the verifying side. Lessons 7 and 11.

**A review checklist**, one line per failure class:

1. Is every ciphertext authenticated before anything is done with its plaintext? One error for all failures?
2. Is RSA encryption anywhere (TLS_RSA suites, PKCS #1 v1.5)? Can it be removed?
3. For each key: who generates nonces, what is the budget, what happens on restart or clone?
4. Any fixed IV, zero nonce or constant salt in a specification or config?
5. Does any code supply its own signature k, or use a library whose randomness you have not checked?
6. Is every secret compared with a constant-time function?
7. Where does each key and token come from: `secrets`/`os.urandom`, and after the entropy pool is ready?
8. Is any MAC built from a bare hash, or over an ambiguous encoding, or without a timestamp?
9. Are points, curves, signature ranges and algorithm names checked against configuration, not the message?
10. Is each key used for exactly one purpose in one protocol, and is every security option mandatory?

Reviews catch design errors; **tests** keep them fixed. Write tests that assert your wrapper rejects what it must: every single-bit change to a ciphertext, a wrong associated-data context, an expired token, a duplicated nonce. Run published test vectors, such as Project Wycheproof's, against the library versions you ship; when Neil Madden ran Wycheproof against Java 17 after finding the bug of lesson 11 by hand, it caught it immediately. Linters such as Bandit add cheap checks: B303 and B324 flag MD5 and SHA-1 (B324 covers hashlib), B305 flags ECB mode, B311 flags the `random` module.

```
import os, pytest
from cryptography.fernet import Fernet, InvalidToken
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.exceptions import InvalidTag

# Tests that pin down CORRECT use of the crypto in our own code.
key = AESGCM.generate_key(bit_length=256)

def seal(pt, aad):                    # the function under test
    n = os.urandom(12)
    return n + AESGCM(key).encrypt(n, pt, aad)

def unseal(blob, aad):
    return AESGCM(key).decrypt(blob[:12], blob[12:], aad)

def test_round_trip():
    assert unseal(seal(b"hi", b"u1"), b"u1") == b"hi"

def test_every_bit_flip_is_rejected():
    blob = seal(b"hi", b"u1")
    for i in range(len(blob) * 8):
        bad = bytearray(blob); bad[i // 8] ^= 1 << (i % 8)
        with pytest.raises(InvalidTag):
            unseal(bytes(bad), b"u1")

def test_wrong_context_is_rejected():
    with pytest.raises(InvalidTag):
        unseal(seal(b"hi", b"u1"), b"u2")

def test_nonces_do_not_repeat():
    nonces = {seal(b"x", b"")[:12] for _ in range(10_000)}
    assert len(nonces) == 10_000

def test_fernet_rejects_old_tokens():
    f = Fernet(Fernet.generate_key())
    token = f.encrypt_at_time(b"reset", current_time=1_000)
    with pytest.raises(InvalidToken):
        f.decrypt_at_time(token, ttl=300, current_time=2_000)

# $ python -m pytest -q test_crypto_use.py
# .....   5 passed
```
*Tests for pytest (a widely used Python test runner) for our own AES-GCM wrapper and a Fernet token check. These assert correct behaviour only; they contain no attack. Real result: 5 passed.*

**Plan for the next change.** The algorithms in this course will not last forever. NIST IR 8547 (October 2026) sets the transition to post-quantum cryptography: RSA, finite-field Diffie-Hellman and elliptic-curve cryptography are deprecated after 2030 and disallowed after 2035, because a large quantum computer would break them. TLS is already moving to hybrid key exchange with ML-KEM (RFC 10024, covered in *TLS and PKI in practice*). Your code is ready for that kind of change if:

- each message or record carries a version and a key id, as in lesson 10;
- algorithms are chosen in configuration in one place, not scattered through code;
- you keep an inventory of keys, their algorithms, purposes, owners and rotation dates.

**When a crypto bug is found**, the inventory tells you what to do. Reused GCM nonce: rotate the key and treat its messages as readable and forgeable. Weak randomness: regenerate every affected key and revoke its certificates. Repeated or leaked ECDSA k: the key is public; revoke and re-sign. Padding or Bleichenbacher oracle: patch or remove the code path; data that passed through it may be exposed.

**Practice legally.** The best practice for this course is reviewing code you own: run the checklist and the tests above on a real project, and run Bandit over a Python codebase you maintain. For guided exercises, [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF) is Carnegie Mellon University's free capture-the-flag practice platform, with challenges and learning paths organised by topic. To check a library you ship, run [Project Wycheproof](https://github.com/C2SP/wycheproof)'s published test vectors against it. Only ever test systems you own or have written permission to test.

> **key:** Prefer APIs that remove choices, pin every parameter to the key, test that misuse is rejected, and keep an inventory so that when an algorithm, library or key fails, you know exactly what to rotate.

**Quiz:** A review finds `Cipher(algorithms.AES(key), modes.CTR(nonce))` with `nonce = os.urandom(16)` and no MAC, used to encrypt session data stored in a cookie. Which change addresses the most important problem?
A. Use a 32-byte nonce
B. Replace it with an AEAD such as AESGCM or Fernet so modified cookies are rejected
C. Switch CTR to CBC
D. Base64-encode the ciphertext

*Answer:* B. Replace it with an AEAD such as AESGCM or Fernet so modified cookies are rejected. The random 16-byte CTR nonce is acceptable for uniqueness; the missing integrity is the real flaw, since the client holds the cookie and can modify it. CBC is also unauthenticated, and encoding changes nothing.

**Quiz:** NIST IR 8547 deprecates RSA and elliptic-curve cryptography after 2030. What design property in your own message formats makes that migration easiest?
A. Hard-coding the algorithm in each function for speed
B. Using the longest available RSA keys
C. A version field and key id in every message, with the algorithm chosen in configuration
D. Encrypting everything twice

*Answer:* C. A version field and key id in every message, with the algorithm chosen in configuration. Versioned formats with key ids let new and old algorithms coexist during migration and let you rotate keys without guessing which one made a message. Longer RSA keys do not resist a quantum attack.

## Sources

- [Lazar, Chen, Wang, Zeldovich: Why does cryptographic software fail? (APSys 2014)](https://pdos.csail.mit.edu/papers/cryptobugs:apsys14.pdf)
- [Microsoft Security Bulletin MS10-070: ASP.NET padding oracle](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-070)
- [AlFardan and Paterson: Lucky Thirteen (2013)](https://www.isg.rhul.ac.uk/tls/Lucky13.html)
- [Böck, Somorovsky, Young: Return Of Bleichenbacher's Oracle Threat (USENIX Security 2018)](https://www.usenix.org/conference/usenixsecurity18/presentation/bock)
- [RFC 8017: PKCS #1 v2.2, RSA Cryptography Specifications](https://www.rfc-editor.org/rfc/rfc8017)
- [RFC 9325: Recommendations for Secure Use of TLS and DTLS](https://www.rfc-editor.org/rfc/rfc9325)
- [NIST SP 800-38D: Galois/Counter Mode (GCM)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf)
- [RFC 8452: AES-GCM-SIV, Nonce Misuse-Resistant Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc8452)
- [libsodium: XChaCha20-Poly1305 construction](https://doc.libsodium.org/secret-key_cryptography/aead/chacha20-poly1305/xchacha20-poly1305_construction)
- [CERT/CC VU#228519: WPA2 key reinstallation (KRACK)](https://www.kb.cert.org/vuls/id/228519)
- [CISA Emergency Directive 20-04: Mitigate Netlogon elevation of privilege (CVE-2020-1472)](https://www.cisa.gov/news-events/directives/ed-20-04-mitigate-netlogon-elevation-privilege-vulnerability-august-2020-patch-tuesday)
- [Microsoft: Netlogon secure channel changes for CVE-2020-1472](https://support.microsoft.com/en-us/topic/how-to-manage-the-changes-in-netlogon-secure-channel-connections-associated-with-cve-2020-1472-f7e8cc17-0309-1d6a-304e-5ba73cd1a11e)
- [Android Developers Blog: Some SecureRandom Thoughts (2013)](https://android-developers.googleblog.com/2013/08/some-securerandom-thoughts.html)
- [Ars Technica: Android crypto flaw used in Bitcoin theft (2013)](https://arstechnica.com/information-technology/2013/08/google-confirms-critical-android-crypto-flaw-used-in-5700-bitcoin-heist/)
- [RFC 6979: Deterministic DSA and ECDSA](https://www.rfc-editor.org/rfc/rfc6979)
- [Jancar, Sedlacek, Svenda, Sys: Minerva, the curse of ECDSA nonces (ePrint 2020/728)](https://eprint.iacr.org/2020/728)
- [Moghimi, Sunar, Eisenbarth, Heninger: TPM-FAIL (USENIX Security 2020)](https://www.usenix.org/conference/usenixsecurity20/presentation/moghimi-tpm)
- [Heninger, Durumeric, Wustrow, Halderman: Mining Your Ps and Qs (USENIX Security 2012)](https://www.usenix.org/conference/usenixsecurity12/technical-sessions/presentation/heninger)
- [Python documentation: secrets module](https://docs.python.org/3/library/secrets.html)
- [NIST SP 800-56A Rev. 3: pair-wise key establishment (public-key validation)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf)
- [CERT/CC VU#304725: Bluetooth ECDH parameter validation (CVE-2018-5383)](https://www.kb.cert.org/vuls/id/304725)
- [Oracle Critical Patch Update, April 2022 (CVE-2022-21449)](https://www.oracle.com/security-alerts/cpuapr2022.html)
- [Aviram et al.: DROWN, Breaking TLS using SSLv2 (USENIX Security 2016)](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/aviram)
- [NIST IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final)
