# Conficker and MS08-067 (2008 to 2009)

A worm built on a Windows Server service bug, patched out of band a month earlier, infected millions of PCs from November 2008. Fighting it needed an industry working group to block tens of thousands of generated domain names a day.

## Affected

The Windows Server service. Critical, with no login needed, on Windows 2000 SP4, XP SP2 and SP3, and Server 2003 SP1 and SP2; Important on Vista and Server 2008, where only authenticated users reach the bug.

## Story

On 23 October 2008 Microsoft released security bulletin MS08-067 for a flaw in the Windows **Server service**, the component that shares files and printers. Because attack code was already in the wild, the Conficker Working Group's later report notes, Microsoft took the unusual step of releasing it out of band rather than waiting for the monthly update. Microsoft said it was aware of limited, targeted attacks, and warned that the bug could be used to craft a wormable exploit.

That worm arrived on 21 November 2008 as Conficker A, also called Downadup and Kido. SRI International's analysts wrote that it relentlessly pushed other malware off their honeypots and recorded more than 13,000 infections there from late November through December 2008. Conficker B followed on 29 December and added spreading over USB drives and through network shares with weak passwords. Later variants added a peer-to-peer channel.

Each infected PC also computed a fresh list of domain names every day and tried to contact them for updates. Defenders who reverse-engineered the algorithm could register or block those domains first, and an informal coalition of Microsoft, ICANN, domain registries, antivirus vendors and academic researchers did exactly that. It became known as the Conficker Working Group. When a later variant raised the count to 50,000 domains a day across more than 100 top-level domains, the group organised blocking across over 100 countries in under three weeks.

The group counted that as its biggest success: the author never got to use the botnet at scale. Its biggest failure, by its own account, was cleanup. A year after release, millions of computers were still infected.

## How it worked

**The bug.** Microsoft describes a remote code execution flaw in the Server service, which does not properly handle specially crafted **RPC** (remote procedure call) requests; NVD adds that the overflow happens during **path canonicalisation**, the step that turns a path name into a standard form. NVD lists CWE-94 and CWE-119. On Windows 2000, XP and Server 2003 an attacker needs no credentials. On Vista and Server 2008 the vulnerable path is only reachable by authenticated users, so Microsoft rated it Important there. The request travels over SMB on TCP 139 or 445, and SRI notes that a host firewall did not help if file and printer sharing was enabled.

**The spread.** Conficker combined several routes, as US-CERT and the Working Group describe: the MS08-067 exploit against unpatched machines (the A variant focused on machines on the same intranet), copies on network shares with weak passwords, and from B onwards an AutoRun file on attached removable drives. The share and USB routes did not depend on the bug at all, so they could reach machines that were already patched.

**The update channel.** Instead of a fixed command server, each copy generated a daily list of pseudo-random domain names seeded by the date (250 a day for A and B) and asked them for new code. Anyone who knew the algorithm could predict the list. That cut both ways: the author could register one domain to reach the whole botnet, and defenders could register or block all of them first. SRI found the author had protected the channel by accepting only updates signed with the author's private key, so defenders could block the domains but not take the botnet over.

The C variant raised the stakes to 50,000 candidate domains a day, of which each copy tried 500, across about 110 top-level domains, and added peer-to-peer updates that needed no domain at all.

## Timeline

- 2008-10-23: Microsoft releases MS08-067 out of band, rated Critical for Windows 2000, XP and Server 2003; limited targeted attacks are already known.
- 2008-11-21: Conficker A is released and starts infecting unpatched machines, especially inside intranets.
- 2008-11-26: Conficker A starts querying its daily list of 250 generated domains (SRI).
- 2008-12-29: Conficker B is released, adding weak-password network shares and AutoRun on removable drives.
- 2009-02-04: SRI International publishes its analysis of Conficker's logic and rendezvous points.
- 2009-02-12: Microsoft offers a USD 250,000 reward for information identifying Conficker's authors.
- 2009-03-05: Infected machines begin upgrading to the variant the Working Group calls C (Microsoft's D), first identified in late February, with 50,000 daily domains and peer-to-peer updates.
- 2009-03-30: Nmap 4.85BETA5 adds remote detection of Conficker infections, based on research by Tillmann Werner and Felix Leder.
- 2009-04-01: The new variant's 50,000-domain schedule activates; the Working Group has organised blocking with over 100 countries.
- 2009-04-09: US-CERT reports a new variant that updates earlier infections over peer to peer and resumes scanning.
- 2010-06: The Conficker Working Group publishes its Lessons Learned report.

## Impact

Counts vary by method, and the sources say so. SRI's cumulative census found more than 4.7 million IP addresses affected by Conficker A and 6.7 million by B, while estimating active infections at under 1 million and 3 million hosts, and called press figures most likely overestimates. The Working Group's report puts infections one year after release at between five and thirteen million computers from about 6 million unique IP addresses.

The worm itself did little visible harm; it hid well and used few resources. The risk was what millions of remotely updatable machines could be told to do. The Working Group described the worst-case scenarios as bleak, including threats to critical Internet infrastructure.

It also forced new machinery. ICANN waived registration fees for blocked domains, which it said was the first such request it had received, and then created a formal process for future cases.

## Fix

**Patch**: install MS08-067. Microsoft released it out of band, and PCs with automatic updates were protected from the exploit, as SRI notes.

**Close the other routes**: US-CERT advised making sure every system has MS08-067 and disabling AutoRun. Strong passwords on network shares remove the share route.

**Workarounds** from the bulletin, for systems that could not be patched yet: disable the Server and Computer Browser services, or block TCP 139 and 445 at the firewall. Both break file and printer sharing, so they are stopgaps.

**Remove the infection** with vendor removal tools. US-CERT pointed users to free tools from Microsoft and antivirus vendors, and to take a suspected machine off the network.

**Contain the botnet**: domain blocking by the Working Group and registries kept the author from updating it, but did not clean a single PC.

## Detection

Several signals worked:

- **Blocked security sites**: US-CERT's home-user test was whether a PC could reach antivirus vendor websites. Later variants interfered with lookups for those names.
- **Network scanning**: from 30 March 2009 Nmap could detect Conficker-infected hosts remotely, based on research by Tillmann Werner and Felix Leder, letting administrators sweep a whole estate.
- **DNS**: infected machines asked for long lists of meaningless domain names every day. Because the lists could be computed in advance, lookups of those names marked a client as infected, and SRI used the rendezvous domains to measure how many hosts were infected.
- **Exposure**: which machines lack MS08-067, accept SMB from places they should not, or still run AutoRun.

SRI noted that a broad range of antivirus tools did a poor job of detecting new binary variants at first, so behaviour and network signals mattered more than signatures.

## Lessons

- A patch released out of band is a warning. When a vendor says a bug is wormable, assume the worm is weeks away.
- Malware with several spreading routes needs several fixes: patching alone did not stop USB and weak-password infections.
- Predictable rendezvous points are a weakness defenders can use, but only with fast, global coordination.
- Containing a botnet is not the same as cleaning it. Plan remediation from the start, as the Working Group recommended.
- Some environments skip patching for stability. That trade-off needs a compensating control, not silence.

## Sources

- [Microsoft Security Bulletin MS08-067 (Critical)](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2008/ms08-067)
- [NVD: CVE-2008-4250](https://nvd.nist.gov/vuln/detail/CVE-2008-4250)
- [US-CERT (CISA): Conficker Worm Targets Microsoft Windows Systems](https://www.cisa.gov/news-events/alerts/2009/03/29/conficker-worm-targets-microsoft-windows-systems)
- [Porras, Saidi, Yegneswaran (SRI): An Analysis of Conficker's Logic and Rendezvous Points](https://www.csl.sri.com/users/vinod/papers/Conficker/)
- [Conficker Working Group: Lessons Learned (2010)](https://cyberwar.nl/d/Conficker_Working_Group_Lessons_Learned_17_June_2010_final.pdf)
- [Nmap changelog: 4.85BETA5 adds remote Conficker detection (30 March 2009)](https://nmap.org/changelog.html)
