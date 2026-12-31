# macOS security for defenders

How Macs defend themselves and how defenders watch them: signing, Gatekeeper, notarization, XProtect, SIP, TCC, launchd persistence, unified logs, Endpoint Security, MDM, FileVault and real stealer cases.

Security · Core · 18 lessons · about 260 minutes · https://devdump.katkode.com/courses/macos-security

Why it matters: Tech companies run Mac fleets; corporate/IT security engineer ads; draft apple-platform-security repeated iOS material already taught.

Prerequisites: [OS security, privilege and isolation](https://devdump.katkode.com/courses/os-security-isolation.md)

## What you will learn

- Read codesign, spctl and syspolicy_check output, and explain what a signature, a Team ID and notarization prove
- Explain when Gatekeeper and XProtect run, and why pasted Terminal commands skip both
- Explain how SIP, the signed system volume and FileVault protect the OS and data, and how Shrootless bypassed SIP
- Describe TCC consent, and explain how CVE-2020-9934, powerdir and the XCSSET bypass worked and how Apple fixed them
- Find and triage launchd persistence and dylib injection risks with plists, codesign and the hardened runtime
- Use the unified log, Endpoint Security events and osquery tables to detect stealer and persistence activity
- Plan fleet controls with MDM, Automated Device Enrollment, PPPC and declarative management
- Investigate and respond to Atomic Stealer and 3CX-style compromises on Macs

## Lesson 1: How a Mac defends itself: the layers from boot to app

Picture one ordinary afternoon on a company Mac. Someone downloads `Notes-Setup.dmg` (a disk image file, the usual way that developers ship Mac apps) from a search ad. They open it, type their password into a dialog, and give the new app access to their Documents folder. Each of those steps passes a different macOS control. Each control answers a different question.

This course follows that path as a defender. For each control, you learn what it checks and what it does not check. You also see how real attackers avoided it, and what evidence each step leaves for you. From the prerequisite course, you know how a kernel, a reference monitor and a sandbox work. Here we apply that knowledge to the operating system that runs most tech-company laptops.

**The kernel.** macOS runs on XNU, part of Apple's open source Darwin operating system. Apple's [XNU repository](https://github.com/apple-oss-distributions/xnu) says that the name is an acronym for "X is Not Unix". The repository describes XNU as a hybrid of three parts:

- the **Mach** kernel from Carnegie Mellon University
- parts of **FreeBSD**
- **IOKit**, a C++ API for drivers

The same repository has a `security` directory for mandatory access check policy interfaces. These interfaces are the hooks that SIP (System Integrity Protection, lesson 6) and the sandbox use. They are the macOS version of the reference monitor idea.

**Mach-O** (Mach object) is the executable file format. Mach-O is the macOS counterpart of Linux's ELF (Executable and Linking Format).

**Animation: The questions macOS asks, in the order a download meets them**
1. A file arrives from the internet. Nothing has run yet. The first questions are about trust: who signed it, and has Apple scanned it?
2. XProtect checks the code against Apple's malware signatures at first launch. Apple calls Gatekeeper, notarization and XProtect its layers for preventing launch and blocking known malware.
3. Once running, the process is limited by how it was signed (hardened runtime) and by the sandbox, then must ask the user (TCC) before reading protected data.
4. Even as root it cannot rewrite the operating system: SIP and the signed system volume protect the OS itself.
5. Across all of it, defenders observe through Endpoint Security and the unified log, and set policy on every Mac through mobile device management (MDM). The rest of the course takes each box in turn.

Apple's [Platform Security guide](https://support.apple.com/guide/security/protecting-against-malware-sec469d47bd8/web) organizes malware defence in three layers:

1. **Prevent launch** of malware: the App Store, or Gatekeeper combined with notarization.
2. **Block** malware that reaches a Mac from running: Gatekeeper, notarization and XProtect.
3. **Remediate** malware that has run: XProtect.

Notice what is missing from that list. Nothing in the list stops a user from typing a command into Terminal. Nothing stops a user from giving their password to a convincing dialog. Most real Mac compromises of the last few years happened through those gaps. The gaps are also the reason that defenders need visibility (lessons 11 to 13) as well as prevention.

> **warn:** "Macs don't get viruses" is a myth that defenders still meet. Since 2023, sellers have offered information stealers such as Atomic Stealer (lesson 16) to criminals as a monthly service. Microsoft documented new campaigns that delivered these stealers to Macs in 2026. The built-in controls are strong. But they mostly decide what may *launch*, and social engineering goes around them.

> **key:** Each macOS control answers one question. When you investigate a Mac incident, ask which question the attacker never had to face:
> 
> - Was the code never quarantined?
> - Was the code signed and notarized?
> - Did the user approve a prompt?
> - Did the code run as a script rather than an app?

**Quiz:** A user pastes a command from a web page into Terminal. The command downloads and runs a shell script. Which layer of Apple's three-layer model did Apple design to stop this first step?
A. Prevent launch: Gatekeeper and notarization check the script before it runs
B. SIP, because the script runs as the user
C. TCC, because Terminal is a protected app
D. None of them directly: Apple built the three layers around apps and files, so a typed command skips the launch checks

*Answer:* D. None of them directly: Apple built the three layers around apps and files, so a typed command skips the launch checks. Gatekeeper and notarization evaluate apps and files that arrive with quarantine. A command that the user types is the user acting. Later layers (XProtect behaviour rules, TCC, logging) may still catch what the script does. For this reason, defenders need more than launch checks.

**Quiz:** Which statement about XNU is supported by Apple's own source repository?
A. It is a pure microkernel with every driver in user space
B. It combines Mach from Carnegie Mellon with FreeBSD components and the IOKit driver API
C. It is the Linux kernel with Apple patches
D. XNU stands for "Extended NeXT Unix"

*Answer:* B. It combines Mach from Carnegie Mellon with FreeBSD components and the IOKit driver API. Apple's XNU README describes a hybrid kernel: Mach plus FreeBSD components plus IOKit. The README also expands the acronym as "X is Not Unix".

## Lesson 2: Code signing: what a signature on a Mac proves

Start with a tiny program. On a Mac with Apple silicon, we compile a two-line C file and ask `codesign` what it sees. We never signed the program ourselves, but it already has a signature. Apple's [Big Sur release notes](https://developer.apple.com/documentation/macos-release-notes/macos-big-sur-11_0_1-universal-apps-release-notes) state that on Apple silicon "the operating system enforces that any executable must be signed before it's allowed to run". The notes add that "a simple ad-hoc signature is sufficient". The linker adds that ad hoc signature for you.

```
% cat hello.c
#include <stdio.h>
int main(void) { puts("hello from a toy app"); return 0; }
% clang -O2 -o hello hello.c && ./hello
hello from a toy app
% codesign -dv ./hello
Identifier=hello
Format=Mach-O thin (arm64)
CodeDirectory v=20400 size=382 flags=0x20002(adhoc,linker-signed) hashes=9+0 location=embedded
Signature=adhoc
Info.plist=not bound
TeamIdentifier=not set
Sealed Resources=none
Internal requirements=none
```
*Real output, macOS 26 on Apple silicon (we omit the Executable= path line). Signature=adhoc: the file has hashes but no certificate, so it has no identity.*

**What is inside a signature.** The core is the **Code Directory**: a list of hashes, one for each page of the executable. Here, `hashes=9+0` means nine page hashes and no special slots. The hash of the Code Directory itself is the **cdhash**, a fingerprint of exactly this code. A real signature then signs the Code Directory with a certificate. An **ad hoc** signature has the hashes but no certificate.

The kernel checks each page as it loads the page, so a change to one byte breaks the match. You will see the `kill` flag on real apps. The `codesign` manual says that this flag means code "will die when it becomes dynamically invalid".

**Animation: Page hashes in the Code Directory catch one changed byte**
1. Signing hashes every page of the executable and stores the list in the Code Directory. Hash values here are shortened, illustrative labels, not real SHA-256 output.
2. We overwrite one byte in page 4 of a copy. Its hash no longer matches the stored one; every other page still matches.
3. When the kernel maps the changed page it finds the mismatch and kills the process. In the real run below the tampered copy died with exit status 137 (128 + 9, SIGKILL).

**Predict:** We copy `hello`, use `dd` to overwrite one byte in the middle of the copy, and run the copy. What happens on Apple silicon?

*Answer:* `codesign --verify` reports `invalid signature (code or signature have been modified)`. Running the copy prints nothing. The shell reports exit status 137, which is 128 plus signal 9, SIGKILL. The kernel killed the process when the modified page failed its hash check. On Apple silicon, every native executable must carry a valid signature, even an ad hoc one.

```
% codesign -dvv "/Applications/Google Chrome.app"
Identifier=com.google.Chrome
Format=app bundle with Mach-O universal (x86_64 arm64)
CodeDirectory v=20500 size=765 flags=0x12a00(kill,restrict,library-validation,runtime) hashes=13+7 location=embedded
...
Authority=Developer ID Application: Google LLC (EQHXZ8M8AV)
Authority=Developer ID Certification Authority
Authority=Apple Root CA
...
Notarization Ticket=stapled
...
TeamIdentifier=EQHXZ8M8AV
...
% codesign -dvv /bin/ls
Identifier=com.apple.ls
...
Platform identifier=26
...
Authority=macOS Software Signing
Authority=Apple Code Signing Certification Authority
Authority=Apple Root CA
...
TeamIdentifier=not set
...
```
*Real output, trimmed with .... The output shows a third-party app signed with a Developer ID certificate, and an Apple platform binary.*

Read the **Authority** lines from the bottom up. They form a chain from Apple Root CA down to the signing certificate. Three kinds of signer matter to defenders:

- **Apple platform code** (`macOS Software Signing`, a `Platform identifier`, no Team ID): part of the OS.
- **Developer ID**: a certificate that Apple issues to a registered developer for distribution outside the App Store. Apple's guide says that the **Team ID** (here `EQHXZ8M8AV`) is a 10-character alphanumeric string tied to that developer account. The Team ID is the most useful single field to allow or block a vendor.
- **Ad hoc**: no identity at all, only integrity.

Apple's [guide](https://support.apple.com/guide/security/app-code-signing-process-sec3ad8e6e53/web) separates the two jobs. Code signing proves that the developer's software "hasn't been tampered with since the developer built and signed it". Notarization (lesson 4) proves that Apple scanned the software.

> **warn:** A valid signature says *who* built the code and that the code is unchanged. It does not say that the code is safe. Attackers sign malware with Developer ID certificates that they get under real or stolen identities. In the 3CX case (lesson 17), the vendor's own build system signed the trojanised app (an app with hidden malicious code).

**Quiz:** A binary shows `Signature=adhoc` and `TeamIdentifier=not set`. What can you conclude?
A. It was notarized by Apple
B. Its pages match the stored hashes, but no certificate ties it to any developer
C. It is an Apple platform binary
D. It cannot run on Apple silicon

*Answer:* B. Its pages match the stored hashes, but no certificate ties it to any developer. Ad hoc means integrity without identity. The Code Directory hashes exist, but no certificate signs anything. Apple silicon accepts ad hoc signatures for code that runs locally, so the binary can run. But the signature tells you nothing about who made the binary.

**Quiz:** You want an allowlist rule that keeps working when a vendor ships a new version of its app. Which field matches best?
A. The Team ID from the signing certificate
B. The cdhash
C. The file's SHA-256
D. The file name

*Answer:* A. The Team ID from the signing certificate. A cdhash or file hash changes with every build. The Team ID stays the same across all signed releases from that developer. For this reason, allowlisting tools such as Santa (lesson 12) and MDM policies support the Team ID.

## Lesson 3: Quarantine and Gatekeeper: the first-launch check

Gatekeeper is not a scanner that watches every file. Gatekeeper is a check at a specific moment, and a specific marker starts the check. Quinn "The Eskimo!", an Apple engineer in Developer Technical Support (DTS), explains the process in [Resolving Trusted Execution Problems](https://developer.apple.com/forums/thread/706442):

1. Safari downloads a zip archive and sets the `com.apple.quarantine` extended attribute (a piece of metadata stored alongside the file).
2. Archive Utility copies that marker to the files that it unpacks.
3. In Quinn's words, "running a quarantined app always invokes Gatekeeper".

The same post lists what does **not** quarantine: "Unix-y networking tools, like `curl` and `scp`, don't quarantine the files they download". Also, `tar` and `unzip` do not pass quarantine on to the files that they unpack.

```
% xattr -l Toy.app
com.apple.provenance:
% ditto Toy.app Downloaded-Toy.app
% xattr -w com.apple.quarantine "0083;6b046560;Safari;" Downloaded-Toy.app
% xattr -l Downloaded-Toy.app
com.apple.provenance:
com.apple.quarantine: 0083;6b046560;Safari;
% spctl --assess --type execute -vv Downloaded-Toy.app
Downloaded-Toy.app: rejected
% spctl --assess --type execute -vv "/Applications/Google Chrome.app"
/Applications/Google Chrome.app: accepted
source=Notarized Developer ID
origin=Developer ID Application: Google LLC (EQHXZ8M8AV)
```
*Real output on a toy app that we built in a scratch folder and never opened. We set the quarantine attribute by hand to imitate a browser download (Apple: not API; apps use quarantinePropertiesKey). spctl also rejects the unquarantined Toy.app. Quarantine decides whether Gatekeeper runs at launch.*

`spctl` asks the same policy engine that Gatekeeper uses. The manual page of `spctl` is titled "SecAssessment system policy security". SecAssessment is the system policy API that `spctl` drives. `spctl` **rejects** our ad hoc toy, because the toy has no Developer ID and no notarization. `spctl` **accepts** Chrome with `source=Notarized Developer ID`.

`syspolicy_check distribution` explains failures. Its manual says that it runs "the same checks on your app as macOS does when determining if your app can be executed":

```
% syspolicy_check distribution Toy.app
App has failed one or more pre-distribution checks.
Adhoc Signed App      Severity: Warning
Notary Ticket Missing Severity: Fatal
```

(real output, condensed). The `com.apple.provenance` attribute matches another line in Apple's [guide](https://support.apple.com/guide/security/gatekeeper-and-runtime-protection-sec5599b66df/web): Gatekeeper "also tracks the provenance of files written by downloaded software".

**Animation: One download, one first launch**
1. The browser saves the download and marks it with com.apple.quarantine (which app, when).
2. The user double-clicks the app. Because it is quarantined, the system invokes Gatekeeper before any of its code runs.
3. Gatekeeper checks the Developer ID signature, that the code is unaltered, and the notarization ticket (stapled, or looked up online), plus revocations.
4. All good: Gatekeeper still asks the user once, so a file posing as a document cannot run code silently.
5. A file fetched with curl has no quarantine. Opening it never reaches Gatekeeper at all. This is the gap paste-and-run attacks use.

**Overrides.** Apple's [developer news of 6 August 2024](https://developer.apple.com/news/?id=saqachfa) announced a change in macOS Sequoia (15): "users will no longer be able to Control-click to override Gatekeeper when opening software that isn't signed correctly or notarized". Instead, users must go to System Settings, Privacy & Security, and click Open Anyway. On macOS 15 or later, the Endpoint Security API reports each override as an event (`gatekeeper_user_override` in `eslogger`). So a fleet can log every override.

**Translocation.** Apple's guide also says that when necessary, Gatekeeper opens apps "from randomized, read-only locations". So the system does not automatically load a malicious plug-in that ships next to a benign app.

**Policy.** Managed Macs can restrict users to App Store apps, or to App Store apps plus identified developers. Managed Macs can also block the override. MITRE ATT&CK tracks bypass attempts as [T1553.001 Gatekeeper Bypass](https://attack.mitre.org/techniques/T1553/001/).

> **warn:** Gatekeeper is a first-launch check, and quarantine triggers it. In these cases, nobody ever asks Gatekeeper:
> 
> - Someone removes the attribute (`xattr -d`).
> - A file arrives through `curl`.
> - A script runs through `bash` or `osascript`.
> 
> Treat this process tree as a detection signal: a browser or chat app, then Terminal, then curl, then a shell or osascript. Do not treat it as something that Gatekeeper already covered.

**Quiz:** An attacker's instructions tell the victim to run `curl -o /tmp/x https://... && chmod +x /tmp/x && /tmp/x`. Why does Gatekeeper not prompt?
A. Because /tmp is protected by SIP
B. Because chmod removes the signature
C. Because Gatekeeper only checks apps from the App Store
D. Because curl does not set the quarantine attribute, so the launch never invokes Gatekeeper

*Answer:* D. Because curl does not set the quarantine attribute, so the launch never invokes Gatekeeper. Apple's DTS notes that curl does not quarantine downloads. Without the attribute, the system never starts the first-launch assessment. The binary still needs a valid signature (even ad hoc) to run on Apple silicon. Attackers can add that signature trivially.

**Quiz:** On macOS Sequoia a user wants to open an unnotarized app anyway. What changed compared with earlier versions?
A. It is now impossible to open unnotarized software
B. The app must be re-signed by IT
C. Gatekeeper is turned off for admin users
D. Control-click and Open no longer override; the user must approve the app in System Settings, Privacy & Security

*Answer:* D. Control-click and Open no longer override; the user must approve the app in System Settings, Privacy & Security. Apple's August 2024 note says that the Control-click override is gone in Sequoia. The user reviews security information and clicks Open Anyway in System Settings. The system also reports that extra step to Endpoint Security clients.

## Lesson 4: Notarization, revocation and the Shlayer lesson

**Notarization** is Apple's automated malware scan for software distributed outside the App Store. Apple's [developer documentation](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) is precise about what notarization is and is not: "Notarization of macOS software is not App Review. The Apple notary service is an automated system that scans your software for malicious content, checks for code-signing issues, and returns the results to you quickly."

Here is a tiny example:

1. A developer finishes `Notes.app` and signs it with their Developer ID certificate.
2. They turn on the hardened runtime and add a secure timestamp.
3. They upload the app with `notarytool`.
4. Shortly after, the service returns a **ticket**.
5. The developer **staples** the ticket to the app (attaches it to the file), so Gatekeeper can check the ticket even offline.

The service also publishes the ticket online.

**Animation: From upload to revocation**
1. The developer signs with a Developer ID certificate (hardened runtime and secure timestamp are required) and uploads with notarytool.
2. No known malware found: the service issues a ticket and publishes it online. The developer staples it to the app.
3. Gatekeeper sees the ticket at first launch and allows the app after the user confirms.
4. A researcher reports that a notarized app is malware. Apple revokes the Developer ID certificate and issues revocation tickets.
5. Macs fetch revocation tickets in the background, more often than XProtect updates, and Gatekeeper now blocks the app even though it was notarized.

Apple's documentation sets the rules. Since macOS 10.15 (Catalina), all software built after 1 June 2019 and distributed with Developer ID must be notarized. The service requires three things: a Developer ID certificate, the hardened runtime (lesson 9) and a secure timestamp.

Apple's [malware guide page](https://support.apple.com/guide/security/protecting-against-malware-sec469d47bd8/web) adds the response side. Apple can issue revocation tickets even for apps that it notarized before. Also, "checks for revocation tickets happen in the background much more frequently than even the background updates that push new XProtect signatures".

Notarization also leaves an audit trail. Apple says that the notary service records the software distributed with your signing key. If that key leaks, you can ask Apple to revoke the tickets for versions that you did not build.

**Case: Shlayer gets notarized (August 2020).** Shlayer is adware. As TechCrunch summarised, Shlayer intercepts encrypted web traffic and replaces websites and search results with its own ads. Kaspersky had called Shlayer the "most common threat" that Macs faced in 2019.

On 31 August 2020, [TechCrunch reported](https://techcrunch.com/2020/08/31/apple-notarized-mac-malware/) a find by Peter Dantini, who worked with Mac security researcher Patrick Wardle. They found a malware campaign disguised as an Adobe Flash installer, and its payloads were **notarized**. The researchers said that it was the first Mac malware that Apple inadvertently notarized ("As far as I know, this is a first," Wardle wrote).

Apple told TechCrunch that it "revoked the identified variant, disabled the developer account, and revoked the associated certificates". Wardle reported that the attackers came back soon after with a new notarized payload. Apple also blocked that payload.

> **key:** Notarization means "Apple's automated scan found nothing known-bad when this was uploaded". Notarization is not a review of intent. Code that only turns malicious later, or that hides its payload, can fool the scan. The real strength of notarization is fast revocation once someone reports a problem.

**Defender's view.**

- **Prevent**: keep Gatekeeper at App Store and identified developers. Block overrides through MDM where the business allows.
- **Detect**: `spctl --assess -vv` shows `source=Notarized Developer ID` and the Developer ID name. Record the Team ID of every app in your fleet inventory (lesson 13), so a newly seen Team ID stands out.
- **Respond**: when an incident implicates a vendor's Team ID (as in 3CX, lesson 17), block that Team ID with your endpoint tool. Do not wait for Apple's revocation to reach every Mac.

**Quiz:** A colleague says "the installer is notarized, so it is safe to approve". What is the most accurate reply?
A. Correct: notarized apps are reviewed by Apple staff
B. Notarization only means an automated scan found no known malware at upload time; Shlayer was notarized twice in 2020
C. Notarization only applies to App Store apps
D. Notarization means the app is sandboxed

*Answer:* B. Notarization only means an automated scan found no known malware at upload time; Shlayer was notarized twice in 2020. Apple itself says that notarization is not App Review. Shlayer's notarized payloads show that a scan for known malicious content misses new or disguised code.

**Quiz:** Apple wants to stop a malicious notarized app on every Mac as fast as possible. Which mechanism does Apple's guide call the fastest?
A. A notarization revocation ticket checked in the background
B. A macOS point release
C. A new XProtect YARA signature
D. Removing the app from the App Store

*Answer:* A. A notarization revocation ticket checked in the background. Apple's malware page says that revocation-ticket checks happen in the background much more frequently than XProtect signature updates. So revocation is the quickest block for a known-bad app that Apple notarized before.

## Lesson 5: XProtect: Apple's built-in signatures and remediators

**XProtect** is the antivirus built into macOS. Apple's [guide](https://support.apple.com/guide/security/protecting-against-malware-sec469d47bd8/web) says that XProtect uses **YARA** signatures. YARA's [documentation](https://yara.readthedocs.io/en/stable/) describes YARA as "a tool aimed at (but not limited to) helping malware researchers to identify and classify malware samples". YARA does this with descriptions of malware families "based on textual or binary patterns".

XProtect checks for known malicious content at three moments:

- when an app first launches
- when an app has changed in the file system
- when XProtect's signatures update

Apple checks for signature updates daily, independent of OS updates. When XProtect finds known malware, it blocks the malware, moves it to the Trash and alerts the user. The rules are generic enough to catch variants. A notarization revocation (one file or hash) cannot catch variants.

```
% xprotect version
Version: 5342 Installed: 2026-05-09 04:44:25 +0000
% B=/var/protected/xprotect/XProtect.bundle/Contents/Resources
% grep -c '^rule ' $B/XProtect.yara
461
% plutil -extract CFBundleShortVersionString raw /Library/Apple/System/Library/CoreServices/XProtect.bundle/Contents/Info.plist
5287
% ls /Library/Apple/System/Library/CoreServices/XProtect.app/Contents/MacOS/ | head -5
XProtect
XProtectRemediatorAdload
XProtectRemediatorBadGacha
XProtectRemediatorBlueTop
XProtectRemediatorBundlore
```
*Real output, read-only. Since macOS 15, the live, updated bundle is in /var/protected/xprotect. The CoreServices copy (5287 here) is only a fallback. The YARA file is world-readable. On a fleet, the installed date is a staleness check.*

Here is one of Apple's rules from that file, unchanged except for layout. The strings are hex bytes. The condition says when the rule fires.

```
rule XProtect_MACOS_54d6414 {
  strings:
    $a  = { 23 21 }
    $b1 = { 6d 6b 74 65 6d 70 }
    $b2 = { 74 61 69 6c 20 2d 63 20 22 }
    $b3 = { 66 75 6e 7a 69 70 20 2d 22 }
    $b4 = { 63 68 6d 6f 64 20 2b 78 }
    $b5 = { 6e 6f 68 75 70 }
    $c1 = { 50 4b 03 04 }
  condition:
    filesize < 100KB and $a at 0 and (all of ($b*)) and $c1
}
```
*We copied this rule from XProtect.yara on macOS 26.7.1 and omitted the meta fields.*

The code below decodes the strings. They show a shell script (`#!` at offset 0) that uses `mktemp`, `tail -c`, `funzip`, `chmod +x` and `nohup`. The script also contains a zip header (`PK` followed by bytes 3 and 4). These strings have the shape of a script that carries a zip archive appended to itself. The script cuts out the archive and runs the result in the background.

```
b = [bytes.fromhex(h) for h in
     ["6d6b74656d70", "7461696c202d632022", "66756e7a6970202d22",
      "63686d6f64202b78", "6e6f687570"]]
print([s.decode() for s in b])

def rule_54d6414(data: bytes) -> bool:
    # filesize < 100KB and $a at 0 and (all of ($b*)) and $c1
    return (len(data) < 100 * 1024 and data.startswith(b"#!")
            and all(s in data for s in b) and b"PK\x03\x04" in data)

setup = b"#!/bin/sh\nd=$(mktemp -d)\nchmod +x ./tool\n"
odd   = b"#!/bin/sh\n" + b" ".join(b) + b"\nPK\x03\x04..."
print("ordinary script:", rule_54d6414(setup))
print("all five strings + zip header:", rule_54d6414(odd))
# ['mktemp', 'tail -c "', 'funzip -"', 'chmod +x', 'nohup']
# ordinary script: False
# all five strings + zip header: True
```
*Real run (Python 3). We rewrote the rule's condition as Python and ran it on in-memory test strings. No real malware is involved.*

**Animation: The rule fires only when every condition holds**
1. The condition is an AND: a #! at offset 0, all five $b strings, and a zip header, in a file under 100 KB.
2. An ordinary installer script shares some strings (mktemp, chmod +x) but misses the rest: no match. Specific combinations keep false positives low.
3. A script with every string and an appended zip matches. One rule covers every variant built from that template, whatever its hash.

**Beyond signatures.** Apple's guide describes two more engines:

- A **remediation** engine removes infections with updates that Apple delivers, and keeps checking periodically. The `XProtectRemediator...` programs above belong to this engine. Each program has the name of a malware family.
- A **behavioural** engine detects unknown malware by what the malware does.

On macOS 26.4 or later, Apple's [Terminal and script protections](https://support.apple.com/guide/security/terminal-and-script-protections-sece3b202c4b/web) extend XProtect to pasted commands and to every AppleScript execution (lesson 16).

**For defenders**, XProtect is not silent. Endpoint Security clients receive `xp_malware_detected` and `xp_malware_remediated` events, which include the signature that fired. So your EDR (endpoint detection and response) tool or `eslogger` can collect these events in one place.

**Quiz:** The authors of a new Shlayer variant rebuild it with a different hash every hour. Which built-in control is best placed to catch it without Apple seeing each copy?
A. An XProtect YARA rule matching patterns shared by the family
B. A notarization revocation ticket
C. SIP
D. The quarantine attribute

*Answer:* A. An XProtect YARA rule matching patterns shared by the family. Revocations and hashes name specific files. A YARA rule describes patterns common to the family, so new builds still match. Apple's guide makes exactly this contrast.

**Quiz:** When does XProtect's signature scan run, according to Apple?
A. At an app's first launch, when the app changes on disk, and when signatures update
B. Continuously on every file read
C. Only during OS updates
D. Only when the user runs a manual scan

*Answer:* A. At an app's first launch, when the app changes on disk, and when signatures update. Apple lists those three triggers (macOS 10.15 or later). XProtect is not a continuous file scanner, which is one reason that third-party EDR still adds value.

## Lesson 6: SIP and the signed system volume: root is not enough

On a classic Unix system, root can change anything, including the OS itself. macOS breaks that rule on purpose. **System Integrity Protection (SIP)** is the feature that does this. In Apple's [words](https://support.apple.com/guide/security/system-integrity-protection-secb7ea06b49/web), SIP uses "kernel permissions to limit writability of critical system files". SIP applies this policy "to every process running on the system, regardless of whether that process is running sandboxed or with administrative privileges". SIP is mandatory access control from the prerequisite course: a policy users cannot override.

SIP has been on by default since OS X 10.11 (El Capitan). Microsoft's researchers note that SIP is also known as **rootless**. That name is still visible in its configuration file.

```
% csrutil status
System Integrity Protection status: enabled.
% csrutil authenticated-root status
Authenticated Root status: enabled
% ls -lOd /System /usr /usr/local
drwxr-xr-x@ 10 root  wheel  restricted         320 Sep 24 19:06 /System
drwxr-xr-x@ 11 root  wheel  restricted,hidden  352 Sep 24 19:06 /usr
drwxr-xr-x  10 root  wheel  sunlnk             320 Nov 19 17:10 /usr/local
% ls -lO /System/Library/Sandbox/rootless.conf
-rw-r--r--  1 root  wheel  restricted,compressed 5331 Sep 24 19:06 /System/Library/Sandbox/rootless.conf
```
*Real output, read-only. The restricted flag marks SIP-protected paths. Apple leaves /usr/local writable on purpose, for admins and package managers.*

You can turn off SIP only from recoveryOS (the separate recovery system you boot into), not from a running macOS. So malware that has root cannot turn SIP off from inside the running system.

A small set of Apple processes need to write protected paths, for example the installer. They get this power from **entitlements**: signed keys in a program's code signature that grant a specific permission. Microsoft's [Shrootless write-up](https://www.microsoft.com/en-us/security/blog/2021/10/28/microsoft-finds-new-macos-vulnerability-shrootless-that-could-bypass-system-integrity-protection/) lists the entitlements that grant this power:

- `com.apple.rootless.install` bypasses SIP's file system checks.
- `com.apple.rootless.install.heritable` passes that power to child processes.

Only Apple can sign code with these entitlements. That makes the processes that hold them prime targets.

**Animation: Shrootless (CVE-2021-30892): a child that inherited too much**
1. Setup: malware already has root but SIP still blocks writes to protected paths. It writes /etc/zshenv, a file zsh reads at every start, even non-interactive.
2. An Apple-signed package with a post-install script is installed. system_installd, which holds the heritable rootless entitlement, runs the script with zsh.
3. zsh sources /etc/zshenv first. The attacker's commands now run in a process that SIP trusts, and can write protected locations.
4. Apple's fix in macOS 12.0.1 (25 October 2021): "An inherited permissions issue was addressed with additional restrictions." The trust no longer flows to attacker-controlled shell startup files.

Apple's [macOS Monterey 12.0.1 notes](https://support.apple.com/en-us/HT212869) credit Jonathan Bar Or of Microsoft. Microsoft also pointed out that the per-user `~/.zshenv` behaves the same way. A change to that file needs no root, so it is a persistence and privilege trap on its own.

**Defender's view.**

- **Prevent**: patch. SIP stays on in every baseline.
- **Detect**: alert on writes to `/etc/zshenv` and `~/.zshenv`. Also alert on `csrutil` or recovery-mode SIP changes that your MDM reports (osquery's `sip_config` table, lesson 13). The osquery tool queries system state with SQL.
- **Respond**: a confirmed SIP bypass means that someone may have modified the OS itself. Reinstall the OS; do not try to clean it.

**The signed system volume (SSV).** Since macOS 11, the OS lives on a read-only volume with cryptographic protection. Apple's [SSV page](https://support.apple.com/guide/security/signed-system-volume-security-secd698747c9/web) explains how the protection works:

1. Every file's data has a SHA-256 hash.
2. The hashes sit in the file system's metadata tree.
3. The metadata tree is itself hashed like a Merkle tree (a tree where each parent stores the hash of its children).
4. So the root hash, the **seal**, covers every byte.

Apple signs the seal. On Apple silicon, the bootloader verifies the seal before it starts the kernel. If data fails its hash on read, the system never returns that data.

**Animation: The seal: one hash that covers every byte**
1. Each block of file data is hashed; the hashes live in metadata nodes, which are hashed again up to a single seal that Apple signs.
2. Someone changes launchd's bytes on disk while the Mac is off. Its hash no longer matches what node A recorded.
3. If the attacker also rewrites the hashes above it, the seal no longer verifies at boot: startup halts and the user is prompted to reinstall. If not, the data fails its hash when read and is never returned.

> **tip:** Newer macOS versions move some OS parts into **cryptexes**. A cryptex is a sealed disk image that Apple can patch between full updates (Background Security Improvements, macOS 26.1 or later). For this reason, `/Applications/Safari.app` on a current Mac is a symlink into `/System/Cryptexes/App/...`.

**Quiz:** Malware gains root on a Mac with SIP enabled and tries to replace `/usr/bin/sudo`. What happens?
A. It succeeds, because root can write anywhere
B. It succeeds only if the Mac has no FileVault
C. macOS asks the user for permission
D. SIP denies the write, because SIP applies to every process, including root

*Answer:* D. SIP denies the write, because SIP applies to every process, including root. Apple's SIP page says that the policy applies regardless of administrative privileges. Also, /usr is on the read-only signed system volume. Root malware has to go through an entitled Apple process or a bug, as Shrootless did.

**Quiz:** Why did Shrootless need an Apple-signed package?
A. XProtect does not scan Apple packages
B. Apple packages disable Gatekeeper
C. Its installer daemon has a heritable entitlement that lets child processes bypass SIP, and the post-install script ran as such a child
D. zsh is only used by Apple packages

*Answer:* C. Its installer daemon has a heritable entitlement that lets child processes bypass SIP, and the post-install script ran as such a child. The SIP bypass used borrowed trust. The heritable rootless entitlement of system_installd flowed to the zsh child. Then zsh read the attacker's /etc/zshenv. Apple's fix restricted what a child process inherits.

## Lesson 7: TCC: consent prompts, the databases and who is asking

You have seen the dialog: "Zoom would like to access the camera". **TCC** (Transparency, Consent, and Control) is the system behind that dialog. Apple's [guide](https://support.apple.com/guide/security/controlling-app-access-to-files-secddd1d86a6/web) states the goal: users have "full transparency, consent, and control over what apps are doing with their data". Microsoft's researchers date TCC to OS X Mountain Lion in 2012.

TCC is a second permission system on top of Unix file permissions. By Unix rules, your shell can read `~/Documents`. But TCC stops a new app that runs as you until you consent. That is the purpose of TCC: malware that runs as the user should not get the user's private data for free.

**What TCC guards on macOS**, per Apple:

- Calendars, Camera, Contacts, Microphone, Photos, Reminders and Speech recognition.
- Input Monitoring (keystrokes), Screen Recording and System Settings.
- Files in Desktop, Documents, Downloads, iCloud Drive, and network and removable volumes (macOS 10.15 or later).
- Full Disk Access (access to the whole storage device).
- Accessibility and Automation (Apple events: one app scripting another). Apple notes that these "require user permission to help ensure that they don't circumvent other protections".

The user approves some of these at a prompt. For others (Accessibility, Full Disk Access), the user must open System Settings, then Privacy & Security, and switch the app on.

**Animation: First request, prompt, and remembered answer**
1. Zoom asks for the camera. The request goes to tccd, the TCC daemon (one runs per user, one as root).
2. tccd looks for a stored decision for this app's code identity and this service. None exists yet.
3. So the user is prompted. Their answer is written to the database with the app's code requirement (csreq).
4. Next time the record answers without a prompt, but only for code that still satisfies the stored requirement. A different binary claiming the same name does not match.

Microsoft's [powerdir write-up](https://www.microsoft.com/en-us/security/blog/2022/01/10/new-macos-vulnerability-powerdir-could-lead-to-unauthorized-user-data-access/) describes how TCC stores its data. There are two SQLite databases:

- a **user database** at `~/Library/Application Support/com.apple.TCC/TCC.db`;
- a **system database** at `/Library/Application Support/com.apple.TCC/TCC.db`.

Camera and microphone access sit in the user database. Full Disk Access and Screen Capture sit in the system database. SIP protects the system database. To read either database, a process needs Full Disk Access. (We do not open them in this course: that needs Full Disk Access, which is exactly the point.)

The `csreq` column holds the app's **designated requirement**. The designated requirement is the rule from the app's code signature that says which future code counts as "the same app":

```
% codesign -d -r- "/Applications/Google Chrome.app" | tail -1
designated => (identifier "com.google.Chrome" or identifier "com.google.Chrome.beta" or
  identifier "com.google.Chrome.dev" or identifier "com.google.Chrome.canary") and anchor apple
  generic and certificate 1[field.1.2.840.113635.100.6.2.6] /* exists */ and certificate
  leaf[field.1.2.840.113635.100.6.1.13] /* exists */ and certificate leaf[subject.OU] = EQHXZ8M8AV
% codesign -d -r- Toy.app | tail -1
# designated => cdhash H"8d668a6cea815a22e53ee19af9cb9c5fc2bc2bbf"
```
*Real output (line breaks added). Chrome's requirement names the bundle IDs, an Apple-issued Developer ID chain and Team ID EQHXZ8M8AV, so updates keep their grants. The requirement of the ad hoc toy pins it to one cdhash.*

**The responsible process.** TCC links a request to the app *responsible* for it, not only to the process that made the system call. The `eslogger` manual shows why this rule matters. When you run `eslogger` from Terminal, it works only if Terminal itself has Full Disk Access. Everything that a terminal with Full Disk Access starts inherits that reach. For this reason, attackers try to get Full Disk Access for a terminal, or to get a user to grant it.

**Fleet control.** On managed Macs, the Privacy Preferences Policy Control (PPPC) payload (`com.apple.TCC.configuration-profile-policy`) pre-approves services per app. Apple's [payload reference](https://support.apple.com/guide/deployment/privacy-preferences-policy-control-payload-dep38df53c2a/web) lets MDM allow Full Disk Access or Accessibility. For Camera, Microphone and Screen Recording, MDM can only **deny**: those stay the user's decision.

> **warn:** It is common to grant Full Disk Access to Terminal, an IDE or a remote-management agent. Such a grant means that anything running under that app can read Mail, Messages and every TCC-protected folder. Take an inventory of which apps hold Full Disk Access across the fleet. Treat a new grant as an event worth review (Endpoint Security reports `tcc_modify`).

**Quiz:** Malware running as the user tries to read `~/Documents/contracts.pdf`. Unix permissions allow it. What decides the outcome?
A. TCC: the malware's process needs the user's consent (or Full Disk Access) for Documents
B. Nothing: Unix permissions are final
C. SIP, because Documents is a system folder
D. Gatekeeper, because the file came from a download

*Answer:* A. TCC: the malware's process needs the user's consent (or Full Disk Access) for Documents. Documents is TCC-protected on macOS 10.15 or later. The responsible app needs a stored allow for Documents, or Full Disk Access. Otherwise tccd (the TCC daemon: the background process that makes TCC decisions) denies the request or shows a prompt.

**Quiz:** An MDM admin wants Zoom to use the camera without a prompt on every laptop. What does Apple's PPPC payload allow?
A. Only deny camera access; allowing it stays the user's choice
B. Allow camera for Zoom silently
C. Disable TCC for Zoom
D. Grant Full Disk Access instead

*Answer:* A. Only deny camera access; allowing it stays the user's choice. Apple's PPPC reference says that Camera, Microphone and Screen Recording settings can only deny. The user still approves the prompt the first time.

## Lesson 8: Breaking TCC: $HOME poisoning, powerdir and XCSSET

A TCC bypass is any way for code to reach protected data or abilities without the consent that TCC would ask the user for. TCC bypasses are a well-studied bug class: MITRE tracks the technique as [T1548.006 TCC Manipulation](https://attack.mitre.org/techniques/T1548/006/). Three fixed bugs show the three classic angles:

1. Trick tccd (the TCC daemon) into reading the wrong database.
2. Plant a database in a home directory you control.
3. Borrow another app's permissions.

We look at each mechanism next to Apple's fix, without exploit steps.

**1. CVE-2020-9934: trusting `$HOME`.** Microsoft summarises the bug this way. The user's tccd built the path to its database by expanding `$HOME/Library/Application Support/com.apple.TCC/TCC.db`. `$HOME` is only an environment variable. A user could change the `$HOME` value that launchd passes to tccd. Point `$HOME` at a folder you control, and put your own TCC.db there with "allow" rows. Then tccd would read your answers.

Apple fixed the bug in [macOS Catalina 10.15.6](https://support.apple.com/en-us/HT211289) (15 July 2020) and credited Matt Shockley: "An issue existed in the handling of environment variables." Microsoft read the fix. Now tccd asks for the home directory with `getpwuid()` on the real user ID. The bug and the fix fit in a few lines of Python:

```
import os, pwd

SUFFIX = "Library/Application Support/com.apple.TCC/TCC.db"

def db_path_vulnerable():
    # trusts an environment variable the caller controls
    return os.path.join(os.environ["HOME"], SUFFIX)

def db_path_fixed():
    # asks the user database for this uid's home directory
    return os.path.join(pwd.getpwuid(os.getuid()).pw_dir, SUFFIX)

fake = "/tmp/fakehome"
print("vulnerable:", db_path_vulnerable())
print("fixed uses fake home?", db_path_fixed().startswith(fake))

# $ HOME=/tmp/fakehome python3 tcc_path.py
# vulnerable: /tmp/fakehome/Library/Application Support/com.apple.TCC/TCC.db
# fixed uses fake home? False
```
*Real run: a model of the path logic only, not tccd's code. The fix stops trusting the caller's environment.*

**2. CVE-2021-30970 "powerdir": change the home directory itself.** Jonathan Bar Or of Microsoft asked whether the fix went deep enough. `getpwuid()` returns the home directory stored in the user's directory record. So what happens if that record changes?

A change with `dscl` (the Directory Services command-line tool) needed a TCC permission. But Microsoft found a way around that check. They exported the user's record with `dsexport`, edited it and imported it with `dsimport`. After that, tccd would load a planted database from the new home. Apple fixed the bug in [macOS Monterey 12.1](https://support.apple.com/en-us/HT212978) (13 December 2021): "A logic issue was addressed with improved state management."

**3. CVE-2021-30713, used by XCSSET: borrow a donor app.** XCSSET is malware that spread through infected Xcode projects. [Jamf](https://www.jamf.com/blog/zero-day-tcc-bypass-discovered-in-xcsset-malware/) is a company that sells Apple device management and security software (Jamf Protect). Jamf researchers found XCSSET doing two things:

1. It searched for installed apps that users commonly allow to record the screen (Zoom among them).
2. It placed its own small, ad hoc signed AppleScript app *inside* that app's bundle.

TCC decided whose permissions applied from the bundle. So the nested app inherited the donor's Screen Recording grant. Apple fixed the bug in [macOS Big Sur 11.4](https://support.apple.com/en-us/HT212529) (24 May 2021). Apple noted that the bug "may have been actively exploited".

**Animation: XCSSET's donor-app trick (fixed in macOS 11.4)**
1. The user once allowed Zoom to record the screen. That decision is stored for Zoom's code identity.
2. The malware compiles a tiny AppleScript app and places it inside Zoom's bundle, signing it ad hoc.
3. When the nested app takes a screenshot, the vulnerable logic attributed it to the enclosing bundle and found Zoom's grant: no prompt.
4. The fix validates the code that is actually asking. Jamf's detection idea still works for hunting: an app inside another app's bundle whose signer differs from the parent.

**Defender's view across all three.**

- **Prevent**: patch promptly. Apple fixes TCC bugs in point releases. Apple also noted that CVE-2021-30713 may have been actively exploited before its fix.
- **Detect**: Endpoint Security reports `tcc_modify` (permission changes). It also reports Open Directory events such as `od_attribute_set` (changes to user records, the powerdir angle). Alert on an unexpected `dsimport` and on a `TCC.db` file written outside the two real locations. Also alert on a nested `.app` whose Team ID differs from its parent bundle.
- **Respond**: on the affected Mac, list the apps that hold Screen Recording, Accessibility and Full Disk Access. Compare the list against your PPPC baseline. Revoke grants that nobody can explain.

> **key:** All three bugs answer the same question wrongly: *who is asking, and where are their rules?* The fixes moved away from trusting inputs that the caller controls ($HOME, the directory record, the bundle path). Instead, they check the running code itself.

**Quiz:** Apple's fix for CVE-2020-9934 replaced `$HOME` with `getpwuid()`. Why was that not the end of the story?
A. getpwuid() is slower
B. getpwuid() does not work as root
C. It still trusted the user's directory record, and powerdir found a way to change that record's home directory
D. It removed the user database

*Answer:* C. It still trusted the user's directory record, and powerdir found a way to change that record's home directory. The fix removed one input that the attacker controls (an environment variable). But the fix kept a dependency on the stored home directory. Microsoft changed that home directory through dsexport/dsimport, which led to CVE-2021-30970.

**Quiz:** Which hunting query best matches the XCSSET technique?
A. Apps signed with a Developer ID
B. Any AppleScript file
C. An application bundle found inside another application's bundle with a different signer
D. Apps with the quarantine attribute

*Answer:* C. An application bundle found inside another application's bundle with a different signer. Jamf's detection checks for an app bundled within another app and compares their signatures. Legitimate helpers inside a bundle carry the signature of the same team.

## Lesson 9: Hardened runtime, library validation and dylib injection

Code signing proves that a file has not changed on disk. But code signing says nothing about code that someone *adds* to the process at run time. On macOS, the dynamic linker `dyld` loads shared libraries (`.dylib`) into every program. In the past, `dyld` honoured environment variables such as `DYLD_INSERT_LIBRARIES`. This variable loads an extra library into the process before `main()`. MITRE tracks this abuse as T1574.006 (Dynamic Linker Hijacking).

Our own toy binary makes the problem concrete. The extra library only prints a line.

**Animation: One binary, two signatures, one environment variable**
1. A tiny library with a constructor: code that runs as soon as the library is loaded, before the program's main().
2. Plain ad hoc signed binary: dyld honours DYLD_INSERT_LIBRARIES, so foreign code runs inside the process with all of its permissions (including any TCC grants).
3. Re-sign the same binary with the hardened runtime option (-o runtime).
4. Now dyld ignores the variable. Same code, same environment, but the injected constructor never runs. Real output from this course's lab.

The **hardened runtime** is an opt-in set of protections that a developer chooses at signing time. Apple's [documentation](https://developer.apple.com/documentation/security/hardened-runtime) says it protects "the runtime integrity of your software by preventing certain classes of exploits, like code injection, dynamically linked library (DLL) hijacking, and process memory space tampering". The `codesign` manual lists what the `runtime` option turns on: "runtime code signing enforcement, library validation, hard, kill, and debugging restrictions".

**Library validation** means that the process may load only system libraries, or libraries signed with the same Team ID as the main executable. So the process refuses a dylib that an attacker drops next to the app. Notarization requires the hardened runtime. So apps notarized under the current rules have it (Apple relaxes some rules for preexisting software).

**Exceptions are entitlements.** If an app truly needs a relaxed rule, the app asks for that rule with a signed entitlement. Examples:

- `com.apple.security.cs.allow-dyld-environment-variables`: honour DYLD variables again;
- `com.apple.security.cs.disable-library-validation`: load plug-ins from other developers;
- `com.apple.security.cs.allow-jit` and `allow-unsigned-executable-memory`: writable and executable memory;
- `com.apple.security.get-task-allow`: let debuggers attach (notarization rejects it).

Apple's documentation says to use only the entitlements "absolutely necessary". For a defender, each entitlement is a hole you can inventory. An app with `disable-library-validation` and a Full Disk Access grant is a ready-made host for injected code.

```
% codesign -dvv "/Applications/Google Chrome.app" 2>&1 | grep flags
CodeDirectory v=20500 size=765 flags=0x12a00(kill,restrict,library-validation,runtime) ...
% codesign -d --entitlements - --xml "/Applications/Google Chrome.app" | plutil -p - | grep -c 'security\.cs\.'
0
```
*Real output. Chrome runs with the hardened runtime and library validation. Chrome requests none of the com.apple.security.cs exception entitlements.*

**Where the sandbox fits.** The prerequisite course showed the App Sandbox: entitlements that confine an app to its own container. The hardened runtime is different. The hardened runtime protects the process *from others* (injection, debugging, tampering). The sandbox limits what the process itself may reach. Mac App Store apps must use the sandbox.

Profiles drive the sandbox. Apple's own daemons ship hundreds of profiles in `/System/Library/Sandbox/Profiles`. `sandbox-exec` is the old command-line way to apply a custom profile. Its manual marks it DEPRECATED.

Apple notarizes a Developer ID app only if the app uses the hardened runtime. But the sandbox is optional for Developer ID apps. So outside the App Store, TCC is often the only thing between an app and your files.

**Limits.** Library validation compares Team IDs. If the attacker controls the vendor's build and signing (3CX, lesson 17), the malicious library carries the right Team ID. Then the library loads normally.

> **tip:** A quick fleet hunt:
> 
> 1. List apps whose entitlements contain `allow-dyld-environment-variables` or `disable-library-validation`.
> 2. Check which of those apps also hold TCC grants.
> 
> The `signature` table of osquery has an `entitlements` column for exactly this hunt (lesson 13).

**Quiz:** An attacker sets `DYLD_INSERT_LIBRARIES` in a LaunchAgent. The LaunchAgent starts a notarized app that holds Full Disk Access. The app has no exception entitlements. What happens?
A. The library loads and inherits Full Disk Access
B. Gatekeeper blocks the LaunchAgent
C. SIP deletes the library
D. dyld ignores the variable because notarized apps run with the hardened runtime

*Answer:* D. dyld ignores the variable because notarized apps run with the hardened runtime. Notarization requires the hardened runtime. Under the hardened runtime, dyld ignores DYLD environment variables unless the app has the allow-dyld-environment-variables entitlement. That is exactly why that entitlement is worth an inventory.

**Quiz:** What does library validation compare when deciding whether a dylib may load?
A. The dylib's file name
B. Whether Apple notarized the dylib
C. Whether the dylib is a platform library or signed with the same Team ID as the main executable
D. The dylib's size

*Answer:* C. Whether the dylib is a platform library or signed with the same Team ID as the main executable. Per the codesign manual and Apple's signing guide: system libraries, or libraries that carry the same team identifier. Library validation refuses a library that another developer signed, or an ad hoc signed library.

## Lesson 10: Persistence on macOS: launchd, login items and BTM

Malware that dies at reboot has to trick the user again. **Persistence** is how malware comes back. On a Mac, the most common way is to ask `launchd` to start the malware. `launchd` is the process that starts everything else (process ID 1).

`launchd` reads **property lists** (plists: Apple's XML or binary key-value file format). The `launchd` manual lists where they live:

- `~/Library/LaunchAgents`: per-user agents provided by the user;
- `/Library/LaunchAgents`: per-user agents provided by the administrator;
- `/Library/LaunchDaemons`: system-wide daemons provided by the administrator;
- `/System/Library/LaunchAgents` and `/System/Library/LaunchDaemons`: Apple's, on the read-only system volume.

An **agent** runs in a user's login session. An agent can show UI and reach that user's files. A **daemon** runs system-wide, usually as root, with no user logged in. ATT&CK: [T1543.001](https://attack.mitre.org/techniques/T1543/001/) Launch Agent and [T1543.004](https://attack.mitre.org/techniques/T1543/004/) Launch Daemon.

```
% plutil -p fixtures/LaunchAgents/com.example.backup.plist
{
  "Label" => "com.example.backup"
  "ProgramArguments" => [
    0 => "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
    1 => "--version"
  ]
  "StartInterval" => 3600
}
% plutil -lint fixtures/LaunchAgents/*.plist
fixtures/LaunchAgents/com.apple.updater.plist: OK
fixtures/LaunchAgents/com.example.backup.plist: OK
```
*Real output on two plists written to a scratch fixtures folder. We never loaded them with launchctl.*

The keys that matter for triage, from `man launchd.plist`:

- `Label`: required, "uniquely identifies the job". Attackers pick names like `com.apple.*` or `com.google.keystone.*` to look like normal jobs.
- `Program` / `ProgramArguments`: what runs. Check this first: where is that file, and who signed it?
- `RunAtLoad`: start the job when launchd loads it (at login for agents). The manual says it "should be avoided", so the key alone is mildly suspicious.
- `KeepAlive`: restart the job whenever it exits.
- `StartInterval`, `WatchPaths`: run on a timer or when a path changes.

**Animation: What runs at login, and where defenders look**
1. launchd loads jobs from three writable folders. The user folder needs no admin rights at all, which is why commodity stealers favour it.
2. Since macOS 13, Background Task Management tracks login items, launch agents and launch daemons as they are added.
3. The user gets a notification and sees the item under System Settings, General, Login Items; managed Macs can pre-approve known items by Team ID.
4. Security tools receive btm_launch_item_add from Endpoint Security, so a new agent is an event, not something found weeks later.

**Background Task Management (BTM).** Apple's [deployment guide](https://support.apple.com/guide/deployment/manage-login-items-background-tasks-mac-depdca572563/web) explains the BTM framework. From macOS 13, the framework "is used to create transparency to the user when you configure login items, launch agents, and launch daemons". Admins can pre-approve items with a Managed Login Items payload. The payload matches items by bundle ID, Team ID or launchd `Label`.

`sfltool dumpbtm` prints every registered item. The command asks for an administrator password, so we do not run it here. The log subsystem `com.apple.backgroundtaskmanagement` records changes. ATT&CK [T1547.015](https://attack.mitre.org/techniques/T1547/015/) covers login items.

**Real examples.** In May 2026, Microsoft published an analysis of macOS ClickFix campaigns. ClickFix uses fake fix instructions that get users to paste a command into Terminal themselves (lesson 16). Microsoft found stealers that wrote these persistence files:

- a LaunchAgent named `com.google.keystone.agent.plist` (a name imitating Google's updater);
- random `com.<value>.plist` agents;
- `/Library/LaunchDaemons/com.finder.helper.plist`.

Mandiant is the incident response and threat intelligence firm now part of Google Cloud. Mandiant found that the attackers behind 3CX used Launch Daemons to keep their backdoor on 3CX's macOS build server.

```
import plistlib, subprocess, sys, pathlib

def signer(path):
    out = subprocess.run(["codesign", "-dvv", path], capture_output=True, text=True).stderr
    if "Signature=adhoc" in out:
        return "adhoc"
    for line in out.splitlines():
        if line.startswith("Authority="):
            return line.split("=", 1)[1]          # first Authority = leaf cert
    return "unsigned"

for plist in sorted(pathlib.Path(sys.argv[1]).glob("*.plist")):
    job = plistlib.loads(plist.read_bytes())
    prog = job.get("Program") or job.get("ProgramArguments", [""])[0]
    who = signer(prog)
    flags = []
    if job["Label"].startswith("com.apple.") and who not in ("Software Signing", "macOS Software Signing"):
        flags.append("apple-label-not-apple-signed")
    if "/." in prog or prog.startswith(("/tmp/", "/private/tmp/", "/Users/Shared/")):
        flags.append("odd-location")
    if who in ("adhoc", "unsigned"):
        flags.append(who)
    if pathlib.Path(prog).name in ("sh", "bash", "zsh", "osascript", "python3"):
        flags.append("interpreter")               # payload is in the arguments
    if job.get("RunAtLoad") and job.get("KeepAlive"):
        flags.append("always-on")
    print(f"{plist.name}: signer={who!r} flags={flags or 'none'}")

# $ python3 hunt_agents.py fixtures/LaunchAgents
# com.apple.updater.plist: signer='adhoc' flags=['apple-label-not-apple-signed', 'odd-location', 'adhoc', 'always-on']
# com.example.backup.plist: signer='Developer ID Application: Google LLC (EQHXZ8M8AV)' flags=none
```
*Real run on the fixtures: a fake com.apple.updater that points at an ad hoc binary in a hidden folder, and a benign job. During an investigation, point the script at a copy of real folders.*

> **warn:** Look beyond launchd. Microsoft's Shrootless research showed that `~/.zshenv` runs for every zsh, including under `sudo`. Shell startup files, login items and browser extensions are all persistence. A new agent is cheap for the attacker. Your job is to make each new agent easy to notice.

**Quiz:** A stealer has no admin password. Which persistence location is it most likely to use?
A. ~/Library/LaunchAgents
B. /Library/LaunchDaemons
C. /System/Library/LaunchAgents
D. /usr/libexec

*Answer:* A. ~/Library/LaunchAgents. The user can write to the per-user LaunchAgents folder. /Library needs admin rights. /System and /usr are on the sealed, SIP-protected system volume.

**Quiz:** A plist in `~/Library/LaunchAgents` has Label `com.apple.softwareupdate.helper`. It runs `/Users/Shared/.svc/helper`, which has an ad hoc signature. Which finding is the strongest single signal?
A. An Apple-looking label whose program is not Apple-signed and lives in a hidden shared folder
B. The job sets RunAtLoad
C. The file is a binary plist
D. The job has a Label

*Answer:* A. An Apple-looking label whose program is not Apple-signed and lives in a hidden shared folder. Apple's own agents live on the system volume, and Apple signs them. A com.apple label on an ad hoc binary in a hidden folder is masquerading. Microsoft documented the same pattern with com.google.keystone.

## Lesson 11: Unified logging: reading what the Mac recorded

On Linux you learned to read text logs in `/var/log` and the journal. macOS replaced most of those logs with the **unified logging system**. Apple's [logging documentation](https://developer.apple.com/documentation/os/logging) says the system is available from macOS 10.12. The unified log "supersedes the Apple System Logger (ASL) and Syslog APIs". It also "centralizes the storage of log data in memory and on disk, rather than writing that data to a text-based log file". You read the log with the Console app or the `log` command-line tool.

Each message carries four things:

- a **subsystem**, usually a reverse-DNS name like `com.apple.backgroundtaskmanagement`;
- a **category**;
- a process;
- a **level**: debug, info, default, error or fault.

By default, the system keeps debug and info messages only in memory. So collect logs early.

Here is the whole loop on our own program. We write three messages with `os_log`, then query them. Note the `%{public}s` modifier.

```
#include <os/log.h>
int main(int argc, char **argv) {
    os_log_t log = os_log_create("dev.example.lab", "auth");
    const char *user = argc > 1 ? argv[1] : "nobody";   /* built at run time */
    os_log(log, "login ok for %{public}s", user);
    os_log(log, "login ok for %s", user);           /* no modifier */
    os_log_error(log, "3 failed attempts for %{public}s", user);
    return 0;
}
% clang -o logdemo logdemo.c && ./logdemo ana
% /usr/bin/log show --last 1m --style compact --predicate 'subsystem == "dev.example.lab"'
2026-11-23 08:16:53.852 Df logdemo[30800:100e1a87] [dev.example.lab:auth] login ok for ana
2026-11-23 08:16:53.852 Df logdemo[30800:100e1a87] [dev.example.lab:auth] login ok for <private>
2026-11-23 08:16:53.852 E  logdemo[30800:100e1a87] [dev.example.lab:auth] 3 failed attempts for ana
```
*Real run. Df marks a default-level message, and E marks an error. In zsh, log is a shell builtin, so call /usr/bin/log.*

The second line says `<private>`. Apple's documentation explains the rule. By default the system "doesn't redact integer, floating-point and Boolean values, but it does redact the contents of dynamic strings and complex dynamic objects". Developers opt values in with `%{public}`.

For investigators, this redaction is the biggest surprise in Mac logs. User names, paths and URLs are often missing from the very lines you need. Endpoint Security (next lesson) fills that gap.

**Animation: From os_log call to the analyst's query**
1. A process logs a message tagged with subsystem, category and level.
2. Lower levels live in memory and roll over quickly; default and above are written to the on-disk store. Simplified: retention varies with volume and settings.
3. Analysts filter with predicates (subsystem, process, eventMessage CONTAINS ...). osquery exposes the same data as a table.
4. For incident response, log collect writes a .logarchive you can copy off the Mac and query later with log show --archive.

**Predicates worth knowing.** Apple's deployment guide itself suggests `subsystem == "com.apple.backgroundtaskmanagement"` for login item changes. You can also write Endpoint Security events into the log with `eslogger --oslog`. The default subsystem for those events is `com.apple.eslogger`. On a lab Mac, this option turns the log into a basic EDR feed.

**Evidence handling.** `log collect --output case.logarchive` captures the store into one bundle for the timeline. The command needs admin rights. The `log` tool also has an `erase` command. Attackers who clear logs match ATT&CK T1685.006 (Clear Linux or Mac System Logs, formerly T1070.002). So ship logs off the Mac and alert on gaps.

> **warn:** Do not expect an attacker's password prompt, curl URL or file path to appear in plain text in the unified log. Default privacy redaction hides many dynamic strings. Plan on Endpoint Security or EDR telemetry for process command lines. Use the unified log for subsystem state changes.

**Quiz:** Your query returns `opened <private>` where you hoped to see a file path. Why?
A. Someone tampered with the log
B. The path was too long
C. The system redacts dynamic strings by default unless the developer marks them public
D. The message was at debug level

*Answer:* C. The system redacts dynamic strings by default unless the developer marks them public. Apple's documentation says the unified log redacts dynamic strings and objects by default. Developers opt in with %{public}. The log does not redact integers and Booleans.

**Quiz:** Someone asks you to check a Mac two days after suspicious activity. Which log data is most likely gone already?
A. Info and debug messages, which the system keeps in memory by default
B. Fault messages
C. Error messages
D. All messages older than one hour

*Answer:* A. Info and debug messages, which the system keeps in memory by default. By default the system does not persist debug and info messages, so they roll over quickly. Default, error and fault messages reach the persistent store. So collecting logs early matters.

## Lesson 12: Endpoint Security: the API that every Mac EDR builds on

Every serious Mac security product (EDR, application allowlisting, data loss prevention) now builds on one Apple API. Apple's [documentation](https://developer.apple.com/documentation/endpointsecurity) describes **Endpoint Security (ES)** as "a C API for monitoring system events for potentially malicious activity". Products use ES from a **system extension**: code that runs in user space, but that the OS installs and protects. An ES client either **authorizes** pending events or receives **notifications** of events that already happened.

ES replaced kernel extensions (kexts). Apple's [kernel page](https://support.apple.com/guide/security/securely-extending-the-kernel-sec8e454101b/web) is direct: "Kexts are no longer recommended for macOS". On Apple silicon, a kext loads only after you boot to recovery and lower the Mac to Reduced Security. Security agents should use ES instead. On Windows, EDR sensors rely on kernel callbacks, and ES is the Mac equivalent.

**Animation: An AUTH event: an allowlisting tool decides whether a binary may run**
1. The user runs a program. The kernel pauses the exec and sends ES_EVENT_TYPE_AUTH_EXEC to every subscribed client.
2. The client reads the event: path, cdhash, signing ID, Team ID, parent process. It checks its rules.
3. Lockdown policy: deny. The kernel refuses the exec; the client's own app can tell the user why. A NOTIFY client would only have recorded it.
4. Every AUTH message has a deadline. Miss it and, per Apple's header, the client is killed by default, so clients must answer fast and can cache results.

**AUTH vs NOTIFY.** AUTH events (`ES_EVENT_TYPE_AUTH_EXEC`, `AUTH_OPEN`, ...) pause the operation until the client answers allow or deny. NOTIFY events report what happened. The SDK header documents a per-message `deadline`: "If a client fails to respond to auth events prior to the deadline, the client will be killed." A client can cache results, and "a cache hit leads to no AUTH event being produced".

An app needs the `com.apple.developer.endpoint-security.client` entitlement to create a client at all. Developers must request this entitlement from Apple. Users or MDM must also approve the extension and grant Full Disk Access.

**What ES sees.** Apple ships `eslogger`, which prints ES notify events as JSON. Its manual says the tool must run as root with Full Disk Access for the responsible process. The tool also supports no AUTH events. Listing the event names needs neither root nor Full Disk Access:

```
% eslogger --list-events | wc -l
     104
% eslogger --list-events | grep -E '^(exec|gatekeeper|xp_|btm|tcc|login|sudo|su$|od_create_user|profile|screensharing)'
btm_launch_item_add
btm_launch_item_remove
exec
gatekeeper_user_override
login_login
login_logout
od_create_user
profile_add
profile_remove
screensharing_attach
screensharing_detach
su
sudo
tcc_modify
xp_malware_detected
xp_malware_remediated
```
*Real output on macOS 26.7.1. Event capture (sudo eslogger exec ...) needs root and Full Disk Access, so we do not run it here.*

Those names map straight onto this course:

- `exec` gives full command lines and the parent process;
- `gatekeeper_user_override` (lesson 3);
- `xp_malware_detected` (lesson 5);
- `tcc_modify` and `od_*` events (lesson 8);
- `btm_launch_item_add` (lesson 10);
- `profile_add` (lesson 14).

The `eslogger` manual also warns that its JSON "is NOT API" and may change. So production tools use the C API.

**Santa** is a good example of an AUTH client. Santa is a binary and file access authorization system. It comes originally from Google, and North Pole Security now maintains it ([northpolesec/santa](https://github.com/northpolesec/santa)). Google's repository says Google stopped maintaining Santa in 2025. The README says the name comes from how Santa keeps track of binaries that are naughty or nice.

Santa has two modes:

- In MONITOR mode, Santa allows everything not explicitly blocked and logs every launch.
- In LOCKDOWN mode, only allowlisted binaries run.

Rules can match a binary's SHA-256 hash, a CDHash, a certificate, a Team ID or a signing ID. A CDHash is the hash of a signed binary's code directory.

> **key:** Endpoint Security is to a Mac what kernel callbacks plus ETW (Event Tracing for Windows) are to Windows. ES is the one place where a security product can see every exec, file open, login and permission change, and block some of them. When you choose a Mac EDR, ask which ES events the product subscribes to. Also ask which events it uses in AUTH mode.

**Quiz:** A vendor wants to block unknown binaries before they run. Which ES design fits?
A. Subscribe to NOTIFY_EXEC and kill the process afterwards
B. Use eslogger with --oslog
C. Load a kernel extension
D. Subscribe to AUTH_EXEC and answer allow or deny within the deadline

*Answer:* D. Subscribe to AUTH_EXEC and answer allow or deny within the deadline. Only AUTH events pause the operation for a decision. NOTIFY events arrive after the fact. The eslogger tool supports no AUTH events. Kexts are deprecated and need Reduced Security on Apple silicon.

**Quiz:** An ES client takes too long to answer an AUTH_EXEC event. What does Apple's header say happens by default?
A. macOS denies the exec
B. macOS kills the client
C. macOS retries the event
D. Nothing; the exec waits forever

*Answer:* B. macOS kills the client. The documentation for the deadline field says macOS kills a client that fails to respond before the deadline. This is the default deadline-miss mode. For this reason, clients cache results and keep AUTH handlers fast.

## Lesson 13: Hunting across a fleet: osquery tables and detection logic

You can inspect one Mac by hand. Five thousand Macs you query. **osquery** turns OS state into tables that you query with SQL. The open source project describes itself as "a SQL powered operating system instrumentation, monitoring, and analytics framework". Its macOS tables map neatly onto this course. The column lists below come from the table definitions in [osquery's source](https://github.com/osquery/osquery/tree/master/specs/darwin):

- `launchd`: every LaunchAgent and LaunchDaemon plist in the default paths (`label`, `program`, `program_arguments`, `run_at_load`, `keep_alive`);
- `signature`: code signing status for a path (`signed`, `identifier`, `team_identifier`, `authority`, `entitlements`);
- `es_process_events`: process executions from Endpoint Security (`path`, `cmdline`, `parent`, `signing_id`, ...);
- `sip_config`, `gatekeeper`, `xprotect_entries`: control state;
- `unified_log`: the unified log, filtered with a `predicate`.

Below are two detections from earlier lessons, written as SQL. The Mac we used to write this course does not have osquery. So we ran the queries in `sqlite3` against stand-in tables with the same column names and toy rows. We invented the paths and names, patterned on Microsoft's 2026 report. In osquery, the same queries run against live data.

The first query finds persistence whose program has no Developer ID identity. The second query finds a password check and shows who launched it. The check is `dscl . -authonly`, which Microsoft observed stealers using to validate a stolen password.

```
-- 1. launchd jobs whose program is unsigned or has no Team ID
SELECT l.label, s.signed, s.team_identifier AS team
FROM launchd l
JOIN signature s ON s.path = COALESCE(NULLIF(l.program,''),
     substr(l.program_arguments, 1, instr(l.program_arguments || ' ', ' ') - 1))
WHERE l.path NOT LIKE '/System/%' AND l.path NOT LIKE '/Library/Apple/%'
  AND (s.signed = 0 OR s.team_identifier = '');

label                      signed  team
-------------------------  ------  ----
com.google.keystone.agent  1
com.finder.helper          0

-- 2. dscl -authonly with parent and grandparent
SELECT c.pid, p.path AS parent, g.path AS grandparent, c.cmdline
FROM es_process_events c
LEFT JOIN es_process_events p ON p.pid = c.parent
LEFT JOIN es_process_events g ON g.pid = p.parent
WHERE c.path = '/usr/bin/dscl' AND c.cmdline LIKE '%-authonly%';

pid  parent   grandparent         cmdline
---  -------  ------------------  -------------------------
510  /bin/sh  /usr/bin/osascript  dscl . -authonly ana ****
```
*Real sqlite3 output on toy rows. A path filter removes Apple's own jobs, because Apple platform binaries have no Team ID either. The real Google updater carries a signature with Google's Team ID. A keystone label with an empty Team ID is the masquerade from lesson 10.*

**Animation: Which data source sees which technique (simplified)**
1. 1 means the source records that step directly. Simplified model: real coverage depends on configuration, and exec only shows a command line, not intent.
2. Process execution events (with full command lines and parents) cover the most steps of a stealer: curl, osascript, dscl, security, zip.
3. Persistence shows up three ways: the exec that wrote it, the BTM event when it registers, and osquery's launchd table on the next scan.
4. Some steps have exactly one witness: a TCC permission change only appears as tcc_modify. Lose that event source and the step is invisible.

**Detection ideas that come straight from public reports.** Each idea is a starting point to tune against your own baseline, not a finished rule.

- Terminal or a shell whose ancestry starts at a browser or chat app, followed within seconds by `curl` and `osascript` or `bash`. Microsoft's ClickFix guidance says: "flag unusual sequences of macOS utilities (curl, Base64, Gunzip, osascript, and dscl)".
- `dscl . -authonly` run by anything other than your admin tooling.
- New `launchd` jobs or BTM items whose program has no Team ID, or a `com.apple.*` label on a non-Apple binary.
- A nested `.app` whose Team ID differs from its parent bundle (XCSSET, lesson 8).
- Any `gatekeeper_user_override` or `tcc_modify` that grants Full Disk Access, Accessibility or Screen Recording.
- A Team ID from a vendor advisory (3CX's was `33CF4654HL`, lesson 17) in `signature`.

> **warn:** Mac fleets are full of developers who run curl, shells and unsigned tools all day. Rules that fire on "osascript ran" overload a SOC (security operations center) with alerts. Base detections on combinations and ancestry (browser to Terminal to curl to osascript to dscl). Also base them on things legitimate tools rarely do, such as a script that validates a user's password.

**Quiz:** Your EDR shows `/usr/bin/dscl . -authonly ana` whose grandparent is `osascript`, launched from Terminal two seconds after a paste. What is the best reading?
A. Routine directory lookup
B. Likely a script validating a password the user just typed into a fake prompt: escalate
C. A macOS update
D. Harmless because dscl is Apple-signed

*Answer:* B. Likely a script validating a password the user just typed into a fake prompt: escalate. Microsoft observed stealers validating captured passwords with dscl -authonly. Apple-signed tools used in an attacker's sequence are living-off-the-land (abusing tools already on the system). The ancestry is what makes this dscl call suspicious.

**Quiz:** Which osquery table would you join to `launchd` to find persistence items without a Developer ID?
A. sip_config
B. unified_log
C. gatekeeper
D. signature

*Answer:* D. signature. The signature table returns signed, identifier, team_identifier and authority for a path. So a join on the job's program shows who signed the program, if anyone did.

## Lesson 14: Managing a Mac fleet: MDM, profiles and declarative management

Everything so far was about one Mac. Companies run thousands. The controls only help if every Mac has them on, with the same settings, and you can prove it. Keeping a fleet in that state is **device management**.

Apple's [introduction](https://support.apple.com/guide/deployment/intro-to-device-management-depc0aadd3fe/web) describes a device management service as one that lets IT "securely and remotely configure devices by sending configurations, profiles, and commands". The service also lets IT update software, monitor compliance, and remotely wipe or lock devices. People usually call it **MDM** (mobile device management), for Macs as well as phones.

A tiny example: a company ships a new laptop straight to an employee. The employee turns it on and connects to Wi-Fi. The laptop already knows that it belongs to the company. The laptop enrols itself, turns on FileVault, and installs and approves the EDR system extension. The employee never sees an admin password.

**Animation: Zero-touch setup with Automated Device Enrollment**
1. The organisation bought the Mac; its serial number is assigned to the company's MDM server in Apple Business (or Apple School Manager).
2. At first boot Setup Assistant asks Apple whether this device belongs to an organisation and gets the MDM enrollment details.
3. The Mac enrols. MDM can hold it in Setup Assistant until critical configuration is applied, and can prevent the user removing management later.
4. Optionally the user signs in at the company identity provider (IdP, the single sign-on service); Platform SSO can create the local account from it.
5. From now on the Mac reports status and receives new policy. Removing management is blocked for supervised Macs.

**Enrollment matters for security.** Apple's [Automated Device Enrollment page](https://support.apple.com/guide/deployment/automated-device-enrollment-management-dep73069dd57/web) lists options that only organisation-owned, supervised devices get:

- *Prevent unenrollment*: "this prevents unenrollment from System Settings as well as from the profiles command-line tool".
- *Hold device in Setup Assistant* until critical configuration or apps finish installing.
- A minimum OS version, enforced during enrollment (macOS 14 or later).
- *Enforce FileVault* during setup, with the recovery key escrowed to the service.

A user-enrolled personal Mac gets far less control, by design.

**Configuration profiles** are signed plists of **payloads**. Each payload manages one area. A security team touches these payloads most:

- **Privacy Preferences Policy Control** (lesson 7): pre-approve TCC services for the EDR and IT agents.
- **System Extensions**: allow the EDR's Endpoint Security extension by Team ID, so the Mac does not ask users.
- **Managed Login Items** (lesson 10): pre-approve your own agents, so new unknown items are easy to see.
- **FileVault**, **Firewall**, **Software Update** and restrictions such as a ban on the Gatekeeper override.

```
% profiles status -type enrollment
Enrolled via DEP: No
MDM enrollment: No
```
*Real output on this course's lab Mac, a personal unmanaged machine. On an organisation-owned Mac with automatic enrollment, you would expect Yes for both ("DEP" in the output refers to that automated enrollment). If an attacker removes a profile, Endpoint Security reports profile_remove.*

**Declarative device management (DDM).** Classic MDM is command and poll. The server sends a command, then asks again later whether the command worked. Apple's [DDM introduction](https://support.apple.com/guide/deployment/intro-to-declarative-device-management-depb1bab77f8/web) describes the newer model: "you define the target configuration state of a device and the device autonomically attempts to achieve and maintain that state". Status reports reach the server proactively, "without having to poll the device".

For security, DDM gives faster detection of drift (a device that moves away from its policy). If FileVault or a required OS version falls out of policy, the device reports the change.

DDM also carries software update enforcement: deadlines, deferrals and minimum versions. Patch speed is the control behind every CVE in this course.

> **tip:** Do not build baselines from scratch. NIST runs the macOS Security Compliance Project (mSCP) with other US agencies. From a chosen benchmark, mSCP generates configuration profiles, DDM declarations, documentation and compliance-check scripts. Its rules map to NIST SP 800-53 (lesson 18).

**Quiz:** A user on a supervised Mac with Automated Device Enrollment runs `sudo profiles remove` on the MDM enrollment profile. What does Apple's documentation say happens?
A. macOS prevents removal, both from System Settings and from the profiles tool
B. The removal succeeds, since the user is an admin
C. macOS wipes the Mac
D. macOS turns off only FileVault

*Answer:* A. macOS prevents removal, both from System Settings and from the profiles tool. Prevent unenrollment applies to supervised devices. The option blocks removal from System Settings and from the profiles command-line tool. For this reason, organisation-owned Macs should use Automated Device Enrollment.

**Quiz:** What is the main difference between declarative device management and classic MDM commands?
A. DDM works only on iPhone
B. DDM does not need enrollment
C. DDM sends a desired state that the device maintains and reports on proactively, instead of the server issuing commands and polling
D. DDM replaces FileVault

*Answer:* C. DDM sends a desired state that the device maintains and reports on proactively, instead of the server issuing commands and polling. Apple's DDM introduction says the device autonomically achieves and maintains the declared state. The device also reports status changes without the server polling.

## Lesson 15: FileVault, secure boot and startup security

A stolen laptop is the oldest Mac incident there is. Two controls decide whether the thief gets data or only hardware. The first is **FileVault** encryption. The second is the **secure boot** chain, which stops a modified OS from asking for the password.

Apple's [FileVault page](https://support.apple.com/guide/security/volume-encryption-with-filevault-sec4c6dc1b6e/web) gives the mechanism. FileVault uses **AES-XTS** on whole volumes. AES-XTS is the Advanced Encryption Standard in XTS mode, a mode built for encrypting storage.

Some Macs encrypt every internal APFS (Apple File System) volume even with FileVault off. These Macs are Apple silicon Macs and Intel Macs with Apple's T2 security chip. The difference is who holds the key.

- With FileVault off, only the hardware UID inside the **Secure Enclave** protects the volume key. The Secure Enclave is Apple's isolated security coprocessor.
- With FileVault on, the user's password *combined with* that hardware UID protects the volume key. In this state, "encryption keys are never directly exposed to the CPU".

**Animation: FileVault's key hierarchy on Apple silicon (simplified)**
1. The volume encryption key encrypts the data. It never changes when the password changes, so no re-encryption is needed.
2. FileVault off: the volume key is wrapped using only the hardware UID. Remove the SSD and it is useless elsewhere, but this Mac unlocks it at boot without a password.
3. FileVault on: the KEK needs the user's password combined with the UID. Turning it on is instant because the data was already encrypted; an anti-replay mechanism retires the old UID-only key.
4. Brute force must happen on this Mac, through the Secure Enclave, because the UID never leaves it. Deleting the volume key wipes the volume instantly.

```
% fdesetup status
FileVault is On.
```
*Real output, read-only. Scripts and MDM also use fdesetup to check status. We do not turn FileVault on or off here.*

**Fleet FileVault.** Apple's [management page](https://support.apple.com/guide/deployment/manage-filevault-with-device-management-dep0a2cb7686/web) describes how to require FileVault during Setup Assistant. The page also describes how to escrow the **personal recovery key** to the MDM service. With that key, IT can unlock a Mac when someone forgets their password or leaves.

On macOS 26.4 or later, FileVault turns on during Setup Assistant by default, the page notes. Organisations still use management to escrow the key and to stop users from turning FileVault off. Companies lose their own data when only the departed employee knew the recovery key.

**Secure boot on Apple silicon.** Apple's [startup security page](https://support.apple.com/guide/security/startup-disk-security-policy-control-sec7d92dc49f/web) defines three policies:

- **Full Security** (default): like iPhone, the Mac requests a signature "personalized" with its chip ID (ECID, Exclusive Chip Identification) from Apple's signing server. So only current, Apple-signed macOS for *this* Mac boots. The policy also blocks rollback to old vulnerable versions.
- **Reduced Security**: accepts Apple's global signature, valid on any Mac. So older macOS versions can run and, if chosen, third-party kernel extensions. It gives no rollback protection. Set it from recoveryOS.
- **Permissive Security**: set only with command-line tools, for users who accept "a much more insecure state". The boot chain still checks signatures, but it accepts locally signed boot objects such as a custom kernel.

> **key:** The SSV, SIP and FileVault protect each other. Apple notes that the system will not let a user turn off the signed system volume while FileVault is on. The reason: a tampered OS could capture the password at next boot. A baseline should require Full Security, SIP, SSV and FileVault together. MDM should report any Mac that drops one of them.

**Quiz:** A Mac with Apple silicon has FileVault off. A thief removes nothing and only boots the Mac. What protects the data?
A. The data is unencrypted
B. The thief needs the recovery key
C. The Secure Enclave refuses to boot
D. The volume is encrypted, but only the hardware UID protects the key, so the Mac unlocks it at boot; only the login password blocks the thief

*Answer:* D. The volume is encrypted, but only the hardware UID protects the key, so the Mac unlocks it at boot; only the login password blocks the thief. Apple says that with FileVault off, only the hardware UID protects the volume key. The disk is useless in another Mac. But on this Mac, nothing cryptographic depends on the user's password.

**Quiz:** Why does Full Security ask Apple's server for a personalised signature at install time?
A. To track users
B. Because Macs have no Secure Enclave
C. To speed up boot
D. So a signature works only for this Mac's chip, which blocks replaying an older, vulnerable signed macOS

*Answer:* D. So a signature works only for this Mac's chip, which blocks replaying an older, vulnerable signed macOS. Personalised signatures include the ECID, and the boot chain checks them. Per Apple's startup security page, this check gives protection against rollback that global signatures lack.

## Lesson 16: Case: Atomic Stealer and the paste-into-Terminal era

Most Mac compromises that a corporate SOC sees are not exploits. They are **information stealers**. An information stealer is malware that grabs passwords, browser cookies, keychain data and cryptocurrency wallets in minutes and sends them away. The best known one is **Atomic macOS Stealer (AMOS)**.

On 26 April 2023, the research team of Cyble, a threat intelligence company, [described AMOS](https://cyble.com/blog/threat-actor-selling-new-atomic-macos-amos-stealer-on-telegram/). AMOS was for sale on Telegram as a service at USD 1,000 per month. The price included a web panel and a DMG installer.

The sample that Cyble analysed was a `Setup.dmg` that held a Go program. When the program ran, it showed **a fake password prompt** to get the user's macOS password. Then it extracted keychain passwords. The **keychain** is the encrypted store in macOS for passwords, keys and login tokens. Each user gets a default one. The program also took these items:

- files from Desktop and Documents
- browser autofill, passwords, cookies and card data
- crypto wallets

Finally, it zipped everything and sent it out.

**Animation: How AMOS delivery moved as macOS defences moved**
1. 2023: fake app DMGs (Cyble's sample was Setup.dmg). The user opens an unsigned app, clicks past Gatekeeper and types their password into a fake dialog.
2. August 2024: Apple announces that macOS Sequoia removes the Control-click override, so an unnotarized app now needs a trip to System Settings. Fake DMGs keep circulating.
3. Early 2026: Microsoft notes earlier waves used DMGs and now tracks ClickFix pages telling users to paste a Terminal command; nothing is quarantined, so Gatekeeper is never asked. Dates simplified.
4. 2026: macOS 26.4 adds a Terminal paste warning, pasteboard command blocking and AppleScript scanning (exact release timing simplified here).

**The 2026 chain.** In a [May 2026 analysis](https://www.microsoft.com/en-us/security/blog/2026/05/06/clickfix-campaign-uses-fake-macos-utilities-lures-deliver-infostealers/), Microsoft studied ClickFix campaigns that deliver AMOS, SHub and Macsync. The analysis explains why delivery moved. App bundles opened through Finder may face Gatekeeper's code signing and notarization checks. But "scripts downloaded and launched directly through Terminal (for example, by using osascript or shell interpreters) don't undergo the same evaluation."

Lure pages told users to paste an encoded command. Some of these pages were fake troubleshooting posts.

Microsoft describes these stages:

1. A loader fetches an AppleScript payload. The loader runs the payload in memory with `osascript`, the command-line runner for AppleScript (Apple's scripting language).
2. The script asks for the user's password. It checks the password with `dscl . -authonly`.
3. The script copies keychain databases, browser data and wallets. The keychain databases then give up stored website passwords and Wi-Fi credentials.
4. The script zips the data under `/tmp` and uploads it with `curl`.
5. The script may add a LaunchAgent.

**Animation: One ClickFix infection, with the evidence each step leaves**
1. A fake fix page tells the user to paste an encoded command. On macOS 26.4 or later a user who has not opened Terminal in 30 days and has no developer tools sees a warning.
2. The command fetches a script with curl and pipes it to osascript: no file, no Gatekeeper.
3. A dialog asks for the password; dscl -authonly checks it before the attacker uses it.
4. Keychain, browser and wallet files are zipped and uploaded; a LaunchAgent may be added.
5. ES exec events captured each child (curl, osascript, sh, dscl, zip) with command lines: a full trail if anyone collects it.

**Apple's answer.** On macOS 26.4 or later, Apple's [Terminal and script protections](https://support.apple.com/guide/security/terminal-and-script-protections-sece3b202c4b/web) add three layers:

- **Paste warning**: macOS shows a warning when a user pastes from a browser, Messages, Mail or a similar app. The warning applies only to users who have not opened Terminal in 30 days and have no developer tools.
- **Pasteboard command blocking**: XProtect traces the process tree of a pasted command in any terminal. XProtect checks network artefacts against Apple's Safe Browsing service and can block known malware behaviour.
- **AppleScript scanning**: macOS scans every AppleScript and JXA (JavaScript for Automation) execution, even from memory.

The paste warning skips developers on purpose. Developers are the people most likely to paste commands, so fleet detection still matters.

**Defender's view.**

- **Prevent**: train users on one rule: no legitimate fix asks you to paste a command into Terminal. Keep macOS current to get the 26.4 protections. Restrict who has local admin.
- **Detect**: watch for the process ancestry browser, Terminal, curl, osascript, dscl. Watch for `osascript` making network connections. Watch for zip archives in `/tmp` followed by an upload, and for new LaunchAgents (lessons 10 and 13). ATT&CK: [T1059.002](https://attack.mitre.org/techniques/T1059/002/) AppleScript, [T1056.002](https://attack.mitre.org/techniques/T1056/002/) GUI Input Capture, [T1555.001](https://attack.mitre.org/techniques/T1555/001/) Keychain.
- **Respond**: treat every credential on the Mac as stolen.
  1. Reset the macOS and SSO passwords.
  2. Revoke browser sessions and OAuth tokens (the access tokens that apps keep after you sign in). Stolen cookies bypass MFA (multi-factor authentication).
  3. Rotate SSH and cloud keys.
  4. Move crypto funds.
  5. Reimage the Mac.

> **warn:** A password reset alone is not enough after a stealer. Stolen browser session cookies let the attacker into SaaS apps without the password or MFA. The cookies keep working until someone revokes those sessions on the server side.

**Quiz:** Why did stealer operators move from fake app DMGs to "paste this into Terminal"?
A. Terminal commands run as root automatically
B. DMGs no longer open on macOS
C. Commands typed by the user and scripts piped into osascript skip the Gatekeeper and notarization checks that quarantine triggers
D. Terminal disables XProtect

*Answer:* C. Commands typed by the user and scripts piped into osascript skip the Gatekeeper and notarization checks that quarantine triggers. Microsoft's analysis states the reason directly. Scripts launched from Terminal do not get the Gatekeeper evaluation that app bundles opened from Finder may get. Also, Sequoia had made it harder to override Gatekeeper for apps.

**Quiz:** A user ran an AMOS-style command an hour ago. Which response step do teams miss most often?
A. Reimaging the Mac
B. Changing the Wi-Fi password
C. Running Disk Utility
D. Revoking active browser sessions and tokens for SaaS apps, since stolen cookies work without the password

*Answer:* D. Revoking active browser sessions and tokens for SaaS apps, since stolen cookies work without the password. Stealers take cookies and tokens as well as passwords. A password reset does not end an existing session. Revoke sessions at the identity provider and in key SaaS apps.

## Lesson 17: Case: 3CX, a notarized app with a poisoned library

What if the malicious app *really* comes from the vendor, correctly signed and notarized? In March 2023, that happened to **3CX**. 3CX is a business phone (VoIP, voice over IP) software company. Its desktop app runs on Windows and macOS.

The case was a supply chain attack: the attacker compromised the vendor, so the vendor's normal releases carried the malware. The supply chain side started with an earlier trojanised trading app, X_TRADER, on an employee's PC. That app led into 3CX's build environments. Here we follow the macOS evidence.

[Jamf Threat Labs](https://www.jamf.com/blog/3cx-supply-chain-attack/) reported that the compromised macOS builds contained a malicious library, `libffmpeg.dylib`. The app loaded the library dynamically at run time. At the time of the Jamf analysis, the app "was signed by 3CX and notarized by Apple with the teamid 33CF4654HL". Apple then revoked the notarized code.

**Animation: How a trusted Mac app carried a backdoor**
1. Mandiant: credentials stolen via a trojanised X_TRADER let the attacker reach 3CX's build environments; the macOS build server was backdoored with POOLRAT (a macOS backdoor), persisting through Launch Daemons.
2. Builds from that server included a malicious libffmpeg.dylib inside the app bundle. Signed with 3CX's real Developer ID, so library validation saw the right Team ID.
3. The app was notarized: the automated scan found nothing it knew. Gatekeeper on customer Macs accepted it.
4. Installed through normal updates, the library wrote files under the app's Application Support folder and fetched a second stage, UpdateAgent, from attacker servers (Jamf).

Every Mac control in lessons 2 to 5 behaved exactly as designed, and still let the malware through:

- The signature was valid (3CX's own).
- Library validation passed (same Team ID).
- Notarization passed (unknown code).
- XProtect had no signature yet.

Mandiant's [investigation](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise/) also looked at the macOS **build server**. The attacker's own persistence there used Launch Daemons, the T1543.004 technique from lesson 10. The build server was the machine that should have been most protected.

Jamf published indicators of compromise (files and hashes that show an infection):

- the second stage at `~/Library/Application Support/3CX Desktop App/UpdateAgent`
- `.main_storage`, `.session-lock` and `config.json` in the same folder
- the SHA-1 hashes of the dylib and UpdateAgent

```
-- osquery hunt for 3CX exposure (not run here: no osquery on this Mac)
-- 1. Is the app present, and with which signer?
SELECT path, team_identifier, authority
FROM signature
WHERE path = '/Applications/3CX Desktop App.app';

-- 2. Any of Jamf's file indicators in any user's home?
SELECT path, size, mtime
FROM file
WHERE path LIKE '/Users/%/Library/Application Support/3CX Desktop App/%'
  AND filename IN ('UpdateAgent', '.main_storage', '.session-lock');
```
*Columns follow osquery's signature and file table definitions. The file table needs a path constraint with LIKE patterns, as shown.*

**Response at fleet scale.** Jamf recommended a block by Team ID, which stops every version at once. A Santa Team ID rule or an EDR block works the same way. Then follow these steps:

1. **Scope**: find who had the app, which versions they had, and which Macs have the UpdateAgent indicator.
2. **Contain**: block Team `33CF4654HL` until the vendor ships a clean build. Block known command-and-control domains.
3. **Eradicate**: remove the app and its Application Support folder. Reimage Macs where the second stage ran.
4. **Learn**: build an inventory of every Team ID in the fleet with the `signature` table. That inventory lets you answer "do we run this?" in minutes.

> **key:** Signatures and notarization establish *origin*, not *innocence*. Sometimes an attacker compromises the origin itself. Then detection has to come from behaviour, such as a phone app that downloads and runs a second-stage binary. It also has to come from fast blocking of the whole Team ID.

**Quiz:** Why did library validation not stop the malicious libffmpeg.dylib?
A. Library validation is off for Electron apps
B. Gatekeeper loaded the dylib
C. SIP was off on customer Macs
D. 3CX's own build signed the dylib with the same Team ID as the app

*Answer:* D. 3CX's own build signed the dylib with the same Team ID as the app. Library validation refuses libraries from other teams. A compromised build pipeline signs the malicious library with the vendor's own identity, so the check passes.

**Quiz:** Once the advisory came out, which single control would have stopped every trojanised 3CX version on your fleet fastest?
A. A Team ID block rule (Santa, EDR or MDM) for 33CF4654HL
B. Waiting for an XProtect update
C. Turning on FileVault
D. Removing the quarantine attribute

*Answer:* A. A Team ID block rule (Santa, EDR or MDM) for 33CF4654HL. A Team ID rule matches every build that the developer signed. Jamf recommended this approach. Hash-based blocks miss other versions, and waiting for Apple leaves a window of exposure.

## Lesson 18: A Mac hardening baseline, and where to practise

Put the course together as a baseline. A baseline is a written list of settings that every company Mac must have, checked automatically. The **macOS Security Compliance Project** ([mSCP](https://github.com/usnistgov/macos_security)) is the public starting point. mSCP is a joint project of NIST and other US government IT security staff.

You choose a benchmark, and mSCP generates configuration profiles, DDM declarations, documentation and compliance scripts. mSCP maps each rule to NIST SP 800-53. Its rules include `os_sip_enable`, `os_gatekeeper_enable`, `system_settings_gatekeeper_override_disallow`, `os_authenticated_root_enable`, `system_settings_firewall_enable` and FileVault enforcement.

Before you trust a fleet report, check one Mac by hand. The script below only reads state. It uses no `sudo` and changes nothing:

```
#!/bin/bash
# Read-only Mac posture check: no sudo, changes nothing.
echo "macOS:      $(sw_vers -productVersion)"
echo "SIP:        $(csrutil status | sed 's/.*status: //')"
echo "SSV:        $(csrutil authenticated-root status | sed 's/.*status: //')"
echo "Gatekeeper: $(spctl --status)"
echo "FileVault:  $(fdesetup status)"
echo "XProtect:   $(xprotect version)"
echo "Firewall:   $(/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate)"
echo "MDM:        $(profiles status -type enrollment | tr '\n' ' ')"

$ ./posture.sh
macOS:      26.7.1
SIP:        enabled.
SSV:        enabled
Gatekeeper: assessments enabled
FileVault:  FileVault is On.
XProtect:   Version: 5342 Installed: 2026-05-09 04:44:25 +0000
Firewall:   Firewall is disabled. (State = 0)
MDM:        Enrolled via DEP: No MDM enrollment: No
```
*Real output from the personal Mac used to write this course.*

**Animation: The lab Mac against a simple baseline (1 = meets it)**
1. Read straight from the script: SIP, SSV, Gatekeeper and FileVault are all on.
2. Firewall off (mSCP's system_settings_firewall_enable would flag it) and no MDM, so nobody else would ever see this report.
3. XProtect fails too: its install date is 9 May 2026, six months before this run, though macOS checks daily. This Mac has automatic security responses and system files turned off, which mSCP flags.

**A baseline for a company Mac fleet**, collecting every lesson:

1. Organisation-owned Macs in Automated Device Enrollment, supervised, unenrollment prevented (lesson 14).
2. Full Security boot policy, with SIP and SSV on. Alert on any Mac that reports otherwise (lessons 6, 15).
3. FileVault on, with escrowed recovery keys (lesson 15).
4. Gatekeeper on, with the override disallowed where the business allows. Allow the App Store and identified developers (lessons 3, 4).
5. OS and XProtect updates enforced through DDM, with deadlines. Automatic security responses on (lessons 5, 14).
6. An ES-based EDR or Santa, deployed and pre-approved. PPPC grants limited to IT and security agents (lessons 7, 12).
7. Managed Login Items for your own agents. Alert on all others (lesson 10).
8. Logs and ES events shipped off the Mac. Detections for paste-and-run, dscl -authonly, new LaunchAgents and TCC grants (lessons 11, 13, 16).
9. A Team ID inventory to answer advisories in minutes (lesson 17).
10. Standard (non-admin) accounts for daily work, so a stolen password does not also unlock /Library.

**Where to practise, legally.** The author ran everything in this course read-only, on a Mac that they own. You can do the same:

- Build your own toy app. Repeat lessons 2, 3, 9, 10, 11 and 12 in a scratch folder: `codesign`, `spctl`, `syspolicy_check`, `plutil`, `xattr`, `eslogger --list-events`, and `log show` on your own subsystem.
- Use a throwaway macOS virtual machine for anything that needs `sudo`, turns off protections or runs samples. Apple documents [running macOS in a virtual machine on Apple silicon](https://developer.apple.com/documentation/virtualization/running-macos-in-a-virtual-machine-on-apple-silicon) with its Virtualization framework.
- Read mSCP's rule files to see how mSCP checks and fixes each control. Try [osquery](https://osquery.io/) against your own Mac.
- Practise the investigation side on [Blue Team Labs Online](https://blueteamlabs.online/) and the security exercises at [CyLab Security Academy](https://cylabacademy.org/).

Only test Macs that you own or have written permission to test. Never run real malware outside an isolated VM.

> **key:** A Mac is well defended when every control from this course is on, managed and observed:
> 
> - on by default (SIP, SSV, XProtect)
> - switched on and escrowed (FileVault)
> - constrained by policy (Gatekeeper, PPPC, login items)
> - watched (Endpoint Security, logs, osquery)
> 
> Most real compromises came through the gap between "on" and "watched".

**Quiz:** Your fleet report says 4% of Macs show `SIP: disabled`. What is the right first response?
A. Ignore it: SIP is only for developers
B. Turn off Gatekeeper on those Macs
C. Treat each as a finding: find why (developer exception or tampering), re-enable SIP through recoveryOS, and check those Macs for kernel extensions or system modifications
D. Delete the MDM profile

*Answer:* C. Treat each as a finding: find why (developer exception or tampering), re-enable SIP through recoveryOS, and check those Macs for kernel extensions or system modifications. You can turn SIP off only from recoveryOS. So each case is a deliberate action by someone with physical or admin access. Some cases are legitimate developer exceptions. All cases need an owner and a check.

**Quiz:** Which item on the baseline most directly limits damage when a stealer gets a user's password?
A. Firewall stealth mode
B. Turning on Bluetooth
C. Standard (non-admin) accounts for daily work
D. XProtect remediators

*Answer:* C. Standard (non-admin) accounts for daily work. With a standard account, the stolen password cannot install LaunchDaemons, change system settings or approve system extensions. The password still exposes the user's own data. So you also need the session revocation from lesson 16.

## Sources

- [Apple Platform Security: Gatekeeper and runtime protection in macOS](https://support.apple.com/guide/security/gatekeeper-and-runtime-protection-sec5599b66df/web)
- [Apple Platform Security: Protecting against malware in macOS](https://support.apple.com/guide/security/protecting-against-malware-sec469d47bd8/web)
- [Apple Platform Security: Terminal and script protections](https://support.apple.com/guide/security/terminal-and-script-protections-sece3b202c4b/web)
- [Apple Platform Security: System Integrity Protection](https://support.apple.com/guide/security/system-integrity-protection-secb7ea06b49/web)
- [Apple Platform Security: Signed system volume security](https://support.apple.com/guide/security/signed-system-volume-security-secd698747c9/web)
- [Apple Platform Security: Controlling app access to files in macOS](https://support.apple.com/guide/security/controlling-app-access-to-files-secddd1d86a6/web)
- [Apple Platform Security: Volume encryption with FileVault in macOS](https://support.apple.com/guide/security/volume-encryption-with-filevault-sec4c6dc1b6e/web)
- [Apple Platform Security: Startup Disk security policy control (Apple silicon)](https://support.apple.com/guide/security/startup-disk-security-policy-control-sec7d92dc49f/web)
- [Apple Platform Security: Securely extending the kernel in macOS](https://support.apple.com/guide/security/securely-extending-the-kernel-sec8e454101b/web)
- [Apple Developer: Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)
- [Apple Developer: Hardened Runtime](https://developer.apple.com/documentation/security/hardened-runtime)
- [Apple Developer: Endpoint Security](https://developer.apple.com/documentation/endpointsecurity)
- [Apple Developer: Logging (unified logging system)](https://developer.apple.com/documentation/os/logging)
- [Apple DTS (Quinn): Resolving Trusted Execution Problems](https://developer.apple.com/forums/thread/706442)
- [Apple Platform Deployment: Manage login items and background tasks on Mac](https://support.apple.com/guide/deployment/manage-login-items-background-tasks-mac-depdca572563/web)
- [Apple Platform Deployment: Privacy Preferences Policy Control payload](https://support.apple.com/guide/deployment/privacy-preferences-policy-control-payload-dep38df53c2a/web)
- [Apple Platform Deployment: Intro to declarative device management](https://support.apple.com/guide/deployment/intro-to-declarative-device-management-depb1bab77f8/web)
- [Microsoft: Shrootless, a macOS SIP bypass (CVE-2021-30892)](https://www.microsoft.com/en-us/security/blog/2021/10/28/microsoft-finds-new-macos-vulnerability-shrootless-that-could-bypass-system-integrity-protection/)
- [Microsoft: powerdir, a macOS TCC bypass (CVE-2021-30970)](https://www.microsoft.com/en-us/security/blog/2022/01/10/new-macos-vulnerability-powerdir-could-lead-to-unauthorized-user-data-access/)
- [Jamf: Zero-day TCC bypass discovered in XCSSET malware (CVE-2021-30713)](https://www.jamf.com/blog/zero-day-tcc-bypass-discovered-in-xcsset-malware/)
- [TechCrunch: Apple mistakenly approved a widely used malware to run on Macs (Shlayer, 2020)](https://techcrunch.com/2020/08/31/apple-notarized-mac-malware/)
- [Cyble: Threat actor selling new Atomic macOS (AMOS) Stealer on Telegram (2023)](https://cyble.com/blog/threat-actor-selling-new-atomic-macos-amos-stealer-on-telegram/)
- [Microsoft: ClickFix campaign uses fake macOS utilities lures to deliver infostealers (2026)](https://www.microsoft.com/en-us/security/blog/2026/05/06/clickfix-campaign-uses-fake-macos-utilities-lures-deliver-infostealers/)
- [Jamf Threat Labs: 3CX supply-chain attack (macOS)](https://www.jamf.com/blog/3cx-supply-chain-attack/)
