# Intel AMT authentication bypass (CVE-2017-5689)

Intel's out-of-band management firmware compared the login hash only up to the length the client sent, so an empty response logged anyone in as admin, below the operating system, on provisioned business PCs.

## Affected

Intel AMT, ISM and SBT firmware 6.x through 11.6 (chipsets from 2010 on); remote takeover needed AMT or ISM to be provisioned, local escalation did not. Consumer PCs without vPro manageability were not affected.

## Story

Intel's Management Engine (ME) is a small, separate computer inside the chipset with its own firmware, its own access to memory and its own path to the network card; it keeps running whenever the machine has power. Active Management Technology (AMT), part of Intel's vPro business platform, runs on the ME so administrators can manage PCs remotely: power them on and off, use a serial console or remote keyboard, video and mouse, and boot from a remote image, whatever state the operating system is in.

In March 2017 Maksim Malyutin of Embedi reported to Intel that the AMT web interface could be logged into without the password. Intel published advisory INTEL-SA-00075 on 1 May 2017 without technical details, rating the network attack CVSS 9.8. Intel told The Register it was not aware of any exploitation.

The details did not stay secret long. Tenable's researchers, guessing from Embedi's hint that it was "a logical vulnerability", found the bypass themselves within days; Intel confirmed on 4 May that it was the same bug, and both firms published the mechanism that week. Embedi's white paper for Black Hat USA 2017 walks through the root cause. Because the fix was ME firmware, it had to be built into BIOS updates by each PC maker, and older or white-box machines might never get one.

## How it worked

The AMT web server, on TCP `16992` (HTTP) and `16993` (HTTPS), protects its pages with **HTTP Digest authentication** (RFC 2617). The server sends a random nonce; the client sends back a `response` field, a hash computed from the username, the password, the nonce and the request. The server computes the same hash from the stored password and compares the two. A built-in `admin` account always uses Digest.

Embedi found the bug in the final comparison inside the ME firmware's network stack. The code compared the computed hash with the one the client supplied, but took the number of bytes to compare from the **client's** string, not from the computed one. With an empty `response`, the comparison covered zero bytes, `strncmp` returned zero, and zero meant "match". Tenable describes the same pattern as `memcmp(attacker_value, correct_value, attacker_length)`, and found that one hex digit or an empty string was accepted.

The result is a complete login as `admin` with any password. Since AMT traffic is handled by the ME before the operating system sees it, these logins left no trace in the OS. Locally, the Local Manageability Service (LMS) gives the same access to a logged-in user, and Intel's advisory adds that a local attacker could provision AMT on a machine where it was not yet set up.

NVD classifies the result as CWE-269, improper privilege management.

## Timeline

- 2010: The vulnerable manageability firmware (version 6.x) ships in Intel chipsets starting with the Q57 family (The Register).
- 2017-03: Maksim Malyutin of Embedi reports the flaw to Intel.
- 2017-05-01: Intel publishes INTEL-SA-00075, rating the remote attack CVSS 9.8, without technical details.
- 2017-05-03: Tenable, having found the bypass independently, asks Intel whether it is the same bug; Intel confirms on 4 May.
- 2017-05: Embedi and Tenable publish the mechanism, an empty digest response that logs in as admin; Ars Technica reports it on 6 May.
- 2017: Embedi presents its Intel AMT research, with the white paper "Intel AMT vulnerability. Life after CVE-2017-5689", at Black Hat USA.

## Impact

Any machine with AMT or ISM provisioned could be taken over remotely by anyone who could reach its management ports, with no password, through a channel the operating system cannot see. Intel's advisory lists firmware 6.x through 11.6, which The Register notes covers chipsets from 2010's Q57 family to the Kaby Lake generation; Intel said consumer PCs were not affected.

Embedi counted 6,378 Internet-reachable AMT addresses in Shodan on 2 May 2017, and an Ars Technica update the same week reported over 8,500. Embedi stressed that most AMT sits inside corporate networks, where any compromised machine could reach it, and that Siemens industrial PCs built on Intel chipsets were affected too. Intel said it knew of no exploitation; within days public scanners and exploit tools appeared, according to Embedi.

## Fix

Intel produced fixed ME firmware for each affected line (for example 6.2.61.3535, 8.1.71.3608, 10.0.55.3000 and 11.6.27.3264; Intel notes fixed builds have a four-digit build number beginning with 3). These had to be signed and distributed by each PC maker as BIOS or firmware updates, so patch availability depended on the vendor and the model, and some older systems got none.

Until firmware arrived, Intel asked organisations to run its INTEL-SA-00075 discovery tool and follow its mitigation guide. LWN notes that fully mitigating the local path requires disabling the Local Manageability Service (LMS) if it is installed, and that a system with AMT present but not provisioned is not exposed to the remote attack. Network controls that keep management ports away from untrusted networks reduce the remote exposure.

## Detection

The first problem was knowing where AMT existed and whether it was provisioned. Intel shipped a discovery tool, and Tenable shipped a detection plugin minutes after Intel lifted its embargo; Tenable's note points out that the AMT ports are not visible to the OS, so local port listings miss them and a network scan of `16992`, `16993` and `623` is needed.

Logins that abuse the bug do not appear in OS logs. Defenders therefore look at the network: connections to AMT management ports from hosts that are not the management console, and an empty `response` field in Digest `Authorization` headers to those ports, which a legitimate client never sends.

## Lessons

- When comparing secrets, compare the full expected length, and check that lengths match first; never let the caller choose how many bytes are checked.
- Use a constant-time comparison of fixed-length digests for any credential or MAC check.
- Management planes below the OS (ME, BMC, iLO, iDRAC) are the most privileged network services you own; keep them on a separate management network.
- Firmware fixes depend on every device maker shipping them. Inventory such components and plan for models that will never be patched.
- A feature that is off or unprovisioned is attack surface you do not have; disable remote management where it is not used.

## Sources

- [Intel INTEL-SA-00075: Intel AMT, ISM and SBT escalation of privilege](https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00075.html)
- [NVD: CVE-2017-5689](https://nvd.nist.gov/vuln/detail/CVE-2017-5689)
- [Embedi (Black Hat USA 2017): Intel AMT vulnerability. Life after CVE-2017-5689](https://www.blackhat.com/docs/us-17/thursday/us-17-Evdokimov-Intel-AMT-Stealth-Breakthrough-wp.pdf)
- [Tenable: Rediscovering the Intel AMT vulnerability](https://www.tenable.com/blog/rediscovering-the-intel-amt-vulnerability)
- [Ars Technica: The hijacking flaw that lurked in Intel chips is worse than anyone thought](https://arstechnica.com/information-technology/2017/05/the-hijacking-flaw-that-lurked-in-intel-chips-is-worse-than-anyone-thought/)
- [The Register: Intel AMT and ME vulnerability](https://www.theregister.com/2017/05/01/intel_amt_me_vulnerability/)
- [LWN: The Intel AMT vulnerability](https://lwn.net/Articles/721586/)
