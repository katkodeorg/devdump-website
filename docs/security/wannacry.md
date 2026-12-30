# WannaCry ransomware worm

In May 2017 a ransomware worm used a leaked SMBv1 exploit to spread across networks and the Internet, hitting over 150 countries and a third of English NHS trusts, until a researcher triggered its kill switch.

## Affected

Windows machines reachable on TCP port 445 that lacked the March 2017 MS17-010 patch, including out-of-support Windows XP and Server 2003; victims included at least 81 of 236 NHS trusts in England.

## Story

On the morning of Friday 12 May 2017 a new ransomware variant, called WannaCry, WCry or Wanna Decryptor, began spreading with unusual speed. US-CERT's alert records initial reports from around 4:00 AM EDT and open-source reports of tens of thousands of infections in over 150 countries within hours. Cisco Talos saw scanning of its Internet-facing honeypots rise shortly before 9:00 UTC, and Kaspersky counted more than 45,000 attacks in 74 countries in the first hours.

What made WannaCry different from ordinary ransomware was that it did not need anyone to open an attachment. Mandiant describes it as self-propagating ransomware with two parts: a ransomware component and a propagation component built on **EternalBlue**, the SMB exploit the Shadow Brokers had leaked on 14 April 2017. Microsoft had fixed the underlying bugs in bulletin MS17-010 on 14 March, 59 days earlier. Every machine the worm reached through EternalBlue was one that had not installed that patch, or ran a Windows version that had no patch at all.

In England the National Audit Office (NAO) called it the largest cyber attack to affect the NHS. It would have been worse without a quirk in the code: before doing anything, the malware checked a hard-coded web domain and quit if the domain answered. A security researcher registered that domain on 12 May, activating what became known as the kill switch. In December 2017 the United States and the United Kingdom publicly attributed the attack to North Korea.

## How it worked

Mandiant's profile and US-CERT's analysis describe the same sequence.

1. **Kill-switch check.** The dropper first tries to connect to a hard-coded URI. If the connection succeeds, it terminates. If it fails, it carries on.
2. **Persistence and spreading.** It installs itself as a service and starts its spreader. One thread enumerates the machine's network adapters and tries every address in its local subnets on TCP port 445, the port used by **SMB** (Server Message Block, Windows file sharing). A second set of 128 threads tries random Internet addresses on the same port.
3. **Exploitation.** For each SMB server that answers, it tries the MS17-010 vulnerability. Talos found that WannaCry uses ETERNALBLUE for the initial exploitation and then implants **DOUBLEPULSAR**, a backdoor from the same leak, to install the malware; if DOUBLEPULSAR is already there, it uses it directly. This is the worm loop: each new victim starts scanning too.
4. **Encryption.** The ransomware component encrypts files, appends `.WCRY`, drops a decryptor tool and a ransom note, demands USD 300 or 600 in bitcoin, and uses Tor for command and control.

The exploited bug itself is covered in the EternalBlue case file: a pre-authentication memory-corruption flaw in the Windows kernel's SMBv1 server. Two details matter for defenders. Kaspersky points out that patching removes the worm's way in but does not stop the ransomware component if it arrives some other way. And Mandiant warns that a proxy which stops the malware from reaching the kill-switch domain can cause encryption on a machine that would otherwise have been spared.

## Timeline

- 2017-03-14: Microsoft releases the MS17-010 security update for the SMBv1 vulnerabilities.
- 2017-04-14: The Shadow Brokers release the EternalBlue exploit, which WannaCry later reuses.
- 2017-05-12: WannaCry spreads worldwide; US-CERT notes first reports around 4:00 AM EDT. A researcher activates the kill switch the same day.
- 2017-05-13: Microsoft releases patches for out-of-support Windows XP, Windows 8 and Windows Server 2003.
- 2017-05-13: NHS staff work over the weekend of 13 to 14 May to prevent a fresh wave of infections on Monday 15 May.
- 2017-05-23: Mandiant publishes its WannaCry malware profile.
- 2017-10-27: The National Audit Office publishes its investigation of WannaCry and the NHS.
- 2017-12-19: The White House attributes WannaCry to North Korea; the UK attributes it to the North Korean Lazarus Group, based on an NCSC assessment.
- 2018-06-07: US-CERT updates its WannaCry alert to reflect the US government's attribution to the North Korean government.

## Impact

US-CERT cited reports of tens of thousands of infections in over 150 countries within hours. The White House later said the malware rendered hundreds of thousands of computers useless in hospitals, schools, businesses and homes in over 150 countries; the UK government put it at 300,000 computers.

The NAO's audit of the NHS in England found at least 81 of 236 trusts affected, plus 603 primary care and other NHS organisations including 595 GP practices. NHS England identified 6,912 cancelled appointments and estimated over 19,000 in total, and five infected acute trusts had to divert patients to other emergency departments. The Department of Health, NHS England and the National Crime Agency said no NHS organisation paid the ransom. The NAO called it a relatively unsophisticated attack that basic IT security practice could have prevented.

## Fix

Install MS17-010. It had been available since 14 March 2017, and on 13 May Microsoft also shipped patches for Windows XP, Windows 8 and Windows Server 2003, which were out of support. Where the patch could not be applied, US-CERT advised disabling SMBv1 and blocking SMB at the network boundary (TCP 445, UDP 137 and 138, TCP 139), while warning that blocking SMB can break file access.

The NAO found that every infected NHS organisation had unpatched or unsupported Windows, and that managing Internet-facing firewalls would have protected them whether they had patched or not. Afterwards NHS England asked every board to confirm it had applied the NHS Digital alerts issued between March and May 2017.

For recovery, US-CERT and Talos both stress backups kept offline or separate from the network, and tested. US-CERT also asked defenders not to block the kill-switch domain, since reaching it is what stops the malware.

## Detection

Exposure comes first: find machines that lack MS17-010, still run SMBv1, or accept port 445 from places they should not. Asset inventory is what the NHS lacked; before 12 May the Department had no way to check whether local organisations had followed its patching alerts.

On the network, a worm looks like one host suddenly connecting to port 445 on every address in its subnet and on random external addresses, the pattern Mandiant documented. Lookups of the kill-switch domain are another signal: NHS Digital and NHS England used them to identify 92 more organisations between 15 May and mid-September, while noting some lookups came from security tooling.

US-CERT published indicators of compromise and YARA rules for the samples, Talos released Snort rules, and Mandiant listed host artefacts, including the commands the malware runs to delete Volume Shadow Copies so files cannot be restored locally.

## Lessons

- The patch was 59 days old when the worm struck. Measure and shorten your time to patch for critical, remotely reachable bugs.
- Never expose SMB to the Internet. Edge filtering alone would have protected many NHS organisations, patched or not.
- Flat internal networks let one infection reach every machine. Workstations rarely need SMB to each other.
- Out-of-support systems are unpatched systems. Know where your old Windows machines are and isolate or retire them.
- Ransomware is a recovery problem too: keep tested backups that the malware cannot reach.
- Malware analysis matters in real time. Reading the code found the kill switch that slowed the outbreak on day one.

## Sources

- [US-CERT (CISA) TA17-132A: Indicators Associated With WannaCry Ransomware](https://www.cisa.gov/news-events/alerts/2017/05/12/indicators-associated-wannacry-ransomware)
- [Mandiant: WannaCry Malware Profile](https://cloud.google.com/blog/topics/threat-intelligence/wannacry-malware-profile/)
- [Cisco Talos: Player 3 Has Entered the Game, Say Hello to WannaCry](https://blog.talosintelligence.com/wannacry/)
- [Kaspersky: WannaCry ransomware used in widespread attacks all over the world](https://securelist.com/wannacry-ransomware-used-in-widespread-attacks-all-over-the-world/78351/)
- [UK National Audit Office: Investigation, WannaCry cyber attack and the NHS](https://www.nao.org.uk/reports/investigation-wannacry-cyber-attack-and-the-nhs/)
- [White House: Press briefing on the attribution of WannaCry to North Korea (19 December 2017)](https://trumpwhitehouse.archives.gov/briefings-statements/press-briefing-on-the-attribution-of-the-wannacry-malware-attack-to-north-korea-121917/)
- [UK Foreign Office: Minister condemns North Korean actor for WannaCry attacks](https://www.gov.uk/government/news/foreign-office-minister-condemns-north-korean-actor-for-wannacry-attacks)
