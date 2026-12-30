# CurveBall: Windows CryptoAPI ECC certificate spoofing

Windows 10 trusted an elliptic-curve certificate if its public key matched a cached root, without checking that the curve parameters matched too, so anyone could mint certificates that chained to a trusted root for HTTPS or code signing.

## Affected

Windows 10 from its first release (build 1507) and Windows Server 2016 and 2019, via crypt32.dll. Windows 7, 8.1 and Server 2008 lacked explicit ECC curve support and were not affected.

## Story

Crypt32.dll is the Windows module behind CryptoAPI, which handles certificates and signatures for the operating system and for applications built on it: HTTPS in Windows browsers, signed software, signed files and email.

On 14 January 2020, the first Patch Tuesday of the year, Microsoft fixed CVE-2020-0601, a spoofing flaw in how CryptoAPI validates elliptic curve cryptography (ECC) certificates. It was reported by the US National Security Agency. In a media call that morning, NSA's Director of Cybersecurity Anne Neuberger said NSA researchers found it in their own research and that it was the first time Microsoft would credit NSA for a report, KrebsOnSecurity reported. Krebs had also heard from sources that the patch had been shipped early, under non-disclosure agreements, to branches of the US military and to organisations that run key Internet infrastructure; Microsoft replied that it does not release production-ready updates early and that its validation programme is for lab testing only.

CISA issued Emergency Directive 20-02 the same day, ordering federal agencies to patch within 10 business days. Two days later Trail of Bits published an explanation of the bug and a test site, and noted that public exploit code had already appeared. According to Neuberger, Microsoft had seen no active exploitation. Public proof-of-concept write-ups referenced by NVD call the bug CurveBall.

## How it worked

An X.509 certificate binds a name to a public key and is signed by an issuer. Windows accepts a chain if it ends at a root certificate in its trusted store. For an ECC key, the certificate also names the curve. Usually it names a standard curve such as P-384 by an identifier, but the format also allows **explicit parameters**: the curve constants, the prime, the order and the generator point G, the fixed point that every key on the curve is a multiple of.

Microsoft explains that support for explicit ECC parameters was added in the first release of Windows 10, and that this code introduced the validation flaw. Trail of Bits describes the check that was missing: when Windows saw a root certificate it had cached, it skipped parameter validation if the certificate used ECC and the public key matched the cached one.

That is fatal, because an ECC public key only means something together with its generator. Keep the trusted root's public key point but supply a different generator, and the key pair can correspond to a private key someone else chose. This is a known idea, which Trail of Bits calls a domain parameter shifting attack, described by Vaudenay in 2004 and first seen in the wild here. With such a root, an attacker can sign ordinary leaf certificates that Windows treats as chaining to a genuine trusted root, so no discrete logarithm has to be solved.

Microsoft's fix makes CryptoAPI completely validate ECC certificates, so parameters must be authentic, not just the public key. NVD files it under CWE-295, improper certificate validation.

## Timeline

- 2004: Vaudenay describes domain parameter shifting, the attack idea behind the bug (Trail of Bits).
- 2020-01-13: KrebsOnSecurity reports rumours of a serious crypt32.dll fix; Microsoft says advance builds go only to partners for lab testing.
- 2020-01-14: Microsoft fixes CVE-2020-0601, crediting NSA; CISA issues Emergency Directive 20-02 with a 10-business-day patch deadline.
- 2020-01-16: Trail of Bits explains the root cause, launches a test site, and notes that public exploit code has appeared.
- 2020-01-29: Deadline under ED 20-02 for federal agencies to patch all affected endpoints.
- 2021-11-03: CVE-2020-0601 is added to CISA's Known Exploited Vulnerabilities catalog (NVD).

## Impact

Microsoft's advisory lists two impacts. An attacker could sign a malicious executable with a spoofed code-signing certificate "making it appear the file was from a trusted, legitimate source", and the user would have no way of telling. And an attacker could run man-in-the-middle attacks on TLS connections and decrypt confidential information. Trail of Bits added signed files and email to the list: in effect, any trust decision CryptoAPI made with ECC roots.

Neuberger summarised NSA's concern as a flaw that "makes trust vulnerable". The reach was every Windows 10 and Server 2016 and 2019 machine, which is why CISA ordered emergency patching and asked agencies to prioritise internet-facing systems, servers and high-value assets. No exploitation was reported when the fix shipped; CISA later listed the flaw as known exploited.

## Fix

Install the January 14, 2020 security update on Windows 10 and Windows Server 2016 and 2019. The patch makes CryptoAPI fully validate ECC certificates, so a root is trusted only if its parameters, not just its public key, match. CISA's directive told federal agencies to patch within 10 business days, starting with mission-critical systems, high-value assets, internet-accessible systems and servers, and to remove endpoints from the network if they could not be patched in time.

Older Windows versions without explicit-parameter support needed no fix for this CVE.

## Detection

Microsoft built detection into the patch: once updated, Windows writes Event ID 1 from the source `Audit-CVE` to the Application log when it sees an attempt to use a forged certificate against this flaw, with the certificate's details in the event. Collecting that event centrally turns every patched endpoint into a sensor.

On the network and in files, the tell-tale sign is a certificate that uses explicit ECC parameters instead of a named curve while claiming to chain to a well-known root. Trail of Bits notes that explicitly specified curves have long been considered a bad idea, so their presence in a chain is worth flagging. For exposure, inventory Windows 10 and Server 2016 and 2019 hosts missing the January 2020 update; Trail of Bits offered a test page that showed whether a browser on the machine was vulnerable.

## Lessons

- Validate every parameter of a key, not only the key bytes. A public key is meaningless without its algorithm and domain parameters.
- Caching is a security boundary: a shortcut that skips checks for things that look already trusted is where forgeries get in.
- Every optional format feature, such as explicit curves, is attack surface. Support named, standard parameters only unless you must.
- Fail-closed comparisons should compare the whole trusted object, such as the full certificate or its hash, not one field of it.
- Ship detection with the fix. Microsoft's audit event let defenders see attempts on patched machines.

## Sources

- [Microsoft: CVE-2020-0601 Windows CryptoAPI Spoofing Vulnerability](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2020-0601)
- [NVD: CVE-2020-0601](https://nvd.nist.gov/vuln/detail/CVE-2020-0601)
- [CISA Emergency Directive 20-02: Mitigate Windows Vulnerabilities from January 2020 Patch Tuesday](https://www.cisa.gov/news-events/directives/ed-20-02-mitigate-windows-vulnerabilities-january-2020-patch-tuesday)
- [Trail of Bits: Exploiting the Windows CryptoAPI Vulnerability](https://blog.trailofbits.com/2020/01/16/exploiting-the-windows-cryptoapi-vulnerability/)
- [KrebsOnSecurity: Cryptic Rumblings Ahead of First 2020 Patch Tuesday](https://krebsonsecurity.com/2020/01/cryptic-rumblings-ahead-of-first-2020-patch-tuesday/)
