# Side channels and hardware security

Timing, cache, power and fault attacks; Spectre, Meltdown and their successors; Rowhammer; constant-time code, mitigations and their costs; TPMs and secure enclaves.

Security · Advanced · 15 lessons · about 190 minutes · https://devdump.katkode.com/courses/hardware-side-channels

Why it matters: Timing and cache attacks, Spectre, Meltdown and Rowhammer, constant-time code and trusted hardware.

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md), [OS security, privilege and isolation](https://devdump.katkode.com/courses/os-security-isolation.md), [Exploit mitigations: ASLR, DEP, canaries and CFI](https://devdump.katkode.com/courses/exploit-mitigations.md)

## What you will learn

- Explain how timing, power, EM, sound and cache state leak secrets, and why random noise does not fix a leak
- Write and verify constant-time C: comparisons, branchless selection and lookups without secret-dependent addresses
- Explain Flush+Reload and Prime+Probe, and why speculative execution leaves cache footprints after rollback
- Trace Spectre v1, Spectre v2 and Meltdown mechanically and match each to its fix: nospec, retpoline/IBRS, KPTI
- Weigh mitigation costs and read a machine's vulnerability status on Linux or macOS
- Explain Rowhammer, why ECC and TRR fall short, and how fault injection and power analysis work at concept level
- Describe what TPMs, measured boot, SGX, TrustZone and Apple's Secure Enclave protect, and how disclosure is coordinated

## Lesson 1: What a side channel is: secrets leaking through how code runs

Plain idea: a program has the outputs its designer intended (a return value, an HTTP response) and byproducts nobody thought of as outputs: how long it ran, how much current it drew, what radio noise and sound it made, and which memory it pulled into the CPU cache. A **side channel** is any such byproduct that depends on a secret. An observer who can measure it learns about the secret without breaking the algorithm at all.

Tiny example, recalled from the crypto-building-blocks course: a tag check that stops at the first wrong byte rejects a guess with a correct first byte slightly later than one with a wrong first byte. The answer (match or no match) is fine; the *time* leaks how much of the guess was right.

The channels this course covers, each named after what is measured:

- **Timing**: wall-clock duration of an operation, locally or over a network.
- **Power**: the current a chip draws. Paul Kocher, Joshua Jaffe and Benjamin Jun of Cryptography Research described measuring it by putting a small resistor (for example 50 ohms) in series with the power line, in their 1999 paper [Differential Power Analysis](https://www.paulkocher.com/doc/DifferentialPowerAnalysis.pdf).
- **EM** (electromagnetic radiation): the same switching currents radiate. The same paper notes that "even a simple A.M. radio can detect strong signals from many cryptographic devices".
- **Acoustic**: components in a computer's voltage regulator emit faint sound that follows the CPU's workload.
- **Microarchitectural** (cache, branch predictor, internal buffers): state inside the CPU that other programs share and can probe by timing their own memory accesses. No probe wire needed, just code running on the same machine.

**Animation: One computation, many outputs**
1. The designer's view: a secret goes in, the intended output comes out. Security proofs for the algorithm are about this path only.
2. The physical view: the same computation also takes time, draws power, radiates, makes sound and changes cache state. Each byproduct can depend on the secret.
3. An observer measures one of them: a stopwatch on the network, a probe on the power line, or a program on the same CPU timing its own memory reads.
4. Defences work on the byproducts: make them independent of the secret (constant-time code), hide the input (blinding), or keep the observer away (isolation).

Who is the observer? Three threat models recur through the course:

1. **Physical access**: the attacker holds the device (a smart card, a phone, a laptop on a desk) and can attach probes.
2. **Co-located software**: the attacker runs code on the same machine, maybe the same core (with **hyperthreading**, one core runs two hardware threads that share its caches): another process, another tenant's virtual machine (VM) in a cloud, or JavaScript in a browser tab.
3. **Remote**: the attacker only talks to the target over a network and times the replies.

A related term: a **covert channel** is the same kind of byproduct used on purpose, with a sender and a receiver that cooperate. The Meltdown paper (lesson 9) defines it that way and uses one: code that runs only *transiently* inside the CPU acts as the sender, and the attacker's own timing code is the receiver.

**Predict:** Python compares `bytes` with `==`. Take a 1 MB secret and two wrong guesses: one differs in the very first byte, the other only in the last byte. Which one does `==` reject faster, and what about `hmac.compare_digest`?

*Answer:* `==` rejects the first-byte mismatch almost instantly and needs about 24 microseconds to find the last-byte mismatch: its time reveals *where* the first difference is. `hmac.compare_digest` takes about the same time (around 358 microseconds here) for both, because it always looks at every byte. It is slower, which is the price of not leaking. The measurement is below.

```
import hmac, os, timeit

secret = os.urandom(1_000_000)               # a 1 MB "secret"
early = bytes([secret[0] ^ 1]) + secret[1:]  # differs in the first byte
late = secret[:-1] + bytes([secret[-1] ^ 1]) # differs in the last byte

for name, guess in [("differs at start", early), ("differs at end", late)]:
    t_eq = min(timeit.repeat(lambda: secret == guess, number=200, repeat=15))
    t_cd = min(timeit.repeat(lambda: hmac.compare_digest(secret, guess),
                             number=200, repeat=15))
    print(f"{name:17}  ==: {t_eq*1e6/200:7.1f} us   compare_digest: {t_cd*1e6/200:7.1f} us")
```
*Runnable with Python 3. Each figure is the best of 15 runs of 200 comparisons, divided by 200.*

```
differs at start   ==:     0.0 us   compare_digest:   358.2 us
differs at end     ==:    23.8 us   compare_digest:   359.1 us
```
*Real output from one run (Python 3.15). Exact numbers vary by machine and run; the pattern (== depends on position, compare_digest does not) is what matters.*

> **key:** A side-channel attack does not break the mathematics. It breaks the assumption that an implementation reveals only its outputs. Every defence in this course makes some byproduct independent of the secret, hides the secret from the computation that leaks, or keeps the observer away.

> **warn:** Misconception: "adding a random delay hides the timing". Noise only forces the attacker to average more measurements; Paul Kocher showed in 1996 that the number of measurements grows with the square of the noise (lesson 2). Remove the dependency instead.

**Quiz:** A server returns the same error message for every bad API key, but takes 3 microseconds longer when the key's first 4 characters are right. What kind of problem is this?
A. None: the error message is identical, so nothing leaks
B. A timing side channel: the duration depends on the secret
C. A covert channel, because the server and attacker cooperate
D. A cache side channel, because keys are stored in memory

*Answer:* B. A timing side channel: the duration depends on the secret. The intended output (the message) is constant, but a byproduct (time) depends on how much of the secret was guessed. A covert channel needs a cooperating sender, which the server is not.

**Quiz:** Which observer needs no physical access and no code on the target machine?
A. A power probe on a smart card
B. A JavaScript program in another browser tab
C. A client timing a TLS server's replies over the network
D. A process on a sibling hyperthread

*Answer:* C. A client timing a TLS server's replies over the network. Only remote timing works purely over the network. JavaScript and sibling processes are co-located code; power probes need physical access.

## Lesson 2: Timing attacks on RSA: Kocher 1996 and remote timing in 2003

Plain idea: if the work a program does depends on a secret, so does its running time. RSA decryption and signing compute $R = y^x \bmod n$ where $x$ is the private exponent. The simplest algorithm, **square-and-multiply**, walks through the bits of $x$: it squares for every bit and multiplies by $y$ only when the bit is 1. More 1 bits means more multiplications, and so more time.

Tiny example with a toy modulus ($n = 3233 = 61 \times 53$, real keys have thousands of bits): the three secret exponents below have the same length but different numbers of 1 bits, and the operation sequence (S for square, M for multiply) differs.

```
def modexp(y, x, n):
    """Left-to-right square-and-multiply. Counts the multiplications."""
    r, ops = 1, []
    for bit in bin(x)[2:]:             # exponent bits, most significant first
        r = (r * r) % n; ops.append("S")      # always square
        if bit == "1":
            r = (r * y) % n; ops.append("M")  # multiply only for a 1 bit
    return r, "".join(ops)

n = 3233                               # toy RSA modulus 61 x 53
for x in [0b1000, 0b1011, 0b1111]:     # three secret exponents, same length
    r, ops = modexp(65, x, n)
    print(f"x={x:04b}  result={r:4}  ops={ops:9}  multiplications={ops.count('M')}")
```
*Runnable. It counts operations; real timing also depends on the operand values, which is what Kocher's attack used.*

```
x=1000  result=1547  ops=SMSSS      multiplications=1
x=1011  result=2811  ops=SMSSMSM    multiplications=3
x=1111  result= 609  ops=SMSMSMSM   multiplications=4
```
*Real output. 2811 is $65^{11} \bmod 3233$. Exponent 1111 does three more multiplications than 1000.*

**Animation: Square-and-multiply on x = 1011 (y = 65, n = 3233)**
1. Start with r = 1. The exponent bits are read most significant first: 1, 0, 1, 1.
2. Bit 1: square (1 stays 1), then multiply by y because the bit is 1.
3. Bit 0: square only. 65 squared mod 3233 is 992. No multiply: this iteration is shorter.
4. Bit 1: square (1232) then multiply (2488).
5. Bit 1: square (2182) then multiply (2811). The sequence of operations, and so the time, follows the secret bits.

**Kocher 1996.** Paul Kocher, then at Cryptography Research, published [Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems](https://www.paulkocher.com/doc/TimingAttacks.pdf) at CRYPTO '96. The attack is subtler than counting 1 bits. Each modular multiplication's time varies a little with its operands. Kocher's loop walks the bits in the opposite direction, right to left from bit 0; an attacker who knows bits 0 to $b-1$ can compute the intermediate value $s_b$ exactly, and so predict how long the next multiplication *would* take. Over many messages with measured total times, the guess for bit $b$ that makes the predicted times line up with the measurements is the right one; then repeat for bit $b+1$.

His statistical check: subtract the predicted time of the guessed iterations from each measurement. A correct guess *reduces* the variance of what remains; a wrong guess increases it. On RSAREF (RSA's reference toolkit) on a 120 MHz Pentium, one modular multiplication took 1167.8 microseconds on average with a standard deviation of only 12.01 microseconds, and that small spread was enough.

Kocher also showed why noise is not a fix. The number of samples needed grows roughly with the square of the timing noise. Kocher's example: if 1000 measurements break an exponentiator whose time varies with a 10 ms standard deviation, adding random delay with a 1 second standard deviation raises the cost to about $10^7$ measurements. That is a constant factor, not a defence.

$$
N_{\text{noisy}} \approx N \cdot \left(\frac{\sigma_{\text{noise}}}{\sigma}\right)^2 = 1000 \cdot \left(\frac{1000\ \text{ms}}{10\ \text{ms}}\right)^2 = 10^7
$$
*Kocher's example: samples needed grow with the square of the added noise.*

**Animation: Random delay only multiplies the attacker's work**
1. Kocher's numbers: 1000 measurements at the baseline 10 ms spread. Each tenfold increase in added noise costs a hundredfold more measurements.
2. A faster or more precise attacker (fewer baseline samples) shifts the whole line down. Noise never makes the attack impossible, only slower.

**Remote timing, 2003.** Many believed timing attacks needed a smart card on the bench, because network jitter would drown the signal. David Brumley and Dan Boneh of Stanford tested that in [Remote Timing Attacks are Practical](https://crypto.stanford.edu/~dabo/papers/ssl-timing.pdf). OpenSSL's RSA used optimisations that broke Kocher's original attack: **CRT** (the Chinese Remainder Theorem: work modulo the primes $p$ and $q$ separately, up to four times faster), sliding windows (multi-bit exponent steps), **Montgomery reduction** (Peter Montgomery's 1985 method, which needs an extra subtraction for some inputs) and **Karatsuba** multiplication (used only for equal-size operands). They built a new attack on exactly those effects, which learns the prime $q$ bit by bit.

Result: a 1024-bit private key extracted from an OpenSSL 0.9.7 server (Apache with mod_SSL) on a campus network, attacker and server in different buildings with three routers between them, using about a million queries in about two hours. It also worked between two processes on one machine, and the authors argue the same applies between two VMs.

**The fix that shipped: blinding.** Kocher had already described it: before exponentiating, multiply the input by a random value $r^e$; afterwards divide the result by $r$. The attacker still chooses the ciphertext, but the exponentiation now runs on a value the attacker does not know, so their timing predictions are useless. OpenSSL 0.9.7 had blinding as an option that common applications did not turn on. Brumley and Boneh cite its cost as 2 to 10 percent, and after their paper several libraries, OpenSSL included, enabled it by default.

**Defender view.** Prevention: blinding plus constant-time arithmetic in the crypto library (lessons 3 and 4). Detection: a remote timing attack needs a very large number of near-identical requests (about a million here), so a burst of handshakes or decryptions from one client in TLS or application logs is the signal; rate limits raise the attacker's cost. Response: rotate the key if an endpoint ran a vulnerable library while exposed.

**Quiz:** Kocher's attack learns exponent bit b. What must the attacker already know to do that?
A. Bits 0 to b-1, so they can simulate the computation up to bit b
B. The full private key, to check the result
C. Nothing: each bit is measured independently
D. The random blinding factor

*Answer:* A. Bits 0 to b-1, so they can simulate the computation up to bit b. Knowing the earlier bits lets the attacker compute the exact intermediate value and so predict the time of the next optional multiplication. Each bit learned enables the next one.

**Quiz:** A team proposes adding a random 0 to 50 ms delay to every RSA operation instead of enabling blinding. What is the best response?
A. Accept: random delay makes timing attacks impossible
B. Accept, as long as the delay uses a cryptographic random generator
C. Reject, because delays are slower than blinding in every case
D. Reject: noise only multiplies the samples needed (roughly by the square of the noise), while blinding removes the attacker's knowledge of the input

*Answer:* D. Reject: noise only multiplies the samples needed (roughly by the square of the noise), while blinding removes the attacker's knowledge of the input. Kocher's analysis: samples needed grow with the square of the noise, so a patient attacker averages it away. Blinding breaks the link between the chosen input and what is exponentiated.

## Lesson 3: Constant-time comparison in C, measured on a real machine

Plain idea: compare two secrets so that the time taken is the same whatever they contain. C's `memcmp` and a hand-written loop with `return` inside both stop at the first difference, exactly like Python's `==` in lesson 1. The fix is a loop that always runs to the end and makes its one decision afterwards.

**Constant-time** here means "running time independent of secret data", not "the same number of nanoseconds every time". Public facts (the length of a tag, the number of AES rounds) may still affect timing. BearSSL's author, Thomas Pornin, puts it as making sure that variations in execution time are [not correlated with secret elements](https://www.bearssl.org/constanttime.html).

```
#include <stdint.h>
#include <stddef.h>

/* VULNERABLE: returns at the first byte that differs, so the
   running time reveals how many leading bytes were right. */
int leaky_equal(const uint8_t *a, const uint8_t *b, size_t n) {
    for (size_t i = 0; i < n; i++)
        if (a[i] != b[i]) return 0;
    return 1;
}

/* FIXED: reads every byte and never branches on the data.
   The single decision is made once, on the combined difference. */
int ct_equal(const uint8_t *a, const uint8_t *b, size_t n) {
    uint8_t diff = 0;
    for (size_t i = 0; i < n; i++)
        diff |= a[i] ^ b[i];      /* stays 0 only if every byte matches */
    return diff == 0;
}
```
*Vulnerable and fixed side by side. ct_equal leaks only the final yes or no, which the caller learns anyway.*

Why the fix works, step by step: `a[i] ^ b[i]` is 0 when two bytes match and non-zero otherwise. OR-ing every result into `diff` means a single mismatch anywhere leaves `diff` non-zero, but the loop does not *react* to it: it executes the same loads, the same XORs and the same loop branch (which depends only on the public length `n`) for every input. Only the final `diff == 0` looks at the data, once, after all the work is done.

To see the difference rather than take it on trust, the harness below times both functions on a 4096-byte secret while moving the first wrong byte from position 0 to "no difference at all".

```
/* Harness (excerpt from cmp_timing.c): N = 4096 bytes. Each function
   runs 20001 times per case; the median time is reported. */
static uint64_t now_ns(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC_RAW, &t);
    return (uint64_t)t.tv_sec * 1000000000u + t.tv_nsec;
}

for (int prefix = 0; prefix <= N; prefix += 1024) {
    memcpy(guess, secret, N);
    if (prefix < N) guess[prefix] ^= 0xFF;   /* first difference here */
    printf("%15d  %11llu  %8llu\n", prefix,
           (unsigned long long)median_ns(leaky_equal, secret, guess),
           (unsigned long long)median_ns(ct_equal, secret, guess));
}
```
*The timing harness, excerpted (the full file adds main, a qsort median and 20001-sample arrays). It times only its own code: a benign experiment.*

```
$ cc -O2 -o cmp_timing cmp_timing.c && ./cmp_timing
matching prefix  leaky_equal  ct_equal  (median ns)
              0            0        42
           1024          250        42
           2048          500        42
           3072          750        42
           4096         1000        42
```
*Real output, Apple clang 21 at -O2 on arm64. The full file marks both functions noinline; when inlined, clang vectorised even the early-exit loop and leaky_equal fell to about 84 ns at 4096, still position-dependent. The clock steps by about 41 ns, so small values read 0 or 42.*

**Animation: Median time to reject a 4096-byte guess**
1. leaky_equal: time grows by about 250 ns per 1024 matching bytes. The stopwatch reads off how much of the guess was right.
2. ct_equal: one clock step (42 ns) in every case. The compiler vectorised the loop, so it is also fast; what matters is that it is flat.

**Predict:** The per-byte difference in leaky_equal is about 0.25 ns, far below the 41 ns clock step in this run. Does that make a 16-byte tag comparison safe from timing attacks?

*Answer:* No. A single measurement cannot see 0.25 ns, but the attacker repeats and averages: lesson 2 showed samples grow with the square of the noise, so a tiny signal costs more queries, not infinity. Brumley and Boneh pulled a far subtler signal across three routers. Use a constant-time compare regardless of length.

> **warn:** The compiler may undo your intent. C is defined by the result of a computation, not its timing, so an optimiser is free to add an early exit to a loop or turn a mask back into a branch. Check the generated assembly for critical code, or call a vetted primitive: OpenBSD's [timingsafe_bcmp](https://man.openbsd.org/timingsafe_bcmp.3) (its running time is independent of the byte sequences compared), Python's `hmac.compare_digest`, or your crypto library's equivalent: Go's `crypto/subtle.ConstantTimeCompare`, the Rust `subtle` crate's `ConstantTimeEq`, Java's `MessageDigest.isEqual`, Node's `crypto.timingSafeEqual`, OpenSSL's `CRYPTO_memcmp` or libsodium's `sodium_memcmp`. To turn "check the assembly" into a repeatable test, run dudect (a statistical timing test on the compiled code) or a Valgrind-based check such as ctgrind or TIMECOP, which flags branches and memory addresses that depend on secret bytes.

**Case: Intel AMT, CVE-2017-5689.** Intel AMT (Active Management Technology) is remote management firmware that runs in the Management Engine, a separate processor inside the chipset, below the operating system. Its web login used HTTP digest authentication. Carlos Perez of Tenable, reconstructing the bug, found that the check compared the client's response hash only for the [length the client sent](https://www.tenable.com/blog/rediscovering-the-intel-amt-vulnerability), in the style of `memcmp(attacker_value, correct_value, attacker_length)`. An empty response compared zero bytes and matched, giving admin access with any password. Researchers at Embedi reported it; Intel's advisory is [INTEL-SA-00075](https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00075.html) (May 2017).

This is not a timing leak, but it is the same function in the wrong hands: who controls the length? Rule: secrets have a fixed, public length; check lengths first, then compare all bytes in constant time.

**Quiz:** Which change turns leaky_equal into a constant-time function without other changes?
A. Compile with -O3 so the loop runs faster
B. Replace the loop body with diff |= a[i] ^ b[i] and return diff == 0 after the loop
C. Add a random usleep() before returning
D. Compare from the last byte to the first instead

*Answer:* B. Replace the loop body with diff |= a[i] ^ b[i] and return diff == 0 after the loop. Accumulating differences and deciding once after the loop removes the data-dependent early exit. Speed, reversed order and random sleeps all keep the dependency.

**Quiz:** In the AMT bug, the server compared the received digest using the length the client supplied. What does a correct implementation do first?
A. Reject any response whose length is not exactly the expected digest length, then compare all bytes in constant time
B. Hash the client's response again before comparing
C. Compare using strcmp so a NUL byte stops the comparison
D. Time-limit the comparison to 1 ms

*Answer:* A. Reject any response whose length is not exactly the expected digest length, then compare all bytes in constant time. The expected length is public and fixed. Enforce it, then compare every byte. strcmp would stop early and also leak timing.

## Lesson 4: Branchless selection and secret-independent memory access

Plain idea: constant-time code follows three rules, summarised from BearSSL's [constant-time guide](https://www.bearssl.org/constanttime.html):

1. **No branch on a secret.** A conditional jump changes which instructions run and trains the branch predictor (DevDump's branch-prediction-branchless course shows how), so its timing can reveal the condition.
2. **No memory address computed from a secret.** Loads and stores go through the cache; which line was touched shows up in timing, as the next lesson explains.
3. **No variable-time instruction on secret operands.** Integer division is often variable-time ([KyberSlash](https://kyberslash.cr.yp.to/), 2023 to 2024, found exactly this in several post-quantum Kyber libraries: one line dividing a secret by a public number); some older CPUs had variable-time multiplication (the 80486, the ARM9) or shifts (the Pentium 4).

Tiny example of rule 1: choosing `a` or `b` based on a secret bit. The `if` version branches; the mask version computes both and keeps one with AND and OR.

```
#include <stdio.h>
#include <stdint.h>

/* Leaky: a branch on a secret bit. */
uint32_t select_branch(uint32_t bit, uint32_t a, uint32_t b) {
    if (bit) return a;
    return b;
}

/* Branchless: turn the bit into an all-ones or all-zeros mask. */
uint32_t ct_select(uint32_t bit, uint32_t a, uint32_t b) {
    uint32_t mask = 0u - bit;            /* 1 gives 0xFFFFFFFF, 0 gives 0 */
    return (a & mask) | (b & ~mask);
}

/* Constant-time lookup: touch every entry, keep only the wanted one. */
uint32_t ct_lookup(const uint32_t *table, uint32_t n, uint32_t idx) {
    uint32_t result = 0;
    for (uint32_t i = 0; i < n; i++) {
        uint32_t eq = (uint32_t)((((uint64_t)(i ^ idx)) - 1) >> 63); /* 1 if i == idx */
        result |= table[i] & (0u - eq);
    }
    return result;
}
```
*Runnable with the main() below it in the scratch file (it prints both selections and all four lookups).*

```
bit=0  mask=0x00000000  ct_select=0xBBBB  branch=0xBBBB
bit=1  mask=0xFFFFFFFF  ct_select=0xAAAA  branch=0xAAAA
ct_lookup(idx=0) = 0x11
ct_lookup(idx=1) = 0x22
ct_lookup(idx=2) = 0x33
ct_lookup(idx=3) = 0x44
```
*Real output (Apple clang 21, -O2). Both selections agree; the lookup returns the right entry while reading all four.*

**Animation: How the mask selects without branching**
1. Secret bit = 1. Unsigned arithmetic wraps: 0 - 1 is 0xFFFFFFFF, all 32 bits set.
2. AND with all ones keeps a; AND with the inverted mask (all zeros) erases b.
3. OR combines them: the result is a. Same instructions, same count.
4. Secret bit = 0. Now 0 - 0 is 0: the mask is all zeros.
5. Now a is erased and b kept. The CPU executed exactly the same instruction sequence as for bit = 1; only the data differed.

What did the compiler actually emit? For arm64, `clang -O2 -S` gave the assembly below. Surprise: the "leaky" `if` version came out branch-free too, as a single `csel` (conditional select, an Arm instruction that picks one of two registers without jumping). That is good luck, not a guarantee: the same source may become a jump on another compiler, flag set or architecture, and the reverse can happen to mask code. For secret-handling code, write the mask form *and* check the output, or use a vetted library routine.

```
_select_branch:
	cmp	w0, #0
	csel	w0, w2, w1, eq
	ret
_ct_select:
	neg	w8, w0
	and	w8, w1, w8
	sub	w9, w0, #1
	and	w9, w2, w9
	orr	w0, w9, w8
	ret
```
*Real output of cc -O2 -S select.c (Apple clang 21, arm64), trimmed to the two functions. Neither contains a branch.*

Rule 2 in practice: **table lookups indexed by a secret.** Fast software AES implementations used lookup tables indexed by key-dependent bytes. Dag Arne Osvik, Adi Shamir and Eran Tromer showed in 2005 that another process on the same CPU could tell which cache lines those lookups touched; against Linux's dm-crypt disk encryption they recovered the [full AES key from 800 writes and 65 ms of measurements](https://www.cs.tau.ac.il/~tromer/papers/cache.pdf). Fixes:

- Read the whole table every time and keep the wanted entry with masks, as `ct_lookup` does (cost grows with table size).
- **Bitslicing**: compute the cipher with logic operations instead of tables, as BearSSL's constant-time AES and DES do.
- Hardware instructions: BearSSL notes that its implementation using x86's AES-NI opcodes is constant-time and much faster.

Arm CPUs add a hardware switch: **DIT** (Data Independent Timing), a processor state bit that asks for instructions whose timing does not depend on data values. Linux turns it on for the kernel (its feature table calls it "Data independent timing control (DIT)"), and macOS on Apple silicon reports it as `hw.optional.arm.FEAT_DIT: 1` (lesson 10).

> **warn:** Constant-time is defined against a model of the CPU, and the model can be wrong. Hertzbleed (lesson 13) showed in 2022 that on modern x86 processors the clock frequency itself can depend on the data, so code with no secret branches or addresses can still leak through timing. [GoFetch](https://gofetch.fail/) (2024) did the same on Apple M1 to M3: a data memory-dependent prefetcher dereferences secret values that look like pointers, leaking keys from constant-time code; DIT disables it on M3.

**Quiz:** Which line breaks rule 2 (no secret-dependent memory addresses)?
A. `for (i = 0; i < n; i++) sum += table[i];`
B. `mask = 0u - secret_bit;`
C. `out = sbox[key_byte ^ plaintext_byte];`
D. `if (len != 32) return -1;  /* len is public */`

*Answer:* C. `out = sbox[key_byte ^ plaintext_byte];`. The sbox index depends on the key, so the cache line touched depends on the key. The loop over all entries uses public indices, the mask is pure arithmetic, and the length check branches on a public value.

**Quiz:** You compile the mask-based ct_select and find a conditional branch in the assembly. What is the right conclusion?
A. The source is wrong; masks always compile to branches
B. The compiler is free to do this because C does not promise timing; use a vetted primitive or a compiler barrier and re-check
C. Branches are fine as long as the branch predictor is accurate
D. Switch to -O0, which guarantees constant time

*Answer:* B. The compiler is free to do this because C does not promise timing; use a vetted primitive or a compiler barrier and re-check. C's semantics cover results, not timing, so optimisers may reintroduce branches. Libraries use techniques such as value barriers, and you verify the output. -O0 gives no such guarantee either.

## Lesson 5: CPU caches as a shared resource: Flush+Reload and Prime+Probe

Plain idea: the CPU cache is a small, fast memory that keeps recently used data. Data in it loads in a few cycles; data that must come from main memory (DRAM) takes hundreds. Programs cannot read each other's data in the cache, but they *share the cache itself*, so one program's memory use changes how fast another program's loads are. Timing your own loads reveals someone else's access pattern.

Quick recap (DevDump's cache-hierarchy course goes deeper): data moves in 64-byte **lines**; each core has private L1 and L2 caches, and all cores share the **LLC** (last-level cache, usually L3). An address can only live in one **set** of the cache, chosen by some of its address bits; a set holds a few lines (its **ways**).

Real numbers from Yuval Yarom and Katrina Falkner's 2014 paper [Flush+Reload](https://www.usenix.org/conference/usenixsecurity14/technical-sessions/presentation/yarom), measured on an Intel Core i5-3470: a load served by the L1 cache took 44 cycles (including the overhead of reading the timestamp counter), and over 98 percent of loads from memory took 270 to 290 cycles. In a real attack the victim's line is reloaded from the shared L3, which Intel documents as 22 to 39 cycles slower than L1, so they set the hit/miss threshold at 120 cycles. The gap is huge compared with any noise, which is what makes cache attacks precise.

**Animation: Flush+Reload: did the victim touch line L?**
1. Flush: the spy evicts line L (part of a shared library both programs map) from every cache level with clflush, the x86 cache line flush instruction.
2. Wait: the victim runs. In this case its secret-dependent code path loads line L, which comes from DRAM (a miss, about 280 cycles) and is now cached.
3. Reload: the spy loads L and times it. The victim's load left L in the shared L3, so the reload hits there: about 44 plus 22 to 39 cycles, well below the 120-cycle threshold. A hit means the victim used L since the flush.
4. The other case: the victim took a path that does not touch L. The spy's reload goes to DRAM, about 280 cycles: a miss. One bit of the victim's behaviour per probe.

**Flush+Reload** needs two things: memory pages shared between spy and victim (shared libraries, or pages merged by a hypervisor's memory **de-duplication**, which stores identical pages once), and a flush instruction. Because the LLC is shared and clflush evicts from all levels, spy and victim can run on different cores. Yarom and Falkner used it against the RSA code of GnuPG 1.4.13 (GNU Privacy Guard, the free OpenPGP tool for encrypting and signing email and files), whose square-and-multiply code paths (lesson 2) live on different cache lines, and recovered on average 98.7 percent of the secret exponent's bits from a single decryption between processes, and 96.7 percent between VMs.

**Prime+Probe** needs no shared memory. The spy fills one cache set with its own lines (**prime**), lets the victim run, then re-reads its lines (**probe**). If the victim used an address in that set, it evicted one of the spy's lines, and that re-read is slow. Osvik, Shamir and Tromer's AES attack in lesson 4 used this method.

```
LINE = 64          # bytes per cache line
SETS = 64          # e.g. a 32 KiB, 8-way cache: 32768 / (64 * 8) = 64 sets

def cache_set(addr):
    return (addr // LINE) % SETS       # which set this address must live in

for addr in [0x0000, 0x0040, 0x0080, 0x1000, 0x2000, 0x3000]:
    print(f"address {addr:#06x}  line {addr // LINE:4}  set {cache_set(addr):2}")
```
*Which set an address maps to, for a simplified cache with 64-byte lines and 64 sets. Runnable.*

```
address 0x0000  line    0  set  0
address 0x0040  line    1  set  1
address 0x0080  line    2  set  2
address 0x1000  line   64  set  0
address 0x2000  line  128  set  0
address 0x3000  line  192  set  0
```
*Real output. Addresses 4096 bytes apart land in the same set: that is how a spy builds a group of its own addresses that compete for exactly the set the victim uses. Real last-level caches hash physical addresses across slices, so on real hardware attackers find these groups (eviction sets) by timing.*

**Animation: Prime+Probe on two cache sets (simplified to 4 ways)**
1. Two sets of a shared cache, each with 4 ways. The spy watches set 5 and set 6.
2. Prime: the spy loads 4 of its own lines into each set (A1 to A4, B1 to B4). Both sets are now full of spy data.
3. The victim runs and loads one address that maps to set 5. The cache must evict something: here A2.
4. Probe: the spy re-reads A1 to A4 and times each. A2 now comes from memory: slow. Set 5 was used by the victim.
5. Set 6: all four re-reads are fast, so the victim did not touch set 6. Repeating this over time maps which sets, and so which table entries or code paths, the victim uses.

**Defender view.**

- *Prevent*: write constant-time code (no secret-dependent branches or addresses), so there is nothing for the cache to record. For multi-tenant hosts, Yarom and Falkner recommend switching off memory de-duplication between guests, which removes the shared pages Flush+Reload needs; schedulers can also keep different tenants off the same physical core.
- *Detect*: hard. The Meltdown and Spectre FAQ says exploitation "does not leave any traces in traditional log files". Daniel Moghimi's Downfall FAQ suggests hardware performance counters could flag abnormal patterns such as excessive cache misses, but off-the-shelf antivirus cannot.
- *Respond*: treat keys used by vulnerable code on shared hardware as exposed, patch, and rotate them.

**Quiz:** Which technique works when the spy and victim share no memory pages at all?
A. Flush+Reload
B. Both equally
C. Neither: cache attacks always need shared pages
D. Prime+Probe

*Answer:* D. Prime+Probe. Prime+Probe works through set contention with the spy's own lines. Flush+Reload must flush and reload the very same line the victim uses, so it needs a shared page.

**Quiz:** Why does constant-time code defeat both Flush+Reload and Prime+Probe?
A. Its memory addresses and branches do not depend on secrets, so the cache footprint is the same for every secret
B. It disables the cache while it runs
C. It runs faster than the spy can measure
D. It flushes the cache after every operation

*Answer:* A. Its memory addresses and branches do not depend on secrets, so the cache footprint is the same for every secret. Cache attacks observe which lines were used. If that set of lines does not depend on the secret, the observation carries no information about it.

## Lesson 6: Out-of-order and speculative execution, from zero

Plain idea: a modern CPU core can execute an instruction in one cycle, but a load that misses the cache waits hundreds of cycles for DRAM (lesson 5). Rather than idle, the core looks ahead and runs later instructions that do not depend on the slow one: **out-of-order execution**. When it reaches a conditional branch whose condition is still waiting, it **predicts** the outcome and keeps going down the predicted path: **speculative execution**.

Tiny example: `if (x < size) y = array[x];` where `size` is not in the cache. Waiting for `size` costs about 280 cycles; the CPU instead guesses "true" (it usually was before) and loads `array[x]` straight away.

How the CPU keeps this safe, in the Spectre and Meltdown papers' terms:

- Instructions are split into **micro-ops** (the small internal operations the core really executes).
- The **reorder buffer** (ROB) holds micro-ops in program order while they execute in any order. A micro-op **retires** (commits its result to registers and memory, the **architectural state** a program can see) only when everything before it has retired. Intel's Haswell cores (the design behind 4th-generation Core processors) have room for 192 micro-ops, so speculation can run a long way ahead.
- If a prediction was wrong, the CPU discards every micro-op after the branch and restores the registers to a checkpoint. Instructions that executed but never retired are called **transient instructions**.

The catch is the **microarchitectural state**: caches, predictors and buffers that programs are not supposed to depend on. The Spectre paper puts it plainly: when the CPU discovers its error it reverts the registers, but "changes made to the cache state are not reverted".

**Animation: Speculation, rollback, and the footprint it leaves (simplified)**
1. Without speculation: the check must wait for size from DRAM (about 280 cycles, using the lesson 5 numbers), then the loads run. Slow but simple.
2. With speculation: the predictor says the check passed before, so the core runs both loads now. array1[x] hits (44); the dependent array2 load misses and requests its line from DRAM.
3. Guess right: the check resolves true at cycle 280, the speculative work retires, and the program finished about 270 cycles sooner. This is why every fast CPU speculates.
4. Guess wrong: the check resolves false. The core squashes the speculative work and restores the registers. Nothing the program can read directly has changed.
5. But the request for array2's line was already on its way. The line lands in the cache and the rollback does not remove it. Which line it is depends on the value of array1[x].

**Predict:** The model below trains a 2-bit predictor with four in-bounds calls, empties its (simulated) cache, then calls the victim with x = 8, one past the end of an 8-byte array. Index 8 holds the value 83, the "secret". After the rollback, what will the registers and the cache contain?

*Answer:* The registers are empty: the call reports `squashed` and `{}`, exactly as if the out-of-bounds read never happened. The cache contains `[83]`: the one probe line chosen by the secret value. The architectural state is clean; the microarchitectural state remembers the secret.

```
# A toy model of speculation. Nothing here touches real memory or caches:
# "memory", "cache" and "predictor" are ordinary Python objects.
memory = list(b"public!!") + [83]      # index 8 is outside the array: a secret
ARRAY_SIZE = 8
cache = set()                          # probe lines the model has touched
predictor = 0                          # 2-bit counter: 2 or 3 means "in bounds"

def victim(x):
    global predictor
    regs = {}                          # architectural (visible) state
    guess = predictor >= 2             # predict before the check resolves
    if guess:
        regs["y"] = memory[x]          # speculative load
        cache.add(regs["y"])           # dependent access marks one probe line
    ok = x < ARRAY_SIZE                # the bounds check finally resolves
    predictor = min(3, predictor + 1) if ok else max(0, predictor - 1)
    if guess and not ok:
        regs.clear()                   # rollback: registers restored
        return "squashed", regs
    if ok and not guess:               # mispredicted the other way: redo
        regs["y"] = memory[x]
    return ("ok" if ok else "rejected"), regs

for x in [0, 1, 2, 3]:                 # ordinary in-bounds calls train it
    print(x, victim(x), "predictor =", predictor)
cache.clear()                          # start from a clean (modelled) cache
print(8, victim(8), "predictor =", predictor)
print("cache after rollback:", sorted(cache))
```
*A pure simulation in Python: memory, cache and predictor are ordinary variables and nothing touches real hardware. The predictor is a 2-bit saturating counter, as in DevDump's branch-prediction course.*

```
0 ('ok', {'y': 112}) predictor = 1
1 ('ok', {'y': 117}) predictor = 2
2 ('ok', {'y': 98}) predictor = 3
3 ('ok', {'y': 108}) predictor = 3
8 ('squashed', {}) predictor = 2
cache after rollback: [83]
```
*Real output of python3 specsim.py. The counter climbs to 3 during training, so the out-of-bounds call is predicted in bounds; the rollback empties the registers but not the cache.*

> **key:** Speculation is safe for *results* and unsafe for *secrets*. The CPU guarantees that mispredicted work never changes what a program computes, but it was never designed to hide that the work happened. Every attack in lessons 7 to 11 is a way to steer transient instructions and then read their footprint.

**Quiz:** After a mispredicted branch is squashed, which state is guaranteed to look as if the wrong path never ran?
A. The cache contents
B. The architectural registers and memory
C. The branch predictor's history
D. All of the above

*Answer:* B. The architectural registers and memory. Rollback restores architectural state only. Caches and predictors keep whatever the transient instructions did to them, which is exactly what side channels read.

**Quiz:** Why do CPUs speculate at all, given these risks?
A. To save power when idle
B. Because the C standard requires it
C. Because waiting for every slow load before continuing would leave the core idle for hundreds of cycles at a time
D. To make branch prediction possible

*Answer:* C. Because waiting for every slow load before continuing would leave the core idle for hundreds of cycles at a time. A miss to DRAM costs hundreds of cycles; a correct guess lets the core do useful work during the wait. That is the performance the whole industry built on, as the Spectre paper notes.

## Lesson 7: Spectre variant 1: speculating past a bounds check

Plain idea: a bounds check is a branch, and branches are predicted. Train the predictor to expect "in bounds", then pass an out-of-bounds index: the CPU speculatively reads past the array, and a second, dependent load turns the secret byte into a cache footprint, as in the previous lesson's model.

**Spectre** was found independently by Jann Horn of Google Project Zero (Google's vulnerability research team) and by Paul Kocher with Daniel Genkin, Mike Hamburg, Moritz Lipp and Yuval Yarom. The name, per the [official site](https://spectreattack.com/), "is based on the root cause, speculative execution. As it is not easy to fix, it will haunt us for quite some time." Variant 1, **bounds check bypass**, is CVE-2017-5753.

The pattern from the [Spectre paper](https://spectreattack.com/spectre.pdf), assuming the attacker controls `x`:

```
if (x < array1_size)
    y = array2[array1[x] * 4096];
```

Read it as two loads. `array1[x]` is the out-of-bounds read; its value then picks which of 256 slots of `array2` gets loaded. Slots are 4096 bytes apart so that every value lands on a different cache line and page, which also keeps the hardware prefetcher from loading neighbours and blurring the result. After the misprediction is squashed, the attacker times loads of each `array2` slot (Flush+Reload, lesson 5): the one fast slot is the secret byte's value.

The attacker needs **gadget** code of this shape in the victim (or a way to make the victim generate it: a JIT compiler, an interpreter, the kernel's eBPF engine, which runs small user-supplied programs inside the kernel), plus a way to influence `x`.

**Animation: Bounds check bypass, step by step (toy model of lesson 6)**
1. array1 is the 8 cells at indices 0 to 7. Index 8 is outside it and holds a secret byte, 83. The probe row stands for the cache lines of array2, one per possible value.
2. Training: the program is called with x = 0, 1, 2, 3, all in bounds. The bounds check is always true, so the predictor learns to predict true.
3. Now x = 8 arrives, and array1_size is not in the cache, so the check is slow. The CPU predicts true and speculatively reads memory[8]: the secret 83.
4. The dependent load uses 83 to pick a line of array2. That line is fetched into the cache.
5. The check resolves false. The CPU squashes the loads and restores the registers: architecturally the read never happened. Line 83 stays in the cache.
6. Later, timing each probe line shows exactly one fast line, 83, and so the secret byte. Repeat with x = 9, 10, ... to read further.
7. With array_index_nospec, the index is clamped to the bounds without a branch, so even the speculative load reads inside the array (here index 0) and only public data reaches the probe.

```
/* VULNERABLE: from the Linux kernel's speculation guide. A mispredicted
   branch can load array[index] even when index >= MAX_ARRAY_ELEMS. */
int load_array(int *array, unsigned int index)
{
    if (index >= MAX_ARRAY_ELEMS)
        return 0;
    else
        return array[index];
}

/* FIXED: array_index_nospec() (from <linux/nospec.h>) returns an index
   bounded to [0, size) even under speculation, computed without a branch. */
int load_array(int *array, unsigned int index)
{
    if (index >= MAX_ARRAY_ELEMS)
        return 0;
    else {
        index = array_index_nospec(index, MAX_ARRAY_ELEMS);
        return array[index];
    }
}
```
*Vulnerable and fixed versions, quoted from the Linux kernel's speculation document (docs.kernel.org/staging/speculation.html).*

Why the fix works: the `if` only decides which way the program *should* go, and speculation can ignore it. `array_index_nospec()` computes the index itself with arithmetic (a mask that is all ones when the index is in range and zero otherwise), and current CPUs do not guess the results of arithmetic. Even on the mispredicted path the load uses a bounded index, so it can only reach data the caller was allowed to see.

Other variant 1 fixes:

- **lfence** (x86's load fence) after a bounds check stops later instructions from executing until the check is done. Intel and AMD recommend it, but the Spectre paper notes that fencing every branch would amount to disabling branch prediction, so compilers and auditors place it selectively. Linux used one in copy_from_user; since late 2024, 64-bit x86 masks the user pointer arithmetically instead, which is cheaper.
- **Index masking**, used by WebKit (Safari's engine): mask the index so it cannot reach far beyond the array.
- **Isolation**: if untrusted code cannot share a process with secrets, it has nothing to read (lesson 10).

**Case: Project Zero's PoC (proof of concept).** Jann Horn's [January 2018 write-up](https://googleprojectzero.blogspot.com/2018/01/reading-privileged-memory-with-side.html) did not find an exploitable gadget already in the kernel. Instead it made the kernel *generate* one with eBPF, and could read kernel memory at about 2000 bytes per second on an Intel Haswell Xeon. Horn reported the issues to Intel, AMD and Arm on 1 June 2017.

**Case: GhostRace (2024).** VUSec (Vrije Universiteit Amsterdam) and IBM Research Europe showed that locks are conditional branches too: a mutex that is architecturally held can be speculatively bypassed, creating **speculative race conditions** ([CVE-2024-2193](https://www.vusec.net/projects/ghostrace/)). Their scanner flagged 1,283 potential speculative use-after-free gadgets in the Linux kernel.

**Defender view.** Linux reports its variant 1 status in `/sys/devices/system/cpu/vulnerabilities/spectre_v1`, for example "Mitigation: usercopy/swapgs barriers and __user pointer sanitization". There is no log line for an attempt; prevention is the compiler and code-review work above, plus keeping untrusted code out of processes that hold secrets.

**Quiz:** Why does array_index_nospec() stop the attack when the if statement right above it did not?
A. It bounds the index with arithmetic, which the CPU computes rather than predicts, so even speculative loads use a safe index
B. It runs before the if statement
C. It flushes the cache after each call
D. It makes the branch predictor always predict false

*Answer:* A. It bounds the index with arithmetic, which the CPU computes rather than predicts, so even speculative loads use a safe index. Branches are predicted and can be wrong during speculation; current CPUs do not guess data computations. A branch-free clamp therefore holds on the speculative path too.

**Quiz:** In the Spectre v1 pattern, why is the secret byte multiplied by 4096 before indexing array2?
A. To encrypt it
B. Because pages must be accessed in order
C. To make the load slower and easier to time
D. So each possible value touches a different cache line and page, and the prefetcher does not pull in neighbours

*Answer:* D. So each possible value touches a different cache line and page, and the prefetcher does not pull in neighbours. The covert channel needs one distinct, cleanly separated cache line per value. A 4096-byte stride puts each value on its own page, which also defeats prefetching across page boundaries.

## Lesson 8: Spectre variant 2: injecting indirect branch targets

Plain idea: an **indirect branch** jumps to an address held in a register or memory (a function pointer, a C++ virtual call, a jump table). The CPU predicts the *target* with the **BTB** (branch target buffer), a table indexed by the branch's own address. On affected CPUs the BTB was shared across processes and privilege levels, and the Spectre paper notes that training only needs a branch at a virtual address that matches (or aliases to) the victim's. So an attacker can train it from their own process: when the victim's indirect branch runs, the CPU speculatively jumps to wherever the attacker chose.

Variant 2, **branch target injection**, is CVE-2017-5715. It borrows the idea of return-oriented programming from the exploit-mitigations course: the attacker does not inject code, they pick a **gadget** (a short useful instruction sequence) already in the victim and make the victim speculatively run it.

**Animation: Poisoning a shared branch target predictor**
1. Normal case: the victim's indirect call asks the BTB for a target and gets the one it used last time. Good guesses make indirect calls fast.
2. The attacker, in its own process, runs indirect branches at an address that maps to the same BTB entry, always jumping to the gadget's address. No access to the victim's memory is needed.
3. The victim's call now gets the poisoned prediction and speculatively runs the gadget, with whatever values sit in its registers at that moment.
4. The real target resolves and the gadget is squashed, but its dependent load already left a footprint, read back with Flush+Reload.
5. Mitigations cut the poisoned edge: retpolines stop the BTB being consulted, IBRS and eIBRS keep less privileged training from steering privileged branches, IBPB flushes predictions.

**Case: escaping a VM.** Project Zero's variant 2 PoC ran with root privileges inside a KVM guest (KVM is Linux's built-in hypervisor, from the os-security-isolation course) and read the *host* kernel's memory at about 1500 bytes per second, after 10 to 30 minutes of setup on a 64 GiB machine. That is why cloud providers treated variant 2 as an emergency: the boundary between tenants is the hypervisor.

**Retpoline.** Paul Turner of Google designed a software fix; the name is ["a portmanteau of return and trampoline"](https://support.google.com/faqs/answer/7625886), a construct that makes speculation "bounce" endlessly. Returns are predicted by a different structure, the **RSB** (return stack buffer), which records return addresses at each `call`. A retpoline replaces `jmp *%r11` with the sequence below, so that the only prediction the CPU can make leads into a harmless loop, while the real return goes to the real target.

**Animation: Retpoline replacing jmp *%r11 (x86 assembly, from Google's write-up)**
1. (1) A direct call, whose target is fixed at compile time, so nothing can poison it. It pushes the return address capture_spec onto the stack and into the RSB.
2. (2) Overwrite the stack copy with the real target from %r11. The RSB, a hidden hardware copy, still says capture_spec.
3. (3) ret: the CPU predicts the return from the RSB and speculatively goes to capture_spec, not anywhere an attacker trained.
4. (4) Speculation spins harmlessly in a pause loop. When ret resolves from the stack, execution continues at the real target and the loop's work is discarded.

**Hardware controls**, added to x86 by microcode updates (CPU firmware patches) and described in the Spectre paper:

- **IBRS** (Indirect Branch Restricted Speculation): branches in more privileged code are not steered by training from less privileged code.
- **STIBP** (Single Thread Indirect Branch Predictors): stops sibling hyperthreads on one core sharing predictions.
- **IBPB** (Indirect Branch Predictor Barrier): a flush; nothing before it can steer predictions after it, used when switching between processes or VMs.
- **eIBRS** (enhanced IBRS) in newer CPUs: turned on once at boot. The kernel documentation says it is more efficient than retpoline and should be used instead where available.

**Costs, as reported in January 2018.** LWN.net (a Linux news site) estimated retpoline's cost at 0 to 1.5 percent. Linux developer David Woodhouse wrote that on Broadwell and earlier, IBRS performance "really is painful". Retpolines also had a gap: Skylake-era Intel CPUs speculate more aggressively around returns (they can fall back to the BTB), and the kernel documentation says retpolines cover most but not all cases there.

**Defender view.** `/sys/devices/system/cpu/vulnerabilities/spectre_v2` names the active mitigation (for example eIBRS, IBPB, STIBP). Keep microcode current and make sure IBPB runs on VM switches on multi-tenant hosts; attempts leave no log line.

> **warn:** Variant 2 keeps coming back in new shapes: the kernel documentation now covers Branch History Injection (the branch *history* buffer is not isolated between privilege levels even with eIBRS), Retbleed (2022) showed that on Intel Core 6 to 8 and AMD Zen 1 and 2 returns can fall back to the BTB, defeating retpolines; lesson 11 covers Inception on AMD return prediction. Mitigation flags are a moving target; read the current kernel documentation for your CPU.

**Quiz:** What does a retpoline rely on to prevent branch target injection?
A. It encrypts function pointers
B. It turns the indirect jump into a return whose prediction comes from the RSB entry it created itself, so the BTB is never consulted
C. It disables the branch predictor completely
D. It moves the branch target into the kernel

*Answer:* B. It turns the indirect jump into a return whose prediction comes from the RSB entry it created itself, so the BTB is never consulted. The direct call plants a known RSB entry that leads to a harmless loop; the real target is taken from the stack only when the return resolves. Attacker training of the BTB is never used.

**Quiz:** A cloud host runs VMs from different customers on one CPU. Which variant 2 control specifically prevents one VM's training from steering the next VM after a switch?
A. IBPB on the switch between them
B. KPTI
C. array_index_nospec
D. Disabling the cache

*Answer:* A. IBPB on the switch between them. IBPB flushes indirect branch predictions so that code before the barrier cannot influence predictions after it. KPTI is for Meltdown and array_index_nospec for variant 1.

## Lesson 9: Meltdown: reading kernel memory, and why KPTI fixes it

Plain idea, recalled from the os-security-isolation and exploit-mitigations courses: for speed, the kernel is mapped into every process's address space, marked supervisor-only, so a system call does not need to switch page tables. On Linux and macOS the kernel half also maps *all of physical memory* (the **direct map**). The page-table permission check is what keeps user code out.

**Meltdown** (CVE-2017-5754; Project Zero called it variant 3, **rogue data cache load**) showed that on affected CPUs that check came too late. A user-mode load from a kernel address does fault, but before the fault takes effect, the loaded value is passed to the following instructions, which run transiently and can leave a cache footprint. The name, from its [authors](https://meltdownattack.com/): "the vulnerability basically melts security boundaries which are normally enforced by the hardware".

The [Meltdown paper](https://meltdownattack.com/meltdown.pdf), by Moritz Lipp, Michael Schwarz, Daniel Gruss and others at Graz University of Technology, Cyberus Technology and Google Project Zero (three teams found it independently), starts from a toy example. Line 3 below should never execute, because line 1 raises an exception. Yet after running it with `data = 84` and timing all 256 pages of `probe_array`, exactly one page was cached: page 84.

```
1  raise_exception();
2  // the line below is never reached
3  access(probe_array[data * 4096]);
```
*The Meltdown paper's Listing 1 (pseudo-code). Out-of-order execution ran line 3 before the exception from line 1 was handled; the architectural effects were discarded, the cache effect was not.*

Replace `data` with a load from a kernel address and the same mechanism leaks kernel memory: the load faults, but the value already flowed into the dependent access. The paper catches the fault with a signal handler (or suppresses it with Intel TSX, Transactional Synchronization Extensions, whose aborted transactions raise no fault) and reads the footprint with Flush+Reload.

What made Meltdown severe: no software bug was needed in the victim, it worked on all major operating systems, and it read arbitrary kernel and physical memory at 3.2 KB/s to 503 KB/s depending on the machine. Containers sharing a kernel (Docker, LXC) and Xen paravirtualised guests (VMs that run without hardware virtualisation, sharing an address space with the Xen hypervisor) were exposed to each other. The authors' FAQ said at disclosure that every Intel processor with out-of-order execution was potentially affected, effectively every one since 1995 except Itanium and Atom before 2013, with some Arm cores also affected. AMD stated that its processors were not affected, because they do not let even a speculative load use data from a more privileged page when the access would fault.

How it differs from Spectre: Meltdown needs no branch misprediction and no gadget in the victim; it exploits a missing privilege check during transient execution, so a fix in the kernel's memory layout can stop it. Spectre turns the victim's own correct code against it, which no layout change fixes.

**Animation: One address space before and after KPTI**
1. Before KPTI: the kernel half is mapped in every process, protected only by the supervisor-only bit in the page tables. Through the direct map it reaches all RAM.
2. Meltdown: user code loads a kernel address. On affected CPUs the value is forwarded to later instructions before the permission fault is raised.
3. A dependent load turns the value into a cache footprint, read with Flush+Reload. Repeat for each byte: the whole kernel and, through the direct map, other processes' data.
4. KPTI: while user code runs, its page tables map only the small entry/exit area. The kernel half is simply absent, so there is no translation to race against.
5. On each system call, interrupt or exception the stub switches to the full kernel page tables (writing CR3, the x86 page-table base register), and back on exit. That switch is the cost.

**KPTI** (Kernel Page-Table Isolation, from the KAISER patches covered in exploit-mitigations) gives each process two sets of page tables. The [kernel's PTI documentation](https://docs.kernel.org/arch/x86/pti.html) lists the cost: user page tables map only what entry and exit need (`struct cpu_entry_area`); a CR3 write costing "on the order of a hundred cycles" happens at every kernel entry and exit; each process needs an extra 4 KB; and on CPUs without **PCID** (process-context identifiers, which tag entries in the **TLB**, the cache of page-table lookups, so a switch need not flush them) every switch flushes the whole TLB.

Measured impact: LWN.net estimated about 5 percent in December 2017. Ars Technica reported that a benchmark doing almost nothing but system calls slowed by about 50 percent, and a PostgreSQL benchmark over loopback networking by 17 percent; real workloads with real network latency suffer less.

Intel's advisory covering the January 2018 issues is [INTEL-SA-00088](https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00088.html). Newer CPUs fix the root cause in hardware. On Arm, Linux skips KPTI on cores that advertise the **CSV3** feature field (its source code uses it to mean "this CPU doesn't need KPTI").

**Defender view.** Check `/sys/devices/system/cpu/vulnerabilities/meltdown` (lesson 10) on every host. An attempt leaves no log line, so prevention is the patched kernel with PTI on affected CPUs; response on an unpatched shared host is to patch and treat secrets in kernel memory as exposed.

**Quiz:** Why does KPTI stop Meltdown but not Spectre variant 1?
A. KPTI disables speculation in user mode
B. KPTI flushes the cache on every system call
C. Meltdown reads kernel memory that is mapped but forbidden; KPTI unmaps it, while Spectre makes the victim read its own mapped memory
D. Spectre does not use the cache

*Answer:* C. Meltdown reads kernel memory that is mapped but forbidden; KPTI unmaps it, while Spectre makes the victim read its own mapped memory. With the kernel unmapped there is no translation for a transient load to use. Spectre variant 1 abuses the victim's own legitimate mappings, so removing other mappings changes nothing.

**Quiz:** Which workload should you expect to slow down most after enabling KPTI on an older CPU without PCID?
A. A numerical simulation that rarely calls the kernel
B. A small-message server doing many system calls per request
C. A GPU training job
D. A program that only reads from its own heap

*Answer:* B. A small-message server doing many system calls per request. The cost is paid on every kernel entry and exit (CR3 switches and TLB flushes without PCID). System-call-heavy code pays most, as the roughly 50 percent microbenchmark slowdown shows.

## Lesson 10: Mitigations, their costs, and checking a real machine

Plain idea: no single switch fixes transient execution. Defences sit at every layer, each with a price:

- **Compiler and code**: `array_index_nospec`, `lfence`, retpolines (lessons 7 and 8), switched on in builds with flags such as GCC's `-mindirect-branch=thunk`, Clang's `-mretpoline`, MSVC's `/Qspectre` and LLVM's `-mspeculative-load-hardening` (a whole-program variant 1 defence with a noticeable cost).
- **Operating system**: KPTI, flushing predictors (IBPB) and CPU buffers on context switches, and sometimes turning off **SMT** (simultaneous multithreading, Intel's Hyper-Threading), because sibling threads share a core's caches and predictors.
- **Microcode and hardware**: IBRS and eIBRS, STIBP, and newer cores that are simply not affected.
- **Browsers**: process isolation and coarse timers, below.

**Browsers.** The Spectre paper showed JavaScript reading its browser process's memory. The V8 team (Chrome's JavaScript engine) described the response in [A year with Spectre](https://v8.dev/blog/spectre) (2019):

- **Timers**: `performance.now()` resolution was cut (in Chrome from 5 to 100 microseconds) and given random jitter, and all browsers disabled **SharedArrayBuffer**, shared memory between threads that could be used to build a nanosecond-resolution clock.
- But timers alone were not enough: an attacker can repeat a gadget until the difference is large; V8's researchers built gadgets with timing differences up to 600 microseconds.
- JIT mitigations (masking and "poisoning" values on mispredicted paths) cost less than 20 percent on the Octane benchmark (Google's JavaScript performance suite), yet the team concluded software mitigation of all Spectre leaks was infeasible: "the only effective mitigation is to move sensitive data out of the process's address space".

So Chrome shipped **Site Isolation** (each site in its own sandboxed renderer process) for desktop by May 2018, costing [10 to 13 percent more memory](https://www.chromium.org/Home/chromium-security/site-isolation/) in Chrome 67 with many tabs. Today MDN (Mozilla's web developer documentation) documents `performance.now()` at 5 microseconds in **cross-origin isolated** pages (served with the Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy headers, COOP and COEP) and 100 microseconds otherwise, and SharedArrayBuffer only in cross-origin isolated pages.

**Animation: Reported overheads of selected mitigations (upper ends)**
1. The 2018 picture. Different metrics (CPU time, memory, benchmarks): read each as 'how much it can hurt', not as a ranking. Typical costs are small; system-call-heavy work pays far more.
2. Later variants (lesson 11): Intel says some gather-heavy workloads may see up to 50 percent from the Downfall microcode; flushing branch predictors on every kernel entry against Inception cost 93.1 to 239.2 percent on Zen 1 and Zen 2 in the authors' benchmarks, so AMD shipped a cheaper fix instead.

**Checking a real machine.** Linux reports each issue in a file under `/sys/devices/system/cpu/vulnerabilities/`; the format is fixed by the kernel's ABI documentation (below). macOS on Apple silicon exposes the CPU's Arm feature flags through `sysctl`. The script reads whichever is present. On Linux, `lscpu` prints the same strings as one "Vulnerability" line per issue; on Windows, Microsoft's SpeculationControl PowerShell module (`Get-SpeculationControlSettings`) reports the equivalent settings, including KVA Shadow, Windows' name for KPTI. Only the macOS output is a captured run; the Linux block shows the documented format, not a captured output.

```
import os, platform, subprocess

VULN_DIR = "/sys/devices/system/cpu/vulnerabilities"

def linux_status():
    # One file per issue; each holds "Not affected", "Vulnerable..." or "Mitigation: ..."
    for name in sorted(os.listdir(VULN_DIR)):
        with open(os.path.join(VULN_DIR, name)) as f:
            print(f"{name:24} {f.read().strip()}")

def macos_arm_features():
    # Apple silicon exposes the CPU's Arm feature flags through sysctl.
    for flag in ["FEAT_CSV2", "FEAT_CSV3", "FEAT_SB", "FEAT_DIT", "FEAT_SSBS"]:
        out = subprocess.run(["sysctl", "-n", f"hw.optional.arm.{flag}"],
                             capture_output=True, text=True).stdout.strip()
        print(f"{flag:10} {out or 'n/a'}")

if os.path.isdir(VULN_DIR):
    linux_status()
elif platform.system() == "Darwin":
    macos_arm_features()
```
*Runnable on Linux or macOS. It only reads status; it changes nothing.*

```
$ python3 mitig.py
FEAT_CSV2  1
FEAT_CSV3  1
FEAT_SB    1
FEAT_DIT   1
FEAT_SSBS  0
```
*Real output on Apple silicon running macOS 26.7.1. A 1 means the CPU reports the feature; the next paragraph explains each flag.*

How to read the flags, using the meaning Linux's own arm64 code gives the same fields: **CSV2** set means branch targets trained in one context do not steer another (branch-history attacks, lesson 8, need their own mitigation); **CSV3** set means the CPU does not need KPTI; **SB** is a speculation barrier instruction compilers can use instead of heavier fences; **DIT** is the data-independent timing control from lesson 4; **SSBS** is a control for speculative store bypass (Spectre variant 4: a load runs ahead of an older store whose address is not yet known and reads the stale value, a case where the CPU does predict data flow). A 0 for SSBS only means that control is absent; on its own it does not say whether the CPU is affected.

```
# Format documented in the kernel ABI file sysfs-devices-system-cpu.
# One file per issue under /sys/devices/system/cpu/vulnerabilities/
# (meltdown, spectre_v1, spectre_v2, l1tf, mds, gather_data_sampling,
#  retbleed, tsa, vmscape, ...), each containing one of:
Not affected            # CPU is not affected by the vulnerability
Vulnerable              # CPU is affected and no mitigation in effect
Mitigation: $M          # CPU is affected and mitigation $M is in effect

# Boot-time policy (kernel parameter "mitigations="):
mitigations=auto        # default: mitigate all, leave SMT on
mitigations=auto,nosmt  # mitigate all, disable SMT if needed
mitigations=off         # disable all optional CPU mitigations
```
*Documented formats, not a captured output: the sysfs strings from the kernel ABI file and the mitigations= options from the kernel parameter documentation.*

> **warn:** `mitigations=off` is sometimes recommended in benchmark blogs. On any machine that runs code you do not fully trust (a browser, CI jobs, containers from others, VMs of other tenants), that trades a few percent of speed for letting that code read memory it should not. Measure your workload first; most of the cost is concentrated in system-call-heavy paths.

> **tip:** Defender checklist: keep microcode and firmware (BIOS/UEFI) current, since many mitigations are microcode plus OS working together (Linux also reports outdated microcode in a file named `old_microcode`); keep the default `mitigations=auto`; on multi-tenant hosts consider `auto,nosmt`; and inventory the files above across your fleet so a new advisory becomes a query, not a scramble.

**Quiz:** V8's team cut timer resolution and added jitter in 2018, yet concluded that site isolation was still necessary. Why?
A. Timers could not be changed in all browsers
B. Site isolation is faster than coarse timers
C. Coarse timers broke too many websites and were rolled back
D. Attackers can amplify a gadget by repeating it until the timing difference is large, so coarse timers only slow attacks down

*Answer:* D. Attackers can amplify a gadget by repeating it until the timing difference is large, so coarse timers only slow attacks down. The blog describes amplification giving differences up to 600 microseconds, far above a 100-microsecond clock. Only keeping secrets out of the attacker's process removes what there is to read.

**Quiz:** A Linux server shows 'Vulnerable' in /sys/devices/system/cpu/vulnerabilities/mds. What does that string mean, per the kernel's ABI documentation?
A. The CPU is affected and no mitigation is in effect
B. The CPU is not affected
C. A mitigation is active but SMT is on
D. The kernel could not determine the status

*Answer:* A. The CPU is affected and no mitigation is in effect. The documented values are 'Not affected', 'Vulnerable' (affected, no mitigation) and 'Mitigation: ...' naming the active mitigation. Check microcode and kernel parameters next.

## Lesson 11: The family grows: Foreshadow, MDS, Downfall, Zenbleed, Inception

Plain idea: after January 2018, researchers asked the same question of every structure inside a CPU core: can a transient instruction see data it should not, and can that data leave a footprint? The answer was often yes. The bugs below share Meltdown's shape (a transient load gets data from the wrong place) or Spectre's (predictions steered by the attacker); what changes is *which* internal structure leaks. They are covered at advisory level: what leaked, who was affected, and how it was fixed.

**Animation: Which core structure each attack leaked from**
1. Inside one CPU core: caches, buffers between the core and the cache, register files and predictors. All are shared by whatever runs on that core, including both hyperthreads.
2. 2018, Foreshadow / L1TF: a not-present page-table entry still steers a transient read of the L1 data cache. SGX enclaves, VMs and the kernel exposed.
3. 2019, MDS: RIDL and ZombieLoad sample in-flight data from fill buffers and load ports; Fallout from the store buffer. Fix: clear the buffers on each switch to user space.
4. 2023, Downfall (Intel) and Zenbleed (AMD): the vector register file, used by everyday string and copy functions, leaks between processes and VMs.
5. 2023 to 2024: Inception poisons AMD return prediction from a transient window; GhostRace shows lock-protected kernel code can be bypassed speculatively.

**Foreshadow / L1TF (2018).** Jo Van Bulck, Frank Piessens and Raoul Strackx (KU Leuven) and, independently, researchers from the Technion, the University of Michigan and the University of Adelaide found that when a page-table entry is marked *not present*, affected Intel CPUs still use the physical address bits in it during transient execution and read whatever is in the L1 data cache. [Foreshadow](https://foreshadowattack.eu/) read memory protected by Intel SGX (Software Guard Extensions) enclaves, regions that even the OS cannot read (lesson 14), including the machine's private attestation key. Intel, investigating, found the wider "next generation" cases that reach other VMs, the hypervisor, the kernel and System Management Mode (SMM, a firmware mode more privileged than the OS), under the name **L1 Terminal Fault** (CVE-2018-3615, CVE-2018-3620, CVE-2018-3646). Because hyperthreads share the L1 cache, the kernel's L1TF documentation treats SMT as part of the problem: hypervisors flush L1 on VM entry, and fully protecting VMs may mean disabling SMT.

**MDS (2019).** Microarchitectural Data Sampling: transient loads could pick up stale data from internal buffers rather than the cache: line fill buffers, load ports and store buffers. VUSec's RIDL (Rogue In-Flight Data Load) and the Fallout and ZombieLoad papers showed leaks across processes, the kernel and VMs. Linux's mitigation clears those CPU buffers on every return to user space, using a microcode update. Fallout's authors noted that Coffee Lake Refresh CPUs with hardware Meltdown fixes were *more* vulnerable to their attack than older ones.

**Downfall (2023).** Its finder named it as a successor to Meltdown and Fallout that defeats security boundaries again. Daniel Moghimi (Google) found that the AVX (Advanced Vector Extensions) **gather** instruction, which loads scattered memory elements into one vector register, transiently exposes stale contents of the internal vector register file shared by everything on a core ([CVE-2022-40982](https://downfall.page/), Intel's [INTEL-SA-00828](https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00828.html); Linux calls it Gather Data Sampling). Affected: Intel Core 6th (Skylake) to 11th (Tiger Lake) generation. Demonstrated: stealing AES keys from another user and reading kernel data. Fix: a microcode update blocking transient gather results; Intel said some workloads may see up to 50 percent overhead. Reported 24 August 2022, public 8 August 2023.

**Zenbleed (2023).** Tavis Ormandy (Google) found that AMD Zen 2 cores could mispredict a `vzeroupper` instruction (which zeroes the upper half of the 256-bit vector registers) and roll it back incorrectly, leaving a register pointing at physical register-file space already reused by other code: in Ormandy's words a use-after-free inside the CPU ([CVE-2023-20593](https://lock.cmpxchg8b.com/zenbleed.html)). Because `strlen`, `memcpy` and `strcmp` use vector registers, it leaked other processes' and VMs' data at about "30 kb per core, per second" with no timing measurement at all. Found by fuzzing: each random program was also run in a serialised form (with fences that stop speculation), and any difference in final state flagged a CPU bug. Fix: AMD microcode; setting a "chicken bit" (a configuration bit in a model-specific register, DE_CFG[9]) was the workaround.

**Inception (2023).** The COMSEC group at ETH Zurich showed that on all AMD Zen CPUs a *mispredicted* instruction can itself train the predictor ("Training in Transient Execution"), and with **Phantom speculation** (CVE-2022-23825) even a plain XOR can be predicted as a call. Together, Inception ([CVE-2023-20569](https://comsec.ethz.ch/research/microarch/inception/)) hijacks return predictions despite earlier mitigations. The name follows the film: it "plants an idea in the CPU while it is in a sense dreaming". Flushing branch predictor state on every kernel entry cost 93.1 to 239.2 percent on Zen 1 and Zen 2 in the authors' benchmarks; AMD's Linux mitigation instead funnels kernel returns through one safe location (the kernel calls this SRSO, Speculative Return Stack Overflow).

The list kept growing in 2025: [SLAP and FLOP](https://predictors.fail/) showed Apple's M2/A15 and later chips leaking browser data through load-address and load-value prediction, and ETH Zurich's Branch Privilege Injection (CVE-2024-45332) brought variant 2 back despite eIBRS on Intel cores since the 9th generation. Add GhostRace (lesson 7) and the many variant 2 descendants, and the lesson is clear: transient execution is a class of bugs, not one bug.

```
# Excerpt from the kernel's parameter documentation: per-issue switches
# that "mitigations=off" turns off together (x86 unless marked).
gather_data_sampling=off    # Downfall
l1tf=off                    # Foreshadow / L1 Terminal Fault
mds=off                     # RIDL, Fallout, ZombieLoad
nopti                       # Meltdown's KPTI
nospectre_v1
nospectre_v2                # also ARM64
spec_rstack_overflow=off    # SRSO, the kernel's name for Inception

# "auto,nosmt" instead selects, for example:
l1tf=flush,nosmt
mds=full,nosmt
```
*From the Linux kernel parameter documentation (docs.kernel.org/admin-guide/kernel-parameters.html), trimmed; comments naming the attacks are added here. Each switch maps to a file in /sys/devices/system/cpu/vulnerabilities.*

**Defender view.** Prevention is patch logistics: microcode (often shipped inside BIOS/UEFI updates or loaded by the OS), kernel updates, and hypervisor updates, coordinated because many fixes need all three. Cloud providers publish their own bulletins (for Downfall, AWS's [AWS-2023-007](https://aws.amazon.com/security/security-bulletins/AWS-2023-007/)). Detection of exploitation is close to impossible from logs; detection of *exposure* is easy: the sysfs files from lesson 10 plus microcode versions, collected fleet-wide. Response: patch, and for cloud tenants on shared hardware, treat keys handled during the exposure window as at risk.

**Quiz:** Zenbleed leaked data without any cache timing measurement. What made that possible?
A. It used Rowhammer to flip register bits
B. The faulty rollback left the attacker's vector register referring to register-file contents written by other code, so the data could simply be read
C. It disabled the cache
D. It needed physical access to the CPU

*Answer:* B. The faulty rollback left the attacker's vector register referring to register-file contents written by other code, so the data could simply be read. Ormandy describes it as a use-after-free in the register file: the stale data became architecturally visible in the attacker's own register. No covert channel was needed, which is why it was fast.

**Quiz:** Why do several of these mitigations mention SMT (hyperthreading)?
A. SMT threads have separate caches
B. SMT makes speculation impossible
C. Sibling hyperthreads share the core's L1 cache, buffers and register file, so an attacker on one sibling can sample data from the other while it runs
D. Hypervisors cannot run with SMT on

*Answer:* C. Sibling hyperthreads share the core's L1 cache, buffers and register file, so an attacker on one sibling can sample data from the other while it runs. Clearing buffers on a context switch does not help when the attacker runs at the same time on the sibling thread. Hence options such as auto,nosmt and core scheduling.

## Lesson 12: Rowhammer: flipping bits in memory you never wrote

Plain idea: main memory is **DRAM** (dynamic random-access memory). Each bit is a tiny capacitor that is charged or not, plus a transistor that connects it. Cells are arranged in rows; every cell in a row shares one wire, the **wordline**. Reading anything in a row **activates** it: the wordline is raised and the whole row is copied into a row buffer. Capacitors leak, so the memory controller **refreshes** every row periodically: DDR3 specifies every 64 ms (8192 refresh commands, one every 7.8 microseconds). "Dynamic" refers to this need for constant refreshing.

The surprise: activating one row over and over disturbs the cells in the rows next to it. Yoongu Kim, Onur Mutlu and colleagues at Carnegie Mellon University and Intel Labs showed it in 2014, in [Flipping Bits in Memory Without Accessing Them](https://users.ece.cmu.edu/~yoonguk/papers/kim-isca14.pdf). The name **Rowhammer** describes the act: hammering one row with activations.

Their measurements (ISCA 2014, the International Symposium on Computer Architecture):

- Disturbance errors in 110 of 129 DDR3 modules from three major manufacturers; every module made in 2012 and 2013 was affected.
- As few as 139,000 activations of a row caused an error, while a 64 ms refresh window allows up to about 1.14 million activations. Up to one cell in 1,700 was susceptible.
- Root cause: repeatedly toggling a wordline's voltage makes nearby cells leak charge faster. If a cell loses enough before its next refresh, its bit flips.
- A user-level program could trigger it on real Intel and AMD machines simply by reading two addresses and flushing them from the cache between reads, so every read went to DRAM.

**Animation: DRAM rows during a hammering attempt (simplified)**
1. Four adjacent rows in one bank. Each cell holds a bit as charge. Refresh rewrites every row within 64 ms, so normally slow leakage never matters.
2. The attacker repeatedly reads addresses in rows 4 and 6 (double-sided: both neighbours of row 5), flushing them from the cache each time so every read activates the row.
3. Each activation disturbs row 5's cells. After enough activations within one refresh window (as few as 139,000 in Kim et al.), a weak cell has lost too much charge.
4. Bit flip: cell 4 of row 5 reads 0 instead of 1. The attacker never wrote to row 5, which may belong to another process or the kernel.
5. Defence, TRR (target row refresh): logic inside the DRAM counts activations, spots rows 4 and 6 as aggressors and refreshes their neighbours early, before charge runs out.
6. TRRespass (2020): the tracker can only follow a few rows, so hammering many aggressor rows at once overwhelms it and flips return. Later work found more such blind spots.

**From reliability bug to security bug.** In March 2015 Mark Seaborn and Thomas Dullien of Google Project Zero published [two working exploits](https://googleprojectzero.blogspot.com/2015/03/exploiting-dram-rowhammer-bug-to-gain.html), tested on laptops:

- **Sandbox escape** from Native Client (NaCl, Chrome's sandbox for native code): flips in already-validated code changed which register an indirect jump used. Google fixed this by forbidding the CLFLUSH instruction in NaCl (CVE-2015-0565).
- **Kernel privilege escalation** on Linux: fill memory with page tables, then flip a bit in a **page-table entry** (PTE) so it points at one of the attacker's own page tables. Write access to a page table means access to all physical memory.

They also introduced double-sided hammering (both neighbours of the victim row), which on many machines was the only way to get flips in reasonable time. The lesson for defenders: software isolation (sandboxes, kernel/user, VMs) assumes memory holds what was written, and Rowhammer breaks that assumption from unprivileged code. It is not only a native-code problem: Rowhammer.js (Gruss, Maurice and Mangard, 2016) hammered from JavaScript in a browser, evicting lines through the cache instead of flushing them, and Flip Feng Shui (VUSec and KU Leuven, 2016) used memory deduplication, where the host merges identical pages, to place another VM's page on a vulnerable row and flip bits in its RSA public keys.

**Defences and how they fared.**

- **ECC** (error-correcting code) memory adds check bits per 64-bit word, a 12.5 percent capacity overhead. Common **SECDED** codes (single error correction, double error detection) fix one flipped bit and detect two. Kim et al. found words with several flips, so ECC turns many attacks into crashes but is not a guarantee (the script below works through their table).
- **Faster refresh**: refreshing more often shortens the window. ETH Zurich's 2025 [Phoenix](https://comsec.ethz.ch/research/dram/phoenix/) work found tripling the refresh rate stopped their attack at an 8.4 percent cost on SPEC CPU2017 (a standard suite of CPU-intensive benchmark programs).

- **TRR** inside DDR4 chips: [TRRespass](https://www.vusec.net/projects/trrespass/) (VUSec and ETH Zurich, 2020) found bit flips on 13 of 42 DDR4 modules with many-sided patterns, and showed phone memory (LPDDR4) affected too.
- **Half-Double** (Google, 2021): flips two rows away from the hammered row, a sign the effect grows as cells shrink. Google worked with **JEDEC**, the industry body that writes DRAM standards, on mitigations.
- **DDR5**: Phoenix flipped bits on all 15 SK Hynix DDR5 modules tested, made between 2021 and 2024, and showed on-die ECC does not stop Rowhammer. Because DRAM in the field cannot be updated, the authors expect these modules to stay vulnerable for years. JEDEC's standard answers are Refresh Management (RFM, extra refresh commands the memory controller issues) in DDR5 and, since April 2024, Per Row Activation Counting (PRAC): a counter for every row and a back-off signal that makes the controller pause and refresh.

```
# Kim et al. (ISCA 2014), Table 5: 64-bit words with 1, 2, 3 or 4 flipped bits
table = {"A23": [9_709_721, 181_856, 2_248, 18],
         "B11": [2_632_280, 13_638, 47, 0],
         "C19": [141_821, 42, 0, 0]}

# SECDED ECC: corrects 1 flip, detects 2, may miss 3 or more.
for module, (one, two, three, four) in table.items():
    total = one + two + three + four
    print(f"{module}: corrected {one/total:7.3%}  detected-only {two/total:6.3%}"
          f"  may go unnoticed {(three + four)/total:6.3%}  ({three + four} words)")
```
*Runnable. The counts are Kim et al.'s Table 5: 64-bit words with 1, 2, 3 or 4 victim cells in three modules.*

```
A23: corrected 98.139%  detected-only 1.838%  may go unnoticed 0.023%  (2266 words)
B11: corrected 99.483%  detected-only 0.515%  may go unnoticed 0.002%  (47 words)
C19: corrected 99.970%  detected-only 0.030%  may go unnoticed 0.000%  (0 words)
```
*Real output. SECDED fixes the single-flip words and can detect double flips; with three or more, Kim et al. note it cannot even detect the error, which means silent data corruption.*

**Defender view.** Prevent: buy ECC memory for servers, apply firmware updates that raise refresh rates or improve in-DRAM mitigations, and do not expose cache-flush or uncached memory access to untrusted code where you control the sandbox (as NaCl did). Detect: ECC-equipped machines report corrected errors; a sudden rise on one host is worth investigating as either failing hardware or hammering. Respond: replace affected modules and treat a corrected-error storm on a multi-tenant host as a security event, not only a hardware ticket.

**Quiz:** Why did the 2015 kernel exploit target page-table entries specifically?
A. One flipped bit in a PTE can redirect it to a page table the attacker controls, giving read-write access to all physical memory
B. Page tables are stored in the CPU cache, which is easier to hammer
C. PTEs are protected by ECC
D. The kernel rereads page tables every 64 ms

*Answer:* A. One flipped bit in a PTE can redirect it to a page table the attacker controls, giving read-write access to all physical memory. A PTE holds a physical page number; flipping a low bit makes it point elsewhere. If it lands on one of the attacker's own page tables (memory was sprayed with them), the attacker can map any physical page.

**Quiz:** A vendor says its DDR4 modules are 'Rowhammer-free because of TRR'. Which finding best tests that claim?
A. Kim et al. 2014 on DDR3
B. The Project Zero NaCl exploit
C. Cold boot attacks
D. TRRespass 2020, which flipped bits on 13 of 42 DDR4 modules by hammering many rows at once

*Answer:* D. TRRespass 2020, which flipped bits on 13 of 42 DDR4 modules by hammering many rows at once. TRR tracks a limited number of aggressor rows. Many-sided hammering overwhelms the tracker, which TRRespass demonstrated on DDR4 modules sold with TRR.

## Lesson 13: Power, EM, sound and faults: physical side channels

Plain idea: chips are built from transistors, and every time one switches, current flows. How much depends on *what* is being computed and on *which data*. An attacker who can measure the current, its radio emission or even the sound of the power circuitry watches the computation from the outside. And an attacker who can disturb the power or clock can make the chip compute *wrong* answers that reveal the key.

Paul Kocher, Joshua Jaffe and Benjamin Jun introduced two levels of power analysis in [Differential Power Analysis](https://www.paulkocher.com/doc/DifferentialPowerAnalysis.pdf) (CRYPTO 1999), with **smart cards** (bank, SIM and ID cards with a small processor) as the main target, since the attacker holds the card and can put a resistor in its power line.

**SPA** (simple power analysis) reads one trace directly. In their DES trace the 16 rounds are plainly visible, and conditional branches show up as different shapes. For RSA's square-and-multiply (lesson 2), squaring and multiplying often look different, so the trace spells out the operation sequence and the exponent bits with it. Their advice: avoid using secret values to choose branches; even then, some processors' microcode makes power depend on operand values.

**Animation: Simple power analysis of square-and-multiply (toy exponent 1011)**
1. One power trace of the computation from lesson 2: seven operations. Squares (S) and multiplies (M) draw current differently, so they look different.
2. Reading it: an S followed by M is a 1 bit, an S alone is a 0 bit. S M, S, S M, S M gives 1, 0, 1, 1: the secret exponent, from a single trace.
3. Removing the visible pattern: perform the same operations for every bit (here S then M each time, discarding the unneeded result). SPA sees a uniform rhythm; data-dependent power remains for DPA, so add blinding too. A discarded multiply invites a fault attack (fault it; an unchanged result means the bit was 0), so libraries prefer the Montgomery ladder, where every operation's result is used.

**DPA** (differential power analysis) works when single traces are too noisy. Record many traces with known inputs. Guess part of the key; for each trace, predict one bit of an intermediate value under that guess; split the traces into two groups by the predicted bit and subtract the group averages. With the right guess, the difference shows a spike where that bit is processed; with a wrong guess, the groups are random and the difference averages towards zero. Each key part is attacked separately, so the search is small. The authors reported a refined variant finding DES keys with fewer than 15 traces from most smart cards.

Their defences: reduce the signal (constant execution paths, balanced Hamming weights, shielding), add noise, and design protocols so leakage cannot accumulate (update keys often, limit how many times a key is used). They stress that signal reduction cannot reach zero against an attacker with unlimited samples. The main countermeasure today is **masking**: every secret intermediate is split into random shares that are processed separately, so no single point in a trace correlates with the key. Attacks moved on too: **correlation power analysis** (Brier, Clavier and Olivier, 2004) correlates traces with a predicted power model instead of splitting them by one bit.

**EM** analysis measures the same activity as radio emission, sometimes from a distance; the US government's classified TEMPEST programme, mentioned in the DPA paper, exists to contain such emanations.

**Defender view.** Prevent with evaluated hardware (smart cards and HSMs, hardware security modules, certified against physical attack; evaluators run leakage tests such as TVLA, a Welch t-test between traces taken with fixed and random inputs) and physical control of devices; detect through tamper and glitch sensors where the chip logs them; respond by revoking keys held on lost or stolen devices.

**Sound, 2013.** Daniel Genkin, Adi Shamir and Eran Tromer extracted [full 4096-bit RSA keys](https://cs.tau.ac.il/~tromer/acoustic/) from GnuPG on several laptop models within an hour, from the sound of the voltage regulator's capacitors and coils during decryption of chosen ciphertexts, using a mobile phone next to the laptop or a parabolic microphone 4 metres away. Touching the laptop's chassis also worked as a probe. GnuPG fixed it (CVE-2013-4576) with countermeasures they proposed, and implementations using ciphertext blinding appeared less vulnerable.

**Hertzbleed, 2022.** Yingchen Wang and colleagues (University of Texas at Austin, UIUC and University of Washington) showed that **DVFS** (dynamic voltage and frequency scaling: the CPU lowers its clock to stay within power and thermal limits) makes the *frequency*, and so the running time, depend on power, and power depends on data. Power analysis became [remote timing](https://www.hertzbleed.com/): they extracted keys from SIKE (Supersingular Isogeny Key Encapsulation, a post-quantum candidate since broken by unrelated mathematics), implemented as "constant time", over the network. Frequency is measured in hertz (cycles per second), so frequency changes become time changes. CVE-2022-24436 (Intel) and CVE-2022-23823 (AMD); the researchers report that neither vendor planned microcode patches. Disabling Turbo Boost stops it in most cases, at a large performance cost.

**Fault injection.** Instead of watching, disturb: briefly drop the supply voltage (a **voltage glitch**), shorten a clock cycle, or pulse an EM field, so that one instruction computes a wrong result or is skipped. Dan Boneh, Richard DeMillo and Richard Lipton showed in 1997 that ["an implementation of RSA based on the Chinese Remainder Theorem can be broken using a single erroneous signature"](https://crypto.stanford.edu/~dabo/pubs/abstracts/faults.html): one half of the computation is wrong and the other right, and that mismatch reveals a prime factor of the key.

**Plundervolt (2019)**, from plunder (to steal something precious) and volt: Kit Murdock, David Oswald and Flavio Garcia (University of Birmingham) with Jo Van Bulck, Daniel Gruss and Frank Piessens used the software interface for undervolting Intel CPUs (normally a power-saving tweak) to inject faults into SGX enclaves, recovering keys and causing memory-safety errors. An attacker with root on the host is in SGX's threat model, so this mattered. Intel's fix: [microcode plus BIOS updates to disable the undervolting interface](https://plundervolt.com/), with the state visible in remote attestation.

The standard defence for signatures, which the 1997 paper's title asks for ("on the importance of checking"), is to verify a result before releasing it:

```
# Toy RSA (p=61, q=53). Real keys are 2048+ bits; the logic is the same.
p, q, e, d = 61, 53, 17, 2753
n = p * q
dp, dq, q_inv = d % (p - 1), d % (q - 1), pow(q, -1, p)

def sign_crt(m, glitch=False):
    sp = pow(m, dp, p)                 # half the work mod p
    sq = pow(m, dq, q)                 # half the work mod q
    if glitch:
        sp = (sp + 1) % p              # simulate a fault in one half
    return sq + q * ((q_inv * (sp - sq)) % p)

def sign_checked(m, glitch=False):
    s = sign_crt(m, glitch)
    if pow(s, e, n) != m:              # verify with the public key first
        raise RuntimeError("fault detected: signature withheld")
    return s

print("normal :", sign_checked(65))
try:
    print("glitch :", sign_checked(65, glitch=True))
except RuntimeError as err:
    print("glitch :", err)
```
*Runnable. A toy RSA-CRT signer with a simulated fault and a check before release. Real implementations add hardware fault sensors too.*

```
normal : 588
glitch : fault detected: signature withheld
```
*Real output. 588 is the correct signature of 65. The glitched signature fails verification with the public key and is never released, so there is no faulty output to analyse.*

> **key:** Physical side channels need the attacker close to the device, but that is exactly the threat model of smart cards, phones, payment terminals, hardware wallets and secure enclaves. Hertzbleed shows the line between physical and remote is not fixed: when power controls frequency, power becomes timing.

**Quiz:** In DPA, what tells the attacker that a key guess is right?
A. The card returns an error
B. Splitting the traces by a bit predicted under that guess gives group averages that differ clearly at some point in time, while wrong guesses give near-zero differences
C. A single trace shows the key bits directly
D. The power trace becomes shorter

*Answer:* B. Splitting the traces by a bit predicted under that guess gives group averages that differ clearly at some point in time, while wrong guesses give near-zero differences. Correct guesses predict real intermediate values, so the split correlates with actual power use and the difference of means shows a spike. Wrong guesses split traces randomly.

**Quiz:** Why did Hertzbleed affect code that was written to be constant-time?
A. CPU frequency scaling depends on power draw, which depends on data, so the same instructions run at different speeds for different data
B. The code had a secret-dependent branch
C. SIKE used lookup tables
D. The attack needed physical access to measure power

*Answer:* A. CPU frequency scaling depends on power draw, which depends on data, so the same instructions run at different speeds for different data. Constant-time rules control which instructions and addresses run. Hertzbleed changes how fast the same instructions run, through data-dependent power and frequency, and needs no power probe.

## Lesson 14: Trusted hardware: TPMs, measured boot and secure enclaves

Plain idea: if the operating system can be compromised, keys should live somewhere it cannot reach, and the machine should be able to *prove* what software it booted. Trusted hardware is a small, separate component with its own protected storage and a narrow interface.

Why keys in normal RAM are not enough: J. Alex Halderman and colleagues at Princeton showed in 2008 with **cold boot attacks** that DRAM contents [fade over seconds to minutes](https://freedom-to-tinker.com/2008/02/21/new-research-result-cold-boot-attacks-disk-encryption/) after power is cut, and far longer when chilled (around minus 50 degrees Celsius with an inverted can of compressed air, the chips kept data for ten minutes or more out of the machine). They read disk-encryption keys out of memory and defeated BitLocker (Windows' disk encryption) despite its TPM (Trusted Platform Module, explained next), because the TPM had already released the key into RAM.

**TPM** (Trusted Platform Module), specified by the Trusted Computing Group (TCG), is either a discrete chip or a hardware-protected mode of the main processor. Per Microsoft's [TPM documentation](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/switch-pcr-banks-on-tpm-2-0-devices) and related pages, it provides:

- Keys whose private part never leaves the TPM, including the **endorsement key**, an RSA key pair held inside it.
- **PCRs** (Platform Configuration Registers): registers that cannot be written, only *extended*. Each new value is the hash of the old value concatenated with the new measurement. A PC TPM has at least 24 PCRs, and the first 16 reset only when the TPM itself resets.
- **Sealing**: a key can be bound to expected PCR values and is released only if they match, which is how BitLocker ties the disk key to an untampered boot.
- **Anti-hammering**: after too many wrong PINs, the TPM locks out further guesses for a while.

$$
\text{PCR}_{\text{new}} = \text{Hash}\left(\text{PCR}_{\text{old}} \,\|\, \text{measurement}\right)
$$
*The extend operation. Order matters and no step can be undone, so the final value commits to the whole boot sequence.*

**Animation: Measured boot, attestation and unsealing**
1. Firmware measures the bootloader (hashes it) and extends a PCR with that hash before running it. Secure Boot (os-security-isolation course) checks signatures; measured boot records what ran.
2. Each stage measures the next before handing over, and also appends an entry to an event log kept in normal memory.
3. Attestation: a verifier sends a fresh random nonce; the TPM signs the PCR values plus the nonce with a key only it holds.
4. The verifier replays the event log, recomputes the expected PCRs and compares. A match proves the log is genuine; the log shows what booted.
5. Unsealing: the OS asks for the disk key. The TPM releases it only because the PCRs equal the values it was sealed to. A modified bootloader would change the PCRs and the key would stay sealed.

```
import hashlib

def extend(pcr, component):
    measurement = hashlib.sha256(component).digest()
    return hashlib.sha256(pcr + measurement).digest()   # PCR = H(PCR || new)

def boot(chain):
    pcr = bytes(32)                     # PCRs start at zero after reset
    for component in chain:
        pcr = extend(pcr, component)
    return pcr.hex()[:16]

good = [b"firmware v1.2", b"bootloader v7", b"kernel 6.12"]
evil = [b"firmware v1.2", b"bootloader v7 + bootkit", b"kernel 6.12"]
swap = [b"bootloader v7", b"firmware v1.2", b"kernel 6.12"]

print("expected boot :", boot(good))
print("tampered boot :", boot(evil))
print("same parts, other order:", boot(swap))
```
*Runnable model of PCR extension with SHA-256. Shows the first 16 hex digits of the final PCR.*

```
expected boot : 889ba8a4c8997388
tampered boot : 3a5d19c89cee5be1
same parts, other order: 1d63841adffe148e
```
*Real output. Changing one component, or only the order, gives an unrelated final value, so a key sealed to the expected value will not unseal.*

Cold boot still matters: the TPM protects the key until boot, then the OS must hold it in RAM to use it. Microsoft's [BitLocker countermeasures](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/countermeasures) recommend **preboot authentication** (a PIN before the key is ever loaded) against memory remanence and DMA (direct memory access, a device reading RAM without the CPU) attacks, and use the TCG's Memory Overwrite Request to clear RAM on reset. A discrete TPM also hands the unsealed key to the CPU over the motherboard bus unencrypted, so an attacker with physical access can sniff it from a setup that relies on the TPM alone; a preboot PIN, or encrypted sessions between CPU and TPM, closes that gap. And the TPM is only as good as its own code: lesson 15's ROCA case broke RSA keys generated inside Infineon TPMs.

**Secure enclaves** go further: run code in isolation from the OS on the main processor.

- **Intel SGX** (Software Guard eXtensions): an application creates an **enclave**, a private memory region in the **EPC** (Enclave Page Cache) that only code inside it can access; per the [Linux kernel's SGX documentation](https://docs.kernel.org/arch/x86/sgx.html) it is encrypted before it leaves the last-level cache. Intel has since deprecated SGX on client Core processors (from the 11th and 12th generations) and keeps it on Xeon servers; cloud confidential computing has moved to whole-VM TEEs such as [Intel TDX](https://docs.kernel.org/arch/x86/tdx.html) and AMD SEV-SNP. Those inherit the problem: on SEV-SNP, CacheWarp (2023) let a malicious hypervisor silently revert a guest's recent memory writes, and BadRAM (2024) used a tampered memory module that reports double its size to alias addresses and replay encrypted data. The threat model includes a malicious OS, which made SGX the favourite target of this course's attacks: Foreshadow extracted attestation keys, Plundervolt faulted enclaves by undervolting, and the 2022 SGX.Fail study showed real deployments (the Secret Network blockchain, CyberLink PowerDVD) could not keep up with SGX's patch cycle.

- **Arm TrustZone** splits the processor into a **secure world** and a **non-secure world**, separated in hardware; software called the **secure monitor** switches between them. The secure world typically runs a trusted OS forming a **TEE** (Trusted Execution Environment) for authentication, payment keys and DRM, per [Arm's overview](https://www.arm.com/technologies/trustzone-for-cortex-a).
- **Apple's Secure Enclave** is a separate subsystem on the chip, isolated from the main processor, with its own Boot ROM, AES engine and protected memory, running sepOS on an L4 microkernel. Per [Apple's Platform Security guide](https://support.apple.com/guide/security/secure-enclave-sec59b0b31ff/web), it runs at a lower clock speed partly to resist clock and power attacks; its Memory Protection Engine encrypts and authenticates its memory with anti-replay protection (A11 and later); and a per-device UID key is fused into the chip at manufacture; from the A9 on it is generated inside the Secure Enclave so that it is not available to Apple or its suppliers.

The trend is from *sharing a core* (SGX: enclave and attacker on the same core, so every lesson 5 to 11 channel applies) towards *separate processors* (Secure Enclave, discrete TPMs), which removes most shared microarchitectural state.

> **warn:** An enclave or TEE protects against software that cannot reach its memory. It does not remove side channels: if enclave code runs on the same core as the attacker, its cache footprint, branch history and timing are as observable as any other program's. Enclave code must still be constant-time.

**Quiz:** BitLocker seals the disk key to PCR values. An attacker replaces the bootloader with one that logs keystrokes. What happens at the next boot?
A. The TPM detects the new bootloader's signature and deletes the key
B. Nothing: PCRs only record the kernel
C. The bootloader's hash changes the PCR value, so the TPM refuses to unseal the key and recovery is needed
D. The attacker's bootloader can reset the PCR to the old value

*Answer:* C. The bootloader's hash changes the PCR value, so the TPM refuses to unseal the key and recovery is needed. Extend is one-way and order-sensitive, and the first 16 PCRs reset only with the TPM. A different bootloader produces different PCRs, so the sealed key stays locked.

**Quiz:** Why were SGX enclaves hit by so many of the attacks in this course, while Apple's Secure Enclave largely avoids that class?
A. SGX does not encrypt memory
B. SGX enclaves run on the same cores as untrusted code and share caches, buffers and predictors; the Secure Enclave is a separate processor
C. Apple's enclave has no cache
D. SGX only runs in the cloud

*Answer:* B. SGX enclaves run on the same cores as untrusted code and share caches, buffers and predictors; the Secure Enclave is a separate processor. Transient execution and cache attacks need shared microarchitectural state. A separate processor with its own memory protection has far less of it, though physical attacks remain.

## Lesson 15: Hardware supply chain, coordinated disclosure, and practice

Plain idea: with software you can read, patch and redeploy. With hardware you inherit silicon, ROM and firmware that you cannot inspect and sometimes cannot change, from vendors several steps up the supply chain. Four real cases show the shapes this takes:

- **Unpatchable ROM.** checkm8 (2019) is a use-after-free in the SecureROM boot code of Apple's A5 to A11 chips (iPhone 4S to iPhone X). CERT/CC's (the CERT Coordination Center, which publishes vulnerability notes) [note](https://www.kb.cert.org/vuls/id/941987) explains that because SecureROM is read-only, it cannot be patched by a firmware update; exploitation needs physical access and DFU (Device Firmware Update) mode, and does not persist across reboots.
- **Unupdatable memory.** Phoenix's authors note that DRAM in the field cannot be updated (lesson 12).

- **Certified but flawed.** ROCA (2017; from its paper's title, The Return of Coppersmith's Attack, a factoring method it extends): an RSA key-generation library from Infineon, in devices certified to FIPS 140-2 (the US standard for cryptographic modules) and Common Criteria EAL 5+ (a high Evaluation Assurance Level), produced primes with a [structure that allowed factoring](https://acmccs.github.io/papers/p1631-nemecA.pdf) 1024- and 2048-bit keys. It shipped in TPMs, ID cards, passports and tokens since at least 2012; the authors estimated tens of millions of affected devices. Keys had to be regenerated, not patched.
- **Undocumented hardware.** In Operation Triangulation (2023), an iPhone attack chain wrote to [hardware registers unused by Apple's firmware](https://securelist.com/operation-triangulation-the-last-hardware-mystery/111669/) to bypass the Page Protection Layer (CVE-2023-38606). Researchers at Kaspersky, the security company that found the attack, guessed it was a debug or test feature.

Add firmware that runs with more privilege than the OS, like Intel AMT in lesson 3 or the UEFI firmware that starts every PC, and the defender's job becomes:

- **Inventory**: which CPU models, microcode, firmware, TPM and DRAM you run, by machine.
- **Update channels**: prefer platforms whose firmware and microcode you can actually update, and track vendor advisories.
- **Attestation**: measured boot and TPM quotes (lesson 14) to notice firmware you did not expect.
- **Key hygiene**: when a chip's key generation or isolation fails, rotate keys it produced or protected; the ROCA researchers published a tool to test public keys for the flaw.

**Coordinated disclosure for hardware.** A software bug usually has one vendor; a CPU bug needs the chip vendor, microcode, every OS, every hypervisor, browsers and cloud providers ready on one day. The Spectre and Meltdown timeline:

1. 1 June 2017: Jann Horn reports variants 1 and 2 to Intel, AMD and Arm; variant 3 (Meltdown) follows. Other teams report independently, and the papers' authors join a shared embargo.
2. Late 2017: Linux developers merge KPTI in public. The Register noted on 2 January 2018 that comments in the patches had been redacted while an embargo was due to lift.
3. 3 January 2018: Google publishes ahead of the [originally coordinated date of 9 January](https://security.googleblog.com/2018/01/todays-cpu-vulnerability-what-you-need.html) "because of existing public reports and growing speculation in the press and security research community".
4. Afterwards: Spectre v2 mitigations were still being written in public; LWN called the situation "chaotic".

**Animation: Spectre and Meltdown: from report to disclosure**
1. 1 June 2017: Project Zero reports variants 1 and 2 to Intel, AMD and Arm. Meltdown follows later; other academic teams report the same issues independently.
2. Vendors bring OS developers and cloud providers under embargo. Fixes need microcode, kernels, hypervisors and compilers to change together.
3. Kernel page-table isolation lands in public Linux trees with redacted comments. Observers notice an unusual rush.
4. 3 January 2018: with details leaking, Google and the researchers publish six days early. Patches for Meltdown are ready; Spectre fixes keep arriving for months.

Since then the Linux kernel has a written process for [embargoed hardware issues](https://docs.kernel.org/process/embargoed-hardware-issues.html): a separate hardware security team reachable on an encrypted mailing list, a Memorandum of Understanding instead of NDAs, mitigations published to everyone at the same moment when the embargo ends, and a request that embargoes be "constrained to the minimum time" needed, not stretched "to meet conference talk dates or other non-technical reasons". Embargo lengths still vary a lot:

```
from datetime import date

cases = [  # (name, reported to the vendor, made public)
    ("Spectre/Meltdown", date(2017, 6, 1),  date(2018, 1, 3)),
    ("Downfall",         date(2022, 8, 24), date(2023, 8, 8)),
    ("Zenbleed",         date(2023, 5, 15), date(2023, 7, 24)),
    ("Phoenix (DDR5)",   date(2025, 6, 6),  date(2025, 9, 15)),
]
for name, reported, public in cases:
    print(f"{name:17} {reported} to {public}  {(public - reported).days:3} days")
```
*Runnable. Dates from Project Zero (Spectre), the Downfall FAQ and AWS bulletin, Google's Zenbleed advisory, and the Phoenix FAQ.*

```
Spectre/Meltdown  2017-06-01 to 2018-01-03  216 days
Downfall          2022-08-24 to 2023-08-08  349 days
Zenbleed          2023-05-15 to 2023-07-24   70 days
Phoenix (DDR5)    2025-06-06 to 2025-09-15  101 days
```
*Real output. Hertzbleed is another data point: reported in Q3 2021, Intel asked for an embargo to 10 May 2022, then a long extension, and it went public on 14 June 2022 with no microcode fix.*

**Practice, legally.** Everything in this course must be tried only on machines you own or are explicitly authorised to test; laws such as the US CFAA and the UK Computer Misuse Act (security-basics) apply to hardware attacks too.

- [pwn.college Microarchitecture Exploitation](https://pwn.college/system-security/speculative-execution/) (Arizona State University's free platform): lectures and challenges on Flush+Reload, Meltdown and Spectre in provided environments.
- [ChipWhisperer](https://github.com/newaetech/chipwhisperer) by NewAE: an open-source toolchain and tutorials for power analysis and glitching on your own target boards.
- [Mastik](https://github.com/0xADE1A1DE/Mastik), Yuval Yarom's open-source toolkit for micro-architectural attacks: Flush+Reload and Prime+Probe (lesson 5) to run on your own machine.
- [SafeSide](https://github.com/google/safeside) by Google: small programs that demonstrate transient-execution leaks such as Spectre variant 1 (lesson 7).
- On your own machine: rerun this course's comparison timing and simulator code, read your `/sys/devices/system/cpu/vulnerabilities` files, and check crypto code you maintain against the three constant-time rules.

> **key:** Hardware security in one sentence: the hardware runs your program correctly, but not invisibly. Keep secrets out of shared state (constant-time code, isolation, separate secure processors), keep firmware and microcode current, measure what booted, and expect new variants.

**Quiz:** Why can checkm8 never be fixed on affected devices, unlike a bug in iOS?
A. Apple chose not to patch it
B. It needs a network connection that cannot be blocked
C. The exploit is persistent across reboots
D. It lives in SecureROM, read-only boot code inside the chip, which firmware updates cannot change

*Answer:* D. It lives in SecureROM, read-only boot code inside the chip, which firmware updates cannot change. CERT/CC: SecureROM is read-only, so it cannot be patched. The mitigating factors are physical access, DFU mode, and that the exploit does not persist across reboots.

**Quiz:** The Linux kernel's hardware embargo process asks for embargoes to be as short as possible. Which reason does its documentation give?
A. Long embargoes force developers to keep private patches up to date with ongoing kernel development, creating extra work and conflicts
B. Shorter embargoes make CVEs cheaper
C. Hardware vendors prefer short embargoes
D. Researchers cannot publish papers during an embargo

*Answer:* A. Long embargoes force developers to keep private patches up to date with ongoing kernel development, creating extra work and conflicts. The document says extending embargoes for non-technical reasons such as conference dates creates more work and burden, because patches must keep tracking upstream changes.

**Quiz:** Your company's code-signing tokens are found to contain an Infineon chip affected by ROCA. What is the necessary response?
A. Apply a firmware update; existing keys are then safe
B. Generate new keys on unaffected hardware and revoke the old public keys, because the existing keys can be factored from the public key alone
C. Nothing, because the tokens are FIPS 140-2 certified
D. Increase the RSA key length in the existing certificates

*Answer:* B. Generate new keys on unaffected hardware and revoke the old public keys, because the existing keys can be factored from the public key alone. ROCA's flaw is in how the primes were generated. Anyone with the public key can attempt the factorisation, so the keys themselves are weak: regenerate and revoke. Certification did not catch it. For long-lived signing keys, also plan the move to post-quantum signatures: NIST IR 8547 deprecates RSA after 2030.

## Sources

- [Kocher, Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS (CRYPTO 1996)](https://www.paulkocher.com/doc/TimingAttacks.pdf)
- [Brumley and Boneh, Remote Timing Attacks are Practical (USENIX Security 2003)](https://crypto.stanford.edu/~dabo/papers/ssl-timing.pdf)
- [BearSSL, Constant-Time Crypto (Thomas Pornin)](https://www.bearssl.org/constanttime.html)
- [Yarom and Falkner, Flush+Reload (USENIX Security 2014)](https://www.usenix.org/conference/usenixsecurity14/technical-sessions/presentation/yarom)
- [Osvik, Shamir and Tromer, Cache Attacks and Countermeasures: the Case of AES](https://www.cs.tau.ac.il/~tromer/papers/cache.pdf)
- [Kocher et al., Spectre Attacks: Exploiting Speculative Execution](https://spectreattack.com/spectre.pdf)
- [Lipp et al., Meltdown: Reading Kernel Memory from User Space](https://meltdownattack.com/meltdown.pdf)
- [Jann Horn, Project Zero: Reading privileged memory with a side-channel (2018)](https://googleprojectzero.blogspot.com/2018/01/reading-privileged-memory-with-side.html)
- [Linux kernel documentation: Spectre side channels](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)
- [Google, Retpoline: a software construct for preventing branch-target-injection](https://support.google.com/faqs/answer/7625886)
- [Linux kernel documentation: Page Table Isolation (PTI)](https://docs.kernel.org/arch/x86/pti.html)
- [V8 team, A year with Spectre: a V8 perspective (2019)](https://v8.dev/blog/spectre)
- [Kim et al., Flipping Bits in Memory Without Accessing Them (ISCA 2014)](https://users.ece.cmu.edu/~yoonguk/papers/kim-isca14.pdf)
- [Seaborn and Dullien, Project Zero: Exploiting the DRAM rowhammer bug (2015)](https://googleprojectzero.blogspot.com/2015/03/exploiting-dram-rowhammer-bug-to-gain.html)
- [VUSec, TRRespass (2020)](https://www.vusec.net/projects/trrespass/)
- [ETH Zurich COMSEC, Phoenix: Rowhammer attacks on DDR5 (2025)](https://comsec.ethz.ch/research/dram/phoenix/)
- [Kocher, Jaffe and Jun, Differential Power Analysis (CRYPTO 1999)](https://www.paulkocher.com/doc/DifferentialPowerAnalysis.pdf)
- [Hertzbleed attack site and FAQ](https://www.hertzbleed.com/)
- [Foreshadow attack site and FAQ](https://foreshadowattack.eu/)
- [Daniel Moghimi, Downfall attack site and FAQ](https://downfall.page/)
- [Tavis Ormandy, Zenbleed](https://lock.cmpxchg8b.com/zenbleed.html)
- [Microsoft Learn: PCR banks on TPM 2.0 devices](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/switch-pcr-banks-on-tpm-2-0-devices)
- [Apple Platform Security: Secure Enclave](https://support.apple.com/guide/security/secure-enclave-sec59b0b31ff/web)
- [Linux kernel documentation: Embargoed hardware issues](https://docs.kernel.org/process/embargoed-hardware-issues.html)
