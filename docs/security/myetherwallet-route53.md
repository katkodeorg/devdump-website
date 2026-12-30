# MyEtherWallet and the Route 53 BGP hijack

For two hours in April 2018, bogus BGP routes pulled traffic for some of Amazon's Route 53 DNS servers to an impostor that gave out a fake address for MyEtherWallet.com. Users who clicked past a certificate warning lost their cryptocurrency.

## Affected

Amazon Route 53 authoritative DNS address ranges (about 1,300 addresses, per Oracle Internet Intelligence via Ars Technica), DNS resolvers that accepted or relied on the bad routes, and MyEtherWallet.com users.

## Story

On 24 April 2018, between 11:05 and 13:03 UTC per Oracle's Internet Intelligence (Cloudflare's collectors saw roughly 11:05 to 12:55), eNet (AS10297), an Internet service provider in Columbus, Ohio, announced routes for several small blocks of Amazon's address space. Those blocks held authoritative DNS servers for Amazon Route 53, the DNS service many sites use, including the cryptocurrency wallet site MyEtherWallet.com. Hurricane Electric, and possibly other eNet peers, accepted the routes and sent traffic along them.

During those two hours, DNS questions that reached the hijacked addresses were answered by an impostor server that only answered for `myetherwallet.com`, and pointed it at a phishing copy of the site hosted by a Russian provider. Visitors saw a browser certificate warning, because the fake site's certificate was self-signed. Those who clicked through and logged in had their wallets drained; Ars Technica reported about USD 150,000 in coins stolen.

Amazon's statement said neither AWS nor Route 53 was hacked: "An upstream Internet Service Provider (ISP) was compromised by a malicious actor" who used it to announce Route 53 addresses to its peers. Nobody exploited a software bug. The attack combined two protocols that trust what they are told, BGP and DNS, with users trained to dismiss certificate warnings.

## How it worked

**BGP** (Border Gateway Protocol) is how networks tell each other which IP address ranges they can deliver. Routers prefer the **most specific** route: an announcement for a /24 (256 addresses) beats a broader one that covers it. BGP by itself does not check that the network announcing a range is allowed to.

Cloudflare's analysis shows eNet announcing five /24s inside Amazon's Route 53 space, more specific than Amazon's own announcements. Networks that accepted them sent traffic for those addresses to the attacker's server instead of Amazon. Cloudflare notes other transit providers used by eNet did not seem to accept the routes, possibly because they filter.

**DNS** turns names into addresses. A recursive resolver (like your ISP's, or a public one) asks the authoritative server for a domain. Any resolver whose path to Route 53 went through the hijacked routes asked the impostor, got a fake address for `myetherwallet.com` and cached it. As Cloudflare puts it, you did not need to accept the bad route yourself: using a poisoned resolver was enough. Cloudflare's own 1.1.1.1 was affected in some cities.

**TLS** was the last line. The impostor could not get a valid certificate for the domain, so it served a self-signed one, which browsers flagged. The attack worked only on people who clicked past the warning.

## Timeline

- 2018-04-24: From 11:05 to 13:03 UTC (Oracle Internet Intelligence; Cloudflare saw about 11:05 to 12:55), eNet (AS10297) announces more-specific routes for Amazon Route 53 address blocks; Hurricane Electric propagates them.
- 2018-04-24: The impostor DNS server answers only for myetherwallet.com, sending users to a phishing site with a self-signed certificate.
- 2018-04-24: Amazon says neither AWS nor Route 53 was compromised; an upstream ISP was used by a malicious actor to announce the routes.
- 2018-04-24: Cloudflare publishes route data, shows its 1.1.1.1 resolver was affected in some locations, and recommends RPKI, DNSSEC and HSTS.

## Impact

Direct losses were modest: Ars Technica reported about USD 150,000 stolen from MyEtherWallet users, while the attacker's wallet reportedly already held about USD 17 million. The reach was larger than one site. Every resolver that took the bogus routes, or that relied on a resolver that did, could have received forged answers for Route 53 customers; the impostor happened to answer only for one name. Cloudflare saw its resolver affected in cities including Chicago, Sydney and Auckland.

The Register noted that, technically, whoever held those routes could have redirected any site using Route 53 for DNS. The event showed that cloud DNS is only as trustworthy as the routing that reaches it.

## Fix

There was no patch. The routes were restored after about two hours, though The Register noted some DNS caches could keep the wrong address for a while. The lasting fixes are protocol hygiene at each layer, as Cloudflare laid out:

- **RPKI and route origin validation.** Address holders publish signed records (ROAs) saying which network may announce their prefixes; networks that validate drop announcements that do not match. Filtering customer announcements against registry data also helps.
- **DNSSEC.** Signed DNS records let a validating resolver reject answers from an impostor, which does not hold the signing keys.
- **HSTS.** A site that sends HTTP Strict Transport Security makes browsers refuse invalid certificates outright, removing the click-through option.
- **DNS over HTTPS** helps when the attack targets the path to the resolver itself.

## Detection

Route hijacks are visible in public routing data. Cloudflare and others reconstructed this one from BGP feeds: an unexpected origin network (eNet instead of Amazon) for Amazon prefixes, and more-specific /24s that had not been announced before. Operators can subscribe to BGP monitoring that alerts when their prefixes are announced by another origin or more specifically.

Resolver operators saw it too: some people noticed failures (`SERVFAIL`) for other names, and Cloudflare saw the hijacked authoritative servers stop answering its requests, because the impostor answered only for one domain. For users, the visible signal was the browser certificate warning.

## Lessons

- Routing is a trust layer. If you own address space, publish RPKI records; if you run a network, validate them.
- Sign your DNS zone with DNSSEC and enable HSTS: either would have broken one link of this chain.
- A certificate warning on a site that handles money is an attack until proven otherwise. Design so users cannot click through.
- Your service's security includes the DNS provider and the routes to it; plan for both failing.
- Defence in depth worked partly here: TLS forced the attacker to rely on users ignoring warnings.

## Sources

- [Cloudflare: BGP leaks and cryptocurrencies (Louis Poinsignon)](https://blog.cloudflare.com/bgp-leaks-and-crypto-currencies/)
- [Ars Technica: Suspicious event hijacks Amazon traffic for 2 hours, steals cryptocurrency](https://arstechnica.com/information-technology/2018/04/suspicious-event-hijacks-amazon-traffic-for-2-hours-steals-cryptocurrency/)
- [The Register: AWS DNS network hijack turns MyEtherWallet into ThievesEtherWallet](https://www.theregister.com/2018/04/24/myetherwallet_dns_hijack/)
