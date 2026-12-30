# Mobile app security testing: OWASP MASVS and MASTG

Test Android and iOS apps the way MASVS and MASTG describe: packages, static and dynamic analysis, Frida, intents, providers, deep links, WebViews, biometrics, backend APIs and attestation.

Security · Core · 13 lessons · about 180 minutes · https://devdump.katkode.com/courses/mobile-app-security

Why it matters: Mobile pentest roles and OWASP MAS; eMAPT and GMOB; existing coverage is platform-level.

Prerequisites: [Wireless and mobile security](https://devdump.katkode.com/courses/wireless-mobile-security.md), [API security, OAuth and JWT](https://devdump.katkode.com/courses/api-oauth-jwt.md)

## What you will learn

- Choose MAS testing profiles from a threat model and name findings by MASVS control, MASWE weakness and MASTG test
- Unpack and decompile an APK, triage its manifest and inventory the endpoints an IPA or APK references
- Set up a lab device with a proxy and explain what Frida instrumentation can observe and change
- Find and fix exported-component, intent redirection, file-name and deep link flaws in Android and iOS apps
- Secure WebView bridges and explain the TikTok CVE-2022-28799 chain step by step
- Explain why biometric unlock must be crypto-bound, and write the Keystore and Keychain fixes
- Test what a backend enforces versus what the app hides, using the Grindr location cases
- Explain what App Attest and Play Integrity prove, verify them server-side, and state their limits

## Lesson 1: The attacker holds the phone: OWASP MAS and its threat model

A web application's code runs on a server you control. A mobile app's code runs on a phone you do not control: every string, every check and every hidden button ships to whoever installs it.

Tiny example. A coffee app gives 10 loyalty points per purchase. The redeem screen hides a *Redeem 500* button from users with fewer than 500 points. A tester points the phone at an intercepting proxy (a tool on their laptop that shows and can edit every request; lesson 4), sees the request `POST /redeem {"points": 500}`, and sends it from an account holding 20 points. If the server does not check the balance itself, the hidden button was never a control. The app decided what to *show*; only the server can decide what is *allowed*.

This course is about testing apps for mistakes like that one, using the standard the industry uses. The prerequisite course *Wireless and mobile security* introduced it in its storage and networking lessons: the **OWASP MAS** project (Mobile Application Security, from OWASP, the Open Worldwide Application Security Project). It has three parts:

- **MASVS**, the Mobile Application Security Verification Standard: *what must be true* of a secure app, as numbered controls.
- **MASWE**, the Mobile Application Security Weakness Enumeration: *what goes wrong*, as named weaknesses.
- **MASTG**, the Mobile Application Security Testing Guide: *how to check*, as techniques, tools and numbered tests.

The prerequisite course covered MASVS-STORAGE and MASVS-NETWORK (secrets on disk, TLS and pinning). We assume that and cover the rest.

MASVS groups its controls into eight areas:

- **STORAGE**: sensitive data at rest. **CRYPTO**: cryptography and key management.
- **AUTH**: authentication and authorization, including local authentication such as biometrics.
- **NETWORK**: data in transit.
- **PLATFORM**: interaction with the platform and other apps: IPC (inter-process communication), WebViews and the user interface.
- **CODE**: data processing, untrusted input and keeping the app and its components up to date.
- **RESILIENCE**: resistance to reverse engineering and tampering.
- **PRIVACY**: minimising, and being transparent about, personal data.

Each control is written `MASVS-AREA-n`, for example MASVS-PLATFORM-2: "The app uses WebViews securely."

**Animation: Who attacks a mobile app, and from where**
1. The app talks to its backend. Each attacker position on this map is a different threat, and each needs different tests.
2. Another app on the same phone can send the app intents, links and files. The sandbox keeps it out of the app's files, not out of the app's front doors.
3. A network attacker sits between app and API. The prerequisite course covered this one: TLS validation and pinning.
4. Someone with the device itself: a thief, a forensic examiner, or malware with root. They read files and memory directly.
5. The user is the attacker: they own the phone, can root it, decompile the app and change it while it runs. Cheaters and fraudsters live here.
6. And anyone can skip the app entirely and call the API with their own client. Whatever the app hides, the backend must still enforce.

Not every app needs defending against every position. MAS turns the map into **MAS Testing Profiles**, each with a stated attacker model:

- **MAS-L1** (Essential Security): "Other applications installed on the device are adversaries."
- **MAS-L2** (Advanced Security): "The operating system cannot be trusted, and attackers may have physical access to the device."
- **MAS-R** (Resilient Security): "The user of the device is an attacker, including reverse engineers and cheaters."
- **MAS-P** (Baseline Privacy): not attacker-centric; protects users' personal data.

The project's examples: a news app is L1+P; an ad-supported weather app adds R to protect ad revenue; a messenger or health app is L2+P; a banking or game app is L2+P+R. The old verification levels L1, L2 and R were reworked into profiles in the 2023 MASVS refactoring and the 2026 MASWE refactoring. Specialised profiles also exist, such as MAS-EUDIW for the EU Digital Identity Wallet.

**One finding, three ids.** Suppose a banking app unlocks its vault when a fingerprint callback says "success", without any key being involved (lesson 10). A report names it three ways:

- the **control** it breaks: MASVS-AUTH-2, "The app performs local authentication securely according to the platform best practices";
- the **test** that found it: MASTG-TEST-0327, *References to APIs for Event-Bound Biometric Authentication* (Android);
- the **weakness**: MASWE-0020, *Local Authentication Can Be Bypassed*, so developers can look up the general pattern.

You will also meet the **OWASP Mobile Top 10** (2024 edition: M1 Improper Credential Usage, M2 Inadequate Supply Chain Security, M3 Insecure Authentication/Authorization, M4 Insufficient Input/Output Validation, M5 Insecure Communication, M6 Inadequate Privacy Controls, M7 Insufficient Binary Protections, M8 Security Misconfiguration, M9 Insecure Data Storage, M10 Insufficient Cryptography). It is an awareness list of risks. MASVS is the testable standard; use the Top 10 to explain, MASVS and MASTG to test.

> **key:** Treat everything inside the app as readable and changeable by its user. The app's job is to protect the user's data from *other* parties (other apps, thieves, the network). Decisions about what a user is allowed to do belong on the server.

> **warn:** Misconception: "no root detection" is automatically a finding. MASVS states that the absence of resilience measures "does not in itself constitute a vulnerability". It matters only when the profile includes MAS-R, for example to protect against fraud or cheating.

**Quiz:** A mobile game sells in-game coins. The studio worries that players will modify the app to unlock paid items for free. Which MAS testing profile is aimed at that attacker?
A. MAS-L1, because other installed apps are the adversary
B. MAS-L2, because the operating system cannot be trusted
C. MAS-R, because the user of the device is the attacker
D. MAS-P, because coins are personal data

*Answer:* C. MAS-R, because the user of the device is the attacker. MAS-R's attacker model is the device's own user, including reverse engineers and cheaters. L1 and L2 protect the user from other parties; P is about personal data. Note that R only slows cheaters down: the coin balance itself must still live on the server.

**Quiz:** A tester's report on a news-reading app lists 'App does not detect rooted devices' as a high-severity finding. What is the best review comment?
A. Downgrade or drop it: for an L1+P app, missing resilience controls are not in themselves a vulnerability
B. Keep it high: every app must block rooted devices under MASVS-STORAGE
C. Keep it, but rename it to M9 Insecure Data Storage
D. Replace it with a request to add certificate pinning

*Answer:* A. Downgrade or drop it: for an L1+P app, missing resilience controls are not in themselves a vulnerability. MASVS-RESILIENCE says the absence of these measures does not itself constitute a vulnerability; they apply when the threat model includes the user as attacker (MAS-R). A news app is the project's own example of L1+P. Root detection is not a storage control, and pinning answers a network threat.

## Lesson 2: Inside an APK and an IPA: what anyone can download and read

Every assessment starts with the file the store delivers. Anyone can get it, so anything inside it is public. The prerequisite course showed that an APK (the Android install file) is a ZIP archive and that secrets compiled into it can be read. Here we open one properly.

Our specimen is **UnCrackable Level 1**, a practice app that OWASP publishes for exactly this purpose (the MAS Crackmes, lesson 13). Listing the archive needs nothing but `unzip`:

```
$ unzip -l UnCrackable-Level1.apk
  Length      Date    Time    Name
---------  ---------- -----   ----
     1648  00-00-1980 00:00   AndroidManifest.xml
     1319  00-00-1980 00:00   META-INF/CERT.RSA
     1139  00-00-1980 00:00   META-INF/CERT.SF
     1077  00-00-1980 00:00   META-INF/MANIFEST.MF
     5528  00-00-1980 00:00   classes.dex
     1260  00-00-1980 00:00   res/layout/activity_main.xml
      456  00-00-1980 00:00   res/menu/menu_main.xml
     4751  00-00-1980 00:00   res/mipmap-hdpi-v4/ic_launcher.png
   (four more launcher icons)
     2748  00-00-1980 00:00   resources.arsc
---------                     -------
    66748                     13 files
```
*Real output (four icon lines shortened). The whole app is 13 files; a production app has thousands, but the same parts.*

**Animation: The parts of an APK and what each tells a tester**
1. An APK is a ZIP file with a fixed layout. Nothing in it is hidden from the person who downloaded it.
2. AndroidManifest.xml (stored in a binary XML form) declares the package name, software development kit (SDK) levels (here, the Android API versions), permissions and every component other apps can reach. It is the attack surface map.
3. classes.dex holds the compiled code in DEX (Dalvik Executable) format. Unlike native machine code, it decompiles back to readable Java (lesson 3).
4. res/ and resources.arsc hold layouts, strings and configuration such as the network security config. Endpoints and keys often hide in strings.
5. Larger apps add lib/ with native code (.so files, compiled C or C++) for each processor type. These must be disassembled (for example with Ghidra, the US National Security Agency's open-source reverse engineering suite), which is slower work.
6. META-INF holds the signature. It proves which key signed the app, and that key's fingerprint is what verified links (lesson 8) are tied to.

**The signature.** Every Android app is signed by its developer. When installing an update, Android compares the new version's certificate with the installed one and allows the update if they match. (Since Android 9, APK Signature Scheme v3 also allows rotating to a new key that carries proof the old key trusts it.) `keytool`, part of the JDK (Java Development Kit), prints the signing certificate straight from the package:

```
$ keytool -printcert -jarfile UnCrackable-Level1.apk
Signer #1:
Certificate #1:
Owner: CN=Jeroen Willemsen, OU=OMTG, O=OWASP, L=Amsterdam, C=NL
Issuer: CN=Jeroen Willemsen, OU=OMTG, O=OWASP, L=Amsterdam, C=NL
Valid from: Mon Aug 27 14:01:01 PDT 2018 until: Fri Aug 21 14:01:01 PDT 2043
Certificate fingerprints:
     SHA256: CB:E6:8A:B8:7D:64:34:1C:3F:C7:81:19:DC:12:29:E8:
             AA:86:F9:3F:DB:2C:33:AA:61:25:2F:D4:91:48:5B:1D
Signature algorithm name: SHA256withRSA
Subject Public Key Algorithm: 2048-bit RSA key
```
*Real output, trimmed (the fingerprint is wrapped onto two lines). Owner and Issuer are the same: this certificate is self-signed. Android does not ask a CA to vouch for it; what matters is that the key stays the same across updates.*

Two things to read from that output. First, **identity**: the app's identity on Android is the pair (package name, signing key). A repackaged copy, for example one with an instrumentation library added (lesson 5), must be re-signed with a different key, so its fingerprint changes. Second, **the SHA-256 fingerprint** is the value a website publishes to say "links to my domain may open this app" (lesson 8).

A repackaged app can still be installed by someone who sideloads it, which is why servers that care check the app's identity remotely (lesson 12) rather than trusting the app to check itself.

**The iOS package.** An iOS app ships as an `.ipa` file, also a ZIP. Unzipped, it holds a `Payload` folder with the **application bundle** (`Name.app`), which contains, per the MASTG:

- `Info.plist`: configuration as key-value pairs: bundle ID, version, custom URL schemes (`CFBundleURLTypes`), App Transport Security settings (`NSAppTransportSecurity`) and permission purpose strings (keys ending in `UsageDescription`).
- `_CodeSignature/`: a signature over every file in the bundle; the app's entitlements are embedded in the main binary's code signature.
- `Frameworks/`: the app's own dynamic libraries; `PlugIns/`: app extensions.
- The app binary itself, in Mach-O (the executable format of Apple's operating systems).

Two differences from Android matter for testers. iOS binaries are compiled to machine code, so they "can only be disassembled", not decompiled to source. And App Store binaries are **encrypted** with Apple's DRM (digital rights management): copying the binary off a device is not enough; testers obtain a decrypted copy by dumping it from memory on a jailbroken test device, or test a build the developer provides.

> **warn:** Legal note from the MASTG: in the US the DMCA (Digital Millennium Copyright Act, 17 U.S.C. 1201) makes circumventing some DRM illegal, with exemptions for certain security research. On a client engagement, ask the developer for unencrypted builds; it is faster and removes the question.

> **key:** Compiled is not secret. DEX decompiles to near-source, native code disassembles, and resource files are plain. Design as if the package were published on the app's website, because in effect it is.

**Quiz:** A client ships an update and its users report that it will not install over the old version: 'App not installed'. The release engineer used a new signing key. Why does Android refuse?
A. The new key's certificate has expired
B. Android compares the update's certificate with the installed app's and allows the update only if they match (or the new key was rotated in with proof from the old one)
C. The new APK is missing classes.dex
D. Google Play must countersign every certificate

*Answer:* B. Android compares the update's certificate with the installed app's and allows the update only if they match (or the new key was rotated in with proof from the old one). The package name plus the signing key are the app's identity, so an unrelated new key looks like a different author. Android's docs say a new certificate means a new package name and a separate app. The certificate in our output is self-signed and valid until 2043, so expiry and CA countersigning are not the issue.

**Quiz:** You copy an App Store app's main binary from a jailbroken iPhone and open it in a disassembler, but the code section looks like random bytes. What is the most likely reason?
A. iOS binaries are compressed with ZIP
B. Swift code cannot be disassembled
C. The app is obfuscated by default by Xcode
D. App Store binaries are encrypted with Apple's DRM, so a decrypted copy must be dumped from memory while the app runs, or obtained from the developer

*Answer:* D. App Store binaries are encrypted with Apple's DRM, so a decrypted copy must be dumped from memory while the app runs, or obtained from the developer. The MASTG notes that because of DRM the binary is encrypted when stored on the device; pulling it from the bundle is not enough. The IPA is a ZIP, but the binary inside it is the encrypted part. Xcode does not obfuscate by default, and Swift binaries disassemble like any other.

## Lesson 3: Static analysis: decompile, read the manifest, search the code

**Static analysis** means examining the app without running it: its manifest, code, resources and libraries. **Dynamic analysis** (lessons 4 and 5) means watching it run. Static work is fast, repeatable and finds where to look; dynamic work confirms what actually happens.

Tiny example. Searching the decompiled UnCrackable app for a few patterns takes one command, and each hit is a question for later:

```
$ jadx -d out UnCrackable-Level1.apk
INFO  - loading ...
INFO  - processing ...
INFO  - done
$ cd out/sources
$ grep -rnoE 'https?://[^"]*|Cipher\.getInstance\("[^"]*"\)|System\.getenv\("[A-Z]+"\)|Build\.TAGS' . | sort -u
sg/vantagepoint/a/a.java:13:Cipher.getInstance("AES")
sg/vantagepoint/a/c.java:18:Build.TAGS
sg/vantagepoint/a/c.java:9:System.getenv("PATH")
```
*Real output (jadx 1.5.6). No URLs: this app has no backend. An AES cipher (where does its key come from?) and an environment lookup and a build-tag check that turn out to be root detection (lesson 12).*

The tools, as the MASTG describes them:

- **jadx** decompiles DEX bytecode back to Java source and decodes the binary manifest and resources. Our run produced 6 Java files and a readable `AndroidManifest.xml`. Class names like `sg.vantagepoint.a.c` are already shortened: the build renamed them (obfuscation, lesson 12), but the logic is still readable.
- **apktool** decodes resources to near-original form and can rebuild a modified APK.
- **MobSF** (Mobile Security Framework) is an automated platform that runs static and dynamic checks on Android and iOS apps and produces a report; treat its output as leads to verify.
- **semgrep** is a pattern-based code scanner for Java, Kotlin (Android's main app language today) and Swift (Apple's main iOS language). Many MASTG tests ship semgrep rules, for example MASTG-DEMO-0090 for event-bound biometrics.

For iOS, the equivalent first steps are reading `Info.plist` and the entitlements, listing linked frameworks, and disassembling the binary.

```
<manifest package="owasp.mstg.uncrackable1" ...>
    <uses-sdk android:minSdkVersion="19" android:targetSdkVersion="28"/>
    <application ... android:allowBackup="true">
        <activity android:name="sg.vantagepoint.uncrackable1.MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
    </application>
</manifest>
```
*The manifest as jadx decoded it (labels and icon attributes trimmed). One component, the launcher screen. minSdkVersion 19 means the app installs on Android 4.4, far below current platform versions (MASVS-CODE-1).*

The manifest is where an Android review starts, because it lists every door. A reviewer asks:

- Is `android:debuggable="true"` set in a release build? (MASWE-0063, debug mechanisms not disabled.)
- What is the **minSdkVersion**, the oldest Android the app accepts? Old platforms lack fixes and protections.
- Which components are **exported**, meaning other apps can start them, and is each one protected by a permission? (Lesson 6.)
- Which **deep links** (intent filters with a `scheme`) does it accept, and are web links verified? (Lesson 8.)
- Does `allowBackup` let its data into backups, and is a network security config referenced?

Checks like these are easy to automate. The script below reads a decoded manifest and prints leads. We ran it on UnCrackable and on a deliberately bad example manifest written for this lesson (`shop.xml`, a fictional shopping app).

```
import sys
import xml.etree.ElementTree as ET

A = "{http://schemas.android.com/apk/res/android}"

def triage(path):
    root = ET.parse(path).getroot()
    app = root.find("application")
    sdk = root.find("uses-sdk")
    print(f"== {root.get('package')} (minSdk {sdk.get(A+'minSdkVersion')}, "
          f"targetSdk {sdk.get(A+'targetSdkVersion')})")
    if app.get(A + "debuggable") == "true":
        print("  [high] android:debuggable=true in a release build")
    if app.get(A + "allowBackup") == "true":
        print("  [info] allowBackup=true: check what lands in backups")
    for comp in app:
        name = comp.get(A + "name")
        exported = comp.get(A + "exported")
        filters = comp.findall("intent-filter")
        perm = comp.get(A + "permission")
        launcher = any(c.get(A + "name", "").endswith("LAUNCHER")
                       for f in filters for c in f.findall("category"))
        if exported is None and filters:
            print(f"  [check] {comp.tag} {name}: has intent filter, exported not set")
        if exported == "true" and not launcher and perm is None:
            print(f"  [review] {comp.tag} {name}: exported, no permission")
        for f in filters:
            for d in f.findall("data"):
                if d.get(A + "scheme") not in (None, "http", "https"):
                    print(f"  [review] deep link {d.get(A+'scheme')}://{d.get(A+'host')} "
                          f"(custom scheme, unverifiable)")

for p in sys.argv[1:]:
    triage(p)
```
*manifest_triage.py, Python 3, standard library only.*

```
$ python3 manifest_triage.py uncrackable1.xml shop.xml
== owasp.mstg.uncrackable1 (minSdk 19, targetSdk 28)
  [info] allowBackup=true: check what lands in backups
  [check] activity sg.vantagepoint.uncrackable1.MainActivity: has intent filter, exported not set
== com.example.shop (minSdk 23, targetSdk 34)
  [high] android:debuggable=true in a release build
  [info] allowBackup=true: check what lands in backups
  [review] activity .PromoWebActivity: exported, no permission
  [review] deep link shopapp://promo (custom scheme, unverifiable)
  [review] receiver .SyncReceiver: exported, no permission
  [review] provider .OrdersProvider: exported, no permission
```
*Real output. Every line is a lead, not a verdict: the UnCrackable [check] is its launcher, which must be reachable anyway; an app targeting Android 12 or later must set android:exported on every component that has an intent filter, or it will not install.*

**Animation: A static review: from package to a list of leads**
1. Start from the exact file users receive, not the source tree: build steps and SDKs change what ships.
2. Decompile and decode. The merged manifest in the final APK includes components that libraries added, which never appear in the developer's own manifest file.
3. Search code and resources for endpoints, keys and risky APIs: WebView bridges, intent forwarding, crypto calls, logging.
4. Every lead goes on a list with the MASTG test that would confirm it. Static analysis says 'this could happen'; dynamic analysis shows whether it does.

**Case: the Tea app, July 2025.** Tea Dating Advice, a US women-only dating safety app with 1.6 million users, required new members to submit a selfie and, for a time, a photo of an ID to prove they were women. In late July 2025, posts on 4chan (an anonymous message board) claimed its verification images sat in a public **Firebase** storage bucket (Firebase is Google's mobile and web app development platform) that needed no authentication. The news site Engadget reported that 404 Media, a tech news outlet, "verified that the exposed storage bucket URL matches one found in Tea's Android app".

Tea confirmed unauthorised access to "a legacy data storage system" with about 72,000 images: about 13,000 selfies and photo IDs from account verification, and 59,000 images from posts, comments and direct messages. Only users who signed up before February 2024 were affected. Its privacy policy had said verification images were "deleted immediately" ([BBC](https://www.bbc.com/news/articles/c7vl57n74pqo)). Images then circulated on forums, and some were used to map users' locations.

What the case teaches a mobile tester:

- **The bug was not in the app's code.** It was a backend storage configuration. But the package is a map of the backend: every bucket, API host and third-party service the app talks to is written in it.
- **Static analysis therefore includes the backend inventory.** List every host and storage URL in the release build, and (within the agreed scope) check each one for anonymous access.
- **Legacy matters.** The data came from a system the company had migrated away from but not deleted.

**Defender view.** Prevent: require authentication and per-user access rules on every storage bucket; delete data you promised to delete; keep an inventory of the endpoints your shipped apps reference. Detect: storage access logs showing anonymous listing or bulk reads; an external scan of your own app's referenced endpoints in continuous integration (the automated build and test pipeline). Respond: close access, determine what was read, notify affected users.

> **warn:** Misconception: "the URL is in the app, so it's fine to leave the bucket open: only our app knows it." Anything in the package is public (lesson 2). A storage URL, an API key or a hidden endpoint in an app is a published address.

**Quiz:** The triage script flags `[review] provider .OrdersProvider: exported, no permission` in shop.xml. What is the right next step?
A. Confirm on a test device whether another app can query it and what data comes back, then map it to the MASTG content provider tests
B. Report it immediately as a critical data leak
C. Ignore it: content providers are protected by the app sandbox
D. Delete the provider from the manifest yourself and rebuild the app

*Answer:* A. Confirm on a test device whether another app can query it and what data comes back, then map it to the MASTG content provider tests. Static analysis produces leads. An exported provider without a permission may be fine (it might serve public data) or a serious leak; only querying it from another app (dynamic analysis) tells you. The sandbox protects files, not components the app chose to export. Testers report, they do not patch the client's app.

**Quiz:** Which part of the Tea incident could a static review of the Android app have surfaced before attackers did?
A. The 4chan posts
B. The number of affected users
C. The legacy storage bucket's address, which was written in the app, giving a reviewer an endpoint to test for anonymous access
D. That the app blocks screenshots

*Answer:* C. The legacy storage bucket's address, which was written in the app, giving a reviewer an endpoint to test for anonymous access. 404 Media matched the exposed bucket's URL to one found in Tea's Android app. Listing every endpoint a release build references, and testing each for unauthenticated access, is exactly the static-plus-backend step that finds this class of exposure.

## Lesson 4: Dynamic analysis: a test device, a proxy and the app's own files

Static analysis said what *could* happen. Dynamic analysis runs the app and watches what *does*: the requests it sends, the files it writes, the messages it logs.

Tiny example. You log in to an app on a test phone, then list its private data directory. Before login there were 3 files; after login there are 5, and one of them is a crash-reporting log containing the password you just typed. No amount of reading code would have told you that a third-party logging library was recording form fields.

**The lab.** You need a device where you can see inside an app's sandbox:

- An **emulator** (for Android, an Android Virtual Device from Android Studio) or a physical **test device you own**, rooted (Android) or jailbroken (iOS). Root lets you read any app's private directory, which a normal phone forbids.
- **adb** (Android Debug Bridge), Android's command-line tool for talking to a device: open a shell, install apps, copy files, read the system log (`adb logcat`).
- An **intercepting proxy** such as Burp Suite (PortSwigger's testing proxy) or ZAP (Zed Attack Proxy). The MASTG calls this set-up Machine-in-the-Middle (MITM): the tester's machine sits between app and server and can review and modify every request and response.

Never use a phone with your real accounts on it: rooting removes protections (the prerequisite course's Android lesson), and test tools see everything.

**Getting HTTPS into the proxy.** The prerequisite course explained that apps targeting Android 7.0 (API level 24) or later trust only the *system* CA store by default, so installing the proxy's CA certificate in the *user* store does nothing for them. Testers use one of three routes, all on their own lab device:

1. Test a **debug build** whose network security config trusts user CAs only under `debug-overrides` (the developer can provide one).
2. On a rooted test device, add the proxy CA to the **system** store, as the MASTG describes (since Android 14 that store lives in an updatable system module, so the method depends on the Android version).
3. If the app pins its server key, a pinned connection to the proxy fails by design; testers then use a build without pinning, or instrumentation (lesson 5) on the authorised test build.

What defenders see: traffic from a test device looks like normal traffic from an unusual client. Server-side, nothing distinguishes a proxy user from an app user, which is the point of lesson 11.

**Animation: An HTTPS request through an intercepting proxy on a lab device**
1. The lab phone's Wi-Fi proxy points at the tester's laptop. The app opens TLS to api.example.com, but the connection lands at the proxy.
2. The proxy answers with a certificate it generated for api.example.com, signed by its own CA, and opens a separate TLS connection to the real server.
3. Release build, proxy CA only in the user store: the app does not trust it. Handshake fails, nothing is sent. This is the protection working.
4. Debug build that trusts user CAs (or a system-store CA on a rooted lab phone): the handshake succeeds and the proxy can read the request.
5. The proxy forwards (or edits) it, the server answers, and the tester sees both sides: every endpoint, header, token and field the app uses.

**Watching files and logs.** The MASTG tests for local data leaks are mostly dynamic: use every feature, then look at what the app left behind. On Android, an app's private directory is under `/data/data/<package>/` (shared_prefs, databases, files, cache). On iOS, the app's container has `Documents`, `Library/Preferences` and `Library/Caches`. Read the system log during the session too: MASTG-TEST-0203 (Android) and MASTG-TEST-0296 (iOS) check logs for sensitive data, which MASWE names *Insertion of Sensitive Data into Logs* (MASWE-0005).

A short script makes the search repeatable. Below we built a small fake app container on a laptop and scanned it.

```
import os, re, sys

PATTERNS = {
    "password": re.compile(rb"pass(word)?[=:]\s*\S+", re.I),
    "email": re.compile(rb"[\w.+-]+@[\w-]+\.[\w.]+"),
    "bearer token": re.compile(rb"Bearer\s+[A-Za-z0-9._-]{20,}"),
}

def scan(root):
    for dirpath, _, files in os.walk(root):
        for name in sorted(files):
            path = os.path.join(dirpath, name)
            data = open(path, "rb").read()
            for label, rx in PATTERNS.items():
                for m in rx.finditer(data):
                    print(f"{os.path.relpath(path, root)}: {label}: {m.group(0).decode(errors='replace')}")

scan(sys.argv[1])

# $ python3 scan_container.py container
# Library/Caches/crashlog/session.log: password: password=Winter2014!
# Library/Caches/crashlog/session.log: email: ana@example.com
```
*scan_container.py with its real output on a three-file test container we made (a preferences plist, a notes file, and a crash log holding a failed login). Patterns find only what you think to look for: also read new files by eye.*

**Case: Starbucks for iOS, 2014 (CVE-2014-0647).** Daniel Wood, a security researcher, published an advisory on 13 January 2014 for version 2.6.1 of the Starbucks iOS app, after reporting it in December 2013 with "no direct response". The app's username, email address and password were "stored in clear-text in the session.clslog crashlytics log file", at `/Library/Caches/com.crashlytics.data/com.starbucks.mystarbucks/session.clslog`. Crashlytics is a crash-reporting framework embedded in many apps; the same log also held the account's OAuth token and signature.

[iMore](https://www.imore.com/starbucks-mobile-app-has-sensitive-user-information-exposed), an Apple news site, tested it and narrowed the claim: the app's token itself was stored in the Keychain as recommended, a successful login did not appear to log the password, but failed login attempts and new sign-ups did. Its conclusion: "a single bug or oversight can undermine an otherwise sound implementation." Starbucks said it had added safeguards.

The lessons:

- **Logging is storage.** Data written to a log or crash report is data at rest, and it may also be uploaded to a third party. Wood's fix was to sanitise output so credentials never reach the log.
- **SDKs act with your app's permissions.** The developer did not write the log file; the crash reporter did, from what the app gave it.
- **Only dynamic testing shows it.** The leak depended on which screen and which outcome (failed login) occurred.

**Defender view.** Prevent: never pass credentials, tokens or form contents to logging or crash APIs; strip debug logging from release builds; review what each SDK collects. Detect: run the scan above (or MASTG tests 0203 and 0296) in CI against a test build after an automated login. Respond: ship a build that deletes the old log files, and treat any credential that reached a third party's servers as exposed.

> **tip:** Snapshot the app's directory before and after each feature (login, payment, logout) and diff the two. New files and changed files are where to look first. Logout is a good test: MASWE-0024 is *Sensitive Data Accessible After Session Termination*.

**Quiz:** You install Burp's CA certificate in the user store of a lab phone and set the Wi-Fi proxy. A browser's traffic appears in Burp, but the shopping app (release build, targets API 34, no network security config) shows only failed handshakes. What does this tell you?
A. The app is pinning certificates, which is a vulnerability
B. Burp is misconfigured, because the browser would fail too
C. The app is using the platform default for apps targeting Android 7.0 and later: it trusts only system CAs, which is correct behaviour
D. The app does not use HTTPS

*Answer:* C. The app is using the platform default for apps targeting Android 7.0 and later: it trusts only system CAs, which is correct behaviour. Since API level 24, apps trust only the system store unless their network security config says otherwise; with no config they use that safe default. The browser trusts user CAs, so it works. Failed handshakes show TLS is in use and validated. Use a debug build or a system-store CA on a rooted lab device.

**Quiz:** In the Starbucks case, the app kept its OAuth token in the Keychain, yet the password still leaked. Which MASVS control did the app fail?
A. MASVS-STORAGE-2: the app prevents leakage of sensitive data, here through a log file
B. MASVS-NETWORK-1, because the password was sent in cleartext
C. MASVS-RESILIENCE-1, because the phone could be jailbroken
D. MASVS-CRYPTO-1, because the Keychain is weak

*Answer:* A. MASVS-STORAGE-2: the app prevents leakage of sensitive data, here through a log file. Storing the token securely satisfies part of STORAGE-1, but the password reached a log through the crash reporter: a leak, which is STORAGE-2. There was no network flaw in the advisory, and resilience controls would not stop an app from writing its own log.

## Lesson 5: Dynamic instrumentation with Frida: watch and change a running app

A proxy shows what leaves the phone. Some questions need a view *inside* the process: which URL did the app just build, what key went into that cipher, what did the biometric callback return? **Dynamic instrumentation** answers them by inserting your own code into the running app.

Tiny example. An app sends an encrypted blob to its server, so the proxy shows only ciphertext. Instrumenting the app's call to its encryption function prints the plaintext *before* encryption: the tester now sees the real request, on their own lab device and their own build.

**Frida** is "a free and open source dynamic code instrumentation toolkit written by Ole André Vadla Ravnås" (MASTG-TOOL-0031). It injects a JavaScript engine (QuickJS in current versions) into the target process, and you write small JavaScript snippets that run inside it. It works on Android, iOS and desktop platforms.

When it attaches to a running app on a rooted device, per the MASTG:

1. Frida uses `ptrace` (the operating system's debugging interface) to take over a thread of the process and write a small bootstrapper into its memory.
2. The bootstrapper starts a new thread, connects to the Frida server running on the device, and loads the Frida agent library.
3. The agent opens a two-way channel back to the tool on the tester's computer.
4. The hijacked thread is restored and the app carries on, now with the agent inside.

**Animation: How Frida attaches to an app on a rooted lab device (injected mode)**
1. frida-server runs as root on the lab device and listens on localhost port 27042 by default. The tester's CLI connects to it over USB.
2. The server uses ptrace to borrow one thread of the app and writes a bootstrapper into its memory.
3. The bootstrapper loads the Frida agent library, with its JavaScript engine, inside the app's own process.
4. The agent connects back; the borrowed thread is restored and the app keeps running. The tester's script now runs with the app's privileges and sees its memory.
5. Each time the app calls the hooked function, the script's code runs first and can log, or change, arguments and return values.

**Three ways in.** The MASTG lists three modes:

- **Injected**: the common case above, with `frida-server` running as a daemon. It needs a rooted or jailbroken device.
- **Embedded**: on a device that is not rooted, you cannot `ptrace` another app, so the **Frida Gadget** library is packaged into the app itself, manually or with tools such as objection (a Frida-based testing toolkit, described below). The app must then be re-signed, which changes its signing fingerprint (lesson 2).
- **Preloaded**: the gadget loads automatically and runs a script from the file system, similar to `LD_PRELOAD` on Linux (an environment variable that makes the loader load a given library first).

**The main APIs.** `Interceptor` hooks a function by overwriting its first instructions with a jump to your code (a *trampoline*); the MASTG notes this "cannot be considered transparent" and can be detected, for example by apps that checksum their own code. `Stalker` traces execution by recompiling code on the fly, leaving the original untouched. The `Java` and `ObjC` bridges let scripts find and call Android Java classes and iOS Objective-C classes. Since Frida 17 those bridges are no longer bundled into the core runtime, but the command-line tools (`frida`, `frida-trace`) still ship with them.

```
// trace-urls.js: log every URL that YOUR debug build constructs.
// Run on a lab device:  frida -U -f com.example.app -l trace-urls.js
Java.perform(() => {
  const URL = Java.use("java.net.URL");
  URL.$init.overload("java.lang.String").implementation = function (spec) {
    console.log("[url] " + spec);
    return this.$init(spec);   // call the original constructor unchanged
  };
});
```
*An observation-only hook: it records arguments and changes nothing. Not run for this lesson (it needs an Android device with frida-server). Use it only on apps you own or are authorised to test.*

**What testers use it for.** Frida underlies many MASTG techniques: monitoring deep link handlers at runtime (MASTG-TECH-0173), confirming at runtime that a biometric prompt is only a boolean gate (the weakness MASWE-0020, Local Authentication Can Be Bypassed; lesson 10), inspecting what goes into crypto calls, and confirming that client-side checks can be switched off (lesson 12). Tools built on it include **frida-trace** (trace calls without writing a script) and **objection**, which its GitHub page calls "a runtime mobile exploration toolkit, powered by Frida", for exploring an app's files, memory and classes.

**Defender view.** What instrumentation looks like from the app's side: a `frida-server` process and a listener on port 27042 on a rooted device; an extra native library and a changed signing certificate in a repackaged app; modified function prologues that integrity checks can spot. Apps can look for these (MASVS-RESILIENCE-4, anti-dynamic analysis), but on a device the attacker controls every check can itself be hooked. The durable response is to stop trusting the client's answers at all: lessons 10 to 12.

> **key:** On a device its user controls, any value in the app's memory and any boolean the app computes can be read and changed. Design so that changing them gains nothing: keys in secure hardware, decisions on the server.

**Quiz:** A tester has a stock, non-rooted Android phone and wants to use Frida on a client's app. Which statement is right?
A. Injected mode works the same; frida-server needs no special rights
B. It is impossible; Frida needs root in every mode
C. Frida can only instrument iOS apps without root
D. They can use embedded mode: package Frida Gadget into the app and re-sign it, which changes the app's signing identity

*Answer:* D. They can use embedded mode: package Frida Gadget into the app and re-sign it, which changes the app's signing identity. Without root, ptrace into another app's process is not allowed, so injected mode fails. Embedded mode puts the gadget inside the app; the repackaged app must be re-signed with a different key, which is also something servers and integrity checks can notice (lessons 2 and 12).

**Quiz:** Why does the MASTG say Interceptor hooks are not transparent?
A. Interceptor overwrites the start of the hooked function with a trampoline, so the app's code in memory changes and can be detected, for example by checksumming it
B. Interceptor sends every hooked call over the network
C. Interceptor only works on Java code
D. Interceptor requires restarting the app for each hook

*Answer:* A. Interceptor overwrites the start of the hooked function with a trampoline, so the app's code in memory changes and can be detected, for example by checksumming it. Inline hooking modifies the function's first instructions to jump to the agent's code. That modification is visible to code-integrity checks. Stalker avoids it by executing recompiled copies and leaving the original code untouched.

## Lesson 6: Android IPC: exported components, intent redirection, PendingIntents

The sandbox keeps other apps out of an app's *files*. It does not keep them away from the app's *front doors*: the components it lets other apps start. Those doors are where MASVS-PLATFORM-1, "The app uses IPC mechanisms securely", lives.

Tiny example. A shopping app has a screen, `OrderDetailsActivity`, that shows the order whose id it receives. If the screen is reachable from other apps and trusts whatever id arrives, any app on the phone can open your orders, or someone else's if the server does not check (lesson 11).

**The pieces.** An Android app is built from four kinds of **components**: *activities* (screens), *services* (background work), *broadcast receivers* (listeners for system or app events) and *content providers* (data served to others, lesson 7). Components are started with an **intent**, a message object naming an action and carrying data and *extras* (key-value pairs).

- An **explicit intent** names the exact target component.
- An **implicit intent** names only an action (such as "view this link"), and the system picks a component that declared a matching **intent filter**.

The attribute `android:exported` decides whether other apps can start a component. Android's guidance: if `true`, "any app can access the activity and launch it by its exact class name"; if `false`, only the same app, apps with the same user ID, or privileged system components can. The default has changed across versions and component types, so the advice is: **always set it explicitly**. Since Android 12, an app that targets Android 12 and has a component with an intent filter but no explicit `android:exported` cannot even be installed.

**Intent redirection.** Android's own definition: it "occurs when an attacker can partly or fully control the contents of an intent used to launch a new component in the context of a vulnerable app". The pattern is an exported component that receives an intent inside an intent (often as an extra) and starts it. The inner intent then runs with the *vulnerable* app's identity, so it can reach that app's non-exported components and, with URI permission flags, its private content providers.

Android's mitigations: avoid forwarding nested intents; if unavoidable, check where the intent is going and strip the permission-granting flags (`FLAG_GRANT_READ_URI_PERMISSION` and its siblings), for example with `IntentSanitizer`; prefer `PendingIntent` (below). Android 16 adds a default hardening against intent redirection, with an opt-out API, and apps targeting Android 12 or later can enable a StrictMode check that flags "unsafe intent launch".

```
// Vulnerable: exported in the manifest so a partner app can open it
class ForwardActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val next = intent.getParcelableExtra("next", Intent::class.java)
        if (next != null) startActivity(next)  // runs with THIS app's identity
        finish()
    }
}
```
*Kotlin. Any app can supply 'next', including an intent aimed at this app's non-exported screens or one carrying URI-grant flags for its private providers. getParcelableExtra with a class argument needs API 33; IntentCompat.getParcelableExtra covers older versions.*

```
// Fixed: 1) the manifest says android:exported="false" unless the screen
//    truly must be public; 2) a forwarded intent is rebuilt from an allowlist.
class ForwardActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val next = intent.getParcelableExtra("next", Intent::class.java)
        if (next != null) {
            val safe = IntentSanitizer.Builder()
                .allowComponent(ComponentName(this, OrderDetailsActivity::class.java))
                .allowExtra("orderId", String::class.java)
                .build()
                .sanitizeByThrowing(next)   // throws if anything else is present
            startActivity(safe)
        }
        finish()
    }
}
```
*IntentSanitizer (AndroidX core) copies only what the allowlist names: one target component, one string extra. Grant flags and other targets are refused, so the forwarded intent can no longer reach anything else. Not compiled.*

**Animation: Intent redirection: borrowing another app's identity**
1. A malicious app cannot open the victim app's private provider directly: it is not exported. Android refuses.
2. But the victim app has an exported activity that forwards an intent found in its extras. The malicious app wraps its request inside.
3. The forwarding activity starts 'inner' as itself. To Android, the request now comes from the victim app, which may reach its own private components and grant URI permissions.
4. With read or write grant flags plus the persistable flag (as in the EngageSDK case below), the malicious app gains access to the private provider and keeps it until the victim app revokes it.
5. Fixed: the activity is not exported, or it sanitises the inner intent against an allowlist. The inner request is rejected and nothing is granted.

**Case: EngageSDK, 2025 to 2026.** Microsoft researchers found an intent redirection flaw in **EngageSDK**, a third-party Android SDK from EngageLab for push notifications and messaging. Adding the library put an exported activity, `MTCommonActivity`, into apps' **merged manifest**, the final manifest the build produces after combining the app's own with every library's, so developers "sometimes missed" it. The activity read a URI from the incoming intent, parsed a JSON field from it, and built an intent from a nested string using a parsing flag (`URI_ALLOW_UNSAFE`) that permits URI-permission grants; it then started that intent with the app's identity. Another app on the device could thereby gain persistent read and write access to the vulnerable app's content providers, including non-exported ones, and so to its private data.

Many affected apps were crypto wallets: over 30 million installations for wallets alone and over 50 million in total. Microsoft reported it to EngageLab in April 2025 and to the Android Security Team in May 2025. Version 5.2.1, released 3 November 2025, made the activity non-exported. Detected vulnerable apps were removed from Google Play, Android added protections for already-installed apps, and Microsoft said it had seen no exploitation in the wild.

**PendingIntent.** A `PendingIntent` is a token that lets app A give app B the right to perform a predefined action *as app A*, for example when a notification is tapped. If it is **mutable**, B can fill in fields A left empty, including the target, and reach A's non-exported components. Android's guidance: set the action, component and package explicitly and use `FLAG_IMMUTABLE`. Adding `FLAG_ONE_SHOT` also makes the token usable only once, for actions that must not be replayed.

```
PendingIntent.getActivity(context, 0,
    Intent(context, OrderDetailsActivity::class.java),
    PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_ONE_SHOT)
```

**Defender view.** Prevent: explicit `android:exported` on every component, permissions (signature level for partner apps) on those that must be public, no nested-intent forwarding, immutable PendingIntents. Detect: review the *merged* manifest of every release in CI (Android Lint, the static checker in Android's build tools, can flag several of these), and run MASTG-TEST-0364 to 0366 for exported activities, services and receivers. **drozer**, an Android testing framework, plays the role of another app interacting with "other apps' IPC endpoints", which is exactly this test. Respond: ship an update that unexports the component; for SDK bugs, upgrade the SDK and check every app that embeds it.

> **warn:** Misconception: "we never exported that activity, so it is not exported." Libraries add components to the merged manifest at build time. Review the manifest of the APK you ship (lesson 3), not the one in your repository.

**Quiz:** Your app forwards an intent from an extra, but only after checking `next.component?.packageName == packageName`. Is that enough?
A. Yes: if the target is inside our own app, nothing can go wrong
B. No: forwarding to the app's own non-exported components is exactly the danger, and grant flags or extras can still be attacker-chosen; allowlist the specific component and extras and strip grant flags
C. Yes, as long as the activity is exported
D. No, because package names can be spoofed by the sender

*Answer:* B. No: forwarding to the app's own non-exported components is exactly the danger, and grant flags or extras can still be attacker-chosen; allowlist the specific component and extras and strip grant flags. Intent redirection is dangerous precisely because the target is inside your app: the attacker borrows your identity to reach your private components and providers. Checking 'it is our package' lets all of that through. Android's guidance is to check the exact destination and clear the URI-grant flags, as IntentSanitizer does.

**Quiz:** Why did the EngageSDK flaw affect apps whose developers never wrote an exported activity?
A. Because Android exports every activity by default since Android 12
B. Because the SDK modified the app's code at runtime
C. Because the library's own manifest added an exported activity to each app's merged manifest during the build
D. Because Google Play exports components after upload

*Answer:* C. Because the library's own manifest added an exported activity to each app's merged manifest during the build. Microsoft explains that MTCommonActivity was added to the merged manifest when the library was imported, appearing only after the build, which is why developers missed it. Android 12 made the exported attribute mandatory for components with intent filters; it did not export everything.

## Lesson 7: Content providers and shared files: from URI grants to Dirty Stream

Apps share data through **content providers**, the fourth component type. A provider answers requests for `content://` URIs, much as a web server answers `https://` URLs. Microsoft's example: an app `com.example.server` that shares files from its `files/images` directory under the name `shared_images` serves them at

`content://[authority]/shared_images/[sub-path]/[filename]`

where the **authority** is the provider's system-wide name. Android ships a ready-made one for files, **FileProvider**. The usual way to share is a **URI grant**: the sharing app sends an intent carrying a content URI plus `FLAG_GRANT_READ_URI_PERMISSION` (or write), giving the receiver temporary access to that one item without exporting the provider.

Providers fail in three common ways, each with MASTG tests:

- **Exported with no permission**, so any app can query everything (MASTG-TEST-0355 and 0356, unauthorised database access through providers).
- **SQL injection**: providers backed by SQLite (a small database library that keeps its tables in a file inside the app) that build queries from the caller's selection or path (MASTG-TEST-0339). SQL injection means the caller's text is pasted into a database query and changes what the query does. The fix is to pass the caller's values as parameters (selection arguments with `?` placeholders), never by string concatenation.
- **Oversharing**: a FileProvider whose path configuration exposes the whole data directory instead of one folder (MASTG-TEST-0357).

The fourth failure is on the *receiving* side, and it is the one that hit apps with billions of installs.

**Trusting the sender's file name.** When an app receives a shared file, it usually asks the sending provider for the file's metadata, including `_display_name`, then copies the stream into its own storage. If it uses that name as the destination path, the *sender* chooses where the file lands. A name such as `../../shared_prefs/settings.xml` walks out of the inbox folder (`..` means "parent directory") into the receiving app's settings. Microsoft named this pattern **Dirty Stream**. A malicious app does not need the user's help: it can send an explicit intent with its own provider's URI straight to a share target.

**Animation: Dirty Stream: a share target writes where the sender says**
1. A malicious app sends an explicit SEND intent straight to a share target's exported activity, attaching a content URI that points at its own provider.
2. The share target asks the sender's provider for the file's name and size, as most share targets do.
3. The malicious provider answers with a relative path instead of a plain name. The share target does not check it.
4. The share target opens its inbox plus that name and copies the stream: the file lands in its own private settings, which it trusts.
5. Fixed: the share target ignores the name and writes to a random file in its inbox, or canonicalises the path and rejects anything outside the inbox.

```
import java.io.File;
import java.io.IOException;
import java.util.UUID;

public class SafeCache {
    static final File APP = new File("/data/data/com.example.share/files");
    static final File INBOX = new File(APP, "inbox");

    // Vulnerable: trusts the name the sending app's provider reports
    static File weakTarget(String displayName) {
        return new File(INBOX, displayName);
    }

    // Fixed (preferred): ignore the sender's name entirely
    static File randomTarget() {
        return new File(INBOX, UUID.randomUUID().toString());
    }

    // Fixed (if a name is needed): canonicalise, then require the inbox prefix
    static File checkedTarget(String displayName) throws IOException {
        File f = new File(INBOX, displayName);
        String inbox = INBOX.getCanonicalPath() + File.separator;
        if (!f.getCanonicalPath().startsWith(inbox)) {
            throw new IOException("rejected: " + displayName);
        }
        return f;
    }
    // main() prints each target for two names (omitted)
}
```
*Java (what Android apps compile from, alongside Kotlin). The main method that prints the output below is left out to fit. It only computes paths; nothing is written.*

```
$ javac SafeCache.java && java SafeCache
name:     photo.jpg
  weak:   /data/data/com.example.share/files/inbox/photo.jpg
  checked:/data/data/com.example.share/files/inbox/photo.jpg
name:     ../../shared_prefs/settings.xml
  weak:   /data/data/com.example.share/shared_prefs/settings.xml
  checked:rejected: ../../shared_prefs/settings.xml
random:   36-char random name
```
*Real output (JDK 25 on a laptop; the paths follow Android's layout but are only computed). The weak version resolves to the app's own shared_prefs; the checked version refuses. Appending the separator to the prefix stops 'inbox-evil/' from passing as 'inbox'.*

**Case: Dirty Stream, 2024.** Microsoft published the pattern in a blog post on 1 May 2024 (its references cite an earlier Black Hat Asia 2023 talk on it) after finding it in several Google Play apps "that represented over four billion installations", including Xiaomi's File Manager (over 1 billion installs) and WPS Office (over 500 million).

In Xiaomi File Manager, an exported copy activity accepted a content URI, and its validity check (written for file paths) always passed for content URIs. Names from the sender's provider then placed files inside the app's private directory. Microsoft chained that with how the app loaded a native library (it would load a copy from its writable data directory if a hash stored in its preferences matched) and how Android's `SharedPreferences` restores a `.bak` file, and obtained **code execution as the file manager**. The app also stored its users' SMB and FTP file-share credentials (Server Message Block and File Transfer Protocol, protocols for network file shares) in cleartext, so the impact reached the user's local network. Xiaomi fixed it in version V1-210593 and WPS in 17.0.0; Microsoft says fixes were deployed as of February 2024, and Google published developer guidance on untrustworthy provider file names.

Microsoft's fixes for share targets:

- "Completely ignore the name returned by the remote file provider when caching the received content"; random names are the most robust approach.
- If a name is needed, sanitise it and check with `File.getCanonicalPath` that the result is inside the dedicated directory.
- Do not extract names with `Uri.getLastPathSegment()`, which URL-decodes, so `%2F` becomes `/`.
- The case also shows why native libraries belong only in the app's protected library directory, never in writable storage; Microsoft points to Android Lint's check for unsafe dynamically loaded code.

**Defender view.** Detect: Android Lint and CodeQL (GitHub's code query engine) checks in CI; a test that shares a file with a `../` display name to your app and checks where it lands. Respond: users of an app with this flaw should update; Microsoft also advised resetting credentials stored by the vulnerable file manager.

> **key:** A shared file arrives with two attacker-controlled things: its content and its name. Treat both as untrusted input. Choose your own name, and parse the content as hostile.

**Quiz:** A share target checks the raw URI string for `../` and, finding none, saves the file under `uri.lastPathSegment`. A tester sends `content://evil/..%2F..%2Fshared_prefs%2Fx.xml`. What happens?
A. The check blocks it, because the URI contains '..'
B. The file is saved under the literal encoded name '..%2F..%2Fshared_prefs%2Fx.xml' inside the inbox
C. Android rejects content URIs that contain percent signs
D. The raw string has no '../', so the check passes; getLastPathSegment then decodes %2F to '/', and the name walks out of the inbox

*Answer:* D. The raw string has no '../', so the check passes; getLastPathSegment then decodes %2F to '/', and the name walks out of the inbox. Microsoft warns that getLastPathSegment returns the URL-decoded last segment. Checking the encoded form and using the decoded form is a classic mismatch. The robust fixes do not depend on spotting bad characters: a random name, or a canonical-path check that the result lies inside the inbox.

**Quiz:** Why is the canonical-path check in SafeCache written against `INBOX.getCanonicalPath() + File.separator` rather than just the inbox path?
A. Without the trailing separator, a sibling directory such as 'inbox-evil' would also start with the inbox path and pass the check
B. Because getCanonicalPath removes the last character
C. Because Android paths use backslashes
D. It makes no difference; it is style

*Answer:* A. Without the trailing separator, a sibling directory such as 'inbox-evil' would also start with the inbox path and pass the check. String prefix checks on paths must end at a directory boundary. '/files/inbox-evil/x' starts with '/files/inbox' but not with '/files/inbox/'. Android uses forward slashes; File.separator is '/' there.

## Lesson 8: Deep links: custom schemes, App Links and Universal Links

A **deep link** is a URI that opens a specific place inside an app instead of its home screen. Tapping `shopapp://promo?code=SPRING` in a message could open the shop's promotion screen with the code filled in; tapping `https://shop.example.com/orders/1142` could open order 1142 in the app rather than the website.

Deep links are input from outside. Anyone can write a link, put it in a web page, an email or a QR code, and have another person's phone deliver it to your app. Two questions follow: *which app receives the link?* and *what does the app do with what's inside it?* MASWE calls failures here *Insecure Deep Links* (MASWE-0029).

**Custom URL schemes** (`shopapp://`) are the oldest kind. An app declares the scheme (on Android in an intent filter, on iOS under `CFBundleURLTypes` in Info.plist) and the system routes matching links to it. Nothing checks who owns a scheme:

- On Android, if two apps claim the same link, the system shows a **disambiguation dialog** and the user may pick the wrong app; the MASTG calls this *deep link collision*.
- On iOS, the MASTG notes that "an app installed after the original app may declare the same scheme and the system might target all new requests to the last installed app".

So a custom scheme is fine for opening a screen, but never for delivering something secret, such as an OAuth authorization code (the prerequisite API course showed that interception attack and PKCE, its fix).

**Verified links** fix the *which app* question by tying an `https` link to a domain the developer controls.

- **Android App Links** (Android 6.0 and later): the app adds `android:autoVerify="true"` to an intent filter for `https://shop.example.com`. At install, Android fetches `https://shop.example.com/.well-known/assetlinks.json` and checks that it names the app's package and its signing certificate's **SHA-256 fingerprint** (the value `keytool` printed in lesson 2). Since Android 12, a web link opens in the user's default browser unless the app is approved for that specific domain.
- **iOS Universal Links**: the app's `com.apple.developer.associated-domains` entitlement lists `applinks:shop.example.com`; iOS downloads `https://shop.example.com/.well-known/apple-app-site-association` (the AASA file) and checks that its `appIDs` include the app's Team ID plus bundle ID. The file "must" be served over HTTPS "with no redirects".

Only the domain owner can publish those files, so another app cannot claim the links.

```
// https://shop.example.com/.well-known/assetlinks.json  (Android App Links)
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.example.shop",
    "sha256_cert_fingerprints": ["CB:E6:8A:B8:7D:64:34:1C:3F:C7:81:19:DC:12:29:E8:AA:86:F9:3F:DB:2C:33:AA:61:25:2F:D4:91:48:5B:1D"]
  }
}]

// https://shop.example.com/.well-known/apple-app-site-association  (Universal Links)
{
  "applinks": {
    "details": [{
      "appIDs": ["ABCDE12345.com.example.shop"],
      "components": [{ "/": "/orders/*" }]
    }]
  }
}
```
*Both formats follow Android's and Apple's documentation. The fingerprint here is the UnCrackable signing certificate from lesson 2, reused for illustration; a real site lists its own app's fingerprint. ABCDE12345 stands for the developer's Team ID.*

**Animation: Who receives a tapped link**
1. A link is tapped in a message. The operating system decides which app receives it.
2. Custom scheme shopapp://: any installed app may have declared it. A malicious app that registered the same scheme can be chosen, by the user or by the system.
3. https link with a verified App Link or Universal Link: the OS checked the domain's file at install. Only the app the domain names can receive it.
4. Verification answers 'which app'. It does not make the link's contents safe: the code, ids and URLs inside it are still written by whoever made the link.

**What the app does with the link.** Verified or not, every parameter is attacker-controlled. The MASTG has tests for exactly this: *Missing Input Validation in Custom URL Scheme Handlers* (MASTG-TEST-0394 on Android, 0370 on iOS) and in Universal Link handlers (0395). On Android the MASTG adds that a deep link handler has "no built-in mechanism" to know which app sent the intent; on iOS, Universal Links carry no `sourceApplication` because they come from a web context.

The most dangerous parameter is a URL the app will load or follow, such as `?url=` or `?next=`. Checking it with a partial string comparison is a classic mistake, and Microsoft's advice after the TikTok case (lesson 9) was to "avoid using partial string comparison methods". Compare the two checks below on five inputs.

```
import java.net.URI;
import java.util.Set;

public class LinkCheck {
    // Vulnerable: a partial string comparison
    static boolean weakAllowed(String url) {
        return url.contains("shop.example.com");
    }

    // Fixed: parse, then compare scheme and the exact host
    static final Set<String> ALLOWED = Set.of("shop.example.com", "help.example.com");
    static boolean allowed(String url) {
        try {
            URI u = new URI(url);
            return "https".equals(u.getScheme())
                && u.getHost() != null
                && ALLOWED.contains(u.getHost().toLowerCase());
        } catch (Exception e) {
            return false;
        }
    }
    // main() runs both checks on five URLs (omitted)
}
```
*Java. Android code usually parses with android.net.Uri; the rule is the same: parse first, then compare whole components.*

```
$ java LinkCheck
https://shop.example.com/sale              weak=true  fixed=true
https://shop.example.com.evil.test/sale    weak=true  fixed=false
https://evil.test/?next=shop.example.com   weak=true  fixed=false
https://shop.example.com@evil.test/        weak=true  fixed=false
http://shop.example.com/sale               weak=true  fixed=false
```
*Real output (JDK 25). The weak check passes all five, including a look-alike domain, a query string, a user-info trick (the host is evil.test) and plain HTTP.*

**Deep links and login.** Native apps often receive the OAuth redirect as a deep link. RFC 8252, *OAuth 2.0 for Native Apps* (a Best Current Practice from October 2017), sets the rules:

- Native apps "MUST NOT use embedded user-agents" (a WebView inside the app) for authorization requests, because the host app can read the credentials and cookies typed there. Use the system browser or an in-app browser tab: **Custom Tabs** on Android, `ASWebAuthenticationSession` on iOS, which Apple says "ensures that only the calling app's session receives the authentication callback, even when more than one app registers the same callback URL scheme".
- Prefer a claimed `https` redirect (App Link or Universal Link), whose destination app the OS guarantees. A private-use scheme must be a reversed domain the developer controls, such as `com.example.shop:/oauth2redirect`, and PKCE is still required.

**Defender view.** Prevent: verified links for anything sensitive; validate every parameter against an allowlist; never forward a link's URL into a WebView or an intent. Detect: `adb shell pm get-app-links <package>` shows each domain's verification state on a test device (`verified`, or a failure such as `legacy_failure`); MASTG-TECH-0173 monitors handlers at runtime. Respond: fix the handler server-side where possible (for example, refuse redirects to unknown hosts) so the fix does not wait for every user to update.

**Quiz:** An app uses a verified App Link, `https://shop.example.com/open?next=...`, and loads `next` in its WebView after checking `next.startsWith('https://shop.example.com')`. Is it safe?
A. Yes: App Link verification means only trusted links reach the app
B. No: verification only decides which app receives the link; `https://shop.example.com.evil.test/` and `https://shop.example.com@evil.test/` both pass a prefix check
C. Yes, because startsWith is stricter than contains
D. No, because App Links cannot carry query parameters

*Answer:* B. No: verification only decides which app receives the link; `https://shop.example.com.evil.test/` and `https://shop.example.com@evil.test/` both pass a prefix check. Anyone can craft a link to your verified domain with any parameters; verification protects the routing, not the contents. A prefix check fails the same way the contains check did above. Parse the URL and compare scheme and exact host.

**Quiz:** Why does RFC 8252 forbid using an in-app WebView for the OAuth login page?
A. WebViews cannot display HTTPS pages
B. WebViews do not support JavaScript
C. The app hosting the WebView can read what the user types and the cookies, so a malicious or compromised app could capture the user's credentials for the identity provider
D. Identity providers block WebView user agents by law

*Answer:* C. The app hosting the WebView can read what the user types and the cookies, so a malicious or compromised app could capture the user's credentials for the identity provider. In an embedded user-agent the host app controls the page and can inspect it, which defeats the point of OAuth (the app should never see the password). The system browser or an in-app browser tab keeps the identity provider's page out of the app's reach.

## Lesson 9: WebViews: a browser inside the app, with a bridge to native code

A **WebView** is a browser engine embedded in an app's own screen: Android's `WebView` and iOS's `WKWebView` (from WebKit, the engine behind Safari). Apps use them to show help pages, checkout flows or whole features written as web pages. The appeal is one web codebase for both platforms. The risk is that a web page now runs *inside the app*, and many apps give it a way to call native code.

Tiny example. A shop app shows promotions in a WebView and exposes a bridge object, `account`, so the page can call `account.getToken()` to make logged-in requests. If the WebView only ever loads `https://shop.example.com`, that is the app's own code. If it can be made to load *any* page, every page on the internet can call `getToken()`.

**JavaScript bridges.** On Android, `addJavascriptInterface(obj, "name")` makes a Java object callable from JavaScript as `window.name`. Android's security guidance is blunt about it: the object is injected "into every frame of the WebView, including iframes", and "there is no mechanism for the application to verify the origin of the calling frame". Apps targeting API level 16 or earlier are "particularly at risk", because the page can use the object to control the host app, and before API 21 JavaScript could use reflection on the injected object; today only methods annotated `@JavascriptInterface` are exposed, but those are callable by *any* page loaded.

On iOS, a page calls `window.webkit.messageHandlers.<name>.postMessage(...)`, and the app's `WKScriptMessageHandler` receives a message whose `frameInfo` tells it which frame sent it, with that frame's `securityOrigin` (protocol, host and port). The app can and must check it.

MASWE names the two failures: *Sensitive Native Functionality Exposed in WebViews* (MASWE-0033) and *WebViews Loading Untrusted Content* (MASWE-0035).

**Local files.** A WebView that can read `file://` URLs may let a page read the app's own private files. Android's settings: `setAllowFileAccess()` defaults to **true** for apps targeting API level 29 and lower and **false** from API level 30; the two "from file URLs" settings default to false since API level 16 and were deprecated in API 30; for all three, Android recommends `WebViewAssetLoader`, which serves bundled files under `https://appassets.androidplatform.net/` like a normal site. JavaScript itself is off by default in an Android WebView; turn it on only where needed (MASWE-0034 covers access to local resources).

**Case: TikTok for Android, 2022 (CVE-2022-28799).** Dimitrios Valsamaras of Microsoft's research team reported a chain in TikTok's Android app (both flavours, over 1.5 billion combined installations from Google Play) to TikTok in February 2022. A user tapping one crafted link could have their account hijacked:

1. TikTok exported an https deep link, `https://m.tiktok.com/redirect`, that forwarded a query parameter to other deep links, including internal, non-exported ones.
2. One internal scheme, `<internal>://webview?url=<website>`, loaded a URL into a WebView. A filter rejected untrusted hosts by asking a server; adding two extra parameters to the link bypassed it.
3. That WebView attached a JavaScript bridge exposing "more than 70" methods. Some read or changed private profile data; others made **authenticated HTTP requests** to any URL and returned the reply, headers included.

Microsoft's proof of concept sent the user's video-upload authentication tokens to an attacker's server and changed their profile biography to "!! SECURITY BREACH !!". TikTok shipped a fix less than a month after disclosure (the US National Vulnerability Database, NVD, lists versions before 23.7.3 as affected), and Microsoft found no exploitation in the wild.

**Animation: TikTok CVE-2022-28799: one tap to an authenticated bridge (simplified)**
1. The victim taps a crafted https://m.tiktok.com link. TikTok's exported deep link handler receives it, as designed.
2. The exported redirect handler passes a query parameter on as an internal deep link, reaching a non-exported WebView screen.
3. A server-side filter should reject untrusted hosts. Two extra parameters in the link bypassed it, so the attacker's page loads.
4. The WebView has the JavaScript bridge attached. The attacker's script calls a method that makes an authenticated HTTP request with the user's session.
5. The reply, headers included, is returned to the attacker's script, which forwards tokens to its own server and can change the profile.
6. Any single fix breaks the chain: no forwarding to internal links, a host check that cannot be bypassed, or a bridge that only answers TikTok's own origin.

```
// Vulnerable: a deep link decides what the bridged WebView loads
class PromoWebActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val webView = WebView(this).also { setContentView(it) }
        val url = intent.data?.getQueryParameter("url") ?: return finish()
        webView.settings.javaScriptEnabled = true
        webView.addJavascriptInterface(AccountBridge(session), "account") // every frame, any origin
        webView.loadUrl(url)                                               // whatever the link says
    }
}
```
*Kotlin. Two independent mistakes: untrusted content in the WebView, and a privileged bridge that cannot tell who is calling.*

```
// Fixed: only our own https pages load, and only they can reach the bridge
val TRUSTED = setOf("shop.example.com")

val target = intent.data?.getQueryParameter("url")?.let(Uri::parse)
if (target == null || target.scheme != "https" || target.host !in TRUSTED) {
    return finish()                 // or open it in the user's browser, without the bridge
}
webView.settings.javaScriptEnabled = true
WebViewCompat.addWebMessageListener(
    webView, "account", setOf("https://shop.example.com")   // allowed origin rules
) { _, message, sourceOrigin, isMainFrame, reply ->
    if (isMainFrame) handleAccountRequest(message.data, reply)  // top frame of our origin only
}
webView.loadUrl(target.toString())
```
*Kotlin with AndroidX WebKit. addWebMessageListener injects the object only into frames whose origin matches the rules and tells the app the sender's origin, which addJavascriptInterface cannot. Not compiled.*

**The iOS equivalent.** In a `WKScriptMessageHandler`, check `message.frameInfo.securityOrigin` (and `frameInfo.isMainFrame`) against your own origin before acting, and never build JavaScript strings for `evaluateJavaScript` from untrusted data. The MASTG's iOS tests cover attacker-controlled URLs in WebViews (MASTG-TEST-0332), relaxed file access (0335) and native bridges (0376).

Microsoft's own list after the TikTok case: use an allowlist of trusted domains and open everything else in the default browser; keep the list current and watch for **expiring domains** (an attacker who registers a lapsed allowlisted domain inherits its trust); avoid partial string comparisons; keep staging and internal domains off the list.

**Defender view.** Prevent: no bridge at all where possible; otherwise origin-checked message listeners, an allowlist enforced *before* loading, JavaScript and file access off unless needed, and no login pages in WebViews (lesson 8). Detect: static search for `addJavascriptInterface`, `setJavaScriptEnabled(true)`, `setAllowFileAccess(true)` and `loadUrl` fed from intent data (semgrep rules exist for these); dynamic tests that open your own deep links with external URLs and watch what loads. Respond: a server-side kill switch for the remote content a WebView loads lets you contain a bridge bug before users update.

> **key:** A WebView bridge turns 'which page is loaded' into 'who can call our native code'. Control both: what may load, and which origin each bridge call came from.

**Quiz:** An app's WebView exposes `addJavascriptInterface(Bridge(), 'native')` and loads only `https://help.example.com`. The help site embeds a third-party chat widget in an iframe. What can the widget's script do?
A. Call the bridge's @JavascriptInterface methods, because the object is injected into every frame, including iframes
B. Nothing: iframes cannot see objects added by the app
C. Only read the page's text
D. Call the bridge only if the user taps inside the iframe

*Answer:* A. Call the bridge's @JavascriptInterface methods, because the object is injected into every frame, including iframes. Android's guidance says addJavascriptInterface injects the object into every frame, including iframes, with no way to check the calling frame's origin. Third-party content on your own page therefore reaches your native code. addWebMessageListener with origin rules, or no bridge, fixes it.

**Quiz:** In the TikTok chain, which single change would *not* by itself have broken the attack?
A. Stopping the redirect handler from forwarding to internal deep links
B. Making the host filter impossible to bypass
C. Restricting the bridge to TikTok's own origin
D. Making the App Link use a custom scheme instead of https

*Answer:* D. Making the App Link use a custom scheme instead of https. Swapping the https link for a custom scheme would not help: any app or page can still trigger a custom-scheme link, and it adds hijacking risk. Each of the other three removes a link in the chain: reaching the WebView, loading the attacker's page, or the page reaching privileged methods.

## Lesson 10: Local authentication: a fingerprint must unlock a key, not a boolean

**Local authentication** is the app asking the phone, not the server, to confirm the user is present: a fingerprint, a face scan or the device passcode. Banking apps use it before showing the balance; password managers before revealing a password.

Tiny example. Two apps both show a Face ID prompt before opening a vault. App A receives "success" and sets `unlocked = true`. App B's vault token is encrypted under a key that secure hardware (the Secure Enclave on iPhones) uses only after a real match, so the token is decrypted only then. On a lab device with Frida (lesson 5), a tester can make App A's callback report success without any face; the same trick gets nothing from App B, because no key was released. The MASTG calls A **event-bound** and B **crypto-bound** authentication.

**Why the event-bound kind fails.** The MASTG's iOS test (MASTG-TEST-0266) explains that the LocalAuthentication API "returning only a success or failure result" does not "securely store secrets or enforce any security", making it "susceptible to logic manipulation (e.g., bypassing an `if authenticated` check)". The Keychain, configured to require user presence, makes authentication "part of a secure data retrieval path (out-of-process)". The Android test (MASTG-TEST-0327) says the same of `BiometricPrompt.authenticate()` called without a `CryptoObject`. MASVS puts this under MASVS-AUTH-2; MASWE calls it *Local Authentication Can Be Bypassed* (MASWE-0020).

The platform pieces that make crypto-binding work: on Android, the **Keystore** holds key material that is non-exportable and, where the hardware supports it, bound to a TEE (trusted execution environment) or secure element; a key can be marked as usable only after user authentication. On iOS, the biometric match happens in the **Secure Enclave**, "a hardware-based security processor isolated from the rest of the system", which keeps the authentication data "out of reach even of the operating system".

**Animation: Event-bound versus crypto-bound biometric unlock**
1. Event-bound: the app shows the prompt; the system checks the face or finger and calls the app back with 'success'.
2. The app's decision is a value in its own memory. On a device the attacker controls, a hook can fire the same callback with no match at all.
3. Crypto-bound: the token is stored encrypted under a key that the Keystore or Keychain will only use after a fresh biometric match.
4. The match happens in secure hardware, which then performs the decryption. Only now does the app hold the token.
5. A faked callback now gains nothing: the key was never used, so the token stays encrypted. The hook would have to defeat the secure hardware itself (it can still read the token after the real user unlocks it on a compromised device, which is why server decisions matter).

```
// Vulnerable (event-bound): success is just a callback
val prompt = BiometricPrompt(this, executor, object : BiometricPrompt.AuthenticationCallback() {
    override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
        showVault(prefs.getString("token", null))    // nothing cryptographic happened
    }
})
prompt.authenticate(promptInfo)                      // no CryptoObject
```
*Kotlin. A hooked or replayed onAuthenticationSucceeded opens the vault, and the token was readable all along.*

```
// Fixed (crypto-bound): the Keystore key only works after a fresh strong biometric
KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore").apply {
    init(KeyGenParameterSpec.Builder("vault_key",
            KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setUserAuthenticationRequired(true)
        .setUserAuthenticationParameters(0, KeyProperties.AUTH_BIOMETRIC_STRONG) // 0 = every use
        .setInvalidatedByBiometricEnrollment(true)
        .build())
    generateKey()
}

// Later: unlock = decrypt, and the cipher only works inside a successful prompt
val cipher = Cipher.getInstance("AES/GCM/NoPadding").apply {
    init(Cipher.DECRYPT_MODE, vaultKey(), GCMParameterSpec(128, storedIv))
}
prompt.authenticate(promptInfo, BiometricPrompt.CryptoObject(cipher))
// in onAuthenticationSucceeded:
//   val token = result.cryptoObject!!.cipher!!.doFinal(encryptedToken)
```
*Kotlin, following Android's biometric guide. The prompt must allow BIOMETRIC_STRONG (Class 3). With a timeout of 0, encrypting the token the first time also needs a prompt (an ENCRYPT_MODE cipher in a CryptoObject). Not compiled.*

```
import LocalAuthentication
import Security

// Vulnerable (event-bound): a boolean gate in front of data the app can already read
LAContext().evaluatePolicy(.deviceOwnerAuthenticationWithBiometrics,
                           localizedReason: "Open your vault") { success, _ in
    if success { self.show(UserDefaults.standard.string(forKey: "token")) }
}

// Fixed (crypto-bound): the Keychain releases the item only after a fresh match
let access = SecAccessControlCreateWithFlags(nil,
    kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly,
    .biometryCurrentSet, nil)!
let add: [String: Any] = [
    kSecClass as String: kSecClassGenericPassword,
    kSecAttrAccount as String: "vault-token",
    kSecAttrAccessControl as String: access,
    kSecValueData as String: tokenData]
SecItemAdd(add as CFDictionary, nil)
// Reading it with SecItemCopyMatching shows the Face ID / Touch ID prompt itself
```
*Swift, adapted from Apple's article 'Accessing keychain items with Face ID or Touch ID' (which uses .userPresence; .biometryCurrentSet is the stricter flag, see below). Not compiled.*

**The settings that matter**, each with a MASTG test:

- **Strength.** Android sorts biometrics into Class 3 (`BIOMETRIC_STRONG`) and Class 2 (`BIOMETRIC_WEAK`) by how often they accept spoofs and impostors; crypto-binding needs Class 3.
- **Fallback.** Allowing the device passcode (`DEVICE_CREDENTIAL` on Android, `.deviceOwnerAuthentication` or `.userPresence` on iOS) is convenient, but anyone who has watched the owner type the passcode then passes. For sensitive transactions MASWE-0021 flags it as *Fallback to Non-biometric Credentials Allowed*.
- **Enrollment changes.** If someone adds their own fingerprint to the phone, should they open the vault? With `setInvalidatedByBiometricEnrollment(true)` (Android's default for biometric-only keys) or `.biometryCurrentSet` on iOS, the key or item is invalidated when biometrics change; `.userPresence` keeps working. MASWE-0022 covers keys that are not invalidated.
- **Validity window.** A timeout of 0 means authentication per use; a long window lets one unlock cover many operations (MASTG-TEST-0330 checks extended durations).

**Local is not remote.** A biometric prompt proves something to the phone, not to your server. For a server-side action such as a payment, use a key that *signs*: the Keystore or Secure Enclave key signs a server-issued challenge after a biometric match (a `Signature` CryptoObject on Android), and the server verifies the signature with the public key it registered. This is step-up authentication for sensitive actions (MASVS-AUTH-3). Long-lived signing keys are a public-key choice, so plan for migration: NIST Internal Report 8547 deprecates RSA and elliptic-curve keys after 2030 and disallows them after 2035.

**Defender view.** Prevent: crypto-bound unlock, Class 3 biometrics, invalidation on enrollment for high-value data. Detect: semgrep rules for `authenticate(` without a CryptoObject and `evaluatePolicy` guarding readable data (MASTG-DEMO-0090 and MASTG-TEST-0266). Respond: move secrets behind Keystore or Keychain access control and rotate any tokens that were stored readable.

> **warn:** Misconception: "we use Face ID, so the data is protected by Face ID." Only if the data is encrypted under a key that requires it. If the token sits in UserDefaults or SharedPreferences, the prompt protects nothing from someone with the device's files (lesson 4) or a hook (lesson 5).

**Quiz:** A tester hooks `onAuthenticationSucceeded` and calls it without touching the sensor. The app shows the vault screen, but the account balance stays blank and an error says 'decryption failed'. What does this show?
A. The app is event-bound and vulnerable
B. Frida is not working
C. The UI is event-bound, but the data is crypto-bound: the key was never used, so the secret stayed encrypted; worth noting the misleading screen, not a bypass
D. The biometric sensor is broken

*Answer:* C. The UI is event-bound, but the data is crypto-bound: the key was never used, so the secret stayed encrypted; worth noting the misleading screen, not a bypass. The vault screen opened on a faked event, but the protected data comes from a cipher that only works after a real match, so the hook gained nothing. That is the crypto-bound design working. The tester may note that the UI should not open before decryption succeeds.

**Quiz:** A password manager wants the vault to stop opening if a new fingerprint is added to the phone. Which iOS access control flag fits?
A. .userPresence
B. .biometryCurrentSet
C. .devicePasscode
D. kSecAttrAccessibleAlways

*Answer:* B. .biometryCurrentSet. Apple's documentation: with .biometryCurrentSet the item is invalidated if fingers are added or removed, or Face ID is re-enrolled. .userPresence stays usable after enrollment changes and also accepts the passcode. The last option is not an access control flag for biometrics at all.

## Lesson 11: The app is not the boundary: backend APIs seen through the app

Every lesson so far has ended in the same place: the client cannot be trusted with decisions. This lesson tests that idea directly. Once the proxy (lesson 4) shows the app's requests, the tester stops using the app and talks to the API as the app would, asking one question per request: *what does the server enforce, and what did it leave to the app?*

Tiny example. A dating app has a privacy switch, "hide my distance". With it on, the app shows no distance on your profile. The proxy shows that the API response for your profile still contains `"distance": 0.74`; the app simply does not display it. The privacy setting existed only in the user interface.

**A checklist for API tests through the app** (the prerequisite API course taught the underlying bugs: BOLA, excessive data exposure, rate limits):

- **Hidden fields.** Compare each response with what the screen shows. Fields the UI hides are still delivered (excessive data exposure, OWASP API3).
- **Client-side checks.** Anything the app validates (balances, limits, roles, premium flags) must be re-checked by the server. Replay the request with the check removed.
- **Object ids.** Replay requests with a second test account's ids (BOLA, API1). Use two accounts you own.
- **Inputs the app never sends.** Change values the UI cannot produce: negative quantities, other users' locations, a GPS position on another continent.
- **Rate.** Repeat a request quickly. Location queries, one-time password (OTP) checks and coupon redemptions all need server-side limits.

MASVS itself says that for authentication and authorization "the enforcement of these mechanisms must be on the remote endpoint", and points to OWASP's ASVS (Application Security Verification Standard) for the server.

**Case: Grindr location exposure, 2014 to 2019.** Grindr is a location-based dating app for gay and bisexual men, which shows nearby users with their distance.

- **2014.** Synack, a security company, reported two flaws to Grindr in March; its researcher Colby Moore showed that users could be located precisely. Synack wrote ([CSO](https://www.csoonline.com/article/2604777/grindr-vulnerability-places-men-in-harms-way.html)) that the option to disable distance "was only respected in the app's user interface"; the location still reached Grindr's server and could be retrieved by anyone. Reports followed that authorities in Egypt had used the app to locate gay men. In September 2014 Grindr hid distances by default in several countries with anti-gay laws; Synack showed that spoofing the requester's location to Cairo still returned precise distances; a later fix set distance off for those countries in the API, but users elsewhere could still be tracked in real time.

- **2016.** Nguyen Phong Hoang, Yasuhito Asano and Masatoshi Yoshikawa, researchers in Japan, showed *colluding trilateration*: even with distance hidden, Grindr listed nearby users "in an ascending order of their distances", so the two neighbours on either side of a hidden user bound their distance, and fake accounts moved around narrow it down.
- **2019.** [Pen Test Partners](https://www.pentestpartners.com/security-blog/dating-apps-that-track-users-from-home-to-work-and-everywhere-in-between/), a UK security firm, could still locate users of Grindr, Romeo, Recon and 3fun (nearly 10 million users) by querying from spoofed positions, and found locations stored to 8 decimal places. Recon fixed it by reducing precision and snapping to a grid; Grindr did not respond to the researchers.

**Trilateration** finds a point from its distances to known points. One distance puts the victim somewhere on a circle around the observer; two circles meet in at most two points; a third distance picks one. An attacker who can ask "how far is user X from position P?" for three positions P they choose gets X's location. The figure and script below use a toy flat grid in kilometres, and show the fix Pen Test Partners recommended: store a coarse position and snap it to a grid before computing any distance.

**Animation: Three spoofed positions locate a user (toy grid, 1 cell = 1 km)**
1. The API returns the distance from the requester to user V. From one position, V could be anywhere on a 2.865 km circle around A.
2. The attacker spoofs a second position, B, 4 km east, and asks again: 2.291 km. Two circles cross in at most two points.
3. A third position, C, 4 km north, picks the point: V is at (2.37, 1.61). The script below recovers it with zero error.
4. Fixed server: it stores only V's 1 km grid cell, centre (2.5, 1.5), and returns whole kilometres from there: 3, 2 and 4 km.
5. The best guess from the coarse answers is 548 m from V, and asking again from new positions cannot beat the cell: every answer is computed from the same cell centre.

```
import math

victim = (2.37, 1.61)                       # km on a flat local grid (toy)
observers = [(0.0, 0.0), (4.0, 0.0), (0.0, 4.0)]   # three spoofed positions

def dist(a, b):
    return math.hypot(a[0] - b[0], a[1] - b[1])

def solve(obs, d):
    # Subtract circle equations pairwise: two linear equations in x, y
    (x1, y1), (x2, y2), (x3, y3) = obs
    a1, b1 = 2 * (x2 - x1), 2 * (y2 - y1)
    c1 = d[0]**2 - d[1]**2 - x1**2 + x2**2 - y1**2 + y2**2
    a2, b2 = 2 * (x3 - x1), 2 * (y3 - y1)
    c2 = d[0]**2 - d[2]**2 - x1**2 + x3**2 - y1**2 + y3**2
    det = a1 * b2 - a2 * b1
    return ((c1 * b2 - c2 * b1) / det, (a1 * c2 - a2 * c1) / det)

def snap(p, cell=1.0):                      # server stores only the grid cell centre
    return tuple((math.floor(v / cell) + 0.5) * cell for v in p)

exact = [dist(o, victim) for o in observers]
print("API returns exact distances:", [round(x, 3) for x in exact])
est = solve(observers, exact)
print(f"recovered position: ({est[0]:.2f}, {est[1]:.2f})  error {dist(est, victim)*1000:.0f} m")

cell = snap(victim)
coarse = [round(dist(o, cell)) for o in observers]  # whole km, from the cell centre
print("API returns snapped, rounded distances:", coarse)
est2 = solve(observers, coarse)
print(f"best guess: ({est2[0]:.2f}, {est2[1]:.2f})  error {dist(est2, victim)*1000:.0f} m")
```
*trilat.py. A geometry illustration on made-up coordinates; it calls no API.*

```
$ python3 trilat.py
API returns exact distances: [2.865, 2.291, 3.366]
recovered position: (2.37, 1.61)  error 0 m
API returns snapped, rounded distances: [3, 2, 4]
best guess: (2.62, 1.12)  error 548 m
```
*Real output. Snapping is deterministic, so repeated queries return the same coarse answer; random noise added per query can be averaged away, and the 2016 study learned the noise pattern of Hornet, another gay dating app, empirically.*

**What the server should do**, from Synack's and Pen Test Partners' recommendations and the study's results:

- **Enforce privacy settings in the API.** If a user hides their distance, the response must not contain it, and the ordering of results must not leak it either (the 2016 sorting attack).
- **Collect and store less precision.** Pen Test Partners noted that three decimal places of latitude and longitude is roughly street or neighbourhood level; 8 decimal places is "sub-millimetre", more than any phone can measure.
- **Snap to a grid** before computing distances, so every answer comes from the cell centre.
- **Detect spoofing and scraping.** Flag accounts whose position jumps between distant places, or that query many users from many positions; rate-limit location updates.

**Defender view.** Prevent: the list above, plus field-level filtering of every response on the server. Detect: monitoring for impossible travel in reported positions and for bulk profile queries per account. Respond: reduce precision for all users at once, server-side, without waiting for app updates. This is also MASVS-PRIVACY-2: "The app prevents identification of the user."

> **key:** A setting enforced only in the app's user interface is a display preference, not a privacy control. Test every privacy and permission setting by reading the raw API response.

**Quiz:** A tester toggles 'hide my age' in a dating app, then checks their own profile through the proxy from a second test account. The screen shows no age, but the JSON has `"birth_year": 1994`. How should this be reported?
A. As server-side excessive data exposure: the API ignores the privacy setting and sends the field anyway
B. Not a finding, since the app hides it correctly
C. As a client-side rendering bug to be fixed in the app
D. As a certificate pinning failure, because the proxy could read it

*Answer:* A. As server-side excessive data exposure: the API ignores the privacy setting and sends the field anyway. The setting must be enforced where the data leaves the server; any client, including a script, receives the field. It is OWASP API3 (Broken Object Property Level Authorization, its excessive data exposure half) and a MASVS-PRIVACY concern. The proxy only made it visible; the tester used their own lab setup and two accounts they control.

**Quiz:** A location app adds random noise of up to 500 m to every distance it returns, recalculated on each request. Why is this weaker than snapping to a grid?
A. Noise makes the app slower
B. Grids are required by law
C. Random noise reveals the user's grid cell
D. Averaging many noisy answers converges on the true distance, while snapped answers are identical every time and cannot be refined

*Answer:* D. Averaging many noisy answers converges on the true distance, while snapped answers are identical every time and cannot be refined. Independent noise on each query averages out over repeated requests, so a patient attacker recovers precise distances; the 2016 study even worked out Hornet's obfuscation pattern from observations. A snapped position gives the same coarse answer every time.

## Lesson 12: Resilience and attestation: what an app can prove, and what it cannot

Some apps must defend against their own users: a game against cheaters, a bank against fraud on rooted phones, a streaming app against copying. MASVS-RESILIENCE has four controls for this: the app validates the integrity of the platform (1), implements anti-tampering (2), anti-static analysis (3) and anti-dynamic analysis (4). MASVS also describes them as defence in depth whose absence "does not in itself constitute a vulnerability" (lesson 1).

Tiny example. Here is the complete root detection of UnCrackable Level 1, exactly as jadx decompiled it in lesson 3:

```
package sg.vantagepoint.a;

import android.os.Build;
import java.io.File;

public class c {
    public static boolean a() {
        for (String str : System.getenv("PATH").split(":")) {
            if (new File(str, "su").exists()) {
                return true;
            }
        }
        return false;
    }

    public static boolean b() {
        String str = Build.TAGS;
        return str != null && str.contains("test-keys");
    }

    public static boolean c() {
        for (String str : new String[]{"/system/app/Superuser.apk", "/system/xbin/daemonsu",
                "/system/etc/init.d/99SuperSUDaemon", "/system/bin/.ext/.su",
                "/system/etc/.has_su_daemon", "/system/etc/.installed_su_daemon",
                "/dev/com.koushikdutta.superuser.daemon/"}) {
            if (new File(str).exists()) {
                return true;
            }
        }
        return false;
    }
}
```
*Real jadx output for sg/vantagepoint/a/c.java (one long line wrapped). Three checks from the MASTG's list: an su binary on the PATH, a build signed with test keys (a sign of a custom ROM, a replacement Android system image), and files left by old rooting tools.*

Read it as a tester would. The names `a`, `b`, `c` are **obfuscated**: the build tool renamed them (Android's R8 shortens names, its documentation's example being `com.example.MyActivity` becoming `a.b.a`). Yet the logic is plain: three methods, each returning a boolean, all called in one place, `MainActivity.onCreate`, which shows "Root detected!" and exits when the dialog is dismissed. Each of the three is one hook (lesson 5) away from always returning false.

The MASTG is frank: root detection "is not very effective by itself", though "multiple root checks that are scattered throughout the app" improve an overall anti-tampering scheme. On Android 11 and later, package-visibility rules even make checks for root manager apps report "not installed" unless the app declares those packages. Obfuscation, anti-debugging and integrity checks raise the cost the same way: they slow analysis; they do not stop someone who controls the device.

**Attestation moves the judgement off the device.** Instead of the app asking itself "am I genuine?", which a modified app can answer falsely, the server asks the platform vendor's secure hardware. Apple's documentation states the reason in one line: "You can't rely on your app's logic to perform security checks on itself because a compromised app can falsify the results."

**Apple App Attest** (part of the DeviceCheck framework), per Apple's documentation:

1. The app generates a key pair per user per device; the private key lives in the **Secure Enclave**, "from where no process can ever directly read or modify it".
2. The server sends a one-time **challenge** (at least 16 bytes). The app asks Apple to attest the key with the challenge's hash embedded; Apple's servers certify that the key belongs to a valid instance of the app on genuine Apple hardware.
3. The server verifies the attestation: the certificate chain to Apple's root, the embedded nonce (a value used once, derived from the challenge), the app ID hash, a counter of 0, and stores the public key.
4. Later, for sensitive requests, the app sends an **assertion**: the request plus a fresh challenge, signed by the attested key, with a counter that must increase each time.

**Animation: App Attest: attest once, then sign sensitive requests**
1. The app creates a key pair in the Secure Enclave and asks the server for a one-time challenge.
2. The app asks Apple to attest the key, embedding hash(c1). Apple certifies the key belongs to this app on genuine hardware.
3. The server verifies the chain to Apple's root, the nonce built from c1, the app ID and counter 0, then stores the public key for this user and device.
4. For a sensitive action the app signs the request together with a fresh challenge. Counter 1.
5. The server checks the signature with the stored key, that the counter increased and that c2 is unused, then performs the action.
6. A replay of the same bytes fails (counter not higher, challenge used). An edited request fails the signature. A modified app never got an attested key.

```
# Simplified model of App Attest assertion checks (server side).
# Real assertions are CBOR (a compact binary format) objects with authenticator data; here we keep
# only the parts the checks need: a counter, the client data and a signature.
import hashlib, json, secrets
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec

device_key = ec.generate_private_key(ec.SECP256R1())   # lives in the Secure Enclave
server = {"pubkey": device_key.public_key(), "counter": 0, "challenges": set()}

def new_challenge():
    c = secrets.token_hex(16)
    server["challenges"].add(c)
    return c

def app_assert(request, counter):                       # what the app sends
    client_data = json.dumps(request, sort_keys=True).encode()
    auth_data = counter.to_bytes(4, "big")
    nonce = hashlib.sha256(auth_data + hashlib.sha256(client_data).digest()).digest()
    sig = device_key.sign(nonce, ec.ECDSA(hashes.SHA256()))
    return {"auth_data": auth_data, "client_data": client_data, "sig": sig}
```
*Part 1 of assert_check.py (Python with the cryptography package). The nonce is built as Apple describes: SHA-256 of the authenticator data plus the hash of the client data.*

```
def verify(a):
    nonce = hashlib.sha256(a["auth_data"] + hashlib.sha256(a["client_data"]).digest()).digest()
    try:
        server["pubkey"].verify(a["sig"], nonce, ec.ECDSA(hashes.SHA256()))
    except Exception:
        return "reject: bad signature"
    counter = int.from_bytes(a["auth_data"], "big")
    if counter <= server["counter"]:
        return "reject: counter did not increase (replay)"
    ch = json.loads(a["client_data"])["challenge"]
    if ch not in server["challenges"]:
        return "reject: unknown or used challenge"
    server["challenges"].discard(ch)
    server["counter"] = counter
    return "accept"

a1 = app_assert({"action": "redeem", "points": 500, "challenge": new_challenge()}, 1)
print("1st request:      ", verify(a1))
print("same bytes again: ", verify(a1))
tampered = dict(a1, client_data=a1["client_data"].replace(b"500", b"900"))
print("edited by a proxy:", verify(tampered))

# Output:
# 1st request:       accept
# same bytes again:  reject: counter did not increase (replay)
# edited by a proxy: reject: bad signature
```
*Part 2 with its real output. The real service also checks the app ID hash and Apple's certificate chain at attestation time; this model covers only the per-request checks.*

**Google Play Integrity API** gives Android servers the equivalent signal. The app requests an integrity token and sends it to its backend; for standard requests, the backend has Google's server decrypt and verify it, then decides. The verdicts include:

- `appIntegrity.appRecognitionVerdict`: `PLAY_RECOGNIZED` (the app and certificate match what Google Play distributes), `UNRECOGNIZED_VERSION` (they do not: a modified or re-signed build) or `UNEVALUATED`.
- `deviceIntegrity`: `MEETS_DEVICE_INTEGRITY` (a genuine, certified Android device; on Android 13 and later, hardware-backed proof of a locked bootloader and certified system image), optional `MEETS_BASIC_INTEGRITY`, and `MEETS_STRONG_INTEGRITY`, which on Android 13 and later also requires security updates within the last year.
- `accountDetails`: whether the user installed or paid for the app through Google Play.

Bind each token to the action: put a hash of the request's important fields in `requestHash`, and check on the server that it matches, along with the package name and a fresh timestamp. Google's documentation warns that without it, "the integrity token will be bound only to the device, but not to the specific request".

**Limits, stated by the sources themselves.** MASVS warns that relying on Play Integrity or App Attest causes **platform lock-in**, excluding legitimate users of other Android flavours such as LineageOS or /e/OS. Google says the API "works best when used alongside other signals" and recommends collecting verdicts without enforcement first, to see what blocking would cost. Attestation proves "genuine app on genuine device", not "honest user": a real app on a real phone can still be driven by a fraudster, so rate limits, business-logic checks and fraud scoring remain (Apple's attestation receipt can be used to request a fraud-risk metric). App Attest keys do not survive reinstall or device migration, so plan for re-attestation.

**Defender view.** Prevent: decide sensitive actions on the server using attestation verdicts as one signal; keep client-side checks as speed bumps only. Detect: track rates of `UNRECOGNIZED_VERSION`, failed attestations and assertion counter anomalies per account. Respond: step-up checks or blocks for failing clients, with a path for legitimate users on unsupported devices.

> **warn:** Misconception: "the app checks Play Integrity, so we're safe." If the app reads the verdict and decides locally, a hook changes the decision. The token must go to your server, and your server must decide.

**Quiz:** A banking app's backend accepts transfers only when the request carries an integrity token whose verdict is PLAY_RECOGNIZED and MEETS_DEVICE_INTEGRITY, but it never sets or checks requestHash. What can an attacker on a genuine device with the genuine app do?
A. Nothing, because the token proves the app is genuine
B. Only read their own balance
C. Obtain a valid token from the genuine app and attach it to a different, edited request, since the token is bound to the device but not to this request
D. Forge tokens offline with the app's public key

*Answer:* C. Obtain a valid token from the genuine app and attach it to a different, edited request, since the token is bound to the device but not to this request. Google's documentation: without requestHash the token is bound only to the device, not to the specific request. Hash the transfer's fields into requestHash and compare on the server. Tokens are signed and encrypted by Google, so forging them offline is not the realistic route.

**Quiz:** In the assertion model, why must the server check that the counter increases, when the signature already proves the request came from the attested key?
A. Because signatures can be forged when the counter is low
B. Because the counter encrypts the request
C. Because Apple requires a counter on every HTTP request
D. Because a captured, validly signed request could otherwise be replayed as-is; the counter and the one-time challenge make each assertion usable once

*Answer:* D. Because a captured, validly signed request could otherwise be replayed as-is; the counter and the one-time challenge make each assertion usable once. A signature says who signed, not how many times the bytes may be used. Our run shows the replay passing the signature check but failing the counter check. Apple's server-side steps include both the counter comparison and matching the one-time challenge.

## Lesson 13: Running a mobile app assessment end to end, and where to practise

The previous lessons were techniques. A client engagement puts them in order, inside an agreement, and ends in a report a developer can act on.

Tiny example of scope, the first page of every mobile test: *"Shop app version 4.12 for Android and iOS, release and debug builds provided; backend api.shop.example.com in staging only; two test accounts per role; profile MAS-L2+P; out of scope: payment provider's pages, denial of service."* Every later decision (which build to proxy, which accounts to swap ids between, whether resilience findings count) follows from that paragraph.

**Before testing.** As the *Security basics* course set out, test only apps and systems you own or have written permission to test; unauthorised access is a crime under laws such as the US CFAA and the UK Computer Misuse Act. For mobile work the permission should name: the app versions and platforms, the backend environments and hosts, the accounts you may use, whether you may root or jailbreak test devices and instrument the app, and how to handle personal data you see. Ask the client for **debug builds** (no store DRM, user CAs trusted) and, if possible, source code, which speeds up every lead from static analysis.

Choose the profile with the client (lesson 1). NIST SP 800-163 Rev. 1, *Vetting the Security of Mobile Applications*, from the US National Institute of Standards and Technology, describes the same process for organisations vetting apps before allowing them on their devices; MAS points to it for app vetting.

**Animation: A two-week mobile assessment, phase by phase**
1. Days 0 to 2: static work on both packages: manifest and Info.plist review, decompilation, endpoint and secret inventory (lessons 2 and 3). It produces the leads list.
2. Days 1 to 3: lab set-up and dynamic baseline: proxy, file and log snapshots around every feature (lesson 4). It overlaps the static work, since leads need a running app to confirm.
3. Days 3 to 7: platform tests: IPC, providers, deep links, WebViews, local auth (lessons 6 to 10), with instrumentation where needed (lesson 5).
4. Days 5 to 9: backend through the app: authorization with two accounts, hidden fields, client-side checks, rate limits, attestation (lessons 11 and 12).
5. Days 8 to 10: report and retest plan. Writing starts before testing ends, because evidence is easiest to capture while the set-up is live.

**The rest of the checklist.** Four MASVS areas have come up only in passing; a complete test covers them too.

- **MASVS-CODE**: the app requires an up-to-date platform (minSdkVersion, lesson 3), can force users to update, uses components without known vulnerabilities (the EngageSDK case in lesson 6 is exactly this; MASWE-0044), and validates all untrusted input, including SQL in content providers and deserialization.
- **MASVS-PLATFORM-3**, the user interface: sensitive screens hidden from screenshots and the app switcher (Android's `FLAG_SECURE`; MASWE-0038), no one-time codes or balances in notifications (MASWE-0037), protection against overlay attacks where another app draws over yours (MASWE-0039).
- **MASVS-CRYPTO**: current algorithms and modes, keys from the platform keystore, no hardcoded keys.
- **MASVS-PRIVACY**: the app minimises access to sensitive data, prevents identification of the user (the Grindr case), is transparent about collection, and gives users control. MASVS adds that privacy work does not replace a DPIA (Data Protection Impact Assessment) under GDPR, the EU's General Data Protection Regulation.

**Reporting.** Each finding names the MASVS control, the MASWE weakness and the MASTG test, with evidence a developer can reproduce on their own device, the impact under the agreed profile, and a fix that follows platform guidance. Two rules from this course: say what an attacker needs (another app on the device? the user's unlocked phone? nothing but an account?), because that sets severity; and separate server-side root causes from client symptoms, because the server fix protects every app version at once.

```
id: SHOP-07
title: Vault unlock is event-bound; token readable without biometric match
platform: Android, app version 4.12 (release build)
masvs: MASVS-AUTH-2
maswe: MASWE-0020 Local Authentication Can Be Bypassed
mastg: MASTG-TEST-0327 (static), confirmed at runtime on a lab device
attacker_needs: the unlocked device, or the app's files (backup, root)
evidence: BiometricPrompt.authenticate(promptInfo) called without a CryptoObject;
  token stored in shared_prefs/session.xml in plaintext (screenshot 7a, 7b)
severity: medium (profile MAS-L2)
fix: encrypt the token with a Keystore key created with
  setUserAuthenticationRequired(true) and AUTH_BIOMETRIC_STRONG; decrypt
  only via BiometricPrompt.CryptoObject (Android biometric guide)
retest: decrypt fails after a hooked success callback; file holds ciphertext only
```
*A finding record (YAML, a plain data format). Ids, versions and evidence references are illustrative.*

**Shift it left.** Much of this can run on every build: semgrep rules (the MASTG uses semgrep, which "is able to scan Java, Kotlin and Swift", in many of its tests), Android Lint's security checks, MobSF scans of the release package, and the manifest and container scripts from lessons 3 and 4 against a test build after an automated login. Automation keeps fixed findings fixed; people still find chains like TikTok's and logic like Grindr's.

**Careers.** Mobile app testing is a specialisation within application security and penetration testing. GIAC (Global Information Assurance Certification, a security certification body) offers the **GMOB** (Mobile Device Security Analyst) certification, which covers assessing and managing "mobile device and application security".

**Practise legally.** On your own computer and test devices only:

- The [MAS Crackmes](https://mas.owasp.org/crackmes/) (UnCrackable Levels 1 to 4 for Android, two levels for iOS) are OWASP's reverse engineering challenges, used as examples throughout the MASTG. Start with Level 1: you already know its manifest, signature and root checks from lessons 2, 3 and 12.
- The MASTG's [reference applications](https://mas.owasp.org/MASTG/apps/) list deliberately vulnerable apps for practice, such as AndroGoat and DIVA Android; the project notes that only its own MASTG apps and Crackmes are tested and maintained by MAS.
- Build a small app of your own with an exported activity, a deep link and a WebView bridge, then test it with the tools from this course, fix it, and confirm the fix with the same test.

> **key:** A mobile assessment is three tests in one: the package (what anyone can read), the platform (what other apps and the device can reach) and the backend (what the server actually enforces). Most serious findings sit in the last two.

**Quiz:** The scope says 'profile MAS-L2+P'. During testing you find the app has no jailbreak detection and no obfuscation. How should these appear in the report?
A. As informational observations at most, since MAS-R is not in the agreed profile and their absence is not in itself a vulnerability
B. As high-severity findings under MASVS-STORAGE
C. They should not be mentioned at all
D. As critical, because the backend can be called directly

*Answer:* A. As informational observations at most, since MAS-R is not in the agreed profile and their absence is not in itself a vulnerability. Resilience controls belong to MAS-R. Under L2+P they are optional defence in depth, so at most an observation, perhaps with a note on when they would matter (fraud, cheating). Calling the API directly is a backend question, answered by server-side checks, not by client obfuscation.

**Quiz:** Which finding is best fixed on the server rather than in the app?
A. A WebView bridge exposed to all frames
B. An event-bound biometric check
C. An exported activity forwarding nested intents
D. A 'hide my distance' setting that the API ignores, returning precise distances anyway

*Answer:* D. A 'hide my distance' setting that the API ignores, returning precise distances anyway. The distance is in the API response, so any client receives it; only the server can stop sending it, and that fix protects every app version immediately. The other three are client bugs on the device, fixed by app updates (and, for the bridge, also by what the server lets the WebView load).

## Sources

- [OWASP MASVS: Mobile Application Security Verification Standard](https://mas.owasp.org/MASVS/)
- [OWASP MAS Testing Profiles](https://mas.owasp.org/Profiles/)
- [OWASP MASTG: Mobile Application Security Testing Guide](https://mas.owasp.org/MASTG/)
- [OWASP MASWE: Mobile Application Security Weakness Enumeration](https://mas.owasp.org/MASWE/)
- [MASTG-TOOL-0031: Frida](https://mas.owasp.org/MASTG/tools/generic/MASTG-TOOL-0031/)
- [MASTG-TECH-0058: Exploring the App Package (iOS)](https://mas.owasp.org/MASTG/techniques/ios/MASTG-TECH-0058/)
- [Android: android:exported risks](https://developer.android.com/privacy-and-security/risks/android-exported)
- [Android: Intent redirection](https://developer.android.com/privacy-and-security/risks/intent-redirection)
- [Android: Pending intents](https://developer.android.com/privacy-and-security/risks/pending-intent)
- [Microsoft: Intent redirection in a third-party SDK (EngageSDK), April 2026](https://www.microsoft.com/en-us/security/blog/2026/04/09/intent-redirection-vulnerability-third-party-sdk-android/)
- [Microsoft: Dirty Stream attack, May 2024](https://www.microsoft.com/en-us/security/blog/2024/05/01/dirty-stream-attack-discovering-and-mitigating-a-common-vulnerability-pattern-in-android-apps/)
- [Android: Verify App Links](https://developer.android.com/training/app-links/verify-android-applinks)
- [Apple: Supporting associated domains](https://developer.apple.com/documentation/xcode/supporting-associated-domains)
- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252)
- [Microsoft: One-click account hijacking in TikTok for Android (CVE-2022-28799)](https://www.microsoft.com/en-us/security/blog/2022/08/31/vulnerability-in-tiktok-android-app-could-lead-to-one-click-account-hijacking/)
- [Android: WebView native bridges](https://developer.android.com/privacy-and-security/risks/insecure-webview-native-bridges)
- [MASTG-TEST-0327: Event-bound biometric authentication (Android)](https://mas.owasp.org/MASTG/tests/android/MASVS-AUTH/MASTG-TEST-0327/)
- [Android: Show a biometric authentication dialog](https://developer.android.com/identity/sign-in/biometric-auth)
- [Apple: Accessing keychain items with Face ID or Touch ID](https://developer.apple.com/documentation/localauthentication/accessing-keychain-items-with-face-id-or-touch-id)
- [Apple: Establishing your app's integrity (App Attest)](https://developer.apple.com/documentation/devicecheck/establishing-your-app-s-integrity)
- [Android: Play Integrity API overview](https://developer.android.com/google/play/integrity/overview)
- [Daniel Wood: CVE-2014-0647, Starbucks iOS insecure data storage (Bugtraq)](https://seclists.org/bugtraq/2014/Jan/33)
- [Hoang, Asano, Yoshikawa: Your Neighbors Are My Spies (location privacy in dating apps)](https://arxiv.org/abs/1604.08235)
- [The Record: Tea app data theft, stolen IDs leaked (2025)](https://therecord.media/tea-app-data-breach-stolen-ids-leaked)
