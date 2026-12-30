# FORCEDENTRY

A zero-click iMessage exploit that infected iPhones with NSO Group's Pegasus with no user action: a PDF disguised as a GIF hit an integer overflow in Apple's JBIG2 image decoder, and the exploit built a tiny computer out of image operations.

## Affected

Apple iOS and iPadOS before 14.8, macOS before Big Sur 11.6 and Catalina Security Update 2021-005, and watchOS before 7.6.2; reachable through iMessage with only a phone number or Apple ID.

## Story

In March 2021 the Citizen Lab at the University of Toronto examined the phone of a Saudi activist, who chose to remain anonymous, and found it had been hacked with NSO Group's Pegasus spyware. Re-analysing an iTunes backup of the phone months later, the researchers found files with a `.gif` extension in the iMessage attachments folder, sent just before the infection. Some were really Adobe PSD files that crashed an iMessage helper; four were PDF files containing a JBIG2 image stream.

Citizen Lab sent them to Apple on 7 September 2021. On 13 September Apple confirmed they contained a zero-day exploit, assigned CVE-2021-30860 and shipped iOS 14.8 the same day. Citizen Lab named it FORCEDENTRY, believed it had been in use since at least February 2021, and attributed it to NSO Group with high confidence from forensic artifacts it had seen only with Pegasus.

What made it notorious came later. In December 2021 Google Project Zero's Ian Beer and Samuel Gross published an analysis calling it "one of the most technically sophisticated exploits we've ever seen". It needed no click at all, and it ran its next stage on a small computer assembled from the logical operations of an old image compression format. In November 2021 Apple sued NSO Group, stating that attackers had created Apple IDs to send the malicious data, and the US government added NSO to its Entity List.

## How it worked

**The way in.** iMessage accepts GIFs and loops them. Project Zero found that very early in processing, before a message is shown, any attachment ending in `.gif` was passed to a helper process, `IMTranscoderAgent`, outside the BlastDoor sandbox Apple had added in iOS 14 to contain message parsing. That helper used CoreGraphics and ImageIO to re-render the image, and ImageIO guesses the real format from the content, ignoring the extension. A "fake GIF" therefore exposed more than 20 image codecs to a zero-click attack. FORCEDENTRY used a PDF.

**The bug.** CoreGraphics' PDF decoder includes a JBIG2 implementation derived from the open-source Xpdf. JBIG2 compresses black-and-white scans as a sequence of segments, including dictionaries of symbols. When a text region refers to several symbol dictionaries, the decoder adds up their sizes in a 32-bit counter, `numSyms`, and allocates an array of that many pointers. Project Zero calls it "a classic integer overflow": crafted references make the sum wrap to a small number, the buffer is too small, and filling it writes past its end. NVD classifies it as CWE-190.

**The weird machine.** JBIG2 has no scripting, but its refinement steps can combine bitmaps with AND, OR, XOR and XNOR. Project Zero explains that, after turning the overflow into out-of-bounds memory access, the exploit used over 70,000 segment commands to build a small computer architecture out of those logic operations, and ran the bootstrap for the next stage on it. Public analyses describe the memory shaping involved; it is not needed to understand the defence.

**The escape.** Project Zero's second post shows the sandbox escape used only logic bugs, abusing serialized `NSExpression` and `NSPredicate` objects that can call methods, with no memory corruption at all, so pointer authentication and memory tagging would not have stopped it.

## Timeline

- 2021-02: Citizen Lab believes FORCEDENTRY has been in use since at least February 2021.
- 2021-03: Citizen Lab examines a Saudi activist's phone and finds Pegasus; an iTunes backup is kept for analysis.
- 2021-09-07: After re-analysing the backup, Citizen Lab forwards the disguised .gif files to Apple.
- 2021-09-13: Apple confirms the zero-day, assigns CVE-2021-30860 and ships iOS 14.8, macOS 11.6 and watchOS 7.6.2; Citizen Lab publishes its report.
- 2021-09-20: iOS 15.0 removes the GIF code path from IMTranscoderAgent so GIF decoding happens inside BlastDoor (Project Zero).
- 2021-10-26: iOS 14.8.1 restricts the ImageIO formats reachable from IMTranscoderAgent (Project Zero).
- 2021-11: The US adds NSO Group to the Entity List, as Project Zero reports.
- 2021-11-23: Apple sues NSO Group, describes FORCEDENTRY in its complaint and notifies users who may have been targeted.
- 2021-12-15: Project Zero publishes part one of its analysis: the JBIG2 integer overflow and the logic-gate machine.
- 2022-03-31: Project Zero publishes part two: a sandbox escape built from logic bugs; iOS 15.1 had reduced NSExpression's power in response.

## Impact

FORCEDENTRY reached iPhones, Macs and Apple Watches through iMessage with no user interaction, and Citizen Lab says it circumvents BlastDoor, the protection Apple had built for exactly this kind of attack. Apple described it as used against "a small number of Apple users worldwide". Citizen Lab placed it in a series of zero-click exploits linked to NSO Group, after a 2019 WhatsApp calling bug (CVE-2019-3568) that Citizen Lab says NSO used against more than 1,400 phones and the 2020 KISMET iMessage exploit.

The case had legal and policy consequences. Project Zero quotes the US government's Entity List announcement, which says NSO's tools "enabled foreign governments to conduct transnational repression". Apple's lawsuit sought to ban NSO from using any Apple software, services or devices, and Apple pledged USD 10 million to support cybersurveillance researchers and advocates.

## Fix

Update to iOS and iPadOS 14.8, macOS Big Sur 11.6 or Catalina Security Update 2021-005, and watchOS 7.6.2 or later. Apple describes the fix as an integer overflow addressed with improved input validation.

Apple also reduced the attack surface, per Project Zero: iOS 14.8.1 restricted which image formats `IMTranscoderAgent` can decode, iOS 15.0 moved GIF decoding entirely inside BlastDoor, and iOS 15.1 restricted what serialized `NSExpression` objects can do, which closed off the sandbox escape technique. Apple notified the users it found may have been targeted and said it would do so whenever it discovers activity consistent with state-sponsored spyware. The engineering lesson is the reduction of code reachable from untrusted input.

## Detection

Citizen Lab found FORCEDENTRY by forensic analysis of a backup, not by catching it live. The signals were artifacts left on the device: attachments in `Library/SMS/Attachments` with a `.gif` extension that were really PSD or PDF files with JBIG2 streams, crashes of `IMTranscoderAgent`, and spyware traces Citizen Lab had seen only with Pegasus, including an incomplete-deletion bug in a usage database it calls CASCADEFAIL and the process name `setframed`.

For defenders, the practical routes are device forensics for people at elevated risk, attention to unexplained crashes of message-handling processes, and Apple's threat notifications. Delivery went through Apple's own iMessage service, whose servers Apple says were not compromised, which leaves network defenders little to see.

## Lessons

- Any parser reachable from an unsolicited message is a zero-click attack surface. Keep it small and run it inside the strictest sandbox you have.
- Do not let a file extension decide trust. If code sniffs the real format, every decoder it can reach is part of the attack surface.
- Check arithmetic used for allocation sizes. An overflow in a sum turns into an undersized buffer and a heap overflow.
- A sandbox boundary must cover every path. BlastDoor was bypassed by a side door that handled GIFs before the main parser.
- Logic bugs survive memory-safety mitigations. Deserializing objects that can call methods across a trust boundary is dangerous on its own.

## Sources

- [Citizen Lab: FORCEDENTRY, NSO Group iMessage zero-click exploit captured in the wild](https://citizenlab.ca/2021/09/forcedentry-nso-group-imessage-zero-click-exploit-captured-in-the-wild/)
- [Apple: About the security content of iOS 14.8 and iPadOS 14.8](https://support.apple.com/en-us/HT212807)
- [NVD: CVE-2021-30860](https://nvd.nist.gov/vuln/detail/CVE-2021-30860)
- [Project Zero (Beer and Gross): A deep dive into an NSO zero-click iMessage exploit, Remote Code Execution](https://projectzero.google/2021/12/a-deep-dive-into-nso-zero-click.html)
- [Project Zero (Beer and Gross): FORCEDENTRY, Sandbox Escape](https://projectzero.google/2022/03/forcedentry-sandbox-escape.html)
- [Apple Newsroom: Apple sues NSO Group to curb the abuse of state-sponsored spyware](https://www.apple.com/newsroom/2021/11/apple-sues-nso-group-to-curb-the-abuse-of-state-sponsored-spyware/)
- [Xpdf 4.06 source (JBIG2Stream.cc)](https://dl.xpdfreader.com/xpdf-4.06.tar.gz)
