# DNS, anycast and load balancing

How a request finds a healthy server: DNS resolution and caching, DNS and geo steering, anycast routing, ECMP, L4 balancers with consistent hashing, L7 proxies, balancing policies and health checks.

Storage, I/O and distributed · Core · 16 lessons · about 190 minutes · https://devdump.katkode.com/courses/dns-load-balancing

Why it matters: How a request finds a healthy server: name resolution, caching, anycast routing and L4/L7 balancers.

Prerequisites: [TCP/IP for engineers: sockets, handshakes, flow and congestion control](https://devdump.katkode.com/courses/tcp-ip-networking.md)

## What you will learn

- Trace a DNS lookup through stub, recursive and authoritative servers, and explain how TTLs and negative caching delay changes
- Explain what DNS-based balancing, geo DNS and EDNS Client Subnet can and cannot control, and estimate failover time from checks and TTL
- Explain how anycast catchments form from BGP route selection and why long TCP connections over anycast can break
- Compute ECMP disruption for modulo-N, hash-threshold and rendezvous hashing when a next hop changes
- Compare NAT, direct routing and tunneling L4 modes, and explain why balancers combine connection tracking with consistent hashing
- Choose a balancing policy (weighted round robin, least requests, two choices) and explain herding with stale load information
- Configure health checks, outlier detection, panic thresholds, draining and slow start, and predict their timing

## Lesson 1: From a name to a healthy server: four layers of steering

You type `shop.example.com` into a browser. A moment later your browser is talking to one process on one machine, picked out of a fleet that may span several continents. No single component made that choice. Four separate mechanisms each narrowed it down, and each one works at a different level of detail and reacts to failures at a different speed.

This course follows that path from the name to the server. Knowing which layer made which decision is what lets you answer the practical questions: why a DNS change takes minutes to take effect, why a dead server keeps getting a few requests, why one backend is hot while its neighbours idle.

The four layers, in the order a request meets them:

1. **DNS** (the Domain Name System) turns the name into one or more IP addresses, and can hand different users different addresses.
2. **Anycast**: many sites announce the *same* address to the internet, and ordinary internet routing delivers your packets to one of them.
3. An **L4 load balancer** (layer 4, the transport layer) picks a backend for each TCP connection or UDP flow, looking only at IP addresses and ports.
4. An **L7 load balancer** (layer 7, the application layer) ends your connection, reads each HTTP request, and picks a backend for each request.

A **backend** is any server a balancer can send traffic to. One layer's backend is often the next layer's balancer: the L4 tier's backends are L7 proxies.

**Animation: One request, four decisions**
1. Step 1, DNS: the browser asks a resolver for shop.example.com. The authoritative server for the zone picks an answer, perhaps based on where the asker seems to be.
2. Step 2, anycast: several sites announce 203.0.113.10. Internet routing, not DNS, decides which site the packets reach. This site is one of them.
3. Step 3: the router has two equal routes to the address and hashes each flow onto one of them (ECMP, lesson 9). This connection lands on L4 balancer 1.
4. Step 4: the L4 balancer sees only addresses and ports. It picks an L7 proxy for the whole connection and remembers that choice for every later packet.
5. Step 5: the L7 proxy ends the TCP and TLS connection, reads each HTTP request, and may send consecutive requests from the same connection to different app servers.
6. Four decisions at four granularities: per name and cache lifetime, per network region, per connection, per request. Each layer also notices failures at its own speed.

The layers differ in two ways that matter in practice.

- **Granularity.** DNS decides once per name lookup, and that answer is then cached and reused by many people. Anycast decides per network region. L4 decides per connection. L7 decides per request.
- **Reaction time.** A DNS answer can be cached for its TTL (time to live), often minutes. Anycast reacts when routes change. L4 and L7 balancers usually notice a dead backend within seconds through **health checks**, periodic probes that ask "are you able to serve?".

So the fine-grained, fast layers sit closest to the servers, and the coarse, slow layers spread load across sites and regions.

> **key:** Each layer answers a different question. DNS: which address should this user get? Anycast: which site receives packets for that address? L4: which machine gets this connection? L7: which server handles this request? When something goes wrong, first ask which layer made the bad choice.

**A real stack.** Google's paper on Maglev, its software L4 balancer (Eisenbud and colleagues, NSDI 2016), describes this shape: its authoritative DNS picks a nearby frontend location using the user's location and the current load, and returns a virtual IP (VIP) at that location. The site's router spreads packets for the VIP across Maglev machines, and each Maglev picks a service endpoint and forwards the packet to it. Facebook's open-source L4 balancer Katran, per its README, plays the same role in front of a tier of L7 balancers.

This course assumes *TCP/IP for engineers: sockets, handshakes, flow and congestion control*: in particular that a TCP connection is identified by its **5-tuple** (source IP, source port, destination IP, destination port, protocol) and starts with a three-way handshake.

**What other courses own.** DNS cache poisoning and DNSSEC are taught in *Network attacks and defences*. How Maglev fills its lookup table, and consistent hashing in general, is in *Consistent hashing and hot-key mitigation*. How a Kubernetes Service balances connections with kube-proxy is in *Containers and Kubernetes: namespaces, cgroups and scheduling*. This course points to them where they connect.

**Quiz:** An app server crashes. Which layer can usually stop sending it new work the fastest?
A. DNS, by removing its address from the zone
B. The L4 or L7 balancer in front of it, through health checks
C. Anycast, by withdrawing the site's route
D. The browser, by noticing the error and picking another server

*Answer:* B. The L4 or L7 balancer in front of it, through health checks. Balancers next to the servers probe them every few seconds and stop using a failed one within seconds. A DNS change only takes effect as cached answers expire, which can take minutes. Withdrawing a whole site's route is far too coarse for one dead machine.

**Quiz:** A client opens one HTTP/2 connection and sends 10,000 requests over it. Which layer can spread those requests across many app servers?
A. DNS, because each request triggers a new lookup
B. The L4 balancer, because it sees every packet
C. The L7 balancer, because it reads each request
D. Anycast, because each packet is routed independently

*Answer:* C. The L7 balancer, because it reads each request. An L4 balancer assigns the whole connection to one backend, so all 10,000 requests follow it. Only a balancer that ends the connection and parses requests can send them to different servers. DNS was consulted once, before the connection opened.

## Lesson 2: DNS names, zones and records: the data model

Take the name `www.example.com`. Read it right to left and it is a path down a tree. At the top is the **root**, written as an empty label (that is why a fully written name ends in a dot: `www.example.com.`). Below the root is `com`, a **TLD** (top-level domain). Below `com` is `example`, and below that `www`. Each part between dots is a **label**, and every node in the tree can hold data.

DNS is defined in RFC 1034 (concepts) and RFC 1035 (the protocol and wire format), both from 1987. An RFC (Request for Comments) is a numbered specification published by the IETF, the body that standardizes internet protocols.

Nobody runs the whole tree. It is cut into **zones**: a zone is a part of the tree managed as one unit, by one operator, and served by that zone's **authoritative name servers**, the servers that hold the original data rather than a cached copy.

A parent zone hands part of its tree to a child by **delegation**: it publishes **NS** (name server) records that name the child zone's servers. The `com` zone holds NS records for `example.com`, and the root zone holds NS records for `com`. If a child's name server is itself inside the child zone (say `ns1.example.com` serving `example.com`), you would need to ask that server for its own address. RFC 1034 breaks this loop with **glue**: address records for those servers kept in the parent, used only in referrals.

**Animation: The name tree, cut into zones**
1. Names form a tree. www.example.com is the path root, then com, then example, then www, read right to left.
2. The root zone is run by the root server operators. It holds only delegations: NS records saying which servers answer for com, org and every other TLD.
3. The com zone is a separate zone with its own servers. It holds delegations for example.com, other.com and millions more.
4. The example.com zone belongs to its owner. Its servers hold the real records for www, shop and ns1. If ns1 serves this zone, the com zone also keeps a glue address for it.

Data in DNS is stored as **resource records** (RRs). Each one has an owner name, a type, a class (always `IN`, internet, in practice), a **TTL** (time to live: how many seconds others may cache it) and type-specific data. The types this course uses:

- **A**: an IPv4 address. **AAAA**: an IPv6 address.
- **CNAME** (canonical name): "this name is an alias; look up that other name instead".
- **NS**: the name servers for a zone. **SOA** (start of authority): one per zone, at its top, holding zone-wide settings, including one used for caching "no such name" answers (lesson 4).

All records with the same name, type and class form an **RRset**, and they travel together. RFC 2181 requires every record in an RRset to carry the same TTL.

```
$ dig +norecurse @108.162.192.162 www.example.com A
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
www.example.com.   300   IN   A   172.66.147.243
www.example.com.   300   IN   A   104.20.23.154
```
*Real output (December 2026, trimmed), asking one of example.com's authoritative servers directly. The RRset has two A records with the same 300-second TTL. "aa" means the answer is authoritative.*

**The CNAME rule.** RFC 1034 says that if a CNAME is present at a name, no other data should be present there, so an alias can never disagree with its target. One consequence: the top of a zone (the **apex**, `example.com` itself) must hold SOA and NS records, so it cannot be a CNAME. That is why you can alias `www.example.com` to a provider's hostname but not `example.com` in standard DNS. Providers work around this with ALIAS or flattened records that their servers resolve into A records, and the newer HTTPS record type ([RFC 9460](https://www.rfc-editor.org/rfc/rfc9460), 2023) can alias the apex and advertise HTTP/3 support.

**The message.** Queries and answers share one format (RFC 1035): a 12-byte header, then four sections. The header carries a 16-bit ID that matches a reply to its query, and flag bits: QR (this is a reply), AA (authoritative answer), TC (truncated), RD (recursion desired) and RA (recursion available). The sections are question, answer, authority (which servers to ask next, or the SOA) and additional (helpful extras such as glue addresses).

**Animation: Section counts in three real replies for www.example.com**
1. Every reply repeats the question. These are the counts from real replies; the next lesson walks through them in order.
2. The root server does not know the answer. It returns 13 NS records for com in the authority section and their addresses in the additional section: a referral.
3. The com server also refers: 2 NS records for example.com. Its 13 additional records are 12 addresses for those servers (3 A and 3 AAAA each) plus the EDNS option.
4. Only the zone's own server answers: 2 A records, with the AA flag set. The 1 additional record is the EDNS option, covered in the next lesson.

> **warn:** A TTL is not how long a record lives at its source. The authoritative server keeps serving the record until its owner changes it. The TTL only tells everyone else how long they may keep a copy without asking again.

**Quiz:** The example.com zone's name servers are ns1.example.com and ns2.example.com. What must the com zone publish so resolvers can reach them?
A. NS records plus glue A or AAAA records for ns1 and ns2
B. Only the NS records, since resolvers can look up ns1.example.com in the usual way
C. A CNAME from example.com to ns1.example.com
D. The full example.com zone, copied into com

*Answer:* A. NS records plus glue A or AAAA records for ns1 and ns2. To look up ns1.example.com, a resolver would have to ask the example.com servers, which is the very thing it is trying to reach. Glue addresses in the parent break the loop (RFC 1034, section 4.2.1).

**Quiz:** Why can't the apex example.com be a CNAME in standard DNS?
A. CNAME records are only allowed for names with three or more labels
B. Resolvers never follow a CNAME found at a zone apex
C. A CNAME at the apex would create a delegation loop
D. The apex must hold SOA and NS records, and no other data may sit beside a CNAME

*Answer:* D. The apex must hold SOA and NS records, and no other data may sit beside a CNAME. RFC 1034 says no other data should be present at a name that has a CNAME (RFC 2181 makes it a firm rule). Every zone's apex carries its SOA and NS records, so the two rules together forbid a CNAME there.

## Lesson 3: Resolving a name: stub, recursive resolver and referrals

Three kinds of software take part in a lookup. Your operating system has a **stub resolver**: it sends one query to a configured server and waits for a full answer. That server is a **recursive resolver**, run by your ISP (internet service provider), your company or a public service. It does the legwork: it walks the tree from the root, following **referrals** (replies that say "I don't know, ask these servers"), until it reaches an authoritative server. It then caches what it learned and answers the stub.

The stub asks for this by setting the **RD** (recursion desired) bit; the resolver's reply sets **RA** (recursion available). A query sent with RD cleared asks a server to answer only from what it holds, which is how you can talk to authoritative servers yourself.

**Animation: Resolving www.example.com from an empty cache**
1. The stub asks its configured resolver, with RD set: please find the answer for me.
2. The resolver starts at a root server, whose addresses it ships with. The root does not know the answer but knows who runs com: a referral.
3. A com server refers it again, to the example.com servers, with their addresses in the additional section.
4. The zone's own server answers with the A records and the AA flag set. Every reply on the way was cached for its TTL.
5. The resolver answers the stub with RA set. Total: one query from the stub, three from the resolver.
6. A minute later someone asks for shop.example.com. The resolver already knows the example.com servers, so it skips the root and com entirely.

```
$ dig +norecurse @198.41.0.4 www.example.com A        # a.root-servers.net
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 13, ADDITIONAL: 27
com.                 172800  IN  NS    a.gtld-servers.net.   (and 12 more)
a.gtld-servers.net.  172800  IN  A     192.5.6.30

$ dig +norecurse @192.5.6.30 www.example.com A        # a.gtld-servers.net
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 2, ADDITIONAL: 13
example.com.             172800  IN  NS  hera.ns.cloudflare.com.
example.com.             172800  IN  NS  elliott.ns.cloudflare.com.
hera.ns.cloudflare.com.  172800  IN  A   108.162.192.162

$ dig +norecurse @108.162.192.162 www.example.com A   # hera.ns.cloudflare.com
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
www.example.com.  300  IN  A  172.66.147.243
www.example.com.  300  IN  A  104.20.23.154
```
*Real output, December 2026, trimmed to the key lines. You are playing the recursive resolver by hand. Delegations carry 2-day TTLs (172,800 s); the final answer only 300 s.*

Notice the TTLs. The delegation records from the root and from com may be cached for 172,800 seconds (two days), so a busy resolver rarely asks the root or com servers anything. The site's own answer has a 300-second TTL, so the owner can change it within five minutes. A zone owner picks short TTLs for answers that steer traffic and long ones for things that rarely change. Many resolvers today also use **QNAME minimisation** ([RFC 9156](https://www.rfc-editor.org/rfc/rfc9156)): they ask the root only about `com` and the com servers only about `example.com`, so fewer servers see the full name. The walk above shows the classic full-name queries.

The root itself is served by 13 named root servers run by 12 independent organizations; [root-servers.org](https://root-servers.org/) listed more than 2,000 instances behind those 13 names in December 2026, because each name is anycast (lesson 7).

**UDP, size limits and TCP.** DNS normally runs over UDP port 53: one packet out, one back, with no connection setup. RFC 1035 limits a UDP message to 512 bytes; a server with more to say sets the **TC** (truncated) bit and the client retries over TCP, at the cost of a handshake. **EDNS** (Extension Mechanisms for DNS, [RFC 6891](https://www.rfc-editor.org/rfc/rfc6891)) lets a query advertise a larger UDP size in an extra pseudo-record, the OPT record you saw counted under ADDITIONAL. The [DNS Flag Day 2020](https://www.dnsflagday.net/2020/) group of DNS vendors and operators recommends 1,232 bytes as a default that avoids IP fragmentation on almost all networks; the authoritative reply above advertised exactly `udp: 1232`.

That size limit caps how many addresses one reply can carry, which matters when DNS is used to spread load.

```
import struct

def qname(name):
    out = b""
    for label in name.split("."):
        out += bytes([len(label)]) + label.encode()
    return out + b"\x00"

def response(name, n_addrs):
    header = struct.pack("!HHHHHH", 0x1a2b, 0x8180, 1, n_addrs, 0, 0)
    question = qname(name) + struct.pack("!HH", 1, 1)       # type A, class IN
    answers = b""
    for i in range(n_addrs):     # name = 2-byte pointer to the question name
        answers += struct.pack("!HHHIH", 0xC00C, 1, 1, 300, 4) + bytes([192, 0, 2, i])
    return header + question + answers

for limit in (512, 1232):
    n = 0
    while len(response("www.example.com", n + 1)) <= limit:
        n += 1
    print(f"limit {limit}: {n} A records fit, message is {len(response('www.example.com', n))} bytes")

# Output:
# limit 512: 29 A records fit, message is 497 bytes
# limit 1232: 74 A records fit, message is 1217 bytes
```
*Builds real DNS reply bytes. Header plus question is 33 bytes; each A record is 16 bytes because its name is compressed into a 2-byte pointer. (With EDNS the 11-byte OPT record also counts; 74 still fits.)*

**Predict:** Your laptop's stub resolver sends a query with RD cleared to your ISP's recursive resolver, for a name nobody there has looked up recently. What comes back?

*Answer:* Probably not the answer. With RD cleared the resolver is asked to reply only from what it already holds, so it returns what it has cached: often a referral toward the zone's servers, or nothing useful. RFC 8767's description of resolver behaviour says the same: with no fresh data and RD unset, the resolver should reply immediately, typically with a referral. Some resolvers simply refuse such queries, because they reveal what is in the cache. Stub resolvers always set RD for this reason.

**Quiz:** A resolver has just resolved www.example.com from an empty cache. Ten seconds later it gets a query for api.example.com. Which servers does it contact?
A. A root server, a com server and an example.com server, as before
B. Only an example.com server, since it cached that zone's NS records
C. Only a com server, since the root delegation expired
D. None: it answers api.example.com from the cached www.example.com records

*Answer:* B. Only an example.com server, since it cached that zone's NS records. The referrals from the root and com were cached with two-day TTLs, so the resolver already knows which servers answer for example.com. The A records for www say nothing about api, so it still has to ask the zone's own server.

**Quiz:** An authoritative server needs to return 40 A records in one reply, and the client sent no EDNS option. What happens?
A. The server sets the TC bit, and the client retries the query over TCP
B. The server sends all 40 in one UDP packet of about 680 bytes
C. The server silently drops the 11 records that do not fit
D. The server splits the answer over two UDP replies with the same ID

*Answer:* A. The server sets the TC bit, and the client retries the query over TCP. Without EDNS the UDP limit is 512 bytes, enough for 29 A records for this name. A longer answer is truncated with the TC bit set (RFC 1035), and the client repeats the query over TCP, which has no such limit.

## Lesson 4: Caching and TTLs: why DNS changes take minutes

Without caching, every web page load would start with a walk from the root. Caching is what makes DNS fast, and it is also why DNS reacts slowly. When a resolver caches a record it counts its TTL down. Until the count reaches zero it answers from memory without asking anyone. The owner of the zone can change the record at any moment, but resolvers that already hold a copy keep handing out the old one until their copy expires.

RFC 1035 defines the TTL as a 32-bit count of seconds; a TTL of zero means "use this answer only for the query in progress". RFC 8767 (2020) updated the definition to recommend that resolvers cap TTLs at 604,800 seconds (7 days), matching what major resolvers already did.

```
$ for i in 1 2 3 4 5 6; do dig +noall +answer @1.1.1.1 www.example.com A | head -1; sleep 1; done
www.example.com.  103  IN  A  104.20.23.154
www.example.com.  103  IN  A  104.20.23.154
www.example.com.  160  IN  A  172.66.147.243
www.example.com.  259  IN  A  172.66.147.243
www.example.com.  248  IN  A  104.20.23.154
www.example.com.  92   IN  A  104.20.23.154
```
*Real output, December 2026: six queries to a public resolver, one second apart, first line only. The TTLs are remaining seconds out of 300, and they jump around because one resolver address fronts many separate caches (lesson 7 explains how).*

Read that output carefully. Each TTL is the time left in some cache, counting down from the 300 seconds the zone set. If one cache answered every time, you would see 103, 102, 101 and so on. Instead the values jump: the address 1.1.1.1 is served by many machines, each with its own cache that fetched the record at a different moment. The first record also changes between lines, which is the round-robin ordering covered in the next lesson.

The practical consequence: when the zone owner changes the record, each cache switches when its own copy expires. This gradual switch is what people call DNS propagation. Caches that fetched just before the change hold the old answer for nearly the full TTL; caches that were about to expire switch almost at once.

**A simple model.** Suppose many caches hold the record and their last fetch times are spread evenly over the past TTL seconds. Then $t$ seconds after a change, the fraction still serving the old answer is $1 - t/\text{TTL}$, falling to zero at one full TTL. On average a cache switches after TTL/2. Our simulation of 100,000 caches with random fetch times gave 0.801, 0.502 and 0.201 still old at 60, 150 and 240 seconds for a 300-second TTL, matching 0.8, 0.5 and 0.2.

The cost of a short TTL is load. A busy resolver refetches a popular name about once per TTL, so 10,000 busy resolvers send roughly 10,000/TTL queries per second to the zone's servers: 33 per second at TTL 300, 333 at TTL 30.

**Animation: The TTL tradeoff: switch-over speed against query load**
1. TTL 300: half of the caches have switched after 150 seconds and all of them after 300 (simplified model: cache ages spread evenly, every resolver honours the TTL).
2. TTL 60: the switch is five times faster, and the zone's servers see about five times as many queries (167 per second from 10,000 busy resolvers instead of 33).
3. TTL 600: the slowest switch-over here, and the lightest load. Records that rarely change, like the two-day delegations from lesson 3, sit at this end.

> **warn:** "Lower the TTL, then make the change" only works if you lower it at least one old TTL in advance. Caches that fetched the record under the old 1-hour TTL keep it for up to an hour, no matter what the zone says now. Google's SRE book also notes that not every resolver honours TTLs, so expect a long tail of stragglers. Applications that cache the address themselves, or keep pooled connections open, may not look the name up again at all.

**Negative caching.** "No such name" answers (NXDOMAIN) are cached too, or a typo would hit the authoritative servers on every retry. A negative answer has no record to carry a TTL, so RFC 2308 has the server include the zone's SOA record in the authority section, and the negative answer may be cached for the smaller of the SOA record's own TTL and its MINIMUM field. In the real reply below both are 1,800, so the "does not exist" answer can be cached for 30 minutes. This is why creating a name that someone already looked up can appear not to work for a while.

```
$ dig +norecurse @108.162.192.162 nosuchname-xyz.example.com A
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 16137
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
;; AUTHORITY SECTION:
example.com.  1800  IN  SOA  elliott.ns.cloudflare.com. dns.cloudflare.com. 2422151317 10000 2400 604800 1800
```
*Real output, December 2026. The SOA record's TTL is 1800 and its last field (MINIMUM) is 1800, so this NXDOMAIN may be cached for 1,800 seconds.*

**Serving stale data.** What should a resolver do when a record has expired and the authoritative servers cannot be reached, say because of a DDoS (distributed denial-of-service) attack? RFC 8767 allows it to keep answering with the expired record, marked with a short TTL (30 seconds recommended), while it keeps trying to refresh. Its example method suggests answering from stale data if no fresh answer arrives within 1.8 seconds, just under a common 2-second client timeout, and keeping expired records for 1 to 3 days. Serve-stale trades accuracy for availability: an outage at the authoritative servers no longer becomes an outage for every name they serve once TTLs expire.

**Quiz:** You plan to move www from one IP address to another. The A record has a 3600-second TTL. You lower it to 60 and immediately change the address. Roughly how long until every honest cache uses the new address?
A. About 60 seconds, the new TTL
B. Instantly, because lowering a TTL flushes caches
C. Up to about 3600 seconds, because caches still hold copies fetched under the old TTL
D. About 1800 seconds, half the old TTL, for every cache

*Answer:* C. Up to about 3600 seconds, because caches still hold copies fetched under the old TTL. Copies fetched before your edit carry the old 3600-second TTL and are not refetched until it runs out. Lower the TTL, wait at least one old TTL, then change the address. Half the TTL is only the average wait under the even-spread model, not a bound.

**Quiz:** A zone's SOA record has TTL 3600 and MINIMUM 300. For how long may a resolver cache an NXDOMAIN answer from this zone?
A. 3600 seconds
B. 3900 seconds
C. Not at all: negative answers are never cached
D. 300 seconds

*Answer:* D. 300 seconds. RFC 2308 says the negative answer's TTL is the smaller of the SOA record's TTL and its MINIMUM field, so 300 seconds here.

## Lesson 5: DNS as a load balancer: many addresses, weights and health

The simplest load balancer is already in front of you: `www.example.com` returns two A records, `172.66.147.243` and `104.20.23.154`. A client gets both and connects to one. If the server also rotates the order on each reply, which is called **round-robin DNS**, different clients tend to pick different addresses and the load spreads. The public resolver output in the last lesson showed exactly that: the first address changed between queries.

RFC 1794 (Brisco, 1995) records the history. Around 1986 several patches to BIND, the most widely used DNS server, appeared to do this, notably Bryan Beecher's "Shuffle Address" changes and Marshall Rose's "Round Robin" code. Another variant, by Matt Madison of TGV, ordered addresses from least to most loaded. The RFC's own goals included sending multiple addresses so that a client could fall back if the first machine had crashed within the TTL.

Google's SRE book (chapter 19, "Load Balancing at the Frontend") lists what this cannot do well:

- **Little control.** Clients pick an address on their own, so each record attracts roughly equal traffic whatever the servers' capacity. SRV records ([RFC 2782](https://www.rfc-editor.org/rfc/rfc2782)) can carry priorities and weights, but browsers do not use them for HTTP.
- **Caching hides the audience.** One answer is cached by a resolver and may reach one user or many thousands, so you cannot tell how much traffic a reply will bring.
- **Size.** Answers should fit the classic 512-byte limit, which (lesson 3) caps a reply at 29 A records for a short name; even the common 1,232-byte EDNS size allows only 74. Both are far fewer than the servers behind a large service.

So DNS spreads load coarsely, typically across sites or regions, and finer balancing happens behind each address.

**Which address does the client use?** Not necessarily the first one the server sent. [RFC 6724](https://www.rfc-editor.org/rfc/rfc6724) tells the operating system to sort the list it gets back, with rules such as preferring an address it can reach with a matching source address, preferring IPv6 where it works, and, among addresses of one family, preferring the longest prefix shared with the client's own address. Clients then try the sorted addresses.

How they try matters when one address is dead. **Happy Eyeballs** version 2 (RFC 8305) starts a connection attempt to the first address, and if it has not succeeded after a **Connection Attempt Delay** (250 ms recommended, within 100 ms to 2 s) it starts the next one without cancelling the first. The first handshake to complete wins. A client that instead waits for each attempt to fail before moving on is at the mercy of TCP: Linux's [kernel documentation](https://docs.kernel.org/networking/ip-sysctl.html) says that with default settings an unanswered connection attempt gives up only after about two minutes (131 s on current kernels).

**Animation: Two addresses, the first one dead: Happy Eyeballs against waiting**
1. Both clients send a SYN to address 1 at time 0. The server there is dead, so no SYN-ACK ever comes.
2. At 250 ms a client that races addresses starts a second attempt to address 2, keeping the first one open in case it was only slow.
3. With a 40 ms round trip, address 2 completes at 290 ms. The client cancels attempt 1 and uses address 2.
4. The naive client is still retransmitting its SYN to address 1, once a second at first on current Linux kernels (older ones back off 1, 2, 4 s). With Linux defaults it gives up only after about two minutes.

**Weights and health.** Managed DNS services go beyond rotation. Amazon Route 53's documentation describes **weighted records**: each record gets a share of traffic equal to its weight over the total, so weights 1 and 255 send 1/256 of answers to the first. It also describes **health-checked** records: checkers probe each endpoint every 30 seconds (standard) or 10 seconds (fast), mark it unhealthy after a failure threshold of consecutive failures (default 3), and stop returning it. Checkers run from several regions, and the endpoint counts as healthy if more than 18% of them say so, so that a network problem near a few checkers cannot take it down.

Even then, a failed endpoint keeps receiving traffic for the detection time *plus* the TTL, because resolvers that already cached the old answer keep using it.

**Animation: Simplified worst case to steer away from a dead endpoint**
1. Worst case modelled as 3 failed checks plus one full TTL: 90 + 300 = 390 s for standard checks and a 5-minute TTL.
2. Faster checks barely help while the TTL dominates: 30 + 300 = 330 s.
3. Shortening the TTL helps more: 90 + 60 = 150 s, and 30 + 60 = 90 s with fast checks.
4. A balancer next to the servers, with HAProxy's default 2 s interval and 3 failures, needs at most 6 s (lesson 15). That is why DNS steers between sites and balancers handle single servers.

> **key:** DNS load balancing is coarse (whole addresses), cached (changes wait for TTLs) and client-driven (clients sort and pick). Use it to spread users across sites and to drain a site slowly; rely on balancers behind each address to react to single machines.

**Predict:** A site publishes two A records and one server dies. What do users notice?

*Answer:* It depends on the client. A client that races addresses as RFC 8305 describes, as Apple's networking stack does, starts a second attempt after about 250 ms, so the page is a quarter of a second slower. Many browsers race only IPv6 against IPv4, so two IPv4 addresses with one dead can still stall until the first attempt times out. Users of simple clients that try one address at a time and wait for TCP to give up can hang for a long time, which is one reason DNS alone is a poor failover tool.

**Quiz:** Your DNS provider's weighted records give server X weight 3 and server Y weight 1. Roughly what share of DNS answers point to Y?
A. 25%
B. 33%
C. 50%
D. 75%

*Answer:* A. 25%. The share is the weight divided by the total weight: 1/(3 + 1) = 25%. Note this is a share of DNS answers, not of requests: one answer may be cached and reused by many users.

**Quiz:** An endpoint behind health-checked DNS fails. Checks run every 10 seconds with a threshold of 3, and the record's TTL is 300 seconds. Which change most reduces the worst-case time users keep reaching the dead endpoint?
A. Halving the check interval to 5 seconds
B. Raising the 18% healthy-checker threshold
C. Lowering the TTL to 60 seconds
D. Adding more A records to the answer

*Answer:* C. Lowering the TTL to 60 seconds. The worst case is about 30 s of detection plus 300 s of caching. Halving the interval saves 15 s; cutting the TTL to 60 saves 240 s. The cached copy, not the detector, dominates.

## Lesson 6: Steering by location: geo DNS and EDNS Client Subnet

Many authoritative servers answer differently depending on who asks: users near Europe get a European site's address, users near Asia an Asian one. This is often called **geo DNS**. But who is asking? The authoritative server never hears from the user. It hears from the user's recursive resolver, so the only address it sees is the resolver's.

Picture two users in different cities who both use the same large resolver, located in the first city. Both queries reach the authoritative server from that resolver's address, and both users get the site nearest the resolver. Google's SRE book gives the real version: a large national ISP may run its resolvers for the whole country from one datacenter, so every user of that ISP gets the answer that suits that one datacenter.

**Animation: Who the authoritative server thinks it is talking to**
1. User A is near site X, user B near site Y. Both use the same resolver, which sits in city X.
2. Without extra information the authoritative server sees only the resolver's address, in city X, so it answers "site X" for both users.
3. User B now crosses the network to a distant site. The resolver also caches that one answer and reuses it for everyone it serves.
4. With EDNS Client Subnet the resolver adds part of each user's address to its query, so the authoritative server can send A to X and B to Y.

**EDNS Client Subnet** (ECS, RFC 7871, 2016) is an EDNS option a resolver adds to its query. It carries the address family, a **SOURCE PREFIX-LENGTH** (how many leading bits of the client's address are included), and the address truncated to that many bits. RFC 7871 strongly encourages resolvers to truncate for privacy: 24 bits for IPv4 and 56 bits for IPv6. So for user A at `198.51.100.7`, the resolver sends `198.51.100.0/24`. The /24 means only the first 24 bits count: every address from `198.51.100.0` to `198.51.100.255`.

The authoritative server answers with a **SCOPE PREFIX-LENGTH**: the size of the network the answer is meant for. The resolver may then reuse that cached answer only for clients inside that network. A scope of 0 means the answer is good for everyone.

**Animation: A resolver cache with and without client subnets**
1. Four clients: a.7 and a.99 are in 198.51.100.0/24 (a = 198.51.100), b.5 and b.80 in 203.0.113.0/24 (b = 203.0.113).
2. If the answer comes back with scope /0, one cache entry e1 serves all four clients: one fetch per TTL.
3. With scope /24 the resolver must keep one entry per /24 and fetch each separately: here 2 entries and 2 fetches per TTL. A resolver serving clients from 10,000 /24s may hold 10,000 copies of one name.

ECS has real costs, and RFC 7871 itself says the option has "known operational and privacy shortcomings":

- **Cache fragmentation.** Each scope is a separate cache entry, so hit rates fall and authoritative servers see many more queries.
- **Privacy.** Part of every user's address now travels to every authoritative server they look up, not just to their resolver.
- **Complexity.** An authoritative server that wants one answer for a /20 except a few /24s inside it must split the /20 into non-overlapping prefixes, because the RFC forbids overlapping scopes.

Other ways to steer by location exist. The SRE book describes tracking known resolvers and estimating how many users sit behind each one and where they are. Route 53's latency-based routing picks the AWS region with the lowest latency based on its own measurements between users' networks and its regions.

> **warn:** Geo DNS locates the resolver, not the user, unless ECS is in play. A user on a public resolver far away, or a company that sends all its DNS through one office, can be steered to a distant site even though a nearby one is healthy. Encrypted DNS (over HTTPS or TLS) to a distant public resolver has the same effect; *Network attacks and defences* covers it.

**Quiz:** A resolver sends ECS 198.51.100.0/24 and the authoritative reply says SCOPE PREFIX-LENGTH 16. A later query comes from client 198.51.7.9. May the resolver answer it from this cache entry?
A. No: the entry is only valid for 198.51.100.0/24
B. Yes: the client is inside 198.51.0.0/16, the scope the server declared
C. Yes: any client may use any cached entry within the TTL
D. No: ECS answers may never be reused for another client

*Answer:* B. Yes: the client is inside 198.51.0.0/16, the scope the server declared. The scope tells the resolver which network the answer is meant for. A /16 scope covers 198.51.0.0 to 198.51.255.255, which includes 198.51.7.9, so the cached answer applies.

**Quiz:** Why does RFC 7871 recommend sending only the first 24 bits of an IPv4 client address?
A. Authoritative servers cannot parse longer prefixes
B. It keeps the DNS message under 512 bytes
C. The authoritative server rejects any prefix longer than 24 bits
D. It protects user privacy while usually being enough to choose a nearby site

*Answer:* D. It protects user privacy while usually being enough to choose a nearby site. The full address is rarely needed to pick a site, and every extra bit reveals more about the user to every authoritative server. The RFC strongly encourages 24 bits for IPv4 and 56 for IPv6.

## Lesson 7: Anycast: one address announced from many places

Normally an IP address belongs to one machine in one place: **unicast**. With **anycast**, the same address block is announced from several sites at once, and the internet's routing delivers each packet to one of them. Tiny example: sites A, B and C each announce `192.0.2.0/24` to their neighbouring networks. A user's packets for `192.0.2.53` go to whichever site their network's routers consider best. Nothing in the packet says which site; the routers decide.

Between organizations, routes are exchanged with **BGP** (Border Gateway Protocol, RFC 4271). An **autonomous system** (AS) is one network under one routing policy, such as an ISP. Each AS hears announcements for a prefix from its neighbours, picks one best route, and passes it on, adding its own number to the route's **AS_PATH**.

How does an AS pick among several routes to the same prefix? RFC 4271 first applies the AS's own **policy** (a configured degree of preference, often LOCAL_PREF, set from business relationships such as "prefer routes from customers"). Among routes with equal preference it breaks ties in a fixed order. The first tie-breaker is the **shortest AS_PATH**: the route through the fewest autonomous systems. Later ones include lowest MED (MULTI_EXIT_DISC, a hint from a neighbouring AS about which of its entry points to use) and the lowest internal cost to the route's exit.

RFC 4786 (operating anycast services, 2006) calls the set of networks whose packets reach one site that site's **catchment**, after a river's drainage basin. Catchments are drawn by routing policy and AS-path length, not by geography.

**Animation: Three sites announce 192.0.2.0/24; catchments follow routing**
1. Each site announces the same prefix. Solid lines are each ISP's chosen route; dashed lines are routes it heard but did not pick (longer AS paths, in this example).
2. Catchments: ISP 1 reaches A, ISPs 2 and 3 reach B, ISP 4 reaches C. Site B serves twice as many networks; RFC 4786 notes load across anycast nodes is generally unbalanced.
3. Site B's DNS software fails its health check. The router there withdraws the announcement, so B's routes disappear from its neighbours' tables.
4. ISPs 2 and 3 fall back to their next-best routes, to A and C. Users there now reach other sites with no DNS change at all, once routing converges.

**Why DNS loves anycast.** A DNS query is usually one UDP packet each way, so it does not matter if the next query from the same user lands on a different site. All 13 root server names are anycast; that is how 13 names stand for more than 2,000 instances. Public resolvers use it too, which is why the TTLs in lesson 4 jumped around: each query could reach a different machine with its own cache. You can ask an anycast DNS server which instance answered with a special query: `dig @k.root-servers.net id.server CH TXT` returns a name for the instance (K-root's names encode a country and an airport code). Run it from two networks and you will usually get two different names.

**Operating it** (RFC 4786):

- **Tie the route to the service.** Software on the node should announce the route only while the service is healthy and withdraw it when it is not, which is what the diagram showed.
- **Announce a covering prefix.** Many networks drop very specific routes, so an IPv4 service address is usually announced as part of a /24.
- **Avoid flapping.** Rapidly announcing and withdrawing a route can make routers far away suppress it for a growing interval (**route flap dampening**), so nodes should wait a while after a withdrawal before announcing again.

> **warn:** "Anycast sends you to the nearest site" is only loosely true. BGP prefers routes by policy and then by the number of autonomous systems crossed. A path through one AS can span an ocean, and a neighbour's policy can send you past a closer site. Measure catchments; do not assume them.

**Quiz:** Site B withdraws its anycast route. What do users in B's catchment experience, assuming their DNS queries are short UDP exchanges?
A. Their queries fail until someone changes the DNS records
B. Their packets keep going to B until the route's TTL expires
C. Once routing converges, their packets go to another site still announcing the prefix, with no DNS change
D. They are redirected by B with an ICMP message to the nearest other site

*Answer:* C. Once routing converges, their packets go to another site still announcing the prefix, with no DNS change. Withdrawing the route removes B from routing tables; each network falls back to its next-best announcement of the same prefix. Routes have no TTL, and nobody edits DNS. Short UDP exchanges are unaffected apart from the moments while routing converges.

**Quiz:** An ISP hears 192.0.2.0/24 from two neighbours with equal policy preference. Route 1's AS_PATH has 2 ASes and leads to a site 8,000 km away; route 2's has 3 ASes and leads to a site 300 km away. Which does BGP's decision process pick?
A. Route 1, because shortest AS_PATH is the first tie-breaker
B. Route 2, because it is physically closer
C. Both, splitting traffic evenly
D. Whichever was announced first

*Answer:* A. Route 1, because shortest AS_PATH is the first tie-breaker. After policy, RFC 4271 removes routes that do not have the fewest ASes in their AS_PATH. BGP has no notion of distance or latency, so the 8,000 km route wins here unless the operator sets a policy preference.

## Lesson 8: Anycast and TCP: when the route changes mid-connection

Anycast's trick is that every site can answer for the same address. That is harmless when each exchange is a single packet each way. TCP is different: a connection is state (sequence numbers, buffers, the TLS session) held by the one machine that took part in the handshake. If routing changes halfway through, the next packets from the client reach a *different* site, which has never heard of this connection.

RFC 7094 (architectural considerations of IP anycast, 2014) puts it plainly: UDP is the "lingua franca" for anycast, and unmodified stateful transports like TCP "will fail probabilistically, but possibly catastrophically" under normal routing changes. Its example: a DNS client using TCP whose handshake packets reach one anycast instance while later packets reach another; the connection is reset, or at least disrupted.

**Animation: A route change in the middle of a TCP connection**
1. The client's network routes the anycast address to site A. The handshake completes there, and A creates the connection state.
2. Data flows normally while routing stays put.
3. A link fails somewhere and the client's network now prefers a route to site B. The client does not know; its next segment goes to B.
4. B has no connection matching this 5-tuple, so its TCP stack answers with a reset. The client must reconnect, and the new handshake lands on B.

**How likely is that?** It depends on how often routes to the address change for a given network versus how long connections last. As a simple model, if a client's route changes at a random moment once every $H$ hours, a connection lasting $d$ seconds spans a change with probability about $d / (3600H)$ when $d$ is small. With one change a day, a 10-second request has a 0.012% chance; a 2-hour video stream has 8.3%. The once-a-day rate is only an illustration, not a measurement; real rates vary widely between networks.

**Animation: Chance a connection is cut by a route change (simplified model)**
1. One change per day: short web requests almost never notice, a 2-hour stream (7,200 s) has an 8.3% chance, and anything near a day long is likely to be cut.
2. An unstable network with a change every 2 hours: a 10-minute download now has an 8.3% chance.
3. A stable week: one change per 168 hours. Anycast TCP for short transactions is a reasonable bet here.

**Per-packet balancing makes it worse.** Some routers spread traffic across parallel paths packet by packet rather than flow by flow (**per-packet load balancing**). RFC 4786 explains that this is harmless across parallel links to the same router, but if it spreads packets across links to *different* neighbouring networks that route to different anycast sites, consecutive packets of one connection reach different sites, making the service effectively unavailable to those clients. Such paths also reorder packets, which hurts TCP anyway, so the RFC considers such networks pathological in many cases.

**And yet it is everywhere.** RFC 7094 acknowledges expanding deployment of anycast with TCP, for content delivery networks among others, and situations where it makes sense, such as short-lived transactions. Route changes are rare compared with the life of most requests, and the cost of an occasional reset is a retry.

**The usual design.** Anycast gets packets to a site. Inside the site, routers spread flows across L4 balancers, which must agree on where each connection goes even when one of them fails. Katran's README argues for exactly this layering: compared with relying on anycast alone, an L4 tier is more resilient to networking issues that trigger a mass reshuffle of flows across equal-cost paths, and handles adding and removing L7 balancers better. The next three lessons build that tier.

An old idea from RFC 1546 (1993), quoted in RFC 7094, was to use the anycast address only for the first SYN and switch to the responding host's real address after the SYN-ACK. Transports that can change addresses mid-connection, such as QUIC with its connection IDs (see *QUIC and HTTP/3: streams, 0-RTT and connection migration*), revisit that idea.

> **key:** Anycast is safe for anything that fits in one exchange, and a calculated risk for connections: the longer the connection and the less stable the routing, the more likely it is cut. Long-lived traffic needs a way back to the same machine that does not depend on the route staying put.

**Quiz:** Which service is the riskiest to run over anycast TCP without extra measures?
A. DNS over UDP
B. Long-lived WebSocket connections that stay open for hours
C. Small HTTP API calls that each finish in under 100 ms
D. NTP time queries over UDP

*Answer:* B. Long-lived WebSocket connections that stay open for hours. The chance that a route change falls inside a connection grows with the connection's length. UDP exchanges and very short requests rarely span a change; hours-long connections often will.

**Quiz:** A router spreads packets for one destination across links to two different neighbouring ISPs, choosing per packet. Those ISPs route the anycast prefix to different sites. What happens to TCP connections from behind that router?
A. They work, but more slowly, because of packet reordering
B. Each site forwards stray packets to the other, so they work
C. The sites detect the split and merge their connection state
D. Packets of one connection reach two different sites, so connections fail

*Answer:* D. Packets of one connection reach two different sites, so connections fail. This is RFC 4786's third per-packet case: consecutive packets of one connection go to different anycast nodes, one of which has no state for the connection. The service is effectively unavailable to those clients.

## Lesson 9: ECMP: spreading flows over many balancers by hashing

Packets for the VIP `203.0.113.10` have reached a site. Inside, several L4 balancers all announce that VIP to the site's router with the same cost, as Maglev's do. The router now has several equally good **next hops** (neighbouring machines it can hand a packet to) for one destination: **equal-cost multipath** (ECMP). It must choose one for every packet, and it must choose the *same* one for every packet of a connection, or the connection's packets scatter across balancers.

The standard answer is to hash fields that are constant for a flow and use the hash to pick the next hop. Linux exposes the choice as `net.ipv4.fib_multipath_hash_policy`: policy 0 (the default) hashes layer 3 fields (source and destination addresses), and policy 1 hashes the layer 4 5-tuple, which spreads many connections from one client across paths.

How the hash becomes a next hop decides what happens when the set of next hops changes, for example when a balancer is drained for an upgrade. RFC 2992 (Hopps, 2000) analyses three methods and measures **disruption**: the fraction of all flows whose next hop changes.

- **Modulo-N**: next hop = hash mod N. Removing one of N hops changes the result for $(N-1)/N$ of flows.
- **Hash-threshold**: split the hash space into N equal regions, one per hop. Removing a hop makes the others grow and shift; disruption is between 1/4 and 1/2 depending on which hop leaves (1/2 for an end region).
- **HRW** (highest random weight, also called rendezvous hashing): hash the flow together with each hop's name and pick the highest score. Only the departed hop's flows move: $1/N$, the minimum possible. The price is computing N hashes per lookup.

**Animation: 12 flows, 4 next hops, then one hop removed**
1. Twelve flows with hash values 0 to 11 (a toy hash space). Modulo-4 deals them out like cards; hash-threshold gives each hop a contiguous block of three.
2. Remove hop 4. Modulo-3 now applies: only flows 0, 1 and 2 keep their hop. 9 of 12 move, the (N-1)/N = 3/4 that RFC 2992 predicts. Only 3 of them were on hop 4.
3. Hash-threshold after removing hop 4 (an end region): three regions of four. Flows 3, 6, 7, 9, 10, 11 change hop: 6 of 12, the 1/2 worst case.
4. Removing hop 2 (a middle region) instead disturbs less: flows 3, 4, 5, 8 change, 4 of 12 = 1/3. RFC 2992 recommends adding new regions in the middle for this reason.

$$
D_{\text{threshold}}(K) = \frac{(K-1)K + (N-K)(N-K+1)}{2N(N-1)}
$$
*RFC 2992: disruption when region K of N is removed from a hash-threshold table. N = 5, K = 3 gives 12/40 = 3/10; K = 1 or N gives 1/2.*

```
import hashlib, random

random.seed(7)
flows = [(f"198.51.100.{random.randrange(256)}", random.randrange(1024, 65536),
          "203.0.113.10", 443, "tcp") for _ in range(100_000)]

def h(flow, salt=""):
    return int.from_bytes(hashlib.sha256((salt + repr(flow)).encode()).digest()[:8], "big")

def mod_n(f, hops):     return hops[h(f) % len(hops)]
def threshold(f, hops): return hops[h(f) * len(hops) >> 64]     # equal regions
def hrw(f, hops):       return max(hops, key=lambda hop: h(f, hop))

def moved(pick, before, after):
    return sum(pick(f, before) != pick(f, after) for f in flows) / len(flows)

hops = ["H1", "H2", "H3", "H4", "H5"]
for gone in ("H5", "H3"):
    left = [x for x in hops if x != gone]
    print(f"remove {gone}: mod-N {moved(mod_n, hops, left):.3f}  "
          f"threshold {moved(threshold, hops, left):.3f}  HRW {moved(hrw, hops, left):.3f}")

# Output:
# remove H5: mod-N 0.801  threshold 0.499  HRW 0.201
# remove H3: mod-N 0.802  threshold 0.299  HRW 0.200
```
*Checking the formulas with 100,000 random flows and 5 next hops: modulo-N moves 0.8, hash-threshold 0.5 or 0.3, HRW 0.2.*

**Animation: Disruption when one of 5 next hops leaves (simulated)**
1. Each bar is the fraction of all flows that change next hop. Only 1/5 of flows were on the departed hop; anything above that is collateral damage.

**Why an L4 designer cares.** When a balancer is added, removed or restarted, ECMP moves a large share of flows, including flows of connections that are already open, to a different balancer. That balancer has never seen those connections. The Maglev paper names exactly this: rolling restarts that drain one Maglev at a time can last over an hour, and standard ECMP implementations "shuffle traffic on a large scale" each time. Unless every balancer would pick the same backend for a given connection, every moved connection breaks. Lesson 11 shows how they agree.

> **warn:** ECMP balances flows, not bytes. One huge flow (a backup, a video upload) still goes over one path, and a few elephants can load one next hop far more than the others even with a perfect hash.

**Quiz:** A router has 4 equal-cost next hops and uses hash mod N. One hop fails. What fraction of all flows change next hop?
A. 1/4: only the flows that were on the failed hop
B. 3/4: most flows on the surviving hops move too
C. 1/2: the worst case for any hashing method
D. None: existing flows keep their hop until they end

*Answer:* B. 3/4: most flows on the surviving hops move too. With modulo-N, disruption is (N-1)/N = 3/4. Only 1/4 of flows were on the failed hop; the rest move because hash mod 3 differs from hash mod 4 for most hash values.

**Quiz:** Why does ECMP hash on flow fields instead of sending each packet to the next hop in turn?
A. Hashing is cheaper to compute than a round-robin counter
B. Round robin cannot handle more than 2 next hops
C. Turn-by-turn spreading would send packets of one connection to different balancers and reorder them
D. Hashing makes the load exactly equal on every path

*Answer:* C. Turn-by-turn spreading would send packets of one connection to different balancers and reorder them. RFC 2992 calls round robin "disruptive regardless of any change": consecutive packets of one flow take different paths, which reorders TCP segments and, with balancers as next hops, splits a connection across machines that do not share its state.

## Lesson 10: L4 balancers: NAT, direct server return and tunnels

An L4 balancer owns a **VIP** (virtual IP): an address that is not tied to one machine's network interface but stands for a pool of backends. A packet for the VIP arrives; the balancer picks a backend and must somehow get the packet there, and the backend's reply must get back to the client looking as if it came from the VIP. The Linux Virtual Server project (LVS, whose kernel part is IPVS) names the three classic ways to do this: **NAT**, **direct routing** and **IP tunneling**.

Keep one fact in mind while comparing them. As the LVS documentation and Google's SRE book both point out, requests are usually small and responses large. A design where replies skip the balancer lets one balancer front far more traffic.

**Animation: Three ways to deliver a packet to a backend**
1. NAT, request: the balancer rewrites the destination address from the VIP to the backend's own address 10.0.0.21 and forwards the packet.
2. NAT, reply: the backend's default gateway must be the balancer, which rewrites the source back to the VIP. Every byte, both ways, crosses the balancer.
3. Direct routing: the balancer changes only the destination MAC address, so the backend must sit on the same layer 2 segment. The backend also holds the VIP, on an interface that does not answer ARP.
4. Direct server return: the backend replies from the VIP straight to its router. The balancer never sees the large responses.
5. Tunneling: the balancer wraps the original packet in a new IP header addressed to the backend (IP-in-IP or GRE). It can cross routers, so the backend can be in any rack.
6. The backend strips the outer header, sees the original packet (client source, VIP destination) and replies directly. This is how Maglev (GRE) and Katran (IP-in-IP) work.

**NAT's ceiling.** The LVS documentation works through the arithmetic with numbers from its era: if rewriting a packet takes about 60 microseconds and the average TCP packet is 536 bytes, the balancer moves at most $536 / 60\,\mu s$ = 8.93 MB/s. If each real server averages 400 KB/s, one balancer can feed about 22 servers. The microseconds are long out of date, but the shape is not: when replies come back through the balancer, the balancer's throughput caps the whole pool.

**Direct routing's constraint.** A MAC address is the hardware address a network card uses on its local network, and ARP (Address Resolution Protocol) is how machines there find the MAC for an IP address. Rewriting only the MAC address is cheap and keeps the IP packet intact, but the balancer and every backend must share one layer 2 broadcast domain (one local network, with no router in between). Google's SRE book says Google "outgrew this solution quite some time ago" and moved to encapsulation.

**Tunneling's cost: bigger packets.** The SRE book gives the overhead of IPv4 plus GRE as 24 bytes: a 20-byte outer IPv4 header and a 4-byte GRE header. On a path with a 1,500-byte MTU (maximum transmission unit, the largest packet a link carries), the inner packet can then be at most 1,476 bytes, so a client's full-size 1,500-byte packet no longer fits without fragmentation. The usual fixes are a larger MTU inside the datacenter (the SRE book's suggestion) or making clients send smaller segments. Katran cannot fragment packets, so its README recommends both: a larger internal MTU, and having the L7 servers advertise a smaller TCP MSS (maximum segment size, the largest TCP payload the sender of the SYN will accept).

$$
\underbrace{1500}_{\text{MTU}} - \underbrace{20 + 4}_{\text{outer IPv4 + GRE}} = 1476, \qquad \text{MSS} = 1476 - \underbrace{20 + 20}_{\text{inner IPv4 + TCP}} = 1436
$$
*The largest TCP payload per packet that fits through a GRE tunnel on a 1,500-byte path, against the usual 1,460 (IPv4 and TCP headers without options).*

> **key:** NAT sends both directions through the balancer and lets backends be anything; direct routing and tunneling send only requests through it and let backends reply directly from the VIP. Tunneling works across routers but costs header bytes, so mind the MTU.

**Predict:** With direct routing or tunneling, what source address does the backend's application see on incoming connections: the client's, or the balancer's?

*Answer:* The client's. Neither mode rewrites the IP source: direct routing changes only the MAC, and tunneling wraps the untouched original packet. The application sees the real client address and the VIP as its own local address. That is one reason L4 balancers are popular in front of L7 proxies, which need the client address for logging and rate limiting.

**Quiz:** Your backends sit in many racks on different IP subnets, responses are 50 times larger than requests, and you want the balancer to carry as little traffic as possible. Which mode fits?
A. Tunneling, with replies sent directly from the backends
B. NAT, because backends can use private addresses
C. Direct routing, because it only rewrites the MAC address
D. Any of them: the balancer carries the same traffic in every mode

*Answer:* A. Tunneling, with replies sent directly from the backends. NAT pushes the large replies through the balancer. Direct routing needs every backend on the balancer's layer 2 segment, which different subnets rule out. Tunneling crosses routers and still lets backends reply directly.

**Quiz:** A balancer uses IP-in-IP encapsulation, which adds a single 20-byte IPv4 header. With a 1,500-byte MTU everywhere, what is the largest TCP payload per packet (IPv4, no options) that fits without fragmentation?
A. 1,460 bytes
B. 1,436 bytes
C. 1,480 bytes
D. 1,440 bytes

*Answer:* D. 1,440 bytes. The inner packet may be 1,500 - 20 = 1,480 bytes. Subtract the inner 20-byte IPv4 header and 20-byte TCP header: 1,440. GRE would cost 4 more bytes (1,436); 1,480 forgets the inner headers.

## Lesson 11: Keeping a connection on one backend: tracking plus hashing

A connection from `198.51.100.7:51000` to the VIP on port 443 arrives at a balancer. Every one of its packets must reach the same backend, because only that backend holds the connection's TCP state. The SRE book walks through the two obvious designs and why each falls short. Pick the least loaded backend for each new connection and remember it: that works, but it means keeping a record of every connection. Compute `hash(5-tuple) mod N` instead: no memory needed, but when one backend fails N becomes N-1 and almost every connection maps somewhere else, the same $(N-1)/N$ problem as ECMP's modulo-N in lesson 9.

Real balancers combine both. Maglev and Katran each keep a **connection table** (5-tuple to backend) and fall back to a **consistent hash** when the table has no entry.

**Animation: A balancer forwarding packets (after Maglev and Katran)**
1. A SYN for a new connection arrives. Its destination is a configured VIP, so the balancer continues.
2. It hashes the 5-tuple and looks the key up in the connection table. A new connection has no entry.
3. So it consults the VIP's consistent-hash lookup table, picks B3, records the choice and forwards the packet in a tunnel.
4. Every later packet of the connection hits the table entry, as long as B3 stays healthy. Changes to the backend set do not move existing connections.
5. If B3 fails its health check, the entry is ignored and the lookup table (rebuilt without B3) picks a new backend. That connection breaks, as it must; others are untouched.

**Why tracking alone is not enough.** The Maglev paper gives two reasons. First, the table is local. When the set of balancers changes, ECMP sends some existing connections to a different balancer whose table has no entry. Second, the table is finite: it "may fill up under heavy load or SYN flood attacks", and then new connections get no entry at all.

**Why consistent hashing fixes it.** If every balancer builds the *same* lookup table from the *same* list of backends, a balancer that has never seen a connection still picks the backend the original balancer picked, without any shared state. Katran's README makes the same point: because the choice depends only on packet headers, its balancers agree, so one can be drained or restarted without breaking the connections it carried. How Maglev builds its table (a prime-sized array filled from per-backend preference lists) is taught in lesson 4 of *Consistent hashing and hot-key mitigation*.

**Animation: A balancer dies; the connection survives**
1. ECMP hashes the connection to balancer 1, which picked B3 and stored it in its connection table.
2. Balancer 1 is restarted. Its route is withdrawn and ECMP moves its flows, including this connection, to balancer 2, which has no entry for it.
3. Balancer 2 falls back to its lookup table. Built from the same backend list, it maps this 5-tuple to B3 too. The connection continues as if nothing happened.
4. The weak spot: if the backend list changed at the same moment, balancer 2's table may map the connection elsewhere, here B2, and it breaks. Maglev's paper names this case.

**The speed budget.** An L4 balancer handles every packet, not every request. Maglev's paper aims to fill a 10 Gb/s link with small packets. With 100-byte IP packets plus 38 bytes of Ethernet framing on the wire (preamble, header, checksum and the gap between frames), that is $10^{10} / (138 \times 8)$ = 9.06 million packets per second, about 110 ns per packet; with 1,500-byte packets it is 812,744 per second (the paper rounds to 813K). The paper reports about 350 ns of processing per packet per thread, so by this arithmetic at least 4 packet threads, each pinned to its own core, must share the work; the paper's own test reached line rate with 5.

Both systems avoid the kernel's network stack to get there. Maglev moves packets between the NIC (network interface card) and its threads through shared rings, and batches them, flushing on a 50 µs timer when traffic is light. Katran runs as an XDP program, which processes each packet in the NIC driver before the kernel's stack sees it, with per-CPU tables and no locks. The general technique is the subject of *Kernel bypass (DPDK, SPDK)*.

> **key:** Connection tracking keeps each connection on its backend while the backend set changes; consistent hashing keeps it there while the balancer set changes or the table is full. A connection breaks only when both change at once, or when its own backend dies.

**Quiz:** An L4 tier uses only connection tables (no consistent hashing) and picks backends at random for new connections. One of four balancers is drained. What happens to connections ECMP moves to the other balancers?
A. They continue, because ECMP moves the table entries along with the flows
B. Most break, because the new balancer picks a backend at random, which is usually not the original one
C. They continue, because TCP retransmits until it reaches the right backend
D. Nothing: ECMP never moves existing flows

*Answer:* B. Most break, because the new balancer picks a backend at random, which is usually not the original one. The receiving balancer has no entry, picks a random backend, and that backend has no state for the connection, so it resets it. With 10 backends a random pick is wrong 9 times in 10. A shared consistent hash would make the pick match.

**Quiz:** At 10 Gb/s with 100-byte IP packets and 38 bytes of Ethernet framing per packet, about how much time does a balancer have per packet if one core does all the work?
A. About 110 nanoseconds
B. About 1.2 microseconds
C. About 11 nanoseconds
D. About 350 nanoseconds

*Answer:* A. About 110 nanoseconds. Each packet occupies 138 bytes = 1,104 bits on the wire; 10^10 / 1,104 = 9.06 million packets per second, or about 110 ns each. 1.2 microseconds is the figure for 1,500-byte packets; 350 ns is Maglev's measured cost per packet, which is why it needs several threads.

## Lesson 12: L7 load balancers: ending connections and routing requests

A browser opens one HTTP/2 connection to `shop.example.com` and sends three requests on it: `GET /api/cart`, `GET /static/logo.png`, `GET /api/price`. An **L7 load balancer**, also called a **reverse proxy**, ends that connection itself: it completes the TCP handshake, decrypts TLS (Transport Layer Security, the encryption under HTTPS), and parses each request. Now it can do things an L4 balancer cannot: send `/api` requests to the API pool and `/static` to a file server pool, send the two API requests to different API servers, and retry a failed request elsewhere (safe only for requests that can be repeated without harm, and best kept within a retry budget). It can also keep a user on one backend that holds their session (**session affinity**, for example with a cookie the balancer sets), at some cost to balance.

The price is work. Every byte is decrypted, parsed and re-sent on a separate connection to the backend, which costs far more per byte than rewriting a header. That is why large sites put an L4 tier in front of a scaled-out L7 tier, as Katran's README describes.

**Animation: One client connection, requests spread by an L7 proxy**
1. The browser opens a single TCP + TLS connection, and it ends at the proxy. The backends never see this connection.
2. Request 1 is for /api/cart. The proxy picks API server 1 and sends it over a connection it already keeps open to that server (connection pooling).
3. Request 2 is for a static file, so a routing rule on the path sends it to a different pool entirely.
4. Request 3 is another API call on the same client connection. The balancing policy picks API server 2 this time.
5. Replies come back to the proxy, which sends them to the browser on its one connection.

**Why connection-level balancing fails for multiplexed protocols.** HTTP/2 and gRPC (Google's open-source RPC framework, which runs on HTTP/2) send many requests over one long-lived connection. An L4 balancer, or a Kubernetes Service, which *Containers and Kubernetes* shows balances connections and not requests, assigns each connection once. If a few clients send most of the traffic, the backends that got their connections do most of the work. gRPC's own [design document](https://github.com/grpc/grpc/blob/master/doc/load-balancing.md) states the goal the other way round: load balancing in gRPC "happens on a per-call basis, not a per-connection basis", even when all requests come from one client. Note its default policy is `pick_first`, which connects to one address; per-call spreading needs a policy such as `round_robin` or a proxy.

**Animation: Four long-lived connections over three backends (requests per second)**
1. Four clients send 500, 100, 100 and 50 requests per second, each over one connection. An L4 balancer deals the connections out: A gets clients 1 and 4, B gets 2, C gets 3.
2. An L7 proxy spreads the same 750 requests per second per request: 250 each. The total work is identical; only the split changed.

**Who is the client?** The backend's TCP connection now comes from the proxy, so its source address is the proxy's. Three common ways to pass the original address along:

- **X-Forwarded-For**, a de facto standard HTTP header listing the client and each proxy.
- **Forwarded** (RFC 7239), the standardized form: `Forwarded: for=192.0.2.60;proto=http;by=203.0.113.43`.
- The **PROXY protocol** (specified by HAProxy), for any TCP protocol, not just HTTP: the proxy sends one line before the payload, such as `PROXY TCP4 192.168.0.1 192.168.0.11 56324 443`, at most 107 characters in version 1, or a binary header in version 2.

> **warn:** RFC 7239 warns that the Forwarded header "cannot be relied upon to be correct", since any node on the way, including the client, can add or change it. A backend should trust only the entries appended by proxies it operates and ignore the rest, or a client can claim to be any address it likes.

**Quiz:** A gRPC service runs 10 backends behind an L4 balancer. Three client processes each open one HTTP/2 connection and send all calls over it. What load pattern do you expect?
A. Even load: the L4 balancer spreads each call across all 10 backends
B. Even load, because HTTP/2 opens a new connection for each call
C. At most 3 backends receive any calls, one per client connection
D. All calls go to one backend, because gRPC disables load balancing

*Answer:* C. At most 3 backends receive any calls, one per client connection. The L4 balancer sees three connections and assigns each to one backend, so at most three backends do all the work. Fixes: an L7 proxy that balances per call, or a client-side gRPC policy such as round_robin that connects to every backend.

**Quiz:** A backend behind your L7 proxy receives the header X-Forwarded-For: 10.1.2.3, 198.51.100.7, where your proxy appended 198.51.100.7. What should it log as the client address?
A. 10.1.2.3, the first entry
B. The proxy's address, from the TCP connection
C. Both, since either could be the real client
D. 198.51.100.7, the entry your own proxy added

*Answer:* D. 198.51.100.7, the entry your own proxy added. Your proxy appended the address it actually saw connect, 198.51.100.7. The earlier entry came from the client's own request and could be invented. Trust entries from your own proxies, counting from the right.

## Lesson 13: Choosing a backend: round robin, least requests and two choices

Three backends, A, B and C. The simplest policy, **round robin**, sends request 1 to A, 2 to B, 3 to C, 4 to A, and so on. If every request costs the same and every server is equally fast, that is perfect. Google's SRE book (chapter 20, "Load Balancing in the Datacenter") reports what happens when those assumptions fail: request costs that vary by 1,000 times or more, machines of different speeds, noisy neighbours and restarts. With round robin they saw a spread of up to 2x in CPU use between the least and most loaded backends.

The fix is to let the balancer look at load. Each policy below uses a little more information than the last.

- **Weighted round robin**: each backend appears in the rotation in proportion to a weight, such as its capacity. HAProxy's `roundrobin` and Envoy's round robin both work this way.
- **Least connections**: send to the backend with the fewest open connections, round-robin among ties. HAProxy's manual recommends its `leastconn` for very long sessions (LDAP, SQL) and says it is "not very well suited" to short-session protocols like HTTP, where connection counts say little about load.
- **Least outstanding requests**: count requests in flight, sent but not yet answered, per backend. A slow backend accumulates in-flight requests and stops being chosen.
- **Power of two choices** (P2C): pick two backends at random and send to the one with fewer requests in flight. Envoy's least-request balancer does this by default; its docs cite Mitzenmacher's result that this is nearly as good as scanning every backend. The balls-into-bins maths behind it is in lesson 9 of *Consistent hashing and hot-key mitigation*.

**A simulation.** To compare them, we simulated one balancer in front of 10 identical servers. Requests arrive at random (a Poisson process, the standard model for many independent users) at 800 per second; each server handles one request at a time, first come first served, taking 10 ms on average (exponentially distributed), so the servers are 80% busy. A sanity check: with random choice each server is an M/M/1 queue (random arrivals, random service times, one server), whose mean time in system is $1/(\mu - \lambda)$ = 1/(100 - 80) = 50 ms. The simulation gives 48.7 ms with this seed (50.1 averaged over three seeds). Queueing itself is taught in *Tail latency (p99, p99.9) and coordinated omission*.

```
import heapq, random

def simulate(policy, n=10, rate=100.0, lam=800.0, n_req=300_000, seed=1):
    rng = random.Random(seed)
    free_at, inflight, done = [0.0] * n, [0] * n, []
    t, rr, lat = 0.0, 0, []
    for i in range(n_req):
        t += rng.expovariate(lam)                      # Poisson arrivals
        while done and done[0][0] <= t:                # finished requests leave
            inflight[heapq.heappop(done)[1]] -= 1
        if policy == "random":
            s = rng.randrange(n)
        elif policy == "round robin":
            s, rr = rr, (rr + 1) % n
        elif policy == "least outstanding":
            m = min(inflight)
            s = rng.choice([k for k in range(n) if inflight[k] == m])
        else:                                          # power of two choices
            a, b = rng.sample(range(n), 2)
            s = a if inflight[a] <= inflight[b] else b
        free_at[s] = max(t, free_at[s]) + rng.expovariate(rate)  # FCFS
        inflight[s] += 1
        heapq.heappush(done, (free_at[s], s))
        if i > n_req // 10:
            lat.append(free_at[s] - t)
    lat.sort()
    return 1000 * sum(lat) / len(lat), 1000 * lat[int(0.99 * len(lat))]

for p in ("random", "round robin", "least outstanding", "p2c"):
    mean, p99 = simulate(p)
    print(f"{p:18s} mean {mean:5.1f} ms   p99 {p99:5.1f} ms")

# Output:
# random             mean  48.7 ms   p99 218.8 ms
# round robin        mean  29.2 ms   p99 137.1 ms
# least outstanding  mean  13.6 ms   p99  60.0 ms
# p2c                mean  20.9 ms   p99  78.9 ms
```
*The simulator, with its real output. lam is the arrival rate per second, rate the service rate of each server; latency counts waiting plus service.*

**Animation: 10 equal servers at 80% load: latency by policy (simulated)**
1. Mean latency. Round robin beats random because it never piles two consecutive requests on one server; it still cannot see which server is stuck on a long request.
2. p99 latency (99th percentile). Looking at in-flight counts cuts the tail from 219 ms to 60 ms. Two choices gets most of that gain while looking at only two servers.

**Unequal servers.** Now make 2 of the 10 servers half as fast (20 ms per request), for a total capacity of 900 per second, and send 720 per second, again 80% of capacity. Round robin and random give each server 72 per second, but a slow server can only do 50: it is offered 144% of its capacity, and its queue grows without limit for as long as the load lasts. Any load-blind policy with equal weights breaks this way.

Weights fix the overload: weighted round robin with weights 2 and 1 gives the slow servers 40 per second each (80% busy) and averaged 32.2 ms over three seeds. Load-aware policies need no weights at all: least outstanding averaged 15.5 ms and two choices 25.3 ms, because a slow server's in-flight count rises and steers traffic away.

**Animation: 8 fast + 2 slow servers at 80% of total capacity (simulated)**
1. Mean latency, averaged over three seeds. Plain round robin is missing on purpose: it offers the slow servers 144% of their capacity, so their queues never stop growing.

> **warn:** Least connections is not least load. One connection may carry one request per minute or thousands per second (lesson 12), and an idle keep-alive connection counts the same as a busy one. Count requests in flight when requests are short.

**Quiz:** Your backends run on two machine generations; the new ones are twice as fast. You use plain round robin and see the old machines' queues growing. Which change addresses the cause?
A. Use weighted round robin with weights proportional to capacity, or a policy that counts requests in flight
B. Switch to random selection to break up patterns
C. Increase the number of backends of the old generation only
D. Lower the DNS TTL so clients rotate faster

*Answer:* A. Use weighted round robin with weights proportional to capacity, or a policy that counts requests in flight. Round robin gives every backend the same share, which overloads the slower ones. Weights matched to capacity, or a load-aware policy that steers away from backends with many requests in flight, fix the shares. Random has the same equal shares as round robin.

**Quiz:** According to HAProxy's manual, where is leastconn the recommended algorithm?
A. Short HTTP requests behind a CDN
B. Static file serving with identical servers
C. Very long sessions such as LDAP or SQL connections
D. Any backend that uses TLS

*Answer:* C. Very long sessions such as LDAP or SQL connections. With long sessions, the number of open connections is a good proxy for load. With short HTTP requests connections come and go so fast that the count says little, which is why the manual calls leastconn not very well suited to them.

## Lesson 14: Many balancers, stale views: herding, sinkholes and subsetting

A supermarket announces "Aisle 7 is now open". Within a minute, aisle 7 has the longest queue. Mitzenmacher, Richa and Sitaraman use this picture in their survey of the power of two choices to explain **herding**: when many deciders act on the same out-of-date information, they all rush to whatever looked emptiest, and overload it before the information is updated.

Real balancers face this. In a large system there are many balancers or clients, each deciding with information that is either old (load reports refreshed every so often) or partial (each client sees only its own requests).

**Simulation with a stale board.** We reran the 10-server simulation from the last lesson, but each policy now sees in-flight counts from a "load board" refreshed every 100 ms (ten average service times), instead of live counts. Averaged over three seeds: random, which uses no information, stays at 50.1 ms. Least outstanding, which sends every request to the server that *looked* emptiest at the last refresh, jumps from 13.6 ms to 136.3 ms, worse than random. Two choices stays at 41.0 ms, still better than random.

The survey explains why: choosing the best of everything concentrates all arrivals on the few servers that looked best; choosing the better of two random servers spreads them. It even notes that with delayed information, best of two beats best of three, and as the delay grows without bound, even two choices does worse than random.

**Animation: Load info refreshed every 100 ms (simulated, 10 servers)**
1. With live counts, least outstanding is the best policy here (13.6 ms mean).
2. With a 100 ms old board, every request goes to the same few servers until the next refresh: 136.3 ms, almost three times worse than ignoring load altogether.
3. Two random candidates per request keep arrivals spread out even with stale data: 41.0 ms. This is why Envoy cites resistance to herding as a reason for P2C.

**Partial views and sinkholes.** Google's SRE book describes "Least-Loaded Round Robin": each client tracks its own requests in flight to each backend and round-robins among those with the fewest. Two lessons from it:

- **Each client sees only its own requests.** A backend that looks idle to one client may be swamped by others. In large services Google found the most loaded backend using twice the CPU of the least loaded, "about as poorly as Round Robin".
- **Fast errors look like spare capacity.** A broken backend that answers every request instantly with an error has few requests in flight, so least-loaded clients send it *more* traffic. The book calls this **sinkholing**, and the fix is to count recent errors as if they were active requests.

**Let the backends report.** What worked for Google was **weighted round robin driven by backend reports**: every response, including health check responses, carries the backend's recent query rate, error rate and utilization (typically CPU), and clients adjust each backend's weight periodically. Envoy offers this as client-side weighted round robin, with backends reporting through ORCA (Open Request Cost Aggregation), and computes each weight as below.

Worked example, with error penalty 1.0: backend X serves 200 queries per second at 50% utilization and no errors, weight $200/0.5 = 400$. Y serves 200 at 80%, weight 250. Z serves 200 at 40% but 50 of them are errors, weight $200 / (0.4 + 0.25) = 307.7$. X gets 41.8% of requests, Z 32.1%, Y 26.1%.

$$
w = \frac{\text{qps}}{\text{utilization} + \dfrac{\text{eps}}{\text{qps}} \times \text{error\_utilization\_penalty}}
$$
*Envoy client-side weighted round robin: qps and eps are the queries and errors per second the backend reported. Errors inflate the denominator, which is the sinkhole fix built in.*

**Subsetting.** With thousands of clients and thousands of backends, every client holding a connection to every backend costs memory and health-check traffic at both ends. The SRE book's answer is **subsetting**: each client connects to only 20 to 100 backends. Choosing subsets at random balances badly: with 300 clients, 300 backends and 30% subsets, the least loaded backend had 63% of the average number of connections and the most loaded 121%; with 10% subsets, 50% and 150%.

Google's **deterministic subsetting** groups clients into rounds. All clients in a round shuffle the backend list with the same seed and each takes a different slice of it, so each round uses every backend exactly once; each round uses a different seed, so a failed backend's load spreads over many others.

**Animation: 12 backends, 8 clients, subsets of 3: connections per backend**
1. Deterministic: clients 0 to 3 form round 0 and take the four slices of one shuffled list; clients 4 to 7 do the same with a different shuffle. Every backend ends up with exactly 2 clients.
2. Random subsets of the same size (one run of our script): backend 3 has 4 clients and three backends have only 1, a 4x spread from nothing but chance.

> **key:** Load-aware balancing is only as good as its information. With stale or partial views, prefer randomized choices (two choices) over always picking the apparent best, count errors as load, and when you can, have backends report their own load.

**Quiz:** A fleet of 50 balancers each refreshes backend load every 2 seconds and sends every request to the least loaded backend it knows of. Right after each refresh, one backend's latency spikes. What is happening, and what helps?
A. The backend has a memory leak; restart it
B. Herding: all balancers pick the same apparently idle backend until the next refresh; switch to two random choices
C. The refresh interval is too long for TCP; enable keep-alive
D. Not enough balancers; add 50 more with the same policy

*Answer:* B. Herding: all balancers pick the same apparently idle backend until the next refresh; switch to two random choices. Every balancer sees the same snapshot and chooses the same minimum, so the backend that looked idle gets a burst from all 50. Picking the better of two random backends spreads arrivals even when the snapshot is old. More balancers with the same policy make the herd bigger.

**Quiz:** A backend starts failing every request in 1 ms with a 503 error, while healthy backends take 50 ms per request. Under a least-requests policy that counts only in-flight requests, what happens?
A. It receives less traffic, because errors lower its weight automatically
B. Its traffic is unchanged, because the policy ignores response codes
C. It is removed at once, because 503 means unavailable
D. It receives more traffic, because it always appears to have few requests in flight

*Answer:* D. It receives more traffic, because it always appears to have few requests in flight. This is the SRE book's sinkholing: fast failures keep the in-flight count near zero, so the backend looks the least loaded and attracts traffic. Counting recent errors as active requests, or ejecting on errors (next lesson), fixes it.

## Lesson 15: Health checks, outlier detection and the panic threshold

A backend crashes at time 0. Until its balancer notices, every request routed to it fails. How long that takes is set by the health check configuration. HAProxy's defaults: a check every `inter` 2,000 ms; a server is marked down after `fall` 3 consecutive failed checks and back up after `rise` 2 consecutive successes.

The crash happens at a random moment between checks, so the first failed check comes 0 to 2 s later, and two more follow at 2 s intervals. The server is marked down 4 to 6 s after it crashed, 5 s on average, if each check fails quickly (a refused connection). If the backend instead stops answering, each check also has to time out first. At 1,000 requests per second spread over 4 backends, 250 per second go to the dead one: 1,000 to 1,500 failed requests before it is removed, unless the balancer retries them elsewhere.

**Animation: Active health checks with fall 3 and rise 2 (2 s interval)**
1. The backend crashes at t = 0. The balancer still believes it is up and keeps sending it a quarter of all requests, which now fail.
2. Checks at 1.2, 3.2 and 5.2 s fail. Only the third consecutive failure marks the server down, 5.2 s after the crash.
3. The backend restarts at t = 10. Checks at 11.2 and 13.2 s succeed; with rise 2 it is marked up at 13.2 s and traffic returns.

**What a check should test.** A TCP connect only proves the process is listening. An HTTP check against a status endpoint proves it can handle a request. Checks that also test the backend's dependencies (its database, say) catch more problems, but carry a trap: if a shared dependency fails, every backend fails its check at once and the balancer removes the whole pool. Kubernetes separates these questions into liveness (restart me) and readiness (send me traffic), taught in lesson 10 of *Containers and Kubernetes: namespaces, cgroups and scheduling*.

**Passive checks.** Active probes test a synthetic request every few seconds. **Outlier detection** watches the real responses instead. Envoy ejects a host after `consecutive_5xx` server errors in a row (default 5). At 250 requests per second per host, five failures arrive in about 20 ms, far faster than any probe interval. Envoy also scans every `interval` (default 10 s) for statistical outliers such as an unusually low success rate.

**Ejections back off.** Per Envoy's [outlier detection settings](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/outlier_detection.proto), an ejected host is out for `base_ejection_time` (default 30 s) multiplied by the number of times it has been ejected, up to `max_ejection_time` (default 300 s), and the count decays while it stays healthy. A host that keeps failing is tried less and less often. And `max_ejection_percent` (default 10%) limits how much of the cluster outlier detection may eject, so a bad deploy that makes every host return errors cannot eject them all.

**Animation: Envoy ejection time for repeat offenders (defaults)**
1. Ejection time is 30 s times the number of ejections, capped at 300 s from the 10th ejection on. A flapping host spends more and more of its time out of rotation.

**The panic threshold.** What if health checks say most hosts are down? Maybe they are; or maybe the checker itself is cut off, or a shared dependency failed and every deep check fails. If the balancer believed the checks, it would pour all traffic onto the few "healthy" hosts and likely take them down too: a cascade. Envoy guards against this with a **panic threshold**, default 50%: if fewer than half the hosts are healthy, it ignores health status and balances across all hosts (or, if configured, fails requests). With 10 hosts of which 4 pass checks, panic mode spreads traffic over all 10, so 60% of requests go to hosts marked unhealthy; without it, the 4 survivors would each carry 2.5 times their normal load.

**Animation: Load on each healthy host as hosts fail**
1. Trusting the checks, the survivors share all the traffic: 2x load at half the hosts, 5x at a fifth. Above the 50% threshold, the panic curve is the same.
2. Below the threshold, panic mode spreads traffic over every host again, so each "healthy" host is back to normal load, at the cost of some requests hitting hosts that may really be down.
3. A lower threshold trusts the checks further before panicking: at 0.3, the survivors reach about 3.3x load first. The threshold is a bet on whether mass failures are real.

> **key:** Active checks find dead hosts in seconds; passive outlier detection finds hosts that return errors in milliseconds. Both need limits (rise and fall counts, ejection caps, a panic threshold) so that a glitch in the checking cannot empty the pool.

**Quiz:** A backend checked every 5 s is marked down after 3 consecutive failures (fall 3), and checks fail instantly. What is the range of time from crash to removal?
A. 5 to 10 seconds
B. 15 to 20 seconds
C. 10 to 15 seconds
D. Exactly 15 seconds

*Answer:* C. 10 to 15 seconds. The first failing check comes 0 to 5 s after the crash, depending on where in the interval the crash fell; two more follow at 5 s spacing. So removal comes 10 to 15 s after the crash.

**Quiz:** A database outage makes all 20 backends fail their deep health checks. Envoy uses its default panic threshold. What happens to traffic?
A. Envoy ignores health status and balances across all 20 hosts
B. All traffic is rejected, because no host is healthy
C. Envoy sends all traffic to the last host that passed a check
D. Outlier detection ejects all 20 hosts

*Answer:* A. Envoy ignores health status and balances across all 20 hosts. With 0% of hosts healthy, well under the 50% threshold, Envoy enters panic mode and balances across all hosts (the default; failing traffic instead is configurable). Requests that do not need the database may still succeed. Outlier detection is capped by max_ejection_percent.

## Lesson 16: Draining, slow start and a whole-site failover drill

You deploy a new version and restart backend B. If you simply kill it, the requests it is working on fail, and the balancer keeps sending new ones until its health checks notice, 4 to 6 seconds with the defaults from lesson 15. Planned removals deserve better: tell the balancers first, let the work in progress finish, then stop.

Google's SRE book calls this the **lame duck** state: the task is still listening and can serve, but asks its clients to stop sending new requests. The shutdown sequence it describes: the scheduler sends SIGTERM; the task enters lame duck and its clients learn of it, typically within 1 or 2 round trips; requests already in progress run normally and drain to zero; after a configured interval the task exits or is killed. Its rule of thumb for that interval is 10 to 150 seconds, depending on the service.

**Animation: Restarting a backend without failing a request**
1. The scheduler sends SIGTERM. B does not exit; its signal handler switches it into lame duck state.
2. B tells its clients (or starts failing its readiness check). The balancer stops choosing B for new requests.
3. New requests go to the other backends. Requests already in progress on B keep running.
4. Once B has nothing in flight, or the drain interval runs out, it exits. No client saw an error.

**Coming back gently.** A freshly started backend is often slower than a warm one: empty caches, unloaded data, and on runtimes that optimize code as it runs, a slow first few minutes. The SRE book notes restarted tasks often need significantly more resources for a few minutes, and that some Google servers stay in lame duck after starting and prewarm until their performance is normal.

Balancers offer **slow start** for this. In HAProxy, `slowstart` makes a server's weight (and connection limit) grow linearly from almost nothing to 100% over the configured time; it applies only when a server returns after being seen as failed, not when HAProxy itself starts. [Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/slow_start) scales a new endpoint's weight during a slow start window by a time factor raised to $1/\text{aggression}$, with a floor of 10% of the weight.

**Animation: Envoy slow start: share of normal weight over the window**
1. Aggression 1, window 60 s: the weight grows linearly. It sits at the 10% floor for the first 6 s, reaches 50% at 30 s and full weight at 60 s.
2. Aggression 2: the exponent is 1/2, so the weight rises faster at first: 50% at 15 s, 71% at 30 s.
3. Aggression 0.5: the exponent is 2, so the endpoint stays lightly loaded for longer and ramps up late: 25% at 30 s.

**Drill: a whole site loses power.** Walk the layers from this course and ask what each one does.

1. **Anycast.** The site's routers stop announcing its prefixes (or their BGP sessions drop). Networks fall back to their next-best announcement, so users reach other sites with no DNS change once routing converges (lesson 7). Open connections to the dead site are lost.
2. **DNS.** If the authoritative servers hand out site-specific addresses, health checks must first notice the site is down, then cached answers expire over the TTL (lessons 4 and 5). Clients with several addresses and Happy Eyeballs move on quickly; others wait.
3. **The surviving sites** now carry the extra load. The SRE book stresses that a DNS balancer must check that the location it picks has capacity for the users it sends there. Plan each site so the others can absorb a loss.
4. **Inside each surviving site**, the L4 and L7 layers keep working as before, with more traffic; the balancing policies from lessons 13 and 14 decide whether that load spreads evenly.

**Animation: DNS-driven failover: share of users moved off a dead site (simplified)**
1. Fast checks (about 30 s to detect) and a 60 s TTL: nobody moves for 30 s, then caches expire evenly and everyone has moved by 90 s. Simplified: assumes every resolver honours the TTL.
2. Standard checks (about 90 s) and a 300 s TTL: the last users move after about 390 s, six and a half minutes of errors for some of them.
3. This slow tail is why large sites put anycast front ends in front of DNS steering: routing moves users without waiting for caches, and the L4 tier keeps connections stable inside each surviving site. DNS then rebalances load over the following minutes.

> **key:** The whole course in one line: DNS picks a region slowly and coarsely, anycast picks a site through routing, L4 pins each connection to a machine and survives balancer changes with consistent hashing, and L7 spreads each request with live load information. Draining, slow start and health-check limits make changes and failures boring.

**Quiz:** What is the right order of operations to take a backend out for maintenance without errors?
A. Stop the process, then remove it from the balancer, then wait for health checks
B. Remove it from new-request rotation (lame duck or readiness), let in-flight requests finish, then stop it
C. Lower the DNS TTL, then stop the process immediately
D. Stop the process and rely on client retries

*Answer:* B. Remove it from new-request rotation (lame duck or readiness), let in-flight requests finish, then stop it. Stopping first fails in-flight requests and keeps new ones arriving until checks notice. Draining first, as in the SRE book's lame duck sequence, lets the balancer stop sending work while existing requests complete.

**Quiz:** A backend recovers after a crash and immediately receives its full share of traffic. Its latency is very high for two minutes, then normal. Which feature addresses this?
A. A lower panic threshold
B. A shorter health check interval
C. Consistent hashing on the L4 tier
D. Slow start, ramping its weight up over a window

*Answer:* D. Slow start, ramping its weight up over a window. The backend is healthy but cold (caches, code warm-up), so its full share overwhelms it at first. Slow start in HAProxy or Envoy raises its weight gradually so it can warm up under partial load.

## Sources

- [RFC 1034: Domain names, concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2308: Negative caching of DNS queries](https://www.rfc-editor.org/rfc/rfc2308)
- [RFC 8767: Serving stale data to improve DNS resiliency](https://www.rfc-editor.org/rfc/rfc8767)
- [RFC 1794: DNS support for load balancing](https://www.rfc-editor.org/rfc/rfc1794)
- [RFC 8305: Happy Eyeballs version 2](https://www.rfc-editor.org/rfc/rfc8305)
- [RFC 7871: Client Subnet in DNS queries](https://www.rfc-editor.org/rfc/rfc7871)
- [RFC 4786: Operation of anycast services](https://www.rfc-editor.org/rfc/rfc4786)
- [RFC 7094: Architectural considerations of IP anycast](https://www.rfc-editor.org/rfc/rfc7094)
- [RFC 4271: BGP-4 (route selection)](https://www.rfc-editor.org/rfc/rfc4271)
- [RFC 2992: Analysis of an equal-cost multi-path algorithm](https://www.rfc-editor.org/rfc/rfc2992)
- [RFC 7239: Forwarded HTTP extension](https://www.rfc-editor.org/rfc/rfc7239)
- [Eisenbud et al.: Maglev, a fast and reliable software network load balancer (NSDI 2016)](https://www.usenix.org/system/files/conference/nsdi16/nsdi16-paper-eisenbud.pdf)
- [Google SRE book, chapter 19: Load balancing at the frontend](https://sre.google/sre-book/load-balancing-frontend/)
- [Google SRE book, chapter 20: Load balancing in the datacenter](https://sre.google/sre-book/load-balancing-datacenter/)
- [Katran README (Facebook L4 load balancer)](https://github.com/facebookincubator/katran)
- [Linux Virtual Server: how virtual server works (NAT, tunneling, direct routing)](http://www.linuxvirtualserver.org/how.html)
- [HAProxy 3.0 configuration manual](https://www.haproxy.org/download/3.0/doc/configuration.txt)
- [HAProxy PROXY protocol specification](https://www.haproxy.org/download/3.0/doc/proxy-protocol.txt)
- [Envoy docs: supported load balancers](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers)
- [Envoy docs: outlier detection](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier)
- [Envoy docs: panic threshold](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/panic_threshold)
- [Mitzenmacher, Richa, Sitaraman: The power of two random choices, a survey](https://www.eecs.harvard.edu/~michaelm/postscripts/handbook2001.pdf)
- [Amazon Route 53: how health checks determine endpoint health](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html)
