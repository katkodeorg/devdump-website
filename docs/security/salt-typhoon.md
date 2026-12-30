# Salt Typhoon: espionage inside telecom routers

A long-running espionage campaign that the US and allied governments attribute to PRC state-sponsored actors. It got into telecom carriers through known, unpatched bugs in edge devices, then lived in the routers themselves.

## Affected

Backbone, provider edge and customer edge routers and other edge devices at telecom carriers and ISPs, plus government, transport, lodging and military networks in many countries (AA25-239A).

## Story

Salt Typhoon is the name Microsoft gave to a threat group; others track overlapping activity as GhostEmperor, RedMike, UNC5807 and OPERATOR PANDA. Governments use their own wording, and this case follows it.

On 13 November 2024 the FBI and CISA said their investigation had revealed "a broad and significant cyber espionage campaign": PRC-affiliated actors had compromised networks at multiple telecommunications companies, stolen customer call records, compromised the private communications of a limited number of people mainly in government or politics, and copied certain information that was subject to US law enforcement requests under court orders. In December 2024 CISA, NSA, FBI and partners in Australia, Canada and New Zealand published hardening guidance for communications infrastructure.

On 17 January 2025, per Recorded Future, the US Treasury sanctioned the Sichuan-based company Sichuan Juxinhe Network Technology for direct involvement. Recorded Future reported that the activity continued anyway, with attempts to exploit more than 1,000 Cisco devices between December 2024 and January 2025.

In 2025 a joint advisory from US agencies and partners in many other countries, AA25-239A, stated that "People's Republic of China (PRC) state-sponsored cyber threat actors" were behind the activity, that it had run since at least 2021, and that it was linked to China-based companies providing services to China's intelligence services.

## How it worked

There is no single bug. The advisories describe an access path built from old, known weaknesses in network equipment.

**Getting in.** AA25-239A says the actors had "considerable success" exploiting publicly known CVEs and avoidable weaknesses, and that zero-days had not been observed. Its examples are edge-device bugs that already had patches: Ivanti Connect Secure (CVE-2024-21887), Palo Alto PAN-OS GlobalProtect (CVE-2024-3400), the Cisco IOS XE web UI pair CVE-2023-20198 and CVE-2023-20273, and Cisco Smart Install (CVE-2018-0171). Recorded Future describes the IOS XE pair in use: the first for initial access through the web UI, the second to gain root privileges.

**Staying in.** Routers became the hiding place. The advisory lists changing access control lists to let attacker addresses in, enabling SSH or web management on unusual ports, adding GRE or IPsec tunnels (a GRE tunnel wraps traffic so it rides inside normal-looking packets), and running tools inside the on-box Linux container some Cisco devices offer, where activity is rarely monitored.

**Moving and collecting.** From one device the actors pivoted over trusted provider-to-provider and provider-to-customer links, went after authentication systems such as TACACS+ and RADIUS, used the routers' built-in packet capture and traffic mirroring to collect traffic and credentials, and enumerated other devices over SNMP. A router sees everything that crosses it, so owning one is a vantage point no endpoint gives.

## Timeline

- 2021: Per AA25-239A, the actors have been operating globally since at least 2021.
- 2024-11-13: FBI and CISA joint statement: PRC-affiliated actors compromised multiple telecom companies, stole call records and copied data subject to court-ordered law enforcement requests.
- 2024-12: CISA, NSA, FBI and Australian, Canadian and New Zealand partners publish Enhanced Visibility and Hardening Guidance for Communications Infrastructure.
- 2024-12: Recorded Future: from early December 2024 the group it calls RedMike tried to exploit more than 1,000 Internet-facing Cisco devices, mostly linked to telecom providers.
- 2025-01-17: Per Recorded Future, the US Treasury's OFAC sanctions Sichuan Juxinhe Network Technology for direct involvement.
- 2025-09-03: Joint advisory AA25-239A (last revised 3 September 2025) attributes the activity to PRC state-sponsored actors and details router persistence and hunting guidance.

## Impact

The joint statement lists what was taken: customer call records, private communications of a limited number of people mainly involved in government or politics, and copies of information subject to US law enforcement requests under court orders. AA25-239A says data stolen from telecom providers and from lodging and transport networks can let Chinese intelligence services identify and track their targets' communications and movements around the world.

The reach was wide: the advisory lists activity in the US, Australia, Canada, New Zealand, the UK and other countries, and Recorded Future saw targeted devices in more than 100 countries. Because the actors lived in routers and could pivot across trusted links, a compromise at one provider could put its customers and peers at risk too.

## Fix

There is no single patch. The guidance comes down to:

- **Patch edge devices** for the listed CVEs, and replace unsupported devices with supported ones.
- **Shrink the management surface.** Keep management off the Internet and on a dedicated network path; use SSHv2 and HTTPS only; disable Telnet, plain HTTP, unused services and Smart Install; use SNMPv3 only.
- **Make the config server the source of truth.** CISA's guidance says to store configurations centrally, push them to devices and not let devices be the trusted source of their own configuration.
- **Harden admin access** with public-key authentication and least privilege, and log every command through AAA accounting.

For people, Recorded Future notes that CISA and FBI recommended end-to-end encrypted messaging for sensitive communications.

## Detection

The advisories focus on device integrity rather than malware signatures:

- Compare running configurations with approved ones and investigate any change outside change management, especially new access-list entries, new local accounts, management services on non-default ports, and unexpected GRE or IPsec tunnels.
- Alert on use of the on-box Linux container, on packet capture or traffic mirroring that nobody scheduled, and on management logins from one device to another, which the December 2024 hardening guidance says the management network should not allow.
- Forward device logs over an encrypted channel to a central server with immutable storage, and use network flow monitoring at key ingress and egress points.

AA25-239A also includes indicators and detection rules for the Cisco IOS XE bugs.

## Lessons

- Network devices are computers that see all your traffic. Patch, log and monitor them like servers, not like appliances.
- Nation-state access often starts with a known CVE on an edge device that had a patch for months or years.
- If a device's running config is the only record of what it should be, an attacker can rewrite the truth. Keep config in a central source and diff it.
- Management planes should never face the Internet; one exposed web UI on a router can open a carrier.
- Traffic that crosses networks you do not control can be read there. End-to-end encryption protects content even when carriers are compromised.

## Sources

- [FBI and CISA: Joint statement on PRC targeting of commercial telecommunications infrastructure (Nov 2024)](https://www.cisa.gov/news-events/news/joint-statement-fbi-and-cisa-peoples-republic-china-prc-targeting-commercial-telecommunications)
- [CISA, NSA, FBI and partners AA25-239A: Countering Chinese state-sponsored actors compromise of networks worldwide](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-239a)
- [CISA and partners: Enhanced visibility and hardening guidance for communications infrastructure](https://www.cisa.gov/resources-tools/resources/enhanced-visibility-and-hardening-guidance-communications-infrastructure)
- [Recorded Future Insikt Group: RedMike (Salt Typhoon) exploits vulnerable Cisco devices](https://www.recordedfuture.com/research/redmike-salt-typhoon-exploits-vulnerable-devices)
