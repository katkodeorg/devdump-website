# How EDR works: telemetry, ETW, Sysmon and endpoint hardening

How endpoint sensors see a host (kernel callbacks, ETW, AMSI, Sysmon), the telemetry of injection and WMI, hardening with app control, ASR, LAPS and Credential Guard, and how EDR is blinded, fails and is run.

Security · Core · 16 lessons · about 176 minutes · https://devdump.katkode.com/courses/endpoint-detection-edr

Why it matters: EDR named in most SOC/IR/detection postings (CrowdStrike, Defender, SentinelOne); Security+ endpoint protection; WDAC/AppLocker have 0 hits in existing courses.

Prerequisites: [Logging and detection engineering](https://devdump.katkode.com/courses/logging-detection-engineering.md), [Windows for security: accounts, processes, registry and event logs](https://devdump.katkode.com/courses/windows-for-security.md)

## What you will learn

- Explain how an EDR sensor collects telemetry through kernel callbacks, minifilters, ETW and AMSI, and what each one can see
- Write and read Sysmon configurations, and predict which events a given include or exclude rule set logs
- Decode process access masks and read Sysmon events 8, 10, 19 to 21 and 25 for injection and WMI persistence
- Plan application control with AppLocker or App Control for Business from audit (8003, 3076) to enforcement
- Configure and verify ASR rules, Windows LAPS and Credential Guard, and explain what each one stops
- Detect sensor tampering and BYOVD EDR killers, using SUNBURST and AuKill as worked cases
- Explain the CrowdStrike Channel File 291 failure and the case for user-mode sensors and staged rollouts
- Describe XDR and MDR, the main response actions, and the operational lessons of the HSE attack

## Lesson 1: From antivirus to EDR: sensor, cloud, console and response

**The idea in one example.** Ana opens an invoice from email. Word starts PowerShell, and PowerShell connects to a server on the internet. Classic antivirus asks one question per file: does this file look like known malware? Each step here may pass that test. A defender who can see the **chain** (Word started a shell, the shell went online) sees something no single file shows.

An **endpoint** is any computer at the edge of a network that a person or service uses: a laptop, a desktop, a server, a virtual machine. **EDR** (endpoint detection and response) is the class of tools that records what happens on endpoints, detects suspicious behaviour in that record, and lets responders act on the machine remotely.

**Where the name comes from.** In July 2013 Anton Chuvakin, then an analyst at Gartner (a technology research and advisory firm), [settled on a name](https://chuvakin.blogspot.com/2013/07/named-endpoint-threat-detection.html) for tools "primarily focused on detecting and investigating suspicious activities" on hosts: **Endpoint Threat Detection & Response**. Each word was chosen on purpose: *endpoint* as opposed to network, *threats* rather than only malware, and *detection and response* because the tools serve both. A 2015 update to the post notes that the tools are now called **EDR**: in Chuvakin's words, "ETDR (2013) = EDR (2015)".

**Telemetry** is the stream of recorded facts a sensor sends home (process started, file written, connection opened), as opposed to a verdict about them. EDR is built on telemetry first and verdicts second.

**The four parts of every EDR product.**
1. **Sensor** (also called the agent): software on each endpoint. It collects telemetry from the operating system, applies some detections locally (so it can block in milliseconds, even offline), and buffers events.
2. **Backend**: usually a cloud service. It stores telemetry from all endpoints, runs heavier analytics and threat intelligence across the whole fleet, and raises alerts.
3. **Console**: where analysts see alerts, search the stored telemetry and draw process trees.
4. **Response actions**: commands the backend sends to the sensor. Microsoft Defender for Endpoint, for example, [documents](https://learn.microsoft.com/en-us/defender-endpoint/respond-machine-alerts) isolating a device from the network (while it keeps talking to the Defender service), restricting which apps may run, collecting an investigation package, running an antivirus scan and opening a **live response** remote shell.

**Animation: One EDR: from a process on a laptop to an analyst and back**
1. On the laptop, Word starts PowerShell. The operating system tells the sensor about each new process, file write and connection.
2. The sensor applies local rules first. It can block on the spot, but here it only records and forwards the events.
3. The backend joins events by process GUID into a tree, compares with what it sees on every other endpoint, and raises an alert.
4. The analyst reads the process tree in the console and chooses a response, such as isolating the laptop.
5. The response goes back down: the backend tells the sensor to isolate the device. It stays connected to the EDR service so the investigation can continue.

**Why the tree matters.** The unit an analyst reasons about is not a file but a **process tree**: who started whom, with which command line, and what each process then did. You met Sysmon's ProcessGuid in windows-for-security: a unique ID per process that survives Windows reusing process IDs. EDR products use the same idea. The toy script below rebuilds a tree from four process events and one network event, and flags the Office-starts-a-shell pattern from the example.

```
# Toy telemetry from one laptop: each event names the process (by GUID)
# and its parent, the way an EDR sensor or Sysmon event 1 does.
events = [
    {"guid": "A", "parent": None, "image": "explorer.exe"},
    {"guid": "B", "parent": "A",  "image": "winword.exe"},
    {"guid": "C", "parent": "B",  "image": "powershell.exe"},
    {"guid": "D", "parent": "A",  "image": "chrome.exe"},
]
net = [{"guid": "C", "dest": "203.0.113.7:443"}]   # documentation IP range

children = {}
for e in events:
    children.setdefault(e["parent"], []).append(e)

def show(guid, depth):
    for e in children.get(guid, []):
        conns = [n["dest"] for n in net if n["guid"] == e["guid"]]
        note = f"  connects to {conns[0]}" if conns else ""
        flag = "  [Office app started a shell]" if (
            e["image"] == "powershell.exe" and
            any(p["guid"] == e["parent"] and p["image"] == "winword.exe" for p in events)) else ""
        print("  " * depth + e["image"] + note + flag)
        show(e["guid"], depth + 1)

show(None, 0)

# Output:
# explorer.exe
#   winword.exe
#     powershell.exe  connects to 203.0.113.7:443  [Office app started a shell]
#   chrome.exe
```
*Rebuilding a process tree from telemetry (toy data; 203.0.113.0/24 is an address range reserved for documentation).*

> **key:** EDR does not replace logs or antivirus. It adds a recorder on every endpoint, a fleet-wide brain, and a remote hand. Each of the three can fail separately: no sensor, no data; no analytics, no alert; no one watching, no response.

**What this course covers.** First the plumbing a sensor uses on Windows (kernel callbacks, ETW, AMSI), then Sysmon as a free sensor you can configure and read yourself, then the telemetry for two attacker favourites (process injection and WMI). Next come the hardening controls an endpoint team deploys next to EDR: application control, attack surface reduction rules, LAPS and Credential Guard. The course ends with limits: what sensors cannot see, how attackers blind them, what kernel sensors cost (the July 2024 outage caused by an update from the EDR vendor CrowdStrike), and how XDR and MDR services wrap all of this into operations.

**Quiz:** Ana's laptop runs signature antivirus only. Word starts PowerShell, which downloads nothing to disk and connects to a remote server. Why might the antivirus stay silent?
A. PowerShell is signed by Microsoft, so antivirus is not allowed to scan it
B. It judges files one at a time, and no file here matches a known-bad signature
C. PowerShell disables antivirus whenever it starts
D. Antivirus only scans email, never processes

*Answer:* B. It judges files one at a time, and no file here matches a known-bad signature. Signature antivirus answers a per-file question. Each file here (winword.exe, powershell.exe) is legitimate. The signal is in the relationships: an Office app starting a shell that then goes online. Recording and correlating those relationships is what EDR adds.

**Quiz:** Which part of an EDR product can still block a malicious process when the laptop is offline on a plane?
A. The console
B. The cloud backend
C. The analyst
D. The sensor's local rules

*Answer:* D. The sensor's local rules. Only the sensor runs on the laptop. Products ship local detection and prevention logic so they can act in milliseconds and without connectivity; the backend's fleet-wide analytics apply once the events reach it.

## Lesson 2: Where a sensor sits: kernel callbacks, minifilters and network filters

**Plain idea.** A sensor needs to be *told* when something happens, reliably and before the attacker can hide it. Polling (asking "what processes exist now?" every second) misses anything that starts and exits between two polls. So Windows offers **notification routines**: a driver registers a function, and the kernel calls it every time the event happens.

Two terms first: **user mode** is where ordinary programs run, each in its own address space; **kernel mode** is where the Windows kernel and drivers run, with full access to the machine. A **driver** is a module loaded into the kernel. Windows requires kernel drivers to be signed, which is why vendors go through Microsoft's signing process.

**The main notification routines** (all documented in the Windows Driver Kit, the WDK):
- `PsSetCreateProcessNotifyRoutineEx`: called when any process is created or exits. The callback receives the image file name, the **command line** and the parent process ID, and it may set `CreationStatus` to an error code to **stop the process from being created**. That last field is how a sensor blocks a launch.
- `PsSetCreateThreadNotifyRoutine`: thread created or deleted.
- `PsSetLoadImageNotifyRoutine`: an image (an EXE or DLL) mapped into memory. Microsoft notes the limit of drivers that can register here was raised from 8 to 64 in an April 2014 update for Windows 8.1, a hint at how many security products want this view.
- `ObRegisterCallbacks`: handle operations on processes, threads and desktops, meaning one process asking for a handle to another. That is the moment a tool asks for access to LSASS.
- `CmRegisterCallbackEx`: registry operations.

**Animation: A process start, seen by a kernel callback**
1. A user double-clicks a program. Explorer asks the kernel to create a process.
2. Before the new process runs, the kernel calls every registered process callback, passing image name, command line and parent ID.
3. The sensor driver checks its local rules. It may set CreationStatus to an error, and the process never starts.
4. The driver hands the event to the sensor's user-mode service, which enriches it (hashes, signer) and queues it for the backend.
5. The service ships the telemetry. The same path runs for thread creation, image loads, handle requests and registry writes.

```
// Sketch of a WDK driver registering a process notify routine (not a full driver).
#include <ntddk.h>

void OnProcess(PEPROCESS Process, HANDLE ProcessId, PPS_CREATE_NOTIFY_INFO CreateInfo)
{
    if (CreateInfo == NULL) {
        return;                      // NULL means the process is exiting
    }
    // CreateInfo->ImageFileName, CreateInfo->CommandLine, CreateInfo->ParentProcessId
    // are queued for the user-mode service here.
    // To block the launch, a driver sets an error code:
    // CreateInfo->CreationStatus = STATUS_ACCESS_DENIED;
}

// In DriverEntry:   PsSetCreateProcessNotifyRoutineEx(OnProcess, FALSE);
// When unloading:   PsSetCreateProcessNotifyRoutineEx(OnProcess, TRUE);
```
*The documented shape of a process-creation callback. A real driver must also be signed, and must remove its callbacks before it unloads.*

**Files and network.** File activity reaches sensors through the **Filter Manager** (`FltMgr.sys`). A **minifilter** driver registers pre-operation and post-operation callbacks for the file I/O it cares about. Minifilters are stacked by **altitude**, a number that fixes their order: pre-operation callbacks run from the highest altitude down, post-operation callbacks in reverse. Antivirus that scans a file before it opens is a minifilter. Network activity is seen through the **Windows Filtering Platform** (WFP), the API on which Windows' own firewall is built; Microsoft lists firewalls, intrusion detection and antivirus among what it is for.

**Starting early and staying alive.** Malware that loads before the sensor could hide from it. **ELAM** (Early Launch Antimalware) lets a certified antimalware driver initialize before other boot-start drivers and decide whether they may load. An ELAM driver also unlocks a second protection: since Windows 8.1, the vendor's user-mode service can run as a **protected process light** (PPL) antimalware service. Then, per Microsoft, non-protected processes, even admin ones, cannot inject threads into it or write its memory, and only code signed with the vendor's certificates may load into it. Sysmon follows the same pattern on a smaller scale: its driver is a boot-start driver and its service runs as a protected process.

> **warn:** Misconception: "kernel mode makes a sensor untouchable." A kernel sensor can see everything, but so can any other code that reaches the kernel. An attacker who loads their own driver, or abuses a vulnerable signed one, is on equal footing with the sensor. That is exactly what the EDR-killer lesson covers.

**Predict:** The process-creation callback receives a ParentProcessId. Can a defender always trust it as the process that actually asked for the new process to be created?

*Answer:* No. Microsoft's documentation for `PS_CREATE_NOTIFY_INFO` says the parent process "is not necessarily the same process as the process that created the new process". Windows lets a creator nominate a different parent (the documented `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` attribute, which needs the `PROCESS_CREATE_PROCESS` right on the nominated parent). That is why the same structure also carries the ID of the **creating thread**, and why mature sensors record both. A tree that shows only the nominal parent can be made to lie.

**Quiz:** A sensor driver wants to stop `invoice.exe` from ever running. Where can it do that?
A. In its process-creation callback, by setting CreationStatus to an error code
B. In a post-operation file minifilter callback after the EXE is closed
C. In the WFP network filter when the process first connects
D. In the console, once the alert arrives

*Answer:* A. In its process-creation callback, by setting CreationStatus to an error code. The process-creation callback runs before the new process starts, and the documented CreationStatus field lets the driver fail the creation. A network filter or console action can only act after the process is already running.

**Quiz:** Why does an antimalware vendor bother to ship an ELAM driver?
A. To make the sensor's network traffic faster
B. Because Windows refuses to load any driver without ELAM
C. To start before other boot drivers and to let its service run as a protected (PPL) process
D. To let users uninstall the product without admin rights

*Answer:* C. To start before other boot drivers and to let its service run as a protected (PPL) process. ELAM drivers initialize before other boot-start drivers and can decide whether those load. The ELAM driver also carries the certificate information Windows uses to let the vendor's service run as a protected antimalware service, shielding it from tampering by ordinary admin processes.

## Lesson 3: ETW: providers, sessions and consumers

**Plain idea.** Thousands of Windows components can describe what they are doing, but only if someone is listening. **ETW** (Event Tracing for Windows) is the built-in system that connects them. Microsoft calls it "an efficient kernel-level tracing facility". Tiny example: the PowerShell engine is an ETW **provider**; when script block logging is on, its events land in the `Microsoft-Windows-PowerShell/Operational` log you read in windows-for-security. The Event Log service is just one listener; an EDR sensor can be another.

**The three roles** (Microsoft's model):
- **Providers** contain the instrumentation and emit events. A provider can be enabled or disabled at run time; disabled providers generally emit nothing.
- **Controllers** start and stop a **trace session** (a set of buffers in memory and optionally a log file) and enable providers into it.
- **Consumers** read events from one or more sessions, live or from a file.

Provider types differ in how events are described. Older **MOF** (Managed Object Format, a class-description language) and **WPP** (Windows software trace preprocessor) providers can be enabled by only one session at a time; **manifest-based** (events described in an XML manifest) and **TraceLogging** (self-describing events) providers by up to eight at once. Every provider is identified by a GUID (a globally unique 128-bit ID).

**Where event logs come from.** A manifest-based provider can declare **channels** (Admin, Operational, Analytic, Debug). A channel is a sink that collects events for the Event Log service, which is how `Microsoft-Windows-Sysmon/Operational` or the PowerShell log exist at all. Per Microsoft, an event written to a channel can also be collected by up to seven other ETW sessions at the same time. So the same event can reach the Event Viewer and an EDR sensor independently.

**Animation: ETW: who emits, who collects, who reads**
1. Providers inside Windows components emit events, but only when enabled into a session.
2. A controller (here the Event Log service's own setup) creates a session and enables the PowerShell and Sysmon providers into it.
3. A second session, owned by the EDR sensor, enables the same PowerShell provider plus a kernel provider. One provider, two sessions.
4. Consumers read their sessions: Event Log writes channels you see in Event Viewer; the sensor turns its stream into telemetry.
5. If a session's consumer is too slow, buffers fill and events are lost. Microsoft lists this among the causes of missing events.

```
# Read-only: explore ETW on your own lab machine (elevated prompt)
logman query providers                      # every registered provider and its GUID
logman query providers Microsoft-Windows-PowerShell
logman query -ets                           # trace sessions running right now

# The event log channels that providers feed
Get-WinEvent -ListLog * | Where-Object RecordCount -gt 0 |
  Sort-Object RecordCount -Descending | Select-Object -First 10 LogName, RecordCount
```
*logman is the built-in command-line controller; `-ets` targets live Event Trace Sessions. Run these on a lab VM you own.*

**The security angle.** Trail of Bits, a security research firm, notes in its [ETW internals write-up](https://blog.trailofbits.com/2023/11/22/etw-internals-for-security-research-and-forensics/) that EDRs relying on ETW consume security-related channels such as the **Threat Intelligence** channel, and that access to some providers is normally reserved for anti-malware products (this is one reason vendors want the protected antimalware status from the last lesson). The same write-up records that attackers target ETW too: it cites the Lazarus Group, a North Korean state-linked group, disabling ETW providers to bypass EDR detection.

**Defender view.** MITRE ATT&CK now files this under [Disable or Modify Tools (T1685)](https://attack.mitre.org/techniques/T1685/), tactic *Defense Impairment*, whose description explicitly includes "disabling or redirecting sensors such as Event Tracing for Windows (ETW)". You detect it the way you detect any silenced sensor: by the **absence** of data you expect. Examples: a host whose PowerShell log goes quiet while its processes keep running, an EDR console showing a sensor online but with no process events, or a running session (from `logman query -ets`) that has disappeared. Absence alerts need a baseline, which you built in logging-detection-engineering.

> **key:** ETW is plumbing: providers emit, sessions buffer, consumers read. Most of what Event Viewer, Sysmon and EDR sensors show you rides on it, so an attacker who can switch providers off removes evidence before it is ever written.

**Quiz:** A manifest-based provider is already enabled into three sessions. Can an EDR sensor enable it into a fourth?
A. No, each provider serves exactly one session
B. Only if the first three are stopped
C. Only for MOF providers
D. Yes, these provider types can be enabled by up to eight sessions

*Answer:* D. Yes, these provider types can be enabled by up to eight sessions. Microsoft's documentation states manifest-based and TraceLogging providers can be enabled by up to eight trace sessions simultaneously; the older MOF and WPP types only by one at a time.

**Quiz:** A server's PowerShell Operational log has had no 4104 events for two days, while the same server shows normal process activity in Sysmon. What is the best first reading?
A. Nothing happened: no one used PowerShell
B. A possible logging gap or tampering, worth checking first
C. Sysmon must be broken instead
D. 4104 events are only written on domain controllers

*Answer:* B. A possible logging gap or tampering, worth checking first. No PowerShell use for two days may be true, but a source going quiet while others continue is exactly how disabled providers or changed policies look. Check the logging policy and the provider state before concluding nothing happened.

## Lesson 4: AMSI in depth: what the scanner sees, and what it cannot

**Plain idea.** A file scanner reads bytes on disk. Scripts can be built at run time from pieces that look harmless on disk. **AMSI** (Antimalware Scan Interface; you met it in windows-for-security) moves the scan to the last moment, when the script host has finished decoding and must hand plain code to its engine. Microsoft's own explanation: however many de-obfuscation passes a script goes through, "you ultimately need to supply the scripting engine with plain, un-obfuscated code", and that is when the host calls AMSI.

**Microsoft's arms-race story**, in four rounds, from its AMSI developer article:
1. A signature looks for a known string in files.
2. Authors split the string and join it at run time; scanners start emulating string concatenation.
3. Authors switch to Base64 (an encoding of bytes as letters and digits); scanners add Base64 emulation.
4. Authors use XOR (combining each byte with a key, bit by bit) or other algorithmic encodings, past what engines emulate. And code that lives only in memory is never seen by a file scanner at all.

AMSI ends the race at the point where obfuscation must already be undone. The demo below uses Microsoft's own harmless sample string.

```
import base64

SIGNATURE = "Write-Host 'pwnd!'"          # the harmless sample from Microsoft's AMSI article

def scan(content):                      # a toy signature scanner
    return "DETECTED" if SIGNATURE in content else "clean"

# What sits in the file on disk: the code, Base64-encoded, inside a loader line
encoded = base64.b64encode(SIGNATURE.encode()).decode()
on_disk = f"$c = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String('{encoded}')); iex $c"

print("file scan:  ", scan(on_disk))

# At run time the script host decodes it, then must hand plain code to the engine.
decoded = base64.b64decode(encoded).decode()
print("AMSI buffer:", repr(decoded))
print("AMSI scan:  ", scan(decoded))

# Output:
# file scan:   clean
# AMSI buffer: "Write-Host 'pwnd!'"
# AMSI scan:   DETECTED
```
*The file on disk holds only Base64, so a signature for the plain string misses it. The decoded buffer handed to AMSI matches. Harmless sample from Microsoft's AMSI article.*

**Animation: Why the decoded buffer is what gets scanned**
1. The signature is the plain string. The file on disk holds it only in Base64, wrapped in a loader line.
2. A file scan reads the bytes as stored. The signature does not appear, so the verdict is clean.
3. At run time the host decodes. Whatever the encoding, the engine needs plain code, so the decoded text exists in memory.
4. That buffer is what the host passes to AmsiScanBuffer. The same signature now matches.

**The API in brief.** A host calls `AmsiInitialize` once, then `AmsiScanBuffer` (or `AmsiScanString`) for each piece of content, passing the buffer, its length, a **content name** (a file name, URL or script ID) and optionally a **session**. Sessions let the antimalware engine correlate fragments: Microsoft notes that pieces of a payload "can be associated to reach a more informed decision" than any piece alone. The result is an `AMSI_RESULT` number. Providers may return 1 to 32767 as a risk estimate, except that a reserved range (0x4000 to 0x4FFF) means the content was blocked by admin policy, and **any value of 32768 or more means malware**; Microsoft tells hosts to test it with `AmsiResultIsMalware` rather than compare numbers themselves.

AMSI is vendor-neutral: Defender is one provider, and any installed antimalware product can register. Since Windows 10 version 1903, an AMSI provider DLL that is not Authenticode-signed (Authenticode is Microsoft's format for digital signatures on Windows code files) may not be loaded, depending on configuration.

**Who calls AMSI.** In Windows, Microsoft lists: UAC elevation of EXE, COM, MSI and ActiveX installs; PowerShell (scripts, interactive use, dynamic code); Windows Script Host (`wscript.exe`, `cscript.exe`); JavaScript and VBScript; and Office VBA macros. For macros the design is different: the VBA runtime keeps a circular buffer of recent Win32, COM and VBA API calls and their parameters. When the macro calls an API Microsoft considers high risk (a **trigger**), execution pauses and the buffer, a record of *behaviour* rather than source text, goes to AMSI for a verdict.

> **warn:** AMSI only sees what a host chooses to send. A script engine that does not call AMSI, a program in a language without AMSI integration, or a compiled binary gets no AMSI scan. And AMSI runs inside the same process as the script: code already running there can interfere with it. So AMSI is one layer, and its silence proves nothing.

**Defender view: layers that back AMSI up.**
- **Script block logging** (event 4104) records the de-obfuscated code PowerShell runs, so an analyst can read what AMSI scanned, or should have.
- A Defender detection through AMSI appears as event 1116 (detected) and 1117 (action) in the Defender log, as in windows-for-security.
- **Application control** (a later lesson) can force PowerShell into Constrained Language Mode (a restricted mode that blocks direct use of .NET and Windows APIs), which limits what scripts can do even if they run.
- Signs of AMSI tampering are themselves detectable: content inside script blocks that references AMSI internals, or a sudden stop in AMSI detections on a host that normally has some.

**Quiz:** A script is downloaded as text, decoded twice in memory (Base64 then XOR) and run by PowerShell. Which content does AMSI receive?
A. The original downloaded text, exactly as it was on the wire
B. Only the file name of the script
C. The decoded code PowerShell is about to run, after both layers are removed
D. Nothing: AMSI only scans files saved to disk

*Answer:* C. The decoded code PowerShell is about to run, after both layers are removed. PowerShell calls AMSI with the code it is about to execute, after de-obfuscation. That is the design point: obfuscation must be undone before the engine can run the code, so the scan sees plain code.

**Quiz:** An AMSI provider returns 40000 for a buffer. What should the host do?
A. Block it: values of 32768 or more are malware, which AmsiResultIsMalware reports
B. Run it: only exactly 32768 means malware
C. Ask the user, because 40000 is a low risk estimate
D. Retry the scan, because values above 32767 are errors

*Answer:* A. Block it: values of 32768 or more are malware, which AmsiResultIsMalware reports. Microsoft's AMSI_RESULT documentation says any result equal to or larger than 32768 is malware and the content should be blocked; 1 to 32767 is a provider-specific risk estimate.

## Lesson 5: Sysmon configuration: include, exclude and rule groups

**Plain idea.** Sysmon (from windows-for-security) is a free sensor you fully control: a driver plus a service that writes events to `Microsoft-Windows-Sysmon/Operational`. What it records is decided by one XML file. Its documentation is blunt about two things: Sysmon "does not provide analysis of the events it generates, nor does it attempt to hide itself from attackers". It is a recorder; the detection is yours. The configuration is where you decide what the recorder keeps.

Tiny example from Microsoft's own sample config: log network connections only to ports 80 and 443, except those made by Internet Explorer.

```
<Sysmon schemaversion="4.82">
  <HashAlgorithms>*</HashAlgorithms>
  <EventFiltering>
    <DriverLoad onmatch="exclude">
      <Signature condition="contains">microsoft</Signature>
      <Signature condition="contains">windows</Signature>
    </DriverLoad>
    <ProcessTerminate onmatch="include" />
    <NetworkConnect onmatch="include">
      <DestinationPort>443</DestinationPort>
      <DestinationPort>80</DestinationPort>
    </NetworkConnect>
    <NetworkConnect onmatch="exclude">
      <Image condition="end with">iexplore.exe</Image>
    </NetworkConnect>
  </EventFiltering>
</Sysmon>
```
*Microsoft's sample configuration from the Sysmon documentation. The schemaversion is independent of the Sysmon binary version.*

**The rules, exactly as documented.**
- Each event type has a filter tag (`ProcessCreate` for event 1, `NetworkConnect` for 3, `ProcessAccess` for 10, `WmiEvent` for 19 to 21 and so on). Events 4 (service state) and 16 (configuration change) **cannot be filtered**: they are always logged.
- `onmatch="include"`: only matching events are logged. So an **include with no rules logs nothing**. `onmatch="exclude"`: everything is logged except matches. So an **exclude with no rules logs everything**.
- Inside a filter, rules on the **same field** combine with OR; rules on **different fields** combine with AND.
- You may have both an include and an exclude for one event type; **exclude wins**.
- Conditions include `is` (the default), `contains`, `begin with`, `end with`, `contains any`, `excludes`, `image` (matches a full path or just the file name) and more; all are case-insensitive.

```
# Simplified model of Sysmon's documented filter logic for one event type:
# same field = OR, different fields = AND, exclude beats include.
def field_match(rules, event):
    by_field = {}
    for field, cond, value in rules:
        by_field.setdefault(field, []).append((cond, value))
    def ok(cond, value, actual):
        a, v = actual.lower(), value.lower()
        return {"is": a == v, "end with": a.endswith(v), "contains": v in a}[cond]
    return all(any(ok(c, v, event[f]) for c, v in conds) for f, conds in by_field.items())

include = [("DestinationPort", "is", "443"), ("DestinationPort", "is", "80")]
exclude = [("Image", "end with", "iexplore.exe")]

def logged(event):
    if exclude and field_match(exclude, event):
        return False            # exclude wins
    return field_match(include, event)

events = [
    {"Image": r"C:\Tools\updater.exe", "DestinationPort": "443"},
    {"Image": r"C:\Program Files\Internet Explorer\iexplore.exe", "DestinationPort": "443"},
    {"Image": r"C:\Tools\updater.exe", "DestinationPort": "8080"},
]
for e in events:
    print(e["Image"].split("\\")[-1], e["DestinationPort"], ":", "logged" if logged(e) else "dropped")

# Output:
# updater.exe 443 : logged
# iexplore.exe 443 : dropped
# updater.exe 8080 : dropped
```
*A simplified model of the documented logic, applied to the sample's NetworkConnect filters. Real Sysmon evaluates each rule and rule group, but the outcomes here match.*

**Animation: Three connections meet the sample filters**
1. First event: updater.exe to port 443. The exclude filter checks the image name first. It does not end with iexplore.exe.
2. Not excluded, so the include filter decides. Two DestinationPort rules on the same field are ORed: 443 matches.
3. Second event: iexplore.exe to 443. The port would be included, but exclude wins, so the event is dropped.
4. Third event: port 8080 matches neither ORed port rule, so the include filter does not match and nothing is written.

**Rule groups and names.** To make several fields combine differently, wrap filters in a `RuleGroup` with `groupRelation="and"` or `"or"`. Microsoft's example logs `timeout.exe` only when its command line contains `100` (an AND across Image and CommandLine). Give a rule a `name` attribute and Sysmon writes that name into the matching event's **RuleName** field, so the event says *why* it was logged. Community configs use this to tag events with MITRE ATT&CK technique IDs.

**Operating it.** `sysmon64 -accepteula -i config.xml` installs with a config; `sysmon64 -c config.xml` swaps the config on a running install without a reboot; `sysmon64 -c` alone prints the active config; `sysmon64 -s` prints the schema (every event and field your binary supports).

> **tip:** Sysmon events 4, 16 and 255 are your tamper and health signals: 4 says the service started or stopped, 16 says the configuration changed, 255 says Sysmon hit an error. A config change outside your deployment window, or a host whose Sysmon log simply stops, deserves a look.

**Quiz:** A NetworkConnect filter is `onmatch="include"` with two rules: Image ends with `powershell.exe`, and DestinationPort is `443`. Which connection is logged?
A. Only connections made by powershell.exe to port 443
B. Any connection made by powershell.exe
C. Any connection to port 443
D. Every connection, because include with two rules logs all

*Answer:* A. Only connections made by powershell.exe to port 443. The two rules are on different fields (Image and DestinationPort), and Sysmon combines different fields with AND. Two rules on the same field would have been ORed.

**Quiz:** An admin writes `<ProcessAccess onmatch="include" />` with no rules inside, expecting to see every process access. What does Sysmon log for event 10?
A. Every process access
B. Only access to lsass.exe
C. Only accesses by unsigned programs
D. Nothing

*Answer:* D. Nothing. An include filter logs only events that match a rule; with no rules nothing matches, so nothing is logged. To log everything you would use an empty exclude filter (which is usually far too noisy for event 10).

## Lesson 6: Worked configs: SwiftOnSecurity's sysmon-config and sysmon-modular

**Plain idea.** Nobody writes a Sysmon config from zero. Two community projects are the usual starting points, and reading them is the fastest way to learn what each event type is good for and what it costs.

- [sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) by **SwiftOnSecurity** (a pseudonymous security writer): one file, `sysmonconfig-export.xml`, in which "virtually every line is commented", so it doubles as a tutorial.
- [sysmon-modular](https://github.com/olafhartong/sysmon-modular) by **Olaf Hartong**, a security researcher: small XML **modules**, one per idea (one directory per event type), merged by a tool into a config. Its README says it would not exist without SwiftOnSecurity's original, and SwiftOnSecurity's README in turn points to it as a more exhaustive superset.

**Reading SwiftOnSecurity's choices.** The file explains its trade-offs inline:
- **Event 6, driver loaded**: "be extremely selective about what you exclude", because buggy drivers can lead to kernel access; volume is low. It still excludes drivers whose signature contains `microsoft` or `windows`, or begins with `Intel `.
- **Event 7, image loaded**: an include with no rules, so **nothing is logged**: "Can cause high system load".
- **Event 8, CreateRemoteThread**: logs everything except a list of known-noisy sources such as `svchost.exe` and `WmiPrvSE.exe`.
- **Event 10, ProcessAccess**: also an include with no rules, so **nothing is logged** as shipped.
- **Events 19 to 21, WMI**: an exclude with no rules, so **everything** is logged (low cost, since legitimate permanent WMI subscriptions are rare).

The README adds two operating rules: install and watch the results in your own environment before deploying widely, and exclude your antivirus's own activity, which "will otherwise likely fill up your logs".

**Predict:** You deploy SwiftOnSecurity's config unchanged. A credential theft tool opens lsass.exe and reads its memory. Which Sysmon event records the access?

*Answer:* None. As shipped, the `ProcessAccess` (event 10) filter is an include with no rules, so no process access is logged. You would still likely see the tool **start** (event 1, process creation, is extensively configured) but not the LSASS access itself. This is the most important lesson about any config: know what it deliberately leaves out. Adding a narrow event 10 rule for `TargetImage` lsass.exe (as sysmon-modular does, next) closes this specific gap at a known cost in volume.

**sysmon-modular in practice.** The project publishes pre-built profiles as release assets: **Balanced** (the regular starting point, without FileDelete archiving), **Balanced with FileDelete** (adds archiving, so plan disk space) and **Excludes only** ("very verbose", tune before production). Separate examples include a **research** config for short, controlled sessions and an **MDE-augment** config meant to add to Microsoft Defender for Endpoint "with less overlap".

Its Go tool turns configuration into engineering: `merge` builds a config from include and exclude lists of modules; `validate` checks XML, Sysmon structure and ATT&CK metadata; `analyze` flags problems such as identical include and exclude expressions or risky exclusions by executable name; `diff` compares two configs semantically; `coverage` exports an ATT&CK Navigator layer. The README warns that ATT&CK mappings mark *potentially useful telemetry*, not a guarantee that a technique is recorded or detected.

```
<!-- sysmon-modular: 10_process_access/include_lsass_access.xml (two of its rules) -->
<ProcessAccess onmatch="include">
  <Rule groupRelation="and">
    <TargetImage name="technique_id=T1003,technique_name=OS Credential Dumping"
                 condition="is">C:\Windows\system32\lsass.exe</TargetImage>
    <GrantedAccess>0x1FFFFF</GrantedAccess>   <!-- Expect EDRs/AVs to also trigger this -->
  </Rule>
  <Rule groupRelation="and">
    <TargetImage name="technique_id=T1003,technique_name=OS Credential Dumping"
                 condition="is">C:\Windows\system32\lsass.exe</TargetImage>
    <GrantedAccess>0x1010</GrantedAccess>
  </Rule>
</ProcessAccess>
```
*Each rule ANDs a target (lsass.exe) with one access mask. The name attribute ends up in the event's RuleName, tagging it with ATT&CK T1003. The next lesson decodes the masks.*

**Animation: From modules to a deployed config**
1. Modules are small XML files, one behaviour each, grouped in directories by event type.
2. You list which modules to include and exclude; the tool merges them into one config for a chosen Sysmon version.
3. validate and analyze catch broken XML, conflicting rules and risky exclusions before any endpoint sees the file.
4. A pilot group of representative machines shows real event volume and CPU cost; the README says to measure both before a wider rollout.
5. Only then the config goes to the fleet with sysmon -c. Pin a release version so every host runs the same, known config.
6. Event 16 on each host confirms the change; a 16 you did not schedule is a tamper signal.

> **key:** A Sysmon config is a written decision about what you will be able to investigate later. Read what your config excludes as carefully as what it includes, and keep it in version control like detection rules (logging-detection-engineering).

**Quiz:** Why does SwiftOnSecurity's config leave event 7 (image loaded) and event 10 (process access) as includes with no rules?
A. Those events do not exist in Sysmon
B. They duplicate the Security log exactly
C. They can generate very high volume and load, so they stay off until you add narrow rules
D. They only work on domain controllers

*Answer:* C. They can generate very high volume and load, so they stay off until you add narrow rules. The config's own comments say image load monitoring 'can cause high system load', and process access is similarly noisy. An empty include turns them off; you add targeted rules (like LSASS access) where the value justifies the cost.

**Quiz:** A sysmon-modular coverage layer shows ATT&CK technique T1055 as 'covered'. What can you conclude?
A. Every process injection on these hosts will be detected
B. The config collects possibly useful telemetry; whether it catches a given implementation, or feeds any rule, still needs testing
C. Defender for Endpoint is no longer needed
D. T1055 events are now blocked

*Answer:* B. The config collects possibly useful telemetry; whether it catches a given implementation, or feeds any rule, still needs testing. The project's README states that ATT&CK mappings identify potentially useful telemetry and do not guarantee that every implementation is recorded or that a detection exists. Coverage of data is not coverage of detection.

## Lesson 7: Process injection as telemetry: Sysmon events 8, 10 and 25

**Plain idea.** **Process injection** is running your code inside another, already running process. ATT&CK ([T1055](https://attack.mitre.org/techniques/T1055/)) explains the attacker's motive: the code gains the other process's memory, resources and possibly privileges, and "execution via process injection may also evade detection from security products since the execution is masked under a legitimate process". Tiny example: a malicious program puts its code into a long-running `explorer.exe`; network connections then appear to come from Explorer.

You will not need any injection code to defend against it. What matters is that every method must **touch another process**, and that touch leaves marks a sensor can record.

**The marks.** To act on another process, a program first asks Windows for a **handle** with specific **access rights**. Microsoft documents each right: `PROCESS_VM_READ` (0x0010) to read its memory, `PROCESS_VM_WRITE` (0x0020) and `PROCESS_VM_OPERATION` (0x0008) to write and change its memory, `PROCESS_CREATE_THREAD` (0x0002) to start a thread in it. These rights are bits in a number, the **access mask**. Three sensor views:
- **Sysmon event 10 (ProcessAccess)** records source, target and the **GrantedAccess** mask actually granted.
- **Sysmon event 8 (CreateRemoteThread)** records a thread created in another process, with its StartAddress, StartModule and StartFunction. Sysmon's documentation notes the module and function are inferred and "might be empty if the starting address is outside loaded modules": code with no file behind it.
- **Sysmon event 25 (ProcessTampering)** fires, per its documentation, when process hiding techniques such as "hollow" or "herpaderp" are detected: ways of making a process run code other than the file it appears to come from.

```
# Process access rights from Microsoft's "Process Security and Access Rights"
RIGHTS = {
    0x0001: "TERMINATE",          0x0002: "CREATE_THREAD",
    0x0008: "VM_OPERATION",       0x0010: "VM_READ",
    0x0020: "VM_WRITE",           0x0040: "DUP_HANDLE",
    0x0080: "CREATE_PROCESS",     0x0200: "SET_INFORMATION",
    0x0400: "QUERY_INFORMATION",  0x0800: "SUSPEND_RESUME",
    0x1000: "QUERY_LIMITED_INFORMATION",
}
ALL_ACCESS = 0x000F0000 | 0x00100000 | 0xFFFF   # = 0x1FFFFF

def decode(mask):
    if mask == ALL_ACCESS:
        return ["ALL_ACCESS"]
    return [name for bit, name in RIGHTS.items() if mask & bit]

for granted in (0x1000, 0x1010, 0x143A, 0x1FFFFF):
    names = decode(granted)
    reads = "VM_READ" in names or "ALL_ACCESS" in names
    writes = {"VM_WRITE", "CREATE_THREAD"} <= set(names) or "ALL_ACCESS" in names
    print(f"0x{granted:X}: {', '.join(names)}")
    print(f"   can read memory: {reads}; can write and start a thread: {writes}")

# Output:
# 0x1000: QUERY_LIMITED_INFORMATION
#    can read memory: False; can write and start a thread: False
# 0x1010: VM_READ, QUERY_LIMITED_INFORMATION
#    can read memory: True; can write and start a thread: False
# 0x143A: CREATE_THREAD, VM_OPERATION, VM_READ, VM_WRITE, QUERY_INFORMATION, QUERY_LIMITED_INFORMATION
#    can read memory: True; can write and start a thread: True
# 0x1FFFFF: ALL_ACCESS
#    can read memory: True; can write and start a thread: True
```
*Decoding GrantedAccess values. 0x1010 and 0x1FFFFF appear in sysmon-modular's LSASS module; 0x143A in both its LSASS and DLL-injection modules.*

**Animation: Reading an access mask bit by bit**
1. Eleven rights from Microsoft's list, highest bit on the left. 0x1000 alone is query limited information: read basic facts such as the image name.
2. 0x1010 adds VM_READ (0x0010). Query plus read memory is the pair a tool needs to read LSASS; sysmon-modular logs it when the target is lsass.exe.
3. 0x143A sets query, query limited, VM write, VM read, VM operation and create thread: enough to write into a process and start code there.
4. 0x1FFFFF is PROCESS_ALL_ACCESS: every right shown here plus the standard rights (0x1F0000). Many legitimate tools request it lazily, so sysmon-modular warns that EDRs and antivirus will trigger this rule too.

**Call traces.** Event 10 also carries a **CallTrace**: the chain of code addresses (by module) that made the request. Normal requests come through system DLLs such as `ntdll.dll` and `kernelbase.dll`. sysmon-modular's DLL-injection module flags call traces that contain those DLLs **plus** an `UNKNOWN` frame, a caller with no module on disk behind it, together with an injection-capable access mask. Its syscalls module flags call traces that do not begin in `ntdll.dll`, which can indicate a program calling the kernel directly (a direct system call) to skip user-mode monitoring: some EDR products also watch API calls through hooks, small detours placed in each process's copy of `ntdll.dll`, and a direct call never passes them.

**Who is the parent?** Injection and parent nomination (from the kernel callbacks lesson) both make process trees misleading. A `rundll32.exe` making web requests with no command line, or a Word process that suddenly opens LSASS, are behaviours that do not fit the process they appear in.

**Defender view.**
- **Prevent:** LSA protection (RunAsPPL) stops non-protected processes from reading LSASS, and Credential Guard keeps the most reusable secrets out of LSASS entirely. Application control (later lessons) stops the injecting program from running in the first place.
- **Detect:** event 10 rules on high-value targets with injection-capable masks; event 8 with an empty StartModule; event 25; and the richer telemetry commercial EDRs collect through kernel callbacks and ETW.
- **Respond:** treat the *target* process as compromised too. Killing the injector does not remove code already running inside `explorer.exe`; the host usually needs isolation and investigation, as in lesson 1.

> **warn:** Misconception: "a GrantedAccess of 0x1FFFFF on LSASS is always an attack." Security products, backup agents and admin tools often request all access. Context decides: which signed program, how often, from which path, and with which call trace. Baseline the normal requesters on your hosts, then alert on the rest.

**Quiz:** Sysmon event 10 shows `C:\Users\Public\upd.exe` opening lsass.exe with GrantedAccess 0x1010. What did the program get?
A. Permission to terminate LSASS
B. Query-limited information plus the right to read LSASS memory
C. Only the process name
D. The right to start a thread inside LSASS

*Answer:* B. Query-limited information plus the right to read LSASS memory. 0x1010 is PROCESS_QUERY_LIMITED_INFORMATION (0x1000) plus PROCESS_VM_READ (0x0010). Reading LSASS memory is how credential dumping works; an unsigned program in a public folder asking for it is a strong signal.

**Quiz:** Sysmon event 8 shows a remote thread created in explorer.exe with StartModule and StartFunction empty. Why does that matter?
A. It means Sysmon is misconfigured
B. It proves the thread belongs to Windows Update
C. Empty fields mean the thread failed to start
D. Sysmon could not map the thread's start address to any loaded module

*Answer:* D. Sysmon could not map the thread's start address to any loaded module. Sysmon infers StartModule and StartFunction and documents that they may be empty when the start address lies outside loaded modules or known exports. Legitimate remote threads usually start in a known module function.

## Lesson 8: WMI: remote execution, event subscriptions and their telemetry

**Plain idea.** **WMI** (Windows Management Instrumentation) is how Windows exposes almost everything about itself to management tools: services, processes, disks, installed software. Microsoft describes it as its implementation of **WBEM** (Web-Based Enterprise Management, an industry initiative for accessing management information) using the **CIM** standard (Common Information Model, maintained by the DMTF, the Distributed Management Task Force) to describe managed components. The `Get-CimInstance` cmdlets you used in windows-for-security talk to WMI.

Tiny example: `Get-CimInstance Win32_Service` lists services; the same query can be sent to a remote computer. Anything this useful to admins is useful to intruders.

**Two attacker uses** (ATT&CK):
- **Execution and lateral movement**, [T1047](https://attack.mitre.org/techniques/T1047/): WMI can run a command locally or on a remote machine. Remote WMI travels over DCOM (Distributed Component Object Model: port 135, then a dynamically assigned high port) or WinRM (Windows Remote Management, port 5985 for HTTP, 5986 for HTTPS). In windows-for-security, NotPetya used the `wmic` command-line tool to spread.
- **Persistence**, [T1546.003](https://attack.mitre.org/techniques/T1546/003/): a **permanent event subscription** makes WMI run something whenever an event occurs, such as a time of day, a logon or the machine's uptime. Execution is proxied by the WMI Provider Host (`WmiPrvSe.exe`), "and thus may result in elevated SYSTEM privileges".

**Status of WMIC.** Microsoft deprecated the `wmic` utility in 2021 and, per its August 2026 update, it is removed and no longer available on Windows 11 24H2 and later. WMI itself is not affected: PowerShell's CIM cmdlets replace the tool, and attackers use the same underlying WMI.

**How a permanent subscription is built.** Microsoft's documentation lists the parts: a **filter** (a query describing which events to watch), a **logical consumer** (what to do: Windows ships standard consumers, for example one that runs a script or a command line), and a **binding** that links the consumer to the filter. The subscription persists until explicitly removed, and WMI loads the consumer itself when the event fires, typically at startup or on the trigger. Nothing needs to sit in a Run key or a scheduled task, which is exactly why it is attractive.

**Real case: SolarWinds.** ATT&CK records that during the SolarWinds compromise, APT29 (the Russian state group behind the SUNBURST backdoor) "used a WMI event filter to invoke a command-line event consumer at system boot time to launch a backdoor with `rundll32.exe`".

**Animation: A WMI event subscription, and what each step writes**
1. An admin-level intruder creates a filter: a query such as 'shortly after system boot'. Sysmon logs event 19 with the filter's name, namespace and query.
2. Next a consumer: here a command-line consumer that would run rundll32.exe with a DLL. Sysmon event 20 records the consumer's name, type and destination.
3. A binding links the two. Sysmon event 21 records the consumer and filter paths. Only now is the trap armed.
4. At the next boot the filter matches. WMI's provider host runs the consumer, so the backdoor's parent process is WMI, often as SYSTEM.
5. Defences: the ASR rule 'Block persistence through WMI event subscription' blocks creation; Sysmon 19 to 21 and process trees with a WMI parent detect it.

```
# Read-only hunt for permanent WMI subscriptions (elevated, on a lab machine)
Get-CimInstance -Namespace root/subscription -ClassName __EventFilter |
  Select-Object Name, Query
Get-CimInstance -Namespace root/subscription -ClassName __EventConsumer |
  Select-Object Name, CimClass
Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding |
  Select-Object Filter, Consumer

# Sysmon WMI events (19 filter, 20 consumer, 21 binding)
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=19,20,21} -MaxEvents 20

# Is the ASR rule for WMI persistence configured? (GUID from Microsoft's ASR reference)
(Get-MpPreference).AttackSurfaceReductionRules_Ids -contains 'e6db77e5-3df2-4cf1-b95a-636979351e5b'
```
*Subscriptions live in the root/subscription namespace. On a clean workstation the list is usually short, so each entry is worth explaining.*

**Remote WMI execution, as telemetry.** When a command arrives by WMI, the new process's parent is the WMI Provider Host, not a shell. So a process tree that shows `WmiPrvSE.exe` starting `cmd.exe` or `powershell.exe` on a workstation is a classic hunting lead; on management servers it may be normal, so baseline first. On the network side, DCOM on 135 or WinRM on 5985 and 5986 between ordinary workstations is unusual.

**Other WMI telemetry.** WMI writes its own activity through ETW. Microsoft documents a `Microsoft-Windows-WMI-Activity` **Trace** log that is off by default and can be enabled in Event Viewer or with `wevtutil sl Microsoft-Windows-WMI-Activity/Trace /e:true`; it is detailed and noisy, suited to investigations rather than permanent collection.

> **tip:** The ASR rule "Block persistence through WMI event subscription" is one of Microsoft's three *standard protection* rules, recommended in Block mode without extensive testing, with one stated exception: test it in Audit mode first if you use Microsoft Configuration Manager (Microsoft's on-premises tool for deploying software and settings to Windows fleets), whose client "relies heavily on WMI".

**Quiz:** Sysmon logs events 19, 20 and 21 within a minute on a finance laptop, naming a CommandLineEventConsumer. What is this most likely to be?
A. A permanent WMI event subscription being created (T1546.003)
B. Normal Windows Update activity
C. An installer registering a temporary WMI event query
D. Sysmon restarting after a crash

*Answer:* A. A permanent WMI event subscription being created (T1546.003). Events 19, 20 and 21 are filter, consumer and binding registration. Together, with a command-line consumer, they describe a full permanent subscription. Legitimate ones are rare on workstations, so investigate who created it.

**Quiz:** WMIC has been removed from your Windows 11 24H2 fleet. Does that remove WMI as a lateral movement channel?
A. Yes, WMI no longer works without WMIC
B. Yes, because DCOM was removed at the same time
C. No: only the command-line tool is gone; WMI itself is unchanged
D. No, but WMI now only works locally

*Answer:* C. No: only the command-line tool is gone; WMI itself is unchanged. Microsoft is explicit that the deprecation and removal apply only to the WMIC command-line utility and that WMI itself is not affected. Detection must still watch WmiPrvSE child processes and remote DCOM and WinRM traffic.

## Lesson 9: Application control I: allowlisting and AppLocker

**Plain idea.** Antivirus and EDR start from *default allow*: everything runs unless something looks bad. **Application control** flips that. In Microsoft's words, it changes Windows "from a place where all code runs unless your AV solution confidently predicts it's bad, to one where code runs only if your policy says so". An **allowlist** names what may run; everything else is refused. Tiny example: if the policy allows only programs in `C:\Program Files` and signed by known publishers, an `invoice.exe` saved to Downloads simply does not start, whatever it contains.

Microsoft notes that government agencies such as the Australian Signals Directorate frequently cite application control as one of the most effective defences against executable-file malware. It is also the control windows-for-security pointed to for PowerShell, where execution policy is not a security boundary.

**AppLocker** arrived in Windows 7 and is configured by Group Policy, MDM (mobile device management: settings pushed to devices from a service such as Microsoft Intune) or PowerShell. Its rules live in **rule collections**: executables, scripts, Windows Installer files, DLLs, and packaged apps with their installers. Each rule uses one of three **conditions**:
- **Publisher**: attributes from the file's digital signature (publisher, product, file name, version). Survives updates, so Microsoft recommends it for signed software.
- **Path**: a folder or file location, which "also affects any subdirectories unless explicitly exempted".
- **File hash**: the file's Authenticode hash; exact, but must be updated with every new version.

Rules can target users or groups, and rules can carry **exceptions** (Microsoft's example: allow all Windows binaries except `regedit.exe`). AppLocker needs the **Application Identity** service (`appidsvc`) running to enforce.

**Audit before enforce.** Each collection can run in **audit only** mode (everything runs, but would-be blocks are logged) or **enforce rules** mode. The logs live under `Applications and Services Logs > Microsoft > Windows > AppLocker`:
- **8002 / 8005**: an EXE or DLL / a script or MSI was allowed.
- **8003 / 8006**: allowed, but *would have been prevented* if enforced (audit mode only).
- **8004 / 8007**: prevented from running (enforce mode only).

A month of 8003 events is an inventory of everything your users run that the draft policy forgot; in enforce mode, 8004 is an alert-worthy event.

```
from fnmatch import fnmatch

# Simplified AppLocker executable rules: allow path rules plus exceptions.
# Default-style rules: everything under the Windows and Program Files folders.
allow = [r"C:\Windows\*", r"C:\Program Files\*"]
exceptions = []                      # version 1: no exceptions

def decide(path):
    p = path.lower()
    if any(fnmatch(p, x.lower()) for x in exceptions):
        return "blocked (exception)"
    if any(fnmatch(p, a.lower()) for a in allow):
        return "allowed"
    return "blocked (no rule)"       # default deny: nothing matched

tests = [r"C:\Windows\System32\notepad.exe",
         r"C:\Users\ana\Downloads\invoice.exe",
         r"C:\Windows\Temp\invoice.exe"]   # Users can write here

print("v1:")
for t in tests: print(" ", t, ":", decide(t))

exceptions = [r"C:\Windows\Temp\*"]    # version 2: close the writable folder
print("v2:")
for t in tests: print(" ", t, ":", decide(t))

# Output:
# v1:
#   C:\Windows\System32\notepad.exe : allowed
#   C:\Users\ana\Downloads\invoice.exe : blocked (no rule)
#   C:\Windows\Temp\invoice.exe : allowed
# v2:
#   C:\Windows\System32\notepad.exe : allowed
#   C:\Users\ana\Downloads\invoice.exe : blocked (no rule)
#   C:\Windows\Temp\invoice.exe : blocked (exception)
```
*A simplified path-rule model. Version 1 mimics the default 'everything under the Windows folder' rule; version 2 adds an exception for a folder users can write to.*

**The hole in the defaults, and why it matters.** AppLocker's wizard offers **default rules** so Windows keeps working, including one that allows every `.exe` in the Windows folder by path. Microsoft's own page warns that `C:\Windows\Temp` grants the Users group *create files* and *traverse/execute*. So with the default path rule, any user can copy a program there and it is allowed. That is the **vulnerable** configuration in version 1.

The **fix** in version 2 adds an exception for that folder, which works because exceptions are evaluated against the allow rule that would otherwise match. But treat it as a patch, not a design: an exception closes only the writable folders you know about. The durable fixes are publisher rules (the attacker cannot sign as Microsoft) and App Control for Business, next lesson. And audit the folders: `Get-AppLockerFileInformation` and `Test-AppLockerPolicy` let you check what a policy would do with real files.

**Animation: How AppLocker decides on one launch**
1. A user starts a program. Windows asks AppLocker (through the Application Identity service) before the process runs.
2. AppLocker first checks explicit deny rules (by publisher, path or hash). Microsoft documents that a deny takes precedence over any allow and cannot be overridden.
3. Then allow rules. A rule's exceptions are checked too: a file matching an exception is not covered by that allow rule.
4. No rule matches: the default is deny. That is what makes this an allowlist.
5. Audit mode: blocked files still run, and event 8003 records the would-be block. Enforce mode: they are stopped, and 8004 is written.

```
# Read-only AppLocker checks (lab machine)
Get-AppLockerPolicy -Effective -Xml                    # the policy actually in force
Get-Service AppIDSvc                                   # must be running to enforce

# Would the effective policy let these users' downloads run?
Get-AppLockerPolicy -Effective -Xml | Out-File .\effective.xml
Get-ChildItem C:\Users\*\Downloads\*.exe | Test-AppLockerPolicy .\effective.xml -User Everyone

# Recent would-be blocks (audit) and blocks (enforce) for EXE and DLL files
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-AppLocker/EXE and DLL'; Id=8003,8004} -MaxEvents 20
```
*Test-AppLockerPolicy answers 'what would happen' for real files without running them.*

> **warn:** Microsoft states AppLocker is "a defense-in-depth security feature and not considered a defensible Windows security feature": it does not meet Microsoft's servicing criteria, so a bypass is not treated as a vulnerability. Use it to raise the bar and to control what users run; use App Control for Business where you need a security boundary.

**Quiz:** Your draft AppLocker policy has run in audit mode for two weeks. Which events tell you what the policy would have broken?
A. 8002 and 8005
B. 8004 and 8007
C. 4688 and 4689
D. 8003 and 8006

*Answer:* D. 8003 and 8006. 8003 (EXE or DLL) and 8006 (script or MSI) mean 'allowed, but would have been prevented if enforced', and appear only in audit mode. 8004 and 8007 are actual blocks in enforce mode; 8002 and 8005 are allows.

**Quiz:** A path rule allows `C:\Windows\*`. Why is that weaker than a publisher rule for Microsoft-signed binaries?
A. Some folders under `C:\Windows` are writable by ordinary users, so their files would be allowed
B. Path rules are slower to evaluate
C. Publisher rules also block Microsoft Office
D. Path rules only work for DLLs

*Answer:* A. Some folders under `C:\Windows` are writable by ordinary users, so their files would be allowed. A path rule trusts a location. Microsoft's default-rules page names `C:\Windows\Temp` as user-writable, so a path rule over the Windows folder lets users run their own files from there. A publisher rule trusts a signature the user cannot forge.

## Lesson 10: Application control II: App Control for Business, drivers and LOLBins

**Plain idea.** **App Control for Business** is Windows' stronger application control. It was first released with Windows 10 as part of *Device Guard* under the name *configurable code integrity*, and was long known as **WDAC** (Windows Defender Application Control); Microsoft now uses the new name, and the terms Device Guard and configurable code integrity survive only when deploying policies through Group Policy. **Code integrity** is the Windows component that checks signatures before code loads, in the kernel, so App Control covers **drivers** as well as applications.

The key differences from AppLocker, in Microsoft's comparison: App Control "was designed as a security feature under the servicing criteria" (bypasses are vulnerabilities Microsoft fixes), and its policy applies to the **whole device**, all users, rather than per user or group. Microsoft's advice: use App Control where you can, and AppLocker only for per-user rules on shared machines or older systems; AppLocker still gets security fixes but no new features.

**What a rule can trust.** Microsoft lists:
- attributes of the **code-signing certificate** (signer rules);
- signed file metadata such as original file name and version, or the file **hash**;
- the reputation of the app according to the **Intelligent Security Graph** (ISG), Microsoft's cloud reputation service;
- the **managed installer**: files written by a trusted deployment tool (for example Configuration Manager or Intune) are trusted automatically;
- the **path** (from Windows 10 1903);
- the **process that launched** the file.

App Control also reaches past programs: scripts, MSI installers and interactive PowerShell, which runs in **Constrained Language Mode**, PowerShell's restricted language mode for code the policy does not trust.

**Events.** In `Microsoft-Windows-CodeIntegrity/Operational`: **3076** is the main *audit* block event (would have been blocked), **3077** the main *enforced* block event, **3089** carries signature details for each block (an unsigned file shows TotalSignatureCount 0), and **3099** means a policy was loaded. Scripts and MSIs are reported in the AppLocker MSI and Script log as **8028** (audit) and **8029** (enforce). Note that App Control logs blocks, not allows; allow events exist only as optional diagnostics for managed installer and ISG decisions.

**Smart App Control** is the consumer edition of the same engine, introduced in Windows 11 22H2: it runs only signed code or code the cloud service predicts is safe. It starts in evaluation mode and, on enterprise-managed devices, switches itself off within 48 hours unless the user turned it on. Microsoft suggests its policy as a starting point for an organisation's own App Control policy.

**Animation: Rolling out App Control: audit, read, fix, enforce**
1. Week 0 to 2: deploy the policy in audit mode to a pilot ring. Nothing is blocked; every would-be block writes 3076 (files) or 8028 (scripts).
2. Weeks 1 to 3: read the 3076 and 3089 events. Each one is an app your policy forgot, or a file that should never run. Add signer or managed-installer rules for the first kind.
3. Week 3 to 5: enforce on the pilot, audit on the wider fleet. 3077 events from the pilot are now real blocks, and users report what broke.
4. Week 5 onward: enforce everywhere. From now on 3077 is a security signal, and every policy change goes through the same audit step. Illustrative schedule; real rollouts take as long as the app inventory requires.

**LOLBins: trusted programs that run what you give them.** A **LOLBin** (living-off-the-land binary) is a legitimate, signed Windows program that can be made to run attacker-supplied code; ATT&CK files this as [System Binary Proxy Execution (T1218)](https://attack.mitre.org/techniques/T1218/). A signer rule that trusts "everything Microsoft signed" also trusts these. So Microsoft publishes **recommended block rules**: programs to deny unless you need them, including `mshta.exe`, `msbuild.exe`, `wmic.exe`, `cscript.exe`, `wscript.exe`, debuggers such as `windbg.exe` and `cdb.exe`, and WSL (Windows Subsystem for Linux) components. The reason is the same for each: they accept code or scripts as input and would let an attacker run arbitrary code under a trusted signature.

**Drivers.** Windows only loads signed kernel drivers, so attackers bring a **legitimately signed but vulnerable** driver instead (the EDR-killer lesson shows why). Microsoft maintains a **vulnerable driver blocklist**: since the Windows 11 2022 update it is on by default for all devices, it is also enforced whenever **memory integrity** (HVCI, hypervisor-protected code integrity) or Smart App Control is on, and HVCI is on by default for most new Windows 11 devices. Microsoft updates the list quarterly and ships it in monthly updates, and publishes a fuller version you can deploy as an App Control policy. A blocked driver that is already running stays loaded until a reboot.

```
# Read-only App Control checks (lab machine, elevated)
CiTool.exe -lp                         # list active App Control policies (--list-policies)

# Audit-mode would-be blocks (3076), enforced blocks (3077), policy loads (3099)
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-CodeIntegrity/Operational'; Id=3076,3077,3099} -MaxEvents 30 |
  Select-Object TimeCreated, Id, Message

# Is memory integrity (HVCI) running? 2 in this list means hypervisor-enforced code integrity
(Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard).SecurityServicesRunning
```
*CiTool is included in Windows starting with Windows 11 22H2 and Windows Server 2025. SecurityServicesRunning lists running VBS (virtualization-based security) services (1 is Credential Guard, 2 is memory integrity).*

> **key:** Allowlisting answers "should this code run at all?", a question EDR never asks. Start in audit, read every 3076, block LOLBins you do not need, keep the driver blocklist on, and then treat every 3077 as a signal.

**Quiz:** A policy trusts every file signed by Microsoft. Why does Microsoft still recommend explicitly blocking `mshta.exe` and `msbuild.exe` on most machines?
A. They are unsigned
B. They are signed and trusted, but run code supplied as input
C. They are deprecated and no longer work
D. They can only run on servers

*Answer:* B. They are signed and trusted, but run code supplied as input. These are LOLBins: legitimate, signed binaries that execute supplied code. A signer rule cannot tell good input from bad, so Microsoft's recommended block rules deny them unless a business need exists.

**Quiz:** Your App Control policy runs in enforce mode and you see a 3076 event on one laptop. What does that tell you?
A. The file was blocked
B. The policy failed to load
C. That laptop is still running an audit-mode policy
D. The file was allowed by the ISG

*Answer:* C. That laptop is still running an audit-mode policy. 3076 is written only for audit-mode policies; enforced blocks are 3077. A 3076 on a machine you believe is enforced means a policy there is in audit mode, which is worth checking with CiTool -lp and event 3099.

## Lesson 11: Attack surface reduction rules: blocking risky behaviours

**Plain idea.** Some behaviours are almost never legitimate on an office laptop: Word starting a command shell, an email client dropping a script, a program reading LSASS memory. **Attack surface reduction (ASR) rules** are switches in Microsoft Defender Antivirus that block such behaviours outright, whatever the file. Microsoft's own list of targets: "launching scripts that download files, running obfuscated scripts, and injecting code into other processes". ASR rules are a Windows-only Defender Antivirus feature (any edition with Defender, including Home), configured locally with PowerShell or centrally through Intune, Configuration Manager or Group Policy; they are not available on Linux or macOS.

**Each rule has a GUID and a mode.** The modes and their codes:
- **0 Disabled** and **5 Not configured** (the latter avoids conflicts between policies);
- **1 Block**;
- **2 Audit**: evaluated as if blocking, but only logged;
- **6 Warn**: blocked, but the user may click *Unblock* for 24 hours (Microsoft now requires admin approval for that option on recent platform versions).

**Standard protection rules.** Microsoft names three to enable in Block mode without extensive testing: *Block abuse of exploited vulnerable signed drivers* (`56a863a9-...`), *Block credential stealing from the Windows local security authority subsystem* (`9e6c4e1f-...`) and *Block persistence through WMI event subscription* (`e6db77e5-...`). Others, such as *Block all Office applications from creating child processes* (`d4f940ab-...`), should go through Audit first, because some line-of-business apps really do spawn processes.

**Animation: Word tries to start PowerShell under an ASR rule**
1. A macro in a document asks Word to start powershell.exe. The request reaches Defender's ASR engine before the process is created.
2. Audit mode (2): the child is allowed, and event 1122 records that the rule would have blocked it.
3. Block mode (1): the same request is refused. Event 1121 records a rule firing in block mode, and the user sees a notification.
4. With Defender for Endpoint, the block also appears in the console as an Asr...Blocked action and, for many rules, an alert. The macro's other actions still need investigating.

```
# Two parallel lists, as Get-MpPreference returns them on a sample laptop
ids     = ["d4f940ab-401b-4efc-aadc-ad5f3c50688a",
           "9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2",
           "e6db77e5-3df2-4cf1-b95a-636979351e5b",
           "56a863a9-875e-4185-98a7-b882c64b5ce5"]
actions = [2, 1, 0, 6]

NAMES = {   # from Microsoft's ASR rules reference
    "d4f940ab-401b-4efc-aadc-ad5f3c50688a": "Office apps creating child processes",
    "9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2": "Credential stealing from LSASS",
    "e6db77e5-3df2-4cf1-b95a-636979351e5b": "Persistence via WMI event subscription",
    "56a863a9-875e-4185-98a7-b882c64b5ce5": "Abuse of vulnerable signed drivers",
}
MODES = {0: "Disabled", 1: "Block", 2: "Audit", 5: "Not configured", 6: "Warn"}

for rule, act in zip(ids, actions):
    print(f"{MODES[act]:<8} {NAMES[rule]}")

# Output:
# Audit    Office apps creating child processes
# Block    Credential stealing from LSASS
# Disabled Persistence via WMI event subscription
# Warn     Abuse of vulnerable signed drivers
```
*Get-MpPreference returns two parallel lists, rule GUIDs and their actions. This sample decodes them using Microsoft's GUID reference and mode codes.*

```
# Show configured ASR rules and their modes (from Microsoft's documentation)
$p = Get-MpPreference
0..([math]::Min($p.AttackSurfaceReductionRules_Ids.Count,$p.AttackSurfaceReductionRules_Actions.Count)-1) |
  % {[pscustomobject]@{Id=$p.AttackSurfaceReductionRules_Ids[$_];Action=$p.AttackSurfaceReductionRules_Actions[$_]}}

# Put one rule into Audit without touching the others (Add- appends; Set- overwrites all rules)
Add-MpPreference -AttackSurfaceReductionRules_Ids d4f940ab-401b-4efc-aadc-ad5f3c50688a -AttackSurfaceReductionRules_Actions AuditMode

# Block (1121) and audit (1122) events
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Windows Defender/Operational'; Id=1121,1122} -MaxEvents 20
```
*Run on a lab VM. Note the documented trap: Set-MpPreference replaces every configured rule, Add-MpPreference adds.*

**Rule details that change how you read events.**
- The LSASS rule *blocks access to LSASS memory, not processes*: an event naming `svchost.exe` means that process was denied a memory read, which Microsoft says can often be ignored. It also says the rule adds nothing if LSA protection is already on, because the two work similarly.
- The vulnerable-driver rule stops an app **writing** a known vulnerable signed driver to disk; it does not stop a driver already on the machine from loading. That is the job of the driver blocklist from the last lesson.
- The Office child-process rule is enforced only if Office is installed in the Program Files folders.

> **warn:** Exclusions are the quiet failure. Microsoft warns that excluding files or folders "can severely reduce ASR rule protection" and that excluded files run with **no reports or events recorded**. An exclusion for a whole folder such as a user-writable tools directory turns a rule off for anything an attacker can drop there.

**Quiz:** You enable 'Block all Office applications from creating child processes' in Audit mode. Over a week, which event shows how often it would have fired?
A. 1121
B. 5007
C. 4688
D. 1122

*Answer:* D. 1122. 1122 is the audit-mode event (Microsoft lists 1122, 1125, 1132 and 1134 for audit detections); 1121 is a rule firing in block mode. 5007 is a Defender configuration change.

**Quiz:** An admin runs `Set-MpPreference` with one GUID and action Enabled to turn on a single new rule. What happens to the five rules configured earlier on that machine?
A. They stay as they were
B. They are replaced: Set-MpPreference overwrites the existing rule list with the values given
C. They switch to Audit
D. They switch to Warn

*Answer:* B. They are replaced: Set-MpPreference overwrites the existing rule list with the values given. Microsoft documents that Set-MpPreference overwrites existing ASR rules and modes; Add-MpPreference appends without affecting existing values. A one-line Set can silently disable protections.

## Lesson 12: Credential hardening: LAPS, LSA protection and Credential Guard

**Plain idea.** If every laptop's local Administrator account has the same password, stealing it once opens every laptop. Microsoft's LAPS page says exactly this: shared local admin passwords are something "bad actors can exploit to move laterally". In windows-for-security you saw that NTLM accepts a password **hash** as proof (pass the hash), so one dumped hash from one machine is as good as the password on all of them.

**LAPS** (Local Administrator Password Solution) gives every machine its own random local admin password, rotates it, and stores it in a directory where only authorised admins can read it.

**Animation: One stolen local admin password, before and after LAPS**
1. Before: six laptops, one shared local Administrator password. Every cell is the same secret.
2. An intruder dumps credentials on laptop 1. With NTLM, the hash alone works, and it works everywhere.
3. After LAPS: each machine has its own random password, backed up to AD or Entra ID. (Six letters shown for space; real ones are long.)
4. The same dump on laptop 1 now unlocks only laptop 1, and its password is rotated by age or after an admin uses it.

**Windows LAPS in practice.** It is built into Windows and Windows Server since the **April 11, 2023** updates; nothing to install. Key facts from Microsoft's documentation:
- A device backs up its password to **Active Directory** or **Microsoft Entra ID** (Microsoft's cloud directory), never both; hybrid-joined devices choose one.
- **PasswordAgeDays** defaults to 30 (maximum 365; minimum 7 when backing up to Entra ID).
- **Post-authentication actions**: after someone signs in with the managed account, Windows LAPS can reset the password (optionally also ending that account's sessions, or rebooting) once a grace period passes; the delay defaults to 24 hours.
- Passwords stored in AD can be **encrypted**, which requires domain functional level 2016 or later.
- The older **legacy Microsoft LAPS** (2016) is deprecated; Windows 11 23H2 and later block its installer. Its emulation mode stores passwords in AD **in clear text**, so treat it as temporary.

Admins read a password with `Get-LapsADPassword`; events go to `Microsoft > Windows > LAPS > Operational`.

```
# Read-only LAPS and credential-protection checks (lab domain, elevated)
Get-LapsADPassword -Identity LAPSCLIENT           # Account, Password (SecureString), PasswordUpdateTime, ExpirationTimestamp, Source
Get-WinEvent -LogName 'Microsoft-Windows-LAPS/Operational' -MaxEvents 10

# Is Credential Guard running? (1 in the list = Credential Guard)
(Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard).SecurityServicesRunning
# WinInit event 13: "Credential Guard (LsaIso.exe) was started and will protect LSA credentials"
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Wininit'; Id=13,14} -MaxEvents 5
```
*Microsoft says not to judge Credential Guard by whether LsaIso.exe shows in Task Manager; use msinfo32, the WMI class or WinInit events 13 and 14.*

**Credential Guard, beyond the default.** From windows-for-security: it uses VBS (virtualization-based security) to keep NTLM hashes, Kerberos ticket-granting tickets and saved domain credentials in an isolated process, `LsaIso.exe`, that even admin malware in the normal OS cannot read. In practice:
- **Default on** since Windows 11 22H2 and Windows Server 2025 for domain-joined, non-domain-controller machines that meet the requirements and are licensed (Enterprise and Education editions), and **without UEFI lock**, so an admin can switch it off remotely. UEFI lock, recommended by Microsoft, stops a registry change from disabling it.
- If it was explicitly disabled before the upgrade, it stays disabled.
- It **breaks** apps that need Kerberos DES encryption, unconstrained delegation (a server may reuse users' tickets anywhere), TGT extraction or NTLMv1 (the old first NTLM version), so test first.
- It does **not** protect the AD database on domain controllers or the local SAM (Security Accounts Manager) database. LAPS is still needed for the local admin account.

> **key:** These controls each close one path: LAPS stops one local password from opening every machine; LSA protection stops ordinary processes reading LSASS; Credential Guard keeps the most reusable secrets out of LSASS's reach entirely; the ASR LSASS rule covers machines that can run neither. Check they are actually running, not just configured. LSA protection (the RunAsPPL registry value) runs LSASS as a protected process light, so ordinary processes, even admin ones, cannot read its memory, and only Microsoft-signed plug-ins can load into it; audit mode first logs the plug-ins that would be refused (Code Integrity events 3065 and 3066), and a vulnerable driver (lesson 14) can still strip the protection.

**Quiz:** An intruder dumps the local Administrator hash on one LAPS-managed laptop. What does LAPS change about their next step?
A. Nothing, LAPS only protects domain accounts
B. LAPS blocks pass-the-hash for every local account
C. The hash works only on that laptop, and only until the next rotation
D. LAPS encrypts LSASS memory

*Answer:* C. The hash works only on that laptop, and only until the next rotation. LAPS gives each device a unique, rotated local admin password, so a hash from one machine does not authenticate to the others. It does not protect LSASS itself; that is LSA protection's and Credential Guard's job.

**Quiz:** A new Windows 11 23H2 Enterprise laptop joins the domain and meets the hardware requirements. Nobody configured Credential Guard. What is its likely state?
A. Running by default, without UEFI lock
B. Off, it must always be enabled manually
C. Running with UEFI lock that cannot be removed
D. Running only for local accounts

*Answer:* A. Running by default, without UEFI lock. Microsoft documents default enablement on Windows 11 22H2 and later for domain-joined, licensed devices meeting the requirements, unless explicitly disabled, and notes the default is without UEFI lock so admins can disable it remotely.

## Lesson 13: What EDR can and cannot see

**Plain idea.** A sensor sees what happens **on the machine it runs on**, through the doors the operating system gives it. Everything else is a blind spot, and attackers choose their path with that in mind. Tiny example: an intruder who logs in to a VPN appliance and then to a file server with stolen credentials may run nothing unusual on any endpoint that has a sensor. Each step looks like an admin at work.

**What a well-configured sensor sees**: process starts with command lines and parents; file and registry writes; network connections with the owning process; handle requests between processes (LSASS access); image and driver loads; script content handed to AMSI; and the ETW streams the product subscribes to.

**What it cannot see, or sees badly.**
- **Devices with no sensor**: unmanaged laptops, contractors' machines, printers, network appliances, VPN gateways and firewalls.
- **Behaviour that looks normal**: CISA, NSA and FBI described Volt Typhoon, a Chinese state-sponsored group, as rarely using malware after access, relying instead on hands-on-keyboard commands and built-in Windows tools ("LOLBins"), a style called **living off the land** ([advisory AA24-038A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a)). Their joint guidance notes many organisations lack the logging and baselines that would separate this from admin work.
- **Contents of encrypted traffic**: the sensor sees that a process connected to a host, not what the TLS session carried.
- **What the config leaves out**: an empty Sysmon event 10 filter, an excluded folder, an ASR exclusion.
- **Activity in cloud services and identity providers**: a mailbox rule created through a web portal touches no endpoint.
- **A sensor that has been blinded or stopped**: the next lesson.

**Animation: One intrusion path, and where sensors are**
1. The intrusion starts on a VPN appliance at the edge. Appliances run vendor firmware: no EDR sensor, often only their own logs.
2. With stolen credentials the intruder signs in to a file server. The EDR sees a normal-looking logon and built-in tools: living off the land.
3. They create a mail forwarding rule in the cloud mail service. No endpoint process is involved; only the cloud audit log records it.
4. Finally they run a tool on a workstation. Here the sensor sees process, handles and network: the first step an EDR alone would flag.
5. Joining the edge logs, the cloud audit log and the endpoint telemetry into one story is the problem XDR and the SOC exist to solve (last lesson).

**Other operating systems use other doors.** On **Linux**, sensors increasingly use **eBPF**: small programs the kernel verifies and runs at hook points, with no custom kernel module. (BPF originally stood for Berkeley Packet Filter; the eBPF project now says the acronym "no longer makes sense" and treats eBPF as a standalone name.) Microsoft Defender for Endpoint on Linux, for example, moved its supplementary events from the audit subsystem (auditd) to an eBPF sensor, citing stability and performance, and no longer supports auditd for this role. On **macOS**, Apple's **Endpoint Security** framework is a C API through which a client either authorises pending events (it can allow or deny, say, a process execution) or receives notifications of events that already happened. Both designs keep vendor code out of the kernel, which matters for the CrowdStrike lesson.

**Predict:** Your EDR console shows a sensor on a server as 'healthy' with its last check-in two minutes ago, but no process events for six hours on a busy server. What could explain it, and why does it matter?

*Answer:* Several things, and all deserve a ticket: an exclusion or policy that filters that server's events; a broken event provider or ETW session on the host; or deliberate tampering in which the sensor's service still reports health while its event sources are blinded. Heartbeat proves the agent can talk, not that it can see. Mature teams alert on **telemetry volume dropping to zero** per host, not just on agents going offline.

> **warn:** "We have EDR on 98 percent of endpoints" is a coverage figure, not a security figure. Ask which 2 percent are missing (often the oldest servers), which events each policy actually collects, and which systems in the intrusion path (edge devices, cloud, identity) have no endpoint at all.

**Quiz:** An attacker uses only built-in tools (net for accounts and shares, wmic, and ntdsutil, the Active Directory database tool) with valid admin credentials. Why is this hard for an EDR?
A. EDR cannot record built-in tools
B. The telemetry is recorded, but each action looks like normal administration
C. Built-in tools disable EDR automatically
D. Windows hides admin activity from all sensors

*Answer:* B. The telemetry is recorded, but each action looks like normal administration. The sensor still records the processes and command lines. The difficulty is deciding they are malicious: CISA's living-off-the-land guidance notes that many organisations lack the capabilities to tell such activity from normal administration, which is why baselines of admin behaviour matter.

**Quiz:** Which of these would an endpoint sensor on employees' laptops record?
A. A forwarding rule created in cloud webmail from the attacker's own browser
B. A login to the company VPN appliance
C. The content of a TLS connection to a web server
D. powershell.exe on a laptop opening a handle to lsass.exe

*Answer:* D. powershell.exe on a laptop opening a handle to lsass.exe. Process-to-process handle requests on a monitored host are exactly what sensors record. The webmail rule and VPN login happen on systems with no sensor, and TLS content is encrypted; only metadata such as the destination is visible.

## Lesson 14: Tampering and EDR killers: SUNBURST, BYOVD and AuKill

**Plain idea.** If the sensor is the defender's eyes, the attacker's first move with admin rights is often to close them. ATT&CK groups this as [Disable or Modify Tools (T1685)](https://attack.mitre.org/techniques/T1685/), tactic *Defense Impairment*: stopping services, killing processes, changing configuration and registry keys, preventing updates, and "more advanced techniques" that use legitimate drivers to make tools non-functional or target specific defences such as Sysmon. Since 2026 its sub-techniques include clearing Windows event logs (T1685.005).

This lesson studies two real cases from the defender's side: what was done, what traces it left, and what stops it.

**Case 1: SUNBURST checks for security tools (2020).** The backdoor hidden in SolarWinds Orion updates (you met its WMI persistence in an earlier lesson) carried lists of process, service and driver names it treated as dangerous. Mandiant's analysis explains that to hide the strings, the authors stored only **hashes**: a 64-bit FNV-1a hash (Fowler-Noll-Vo, a fast non-cryptographic hash) of each lowercase name, XORed with a fixed number. Checking a name against the list is cheap; reading the list is hard. The community later brute-forced every hash, and Mandiant published the decoded list. It includes `sysmon`, `sysmon64`, `windefend` (the Microsoft Defender Antivirus service) and `csagent` (CrowdStrike's sensor).

```
def sb_hash(name):
    h = 0xcbf29ce484222325            # FNV-1a 64-bit offset basis
    for b in name.lower().encode():
        h ^= b
        h = (h * 0x100000001b3) % 2**64   # FNV 64-bit prime
    return h ^ 6605813339339102567     # SUNBURST's extra XOR

for svc in ["sysmon", "sysmon64", "windefend", "notepad"]:
    print(svc, sb_hash(svc))

# Output:
# sysmon 14111374107076822891
# sysmon64 3538022140597504361
# windefend 917638920165491138
# notepad 4112199263910963157
```
*Reproducing three entries from Mandiant's published SUNBURST hash list. This is the analyst's side: hashing candidate names to read a blocklist.*

**What SUNBURST did on a match.** If a blocklisted **process or driver** was present, it paused and checked again later. If a blocklisted **service** was present, it set the registry value `HKLM\SYSTEM\CurrentControlSet\services\<name>\Start` to **4** (`SERVICE_DISABLED`), so the tool would not start after the next reboot, and recorded which services it had disabled in its own config value `ReportWatcherPostpone`. Mandiant advised responders to decode that value to learn which defences were switched off.

**Defender view.** A security service's `Start` value changing to 4 is a registry value write: Sysmon event 13 records the value for DWORD types, and an EDR's registry callback sees it too. A sensor that never comes back after a reboot is an alert in its own right.

**Case 2: BYOVD and AuKill (2023).** Windows only loads signed drivers, and protected processes resist even admins. So attackers **bring their own vulnerable driver** (BYOVD): a legitimately signed driver with a flaw or a dangerous feature, loaded by an admin, then used from the kernel to do what user mode cannot, such as terminating protected security processes.

Sophos, a security vendor, [reported](https://www.sophos.com/en-us/blog/aukill-edr-killer-malware-abuses-process-explorer-driver/) **AuKill** in April 2023: a tool that drops an outdated driver used by version 16.32 of Process Explorer (a free Microsoft process viewer) as `PROCEXP.SYS`, a driver Sophos notes was "both created by and signed by Microsoft". It needs admin rights, installs itself as a service, and runs threads that keep security processes and services from coming back. Sophos saw it in at least three ransomware incidents in early 2023, before Medusa Locker (January and February) and LockBit (February) ransomware, and traced its core technique to **Backstab**, an open-source tool published in June 2021.

**Animation: An EDR killer on one host, and the traces it leaves**
1. The intruder already has admin rights (earlier steps: phishing, credential theft). Admin is required: BYOVD is a post-compromise technique.
2. A vulnerable signed driver is written to disk and a kernel service is created for it. Traces: file write (Sysmon 11), new service (7045), driver load (Sysmon 6).
3. From the kernel, the tool terminates security processes and keeps them from restarting. The sensor stops sending.
4. The console shows the agent silent. If nobody acts on that gap, the way is clear: in the reported AuKill cases, ransomware followed.
5. Prevention moves the whole chain left: the vulnerable driver blocklist or HVCI stops the load, the ASR driver rule stops the write, and tamper protection resists setting changes. Illustrative timings.

**Defences against BYOVD, in order.**
1. **Keep admin rights rare**: every BYOVD tool needs them first. LAPS (the credential hardening lesson) and keeping privileged accounts off ordinary workstations (windows-for-security) matter here.
2. **Block known vulnerable drivers**: Microsoft's blocklist (on by default since the Windows 11 2022 update, enforced with HVCI), the fuller blocklist as an App Control policy, and community lists such as [LOLDrivers](https://www.loldrivers.io/), a catalogue of vulnerable and malicious Windows drivers with hashes and detections.
3. **ASR rule** *Block abuse of exploited vulnerable signed drivers* to stop the driver being written to disk.
4. **Tamper protection** in Defender (stops apps, even admin ones, changing protections such as real-time scanning): a blocked attempt to change Defender settings is logged as event **5013**.
5. **Detect**: new kernel driver services (7045 with a kernel driver type), Sysmon 6 loads of drivers outside your known list, security services whose Start value changes, and any sensor whose telemetry stops.

> **warn:** Check your driver-load filter against this case. SwiftOnSecurity's config excludes event 6 for drivers whose signature contains `microsoft`. The driver AuKill abused was signed by Microsoft, so that exclusion would hide its load. Narrow exclusions to drivers you have inventoried, or match against a vulnerable-driver hash list instead of the signer.

**Blinding instead of killing.** A stopped sensor shows up as an agent going offline, so some tools leave the agent running and cut what it sees or sends instead. Four methods recur:
- **Kernel callback removal**: with a vulnerable driver, the tool deletes the sensor's process, thread and image-load callbacks (lesson 2) or switches off kernel event sources. [ESET reported](https://www.welivesecurity.com/2022/09/30/amazon-themed-campaigns-lazarus-netherlands-belgium/) the Lazarus Group doing this with a vulnerable Dell driver (CVE-2021-21551), turning off seven Windows monitoring mechanisms at once.
- **ETW patching in one process**: malware overwrites the start of the ETW write function in its own copy of `ntdll.dll`, so that process stops emitting user-mode events, such as the .NET runtime's assembly loads (lesson 3).
- **Network filters**: [EDRSilencer](https://www.trendmicro.com/en_us/research/24/j/edrsilencer-disrupting-endpoint-security-solutions.html), a red-team tool that Trend Micro saw attackers trying to use in October 2024, adds Windows Filtering Platform filters that block the sensor processes' outbound traffic, so the agent keeps running but its events never reach the console.
- **User-mode unhooking and indirect system calls**: the tool restores a clean copy of `ntdll.dll` over the sensor's hooks, or makes system calls without passing through the hooked functions; kernel callbacks still see the result.

The defence is the rule from lesson 13: alert when a host's telemetry volume drops or a driver outside your known list loads, not only when an agent goes offline.

**Quiz:** SUNBURST disabled blocklisted services by setting their Start value to 4 in the registry. When did the security tool actually stop?
A. Immediately
B. Never, Start is ignored by Windows
C. At the next reboot, because Start controls whether the service starts during system startup
D. When the user logged off

*Answer:* C. At the next reboot, because Start controls whether the service starts during system startup. Mandiant notes the change takes effect 'on the next power cycle'; the service was not explicitly stopped. A running tool could still be running at the time of the check, but would not come back after a reboot.

**Quiz:** Which control stops AuKill's outdated Process Explorer driver from loading if the file is already on disk?
A. The vulnerable driver blocklist or an App Control driver block policy
B. The ASR rule 'Block abuse of exploited vulnerable signed drivers'
C. Sysmon event 6
D. LAPS

*Answer:* A. The vulnerable driver blocklist or an App Control driver block policy. Microsoft's ASR reference says that rule prevents writing vulnerable signed drivers but does not stop an existing driver from loading; the blocklist or App Control policy prevents the load. Sysmon only records; LAPS manages passwords.

## Lesson 15: What kernel sensors cost: CrowdStrike Channel File 291 (July 2024)

**Plain idea.** Code in the kernel can see everything and is hard to kill, which is why sensors live there. The price is that a bug in it can stop the whole machine. On **19 July 2024**, a routine content update for the Windows sensor of Falcon, the EDR product of the security vendor CrowdStrike, made Windows hosts crash with a blue screen (BSOD). It was not a cyberattack, as [CISA confirmed](https://www.cisa.gov/news-events/alerts/2024/07/19/widespread-it-outage-due-crowdstrike-update) the same day while warning of phishing that exploited the outage. [Microsoft estimated](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/) that **8.5 million** Windows devices were affected, under one percent of all Windows machines.

The timeline from CrowdStrike's preliminary report: the update was released at **04:09 UTC** and reverted at **05:27 UTC**. Hosts running sensor 7.11 or later that were online in those 78 minutes and received it were affected; Mac and Linux hosts were not.

**Two kinds of content.** CrowdStrike's [preliminary post-incident report](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/) separates:
- **Sensor Content**: code shipped with each sensor release, including **Template Types**, sensor capabilities with predefined fields. Customers control when sensor versions deploy.
- **Rapid Response Content**: configuration data, not code, delivered as **Template Instances** in **Channel Files** so detection engineers can respond to new threats 'at operational speed' without a sensor release. A **Content Interpreter** on the sensor reads it; a **Content Validator** in the cloud checks it before publishing.

On 28 February 2024 sensor 7.11 introduced an **IPC Template Type** (IPC: interprocess communication) to detect attacks abusing named pipes (named channels that processes use to exchange data). Instances shipped in March and April worked. On 19 July two more were deployed; a bug in the Content Validator let one with problematic content through.

**The root cause**, from CrowdStrike's [technical root cause analysis](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf) (6 August 2024): the IPC Template Type **defined 21 input fields**, but the sensor code that fed it **supplied only 20**. Earlier instances and tests used a **wildcard** for the 21st field, and a wildcard never reads the input. The 19 July instance had a real matching value in the 21st field, so the Content Interpreter read the 21st entry of a 20-entry array: an **out-of-bounds read**. In user mode that would crash one program; in the kernel, Windows stops the machine, and because the driver loads at boot, many hosts crashed again on every restart until someone deleted the bad channel file by hand from Safe Mode or the recovery environment, often after typing in a BitLocker recovery key. The RCA notes it was a read, not an arbitrary write. Microsoft's analysis of the crash dump identified a read-out-of-bounds in `csagent.sys`, registered as a file system filter driver.

**Animation: Twenty inputs, a template that expects twenty-one**
1. The sensor builds 20 input values (indexes 0 to 19) for each IPC event. The template definition says there are 21.
2. Old instances: criterion 21 is a wildcard. The interpreter skips it without reading, so the missing value never matters. Tests passed.
3. 19 July instance: criterion 21 is a real value. The interpreter reads input index 20, beyond the end of the array.
4. In kernel mode an invalid memory read is not a catchable error for the system: Windows halts with a blue screen. The fix adds a bounds check and supplies all 21 inputs.

```
# A toy model of the Channel File 291 mismatch (CrowdStrike RCA, Aug 2024).
# The sensor builds 20 inputs; the template definition promises 21.
inputs = [f"field{i}" for i in range(20)]           # indexes 0..19

def match_v1(criteria):                               # before the fix
    for i, want in enumerate(criteria):
        if want == "*":                               # wildcard: never reads the input
            continue
        if inputs[i] != want:                         # reads input i
            return False
    return True

def match_v2(criteria):                               # after the fix: bounds check
    if len(criteria) > len(inputs):
        return False                                  # reject content, keep running
    return match_v1(criteria)

old = ["*"] * 21                                      # tested content: 21st is a wildcard
new = ["*"] * 20 + ["abc"]                       # July 19: a real value in the 21st

print("v1 old:", match_v1(old))
try:
    print("v1 new:", match_v1(new))
except IndexError as e:
    print("v1 new: IndexError:", e)
print("v2 new:", match_v2(new))

# Output:
# v1 old: True
# v1 new: IndexError: list index out of range
# v2 new: False
```
*A user-mode toy model. In Python the bad read raises IndexError; in a kernel driver written in C there is no such safety net.*

**What changed afterwards.** CrowdStrike's reports list: validating the number of input fields; a **runtime bounds check** in the Content Interpreter; correcting the IPC Template Type to supply 21 inputs; testing non-wildcard criteria; and, for Rapid Response Content, **staggered deployment** starting with a **canary** (a small first group whose health is watched before wider rollout), plus giving customers control over when and where such updates land.

**The platform question.** In a July 2024 post, Microsoft's David Weston (vice president for enterprise and OS security) explained why security vendors use kernel drivers: system-wide visibility and early boot loading, potential performance benefits, and tamper resistance. It also listed what Windows offers in user mode (ETW events, AMSI, protected processes, virtualization-based security). In June 2025 Microsoft [announced](https://blogs.windows.com/windowsexperience/2025/06/26/the-windows-resiliency-initiative-building-resilience-for-a-future-ready-enterprise/), as part of its Windows Resiliency Initiative (its programme to make Windows more reliable after the outage), a private preview for the following month of a Windows endpoint security platform for selected partners in the Microsoft Virus Initiative (MVI, its programme for antimalware vendors) so that antivirus and endpoint protection "can run in user mode just as apps do". Linux eBPF and macOS Endpoint Security, from the visibility lesson, follow the same direction.

> **key:** Kernel sensors trade safety for visibility and tamper resistance. Content updates that the kernel interprets need the same discipline as code: validation that matches the code, bounds checks, and staged rollout with a canary, because a fleet-wide push is a fleet-wide blast radius.

**Quiz:** Why did earlier IPC Template Instances work in production, although the 20 vs 21 mismatch existed since February?
A. They were never deployed
B. They ran only on Linux
C. Windows patched the bug in March
D. They used a wildcard for the 21st criterion, so the missing input was never read

*Answer:* D. They used a wildcard for the 21st criterion, so the missing input was never read. The RCA explains that wildcard matching for the 21st input meant the out-of-bounds value was never read. The first instance with a non-wildcard 21st criterion triggered the read.

**Quiz:** Which change would most directly have limited how many machines crashed, even with the bug present?
A. Running the Content Validator twice on each file
B. Staggered deployment of Rapid Response Content starting with a canary group
C. Letting customers pin their sensor version
D. Alerting the SOC faster when hosts go offline

*Answer:* B. Staggered deployment of Rapid Response Content starting with a canary group. A canary rollout exposes the update to a small set of hosts first; a crash there stops the rollout before it reaches the whole sensor base. CrowdStrike adopted this for Rapid Response Content after the incident.

## Lesson 16: XDR, MDR and running EDR well: the HSE lesson

**Plain idea.** EDR produces alerts; people produce outcomes. Two industry terms describe how organisations close that gap.

**XDR** (extended detection and response): the term was coined in 2018 by Nir Zuk, founder and chief technology officer of Palo Alto Networks ([TechTarget](https://www.techtarget.com/searchsecurity/definition/extended-detection-and-response-XDR)). The *X* means extending beyond the endpoint: one platform that collects and correlates endpoint telemetry with network, email, identity and cloud data, so the path in the visibility lesson (VPN appliance, server, cloud mail, workstation) becomes one incident instead of four unrelated alerts. TechTarget notes the term was initially defined in different ways; in practice it is often one vendor's suite.

**MDR** (managed detection and response): a service in which an outside provider watches your telemetry around the clock, investigates alerts and takes or recommends response actions. It buys analysts and night shifts, not just software.

**Response actions, concretely.** Taking Microsoft Defender for Endpoint as the documented example, a responder can:
- **Isolate** a device: it is cut off from the network but keeps its connection to the Defender service, which continues to monitor it. *Selective* isolation can keep chosen apps working; Microsoft warns that devices behind certain proxy setups may not recover from full isolation.
- **Contain** a device, **restrict app execution** to Microsoft-signed code, **run an antivirus scan**, **collect an investigation package**, or open **live response**, a remote shell for collecting evidence, running scripts and remediation.
- **EDR in block mode**: when another vendor's antivirus is primary and Defender runs passively, Defender's EDR can still remediate what it detects.

Each action has a cost (an isolated server is an outage), so playbooks decide in advance who may press which button.

**Case: the HSE ransomware attack, Ireland, 2021.** The Health Service Executive runs Ireland's public health system. Its independent post-incident review by the consultancy PwC, summarised by journalist [Brian Krebs](https://krebsonsecurity.com/2021/12/inside-irelands-public-healthcare-ransomware-scare/), is unusually frank:
- **18 March 2021**: an employee opens a malicious Excel attachment from a phishing email sent two days earlier.
- **31 March**: the antivirus detects **Cobalt Strike** (a commercial attack toolkit often abused) and **Mimikatz** on that workstation, but it is set to **monitor mode**, so nothing is blocked.
- **10 May**: auditors find evidence of compromise at two hospitals; one hospital's antivirus detects Cobalt Strike on two systems but fails to quarantine it.
- **13 May**: the antivirus provider emails HSE's security operations team about unhandled threat events dating back to 7 May on at least 16 systems.
- **14 May**, just after midnight: Conti ransomware (from the criminal group of that name) runs across the HSE, shutting down nearly all its networks.

**Animation: HSE 2021: eight weeks from break-in to ransomware**
1. 18 March (day 0): a phishing attachment opens on 'patient zero'. The attacker soon has a reliable backdoor.
2. 31 March (day 13): antivirus detects Cobalt Strike and Mimikatz, but it is in monitor mode. A detection with no block and no human response.
3. 7 to 13 May (days 50 to 56): more detections, hospital systems not quarantined, unhandled events on at least 16 systems. The provider emails the SOC on 13 May.
4. 14 May (day 57): Conti runs across the network. Every earlier signal existed; what was missing was blocking configuration and a response that matched the alerts.

**What to take from HSE.** Three failures are configuration and operations, not technology:
1. **Mode**: a tool that detects Cobalt Strike in monitor mode is a recorder, not a defence. Know which of your controls (antivirus, EDR, ASR rules, App Control) are in audit and why.
2. **Ownership**: alerts arrived by email to a team that asked another team to restart servers. Someone must own each alert, with authority to isolate.
3. **Time**: about six weeks passed between the first detection (31 March) and the ransomware (14 May), eight weeks after the break-in. Credential theft tools (Mimikatz) on a workstation are a top-priority alert, because the next step is usually the whole domain.

MDR exists largely to fix the second and third: someone qualified looks at a Mimikatz detection at night and isolates the host within minutes.

**Quiz:** At HSE, antivirus detected Cobalt Strike and Mimikatz on 31 March but nothing was blocked. According to the review, why?
A. It was set to monitor mode, so it recorded but did not block
B. The antivirus did not recognise either tool
C. The workstation was offline
D. Cobalt Strike disabled the antivirus first

*Answer:* A. It was set to monitor mode, so it recorded but did not block. The PwC review, as summarised by Krebs, says the antivirus detected both tools but was set to monitor mode, so it did not block the malicious commands. Detection without blocking or response left the attacker six more weeks.

**Quiz:** Your EDR flags Mimikatz on a finance workstation at 02:00. Which response best matches the lessons of this course?
A. Email the server team in the morning
B. Reimage the workstation at once, before collecting anything
C. Isolate the device, collect an investigation package, and treat exposed credentials as compromised
D. Disable the user's account and wait for business hours

*Answer:* C. Isolate the device, collect an investigation package, and treat exposed credentials as compromised. Credential theft is the step before lateral movement. Isolation cuts the attacker's network path while keeping the device observable; credentials exposed on that host must be reset. Waiting is how HSE lost eight weeks.

**Practise legally.** In a lab VM you own, install Sysmon with SwiftOnSecurity's config, then with a sysmon-modular profile, and compare event volume. Turn on an ASR rule in Audit mode and an App Control policy in audit, then read 1122 and 3076. Replay recorded attack telemetry from [OTRF Security-Datasets](https://github.com/OTRF/Security-Datasets), or generate it with Red Canary's [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) tests in your own lab only. Investigations on [Blue Team Labs Online](https://blueteamlabs.online/) and [CyberDefenders](https://cyberdefenders.org/) cover EDR and Sysmon data.

## Sources

- [Microsoft Learn: Sysmon (events, configuration and filtering)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Microsoft Learn: About Event Tracing (ETW)](https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing)
- [Microsoft Learn: How AMSI helps you defend against malware](https://learn.microsoft.com/en-us/windows/win32/amsi/how-amsi-helps)
- [Microsoft Learn: PsSetCreateProcessNotifyRoutineEx](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/nf-ntddk-pssetcreateprocessnotifyroutineex)
- [Microsoft Learn: Protecting anti-malware services (ELAM and PPL)](https://learn.microsoft.com/en-us/windows/win32/services/protecting-anti-malware-services-)
- [Microsoft Learn: App Control for Business and AppLocker overview](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview)
- [Microsoft Learn: App Control event IDs](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/operations/event-id-explanations)
- [Microsoft Learn: Microsoft recommended driver block rules](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules)
- [Microsoft Learn: Attack surface reduction rules reference](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference)
- [Microsoft Learn: Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- [Microsoft Learn: Credential Guard overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/)
- [SwiftOnSecurity: sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config)
- [Olaf Hartong: sysmon-modular](https://github.com/olafhartong/sysmon-modular)
- [MITRE ATT&CK T1685: Disable or Modify Tools](https://attack.mitre.org/techniques/T1685/)
- [MITRE ATT&CK T1546.003: WMI Event Subscription](https://attack.mitre.org/techniques/T1546/003/)
- [Mandiant: SUNBURST additional technical details](https://cloud.google.com/blog/topics/threat-intelligence/sunburst-additional-technical-details/)
- [Mandiant: SUNBURST decoded FNV-1a hash list](https://github.com/mandiant/sunburst_countermeasures/blob/main/fnv1a_xor_hashes.txt)
- [Security Affairs: AuKill uses BYOVD to disable EDR (Sophos findings)](https://securityaffairs.com/145227/malware/aukill-tool-byovd-attack.html)
- [CrowdStrike: Channel File 291 root cause analysis](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf)
- [CrowdStrike: Preliminary post incident report](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/)
- [Microsoft Security Blog: Windows security best practices for integrating security tools (browser-checked)](https://www.microsoft.com/en-us/security/blog/2024/07/27/windows-security-best-practices-for-integrating-and-managing-security-tools/)
- [Trail of Bits: ETW internals for security research and forensics](https://blog.trailofbits.com/2023/11/22/etw-internals-for-security-research-and-forensics/)
- [Krebs on Security: Inside Ireland's public healthcare ransomware scare (HSE review)](https://krebsonsecurity.com/2021/12/inside-irelands-public-healthcare-ransomware-scare/)
- [Anton Chuvakin: Named: Endpoint Threat Detection and Response (2013)](https://chuvakin.blogspot.com/2013/07/named-endpoint-threat-detection.html)
