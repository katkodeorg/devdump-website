# Industroyer (CrashOverride)

Malware that spoke the grid's own control protocols to open circuit breakers directly. It is the most likely cause of the December 2016 blackout in part of Kyiv, and a newer version was aimed at Ukrainian substations in 2022.

## Affected

Electric substation equipment controlled over IEC 60870-5-101, IEC 60870-5-104, IEC 61850 and OPC DA, plus Siemens SIPROTEC relays (CVE-2015-5374); used against a transmission substation near Kyiv.

## Story

On 17 December 2016, almost a year after the first attack on Ukraine's grid, a transmission substation near Kyiv lost power; ESET describes part of the capital losing electricity for about an hour. In June 2017 ESET published its analysis of a malware platform it called Win32/Industroyer, and Dragos, which ESET had alerted on 8 June and which named it CrashOverride, published on the same day. The US NCCIC issued an alert on 12 June 2017.

ESET judged it highly probable that Industroyer caused the 2016 outage: it had exactly the needed capabilities and contained an activation timestamp of 17 December 2016. Dragos called it the first malware framework designed and deployed to attack electric grids. The 2015 attack had relied on attackers driving operators' screens by hand; Industroyer automated the attack and talked to the substation equipment itself.

In July 2021 CISA updated its alert: the US Government attributes the deployment of CrashOverride to Russian nation-state cyber actors. In April 2022 ESET and CERT-UA found a new version, Industroyer2, scheduled to run against high-voltage substations of a Ukrainian energy company on 8 April 2022.

## How it worked

Substations are controlled remotely through RTUs (remote terminal units) and protection relays, using standard protocols such as IEC 60870-5-101 (serial), IEC 60870-5-104 (the same over TCP/IP), IEC 61850 and OPC DA. These protocols were designed for isolated networks and, as CISA notes, lack authentication and authorisation: a device acts on a correctly formed command from whoever can reach it. ESET's point is that the attackers "didn't need to be looking for protocol vulnerabilities; all they needed was to teach the malware to speak those protocols".

Industroyer is modular:

- a **backdoor** that manages the attack and talks to command servers over Tor, with a second backdoor disguised as Notepad as a fallback;
- four **payloads**, one per protocol, that map the devices they can reach and then issue legitimate control commands to change the state of switches and circuit breakers. Dragos describes one sequence toggling breakers open and closed repeatedly;
- a **wiper** that erases registry keys and overwrites files so Windows systems will not boot, which slows recovery;
- a **denial-of-service tool** for Siemens SIPROTEC protection relays using the known flaw CVE-2015-5374, which leaves a relay unresponsive until it is reset by hand.

The operators configured the payloads for the specific site, and ESET notes that some components targeted particular ABB and Siemens products. The design generalises: the same approach works against any grid that uses these protocols.

## Timeline

- 2015-12-23: The first cyber attack on Ukraine's grid uses remote access to operators' workstations to cut power.
- 2016-12-17: A transmission substation near Kyiv is de-energised; Industroyer's activation timestamp matches this date.
- 2017-06-12: ESET publishes Win32/Industroyer and Dragos publishes CrashOverride; NCCIC issues an alert the same day.
- 2017-07-26: ESET's Anton Cherepanov and Robert Lipovsky present Industroyer at Black Hat USA.
- 2021-07-20: CISA updates its alert: the US Government attributes CrashOverride to Russian nation-state cyber actors.
- 2022-04-08: Industroyer2, speaking only IEC 104, is scheduled to run against high-voltage substations of a Ukrainian energy company, alongside wipers (ESET and CERT-UA).

## Impact

The 2016 outage was short, about an hour for part of Kyiv according to ESET, and Dragos expected the realistic scenario for such an attack to be hours or a few days of outage rather than anything cataclysmic. Its importance was what it proved: an attacker could build reusable software that switches off grid equipment directly, across vendors, without needing a software vulnerability in the protocol.

CISA warned that while the reported modules focus on protocols more common outside the United States, the approach could be adapted, and that the platform is extensible to other critical infrastructure. Industroyer2 in 2022 showed the same capability being rebuilt for a new target five years later.

## Fix

There is no single patch, because Industroyer abuses protocols working as designed. The relay denial of service used a known vulnerability (CVE-2015-5374), so keeping SIPROTEC relays updated removes that module's effect. CISA's recommendations:

- follow the Seven Steps to Effectively Defend Industrial Control Systems guidance and isolate control networks;
- use application allowlisting on static systems such as HMIs and servers;
- where field devices cannot authenticate commands, put ICS firewalls in front of them that inspect and allow only commands from authorised hosts;
- use multi-factor authentication, keep separate credentials and separate trust stores (no shared Active Directory) for corporate and control networks;
- keep backups and plans to restore wiped systems and operate manually.

## Detection

CISA notes that CrashOverride is second-stage malware that can operate without its command server, so signature detection may come too late; it recommends behavioural analysis to catch the earlier intrusion. NCCIC compiled indicators of compromise from ESET, Dragos and other sources.

Useful signals on the control network: hosts that are not SCADA servers sending IEC 104 or IEC 61850 commands, unusual scanning of OPC servers or ICS ports, bursts of breaker open and close commands, and Tor traffic or new services on Windows machines in the control environment. Passive ICS protocol monitoring makes many of these visible.

## Lessons

- Protocols without authentication trust the network; whoever reaches the network can operate the equipment.
- Attackers do not need a vulnerability to cause harm in OT; knowing the process and the protocol is enough.
- Wipers and relay attacks target recovery, so plan for manual operation and offline restoration.
- Old, known device bugs such as the SIPROTEC flaw stay useful to attackers while devices go unpatched.
- Monitor who sends control commands, not just whether commands are well formed.

## Sources

- [ESET: Win32/Industroyer, a new threat for industrial control systems (white paper)](https://www.welivesecurity.com/wp-content/uploads/2017/06/Win32_Industroyer.pdf)
- [ESET: Industroyer, biggest threat to industrial control systems since Stuxnet](https://www.welivesecurity.com/2017/06/12/industroyer-biggest-threat-industrial-control-systems-since-stuxnet/)
- [Dragos: CRASHOVERRIDE, analyzing the threat to electric grid operations](https://nsarchive.gwu.edu/sites/default/files/documents/3869008/Dragos-CRASHOVERRIDE-Analyzing-the-Threat-to.pdf)
- [CISA (NCCIC) alert: CrashOverride malware](https://www.cisa.gov/news-events/alerts/2017/06/12/crashoverride-malware)
- [ESET: Industroyer2, Industroyer reloaded](https://www.welivesecurity.com/2022/04/12/industroyer2-industroyer-reloaded/)
