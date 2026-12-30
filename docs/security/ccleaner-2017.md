# CCleaner supply chain attack

Attackers inside Piriform's network slipped a backdoor into the build of CCleaner 5.33, so a validly signed official download reached 2.27 million PCs, and a second stage was sent to a few dozen machines at large tech and telecom firms.

## Affected

CCleaner 5.33.6162 and CCleaner Cloud 1.07.3191, the 32-bit Windows builds, distributed from 15 August to mid-September 2017; Avast counted 2.27 million affected installs.

## Story

CCleaner is a popular Windows clean-up tool made by Piriform, which the antivirus company Avast acquired on 18 July 2017. Talos, Cisco's threat research group, noted that CCleaner had passed 2 billion total downloads by November 2016.

On 13 September 2017, while beta testing a new exploit detection technology with customers, Talos saw its systems flag the installer for CCleaner 5.33, served from Piriform's own download servers and signed with Piriform's valid certificate. The security firm Morphisec had separately alerted Avast on 12 September. Talos and Avast published on 18 September.

The binary had been modified at build time: legitimate CCleaner code was patched to call a hidden payload before carrying on normally. Talos concluded that an attacker had probably compromised part of the development or build environment. Avast's later forensics confirmed it: the malware was introduced to Piriform's build server between 11 March and 4 July 2017, before Avast completed the purchase.

The case mattered because every trust signal was intact. The download came from the vendor, it carried a valid code signature, and it arrived through the update path security advice tells people to use. Within days, analysis of the attacker's server showed that the mass infection was only a filter for a short list of corporate targets.

## How it worked

This is a **build system compromise**: the attacker never needed a bug in CCleaner. They needed to be inside the company that builds it.

1. **Get into the vendor.** Avast found that attackers were on Piriform computers from March 2017 and installed a remote control platform, ShadowPad, on four of them on 12 April, with a keylogger recording what those machines typed.
2. **Change what the build produces.** Talos found that in the 32-bit binary a function from the C runtime start-up code had been modified to jump into injected code, which decrypted and loaded the payload and then let CCleaner run as usual. Because the change happened before signing, the official process signed it.
3. **Ship through the normal channel.** Version 5.33 went out on 15 August 2017 from the official servers. Free CCleaner has no auto-update, so many users downloaded it by hand, trusting the source.
4. **Collect and filter.** The first stage waited, required administrator rights, then sent basic system information to a command server: Avast lists the computer name, installed software and running processes.
5. **Select targets.** The server sent a second, more capable stage only to chosen machines. Avast's later investigation found it was delivered to 40 PCs at high-tech and telecom companies out of millions of infected devices.

The code signature proved only that the file came out of Piriform's pipeline. It could not prove the pipeline was clean.

## Timeline

- 2017-03-11: Start of the window in which, per Avast, the malware was introduced to Piriform's build server (it closes on 4 July).
- 2017-04-12: ShadowPad is installed on four Piriform computers, and a keylogger on them starts recording (Avast).
- 2017-07-18: Avast completes its acquisition of Piriform.
- 2017-08-15: CCleaner 5.33.6162 with the hidden payload is released on the official download servers.
- 2017-09-12: Morphisec notifies Avast of possible malware; CCleaner 5.34, which does not contain it, is released.
- 2017-09-13: Cisco Talos's exploit detection beta flags the signed CCleaner 5.33 installer.
- 2017-09-15: The command server is taken down in cooperation with US law enforcement; Talos registers the fallback domains.
- 2017-09-18: Talos and Avast disclose the compromise publicly.
- 2017-09: Avast reports server logs showing a second stage sent to 20 machines at 8 organisations in about three days of data.
- 2018-03: Avast reports ShadowPad on Piriform's network as the likely intended third stage, and 40 PCs that received the second stage.

## Impact

Avast put the number of affected installs at 2.27 million, between 15 August and 15 September 2017, and said in its first update after disclosure that 730,000 users were still on the bad version. It also corrected early press reports that 2 billion users were exposed: that was CCleaner's lifetime download count.

The mass infection was a filter. Server logs showed the second stage going to selected large technology and telecommunication companies in Japan, Taiwan, the UK, Germany and the US. Avast first counted 20 machines at 8 organisations in three days of logs, and later 40 PCs in total. Avast did not name the targets publicly but contacted them individually. No sample of a third stage delivered to customers was found.

## Fix

Piriform and Avast pushed CCleaner 5.33.6163, the same build with the backdoor removed, as an automatic update where they could. Free users had no auto-update and had to upgrade by hand. Avast later revoked the signing certificate used for 5.33 and recommended 5.35. The command server was taken down, which stopped further payload delivery.

Advice differed on cleanup. Talos said affected systems should be restored to a state before 15 August or reinstalled. Avast first said that was not needed for consumers, then said corporate users should decide under their own IT policies once the second stage was confirmed.

On Piriform's side, Avast migrated the build environment to its own infrastructure, replaced all the hardware and moved staff onto Avast's internal IT systems.

## Detection

The code signature was valid, so signature checks passed. What caught it was **behaviour**: Talos's exploit detection technology flagged the installer on customer endpoints, and Morphisec separately spotted it in the field.

Talos then used **DNS telemetry**. The backdoor's fallback domains, generated by an algorithm from the date, had never been registered, so any machine trying to resolve them was almost certainly infected. Lookups for the August domain jumped after 15 August, moved to the September domain on 1 September, and rose again when the main server was taken down.

For build owners, the lesson is that the compromise sat on build machines for months. Endpoint monitoring on build and signing hosts, and checking what a release contains against what source control says it should contain, are where this could have been caught earlier.

## Lessons

- A valid signature proves which pipeline produced a file, not that the pipeline was clean. Protect build and signing hosts like production.
- Separate signing from building, and require something independent to vouch for what is signed, such as a reproducible build.
- Mass infections can be a filter for a short target list. Treat any supply-chain hit as possibly targeted at you.
- Unregistered algorithm-generated domains make excellent tripwires: anyone resolving them is likely infected.
- Acquisitions inherit compromises. Assess an acquired company's build environment before trusting what it ships.

## Sources

- [Cisco Talos: CCleanup: A Vast Number of Machines at Risk (archived)](https://web.archive.org/web/2017/http://blog.talosintelligence.com/2017/09/avast-distributes-malware.html)
- [Avast: Update to the CCleaner 5.33.6162 security incident](https://blog.avast.com/update-to-the-ccleaner-5.33.6162-security-incident)
- [Avast: Progress on CCleaner investigation](https://blog.avast.com/progress-on-ccleaner-investigation)
- [Avast: New investigations into the CCleaner incident point to a possible third stage](https://blog.avast.com/new-investigations-in-ccleaner-incident-point-to-a-possible-third-stage-that-had-keylogger-capacities)
- [Wired: Software has a serious supply-chain security problem](https://www.wired.com/story/ccleaner-malware-supply-chain-software-security/)
