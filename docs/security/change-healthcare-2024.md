# Change Healthcare ransomware attack (2024)

In February 2024 criminals logged in to a Change Healthcare remote access portal that had no MFA, spent nine days moving through the network and stealing data, then deployed ALPHV/BlackCat ransomware, disrupting US claims, payments and prescriptions for weeks.

## Affected

Change Healthcare, part of UnitedHealth Group's Optum, which moves claims and payments between US providers, pharmacies and insurers; stolen files could cover a substantial proportion of people in America.

## Story

Change Healthcare is plumbing for the US health system: it passes information, claims and payments between physicians, pharmacists, health plans and governments. UnitedHealth Group acquired it in late 2022 for USD 13 billion, Cybersecurity Dive reports, and folded it into Optum.

On the morning of 21 February 2024 ransomware from a group calling itself ALPHV or BlackCat encrypted Change's systems. UnitedHealth's CEO, Andrew Witty, told the Senate Finance Committee that, not knowing the entry point, the company immediately severed connectivity with Change's data centers to stop any spread; it contacted the FBI within hours. Pharmacies had to submit claims by hand and small practices struggled to make payroll.

On 1 May Witty gave the sworn account of how it began: "On February 12, criminals used compromised credentials to remotely access a Change Healthcare Citrix portal, an application used to enable remote access to desktops. The portal did not have multi-factor authentication." The attackers moved laterally, exfiltrated data, and deployed ransomware nine days later. Witty said the decision to pay a ransom was theirs as CEO. The amount was not stated; Krebs on Security had reported a transaction worth about USD 22 million to a BlackCat-linked cryptocurrency address on 1 March.

The payment did not end it. An affiliate called "Notchy" complained that BlackCat had kept the whole ransom and that the stolen data was still in the affiliate's hands, and BlackCat then shut down in what researchers described as an exit scam.

## How it worked

The intrusion followed the standard pattern for modern ransomware, which CISA, the FBI and HHS describe in their ALPHV/BlackCat advisory.

1. **Valid credentials on a remote access gateway.** A Citrix portal gave remote desktop access from the Internet. It accepted a username and password alone. TechTarget notes that the attack apparently did not exploit any Citrix vulnerability: the attackers simply logged in with compromised credentials.
2. **Dwell time.** For nine days the attackers moved laterally and copied data out. The advisory says BlackCat affiliates typically install legitimate remote access software and tunnelling tools after getting in and create accounts for domain access.
3. **Double extortion.** Ransomware as a service splits work between developers and **affiliates** who break in. They steal data before encrypting it, so the victim pays twice over: to get systems back and to keep data from being published.
4. **Encryption.** On 21 February the ransomware locked Change's systems. Witty later explained why recovery was slow: the attack locked backup systems built inside Change before the acquisition, and Change's legacy technology meant primary and backup environments were not isolated from each other.

The root cause is not a software bug but a missing control. Multi-factor authentication on an Internet-facing remote access portal is the one control that stops a stolen password from being enough.

## Timeline

- 2022: UnitedHealth Group completes its acquisition of Change Healthcare late in the year, per Cybersecurity Dive.
- 2023-12-19: Advisory AA23-353A on ALPHV/BlackCat is first released (FBI, CISA and HHS update it on 27 February 2024, after the attack began); Krebs reports the FBI infiltrated the group in late December.
- 2024-02-12: Attackers use compromised credentials on a Change Healthcare Citrix portal without MFA.
- 2024-02-21: ALPHV/BlackCat ransomware encrypts Change's systems; UnitedHealth severs connectivity and contacts the FBI within hours.
- 2024-03-01: A transaction worth about USD 22 million reaches a cryptocurrency address researchers tie to BlackCat, per Krebs.
- 2024-03-03: A BlackCat affiliate complains that the group kept the ransom and says the stolen data is still in the affiliate's hands.
- 2024-03-05: BlackCat says it is shutting down; researchers call it an exit scam on affiliates.
- 2024-03-07: 99 percent of pre-incident pharmacies can process claims again, per UnitedHealth.
- 2024-04-22: UnitedHealth says stolen files contain health and personal data that could cover a substantial proportion of people in America.
- 2024-05-01: Andrew Witty testifies to the Senate Finance Committee: no MFA on the Citrix portal, ransomware nine days after entry.

## Impact

Claims, payments and prescriptions across the US health system were disrupted for weeks. By 7 March, 99 percent of pre-incident pharmacies could process claims; by Witty's May testimony payment processing by Change was at about 86 percent of pre-incident levels. As of 26 April UnitedHealth had advanced more than USD 6.5 billion in accelerated payments and interest-free loans to providers. TechTarget reports UnitedHealth's first-quarter results put the cost of the attack at USD 872 million.

UnitedHealth said files with protected health information and personal data could cover a substantial proportion of people in America, though it had not seen doctors' charts or full medical histories among them. Cybersecurity Dive summarised it as data on a third of US residents.

## Fix

Witty described the rebuild: experts from Google, Microsoft, Cisco, Amazon, Mandiant and Palo Alto Networks helped replace thousands of laptops, rotate credentials, rebuild Change's data center network and core services, and add new server capacity, delivering a new environment in weeks.

The preventive controls come from the CISA, FBI and HHS advisory and the testimony:

- multi-factor authentication on every Internet-facing access path, preferably phishing-resistant FIDO/WebAuthn or PKI-based MFA, which also resists push bombing and SIM swaps;
- inventory remote access gateways, including those inherited through acquisitions, and bring them up to the parent company's standard;
- isolate backups from the production environment so ransomware cannot lock both;
- train staff against help desk impersonation, a technique the advisory says BlackCat affiliates use.

## Detection

Nine days passed between entry and encryption, which is the window detection has to use. The advisory lists what BlackCat affiliates tend to do in that window: install legitimate remote access tools such as AnyDesk, Mega sync and Splashtop, use tunnelling tools such as Plink and Ngrok, create new accounts, and stage data for exfiltration. Each of those is visible to endpoint and network monitoring when it is unexpected.

At the edge, watch remote access gateways for logins from new devices, locations or times, and for accounts that never used the portal before. Large outbound transfers from internal servers are another late but strong signal. CISA, FBI and HHS published indicators of compromise and ATT&CK mappings for BlackCat to support hunting.

## Lessons

- One Internet-facing login without MFA was the root cause. Audit every remote access path, not just the main one.
- Acquisitions bring old infrastructure. Treat an acquired company's systems as untrusted until they meet your standards.
- Backups that share a network with production can be encrypted with it. Isolate them and test restores.
- Paying a ransom does not guarantee deletion: after payment, the affiliate said it still held the data.
- Attackers often dwell for days before encrypting. Hunt for new remote access tools, new accounts and large outbound transfers.
- Concentration is a risk: one clearing company's outage stalled payments across the health system.

## Sources

- [Testimony of Andrew Witty, CEO, UnitedHealth Group (Senate Finance Committee, 1 May 2024)](https://www.finance.senate.gov/imo/media/doc/0501_witty_testimony.pdf)
- [CISA, FBI and HHS AA23-353A: #StopRansomware, ALPHV Blackcat](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-353a)
- [UnitedHealth Group: Updates on Change Healthcare Cyberattack (22 April 2024)](https://www.unitedhealthgroup.com/newsroom/2024/2024-04-22-uhg-updates-on-change-healthcare-cyberattack.html)
- [Krebs on Security: BlackCat Ransomware Group Implodes After Apparent Payment by Change Healthcare](https://krebsonsecurity.com/2024/03/blackcat-ransomware-group-implodes-after-apparent-22m-ransom-payment-by-change-healthcare/)
- [Cybersecurity Dive: 5 technical takeaways from UnitedHealth CEO's testimony](https://www.cybersecuritydive.com/news/unitedhealth-change-attack-tech-takeaways/715200/)
- [TechTarget: Change Healthcare breached via Citrix portal with no MFA](https://www.techtarget.com/searchsecurity/news/366582824/Change-Healthcare-breached-via-Citrix-portal-with-no-MFA)
