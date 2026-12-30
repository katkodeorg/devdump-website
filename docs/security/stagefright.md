# Stagefright: an MMS that Android parsed before you saw it (2015)

Integer overflows in Android's native media library meant a crafted video could corrupt memory in the privileged media server. Because messaging apps processed MMS media on arrival, a phone number was enough. The fallout changed how Android ships patches.

## Affected

libstagefright in Android 2.2 and later before the July and August 2015 fixes (fixed in Nexus build LMY48I); Zimperium estimated 95 percent of Android devices, about 950 million. Firefox before 38 also used the code.

## Story

Stagefright is the Android library that parses and plays media files such as MP4 video. It is written in C++ for speed and runs inside `mediaserver`, a system service with access to the camera, microphone and other hardware.

Joshua Drake of Zimperium examined its code in 2015 and found a cluster of memory-safety bugs, which became CVE-2015-1538, CVE-2015-1539 and five more CVEs. Drake reported them to Google along with patches, starting in early April 2015; Google applied them to internal branches within days and notified its partners by 25 June. On 27 July Zimperium went public with a warning, before Drake's Black Hat USA talk on 5 August, saying the bugs exposed "95% of Android devices, an estimated 950 million devices".

What made Stagefright famous was the delivery route. In Drake's words, media is "AUTOMATICALLY processed ON MMS RECEIPT": the default messaging apps of the time fetched an incoming MMS and parsed its video to build a preview, so an attacker needed only a phone number, and the victim did not have to tap anything. Google's August 2015 Nexus bulletin rated the MP4 bugs Critical, updated Hangouts and Messenger so media was not passed automatically to `mediaserver`, and shipped the fixes as part of its new monthly security bulletin process. In September, Google Project Zero published an analysis of one of the first patches that was itself incomplete on 32-bit devices, a flaw several parties, including Exodus Intel, had noticed.

## How it worked

MP4 files are made of nested chunks called **atoms**, each with a size and a type. Several atoms carry a count field, for example the number of entries in a table, and the parser allocates an array of that many entries. The count comes straight from the file, so the attacker chooses it.

CVE-2015-1538, in NVD's words, is an **integer overflow** in `SampleTable::setSampleToChunkParams` that lets remote attackers execute code "via crafted atoms in MP4 data that trigger an unchecked multiplication". On a 32-bit device, `count * sizeof(entry)` can exceed the largest value the size type holds and wrap around to a small number. The allocation succeeds with a small buffer, and code that later writes `count` entries runs off its end: a **heap overflow**. Drake's slides list four such overflows under CVE-2015-1538 (in the `stsc`, `ctts`, `stts` and `stss` atoms) and further overflows and underflows in other atoms.

The Android bulletin explains why the bugs were Critical rather than a crash: the code runs as the privileged `mediaserver`, which, although confined by SELinux, can reach audio and video streams and kernel driver interfaces that ordinary apps cannot. Drake's slides add that `mediaserver` restarts automatically when it crashes, and that the library runs "any time a thumbnail is rendered or metadata is needed", so an attacker can try repeatedly. Public analyses, including Project Zero's, describe how exploits shaped the heap to make an overflow reliable; this case file stops at the bug class.

## Timeline

- 2015-04: Joshua Drake sends Google a first set of patches for Stagefright bugs (early April); a second set follows in early May.
- 2015-06-25: Google has notified its Android partners of the issues by this date, per the August bulletin.
- 2015-07-27: Zimperium publishes its warning: remote code execution via MMS, an estimated 950 million devices exposed.
- 2015-08-05: Drake presents "Stagefright: Scary Code in the Heart of Android" at Black Hat USA.
- 2015-08-13: Google publishes the Nexus Security Bulletin for August 2015; builds LMY48I and later fix the bugs.
- 2015-09: Project Zero publishes an analysis of CVE-2015-3864, the incomplete first fix for the tx3g overflow on 32-bit devices, fixed in the September bulletin.
- 2015-10-01: NVD publishes CVE-2015-1538.

## Impact

The bugs were in code shipped on almost every Android device. Zimperium estimated 95 percent of devices, about 950 million, were exposed, and said versions before Jelly Bean were at most risk because of weaker exploit mitigations. Drake counted 11 or more ways for media to reach the library, from MMS and the browser to email, Bluetooth, NFC and SD cards.

The larger impact was on patching. Zimperium noted Android fixes traditionally took a long time to reach users, and that devices older than 18 months were unlikely to be updated at all. Drake's slides record the response: 30-day patch cycles announced by Google and Samsung, and the Zimperium Handset Alliance of carriers and vendors to speed up fixes.

## Fix

Update Android. Google's August 2015 Nexus bulletin lists the AOSP commits for each CVE; builds LMY48I or later fix them, and other manufacturers shipped the patches in their own updates. Firefox fixed its copy of the library in version 38, and Silent Circle's Blackphone in PrivatOS 1.1.7.

Google also cut the zero-click path: it updated Hangouts and Messenger "so that media is not automatically passed to vulnerable processes (such as mediaserver.)" Until patched, users could turn off automatic MMS retrieval, which Zimperium pointed users to; Drake's slides call it "not a silver bullet", with 10 or more other routes left.

Because one fix (for the `tx3g` atom) was itself incomplete on 32-bit builds, Google shipped a further fix in the September 2015 bulletin.

## Detection

For defenders, Stagefright was mainly an inventory problem: which devices in a fleet run an Android security patch level that predates the fixes, and which can still be updated at all. Mobile device management that reports OS and patch level is the tool.

The Android bulletin describes platform defences that help detect abuse: Verify Apps warns about or removes known malicious apps, including rooting tools that might be combined with a media bug, and SafetyNet monitors for harmful apps.

Drake's slides note that `mediaserver` restarts automatically after a crash, so repeated media server crashes after receiving media are a hint of attempted exploitation.

## Lessons

- Never multiply an untrusted count by a size without an overflow check. Use checked arithmetic or 64-bit math with explicit limits.
- Parsers of complex formats belong in a sandbox with few privileges, not in a service that can reach cameras and drivers.
- Automatic preview turns any parser bug into a zero-click bug. Treat thumbnailing of untrusted content as attack surface.
- Check your fix on every architecture: a check that holds on 64-bit can be bypassed on 32-bit, as CVE-2015-3864 showed.
- A patch only helps when it reaches devices. Shipping fixes monthly matters as much as writing them.

## Sources

- [NVD: CVE-2015-1538](https://nvd.nist.gov/vuln/detail/CVE-2015-1538)
- [Android: Nexus Security Bulletin, August 2015](https://source.android.com/docs/security/bulletin/2015-08-01)
- [AOSP commit 2434839: Fix integer overflow during MP4 atom processing](https://android.googlesource.com/platform/frameworks/av/+/2434839bbd168469f80dd9a22f1328bc81046398)
- [Zimperium: Experts Found a Unicorn in the Heart of Android](https://zimperium.com/blog/experts-found-a-unicorn-in-the-heart-of-android)
- [Joshua Drake: Stagefright, Scary Code in the Heart of Android (Black Hat USA 2015 slides)](https://www.blackhat.com/docs/us-15/materials/us-15-Drake-Stagefright-Scary-Code-In-The-Heart-Of-Android.pdf)
- [Google Project Zero: Stagefrightened?](https://googleprojectzero.blogspot.com/2015/09/stagefrightened.html)
