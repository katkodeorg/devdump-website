# ROCA: factorable RSA keys from Infineon chips

Infineon's on-chip RSA library built primes with a hidden structure, so anyone with just the public key could recover the private key for common sizes. Smartcards, TPMs, YubiKey 4 PIV and PGP keys and national ID cards were affected.

## Affected

RSA keys generated on chip by Infineon's RSA library (version 1.02.013 per NVD) since at least 2012: TPM firmware (BitLocker with TPM 1.2, Chrome OS), YubiKey 4 before 4.3.5, and Estonian and Slovak ID cards.

## Story

Secure hardware such as smartcards and Trusted Platform Modules (TPMs) generates RSA keys inside the chip so the private key never leaves it. Infineon Technologies, one of the largest makers of such chips, supplied a software library for this, used in devices certified to NIST FIPS 140-2 and Common Criteria EAL 5+. Vendors received it only as object code.

Researchers at Masaryk University's CRoCS lab, with Enigma Bridge and Ca' Foscari University (Matus Nemec, Marek Sys, Petr Svenda, Dusan Klinec and Vashek Matyas), never saw that code. They noticed odd statistical properties in large numbers of keys exported from Infineon cards, worked out the structure of the primes, and found a way to factor them. They told Infineon in the first week of February 2017 and agreed on eight months before public disclosure.

The embargo lifted on 16 October 2017, with detection tools released the same day, and the full method was presented at ACM CCS in Dallas that November. Microsoft, Google, HP, Lenovo, Fujitsu and Yubico had updates or guidance ready. Estonia had already warned in the preceding weeks that 750,000 digital ID cards issued since 2014 were affected, Ars Technica reported, and closed its public key database while it planned to replace the keys.

## How it worked

An RSA public key contains a modulus N, the product of two secret primes p and q. Security rests on factoring N being infeasible. Good libraries pick each prime from a huge space of random candidates.

Infineon's library built primes from a formula instead; the paper notes that constructed primes are often used to speed up key generation on restricted devices such as smartcards. The CCS paper shows every prime had the form `p = k * M + (65537^a mod M)`, where M is a known primorial (the product of the first n primes) chosen by key size, and only k and a vary. That shrinks the space of possible primes enormously. NVD calls it mishandled RSA key generation and assigns no CWE.

Two consequences follow, both from the public key alone. First, a **fingerprint**: the modulus N of such a key satisfies a property (a discrete logarithm of N to base 65537 modulo M exists) that random keys almost never have, and the check takes microseconds. Second, **factorisation**: knowing that much about p lets an extension of Coppersmith's method, a lattice technique that recovers a factor when enough of its bits are known, find p after guessing the missing structure. The researchers optimised the guessing so it ran on ordinary CPUs.

CRoCS gives worst-case costs, on a single core of a common recent CPU, of under 3 CPU-months for 1024-bit keys and under 100 CPU-years for 2048-bit keys, with half that expected, and the work parallelises. That is about USD 76 and USD 40,000 worst case on AWS. Some lengths are much easier than others; 4096-bit keys were not practically factorable. The bug did not depend on a weak random number generator: every key the library produced was affected.

## Timeline

- 2012: The vulnerable library code is in use at the latest by this year (CCS 2017 paper).
- 2017-02: The researchers disclose to Infineon in the first week of February, with an eight-month embargo.
- 2017-05-12: Infineon informs Yubico, under coordinated disclosure, of the issue in its cryptographic library.
- 2017-06-06: Yubico ships all new YubiKey 4 devices (firmware 4.3.5 and later) with a different key generation function.
- 2017-10-10: Microsoft publishes ADV170012 with Windows updates and TPM guidance, and Google and Infineon warn about affected TPMs, a week before the full disclosure.
- 2017-10-16: Public disclosure as ROCA with detection tools; Yubico publishes YSA-2017-01 with a key replacement programme; CVE-2017-15361 is published.
- 2017-11: The Return of Coppersmith's Attack is presented at ACM CCS 2017 in Dallas.

## Impact

Anyone holding a public key could compute the private key, then impersonate its owner, decrypt messages, or forge signatures, including on software releases. The researchers found vulnerable keys in electronic citizen documents, authentication tokens, trusted boot devices, software package signing, TLS and PGP. They confirmed about 760,000 vulnerable keys and estimated that two to three orders of magnitude more might exist; the paper estimates affected devices at tens of millions.

Of four countries' electronic ID cards the researchers checked, Estonia's and Slovakia's used affected 2048-bit keys, Ars Technica reported. Microsoft listed Windows features that relied on TPM keys, such as BitLocker with TPM 1.2 firmware, and NVD lists Chrome OS user data encryption and YubiKey 4 PIV and OpenPGP keys. Microsoft said it had no information that the flaw had been used to attack customers when its advisory was issued.

## Fix

Two steps, and the second matters most.

1. **Update the chip firmware** through the device maker (Infineon's TPM firmware via PC vendors such as HP, Lenovo and Fujitsu). Microsoft also shipped Windows updates that log events and allow software-generated keys as a workaround, because Windows itself was not vulnerable.
2. **Regenerate every affected key** and re-enroll the services that use it: BitLocker, Windows Hello and similar TPM-backed features, smartcard certificates, PGP keys and signing keys. Microsoft's advisory stresses that installed updates do not fix previously created weak TPM keys.

Yubico offered a key replacement programme for affected YubiKey 4 devices. Keys generated in software, for example with OpenSSL, and elliptic-curve keys were not affected.

## Detection

The same fingerprint that helps attackers lets defenders find every weak key exactly. CRoCS released offline testers in Python, Java and C++ (MIT licence) and pointed to online testers run by others. The Python tool reads X.509 certificates, certificate requests, PEM keys, SSH public keys and PGP keys, so organisations could scan certificate stores, SSH authorized keys and keyservers. The researchers ran it across Certificate Transparency logs, TLS scans and PGP keyservers to find vulnerable keys in the wild.

Because the flaw is in the on-chip library and not in a batch of hardware, CRoCS advised generating a test key on each device to see whether it is affected. Microsoft's advisory added a PowerShell script to check TPMs, including remotely.

## Lessons

- A key generator can be broken without a bad random number generator: any structure in the primes is a weakness.
- FIPS 140-2 and Common Criteria certification did not catch a flaw in closed library code. A certificate is not a substitute for public review of the algorithm.
- Statistical testing of a generator's outputs can reveal hidden structure even when the code is secret.
- Plan for key regeneration in hardware-backed systems: firmware updates fix future keys, never existing ones.
- Keep crypto agility: design systems so key types can be switched and credentials re-issued without replacing the whole deployment.

## Sources

- [CRoCS: ROCA: Vulnerable RSA generation (CVE-2017-15361)](https://crocs.fi.muni.cz/public/papers/rsa_ccs17)
- [Nemec et al., The Return of Coppersmith's Attack: Practical Factorization of Widely Used RSA Moduli (ACM CCS 2017)](https://acmccs.github.io/papers/p1631-nemecA.pdf)
- [crocs-muni/roca: ROCA detection tool](https://github.com/crocs-muni/roca)
- [NVD: CVE-2017-15361](https://nvd.nist.gov/vuln/detail/CVE-2017-15361)
- [Microsoft ADV170012: Vulnerability in TPM could allow security feature bypass](https://msrc.microsoft.com/update-guide/vulnerability/ADV170012)
- [Yubico security advisory YSA-2017-01: Infineon weak RSA key generation](https://www.yubico.com/support/security-advisories/ysa-2017-01/)
- [Ars Technica: Millions of high-security crypto keys crippled by newly discovered flaw](https://arstechnica.com/information-technology/2017/10/crypto-failure-cripples-millions-of-high-security-keys-750k-estonian-ids/)
