# ProxyLogon (Microsoft Exchange)

A server-side request forgery in Exchange's front-end proxy let anyone on the Internet send requests to back-end services as the Exchange server itself, and a chained file-write bug planted web shells. Used as a zero-day, then by many groups after the patch.

## Affected

On-premises Microsoft Exchange Server 2013, 2016 and 2019 (and 2010, per Google Project Zero) before the March 2021 security updates. CISA said Microsoft 365 was not known to be affected.

## Story

Microsoft Exchange is the email server many organisations run themselves. In October 2020 Orange Tsai of the DEVCORE research team began reviewing it; on 10 December they found a pre-authentication proxy bug (CVE-2021-26855), escalated it to an administrator login by 27 December, found a post-authentication arbitrary file write (CVE-2021-27065) on 30 December, and reported the chain to Microsoft on 5 January 2021. DEVCORE named it ProxyLogon after the two parts of Exchange it abused, the proxy architecture and the logon mechanism.

Others were already using it. Volexity spotted anomalous data leaving two customers' Exchange servers and traced it to the same SSRF bug, with espionage activity starting on 3 January 2021. Microsoft released security updates and announced the attacks on 2 March 2021; Project Zero lists Volexity, DEVCORE and the Microsoft Threat Intelligence Center as reporters.

The patch did not end it. Within days KrebsOnSecurity reported at least 30,000 US organisations newly compromised, and the US Justice Department said other hacking groups followed starting in early March, once the vulnerability and patch were public. CISA issued an emergency directive ordering federal agencies to triage and patch. In July 2021 the US government said, with a high degree of confidence, that actors affiliated with China's Ministry of State Security had run espionage operations using these Exchange zero-days.

## How it worked

Exchange's **Client Access Service** is split in two inside IIS, Microsoft's web server. The **front end**, on ports 80 and 443, accepts every client connection and proxies it to the **back end** on ports 81 and 444, where the business logic lives. DEVCORE explains that the front end attaches a Kerberos ticket to each proxied request so the back end can trust it came from the front end, plus a header that carries the logged-in user's identity.

**CVE-2021-26855, the SSRF.** Google Project Zero's root-cause analysis describes how one front-end handler, for static resources under `/ecp` such as images and scripts, chose the back-end server from a cookie the client supplied, and did not validate it as a host name. The URL builder concatenated it into the request URL, so an outsider could point the proxy at an arbitrary back-end path. The front end then authenticated that request to the back end with Kerberos as the Exchange server itself. NVD assigns server-side request forgery (CWE-918).

**From SSRF to administrator.** The Exchange server's own account has no management roles, so the attackers needed a user session. Project Zero describes an internal back-end endpoint used for authentication between Exchange components that, reached through the SSRF with a known user's security identifier (SID), set up a Control Panel session for that user, such as an administrator.

**CVE-2021-27065, the file write.** With that session, an administrative setting could be edited to contain script and then saved to disk at a path the attacker chose, which NVD classifies as path traversal (CWE-22). The result, as Volexity saw it, was an ASPX web shell: a page on the server that runs the attacker's commands, followed by credential dumping and theft of the Active Directory database.

## Timeline

- 2020-10-01: DEVCORE starts reviewing the security of Microsoft Exchange Server.
- 2020-12-10: DEVCORE finds the pre-authentication proxy bug, CVE-2021-26855.
- 2020-12-30: DEVCORE finds the post-authentication file write, CVE-2021-27065, and chains both by 31 December.
- 2021-01-03: Earliest espionage use of the SSRF that Volexity later identified.
- 2021-01-05: DEVCORE reports the chain to Microsoft through MSRC.
- 2021-03-02: Microsoft releases security updates and announces zero-day attacks; Volexity publishes its analysis the same day.
- 2021-03-03: CISA issues Emergency Directive 21-02 for federal agencies running on-premises Exchange.
- 2021-03-05: KrebsOnSecurity reports at least 30,000 US organisations hacked in the preceding days.
- 2021-03-10: The FBI and CISA release a joint advisory on Exchange Server compromise.
- 2021-04-13: DOJ announces a court-authorised FBI operation that removed web shells from hundreds of US servers.
- 2021-07-19: The US government attributes the Exchange zero-day espionage to actors affiliated with China's Ministry of State Security.
- 2021-08-06: DEVCORE publishes the technical details of ProxyLogon.

## Impact

On-premises Exchange holds an organisation's email, so a pre-authentication bug here was severe. Volexity first saw the SSRF used to steal the full contents of chosen mailboxes; once web shells were in place, attackers dumped credentials, added accounts, stole copies of the Active Directory database (`NTDS.DIT`) and moved to other systems.

Scale came after the patch. KrebsOnSecurity's sources counted at least 30,000 US organisations, many of them small businesses and local governments, compromised in a few days, and two experts told Krebs that "hundreds of thousands" of servers were affected worldwide. The Justice Department said many owners removed web shells from thousands of computers, but by the end of March hundreds remained, which led the FBI, under a court order, to delete one early group's remaining web shells from servers in the US by sending a command through each shell.

## Fix

Apply Microsoft's March 2021 security updates for Exchange 2013, 2016 and 2019 (Project Zero lists KB5000871 as the first fixed version). Project Zero's patch analysis shows two changes: the back-end server name from the cookie must now be a valid DNS host name, and the proxy rejects the request with an error when the resolved target host differs from the intended back end. Microsoft and industry partners also released detection tools.

Patching does not remove a web shell already planted, which is why CISA's directive required forensic triage first: collect memory, web logs, event logs and registry hives, look for indicators of compromise, and disconnect servers where needed. Later supplemental direction added running Microsoft's Safety Scanner and its `Test-ProxyLogon.ps1` log-analysis script, and applying a further Exchange update released on 13 April 2021 for separate vulnerabilities. Reducing exposure helps too: Exchange's web endpoints do not all need to face the whole Internet.

## Detection

Volexity's first clue was volume: a large amount of data leaving Exchange servers for IP addresses that did not belong to legitimate users. Its review of IIS logs then showed inbound POST requests to paths that should only ever serve static images, scripts, stylesheets and fonts for Outlook on the web, which is how the SSRF looked from the outside.

Defenders hunted for the same signs: unusual requests to static resource paths, new `.aspx` files in Exchange web directories and unexpected changes to Exchange virtual directory settings. CISA's directive required collecting system memory, web logs, Windows event logs and registry hives before any clean-up, and Microsoft's `Test-ProxyLogon.ps1` script automated the log review. The FBI noted that web shells with unique names and paths were harder for owners to find than common ones.

## Lessons

- A proxy that adds its own credentials to a request must never let the client choose where that request goes.
- Validate routing data such as host names strictly; string-built URLs turn a cookie into a destination.
- Unauthenticated paths, even ones for static files, are attack surface. Review what reaches them.
- After a mass-exploited bug, patching is step two. Assume compromise, triage, and hunt for web shells first.
- Internet-facing email servers are high-value targets. Patch them within hours of an out-of-band update.

## Sources

- [DEVCORE: ProxyLogon (disclosure page and timeline)](https://proxylogon.com/)
- [Volexity: Operation Exchange Marauder, active exploitation of Microsoft Exchange zero-day vulnerabilities](https://www.volexity.com/blog/2021/03/02/active-exploitation-of-microsoft-exchange-zero-day-vulnerabilities/)
- [Google Project Zero: CVE-2021-26855 root cause analysis](https://googleprojectzero.github.io/0days-in-the-wild/0day-RCAs/2021/CVE-2021-26855.html)
- [DEVCORE (Orange Tsai): A New Attack Surface on MS Exchange Part 1, ProxyLogon](https://devco.re/blog/2021/08/06/a-new-attack-surface-on-MS-exchange-part-1-ProxyLogon/)
- [NVD: CVE-2021-26855](https://nvd.nist.gov/vuln/detail/CVE-2021-26855)
- [NVD: CVE-2021-27065](https://nvd.nist.gov/vuln/detail/CVE-2021-27065)
- [CISA Emergency Directive 21-02: Mitigate Microsoft Exchange On-Premises Product Vulnerabilities](https://www.cisa.gov/news-events/directives/ed-21-02-mitigate-microsoft-exchange-premises-product-vulnerabilities)
- [KrebsOnSecurity: At Least 30,000 U.S. Organizations Newly Hacked Via Holes in Microsoft's Email Software](https://krebsonsecurity.com/2021/03/at-least-30000-u-s-organizations-newly-hacked-via-holes-in-microsofts-email-software/)
- [US DOJ: Court-authorized effort to disrupt exploitation of Microsoft Exchange](https://www.justice.gov/opa/pr/justice-department-announces-court-authorized-effort-disrupt-exploitation-microsoft-exchange)
- [The White House: US and allies attribute malicious cyber activity to the People's Republic of China (July 2021)](https://bidenwhitehouse.archives.gov/briefing-room/statements-releases/2021/07/19/the-united-states-joined-by-allies-and-partners-attributes-malicious-cyber-activity-and-irresponsible-state-behavior-to-the-peoples-republic-of-china/)
