# Zerologon

Netlogon's handshake encrypted with AES-CFB8 and a fixed all-zero IV, so an attacker with network access to a domain controller could pass authentication about 1 time in 256 by sending zeros, impersonate any computer and take over the Windows domain.

## Affected

Windows Server domain controllers running the Netlogon Remote Protocol (MS-NRPC) without the August 2020 updates; third-party devices using Netlogon stayed exposed until enforcement mode (February 2021).

## Story

Netlogon is the RPC service on Windows domain controllers (DCs) that, among other jobs, lets domain-joined computers authenticate and change their machine account passwords. Unlike other Windows RPC services it uses its own cryptographic handshake, a legacy of Windows NT, in which client and server prove they share a secret derived from the computer account's password.

Tom Tervoort of the security firm Secura, who had already found a less severe Netlogon flaw (CVE-2019-1424) that needed a person-in-the-middle position, looked closer at that handshake and found an authentication bypass that needed no credentials at all. Microsoft fixed it on 11 August 2020 and rated it Critical; Secura reports a CVSS score of 10.0 from Microsoft, which NVD also gives. On 11 September Secura published a whitepaper, naming it Zerologon, with a tool to test whether a DC was patched but no full exploit, warning that one could be built from the patch.

When CISA issued Emergency Directive 20-04 on 18 September 2020, it cited the availability of exploit code in the wild and gave federal agencies until 21 September to patch every domain controller. In an October 2020 advisory (AA20-283A), CISA reported APT actors chaining VPN flaws such as Fortinet CVE-2018-13379 with Zerologon against government networks.

## How it worked

Each Netlogon session starts with the client and server swapping 8-byte random challenges and deriving a session key from them and the shared secret. The client proves it knows the key by sending a credential: its own challenge transformed by `ComputeNetlogonCredential`. In the AES version that function uses **AES-CFB8** (8-bit cipher feedback) with an initialisation vector (IV) fixed by the specification at 16 zero bytes. CFB8 is only secure with a random, unique IV.

Tervoort's whitepaper explains what goes wrong. CFB8 encrypts one byte at a time: it runs AES over a 16-byte register, takes the first output byte, XORs it into the next plaintext byte, and shifts that ciphertext byte into the register. If the register starts all-zero and the plaintext is all-zero, then whenever the first AES output byte is 0, which happens for 1 key in 256, every output byte is 0 and the register never changes. So the ciphertext of an all-zero plaintext is all-zero.

The client chooses its own challenge, so an attacker can send zeros and submit a credential of zeros. Each attempt gets a fresh server challenge and so a fresh session key, and machine accounts do not lock out, so about 256 tries, roughly three seconds, get one accepted. The attacker is now authenticated as any computer they named, including a DC. Signing and sealing of later messages was optional and the server did not insist on it, and the same zero-IV construction protected the call that sets a computer's password. Secura showed that this lets an attacker set an empty password for the DC's own account in Active Directory and from there obtain domain admin. The DC is left out of sync with its own account, which also breaks it. NVD records no CWE; the bug class is misuse of a cipher mode with a constant IV.

## Timeline

- 2020-08-11: Microsoft releases the first-phase fix for CVE-2020-1472 and publishes its guide to the Netlogon changes.
- 2020-09-11: Secura publishes Tom Tervoort's whitepaper naming the flaw Zerologon, with a patch test tool but no exploit.
- 2020-09-18: CISA issues Emergency Directive 20-04, requiring federal agencies to patch all domain controllers by 21 September.
- 2020-10: CISA advisory AA20-283A reports APT actors chaining VPN vulnerabilities with Zerologon against government and election-support networks.
- 2021-02-09: Microsoft's enforcement phase: DCs deny vulnerable Netlogon connections regardless of the registry setting.
- 2021-11-03: CVE-2020-1472 is added to CISA's Known Exploited Vulnerabilities catalog (NVD).

## Impact

Secura summed it up: any attacker on the local network, "such as a malicious insider or someone who simply plugged in a device to an on-premise network port", could completely compromise the Windows domain without credentials. Domain admin means control over every account and machine that trusts the domain.

It was used. CISA's emergency directive cited public exploit code, and its AA20-283A advisory described APT actors gaining entry through flaws such as the Fortinet FortiOS VPN bug CVE-2018-13379, then using Zerologon to "compromise all Active Directory (AD) identity services". CISA said this sometimes reached elections support systems, with no evidence that the integrity of election data was compromised. The attack also had a side effect on its own: changing the DC's account password in AD without updating the DC broke the DC, a denial of service.

## Fix

Install the August 11, 2020 or later updates on **every** domain controller, including read-only and backup DCs. Secura noted that this alone blocks the attack described here; the patch enforces secure RPC for Windows devices, and Secura observed that it also blocks the zero-credential authentication step.

Then follow Microsoft's two-phase plan for everything else. Watch the DC event logs for vulnerable connections, update or replace third-party devices that cannot use secure RPC, and turn on enforcement mode (`FullSecureChannelProtection` set to 1) early; the February 9, 2021 update made it mandatory. Use the "Allow vulnerable Netlogon secure channel connections" group policy only as a temporary exception, because Microsoft warns that any account on it can still be taken over.

## Detection

For exposure, check that every DC has the August 2020 update; Secura's published tool tests a DC for the bypass. Microsoft's patched DCs log Netlogon events that both find stragglers and record denials: event 5829 when a vulnerable connection is allowed during the initial phase, 5827 and 5828 when vulnerable connections from machine or trust accounts are denied, and 5830 and 5831 when they are allowed by the group policy.

For attacks, the signals follow from the mechanism Secura describes: bursts of Netlogon authentication attempts from one host, an unexpected password change on a domain controller's own machine account, and DC replication requests from a host that is not a DC. CISA's advisory also lists the follow-on tools seen, such as Mimikatz and CrackMapExec for harvesting credentials.

## Lessons

- Never use a constant IV. Modes such as CFB and CBC are only secure with a random, unique IV for each message under the same key.
- Do not let a client choose values that feed its own authentication proof without the server adding unpredictability it checks.
- Make transport protection mandatory. Optional signing and sealing gave the attacker a way to skip what remained.
- Rate-limit or lock out authentication for every principal, machine accounts included; a 1 in 256 chance is nothing without limits.
- Plan breaking security changes in phases with logging, as Microsoft did, so stragglers are found before enforcement.

## Sources

- [Tom Tervoort (Secura): Zerologon whitepaper](https://www.secura.com/uploads/whitepapers/Zerologon.pdf)
- [Secura blog: Zerologon](https://www.secura.com/blog/zero-logon)
- [Microsoft: CVE-2020-1472 Netlogon Elevation of Privilege Vulnerability](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2020-1472)
- [Microsoft: How to manage the changes in Netlogon secure channel connections associated with CVE-2020-1472](https://support.microsoft.com/en-us/topic/how-to-manage-the-changes-in-netlogon-secure-channel-connections-associated-with-cve-2020-1472-f7e8cc17-0309-1d6a-304e-5ba73cd1a11e)
- [CISA Emergency Directive 20-04: Mitigate Netlogon Elevation of Privilege Vulnerability](https://www.cisa.gov/news-events/directives/ed-20-04-mitigate-netlogon-elevation-privilege-vulnerability-august-2020-patch-tuesday)
- [CISA AA20-283A: APT Actors Chaining Vulnerabilities Against SLTT, Critical Infrastructure, and Elections Organizations](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-283a)
- [NVD: CVE-2020-1472](https://nvd.nist.gov/vuln/detail/CVE-2020-1472)
