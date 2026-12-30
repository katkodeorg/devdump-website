# PAN-OS GlobalProtect command injection (CVE-2024-3400)

A session cookie on Palo Alto firewalls' GlobalProtect VPN portal was used as a file path, letting anyone create empty files with chosen names as root. A telemetry script later put those names into a shell command, giving unauthenticated root code execution.

## Affected

PAN-OS 10.2, 11.0 and 11.1 firewalls with a GlobalProtect gateway or portal configured, before the hotfixes (for example 10.2.9-h1, 11.0.4-h1, 11.1.2-h3). Cloud NGFW, Panorama and Prisma Access were not affected.

## Story

Palo Alto Networks firewalls run PAN-OS, and many organisations use their GlobalProtect feature as the remote-access VPN, which means its web portal faces the Internet. On 10 April 2024 the security firm Volexity received alerts about suspicious traffic leaving a customer's firewall, investigated, and found the device had been compromised through an unknown vulnerability. The next day it saw identical exploitation at a second customer by the same actor, which it tracks as UTA0218.

Working with Volexity, Palo Alto Networks' PSIRT confirmed an OS command injection and published CVE-2024-3400 on 12 April with a CVSS score of 10.0, Threat Prevention signatures and a timeline for fixes; CISA added it to the Known Exploited Vulnerabilities catalog the same day. Looking back, Volexity found the actor testing the bug as early as 26 March by placing zero-byte files on firewalls.

The first advisory said exploitation required device telemetry to be enabled, and suggested turning telemetry off. Independent analyses by watchTowr and Rapid7 showed the exploit was a chain of two bugs, and by 16 April Palo Alto had updated the advisory: telemetry did not need to be enabled for a firewall to be exposed, and disabling it was no longer an effective mitigation. Public proofs of concept followed, and Palo Alto reported an increasing number of attacks.

## How it worked

Palo Alto's advisory title sums it up: "Arbitrary File Creation Leads to OS Command Injection". Rapid7 and watchTowr reconstructed the chain from the patched binaries.

**Step 1, file creation.** The GlobalProtect service (`gpsvc`, written in Go) stores sessions on disk and built the session file path from the `SESSID` cookie sent by the client. It did not check that the value was a real session ID, so path traversal sequences in the cookie pointed the path anywhere on the file system. When the file did not exist, the service created it, as root. That alone only gives an empty file, but with a name the attacker chose.

**Step 2, command injection.** A scheduled telemetry job on the firewall collected log files and uploaded them with `curl`. The script built the `curl` command as a single string that included file names, and ran it with `shell=True`. A file name containing shell syntax therefore ran as a command, as root, the next time the job processed it.

Neither bug alone was critical: one wrote empty files, the other trusted file names on its own disk. Together they gave an unauthenticated attacker root on the firewall. In Rapid7's testing the command injection could not be triggered unless telemetry was enabled with a device certificate installed; the file creation bug still worked with telemetry off, though Rapid7 had not found another way to turn it into code execution. Palo Alto nonetheless said on 16 April that telemetry did not need to be enabled for exposure, and withdrew the telemetry workaround.

## Timeline

- 2024-03-26: Earliest attempted exploitation Volexity found: the actor tests the bug by placing zero-byte files on firewalls.
- 2024-04-07: Volexity observes the actor trying and failing to deploy a backdoor on a customer's firewall.
- 2024-04-10: Volexity detects suspicious traffic from a customer firewall and confirms a zero-day compromise; a second victim follows on 11 April.
- 2024-04-12: Palo Alto publishes CVE-2024-3400 (CVSS 10.0) with Threat Prevention signatures; Volexity and Unit 42 publish their analyses; CISA adds it to the KEV catalog.
- 2024-04-16: After independent analyses show a two-bug chain, the advisory says telemetry does not need to be enabled for exposure (per Rapid7's note).
- 2024-04-25: Palo Alto recommends an enhanced factory reset for firewalls without the fix or signatures applied by this date.

## Impact

The bug gave an unauthenticated attacker root on the device that guards the network. In the intrusions Volexity investigated, the actor opened a remote shell connection, downloaded tools, exported the firewall configuration, and moved laterally: in one case a service account used by the firewall, which was a domain admin, let them pivot across the network and go after Active Directory credentials and browser data on workstations. Volexity said the tradecraft and speed suggested a highly capable actor with a clear playbook.

Unit 42 grouped observations into four levels: unsuccessful probes, tests that left a zero-byte file, potential exfiltration where a file such as `running_config.xml` was copied to a web-accessible location, and interactive access. It reported that most cases it responded to were unsuccessful attempts or tests, with limited exfiltration cases and very limited interactive compromises.

## Fix

Upgrade to a fixed release: PAN-OS 10.2.9-h1, 11.0.4-h1, 11.1.2-h3 or later, or one of the hotfixes Palo Alto made for other common maintenance releases. Before fixes existed, customers with a Threat Prevention subscription could block attacks with the published Threat IDs, but only if vulnerability protection was applied to the GlobalProtect interface. The early advice to disable device telemetry turned out not to be an effective mitigation and was withdrawn.

Patching does not undo a compromise. Volexity stressed that the fixes "will not remediate an existing compromise". Palo Alto published remediation steps by compromise level, recommended collecting a tech support file for forensics before rebooting into the fixed version, and offered an enhanced factory reset for devices that were exposed without protection by 25 April 2024 or whose owners worried about persistence.

## Detection

Volexity found the attack through network security monitoring: unexpected traffic originating from the firewall itself. The intrusions it describes left further traces: a cron job that repeatedly fetched commands from an outside server, and, in Unit 42's cases, configuration files copied to a web-accessible location.

Palo Alto described a log check on the device: in the GlobalProtect service log, the value inside messages about failing to unmarshal a session should look like a GUID; if it contains a file system path or shell syntax, it may be an exploitation attempt worth correlating with other indicators. Customers could also upload a tech support file to Palo Alto for analysis. Volexity and Unit 42 published indicators of compromise, and Unit 42's four levels gave responders a way to scope each case.

## Lessons

- Validate identifiers by format (here, a UUID) before using them to build a file path.
- Never run a shell command assembled from strings that might contain data. Use an argument list with the shell turned off.
- Treat names on your own disk as untrusted if anything outside can influence them; bugs chain across components.
- An early workaround can be wrong. Prefer the fix, and revisit mitigations as analysis improves.
- Monitor what your edge devices send out. Unexpected outbound traffic from a firewall exposed this zero-day.

## Sources

- [Palo Alto Networks advisory: CVE-2024-3400 PAN-OS arbitrary file creation leads to OS command injection](https://security.paloaltonetworks.com/CVE-2024-3400)
- [Volexity: Zero-day exploitation of unauthenticated RCE in GlobalProtect (CVE-2024-3400)](https://www.volexity.com/blog/2024/04/12/zero-day-exploitation-of-unauthenticated-remote-code-execution-vulnerability-in-globalprotect-cve-2024-3400/)
- [Unit 42: Operation MidnightEclipse, post-exploitation activity related to CVE-2024-3400](https://unit42.paloaltonetworks.com/cve-2024-3400/)
- [Rapid7 analysis: CVE-2024-3400 (AttackerKB)](https://attackerkb.com/topics/SSTk336Tmf/cve-2024-3400/rapid7-analysis)
- [watchTowr Labs: Palo Alto, putting the protecc in GlobalProtect](https://labs.watchtowr.com/palo-alto-putting-the-protecc-in-globalprotect-cve-2024-3400/)
- [CISA: Palo Alto Networks releases guidance for vulnerability in PAN-OS, CVE-2024-3400](https://www.cisa.gov/news-events/alerts/2024/04/12/palo-alto-networks-releases-guidance-vulnerability-pan-os-cve-2024-3400)
