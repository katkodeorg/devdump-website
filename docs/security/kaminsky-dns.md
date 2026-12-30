# Kaminsky DNS cache poisoning

A recursive DNS resolver trusted any reply that matched a 16-bit query ID. Dan Kaminsky showed how to win that guessing game in seconds and take over a whole domain in a resolver's cache, which led to a coordinated patch across almost every DNS vendor.

## Affected

Recursive (caching) DNS resolvers and stub resolvers from most vendors, including BIND 8 and 9 before 9.5.0-P1, 9.4.2-P1 and 9.3.5-P1 and Microsoft DNS in Windows 2000, XP and Server 2003 (NVD).

## Story

DNS turns names into IP addresses. Your computer asks a nearby recursive resolver, usually run by your ISP or employer, which walks the chain of root, top-level-domain and domain servers on your behalf and caches each answer for the time the record allows (its TTL). Cache poisoning, getting a resolver to store a forged answer, was an old idea. The defence was that a forged reply had to match a random 16-bit query ID, and a failed attempt left the real answer cached for its TTL, so an attacker got few tries.

In early 2008 security researcher Dan Kaminsky, then at IOActive, was experimenting with DNS races for a different purpose and found a way around both limits. In a Wired interview they said they mailed Paul Vixie of the Internet Systems Consortium (ISC) on 20 February 2008, and on 31 March 16 people from DNS vendors and operators met at Microsoft's headquarters to plan a fix in secret.

On 8 July 2008 CERT/CC published VU#800113 and vendors released patches on the same day. Kaminsky asked researchers not to speculate until a Black Hat talk the next month, but on 21 July, thirteen days later, a security firm's blog post briefly exposed the details. Kaminsky's comment: "We got 13 days of a patch being out without the bug being public."

The fix was a stopgap that bought randomness rather than closing the design gap, and CERT/CC said so: only protocol changes such as DNSSEC can fully prevent cache poisoning.

## How it worked

A resolver accepts a reply as genuine when it arrives on the UDP port the query left from, repeats the same question, carries the same query ID, and its extra records stay within the domain being asked about (the bailiwick rule). Everything an off-path attacker cannot see has to be guessed, and in 2008 many resolvers sent every query from one fixed source port, sometimes 53 itself. That left only the 16-bit ID: 65,536 values, about 32,768 tries on average (RFC 5452).

The classic attack poisons one record and has two limits. The attacker gets one race per name, and if the real server wins, the genuine answer is cached for its TTL and there is nothing to race again until it expires.

Kaminsky's insight, in their Black Hat slides, removed both limits:

- **Ask for names that do not exist.** Each random subdomain of the target domain is not in the cache, so every query starts a fresh race. The TTL only stops repeated races for the same name.
- **Forge a referral, not an answer.** Instead of an A record for the random name, the forged reply says, in effect, "I don't know, ask this name server for the domain, and here is its address". That is an ordinary in-bailiwick delegation, so it passes the checks. If one forgery matches the ID, the resolver now sends all queries for the whole domain to the attacker's server.

The unixwiz.net guide reports that success commonly took about 10 seconds. The weakness, NVD's CWE-331 (insufficient entropy), was in how little the attacker had to guess, not in a single line of code.

## Timeline

- 2008-02-20: Dan Kaminsky emails Paul Vixie of ISC about the attack, which they had found while experimenting with DNS races (Wired interview).
- 2008-03-31: Sixteen people from DNS vendors and operators meet at Microsoft's headquarters to coordinate a fix in secret.
- 2008-07-08: CERT/CC publishes VU#800113 and Kaminsky announces a multi-vendor patch, released by the DNS vendors on a single day.
- 2008-07-21: Details leak in a security firm's blog post, quickly removed but reposted, thirteen days after the patches (Wired).
- 2008-08: Kaminsky presents the attack at the Black Hat conference; the slides explain the random-name races and the forged referral.
- 2009-01: RFC 5452 makes unpredictable source ports and query IDs a requirement for resolvers.

## Impact

Any resolver that was not patched could be made to hand out forged addresses for a whole domain to every client it served, which meant web traffic, email and anything else that relies on names could be redirected. CERT/CC noted that restricting recursion to trusted clients limits exposure but still leaves a resolver open to attackers on those clients, and the unixwiz guide adds that a resolver need not be visible from the Internet: getting a user to load a web page can trigger the lookups.

The unixwiz guide pointed out a second-order risk: certificate authorities that validate a domain by sending email could themselves be fooled by a poisoned resolver, so TLS was only a partial defence.

## Fix

The patch everyone shipped was **per-query source-port randomisation**, an idea CERT/CC credits to Daniel J. Bernstein, whose djbdns randomised both the ID and the port from the start (unixwiz). CERT/CC says it adds roughly 16 bits of randomness on top of the query ID. RFC 5452 then made it a requirement: use an unpredictable source port from as large a range as practical, different ports for simultaneous queries, and the full 0 to 65535 range for the ID.

CERT/CC's other advice: restrict recursion to trusted clients, filter spoofed source addresses at the network edge (BCP 38), and check NAT and firewalls, because port address translation can rewrite randomised ports back into predictable ones. CERT/CC stressed that randomness only lowers the odds by several orders of magnitude; without protocol changes such as DNSSEC, which signs DNS data, cache poisoning cannot be completely prevented.

## Detection

Patching status was easy to test from outside: Kaminsky published an online checker, and the Wired interview describes operators testing their name servers against it. A resolver that sends every query from the same source port is the tell-tale sign.

Attacks themselves are noisy. RFC 5452 notes that a flood of forged replies shows up as an unexpected incoming stream of packets, and that many responses failing the matching rules are themselves a signal: a resolver that sees this MAY abandon the UDP query and retry over TCP, which third parties cannot easily forge. Large numbers of lookups for random, nonexistent names under one domain are another pattern worth alerting on.

## Lessons

- Count the bits an attacker has to guess. A 16-bit secret checked at network speed is not a secret.
- Rate limits on retries, such as a TTL, are not a security boundary when the attacker can choose a different key for every try.
- Trust is transitive: a forged referral poisons a whole domain, so validate what a reply delegates, not just what it answers.
- Middleboxes can undo your security: NAT that rewrites random ports back to sequential ones quietly removes the fix.
- Randomness buys time; cryptographic authentication such as DNSSEC closes the class of bug.
- Coordinated, same-day multi-vendor patching works, and it works better when the details stay quiet for a while.

## Sources

- [CERT/CC VU#800113: Multiple DNS implementations vulnerable to cache poisoning](https://www.kb.cert.org/vuls/id/800113)
- [NVD: CVE-2008-1447](https://nvd.nist.gov/vuln/detail/CVE-2008-1447)
- [Dan Kaminsky, Black Ops 2008: It's the End of the Cache As We Know It (Black Hat Japan keynote edition slides)](https://www.blackhat.com/presentations/bh-jp-08/bh-jp-08-Kaminsky/BlackHat-Japan-08-Kaminsky-DNS08-BlackOps.pdf)
- [RFC 5452: Measures for Making DNS More Resilient against Forged Answers](https://datatracker.ietf.org/doc/html/rfc5452)
- [Steve Friedl, An Illustrated Guide to the Kaminsky DNS Vulnerability (archived)](https://web.archive.org/web/20241229184615/http://unixwiz.net/techtips/iguide-kaminsky-dns-vuln.html)
- [Wired (2008): interview with Dan Kaminsky on finding the DNS flaw](https://www.wired.com/2008/07/kaminsky-on-how/)
