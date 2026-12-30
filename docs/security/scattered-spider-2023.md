# Scattered Spider: help-desk social engineering

A criminal group that broke into large companies by phoning IT help desks, posing as employees and getting passwords reset and MFA moved to the caller's device. No software bug was needed: the reset process was the vulnerability.

## Affected

Large enterprises with big or outsourced IT help desks, their single sign-on (SSO) identity providers, cloud tenants and VMware virtualization, per CISA, FBI, Okta and Mandiant reporting from 2022 to 2025.

## Story

Scattered Spider is a financially motivated group that CISA notes is also tracked as UNC3944, Scatter Swine, Oktapus, Octo Tempest, Storm-0875 and Muddled Libra. CISA and FBI describe it as a cybercriminal group that "targets large companies and their contracted information technology (IT) help desks."

Mandiant reported in September 2023 that from 2022 into early 2023 the group mostly went after credentials and systems that enabled SIM swapping (moving a victim's phone number to an attacker's SIM card), and that in mid-2023 it shifted to deploying ransomware and to extortion. In one incident Mandiant described, the actors ran an ALPHV (BlackCat) ransomware payload after turning off endpoint protections.

In August 2023 Okta warned that multiple US customers had seen the same pattern: callers persuading IT service desk staff to reset all MFA factors on highly privileged accounts. In September 2023 MGM Resorts shut down large parts of its internal networks after a breach, and reporting at the time named Scattered Spider as the likely culprit; Mandiant's Charles Carmakal said the group had hit at least 100 organizations in the two years Mandiant had tracked it.

On 16 November 2023 CISA and FBI published joint advisory AA23-320A on the group. They updated it on 29 July 2025 with newer techniques, noting that per trusted third parties the group had most recently deployed DragonForce ransomware. Mandiant's 2025 hardening guide notes public reporting linking tactics consistent with the group to attacks on UK retailers.

## How it worked

There is no CVE here. The weak point is a business process: the way a help desk decides that a caller really is the employee whose password or MFA device they want to change.

CISA's advisory describes the chain. The actors gather names, phone numbers and personal data from social media, commercial tools and data leaks, sometimes after SMS phishing ("smishing") pages that copy the company's SSO login. They then make **layered calls**, often several, first learning what the help desk asks before a reset, then calling as the target employee to get the password reset and the employee's MFA moved to a device they control. Mandiant notes the callers supplied usernames, employee IDs and other personal details when asked. Other variants in the advisory: posing as IT staff to get employees to read out a one-time code or install a remote access tool, push bombing ("MFA fatigue"), and SIM swaps.

With one account taken over in the SSO identity provider, everything that trusts SSO opens. Okta and CISA describe what came next when the hijacked account was an administrator (CISA's 2025 update calls this a historical technique): the actors added a second, attacker-controlled **identity provider** to the tenant as an inbound federation source and matched usernames, so they could sign in as other users without their passwords. Mandiant saw the same idea in Microsoft Entra ID with rogue federated identity providers.

After that, CISA lists discovery in SharePoint, code repositories, vCenter and cloud consoles, data theft, monitoring of the victim's Slack, Teams and email for the incident response, and in some cases ransomware that encrypts VMware ESXi servers.

## Timeline

- 2021: Mandiant: between late 2021 and mid-2022, UNC3944 smishing campaigns used a phishing kit it calls EIGHTBAIT, which sent captured credentials to a Telegram channel.
- 2023-08: Okta warns that several US customers saw callers persuade service desks to reset MFA on Super Administrator accounts, then abuse inbound federation to impersonate users.
- 2023-09: MGM Resorts shuts down large parts of its internal networks after a breach; press reports name Scattered Spider as the likely culprit.
- 2023-09-14: Mandiant publishes its UNC3944 report: smishing and help-desk calls for access, and a mid-2023 shift to ransomware and extortion.
- 2023-11-16: CISA and FBI publish joint advisory AA23-320A on Scattered Spider.
- 2025-05-06: Mandiant publishes hardening guidance for UNC3944, centred on help-desk identity verification and MFA enrolment.
- 2025-07-29: CISA, FBI and partners in Canada, Australia and the UK update AA23-320A with newer techniques, including DragonForce ransomware deployments reported by trusted third parties.

## Impact

The damage came from what an identity provider controls. Per CISA, once inside the actors searched for credentials and VPN instructions, enumerated Active Directory, stole source code, code-signing certificates and bulk data (sometimes via Snowflake, running thousands of queries quickly), and in some cases encrypted VMware ESXi servers. Mandiant describes them creating unmanaged virtual machines inside the victim's own environment and hijacking cloud data pipelines to copy data out.

They also watched the defence: CISA says they read Slack, Teams and Exchange for talk about the intrusion and joined incident response calls. At MGM, press reports describe slot machines and hotel room key cards failing while the company contained the breach.

## Fix

There was nothing to patch; the guidance is about process and identity design.

- **Positive identity checks at the help desk.** Mandiant recommends on-camera or in-person verification with an ID check, call-backs to a registered number, and not relying on public data such as date of birth. During an active threat, route all MFA resets through manual, scrutinised handling.
- **Phishing-resistant MFA.** CISA recommends FIDO/WebAuthn or PKI-based MFA, which resists phishing, push bombing and SIM swaps; Mandiant suggests removing SMS as a factor.
- **Protect admin actions.** Okta recommends re-authentication for sensitive admin actions, dedicated policies and managed devices for administrators, and least-privilege admin roles.
- **Limit remote access tools** to an allowlist, and keep offline, tested backups (CISA).

## Detection

Okta and CISA point defenders at identity logs. Signals include: MFA factors reset and then used from a new device or an anonymizing proxy; new identity providers or federation settings added to the tenant; admin privileges granted or MFA requirements removed from policies; and sign-ins flagged as risky. CISA also advises auditing remote access software and watching for portable or in-memory remote tools, and Mandiant advises watching for rogue bastion hosts or virtual machines that are newly created or recently joined to a managed domain. Because the actors read incident chat, responders should move coordination to an out-of-band channel.

## Lessons

- A credential reset flow is an authentication system. Treat the help desk as part of the attack surface and give it the same rigour as the login page.
- Knowledge-based checks fail when the answers are in data leaks. Verify identity with something an impersonator cannot look up.
- MFA that can be reset by a phone call, or approved by a tired user, is only as strong as that path. Phishing-resistant factors close it.
- Federation settings and admin roles in the identity provider are crown jewels: alert on every change to them.
- Assume the attacker can read your incident channel; plan an out-of-band way to coordinate response.

## Sources

- [CISA and FBI AA23-320A: Scattered Spider (updated July 2025)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a)
- [Okta Security: Cross-Tenant Impersonation, Prevention and Detection (Aug 2023)](https://sec.okta.com/articles/2023/08/cross-tenant-impersonation-prevention-and-detection)
- [Mandiant: UNC3944 leverages SMS phishing for SIM swapping, ransomware and extortion](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-sms-phishing-sim-swapping-ransomware/)
- [Mandiant: Defending against UNC3944, hardening guidance (May 2025)](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations/)
- [Ars Technica: A phone call to helpdesk was likely all it took to hack MGM](https://arstechnica.com/security/2023/09/a-phone-call-to-helpdesk-was-likely-all-it-took-to-hack-mgm/)
