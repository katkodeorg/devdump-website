# Follina (MSDT remote code execution)

A Word document with no macros fetched a web page that opened an ms-msdt: link, and the Windows Support Diagnostic Tool ran attacker-supplied code with the user's privileges. It was exploited in the wild for weeks before a patch.

## Affected

Windows versions with MSDT and its ms-msdt URL protocol, reached via Office (researchers reproduced it on Office 2013 to 2021, ProPlus and Office 365) or any app that opens such links; fixed in June 2022.

## Story

On 27 May 2022 the Tokyo-based research team nao_sec spotted an odd Word document on VirusTotal, uploaded from an IP address in Belarus. Kevin Beaumont analysed it on 29 May, confirmed it was an unpatched zero-day that worked even with macros disabled, and named it Follina, because the sample referenced 0438, the area code of Follina in Italy.

It was not new to Microsoft. Beaumont's timeline records that the leader of Shadowchasing1, an APT hunting group, reported an in-the-wild sample to MSRC on 12 April 2022, with an interview-themed lure aimed at Russian targets, and that MSRC closed the ticket on 21 April as not a security issue.

Microsoft assigned CVE-2022-30190 on 30 May, published workaround guidance, and shipped Defender signatures. CISA relayed the guidance the next day, noting that Microsoft reported active exploitation. The fix arrived in the 14 June 2022 Windows updates, by which time Proofpoint had reported TA570, an actor tied to the Qakbot malware, using Follina in its email campaigns. Microsoft later fixed a defence-in-depth variant in the July 2022 updates.

## How it worked

Microsoft describes the bug as: "A remote code execution vulnerability exists when MSDT is called using the URL protocol from a calling application such as Word." MSDT is the Microsoft Support Diagnostic Tool, the program behind Windows troubleshooters. Windows registers a **URL protocol handler** for `ms-msdt:`, so any app that opens an `ms-msdt:` link starts MSDT with parameters taken from that link.

The chain in the original sample, as Beaumont and Unit 42 describe it:

1. The document uses Word's **remote template** feature to load an HTML file from a web server. The document itself contains nothing malicious, which helped it slip past scanners.
2. Script in that HTML navigates to an `ms-msdt:` URL that invokes a troubleshooting pack (`PCWDiagnostic`) with crafted parameters.
3. MSDT handles those parameters unsafely and ends up running PowerShell chosen by the attacker, with the privileges of the calling application.

Because no macro runs, macro-blocking policies did not apply. Microsoft said Protected View and Application Guard stop the attack for documents from the internet, but Beaumont and Unit 42 note a researcher showed an RTF variant could run from the Explorer preview pane, where Protected View does not apply, effectively without a click. MSDT bugs of this kind are a class of **argument injection** through a protocol handler: a trusted local tool given untrusted parameters by a link.

## Timeline

- 2022-04-12: The leader of Shadowchasing1, an APT hunting group, reports an in-the-wild MSDT exploit document to MSRC (timeline in Beaumont's write-up).
- 2022-04-21: MSRC closes the ticket as not a security-related issue.
- 2022-05-27: nao_sec flags a malicious Word document uploaded to VirusTotal from Belarus that uses a remote template and the ms-msdt scheme.
- 2022-05-29: Kevin Beaumont confirms it is a zero-day working with macros disabled and names it Follina.
- 2022-05-30: Microsoft assigns CVE-2022-30190, publishes workaround guidance and ships Defender detections.
- 2022-05-31: CISA urges administrators to apply Microsoft's workaround, noting reported active exploitation.
- 2022-06-07: Proofpoint reports TA570, an actor tied to the Qakbot malware, exploiting Follina in thread-hijacked email campaigns.
- 2022-06-14: Microsoft ships the fix in the June 2022 Windows updates; CISA adds the CVE to its Known Exploited Vulnerabilities catalog.
- 2022-07-12: Microsoft fixes a defence-in-depth variant in the July 2022 cumulative updates.

## Impact

Microsoft's description is that an attacker "can run arbitrary code with the privileges of the calling application", then install programs, read or change data, or create accounts as the user's rights allow. CISA summarised that a remote, unauthenticated attacker could take control of an affected system.

It mattered because it broke an assumption organisations relied on: disabling Office macros no longer stopped a document from running code. An in-the-wild sample had been reported to Microsoft on 12 April, seven weeks before the CVE, and within about a week of disclosure the bug was used in criminal email campaigns. Unit 42 noted the techniques were public, easy to use and effective, and that zero-click variants via the preview pane had been demonstrated.

## Fix

Install the 14 June 2022 Windows updates, and the July 2022 updates for the defence-in-depth variant (Microsoft lists KB5015805 for Windows 8.1 and below; Windows 10 and newer get that fix in their cumulative updates).

Before the patch, Microsoft's workaround was to back up and delete the `HKEY_CLASSES_ROOT\ms-msdt` registry key, which stops troubleshooters launching from links while leaving them available in Settings. Microsoft said the key does not exist before Windows 10 1809 and Server 2019, and that two MSDT Group Policy settings people suggested did not help. Keeping internet documents in Protected View or Application Guard, and Defender for Endpoint's rule `BlockOfficeCreateProcessRule` (which Microsoft recommended, per Unit 42) reduced exposure.

## Detection

Because the document only points to a remote template, file scanning had little to find; the malicious content sat on a web server. The reliable signal was process behaviour: `msdt.exe` started as a child of `WINWORD.EXE`, `EXCEL.EXE` or `OUTLOOK.EXE`. Beaumont published an EDR hunting query on exactly that parent and child pair, and Microsoft added Defender signatures that terminate the process launching msdt and flag HTML files carrying the suspicious MSDT call.

Network defenders could also look for Office fetching HTML remote templates from unfamiliar hosts, and vendors such as Palo Alto Networks added threat signatures and URL blocking for the known samples.

## Lessons

- A URL protocol handler is an attack surface: any document, email or web page can feed it parameters. Treat handler input as hostile.
- Blocking macros is not the same as blocking code from documents. Restrict what Office child processes and remote templates may do.
- When a researcher sends an in-the-wild sample, triage it as a possible zero-day, not a feature request.
- Parent-child process rules (Office spawning a diagnostic tool or shell) catch whole classes of bugs, not just one exploit.
- Ship a workaround people can deploy the same day, and say clearly what it breaks.

## Sources

- [MSRC: Guidance for CVE-2022-30190 Microsoft Support Diagnostic Tool Vulnerability](https://www.microsoft.com/en-us/msrc/blog/2022/05/guidance-for-cve-2022-30190-microsoft-support-diagnostic-tool-vulnerability)
- [MSRC Update Guide: CVE-2022-30190](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2022-30190)
- [NVD: CVE-2022-30190](https://nvd.nist.gov/vuln/detail/CVE-2022-30190)
- [CISA: Microsoft Releases Workaround Guidance for MSDT Follina Vulnerability](https://www.cisa.gov/news-events/alerts/2022/05/31/microsoft-releases-workaround-guidance-msdt-follina-vulnerability)
- [Kevin Beaumont: Follina, a Microsoft Office code execution vulnerability](https://doublepulsar.com/follina-a-microsoft-office-code-execution-vulnerability-1a47fce5629e)
- [Unit 42 Threat Brief: CVE-2022-30190, MSDT Code Execution Vulnerability](https://unit42.paloaltonetworks.com/cve-2022-30190-msdt-code-execution-vulnerability/)
- [The Register: Follina, a Microsoft Office zero-day traced to an April report](https://www.theregister.com/2022/05/30/follina_microsoft_office_vulnerability/)
- [Graham Cluley: Follina, unpatched Microsoft Office zero-day exploited in the wild](https://grahamcluley.com/follina-unpatched-microsoft-office-zero-day-vulnerability-exploited-in-the-wild/)
- [The Record: Hackers using Follina Windows zero-day to spread Qbot malware](https://therecord.media/hackers-using-follina-windows-zero-day-to-spread-qbot-malware/)
