# Sony Pictures Entertainment hack (2014)

In November 2014 attackers calling themselves Guardians of Peace wiped thousands of Sony Pictures computers and leaked films and internal data. An FBI affidavit traces the way in to spear phishing two months earlier and ties the attack to North Korean hackers.

## Affected

Sony Pictures Entertainment's corporate network worldwide: Windows workstations and servers, some Unix and Linux machines, its Twitter accounts, and the personal data of its employees.

## Story

On Monday 24 November 2014 Sony Pictures Entertainment (SPE) employees logging in saw a pop-up headed "Hacked By #GOP", a group later known as Guardians of Peace, threatening to release "all your internal data including your secrets and top secrets." According to the FBI affidavit later filed in court, the first workstation to report it was in the United Kingdom, followed by a call center in Latin America. To contain the spread, SPE disconnected between 7,500 and 8,000 workstations from the Internet. The same day about 21 SPE Twitter accounts were taken over.

Over the following weeks the attackers emailed threats to executives, posted links to stolen financial records and unreleased films such as a pre-release copy of *Annie*, and published batches of internal data. Their messages tied the attack to *The Interview*, an SPE comedy about a plot to kill North Korea's leader, scheduled for US release on 25 December. On 16 December a Pastebin post threatened the places where the film would be shown and invoked 11 September 2001.

On 19 December US-CERT issued alert TA14-353A on the destructive malware used against "a major entertainment company". Brian Krebs wrote on 23 December that many security experts and the US government now agreed North Korea was to blame. In June 2018 an FBI special agent's affidavit supported a criminal complaint in the Central District of California against North Korean programmer Park Jin Hyok. It alleges the same group, the one private researchers call the **Lazarus Group**, attacked SPE and later Bangladesh Bank.

## How it worked

No software vulnerability was needed. The affidavit and the US-CERT alert describe an intrusion built from social engineering, stolen or guessed credentials and purpose-built destructive tools.

**Initial access.** The targeting, the affidavit says, involved reconnaissance and spear-phishing messages starting in September 2014. Spear phishing is phishing tailored to the recipient. One email, sent on 25 September 2014 in the name of a real executive at a real business, carried a link to a file presented as an Adobe Flash advertising video that was actually an executable. Forensics later found SPE systems contacting one of the malware's hard-coded addresses between 26 September and 6 October.

**Reconnaissance inside.** The affidavit notes that one piece of malware had about 10,000 SPE hostnames hard-coded into it, and that five scripts were written specifically for SPE's Unix and Linux machines. That level of tailoring implies a long period of covert reconnaissance before the attack went loud.

**Spread over SMB.** US-CERT describes an SMB worm tool. SMB is the Windows file-sharing protocol on TCP 445. The worm spread through Windows shares with a brute-force authentication attack, guessing passwords; when a guess worked it copied itself to the new host and ran, and it reported successes to its controllers.

**Destruction.** A wiper overwrote the master file table, the index of where files sit on disk, and the master boot record, which the PC needs to start. Machines became unusable and, per the affidavit, a complete forensic reconstruction of the intrusion was not possible, though connection logs still showed when data was exfiltrated.

## Timeline

- 2014-09: Reconnaissance and spear phishing against SPE and people linked to The Interview begin, per the FBI affidavit.
- 2014-09-25: A spear-phishing email links to an executable disguised as a Flash video; beaconing follows from 26 September to 6 October.
- 2014-11-21: An email signed God'sApstls demands monetary compensation from SPE executives.
- 2014-11-24: "Hacked By #GOP" appears on SPE screens; 7,500 to 8,000 workstations are disconnected and about 21 Twitter accounts hijacked.
- 2014-12-16: A Pastebin post threatens places where The Interview will be shown.
- 2014-12-19: US-CERT publishes TA14-353A on the SMB worm tool and destructive malware.
- 2018-06-08: A criminal complaint against North Korean programmer Park Jin Hyok is filed, citing the SPE attack.

## Impact

The affidavit describes the damage: the attackers stole data, posted financial data and films online, rendered thousands of computer terminals inoperable and "disabled significant parts of SPE's computer systems." Leaked material included unreleased films and, as Wired reported at the time, employee salary lists, Social Security numbers and other personal information; the attackers claimed up to 100 terabytes.

The attack also escalated beyond IT. Threats against cinemas, and phishing aimed at AMC Theatres employees described in the affidavit, turned a corporate breach into a question about whether a film could be released. US-CERT's alert summarised the risk for any organisation hit by such tools: "loss of intellectual property and disruption of critical systems."

## Fix

There was no single patch; recovery meant rebuilding. Wired reported at the time that the hack showed why Sony had to shut down its entire infrastructure to re-architect and secure it. Wiped machines had to be reimaged, credentials reset across the estate, and stolen data treated as public.

US-CERT's alert pointed organisations to its guidance on handling destructive malware, which asks them to plan for preparation, detection and response to such an event, and to basic controls such as maintained antivirus and patching. The controls that would have mattered most here are architectural: strong unique credentials so SMB password guessing fails, restricted administrative shares, segmentation between workstations, and backups that a domain-wide wiper cannot reach.

## Detection

US-CERT published file hashes and network indicators for the SMB worm, implants and wipers so organisations could check whether the same tools were on their networks. Beyond indicators, the attack left behaviour that defenders can watch for at the concept level:

- Many failed SMB logins from one internal host against many others, the signature of share brute-forcing.
- Workstations beaconing on a schedule to unfamiliar external addresses, as SPE systems did in September and October.
- New services installed across many hosts in a short time, and remote copies of the same executable onto admin shares.
- Large outbound transfers from file servers.

The affidavit's reconstruction relied on email recovered from a disk image, server logs and beacon records, a reminder to keep logs somewhere a wiper cannot destroy.

## Lessons

- Destructive attackers often spend weeks inside first. Detecting reconnaissance and beaconing is the chance to stop the wipe.
- SMB password guessing works only if passwords are guessable and shares are reachable. Strong unique admin credentials and segmentation blunt it.
- Keep logs and backups out of reach of domain-wide tools, or a wiper also destroys the evidence and the recovery path.
- Attackers disguise executables as media files. Block executables from untrusted links and show real file extensions.
- Plan for business-level fallout of a breach, including leaked data, extortion and threats to partners, not only for IT recovery.

## Sources

- [US-CERT Alert TA14-353A: Targeted Destructive Malware](https://www.cisa.gov/news-events/alerts/2014/12/19/targeted-destructive-malware)
- [United States v. Park Jin Hyok: criminal complaint and FBI affidavit (C.D. Cal., June 2018)](https://www.justice.gov/opa/press-release/file/1092091/download)
- [Krebs on Security: The Case for N. Korea's Role in Sony Hack](https://krebsonsecurity.com/2014/12/the-case-for-n-koreas-role-in-sony-hack/)
- [Kim Zetter (Wired): Sony Got Hacked Hard: What We Know and Don't Know So Far](https://www.wired.com/2014/12/sony-hack-what-we-know/)
