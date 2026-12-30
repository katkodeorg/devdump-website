# Pulse Secure VPN arbitrary file read (CVE-2019-11510)

A path traversal in Pulse Secure's VPN web server let anyone on the Internet read files from the appliance, including cached plaintext passwords. Attackers kept using the stolen credentials for months after organisations had patched.

## Affected

Pulse Connect Secure 8.2 before 8.2R12.1, 8.3 before 8.3R7.1 and 9.0 before 9.0R3.4 (NVD); Pulse Policy Secure was covered by the same vendor advisory.

## Story

Pulse Secure made a widely used SSL VPN, the gateway that remote staff log in through. Orange Tsai and Meh Chang of DEVCORE began reviewing it in December 2018 and reported seven vulnerabilities on 22 March 2019. Pulse Secure fixed them within a month and released patches on 24 April 2019; DEVCORE praised how quickly the vendor responded. The worst bug, CVE-2019-11510, let an unauthenticated user read any file on the appliance. NVD scores it 10.0.

The researchers presented the work at Black Hat USA in August 2019 and planned to hold back exploit details, but others reverse-engineered the patch and published exploits. On 24 August Bad Packets found over 14,500 VPN servers still unpatched, according to CISA's timeline. By October, the UK NCSC and the NSA were warning that advanced persistent threat (APT) actors were exploiting Pulse Secure, Fortinet and Palo Alto VPNs against government, military, academic, business and healthcare targets.

The long tail is what makes this case instructive. In January 2020 CISA reported media accounts of criminals using the bug to deploy REvil ransomware. In April 2020 CISA warned that attackers who had stolen credentials before patching were still logging in, months later, at organisations that had patched but never reset passwords.

## How it worked

Pulse Secure built its own web server. DEVCORE describes its original path validation as very strict, but version 8.2 added **HTML5 Access**, a feature for reaching Telnet, SSH and RDP from a browser, and with it a new condition that relaxed validation for that feature's static files. The relaxed check looked at the request URI, including its query string, while the file actually served came from a different, parsed path. CISA's summary: directory traversal was effectively allowed whenever the request mentioned the HTML5 Access directory. So a request could climb out of the web root to any file on the appliance and still pass. NVD classifies it as path traversal (CWE-22).

Reading files sounds less serious than running code, but the appliance's files included its session and credential caches. CISA confirmed in a lab that the bug leaked plaintext Active Directory credentials of VPN users, the appliance's local admin password, and even the domain admin password used to join the appliance to the domain without saving it. DEVCORE notes that Pulse Secure did not clear sensitive data from caches after use.

With those credentials an attacker could log in as a real user. In DEVCORE's authorised test against Twitter, a roaming-session feature even let them reuse a session past two-factor authentication, and they reached the admin interface. There, a second bug from the same report, CVE-2019-11539, was a command injection that DEVCORE chained to get code execution on the appliance.

## Timeline

- 2019-03-22: Orange Tsai and Meh Chang of DEVCORE report seven vulnerabilities to Pulse Secure PSIRT.
- 2019-04-24: Pulse Secure releases advisory SA44101 and patches for all seven, including CVE-2019-11510 and CVE-2019-11539.
- 2019-08-08: DEVCORE presents its SSL VPN research at Black Hat USA; others then publish exploits reversed from the patch.
- 2019-08-24: Bad Packets identifies over 14,500 VPN servers still unpatched worldwide, per CISA's timeline.
- 2019-10: The NSA and the UK NCSC warn that APT actors are exploiting Pulse Secure, Fortinet and Palo Alto VPNs; CERT/CC publishes VU#927237 on 16 October.
- 2020-01-10: CISA alert AA20-010A: wide exploitation continues, with media reports of REvil ransomware deployed through unpatched Pulse Secure servers.
- 2020-04-16: CISA alert AA20-107A: credentials stolen before patching are still being used, and CISA releases a log-checking tool.
- 2021-11-03: CISA adds CVE-2019-11510 to its Known Exploited Vulnerabilities catalog.

## Impact

CVE-2019-11510 gave unauthenticated attackers the passwords of the people who used the VPN, on the device whose whole job is to let those people into the network. CISA responded to multiple incidents at US government and commercial organisations that began this way, and in one case saw an actor try to sell stolen credentials after failing to escalate and deploy ransomware; CISA had seen the same actor deploy ransomware at hospitals and government entities.

The damage outlived the patch. Because the attackers then used valid accounts and normal remote services, conventional antivirus and EDR did not flag them, and CISA saw compromised Active Directory credentials used months after victims had patched their VPN. The NCSC noted that hundreds of UK hosts might be vulnerable, across government, military, academic, business and healthcare sectors.

## Fix

Upgrade Pulse Connect Secure and Pulse Policy Secure to the fixed releases in Pulse Secure advisory SA44101 (NVD lists 8.2R12.1, 8.3R7.1 and 9.0R3.4 as the first fixed versions on each branch). CISA stated there were no viable workarounds other than the vendor patches.

Patching is only half the response. CISA's April 2020 alert told organisations that find evidence of exploitation to change passwords for all Active Directory accounts, including administrators and service accounts, and to consider reimaging affected hosts. DEVCORE's hardening advice for SSL VPNs: require client certificates, use multi-factor authentication configured so sessions cannot simply be replayed, send full logs to an external server, keep an asset inventory and subscribe to vendor advisories.

## Detection

Pulse Secure logging is configurable, so the NCSC first advised confirming that unauthenticated web requests are logged at all. Then search the logs for requests matching the traversal pattern described in the NCSC and CISA guidance; hits dated before the patch suggest compromise, and the matching request names the file the attacker tried to read. CISA's alert pointed to traversal sequences reaching the appliance's data directory in the logs as signs of exploitation, and released a tool to triage Pulse Secure logs for indicators.

After the patch, look for the credentials being used: VPN sessions from unexpected locations or Tor and VPS infrastructure, logins at odd times, remote access tools such as LogMeIn or TeamViewer appearing on hosts, and connections whose times line up with suspicious activity on internal machines. An intrusion detection sensor in front of the appliance could also help, though the NCSC warned that open-source Snort rules may miss exploits sent over HTTPS.

## Lessons

- A security check must look at the same path the server will actually open. Validate the normalised file path, not the raw URI.
- New features that loosen an old, strict rule deserve the hardest review: HTML5 Access widened path validation for everyone.
- Do not keep plaintext credentials in caches on an Internet-facing device, and clear sensitive data after use.
- Patching a credential leak is not remediation. Reset every credential the device could have exposed.
- Edge devices need logs shipped off the box and a patch window measured in days; attackers reverse patches quickly.

## Sources

- [DEVCORE (Orange Tsai): Attacking SSL VPN Part 3, the golden Pulse Secure SSL VPN RCE chain](https://devco.re/blog/2019/09/02/attacking-ssl-vpn-part-3-the-golden-Pulse-Secure-ssl-vpn-rce-chain-with-Twitter-as-case-study/)
- [Tsai and Chang: Infiltrating Corporate Intranet Like NSA (Black Hat USA 2019)](https://i.blackhat.com/USA-19/Wednesday/us-19-Tsai-Infiltrating-Corporate-Intranet-Like-NSA.pdf)
- [NVD: CVE-2019-11510](https://nvd.nist.gov/vuln/detail/CVE-2019-11510)
- [CISA: Multiple vulnerabilities in Pulse Secure VPN (October 2019)](https://www.cisa.gov/news-events/alerts/2019/10/16/multiple-vulnerabilities-pulse-secure-vpn)
- [NCSC: Vulnerabilities exploited in VPN products used worldwide](https://www.ncsc.gov.uk/news/alert-vpn-vulnerabilities)
- [CISA AA20-010A: Continued exploitation of Pulse Secure VPN vulnerability](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-010a)
- [CISA AA20-107A: Continued threat actor exploitation post Pulse Secure VPN patching](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-107a)
