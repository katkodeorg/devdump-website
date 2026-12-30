# Authentication and identity attacks

How logins really work and fail: password storage and cracking, NIST password rules, stuffing and spraying, sessions, recovery, MFA and its bypasses, passkeys, SSO and detection.

Security · Foundation · 14 lessons · about 170 minutes · https://devdump.katkode.com/courses/authentication-identity-attacks

Why it matters: Stolen or guessed credentials start most breaches: password storage, sessions, MFA and its bypasses, passkeys.

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md)

## What you will learn

- Explain identification, authentication and authorization, and what counts as multi-factor
- Compute how salts and slow hashes such as Argon2id and bcrypt change an offline attacker's cost
- Apply NIST SP 800-63B-4 password rules and detect brute force, credential stuffing and password spraying
- Design session, remember-me and account recovery flows that resist fixation, theft and enumeration
- Compute a TOTP code by hand and explain how SIM swaps, push fatigue and phishing proxies bypass MFA
- Explain why passkeys and WebAuthn resist phishing, and how to detect and respond to account takeover

## Lesson 1: Who are you, prove it, and what may you do?

Think of an office building. At the front desk you say "I'm Ana from accounting". That is **identification**: you *claim* an identity. The guard checks your badge photo against your face. That is **authentication**: you *prove* the claim. Your badge then opens the third floor but not the server room. That is **authorization**: deciding what a proven identity *may do*.

Websites do exactly the same three things. A username is the claim, the password (or a code, or a key) is the proof, and a permission check runs on every request after that. Mixing the three up causes real bugs, so this course keeps them apart.

NIST (the US National Institute of Standards and Technology) writes the most widely used rulebook for this, **Special Publication (SP) 800-63B**, *Authentication and Authenticator Management*. Its words are worth learning because the rest of the industry borrows them:

- **Claimant**: whoever is trying to log in right now.
- **Subscriber**: the real, enrolled owner of the account.
- **Authenticator**: something the subscriber possesses and controls and uses to prove who they are, such as a password or a security key.
- **Verifier**: the system that checks the authenticator.

Authentication is the claimant proving to the verifier that they are the subscriber. Every attack in this course is some way of making a claimant who is *not* the subscriber pass that check.

NIST names three **authentication factors**:

- **Something you know**: a password or PIN.
- **Something you have**: a phone app, a hardware security key, a smart card.
- **Something you are**: a biometric such as a fingerprint.

**MFA** (multi-factor authentication) means more than one *distinct type* of factor. A password plus a security question is two things you know, so it is not MFA. NIST also says a biometric is not an authenticator by itself: a fingerprint only counts when it unlocks a physical device you hold, which supplies the "have" factor.

```
PASSWORDS = {"ana": "demo-only"}   # placeholder: lessons 2 to 5 store this properly
ROLES = {"ana": "editor"}
PERMS = {"editor": {"read", "edit"}, "viewer": {"read"}}

def handle(username, password, action):
    if username not in PASSWORDS:                  # 1. identification: who do you claim to be?
        return "401 unauthenticated"
    if PASSWORDS[username] != password:            # 2. authentication: prove it
        return "401 unauthenticated"
    if action not in PERMS[ROLES[username]]:       # 3. authorization: may you do this?
        return "403 forbidden"
    return "200 ok"

print(handle("ana", "demo-only", "edit"))     # 200 ok
print(handle("ana", "wrong", "edit"))         # 401 unauthenticated
print(handle("ana", "demo-only", "delete"))   # 403 forbidden
```
*The three steps in order. 401 (officially named Unauthorized, though it means not authenticated) means "I don't know who you are"; 403 means "I know who you are, and the answer is no". The plaintext dictionary and the == comparison are placeholders that later lessons replace.*

**Animation: One request through the three checks**
1. A claimant sends a username and a secret. Nothing is trusted yet.
2. Identification: the username selects which account's stored verifier to check against. A claim alone proves nothing.
3. Authentication: the secret is checked. On failure the answer is 401 and the attempt is logged; attackers target this step with guessing and stolen passwords.
4. On success the server issues a session token so the claimant need not re-prove on every click. Steal the token and you skip authentication entirely (lesson 8).
5. Authorization runs on every request: may this identity do this action? A 403 means authenticated but not permitted. Broken authorization is its own course.

Why spend a whole course here? Because stolen or guessed credentials keep opening the door. Mandiant, the incident response company now part of Google Cloud, found stolen credentials (mostly from infostealers) were the second most common way in during 2024, at 16% of its investigations; in 2025 voice phishing, often calls to IT help desks, rose to second at 11%. OWASP's 2025 Top 10 of web risks keeps Authentication Failures at A07. Later lessons walk through Uber, Twitter, Colonial Pipeline, MGM and Snowflake, where each victim lost at a different step of this pipeline.

The attacker's plan is simple: find the weakest link among the password database, the login form, the session cookie, the recovery flow, the second factor and the people at the help desk.

> **key:** Identification is a claim, authentication is proof of the claim, authorization is permission. MFA means two different *kinds* of factor, not two secrets of the same kind.

> **warn:** Everything in this course is for understanding and defending. Only test systems you own or have written permission to test; unauthorised access is a crime in most countries.

**Quiz:** Ana logs in successfully, then tries to delete another user's post and gets an error. Which step refused the request?
A. Identification, because the post belongs to someone else
B. Authentication, because the session expired
C. Authorization, because Ana's role lacks that permission
D. None: a logged-in user should be able to do anything

*Answer:* C. Authorization, because Ana's role lacks that permission. Ana proved who they are (authentication passed and they have a session). The refusal is a permission decision about an identity that is already known: authorization, which is what an HTTP 403 means.

**Quiz:** Which login counts as multi-factor authentication?
A. Password plus a 6-digit code from an authenticator app on your phone
B. Password plus the answer to "What was your first pet's name?"
C. Two different passwords typed one after the other
D. A fingerprint on its own, checked by the server

*Answer:* A. Password plus a 6-digit code from an authenticator app on your phone. MFA needs distinct factor types. The app code proves you hold the phone (have) besides the password (know). A security answer and a second password are both "know", and NIST does not accept a biometric as an authenticator by itself.

## Lesson 2: Storing passwords wrong: plaintext, encryption, fast hashes

A website has to check your password every time you log in, yet it should never be able to tell anyone what your password is. That sounds impossible until you remember the one-way hash from the prerequisite course: the same input always gives the same output, but you cannot run it backwards. So the site stores `hash(password)` and, at login, hashes what you typed and compares.

The interesting question is *which* hash, and what else goes in. Let's climb the ladder from worst to best, starting with the mistakes.

**Rung 1, plaintext.** The database holds the passwords themselves. Anyone who reads the table (through SQL injection, a bug that lets an attacker run their own database queries; a stolen backup; a curious admin) has every password, and because people reuse passwords, every user's other accounts too.

**Rung 2, encryption.** The passwords are encrypted with a key. Encryption is two-way by design, and the key has to sit near the database so the app can use it, so a breach that reaches the app usually reaches the key. The OWASP Password Storage Cheat Sheet says passwords should be hashed, not encrypted, except in rare cases where the app must recover the original. OWASP is the Open Worldwide Application Security Project, a non-profit that publishes free security guidance.

**Rung 3, one fast hash, no salt.** Store `SHA-1(password)`. SHA-1 (Secure Hash Algorithm 1) and its cousins MD5 and SHA-256 were designed to be *fast*, which is exactly right for checking a file and exactly wrong for passwords: an attacker who steals the table can try billions of guesses per second on their own hardware. Worse, without a per-user random value mixed in, two users with the same password get the same stored hash.

```
import hashlib

# WRONG: one fast, unsalted hash per password (the LinkedIn 2012 pattern)
def store_wrong(password: str) -> str:
    return hashlib.sha1(password.encode()).hexdigest()

users = {"ana": "123456", "ben": "monkey", "cy": "123456"}
table = {name: store_wrong(pw) for name, pw in users.items()}
for name, h in table.items():
    print(name, h)
# ana and cy get the SAME hash: crack one, you have both
# output:
# ana 7c4a8d09ca3762af61e59520943dc26494f8941b
# ben ab87d24bdc7452e55738deb5f868e1f16dea5ace
# cy 7c4a8d09ca3762af61e59520943dc26494f8941b
```
*Run it: ana and cy share a password, so they share a hash. An attacker hashes "123456" once and finds every user who chose it.*

**Animation: What a stolen table reveals at each rung**
1. Plaintext: the stolen table is the answer sheet. Every password is readable immediately.
2. Unsalted SHA-1 (first 6 hex digits shown). The values look random, but ana and cy match: same password, same hash.
3. The attacker hashes one guess, 123456, gets 7c4a8d, and compares it with every row at once. One hash computation cracks two accounts.
4. The guess row now shows the password each hash cracked to: monkey and dragon fall the same way. Fast plus unsalted means a common-password list cracks a whole table in moments.

**Real case: LinkedIn, 2012.** In June 2012 someone posted almost 6.46 million password hashes to a password-cracking forum. Ars Technica reported they were SHA-1 with no salt; security researchers matched them to LinkedIn, and LinkedIn confirmed that some of the passwords matched LinkedIn accounts. The company's [June 2012 blog post](https://web.archive.org/web/2012/http://blog.linkedin.com/2012/06/06/linkedin-member-passwords-compromised/) said the affected passwords were invalidated and that it had recently put in place "hashing and salting" of its password databases.

In May 2016 a much bigger dump from the same 2012 theft went on sale. LinkedIn said it claimed to hold more than 100 million members' email and hashed password pairs. Troy Hunt, the security researcher who runs the breach-lookup service Have I Been Pwned, wrote that a password-cracking firm had cracked most of it, that 1,135,936 accounts used the password 123456, and called the unsalted SHA-1 storage the reason so much fell so fast.

> **warn:** Hashing is not encryption. If a company can email you your old password, it is stored in plaintext or reversibly encrypted. A hash with no salt is only slightly better than plaintext against an attacker with a list of common passwords.

**Defender view.** *Prevent*: never store plaintext or reversible passwords; use a slow, salted password hash (lessons 4 and 5). *Detect*: treat any copy of the user table appearing outside your systems as a breach; watch breach-notification services and paste sites. *Respond*: invalidate the exposed passwords, force resets, upgrade the hashing scheme, and assume reused passwords are now being tried elsewhere. LinkedIn's responses in 2012 and 2016 included invalidating passwords and moving to salted hashes.

**Predict:** An attacker holds the 6.46 million unsalted SHA-1 hashes. How many hash computations does it take to test the single guess "123456" against every row?

*Answer:* **One.** Compute SHA-1("123456") once, then look it up in the list (a hash set makes each lookup nearly free). Without salts, the cost of a guess is shared across every account. Lesson 4 shows how a salt breaks this sharing and makes the attacker pay per account.

**Quiz:** Which single property of LinkedIn's 2012 storage most helped attackers crack millions of passwords quickly?
A. The hashes were 160 bits long
B. The hashes were stored in hexadecimal
C. SHA-1 can be decrypted with the right key
D. SHA-1 is fast and no per-user salt was used, so one guess tested every account at once

*Answer:* D. SHA-1 is fast and no per-user salt was used, so one guess tested every account at once. Speed lets an attacker try many guesses per second, and no salt lets each guess test all accounts at once. SHA-1 has no key and cannot be decrypted; the attacker guesses and compares.

## Lesson 3: How offline cracking works: guesses, lists, rules and arithmetic

"Cracking" a hash never means reversing it. OWASP describes the loop plainly: pick a password you think the victim chose, hash it the same way, compare. Match means cracked; no match means try the next guess.

This is an **offline attack**: the attacker has a copy of the hashes and works on their own machines. No login form, no rate limit, no alert. The only limits are their hardware and how many guesses they need. That is very different from an **online attack** against the live login page (lesson 7), which the defender can throttle and watch.

Attackers order their guesses from most to least likely:

1. **Dictionary**: a wordlist of real passwords, usually from earlier breaches. In the LinkedIn dump, over a million people chose 123456.
2. **Rules**: predictable edits applied to each word, such as capitalise the first letter, add a digit, add a symbol. NIST notes that a user who wanted "password" tends to pick "Password1" when forced to add a capital and digit, and "Password1!" when a symbol is also required.
3. **Brute force**: every combination of characters up to some length. This is the last resort because the count explodes.

The defender's levers are the size of the search (long, unpredictable passwords) and the cost of each guess (a slow hash).

$$
\text{keyspace} = C^{L} \qquad t_{\text{exhaust}} = \frac{C^{L}}{R}
$$
*C is the number of possible characters, L the length, R the attacker's guesses per second. On average a random password falls after half the keyspace.*

Let's put numbers in. Assume an attacker rig that tests $R = 10^{10}$ guesses per second against a fast hash; NIST says attackers can compute "many billions of hashes per second" offline, so this is a fair round number, not a measured figure.

- 8 lowercase letters: $26^8 \approx 2.1 \times 10^{11}$, exhausted in about **21 seconds**.
- 8 characters from all 95 printable ASCII: $95^8 \approx 6.6 \times 10^{15}$, about **7.7 days**.
- 15 lowercase letters: $26^{15} \approx 1.7 \times 10^{21}$, about **5,300 years**.

Length beats character variety: 15 lowercase letters give about 250,000 times more combinations than 8 characters from all 95 printable ones, and a long phrase is easier to remember. Each extra character multiplies the work by C, while the attacker can only add hardware linearly. All of this assumes the password was chosen *at random*, which human-chosen passwords rarely are.

**Animation: Time to try every password of a given length**
1. Fast hash, 10^10 guesses per second (assumed rig). Below the one-day line falls in under a day: 8 lowercase letters are gone in seconds.
2. Each extra character lifts a curve by log10(C): one more lowercase letter is 26 times more work. Compare across curves: 15 lowercase letters sit far above 8 printable characters, so a longer simple password beats a short complex one.
3. A slow hash that costs about 43,000 times more per guess (lesson 5's measured ratio) drops the same rig to about 10^5.4 per second. Every curve shifts up by 4.6.
4. Simplified: real cracking starts with lists and rules, so a human-chosen password can fall long before the brute-force curve says it should.

The arithmetic above is the *best case for the defender*. Real users do not pick uniformly random strings; they pick words, names, dates and keyboard patterns, then apply the same few rules. A dictionary of leaked passwords plus a few thousand rules covers a large share of real accounts long before brute force would. That is why NIST tells verifiers to reject passwords that appear on blocklists of common and breached passwords (lesson 6), and why the cost per guess matters so much (lesson 5).

> **key:** Offline cracking = guess, hash, compare, at the attacker's full hardware speed. Defenders control two things: how many guesses a password needs (length, unpredictability, blocklists) and how expensive each guess is (a slow, salted hash).

**Quiz:** An attacker doubles their hardware. A user adds one more random lowercase letter to a random password. Who wins?
A. The attacker: doubling speed halves the time
B. The user: one more letter multiplies the work by 26, far more than the 2 times speedup
C. It is a tie, both change the time by the same factor
D. Neither: length does not affect brute force time

*Answer:* B. The user: one more letter multiplies the work by 26, far more than the 2 times speedup. Time is C^L / R. Doubling R halves the time; adding a character multiplies C^L by 26. The user gains a factor of 13 overall.

**Quiz:** Why is "Password2024!" a weak password even though it is 13 characters with upper case, lower case, digits and a symbol?
A. It follows a word plus year plus symbol pattern that dictionary and rule attacks try very early
B. It is too long to type reliably
C. Symbols are not allowed by most hash functions
D. Uppercase letters make hashes faster to compute

*Answer:* A. It follows a word plus year plus symbol pattern that dictionary and rule attacks try very early. Attackers do not search character by character; they try common words with common edits first. A dictionary word, a capital, a year and a trailing "!" is one of the most common shapes, so it is guessed early regardless of its length.

## Lesson 4: Precomputed tables, rainbow tables, and why salts defeat them

If many sites store unsalted hashes of the same algorithm, an attacker can do the work *once*: hash every likely password in advance and keep a giant table from hash to password. Cracking then becomes a lookup. The catch is size: a table of every 8-character password would need far more disk than anyone has.

In 1980 the cryptographer Martin Hellman described a **time-memory trade-off**: store only part of the precomputed work and redo a little computation at lookup time. Ron Rivest (the cryptographer who is the R in RSA) later improved it with "distinguished points". In 2003 Philippe Oechslin, a researcher at EPFL (the Swiss Federal Institute of Technology in Lausanne), published a faster variant that Oechslin called **rainbow chains**, now known as rainbow tables.

The building block is a **reduction function** R: it turns a hash back into *some* candidate password (not the original one; it is just a mapping into the password space). Alternate hash and reduce to walk a **chain**: password, hash, password, hash, and so on. Store only the first and last password of each chain. Oechslin's change was to use a *different* reduction function at each position along the chain (R1, R2, R3, ...), and Oechslin called these **rainbow chains**. Two chains that collide now merge only if the collision happens at the same position in both, so merges become rare.

To look up a stolen hash, first guess it sits at the last position: apply R3 and check the stored endpoints. No match? Guess the position before: apply R2, hash, apply R3, check again, and so on backwards. On a hit, regenerate that one chain from its start to find the password that produced the hash.

**Animation: A toy rainbow chain over 4-digit PINs**
1. Build chain 1: start at PIN 0042, hash it (SHA-256, first 6 hex digits shown), reduce with R1 to get PIN 5972, hash, reduce with R2, and so on.
2. The table keeps only start and end of each chain: (0042, 6163) and (7310, 5823). Seven values of work per chain, two values of storage.
3. A stolen hash arrives: 3b8585. Guess it sits in the last column, apply R3 to it: the result is 6163, which is a stored endpoint.
4. Regenerate chain 1 from its start 0042. The PIN just before 3b8585 is 6820: cracked, with a few hash computations instead of a full search.
5. Now the site mixes a random salt into each hash. 3b8585 was computed for unsalted PINs, so these chains never meet a salted hash: the table is useless.

```
import hashlib
H = lambda pin: hashlib.sha256(pin.encode()).hexdigest()
def R(h, i):  # reduction i: map a hash back into the PIN space
    return str((int(h[:8], 16) + i) % 10000).zfill(4)
def chain(start, t=3):
    p = start; steps = [p]
    for i in range(1, t + 1):
        h = H(p); steps.append(h[:6]); p = R(h, i); steps.append(p)
    return steps
for s in ["0042", "7310"]:
    print(chain(s))
# output:
# ['0042', '1e20f3', '5972', 'dbbed5', '6820', '3b8585', '6163']
# ['7310', '7938b4', '9298', '5c7b55', '6783', '1d5eb4', '5823']
```
*The toy chain above. Real tables use millions of chains of thousands of links; this one has three links so you can follow it.*

The trade-off worked spectacularly against old Windows passwords. Oechslin attacked the **LM hash** (LAN Manager, the legacy Windows password hash): it upper-cases the password, cuts it into two 7-character halves, uses each half as a DES key to encrypt a fixed text, and uses no salt. With 1.4 GB of tables (two CD-ROMs), Oechslin's method cracked 99.9% of alphanumeric LM hashes in 13.6 seconds.

The fix is the **salt**: a random value, unique per user, mixed into the hash and stored next to it. NIST requires salts of at least 32 bits; libraries such as bcrypt and Argon2 generate 128-bit salts for you.

```
import hashlib, os

def fast_salted(password: str, salt: bytes) -> str:
    # salting alone still leaves a FAST hash (use Argon2id in real code)
    return hashlib.sha256(salt + password.encode()).hexdigest()[:16]

s1, s2 = os.urandom(16), os.urandom(16)
print(fast_salted("123456", s1))
print(fast_salted("123456", s2))   # same password, different stored value

# Attacker work for a 1,000,000-word list against 1,000,000 users:
words, users = 10**6, 10**6
print("unsalted:", words, "hashes (one pass, then look up every row)")
print("salted:  ", words * users, "hashes (each salt needs its own pass)")
# output (salts are random, so your hashes differ):
# 2ade07efcab2f747
# 8e1e79c37b49392f
# unsalted: 1000000 hashes (one pass, then look up every row)
# salted:   1000000000000 hashes (each salt needs its own pass)
```
*Same password, different stored values. The salt is not secret: it is stored in the same row and read back at login.*

A salt does three jobs:

- **Kills precomputation.** A table built before the breach cannot include salts the attacker has never seen. One table per salt means no table at all.
- **Hides duplicates.** Users with the same password no longer share a hash, so a cracked hash reveals one account, not every account with that password.
- **Removes sharing.** A list of $10^6$ guesses against $10^6$ salted users costs $10^{12}$ hash computations instead of $10^6$, because every guess must be recomputed for every salt.

> **warn:** A salt does nothing against an attacker focused on *one* account. With a single salted SHA-256 hash, the attacker simply runs their guess list with that salt at full GPU speed. Salting is necessary but not sufficient: the hash must also be slow, which is lesson 5.

**Quiz:** The salt is stored in the same database row as the hash. An attacker steals the whole table. Does that defeat the salt?
A. Yes: knowing the salt lets the attacker reverse the hash
B. Yes: the attacker can now use a precomputed rainbow table
C. No: the salt still forces separate work per user and makes precomputed tables useless
D. No, but only because salts are encrypted

*Answer:* C. No: the salt still forces separate work per user and makes precomputed tables useless. A salt was never meant to be secret. Its value is that it is unique: precomputed tables did not include it, and every user must be attacked separately. Secrecy is the job of a pepper (lesson 5).

**Quiz:** Which attack does a per-user salt NOT slow down?
A. Looking a hash up in a precomputed rainbow table
B. Running a wordlist against a single targeted user's salted hash
C. Cracking a million users' hashes with one shared pass of a wordlist
D. Spotting which users share the same password

*Answer:* B. Running a wordlist against a single targeted user's salted hash. For one user, the attacker just includes that user's salt in each guess; the cost is the same as an unsalted hash of that user. Only a slow hash raises the cost per guess.

## Lesson 5: Slow on purpose: bcrypt, scrypt, Argon2id and cost parameters

Here is the asymmetry that saves us. A legitimate login computes the password hash **once**. An attacker must compute it once **per guess**, billions of times. If each hash takes 10 milliseconds instead of a fraction of a microsecond, the user barely notices, while the attacker's bill grows by tens of thousands of times.

NIST calls this a **password hashing scheme**: it takes a password, a salt and a **cost factor**, and the cost should be "as high as practical" and raised over time as hardware improves. Three designs dominate, plus one older standard.

**bcrypt** (1999). Niels Provos and David Mazières built it on *eksblowfish*, an "expensive key schedule" version of the Blowfish cipher, and implemented it in the OpenBSD operating system. The cost parameter is a power of two: cost 12 means $2^{12}$ rounds of the slow key setup, so each +1 doubles the work. It uses a 128-bit salt and most implementations read only the first 72 bytes of the password.

**scrypt** (Colin Percival, presented at BSDCan in 2009) added **memory hardness**: computing it needs a large block of RAM, not just CPU time. GPUs and ASICs (application-specific integrated circuits, chips built for one job) win by running thousands of cheap cores in parallel, and they cannot give each core lots of fast memory cheaply. Parameters: N (CPU and memory cost), r (block size), p (parallelism).

**Argon2** won the Password Hashing Competition in 2015 and is specified in RFC 9106 (2021) by Alex Biryukov, Daniel Dinu, Dmitry Khovratovich and Simon Josefsson. RFC (Request for Comments) is the name of the documents published by the IETF (Internet Engineering Task Force, the body that develops Internet standards). Argon2 has three variants: Argon2d (data-dependent memory access, meant for settings with no side-channel timing threat), Argon2i (data-independent, side-channel safe), and **Argon2id**, a hybrid that the RFC makes mandatory to implement and OWASP recommends. Its parameters are **m** (memory in KiB, kibibytes of 1,024 bytes), **t** (passes over that memory) and **p** (lanes the memory is split into).

**PBKDF2** (Password-Based Key Derivation Function 2) is the older iterate-a-HMAC design; it is not memory-hard, so OWASP keeps it for systems that need FIPS-140 compliance (the US federal standard for crypto modules), at 600,000 or more iterations of HMAC-SHA-256.

Current minimum settings from the OWASP Password Storage Cheat Sheet:

- **Argon2id**: m = 19456 (19 MiB), t = 2, p = 1. (Other rows trade memory for passes, such as 46 MiB with t = 1.)
- **scrypt**: N = 2^17 (128 MiB), r = 8, p = 1.
- **bcrypt**: cost 10 or more, with input limited to 72 bytes; only for legacy systems.
- **PBKDF2-HMAC-SHA-256**: 600,000 iterations or more.

RFC 9106 itself suggests heavier defaults: t = 1, p = 4 with 2 GiB, or t = 3, p = 4 with 64 MiB when memory is tight. The Python library argon2-cffi uses that second profile by default. OWASP's rule of thumb: benchmark on your own servers, and one hash should take less than one second.

**Animation: One laptop CPU core: guesses per second, then ms per hash**
1. Guesses per second on one core (Python, one benchmark run). SHA-256: about 3.7 million. The slow hashes are so small they vanish at this scale.
2. Same data as milliseconds per hash: 0.00027, 11.5, 41.6 and 164.4. Argon2id at OWASP's minimum is about 43,000 times the cost of SHA-256 per guess.
3. bcrypt cost 12 took 4 times as long as cost 10 (164 vs 42 ms): two extra doublings. Simplified: GPUs speed up SHA-256 far more than they speed up memory-hard Argon2id.

```
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

# OWASP minimum: Argon2id, 19 MiB memory, 2 passes, 1 lane
ph = PasswordHasher(time_cost=2, memory_cost=19456, parallelism=1)

def store(password: str) -> str:
    return ph.hash(password)          # random 16-byte salt generated inside

def login(stored: str, attempt: str) -> bool:
    try:
        ph.verify(stored, attempt)    # re-hashes with the stored salt and cost
    except VerifyMismatchError:
        return False
    if ph.check_needs_rehash(stored): # cost raised since this was stored?
        pass                          # re-hash attempt and save it here
    return True

a = store("123456")
c = store("123456")
print(a)
print(c)
print(a == c)                         # False: different salts
print(login(a, "123456"), login(a, "123457"))
```
*Argon2id with argon2-cffi. The stored string carries algorithm, version, m, t, p, salt and hash, which is what NIST asks for so you can migrate later. Output: two different strings, False, then True False.*

```
import bcrypt

stored = bcrypt.hashpw(b"123456", bcrypt.gensalt(rounds=12))
print(stored)                                   # $2b$12$<22-char salt><31-char hash>
print(bcrypt.checkpw(b"123456", stored))        # True
print(bcrypt.checkpw(b"123457", stored))        # False
try:
    bcrypt.hashpw(b"x" * 73, bcrypt.gensalt())  # longer than 72 bytes
except ValueError as e:
    print("rejected:", e)
```
*bcrypt in Python (bcrypt 5.x). `$2b$` is the version, 12 the cost, then 22 characters of salt and 31 of hash. Recent versions refuse inputs over 72 bytes instead of silently cutting them.*

A **pepper** is a second secret, shared by all users, kept *outside* the database: in a secrets vault or an HSM (hardware security module, a tamper-resistant device that holds keys). NIST says verifiers SHOULD add a keyed hash or encryption step with such a key, and OWASP describes two ways: mix it in before hashing, or HMAC the finished hash with it. The payoff: a database-only leak (a SQL injection, a stolen backup) gives hashes the attacker cannot test at all. The cost: rotating a pepper used either way means everyone must reset (only an encryption step, NIST's other option, can be re-encrypted under a new key), so treat it as defence in depth, never as a replacement for salt and cost.

**Upgrading later**: because the stored string records its parameters, a login can call `check_needs_rehash` and, since it has the plaintext password in hand at that moment, re-hash with stronger settings.

> **key:** Store passwords with Argon2id (or scrypt, or bcrypt for legacy), a unique salt per user, and a cost tuned as high as your login traffic allows. Record the parameters with each hash, and raise them over time.

**Predict:** Argon2id with p = 4 instead of p = 1, same m and t. Does the attacker now need 4 times the work per guess?

*Answer:* **No.** OWASP points out that p is the number of lanes the same memory is split into; raising it does not multiply the total memory or act as an iteration count. It lets a multi-core server finish one hash faster, and an attacker can run the lanes in parallel just as well. Cost comes from m and t.

**Quiz:** You raise bcrypt's cost from 10 to 12. How much more work does each password guess need?
A. 2 times
B. 12 percent more
C. 2 to the power 12 times
D. 4 times

*Answer:* D. 4 times. The cost is an exponent: work is proportional to 2^cost. Going from 10 to 12 adds two doublings, 2^2 = 4 times. The benchmark agrees: about 42 ms became about 164 ms.

**Quiz:** Why do memory-hard functions such as scrypt and Argon2id resist GPU cracking better than PBKDF2?
A. They use secret keys that GPUs cannot read
B. They produce longer outputs, which are slower to compare
C. Each guess needs a large block of RAM, and GPUs cannot cheaply give thousands of parallel cores that much memory each
D. GPUs do not support the SHA family of functions

*Answer:* C. Each guess needs a large block of RAM, and GPUs cannot cheaply give thousands of parallel cores that much memory each. GPUs win by running many cheap cores at once. When each guess needs, say, 19 MiB of memory touched in an unpredictable order, memory capacity and bandwidth become the bottleneck, and the attacker's advantage shrinks.

## Lesson 6: Password rules that work: NIST SP 800-63B

For years sites demanded "at least 8 characters, one capital, one digit, one symbol, change it every 90 days". People responded predictably: Password1!, then Password2!, then Password3!. NIST's guidance now says almost the opposite, based on studies of breached password sets. The current version is **SP 800-63B Revision 4** (2025).

What a verifier SHALL (must) or SHALL NOT do under SP 800-63B-4:

- Require at least **15 characters** when a password is the *only* factor; at least **8** when it is one part of MFA.
- Permit at least **64 characters** (SHOULD), so passphrases fit. Accept Unicode, count each code point (one Unicode character number) as one character, and normalize to NFC (Normalization Form Canonical Composition) so an accented letter typed two ways hashes the same.
- **Allow password managers** and autofill, and SHOULD allow paste.
- **No composition rules** such as "must contain a symbol".
- **No periodic changes**, but force a change on evidence of compromise.
- **No hints** visible to others, and no **knowledge-based authentication** (KBA, security questions such as "first pet").
- Verify the **whole** password: no truncation, no "enter characters 3, 5 and 8".
- Check every new password against a **blocklist** of common, expected and compromised values, and say why it was rejected.
- **Rate-limit** guessing: at most 100 consecutive failures on one account.

**Animation: Setting a new password, the NIST way**
1. Every new password takes the same path. Notice what is missing: no "needs a digit and a symbol" box, and no expiry date.
2. "Password1!" is normalized, then fails the length check for a single-factor account: 10 characters is under 15.
3. On an account that also has MFA the minimum is 8, so it passes length, but it is on every breached-password list. Rejected, with the reason shown so the user does not just add a 2.
4. "plum ladder orbit cactus": 24 characters, not on any list. It is salted, hashed with Argon2id and stored with its parameters.

```
import unicodedata

BLOCKLIST = {"Password1!", "123456789012345", "qwertyuiopasdfg"}  # tiny demo list

def check_new_password(pw: str, single_factor: bool = True) -> str:
    pw = unicodedata.normalize("NFC", pw)       # NIST: normalize before hashing
    minimum = 15 if single_factor else 8        # SP 800-63B rev 4
    if len(pw) < minimum:                       # counts code points, not bytes
        return f"too short: use at least {minimum} characters"
    if len(pw) > 64:                            # must allow at least 64
        return "too long for this demo (allow at least 64)"
    if pw in BLOCKLIST:                         # whole password, plus a breach check
        return "rejected: this password is common or breached, pick another"
    return "ok"                                 # no 'needs a symbol' rules

print(check_new_password("Password1!"))
print(check_new_password("Password1!", single_factor=False))
print(check_new_password("plum ladder orbit cactus"))
# output:
# too short: use at least 15 characters
# rejected: this password is common or breached, pick another
# ok
```
*The policy as code. A real blocklist holds many thousands of entries; NIST says it should be big enough to stop passwords an attacker would guess before hitting the rate limit, not every string ever leaked.*

Where does a breached-password list come from? Have I Been Pwned's **Pwned Passwords** service holds a large collection of real leaked passwords and lets you check one without revealing it. It uses **k-anonymity** (you reveal only a prefix shared by many possible values): you send just the first 5 hex characters of the password's SHA-1 hash, get back every suffix in the database that starts with them, and compare locally. The [API documentation](https://haveibeenpwned.com/API/v3) describes the range endpoint. SHA-1 here is only a lookup key, not password storage.

```
import hashlib, urllib.request

def times_pwned(password: str) -> int:
    h = hashlib.sha1(password.encode()).hexdigest().upper()
    prefix, suffix = h[:5], h[5:]          # only 5 hex chars leave
    url = "https://api.pwnedpasswords.com/range/" + prefix
    req = urllib.request.Request(url, headers={"User-Agent": "demo"})
    body = urllib.request.urlopen(req).read().decode()
    for line in body.splitlines():
        s, count = line.split(":")
        if s == suffix:
            return int(count)
    return 0

print(times_pwned("Password1!") > 0)                    # True
print(times_pwned("plum ladder orbit cactus 1977"))   # 0 (likely)
```
*Runs against the live API. Only 5 hex characters of the hash ever leave your server. Output: True, then 0.*

> **warn:** Forced periodic rotation makes passwords weaker, not stronger: people make the smallest possible change. CISA's advisory on Scattered Spider (a cybercriminal group that targets companies through their IT help desks, lesson 12) repeats NIST's advice to refrain from recurring password changes. Change on evidence of compromise instead.

**Quiz:** Which rule does NIST SP 800-63B-4 forbid?
A. Requiring at least one uppercase letter, one digit and one symbol
B. Checking new passwords against a list of breached passwords
C. Allowing passwords of 64 characters
D. Limiting consecutive failed login attempts

*Answer:* A. Requiring at least one uppercase letter, one digit and one symbol. Composition rules SHALL NOT be imposed, because users satisfy them in predictable ways (Password1!). Blocklists, long maximums and rate limits are all required or recommended.

**Quiz:** A user's password turns up in a newly published breach list. What does NIST say to do?
A. Nothing until the 90-day rotation comes around
B. Force a password change, because there is evidence of compromise
C. Add a security question to the account
D. Shorten the password minimum for that user

*Answer:* B. Force a password change, because there is evidence of compromise. No periodic rotation does not mean never rotate. Verifiers SHALL force a change when there is evidence the authenticator was compromised, and a breach list match is such evidence.

## Lesson 7: Online attacks: brute force, credential stuffing, password spraying

Without a stolen hash file, attackers go to the front door: the live login form or API. Every guess is now a real request the defender can see, count and slow down. OWASP's Credential Stuffing Prevention Cheat Sheet separates three shapes:

- **Brute force**: many passwords against **one** account.
- **Credential stuffing**: **username and password pairs** leaked from *another* site, tried here, betting on password reuse.
- **Password spraying**: **one** common password against **many** accounts, staying under per-account lockout limits.

A fourth shape needs no leak at all: **default credentials**, factory pairs such as admin/admin printed in manuals; the 2016 Mirai botnet spread by trying a list of 62 of them on cameras and routers. Where do the pairs come from? Old breaches, and increasingly **infostealers**: malware that copies saved browser passwords and cookies off an infected computer, sold in bulk as "logs".

**Animation: Failed logins: which source tried which account**
1. Brute force: one source hammers one account with many passwords. Easy to see and easy to stop: per-account rate limits and delays.
2. Credential stuffing: many sources, each trying a leaked pair for one or two accounts, once. No account and no IP looks busy. The tell is volume across the whole site and a low success rate.
3. Password spraying: one source, one password, every account once. Each account sees a single failure, far below any lockout. The tell is one source touching many accounts.
4. Simplified: real sprays rotate through proxy networks so even one IP looks quiet. Detection then groups by password tried, user agent, network operator (ASN) and time instead of by IP.

Spraying works because of arithmetic. In the LinkedIn data, 1,135,936 accounts used 123456, roughly 1 in 147 of the 167 million records reported. If a site's users looked like that, spraying just "123456" across 10,000 accounts would expect about 68 hits, while every account recorded exactly one failure. Per-account lockout never fires. NIST's limit of 100 consecutive failures per account is a ceiling on brute force, not a defence against spraying.

Lockout also cuts both ways: an attacker who can lock any account can lock *everyone* out. NIST suggests delays that grow as failures pile up (for example 30 seconds up to an hour) and risk checks rather than hard lockouts alone.

**Real case: Snowflake customers, 2024.** Mandiant tracked a group it named UNC5537 (UNC is Mandiant's label for an uncategorized group, one not yet tied to a known actor) that logged in to Snowflake cloud data-warehouse accounts of about 165 notified organisations using stolen credentials. Most came from infostealer infections, some dating back to 2020, in several cases on contractors' laptops also used for gaming and pirated software. At least 79.7% of the accounts used had prior credential exposure. The affected accounts did not require MFA, many credentials had not been rotated for up to four years, and there were no network allow lists. Nothing was hacked in the software sense: valid passwords simply worked.

**Real case: Colonial Pipeline, 2021.** CEO Joseph Blount told the US Senate that the company believed the attacker used a legacy VPN (virtual private network) profile [that was not intended to be in use](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-Blount-2021-06-08.pdf). At the hearing Blount said that legacy VPN profile [had only single-factor authentication](https://www.cybersecuritydive.com/news/colonial-Joseph-Blount-ransomware-legacy-vpn/601523/), and Mandiant's Charles Carmakal told [Bloomberg](https://www.bloomberg.com/news/articles/2021-06-04/hackers-breached-colonial-pipeline-using-compromised-password) investigators suspect the password came from a leak; how it was obtained may never be known. The ransomware attack that followed led Colonial to shut the pipeline down.

```
from collections import defaultdict

# (source_ip, username, success) from the login log, one time window
log = [("203.0.113.5", "ana", False), ("203.0.113.5", "ana", False),
       ("203.0.113.5", "ana", False), ("203.0.113.5", "ana", False),
       ("198.51.100.7", "ana", False), ("198.51.100.7", "ben", False),
       ("198.51.100.7", "cy", False), ("198.51.100.7", "dee", False),
       ("198.51.100.7", "eve", True)]

fails_per_user = defaultdict(int)
users_per_ip = defaultdict(set)
for ip, user, ok in log:
    users_per_ip[ip].add(user)
    if not ok:
        fails_per_user[user] += 1

for user, n in fails_per_user.items():
    if n >= 4:
        print("brute force?", user, n, "failures")
for ip, names in users_per_ip.items():
    if len(names) >= 5:
        print("spraying or stuffing?", ip, len(names), "accounts")
# output:
# brute force? ana 5 failures
# spraying or stuffing? 198.51.100.7 5 accounts
```
*Two detection rules over a login log: failures per account (brute force) and distinct accounts per source (spraying). Production rules also use time windows, success ratios and grouping beyond IP.*

**Defender view.**

- *Prevent*: MFA (OWASP calls it by far the best defence here), blocklist and breached-password checks at signup and login, rate limits with growing delays, bot defences such as CAPTCHA (Completely Automated Public Turing test to tell Computers and Humans Apart) on risky attempts, and generic error messages so the form does not reveal which usernames exist ("Invalid username or password", same status code, same timing).
- *Detect*: failures per account; distinct accounts per IP, per **ASN** (autonomous system number, the ID of the network operator an IP belongs to) and per device fingerprint; site-wide failure ratio spikes; logins from hosting providers and anonymising proxies; successful logins right after many failures.
- *Respond*: force resets for accounts that logged in during the attack, notify users, block or challenge the sources, and check whether passwords also work elsewhere in your organisation.

> **key:** Brute force is one account, many passwords. Credential stuffing is many leaked pairs. Spraying is one password, many accounts. MFA and breached-password checks defeat all three, as long as the second factor itself cannot be phished or worn down (lessons 11 to 13); detection needs counts across accounts, not just per account.

**Quiz:** Your logs show 9,000 accounts each with exactly one failed login in an hour, all with the same password string, from 300 different IPs. What is this and which control would most directly have stopped it?
A. Brute force; lock each account after 3 failures
B. Credential stuffing; force everyone to rotate passwords monthly
C. A DDoS (distributed denial of service) attack; add more servers
D. Password spraying; MFA plus rejecting common passwords at signup

*Answer:* D. Password spraying; MFA plus rejecting common passwords at signup. One password across many accounts is spraying. Per-account lockout never triggers at one failure each. Blocking common passwords removes the targets, and MFA makes a correct guess insufficient.

**Quiz:** A login page says "No account with that email" for unknown users and "Wrong password" for known ones. Why does this matter to credential stuffing?
A. It leaks which emails have accounts, letting attackers filter their lists and focus guesses
B. It doesn't: attackers already know the emails from the breach
C. It makes the password hashes easier to crack offline
D. It disables rate limiting

*Answer:* A. It leaks which emails have accounts, letting attackers filter their lists and focus guesses. Different messages (or status codes, or timings) enable user enumeration. OWASP says to answer generically so the form gives away nothing about which accounts exist.

## Lesson 8: After login: session tokens, fixation, expiry and logout

HTTP, the web's protocol, is stateless: every request stands alone. So after you prove who you are once, the server hands your browser a **session secret** (usually a random token in a **cookie**: a small named value the server asks the browser to store and send back automatically with every later request to that site), and every later request carries it. NIST defines a session as an interaction that begins with an authentication event and is bound by that secret.

That token is a **bearer token**: whoever bears it *is* you, no password needed. So everything that protects the password must also protect the token: how it is generated, sent, stored, expired and destroyed.

**Generation.** NIST requires session secrets from an approved random bit generator with at least 64 bits; OWASP agrees on 64 bits of entropy and suggests 128 or more if you build your own, from a CSPRNG (cryptographically secure pseudo-random number generator; in Python, the `secrets` module). Never derive tokens from user IDs, timestamps or `random`. OWASP's arithmetic for why 64 bits is enough:

$$
\frac{2^{64}}{10^{5}\ \text{sessions} \times 10^{4}\ \text{guesses/s}} \approx 1.8\times 10^{10}\ \text{s} \approx 585\ \text{years}
$$
*Time to sweep the token space at 10,000 guesses per second while 100,000 valid sessions exist.*

```
Set-Cookie: __Host-sid=Vb3Kq...43 random chars...; Secure; HttpOnly; SameSite=Lax; Path=/
```
*NIST's list: Secure (sent over HTTPS only), HttpOnly (page scripts cannot read it, so script injected into the page cannot steal it), SameSite=Lax or Strict (not sent on most requests started by other sites), __Host- with Path=/ (bound to this exact host), and only an opaque ID inside.*

**Session fixation** is the classic generation bug. Some frameworks are *permissive*: they accept any session ID the browser presents and attach it to a new session. An attacker obtains or invents an ID, gets the victim's browser to use it (for example through a link carrying the ID in the URL, or a cookie set from a sibling subdomain), and waits. The victim logs in, the server marks that same ID as authenticated, and the attacker, who already knows the ID, is now logged in too.

The fix from OWASP: **issue a brand-new session ID at every privilege change**, above all at login, and ignore IDs arriving by other channels such as URL parameters.

**Animation: Session fixation, and the one-line fix**
1. The attacker visits the site and receives an ordinary, unauthenticated session ID: abc123.
2. The attacker gets the victim's browser to use sid=abc123, here with a link that carries the ID.
3. The victim logs in normally. A vulnerable server keeps the same ID and marks it authenticated.
4. The attacker sends abc123 and is treated as Ana. They never saw a password or a code.
5. Fixed server: at login it discards abc123 and issues a fresh random ID. The attacker's copy now points at nothing.

**Expiry.** Two clocks, both enforced on the server (a client-side timer can be edited):

- **Idle (inactivity) timeout**: end the session after a period with no requests.
- **Absolute timeout**: end it a fixed time after login, however active it is. This caps how long a stolen token is useful, because an attacker can keep an idle timer alive by making requests.

NIST's limits depend on the AAL (authenticator assurance level, NIST's 1 to 3 strength scale): at AAL2, reauthenticate at least every 24 hours, with an inactivity timeout of no more than 1 hour; at AAL3, 12 hours and 15 minutes.

**Animation: Idle and absolute timeouts at AAL2 and AAL3**
1. The user is active for 2 hours, then walks away. AAL2 ends the session 1 hour after the last request; AAL3 after 15 minutes.
2. Now the session is used non-stop, as a stolen token kept alive by a script would be. The idle timer never fires.
3. The absolute timeout still forces reauthentication: 24 hours at AAL2, 12 at AAL3. Past that, the token is worthless even to an attacker who keeps it busy.

```
import hashlib, hmac, secrets, time

SESSIONS = {}        # sha256(token) -> record  (server side)
IDLE, ABSOLUTE = 15 * 60, 12 * 3600    # AAL3 limits

def _key(token: str) -> str:
    return hashlib.sha256(token.encode()).hexdigest()

def new_session(user=None) -> str:
    token = secrets.token_urlsafe(32)          # 256 random bits
    now = time.time()
    SESSIONS[_key(token)] = {"user": user, "born": now, "seen": now}
    return token                               # goes in the cookie only

def login(old_token: str, user: str) -> str:
    SESSIONS.pop(_key(old_token), None)        # kill the pre-login id
    return new_session(user)                   # fresh id: no fixation

def lookup(token: str):
    rec = SESSIONS.get(_key(token))
    now = time.time()
    if not rec or now - rec["seen"] > IDLE or now - rec["born"] > ABSOLUTE:
        SESSIONS.pop(_key(token), None)
        return None
    rec["seen"] = now
    return rec["user"]

def logout(token: str):
    SESSIONS.pop(_key(token), None)            # server forgets it

anon = new_session()                 # attacker could have planted this one
tok = login(anon, "ana")
print(lookup(anon), lookup(tok))     # None ana
logout(tok)
print(lookup(tok))                   # None
```
*A minimal server-side session store: random 256-bit tokens, only their SHA-256 stored (so a read-only leak of the store does not hand out live sessions, as OWASP suggests), a fresh ID at login, both timeouts, and real server-side logout. Output: None ana, then None.*

**Logout** must destroy the session on the server (a stateless signed token such as a JSON Web Token cannot be destroyed, so keep it short-lived and keep a server-side revocation list). Deleting the cookie in the browser does nothing to a copy an attacker already stole, and OWASP warns not to rely on closing the browser either, since session restore can keep cookies alive.

**Remember me** is a long-lived token that skips the password next time. NIST says such cookies SHALL NOT be used *instead of* authentication except as allowed for reauthentication, and OWASP treats remembered devices as a risk signal, not a credential. If you offer it: a separate random token, stored only as a hash, rotated on each use, revocable from an account page, and never enough on its own to change the password, email or MFA settings.

Today's biggest session threat is theft rather than guessing: infostealers copy cookies straight out of the browser. NIST mentions **device-bound session credentials**, an emerging approach where the session is tied to a key the device holds, so a copied cookie alone stops working.

> **key:** A session token is a password with an expiry date. Make it random (64+ bits), send it only as a Secure, HttpOnly, SameSite cookie, replace it at login, expire it on the server, and destroy it on the server at logout.

**Quiz:** Which change fixes session fixation?
A. Making session IDs longer
B. Setting the HttpOnly flag on the cookie
C. Issuing a new session ID when the user logs in
D. Adding an idle timeout of 15 minutes

*Answer:* C. Issuing a new session ID when the user logs in. Fixation works because the ID chosen before login stays valid after it. Regenerating the ID at login means the attacker's known ID never becomes authenticated. Longer IDs, HttpOnly and timeouts help against other attacks but not this one.

**Quiz:** An attacker steals a session cookie and runs a script that makes a request every minute. Which control limits how long the stolen session works?
A. Idle timeout
B. The SameSite attribute
C. Clearing the cookie when the victim closes the browser
D. Absolute timeout

*Answer:* D. Absolute timeout. Constant activity keeps the idle timer reset forever. Only an absolute timeout ends the session a fixed time after login regardless of activity. Clearing the victim's copy does nothing to the attacker's copy.

## Lesson 9: Account recovery: the side door around every lock

Every strong lock needs a way in for people who lose their key. That way in is also a way in for attackers. NIST puts it bluntly: the weak point in many authentication systems is what happens when someone loses an authenticator, because cost pressure pushes toward cheap, less secure backup methods, and human-assisted recovery invites social engineering.

A perfect password policy and MFA mean little if "I forgot my password" hands the account to whoever controls an email inbox, a phone number, or a convincing voice on the phone.

Common recovery methods, from weaker to stronger:

- **Security questions** (KBA). Answers are often public or guessable from social media. NIST does not list them as a recovery method at all (and bans prompting for them when passwords are chosen); OWASP says they should never be the only check.
- **Codes by SMS or voice.** Only as safe as the phone number (lesson 11). NIST says issued codes by text or voice expire in at most 10 minutes.
- **Email link.** Only as safe as the inbox. NIST caps emailed recovery codes at 24 hours.
- **Saved recovery codes** printed at enrolment: at least 64 random bits, stored hashed, single use, and NIST says a new one is issued after each use.
- **A second registered authenticator**, such as a backup security key: the strongest, because recovery then needs something only the owner holds.

What goes wrong in the email-link flow, per OWASP's Forgot Password Cheat Sheet:

- **User enumeration**: "we sent a link" for real accounts but "no such user" for others, or a slower reply when an email is really sent. Reply identically, in the same time.
- **Weak tokens**: guessable, long-lived, or reusable. Use a CSPRNG, make it single use, expire it, rate-limit attempts.
- **Host header injection**: every HTTP request carries a Host header naming the site asked for, and a sender can put anything there. If the reset link is built from it, an attacker requesting a reset for the victim gets the emailed link pointing at the *attacker's* domain. Hard-code the base URL.
- **Referrer leakage**: browsers tell a site which page sent them, in the Referer header (a historic misspelling). If the reset page loads a third-party resource, the URL with its token leaks. Send `Referrer-Policy: no-referrer`.
- **Unfinished cleanup**: after a reset, end all sessions and outstanding links, or an attacker already inside stays inside.

**Animation: A password reset done right**
1. The user asks for a reset. The app answers with the same sentence whether or not the address exists.
2. For a real account it makes a 256-bit random token, stores only its hash with a 15-minute expiry, and emails a link on a fixed host.
3. The user opens the link. The token is looked up by hash, checked for expiry, and deleted at once so it can never be used twice.
4. The new password passes the normal policy. Every existing session is ended, the user is notified, and they log in normally.

```
import hashlib, secrets, time

RESETS = {}   # sha256(token) -> (user, expires)

def start_reset(email: str, users: dict) -> str:
    user = users.get(email)
    if user:                                   # only real accounts get mail
        token = secrets.token_urlsafe(32)
        key = hashlib.sha256(token.encode()).hexdigest()
        RESETS[key] = (user, time.time() + 15 * 60)
        link = "https://app.example.com/reset?t=" + token  # fixed host
        print("email to", email, link[:32] + "...")
    return "If that address has an account, we sent a link."  # same reply

def finish_reset(token: str):
    key = hashlib.sha256(token.encode()).hexdigest()
    user, expires = RESETS.pop(key, (None, 0))   # single use
    if user is None or time.time() > expires:
        return None
    return user      # caller sets new password, ends ALL sessions

users = {"ana@example.com": "ana"}
print(start_reset("ana@example.com", users))
print(start_reset("nobody@example.com", users))
# output:
# email to ana@example.com https://app.example.com/reset?t=...
# If that address has an account, we sent a link.
# If that address has an account, we sent a link.
```
*Same reply for real and unknown addresses; in production, send the email from a background job so the response time is the same too. The token is stored hashed, expires, and is consumed on first use.*

**Human recovery** is the hardest case. When a person calls the help desk saying they lost their phone, the agent must decide whether this is the employee or someone pretending. Lesson 12 shows how one criminal group made a career of exactly that call. Recovery must be at least as strong as the login it replaces, or it becomes the login.

**Defender view.** *Prevent*: strong recovery methods, single-use expiring tokens, identical responses. *Detect*: alert on reset requests at volume, resets followed by new MFA enrolment, and recovery from unusual locations. *Respond*: notify the user through an existing channel whenever an MFA method changes (OWASP), and likewise for password, email and phone changes, so a takeover is noticed in minutes.

> **warn:** The account is only as secure as the easiest way to reset it. If a lost-password flow needs only an email or a phone number, those become the real password.

**Quiz:** A reset endpoint replies in 40 ms for unknown emails and 900 ms for known ones (it sends mail inline). Which weakness is this?
A. Host header injection
B. User enumeration through timing
C. Session fixation
D. Referrer leakage

*Answer:* B. User enumeration through timing. Even with identical wording, the time difference tells an attacker which addresses have accounts. OWASP asks for consistent response times, for example by sending the email asynchronously.

**Quiz:** Which of these should not be offered as a way to recover an account, according to NIST's guidance?
A. Saved single-use recovery codes
B. A second registered security key
C. Security questions such as "What was your first car?"
D. Recovery codes sent to a verified email address

*Answer:* C. Security questions such as "What was your first car?". SP 800-63B-4 lists four recovery classes (saved recovery codes, issued recovery codes, recovery contacts, repeated identity proofing) and security questions are none of them. NIST also bans prompting for KBA when passwords are chosen, and SP 800-63A-4 says KBV SHALL NOT be used for identity verification.

## Lesson 10: Kinds of MFA, and the maths inside a TOTP code

A second factor means a stolen password alone is not enough. The common kinds:

- **SMS or voice codes**: the site sends a one-time code to your phone number. NIST classes delivery over the PSTN (public switched telephone network, the ordinary phone system) as a **restricted** authenticator: allowed only with risk assessment and an alternative offered.
- **TOTP apps**: an authenticator app computes a fresh 6-digit code every 30 seconds from a shared secret. No network needed.
- **Push approval**: the identity provider (the service that runs the company's login, lesson 14) sends "Is this you? Approve / Deny" to an app on your phone.
- **Hardware security keys and passkeys**: a cryptographic key that signs a challenge, bound to the website's name (lesson 13).

This lesson opens the TOTP box, because the maths is short and it shows exactly what a code does and does not prove.

**OTP** means one-time password. **HOTP** (HMAC-based One-Time Password, RFC 4226, 2005) computes a code from a shared secret key K and a counter C. HMAC (hash-based message authentication code) is the keyed hash from the prerequisite course: only someone with K can compute it. **TOTP** (Time-based One-Time Password, RFC 6238, 2011) is HOTP where the counter is simply the current time divided into 30-second steps, so phone and server agree on C without talking.

At enrolment the server generates K (RFC 4226 requires at least 128 bits and recommends 160) and shows it as a QR code; the app stores it. From then on both sides can compute the same code independently.

$$
T = \left\lfloor \frac{t_{\text{unix}} - T_0}{X} \right\rfloor \qquad \text{code} = \big(\text{DT}(\text{HMAC-SHA-1}(K, T)) \bmod 10^{6}\big)
$$
*X is the step (default 30 s), T0 the start time (default 0). DT is dynamic truncation: pick 4 bytes of the 20-byte HMAC at an offset given by the last byte, clear the top bit, read a 31-bit number.*

**Animation: Computing a TOTP code at Unix time 59**
1. The RFC's test secret, and the current time: 59 seconds after 1 January 1970.
2. 59 // 30 = 1: we are in time step 1. It becomes the 8-byte big-endian (most significant byte first) counter.
3. HMAC-SHA-1 of the counter under the key: 20 bytes. Only someone holding the key could produce these.
4. Dynamic truncation: the last byte is 0xab; its low 4 bits are 0xb = 11, so read 4 bytes starting at byte 11.
5. Clear the top bit (0xc1 becomes 0x41) so every platform reads the same unsigned number: 1094287082. This matches RFC 4226's table.
6. Keep the last 6 decimal digits. The code for this 30-second window is 287082; the RFC's 8-digit test vector, 94287082, ends the same way.

```
import hmac, hashlib, struct, time

def hotp(key: bytes, counter: int, digits: int = 6) -> str:
    msg = struct.pack(">Q", counter)              # 8-byte big-endian counter
    mac = hmac.new(key, msg, hashlib.sha1).digest()  # 20 bytes
    offset = mac[-1] & 0x0F                       # low 4 bits of last byte
    chunk = mac[offset:offset + 4]
    code = int.from_bytes(chunk, "big") & 0x7FFFFFFF  # drop the sign bit
    return str(code % 10**digits).zfill(digits)

def totp(key: bytes, unix_time: float, step: int = 30, digits: int = 6) -> str:
    return hotp(key, int(unix_time // step), digits)

def verify(key: bytes, submitted: str, now: float) -> bool:
    # accept the current step and one step either side (clock drift)
    for drift in (-1, 0, 1):
        expected = totp(key, now + drift * 30)
        if hmac.compare_digest(expected, submitted):
            return True
    return False

key = b"12345678901234567890"                  # RFC 6238 test secret
print(totp(key, 59, digits=8))                  # RFC vector: 94287082
print(totp(key, 1111111109, digits=8))          # RFC vector: 07081804
print(totp(key, 59))                            # 6 digits: 287082
print(verify(key, "287082", 59 + 30))           # one step later: True
# output:
# 94287082
# 07081804
# 287082
# True
```
*A complete TOTP in the standard library, checked against two RFC 6238 test vectors. The verifier accepts one step either side for clock drift and compares in constant time. A real verifier must also store the last accepted step so a used code is refused (RFC 6238).*

Three details matter for security:

- **Replay**: RFC 6238 says the verifier MUST NOT accept the same code twice once it has been used. Remember the last accepted step per user.
- **Guessing**: a 6-digit code has $10^6$ values. With three windows accepted, a random guess wins with probability $3/10^6$; NIST's cap of 100 failed attempts limits an online guesser to about $100 \times 3 / 10^6 = 0.03\%$. Without rate limiting, 6 digits fall quickly.
- **The server holds the secret**: unlike a password hash, K must be stored so the server can recompute codes. Protect it like a key.

**Constant-time comparison** is the last detail in the code. A naive `==` on strings stops at the first wrong character, so it returns slightly faster the earlier the mismatch. Measured over many tries, that difference can leak a secret one character at a time. Python's [`hmac.compare_digest`](https://docs.python.org/3/library/hmac.html) avoids content-based short-circuiting.

```
import hmac

def naive_equal(a: bytes, b: bytes) -> bool:
    if len(a) != len(b):
        return False
    for x, y in zip(a, b):
        if x != y:
            return False      # exits at the FIRST wrong byte
    return True

secret = b"7c4a8d09ca3762af"
print(naive_equal(secret, b"0000000000000000"))  # stops after 1 byte
print(naive_equal(secret, b"7c4a8d0900000000"))  # stops after 9 bytes
print(hmac.compare_digest(secret, b"7c4a8d0900000000"))  # same work either way
# output (one per line): False, False, False
# The first call does 1 comparison, the second 9; compare_digest's work does not depend on where the bytes differ.
```
*The early-exit loop is what makes a timing attack possible. Use hmac.compare_digest (or your library's verify function) for any secret: tokens, MACs, codes.*

> **key:** A TOTP code proves you hold the shared secret right now. It does not prove which website you are typing it into: anyone who sees the code within its 30-second window can use it once. Lesson 12 exploits exactly that gap.

**Quiz:** In dynamic truncation, the last HMAC byte is 0x5a. Where do the 4 bytes of the code come from?
A. Bytes 10 to 13, because the low 4 bits of 0x5a are 0xa = 10
B. Bytes 0 to 3
C. Bytes 5 to 8, because 0x5 is the high nibble
D. Bytes 16 to 19, the last four

*Answer:* A. Bytes 10 to 13, because the low 4 bits of 0x5a are 0xa = 10. The offset is the low 4 bits of the last byte: 0x5a AND 0x0f = 0xa = 10. This is the worked example in RFC 4226, which reads 0x50ef7f19 from byte 10 and produces 872921.

**Quiz:** A login accepts 6-digit TOTP codes, allows one step of drift either way, and has no limit on failed attempts. What is the main risk?
A. The HMAC can be reversed to reveal the secret
B. An attacker who has the password can keep guessing codes; with 3 valid codes out of a million, unlimited tries succeed quickly
C. Clock drift will lock out legitimate users
D. The QR code can be decoded from the network

*Answer:* B. An attacker who has the password can keep guessing codes; with 3 valid codes out of a million, unlimited tries succeed quickly. Each guess wins with probability 3 in a million, so the defence depends on limiting tries. NIST requires rate limiting for short codes; 100 attempts gives an attacker about a 0.03% chance.

## Lesson 11: Wearing MFA down: SIM swaps, push fatigue and Uber 2022

Attackers rarely break MFA's maths. They go around it by attacking the *channel* the second factor travels over, or the *person* who has to approve it. Two techniques show both sides: taking over a phone number, and flooding someone with approval prompts until they press yes.

CISA (the US Cybersecurity and Infrastructure Security Agency) ranks MFA forms from strongest to weakest by exactly these weaknesses; the matrix below follows its table. **Phishing** is tricking someone, usually with a fake message or look-alike website, into handing over a secret. In the table, FIDO/WebAuthn means security keys and passkeys (lesson 13), a PKI (public key infrastructure) smart card holds a private key backed by a certificate, and number matching makes the user type a number shown on the login screen into the push app.

**Animation: Which MFA form falls to which attack (CISA's ranking)**
1. 1 means vulnerable (CISA's table; plain push is also relayable, as Twitter 2020 shows). Only the top two, phishing-resistant MFA, resist all three. CISA calls them the gold standard.
2. SMS and voice codes fall to SIM swaps and SS7 interception (Signaling System No. 7, the phone network's signalling protocol) as well as phishing. NIST classes them as restricted.
3. Plain push approval is the only form vulnerable to push bombing: the user just has to press Approve once.
4. Every code the user types or approves can be relayed by a real-time phishing site (lesson 12). Only the top two bind the login to the real site.

**SIM swap.** A SIM (subscriber identity module) is the chip, or eSIM profile, that ties a phone number to a device. A SIM swap moves the number to a new SIM, which carriers do routinely for lost phones. CISA describes the fraudulent version as social engineering: the attacker convinces the carrier to move the victim's number to a SIM the attacker controls, and from then on every SMS code goes to the attacker.

The US Cyber Safety Review Board's report on Lapsus$, a loosely organised hacking and extortion group, found it hijacked accounts of telecom employees and contractors, used the carriers' own customer-management tools to perform SIM swaps, then took over online accounts through sign-in and recovery flows that sent one-time links or codes by SMS or voice. NIST tells verifiers to consider risk signals such as device swap, SIM change and number porting before sending a code by phone.

**Push fatigue** (CISA also calls it push bombing). The attacker already has the password. Each login attempt sends the real user a push prompt. The user denies, again and again, at night, while trying to work, until one tap on Approve, by mistake or to make it stop, lets the attacker in.

**Real case: Uber, September 2022.** Uber's [security update](https://web.archive.org/web/2022/https://www.uber.com/newsroom/security-update/) said an external contractor's corporate password was likely bought on the dark web (sites reachable only through anonymity networks such as Tor) after malware infected the contractor's personal device. The attacker repeatedly tried to log in; each attempt sent a two-factor approval request, which initially blocked access, until the contractor accepted one. From there the attacker reached other employee accounts with elevated permissions to tools including G-Suite (Google's email and office suite) and Slack (a team chat service), and posted a message to a company-wide Slack channel. Uber attributed the attack to a group affiliated with Lapsus$.

**Animation: Uber 2022: from a bought password to an approved push**
1. The attacker holds a valid password, likely bought after malware on the contractor's personal device exposed it. MFA blocks the first try.
2. The attacker simply tries again and again. Each attempt is another prompt on the contractor's phone.
3. Eventually the contractor accepts one prompt. Plain push asks only yes or no, so one tap is enough.
4. With number matching the phone asks for the short number shown on the login screen. The contractor cannot see the attacker's screen, so a reflexive tap no longer works.

```
# Each event: (minute, user, result) from the identity provider's MFA log
events = [(0, "sam", "denied"), (1, "sam", "denied"), (2, "sam", "timeout"),
          (3, "sam", "denied"), (5, "sam", "denied"), (9, "sam", "approved"),
          (4, "kim", "approved")]

WINDOW, LIMIT = 10, 3     # more than 3 unanswered pushes in 10 minutes

def push_bombing(events, user):
    bad = [m for m, u, r in events if u == user and r != "approved"]
    for m in bad:
        burst = [x for x in bad if m <= x < m + WINDOW]
        if len(burst) > LIMIT:
            return f"ALERT {user}: {len(burst)} unanswered pushes from minute {m}"
    return f"ok {user}"

print(push_bombing(events, "sam"))  # alert, and the approval at minute 9 is suspect
print(push_bombing(events, "kim"))
# output:
# ALERT sam: 5 unanswered pushes from minute 0
# ok kim
```
*A push-bombing detector over the identity provider's MFA log. An approval that follows a burst of denials is exactly what to page a human about.*

**Defender view.**

- *Prevent*: move high-value users to phishing-resistant MFA (FIDO/WebAuthn or PKI smart cards). Where push stays, turn on **number matching**, which CISA recommends specifically against push fatigue, and cap how many prompts an account can receive. Move away from SMS; where it remains, ask carriers for port-out protection and check SIM-change signals before sending codes.
- *Detect*: bursts of denied or unanswered pushes, an approval right after a burst, logins from a new device immediately after approval, phone-number changes on accounts.
- *Respond*: treat a burst plus approval as a compromise: revoke the session, reset the password (it is known to the attacker), contact the user through a separate channel.

> **key:** MFA is only as strong as its weakest step. SMS inherits the phone network's weaknesses; plain push inherits human fatigue. Number matching helps against fatigue, though not against a real-time phishing proxy, which simply shows the victim the number; phishing-resistant MFA removes the whole class.

**Quiz:** An employee gets 20 "Approve sign-in?" prompts at 2 a.m. that they did not start, and taps Approve on one. What is the most likely explanation?
A. Nothing: the employee was probably logging in themselves
B. Their phone has been SIM swapped
C. Their TOTP secret has leaked
D. Their password is known to someone else, who is now logged in

*Answer:* D. Their password is known to someone else, who is now logged in. In a password-plus-push login the prompt only follows a correct password, so a burst the user did not start points to someone else holding it, and the approval just gave that person a session. Treat it as a compromise. (Some identity providers also offer passwordless push, where a username alone triggers the prompt.)

**Quiz:** Which control does CISA recommend specifically to blunt push fatigue when you cannot yet deploy phishing-resistant MFA?
A. Number matching in the push app
B. Switching to SMS codes
C. Requiring longer passwords
D. Shorter session lifetimes

*Answer:* A. Number matching in the push app. Number matching makes the user type the number shown on the login screen, so blind approval fails. SMS would trade push fatigue for SIM swap risk; the other options do not address the prompt flood.

## Lesson 12: Real-time phishing proxies and help-desk social engineering

A one-time code proves you hold a secret *now*, but not *where* you are typing it. A **real-time phishing** attack exploits exactly that. The victim is lured to a look-alike login page. Whatever they type, password and code, the attacker's system instantly replays to the real site. The real site sees a correct password and a fresh, valid code, and lets the attacker in.

OWASP describes the industrial version: **reverse-proxy phishing frameworks**, with names such as Evilginx, Modlishka and Muraena, which sit between the victim and the real site and relay every page both ways. The victim sees the genuine site's content, completes MFA normally, and the proxy keeps the resulting **session cookie**, so the attacker never needs the code again.

**Animation: A real-time phishing relay defeats a code**
1. A call or message sends the victim to a page on a similar domain. It looks identical because it is the real page, relayed.
2. The victim enters username and password. The proxy forwards them to the real site at once.
3. The real site asks for MFA. The prompt or code request reaches the victim, who completes it, since they believe they are logging in.
4. The real site issues a session cookie to the proxy. The attacker now has an authenticated session; the code's 30-second life no longer matters.

**Real case: Twitter, July 2020.** The New York State Department of Financial Services (NYDFS) investigated. On 14 July, attackers phoned several employees of Twitter (renamed X in 2023) claiming to be from the IT help desk, about VPN problems that were common after the move to remote work. They steered employees to a phishing site identical to Twitter's VPN login on a similarly named domain. As an employee typed credentials, the attackers entered them into the real site, which generated an MFA prompt that some employees approved.

The first account lacked access to the account-management tools, so the attackers used it to read internal pages, then targeted employees who had that access. Overall 130 Twitter accounts were compromised, 45 were used to tweet a bitcoin scam, and more than 118,000 US dollars was stolen. NIST's rule explains why MFA did not stop it: any authenticator where the user types or relays an output is not phishing-resistant, because the output is not bound to the session it is used in.

**Help-desk social engineering** skips the technology altogether. **Vishing** (voice phishing) means calling someone and talking them into it. CISA and the FBI's advisory AA23-320A on Scattered Spider, a cybercriminal group that targets large companies and their IT help desks (Mandiant tracks it as UNC3944), describes the method: research the employee through social media, open sources and commercial intelligence tools, call the IT help desk posing as that employee, often over several calls to learn the procedure first, and convince staff to **reset the password and move the MFA enrolment to a device the attacker controls**. With the identity provider account taken over, every connected application follows.

**Real case: MGM Resorts, September 2023.** [A Financial Times report republished by Ars Technica](https://arstechnica.com/security/2023/09/a-phone-call-to-helpdesk-was-likely-all-it-took-to-hack-mgm/) said, citing two people familiar with the situation, that Scattered Spider was the likely culprit and that the group phones employees and help desks for login credentials. Containing the attack disrupted the casinos: slot machines stopped working and thousands of hotel key cards failed. The exact first call has not been officially published, so treat the specifics as reported, not confirmed.

```
# Identity log events: (hour, user, event)
log = [(9.0, "lee", "helpdesk_password_reset"),
       (9.1, "lee", "mfa_device_added"),
       (9.2, "lee", "login_new_device"),
       (14.0, "ana", "login_new_device")]

RISKY = ["helpdesk_password_reset", "mfa_device_added", "login_new_device"]

def recovery_then_login(log, user, within=1.0):
    seen = {}
    for hour, u, ev in sorted(log):
        if u == user and ev in RISKY:
            seen.setdefault(ev, hour)
    if all(e in seen for e in RISKY):
        span = max(seen.values()) - min(seen.values())
        if span <= within:
            return f"ALERT {user}: reset, new MFA and new device in {span:.1f} h"
    return f"ok {user}"

print(recovery_then_login(log, "lee"))
print(recovery_then_login(log, "ana"))
# output:
# ALERT lee: reset, new MFA and new device in 0.2 h
# ok ana
```
*The help-desk takeover leaves a clear pattern in identity logs: an assisted password reset, a newly enrolled MFA device and a login from a new device, all within minutes.*

**Defender view.**

- *Prevent real-time phishing*: phishing-resistant MFA (next lesson) is the only complete fix, because the browser will not produce a valid login for the wrong domain. Watch for look-alike domain registrations such as yourcompany-helpdesk.com, which Mandiant recommends monitoring.
- *Prevent help-desk takeover*: Mandiant's hardening guide for this group asks for positive identity verification before any password or MFA change, such as on-camera or in-person checks, at least for privileged accounts; call back on a registered number or confirm through known corporate email; and do not rely on public personal data such as date of birth or the last four digits of a social security number, which this group often has.
- *Detect*: impossible travel or new ASN right after login (OWASP), MFA method changes, a reset followed quickly by new enrolment and a new device, sessions used from two places at once.
- *Respond*: revoke all sessions and refresh tokens (tokens that renew sessions), remove the attacker's MFA devices, reset credentials, tell the real user out of band.

> **warn:** Training people to spot fake pages helps, but NIST defines phishing resistance as working *without relying on the user's vigilance*. The Twitter employees were busy, remote, and called by someone who knew personal details about them.

**Quiz:** Why did MFA not stop the Twitter 2020 attackers?
A. Twitter did not use MFA at the time
B. The attackers cracked Twitter's password hashes offline
C. The attackers relayed the employee's credentials to the real site in real time, and the employee approved the resulting MFA prompt
D. The attackers guessed the 6-digit codes

*Answer:* C. The attackers relayed the employee's credentials to the real site in real time, and the employee approved the resulting MFA prompt. The NYDFS report describes a live relay: credentials typed into a look-alike VPN page were entered into the real site at once, and the real MFA prompt was approved by the employee. A typed or approved factor is not bound to the site.

**Quiz:** A caller to your help desk knows an employee's ID, manager's name and last four digits of their social security number, and asks to move MFA to a new phone. Which response best follows the guidance for this threat?
A. Approve it: the caller knew three private facts
B. Verify identity on camera or by calling back a registered number, with the strictest checks for privileged accounts
C. Approve it, then email the employee afterwards
D. Reset the password but leave MFA unchanged

*Answer:* B. Verify identity on camera or by calling back a registered number, with the strictest checks for privileged accounts. Mandiant's guidance warns that this group often already has data like date of birth and the last four digits of a social security number, so such facts prove nothing. It asks for positive identity verification, such as on-camera checks or a call-back to a registered number, before any MFA or password change.

## Lesson 13: Passkeys and WebAuthn: why phishing stops working

Every attack so far needed the victim to hand over something reusable: a password, a code, an approval. Public-key cryptography from the prerequisite course removes that. The user's device holds a **private key** that never leaves it; the website stores only the matching **public key**. To log in, the site sends a random challenge and the device **signs** it. A stolen public key is useless, and a signature is useful only for the one challenge it answered.

The standard is **WebAuthn** (Web Authentication: An API for accessing Public Key Credentials), a W3C (World Wide Web Consortium) Recommendation, part of the FIDO2 family from the FIDO Alliance (FIDO stands for Fast IDentity Online). A **passkey** is the common name for a WebAuthn *discoverable credential*: one the authenticator can find by itself, so no username is needed. Synced passkeys are copied across a user's devices by their platform; device-bound passkeys stay on one device, such as a hardware security key.

The trick that defeats phishing is **scoping**. Every credential is created for one **RP ID** (relying party identifier, the site's domain, such as bank.example). A page's **origin** is its scheme, host and port, such as https://bank.example. When a page asks to use a credential, the *browser*, not the page, checks that the RP ID equals the page's domain or is a registrable suffix of it (login.bank.example may use bank.example; bank-login.example may not), and writes the real origin into the signed data (`clientDataJSON`). The signed `authenticatorData` starts with a SHA-256 hash of the RP ID.

The server then checks, among other steps in the spec: the challenge matches the one it issued, the origin is one it expects, the RP ID hash is its own, the user-presence flag is set, and the signature verifies with the stored public key. NIST calls this **verifier name binding** and lists WebAuthn as phishing-resistant.

**Animation: A passkey sign-in, and the same attempt through a phishing proxy**
1. Registration happened earlier: the authenticator made a key pair scoped to bank.example and the bank kept only the public key. Now the bank sends a fresh random challenge.
2. The browser adds the real origin, https://bank.example, and asks the authenticator, which checks user presence (a touch or biometric) and signs.
3. The bank checks challenge, origin, RP ID hash and signature with the public key. All match: logged in, with nothing reusable ever sent.
4. Now the victim is on a phishing proxy. It relays the bank's challenge. The browser sees origin bank-login.example: the bank.example passkey does not match, so it is not offered.
5. Even a forced signature would carry origin bank-login.example and the wrong RP ID hash, and the bank would reject it. The user did not have to notice anything.

```
# Simplified WebAuthn sign-in check; real sites use a vetted library
import hashlib, json, secrets
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.exceptions import InvalidSignature

RP_ID, ORIGIN = "bank.example", "https://bank.example"
H = lambda b: hashlib.sha256(b).digest()
priv = ec.generate_private_key(ec.SECP256R1())  # stays in authenticator
pub = priv.public_key()                         # all the bank stores

def sign_in(origin, challenge):
    # the BROWSER fills in origin; a web page cannot choose it
    client = json.dumps({"type": "webauthn.get", "challenge": challenge,
                         "origin": origin}).encode()
    auth = H(origin.split("//")[1].encode()) + b"\x01" + bytes(4)
    return client, auth, priv.sign(auth + H(client), ec.ECDSA(hashes.SHA256()))

def bank_verify(client, auth, sig, challenge):
    c = json.loads(client)
    if c["challenge"] != challenge or c["origin"] != ORIGIN:
        return False
    if auth[:32] != H(RP_ID.encode()):
        return False
    try:
        pub.verify(sig, auth + H(client), ec.ECDSA(hashes.SHA256()))
        return True
    except InvalidSignature:
        return False

ch = secrets.token_urlsafe(32)
print(bank_verify(*sign_in("https://bank.example", ch), ch))        # True
ch = secrets.token_urlsafe(32)
print(bank_verify(*sign_in("https://bank-login.example", ch), ch))  # False
```
*A simplified model of the checks, using ECDSA on P-256 from the cryptography package. It skips CBOR (Concise Binary Object Representation, the binary format WebAuthn uses) encoding, counters, flags beyond presence and attestation; real sites should use a maintained library. Output: True, then False.*

What passkeys fix, and what they do not:

- **Fixed**: phishing and real-time relays (wrong origin), credential stuffing and spraying (no shared secret to reuse or guess), database breaches (the server holds only public keys), push fatigue (the user must act on the device in front of them for this site).
- **Not fixed**: account recovery (if "lost my passkey" falls back to SMS or a help-desk call, attackers will take that door), session theft after login (an infostealer can still copy the cookie), and malware fully controlling the user's device. Synced passkeys are also only as safe as the platform account that syncs them.

CISA's guidance for organisations facing groups like Scattered Spider is to deploy FIDO/WebAuthn or PKI-based MFA, which it says are resistant to phishing and not susceptible to push bombing or SIM swaps.

> **key:** Passkeys resist phishing because the browser binds every signature to the real site's origin and the credential to the site's domain. The user's judgment is not part of the security argument.

**Predict:** An attacker registers bank-login.example, gets a valid TLS certificate for it, and makes a pixel-perfect copy of bank.example. The victim, fooled completely, tries to sign in with their bank passkey. What happens?

*Answer:* **Nothing useful for the attacker.** The browser compares the credential's RP ID (bank.example) with the page's origin (bank-login.example). It is not a match or a registrable-domain suffix, so the bank's passkey is never offered. Unlike a password or a code, the victim cannot be tricked into handing it over, because they never handle it.

**Quiz:** Which statement about what the server stores for a passkey is correct?
A. A hash of the private key, salted like a password
B. The private key, encrypted with the user's PIN
C. A shared secret like a TOTP key
D. The public key and a credential ID; stealing them does not let anyone sign in

*Answer:* D. The public key and a credential ID; stealing them does not let anyone sign in. The private key never leaves the authenticator. The relying party keeps the public key (and credential ID); a database leak gives the attacker nothing they can log in with, which is why passkeys are called breach-resistant.

**Quiz:** Your company rolls out passkeys but keeps "forgot passkey? we'll text you a code" as the recovery path. What is the most likely next attack?
A. Cracking the stored public keys
B. Replaying an old passkey signature
C. SIM swapping or phishing the SMS recovery path, which is now the weakest door
D. Brute forcing the WebAuthn challenge

*Answer:* C. SIM swapping or phishing the SMS recovery path, which is now the weakest door. Attackers go to the weakest way in. Recovery that falls back to SMS reintroduces SIM swaps and code phishing. Recovery should use another phishing-resistant authenticator or strong identity proofing.

## Lesson 14: SSO at a glance, detection signals, and responding to takeover

Most companies do not run a login form per application. With **SSO** (single sign-on), one **identity provider** (IdP) authenticates the user once, and every application, called a relying party, trusts a signed statement from the IdP saying who the user is. The two common protocols are **SAML** (Security Assertion Markup Language, a standard based on XML, the Extensible Markup Language, from the OASIS standards consortium) and **OpenID Connect** (OIDC), which its specification describes as a simple identity layer on top of OAuth 2.0 (an authorization protocol that lets an app get limited access on a user's behalf). The details of tokens and flows belong to the later API, OAuth and JWT course.

For this course, the important point is concentration. SSO puts MFA, password policy, logging and offboarding in one place, which is a big win. It also makes the IdP account a master key: take it over, as Scattered Spider did through help desks, and every connected application opens.

**Animation: Single sign-on: one login, many applications**
1. The employee authenticates once at the identity provider, with the strongest MFA the company has.
2. The IdP returns a signed assertion (SAML) or ID token (OIDC). Each application verifies the signature instead of checking a password itself.
3. Every login lands in one log, sent to a SIEM (security information and event management system, which collects and searches logs). One place to spot impossible travel, MFA changes and spraying, and one switch to disable a leaver.
4. The flip side: whoever controls the IdP account controls every application behind it. Protect it, and its help desk, accordingly.

**Detection signals** for identity attacks, gathered from the sources in this course:

- **Many failures**: per account (brute force), per source across accounts (spraying), site-wide failure spikes (stuffing).
- **Impossible travel**: two logins for one account from places too far apart for the time between them. OWASP lists it with new ASN as a sign of session or credential compromise.
- **New device or browser**, especially right after a password reset or MFA change.
- **MFA anomalies**: bursts of denied pushes, a new MFA method enrolled, a phone number changed.
- **Risky sources**: hosting providers, anonymising proxies and VPN services, countries the user has never logged in from. NIST notes, for example, that an unexpected geolocation or cloud-provider IP block may justify extra checks.
- **Unusual activity after login**: bulk data exports, as UNC5537 and Scattered Spider ran against data warehouses.

```
from math import radians, sin, cos, asin, sqrt

def km(lat1, lon1, lat2, lon2):
    # great-circle distance (haversine), Earth radius 6371 km
    p1, p2 = radians(lat1), radians(lat2)
    dp, dl = p2 - p1, radians(lon2 - lon1)
    a = sin(dp / 2) ** 2 + cos(p1) * cos(p2) * sin(dl / 2) ** 2
    return 2 * 6371 * asin(sqrt(a))

def impossible(prev, cur, max_kmh=900):
    d = km(prev["lat"], prev["lon"], cur["lat"], cur["lon"])
    hours = (cur["t"] - prev["t"]) / 3600
    speed = d / max(hours, 1e-9)
    return round(d), round(speed), speed > max_kmh

london = {"lat": 51.51, "lon": -0.13, "t": 0}
singapore = {"lat": 1.35, "lon": 103.82, "t": 2 * 3600}  # 2 h later
print(impossible(london, singapore))
# output: (10848, 5424, True)
# 10,848 km in 2 hours is 5,424 km/h, faster than an airliner: flag it.
```
*An impossible-travel check with the haversine great-circle distance. Real systems must allow for VPNs and mobile carriers that make IP geolocation jump, so this is a signal to score, not proof.*

**Responding to an account takeover**, in order:

1. **Cut access**: revoke every session and refresh token for the account (logging out one browser is not enough), and disable it if it is privileged.
2. **Remove the attacker's foothold**: delete MFA devices, recovery emails and phone numbers they added, and anything else they registered.
3. **Reset credentials** and, if the password might be reused, assume it is being tried elsewhere.
4. **Scope**: what did the session touch? Use the IdP and application logs.
5. **Tell the real user** through a channel the attacker does not control, and fix the door they came through: the recovery flow, the help-desk process, the missing MFA.

> **key:** Identity attacks leave traces in authentication logs: failures, travel, new devices, MFA changes. Centralising login through SSO makes those traces easy to collect, and makes the IdP the account to protect most.

**Practice, legally.** These platforms are built for hands-on learning; use them rather than any real system:

- [PortSwigger Web Security Academy: Authentication](https://portswigger.net/web-security/authentication), free labs on username enumeration, brute-force protection flaws, [multi-factor authentication flaws](https://portswigger.net/web-security/authentication/multi-factor) and password reset logic.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), a deliberately insecure web shop you run yourself, with login, password reset and session challenges.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF, Carnegie Mellon University), free capture-the-flag exercises including password and hash challenges.

For reading next, the [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) and [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) are the references this course leaned on most.

**Quiz:** A user logs in from London, then 2 hours later from Singapore, about 10,800 km away. What is the best first reaction?
A. Treat it as a strong risk signal: challenge or block the second session and check for other signs such as a new device or MFA change
B. Ignore it: users travel
C. Permanently delete the account
D. Lower the password minimum length

*Answer:* A. Treat it as a strong risk signal: challenge or block the second session and check for other signs such as a new device or MFA change. About 5,400 km/h is faster than any flight, so one of the two logins is probably not the user, though VPNs can cause false alarms. Step-up authentication and correlation with other signals is the measured response.

**Quiz:** During an account takeover response, you reset the user's password. Why is that not enough on its own?
A. Password resets take 24 hours to apply
B. A reset makes the old password hash crackable
C. The new password must first be approved by NIST
D. The attacker may still hold valid sessions or refresh tokens and may have enrolled their own MFA device or recovery address

*Answer:* D. The attacker may still hold valid sessions or refresh tokens and may have enrolled their own MFA device or recovery address. A session token works without the password, and an attacker-added MFA device or recovery email lets them back in later. OWASP's guidance is to invalidate existing sessions and recovery links and remove compromised authenticators after recovery.

## Sources

- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- [Provos and Mazieres: A Future-Adaptable Password Scheme (bcrypt, USENIX 1999)](https://www.usenix.org/legacy/events/usenix99/provos/provos.pdf)
- [Percival: Stronger Key Derivation via Sequential Memory-Hard Functions (scrypt)](https://www.tarsnap.com/scrypt/scrypt.pdf)
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing](https://www.rfc-editor.org/rfc/rfc9106)
- [Oechslin: Making a Faster Cryptanalytic Time-Memory Trade-Off (2003, archived)](https://web.archive.org/web/2010/http://lasecwww.epfl.ch/pub/lasec/doc/Oech03.pdf)
- [RFC 4226: HOTP, an HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226)
- [RFC 6238: TOTP, Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238)
- [W3C Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/)
- [CISA: Implementing Phishing-Resistant MFA (fact sheet)](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf)
- [CISA: Implementing Number Matching in MFA Applications](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implement-number-matching-in-mfa-applications-508c.pdf)
- [Ars Technica: 8 million leaked passwords connected to LinkedIn (2012)](https://arstechnica.com/information-technology/2012/06/8-million-leaked-passwords-connected-to-linkedin/)
- [Troy Hunt: Observations and thoughts on the LinkedIn data breach (2016)](https://www.troyhunt.com/observations-and-thoughts-on-the-linkedin-data-breach/)
- [Uber: Security update, September 2022 (archived)](https://web.archive.org/web/2022/https://www.uber.com/newsroom/security-update/)
- [Cyber Safety Review Board: Review of the attacks associated with Lapsus$](https://www.cisa.gov/sites/default/files/2023-08/CSRB_Lapsus%24_508c.pdf)
- [NYDFS: Report on investigation of Twitter's July 15, 2020 incident](https://www.dfs.ny.gov/system/files/documents/2026/07/Twitter-Investigation-Report.pdf)
- [CISA and FBI advisory AA23-320A: Scattered Spider](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a)
- [Mandiant: Defending against UNC3944 (help-desk hardening)](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations/)
- [Mandiant: UNC5537 targets Snowflake customer instances (2024)](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion/)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
