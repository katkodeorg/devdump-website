# Unitronics PLC defacements at US water utilities

In late 2023 attackers logged in to Internet-facing Unitronics PLCs that still used a default password or none, replaced their control logic and defaced their screens. A water utility in Aliquippa, Pennsylvania, had to switch a booster station to manual.

## Affected

Unitronics Vision Series (and Samba) PLCs and HMIs reachable from the Internet with default or no passwords; CVE-2023-6448 covers VisiLogic before 9.9.00. FBI counted at least 75 compromised US devices, 34 in water.

## Story

A programmable logic controller (PLC) is the small industrial computer that runs a physical process: it reads sensors and switches pumps and valves according to its program, usually written as *ladder logic*. Unitronics, an Israeli company, makes Vision Series PLCs that include an HMI (human-machine interface), the operator screen, and water utilities use them to run pump stations.

In October 2023 a persona called CyberAv3ngers claimed attacks on Israeli PLCs on Telegram. From 22 November 2023 the same actors reached US water and wastewater facilities. Claroty reports that the Municipal Water Authority of Aliquippa, Pennsylvania, found a booster station PLC (a Unitronics V570) showing the message "Every equipment 'made in Israel' is CyberAv3ngers legal target". The station raised an alarm, and staff shut it down and ran it manually. CISA said there was no known risk to drinking water.

No software exploit was needed. CISA's alert of 28 November 2023 points to poor password security and exposure to the Internet, and asks operators to make sure the Unitronics default password is not in use. The joint advisory AA23-335A, from FBI, CISA, NSA, EPA and the Israel National Cyber Directorate, attributes CyberAv3ngers to cyber actors affiliated with Iran's Islamic Revolutionary Guard Corps (IRGC). In December 2023 the default-password weakness was published as CVE-2023-6448; CISA's advisory credits the finding to its own awareness of active exploitation.

## How it worked

The weakness is CWE-1188, *initialization of a resource with an insecure default*, and CWE-798, hard-coded credentials, as NVD and CISA's advisory ICSA-23-348-15 classify it. The devices shipped with a well-known default administrative password and accepted remote programming over the network.

Per AA23-335A, the actors found devices with communications on the default TCP port `20256`, which Unitronics' PCOM protocol uses, and authenticated with the default password or no password at all.

Once logged in, the actors had the same rights as the engineer who programs the device. FBI found they:

- erased the original ladder logic and loaded their own, which had no inputs or outputs, so the PLC stopped controlling anything;
- renamed the device and changed its communication port, so remote operators could not reconnect;
- set an older software version on the logic so the utility's engineering workstation could no longer talk to it;
- disabled upload and download and set a password on uploads, so the defacement could not be pushed off remotely;
- put a splash page on the HMI screen that hid the normal readings.

The effect was a controller that no longer ran its process, could not be fixed from the office, and needed a site visit or a factory reset.

## Timeline

- 2023-09: Between 13 September and 30 October, the CyberAv3ngers Telegram channel posts both real and false claims of attacks on Israeli PLCs (AA23-335A).
- 2023-11-22: IRGC-affiliated actors begin accessing US water and wastewater facilities that run Unitronics Vision Series PLCs (AA23-335A).
- 2023-11-25: The Municipal Water Authority of Aliquippa reports the attack on a booster station and switches to manual operation (Claroty).
- 2023-11-28: CISA alert on exploitation of Unitronics PLCs in water systems: change default passwords and take PLCs off the Internet.
- 2023-12-01: FBI, CISA, NSA, EPA and INCD publish joint advisory AA23-335A on IRGC-affiliated actors exploiting PLCs.
- 2023-12-14: CISA advisory ICSA-23-348-15 details CVE-2023-6448 (CVSS 9.8; the CVE record was published on 5 December), fixed in VisiLogic 9.9.00.
- 2024-02-02: The US Treasury sanctions six officials of the IRGC Cyber-Electronic Command (Rewards for Justice).
- 2024-12-18: AA23-335A is updated: at least 75 devices compromised in the US between November 2023 and January 2024, at least 34 in water.

## Impact

The updated AA23-335A reports that, between November 2023 and January 2024, the actors compromised at least 75 US devices in likely four waves, including at least 34 in the water and wastewater sector, and victims in several other countries. The UK NCSC also saw PLCs targeted.

The visible damage was defacement and loss of control rather than a physical incident. At Aliquippa the targeted booster station regulated pressure to elevated parts of the system, and the authority's chairman told local press it was on its own network, separate from the treatment plant. CISA reported no known risk to the water supply. The incident still forced manual operation, site visits and reprogramming, and the advisory warns that the same access could allow "more profound cyber-physical effects" depending on configuration.

Claroty noted close to 2,000 Unitronics devices visible on the Internet in a Shodan search at the time.

## Fix

Unitronics fixed CVE-2023-6448 in VisiLogic 9.9.00; CISA's advisory lists VisiLogic before 9.9.00 and PLC OS versions before 12.38 as affected, and the agencies ask for the newest firmware for each model. The agencies' immediate steps:

- upgrade the engineering software and firmware, and set a strong password; make sure the Unitronics default password is not in use;
- use the new security elements in the project: TCP/IP, upload, INFO mode and SD card passwords;
- disconnect PLCs from the public Internet, and if remote programming is needed, require a strong password and put the device behind a VPN, gateway or firewall that enforces MFA and blocks brute force;
- change the default port and device name, and keep backups of PLC and HMI programs so a device can be restored.

Longer term: segment OT networks (the Purdue Model), inventory Internet-reachable assets, and authenticate every change to controller logic.

## Detection

The attack was found by its effects: a defaced HMI screen and a station alarm. For exposure, defenders can inventory their own Internet-facing addresses and look for industrial services answering on well-known ports such as `20256`, which is how the attackers found targets too.

On the network, watch for PCOM sessions from outside the expected engineering hosts, repeated login attempts, and program downloads or configuration changes outside a change window. The agencies recommend a device control list for which workstations may connect to OT devices, and firewalls that can spot brute forcing. Keeping known-good copies of ladder logic lets operators compare what runs on the device with what should.

## Lessons

- A default password on an Internet-reachable device is the vulnerability; no exploit is needed when the login works.
- Ship devices that force a unique password at setup. CISA's Secure by Design guidance asks manufacturers to eliminate default passwords.
- Controllers that run physical processes should never be directly reachable from the Internet; put remote access behind a VPN with MFA.
- Keep offline backups of controller programs: recovery here meant reloading logic and sometimes a factory reset.
- Know what you expose. A periodic inventory of your own Internet-facing assets finds these devices before scanners do.

## Sources

- [CISA AA23-335A: IRGC-affiliated cyber actors exploit PLCs in multiple sectors (updated December 2024)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-335a)
- [CISA alert: Exploitation of Unitronics PLCs used in Water and Wastewater Systems (28 November 2023)](https://www.cisa.gov/news-events/alerts/2023/11/28/exploitation-unitronics-plcs-used-water-and-wastewater-systems)
- [CISA ICSA-23-348-15: Unitronics Vision and Samba series (CVE-2023-6448)](https://www.cisa.gov/news-events/ics-advisories/icsa-23-348-15)
- [NVD: CVE-2023-6448](https://nvd.nist.gov/vuln/detail/CVE-2023-6448)
- [Claroty Team82: Opportunistic hacktivists target PLCs at US water facility](https://claroty.com/team82/research/opportunistic-hacktivists-target-plcs-at-us-water-facility)
- [Rewards for Justice: CyberAv3ngers](https://www.rewardsforjustice.net/rewards/cyberav3ngers/)
