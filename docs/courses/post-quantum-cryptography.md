# Post-quantum cryptography and migration

What Shor's and Grover's algorithms break. Lattices and LWE from zero. How ML-KEM, ML-DSA and SLH-DSA work and fail. Hybrids, inventory, agility, and the NIST IR 8547 deadlines.

Security · Advanced · 15 lessons · about 200 minutes · https://devdump.katkode.com/courses/post-quantum-cryptography

Why it matters: Every regulated employer has a PQC migration programme; tls-pki has one lesson. RFC 10024 verified on rfc-editor.org (PQ/T hybrids for TLS 1.3, August 2026).

Prerequisites: [TLS and PKI in practice](https://devdump.katkode.com/courses/tls-pki.md)

## What you will learn

- Explain what Shor's and Grover's algorithms break, and why you must replace RSA and ECC but can keep AES-128
- Use Mosca's inequality and harvest-now-decrypt-later to decide what to migrate first
- Explain lattices, LWE and Module-LWE, and encrypt and decrypt a bit by hand with a toy LWE scheme
- Describe how ML-KEM, ML-DSA and SLH-DSA work, their sizes, and pitfalls such as KyberSlash and state reuse
- Use ML-KEM and ML-DSA correctly with Go and OpenSSL, including input checks, key derivation and contexts
- Design or review a hybrid key exchange and explain why the combiner matters
- Build a crypto inventory, design for agility, and map NIST IR 8547 and other deadlines to a plan

## Lesson 1: What a quantum computer breaks, and what it only dents

Every public-key tool from crypto-building-blocks and tls-pki rests on one of two math problems. The first is **factoring** a large number (RSA). The second is finding a **discrete logarithm** (finite-field Diffie-Hellman, and its elliptic-curve forms X25519, ECDH, ECDSA and Ed25519). Ordinary computers cannot solve either problem at real key sizes.

A **quantum computer** computes with *qubits* (quantum bits). A qubit can hold a superposition of 0 and 1. The computer steers a computation with interference, so that wrong answers cancel and right answers reinforce. A quantum computer is not a faster general-purpose computer. Bas Westerbaan, a cryptographer at Cloudflare, [compares quantum computers to graphics cards](https://blog.cloudflare.com/pq-2024/): specialised devices that are much worse than regular computers at most tasks. Two specific quantum algorithms matter for security.

- **Shor's algorithm** (lesson 2) factors numbers and computes discrete logarithms. Its number of steps grows only polynomially with the key size. Shor's algorithm breaks RSA, Diffie-Hellman and every elliptic-curve scheme completely. The work grows so slowly that bigger keys are not a fix.
- **Grover's algorithm** (lesson 3) speeds up brute-force search by a square root. Grover's algorithm dents symmetric ciphers, hashes and MACs. NIST concludes that AES with keys of 128 bits or more and SHA-256 do not need replacing.

NIST (the US National Institute of Standards and Technology) has a name for a machine that can run Shor against real key sizes. NIST calls such a machine a **CRQC**, a cryptanalytically relevant quantum computer. No CRQC exists today. People widely call the day one arrives **Q-day**, and Cloudflare's reports use that term throughout. **Post-quantum cryptography** (PQC) means ordinary algorithms that run on today's computers. These algorithms rest on math problems that have no known fast quantum algorithm.

**Animation: Which primitives fall to which quantum algorithm**
1. The tools you already use: public-key schemes on top, symmetric primitives at the bottom.
2. Shor's algorithm solves factoring and discrete logarithms, so every public-key scheme on the top row is broken outright, at any key size.
3. Grover's algorithm only speeds up search by a square root. NIST rates AES-128 and up, SHA-256 and HMAC as still adequate (lesson 3).
4. The migration in one picture: replace key exchange with ML-KEM and signatures with ML-DSA or SLH-DSA (lattice and hash-based signature standards, lessons 10 and 11); keep the symmetric layer.

**When must you start? Mosca's inequality.** NIST IR 8547 is NIST's October 2026 transition report. The report restates what it calls Mosca's theorem, named after Michele Mosca, a quantum computing researcher at the University of Waterloo. The theorem uses three numbers:

- **X**: how many years your data must stay secret.
- **Y**: how many years your migration will take.
- **Z**: how many years until a CRQC exists.

If X + Y is greater than Z, you are already late. Data that you protect during the migration will still be worth reading when it becomes readable.

$$
X + Y > Z \quad\Longrightarrow\quad \text{start now}
$$
*X: years the data must stay secret. Y: years the migration takes. Z: years until a cryptanalytically relevant quantum computer.*

**Animation: Mosca's inequality on a timeline (years from today)**
1. Y = 6 years of migration, then data encrypted at the end must stay secret for X = 10 more. If a CRQC arrives at Z = 20, secrecy ends at 16: safe.
2. Same plan, but Z = 12. From year 12 to 16 the recorded data is readable while it still matters: X + Y = 16 is greater than Z = 12.
3. You cannot change Z or (usually) X. You can shrink Y: switching key exchange to a hybrid that libraries already ship takes 1 year here, and 1 + 10 is less than 12.

> **key:** There are two clocks. **Confidentiality** has the harvest-now-decrypt-later (HNDL) problem from tls-pki: an attacker can record traffic today and decrypt it after Q-day. So **key establishment migrates first**. **Signatures** do not have the HNDL problem. IR 8547 notes that signatures are not vulnerable to HNDL, because a forged signature is useful only while systems still trust the old key. Signatures are still urgent, because certificates, firmware and devices take longest to change.

One signature case cannot wait: devices whose verification code nobody can update after manufacture. IR 8547 covers the case where such a device may still be in use once a CRQC exists. The report says the maker should design the device now to require quantum-resistant signatures on its firmware. Take a smart meter or car control unit shipped in 2027 with only an ECDSA public key burned in. In 2040, that device has no safe way to accept updates.

**Quiz:** Which of these does Shor's algorithm force you to replace?
A. AES-256-GCM encrypting a database
B. SHA-256 in a software bill of materials
C. ECDSA P-256 signatures on your TLS certificates
D. HMAC-SHA256 on API requests

*Answer:* C. ECDSA P-256 signatures on your TLS certificates. ECDSA rests on the elliptic-curve discrete logarithm, and Shor solves that problem. The other three are symmetric primitives that Grover only dents. NIST rates them as still adequate.

**Quiz:** Patient records must stay confidential for 25 years. Your migration will take 5 years, and estimates for a CRQC range from 10 to 20 years. What does Mosca's inequality tell you?
A. Even at the late estimate, 25 + 5 = 30 exceeds 20, so records sent with classical key exchange today are already at risk from recorded traffic
B. Nothing yet: wait until the estimates narrow
C. Only signatures on the records need to change
D. Upgrade AES-128 to AES-256 first

*Answer:* A. Even at the late estimate, 25 + 5 = 30 exceeds 20, so records sent with classical key exchange today are already at risk from recorded traffic. X + Y = 30 is greater than every plausible Z, so harvest-now-decrypt-later already applies. Key establishment that protects these records should move to ML-KEM (in practice, a hybrid) first. AES-128 is not the weak point.

## Lesson 2: Shor's algorithm in outline: factoring is period finding

Peter Shor, then at AT&T Research, presented the algorithm at FOCS (the Symposium on Foundations of Computer Science) in November 1994. The expanded paper is [on arXiv](https://arxiv.org/abs/quant-ph/9508027). The paper gives quantum algorithms for factoring and for discrete logarithms. Their number of steps is polynomial in the number of digits. You do not need quantum mechanics to see why Shor's algorithm breaks RSA. The quantum computer solves one narrow subproblem, and old number theory does the rest.

**The reduction (classical).** To factor $N$, pick a random $a$ with $1 < a < N$ that shares no factor with $N$. The sequence $a^0, a^1, a^2, \dots \bmod N$ eventually repeats. Its **period** (Shor's paper calls it the *order* of $a$) is the smallest $r > 0$ with $a^r \equiv 1 \pmod N$. Then $(a^{r/2}-1)(a^{r/2}+1) = a^r - 1$ is a multiple of $N$.

Each bracket shares a proper factor with $N$, unless $r$ is odd or $a^{r/2} \equiv -1 \pmod N$. The greatest common divisor (gcd, computed fast by Euclid's algorithm) pulls out that factor. Shor's paper notes that this reduction is older: it comes from the computer scientist Gary L. Miller in 1976.

$$
p = \gcd\left(a^{r/2}-1,\ N\right), \qquad q = \gcd\left(a^{r/2}+1,\ N\right)
$$
*The method works when r is even and a to the power r/2 is not congruent to -1 mod N. For a random a, the method succeeds with good probability. If it fails, pick another a.*

**Animation: Period finding by hand: a = 7, N = 15**
1. We need the period of f(x) = 7^x mod 15. The index above each cell is x.
2. Compute: 7^0 = 1, 7^1 = 7, 7^2 = 49 = 4 (mod 15), then multiply the last value by 7: 7^3 = 4 x 7 = 28 = 13 (mod 15).
3. 7^4 = 13 x 7 = 91 = 1 (mod 15): the sequence starts over. The period is r = 4.
4. r is even and a^(r/2) = 7^2 = 4 (mod 15), not -1. gcd(4 - 1, 15) = 3 and gcd(4 + 1, 15) = 5. So 15 = 3 x 5.

**Why the method needs a quantum computer.** For a 2048-bit $N$, the period can be astronomically long, so listing the sequence is hopeless. No known classical method finds $r$ efficiently.

Shor's quantum step evaluates $a^x \bmod N$ on a superposition of many values of $x$. The step then applies a **quantum Fourier transform** (the quantum analogue of the transform that finds frequencies in a signal). The periodic pattern makes amplitudes interfere. So a measurement yields information about $r$ with good probability, and a little classical post-processing finishes the work.

The paper solves discrete logarithms with the same period-finding machinery, applied to a function of two exponents. For this reason, Shor's algorithm breaks Diffie-Hellman, X25519, ECDSA and Ed25519 as well as RSA.

**Predict:** You double an RSA modulus from 2048 to 4096 bits. Does that put it out of reach of Shor's algorithm?

*Answer:* No. Shor's step count grows polynomially with the number of digits. So a machine that factors 2048-bit numbers needs only polynomially more resources for 4096 bits. Bigger keys give margin against classical attacks, not against a CRQC. For this reason, NIST IR 8547 deprecates RSA, ECDSA, EdDSA and (EC)DH at every approved strength after 2030, instead of asking for longer keys. The fix is a different hard problem.

**How big a machine?** Physical qubits are noisy. So engineers build one usable *logical* qubit from many physical qubits, with error correction. That is why estimates count physical qubits.

In 2019, Craig Gidney, a quantum computing researcher at Google, and Martin Ekerå of KTH Royal Institute of Technology in Stockholm published an estimate. Their estimate said 20 million noisy qubits could factor RSA-2048 in about eight hours. In 2025, Gidney [lowered that](https://arxiv.org/abs/2505.15917) to less than a week with fewer than one million qubits. The new estimate uses the same assumptions: a 0.1% gate error rate, a 1 microsecond error-correction cycle and a 10 microsecond control reaction time. Cloudflare's [2025 review](https://blog.cloudflare.com/pq-2025/) observed that the date of Q-day matters less than the deadlines regulators have set (lesson 15).

**Animation: Published resource estimates for factoring RSA-2048**
1. Physical noisy qubits needed, in millions: 20 in 2019; fewer than 1 in 2025 (an upper bound). Better algorithms cut the hardware needed by more than 20 times.
2. The trade: runtime in hours rises from about 8 to under 168 (one week, an upper bound). Fewer qubits, longer run: still under a week per key.

> **warn:** Misconception: "a quantum computer tries every key at once." If that were true, Grover's algorithm would be useless next to brute force. Shor works because factoring hides a **periodic structure** that interference can expose. For search with no structure, no quantum algorithm beats Grover's square-root speedup. Earlier work showed this limit up to a constant factor. Christof Zalka, in a 1997 paper, [proved](https://arxiv.org/abs/quant-ph/9711070) Grover's algorithm exactly optimal.

**Quiz:** For N = 21 and a = 2, the powers 2^x mod 21 are 1, 2, 4, 8, 16, 11, 1, ... What does the reduction give?
A. r = 3, and the factors appear directly as 3 and 7
B. r = 6 is even, so the method fails
C. r = 5, so you must try another a
D. r = 6, a^(r/2) = 8, and gcd(7, 21) = 7 and gcd(9, 21) = 3

*Answer:* D. r = 6, a^(r/2) = 8, and gcd(7, 21) = 7 and gcd(9, 21) = 3. The value 1 recurs at x = 6, so r = 6. Then 2^3 = 8, which is not -1 mod 21 (that would be 20). Next, gcd(8 - 1, 21) = 7 and gcd(8 + 1, 21) = 3, and 21 = 3 x 7. The method needs an even r, so an even r is not a failure.

**Quiz:** X25519 key exchange involves no factoring at all. Why does Shor's algorithm still break it?
A. It does not: Shor affects only RSA
B. Shor's paper also solves discrete logarithms with the same period-finding idea, and X25519 rests on the elliptic-curve discrete logarithm
C. X25519 secretly uses RSA for authentication
D. Grover's algorithm breaks 128-bit curves

*Answer:* B. Shor's paper also solves discrete logarithms with the same period-finding idea, and X25519 rests on the elliptic-curve discrete logarithm. Shor gives polynomial-time quantum algorithms for both factoring and discrete logarithms. Recovering an X25519 private scalar from a recorded public key is a discrete-log problem. Harvest-now-decrypt-later relies on exactly that attack.

## Lesson 3: Grover's algorithm, and why AES-128 is still fine

In 1996, Lov Grover, then at Bell Labs, published a quantum search algorithm ([paper](https://arxiv.org/abs/quant-ph/9605043)). It finds one marked item among $N$ unstructured possibilities in about $\sqrt{N}$ steps. A classical search must look at $N/2$ of them to succeed half the time. Zalka proved Grover's algorithm optimal: about $\frac{\pi}{4}\sqrt{N}$ queries give near-certain success, and no quantum search does better. Key search is a kind of unstructured search. So for a $k$-bit key ($N = 2^k$), Grover needs on the order of $2^{k/2}$ steps.

$$
N = 2^{128} \;\Longrightarrow\; \tfrac{\pi}{4}\sqrt{N} \approx 2^{63.7} \text{ sequential Grover iterations}
$$

The naive reading is "AES-128 now has 64-bit security, so double every key". Two facts undo that reading.

1. **The steps are sequential.** Each Grover iteration needs the previous one. Zalka showed that the only way to parallelise is to split the key space between independent machines. Take $P$ machines that each search $N/P$ keys in $\sqrt{N/P}$ steps. The total work grows to $P\sqrt{N/P} = \sqrt{NP}$. Running faster costs more in total.
2. **Each step is expensive.** One iteration evaluates AES inside an error-corrected quantum circuit. NIST's 2016 [call for proposals](https://csrc.nist.gov/CSRC/media/Projects/Post-Quantum-Cryptography/documents/call-for-proposals-final-dec-2016.pdf) said a quantum gate could cost billions or trillions of times as much as a classical gate.

NIST made this cost precise with **MAXDEPTH**: a cap on how many quantum gates one computation can perform in series. NIST suggested a range of values for the cap:

- $2^{40}$: roughly what envisioned quantum computers could do serially in a year.
- $2^{64}$: what classical computers do serially in a decade.
- $2^{96}$ at most: atomic-scale qubits running for a millennium.

Under that cap, key search on AES-128 costs about $2^{170}/\text{MAXDEPTH}$ quantum gates. A classical search costs $2^{143}$ classical gates.

```
# NIST's 2016 estimates for breaking AES by key search, as log2(gates).
# Quantum (Grover) cost is 2^c / MAXDEPTH: a cap on how long one quantum
# computation can run serially forces the search to be split up.
QUANTUM_C = {"AES-128": 170, "AES-192": 233, "AES-256": 298}
CLASSICAL = {"AES-128": 143, "AES-192": 207, "AES-256": 272}

for depth in (40, 64, 96):               # log2(MAXDEPTH) values NIST discussed
    row = [f"{a}: 2^{QUANTUM_C[a] - depth} quantum gates" for a in QUANTUM_C]
    print(f"MAXDEPTH 2^{depth}: " + ", ".join(row))
print("classical:", ", ".join(f"{a}: 2^{c}" for a, c in CLASSICAL.items()))

# Output:
# MAXDEPTH 2^40: AES-128: 2^130 quantum gates, AES-192: 2^193 quantum gates, AES-256: 2^258 quantum gates
# MAXDEPTH 2^64: AES-128: 2^106 quantum gates, AES-192: 2^169 quantum gates, AES-256: 2^234 quantum gates
# MAXDEPTH 2^96: AES-128: 2^74 quantum gates, AES-192: 2^137 quantum gates, AES-256: 2^202 quantum gates
# classical: AES-128: 2^143, AES-192: 2^207, AES-256: 2^272
```
*NIST's 2016 estimates turned into numbers (Python 3, real output). Even at the most generous depth limit, AES-128 still needs about 2^74 error-corrected quantum gates, each far costlier than a classical gate. NIST adds that the formula may understate AES's quantum security at very large depths.*

**Animation: Cost to break AES by key search under a depth limit**
1. AES-128: the quantum line falls as the allowed depth grows, because a longer serial run needs fewer parallel machines. At depth 2^64 it is 2^106 gates.
2. AES-256 sits more than 120 doublings higher everywhere. Both stay far beyond reach, which is why NIST uses AES-128 as the yardstick for security category 1 (defined below) rather than calling it broken.

> **key:** NIST's verdict in IR 8547: symmetric primitives with at least 128 bits of classical security meet **security category 1**. Category 1 is the lowest of NIST's five post-quantum levels, listed next. NIST does not expect to transition away from these primitives. In 2030, NIST disallows only the few 112-bit ones. Spend the migration budget on RSA and elliptic curves, not on re-keying AES-128.

**Security categories.** NIST rates every post-quantum parameter set against a symmetric reference instead of in bits, because quantum costs are uncertain. A parameter set in each category is at least as hard to break as:

1. key search on AES-128
2. a collision on SHA-256
3. key search on AES-192
4. a collision on a 384-bit hash (SHA3-384 in IR 8547)
5. key search on AES-256

ML-KEM-512, -768 and -1024 are categories 1, 3 and 5. ML-DSA-44, -65 and -87 are categories 2, 3 and 5. NIST recommends **ML-KEM-768** as the default parameter set.

> **tip:** Some policies still require AES-256 everywhere. Cloudflare's 2025 review points out that doubling a symmetric key typically costs far less than double. So the larger key is a cheap safety margin. But AES-256 everywhere is a policy choice, not something Grover forces. Do not let the policy delay the public-key work.

**Quiz:** A colleague says Grover cuts AES-128 to 64-bit security, so you must replace AES-128 before RSA. What is the best reply?
A. Grover's 2^64 steps run in series, parallelise badly and each is a costly quantum circuit; NIST rates AES-128 category 1, while Shor breaks RSA outright, so fix RSA key exchange first
B. Agreed: 64-bit keys are brute-forceable today
C. Grover does not apply to block ciphers at all
D. Switch to AES-192, which Grover cannot attack

*Answer:* A. Grover's 2^64 steps run in series, parallelise badly and each is a costly quantum circuit; NIST rates AES-128 category 1, while Shor breaks RSA outright, so fix RSA key exchange first. Grover gives at most a square-root speedup that does not parallelise efficiently (Zalka). NIST's MAXDEPTH analysis keeps AES-128 far out of reach. Shor breaks RSA and ECC entirely, and traffic that attackers record now is already exposed.

**Quiz:** Using NIST's 2016 estimate of 2^170 / MAXDEPTH quantum gates, what does key search on AES-128 cost if MAXDEPTH is 2^64?
A. 2^64 gates
B. 2^143 gates
C. 2^106 gates
D. 2^170 gates

*Answer:* C. 2^106 gates. 170 - 64 = 106. A depth cap of 2^64 forces you to split the search across many machines, so the total rises well above the naive 2^64.

## Lesson 4: Five families, one competition and two spectacular breaks

If not factoring or discrete logarithms, then what? Post-quantum schemes rest on problems with no known fast quantum algorithm. The main families are:

- **Lattice-based**: noisy linear algebra on high-dimensional grids (lessons 5 to 10). Examples are ML-KEM and ML-DSA. Falcon is another: NIST is turning Falcon into a further signature standard, FN-DSA.
- **Hash-based**: signatures that rely only on a hash function (lesson 11). Examples are SLH-DSA, LMS and XMSS.
- **Code-based**: decoding error-correcting codes. In March 2025, NIST chose HQC (Hamming Quasi-Cyclic) as a backup KEM (key encapsulation mechanism: a scheme that sets up a shared secret key). Classic McEliece also reached the fourth round.
- **Multivariate**: solving systems of quadratic equations in many variables. Researchers broke Rainbow (below). UOV (Unbalanced Oil and Vinegar), MAYO and SNOVA are in NIST's additional signature round.
- **Isogeny-based**: secret maps (isogenies) between elliptic curves. Example: SIKE (Supersingular Isogeny Key Encapsulation), which researchers broke (below).

**The competition.** NIST issued its call for proposals in 2016. NIST assessed 82 algorithms from 25 countries. In July 2022, its third-round report ([NIST IR 8413](https://csrc.nist.gov/pubs/ir/8413/upd1/final)) made these choices:

- CRYSTALS-Kyber for key establishment.
- CRYSTALS-Dilithium, FALCON and SPHINCS+ for signatures, with Dilithium recommended as the primary signature.
- A fourth round for four KEMs: BIKE (Bit Flipping Key Encapsulation), Classic McEliece, HQC and SIKE.

CRYSTALS stands for Cryptographic Suite for Algebraic Lattices, the project behind Kyber and Dilithium.

On 13 August 2024, NIST published **FIPS 203** (ML-KEM, from Kyber), **FIPS 204** (ML-DSA, from Dilithium) and **FIPS 205** (SLH-DSA, from SPHINCS+). FIPS are Federal Information Processing Standards, the US government's computer security standards.

**Animation: The candidates, the breaks and the standards**
1. A few of the candidates by family (simplified: there were 82 submissions). Each family bets on a different hard problem.
2. February 2022: Ward Beullens recovers Rainbow keys for its level-1 parameters in about 53 hours on a laptop. Rainbow was one of three signature finalists.
3. July 2022: NIST selects Kyber, Dilithium, Falcon and SPHINCS+, and sends BIKE (not shown), Classic McEliece, HQC and SIKE to a fourth round.
4. 30 July 2022: Castryck and Decru post a classical key-recovery attack on SIDH, the protocol inside SIKE. Weeks after advancing, SIKE is dead.
5. 2024 to 2026: three FIPS published, HQC picked as the backup KEM (March 2025), and a standard derived from Falcon in development.

**Case: SIKE broken on a laptop (2022).** SIKE was the key-encapsulation form of SIDH (Supersingular Isogeny Diffie-Hellman). On 30 July 2022, Wouter Castryck and Thomas Decru, researchers at KU Leuven in Belgium, posted [an efficient key recovery attack on SIDH](https://eprint.iacr.org/2022/975). The attack exploits extra information that SIDH public keys reveal: where the secret map sends certain auxiliary points. The attack uses a theorem of the mathematician Ernst Kani.

The final version of their paper appeared at Eurocrypt 2023. That version breaks SIKEp434, the level-1 parameter set, in about ten minutes on a single core. The attack used no quantum computer.

**Case: Rainbow (2022).** Ward Beullens of IBM Research Zurich wrote the paper ["Breaking Rainbow Takes a Weekend on a Laptop"](https://eprint.iacr.org/2022/214). The paper gave new key-recovery attacks that beat earlier attacks for every submitted parameter set. The attacks are practical for the level-1 parameters of the second-round submission: about 53 hours on average on a standard laptop.

> **key:** What defenders take from 2022: young algorithms can fail completely, and to classical math. So this course uses three habits throughout:
> 
> - **hybrids** during the transition (security holds if either component holds)
> - **diversity** (HQC as a backup on different math; SLH-DSA relying only on hashes)
> - **crypto agility**, so that replacing an algorithm is a configuration change rather than a rewrite

> **warn:** Misconception: "an algorithm is quantum-safe until someone builds a quantum computer that breaks it." Both 2022 breaks ran on ordinary computers. Confidence in ML-KEM and ML-DSA comes from years of public cryptanalysis of lattice problems. NIST still hedged with HQC, which NIST says rests on different math than ML-KEM.

**Quiz:** Researchers broke SIKE in 2022. What did the attack require?
A. A quantum computer with a few thousand qubits
B. Only an ordinary computer: the final paper reports about ten minutes on one core for SIKEp434
C. Access to the victim's random number generator
D. A timing side channel on the decapsulating server

*Answer:* B. Only an ordinary computer: the final paper reports about ten minutes on one core for SIKEp434. Castryck and Decru's attack is a classical mathematical key recovery that uses the extra information in SIDH public keys. The attack needed no special access. For this reason, it ended SIKE rather than only one implementation.

**Quiz:** Why did NIST select HQC in March 2025 when ML-KEM was already standardised?
A. HQC is faster and smaller than ML-KEM
B. Because HQC is the only KEM approved for hybrids
C. Because researchers broke ML-KEM
D. As a backup based on different math (error-correcting codes), in case someone finds a weakness in ML-KEM

*Answer:* D. As a backup based on different math (error-correcting codes), in case someone finds a weakness in ML-KEM. NIST's announcement calls HQC a second line of defence and says ML-KEM remains the recommended choice. Cloudflare's 2025 review adds that HQC is larger and slower on every metric, so it is insurance rather than a replacement.

## Lesson 5: Lattices from zero: points, bases and hard problems

A **lattice** is the set of all integer combinations of some linearly independent vectors. Those vectors are a **basis**. Take $b_1 = (2,0)$ and $b_2 = (1,2)$. The lattice is every point $a\,b_1 + c\,b_2$ for integers $a$ and $c$: $(0,0)$, $(2,0)$, $(1,2)$, $(3,2)$, $(4,4)$ and so on. The result is a regular grid that need not be square.

Oded Regev, a computer scientist then at Tel Aviv University, used this definition in the 2005 paper that introduced LWE (below). Regev's paper uses $n$ vectors in $n$ dimensions.

A lattice has many bases. The vectors $(4,4)$ and $(5,6)$ generate **the same points** as $(2,0)$ and $(1,2)$: $(4,4) = b_1 + 2b_2$ and $(5,6) = b_1 + 3b_2$. Going back, $b_1 = 3(4,4) - 2(5,6)$ and $b_2 = -(4,4) + (5,6)$. Both pairs span parallelograms of area 4 (their determinant).

The first basis is short and nearly perpendicular: a **good basis**. The second is long and nearly parallel: a **bad basis**. Both bases describe the lattice perfectly. Only one of them makes questions about the lattice easy to answer.

**Animation: A two-dimensional lattice, two bases and two hard problems**
1. The lattice generated by (2,0) and (1,2), drawn as (column, row) with rows counting downward. Every circle is an integer combination of the basis.
2. Good basis: b1 = (2,0) and b2 = (1,2), short and close to perpendicular. Walking from 0 by whole steps of b1 and b2 reaches every point.
3. Bad basis: (4,4) and (5,6). Long and nearly parallel, yet it generates exactly the same points. A public key can look like this.
4. SVP (shortest vector problem): find the shortest non-zero lattice point. Here (2,0), length 2. Easy to see in 2D; hard in hundreds of dimensions.
5. CVP (closest vector problem): given a target t = (3,5) that is not a lattice point, find the nearest lattice point: (3,6), distance 1.

In two dimensions you can see the answers. Real schemes work in hundreds of dimensions: an ML-KEM-768 secret has $3 \times 256 = 768$ coefficients. Cryptography relies on the approximate versions of SVP and CVP. In hundreds of dimensions, given only a bad basis, the best known algorithms for these problems take time exponential in the dimension. The same holds for classical and quantum algorithms. That exponential cost is the bet behind lattice cryptography.

**From grids to equations: LWE.** Schemes do not give you a basis. They give you noisy equations, which are lattice problems in disguise. Regev introduced **LWE** (learning with errors) in 2005. LWE has three parts:

- a secret vector $s$ of numbers mod $q$
- many random vectors $a_i$
- values $b_i$, each equal to the dot product $\langle a_i, s\rangle$ plus a **small error** $e_i$

Regev describes LWE as a natural extension of the older "learning from parity with error" problem, from bits to larger moduli.

$$
b_i = \langle a_i, s \rangle + e_i \bmod q, \qquad e_i \text{ small (for example } -1, 0, 1)
$$
*Without the errors e_i, this is an ordinary linear system. With the errors, researchers believe that recovering s is hard even for quantum computers.*

**Predict:** An attacker sees 1,000 such equations in 500 unknowns mod q. How hard is recovering s with no errors, and with errors of size 1?

*Answer:* With **no errors**, the problem is school algebra: Gaussian elimination solves the system in polynomial time, as Regev's paper notes. With **small errors**, elimination combines many equations. Their errors add up until the result is noise. Regev showed that solving LWE efficiently would give a quantum algorithm for worst-case lattice problems such as GapSVP (a decision version of SVP). That reduction from the hardest lattice instances is the main reason cryptographers trust LWE.

> **key:** The lattice trapdoor, in short:
> 
> - The **public key** is a pile of noisy equations.
> - The **private key** is the secret that turns the noise back into something small.
> - Encryption hides a message under more noise that only the key holder can remove (next lesson, by hand).

**Quiz:** Compare the bases {(2,0), (1,2)} and {(4,4), (5,6)}. Which statement is true?
A. They generate exactly the same lattice; the first is a good basis and the second a bad one
B. They generate different lattices because the vectors differ
C. Only the second basis can be used for cryptography
D. The bad basis has a larger determinant

*Answer:* A. They generate exactly the same lattice; the first is a good basis and the second a bad one. Each pair is an integer combination of the other, so the lattices are identical, and both have determinant 4. The difference is how useful each basis is for solving SVP or CVP.

**Quiz:** Why does adding small errors to random linear equations make the secret hard to find?
A. Errors make the equations inconsistent, so no secret exists
B. Errors make the numbers too large to store
C. Elimination has to combine many equations, and the combined errors grow until they hide the answer; nobody knows an efficient method
D. AES encrypts the errors

*Answer:* C. Elimination has to combine many equations, and the combined errors grow until they hide the answer; nobody knows an efficient method. A secret still satisfies every equation up to small errors, so the secret exists. What breaks is the efficient algorithm: combining equations amplifies the noise. The best known attacks are lattice algorithms that take exponential time in the dimension.

## Lesson 6: Encrypting one bit with LWE, by hand

Regev's 2005 cryptosystem turns LWE into public-key encryption. The paper sums up the idea in a few words. Publish a list of noisy equations as the public key. To encrypt, add up some of the equations and shift the right-hand side depending on the message.

1. **Key generation.** Pick a secret $s$ (here 3 numbers mod $q = 41$). The public key is $m = 6$ rows $(a_i, b_i)$ with $b_i = \langle a_i, s \rangle + e_i$. Each error is in $\{-1, 0, 1\}$.
2. **Encrypt a bit $\mu$.** Pick a random subset of rows ($r_i \in \{0,1\}$). Send $u = \sum r_i a_i$ and $v = \sum r_i b_i + \mu \lfloor q/2 \rfloor$, all mod $q$.
3. **Decrypt.** Compute $d = v - \langle u, s\rangle$. The $s$ parts cancel. Only the summed noise remains, plus 20 if the bit was 1. A value near 0 means 0. A value near 20 means 1.

$$
d = v - \langle u, s\rangle \equiv \sum_i r_i e_i + \mu \left\lfloor \tfrac{q}{2} \right\rfloor \pmod q
$$
*Decryption is correct whenever the summed noise stays below q/4 in size. Here at most 6 rows each add at most 1. So the noise is at most 6, which is below 41/4.*

**Animation: The public key (A | b) and the rows each encryption sums**
1. Secret s = (2, 33, 7). Column b here shows the noise-free values a.s mod 41. Publishing these would let anyone solve for s by elimination.
2. Add noise e = (-1, 1, 1, -1, -1, -1) to the last column: b = (19, 30, 23, 13, 10, 25). This (A | b) is the public key.
3. Encrypt bit 0: the subset is rows 1, 2, 5. u = (24, 21, 34) and v = 30 + 23 + 25 = 78 = 37 (mod 41). Decrypt: d = 1, the summed noise 1 + 1 - 1. Near 0: bit 0.
4. Encrypt bit 1: rows 2, 3, 4, 5, so u = (3, 14, 8) and v = 71 + 20 = 91 = 9 (mod 41). Decrypt: d = 18 = 20 - 2 (noise 1 - 1 - 1 - 1). Near 20: bit 1.

```
# TOY LWE encryption of one bit (Regev 2005 style). Insecure by design.
import random
random.seed(19)
q, n, m = 41, 3, 6                                  # modulus, secret size, rows
s = [random.randrange(q) for _ in range(n)]         # private key
A = [[random.randrange(q) for _ in range(n)] for _ in range(m)]
e = [random.choice([-1, 0, 1]) for _ in range(m)]   # small noise
b = [(sum(a*x for a, x in zip(row, s)) + ei) % q for row, ei in zip(A, e)]
print("s =", s, " e =", e)                          # public key is (A, b)

def encrypt(bit):
    r = [random.choice([0, 1]) for _ in range(m)]   # random subset of rows
    u = [sum(ri*A[i][j] for i, ri in enumerate(r)) % q for j in range(n)]
    v = (sum(ri*bi for ri, bi in zip(r, b)) + bit*(q//2)) % q
    return r, u, v

def decrypt(u, v):
    d = (v - sum(uj*sj for uj, sj in zip(u, s))) % q  # = noise + bit*20
    return d, int(q//4 < d < 3*q//4)                  # near 20 means 1

for bit in (0, 1):
    r, u, v = encrypt(bit)
    d, out = decrypt(u, v)
    print(f"bit {bit}: r={r} u={u} v={v} v-u.s={d} decrypts to {out}")

# Output:
# s = [2, 33, 7]  e = [-1, 1, 1, -1, -1, -1]
# bit 0: r=[0, 1, 1, 0, 0, 1] u=[24, 21, 34] v=37 v-u.s=1 decrypts to 0
# bit 1: r=[0, 0, 1, 1, 1, 1] u=[3, 14, 8] v=9 v-u.s=18 decrypts to 1
```
*A runnable toy in Python 3 (real output). The numbers match the matrix above. The toy is a classroom model of the math, not a scheme to use.*

**Why the noise budget matters.** Every row that you add to $u$ and $v$ adds its error. Decryption is right only while the total stays inside the quarter of the circle around 0 or around $q/2$. If you add too many rows, or allow larger errors, some ciphertexts decrypt to the wrong bit. We call that event a **decryption failure**.

Real schemes tune $q$, the dimension and the error distribution so that failures are astronomically rare. FIPS 203 gives decapsulation failure rates of $2^{-138.8}$, $2^{-164.8}$ and $2^{-174.8}$ for ML-KEM-512, -768 and -1024.

**Why the toy is insecure.** There are three reasons, and ML-KEM fixes each one:

- **Tiny dimension.** With 3 unknowns mod 41, there are only $41^3 = 68{,}921$ possible secrets. So brute force works. ML-KEM uses 512 to 1024 coefficients.
- **One bit per big ciphertext.** ML-KEM packs 256 bits into one ciphertext with polynomials (next lesson).
- **Only passive security.** This scheme is IND-CPA (indistinguishable under chosen-plaintext attack, meaning safe against eavesdroppers). An active attacker can send modified ciphertexts to a key holder and watch the results. That attacker can learn the key: RFC 9954 warns that some IND-CPA lattice KEMs leak the private key after a few thousand such queries. ML-KEM adds a transform against exactly this attack.

> **warn:** This toy exists to make the math visible. Never write your own lattice cryptography for real use. Use ML-KEM from a maintained library (lesson 8). The implementers of that library also handle constant-time code, input checks and randomness.

**Quiz:** In the toy (q = 41), the decryption of an encryption of bit 1 gives d = 18. Why does the decryptor read d as 1?
A. Because 18 is even
B. Because the secret s was used
C. Because d is never 0 for bit 1
D. Because 18 lies between 10 and 30, the band around q/2 = 20; the extra -2 comes from summed noise

*Answer:* D. Because 18 lies between 10 and 30, the band around q/2 = 20; the extra -2 comes from summed noise. Decryption checks whether the value is closer to 0 or to 20 (the band 10 < d < 30 means 1). The 2 missing from 20 is the sum of the errors of the chosen rows.

**Quiz:** You change the toy to use 60 rows instead of 6. The errors stay in {-1, 0, 1} and q stays 41. What can go wrong?
A. Nothing: more rows always add security
B. The summed noise can now exceed q/4, so some ciphertexts decrypt to the wrong bit
C. Encryption becomes impossible
D. The secret becomes public

*Answer:* B. The summed noise can now exceed q/4, so some ciphertexts decrypt to the wrong bit. With 60 rows, the worst-case noise is 60, far above 41/4. Real parameter sets balance the noise against the modulus so that failures are negligible. The failure rates in FIPS 203 put numbers on that balance.

## Lesson 7: Inside ML-KEM: modules, compression and the FO transform

ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism, FIPS 203) is the toy of lesson 6, made compact and safe against active attackers. It makes four changes:

1. **Polynomials instead of numbers.** Each "number" becomes a polynomial with 256 coefficients mod $q = 3329$. The polynomials multiply in the ring $R_q = \mathbb{Z}_q[X]/(X^{256}+1)$, where $X^{256}$ wraps around to $-1$. One product mixes all 256 coefficients, so keys shrink. The **NTT** (number-theoretic transform) is a change of representation that makes these products fast.
2. **Modules.** The secret is a vector of $k$ such polynomials ($k$ = 2, 3, 4 for ML-KEM-512, -768, -1024). The matrix $A$ is $k \times k$. Security rests on **Module-LWE (MLWE)**, which is LWE over this module. Hence the name "module-lattice".

3. **A seeded matrix.** Nobody sends $A$. A 32-byte seed $\rho$ in the public key regenerates $A$.
4. **Compression.** ML-KEM rounds ciphertext coefficients to $d_u$ (10 or 11) and $d_v$ (4 or 5) bits. Compression trades a little extra noise for size.

$$
\mathbf{t} = A\mathbf{s}+\mathbf{e},\quad \mathbf{u} = A^{\top}\mathbf{y}+\mathbf{e}_1,\quad v = \mathbf{t}^{\top}\mathbf{y}+e_2+\left\lceil \tfrac{q}{2} \right\rfloor m,\quad m' = \mathrm{Compress}_1\!\left(v-\mathbf{s}^{\top}\mathbf{u}\right)
$$
*K-PKE is the inner encryption scheme. It has the same shape as lesson 6, and y chooses the combination. Each of the 256 coefficients carries one message bit, so m is 32 bytes.*

**From encryption to a KEM: the FO transform.** K-PKE on its own is only safe against eavesdroppers, and FIPS 203 forbids its use alone. ML-KEM wraps K-PKE in the **Fujisaki-Okamoto (FO) transform**. Eiichiro Fujisaki and Tatsuaki Okamoto, cryptographers at NTT (the Japanese telecom company, not the transform above), proposed it in 1999.

- **Encaps**: Choose 32 random bytes $m$. Derive $(K, r) = G(m \,\|\, H(ek))$ with SHA-3 based hashes. Encrypt $m$ with K-PKE, and use $r$ as all of its randomness. Output the key $K$ and the ciphertext $c$.
- **Decaps**: Decrypt $c$ to $m'$ and recompute $(K', r')$. Then **re-encrypt** $m'$ with $r'$ and compare the result with $c$. If they are equal, output $K'$. If not, output $J(z \,\|\, c)$, a pseudorandom value from a secret $z$ stored in the decapsulation key.

The second branch is **implicit rejection**. A forged ciphertext gives a useless key, never an error message that an attacker could learn from.

Cryptographers believe the result is IND-CCA2 secure: indistinguishable even under adaptive chosen-ciphertext attack. IND-CCA2 is the active-attacker model that the toy failed.

**Animation: ML-KEM.Decaps: decrypt, re-encrypt, compare**
1. An honest ciphertext. Decrypting gives m', hashing m' gives the key candidate K' and the exact randomness r' the sender must have used.
2. Re-encrypting m' with r' reproduces c bit for bit, so the ciphertext was formed honestly. Output K', the same 32 bytes the sender got.
3. An attacker flips one bit of c. Decryption may still give a plausible m', but the re-encryption cannot match the altered c.
4. Implicit rejection: output J(z || c), 32 bytes unrelated to K. The caller sees no error, and FIPS 203 forbids revealing which branch was taken.

**Animation: ML-KEM sizes on the wire, with X25519 for scale (bytes)**
1. Encapsulation key (the public key): 800, 1184, 1568 bytes, against 32 for an X25519 public key.
2. Ciphertext: 768, 1088, 1568 bytes, against X25519's 32-byte reply. Every ML-KEM shared secret is 32 bytes.

**Parameter sets (FIPS 203, Table 2).** All sets use $n = 256$ and $q = 3329$.

- ML-KEM-512: $k = 2$, $\eta_1 = 3$, $\eta_2 = 2$, $d_u = 10$, $d_v = 4$.
- ML-KEM-768: $k = 3$, $\eta_1 = \eta_2 = 2$, $d_u = 10$, $d_v = 4$.
- ML-KEM-1024: $k = 4$, $\eta_1 = \eta_2 = 2$, $d_u = 11$, $d_v = 5$.

The $\eta$ values set the width of the small-noise distribution (a centred binomial). A bigger $k$ means more dimensions, more security and bigger keys.

> **key:** Name the keys the way FIPS 203 does: **encapsulation key** (ek, public) and **decapsulation key** (dk, secret). ML-KEM.KeyGen starts from two random 32-byte seeds $(d, z)$. Go's crypto/mlkem stores only this 64-byte seed as the private key. OpenSSL's default private-key file holds the seed plus the expanded decapsulation key. The seed regenerates everything, so protect the seed exactly like the full decapsulation key.

**Quiz:** Why does ML-KEM.Decaps re-encrypt the message that it has decrypted?
A. To detect ciphertexts that no honest sender made from some m: only then does c' equal c, and otherwise implicit rejection returns an unrelated key
B. To double-check the decryption arithmetic
C. To refresh the decapsulation key
D. Because K-PKE.Decrypt uses randomness

*Answer:* A. To detect ciphertexts that no honest sender made from some m: only then does c' equal c, and otherwise implicit rejection returns an unrelated key. The FO transform makes the ciphertext a deterministic function of m and ek. Re-encryption checks that property. The check blocks the chosen-ciphertext probing that breaks plain LWE encryption.

**Quiz:** A developer wants to use K-PKE directly to encrypt 32-byte messages, because K-PKE is simpler than the KEM. What does FIPS 203 say?
A. FIPS 203 approves it for short messages
B. K-PKE shall not be used as a stand-alone scheme; it is only a component of ML-KEM
C. FIPS 203 allows it only with ML-KEM-1024
D. FIPS 203 approves it if the messages are random

*Answer:* B. K-PKE shall not be used as a stand-alone scheme; it is only a component of ML-KEM. FIPS 203 Section 3.3 states that K-PKE is not an approved public-key encryption scheme. K-PKE is not IND-CCA2 secure, but the KEM is.

## Lesson 8: Using ML-KEM correctly in code

FIPS 203 and NIST SP 800-227 (*Recommendations for Key-Encapsulation Mechanisms*, September 2025) give a short checklist for anyone who writes code against a KEM:

1. **Use a maintained library, preferably a validated one.** Never use K-PKE alone, and never use your own implementation.
2. **Let the library draw the randomness.** The derandomized `_internal` functions in FIPS 203 are for testing only.
3. **Check inputs.** Run encapsulation only on an encapsulation key that passed the length and modulus checks. Good libraries do these checks when they parse the key.
4. **Guard the 64-byte seed** like the private key it is.

5. **Derive keys.** You may use the 32-byte shared secret directly as a key. If you need more keys, derive them with an approved KDF (key derivation function) and a purpose label.
6. **A KEM does not authenticate.** If you encapsulate to someone's long-term key, you must be sure the key is theirs (a certificate or signed key). The exchange also needs integrity protection (SP 800-227 requirements RM3 and RM5).
7. **Use ephemeral key pairs once**, then destroy them (requirement RS6). An ephemeral key pair is a key pair made for a single exchange.

```
package main

import (
	"bytes"
	"crypto/hkdf"
	"crypto/mlkem"
	"crypto/sha256"
	"fmt"
)

func main() {
	// Receiver: make a key pair. Publish ek; store the 64-byte seed like a private key.
	dk, err := mlkem.GenerateKey768()
	if err != nil {
		panic(err)
	}
	ek := dk.EncapsulationKey().Bytes()
	fmt.Println("encapsulation key:", len(ek), "bytes; private seed:", len(dk.Bytes()), "bytes")

	// Sender: parsing ek runs the FIPS 203 input check, then encapsulate.
	pub, err := mlkem.NewEncapsulationKey768(ek)
	if err != nil {
		panic(err)
	}
	ssSender, ct := pub.Encapsulate()
	fmt.Println("ciphertext:", len(ct), "bytes; shared secret:", len(ssSender), "bytes")

	// Receiver: decapsulate the ciphertext it was sent.
	ssReceiver, err := dk.Decapsulate(ct)
	fmt.Println("secrets match:", bytes.Equal(ssSender, ssReceiver), "err:", err)

	// Derive purpose-bound keys from the secret instead of using it raw everywhere.
	key, _ := hkdf.Key(sha256.New, ssReceiver, nil, "files v1 aes-256-gcm", 32)
	fmt.Println("derived AES-256 key:", len(key), "bytes")
}

// Output:
// encapsulation key: 1184 bytes; private seed: 64 bytes
// ciphertext: 1088 bytes; shared secret: 32 bytes
// secrets match: true err: <nil>
// derived AES-256 key: 32 bytes
```
*Go 1.24's standard library crypto/mlkem (real output). Go offers ML-KEM-768 and ML-KEM-1024. It stores the decapsulation key as the 64-byte (d, z) seed. crypto/hkdf derives a purpose-bound AES-256 key for an AEAD (authenticated encryption with associated data).*

**Animation: Encrypting to a public key with ML-KEM plus an AEAD**
1. The receiver runs KeyGen, keeps the 64-byte seed secret and publishes ek, ideally inside a certificate or signed record so the sender knows whose key it is.
2. The sender checks ek (parsing does the modulus check), runs Encaps, derives an AES key with HKDF and encrypts the message with AES-GCM.
3. One message carries the 1088-byte KEM ciphertext and the AEAD ciphertext. The ML-KEM ciphertext can also go in the AEAD's associated data.
4. The receiver decapsulates, derives the same key and opens the AEAD. The tag check proves the message and the key both arrived intact.
5. If a network attacker flips a bit in ct, Decaps still returns 32 bytes (implicit rejection), but the wrong ones: the AEAD tag check fails and the message is rejected.

```
package main

import (
	"bytes"
	"crypto/mlkem"
	"fmt"
)

func main() {
	dk, _ := mlkem.GenerateKey768()
	ek := dk.EncapsulationKey().Bytes()
	ss, ct := dk.EncapsulationKey().Encapsulate()

	// 1. A ciphertext changed in transit: Decapsulate does NOT return an
	//    error (implicit rejection). It returns an unrelated secret, so the
	//    AEAD tag check on the first message is what fails.
	bad := bytes.Clone(ct)
	bad[0] ^= 0x01
	ss2, err := dk.Decapsulate(bad)
	fmt.Println("tampered ct: err =", err, "| same secret =", bytes.Equal(ss, ss2))

	// 2. Wrong length is rejected outright.
	_, err = dk.Decapsulate(ct[:1000])
	fmt.Println("short ct:   ", err)

	// 3. An encapsulation key holding a coefficient >= q (3329) fails the
	//    FIPS 203 modulus check when it is parsed.
	odd := bytes.Clone(ek)
	odd[0], odd[1] = 0xFF, odd[1]|0x0F // first 12-bit coefficient = 4095
	_, err = mlkem.NewEncapsulationKey768(odd)
	fmt.Println("bad ek:     ", err)
}

// Output:
// tampered ct: err = <nil> | same secret = false
// short ct:    mlkem: invalid ciphertext length
// bad ek:      mlkem: invalid polynomial encoding
```
*The three ways that bad input appears in Go's crypto/mlkem (real output). Only the tampered ciphertext is silent. For this reason, an authenticated step always follows ML-KEM.*

```
openssl genpkey -algorithm ML-KEM-768 -out dk.pem
openssl pkey -in dk.pem -pubout -out ek.pem
openssl pkeyutl -encap -pubin -inkey ek.pem -out ct.bin -secret ss_sender.bin
openssl pkeyutl -decap -inkey dk.pem -in ct.bin -secret ss_receiver.bin
wc -c ct.bin ss_sender.bin
cmp ss_sender.bin ss_receiver.bin && echo "shared secrets match"
openssl pkey -in dk.pem -text -noout | grep -E "seed|Private"

# Output:
#     1088 ct.bin
#       32 ss_sender.bin
#     1120 total
# shared secrets match
# ML-KEM-768 Private-Key:
# seed:
```
*The same flow with the OpenSSL 4.1 command line (real output). OpenSSL 3.5 added ML-KEM. By default, its private-key file holds both the seed and the expanded key, and -text prints the seed first.*

> **warn:** Two misconceptions:
> 
> - "**ML-KEM encrypts my message**": no. ML-KEM transports a fresh random secret. An AEAD keyed from that secret encrypts your data. Standards such as HPKE (Hybrid Public Key Encryption, RFC 9180) package this KEM-then-AEAD pattern with the details done right.
> - "**Decapsulate returned no error, so the ciphertext is genuine**": no. Because of implicit rejection, a forged ciphertext also returns 32 bytes.

> **tip:** Defender view.
> 
> - **Prevent**: Pin library versions that implement final FIPS 203, not pre-standard Kyber, which is incompatible. Default to ML-KEM-768. Keep decapsulation keys and seeds in a KMS (key management service) or HSM.
> - **Detect**: Log algorithm identifiers and key-parse failures. A burst of invalid encapsulation keys or wrong-length ciphertexts is either a bug or probing.
> - **Respond**: Rotate static KEM keys after any suspected exposure, as you would any private key.

**Quiz:** Your Go service decapsulates an incoming ciphertext and gets no error. What does the result tell you?
A. The ciphertext came from the holder of the encapsulation key
B. You have authenticated the sender
C. Only that the ciphertext had the right length; a tampered one also returns a 32-byte secret, so integrity comes from the AEAD or protocol that follows
D. Both sides have confirmed the shared secret

*Answer:* C. Only that the ciphertext had the right length; a tampered one also returns a 32-byte secret, so integrity comes from the AEAD or protocol that follows. ML-KEM uses implicit rejection: invalid ciphertexts give a pseudorandom secret, not an error. Only a later MAC or AEAD check, or a key confirmation step in the protocol, shows that both sides hold the same key.

**Quiz:** A protocol needs a separate key for each direction, from one ML-KEM shared secret. What is the right approach?
A. Derive each key with HKDF (or another approved KDF) using a distinct label such as 'client to server v1'
B. Split the 32 bytes into two 16-byte keys
C. Use the 32-byte secret for both directions
D. Encrypt the secret with itself

*Answer:* A. Derive each key with HKDF (or another approved KDF) using a distinct label such as 'client to server v1'. FIPS 203 says that you shall derive further keys in an approved way (SP 800-108 or SP 800-56C). Distinct labels give independent keys, and each label binds its key to one purpose.

## Lesson 9: KyberSlash: when one division leaks the key

A correct algorithm can still leak its key through **timing**: the time that an operation takes. At the end of 2023, it became known that many Kyber libraries divided a **secret** number by the public constant $q$. The official reference code did the same.

Several researchers documented the bug: Daniel J. Bernstein, Karthikeyan Bhargavan, Shivam Bhasin, Anupam Chattopadhyay, Tee Kiah Chia, Matthias J. Kannwischer, Franziskus Kiefer, Thales Paiva, Prasanna Ravi and Goutam Tamvada. They named the bug [KyberSlash](https://kyberslash.cr.yp.to/). The slash is the division sign.

The division sits in the step that you did by hand in lesson 6. For each coefficient $t$, decryption asks "is this nearer 0 or $q/2$?" The code computes the answer as $\lfloor (2t + \lfloor q/2 \rfloor)/q \rfloor \bmod 2$. On many CPUs, a division instruction takes a different number of cycles depending on its operands. So the decryption time depends on secret values.

- **KyberSlash1** is this division in decryption. **KyberSlash2** is similar divisions in the compression step of encryption. Decapsulation also runs that step on secret data.
- The authors' [paper](https://kyberslash.cr.yp.to/papers.html) (CHES 2025 best paper) recovered complete Kyber secret keys on a Raspberry Pi 2 and an Arm Cortex-M4. KyberSlash2 took only minutes, and KyberSlash1 took a few hours.
- The maintainers patched the reference code on 1 December 2023 (KyberSlash1) and 30 December 2023 (KyberSlash2).

```
/* Kyber reference code, poly_tomsg(): is coefficient t nearer 0 or q/2?
   t is SECRET (it comes from decrypting with the private key). */

/* Before (until 1 Dec 2023): division by the public q = 3329 */
t = (((t << 1) + KYBER_Q/2)/KYBER_Q) & 1;

/* After: the same bit with a multiply and a shift, no division */
t <<= 1;
t += 1665;
t *= 80635;
t >>= 28;
t &= 1;
```
*The vulnerable line and its fix, from the KyberSlash FAQ and the current pq-crystals reference poly.c. The fix multiplies by 80635 and shifts right by 28. This multiply-and-shift approximates division by 3329 closely enough to give the identical bit for every possible t.*

**Animation: Why the time depends on t (simplified model of an AMD Zen 2)**
1. Six possible secret coefficients t (0 to 3328) reaching the rounding step during decryption.
2. The numerator 2t + 1664 is what gets divided by 3329.
3. The result bit: 1 when t is near q/2, 0 when t is near 0 or near q. This is the correct, intended output.
4. The FAQ reports that on AMD Zen 2 division takes one more cycle once the numerator reaches 8192. The time now depends on t itself, not only on the output bit.
5. An attacker who controls ciphertexts and times many decapsulations can turn such differences into key bits. The fix removes the division, so every t takes the same time.

```
# Check that the patched, division-free line computes exactly the same bit
# as the old division for every coefficient value t in 0..q-1.
q = 3329
old = lambda t: (((t << 1) + q // 2) // q) & 1           # secret / public: variable time on some CPUs
new = lambda t: ((((t << 1) + 1665) * 80635) >> 28) & 1  # multiply and shift only
print("identical for all t:", all(old(t) == new(t) for t in range(q)))
print("bit for t = 0, 832, 833, 1664, 2496, 2497, 3328:",
      [new(t) for t in (0, 832, 833, 1664, 2496, 2497, 3328)])

# Output:
# identical for all t: True
# bit for t = 0, 832, 833, 1664, 2496, 2497, 3328: [0, 0, 1, 1, 1, 0, 0]
```
*An exhaustive check of the fix (Python 3, real output). The check verifies the arithmetic only. Python itself is not constant-time, so test the timing on the compiled C.*

> **warn:** Constant time is a property of the **machine code**, not the source. The FAQ notes three cases:
> 
> - On Intel and AMD, gcc -O3 turns this division by a constant into a multiplication. gcc -Os keeps a division instruction.
> - On RISC-V, both settings keep the division instruction.
> - On the Raspberry Pi 2, the compiler called a software division routine that branches on its inputs.
> 
> Some CPUs even multiply in variable time. Test the binary you ship, on the CPUs you ship to.

**Which systems were at risk.** The FAQ says that the use of each key only once blocks the published demos, though the FAQ still says "patch now". TLS key exchange uses fresh ephemeral keys. Cloudflare noted that KyberSlash did not affect Kyber as used in TLS.

The exposed case is a **static decapsulation key** (a long-term key used for many decapsulations). An attacker can make that key decapsulate many chosen ciphertexts while they time it. Examples are a server's long-term KEM key, a messaging prekey reused for many sessions, and an embedded device.

> **tip:** Defender view.
> 
> - **Prevent**: Use libraries free of secret divisions. The [KyberSlash libraries page](https://kyberslash.cr.yp.to/libraries.html) lists patch dates. Run variable-time checkers in CI. The authors patched Valgrind (a runtime checker) and ran it over 1000+ SUPERCOP implementations.
> - **Detect**: Check your SBOM (software bill of materials) for affected library versions.
> - **Respond**: Upgrade, then rotate static ML-KEM keys that served untrusted clients.

**Quiz:** Which deployment was most exposed to KyberSlash?
A. A browser doing hybrid TLS with a fresh key share per connection
B. A laptop verifying ML-DSA signatures
C. A server that only encapsulates to clients' keys
D. An embedded device with one long-term Kyber decapsulation key that decapsulates ciphertexts from anyone on the network

*Answer:* D. An embedded device with one long-term Kyber decapsulation key that decapsulates ciphertexts from anyone on the network. The attack needs many timed decapsulations under the same secret key. Ephemeral TLS keys prevent those repeated decapsulations. A static key that attackers can reach does not prevent them.

**Quiz:** Why does the change from / to multiply-and-shift fix KyberSlash?
A. Multiplication is faster, so timing differences are too small to measure
B. It changes the output so attackers cannot predict it
C. On many CPUs, the division instruction's running time depended on its secret operand; multiply-and-shift computes the same bit without that instruction
D. It adds random delays

*Answer:* C. On many CPUs, the division instruction's running time depended on its secret operand; multiply-and-shift computes the same bit without that instruction. The fix removes the data-dependent instruction and still produces the identical bit for every t. The FAQ still warns that a few CPUs have variable-time multipliers. So the target hardware matters.

## Lesson 10: ML-DSA: lattice signatures that sometimes start over

**Schnorr in one paragraph.** FIPS 204 explains ML-DSA through the older Schnorr signature over a discrete-log group: generator $g$, private key $x$ and public key $y = g^x$. The signer **commits** to a random $r$ by computing $g^r$, then gets a **challenge** $c$ and sends the **response** $s = r - cx$. A verifier checks that $g^s y^c = g^r$. The **Fiat-Shamir** trick (from Amos Fiat and Adi Shamir, 1986) replaces the verifier's random challenge with a hash of the commitment and the message. So the signer can sign alone.

**ML-DSA** (Module-Lattice-Based Digital Signature Algorithm, FIPS 204, from CRYSTALS-Dilithium) runs the same pattern over module lattices. The core of the public key is $t = A s_1 + s_2$ with small secret vectors $s_1, s_2$. That key is an MLWE instance, as in ML-KEM. FIPS 204 bases security on MLWE and a variant of MSIS (Module Short Integer Solution: the problem of finding a short non-zero $z$ with $Az = 0$).

**Fiat-Shamir with aborts** is Vadim Lyubashevsky's 2009 technique and the basis of Dilithium. To sign:

1. Pick a short random mask $y$.
2. Commit to the high bits $w_1$ of $Ay$.
3. Hash the commitment with the message to get a small challenge $c$.
4. Respond with $z = y + c s_1$.

A verifier checks that $z$ is short and that $Az - ct$ matches the commitment. But $z$ leans in a direction related to $s_1$. If the signer published every $z$, the key would leak over many signatures.

The fix is **rejection sampling**. The signer checks every coefficient of $z$ (and of a second value involving $s_2$). If any coefficient is too big, the signer **discards the attempt and starts again** with a new $y$. Then the published signatures look independent of the key. FIPS 204 lists the expected number of attempts: 4.25 for ML-DSA-44, 5.1 for ML-DSA-65 and 3.85 for ML-DSA-87.

**Animation: ML-DSA signing, simplified from FIPS 204 Algorithms 2 and 7**
1. The message is prefixed with 0, the context length and the context string, then hashed with tr, a hash of the public key. Binding the public key is part of ML-DSA's design.
2. Hedged signing (the default): fresh randomness rnd plus the secret K from the private key make the per-message seed. A broken RNG alone does not expose the key.
3. Attempt 1: derive the mask y, compute the commitment w1, hash it into the challenge c and form z = y + c s1 (c times s1).
4. z has a coefficient outside the allowed range, so publishing it could leak s1. Abort: advance kappa and loop. Nothing from this attempt leaves the signer.
5. Attempts 2 and 3 in this illustration: new masks, new challenges. The number of tries here is made up; on average ML-DSA-65 needs 5.1.
6. Success: compute the hint h that lets the verifier rebuild w1 from the compressed public key, and output the signature (3309 bytes for ML-DSA-65).

**Options you will see in APIs.**

- **Hedged vs deterministic.** The default mixes fresh randomness into each signature, while the deterministic variant sets rnd to 32 zero bytes. FIPS 204 allows the deterministic variant, but warns that it makes fault and side-channel attacks harder to defend against. Compare crypto-building-blocks: ECDSA collapses if its per-message secret repeats (the PS3 case). ML-DSA also derives its seed from the secret $K$, so a weak RNG alone does not leak the key.

- **Context string.** The context string is up to 255 bytes, and the signer signs it along with the message. A different context per purpose (firmware, login, documents) stops a verifier from accepting a signature for one use in another use.

- **Pure vs HashML-DSA.** Pure ML-DSA signs the message itself and is the usual choice. HashML-DSA signs a pre-computed digest with a domain-separated encoding, for cases such as huge files. IR 8547 says the digest must be at least as strong as the parameter set.

```
# Signer: generate an ML-DSA-65 key once and keep sk.pem in an HSM or vault
openssl genpkey -algorithm ML-DSA-65 -out sk.pem
openssl pkey -in sk.pem -pubout -out pk.pem
printf 'firmware 1.4.2' > fw.bin

# Sign with a context string that names the purpose (domain separation)
openssl pkeyutl -sign -rawin -inkey sk.pem -in fw.bin -out fw.sig \
  -pkeyopt context-string:fw-update-v1
wc -c < fw.sig

# Verifier: same key, same context: accepted
openssl pkeyutl -verify -rawin -pubin -inkey pk.pem -in fw.bin \
  -sigfile fw.sig -pkeyopt context-string:fw-update-v1

# Same signature presented for a different purpose: rejected
openssl pkeyutl -verify -rawin -pubin -inkey pk.pem -in fw.bin \
  -sigfile fw.sig -pkeyopt context-string:login-v1 2>/dev/null

# Output:
#     3309
# Signature Verified Successfully
# Signature Verification Failure
```
*ML-DSA-65 with a context string, using the OpenSSL 4.1 command line (real output; we hide the error detail line). The same signature fails verification under a different context.*

**Animation: Signature and public-key sizes (bytes)**
1. Signature sizes measured with OpenSSL 4.1: 64, 71 (DER-encoded, varies by a byte or two), 256, then 2420, 3309 and 4627 for ML-DSA.
2. Public keys (raw): 32, 65, 256 (the modulus), then 1312, 1952 and 2592. ML-DSA private keys are 2560 to 4896 bytes in full form, or a 32-byte seed.

**Quiz:** Why does ML-DSA signing sometimes discard its work and start again?
A. The random number generator failed
B. A candidate response z (or a related value) is too large, and publishing it would leak information about the secret vectors; rejection keeps signatures independent of the key
C. The message was too long
D. The context string was invalid

*Answer:* B. A candidate response z (or a related value) is too large, and publishing it would leak information about the secret vectors; rejection keeps signatures independent of the key. This rejection is the 'aborts' in Fiat-Shamir with aborts. The signer releases only responses inside a safe range. FIPS 204 lists the expected number of attempts per parameter set.

**Quiz:** Someone replays a firmware signature made with context 'fw-update-v1' to a login service. The service verifies with context 'login-v1' and the same public key. What happens?
A. It fails, because the context is part of the signed data
B. It verifies, because the key and message match
C. It verifies only for ML-DSA-87
D. It fails only if the signer used deterministic mode

*Answer:* A. It fails, because the context is part of the signed data. The signed message is 0 || len(ctx) || ctx || M, so a different context gives a different message. The OpenSSL run above shows exactly this failure.

## Lesson 11: SLH-DSA, LMS and XMSS: signatures from hash functions alone

Hash-based signatures need no new math. If the hash function is secure, the signatures are secure too. That makes them the most conservative post-quantum choice. The price is size or bookkeeping.

The building block is a **hash chain**. Take a secret $x$, hash it 15 times, and publish the end $H^{15}(x)$. To sign a digit $d$ from 0 to 15, reveal $H^{d}(x)$. The verifier hashes $15 - d$ more times and checks that the result is the published end.

The hash chain has one problem: anyone can hash **forward**. From a signature on 5, a forger can produce a signature on 6. The fix is a **checksum** chain that the signer signs alongside the digit. The checksum chain signs $15 - d$. So a higher digit needs a lower checksum, and a lower checksum needs a backward hash, which is infeasible. NIST SP 800-208 explains the checksum this way.

WOTS+ (Winternitz One-Time Signature Plus) in FIPS 205 does the same for a whole digest. It uses $2n + 3$ chains of 16 positions (15 hash steps). That is 35 chains when $n$ = 16 bytes.

```
# TOY Winternitz-style one-time signature over ONE base-16 digit plus its
# checksum, to show hash chains. Real WOTS+ (FIPS 205) signs 2n+3 digits
# with keyed, address-separated hashes. Never use this outside a lesson.
import hashlib, os
W = 16                                   # chain length (digits 0..15)

def H(x, times):                         # walk 'times' steps down a hash chain
    for _ in range(times):
        x = hashlib.sha256(x).digest()[:16]
    return x

sk = [os.urandom(16), os.urandom(16)]    # chain starts: digit chain, checksum chain
pk = [H(s, W - 1) for s in sk]           # chain ends are public

def sign(digit):
    checksum = (W - 1) - digit           # raising the digit lowers the checksum
    return [H(sk[0], digit), H(sk[1], checksum)]

def verify(digit, sig):
    checksum = (W - 1) - digit
    return [H(sig[0], W - 1 - digit), H(sig[1], W - 1 - checksum)] == pk

sig = sign(5)
print("sign digit 5: reveal step 5 of chain A and step 10 of chain B")
print("verify(5): ", verify(5, sig))
print("verify(6): ", verify(6, sig))    # same signature, different digit

# Output:
# sign digit 5: reveal step 5 of chain A and step 10 of chain B
# verify(5):  True
# verify(6):  False
```
*A toy one-digit Winternitz signature in Python 3 (real output). The checksum chain stops the forgery: a signature on 5 does not verify as a signature on 6.*

**From one-time to many-time: Merkle trees.** Put many one-time public keys at the leaves of a binary hash tree (a Merkle tree). Publish only the root. A signature is a one-time signature plus the **authentication path**: the sibling hashes that the verifier needs to recompute the root.

**XMSS** (eXtended Merkle Signature Scheme) and **LMS** (Leighton-Micali Signatures) work this way. NIST SP 800-208 (2020) standardises both. Their cost is **state**: the signer must remember which leaves are used. If the signer signs two different messages with the same one-time key, an attacker can forge signatures.

**Animation: A Merkle tree of four one-time keys**
1. Four one-time public keys L0 to L3 at the leaves; pairs are hashed up to a single root. The root (with a public seed) is the whole public key: 32 bytes for SLH-DSA level 1.
2. Sign a message with one-time key L2. The signature carries the WOTS+ signature and identifies leaf 2.
3. Authentication path: the verifier receives L3 and H(L0 || L1), rebuilds H(L2 || L3) and then the root, and compares it with the public key.
4. Stateful schemes (LMS, XMSS): the signer must record that leaf 2 is spent before releasing the signature. Next time it must use leaf 3.
5. SLH-DSA removes the state: a tree of trees (hypertree) certifies 2^63 to 2^68 few-time FORS keys, and the message hash picks one pseudorandomly.

**SLH-DSA** (Stateless Hash-Based Digital Signature Algorithm, FIPS 205, from SPHINCS+) has no state. It pays for that with sheer size. Its key pair conceptually holds $2^{63}$ to $2^{68}$ keys for **FORS** (Forest of Random Subsets, a few-time scheme). A hypertree of XMSS trees certifies these keys. Each signature uses a FORS key that the message hash picks pseudorandomly. Occasional reuse is safe because FORS tolerates a few signatures per key.

Parameter sets allow $2^{64}$ signatures per key pair. FIPS 205 notes that this many signatures would take over 58 years at 10 billion signatures per second. The "s" sets are small but slow to sign. The "f" sets are fast but larger.

**Animation: Signature size and speed (OpenSSL 4.1, Apple M5 Pro, one core)**
1. Signature bytes: 64, 3309, 7856 and 17088. The two SLH-DSA sets trade size for speed. Public keys: 32, 1952, 32 and 32 bytes.
2. Signatures per second measured with openssl speed: about 65,700, 3,190, 17 and 350. SLH-DSA-128s needs about 60 ms per signature on this machine.
3. Verifications per second: about 26,500, 16,600, 16,900 and 5,900. Verifying is cheap for all of them, which suits keys that sign rarely and are checked often.

**Stateful keys in practice.** SP 800-208 requires hardware cryptographic modules for LMS and XMSS keys. The module must generate and use the keys, and it must never export private keys, even encrypted. SP 800-208 also requires the signer to update the state in non-volatile memory **before** it releases a signature. It warns that an ordinary file write may sit in a cache, and a crash can lose it. It recommends monotonic counters where available.

A restore from backup or a cloned signing machine rolls the counter back, and that is exactly how reuse happens. So NIST and IR 8547 aim stateful schemes at narrow uses such as firmware signing.

```
import hashlib, os

STATE = "lms_state.txt"                       # index of the next unused one-time key

def ots_sign(leaf, msg):                      # stand-in for a real LMS/XMSS signer
    return hashlib.sha256(b"%d|" % leaf + msg).hexdigest()[:16]

def read_index():
    return int(open(STATE).read()) if os.path.exists(STATE) else 0

def sign_unsafe(msg):
    leaf = read_index()
    sig = ots_sign(leaf, msg)                 # signature can leave the box...
    open(STATE, "w").write(str(leaf + 1))     # ...before the new index is durable
    return leaf, sig                          # crash here: leaf is used again later

def sign_safe(msg):
    leaf = read_index()
    tmp = STATE + ".tmp"
    with open(tmp, "w") as f:                 # 1. reserve the leaf first
        f.write(str(leaf + 1)); f.flush(); os.fsync(f.fileno())
    os.replace(tmp, STATE)                    # atomic rename
    dfd = os.open(".", os.O_RDONLY); os.fsync(dfd); os.close(dfd)
    return leaf, ots_sign(leaf, msg)          # 2. only now sign and release

print(sign_safe(b"firmware 1.4.2"), sign_safe(b"firmware 1.4.3"))

# Output:
# (0, 'cf22c26560add01e') (1, 'cd3a1769e27fdd73')
```
*Vulnerable and fixed order of steps for a stateful signer (Python 3, real output; ots_sign is a stand-in). The fix reserves the leaf durably, with fsync and an atomic rename, before any signature exists.*

> **tip:** How to choose:
> 
> - **ML-DSA** is NIST's general-purpose default.
> - **SLH-DSA** suits long-lived roots of trust. Use it for the fewest assumptions if you can afford big, slow signatures.
> - **LMS/XMSS** suit firmware signing in an HSM (hardware security module) with strict state control.
> - **FN-DSA** (from Falcon, still in standardisation) has the smallest lattice signatures. But Cloudflare warns that safe signing needs constant-time floating-point arithmetic, which is hard to implement.

**Quiz:** Your firmware signer uses LMS on a virtual machine. After a crash, operations staff restore the machine from last night's snapshot. What is the risk?
A. None: LMS is stateless
B. The public key changes
C. Signatures become larger
D. The restored state points at one-time keys that were already used. The next signatures reuse them, and an attacker who sees both can forge signatures.

*Answer:* D. The restored state points at one-time keys that were already used. The next signatures reuse them, and an attacker who sees both can forge signatures.. A state rollback is the classic way that stateful hash-based keys get reused. SP 800-208 requires signing in a hardware module that does not export keys. Where that is impractical, use stateless SLH-DSA.

**Quiz:** Why does SLH-DSA not need to track state?
A. It uses each one-time key exactly once by keeping a counter in the public key
B. Each signature uses a few-time FORS key picked pseudorandomly from an enormous set. FORS stays secure even if a key is occasionally picked twice.
C. It is a lattice scheme
D. It refuses to sign the same message twice

*Answer:* B. Each signature uses a few-time FORS key picked pseudorandomly from an enormous set. FORS stays secure even if a key is occasionally picked twice.. SLH-DSA has 2^63 to 2^68 FORS keys with few-time security. Random selection makes harmful reuse negligible for up to 2^64 signatures. The cost is signature size: 7856 bytes even for the small level-1 set.

## Lesson 12: Hybrid designs: combiners, Signal, iMessage and SSH

The tls-pki course showed the hybrid group X25519MLKEM768. Both shares travel in one key_share, and HKDF-Extract takes the two 32-byte secrets concatenated. A hybrid aims to stay secure if **either** component is unbroken (RFC 9954). Whether a hybrid achieves that depends on the **combiner**, the function that merges the secrets.

**Why plain concatenation is fine inside TLS 1.3.** RFC 9954 relies on two facts:

- Every share and secret has a **fixed length** once the client and server negotiate the group. So the concatenation is unambiguous.
- The TLS key schedule mixes the secrets with a hash of the whole handshake **transcript**. The transcript includes both public shares and ciphertexts.

Under those conditions, the construction matches a combiner proven secure. RFC 10024 adds a warning: the analysis "relies crucially on the TLS 1.3 message transcript, and one cannot assume a similar hybridization is secure in other protocols."

**Outside TLS, include more than the secrets.** NIST SP 800-227 shows a limit of the simple combiner $K = \mathrm{KDF}(K_1, K_2)$. In general, this combiner does not keep the IND-CCA security of the stronger component, whatever KDF you use. SP 800-227 recommends that you also hash the ciphertexts and encapsulation keys. Add a **domain separator**: a label that names the exact construction.

IR 8547 lets a FIPS-validated system use a hybrid if one input comes from an approved scheme. SP 800-56C allows the shared secret $Z' = Z \,\|\, T$ when $Z$ comes from an approved scheme. NIST plans to let $Z$ come from ML-KEM and to allow either order. So RFC 10024 puts the ML-KEM secret **first** in X25519MLKEM768, because ML-KEM is the approved part. RFC 10024 puts the ECDH secret first in SecP256r1MLKEM768, whose P-256 half is approved.

$$
K = \mathrm{SHA3\text{-}256}\left(K_1 \,\|\, K_2 \,\|\, c_1 \,\|\, c_2 \,\|\, ek_1 \,\|\, ek_2 \,\|\, \text{label}\right)
$$
*The shape that SP 800-227 describes for keeping IND-CCA security. It hashes both secrets, both ciphertexts, both encapsulation keys and a label that names the scheme. All inputs are fixed-length.*

```
package main

import (
	"bytes"
	"crypto/ecdh"
	"crypto/mlkem"
	"crypto/rand"
	"crypto/sha3"
	"fmt"
)

// SP 800-227 style combiner: hash BOTH secrets AND both ciphertexts and keys,
// plus a label naming this exact construction. All inputs are fixed-length.
func combine(k1, k2, c1, c2, ek1, ek2 []byte) []byte {
	h := sha3.New256()
	for _, part := range [][]byte{k1, k2, c1, c2, ek1, ek2} {
		h.Write(part)
	}
	h.Write([]byte("example-app hybrid MLKEM768+X25519 v1"))
	return h.Sum(nil)
}

func main() {
	// Receiver publishes two keys.
	dkPQ, _ := mlkem.GenerateKey768()
	skEC, _ := ecdh.X25519().GenerateKey(rand.Reader)
	ekPQ, ekEC := dkPQ.EncapsulationKey().Bytes(), skEC.PublicKey().Bytes()

	// Sender: one ML-KEM encapsulation plus one ephemeral X25519.
	pq, _ := mlkem.NewEncapsulationKey768(ekPQ)
	k1, c1 := pq.Encapsulate()
	eph, _ := ecdh.X25519().GenerateKey(rand.Reader)
	k2, _ := eph.ECDH(skEC.PublicKey())
	c2 := eph.PublicKey().Bytes()
	sender := combine(k1, k2, c1, c2, ekPQ, ekEC)

	// Receiver recomputes both halves.
	r1, _ := dkPQ.Decapsulate(c1)
	peer, _ := ecdh.X25519().NewPublicKey(c2)
	r2, _ := skEC.ECDH(peer)
	receiver := combine(r1, r2, c1, c2, ekPQ, ekEC)

	fmt.Println("sent:", len(c1)+len(c2), "bytes; keys match:", bytes.Equal(sender, receiver))
}

// Output:
// sent: 1120 bytes; keys match: true
```
*A hybrid KEM for your own protocol in Go 1.24 (real output). The listing ignores errors only to stay short. Production code must check every error.*

**Case: Signal's PQXDH (September 2023).** Signal's asynchronous handshake is X3DH (Extended Triple Diffie-Hellman). X3DH lets Alice start a chat while Bob is offline, with keys that Bob uploaded earlier.

[PQXDH](https://signal.org/docs/specifications/pqxdh/) (Post-Quantum Extended Diffie-Hellman) adds a signed post-quantum prekey (a key that Bob uploads in advance). Alice encapsulates to this prekey with CRYSTALS-Kyber-1024. Alice then mixes the result into the session key, $SK = \mathrm{KDF}(DH_1 \| DH_2 \| DH_3 \| DH_4 \| SS)$.

The specification says that this design defends against harvest-now-decrypt-later. In that revision, mutual authentication still relies on the discrete-log problem. Bob's one-time KEM prekeys can run out. Then Alice uses a **last-resort** prekey that can serve many sessions. That reuse is one reason the KEM must be IND-CCA secure (lesson 7).

**Animation: PQXDH: starting a post-quantum chat with someone offline**
1. Bob uploads an identity key, a signed curve prekey, signed Kyber prekeys (one-time ones plus a last-resort one) and one-time curve prekeys.
2. Alice fetches a prekey bundle and verifies Bob's signatures on the prekeys. If any check fails, Alice aborts.
3. Alice computes up to four X25519 results and one Kyber encapsulation, and derives SK = KDF(DH1 || DH2 || DH3 || DH4 || SS).
4. Alice's first message carries Alice's identity and ephemeral keys, the Kyber ciphertext, prekey identifiers and the first AEAD-encrypted message.
5. Bob repeats the DH computations, decapsulates the ciphertext and gets the same SK. A recorded session now needs both X25519 and Kyber broken.

**What came next.** Signal's [Sparse Post Quantum Ratchet](https://signal.org/blog/spqr/) (SPQR, October 2025) keeps adding fresh ML-KEM secrets during a conversation, not only at the start. SPQR mixes these secrets with the existing Double Ratchet (Signal's per-message key update) into a "Triple Ratchet". ML-KEM-768 keys and ciphertexts are over 1000 bytes each, against 32 bytes for ECDH. So SPQR splits them across messages with erasure codes. Erasure codes let the receiver rebuild a key from enough of the chunks.

Apple's [iMessage PQ3](https://security.apple.com/blog/imessage-pq3/) (February 2024, iOS 17.4) registers a Kyber-1024 key next to a P-256 ECDH key for each device. An ECDSA key in the Secure Enclave (Apple's on-chip key store) signs both keys. PQ3 rekeys with post-quantum material periodically, not on every message. Douglas Stebila of the University of Waterloo analysed PQ3. Stebila found its keys secure as long as either the ECDH problem or Kyber holds.

**SSH moved first.** OpenSSH has used a post-quantum hybrid by default since [version 9.0](https://www.openssh.com/pq.html) (April 2022). The first default was sntrup761x25519-sha512, which pairs X25519 with the lattice-based KEM sntrup761. Version 9.9 added mlkem768x25519-sha256, and version 10.0 (April 2025) made it the default. Version 10.1 warns when a connection uses a non-post-quantum key exchange.

```
ssh -V
ssh -Q kex | grep -E 'mlkem|sntrup'

# Output:
# OpenSSH_10.3p1, LibreSSL 3.3.6
# sntrup761x25519-sha512
# sntrup761x25519-sha512@openssh.com
# mlkem768x25519-sha256
```
*Check which post-quantum key exchanges your SSH client supports (real output on a macOS test machine). Run ssh -Q kex on servers too. Or use ssh -v to see what a connection negotiated.*

> **key:** Hybrid means "secure if either part holds", but only with a sound combiner. Inside TLS 1.3 and SSH, the protocol transcript makes simple concatenation safe. In your own protocol, hash both secrets together with both ciphertexts, both public keys and a label. Keep every input fixed-length.

**Quiz:** You design a file-encryption format that combines X25519 and ML-KEM-768. Which key derivation is the safest choice?
A. K = K1 XOR K2
B. K = SHA-256(K1 || K2), because concatenation is what TLS does
C. K = SHA3-256(K1 || K2 || c1 || c2 || ek1 || ek2 || label naming the format and version)
D. K = K1 alone, with K2 sent as a backup

*Answer:* C. K = SHA3-256(K1 || K2 || c1 || c2 || ek1 || ek2 || label naming the format and version). TLS 1.3 concatenation is safe because TLS hashes the transcript. A standalone format has no transcript. SP 800-227 shows that KDF(K1, K2) alone does not generically preserve IND-CCA security. A derivation that binds the ciphertexts, the keys and a domain label does preserve it.

**Quiz:** PQXDH protects a chat recorded today against a future quantum computer. What does its 2023 revision NOT yet protect against?
A. Impersonation by an attacker with a quantum computer at the time of the handshake, because authentication still relies on discrete logs
B. Passive recording of the initial handshake
C. Loss of Bob's one-time prekeys
D. Message reordering

*Answer:* A. Impersonation by an attacker with a quantum computer at the time of the handshake, because authentication still relies on discrete logs. The specification states that PQXDH gives post-quantum forward secrecy. But PQXDH still relies on the discrete-log problem for mutual authentication. An active attacker needs a quantum computer during the handshake, not years later.

## Lesson 13: Rolling it out: browsers, middleboxes and big certificates

**The road to default-on** (from Cloudflare's 2025 timeline and Chrome's announcements):

- July 2016: Google ran its first post-quantum experiment in Chrome. NIST's competition began the same year.
- June 2018: Cloudflare and Google ran a joint experiment.
- October 2022: Cloudflare enabled post-quantum key agreement on its servers by default.
- August 2023: Chrome 116 added X25519Kyber768. Chrome ramped it to 10% of desktop users in November 2023. Chrome enabled it by default on desktop in March 2024.
- August 2024: Go enabled post-quantum key agreement by default.
- November 2024: Chrome 131 switched to the standard X25519MLKEM768 and enabled it on Android. Firefox enabled it on desktop.
- April 2025: OpenSSL made post-quantum key agreement the default.
- Autumn 2025: Apple's iOS, iPadOS and macOS 26 made it the default.

Chrome's switch teaches a lesson about identifiers. The final ML-KEM is incompatible with the Kyber draft. So the TLS code point (the number that names the group) changed from 0x6399 to 0x11EC. Chrome [chose not to offer both](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html), because two post-quantum key shares in one ClientHello (the client's first handshake message) would be too big. During the change-over, servers had to support both code points to keep every client post-quantum.

**Animation: Post-quantum key agreement seen by Cloudflare (percent)**
1. Browser-side adoption: nearly 2% of TLS 1.3 connections to Cloudflare in March 2024; by the last week of October 2025 the majority of human-initiated traffic (drawn as 50, a lower bound).
2. Origin servers behind Cloudflare lag far behind: 0.5% supported post-quantum key agreement in 2023 and 3.7% in 2025. Clients update automatically; servers need someone to act.

**Why it took years: ossification.** Protocol ossification means that software in the path hard-codes assumptions about what traffic looks like. Then the protocol can no longer change. A hybrid ClientHello is over a kilobyte larger and no longer fits in one packet.

The [tldr.fail](https://tldr.fail/) project documents servers that call TCP read() once and get only part of the ClientHello. These servers reject the connection. They do not read the rest or ignore the unknown group. Cloudflare's review says that without these compatibility problems, Chrome would likely have ramped up post-quantum key agreement about five years earlier.

**Animation: The split ClientHello bug**
1. A hybrid ClientHello (over 1200 bytes of key share alone) is split by TCP into two segments.
2. The buggy server parses whatever its first read() returned, sees a truncated message and aborts. The client never gets a fallback.
3. A correct server keeps reading until the whole record arrives. Without post-quantum support it simply picks a classical group it knows; with support it picks the hybrid.

**The second migration: certificates.** Key agreement was the easy part. Cloudflare counts **five signatures and two public keys** in a first visit:

- the root's signature on the intermediate certificate
- the intermediate's public key and its signature on the leaf
- the leaf's public key and its signature on the handshake
- two SCT (signed certificate timestamp) signatures for certificate transparency (from tls-pki)

With ML-DSA-44, that is $5 \times 2420 + 2 \times 1312 = 14{,}724$ bytes, Cloudflare's "15 kB". ECDSA P-256 needs about 450 bytes. RFC 9881 (October 2025) already defines how ML-DSA goes into X.509 certificates.

**Animation: Authentication bytes in a first TLS visit (5 sigs, 2 public keys)**
1. Raw sizes, simplified (encodings add a little): ECDSA 5 x 64 + 2 x 65 = 450; RSA-2048 5 x 256 + 2 x 256 = 1792.
2. ML-DSA-44: 14,724 bytes; ML-DSA-65: 5 x 3309 + 2 x 1952 = 20,449 bytes. That is why Chrome wants to solve certificate size before deploying post-quantum certificates.

```
# Same subject, three key types: compare certificate sizes (DER bytes)
for alg in EC:P-256 ML-DSA-44 ML-DSA-65; do
  case $alg in EC:*) opt="-newkey ec -pkeyopt ec_paramgen_curve:${alg#EC:}";;
               *)    opt="-newkey $alg";; esac
  openssl req -x509 $opt -nodes -keyout k.pem -out c.pem \
      -subj "/CN=api.example.internal" -days 90 2>/dev/null
  printf '%-10s %5s bytes  ' "$alg" "$(openssl x509 -in c.pem -outform DER | wc -c | tr -d ' ')"
  openssl x509 -in c.pem -noout -text | grep -m1 "Signature Algorithm" | sed 's/^ *//'
done

# Output:
# EC:P-256     374 bytes  Signature Algorithm: ecdsa-with-SHA256
# ML-DSA-44   3970 bytes  Signature Algorithm: ML-DSA-44
# ML-DSA-65   5499 bytes  Signature Algorithm: ML-DSA-65
```
*Real certificate sizes from OpenSSL 4.1 for the same subject. One ML-DSA-44 certificate is more than ten times the size of an ECDSA one, and a chain has two or three certificates.*

Cloudflare estimates that adding ML-DSA to its roughly 18 million TLS connections per second would take 2.1 Tbps. That is about 0.5% of its network capacity, so the bandwidth is affordable. Cloudflare's open question is what the extra bytes do to handshake performance.

The leading fix is **Merkle Tree Certificates**. In this proposal, in the common case, a Merkle-tree proof of under 800 bytes replaces every signature except the handshake signature. Cloudflare and Chrome planned to trial the proposal.

In a lab, you can already run a fully post-quantum handshake. OpenSSL 4.1 negotiated the pure ML-KEM group and an ML-DSA-65 certificate between a local s_server and s_client. OpenSSL reported "Signature type: mldsa65" and "Negotiated TLS1.3 group: MLKEM768".

> **tip:** Defender view:
> 
> - **Prevent**: enable X25519MLKEM768 on load balancers, CDNs and origins (the laggards). Test each TLS-terminating box with a ClientHello split across packets.
> - **Detect**: log each connection's negotiated group and track the post-quantum share. Alert on failures seen only with large ClientHellos.
> - **Respond**: Chrome's PostQuantumKeyAgreementEnabled policy can briefly disable post-quantum key agreement. The fix is to repair the broken middlebox (an in-path firewall or proxy).

**Quiz:** Why did browsers take years to turn on post-quantum key agreement by default?
A. ML-KEM was too slow for browsers
B. Some middleboxes and servers assumed that the ClientHello fits in one packet, and failed on the larger hybrid one instead of falling back
C. Certificate authorities refused to issue ML-KEM certificates
D. TLS 1.3 had no way to negotiate new groups

*Answer:* B. Some middleboxes and servers assumed that the ClientHello fits in one packet, and failed on the larger hybrid one instead of falling back. TLS already negotiates groups cleanly, but buggy implementations broke that negotiation. Cloudflare estimates that Chrome would have ramped up about five years earlier without these compatibility issues. ML-KEM itself is fast.

**Quiz:** Compare ML-DSA-44 with ECDSA P-256 in the authentication part of a first TLS visit (5 signatures, 2 public keys). Roughly how many extra bytes does ML-DSA-44 add?
A. About 1.5 kB
B. None: signature sizes are similar
C. About 150 kB
D. About 15 kB

*Answer:* D. About 15 kB. 5 x 2420 + 2 x 1312 = 14,724 bytes, against about 450 bytes. So ML-DSA-44 adds roughly 14 kB. This size is the 'second migration' problem that Merkle Tree Certificates aim to solve.

## Lesson 14: Crypto inventory and agility: finding every RSA before 2030

You cannot migrate what you cannot find. IR 8547 tells organisations to begin with **cryptographic inventories**, migration planning and early deployments. Public-key cryptography hides in more places than TLS:

- SSH
- VPNs (IKE, Internet Key Exchange, and IPsec)
- code and firmware signing
- S/MIME (Secure/Multipurpose Internet Mail Extensions) and PGP (Pretty Good Privacy) email
- document signing
- smart cards and PIV credentials (the US government's Personal Identity Verification cards)
- databases that wrap keys with RSA
- HSMs and TPMs (Trusted Platform Modules)
- vendor appliances
- libraries compiled into products you do not control

**Animation: From discovery to a migration backlog**
1. Four discovery sources. Each finds what the others miss: scans see only what answers on the network, code scans miss vendor boxes, and nobody scans a smart card.
2. Everything lands in one inventory, ideally in a standard format such as a CycloneDX CBOM (Cryptography Bill of Materials): algorithm, key size, where, who owns it.
3. Rank each item: how long the data it protects must stay secret (Mosca's X), whether recorded traffic is exposed (key exchange), and whether the thing can be updated at all.
4. The output is an ordered backlog: HNDL-exposed key exchange first, then long-lived signatures and devices that cannot be patched, then everything else before 2035.

**Network discovery you can run today.** For TLS, record two things for each endpoint. The first is the key-exchange group that the endpoint negotiates, not only the protocol version. The second is the signature algorithm of its certificate. For SSH, list the key exchanges that each server offers.

NIST's NCCoE (National Cybersecurity Center of Excellence) is writing practice guides for this discovery step. [CycloneDX CBOM](https://cyclonedx.org/capabilities/cbom/) gives a standard format for the results. Scan only systems you own or have permission to test.

```
# Inventory: record the key exchange each endpoint negotiates. Two public
# sites are a demo; in practice list only hosts you own or may test.
for hp in www.cloudflare.com:443 example.com:443 localhost:8443; do
  out=$(echo | openssl s_client -connect "$hp" -servername "${hp%:*}" \
        -brief 2>&1)
  kx=$(echo "$out" | sed -n -e 's/^Negotiated TLS1.3 group: //p' \
                            -e 's/^Peer Temp Key: \([^,]*\).*/\1/p')
  case "$kx" in
    *[0-9]MLKEM*) verdict="PQ hybrid" ;;
    MLKEM*)  verdict="PQ only" ;;
    "")      verdict="no TLS 1.3 / unreachable" ;;
    *)       verdict="CLASSICAL: harvest-now risk" ;;
  esac
  printf '%-22s %-16s %s\n' "$hp" "$kx" "$verdict"
done

# Output:
# www.cloudflare.com:443 X25519MLKEM768   PQ hybrid
# example.com:443        X25519MLKEM768   PQ hybrid
# localhost:8443         X25519           CLASSICAL: harvest-now risk
```
*A minimal TLS inventory probe with the OpenSSL 4.1 client (real output). localhost:8443 is a test server limited to X25519. The test server stands in for an internal service without the upgrade.*

**Crypto agility** is, in the words of NIST's 2025 white paper [CSWP 39](https://csrc.nist.gov/pubs/cswp/39/considerations-for-achieving-cryptographic-agility/final), "the capabilities needed to replace and adapt cryptographic algorithms in protocols, applications, software, hardware, firmware, and infrastructures while preserving security and ongoing operations."

In code, crypto agility means four things:

- **Algorithm identifiers travel with data.** Every stored ciphertext, signature and key says which algorithm made it. So old data stays readable after the default changes.
- **One place decides.** Callers ask a registry or crypto service for "the current KEM". Callers never call RSA directly.
- **Policy is configuration.** Allowed and preferred algorithms come from config. So you retire an algorithm with a deploy, not a rewrite.
- **Headroom.** Size database columns, protocol length fields, packet sizes and HSM slots for multi-kilobyte keys and signatures.

```
package main

import (
	"crypto/ecdh"
	"crypto/mlkem"
	"crypto/rand"
	"fmt"
)

// Callers name an algorithm ID; only this file knows the libraries.
type KEM func(peerKey []byte) (secret, ct []byte, err error)

func mlkem768(pk []byte) ([]byte, []byte, error) {
	ek, err := mlkem.NewEncapsulationKey768(pk) // runs the FIPS 203 check
	if err != nil {
		return nil, nil, err
	}
	ss, ct := ek.Encapsulate()
	return ss, ct, nil
}

func x25519(pk []byte) ([]byte, []byte, error) {
	peer, err := ecdh.X25519().NewPublicKey(pk)
	if err != nil {
		return nil, nil, err
	}
	eph, _ := ecdh.X25519().GenerateKey(rand.Reader)
	ss, err := eph.ECDH(peer)
	return ss, eph.PublicKey().Bytes(), err
}

var registry = map[string]KEM{"mlkem768": mlkem768, "x25519": x25519}

// Policy is data: loaded from config, so retiring an algorithm needs no code change.
var allowedForNewData = map[string]bool{"mlkem768": true, "x25519": false}

func Encap(alg string, pk []byte) ([]byte, []byte, error) {
	kem, ok := registry[alg]
	if !ok || !allowedForNewData[alg] {
		return nil, nil, fmt.Errorf("algorithm %q not allowed by policy", alg)
	}
	return kem(pk)
}

func main() {
	dk, _ := mlkem.GenerateKey768()
	_, ct, err := Encap("mlkem768", dk.EncapsulationKey().Bytes())
	fmt.Println("mlkem768:", len(ct), "byte ciphertext, err:", err)

	xk, _ := ecdh.X25519().GenerateKey(rand.Reader)
	_, _, err = Encap("x25519", xk.PublicKey().Bytes())
	fmt.Println("x25519:  ", err)
}

// Output:
// mlkem768: 1088 byte ciphertext, err: <nil>
// x25519:   algorithm "x25519" not allowed by policy
```
*A small KEM registry in Go 1.24 (real output). Callers name an algorithm ID. The policy table refuses X25519-only for new data once the organisation requires post-quantum protection.*

> **warn:** Agility has a price, which you met in tls-pki: an attacker can **downgrade** anything that negotiates. Keep the allowed list short. Remove algorithms; do not leave them enabled "just in case". Authenticate the negotiation, as TLS 1.3 does when it signs the transcript. If nothing authenticates the algorithm field, the attacker chooses the algorithm, not you.

**Quiz:** Your scan shows that the public website negotiates X25519MLKEM768. But an internal API that mobile apps use still negotiates plain X25519. What should the inventory record, and why?
A. The API as classical key exchange, with its data and how long the data must stay secret. An attacker can decrypt recorded traffic to the API after Q-day.
B. Nothing: internal APIs are not exposed to harvest-now-decrypt-later
C. Only the API's certificate algorithm
D. Mark it compliant because the public site is post-quantum

*Answer:* A. The API as classical key exchange, with its data and how long the data must stay secret. An attacker can decrypt recorded traffic to the API after Q-day.. HNDL applies to any recorded traffic, internal or not. Mobile traffic also crosses networks that you do not control. The inventory needs the algorithm and the data lifetime to rank the API.

**Quiz:** Which design best supports crypto agility for stored encrypted files?
A. Hard-code ML-KEM-768 everywhere so nobody can choose a weak algorithm
B. Let each client choose any algorithm it likes
C. Store an algorithm identifier with each file and route all encryption through one registry driven by a policy file
D. Re-encrypt every file whenever the policy changes

*Answer:* C. Store an algorithm identifier with each file and route all encryption through one registry driven by a policy file. Identifiers keep old files readable. The registry keeps the code in one place. A policy file makes retirement a configuration change. Free client choice invites downgrades. Hard-coding recreates the RSA problem with a new name.

## Lesson 15: Deadlines and a migration plan you can defend

**NIST IR 8547 (final, October 2026).** NIST will **deprecate** all quantum-vulnerable public-key algorithms after 2030. NIST will **disallow** them under its standards after 2035. Both steps apply at every strength, to these algorithms:

- ECDSA, EdDSA and RSA signatures
- finite-field and elliptic-curve Diffie-Hellman and MQV (Menezes-Qu-Vanstone) key agreement
- RSA key establishment

The three status terms have exact meanings:

- *Deprecated* means that you may still use the algorithm if the data owner accepts the risk.
- *Disallowed* means that you may no longer use the algorithm for that purpose.
- *Legacy use* means only processing data that is already protected, such as decrypting old files or verifying old signatures.

NIST's earlier plan had disallowed 112-bit public-key schemes on 1 January 2031. The quantum transition replaced that plan with this single schedule.

**US federal systems.** IR 8547 cites Executive Order 14412 and OMB (Office of Management and Budget) Memorandum M-26-15. Their requirements are:

- Mitigate as much quantum risk as feasible by 31 December 2030.
- High value assets and high impact systems must use post-quantum key establishment by **31 December 2030**.
- The same systems must use post-quantum signatures by **31 December 2031**.
- Agencies must support TLS 1.3 by 2 January 2030.

National Security Memorandum 10 (May 2022) set 2035 as the target to complete the federal migration, and that target still stands. National security systems follow the stricter CNSA 2.0 of the US National Security Agency (below).

**Europe and the UK.** The EU's coordinated roadmap (June 2025) asks member states for three steps:

1. Start national transitions by the end of 2026.
2. Finish high-risk use cases by the end of 2030.
3. Finish medium-risk use cases by the end of 2035.

The [timeline](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) of the UK National Cyber Security Centre (NCSC) has three dates:

- discovery and an initial plan by 2028
- highest-priority migrations by 2031
- everything by 2035

**Animation: Key PQC deadlines (years from 1 January 2026)**
1. NIST: classical public-key crypto acceptable to the end of 2030, deprecated 2031 to 2035, disallowed from 2036. The marker is now, late 2026.
2. US federal high value assets (HVA): post-quantum key establishment by the end of 2030 and signatures by the end of 2031; everything by 2035 (NSM-10).
3. EU and UK: plans now (EU by end 2026, UK discovery by 2028), high-risk or priority systems by 2030 to 2031, the rest by 2035. Every regime converges on 2035.

**What NIST says to migrate to (IR 8547).**

- Key establishment: ML-KEM, with ML-KEM-768 as the recommended default. HQC will join once NIST publishes its standard.
- Signatures: ML-DSA-44, -65 and -87, SLH-DSA, and the stateful LMS/HSS and XMSS for narrow uses. A standard derived from Falcon is in development.
- Symmetric cryptography at 128 bits or more stays.

Hybrids are welcome. FIPS 140 (the US standard for validating cryptographic modules) can validate a hybrid when one component is approved. But IR 8547 expects hybrids to be **temporary**. A second transition to post-quantum-only algorithms will follow. That second transition is why agility matters.

**National security systems: CNSA 2.0.** The NSA's Commercial National Security Algorithm Suite 2.0 (September 2022) is stricter. It allows only these algorithms:

- ML-KEM-1024 and ML-DSA-87 (category 5)
- LMS or XMSS for software and firmware signing
- AES-256
- SHA-384 or SHA-512

CNSA 2.0 requires exclusive use by 2030 for code and firmware signing and for network equipment (VPNs, routers). It requires exclusive use by 2033 for browsers, servers, cloud services and operating systems.

**A plan you can defend**, assembled from IR 8547, the NCSC and the EU roadmap:

1. **Own it.** Name an owner and a budget. The migration spans years and teams.
2. **Inventory** (lesson 14), including suppliers and devices.
3. **Prioritise** with Mosca's inequality. Long-lived secrets over recorded channels come first. Then come signatures on things that cannot be updated.
4. **Take the free wins.** Hybrid key exchange is already the default in current browsers, OpenSSL, Go, Apple's OSes and OpenSSH. Upgrade servers, load balancers and origins so that connections negotiate it in practice.
5. **Buy post-quantum.** Require PQC support in procurement. IR 8547 and OMB tell agencies to identify systems that cannot support PQC, for replacement or decommissioning.
6. **Plan signatures and PKI**: HSM support, ML-DSA certificate profiles (RFC 9881), and firmware signing with ML-DSA, SLH-DSA or LMS.
7. **Test** before each rollout: ClientHello and certificate size, latency and middlebox failures.
8. **Stay agile** for the hybrid-to-pure step and for whatever cryptanalysis brings next.

> **key:** Dates differ by regulator, but the order of work does not:
> 
> 1. inventory
> 2. key establishment on anything recorded today
> 3. signatures, PKI and devices
> 
> Finish all of these by 2035. The NIST dates apply at every key size. NIST deprecates a 4096-bit RSA key after 2030, the same as a 2048-bit one.

**Practise legally.** Use only systems you own or have permission to test.

- Build the lab from this course on your own machine. Use OpenSSL 3.5 or later for ML-KEM, ML-DSA and SLH-DSA keys. Add a local s_server and s_client pair with hybrid and pure post-quantum groups, and Go's crypto/mlkem.
- [Open Quantum Safe](https://openquantumsafe.org/): open-source liboqs and integrations to experiment with post-quantum algorithms in protocols.
- [CryptoHack](https://cryptohack.org/): a free platform of interactive puzzles for learning modern cryptography.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF): free security exercises and competitions.
- Inventory your own estate. Run the TLS and SSH probes from lesson 14 against hosts you administer. Record the results as a CBOM.

**Quiz:** Under IR 8547, an ECDSA P-384 signing key is still in use in 2032. What is its status?
A. Disallowed: all classical signatures were disallowed after 2030
B. Deprecated: still usable if the data owner accepts the risk, and disallowed after 2035 under NIST standards
C. Acceptable, because P-384 gives 192-bit classical security
D. Legacy use only: it can verify but not sign

*Answer:* B. Deprecated: still usable if the data owner accepts the risk, and disallowed after 2035 under NIST standards. IR 8547 deprecates quantum-vulnerable signatures after 2030, whatever their strength. It disallows them after 2035. Federal high value assets also face the earlier OMB deadlines.

**Quiz:** A US agency runs a high-impact system. Under the policy that IR 8547 cites, by when must the system use post-quantum key establishment?
A. 2 January 2030
B. 31 December 2035
C. 31 December 2031
D. 31 December 2030

*Answer:* D. 31 December 2030. OMB M-26-15 requires post-quantum key establishment for high value assets and high impact systems by 31 December 2030. It requires post-quantum signatures by 31 December 2031. 2 January 2030 is the deadline for TLS 1.3 support. 2035 is the overall NSM-10 target.

## Sources

- [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard (2024)](https://csrc.nist.gov/pubs/fips/203/final)
- [NIST FIPS 204: Module-Lattice-Based Digital Signature Standard (2024)](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205: Stateless Hash-Based Digital Signature Standard (2024)](https://csrc.nist.gov/pubs/fips/205/final)
- [NIST IR 8547: Transition to Post-Quantum Cryptography Standards (final, October 2026)](https://csrc.nist.gov/pubs/ir/8547/final)
- [NIST SP 800-227: Recommendations for Key-Encapsulation Mechanisms (2025)](https://csrc.nist.gov/pubs/sp/800/227/final)
- [NIST SP 800-208: Recommendation for Stateful Hash-Based Signature Schemes (2020)](https://csrc.nist.gov/pubs/sp/800/208/final)
- [NIST: Post-Quantum Cryptography call for proposals (2016), security categories and MAXDEPTH](https://csrc.nist.gov/CSRC/media/Projects/Post-Quantum-Cryptography/documents/call-for-proposals-final-dec-2016.pdf)
- [RFC 10024: PQ/T Hybrid Key Agreement Mechanisms for TLS 1.3 (2026)](https://www.rfc-editor.org/rfc/rfc10024)
- [RFC 9954: Hybrid Key Exchange in TLS 1.3 (2026)](https://www.rfc-editor.org/rfc/rfc9954)
- [Shor: Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer](https://arxiv.org/abs/quant-ph/9508027)
- [Grover: A fast quantum mechanical algorithm for database search](https://arxiv.org/abs/quant-ph/9605043)
- [Gidney: How to factor 2048 bit RSA integers with less than a million noisy qubits (2025)](https://arxiv.org/abs/2505.15917)
- [Regev: On Lattices, Learning with Errors, Random Linear Codes, and Cryptography](https://arxiv.org/abs/2401.03703)
- [Castryck and Decru: An efficient key recovery attack on SIDH (2022)](https://eprint.iacr.org/2022/975)
- [Beullens: Breaking Rainbow Takes a Weekend on a Laptop (2022)](https://eprint.iacr.org/2022/214)
- [KyberSlash: division timings depending on secrets in Kyber software (FAQ)](https://kyberslash.cr.yp.to/faq.html)
- [Signal: The PQXDH Key Agreement Protocol (specification)](https://signal.org/docs/specifications/pqxdh/)
- [Signal: Signal Protocol and Post-Quantum Ratchets (SPQR, 2025)](https://signal.org/blog/spqr/)
- [Apple Security Research: iMessage with PQ3 (2024)](https://security.apple.com/blog/imessage-pq3/)
- [Cloudflare: State of the post-quantum Internet in 2025](https://blog.cloudflare.com/pq-2025/)
- [Google Security Blog: A new path for Kyber on the web (2024)](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html)
- [OpenSSH: Post-Quantum Cryptography](https://www.openssh.com/pq.html)
- [NIST CSWP 39: Considerations for Achieving Cryptographic Agility (2025)](https://csrc.nist.gov/pubs/cswp/39/considerations-for-achieving-cryptographic-agility/final)
- [European Commission: Coordinated Implementation Roadmap for the Transition to PQC (2025)](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography)
