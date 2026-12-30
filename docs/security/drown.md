# DROWN

Any server that still accepted SSLv2 could be used as a decryption oracle against modern TLS connections to every server sharing its RSA key. At disclosure in March 2016, the researchers measured 33% of HTTPS servers as vulnerable.

## Affected

TLS servers using RSA key exchange whose private key was also used by any server allowing SSLv2, including mail servers; OpenSSL before 1.0.1s and 1.0.2g, with cheaper variants on older OpenSSL (NVD, OpenSSL advisory).

## Story

SSLv2, from the mid 1990s, had been known to be insecure for about 20 years, and no up-to-date client used it. So, as the DROWN team put it, merely supporting SSLv2 "was not considered a security problem". Misconfiguration and old defaults meant many servers still allowed it: the researchers' 2016 scans found 6 million of 36 million HTTPS servers, 17%, accepting SSLv2.

Nimrod Aviram and Sebastian Schinzel reported the attack to OpenSSL on 29 December 2015, and a team of 15 researchers from universities, the Hashcat project, Two Sigma, Google and OpenSSL published it on 1 March 2016 as DROWN, Decrypting RSA with Obsolete and Weakened eNcryption. The paper appeared at USENIX Security in August 2016.

The key insight was cross-protocol: the victim never speaks SSLv2. It is enough that some server, perhaps an old mail server, accepts SSLv2 connections and uses the same RSA key as the website. Because companies often reuse one certificate and key across web and mail servers, far more HTTPS sites were exposed than supported SSLv2 themselves. The team also tied the root cause to 1990s US export rules: the attack depends on export-grade 40-bit ciphers that SSLv2 still offered.

## How it worked

In TLS with RSA key exchange, the client picks a secret and sends it encrypted with the server's RSA public key, using PKCS#1 v1.5 padding. In 1998 Daniel Bleichenbacher showed that if a server reveals whether a modified ciphertext decrypts to correctly padded plaintext, an attacker can use those answers to decrypt a captured ciphertext. TLS servers have countermeasures against this **padding oracle**.

DROWN finds such an oracle in SSLv2 instead. As NVD describes it, the SSLv2 protocol "requires a server to send a ServerVerify message before establishing that a client possesses certain plaintext RSA data". With export-grade ciphers, only 40 bits of the key material are secret, so the server's response can be checked against all possibilities with a moderate computation. The attacker sends SSLv2 handshakes containing transformed versions of an RSA ciphertext recorded from a victim's TLS connection, which is possible because unpadded RSA is malleable, and learns from each reply whether the plaintext had the right form.

The paper's general attack on a 2048-bit key needs about 1,000 recorded TLS handshakes, 40,000 SSLv2 connections and 2 to the 50 offline operations; the team ran it in under 8 hours for about USD 440 on Amazon EC2. An OpenSSL bug (CVE-2016-0703) made a special variant fast enough, under a minute on one PC, for a live man-in-the-middle that also defeats forward-secret ciphers by forcing RSA key exchange. CVE-2015-3197 let clients use SSLv2 even when its ciphers were disabled, as long as the protocol was on. The attacker recovers session keys one connection at a time, not the server's private key.

## Timeline

- 1996: Wagner and Schneier write that SSLv2 attacks "will be irrelevant in the long term when servers stop accepting SSL 2.0 connections" (quoted in the DROWN paper).
- 1998: Bleichenbacher publishes the padding-oracle attack on PKCS#1 v1.5 RSA encryption, the "million-message attack".
- 2015-03-19: OpenSSL 1.0.2a, 1.0.1m, 1.0.0r and 0.9.8zf ship, fixing the bug later tracked as CVE-2016-0703 that makes DROWN much cheaper.
- 2015-12-29: Nimrod Aviram and Sebastian Schinzel report the cross-protocol attack to OpenSSL.
- 2016-01: OpenSSL quietly patches CVE-2015-3197 (1.0.2f, 1.0.1r), which let clients request SSLv2 ciphers the server had disabled (Matthew Green).
- 2016-03-01: DROWN is disclosed; OpenSSL 1.0.2g and 1.0.1s disable SSLv2 by default and remove its 40-bit export and 56-bit DES ciphers.
- 2016-08: DROWN: Breaking TLS using SSLv2 is presented at the 25th USENIX Security Symposium.
- 2019: The DROWN site reports SSL Labs' estimate that 1.2% of HTTPS servers are still vulnerable.

## Impact

The team's Internet-wide scans at disclosure found 33% of all HTTPS servers vulnerable, 22% of those with browser-trusted certificates and 25% of HTTPS on the top one million domains, mostly because of key and certificate reuse rather than SSLv2 on the site itself. 26% of HTTPS servers were open to the fast OpenSSL-specific variant. The paper also found QUIC open to a related server-impersonation attack.

What an attacker gains is any communication in a decrypted session: logins, card numbers, messages and documents, and with the fast variant the ability to impersonate the server live. The researchers said they had "no reason to believe that DROWN has been exploited in the wild prior to this disclosure" and did not release attack code. In the paper they also notified IBM, Cisco, Amazon, CERT-Bund and the Israeli CERT, and NSS and Google changed their products.

## Fix

Make sure no server that holds your RSA private key allows SSLv2, for any protocol: web, SMTP, IMAP, POP and anything else that speaks SSL or TLS.

- **OpenSSL**: upgrade to 1.0.2g or 1.0.1s, which build without SSLv2 and remove the exportable SSLv2 ciphers. Disabling SSLv2 ciphers alone is enough only if the CVE-2015-3197 fix (1.0.2f, 1.0.1r) is also in place.
- **Microsoft IIS**: SSLv2 was on by default only on IIS 7.0 and 7.5; it can be turned off per KB245030.
- **NSS** 3.13 and later disable SSLv2 by default.

No new certificate is needed, because the private key does not leak. If you cannot be sure SSLv2 is off everywhere the key is used, the team advised generating a fresh key and certificate. A legacy device that cannot drop SSLv2 should get its own key and be firewalled from outside traffic.

## Detection

Exposure has two parts, and checking only the first misses most cases. First, does this host accept SSLv2 on any port? Second, is this certificate's key used on any other host that does? The team noted that SSL Labs then checked only the first, and that its own single-port scanner could not see the shared-key case, so operators had to inventory every service using each key. Because of CVE-2015-3197, a scanner could also report SSLv2 support where another tool said it was off.

For attacks, the team's answer was "possibly": if IDS or server logs show no large number of SSLv2 connections to any of your servers, you were not attacked. The general attack needs tens of thousands of SSLv2 handshakes, which stand out where SSLv2 is otherwise unused.

## Lessons

- Supporting an obsolete protocol is not harmless even if no client uses it: an attacker will.
- Do not reuse one private key across services with different security levels; a weak endpoint breaks the strong one.
- Keep an inventory of where each key and certificate is deployed, so you can audit and rotate them.
- Deliberately weakened cryptography, such as export ciphers, stays in code and comes back as attacks decades later.
- Forward secrecy did not stop the fast variant, which forces RSA key exchange; removing the oracle, SSLv2, is what closed the hole.

## Sources

- [The DROWN Attack: site and Q&A](https://drownattack.com/)
- [Aviram et al., DROWN: Breaking TLS using SSLv2 (USENIX Security 2016)](https://drownattack.com/drown-attack-paper.pdf)
- [OpenSSL Security Advisory [1st March 2016]](https://www.openssl.org/news/secadv/20160301.txt)
- [NVD: CVE-2016-0800](https://nvd.nist.gov/vuln/detail/CVE-2016-0800)
- [Matthew Green: Attack of the week: DROWN](https://blog.cryptographyengineering.com/2016/03/01/attack-of-week-drown/)
