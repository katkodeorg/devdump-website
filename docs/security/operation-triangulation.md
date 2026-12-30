# Operation Triangulation: four zero-days and a hidden hardware feature

An invisible iMessage attachment silently ran a chain of four zero-days on iPhones, including staff phones at Kaspersky. Its last step used undocumented chip registers to get past Apple's hardware kernel memory protection.

## Affected

iPhones (and, per Ars Technica, other Apple devices sharing the bugs) running iOS up to 16.2, the version range the chain was built for; Kaspersky found infections going back to 2019.

## Story

Kaspersky's team noticed suspicious traffic from several iPhones on its own corporate Wi-Fi network for mobile devices. Because modern iPhones cannot be inspected from the inside, they made offline backups of the phones and analysed them with the open-source Mobile Verification Toolkit, which turned up traces of compromise. On 1 June 2023 Kaspersky published the first report and named the campaign Operation Triangulation. The oldest traces it found dated to 2019.

Apple patched the bugs over the following months, crediting Kaspersky researchers: an XNU kernel integer overflow in iOS 16.5.1 (21 June 2023) and a kernel state issue in iOS 16.6 (24 July 2023). Apple's notes say it was aware of reports that both may have been exploited against older iOS versions.

On 27 December 2023 Boris Larin, Leonid Bezvershenko and Georgy Kucherin presented the full chain at the 37th Chaos Communication Congress (37C3). Kaspersky called it the most sophisticated attack chain it had seen, and the open question was the last link: how the attackers knew about a hardware feature that Apple's firmware does not use.

Kaspersky's write-ups do not name who was behind the attack.

## How it worked

Kaspersky describes a **zero-click** chain: the target does nothing, and the iMessage attachment that starts it is never shown.

1. **Font parsing (CVE-2023-41990).** The attachment exploited a code execution bug in `ADJUST`, an undocumented, Apple-only TrueType font instruction that Kaspersky says had existed since the early 1990s. Apple's fix removed it.
2. **Kernel memory (CVE-2023-32434).** An integer overflow in the XNU kernel's memory-mapping system calls gave read and write access to the device's whole physical memory from user level. NVD classes it CWE-190.
3. **Hardware protection bypass (CVE-2023-38606).** Recent iPhones add a hardware-backed **Page Protection Layer (PPL)** so that even a kernel read/write bug cannot alter the most sensitive kernel memory, such as page tables. The exploit got past it through undocumented **memory-mapped I/O (MMIO) registers** (hardware control registers that appear as memory addresses) near the GPU coprocessor's, which the firmware never used. Kaspersky guesses they were a debugging or testing feature; using them allowed writes to physical memory that skipped the protection, guarded only by a check Kaspersky calls "security by obscurity".
4. **Safari (CVE-2023-32435)** was used in a second stage, after a validator script checked that the phone was a real target and not a research device.

Public analyses describe further exploitation techniques; this library stops at the bug classes. Apple's fix for the hardware step tells the kernel to refuse mappings of those register ranges.

## Timeline

- 2019: Oldest traces of infection that Kaspersky found on the devices it examined.
- 2023-06-01: Kaspersky discloses Operation Triangulation after spotting suspicious traffic from staff iPhones.
- 2023-06-21: Apple ships iOS 16.5.1, fixing the XNU integer overflow CVE-2023-32434, credited to Kaspersky.
- 2023-07-24: Apple ships iOS 16.6, fixing CVE-2023-38606, the kernel state issue behind the hardware protection bypass.
- 2023-10-23: Kaspersky describes the validator stages that check a device is not a research phone before installing the TriangleDB implant.
- 2023-12-27: Kaspersky researchers present the full four-zero-day chain at 37C3 and publish the hardware analysis.

## Impact

Kaspersky found that the final implant, which it called TriangleDB, ran with root privileges, collected system and user information and could run extra modules downloaded from the attackers' servers. It did not survive a reboot, but timelines showed devices could be reinfected. Ars Technica reports the campaign ran for at least four years and hit dozens if not thousands of iPhones, many belonging to Kaspersky employees.

The wider impact is on trust in hardware defences. PPL exists to contain exactly the kind of kernel read/write bug the chain used, and it was bypassed through a hardware feature that Kaspersky says the firmware does not use and that it could not find documented anywhere.

## Fix

Update. Per NVD and Apple, the four bugs are fixed in:

- CVE-2023-41990 (font): iOS 16.3 and iOS 15.7.8, with the `ADJUST` instruction removed.
- CVE-2023-32434 (kernel integer overflow): iOS 16.5.1 and iOS 15.7.7.
- CVE-2023-38606 (hardware protection bypass): iOS 16.6 and iOS 15.7.8. Kaspersky found Apple added the exploited MMIO ranges to the device tree list (`pmap-io-ranges`) that XNU checks before mapping physical addresses.
- CVE-2023-32435 (Safari WebKit): iOS 16.4 and iOS 15.7.7.

Macs, iPads and other Apple platforms got matching fixes.

## Detection

Kaspersky found it with network monitoring, then confirmed it with forensics on device backups, since an iPhone cannot be scanned from the inside.

- Make an offline backup and process it with the Mobile Verification Toolkit (MVT) to build a timeline of events.
- Kaspersky's most reliable indicator: data usage records for a deprecated process named `BackupAgent`, often right after `IMTransferAgent` downloads an attachment.
- Weaker indicators, meaningful together within minutes: changes to certain system preference files and unusual data usage by system services.

Kaspersky noted that migrating to a new phone carries the old phone's traces in the backup, with correct timestamps.

## Lessons

- Every parser that runs on incoming messages before the user acts is zero-click attack surface, including fonts and decades-old instructions nobody uses.
- Integer overflows in size or length arithmetic in kernel calls can become full memory access; validate before you compute.
- Hardware protections are only as strong as the least-known path to memory. Undocumented debug features left enabled in production silicon are a vulnerability.
- Security through obscurity fails eventually: the undocumented check guarding this hardware feature protected nothing once someone learned it.
- Network monitoring of your own devices can catch what endpoint tools cannot see; Kaspersky's first clue was traffic.

## Sources

- [Kaspersky Securelist: Operation Triangulation, iOS devices targeted with previously unknown malware](https://securelist.com/operation-triangulation/109842/)
- [Kaspersky Securelist: Operation Triangulation, the last (hardware) mystery](https://securelist.com/operation-triangulation-the-last-hardware-mystery/111669/)
- [Kaspersky Securelist: Triangulation validators, post-compromise activity and modules](https://securelist.com/triangulation-validators-modules/110847/)
- [Apple: About the security content of iOS 16.5.1](https://support.apple.com/en-us/HT213814)
- [Apple: About the security content of iOS 16.6 and iPadOS 16.6](https://support.apple.com/en-us/HT213841)
- [NVD: CVE-2023-38606](https://nvd.nist.gov/vuln/detail/CVE-2023-38606)
- [NVD: CVE-2023-32434](https://nvd.nist.gov/vuln/detail/CVE-2023-32434)
- [37C3 talk: Operation Triangulation, What You Get When Attack iPhones of Researchers](https://media.ccc.de/v/37c3-11859-operation_triangulation_what_you_get_when_attack_iphones_of_researchers)
- [Ars Technica: 4-year campaign backdoored iPhones using possibly the most advanced exploit ever](https://arstechnica.com/security/2023/12/exploit-used-in-mass-iphone-infection-campaign-targeted-secret-hardware-feature/)
