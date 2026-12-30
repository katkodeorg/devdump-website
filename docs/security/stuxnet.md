# Stuxnet

A Windows worm, found in 2010, built to reach engineering PCs that program Siemens controllers, quietly rewrite the controller logic of an industrial plant, change the speed of motors it drove, and hide all of it from the operators.

## Affected

Windows 2000 to 7 and Server 2003 to 2008 R2 for spread; Siemens Step 7, WinCC and S7 PLCs driving specific frequency converters as the target. Symantec counted about 100,000 infected hosts by late September 2010.

## Story

In June 2010 VirusBlokAda, an antivirus company in Belarus, reported malware that spread on USB drives through a previously unknown flaw in how Windows displays shortcut icons. Within weeks it was clear this was no ordinary worm. Siemens said it was investigating infections of its WinCC industrial software, US ICS-CERT (now part of CISA) issued an advisory, and Symantec, which named it W32.Stuxnet, began a months-long reverse-engineering effort.

The W32.Stuxnet Dossier by Nicolas Falliere, Liam O Murchu and Eric Chien laid out what they found: four Windows zero-days, drivers signed with two compromised certificates, a Windows rootkit and what they called "essentially a rootkit for PLCs": it hid its changes on programmable logic controllers, the small industrial computers that run motors, valves and pumps. Stuxnet fingerprinted one particular industrial configuration and changed PLC code only when it matched. Symantec concluded it targeted a specific industrial control system "likely in Iran", where most infections were found.

Industrial-control expert Ralph Langner went further, combining the code with plant design knowledge: the target was the uranium enrichment plant at Natanz, and the payloads were designed to damage centrifuges. Langner also stresses that the real outcome at the plant is unclear.

Stuxnet mattered because it crossed a line: software built to cause physical damage, delivered through ordinary IT weaknesses into a network meant to be isolated. No government or court document we rely on attributes it, so this case file names no author.

## How it worked

Stuxnet worked on three layers, which Langner describes as IT, control system and physical process.

**Spreading on Windows.** Symantec lists the routes: a crafted shortcut (.LNK) file on a USB drive ran code as soon as Explorer displayed its icon (CVE-2010-2568, fixed in MS10-046), a Print Spooler flaw let it write files onto machines that shared a printer (CVE-2010-2729, MS10-061), and it also used the older Server service bug MS08-067, network shares, WinCC database servers and infected Step 7 project files. Two further zero-days raised its privileges. Its drivers were signed with compromised certificates belonging to Realtek and JMicron, so Windows loaded them without complaint.

**Reaching the controllers.** Plant PCs that program PLCs are often not connected to anything. Symantec's reading is that network spread did the first steps and USB drives covered the last hop. Langner adds that contractors' laptops carried it between sites.

**Changing the process and hiding it.** On a PC running Step 7, Stuxnet replaced the library that passes code blocks between the engineering software and the PLC. That let it inject its own blocks and show the operator the original ones. It acted only on PLCs wired to dozens of frequency converters from two specific manufacturers, and then periodically pushed motor speeds outside their normal band. Langner found that, during an attack, it replayed 21 seconds of recorded sensor values in a loop, so control-room screens and alarm logic saw normal operation.

CWE-20 (improper input validation) is NVD's label for the Print Spooler bug; most of what made Stuxnet work was not one bug but trust: in signed drivers, in USB drives, in engineering software and in the values a PLC reports.

## Timeline

- 2008-11-20: A Trojan.Zlob variant is found using the shortcut (LNK) flaw later tied to Stuxnet (Symantec timeline).
- 2009-06: Earliest Stuxnet sample Symantec has seen; it does not yet use the LNK flaw or signed drivers.
- 2010-01-25: A Stuxnet driver is signed with a valid certificate belonging to Realtek Semiconductor.
- 2010-06-17: VirusBlokAda reports the malware (as RootkitTmphider) and its use of the shortcut flaw.
- 2010-07-16: Microsoft issues Security Advisory 2286198 for the shortcut flaw; VeriSign revokes the Realtek certificate.
- 2010-07-19: Siemens says it is investigating malware infecting WinCC SCADA systems; Symantec renames its detection W32.Stuxnet.
- 2010-07-22: VeriSign revokes a second certificate, from JMicron, used to sign a newer driver.
- 2010-08-02: Microsoft ships out-of-band bulletin MS10-046 for the Windows Shell shortcut vulnerability.
- 2010-08-06: Symantec reports that Stuxnet can inject and hide code on a PLC.
- 2010-09-14: Microsoft releases MS10-061 for the Print Spooler flaw, crediting researchers at Kaspersky Lab, Design and Test Lab and Symantec.
- 2010-09-30: Symantec presents at Virus Bulletin and publishes its comprehensive analysis.
- 2011-02: W32.Stuxnet Dossier version 1.4, with infection histories from 3,280 samples.
- 2013-11: Ralph Langner publishes To Kill a Centrifuge, describing two attack routines against Natanz.

## Impact

Symantec's monitoring of traffic to the command-and-control servers counted about 100,000 infected hosts by 29 September 2010, most of them in Iran. Infection histories recorded inside 3,280 samples traced the attack to five organisations, targeted between June 2009 and May 2010, from which about 12,000 infections descended. Siemens told ICS-CERT in July 2010 that four customers had been infected worldwide, with no impact on production.

The physical effect is harder to pin down. Langner notes that no information is available on how many controllers were infected, and that problems at Natanz in 2009 IAEA reports could in theory have had other causes. What forensic analysis does show is intent: code built to damage a specific industrial process while hiding from those running it.

The lasting impact was conceptual. Symantec called it the first threat to exploit four zero-days, compromise two certificates and inject and hide code in industrial control systems, and argued it showed that direct attacks on critical infrastructure were "not just theory or movie plotlines."

## Fix

**Windows.** MS10-046 (2 August 2010, out of band) corrected how Windows validates shortcut icon references; before it shipped, Microsoft's workarounds were to stop shortcuts from displaying icons, disable the WebClient service, and block .LNK and .PIF downloads at the gateway. MS10-061 (14 September 2010) fixed the Print Spooler permission check, and Microsoft acknowledged two further privilege-escalation flaws Symantec had reported. VeriSign revoked the Realtek and JMicron certificates.

**Siemens.** Siemens shipped a SIMATIC security update and pointed customers to a cleaning tool, and ICS-CERT told plant operators to consult their vendor before patching or scanning control systems. Langner points out that patching the ICS layer took far longer: a Step 7 issue Stuxnet abused got a CVE (CVE-2012-3015) two years later, and features it misused, such as overwriting the input process image, had no patch at all.

**Removable media.** ICS-CERT reminded operators to treat USB drives as an attack vector into control networks.

## Detection

Antivirus vendors found Stuxnet in mid-2010, but only after it had circulated for at least a year. Langner notes the earliest variant was not identified as malware until years later, because custom code that behaves normally on ordinary PCs produces no signature to match.

Once known, it was detectable on Windows through its files and its two drivers, which ICS-CERT listed, and Symantec tracked infections through traffic to its command servers. At the PLC level, the injected blocks were hidden from Step 7 on an infected engineering PC, so it follows that controller code has to be checked from a machine you trust. The deeper lesson in the analyses is that the process itself needs independent monitoring: if the only view of a centrifuge's speed comes through the compromised controller, the operator sees what the attacker chooses.

## Lessons

- An air gap is a policy, not a property. Laptops, contractors and USB drives cross it, so plan for media and people as the network.
- Code signing proves who held a key, not that the code is safe. Protect signing keys and revoke fast when one leaks.
- Displaying untrusted content must not execute it: an icon handler running code is the same bug class as any parser bug.
- Measure physical processes through channels the controller cannot forge, and compare them with what the controller reports.
- Control systems need change control and integrity checks for controller code, and an ICS vendor culture that patches design flaws too.

## Sources

- [Falliere, O Murchu and Chien, W32.Stuxnet Dossier v1.4 (Symantec)](https://docs.broadcom.com/doc/security-response-w32-stuxnet-dossier-11-en)
- [Ralph Langner, To Kill a Centrifuge (2013, archived)](https://web.archive.org/web/20201223151646/https://www.langner.com/wp-content/uploads/2017/03/to-kill-a-centrifuge.pdf)
- [Microsoft Security Bulletin MS10-046: Windows Shell shortcut vulnerability](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-046)
- [Microsoft Security Bulletin MS10-061: Print Spooler Service vulnerability](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-061)
- [CISA (ICS-CERT) ICSA-10-201-01C: USB Malware Targeting Siemens Control Software](https://www.cisa.gov/news-events/ics-advisories/icsa-10-201-01c)
- [NVD: CVE-2010-2568](https://nvd.nist.gov/vuln/detail/CVE-2010-2568)
- [NVD: CVE-2010-2729](https://nvd.nist.gov/vuln/detail/CVE-2010-2729)
