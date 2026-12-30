# HTTP/2 Rapid Reset DDoS

Attackers opened HTTP/2 requests and cancelled each one immediately, so servers did the work of every request while the concurrent-stream limit never filled. Peaks reached 398 million rps at Google, and 201 million at Cloudflare from about 20,000 machines.

## Affected

Most HTTP/2 server and proxy implementations: web servers, load balancers, CDNs and language runtimes that accept HTTP/2 from clients, until they added limits on stream churn in October 2023.

## Story

HTTP/2 lets a client run many requests at once over one TCP connection, as independent **streams**, and lets either side cancel a stream at any time with a `RST_STREAM` frame. Both features exist for good reasons: browsers fetch many resources in parallel and abandon them when a user navigates away.

In late August 2023, Google, Cloudflare and AWS each saw a new kind of HTTP flood that used those features together. Google mitigated an attack peaking above 398 million requests per second; it noted the two-minute attack generated more requests than Wikipedia's total article views for the whole of September 2023. Cloudflare's peak exceeded 201 million requests per second, about three times its previous record, from a botnet it estimated at roughly 20,000 machines. AWS saw over 155 million requests per second against CloudFront on 28 and 29 August.

The three companies coordinated a disclosure with server and software vendors through an existing industry group. Google reserved CVE-2023-44487 to track fixes across implementations, and the details went public on 10 October 2023, along with patches from many vendors. CISA's alert that day noted exploitation in the wild from August through October 2023, and it added the CVE to its Known Exploited Vulnerabilities catalog the same day.

## How it worked

An HTTP/2 server advertises `SETTINGS_MAX_CONCURRENT_STREAMS`, the number of requests a client may have open at once, often 100. That limit was the main guard against one connection generating unbounded work. Google explains the flaw: a client can cancel a stream unilaterally with `RST_STREAM`, and the cancelled stream immediately stops counting toward the limit.

So the attacker sends a request and its cancellation back to back, over and over, on the same connection. As Google puts it, "the attacker never exceeds the limit on the number of concurrent open streams", and the number of requests in flight is "no longer dependent on the round-trip time, but only on the available network bandwidth." Cloudflare's packet trace shows a client sending 525 requests in one packet to a server advertising a limit of 100, with no limit violation detected.

The server pays for each request anyway: allocating stream state, decompressing headers, routing the URL, and, in a reverse proxy, often forwarding it to a backend before the reset is processed. The client pays almost nothing, and receives no responses, which saves it bandwidth too. That **cost asymmetry**, not a coding error, is the vulnerability: it is a protocol-level resource exhaustion (CWE-400), which is why one CVE covered dozens of independent implementations.

Google also saw variants: opening a batch of streams, waiting, then resetting them all, and simply opening more streams than the server allowed.

## Timeline

- 2023-08: Google mitigates a series of Rapid Reset attacks peaking above 398 million rps, about 7.5 times its previous record of 46 million rps.
- 2023-08-28: AWS detects a spike in HTTP/2 requests to CloudFront peaking above 155 million rps, and mitigates over a dozen such events over two days.
- 2023-08: From late August Cloudflare mitigates attacks peaking above 201 million rps; some data centres briefly return 502 errors to clients.
- 2023-10-10: Coordinated public disclosure by Google, Cloudflare and AWS; CVE-2023-44487 published; nginx and other vendors ship fixes.
- 2023-10-10: CISA issues an alert noting exploitation from August through October 2023 and adds the CVE to its Known Exploited Vulnerabilities catalog.

## Impact

These were the largest application-layer (Layer 7) DDoS attacks reported at the time. Google said its attacks were stopped at the network edge and caused no outages. Cloudflare said the volume overloaded some components, so a small number of customers saw intermittent 4xx and 5xx errors; its internal dashboards showed about 1% of requests affected during the initial wave. Cloudflare also counted more than 1,100 other attacks with over 10 million rps after late August.

The broader impact was on everyone else. The weakness was in how implementations applied the protocol, so any HTTP/2 endpoint without churn limits could be overwhelmed by a modest botnet. Cloudflare stressed the size of the botnet, about 20,000 machines, which is small by its standards: the protocol, not the botnet, was doing the amplifying.

## Fix

Patch every HTTP/2 implementation you expose: web servers, reverse proxies, load balancers and language runtimes, which vendors updated around 10 October 2023. CISA pointed to vendor patches and configuration changes. Fixes generally add accounting for stream churn rather than only open streams, as in nginx's per-iteration limit on new streams and cap on refused streams.

Google's guidance for implementers: blocking individual requests is not enough, so close the whole connection when abuse is detected, using a GOAWAY that stops new streams immediately rather than the slow two-step graceful close. Close connections that exceed the concurrent stream limit, to defeat the non-cancelling variant. Large CDNs and cloud load balancers absorbed these attacks at their edge; Google recommended its customers patch and put services behind its load balancer and Cloud Armor.

## Detection

Rapid Reset looks like a large HTTP request flood, but with a distinct shape per connection. Google suggests tracking connection statistics: for example, a connection with more than 100 requests of which more than half were cancelled is a candidate for mitigation. Useful signals are a high ratio of `RST_STREAM` to completed requests, many streams created per connection per second, and request rates far above what the number of client IPs would suggest.

Cancelling is legitimate, so thresholds need care: browsers cancel when users navigate away, and long-polling clients cancel on timeouts. Patched servers log events like nginx's "client sent too many streams at once", and AWS notes that the target still parses and logs each request, so request logs and proxy metrics show the spike even when no response was sent.

## Lessons

- A concurrency limit that only counts work in progress can be bypassed by work that is started and abandoned. Rate-limit creation, not just occupancy.
- Look for cost asymmetry in every protocol feature: what does a cheap message from the client make the server do?
- When abuse is detected on a multiplexed connection, close the connection; refusing single requests lets the attacker keep going.
- Protocol-level weaknesses need coordinated, multi-vendor fixes. Know which HTTP/2 stacks you run, including inside appliances and runtimes.
- Put capacity and DDoS mitigation in front of public services; the providers that absorbed these attacks did so at the edge.

## Sources

- [Google Cloud: How it works, the novel HTTP/2 Rapid Reset DDoS attack](https://cloud.google.com/blog/products/identity-security/how-it-works-the-novel-http2-rapid-reset-ddos-attack)
- [Google Cloud: Google mitigated the largest DDoS attack to date, peaking above 398 million rps](https://cloud.google.com/blog/products/identity-security/google-cloud-mitigated-largest-ddos-attack-peaking-above-398-million-rps)
- [Cloudflare: HTTP/2 Rapid Reset, deconstructing the record-breaking attack](https://blog.cloudflare.com/technical-breakdown-http2-rapid-reset-ddos-attack/)
- [Cloudflare: HTTP/2 zero-day vulnerability results in record-breaking DDoS attacks](https://blog.cloudflare.com/zero-day-rapid-reset-http2-record-breaking-ddos-attack/)
- [AWS Security Blog: How AWS protects customers from DDoS events](https://aws.amazon.com/blogs/security/how-aws-protects-customers-from-ddos-events/)
- [CISA: HTTP/2 Rapid Reset vulnerability, CVE-2023-44487](https://www.cisa.gov/news-events/alerts/2023/10/10/http2-rapid-reset-vulnerability-cve-2023-44487)
- [NVD: CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487)
- [nginx commit 6ceef19: HTTP/2 per-iteration stream handling limit](https://github.com/nginx/nginx/commit/6ceef192e7af1c507826ac38a2d43f08bf265fb9)
