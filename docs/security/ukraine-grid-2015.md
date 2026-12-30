# Ukraine power grid attack (December 2015)

On 23 December 2015 attackers used stolen credentials and the utilities' own remote access to open breakers at three Ukrainian distribution companies, cutting power to about 225,000 customers, then wiped systems to slow recovery.

## Affected

Three Ukrainian regional electricity distribution companies (oblenergos) and about 225,000 customers; three other organisations were intruded upon without operational impact (ICS-CERT).

## Story

Late in the afternoon of 23 December 2015, operators at Ukrainian regional power distributors watched their control systems act on their own. Wired describes an operator at Prykarpattyaoblenergo seeing the cursor move across the screen, open breakers at a substation and confirm the action, then being logged out with a changed password. Within 30 minutes of each other, three distribution companies (oblenergos) lost control of parts of their networks and about 225,000 customers lost power.

A US interagency team from ICS-CERT, US-CERT, the Department of Energy, the FBI and NERC travelled to Ukraine and, after interviewing staff at six organisations, concluded that the outages were caused by external cyber attackers. ESET had already found the BlackEnergy trojan, an SSH backdoor and the destructive KillDisk component at several of the distribution companies. The SANS ICS and E-ISAC analysis of March 2016 reconstructed the campaign from public and shared information. It is widely described as the first confirmed cyber attack to cause a power outage; Wired calls it "the first confirmed hack to take down a power grid".

In July 2021 CISA updated its alert: the US Government attributes this activity to Russian nation-state cyber actors.

## How it worked

No single software vulnerability made this possible. It was a long intrusion that ended with the attackers operating the grid through the operators' own tools.

1. **Access.** Spear-phishing emails carried Microsoft Office documents that installed the BlackEnergy 3 malware on business networks. ICS-CERT notes that BlackEnergy's role is not certain and suspects it was used to obtain credentials.
2. **Credentials and reconnaissance.** For six months or more, according to the E-ISAC report, the attackers harvested credentials, took over Windows domain controllers, and mapped the networks, including VPN connections from the business network into the industrial control system (ICS) network. Those VPNs appear to have lacked two-factor authentication.
3. **The outage.** Using legitimate credentials over the VPNs, the attackers opened breakers either through existing remote administration tools or through the utilities' SCADA client software, the HMI (human-machine interface) operators normally use.
4. **Hampering recovery.** They wiped systems with the KillDisk malware, including some Windows-based HMIs, corrupted the firmware of serial-to-Ethernet converters at substations so that remote commands no longer reached them, scheduled outages of the control centres' uninterruptible power supplies, and, in one case, flooded a call centre with calls so customers could not report outages.

The lesson the analyses draw is that remote access and native tools were enough: once the attackers held valid credentials, the ICS accepted their commands as an operator's.

## Timeline

- 2015: Attackers gain access to the oblenergos' business networks more than six months before the outage, according to the E-ISAC analysis.
- 2015-12-23: From about 15:35 local time, Kyivoblenergo reports seven 110 kV and 23 35 kV substations disconnected for three hours; three oblenergos are hit within 30 minutes.
- 2016-02-25: ICS-CERT publishes alert IR-ALERT-H-16-056-01 after a US interagency team's interviews in Ukraine.
- 2016-03-18: SANS ICS and the E-ISAC publish their analysis of the attack on the Ukrainian power grid.
- 2021-07-20: CISA updates the alert: the US Government attributes the activity to Russian nation-state cyber actors.

## Impact

ICS-CERT reports about 225,000 customers lost power across three distribution companies. Kyivoblenergo described seven 110 kV and 23 35 kV substations disconnected for three hours, and Wired reports outages of one to six hours across the affected areas. The E-ISAC rated the event low on a macro scale of power system impact, because the outage affected a very small share of Ukraine's power consumers and its duration was limited.

The longer damage was to the control systems. With converter firmware destroyed and systems wiped, ICS-CERT found the companies still running under constrained operations when it reported, and Wired notes that more than two months later breakers at affected substations were still being operated by hand. The attack proved that remote intrusion could switch off electricity for a large population and deliberately prolong the recovery.

## Fix

There was no patch to apply: the attackers used valid credentials and the utilities' own remote access and control software. ICS-CERT's recommendations are the standard ICS defences that would have raised the cost of every step:

- isolate ICS networks from untrusted networks, lock down unused ports and services, and use one-way data diodes where data only needs to flow out;
- limit remote access, make it operator-controlled and time-limited, and require strong multi-factor authentication; no persistent vendor connections;
- allowlist applications on static systems such as HMIs and servers;
- keep asset inventories and patch, and build contingency plans for safe manual operation that assume the ICS is working against you.

The E-ISAC also stresses continuous network security monitoring inside the ICS, which the targets appear to have lacked.

## Detection

The attack was noticed when operators saw breakers open by themselves and lost control of their screens. Earlier signals existed but were not watched: BlackEnergy infections on business networks (ICS-CERT pointed defenders to published YARA signatures for it), credential theft and domain controller compromise, VPN logins into the ICS at unusual times or from unusual sources, and remote administration tools used on control system hosts.

The E-ISAC report frames detection as an active-defence problem: an adversary inside for six months has many chances to be caught, if someone is monitoring ICS network traffic and logs for abnormal behaviour.

## Lessons

- Valid credentials plus remote access beat most perimeter controls; protect ICS VPNs with strong MFA and monitor every session.
- Attackers will use your own operator tools. Detection must look for abnormal use of legitimate software, not only for malware.
- Plan and rehearse manual operation: that is how Ukraine restored power while its control systems were broken.
- Destructive steps (wipers, firmware corruption, UPS sabotage) target recovery; keep spares, backups and offline procedures.
- Dwell time is an opportunity: months of reconnaissance on the business network could have been spotted.

## Sources

- [CISA ICS alert IR-ALERT-H-16-056-01: Cyber-attack against Ukrainian critical infrastructure](https://www.cisa.gov/news-events/ics-alerts/ir-alert-h-16-056-01)
- [SANS ICS and E-ISAC: Analysis of the cyber attack on the Ukrainian power grid (March 2016)](https://nsarchive.gwu.edu/sites/default/files/documents/3891751/SANS-and-Electricity-Information-Sharing-and.pdf)
- [Wired: Inside the cunning, unprecedented hack of Ukraine's power grid](https://www.wired.com/2016/03/inside-cunning-unprecedented-hack-ukraines-power-grid/)
- [ESET: BlackEnergy and the Ukrainian power outage, what we really know](https://www.welivesecurity.com/2016/01/11/blackenergy-and-the-ukrainian-power-outage-what-we-really-know/)
