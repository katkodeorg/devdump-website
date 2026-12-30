# Heartbleed

A missing bounds check in OpenSSL's TLS heartbeat code let anyone read up to 64 KB of a server's memory per request, including passwords, session cookies and, as researchers proved, private keys.

## Affected

OpenSSL 1.0.1 through 1.0.1f and 1.0.2-beta1, released from March 2012; the IMC 2014 study estimates 24 to 55% of HTTPS servers in the Alexa Top 1 Million were initially vulnerable.

## Story

OpenSSL is the open-source library that many web servers (Apache and nginx among them), mail servers, VPNs and appliances use to speak TLS, the protocol behind HTTPS. In March 2014 Neel Mehta of Google Security found a bug in its implementation of the TLS heartbeat extension. Shortly after, a team at the Finnish company Codenomicon found the same bug independently while improving their protocol testing tools, and reported it to the Finnish national CERT, NCSC-FI.

The OpenSSL project released version 1.0.1g with a one-paragraph advisory on 7 April 2014, and Codenomicon published heartbleed.com the same evening with a name, a logo and a plain-language Q&A. The bug had shipped in every OpenSSL 1.0.1 release since 14 March 2012, so it had been exposed for two years.

What made it serious was the combination: a huge share of the Internet ran the vulnerable versions, the attack needed no login and no position in the middle of the connection, it left nothing abnormal in server logs, and what leaked was the very data TLS exists to protect. Cloudflare first believed private keys were out of reach, set up a public challenge server, and within about nine hours two people, software engineer Fedor Indutny and Ilkka Mattila of NCSC-FI, had each extracted its private key.

## How it worked

The heartbeat extension (RFC 6520) is a keep-alive for TLS and DTLS. One side sends a HeartbeatRequest containing a payload and a two-byte field that says how long the payload is; the other side must send the same payload back in a HeartbeatResponse.

OpenSSL's handler, `tls1_process_heartbeat` in `ssl/t1_lib.c` (and its DTLS twin in `ssl/d1_both.c`), read the type byte and the length field, allocated a response buffer of that size, and called `memcpy` to copy that many bytes from the incoming record. It never compared the claimed length with the number of bytes that actually arrived. As the IMC 2014 paper puts it, "the peer trusts the attacker-specified length of an attacker-controlled message."

If a request claimed a longer payload than it carried, `memcpy` kept reading past the end of the received data into whatever happened to sit next to it on the heap, and the server sent those bytes back. Because the field is 16 bits, one request could return up to 64 KB, and an attacker could repeat it as often as they liked. This is a **buffer over-read** (CWE-125, out-of-bounds read): nothing is overwritten and nothing crashes, which is why it went unnoticed.

What comes back depends on the heap layout. Cloudflare's analysis found recent request data such as HTTP headers and cookies easy to get; private keys loaded early in the process were harder, but still extractable, as their challenge showed.

## Timeline

- 2011-12: The heartbeat code containing the bug is added to OpenSSL (heartbleed.com).
- 2012-03-14: OpenSSL 1.0.1 ships with the heartbeat extension enabled, and the bug with it.
- 2014-03-21: Neel Mehta of Google discovers the bug and Google patches its own servers (timeline in the IMC 2014 paper).
- 2014-03-31: Cloudflare is privately notified and patches.
- 2014-04-01: Google notifies the OpenSSL core team.
- 2014-04-02: Codenomicon independently finds the bug, and informs NCSC-FI the next day (IMC 2014, Table 1).
- 2014-04-07: OpenSSL releases 1.0.1g and advisory CVE-2014-0160; Codenomicon publishes heartbleed.com.
- 2014-04-08: US-CERT publishes alert TA14-098A, advising that keys generated with vulnerable versions be treated as compromised.
- 2014-04-11: Cloudflare's public challenge is solved: private TLS keys can be extracted with Heartbleed.
- 2014-11: The Matter of Heartbleed (ACM IMC 2014) measures exposure, patching, certificate replacement and attack attempts.

## Impact

The IMC 2014 measurement study estimates that 24 to 55% of HTTPS servers in the Alexa Top 1 Million were vulnerable at disclosure, including 44 of the Alexa Top 100. Mail servers using TLS, Tor relays (more than half vulnerable in the days after disclosure) and over 70 models of embedded devices and software packages were affected too.

Popular sites patched fast: all but 5 of the Alexa Top 100 within 24 hours. The long tail did not: 3% of HTTPS sites in the Top 1 Million were still vulnerable almost two months later. Certificate hygiene was worse. Only 10% of sites vulnerable 48 hours after disclosure replaced their certificates within a month, and 14% of those reused the same private key, which gave no protection. The study found no evidence of exploitation before disclosure, and exploit attempts from almost 700 sources starting less than 24 hours after it.

## Fix

Upgrade to OpenSSL 1.0.1g or later (1.0.2 was fixed in 1.0.2-beta2). Where an upgrade was impossible, the advisory offered recompiling with `-DOPENSSL_NO_HEARTBEATS`, which removes the extension.

Patching only stops new leaks. Because past leaks leave no trace, US-CERT and Codenomicon told operators to assume secrets were exposed: generate new private keys, reissue and revoke certificates, invalidate sessions and cookies, and then ask users to change passwords. Forward secrecy (ephemeral key exchange) limits the damage of a stolen key, because recorded past traffic cannot be decrypted with it.

## Detection

Exploitation left nothing unusual in application or server logs, so detection had to happen on the network or by testing. Because the traffic is encrypted, IDS rules could not read the request content, but they could compare sizes: a heartbeat response much larger than its request is the signature, which lets a sensor detect the attack even though it cannot block it without blocking heartbeats altogether.

For exposure, defenders scanned their own hosts with the online and standalone detection tools the community released within days, and built an inventory of which services and appliances embedded vulnerable OpenSSL builds. The IMC researchers showed that notifying operators of vulnerable hosts raised patching by nearly half.

## Lessons

- Never trust a length field from the network. Compare it with the bytes that actually arrived before you copy anything.
- An over-read is as dangerous as an overflow when the neighbouring memory holds secrets, even though nothing crashes.
- Patching is not the end of a leak: rotate the secrets that may have been exposed, and revoke the old certificates.
- Forward secrecy turns a stolen server key from a disaster for all recorded traffic into a problem for future sessions only.
- Critical infrastructure code needs fuzzing, review and funding; a bug in one widely shared library becomes everyone's bug.

## Sources

- [OpenSSL Security Advisory [07 Apr 2014]: TLS heartbeat read overrun (CVE-2014-0160)](https://www.openssl.org/news/secadv/20140407.txt)
- [OpenSSL commit 96db902: Add heartbeat extension bounds check](https://github.com/openssl/openssl/commit/96db9023b881d7cd9f379b0c154650d6c108e9a3)
- [The Heartbleed Bug (Codenomicon)](https://heartbleed.com/)
- [CISA (US-CERT) TA14-098A: OpenSSL Heartbleed vulnerability](https://www.cisa.gov/news-events/alerts/2014/04/08/openssl-heartbleed-vulnerability-cve-2014-0160)
- [NVD: CVE-2014-0160](https://nvd.nist.gov/vuln/detail/CVE-2014-0160)
- [Cloudflare: Can you get private SSL keys using Heartbleed?](https://blog.cloudflare.com/answering-the-critical-question-can-you-get-private-ssl-keys-using-heartbleed/)
- [Durumeric et al., The Matter of Heartbleed (ACM IMC 2014)](https://jhalderm.com/pub/papers/heartbleed-imc14.pdf)
- [xkcd 1354: Heartbleed Explanation](https://xkcd.com/1354/)
