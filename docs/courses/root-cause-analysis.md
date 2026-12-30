# Root cause analysis: from correlated alerts to the actual cause

Collapse an alert storm, read signals as distributions, localize with USE, traces, slicing and the dependency graph, correlate changes, survive retry storms, and write the postmortem.

Storage, I/O and distributed · Core · 11 lessons · about 152 minutes · https://devdump.katkode.com/courses/root-cause-analysis

Prerequisites: [Tail latency (p99, p99.9) and coordinated omission](https://devdump.katkode.com/courses/tail-latency-coordinated-omission.md)

## What you will learn

- Reduce an alert storm with deduplication, grouping and inhibition, and explain what suppression can hide
- Run the hypothesis loop with USE and RED checklists, and read latency distributions to find a saturated resource
- Walk a dependency graph to the anomalous frontier and rule candidates out by magnitude and saturation
- Compute a trace's critical path through parallel spans and read untraced time as uninstrumented waiting
- Slice failing requests by dimension and rank values by explanatory power and surprise
- Use change correlation and bisection over every kind of change, and compute the number of tests needed
- Tell a trigger from a sustaining effect in a retry storm, and mitigate by reducing load instead of reverting
- Split time to resolution into detect, triage, mitigate and resolve, and mitigate before you understand the mechanism
- Write a postmortem with trigger, contributing factors, a timeline and owned, typed action items

## Lesson 1: One fault, 397 alerts: collapsing the storm

At 20:16 your phone lights up. Over the next ninety seconds, 397 alerts fire across five services: latency alerts, error-ratio alerts, a saturation alert, an SLO burn alert (an SLO is a reliability target such as 99.9 percent of checkouts under 300 ms; the 0.1 percent of checkouts allowed to miss that target is the error budget, and a burn alert fires when that budget is being spent too fast). Nothing in that list says which service is broken. One fault produced all of them.

This is called an *alert storm*: a single failure triggers a mass of correlated alerts that can all be traced back to a few causes, but whose sheer number makes manual handling hopeless (see [Knowledge-aware Alert Aggregation](https://arxiv.org/abs/2403.06485), which studies exactly this problem on a production cloud platform). The first skill of root cause analysis is not deduction. It is refusing to read 397 alerts.

We will work one incident for the whole course, with every number computed from a stated model so you can check it.

The system is a checkout path with five services and one database:

- **edge** takes 2000 requests per second (rps); 45 percent of them enter checkout.
- **checkout** takes 900 rps and calls **cart** and **pricing** in parallel, then spends 5 ms of its own.
- **cart** answers in about 22 ms and talks to a session store.
- **pricing** spends 18 ms of its own work; 60 percent of its requests hit a local price cache, and the other 40 percent (360 rps) call **catalog**.
- **catalog** answers each request with one 12 ms database query, taken from a connection pool of 64. Pricing gives up on a catalog call after 1000 ms.

Each service runs as many identical copies, and the course calls each copy a pod, the Kubernetes name for one running instance of a service. Catalog's 40 pods take 9 requests a second each, and they reach the database through a connection proxy (such as PgBouncer) whose pool of 64 is one limit they all share: a pod first waits for a free connection from that pool, then runs its query.

**Animation: The checkout path, and where the 397 alerts fired**
1. The dependency graph. Checkout fans out to cart and pricing in parallel, so its latency is the maximum of the two, not the sum.
2. Replica counts. Each service runs many pods, and most alert rules fire once per pod, which is where large alert counts come from.
3. Alerts firing at 20:17. Two rules per service on checkout, pricing and catalog, one each on edge and cart: 396 instance alerts, plus one service-level SLO burn alert.
4. After grouping by alert name and service, 9 notifications remain. Only the SLO burn on the user-facing checkout path pages a human; the other 8 land in the incident channel as context.

[Prometheus](https://prometheus.io/docs/introduction/overview/) is an open-source monitoring system: it scrapes numeric metrics from every pod at a regular interval and evaluates alert rules over them, and when a rule's condition holds it sends an alert to a separate program, Alertmanager, which decides who gets notified and how. Every alert carries labels, key and value pairs such as alert name, service and pod, and Alertmanager works entirely on those labels.

The reduction happens in four mechanical steps, all of which exist in [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/):

1. **Deduplication.** Two Prometheus replicas each evaluate the same rules and both send, so 794 notifications arrive for 397 distinct alerts. Alerts with identical labels are one alert.
2. **Grouping.** Alerts of similar nature become a single notification. Grouping by alert name and service turns 397 into 9. The docs give the same example: hundreds of instances alert when they lose the database, and you want one page that still lists who was affected.
3. **Inhibition.** Firing alert A mutes alert B. The documented pattern is coarse and safe: if an entire cluster is unreachable, mute every alert about that cluster.
4. **Silences.** A human mutes matching alerts for a stated time, usually during a known maintenance.

**Animation: 794 notifications to 1 page**
1. Two Prometheus replicas evaluate the same rules during the fault, so 794 notifications are sent for the same event.
2. Deduplication by label set removes the replica copies: 397 distinct alerts remain. No information is lost.
3. Grouping by alert name and service: 9 notifications. The per-pod detail is still inside each group, just not on your phone.
4. Routing: only the checkout SLO burn alert pages. One human, one page, with 8 groups of context attached.

> **key:** Dedup and grouping are lossless: they change how many notifications you receive, not what was observed. Inhibition and silences are lossy: they delete evidence from your view. Use the first two freely and the last two sparingly.

> **warn:** It is tempting to write inhibition rules along the dependency graph (if catalog is sick, mute pricing and checkout). The monitoring chapter of Google's Site Reliability Engineering (SRE) book reports only limited success with complex dependency hierarchies and keeps such rules to very stable parts of the system, such as muting latency alerts for a datacenter that has been drained on purpose (its traffic moved away). A stale dependency rule can mute the one alert that named the cause.

The storm itself carries information. In Cloudflare's [2 July 2019 outage](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/), a rule in its WAF (web application firewall, which inspects HTTP requests for attacks) deployed at 13:42 exhausted CPU on every machine serving HTTP traffic. The first page landed three minutes later from a synthetic WAF test (a probe sending scripted requests through it), followed by failing end-to-end tests of other services, a global traffic drop alert, widespread 502 errors (the HTTP status Bad Gateway, which a proxy returns when the server behind it fails), and CPU exhaustion reports from points of presence (Cloudflare's data centers) worldwide. Their write-up is explicit that alerts of limited, local scope are handled many times a day, but that *this pattern* of pages meant something gravely serious, so the team declared a P0 (priority zero, the most severe incident level) immediately.

Shape matters more than count: alerts from one service means one service, alerts from every service at once means something shared.

**Predict:** During the same fault, cart also fired an alert (its p99, the latency that 99 percent of its requests beat, crossed a 40 ms threshold) even though nothing downstream of cart changed. Before reading on: does that make cart a suspect, a victim, or neither?

*Answer:* Neither, yet. Cart is not downstream of the broken service and nothing routes through it from pricing, so it cannot be a victim of this fault; and its p99 moved from 33 ms to 41 ms, which cannot explain checkout's 1023 ms p99 during the fault (lesson 2 derives that number). It turns out cart shipped a deploy at 20:09, five minutes before the real change. Lessons 6 and 7 show how that coincidence cost six minutes of triage and how to rule it out. Two changes in one window is the normal case, not a trick.

**Quiz:** Your Alertmanager groups by alert name only, not by service. During this incident the group named ServiceLatencyHigh contains alerts from checkout, pricing, catalog and cart. What have you lost?
A. Nothing: grouping is lossless, and the labels are still in the notification
B. The error-ratio alerts, because grouping keeps only one alert type per group
C. The ability to see at a glance which services are affected and which are not, because one group now hides the per-service pattern that points at the cause
D. The SLO burn alert, which is always inhibited by instance-level alerts

*Answer:* C. The ability to see at a glance which services are affected and which are not, because one group now hides the per-service pattern that points at the cause. Grouping is lossless in principle (the labels travel with the group), but the grouping key decides what the notification shows you first. Grouping by name alone merges unrelated services into one blob and destroys exactly the signal you want: which parts of the graph are anomalous. Group by something that preserves topology, such as alert name plus service or cluster.

**Quiz:** A team is paged 40 times a night and silences most alerts by reflex. Which failure mode does the SRE monitoring chapter warn about specifically?
A. Real pages get skimmed or ignored because they are masked by noise, so outages last longer
B. Alertmanager drops alerts once a silence is active, so the data is gone from the time series too
C. Dedup stops working when the alert volume is high
D. Grouping becomes lossy above roughly 100 alerts per group

*Answer:* A. Real pages get skimmed or ignored because they are masked by noise, so outages last longer. The chapter is blunt about this: when pages come too often, people second-guess, skim or ignore them, and real pages get masked by the noise, which prolongs outages. Silences mute notifications only; the underlying time series is untouched. The other two claims are inventions.

## Lesson 2: The four golden signals, read as distributions

With one page in hand you need numbers. The monitoring chapter of the SRE book names four signals to carry for any user-facing system, the *four golden signals*:

- **Latency**, the time to serve a request, with successful and failed requests kept apart (a fast error and a slow error mean different things, and folding 500s (HTTP status 500, a server error) into your latency makes it meaningless).
- **Traffic**, demand on the system, in a system-specific unit such as requests per second.
- **Errors**, the rate of failing requests: explicitly (a 500), implicitly (a 200, the success status, with wrong content), or by policy (slower than your stated limit counts as failed).
- **Saturation**, how full the service is in whatever resource constrains it, remembering that many systems degrade well before 100 percent utilization.

Here are those signals for our incident at 20:17, three minutes after the fault began, computed from the model in lesson 1.

- **catalog**: p50 1000 ms, p99 1000 ms, errors 7.41 percent, pool utilization 1.08.
- **pricing**: p50 18 ms, p99 1018 ms, mean 400 ms, errors 2.96 percent.
- **checkout**: p50 29 ms, p99 1023 ms, mean 408 ms, errors 2.96 percent.
- **edge**: p50 10 ms, p90 1025 ms, mean 187 ms, errors 1.33 percent.
- **cart**: p50 24 ms, p99 41 ms, errors 0.02 percent.

Here p50 is the median, the latency half of requests beat, and p90 and p99 are the 90th and 99th percentiles.

Read the medians. Pricing's median is 18 ms, exactly its healthy value. Catalog's median is 1000 ms, 83 times its healthy value. Those two facts, by themselves, almost solve the incident.

Every number in that list comes from one fact. In the model, catalog's pool at 20:17 is 4 connections, not the 64 of lesson 1 (lesson 7 shows how it got there). A pool of 4 connections, each held for one 12 ms query, can finish at most 4 divided by 0.012 seconds, about 333 queries per second, but catalog is offered 360. The extra 26.7 requests per second cannot be served, so the queue grows until the wait reaches pricing's 1000 ms timeout; from then on 26.7 of every 360, which is 7.41 percent, are abandoned, and the rest wait about 988 ms plus the 12 ms query, which is catalog's 1000 ms median. Only pricing's cache misses, 40 percent of its requests, reach catalog, so pricing fails 0.40 x 7.41 = 2.96 percent. Checkout fails the order when pricing fails, so it shows the same 2.96 percent, and 45 percent of edge traffic goes through checkout, so edge fails 0.45 x 2.96 = 1.33 percent. The pool utilization of 1.08 is 360 divided by 333, derived properly below; this steady state assumes catalog's pool also gives up on a waiting request after about a second, so abandoned requests leave the queue (without that the queue would grow forever and every request would fail, the collapse lesson 8 shows).

**Animation: One checkout request, before and during the fault**
1. Healthy cache miss, 40 percent of pricing requests: catalog answers in 12 ms, pricing in 30 ms, checkout at p99 in 38 ms.
2. Same path at 20:17. The catalog request now waits 988 ms in the pool queue before its 12 ms query, so pricing returns 1018 ms and checkout 1023 ms. Earlier timings stay on screen for comparison.
3. For 7.41 percent of catalog calls the wait would exceed the 1000 ms timeout, so pricing abandons the call and fails the quote with HTTP 503 (Service Unavailable). These are slow errors: they cost a full second before failing.

Now the distributions. Pricing serves 900 rps. During the fault 540 of them hit the cache and finish in 18 ms, and 333 of them wait out the catalog queue and finish in 1018 ms; the remaining 27 fail at the timeout. Bucket the successful ones into latency histogram buckets (the SRE book recommends roughly exponential boundaries) and the shape is unmistakable. To get the mean, written T bar, weight each peak by its share of pricing's 900 requests (540 is 0.60 and 333 is 0.37) and divide by the 0.97 that succeeded.

**Animation: Pricing latency histogram: successful requests per second**
1. Healthy: 540 rps of cache hits at 18 ms, 360 rps of misses at 30 ms. One narrow mode, p99 of 30 ms.
2. At 20:17 the miss mass has moved to the far right: 333 rps at 1018 ms. The hit mass has not moved at all, which is why the median is still 18 ms.
3. The mean is 400 ms, which lands in the 300-1000 ms bucket. That bucket holds zero requests. No request was ever served in 400 ms.

$$
\overline{T} = \frac{0.60 \times 18 + 0.37 \times 1018}{0.97} \approx 400\ \text{ms}, \qquad \mathrm{median}(T) = 18\ \text{ms}
$$
*A bimodal distribution (one with two separate peaks, called modes) puts the mean in a gap between the modes. The prerequisite course made this point for the tail; during an incident it goes further: the mean hides both which requests are fine and how slow the bad ones are.*

> **key:** The shape names the suspect. A mass of requests piled at exactly the client timeout means a dependency that is not answering. The *size* of that mass is the fraction of traffic that touches it: pricing's slow mass is 40 percent of its requests, which is exactly its cache miss rate, so the suspect is whatever a cache miss does. A distribution that shifts as a whole, like catalog's, means the service itself is queueing.

That whole-distribution shift is the saturation signal. Catalog's resource is its connection pool, and the number of requests in flight follows Little's law, $L = \lambda W$. Here $\lambda$ is the arrival rate, $W$ the mean time each request spends inside, and $L$ the mean number inside at once. The reasoning is short: if requests arrive at $\lambda$ per second and each stays $W$ seconds, then at any moment the ones that arrived during the last $W$ seconds are still inside, and there are $\lambda W$ of them. At 360 rps with a mean of 1 second in the service, 360 requests are in flight against a pool of 4.

Utilization asks a different question: what share of the pool's time the offered work needs. Each query holds a connection for 12 ms, so 360 queries a second need 360 x 0.012 = 4.32 connection-seconds of work every second, while 4 connections can supply only 4. Utilization is

pool utilization = (360 requests per second) x (12 ms per query) / (4 connections) = 1.08

Above 1.0 the queue has no steady state, so it grows until requests hit the timeout and are shed. Below 1.0 the queue is stable, but the mean wait climbs steeply as utilization approaches 1 (in the simplest textbook queue, one server with random arrivals, the mean wait in line is u / (1 - u) service times for utilization u: 1 at u = 0.5, 9 at 0.9, 99 at 0.99), which is why services degrade well before full utilization. That is why a pool size is a cliff rather than a slope.

**Animation: Queue wait at catalog versus pool size**
1. At 360 rps the cliff sits at 4.32 connections. A pool of 64, or 16, or 8 all look identical and healthy; a pool of 4 is on the wrong side of it. Simplified: this uses a single-queue waiting-time formula, so treat the curve as the shape, not a prediction.
2. Drag the load down to 280 rps and the same pool of 4 is fine. The config value was never wrong by itself; it was wrong for this load.
3. At 480 rps the cliff moves to 5.76 connections, so a pool of 5 falls off it while a pool of 6 sits just on the edge at about 50 ms. This is why a saturation signal has to be a ratio of load to capacity, not a fixed threshold on either one.

**Quiz:** Edge reports mean latency 187 ms, median 10 ms, p90 1025 ms. Another engineer says the edge is slow and wants to scale it. What do these three numbers actually say?
A. The edge is saturated, since the mean is 19 times the median
B. A minority of edge requests (about 17 percent) are extremely slow while the majority are untouched, so the fault is on a path that only some requests take
C. The edge has a latency distribution typical of a healthy service under load
D. The p90 is unreliable at this traffic level and should be ignored

*Answer:* B. A minority of edge requests (about 17 percent) are extremely slow while the majority are untouched, so the fault is on a path that only some requests take. The median being unchanged rules out anything that affects all edge requests, and a p90 at 1025 ms with a p50 at 10 ms puts a large mass far to the right. In the model 45 percent of edge traffic enters checkout and 37 percent of those are slow, so 16.7 percent of edge requests sit at the top mode. Scaling the edge would add capacity to the part that is working.

**Quiz:** Pricing's errors are requests abandoned at the 1000 ms timeout. Why does the SRE book insist you track the latency of failed requests separately rather than filtering them out?
A. Because failed requests always take longer than successful ones
B. Because percentiles cannot be computed from a mixed population
C. Because errors can be served very fast (a 500 from a failed connection) which drags your latency figure down, while a slow error is worse for the user than a fast one
D. Because error latency is the only way to compute an error budget

*Answer:* C. Because errors can be served very fast (a 500 from a failed connection) which drags your latency figure down, while a slow error is worse for the user than a fast one. The chapter gives both directions: an HTTP 500 caused by a dead backend may return in a millisecond and flatter your latency numbers, and a slow error is worse than a fast error, so you want error latency in its own right. Here every error costs a full second before failing, which is both a user-visible cost and a strong clue (the value equals the configured timeout).

**Quiz:** Which single measurement best distinguishes the hypothesis that catalog is itself saturated from the hypothesis that catalog's database got slow?
A. Catalog's p99 latency, which is 1000 ms either way
B. Catalog's error rate of 7.41 percent
C. The number of catalog pods firing alerts
D. Catalog's pool wait time against its database query time: 988 ms waiting for a connection versus 12 ms executing the query

*Answer:* D. Catalog's pool wait time against its database query time: 988 ms waiting for a connection versus 12 ms executing the query. p99, error rate and alert count are identical under both hypotheses, so none of them discriminates. Splitting the latency into time spent waiting for a resource and time spent doing work does: the query still takes 12 ms, so the database is fine and the backlog is in front of the pool. Instrument the wait and the work separately, or you cannot tell these apart during an incident.

## Lesson 3: A checklist for every resource: USE, RED and the hypothesis loop

Lesson 2 found catalog's pool by reading the right two numbers. On the next incident you will not know which two numbers matter, so you need a method that produces the decisive measurement instead of waiting for insight.

A tiny example shows the trap. A service is slow, its host CPU reads 15 percent, and someone says it is not CPU-bound, so the host is fine. That conclusion is only as good as the list of resources that were checked. If CPU was the only one, nothing has been ruled out except CPU.

The SRE troubleshooting chapter frames the work as the hypothetico-deductive method. A *problem report* states the expected behavior, the actual behavior and, if possible, how to reproduce it. Then you **triage** (how bad, and stop the bleeding), **examine** (telemetry and logs), **diagnose** (propose causes) and **test or treat**: test means comparing what you observe against a hypothesis, treat means changing the system in a controlled way and watching the result. You repeat until a cause is found.

The chapter's advice inside that loop: ask *what* the system is doing, *where* its resources go and *why*; check what touched it last; run tests in decreasing order of likelihood, preferring a test whose outcomes rule one group of hypotheses in and another out; and take clear notes of the ideas you had, the tests you ran and what you saw. Negative results count. A hypothesis ruled out is progress, and the chapter calls negative results magic.

**Animation: The troubleshooting loop, run on the catalog incident**
1. The loop from the SRE troubleshooting chapter. The dashed path back to examine is the normal case: most tests send you round again with more evidence.
2. Report at 20:16: the checkout SLO burn page, 2.96 percent of orders failing. Triage: user-visible, so declare and look for a mitigation while you examine.
3. Examine: rate, errors and duration per service. Five services look anomalous, which the graph walk in lesson 4 narrows to cart and catalog.
4. Diagnose: write the hypotheses down. H1 the cart deploy, H2 catalog's database got slow, H3 something inside catalog is saturated.
5. Test: query time is still 12 ms, so H2 is out. Pool wait is 988 ms, so H3 is in. A test with mutually exclusive outcomes settles two hypotheses at once.
6. Treat: revert the config and watch. The symptom stopping is the last test, and the notes become the postmortem timeline in lesson 10.

Brendan Gregg's **USE method** makes the examine step complete instead of lucky: *for every resource, check utilization, saturation and errors.* Its definitions:

- **Utilization**: the average time the resource was busy servicing work, as a percent over an interval.
- **Saturation**: the degree to which the resource has extra work it cannot service, often queued; measured as a queue length or as time spent waiting.
- **Errors**: the count of error events.

The method starts from questions and builds a checklist, instead of starting from whatever metrics a dashboard happens to show and working backwards. You first list the resources: CPUs, memory capacity, network interfaces, storage devices, controllers and interconnects. Then add software resources, treated the same way: a mutex lock (utilization is the time it is held, saturation the threads queued for it), a thread pool (busy time, and requests waiting for a thread), process or thread capacity and file descriptors (usage, waiting for allocation, and failed allocations). Container limits set through Linux cgroups count too.

> **tip:** Low average utilization does not rule out saturation. Gregg's example is a customer with CPU saturation (latency) while monitoring showed CPU never above 80 percent: the tool reported five-minute averages, and CPU hit 100 percent for seconds at a time. Check saturation directly, as a queue length or a wait time, and do not infer it from utilization alone.

**Animation: USE checklist for catalog at 20:17**
1. Columns are utilization, saturation and errors. In the model catalog runs at 15 percent CPU at 360 queries a second; during the fault it finishes 333, so 15 x 333 / 360 is about 14 percent.
2. A CPU, memory, disk and network dashboard stops here and declares catalog healthy. Every hardware row is fine, and the database query still takes 12 ms.
3. The software resource row. All 4 connections are busy all the time, 360 requests are in flight against them, the mean wait is 988 ms and 26.7 requests a second time out.

Two details in that table matter. Busy-time utilization can never exceed 100 percent, so the pool shows 100 percent whether it is offered just enough work or twice too much. The 1.08 from lesson 2 is a different ratio, offered work over capacity, and the saturation column is where USE tells you how far over you are: 360 requests in flight against 4 connections, waiting 988 ms on average.

The pool row exists only because the checklist forces software resources onto the list. Nobody had to guess that the pool mattered. Gregg also points out that the negative case is easy to read and more useful than it sounds: low utilization, no saturation and no errors on four hardware rows narrows the search to what is left.

USE is phrased for resources. For services Tom Wilkie proposed the **RED method** in 2015: for every service, monitor **Rate** (requests per second), **Errors** (how many of those requests fail) and **Duration** (how long they take, as a distribution). Wilkie's argument is that USE applies to hardware, network and disks rather than to services, while RED gives one consistent view of every service, so people can be on call for code they did not write. RED is the four golden signals of lesson 2 without saturation.

The two compose. RED across the services narrows to one service: catalog is the only one whose median moved (12 ms to 1000 ms) at a rate of 360 requests a second with 7.41 percent errors. USE inside catalog then narrows to one resource, the pool. Wilkie's own summary: RED is about how happy your users are, USE about how happy your machines are.

> **key:** RED tells you which service; USE tells you which resource inside it; the hypothesis loop tells you what to do with each answer. Write every hypothesis down and record each one you rule out, because the ruled-out list is what stops the team re-checking the cart deploy for the third time.

When USE points inside a process, for example a CPU row that is saturated, or threads that are blocked while CPU is idle, the next question is which code. That is profiling: on-CPU flame graphs for busy threads and off-CPU flame graphs for blocked ones. The perf-flame-graphs course owns both, and the ebpf-bpftrace course owns the low-level tracing tools; this course stops at naming the resource.

**Quiz:** A service is slow. Host CPU is 15 percent, memory and disk are fine, and the service's 32-worker thread pool has 200 requests queued. Which check finds the problem?
A. CPU saturation, because a full thread pool always shows up as a long run queue
B. USE applied to the thread pool as a software resource: utilization as the time workers are busy, saturation as the requests waiting for a worker
C. RED on the service, because the duration distribution names the thread pool
D. Memory saturation, because queued requests are held in memory

*Answer:* B. USE applied to the thread pool as a software resource: utilization as the time workers are busy, saturation as the requests waiting for a worker. Workers that wait on I/O or locks keep the pool full while the CPU idles, so no hardware row is anomalous. Gregg lists thread pools explicitly as a software resource with this definition of utilization and saturation. RED would show the service is slow (duration up) but cannot say which resource inside it; memory holding the queue is incidental.

**Quiz:** A different incident: an API's p99 doubled an hour ago. Your notes hold H1 the new release, which runs on half the pods, H2 a noisy neighbour on the shared hosts, and H3 a slower downstream database. Which first test best follows the troubleshooting chapter?
A. Roll the release back everywhere and watch whether p99 recovers
B. Turn on verbose logging on every pod to collect more detail
C. Ask the database team whether anything changed and wait for their answer
D. Compare p99 on new-release pods with old-release pods on the same hosts: a read-only test that rules H1 in or out, and if both groups are slow leaves H2 and H3

*Answer:* D. Compare p99 on new-release pods with old-release pods on the same hosts: a read-only test that rules H1 in or out, and if both groups are slow leaves H2 and H3. The chapter prefers cheap tests whose outcomes split the hypotheses. Reading p99 by release costs nothing and changes nothing. A rollback is a treatment, a fine mitigation if users are hurting, but it changes the system before you have learned what half the pods already tell you for free. Verbose logging can itself add latency, which the chapter warns confounds results, and waiting on another team tests nothing.

## Lesson 4: Walking the dependency graph to the anomalous frontier

Five services are anomalous and four of them are innocent. The standard move is to walk the dependency graph from the symptom downward and keep only the deepest anomalous nodes.

Call $A$ the set of anomalous services and $\mathrm{deps}(v)$ the services $v$ calls. The candidate set is the *anomalous frontier*: nodes that are anomalous but whose own dependencies are all healthy. If a service is slow and everything it calls is fine, the problem is in that service.

$$
C = \{\, v \in A \;:\; \mathrm{deps}(v) \cap A = \varnothing \,\}
$$
*The anomalous frontier, in words: C keeps every service v in A whose dependencies share no member with A, so their intersection is the empty set. This is the same intuition that graph-based research tools encode: localize to the node whose anomaly is not explained by a downstream anomaly.*

**Animation: Narrowing five anomalous services to one**
1. Baseline at 20:13, p99 per service. Everything is inside its objective.
2. At 20:17, five of seven nodes are anomalous. Walking down from the symptom alone does not pick a winner: four services are slow because of someone else.
3. Apply the frontier rule. Edge, checkout and pricing each have an anomalous dependency, so each anomaly is already explained. They drop out.
4. Two candidates left. The magnitude test kills cart: checkout waits on the slower of cart and pricing, so even a cart answering in 0 ms leaves checkout at 1023 ms. Cart cannot produce the symptom.
5. Inside catalog: the database still answers in 12 ms, now at 333 queries per second (all a pool of 4 lets through), and the backlog sits in front of the pool. The cause is catalog's own configuration, not its database.

In practice you do not do this by eye. You lay the per-service signals next to each other and apply the three tests in order: is the node anomalous, are its dependencies anomalous, and can its size explain the symptom.

Saturation in that table is in-flight work from Little's law (rate times mean time inside) divided by each service's concurrency limit, summed over its pods. The model's limits: edge 2000, checkout 1200, cart 400, pricing 600, and catalog's pool of 4, which is already one limit shared by all 40 pods. Using lesson 2's means, which cover successful requests only (failed ones, also about 1 s each, would add a few percent), edge has 2000 x 0.187 s = 374 in flight (0.19), checkout 900 x 0.408 s = 367 (0.31), cart about 900 x 0.024 s = 22 (0.05) and pricing 900 x 0.400 s = 360 (0.60). Catalog's 1.08 is offered work over the pool's capacity, derived in lesson 2.

**Animation: Signal table at 20:17: p99, errors, saturation, change**
1. The four columns are p99 latency in ms, error rate in percent, saturation of the constraining resource, and whether a change landed in the window. Saturation is in-flight work over the limit, from Little's law.
2. Anomalous cells in red. Four services breach latency and error objectives; cart breaches only its tight 40 ms latency rule.
3. Frontier rule: keep only rows whose dependencies are healthy. Edge, checkout and pricing are out; cart and catalog remain, and both had a change in the window.
4. Only one candidate has a saturated resource, and only one has a p99 large enough to produce a 1023 ms symptom. Catalog's pool utilization of 1.08 is the single cell that explains everything above it.

> **warn:** Correlation is not causation, and the SRE troubleshooting chapter names the two ways this bites. First, correlated events often share a cause: packet loss in a cluster and failed disks in the same cluster correlate because a power event hit both, not because either caused the other. Second, as you monitor more metrics it becomes inevitable that some will correlate well with your symptom purely by coincidence.

The graph walk is only as good as the graph. Three ways it misleads you:

- **Missing edges.** Shared hosts, shared caches, a shared network path and a shared config service couple services that your service map shows as unrelated. The frontier rule then declares two unrelated nodes to be causes.
- **Wrong direction.** Retries and backpressure (a slow service making its callers wait or turning them away) push effects upstream. A client that retries aggressively can saturate the dependency it is complaining about, so the frontier node is a victim of its own callers.
- **Stale edges.** Graphs built by hand rot. Graphs built from traces or from recent RPC samples do not, which is why Google servers expose endpoints listing the RPCs a task recently sent and received, so you can see the real topology without trusting a diagram.

Research in this area automates exactly these steps, and reading it tells you what the hard part is.

- [Sieve](https://arxiv.org/abs/1709.06686) reduces thousands of monitored metrics by at least an order of magnitude and then infers dependencies between components by testing for Granger causality, a predictive-causality test over time series: metric X is said to Granger-cause metric Y if the past of X improves the prediction of Y beyond what the past of Y alone gives. The economist Clive Granger introduced it in 1969, and it measures which signal leads, not which mechanism acts.

- [CIRCA](https://arxiv.org/abs/2206.05871) builds a causal Bayesian network (a directed graph whose edges point from cause to effect, in which each node's distribution depends only on its parents, the nodes with edges into it) from knowledge of the system architecture and looks for metrics whose distribution changed given their parents in that graph, which is a precise statement of what the frontier rule approximates. On a real-world dataset it improved top-1 recall by 25 percent over the best baseline, where top-1 recall is the fraction of failures for which the true root cause is ranked first.
- [RCAEval](https://arxiv.org/abs/2412.17015) is a benchmark: it collects 735 failure cases and fifteen reproducible baselines, existing root cause methods packaged so that a new method can be compared against them on the same cases, which is the honest way to find out how far any of this generalizes.

Google's monitoring chapter takes the conservative side on purpose: they avoid systems that try to learn thresholds or detect causality automatically, and keep the path from page to human simple and comprehensible.

**Quiz:** Pricing is anomalous and so is catalog, which pricing calls. A junior engineer proposes rolling back pricing, since pricing is where the user-visible errors are counted. What does the frontier rule say?
A. Roll back pricing: it is the service returning errors, so it owns the symptom
B. Roll back both at once to save time
C. Pricing's anomaly is already explained by its anomalous dependency, so it is not a candidate until catalog is ruled out
D. Neither is a candidate, because both are anomalous

*Answer:* C. Pricing's anomaly is already explained by its anomalous dependency, so it is not a candidate until catalog is ruled out. The frontier keeps only anomalous nodes whose dependencies are healthy. Pricing's slowness is fully accounted for by waiting on catalog, and rolling back pricing changes nothing about the catalog queue while adding a second change to reason about. Rolling back both at once also destroys your ability to attribute the recovery to either one.

**Quiz:** Your service map has no edge between search and inventory, yet during an incident both are anomalous and both are on the frontier. What is the most likely explanation worth checking first?
A. A hidden shared dependency (same hosts, same cache, same config push) that is not drawn in the map
B. Two independent faults at the same moment
C. The frontier rule does not apply to services with multiple callers
D. Granger causality between the two metric streams

*Answer:* A. A hidden shared dependency (same hosts, same cache, same config push) that is not drawn in the map. Check two things first: a shared dependency the map does not show, and whether both anomalies are big enough to explain the symptom. In our incident the second frontier node, cart, was an unrelated change too small to matter. Shared infrastructure is the common culprit, and checking it is cheap: look for a resource, host set, or recent change the two have in common. Two genuinely independent faults do happen, but they are the less likely hypothesis, and the troubleshooting chapter's advice applies: when you hear hoofbeats, think horses, not zebras.

## Lesson 5: Following one slow request: traces, critical paths and exemplars

Start with three operations. A request does 5 ms of work, then calls B (20 ms) and C (100 ms) in parallel and waits for both. It takes 105 ms, and making B ten times faster saves nothing, because the request was waiting on C the whole time. The chain of work the request actually waited on is its *critical path*, and only work on it shows up in latency.

The graph walk in lesson 4 worked on per-service aggregates. Real triage usually opens one slow request instead. A trace is the tree of spans for one request, each span a timed operation with a parent, stitched together by context propagated on every call; the observability-metrics-traces course (not a prerequisite here) covers spans, propagation and sampling in depth, and this lesson is about reading them during an incident.

**Animation: One failed-slow checkout at 20:17 as a waterfall**
1. Spans of one slow checkout, times in ms from the edge receiving it. Checkout calls cart and pricing in parallel; pricing calls catalog on a cache miss; catalog makes one database query.
2. Critical path in red: edge, checkout, pricing, catalog, query. Cart finished at 25 ms while checkout waited until 1019 ms for pricing, so cart is off the path.
3. The gap. Catalog's span is 1000 ms but its only child is the 12 ms query. Nothing explains 19 to 1007 ms, and with CPU at 14 percent that time is waiting on something uninstrumented.
4. A fast checkout at the same moment, a cache hit. Pricing takes 18 ms and cart 24 ms, so here cart is the critical path. The critical path differs per request, which is why tools aggregate it.

CRISP, built at Uber to analyze traces across roughly 40,000 endpoints, defines the critical path as the longest chain of dependent tasks, and notes that to speed up a request it is strictly necessary to speed up what is on it. Its algorithm, for clocks that agree:

1. Start at the root span and sort its children by end time.
2. The **last finishing child** is entirely on the critical path. Recurse into it.
3. Ignore children that overlap it. Move to the child whose end time comes just before the last finishing child started, and repeat.
4. Time in a span not covered by children on the path is the span's own (exclusive) time.

Checkout's children are cart (1 to 25) and pricing (1 to 1019). Pricing finished last, cart overlaps it, so cart is dropped.

$$
T_{\text{checkout}} = 5 + \max(T_{\text{cart}},\, T_{\text{pricing}}) = 5 + \max(24,\, 1018) = 1023\ \text{ms}
$$
*With parallel children, the parent waits for the slowest one. Cart could fall to 0 ms and checkout would still take 1023 ms; cutting pricing's 1018 ms is the only lever.*

```
class Span:
    def __init__(self, name, start, end, children=()):
        self.name, self.start, self.end = name, start, end
        self.children = list(children)

def critical_path(span):                # CRISP, Listing 1 (synchronized clocks)
    path = [span]
    kids = sorted(span.children, key=lambda c: -c.end)
    if not kids:
        return path
    lfc = kids[0]                       # last finishing child
    path += critical_path(lfc)
    for c in kids[1:]:
        if c.end <= lfc.start:          # finished before lfc began
            path += critical_path(c)
            lfc = c
    return path

# one slow checkout at 20:17, times in ms from the edge receiving it
db = Span("catalog db query", 1007, 1019)
catalog = Span("catalog", 19, 1019, [db])
pricing = Span("pricing", 1, 1019, [catalog])
cart = Span("cart", 1, 25)
checkout = Span("checkout", 1, 1024, [cart, pricing])
edge = Span("edge", 0, 1025, [checkout])

path = critical_path(edge)
on = {id(s) for s in path}
for s in path:
    own = (s.end - s.start) - sum(c.end - c.start for c in s.children if id(c) in on)
    print(f"{s.name:17s} {own:4d} ms on the critical path")
print("cart on the path?", id(cart) in on)
```
*CRISP's critical path pseudocode on the trace above, run with Python 3. Output: edge 2, checkout 5, pricing 18, catalog 988 and catalog db query 12 ms on the critical path (sum 1025), and cart on the path? False.*

The largest number in that output belongs to no named operation: 988 ms of catalog's own time. Untraced time inside a span is either the service's own CPU work or waiting on something nobody instrumented, such as a lock, a pool or an internal queue. Catalog's CPU is at 14 percent (lesson 3), so it is waiting. A span around acquiring a connection would have shown the 988 ms by name, which is exactly what contributing factor 2 in lesson 10 asks for: split pool wait from query time.

One trace is an anecdote. To generalize, compare many slow traces with many fast ones and look for the span whose share of critical-path time grew. Here catalog's own time is 988 of 1025 ms in every slow trace and absent from every fast one. CRISP aggregates per-request critical paths into a flame-graph-like view for exactly this comparison, and the OpenTelemetry Demo's walkthrough does it by hand in Jaeger (an open-source trace viewer): sort traces by duration, open the slowest, read the waterfall.

An **exemplar** joins the two worlds. A histogram sample stored with the ID of one trace that landed in that bucket lets you click from the 1000 ms bucket of pricing's latency histogram straight to a trace that sat there, instead of searching for one. How exemplars are recorded and stored is covered in observability-metrics-traces; during triage the point is that the jump from aggregate to example takes one click when it is set up and several minutes of searching when it is not. Logs join the same way: with the trace ID written on every log line, you can pull the log lines of exactly the failing request.

> **warn:** Traces can mislead in three ways. **Sampling**: Dapper's first production version kept on average one trace in 1024, and its authors note that lower-traffic workloads may miss important events at such rates; a rare failure may have no trace at all. **Broken propagation**: a service that drops the context starts a new trace, so the tree ends early and its time looks untraced. **Clock skew**: span times come from each host's clock.

On sampling: head sampling decides at the start of a request whether to keep its trace, before anyone knows it will fail, so failures are kept only at the sampling rate; tail sampling decides after the trace ends and can keep them. The observability-metrics-traces course covers it.

Skew is not a corner case. CRISP reports that, uncorrected, it can cause significant misattribution: children that ran one after another appear to overlap, and the last finishing child is picked wrongly. Dapper bounds the error with causality, since a client always sends a request before the server receives it, and the server always sends the reply before the client receives it.

**Predict:** In the fast checkout at 20:17 (cart 24 ms, pricing 18 ms), which child is on the critical path, and what would making pricing 10 ms faster save for these requests?

*Answer:* Cart, since it finishes last, and making pricing faster saves nothing for these requests: checkout still waits for cart's 24 ms. During the fault, slow requests have pricing and catalog on the path and fast ones have cart. That is why CRISP computes the critical path per request and then aggregates, and why an optimization chosen from one trace can miss most of the traffic.

**Quiz:** A root span calls A (40 ms), B (300 ms) and C (120 ms) in parallel, then does 10 ms of its own work. You can cut 50 ms from exactly one child. Which choice helps, and by how much?
A. A, by 50 ms, because it is the cheapest child to optimize
B. C, by 50 ms, because it is the middle child
C. B, by 50 ms: it is the last finishing child, and at 250 ms it is still the longest, so the root drops from 310 to 260 ms
D. Any of them, by about 17 ms, because parallel work shares the saving

*Answer:* C. B, by 50 ms: it is the last finishing child, and at 250 ms it is still the longest, so the root drops from 310 to 260 ms. Only the last finishing child is on the critical path, so only B's time reaches the root: 10 + max(40, 300, 120) = 310 ms becomes 10 + max(40, 250, 120) = 260 ms. Cutting A or C leaves the maximum at 300 ms. The saving is not shared: a cut off the critical path saves exactly nothing.

**Quiz:** A span lasts 800 ms. Its child spans add up to 50 ms, and the host's CPU is at 5 percent. What is the most likely explanation, and what do you do?
A. It is waiting on something not instrumented, such as a lock, a pool or a queue; add a span or a wait-time metric around it
B. It is CPU-bound in code that has no span; profile it with an on-CPU flame graph
C. The tracer is dropping child spans at random, so the trace is unusable
D. Clock skew between hosts has stretched the parent span

*Answer:* A. It is waiting on something not instrumented, such as a lock, a pool or a queue; add a span or a wait-time metric around it. 750 ms of exclusive time with an idle CPU means the thread was blocked, not computing, so an on-CPU profile would show little. Dropped spans and skew are possible but less likely explanations for a consistent gap; skew distorts child placement more than it creates three quarters of a second. Instrument the wait, as catalog's missing connection-acquire span shows.

## Lesson 6: What is different about the failing requests: slicing by dimension

A tiny example. Out of 100 requests, 10 fail, and all 10 were served by host s3, which serves 25 of the 100. Counting failures per host says s3 has the most, which is weak evidence, since the busiest host usually has the most of everything. Comparing shares says much more: s3 holds 25 percent of traffic and 100 percent of failures.

Many incidents are found this way rather than by walking a graph: one bad host, one poison input, one region, one release, one customer. The question is *what do the failing requests have in common that the succeeding ones do not*, and you answer it by splitting requests on a dimension and comparing each value's share of failures with its share of traffic.

The method, called cohort comparison:

1. Pick dimensions recorded on every request: pod, zone, version, endpoint, customer, product ID, cache hit or miss.
2. For each value, compute its share of traffic and its share of failures (or of slow requests).
3. A value whose failure share is far above its traffic share is a common factor of the failures. A dimension where every value's two shares match explains nothing, and that is a useful negative result.

Honeycomb's BubbleUp is this procedure as a tool: you draw a box around the outliers on a latency heatmap, and it compares the distribution of every field's values inside the selection against everything outside it, the baseline, field by field.

**Animation: Three slices of the 20:17 failures**
1. By cache outcome, over pricing's 900 requests a second: misses are 40 percent of traffic and 100 percent of failures. Hits never fail.
2. By catalog pod, over catalog's calls: each of 40 pods gets 2.5 percent of traffic and 2.5 percent of failures, all at 7.41 percent. No bad host: the cause is something every pod shares.
3. By cart latency, over checkouts, split at cart's 24 ms median: failing orders had the same cart latency as succeeding ones. Cart is not what the failures have in common.
4. Only one cell breaks the pattern: cache miss, 100 percent of failures from 40 percent of traffic. The suspect is whatever a miss does, which is the call to catalog.

Each slice ruled something in or out. Cache outcome put the whole 2.96 percent inside the miss cohort, the same conclusion the bimodal histogram reached in lesson 2. The pod slice ruled out a single bad host: when every pod fails equally, look for a config, a dependency, a data input or a release that all of them share, which is exactly what the pool push was.

The cart slice is the one that would have saved time. Cart's deploy at 20:09 cost about six minutes of triage. A single query at 20:16 showing that failing checkouts had the same cart latency as successful ones would have cleared cart in seconds. In the model cart latency and checkout failure are independent, so any split of cart latency gives the same 2.96 percent on both sides.

Ranking values by raw failure count fails in an instructive way: the top value here is *other 38 pods*, with 95 percent of failures, only because it is 95 percent of traffic. **Adtributor**, from Bhagwan and colleagues at Microsoft (NSDI 2014), was built to explain sudden changes in ad revenue across dimensions such as advertiser and device type, and it scores each value twice:

- **Explanatory power** (EP): the fraction of the total change that this value's change accounts for.
- **Surprise**: how far the value's share moved between the expected distribution $p$ and the observed one $q$, measured with a Jensen-Shannon divergence term, a standard measure of how different two distributions are (zero when they match), which unlike the better-known Kullback-Leibler divergence is symmetric and stays finite when a share is zero.

Within each dimension it keeps the most surprising values whose EP clears a small threshold, until the set explains most of the change, and then ranks dimensions by surprise. The paper reports over 95 percent accuracy on its case studies.

$$
\mathrm{EP}_{ij} = \frac{A_{ij} - F_{ij}}{A - F}, \qquad S_{ij} = \tfrac{1}{2}\left[\, p \log_2 \frac{2p}{p+q} + q \log_2 \frac{2q}{p+q} \,\right], \quad p = \frac{F_{ij}}{F},\; q = \frac{A_{ij}}{A}
$$
*F is the forecast and A the actual value of the measure, overall or for value j of dimension i. In the paper p and q are forecast and actual shares; below, p is a value's share of traffic and q its share of failures.*

```
from math import log2

def surprise(p, q):                    # Adtributor eq. 7, Jensen-Shannon term
    t = lambda a, b: 0 if a == 0 else a * log2(2 * a / (a + b))
    return 0.5 * (t(p, q) + t(q, p))

def slice_report(name, cohorts):       # cohorts: {value: (requests/s, failures/s)}
    R = sum(r for r, f in cohorts.values()); F = sum(f for r, f in cohorts.values())
    print(name)
    for v, (r, f) in cohorts.items():
        p, q = r / R, f / F            # share of traffic, share of failures
        print(f"  {v:10s} rate {100*f/r:5.2f}%  traffic {p:5.1%}  failures {q:5.1%}"
              f"  EP {q:5.1%}  surprise {surprise(p, q):.4f}")

# pricing at 20:17: 900 rps, 26.7 failures/s, all on cache misses
slice_report("cache outcome", {"hit": (540, 0.0), "miss": (360, 26.67)})
# catalog has 40 identical pods sharing the bad config: show two of them
pods = {f"pod-{i:02d}": (9.0, 26.67 / 40) for i in range(40)}
slice_report("catalog pod (2 of 40)", dict(list(pods.items())[:2]) | {"other 38": (342, 26.67 * 38 / 40)})
```
*The three slices scored with Python 3. Real output: hit EP 0.0 percent, surprise 0.3000; miss EP 100 percent, surprise 0.0958; every pod surprise 0.0000.*

Read the scores together. The cache hit value has the highest surprise, 0.30, because it carries 60 percent of traffic but none of the failures, but its explanatory power is zero, so it cannot be the explanation. The miss value has EP 100 percent and surprise 0.096: it explains everything and moved a lot. Each pod has EP 2.5 percent and surprise zero, so no small set of pods explains anything. Needing both scores is the point: explanatory power alone picks big cohorts, and surprise alone picks values that merely shrank.

Baseline failures were zero here, so EP reduces to the share of failures. When the baseline already has errors, EP measures how much of the *increase* a value owns, which is the more honest question during an incident.

> **warn:** Simpson's paradox: release v1 fails 10 percent of mobile and 1 percent of desktop requests, 1.9 percent overall. Release v2 fails 8 percent of mobile and 0.5 percent of desktop, better in both, yet 6.5 percent overall, because 80 percent of v2's traffic is mobile against 10 percent of v1's. When a total moves, check whether the mix moved before blaming the release.

Two more traps. **Small cohorts**: one failure in three requests is a 33 percent failure rate and means nothing, so weigh a value's rate by how much traffic stands behind it. **Cardinality**: you can only slice on dimensions recorded with each request. As metric labels, high-cardinality fields such as customer or product ID multiply the number of time series, which is why per-request events and span attributes are where most slicing happens in practice; the observability-metrics-traces course covers that cost.

**Quiz:** Errors spike to about 10 percent. One customer, big-co, accounts for 80 percent of the failures. It also sends 78 percent of the traffic, and its failure rate is 10.3 percent against 9.1 percent for everyone else. What does this slice tell you?
A. big-co is the cause, because it explains 80 percent of the failures
B. big-co's share of failures barely differs from its share of traffic (surprise about 0.0001), so the customer dimension does not explain the spike; slice by another dimension
C. Blocking big-co would remove 80 percent of the errors, so that is the right mitigation
D. The slice is invalid, because one value carries more than half of the traffic

*Answer:* B. big-co's share of failures barely differs from its share of traffic (surprise about 0.0001), so the customer dimension does not explain the spike; slice by another dimension. High explanatory power with near-zero surprise is what a big cohort looks like when it is not special: big-co fails at almost the same rate as everyone else. Blocking it would cut errors only by cutting most of your traffic. A dominant value does not invalidate the slice; it just means the answer is in a different dimension.

**Quiz:** Every one of 40 pods shows the same elevated error rate, and each pod's share of failures equals its share of traffic. What does this rule out, and where should you look?
A. It rules out a global cause, because a global cause would hit some pods harder than others
B. It rules out nothing, because a pod slice is only useful for crashes
C. It points at the load balancer, because the load balancer touches every pod
D. It rules out a single bad host or pod, and points at something every pod shares: a config, a dependency, a data input or the release they all run

*Answer:* D. It rules out a single bad host or pod, and points at something every pod shares: a config, a dependency, a data input or the release they all run. Equal rates across all values of a dimension is a clean negative result: whatever is wrong is not specific to one pod. Shared config, shared dependencies and shared inputs remain, and a recent change to one of them is the next thing to check. The load balancer is one shared component, but nothing in this slice singles it out.

## Lesson 7: What touched it last: change correlation and bisection

The SRE troubleshooting chapter puts it as a law of inertia: a working system tends to stay working until an external force acts on it, such as a configuration change or a shift in load. So recent changes are a productive place to start, which is why mature systems log every deploy, config push and package change, and annotate dashboards with deploy start and end times.

In our incident two changes landed in the window. A cart deploy at 20:09, and a catalog config push at 20:14 that rendered the connection pool as 4 instead of 64 (catalog's config file is generated from a template, and rendering means filling in that template to produce the values the service reads).

Not every external force is a deploy, and each of these needs a place on the same timeline as deploys and config pushes:

- **Load or traffic-mix shifts**: a launch, a marketing push, or a surge like the 88 times traffic increase in Google's example postmortem.
- **Dependency and provider changes**: a library upgrade, a managed database version, a network path you do not own.
- **Expiry**: a certificate or credential reaches its date and nobody changed anything.
- **Time-based triggers**: cron jobs, leap seconds, daylight saving transitions.
- **Data-driven triggers**: a poison input, a new large customer, a table that grew. DynamoDB's 2015 outage (lesson 8) depended on membership lists that grew as customers adopted a new feature.
- **Feature-flag flips**: a feature flag is a runtime switch that turns a code path on or off, so a flip changes behavior without a deploy.

If a force cannot appear in your change log, change correlation cannot find it.

**Animation: Two changes, one deviation**
1. The change log for the window. Two candidates, five minutes apart. Both teams are now in the incident channel saying it was not them.
2. Overlay the anomalies. All four lanes break at the same instant and recover together, which tells you they are one event, not four.
3. Align the edges. The first deviation is 12 seconds after the catalog push (the time for the queue to fill to the timeout) and 5 minutes 12 seconds after the cart deploy. Nothing happened in those five minutes.
4. The revert at 20:27 is the second half of the proof: the pool returns to 64, the queue drains and all four lanes clear within two minutes. A change that both starts and stops the symptom is hard to argue with.

Time alignment is strong evidence because changes are rare compared to the resolution of your clock. Cloudflare's write-up gives a usable rate: 476 change requests to WAF managed rules in 60 days, about one every three hours. At that rate the expected number of unrelated changes landing in any given minute is 476 divided by the 86,400 minutes in 60 days, about 0.0055, so a change in the same minute as a step change in a metric is not a coincidence you should shrug at.

This is why the change log is the first thing to open, and why change events belong on the same graph as the signals rather than in a separate tool.

> **warn:** A change correlating in time is still only a correlation. Cloudflare's team initially suspected an attack of a kind they had never seen, and only ruled it out at 14:00 by pulling live CPU data from a machine, confirming with strace (a Linux tool that prints a process's system calls), and reading error logs. They then ran what they call negative tests, asking whether it really was that particular change, before trusting the conclusion. Confirm with a mechanism, not just a timestamp.

When the window holds many changes instead of two, stop guessing and bisect. Bisection is the troubleshooting chapter's divide and conquer applied to a sequence of changes: test the middle one, learn which half holds the first bad change, repeat. Keep two markers: lo, the newest change known to be good, and hi, the oldest change known to be bad. The first bad change lies after lo and at or before hi, an interval written (lo, hi], and each test moves one marker to the middle. Each test applies one candidate render to a canary: a separate copy of catalog with its own pool, sent a mirrored copy of the full 360 requests a second, so a bad render shows without reaching users.

Identifying one bad change out of $N$ candidates takes about $\lceil \log_2 N \rceil$ tests. Each test halves the candidates, so k tests separate 2 to the power k of them, and you need the smallest k for which that reaches N (the ceiling brackets mean round up). Git prints an estimate of the same kind when you bisect; its manual shows "Bisecting: 337 revisions left to test after this (roughly 9 steps)".

$$
\text{tests} \approx \lceil \log_2 N \rceil: \quad N=16 \Rightarrow 4, \quad N=128 \Rightarrow 7, \quad N=476 \Rightarrow 9
$$
*Linear search over a day of changes is 128 tests in the worst case; bisection is 7. The cost is that each test must be run, so the win is real only when a single test is cheap and decisive.*

**Animation: Bisecting 16 config renders on a canary copy**
1. Start with an interval you know brackets the answer: r1 was serving fine, r16 is serving the fault. Everything in between is a candidate.
2. First test: render r8 on the canary copy. p99 is 13 ms, so r8 is good and the first bad render is above it.
3. lo moves to 8. Eight candidates left, and one test has removed half the search space.
4. Second test: r12 gives p99 1000 ms on the canary. Bad, so hi moves to 12 and the answer is in (8, 12].
5. Third test: r10 is good, lo moves to 10. Fourth test: r11 is bad, hi moves to 11, the interval is one wide and the loop exits.
6. Four tests for sixteen candidates, matching the ceiling of log2(16). r11 is the render that changed the pool from 64 to 4.

Bisection has preconditions, and every one of them fails somewhere in production:

- **Monotonicity.** The property must be good before the change and bad after, every time. A flaky or load-dependent symptom makes a test lie, and one lie sends the search into the wrong half. Git exposes `git bisect skip` for untestable points and `git bisect run` for scripted tests precisely because tests are imperfect.
- **A decisive test.** Here the canary reproduces the fault only because it gets the full 360 requests a second; one pod's 9 would never fill a shared pool of 4. A fault that only appears at full production load, and whose load cannot be mirrored, has no cheap test, and bisection costs a real outage per step.
- **A sequence.** Deploys are ordered; config pushes from three systems and a feature flag flipped by a dashboard are not. Changes you cannot order, you cannot bisect: an argument for one log for all of them.
- **No interacting changes.** If two changes are jointly required to break the system, bisection finds the second one and calls it the cause.

**Predict:** Your symptom only appears above 300 rps, and your canary pod receives 1 percent of traffic. What happens if you bisect using the canary test anyway?

*Answer:* Every test comes back good, including the render that is actually bad, so the search converges on r16 and blames the most recent change. A test that cannot reproduce the fault does not return "unknown", it returns "good", and bisection trusts it. Fix the test first: give the canary production-scale load, for example a mirrored copy of full traffic (shrinking the pool in proportion fails here: 1 percent of a pool of 4 is 0.04 connections), or bisect by traffic percentage with a feature flag instead of by change.

**Quiz:** You can bisect 128 deploys in 7 tests, each costing one minute of degraded traffic on 1 percent of users. Your incident is a full outage. What is the right order of operations?
A. Bisect immediately: finding the cause is the fastest route to recovery
B. Bisect, but skip the tests that would affect users
C. Roll back all 128 deploys at once, then bisect to find the cause at leisure if the rollback worked
D. Mitigate first (roll back to the last known good state or shed the broken path), then bisect afterwards with no user impact

*Answer:* D. Mitigate first (roll back to the last known good state or shed the broken path), then bisect afterwards with no user impact. During a full outage, 7 minutes spent bisecting is 7 minutes of outage, and the troubleshooting chapter is explicit that stopping the bleeding comes first. Rolling everything back is a legitimate mitigation, but on its own it omits the ordering that matters: mitigate, then investigate on a canary while users are served.

**Quiz:** Changes are rare (about one per three hours in the relevant subsystem) and your metric broke 12 seconds after a config push. Which statement is accurate?
A. The near-coincidence is unlikely by chance, so the push is now the leading hypothesis and should be tested by reverting it or reproducing its effect
B. The 12 second gap proves causation, since the expected number of unrelated changes per minute is 0.0055
C. The gap is too short: a real config change takes minutes to propagate, so this must be something else
D. The push can be dismissed, because the first alert did not fire until two minutes later

*Answer:* A. The near-coincidence is unlikely by chance, so the push is now the leading hypothesis and should be tested by reverting it or reproducing its effect. Rarity makes the coincidence informative, not conclusive: it promotes the push to the leading hypothesis, which you then test by mechanism (does a pool of 4 saturate at 360 rps?) and by reverting. Rarity bounds coincidence; it does not establish a mechanism, so the option claiming proof overclaims. The 12 second gap is what the model predicts for the queue to fill, and alert delay is a property of your alerting window.

## Lesson 8: When reverting the trigger does not end it: retries and metastability

A tiny example. A server can handle 1000 requests a second and receives 800. For five seconds a blip halves its capacity. Then capacity returns to 1000, and the server still serves nothing useful, for as long as you watch. Nothing is broken any more except the traffic itself.

Every failure so far in this course stopped when its trigger was reverted. Many real postmortems describe incidents that outlived their trigger, and a team applying the revert-the-change playbook to one of them reverts the change, sees no recovery, and starts doubting a correct diagnosis.

The SRE book's chapter on cascading failures gives the basic mechanism. Cluster A serves 1000 requests a second (QPS). Cluster B fails and A receives 1200. A's frontends run out of resources, crash or miss deadlines, so the rate of successful requests falls well below 1000, and the load balancer moves load to other clusters, which can overload them too.

Resource exhaustion feeds itself. Slower requests mean more requests in flight at once, which consumes memory, threads and file descriptors. Health checks fail when a thread is stuck on a lock or the CPU is starved, so the load balancer removes servers that were still doing work, cutting capacity further. The chapter adds that once a service has started crashing at 11,000 QPS, dropping load to 9,000 QPS will almost certainly not stop the crashes, even if it was healthy at 10,000: there is now less capacity serving more demand.

Retries make it worse by multiplying load exactly when the dependency can least afford it. If each layer retries on its own, the attempts multiply down the stack. The SRE chapter's example: backend, frontend and JavaScript layers each make up to 4 attempts, so one user action can become 64 attempts on the overloaded database. With 3 attempts at each of 3 layers it is 27. The AWS Builders' Library gives a five-deep call stack with three tries at each layer: 243 times the load on the database, which makes it unlikely to ever recover. Its advice is to retry at a single point in the stack.

$$
\text{attempts at the bottom} = \prod_{i=1}^{L} a_i: \qquad 3^3 = 27, \quad 4^3 = 64, \quad 3^5 = 243
$$
*With L layers that each make up to a_i attempts, a single top-level request can arrive at the lowest layer as many times as the product of the attempt counts.*

Bronson, Aghayev, Charapko and Zhu named the general pattern in 2021: a **metastable failure**. It occurs in an open system, one whose load comes from outside and does not slow down when the system does. A **trigger** pushes the system into a bad state that persists after the trigger is removed. In that state *goodput*, the throughput of useful work, is unusably low, and a **sustaining effect**, usually work amplification such as retries, keeps it there.

The paper describes three states. *Stable*: a trigger cannot tip it over. *Vulnerable*: healthy, but a trigger can; many production systems run here on purpose because it is more efficient. *Metastable*: failed, and stuck. It also observes that such outages are commonly blamed on the trigger at first, while the true root cause is the sustaining effect. A later study by Lexiang Huang and colleagues (OSDI 2022) examined 22 metastable failures from 11 organizations and counted at least 4 of 15 major AWS outages in a decade among them.

A worked model, simulated below. One first-in, first-out (FIFO) server has capacity 1000 requests a second; fresh load is 800 (utilization 0.8). Clients give up after 1 s and retry at once, up to 3 attempts. The trigger halves capacity to 500 from t = 10 s to t = 15 s.

During the dip the queue grows by 300 a second. Once the wait passes 1 s, every request the server reaches belongs to a client that has already given up, so goodput falls to zero, and every fresh request now turns into 3 attempts: offered load is 2400 (utilization 2.4). At t = 15 s capacity is back at 1000, still far below 2400, so the queue never drains. The trigger is gone; the retries are the outage.

**Animation: Goodput after a 5 second capacity dip (dip from t=10 to 15 s)**
1. Offered load with unlimited retries (up to 3 attempts). From t=14 s every fresh request becomes 3 attempts: 2400 offered against a capacity of 1000.
2. Goodput with unlimited retries. It falls to zero at t=13 s and stays there after capacity returns at t=15 s: the server only serves requests whose clients have already left.
3. With a 10 percent retry budget, offered load is capped near 889 rps, below capacity. The backlog drains at about 111 rps and goodput returns at t=27 s, 12 s after the trigger ended.
4. Unlimited retries, but the server skips requests whose client has given up. Useful work never stops, and by t=16 s the system is serving all fresh load again. Simplified: skipping is treated as free.

```
from collections import deque
def run(budget=None, drop_late=False, T=60):
    q, out, credit, arr, win_req, win_retry = deque(), {}, 0.0, 0.0, 0.0, 0.0
    for tick in range(T * 100):  # 10 ms ticks
        t = tick / 100; cap = 500 if 10 <= t < 15 else 1000
        s = out.setdefault(int(t), {"offered": 0, "good": 0})
        arr += 8
        while arr >= 1:
            arr -= 1; q.append([t, 1, False]); s["offered"] += 1; win_req += 1
        credit = min(credit + cap / 100, cap / 100 + 1)
        while credit >= 1 and q:
            start, attempt, gave_up = q.popleft()
            if gave_up and drop_late:
                continue  # deadline check, free
            credit -= 1
            if not gave_up:
                s["good"] += 1
        for e in list(q):  # just timed out
            if not e[2] and t - e[0] >= 1.0:
                e[2] = True
                ok = budget is None or win_retry < budget * win_req
                if e[1] < 3 and ok:
                    q.append([t, e[1] + 1, False]); s["offered"] += 1
                    win_req += 1; win_retry += 1
        win_req *= 0.999; win_retry *= 0.999  # ~10 s window
    return out

for name, kw in [("no budget", {}), ("10% retry budget", {"budget": 0.1}),
                 ("drop past deadline", {"drop_late": True})]:
    r = run(**kw)
    print(f"{name:19s}", " ".join(f"t={k}:{r[k]['offered']}/{r[k]['good']}"
                                  for k in (9, 12, 14, 20, 26, 28, 45)))
```
*The simulation, run with Python 3. Output (offered/goodput per second): no budget t=14:2400/0, t=45:2400/0; 10% retry budget t=14:889/0, t=28:800/1000, t=45:800/800; drop past deadline t=14:1400/500, t=20:800/900.*

The budget run follows the SRE book's per-client retry budget: a request is retried only while retries are under 10 percent of recent requests. That caps offered load at 800 / 0.9, about 889 a second, which the book describes as reducing growth to about 1.1 times; below capacity, the backlog drains and the system recovers on its own. Dropping requests past their deadline works differently: the server stops spending capacity on work nobody is waiting for, so goodput never collapses.

The model is simplified on purpose: one server, immediate retries, and free rejection. Real systems add backoff, many servers and rejection that costs something, which shift the numbers but not the shape: a vulnerable system, a trigger, and a sustaining loop.

> **key:** The trigger and the sustaining effect are different causes with different fixes. Reverting the trigger is not a mitigation for a metastable state. Reduce the load instead: disable or cap retries, shed at the edge, drop requests already past their deadline, then restore traffic gradually. The SRE chapter's version: fix the retry behavior, reduce load significantly, or cut requests off entirely.

A real one: Amazon DynamoDB in US-East on 20 September 2015. A brief network disruption at 2:19 PDT made some storage servers request their *membership* (which partitions they hold) from the metadata service. Adoption of Global Secondary Indexes (extra lookup keys on a table, each with its own partitions) had grown those lists until processing them took close to the time servers allowed. Simultaneous requests slowed it further and pushed responses past the limit; servers that timed out removed themselves from service and retried, keeping load high, and servers that were never disrupted began failing their routine renewals too. The customer error rate stabilized at about 55 percent.

Adding capacity failed because the overloaded service could not process the administrative requests. At 5:06 the team paused requests to the metadata service, which cut the retries, then added capacity and restored service by 7:10. Trigger: a network blip. Sustaining effect: retried heavy requests. Vulnerability: list growth that no deploy log would show.

Prevention is mostly about bounding the sustaining loop before it starts:

- **Retry budgets and token buckets.** [gRPC's](https://grpc.io/docs/guides/retry/) `retryThrottling` keeps a token count per server, starting at `maxTokens`; each failed RPC subtracts 1, each success adds `tokenRatio`, and retries pause while the count is below half of `maxTokens`. AWS added a token bucket for retries to its SDKs in 2016.
- **Exponential backoff with jitter**: wait longer after each failure, with randomness so clients that failed together do not retry together.
- **Deadline propagation**: the whole RPC tree shares one absolute deadline. In the SRE example, if server A picks 30 s and works 7 s before calling B, B gets 23 s, and a server can drop work whose deadline has passed.
- **Load shedding and graceful degradation**: reject early and cheaply near overload, or serve cheaper results. The SRE book's [handling overload chapter](https://sre.google/sre-book/handling-overload/) gives the retry budgets used above.

> **warn:** Some failures hide from the frontier rule in lesson 4. Peng Huang and colleagues at Microsoft and Johns Hopkins call it [gray failure](https://pages.cs.wisc.edu/~ra/Classes/739-sp20/papers/grayfailure-hotos17.pdf): the system's failure detector sees a component as healthy while the applications using it see failure. Their example is a request-handling module that is stuck while the heartbeat module still answers. The broken node looks green, so judge health from what callers observe.

**Quiz:** Suppose catalog's callers retried each failed call twice and catalog had tipped into a metastable state. At 20:27 you revert the config, but errors stay high and catalog's queue does not drain. What do you do next?
A. Reduce the load on catalog: disable pricing's retries or shed at the edge until the queue drains, then restore traffic gradually
B. Revert the cart deploy as well, because the catalog revert did not work
C. Wait, because a queue always drains once its trigger is gone
D. Roll the config forward to a pool of 128 to add margin

*Answer:* A. Reduce the load on catalog: disable pricing's retries or shed at the edge until the queue drains, then restore traffic gradually. A revert that does not end the symptom, together with high retry traffic, is the signature of a sustaining effect. The fix is less load, not another change to the trigger. Reverting cart adds a change without a hypothesis. Waiting fails because offered load with retries exceeds capacity with the trigger gone. A larger pool is an untested value, and as DynamoDB found, adding capacity to an overloaded service can itself fail.

**Quiz:** A request passes through four layers, and each layer makes up to 3 attempts on failure. During an overload, how many attempts can one user request create at the bottom layer?
A. 12 attempts: 3 per layer, added up
B. 27 attempts, as with three layers
C. 81 attempts: 3 to the power 4
D. 4 attempts, one per layer

*Answer:* C. 81 attempts: 3 to the power 4. Each attempt at one layer is a fresh call into the next layer, which makes its own up to 3 attempts, so the counts multiply: 3 x 3 x 3 x 3 = 81. Adding them up is the common mistake. This is why the AWS Builders' Library and the SRE book recommend retrying at a single layer.

## Lesson 9: MTTR: detect, triage, mitigate, resolve

MTTR stands for mean time to resolution: averaged over many incidents, how long each one hurt users (some teams read the R as recovery or repair). Here it is counted from the fault starting until the signals confirm users no longer feel it, and for a single incident it is just that incident's duration; averaged over the few incidents a team has, it is too noisy to show whether response improved (Štěpán Davidovič, *Incident Metrics in SRE*, 2021).

Time to resolution is not one number, it is four intervals, and they have different fixes.

- **Detect**: fault starts until a human knows. Fixed by alerting on symptoms your users feel, not causes.
- **Triage**: knowing until you know enough to act. This is where the techniques in lessons 1 to 7 live.
- **Mitigate**: acting until users stop feeling it and the signals confirm it. Fixed by having a rollback, a kill switch, a drain or a fallback that you have used before.
- **Resolve**: users are fine until the system is actually correct again, which may be days later.

Only the first three are in the outage. Resolve is in the postmortem.

$$
\text{MTTR} = T_{\text{detect}} + T_{\text{triage}} + T_{\text{mitigate}} = 2 + 6 + 7 = 15\ \text{min}
$$
*Our incident: push 20:14, page 20:16, candidate found 20:22, revert 20:27 and errors stop, all signals clear 20:29.*

**Animation: Where the minutes go, in two incidents**
1. Our incident. Two minutes to detect, six to triage, seven to mitigate: 15 minutes, of which 13 were user-visible errors.
2. Cloudflare, 2 July 2019: deploy 13:42, first page 13:45, WAF identified as the component at 14:00, global kill executed 14:07, traffic normal 14:09. A 27 minute outage.
3. In both incidents triage dominates, and in both the mitigation started before anyone understood the mechanism. The regular expression that backtracked was analysed long after traffic was restored.
4. Resolve runs off the right edge. Cloudflare re-enabled the WAF at 14:52, 70 minutes after the push, after running negative and positive tests in one city on non-paying traffic. Our pool fix shipped the next day.

> **key:** Mitigation comes before understanding. The troubleshooting chapter says your first instinct in a major outage is to hunt the root cause, and to ignore that instinct: make the system work as well as it can under the circumstances, because you are not helping users if the system dies while you are root-causing. The incident management chapter states the priority order directly: stop the bleeding, restore service, preserve the evidence.

The cost of a slow triage is countable. At 2000 rps with 1.33 percent of edge requests failing from 20:14:12 to 20:27, this incident lost about 20,500 requests: 2000 x 1.333 percent is about 26.7 failed requests a second, times those 768 seconds. Every minute shaved off triage is worth about 1600 of them (26.7 x 60).

That arithmetic is also why mitigations are prepared in advance. Cloudflare had a built-in global terminate for a single component; our team had a config revert. Neither required knowing why. The slow part of Cloudflare's mitigation was not the decision, taken at 14:02, but reaching the internal control panel: their own Access service (the login gateway that guards Cloudflare's internal tools) was down, some engineers' credentials had been disabled for disuse, and they had to fall back to a rarely used bypass. A mitigation you have never exercised is a hypothesis, not a plan.

> **warn:** Mitigating destroys evidence. Reverting the config drains the queue, restarts pods and rotates the logs that held the smoking gun. Before you revert, spend the 30 seconds: snapshot the pool metrics, grab one stack dump, copy the rendered config, note the exact timestamps. The chapter adds that stopping the bleeding does not stop you from preserving evidence of what is going wrong, such as logs.

Two structural notes on the human side, from the incident management chapter. Separate the roles: an incident commander who holds the state and does not touch the system, an operations lead who is the only one changing it, and a communications role. And declare early. Their rule of thumb is that an event is an incident if a second team is needed, if it is customer visible, or if an hour of concentrated analysis has not solved it.

**Quiz:** A team reduced detection from 8 minutes to 1 by alerting on every service's CPU, queue depth and pool wait. Their mean time to resolution got worse. What most likely happened?
A. Detection and triage are independent, so this cannot happen
B. More alerts means more deduplication work in Alertmanager, which delays notification
C. Cause-based alerts detect faster but page more often and from more places, so the alert storm grew and triage took longer than the detection saved
D. Alerting on saturation is always wrong

*Answer:* C. Cause-based alerts detect faster but page more often and from more places, so the alert storm grew and triage took longer than the detection saved. Cause-based alerting trades triage time for detection time, and the trade is often bad: every service that is merely a victim now pages too. The SLO-based pattern is to page on the symptom your users feel and keep the cause-level signals as unpaged context, which is exactly what lesson 1 did with 9 groups and 1 page. Saturation signals are valuable; paging a human on each of them is the problem.

**Quiz:** At 20:22 you are 90 percent sure catalog's pool config is the cause but you do not know how the value 4 got rendered. What do you do?
A. Keep digging until you understand the rendering, so the revert cannot make things worse
B. Revert the config now, confirm the symptom clears, and work out how the value got rendered afterwards
C. Raise the pool to 128 to add margin, since you are unsure of the right value
D. Wait for the config owner to wake up, since they can explain the render

*Answer:* B. Revert the config now, confirm the symptom clears, and work out how the value got rendered afterwards. Reverting to a state the system ran in minutes ago is the lowest-risk action available, and the recovery is itself evidence for your hypothesis. Understanding the template can happen with users served. Raising the pool to 128 sounds prudent but changes to an untested value, and waiting for the config owner extends a user-visible outage for a conversation.

## Lesson 10: Trigger, proximate cause, contributing factors, action items

The incident is over at 20:29. Now the words matter, because the words decide which fixes get funded.

- **Trigger**: the event that started this instance. Here, the catalog config push at 20:14. Google's postmortem template carries a Trigger field separately for this reason; their worked example reads "Latent bug triggered by sudden increase in traffic".
- **Proximate cause**: the mechanism that turned the trigger into user harm. Here, a connection pool of 4 gives catalog a capacity of 333 requests per second against an offered 360, so the queue grows until requests are shed at the 1000 ms timeout.
- **Contributing factors**: the conditions that let the trigger exist, let the harm propagate, or made the response slow. None of them caused the outage alone, and removing any one of them would have changed it.

Our contributing factors, each one a real sentence about the system:

1. The rendered config was applied without validation, so a pool of 4 was deployable at all.
2. Catalog's latency was never split into pool wait and query time, so the one decisive measurement had to be found by hand during triage.
3. Pricing had no fallback for a failed catalog call; a stale cached price would have made this a latency event instead of an availability event.
4. Checkout fails the whole order when pricing fails, so a 7.41 percent dependency error became a 2.96 percent order failure rate.
5. A cart deploy landed five minutes earlier, and cart had a latency alert tight enough to fire, which cost about six minutes of triage.
6. Per-pod alert rules turned one fault into 397 alerts.

**Animation: Trigger, proximate cause, and the conditions around them**
1. The spine of the story: a trigger, a mechanism, a symptom. This is the part a single-cause writeup would stop at.
2. Conditions that made the failure possible at all. Neither is a cause on its own; both are necessary for this incident to look like this.
3. Conditions that made it last longer. These do not appear anywhere in a causal chain of the fault, yet they own most of the 15 minutes.
4. Now attach one action item to each condition. Each badge is a change that removes a named condition, which is why they are testable and reviewable.
5. Compare with a single-cause writeup: one action item, aimed at the person who pushed. The same incident with a different vocabulary produces a different fix list.

> **warn:** "The root cause" is usually a decision about where to stop asking, not a fact. The SRE book is careful here: systems are complex, and it is likely that multiple factors, each individually not the cause, are jointly causes. Its template says Root Causes, plural. Note that a cause chain pointing at a person is a sign you stopped one question early.

The Five Whys is a technique from Toyota's production system: state the problem, ask why it happened, then ask why of that answer, about five times over, until you reach a root cause. This is the heart of [John Allspaw's critique of the Five Whys](https://www.kitchensoap.com/2014/11/14/the-infinite-hows/): asking "why" repeatedly tends to terminate at a person's attributes, because each answer is judged with hindsight and each step allows only one question. His suggested replacement is to ask *how*: how did the people involved go about the change, how did they gain confidence it was safe, what trade-offs did they manage, what time pressure were they under. Those questions produce a narrative with operational detail in it, which is what you can act on.

The related distinction, from human factors research, is between first and second stories. A first story treats human error as the cause of failure and ends with what someone should have done. A second story treats it as the effect of deeper systemic vulnerabilities. Here the first story is "an engineer pushed a bad pool value". The second is "a template rendered a value no one read, a system accepted it without validation, and nothing measured the resource it governed".

Blamelessness is a practical requirement, not a courtesy. A blamelessly written postmortem assumes everyone involved had good intentions and did the right thing with the information they had, and identifies contributing causes without indicting anyone; where blame and shaming prevail, people stop bringing problems to light at all. Etsy's [Debriefing Facilitation Guide](https://extfiles.etsy.com/DebriefingFacilitationGuide.pdf) by John Allspaw, Morgan Evans and Daniel Schauenberg is built around this: it has sections on talking to the people who would usually be blamed, on looking for descriptions rather than explanations, and on the goal being to learn rather than to produce remediation items.

Then write action items that actually reduce recurrence. Google's example postmortem gives each one a type (prevent, mitigate or process), an owner, and a tracking bug, and the review asks whether the causes were understood deeply enough and whether the action plan is prioritized appropriately. Three tests before you accept an item:

- Does it name a condition from your list, or is it an attitude ("be more careful", "add more alerts")?
- Does it remove a class of failure or just this instance? Validating the rendered pool size against what peak load needs removes every future bad render, not one.
- Is it the kind of thing someone will do? An owner, a bug and a priority, or it is a wish. An unowned item is how incidents recur ad infinitum.

Here is the whole document for our incident, in the structure of Google's example postmortem.

**Catalog pool postmortem.** Status: complete, action items in progress.

**Summary**: checkout failed 2.96 percent of orders, and slow ones took about 1 s, for 13 minutes after a config push shrank catalog's connection pool from 64 to 4.

**Impact**: about 20,500 failed requests at the edge (1.33 percent of 2000 requests a second from 20:14:12 to 20:27, 768 seconds); checkout p99 1023 ms instead of 38 ms over the same window.

**Root causes**: a pool of 4 gives catalog a capacity of 333 queries a second against 360 offered, so requests queue to pricing's 1000 ms timeout; the rendered config was not validated; pricing had no stale-price fallback; checkout fails the order when pricing fails.

**Trigger**: catalog config push at 20:14 (render r11).

**Detection**: the checkout SLO burn alert paged at 20:16; 397 alerts were grouped into 9 notifications.

**Resolution**: config reverted to pool 64 at 20:27; validation shipped the next day.

**Timeline** (all times local, one day)

- 20:09 cart deploy completes.
- 20:14:00 catalog config push renders the pool as 4. 20:14:12 the queue reaches the 1000 ms timeout: OUTAGE BEGINS.
- 20:16 SLO burn page; incident declared, one incident commander named.
- 20:16 to 20:22 triage; the cart deploy is investigated first.
- 20:22 catalog pool wait found at 988 ms against a 12 ms query; the push becomes the leading hypothesis. Pool metrics, one stack dump and the rendered config are saved.
- 20:27 revert applied; errors stop: OUTAGE ENDS.
- 20:29 all signals back to baseline.
- Next day: bisection on a canary copy of catalog, fed mirrored traffic, identifies render r11 in 4 tests.

**Lessons learned**

**What went well**: the symptom-based page fired in 2 minutes; grouping kept it to one page; the revert was a known, rehearsed action.

**What went wrong**: no validation on rendered configs; no pool-wait signal; six minutes spent on cart.

**Where we got lucky**: load was 360 a second. Below 333 the bad pool would have shipped silently and failed at the next peak.

**Action items**

1. Validate the rendered config against a schema that rejects a pool below what current peak load needs, and fail the push. Type prevent; owner catalog team; bug CAT-101.
2. Export pool wait separately from query time, and show pool saturation as unpaged context. Type mitigate; owner catalog team; bug CAT-102.
3. Serve a stale cached price when catalog fails. Type mitigate; owner pricing team; bug PRC-57.
4. Let checkout degrade (accept the order with a cached price) instead of failing it. Type mitigate; owner checkout team; bug CHK-310.
5. Show deploys, config pushes and flag flips on every service dashboard as one change timeline. Type process; owner SRE; bug SRE-88.
6. Rewrite per-pod alert rules as per-service rules. Type process; owner SRE; bug SRE-89.

Note what the document leaves out: no names in the timeline, no "human error", and one action item per contributing factor. Richard Cook's [How Complex Systems Fail](https://how.complexsystems.fail/) puts the reason bluntly: catastrophe requires multiple failures, and post-accident attribution to a single root cause is fundamentally wrong. A security incident uses a different template with containment and evidence handling; the incident-response-forensics course owns that variant.

> **key:** The one thing to keep: triage narrows, mitigation buys time, and the postmortem is where the next incident gets cheaper. Each of the three uses a different artifact: the dependency graph and the distributions for narrowing, a rehearsed rollback or kill switch for mitigating, and a list of named conditions with owners for not doing it again.

**Quiz:** Which of these action items from our incident is most likely to prevent a recurrence of the same class of failure?
A. Add a dashboard panel for catalog pool wait time
B. Require a second reviewer on catalog config changes
C. Add an alert on catalog p99 latency above 200 ms
D. Validate the rendered config against a schema that rejects a pool below the measured requirement, and fail the push

*Answer:* D. Validate the rendered config against a schema that rejects a pool below the measured requirement, and fail the push. The schema check removes the class: no rendered config below the needed pool size can ever be applied, by any person, at any hour. The dashboard and the p99 alert shorten detection and triage, which is valuable but reactive. A second reviewer adds a human check to a value that was machine-generated and was not read by the first human either, which is exactly the kind of item that feels responsible and changes nothing.

**Quiz:** A reviewer rejects the postmortem because the Root Cause field says three things. Based on how the SRE book and Allspaw's writing treat causes, what is the better response?
A. Keep all three: complex systems fail from several conditions that are individually insufficient and jointly sufficient, which is why the field is plural and each condition gets an action item
B. Pick the earliest event in the timeline, since it caused the others
C. Pick the one with the most direct mechanism and list the others as background
D. Rewrite it as a chain of five whys so the single deepest cause becomes clear

*Answer:* A. Keep all three: complex systems fail from several conditions that are individually insufficient and jointly sufficient, which is why the field is plural and each condition gets an action item. The troubleshooting chapter notes that multiple factors may each be insufficient yet jointly causal, Google's template says Root Causes, and Allspaw's objection to the Five Whys is precisely that a linear chain forces a single terminal cause, usually a person. Picking the earliest event or the most vivid mechanism discards the conditions whose removal would have changed the outcome.

**Quiz:** Your organisation writes excellent postmortems and the same class of incident keeps recurring. Which measurement would tell you where the process is leaking?
A. Mean time to resolution for the recurring class
B. Number of postmortems written per quarter
C. The fraction of action items with an owner, a bug and a priority that were completed, broken down by type
D. Number of alerts fired per incident

*Answer:* C. The fraction of action items with an owner, a bug and a priority that were completed, broken down by type. Writing the document is not the mechanism that reduces recurrence; completing the typed, owned, tracked items is. Counting postmortems measures effort, and MTTR measures response rather than prevention. If completion is low, the leak is in prioritisation; if completion is high and recurrence continues, the items are not naming the right conditions.

## Lesson 11: Lab: find injected faults in the OpenTelemetry Demo

Root cause analysis is learned by doing it on a system where you do not know the answer. The [OpenTelemetry Demo](https://opentelemetry.io/docs/demo/) is a small online shop made of many services (frontend, cart, checkout, payment, product catalog, recommendation, ad, and consumers of Kafka, a message queue, such as fraud detection) with Prometheus, Grafana (dashboards) and Jaeger (the trace viewer of lesson 5) already wired up. Faults are injected with feature flags served by flagd, an open-source flag service, so a partner can break something without telling you.

This lab needs Docker and a fair amount of memory. The steps come from the demo's documentation, which changes often, so check the [feature flag page](https://opentelemetry.io/docs/demo/feature-flags/) for the current list. A small Python version that needs no Docker is at the end.

```
# From the demo docs:
# needs Docker, Docker Compose v2.0.0+, about 6 GB of RAM
# (about 3 GB in minimal mode, which leaves out Kafka) and 14 GB of disk.
git clone https://github.com/open-telemetry/opentelemetry-demo.git
cd opentelemetry-demo/
make start            # or: make start-minimal

# UIs, all behind the frontend proxy on port 8080:
#   http://localhost:8080/            web store
#   http://localhost:8080/grafana/    dashboards
#   http://localhost:8080/jaeger/ui/  traces
#   http://localhost:8080/feature     flagd UI, to flip flags

# Your partner, or this line, picks the hidden fault:
python3 -c "import random; print(random.choice(['paymentFailure', 'productCatalogFailure', 'recommendationCacheFailure', 'adHighCpu', 'kafkaQueueProblems']))"
```
*Setup from the demo's Docker deployment docs, and a one-line random picker for the hidden flag.*

Five flags, plus one extra, make good exercises, one per technique, with the behavior each one injects according to the docs:

- **paymentFailure**: an error on the selected percentage of `charge` calls in the payment service. Golden signals and the frontier.
- **productCatalogFailure**: an error on `GetProduct` for one product ID only. A slicing exercise.
- **recommendationCacheFailure**: a memory leak from an exponentially growing cache, triggered by roughly half of requests. A USE exercise.
- **adHighCpu**: high CPU load in the ad service; set CPU limits on the container to turn it into throttling. A saturation exercise.
- **productCatalogLockContention** (an extra): holds an exclusive lock on the catalog's products table, blocking other queries; the closest match to this course's pool incident, a USE check on a lock.
- **kafkaQueueProblems**: the fraud-detection consumer sleeps per record and checkout resends each order message extra times, so the consumer falls behind and consumer lag climbs. A queue with no user-facing symptom.

**Animation: The procedure for every run**
1. Every run follows the same path from the course: symptom, RED per service, frontier, one slow trace, a slice, USE inside the suspect, the change, then mitigation and a write-up.
2. paymentFailure: errors appear on payment's charge calls and on checkout above it. The frontier stops at payment, and the error rate tracks the percentage your partner chose.
3. productCatalogFailure: the slice does the work. Failed GetProduct spans all carry one product ID, a value with a small share of traffic and all of the failures.
4. recommendationCacheFailure and adHighCpu: USE inside the service. Memory or CPU climbs on one service, and with CPU limits set the saturation shows up as throttling.
5. kafkaQueueProblems: consumer lag climbs while the shop looks healthy, because fraud detection is off the user's request path. Saturation of a queue, not an error.
6. Every run ends the same way: note the flag flip as the change, turn the flag off as the mitigation, then write the one-page postmortem from lesson 10.

For each run:

1. Start from a symptom, not from the flag list: the demo's Grafana dashboard charts latency and error rate per service from span metrics.
2. Read rate, errors and duration per service and find the anomalous frontier (lesson 4), then apply the magnitude test.
3. Open a slow or failed trace in Jaeger and find the critical-path span and any untraced gap (lesson 5).
4. Slice the failing spans by attribute with Jaeger's tag search and compare against the rest (lesson 6).
5. Inside the suspect service, run the USE checklist (lesson 3).
6. Treat the flag flip as the change event (lesson 7). Ask whether your change log would have shown it.
7. Mitigate by turning the flag off, then write the postmortem using lesson 10's structure, timestamps included.

**Predict:** Before you look: what evidence should productCatalogFailure and paymentFailure each leave, and which technique finds each fastest?

*Answer:* **productCatalogFailure** fails `GetProduct` for one product ID (`OLJCESPC7Z` in the docs). The fault is tied to an input, not a host, so slicing by instance shows nothing. Slicing failed spans by the product ID attribute puts all failures on one value whose share of traffic is small: high explanatory power and high surprise.

**paymentFailure** fails the chosen percentage of `charge` calls. Errors appear on payment and on checkout above it. Nothing payment calls is anomalous, so the frontier rule stops at payment, and the error rate matches the percentage your partner set.

**Predict:** And for recommendationCacheFailure, adHighCpu and kafkaQueueProblems?

*Answer:* **recommendationCacheFailure**: the demo's walkthrough shows spiky CPU, intermittent memory spikes and a long latency tail on the recommendation service. Slow traces have the cache-hit attribute set to false and a very large product count; comparing cache_hit true against false in Jaeger shows the misses are slower.

**adHighCpu**: the ad service's CPU rises. With a CPU limit set, saturation shows as throttling: apply USE to the container's limit, not the host.

**kafkaQueueProblems**: fraud detection's consumer lag climbs while checkout keeps producing. The shop may look healthy, since the consumer is off the request path: a saturated queue, found only if it is on your USE list.

No Docker, or a small machine? This Python script plays the course incident instead: per-service p99 for each minute from 20:08, the change log, and a hidden first bad render among 16. Implement the three functions yourself, using the frontier rule and magnitude test from lesson 4 and the bisection from lesson 7, then compare with the output below. This seed hides render 7, not the incident's r11; change it to hide a different render, and add a dimension such as cache outcome to practise lesson 6.

```
import random
DEPS = {"edge": ["checkout"], "checkout": ["cart", "pricing"], "cart": ["sessions"],
        "pricing": ["catalog"], "catalog": ["catalogdb"], "sessions": [], "catalogdb": []}
BASE = {"edge": 40, "checkout": 38, "cart": 33, "pricing": 30,
        "catalog": 12, "sessions": 9, "catalogdb": 12}
FAULT = {"edge": 1025, "checkout": 1023, "cart": 41, "pricing": 1018, "catalog": 1000}
CHANGES = [("20:09", "cart", "deploy"), ("20:14", "catalog", "config push")]
BAD = random.Random(7).randint(2, 16)       # hidden first bad render

def p99(svc, minute):                       # minute 0 is 20:08
    return FAULT.get(svc, BASE[svc]) if 6 <= minute < 19 else BASE[svc]

def canary_p99(render):
    return 1000 if render >= BAD else 13

# ---- learner writes these three ----
def frontier(minute):
    bad = {s for s in DEPS if p99(s, minute) > 1.2 * BASE[s]}
    return sorted(s for s in bad if not set(DEPS[s]) & bad)

def explains(s, minute, symptom="checkout"):
    grow = lambda x: p99(x, minute) - BASE[x]
    return grow(s) >= 0.5 * grow(symptom)

def bisect(lo=1, hi=16):
    tests = 0
    while hi - lo > 1:
        mid = (lo + hi) // 2; tests += 1
        if canary_p99(mid) > 200: hi = mid
        else: lo = mid
    return hi, tests

print("20:17 frontier:", frontier(9))
cands = [s for s in frontier(9) if explains(s, 9)]
print("after magnitude test:", cands)
print("changes:", [c for c in CHANGES if c[1] in cands])
print("first bad render, tests:", bisect(), "answer:", BAD)
```
*Run with Python 3. Output: 20:17 frontier: ['cart', 'catalog']; after magnitude test: ['catalog']; changes: [('20:14', 'catalog', 'config push')]; first bad render, tests: (7, 4) answer: 7.*

**Quiz:** In the demo your partner enables productCatalogFailure. Errors rise on the frontend and the product catalog, every product catalog instance shows the same error rate, and no dependency of the product catalog is anomalous. Which single move localizes the fault fastest?
A. Bisect the product catalog's recent deploys on a canary
B. Slice the failed GetProduct spans by product ID and compare each ID's share of failures with its share of requests
C. Run the USE checklist on the product catalog's CPU and memory
D. Restart the product catalog and watch whether the errors return

*Answer:* B. Slice the failed GetProduct spans by product ID and compare each ID's share of failures with its share of requests. Equal error rates across instances rule out a bad host, and the frontier already points at the product catalog, so the open question is which requests fail. One product ID holding all the failures with a small share of traffic answers it immediately. There is no deploy to bisect, since the change was a flag; CPU and memory are fine; a restart hides evidence and changes nothing.

## Sources

- [Google SRE book, Chapter 12: Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [Google SRE book, Chapter 6: Monitoring Distributed Systems (four golden signals)](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE book, Chapter 14: Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE book, Chapter 15: Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE book, Appendix D: Example Postmortem (trigger, root causes, action items)](https://sre.google/sre-book/example-postmortem/)
- [John Allspaw, The Infinite Hows (or, the Dangers Of The Five Whys)](https://www.kitchensoap.com/2014/11/14/the-infinite-hows/)
- [Allspaw, Evans, Schauenberg: Etsy Debriefing Facilitation Guide](https://extfiles.etsy.com/DebriefingFacilitationGuide.pdf)
- [Prometheus Alertmanager docs: grouping, inhibition, silences](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Cloudflare: details of the outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/)
- [git-bisect documentation (binary search over changes)](https://git-scm.com/docs/git-bisect)
- [Sieve: Actionable Insights from Monitored Metrics in Microservices](https://arxiv.org/abs/1709.06686)
- [CIRCA: Causal Inference-Based Root Cause Analysis for Online Service Systems](https://arxiv.org/abs/2206.05871)
- [Brendan Gregg: The USE Method](https://www.brendangregg.com/usemethod.html)
- [Grafana Labs: The RED Method, how to instrument your services (Tom Wilkie)](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
- [Sigelman et al.: Dapper, a large-scale distributed systems tracing infrastructure](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/)
- [Zhang et al.: CRISP, critical path analysis of large-scale microservice architectures (USENIX ATC 2022)](https://www.usenix.org/conference/atc22/presentation/zhang-zhizhou)
- [Bhagwan et al.: Adtributor, revenue debugging in advertising systems (NSDI 2014)](https://www.usenix.org/conference/nsdi14/technical-sessions/presentation/bhagwan)
- [Honeycomb docs: identify outliers with BubbleUp](https://docs.honeycomb.io/investigate/analyze/identify-outliers/)
- [Google SRE book, Chapter 22: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Bronson, Aghayev, Charapko, Zhu: Metastable Failures in Distributed Systems (HotOS 2021)](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf)
- [Huang et al.: Metastable Failures in the Wild (OSDI 2022)](https://www.usenix.org/conference/osdi22/presentation/huang-lexiang)
- [AWS: Summary of the Amazon DynamoDB service disruption in US-East (September 2015)](https://aws.amazon.com/message/5467D2/)
- [AWS Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [OpenTelemetry Demo docs: feature flags for fault injection](https://opentelemetry.io/docs/demo/feature-flags/)
