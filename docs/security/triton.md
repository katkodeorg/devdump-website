# TRITON: malware aimed at an industrial safety system

In 2017 attackers inside a petrochemical plant reprogrammed Schneider Electric Triconex safety controllers, which exist to shut a plant down safely. A failed attempt tripped the plant and exposed the first known malware built to tamper with safety systems.

## Affected

Schneider Electric Triconex Tricon safety controllers (MP model 3008, firmware 10.0 to 10.4, in the CVEs) reached from a compromised TriStation engineering workstation; one disclosed victim, a plant in Saudi Arabia.

## Story

Industrial plants have two layers of automation. A distributed control system (DCS) runs the process; a separate **safety instrumented system** (SIS) watches for dangerous conditions and, if they occur, brings the process to a safe state or shuts it down. The SIS is the last automated line of defence before physical safeguards like relief valves.

MIT Technology Review reports that in June 2017 a safety system at a petrochemical plant in Saudi Arabia tripped and halted the plant, an event first blamed on a mechanical fault, and that several more systems tripped in August, after which the owner called in investigators. Mandiant (then part of FireEye), which responded, found that the attackers had gained remote access to an SIS engineering workstation and used a purpose-built framework to reprogram Triconex controllers made by Schneider Electric. The controllers had shut down when program code on their redundant processors failed a validation check.

Mandiant disclosed the malware as TRITON on 14 December 2017, and the US ICS-CERT (now part of CISA) published its analysis under the name HatMan on 18 December. Mandiant assessed with moderate confidence that the attackers were developing the ability to cause physical damage and shut the plant down by accident; MIT Technology Review reports that they had been in the company's IT network since 2014. Mandiant noted that TRITON followed Stuxnet and Industroyer as one of very few malware families aimed at industrial control systems; Nozomi Networks researchers later called it the first ICS cyber attack on safety instrumented systems.

## How it worked

Engineers program Triconex controllers from a Windows workstation running Schneider's TriStation software, which talks to the controllers over the **TriStation protocol** on UDP port 1502. CISA's analysis notes that the protocol is undocumented but has no authentication or encryption; IP-based access lists on the controller are the only filter, and they do not stop a compromised engineering workstation.

The attackers placed `trilog.exe`, named to look like a legitimate Triconex log viewer, on the SIS engineering workstation. It was a Python program compiled for Windows, with the attackers' own implementation of the TriStation protocol, plus two payload files. Mandiant found that it added the attackers' code to the controller's program while leaving the legitimate safety logic in place, and that it tried to hide that code if the controller faulted.

The payload did more than add logic. Using flaws in the controller firmware, it gave the attackers privileged, ongoing access to the controller from the safety network. ICS-CERT's advisory ICSA-18-107-02 describes the flaws as CVE-2018-7522 (system call registers stored at a fixed location that could be modified to gain supervisor access) and CVE-2018-8872 (system calls reading addresses from the program area without checks), both CWE-119.

Two things limited it. The controller's physical key switch had to be in `PROGRAM` mode to load the payload, and a conditional check in the attackers' script kept the payload from persisting, which Mandiant believes led to the failed validation and the shutdown.

## Timeline

- 2014: The attackers are in the petrochemical company's corporate IT network, according to MIT Technology Review.
- 2017-06: A safety system trips and halts the plant; the cause is first thought to be mechanical (MIT Technology Review).
- 2017-08: Several more safety systems trip and the plant shuts down again; investigators are called in and find the malware.
- 2017-12-14: Mandiant (FireEye) discloses the TRITON attack framework, without attributing it.
- 2017-12-18: US ICS-CERT publishes malware analysis report MAR-17-352-01, HatMan, with detection rules.
- 2018-05-03: ICS-CERT's updated advisory ICSA-18-107-02 lists firmware flaws in Tricon MP 3008 versions 10.0 to 10.4, found during the HatMan investigation.
- 2018-08: Nozomi Networks researchers present a reverse-engineering study of TRITON and its controller payload at Black Hat USA 2018.

## Impact

The visible damage was two unplanned shutdowns of a petrochemical plant, with the cost and risk of restarting a complex process. The real significance was the target. ICS-CERT wrote that HatMan surpassed Stuxnet and Industroyer "with the ability to directly interact with, remotely control, and compromise a safety system". A safety controller that has been tampered with may fail to act when the process becomes dangerous; MIT Technology Review notes that at this plant the worst case could have included toxic gas release or explosions.

MIT Technology Review also reports that Dragos later saw the group behind TRITON researching targets outside the Middle East, including North America. No other confirmed TRITON deployment is described in the sources used here.

## Fix

Schneider Electric issued security notification SEVD-2017-347-01 and, per ICSA-18-107-02, recommended upgrading to Tricon CX version 11.4, which it describes as compliant with the IEC 62443 standard and hardened against HatMan's techniques. Schneider also offered to collect data from each Tricon installation and check it for the malware.

The operational controls matter as much as firmware. Guidance from Mandiant, CISA's report and Schneider:

- keep safety controllers on isolated networks, connected only where needed, ideally through one-way gateways for data that leaves them;
- keep controllers in locked cabinets, never leave the key switch in `PROGRAM`, and make operator stations alarm whenever it is;
- do not connect TriStation workstations to wider networks, avoid removable media for program transfers, and apply strict access control and application allowlisting on anything that can reach the SIS.

## Detection

The incident was found because the safety system tripped, which is a reminder to investigate unexplained trips rather than write them off. ICS-CERT published YARA rules matching the three files (`trilog.exe`, `inject.bin`, `imain.bin`) for scanning engineering workstations, while noting that the controller itself cannot be scanned this way.

On the network, defenders can watch for TriStation traffic (UDP 1502) from anything other than the approved engineering workstation and for program downloads outside a change window. Physically, the key position is a strong signal: Mandiant recommends change management for key changes and regular audits of the key state.

## Lessons

- Safety systems need the strongest isolation in the plant; integration with the control network for convenience widens the path to them.
- Industrial protocols without authentication trust whoever can reach them, so the engineering workstation is effectively the controller's password.
- Physical controls still work: a key switch that blocks programming is only useful if it is not left in PROGRAM.
- Unexplained safety trips are security events until proven otherwise; the first one here was blamed on a mechanical fault.
- Long dwell time in IT networks is how attackers reach OT; detection in the corporate network protects the plant too.

## Sources

- [Mandiant: Attackers deploy new ICS attack framework TRITON and cause operational disruption](https://cloud.google.com/blog/topics/threat-intelligence/attackers-deploy-new-ics-attack-framework-triton/)
- [CISA (ICS-CERT) MAR-17-352-01: HatMan, safety system targeted malware](https://www.cisa.gov/sites/default/files/documents/MAR-17-352-01%20HatMan%E2%80%94Safety%20System%20Targeted%20Malware_S508C.pdf)
- [CISA ICSA-18-107-02: Schneider Electric Triconex Tricon (CVE-2018-7522, CVE-2018-8872)](https://www.cisa.gov/news-events/ics-advisories/icsa-18-107-02)
- [NVD: CVE-2018-7522](https://nvd.nist.gov/vuln/detail/CVE-2018-7522)
- [Di Pinto, Dragoni and Carcano (Black Hat USA 2018): TRITON, the first ICS cyber attack on safety instrument systems](https://i.blackhat.com/us-18/Wed-August-8/us-18-Carcano-TRITON-How-It-Disrupted-Safety-Systems-And-Changed-The-Threat-Landscape-Of-Industrial-Control-Systems-Forever-wp.pdf)
- [MIT Technology Review: Triton is the world's most murderous malware, and it's spreading](https://www.technologyreview.com/2019/03/05/103328/cybersecurity-critical-infrastructure-triton-malware/)
