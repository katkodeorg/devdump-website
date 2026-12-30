# CrowdStrike Channel File 291 outage

Not an attack: a routine content update for CrowdStrike's Falcon sensor asked its kernel driver to read a 21st input field when only 20 existed. The out-of-bounds read crashed about 8.5 million Windows machines on 19 July 2024.

## Affected

Windows hosts running Falcon sensor 7.11 or later that were online and received the update between 04:09 and 05:27 UTC on 19 July 2024; Mac and Linux hosts were not affected. Microsoft estimated 8.5 million devices.

## Story

CrowdStrike Falcon is an endpoint detection and response (EDR) product: a sensor on each machine watches system activity and blocks attacks. Like many security products on Windows, part of it runs as a kernel driver, so a fault there does not crash an app; it crashes the whole computer.

At 04:09 UTC on Friday 19 July 2024, as part of regular operations, CrowdStrike pushed a content configuration update to Windows sensors, a new version of Channel File 291, intended to gather telemetry on possible new attack techniques. Machines that received it crashed with a blue screen, and kept crashing on reboot. CrowdStrike reverted the file at 05:27 UTC, 78 minutes later, but every machine that had already loaded it needed recovery.

Airlines, payment processors, 911 call centres and broadcasters were among those hit, Ars Technica reported. Microsoft estimated that 8.5 million Windows devices, less than one percent of all Windows machines, were affected, and noted that the broad impact reflected how many enterprises running critical services use CrowdStrike. CISA said the outage was due to the content update "and not to malicious cyber activity", and warned that threat actors were using it as a lure for phishing.

The root cause analysis CrowdStrike published on 6 August 2024 is a careful account of how a one-field mismatch passed every layer of testing.

## How it worked

Falcon delivers two kinds of detection content. **Sensor Content** ships with the sensor release and includes **Template Types**, compiled code that defines which fields of system activity a detection can match. **Rapid Response Content** is data, not code: **Template Instances** delivered in channel files that tell the sensor's Content Interpreter, a regular-expression engine, what values to look for in those fields. It can be pushed quickly without a new sensor release.

Sensor 7.11, released in February 2024, added a Template Type for interprocess communication (IPC), including named pipes, delivered through Channel File 291. The root cause analysis describes four things that lined up:

1. The IPC Template Type definition declared **21 input fields**, but the sensor code that invoked the Content Interpreter supplied **only 20 values**.
2. The Content Interpreter had **no runtime bounds check** on its input array.
3. Every test and every earlier Template Instance used a **wildcard** for the 21st field, which matches anything without reading the value, so the mismatch never fired.
4. The **Content Validator** checked the new instances against the 21-field definition, so it passed them.

On 19 July two new Template Instances were deployed, and one used a non-wildcard criterion for the 21st field. At the next IPC event the interpreter tried to read the 21st entry of a 20-entry array: an **out-of-bounds read** in kernel mode, which crashes Windows. CrowdStrike adds that it was not an arbitrary memory write, and Microsoft's analysis of crash dumps confirmed a read out-of-bounds violation in the `csagent.sys` driver.

## Timeline

- 2024-02: Falcon sensor 7.11 introduces the IPC Template Type, defining 21 inputs while the sensor code supplies 20 (RCA).
- 2024-07-19: 04:09 UTC: a Channel File 291 update with two new IPC Template Instances reaches Windows sensors, which begin to crash.
- 2024-07-19: 05:27 UTC: CrowdStrike reverts the defective content; machines that did not connect during the window are unaffected.
- 2024-07-19: CISA states the outage is due to the update, not malicious cyber activity, and warns of phishing that exploits it.
- 2024-07-20: Microsoft estimates 8.5 million Windows devices were affected.
- 2024-07-25: CrowdStrike adds bounds checking to the Content Interpreter function that retrieves input strings.
- 2024-07-27: A Sensor Content Compiler check on the number of Template Type inputs goes into production.
- 2024-08-06: CrowdStrike publishes its External Technical Root Cause Analysis.

## Impact

About 8.5 million Windows devices crashed, by Microsoft's estimate. Because Falcon is common in large organisations, Ars Technica listed airlines, payment processors, 911 call centres and TV networks among those scrambling, and the economic and societal impact was far larger than the share of all Windows machines suggests.

Recovery was slow because it was manual. Ars Technica described Microsoft's guidance: reboot repeatedly in the hope the machine fetches the fixed file first (some needed up to 15 reboots), restore from backup, or boot into Safe Mode and delete the bad channel file by hand. On machines using BitLocker disk encryption, that needed each machine's recovery key, and the key management server holding those keys might itself be down. Cloud virtual machines needed their disks attached to a repair VM.

By 29 July, CrowdStrike reported, about 99% of Windows sensors were back online compared with the week before.

## Fix

CrowdStrike's root cause analysis lists a fix for each failed layer:

- **Compile-time check**: the Sensor Content Compiler now validates the number of inputs each Template Type provides (in production 27 July 2024), and confirmed no other Template Type had the same mismatch.
- **Runtime bounds checks** in the Content Interpreter, and a check that the input array size matches what the content expects (added 25 July, backported to sensors 7.11 and later).
- **Correct input count**: the IPC Template Type now supplies 21 inputs.
- **Tests with non-wildcard criteria** for every field of every Template Type, and fuzz testing of the Channel 291 handler.
- **Validator checks** that content never matches on more fields than the sensor provides.
- **Staged deployment**: Rapid Response Content now goes through canary and successive rings with bake-in time, and customers can control when they receive it.

Microsoft's broader advice: keep kernel sensors minimal and do content parsing and updates in user mode, where a failure can be recovered.

## Detection

There was nothing to detect in the security sense; the problem was noticed through mass crashes within minutes. The lessons are about catching such faults before release and seeing them early after release.

- **Canary rings with telemetry**: the RCA's new process promotes content to wider rings only after a bake-in period shows no crashes, false-positive spikes or performance problems.
- **Crash reporting**: Microsoft's Windows Error Reporting kernel dumps showed the same fault in `csagent.sys` across machines, which made the root cause quick to confirm.
- **Test the real interface**: the validator approved content against the declared 21 fields; a test that ran content through the actual 20-value interface would have failed.

## Lessons

- Configuration that drives code is code. Test, validate and roll it out in stages like any other release.
- Check array bounds at runtime even when a validator upstream promises the input is well formed.
- Wildcards in tests hide bugs: exercise every field with real values, including the last one.
- Validate against the interface the code actually implements, not against a separate description of it.
- Put as little as possible in the kernel. A crash in user mode restarts a service; a crash in kernel mode takes down the machine.
- Plan recovery at scale: encrypted disks, remote machines and key servers can all turn one bad file into days of manual work.

## Sources

- [CrowdStrike: External Technical Root Cause Analysis, Channel File 291 (6 August 2024)](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf)
- [CrowdStrike: Falcon Content Update Preliminary Post Incident Report](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/)
- [CISA: Widespread IT Outage Due to CrowdStrike Update](https://www.cisa.gov/news-events/alerts/2024/07/19/widespread-it-outage-due-crowdstrike-update)
- [Microsoft: Helping our customers through the CrowdStrike outage](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/)
- [Microsoft Security: Windows security best practices for integrating and managing security tools](https://www.microsoft.com/en-us/security/blog/2024/07/27/windows-security-best-practices-for-integrating-and-managing-security-tools/)
- [Ars Technica: CrowdStrike fixes start at reboot up to 15 times and get more complex from there](https://arstechnica.com/information-technology/2024/07/crowdstrike-fixes-start-at-reboot-up-to-15-times-and-get-more-complex-from-there/)
