# Logjam

A TLS protocol flaw let a man-in-the-middle downgrade Diffie-Hellman connections to 1990s export-grade 512-bit groups, and because most servers shared the same few primes, one precomputation per prime let an attacker break connections to most of them.

## Affected

TLS 1.2 and earlier: servers still enabling DHE_EXPORT suites (8.4% of Alexa Top 1M HTTPS domains) and every major browser that accepted 512-bit DH groups; shared 1024-bit groups in HTTPS, SSH and IPsec.

## Story

In the 1990s US export rules capped the strength of cryptography that could ship abroad, so SSL 3.0 and TLS 1.0 included "export" cipher suites. The Diffie-Hellman variant, `DHE_EXPORT`, limited the prime to 512 bits. The rules were relaxed long ago, but many libraries and servers kept the suites for compatibility, on the assumption that no modern client would ever pick them.

On 20 May 2015 a team of fourteen researchers from CNRS, Inria, Microsoft Research, Johns Hopkins, the University of Michigan and the University of Pennsylvania published Logjam on weakdh.org. They showed that a man-in-the-middle could force a client that never offered export crypto into a 512-bit Diffie-Hellman handshake, then break it fast enough to take over the connection. It is reminiscent of the earlier FREAK attack on export RSA, but where FREAK was an implementation bug, Logjam was a flaw in the TLS protocol itself.

The second half of the work mattered as much. Almost every server used one of a handful of hard-coded primes, and the expensive part of breaking Diffie-Hellman depends only on the prime. The team estimated that 1024-bit groups were within reach of a nation-state and argued that published NSA documents about VPN decryption were consistent with such a break. The paper won the best paper award at ACM CCS in October 2015.

## How it worked

In ephemeral Diffie-Hellman (DHE), the server picks a group (a prime `p` and generator `g`), sends its public value `g^b mod p` in a **ServerKeyExchange** message, and signs it with its certificate key so the client knows the parameters really came from the server. Both sides then derive the session key.

The flaw: a `DHE_EXPORT` ServerKeyExchange has exactly the same structure as a normal DHE one, and the signed part covers the parameters but not the cipher suite the server chose. NVD describes it this way: a man-in-the-middle rewrites the ClientHello to ask for `DHE_EXPORT` instead of `DHE`, then rewrites the ServerHello back to `DHE`. The server honestly signs a 512-bit group, and the client, which never asked for export crypto, sees a valid signature over what looks like ordinary DHE with small parameters and accepts it.

The Finished messages at the end of the handshake include a MAC over the transcript, which should expose the tampering. That only helps if the attacker cannot compute the 512-bit discrete log before the handshake completes. Here the second weakness comes in. The **number field sieve** has a costly first stage that depends only on the prime. The team ran it for the two primes used by 92% of export-enabled servers: about a week of precomputation, after which each individual log took a median of 70 seconds. That is fast enough to forge the Finished messages, and clients such as command-line tools with long timeouts are easy targets.

The same economics apply to larger groups: if millions of servers share one 1024-bit prime, a single, very expensive precomputation unlocks passive decryption of all of them.

## Timeline

- 2015-03: The researchers scan the IPv4 HTTPS space and the Alexa Top 1 Million: 8.4% of the Top 1M HTTPS sites support DHE_EXPORT.
- 2015-05-20: Logjam is made public on weakdh.org. OpenSSL announces it will reject DH groups under 768 bits, then 1024; export suites are already off by default in 1.0.2a and 1.0.1m.
- 2015-05-21: NVD publishes CVE-2015-4000 for the TLS protocol flaw.
- 2015-10-13: *Imperfect Forward Secrecy: How Diffie-Hellman Fails in Practice* is published at ACM CCS 2015 and wins the best paper award.

## Impact

At disclosure, the researchers measured DHE_EXPORT support on 8.4% of the Alexa Top 1 Million HTTPS domains, 3.4% of browser-trusted HTTPS sites, 14.8% of SMTP servers with STARTTLS, 8.9% of POP3S and 8.4% of IMAPS servers. Using their precomputation for the most common 512-bit prime, they could downgrade connections to 80% of TLS servers supporting DHE_EXPORT, which the paper puts at over 7% of Top 1 Million HTTPS sites. All major browsers were affected: before the disclosure Internet Explorer, Chrome, Firefox and Opera accepted 512-bit primes, and Safari allowed groups as small as 16 bits.

The longer-term impact concerned 1024-bit groups. The team estimated that breaking the single most common 1024-bit prime would allow passive eavesdropping on 18% of Top 1 Million HTTPS domains, and a second prime would expose 66% of IPsec VPN servers and 26% of SSH servers. Precomputation also defeats forward secrecy: recorded traffic under a broken group can be decrypted later.

## Fix

Because the flaw is in the protocol, both ends had to change.

- **Clients**: browsers raised the minimum DHE group they accept to 1024 bits (Internet Explorer, Firefox and Chrome, with Safari expected to follow). OpenSSL 1.0.2b and 1.0.1n reject groups under 768 bits, with 1024 to follow, and generate 2048-bit parameters by default.
- **Servers**: disable export suites entirely, prefer ECDHE, and if DHE is still needed use a freshly generated 2048-bit or larger group with a safe prime instead of a built-in default. The weakdh.org deployment guide gives settings for Apache, nginx, Postfix, Sendmail, Dovecot, HAProxy, IIS and others.
- **SSH**: the guide notes SSH is not exposed to the export downgrade, but recommends dropping the 1024-bit `diffie-hellman-group1-sha1` exchange and preferring Curve25519.

Longer term the researchers recommended moving 1024-bit DH and RSA out of service and standardising a way to negotiate well-known strong groups.

## Detection

Defenders found exposure by scanning their own TLS endpoints for two things: whether any export suites were still accepted, and how large the server's DH group was. The weakdh.org guide pointed to its own tester and the Qualys SSL Server Test; OpenSSL's blog described a smoke test that reports the server's temporary key size, and warned that passing it alone does not prove a configuration is safe.

The attack itself is hard to see on the wire, because the attacker completes a handshake that looks valid to both sides. The paper notes one side effect: a victim connection takes much longer than usual while the discrete log is computed. Mail servers deserved particular attention: Matthew Green noted that some server packages, Postfix among them, shipped with export suites enabled by default.

## Lessons

- Sign what you negotiate. If an authenticated message does not bind the chosen algorithm, an attacker can swap a strong choice for a weak one.
- Deliberately weakened crypto outlives its policy. Export suites designed for the 1990s were still breaking connections in 2015.
- Clients must enforce minimum parameter sizes themselves; accepting whatever a signed server message offers is not enough.
- Shared parameters concentrate risk: one precomputation against a widely reused prime pays off against every server that uses it.
- Remove legacy cipher suites instead of assuming no client will ask for them; attackers can ask on the client's behalf.

## Sources

- [Weak Diffie-Hellman and the Logjam Attack (weakdh.org)](https://weakdh.org/)
- [Adrian et al., Imperfect Forward Secrecy: How Diffie-Hellman Fails in Practice (CCS 2015)](https://weakdh.org/imperfect-forward-secrecy-ccs15.pdf)
- [NVD: CVE-2015-4000](https://nvd.nist.gov/vuln/detail/CVE-2015-4000)
- [Guide to Deploying Diffie-Hellman for TLS (weakdh.org)](https://weakdh.org/sysadmin.html)
- [OpenSSL: Logjam, FREAK and upcoming changes in OpenSSL](https://www.openssl.org/blog/blog/2015/05/20/logjam-freak-upcoming-changes/)
- [Matthew Green: Attack of the week: Logjam](https://blog.cryptographyengineering.com/2015/05/22/attack-of-week-logjam/)
- [Cloudflare: Logjam, the latest TLS vulnerability explained](https://blog.cloudflare.com/logjam-the-latest-tls-vulnerability-explained/)
