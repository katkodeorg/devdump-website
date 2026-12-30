# Flame and the forged Microsoft certificate (MD5 collision)

Espionage malware called Flame carried a code-signing certificate that chained to Microsoft's root. Its authors got it by abusing a licensing CA that still signed with MD5, using a previously unknown chosen-prefix collision attack.

## Affected

All supported Windows releases in 2012 trusted the Terminal Server Licensing intermediate CAs; Microsoft Security Advisory 2718704 revoked them. Flame itself infected selected targets, mostly in the Middle East.

## Story

In May 2012 the Iranian national CERT (MAHER), Kaspersky Lab and CrySyS Lab in Budapest each reported a large, modular espionage toolkit. Kaspersky called it Flame, CrySyS called it sKyWIper, and MAHER called it Flamer. Kaspersky described a package of almost 20 MB with about 20 plug-in modules that could sniff network traffic, take screenshots, record audio and log keystrokes, and said it had seen Flame in use in August 2010.

The detail that alarmed the cryptography and PKI world came next. Some Flame modules carried a valid digital signature that chained up to a Microsoft root authority, and Flame used this to spread inside a local network by posing as a Windows Update security patch. On 3 June 2012 Microsoft published Security Advisory 2718704 and revoked the certificate authorities involved.

Microsoft's analysis showed the signing certificate came from the Terminal Server Licensing infrastructure, which still used MD5 signatures. Marc Stevens, whose earlier academic work had produced a rogue CA certificate with an MD5 collision in 2008, ran a collision detector on the forged certificate and found it had been built with a new variant of the chosen-prefix collision attack, not the published one. Stevens and Benne de Weger concluded that the design of Flame was partly based on world-class cryptanalysis.

Kaspersky wrote that no information in the code or otherwise tied Flame to a specific nation state; this case makes no attribution.

## How it worked

A **hash collision** is two different inputs with the same hash. A CA does not sign a whole certificate; it signs the hash of the certificate's to-be-signed part. If an attacker can make two certificates whose to-be-signed parts have the same MD5 hash, a CA's signature on the harmless one is also valid on the other. A **chosen-prefix collision** is the strong form: the attacker picks two different starting contents (two different identities, for example) and computes extra blocks that make the hashes meet.

Microsoft's MSRC explained the circumstances that came together:

- The Terminal Services licensing enrollment issued certificates that chained to the Microsoft Root Authority, without needing internal access to Microsoft PKI.
- Those certificates were signed with `md5RSA`.
- The issuing CA used known validity periods and serial numbers that could be predicted with high probability, so the attacker could predict the full content the CA would sign, which a collision attack needs.

A plain licensing certificate could already sign code accepted by Windows versions before Vista, but not by Windows Vista and later, because it carried a critical Microsoft extension ("Hydra") that newer CryptoAPI versions do not recognise, and an unknown critical extension fails validation. The forged certificate, named `MS`, has no extensions at all. MSRC found the missing extensions hidden inside the obsolete Issuer Unique Identifier field: the bytes that the CA had actually signed. The collision blocks let the forged certificate keep the CA's MD5-based signature while dropping the critical extension, so its code signatures validated on all Windows versions.

Stevens's detector found four sequential near-collision blocks in the forged certificate, the fingerprint of a chosen-prefix attack.

## Timeline

- 2007-12-05: A file named WAVESUP3.DRV, later identified as Flame's main component, is first seen in Europe (CrySyS Lab report).
- 2008-12-30: Sotirov, Stevens and colleagues present 'MD5 considered harmful today', a rogue CA certificate built with an MD5 chosen-prefix collision.
- 2010-02-19: Start of the validity period of the forged 'MS' certificate.
- 2012-05: Flame is reported by the Iranian CERT (MAHER), Kaspersky Lab and CrySyS Lab.
- 2012-05-28: Kaspersky publishes 'The Flame: Questions and Answers'.
- 2012-05-31: CrySyS Lab publishes version 1.05 of its sKyWIper technical report.
- 2012-06-03: Microsoft publishes Security Advisory 2718704 and an update that revokes trust in the Terminal Server Licensing intermediate CAs.
- 2012-06-06: MSRC explains the collision attack and the hardening of the licensing PKI.
- 2012-06-07: Marc Stevens and Benne de Weger state that Flame used a new, unknown variant of the MD5 chosen-prefix collision attack.
- 2013-08: Stevens publishes 'Counter-cryptanalysis' at CRYPTO 2013, describing the detection method and Flame's differential paths.

## Impact

Kaspersky described Flame as a general cyber-espionage toolkit used against targets in the Middle East, with victims ranging from individuals to state-related organisations and educational institutions. It estimated probably thousands of victims, far more than the fewer than 50 it counted for Duqu, though Flame only replicated when its operators commanded it.

The larger impact was on trust in code signing. Flame held a certificate that made its code look as if Microsoft had signed it, and it used that to impersonate Windows Update inside networks it had already reached. Microsoft judged the risk high enough to issue an out-of-band update for all supported Windows releases, because any licensing certificate could already sign code accepted by systems before Windows Vista without needing a collision at all, which made copycat attacks easy.

For cryptographers it was the first known malicious use of a chosen-prefix collision in the wild, and it used new cryptanalysis rather than published tools.

## Fix

Microsoft's update for Advisory 2718704 added three intermediate CA certificates to the Untrusted Certificates store: two Microsoft Enforced Licensing Intermediate PCA certificates and the Microsoft Enforced Licensing Registration Authority CA (SHA1). Automatic updates installed it.

MSRC also rebuilt the licensing PKI. It invalidated the entire Terminal Server licensing CA hierarchy, present and past, rather than just the certificates Flame used. The new chain has a separate standalone root not trusted by Windows clients, signs with SHA-1, no longer issues code-signing certificates, and constrains its certificates with an Enhanced Key Usage that is not valid for code signing.

The general fixes: stop signing with MD5 anywhere, randomise certificate serial numbers so the signed content cannot be predicted, and keep special-purpose CAs out of the chain that the OS trusts for code signing.

## Detection

Microsoft noticed the forged certificate because it looked wrong: it had no X.509 extensions, while every certificate issued by the licensing infrastructure carried a CRL distribution point, an Authority Information Access extension and the critical Hydra extension. Dumping it showed an unusual Issuer Unique Identifier field that, on inspection, contained correctly encoded extensions.

Stevens's **counter-cryptanalysis** detects collision attacks from a single file: a collision attack has to plant near-collision blocks with tell-tale internal differences, and a checker can look for them while hashing. Run on the 'MS' certificate, the detector found four near-collision blocks in 0.03 seconds. The same idea later became the SHA-1 collision detection library adopted by Git.

On endpoints, defenders checked that the Advisory 2718704 certificates were present in the Untrusted Certificates store.

## Lessons

- A signature over a hash is only as strong as the hash's collision resistance. Retire MD5 and SHA-1 from every signing path, including forgotten internal CAs.
- Unpredictable serial numbers matter: a collision attack needs to know exactly what the CA will sign.
- Scope every CA: a licensing CA had no reason to chain to a root that Windows trusts for code signing.
- Old signatures stay valid long after a primitive is broken. Plan for verifiers to reject weak algorithms, not only for signers to stop using them.
- Odd structure in a trusted object (missing extensions, obsolete fields full of data) is worth investigating.

## Sources

- [Microsoft Security Advisory 2718704: Unauthorized Digital Certificates Could Allow Spoofing](https://learn.microsoft.com/en-us/security-updates/securityadvisories/2012/2718704)
- [MSRC: Flame malware collision attack explained](https://www.microsoft.com/en-us/msrc/blog/2012/06/flame-malware-collision-attack-explained)
- [Marc Stevens: Counter-cryptanalysis (CRYPTO 2013)](https://marc-stevens.nl/research/papers/C13-S.pdf)
- [Kaspersky: The Flame: Questions and Answers](https://securelist.com/the-flame-questions-and-answers/34344/)
- [CrySyS Lab: sKyWIper (a.k.a. Flame a.k.a. Flamer) technical report](https://www.crysys.hu/publications/files/skywiper.pdf)
- [Ars Technica: Crypto breakthrough shows Flame was designed by world-class scientists](https://arstechnica.com/information-technology/2012/06/flame-crypto-breakthrough/)
