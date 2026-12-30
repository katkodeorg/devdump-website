# Psychic Signatures in Java

Java 15 to 18 accepted an ECDSA signature made of two zeros as valid for any message and any public key, so signed JWTs, SAML assertions, WebAuthn responses and some TLS handshakes could be forged with a blank signature.

## Affected

The pure-Java ECDSA verifier in Java 15, 16, 17 and 18 before the April 2022 Critical Patch Update (Oracle lists Java SE 17.0.2 and 18, GraalVM Enterprise 21.3.1 and 22.0.0.2); Java 11 and earlier were not affected.

## Story

ECDSA, the elliptic curve digital signature algorithm, signs a huge share of modern security tokens: JSON Web Tokens (JWTs) and OpenID Connect ID tokens, SAML assertions, TLS certificates, and almost all WebAuthn and FIDO authenticators. In Java 15 the elliptic curve code was rewritten from native C++ into Java. The old C++ code was not vulnerable; the rewrite was.

Neil Madden of ForgeRock found the bug and reported it to OpenJDK on 11 November 2021. Oracle confirmed it a week later and scheduled the fix for its April 2022 Critical Patch Update, released on 19 April 2022, the day Madden published "Psychic Signatures in Java". The name comes from the psychic paper in Doctor Who, a blank card that shows whoever reads it whatever the Doctor wants them to see.

Oracle scored it CVSS 7.5 with no confidentiality or availability impact. ForgeRock graded it 10.0 internally, because in an access-management product a forged signature bypasses authentication outright. Oracle's first advisory also listed Java 7, 8 and 11; it was corrected on 21 April to the affected versions, which JFrog's analysis confirmed did not include releases before 15.

## How it worked

An ECDSA signature is a pair of numbers, r and s. Verification checks an equation built from r, s, the signer's public key and a hash of the message, all modulo n, the order of the curve's group. The standard's first verification step is to require that r and s each lie between 1 and n minus 1.

Java's rewritten `verifySignedDigest` skipped that step. As Madden explains, one side of the verification equation is r, and the other is r multiplied by a value derived from s. With r = 0 and s = 0 it reduces to checking that 0 equals 0 times something, which is always true, whatever the message and the key. Computing the inverse of s did not fail either: Java computes it as s to the power n minus 2, which for s = 0 quietly returns 0 instead of an error. A later check that the computed point is not the point at infinity would also have caught it, and was missing too. Values equal to n behave like 0, so they had to be rejected as well.

So a signature that is just zeros, in the raw IEEE P1363 encoding JWTs use or the ASN.1 DER encoding with some re-encoding, verified for any input. Oracle's CVE description notes the flaw is reachable through any API that verifies signatures on data supplied over the network, such as a web service. Oracle assigned no CWE; the bug class is a missing input range check in signature verification.

## Timeline

- 2021-11-11: Neil Madden finds the bug, reports it to the OpenJDK vulnerability address, and identifies the change that introduced it.
- 2021-11-18: Oracle confirms the bug and plans a fix in a future Critical Patch Update; ForgeRock advises customers not to deploy affected Java versions.
- 2022-03-25: Madden confirms with Oracle that the fix is in the April update and says ForgeRock will disclose fully if it is not.
- 2022-04-19: Oracle's April 2022 Critical Patch Update fixes CVE-2022-21449; Madden publishes "Psychic Signatures in Java".
- 2022-04-21: Oracle revises the advisory's affected versions for CVE-2022-21449, after first also listing Java 7, 8 and 11.

## Impact

Anything that trusted Java's ECDSA verification could be fooled by a blank signature. Madden lists the consequences: forged TLS certificates and handshakes in some configurations, allowing interception; forged signed JWTs, SAML assertions and OIDC ID tokens, which means logging in as anyone to services that accept them; and forged WebAuthn authentication messages, which defeats hardware security keys that use ECDSA, as almost all do.

The flaw was easy to use, needing no key, no maths and no special position, only the ability to submit a signed object to a server. Its reach was limited mainly by version: only services already running Java 15 or later were affected, and Java 15 and 16 were out of support by then. Oracle's CVSS 7.5 versus ForgeRock's internal 10.0 shows how much the score depends on what the signature protects.

## Fix

Upgrade to a Java release that includes the April 2022 Critical Patch Update (for example JDK 17.0.3, or a vendor build with the same fix). The patch, JDK-8277233, adds the range check on r and s before any arithmetic, as the code above shows.

As a design response, Madden suggests asking whether a signature is needed at all, since a MAC such as HMAC is much harder to misuse, and preferring EdDSA where signatures are needed.

## Detection

For exposure, inventory every service running Java 15 to 18 below the April 2022 patch level that verifies ECDSA signatures through the standard `java.security.Signature` API: JWT and OIDC libraries, SAML service providers, WebAuthn servers, and TLS clients or servers checking ECDSA certificates.

In testing, this bug is exactly what known-answer test suites are for. Madden ran a local copy of Project Wycheproof, which contains test vectors for known signature bugs, against Java 17, and it "found this issue immediately". For attacks, a token whose signature is all zero bytes, or whose r or s is zero, is never legitimate and can be logged and rejected at the edge.

## Lessons

- Implement every validation step in a crypto standard, especially range checks on inputs, before any arithmetic.
- Run cryptographic test-vector suites such as Wycheproof in CI for any signature, key exchange or cipher code.
- A rewrite for memory safety or maintainability needs cryptographic review as much as new code does.
- Arithmetic shortcuts like inversion by exponentiation have edge cases; zero must be rejected before it reaches them.
- Treat a signature check as the authentication boundary: test it with invalid signatures, not just valid ones.

## Sources

- [Neil Madden: CVE-2022-21449: Psychic Signatures in Java](https://neilmadden.blog/2022/04/19/psychic-signatures-in-java/)
- [Oracle Critical Patch Update Advisory, April 2022](https://www.oracle.com/security-alerts/cpuapr2022.html)
- [NVD: CVE-2022-21449](https://nvd.nist.gov/vuln/detail/CVE-2022-21449)
- [OpenJDK jdk17u commit 2d4103a: 8277233: Improve ECDSA signature support](https://github.com/openjdk/jdk17u/commit/2d4103a3d929e05edca98e7703e0869077966be7)
- [JFrog: CVE-2022-21449 Psychic Signatures, analyzing the new Java crypto vulnerability](https://jfrog.com/blog/cve-2022-21449-psychic-signatures-analyzing-the-new-java-crypto-vulnerability/)
