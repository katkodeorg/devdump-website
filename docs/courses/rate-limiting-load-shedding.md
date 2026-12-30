# Rate limiting, backpressure and load shedding

Why overloaded services serve almost nothing, and the tools that keep goodput up: rate-limit algorithms, distributed limits, backpressure, CoDel, priority shedding and adaptive concurrency limits.

Storage, I/O and distributed · Core · 12 lessons · about 160 minutes · https://devdump.katkode.com/courses/rate-limiting-load-shedding

Why it matters: Overloaded services fail all at once unless they limit, queue and shed load on purpose; token buckets and adaptive limits are how.

Prerequisites: [Tail latency (p99, p99.9) and coordinated omission](https://devdump.katkode.com/courses/tail-latency-coordinated-omission.md)

## What you will learn

- Explain why goodput collapses past capacity while throughput stays flat, and why refusing early fixes it
- Compare fixed windows, sliding logs, sliding counters, token buckets and GCRA, and trace GCRA by hand
- Choose what to limit (per key, by cost or by concurrency) and at which layer, then combine the layers in one service and judge it by goodput
- Design a rate limiter across many servers: split, central or hybrid, atomic updates, fail open or closed
- Choose between 429 and 503, send Retry-After and RateLimit fields, and keep refusals cheap
- Size a bounded queue from a latency budget and explain backpressure, CoDel and LIFO under overload
- Shed load by priority and compute adaptive concurrency limits with AIMD and Envoy's gradient rule
- Explain consistent shedding across a service graph (DAGOR) and credit-based control (Breakwater)

## Lesson 1: Why an overloaded server serves almost nothing

A tiny example. A server takes 100 ms per request and handles one at a time, so it can do 10 requests a second. Clients give up if they have no answer after 320 ms. Now requests arrive every 50 ms, twice what the server can do.

The first five requests are answered in 100, 150, 200, 250 and 300 ms. The sixth waits behind them and takes 350 ms: its client has already left. From then on every request waits longer than the one before, and the server spends all its time on answers nobody will read.

**Animation: Twice the load a server can handle, 800 ms**
1. Serve everything in arrival order. r0 to r4 finish inside 320 ms (green). From r5 on, each answer comes after its client gave up (red), and the backlog keeps growing.
2. Same arrivals, but the server refuses a request when two are already waiting. r5, r7, r9, r11, r13 and r15 get a fast no; every request it accepts is answered in at most 300 ms.

Two words make this precise. **Throughput** is how many requests a server handles per second. **Goodput** is the part of that throughput that was useful: answered without error and fast enough that the caller still wanted it. Amazon's Builders' Library article [Using load shedding to avoid overload](https://builder.aws.com/content/3Eun1EEyX6p2e3VYNyRLSJzLuMV/using-load-shedding-to-avoid-overload) defines goodput as "the subset of the throughput that is handled without errors and with low enough latency for the client to make use of the response" and adds that when the median latency equals the client timeout, half the requests time out: a latency problem has become an availability problem.

In the first scene the server's throughput never dropped. Its goodput went to zero.

Recall from *Tail latency (p99, p99.9) and coordinated omission* that queueing delay grows like $1/(1-\rho)$ as utilization $\rho$ approaches 1. Above 1 there is no steady state at all: the queue grows by the excess every second, without limit. With 10% excess at 100 requests a second and 10 ms per request, the queue gains 10 requests, or 0.1 s of waiting, every second. About 10 s later every request waits more than a 1 s timeout.

To see the whole curve we simulate one server (Poisson arrivals, exponential service times averaging 10 ms, so capacity is 100 requests a second, clients giving up after 1 s) for 120 s at each load, under three policies:

- **serve-all**: an unbounded first-in, first-out (FIFO) queue, everything served.
- **deadline**: before starting a request, drop it for free if it has already waited longer than 1 s.
- **bounded**: refuse a request on arrival if 20 are already waiting; each refusal costs 0.5 ms of the server's time.

**Animation: Simulated goodput (requests/s within 1 s) vs offered load**
1. serve-all: fine up to capacity, then goodput collapses to a few requests a second. At 1.1x the queue needs about 10 s to pass the timeout, after which every answer is late.
2. deadline: dropping requests that already waited 1 s saves wasted work, but the queue still sits near 1 s, so many accepted requests finish just too late. Goodput falls as load rises.
3. bounded: refusing at the door keeps every accepted request fast. Goodput stays near capacity; it slips at 3x only because each of about 207 refusals a second costs 0.5 ms.

That last detail matters: a refusal is not free. Google's SRE book (chapter *Handling Overload*) warns that for cheap requests, rejecting can cost almost as much as serving, because protocol handling dominates. At some load even a server that only says no runs out of CPU, which is why later lessons push rejection as early and as cheaply as possible, ideally into the client.

The rest of this course is the toolbox, in roughly the order a request meets it:

1. **Rate limiting**: cap how fast each caller may send (lessons 2 to 6).
2. **Backpressure**: when a consumer is slower than its producer, make the producer slow down instead of buffering without bound (lesson 7).
3. **Queue discipline**: decide which waiting request to serve or drop (lesson 8).
4. **Load shedding**: refuse work the server cannot finish in time, preferring to refuse the least important (lessons 9 to 11).

Lesson 12 combines them in a simulated service.

> **key:** Overload does not degrade gracefully by itself. Without a limit, a server past capacity keeps its throughput but loses its goodput, because it spends its time on requests whose callers have given up. Protection means saying no early to some requests so the rest finish in time.

> **warn:** Autoscaling is not a substitute. New capacity takes minutes to arrive; the queue in this lesson passed a 1 s timeout in about 10 s. Shedding protects the server while scaling catches up.

**Predict:** In the simulation, the serve-all server at 1.1x load had goodput 10.4 requests a second over 120 s. If we ran it for 1,200 s instead, would the average goodput be higher, lower or the same?

*Answer:* **Lower.** Goodput was only nonzero during the first ten seconds or so, before the backlog passed the 1 s timeout. After that, every answer was late. A longer run spreads those few good seconds over more time, so the average drops toward zero. The system does not recover while the overload lasts.

**Quiz:** A service runs at 105% of its capacity for an hour with no limits. Its CPU graph shows 100% the whole time, and its request-count graph is flat. Which metric best reveals the outage?
A. CPU utilization
B. Requests answered within the caller's timeout per second (goodput)
C. Requests handled per second
D. Number of worker threads

*Answer:* B. Requests answered within the caller's timeout per second (goodput). CPU and throughput look healthy because the server is busy the whole time. The work is wasted: answers arrive after callers gave up. Only a goodput-style metric, success within the deadline as seen by the caller, shows the collapse.

**Quiz:** Why did the deadline policy, which drops requests that already waited over 1 s, still lose most of its goodput at 3x load?
A. Dropping requests costs more CPU than serving them
B. Requests are served in the wrong order
C. It rejects requests that would have succeeded
D. The queue stays nearly 1 s long, so many requests that pass the check finish after their client's deadline

*Answer:* D. The queue stays nearly 1 s long, so many requests that pass the check finish after their client's deadline. The check only removes requests already past the deadline. The queue settles just under 1 s of waiting, so a request that starts at 0.98 s of waiting and takes 30 ms finishes late. Keeping the queue short at the door, as the bounded policy does, keeps every accepted request well inside the deadline.

## Lesson 2: Counting requests: fixed windows, sliding logs, sliding counters

A **rate limit** caps how many requests one caller may make per unit of time: "5 requests per 10 seconds per API key". The **key** is what the limit counts by: a user id, an API key, an IP address, or a whole endpoint. An IP address is a weak key on its own: carrier-grade NAT and corporate proxies put many users behind one IPv4 address, while one IPv6 client usually controls a whole block of addresses, so login limits are usually keyed by account as well. The limiter must decide, for each request, whether this key is over its limit right now. There are four classic ways to count. This lesson covers the three that count requests in a window; lesson 3 covers the bucket family.

The simplest is the **fixed window**: cut time into windows of 10 s (0 to 10, 10 to 20, ...), keep one counter per key per window, and refuse once the counter reaches the limit. It needs one number per key and is trivial to implement with an atomic increment.

Its flaw is the boundary. A caller can send 5 requests at 9.0 to 9.8 s and 5 more at 10.0 to 10.8 s. Each window sees only 5, so all 10 pass, in under 2 seconds. In the worst case a fixed window admits twice the limit inside one window-length span.

The **sliding log** fixes that exactly: store the timestamp of every admitted request, and on each new request drop timestamps older than 10 s and count the rest. It never admits more than 5 in any 10 s span. The cost is memory and work proportional to the limit: a limit of 10,000 per hour means storing up to 10,000 timestamps per key.

The **sliding window counter** approximates the log with two numbers. It keeps the fixed-window counts for the current and previous window and assumes the previous window's requests were spread evenly:

$$
\text{estimate} = \text{prev} \times \frac{W - \text{elapsed}}{W} + \text{curr}
$$
*W is the window length and elapsed is the time since the current window began. A request is admitted if estimate + 1 is at most the limit.*

Cloudflare described this method in [How we built rate limiting capable of scaling to millions of domains](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/). Their example: limit 50 per minute, 42 requests in the previous minute, 18 so far in a minute that began 15 s ago. The estimate is $42 \times 45/60 + 18 = 49.5$. By the rule above, estimate plus 1 is 50.5, over the limit, so the next request is refused; about 0.7 s later the previous minute weighs less and requests get through again. They chose it because it needs only an increment and a read per request on their memcached store.

Now run all three on the same 14 requests with a limit of 5 per 10 s. Rejected requests do not count toward the limit.

**Animation: Three counters, limit 5 per 10 s**
1. Green means the same decision an exact count over the last 10 s would make; red means a different one. Five requests just before the 10 s boundary: every method admits them.
2. Five more right after the boundary. The fixed window starts a fresh count and admits all of them: 10 requests in 1.8 s. The log and the sliding counter (estimate 5.0 to 4.6) refuse.
3. Later requests. The log admits again at 19.5 s, once 9.0 to 9.4 s age out; the fixed window still refuses. The sliding counter admits at 12, 14 and 16 s: it assumed the earlier 5 were spread out, not bunched at the end.

So each method errs differently. The fixed window lets bursts through at boundaries. The sliding counter is right on average but can over-admit or under-admit when traffic within a window is uneven. Cloudflare measured its error on 400 million requests from 270,000 sources: 0.003% of requests were wrongly allowed or limited, and the estimate differed from the true rate by 6% on average. No source below the threshold was limited; the 3 sources allowed through by mistake were less than 15% over it.

```
import time

class SlidingWindowCounter:
    def __init__(self, limit, window):
        self.limit, self.window = limit, window
        self.counts = {}  # maps (key, window index) to a count

    def allow(self, key, now=None):
        now = time.time() if now is None else now
        w = int(now // self.window)
        prev = self.counts.get((key, w - 1), 0)
        curr = self.counts.get((key, w), 0)
        elapsed = now - w * self.window
        est = prev * (self.window - elapsed) / self.window + curr
        if est + 1 > self.limit:
            return False
        self.counts[(key, w)] = curr + 1  # old windows should expire (TTL)
        return True
```
*A sliding window counter for one process. In a shared store each count is one key with an expiry, incremented atomically (lesson 5).*

> **key:** Fixed window: cheapest, but up to 2x the limit across a boundary. Sliding log: exact, memory grows with the limit. Sliding counter: two numbers per key, small average error. Pick by how much a boundary burst would hurt and how much state you can afford per key.

**Quiz:** A login endpoint allows 10 attempts per minute per IP using a fixed window. What is the most attempts an attacker can make within any 60-second span?
A. 20
B. 10
C. 11
D. Unlimited

*Answer:* A. 20. Ten at the end of one window and ten at the start of the next both pass, so 20 attempts fit inside a span shorter than a minute. A sliding log or sliding counter, or a token bucket with small capacity, closes that gap. For logins, key by account too.

**Quiz:** Your limit is 1,000 requests per hour per key and you have 5 million active keys. Why might you avoid a sliding log?
A. It is less accurate than a fixed window
B. It cannot be implemented in Redis
C. It may store up to 1,000 timestamps per key, billions in total
D. It admits bursts at window boundaries

*Answer:* C. It may store up to 1,000 timestamps per key, billions in total. The log is exact but stores one timestamp per admitted request in the window. At 1,000 per key across 5 million keys that is up to 5 billion entries. The sliding counter keeps two integers per key instead.

## Lesson 3: Buckets on the server: token bucket, leaky bucket and GCRA

A **token bucket** holds up to $b$ tokens and refills at $r$ tokens per second; each request takes one token, and a request that finds the bucket empty waits or is refused (*Calling LLM APIs at scale: concurrency, rate limits, retries, caching* builds one on the client). For example, with 3 tokens and a refill of 1 per second, a burst of 4 requests at t = 0 lets 3 through and refuses the 4th; at t = 1 one token is back, so one more request passes. A **leaky bucket** has the same two parameters. Used as a meter it is the same test: a level drains at rate $r$, each request adds 1, and a request that would push it past $b$ is over the limit. Used as a queue, it holds requests and releases them at a fixed pace. Here we look at the server side: how the bucket is enforced, and a formulation with one number of state per key.

Servers usually express the bucket as a rate and a **burst**. nginx's [limit_req](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) module says it uses the "leaky bucket" method. With `rate=1r/s burst=5`, excess requests are delayed so they leave at 1 per second, and once more than 5 are waiting, further requests are rejected. Adding `nodelay` serves the burst at once instead of spacing it out. One default surprises people: `limit_req_status` is 503, not 429, unless you change it.

A token bucket needs two numbers per key: the token count and the time of the last refill. The **generic cell rate algorithm** (GCRA) needs one. It was defined for policing traffic in ATM networks ([ITU-T I.371](https://www.itu.int/rec/T-REC-I.371)), where fixed-size packets are called cells, hence the name. It is used by [redis-cell](https://github.com/brandur/redis-cell), a Redis module whose source we follow. Define the **emission interval** $T$, the spacing between requests at exactly the allowed rate (1 per second gives $T$ = 1 s), and the **delay variation tolerance** $\tau = T \times (\text{burst} + 1)$, how far ahead of that even schedule a caller may run. The state per key is the **theoretical arrival time** (TAT): when the next request would be due if the caller had sent at exactly the allowed rate.

$$
\text{new\_tat} = \max(\text{tat}, \text{now}) + T, \qquad \text{allow iff } \text{now} \ge \text{new\_tat} - \tau
$$
*If allowed, store new_tat. If refused, the caller can retry after new_tat minus tau minus now seconds.*

**Animation: GCRA: 1 request per second, burst 2 (tau = 3 s)**
1. First request at t = 0. No stored TAT, so tat = now = 0. new_tat = 1, allow_at = 1 - 3 = -2. Allowed; store 1.
2. Second and third requests, still at t = 0. TAT is in the future, so it advances from TAT, not from now: 2, then 3. allow_at reaches 0, still not after now. Allowed.
3. Fourth request at t = 0: new_tat = 4, allow_at = 1, which is after now. Refused, retry after 1.0 s. Burst 2 means burst + 1 = 3 requests at once.
4. At t = 1.5: tat is still 3 (refusals store nothing). new_tat = 4, allow_at = 1 <= 1.5. Allowed; store 4.
5. At t = 1.6: new_tat = 5, allow_at = 2, so wait 0.4 s. At t = 5.0 TAT (4) is in the past, so new_tat restarts from now: 6. Allowed.

Run the same seven requests through a token bucket with refill 1 per second and capacity 3, and every decision matches: allow, allow, allow, block (wait 1.0 s), allow at 1.5, block at 1.6 (wait 0.4 s), allow at 5.0. GCRA is a token bucket written as a schedule: instead of storing tokens and a timestamp, it stores the single time at which the bucket would be full again, plus the burst allowance.

redis-cell exposes this as one command, `CL.THROTTLE key max_burst count period`. Its README example `CL.THROTTLE user123 15 30 60` allows 30 per 60 s with burst 15: $T$ = 2 s, $\tau$ = 32 s, a limit of 16 requests at once, and the reply includes the remaining count and how many seconds to wait, the values you put in response headers. Because Redis runs the module command atomically, concurrent requests for the same key cannot race.

**Predict:** A GCRA limiter allows 10 requests per second with burst 0. A client sends 2 requests 50 ms apart, after a long quiet period. What happens to the second one?

*Answer:* **It is refused, with retry after 50 ms.** $T$ = 100 ms and $\tau = T \times 1$ = 100 ms. The first request, at t = 0, stores TAT = 100 ms. The second, at t = 50 ms, gets new_tat = 200 ms, so allow_at = 100 ms, which is 50 ms in its future. Burst 0 means requests must be spaced at least $T$ apart: a perfectly smooth rate with no slack, which real traffic almost never satisfies.

> **warn:** Burst 0 (or capacity 1) is almost always wrong for real clients. Network jitter bunches requests that were sent evenly, so a smooth caller at half the limit still gets refusals. Size the burst to absorb ordinary jitter.

> **key:** Token bucket, leaky bucket as a meter, nginx's rate plus burst and GCRA all implement the same test: a long-run rate plus a burst allowance. GCRA stores one timestamp per key, which makes it cheap to keep in a shared store.

**Quiz:** nginx is configured with `limit_req zone=one burst=5;` and rate 1r/s, without nodelay. A client sends 6 requests at once. What happens?
A. All 6 are served immediately
B. 1 is served and 5 are rejected
C. All 6 are rejected with 429
D. 1 is served now and 5 are delayed, leaving about one per second

*Answer:* D. 1 is served now and 5 are delayed, leaving about one per second. Without nodelay, nginx delays excess requests so they are processed at the configured rate, and rejects only those beyond the burst. Six requests fit (1 plus a burst of 5), so they are served about a second apart. With nodelay all six would be served at once.

**Quiz:** Why is GCRA attractive for a shared Redis limiter compared with a token bucket?
A. It allows larger bursts
B. It keeps one value per key, the TAT
C. It does not need a clock
D. It is more accurate than a token bucket

*Answer:* B. It keeps one value per key, the TAT. Both make the same decisions. GCRA's state is a single timestamp, so the check is compact, and redis-cell does it in one atomic command. It still needs a clock: it compares now against the stored time.

## Lesson 4: What to limit: keys, costs, concurrency and layers

A tiny example. An API allows each customer 100 requests a second, and the server has 64 worker threads. One customer stays under the rate limit at 50 requests a second, but each of their requests runs a report that takes 2 s. Recall Little's law: requests in the system equal arrival rate times time in the system. That customer alone keeps $50 \times 2 = 100$ requests in flight, more than all 64 workers. A rate limit counted the wrong thing.

So there are two kinds of limit:

- A **rate limit** caps arrivals per second. It protects against floods but ignores how heavy each request is.
- A **concurrency limit** caps requests in flight at once. Because in-flight count equals rate times latency, it automatically admits fewer requests per second when requests get slower, which is exactly when the server is in trouble.

Stripe's post [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters) describes running both. Its request rate limiter, a token bucket per user kept in Redis, is "by far the most important one"; its concurrent requests limiter allows, in its example, 20 API requests in progress at the same time, protecting resource-heavy endpoints.

Stripe runs four limiters in all, and the other two are not per caller at all:

1. **Request rate limiter**: per user, requests per second, bursts allowed.
2. **Concurrent requests limiter**: per user, requests in flight.
3. **Fleet usage load shedder**: reserves part of the fleet for critical methods (creating a charge) over non-critical ones (listing charges). In the post's example, with 20% reserved, non-critical requests beyond their 80% get a 503.
4. **Worker utilization load shedder**: the last line, sheds by priority when workers run out. Traffic falls into four classes (critical methods, POSTs, GETs, test-mode traffic), and shedding starts with test-mode traffic.

The first two answer "is this caller using more than their share?" The last two answer "is the server out of capacity?" Lesson 9 returns to the second question.

**Cost-based limits** go a step further: charge each request by its expected cost instead of 1. A token bucket handles this naturally: a request takes $n$ tokens. LLM APIs charge tokens of text this way (the client side is in *Calling LLM APIs at scale*). Uber's engineering post [From static rate limiting to intelligent load management](https://www.uber.com/blog/from-static-rate-limiting-to-intelligent-load-management/) names the failure of not doing it: their storage quota's cost model could not tell a full table scan from a single-row read.

**Per-customer quotas can overbook.** Google's SRE book gives a backend with 10,000 CPUs and quotas of 4,000 CPU-seconds per second for Gmail, 4,000 for Calendar, 3,000 for Android, 2,000 for Google+ and 500 for every other user: 13,500 promised in total. That is deliberate, since all customers rarely peak together, but it means quotas alone cannot prevent overload. A server-side shedder must still exist behind them.

**Animation: Where limits live along one request path**
1. A request crosses several layers before reaching code. Each can refuse it, and the earlier the refusal, the less work is wasted.
2. Early layers see little: the edge knows the source IP, the balancer counts connections. They block floods cheaply but cannot tell a costly request from a cheap one.
3. The gateway knows the authenticated key, so per-customer rate and concurrency limits live here, typically backed by a shared store.
4. Only the service knows its own load: queue delay, CPU, threads in use. Amazon's article says the server makes the most accurate shedding decisions from local information.

Amazon's article lists shedding at every layer: load balancer spillover (fast-fail instead of queueing), `iptables` connection and per-source limits in the operating system, API Gateway request rates and AWS WAF at the edge, and the server itself. It warns that a proxy-level cap such as NGINX `max_conns` is a last resort, since it cannot prioritize and its in-flight counts can be inaccurate.

> **key:** Rate limits protect against callers who send too often; concurrency limits protect against requests that are too heavy or a server that got slower. Per-caller limits enforce fairness between customers; server-wide shedding protects capacity. A robust service needs both kinds.

> **tip:** Stripe's advice for rolling out a new limiter: dark launch it first, logging what it would block without blocking, and keep a kill switch.

**Quiz:** A search API has a per-key limit of 20 requests a second. A customer's queries suddenly get slow (from 50 ms to 3 s each) because of a new filter. The customer still sends 20 a second. What protects the servers?
A. The rate limit, since the customer is within it
B. Nothing is needed; the rate is unchanged
C. A per-key concurrency limit
D. Increasing the rate limit

*Answer:* C. A per-key concurrency limit. By Little's law in-flight requests go from 20 x 0.05 = 1 to 20 x 3 = 60. The rate limit does not notice because arrivals are unchanged. A concurrency limit caps the workers one customer can occupy.

**Quiz:** Quotas sum to 13,500 CPU-seconds per second on a 10,000-CPU backend. Each customer stays within quota, yet the backend overloads. What is the right reading?
A. Quotas are overbooked by design, so a server-side shedder is still required
B. One customer's quota is set too high
C. Quotas must never exceed capacity
D. The backend has a bug

*Answer:* A. Quotas are overbooked by design, so a server-side shedder is still required. The SRE book's quotas deliberately sum to more than capacity because customers rarely peak at once. When several do, every request is in quota and the backend is still overloaded. Quotas give fairness; shedding gives protection.

## Lesson 5: Rate limiting across many servers

A tiny example. A customer may send 100 requests a second, and your API runs on 4 gateway machines behind a load balancer. If each gateway keeps its own counter, which limit does it enforce? If each allows 100, the customer gets 400. If each allows 25, the total is right only when traffic splits evenly across gateways, and it rarely does: connection reuse, sticky routing and uneven client counts all skew it.

**Animation: 100 requests/s from one key, split 40/30/20/10 over 4 gateways**
1. Traffic arriving at each gateway. The customer sends exactly their limit, 100/s in total.
2. Local limits of 25/s each (100 / 4). Gateways 1 and 2 refuse 15 and 5 a second while 3 and 4 have unused room: only 80 of 100 admitted, so a customer within their limit gets errors.
3. One shared counter for the key: all 100 admitted, wherever they land. The price is a round trip to the shared store on every request.

So there are three designs:

1. **Split the limit** locally ($r/N$ per node). No network calls, exact while traffic is even, wrong when it is skewed or when $N$ changes during autoscaling.
2. **Central counter** in a shared store such as Redis. Accurate under any split, but every request pays a network round trip, and the store becomes a dependency that can fail or become a hot spot.
3. **Hybrid**: a generous local limit absorbs spikes cheaply, and a central service enforces the precise per-key limit.

Envoy, a widely used proxy, ships the hybrid. Its [global rate limiting](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting) calls an external rate limit service over gRPC (the reference implementation is written in Go and backed by Redis) with **descriptors**, key-value lists such as the API key and path that the service matches against configured limits. The docs say local rate limiting can be used in conjunction with global rate limiting to reduce load on the global service. The local filter is a token bucket per proxy, and refuses with 429 by default. Envoy's newer [rate limit quota filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rate_limit_quota_filter) goes further: a central service assigns each proxy a share of the quota, the proxy enforces it locally and reports its request rates, and the service rebalances the shares.

What happens when the central store is slow or down? Envoy's rate limit filter waits 20 ms by default for the service, and its `failure_mode_deny` option is false by default: if the call fails, traffic is allowed. That is **failing open**: the limiter stops protecting, but does not take the API down with it. **Failing closed** (deny on error) is safer against abuse and turns a limiter outage into a full outage. Stripe's post makes the same call: handle limiter errors so they do not block requests.

A central counter must also be updated atomically. Consider a check-then-act limiter, where the limit is 10 and the count is at 9. Two gateways handle requests for the same key at the same moment:

**Animation: Check-then-act race on a shared counter (limit 10)**
1. Both gateways read the counter before either writes. Each sees 9, below the limit of 10.
2. Both decide to admit and increment. The counter ends at 11: one request over the limit. With 50 gateways racing, the overshoot grows.
3. Fix: increment first and decide from the value INCR returns. Redis executes each command atomically, so exactly one caller sees 10 and the next sees 11 and refuses.

The [Redis INCR docs](https://redis.io/docs/latest/commands/incr/) show rate limiter patterns built this way and point out a second race: if a client runs INCR but crashes before EXPIRE, the key never expires. Their fix is a short Lua script that Redis runs atomically:

```
-- KEYS[1] = counter key for this caller and window, ARGV[1] = window seconds
local current = redis.call("incr", KEYS[1])
if current == 1 then
  redis.call("expire", KEYS[1], ARGV[1])
end
return current
```
*Fixed-window counter, atomic in Redis. The caller admits the request if the returned value is at most the limit. Note that refused requests still increment the count, so a caller who keeps sending stays locked out until the window ends.*

For a token bucket or GCRA, the read-compute-write is longer, so it is done the same way: a Lua script or a module command such as redis-cell's `CL.THROTTLE`, which Redis executes as one step. Redis Cluster spreads keys over shards, so one very hot key still lands on one shard; the *Consistent hashing and hot-key mitigation* course covers splitting hot keys.

> **key:** Per-node limits are free and wrong under skew; a central store is accurate and adds latency and a dependency; the common answer is both. Make the central update atomic (INCR and use its result, or a script), and decide deliberately whether to fail open or closed.

**Predict:** Your 4 gateways each enforce 25 requests per second for a key. Autoscaling adds 4 more gateways during a traffic spike, and nobody changes the config. What is the effective limit for a customer now?

*Answer:* **Up to 200 per second.** Each of the 8 gateways allows 25, so a customer whose traffic is spread across all of them gets 8 x 25 = 200, double the intended limit, at exactly the moment the system is busiest. Split limits must be recomputed from the current node count (or replaced by a shared counter) to stay correct.

**Quiz:** The central rate limit service starts timing out. Your proxies use Envoy's defaults. What do customers see?
A. Every request gets 429
B. Requests pass without global rate limiting
C. Every request gets 503
D. Requests hang until the service recovers

*Answer:* B. Requests pass without global rate limiting. failure_mode_deny defaults to false, so after the 20 ms default timeout the filter lets the request through. The API stays up but is unprotected by the global limit; a local token bucket still caps per-proxy floods.

**Quiz:** A limiter runs `n = GET(key); if n < limit: INCR(key); admit`. Under heavy concurrency, what goes wrong?
A. The key never expires
B. Redis rejects the INCR
C. Nothing; GET and INCR are each atomic
D. Concurrent requests read the same n and all get admitted

*Answer:* D. Concurrent requests read the same n and all get admitted. Each command is atomic, but the pair is not. Between one caller's GET and its INCR, others can read the same old value. Deciding from INCR's return value, or doing the whole check in a Lua script, removes the gap.

## Lesson 6: Saying no well: 429, 503, Retry-After and RateLimit headers

A refusal is a message to the caller, and a good one tells them what to do next. Compare two replies to a client that is over its limit. One says only `error`. The other says *429 Too Many Requests, Retry-After: 30*. The first client retries at once and keeps hammering; the second waits 30 seconds. The difference is a few bytes of headers.

HTTP has two status codes for this, with different meanings:

- **429 Too Many Requests** ([RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html)): "the user has sent too many requests in a given amount of time". The caller is over *their* limit. The RFC says the response MAY include a `Retry-After` header, and that it does not define how the server identifies the user or counts requests.
- **503 Service Unavailable** ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)): the server "is currently unable to handle the request due to a temporary overload or scheduled maintenance". The *server* is out of capacity, whoever is asking.

`Retry-After` is either a number of seconds or an HTTP date.

gRPC has the same split in its [status codes](https://grpc.io/docs/guides/status-codes/). `RESOURCE_EXHAUSTED` means "some resource has been exhausted, perhaps a per-user quota". `UNAVAILABLE` is for a service that cannot handle the call right now, and the guidance says to use it when the client can retry just the failing call. Netflix's concurrency-limits library, used in lesson 10, rejects excess gRPC calls with `UNAVAILABLE` and excess servlet requests with 429.

**Animation: A client over its limit, then a server under overload**
1. A normal call. The gateway checks the key's quota, forwards it, and returns the remaining quota so a careful client can pace itself.
2. Over quota. The gateway answers without touching the service: 429 with Retry-After. This refusal costs almost nothing.
3. Thirty seconds later the client is within quota, but the service itself is overloaded and sheds the call with 503. This is about the server, not the caller.

Many APIs also send headers such as `X-RateLimit-Remaining`, but those are conventions with varying meanings. The IETF HTTP API working group's draft [RateLimit header fields for HTTP](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) standardizes two fields; it is still an Internet-Draft, so check its current state before depending on details:

- `RateLimit-Policy` describes quota policies, for example `burst;q=100;w=60,"daily";q=1000;w=86400`: a policy named burst with quota 100 per 60 s and a daily policy of 1,000 per 86,400 s.
- `RateLimit` reports what is left, for example `default;a=50;w=30`: 50 units available in the current 30 s window.

The draft also says that when a response carries both Retry-After and RateLimit fields, Retry-After should not point earlier than the end of the window, and that servers should avoid advertising a large quota over a tiny window, which would invite a burst. That last point echoes lesson 3: whatever you tell clients becomes their burst.

Where the refusal happens decides what it costs. Amazon's article says rejections should be as cheap as possible and warns that an accidental log line or socket setting can make them expensive. Return the error before parsing the body, before authentication work where safe, and before taking locks. Log refused requests in aggregate (client, operation, count) rather than one full log line each, and keep refused requests out of latency metrics: Amazon notes that a service shedding 60% of its traffic can look fast because its errors are fast.

> **key:** Use 429 when this caller is over its limit and 503 when the server is out of capacity, and send Retry-After with both. Clients treat them differently: a 429 tells this client to slow down; a 503 tells everyone the server is in trouble. Many clients retry 503 automatically, so Retry-After matters even more there.

> **tip:** How clients should react, with exponential backoff, jitter, retry budgets, honoring Retry-After and the SRE book's adaptive client-side throttling, belongs to the clients: see *RPC in practice: deadlines, retries, hedging and idempotency keys* and the client limiter in *Calling LLM APIs at scale*.

**Quiz:** Your service is healthy, but one customer's batch job exceeds its per-key quota. Which response fits best?
A. 429 Too Many Requests with Retry-After
B. 503 Service Unavailable
C. 500 Internal Server Error
D. 200 with an empty body

*Answer:* A. 429 Too Many Requests with Retry-After. The problem is this caller's usage, not the server's capacity. 429 says so, and Retry-After tells the job when to continue. A 503 would wrongly tell every client the service is down.

**Quiz:** After adding shedding, your p99 latency dashboard improves from 900 ms to 40 ms during an incident, yet customers report failures. What is the likely reason?
A. The shedder is broken
B. Customers are using old clients
C. Fast 503s are being counted in the latency metric, hiding slow successful requests
D. The dashboard samples too rarely during incidents

*Answer:* C. Fast 503s are being counted in the latency metric, hiding slow successful requests. Rejections return in microseconds. If they are mixed into the latency histogram they drag percentiles down even while successful requests are slow and many are failing. Track latency for successes separately, and track the rejection rate on its own.

## Lesson 7: Backpressure: bounded queues and slowing the producer

A tiny example. A producer generates 200 items as fast as it can; a consumer handles 100 items a second. With an unbounded queue between them, the producer finishes instantly and the queue holds all 200. Scale that up to a log shipper or a message pipeline running for hours and the queue is gigabytes of memory, every item in it is old, and a crash loses all of it.

When a consumer is slower than its producer, only three things can happen to the excess: **buffer** it (memory grows), **drop** it (shed load), or **slow the producer** down. The third is **backpressure**: the consumer's slowness is pushed back upstream until it reaches someone who can wait, throttle or refuse. A bounded queue is the simplest way to get it: when the queue is full, putting another item blocks.

```
import asyncio, time

async def producer(q, n):
    t0 = time.monotonic()
    for i in range(n):
        await q.put(i)            # waits here while the queue is full
    print(f"producer done after {time.monotonic() - t0:.2f} s")

async def consumer(q, n):
    peak = 0
    for _ in range(n):
        peak = max(peak, q.qsize())
        await q.get()
        await asyncio.sleep(0.01)  # slow consumer: 100 items/s
    print(f"consumer done, peak queue {peak}")

async def main(maxsize):
    q = asyncio.Queue(maxsize=maxsize)
    print(f"maxsize={maxsize}")
    await asyncio.gather(producer(q, 200), consumer(q, 200))

asyncio.run(main(0))    # 0 means unbounded
asyncio.run(main(10))
```
*Python's asyncio.Queue: with maxsize 0 or less the queue is unbounded; otherwise await put() waits while the queue is full.*

```
maxsize=0
producer done after 0.00 s
consumer done, peak queue 200
maxsize=10
producer done after 2.17 s
consumer done, peak queue 10
```
*Real output from one run; the producer time varies by machine and run (about 2.2 to 2.6 s in our reruns). Bounded, the producer is held to the consumer's pace: it finishes about when item 190 is consumed, and memory stays at 10 items.*

**Animation: Backpressure travels upstream**
1. Steady state: the producer is slower than the consumer, the queue is nearly empty and only smooths small bursts.
2. The database slows down, so the consumer slows. The queue fills to its bound. Nothing has been dropped yet, and memory is capped.
3. With the queue full, the producer's put blocks. It stops reading from its own input, so its input fills in turn: the slowdown moves one hop upstream.
4. At the edge, something must refuse or wait: a TCP receive window closing, a 503 or 429 to the client, or a Kafka topic absorbing the backlog as lag.

The same idea appears at every layer under different names:

- **TCP flow control**: the receiver advertises a receive window, and the sender may not have more unacknowledged bytes in flight than that (see *TCP/IP for engineers: sockets, handshakes, flow and congestion control*).
- **Reactive Streams**, the JVM standard behind several streaming libraries: a subscriber MUST signal demand with `request(n)` to receive items, and a publisher may never send more items than were requested.
- **Credit-based flow control** in Flink, where receivers grant one credit per free buffer (taught in *Stream processing: logs, Kafka, Flink and exactly-once*).

A bound needs a size. Google's SRE book (chapter *Addressing Cascading Failures*) does the arithmetic: with a queue ten times the thread count and 100 ms per request, a request arriving at a full queue waits for ten rounds and takes 1.1 s, mostly waiting. For steady traffic it suggests queues of 50% or less of the thread pool size. Size from the latency budget with Little's law: 8 workers at 10 ms each serve 800 requests a second; if a request may spend at most 50 ms in the server, 40 ms of that is left for waiting, and 40 ms times 800 per second means at most 32 requests should wait.

$$
\text{queue bound} \approx \text{throughput} \times (\text{latency budget} - \text{service time})
$$

> **warn:** An unbounded queue is not a buffer, it is a delayed outage. It hides overload until memory runs out or every item in it is stale. Every queue in a request path needs a bound and a plan for when it is full.

> **key:** Backpressure turns "too much work" into "slower producers" instead of "more memory". It works when the producer can wait. When it cannot, as with users who leave after a timeout, the excess must be shed, which is the subject of the next lessons.

**Predict:** A web server pulls requests into a bounded queue of 1,000 for 50 worker threads, each request taking 100 ms. Under overload, what latency does a request at the back of the queue see?

*Answer:* **About 2.1 s.** 50 workers clear 50 requests every 100 ms, so 1,000 queued requests take 20 rounds, 2.0 s, before the last one starts, plus 0.1 s to serve it. If clients time out at 1 s, the back half of the queue is pure waste. The bound was sized by memory, not by the latency budget; a bound near (budget minus service time) x throughput would be 0.9 s x 500 requests/s = 450 for a 1 s budget, or far less for a tighter one.

**Quiz:** A Reactive Streams subscriber has called request(5) and received 5 items. What may the publisher do next?
A. Wait until the subscriber requests more
B. Send more items, buffering is the subscriber's job
C. Drop the subscription
D. Send items at a slower rate

*Answer:* A. Wait until the subscriber requests more. The specification says the number of items signalled must never exceed the total requested. Demand, not the publisher's speed, sets the pace: that is backpressure built into the protocol.

**Quiz:** Which situation is backpressure alone unable to fix?
A. A batch importer reading files faster than a database can write
B. A log shipper sending to a slow indexer
C. Interactive users who abandon a request after 2 s, arriving faster than capacity
D. A Kafka consumer that falls behind

*Answer:* C. Interactive users who abandon a request after 2 s, arriving faster than capacity. Backpressure works when the source can wait: files, logs and a Kafka topic can. Users with a deadline cannot be slowed; holding their requests just makes them time out. Excess interactive traffic must be refused (shed) instead.

## Lesson 8: Which request to serve: deadlines, CoDel and LIFO

A bounded queue caps memory, but under sustained overload it is always full, and every request in it waits the maximum time. Lesson 1 showed the worst case: first-in, first-out (FIFO) order serves the oldest request first, which under overload is the one most likely to have been abandoned already. This lesson is about **queue discipline**: which waiting request to serve, and which to drop.

The first rule is to respect deadlines. The SRE book: servers often spend resources on requests that have already exceeded client deadlines, and "you don't get credit for late assignments with RPCs". Deadlines should be set high in the stack and propagated, so every call in the tree shares the same absolute deadline, and the server should check the remaining time before starting work. Amazon's article says the same: put an upper bound on queue time and throw requests out when they are too old. How to propagate deadlines and cancellation is covered in *RPC in practice*.

A deadline check alone was not enough in lesson 1: the queue settled just under the deadline, so requests passed the check and then finished late. We need a signal for "this queue is standing, not just bursting". Network routers had the same problem with packets, and the answer was **CoDel** (Controlled Delay, [RFC 8289](https://www.rfc-editor.org/rfc/rfc8289.html), by Kathleen Nichols, Van Jacobson and colleagues).

CoDel measures **sojourn time**, how long each item spent in the queue, rather than queue length. Its insight is to look at the *minimum* sojourn time over an interval. A burst makes some items wait, but if the queue empties at any point in the interval the minimum is near zero: a **good queue** that absorbs bursts. If even the luckiest item in a whole interval waited more than the target, the queue never drains: a standing **bad queue**. The RFC's constants are a TARGET of 5 ms and an INTERVAL of 100 ms, chosen for Internet round-trip times, with TARGET ideally 5 to 10% of the RTT.

$$
\text{next drop time} = t + \frac{\text{INTERVAL}}{\sqrt{\text{count}}}
$$
*In the dropping state, RFC 8289 CoDel drops again sooner each time (count is the number of drops so far), until sojourn time falls below TARGET. The square root matches how TCP throughput depends on drop rate.*

Meta's C++ library folly applies the idea to RPC servers in its [Codel](https://github.com/facebook/folly/blob/main/folly/executors/Codel.h) class, with a simpler rule. Defaults are a 5 ms target delay and a 100 ms interval. At the end of each interval the server is marked overloaded if the minimum queueing delay seen in it exceeded the target. While overloaded, any request whose queueing delay exceeds twice the target (10 ms) is dropped. A source comment says that "in our experience a different scheme works better for services" than CoDel's increasingly frequent drops.

The other lever is order. **LIFO** (last in, first out) serves the newest request first: under overload, the newest is the one whose caller is most likely still waiting. The SRE book suggests switching from FIFO to LIFO, or using CoDel, to avoid processing requests unlikely to be worth it. Uber's post describes **adaptive LIFO**: FIFO under normal load, LIFO under pressure. Facebook described both adaptive LIFO and the server-side CoDel variant above in Ben Maurer's 2015 ACM Queue article *Fail at Scale*. Pure LIFO is unfair in a burst, since the oldest requests may never be served, so it is combined with a drop rule.

We compare three policies in the simulation from lesson 1 (one worker, 10 ms mean service, 1 s client timeout, 120 s per run): FIFO serving everything, LIFO serving everything, and folly-style CoDel with FIFO order. Because our requests take 10 ms on average, we scale CoDel to a 20 ms target and 200 ms interval. With folly's 5 ms default, the CoDel run at 0.8x load dropped 9 requests a second that it could have served (goodput 71.2 of 80); at 20 ms it dropped 2.7.

**Animation: Simulated: FIFO vs LIFO vs CoDel under overload**
1. Goodput (replies within 1 s, per second) at 1.2x load. FIFO collapses; LIFO keeps the server useful; CoDel keeps 95% of capacity while dropping 26 requests a second.
2. p99 latency of successful replies at 1.2x, in ms. LIFO's lucky requests are fast, but the ones that wait behind newer arrivals wait long: p99 576 ms. CoDel keeps p99 at 176 ms.
3. Largest queue at 2x load. FIFO and LIFO both keep every abandoned request, over 12,000 after 120 s. CoDel's drops keep the queue at 66.

So LIFO alone fixes goodput but not memory or fairness, and CoDel bounds the queue and the tail while giving up a few percent of goodput to drops. In this simple model, adding adaptive LIFO on top of CoDel did not improve on plain CoDel, so it is left out of the chart; its benefit in the sources is in bursts, where the fresh requests at the back of a queue are the ones still worth serving. DAGOR, in lesson 11, uses the same signal as CoDel, queueing time rather than queue length, to detect overload.

> **key:** Watch queueing time, not queue length: it is in the units of the deadline. Under overload, the oldest request is the least valuable one, so drop requests that have waited too long and serve the fresh ones first.

> **warn:** Copying a target from another system is risky. CoDel's 5 ms suits packets on Internet paths and folly's default suits its services; for 10 ms requests it dropped 11% of traffic at 80% load in our simulation. Scale the target to your service time and deadline, and verify with a load test.

**Quiz:** Over one 100 ms interval, a queue's sojourn times range from 0.2 ms to 40 ms during a burst. CoDel's target is 5 ms. Does CoDel consider the queue standing?
A. Yes, because the maximum exceeded 5 ms
B. Yes, because the average is probably above 5 ms
C. It depends on the queue length
D. No, because the minimum (0.2 ms) is below the target

*Answer:* D. No, because the minimum (0.2 ms) is below the target. CoDel uses the minimum over the interval. A minimum below target means the queue drained at some point: a burst that was absorbed, which is the good queue. Only if even the shortest wait in an interval exceeds the target does it start dropping.

**Quiz:** Why does LIFO help goodput under overload with client timeouts?
A. It serves requests faster
B. The newest requests are the ones whose callers are still waiting
C. It uses less memory
D. It is fairer to all clients

*Answer:* B. The newest requests are the ones whose callers are still waiting. Under sustained overload FIFO serves the oldest request, whose caller has probably given up. LIFO serves the newest, which can still meet its deadline. It is not faster, uses no less memory and is less fair, which is why it is paired with dropping old requests.

## Lesson 9: Load shedding by priority: what to drop first

A tiny example. A checkout service can handle 100 requests a second. It receives 120: 20 payment confirmations, 40 cart views, 30 recommendation widgets and 30 nightly batch exports. Something must go. Refusing 20 requests at random fails 3 or 4 payments a second. Refusing the batch exports first fails no user at all; the batch can run again in an hour. **Load shedding** is refusing work on purpose when the server is out of capacity, and the whole art is in choosing which work.

Google's SRE book (*Handling Overload*) tags every request with a **criticality**, set by the caller and propagated to every RPC made on its behalf:

- `CRITICAL_PLUS`: the most important requests, whose failure has serious user-visible impact.
- `CRITICAL`: the default for production jobs; failure is user-visible but less severe.
- `SHEDDABLE_PLUS`: partial unavailability is expected; the default for batch jobs, which can retry minutes or hours later.
- `SHEDDABLE`: frequent partial and occasional full unavailability is expected.

As utilization nears its limits, the backend starts rejecting by criticality, with a higher threshold for more critical requests, so sheddable work goes first. In the example below, payments are `CRITICAL_PLUS`, cart views `CRITICAL`, recommendations `SHEDDABLE_PLUS` and batch exports `SHEDDABLE`, the lowest class, since they can simply run again later.

**Animation: Strict priority shedding, capacity 100 requests/s**
1. Percent of each class admitted. At 0.96x (demand 16, 32, 24, 24 per second, 96 in total) everything fits.
2. At 1.2x (20, 40, 30, 30): the lowest class absorbs the whole cut, keeping 10 of 30 a second (33%). Every user-facing request is served.
3. At 1.8x (30, 60, 45, 45, 180 in total): SHEDDABLE is fully shed and SHEDDABLE_PLUS keeps 10 of 45 (22%).
4. At 2.4x (40, 80, 60, 60): even CRITICAL is cut to 60 of 80 (75%). Priorities buy time, not capacity; past this point you need more servers or degraded answers.

The figure is a simplified model: strict priority with an exact capacity of 100. Real shedders use thresholds on a load signal rather than knowing capacity exactly. The SRE book's main signal is the **executor load average**: the number of active threads (running or ready to run), smoothed with exponential decay, with rejection starting once it exceeds the number of processors. CPU utilization against the reserved CPUs and memory pressure can be combined with it. Lesson 8's queueing time is another good signal because it is measured in the same units as the deadline.

Who gets priority is a product decision. Amazon's article gives examples:

- Load balancer health-check pings come first: a server that misses them is removed, shrinking the fleet during a brownout and overloading the rest.
- Human traffic over crawlers, which can be moved off-peak.
- In a multi-step API, `end()` over `start()`, so clients can finish work already begun; and later pages of a paginated listing over first pages.
- A client's within-quota traffic over the part of its burst that exceeds its throttle limit.

Stripe's worker shedder, from lesson 4, uses four classes: critical methods, POSTs, GETs and test-mode traffic, and starts shedding with test mode.

Within a priority class, there is still the question of *which* users to cut. Random shedding spreads small failures over everyone. WeChat's DAGOR system (lesson 11) instead gives each request a **user priority** from a hash of the user id, so the same users are shed consistently, and it changes the hash function every hour so no user is always the one cut. Another answer is fair queuing between tenants: Kubernetes [API Priority and Fairness](https://kubernetes.io/docs/concepts/cluster-administration/flow-control/) gives each priority level its own share of concurrency and, inside a level, uses shuffle sharding and fair queuing so a high-volume flow cannot starve low-volume ones; excess is rejected with 429.

Shedding can also mean doing less instead of nothing. The SRE book calls it **graceful degradation**: search a subset of the data, use a cheaper ranking, return cached or partial results. It warns that degradation should trigger rarely and stay simple, that "the code path you never use is the code path that (often) doesn't work", so it should be exercised regularly, and that it needs a kill switch.

> **key:** Tag every request with a priority at the edge, propagate it on every downstream call, and shed from the bottom: batch and prefetch before user-facing work, and health checks never. Priorities let a 2x overload hurt nobody important for a while; they do not create capacity.

> **warn:** Health checks must be cheap and must bypass the shedder, but they must also reflect real ability to serve. A shedding server that fails health checks gets removed and pushes its load onto peers, which can cascade.

**Predict:** A service at 1.3x overload sheds strictly by priority. Batch jobs, at SHEDDABLE, are fully shed. They retry every 10 seconds with no backoff. What happens to the overload?

*Answer:* **It gets worse.** Every refused batch request comes back 10 seconds later on top of new batch work, so batch demand grows while overload lasts. Strict priority keeps critical work safe as long as shedding is cheap, but the cost of refusing keeps rising and eventually hurts everyone. Shed work needs a retry budget and backoff, and the server can help with a long Retry-After or an explicit "overloaded, don't retry" signal like the one in lesson 11.

**Quiz:** Which request should a shedding web server refuse last?
A. Search crawler fetch
B. First page of a product listing
C. Load balancer health-check ping
D. Batch analytics export

*Answer:* C. Load balancer health-check ping. If health checks fail, the balancer removes the server and its traffic moves to other servers, which may then overload too. Amazon's article puts these pings first; crawler and batch traffic can be moved or retried later.

**Quiz:** A team wants to shed load randomly at 20% during overload rather than by priority, to be fair to everyone. What is the main drawback?
A. Payments lose 20% too, while batch work keeps its share
B. Random shedding is more expensive to compute
C. Random shedding cannot be implemented on a server
D. It sheds too little

*Answer:* A. Payments lose 20% too, while batch work keeps its share. Random shedding spreads harm evenly, so critical requests fail at the same rate as batch jobs that could have waited. Priority shedding concentrates the cut on work that tolerates it.

## Lesson 10: Adaptive concurrency limits: let latency set the limit

Lessons 4 and 9 needed a number: how many requests in flight, or what load, is "too much"? Hand-tuned numbers go stale. Netflix's [concurrency-limits](https://github.com/Netflix/concurrency-limits) README describes the usual approach of load testing to find the tipping point and setting a token-bucket limit somewhere below it (it says, for example, 75%), and why that fails: in autoscaled systems the number quickly goes out of date. It proposes measuring the limit continuously instead, by treating a service's concurrency limit like a TCP congestion window.

A TCP sender does not know the network's capacity either (the optional *TCP/IP for engineers* course covers congestion control in depth). It probes: grow the window while things go well, cut it on a sign of congestion. The **AIMD** rule (additive increase, multiplicative decrease) adds a little per success (in TCP, about one segment per round trip) and multiplies by a factor below 1 on loss. For a server, a loss is a timeout or a rejected request, and the window is the number of requests allowed in flight. Little's law ties it to the familiar units: the limit equals throughput times latency.

```
if (didDrop || rtt > timeout) {
    currentLimit = (int) (currentLimit * backoffRatio);   // default 0.9
} else if (inflight * 2 >= currentLimit) {
    currentLimit = currentLimit + 1;
}
return Math.min(maxLimit, Math.max(minLimit, currentLimit)); // defaults 20 and 200
```
*The update in Netflix's AIMDLimit, run on each completed request. It only grows when at least half the limit is in use, so an idle server does not inflate its limit.*

Loss is a late signal: by the time requests time out, queues are long. **Delay-based** limiters react to latency rising instead. The README's Vegas limit, named after TCP Vegas, estimates the queue from the ratio of the minimum round-trip time seen (no queueing) to the current one, and nudges the limit up by 1 if the estimated queue is below alpha (typically 2 to 3) or down by 1 if it is above beta (typically 4 to 6).

$$
\text{queue} \approx L \left(1 - \frac{\text{minRTT}}{\text{sampleRTT}}\right)
$$
*With limit L = 20, minRTT 10 ms and sampleRTT 12.5 ms, the estimated queue is 20 x 0.2 = 4 requests.*

Envoy's [adaptive concurrency filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/adaptive_concurrency_filter) uses a **gradient** instead of a step. Periodically it computes a gradient from the ideal latency and the measured one, and scales the limit by it:

$$
\text{gradient} = \operatorname{clamp}\left(\frac{\text{minRTT} + B}{\text{sampleRTT}}, 0.5, 2\right), \quad B = \text{minRTT} \times \text{buffer}, \quad L_{new} = \text{gradient} \times L_{old} + \sqrt{\text{gradient} \times L_{old}}
$$
*sampleRTT is a percentile of recent latencies (p50 by default). Envoy's source clamps the gradient to between 0.5 and 2, so one update at most halves or doubles the limit before headroom, and takes the square-root headroom from the scaled limit. Buffer defaults to 25%.*

**Animation: Envoy gradient rule: next limit vs measured latency**
1. minRTT 10 ms, buffer 25%, limit 100. At sampleRTT 20 ms the gradient is 12.5/20 = 0.625, so the next limit is 62.5 plus headroom sqrt(62.5), about 70: latency doubled, so the limit drops.
2. At 12.5 ms (minRTT plus the buffer) the gradient is 1 and only the headroom of 10 is added: the limit grows slowly while latency stays within 25% of the minimum.
3. Buffer 0: the gradient drops below 1 as soon as sampleRTT exceeds minRTT. At 20 ms it reaches 0.5, the floor Envoy clamps to, so the next limit is 50 + sqrt(50), about 57, and the curve stays flat beyond that.

The gradient needs minRTT, the latency with no queueing. Envoy re-measures it periodically by pinning the limit to a small `min_concurrency` (3 by default) while it samples 50 requests by default, with jitter (15% of the interval by default) so a fleet does not measure at the same moment. The docs warn that 503s can rise during that window. Rejected requests get 503 by default, configurable. Newer Envoy releases also offer an opt-in EWMA controller that learns its latency baseline from completed requests instead of pinning the limit low to re-measure minRTT, and a separate `min_concurrency_limit` floor.

We simulated both rules in front of a server with 8 workers at 10 ms mean per request (capacity 800 per second), offered 1,200 per second, with capacity halved to 400 at t = 20 s. A reply counts as good within 100 ms. AIMD uses a 50 ms timeout as its drop signal and a minimum limit of 4; the gradient uses a fixed 10 ms minRTT, 25% buffer and p50 over 100 ms windows. These choices are ours, a simplified model.

**Animation: Simulated goodput (replies/s within 100 ms), 5 s windows**
1. No limit: the queue grows from the start; goodput is 60/s in the first window and zero after, with median latency reaching 15 s.
2. AIMD: about 740 to 766 a second, then about 343 to 375 after capacity halves. Applied per completion its limit swings between 4 and about 100; Netflix's examples wrap limits in a windowed sampler to smooth this.
3. Gradient: 773 to 800 a second at a median of about 17 ms, then 384 to 410 after the halving, its limit falling from about 17 to about 9 on its own.

> **key:** An adaptive limit learns the right in-flight count from the server's own latency: grow while latency stays near its minimum, shrink when it rises or requests time out. It follows capacity changes (a slower dependency, fewer cores, a deploy) without anyone retuning a number.

> **warn:** Delay-based limits depend on minRTT. If latency rises for reasons queueing does not explain, such as a cache flush or a slower dependency, the limiter shrinks anyway, and a stale minRTT that is too low keeps the limit too tight. This is why Envoy re-measures it periodically and why the README's Gradient2 tracks long and short averages instead.

**Quiz:** A server's limit is 100, minRTT 10 ms, buffer 25%, and the p50 latency is 50 ms. What does Envoy's gradient rule set as the next limit?
A. 30
B. 72.5
C. 135
D. 57

*Answer:* D. 57. The raw gradient is (10 + 2.5) / 50 = 0.25, but Envoy clamps it to at least 0.5, so the scaled limit is 0.5 x 100 = 50. Adding headroom sqrt(50), about 7.1, and rounding down gives 57. 30 is what the unclamped formula would give (25 plus headroom 5): the clamp lets one update at most halve the limit.

**Quiz:** Why does Netflix's AIMDLimit only increase the limit when inflight x 2 >= limit?
A. To save CPU
B. So that a lightly loaded server does not grow its limit to the maximum without ever testing it
C. Because TCP does the same
D. To make the limit decrease faster

*Answer:* B. So that a lightly loaded server does not grow its limit to the maximum without ever testing it. If a server uses 10 of a 100 limit, successes say nothing about whether 101 would be safe. Without the check the limit would drift to its maximum during quiet periods and give no protection when a spike came.

## Lesson 11: Overload control across a service graph: DAGOR and Breakwater

A tiny example. A user's request to service A calls service M twice, say to decrypt and later encrypt. M is overloaded and must refuse half its calls. If M picks at random, each call gets through with probability 0.5 and the user's task needs both, so only $0.5 \times 0.5$, or 25%, of tasks succeed, and the work done on the other first calls is wasted. If M instead refuses the *same* half of the tasks on both calls, 50% of tasks succeed using the same capacity.

**Animation: Task success when M admits half its calls (simplified model)**
1. Independent random shedding: a task needing k calls succeeds with probability 0.5 to the power k.
2. Consistent shedding by task priority: admitted tasks get all their calls through, so success stays at 50% whatever k is.

The DAGOR paper ([Overload Control for Scaling WeChat Microservices](https://arxiv.org/abs/1806.04075), Zhou and colleagues, SoCC 2018) calls this **subsequent overload**: more than one overloaded service on a path, or one overloaded service called several times for the same task. WeChat's backend then ran more than 3,000 services on over 20,000 machines, and the paper reports DAGOR had been in use there for five years.

DAGOR's mechanism, from the paper:

1. **Priorities at the entry.** An entry service gives each request a **business priority** from a table of action types (in the paper, login ranks highest, then WeChat Pay above instant messaging, and instant messaging above Moments, the feed) and a **user priority** from a hash of the user id that changes every hour. Every downstream request inherits both, so all services shed the same tasks.
2. **Detect overload by queueing time.** Each server tracks the average time requests wait before processing starts, refreshed every second or every 2,000 requests. With WeChat's default task timeout of 500 ms, overload means an average queueing time above 20 ms.
3. **Adapt the admission level.** If overloaded, admit 5% fewer requests next window; if not, raise the target by 1% of incoming requests. A histogram of recent requests by priority turns that target into a priority threshold.
4. **Shed upstream.** Each server piggybacks its current admission level on its responses, and callers drop requests locally that the server would reject, before sending them.

**Animation: DAGOR: shared priorities and admission levels sent upstream**
1. The entry service tags the request with a business priority B (from the action) and a user priority U (hash of user id). Both travel with every downstream call.
2. M's average queueing time passes 20 ms. It raises its admission level so it admits about 5% fewer requests in the next window, rejecting lower (B, U) first.
3. M returns its admission level on every response. A and C learn it and drop requests below it locally, so doomed calls never reach M.
4. Because every service compares the same (B, U), a task admitted by M on its first call is admitted on its second too: no wasted half-finished tasks.

At microsecond scale the costs change. **Breakwater** ([Overload Control for µs-scale RPCs with Breakwater](https://www.usenix.org/conference/osdi20/presentation/cho), Cho and colleagues, OSDI 2020) targets RPCs so short that the cost of telling a client no, or dropping a request, is similar to serving it. Its server issues **credits**, permission to send one request, based on its own queueing delay, much like Flink's credit-based backpressure. To avoid an extra round trip for demand, it assumes clients have unmet demand and issues extra credits when not overloaded (**demand speculation**), piggybacks demand and credits on requests and responses, and drops requests with active queue management when that overcommitment causes a burst. The paper reports that when demand spikes to 1.4x capacity, Breakwater converges in under 20 ms without congestion collapse, while DAGOR and SEDA take 500 ms and 1.58 s to recover.

Two interactions decide whether all of this works in production:

- **Retries.** A shed request that is retried immediately is load that comes back. Retry amplification across layers and the metastable failures it causes, where the system stays down after the trigger is gone, are covered in *Root cause analysis: from correlated alerts to the actual cause*. The SRE book's rule is that only the layer directly above the one rejecting should retry, and that a backend can answer "overloaded; don't retry" when the whole datacenter is overloaded.
- **Autoscaling.** Amazon's article warns that if a shedder and a CPU-based autoscaler target the same CPU level, shedding keeps CPU down, so the autoscaler gets no signal or a late one and the fleet does not grow when it should.

> **key:** In a service graph, shed consistently and early: give each task one priority at the entry and propagate it, so every service drops the same tasks, and let overloaded services tell their callers their admission level so doomed work is never sent.

**Predict:** Service M is overloaded and sheds by consistent priority. A team adds a cache in front of M in service A that serves 30% of calls without reaching M. Does DAGOR's admission level at M need to change for those cached calls?

*Answer:* **No, and the cached calls should not be shed at all.** Admission levels are about M's capacity. A call A can answer from its own cache costs M nothing, so A should only apply M's admission level to calls it actually sends to M. Shedding cached work would refuse users for no capacity gain, the same mistake as shedding cheap requests in a cost-blind limiter.

**Quiz:** Why does DAGOR change the user-priority hash function every hour?
A. So that the same users are shed consistently within an hour but not always the same users
B. To spread load across servers
C. To prevent hash collisions
D. To stop users from gaming their priority

*Answer:* A. So that the same users are shed consistently within an hour but not always the same users. A fixed hash would always shed the same unlucky users during every overload. Rotating it hourly keeps a user's experience consistent for a while, so their multi-step tasks succeed or fail as a unit, while spreading the harm across users over time.

**Quiz:** A task calls an overloaded service 3 times, and the service sheds 30% of calls independently at random. What fraction of tasks succeed?
A. 70%
B. About 49%
C. 91%
D. About 34%

*Answer:* D. About 34%. Each call succeeds with probability 0.7, so all three succeed with 0.7 x 0.7 x 0.7 = 0.343, about 34%, even though the service admits 70% of calls. The other admitted calls are spent on tasks that fail anyway. Consistent shedding by task would let 70% of tasks succeed.

## Lesson 12: Lab: protect a simulated service in layers

Time to put the pieces together. One service has 8 workers at 10 ms mean per request, so about 800 requests a second. Three clients call it:

- **web**, interactive and critical: 300 requests a second.
- **batch**, sheddable: 300 a second.
- **scraper**, sheddable, one API key: 1,000 a second.

Total demand is 1,600 a second, twice capacity. Every client gives up after 200 ms. We add protection one layer at a time and measure goodput per client: replies within 200 ms, per second.

The layers:

1. **none**: one FIFO queue, everything admitted.
2. **bucket**: a per-key token bucket, 400 a second with burst 40, refusing with what would be a 429 (lessons 2 and 3).
3. **bucket + deadline**: also skip requests that already waited past 200 ms when a worker picks them up (lesson 8).
4. **bucket + priority limit**: instead of the deadline check, a concurrency limit of 24 in flight, where sheddable requests are admitted only while fewer than 18 are in flight, keeping 25% for critical work (lessons 4, 9 and 10, in the style of Netflix's partitioned limits).

```
import heapq, random
from collections import deque
# name: (requests/s, critical?)
CLIENTS = {'web': (300, True), 'batch': (300, False), 'scraper': (1000, False)}
S, WORKERS, DEADLINE, T = 0.010, 8, 0.200, 30.0

def admit(layer, name, t, bucket, inflight):
    if layer >= 2:                      # per-key token bucket, 400/s, burst 40
        b = bucket[name]
        b[0] = min(40.0, b[0] + (t - b[1]) * 400); b[1] = t
        if b[0] < 1: return False       # would be a 429
        b[0] -= 1
    if layer == 4:                      # concurrency limit with 25% kept for critical
        if inflight >= (24 if CLIENTS[name][1] else 18):
            return False                # would be a 503
    return True

```
*Part 1: clients, constants and the admission decision. Standard library only.*

```
def simulate(layer, seed=11):
    rng, srv = random.Random(seed), random.Random(seed + 1)
    ev, seq = [], 0
    for n, (rate, _) in CLIENTS.items():
        heapq.heappush(ev, (rng.expovariate(rate), seq, 'arr', n)); seq += 1
    bucket = {n: [40.0, 0.0] for n in CLIENTS}
    q, busy, inflight = deque(), 0, 0
    sent, good = dict.fromkeys(CLIENTS, 0), dict.fromkeys(CLIENTS, 0)
    while ev:
        t, _, kind, x = heapq.heappop(ev)
        if t > T: break
        if kind == 'arr':
            heapq.heappush(ev, (t + rng.expovariate(CLIENTS[x][0]), seq, 'arr', x)); seq += 1
            sent[x] += 1
            if admit(layer, x, t, bucket, inflight):
                inflight += 1; q.append((t, x))
        else:
            busy -= 1; inflight -= 1
            if t - x[0] <= DEADLINE: good[x[1]] += 1
        while busy < WORKERS and q:
            a, n = q.popleft()
            if layer == 3 and t - a > DEADLINE:   # caller gave up: skip it
                inflight -= 1; continue
            busy += 1
            heapq.heappush(ev, (t + srv.expovariate(1 / S), seq, 'done', (a, n))); seq += 1
    return {n: (sent[n] / T, good[n] / T) for n in CLIENTS}

names = {1: 'none', 2: 'bucket', 3: 'bucket+deadline', 4: 'bucket+priority limit'}
for layer, title in names.items():
    r = simulate(layer)
    cells = '  '.join(f'{n} {g:5.1f}/{s:4.0f}' for n, (s, g) in r.items())
    print(f'{title:21} {cells}  good {sum(g for _, g in r.values()):5.1f}')

```
*Part 2: a discrete-event simulation of 30 s of traffic for each layer.*

```
none                  web   2.0/ 299  batch   2.4/ 308  scraper   7.3/ 996  good  11.7
bucket                web   5.5/ 299  batch   6.4/ 308  scraper   9.6/ 996  good  21.5
bucket+deadline       web  67.2/ 299  batch  68.3/ 308  scraper  99.1/ 996  good 234.6
bucket+priority limit web 298.4/ 299  batch 206.5/ 308  scraper 290.4/ 996  good 795.2
```
*Real output: good replies per second / requests sent per second for each client.*

**Animation: Good replies per second by client, per protection layer**
1. No protection: 1,600 a second into an 800 a second server. The FIFO queue grows without bound and almost every reply is late: 11.7 good a second in total.
2. Per-key token bucket: the scraper is held to 400, but 300 + 300 + 400 = 1,000 still exceeds 800. Fairness between keys is not protection: total goodput is 21.5.
3. Adding a deadline check saves the work on abandoned requests, but the queue still sits near 200 ms, so most requests finish late. Total 234.6, the lesson 1 pattern again.
4. Bucket plus a priority concurrency limit: the queue never exceeds what 8 workers clear in time. Web gets 298 of 299, total goodput 795 of about 800 capacity.

Read the last row closely. The critical client is fully served, and the server runs at capacity. The two sheddable clients split what is left, but not evenly: the scraper sent more, so more of its requests found a free slot. Whether that is right is a policy question. If batch should win over the scraper, the scraper's key needs a lower rate, or the shedder needs per-key fairness within a priority class.

**Predict:** Change the scraper's bucket from 400 to 150 requests a second, keeping everything else from layer 4. Predict web, batch and scraper goodput, and the total.

*Answer:* **web 298.2, batch 287.3, scraper 142.0, total 727.5** (real output of the same simulation with that one change). Batch now gets nearly all it asks for. But total goodput fell from 795 to 727: demand after the buckets is 300 + 300 + 150 = 750, below capacity, so the server now sits partly idle while the scraper is refused. A tighter static limit buys fairness at the cost of utilization, which is the argument for adaptive limits.

> **key:** Each layer answers a different question. Per-key rate limits: is this caller over its share? Concurrency limits and queue bounds: can this server finish the request in time? Priorities: whose request matters most when it cannot? Only all three together kept goodput near capacity and the critical client whole.

> **tip:** Extend the lab: replace the fixed limit 24 with the gradient rule from lesson 10, halve the workers mid-run, and check that web stays whole. Then make shed batch requests retry after 1 s and watch what happens to the total.

To use these ideas on a real service:

1. Define goodput from the caller's side, success within the deadline, and measure it separately from latency of successes and the rejection rate.
2. Put per-key rate limits (GCRA or a token bucket, atomic in a shared store) at the gateway, and decide fail-open or fail-closed.
3. Bound every queue by the latency budget, and drop by queueing time (CoDel-style), not length.
4. Tag priority at the edge, propagate it, and shed from the bottom; never shed health checks.
5. Prefer adaptive concurrency limits over hand-tuned numbers.
6. Return 429 or 503 with Retry-After, cheaply, and make sure clients have retry budgets.
7. Load test past the breaking point. Amazon's article: if a service has not been tested to where it breaks, and far beyond, it will likely fail in the least desirable way possible.

**Quiz:** In layer 2 the scraper is limited to 400 a second, yet total goodput is only 21.5. What is missing?
A. A smaller burst size
B. A faster scraper
C. Protection based on the server's capacity
D. A sliding window instead of a token bucket

*Answer:* C. Protection based on the server's capacity. Per-key limits still admit 1,000 a second into an 800 a second server. Per-key limits enforce fairness between callers, but their sum can exceed capacity, just as the SRE book's quotas did. Something must cap admitted work by what the server can finish in time: a concurrency limit, a bounded queue or a shedder.

**Quiz:** Why did layer 4 serve the web client almost perfectly while layer 3 did not?
A. Layer 4 used LIFO
B. Layer 4 refused excess on arrival and kept slots for critical work
C. Layer 4 had more workers
D. Layer 4 removed the token bucket

*Answer:* B. Layer 4 refused excess on arrival and kept slots for critical work. With at most 24 in flight on 8 workers, an admitted request waits about two service times, far inside 200 ms, and sheddable traffic can never take the last 6 slots. Layer 3 admitted everything and only skipped requests after they were already late.

## Sources

- [Google SRE book: Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE book: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Amazon Builders' Library: Using load shedding to avoid overload](https://builder.aws.com/content/3Eun1EEyX6p2e3VYNyRLSJzLuMV/using-load-shedding-to-avoid-overload)
- [Stripe: Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)
- [Cloudflare: How we built rate limiting capable of scaling to millions of domains](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- [redis-cell: GCRA rate limiting in Redis (source)](https://github.com/brandur/redis-cell)
- [Redis docs: INCR and the rate limiter patterns](https://redis.io/docs/latest/commands/incr/)
- [nginx: ngx_http_limit_req_module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)
- [Envoy: Global rate limiting](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting)
- [Envoy: Local rate limit filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/local_rate_limit_filter)
- [Envoy: Adaptive concurrency filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/adaptive_concurrency_filter)
- [RFC 6585: Additional HTTP Status Codes (429)](https://www.rfc-editor.org/rfc/rfc6585.html)
- [RFC 9110: HTTP Semantics (503, Retry-After)](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF draft: RateLimit header fields for HTTP](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
- [gRPC: Status codes](https://grpc.io/docs/guides/status-codes/)
- [RFC 8289: Controlled Delay Active Queue Management (CoDel)](https://www.rfc-editor.org/rfc/rfc8289.html)
- [folly Codel (Meta, source)](https://github.com/facebook/folly/blob/main/folly/executors/Codel.h)
- [Netflix concurrency-limits (README and source)](https://github.com/Netflix/concurrency-limits)
- [Zhou et al.: Overload Control for Scaling WeChat Microservices (DAGOR)](https://arxiv.org/abs/1806.04075)
- [Cho et al.: Overload Control for µs-scale RPCs with Breakwater (OSDI 2020)](https://www.usenix.org/conference/osdi20/presentation/cho)
- [Uber: From static rate limiting to intelligent load management](https://www.uber.com/blog/from-static-rate-limiting-to-intelligent-load-management/)
- [Reactive Streams specification for the JVM](https://github.com/reactive-streams/reactive-streams-jvm)
- [Python docs: asyncio queues](https://docs.python.org/3/library/asyncio-queue.html)
- [Ben Maurer, Fail at Scale (ACM Queue, 2015)](https://queue.acm.org/detail.cfm?id=2839461)
