# SHAttered: the first SHA-1 collision

CWI Amsterdam and Google published two different PDF files with the same SHA-1 hash, the first known collision for full SHA-1. It turned a long-standing theoretical weakness into proof that SHA-1 is unsafe for signatures and integrity.

## Affected

Anything relying on SHA-1 collision resistance: document and certificate signatures, PGP key certifications, Git object ids, and software signed or checked with SHA-1. HMAC-SHA-1 and preimage resistance were not broken.

## Story

SHA-1 is a hash function standardised by NIST in 1995. NIST deprecated it in 2011 after years of cryptanalysis showed fundamental weaknesses, but in 2017 it was still widely used for document and TLS certificate signatures and inside Git. One reason the industry was slow to move, the researchers wrote, was that actually finding a collision had seemed impractical for years because of the cost.

On 23 February 2017 Marc Stevens and Pierre Karpman of CWI Amsterdam, with Elie Bursztein, Ange Albertini, Yarik Markov, Alex Petit Bianco and Clement Baisse of Google, announced SHAttered: two PDF files that display different content but share one SHA-1 hash. It built on a 2013 paper by Stevens that outlined a theoretical approach, and took about two years of collaboration.

The computation was large: Google's post gives nine quintillion SHA-1 computations, 6,500 years of CPU time for the first phase and 110 years of GPU time for the second; the paper abstract states 2^63.1 compression function calls. That is still more than 100,000 times faster than brute force. Following Google's disclosure policy, the team held back the attack code for 90 days and released a free collision detector at once.

Three years later, Gaetan Leurent and Thomas Peyrin computed a **chosen-prefix** collision for SHA-1 ("SHA-1 is a Shambles"), which made forging PGP identity certifications practical.

## How it worked

A cryptographic hash compresses any input into a short digest. Its basic promise is **collision resistance**: it should be computationally infeasible to find two different inputs with the same digest. Signatures, certificates and content-addressed systems like Git depend on it, because they sign or store the digest, not the data.

SHAttered is an **identical-prefix** collision. Both files start with the same carefully crafted PDF prefix; then come two different blocks, computed with cryptanalysis of SHA-1's internal compression function, after which the internal state of SHA-1 is identical for both files. Anything appended in common after that point keeps the hashes equal. The prefix was chosen so that the rest of each PDF can display arbitrary, different images. Formats with room for invisible data, like PDF, make this easy to turn into two documents that look meaningful.

Why it matters: if someone can get you to sign or approve one file, the signature or hash also matches the other. Google's example was two insurance contracts with very different terms, and the researchers warned the same technique could be used to create colliding Git file objects or digital certificates.

A **chosen-prefix** collision is stronger: the attacker starts from two different, chosen prefixes (two different names on two keys, say) and still makes the hashes meet. That is what Flame did with MD5 in 2012 and what Leurent and Peyrin achieved for SHA-1 in 2020, putting SHA-1 where MD5 was: in their words, all attacks practical on MD5 are now practical on SHA-1.

## Timeline

- 1995: NIST publishes SHA-1 as a standard hash function.
- 2011: NIST officially deprecates SHA-1 because of demonstrated weaknesses and theoretical attacks.
- 2013: Marc Stevens publishes a paper outlining a theoretical approach to a SHA-1 collision.
- 2014: The Chrome team announces it will gradually phase out SHA-1 for TLS certificates.
- 2017-01: From the start of 2017, browser-trusted certificate authorities may no longer sign TLS certificates with SHA-1 (Ars Technica).
- 2017-02-23: CWI and Google announce SHAttered, publish two colliding PDFs and a detector, and hold the attack code back for 90 days.
- 2017-02-27: LWN reports the Git community debating how to move away from SHA-1, with over 1100 hard-coded hash sites still to convert.
- 2019-11-25: GnuPG 2.2.18 treats SHA-1 identity signatures created after 2019-01-19 as invalid (CVE-2019-14855), after warning from Leurent and Peyrin.
- 2020-01: Leurent and Peyrin publish 'SHA-1 is a Shambles', the first chosen-prefix collision for SHA-1, with forged PGP key certifications.

## Impact

No attack in the wild was reported; SHAttered was a public research result. Its impact was that SHA-1's collision resistance went from 'theoretically broken' to demonstrated, ending the argument that a real collision was too expensive to worry about.

At the time, Ars Technica noted that Git relied on SHA-1 for integrity, GnuPG still deemed it safe, and many software packages used SHA-1 signatures for installers and updates. HTTPS certificates were mostly spared, because browser-trusted CAs had already stopped issuing SHA-1 TLS certificates that year.

The cost estimates are the point to remember. Ars reported the SHAttered computation would have cost about USD 110,000 on Amazon's cloud at off-peak prices. In 2020 the Shambles team rented GPUs for their chosen-prefix collision for about USD 75,000, estimated it at about USD 45,000 at that time, and said a classical collision cost about USD 11,000.

## Fix

The fix is to stop relying on SHA-1 wherever collisions matter and use SHA-256 or SHA-3, as both the Google and the Shambles researchers advise. That means certificate and code signatures, document signing, PGP key certifications and content addressing.

Where SHA-1 cannot be removed quickly, collision detection is a stopgap. The sha1collisiondetection library detects attacks using any of the top 32 SHA-1 disturbance vectors with negligible false positives, and costs less than twice plain SHA-1. Git 2.13 integrated it and made it the default; Gmail and G Suite added detection for the PDF technique.

After Shambles, GnuPG 2.2.18 rejected recent SHA-1 identity signatures, and OpenSSL planned to stop accepting SHA-1 signed X.509 certificates at security level 1 and above.

## Detection

Collision attacks leave fingerprints. Counter-cryptanalysis, the method Marc Stevens introduced in 2013, checks each message block as it is hashed for the special internal differences that near-collision blocks must have. The same technique found the MD5 collision in Flame's forged certificate. The researchers shipped a public detector on the day of the announcement, Google added detection for the PDF technique in Gmail and G Suite, and Git made a collision-detecting SHA-1 its default in release 2.13.

LWN noted that the Git setting `transfer.fsckObjects` makes Git check objects whenever they move between repositories. For inventory, teams searched their systems for SHA-1 in signatures, certificate chains, package manifests and integrity checks, and for verifiers that still accepted SHA-1.

## Lessons

- Cryptanalysis only gets better and compute only gets cheaper. Migrate off a weakened hash years before a practical break, not after.
- Know which property you rely on: collisions break signatures and content ids, while HMAC-SHA-1 and preimage resistance were not broken.
- Build crypto agility in: Git's `unsigned char sha1[20]` declarations, hard-coding the hash size, made its migration slow going.
- Verifiers matter as much as signers. Accepting old SHA-1 signatures leaves the door open even if you no longer create them.
- Collision detection is a useful bridge, not a substitute for moving to SHA-256 or SHA-3.

## Sources

- [Google Security Blog: Announcing the first SHA1 collision](https://security.googleblog.com/2017/02/announcing-first-sha1-collision.html)
- [Stevens, Bursztein, Karpman, Albertini, Markov: The first collision for full SHA-1](https://eprint.iacr.org/2017/190)
- [Leurent and Peyrin: SHA-1 is a Shambles](https://sha-mbles.github.io/)
- [Ars Technica: At death's door for years, widely used SHA1 function is now dead](https://arstechnica.com/information-technology/2017/02/at-deaths-door-for-years-widely-used-sha1-function-is-now-dead/)
- [LWN: Moving Git past SHA-1](https://lwn.net/Articles/715716/)
- [sha1collisiondetection (Stevens and Shumow)](https://github.com/cr-marcstevens/sha1collisiondetection)
- [Git 2.13.0 release notes: collision-detecting SHA-1 made the default](https://github.com/git/git/blob/master/Documentation/RelNotes/2.13.0.adoc)
- [OpenSSL 1.1.1 manual: SHA1_Init, SHA1_Update, SHA1_Final](https://docs.openssl.org/1.1.1/man3/SHA256_Init/)
