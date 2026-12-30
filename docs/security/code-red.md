# Code Red: the IIS .ida worm (2001)

In July 2001 a worm exploited a buffer overrun in Microsoft IIS's idq.dll, patched a month earlier, and infected more than 359,000 web servers in about fourteen hours. One changed random seed made the difference.

## Affected

Microsoft IIS web servers with the Index Server ISAPI extension idq.dll mapped: IIS 4.0 on Windows NT 4.0 (Option Pack) and IIS 5.0, installed by default on Windows 2000 Server. Pre-RC1 Windows XP betas too.

## Story

On 18 June 2001 eEye Digital Security disclosed a buffer overflow in Microsoft's IIS web server, found by Riley Hassell, and Microsoft published bulletin MS01-033, rated Critical, with a patch the same day. The bug was in `idq.dll`, an ISAPI extension that IIS installs to support Index Server, and it could be reached by anyone who could make an HTTP request.

On 12 July a worm began exploiting it. On Friday 13 July eEye received packet logs from two network administrators whose servers were under heavy attack, and Ryan Permeh and Marc Maiffret worked through the night to take the worm apart. They named it Code Red, partly after the caffeinated drink that kept them awake and partly because it defaced pages with "Hacked By Chinese!". CAIDA notes that there is no evidence either supporting or refuting any involvement of Chinese hackers.

The first version spread slowly. At about 10:00 UTC on 19 July a second version appeared that differed in one detail, the seed of its random number generator, and CAIDA measured more than 359,000 infected machines in about fourteen hours. On 4 August an unrelated worm, CodeRedII, began exploiting the same hole and left a backdoor behind.

Code Red became the reference case for Internet worm research. Staniford, Paxson and Weaver built their spreading model from its data, then showed how much faster a better-designed worm could be. Eighteen months later SQL Slammer proved them right.

## How it worked

IIS uses **ISAPI extensions**, DLLs mapped to file extensions, to handle some requests. Requests for `.ida` and `.idq` files go to `idq.dll`. Microsoft's bulletin says the DLL "contains an unchecked buffer in a section of code that handles input URLs", and NVD describes the trigger as a long argument to an `.ida` or `.idq` request. A **buffer overrun** writes past the end of a fixed-size buffer; with random data the web service crashes, with chosen data it runs the attacker's code.

Three details made it severe:

- `idq.dll` runs in the **Local System** context, so code running there controls the whole server.
- The overrun happens **before** any indexing work and before the credential check for `.ida` files, so Index Server did not even need to be running. Only the script mapping had to exist.
- IIS 5.0 installs by default on **Windows 2000 Server**, with the mapping in place.

eEye's analysis shows what the worm did once inside: it set up 100 threads, 99 of which sent copies of itself to pseudo-random IP addresses on port 80. On US English systems the last thread defaced the site in memory for ten hours. From the 20th of each month the threads switched to flooding the White House web site instead of spreading.

The first version seeded its random generator with a fixed value, so every infected server probed the **same list** of addresses and kept hitting machines that were already infected or not vulnerable. The 19 July version used a random seed, so each server probed a different list, and growth became exponential.

## Timeline

- 2001-06-18: eEye discloses the .ida buffer overflow, found by Riley Hassell; Microsoft publishes MS01-033 (Critical) with a patch.
- 2001-07-12: Code Red version 1 begins infecting unpatched IIS servers, using a fixed random seed.
- 2001-07-13: eEye receives attack logs from two administrators; Ryan Permeh and Marc Maiffret analyse the worm overnight.
- 2001-07-17: eEye publishes its alert and analysis, naming the worm Code Red.
- 2001-07-19: At about 10:00 UTC a random-seed version appears; CAIDA counts more than 359,000 infected hosts in about 14 hours.
- 2001-07-21: The CVE-2001-0500 record (CAN-2001-0500 in Microsoft's bulletin) is published for the idq.dll overflow, "as commonly exploited by Code Red".
- 2001-08-04: CodeRedII, a new worm with a backdoor, starts exploiting the same vulnerability.
- 2002: Staniford, Paxson and Weaver's USENIX Security paper models Code Red's spread and describes far faster worm designs.

## Impact

CAIDA counted more than 359,000 machines infected by the second version in about fourteen hours. eEye, writing on 19 July, already had reports of probes from over 196,000 unique hosts. The Slammer authors later put Code Red's population doubling time at 37 minutes.

The direct payload was mild: CAIDA says the first version caused very little damage beyond defacing pages on some machines, and both versions carried a planned flood of a White House web server from the 20th of the month. The larger cost was the traffic. Probes from hundreds of thousands of servers loaded networks worldwide, and devices with web interfaces, including routers, switches, DSL modems and printers, crashed or rebooted when probed.

CodeRedII was more dangerous. It survived reboots and installed a mechanism for remote, root-level access, so infected servers could be reused for later attacks.

## Fix

The patch in MS01-033 fixed the bug "by instituting proper input checking in the ISAPI extension". It had been available since 18 June, more than three weeks before the first infection.

Microsoft also gave a workaround: remove the script mappings for `.ida` and `.idq` files in Internet Services Manager, as the IIS security checklists already recommended. The bulletin warned that adding or removing Windows components could silently reinstate the mappings, so it told administrators to install the patch even after removing them.

Removing versions 1 and 2 was easy, because they lived only in memory: a reboot cleared them. CAIDA stresses that a rebooted, unpatched server was simply reinfected, and that on 19 July many machines were infected while the patch was being applied. CodeRedII needed patching and then removal of the worm and its backdoor.

## Detection

The worm's own traffic was its signature. eEye describes the infection as an HTTP GET request carrying the exploit, and NVD's record names `default.ida` with a long argument. Every server, patched or not, saw those requests arrive, and eEye's first analysis came from two administrators' packet logs showing more than five thousand IIS servers attacking others.

At Internet scale, researchers used a **network telescope**: a large, routed address range with no normal activity, as the CAIDA and UCSD authors describe in their Slammer paper. A random-scanning worm probes it like any other range, so worm traffic stands out and its sources can be counted.

For your own estate, the questions were exposure ones: which machines run IIS at all (Windows 2000 Server installed it by default), which have the `.ida` mapping, and which lack MS01-033.

## Lessons

- Default installs are attack surface: IIS 5.0 and the idq.dll mapping came with Windows 2000 Server whether or not anyone used them.
- Code that parses requests before authentication must be the most carefully bounded code you own.
- A patch nobody installs does not help. Code Red hit a hole patched more than three weeks earlier.
- Rebooting is not remediation. An unpatched machine that is cleaned and reconnected is reinfected.
- Small design details decide worm speed: one random seed turned a slow worm into an Internet-wide one.
- Workarounds that configuration changes can undo need monitoring, or a real patch behind them.

## Sources

- [Microsoft Security Bulletin MS01-033 (Critical)](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2001/ms01-033)
- [NVD: CVE-2001-0500](https://nvd.nist.gov/vuln/detail/CVE-2001-0500)
- [eEye Digital Security: .ida "Code Red" Worm (AL20010717, archived)](https://web.archive.org/web/20010808011001/http://www.eeye.com/html/Research/Advisories/AL20010717.html)
- [CAIDA Analysis of Code-Red](https://www.caida.org/archive/code-red/)
- [Staniford, Paxson, Weaver: How to 0wn the Internet in Your Spare Time (USENIX Security 2002)](https://www.icir.org/vern/papers/cdc-usenix-sec02/)
- [Moore et al.: Inside the Slammer Worm (IEEE Security and Privacy, 2003)](https://cseweb.ucsd.edu/~savage/papers/IEEESP03.pdf)
