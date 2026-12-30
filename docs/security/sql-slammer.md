# SQL Slammer: the ten-minute worm (2003)

On 25 January 2003 a 376-byte worm in a single UDP packet exploited a six-month-old SQL Server bug and infected more than 90 percent of vulnerable hosts within ten minutes, faster than any human response.

## Affected

Microsoft SQL Server 2000 and Microsoft Desktop Engine (MSDE) 2000, through the SQL Server Resolution Service on UDP port 1434, where the July 2002 patch (MS02-039, later MS02-061) was not installed.

## Story

SQL Server 2000 can run several database instances on one machine. Only one of them can use the standard port, so a small helper, the **SQL Server Resolution Service**, listens on UDP port 1434 and tells clients where each instance is. David Litchfield of Next Generation Security Software reported buffer overruns in that service, and on 24 July 2002 Microsoft published bulletin MS02-039, rated Critical, with a patch.

Six months later, slightly before 05:30 UTC on Saturday 25 January 2003, a worm began exploiting it. Researchers from CAIDA, UCSD, Silicon Defense and UC Berkeley called it Sapphire; most people came to call it Slammer. In the first minute the infected population doubled about every 8.5 seconds, the worm reached its full scanning rate of more than 55 million scans per second after about three minutes, and it infected more than 90 percent of vulnerable hosts within ten minutes.

It carried no destructive payload. It did not need one: copies of the worm sending packets as fast as they could saturated networks, took database servers out of service and, according to the researchers, caused cancelled airline flights, interference with elections and ATM failures. Widely reported failures included Bellevue, Washington's 911 data-entry terminals and parts of Bank of America's ATM network.

Staniford, Paxson and Weaver had predicted worms this fast on theoretical grounds. The Slammer paper calls it the first real-world demonstration of a high-speed worm.

## How it worked

Microsoft's bulletin describes two **buffer overruns** in the Resolution Service: a carefully crafted packet to UDP 1434 could overwrite part of the stack in one case and part of the heap in the other. Random data crashes the SQL Server service; chosen data runs code in the security context of that service. NVD classifies it as CWE-119, improper restriction of operations within the bounds of a memory buffer. A third bug was a denial of service through the keep-alive mechanism.

The interesting part is the delivery. UDP is **connectionless**: a sender does not set up a session first, it just sends a datagram. Because a single datagram to port 1434 could trigger the overflow, the whole worm fit in one packet: 376 bytes of code, a 404-byte UDP packet with headers, against about 4 KB for Code Red and 60 KB for Nimda.

Code Red had spread over TCP. Each of its threads called `connect()`, sent the SYN that opens a TCP session and then waited for the target's answer or a timeout, so its scanning was **latency-limited**. Slammer sent its packet and immediately moved on to the next random address, so it was **bandwidth-limited**: each copy scanned as fast as its network connection could carry packets.

The speed then defeated itself. Within minutes, networks were so full of scans that the worm's growth slowed, because the bandwidth was gone. The researchers also found flaws in its random number generator that left many copies cycling through only part of the address space.

## Timeline

- 2002-07: David Litchfield of Next Generation Security Software finds the Resolution Service buffer overruns.
- 2002-07-24: Microsoft publishes MS02-039 (Critical) with a patch for SQL Server 2000 and MSDE 2000.
- 2002: Staniford, Paxson and Weaver's USENIX Security paper predicts worms that infect most vulnerable hosts in minutes.
- 2003-01-25: Slightly before 05:30 UTC, Slammer begins spreading; more than 90 percent of vulnerable hosts are infected within 10 minutes.
- 2003-01-25: Within an hour, many sites filter UDP port 1434 at routers and firewalls.
- 2003-01-31: Last update of MS02-039, whose note says the patch protects against Slammer and recommends the superseding MS02-061.
- 2003-07: Moore, Paxson, Savage, Shannon, Staniford and Weaver publish "Inside the Slammer Worm" in IEEE Security and Privacy.

## Impact

The researchers counted at least 75,000 infected hosts, perhaps considerably more: 74,856 distinct infected addresses in their monitors in the first 30 minutes. That is fewer than Code Red's 359,000, but Slammer spread about two orders of magnitude faster.

The damage came from load, not from a payload. Many sites lost connectivity as local copies saturated their access links, and there were several reports of Internet backbone disruption. The paper lists cancelled airline flights, interference with elections and ATM failures, cites widely reported failures of Bellevue, Washington's 911 data-entry terminals and parts of Bank of America's ATM network, and notes that many routers and switches crashed under the load.

The CAIDA authors' warning is the lasting impact: had the worm carried a malicious payload, attacked a more widespread vulnerability or targeted a more popular service, the effects would likely have been far more severe.

## Fix

Install the patch: MS02-039 fixes the overruns, and Microsoft later recommended MS02-061, which supersedes it and fixes further issues. The bulletin also warns that the security patch does not include a separate hotfix (Knowledge Base article 317748) that SQL Server needs for normal operation, a reminder that patch logistics are part of why systems stay unpatched.

Microsoft's mitigation was to block UDP 1434 at the firewall where feasible, and to run SQL Server with limited privileges: by default it runs as a domain user, so code running in the service does not automatically get control of the operating system.

The structural fix is exposure. A database helper service had no reason to accept packets from the whole Internet. Filtering at the edge and keeping an inventory of every database engine you run, including the desktop engine MSDE, are what stop the next one.

## Detection

Slammer was the easy case for network detection. The paper calls it the idealised situation for filtering: its signature was easy to distinguish, it used a port not generally needed for critical Internet communication, and almost all traffic to UDP 1434 was worm traffic.

Researchers measured it with **network telescopes**: large address ranges with no normal activity, where any traffic stands out. Because Slammer's behaviour was so anomalous, even intrusion detection logs from active networks served as telescopes.

The sobering part is timing. Filtering controlled the bandwidth but did nothing to limit the spread: the earliest filters went in long after Slammer had infected almost all susceptible hosts. Detection that waits for a human is too slow for a worm like this. Only prior patching or default-deny filtering would have helped.

## Lessons

- A worm that infects most targets in ten minutes leaves no time for a human response. Patch and filter before, not during.
- Connectionless, pre-authentication parsers are prime attack surface: one datagram was enough here.
- Do not expose internal helper services to the Internet. UDP 1434 had no reason to be reachable from everywhere.
- Embedded and bundled components need the same patching as the main product, or they become the forgotten hosts.
- A worm without a payload still causes outages: load alone took down ATMs, 911 terminals and flights.
- Make patches easy to apply. Confusing prerequisites and superseded bulletins slow adoption.

## Sources

- [Microsoft Security Bulletin MS02-039 (Critical)](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2002/ms02-039)
- [NVD: CVE-2002-0649](https://nvd.nist.gov/vuln/detail/CVE-2002-0649)
- [Moore et al.: Inside the Slammer Worm (IEEE Security and Privacy, 2003)](https://cseweb.ucsd.edu/~savage/papers/IEEESP03.pdf)
- [CAIDA: The Spread of the Sapphire/Slammer Worm](https://www.caida.org/catalog/papers/2003_sapphire/)
- [Staniford, Paxson, Weaver: How to 0wn the Internet in Your Spare Time (USENIX Security 2002)](https://www.icir.org/vern/papers/cdc-usenix-sec02/)
