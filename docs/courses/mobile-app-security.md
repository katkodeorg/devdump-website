# Mobile app security testing: OWASP MASVS and MASTG

Test Android and iOS apps as MASVS and MASTG describe: app packages, static and dynamic analysis, Frida, intents, providers, deep links, WebViews, biometrics, backend APIs and attestation.

Security · Core · 13 lessons · about 180 minutes · https://devdump.katkode.com/courses/mobile-app-security

Why it matters: Mobile pentest roles and OWASP MAS; eMAPT and GMOB; existing coverage is platform-level.

Prerequisites: [Wireless and mobile security](https://devdump.katkode.com/courses/wireless-mobile-security.md), [API security, OAuth and JWT](https://devdump.katkode.com/courses/api-oauth-jwt.md)

## What you will learn

- Choose MAS testing profiles from a threat model, and name each finding by its MASVS control, MASWE weakness and MASTG test
- Unpack and decompile an APK, check its manifest for leads, and list the endpoints that an IPA or APK references
- Prepare a lab device with a proxy, and explain what Frida instrumentation can observe and change
- Find and fix flaws in exported components, intent redirection, file names and deep links in Android and iOS apps
- Secure WebView bridges, and explain each step of the TikTok CVE-2022-28799 attack chain
- Explain why biometric unlock must be bound to cryptography, and write the Keystore and Keychain fixes
- Test what a backend enforces compared with what the app hides, with the Grindr location cases as examples
- Explain what App Attest and Play Integrity prove, verify their results on the server, and state their limits

## Lesson 1: The attacker holds the phone: OWASP MAS and its threat model

A web application's code runs on a server that you control. A mobile app's code runs on a phone that you do not control. Every string, every check and every hidden button ships to whoever installs the app.

Tiny example. A coffee app gives 10 loyalty points per purchase. The redeem screen hides a *Redeem 500* button from users with fewer than 500 points. A tester points the phone at an intercepting proxy (a tool on their laptop that shows and can edit every request; lesson 4). The tester sees the request `POST /redeem {"points": 500}` and sends it from an account that holds 20 points.

If the server does not check the balance itself, the hidden button was never a control. The app decided what to *show*. Only the server can decide what is *allowed*.

This course teaches you to test apps for mistakes like that one. We use the standard that the industry uses: the **OWASP MAS** project (Mobile Application Security, from OWASP, the Open Worldwide Application Security Project). The prerequisite course *Wireless and mobile security* introduced MAS in its storage and networking lessons. MAS has three parts:

- **MASVS**, the Mobile Application Security Verification Standard: *what must be true* of a secure app, as numbered controls.
- **MASWE**, the Mobile Application Security Weakness Enumeration: *what goes wrong*, as named weaknesses.
- **MASTG**, the Mobile Application Security Testing Guide: *how to check*, as techniques, tools and numbered tests.

The prerequisite course covered MASVS-STORAGE and MASVS-NETWORK (secrets on disk, TLS and pinning). We assume that knowledge and cover the rest.

MASVS groups its controls into eight areas:

- **STORAGE**: sensitive data at rest. **CRYPTO**: cryptography and key management.
- **AUTH**: authentication and authorization, including local authentication such as biometrics.
- **NETWORK**: data in transit.
- **PLATFORM**: interaction with the platform and other apps. This includes IPC (inter-process communication), WebViews and the user interface.
- **CODE**: data processing, untrusted input, and updates that keep the app and its components current.
- **RESILIENCE**: resistance to reverse engineering and tampering.
- **PRIVACY**: minimising personal data, and being transparent about it.

Each control has the form `MASVS-AREA-n`. For example, MASVS-PLATFORM-2 is "The app uses WebViews securely."

**Animation: Who attacks a mobile app, and from where**
1. The app talks to its backend. Each attacker position on this map is a different threat, and each needs different tests.
2. Another app on the same phone can send the app intents, links and files. The sandbox keeps it out of the app's files, not out of the app's front doors.
3. A network attacker sits between app and API. The prerequisite course covered this one: TLS validation and pinning.
4. Someone with the device itself: a thief, a forensic examiner, or malware with root. They read files and memory directly.
5. The user is the attacker: they own the phone, can root it, decompile the app and change it while it runs. Cheaters and fraudsters live here.
6. And anyone can skip the app entirely and call the API with their own client. Whatever the app hides, the backend must still enforce.

Not every app needs protection against every attacker position. MAS turns the map into **MAS Testing Profiles**. Each profile has a stated attacker model:

- **MAS-L1** (Essential Security): "Other applications installed on the device are adversaries."
- **MAS-L2** (Advanced Security): "The operating system cannot be trusted, and attackers may have physical access to the device."
- **MAS-R** (Resilient Security): "The user of the device is an attacker, including reverse engineers and cheaters."
- **MAS-P** (Baseline Privacy): not centred on an attacker. This profile protects users' personal data.

The project gives examples. A news app is L1+P. An ad-supported weather app adds R to protect ad revenue. A messenger or health app is L2+P. A banking or game app is L2+P+R.

MAS reworked the old verification levels L1, L2 and R into profiles, in the 2023 MASVS refactoring and the 2026 MASWE refactoring. Specialised profiles also exist, such as MAS-EUDIW for the EU Digital Identity Wallet.

**One finding, three ids.** Suppose a banking app unlocks its vault when a fingerprint callback says "success", and no key takes part (lesson 10). A report names this finding in three ways:

- the **control** that it breaks: MASVS-AUTH-2, "The app performs local authentication securely according to the platform best practices";
- the **test** that found it: MASTG-TEST-0327, *References to APIs for Event-Bound Biometric Authentication* (Android);
- the **weakness**: MASWE-0020, *Local Authentication Can Be Bypassed*, so that developers can look up the general pattern.

You will also meet the **OWASP Mobile Top 10**. Its 2024 edition lists ten risks:

- M1 Improper Credential Usage
- M2 Inadequate Supply Chain Security
- M3 Insecure Authentication/Authorization
- M4 Insufficient Input/Output Validation
- M5 Insecure Communication
- M6 Inadequate Privacy Controls
- M7 Insufficient Binary Protections
- M8 Security Misconfiguration
- M9 Insecure Data Storage
- M10 Insufficient Cryptography

The Top 10 is an awareness list of risks. MASVS is the testable standard. Use the Top 10 to explain risks, and use MASVS and MASTG to test.

> **key:** Treat everything inside the app as readable and changeable by its user. The app's job is to protect the user's data from *other* parties (other apps, thieves, the network). Decisions about what a user is allowed to do belong on the server.

> **warn:** Misconception: "no root detection" is automatically a finding. MASVS states that the absence of resilience measures "does not in itself constitute a vulnerability". Missing root detection matters only when the profile includes MAS-R, for example to protect against fraud or cheating.

**Quiz:** A mobile game sells in-game coins. The studio worries that players will modify the app to unlock paid items for free. Which MAS testing profile targets that attacker?
A. MAS-L1, because other installed apps are the adversary
B. MAS-L2, because the operating system cannot be trusted
C. MAS-R, because the user of the device is the attacker
D. MAS-P, because coins are personal data

*Answer:* C. MAS-R, because the user of the device is the attacker. MAS-R's attacker model is the device's own user, including reverse engineers and cheaters. L1 and L2 protect the user from other parties. P is about personal data. Note that R only makes cheating slower: the coin balance itself must still live on the server.

**Quiz:** A tester's report on a news-reading app lists 'App does not detect rooted devices' as a high-severity finding. What is the best review comment?
A. Downgrade or drop it: for an L1+P app, missing resilience controls are not in themselves a vulnerability
B. Keep it high: every app must block rooted devices under MASVS-STORAGE
C. Keep it, but rename it to M9 Insecure Data Storage
D. Replace it with a request to add certificate pinning

*Answer:* A. Downgrade or drop it: for an L1+P app, missing resilience controls are not in themselves a vulnerability. MASVS-RESILIENCE says that the absence of these measures does not itself constitute a vulnerability. These measures apply when the threat model includes the user as attacker (MAS-R). A news app is the project's own example of L1+P. Root detection is not a storage control, and pinning answers a network threat.

## Lesson 2: Inside an APK and an IPA: what anyone can download and read

Every assessment starts with the file that the store delivers. Anyone can get this file, so anything inside it is public. The prerequisite course showed that an APK (the Android install file) is a ZIP archive. It also showed that anyone can read secrets compiled into an APK. Here we open one properly.

Our specimen is **UnCrackable Level 1**, a practice app that OWASP publishes for exactly this purpose (the MAS Crackmes, lesson 13). To list the archive, you need nothing but `unzip`:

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
*Real output (four icon lines shortened). The whole app is 13 files. A production app has thousands of files, but the same parts.*

**Animation: The parts of an APK and what each tells a tester**
1. An APK is a ZIP file with a fixed layout. Nothing in it is hidden from the person who downloaded it.
2. AndroidManifest.xml (stored in a binary XML form) declares the package name, SDK levels (SDK: software development kit; here the Android API versions), permissions and every component other apps can reach. It is the attack surface map.
3. classes.dex holds the compiled code in DEX (Dalvik Executable) format. Unlike native machine code, it decompiles back to readable Java (lesson 3).
4. res/ and resources.arsc hold layouts, strings and configuration such as the network security config. Endpoints and keys often hide in strings.
5. Larger apps add lib/ with native code (.so files, compiled C or C++) for each processor type. These must be disassembled (for example with Ghidra, the NSA's open-source reverse engineering suite), which is slower work.
6. META-INF holds the signature. It proves which key signed the app, and that key's fingerprint is what verified links (lesson 8) are tied to.

**The signature.** Every Android app carries a signature from its developer. When Android installs an update, it compares the new version's certificate with the installed one. Android allows the update if the two certificates match. (Since Android 9, APK Signature Scheme v3 also allows a rotation to a new key. The new key carries proof that the old key trusts it.)

`keytool`, part of the JDK (Java Development Kit), prints the signing certificate directly from the package:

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
*Real output, trimmed (we wrapped the fingerprint onto two lines). Owner and Issuer are the same, so this certificate is self-signed. Android does not ask a CA to confirm it. What matters is that the key stays the same across updates.*

Read two things from that output. First, **identity**: on Android, the app's identity is the pair (package name, signing key). A repackaged copy needs a new signature with a different key, so its fingerprint changes. An example is a copy with an instrumentation library added (lesson 5). Second, **the SHA-256 fingerprint** is the value a website publishes to say "links to my domain may open this app" (lesson 8).

Someone who sideloads a repackaged app (installs it from outside the store) can still install it. For this reason, servers that care check the app's identity remotely (lesson 12). They do not trust the app to check itself.

**The iOS package.** An iOS app ships as an `.ipa` file, which is also a ZIP. When you unzip it, you find a `Payload` folder with the **application bundle** (`Name.app`). Per the MASTG, the bundle contains:

- `Info.plist`: configuration as key-value pairs. It holds the bundle ID, the version, custom URL schemes (`CFBundleURLTypes`), App Transport Security settings (`NSAppTransportSecurity`) and permission purpose strings (keys that end in `UsageDescription`).
- `_CodeSignature/`: a signature over every file in the bundle. The main binary's code signature embeds the app's entitlements (the special capabilities that the app may use).
- `Frameworks/`: the app's own dynamic libraries. `PlugIns/`: app extensions.
- The app binary itself, in Mach-O format (the executable format of Apple's operating systems).

Two differences from Android matter for testers. First, iOS binaries contain machine code, so they "can only be disassembled", not decompiled to source.

Second, Apple's DRM (digital rights management) **encrypts** App Store binaries. A copy of the binary from a device is not enough. Testers get a decrypted copy in one of two ways:

- They dump the binary from memory on a jailbroken test device.
- They test a build that the developer provides.

> **warn:** Legal note from the MASTG: in the US, the DMCA (Digital Millennium Copyright Act, 17 U.S.C. 1201) makes it illegal to circumvent some DRM. The law has exemptions for certain security research. On a client engagement, ask the developer for unencrypted builds. This route is faster and removes the legal question.

> **key:** Compiled code is not secret. DEX decompiles to near-source code. Native code disassembles. Resource files are plain. Design as if you published the package on the app's website, because in effect you do.

**Quiz:** A client ships an update, and its users report that the update will not install over the old version: 'App not installed'. The release engineer used a new signing key. Why does Android refuse?
A. The new key's certificate has expired
B. Android compares the update's certificate with the installed app's and allows the update only if they match (or the new key was rotated in with proof from the old one)
C. The new APK is missing classes.dex
D. Google Play must countersign every certificate

*Answer:* B. Android compares the update's certificate with the installed app's and allows the update only if they match (or the new key was rotated in with proof from the old one). The package name plus the signing key are the app's identity. So an unrelated new key looks like a different author. Android's docs say that a new certificate means a new package name and a separate app. The certificate in our output is self-signed and valid until 2043. So expiry and CA countersigning are not the issue.

**Quiz:** You copy an App Store app's main binary from a jailbroken iPhone. You open it in a disassembler, but the code section looks like random bytes. What is the most likely reason?
A. iOS binaries are compressed with ZIP
B. Swift code cannot be disassembled
C. The app is obfuscated by default by Xcode
D. App Store binaries are encrypted with Apple's DRM, so a decrypted copy must be dumped from memory while the app runs, or obtained from the developer

*Answer:* D. App Store binaries are encrypted with Apple's DRM, so a decrypted copy must be dumped from memory while the app runs, or obtained from the developer. The MASTG notes that, because of DRM, the binary on the device stays encrypted. A copy pulled from the bundle is not enough. The IPA is a ZIP, but the binary inside it is the encrypted part. Xcode does not obfuscate by default, and Swift binaries disassemble like any other binaries.

## Lesson 3: Static analysis: decompile, read the manifest, search the code

**Static analysis** means that you examine the app without running it: its manifest, code, resources and libraries. **Dynamic analysis** (lessons 4 and 5) means that you watch the app run. Static work is fast and repeatable, and it finds where to look. Dynamic work confirms what happens in practice.

Tiny example. A search of the decompiled UnCrackable app for a few patterns takes one command. Each hit is a question for later:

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
*Real output (jadx 1.5.6). There are no URLs, because this app has no backend. There is an AES cipher (where does its key come from?). There are also an environment lookup and a build-tag check, which later prove to be root detection (lesson 12).*

The tools, as the MASTG describes them:

- **jadx** decompiles DEX bytecode back to Java source. It also decodes the binary manifest and resources. Our run produced 6 Java files and a readable `AndroidManifest.xml`. Class names like `sg.vantagepoint.a.c` are short because the build renamed them (obfuscation, lesson 12). The logic is still readable.
- **apktool** decodes resources to near-original form and can rebuild a modified APK.
- **MobSF** (Mobile Security Framework) is an automated platform. It runs static and dynamic checks on Android and iOS apps and produces a report. Treat its output as leads to verify.
- **semgrep** is a pattern-based code scanner for Java, Kotlin (Android's main app language today) and Swift (Apple's main iOS language). Many MASTG tests ship semgrep rules, for example MASTG-DEMO-0090 for event-bound biometrics.

For iOS, the first steps are similar. Read `Info.plist` and the entitlements, list the linked frameworks, and disassemble the binary.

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
*The manifest as jadx decoded it (labels and icon attributes trimmed). It has one component, the launcher screen. minSdkVersion 19 means that the app installs on Android 4.4, far below current platform versions (MASVS-CODE-1).*

An Android review starts with the manifest, because the manifest lists every door. A reviewer asks:

- Is `android:debuggable="true"` set in a release build? (MASWE-0063, debug mechanisms not disabled.)
- What is the **minSdkVersion**, the oldest Android that the app accepts? Old platforms lack fixes and protections.
- Which components are **exported** (other apps can start them), and does a permission protect each one? (Lesson 6.)
- Which **deep links** (links that open a screen inside the app; here, intent filters with a `scheme`) does the app accept? Are its web links verified? (Lesson 8.)
- Does `allowBackup` let the app's data into backups? Does the manifest reference a network security config?

Checks like these are easy to automate. The script below reads a decoded manifest and prints leads. We ran it on UnCrackable and on a deliberately bad example manifest that we wrote for this lesson (`shop.xml`, a fictional shopping app).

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
*Real output. Every line is a lead, not a verdict. The UnCrackable [check] is its launcher, which must be reachable anyway. An app that targets Android 12 or later must set android:exported on every component that has an intent filter. Otherwise, the app will not install.*

**Animation: A static review: from package to a list of leads**
1. Start from the exact file users receive, not the source tree: build steps and SDKs change what ships.
2. Decompile and decode. The merged manifest in the final APK includes components that libraries added, which never appear in the developer's own manifest file.
3. Search code and resources for endpoints, keys and risky APIs: WebView bridges, intent forwarding, crypto calls, logging.
4. Every lead goes on a list with the MASTG test that would confirm it. Static analysis says 'this could happen'; dynamic analysis shows whether it does.

**Case: the Tea app, July 2025.** Tea Dating Advice is a US women-only dating safety app with 1.6 million users. It required new members to submit a selfie and, for a time, a photo of an ID to prove they were women.

In late July 2025, posts on 4chan (an anonymous message board) made a claim. They said that the app's verification images sat in a public **Firebase** storage bucket that needed no authentication. (Firebase is Google's mobile and web app development platform.) The news site Engadget reported that 404 Media, a tech news outlet, "verified that the exposed storage bucket URL matches one found in Tea's Android app".

Tea confirmed unauthorised access to "a legacy data storage system" with about 72,000 images. About 13,000 were selfies and photo IDs from account verification. The other 59,000 came from posts, comments and direct messages. The breach affected only users who signed up before February 2024.

Tea's privacy policy had said that verification images were "deleted immediately" ([BBC](https://www.bbc.com/news/articles/c7vl57n74pqo)). The images then circulated on forums, and people used some of them to map users' locations.

What the case teaches a mobile tester:

- **The bug was not in the app's code.** It was a backend storage configuration. But the package is a map of the backend. It names every bucket, API host and third-party service that the app talks to.
- **So static analysis includes the backend inventory.** List every host and storage URL in the release build. Then, within the agreed scope, check each one for anonymous access.
- **Legacy matters.** The data came from a system that the company had migrated from but not deleted.

**Defender view.**

- Prevent: require authentication and per-user access rules on every storage bucket. Delete data that you promised to delete. Keep an inventory of the endpoints that your shipped apps reference.
- Detect: watch storage access logs for anonymous listing or bulk reads. Run an external scan of your own app's referenced endpoints in CI (continuous integration, the automated build and test pipeline).
- Respond: close access, determine what the attacker read, and notify affected users.

> **warn:** Misconception: "the URL is in the app, so it's fine to leave the bucket open: only our app knows it." Anything in the package is public (lesson 2). A storage URL, an API key or a hidden endpoint in an app is a published address.

**Quiz:** The triage script flags `[review] provider .OrdersProvider: exported, no permission` in shop.xml. What is the right next step?
A. Confirm on a test device whether another app can query it and what data comes back, then map it to the MASTG content provider tests
B. Report it immediately as a critical data leak
C. Ignore it: content providers are protected by the app sandbox
D. Delete the provider from the manifest yourself and rebuild the app

*Answer:* A. Confirm on a test device whether another app can query it and what data comes back, then map it to the MASTG content provider tests. Static analysis produces leads. An exported provider without a permission may be fine, because it might serve public data. Or it may be a serious leak. Only a query from another app (dynamic analysis) tells you which. The sandbox protects files, not components that the app chose to export. Testers report; they do not patch the client's app.

**Quiz:** Which part of the Tea incident could a static review of the Android app have surfaced before attackers did?
A. The 4chan posts
B. The number of affected users
C. The legacy storage bucket's address, which was written in the app, giving a reviewer an endpoint to test for anonymous access
D. That the app blocks screenshots

*Answer:* C. The legacy storage bucket's address, which was written in the app, giving a reviewer an endpoint to test for anonymous access. 404 Media matched the exposed bucket's URL to one found in Tea's Android app. A tester lists every endpoint that a release build references and tests each one for unauthenticated access. This static-plus-backend step is exactly the step that finds this class of exposure.

## Lesson 4: Dynamic analysis: a test device, a proxy and the app's own files

Static analysis said what *could* happen. Dynamic analysis runs the app and watches what *does* happen: the requests it sends, the files it writes, the messages it logs.

Tiny example. You log in to an app on a test phone, then list its private data directory. Before login there were 3 files. After login there are 5. One of the new files is a crash-reporting log, and it contains the password that you typed at login. No amount of code reading would tell you that a third-party logging library recorded form fields.

**The lab.** You need a device where you can see inside an app's sandbox:

- An **emulator** (for Android, an Android Virtual Device from Android Studio) or a physical **test device that you own**, rooted (Android) or jailbroken (iOS). Root lets you read any app's private directory, which a normal phone forbids.
- **adb** (Android Debug Bridge), Android's command-line tool that communicates with a device. It can open a shell, install apps, copy files and read the system log (`adb logcat`).
- An **intercepting proxy** such as Burp Suite (PortSwigger's testing proxy) or ZAP (Zed Attack Proxy). The MASTG calls this setup Machine-in-the-Middle (MITM). The tester's machine sits between the app and the server, and it can review and modify every request and response.

Never use a phone with your real accounts on it. Rooting removes protections (the prerequisite course's Android lesson), and test tools see everything.

**How to get HTTPS traffic into the proxy.** The prerequisite course explained a default. Apps that target Android 7.0 (API level 24) or later trust only the *system* CA store. So a proxy CA certificate in the *user* store does nothing for these apps. Testers use one of three routes, all on their own lab device:

1. Test a **debug build** whose network security config trusts user CAs only under `debug-overrides`. The developer can provide one.
2. On a rooted test device, add the proxy CA to the **system** store, as the MASTG describes.
3. If the app pins its server key, a pinned connection to the proxy fails by design. Testers then use a build without pinning, or instrumentation (lesson 5) on their own build.

What defenders see: traffic from a test device looks like normal traffic from an unusual client. On the server side, nothing separates a proxy user from an app user. This fact is the point of lesson 11.

**Animation: An HTTPS request through an intercepting proxy on a lab device**
1. The lab phone's Wi-Fi proxy points at the tester's laptop. The app opens TLS to api.example.com, but the connection lands at the proxy.
2. The proxy answers with a certificate it generated for api.example.com, signed by its own CA, and opens a separate TLS connection to the real server.
3. Release build, proxy CA only in the user store: the app does not trust it. Handshake fails, nothing is sent. This is the protection working.
4. Debug build that trusts user CAs (or a system-store CA on a rooted lab phone): the handshake succeeds and the proxy can read the request.
5. The proxy forwards (or edits) it, the server answers, and the tester sees both sides: every endpoint, header, token and field the app uses.

**How to watch files and logs.** Most MASTG tests for local data leaks are dynamic. Use every feature, then look at what the app left behind.

- On Android, an app's private directory is under `/data/data/<package>/` (shared_prefs, databases, files, cache).
- On iOS, the app's container has `Documents`, `Library/Preferences` and `Library/Caches`.

Read the system log during the session too. MASTG-TEST-0203 (Android) and MASTG-TEST-0296 (iOS) check logs for sensitive data. MASWE names this weakness *Insertion of Sensitive Data into Logs* (MASWE-0005).

A short script makes the search repeatable. Below, we built a small fake app container on a laptop and scanned it.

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
*scan_container.py with its real output on a three-file test container that we made. The container holds a preferences plist, a notes file, and a crash log with a failed login. Patterns find only what you think to look for, so also read new files by eye.*

**Case: Starbucks for iOS, 2014 (CVE-2014-0647).** Daniel Wood, a security researcher, published an advisory on 13 January 2014 for version 2.6.1 of the Starbucks iOS app. Wood had reported the issue in December 2013 and got "no direct response".

The app's username, email address and password were "stored in clear-text in the session.clslog crashlytics log file", at `/Library/Caches/com.crashlytics.data/com.starbucks.mystarbucks/session.clslog`. Crashlytics is a crash-reporting framework that many apps embed. The same log also held the account's OAuth token and signature.

[iMore](https://www.imore.com/starbucks-mobile-app-has-sensitive-user-information-exposed), an Apple news site, tested the app and narrowed the claim. The app stored its token in the Keychain, as recommended. A successful login did not appear to log the password, but failed login attempts and new sign-ups did. The iMore conclusion: "a single bug or oversight can undermine an otherwise sound implementation." Starbucks said it had added safeguards.

The lessons:

- **Logging is storage.** Data in a log or crash report is data at rest, and the app may also upload it to a third party. Wood's fix was to sanitise output so that credentials never reach the log.
- **SDKs act with your app's permissions.** The developer did not write the log file. The crash reporter wrote it, from what the app gave it.
- **Only dynamic testing shows this kind of leak.** The leak depended on which screen and which outcome (failed login) occurred.

**Defender view.**

- Prevent: never pass credentials, tokens or form contents to logging or crash APIs. Strip debug logging from release builds. Review what each SDK collects.
- Detect: run the scan above (or MASTG tests 0203 and 0296) in CI against a test build after an automated login.
- Respond: ship a build that deletes the old log files. Treat any credential that reached a third party's servers as exposed.

> **tip:** Take a snapshot of the app's directory before and after each feature (login, payment, logout), and diff the two. Look first at new files and changed files. Logout is a good test: MASWE-0024 is *Sensitive Data Accessible After Session Termination*.

**Quiz:** You install Burp's CA certificate in the user store of a lab phone and set the Wi-Fi proxy. A browser's traffic appears in Burp. But the shopping app (release build, targets API 34, no network security config) shows only failed handshakes. What does this tell you?
A. The app is pinning certificates, which is a vulnerability
B. Burp is misconfigured, because the browser would fail too
C. The app is using the platform default for apps targeting Android 7.0 and later: it trusts only system CAs, which is correct behaviour
D. The app does not use HTTPS

*Answer:* C. The app is using the platform default for apps targeting Android 7.0 and later: it trusts only system CAs, which is correct behaviour. Since API level 24, apps trust only the system store unless their network security config says otherwise. With no config, the app uses that safe default. The browser trusts user CAs, so the browser works. The failed handshakes show that the app uses TLS and validates the certificate. Use a debug build or a system-store CA on a rooted lab device.

**Quiz:** In the Starbucks case, the app kept its OAuth token in the Keychain, yet the password still leaked. Which MASVS control did the app fail?
A. MASVS-STORAGE-2: the app prevents leakage of sensitive data, here through a log file
B. MASVS-NETWORK-1, because the password was sent in cleartext
C. MASVS-RESILIENCE-1, because the phone could be jailbroken
D. MASVS-CRYPTO-1, because the Keychain is weak

*Answer:* A. MASVS-STORAGE-2: the app prevents leakage of sensitive data, here through a log file. Secure storage of the token satisfies part of STORAGE-1. But the password reached a log through the crash reporter. That path is a leak, which falls under STORAGE-2. The advisory reported no network flaw. Resilience controls would not stop an app from writing its own log.

## Lesson 5: Dynamic instrumentation with Frida: watch and change a running app

A proxy shows what leaves the phone. Some questions need a view *inside* the process. Which URL did the app build a moment ago? What key went into that cipher? What did the biometric callback return? **Dynamic instrumentation** answers these questions: you insert your own code into the running app.

Tiny example. An app sends an encrypted blob to its server, so the proxy shows only ciphertext. The tester instruments the app's call to its encryption function. The hook prints the plaintext *before* encryption. Now the tester sees the real request, on their own lab device and their own build.

**Frida** is "a free and open source dynamic code instrumentation toolkit written by Ole André Vadla Ravnås" (MASTG-TOOL-0031). It injects a JavaScript engine (QuickJS in current versions) into the target process. You write small JavaScript snippets that run inside that engine. Frida works on Android, iOS and desktop platforms.

Per the MASTG, these steps happen when Frida attaches to a running app on a rooted device:

1. Frida uses `ptrace` (the operating system's debugging interface) to take control of a thread of the process. It writes a small bootstrapper (a tiny loader) into the process memory.
2. The bootstrapper starts a new thread, connects to the Frida server on the device, and loads the Frida agent library.
3. The agent opens a two-way channel back to the tool on the tester's computer.
4. Frida restores the hijacked thread. The app continues, now with the agent inside.

**Animation: How Frida attaches to an app on a rooted lab device (injected mode)**
1. frida-server runs as root on the lab device and listens on localhost port 27042 by default. The tester's CLI connects to it over USB.
2. The server uses ptrace to borrow one thread of the app and writes a bootstrapper into its memory.
3. The bootstrapper loads the Frida agent library, with its JavaScript engine, inside the app's own process.
4. The agent connects back; the borrowed thread is restored and the app keeps running. The tester's script now runs with the app's privileges and sees its memory.
5. Each time the app calls the hooked function, the script's code runs first and can log, or change, arguments and return values.

**Three ways in.** The MASTG lists three modes:

- **Injected**: the common case above, with `frida-server` running as a daemon (a background service). This mode needs a rooted or jailbroken device.
- **Embedded**: on a device that is not rooted, you cannot `ptrace` another app. So you package the **Frida Gadget** library into the app itself. You can do this by hand or with tools such as objection (a Frida-based testing toolkit, described below). You must then re-sign the app, which changes its signing fingerprint (lesson 2).
- **Preloaded**: the gadget loads automatically and runs a script from the file system. This mode is similar to `LD_PRELOAD` on Linux (an environment variable that makes the loader load a given library first).

**The main APIs.** `Interceptor` hooks a function. It overwrites the function's first instructions with a jump to your code (a *trampoline*). The MASTG notes that this hook "cannot be considered transparent". Apps can detect it, for example when an app checksums its own code.

`Stalker` traces execution. It recompiles code while the app runs and leaves the original untouched.

The `Java` and `ObjC` bridges let scripts find and call Android Java classes and iOS Objective-C classes. Since Frida 17, the core runtime no longer bundles those bridges. But the command-line tools (`frida`, `frida-trace`) still ship with them.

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
*An observation-only hook: it records arguments and changes nothing. We did not run it here, because it needs an Android device with frida-server. Use it only on apps that you own or are authorised to test.*

**What testers use Frida for.** Many MASTG techniques depend on Frida. It helps testers:

- monitor deep link handlers at runtime (MASTG-TECH-0173);
- confirm at runtime that a biometric prompt is only a boolean gate (the weakness MASWE-0020, Local Authentication Can Be Bypassed; lesson 10);
- inspect what goes into crypto calls;
- confirm that a tester can disable client-side checks (lesson 12).

Tools built on Frida include **frida-trace** (trace calls without writing a script) and **objection**. The objection GitHub page calls it "a runtime mobile exploration toolkit, powered by Frida". Testers use objection to explore an app's files, memory and classes.

**Defender view.** Instrumentation leaves signs that the app can see:

- a `frida-server` process and a listener on port 27042 on a rooted device;
- an extra native library and a changed signing certificate in a repackaged app;
- modified function prologues (the first instructions of a function) that integrity checks can spot.

Apps can look for these signs (MASVS-RESILIENCE-4, anti-dynamic analysis). But on a device that the attacker controls, the attacker can hook every check too. The durable response is to stop trusting the client's answers at all: lessons 10 to 12.

> **key:** On a device that its user controls, the user can read and change any value in the app's memory. The user can also read and change any boolean that the app computes. Design so that a change to them gains nothing: keep keys in secure hardware and decisions on the server.

**Quiz:** A tester has a stock, non-rooted Android phone and wants to use Frida on a client's app. Which statement is right?
A. Injected mode works the same; frida-server needs no special rights
B. It is impossible; Frida needs root in every mode
C. Frida can only instrument iOS apps without root
D. They can use embedded mode: package Frida Gadget into the app and re-sign it, which changes the app's signing identity

*Answer:* D. They can use embedded mode: package Frida Gadget into the app and re-sign it, which changes the app's signing identity. Without root, the system does not allow ptrace into another app's process, so injected mode fails. Embedded mode puts the gadget inside the app. The repackaged app needs a new signature with a different key. Servers and integrity checks can also notice that change (lessons 2 and 12).

**Quiz:** Why does the MASTG say Interceptor hooks are not transparent?
A. Interceptor overwrites the start of the hooked function with a trampoline, so the app's code in memory changes and can be detected, for example by checksumming it
B. Interceptor sends every hooked call over the network
C. Interceptor only works on Java code
D. Interceptor requires restarting the app for each hook

*Answer:* A. Interceptor overwrites the start of the hooked function with a trampoline, so the app's code in memory changes and can be detected, for example by checksumming it. Inline hooking changes the function's first instructions so that they jump to the agent's code. Code-integrity checks can see that change. Stalker avoids the change: it runs recompiled copies and leaves the original code untouched.

## Lesson 6: Android IPC: exported components, intent redirection, PendingIntents

The sandbox keeps other apps out of an app's *files*. It does not keep other apps away from the app's *front doors*: the components that the app lets other apps start. MASVS-PLATFORM-1, "The app uses IPC mechanisms securely", covers these doors (IPC: inter-process communication).

Tiny example. A shopping app has a screen, `OrderDetailsActivity`, that shows the order whose id it receives. Suppose other apps can reach the screen, and the screen trusts whatever id arrives. Then any app on the phone can open your orders. If the server does not check, it can open someone else's orders too (lesson 11).

**The pieces.** Developers build an Android app from four kinds of **components**:

- *activities* (screens)
- *services* (background work)
- *broadcast receivers* (listeners for system or app events)
- *content providers* (data served to others, lesson 7)

An **intent** starts a component. An intent is a message object that names an action. It carries data and *extras* (key-value pairs).

- An **explicit intent** names the exact target component.
- An **implicit intent** names only an action (such as "view this link"). The system then picks a component that declared a matching **intent filter**.

The attribute `android:exported` decides whether other apps can start a component. Android's guidance has two cases:

- If `true`, "any app can access the activity and launch it by its exact class name".
- If `false`, only the same app, apps with the same user ID, or privileged system components can.

The default has changed across versions and component types. So the advice is: **always set it explicitly**. Since Android 12, the system refuses to even install some apps. This applies to an app that targets Android 12 and has a component with an intent filter but no explicit `android:exported`.

**Intent redirection.** Here is Android's own definition. It "occurs when an attacker can partly or fully control the contents of an intent used to launch a new component in the context of a vulnerable app".

The usual pattern is an exported component that receives an intent inside an intent, often as an extra. The component then starts the inner intent. The inner intent runs with the *vulnerable* app's identity. So the inner intent can reach that app's non-exported components. With URI permission flags, it can also reach the app's private content providers.

Android lists these mitigations:

- Avoid forwarding nested intents.
- If you must forward one, check where the intent is going. Strip the permission-granting flags (`FLAG_GRANT_READ_URI_PERMISSION` and its siblings), for example with `IntentSanitizer`.
- Prefer `PendingIntent` (below).

Android 16 adds a default hardening against intent redirection, with an opt-out API. Apps that target Android 12 or later can also turn on a StrictMode check. The check flags "unsafe intent launch".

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
*Kotlin. Any app can supply 'next'. It can aim 'next' at this app's non-exported screens, or add URI-grant flags for its private providers. getParcelableExtra with a class argument needs API 33; IntentCompat.getParcelableExtra covers older versions.*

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
*IntentSanitizer (AndroidX core) copies only what the allowlist names: one target component and one string extra. It refuses grant flags and other targets, so the forwarded intent can no longer reach anything else. Not compiled here.*

**Animation: Intent redirection: borrowing another app's identity**
1. A malicious app cannot open the victim app's private provider directly: it is not exported. Android refuses.
2. But the victim app has an exported activity that forwards an intent found in its extras. The malicious app wraps its request inside.
3. The forwarding activity starts 'inner' as itself. To Android, the request now comes from the victim app, which may reach its own private components and grant URI permissions.
4. With read or write grant flags plus the persistable flag (as in the EngageSDK case below), the malicious app gains access to the private provider and keeps it until the victim app revokes it.
5. Fixed: the activity is not exported, or it sanitises the inner intent against an allowlist. The inner request is rejected and nothing is granted.

**Case: EngageSDK, 2025 to 2026.** Microsoft researchers found an intent redirection flaw in **EngageSDK**. EngageSDK is a third-party Android SDK from EngageLab for push notifications and messaging.

The library added an exported activity, `MTCommonActivity`, to each app's **merged manifest**. The merged manifest is the final manifest that the build produces after it combines the app's own manifest with every library's. So developers "sometimes missed" the activity.

The activity worked in these steps:

1. It read a URI from the incoming intent.
2. It parsed a JSON field from the URI.
3. It built an intent from a nested string with a parsing flag (`URI_ALLOW_UNSAFE`) that permits URI-permission grants.
4. It started that intent with the app's identity.

As a result, another app on the device could gain persistent read and write access to the vulnerable app's content providers. This included non-exported providers, and so the app's private data.

Many affected apps were crypto wallets. Wallets alone had over 30 million installations, and all affected apps had over 50 million in total. Microsoft reported the flaw to EngageLab in April 2025 and to the Android Security Team in May 2025. Version 5.2.1, released 3 November 2025, made the activity non-exported.

Detected vulnerable apps were removed from Google Play. Android added protections for apps that were already installed. Microsoft said it had seen no exploitation in the wild.

**PendingIntent.** A `PendingIntent` is a token. It lets app A give app B the right to perform a predefined action *as app A*. For example, the system uses one when the user taps a notification.

If the token is **mutable**, app B can fill in fields that app A left empty, including the target. Then app B can reach app A's non-exported components. Android's guidance: set the action, component and package explicitly, and use `FLAG_IMMUTABLE`. You can also add `FLAG_ONE_SHOT`, which makes the token usable only once. Use it for actions that nobody must replay.

```
PendingIntent.getActivity(context, 0,
    Intent(context, OrderDetailsActivity::class.java),
    PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_ONE_SHOT)
```

**Defender view.**

- **Prevent:** set `android:exported` explicitly on every component. Protect components that must be public with permissions (signature level for partner apps). Do not forward nested intents. Use immutable PendingIntents.
- **Detect:** review the *merged* manifest of every release in CI. Android Lint, the static checker in Android's build tools, can flag several of these problems. Run MASTG-TEST-0364 to 0366 for exported activities, services and receivers. **drozer**, an Android testing framework, plays the role of another app interacting with "other apps' IPC endpoints". That is exactly this test.
- **Respond:** ship an update that unexports the component. For SDK bugs, upgrade the SDK and check every app that embeds it.

> **warn:** Misconception: "we never exported that activity, so it is not exported." Libraries add components to the merged manifest at build time. Review the manifest of the APK you ship (lesson 3), not the manifest in your repository.

**Quiz:** Your app forwards an intent from an extra, but only after checking `next.component?.packageName == packageName`. Is that enough?
A. Yes: if the target is inside our own app, nothing can go wrong
B. No: forwarding to the app's own non-exported components is exactly the danger, and the attacker can still choose grant flags or extras; allowlist the specific component and extras; strip grant flags
C. Yes, as long as the activity is exported
D. No, because the sender can spoof package names

*Answer:* B. No: forwarding to the app's own non-exported components is exactly the danger, and the attacker can still choose grant flags or extras; allowlist the specific component and extras; strip grant flags. Intent redirection is dangerous exactly because the target is inside your app. The attacker borrows your identity to reach your private components and providers. A check that says "it is our package" lets all of that through. Android's guidance is to check the exact destination and clear the URI-grant flags, as IntentSanitizer does.

**Quiz:** Why did the EngageSDK flaw affect apps whose developers never wrote an exported activity?
A. Because Android exports every activity by default since Android 12
B. Because the SDK modified the app's code at runtime
C. Because the library's own manifest added an exported activity to each app's merged manifest during the build
D. Because Google Play exports components after upload

*Answer:* C. Because the library's own manifest added an exported activity to each app's merged manifest during the build. Microsoft explains that the merged manifest got MTCommonActivity when developers imported the library. The activity appeared only after the build, so developers missed it. Android 12 made the exported attribute mandatory for components with intent filters. It did not export everything.

## Lesson 7: Content providers and shared files: from URI grants to Dirty Stream

Apps share data through **content providers**, the fourth component type. A provider answers requests for `content://` URIs, much as a web server answers `https://` URLs. Here is Microsoft's example. An app `com.example.server` shares files from its `files/images` directory under the name `shared_images`. It serves them at

`content://[authority]/shared_images/[sub-path]/[filename]`

where the **authority** is the provider's system-wide name. Android ships a ready-made provider for files, **FileProvider**.

The usual way to share is a **URI grant**. The sharing app sends an intent that carries a content URI plus `FLAG_GRANT_READ_URI_PERMISSION` (or write). The flag gives the receiver temporary access to that one item. The app does not need to export the provider.

Providers fail in three common ways, each with MASTG tests:

- **Exported with no permission**, so any app can query everything (MASTG-TEST-0355 and 0356, unauthorised database access through providers).
- **SQL injection** (MASTG-TEST-0339). This affects providers backed by SQLite that build queries from the caller's selection or path. SQLite is a small database library that keeps its tables in a file inside the app. In SQL injection, the app pastes the caller's text into a database query, and the text changes what the query does. The fix is to pass the caller's values as parameters (selection arguments with `?` placeholders), never by string concatenation.
- **Oversharing**: a FileProvider whose path configuration exposes the whole data directory instead of one folder (MASTG-TEST-0357).

The fourth failure is on the *receiving* side. It is the one that hit apps with billions of installs.

**Trusting the sender's file name.** An app that receives a shared file usually asks the sending provider for the file's metadata, including `_display_name`. Then it copies the stream into its own storage. Suppose the app uses that name as the destination path. Then the *sender* chooses where the file lands.

A name such as `../../shared_prefs/settings.xml` walks out of the inbox folder into the receiving app's settings (`..` means "parent directory"). Microsoft named this pattern **Dirty Stream**. A malicious app does not need the user's help. It can send an explicit intent with its own provider's URI straight to a share target.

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
*Java (what Android apps compile from, alongside Kotlin). We left out the main method that prints the output below, to fit. The code only computes paths; it writes nothing.*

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
*Real output (JDK 25 on a laptop; the paths follow Android's layout, but the code only computes them). The weak version resolves to the app's own shared_prefs; the checked version refuses. Appending the separator to the prefix stops 'inbox-evil/' from passing as 'inbox'.*

**Case: Dirty Stream, 2024.** Microsoft published the pattern in a blog post on 1 May 2024. Its references cite an earlier Black Hat Asia 2023 talk on the pattern. Microsoft had found the pattern in several Google Play apps "that represented over four billion installations". These included Xiaomi's File Manager (over 1 billion installs) and WPS Office (over 500 million).

In Xiaomi File Manager, an exported copy activity accepted a content URI. Its validity check was written for file paths, and it always passed for content URIs. Names from the sender's provider then placed files inside the app's private directory.

Microsoft chained that flaw with two behaviours:

- How the app loaded a native library. It would load a copy from its writable data directory if a hash stored in its preferences matched.
- How Android's `SharedPreferences` restores a `.bak` file.

The result was **code execution as the file manager**. The app also stored its users' SMB and FTP file-share credentials in cleartext. SMB and FTP (Server Message Block and File Transfer Protocol) are protocols for network file shares. So the impact reached the user's local network.

Xiaomi fixed the flaw in version V1-210593, and WPS fixed it in 17.0.0. Microsoft says the vendors had deployed fixes as of February 2024. Google published developer guidance on untrustworthy provider file names.

Microsoft's fixes for share targets:

- "Completely ignore the name returned by the remote file provider when caching the received content". Random names are the most robust approach.
- If you need a name, sanitise it. Then check with `File.getCanonicalPath` that the result is inside the dedicated directory.
- Do not extract names with `Uri.getLastPathSegment()`. That method URL-decodes, so `%2F` becomes `/`.
- Keep native libraries only in the app's protected library directory, never in writable storage. The case shows why. Microsoft points to Android Lint's check for unsafe dynamically loaded code.

**Defender view.**

- **Detect:** run Android Lint and CodeQL (GitHub's code query engine) checks in CI. Add a test that shares a file with a `../` display name to your app and checks where the file lands.
- **Respond:** users of an app with this flaw should update. Microsoft also advised users to reset credentials that the vulnerable file manager stored.

> **key:** A shared file arrives with two things that the attacker controls: its content and its name. Treat both as untrusted input. Choose your own name, and parse the content as hostile.

**Quiz:** A share target checks the raw URI string for `../` and, finding none, saves the file under `uri.lastPathSegment`. A tester sends `content://evil/..%2F..%2Fshared_prefs%2Fx.xml`. What happens?
A. The check blocks it, because the URI contains '..'
B. The app saves the file under the literal encoded name '..%2F..%2Fshared_prefs%2Fx.xml' inside the inbox
C. Android rejects content URIs that contain percent signs
D. The raw string has no '../', so the check passes; getLastPathSegment then decodes %2F to '/', and the name walks out of the inbox

*Answer:* D. The raw string has no '../', so the check passes; getLastPathSegment then decodes %2F to '/', and the name walks out of the inbox. Microsoft warns that getLastPathSegment returns the URL-decoded last segment. The check looks at the encoded form, but the app uses the decoded form. That is a classic mismatch. The robust fixes do not depend on spotting bad characters. Use a random name, or a canonical-path check that the result lies inside the inbox.

**Quiz:** Why does SafeCache compare against `INBOX.getCanonicalPath() + File.separator` and not only the inbox path?
A. Without the trailing separator, a sibling directory such as 'inbox-evil' would also start with the inbox path and pass the check
B. Because getCanonicalPath removes the last character
C. Because Android paths use backslashes
D. It makes no difference; it is style

*Answer:* A. Without the trailing separator, a sibling directory such as 'inbox-evil' would also start with the inbox path and pass the check. A string prefix check on paths must end at a directory boundary. '/files/inbox-evil/x' starts with '/files/inbox' but not with '/files/inbox/'. Android uses forward slashes; File.separator is '/' there.

## Lesson 8: Deep links: custom schemes, App Links and Universal Links

A **deep link** is a URI that opens a specific place inside an app instead of its home screen. Here are two examples:

- Tapping `shopapp://promo?code=SPRING` in a message could open the shop's promotion screen with the code filled in.
- Tapping `https://shop.example.com/orders/1142` could open order 1142 in the app rather than the website.

Deep links are input from outside. Anyone can write a link and put it in a web page, an email or a QR code. Then another person's phone delivers the link to your app. Two questions follow: *which app receives the link?* and *what does the app do with what's inside it?* MASWE calls failures here *Insecure Deep Links* (MASWE-0029).

**Custom URL schemes** (`shopapp://`) are the oldest kind. An app declares the scheme, and the system routes matching links to the app. On Android the app declares it in an intent filter. On iOS it declares it under `CFBundleURLTypes` in Info.plist. Nothing checks who owns a scheme:

- On Android, two apps can claim the same link. The system then shows a **disambiguation dialog**, and the user may pick the wrong app. The MASTG calls this *deep link collision*.
- On iOS, the MASTG notes that "an app installed after the original app may declare the same scheme and the system might target all new requests to the last installed app".

So a custom scheme is fine for opening a screen. Never use one to deliver something secret, such as an OAuth authorization code. The prerequisite API course showed that interception attack and PKCE, its fix.

**Verified links** answer the *which app* question. They tie an `https` link to a domain that the developer controls.

- **Android App Links** (Android 6.0 and later): the app adds `android:autoVerify="true"` to an intent filter for `https://shop.example.com`. At install, Android fetches `https://shop.example.com/.well-known/assetlinks.json`. It checks that the file names the app's package and its signing certificate's **SHA-256 fingerprint** (the value `keytool` printed in lesson 2). Since Android 12, a web link opens in the user's default browser unless the app has approval for that specific domain.
- **iOS Universal Links**: the app's `com.apple.developer.associated-domains` entitlement lists `applinks:shop.example.com`. iOS downloads `https://shop.example.com/.well-known/apple-app-site-association` (the AASA file). It checks that the file's `appIDs` include the app's Team ID plus bundle ID. The site "must" serve the file over HTTPS "with no redirects".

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

**What the app does with the link.** Verified or not, the attacker controls every parameter. The MASTG has tests for exactly this. *Missing Input Validation in Custom URL Scheme Handlers* is MASTG-TEST-0394 on Android and 0370 on iOS. The test for Universal Link handlers is 0395.

On Android, the MASTG adds that a deep link handler has "no built-in mechanism" to know which app sent the intent. On iOS, Universal Links carry no `sourceApplication`, because they come from a web context.

The most dangerous parameter is a URL that the app will load or follow, such as `?url=` or `?next=`. A classic mistake is to check that URL with a partial string comparison. After the TikTok case (lesson 9), Microsoft advised developers to "avoid using partial string comparison methods". Compare the two checks below on five inputs.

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
*Java. Android code usually parses with android.net.Uri. The rule is the same: parse first, then compare whole components.*

```
$ java LinkCheck
https://shop.example.com/sale              weak=true  fixed=true
https://shop.example.com.evil.test/sale    weak=true  fixed=false
https://evil.test/?next=shop.example.com   weak=true  fixed=false
https://shop.example.com@evil.test/        weak=true  fixed=false
http://shop.example.com/sale               weak=true  fixed=false
```
*Real output (JDK 25). The weak check passes all five. These include a look-alike domain, a query string, a user-info trick (the host is evil.test) and plain HTTP.*

**Deep links and login.** Native apps often receive the OAuth redirect as a deep link. RFC 8252, *OAuth 2.0 for Native Apps*, sets the rules. It is a Best Current Practice from October 2017.

- Native apps "MUST NOT use embedded user-agents" (a WebView inside the app) for authorization requests. The reason: the host app can read the credentials and cookies that the user types there.
- Use the system browser or an in-app browser tab instead. On Android that is **Custom Tabs**. On iOS it is `ASWebAuthenticationSession`, which Apple says "ensures that only the calling app's session receives the authentication callback, even when more than one app registers the same callback URL scheme".
- Prefer a claimed `https` redirect (App Link or Universal Link). The OS guarantees which app receives it. A private-use scheme must be a reversed domain that the developer controls, such as `com.example.shop:/oauth2redirect`. PKCE is still required.

**Defender view.**

- **Prevent:** use verified links for anything sensitive. Validate every parameter against an allowlist. Never forward a link's URL into a WebView or an intent.
- **Detect:** run `adb shell pm get-app-links <package>` on a test device. It shows each domain's verification state (`verified`, or a failure such as `legacy_failure`). MASTG-TECH-0173 monitors handlers at runtime.
- **Respond:** fix the handler server-side where possible, for example by refusing redirects to unknown hosts. Then the fix does not wait for every user to update.

**Quiz:** An app uses a verified App Link, `https://shop.example.com/open?next=...`, and loads `next` in its WebView after checking `next.startsWith('https://shop.example.com')`. Is it safe?
A. Yes: App Link verification means only trusted links reach the app
B. No: verification only decides which app receives the link; `https://shop.example.com.evil.test/` and `https://shop.example.com@evil.test/` both pass a prefix check
C. Yes, because startsWith is stricter than contains
D. No, because App Links cannot carry query parameters

*Answer:* B. No: verification only decides which app receives the link; `https://shop.example.com.evil.test/` and `https://shop.example.com@evil.test/` both pass a prefix check. Anyone can craft a link to your verified domain with any parameters. Verification protects the routing, not the contents. A prefix check fails in the same way as the contains check above. Parse the URL and compare the scheme and the exact host.

**Quiz:** Why does RFC 8252 forbid using an in-app WebView for the OAuth login page?
A. WebViews cannot display HTTPS pages
B. WebViews do not support JavaScript
C. The app hosting the WebView can read what the user types and the cookies, so a malicious or compromised app could capture the user's credentials for the identity provider
D. Identity providers block WebView user agents by law

*Answer:* C. The app hosting the WebView can read what the user types and the cookies, so a malicious or compromised app could capture the user's credentials for the identity provider. In an embedded user-agent, the host app controls the page and can inspect it. That defeats the point of OAuth: the app should never see the password. The system browser or an in-app browser tab keeps the identity provider's page out of the app's reach.

## Lesson 9: WebViews: a browser inside the app, with a bridge to native code

A **WebView** is a browser engine embedded in an app's own screen. Android has `WebView`, and iOS has `WKWebView` (from WebKit, the engine behind Safari). Apps use WebViews to show help pages, checkout flows or whole features written as web pages. The appeal is one web codebase for both platforms. The risk is that a web page now runs *inside the app*, and many apps give the page a way to call native code.

Tiny example: a shop app shows promotions in a WebView. It exposes a bridge object, `account`, so the page can call `account.getToken()` to make logged-in requests. Suppose the WebView only ever loads `https://shop.example.com`. Then the caller is the app's own code. Now suppose an attacker can make the WebView load *any* page. Then every page on the internet can call `getToken()`.

**JavaScript bridges.** On Android, `addJavascriptInterface(obj, "name")` makes a Java object callable from JavaScript as `window.name`. Android's security guidance is blunt about the risks:

- Android injects the object "into every frame of the WebView, including iframes".
- The guidance adds that "there is no mechanism for the application to verify the origin of the calling frame".
- Apps that target API level 16 or earlier are "particularly at risk", because the page can use the object to control the host app.
- Before API 21, JavaScript could use reflection on the injected object.

Today the bridge exposes only methods annotated `@JavascriptInterface`. But *any* loaded page can call those methods.

On iOS, a page calls `window.webkit.messageHandlers.<name>.postMessage(...)`. The app's `WKScriptMessageHandler` receives the message. The message has a `frameInfo` field that tells the app which frame sent it. `frameInfo` includes that frame's `securityOrigin` (protocol, host and port). The app can check the origin, and it must.

MASWE names the two failures: *Sensitive Native Functionality Exposed in WebViews* (MASWE-0033) and *WebViews Loading Untrusted Content* (MASWE-0035).

**Local files.** A WebView that can read `file://` URLs may let a page read the app's own private files. Android has three settings for this:

- `setAllowFileAccess()` defaults to **true** for apps that target API level 29 and lower. It defaults to **false** from API level 30.
- The two "from file URLs" settings default to false since API level 16. Android deprecated them in API 30.

For all three, Android recommends `WebViewAssetLoader`. It serves bundled files under `https://appassets.androidplatform.net/` like a normal site.

JavaScript itself is off by default in an Android WebView. Turn it on only where needed. MASWE-0034 covers access to local resources.

**Case: TikTok for Android, 2022 (CVE-2022-28799).** Dimitrios Valsamaras of Microsoft's research team found a chain in TikTok's Android app. The app had two flavours, with over 1.5 billion combined installations from Google Play. Valsamaras reported the chain to TikTok in February 2022. With one tap on a crafted link, a user could have their account hijacked:

1. TikTok exported an https deep link, `https://m.tiktok.com/redirect`. It forwarded a query parameter to other deep links, including internal, non-exported ones.
2. One internal scheme, `<internal>://webview?url=<website>`, loaded a URL into a WebView. A filter asked a server to reject untrusted hosts. Two extra parameters in the link bypassed the filter.
3. That WebView attached a JavaScript bridge that exposed "more than 70" methods. Some methods read or changed private profile data. Others made **authenticated HTTP requests** to any URL and returned the reply, headers included.

Microsoft's proof of concept sent the user's video-upload authentication tokens to an attacker's server. It also changed the user's profile biography to "!! SECURITY BREACH !!".

TikTok shipped a fix less than a month after disclosure. The US National Vulnerability Database (NVD) lists versions before 23.7.3 as affected. Microsoft found no exploitation in the wild.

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
*Kotlin. The code has two independent mistakes: untrusted content in the WebView, and a privileged bridge that cannot tell who is calling.*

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
*Kotlin with AndroidX WebKit. addWebMessageListener injects the object only into frames whose origin matches the rules. It also tells the app the sender's origin, which addJavascriptInterface cannot do. Not compiled here.*

**The iOS equivalent.** In a `WKScriptMessageHandler`, check `message.frameInfo.securityOrigin` (and `frameInfo.isMainFrame`) against your own origin before you act. Never build JavaScript strings for `evaluateJavaScript` from untrusted data. The MASTG's iOS tests cover attacker-controlled URLs in WebViews (MASTG-TEST-0332), relaxed file access (0335) and native bridges (0376).

Microsoft's own list after the TikTok case:

- Use an allowlist of trusted domains, and open everything else in the default browser.
- Keep the list current, and watch for **expiring domains**. An attacker who registers a lapsed allowlisted domain inherits its trust.
- Avoid partial string comparisons.
- Keep staging and internal domains off the list.

**Defender view.**

- **Prevent:** use no bridge at all where possible. Otherwise, use origin-checked message listeners. Enforce an allowlist *before* loading. Keep JavaScript and file access off unless needed. Put no login pages in WebViews (lesson 8).
- **Detect:** search the code for `addJavascriptInterface`, `setJavaScriptEnabled(true)`, `setAllowFileAccess(true)` and `loadUrl` fed from intent data. Semgrep rules exist for these. Run dynamic tests that open your own deep links with external URLs and watch what loads.
- **Respond:** add a server-side kill switch for the remote content that a WebView loads. It lets you contain a bridge bug before users update.

> **key:** A WebView bridge turns the question "which page did we load?" into "who can call our native code?". Control both: what may load, and which origin each bridge call came from.

**Quiz:** An app's WebView exposes `addJavascriptInterface(Bridge(), 'native')` and loads only `https://help.example.com`. The help site embeds a third-party chat widget in an iframe. What can the widget's script do?
A. Call the bridge's @JavascriptInterface methods, because Android injects the object into every frame, including iframes
B. Nothing: iframes cannot see objects added by the app
C. Only read the page's text
D. Call the bridge only if the user taps inside the iframe

*Answer:* A. Call the bridge's @JavascriptInterface methods, because Android injects the object into every frame, including iframes. Android's guidance says addJavascriptInterface injects the object into every frame, including iframes. The app has no way to check the calling frame's origin. So third-party content on your own page reaches your native code. The fix is addWebMessageListener with origin rules, or no bridge.

**Quiz:** In the TikTok chain, which single change would *not* by itself have broken the attack?
A. Stopping the redirect handler from forwarding to internal deep links
B. Making the host filter impossible to bypass
C. Restricting the bridge to TikTok's own origin
D. Making the App Link use a custom scheme instead of https

*Answer:* D. Making the App Link use a custom scheme instead of https. Swapping the https link for a custom scheme would not help. Any app or page can still trigger a custom-scheme link, and the scheme adds hijacking risk. Each of the other three changes removes a link in the chain: reaching the WebView, loading the attacker's page, or the page reaching privileged methods.

## Lesson 10: Local authentication: a fingerprint must unlock a key, not a boolean

**Local authentication** means the app asks the phone, not the server, to confirm that the user is present. The phone checks a fingerprint, a face scan or the device passcode. Banking apps use it before they show the balance. Password managers use it before they reveal a password.

Tiny example: two apps both show a Face ID prompt before they open a vault.

- App A receives "success" and sets `unlocked = true`.
- App B keeps its vault token encrypted under a key. Secure hardware (the Secure Enclave on iPhones) uses that key only after a real match. So the app can decrypt the token only then.

On a lab device with Frida (lesson 5), a tester can make App A's callback report success without any face. The same trick gets nothing from App B, because the hardware never released the key. The MASTG calls A **event-bound** and B **crypto-bound** authentication.

**Why the event-bound kind fails.** The MASTG's iOS test (MASTG-TEST-0266) explains the problem. The LocalAuthentication API "returning only a success or failure result" does not "securely store secrets or enforce any security". That makes it "susceptible to logic manipulation (e.g., bypassing an `if authenticated` check)".

The Keychain, configured to require user presence, makes authentication "part of a secure data retrieval path (out-of-process)". The Android test (MASTG-TEST-0327) says the same of `BiometricPrompt.authenticate()` called without a `CryptoObject`. MASVS puts this under MASVS-AUTH-2. MASWE calls the failure *Local Authentication Can Be Bypassed* (MASWE-0020).

These platform pieces make crypto-binding work:

- **Android:** the **Keystore** holds key material that is non-exportable. Where the hardware supports it, the key material is also bound to a TEE (trusted execution environment) or secure element. The app can mark a key as usable only after user authentication.
- **iOS:** the biometric match happens in the **Secure Enclave**, "a hardware-based security processor isolated from the rest of the system". The Secure Enclave keeps the authentication data "out of reach even of the operating system".

**Animation: Event-bound versus crypto-bound biometric unlock**
1. Event-bound: the app shows the prompt; the system checks the face or finger and calls the app back with 'success'.
2. The app's decision is a value in its own memory. On a device the attacker controls, a hook can fire the same callback with no match at all.
3. Crypto-bound: the token is stored encrypted under a key that the Keystore or Keychain will only use after a fresh biometric match.
4. The match happens in secure hardware, which then performs the decryption. Only now does the app hold the token.
5. A faked callback now gains nothing: the key was never used, so the token stays encrypted. The hook would have to defeat the secure hardware itself.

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
*Kotlin, following Android's biometric guide. The prompt must allow BIOMETRIC_STRONG (Class 3). With a timeout of 0, the first encryption of the token also needs a prompt (an ENCRYPT_MODE cipher in a CryptoObject). Not compiled here.*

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
*Swift, adapted from Apple's article 'Accessing keychain items with Face ID or Touch ID'. The article uses .userPresence; .biometryCurrentSet is the stricter flag (see below). Not compiled here.*

**The settings that matter**, each with a MASTG test:

- **Strength.** Android sorts biometrics into Class 3 (`BIOMETRIC_STRONG`) and Class 2 (`BIOMETRIC_WEAK`) by how often they accept spoofs and impostors. Crypto-binding needs Class 3.
- **Fallback.** You can allow the device passcode (`DEVICE_CREDENTIAL` on Android, `.deviceOwnerAuthentication` or `.userPresence` on iOS). It is convenient, but anyone who has watched the owner type the passcode then passes. For sensitive transactions, MASWE-0021 flags it as *Fallback to Non-biometric Credentials Allowed*.

- **Enrollment changes.** If someone adds their own fingerprint to the phone, should they open the vault? With `setInvalidatedByBiometricEnrollment(true)` (Android's default for biometric-only keys) or `.biometryCurrentSet` on iOS, the system invalidates the key or item when biometrics change. `.userPresence` keeps working. MASWE-0022 covers keys that the system does not invalidate.
- **Validity window.** A timeout of 0 means authentication per use. A long window lets one unlock cover many operations (MASTG-TEST-0330 checks extended durations).

**Local is not remote.** A biometric prompt proves something to the phone, not to your server. For a server-side action such as a payment, use a key that *signs*:

1. The server issues a challenge.
2. After a biometric match, the Keystore or Secure Enclave key signs the challenge (a `Signature` CryptoObject on Android).
3. The server verifies the signature with the public key that it registered.

This is step-up authentication for sensitive actions (MASVS-AUTH-3). Long-lived signing keys are a public-key choice, so plan for migration. NIST IR 8547 deprecates RSA and elliptic-curve keys after 2030 and disallows them after 2035.

**Defender view.**

- **Prevent:** use crypto-bound unlock and Class 3 biometrics. For high-value data, invalidate keys on enrollment changes.
- **Detect:** use semgrep rules for `authenticate(` without a CryptoObject, and for `evaluatePolicy` that guards readable data (MASTG-DEMO-0090 and MASTG-TEST-0266).
- **Respond:** move secrets behind Keystore or Keychain access control. Rotate any tokens that the app stored in readable form.

> **warn:** Misconception: "we use Face ID, so the data is protected by Face ID." That is true only if a key that requires Face ID encrypts the data. Suppose the token sits in UserDefaults or SharedPreferences. Then the prompt protects nothing from someone with the device's files (lesson 4) or a hook (lesson 5).

**Quiz:** A tester hooks `onAuthenticationSucceeded` and calls it without touching the sensor. The app shows the vault screen, but the account balance stays blank and an error says 'decryption failed'. What does this show?
A. The app is event-bound and vulnerable
B. Frida is not working
C. The UI is event-bound, but the data is crypto-bound: the key was never used, so the secret stayed encrypted; worth noting the misleading screen, not a bypass
D. The biometric sensor does not work

*Answer:* C. The UI is event-bound, but the data is crypto-bound: the key was never used, so the secret stayed encrypted; worth noting the misleading screen, not a bypass. The vault screen opened on a faked event. But the protected data comes from a cipher that only works after a real match, so the hook gained nothing. That is the crypto-bound design working. The tester may note that the UI should not open before decryption succeeds.

**Quiz:** A password manager wants the vault to stop opening if someone adds a new fingerprint to the phone. Which iOS access control flag fits?
A. .userPresence
B. .biometryCurrentSet
C. .devicePasscode
D. kSecAttrAccessibleAlways

*Answer:* B. .biometryCurrentSet. Apple's documentation says the system invalidates a .biometryCurrentSet item when the user adds or removes fingers or re-enrolls Face ID. The .userPresence flag stays usable after enrollment changes, and it also accepts the passcode. The last option is not an access control flag for biometrics at all.

## Lesson 11: The app is not the boundary: backend APIs seen through the app

Every lesson so far has ended in the same place: you cannot trust the client with decisions. This lesson tests that idea directly. The proxy (lesson 4) shows the app's requests. Then the tester stops using the app and talks to the API as the app would. For each request, the tester asks one question: *what does the server enforce, and what did it leave to the app?*

Tiny example. A dating app has a privacy switch, "hide my distance". With the switch on, the app shows no distance on your profile. But the proxy shows that the API response for your profile still contains `"distance": 0.74`. The app only hides the value on the screen. The privacy setting existed only in the user interface.

**A checklist for API tests through the app.** The prerequisite API course taught the bugs behind these checks: BOLA, excessive data exposure, rate limits.

- **Hidden fields.** Compare each response with what the screen shows. The API still delivers fields that the UI hides (excessive data exposure, OWASP API3).
- **Client-side checks.** The server must check again anything the app validates: balances, limits, roles, premium flags. Replay the request with the check removed.
- **Object ids.** Replay requests with a second test account's ids (BOLA, API1). Use two accounts you own.
- **Inputs the app never sends.** Change values the UI cannot produce: negative quantities, other users' locations, a GPS position on another continent.
- **Rate.** Repeat a request quickly. Location queries, one-time password (OTP) checks and coupon redemptions all need server-side limits.

MASVS itself says that for authentication and authorization "the enforcement of these mechanisms must be on the remote endpoint". MASVS points to OWASP's ASVS (Application Security Verification Standard) for the server.

**Case: Grindr location exposure, 2014 to 2019.** Grindr is a location-based dating app for gay and bisexual men. The app shows nearby users with their distance.

- **2014.** In March, Synack, a security company, reported two flaws to Grindr. Its researcher Colby Moore showed that it was possible to locate users precisely. Synack wrote ([CSO](https://www.csoonline.com/article/2604777/grindr-vulnerability-places-men-in-harms-way.html)) that the option to disable distance "was only respected in the app's user interface". The location still reached Grindr's server, and anyone could retrieve it. Reports followed that authorities in Egypt had used the app to locate gay men.
- **September 2014.** Grindr hid distances by default in several countries with anti-gay laws. Synack then spoofed the requester's location to Cairo, and the API still returned precise distances. A later fix set distance off for those countries in the API. But an attacker could still track users elsewhere in real time.

- **2016.** Nguyen Phong Hoang, Yasuhito Asano and Masatoshi Yoshikawa, researchers in Japan, showed *colluding trilateration*. Even with distance hidden, Grindr listed nearby users "in an ascending order of their distances". So the two neighbours on either side of a hidden user bound that user's distance. Fake accounts that move around then narrow the range further.
- **2019.** [Pen Test Partners](https://www.pentestpartners.com/security-blog/dating-apps-that-track-users-from-home-to-work-and-everywhere-in-between/), a UK security firm, could still locate users of Grindr, Romeo, Recon and 3fun (nearly 10 million users). The firm queried from spoofed positions. It also found locations stored to 8 decimal places. Recon fixed the problem: it reduced precision and snapped positions to a grid. Grindr did not respond.

**Trilateration** finds a point from its distances to known points. One distance puts the victim somewhere on a circle around the observer. Two circles meet in at most two points. A third distance picks one of them. Suppose an attacker can ask "how far is user X from position P?" for three positions P that they choose. Then the attacker gets X's location.

The figure and script below use a toy flat grid in kilometres. They also show the fix that Pen Test Partners recommended: store a coarse position and snap it to a grid before computing any distance.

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
*trilat.py. A geometry illustration on made-up coordinates. The script calls no API.*

```
$ python3 trilat.py
API returns exact distances: [2.865, 2.291, 3.366]
recovered position: (2.37, 1.61)  error 0 m
API returns snapped, rounded distances: [3, 2, 4]
best guess: (2.62, 1.12)  error 548 m
```
*Real output. Snapping is deterministic, so repeated queries return the same coarse answer. An attacker can average away random noise that the server adds per query. The 2016 study learned the noise pattern of Hornet, another gay dating app, from observations.*

**What the server should do.** These points come from Synack's and Pen Test Partners' recommendations and from the study's results:

- **Enforce privacy settings in the API.** If a user hides their distance, the response must not contain the distance. The order of the results must not leak the distance either (the 2016 sorting attack).
- **Collect and store less precision.** Pen Test Partners noted that three decimal places of latitude and longitude is roughly street or neighbourhood level. 8 decimal places is "sub-millimetre", more than any phone can measure.
- **Snap to a grid** before computing distances, so every answer comes from the cell centre.
- **Detect spoofing and scraping.** Flag accounts whose position jumps between distant places. Also flag accounts that query many users from many positions. Rate-limit location updates.

**Defender view.** Prevent: apply the list above, and filter every response field by field on the server. Detect: monitor reported positions for impossible travel, and watch for bulk profile queries per account. Respond: reduce precision for all users at once on the server, without waiting for app updates. This work also falls under MASVS-PRIVACY-2: "The app prevents identification of the user."

> **key:** A setting that only the app's user interface enforces is a display preference, not a privacy control. Test every privacy and permission setting: read the raw API response.

**Quiz:** A tester turns on 'hide my age' in a dating app. From a second test account, they check their own profile through the proxy. The screen shows no age, but the JSON has `"birth_year": 1994`. How should the tester report this?
A. As server-side excessive data exposure: the API ignores the privacy setting and sends the field anyway
B. Not a finding, because the app hides the age correctly
C. As a client-side rendering bug that the app must fix
D. As a certificate pinning failure, because the proxy could read the field

*Answer:* A. As server-side excessive data exposure: the API ignores the privacy setting and sends the field anyway. The server must enforce the setting where the data leaves the server. Any client, including a script, receives the field. The bug is OWASP API3 (Broken Object Property Level Authorization, its excessive data exposure half) and a MASVS-PRIVACY concern. The proxy only made the field visible. The tester used their own lab setup and two accounts they control.

**Quiz:** A location app adds random noise of up to 500 m to every distance it returns. The app calculates new noise on each request. Why is this weaker than snapping to a grid?
A. Noise makes the app slower
B. Grids are required by law
C. Random noise reveals the user's grid cell
D. Averaging many noisy answers converges on the true distance, while snapped answers are identical every time and cannot be refined

*Answer:* D. Averaging many noisy answers converges on the true distance, while snapped answers are identical every time and cannot be refined. Independent noise on each query averages out over repeated requests. So a patient attacker recovers precise distances. The 2016 study even worked out Hornet's obfuscation pattern from observations. A snapped position gives the same coarse answer every time.

## Lesson 12: Resilience and attestation: what an app can prove, and what it cannot

Some apps must defend against their own users. A game defends against cheaters, a bank against fraud on rooted phones, and a streaming app against copying. MASVS-RESILIENCE has four controls for this need:

1. The app validates the integrity of the platform.
2. The app implements anti-tampering.
3. The app implements anti-static analysis.
4. The app implements anti-dynamic analysis.

MASVS also describes these controls as defence in depth. Their absence "does not in itself constitute a vulnerability" (lesson 1).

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
*Real jadx output for sg/vantagepoint/a/c.java (one long line wrapped). It has three checks from the MASTG's list. They are an su binary on the PATH, a build signed with test keys, and files left by old rooting tools. Test keys are a sign of a custom ROM (a replacement Android system image).*

Read the code as a tester would. The names `a`, `b`, `c` are **obfuscated**: the build tool renamed them. Android's R8 shortens names. Its documentation's example is `com.example.MyActivity` becoming `a.b.a`.

Yet the logic is plain. Three methods each return a boolean, and one place calls all three: `MainActivity.onCreate`. That method shows "Root detected!" and exits when the user dismisses the dialog. For each method, one hook (lesson 5) can make it always return false.

The MASTG is frank: root detection "is not very effective by itself". However, "multiple root checks that are scattered throughout the app" improve an overall anti-tampering scheme. On Android 11 and later, package-visibility rules even make checks for root manager apps report "not installed". The exception is an app that declares those packages. Obfuscation, anti-debugging and integrity checks raise the cost in the same way. They slow analysis, but they do not stop someone who controls the device.

**Attestation moves the judgement off the device.** Without attestation, the app asks itself "am I genuine?", and a modified app can answer falsely. With attestation, the server asks the secure hardware of the platform vendor. Apple's documentation states the reason in one line: "You can't rely on your app's logic to perform security checks on itself because a compromised app can falsify the results."

**Apple App Attest** is part of the DeviceCheck framework. Apple's documentation describes these steps:

1. The app generates a key pair per user per device. The private key lives in the **Secure Enclave**, "from where no process can ever directly read or modify it".
2. The server sends a one-time **challenge** of at least 16 bytes. The app asks Apple to attest the key, with the challenge's hash embedded. Apple's servers certify that the key belongs to a valid instance of the app on genuine Apple hardware.
3. The server verifies the attestation and stores the public key. It checks the certificate chain to Apple's root, the embedded nonce, the app ID hash and a counter of 0. A nonce is a value used once. Here the nonce comes from the challenge.
4. Later, for sensitive requests, the app sends an **assertion**. An assertion is the request plus a fresh challenge, signed by the attested key. Its counter must increase each time.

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
*Part 1 of assert_check.py (Python with the cryptography package). The script builds the nonce as Apple describes: SHA-256 of the authenticator data plus the hash of the client data.*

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
*Part 2 with its real output. At attestation time, the real service also checks the app ID hash and Apple's certificate chain. This model covers only the per-request checks.*

**Google Play Integrity API** gives Android servers the equivalent signal. The app requests an integrity token and sends the token to its backend. For standard requests, the backend asks Google's server to decrypt and verify the token. Then the backend decides.

The verdicts include:

- `appIntegrity.appRecognitionVerdict`: `PLAY_RECOGNIZED`, `UNRECOGNIZED_VERSION` or `UNEVALUATED`. `PLAY_RECOGNIZED` means that the app and certificate match what Google Play distributes. `UNRECOGNIZED_VERSION` means that they do not match: a modified or re-signed build.
- `deviceIntegrity`: `MEETS_DEVICE_INTEGRITY` means a genuine, certified Android device. On Android 13 and later, this verdict needs hardware-backed proof of a locked bootloader and certified system image. The other labels are an optional `MEETS_BASIC_INTEGRITY` and `MEETS_STRONG_INTEGRITY`. On Android 13 and later, `MEETS_STRONG_INTEGRITY` also requires security updates within the last year.
- `accountDetails`: whether the user installed or paid for the app through Google Play.

Bind each token to the action. Put a hash of the important fields of the request in `requestHash`. On the server, check that the hash matches. Also check the package name and a fresh timestamp. Google's documentation warns that without this binding, "the integrity token will be bound only to the device, but not to the specific request".

**Limits, stated by the sources themselves.** MASVS warns that reliance on Play Integrity or App Attest causes **platform lock-in**. Lock-in excludes legitimate users of other Android flavours such as LineageOS or /e/OS. Google says the API "works best when used alongside other signals". Google also recommends that you collect verdicts without enforcement first, to see what blocking would cost.

Attestation proves "genuine app on genuine device", not "honest user". A fraudster can still drive a real app on a real phone. So rate limits, business-logic checks and fraud scoring remain. Your server can also use Apple's attestation receipt to request a fraud-risk metric. App Attest keys do not survive reinstall or device migration, so plan for re-attestation.

**Defender view.** Prevent: decide sensitive actions on the server, and use attestation verdicts as one signal. Keep client-side checks only as obstacles that slow an attacker. Detect: track rates of `UNRECOGNIZED_VERSION`, failed attestations and assertion counter anomalies per account. Respond: use step-up checks or blocks for failing clients. Give legitimate users on unsupported devices a path through.

> **warn:** Misconception: "the app checks Play Integrity, so we're safe." If the app reads the verdict and decides locally, a hook changes the decision. The token must go to your server, and your server must decide.

**Quiz:** A banking app's backend accepts a transfer only if the request carries an integrity token with the verdicts PLAY_RECOGNIZED and MEETS_DEVICE_INTEGRITY. The backend never sets or checks requestHash. What can an attacker on a genuine device with the genuine app do?
A. Nothing, because the token proves the app is genuine
B. Only read their own balance
C. Get a valid token from the genuine app and attach it to a different, edited request, because the token is bound to the device, not to this request
D. Forge tokens offline with the app's public key

*Answer:* C. Get a valid token from the genuine app and attach it to a different, edited request, because the token is bound to the device, not to this request. Google's documentation says that without requestHash, the token is bound only to the device, not to the specific request. Hash the transfer's fields into requestHash and compare on the server. Google signs and encrypts the tokens, so offline forgery is not the realistic route.

**Quiz:** In the assertion model, the signature already proves that the request came from the attested key. Why must the server also check that the counter increases?
A. Because signatures can be forged when the counter is low
B. Because the counter encrypts the request
C. Because Apple requires a counter on every HTTP request
D. Because an attacker could otherwise replay a captured, validly signed request as-is; the counter and the one-time challenge make each assertion usable once

*Answer:* D. Because an attacker could otherwise replay a captured, validly signed request as-is; the counter and the one-time challenge make each assertion usable once. A signature says who signed, not how many times the bytes may be used. Our run shows the replay passing the signature check but failing the counter check. Apple's server-side steps include both the counter comparison and a match of the one-time challenge.

## Lesson 13: Running a mobile app assessment end to end, and where to practise

The previous lessons taught techniques. A client engagement puts them in order, inside an agreement. The engagement ends in a report that a developer can act on.

Tiny example of scope, the first page of every mobile test: *"Shop app for Android 4.12 and iOS 4.12, release and debug builds provided; backend api.shop.example.com in staging only; two test accounts per role; profile MAS-L2+P; out of scope: payment provider's pages, denial of service."* Every later decision follows from that paragraph: which build to proxy, which accounts to swap ids between, and whether resilience findings count.

**Before testing.** Test only apps and systems that you own or have written permission to test, as the *Security basics* course set out. Unauthorised access is a crime under laws such as the US CFAA and the UK Computer Misuse Act. For mobile work, the permission should name:

- the app versions and platforms
- the backend environments and hosts
- the accounts you may use
- whether you may root or jailbreak test devices and instrument the app
- how to handle personal data you see

Ask the client for **debug builds** (no store DRM, user CAs trusted). If possible, also ask for source code, which speeds up every lead from static analysis.

Choose the profile with the client (lesson 1). NIST SP 800-163 Rev. 1, *Vetting the Security of Mobile Applications*, comes from the US National Institute of Standards and Technology. The document describes the same process for organisations that vet apps before they allow them on their devices. MAS points to NIST SP 800-163 for app vetting.

**Animation: A two-week mobile assessment, phase by phase**
1. Days 0 to 2: static work on both packages: manifest and Info.plist review, decompilation, endpoint and secret inventory (lessons 2 and 3). It produces the leads list.
2. Days 1 to 3: lab set-up and dynamic baseline: proxy, file and log snapshots around every feature (lesson 4). It overlaps the static work, since leads need a running app to confirm.
3. Days 3 to 7: platform tests: IPC, providers, deep links, WebViews, local auth (lessons 6 to 10), with instrumentation where needed (lesson 5).
4. Days 5 to 9: backend through the app: authorization with two accounts, hidden fields, client-side checks, rate limits, attestation (lessons 11 and 12).
5. Days 8 to 10: report and retest plan. Writing starts before testing ends, because evidence is easiest to capture while the set-up is live.

**The rest of the checklist.** Four MASVS areas have come up only in passing. A complete test covers them too.

- **MASVS-CODE**: the app requires an up-to-date platform (minSdkVersion, lesson 3) and can force users to update. It uses components without known vulnerabilities (the EngageSDK case in lesson 6 is an exact example; MASWE-0044). It validates all untrusted input, including SQL in content providers and deserialization.
- **MASVS-PLATFORM-3**, the user interface: the app hides sensitive screens from screenshots and the app switcher (Android's `FLAG_SECURE`; MASWE-0038). It puts no one-time codes or balances in notifications (MASWE-0037). It protects against overlay attacks, where another app draws over yours (MASWE-0039).

- **MASVS-CRYPTO**: current algorithms and modes, keys from the platform keystore, no hardcoded keys.
- **MASVS-PRIVACY**: the app minimises access to sensitive data and prevents identification of the user (the Grindr case). It is transparent about collection and gives users control. MASVS adds that privacy work does not replace a DPIA (Data Protection Impact Assessment) under GDPR, the EU's General Data Protection Regulation.

**Reporting.** Each finding names the MASVS control, the MASWE weakness and the MASTG test. It gives evidence that a developer can reproduce on their own device. It states the impact under the agreed profile. It gives a fix that follows platform guidance. This course adds two rules:

1. Say what an attacker needs. Another app on the device? The user's unlocked phone? Nothing but an account? The attacker's needs set the severity.
2. Separate server-side root causes from client symptoms. The server fix protects every app version at once.

```
id: SHOP-07
title: Vault unlock is event-bound; token readable without biometric match
platform: Android 4.12 (release build)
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
*A finding record (YAML, a plain data format). The ids, versions and evidence references are illustrative.*

**Shift left.** To shift left means to run security checks earlier, during development. Much of this work can run on every build:

- semgrep rules (the MASTG uses semgrep, which "is able to scan Java, Kotlin and Swift", in many of its tests)
- Android Lint's security checks
- MobSF scans of the release package
- the manifest and container scripts from lessons 3 and 4, run against a test build after an automated login

Automation keeps fixed findings fixed. People still find chains like TikTok's and logic like Grindr's.

**Careers.** Mobile app testing is a specialisation within application security and penetration testing. GIAC (Global Information Assurance Certification, a security certification body) offers the **GMOB** (Mobile Device Security Analyst) certification. GMOB covers assessing and managing "mobile device and application security".

**Practise legally.** Practise on your own computer and test devices only:

- The [MAS Crackmes](https://mas.owasp.org/crackmes/) are OWASP's reverse engineering challenges: UnCrackable Levels 1 to 4 for Android and two levels for iOS. The MASTG uses them as examples throughout. Start with Level 1. You already know its manifest, signature and root checks from lessons 2, 3 and 12.
- The MASTG's [reference applications](https://mas.owasp.org/MASTG/apps/) list deliberately vulnerable apps for practice, such as AndroGoat and DIVA Android. The project notes that MAS tests and maintains only its own MASTG apps and Crackmes.
- Build a small app of your own with an exported activity, a deep link and a WebView bridge. Test the app with the tools from this course and fix it. Then confirm the fix with the same test.

> **key:** A mobile assessment is three tests in one. The package test covers what anyone can read. The platform test covers what other apps and the device can reach. The backend test covers what the server actually enforces. Most serious findings sit in the last two.

**Quiz:** The scope says 'profile MAS-L2+P'. During testing, you find that the app has no jailbreak detection and no obfuscation. How should these gaps appear in the report?
A. As informational observations at most, since MAS-R is not in the agreed profile and their absence is not in itself a vulnerability
B. As high-severity findings under MASVS-STORAGE
C. They should not be mentioned at all
D. As critical, because the backend can be called directly

*Answer:* A. As informational observations at most, since MAS-R is not in the agreed profile and their absence is not in itself a vulnerability. Resilience controls belong to MAS-R. Under L2+P they are optional defence in depth. So they are at most an observation, perhaps with a note on when they would matter (fraud, cheating). Calling the API directly is a backend question. Server-side checks answer that question, not client obfuscation.

**Quiz:** Which finding is best fixed on the server rather than in the app?
A. A WebView bridge exposed to all frames
B. An event-bound biometric check
C. An exported activity forwarding nested intents
D. A 'hide my distance' setting that the API ignores, returning precise distances anyway

*Answer:* D. A 'hide my distance' setting that the API ignores, returning precise distances anyway. The distance is in the API response, so any client receives it. Only the server can stop sending the distance, and that fix protects every app version immediately. The other three are client bugs on the device, fixed by app updates. For the bridge, what the server lets the WebView load is also part of the fix.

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
