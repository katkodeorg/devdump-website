# AirBorne: wormable bugs in Apple AirPlay

Oligo Security found 23 bugs in Apple's AirPlay protocol and the AirPlay SDK used by speakers, TVs and car systems. Two allowed zero-click, wormable code execution from the local network; third-party gear depends on vendor updates.

## Affected

macOS, iOS, iPadOS, tvOS and visionOS before the March 2025 updates; third-party devices on AirPlay audio SDK before 2.7.1 or video SDK before 3.6.0.126; CarPlay before Communication Plug-in R18.1.

## Story

AirPlay is Apple's protocol for streaming audio and video to another device on the same network: a Mac, an Apple TV, a smart speaker or a car's CarPlay screen. Third-party manufacturers build it in with Apple's AirPlay SDK.

Oligo Security started looking at AirPlay while scanning for open ports and noticing that most devices on its internal network had AirPlay's port 7000 open, with many protocol commands usable under default settings. Oligo reported 23 vulnerabilities to Apple, which issued 17 CVEs, sometimes grouping several bugs under one.

Apple shipped fixes in iOS 18.4, macOS Sequoia 15.4 and other releases on 31 March 2025, released fixed AirPlay audio and video SDKs to its MFi licensing program the same day, and released a fixed CarPlay Communication Plug-in on 4 April. Oligo then published its write-up under the name AirBorne, holding back technical details of most bugs until more users had updated.

Oligo cites Apple's figure of 2.35 billion active Apple devices, estimates tens of millions of third-party AirPlay audio devices, and notes CarPlay is available in more than 800 vehicle models. Not every one of those is exploitable, but the reach, plus the slow update path for embedded devices, is why the research drew attention.

## How it worked

AirPlay receivers listen on TCP port 7000 and speak a proprietary mix of HTTP and RTSP. Many commands carry their arguments as **plists**, Apple's serialized key-value format. Oligo found that much of the attack surface was in how receivers parse those arguments: several bugs were **type confusions**, where code assumed a plist was a dictionary without checking its type.

The two most serious, per Oligo:

- **CVE-2025-24252 (macOS), a use-after-free.** Apple describes it as letting an attacker on the local network corrupt process memory; NVD assigns CWE-416. Chained with **CVE-2025-24206**, a user interaction bypass, Oligo says it gives zero-click code execution on a Mac whose AirPlay receiver is on and set to accept from "Anyone on the same network" or "Everyone".
- **CVE-2025-24132 (AirPlay SDK), a stack-based buffer overflow.** Oligo says it allows zero-click code execution on speakers and receivers built with the SDK under all configurations, and under some conditions on CarPlay units, for example when the car's Wi-Fi hotspot uses a default or guessable password.

Oligo calls both **wormable**: a compromised device can attack other AirPlay receivers on any network it joins, with no human involved. Other bugs in the set, such as **CVE-2025-24271**, let an unauthenticated device on the network send AirPlay commands without pairing. Oligo withheld exploitation details; this library does the same.

## Timeline

- 2025-03-31: Apple releases iOS 18.4, macOS Sequoia 15.4 and other updates fixing AirPlay bugs reported by Oligo.
- 2025-03-31: Apple releases AirPlay audio SDK 2.7.1 and video SDK 3.6.0.126 to MFi Program members, fixing CVE-2025-24132.
- 2025-04-04: Apple releases CarPlay Communication Plug-in R18.1 Updates to the MFi Program.
- 2025-04-28: Apple adds CVE-2025-24252, credited to Uri Katz of Oligo Security, to the macOS Sequoia 15.4 security notes.
- 2025-04-29: NVD publishes the CVE-2025-24252 record (use-after-free, CWE-416).

## Impact

No exploitation in the wild was reported in the sources this case uses. The risk is the combination Oligo describes: zero-click, wormable code execution, on devices from Macs to speakers to cars, reachable by anyone on the same network.

Oligo's examples of outcomes include using a compromised speaker's or TV's microphone to listen to a meeting room, and on CarPlay, displaying images, playing audio, eavesdropping or tracking a vehicle. Other bugs in the set allow commands without pairing, local file reads, information disclosure through logs, and denial of service that could set up a man-in-the-middle attack.

The long tail matters most: Apple patches its own devices directly, but SDK fixes go to manufacturers through the MFi program, and each vendor must ship firmware.

## Fix

- **Apple devices:** install iOS and iPadOS 18.4, macOS Sequoia 15.4 (or Sonoma 14.7.5, Ventura 13.7.5), tvOS 18.4, visionOS 2.4 or later. NVD lists these as fixed for CVE-2025-24252.
- **Third-party AirPlay and CarPlay devices:** need firmware built on AirPlay audio SDK 2.7.1, video SDK 3.6.0.126 or CarPlay Communication Plug-in R18.1; Apple's note says to contact the vendor.
- **Configuration**, per Oligo: turn the AirPlay receiver off if not used; set "Allow AirPlay for" to Current User; restrict port 7000 with firewall rules to trusted devices.
- Oligo also urges organizations to tell employees to update personal AirPlay devices that join corporate networks.

## Detection

Detection is mostly inventory: find every device on the network listening for AirPlay on port 7000, including speakers, TVs and conference-room gear, and check its software or firmware version against the fixed releases. Devices that cannot be updated belong on a separate network segment.

On the network, AirPlay traffic to port 7000 from devices that should not be casting, and receivers crashing repeatedly (several of the bugs cause crashes), are worth investigating.

## Lessons

- A local network is not a trust boundary. Services that accept unauthenticated commands from "anyone on the network" are attack surface on every Wi-Fi the device joins.
- Check the type of parsed input before using it. Several AirBorne bugs were code assuming a plist was a dictionary.
- An SDK bug becomes as many patch problems as there are vendors. Ship SDK fixes with a plan for downstream firmware updates.
- Default settings decide exposure. Receivers that are off, or restricted to the current user, shrink the reachable code.
- Memory-safety bugs in network-facing parsers are what make a flaw wormable.

## Sources

- [Oligo Security: AirBorne, wormable zero-click RCE in Apple AirPlay](https://www.oligo.security/blog/airborne)
- [Apple: About the security content of macOS Sequoia 15.4](https://support.apple.com/en-us/122373)
- [Apple: About the security content of iOS 18.4 and iPadOS 18.4](https://support.apple.com/en-us/122371)
- [Apple: AirPlay audio SDK 2.7.1, AirPlay video SDK 3.6.0.126 and CarPlay Communication Plug-in R18.1](https://support.apple.com/en-us/122403)
- [NVD: CVE-2025-24252](https://nvd.nist.gov/vuln/detail/CVE-2025-24252)
