# Volt Typhoon: living off the land in critical infrastructure

US agencies assess that this PRC state-sponsored group broke into US critical infrastructure IT networks and quietly stayed, using only built-in admin tools and valid accounts, to be ready to disrupt operations in a crisis.

## Affected

IT networks of US communications, energy, transportation and water organizations, including in Guam (AA24-038A), entered through edge appliances and proxied through end-of-life small office and home routers.

## Story

In May 2023 Microsoft and a group of Five Eyes agencies (US, Australia, Canada, New Zealand, UK) went public about a PRC state-sponsored actor that Microsoft calls Volt Typhoon. Joint advisory AA23-144A focused on one trait: the actor "living off the land", using built-in tools such as `wmic`, `ntdsutil`, `netsh` and PowerShell instead of malware, so its activity blends in with normal administration. Microsoft said the actor had been active since mid-2021, got in through Internet-facing Fortinet FortiGuard devices, and assessed with moderate confidence that it was developing capabilities that could disrupt critical communications between the US and Asia in future crises.

In December 2023 Lumen's Black Lotus Labs described the KV-botnet, a network of hijacked small office and home office (SOHO) routers, mostly end-of-life models, that it assessed Volt Typhoon used to relay its traffic. AA24-038A points to a later US Department of Justice announcement that the US government had disrupted the botnet.

On 7 February 2024 CISA, NSA and FBI published AA24-038A with a sharper conclusion. They had confirmed compromises at multiple critical infrastructure organizations, and the group's choice of targets was "not consistent with traditional cyber espionage". They assessed with high confidence that the actors were "pre-positioning themselves on IT networks" to enable disruption of operational technology (OT, the systems that run physical processes) in the event of a major crisis or conflict with the United States, and had seen footholds lasting at least five years.

## How it worked

Like other cases in this library about state campaigns, there is no single bug. AA24-038A describes a repeated pattern.

**Initial access through edge appliances.** The group exploits known or zero-day bugs in Internet-facing routers, VPNs and firewalls; the advisory names Fortinet, Ivanti Connect Secure, NETGEAR, Citrix and Cisco devices. In one confirmed case it likely used CVE-2022-42475 in an unpatched FortiGate firewall, and a domain admin account was stored on the device.

**Hiding the source.** Traffic was relayed through multi-hop proxies, recently end-of-life Cisco and NETGEAR SOHO routers carrying the KV-botnet malware, so connections came from local ISPs near the victim.

**Living off the land.** Once inside, the actors connected over VPN with valid credentials, moved by Remote Desktop to the domain controller and copied the Active Directory database (`NTDS.dit`) to crack passwords offline. They used built-in Windows tools, rarely malware, and cleared logs selectively. No new executable means few EDR alerts; valid accounts mean few authentication alerts.

**Pre-positioning.** After credential theft the actors went quiet, did discovery focused on OT access, and came back periodically to refresh credentials. The advisory notes they tested access to OT assets with default vendor credentials.

## Timeline

- 2022-02: Black Lotus Labs: the SOHO router botnet it later named KV-botnet (its KV and JDY clusters) has been active since at least February 2022.
- 2023-05-24: Microsoft and Five Eyes agencies publish AA23-144A on a PRC state-sponsored actor living off the land.
- 2023-12: Black Lotus Labs publishes its KV-botnet investigation, assessing Volt Typhoon as at least one user of the end-of-life router botnet.
- 2024-02-07: CISA, NSA and FBI publish AA24-038A: confirmed compromises in critical infrastructure and a high-confidence assessment of pre-positioning for disruption.
- 2024-03-07: AA24-038A updated to add a recommendation to plan end of life for technology past its supported lifecycle.

## Impact

AA24-038A confirmed compromises of IT networks at organizations mainly in the communications, energy, transportation and water sectors, in the continental US and its territories including Guam; some victims were small organizations providing critical services to larger ones. It found footholds of at least five years in some networks.

The point was not data theft. Industry reporting cited in the advisory says the actors did not exfiltrate data after dumping credentials. The concern is what the access enables: the advisory warns of potential disruption such as manipulating heating and cooling in server rooms or disrupting critical energy and water controls.

## Fix

AA24-038A's recommendations:

- **Harden the edge.** Patch Internet-facing appliances first, prioritizing those the group is known to exploit; keep management interfaces off the Internet; plan to replace devices past their supported lifecycle.
- **Protect credentials.** Do not store credentials on appliances; use phishing-resistant MFA; separate admin accounts; in hybrid cloud, keep privileged cloud roles cloud-native rather than synced from Active Directory.
- **If compromise is found, assume full domain compromise**, since the group steals `NTDS.dit`: reset all domain and local account passwords including `krbtgt`, change all network device secrets, audit device configurations and update firmware.

For SOHO devices, AA23-144A asks owners not to expose management interfaces to the Internet so the routers cannot be repurposed as relays.

## Detection

Living off the land defeats signature detection, so the advisories push behaviour and baselines.

- Know what normal admin activity looks like, then look for deviations: built-in tools run by unusual accounts, at unusual times, or against the domain controller.
- Investigate every Windows Security log clear (event ID 1102), since logs are rarely cleared legitimately.
- Review application logs that persist longer than security logs, such as ESENT database logs, which can show `NTDS.dit` being copied from a shadow copy; assume long dwell time.
- Watch VPN and remote logins for impossible travel or unexpected sources, and baseline OT network traffic.

AA23-144A lists command-line patterns to hunt for, warning that benign admin work can match them.

## Lessons

- Attackers who use your own admin tools leave no malware to catch. Detection has to come from knowing what normal looks like.
- Edge appliances and VPNs are the front door for state actors. Patch them first, and never store domain credentials on them.
- End-of-life routers are not harmless: they become relays that make hostile traffic look local.
- If your domain controller's database leaves the building, every password in it is gone. Plan for a full credential reset.
- Access to IT networks can be a stepping stone to physical processes. Segment OT and do not leave default vendor credentials.

## Sources

- [CISA, NSA, FBI and partners AA24-038A: PRC state-sponsored actors compromise US critical infrastructure](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a)
- [CISA, NSA, FBI and Five Eyes partners AA23-144A: PRC state-sponsored actor living off the land](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-144a)
- [Black Lotus Labs (Lumen): the KV-botnet investigation](https://blog.lumen.com/routers-roasting-on-an-open-firewall-the-kv-botnet-investigation/)
- [Microsoft Threat Intelligence: Volt Typhoon targets US critical infrastructure with living-off-the-land techniques](https://www.microsoft.com/en-us/security/blog/2023/05/24/volt-typhoon-targets-us-critical-infrastructure-with-living-off-the-land-techniques/)
