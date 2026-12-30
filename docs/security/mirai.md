# Mirai IoT botnet

Mirai logged into cameras, video recorders and routers over Telnet with a short list of factory passwords, peaked at about 600,000 infections, and used them for record DDoS attacks on Krebs on Security, OVH and the DNS provider Dyn in 2016.

## Affected

Internet-connected embedded devices (IP cameras, DVRs, home routers, printers) that exposed Telnet with default or hard-coded credentials; infections clustered in a few countries and device makers (USENIX 2017).

## Story

In September 2016 a run of distributed denial-of-service (DDoS) attacks, floods of traffic from many machines at once, knocked large targets offline. The first to make headlines hit Brian Krebs's site KrebsOnSecurity on 20 September; Akamai, which protected the site, measured it at about 620 Gbps, nearly double the largest attack it had seen. What was new was where the traffic came from: not amplified reflections but hundreds of thousands of hacked Internet of Things (IoT) devices.

The malware was called Mirai. At the end of September its source code was posted on a hacking forum, and copies multiplied. On 21 October attacks on Dyn, a DNS provider, disrupted name resolution for sites such as Amazon, GitHub, Netflix, PayPal, Reddit and Twitter. A later variant added a router exploit and caused an outage at Deutsche Telekom in late November.

A team from Akamai, Cloudflare, Google, Georgia Tech, Merit Network and the Universities of Illinois and Michigan pooled their data for the definitive study, presented at USENIX Security 2017. They found that Mirai was simple: no exploit at all in the original, just default passwords, fast scanning and enough devices. The three young people who built it were prosecuted in the US and, as Wired reported, were sentenced in 2018 to community service rather than prison after extensive cooperation with the FBI.

## How it worked

The USENIX paper describes the released code in four parts: bots, a report server, a loader and a command-and-control (C2) server.

1. **Scan.** Each bot sends TCP SYN probes to pseudorandom IPv4 addresses on the Telnet ports 23 and 2323, skipping a hard-coded list of excluded ranges. It does this "statelessly", without waiting for each connection, which makes it fast.
2. **Guess.** When a device answers, the bot tries to log in with 10 username and password pairs picked at random from a built-in list of 62 default credentials, the kind printed in manuals and never changed.
3. **Report and load.** A successful login is sent to a report server, and a separate loader logs in, works out the device's CPU architecture, and installs the matching Mirai binary.
4. **Hold and attack.** The bot deletes its file, disguises its process name, kills other programs on the Telnet and SSH ports (including rival botnets), then waits for attack commands from the C2 server while scanning for more victims.

There was no software vulnerability: the weakness was weak authentication on a service that should never have been reachable from the Internet. Mirai also lived only in memory, so a reboot removed it, but an unchanged password meant the device was quickly reinfected after reconnecting.

## Timeline

- 2016-08-01: Mirai surfaces; the USENIX study's measurements start on this date and count nearly 65,000 infections in its first 20 hours.
- 2016-09-18: Attacks on the French hosting company OVH begin (USENIX timeline); CISA, which dates them to late September, cites at least 1.1 Tbps.
- 2016-09-20: KrebsOnSecurity is hit with an attack Akamai puts at about 620 Gbps (the USENIX paper measures 623 Gbps on 21 September UTC).
- 2016-09-30: Mirai's source code is released on a hacking forum, and competing variants follow.
- 2016-10-14: US-CERT (now CISA) issues an alert on the heightened DDoS threat from Mirai and other IoT botnets.
- 2016-10-21: Attacks on Dyn disrupt DNS for sites including Amazon, GitHub, Netflix, PayPal, Reddit and Twitter.
- 2016-11-26: A Mirai variant with a router exploit causes an outage at Deutsche Telekom.
- 2017-08: Understanding the Mirai Botnet is presented at USENIX Security 2017.
- 2018: The three creators are sentenced in Anchorage to community service and restitution, with no prison time (Wired).

## Impact

The USENIX study tracked Mirai from August 2016 to February 2017: a peak of about 600,000 infections, a steady state of 200,000 to 300,000, and over 15,000 attacks. Brazil, Colombia and Vietnam together accounted for 41.5% of infections. Targets included Krebs on Security, OVH, Dyn, game servers, telecoms and anti-DDoS providers, and the Liberian operator Lonestar Cell, which took 341 attacks from one C2 cluster.

The Dyn attack showed how concentrated dependencies amplify DDoS: knocking over one DNS provider made many unrelated websites unreachable. The researchers concluded that the attacker was probably aiming at gaming infrastructure, and that Dyn's broader customers were collateral damage. The release of the source code turned one botnet into a family; the study analysed over 1,000 samples and dozens of variants.

## Fix

There was nothing to patch in the original attack, so the fixes were about defaults and deployment. CISA's alert told owners to reboot an infected device while disconnected (Mirai lives in memory), change the default password before reconnecting, disable UPnP on routers unless needed, and buy from vendors with a record of secure devices.

The USENIX authors argued for structural changes: randomised per-device default passwords as a first step; default-closed rather than default-open network services, ideally limited to the local network; standard hardening such as ASLR and least privilege; and signed automatic updates, citing Deutsche Telekom's ability to patch its routers quickly. They also noted that IoT devices have no reliable way to notify an owner, which makes cleanup slow.

## Detection

Mirai scanned indiscriminately, so it was easy to see. The researchers tracked it with a network telescope of 4.7 million unused addresses at Merit Network, Internet-wide banner scans, Telnet honeypots and logs from attack victims. To confirm the Krebs attack came from Mirai, they compared Akamai's attack sources with Mirai scanners and found a 96.4% overlap.

For network owners, CISA advised monitoring TCP ports 23 and 2323 for login attempts and looking for traffic on TCP 48101, which infected devices used to report results. Inside a network, outbound Telnet scanning from a camera or DVR is a strong sign of infection.

## Lessons

- A default password shipped on every unit is a shared secret with the whole Internet. Ship unique credentials or force a change on first use.
- Close what you do not need: a management service like Telnet should never face the Internet by default.
- Devices that cannot be updated stay vulnerable for their whole life; build in signed automatic updates from the start.
- Concentrated dependencies amplify outages: when one DNS provider fell over, many unrelated sites went with it.
- Releasing attack code multiplies attackers. Plan defences for the copycats, not just the original.

## Sources

- [Antonakakis et al., Understanding the Mirai Botnet (USENIX Security 2017)](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-antonakakis.pdf)
- [CISA (US-CERT): Heightened DDoS Threat Posed by Mirai and Other Botnets](https://www.cisa.gov/news-events/alerts/2016/10/14/heightened-ddos-threat-posed-mirai-and-other-botnets)
- [Krebs on Security: KrebsOnSecurity Hit With Record DDoS](https://krebsonsecurity.com/2016/09/krebsonsecurity-hit-with-record-ddos/)
- [Cloudflare: Inside the infamous Mirai IoT Botnet, a retrospective analysis](https://blog.cloudflare.com/inside-mirai-the-infamous-iot-botnet-a-retrospective-analysis/)
- [Wired: The Mirai Confessions, Three Young Hackers Who Built a Web-Killing Monster](https://www.wired.com/story/mirai-untold-story-three-young-hackers-web-killing-monster/)
