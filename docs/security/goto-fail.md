# Apple goto fail

One duplicated line in Apple's TLS code jumped past the signature check on the server's key exchange, so iOS and OS X accepted handshakes signed with the wrong key, or not signed at all.

## Affected

Secure Transport in iOS 6.x before 6.1.6 and 7.x before 7.0.6, Apple TV 6.x before 6.0.2, and OS X 10.9.x before 10.9.2 (NVD), so most software on those platforms that used Apple's TLS stack.

## Story

Secure Transport is Apple's own implementation of SSL and TLS, the protocols behind HTTPS. On iOS and OS X most software used it, including Safari and, as Adam Langley pointed out, possibly the software update system itself. Chrome and Firefox were exceptions because they shipped their own TLS library, NSS.

On 21 February 2014 Apple shipped iOS 7.0.6 with a terse note: Secure Transport "failed to validate the authenticity of the connection" and the fix was "restoring missing validation steps". People compared Apple's published source code and found the cause within a day. Langley, a TLS engineer at Google, wrote it up on 22 February: two `goto fail;` lines in a row in `SSLVerifySignedServerKeyExchange`.

The Mac was fixed later than the phone. David Wheeler's lessons-learned essay notes that the iOS update came first, leaving Mac users exposed to a publicly known bug for about four days until OS X 10.9.2. Wheeler also records that the bug was not in iOS 5.1.1 but was present in iOS 6, released in September 2012, and that nobody outside Apple knows how the line was duplicated; most observers, Wheeler included, think it was an accident such as a bad merge.

## How it worked

In a TLS handshake that uses ephemeral Diffie-Hellman (DHE or ECDHE), the server sends a ServerKeyExchange message: its ephemeral key, plus a signature over it made with the private key that matches its certificate. That signature is the only thing that proves the server you are talking to owns the certificate it showed you.

Apple's `SSLVerifySignedServerKeyExchange` hashed the client random, the server random and the signed parameters, then called `sslRawVerify` to check the signature. Each step used the C idiom `if ((err = step()) != 0) goto fail;`, where `fail:` frees buffers and returns `err`. After the SHA-1 update of the signed parameters, the line `goto fail;` appeared twice. The `if` has no braces, so only the first one is conditional. The second always runs.

So the function always jumped to `fail` before the hash was finished and before `sslRawVerify` ran, and at that point `err` still held 0 from the last successful hash update. The caller saw "no error". As Langley explains, an attacker in the network path can then present a real certificate chain and sign the handshake with a different key, or not sign it at all, and the client accepts it. The attacker also picks the cipher suite, so they can steer the connection into the vulnerable path.

TLS 1.2 used a different verification function and was not affected, and plain RSA key exchange has no ServerKeyExchange, but an attacker in the middle can choose any version and suite the client still accepts. NVD files it under CWE-295, improper certificate validation.

## Timeline

- 2012-05: iOS 5.1.1 ships; according to the reporting Wheeler cites, it does not contain the bug.
- 2012-09: iOS 6 is released with the duplicated line in Secure Transport (Wheeler, citing Arthur).
- 2014-02-21: Apple releases iOS 7.0.6 and iOS 6.1.6: Secure Transport "failed to validate the authenticity of the connection" (CVE-2014-1266).
- 2014-02-22: Adam Langley publishes the root cause from Apple's source code, with a test server that signs with the wrong key; NVD publishes CVE-2014-1266.
- 2014-02: About four days after the iOS fix, OS X Mavericks 10.9.2 ships the same fix (HT6150), closing the gap Wheeler describes for Mac users.
- 2014-11-23: David Wheeler publishes "The Apple goto fail vulnerability: lessons learned", focused on negative testing and unreachable-code warnings.

## Impact

Any attacker with a privileged network position, such as a hostile Wi-Fi hotspot, could impersonate HTTPS and other TLS servers to affected Apple clients and read or change the traffic, which is the impact Apple's advisories describe. Certificate pinning did not help, Langley noted, because the attacker presents the genuine certificate chain; what breaks is the link between that chain and the handshake.

The reach came from where the code lived: Secure Transport was used by most software on iOS and OS X. Wheeler records that the bug spilled into popular culture and, quoting press coverage, that it raised very serious questions in the press about the trustworthiness of Apple's software development processes. No source opened for this case reports confirmed exploitation in the wild.

## Fix

Update to iOS 7.0.6 or 6.1.6, Apple TV 6.0.2, or OS X 10.9.2. Older OS X releases were not affected: Apple lists the fix only for Mavericks 10.9 and 10.9.1, and Langley found the bug was introduced in 10.9. The patch deletes the duplicated line, as the published source shows.

Before the Mac update, Langley noted two partial workarounds: a client limited to TLS 1.2 would not reach the vulnerable function, and plain RSA key exchange has no ServerKeyExchange to verify. Neither was practical for most users, so the real fix was the update. Browsers with their own TLS stack, such as Chrome and Firefox, were unaffected on the same machines.

## Detection

From outside, a client is vulnerable if it completes a TLS handshake with a server that sends a valid certificate but signs its key exchange with a different key. Langley ran a public test server on port 1266 that did exactly that, so users could check their device by trying to load it.

Inside the code, Wheeler lists cheap checks that would have caught it before release: negative tests that feed the TLS stack handshakes that must fail, compiler warnings for unreachable code (Clang's `-Wunreachable-code`, which is not part of `-Wall`; Langley found neither GCC 4.8.2 nor Clang 3.3 warned with `-Wall`; Wheeler adds that GCC accepts `-Wunreachable-code` but no longer acts on it), detection of duplicated lines, coverage measurement, and change-by-change code review.

## Lessons

- Test that bad input is rejected, not only that good input is accepted. A verifier that never fails is broken even when every positive test passes.
- Turn on unreachable-code warnings and treat them as bugs to explain, not code to delete.
- Always brace if bodies or use an auto-formatter, so indentation cannot lie about which statements are conditional.
- In error-handling code, initialise the status to a failure value so that falling through to cleanup cannot report success.
- Review every change to security-critical code as a diff; a one-line duplication is easy to see in a diff and hard to see in a file.

## Sources

- [Adam Langley (ImperialViolet): Apple's SSL/TLS bug](https://www.imperialviolet.org/2014/02/22/applebug.html)
- [Apple: About the security content of iOS 7.0.6 (HT6147)](https://support.apple.com/kb/HT6147)
- [Apple: About the security content of OS X Mavericks v10.9.2 and Security Update 2014-001 (HT6150)](https://support.apple.com/kb/HT6150)
- [NVD: CVE-2014-1266](https://nvd.nist.gov/vuln/detail/CVE-2014-1266)
- [Apple open source: sslKeyExchange.c in Security-55471 (vulnerable)](https://github.com/apple-oss-distributions/Security/blob/Security-55471/libsecurity_ssl/lib/sslKeyExchange.c)
- [Apple open source: sslKeyExchange.c in Security-55471.14 (fixed)](https://github.com/apple-oss-distributions/Security/blob/Security-55471.14/libsecurity_ssl/lib/sslKeyExchange.c)
- [David A. Wheeler: The Apple goto fail vulnerability: lessons learned](https://dwheeler.com/essays/apple-goto-fail.html)
