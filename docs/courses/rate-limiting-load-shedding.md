# Rate limiting, backpressure and load shedding

Learn why an overloaded service serves almost nothing. Then learn the tools that keep goodput up: rate-limit algorithms, distributed limits, backpressure, CoDel, priority shedding and adaptive concurrency limits.

Storage, I/O and distributed · Core · 12 lessons · about 160 minutes · https://devdump.katkode.com/courses/rate-limiting-load-shedding

Why it matters: Overloaded services fail all at once unless they limit, queue and shed load on purpose; token buckets and adaptive limits are how.

Prerequisites: [Tail latency (p99, p99.9) and coordinated omission](https://devdump.katkode.com/courses/tail-latency-coordinated-omission.md)

## What you will learn

- Explain why goodput collapses past capacity while throughput stays flat, and why an early refusal fixes the collapse
- Compare fixed windows, sliding logs, sliding counters, token buckets and GCRA, and trace GCRA by hand
- Choose what to limit (per key, by cost or by concurrency) and at which layer, then combine layers in one service and judge it by goodput
- Design a rate limiter across many servers: split, central or hybrid; atomic updates; fail open or fail closed
- Choose between 429 and 503, send Retry-After and RateLimit fields, and keep refusals cheap
- Size a bounded queue from a latency budget, and explain backpressure, CoDel and LIFO under overload
- Shed load by priority, and compute adaptive concurrency limits with AIMD and the gradient rule of Envoy
- Explain consistent shedding across a service graph (DAGOR) and credit-based control (Breakwater)

## Lesson 1: Why an overloaded server serves almost nothing

Here is a tiny example. A server takes 100 ms per request and handles one request at a time. So the server can do 10 requests a second. Clients give up if they have no answer after 320 ms. Now requests arrive every 50 ms, which is twice what the server can do.

The server answers the first five requests in 100, 150, 200, 250 and 300 ms respectively. The sixth request waits behind them and takes 350 ms, so its client has already left. After that, each request waits longer than the one before. The server spends all its time on answers that nobody will read.

**Animation: Twice the load a server can handle, 800 ms**
1. Serve everything in arrival order. r0 to r4 finish inside 320 ms (green). From r5 on, each answer comes after its client gave up (red), and the backlog keeps growing.
2. Same arrivals, but the server refuses a request when two are already waiting. r5, r7, r9, r11, r13 and r15 get a fast no; every request it accepts is answered in at most 300 ms.

Two terms make this precise. **Throughput** is the number of requests that a server handles per second. **Goodput** is the useful part of that throughput. A useful request gets its answer without error, and fast enough that the caller still wants it. Amazon's Builders' Library article [Using load shedding to avoid overload](https://builder.aws.com/content/3Eun1EEyX6p2e3VYNyRLSJzLuMV/using-load-shedding-to-avoid-overload) defines goodput as "the subset of the throughput that is handled without errors and with low enough latency for the client to make use of the response".

The same article adds a warning. When the median latency equals the client timeout, half the requests time out. A latency problem has then become an availability problem.

In the first scene, the server's throughput never dropped. Its goodput went to zero.

Recall from *Tail latency (p99, p99.9) and coordinated omission* that queueing delay grows like $1/(1-\rho)$ as utilization $\rho$ approaches 1. Utilization is the arrival rate divided by the capacity of the server. Above 1, there is no steady state at all. The queue grows by the excess every second, without limit.

Suppose a server can handle 100 requests a second at 10 ms per request, and arrivals are 10% higher. The queue gains 10 requests, or 0.1 s of waiting, every second. After about 10 s, every request waits more than a 1 s timeout.

To see the whole curve, we simulate one server for 120 s at each load. Requests arrive as a Poisson process (at random, independent times). Service times are exponential with an average of 10 ms, so capacity is 100 requests a second. Clients give up after 1 s. We compare three policies:

- **serve-all**: an unbounded first-in, first-out (FIFO) queue. The server serves everything.
- **deadline**: before the server starts a request, it drops the request for free if the request already waited longer than 1 s.
- **bounded**: the server refuses a request on arrival if 20 requests are already waiting. Each refusal costs 0.5 ms of the server's time.

**Animation: Simulated goodput (requests/s within 1 s) vs offered load**
1. serve-all: fine up to capacity, then goodput collapses to a few requests a second. At 1.1x the queue needs about 10 s to pass the timeout, after which every answer is late.
2. deadline: dropping requests that already waited 1 s saves wasted work, but the queue still sits near 1 s, so many accepted requests finish just too late. Goodput falls as load rises.
3. bounded: refusing at the door keeps every accepted request fast. Goodput stays near capacity; it slips at 3x only because each of about 207 refusals a second costs 0.5 ms.

That last detail matters. A refusal is not free. Google's SRE book (chapter *Handling Overload*) gives a warning about cheap requests. For cheap requests, a rejection can cost almost as much as serving, because protocol handling takes most of the time. At some load, even a server that only says no runs out of CPU. So later lessons move rejection as early and as cheaply as possible, ideally into the client.

The rest of this course is the toolbox. The tools come in roughly the order that a request meets them:

1. **Rate limiting**: cap how fast each caller may send (lessons 2 to 6).
2. **Backpressure**: when a consumer is slower than its producer, make the producer slow down. Do not buffer without bound (lesson 7).
3. **Queue discipline**: decide which waiting request to serve or drop (lesson 8).
4. **Load shedding**: refuse work that the server cannot finish in time. Refuse the least important work first (lessons 9 to 11).

Lesson 12 combines these tools in a simulated service.

> **key:** Overload does not degrade gracefully by itself. A server past capacity with no limit keeps its throughput but loses its goodput. The server spends its time on requests whose callers have stopped waiting. Protection means that the server says no early to some requests, so the rest finish in time.

> **warn:** Autoscaling is not a substitute for shedding. New capacity takes minutes to arrive. The queue in this lesson passed a 1 s timeout in about 10 s. Shedding protects the server until the new capacity arrives.

**Predict:** In the simulation, the serve-all server at 1.1x load had a goodput of 10.4 requests a second over 120 s. Suppose we ran it for 1,200 s instead. Would the average goodput be higher, lower or the same?

*Answer:* **Lower.** Goodput was nonzero only during the first ten seconds or so, before the backlog passed the 1 s timeout. After that, every answer was late. A longer run spreads those few good seconds over more time, so the average drops toward zero. The system does not recover while the overload lasts.

**Quiz:** A service runs at 105% of its capacity for an hour with no limits. Its CPU graph shows 100% the whole time. Its request-count graph is flat. Which metric best shows the outage?
A. CPU utilization
B. Requests answered within the caller's timeout per second (goodput)
C. Requests handled per second
D. Number of worker threads

*Answer:* B. Requests answered within the caller's timeout per second (goodput). CPU and throughput look healthy because the server is busy the whole time. But the work is wasted: answers arrive after the callers stopped waiting. Only a goodput-style metric shows the collapse. Goodput here means success within the deadline, as the caller sees it.

**Quiz:** Why did the deadline policy, which drops requests that already waited over 1 s, still lose most of its goodput at 3x load?
A. Dropping requests costs more CPU than serving them
B. Requests are served in the wrong order
C. It rejects requests that would have succeeded
D. The queue stays nearly 1 s long, so many requests that pass the check finish after their client's deadline

*Answer:* D. The queue stays nearly 1 s long, so many requests that pass the check finish after their client's deadline. The check removes only the requests that are already past the deadline. The queue settles a little under 1 s of waiting. So a request that starts after 0.98 s of waiting and takes 30 ms finishes late. The bounded policy keeps the queue short at the door instead. Then every accepted request finishes well inside the deadline.

## Lesson 2: Counting requests: fixed windows, sliding logs, sliding counters

A **rate limit** caps how many requests one caller may make per unit of time. An example is "5 requests per 10 seconds per API key". The **key** is the thing that the limit counts by: a user id, an API key, an IP address, or a whole endpoint.

An IP address is a weak key on its own. Carrier-grade NAT (address sharing by an internet provider) and corporate proxies put many users behind one IPv4 address. One IPv6 client usually controls a whole block of addresses. So login limits usually use the account as a key as well.

For each request, the limiter must decide whether this key is over its limit right now. There are four classic ways to count. This lesson covers the three methods that count requests in a window. Lesson 3 covers the bucket family.

The simplest method is the **fixed window**. Cut time into windows of 10 s (0 to 10, 10 to 20, ...). Keep one counter per key per window, and refuse requests once the counter reaches the limit. The fixed window needs one number per key. A fixed window is trivial to implement with an atomic increment.

The flaw of the fixed window is the boundary. A caller can send 5 requests at 9.0 to 9.8 s and 5 more at 10.0 to 10.8 s. Each window sees only 5, so all 10 pass, in under 2 seconds. In the worst case, a fixed window admits twice the limit inside one window-length span.

The **sliding log** fixes the boundary problem exactly. Store the timestamp of every admitted request. On each new request, drop the timestamps older than 10 s and count the rest. The sliding log never admits more than 5 in any 10 s span. The cost is memory and work in proportion to the limit. A limit of 10,000 per hour means up to 10,000 stored timestamps per key.

The **sliding window counter** approximates the log with two numbers. The counter keeps the fixed-window counts for the current window and the previous window. It assumes that the requests of the previous window arrived at an even pace:

$$
\text{estimate} = \text{prev} \times \frac{W - \text{elapsed}}{W} + \text{curr}
$$
*W is the window length. elapsed is the time since the current window began. The limiter admits a request if estimate + 1 is at most the limit.*

Cloudflare described this method in [How we built rate limiting capable of scaling to millions of domains](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/). Their example has a limit of 50 per minute. The previous minute had 42 requests. The current minute began 15 s ago and has 18 requests so far. The estimate is $42 \times 45/60 + 18 = 49.5$.

By the rule above, estimate plus 1 is 50.5, which is over the limit. So the limiter refuses the next request. About 0.7 s later, the previous minute weighs less, and requests pass again. Cloudflare chose this method because it needs only an increment and a read per request on their memcached store.

Now run all three methods on the same 14 requests, with a limit of 5 per 10 s. Rejected requests do not count toward the limit.

**Animation: Three counters, limit 5 per 10 s**
1. Green means the same decision an exact count over the last 10 s would make; red means a different one. Five requests just before the 10 s boundary: every method admits them.
2. Five more right after the boundary. The fixed window starts a fresh count and admits all of them: 10 requests in 1.8 s. The log and the sliding counter (estimate 5.0 to 4.6) refuse.
3. Later requests. The log admits again at 19.5 s, once 9.0 to 9.4 s age out; the fixed window still refuses. The sliding counter admits at 12, 14 and 16 s: it assumed the earlier 5 were spread out, not bunched at the end.

So each method makes a different kind of error. The fixed window lets bursts through at boundaries. The sliding counter is right on average. But the sliding counter can admit too many or too few requests when traffic within a window is uneven.

Cloudflare measured the error of its sliding counter on 400 million requests from 270,000 sources. The limiter wrongly allowed or limited 0.003% of requests. On average, the estimate differed from the true rate by 6%. The limiter did not limit any source below the threshold. The 3 sources that it allowed by mistake were less than 15% over the threshold.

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
*A sliding window counter for one process. In a shared store, each count is one key with an expiry, and the store increments the key atomically (lesson 5).*

> **key:** Fixed window: the cheapest method, but up to 2x the limit across a boundary. Sliding log: exact, but memory grows with the limit. Sliding counter: two numbers per key and a small average error. Choose by two questions. How much would a boundary burst hurt? How much state can you afford per key?

**Quiz:** A login endpoint allows 10 attempts per minute per IP with a fixed window. What is the most attempts an attacker can make within any 60-second span?
A. 20
B. 10
C. 11
D. Unlimited

*Answer:* A. 20. Ten attempts at the end of one window pass, and ten at the start of the next window pass too. So 20 attempts fit inside a span shorter than a minute. A sliding log, a sliding counter, or a token bucket with small capacity closes that gap. For logins, also use the account as a key.

**Quiz:** Your limit is 1,000 requests per hour per key, and you have 5 million active keys. Why might you avoid a sliding log?
A. It is less accurate than a fixed window
B. It cannot be implemented in Redis
C. It may store up to 1,000 timestamps per key, billions in total
D. It admits bursts at window boundaries

*Answer:* C. It may store up to 1,000 timestamps per key, billions in total. The log is exact, but it stores one timestamp per admitted request in the window. At 1,000 per key across 5 million keys, the total is up to 5 billion entries. The sliding counter keeps two integers per key instead.

## Lesson 3: Buckets on the server: token bucket, leaky bucket and GCRA

A **token bucket** holds up to $b$ tokens and refills at $r$ tokens per second. Each request takes one token. A request that finds the bucket empty must wait, or the limiter refuses it. (*Calling LLM APIs at scale: concurrency, rate limits, retries, caching* builds a token bucket on the client.)

For example, take 3 tokens and a refill of 1 per second. A burst of 4 requests at t = 0 lets 3 through, and the limiter refuses the 4th. At t = 1, one token is back, so one more request passes.

A **leaky bucket** has the same two parameters. A leaky bucket used as a meter makes the same test as a token bucket. A level drains at rate $r$, and each request adds 1. A request that would push the level past $b$ is over the limit. A leaky bucket used as a queue holds requests and releases them at a fixed pace.

This lesson looks at the server side. We cover how the server enforces the bucket, and a formulation with one number of state per key.

Servers usually express the bucket as a rate and a **burst** (the number of extra requests allowed above the steady rate). The nginx [limit_req](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) module says that it uses the "leaky bucket" method. Take `rate=1r/s burst=5`. nginx delays excess requests so that they leave at 1 per second. Once more than 5 requests are waiting, nginx rejects further requests.

Add `nodelay`, and nginx serves the burst at once instead of spacing it out. One default surprises people: `limit_req_status` is 503, not 429, unless you change it.

A token bucket needs two numbers per key: the token count and the time of the last refill. The **generic cell rate algorithm** (GCRA) needs one number. GCRA was defined for policing traffic in ATM networks ([ITU-T I.371](https://www.itu.int/rec/T-REC-I.371)). ATM networks call their fixed-size packets cells, hence the name. [redis-cell](https://github.com/brandur/redis-cell) uses GCRA. redis-cell is a Redis module, and we follow its source.

GCRA uses three quantities:

- The **emission interval** $T$ is the spacing between requests at exactly the allowed rate. A rate of 1 per second gives $T$ = 1 s.
- The **delay variation tolerance** is $\tau = T \times (\text{burst} + 1)$. The tolerance says how far ahead of that even schedule a caller may run.
- The **theoretical arrival time** (TAT) is the state per key. The TAT is the time when the next request would be due if the caller had sent at exactly the allowed rate.

$$
\text{new\_tat} = \max(\text{tat}, \text{now}) + T, \qquad \text{allow iff } \text{now} \ge \text{new\_tat} - \tau
$$
*If GCRA allows the request, store new_tat. If GCRA refuses the request, the caller can retry after new_tat minus tau minus now seconds.*

**Animation: GCRA: 1 request per second, burst 2 (tau = 3 s)**
1. First request at t = 0. No stored TAT, so tat = now = 0. new_tat = 1, allow_at = 1 - 3 = -2. Allowed; store 1.
2. Second and third requests, still at t = 0. TAT is in the future, so it advances from TAT, not from now: 2, then 3. allow_at reaches 0, still not after now. Allowed.
3. Fourth request at t = 0: new_tat = 4, allow_at = 1, which is after now. Refused, retry after 1.0 s. Burst 2 means burst + 1 = 3 requests at once.
4. At t = 1.5: tat is still 3 (refusals store nothing). new_tat = 4, allow_at = 1 <= 1.5. Allowed; store 4.
5. At t = 1.6: new_tat = 5, allow_at = 2, so wait 0.4 s. At t = 5.0 TAT (4) is in the past, so new_tat restarts from now: 6. Allowed.

Run the same seven requests through a token bucket with a refill of 1 per second and a capacity of 3. Every decision matches: allow, allow, allow, block (wait 1.0 s), allow at 1.5, block at 1.6 (wait 0.4 s), allow at 5.0.

GCRA is a token bucket written as a schedule. Instead of tokens and a timestamp, GCRA stores the single time at which the bucket would be full again, plus the burst allowance.

redis-cell exposes GCRA as one command, `CL.THROTTLE key max_burst count period`. Its README example is `CL.THROTTLE user123 15 30 60`. That command allows 30 requests per 60 s with burst 15. So $T$ = 2 s, $\tau$ = 32 s, and the limit is 16 requests at once.

The reply includes the remaining count and how many seconds to wait. These are the values that you put in response headers. Redis runs the module command atomically, so concurrent requests for the same key cannot race.

**Predict:** A GCRA limiter allows 10 requests per second with burst 0. After a long quiet period, a client sends 2 requests 50 ms apart. What happens to the second request?

*Answer:* **GCRA refuses the second request, with retry after 50 ms.** $T$ = 100 ms and $\tau = T \times 1$ = 100 ms. The first request, at t = 0, stores TAT = 100 ms. The second request, at t = 50 ms, gets new_tat = 200 ms. So allow_at = 100 ms, which is 50 ms in its future. Burst 0 means that requests must be at least $T$ apart. Real traffic almost never has such a perfectly smooth rate with no slack.

> **warn:** Burst 0 (or capacity 1) is almost always wrong for real clients. Network jitter (random variation in delay) bunches requests that the client sent evenly. So a smooth caller at half the limit still gets refusals. Size the burst to absorb ordinary jitter.

> **key:** Four mechanisms implement the same test: a long-run rate plus a burst allowance. They are the token bucket, the leaky bucket as a meter, nginx's rate plus burst, and GCRA. GCRA stores one timestamp per key, so GCRA is cheap to keep in a shared store.

**Quiz:** nginx is configured with `limit_req zone=one burst=5;` and rate 1r/s, without nodelay. A client sends 6 requests at once. What happens?
A. All 6 are served immediately
B. 1 is served and 5 are rejected
C. All 6 are rejected with 429
D. 1 is served now and 5 are delayed, leaving about one per second

*Answer:* D. 1 is served now and 5 are delayed, leaving about one per second. Without nodelay, nginx delays excess requests so that it processes them at the configured rate. nginx rejects only the requests beyond the burst. Six requests fit (1 plus a burst of 5), so nginx serves them about a second apart. With nodelay, nginx would serve all six at once.

**Quiz:** Why is GCRA attractive for a shared Redis limiter compared with a token bucket?
A. It allows larger bursts
B. It keeps one value per key, the TAT
C. It does not need a clock
D. It is more accurate than a token bucket

*Answer:* B. It keeps one value per key, the TAT. Both algorithms make the same decisions. The state of GCRA is a single timestamp, so the check is compact. redis-cell does the check in one atomic command. GCRA still needs a clock: it compares now against the stored time.

## Lesson 4: What to limit: keys, costs, concurrency and layers

Here is a tiny example. An API allows each customer 100 requests a second, and the server has 64 worker threads. One customer stays under the rate limit at 50 requests a second. But each of their requests runs a report that takes 2 s.

Recall Little's law: the number of requests in the system equals the arrival rate times the time in the system. That customer alone keeps $50 \times 2 = 100$ requests in flight, more than all 64 workers. A rate limit counted the wrong thing.

So there are two kinds of limit:

- A **rate limit** caps arrivals per second. A rate limit protects against floods, but it ignores how heavy each request is.
- A **concurrency limit** caps the requests in flight at once. In-flight count equals rate times latency. So a concurrency limit automatically admits fewer requests per second when requests get slower. Requests get slower exactly when the server is in trouble.

Stripe's post [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters) describes running both kinds. Its request rate limiter is a token bucket per user, kept in Redis. The post calls that limiter "by far the most important one". Its concurrent requests limiter protects resource-heavy endpoints. In the post's example, the concurrent requests limiter allows 20 API requests in progress at the same time.

Stripe runs four limiters in all. The other two limiters are not per caller at all:

1. **Request rate limiter**: per user, requests per second, bursts allowed.
2. **Concurrent requests limiter**: per user, requests in flight.
3. **Fleet usage load shedder**: reserves part of the fleet for critical methods (creating a charge) over non-critical methods (listing charges). In the post's example, Stripe reserves 20%. Non-critical requests beyond their 80% get a 503.
4. **Worker utilization load shedder**: the final limiter. It sheds by priority when workers run out. Traffic falls into four classes (critical methods, POSTs, GETs, test-mode traffic). Shedding starts with test-mode traffic.

The first two limiters answer "is this caller using more than their share?" The last two answer "is the server out of capacity?" Lesson 9 returns to the second question.

**Cost-based limits** charge each request by its expected cost instead of 1. A token bucket handles cost naturally: a request takes $n$ tokens. LLM APIs charge tokens of text this way (the client side is in *Calling LLM APIs at scale*). Uber's engineering post [From static rate limiting to intelligent load management](https://www.uber.com/blog/from-static-rate-limiting-to-intelligent-load-management/) names the failure when a limiter does not charge by cost. The cost model of their storage quota could not tell a full table scan from a single-row read.

**Per-customer quotas can overbook**, which means that they promise more than the capacity. Google's SRE book gives a backend with 10,000 CPUs. The quotas are 4,000 CPU-seconds per second for Gmail, 4,000 for Calendar, 3,000 for Android, 2,000 for Google+ and 500 for every other user. The total promised is 13,500.

The overbooking is deliberate, since all customers rarely peak together. But as a result, quotas alone cannot prevent overload. A server-side shedder must still exist behind the quotas.

**Animation: Where limits live along one request path**
1. A request crosses several layers before reaching code. Each can refuse it, and the earlier the refusal, the less work is wasted.
2. Early layers see little: the edge knows the source IP, the balancer counts connections. They block floods cheaply but cannot tell a costly request from a cheap one.
3. The gateway knows the authenticated key, so per-customer rate and concurrency limits live here, typically backed by a shared store.
4. Only the service knows its own load: queue delay, CPU, threads in use. Amazon's article says the server makes the most accurate shedding decisions from local information.

Amazon's article lists shedding at every layer:

- load balancer spillover (fast-fail instead of queueing)
- `iptables` connection and per-source limits in the operating system
- API Gateway request rates and AWS WAF at the edge
- the server itself

The article warns that a proxy-level cap such as NGINX `max_conns` is a last resort. Such a cap cannot prioritize, and its in-flight counts can be inaccurate.

> **key:** Rate limits protect against callers who send too often. Concurrency limits protect against requests that are too heavy, or against a server that got slower. Per-caller limits enforce fairness between customers. Server-wide shedding protects capacity. A robust service needs both kinds.

> **tip:** Stripe gives advice for the rollout of a new limiter. Dark launch the limiter first: log what it would block, without blocking. Also keep a kill switch.

**Quiz:** A search API has a per-key limit of 20 requests a second. A new filter suddenly makes a customer's queries slow (from 50 ms to 3 s each). The customer still sends 20 a second. What protects the servers?
A. The rate limit, since the customer is within it
B. Nothing is needed; the rate is unchanged
C. A per-key concurrency limit
D. Increasing the rate limit

*Answer:* C. A per-key concurrency limit. By Little's law, in-flight requests go from 20 x 0.05 = 1 to 20 x 3 = 60. The rate limit does not notice, because arrivals are unchanged. A concurrency limit caps the workers that one customer can occupy.

**Quiz:** Quotas sum to 13,500 CPU-seconds per second on a 10,000-CPU backend. Each customer stays within quota, yet the backend overloads. What is the right reading?
A. Quotas are overbooked by design, so a server-side shedder is still required
B. One customer's quota is set too high
C. Quotas must never exceed capacity
D. The backend has a bug

*Answer:* A. Quotas are overbooked by design, so a server-side shedder is still required. The quotas in the SRE book deliberately sum to more than capacity, because customers rarely peak at once. When several customers do peak, every request is in quota and the backend is still overloaded. Quotas give fairness. Shedding gives protection.

## Lesson 5: Rate limiting across many servers

Here is a small example. A customer may send 100 requests a second. Your API runs on 4 gateway machines behind a load balancer. If each gateway keeps its own counter, which limit does each gateway enforce?

If each gateway allows 100, the customer gets 400. If each allows 25, the total is right only when traffic splits evenly across the gateways. Traffic rarely splits evenly. Connection reuse, sticky routing (sending a client to the same gateway each time) and uneven client counts all skew the split.

**Animation: 100 requests/s from one key, split 40/30/20/10 over 4 gateways**
1. Traffic arriving at each gateway. The customer sends exactly their limit, 100/s in total.
2. Local limits of 25/s each (100 / 4). Gateways 1 and 2 refuse 15 and 5 a second while 3 and 4 have unused room: only 80 of 100 admitted, so a customer within their limit gets errors.
3. One shared counter for the key: all 100 admitted, wherever they land. The price is a round trip to the shared store on every request.

So there are three designs:

1. **Split the limit** locally ($r/N$ per node). This design needs no network calls. It is exact while traffic is even. It is wrong when traffic is uneven, or when $N$ changes during autoscaling.
2. **Central counter** in a shared store such as Redis. This design is accurate under any split. But every request pays a network round trip. The store also becomes a dependency that can fail or become a hot spot.
3. **Hybrid**: a generous local limit absorbs spikes cheaply. A central service enforces the precise limit for each key.

Envoy, a widely used proxy, ships the hybrid design. Its [global rate limiting](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting) calls an external rate limit service over gRPC. The reference implementation of that service is written in Go and backed by Redis.

Envoy sends **descriptors** to the service. A descriptor is a list of key-value pairs, such as the API key and path. The service matches descriptors against configured limits. The docs say that you can use local rate limiting together with global rate limiting, to reduce load on the global service.

The local filter is a token bucket in each proxy. By default, the local filter refuses with 429. Envoy's newer [rate limit quota filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rate_limit_quota_filter) goes further:

1. A central service assigns each proxy a share of the quota.
2. The proxy enforces its share locally and reports its request rates.
3. The service rebalances the shares.

What happens when the central store is slow or down? By default, Envoy's rate limit filter waits 20 ms for the service. Its `failure_mode_deny` option is false by default, so if the call fails, Envoy allows the traffic.

This behavior is **failing open**: the limiter stops protecting, but it does not take the API down with it. **Failing closed** means that the limiter denies requests on error. Failing closed is safer against abuse, but it turns a limiter outage into a full outage. Stripe's post makes the same choice: handle limiter errors so that they do not block requests.

You must also update a central counter atomically, as one step that no other request can interrupt. Consider a check-then-act limiter: it reads the count, checks it against the limit, then writes. The limit is 10 and the count is at 9. Two gateways handle requests for the same key at the same moment:

**Animation: Check-then-act race on a shared counter (limit 10)**
1. Both gateways read the counter before either writes. Each sees 9, below the limit of 10.
2. Both decide to admit and increment. The counter ends at 11: one request over the limit. With 50 gateways racing, the overshoot grows.
3. Fix: increment first and decide from the value INCR returns. Redis executes each command atomically, so exactly one caller sees 10 and the next sees 11 and refuses.

The [Redis INCR docs](https://redis.io/docs/latest/commands/incr/) show rate limiter patterns built this way. The docs also point out a second race: if a client runs INCR but crashes before EXPIRE, the key never expires. Their fix is a short Lua script that Redis runs atomically:

```
-- KEYS[1] = counter key for this caller and window, ARGV[1] = window seconds
local current = redis.call("incr", KEYS[1])
if current == 1 then
  redis.call("expire", KEYS[1], ARGV[1])
end
return current
```
*A fixed-window counter, atomic in Redis. The caller admits the request if the returned value is at most the limit. Note that refused requests still increment the count. So a caller who keeps sending stays locked out until the window ends.*

A token bucket or GCRA has a longer read-compute-write step, so you do it the same way. Use a Lua script, or a module command such as redis-cell's `CL.THROTTLE`, which Redis executes as one step. Redis Cluster spreads keys over shards, but one very hot key still lands on one shard. The *Consistent hashing and hot-key mitigation* course covers how to split hot keys.

> **key:** Per-node limits cost nothing, but they are wrong under skew. A central store is accurate, but it adds latency and a dependency. The common answer is to use both. Make the central update atomic: use INCR and act on its result, or use a script. Decide deliberately whether to fail open or fail closed.

**Predict:** Your 4 gateways each enforce 25 requests per second for a key. During a traffic spike, autoscaling adds 4 more gateways. Nobody changes the config. What is the effective limit for a customer now?

*Answer:* **Up to 200 per second.** Each of the 8 gateways allows 25. A customer whose traffic spreads across all of them gets 8 x 25 = 200. That is double the intended limit, at exactly the moment the system is busiest. To stay correct, recompute split limits from the current node count, or replace them with a shared counter.

**Quiz:** The central rate limit service starts to time out. Your proxies use Envoy's defaults. What do customers see?
A. Every request gets 429
B. Requests pass without global rate limiting
C. Every request gets 503
D. Requests hang until the service recovers

*Answer:* B. Requests pass without global rate limiting. failure_mode_deny defaults to false. So after the default timeout of 20 ms, the filter lets the request through. The API stays up, but the global limit no longer protects it. A local token bucket still caps floods at each proxy.

**Quiz:** A limiter runs `n = GET(key); if n < limit: INCR(key); admit`. Under heavy concurrency, what goes wrong?
A. The key never expires
B. Redis rejects the INCR
C. Nothing; GET and INCR are each atomic
D. Concurrent requests read the same n and all get admitted

*Answer:* D. Concurrent requests read the same n and all get admitted. Each command is atomic, but the pair is not. Between one caller's GET and its INCR, other callers can read the same old value. To remove the gap, decide from the value that INCR returns, or do the whole check in a Lua script.

## Lesson 6: Saying no well: 429, 503, Retry-After and RateLimit headers

A refusal is a message to the caller. A good refusal tells the caller what to do next. Compare two replies to a client that is over its limit. One reply says only `error`. The other says *429 Too Many Requests, Retry-After: 30*.

The first client retries at once and keeps sending requests. The second client waits 30 seconds. The difference is a few bytes of headers.

HTTP has two status codes for this, and they have different meanings:

- **429 Too Many Requests** ([RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html)): "the user has sent too many requests in a given amount of time". The caller is over *their* limit. The RFC says the response MAY include a `Retry-After` header. The RFC also says that it does not define how the server identifies the user or counts requests.
- **503 Service Unavailable** ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)): the server "is currently unable to handle the request due to a temporary overload or scheduled maintenance". The *server* is out of capacity, whoever is asking.

The `Retry-After` value is either a number of seconds or an HTTP date.

gRPC has the same split in its [status codes](https://grpc.io/docs/guides/status-codes/). `RESOURCE_EXHAUSTED` means "some resource has been exhausted, perhaps a per-user quota". `UNAVAILABLE` is for a service that cannot handle the call right now. The guidance says to use `UNAVAILABLE` when the client can retry only the failing call. Netflix's concurrency-limits library, which lesson 10 uses, rejects excess gRPC calls with `UNAVAILABLE`. The library rejects excess servlet requests with 429.

**Animation: A client over its limit, then a server under overload**
1. A normal call. The gateway checks the key's quota, forwards it, and returns the remaining quota so a careful client can pace itself.
2. Over quota. The gateway answers without touching the service: 429 with Retry-After. This refusal costs almost nothing.
3. Thirty seconds later the client is within quota, but the service itself is overloaded and sheds the call with 503. This is about the server, not the caller.

Many APIs also send headers such as `X-RateLimit-Remaining`. But those headers are conventions, and their meanings vary. The IETF HTTP API working group has a draft, [RateLimit header fields for HTTP](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/), that standardizes two fields. The draft is still an Internet-Draft, so check its current state before you depend on details:

- `RateLimit-Policy` describes quota policies. For example, `burst;q=100;w=60,"daily";q=1000;w=86400` is a policy named burst with a quota of 100 per 60 s, and a daily policy of 1,000 per 86,400 s.
- `RateLimit` reports what is left. For example, `default;a=50;w=30` means 50 units are available in the current 30 s window.

The draft also gives two rules:

- When a response carries both Retry-After and RateLimit fields, Retry-After should not point earlier than the end of the window.
- Servers should avoid advertising a large quota over a tiny window, because that would invite a burst.

The second rule echoes lesson 3: whatever you tell clients becomes their burst.

Where the refusal happens decides what the refusal costs. Amazon's article says that rejections should be as cheap as possible. The article warns that an accidental log line or socket setting can make rejections expensive. Return the error before you parse the body, before authentication work where safe, and before you take locks.

Log refused requests in aggregate (client, operation, count), not one full log line each. Keep refused requests out of latency metrics. Amazon notes that a service that sheds 60% of its traffic can look fast, because its errors are fast.

> **key:** Use 429 when this caller is over its limit. Use 503 when the server is out of capacity. Send Retry-After with both. Clients treat the two codes differently: a 429 tells this client to slow down, and a 503 tells everyone that the server is in trouble. Many clients retry 503 automatically, so Retry-After matters even more there.

> **tip:** How clients should react belongs to the clients. That includes exponential backoff, jitter, retry budgets, honoring Retry-After and the SRE book's adaptive client-side throttling. See *RPC in practice: deadlines, retries, hedging and idempotency keys* and the client limiter in *Calling LLM APIs at scale*.

**Quiz:** Your service is healthy, but one customer's batch job exceeds its per-key quota. Which response fits best?
A. 429 Too Many Requests with Retry-After
B. 503 Service Unavailable
C. 500 Internal Server Error
D. 200 with an empty body

*Answer:* A. 429 Too Many Requests with Retry-After. The problem is the usage of this caller, not the capacity of the server. A 429 says so, and Retry-After tells the job when to continue. A 503 would wrongly tell every client that the service is down.

**Quiz:** After you add shedding, your p99 latency dashboard improves from 900 ms to 40 ms during an incident. Yet customers report failures. What is the likely reason?
A. The shedder is broken
B. Customers are using old clients
C. The latency metric counts fast 503s, which hides slow successful requests
D. The dashboard samples too rarely during incidents

*Answer:* C. The latency metric counts fast 503s, which hides slow successful requests. Rejections return in microseconds. If you mix them into the latency histogram, they lower the percentiles. The percentiles drop even while successful requests are slow and many requests fail. Track latency for successes separately, and track the rejection rate on its own.

## Lesson 7: Backpressure: bounded queues and slowing the producer

Here is a small example. A producer generates 200 items as fast as it can. A consumer handles 100 items a second. With an unbounded queue between them, the producer finishes at once and the queue holds all 200 items.

Now scale that example up to a log shipper or a message pipeline that runs for hours. The queue grows to gigabytes of memory. Every item in the queue is old. A crash loses all of them.

When a consumer is slower than its producer, only three things can happen to the excess:

- **Buffer** the excess: memory grows.
- **Drop** the excess: shed load.
- **Slow the producer**.

The third option is **backpressure**. The consumer's slowness moves back upstream until it reaches someone who can wait, throttle or refuse. A bounded queue is the simplest way to get backpressure: when the queue is full, an attempt to put another item blocks.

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
*Python's asyncio.Queue: with a maxsize of 0 or less, the queue is unbounded. Otherwise, await put() waits while the queue is full.*

```
maxsize=0
producer done after 0.00 s
consumer done, peak queue 200
maxsize=10
producer done after 2.17 s
consumer done, peak queue 10
```
*Real output from one run. The producer time varies by machine and run (about 2.2 to 2.6 s in our reruns). With a bound, the producer must keep to the consumer's pace. It finishes about when the consumer handles item 190, and memory stays at 10 items.*

**Animation: Backpressure travels upstream**
1. Steady state: the producer is slower than the consumer, the queue is nearly empty and only smooths small bursts.
2. The database slows down, so the consumer slows. The queue fills to its bound. Nothing has been dropped yet, and memory is capped.
3. With the queue full, the producer's put blocks. It stops reading from its own input, so its input fills in turn: the slowdown moves one hop upstream.
4. At the edge, something must refuse or wait: a TCP receive window closing, a 503 or 429 to the client, or a Kafka topic absorbing the backlog as lag.

The same idea appears at every layer under different names:

- **TCP flow control**: the receiver advertises a receive window. The sender may not have more unacknowledged bytes in flight than that window (see *TCP/IP for engineers: sockets, handshakes, flow and congestion control*).
- **Reactive Streams** is the JVM standard behind several streaming libraries. A subscriber MUST signal demand with `request(n)` to receive items. A publisher may never send more items than the subscriber requested.
- **Credit-based flow control** in Flink: receivers grant one credit per free buffer (taught in *Stream processing: logs, Kafka, Flink and exactly-once*).

A bound needs a size. Google's SRE book does the arithmetic in the chapter *Addressing Cascading Failures*. Take a queue ten times the thread count, and 100 ms per request. A request that arrives at a full queue waits for ten rounds and takes 1.1 s, mostly waiting. For steady traffic, the book suggests queues of 50% or less of the thread pool size.

Size the queue from the latency budget with Little's law. 8 workers at 10 ms each serve 800 requests a second. Suppose a request may spend at most 50 ms in the server. Then 40 ms of that budget is left for waiting. 40 ms times 800 per second means that at most 32 requests should wait.

$$
\text{queue bound} \approx \text{throughput} \times (\text{latency budget} - \text{service time})
$$

> **warn:** An unbounded queue is not a buffer. It is a delayed outage. An unbounded queue hides overload until memory runs out or every item in it is stale. Every queue in a request path needs a bound, and a plan for when the queue is full.

> **key:** Backpressure turns "too much work" into "slower producers" instead of "more memory". Backpressure works when the producer can wait. Some producers cannot wait, such as users who leave after a timeout. Then you must shed the excess, which is the subject of the next lessons.

**Predict:** A web server pulls requests into a bounded queue of 1,000 for 50 worker threads. Each request takes 100 ms. Under overload, what latency does a request at the back of the queue see?

*Answer:* **About 2.1 s.** 50 workers clear 50 requests every 100 ms.

So 1,000 queued requests take 20 rounds (2.0 s) before the last one starts. Serving the last one takes 0.1 s more. If clients time out at 1 s, the back half of the queue is pure waste. Someone sized this bound by memory, not by the latency budget. For a 1 s budget, a bound near (budget minus service time) x throughput would be 0.9 s x 500 requests/s = 450. A tighter budget gives a far smaller bound.

**Quiz:** A Reactive Streams subscriber has called request(5) and received 5 items. What may the publisher do next?
A. Wait until the subscriber requests more
B. Send more items, buffering is the subscriber's job
C. Drop the subscription
D. Send items at a slower rate

*Answer:* A. Wait until the subscriber requests more. The specification says the number of items signalled must never exceed the total requested. Demand sets the pace, not the speed of the publisher. That rule is backpressure built into the protocol.

**Quiz:** Which situation can backpressure alone not fix?
A. A batch importer reading files faster than a database can write
B. A log shipper sending to a slow indexer
C. Interactive users who abandon a request after 2 s, arriving faster than capacity
D. A Kafka consumer that falls behind

*Answer:* C. Interactive users who abandon a request after 2 s, arriving faster than capacity. Backpressure works when the source can wait, and files, logs and a Kafka topic can wait. You cannot slow users who have a deadline. If you hold their requests, they only time out. You must refuse (shed) excess interactive traffic instead.

## Lesson 8: Which request to serve: deadlines, CoDel and LIFO

A bounded queue caps memory. But under sustained overload the queue is always full, and every request in it waits the maximum time. Lesson 1 showed the worst case. First-in, first-out (FIFO) order serves the oldest request first. Under overload, the oldest request is the one whose caller has most likely given up already. This lesson is about **queue discipline**: which waiting request to serve, and which to drop.

The first rule is to respect deadlines. The SRE book says that servers often spend resources on requests that have already exceeded client deadlines. In the book's words, "you don't get credit for late assignments with RPCs". Set deadlines high in the stack and propagate them, so every call in the tree shares the same absolute deadline. The server should check the remaining time before it starts work.

Amazon's article says the same: put an upper bound on queue time, and drop requests that are too old. *RPC in practice* covers how to propagate deadlines and cancellation.

A deadline check alone was not enough in lesson 1. The queue settled slightly under the deadline, so requests passed the check and then finished late. We need a signal that says "this queue is standing, not just bursting". Network routers had the same problem with packets. Their answer was **CoDel** (Controlled Delay, [RFC 8289](https://www.rfc-editor.org/rfc/rfc8289.html), by Kathleen Nichols, Van Jacobson and colleagues).

CoDel measures **sojourn time**: how long each item spent in the queue. It does not measure queue length. The key idea is to look at the *minimum* sojourn time over an interval.

A burst makes some items wait. But if the queue empties at any point in the interval, the minimum is near zero. That is a **good queue** that absorbs bursts. Suppose even the luckiest item in a whole interval waited more than the target. Then the queue never drains, and it is a standing **bad queue**.

The RFC's constants are a TARGET of 5 ms and an INTERVAL of 100 ms, chosen for Internet round-trip times (RTT). TARGET should ideally be 5 to 10% of the RTT.

$$
\text{next drop time} = t + \frac{\text{INTERVAL}}{\sqrt{\text{count}}}
$$
*In the dropping state, RFC 8289 CoDel drops again sooner each time, until sojourn time falls below TARGET. Here count is the number of drops so far. The square root matches how TCP throughput depends on drop rate.*

Meta's C++ library folly applies the idea to RPC servers in its [Codel](https://github.com/facebook/folly/blob/main/folly/executors/Codel.h) class, with a simpler rule. The defaults are a 5 ms target delay and a 100 ms interval. The rule has two steps:

1. At the end of each interval, folly marks the server overloaded if the minimum queueing delay in that interval exceeded the target.
2. While the server is overloaded, it drops any request whose queueing delay exceeds twice the target (10 ms).

A source comment says that "in our experience a different scheme works better for services" than CoDel's increasingly frequent drops.

The other control is order. **LIFO** (last in, first out) serves the newest request first. Under overload, the newest request is the one whose caller is most likely still waiting. The SRE book suggests a switch from FIFO to LIFO, or the use of CoDel. The goal is to avoid processing requests that are unlikely to be worth it.

Uber's post describes **adaptive LIFO**: FIFO under normal load, LIFO under pressure. Facebook described both adaptive LIFO and the server-side CoDel variant above in Ben Maurer's 2015 ACM Queue article *Fail at Scale*. Pure LIFO is unfair in a burst, because the server may never serve the oldest requests. So systems combine LIFO with a drop rule.

We compare three policies in the simulation from lesson 1 (one worker, 10 ms mean service time, 1 s client timeout, 120 s per run):

- FIFO that serves everything.
- LIFO that serves everything.
- CoDel in the folly style, with FIFO order.

Our requests take 10 ms on average, so we scale CoDel to a 20 ms target and a 200 ms interval. With folly's 5 ms default, the CoDel run at 0.8x load dropped 9 requests a second that it could have served (goodput 71.2 of 80). At 20 ms, it dropped 2.7.

**Animation: Simulated: FIFO vs LIFO vs CoDel under overload**
1. Goodput (replies within 1 s, per second) at 1.2x load. FIFO collapses; LIFO keeps the server useful; CoDel keeps 95% of capacity while dropping 26 requests a second.
2. p99 latency of successful replies at 1.2x, in ms. LIFO's lucky requests are fast, but the ones that wait behind newer arrivals wait long: p99 576 ms. CoDel keeps p99 at 176 ms.
3. Largest queue at 2x load. FIFO and LIFO both keep every abandoned request, over 12,000 after 120 s. CoDel's drops keep the queue at 66.

So LIFO alone fixes goodput, but not memory or fairness. CoDel bounds the queue and the latency tail, but gives up a few percent of goodput to drops. In this simple model, adaptive LIFO on top of CoDel did not improve on plain CoDel, so we left it out of the chart. Its benefit in the sources is in bursts: there, the fresh requests at the back of a queue are the ones still worth serving. DAGOR, in lesson 11, uses the same signal as CoDel to detect overload: queueing time, not queue length.

> **key:** Watch queueing time, not queue length, because queueing time is in the units of the deadline. Under overload, the oldest request is the least valuable one. So drop requests that have waited too long, and serve the fresh ones first.

> **warn:** A target that you copy from another system is risky. CoDel's 5 ms suits packets on Internet paths, and folly's default suits its services. For 10 ms requests, folly's default dropped 11% of traffic at 80% load in our simulation. Scale the target to your service time and deadline, and verify the target with a load test.

**Quiz:** Over one 100 ms interval, a burst makes a queue's sojourn times range from 0.2 ms to 40 ms. CoDel's target is 5 ms. Does CoDel consider the queue standing?
A. Yes, because the maximum exceeded 5 ms
B. Yes, because the average is probably above 5 ms
C. It depends on the queue length
D. No, because the minimum (0.2 ms) is below the target

*Answer:* D. No, because the minimum (0.2 ms) is below the target. CoDel uses the minimum over the interval. A minimum below the target means the queue drained at some point. That was a burst that the queue absorbed: the good queue. CoDel starts to drop only if even the shortest wait in an interval exceeds the target.

**Quiz:** Why does LIFO help goodput under overload with client timeouts?
A. It serves requests faster
B. The newest requests are the ones whose callers are still waiting
C. It uses less memory
D. It is fairer to all clients

*Answer:* B. The newest requests are the ones whose callers are still waiting. Under sustained overload, FIFO serves the oldest request, whose caller has probably stopped waiting. LIFO serves the newest request, which can still meet its deadline. LIFO is not faster, does not use less memory, and is less fair. That is why systems pair LIFO with a rule that drops old requests.

## Lesson 9: Load shedding by priority: what to drop first

A tiny example. A checkout service can handle 100 requests a second. It receives 120: 20 payment confirmations, 40 cart views, 30 recommendation widgets and 30 nightly batch exports. Something must go.

If the service refuses 20 requests at random, it fails 3 or 4 payments a second. If it refuses the batch exports first, no user sees a failure at all. The batch can run again in an hour. **Load shedding** is refusing work on purpose when the server is out of capacity. The whole skill is in choosing which work.

Google's SRE book (*Handling Overload*) tags every request with a **criticality**. The caller sets it, and every RPC made for that request carries the same value:

- `CRITICAL_PLUS`: the most important requests. A failure has serious impact that users see.
- `CRITICAL`: the default for production jobs. Users see a failure, but the impact is less severe.
- `SHEDDABLE_PLUS`: callers expect partial unavailability. Batch jobs use this class by default, because they can retry minutes or hours later.
- `SHEDDABLE`: callers expect frequent partial unavailability and occasional full unavailability.

As utilization nears its limits, the backend starts to reject requests by criticality. More critical requests have a higher threshold, so sheddable work goes first. In the example below, payments are `CRITICAL_PLUS`, cart views are `CRITICAL` and recommendations are `SHEDDABLE_PLUS`. Batch exports are `SHEDDABLE`, the lowest class, because they can run again later.

**Animation: Strict priority shedding, capacity 100 requests/s**
1. Percent of each class admitted. At 0.96x (demand 16, 32, 24, 24 per second, 96 in total) everything fits.
2. At 1.2x (20, 40, 30, 30): the lowest class absorbs the whole cut, keeping 10 of 30 a second (33%). Every user-facing request is served.
3. At 1.8x (30, 60, 45, 45, 180 in total): SHEDDABLE is fully shed and SHEDDABLE_PLUS keeps 10 of 45 (22%).
4. At 2.4x (40, 80, 60, 60): even CRITICAL is cut to 60 of 80 (75%). Priorities buy time, not capacity; past this point you need more servers or degraded answers.

The figure is a simplified model: strict priority with an exact capacity of 100. Real shedders do not know capacity exactly. They use thresholds on a load signal instead.

The SRE book's main signal is the **executor load average**. This average counts the active threads (running or ready to run) and smooths the count with exponential decay. Rejection starts once the average exceeds the number of processors. You can combine the executor load average with CPU utilization against the reserved CPUs and with memory pressure. Queueing time from lesson 8 is another good signal, because it uses the same units as the deadline.

Who gets priority is a product decision. Amazon's article gives examples:

- Load balancer health-check pings come first. The load balancer removes a server that misses them. Each removal shrinks the fleet during a brownout and overloads the remaining servers.
- Human traffic comes before crawlers. You can move crawler traffic off-peak.
- In a multi-step API, `end()` comes before `start()`, so clients can finish work they already began. Later pages of a paginated listing come before first pages.
- A client's traffic within its quota comes before the part of its burst that exceeds its throttle limit.

Stripe's worker shedder from lesson 4 uses four classes: critical methods, POSTs, GETs and test-mode traffic. The shedder starts with test mode.

Within a priority class, you still must choose *which* users to cut. Random shedding spreads small failures over everyone. WeChat's DAGOR system (lesson 11) takes a different approach. DAGOR gives each request a **user priority** from a hash of the user id, so it sheds the same users consistently. DAGOR also changes the hash function every hour, so no user is always the one cut.

Another answer is fair queuing between tenants. Kubernetes [API Priority and Fairness](https://kubernetes.io/docs/concepts/cluster-administration/flow-control/) gives each priority level its own share of concurrency. Inside a level, the feature uses shuffle sharding and fair queuing, so a high-volume flow cannot starve low-volume ones. API Priority and Fairness rejects the excess with 429.

Shedding can also mean doing less instead of nothing. The SRE book calls this approach **graceful degradation**: search a subset of the data, use a cheaper ranking, or return cached or partial results. The book gives three warnings:

- Degradation should trigger rarely and stay simple.
- "the code path you never use is the code path that (often) doesn't work", so teams should exercise the degraded path regularly.
- Degradation needs a kill switch.

> **key:** Tag every request with a priority at the edge. Propagate the priority on every downstream call. Shed from the bottom: batch and prefetch go before user-facing work, and health checks never go. Priorities let a 2x overload hurt nobody important for a while. They do not create capacity.

> **warn:** Health checks must be cheap and must bypass the shedder. They must also reflect the server's real ability to serve. If a shedding server fails health checks, the load balancer removes it. The server's load then moves to its peers, and the failure can cascade.

**Predict:** A service at 1.3x overload sheds strictly by priority. The service fully sheds batch jobs, which are SHEDDABLE. The batch jobs retry every 10 seconds with no backoff. What happens to the overload?

*Answer:* **It gets worse.** Every refused batch request comes back 10 seconds later, on top of new batch work. So batch demand grows while the overload lasts. Strict priority keeps critical work safe as long as shedding is cheap. But the cost of refusing keeps rising, and eventually that cost hurts everyone.

Shed work needs a retry budget and backoff. The server can help with a long Retry-After or an explicit "overloaded, don't retry" signal, like the one in lesson 11.

**Quiz:** Which request should a shedding web server refuse last?
A. Search crawler fetch
B. First page of a product listing
C. Load balancer health-check ping
D. Batch analytics export

*Answer:* C. Load balancer health-check ping. If health checks fail, the balancer removes the server. Its traffic moves to other servers, which may then overload too. Amazon's article puts these pings first. You can move crawler traffic or retry batch traffic later.

**Quiz:** A team wants to shed load randomly at 20% during overload rather than by priority, to be fair to everyone. What is the main drawback?
A. Payments lose 20% too, while batch work keeps its share
B. Random shedding costs more to compute
C. A server cannot implement random shedding
D. Random shedding sheds too little

*Answer:* A. Payments lose 20% too, while batch work keeps its share. Random shedding spreads harm evenly. Critical requests fail at the same rate as batch jobs that could have waited. Priority shedding concentrates the cut on work that tolerates it.

## Lesson 10: Adaptive concurrency limits: let latency set the limit

Lessons 4 and 9 needed a number: how many requests in flight, or what load, is "too much"? Hand-tuned numbers go stale.

Netflix's [concurrency-limits](https://github.com/Netflix/concurrency-limits) README describes the usual approach. Teams load test to find the tipping point and set a token-bucket limit somewhere below it (the README says, for example, 75%). The README also explains why this approach fails: in autoscaled systems, the number quickly goes out of date. Instead, the README proposes to measure the limit continuously. It treats a service's concurrency limit like a TCP congestion window.

A TCP sender does not know the network's capacity either. The optional *TCP/IP for engineers* course covers congestion control in depth. The sender probes: it grows the window while things go well and cuts the window on a sign of congestion. The **AIMD** rule (additive increase, multiplicative decrease) adds a little per success. In TCP, the increase is about one segment per round trip. On loss, AIMD multiplies the window by a factor below 1.

For a server, a loss is a timeout or a rejected request. The window is the number of requests allowed in flight. Little's law ties the window to the familiar units: the limit equals throughput times latency.

```
if (didDrop || rtt > timeout) {
    currentLimit = (int) (currentLimit * backoffRatio);   // default 0.9
} else if (inflight * 2 >= currentLimit) {
    currentLimit = currentLimit + 1;
}
return Math.min(maxLimit, Math.max(minLimit, currentLimit)); // defaults 20 and 200
```
*The update in Netflix's AIMDLimit, which runs on each completed request. The limit only grows when at least half of it is in use, so an idle server does not inflate its limit.*

Loss is a late signal: by the time requests time out, queues are long. **Delay-based** limiters react to rising latency instead. The README's Vegas limit takes its name from TCP Vegas. The Vegas limit estimates the queue from the ratio of the minimum round-trip time seen (no queueing) to the current one. If the estimated queue is below alpha (typically 2 to 3), the limiter raises the limit by 1. If the queue is above beta (typically 4 to 6), the limiter lowers the limit by 1.

$$
\text{queue} \approx L \left(1 - \frac{\text{minRTT}}{\text{sampleRTT}}\right)
$$
*With limit L = 20, minRTT 10 ms and sampleRTT 12.5 ms, the estimated queue is 20 x 0.2 = 4 requests.*

Envoy's [adaptive concurrency filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/adaptive_concurrency_filter) uses a **gradient** instead of a step. At regular intervals, the filter computes a gradient from the ideal latency and the measured latency. Then the filter scales the limit by the gradient:

$$
\text{gradient} = \operatorname{clamp}\left(\frac{\text{minRTT} + B}{\text{sampleRTT}}, 0.5, 2\right), \quad B = \text{minRTT} \times \text{buffer}, \quad L_{new} = \text{gradient} \times L_{old} + \sqrt{\text{gradient} \times L_{old}}
$$
*sampleRTT is a percentile of recent latencies (p50 by default). Envoy's source clamps the gradient to between 0.5 and 2, so one update at most halves or doubles the limit before headroom. Envoy takes the square-root headroom from the scaled limit. Buffer defaults to 25%.*

**Animation: Envoy gradient rule: next limit vs measured latency**
1. minRTT 10 ms, buffer 25%, limit 100. At sampleRTT 20 ms the gradient is 12.5/20 = 0.625, so the next limit is 62.5 plus headroom sqrt(62.5), about 70: latency doubled, so the limit drops.
2. At 12.5 ms (minRTT plus the buffer) the gradient is 1 and only the headroom of 10 is added: the limit grows slowly while latency stays within 25% of the minimum.
3. Buffer 0: the gradient drops below 1 as soon as sampleRTT exceeds minRTT. At 20 ms it reaches 0.5, the floor Envoy clamps to, so the next limit is 50 + sqrt(50), about 57, and the curve stays flat beyond that.

The gradient needs minRTT, the latency with no queueing. Envoy measures minRTT again at regular intervals. During each measurement, Envoy pins the limit to a small `min_concurrency` (3 by default) and samples 50 requests by default. Envoy adds jitter (15% of the interval by default), so a fleet does not measure at the same moment. The docs warn that 503s can rise during that window. Rejected requests get 503 by default, and the status is configurable.

Newer Envoy releases also offer an opt-in EWMA controller. The EWMA controller learns its latency baseline from completed requests, instead of pinning the limit low to measure minRTT again. These releases also offer a separate `min_concurrency_limit` floor.

We simulated both rules in front of a server with 8 workers at 10 ms mean per request (capacity 800 per second). The offered load was 1,200 per second, and capacity halved to 400 at t = 20 s. A reply counts as good within 100 ms. AIMD uses a 50 ms timeout as its drop signal and a minimum limit of 4. The gradient uses a fixed 10 ms minRTT, a 25% buffer and p50 over 100 ms windows. We chose these values ourselves, for a simplified model.

**Animation: Simulated goodput (replies/s within 100 ms), 5 s windows**
1. No limit: the queue grows from the start; goodput is 60/s in the first window and zero after, with median latency reaching 15 s.
2. AIMD: about 740 to 766 a second, then about 343 to 375 after capacity halves. Applied per completion its limit swings between 4 and about 100; Netflix's examples wrap limits in a windowed sampler to smooth this.
3. Gradient: 773 to 800 a second at a median of about 17 ms, then 384 to 410 after the halving, its limit falling from about 17 to about 9 on its own.

> **key:** An adaptive limit learns the right in-flight count from the server's own latency. The limit grows while latency stays near its minimum. The limit shrinks when latency rises or requests time out. So the limit follows capacity changes (a slower dependency, fewer cores, a deploy), and nobody has to retune a number.

> **warn:** Delay-based limits depend on minRTT. If latency rises for reasons queueing does not explain, such as a cache flush or a slower dependency, the limiter shrinks anyway. Also, a stale minRTT that is too low keeps the limit too tight. For these reasons, Envoy measures minRTT again at regular intervals, and the README's Gradient2 tracks long and short averages instead.

**Quiz:** A server's limit is 100, minRTT is 10 ms, buffer is 25%, and the p50 latency is 50 ms. What next limit does Envoy's gradient rule set?
A. 30
B. 72.5
C. 135
D. 57

*Answer:* D. 57. The raw gradient is (10 + 2.5) / 50 = 0.25. But Envoy clamps the gradient to at least 0.5, so the scaled limit is 0.5 x 100 = 50. Add headroom sqrt(50), about 7.1, and round down to get 57. The unclamped formula would give 30 (25 plus headroom 5). The clamp lets one update at most halve the limit.

**Quiz:** Why does Netflix's AIMDLimit only increase the limit when inflight x 2 >= limit?
A. To save CPU
B. So that a lightly loaded server does not grow its limit to the maximum without ever testing it
C. Because TCP does the same
D. To make the limit decrease faster

*Answer:* B. So that a lightly loaded server does not grow its limit to the maximum without ever testing it. If a server uses 10 of a 100 limit, successes say nothing about whether 101 would be safe. Without the check, the limit would drift to its maximum during quiet periods. Then the limit would give no protection when a spike came.

## Lesson 11: Overload control across a service graph: DAGOR and Breakwater

A tiny example. A user's request to service A calls service M twice, say to decrypt and later to encrypt. M is overloaded and must refuse half its calls. If M picks at random, each call gets through with probability 0.5. The user's task needs both calls, so only $0.5 \times 0.5$, or 25%, of tasks succeed. The other first calls become wasted work.

If M instead refuses the *same* half of the tasks on both calls, 50% of tasks succeed with the same capacity.

**Animation: Task success when M admits half its calls (simplified model)**
1. Independent random shedding: a task needing k calls succeeds with probability 0.5 to the power k.
2. Consistent shedding by task priority: admitted tasks get all their calls through, so success stays at 50% whatever k is.

The DAGOR paper ([Overload Control for Scaling WeChat Microservices](https://arxiv.org/abs/1806.04075), Zhou and colleagues, SoCC 2018) calls this problem **subsequent overload**. Subsequent overload means more than one overloaded service on a path, or one overloaded service that the same task calls several times. At the time, WeChat's backend ran more than 3,000 services on over 20,000 machines. The paper reports that DAGOR had been in use there for five years.

DAGOR's mechanism, from the paper:

1. **Priorities at the entry.** An entry service gives each request two priorities. The **business priority** comes from a table of action types. In the paper, login ranks highest, then WeChat Pay above instant messaging, and instant messaging above Moments, the feed. The **user priority** comes from a hash of the user id, and the hash function changes every hour. Every downstream request inherits both priorities, so all services shed the same tasks.
2. **Detect overload by queueing time.** Each server tracks the average time that requests wait before processing starts. The server refreshes this average every second or every 2,000 requests. WeChat's default task timeout is 500 ms. With that timeout, overload means an average queueing time above 20 ms.

3. **Adapt the admission level.** If the server is overloaded, it admits 5% fewer requests in the next window. If the server is not overloaded, it raises the target by 1% of incoming requests. A histogram of recent requests by priority turns that target into a priority threshold.
4. **Shed upstream.** Each server piggybacks its current admission level on its responses. Callers then drop the requests that the server would reject. They drop these requests locally, before they send them.

**Animation: DAGOR: shared priorities and admission levels sent upstream**
1. The entry service tags the request with a business priority B (from the action) and a user priority U (hash of user id). Both travel with every downstream call.
2. M's average queueing time passes 20 ms. It raises its admission level so it admits about 5% fewer requests in the next window, rejecting lower (B, U) first.
3. M returns its admission level on every response. A and C learn it and drop requests below it locally, so doomed calls never reach M.
4. Because every service compares the same (B, U), a task admitted by M on its first call is admitted on its second too: no wasted half-finished tasks.

At microsecond scale, the costs change. **Breakwater** ([Overload Control for µs-scale RPCs with Breakwater](https://www.usenix.org/conference/osdi20/presentation/cho), Cho and colleagues, OSDI 2020) targets microsecond-scale RPCs. These RPCs are so short that telling a client no, or dropping a request, costs about as much as serving the request. The Breakwater server issues **credits**. A credit is permission to send one request. The server issues credits based on its own queueing delay, much like Flink's credit-based backpressure.

Breakwater does not spend an extra round trip to learn about demand:

- The server assumes that clients have unmet demand. When it is not overloaded, it issues extra credits (**demand speculation**).
- Clients and the server piggyback demand and credits on requests and responses.
- When that overcommitment causes a burst, the server drops requests with active queue management.

The paper reports results for a demand spike to 1.4x capacity. In that test, Breakwater converges in under 20 ms without congestion collapse. DAGOR takes 500 ms to recover, and SEDA takes 1.58 s.

Two interactions decide whether all of this works in production:

- **Retries.** If a client retries a shed request immediately, the load comes back. The course *Root cause analysis: from correlated alerts to the actual cause* covers retry amplification across layers and the metastable failures it causes. In a metastable failure, the system stays down after the trigger is gone. The SRE book's rule is that only the layer directly above the rejecting layer should retry. When the whole datacenter is overloaded, a backend can answer "overloaded; don't retry".
- **Autoscaling.** Amazon's article warns about a shedder and a CPU-based autoscaler that target the same CPU level. Shedding keeps CPU down, so the autoscaler gets no signal or a late one. Then the fleet does not grow when it should.

> **key:** In a service graph, shed consistently and early. Give each task one priority at the entry and propagate it, so every service drops the same tasks. Let overloaded services tell their callers their admission level, so callers never send doomed work.

**Predict:** Service M is overloaded and sheds by consistent priority. A team adds a cache in service A, in front of M. The cache serves 30% of calls without reaching M. Does DAGOR's admission level at M need to change for those cached calls?

*Answer:* **No, and A should not shed the cached calls at all.** Admission levels are about M's capacity. A call that A can answer from its own cache costs M nothing. So A should apply M's admission level only to the calls that it sends to M. If A shed cached work, it would refuse users for no capacity gain. A cost-blind limiter makes the same mistake when it sheds cheap requests.

**Quiz:** Why does DAGOR change the user-priority hash function every hour?
A. To shed the same users consistently within an hour, but not always the same users
B. To spread load across servers
C. To prevent hash collisions
D. To stop users from gaming their priority

*Answer:* A. To shed the same users consistently within an hour, but not always the same users. A fixed hash would always shed the same unlucky users during every overload. An hourly rotation keeps a user's experience consistent for a while, so their multi-step tasks succeed or fail as a unit. Over time, the rotation also spreads the harm across users.

**Quiz:** A task calls an overloaded service 3 times, and the service sheds 30% of calls independently at random. What fraction of tasks succeed?
A. 70%
B. About 49%
C. 91%
D. About 34%

*Answer:* D. About 34%. Each call succeeds with probability 0.7, so all three succeed with 0.7 x 0.7 x 0.7 = 0.343, about 34%. Yet the service admits 70% of calls. The other admitted calls go to tasks that fail anyway. Consistent shedding by task would let 70% of tasks succeed.

## Lesson 12: Lab: protect a simulated service in layers

Now we put the pieces together. One service has 8 workers at 10 ms mean per request, so about 800 requests a second. Three clients call it:

- **web**, interactive and critical: 300 requests a second.
- **batch**, sheddable: 300 a second.
- **scraper**, sheddable, one API key: 1,000 a second.

Total demand is 1,600 a second, twice capacity. Every client gives up after 200 ms. We add protection one layer at a time. For each layer, we measure goodput per client: replies within 200 ms, per second.

The layers:

1. **none**: one FIFO queue, everything admitted.
2. **bucket**: a per-key token bucket, 400 a second with burst 40. The bucket refuses with what would be a 429 (lessons 2 and 3).
3. **bucket + deadline**: also skip requests that already waited past 200 ms when a worker takes them from the queue (lesson 8).
4. **bucket + priority limit**: instead of the deadline check, a concurrency limit of 24 in flight. The server admits sheddable requests only while fewer than 18 are in flight, which keeps 25% for critical work. This layer uses lessons 4, 9 and 10, in the style of Netflix's partitioned limits.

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

Read the last row closely. The critical client gets full service, and the server runs at capacity. The two sheddable clients split the rest, but not evenly. The scraper sent more, so more of its requests found a free slot. Whether that split is right is a policy question. If batch should win over the scraper, the scraper's key needs a lower rate, or the shedder needs per-key fairness within a priority class.

**Predict:** Change the scraper's bucket from 400 to 150 requests a second, keeping everything else from layer 4. Predict web, batch and scraper goodput, and the total.

*Answer:* **web 298.2, batch 287.3, scraper 142.0, total 727.5** (real output of the same simulation with that one change). Batch now gets nearly all it asks for. But total goodput fell from 795 to 727. Demand after the buckets is 300 + 300 + 150 = 750, below capacity. So the server now sits partly idle while the bucket refuses the scraper.

A tighter static limit buys fairness at the cost of unused capacity. That trade-off is the argument for adaptive limits.

> **key:** Each layer answers a different question. Per-key rate limits: is this caller over its share? Concurrency limits and queue bounds: can this server finish the request in time? Priorities: whose request matters most when it cannot? Only all three together kept goodput near capacity and the critical client whole.

> **tip:** Extend the lab: replace the fixed limit 24 with the gradient rule from lesson 10, halve the workers mid-run, and check that web stays whole. Then make shed batch requests retry after 1 s and watch what happens to the total.

To use these ideas on a real service:

1. Define goodput from the caller's side: success within the deadline. Measure goodput separately from the latency of successes and from the rejection rate.
2. Put per-key rate limits at the gateway (GCRA or a token bucket, atomic in a shared store). Decide whether they fail open or fail closed.
3. Bound every queue by the latency budget. Drop by queueing time (CoDel-style), not by length.
4. Tag priority at the edge, propagate it, and shed from the bottom. Never shed health checks.
5. Prefer adaptive concurrency limits over hand-tuned numbers.
6. Return 429 or 503 with Retry-After, and keep the refusal cheap. Make sure clients have retry budgets.
7. Load test past the breaking point. Amazon's article warns about a service that nobody has tested to where it breaks, and far beyond. Such a service will likely fail in the least desirable way possible.

**Quiz:** In layer 2, the token bucket limits the scraper to 400 a second. Yet total goodput is only 21.5. What is missing?
A. A smaller burst size
B. A faster scraper
C. Protection based on the server's capacity
D. A sliding window instead of a token bucket

*Answer:* C. Protection based on the server's capacity. Per-key limits still admit 1,000 a second into an 800 a second server. Per-key limits enforce fairness between callers, but their sum can exceed capacity, as the SRE book's quotas did. Something must cap admitted work by what the server can finish in time: a concurrency limit, a bounded queue or a shedder.

**Quiz:** Why did layer 4 serve the web client almost perfectly while layer 3 did not?
A. Layer 4 used LIFO
B. Layer 4 refused excess on arrival and kept slots for critical work
C. Layer 4 had more workers
D. Layer 4 removed the token bucket

*Answer:* B. Layer 4 refused excess on arrival and kept slots for critical work. With at most 24 in flight on 8 workers, an admitted request waits about two service times, far inside 200 ms. Sheddable traffic can never take the last 6 slots. Layer 3 admitted everything and only skipped requests after they were already late.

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
