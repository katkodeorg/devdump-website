# Barracuda ESG zero-day (CVE-2023-2868)

An email security appliance passed filenames from inside TAR attachments into a Perl shell command, so merely receiving an email ran attacker commands. Backdoors survived patching, and Barracuda told customers to replace the hardware.

## Affected

Barracuda Email Security Gateway, appliance form factor only, versions 5.1.3.001 to 9.2.0.006. Barracuda's SaaS email products were not affected.

## Story

The Barracuda Email Security Gateway (ESG) is an appliance that sits in front of an organisation's mail server and screens incoming email for spam and malware. On 18 May 2023 Barracuda was alerted to anomalous traffic coming from ESG appliances and brought in Mandiant. The next day it identified the cause, a command injection in the module that screens attachments, and on 20 May it pushed a patch to every ESG appliance worldwide, followed by a containment script on 21 May.

The investigation showed the bug had been a zero-day for a long time. Barracuda's earliest evidence of exploitation was October 2022, and Mandiant traced the first malicious emails to 10 October 2022, from an actor it tracks as UNC4841. Malware giving persistent backdoor access, and in some cases evidence of data exfiltration, was found on a subset of appliances.

Then came an unusual step. On 6 June 2023 Barracuda told customers that compromised appliances "must be immediately replaced regardless of patch version level", and offered replacements at no cost. Krebs on Security quoted Barracuda's statement that about 5% of active ESG appliances worldwide had shown indicators of compromise as of 8 June, and that malware activity continued on some of them despite additional patches. On 23 August 2023 the FBI went further, saying it considered all affected ESG appliances compromised, that Barracuda's patches were ineffective against the actors already inside, and that the appliances should be isolated and replaced. The FBI attributed the activity to "suspected PRC cyber actors".

## How it worked

The appliance unpacked email attachments to scan their contents. NVD and Barracuda describe the root cause as "incomplete input validation of a user-supplied .tar file as it pertains to the names of the files contained within the archive": a filename could be formatted so that it ran "a system command through Perl's qx operator with the privileges of the Email Security Gateway product".

In Perl, `qx{...}` (like backticks) runs its contents through a shell and returns the output. Mandiant published the vulnerable line, which extracted a member of the archive by name: `qx{$tarexec -O -xf $tempdir/parts/$part '$f'};`. The variable `$f` holds a filename taken from inside the TAR. Single quotes protect a value only if the value cannot contain a single quote itself, and nothing stopped that, so a crafted filename could break out of the quotes and run a command. This is **command injection** (CWE-77).

Two details made it severe:

- **No user interaction.** The bug sat in the scanning step, so the FBI noted the emails only had to be received by the appliance. Nobody had to open anything.
- **Extensions did not matter.** Mandiant saw early attachments named `.tar` and later ones named `.jpg` or `.dat`; they were still TAR files, and the payload was in a member's name, not its content.

Once in, the actor installed backdoors that hid inside legitimate appliance components, such as the SMTP daemon and the appliance's configuration database, which is why patching the bug did not remove them.

## Timeline

- 2022-10-10: Earliest malicious emails exploiting CVE-2023-2868 that Mandiant identified, sent by the actor it tracks as UNC4841.
- 2022-11: Mandiant's campaign timeline shows an initial surge of exploitation in early November 2022.
- 2023-05-18: Barracuda is alerted to anomalous traffic from ESG appliances and engages Mandiant.
- 2023-05-19: Barracuda identifies the TAR filename command injection in the attachment-screening module.
- 2023-05-20: A security patch is applied to all ESG appliances worldwide; a containment script follows on 21 May.
- 2023-05-23: Barracuda announces the zero-day and that it was exploited; CISA adds it to the Known Exploited Vulnerabilities catalog on 26 May (NVD).
- 2023-06-06: Barracuda tells customers compromised appliances must be replaced regardless of patch level.
- 2023-06-15: Mandiant publishes its analysis of the campaign and its backdoors (SALTWATER, SEASPY, SEASIDE).
- 2023-07-28: CISA publishes malware analysis reports on the backdoors, including SUBMARINE, which lived in the appliance's SQL database.
- 2023-08-23: FBI FLASH: patched appliances remain at risk; all affected ESG appliances should be isolated and replaced.
- 2023-12-21: Barracuda patches a separate flaw in the Spreadsheet::ParseExcel library (CVE-2023-7102) that it says the same actor used against a limited number of ESGs.

## Impact

Barracuda said the bug gave unauthorized access to a subset of appliances, with persistent backdoors and, on some, data exfiltration; Mandiant later put the share at 5% of ESG appliances. The FBI said the actors' payloads enabled "persistent access, email scanning, credential harvesting, and data exfiltration", and that some used the appliance as an entry point to the rest of the victim's network.

Mandiant found victims in the public and private sectors worldwide, almost a third of them government agencies, and described the actor fighting remediation: between 22 and 24 May 2023 it made rapid changes to its malware at victims in at least 16 countries. The FBI said the actors used counter-forensic techniques, so scanning only the appliance itself could miss a compromise. The case is a reminder that an email security product sees every inbound message, which makes it a valuable foothold.

## Fix

Barracuda pushed patches to all appliances automatically on 20 and 21 May 2023, so most customers needed no action to close the bug itself. For appliances that had been compromised, patching was not enough: Barracuda's guidance from 6 June was to replace them, at no cost, and the FBI advised isolating and replacing every affected ESG and checking networks for connections to the published indicators.

After a compromise of this kind, treat credentials and keys that passed through or were stored on the appliance as exposed, because the backdoors could read mail and harvest credentials. On the engineering side, the lasting fix for this bug class is to never build a shell command from data: call the archive tool with an argument list, without a shell, or extract with a library.

## Detection

Barracuda first noticed the attack from anomalous traffic leaving the appliances, and affected customers were told through a notice in the ESG user interface. Barracuda and Mandiant published indicators of compromise and YARA rules, including hunting rules for the malicious TAR attachments.

Because the actor hid processes and cleaned up after itself, the FBI stressed looking beyond the box: scan network logs for connections to the listed indicators, and look for unusual outbound connections from the gateway and for lateral movement from the appliance into the internal network. CISA's malware analysis reports added detection rules for the backdoors.

## Lessons

- Filenames inside archives are attacker input. Never put them in a shell string; use an argument list or a library.
- Quoting is not escaping. A single-quoted value is safe only if it cannot contain a single quote.
- Security appliances parse hostile content by design. Sandbox the parsers and drop their privileges.
- A patch closes the door but does not evict an intruder. Plan for rebuild or replacement when a device's firmware may be backdoored.
- Log and alert on what edge devices send out, not only what reaches them; outbound anomalies exposed this campaign.

## Sources

- [Barracuda: Email Security Gateway Appliance (ESG) Vulnerability (advisory and updates)](https://www.barracuda.com/company/legal/esg-vulnerability)
- [NVD: CVE-2023-2868](https://nvd.nist.gov/vuln/detail/CVE-2023-2868)
- [Mandiant: Barracuda ESG zero-day vulnerability (CVE-2023-2868) exploited globally](https://cloud.google.com/blog/topics/threat-intelligence/barracuda-esg-exploited-globally)
- [Mandiant: Diving deep into UNC4841 operations following Barracuda ESG zero-day remediation](https://cloud.google.com/blog/topics/threat-intelligence/unc4841-post-barracuda-zero-day-remediation)
- [FBI FLASH: Suspected PRC cyber actors continue to globally exploit Barracuda ESG zero-day (23 Aug 2023)](https://www.ic3.gov/Media/News/2023/230823.pdf)
- [CISA: Malware analysis reports on Barracuda backdoors](https://www.cisa.gov/news-events/alerts/2023/07/28/cisa-releases-malware-analysis-reports-barracuda-backdoors)
- [Krebs on Security: Barracuda urges replacing, not patching, its email security gateways](https://krebsonsecurity.com/2023/06/barracuda-urges-replacing-not-patching-its-email-security-gateways/)
