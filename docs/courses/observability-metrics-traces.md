# Observability: metrics, traces, dashboards and SLOs

Counters, histograms and spans; classic and native histogram error; why labels drive cost; the OpenTelemetry pipeline with tail sampling and exemplars; choosing SLIs and SLOs; burn-rate alerts.

Performance · Core · 9 lessons · about 150 minutes · https://devdump.katkode.com/courses/observability-metrics-traces

Prerequisites: [Microbenchmarking pitfalls: when the number lies](https://devdump.katkode.com/courses/microbenchmarking-pitfalls.md), [Tail latency (p99, p99.9) and coordinated omission](https://devdump.katkode.com/courses/tail-latency-coordinated-omission.md)

## What you will learn

- Explain which questions metrics, traces and logs can each answer, and which they cannot
- Compute a classic histogram quantile by hand and bound the error that bucket choice causes
- Compute a native histogram's bucket index and error bound, and explain why schemas merge exactly
- Explain why averaging per-instance quantiles is wrong, and aggregate bucket counters instead
- Count the time series a labelled histogram creates and estimate its memory and disk cost
- Size a tail-sampling tier and explain why all spans of a trace must reach one Collector
- Write threshold-ratio SLIs in PromQL and choose targets, windows and an error budget policy
- Compute burn rates, detection times and budget spend, and lay out a dashboard for incidents

## Lesson 1: What metrics, traces and logs can each answer

At 03:12 the pager fires. The checkout service's 99th percentile latency has gone from 180 ms to 1.3 s. You open a browser and you have exactly the telemetry you decided to collect weeks ago, no more.

That is the whole subject of this course. Observability is not a product you buy; it is the shape of the data you chose to keep. Different shapes answer different questions, and during an incident you cannot go back and change the shape.

You already know from the tail latency course that the mean hides the requests users remember, and from the microbenchmarking course that a number without a stated measurement model is not evidence. Both lessons apply here, at the scale of a whole system.

Telemetry is the data a running system reports about itself. OpenTelemetry, quoted throughout this course, is an open-source standard for producing it: a specification, libraries for each language, and a separate service called the Collector that receives the data and forwards it to storage.

OpenTelemetry calls the kinds of telemetry *signals*. The three you will meet constantly are metrics, traces and logs.

A **metric** is a number accumulated or sampled over time and stored as a *time series*: a metric name, a set of label key-value pairs, and a stream of (timestamp, value) pairs. Every request contributes to it, but the request's identity is gone. Metrics are cheap per request and expensive per distinct label combination.

A **trace** follows one request across processes. It is a tree of *spans*, where each span is one operation and records its parent, so the tree shows what waited on what. All spans of one trace share a trace id, a random identifier that ties them together. Traces carry per-request detail, which is why they are almost always sampled.

A **log** is a timestamped record of a single event, with whatever fields you put in it. Cardinality is the number of distinct values a field can take: an HTTP status class has a handful, an account id can have millions. Logs carry the highest-cardinality detail (which account, which SQL statement) and cost the most per event.

The metric examples in this course use Prometheus, an open-source monitoring system. Your service links a Prometheus client library, which keeps the numbers in memory and serves them as a plain-text page, usually at the path /metrics. A Prometheus server fetches that page from every service at a fixed interval, often 15 seconds, and each fetch is called a scrape.

**Animation: One checkout request, three lenses**
1. One checkout request crosses six components. Each one can emit all three signals, and each signal shows a different slice of this picture.
2. Metrics: one aggregate per component per scrape. You can see that payments and the database are slow in the same minute, but no metric says that this payments call waited on that query.
3. A trace follows one request and records parent and child spans, so the 1.21 s inside payments is visibly 0.90 s of waiting on the orders database. One request, not an average.
4. Logs: one record per event. The payments log line names the lock it waited on and the account involved, detail that no metric label should ever carry.
5. The triage order follows the signals: metrics say whether users are hurt and where, a trace says which hop inside one request, a log says exactly what that hop did.

> **key:** The shape of the data decides which questions you can ask. Metrics answer "how often, how slow, for everyone". Traces answer "where did the time go inside this one request". Logs answer "what exactly happened at this instant".

Put the limits plainly.

- Metrics **cannot** tell you that one specific request was slow because of one specific downstream call. Two percentiles rising together is a correlation, and the two percentiles may even be computed over disjoint sets of requests.
- Traces **cannot** give you an exact rate, because they are sampled. A trace count is a sample count, and turning it back into a request rate means knowing the sampling probability.
- Logs **can** answer almost anything, which is why logging every field of every request is the most expensive mistake in this list.

> **warn:** A common misconception: "we log everything, so we are observable". Logs scale with traffic times fields per event, metrics scale with the number of distinct label combinations, and traces scale with the sampling rate. Choosing where each fact lives is the design work.

**Quiz:** Checkout p99 reads 1.3 s and the orders database p99 reads 0.9 s, both rising in the same minute. What do the metrics alone establish?
A. That checkout requests are waiting on the database
B. That the database is the root cause, since it is the deepest component
C. That the two are correlated in time, but not that any single checkout request waited on the database
D. Nothing, because percentiles from different services are never comparable

*Answer:* C. That the two are correlated in time, but not that any single checkout request waited on the database. Metrics are per-component aggregates with no request identity, so simultaneity is a hypothesis, not a causal link. The slow checkout requests and the slow queries may even be disjoint sets. A trace carries parent and child spans and settles it for one request.

**Quiz:** Which question can a sampled trace answer that a metric cannot answer even in principle?
A. How many requests per second the service handled
B. Where the time went inside one specific slow request
C. What fraction of requests exceeded 900 ms over the last 30 days
D. Whether the error rate is rising

*Answer:* B. Where the time went inside one specific slow request. The other three are ratios or rates over all requests, which is exactly what metrics are for and what sampled traces are bad at. Only the trace keeps the causal structure of an individual request: which child span held the parent open and for how long.

## Lesson 2: Counters, gauges, histograms, and the quantile you must not average

Prometheus defines four metric types, and the choice is not cosmetic: it decides what you are allowed to compute later.

A **counter** is cumulative and monotonically increasing. The docs are explicit that its value can only go up, or reset to zero on restart, and that it should not be used for values that can decrease. It produces a single float time series.

A **gauge** is a single numerical value that can rise and fall: queue depth, in-flight requests, free bytes. Also one series.

Why prefer a counter over a gauge for "requests per second"? Because a counter is robust to missed scrapes. If your collector misses two scrapes, a gauge of "requests in the last interval" loses those requests forever, while the counter still carries them: you recover the rate by differencing.

You never graph a counter directly. You apply `rate()`, which, in the words of the docs for PromQL, the Prometheus Query Language, automatically adjusts for breaks in monotonicity such as counter resets due to target restarts. A target is one endpoint that Prometheus scrapes.

**Animation: A counter, eight scrapes, one restart**
1. Eight scrapes of http_requests_total, 15 s apart. A counter only moves up, so each scrape is a running total since process start, never a rate.
2. Scrape 5 reads 12, far below the 1120 before it. The process restarted and the counter began again at zero. This is the one legal way a counter goes down.
3. rate() differences consecutive samples and, on a break in monotonicity, treats the new value as the increase since the reset: 1120 then 12 contributes 12, not minus 1108.
4. Total increase over the window is 193 requests in 105 s, about 1.84 requests per second. Subtracting first from last would have reported minus 8.8 per second.

$$
\frac{30+31+28+31+12+32+29}{105\ \text{s}} = \frac{193}{105\ \text{s}} \approx 1.84\ \text{s}^{-1}
$$
*The seven increases between scrapes sum to 193 requests over 105 seconds: about 1.84 per second. The 12 is the post-restart value, used as the increase across the reset. Real rate() also extrapolates slightly to the window edges; the arithmetic above is the idea without that correction.*

> **warn:** Never compute a rate as last value minus first value over a counter. One restart in the window turns a positive rate into a large negative number, and `rate()` exists precisely to handle that case for you.

A **histogram** counts observations into configurable buckets and also tracks the sum of all observed values. For a classic histogram the client exposes:

- `<name>_bucket{le="<upper inclusive bound>"}`, one **cumulative** counter per bucket, where `le` means less or equal;
- `<name>_sum`, the total of all observed values;
- `<name>_count`, the number of observations, identical to the `le="+Inf"` bucket. +Inf is positive infinity, so that last bucket's bound is above every possible value and it counts every observation.

All of those are counters. An observation only increments counters, which is why histograms are cheap to record.

```
# HELP http_request_duration_seconds Request duration.
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.05"}  10
http_request_duration_seconds_bucket{le="0.1"}   60
http_request_duration_seconds_bucket{le="0.25"}  90
http_request_duration_seconds_bucket{le="0.5"}   97
http_request_duration_seconds_bucket{le="1.0"}  100
http_request_duration_seconds_bucket{le="+Inf"} 100
http_request_duration_seconds_sum              13.6
http_request_duration_seconds_count             100
```
*What a classic histogram looks like on the /metrics endpoint after 100 requests. The bucket counts are cumulative, so each one includes the ones before it.*

A **summary** also tracks count and sum, but it computes configurable quantiles inside the instrumented process over a sliding time window, exposing `<name>{quantile="0.95"}` and friends.

That sounds convenient and it is a trap. The quantiles and the window are fixed at instrumentation time, so you cannot ask for p99.9 later without a redeploy. Observation is relatively expensive because of the streaming quantile computation. And the Prometheus docs list summaries flatly as "Not aggregatable". OpenTelemetry's metrics data model agrees, marking Summary as legacy and noting that summary points cannot always be merged in a meaningful way.

The tail latency course showed that averaging two p99 values gives a number no request produced. Why can a precomputed quantile not be aggregated? Because a quantile is a position in a distribution, and positions do not add. Only counts add.

This is the same point Gil Tene makes in [How NOT to Measure Latency](https://www.infoq.com/presentations/latency-response-time/): a percentile is a property of a specific set of measurements, and arithmetic on percentiles from different sets is not arithmetic on anything.

**Predict:** Instance A served 1900 requests, all exactly 50 ms. Instance B served 100 requests, all exactly 2000 ms. Your panel shows the average of the two reported p95 values. Is it above or below the true p95 of the 2000 pooled requests, and by how much?

*Answer:* Instance A's p95 is 50 ms; instance B's p95 is 2000 ms; their average is **1025 ms**.

Pool the 2000 requests: 1900 at 50 ms, then 100 at 2000 ms. The nearest-rank p95 is the value at rank 0.95 times 2000, the 1900th value, which is **50 ms**.

The panel reads 20.5 times the truth, and it reads 1025 ms when no single request ever took 1025 ms. The error comes entirely from the traffic imbalance: averaging gave the 100-request instance the same weight as the 1900-request one.

**Animation: Average of per-instance p95 against the real p95**
1. Traffic imbalance. A: 1900 requests at 50 ms. B: 100 requests at 2000 ms. The average of the two p95 values is 1025 ms; the pooled p95 is 50 ms, a factor of 20.5 out.
2. Equal traffic, different shapes. A: 900 at 40 ms plus 100 at 120 ms. B: 900 at 40 ms, 50 at 200 ms, 50 at 900 ms. The average still overstates: 160 ms against a true 120 ms.
3. Same two instances, now at p99: 120 ms and 900 ms average to 510 ms, while the pooled p99 is 900 ms. The error has no fixed sign, so you cannot even correct for it.

The fix is to aggregate the thing that adds. Bucket counters add, so you sum the bucket counters across instances first, keeping the `le` label, and estimate the quantile once at the end. The Prometheus docs call averaging the quantiles of a summary "statistically nonsensical values" and give exactly this replacement.

```
# wrong: the mean of 50 precomputed p95 values
avg(http_request_duration_seconds{quantile="0.95"})

# right: add the bucket counters first, estimate once
histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)
```
*The wrong panel and the right one. Note that le must survive the by clause, because the quantile estimator needs the whole cumulative curve.*

> **key:** Counts aggregate; quantiles do not. If you want to compute a percentile across instances, regions or time windows later, you must store counts per bucket now. That single decision is why histograms beat summaries almost everywhere.

**Quiz:** A service runs on 50 pods, each exporting a summary with quantile 0.95. The dashboard shows avg of those 50 values. One pod is slow. What is wrong with the panel?
A. Nothing: averaging per-pod p95 values is the standard aggregation
B. It should use max instead, which is the correct aggregate for a quantile
C. It is only wrong when the pods receive different amounts of traffic
D. The average of 50 p95 values is not the p95 of the pooled requests, and the error can go in either direction

*Answer:* D. The average of 50 p95 values is not the p95 of the pooled requests, and the error can go in either direction. Quantiles are positions in a distribution, so they do not combine by any arithmetic. Traffic imbalance makes the error worse, but the second figure scene showed equal traffic still giving 160 ms against a true 120 ms. max is an upper bound on the per-pod values, not the pooled p95 either.

**Quiz:** You must report the fraction of requests served under 300 ms, and you want to be able to change that threshold later without redeploying the service. Which instrument?
A. A histogram with a boundary at 0.3, since stored bucket counts let the server compute any threshold that has a boundary
B. A summary configured with quantile 0.95
C. A gauge set to the duration of the last request
D. A counter incremented whenever a request finishes under 300 ms

*Answer:* A. A histogram with a boundary at 0.3, since stored bucket counts let the server compute any threshold that has a boundary. The counter answers today's question exactly but hard-codes 300 ms into the binary. The summary fixes the quantiles, not a threshold, at instrumentation time. The gauge throws away every request but the last. Only the histogram keeps counts you can query differently later, limited to the boundaries you chose.

## Lesson 3: Inside a classic histogram: buckets, cumulative counts, interpolation

A classic histogram is a row of counters and nothing more. When the client records `observe(v)` it increments every bucket whose upper bound is greater than or equal to `v`, adds `v` to `_sum`, and adds 1 to `_count`.

That is the whole data structure. Everything you later call a percentile is reconstructed from those counts, and the reconstruction is where the error lives.

**Animation: What observe() touches**
1. Five bucket counters, a sum and a count, all starting at zero. The le label is the inclusive upper bound, and the counters are cumulative: le = 1 counts everything at or below 1 s.
2. observe(0.42): 0.42 is at or below 0.5, so every bucket from le = 0.5 upward gains 1 and the two below stay at zero. _sum gains 0.42, _count gains 1.
3. observe(0.08): now every bucket moves, because 0.08 is at or below all five bounds. Note that no bucket ever stores 0.08 itself; only the counts and the running sum know it happened.
4. observe(3.0): above every finite bound, so only le = +Inf moves. _count always equals the +Inf bucket. A request slower than your largest bucket is counted, but its duration is now invisible.

Now the reconstruction. `histogram_quantile(phi, b)` takes a cumulative bucket vector and returns an estimate of the $\phi$-quantile. Here phi is the quantile written as a fraction, so 0.99 asks for p99, and b is the set of bucket counters. Reading the Prometheus source (`BucketQuantile` in `promql/quantile.go`) the algorithm is four lines:

1. `observations` is the count in the `+Inf` bucket, that is $N$.
2. `rank` is $\phi N$.
3. Binary-search the buckets, excluding `+Inf`, for the first one whose cumulative count is at or above `rank`. Call its index $b$.
4. Interpolate linearly between that bucket's bounds: start at the lower bound, then move up through the bucket's width by the fraction of its observations needed to reach the rank, that is the rank minus the count below the bucket, divided by the count inside it.

$$
\hat{q}_\phi = l_{b-1} + \bigl(l_b - l_{b-1}\bigr)\cdot\frac{\phi N - C_{b-1}}{C_b - C_{b-1}}
$$
*The l values are bucket upper bounds and the C values are cumulative counts. For b = 0 the lower bound is taken as 0. This is the step that assumes a uniform distribution of observations inside the chosen bucket.*

**Animation: Finding p50, p90 and p99 in five buckets**
1. 100 requests, five finite buckets. The middle row is how many requests landed in each bucket; only the bottom row is actually stored, as six counters.
2. p50: rank is 0.5 x 100 = 50. The first cumulative count at or above 50 is 60 at le = 0.1. Interpolating inside (0.05, 0.1] with 40 of its 50 observations: 0.05 + 0.05 x (40/50) = 90 ms.
3. p90: rank 90. The first cumulative count at or above 90 is exactly 90 at le = 0.25, so the fraction is 30/30 and the estimate lands exactly on the boundary: 250 ms.
4. p99: rank 99. The first cumulative count at or above 99 is 100 at le = 1.0, so the chosen bucket is (0.5, 1.0], which holds 3 observations and needs 2 of them.
5. Those 3 requests actually took 0.52, 0.55 and 0.98 s, so the true p99 is 550 ms. The estimate of 833 ms is 51.5 percent high, and had they been 0.95, 0.96 and 0.99 s it would have been 13.2 percent low.

$$
0.5 + (1.0 - 0.5)\cdot\frac{99 - 97}{100 - 97} = 0.5 + 0.5\cdot\frac{2}{3} = 0.8\overline{3}\ \text{s}
$$
*The p99 arithmetic in full. The estimate is pinned inside (0.5, 1.0], so no interpolation rule can be wrong by more than that bucket's width, and none can do better either: the stored counts say nothing about where inside the bucket the three values sit.*

> **warn:** Three rules from the docs and the source that bite in practice. The error is bounded by the width of the bucket the quantile falls in. The lowest bucket's lower bound is assumed to be 0 when that bucket's upper bound is above 0, and otherwise the function just returns that upper bound. If the rank falls in the `+Inf` bucket there is nothing to interpolate, so you get back the upper bound of the second-highest bucket, which looks like a suspiciously round constant on your graph.

**Predict:** The Go client's default buckets are 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10 seconds. A service has a 60 ms median and a slow path near 800 ms. How wrong will the default-bucket p90 and p99 be?

*Answer:* Measured on 10,000 simulated requests (95 percent lognormal around 60 ms, 5 percent lognormal around 800 ms). Lognormal means the logarithm of the latency is normally distributed, which gives the long right tail real latencies show:

- true p50 61.9 ms, estimate 67.2 ms, **+8.6 percent**
- true p90 124.3 ms, estimate 187.9 ms, **+51.2 percent**
- true p99 1048.7 ms, estimate 1309.5 ms, **+24.9 percent**

The p90 is the worst because the whole region from 100 ms to 250 ms is one bucket, and the default set has no boundary anywhere near 124 ms. The defaults are not wrong; they are a guess about a service you are not running.

**Animation: Same 10,000 requests, three bucket sets**
1. p99. Coarse buckets put the rank in (1, 10] and interpolate to 2857 ms, 172 percent high. The defaults give 1309 ms. Buckets placed around the observed slow path, with extra bounds just above the true p90 and p99, give 1059 ms against a true 1049 ms.
2. p90 is where coarse buckets fail hardest: the rank falls in (0.1, 1], a bucket 900 ms wide, so the estimate is 500 ms against a true 124 ms, 302 percent high.
3. p50 is easy for everyone, because half the mass sits in a narrow region that every bucket set resolves. Coarse buckets are even slightly low here, at 60 ms against 62 ms.

Reading that figure the right way: the estimate is not noisy, it is *biased by your bucket layout*, and the bias is stable. A p90 panel reading 188 ms will read 188 ms all week while the real p90 is 124 ms.

How to choose boundaries. Put them where you intend to make decisions: at your SLO threshold (a service level objective, the latency or error target you commit to, which lesson 8 builds), and spaced geometrically (each bound roughly 1.5x to 3x the previous one) across the range you actually serve. Google's book Site Reliability Engineering (SRE) makes the same recommendation, suggesting latency buckets roughly a factor of 3 apart. Then check the figure above against your own data rather than trusting the defaults.

Summaries have error too, but in a different dimension, and the Prometheus histograms page shows why that matters. A summary's error is configured in $\phi$: a summary configured as 0.95 with error 0.01 may report any value between the 94th and 96th percentile. In the page's example the 94th percentile is 270 ms and the 96th is 330 ms, so against a 300 ms SLO the reported p95 can land on either side.

A histogram's error is in the *observed value*, bounded by the width of one bucket. With a boundary exactly at the 300 ms threshold, the counts say precisely how many requests were inside or outside it, even when the interpolated percentile is off. The docs' summary: with a broad distribution, a small change in $\phi$ moves the value a lot; with a sharp distribution, a narrow range of values covers a wide range of $\phi$.

```
# p99 across every instance of the service, last 5 minutes
histogram_quantile(
  0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)

# fraction of requests inside a 300 ms target, which needs a
# boundary at exactly le="0.3" to be answerable at all
sum(rate(http_request_duration_seconds_bucket{le="0.3"}[5m]))
  /
sum(rate(http_request_duration_seconds_count[5m]))
```
*Aggregating classic histograms correctly: rate() each bucket counter, sum keeping le, then estimate. Classic histograms with different bucket boundaries are generally not aggregatable, so the boundaries must match across instances.*

Prometheus now also offers **native histograms**, where you pick a resolution instead of boundaries and the buckets follow an exponential schema covering the whole range. The docs' advice is direct: if you can, use native histograms and prefer them over both classic histograms and summaries. The next lesson takes them apart: the schema formula, the error it guarantees, how PromQL interpolates inside one of their buckets, and why any two of them can be added.

> **key:** A classic histogram quantile is an interpolation inside one bucket. Its error is bounded by that bucket's width and nothing else, so a percentile panel is only as good as the boundary you placed next to the value you care about.

**Quiz:** A classic histogram has bounds 0.1, 1, 10 and +Inf with cumulative counts 8300, 9874, 10000, 10000 out of 10000 observations. What does histogram_quantile(0.99, ...) return?
A. 10 s, the upper bound of the bucket where the rank falls
B. 1 s, the upper bound of the bucket below the rank
C. 2.857 s, interpolating linearly inside the 1 s to 10 s bucket
D. NaN, because no observations fall above 10 s

*Answer:* C. 2.857 s, interpolating linearly inside the 1 s to 10 s bucket. The rank is 0.99 x 10000 = 9900. The first cumulative count at or above 9900 is 10000 at le = 10. Within that bucket the count is 10000 minus 9874 = 126 and the rank offset is 9900 minus 9874 = 26, so the estimate is 1 + 9 x (26/126) = 2.857 s. The true p99 of this data is 1049 ms.

**Quiz:** Your p99 panel reads exactly 10.0 s minute after minute, and 10 is your largest finite bucket bound. What is the most likely explanation?
A. A counter reset corrupted the bucket counts
B. The rank falls in the +Inf bucket, so the function returns the second-highest bound
C. Requests really do take 10.0 s, consistently
D. histogram_quantile cannot interpolate in the top bucket and is returning NaN, rendered as 10

*Answer:* B. The rank falls in the +Inf bucket, so the function returns the second-highest bound. More than 1 percent of requests are above 10 s, so the rank lands in the +Inf bucket. There is no finite upper bound to interpolate towards, and the documented behaviour is to return the upper bound of the second-highest bucket. A constant reading at a bucket boundary is the signature. The fix is a larger top bound, not a different query.

## Lesson 4: Exponential histograms: native buckets, OpenTelemetry scale, sketches

Start with the failure the native histogram spec itself uses as its example. An endpoint answers almost every request in about 110 ms, and a classic histogram has boundaries at 100 ms and 200 ms. Nearly everything lands in one bucket, so linear interpolation estimates the median at 150 ms and p90 at 190 ms. The data never moved; the bucket layout invented the gap.

The fix is to stop choosing boundaries and choose a *resolution* instead. Make every boundary the previous one times a fixed growth factor, so each bucket is the same width relative to the values in it. Then the relative error is the same at 2 ms as at 2 s, and you no longer need to know in advance where your latencies live.

Prometheus calls these **native histograms**, and the standard ones use an exponential **schema**: a small signed integer $n$, currently from -4 to 8. For $n \ge 0$, schema $n$ splits every power of two into $2^n$ buckets; in general the growth factor from one boundary to the next is $2^{2^{-n}}$, and 1 is always a boundary. Schema 0 has factor 2 (boundaries ..., 0.25, 0.5, 1, 2, 4, ...); schema 3 has factor $2^{1/8} \approx 1.0905$; schema 8 has $2^{1/256} \approx 1.0027$.

A bucket is named by an integer index $i$, which may be negative. From the spec, the positive bucket $i$ holds values greater than its lower limit and at most its upper limit:

$$
\text{bucket } i = \left(\gamma^{\,i-1},\ \gamma^{\,i}\right], \qquad \gamma = 2^{2^{-n}}, \qquad i = \left\lceil 2^{n}\log_2 v \right\rceil
$$
*gamma is the growth factor for schema n. The index of an observation v is the smallest i with v at or below gamma to the i, which is the ceiling shown. Negative values use a mirrored list of buckets, and values very close to 0 go to a separate zero bucket.*

**Predict:** At schema 3, which bucket does a 124 ms observation (0.124 s) land in, and what are that bucket's limits?

*Answer:* $\log_2 0.124 = -3.0116$. Times $2^3 = 8$ gives $-24.09$, and the ceiling is **index -24**.

The upper limit is $2^{-24/8} = 2^{-3} = 0.125$ s and the lower limit is $2^{-25/8} = 0.1146$ s, so the bucket is (114.6 ms, 125 ms]. Whatever the true value inside it, a quantile that lands here is pinned within a 10.4 ms range, about 9 percent of the value, with no configuration beyond the number 3.

How big is the error? The OpenTelemetry metrics SDK spec states it for exactly this bucket shape: take half the bucket width divided by the bucket midpoint, which is the same in every bucket, $(\gamma - 1)/(\gamma + 1)$. Computed for three schemas: schema 0 gives **33.3 percent**, schema 3 gives **4.33 percent**, schema 8 gives **0.135 percent**.

Read that as the error of reporting a bucket's midpoint for any value inside it. PromQL does not report the midpoint: inside an exponential bucket it interpolates on a logarithmic scale (more below), so a single estimate can sit anywhere in the bucket. The hard guarantee is the bucket itself, a factor of $\gamma$ wide, which at schema 3 is 9.05 percent.

**Animation: Midpoint relative error by schema**
1. Each step up in schema doubles the number of buckets per power of two and roughly halves the relative error. Below schema 0 the factor is 4, 16, 256 and 65536, useful only for very coarse data.
2. Schema 3, factor 1.0905, is what a bucket factor of 1.1 gives, the default the spec suggests for client libraries: the client picks the coarsest schema whose growth factor is not larger than the one you ask for.
3. Schema 8 resolves values to 0.135 percent, but covering 1 ms to 10 s then needs about 3,400 possible buckets instead of 107 at schema 3. Resolution is paid for in buckets, which is why clients cap the count.

Why can such a histogram be cheap? Because only populated buckets are stored. The spec represents them as **spans**, pairs of (offset, length) that say where a run of consecutive populated buckets starts, followed by one count per bucket written as a **delta** from the previous bucket's count, which keeps the integers small. A **zero bucket** counts observations within a small threshold of 0, and negative observations get their own spans.

In the Prometheus storage engine, which the next lesson opens up, a native histogram is one time series whose every sample carries all of its buckets, rather than one series per bucket. Take a 10,000-request mixture like the last lesson's, drawn afresh: 95 percent lognormal with median 60 ms and log-spread 0.45, 5 percent with median 800 ms and log-spread 0.40. Its values run from 9.0 ms to 2.95 s; at schema 3 that is a range of 68 bucket indexes, of which 63 are populated.

```
schema:          3
zero_threshold:  2^-128          zero_count: 0
count:           10000           sum: 1053.2
positive_span:   [-54, 1] [1, 1] [2, 58] [2, 3]     # (offset, length)
                 # buckets -54 | -52 | -49 .. 8 | 11 .. 13
positive_delta:  1, 0, 5, 0, 10, 2, ...             # 63 values in all
                 # counts:    1, 1, 6, 6, 16, 18, ...
```
*What one native histogram sample holds for those 10,000 requests at schema 3 (computed by script). Four spans cover the 63 populated buckets; the five unpopulated ones inside the range cost nothing.*

**Animation: Lowering the schema by merging neighbours**
1. The eight schema-3 buckets between 62.5 ms and 125 ms, with real counts from the 10,000 requests. Each upper limit is the previous one times 1.0905.
2. The 124 ms observation from the predict lands in the last cell, (114.6, 125.0], index -24.
3. Schema 2 halves the resolution: every boundary of schema 2 is also a boundary of schema 3, so each pair simply adds up (730 + 677 = 1407). No observation is guessed at.
4. Schema 1 merges pairs again: 2608 below 88.4 ms and 1392 above it.
5. Schema 0 leaves one bucket, (62.5, 125] ms, holding 4000, exactly what a schema-0 histogram of the same data stores. Merging is exact in this direction, and only in this direction.

That exact merge is what makes native histograms aggregatable. The spec guarantees that schema $n+1$ converts to schema $n$ by merging neighbouring buckets, so when PromQL adds histograms with different schemas it lowers each to the lowest common one and then adds bucket by bucket. Schema-5 index $k$ maps to schema-3 index $\lceil k/4 \rceil$, and checking that on the data above reproduces the schema-3 counts exactly.

The same move limits memory. A wide or attacker-controlled spread of values could create many buckets, so the spec asks clients to offer a bucket limit; 160 is a typical value. The Go client's strategy, when the limit is exceeded, is to reset the histogram if it is old enough, otherwise widen the zero bucket, and finally lower the schema one step at a time until the count fits.

OpenTelemetry's **ExponentialHistogram** uses the same base, $2^{2^{-\text{scale}}}$, with *scale* playing the role of schema; the spec's differences are that OpenTelemetry also allows scales below -4 and above 8, uses a dense list (one offset plus consecutive counts), and shifts the index by one, so Prometheus bucket $n$ is OpenTelemetry bucket $n-1$. The SDK's default aggregation has **MaxSize 160** buckets and **MaxScale 20**. It starts at the maximum scale and lowers the scale as the observed range grows, keeping the highest resolution that fits in 160 buckets.

The run below feeds the same 10,000 values to the Python SDK, once with the default size and once capped at 40 buckets.

```
import math, numpy as np
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import InMemoryMetricReader
from opentelemetry.sdk.metrics.view import View, ExponentialBucketHistogramAggregation

rng = np.random.default_rng(2025)
lat = np.concatenate([rng.lognormal(math.log(0.060), 0.45, 9500),
                      rng.lognormal(math.log(0.800), 0.40, 500)])

def point(reader):
    m = reader.get_metrics_data().resource_metrics[0].scope_metrics[0].metrics[0]
    return m.data.data_points[0]

for max_size in (160, 40):
    reader = InMemoryMetricReader()
    agg = ExponentialBucketHistogramAggregation(max_size=max_size)
    meter = MeterProvider(metric_readers=[reader],
                          views=[View(instrument_name="latency", aggregation=agg)]
                          ).get_meter("demo")
    h = meter.create_histogram("latency", unit="s")
    h.record(float(lat[0]))
    print(f"max_size={max_size}: 1 value      scale={point(reader).scale}")
    for v in lat[1:]:
        h.record(float(v))
    p = point(reader)
    used = [i for i, c in enumerate(p.positive.bucket_counts) if c]
    print(f"max_size={max_size}: {p.count} values scale={p.scale} "
          f"base={2 ** (2 ** -p.scale):.4f} "
          f"indexes {p.positive.offset}..{p.positive.offset + used[-1]}")

# output
# max_size=160: 1 value      scale=20
# max_size=160: 10000 values scale=4 base=1.0443 indexes -109..25
# max_size=40: 1 value      scale=20
# max_size=40: 10000 values scale=2 base=1.1892 indexes -28..6
```
*OpenTelemetry Python SDK 1.45, run locally with an in-memory reader (nothing exported). Real output: a single value sits at scale 20; the 9 ms to 2.95 s range forces scale 4 within 160 buckets, or scale 2 within 40.*

Querying changes in one important way. For classic histograms `histogram_quantile` assumes values are spread uniformly inside a bucket. For standard exponential buckets it uses **exponential interpolation**, which the spec motivates by assuming that splitting a bucket in two (raising the schema by one) would put similar populations in both halves. In the Prometheus source that is linear interpolation on $\log_2$: the estimate is $l \cdot (u/l)^f$ for a bucket $(l, u]$ and a fraction $f$ of its observations.

The companion function `histogram_fraction(lower, upper, b)` estimates the fraction of observations between two values, so "what fraction finished within 300 ms" no longer needs a boundary at 0.3. It is an estimate unless both limits sit on bucket boundaries, using the same interpolation. It also accepts classic histograms, where limits far from a boundary give large errors.

**Animation: Same 10,000 requests: classic defaults against native**
1. p90. The classic default buckets put it in (100, 250] and read 188.5 ms, 51 percent high. Native schema 0, with buckets only a factor of 2 wide, reads 124.8 ms; schema 3 reads 124.5 ms, the true value.
2. p99. Classic defaults read 1275 ms, 21.8 percent high. Schema 0 reads 1137 ms (+8.6 percent), schema 3 reads 1051 ms (+0.44 percent) against a true 1047 ms. Computed by script with the PromQL interpolation rules.
3. Simplified: this mixture is smooth, which flatters every interpolation rule. A sharp spike inside one bucket is the worst case, where only the bucket width bounds the error. Fresh draw, so the classic numbers differ slightly from last lesson's.

```
# p99 across all instances: sum the histograms, estimate once
histogram_quantile(0.99, sum(rate(http_request_duration_seconds[5m])))

# fraction of requests that finished within 300 ms (an estimate
# unless 0.3 is a bucket boundary)
histogram_fraction(0, 0.3, sum(rate(http_request_duration_seconds[5m])))

# the classic equivalent needs a bucket at exactly le="0.3"
sum(rate(http_request_duration_seconds_bucket{le="0.3"}[5m]))
  / sum(rate(http_request_duration_seconds_count[5m]))
```
*The PromQL for native histograms: there is no _bucket suffix and no le label, because one series carries the whole histogram. Syntax from the PromQL functions docs.*

When you need an exact boundary, for example an SLO threshold of 900 ms that the counts must split precisely, the spec offers **native histograms with custom buckets**, schema -53, where the boundaries are listed explicitly. They are the native form of a classic histogram, interpolated linearly like one, and histograms with different custom boundaries are generally not mergeable, so the spec says to choose them only as an informed decision.

Outside Prometheus the same ideas appear as **quantile sketches**. [DDSketch](https://arxiv.org/abs/1908.10693) (Datadog) uses buckets $(\gamma^{i-1}, \gamma^i]$ with $\gamma = (1+\alpha)/(1-\alpha)$ and reports $2\gamma^i/(\gamma+1)$, which is within relative error $\alpha$ of the true quantile; two sketches with the same $\gamma$ merge by adding counts. [t-digest](https://arxiv.org/abs/1902.04023) instead keeps clusters of nearby values as (mean, count) pairs, sized so clusters near the tails stay small, so its accuracy is in rank and is finest at extreme quantiles. HdrHistogram's log-linear layout is covered in the tail-latency course.

> **key:** A native histogram fixes the relative resolution, not the boundaries: schema $n$ gives growth factor $2^{2^{-n}}$, a midpoint error of $(\gamma-1)/(\gamma+1)$, and buckets that merge exactly into any lower schema. That one property makes them aggregatable across instances, schemas and time.

> **warn:** `histogram_fraction(0, 0.9, ...)` on an exponential histogram is not an exact count. 0.9 s is not a power of $2^{1/8}$, so the bucket that straddles it is split by interpolation. For a ratio the SLO will be judged on, use a boundary that sits exactly on the threshold.

**Quiz:** Service A exports a native histogram at schema 3 and service B at schema 5. You query `histogram_quantile(0.99, sum(rate(lat[5m])))` across both. What does Prometheus do?
A. Converts B down to schema 3 by merging each group of four neighbouring buckets, then adds the two bucket by bucket
B. Converts A up to schema 5 by splitting each of its buckets into four equal parts
C. Returns NaN, because histograms with different schemas cannot be added
D. Computes p99 for each service separately and averages the two

*Answer:* A. Converts B down to schema 3 by merging each group of four neighbouring buckets, then adds the two bucket by bucket. Every schema-3 boundary is also a schema-5 boundary, so B's buckets merge into A's without guessing: schema-5 index k goes to ceil(k/4). Going up would require inventing how observations split inside a bucket. Averaging per-service quantiles is the mistake from lesson 2.

**Quiz:** Your SLO counts requests that finish within 900 ms, and the monthly report must split that count exactly. Which instrument fits best?
A. A native exponential histogram at schema 8, read with histogram_fraction(0, 0.9, ...)
B. A summary configured with quantile 0.99
C. A native exponential histogram at schema 3, since its error is only 4.33 percent
D. A histogram with an explicit boundary at 0.9 s: classic with le="0.9", or native with custom buckets

*Answer:* D. A histogram with an explicit boundary at 0.9 s: classic with le="0.9", or native with custom buckets. Only a boundary placed exactly on 0.9 s turns the threshold into a ratio of two stored counts. Any exponential schema straddles 0.9 s with a bucket and splits it by interpolation, however fine the schema. A summary answers a fixed quantile, not a threshold, and does not aggregate.

**Quiz:** An OpenTelemetry SDK histogram with default settings has recorded one value, so it sits at scale 20. It then records values from 1 ms to 100 s. Roughly what happens to its scale?
A. It stays at 20 and grows to millions of buckets
B. It drops until the range fits in 160 buckets, which for 1 ms to 100 s is about scale 3
C. It drops straight to scale 0
D. It switches to explicit buckets

*Answer:* B. It drops until the range fits in 160 buckets, which for 1 ms to 100 s is about scale 3. The SDK keeps the highest scale that fits the observed range in MaxSize (160) buckets. 1 ms to 100 s is a factor of 100,000, about 16.6 doublings; scale 3 needs 8 buckets per doubling, about 133 buckets, while scale 4 would need about 266. The SDK spec's own table lists scale 3 for this range.

## Lesson 5: Cardinality: labels multiply, and a histogram multiplies again

A time series is identified by its metric name plus its complete label set. The Prometheus naming guide states the consequence plainly: every unique combination of key-value label pairs represents a new time series.

That sentence is the entire cost model. A metric's cost does not scale with how many requests it observes; it scales with how many distinct label combinations exist. Ten billion requests through one unlabelled counter is still one series. Ten thousand requests through a counter labelled by user id, one per user, is ten thousand series, and each one stays on disk for the whole retention period after the user leaves.

**Animation: Four labels, 24,000 label sets**
1. A realistic label set for an HTTP counter: 4 methods, 20 route templates, 6 status codes, 50 instances. Each label looks small on its own.
2. They do not add, they multiply. Method times path is already 80 combinations.
3. Times status is 480, and times instance is 24,000 label sets for this one metric name.
4. Now make it a histogram. The Go client's default buckets give 11 finite bounds plus +Inf, that is 12 bucket series, plus _sum and _count: 14 series per label set, so 336,000 series.

$$
4 \times 20 \times 6 \times 50 = 24{,}000\ \text{label sets},\qquad 24{,}000 \times 14 = 336{,}000\ \text{series}
$$
*One metric name. The 14 is 12 bucket series (11 finite bounds plus +Inf) plus _sum and _count, which is what a Prometheus client histogram with default buckets produces per label set.*

Two consequences follow immediately.

First, a histogram is roughly an order of magnitude more expensive per label set than a counter. That is usually worth it, but it means the label set you would casually accept on a counter is the one you must argue about on a histogram.

Second, adding one label multiplies everything that came before it. Adding a `customer_id` with 200 values to this histogram does not add 200 series; it makes 67,200,000 of them.

Why do series, not samples, drive the bill? In the Prometheus storage engine, samples are grouped into two-hour blocks on disk, and the current block, the **head**, lives in memory, protected by a write-ahead log (WAL). Every active series has its own open chunk in the head, and the index that answers "which series match this selector" is an in-memory inverted index ([Ganesh Vernekar's TSDB series](https://ganeshvernekar.com/blog/prometheus-tsdb-the-head-block/)). A chunk is cut after 120 samples, 30 minutes at a 15 s scrape, then memory-mapped.

Chunks use the encoding from [Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf), Facebook's time series database: a timestamp is stored as the change in the gap since the last sample (one 0 bit for a regular scrape), a value as its XOR with the previous one (mostly zero bits for slow changes). The storage docs give 1 to 2 bytes per sample. Disk grows with samples, but memory and index grow with active series, and **churn** (a restarted pod's new `instance` value) creates a new series while the old one lingers until compaction.

**Animation: Where one series lives in the Prometheus TSDB**
1. A sample arrives and is appended to its series' open chunk in memory, and to the WAL so a crash loses nothing. The index entry for its label set was created when the series first appeared.
2. After 120 samples the chunk is full, compressed, written out and memory-mapped; only a reference stays in memory. Disk per sample is small: 1 to 2 bytes on average.
3. Every two hours of head data is compacted into an immutable block with its own index. Series that no longer receive samples are then dropped from the in-memory index.
4. Cost per active series: an index entry and an open chunk in memory, whether it gets one sample a minute or a thousand requests a second. 336,000 series means 336,000 of each.

$$
\frac{336{,}000\ \text{series}}{15\ \text{s}} = 22{,}400\ \tfrac{\text{samples}}{\text{s}}, \qquad 22{,}400 \times 1{,}296{,}000\ \text{s} \times (1\text{ to }2)\ \text{B} \approx 29\text{ to }58\ \text{GB}
$$
*The storage docs' capacity formula, needed disk = retention seconds x samples per second x bytes per sample, for the histogram above at the default 15-day retention. The docs add that cutting series beats lengthening the scrape interval, because samples within a series compress.*

**Animation: Series for one metric as the route label grows**
1. At 20 route templates, 50 instances and default buckets: 24,000 label sets, 336,000 histogram series against 24,000 for a plain counter.
2. Autoscale to 200 instances and nothing else changes, yet the histogram passes 1.3 million series. The instance label is multiplicative like every other label.
3. Back to 50 instances, now with one extra label of 200 values. The top curve is the same metric at 67 million series. This is how a monitoring system falls over in an afternoon.

> **warn:** Never put an unbounded set in a label. The naming guide names the usual offenders: do not use labels to store dimensions with high cardinality, such as user IDs, email addresses, or other unbounded sets of values. Raw URLs with query strings, trace ids, error message strings and timestamps belong on the same list.

```
# bounded: 20 route templates, not 2 million URIs
http_requests_total{method="POST", path="/orders/:id", status="500"}

# unbounded: one new series per order, kept forever
http_requests_total{method="POST", path="/orders/8831274", status="500"}

# the order id belongs on a span attribute or a log field,
# where the cost is per event rather than per distinct value
```
*The same fact, kept in the right place. The path label uses the route template, not the request URI, so its cardinality is the number of routes you wrote, not the number of users you have.*

The practical guidance in the Prometheus instrumentation docs is blunt: try to keep the cardinality of your metrics below 10, and metrics above that should be limited to a handful across your whole system. If you have a metric with cardinality over 100, or one that can grow that large, consider other approaches. The vast majority of your metrics should have no labels at all.

The positive version of the rule: metrics carry the low-cardinality facts you want to aggregate (route, status class, region), traces and logs carry the high-cardinality facts you want to look up (order id, account, SQL text). Exemplars, a trace id attached to an occasional histogram sample, are the bridge between the two, and lesson 7 shows how they are exposed and followed.

**Quiz:** You add a customer_id label with 200 values to the histogram above, which already has 24,000 label sets and 14 series per label set. How many series does that one metric become?
A. 336,200, since the new label adds 200 series
B. 67,200,000
C. 4,800,000
D. 24,000, because labels do not change the series count

*Answer:* B. 67,200,000. Labels multiply: 24,000 x 200 = 4,800,000 label sets, each still producing 14 series, so 67,200,000. The 4,800,000 option is the label-set count, which is the number you get if you forget that a histogram costs 14 series per label set.

**Quiz:** Which single change cuts the series count the most for a histogram with 11 finite buckets and 24,000 label sets?
A. Halving the number of buckets
B. Replacing the histogram with a summary exposing three quantiles
C. Dropping the instance label, 50 values, by aggregating before storage
D. Shortening the metric name

*Answer:* C. Dropping the instance label, 50 values, by aggregating before storage. Dropping a 50-value label divides the series count by 50. Halving the buckets takes 14 series per label set down to 8, under a factor of 2, and destroys the resolution you need for percentiles. A three-quantile summary is 5 series per label set rather than 14, a factor of under 3, and it costs you the ability to aggregate at all. The metric name has no effect on series count.

## Lesson 6: Traces: spans, context propagation, and what sampling throws away

The OpenTelemetry specification's definition is one sentence: a Span represents a single operation within a trace. A span carries a name, an immutable span context, a parent (a span, a span context, or none), a kind (whether it is the client or server side of a call, a message producer or consumer, or an internal step), start and end timestamps, attributes, links, timestamped events and a status.

The spec is equally terse about the whole: spans can be nested to form a trace tree. Each trace has exactly one root span when it is complete, every other span has exactly one parent, and all spans in a trace share one trace id. That parent pointer is the entire reason traces can answer causal questions that metrics cannot.

What must cross a process boundary is the **span context**: a 16-byte trace id with at least one non-zero byte, an 8-byte span id with at least one non-zero byte, trace flags (including the sampled bit), a trace state (extra vendor-specific key-value pairs), and a flag saying whether this context arrived from a remote parent. Nothing else needs to travel.

Dapper is Google's production tracing system, described in a 2010 paper. Dapper built on earlier tracers such as Pinpoint, Magpie and X-Trace, and this is its model: it used probabilistically unique 64-bit integers for its span and trace ids and recorded a human-readable span name, a span id and a parent id for every unit of work.

**Animation: One checkout trace, five spans**
1. The root span. The gateway saw this request take 1300 ms, against a normal 180 ms. That is as much as the latency metric from lesson 1 told you.
2. The gateway's child span: checkout was busy for 1280 of the 1300 ms. The 20 ms difference is the gateway's own work plus two network hops.
3. Checkout's two children, in sequence: a 42 ms inventory call, then a 1210 ms payments call. The question has narrowed from six components to one.
4. Payments' child: one 900 ms query on the orders database, 69 percent of the user-visible 1300 ms. The other 310 ms inside payments is its own work plus waiting for a pooled connection.
5. Simplified: a real trace of this request would also show the pool wait as its own span, any retry, and client and server timestamps from different clocks, which is why span boundaries are bounded rather than exact.

Dapper's insight about these diagrams is worth repeating: a span can contain information from more than one host. Every RPC span records annotations from both the client and the server process, which makes two-host spans the most common kind. Because the two timestamps come from different clocks, Dapper's analysis tools used the fact that a client always sends before the server receives to put a lower and an upper bound on the server-side timestamps rather than trusting them outright.

**Predict:** Another checkout trace: checkout calls inventory (300 ms) and pricing (450 ms) in parallel, then payments (500 ms) once both return. Roughly how long does checkout take, and how much faster does it get if inventory drops to 100 ms?

*Answer:* The parallel pair ends when the slower call ends, at 450 ms; payments then adds 500 ms, so checkout takes about **950 ms** plus its own work. The child spans sum to 1250 ms, so adding span durations misreads a fan-out.

Speeding inventory up to 100 ms buys **nothing**: pricing still holds the parallel stage open. The chain that sets the end time, pricing then payments, is the **critical path**; only work on it helps. To find it, walk back from the parent's end: the last child to finish is on it, then the last to finish before that one started, and so on ([CRISP](https://www.usenix.org/conference/atc22/presentation/zhang-zhizhou), Uber, 2022). Clock skew can misorder end times.

Not every cause fits a single parent pointer. A consumer that pulls 50 messages from a queue and processes them as one batch was caused by 50 producer spans, possibly in 50 traces. OpenTelemetry handles this with **span links**: a span may record links to other span contexts, in the same trace or a different one, each with optional attributes. The traces concepts page gives the asynchronous case: an operation queued during one trace and run later in its own trace, linked back to the first.

The tracing API asks for links at span creation where possible, because head sampling decisions can only consider information present when the span starts.

How does the child process learn its parent? Through a **propagator**: an object that reads and writes context data to and from the messages applications exchange. It has two operations. `Inject` writes the current context into a carrier, such as an outgoing HTTP request's headers. `Extract` reads an incoming carrier and returns a new context. The spec's only defined propagator type is `TextMapPropagator`, which moves string key-value pairs.

The standard wire format is the `traceparent` header from the Trace Context specification of the W3C, the World Wide Web Consortium that standardizes the web. It has four dash-separated fields, with the trace id as 32 lowercase hex characters, the parent span id as 16, and two hex characters of flags whose least significant bit, `0x01`, is the sampled flag.

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             |  |                                |                |
             |  |                                |                flags: sampled = 0x01
             |  |                                parent span id: 16 hex (8 bytes)
             |  trace id: 32 hex (16 bytes)
             version: 00
```
*The traceparent example from the W3C specification, with the fields named. The parent-id field is the caller's span id, which becomes this span's parent.*

**Animation: traceparent crossing three processes**
1. The gateway starts the root span and injects traceparent into the outgoing request. Ids are abbreviated here; a real trace id is 32 hex characters and a real span id 16.
2. Checkout extracts the context, sees a remote parent, and creates its own span with a fresh span id. The trace id it received is never changed.
3. Checkout injects again on the way out. The trace id is identical, the parent id is now checkout's own span id, and the sampled bit is still 01, so payments records too.
4. The same request with the sampled bit at 00. Under the default ParentBased sampler both downstream services drop their spans, so a trace is kept or dropped as a whole, never half of it.

That last scene is the sampling mechanism. An OpenTelemetry `Sampler` is asked, just before a span is created, for a decision given the parent context, the trace id, the span name, the span kind, the initial attributes and the links. It returns one of three decisions:

- `DROP`: not recorded, events and attributes discarded.
- `RECORD_ONLY`: recorded locally, but the sampled flag must not be set.
- `RECORD_AND_SAMPLE`: recorded, and the sampled flag is set.

The built-in samplers include `AlwaysOn`, `AlwaysOff`, a trace-id ratio sampler, and `ParentBased`, a decorator that chooses a sampler based on whether a parent exists and whether it was remote. The spec's default is `ParentBased(root=AlwaysOn)`, and it requires the ratio decision to be a deterministic function of the trace id so that every service in a trace reaches the same answer.

Deciding once, as the root span starts, and carrying the decision downstream in the sampled bit is called head sampling, because it happens at the head of the trace. Tail sampling, which decides at the end, comes after the next figure.

**Predict:** Head sampling is on at 1 in 1024, Dapper's original rate. A bug affects 20 requests out of a million. What is the chance that at least one of those 20 requests left you a trace?

*Answer:* Each request is kept independently with probability 1/1024, so each of the 20 is missed with probability 1 minus 1/1024, and all 20 are missed with probability that number raised to the 20th power. One minus that is the chance of catching at least one: $1 - (1 - 1/1024)^{20} = 0.0194$, that is **1.9 percent**.

At 1 in 100 it is 18.2 percent. At 1 in 10 it is 87.8 percent. Even at 1 in 1024 with a thousand affected requests out of a million, the chance is only 62.4 percent.

Head sampling is a lottery you enter before you know what the request will do, so rare events are exactly the ones it loses. That asymmetry is the whole argument for tail sampling.

$$
P(\text{at least one trace}) = 1 - (1-p)^{n} = 1 - \left(1 - \tfrac{1}{1024}\right)^{20} \approx 0.019
$$
*n is the number of affected requests and p the head sampling probability. For small p, (1 minus p) to the n is close to e to the minus n times p, so the probability is driven by the product n times p: halving the sampling rate on a rare bug is close to halving your chance of seeing it at all.*

**Animation: Chance a head sampler catches at least one bad request**
1. At 1 in 1024 you need roughly 700 affected requests before the odds are even. A bug that hits 20 users is invisible.
2. At 1 in 100 the curve shifts left by a factor of 10: about 70 affected requests for even odds, and 18 percent at 20 requests.
3. At 1 in 10 you catch a 20-request bug 88 percent of the time, but you are now storing a tenth of all spans, which is the cost side of the trade.

**Head sampling** decides as early as possible without inspecting the whole trace. It is cheap and easy to reason about, and its documented weakness is that it cannot base a decision on data from across the entire trace, so it cannot guarantee that traces containing an error are kept.

**Tail sampling** decides after the spans are complete, considering all or most of the spans in the trace. That buys you rules like "keep every trace with an error", "keep every trace over 1 s", and "sample the chatty health-check route at 1 in 10,000". The OpenTelemetry docs call it almost always necessary for large systems that must sample, and are equally clear about the cost: it needs stateful components, usually OpenTelemetry Collectors, that buffer large amounts of data, possibly dozens or hundreds of nodes, which must themselves be monitored and may have to fall back to simpler sampling under load. A common production shape is head sampling first, to protect the pipeline, then tail sampling before export.

Is tracing cheap enough to leave on? Dapper measured it. Root span creation and destruction averaged 204 nanoseconds, non-root spans 176 nanoseconds, and annotating a sampled span 40 nanoseconds, on a 2.2 GHz server. Each stored span averaged 426 bytes, and collection accounted for under 0.01 percent of network traffic, with the collector daemon never above 0.3 percent of one core.

And yet the sampling rate mattered: on a web search cluster, tracing every request cost 16.3 percent average latency, 1 in 16 cost 2.12 percent, and 1 in 1024 cost minus 0.20 percent, which is inside the stated 2.5 percent experimental error. Their conclusion was that trace sampling is indeed necessary to avoid noticeable latency degradation. The expensive part was never the span object; it was writing them all down.

> **key:** A trace is kept or dropped as a whole, and the decision is made by whoever starts it. Head sampling trades away rare events; tail sampling buys them back with buffering and stateful collectors. Never read a trace count as a request count.

**Quiz:** Head sampling at 1 in 100 is configured. An incident affects 5 requests. What is the chance you have a trace for at least one of them?
A. About 1 percent
B. About 50 percent
C. 100 percent, because the trace-id hash is deterministic
D. About 5 percent

*Answer:* D. About 5 percent. $1 - 0.99^5 = 0.049$, about 5 percent. Determinism means every service in one trace agrees on the decision; it does not mean the decision favours the requests you later care about. For five affected requests you need tail sampling, or an always-on rule for errors.

**Quiz:** Which setup is the only one that can keep a complete trace for every request that returned a 500?
A. Tail sampling in the collector, which buffers a trace's spans and decides once they are complete
B. Head sampling at 1 in 10 plus a longer retention period
C. A trace-id ratio sampler at 0.01, since its decision is deterministic
D. Setting the sampled bit at the gateway only when the gateway sees an error

*Answer:* A. Tail sampling in the collector, which buffers a trace's spans and decides once they are complete. Only a decision made after the spans exist can condition on the error. Longer retention keeps dropped spans dropped. A deterministic ratio sampler is still a ratio. The last option fails because the gateway must inject traceparent before the request runs, so at decision time the error has not happened yet, and the downstream spans would already have been dropped.

## Lesson 7: The OpenTelemetry pipeline: instrument, collect, sample, correlate

Picture the 03:12 page again, but from the data's side. The checkout process must produce a latency histogram, a span for each request, and a log line for the slow ones; something must carry all three off the host; something must decide which traces to keep; and the dashboard click must land on the right trace. Each of those steps is a component you deploy, size and can get wrong.

This lesson builds that path. Its parts are the **SDK** inside the process, the **Collector** that receives, processes and exports telemetry, a **tail-sampling** tier, and the **correlation** fields (exemplars, trace ids in logs) that tie the signals back together.

Instrumentation comes in two kinds, per the OpenTelemetry docs. **Zero-code** instrumentation hooks the libraries you already use (HTTP servers and clients, database drivers) and shows what happens at the edges of your application. **Code-based** instrumentation calls the API yourself, for example a span around "reserve stock". You can use both at once.

Two conventions make the output usable. **Semantic conventions** fix attribute names and meanings: an HTTP server span carries `http.route`, which the spec defines as the matched route template, required to be low-cardinality, such as `/users/:userID`. That is the route-template rule from the cardinality lesson, now standardized. **Resource attributes** describe the process emitting the telemetry; `service.name` is one the SDK must always provide, and every signal from that process carries it.

The SDK exports over **OTLP**, the OpenTelemetry protocol, usually to a Collector. A Collector is built from components joined into **pipelines**: **receivers** take data in, **processors** transform, batch, filter or sample it, **exporters** send it on, and **connectors** join two pipelines by acting as the exporter of one and the receiver of the next, for example turning spans into metrics.

The docs describe two main deployment patterns. In the **agent** pattern a Collector runs next to the application, as a sidecar or one per host. In the **gateway** pattern applications or agents send to a central pool of Collectors behind one OTLP endpoint. Large setups chain them: agents on every host, then a gateway tier.

**Animation: Agents, a routing tier and a tail-sampling tier**
1. Two services, each sending OTLP to an agent on its own host. A request that crosses both produces spans on two hosts, which is exactly what makes tail sampling hard.
2. An error trace: checkout's spans and payments' spans arrive at the routing tier separately. It hashes the trace id, so both halves go to tail sampler 1, which buffers them.
3. After decision_wait (the buffering time, 30 s by default) the sampler sees the whole trace, finds an ERROR status on the payments span, and keeps it. Only now does the trace reach storage.
4. A fast, successful trace hashes to tail sampler 2. No policy matches except a 1 percent probabilistic one, which it loses, so all of its spans are dropped together.
5. Meanwhile every span, kept or dropped, was counted before sampling: the agents turn spans into request, error and duration metrics, so rates stay exact.
6. Replace the routing tier with a round-robin load balancer and one trace splits: sampler 1 sees only the fast checkout half and drops it, sampler 2 keeps an orphaned payments half.

The tail-sampling processor's README states the rule the figure turns on: all spans for a given trace must be received by the same Collector instance. Its recommended shape is two layers, one running the [load-balancing exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/loadbalancingexporter/README.md), which routes traces by trace id by default using consistent hashing over the list of backends, and one running the tail sampler.

The sampler holds each trace in memory until `decision_wait` (default 30 s) has passed, then evaluates its policies, such as `status_code`, `latency` (trace duration from the earliest start to the latest end) and `probabilistic`. `num_traces` (default 50,000) caps how many traces it keeps; when the cap is reached the oldest are evicted unless `block_on_overflow` is set, and the FAQ names the symptom, a rising `sampling_trace_dropped_too_early` metric.

```
processors:
  tail_sampling:
    decision_wait: 30s
    num_traces: 200000          # sized below, not the 50,000 default
    policies:
      - name: keep-errors
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: keep-slow
        type: latency
        latency: {threshold_ms: 1000}
      - name: sample-the-rest
        type: probabilistic
        probabilistic: {sampling_percentage: 1}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling]
      exporters: [otlp]
```
*A fragment of Collector configuration for the sampling tier: keep every error, every trace over 1 s, and 1 percent of the rest. Field names from the processor README.*

Size it before you deploy it. Suppose the tier receives 100,000 spans per second, traces average 20 spans, and `decision_wait` is 30 s. Then 5,000 new traces arrive per second and each stays buffered for 30 s, so about **150,000 traces** are pending at any moment, three times the default `num_traces`. With the default, traces would be evicted before their decision.

Memory follows the same arithmetic. At an assumed 500 bytes per buffered span (Dapper reported 426 bytes per stored span; measure your own), 100,000 x 30 x 500 bytes is **1.5 GB** of span data across the tier before any overhead, which is why the docs warn that tail sampling may need dozens or hundreds of Collector nodes.

$$
\begin{gathered}\text{traces pending} = \frac{\text{spans/s}}{\text{spans per trace}}\times\text{decision\_wait} \\ \text{buffer bytes} \approx \text{spans/s}\times\text{decision\_wait}\times\text{bytes per span}\end{gathered}
$$
*With 100,000 spans/s, 20 spans per trace and a 30 s wait: 150,000 traces pending and, at 500 bytes per span, 1.5 GB. Both scale linearly with decision_wait.*

**Animation: Tail-sampler buffer against decision_wait**
1. 100,000 spans/s at an assumed 500 bytes each. Halving decision_wait halves the buffer; doubling it doubles the buffer.
2. The catch: a span that arrives after its trace was decided has no buffered trace to join, unless a decision cache remembers the verdict. A wait shorter than your slowest traces splits exactly the traces you most wanted.

Sampling must not cost you exact rates. Lesson 1 warned that a trace count is not a request count, and after tail sampling it is not even a fixed fraction, since errors are kept at 100 percent and the rest at 1 percent. Two fixes: keep request metrics from the SDK or a metrics library as their own signal, or compute them from spans *before* the sampler, which works only if nothing upstream (such as head sampling in the SDK) already dropped spans. The Collector's [span metrics connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/connector/spanmetricsconnector/README.md) does the second: it aggregates request, error and duration (RED) metrics from every span it sees, by service, span name, kind and status. Placing it where the routing tier spreads one service over many Collectors can collide labels, which the load-balancing exporter's README discusses.

Now the bridge from a metric to a trace. An **exemplar** is, in the OpenMetrics spec (a standard exposition format that grew out of the Prometheus text format), a reference to data outside the metric set, made of a label set (typically one trace id), a value, and an optional timestamp. Histogram buckets may carry one, and a bucket must not have more than one; the combined label names and values are capped at 128 characters.

In the text format the exemplar follows the bucket's value after a `#`. Prometheus keeps scraped exemplars in a fixed-size in-memory circular buffer once exemplar storage is enabled; its [feature flag docs](https://prometheus.io/docs/prometheus/latest/feature_flags/) estimate about 100 bytes for an exemplar holding only a trace id.

The lab below wires all three signals together in one small process, with nothing sent over the network.

```
import json, random, sys
from prometheus_client import CollectorRegistry, Histogram
from prometheus_client.openmetrics.exposition import generate_latest
from opentelemetry.trace import SpanKind
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import (SimpleSpanProcessor,
                                            ConsoleSpanExporter)

tp = TracerProvider(resource=Resource.create({"service.name": "checkout"}))
tp.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter(  # local file
    out=open("spans.jsonl", "w"), formatter=lambda s: s.to_json(indent=None) + "\n")))
tracer = tp.get_tracer("lab")
reg = CollectorRegistry()
lat = Histogram("http_request_duration_seconds", "Checkout latency", ["route"],
                registry=reg, buckets=[0.05, 0.1, 0.3, 0.9, 2.5])

rng = random.Random(7)  # never reseed the global generator OTel uses for ids
for i in range(200):
    d = 1.2 if i % 50 == 49 else rng.lognormvariate(-2.8, 0.6)
    with tracer.start_as_current_span("POST /checkout", kind=SpanKind.SERVER) as span:
        span.set_attribute("http.route", "/checkout")
        c = span.get_span_context()
        tid, sid = f"{c.trace_id:032x}", f"{c.span_id:016x}"
        lat.labels("/checkout").observe(d, {"trace_id": tid})
        if d > 0.9:
            print(json.dumps({"msg": "slow checkout", "duration_s": d,
                              "trace_id": tid, "span_id": sid}))
sys.stdout.write(generate_latest(reg).decode())
```
*The lab: prometheus_client 0.26 and the OpenTelemetry Python SDK 1.45 in a local venv. Spans go to a local file; the histogram is printed in the OpenMetrics format, the only one that renders exemplars.*

```
# (first three of four log lines omitted)
{"msg": "slow checkout", "duration_s": 1.2, "trace_id": "3fc78d7a5cc2db59cbd76ea4bace84f6", "span_id": "636d04e8be0881f5"}
# HELP http_request_duration_seconds Checkout latency
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.05",route="/checkout"} 85.0 # {trace_id="515a31c874c63b8829cef488be5a6da2"} 0.02802053465118815 1795970189.1253288
http_request_duration_seconds_bucket{le="0.1",route="/checkout"} 159.0 # {trace_id="b64e9d89861d7103a179288aab21bfd8"} 0.05663407609912408 1795970189.12529
http_request_duration_seconds_bucket{le="0.3",route="/checkout"} 195.0 # {trace_id="56afcc0c9b3e4b3317a28482fea95c5a"} 0.11894945079291282 1795970189.125348
http_request_duration_seconds_bucket{le="0.9",route="/checkout"} 196.0 # {trace_id="d8b953fd5338e99f33b00d3999ad37e9"} 0.32009679201550967 1795970189.1235719
http_request_duration_seconds_bucket{le="2.5",route="/checkout"} 200.0 # {trace_id="3fc78d7a5cc2db59cbd76ea4bace84f6"} 1.2 1795970189.125368
http_request_duration_seconds_bucket{le="+Inf",route="/checkout"} 200.0
http_request_duration_seconds_count{route="/checkout"} 200.0
http_request_duration_seconds_sum{route="/checkout"} 18.430273433071765
http_request_duration_seconds_created{route="/checkout"} 1.795970189120945e+09
# EOF
```
*Real output of one run, first three log lines left out for space (timestamps are the run's own). Each bucket carries the trace id of the last request that fell in its own range; the four slow requests produced four log lines.*

Follow one request through the output. The `le="2.5"` bucket's exemplar names trace `3fc78d7a...` with value 1.2 s. The last log line carries the same `trace_id`, and `spans.jsonl` holds a span with that trace id and span id `636d04e8...`, the same span id the log printed. (The lab only simulates the 1.2 s, so that span lasts microseconds; in a real service both come from one timer.) That is the full chain: a panel shows the slow bucket, the exemplar names a trace, the trace store returns its spans, and a log search on `trace_id` returns what the code said at that moment. OpenTelemetry's log data model has `TraceId` and `SpanId` fields for exactly this.

On the server side the learner's queries would be `rate()` of the counters, `histogram_quantile(0.99, ...)` over the buckets, and the `le="0.3"` ratio from lesson 3; here 195 of 200 requests finished within 300 ms and 196 within 900 ms.

> **warn:** A bug the lab hit on its first run: it called `random.seed(7)` to make latencies repeatable, and every rerun produced identical trace ids. The Python SDK's default id generator draws from the global `random` module (`random.getrandbits`), so seeding it seeds your trace ids. Use a private `random.Random(7)` for test data.

One more signal is arriving. OpenTelemetry lists **profiles**, samples of where code spends CPU or memory, as alpha, and its docs describe them as emerging as a fourth signal alongside logs, metrics and traces; a profile sample can carry the trace id of the request it belongs to. Profiling itself is covered in the perf and flame graphs course, which is optional here.

> **key:** A tail sampler can only judge traces it sees whole, so all spans of a trace must reach one Collector: route by trace id first, sample second. Count requests before sampling, size the buffer as spans per second times decision_wait, and carry trace ids into exemplars and logs so every signal leads back to one request.

**Quiz:** Two tail-sampling Collectors sit behind a round-robin load balancer, each with the policy "keep every trace containing an error". Spans from checkout and payments arrive separately. What goes wrong?
A. Nothing: each Collector applies the same policy, so the outcome is the same
B. Both Collectors keep every trace, doubling storage
C. Spans of one trace are split between Collectors, so one may drop its half while the other keeps a half with the error
D. The load balancer rejects OTLP traffic it cannot parse

*Answer:* C. Spans of one trace are split between Collectors, so one may drop its half while the other keeps a half with the error. Each Collector decides on the spans it holds. If the error span went to one and the rest to the other, the policy sees half a trace in each place: one half is dropped as error-free, the other is kept without its parent. The README's fix is a first tier that routes by trace id with the load-balancing exporter.

**Quiz:** Why compute request, error and duration metrics from spans before the tail sampler rather than after it?
A. Before the sampler every span is still present, so counts are exact; after it, errors are kept at 100 percent and the rest at 1 percent, so counts are biased
B. Metrics computed after sampling have higher cardinality
C. The span metrics connector can only be placed first in a pipeline
D. After sampling, durations are rounded to the decision_wait

*Answer:* A. Before the sampler every span is still present, so counts are exact; after it, errors are kept at 100 percent and the rest at 1 percent, so counts are biased. Tail sampling keeps traces with different probabilities by design, so any count taken afterwards over-represents errors and slow requests. Counting first, or keeping a separate metrics signal from the SDK, gives exact rates as long as no head sampling ran upstream; the kept traces are then for explaining, not counting.

## Lesson 8: Choosing SLIs and SLOs, and what the error budget is for

Everything so far has been about measurement. This lesson and the next are about deciding what counts as broken, which is the only way to get an alert that is worth waking someone for.

The SRE workbook (The Site Reliability Workbook, Google's companion to the SRE book) defines a **service level indicator** (SLI) as an indicator of the level of service you are providing, and recommends expressing it as a ratio: the number of good events divided by the total number of events. A **service level objective**, or SLO, sets a target level of reliability for that indicator. The **error budget** is the rest: the SLO is a target percentage and the error budget is 100 percent minus the SLO.

$$
\mathrm{SLI} = \frac{\text{good events}}{\text{total events}}, \qquad \text{error budget} = 1 - \mathrm{SLO}
$$
*A ratio SLI has a useful property: it is a counter divided by a counter, so it aggregates across instances and windows, unlike the quantiles of the previous lessons.*

Start from a sentence a user would say: "checkout works, and it is quick". The workbook splits that into two parts. The **SLI specification** is the outcome that matters to users, independent of how it is measured: the ratio of checkout requests that succeed. The **SLI implementation** is that specification plus a way to measure it, and one specification can have several implementations that differ in *quality* (how accurately they capture what a user experiences), *coverage* (how many users they see) and cost.

The workbook's candidate sources are application server logs, load balancer monitoring, black-box monitoring (synthetic probes) and client-side instrumentation. Its advice for a first SLI is to choose whatever needs the least engineering work, then move the measurement closer to the user as you learn.

**Animation: Where an SLI can be measured, and what each point misses**
1. One request path, four places to count good and total events. The closer to the user, the more of the real experience the count includes.
2. Server metrics and logs: cheap and already there, but blind to any request that failed before reaching the server, and to time spent outside it.
3. Load balancer metrics: the workbook's example choice, closer to the user. Its own SLO document lists the caveat: requests that never reach the load balancer are not measured.
4. Client-side instrumentation sees what users see, including slow page scripts that no server metric reports (the SRE book's example), at the cost of noisier, harder-to-collect data.
5. A synthetic probe sends known requests on a schedule. It works with no users at all, which helps low-traffic services, but covers only the few request types you scripted.

Then define the events. A **total** event is every request the SLI counts; a **good** event is one that met the objective. Decide explicitly which requests are valid at all, and write the decision down. The workbook's example SLO document does exactly this: availability counts any HTTP status other than 500 to 599 as success, and its "Clarifications and Caveats" section records that only 5xx are errors and that requests which never reached the load balancer are missed.

Latency gets the same good-over-total shape. The workbook's latency SLIs are *the proportion of requests faster than a threshold*, and it recommends several grades for one SLI, for example 90 percent within 100 ms and 99 percent within 400 ms, so that both the typical request and the tail are defended.

Make it concrete with the checkout service from lesson 1. Two SLOs, both ratios over a rolling 30-day window:

- availability: 99.9 percent of requests return a non-5xx status, where 5xx means an HTTP status from 500 to 599, a server-side error;
- latency: 99 percent of requests complete within 900 ms, which is answerable only because there is a histogram bucket at `le="0.9"`.

At 2,000 requests per second, 30 days is 5,184,000,000 requests (2,000 times 86,400 seconds a day times 30), so the availability budget is 5,184,000 failed requests. Read as time instead, 30 days is 43,200 minutes and 0.1 percent of that is **43.2 minutes** of total unavailability per month.

Why a threshold ratio and not "p99 under 900 ms"? Because the ratio is two counters. `le="0.9"` bucket over `_count` adds across instances, regions and minutes, so a 30-day SLI is just the 30-day sums, and its complement is exactly the latency error budget. A percentile does none of that: lesson 2 showed that quantiles from different sets do not combine, so a p99 per region or per 5 minutes cannot be rolled up into a monthly number, and "how much budget is left" has no answer.

The workbook adds a caveat in the same direction: counting slow requests directly is better than approximating them from a histogram, which is why the bucket boundary must sit exactly on the threshold. With a native exponential histogram, use custom buckets at 0.9 or accept that `histogram_fraction` interpolates.

```
# availability, last 30 days: non-5xx over all requests
1 - sum(increase(http_requests_total{route="/checkout", status=~"5.."}[30d]))
  / sum(increase(http_requests_total{route="/checkout"}[30d]))

# latency, last 30 days: requests within 900 ms over all requests
sum(increase(http_request_duration_seconds_bucket{route="/checkout", le="0.9"}[30d]))
  / sum(increase(http_request_duration_seconds_count{route="/checkout"}[30d]))

# cheaper: a recording rule stores the per-minute counts as one small
# series each; the 30-day ratio is then a ratio of sums, never an
# average of per-window ratios
- record: checkout:fast_requests:increase1m
  expr: sum(increase(http_request_duration_seconds_bucket{route="/checkout", le="0.9"}[1m]))
- record: checkout:requests:increase1m
  expr: sum(increase(http_request_duration_seconds_count{route="/checkout"}[1m]))

sum_over_time(checkout:fast_requests:increase1m[30d])
  / sum_over_time(checkout:requests:increase1m[30d])
```
*The two checkout SLIs in PromQL. Syntax from the PromQL functions docs. A 30-day range reads every raw sample in the window on each evaluation, which is why the workbook notes long windows are expensive and why teams precompute.*

**Predict:** The SLO says "p99 under 300 ms". Region us served 9,000 requests with 60 over 300 ms; region eu served 1,000 with 30 over 300 ms. us reports p99 under 300 ms, eu over. Did the service as a whole meet its SLO, and could you tell from the two p99 values alone?

*Answer:* From the two p99 values alone: no. One passes, one fails, and there is no arithmetic that turns two percentiles into the pooled one.

From the counts: 60 + 30 = 90 slow requests out of 10,000, that is **0.9 percent**, so at least 99 percent finished within 300 ms and the service met it. As a ratio SLI, "99 percent within 300 ms", the same counts give 99.1 percent directly, and they keep adding for the next hour, day and month. Writing the SLO as a ratio is what lets the error budget exist at all.

Choosing the target is a product decision as much as a technical one. The workbook is blunt that 100 percent is the wrong target: every extra nine costs more while users notice less, and a service that may never fail can never change. The SRE book adds: have as few SLOs as you can defend.

They differ in emphasis on where to start. The workbook starts from measurement: its example SLO document set availability from four weeks of data rounded down to the nearest 1 percent, and latency thresholds rounded up to the nearest 50 ms. The SRE book warns against adopting current performance without reflection, which can lock you into heroics. Do both: measure, then ask whether users would be happy at that level, and get the product owner, developers and on-call team to agree.

Dependencies set a ceiling. If checkout needs three services in series, each must work for the request to work:

$$
0.999^3 = 0.99700 \;(99.70\%), \qquad 0.9995^3 = 0.99850 \;(99.85\%)
$$
*With independent failures, three serial 99.9 percent dependencies leave the caller about 99.7 percent; failures that never overlap give 1 - 3 x 0.001, also 99.7 percent. Only failures that coincide do better, so plan for the product.*

The window is part of the objective. A **rolling** window (the last 30 days, recomputed continuously) matches user memory: an outage on the last day of a month is not forgotten on the first day of the next, and the budget never refills all at once. A **calendar** window (this month, this quarter) matches planning, but mid-period you cannot know how many requests are still to come. The workbook recommends a four-week rolling window, because a whole number of weeks always contains the same number of weekends; this course keeps 30 days for round numbers.

Finally the budget needs teeth: an **error budget policy**, a written agreement on what happens when it runs out. The workbook's example policy: if the service has exceeded its budget for the preceding four weeks, halt all changes and releases other than P0 issues (the highest-priority bugs) or security fixes until it is back within SLO; if a single incident consumes more than 20 percent of the budget, the team must hold a postmortem with at least one P0 action item; disagreements go to the CTO.

**Animation: Checkout's 30-day availability budget, one synthetic month**
1. 2,000 requests/s, 99.9 percent SLO, budget 5,184,000 failed requests. A steady 0.03 percent error ratio is burn rate 0.3, which by itself spends 1 percent of the budget per day.
2. Day 9: 2 percent errors for 45 minutes costs 2.08 percent. Day 21: a 25-minute full outage costs 57.9 percent in one go, above the policy's 20 percent line, so a postmortem with a P0 action item is now mandatory.
3. Without more trouble the month would end with 10 percent left. Now add a slow drift from day 24: 0.3 percent errors, burn rate 3, ten times baseline. No single minute of it looks like an incident.
4. The budget runs out at day 25.6 (computed per minute by script), and the policy freezes releases. Slide the drift's burn rate: at 1.5 it still runs out in the window, at 0.3 it never does.

> **key:** An SLI is good events over total events, measured as close to the user as you can afford. Write latency SLIs as threshold ratios backed by a bucket boundary at the threshold, so they add across instances and time. Set targets from measurement, dependencies and user expectations, never 100 percent, and agree in writing what a spent budget changes.

> **warn:** A common misconception: "our server metrics show 99.99 percent, so users see 99.99 percent". The server cannot count requests that failed before reaching it: DNS, network, load balancer rejections, a broken client release. Every SLI implementation has a blind spot; name it in the SLO document.

**Quiz:** An SLO reads "p99 latency under 300 ms in every 5-minute window". The service runs in three regions. What is the main problem, and what replaces it?
A. Nothing: average the three regional p99 values each window
B. Per-window percentiles from different regions cannot be combined or summed into a monthly budget; use the ratio of requests within 300 ms, which is two counters
C. 5-minute windows are too short; use 1-hour percentiles instead
D. p99 is too strict; use p50

*Answer:* B. Per-window percentiles from different regions cannot be combined or summed into a monthly budget; use the ratio of requests within 300 ms, which is two counters. Quantiles do not aggregate across regions or windows, so neither a service-wide number nor a remaining budget exists. The fraction of requests within 300 ms is good over total, adds everywhere, and its complement is the latency error budget. Longer windows or a different percentile keep the same flaw.

**Quiz:** Checkout depends in series on three services, each with a 99.95 percent availability SLO. Product wants checkout at 99.9 percent. Is that defensible?
A. Yes: 99.95 percent is above 99.9 percent, so each dependency is good enough
B. Yes, as long as checkout itself never fails
C. Only if the three SLOs are measured over the same window
D. No: 0.9995 cubed is about 99.85 percent, below 99.9, and non-overlapping failures give the same; it needs redundancy, fewer critical dependencies, or a lower target

*Answer:* D. No: 0.9995 cubed is about 99.85 percent, below 99.9, and non-overlapping failures give the same; it needs redundancy, fewer critical dependencies, or a lower target. Every critical dependency must succeed for checkout to succeed, so the availabilities multiply: 0.9995^3 = 0.9985. If the failures never overlap it is 1 - 3 x 0.0005, also 0.9985; only coinciding failures would do better, and nothing guarantees that. Matching windows changes nothing about the product.

**Quiz:** During an incident the load balancer rejected 5 percent of connections, yet the checkout SLI measured from server-side metrics stayed at 99.99 percent. Why?
A. The server never saw the rejected requests, so they appear in neither its good nor its total counts
B. Server metrics are sampled, so they miss rare events
C. The SLI uses a rolling window, which smooths short incidents
D. Rejected connections are 4xx, which count as success

*Answer:* A. The server never saw the rejected requests, so they appear in neither its good nor its total counts. An SLI can only count events its measurement point observes. Requests dropped upstream of the server vanish from both numerator and denominator. That is the workbook's reason to prefer load balancer or client-side measurement and to list the blind spot in the SLO document. Metrics are not sampled; a window cannot hide 5 percent of requests.

## Lesson 9: Burn-rate alerts, detection time, and the 03:00 dashboard

The previous lesson set two checkout SLOs over a rolling 30 days: 99.9 percent of requests succeed, and 99 percent finish within 900 ms. The availability budget is 43.2 minutes of total outage a month. Now the number that makes alerting work. **Burn rate** is, in the workbook's words, how fast, relative to the SLO, the service consumes the error budget. Burn rate 1 means you will spend exactly the whole budget in exactly the window. Burn rate 10 means you will spend it in a tenth of the window.

Two lines of arithmetic follow from the definition, and they are all you need.

$$
\text{burn rate} = \frac{\text{observed error ratio}}{1 - \mathrm{SLO}}, \qquad \text{budget spent} = \text{burn rate}\times\frac{\text{window}}{\text{SLO period}}
$$
*For a 99.9 percent SLO over 30 days: an error ratio of 1 percent is a burn rate of 10, and sustaining it for one hour spends 10 x 1/720 = 1.39 percent of the month's budget.*

**Animation: How long the budget lasts at a given burn rate**
1. A 30-day window. Burn rate 1 lasts 720 hours, burn rate 2 lasts 15 days, burn rate 10 lasts 3 days, and a full outage at a 99.9 percent SLO is burn rate 1000, which empties the budget in 43 minutes.
2. Shorten the window to 7 days and every burn rate becomes more urgent: the same burn rate 10 now exhausts the budget in 16.8 hours. The window is part of the SLO, not a reporting detail.

The point of the burn rate is that it converts "is this bad" into a number with a deadline, and it does so independently of traffic. A 2 percent error ratio is a burn rate of 20 whether you serve 20 requests per second or 20,000.

**Animation: Four incidents, by burn rate and by budget spent**
1. Burn rate, against a 99.9 percent SLO. The 30-minute incident looks by far the worst: burn rate 20, twenty times the sustainable pace.
2. Percent of the 30-day budget actually spent. The burn-rate ranking inverts: the brief spike cost 1.39 percent, while the mild 12-hour drift cost 2.5 percent and the 4-hour one 2.78 percent.
3. Same thing in minutes of the 43.2-minute monthly budget. Both views matter: burn rate tells you how fast, budget spent tells you how much is left.

That inversion is why a single threshold alert cannot work. Page on "error ratio above 1 percent" and you wake someone for a 10-second blip that cost 0.004 percent of the budget, while a quiet 0.15 percent drift eats the month unnoticed.

The workbook judges any alerting rule on four properties. **Precision** is the share of alerts that were significant events (100 percent if every alert mattered). **Recall** is the share of significant events that raised an alert. **Detection time** is how long a problem runs before the alert fires, and **reset time** is how long it keeps firing after the problem is fixed. Each simple rule fails at least one of them.

The workbook walks six rules, for a 99.9 percent SLO over 30 days:

1. Error ratio over 10 minutes at or above 0.1 percent: a full outage is detected in 0.6 s, but precision is poor; a 0.1 percent blip for 10 minutes alerts while spending 0.02 percent of the budget, up to 144 alerts a day.
2. The same over 36 hours: detects a full outage in 2 min 10 s, but keeps firing for 36 hours after it ends.
3. A 1-minute ratio with `for: 1h`: a full outage alerts after an hour, like a 0.2 percent one, having spent 140 percent of the budget; a ratio that dips below the line resets the timer.
4. Burn rate 36 over 1 hour (5 percent of the budget): good precision and detection, but a 35x burn never fires and still empties the budget in 20.5 hours.
5. Several burn rates, a page at 14.4x over 1 hour and 6x over 6 hours, a ticket at 1x over 3 days: good recall, long reset.
6. Add a short window to each, which fixes the reset.

**Predict:** The workbook gives the time for a burn-rate rule to fire as (1 - SLO) / error ratio x window x burn rate. For the 14.4x, 1-hour page rule at a 99.9 percent SLO, when does it fire for a 100 percent outage, a 2 percent error ratio, and a 1 percent error ratio?

*Answer:* - 100 percent errors: $0.001/1 \times 1\text{ h} \times 14.4 = 0.0144$ h, about **52 s**.
- 2 percent: $0.001/0.02 \times 14.4 = 0.72$ h, about **43 minutes**.
- 1 percent: the formula gives 1.44 h, longer than the window itself, so the 1-hour ratio can never pass 1.44 percent: it **never fires**.

That is not a gap in the design. A 1 percent ratio is burn rate 10; the 6x, 6-hour rule catches it after $0.001/0.01 \times 6 \times 6 = 3.6$ hours, having spent 5 percent of the budget. Each rule covers a band of severities, and together they cover them all.

The workbook's recommendation is **multiwindow, multi-burn-rate alerting**. Each rule pairs a long window, which sets the burn rate you care about, with a short window at the same threshold, which makes the alert stop firing soon after the errors stop. An alert fires only when both windows are over the threshold.

The workbook's table for a 99.9 percent SLO, with the budget each rule lets you spend before it fires:

1. **page**: burn rate 14.4, long window 1 hour, short window 5 minutes, 2 percent of the budget.
2. **page**: burn rate 6, long window 6 hours, short window 30 minutes, 5 percent of the budget.
3. **ticket**: burn rate 1, long window 3 days, short window 6 hours, 10 percent of the budget.

Check the first row against the formula: $14.4 \times 1/720 = 0.02$. The threshold on the error ratio itself is the burn rate times the budget, so 14.4 x 0.001 = 1.44 percent, 0.6 percent, and 0.1 percent respectively.

$$
14.4 \times \frac{1\ \text{h}}{720\ \text{h}} = 0.02, \qquad 6 \times \frac{6}{720} = 0.05, \qquad 1 \times \frac{72}{720} = 0.10
$$
*Each row of the table is the same identity read backwards: pick how much budget you are willing to spend before being told, pick a window, and the burn rate threshold falls out.*

```
# 99.9% availability SLO over 30 days, so 1 - SLO = 0.001

- alert: CheckoutBudgetFastBurn        # 2% of budget in 1h
  expr: error_ratio:rate1h  > 14.4 * 0.001
    and error_ratio:rate5m  > 14.4 * 0.001

- alert: CheckoutBudgetSlowBurn        # 5% of budget in 6h
  expr: error_ratio:rate6h  > 6 * 0.001
    and error_ratio:rate30m > 6 * 0.001

- alert: CheckoutBudgetTicket          # 10% of budget in 3d
  expr: error_ratio:rate3d > 1 * 0.001
    and error_ratio:rate6h > 1 * 0.001

# latency SLO: 99% within 900 ms, so the budget is 1% of requests;
# slow_ratio:rateXX = 1 - le="0.9" bucket rate / count rate
- alert: CheckoutLatencyFastBurn
  expr: slow_ratio:rate1h > 14.4 * 0.01
    and slow_ratio:rate5m > 14.4 * 0.01
```
*The rules as alert expressions. A recording rule is a query Prometheus evaluates on a schedule and stores as a new series, so alerts read a cheap precomputed value; error_ratio:rateXX is a ratio of two counter rates. The latency SLO alerts the same way.*

**Predict:** The error ratio settles at 0.15 percent and stays there. Which of the three rules fire, and when?

*Answer:* Burn rate is 0.0015 / 0.001 = **1.5**.

- Fast-burn page needs 1.44 percent: never fires.
- Slow-burn page needs 0.6 percent: never fires.
- Ticket needs both the 6-hour and the 3-day ratio above 0.1 percent. The 6-hour average crosses 0.1 percent after 4 hours, but the 3-day average starts at zero and only reaches 0.1 percent once 0.0015 x t/72 exceeds 0.001, that is after **t = 48 hours**.

So a steady 1.5x burn produces no page and a ticket two days later, having spent 1.5 x 48/720 = 10 percent of the month. That is the design working as intended, not a bug.

These rules assume enough traffic for a ratio to mean something. The workbook's low-traffic example: at 10 requests an hour, one failed request is a 10 percent hourly error ratio, burn rate 100, and it pages at once; a 99.9 percent SLO over 30 days then allows only about seven failures. Even at 60 requests an hour one failure is a 1.67 percent ratio, burn rate 16.7, over the 14.4 line.

The workbook's options: generate artificial traffic with probes, combine related low-traffic services that share a failure domain into one monitored group, change the product so one failure hurts less (client retries with backoff, fallback paths), or lower the SLO or lengthen the alerting window. At the other extreme, a 99.999 percent SLO is emptied by a full outage in 26 seconds, faster than most alert pipelines; the only defense there is design, such as canarying changes to 1 percent of users.

> **warn:** Alert on symptoms, not causes. The SRE book's advice is to focus much more effort on catching symptoms than causes, and to worry about a cause only when it is very definite and very imminent. A page saying "cache hit rate dropped" is a cause; a page saying "users are burning the checkout budget at 20x" is a symptom, and it stays correct when the cause next time is something else.

Which brings us to the dashboard. The failure mode is familiar: 60 panels, every metric the service exports, arranged by which team added them. At 03:00 that is unreadable, because you are not browsing, you are answering a fixed sequence of questions.

The SRE book's framing is that monitoring should answer two questions, what is broken and why, and that a dashboard should answer basic questions about your service, normally including the four golden signals: **latency** (time to serve a request, tracked separately for successes and failures), **traffic** (demand, such as requests per second), **errors** (rate of failing requests, explicit, implicit or by policy), and **saturation** (how full the most constrained resource is).

**Animation: A dashboard laid out as the questions you ask at 03:00**
1. Eight panels, one question each, read left to right and top to bottom. Nothing here is on the dashboard because a metric exists; each panel is on it because an incident forces that question.
2. 03:12. The page says fast burn. The top-left panel confirms it with the only number that decides whether to escalate: a 5-minute burn rate of 20 against a threshold of 14.4.
3. Symptoms next: 2.0 percent of requests are 5xx and p99 has gone from 180 ms to 1.3 s. Now you know what is broken and how badly; the next row asks why.
4. Causes next. Latency broken out by downstream shows the orders database at 0.9 s, and the saturation panel shows the connection pool at 100 percent. Two candidates, one of which explains the other.
5. Always ask what changed. A deploy at 02:28, 44 minutes before the page, is the highest-value correlation on any dashboard and the one that most often ends the incident.
6. Finally the exemplar: click a sample in the slow histogram bucket and land on the trace from lesson 6, which shows one 900 ms query holding the pool. Metrics narrowed it, the trace proved it.

Three habits make that layout work in practice.

- Put the SLO panel first and give it the alert threshold as a visible line, so the dashboard and the page never disagree.
- Show latency as several quantiles plus the count, never a mean, and remember from lesson 3 that each quantile is only as trustworthy as the nearest bucket boundary.
- Keep the panel count small enough to read in one screen. The SRE book's warning is that teams should avoid any situation where someone must stare at a screen to watch for problems; the dashboard exists for the minutes after a page, not instead of one.

> **key:** A dashboard is an ordered list of questions, not a list of metrics. Start with the SLO burn rate (are users hurt), then symptoms (what is broken), then causes and changes (why), then one link into a single trace (prove it).

**Quiz:** The SLO is 99.9 percent over 30 days. For one hour the error ratio sits at 1.0 percent. How much of the monthly error budget does that hour spend?
A. 0.14 percent
B. 10 percent, because 1 percent is ten times the allowance
C. 1.39 percent
D. 100 percent, since the error ratio exceeded the SLO

*Answer:* C. 1.39 percent. The burn rate is 0.01 / 0.001 = 10, and budget spent is burn rate times window over period: 10 x 1/720 = 1.39 percent, about 36 seconds of the 43.2-minute monthly budget. The 10 percent answer confuses the burn rate with the fraction spent, which would be true only if the hour were the whole window.

**Quiz:** Why does the recommended page rule require both a 1-hour and a 5-minute window to exceed the same threshold?
A. The two windows are averaged together to reduce noise
B. The short window makes the alert stop firing soon after the errors stop, instead of staying lit for an hour
C. The short window makes the alert fire sooner than the long window alone would
D. The short window catches a different burn rate from the long one

*Answer:* B. The short window makes the alert stop firing soon after the errors stop, instead of staying lit for an hour. A one-hour rate keeps a finished incident above the threshold for most of an hour, so the alert would stay lit long after recovery. Requiring the 5-minute rate too clears it within minutes. Both windows use the same burn-rate threshold, so neither averaging nor a second burn rate is involved.

**Quiz:** Which panel earns the top-left corner of an incident dashboard for a user-facing service?
A. Per-pod CPU for all 50 pods
B. Garbage collection pause times
C. A heatmap of every internal RPC method's latency
D. SLO burn rate and error ratio for the user-facing endpoint

*Answer:* D. SLO burn rate and error ratio for the user-facing endpoint. The first question in any incident is whether users are hurt and how fast the budget is draining, which also decides whether to escalate. The other three are cause panels: useful at step three, useless as the first thing you see, and all three can look alarming during a perfectly healthy deploy.

## Sources

- [Prometheus docs: metric types](https://prometheus.io/docs/concepts/metric_types/)
- [Prometheus docs: histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- [Prometheus docs: PromQL functions (histogram_quantile, rate)](https://prometheus.io/docs/prometheus/latest/querying/functions/)
- [Prometheus source: BucketQuantile in promql/quantile.go](https://github.com/prometheus/prometheus/blob/main/promql/quantile.go)
- [Prometheus docs: metric and label naming](https://prometheus.io/docs/practices/naming/)
- [OpenTelemetry specification: tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/)
- [OpenTelemetry specification: tracing SDK (sampling)](https://opentelemetry.io/docs/specs/otel/trace/sdk/)
- [OpenTelemetry specification: propagators API](https://opentelemetry.io/docs/specs/otel/context/api-propagators/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [Dapper, a Large-Scale Distributed Systems Tracing Infrastructure (2010)](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)
- [Google SRE workbook: Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [Prometheus native histograms specification](https://prometheus.io/docs/specs/native_histograms/)
- [OpenTelemetry metrics data model (ExponentialHistogram)](https://opentelemetry.io/docs/specs/otel/metrics/data-model/)
- [OpenTelemetry metrics SDK (exponential bucket aggregation)](https://opentelemetry.io/docs/specs/otel/metrics/sdk/)
- [DDSketch: a fast and fully-mergeable quantile sketch with relative-error guarantees (2019)](https://arxiv.org/abs/1908.10693)
- [Google SRE book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Prometheus docs: storage](https://prometheus.io/docs/prometheus/latest/storage/)
- [OpenTelemetry Collector: gateway deployment pattern](https://opentelemetry.io/docs/collector/deploy/gateway/)
- [OpenTelemetry Collector contrib: tail sampling processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md)
- [OpenMetrics specification (exemplars)](https://github.com/prometheus/OpenMetrics/blob/main/specification/OpenMetrics.md)
- [OpenTelemetry semantic conventions: HTTP spans](https://opentelemetry.io/docs/specs/semconv/http/http-spans/)
- [Google SRE book: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE workbook: example SLO document](https://sre.google/workbook/slo-document/)
