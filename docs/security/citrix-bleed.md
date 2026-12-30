# Citrix Bleed

A NetScaler gateway used the return value of snprintf as the length of its reply, so an oversized request made it send back memory past the end of a buffer, including valid session cookies. Attackers replayed them to walk in without a password or MFA.

## Affected

Customer-managed NetScaler ADC and Gateway configured as a Gateway or AAA virtual server: 14.1 before 14.1-8.50, 13.1 before 13.1-49.15, 13.0 before 13.0-92.19, plus FIPS and NDcPP builds (CISA).

## Story

NetScaler ADC and NetScaler Gateway, sold by Citrix (part of Cloud Software Group), sit at the edge of many corporate networks as load balancers and remote-access VPN gateways. Remote staff log in to them with a password and multi-factor authentication (MFA), and the appliance hands back a session cookie that stands for that login.

On 10 October 2023 Citrix released fixed builds for CVE-2023-4966, a "sensitive information disclosure" with a CVSS score of 9.4 from Citrix (NVD rates it 7.5), found by its own team, and said it knew of no exploitation. Two things then happened quickly. Assetnote compared the patched and unpatched firmware, found the bug, and on 24 October published a root-cause write-up they titled Citrix Bleed. And Mandiant, which had been investigating session takeovers it could not explain, reported on 17 October that zero-day exploitation had started in late August 2023.

CISA added the CVE to its Known Exploited Vulnerabilities catalogue with an unusual required action: apply the update *and* kill all active and persistent sessions. In November 2023 CISA, the FBI, MS-ISAC and the Australian Cyber Security Centre published a joint advisory, based partly on data shared by Boeing, describing LockBit 3.0 ransomware affiliates using Citrix Bleed for initial access to Boeing Distribution Inc. and other organisations.

## How it worked

The bug is a **buffer over-read** (Citrix assigns CWE-119, improper restriction of operations within the bounds of a buffer), and it hinges on a detail of C's `snprintf`.

`snprintf(buf, size, fmt, ...)` is the safe version of `sprintf`: it never writes more than `size` bytes. But its return value is the number of characters it *would* have written had the buffer been big enough, not the number it actually wrote. Assetnote found that NetScaler's handler for its OpenID Connect discovery document, an unauthenticated JSON response describing the appliance's OAuth endpoints, built that JSON with `snprintf` into a fixed global buffer and then passed `snprintf`'s return value as the length to send.

The hostname placed into the JSON came from the request's HTTP `Host` header. CISA and Mandiant describe the trigger at that level: an HTTP GET request with a crafted, overly long `Host` header. When the would-be output exceeds the buffer, `snprintf` safely truncates it, but the send call is told to transmit the full would-be length, so the appliance returns the filled buffer **plus whatever memory follows it**.

What followed it often included session data. Mandiant and CISA both say the leaked memory can include a valid NetScaler AAA session cookie, issued after MFA. Presenting that cookie gives an authenticated session as that user, with no password and no MFA. The patched build sends the response only if the return value is smaller than the buffer.

## Timeline

- 2023-08: Zero-day exploitation begins in late August 2023, according to Mandiant.
- 2023-10-10: Cloud Software Group publishes a security bulletin and fixed builds for CVE-2023-4966, saying it knows of no exploitation; NVD publishes the CVE.
- 2023-10-17: Mandiant publicly reports zero-day exploitation dating back to late August (NetScaler FAQ).
- 2023-10-18: CISA adds CVE-2023-4966 to the Known Exploited Vulnerabilities catalogue, requiring mitigations and the killing of all active and persistent sessions.
- 2023-10-24: Assetnote publishes Citrix Bleed, a patch-diff root cause showing the snprintf length bug and the leaked session cookies.
- 2023-10-31: Mandiant publishes detection guidance and post-exploitation activity from its investigations.
- 2023-11-21: CISA, FBI, MS-ISAC and ASD's ACSC publish AA23-325A on LockBit 3.0 affiliates exploiting Citrix Bleed, based in part on the Boeing intrusion.

## Impact

The leak needed no authentication, and CISA and its partners called exploitation easy. A hijacked session gave the attacker whatever the real user could reach through the gateway.

Mandiant tracked four distinct threat clusters exploiting it, across legal and professional services, technology and government organisations in the Americas, EMEA and Asia-Pacific. After taking over sessions they performed reconnaissance, harvested credentials, moved laterally over RDP and installed remote management tools.

The joint advisory AA23-325A documents LockBit 3.0 ransomware affiliates using it for initial access to Boeing Distribution Inc. and describes similar activity at other organisations, and its authors expected widespread exploitation of unpatched appliances because exploitation was easy.

## Fix

Upgrade to a fixed build. CISA's advisory lists 14.1-8.50, 13.1-49.15 and 13.0-92.19 or later, with matching FIPS and NDcPP builds. NetScaler stated that no workaround exists and that WAF signatures cannot fix it. Citrix-managed cloud services needed no customer action.

**Patching is not enough.** A cookie stolen before the upgrade stays valid after it. NetScaler and CISA's KEV entry both tell customers to kill all active and persistent sessions after updating, and AA23-325A adds isolating the appliances and hunting for compromise.

The code-level fix, per Assetnote, is a bounds check: the response is sent only if `snprintf`'s return value is smaller than the buffer size. Assetnote also pointed to missing defence in depth: temporary buffers were not cleared of sensitive data, and client-supplied header values were not validated.

## Detection

Exploitation was hard to see on the appliance itself. Mandiant notes the web server did not log requests to the vulnerable endpoint and no setting could make it do so, so only a WAF or another device recording HTTP traffic in front of the appliance would show the oversized requests.

Mandiant's hunting approaches work on the session side instead:

- In NetScaler's `ns.log`, compare the client IP an SSL VPN session started from with the source IP of later connections in that session; a mismatch to a suspicious address suggests a hijacked session.
- Look for one source IP using several user accounts within a short time.
- Correlate with Citrix VDA registry records of client hostnames to spot the attacker's own machine.
- In NetScaler process core dumps, very long strings of repeated characters in the OAuth response are evidence of exploitation attempts.

Mandiant warns the default log rotation keeps only about 2.5 MB of `ns.log`, so forwarding logs off the appliance matters.

## Lessons

- snprintf returns the length it would have written, not what it wrote. Never use that value as a length without checking it against the buffer size.
- A bug in an unauthenticated endpoint on an edge device is a bug in your perimeter; give such code the strictest review.
- Session tokens are credentials. After a leak, patching is not recovery: revoke every session and token that may have been exposed.
- MFA protects the login, not the session it creates. Bind sessions to the client where you can and watch for reuse from new addresses.
- Edge appliances need logs you can keep: forward them off the device, and record requests in front of it.

## Sources

- [NetScaler: CVE-2023-4966, critical security update now available for NetScaler ADC and NetScaler Gateway](https://www.netscaler.com/blog/news/cve-2023-4966-critical-security-update-now-available-for-netscaler-adc-and-netscaler-gateway/)
- [NVD: CVE-2023-4966](https://nvd.nist.gov/vuln/detail/CVE-2023-4966)
- [Assetnote: Citrix Bleed, Leaking Session Tokens with CVE-2023-4966](https://www.assetnote.io/resources/research/citrix-bleed-leaking-session-tokens-with-cve-2023-4966)
- [Mandiant: Investigation of Session Hijacking via Citrix NetScaler ADC and Gateway Vulnerability](https://cloud.google.com/blog/topics/threat-intelligence/session-hijacking-citrix-cve-2023-4966)
- [CISA AA23-325A: LockBit 3.0 Ransomware Affiliates Exploit CVE 2023-4966 Citrix Bleed Vulnerability](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-325a)
