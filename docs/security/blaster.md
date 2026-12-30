# Blaster worm and MS03-026

A buffer overrun in the Windows DCOM RPC service let anyone who could reach port 135 run code as Local System. Patched on 16 July 2003, it became the Blaster worm on 11 August, the first big worm to hit ordinary Windows desktops in their default setup.

## Affected

Windows NT 4.0, NT 4.0 Terminal Server Edition, 2000, XP and Server 2003 with the DCOM RPC interface reachable (TCP 135, and per Microsoft also 139, 445, 593). Blaster itself targeted Windows 2000 and XP.

## Story

On 16 July 2003 Microsoft released security bulletin MS03-026, rated Critical for every supported Windows version, for a buffer overrun in the Remote Procedure Call (RPC) interface used by DCOM. Microsoft credited the Last Stage of Delirium research group with reporting it. CERT/CC's note VU#568148 followed the next day.

Details were not published, but the patch itself told the story. Robert Graham, then at ISS, recalls in a ten-year retrospective that colleagues diffed the patch and found a stack buffer for a machine name had been enlarged, and that this was the first "remote root in the default install" of Windows desktops: earlier worms such as Code Red and Slammer had hit server software. Public exploit code appeared in late July; the IEEE Security and Privacy study by Bailey and colleagues dates HD Moore's published exploit to 26 July.

On Monday 11 August 2003 the first Blaster variant struck. It copied code from that public exploit, scanned for more victims and carried a denial-of-service attack against windowsupdate.com, the site people needed to get the patch. The Register lists BMW and TeliaSonera among organisations that reported slowdowns. Within a week, the study says, it had infected more than 100,000 Windows systems; Graham argues the true figure was far higher.

## How it worked

**RPC and DCOM.** RPC lets a program on one computer call code on another. DCOM uses it to create and talk to objects on remote machines. On Windows the RPC service listened by default, and Microsoft's bulletin explains the bug at the level defenders need: there was a vulnerability "in the part of RPC that deals with message exchange over TCP/IP", the failure "results because of incorrect handling of malformed messages", and it affected a DCOM interface that "handles DCOM object activation requests". The bulletin, quoted by CERT/CC, adds that those requests can carry paths such as UNC names.

**The bug class.** It was a **stack buffer overflow**: a field copied into a fixed-size buffer on the stack without a proper length check, so a longer value overwrote what sat after it, including data that controls where the program goes next. Graham's write-up says the field was a machine name and the patch enlarged the buffer. Public exploits turned this into code execution; this library stops at that sentence.

**Why it was so bad.** The service ran with **Local System** privileges, the request needed no login, and the port was open by default on desktops as well as servers. Microsoft's mitigating factors note that Internet-facing machines would "normally" have the ports blocked by a firewall, but many home PCs were connected directly. That combination, pre-authentication memory corruption in a default-on network service, is what makes a bug **wormable**.

**The worm.** Per the IEEE study, each copy picked target addresses, with a 60 percent bias toward fully random ones and the rest in its own /16 network, connected to TCP 135, and on success fetched the worm file from the infecting host. On certain dates it also flooded windowsupdate.com.

## Timeline

- 2003-07-16: Microsoft publishes MS03-026, crediting the Last Stage of Delirium research group.
- 2003-07-17: CERT/CC publishes VU#568148 on the Windows RPC buffer overflow.
- 2003-07-18: Microsoft revises the bulletin: ports 139, 445 and 593 can also reach the bug, not just 135.
- 2003-07-26: Public exploit code is posted, per the IEEE study; Graham's retrospective dates a first public exploit to 25 July.
- 2003-08-11: The first Blaster variant appears and spreads worldwide.
- 2003-08-18: Welchia, a worm that tried to patch the bug, appears and causes significant damage of its own.
- 2004-01: Microsoft releases a Blaster removal tool; the IEEE study cites Microsoft saying it cleaned 8 million PCs in January 2004.
- 2004-08: Windows XP Service Pack 2 turns Windows Firewall on by default. Researchers still see Blaster scanning from over 200,000 addresses.

## Impact

Counts vary widely with the method. Bailey and colleagues measured more than 100,000 infections in the first week; Graham calls estimates that low "nonsense" and puts infections well over 10 million; and Microsoft said its removal tool cleaned 8 million PCs in January 2004. The disagreement is itself a lesson in how hard outbreak sizing is.

The costs were concrete. A survey of 19 research universities cited in the IEEE study found each spent on average about USD 300,000 over five weeks recovering from Blaster and its variants. Infected PCs crashed and rebooted, and networks slowed. A year later the worm was still scanning from more than 200,000 addresses in about 90,000 subnets, because many owners never noticed or cleaned their machines.

## Fix

Install MS03-026, later superseded by MS03-039, which Microsoft says came with an updated scanning tool to find unpatched machines. Microsoft's workarounds were explicitly temporary: block the RPC ports (135, 139, 445, 593 and any configured RPC port) at the firewall, or disable DCOM, at the cost of breaking remote COM and remote administration that depends on it.

The longer fix was a change of defaults. The Register notes that Windows Firewall was enabled by default only from Windows XP Service Pack 2 in August 2004, and calls that change, plus treating patching as seriously as antivirus, the worm's long-term legacy.

## Detection

Network-level signals did most of the work:

- Sudden bursts of outbound connections to TCP 135 from desktops, often across many addresses, which a worm-infected host produces.
- Darknet monitors, unused address space that should get no traffic, which is how the IEEE study measured Blaster in 2003 and again in 2004.
- Unexpected reboots and RPC service crashes on Windows hosts.
- Patch-level scanning with Microsoft's tool to list unpatched machines before the worm found them.

The IEEE study also shows the limits of cleanup: the removal tool had little visible effect on the infected population, because the remaining hosts belonged to people who did not know or care they were infected.

## Lessons

- A pre-authentication memory bug in a default-on network service running as SYSTEM is wormable. Treat that combination as an emergency.
- A patch is a map to the bug. Expect exploit code within days or weeks, as here, and budget patch time accordingly.
- Secure defaults matter more than advice: a host firewall on by default would have blocked this worm on most home PCs.
- Do not expose RPC and similar internal protocols to the Internet; Microsoft itself said RPC over TCP or UDP is not meant for hostile networks.
- Infected hosts persist for years. Plan for long-tail cleanup and network-level containment, not just patch availability.

## Sources

- [Microsoft Security Bulletin MS03-026: Buffer Overrun in RPC Interface Could Allow Code Execution](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2003/ms03-026)
- [CERT/CC VU#568148: Microsoft Windows RPC vulnerable to buffer overflow](https://www.kb.cert.org/vuls/id/568148)
- [Bailey, Cooke, Jahanian, Watson, Nazario: The Blaster Worm: Then and Now (IEEE Security and Privacy, 2005)](https://vhosts.eecs.umich.edu/fjgroup/pubs/blaster-ieeesp.pdf)
- [Robert Graham, Errata Security: 10 years of Blaster, a retrospective](https://blog.erratasec.com/2013/08/10-years-of-blaster-retrospective.html)
- [The Register: Blaster anniversary recalls network worm heyday (2009)](https://www.theregister.com/2009/08/13/blaster_bday_analysis/)
