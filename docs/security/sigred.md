# SIGRed: wormable bug in Windows DNS Server

A 16-bit size calculation in Windows DNS Server's handling of SIG records could overflow, so a large DNS response over TCP overflowed a small heap buffer. It ran as SYSTEM, often on domain controllers, and Microsoft rated it wormable, CVSS 10.

## Affected

Windows Server 2003 to 2019 and later semi-annual releases running the DNS Server role (dns.exe), which is required in Active Directory domains and so usually runs on domain controllers.

## Story

Sagi Tzadik of Check Point Research went looking for a bug that could compromise a Windows domain without credentials. They chose the Windows DNS Server, `dns.exe`, which every Active Directory domain needs and which runs with SYSTEM privileges, and focused on how it parses responses from other DNS servers.

They found a flaw in the code for SIG records (a DNS signature record type) that Check Point described as a 17-year-old bug, present from Windows Server 2003 to 2019. Check Point reported it to Microsoft on 19 May 2020. On 9 July Microsoft acknowledged it as a wormable, critical vulnerability with a CVSS score of 10.0, and on 14 July 2020 it shipped the fix as CVE-2020-1350, alongside Check Point's write-up, which withheld exploitation details at Microsoft's request.

Two days later CISA issued Emergency Directive 20-03, ordering US federal civilian agencies to apply the update or a registry workaround to every Windows server running DNS by 2:00 pm EDT on Friday 17 July 2020. CISA cited the likelihood of exploitation, how widely the software is used and the high potential for compromise.

## How it worked

When a Windows DNS server does not know an answer, it forwards the query upstream. Check Point showed that an outside party who runs the authoritative name server for some domain can get a target server to query it: whenever a client (or a web page) asks the target to resolve a name in that domain, the target follows the NS records and parses whatever response comes back.

The bug is in `SigWireRead`, the function that turns a SIG (or RRSIG) record from the wire into memory. It computes the buffer size from lengths in the record, then calls the allocator `RR_AllocateEx`, which takes the size as a **16-bit** value. If the computed size exceeds 65,535 bytes it wraps around to a small number, a small buffer is allocated, and `memcpy` then copies the full record into it: a **heap-based buffer overflow** of up to about 64 KB, inside a SYSTEM process.

UDP DNS answers are capped at 512 bytes (4,096 with EDNS0), too small. But a server can set the truncation flag, telling the client to retry over **TCP**, where messages can be up to 64 KB. Check Point's write-up explains how the computed size can then be pushed past the 16-bit limit, and states it had found the primitives needed for code execution; this library stops at that point.

NVD's primary assessment is `NVD-CWE-noinfo`; Microsoft's CNA record assigns CWE-20 (improper input validation).

## Timeline

- 2020-05-19: Check Point Research reports the SIG record overflow to Microsoft.
- 2020-06-18: Microsoft assigns CVE-2020-1350.
- 2020-07-09: Microsoft acknowledges the bug as wormable and critical, CVSS 10.0.
- 2020-07-14: Patch Tuesday: Microsoft releases the fix and KB4569509 with a registry workaround; Check Point publishes SIGRed.
- 2020-07-16: CISA issues Emergency Directive 20-03 to US federal civilian agencies.
- 2020-07-17: ED 20-03 deadline: update or workaround on all Windows servers running DNS by 2:00 pm EDT.

## Impact

Check Point described the result of exploitation as Domain Administrator rights, "effectively compromising the entire corporate infrastructure", because `dns.exe` runs as SYSTEM and the DNS role usually lives on domain controllers. Microsoft called it wormable: one compromised DNS server could, in principle, attack others with no user action.

Check Point also showed a route from outside the network in a limited set of browsers (Internet Explorer and non-Chromium Edge), which can send HTTP requests to port 53 that the DNS server reads as DNS queries; Chrome and Firefox block that port. CISA's emergency directive reflected the risk: a deadline of 2:00 pm EDT on 17 July 2020, the day after it was issued, for every federal civilian Windows DNS server.

## Fix

Install the July 2020 Windows security update for every server running the DNS role; NVD describes the flaw as the server failing to properly handle requests.

Where patching had to wait, Microsoft's KB4569509 workaround sets `TcpReceivePacketSize` to `0xFF00` (65,280 bytes) under the DNS service's registry parameters and restarts the DNS service. Larger TCP DNS responses are then dropped, which Microsoft says is unlikely to affect standard deployments. Remove the workaround after updating.

Later, CISA closed ED 20-03 and moved the requirement into BOD 22-01, its known-exploited-vulnerabilities directive, which still requires full remediation.

## Detection

Finding exposure was inventory work: list every server with the DNS role installed, especially domain controllers, and check the July 2020 update or the registry value. Microsoft's guidance suggests enabling DNS diagnostic logging to check for legitimately large TCP responses before applying the workaround.

For attacks, the signals are at the DNS layer: unusually large SIG or RRSIG responses arriving over TCP, responses near the 64 KB limit, and the DNS service crashing or restarting. Since Check Point's browser route sends HTTP-shaped data to port 53, non-DNS traffic on that port is another anomaly to watch for.

## Lessons

- Size arithmetic must be done in a type wide enough for the worst case. Check the result before narrowing it to a smaller integer.
- Code that parses responses from untrusted servers is attack surface, even on a server that only "asks" questions.
- Old parsers for rarely used formats (SIG records) hide old bugs; fuzz and audit the long tail of a protocol.
- Services on domain controllers deserve the strictest patch timelines; a SYSTEM bug there is a domain compromise.
- A mitigation that bounds input size can buy time, but plan to remove it once the real fix is in.

## Sources

- [Check Point Research: SIGRed, Resolving your way into Domain Admin (Sagi Tzadik)](https://research.checkpoint.com/2020/resolving-your-way-into-domain-admin-exploiting-a-17-year-old-bug-in-windows-dns-servers/)
- [Microsoft KB4569509: Guidance for DNS Server vulnerability CVE-2020-1350](https://support.microsoft.com/en-us/topic/kb4569509-guidance-for-dns-server-vulnerability-cve-2020-1350-6bdf3ae7-1961-2d25-7244-cce61b056569)
- [NVD: CVE-2020-1350](https://nvd.nist.gov/vuln/detail/CVE-2020-1350)
- [CISA Emergency Directive 20-03: Mitigate Windows DNS Server RCE](https://www.cisa.gov/news-events/directives/ed-20-03-mitigate-windows-dns-server-remote-code-execution-vulnerability-july-2020-patch-tuesday)
- [Tenable: CVE-2020-1350, wormable RCE in Windows DNS Server (SIGRed)](https://www.tenable.com/blog/cve-2020-1350-wormable-remote-code-execution-vulnerability-in-windows-dns-server-sigred)
