# ToolShell (SharePoint)

An authentication bypass and an unsafe deserialization bug in on-premises SharePoint, first shown at Pwn2Own, were mass-exploited in July 2025. Attackers stole each server's ASP.NET machine keys, so patching alone did not lock them out.

## Affected

On-premises Microsoft SharePoint Server 2016, 2019 and Subscription Edition (and unsupported older versions); SharePoint Online in Microsoft 365 was not affected.

## Story

SharePoint Server is Microsoft's on-premises platform for intranets and document sharing, widely used by governments, schools, hospitals and large companies. In May 2025, at Pwn2Own Berlin, Dinh Ho Anh Khoa of Viettel Cyber Security chained two SharePoint bugs to gain unauthorized access, as Unit 42 recounts. Microsoft fixed them on 8 July as CVE-2025-49706 (spoofing, an authentication bypass) and CVE-2025-49704 (code execution). Days later the offensive security team at Code White GmbH showed they could reproduce the chain and named it ToolShell.

On the evening of 18 July, Eye Security identified large-scale exploitation in the wild. It scanned over 23,000 SharePoint servers and found more than 400 compromised in four waves. Kaspersky's telemetry also put the start of widespread exploitation on 18 July.

On 19 and 20 July Microsoft issued emergency fixes, CVE-2025-53770 and CVE-2025-53771, for variants that bypassed the July patches, and CISA added CVE-2025-53770 to its Known Exploited Vulnerabilities catalog on 20 July. The attackers' goal on many servers was not an immediate payload but the server's cryptographic keys, which gave them a way back in after patching.

## How it worked

Two bugs combined, and both July fixes proved incomplete.

**1. Authentication bypass (CVE-2025-49706, CWE-287).** Kaspersky's analysis shows that SharePoint's post-authentication handler had special handling for sign-out requests. A logic bug meant that a request whose `Referer` header named the sign-out page skipped the checks that would reject an anonymous user, so an outsider could reach the page editing endpoint `ToolPane.aspx`. Microsoft's 8 July fix blocked that one endpoint by name, and a trivial change to the request path got past it; the 20 July fix (CVE-2025-53771) replaced the check with an allowlist of paths.

**2. Unsafe deserialization (CVE-2025-49704, CWE-94, then CVE-2025-53770, CWE-502).** `ToolPane.aspx` accepts web part markup, which can create server controls. One control, `ExcelDataSet`, carries a compressed blob that SharePoint **deserializes**, turning bytes back into .NET objects. SharePoint did check the object types in that data against an allowlist, but Kaspersky found the check could be evaded, so a crafted blob could make the server run attacker-chosen methods. The 8 July update only marked the control as unsafe in `web.config`, which took effect only after a manual configuration upgrade; the 20 July update fixed the type validation itself. Kaspersky notes the exploit is nearly identical to one for a 2020 bug, CVE-2020-1147.

**3. The key theft.** Eye Security found many intrusions dropped a small page, `spinstall0.aspx`, whose only job was to print the server's ASP.NET **machine keys**. SharePoint uses the ValidationKey to sign `__VIEWSTATE`, serialized page state that the server trusts and deserializes. With the key, an attacker can sign their own ViewState and run code on any request, even after the original bugs are patched.

## Timeline

- 2025-05: At Pwn2Own Berlin, Dinh Ho Anh Khoa of Viettel Cyber Security chains two SharePoint vulnerabilities to gain unauthorized access.
- 2025-07-08: Microsoft's July updates fix CVE-2025-49706 and CVE-2025-49704; the fixes later prove incomplete.
- 2025-07-17: Unit 42 sees exploitation attempts from 08:40 UTC, after pre-exploitation testing earlier that morning.
- 2025-07-18: Eye Security identifies large-scale exploitation; it later finds 400+ compromised servers across four waves.
- 2025-07-20: Microsoft publishes CVE-2025-53770 for a variant that bypasses the July fixes, scored 9.8; CISA adds it to the KEV catalog.
- 2025-07-21: By this date Microsoft has published emergency updates for Subscription Edition, 2019 and 2016 that fix CVE-2025-53770 and CVE-2025-53771.
- 2025-07-22: CISA updates its alert to name the exploited chain as CVE-2025-49706 and CVE-2025-49704 and adds both to the KEV catalog.
- 2025-07-24: CISA reports ransomware deployment and new web shells in the ongoing activity.
- 2025-08-06: CISA publishes a malware analysis report on six files tied to the SharePoint exploitation.

## Impact

CISA described the chain as giving unauthenticated attackers full access to SharePoint content, including file systems and internal configurations, and code execution over the network. Eye Security found more than 400 compromised servers in its scan of over 23,000, while over 8,000 remained exposed online, and Kaspersky saw targets in government, finance, manufacturing and agriculture across several countries.

The damage did not stop at data access. Unit 42 documented a ransomware variant deployed after ToolShell exploitation, and CISA reported ransomware deployment in its 24 July update. Because many attackers stole machine keys, Eye Security stressed that organisations should assume breach: a server patched after compromise could still be reached with the stolen keys.

## Fix

Apply Microsoft's July updates for SharePoint Server Subscription Edition, 2019 and 2016; SharePoint updates are cumulative. Then, as both Microsoft and CISA stress, **rotate the ASP.NET machine keys and restart IIS** on every SharePoint server; CISA advised rotating before and after patching. Restarting IIS without removing malicious module entries from configuration files lets them reload, CISA warned.

Microsoft also advised turning on the Antimalware Scan Interface (AMSI) integration in SharePoint, in Full Mode where available, and running endpoint protection. Where AMSI could not be enabled, it advised disconnecting the server from the Internet until patched or putting it behind authentication. CISA advised disconnecting end-of-life versions, SharePoint Server 2013 and earlier, entirely.

## Detection

Microsoft's hunting guidance looked for creation of `spinstall0.aspx` in SharePoint's `LAYOUTS` folders and for the IIS worker process `w3wp.exe` launching encoded PowerShell. CISA advised monitoring for requests with the sign-out page as their referrer, the header used to reach `ToolPane.aspx`, and scanning for traffic from the IP addresses it listed for 18 and 19 July.

Eye Security cautioned that dropping a file was only one variant: code could run entirely in memory, so the absence of `spinstall0.aspx` proved nothing. CISA noted that DLL-based payloads were especially hard to detect and could be used to obtain machine keys, and urged manual inspection of servers rather than relying on patch status. Microsoft added Defender detections for the web shell and the post-exploitation behaviour.

## Lessons

- Never deserialize untrusted data into arbitrary types; type allowlists are fragile and keep getting bypassed.
- Fix the root cause, not the exploit's exact shape: blocking one page name and one control was bypassed within days.
- After a key-stealing compromise, patching is not remediation. Rotate secrets the attacker could have read.
- Exploit demos and patch diffs arrive fast. On-premises servers exposed to the Internet need patch windows measured in hours.
- A fix that needs a manual configuration step will not be applied everywhere; ship fixes that work on install.

## Sources

- [Microsoft MSRC: Customer guidance for SharePoint vulnerability CVE-2025-53770](https://www.microsoft.com/en-us/msrc/blog/2025/07/customer-guidance-for-sharepoint-vulnerability-cve-2025-53770)
- [CISA: Microsoft releases guidance on exploitation of SharePoint vulnerabilities](https://www.cisa.gov/news-events/alerts/2025/07/20/update-microsoft-releases-guidance-exploitation-sharepoint-vulnerabilities)
- [NVD: CVE-2025-53770](https://nvd.nist.gov/vuln/detail/CVE-2025-53770)
- [Eye Security: SharePoint under siege (ToolShell mass exploitation)](https://research.eye.security/sharepoint-under-siege/)
- [Kaspersky GReAT: ToolShell, a story of five vulnerabilities in Microsoft SharePoint](https://securelist.com/toolshell-explained/)
- [Unit 42: Active exploitation of Microsoft SharePoint vulnerabilities, threat brief](https://unit42.paloaltonetworks.com/microsoft-sharepoint-cve-2025-49704-cve-2025-49706-cve-2025-53770/)
