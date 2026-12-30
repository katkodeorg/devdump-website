# Kaseya VSA REvil ransomware attack

On 2 July 2021 REvil ransomware affiliates chained web bugs in on-premises Kaseya VSA servers, then used VSA's own management channel to push ransomware to the customers of managed service providers, while a disclosure to fix those bugs was still in progress.

## Affected

Internet-facing on-premises Kaseya VSA servers before the 9.5.7a patch. Kaseya counted fewer than 60 customers directly compromised and fewer than 1,500 downstream businesses.

## Story

Kaseya VSA is remote monitoring and management (RMM) software. Managed service providers (MSPs), companies that run IT for other businesses, use it to patch, script and control thousands of client machines from one server. That makes a VSA server a very powerful machine: whoever controls it can run code on every endpoint it manages.

Around midday on Friday 2 July 2021 Kaseya learned of a potential security incident. The security firm Huntress saw many VSA servers being used to deploy ransomware from around 11 AM ET. Kaseya shut down its SaaS servers as a precaution and told on-premises customers to switch their VSA servers off immediately, warning that one of the first things the attacker does is shut off administrative access to the VSA.

The ransomware was **REvil**, a ransomware-as-a-service operation. The bugs were not new to everyone: Wietse Boonstra of the Dutch Institute for Vulnerability Disclosure (DIVD) had already found several of them, including CVE-2021-30116, and reported them to Kaseya under coordinated disclosure. DIVD's case file opened on 1 April 2021, and DIVD later wrote that Kaseya had been cooperative and was sharing partial patches for validation, but that "we were beaten by REvil in the final sprint". Kaseya released the fix, VSA 9.5.7a, on 11 July.

## How it worked

Truesec, which examined affected systems and sent Kaseya a technical write-up on 5 July, describes a chain of four flaws in the VSA web application, starting from no credentials at all.

1. **Authentication bypass** (CWE-304) in `dl.asp`. The login code compared a supplied password against stored values in several ways, and if every comparison failed it fell through to a default branch that marked the login as successful. A request with no password at all therefore received a valid session. The attackers needed a known agent identifier for this step, and Truesec found no public evidence of how they obtained them.
2. **Unrestricted file upload** (CWE-434) in `KUpload.dll`, with a **request forgery token that was not properly validated** (CWE-352). This let them upload an encoded ransomware file, `agent.crt`, and a file of server-side script code disguised as an image.
3. **Code injection** (CWE-94) in a reporting page, which executed that uploaded script on the server.

NVD's record for CVE-2021-30116 describes a related credential disclosure (CWE-522): an unauthenticated download page could leak an agent's credentials, which could then be used to obtain a session cookie for services not intended for agents.

The last step used VSA as designed. Huntress found that the attackers created a VSA agent procedure named "Kaseya VSA Agent Hot-fix", which every managed endpoint trusted. It decoded `agent.crt` with the built-in Windows `certutil` tool, tried to weaken endpoint protection, and ran the REvil encryptor. One compromised server encrypted every client of that MSP.

## Timeline

- 2021-04-01: DIVD case DIVD-2021-00002 on Kaseya VSA begins, per DIVD's case timeline.
- 2021-04-02: CVE-2021-30116 is assigned, per Krebs on Security, three months before exploitation.
- 2021-07-02: From around 11 AM ET VSA servers push REvil ransomware; Kaseya shuts down SaaS and tells on-premises customers to power off VSA.
- 2021-07-03: DIVD notifies the owners of all exposed VSA servers it found online.
- 2021-07-04: DIVD reports exposed VSA instances fell from over 2,200 to fewer than 140 in 48 hours.
- 2021-07-05: Truesec sends Kaseya a technical write-up of the exploited vulnerabilities and forensic evidence.
- 2021-07-11: Kaseya releases VSA 9.5.7a for on-premises customers and begins restoring SaaS.
- 2021-07-21: Kaseya obtains a universal decryptor from a third party and later states it paid no ransom.
- 2021-11-03: CISA adds CVE-2021-30116 to its Known Exploited Vulnerabilities catalogue.

## Impact

Kaseya reported fewer than 60 directly compromised customers, all running VSA on-premises, and fewer than 1,500 downstream businesses affected; no SaaS customers were found compromised. On the weekend itself Huntress was tracking about 30 MSPs in the US, Australia, Europe and Latin America where VSA had been used to encrypt well over 1,000 businesses. Truesec suggests the need for valid agent identifiers may be what kept the attack to under 60 of around 35,000 VSA customers.

The incident also showed how close a coordinated disclosure can come to finishing: the vendor knew, a patch was in progress, and attackers got there first. Krebs reported that in the same week Mandiant warned Kaseya its own customer portal was still exposed to a 2015 VSA directory traversal flaw, CVE-2015-2862.

## Fix

Short term, Kaseya's instruction was to keep on-premises VSA servers offline until patched, with a startup runbook covering network isolation, running Kaseya's compromise detection tool, patching the operating system and IIS changes. On 11 July Kaseya released 9.5.7a (build 9.5.7.2994), which Truesec confirms addresses the exploited issues, and followed it with further patches through July and August.

CISA and FBI guidance for affected MSPs and customers adds the general controls: multi-factor authentication on every account, least privilege so one customer's environment cannot reach another's, backups that are air-gapped from the network, manual patching while RMM is down, and preserved, correlated logs. Kaseya obtained a universal decryptor on 21 July and worked with Emsisoft to help victims restore.

## Detection

DIVD showed the value of exposure scanning: it fingerprinted Internet-facing VSA servers from a few public paths, then notified owners through abuse contacts and national CERTs, which is how the exposed population fell so fast.

On VSA servers, Huntress pointed to VSA's edge service logs and the `KUpload.log` upload log for the attack requests, and to the files `agent.crt` and `agent.exe` on endpoints. It also warned that pending agent jobs had to be removed before reconnecting a server, or the malicious procedure would still run. Kaseya's detection tool checked servers and endpoints for these indicators.

In general, watch your RMM and management platforms the way you would watch a domain controller: a new script or procedure pushed to every endpoint at once is a high-signal event.

## Lessons

- Authentication code must fail closed. If no check succeeded, the answer is deny, never a default allow.
- Remote management servers are supply chains: one compromise reaches every customer they manage. Keep them off the open Internet.
- Validate anti-forgery tokens and restrict uploads by type and location; uploaded files must never become executable code.
- Coordinated disclosure is a race. Vendors should ship fixes for critical, pre-authentication bugs in internet-facing products in days, not months.
- Old bugs linger. A 2015 VSA flaw was still open on the vendor's own customer portal, reported to Kaseya through Mandiant.

## Sources

- [NVD: CVE-2021-30116](https://nvd.nist.gov/vuln/detail/CVE-2021-30116)
- [Kaseya: Important Notice, VSA incident updates from 2 July 2021](https://helpdesk.kaseya.com/hc/en-gb/articles/4403440684689-Important-Notice-July-2nd-2021)
- [DIVD CSIRT: DIVD-2021-00002, Kaseya VSA](https://csirt.divd.nl/cases/DIVD-2021-00002/)
- [DIVD CSIRT: Kaseya Case Update 2](https://csirt.divd.nl/2021/07/04/Kaseya-Case-Update-2/)
- [Truesec: How the Kaseya VSA Zero Day Exploit Worked](https://www.truesec.com/hub/blog/kaseya-vsa-zero-day-exploit)
- [Huntress: Rapid Response, Mass MSP Ransomware Incident](https://www.huntress.com/blog/rapid-response-kaseya-vsa-mass-msp-ransomware-incident)
- [CISA: Kaseya Ransomware Attack, Guidance for Affected MSPs and their Customers](https://www.cisa.gov/news-events/news/kaseya-ransomware-attack-guidance-affected-msps-and-their-customers)
- [Krebs on Security: Kaseya Left Customer Portal Vulnerable to 2015 Flaw in its Own Software](https://krebsonsecurity.com/2021/07/kaseya-left-customer-portal-vulnerable-to-2015-flaw-in-its-own-software/)
