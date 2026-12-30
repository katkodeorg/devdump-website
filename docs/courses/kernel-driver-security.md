# Windows kernel and driver security: BYOVD and kernel hardening

Why Windows trusts drivers, how signing works and why it is not enough, how attackers bring vulnerable signed drivers, and the defences: blocklist, App Control, HVCI, KDP, PatchGuard and detection.

Security · Advanced · 16 lessons · about 200 minutes · https://devdump.katkode.com/courses/kernel-driver-security

Why it matters: EDR and detection engineering depth; OSEE/advanced Windows topics.

Prerequisites: [Exploit mitigations: ASLR, DEP, canaries and CFI](https://devdump.katkode.com/courses/exploit-mitigations.md), [How EDR works: telemetry, ETW, Sysmon and endpoint hardening](https://devdump.katkode.com/courses/endpoint-detection-edr.md)

## What you will learn

- Explain why signing, not privilege, gates kernel code on Windows, and why admin-to-kernel is not a serviced boundary.
- Trace an IOCTL from DeviceIoControl to a driver's dispatch routine and decode its access and method bits.
- Explain BYOVD from public advisories, and why a valid signature does not make a driver safe to load.
- Review a driver handler for missing access checks and unconstrained operations, and describe the fix.
- Deploy and verify the driver blocklist, App Control driver rules, memory integrity and the ASR rule, audit first.
- Explain what VBS, HVCI, KDP and PatchGuard each protect and what each leaves open.
- Detect suspicious driver loads with Sysmon 6, CodeIntegrity events and Sigma, and triage a BYOVD alert.

## Lesson 1: Why Windows trusts drivers: the kernel line and the admin line

**Plain idea.** A fan-control app wants to change how fast a laptop fan spins. The fan is set through a hardware register that only kernel-mode code may touch, so the vendor ships a small **driver**: a module that Windows loads into the kernel and that then runs with the kernel's full power. From the prereq course *How EDR works*, recall the two modes: **user mode**, where programs run in their own address spaces, and **kernel mode**, where the Windows kernel and drivers share one address space and full access to the machine. From *OS security, privilege and isolation*, recall that the boundary between them is enforced by the CPU and crossed only through defined doors such as system calls.

So a driver is not a program the kernel watches. It *is* part of the kernel. Any bug in it, or any feature it exposes carelessly, is a bug or feature of the whole operating system.

**Two different lines.** Microsoft publishes the *Windows security servicing criteria*, the list of boundaries it promises to fix with security updates. One of them is the **kernel boundary**: "A non-administrative user mode process cannot access or tamper with kernel code and data." The same page also says: "For the NT kernel only, Administrator-to-kernel is not a security boundary," because "Administrative processes and users are considered part of the Trusted Computing Base (TCB) for Windows." The **TCB** (trusted computing base) is the set of components the system's security depends on.

That is why an administrator can install a driver at all. Windows does not ask *who* is loading kernel code to decide whether it is safe; it asks *which code* it is, by checking the driver's **digital signature**. Signing is the gate for kernel code. Privilege decides who may open the gate.

**Animation: Two lines: who may load kernel code, and which code**
1. A standard user's app runs in user mode. It cannot load a driver or touch kernel memory: that is the kernel boundary Microsoft services.
2. An administrator is part of the TCB. Windows lets an admin install a driver service; the only remaining question is whether the driver file is signed in a way code integrity accepts.
3. Code integrity (CI) checks the signature and the driver is mapped into kernel memory. From now on it runs with the same power as the kernel itself.
4. Apps reach the driver through the I/O manager. Whatever the driver agrees to do for a caller, it does with kernel privilege, including touching hardware.

**What a loaded driver can do.** Anything kernel code can do: read and write any memory, register the notification callbacks that EDR sensors rely on (the *Where a sensor sits* lesson of the EDR course), talk to devices, and stop protected processes. Microsoft's own driver security checklist opens with this warning: kernel drivers "live in the Windows kernel and having an issue when executing in kernel exposes the entire operating system."

This course follows that fact through to its consequences:
1. how programs talk to drivers, and how signing decides which drivers load;
2. **BYOVD** (bring your own vulnerable driver): an attacker who is already admin loads a *legitimately signed* driver with a dangerous interface;
3. the defences: the vulnerable driver blocklist, App Control driver policies, memory integrity, Kernel Data Protection, PatchGuard and the ASR rule;
4. detection with Sysmon, CodeIntegrity events and Sigma, and how to write drivers that do not become the next BYOVD tool.

```
# Read-only inventory on a lab Windows machine (elevated PowerShell).
# Every kernel driver Windows knows about, whether it is running, and where it lives.
Get-CimInstance Win32_SystemDriver |
  Select-Object Name, State, StartMode, PathName |
  Sort-Object State, Name

# The same list from the built-in tool, with file paths and link dates
driverquery /v /fo csv | ConvertFrom-Csv | Select-Object 'Module Name', State, Path
```
*A driver inventory is the first defensive habit: you cannot spot an unusual driver if you do not know the usual ones. Run it on a lab machine; output depends on the machine, so none is shown here.*

> **key:** Two separate questions decide whether kernel code runs: *who* asks (only admins may load drivers, and admin-to-kernel is not a serviced boundary) and *which code* it is (the signature check). Every defence in this course either strengthens the second question or limits what loaded kernel code can do, because on Windows the first one is already answered once an attacker is admin.

**Quiz:** An attacker has a standard user account on a laptop and finds a local bug that lets them write kernel memory. Under Microsoft's servicing criteria, what is this?
A. Not a vulnerability, because admin-to-kernel is not a boundary
B. A break of the kernel boundary, which Microsoft intends to fix with a security update
C. Expected behaviour, because drivers share the kernel's address space
D. Only a problem if memory integrity is turned off

*Answer:* B. A break of the kernel boundary, which Microsoft intends to fix with a security update. The serviced kernel boundary says a non-administrative user mode process cannot access or tamper with kernel code and data. A standard user reaching kernel memory breaks it. The admin-to-kernel exception applies only when the caller is already an administrator.

**Quiz:** Why does Windows rely on driver signatures rather than on the caller's privilege to keep bad code out of the kernel?
A. Because standard users can load drivers
B. Because signatures also prove the driver has no bugs
C. Because administrators are treated as part of the TCB, so privilege cannot separate safe from unsafe kernel code
D. Because signing is faster than an access check

*Answer:* C. Because administrators are treated as part of the TCB, so privilege cannot separate safe from unsafe kernel code. Admins are trusted by design, so checking privilege cannot tell a good driver from a bad one: any admin may load either. The signature tells Windows who built the file and that it was not changed. As later lessons show, it says nothing about whether the code is safe.

## Lesson 2: How programs talk to drivers: device objects, IRPs and IOCTLs

**Plain idea.** The fan app cannot call a function inside the driver directly; kernel code lives behind the boundary. Instead it opens a named object that the driver created, and sends it numbered requests. Tiny example: the app opens `\\.\ToyFan` and asks for request number `0x80016000`, meaning "read the fan speed". **ToyFan** is a made-up driver from Fabrikam, the fictional company Microsoft uses in its own documentation; we use it throughout this course.

Three terms, each defined once:
- A **device object** is the kernel object a driver creates to receive requests. It has a name such as `\Device\ToyFan`, a symbolic link that user mode can open, and a **security descriptor** that says who may open it (the access check from *Windows for security*).
- An **IRP** (I/O request packet) is the structure the **I/O manager**, the part of the kernel that routes I/O, builds for every request and hands to the driver.
- An **IOCTL** (input/output control) is a 32-bit request code for device-specific operations, sent by user mode with `DeviceIoControl` and delivered to the driver as an `IRP_MJ_DEVICE_CONTROL` request.

**Animation: One IOCTL from an app to ToyFan and back**
1. The app opens the device. The I/O manager runs the normal access check: the caller's token against the device object's security descriptor. Only then does the app get a handle.
2. The app sends IOCTL 0x80016000. Its Access bits say READ_DATA, and this handle was granted read, so the I/O manager builds an IRP and calls the driver's dispatch routine.
3. The driver reads the hardware register, copies the answer into the system buffer and completes the IRP. Everything the driver did ran in kernel mode.
4. A request whose Access bits demand WRITE_DATA is refused by the I/O manager for this read-only handle. The driver never sees it. This check works only if the driver declared the right bits.

**Inside the 32-bit code.** Microsoft's *Defining I/O Control Codes* page gives the layout, built by the `CTL_CODE` macro as `(DeviceType << 16) | (Access << 14) | (Function << 2) | Method`:
- **DeviceType** (bits 16 to 30) and the *Common* bit (31): vendors use 0x8000 to 0xFFFF, so the top bit of their value lands in bit 31 and sets Common.
- **Access** (bits 14 and 15): `FILE_ANY_ACCESS` (0), `FILE_READ_DATA` (1), `FILE_WRITE_DATA` (2) or both. "The I/O manager will create IRPs and call the driver with a particular IOCTL only if the caller requested the specified access rights."
- **Function** (bits 2 to 12): vendors use 0x800 to 0xFFF, which sets bit 13, the *Custom* bit.
- **Method** (bits 0 and 1): how buffers travel. `METHOD_BUFFERED` (0) copies data through a kernel buffer; `METHOD_IN_DIRECT` and `METHOD_OUT_DIRECT` (1, 2) lock the caller's pages; `METHOD_NEITHER` (3) hands the driver raw user-mode addresses "without validating or mapping them".

**Animation: Decoding ToyFan's SET_SPEED code, 0x8001A004**
1. The six fields of an IOCTL, high bits on the left. Common and Custom are single bits that mark vendor-defined values.
2. DeviceType 0x8001 is in the vendor range, so its top bit lands in bit 31 (the Common bit) and bits 30 to 16 hold 0x0001. Function 0x801 is in the vendor range, so its top bit lands in bit 13 (the Custom bit) and bits 12 to 2 hold 0x001.
3. Access 2 means FILE_WRITE_DATA: the I/O manager delivers this IOCTL only on a handle opened with write access. Method 0 is METHOD_BUFFERED, the safest default.
4. If the vendor had written FILE_ANY_ACCESS (0) here, any process holding any handle to the device could send it. The bit is the vendor's choice, not Windows'.

```
# Build and decode I/O control codes for a made-up driver, ToyFan.
METHOD = {0: "BUFFERED", 1: "IN_DIRECT", 2: "OUT_DIRECT", 3: "NEITHER"}
ACCESS = {0: "ANY_ACCESS", 1: "READ_DATA", 2: "WRITE_DATA", 3: "READ|WRITE"}

def ctl_code(device_type, function, method, access):
    return (device_type << 16) | (access << 14) | (function << 2) | method

def decode(code):
    return {"device": hex(code >> 16), "access": ACCESS[(code >> 14) & 3],
            "function": hex((code >> 2) & 0xFFF), "method": METHOD[code & 3]}

TOYFAN = 0x8001                                  # vendor range is 0x8000-0xFFFF
GET_SPEED = ctl_code(TOYFAN, 0x800, 0, 1)        # read the fan speed
SET_SPEED = ctl_code(TOYFAN, 0x801, 0, 2)        # change the fan speed
for name, code in [("GET_SPEED", GET_SPEED), ("SET_SPEED", SET_SPEED)]:
    print(name, hex(code), decode(code))

# Output:
# GET_SPEED 0x80016000 {'device': '0x8001', 'access': 'READ_DATA', 'function': '0x800', 'method': 'BUFFERED'}
# SET_SPEED 0x8001a004 {'device': '0x8001', 'access': 'WRITE_DATA', 'function': '0x801', 'method': 'BUFFERED'}
```
*Build and decode ToyFan's two IOCTLs with the CTL_CODE formula. Run it with python3; the output is real.*

**Predict:** ToyFan's device object has a security descriptor that lets every user open it for reading. Its GET_SPEED IOCTL is declared READ_DATA and its SET_SPEED IOCTL WRITE_DATA. A standard user opens the device with read access. Which requests reach the driver?

*Answer:* Only GET_SPEED. The open succeeds (the ACL grants read), and the I/O manager compares each IOCTL's Access bits with the access granted on the handle. SET_SPEED needs write, so it is rejected before the driver runs. Two checks cooperate: the device ACL (who may open) and the Access bits (what each handle may ask). A driver that declares FILE_ANY_ACCESS throws away the second check.

**Quiz:** Which IOCTL transfer method gives a driver the caller's raw user-mode buffer addresses without any validation by the I/O manager?
A. METHOD_BUFFERED
B. METHOD_IN_DIRECT
C. METHOD_OUT_DIRECT
D. METHOD_NEITHER

*Answer:* D. METHOD_NEITHER. With METHOD_NEITHER, the IRP carries the user-mode virtual addresses as given to DeviceIoControl, unvalidated and unmapped. The driver must probe them and wrap every access in an exception handler. Buffered I/O copies through a kernel buffer; direct I/O locks the pages and maps them with an MDL (memory descriptor list).

**Quiz:** An IOCTL code ends in the two bits 00 and has Access bits 00. What does that tell you?
A. It is buffered and any handle may send it
B. It is direct I/O and needs admin rights
C. It is METHOD_NEITHER and read-only
D. It is reserved for Microsoft

*Answer:* A. It is buffered and any handle may send it. Method 0 is METHOD_BUFFERED and Access 0 is FILE_ANY_ACCESS, so any process with any handle to the device can send it. Whether that is dangerous depends on what the handler does, which is the subject of the BYOVD lessons.

## Lesson 3: Driver signing: from cross-signing to Microsoft's portal

**Plain idea.** A signature on a driver is like a sealed envelope with a return address: it proves who sent the file and that nobody changed it on the way. Windows uses **Authenticode**, Microsoft's code-signing format for PE (Portable Executable) files such as `.sys` drivers. You met module signing for Linux in *OS security, privilege and isolation*; Windows applies the same idea, with Microsoft deciding whose signatures the kernel accepts.

The rules changed three times, and old rules leave old drivers behind, which is the root of BYOVD.

**Era 1: cross-signing.** From Windows Vista, 64-bit Windows refused unsigned kernel drivers (Microsoft's signing table: "64-bit only, no signature required for 32-bit" on Vista and 7). A vendor bought a code-signing certificate from a commercial certificate authority (CA) and signed together with a **cross-certificate**: a certificate Microsoft issued to that CA so its chain led to a root the kernel trusted. The kernel trusted the vendor's own signature, with no Microsoft review of the driver.

**Era 2: Microsoft signs everything new.** "Starting with Windows 10, version 1607, Windows will not load any new kernel-mode drivers which are not signed by the Dev Portal" (the Windows Hardware Dev Center). Three exceptions kept cross-signed drivers loading: the PC was upgraded from an earlier release, Secure Boot is off, or the driver "was signed with an end-entity certificate issued prior to July 29th 2015 that chains to a supported cross-signed CA." Most cross-certificates then expired in July 2021, and Microsoft now states that "all cross-signed trusted root certificates are now expired."

**The three ways Microsoft signs a driver today** (*Driver Signing Options* page):
- **HLK-tested (WHCP) signing.** The vendor runs the **HLK** (Hardware Lab Kit) test suite and submits the logs. **WHCP** is the Windows Hardware Compatibility Program, formerly **WHQL** (Windows Hardware Quality Labs). It "works on Windows Vista and later, including Windows Server editions" and is what Windows Update distributes to retail users.
- **Attestation signing.** The vendor signs a package with an **EV** (extended validation) certificate, whose issuer verified the company's identity more strictly, and Microsoft re-signs it without HLK testing. Microsoft is blunt: an attestation signature "indicates that Windows trusts the driver. But because the driver isn't tested in HLK Studio, there are no assurances about compatibility or functionality." It works only on Windows 10 desktop and later, and is now described as for testing scenarios.
- **Test signing.** For development only, with the `TESTSIGNING` boot option enabled on a test computer.

**Animation: Which driver signatures the kernel accepted, 2007 to 2026**
1. Years are counted from 2007 (Windows Vista). In the cross-signing era any vendor with a commercial certificate and a cross-certificate could sign kernel drivers itself.
2. Windows 10 version 1607 (2016): new drivers must be signed by Microsoft's Dev Center, after HLK testing or by attestation.
3. But the exceptions kept older cross-signed drivers loading: leaf certificates issued before 29 July 2015, upgraded PCs, Secure Boot off. A 2013 utility driver still loads.
4. July 2021: most cross-certificates expire, so nobody can make new cross-signed kernel signatures. Drivers timestamped before expiry keep working.
5. April 2026: Windows 11 24H2 and later and Server 2025 start removing default trust for the cross-signed program altogether (next lesson).

```
# Toy model of kernel driver signing rules (simplified from Microsoft's
# Driver Signing Policy page; real code integrity checks much more).
from datetime import date
CUTOFF = date(2015, 7, 29)

def may_load(drv, host):
    if drv["sig"] == "none":
        return False, "unsigned"
    if drv["sig"] in ("whcp", "attestation"):
        return True, "signed by Microsoft (Dev Center)"
    if host["trust_removed"] and not drv.get("allowlisted"):
        return False, "2026 policy: cross-signed, not allow-listed"
    if not host["secure_boot"] or drv["leaf"] < CUTOFF:
        return True, "cross-signed exception applies"
    return False, "cross-signed, leaf after cutoff, Secure Boot on"

drivers = [("newfan.sys",  {"sig": "whcp"}),
           ("labtool.sys", {"sig": "attestation"}),
           ("oldutil.sys", {"sig": "cross", "leaf": date(2013, 5, 2)}),
           ("late.sys",    {"sig": "cross", "leaf": date(2016, 1, 9)})]
hosts = {"win10, Secure Boot on":  {"secure_boot": True,  "trust_removed": False},
         "win10, Secure Boot off": {"secure_boot": False, "trust_removed": False},
         "win11 24H2, enforced":   {"secure_boot": True,  "trust_removed": True}}
for hname, h in hosts.items():
    print("==", hname)
    for name, d in drivers:
        ok, why = may_load(d, h)
        print(f"  {name:12} {'LOAD ' if ok else 'BLOCK'} {why}")
```
*A toy model of the rules above. Simplified: real code integrity also checks hashes, revocation, policy and more, and Microsoft's signing-options table marks drivers cross-signed with SHA-1 certificates as not accepted on Windows 10 from version 1809.*

```
== win10, Secure Boot on
  newfan.sys   LOAD  signed by Microsoft (Dev Center)
  labtool.sys  LOAD  signed by Microsoft (Dev Center)
  oldutil.sys  LOAD  cross-signed exception applies
  late.sys     BLOCK cross-signed, leaf after cutoff, Secure Boot on
== win10, Secure Boot off
  newfan.sys   LOAD  signed by Microsoft (Dev Center)
  labtool.sys  LOAD  signed by Microsoft (Dev Center)
  oldutil.sys  LOAD  cross-signed exception applies
  late.sys     LOAD  cross-signed exception applies
== win11 24H2, enforced
  newfan.sys   LOAD  signed by Microsoft (Dev Center)
  labtool.sys  LOAD  signed by Microsoft (Dev Center)
  oldutil.sys  BLOCK 2026 policy: cross-signed, not allow-listed
  late.sys     BLOCK 2026 policy: cross-signed, not allow-listed
```
*Output of the script above (run with Python 3).*

> **warn:** Misconception: "since 2016 only Microsoft-signed drivers load." Only *new* drivers had to go through Microsoft. Drivers already signed under the cross-signing program, with leaf certificates from before 29 July 2015, kept loading on most systems for a decade. Many drivers later abused in BYOVD attacks date from that era.

**Quiz:** A vendor wants a new kernel driver to reach retail users through Windows Update on Windows 11 and Windows Server 2025. Which signing route fits?
A. HLK testing and WHCP (dashboard) signing
B. Attestation signing with an EV certificate
C. Cross-signing with a commercial CA certificate
D. Test signing with the TESTSIGNING boot option

*Answer:* A. HLK testing and WHCP (dashboard) signing. Attestation-signed drivers cannot be published to Windows Update for retail audiences and do not load on Windows Server 2016 and later. Cross-signing is no longer accepted, and test signing is for development machines. HLK-tested WHCP signing covers client and Server.

**Quiz:** Microsoft attestation-signs a driver. What does that signature promise?
A. That Microsoft tested the driver for security bugs
B. That the driver passed the Hardware Lab Kit
C. That Windows trusts the publisher's identity and the file is unchanged, with no assurance about how the code behaves
D. That the driver is compatible with memory integrity

*Answer:* C. That Windows trusts the publisher's identity and the file is unchanged, with no assurance about how the code behaves. Microsoft says attestation means Windows trusts the driver, but because it was not HLK-tested there are no assurances about compatibility or functionality. A signature binds a file to a vetted identity; it is not a code review.

## Lesson 4: What a signature proves, revocation, and the 2026 trust change

**Plain idea.** A signature answers "who made this file, and is it unchanged?" It does not answer "is this code safe to run in the kernel?" Tiny example: in 2013 Fabrikam signs `oldutil.sys`, a fan utility driver with a careless IOCTL. Ten years later the bug is public. The signature is still mathematically valid, the certificate was valid when the file was timestamped, and Microsoft's deprecation page confirms that packages "timestamped before the expiration date of the leaf-signing certificate" keep working. Nothing about the signature changed when the world learned the code was dangerous.

So Windows needs a second mechanism that can say "this signed file, no more". There are two:
- **Revocation** of the certificate, which kills every file it signed. Logged as event 3033 (often a revoked signature), 3036 ("Microsoft or the certificate issuing authority revoked the certificate"), 3112 ("Windows has revoked the certificate").
- **Deny rules** for specific files or versions while the publisher's other drivers stay trusted. That is the vulnerable driver blocklist of lesson 10.

**The 2026 change.** On 26 March 2026, Microsoft's Peter Waxman announced in the Windows IT Pro blog "the removal of trust for all kernel drivers signed by the deprecated cross-signed root program." The reasons given: the program dates to the early 2000s, its certificates came with varying vetting and no assurance of security, and it relied on publishers protecting private keys, "which led to abuse and credential theft". The program was deprecated in 2021, but trust "has persisted in specific use cases and scenarios".

What changed, from the post and Microsoft's support article *The Windows Driver Policy*:
- Scope: Windows 11 24H2, 25H2 and 26H1 and Windows Server 2025, from the April 2026 update, and all future versions.
- An **evaluation mode** first audits driver loads without blocking. Enforcement starts only after at least 30 days, 250 hours of uptime (raised from 100 in June 2026) and 3 restarts (2 on Server 2025) without a violation; a violation resets the counters.
- Microsoft keeps an explicit **allow list** of widely used cross-signed drivers. Other drivers that are neither WHCP-signed nor allow-listed are blocked.
- Organisations can allow their own signers with an App Control policy signed by an authority in the device's Secure Boot PK or KEK (platform key or key exchange key, the top Secure Boot keys in UEFI firmware; whoever holds them decides what the firmware trusts).
- An administrator can turn the policy off (after the July 2026 update, by deleting the enforcement policy file from the EFI system partition and restarting, without touching Secure Boot). A BYOVD attacker is an admin too, so check that the enforce policy is still listed by `citool -lp`.

**Animation: The 2026 kernel trust policy on one PC**
1. The April 2026 update installs the policy in evaluation mode. Drivers that would be blocked are audited (event 3076) but still load.
2. Each clean period counts towards 250 hours of uptime and 3 restarts. An old cross-signed driver that is not allow-listed loads and is audited.
3. That audited load is a violation: the counters go back to zero and the PC stays in evaluation. It will never enforce while that driver keeps loading.
4. Once the driver is replaced with a WHCP-signed version (or removed) and the counters complete, enforcement starts. Disallowed drivers now fail with event 3077.

```
# Read-only checks on a lab Windows 11 machine (elevated PowerShell).

# 1. Does a driver's chain end in an expired cross-signing root?
#    Microsoft: if the chain ends in 'Microsoft Code Verification Root',
#    the signature came from the cross-signing program.
signtool verify /v /kp C:\Lab\oldutil.sys

# 2. Which code integrity policies are active, and in which mode?
#    The support article says to check IsEnforced and IsAuthorized for the
#    Windows Driver Policy GUIDs: audit {784C4414-...} and enforce {8F9CB695-...}.
citool -lp -json

# 3. What would have been blocked (3076) or was blocked (3077) in the last day?
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-CodeIntegrity/Operational';
  Id=3076,3077; StartTime=(Get-Date).AddDays(-1)} | Select-Object TimeCreated, Id, Message
```
*signtool comes with the Windows SDK and WDK; citool is built into recent Windows. Run on a lab machine; output not shown because it depends on the machine.*

**Predict:** A Windows 11 25H2 laptop has been running for months, yet `citool` shows the Windows Driver Policy still in audit mode. The CodeIntegrity log shows a 3076 event for the same driver after every boot. What is going on?

*Answer:* The laptop is stuck in evaluation mode. Each boot loads a cross-signed driver that is neither WHCP-signed nor on Microsoft's allow list, which counts as a violation and resets the 250-hour and restart counters. Enforcement will never begin until that driver is updated to a WHCP-signed version or removed. The 3076 event names the driver and the process that loaded it, so it tells you exactly what to chase.

> **key:** A signature is about identity and integrity, never about behaviour. Old, validly signed drivers stay valid forever unless something revokes them, denies them by rule, or (since 2026) removes trust from their whole signing program.

**Quiz:** Why can't Microsoft simply revoke the certificate of every vendor that once shipped a vulnerable driver?
A. Revocation is not supported for kernel drivers
B. Revoking a certificate kills every file it signed, including the vendor's fixed and unrelated drivers, which could break hardware
C. Revoked certificates still load if Secure Boot is on
D. Only the vendor can revoke its own certificate

*Answer:* B. Revoking a certificate kills every file it signed, including the vendor's fixed and unrelated drivers, which could break hardware. Revocation works at the certificate level, so it blocks all files signed with that certificate. For a malicious signer that is the goal (as in ADV220005, lesson 9). For an honest vendor with one bad driver, deny rules for that file and its vulnerable versions are far less disruptive.

**Quiz:** Under the 2026 kernel trust policy, how can an organisation keep loading its own internal, cross-signed driver?
A. Turn off Secure Boot
B. Add the driver's hash to the Sysmon configuration
C. Set the driver's service Start value to 0
D. Deploy an App Control policy that allows that signer, signed by an authority in the device's Secure Boot PK or KEK

*Answer:* D. Deploy an App Control policy that allows that signer, signed by an authority in the device's Secure Boot PK or KEK. Microsoft's post says customers can allow custom signers through an App Control for Business policy signed by an authority in the Secure Boot PK or KEK variables, which requires controlling those UEFI authorities. Sysmon only logs; it never decides what loads.

## Lesson 5: BYOVD: a signed driver with a dangerous interface

**Plain idea.** An attacker who already has admin rights on a host wants to switch off the EDR sensor, whose processes are protected and whose callbacks live in the kernel. Loading their own unsigned driver fails. So they **bring their own vulnerable driver**: a legitimately signed, often old, third-party driver whose IOCTL lets a caller ask it to do something powerful, and they use it as a tool. MITRE ATT&CK describes it under Exploitation for Privilege Escalation ([T1068](https://attack.mitre.org/techniques/T1068/)): "Adversaries may bring a signed vulnerable driver onto a compromised machine so that they can exploit the vulnerability to execute code in kernel mode. This process is sometimes referred to as Bring Your Own Vulnerable Driver (BYOVD)."

You met the idea in *How EDR works* (the AuKill case, which abused an old Microsoft-signed Process Explorer driver). Here we look at why it works and what the defences target.

**What makes a driver dangerous.** Microsoft's page *Best practices for constraining high privileged behavior in kernel mode drivers* lists unsafe behaviour a driver must not offer without constraints:
- reading and writing arbitrary **MSRs** (model-specific registers, CPU configuration registers);
- terminating arbitrary processes, including protected and PPL processes "like those used by anti-malware";
- reading and writing **port I/O** (hardware input and output ports);
- reading and writing kernel, physical or device memory.

MITRE's weakness catalogue names the root bug [CWE-782](https://cwe.mitre.org/data/definitions/782.html): *Exposed IOCTL with Insufficient Access Control*. Such drivers usually were not written by attackers. They come from overclocking tools, hardware monitors and firmware updaters: software-only utilities that need one narrow hardware capability and expose a general one, though in 2022 ransomware also abused mhyprot2.sys, the signed anti-cheat driver of the game Genshin Impact. From *OS security, privilege and isolation*, this is a **confused deputy**: a privileged component doing a request for a less trusted caller without asking whether that caller should be allowed.

**Animation: A BYOVD attack, and where each defence sits**
1. Start: the attacker already has admin rights (stolen credentials, an exploit). Every BYOVD needs this first step; keeping admin rare is the first defence.
2. They write an old, validly signed driver to disk and create a kernel driver service for it.
3. Code integrity checks the signature. It is valid, so without a deny rule the driver loads. Signing did its job: this file really is the vendor's.
4. The attacker opens the device and sends IOCTLs. The driver, acting as a confused deputy, performs privileged operations: stopping protected processes or changing kernel data.
5. Defences map to steps: ASR rule at the disk write, blocklist and App Control at the load, memory integrity stops new or patched kernel code, KDP (Kernel Data Protection, lesson 13) guards a few chosen data regions, and every step leaves telemetry.

**Why it keeps working.**
1. **Admin-to-kernel is not a boundary** (lesson 1), so loading a driver is an admin's right.
2. **Signatures never expire in practice**: timestamped signatures stay valid, and old cross-signed drivers loaded on most systems until 2026 (lessons 3 and 4).
3. **The flaw is in the interface, not the signature.** The driver does what it was built to do, for anyone who asks.
4. **Supply is large.** Researchers keep finding such drivers: the POPKORN study (presented at ACSAC 2022, the Annual Computer Security Applications Conference) analysed 212 signed drivers and reported 38 high-impact bugs in 27 of them (lesson 7).

**What attackers do with it**, at the level of public advisories: terminate protected security processes (AuKill, and ready-made "EDR killer" tools such as Terminator and EDRKillShifter), remove the kernel callbacks EDR sensors rely on (BlackByte, lesson 8), switch off security monitoring (Lazarus, lesson 8), or tamper with code integrity policy so that unsigned code loads. Microsoft's 2020 Kernel Data Protection announcement reports seeing attackers use signed but vulnerable drivers to attack policy data structures.

```
# Review made-up driver interfaces against Microsoft's list of unsafe
# behaviours (arbitrary MSR, port I/O, memory access, process termination).
UNSAFE = {"msr_rw", "port_io", "mem_rw", "phys_map", "kill_process"}

drivers = {
    "toyfan.sys":  [("SET_REG", "msr_rw", "ANY_ACCESS", "unconstrained"),
                    ("GET_SPEED", "read_sensor", "READ_DATA", "fixed")],
    "camlight.sys": [("LED_ON", "device_io", "WRITE_DATA", "fixed")],
    "updater.sys": [("COPY", "mem_rw", "WRITE_DATA", "unconstrained"),
                    ("STOP", "kill_process", "WRITE_DATA", "checks PPL")],
}
for drv, ioctls in drivers.items():
    findings = []
    for name, op, access, limits in ioctls:
        if op in UNSAFE and limits == "unconstrained":
            sev = "HIGH" if access == "ANY_ACCESS" else "HIGH (admins can still abuse it)"
            findings.append(f"{name}: {op} {limits}, {access}: {sev}")
    print(drv, "|", "; ".join(findings) or "no unsafe operation exposed")

# Output:
# toyfan.sys | SET_REG: msr_rw unconstrained, ANY_ACCESS: HIGH
# camlight.sys | no unsafe operation exposed
# updater.sys | COPY: mem_rw unconstrained, WRITE_DATA: HIGH (admins can still abuse it)
```
*Reviewing driver interfaces the way a defender or vendor security team would: list each IOCTL's operation, its Access bits and its limits, and flag unconstrained unsafe operations. All drivers here are made up.*

> **warn:** Misconception: "we only allow signed drivers, so kernel malware is handled." Requiring signatures stops *unsigned* code. BYOVD uses *signed* code that is dangerous by design or by bug. You need a second layer that can refuse specific signed files: the blocklist, App Control deny rules, or the 2026 cross-signed trust removal.

**Quiz:** Which statement best explains why BYOVD needs admin rights first, even when the vulnerable IOCTL is declared FILE_ANY_ACCESS?
A. Because IOCTLs only work for admins
B. Because code integrity checks the caller's token
C. Because loading a driver (installing the service) is an administrator action, so the attacker must be admin to get the driver into the kernel at all
D. Because FILE_ANY_ACCESS means administrators only

*Answer:* C. Because loading a driver (installing the service) is an administrator action, so the attacker must be admin to get the driver into the kernel at all. If the vulnerable driver is already installed and its device is open to everyone, a standard user could abuse it, which is a privilege escalation. In BYOVD the attacker brings the driver, and creating a kernel driver service needs admin rights. FILE_ANY_ACCESS means any handle, not admin only.

**Quiz:** A security team lists drivers to review first. Which made-up driver should top the list?
A. A software-only utility driver whose IOCTL copies memory between caller-chosen addresses
B. A WHCP-signed network driver with buffered IOCTLs that validate lengths
C. A signed camera driver whose only IOCTL turns an LED on, declared WRITE_DATA
D. An unsigned test driver on a build server with test signing off

*Answer:* A. A software-only utility driver whose IOCTL copies memory between caller-chosen addresses. Arbitrary memory read or write is on Microsoft's list of unsafe behaviours and is the classic BYOVD capability. A software-only driver also loads on any PC. The unsigned driver cannot load with test signing off, and the other two expose narrow, fixed operations.

## Lesson 6: Inside a vulnerable IOCTL handler, and the fix

**Plain idea.** ToyFan v1 lets the fan app set the fan speed by writing a CPU register. The developer made it general: the caller names *which* register and *what* value. That one shortcut turns a fan utility into a tool that can rewrite any CPU configuration register for anyone who can open the device. This lesson reads the vulnerable handler, animates what goes wrong, and fixes it in four steps. ToyFan is made up; the pattern is the one Microsoft describes in its best-practices page, where an unconstrained `__writemsr` "can result in abuse by malicious processes to elevate privilege".

Two terms: a **dispatch routine** is the driver function the I/O manager calls for one kind of IRP, here `IRP_MJ_DEVICE_CONTROL`. **SDDL** (Security Descriptor Definition Language) is Windows' text format for a security descriptor, such as `D:P(A;;GA;;;SY)(A;;GA;;;BA)`, which means: a protected DACL (`D:P`) allowing (`A`) all access (`GA`, generic all) to SYSTEM (`SY`) and to built-in Administrators (`BA`).

```
// ToyFan v1: made-up driver, pseudocode. THE VULNERABLE VERSION.
// DriverEntry gave \Device\ToyFan an SDDL that lets Everyone open it,
// and declared the IOCTL like this:
//   IOCTL_TOYFAN_SET_REG = CTL_CODE(0x8001, 0x801, METHOD_BUFFERED, FILE_ANY_ACCESS)

typedef struct { ULONG Reg; ULONG64 Value; } TOYFAN_REQ;

NTSTATUS ToyFanDeviceControl(PDEVICE_OBJECT dev, PIRP irp)
{
    PIO_STACK_LOCATION sp = IoGetCurrentIrpStackLocation(irp);
    TOYFAN_REQ *req = irp->AssociatedIrp.SystemBuffer;
    NTSTATUS status;

    switch (sp->Parameters.DeviceIoControl.IoControlCode) {
    case IOCTL_TOYFAN_SET_REG:
        // no input length check, no limit on Reg or Value
        __writemsr(req->Reg, req->Value);
        status = STATUS_SUCCESS;
        break;
    default:
        status = STATUS_INVALID_DEVICE_REQUEST;
    }
    irp->IoStatus.Status = status;
    IoCompleteRequest(irp, IO_NO_INCREMENT);
    return status;
}
```
*Pseudocode in C for a made-up driver, written to show the bug. It is not a real product and not meant to be built.*

**Animation: ToyFan v1 handling two requests**
1. The fan app sends SET_REG with the fan's register and a speed. Nothing is checked, and this time nothing goes wrong: the caller happened to be honest.
2. The write happens with kernel privilege. The driver trusts the register number because the developer assumed only the fan app would call.
3. Any other process can open the device: v1's SDDL admits Everyone, and FILE_ANY_ACCESS lets every handle send the IOCTL. It names a different register.
4. Same line, same privilege, but now the kernel writes a CPU configuration register the vendor never meant to expose. The driver has become a confused deputy.
5. Also missing: the handler reads req before checking InputBufferLength, so a short buffer makes it read past the data the caller sent.

```
// ToyFan v2: made-up driver, pseudocode. THE FIXED VERSION.
// 1. Only SYSTEM and Administrators may open the device, and the ACL also
//    covers names below \Device\ToyFan (FILE_DEVICE_SECURE_OPEN).
DECLARE_CONST_UNICODE_STRING(sddl, L"D:P(A;;GA;;;SY)(A;;GA;;;BA)");
status = IoCreateDeviceSecure(drv, 0, &name, 0x8001, FILE_DEVICE_SECURE_OPEN,
                              FALSE, &sddl, &TOYFAN_CLASS_GUID, &dev);

// 2. The interface offers one narrow operation, and asks for write access.
#define IOCTL_TOYFAN_SET_SPEED CTL_CODE(0x8001, 0x801, METHOD_BUFFERED, FILE_WRITE_DATA)
typedef struct { ULONG Rpm; } TOYFAN_SPEED;

case IOCTL_TOYFAN_SET_SPEED:
    // 3. Check the buffer is big enough before reading it.
    if (sp->Parameters.DeviceIoControl.InputBufferLength < sizeof(TOYFAN_SPEED)) {
        status = STATUS_BUFFER_TOO_SMALL; break;
    }
    TOYFAN_SPEED *s = irp->AssociatedIrp.SystemBuffer;
    // 4. Constrain the value; the register is fixed by the driver, not the caller.
    if (s->Rpm > TOYFAN_MAX_RPM) { status = STATUS_INVALID_PARAMETER; break; }
    __writemsr(TOYFAN_FAN_MSR, s->Rpm);
    status = STATUS_SUCCESS;
    break;
```
*The fix, also pseudocode for the made-up driver. Each numbered comment closes one gap; IoCreateDeviceSecure, FILE_DEVICE_SECURE_OPEN, the SDDL string and CTL_CODE are documented names from the WDK (Windows Driver Kit).*

**Why each step works.**
1. **The device ACL.** Microsoft's checklist says to secure named device objects with `IoCreateDeviceSecure` and an SDDL string (with a custom class GUID); KMDF drivers pass the same kind of string to `WdfDeviceInitAssignSDDLString`, and an INF file can set device security at install. `SDDL_DEVOBJ_SYS_ALL_ADM_ALL`, the string above, "allows the kernel, system, and administrator complete control over the device. No other users may access the device." Without `FILE_DEVICE_SECURE_OPEN`, opens of names *below* the device, such as `\Device\ToyFan\x`, are not checked against the device ACL at all and are left to the driver.
2. **The Access bits.** `FILE_WRITE_DATA` makes the I/O manager refuse the IOCTL on handles without write access. Microsoft's rule: "Always specify a RequiredAccess value." Drivers can call `IoValidateDeviceIoControlAccess` for stricter checks.
3. **The length check.** "Never read or write more data than the buffer ... can contain"; check `InputBufferLength` first.
4. **The constraint.** The caller no longer chooses the register, and the value is bounded. This is the step that matters against BYOVD, because steps 1 and 2 do not stop an attacker who is already admin.

```
# Simulation of a made-up driver, ToyFan, before and after its fix.
# The "kernel" is a dict of registers; only FAN_REG is meant to be touched.
FAN_REG = 0x40
kernel = {0x40: 1200, 0x41: 0, 0x7F: 1}        # 0x7F: a made-up protection flag

def open_device(caller, sddl_admins_only):
    if sddl_admins_only and caller != "admin":
        return None                              # I/O manager denies the open
    return {"caller": caller, "granted": {"read", "write"} if caller == "admin" else {"read"}}

def set_reg_v1(handle, reg, value):              # IOCTL declared FILE_ANY_ACCESS
    kernel[reg] = value                          # no range check at all
    return "ok"

def set_reg_v2(handle, reg, value):              # IOCTL declared FILE_WRITE_DATA
    if "write" not in handle["granted"]:
        return "STATUS_ACCESS_DENIED"            # I/O manager check
    if reg != FAN_REG or not 0 <= value <= 3000:
        return "STATUS_INVALID_PARAMETER"        # handler constrains its input
    kernel[reg] = value
    return "ok"

h = open_device("user", sddl_admins_only=False)
print("v1 user writes 0x7F:", set_reg_v1(h, 0x7F, 0), kernel[0x7F])
kernel[0x7F] = 1
print("v2 user open:", open_device("user", sddl_admins_only=True))
h = open_device("admin", sddl_admins_only=True)
print("v2 admin writes 0x7F:", set_reg_v2(h, 0x7F, 0), kernel[0x7F])
print("v2 admin sets fan:", set_reg_v2(h, FAN_REG, 1800), kernel[FAN_REG])

# Output:
# v1 user writes 0x7F: ok 0
# v2 user open: None
# v2 admin writes 0x7F: STATUS_INVALID_PARAMETER 1
# v2 admin sets fan: ok 1800
```
*A runnable simulation of the two versions. The 'kernel' is a Python dict and the register numbers are made up; the point is which checks stop which caller.*

> **key:** Access control decides *who* may ask; constraints decide *what* can be asked. An admin-only device still makes a perfect BYOVD tool if its handler writes any register or any address. A driver is safe to leave on a machine only when even an administrator cannot use it to do more than its job.

**Quiz:** A vendor fixes a driver by changing the device ACL to SYSTEM and Administrators only, but keeps the IOCTL that copies memory between caller-supplied addresses. Is the driver still useful for BYOVD?
A. No, because standard users can no longer open it
B. Yes, because a BYOVD attacker is already an administrator and the unconstrained copy is still there
C. No, because FILE_DEVICE_SECURE_OPEN blocks memory copies
D. Yes, but only if memory integrity is off

*Answer:* B. Yes, because a BYOVD attacker is already an administrator and the unconstrained copy is still there. BYOVD starts with admin rights, so an admin-only ACL does not stop it. Only removing or constraining the dangerous operation does. That is why Microsoft's best practices require constraining source and destination to expected ranges, and why WHCP requires new submissions to follow them.

**Quiz:** Without FILE_DEVICE_SECURE_OPEN, what happens when a caller opens a name under the device, such as a path below the device name?
A. The open always fails
B. The device ACL is not checked for that open; security for names in the device's namespace is left to the driver
C. Windows applies the ACL of the parent directory
D. The open is converted to a read-only handle

*Answer:* B. The device ACL is not checked for that open; security for names in the device's namespace is left to the driver. Microsoft's page on device namespace access says that by default, security checks for file opens within the device's namespace are left entirely to the driver and the device object ACL is not checked. Setting FILE_DEVICE_SECURE_OPEN applies the device's security descriptor to all of them.

## Lesson 7: Buffers, double fetches and Microsoft's driver security checklist

**Plain idea.** Even a driver with a narrow, well-protected interface can be broken by the *data* it receives. Tiny example: a logging IOCTL accepts a message and its length. If the driver checks the length, then reads it again from user memory to do the copy, another thread of the same caller can change the number in between. You met this pattern as TOCTOU (time of check to time of use) in *OS security, privilege and isolation*, and the overflow it leads to in *Memory safety bugs*. In a driver, the overflow happens in the kernel.

Microsoft's rules for IOCTL buffers, from *Security Issues for I/O Control Codes* and the checklist:
- check `InputBufferLength` and `OutputBufferLength` before touching the system buffer;
- zero driver-allocated output buffers, and report the real output length, or kernel memory leaks back to the caller (the checklist's example: returning 4K when only 200 bytes were written);
- prefer `METHOD_BUFFERED`; avoid `METHOD_NEITHER`, and when you must use it, call `ProbeForRead` or `ProbeForWrite` and wrap every access in an exception handler;
- "copy any parameters that need to be validated from the user data buffer to memory that is solely accessible from kernel mode ... Then ... validate and then operate on the data".

**Animation: A double fetch: the length changes between check and use**
1. The driver receives a raw user pointer (METHOD_NEITHER) and probes it. Probing checks the address range is user memory; it does not freeze the contents.
2. Fetch 1: the driver reads Len from user memory and checks it. 40 is less than 64, so the check passes.
3. Meanwhile a second thread of the same caller writes 4000 into Len. User memory is still the caller's to change.
4. Fetch 2: the copy reads Len again and copies 4000 bytes into a 64-byte stack buffer: a kernel stack overflow (Memory safety bugs).
5. The fix reads Len once into a kernel variable, checks that copy and uses that copy. Thread 2 can change user memory all it likes; the driver never looks again.

**Microsoft's driver security checklist**, the headline items:
1. Confirm a kernel driver is required; a service or app is lower risk.
2. Use the driver frameworks (KMDF, the Kernel-Mode Driver Framework); outside the checklist, Microsoft's [windows-drivers-rs](https://github.com/microsoft/windows-drivers-rs) project lets you write such drivers in Rust.
3. Manage access control (SDDL, `IoCreateDeviceSecure`).
4. Restrict **software-only drivers** to the hardware they serve. Microsoft's own example is an OEM overclocking utility, which should check for its hardware, for example in the SMBIOS (System Management BIOS) table, "before enabling any capabilities".
5. Follow secure coding: buffers, TOCTOU, constrained MSR access, NX (non-executable) pool memory.
6. Write HVCI-compatible code (no writable and executable sections).
7. to 10. Secure installation, technology guidance, SAL (source code annotation language) and peer review.
11. to 15. Threat modelling, CodeQL, Driver Verifier, HLK tests, BinSkim (Microsoft's checker for binary security settings) and SignTool.
16. to 19. Never production-sign test code, ship through the portal, know the Vulnerable and Malicious Driver Reporting Center, keep learning.

**Animation: POPKORN: what an automated driver scan found (ACSAC 2022)**
1. The researchers ran their tool, which combines taint analysis with targeted symbolic execution, on 212 unique signed Windows kernel drivers.
2. It reported 38 high-impact bugs across 27 unique drivers, and manual verification found no false positives.
3. 31 of the bugs were previously unknown and could potentially allow elevation of privilege. Signed drivers with such bugs are the raw material of BYOVD.

The numbers come from the [POPKORN abstract](https://acsac.org/2022/program/final/s91.html) by Rajat Gupta, Lukas Dresel, Noah Spahn, Giovanni Vigna, Christopher Kruegel and Taesoo Kim (Georgia Tech and UC Santa Barbara). Their framing matches this course: vendors write a large share of Windows drivers, "Microsoft relies on these vendors to handle all aspects of driver security", and testing drivers is hard without source code or the physical device.

For a vendor, the practical tools are the ones in the checklist: [CodeQL](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/static-tools-and-codeql) to find bug patterns in source (the Windows Hardware Compatibility Program runs it as the Static Tools Logo test, and a kernel driver with Must-Fix findings fails), and [Driver Verifier](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/driver-verifier), which monitors kernel-mode and graphics drivers in real time and "detects illegal function calls and problematic actions that could destabilize your system".

> **tip:** Reviewing a driver? Start with three questions: Who can open the device (its SDDL)? Which IOCTLs accept FILE_ANY_ACCESS? Does any handler let the caller choose an address, a register, a port or a process? A yes to the last question is a finding even if the answer to the first is "admins only".

**Quiz:** A driver probes a METHOD_NEITHER buffer with ProbeForRead, checks a length field in it, then copies using that field. Why is ProbeForRead not enough?
A. ProbeForRead only works for METHOD_BUFFERED
B. ProbeForRead must be called after the copy
C. ProbeForRead locks the buffer, which causes a deadlock
D. ProbeForRead checks the address range once; the caller can still change the buffer's contents after the check, so the length must be copied into kernel memory first

*Answer:* D. ProbeForRead checks the address range once; the caller can still change the buffer's contents after the check, so the length must be copied into kernel memory first. Probing validates that the range is user memory with the right access; it does not freeze the data. A second thread can change the length between check and use. Copying the parameter into kernel-only memory, then validating and using that copy, removes the race.

**Quiz:** Which checklist item most directly reduces the chance that an overclocking utility's driver becomes a BYOVD tool on PCs from other manufacturers?
A. Restrict software-only drivers to the hardware they serve, for example by checking SMBIOS before enabling capabilities
B. Add SAL annotations
C. Use NonPagedPoolNx for allocations
D. Run BinSkim before release

*Answer:* A. Restrict software-only drivers to the hardware they serve, for example by checking SMBIOS before enabling capabilities. Software-only drivers can be loaded on any PC, which is what makes them portable attack tools. Microsoft's checklist says they must verify they run on the intended hardware, using a unique PnP (Plug and Play) ID or an SMBIOS check. The other items improve quality but do not limit where the driver works.

## Lesson 8: Case files: BlackByte and Lazarus bring their own drivers

**Plain idea.** Two public cases from 2021 and 2022 show the same pattern from different attackers: a criminal ransomware group and a state-linked espionage group each brought a legitimately signed hardware-utility driver to switch off security tools. We study them as advisories and write-ups describe them: the bug class, the timeline, the patch and what defenders could have seen. Neither case needs exploitation details to teach the defence.

**Case 1: Lazarus and a Dell firmware-update driver (2021).** ESET, a Slovak security company, [reported](https://www.welivesecurity.com/2022/09/30/amazon-themed-campaigns-lazarus-netherlands-belgium/) on 30 September 2022 that the Lazarus group (also known as HIDDEN COBRA, active since at least 2009) attacked an employee of an aerospace company in the Netherlands and a political journalist in Belgium in autumn 2021. Both received Amazon-themed documents posing as job offers, one through LinkedIn Messaging and one by email; the goal was data theft.

On the Dutch victim's machine the attackers used a tool whose internal name ESET found to be **FudModule**, which abused **CVE-2021-21551** in `dbutil_2_3.sys`, a Dell driver shipped with BIOS and firmware update utilities. ESET says the tool, through the bug, switched off seven mechanisms Windows offers to monitor its activity, and so "disables the monitoring of all security solutions on compromised machines". ESET calls it the "first ever recorded abuse of this vulnerability in the wild".

Dell's advisory DSA-2021-088 (4 May 2021) describes "an insufficient access control vulnerability" that "may lead to escalation of privileges, denial of service, or information disclosure", needing local authenticated access. CISA added it to its [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) on 31 March 2022, classed as CWE-782, the exposed-IOCTL weakness from lesson 5.

**Case 2: BlackByte and an overclocking driver (2022).** Andreas Klopsch, a threat researcher at Sophos (a British security company), reported in October 2022 that the BlackByte ransomware dropped `RTCore64.sys`, a driver of MSI Afterburner 4.6.2.15658 (a graphics-card overclocking utility from MSI, Micro-Star International), vulnerable as **CVE-2019-16098** ([NVD entry](https://nvd.nist.gov/vuln/detail/CVE-2019-16098)). In that Sophos write-up, *Remove All The Callbacks*, BlackByte used the driver to remove the kernel callbacks that security products register (the notification routines from the *Where a sensor sits* lesson of the EDR course) for any driver on its list of more than 1,000 that security products rely on. The same write-up reports that it also switched off the Microsoft-Windows-Threat-Intelligence ETW provider.

Sophos's advice was defensive and generic: find out which legitimate drivers attackers are currently exploiting and block them, "always keep track of the drivers installed on your systems", and keep systems updated. Microsoft's memory integrity page now notes that the blocklist "can help disrupt techniques used by ransomware such as BlackByte 2.0 when the abused driver is included on the blocklist".

**Animation: From vendor fix to attacks to defender intelligence, 2021 to 2022**
1. Months counted from January 2021. CVE-2019-16098 had been public since 2019. Dell publishes DSA-2021-088 and a removal utility in May 2021.
2. Autumn 2021: Lazarus uses the Dell driver against targets in the Netherlands and Belgium. A patch existed, but nothing stopped the attacker from bringing the old, still validly signed file.
3. 31 March 2022: CISA adds CVE-2021-21551 to the Known Exploited Vulnerabilities catalog, a signal defenders can automate on.
4. September and October 2022: ESET publishes the Lazarus case and Sophos the BlackByte case. Public detail on the Lazarus attacks arrives about a year after they happened.

**What would have stopped each, step by step.**
- **Patching was not enough.** Dell fixed its products, but BYOVD attackers bring the *old* file. Dell's own remediation therefore also says to apply Microsoft's recommended driver block rules to stop reinstallation.
- **Block the file at load time.** A blocklist or App Control deny rule covering the vulnerable versions refuses the load even though the signature is valid (lessons 10 and 11). Memory integrity enforces Microsoft's list automatically.
- **Block the write.** The ASR rule *Block abuse of exploited vulnerable signed drivers* stops an app writing a known vulnerable driver to disk (recall *How EDR works*).
- **Detect.** A hardware-utility driver appearing on a machine that does not have that hardware, loaded from a user folder, with a new kernel driver service, is visible in Sysmon event 6 and System event 7045 (lesson 14).

> **warn:** The BYOVD timeline runs backwards from what patch management expects: the vendor's fix comes first and the attacks come later. A patch protects machines that run the vendor's software; it does nothing against an attacker who brings the vulnerable version. Only deny rules, by hash or by signer and version, close that gap.

**Quiz:** Dell released fixed versions of its driver in May 2021. Why could Lazarus still abuse CVE-2021-21551 that autumn on a machine that may never have run Dell software?
A. Because the fix was not signed
B. Because Dell's fix only applied to Windows 7
C. Because the attackers brought the old, validly signed vulnerable driver themselves, and nothing on the machine denied that file
D. Because CISA had not yet listed the CVE

*Answer:* C. Because the attackers brought the old, validly signed vulnerable driver themselves, and nothing on the machine denied that file. BYOVD does not depend on the victim having the vulnerable software installed. The attacker drops the old file. A patch changes the vendor's software on machines that run it; a deny rule is needed to stop the old file loading anywhere.

**Quiz:** Sophos reported that BlackByte removed kernel callbacks registered by security products. Which telemetry source is weakest for detecting what happens next?
A. A network sensor outside the host
B. The EDR sensor's own kernel callbacks on that host
C. Event 7045 recording the new driver service before the callbacks were removed
D. A cloud console alert that the sensor stopped reporting

*Answer:* B. The EDR sensor's own kernel callbacks on that host. Once callbacks are removed, the sensor on that host stops receiving process, thread and image-load notifications, so it is the least reliable witness of later activity. Events written before the tampering, sensor health monitoring and off-host telemetry remain useful.

## Lesson 9: When the signing pipeline is the target: ADV220005

**Plain idea.** BYOVD abuses honest drivers with bugs. The 2022 case in this lesson is different: attackers got *their own malicious drivers* signed by Microsoft. If the signing service will sign your file, a signature tells defenders very little about intent. Tiny example: a Sysmon filter that ignores drivers "signed by Microsoft" would ignore these too.

Microsoft's advisory [ADV220005](https://msrc.microsoft.com/update-guide/vulnerability/ADV220005), *Guidance on Microsoft Signed Drivers Being Used Maliciously*, published 13 December 2022, says:
- "drivers certified by Microsoft's Windows Hardware Developer Program were being used maliciously in post-exploitation activity", and "the attacker had already gained administrative privileges on compromised systems prior to use of the drivers";
- SentinelOne, Mandiant and Sophos (three security companies) notified Microsoft on 19 October 2022;
- "several developer accounts for the Microsoft Partner Center were engaged in submitting malicious drivers to obtain a Microsoft signature"; a new submission attempt on 29 September 2022 led to the sellers' accounts being suspended in early October;
- Microsoft's threat intelligence centre (MSTIC) assessed the drivers were "likely used to facilitate post-exploitation intrusion activity such as the deployment of ransomware".

**Animation: ADV220005: from abused developer accounts to revocation**
1. Several Partner Center developer accounts submit malicious drivers and obtain Microsoft signatures, the same signatures honest vendors get.
2. On hosts where the attackers are already admin, the signed drivers load and are used after the break-in, for example before ransomware.
3. 29 September 2022: another malicious submission is caught, and the sellers' accounts are suspended in early October.
4. 19 October 2022: SentinelOne, Mandiant and Sophos report the activity to Microsoft, which investigates.
5. 13 December 2022: Windows updates revoke the certificate for the affected files, Defender adds detections, and the recommended blocklist is updated.

**Microsoft's response, from the advisory.** It released Windows security updates "revoking the certificate for impacted files", suspended the partners' seller accounts, and added blocking detections in Microsoft Defender (version 1.377.987.0 and newer) "to help protect customers from legitimately signed drivers that have been used maliciously in post-exploit activity". Updates were also made to the recommended driver blocklist, and "enabling Hypervisor-protected Code Integrity (HVCI) will automatically enforce the policy without needing to deploy the policy."

**Compare with AuKill** (from *How EDR works*): there the driver was a genuine, old Microsoft-signed Process Explorer driver abused for its features; here the drivers were malicious from the start. Both show that "signed by Microsoft" is a statement about the signing pipeline, not about the code.

**Defender takeaways.** Treat signer names as metadata, not trust. Allow by inventory (hashes or exact signer, file name and version of drivers you actually run). Alert on CodeIntegrity revocation events (3033, 3036, 3112). Keep Defender and the blocklist current, because the response arrived as signatures, revocations and blocklist entries.

```
# Two ways to cut driver-load noise, tested on made-up loads.
loads = [
    {"name": "storport.sys", "signer": "Microsoft Windows", "sha256": "A1"},
    {"name": "netx.sys",     "signer": "Contoso HW",        "sha256": "B2"},
    {"name": "evil.sys",     "signer": "Microsoft HW Signing (toy)", "sha256": "C3"},
    {"name": "oldview.sys",  "signer": "Microsoft Corporation", "sha256": "D4"},
]
KNOWN_GOOD = {"A1", "B2"}            # hashes of drivers this fleet really runs
REVOKED_OR_BAD = {"C3", "D4"}        # from advisories and the blocklist

def keep_by_signer(e):               # like 'exclude if signature contains microsoft'
    return "microsoft" not in e["signer"].lower()

def keep_by_hash(e):                 # log everything not already known good
    return e["sha256"] not in KNOWN_GOOD

for rule in (keep_by_signer, keep_by_hash):
    logged = [e["name"] for e in loads if rule(e)]
    missed = [e["name"] for e in loads if e["sha256"] in REVOKED_OR_BAD and not rule(e)]
    print(f"{rule.__name__:15} logged={logged} missed_bad={missed}")

# Output:
# keep_by_signer  logged=['netx.sys'] missed_bad=['evil.sys', 'oldview.sys']
# keep_by_hash    logged=['evil.sys', 'oldview.sys'] missed_bad=[]
```
*Two noise filters for driver-load logging, tested on made-up events. Excluding by signer text, as in Sysmon's documented sample configuration, hides drivers that carry a Microsoft signature even when they are bad.*

> **key:** Every signature-based trust decision has an upstream: the people and processes that issue signatures. When that upstream is abused (stolen keys, fraudulent developer accounts), revocation, deny lists and inventory-based allowlists are what still work.

**Quiz:** According to ADV220005, what had the attackers already achieved before they used the Microsoft-signed malicious drivers?
A. Administrative privileges on the compromised systems
B. Compromise of Microsoft's signing keys
C. A kernel exploit in Windows itself
D. Nothing: the drivers were the initial access vector

*Answer:* A. Administrative privileges on the compromised systems. The advisory says the attacker had already gained administrative privileges before using the drivers, and that Microsoft found no compromise of its own systems: the activity was limited to abuse of several developer program accounts.

**Quiz:** Your Sysmon configuration excludes driver loads whose signature contains 'microsoft'. Which of these would you miss?
A. Only drivers signed by third-party vendors
B. Drivers whose signature status is Expired
C. Unsigned drivers
D. Malicious or vulnerable drivers carrying a Microsoft signature, such as the ADV220005 drivers or AuKill's old Process Explorer driver

*Answer:* D. Malicious or vulnerable drivers carrying a Microsoft signature, such as the ADV220005 drivers or AuKill's old Process Explorer driver. A signer-text exclusion trusts every file the signing pipeline produced. Both 2022 to 2023 cases involved Microsoft signatures. Excluding known-good hashes, or exact signer plus file name and version from your inventory, keeps the noise down without that blind spot.

## Lesson 10: The vulnerable driver blocklist: what it holds and how to deploy it

**Plain idea.** A blocklist is a list of specific signed files Windows should refuse even though their signatures are valid. Tiny example: ToyFan 1.0 to 1.4 had the SET_REG bug; 1.5 fixed it. A good rule refuses 1.0 to 1.4 by signer, file name and version, and lets 1.5 load. You met the blocklist briefly in *How EDR works*; here we open it up.

From the *Microsoft recommended driver block rules* page, the list targets non-Microsoft drivers with:
- "Known security vulnerabilities that an attacker could exploit to elevate privileges in the Windows kernel";
- "Malicious behaviors (malware) or certificates used to sign malware";
- "Behaviors that aren't malicious but circumvent the Windows Security Model".

How it reaches machines: since the Windows 11 2022 update it is on by default for all devices and can be switched in the Windows Security app; it is also enforced (except on Windows Server 2016) whenever memory integrity, Smart App Control or S mode (a locked-down Windows mode that runs only Microsoft Store apps) is on. Microsoft updates it quarterly and ships it in monthly Windows updates. Vendors and researchers submit drivers through the Microsoft Security Intelligence driver submission page.

**The honest limits**, in Microsoft's words: blocking drivers "can cause devices or software to malfunction, and in rare cases, lead to blue screen"; the list "isn't guaranteed to block every driver found to have vulnerabilities"; and the downloadable version "usually contains a more complete set of known vulnerable drivers than the version in the OS", because Microsoft holds some blocks back while vendors move users to fixed versions. Already-running drivers stay loaded until a reboot.

**Inside the policy file.** The download is an App Control policy named *Microsoft Windows Driver Policy*. In the copy downloaded for this course (November 2026, version 10.0.29545.0) it contained two *Allow All* rules (so it only denies), about 1,700 hash deny rules, 160 file-attribute rules and 218 signer rules. Two rule shapes matter:
- **Deny by hash**: up to four Authenticode hashes per file (SHA-1, SHA-256 and the SHA-1 and SHA-256 hashes of the first page), so it matches however Windows validates the file. In this copy about a third of the hash rules are page hashes; many files carry only the two full hashes.
- **Deny by signer + file attribute**: a signing certificate plus an original file name and a version range, for example from 0.0.0.0 up to the last vulnerable version, so fixed versions from the same vendor still load.

**Animation: A signer + name + version deny rule against ToyFan releases**
1. Six ToyFan releases, all signed by the same made-up Fabrikam certificate. Versions 1.0 to 1.4 have the SET_REG bug.
2. Rule: signer Fabrikam, OriginalFileName toyfan.sys, versions 0.0.0.0 to 1.4.0.65535. The vulnerable range is denied whatever its hash.
3. Version 1.5, the fix, is above the range and loads. A hash rule could not express that without listing every bad build.
4. Renaming 1.3 on disk to fan2.sys changes nothing: the rule reads OriginalFileName from the version resource inside the signed file, so it still matches.

```
# A made-up blocklist in the shape of Microsoft's driver policy:
# deny by hash, or deny by signer + original file name + version range.
import hashlib
def h(s): return hashlib.sha256(s.encode()).hexdigest()[:12]   # short fake hashes

DENY_HASH = {h("toyfan 1.0 build"): "ToyFan 1.0"}
DENY_ATTR = [{"signer": "Fabrikam Code Signing", "orig": "toyfan.sys",
              "min": (0, 0, 0, 0), "max": (1, 4, 0, 65535)}]

def ver(s): return tuple(int(x) for x in s.split("."))

def verdict(d):
    if d["hash"] in DENY_HASH:
        return "BLOCK hash"
    for r in DENY_ATTR:
        if (d["signer"] == r["signer"] and d["orig"].lower() == r["orig"]
                and r["min"] <= ver(d["ver"]) <= r["max"]):
            return "BLOCK signer+name+version"
    return "allow"

S = "Fabrikam Code Signing"
loads = [  # disk name, OriginalFileName from the signed version resource
 {"disk": "toyfan.sys", "orig": "toyfan.sys", "ver": "1.0.0.0", "signer": S, "hash": h("toyfan 1.0 build")},
 {"disk": "toyfan.sys", "orig": "ToyFan.sys", "ver": "1.3.2.7", "signer": S, "hash": h("toyfan 1.3 build")},
 {"disk": "fan2.sys",   "orig": "toyfan.sys", "ver": "1.3.2.7", "signer": S, "hash": h("toyfan 1.3 build")},
 {"disk": "toyfan.sys", "orig": "toyfan.sys", "ver": "1.5.0.0", "signer": S, "hash": h("toyfan 1.5 fixed")},
]
for d in loads:
    print(f'{d["disk"]:11} {d["ver"]:8} {d["hash"]}  {verdict(d)}')
```
*A made-up blocklist with both rule shapes. The hashes are short fakes made from strings; real rules use full Authenticode hashes.*

```
toyfan.sys  1.0.0.0  fd5cf5bd76af  BLOCK hash
toyfan.sys  1.3.2.7  e51cdce06dde  BLOCK signer+name+version
fan2.sys    1.3.2.7  e51cdce06dde  BLOCK signer+name+version
toyfan.sys  1.5.0.0  d573d7412f85  allow
```
*Output of the script above (run with Python 3).*

**Deploying the fuller list** (Microsoft's steps): download the App Control policy refresh tool and the blocklist binaries; pick the *audit* or *enforced* version and rename it `SiPolicy.p7b`; copy it to `%windir%\system32\CodeIntegrity`; run the refresh tool. Verify with a **3099** event in `CodeIntegrity/Operational` whose policy name and ID match the policy. Microsoft's advice is to validate in **audit mode** first and read the audit block events before enforcing, and, if you merge it into an allowlist policy, to remove its *Allow All* rules first.

Pair it with the ASR rule *Block abuse of exploited vulnerable signed drivers*: Microsoft's page says the ASR rule stops an app *writing* a vulnerable signed driver to disk but "doesn't block a driver already existing on the system from loading", which the blocklist does.

> **warn:** The blocklist uses **Authenticode** hashes, which skip the signature and checksum fields of the file. Sysmon, most EDRs and threat-intel feeds use **flat file** hashes (SHA-256 of every byte). The two do not match for the same signed driver. Build each list with the hash type its consumer computes; the community [LOLDrivers](https://www.loldrivers.io) list, broader than Microsoft's, publishes both.

**Quiz:** A deny rule in an App Control policy names a signer and OriginalFileName toyfan.sys with only MinimumFileVersion 1.4.0.0 set. According to Microsoft's rules page, which versions does it block?
A. Versions 1.4.0.0 and higher
B. Only version 1.4.0.0
C. Versions 1.4.0.0 and lower
D. All versions, because Deny ignores versions

*Answer:* C. Versions 1.4.0.0 and lower. Microsoft documents that for Deny rules with only MinimumFileVersion, files with a version less than or equal to it are blocked; for Allow rules it is the opposite. It is easy to get backwards, which is why the downloadable blocklist usually states both a minimum (0.0.0.0) and a maximum.

**Quiz:** After deploying the enforced blocklist with the refresh tool, a known vulnerable driver is still listed as running. What is the most likely reason?
A. The refresh tool failed silently
B. The blocklist only applies to new installations
C. Drivers that were already running stay loaded until the computer reboots
D. Memory integrity must be off for the blocklist to work

*Answer:* C. Drivers that were already running stay loaded until the computer reboots. Microsoft's page says running processes and drivers are not stopped when a new policy activates without a reboot. Check for the 3099 event to confirm the policy loaded, then reboot so the driver fails to load next time.

## Lesson 11: App Control driver policies: allow what you run, deny what you know

**Plain idea.** The blocklist says "never these". An allowlist says "only these". Tiny example: a fleet of 500 laptops loads about 150 different drivers. If a policy allows exactly those drivers by publisher, file name and minimum version, then an attacker's old overclocking driver fails to load even if nobody has ever reported it as vulnerable. That is the step from lesson 10's known-bad list to a known-good list.

From *How EDR works* you know **App Control for Business** (formerly WDAC, Windows Defender Application Control), its audit events 3076 and enforce events 3077, and rolling out in audit first. This lesson covers what is specific to drivers. A useful detail from Microsoft's rules page: "By default, only kernel-mode binaries are restricted"; option **0 Enabled:UMCI** (user-mode code integrity) adds programs and scripts. So a **driver-only policy** is a natural first project: it touches far fewer files than an application allowlist.

**Rule options that matter for drivers**:
- **2 Required:WHQL**: "requires that every driver is WHQL signed and removes legacy driver support". This alone rejects old cross-signed drivers.
- **3 Enabled:Audit Mode**: log what would be blocked; remove it to enforce.
- **10 Enabled:Boot Audit on Failure**: if a boot-critical driver fails under enforcement, the policy drops to audit so Windows still starts.

**File rule levels for kernel code**: **WHQL** (anything Microsoft signed through WHQL), **WHQLPublisher** (plus the vendor's certificate name), **WHQLFilePublisher** (plus original file name and a minimum version), and **Hash** as the fallback. **FilePath** rules "can't be used to allow kernel mode drivers".

**Precedence**: App Control "first processes all explicit deny rules ... Then, it processes any explicit allow rules", then managed installer and ISG (Intelligent Security Graph, Microsoft's cloud reputation service) if enabled. Microsoft recommends separate ALLOW and DENY policies where supported, such as your allowlist beside its blocklist.

**Animation: How a driver-only App Control policy decides**
1. A driver is about to load. The policy first looks for an explicit deny rule: a hash, or signer plus name plus version range.
2. ToyFan 1.3 matches the deny rule. Deny always wins, even though Fabrikam also appears in an allow rule. Enforced: block and log 3077.
3. netx.sys matches no deny rule, so the allow rules are checked: WHQLFilePublisher for Contoso, netx.sys, version 3.0 or higher. It loads.
4. An unlisted driver matches neither list. In an allowlist policy, no allow rule means no load. In audit mode it would load and log 3076 instead.

```
# Toy App Control driver policy: deny rules first, then allow rules,
# anything else is blocked. Audit mode logs 3076, enforce mode logs 3077.
POLICY = {
    "options": {"Required:WHQL"},
    "deny":  [lambda d: d["orig"] == "toyfan.sys" and d["ver"] <= (1, 4, 0, 65535)],
    "allow": [lambda d: d["whql"] and d["signer"] in {"Contoso HW", "Fabrikam Code Signing"}],
}

def evaluate(d, audit):
    if "Required:WHQL" in POLICY["options"] and not d["whql"]:
        hit = "not WHQL signed"
    elif any(rule(d) for rule in POLICY["deny"]):
        hit = "explicit deny"
    elif any(rule(d) for rule in POLICY["allow"]):
        return "load", None
    else:
        hit = "no allow rule"
    if audit:
        return "load", f"3076 audit: would block ({hit})"
    return "BLOCK", f"3077 enforced ({hit})"

drivers = [
    {"orig": "netx.sys",   "ver": (3, 1, 0, 0), "signer": "Contoso HW", "whql": True},
    {"orig": "toyfan.sys", "ver": (1, 3, 2, 7), "signer": "Fabrikam Code Signing", "whql": True},
    {"orig": "toyfan.sys", "ver": (1, 5, 0, 0), "signer": "Fabrikam Code Signing", "whql": True},
    {"orig": "oldtool.sys", "ver": (2, 0, 0, 0), "signer": "Tailspin", "whql": False},
]
for audit in (True, False):
    print("== audit mode" if audit else "== enforced")
    for d in drivers:
        action, event = evaluate(d, audit)
        print(f'  {d["orig"]:11} {action:5} {event or ""}')
```
*A toy driver policy with Required:WHQL, one deny rule and one allow rule, run in audit and then enforce mode. Simplified: Windows also logs related events, such as 3089 with signature details and 3082 for a non-WHQL driver in audit.*

```
== audit mode
  netx.sys    load  
  toyfan.sys  load  3076 audit: would block (explicit deny)
  toyfan.sys  load  
  oldtool.sys load  3076 audit: would block (not WHQL signed)
== enforced
  netx.sys    load  
  toyfan.sys  BLOCK 3077 enforced (explicit deny)
  toyfan.sys  load  
  oldtool.sys BLOCK 3077 enforced (not WHQL signed)
```
*Output of the script above (run with Python 3).*

```
<!-- Shape of a deny rule in an App Control policy (made-up values) -->
<FileRules>
  <FileAttrib ID="ID_FILEATTRIB_TOYFAN" FriendlyName="ToyFan vulnerable range"
              FileName="toyfan.sys" MinimumFileVersion="0.0.0.0"
              MaximumFileVersion="1.4.0.65535" />
</FileRules>
<Signers>
  <Signer ID="ID_SIGNER_FABRIKAM" Name="Fabrikam Code Signing CA">
    <CertRoot Type="TBS" Value="(hash of the issuing certificate)" />
    <FileAttribRef RuleID="ID_FILEATTRIB_TOYFAN" />
  </Signer>
</Signers>
<!-- Scenario 131 holds kernel-mode (driver) rules; Microsoft's blocklist puts its denied driver signers there -->
<SigningScenario Value="131" ID="ID_SIGNINGSCENARIO_DRIVERS">
  <ProductSigners>
    <DeniedSigners><DeniedSigner SignerId="ID_SIGNER_FABRIKAM" /></DeniedSigners>
  </ProductSigners>
</SigningScenario>
```
*This mirrors the shape of signer rules in Microsoft's downloadable blocklist, whose signing scenario 131 is named 'Signers of known vulnerable or malicious drivers'. All names and values here are made up.*

> **tip:** Build the driver allowlist from reality: scan a set of reference machines, generate WHQLFilePublisher rules with a hash fallback, deploy in audit, and read every 3076 for a few weeks. Each 3076 is either a driver you forgot (add it) or one you never wanted (investigate it).

**Quiz:** A driver-only policy (no Enabled:UMCI) is enforced. A user runs an unsigned script and an unsigned EXE. What happens?
A. Both are blocked, because App Control blocks all unsigned code
B. Neither is restricted by this policy, because without UMCI only kernel-mode binaries are checked
C. The EXE is blocked and the script runs
D. Both run but generate 3077 events

*Answer:* B. Neither is restricted by this policy, because without UMCI only kernel-mode binaries are checked. Microsoft's rule options table says policies restrict only kernel-mode binaries by default; option 0 Enabled:UMCI extends checks to user-mode executables and scripts. A driver-only policy is narrower but much easier to deploy.

**Quiz:** Your allowlist trusts Fabrikam drivers at WHQLPublisher level. Microsoft's blocklist, deployed as a second policy, denies Fabrikam toyfan.sys up to 1.4. Will ToyFan 1.3 load?
A. No, because a file must pass every active policy and explicit deny rules are processed first
B. Yes, because the allow rule names the publisher
C. Yes, because the blocklist contains Allow All rules
D. It depends on the order the policies were deployed

*Answer:* A. No, because a file must pass every active policy and explicit deny rules are processed first. With multiple policies, a file must be allowed by each of them. The blocklist policy denies ToyFan 1.3; its Allow All rules only mean it does not restrict anything else. Within any one policy, explicit deny rules take precedence over allow rules.

## Lesson 12: VBS and memory integrity: taking code checks out of the kernel

**Plain idea.** Every check so far runs in the kernel. But BYOVD gives an attacker kernel-level powers, and code in the kernel can, in principle, undo checks made by other code in the kernel. The fix is to move the most important checks somewhere the kernel cannot reach. Tiny example: a guard who works inside the building can be bribed by anyone who gets inside; a guard behind bulletproof glass, who controls the doors, cannot.

**VBS** (virtualization-based security) "uses hardware virtualization and the Windows hypervisor to create an isolated virtual environment that becomes the root of trust of the OS that assumes the kernel can be compromised." The **hypervisor** is the thin layer below the operating system that controls the CPU's virtualization features. It builds on **VSM** (Virtual Secure Mode), which splits the machine into **VTLs** (virtual trust levels): "VTL0 is the least privileged level", where the normal NT kernel, drivers and apps run, and VTL1 is more privileged; "currently, only two VTLs are implemented." Each VTL has its own memory access protections, managed by the hypervisor in a way "system level software running in the partition" cannot modify.

**Animation: VTL0, VTL1 and the hypervisor**
1. Without VBS, apps, the NT kernel and every driver share the kernel's power. A BYOVD driver sits at the same level as the code that checks drivers.
2. With VBS, the hypervisor runs below Windows and owns the second-level address translation (SLAT) tables that decide what physical memory each VTL may read, write or execute.
3. Memory integrity (HVCI) moves kernel-mode code integrity into VTL1. The NT kernel asks; VTL1 checks the signature and policy, then asks the hypervisor to make the pages executable.
4. A BYOVD driver in VTL0 can still write VTL0 data, but it cannot reach VTL1 memory or rewrite the hypervisor's page permissions. Its kernel power stops at the VTL line.

**What memory integrity enforces.** Microsoft: kernel memory pages "are only made executable after passing code integrity checks inside the secure runtime environment, and executable pages themselves are never writable. That way, even if there are vulnerabilities like a buffer overflow that allow malware to attempt to modify memory, executable code pages cannot be modified, and modified memory cannot be made executable." This is W^X (write xor execute) from *Exploit mitigations*, enforced by the hypervisor for the kernel. On supported versions it also enforces the vulnerable driver blocklist.

**Requirements and defaults.** VBS needs a 64-bit CPU with virtualization extensions and SLAT, an IOMMU (input-output memory management unit, which confines devices' direct memory access, or DMA), a TPM 2.0 (Trusted Platform Module, a key-storing chip) and Secure Boot (firmware runs only signed boot code). Memory integrity "works better" with Intel MBEC or AMD GMET; older CPUs emulate it more slowly. It is on by default on many new Windows 11 PCs; Windows Security warns when it is off.

**Animation: Kernel page permissions with memory integrity off, then on**
1. Four kernel pages: driver code (read and execute), driver data and a pool buffer (read and write), and a buffer an attacker filled with code.
2. Memory integrity off: kernel code holding BYOVD powers asks to make the attacker's buffer RWX. The kernel's own page tables allow it.
3. Memory integrity on: the same request is refused. Execute rights come only from VTL1 after a code integrity check, and never together with write.
4. Patching driver code is refused too: code pages stay RX. But data pages remain writable, which is the gap Kernel Data Protection (next lesson) narrows.

```
# Toy model of memory integrity: a "secure" checker (VTL1) owns the
# execute permission of kernel pages; the normal kernel (VTL0) cannot grant it.
pages = {"drv_code": "RX", "drv_data": "RW", "pool_buf": "RW"}
APPROVED = {"drv_code"}                    # passed the code integrity check

def vtl0_set(page, perm, hvci):
    if hvci and "X" in perm and (page not in APPROVED or "W" in perm):
        return f"{page}: refused {perm} (hypervisor keeps W^X, CI-approved only)"
    pages[page] = perm
    return f"{page}: now {perm}"

for hvci in (False, True):
    pages.update(drv_code="RX", drv_data="RW", pool_buf="RW")
    print("== memory integrity", "ON" if hvci else "OFF")
    print(" ", vtl0_set("pool_buf", "RWX", hvci))   # make injected bytes runnable
    print(" ", vtl0_set("drv_code", "RWX", hvci))   # patch existing code
    print(" ", vtl0_set("drv_data", "RW", hvci))    # ordinary data write: allowed

# Output:
# == memory integrity OFF
#   pool_buf: now RWX
#   drv_code: now RWX
#   drv_data: now RW
# == memory integrity ON
#   pool_buf: refused RWX (hypervisor keeps W^X, CI-approved only)
#   drv_code: refused RWX (hypervisor keeps W^X, CI-approved only)
#   drv_data: now RW
```
*A toy model of the W^X rule memory integrity enforces. Simplified: the real check happens in VTL1 and the hypervisor's SLAT tables, not in a Python dict.*

**Operating it.** Turn it on in Windows Security (Device security, Core isolation, Memory integrity), Intune, Group Policy (*Turn on Virtualization Based Security*) or the registry. Check it with `Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard`: a 2 in **SecurityServicesRunning** means memory integrity is running, and **VirtualizationBasedSecurityStatus** 2 means VBS is enabled and running. Two hardening switches: **UEFI lock** stops it being turned off remotely (you then need firmware access), and **Mandatory** makes the loader refuse to boot if the hypervisor or secure kernel fails to load.

The cost is compatibility: "Some applications and hardware device drivers may be incompatible with memory integrity," which "in rare cases may result in a boot failure". Pilot on test groups first.

> **warn:** Memory integrity protects kernel **code**, not kernel **data**. A BYOVD driver that lets a caller change kernel memory can still alter data structures in VTL0, such as callback registrations or policy variables, and memory integrity does not stop that. HVCI is necessary, not sufficient.

**Quiz:** With memory integrity on, an attacker uses a vulnerable driver's write IOCTL to copy code into a kernel pool buffer and then tries to run it. What stops them?
A. The driver's signature check
B. PatchGuard
C. Nothing: HVCI only protects user mode
D. The hypervisor refuses to make the page executable, because execute rights come only from VTL1 after a code integrity check

*Answer:* D. The hypervisor refuses to make the page executable, because execute rights come only from VTL1 after a code integrity check. Under memory integrity, kernel pages become executable only after passing code integrity checks in VTL1, and executable pages are never writable. Writing code into data memory does not make it runnable.

**Quiz:** Win32_DeviceGuard shows VirtualizationBasedSecurityStatus = 2 but SecurityServicesRunning does not contain 2. What is true?
A. Memory integrity is running but VBS is not
B. VBS is running but memory integrity is not
C. Both are running
D. Neither is enabled

*Answer:* B. VBS is running but memory integrity is not. VirtualizationBasedSecurityStatus 2 means VBS is enabled and running. SecurityServicesRunning lists the services in use, and the value 2 means memory integrity. VBS can run with other services (such as Credential Guard) without memory integrity.

## Lesson 13: Kernel Data Protection and PatchGuard: guarding data, catching patches

**Plain idea.** Memory integrity locks kernel code. Two more mechanisms address the rest. **Kernel Data Protection** (KDP) locks chosen *data* so even kernel code cannot change it. **Kernel Patch Protection** (KPP), informally called PatchGuard, *notices* when key kernel code or structures were changed and stops the machine. One prevents, the other detects after the fact. Tiny example: a variable that says "code integrity policy: enforce" is worth protecting with KDP; a modified system service table is the kind of change KPP reports.

**KDP.** Announced by Microsoft in July 2020 to address attackers who, after code integrity and Control Flow Guard, turn to data corruption, KDP lets a driver mark memory read-only for the whole OS using VBS. The WDK documents the static form, `MmProtectDriverSection`, which "read-only protects a section of a loaded driver by using the services provided by the Virtual Secure Mode (VSM)": it "protects the physical memory backing the driver's section using the SLAT table ... managed by the VSM. The protected memory will be made read-only for the entire Operating System," and "there is no way to remove the protection" unless the driver opted in to unloading. If VSM is off, the call fails with `STATUS_INVALID_DEVICE_STATE`. A dynamic form allocates read-only memory from a secure pool.

Microsoft's examples include code integrity policy state, protected so that a signed but vulnerable driver cannot change the policy and then load unsigned code.

**KPP (PatchGuard).** Scott Field, a Windows kernel security architect at Microsoft, described it in 2006: first supported on x64 editions of Windows Server 2003 SP1 and Windows XP Professional x64, it "monitors if key resources used by the kernel or kernel code itself has been modified. If the operating system detects an unauthorized patch of certain data structures or code it will initiate a shut down of the system." It applies to Microsoft products too: "No code is allowed to modify the kernel using unsupported patching techniques."

The shutdown appears as **bug check 0x109, CRITICAL_STRUCTURE_CORRUPTION**, whose fourth parameter names what changed: for example 0x1 *a function modification*, 0x2 *the interrupt dispatch table (IDT)*, 0x7 *a critical MSR modification*, 0xA *modification of a system service function*, 0x1C *driver object corruption*. Field was clear about the limit: KPP "does not prevent all viruses, rootkits, or other malware... It helps prevent one way to attack the system: patching kernel structures and code."

```
# Toy contrast: KDP prevents a write to protected data; a KPP-style check
# only notices a change later and stops the machine. (Simplified models.)
import hashlib
memory = {"ci_policy": b"enforce=1", "service_table": b"open,read,write"}
kdp_protected = {"ci_policy"}                       # made read-only via VTL1

def write(region, value):
    if region in kdp_protected:
        return f"write to {region}: blocked by the hypervisor (KDP)"
    memory[region] = value
    return f"write to {region}: succeeded"

def snapshot(region):
    return hashlib.sha256(memory[region]).hexdigest()[:8]

baseline = snapshot("service_table")              # taken when the system boots
print(write("ci_policy", b"enforce=0"))
print(write("service_table", b"open,HOOK,write"))           # a hook patched in
now = snapshot("service_table")
print("integrity check:", baseline, "vs", now)
if now != baseline:
    print("bug check 0x109 CRITICAL_STRUCTURE_CORRUPTION (machine stops)")

# Output:
# write to ci_policy: blocked by the hypervisor (KDP)
# write to service_table: succeeded
# integrity check: f54522f1 vs fb2af542
# bug check 0x109 CRITICAL_STRUCTURE_CORRUPTION (machine stops)
```
*A toy contrast between prevention (KDP) and after-the-fact detection (a KPP-style check). Simplified: the real mechanisms work very differently inside; only the outcomes are modelled.*

**Animation: Which defence covers which BYOVD step (simplified)**
1. Rows are defences, columns are attacker steps. 1 means the defence prevents the step, 0.5 means it detects it or covers it only partly, 0 means it does not apply. A summary judgement from this course's sources.
2. No single row is full. The ASR rule and the blocklist only know listed drivers; an inventory allowlist also stops unlisted ones at load time.
3. Once a driver is loaded, HVCI protects code, KDP protects chosen data, and PatchGuard can only catch some changes afterwards. Ordinary kernel data stays exposed.
4. Detection touches the early steps and is what tells you an attack happened at all. Layer prevention at the load step, because after it the options narrow quickly.

> **warn:** Misconception: "PatchGuard makes kernel tampering impossible." Microsoft's own description is narrower: it detects certain modifications and shuts the system down, and it does not prevent all malware. In the BlackByte case, Sophos reported that security callbacks were removed regardless. Treat KPP as a tripwire, not a wall.

**Quiz:** A security vendor's driver keeps its configuration in a data section and wants even a compromised kernel to be unable to change it after start-up. Which mechanism fits?
A. PatchGuard
B. An App Control deny rule
C. Kernel Data Protection with MmProtectDriverSection
D. The ASR rule for vulnerable drivers

*Answer:* C. Kernel Data Protection with MmProtectDriverSection. MmProtectDriverSection makes a driver's data section read-only for the whole OS through VSM and SLAT, and the protection cannot be removed. PatchGuard only detects changes to certain structures and does not protect a vendor's own data.

**Quiz:** A server crashes with bug check 0x109 and parameter 4 equal to 0xA. What does Microsoft's documentation say happened?
A. Modification of a system service function was detected
B. A driver read memory out of bounds
C. The vulnerable driver blocklist blocked a driver
D. Memory integrity found an incompatible driver

*Answer:* A. Modification of a system service function was detected. Bug check 0x109 means the kernel detected critical code or data corruption; parameter 4 value 0xA is 'Modification of a system service function'. Microsoft lists three general causes: a driver modifying kernel code or data, a breakpoint set without a debugger attached at boot, or hardware memory corruption.

## Lesson 14: Seeing driver loads: Sysmon 6, CodeIntegrity, 7045 and callbacks

**Plain idea.** Every BYOVD attack has to load a driver, and loading a driver is noisy if you are listening in the right places. Tiny example: one malicious load can leave a *service installed* record, a *driver loaded* record with hashes and signer, and, if a policy objected, a *blocked* or *would have blocked* record, all within a second.

The sources, from the prereq courses and Microsoft's documentation:
- **System event 7045**: a service was installed; for drivers the service type reads *kernel mode driver* (*Windows for security*).
- **Sysmon event 6, Driver loaded**: "information about a driver being loaded on the system. The configured hashes are provided as well as signature information. The signature is created asynchronously for performance reasons and indicates if the file was removed after loading." Fields include `ImageLoaded`, `Hashes`, `Signed`, `Signature` and `SignatureStatus`. Hashes can be SHA1 (the default), MD5, SHA256 or IMPHASH.
- **CodeIntegrity/Operational** (an ETW channel, like every modern event log): 3001 an unsigned driver tried to load, 3004 an invalid signature (for example not WHQL where WHQL is required), 3033, 3036 and 3112 for revocations, 3076 and 3077 for policy audit and block, 3089 with signature details, 3099 for a policy load, 3111 for a file that did not meet the HVCI policy.

**Animation: One driver load and the records it leaves**
1. An admin (or attacker) creates a kernel driver service. The Service Control Manager records System event 7045 with the service type 'kernel mode driver'.
2. Starting the service asks the kernel to load the .sys file. Code integrity checks signature and policy first.
3. If a policy objects, CodeIntegrity logs 3077 (enforced block) or 3076 (audit), each with a 3089 holding signature details, and the load fails or goes ahead.
4. If it loads, the kernel runs image-load notify routines. For a driver, the routine's ProcessId is zero. Sysmon's driver turns this into event 6.

**What to look for in each record.**
- **Where it was loaded from.** Drivers normally live under `System32\drivers` or the driver store. A driver loaded from a user profile, `Temp` or `ProgramData` is unusual.
- **Who signed it, and is the signature still good?** `SignatureStatus` other than *Valid* (for example *Expired* or *Revoked*) deserves a look, but remember from lesson 9 that a valid Microsoft signature is no proof of innocence.
- **Is it in your inventory?** A hardware-utility driver on a machine without that hardware is a strong signal.
- **Is its hash known bad?** Match Sysmon's flat-file hashes against intelligence that uses flat-file hashes, not against the Authenticode hashes in App Control policies (lesson 10).
- **What happened around it?** A new 7045, a 3077 a second earlier for a *different* driver (the attacker trying again), and a sensor that stops reporting minutes later tell a story no single event tells.

EDR sensors see the same moment through the image-load notify routine from *How EDR works*: Microsoft documents that its `ProcessId` "is zero if the newly loaded image is a driver."

```
# Triage synthetic Sysmon event 6 (driver loaded) records.
import xml.etree.ElementTree as ET
EV = """<Events>
<Event><EventData><Data Name="ImageLoaded">C:\\Windows\\System32\\drivers\\netx.sys</Data>
<Data Name="Hashes">SHA1=C3,SHA256=AA11</Data><Data Name="Signature">Contoso HW</Data>
<Data Name="SignatureStatus">Valid</Data></EventData></Event>
<Event><EventData><Data Name="ImageLoaded">C:\\Users\\kim\\AppData\\Local\\Temp\\fan2.sys</Data>
<Data Name="Hashes">SHA1=D4,SHA256=BB22</Data><Data Name="Signature">Fabrikam Code Signing</Data>
<Data Name="SignatureStatus">Valid</Data></EventData></Event>
</Events>"""
KNOWN_BAD_SHA256 = {"BB22"}       # flat-file hashes, made up
INVENTORY = {"netx.sys"}          # drivers this fleet is expected to load

for ev in ET.fromstring(EV).iter("Event"):
    f = {d.get("Name"): d.text for d in ev.iter("Data")}
    sha = dict(x.split("=") for x in f["Hashes"].split(","))["SHA256"]
    path = f["ImageLoaded"].lower(); name = path.split("\\")[-1]
    why = []
    if sha in KNOWN_BAD_SHA256: why.append("hash on blocklist")
    if f["SignatureStatus"] != "Valid": why.append("signature not valid")
    if "\\temp\\" in path or "\\users\\" in path: why.append("user-writable path")
    if name not in INVENTORY: why.append("not in inventory")
    print(name, "|", f["Signature"], "|", ", ".join(why) or "expected")
```
*Triage synthetic Sysmon event 6 records with four checks: known-bad hash, signature status, user-writable path and inventory. Every value is made up.*

```
netx.sys | Contoso HW | expected
fan2.sys | Fabrikam Code Signing | hash on blocklist, user-writable path, not in inventory
```
*Output of the script above (run with Python 3).*

> **warn:** Sysmon's documented sample configuration excludes driver loads whose signature contains 'microsoft' or 'windows'. It keeps the log small and, as lesson 9 showed, hides Microsoft-signed abuse. Exclude by known-good hash or exact inventory instead, and test your filter against the cases in this course.

**Quiz:** A Sysmon event 6 shows SignatureStatus 'Valid' for a driver loaded from a user's Temp folder, and the host has no matching hardware. Which reading is best?
A. Suspicious: valid signatures are exactly what BYOVD drivers carry, and the path and missing hardware are anomalies
B. Benign, because the signature is valid
C. A Sysmon bug, because drivers cannot load from Temp
D. Benign, because Sysmon would mark a vulnerable driver as Revoked

*Answer:* A. Suspicious: valid signatures are exactly what BYOVD drivers carry, and the path and missing hardware are anomalies. BYOVD relies on valid signatures, so the signature status alone clears nothing. Drivers can load from any path an admin chooses. Sysmon reports signature validity, not vulnerability, so a vulnerable driver shows as Valid unless its certificate was revoked.

**Quiz:** You want to correlate a CodeIntegrity 3077 block event with the signature details of the blocked file. What links them?
A. The process ID
B. The file's flat SHA-256 hash
C. The event record number plus one
D. The Correlation ActivityID in the System portion of the events

*Answer:* D. The Correlation ActivityID in the System portion of the events. Microsoft documents that 3089 signature events are correlated with 3004, 3033, 3034, 3076 and 3077 events and can be matched using the Correlation ActivityID in the System portion of the event. One 3089 is written for each signature on the file.

## Lesson 15: Detection as code for drivers: Sigma rules, tests and conversion

**Plain idea.** From *Logging and detection engineering* you know **Sigma**: one YAML rule format that tools convert into each SIEM's query language. Driver loads fit it well. Sigma's Windows log sources include the category `driver_load` (Sysmon event 6 and equivalent EDR data) and the service `codeintegrity-operational`. The public SigmaHQ rule set already has rules for both: for example *Driver Load From A Temporary Directory* (Florian Roth of Nextron Systems, 2017, level high, with the honest note that there is "a relevant set of false positives depending on applications in the environment"), and *CodeIntegrity - Blocked Image/Driver Load For Policy Violation* matching event 3077.

Here we write a rule, convert it with **pySigma**, the Python library behind Sigma's converters, and measure how noisy each idea is on a synthetic fleet.

```
# Convert a driver-load Sigma rule to a Splunk search with pySigma.
from sigma.collection import SigmaCollection
from sigma.backends.splunk import SplunkBackend
from sigma.pipelines.sysmon import sysmon_pipeline
from sigma.pipelines.splunk import splunk_windows_pipeline

RULE = r"""
title: Driver Loaded From A User-Writable Folder Or Without A Valid Signature
id: 6f1d2c1e-0000-4000-8000-000000000001
status: experimental
logsource:
    product: windows
    category: driver_load
detection:
    user_path:
        ImageLoaded|contains:
            - '\Users\'
            - '\Temp\'
    valid_sig:
        SignatureStatus: 'Valid'
    condition: user_path or not valid_sig
falsepositives:
    - Driver installers that unpack to a temporary folder
level: high
"""
pipeline = sysmon_pipeline() + splunk_windows_pipeline()
backend = SplunkBackend(processing_pipeline=pipeline)
print(backend.convert(SigmaCollection.from_yaml(RULE))[0])
```
*A driver-load rule converted to Splunk SPL with pySigma 2.1.1, the Splunk backend and the Sysmon pipeline, installed in a virtual environment. The output is the real converter output.*

```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=6 (ImageLoaded IN ("*\\Users\\*", "*\\Temp\\*") OR NOT SignatureStatus="Valid")
```
*Output of the script above (run with Python 3).*

```
title: CodeIntegrity Blocked Or Revoked Driver
logsource:
    product: windows
    service: codeintegrity-operational
detection:
    selection:
        EventID:
            - 3077   # blocked by an enforced App Control policy
            - 3033   # failed policy, often a revoked signature
            - 3036   # certificate revoked by the issuing authority
    condition: selection
level: high

# Converted with the same backend and the Splunk Windows pipeline:
# source="WinEventLog:Microsoft-Windows-CodeIntegrity/Operational" (EventCode IN (3077, 3033, 3036))
```
*A second rule on the CodeIntegrity log. The conversion line is the real output of pySigma for this rule (the id, status and author fields are omitted here for space).*

```
# Alert volume of four driver-load rules on a synthetic week (500 hosts).
import random
random.seed(7)
INVENTORY = {"netx.sys", "gpu.sys", "storport.sys", "wifi.sys", "vpn.sys"}
BLOCKLIST = {"fan2.sys"}                 # stands in for a hash list
loads = []
for host in range(500):
    for d in random.sample(sorted(INVENTORY), 4):           # normal boot loads
        loads.append({"name": d, "path": "system32", "status": "Valid"})
    if random.random() < 0.04:                              # vendor updater
        loads.append({"name": "vendorupd.sys", "path": "temp", "status": "Valid"})
    if random.random() < 0.10:                              # new webcam driver
        loads.append({"name": "newcam.sys", "path": "system32", "status": "Valid"})
loads.append({"name": "fan2.sys", "path": "temp", "status": "Valid", "bad": True})
loads.append({"name": "oldtool.sys", "path": "programdata", "status": "Expired", "bad": True})

rules = {
    "every driver load": lambda e: True,
    "not in inventory": lambda e: e["name"] not in INVENTORY,
    "user path or bad sig": lambda e: e["path"] != "system32" or e["status"] != "Valid",
    "hash on blocklist": lambda e: e["name"] in BLOCKLIST,
}
for name, rule in rules.items():
    hits = [e for e in loads if rule(e)]
    tp = sum(1 for e in hits if e.get("bad"))
    print(f"{name:21} alerts={len(hits):5}  true positives={tp}")
```
*How many alerts four rule ideas raise on a synthetic week of 500 hosts with two planted bad drivers. The fleet is random but seeded, so the numbers repeat.*

```
every driver load     alerts= 2085  true positives=2
not in inventory      alerts=   85  true positives=2
user path or bad sig  alerts=   24  true positives=2
hash on blocklist     alerts=    1  true positives=1
```
*Output of the script above (run with Python 3).*

**Animation: Precision and recall of four driver-load rules (synthetic week)**
1. Precision: the share of alerts that were real. Alerting on every driver load gives 2 true alerts out of 2085, about 0.1 percent: the base-rate trap from the logging course.
2. Recall: the share of bad loads caught. The hash rule is perfectly precise but caught only 1 of 2, because the second driver was not on the list yet.
3. So run more than one: a precise hash or blocklist rule that pages someone, and a broader path, signature and inventory rule that feeds a daily review queue.

**Testing and tuning, the detection-as-code way.**
- Keep synthetic events like the ones in this course as **test fixtures**: one that must fire (driver from `Temp`, *Expired* signature) and one that must not (an inventoried driver from `System32\drivers`).
- Put the **inventory** in a lookup table the rule joins against, not in the rule itself, so adding a new webcam driver is a data change.
- Map rules to ATT&CK: T1068 for BYOVD, and [T1685](https://attack.mitre.org/techniques/T1685/) *Disable or Modify Tools* for what usually follows.
- Expect hash lists to lag: in the synthetic week the second bad driver was not on the list yet. That is why the broader rule exists.

Sigma's rule format is documented at [sigmahq.io](https://sigmahq.io/docs/basics/rules.html) and pySigma at [its GitHub repository](https://github.com/SigmaHQ/pySigma).

> **key:** Driver detection works best in layers of precision: an exact-match rule (known-bad hashes, CodeIntegrity blocks and revocations) that pages, and an anomaly rule (unusual path, bad signature status, not in inventory) that someone reviews daily.

**Quiz:** The 'hash on blocklist' rule had 100 percent precision but missed one of the two bad drivers. What does that tell you?
A. The rule is broken and should be deleted
B. Exact-match rules only catch what is already known; they need a broader companion rule for new or unlisted drivers
C. Precision and recall always move together
D. The second driver must have been signed by Microsoft

*Answer:* B. Exact-match rules only catch what is already known; they need a broader companion rule for new or unlisted drivers. A list catches only listed items, so its recall depends on how current the list is. Pairing it with a broader anomaly rule (path, signature, inventory) trades precision for recall, and a review queue absorbs the extra alerts.

**Quiz:** Why convert Sigma rules with a pipeline such as the Sysmon pipeline rather than only a backend?
A. Pipelines make the rule run faster
B. Backends cannot handle the contains modifier
C. The pipeline maps the generic log source (category driver_load) to the concrete source and event ID, such as Sysmon's Operational log and EventCode 6
D. Pipelines encrypt the query

*Answer:* C. The pipeline maps the generic log source (category driver_load) to the concrete source and event ID, such as Sysmon's Operational log and EventCode 6. A Sigma rule says driver_load, which is generic. In the conversion above, the Sysmon pipeline turned driver_load into Sysmon event ID 6, and the Splunk Windows pipeline mapped that to the Sysmon Operational source and EventCode=6. Without the pipelines the query would search every source for those field names.

## Lesson 16: Responding to a BYOVD alert, and the cost of kernel code

**Plain idea.** A BYOVD alert means two things at once: someone has admin rights they should not have, and your sensor on that host may already be blind. Tiny example: at 10:05 a driver loads from `Temp`; at 10:05:30 the EDR heartbeat stops. Anything the sensor reports after that is suspect, so you act on the host from outside it.

A response plan, in the usual order of confirm, contain, scope, eradicate and recover:
1. **Confirm.** Get the driver's hashes (flat and, if you can, Authenticode), signer, version and original file name. Is it on Microsoft's blocklist, in the community LOLDrivers list, in CISA's KEV catalog, in vendor advisories?
2. **Contain from outside.** Use network isolation that does not depend on the possibly tampered sensor, for example switch or firewall controls, and disable the admin account that was used.
3. **Scope.** Search the SIEM for the same flat hash, the same service name and the same path pattern on every host. BYOVD is rarely the first step, so look for how admin rights were gained.
4. **Eradicate.** Remove the driver service and file, then **reboot**: a running driver stays loaded until restart, even after a blocklist update.
5. **Recover and harden.** Reset exposed credentials, confirm the sensor reports again, turn on what was missing (memory integrity, blocklist, ASR rule, App Control driver rules), and report a newly abused driver to its vendor and to Microsoft's driver submission page.

**Animation: A BYOVD incident on one host (synthetic)**
1. Minutes after 10:00. An admin shell runs an installer from Downloads, creates a driver service, and the first driver is blocked by policy (3077).
2. The attacker retries with a different driver at 10:05. It loads (Sysmon 6) and 26 seconds later the EDR sensor stops reporting.
3. The correlated score crosses the threshold. The responder isolates the host from the network side and disables the admin account used.
4. Scoping and eradication follow: fleet-wide hash search, service and file removal, reboot, then hardening. The clock for the rest of the fleet starts at the first 3077.

```
# Join synthetic events from three logs into one host timeline, then score it.
events = [
 ("10:02:11", "Security 4688",   "admin shell runs installer.exe from Downloads"),
 ("10:02:40", "System 7045",     "service 'fansvc' installed, type: kernel mode driver"),
 ("10:02:41", "CodeIntegrity 3077", "fan2.sys blocked: violated code integrity policy"),
 ("10:05:03", "System 7045",     "service 'fansvc2' installed, type: kernel mode driver"),
 ("10:05:04", "Sysmon 6",        "fan9.sys loaded from ...\\Temp\\, signer Tailspin"),
 ("10:05:30", "EDR heartbeat",   "sensor stopped reporting"),
]
SCORE = {"7045": 2, "3077": 3, "6": 2, "heartbeat": 5}
total = 0
for t, src, msg in sorted(events):
    pts = next((v for k, v in SCORE.items() if src.endswith(k)), 0)
    total += pts
    print(f"{t}  {src:19} +{pts}  {msg}")
print("score", total, "action:", "isolate host" if total >= 8 else "review")
```
*Joining synthetic events from three logs into one host timeline with a simple score. Real SOCs do this with correlation rules; the weights here are illustrative.*

```
10:02:11  Security 4688       +0  admin shell runs installer.exe from Downloads
10:02:40  System 7045         +2  service 'fansvc' installed, type: kernel mode driver
10:02:41  CodeIntegrity 3077  +3  fan2.sys blocked: violated code integrity policy
10:05:03  System 7045         +2  service 'fansvc2' installed, type: kernel mode driver
10:05:04  Sysmon 6            +2  fan9.sys loaded from ...\Temp\, signer Tailspin
10:05:30  EDR heartbeat       +5  sensor stopped reporting
score 14 action: isolate host
```
*Output of the script above (run with Python 3).*

**The cost of kernel code, for defenders too.** Every defence in this course runs in or next to the kernel, and the kernel punishes mistakes. Microsoft warns that blocking drivers can, rarely, cause a blue screen, and that memory integrity can make incompatible drivers fail at boot. The CrowdStrike outage of 19 July 2024 (*How EDR works*, and [CISA's alert](https://www.cisa.gov/news-events/alerts/2024/07/19/widespread-it-outage-due-crowdstrike-update)) showed a faulty content update, parsed by a security product's kernel component, taking machines down at scale. The lesson is the same on both sides: stage changes, start in audit, use canary groups, keep a recovery path (Windows RE, the Windows Recovery Environment, and access to firmware settings if you use UEFI lock).

And the first item of Microsoft's driver checklist applies to security tools as much as to fan utilities: confirm that a kernel driver is required at all. Microsoft's Windows Resiliency Initiative, from the EDR course, is moving antivirus and endpoint protection towards user mode for exactly this reason.

**Practise legally.** Work only on machines you own or are authorised to test.
- Read the IOCTL sample in Microsoft's [Windows-driver-samples](https://github.com/microsoft/Windows-driver-samples) repository: note which Access bits its control codes declare and how its device is secured, then write down how you would tighten it.
- In a Windows VM you own: turn on memory integrity, deploy the blocklist in audit mode, and read the CodeIntegrity log (3099, 3076); install Sysmon and watch event 6 for your own drivers.
- Write and test Sigma rules for `driver_load` and `codeintegrity-operational` with [pySigma](https://github.com/SigmaHQ/pySigma) and the synthetic events from this course.
- Blue-team investigation practice: [Blue Team Labs Online](https://blueteamlabs.online/); capture-the-flag practice: [CyLab Security Academy](https://cylabacademy.org/).

> **key:** BYOVD response starts from two assumptions: the attacker is already admin, and the host's sensor may be blind. Contain from outside the host, scope by hash and service name across the fleet, reboot to unload, and fix the gap that let the driver load.

**Quiz:** After removing a malicious driver's service and file, and updating the blocklist, why is a reboot part of eradication?
A. To rotate the BitLocker key
B. Because a driver that is already loaded stays in kernel memory until restart; removing the file and adding blocks does not unload it
C. Because Sysmon only logs after a reboot
D. Because the blocklist only works in Safe Mode

*Answer:* B. Because a driver that is already loaded stays in kernel memory until restart; removing the file and adding blocks does not unload it. Microsoft's blocklist page notes that already running drivers the policy would block keep running until the computer restarts. Deleting the file does not unmap the code from kernel memory either.

**Quiz:** Which containment step is most reliable when the alert says the EDR sensor on the host stopped reporting after a suspicious driver load?
A. Ask the EDR agent on the host to isolate it
B. Run a full antivirus scan on the host
C. Wait for the sensor to come back
D. Isolate the host with network controls outside it, such as the switch port or firewall, and disable the admin account used

*Answer:* D. Isolate the host with network controls outside it, such as the switch port or firewall, and disable the admin account used. If a BYOVD driver blinded the sensor, commands sent through that sensor may not work or may not be honest. Controls outside the host do not depend on its integrity, and disabling the compromised admin account cuts the attacker's access elsewhere.

## Sources

- [Microsoft: Microsoft recommended driver block rules](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules)
- [Microsoft: Driver Signing Policy](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/kernel-mode-code-signing-policy--windows-vista-and-later-)
- [Microsoft: Driver Signing Options (WHCP, attestation, test)](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/driver-signing-offerings)
- [Microsoft: Certificate deprecation for cross-signing](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/deprecation-of-software-publisher-certificates-and-commercial-release-certificates)
- [Microsoft Windows IT Pro Blog: Removing trust for the cross-signed driver program (2026)](https://techcommunity.microsoft.com/blog/windows-itpro-blog/advancing-windows-driver-security-removing-trust-for-the-cross-signed-driver-pro/4504818)
- [Microsoft Support: The Windows Driver Policy](https://support.microsoft.com/topic/ecd2a78c-750c-415d-93f2-e37302ce0443)
- [Microsoft: Enable memory integrity (HVCI)](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity)
- [Microsoft: Virtualization-based Security (VBS) requirements](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-vbs)
- [Microsoft Hyper-V TLFS: Virtual Secure Mode](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/tlfs/vsm)
- [Microsoft WDK: MmProtectDriverSection (Kernel Data Protection)](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-mmprotectdriversection)
- [Scott Field (Microsoft): An Introduction to Kernel Patch Protection (2006)](https://learn.microsoft.com/en-us/archive/blogs/windowsvistasecurity/an-introduction-to-kernel-patch-protection)
- [Microsoft: Bug Check 0x109 CRITICAL_STRUCTURE_CORRUPTION](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x109---critical-structure-corruption)
- [MSRC ADV220005: Microsoft Signed Drivers Being Used Maliciously](https://msrc.microsoft.com/update-guide/vulnerability/ADV220005)
- [ESET: Amazon-themed campaigns of Lazarus in the Netherlands and Belgium](https://www.welivesecurity.com/2022/09/30/amazon-themed-campaigns-lazarus-netherlands-belgium/)
- [NVD: CVE-2021-21551 (Dell dbutil driver)](https://nvd.nist.gov/vuln/detail/CVE-2021-21551)
- [Microsoft: Driver security checklist](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/driver-security-checklist)
- [Microsoft: Best practices for constraining high privileged behavior in kernel mode drivers](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/driver-security-dev-best-practices)
- [Microsoft: Defining I/O Control Codes](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/defining-i-o-control-codes)
- [Microsoft: Understanding App Control event IDs](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/operations/event-id-explanations)
- [Microsoft: App Control policy rules and file rules](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/select-types-of-rules-to-create)
- [Microsoft Sysinternals: Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [MITRE ATT&CK T1068: Exploitation for Privilege Escalation](https://attack.mitre.org/techniques/T1068/)
- [Gupta et al.: POPKORN, Popping Windows Kernel Drivers At Scale (ACSAC 2022)](https://acsac.org/2022/program/final/s91.html)
