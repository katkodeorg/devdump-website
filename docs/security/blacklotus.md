# BlackLotus UEFI bootkit

BlackLotus was the first bootkit found in the wild that defeated UEFI Secure Boot on fully patched Windows 11. It did so by bringing old, validly signed but vulnerable Windows boot managers that firmware still trusted, because they had not been revoked.

## Affected

Windows devices with UEFI Secure Boot on, including fully updated Windows 11 in early 2023 (KB5025885 says all such devices); installing it needs administrator rights or physical access first.

## Story

UEFI Secure Boot is meant to guarantee that a PC only starts boot software signed by a trusted key. A bootkit, malware that runs before the operating system, is exactly what it should stop. In January 2022 Microsoft fixed CVE-2022-21894, a Secure Boot bypass in Windows boot applications that became known as Baton Drop, and a public proof of concept appeared in August 2022.

From at least 6 October 2022 a bootkit called BlackLotus was advertised on hacking forums, priced at USD 5,000 according to ESET. On 1 March 2023 ESET researcher Martin Smolár published the first public analysis of samples found in the wild and confirmed the advertised claims: it ran on fully patched Windows 11 with Secure Boot on, by exploiting the year-old Baton Drop bug.

The patch had not been enough because the vulnerable boot managers were still validly signed and had not been added to the firmware's revocation list. BlackLotus simply carried its own copies. Revoking them was hard, because the same signing certificate covered the boot media and backups on huge numbers of machines. Microsoft issued a new CVE, CVE-2023-24932, in May 2023 and began a staged rollout of revocations that was still running years later.

## How it worked

Secure Boot works with signature databases stored in firmware. **db** lists the certificates and hashes allowed to boot; **dbx**, the forbidden list, lists what must never boot even if signed. At each stage the firmware or the boot manager checks the next binary against them. Windows boot applications such as `bootmgr.efi`, `winload.efi` and `hvloader.efi` also load a Secure Boot policy that controls which risky boot settings are allowed.

**The bug (CVE-2022-21894).** ESET's summary of the public write-up: affected Windows boot applications allowed a Boot Configuration Data (BCD) option, `truncatememory`, to remove the serialized Secure Boot policy from memory before the application loaded it. With the policy gone, other dangerous BCD options that turn off signature enforcement were accepted, which breaks Secure Boot. The CVE record lists CWE-863, incorrect authorization.

**Why the patch did not close it.** Microsoft's January 2022 update fixed the boot applications, but the old, vulnerable versions still carried a valid Microsoft signature and were not in dbx. An attacker with administrator rights could put an old copy on the EFI System Partition (ESP) and the firmware would run it. This is a downgrade, or bring-your-own-vulnerable-binary, attack.

**What BlackLotus did with it.** According to ESET and Microsoft, it used this to set up its own bootkit to load on every start, then turned off BitLocker, hypervisor-protected code integrity (HVCI) and Microsoft Defender Antivirus, and ran an HTTP downloader for command and control. Microsoft stresses that it is a persistence and defence-evasion tool, not an initial access method: the attacker must already have admin or physical access.

## Timeline

- 2022-01-11: Microsoft fixes CVE-2022-21894, a Secure Boot security feature bypass, in its January 2022 update.
- 2022-08: A public proof of concept for CVE-2022-21894 (Baton Drop) appears, per ESET.
- 2022-10-06: BlackLotus is advertised on underground forums from at least this date, priced at USD 5,000 per ESET.
- 2023-03-01: ESET publishes the first public analysis of in-the-wild BlackLotus samples working on fully patched Windows 11 with Secure Boot.
- 2023-04-11: Microsoft Incident Response publishes guidance for investigating BlackLotus infections.
- 2023-05-09: Microsoft publishes CVE-2023-24932 and KB5025885; the initial deployment phase starts with manual mitigations.
- 2023-07-11: Second deployment phase adds simplified steps to enable the mitigations.
- 2024-04-09: Evaluation phase adds further boot manager mitigations.
- 2024-07-09: Windows updates include the revocation mitigations, off by default; Microsoft asks customers to start applying them and updating media.

## Impact

ESET found only a small number of samples and could not identify how BlackLotus was distributed, but warned that crimeware groups could adopt it quickly until the vulnerable binaries were revoked. Once installed it ran before Windows on every start, could disable BitLocker, HVCI and Defender, and protected its own files on the ESP against removal, so the operating system's defences could not be trusted on an infected machine.

The bigger impact was on the Secure Boot ecosystem. ESET wrote that revoking widely used Windows boot binaries could make thousands of outdated systems, recovery images or backups unbootable, which is why revocation takes so long. Microsoft's KB5025885 lists the consequences of revoking: devices that fail firmware updates, BitLocker recovery prompts, VMware virtual machines that fail to boot, and old install media that stops working.

## Fix

Installing the January 2022 patch was necessary but not sufficient. The real fix, tracked as CVE-2023-24932, is revocation, delivered by Microsoft in phases from May 2023:

1. Install current Windows updates, which include the mitigations but leave them off by default.
2. Add the Windows UEFI CA 2023 certificate to db and switch to the boot manager signed with it.
3. Add the Windows Production PCA 2011 certificate to dbx, untrusting every older boot manager, and apply the Secure Version Number to block rollback.

Microsoft tells administrators to test one device per hardware class first, keep BitLocker recovery keys, and rebuild recovery and install media, because applied revocations cannot be undone while Secure Boot stays on. As a stopgap, Microsoft's April 2023 guidance suggests removing the Microsoft 3rd Party UEFI CA from Secure Boot where it is not needed, which blocks BlackLotus without fixing the bug. Because installation needs admin rights, least privilege is the first line of defence.

## Detection

Microsoft Incident Response found that, although the bootkit can turn off security tools, it leaves artifacts:

- Recently modified, locked files on the EFI System Partition with names the BlackLotus driver protects, and a leftover custom staging directory on the ESP.
- A registry change that disables HVCI.
- Defender operational log entries saying real-time protection stopped for an unknown reason, and service-stop events for the Defender service.
- Outbound connections from `winlogon.exe`, which normally makes none.
- New boot components in Measured Boot (TCG) logs, which record each boot stage in the TPM and can be compared across reboots.

Microsoft notes that each artifact alone is low fidelity and should be combined with others. An infected device should be isolated and rebuilt, reformatting both the OS and EFI partitions.

## Lessons

- Patching a signed component is not enough if the old signed version still verifies. Plan revocation and rollback protection when you design signing.
- Version numbers enforced by the verifier (like the boot manager SVN) stop downgrade attacks that signatures alone allow.
- Over-broad signing roots are hard to revoke. The more media and machines one certificate covers, the longer a bad binary stays trusted.
- Pre-boot malware defeats in-OS defences, so collect evidence the OS cannot fake, such as Measured Boot logs recorded by the TPM.
- Bootkits are a persistence tool. Least privilege and early detection stop the attacker before they ever reach the boot partition.

## Sources

- [ESET (Martin Smolár): BlackLotus UEFI bootkit, myth confirmed](https://www.welivesecurity.com/2023/03/01/blacklotus-uefi-bootkit-myth-confirmed/)
- [Microsoft Incident Response: Guidance for investigating attacks using CVE-2022-21894](https://www.microsoft.com/en-us/security/blog/2023/04/11/guidance-for-investigating-attacks-using-cve-2022-21894-the-blacklotus-campaign/)
- [Microsoft KB5025885: Managing the Windows Boot Manager revocations for CVE-2023-24932](https://support.microsoft.com/en-us/topic/kb5025885-how-to-manage-the-windows-boot-manager-revocations-for-secure-boot-changes-associated-with-cve-2023-24932-41a975df-beb2-40c1-99a3-b3ff139f832d)
- [NVD: CVE-2022-21894](https://nvd.nist.gov/vuln/detail/CVE-2022-21894)
- [NVD: CVE-2023-24932](https://nvd.nist.gov/vuln/detail/CVE-2023-24932)
- [Ars Technica: Stealthy UEFI malware bypassing Secure Boot enabled by unpatchable Windows flaw](https://arstechnica.com/information-technology/2023/03/unkillable-uefi-malware-bypassing-secure-boot-enabled-by-unpatchable-windows-flaw/)
