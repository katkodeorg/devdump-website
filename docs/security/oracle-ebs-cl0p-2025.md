# Oracle E-Business Suite zero-day and Cl0p-branded extortion (2025)

An unauthenticated remote code execution chain in Oracle E-Business Suite was exploited as a zero-day from August 2025 to steal data, followed weeks later by mass extortion emails using the Cl0p brand. The exploit then leaked publicly.

## Affected

Oracle E-Business Suite 12.2.3 to 12.2.14 (Oracle Concurrent Processing, BI Publisher Integration component); the fix requires the October 2023 Critical Patch Update as a prerequisite.

## Story

Oracle E-Business Suite (EBS) runs finance, HR, payroll and supply chain for large organisations, and many expose parts of it to the Internet. On 29 September 2025, executives at numerous companies began receiving emails, sent from hundreds if not thousands of compromised third-party accounts, claiming their EBS data had been stolen. The emails used contact addresses listed on the Cl0p data leak site since at least May 2025, and some came with genuine file listings from the victims' systems.

Oracle first said, on 2 October, that attackers may have used vulnerabilities patched in July 2025. On 3 October an exploit was leaked in a Telegram group, and on Saturday 4 October Oracle published an emergency Security Alert for a new flaw, CVE-2025-61882: remotely exploitable without authentication, leading to remote code execution, scored 9.8. Its indicators of compromise named the leaked exploit files. A second advisory, CVE-2025-61884, followed on 11 October.

Google Threat Intelligence Group (GTIG) and Mandiant found that the extortion followed months of quiet intrusion: exploitation of what may be CVE-2025-61882 as early as 9 August 2025, weeks before any patch, with suspicious activity back to 10 July. CrowdStrike also dates the first known exploitation to 9 August. The pattern of a zero-day in a widely used enterprise application, data theft, then branded extortion weeks later is one GTIG had seen before with MOVEit and other file transfer products. GTIG did not formally attribute the activity to a tracked group.

## How it worked

Oracle's advisory gives no root cause, and GTIG notes it is unclear exactly which vulnerabilities map to CVE-2025-61882, because Mandiant saw more than one exploit chain. watchTowr Labs reverse-engineered the leaked exploit and found not one bug but **at least five weaknesses chained together**, each modest on its own:

1. **Server-side request forgery (SSRF)**: a public, pre-authentication EBS endpoint accepted an XML document containing a return URL and made the server send an HTTP request to it.
2. **CRLF injection**: newline characters in that URL let the request's headers and body be shaped, turning it into a POST to an internal service.
3. **Authentication bypass by path traversal**: a request under a path that needs no login was normalised into protected EBS pages, past the authentication allow list.
4. **Untrusted stylesheet loading**: one of those pages built a URL from the request's Host header and downloaded an XSL stylesheet from it.
5. **XSLT to code**: Java XSLT processing can call extension functions, so a stylesheet from `<attacker-host>` runs code on the EBS server.

GTIG describes a related path seen from August: abusing EBS's XML Publisher template feature to store a malicious XSL template in the database and then trigger it through the template preview page. The CVE record (CISA's enrichment, shown on NVD) classifies CVE-2025-61882 as improper authentication (CWE-287).

## Timeline

- 2025-07-10: Mandiant sees suspicious HTTP traffic to EBS servers, before Oracle's July 2025 security updates; GTIG cannot confirm it was exploitation.
- 2025-08-09: Earliest known exploitation of what may be CVE-2025-61882, according to GTIG and CrowdStrike.
- 2025-09-29: High-volume extortion emails using Cl0p contact addresses reach executives, claiming EBS data theft.
- 2025-10-02: Oracle says attackers may have used vulnerabilities fixed in the July 2025 Critical Patch Update.
- 2025-10-03: An exploit for EBS is leaked in a Telegram group.
- 2025-10-04: Oracle publishes the Security Alert for CVE-2025-61882 (CVSS 9.8) with indicators of compromise.
- 2025-10-06: CISA adds CVE-2025-61882 to its Known Exploited Vulnerabilities catalog.
- 2025-10-11: Oracle discloses CVE-2025-61884, a second unauthenticated flaw in EBS Oracle Configurator.

## Impact

GTIG reports that in some cases the attackers exfiltrated a significant amount of data, and that the extortion emails came with genuine file listings from victim environments, with data dating back to mid-August 2025. EBS holds HR, payroll, supply chain and financial records, which The Register notes are high-value targets for extortion.

The operating model mattered as much as the bug. GTIG explains that by targeting a public-facing application that already stores the data, attackers need no lateral movement, keep a small footprint and can steal from many organisations before anyone notices, then announce themselves weeks later. VulnCheck counted a little over 5,000 EBS login pages exposed to the Internet on FOFA as of 6 October, roughly half that on Censys. CrowdStrike assessed that the exploit leak and the patch would almost certainly encourage other actors to build their own exploits and use them against exposed EBS servers.

## Fix

Apply Oracle's Security Alert patch for CVE-2025-61882, which requires the October 2023 Critical Patch Update first, and the later fix for CVE-2025-61884. GTIG assessed that servers updated through the 11 October patch were likely no longer vulnerable to known exploitation chains. Oracle also recommends staying on supported versions and applying every Critical Patch Update, since some weaknesses in the chain had been fixed in July.

GTIG's compensating control is to block all non-essential outbound traffic from EBS servers to the Internet: the observed Java payloads needed outbound connections to fetch second-stage implants or send data out, so egress filtering can break the chain even on a compromised server. Patching does not remove implants, which ran in memory, so GTIG also recommends memory analysis of the EBS Java processes where compromise is suspected.

## Detection

Oracle's alert lists indicators of compromise: IP addresses, observed commands and the leaked exploit's files. GTIG adds hunting guidance specific to this campaign. Payloads were stored in the EBS database, so query the XML Publisher template tables for templates whose codes begin with `TMP` or `DEF`, and look for requests to the template preview page with such codes, which GTIG calls a high-fidelity indicator.

On the network, look for EBS servers making unexpected outbound HTTP requests, such as fetching XSL files, and for requests to the configurator and sync servlets named in the reports. On the host, review processes started by the Java EBS process under the `applmgr` account, especially interactive shells and their children. Because the attackers' goal was data theft, large outbound transfers from EBS hosts since July 2025 deserve a look even where nothing else stands out.

## Lessons

- Small bugs chain. An SSRF, a CRLF injection and a path traversal each look moderate; together they gave pre-auth code execution.
- Never fetch code, templates or stylesheets from a URL built from request input such as the Host header.
- Authentication allow lists must match on normalised paths, or path traversal walks straight past them.
- Systems of record exposed to the Internet are prime extortion targets. Keep them behind access controls and restrict their egress.
- Extortion can arrive weeks after the theft. Hunt back to the start of exploitation, not just to the patch date.

## Sources

- [Oracle Security Alert for CVE-2025-61882](https://www.oracle.com/security-alerts/alert-cve-2025-61882.html)
- [NVD: CVE-2025-61882](https://nvd.nist.gov/vuln/detail/CVE-2025-61882)
- [Google Threat Intelligence Group: Oracle E-Business Suite zero-day exploited in widespread extortion campaign](https://cloud.google.com/blog/topics/threat-intelligence/oracle-ebusiness-suite-zero-day-exploitation)
- [watchTowr Labs: Oracle E-Business Suite pre-auth RCE chain (CVE-2025-61882)](https://labs.watchtowr.com/well-well-well-its-another-day-oracle-e-business-suite-pre-auth-rce-chain-cve-2025-61882well-well-well-its-another-day-oracle-e-business-suite-pre-auth-rce-chain-cve-2025-61882/)
- [CrowdStrike: Campaign targeting Oracle E-Business Suite via zero-day CVE-2025-61882](https://www.crowdstrike.com/en-us/blog/crowdstrike-identifies-campaign-targeting-oracle-e-business-suite-zero-day-CVE-2025-61882/)
- [VulnCheck: Oracle E-Business Suite CVE-2025-61882 exploited in extortion attacks](https://www.vulncheck.com/blog/oracle-e-business-suite-cve-2025-61882-exploited-in-extortion-attacks)
- [The Register: Clop has been raiding Oracle EBS for months](https://www.theregister.com/2025/10/07/clop_oracle_ebs)
