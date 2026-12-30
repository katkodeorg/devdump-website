# LogoFAIL

The image parsers that UEFI firmware uses to draw the boot logo were full of memory bugs. Where the logo can be replaced from the OS, a crafted image runs code during boot, before Secure Boot can help.

## Affected

UEFI firmware using image parsers from AMI, Insyde or Phoenix, on x86 and ARM; Binarly found vulnerable parsers in hundreds of models from Lenovo, Supermicro, MSI, HP, Acer, Dell, Fujitsu, Samsung and Intel.

## Story

Before an operating system starts, a PC's UEFI firmware initialises the hardware, often shows the maker's logo, and then hands over to the boot loader. The firmware code mostly comes from a few independent BIOS vendors (IBVs), AMI, Insyde and Phoenix, which device makers customise and ship.

Researchers at Binarly asked a simple question: those logo decoders for BMP, GIF, JPEG, PNG, PCX and TGA are old C code in the most privileged phase of boot, so has anyone tested them? They built an emulator-based fuzzing harness for every parser they found. The fuzzer found crashes within seconds, and some parsers crashed on valid images from the Internet. Binarly concluded the parsers had never been tested by the vendors.

Binarly named the set of bugs LogoFAIL and presented it at Black Hat Europe on 6 December 2023, the same day as a coordinated disclosure by CERT/CC (VU#811862) and the vendors. The three IBVs each took a CVE for their parsers: CVE-2023-39539 for AMI, CVE-2023-40238 for Insyde and CVE-2023-5058 for Phoenix. Binarly's demonstration ran its own code during boot on a Lenovo ThinkCentre M70s with Secure Boot and Intel Boot Guard enabled.

The idea was not new: Ars Technica notes that Rafal Wojtczuk and Alexander Tereshkin showed boot logo parsing bugs at Black Hat in 2009. What LogoFAIL showed was how widespread the problem still was across the firmware supply chain.

## How it worked

UEFI boot runs in phases. In the **DXE** (Driver Execution Environment) phase the firmware loads drivers, sets up most of the platform and, on many machines, decodes and displays a logo. Code here runs with full control of memory and devices, and Binarly notes that it is usually written in C with few or no exploit mitigations.

Normally the logo is stored in a firmware volume that is signed and covered by hardware verified boot such as Intel Boot Guard. But many makers let owners customise it: the firmware reads a logo from the **EFI System Partition** (ESP), the disk partition that holds boot loaders, guided by NVRAM variables, or a vendor tool flashes a firmware update with a new logo in an unsigned area. In those cases the image is attacker input that nothing verifies.

The parsers then trust fields in that image. Binarly's LogoFAIL blog post reports 29 unique crashes, 15 of which it considered exploitable with arbitrary code execution as a likely outcome, from out-of-bounds reads to heap overflows. Two examples it describes:

- Insyde's BMP parser (CVE-2023-40238): per NVD, an integer signedness error involving `PixelHeight` and `PixelWidth` in RLE4/RLE8 decoding lets crafted data be copied to a chosen address.
- AMI's PNG parser: the 32-bit buffer size derived from the image width can overflow, so the output buffer is allocated too small and decompression writes past it on the UEFI heap.

Running code in DXE happens after the firmware itself has been verified, so Secure Boot and Boot Guard have already said yes. CERT/CC lists what an attacker with admin rights could then do: disable Secure Boot, change the boot order, or run software that infects the OS.

## Timeline

- 2009: Rafal Wojtczuk and Alexander Tereshkin show boot logo parsing bugs in BIOS at Black Hat (Ars Technica).
- 2023: Binarly fuzzes the image parsers of AMI, Insyde and Phoenix firmware, finding crashes in almost every parser.
- 2023-12-06: Binarly presents LogoFAIL at Black Hat Europe; CERT/CC publishes VU#811862 and the vendors publish advisories.
- 2023-12-07: NVD publishes CVE-2023-40238 for the Insyde BMP decoder (BmpDecoderDxe) on certain Lenovo devices.

## Impact

Because the parsers come from the IBVs' shared code, the bugs spread to almost every device maker that used them. Binarly's scans found vulnerable parsers in hundreds of models from Lenovo, Supermicro, MSI, HP, Acer, Dell, Fujitsu, Samsung and Intel, on x86 and ARM. Every IBV had at least one exploitable bug, and the only clean parser Binarly found was Insyde's PNG decoder, which is based on open-source code.

Exploitability depended on the model. Binarly reports that Lenovo, Intel and Acer machines allowed logo customisation from the ESP with admin rights, while many Dell machines kept the logo inside the area Boot Guard covers and offered no customisation, so they were not directly exploitable. Code that runs in DXE can persist across OS reinstalls and disk replacement and stays out of sight of OS security tools, as Ars Technica explains.

## Fix

Install the firmware (BIOS/UEFI) update from your device maker. The IBVs fixed their parsers (Insyde, for example, in kernel 5.2 to 5.6 builds listed in CVE-2023-40238), and each OEM had to rebuild and ship firmware, so check the maker's advisory for your model; CERT/CC's VU#811862 collects vendor statements.

Where offered, disable boot logo customisation, and protect the ESP and firmware update tools, which need administrator rights. Platform designs that sign the logo and cover it with hardware verified boot remove the attack surface; Apple's Intel Macs and many Dell models did that.

## Detection

An attack leaves its trace on disk rather than in running OS code: an unexpected image file in the EFI System Partition, or NVRAM variables that point the firmware at a custom logo. Defenders can inventory ESP contents and firmware variables across a fleet and compare them with a known-good baseline, and scan firmware images for known vulnerable parser versions, which is how Binarly measured the spread.

Firmware measurements (TPM PCRs) and boot attestation help to spot changes to the boot path, although Binarly notes that a malicious logo does not modify signed firmware components, so integrity checks that only cover signed code will not see it.

## Lessons

- Every parser is attack surface, including one that only draws a logo. Fuzz it before it ships, especially in privileged code.
- Anything verified boot does not cover is untrusted input; signing the code is not enough if the code reads unsigned data.
- Check size arithmetic: width times height times bytes per pixel overflows, and signed values become huge when used as sizes.
- Shared reference code spreads bugs through a whole supply chain; track which vendor components your firmware contains.
- Do not offer customisation features in the boot path unless the input is signed or treated as hostile.

## Sources

- [Binarly: Finding LogoFAIL, the dangers of image parsing during system boot](https://www.binarly.io/blog/finding-logofail-the-dangers-of-image-parsing-during-system-boot)
- [CERT/CC VU#811862: Image files in UEFI can be abused to modify boot behavior](https://kb.cert.org/vuls/id/811862)
- [Insyde SA-2023053: LogoFAIL](https://www.insyde.com/security-pledge/SA-2023053)
- [NVD: CVE-2023-40238](https://nvd.nist.gov/vuln/detail/CVE-2023-40238)
- [Ars Technica: Just about every Windows and Linux device vulnerable to new LogoFAIL firmware attack](https://arstechnica.com/security/2023/12/just-about-every-windows-and-linux-device-vulnerable-to-new-logofail-firmware-attack/)
