# Pixel 9 zero-click chain: Dolby decoder to kernel

Project Zero built a zero-click Pixel 9 chain from two bugs: an integer overflow in the Dolby audio decoder, reached because Google Messages decodes incoming audio for transcription, and a driver use-after-free reachable from the decoder's sandbox.

## Affected

Google Pixel 9 (Dolby Unified Decoder in the mediacodec process, BigWave driver); the Dolby UDC bug (versions 4.5 to 4.13) also affected most other Android devices, and the decoder ships on other platforms.

## Story

AI features on phones changed what counts as zero-click attack surface. Natalie Silvanovich of Google Project Zero explains that Google Messages now transcribes incoming SMS and RCS audio attachments automatically, so audio decoders run on attacker-supplied files before the user opens anything. On the Pixel 9 a second process also decodes incoming audio, apparently to make messages searchable.

During a one-week team hackathon, Ivan Fratric found CVE-2025-54957 in the Dolby Unified Decoder (UDC), a closed library for Dolby Digital Plus audio that OEMs build into their devices, in under two days. Seth Jenkins then looked for kernel drivers reachable from the decoder's sandbox and found CVE-2025-36934 in the `/dev/bigwave` driver in under a day. To answer doubts about whether such bugs were exploitable, Project Zero wrote a working chain and published it in three parts in January 2026.

Part 3 is about the slow fix. Project Zero reported the Dolby bug on 26 June 2025 and disclosed it on 15 October 2025. Samsung patched first, on 12 November 2025, 139 days after the report; Project Zero says Pixel shipped its fix on 5 January 2026, 54 days later. Google's Pixel bulletin dated December 2025 lists both CVEs, so the dates in the two sources differ.

## How it worked

**Step 1: the decoder (CVE-2025-54957).** Dolby Digital Plus audio can carry metadata in a format called EMDF. The specification sets no limit on an EMDF payload's size field. NVD's description: when this data is processed, "the length calculation for a write can overflow due to an integer wraparound", so the allocated buffer is too small and the bounds check on the following write is ineffective: an **out-of-bounds write** (CWE-190). Because the decoder runs on any incoming audio attachment, a crafted file gives code execution in the `mediacodec` process with no user action. Part 1 explains how the exploit turned this into reliable code execution; that detail stays there.

**Step 2: out of the sandbox (CVE-2025-36934).** `mediacodec` is meant to be a constrained (sandboxed) SELinux context, yet it could open `/dev/bigwave`, a driver for a Pixel video hardware block. NVD describes the bug as a possible **use-after-free due to a race condition** in the driver's worker thread (CWE-362). Part 2 shows this gave kernel memory writes and then full kernel privileges.

Only two software defects were needed to go from an incoming message to the kernel. Project Zero also found that two defences were weaker than documented: the decoder process on the Pixel 9 had no seccomp system-call filter, although AOSP defines one, and kernel address randomization (kASLR) was ineffective on Pixel because of a problem known since 2016.

## Timeline

- 2025-06-20: Project Zero reports the BigWave driver use-after-free to Pixel; it is rated Moderate.
- 2025-06-26: Project Zero reports the Dolby UDC integer overflow to Dolby.
- 2025-09-18: First binary fixes for the UDC bug are pushed to ChromeOS; the same day Pixel raises the BigWave bug to High.
- 2025-09-19: Project Zero shares the BigWave bug publicly after 90 days, still unfixed on Pixel.
- 2025-10-08: Per Project Zero, Pixel receives Dolby's binary patches.
- 2025-10-15: Project Zero discloses CVE-2025-54957 publicly after 30 days of patch adoption time.
- 2025-11-12: Samsung becomes the first mobile vendor to patch the Dolby bug.
- 2025-12-02: Google's Pixel Update Bulletin for December 2025 is published, listing both CVEs.
- 2026-01-05: Per Project Zero, Pixel ships the Dolby fix (the BigWave fix follows on 6 January); the Android Security Bulletin for January 2026 carries the Dolby fix to other Android devices.
- 2026-01-14: Project Zero publishes its three-part write-up of the Pixel 9 chain.

## Impact

This was research, not an attack seen in the wild: Project Zero built the chain to show what attackers could do. With it, an attacker who can send a message could gain kernel privileges on a Pixel 9 with no interaction.

The Dolby bug reached further. Project Zero says it is likely in the zero-click attack surface of most Android devices in use, and the UDC also ships on iOS, Windows and media devices. On Mac and iPhone it could not exploit the bug, because Apple compiled the decoder with `-fbounds-safety`, which adds bounds checks.

Project Zero estimates the exploits took about eight person-weeks for the decoder and three weeks for a basic driver proof of concept, and argues a well-resourced attacker could find such a pair in person-weeks. Google's threat intelligence group has seen 16 Android driver vulnerabilities used in the wild since 2023.

## Fix

- Install the Pixel security update; Project Zero says Pixel shipped the Dolby fix on 5 January 2026 and the BigWave fix on 6 January 2026; the Pixel Update Bulletin dated 2 December 2025 already lists both CVEs, so the sources disagree on timing. Other Android devices get the Dolby fix through their vendor, listed in the January 2026 Android Security Bulletin as Critical.
- Dolby fixed the UDC; NVD lists versions 4.5 through 4.13 as affected.

Project Zero's structural recommendations: remove rarely used decoders, such as Dolby formats that phones cannot even encode, from the zero-click path; enforce and regularly test the seccomp policy for decoder processes; narrow which drivers sandboxed processes can open; restore effective kASLR; enable memory tagging (MTE, on Pixel 8 and later only in Advanced Protection mode) more widely; and rate bugs in zero-click entry points and sandbox escapes so at least one link in a chain is fixed fast. Android has since said such bugs will be rated Critical.

## Detection

There is little for end users or defenders to detect: the attack arrives as an ordinary audio message and runs inside system processes. Defence is about exposure and patch level: check that Pixel devices are at the 2025-12-05 patch level or later, which the December 2025 Pixel bulletin says covers both CVEs (Project Zero dates the Pixel fixes to January 2026, so a 2026-01 patch level is the safer target), and that other phones are at the 2026-01-05 Android patch level for the Dolby fix, and use managed-device reporting to find phones that are behind.

For platform teams, Project Zero's lesson is to audit the attack surface itself: map which code runs on incoming messages with no user action, and which drivers each sandboxed process can reach. Its DriverCartographer tool was built to answer the second question.

## Lessons

- New features that process content automatically, like AI transcription, quietly move parsers into the zero-click surface. Review attack surface whenever a feature changes.
- Size calculations on attacker-controlled lengths must check for overflow before allocating; a spec with no size limit is a warning.
- A sandbox is defined by what it can reach. A decoder process should not be able to open a hardware driver it does not need.
- Verify that mitigations are actually on in each release: a missing seccomp policy and ineffective kASLR each saved the attackers weeks.
- Binary-only components in the supply chain slow fixes. Plan how a third-party codec fix reaches every device.

## Sources

- [Project Zero: A 0-click exploit chain for the Pixel 9, Part 1: Decoding Dolby](https://projectzero.google/2026/01/pixel-0-click-part-1.html)
- [Project Zero: Part 2, Cracking the sandbox with a Big Wave](https://projectzero.google/2026/01/pixel-0-click-part-2.html)
- [Project Zero: Part 3, Where do we go from here?](https://projectzero.google/2026/01/pixel-0-click-part-3.html)
- [Android: Pixel Update Bulletin, December 2025](https://source.android.com/docs/security/bulletin/pixel/2025-12-01)
- [Android Security Bulletin, January 2026](https://source.android.com/docs/security/bulletin/2026/2026-01-01)
- [NVD: CVE-2025-54957 (Dolby UDC)](https://nvd.nist.gov/vuln/detail/CVE-2025-54957)
- [NVD: CVE-2025-36934 (BigWave driver)](https://nvd.nist.gov/vuln/detail/CVE-2025-36934)
