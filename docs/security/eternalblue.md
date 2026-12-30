# EternalBlue and MS17-010

A leaked exploit for a Windows SMBv1 kernel bug, patched a month before it went public, powered the WannaCry and NotPetya outbreaks of 2017. The deep lesson is about patch latency, legacy protocols and flat networks.

## Affected

The SMBv1 server in every supported Windows release in March 2017 (Vista to Windows 10 and Server 2016), plus out-of-support Windows XP, Windows 8 and Server 2003, which got emergency patches in May 2017.

## Story

Server Message Block (SMB) is the Windows protocol for file and printer sharing; when a PC opens a shared folder it speaks SMB to the server, normally over TCP port 445. Version 1 dates from the 1980s, and in 2017 it was still enabled by default for compatibility, although Microsoft's Ned Pyle had published "Stop using SMB1" in September 2016.

On 14 March 2017 Microsoft released security bulletin MS17-010, rated Critical, fixing six SMBv1 vulnerabilities: five remote code execution bugs and one information disclosure bug. A month later, on 14 April, a group calling itself the Shadow Brokers published its fifth leak, "Lost in Translation": roughly 300 MB of hacking tools the leakers said were stolen from the US National Security Agency, including an exploit framework called FuzzBunch and SMB exploits named ETERNALBLUE, ETERNALROMANCE and others. Early reports called several of them zero-days; within a day it was clear the ones for supported Windows versions had already been fixed by MS17-010.

That should have been the end of it. Instead, on 12 May 2017 the WannaCry ransomware used ETERNALBLUE to spread itself across networks and the Internet, and on 27 June NotPetya, a destructive wiper disguised as ransomware, used it as one of its ways to move inside companies. The machines hit through ETERNALBLUE were unpatched, or ran out-of-support Windows versions that had no patch until the day after WannaCry.

## How it worked

Microsoft's bulletin describes the most severe of the bugs at the level a defender needs: they "could allow remote code execution if an attacker sends specially crafted messages to a Microsoft Server Message Block 1.0 (SMBv1) server", and the update fixes them "by correcting how SMBv1 handles specially crafted requests." NVD's records for CVE-2017-0143 to 0146 and 0148 say the same: remote attackers can execute arbitrary code via crafted packets. NVD assigns no CWE.

Published root-cause analyses, such as Check Point's, explain the bug class one level deeper. The SMB server lives in a Windows kernel driver, `srv.sys`. When it converted a list of file extended attributes from one structure format to another, it computed the size wrongly, which led to a **buffer overflow in the kernel's non-paged memory pool**; the exploit combined this with two other SMBv1 parsing bugs. Analyses also describe how the exploit arranged kernel memory to make the overflow reliable. That is as far as this library goes.

What matters for defence is the shape of the bug: a memory-corruption flaw, reachable over the network, before any login, in code that runs with kernel privileges, present on almost every Windows machine. A bug with that shape is **wormable**: malware that exploits it can copy itself from machine to machine with no human involved.

## Timeline

- 2016-09-16: Microsoft's Ned Pyle publishes "Stop using SMB1".
- 2017-01-16: US-CERT SMB best practices, after public reporting of a potential SMB vulnerability: disable SMBv1 and block SMB at the network boundary.
- 2017-03-14: Microsoft releases MS17-010 (KB4013389), rated Critical for all supported Windows releases.
- 2017-03-16: US-CERT urges administrators to apply MS17-010.
- 2017-04-14: The Shadow Brokers publish "Lost in Translation", including ETERNALBLUE and the FuzzBunch framework.
- 2017-04-15: Ars Technica updates its report: none of the leaked exploits are zero-days against supported Microsoft products.
- 2017-05-12: WannaCry spreads worldwide over SMBv1; a researcher activates its kill switch the same day.
- 2017-05-13: Microsoft releases patches for out-of-support Windows XP, Windows 8 and Windows Server 2003.
- 2017-06-27: NotPetya, delivered through the Ukrainian accounting software M.E.Doc, spreads with EternalBlue, EternalRomance and stolen credentials.
- 2017-10-27: The UK National Audit Office publishes its investigation of WannaCry and the NHS.
- 2018-02-15: The White House states that the Russian military launched NotPetya.

## Impact

The US-CERT alert cites reports of tens of thousands of WannaCry infections in over 150 countries within hours, with a ransom demand of about USD 300 in bitcoin. In England, the National Audit Office found at least 81 of 236 NHS trusts were affected, plus 603 primary care and other NHS organisations including 595 GP practices. NHS England identified 6,912 cancelled appointments and estimated over 19,000 in total. The NAO concluded the attack was relatively unsophisticated and could have been prevented by basic IT security practice.

NotPetya was far more destructive. Kaspersky showed its "installation ID" was random data, so victims could not recover files even by paying: it was a wiper. Wired reports a White House assessment of more than USD 10 billion in total damages, with company figures such as USD 870 million at Merck, USD 400 million at FedEx through TNT Express and USD 250 to 300 million at Maersk (its chairman's estimate).

## Fix

MS17-010 is the fix: install the per-version update listed in the bulletin (KB4013389 is the overview). For Windows XP, Windows 8 and Server 2003, which were out of support, Microsoft took the unusual step of shipping patches on 13 May 2017, the day after WannaCry.

The second fix is removing SMBv1 itself. Microsoft documents how to audit SMBv1 use, disable it on servers and clients, and remove the feature; Windows 10 from the Fall Creators Update and Windows Server 2019 onward no longer install it by default. Removing a legacy protocol removes every future bug in it too.

Network controls are the third layer. US-CERT advised blocking TCP 445 and the related NetBIOS ports (UDP 137 and 138, TCP 139) at the boundary, while warning that disabling or blocking SMB can break file access, so test before you block.

## Detection

Start with exposure: which machines run SMBv1, which lack MS17-010, and which accept port 445 from places they should not, especially from the Internet. Asset inventory matters most here: the NAO found the infected NHS organisations ran unpatched or unsupported Windows.

On the network, a worm looks like one host suddenly opening connections to port 445 on many addresses in its subnet and on random external addresses, which is exactly the pattern Mandiant documented for WannaCry. US-CERT and Mandiant published indicators of compromise, including the kill-switch domains, for hunting known samples. On Windows, enabling SMBv1 access auditing (event ID 3000) shows which clients still use the old protocol before you switch it off.

For NotPetya, US-CERT pointed beyond SMB: stolen credentials used with PsExec and WMIC, and systems running M.E.Doc, which should be treated as suspicious.

## Lessons

- Patch latency, not zero-days, caused the damage: the fix had been out for 59 days when WannaCry struck.
- A remote, pre-authentication bug in kernel code on every machine is wormable. Treat that shape as an emergency.
- Legacy protocols are attack surface. Removing SMBv1 removes this bug and every future one in the same code.
- Segment internal networks: workstations rarely need SMB to each other, and a flat network lets one infection become thousands.
- Patching is not enough when credentials can be stolen and reused, as NotPetya showed with PsExec and WMIC.
- Leaked offensive tools become everyone's tools. Assume a disclosed exploit will be weaponised within weeks.

## Sources

- [Microsoft Security Bulletin MS17-010 (Critical)](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010)
- [NVD: CVE-2017-0144](https://nvd.nist.gov/vuln/detail/CVE-2017-0144)
- [US-CERT (CISA): Microsoft SMBv1 Vulnerability](https://www.cisa.gov/news-events/alerts/2017/03/16/microsoft-smbv1-vulnerability)
- [US-CERT (CISA): SMB Security Best Practices](https://www.cisa.gov/news-events/alerts/2017/01/16/smb-security-best-practices)
- [Microsoft Learn: detect, enable and disable SMBv1, SMBv2 and SMBv3](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3)
- [Ned Pyle (Microsoft): Stop using SMB1](https://techcommunity.microsoft.com/blog/filecab/stop-using-smb1/425858)
- [Ars Technica: Shadow Brokers just dumped its most damaging release yet](https://arstechnica.com/information-technology/2017/04/nsa-leaking-shadow-brokers-just-dumped-its-most-damaging-release-yet/)
- [Check Point Research: EternalBlue, Everything There Is To Know](https://research.checkpoint.com/2017/eternalblue-everything-know/)
- [US-CERT (CISA) TA17-132A: Indicators Associated With WannaCry Ransomware](https://www.cisa.gov/news-events/alerts/2017/05/12/indicators-associated-wannacry-ransomware)
- [Mandiant: WannaCry Malware Profile](https://cloud.google.com/blog/topics/threat-intelligence/wannacry-malware-profile/)
- [UK National Audit Office: Investigation, WannaCry cyber attack and the NHS](https://www.nao.org.uk/reports/investigation-wannacry-cyber-attack-and-the-nhs/)
- [US-CERT (CISA) TA17-181A: Petya Ransomware](https://www.cisa.gov/news-events/alerts/2017/07/01/petya-ransomware)
- [Kaspersky: ExPetr/Petya/NotPetya is a Wiper, Not Ransomware](https://securelist.com/expetrpetyanotpetya-is-a-wiper-not-ransomware/78902/)
- [Wired (Andy Greenberg): The Untold Story of NotPetya](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/)
- [White House: Statement from the Press Secretary on NotPetya (15 February 2018)](https://trumpwhitehouse.archives.gov/briefings-statements/statement-press-secretary-25/)
