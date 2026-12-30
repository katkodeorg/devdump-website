# Memcached UDP amplification (Memcrashed)

Memcached servers left open to the Internet answered tiny spoofed UDP requests with responses up to tens of thousands of times larger, aimed at a victim. In days it produced the largest DDoS attacks then recorded: 1.35 Tbps at GitHub, then 1.7 Tbps.

## Affected

Memcached servers reachable from the Internet with UDP enabled, which was the default up to 1.5.5 (UDP off by default from 1.5.6); the victims were any network the spoofed traffic was aimed at.

## Story

Memcached is an in-memory key-value cache that web applications put in front of their databases. It is meant to live on a private network, but many installs listened on all interfaces with UDP enabled, which was the default, and thousands were reachable from the Internet.

On 27 February 2018 Cloudflare described a sudden rise in attacks coming from UDP port 11211, with a peak of 260 Gbps of reflected memcached traffic, and named the vector Memcrashed. The same day memcached's maintainer released 1.5.6, which disables UDP by default, noting that few people still used it.

The next day, 28 February, GitHub was hit by an attack that peaked at 1.35 Tbps and 126.9 million packets per second, the memcached method Cloudflare had described, from tens of thousands of endpoints across over a thousand networks. GitHub was fully unavailable from 17:21 to 17:26 UTC and intermittently until 17:30, when it moved its traffic to Akamai's DDoS mitigation service. Days later NETSCOUT Arbor confirmed a 1.7 Tbps attack using the same vector against a customer of a US service provider. Wired noted that the method needed no botnet: the exposed servers did the work.

## How it worked

A **reflection and amplification** attack has three ingredients, which Cloudflare lists for every protocol in this family (DNS, NTP, SSDP, chargen and now memcached):

1. **A UDP service.** UDP has no handshake, so a server replies to whatever source address a packet claims.
2. **IP spoofing.** The attacker sends requests that claim to come from the victim's address, so all replies go to the victim.
3. **A big response to a small request.** The ratio is the amplification factor.

Memcached was extreme on the third point. Cloudflare explained that an attacker can first store a large value on an exposed server, then send tiny `get` requests for it with the victim's address as the source. Cloudflare measured a 15-byte request producing a 134 KB response, about 10,000 times larger, and saw responses of 750 kB in practice, roughly 51,200 times. CISA's table of UDP amplification factors lists memcached at 10,000 to 51,000. NVD's record calls it insufficient control of network message volume and cites reported amplification of 1:50,000.

No memory corruption or code bug was involved. The protocol behaved as designed, the dangerous part was the default: UDP listening on every interface, with no authentication, on a service that was never meant to face the Internet.

## Timeline

- 2018-02-27: Cloudflare publishes Memcrashed: memcached UDP amplification attacks peaking at 260 Gbps against its network.
- 2018-02-27: Memcached 1.5.6 is released, disabling UDP by default.
- 2018-02-28: GitHub is hit by a 1.35 Tbps memcached amplification attack and is unavailable for about five minutes, then recovers after moving traffic to Akamai.
- 2018-03-05: NETSCOUT Arbor confirms a 1.7 Tbps memcached reflection attack against a customer of a US service provider; NVD publishes CVE-2018-1000115.

## Impact

For a few days memcached reflection made terabit-scale attacks cheap. GitHub's attack came from tens of thousands of endpoints across more than a thousand autonomous systems and peaked at 1.35 Tbps; GitHub's site was down for about five minutes and intermittent for four more. NETSCOUT's 1.7 Tbps attack days later caused no reported outage, which it credited to the service provider's defences.

The pool of reflectors was large and easy to find: Cloudflare saw 5,729 unique memcached source IPs in its attacks and cited Shodan reporting 88,000 open memcached servers, many at large hosting providers. A CenturyLink executive told Wired the company had seen about 300 individual scanners searching for exposed memcached servers. The damage fell on the targets, not the misconfigured servers' owners, which is typical of amplification attacks and why they persist.

## Fix

For memcached operators: upgrade to 1.5.6 or later, or start older versions with UDP disabled (`-U 0`), bind to a private interface (Cloudflare suggested `--listen 127.0.0.1` where only local clients need it), and firewall port 11211 from the Internet. Cloudflare reported that DigitalOcean, OVH, Linode and Amazon said they had dealt with the problem so their networks should no longer be a source.

For everyone: amplification needs spoofed source addresses, so networks should apply ingress filtering to drop packets with source addresses that cannot legitimately come from them, as in IETF BCP 38 and BCP 84, which CISA's amplification guidance recommends. Victims relied on DDoS mitigation providers with enough capacity, as GitHub did with Akamai, and mitigation providers such as Akamai added filters specifically for memcached traffic.

## Detection

GitHub's monitoring detected the attack from an anomaly in the ratio of inbound to outbound traffic on its transit links, and on-call engineers then rerouted traffic through BGP to Akamai. Flow data makes the signature clear: large volumes of big UDP packets from source port 11211, from many sources at once, to a network that never sent memcached queries. Cloudflare noted the reflected packets were mostly 1,400 bytes.

To find your own exposure, scan your address space for memcached answering on UDP 11211 and check that TCP 11211 is not reachable from outside. CISA's guidance also suggests using network flow data to spot spoofed packets leaving your network, which is how you avoid being the source of someone else's attack.

## Lessons

- Never answer an unauthenticated UDP request with a bigger response than the request. Otherwise your service is an amplifier.
- Secure defaults matter more than documentation: UDP on and listening on every interface turned thousands of caches into weapons.
- Internal services such as caches and databases must never be reachable from the Internet. Bind privately and firewall by default.
- Source address validation (BCP 38) at network edges defeats the whole class of reflection attacks, not just one protocol.
- Plan DDoS response before you need it: know how to move traffic to a mitigation provider within minutes.

## Sources

- [Cloudflare: Memcrashed, major amplification attacks from UDP port 11211](https://blog.cloudflare.com/memcrashed-major-amplification-attacks-from-port-11211/)
- [GitHub: February 28th DDoS incident report](https://github.blog/news-insights/company-news/ddos-incident-report/)
- [memcached 1.5.6 release notes](https://github.com/memcached/memcached/wiki/ReleaseNotes156)
- [memcached commit dbb7a8a: disable UDP port by default](https://github.com/memcached/memcached/commit/dbb7a8af90054bf4ef51f5814ef7ceb17d83d974)
- [NVD: CVE-2018-1000115](https://nvd.nist.gov/vuln/detail/CVE-2018-1000115)
- [NETSCOUT Arbor confirms 1.7 Tbps DDoS attack; the terabit attack era is upon us](https://www.netscout.com/blog/asert/netscout-arbor-confirms-17-tbps-ddos-attack-terabit-attack-era)
- [CISA: UDP-based amplification attacks](https://www.cisa.gov/news-events/alerts/2014/01/17/udp-based-amplification-attacks)
- [Wired: A 1.3-Tbs DDoS hit GitHub, the largest yet recorded](https://www.wired.com/story/github-ddos-memcached/)
