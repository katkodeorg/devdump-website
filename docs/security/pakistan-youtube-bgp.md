# Pakistan Telecom's YouTube BGP hijack

Ordered to block YouTube at home, Pakistan Telecom announced a more specific route for YouTube's addresses, its provider passed it on, and for about two hours much of the Internet sent YouTube traffic to Pakistan. No hacking was needed: BGP believed the route.

## Affected

YouTube's prefix 208.65.153.0/24, which held all three youtube.com addresses; RIPE NCC's collectors saw the bogus route at peers worldwide, and Renesys estimated it reached a bit more than two-thirds of the Internet.

## Story

The Internet is a network of networks called autonomous systems (ASes), each with a number. They tell each other which blocks of IP addresses (prefixes) they can deliver traffic to using the Border Gateway Protocol, BGP. A router that hears an announcement from a neighbour generally believes it and passes it on.

In February 2008 the Pakistani government ordered ISPs to block YouTube. Wired reported that the order followed a video by Dutch politician Geert Wilders. Pakistan Telecom (AS17557) chose to do it in routing: it created a route for part of YouTube's address space that led to a dead end inside its own network, a so-called black hole.

On Sunday 24 February 2008 at 18:47 UTC that route escaped. Pakistan Telecom announced 208.65.153.0/24 to its upstream provider PCCW Global (AS3491), PCCW did not filter it and forwarded it to the rest of the world, and, in the RIPE NCC's words, this "resulted in the hijacking of YouTube traffic on a global scale." Geoff Huston of APNIC put it bluntly: the leak was mundane, the result of using inter-domain routing to enforce a local policy, and it got attention only because of who was involved.

The incident became the standard example of the weakness at the heart of BGP: routers trust whatever their neighbours tell them, so one misconfigured network and one unfiltered link can redirect someone else's traffic.

## How it worked

Routers choose among routes by **longest-prefix match**: a more specific prefix wins over a broader one that covers the same address. YouTube (AS36561) normally announced 208.65.152.0/22, a block of 1,024 addresses. Pakistan Telecom announced 208.65.153.0/24, 256 of those addresses, which happened to contain all three addresses that youtube.com resolved to. Every router that learned the /24 preferred it, wherever it came from.

Three things had to fail, as Huston lists them:

1. A local censorship measure was implemented as a BGP route and allowed to leak out of Pakistan Telecom's network.
2. PCCW had no filter on its customer link limiting which prefixes AS17557 was allowed to announce. Renesys notes Pakistan Telecom originated or carried fewer than 1,000 prefixes, so such a filter was practical.
3. Once in the transit core, the general trust between large networks spread the route everywhere within about two minutes, which is normal BGP speed.

Nothing was cryptographically forged, and nothing in 2008 BGP let a router check that AS17557 was authorised to originate YouTube's addresses. That missing check is what Resource Public Key Infrastructure (RPKI) origin validation, standardised later in RFC 6811, adds.

## Timeline

- 2008-02: The Pakistani government orders ISPs to block YouTube; Pakistan Telecom implements the block as a black-hole route (Wired, Ars Technica).
- 2008-02-24: 18:47 UTC: AS17557 starts announcing 208.65.153.0/24 and PCCW (AS3491) propagates it; YouTube traffic is redirected to Pakistan (RIPE NCC).
- 2008-02-24: 20:07 UTC: YouTube starts announcing the same /24 itself, winning back networks that are closer to it.
- 2008-02-24: 20:18 UTC: YouTube also announces two more specific /25 prefixes, which reach far fewer peers than the /24.
- 2008-02-24: 20:51 UTC: the hijacked announcements appear with an extra AS17557 prepended, making the bogus path longer and less preferred.
- 2008-02-24: 21:01 UTC: PCCW withdraws all prefixes originated by AS17557, ending the hijack (RIPE NCC; Renesys saw the withdrawal at 20:59 and Huston gives about 21:00).
- 2013-01: RFC 6811 standardises BGP prefix origin validation against RPKI data.

## Impact

For roughly two hours YouTube was unreachable from much of the Internet. Renesys, watching more than 250 peering sessions with 170 networks, estimated the hijacked prefix was seen by a bit more than two-thirds of the Internet and that almost all of the default-free zone (the networks that carry full routing tables) carried it at least briefly. Depending on vantage point, the outage lasted from about thirty minutes to a bit more than two hours.

Wired reported that the misdirected traffic also flooded Pakistan Telecom's own network. The RIPE NCC cautions that its collectors show routes, not traffic, so the number of users affected cannot be measured from BGP data alone.

The broader impact was on awareness. Ars Technica noted that efforts to make BGP more robust against this kind of accident had produced no deployed results, and that the only protection was the filters each network set up by hand.

## Fix

The incident was ended by people, not protocol: YouTube announced competing routes and PCCW withdrew the bogus ones. The lasting fixes are operational and cryptographic.

- **Customer prefix filters.** A transit provider should accept from a customer only the prefixes that customer is entitled to announce, built by hand or from routing registries described in RPSL. Huston and Renesys both identify PCCW's missing filter as the step that let the leak spread.
- **Do not enforce local policy in BGP**, or if you do, make sure such routes can never be exported.
- **RPKI origin validation (RFC 6811).** Address holders publish signed Route Origin Authorisations listing which AS may originate a prefix and up to what length. A route whose prefix is covered by such a record but whose origin AS or length does not match is Invalid, and a network can drop Invalid routes.
- Announcing your own space as /24s, which Ars Technica predicted some operators would do, reduces exposure to more-specific hijacks at the cost of bigger routing tables.

## Detection

YouTube noticed fast: the RIPE NCC timeline shows a response about 80 minutes after the first bogus announcement. Detection of this kind relies on watching the global routing table from outside your own network. Public route collectors such as the RIPE NCC Routing Information Service (RIS) and tools built on them, such as BGPlay, let anyone see which AS is originating a prefix and how paths change over time.

Renesys listed prefix-monitoring services that alert an operator when someone else starts announcing their space or a more specific part of it. The signs to alert on are a new origin AS for your prefix, a new more-specific prefix inside your space, and unexpected AS paths.

## Lessons

- Protocols built on trust between neighbours fail at the weakest neighbour: validate what peers and customers are allowed to tell you.
- Longest-prefix match means a smaller, more specific claim beats a correct broader one. Know how your routing decides before someone else uses it.
- Never implement a local policy, such as censorship or blackholing, with a mechanism that can propagate globally.
- Monitor your own prefixes from outside your network; the first alert may come from someone else's view of the Internet.
- Signing who may originate a prefix (RPKI) turns a hand-maintained convention into something routers can check automatically.

## Sources

- [RIPE NCC: YouTube Hijacking, A RIPE NCC RIS case study](https://www.ripe.net/about-us/news/youtube-hijacking-a-ripe-ncc-ris-case-study/)
- [Renesys via CircleID: Pakistan Hijacks YouTube, A Closer Look](https://circleid.com/posts/82258_pakistan_hijacks_youtube_closer_look)
- [Geoff Huston, ISP Column March 2008: Tubular Routing](https://www.potaroo.net/ispcol/2008-03/routehack.html)
- [Ars Technica: Insecure routing redirects YouTube to Pakistan](https://arstechnica.com/uncategorized/2008/02/insecure-routing-redirects-youtube-to-pakistan/)
- [Wired: Pakistan's Accidental YouTube Re-Routing Exposes Trust Flaw in Net](https://www.wired.com/2008/02/pakistans-accid/)
- [RFC 6811: BGP Prefix Origin Validation](https://datatracker.ietf.org/doc/html/rfc6811)
