# POODLE

SSL 3.0 never checked the contents of its CBC padding, so a network attacker who forced a browser down to SSL 3.0 could learn secret cookies one byte per roughly 256 requests. It ended SSL 3.0 and gave TLS a downgrade guard.

## Affected

Any client or server that still allowed SSL 3.0 with CBC-mode ciphers, which in 2014 included most browsers and many websites; NVD names OpenSSL through 1.0.1i among the products.

## Story

By 2014 SSL 3.0 was 18 years old and had been replaced by TLS 1.0, 1.1 and 1.2, but almost every implementation still spoke it for compatibility with old servers. Worse, browsers ran a "downgrade dance": if a TLS handshake failed, they retried with older versions, down to SSL 3.0. That workaround for buggy servers could also be triggered by anyone able to interfere with the connection.

Bodo Möller, Thai Duong and Krzysztof Kotowicz of Google wrote up the attack in a September 2014 advisory, published on 14 October 2014 as "This POODLE Bites: Exploiting The SSL 3.0 Fallback". They concluded that SSL 3.0 had no secure cipher suites left: its CBC modes leak through padding, and its only alternative, RC4, has known biases.

The response was quick and permanent. OpenSSL shipped `TLS_FALLBACK_SCSV` the next day, US-CERT issued an alert on 17 October, Chrome began removing the fallback to SSL 3.0, and in June 2015 RFC 7568 declared that "SSLv3 MUST NOT be used."

## How it worked

SSL 3.0 protects records with MAC-then-encrypt: it computes a MAC (message authentication code) over the data, appends it, pads the result to a whole number of cipher blocks, and encrypts in CBC (cipher block chaining) mode. The padding is not covered by the MAC, and SSL 3.0 does not say what the padding bytes must contain. Only the last byte, the padding length, is checked.

The Google advisory shows why that is fatal. When a record ends in a full block of padding, an attacker who can modify traffic replaces that last block with an earlier ciphertext block that holds a secret byte. The server decrypts it, and the record is accepted only if the last byte happens to come out as the right padding length, about 1 time in 256; otherwise the connection fails. An acceptance tells the attacker one byte of plaintext. This accept-or-reject signal is a **padding oracle**.

To turn it into stolen cookies, the advisory assumes script in the victim's browser (from any site) that makes many cookie-bearing HTTPS requests while the attacker shifts each byte into position. The expected cost is 256 SSL 3.0 requests per byte. TLS 1.0 and later specify the padding contents, so the same block swap only succeeds by chance, as Adam Langley explains.

The second ingredient is the downgrade. Even when browser and server both support TLS, an attacker who makes the TLS handshakes fail pushes the browser into retrying with SSL 3.0. NVD classifies the protocol flaw under CWE-310, cryptographic issues.

## Timeline

- 1996: SSL 3.0 is released; RFC 7568 later recounts the long series of attacks on its key exchange and encryption since then.
- 2014-02: Chrome and Google's servers implement TLS_FALLBACK_SCSV, a downgrade guard proposed by Bodo Möller and Adam Langley (ImperialViolet).
- 2014-09: Möller, Duong and Kotowicz of Google write the POODLE security advisory.
- 2014-10-14: Google publishes POODLE; Langley lands a Chrome patch that disables fallback to SSL 3.0 and plans to remove SSL 3.0 entirely.
- 2014-10-15: OpenSSL 1.0.1j, 1.0.0o and 0.9.8zc add TLS_FALLBACK_SCSV support; CVE-2014-3566 is published.
- 2014-10-17: US-CERT issues its alert: no fix exists for SSL 3.0 itself, so disable it.
- 2014-12-10: US-CERT updates the alert for a newer POODLE variant affecting some TLS implementations (CVE-2014-8730).
- 2015-06: RFC 7568, "Deprecating Secure Sockets Layer Version 3.0", forbids SSLv3 and any negotiation of it.

## Impact

US-CERT summarised the reach: any system or application supporting SSL 3.0 with CBC ciphers, which "affects most current browsers and websites" and any software built on a vulnerable library. A successful attacker in a web scenario gains passwords, cookies and other authentication tokens, and with them the victim's session.

The attack is not passive. It needs an attacker who can modify traffic, such as on a shared network, plus script running in the victim's browser to generate the many requests; US-CERT notes it creates a large number of connections. Its lasting impact was on the protocol landscape: POODLE removed SSL 3.0 from browsers and servers and made downgrade protection a standard part of TLS.

## Fix

There was no patch for SSL 3.0 itself, because the flaw is in the protocol. The fixes were:

- **Disable SSL 3.0** on servers and clients. This completely avoids the attack; the only cost was compatibility with very old clients such as IE6, as Langley noted.
- **Support `TLS_FALLBACK_SCSV`** on both sides (OpenSSL 1.0.1j, 1.0.0o, 0.9.8zc). A client marks fallback retries with this signal value, and a server that supports a higher version rejects the connection, so an attacker can no longer force a downgrade.
- **Stop insecure fallback in browsers.** Chrome disabled fallback to SSL 3.0 and planned to remove SSL 3.0 entirely; Firefox users could set `security.tls.version.min` to 1.

RFC 7568 made the end state normative: never send or accept a hello with version 3.0.

## Detection

Exposure is a configuration fact: check whether each server will complete an SSL 3.0 handshake with CBC ciphers, and whether client and server both support `TLS_FALLBACK_SCSV`, since US-CERT notes both sides need it. For products that embed TLS, US-CERT pointed operators to vendor information in NVD and CERT note VU#577193.

Active attacks are noisy at the connection level. US-CERT notes the byte-by-byte decryption "will generate a large number of connections between the client and server", and the advisory's method expects about 256 rejected records per byte. SSL 3.0 handshakes from clients that normally speak TLS, followed by bursts of failed connections, are the pattern a defender would look for.

## Lessons

- Authenticate the whole ciphertext, padding included. MAC-then-encrypt with unchecked padding gives attackers an oracle.
- Never let error handling reveal whether decryption or padding succeeded; one bit of accept or reject is enough to decrypt.
- Compatibility fallbacks are attack surface. If a protocol can be downgraded, its oldest supported version sets your security.
- Retire old protocol versions on a schedule instead of waiting for an attack to force it.
- Prefer modern AEAD cipher suites (TLS 1.2 with AES-GCM or ChaCha20-Poly1305, or TLS 1.3), which remove CBC padding entirely.

## Sources

- [Möller, Duong, Kotowicz: This POODLE Bites: Exploiting The SSL 3.0 Fallback (Google advisory)](https://www.openssl.org/~bodo/ssl-poodle.pdf)
- [Adam Langley (ImperialViolet): POODLE attacks on SSLv3](https://www.imperialviolet.org/2014/10/14/poodle.html)
- [Matthew Green: Attack of the week: POODLE](https://blog.cryptographyengineering.com/2014/10/15/attack-of-the-week-poodle/)
- [OpenSSL Security Advisory [15 Oct 2014]: SSL 3.0 fallback protection](https://www.openssl.org/news/secadv/20141015.txt)
- [CISA (US-CERT): SSL 3.0 Protocol Vulnerability and POODLE Attack](https://www.cisa.gov/news-events/alerts/2014/10/17/ssl-30-protocol-vulnerability-and-poodle-attack)
- [NVD: CVE-2014-3566](https://nvd.nist.gov/vuln/detail/CVE-2014-3566)
- [RFC 7568: Deprecating Secure Sockets Layer Version 3.0](https://datatracker.ietf.org/doc/html/rfc7568)
