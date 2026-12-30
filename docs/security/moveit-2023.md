# MOVEit Transfer mass exploitation

An unauthenticated SQL injection in Progress MOVEit Transfer, a managed file transfer product, was used as a zero-day to plant a web shell and steal stored files. Emsisoft counted 2,773 affected organisations and about 96 million people.

## Affected

Progress MOVEit Transfer before 2021.0.6, 2021.1.4, 2022.0.4, 2022.1.5 and 2023.0.1, including older unsupported versions, with the web interface reachable over HTTP or HTTPS. MySQL, SQL Server and Azure SQL back ends.

## Story

MOVEit Transfer is a managed file transfer (MFT) product from Progress Software: organisations use it to exchange files with partners, often sensitive ones such as payroll or student records, through a web interface on the Internet. On 31 May 2023 Progress announced a critical SQL injection vulnerability and released patches. By then it was being exploited: Mandiant found the earliest evidence on 27 May 2023, over what Ars Technica noted was the US Memorial Day holiday.

The attacks were fast and broad. Mandiant saw data stolen in some cases within minutes of a web shell being installed, and Volexity's president told Ars Technica that the handful of Volexity customers running MOVEit Transfer open to the Internet had all been compromised. On 6 June the Cl0p extortion group claimed responsibility on its data leak site, and on 7 June the FBI and CISA published a joint advisory attributing the campaign to the CL0P Ransomware Gang, also known as TA505.

In this campaign the group stole files and threatened to publish them rather than encrypting systems. FBI and CISA say CL0P has preferred data exfiltration over encryption since 2021, and describe the same zero-day playbook in its earlier campaigns against Accellion FTA in 2020 and 2021 and Fortra GoAnywhere MFT in early 2023. Victims kept surfacing for more than a year, some of them hit through a vendor that used MOVEit rather than through their own servers.

## How it worked

**SQL injection** means user input changes the structure of a database query. NVD's description of CVE-2023-34362: a SQL injection in the MOVEit Transfer web application "could allow an unauthenticated attacker to gain access to MOVEit Transfer's database" and, depending on the engine, "infer information about the structure and contents of the database, and execute SQL statements that alter or delete database elements". NVD assigns CWE-89.

No login was required, and the web interface faced the Internet by design, since that is how partners exchange files. Mandiant observed several POST requests to a legitimate page, `guestaccess.aspx`, before attackers interacted with their web shell, which indicates the injection was aimed at that file. FBI and CISA say the injection was then used to install a web shell on the server; how the chain got from one to the other is not needed to understand the defence.

The end state is what matters. FBI and CISA describe a web shell named **LEMURLOOT**, written in C# and saved as `human2.aspx` to blend in with MOVEit's legitimate `human.aspx`. It accepted requests only with a password, and could list and download files stored in MOVEit, read the application's Azure Blob Storage settings and credentials, and create or delete an administrator account named "Health Check Service". The data being moved through MOVEit, the very files it was meant to protect, was the prize.

## Timeline

- 2020: FBI and CISA say the same group exploited Accellion FTA zero-days in 2020 and 2021 with the DEWMODE web shell.
- 2023-01: The group uses a GoAnywhere MFT zero-day (CVE-2023-0669) and claims about 130 victims.
- 2023-05-27: Earliest evidence of MOVEit exploitation found by Mandiant.
- 2023-05-31: Progress announces the critical vulnerability, releases patches and advises blocking HTTP and HTTPS traffic.
- 2023-06-02: CVE-2023-34362 is published; CISA adds it to the Known Exploited Vulnerabilities catalog.
- 2023-06-06: Cl0p claims responsibility on its data leak site.
- 2023-06-07: FBI and CISA publish joint advisory AA23-158A on CL0P's exploitation of MOVEit.
- 2023-06-09: Progress patches a second MOVEit Transfer vulnerability, CVE-2023-35036.
- 2023-06-15: Progress patches a third, CVE-2023-35708.
- 2024-06-28: Emsisoft's tally reaches 2,773 organisations and 95,788,491 individuals.

## Impact

Emsisoft's tally, compiled from breach notifications, SEC filings, other disclosures and Cl0p's own site, stood at 2,773 organisations and 95,788,491 individuals as of 28 June 2024, with some individuals likely counted more than once. US-based organisations made up 78.9% of known victims, and education (39.1%) and health (20.1%) were the hardest-hit sectors. The largest single notifications came from Maximus, with 11.3 million people, and Welltok, with 10 million.

The reach came from supply chains. Ars Technica reported early victims including the payroll provider Zellis, whose customers British Airways, the BBC and Boots had data taken, and the Canadian province of Nova Scotia. Emsisoft described organisations hit because a vendor used a contractor that used a subcontractor running MOVEit. Ars noted that Shodan indexed only 2,510 Internet-facing MOVEit instances when the attacks began; a small number of servers held data for a very large number of organisations.

## Fix

Apply Progress's patched release for your version line. NVD lists the first fixed versions as 2021.0.6, 2021.1.4, 2022.0.4, 2022.1.5 and 2023.0.1; Progress's advisory, updated through June 2023, points to later builds such as 2023.0.2 that also cover the follow-up vulnerabilities. Older unsupported versions needed an upgrade to a supported release.

Until patched, Progress told customers to block inbound HTTP and HTTPS (ports 80 and 443) to MOVEit Transfer; SFTP and FTPS kept working. Patching was not enough on a compromised server: Progress said to delete `human2.aspx` and similar files, remove unauthorised accounts and active sessions, and reset service account credentials, and CISA warned that rebuilding the web server while keeping the database leaves the attacker's accounts in place. Organisations also had to find out which of their vendors ran MOVEit.

## Detection

Progress's advisory listed what to look for: `human2.aspx` or other unexpected files in the MOVEit web root, new files in the Windows temp directory and new compiled `APP_WEB_` libraries in the ASP.NET temporary files folder, IIS log entries requesting `human2.aspx` (especially many of them or with large responses), and unexpected or high-volume file downloads in MOVEit's own logs.

CISA's advisory added published indicators of compromise and YARA rules for LEMURLOOT, and a database query to list administrator accounts so defenders could confirm only intended ones exist. Mandiant noted POST requests to `guestaccess.aspx` before web shell activity. Because data theft could follow within minutes, the realistic goal was to find out quickly whether files were taken, not to catch the attack in progress.

## Lessons

- Parameterise every query, including those behind unauthenticated pages. One injectable page exposed the whole database.
- File transfer servers concentrate sensitive data and face the Internet by design. Patch them first and watch them closely.
- Know your vendors' software too: many MOVEit victims never ran MOVEit themselves.
- Extortion without encryption still costs you. Backups do not help when the threat is publication.
- After a zero-day, hunt before you trust the patch. Check for web shells, rogue admin accounts and large downloads.

## Sources

- [Progress: MOVEit Transfer Critical Vulnerability (May 2023)](https://community.progress.com/s/article/MOVEit-Transfer-Critical-Vulnerability-31May2023)
- [NVD: CVE-2023-34362](https://nvd.nist.gov/vuln/detail/CVE-2023-34362)
- [FBI and CISA AA23-158A: CL0P Ransomware Gang Exploits CVE-2023-34362 MOVEit Vulnerability](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a)
- [Mandiant (Google Cloud): Zero-Day Vulnerability in MOVEit Transfer Exploited for Data Theft](https://cloud.google.com/blog/topics/threat-intelligence/zero-day-moveit-data-theft/)
- [Emsisoft: Unpacking the MOVEit Breach, Statistics and Analysis](https://www.emsisoft.com/en/blog/44123/unpacking-the-moveit-breach-statistics-and-analysis/)
- [Ars Technica: Mass exploitation of critical MOVEit flaw is ransacking orgs big and small](https://arstechnica.com/security/2023/06/mass-exploitation-of-critical-moveit-flaw-is-ransacking-orgs-big-and-small/)
