# Debian OpenSSL predictable random number generator

A 2006 Debian patch meant to silence a Valgrind warning stopped OpenSSL from mixing real entropy into its random pool, so for almost two years Debian and Ubuntu machines could only generate a few tens of thousands of distinct SSH and TLS keys.

## Affected

OpenSSL on Debian and Debian-based systems from 0.9.8c-1 up to 0.9.8g-9 (NVD), including Ubuntu 7.04, 7.10 and 8.04, and every SSH, OpenVPN and X.509 key generated with them, wherever it was later used.

## Story

In April 2006 a Debian user reported that Valgrind, a tool that finds memory errors, flagged OpenSSL's random number generator for using uninitialised memory. Debian maintainer Kurt Roeckx traced the warnings to two `MD_Update` calls in `crypto/rand/md_rand.c` and asked the openssl-dev mailing list on 1 May 2006 whether they could be commented out, saying they did not know what effect it would have on the generator. Replies, including one from an openssl.org address, did not object. The change went into Debian's OpenSSL package in September 2006.

One of the two lines really was harmless. The other was the line that fed caller-supplied data, including the bytes read from `/dev/random`, into the entropy pool. Without it, the only varying input left was the process ID. Luciano Bello found the problem in May 2008. Debian and Ubuntu published advisories, and CVE-2008-0166 was published on 13 May 2008.

Russ Cox called it "a failure of process, not of intelligence": clever code that deliberately used uninitialised buffers, a distribution patch that never went upstream for review, and a mailing-list answer given without looking at the call sites. LWN also reported OpenSSL's Ben Laurie pointing out that the fix reached a public repository days before the advisory, giving attentive attackers a head start.

## How it worked

A cryptographic pseudo-random number generator (PRNG) is deterministic: it turns unpredictable input, the entropy pool, into a stream of random-looking bytes. OpenSSL's pool is a running hash. `RAND_add(buf, n, entropy)` mixes a caller's buffer into it, and `RAND_bytes` draws output and also mixes in the current process ID (pid), so that forked processes do not produce the same numbers.

The Debian change commented out the `MD_Update(&m,buf,j)` line in `ssleay_rand_add`. As the IMC 2009 paper puts it, `RAND_add` then mixed in the length of the data but not the data itself. The entropy estimate still went up, so OpenSSL believed it was well seeded and never complained. The pool now started from a known state and evolved only with the call sequence and the pid.

The researchers enumerated 32,768 possible pids, so a program such as `ssh-keygen` could produce only one key per pid for a given key type, size and machine architecture. Russ Cox puts it as 32,767 possible SSH keys of a given type and size, one for each pid. The UC San Diego researchers pregenerated every candidate key for each common size, so recognising a weak public key and looking up its private key became a table lookup.

The damage reached further than key generation. DSA signatures need a fresh secret random number for every signature, so CERT/CC warns that all DSA keys ever used on affected Debian systems for signing or authentication should be considered compromised, even ones generated elsewhere. Ephemeral Diffie-Hellman keys made with the broken PRNG were predictable too.

## Timeline

- 2006-04: A Debian user reports that Valgrind flags OpenSSL's random number code for using uninitialised memory (LWN).
- 2006-05-01: The Debian maintainer asks openssl-dev whether two MD_Update lines can be commented out; replies do not object.
- 2006-09-17: Debian's OpenSSL with the change is in use from September 2006; CERT/CC says keys generated on affected systems on or after 2006-09-17 may be vulnerable.
- 2008-05: Luciano Bello discovers that the entropy gathering has been crippled (IMC 2009 paper).
- 2008-05-13: CVE-2008-0166 is published; Debian (DSA-1571) and Ubuntu (USN-612-1) advise users to upgrade and regenerate keys.
- 2008-05-21: Russ Cox publishes "Lessons from the Debian/OpenSSL Fiasco", tracing the cascade of small decisions behind the bug.
- 2009-11: Yilek, Rescorla, Shacham, Enright and Savage present their six-month study of how slowly weak certificates were replaced (IMC 2009).

## Impact

Any key generated with the broken generator could be recomputed by anyone: OpenSSH host and user keys, OpenVPN keys and X.509 certificate keys, as Ubuntu's notice lists. With a server's private key an attacker can impersonate it, and for static RSA key exchange decrypt recorded traffic. Ubuntu warned that weak keys stay untrustworthy "regardless of the system on which they are used, even after the update has been applied", so the problem followed keys copied to other operating systems.

The IMC 2009 study scanned more than 50,000 TLS web servers daily and found 751 with weak certificates. 30% of hosts vulnerable on day 4 were still vulnerable almost six months later, a far slower recovery than for ordinary bugs because fixing meant new keys and new certificates, not just a package update. The study also found certificate authorities still issuing certificates for weak keys long after disclosure.

## Fix

Upgrade OpenSSL (Debian etch 0.9.8c-4etch3, unstable (sid) 0.9.8g-9; Ubuntu 8.04 0.9.8g-4ubuntu3.1, 7.10 0.9.8e-5ubuntu3.2, 7.04 0.9.8c-4ubuntu0.3). The upgrade only makes new keys safe.

Then regenerate every key made on an affected system since September 2006: SSH host keys, users' SSH keys, OpenVPN keys, and TLS keys, with new certificates and revocation of the old ones. Replace any DSA key that was ever used on an affected machine, because its signatures may have leaked it. The updates added blacklists of the known weak keys, such as the `openssl-blacklist` package, and updated OpenSSH and OpenVPN refuse weak keys where they can detect them.

## Detection

Because the set of possible keys is small and known, weak keys can be recognised exactly: compare a public key's fingerprint against the precomputed list. The OpenSSH update added `ssh-vulnkey`, which checks user keys, `authorized_keys` and host keys against a blacklist and says when it has no information about a key, and updated servers reject known weak user keys where possible. The OpenVPN update added `openvpn-vulnkey`, and the `openssl-blacklist` package provides `openssl-vulnkey` for 1024 and 2048-bit RSA keys. Debian also published a `dowkd.pl` detection script.

The researchers' remote survey worked the same way from the outside: they generated all candidate keys for common sizes and three architectures and matched them against certificates served on port 443. That also revealed, for each weak certificate, the architecture and pid that produced it.

## Lessons

- Do not patch security code you do not understand to quiet a tool; fix the warning at the call site or suppress it in the tool.
- Send distribution patches to crypto libraries upstream for real review, as a diff with context, not as a question on a mailing list.
- A random number generator should fail loudly when it has no entropy. Silent success with a predictable seed is the worst outcome.
- Prefer the operating system's random source over clever user-space pools, and test generators for duplicate output across processes.
- Patching a key-generation bug does not fix the keys. Plan for regeneration, revocation and blacklisting from day one.

## Sources

- [NVD: CVE-2008-0166](https://nvd.nist.gov/vuln/detail/CVE-2008-0166)
- [Ubuntu Security Notice USN-612-1: OpenSSL vulnerability](https://ubuntu.com/security/notices/USN-612-1)
- [CERT/CC VU#925211: Debian and Ubuntu OpenSSL generates predictable random numbers](https://www.kb.cert.org/vuls/id/925211)
- [Ubuntu Security Notice USN-612-2: OpenSSH vulnerability (ssh-vulnkey, key regeneration)](https://ubuntu.com/security/notices/USN-612-2)
- [Debian security tracker: CVE-2008-0166 (fixed versions)](https://security-tracker.debian.org/tracker/CVE-2008-0166)
- [OpenSSL 0.9.8c crypto/rand/md_rand.c (upstream source)](https://github.com/openssl/openssl/blob/OpenSSL_0_9_8c/crypto/rand/md_rand.c)
- [Russ Cox: Lessons from the Debian/OpenSSL Fiasco](https://research.swtch.com/openssl)
- [LWN: Debian, OpenSSL, and a lack of cooperation](https://lwn.net/Articles/282038/)
- [Yilek et al., When Private Keys are Public: Results from the 2008 Debian OpenSSL Vulnerability (IMC 2009)](https://cseweb.ucsd.edu/~hovav/dist/debiankey.pdf)
