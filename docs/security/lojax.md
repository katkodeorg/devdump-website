# LoJax, the first UEFI rootkit found in the wild

In 2018 ESET found a malicious module written into a PC's UEFI firmware chip, which reinstalled a trojanised copy of LoJack anti-theft software at every boot, surviving OS reinstalls and even a new hard disk.

## Affected

Windows PCs whose firmware left SPI flash write protections off, or with pre-PCH Intel chipsets; found at a few government organisations in the Balkans and Central and Eastern Europe.

## Story

A PC's UEFI firmware (the modern BIOS) lives on a small SPI flash chip on the motherboard, separate from the disk. Code there runs before the operating system and survives anything done to the disk. Firmware rootkits had been shown at conferences, but none had been confirmed in a real attack.

The trail started with legitimate software. LoJack, formerly Computrace, is anti-theft software from Absolute Software that some laptop makers ship as a firmware module, so it can reinstall its Windows agent even after the disk is wiped. Researchers had described in 2014 how its agent's unauthenticated protocol and hard-coded server settings could be abused. In May 2018 Arbor Networks (NETSCOUT ASERT) reported trojanised LoJack agents whose built-in server addresses had been changed to domains it linked to Fancy Bear.

ESET followed this thread and found tools on victim machines to read, patch and rewrite the firmware chip, and in one case a firmware image with an added malicious module. ESET named the malware LoJax and presented it on 27 September 2018 at Microsoft's BlueHat conference as the first UEFI rootkit found in the wild. ESET attributes the campaign to the group it tracks as Sednit, also known as APT28, Sofacy, STRONTIUM and Fancy Bear, based on shared infrastructure and the group's other malware on the same systems; ESET notes that the US Department of Justice named this group as responsible for the 2016 DNC hack, while stressing that its Sednit label describes software and infrastructure it cannot authoritatively tie to a specific organisation.

## How it worked

LoJax copied Computrace's design. The userland part is an old LoJack *small agent*, `rpcnetp.exe`, with only its configuration changed so that it calls an attacker server. The firmware part makes sure that agent comes back.

To get into the firmware, the attackers used a legitimately signed kernel driver, `RwDrv.sys`, from the free RWEverything hardware utility, which gives access to low-level hardware registers. ESET found tools built on it that could read the firmware from the SPI flash chip and, on at least one system, write back an image with an added malicious DXE driver (named `SecDxe`).

Writing is only possible when the platform's protections allow it. On Intel chipsets they are set in the `BIOS_CNTL` register, and ESET explains that they are not on by default: the firmware must enable them. Platforms that relied on the `BLE` (lock enable) bit alone were open to a published bypass; the `SMM_BWP` bit, available from the Platform Controller Hub generation, closes it by allowing flash writes only from System Management Mode. ESET concludes the tool would have failed on a properly configured modern system, so the victim's firmware must have been misconfigured or its chipset old.

Once flashed, the module runs during every boot (in the DXE phase, before Windows) and drops the agent onto the Windows partition so it starts with the system. Secure Boot does not help: it checks code loaded from outside the flash chip, not the firmware's own contents.

## Timeline

- 2009: Early research describes how Computrace's firmware module drops its Windows agent (cited by ESET).
- 2014: Kaspersky Lab and Cubica Labs researchers present Absolute Backdoor Revisited at Black Hat USA; ESET notes the agent protocol has no authentication.
- 2018-05: Arbor Networks ASERT reports LoJack agents with malicious command servers linked to Fancy Bear.
- 2018-09-27: ESET presents LoJax at Microsoft BlueHat and publishes its white paper: the first UEFI rootkit found in the wild.
- 2018-10-09: ESET corrects its remediation advice: Secure Boot would not have stopped this rootkit; a hardware root of trust such as Boot Guard would.

## Impact

ESET found LoJax components at a few government organisations in the Balkans and Central and Eastern Europe, and confirmed at least one system where the malicious module had been written into the SPI flash. On the systems it examined ESET also found Sednit's other tools, such as the SedUploader and XAgent backdoors and the Xtunnel proxy.

The significance was less the number of victims than the proof. Firmware persistence survives an OS reinstall and a hard disk replacement, runs before any security software, and is rarely inspected. ESET called UEFI rootkits a real threat, "not merely an attractive conference topic".

## Fix

There was no single patch: LoJax relied on firmware that left the platform's write protections off or on old chipsets. ESET's guidance:

- keep UEFI firmware up to date and use systems with chipsets from the Platform Controller Hub generation onwards, where `SMM_BWP` closes the known race;
- firmware vendors must actually enable `BLE`, `SMM_BWP` and related protections; the open-source CHIPSEC framework can check whether a platform is configured correctly;
- prefer a hardware root of trust such as Intel Boot Guard (Haswell onwards), which would have refused to boot the modified firmware. Keep Secure Boot on as a baseline, although it does not protect against changes to the flash itself.

Remediation means reflashing the SPI flash with a clean image for that motherboard, or replacing the motherboard.

## Detection

OS-level tools do not see inside the flash chip, so detection needs a firmware scan: dump the firmware and look for modules that are not in the vendor's image, which is what ESET's UEFI Scanner and CHIPSEC-style integrity checks do. Comparing a dump with the vendor's published image or a known-good baseline reveals an added DXE driver.

On the OS side, ESET's trail began with things defenders can watch for: the `RwDrv.sys` hardware access driver being loaded on machines that have no reason to use it, copies of `rpcnetp.exe` that contact non-Absolute servers, and other indicators of the same group's tools.

## Lessons

- Platform protections only work if firmware turns them on. Audit firmware configuration, not just firmware versions.
- Legitimate tools with deep access, like anti-theft agents and signed hardware drivers, are attractive for attackers to repurpose.
- A protocol without authentication, even in trusted software, becomes a backdoor once someone changes where it phones home.
- Secure Boot verifies what the firmware loads; only a hardware root of trust verifies the firmware itself.
- Plan for firmware compromise in incident response: reinstalling the OS is not enough if the flash chip is untrusted.

## Sources

- [ESET: LoJax, first UEFI rootkit found in the wild, courtesy of the Sednit group](https://www.welivesecurity.com/2018/09/27/lojax-first-uefi-rootkit-found-wild-courtesy-sednit-group/)
- [ESET white paper: LoJax, first UEFI rootkit found in the wild](https://www.welivesecurity.com/wp-content/uploads/2018/09/ESET-LoJax.pdf)
- [NETSCOUT ASERT: LoJack becomes a double-agent](https://www.netscout.com/blog/asert/lojack-becomes-double-agent)
- [Kamlyuk, Belov and Sacco (Black Hat USA 2014): Absolute Backdoor Revisited](https://www.blackhat.com/docs/us-14/materials/us-14-Kamlyuk-Kamluk-Computrace-Backdoor-Revisited.pdf)
- [The Register: UEFI rootkit tied to APT28](https://www.theregister.com/2018/09/28/uefi_rootkit_apt28/)
