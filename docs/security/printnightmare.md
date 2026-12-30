# PrintNightmare: the Windows Print Spooler loads a driver as SYSTEM (2021)

Any authenticated Windows user could make the Print Spooler, running as SYSTEM on nearly every Windows machine including domain controllers, install a printer driver from a share they controlled. A prematurely published exploit made it a July 2021 emergency.

## Affected

The Print Spooler service (spoolsv.exe) in all versions of Windows, clients and servers, with domain controllers at greatest risk when the spooler was running (Microsoft, CERT/CC).

## Story

The Windows **Print Spooler** manages printers and print jobs. It runs as SYSTEM, the most privileged local account, and it is on by default on every Windows machine, including domain controllers, the servers that run Active Directory.

In June 2021 Microsoft's Patch Tuesday fixed a spooler bug, CVE-2021-1675, first described as local code execution; 0patch noted that about two weeks later the advisory was quietly changed to remote code execution. Researchers Zhiniang Peng and Xuefeng Li believed that fix covered a bug they had found, and published their proof of concept, calling it PrintNightmare. It did not cover it. Kaspersky describes the release as a misunderstanding between research teams; the code was taken down quickly, "but not before many parties copied it". Rapid7 dates the public exploits to 29 June 2021.

CERT/CC published a vulnerability note on 30 June, and on 1 July Microsoft assigned a new identifier, CVE-2021-34527, "similar but distinct" from CVE-2021-1675, and its advisory lists the bug as exploited. Out-of-band updates followed on 6 and 7 July. Researchers including CERT/CC's Will Dormann quickly showed the update did nothing if a printing feature called **Point and Print** was configured insecurely, and Microsoft's 8 July guidance made that configuration part of the fix. On 13 July CISA issued Emergency Directive 21-04, citing "active exploitation, by multiple threat actors".

## How it worked

CERT/CC's note explains the mechanism. The spooler exposes a remote procedure call, `RpcAddPrinterDriverEx()`, that installs a printer driver. Its arguments say which driver files to use and how to copy them. The flaw: **any authenticated user** could call it and point it at driver files on a **remote share** they control, and the spooler would load the code in that DLL as SYSTEM. An updated exploit used `RpcAsyncAddPrinterDriver()`, which reaches the same function. These calls arrive over SMB (the `MS-RPRN` protocol) or over RPC (`MS-PAR`).

Microsoft's advisory frames it as the spooler "improperly performs privileged file operations". The root cause is a classic one: a service running with the highest privilege performed an operation, install code, on behalf of a caller with almost none, without checking that the caller was allowed to do it. CISA adds why it mattered: on a domain controller, SYSTEM means control of Active Directory, so one ordinary domain account could "quickly compromise the entire identity infrastructure".

**Point and Print** made the fix confusing. It is a convenience feature that lets users install drivers from a print server without an administrator. Two registry policy values, `NoWarningNoElevationOnInstall` and `UpdatePromptSettings`, turn off its warning and elevation prompts. Microsoft's advisory says that with `NoWarningNoElevationOnInstall` set to 1 a system is "vulnerable by design", patch or not, and Rapid7 confirmed public exploits still worked on patched machines in that state.

## Timeline

- 2021-06-08: June Patch Tuesday fixes CVE-2021-1675, a different Print Spooler bug, first described as local code execution.
- 2021-06-29: Public proof-of-concept exploits for PrintNightmare begin circulating (Rapid7), published by researchers who thought the June patch covered them.
- 2021-06-30: CERT/CC publishes vulnerability note VU#383432, noting the June update does not stop the public exploits.
- 2021-07-01: Microsoft publishes CVE-2021-34527, "similar but distinct" from CVE-2021-1675.
- 2021-07-05: A researcher shows the same attack over the MS-PAR protocol, widening the set of affected machines (0patch).
- 2021-07-06: Microsoft ships out-of-band updates; updates for Server 2012, Server 2016 and Windows 10 1607 follow on 7 July.
- 2021-07-08: Microsoft's revised guidance: the update works, but insecure Point and Print registry settings leave systems vulnerable.
- 2021-07-13: CISA issues Emergency Directive 21-04: disable the spooler on all domain controllers by 14 July, patch by 20 July.
- 2021-08-10: Windows updates make RestrictDriverInstallationToAdministrators default to 1, so only admins install printer drivers.
- 2021-11-03: CVE-2021-34527 is added to CISA's new Known Exploited Vulnerabilities catalog, which now marks it as known to be used in ransomware campaigns.

## Impact

Microsoft rated CVE-2021-34527 Critical and stated that all versions of Windows were vulnerable. An attacker who exploited it could "run arbitrary code with SYSTEM privileges" and then install programs, change data or create accounts. CERT/CC noted it worked both remotely for an authenticated attacker and locally for an unprivileged user.

The domain controller case made it severe. Every domain account, including one phished from any employee, became a potential path to SYSTEM on a DC and from there to the whole Active Directory domain. CISA's emergency directive cited exploitation by multiple threat actors and the risk of "full system compromise of agency networks". Kaspersky warned it could be used in ransomware attacks, and CISA's catalog later flagged known ransomware use.

## Fix

Install the July 2021 or later Windows updates; the 13 July cumulative updates contain the 6 and 7 July out-of-band fix. Then check configuration, because the update alone is not enough: Microsoft requires `NoWarningNoElevationOnInstall` and `UpdatePromptSettings` under the `PointAndPrint` policy key to be 0 or absent (the default), and recommends `RestrictDriverInstallationToAdministrators` so only administrators can install printer drivers. Updates from 10 August 2021 make that restriction the default.

Microsoft's workarounds, which CISA and CERT/CC repeat, remove the attack surface: stop and disable the Print Spooler service where printing is not needed, or disable the Group Policy "Allow Print Spooler to accept client connections" to block remote printing while keeping local printing. CERT/CC's limited testing also found blocking inbound RPC (135) and SMB (139, 445) at the host firewall prevented remote exploitation, at the cost of breaking server functions.

## Detection

Start with exposure: which machines run the spooler, above all domain controllers and other servers that do not print; which lack the July 2021 updates; and which have the `PointAndPrint` policy values set to non-zero. CISA's directive and Microsoft's KB5005010 both start from this inventory.

For attacks, the signal is the spooler loading a driver it should not. Rapid7 suggested searching the `Microsoft-Windows-PrintService/Admin` event log for "The print spooler failed to load a plug-in module", and Microsoft points defenders to its published Microsoft 365 Defender hunting queries. Because the attack makes `spoolsv.exe` fetch and load a driver DLL from a share named by the caller, endpoint telemetry on the spooler loading new driver DLLs or connecting to unfamiliar shares is the behaviour to hunt.

## Lessons

- A privileged service must authorise every privileged action per caller. Installing a driver is installing code.
- Turn off services where they are not needed. Domain controllers rarely need to print, and the spooler on them was the worst case.
- A patch can be defeated by configuration. Ship secure defaults, and treat settings that disable security prompts as vulnerabilities.
- Coordinated disclosure breaks when researchers guess which bug a patch fixed. Confirm with the vendor before publishing an exploit.
- Any authenticated user is a large population in an Active Directory domain. Bugs that need only a domain login are near-unauthenticated.

## Sources

- [Microsoft MSRC: CVE-2021-34527, Windows Print Spooler Remote Code Execution Vulnerability](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2021-34527)
- [CERT/CC VU#383432: Microsoft Windows Print Spooler allows for RCE via AddPrinterDriverEx()](https://www.kb.cert.org/vuls/id/383432)
- [CISA ED 21-04: Mitigate Windows Print Spooler Service Vulnerability](https://www.cisa.gov/news-events/directives/ed-21-04-mitigate-windows-print-spooler-service-vulnerability)
- [Microsoft KB5005010: Restricting installation of new printer drivers after the July 6, 2021 updates](https://support.microsoft.com/en-us/topic/kb5005010-restricting-installation-of-new-printer-drivers-after-applying-the-july-6-2021-updates-31b91c02-05bc-4ada-a7ea-183b129578a7)
- [NVD: CVE-2021-34527](https://nvd.nist.gov/vuln/detail/CVE-2021-34527)
- [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [Rapid7 analysis: CVE-2021-34527 PrintNightmare](https://www.rapid7.com/blog/post/ra-cve-2021-34527-printnightmare-analysis/)
- [0patch: Free micropatches for PrintNightmare (with timeline updates)](https://blog.0patch.com/2021/07/free-micropatches-for-printnightmare.html)
- [Kaspersky: PrintNightmare (CVE-2021-34527) allows domain controller capture](https://www.kaspersky.com/blog/printnightmare-vulnerability/40520/)
