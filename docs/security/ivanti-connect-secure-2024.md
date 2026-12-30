# Ivanti Connect Secure zero-day chain (2024)

An authentication bypass and a command injection in Ivanti's VPN gateways chained into unauthenticated root command execution. Exploited as zero-days, then en masse, it led CISA to order federal agencies to disconnect every affected appliance.

## Affected

Ivanti Connect Secure (formerly Pulse Connect Secure) 9.x and 22.x and Ivanti Policy Secure gateways; follow-on bugs CVE-2024-21893 and CVE-2024-22024 also affected Ivanti Neurons for ZTA.

## Story

In the second week of December 2023, Volexity saw suspicious lateral movement in a customer network: an attacker was placing web shells on internal and external web servers. The trail led back to the organisation's Internet-facing Ivanti Connect Secure VPN appliance, whose logs had been wiped and logging disabled. From a memory image of the device, Volexity reconstructed two zero-day exploits chained together to run commands without authentication.

Ivanti disclosed CVE-2023-46805 (authentication bypass) and CVE-2024-21887 (command injection) on 10 January 2024 with a temporary mitigation, an XML configuration file, because patches were not ready. Volexity tracked the attacker as UTA0178; Mandiant tracked the activity under UNC5221, which it called a suspected espionage actor. Within a day of the disclosure, mass exploitation started. By 14 January Volexity had found over 1,700 compromised appliances worldwide, from small businesses to Fortune 500 companies.

It did not stop there. Attackers found ways around the mitigation, Ivanti disclosed three more vulnerabilities, and CISA found that Ivanti's Integrity Checker Tool could miss compromises. CISA's Emergency Directive 24-01 first ordered federal agencies to apply the mitigation, then, on 31 January, to disconnect every Ivanti Connect Secure and Policy Secure appliance by 2 February and rebuild it before reconnecting.

## How it worked

The appliance runs a native web server that handles all HTTPS requests and proxies some of them to an internal Python REST API. The web server decides which paths need a logged-in session. Rapid7's analysis of version 22.3R1 found that this check compared only the beginning of the path for a few endpoints that are meant to be reachable without logging in. A path that started with one of those prefixes skipped authentication, and the rest of it was passed on to the REST API, which normalised it into a different, protected endpoint. That is CVE-2023-46805: path traversal past a prefix-based access check (NVD: improper authentication, CWE-287).

CVE-2024-21887 lived behind that check. Some REST endpoints built operating system commands by concatenating strings, and in at least one, a value taken from the URL path ended up inside the command. Ivanti's description says an authenticated administrator could use it to run arbitrary commands; NVD classifies it as command injection (CWE-77). On its own it needed admin access. Chained with the bypass, one unauthenticated request could run commands as root on the VPN gateway.

The position of the device is what made it severe. A VPN gateway sits on the network edge, handles every remote user's credentials and is trusted by the internal network. Volexity saw the attacker modify the VPN's own login page JavaScript to capture passwords and then use them to move inside.

## Timeline

- 2023-12: Volexity detects lateral movement at a customer in the second week of December and traces it to a compromised Ivanti Connect Secure appliance.
- 2024-01-10: Ivanti discloses CVE-2023-46805 and CVE-2024-21887 with a mitigation XML file; Volexity publishes its findings; CISA adds both to its KEV catalog.
- 2024-01-11: Volexity sees widespread scanning and the start of mass exploitation.
- 2024-01-15: Volexity reports over 1,700 compromised appliances found by scanning about 30,000 devices.
- 2024-01-19: CISA issues Emergency Directive 24-01: apply the mitigation by 22 January and run the external Integrity Checker Tool.
- 2024-01-31: Ivanti releases the first patches; CISA's Supplemental Direction orders agencies to disconnect all affected products by 2 February.
- 2024-02-08: Ivanti discloses CVE-2024-22024 and replaces earlier updates; CISA's second Supplemental Direction requires the new update by 12 February.
- 2024-02-29: CISA and partners publish AA24-060B: attackers can deceive the Integrity Checker Tool, and root-level persistence may survive factory resets.

## Impact

Volexity found over 1,700 compromised appliances in its scan by 14 January 2024, and noted the real number was likely higher because its method could not see devices that had already applied the mitigation. Victims ranged from small businesses to multiple Fortune 500 companies.

In the incidents CISA responded to, attackers implanted web shells, harvested credentials stored on the appliances, moved laterally using tools built into the device and, in some cases, achieved full domain compromise. Attackers also developed bypasses for the initial mitigation, which led to three further CVEs. CISA's conclusion was blunt: defenders should assume a sophisticated actor may have root-level persistence that survives a factory reset and lies dormant, and weigh the significant risk of continuing to run these devices.

## Fix

Ivanti's first fix was a mitigation XML file, `mitigation.release.20240107.1.xml`, which blocked the vulnerable endpoints but degraded some management features. Patches followed from 31 January 2024 and were replaced on 8 February to also fix CVE-2024-22024. A mitigation or patch does not remove an existing compromise.

CISA's Emergency Directive 24-01 set out the recovery steps for federal agencies: disconnect the appliance, hunt on connected systems, rebuild the device and upgrade, then revoke and reissue certificates, keys and passwords stored on it. Agencies also had to assume associated domain accounts were compromised: reset passwords twice, revoke Kerberos tickets and revoke cloud tokens. The joint advisory added general guidance: restrict outbound connections from VPN appliances and prefer VPNs that avoid proprietary protocols.

## Detection

Ivanti's Integrity Checker Tool (ICT) compares files on the appliance with known-good versions, and early on it caught many compromises through new or mismatched files. Volexity also detected compromised devices through wiped or disabled logs, unusual outbound connections from the appliance and web shells on internal servers.

The ICT turned out not to be enough. CISA found web shells on systems with no file mismatches, saw attackers restore the appliance to a clean-looking state, and showed in a lab that persistence could survive a factory reset. The NCSC noted the ICT is a snapshot that does not scan for malware or indicators of compromise. Defenders therefore looked beyond the device: lateral movement from the VPN's address, credential use by accounts that had logged in through it, and the indicators and YARA rules published by CISA, Volexity and Mandiant.

## Lessons

- Access checks must run on the normalised path. A prefix match on a raw URL plus path traversal is a classic bypass.
- Never build shell commands by concatenating strings. Pass arguments as a list and validate them, even on admin-only endpoints.
- Admin-only bugs matter: chained with an authentication bypass, an authenticated command injection becomes pre-auth root.
- Edge appliances hold credentials and are trusted by the inside. Restrict their outbound traffic and log them off the box.
- A mitigation or patch does not undo a compromise. Hunt, rebuild and rotate every secret the device held.

## Sources

- [Volexity: Active exploitation of two zero-day vulnerabilities in Ivanti Connect Secure VPN](https://www.volexity.com/blog/2024/01/10/active-exploitation-of-two-zero-day-vulnerabilities-in-ivanti-connect-secure-vpn/)
- [Volexity: Ivanti Connect Secure VPN exploitation goes global](https://www.volexity.com/blog/2024/01/15/ivanti-connect-secure-vpn-exploitation-goes-global/)
- [Mandiant: Cutting Edge, suspected APT targets Ivanti Connect Secure VPN in new zero-day exploitation](https://cloud.google.com/blog/topics/threat-intelligence/suspected-apt-targets-ivanti-zero-day)
- [Rapid7 (AttackerKB): CVE-2023-46805 analysis](https://attackerkb.com/topics/AdUh6by52K/cve-2023-46805/rapid7-analysis)
- [CISA ED 24-01: Mitigate Ivanti Connect Secure and Ivanti Policy Secure vulnerabilities](https://www.cisa.gov/news-events/directives/ed-24-01-mitigate-ivanti-connect-secure-and-ivanti-policy-secure-vulnerabilities)
- [CISA and partners AA24-060B: Threat actors exploit multiple vulnerabilities in Ivanti gateways](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-060b)
- [NCSC: Exploitation of vulnerabilities affecting Ivanti Connect Secure and Ivanti Policy Secure](https://www.ncsc.gov.uk/news/exploitation-ivanti-vulnerabilities)
- [NVD: CVE-2024-21887](https://nvd.nist.gov/vuln/detail/CVE-2024-21887)
- [NVD: CVE-2023-46805](https://nvd.nist.gov/vuln/detail/CVE-2023-46805)
