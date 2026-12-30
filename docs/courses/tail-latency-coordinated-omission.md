# Tail latency (p99, p99.9) and coordinated omission

Why averages hide slow requests, where the tail comes from (queueing, machine noise), how fan-out amplifies it, how load testers omit it, and how to measure and tame it.

Performance · Core · 8 lessons · about 112 minutes · https://devdump.katkode.com/courses/tail-latency-coordinated-omission

Why it matters: Percentiles are statistics over latency measurements.

Prerequisites: [Microbenchmarking pitfalls: when the number lies](https://devdump.katkode.com/courses/microbenchmarking-pitfalls.md), [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Compute nearest-rank percentiles and explain why the mean and median hide tail latency
- Compute M/M/1 percentiles from utilization and explain the knee as utilization approaches 1
- Compute how fan-out amplifies per-server tail probability with 1 - (1 - p)^N
- Name single-machine sources of tail latency and locate them by comparing with the queueing ideal
- Explain how closed-loop load generators cause coordinated omission and estimate its effect
- Measure latency from intended start times (wrk2) and back-fill samples with HdrHistogram
- Plan an open-loop load test: sample counts for a percentile, arrival process and a rate sweep
- Choose tail-tolerant techniques like hedged requests and aggregate latency via histograms

## Lesson 1: Why the average hides the requests users remember

A latency **distribution** is the full set of response times your service produced in some window. Most dashboards squeeze it into one number, usually the mean. The trouble is that users do not experience the mean: each person experiences one particular request, and the slow ones are the ones they notice and complain about.

This course is about the slow end of that distribution, the **tail**, and about a measurement bug that makes the tail look far better than it is.

Recall from the probability course that a **percentile** is the value with a given share of the data below it: p50 (the median), p99, p99.9. In formulas we write q as a fraction, so p99 has q = 0.99. Libraries use different rules; this course uses the **nearest-rank** rule: sort the n samples and take the one at rank $\lceil q \cdot n \rceil$, that is, q times n rounded up to a whole rank.

So p99 = 250 ms means at least 99 requests in 100 took 250 ms or less, and only the slowest 1% could be worse. The tail is everything above a high percentile.

$$
p_q = x_{(\lceil q n \rceil)} \quad \text{where } x_{(1)} \le x_{(2)} \le \dots \le x_{(n)}
$$
*Nearest-rank percentile: the k-th smallest sample, k = ceil(q n). Some libraries instead interpolate, blending the two samples on either side of q times n, so their numbers differ slightly, but the idea is the same.*

**Animation: Reading percentiles off 20 sorted latencies (ms)**
1. Twenty request latencies, sorted. Most sit between 4 and 10 ms. The mean is 19.25 ms, which is larger than 18 of the 20 samples, so no typical request looks like the mean.
2. p50 is the sample at rank ceil(0.5 x 20) = 10, which is 7 ms (index 9 because indices start at 0). Half the requests took 7 ms or less.
3. p90 is rank 18, so 15 ms. p95 is rank 19, so 40 ms. The step from p90 to p95 almost triples the latency: the tail is not a smooth continuation of the body.
4. p99 is rank ceil(19.8) = 20: the maximum, 210 ms. With only 20 samples, p99 is just the single worst request. You need many samples before a high percentile means anything.

> **warn:** With n samples you only have n(1 - q) samples above the q-th percentile. Just to have a handful of samples beyond p99.9 you need thousands of requests, and a stable estimate needs about 100,000. Short benchmark runs cannot tell you about p99.9; lesson 7 computes how many samples a percentile needs.

Two services can share the same mean and still behave completely differently. Service A answers all 100 requests in 10 ms. Service B answers 98 in 5 ms and 2 in 255 ms. Both have a mean of exactly 10 ms.

**Animation: Same mean, different tail (100 requests each)**
1. Service A: every request takes 10 ms, so every statistic is 10 ms.
2. Service B: mean is still 10 ms and p50 through p98 look better than A (5 ms), but p99 and max are 255 ms. A dashboard showing only the mean or median would say B is the faster service.

**Predict:** Service B's p98 is 5 ms and its p99 is 255 ms. Would a 'p99 under 100 ms' alert fire, and would a 'mean under 20 ms' alert fire?

*Answer:* p99 is rank 99 of 100, which falls on the first of the two 255 ms requests, so the p99 alert fires. The mean alert does not fire: 10 ms is well under 20 ms. Two slow requests out of 100 are invisible to the mean and fully visible to p99.

> **key:** Report latency as a distribution: several percentiles (p50, p99, p99.9) plus the maximum, not a mean. The mean blends a few terrible requests into many good ones and describes no actual user.

**Quiz:** A service reports mean 12 ms and p50 8 ms. Which statement can you conclude?
A. At least half of requests took 8 ms or less, but you know nothing about how slow the worst 1% were
B. 99% of requests took under 24 ms, because the tail is usually at most 2x the mean
C. The distribution is symmetric because mean and median are close
D. No request took longer than 12 ms on average, so p99 is at most 12 ms

*Answer:* A. At least half of requests took 8 ms or less, but you know nothing about how slow the worst 1% were. p50 = 8 ms means half the requests were at or below 8 ms. The mean being above the median hints at a right tail, but neither number gives a useful bound on p99. One 5 second request among a million barely moves the mean. There is no rule that the tail is within 2x of the mean.

**Quiz:** You run a 30 second benchmark at 20 requests per second (600 requests) and it prints p99.99 = 41 ms. How much should you trust that p99.99?
A. Fully, HdrHistogram style tools compute exact percentiles
B. Not much: 600 x 0.0001 = 0.06 samples lie above p99.99, so the value is just the maximum of this run
C. Somewhat: it is an average of the top 6 samples
D. Fully, as long as the mean is stable

*Answer:* B. Not much: 600 x 0.0001 = 0.06 samples lie above p99.99, so the value is just the maximum of this run. HdrHistogram, a latency recording library introduced in lesson 5 and explained in lesson 6, reports exactly what it recorded, which is the problem here. Nearest rank for q = 0.9999 and n = 600 is ceil(599.94) = 600, the maximum. The printout is exact for this data set but says nothing reliable about the service's true p99.99; rerun and it will move a lot. Collect far more samples, for example over longer runs.

## Lesson 2: Where the tail comes from: queueing and utilization

Why is there a tail at all, if every request runs the same code? The first answer is **queueing**: requests arrive at random moments, and when two arrive close together, the second waits for the first. Recall from the probability course that independent arrivals form a **Poisson process**, whose gaps are exponentially distributed: short gaps are common, so bunches of requests are common too.

A tiny example: one server, every request takes exactly 1 ms, and five requests arrive over 10 ms.

**Animation: Five requests, 1 ms each, one server that is busy half the time**
1. Request 1 arrives at 0 to an idle server and is done at 1 ms. Latency equals service time: 1 ms.
2. Requests 2 and 3 arrive at 0.3 and 0.5 ms, while the server is still busy. They queue: request 2 finishes at 2 ms (1.7 ms latency), request 3 at 3 ms (2.5 ms).
3. Requests 4 and 5 arrive at 6 and 6.2 ms: 1 ms and 1.8 ms. The server was busy 5 of 10 ms, yet the worst request took 2.5x its service time. Nothing in the code was slow; the arrivals bunched up.

Li, Sharma, Ports and Gribble (*Tales of the Tail*, SoCC 2014) make the same point with a model: even a server whose every request takes a fixed time has a latency tail under random arrivals, because bursts briefly exceed capacity. Only perfectly evenly spaced arrivals avoid it, and real traffic is never like that.

To get numbers we need a model. Queueing models are named in **Kendall's notation** A/S/c: the arrival process, the service-time distribution and the number of workers. The simplest is **M/M/1**: Poisson arrivals at rate $\lambda$ (requests per second), exponentially distributed service times with mean $S$, so a service rate $\mu = 1/S$, and one worker serving in arrival order. M stands for Markovian, meaning memoryless.

The key quantity is **utilization** $\rho = \lambda / \mu = \lambda S$, the fraction of time the server is busy. It must stay below 1, or the queue grows without bound. For M/M/1 the response time (waiting plus service) is itself exponentially distributed, with rate $\mu - \lambda$, so its mean is $1/(\mu - \lambda) = S/(1 - \rho)$. To get a percentile, set the chance of exceeding $t$ equal to $1 - q$ and solve for $t$.

$$
P(T > t) = e^{-(\mu - \lambda) t} = 1 - q \quad\Longrightarrow\quad t_q = \frac{\ln\big(1/(1-q)\big)}{\mu - \lambda} = \frac{S \, \ln\big(1/(1-q)\big)}{1 - \rho}
$$
*M/M/1 response-time quantile. ln 2 = 0.69 gives the median, ln 100 = 4.61 gives p99 and ln 1000 = 6.91 gives p99.9. Every percentile scales with S and with 1/(1 - rho).*

```
import math
S = 1.0  # mean service time, ms
for rho in (0.5, 0.7, 0.8, 0.9, 0.95):
    t = lambda q: math.log(1 / (1 - q)) * S / (1 - rho)
    print(f"rho {rho:.2f}: mean {S/(1-rho):5.1f}  p50 {t(.5):5.2f}  "
          f"p99 {t(.99):6.2f}  p99.9 {t(.999):6.1f} ms")
```
*Output: rho 0.50: mean 2.0, p50 1.39, p99 9.21, p99.9 13.8 ms; rho 0.70: 3.3, 2.31, 15.35, 23.0; rho 0.80: 5.0, 3.47, 23.03, 34.5; rho 0.90: 10.0, 6.93, 46.05, 69.1; rho 0.95: 20.0, 13.86, 92.10, 138.2.*

**Animation: M/M/1 response time percentiles versus utilization**
1. S = 1 ms. At 50% busy: p50 1.4 ms, p99 9.2 ms, p99.9 13.8 ms. The curves are flat at first: up to about 70% utilization each step of load costs a few ms; after that, much more.
2. Past the knee they shoot up. At 90%: p99 46 ms; at 95%: p99 92 ms and p99.9 138 ms. From 50% to 95% busy the p99 grows 10x with no change in the code.
3. Halve the service time to 0.5 ms and every curve halves, but the knee stays where it is: its position is set by utilization alone. Faster code buys you room; it does not remove the knee.

**Predict:** A service runs at 70% utilization with 1 ms mean service time, so its p99 is 15.4 ms in this model. Traffic grows 30% and nothing else changes. What happens to p99?

*Answer:* Utilization becomes 0.7 x 1.3 = 0.91, and p99 becomes $4.61 / (1 - 0.91) \approx 51$ ms, about **3.3x worse** for 30% more traffic. Near the knee a small load increase is a large latency increase, which is why capacity plans state the utilization behind every latency number.

Variability in service time matters as much as load. For one server with Poisson arrivals and *any* service-time distribution (M/G/1), the **Pollaczek-Khinchine formula** gives the mean wait in the queue. It depends on the **coefficient of variation** $C = \sigma_S / S$, the standard deviation of service time divided by its mean: 0 for a fixed service time, 1 for exponential.

$$
W_q = S \cdot \frac{\rho}{1 - \rho} \cdot \frac{1 + C^2}{2}
$$
*Mean wait before service starts in M/G/1, rewritten from the formula with Var(S) = C^2 S^2. At S = 1 ms and rho = 0.8: C = 0 gives 2 ms, C = 1 gives 4 ms, C^2 = 9 gives 20 ms.*

So a few slow requests (a garbage collection pause, cache misses, a large payload) raise the wait of *everyone* queued behind them, not just their own latency. This is the head-of-line blocking that lesson 8 attacks by splitting long requests.

Workers matter too, and so does how they share work. *Tales of the Tail* shows that adding workers improves the tail even at the same utilization, *if* they all pull from one shared queue served in arrival order (FIFO, first in, first out); giving each worker its own queue is just several copies of a one-worker server.

**Animation: One shared queue versus one queue per worker**
1. Shared queue: any free worker takes the oldest waiting request. A burst of 3 requests is served at once by 3 workers.
2. One queue per worker (for example, each TCP connection pinned to one thread). Each request is assigned on arrival and can only be served by its own worker.
3. Worker 1 hits a long request. Requests behind it in queue 1 wait, while workers 2 and 3 sit idle. Same total load, worse tail: this layout behaves like three separate one-worker servers.
4. With the shared queue those requests would have gone to the idle workers. Tales of the Tail's model: at 70% utilization, 8 workers on one queue cut p99 by 4x against 1 worker; 8 separate queues give no tail gain at all.

One more law ties these together. **Little's law** says the average number of requests in the system equals arrival rate times average time in the system; the optional prefetching-bandwidth-latency course (not a prerequisite) derives it. At fixed throughput, rising latency therefore means a growing queue. It also explains lesson 5: a closed-loop tester with N connections can never have more than N requests in the system, so it cannot build the queue an open stream of users would. The optional llm-rerank-cost course applies this model's mean to GPU capacity; here we use its tail.

> **key:** Queueing alone creates a tail, and it grows like $1/(1 - \rho)$. Headroom (low utilization), low service-time variability and one shared queue are the three levers before any code gets faster.

> **warn:** M/M/1 is a model, not your server. Real servers fall short of it, sometimes by 100x at the tail, for reasons the next lesson lists; and at very low utilization CPU power saving can make the tail worse, not better. Use the model as the best case to compare against.

**Quiz:** A server needs 2 ms per request and freezes from 20 to 80 ms. Users keep arriving every 10 ms; those arriving at 30, 40 and 50 ms finish 54, 46 and 38 ms later. Which queueing fact explains why each waits so long?
A. Each user's own request is slow because the server's code path is slower right after a freeze
B. The server serves the newest request first, so the earliest arrivals wait longest
C. Their latency is independent: each waits only for its own service time
D. Arrivals keep coming while the server is frozen, so they queue in arrival order and each waits for the freeze to end plus the requests ahead of it

*Answer:* D. Arrivals keep coming while the server is frozen, so they queue in arrival order and each waits for the freeze to end plus the requests ahead of it. Each request needs only 2 ms; the rest is queueing. Arrivals do not stop while the server is frozen, so the queue grows during the freeze and drains at one request per 2 ms afterwards: the user who arrived at 20 ms is done at 82, the one at 30 ms at 84, at 40 ms at 86. Lesson 5 shows how a load tester can miss exactly these requests.

**Quiz:** A server has 4 worker threads at 70% utilization. Each incoming TCP connection is pinned to one worker for its lifetime. What does queueing theory predict for its tail, compared with the same 4 workers pulling from one shared queue?
A. Worse: pinned connections make it behave like 4 independent one-worker servers, so a slow request blocks only its own worker's queue while others idle
B. The same: utilization is 70% either way
C. Better: per-worker queues avoid lock contention, which is the main source of tail latency
D. Better: separate queues mean a slow request can only hurt a quarter of the traffic

*Answer:* A. Worse: pinned connections make it behave like 4 independent one-worker servers, so a slow request blocks only its own worker's queue while others idle. *Tales of the Tail* shows that the multi-worker gain needs a single queue that any worker can serve. With one queue per worker the latency distribution is that of a single-worker server; throughput scales but the tail does not improve.

## Lesson 3: Fan-out: why one server's p99 becomes everyone's problem

Large services answer a user request by **fanning out**: a root server sends sub-requests to many leaf servers in parallel (search shards, cache nodes, microservices) and waits for all of them. The user request is only as fast as its slowest sub-request.

Dean and Barroso's paper *The Tail at Scale* (CACM 2013, the magazine Communications of the ACM, the Association for Computing Machinery) uses a clean example: each server usually responds in 10 ms, but 1% of its responses take one second.

Recall from probability: if each leaf is slow independently with probability $p$, each leaf is fast with probability 1 minus p, so the chance that **none** of $N$ leaves is slow is that number multiplied by itself N times, written $(1-p)^N$ and read as one minus p, to the power N. So the chance that the user request is slow is the complement.

$$
P(\text{request slow}) = 1 - (1 - p)^N
$$
*Assumes leaves are independent. Correlated slowness (a shared switch, or a synchronized garbage collection pause, where the language runtime stops the program to reclaim memory, landing on many leaves at once) changes the numbers but not the lesson.*

Plug in the paper's case, $p = 0.01$ and $N = 100$: $1 - 0.99^{100} = 0.634$. **63% of user requests take over one second**, even though each server is slow only 1% of the time. The paper also notes that with one-in-10,000 slow responses and 2,000 servers, $1 - 0.9999^{2000} = 0.181$, almost one user request in five is slow.

Independence is what makes the numbers this bad. If instead all 100 leaves paused together, 1% of the time, the user would see 1% slow requests, not 63%: correlated slowness lands on fewer user requests, though it also defeats the replica tricks of lesson 8, since every replica is slow at once.

**Animation: Chance a fan-out request hits at least one slow leaf**
1. Each leaf is slow 1% of the time (the slow value sits just beyond its p99). At N = 1 the user sees 1% slow requests; by N = 100 it is 63%, and by a few hundred leaves nearly every request is slow.
2. Cut the per-leaf rate tenfold to 0.1%. At N = 100 the user still sees 9.5% slow requests, and at N = 1000 it climbs back to 63%.
3. At 0.01% per leaf (a leaf p99.99 problem), N = 100 gives 1.0% slow requests and N = 2000 gives 18%. With wide fan-out, a leaf's p99.99 becomes the service's p99.

**Predict:** Your root fans out to 100 leaves and you want at most 1% of user requests to be slow. What fraction of leaf responses may be slow?

*Answer:* Solve $1 - (1-p)^{100} \le 0.01$, so $p \le 1 - 0.99^{1/100} \approx 0.0001$. A shortcut gives the same answer: for small p, one minus (1 minus p) to the power N is close to N times p, because each leaf adds about p of risk and two slow leaves at once are rare. So $100 p \le 0.01$ gives $p \le 0.0001$. Each leaf must be slow at most about **1 time in 10,000**. In other words, to hit a p99 target at the service you must hit that latency at roughly p99.99 on every leaf. This is why teams with deep fan-out track p99.9 and p99.99, not just p99.

This is not only a model. The paper reports measurements from a real Google service whose root fans out through intermediate servers to many leaves. For one random leaf request the 99th percentile was 10 ms. For the root to collect **all** leaf responses, the 99th percentile was 140 ms, and waiting for just 95% of the leaves had a p99 of 70 ms. The slowest 5% of leaves account for half of the total p99.

**Animation: Measured leaf finishing times (Tail at Scale, Table 1)**
1. Median (p50) finishing time measured at the root: 1 ms for one leaf, 12 ms to get 95% of leaves, 40 ms to get all of them.
2. p95: 5 ms, 32 ms and 87 ms. Waiting for the stragglers dominates.
3. p99: 10 ms, 70 ms and 140 ms. The last 5% of leaves double the p99, which is why the paper's techniques target those slow outliers.

The same arithmetic applies inside a single page. If loading one page makes 40 backend calls, each with a 1% chance of a p99-or-worse latency, then $1 - 0.99^{40} = 0.331$: about a third of page loads include at least one p99-or-worse call. Your p99 is not a rare event for users; it is a routine one.

> **key:** With fan-out N, the user-visible tail is set by roughly the 1 - 1/(100N) quantile of each component, not by its p99. A quantile is a percentile written as a fraction: the 0.99 quantile is p99. The formula is the N p at most 0.01 rule from the prediction, solved for p: each leaf may be slow at most 1/(100N) of the time. The wider the fan-out, the deeper into the tail you must measure and engineer.

**Quiz:** A leaf service has p99 = 50 ms and p99.9 = 400 ms. A new feature makes each user request fan out to 10 of these leaves instead of 1. Roughly what fraction of user requests now see at least one leaf response of 400 ms or more?
A. About 0.1%, same as before, because each leaf is unchanged
B. About 1%, since 1 - 0.999^10 is roughly 10 x 0.1%
C. About 10%, since 10 leaves times 1%
D. About 63%

*Answer:* B. About 1%, since 1 - 0.999^10 is roughly 10 x 0.1%. Each leaf is at or above 400 ms with probability 0.001. P(at least one of 10) = 1 - 0.999^10 = 0.00996, about 1%. The user-level p99 is now around 400 ms instead of 50 ms. For small p, 1 - (1-p)^N is close to N p.

**Quiz:** Why does fan-out make tail latency matter more than median latency for the user?
A. Because the root averages the leaf latencies, and averages are dominated by outliers
B. Because leaves process requests serially
C. Because the user waits for the slowest of N responses, so a rare per-leaf event becomes a common per-request event
D. Because median latency cannot be measured at the root

*Answer:* C. Because the user waits for the slowest of N responses, so a rare per-leaf event becomes a common per-request event. The root waits for the maximum, not the mean, of the leaf latencies. The probability that the maximum includes a tail event grows as 1 - (1-p)^N.

## Lesson 4: Single-machine sources of tail latency, and finding them

Lesson 2's model is the best case. How close do real servers get? *Tales of the Tail* answered this by modeling three Linux servers (a null RPC, remote procedure call, service that does no work, the Memcached key-value cache and the Nginx web server) as queues to get their ideal latency distribution, then measuring the real thing.

On one core at 80% utilization, measured medians were close to ideal (29 us against 21 us for the null RPC server) but measured p99s were **10 to 1,000 times** the ideal. The extra tail is not queueing; it comes from the machine.

**Animation: Memcached at 80% utilization (Tales of the Tail)**
1. Median latency: 100 us naive on one core, 33 us with the default four-core setup, 11 us after the paper's fixes. A 9x gain in the middle.
2. p99.9: 5,000 us naive and 14,000 us with the default four-core setup, against 32 us tuned. The tail moved by two to three orders of magnitude, far more than the median.

They then removed each cause in turn. **Interference from background processes** came first. Even a machine running nothing else has daemons (sshd, NetworkManager, cluster monitoring). At equal priority, Linux gives a daemon a time slice on the order of milliseconds, and the server waits; worse, every request that arrives during that slice waits too, the same amplification as a stall. Raising priority to the highest normal level (niceness -20, Linux's per-process priority setting) helped only slightly, because the server still cannot preempt a running process. Realtime priority, a scheduling class that always runs ahead of normal processes and can preempt them, or moving all other processes to another core, nearly removed the effect.

**Request reordering** came next. FIFO order gives the best tail; LIFO (last in, first out) gives a better median but a worse tail (50 against 64 us median in their model). Linux's scheduler then, CFS (replaced by EEVDF from Linux 6.6), picked threads by CPU time received, not arrival order, so a multithreaded server processes requests out of order.

**Concurrency architecture** matters: Memcached and Nginx pin each TCP connection to one worker, which makes the multi-queue layout of lesson 2, and four cores gave them no tail gain over one. Switching Memcached to UDP, where all workers read one socket, restored the single queue, at the cost of TCP's reliability and congestion control.

**Interrupts**: under load, the irqbalance daemon spreads the NIC's (network interface card's) interrupts over all cores, so application threads get interrupted mid-request and part of a later request runs before an earlier one finishes. Dedicating one core to interrupts fixed it; on their machine one core handled about 350,000 packet interrupts per second and an application thread about 120,000 requests, so roughly 1 interrupt core per 3 application cores.

**NUMA** (non-uniform memory access: each CPU socket has its own local memory, and reaching the other socket's memory is slower): spreading Memcached over two sockets made the tail *worse* than one core, because, in the paper's setup, Linux placed its memory on one node and half the threads paid remote access; one instance per node fixed it.

**Power saving**: at 10% utilization, idle cores drop into C-states (power-saving sleep levels; deeper ones shut down more of the CPU and take longer to wake), and waking from C3, their deepest, took 200 us on their machine, so a nearly idle server had a worse tail. Disabling idle states and frequency scaling removed it, at the cost of power.

**Animation: Where each cause bites on a request's path**
1. The path of one request: the NIC raises an interrupt, the kernel runs the network stack and queues the data on a socket, a worker thread picks it up, touches memory and replies.
2. Background processes: a daemon gets the core for a millisecond-scale time slice, and every request arriving meanwhile waits. Fix: realtime priority or a dedicated core.
3. Order and queue layout: a non-FIFO scheduler runs a later request first, and connections pinned to workers turn one queue into many. Fix: FIFO scheduling, any worker serves any request.
4. Interrupts spread over all cores interrupt application threads mid-request and break FIFO order. Fix: send NIC interrupts to a dedicated core.
5. NUMA: a thread whose memory sits on the other socket pays remote latency on every miss. Fix: keep each instance's threads and memory on one node.
6. Power saving: an idle core in a deep C-state takes time to wake (200 us for C3 on the paper's machine). Fix: limit idle states and frequency scaling, at an energy cost.

With every fix applied, all three servers came within a few percent of the model at p99.9, where untuned Linux was two to three orders of magnitude off. Each fix has a price the paper lists: realtime priority can starve other tasks, a dedicated core can sit idle, one instance per NUMA node gives up the shared queue, and disabling C-states costs energy.

Other single-machine causes have their own optional courses (not prerequisites): off-CPU time in perf-flame-graphs, memory placement in numa, transparent huge page compaction stalls (`compact_stall`) in huge-pages, and SSD garbage collection in nvme-ssd-internals. Language-runtime garbage collection pauses are the stall of lesson 5: every request that arrives during the pause waits for it.

**Finding the cause** on your own server follows the paper's method:

1. Compare against the model. Measure the service time and the utilization, compute the ideal percentiles, and look at the gap. A matching median with a far worse p99 points at interference, not slow code.
2. Look at the slow requests themselves. Per-request traces and exemplars (a trace id attached to a histogram bucket) are covered in the observability-metrics-traces course, which builds on this one.
3. Line up tail spikes in time with what else ran: cron jobs, backups, log rotation, deploys, compaction or GC counters.
4. For a slow request, ask where it waited, not where it computed: off-CPU analysis (the optional perf-flame-graphs course) shows time spent blocked or runnable.

The general hypothesis-and-test loop for incidents is the subject of the root-cause-analysis course, which builds on this one.

> **key:** Compare the measured distribution with the queueing ideal at the same utilization. Queueing explains the shape up to the knee; anything beyond it (a p99 10x the model) is interference, scheduling, interrupts, memory placement or power management.

**Predict:** You lower a service's load from 50% to 10% utilization to get headroom, expecting a better tail. The p99 gets worse. Which cause from the paper fits, and what would confirm it?

*Answer:* **CPU power saving.** At low utilization cores drop into deep C-states and take time to wake (200 us for C3 on the paper's machine), so requests that land on a sleeping core pay the wake-up. Confirm by checking C-state residency or by limiting idle states for a test run: if the extra tail disappears at the cost of higher power, that was it.

**Quiz:** A service's p99 jumps from 3 ms to 40 ms for about ten minutes every night, exactly when a log-rotation and compression job runs on the same hosts. The median does not move. Which source is this, and what is the first fix to try?
A. NUMA effects; run one instance per socket
B. Coordinated omission in the dashboard; switch to wrk2
C. Interference from a background process; run the job on other cores (or at lower priority), or give the service a dedicated core
D. Service-time variability in the application code; optimize the hot path

*Answer:* C. Interference from a background process; run the job on other cores (or at lower priority), or give the service a dedicated core. The timing matches a background job and only the tail moves: the job takes the core for time slices, and every request arriving meanwhile waits. Isolate the server from it (dedicated cores, realtime priority, or moving or throttling the job). NUMA and code paths would not switch on and off with a nightly job.

**Quiz:** Moving Memcached from 1 core to 4 cores (same utilization, persistent TCP connections) leaves its tail latency unchanged. The paper's explanation?
A. Memcached is single-threaded and cannot use the extra cores
B. Four cores share one L3 cache, which thrashes
C. The NIC can only interrupt one core
D. Each TCP connection is bound to one worker, so the server behaves like four separate one-worker queues; reading from one UDP socket restores a shared queue

*Answer:* D. Each TCP connection is bound to one worker, so the server behaves like four separate one-worker queues; reading from one UDP socket restores a shared queue. With persistent connections, every request on a connection can only be served by that connection's worker. That is the per-worker-queue layout of lesson 2, whose tail equals a single worker's. Switching Memcached to UDP let all workers pull from one socket, and the multi-core tail gain appeared.

## Lesson 5: Coordinated omission: the load tester stops looking when it hurts

Now the measurement problem. Most load generators are **closed-loop**: each connection sends a request, waits for the response, then sends the next. Schroeder, Wierman and Harchol-Balter (NSDI 2006, the USENIX Symposium on Networked Systems Design and Implementation) call this a *closed system model*: new arrivals are triggered only by completions. Real users of a public service behave more like an *open* model: they arrive whether or not the server is keeping up.

Their finding: at the same load, mean response time in the open model can exceed the closed one by an order of magnitude or more, and a gap remains even with 1,000 closed users. The reason is the queueing of lesson 2: a closed system with N users can never have more than N requests queued, while an open system's queue has no limit.

Measuring an open world with a closed-loop tester causes a bug called **coordinated omission**. Gil Tene's wrk2, an HTTP load generator built to avoid it (lesson 6 shows how), describes it in detail in its README. When the server stalls, a closed-loop tester is stuck waiting on the stalled request, so it does not send (and does not measure) the requests it would have sent during the stall. The tester coordinates with the server: it politely backs off exactly when the server is slow, and the slow period is omitted from the data.

Let us watch it happen on a tiny example.

**Animation: One connection, one request every 10 ms, a 60 ms server stall**
1. Simplified model: the tester plans a request every 10 ms on one connection; each takes 2 ms. Requests at 0 and 10 ms finish at 2 and 12 ms. Both record 2 ms.
2. At 20 ms the server freezes for 60 ms (think GC pause or a stopped process). The request sent at 20 ms finishes at 82 ms and records 62 ms. Meanwhile the tester is blocked, so the requests planned for 30, 40, 50, 60, 70 and 80 ms are never sent.
3. The tester resumes at its next slot, 90 ms, and records 2 ms three more times. Final data: 6 samples, 5 of them 2 ms and one 62 ms. Median 2 ms. The stall that covered half the run is one sample in six.
4. Real users do not wait for each other. Each arrives on schedule and queues in arrival order (2 ms each). The user at 30 ms finishes at 84 (54 ms), at 50 finishes at 88 (38 ms), at 70 at 92 (22 ms), at 90 at 96 (6 ms). Five of the twelve users are shown.

Line up the two data sets. The closed-loop tester recorded 6 samples: `2 2 62 2 2 2`. The twelve users who arrived on the planned schedule experienced `2 2 62 54 46 38 30 22 14 6 2 2`. Seven of those twelve (58%) waited more than 10 ms; the tester saw one of six (17%).

**Animation: What the tester reports vs what users experienced**
1. Closed-loop tester, 6 samples: median 2 ms, p75 2 ms, mean 12 ms, max 62 ms. Looks like a fast service with one hiccup.
2. Users on the planned schedule, 12 samples: median 14 ms, p75 38 ms, mean 23.3 ms, max 62 ms. Only the max agrees, and the median is 7x worse than reported.

> **warn:** Coordinated omission does not make individual samples wrong: the 2 ms readings were real. The bug is which samples exist. The tester samples less often precisely when the server is slow, so the sample set is biased toward good moments. No statistic computed afterwards can recover samples that were never taken.

The HdrHistogram README gives a starker version. HdrHistogram, short for High Dynamic Range histogram, is Gil Tene's latency recording library; high dynamic range means it can count values from microseconds to hours in one histogram. Lesson 6 looks at how it works. Sample a system every 10 ms. It answers in 1 ms for 100 seconds (10,000 samples), then freezes for 100 seconds, during which a closed-loop sampler records a single 100 second sample. In the raw data, 10,000 of 10,001 samples (99.99%) are 1 ms, so every percentile up to p99.99 reads 1 ms.

**Predict:** In that scenario, a user arriving at a random moment during the 200 seconds has what chance of waiting longer than 1 ms, and what would an honest p75 be?

*Answer:* Half of the wall-clock time was the freeze, so a random arrival has a **50%** chance of hitting it. If you add the requests that should have been issued every 10 ms during the freeze (each would have waited until the freeze ended: 99.99 s, 99.98 s, down to 10 ms), the data set has 20,000 samples, exactly half of them 1 ms. Then p75 is **50 seconds**, p90 is 80 s and p99 is 98 s, against 1 ms in the raw data.

**Animation: HdrHistogram README scenario: raw vs corrected**
1. Raw closed-loop data (10,001 samples): p50 through p99 are all 0.001 s (1 ms) and the mean is 0.011 s. The 100 second freeze is a single outlier.
2. With the 9,999 missing samples restored (20,000 samples): p50 is still 1 ms, but p75 is 50 s, p90 is 80 s, p99 is 98 s and the mean is 25 s. This matches what a random user would see.

**Quiz:** A closed-loop benchmark with 50 connections reports p99 = 4 ms. During the run the server had a 2 second GC pause. Which is the most likely truth?
A. p99 is about 4 ms; the pause produced at most 50 slow samples and those are correctly counted
B. The true p99 for users arriving at a constant rate is likely far higher, because requests that should have been sent during the pause were never sent or measured
C. p99 is lower than 4 ms because the pause reduced load
D. Percentiles are unaffected by coordinated omission; only the mean is

*Answer:* B. The true p99 for users arriving at a constant rate is likely far higher, because requests that should have been sent during the pause were never sent or measured. Each of the 50 connections recorded one long sample during the pause and then nothing until it resumed. A constant-rate workload would have issued many requests during those 2 seconds, each waiting out the pause. Those are missing, so the reported p99 is biased low. wrk2's README shows a 1.4 s pause turning p99 from 6.04 ms (uncorrected) into 1.27 s.

**Quiz:** Which change to a closed-loop tester does NOT fix coordinated omission?
A. Measuring each request from the time the schedule says it should have been sent
B. Sending requests on a fixed schedule from independent senders that never wait for responses
C. Adding more connections so that each one blocks less often
D. Back-filling the missing samples using a known expected interval between requests

*Answer:* C. Adding more connections so that each one blocks less often. More connections reduce the effect but every connection still stops sending while it waits, so the bias remains (the NSDI paper notes closed systems approach open ones only slowly as concurrency grows). Measuring from intended start, open-loop sending, and interval-based back-fill all restore the missing samples.

## Lesson 6: Measuring correctly: intended start times and HdrHistogram

The fix is to measure latency from when the request **should** have been sent, not when it actually was. That requires a *plan*: a schedule of intended send times, for example one request every $1/R$ seconds at rate $R$. wrk2, Gil Tene's fork of the wrk HTTP benchmark, does exactly this: it generates a constant throughput given by `-R` (or `--rate`) and records latency from the planned send time.

Why does that work even on a single blocking connection? If a reply comes back late, the next intended send time is already in the past, so the loop sends immediately, and the time it spent waiting to send is charged to that request. The queueing delay the tester itself suffered is exactly what a real user arriving on schedule would have suffered.

**Animation: Same stall as before, measured two ways**
1. Request 0 is planned at 0 ms, sent at 0, done at 2. Both recorders get 2 ms.
2. Request 2 is sent on time at 20 ms but the server stalls until 80, so it is done at 82. Both recorders get 62 ms; so far they agree.
3. Request 3 was planned for 30 ms. sleep_until returns immediately because it is already 82. Sent at 82, done at 84. Naive records 2 ms; fixed records 84 - 30 = 54 ms.
4. The loop keeps catching up 2 ms at a time. Request 9 (planned 90) is sent at 94, done at 96: naive 2 ms, fixed 6 ms. Request 10 is back on schedule.
5. After 12 requests. naive: eleven 2 ms samples and one 62 ms (median 2). This loop catches up instead of skipping slots, yet the stall is still one sample. fixed: matches the open-loop users (median 14 ms, 7 of 12 over 10 ms).

> **key:** Latency = completion time minus *intended* start time. The intended start comes from a load plan that does not depend on how fast the server answers.

wrk2's README shows the effect on a real Apache server at 2,000 requests per second with 100 connections. It reports both its corrected histogram and an uncorrected one (`--u_latency`). On a quiet run the uncorrected p99 was 5.43 ms against 10.52 ms corrected, about 2x. In a second run the author paused the server process for about 1.4 seconds with Ctrl-Z, the terminal key that suspends a running process until it is resumed.

**Animation: wrk2 README, run with a 1.4 s pause (2000 req/s)**
1. Uncorrected (measured from actual send): p50 3.02 ms, p90 4.87 ms, p99 6.04 ms. Only p99.9 (1410 ms) hints at the pause.
2. Corrected (from intended send): p50 8.61, p90 11.77, p99 1270 ms, p99.9 1420 ms. The p99 is 210x the uncorrected one.

Sometimes you cannot control sending, for example when instrumenting an existing loop that samples every 10 ms. **HdrHistogram** (the High Dynamic Range histogram from lesson 5, which wrk2 uses for lossless recording) offers `recordValueWithExpectedInterval(value, interval)`. If a value exceeds the expected interval, it also records the samples that would have been taken during that time, each one interval smaller, down to the interval itself.

```
// HdrHistogram AbstractHistogram.java (recording with an expected interval)
recordSingleValue(value);
if (expectedIntervalBetweenValueSamples <= 0)
    return;
for (long missingValue = value - expectedIntervalBetweenValueSamples;
     missingValue >= expectedIntervalBetweenValueSamples;
     missingValue -= expectedIntervalBetweenValueSamples) {
    recordSingleValue(missingValue);
}
```
*The back-fill loop from the HdrHistogram Java source.*

**Animation: Back-filling the 62 ms sample with interval 10 ms**
1. Top row: what the users planned at 20, 30, ..., 90 ms actually waited. A naive recorder holds only the one 62 ms sample from the stalled request.
2. recordValueWithExpectedInterval(62, 10) adds 52, 42, 32, 22 and 12, stopping before 2 because 2 is below the interval. Six samples in place of one.
3. Close to the truth but not identical: the back-fill assumes each missing request would have finished at 82 ms, when the stalled request returned, ignoring their own service time and queueing. It is an estimate, which is why a real load plan is better.

HdrHistogram also matters for recording itself. It keeps counts in buckets whose width scales with the value, configured by a number of significant digits. The README's example tracks 1 microsecond to 1 hour at 3 significant digits (each value quantized to within 0.1%) in a fixed footprint of around 185 KB, so you can record every request instead of sampling, and still read any percentile afterwards.

How the buckets get that guarantee is in `AbstractHistogram.java`: 3 digits needs 2 x 10^3 = 2,000 distinct steps, rounded up to a power of two, 2,048 **sub-buckets**. Bucket 0 counts 0 to 2,047 exactly. Each later bucket covers twice the range of the one before with steps twice as wide, and uses only its top 1,024 sub-buckets, because its lower half is already covered.

**Animation: HdrHistogram buckets at 3 significant digits (values in us)**
1. Each bucket starts where the last one ended and doubles the step width. Bucket k (k at least 1) starts at 1,024 x 2^k and steps by 2^k, so the step is at most 1/1,024 of the value: under 0.1% error at every scale.
2. Record 1,234 us. It is below 2,048, so it lands in bucket 0, sub-bucket 1,234, step width 1: stored exactly.
3. Record 12,345 us. Bucket 3 (8,192 to 16,383), sub-bucket 12,345 >> 3 = 1,543, step 8. It is counted as 12,344 to 12,351, an error under 0.07%.
4. Record 1,234,567 us (1.23 s). Bucket 10 starts at 1,048,576 with step 1,024; the value is counted as 1,233,920 to 1,234,943, again under 0.1% off. The 1 us to 1 hour range needs 22 buckets: (22 + 1) x 1,024 longs = 184 KiB.
5. Merging: two hosts with the same settings have identical bucket boundaries, so the merged histogram is just A's counts plus B's counts, slot by slot. Any percentile of the merge is then as precise as either input.
6. A + B, slot by slot: 1,200, 100, 37, 14, 6, 1. Percentiles cannot be merged, but counts in shared buckets can, which is why lesson 8 says to merge histograms, never percentiles.

> **tip:** wrk2's README notes its latencies are accurate to about plus or minus 1 ms because of OS sleep granularity, and that it spends the first 10 seconds of a run calibrating (each thread measures the mean latency and picks how often to sample its rate), so runs shorter than 10 to 20 seconds are unreliable. How long to run, at which rates and with which arrivals is lesson 7.

**Quiz:** With 3 significant digits, a value of 5,000 us lands in bucket 2 (4,096 to 8,191). What is its step width, and what is the worst relative error for values in that bucket?
A. Width 1, error 0
B. Width 2, error under 0.05%
C. Width 4, error under 0.1%
D. Width 4,096, error up to 100%

*Answer:* C. Width 4, error under 0.1%. Bucket k steps by 2^k, so bucket 2 steps by 4. The smallest value in the bucket is 4,096, so the error is at most 4 / 4,096 = 1/1,024, just under 0.1%. Every bucket keeps the same ratio, which is what 3 significant digits means.

**Quiz:** Spot the bug in this load loop: `t0 = now(); send(req); resp = recv(); hist.record(now() - t0)` run back to back on 16 connections.
A. It records in milliseconds instead of microseconds
B. It measures from actual send time on closed-loop connections, so requests delayed while the connection was blocked are never counted
C. It should use the mean instead of a histogram
D. Nothing, 16 connections make it open-loop

*Answer:* B. It measures from actual send time on closed-loop connections, so requests delayed while the connection was blocked are never counted. Each connection only sends after the previous reply, and t0 is taken at actual send. Time a request spent waiting to be sent during a stall is invisible. Fix: drive sends from a rate plan and record now() minus the intended send time.

**Quiz:** You can only sample a queue's latency once every 100 ms from a monitoring thread that blocks while sampling. One sample reads 1,050 ms. With recordValueWithExpectedInterval(1050, 100), how many values are recorded in total?
A. 1
B. 10
C. 11
D. 105

*Answer:* B. 10. It records 1050, then 950, 850, ..., 150: the loop continues while the value is at least 100, so it stops before 50. That is 1 + 9 = 10 values.

## Lesson 7: How many samples, which arrivals, which rates: designing a load test

Lesson 1's 20-sample p99 was simply the maximum. How many samples make a percentile trustworthy? Recall confidence intervals from the probability course. For a percentile there is a neat one that assumes nothing about the distribution's shape, only independent samples: the number of samples that fall below the true p99 is a binomial count with n trials and success chance 0.99. So with 95% confidence the true p99 lies between two **order statistics**, the samples at two particular ranks of the sorted data.

$$
j \approx \left\lfloor nq - \eta\sqrt{nq(1-q)} \right\rfloor, \qquad k \approx \left\lceil nq + \eta\sqrt{nq(1-q)} \right\rceil + 1, \qquad \eta = 1.96
$$
*Ranks of the lower and upper bound, from the Lancet paper (Kogias, Mallon and Bugnion, USENIX ATC 2019). eta = 1.96 gives 95% confidence. Their example: n = 10,000 and q = 0.99 give ranks 9,880 and 9,921.*

```
from math import lgamma, log, exp
def ci_ranks(n, q, conf=0.95):
    # X = number of samples below the true q-quantile ~ Binomial(n, q)
    a, cdf, acc = (1 - conf) / 2, [], 0.0
    for i in range(n + 1):
        acc += exp(lgamma(n+1) - lgamma(i+1) - lgamma(n-i+1)
                   + i*log(q) + (n-i)*log(1-q))
        cdf.append(acc)
    lo = max(j for j in range(1, n + 1) if cdf[j-1] <= a)
    hi = [k for k in range(1, n + 1) if 1 - cdf[k-1] <= a]
    return lo, (min(hi) if hi else None)   # None: above the maximum
for n, q in [(1000, .99), (10_000, .99), (100_000, .99),
             (1000, .999), (30_000, .999), (100_000, .999)]:
    lo, hi = ci_ranks(n, q)
    top = "the maximum and beyond" if hi is None else f"{hi:,}"
    print(f"n={n:>7,} q={q}: 95% CI from rank {lo:,} to {top}")
```
*Exact binomial version. Output: n = 1,000, q = 0.99: ranks 983 to 997. n = 10,000: 9,880 to 9,920. n = 100,000: 98,938 to 99,062. q = 0.999 at n = 1,000: rank 997 to beyond the maximum. n = 30,000: 29,959 to 29,981. n = 100,000: 99,880 to 99,920.*

**Animation: The 21 slowest of 1,000 samples (ms), and where p99 can be**
1. Ranks 980 to 1,000 of 1,000 samples drawn from an exponential with mean 5 ms (the M/M/1 response time at rho 0.8, S = 1 ms), whose true p99 is 23.0 ms. Nearest rank puts p99 at rank 990: 23.9 ms.
2. The 95% confidence interval runs from rank 983 to rank 997: somewhere between 21.7 and 30.3 ms. The sample cannot tell those values apart.
3. A second run of 1,000 from the same distribution: p99 is 21.8 ms and the interval is 20.7 to 30.1 ms. Both are honest. In 400 simulated runs of 1,000, the middle 95% of p99 estimates ran from 19.9 to 25.7 ms.

Notice the pattern: what matters is the number of samples *beyond* the percentile, $n(1-q)$. That count is roughly Poisson, so its 95% range is about plus or minus 2 times its square root. With 100 samples beyond, the bound ranks sit about 20 samples either side, which is why 10,000 samples pin p99 to a few percent. A rule of thumb follows: collect at least $100/(1-q)$ samples, so 10,000 for p99 and 100,000 for p99.9. With only 1,000 samples, the upper bound of p99.9 is not even in the data.

**Animation: How the p99 confidence interval narrows with more samples**
1. Exponential latencies with mean 5 ms (true p99 23.0 ms). Normal approximation: at n = 1,000 the interval is about 20.6 to 27.8 ms; at 10,000 about 22.1 to 24.1 ms.
2. The width shrinks like $1/\sqrt{n(1-q)}$, the square root of the number of samples beyond p99. Ten times the run length buys about three times the precision; at 1 million samples the interval is about 22.9 to 23.1 ms.

> **warn:** The interval assumes independent samples, and queueing breaks that: two requests queued back to back are correlated, because the second waits for the first. Lancet checks autocorrelation and measures only a random subset of requests (starting at 1 in 5) until samples look independent. Correlated samples make the true uncertainty wider than the formula says.

**Which arrivals.** wrk2 sends at a constant throughput, a fixed schedule; its README notes that stochastic arrival models would need a more detailed plan to know each intended start time. Real traffic is bursty, and lesson 2 showed bursts are where queueing comes from, so a fixed schedule can understate the tail. Lancet lets the user pick the inter-arrival distribution (Poisson is the typical choice) and runs an Anderson-Darling test on the actual send times to confirm the generator really produced it.

**Which rates, and how long.** A procedure that follows from this course:

1. Warm up and throw the warm-up away. Lancet decides when with a stationarity test (Augmented Dickey-Fuller) on the latency series instead of a fixed time.
2. Sweep the offered load from low to past the expected capacity, one rate per run.
3. At every rate, check that the achieved rate equals the offered rate (within the arrival count's own noise: 804 against 800 is fine). If it falls short, the result is a capacity limit, not a latency.
4. Record every request into a histogram, measured from intended start.
5. Plot p50, p99 and p99.9 against achieved throughput and find the knee.
6. Report each percentile with its sample count, and its interval if you have it.

Here is that procedure at a scale a laptop can run: a single-worker UDP server on localhost whose service time is exponential with mean 1 ms (an M/M/1 queue by construction), driven by a small open-loop generator, 10 seconds per rate, one run at a time. For an HTTP server the equivalent wrk2 run would be `wrk -t2 -c100 -d60s -R2000 --latency http://127.0.0.1:8080/` (wrk2 builds a binary named wrk; this command was not run for this lesson).

```
# Open-loop generator (core of loadgen.py). Poisson arrivals; a separate
# receiver process records replies, so slow reading cannot delay sends.
c = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
c.connect(("127.0.0.1", 9901))      # tiny server started locally
if os.fork() == 0:                    # receiver process
    c.settimeout(3.0); lat = []
    try:
        while True:
            intended, = struct.unpack("d", c.recv(64))
            lat.append((time.perf_counter() - intended) * 1e3)
    except socket.timeout:
        pass                          # (then sends lat to the parent and exits)
t0 = t = time.perf_counter()
while t - t0 < secs:
    t += rnd.expovariate(rate)        # next INTENDED send time
    while time.perf_counter() < t:    # spin: sleep is too coarse
        pass
    c.send(struct.pack("d", t))      # the server echoes t back
```
*Excerpt. The server is 15 lines: recvfrom, spin for an exponential service time, echo the datagram back. Spinning, not sleeping, keeps service times accurate.*

```
offered  300/s achieved  299/s n  2989 load 0.30 | p50    1.1 p99    6.1 p99.9    9.9 | p99 1st/2nd half    6.4    5.9
offered  500/s achieved  500/s n  5005 load 0.50 | p50    1.4 p99    9.0 p99.9   11.6 | p99 1st/2nd half    9.5    8.3
offered  700/s achieved  697/s n  6972 load 0.70 | p50    2.3 p99   15.4 p99.9   20.5 | p99 1st/2nd half   16.1   14.9
offered  800/s achieved  804/s n  8045 load 0.80 | p50    3.9 p99   22.6 p99.9   27.8 | p99 1st/2nd half   24.0   17.2
offered  900/s achieved  905/s n  9060 load 0.91 | p50   10.2 p99   55.9 p99.9   60.5 | p99 1st/2nd half   58.2   36.1
offered 1100/s achieved  986/s n 11140 load 1.10 | p50  599.5 p99 1297.2 p99.9 1309.0 | p99 1st/2nd half  600.1 1302.6
```
*Real output, one run per line. At offered loads 0.3, 0.5, 0.7 and 0.8 with S = 1 ms, M/M/1 predicts p99 of 6.6, 9.2, 15.4 and 23.0 ms; measured 6.1, 9.0, 15.4 and 22.6. At 905 per second achieved it predicts 48 to 61 ms for S of 1.00 to 1.02 ms; measured 55.9.*

**Animation: Latency versus throughput: model curves and measured points**
1. Measured p99 from the sweep (points) against the M/M/1 curve for S = 1 ms. The server tracks the model closely up to 80% load. At 905 per second the curve is so steep that S of 1.00 to 1.02 ms predicts 48 to 61 ms; measured: 55.9 ms.
2. The knee is the useful output: from 300 to 700 per second p99 goes from 6 to 15 ms; from 700 to 905 it more than triples, to 56 ms. A capacity claim is a throughput with a latency target, such as 800 per second at p99 under 25 ms.

The last line is past capacity: 1,100 offered, 986 achieved. Its p99 of 1,297 ms is not a property of the server. The queue grew for the whole run (p99 was 600 ms in the first half and 1,303 ms in the second), so a longer run would report a larger number. The honest report is "capacity is about 1,000 per second"; Lancet, in such cases, reports that the tail cannot be measured instead of printing a number.

Arrivals matter as the model says. The same server at 800 per second with evenly spaced sends gave p99 12.5 ms (the D/M/1 model, fixed gaps with exponential service, predicts 12.4); a Poisson rerun at the same rate gave 23.7 ms (the sweep's run gave 22.6, a run-to-run difference inside the interval). The 900 per second run shows correlation at work: its two halves had p99 58.2 and 36.1 ms, a far bigger gap than independent samples would give.

> **tip:** The load generator can lie too. A first draft of the generator above read replies in a thread of the same process that was spinning on send times; it reported a p50 of 8.3 ms at 45% load, where the model expects about 1.3 ms. Moving the receiver into its own process fixed it. Lancet uses separate latency agents with busy polling or NIC hardware timestamps for the same reason.

**Quiz:** A 60 second run at 500 requests per second reports p99.9 = 12 ms. Build B's run reports 13 ms. How much evidence is that?
A. Very little: 30,000 samples leave 30 beyond p99.9, and its 95% interval spans ranks 29,959 to 29,981 (between the 42nd and 20th slowest samples), so a 1 ms difference is likely noise
B. Strong: 30,000 samples is plenty for any percentile
C. None at all: percentiles above p99 can never be measured
D. Strong, as long as both runs used HdrHistogram

*Answer:* A. Very little: 30,000 samples leave 30 beyond p99.9, and its 95% interval spans ranks 29,959 to 29,981 (between the 42nd and 20th slowest samples), so a 1 ms difference is likely noise. Only n(1 - q) = 30 samples lie beyond p99.9, so its interval is wide. Collect far more samples (100,000 or more for p99.9), repeat runs, and compare builds with a significance test; the optional oss-performance-prs course (not a prerequisite) covers those tests.

**Quiz:** Offered 2,000 requests per second, achieved 1,700, p99 = 3.1 s and still rising at the end of the run. What should the report say?
A. p99 at 2,000 per second is 3.1 s
B. p99 at 1,700 per second is 3.1 s
C. The run is invalid and should be discarded with no conclusion
D. The system saturates at about 1,700 per second; above that latency grows with run length, so no stable p99 exists at 2,000

*Answer:* D. The system saturates at about 1,700 per second; above that latency grows with run length, so no stable p99 exists at 2,000. When achieved is below offered, the backlog grows for the whole run and the p99 depends on how long you ran. That is a capacity result, which is useful: report the saturation throughput, and measure latency at rates below it.

**Quiz:** Two load tests hit the same server at the same average rate: one sends on a fixed schedule, the other with Poisson arrivals. Which reports the higher p99, and why?
A. The fixed schedule, because it never pauses
B. They match, because utilization is the same
C. Poisson, because random gaps include bursts that briefly exceed capacity and build queues
D. Poisson, because it sends more requests in total

*Answer:* C. Poisson, because random gaps include bursts that briefly exceed capacity and build queues. Utilization is equal, but Poisson arrivals bunch up, and bursts are what create queueing. On the local M/M/1 server at 800 per second, fixed spacing gave p99 12.5 ms and Poisson 23.7 ms.

## Lesson 8: Taming the tail: hedged requests and honest reporting

Measuring the tail correctly is half the job. *The Tail at Scale* argues that in large shared clusters you cannot eliminate every source of variability: shared resources, background daemons, garbage collection (both language GC and SSD garbage collection, where a solid-state drive, which must erase whole flash blocks before rewriting them, copies the still-valid data out of a block and erases it in the background), maintenance like log compaction (storage systems that append writes to log files periodically merge and rewrite those files to drop overwritten entries, a burst of disk work), power management, and queueing at many layers. Instead, build **tail-tolerant** systems that make a predictable whole out of less predictable parts.

First, reduce variability where you can. The paper lists keeping low-level queues short so higher-level priority policies take effect, splitting long requests into smaller ones to avoid head-of-line blocking (a long request at the front of a queue holding up every short request behind it), and throttling or synchronizing background work. For wide fan-out, running background activity in a brief burst on all machines at once slows only the requests in that burst, instead of having some machine always busy and stretching every request's tail.

Second, work around it with replicas. A **hedged request** sends the request to one replica and, if no reply arrives within a short delay, sends a copy to another replica and takes whichever answers first, cancelling the rest. Waiting until the 95th-percentile expected latency before hedging limits extra load to about 5%.

**Animation: A hedged request**
1. The client sends the request to its preferred replica, A, and starts a timer at the hedge delay (here 15 ms in our toy model).
2. A happens to be in a slow episode (GC, a busy disk). The timer fires with no reply, so the client sends a copy to B.
3. B answers 10 ms later, at 25 ms total. The client uses it and cancels A's copy so it stops wasting work.

Let us quantify it with a simplified toy model: each replica answers in 10 ms with probability 0.99 and in 1,000 ms with probability 0.01, independently. Hedge after 15 ms. A single request is now slow only if both replicas are slow: probability $0.01^2 = 0.0001$. Otherwise it takes 10 ms (99%) or 25 ms (0.99%). Only the 1% of requests that miss the deadline send a second copy, so extra load is 1%.

**Predict:** Put that hedged leaf behind a fan-out of 100. Without hedging, 63% of user requests are slow, so even the median is 1,000 ms. What is the user p99 with hedging?

*Answer:* Each leaf is now slow with probability 0.0001, so P(any of 100 slow) = $1 - 0.9999^{100} \approx 0.0099$. That is just under 1%, so p99 drops to **25 ms**. But p99.9 is still 1,000 ms: hedging pushes the tail out, it does not remove it.

**Animation: Toy model: fan-out of 100, with and without hedging**
1. No hedging: only 36.6% of user requests avoid every slow leaf, so p50, p90, p99 and p99.9 are all 1,000 ms.
2. Hedging at 15 ms (1% extra requests): p50, p90 and p99 are 25 ms, p99.9 is still 1,000 ms. Simplified: real slow episodes are often correlated across replicas, which weakens the gain.

The paper reports a real benchmark: reading 1,000 keys spread over 100 BigTable servers (BigTable is Google's distributed storage system for large tables of rows), hedging after 10 ms cut the 99.9th-percentile latency from 1,800 ms to 74 ms while sending just 2% more requests. A refinement, **tied requests**, enqueues the request on two servers at once and lets whichever starts first tell the other to cancel.

The paper's other techniques, one line each:

- **Micro-partitions**: many more partitions than machines (a BigTable machine manages 20 to 1,000 tablets, BigTable's row-range partitions), so load moves in small steps; with 20 per machine, load can be shed in roughly 5% increments.
- **Selective replication**: extra copies of items likely to be hot, such as popular documents in web search.
- **Latency-induced probation**: stop sending to a slow machine, keep sending it shadow requests to watch its latency, and bring it back once it recovers.
- **Good enough**: answer once an acceptable fraction of leaves has replied, and skip nonessential parts (ads, spelling correction) that are late.
- **Canary requests**: send a request to one or two leaves first and fan it out only after they answer, so a request that crashes servers cannot take down thousands.

**Predict:** Replicas run at 90% utilization with 1 ms mean service time, so lesson 2's M/M/1 model puts their p99 at 46 ms. With no spare capacity, what does a 5% hedge do to the replicas' own p99?

*Answer:* Load becomes 0.9 x 1.05 = 0.945, and p99 becomes $\ln 100 \times 1 / (1 - 0.945) \approx 84$ ms, nearly double. The same 5% at 50% utilization moves load to 0.525 and p99 from 9.2 to 9.7 ms. The paper's few-percent cost is cheap only with headroom; near the knee, extra requests feed the very queueing they try to escape.

> **warn:** Percentiles do not average. Server X serves 900 requests all at 10 ms (p99 10 ms); server Y serves 100 requests, 20 of them at 400 ms (p99 400 ms). The average of the two p99s is 205 ms, but the combined 1,000 requests have p99 = 400 ms: 20 slow requests is 2% of the total. Sum histogram counts instead; the observability-metrics-traces course, which builds on this one, covers bucket layouts, histogram_quantile interpolation error and SLO (service level objective) burn-rate alerts.

> **key:** Honest tail reporting: record every request into a mergeable histogram (HdrHistogram or bucketed histograms), measure from intended start under a load plan, merge histograms rather than percentiles across machines, and report several high percentiles plus the max, with the sample count.

**Quiz:** Your team wants a fleet-wide p99 dashboard. Each of 40 hosts exports its own p99 every minute. What should you do?
A. Average the 40 p99 values, weighting by request count
B. Take the maximum of the 40 p99 values, which is exactly the fleet p99
C. Export histogram bucket counts from each host, sum them, and compute p99 from the merged histogram
D. Take the median of the 40 p99 values to ignore outlier hosts

*Answer:* C. Export histogram bucket counts from each host, sum them, and compute p99 from the merged histogram. Percentiles are not additive; neither the weighted mean nor the max of per-host p99s equals the fleet p99 in general. Summed histogram counts describe the combined distribution, so the percentile computed from them is right up to bucket resolution.

**Quiz:** Hedging after the p95 expected latency costs about 5% extra load. Why not hedge immediately (send to two replicas at time 0) to cut the tail further?
A. It would double the load, raising queueing and utilization so much that latency for everyone can get worse
B. It is forbidden by TCP
C. It would not reduce latency at all
D. Replicas cannot answer the same request twice

*Answer:* A. It would double the load, raising queueing and utilization so much that latency for everyone can get worse. Sending every request twice doubles the work. Higher utilization lengthens queues, and lesson 2 showed the tail grows like 1/(1 - utilization). Waiting for a high-percentile delay hedges only the requests likely to be stuck, giving most of the benefit for a few percent extra load; tied requests with cancellation are another way to keep the overhead small.

**Quiz:** A colleague says: 'Our load test with wrk2 at 5,000 requests per second shows p99 = 900 ms but production p99 at the same traffic is 20 ms, so wrk2 must be broken.' What is the most likely explanation to check first?
A. HdrHistogram rounds values up by 45x
B. Production percentiles are always lower than test percentiles
C. wrk2 sends requests twice
D. wrk2 measures from intended send times, so if the server cannot sustain 5,000 req/s, queueing builds up and is honestly reported; check that the achieved rate matched the target

*Answer:* D. wrk2 measures from intended send times, so if the server cannot sustain 5,000 req/s, queueing builds up and is honestly reported; check that the achieved rate matched the target. If the requested rate exceeds what the system can serve, the backlog grows during the run and every request's latency since its intended time keeps rising. Compare the reported Requests/sec to the -R target and check the test setup (for example, one client machine as bottleneck) before blaming the tool.

## Sources

- [Dean and Barroso, The Tail at Scale (CACM 2013)](https://www.barroso.org/publications/TheTailAtScale.pdf)
- [wrk2 README: constant throughput and coordinated omission (Gil Tene)](https://github.com/giltene/wrk2)
- [HdrHistogram README (Java)](https://github.com/HdrHistogram/HdrHistogram)
- [HdrHistogram AbstractHistogram.java source](https://raw.githubusercontent.com/HdrHistogram/HdrHistogram/master/src/main/java/org/HdrHistogram/AbstractHistogram.java)
- [HdrHistogram project site](http://hdrhistogram.org/)
- [Schroeder, Wierman, Harchol-Balter: Open Versus Closed, A Cautionary Tale (NSDI 2006)](https://www.usenix.org/legacy/event/nsdi06/tech/full_papers/schroeder/schroeder.pdf)
- [Prometheus docs: Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- [Li, Sharma, Ports, Gribble: Tales of the Tail (SoCC 2014)](https://drkp.net/papers/latency-socc14.pdf)
- [Kogias, Mallon, Bugnion: Lancet, a self-correcting latency measuring tool (USENIX ATC 2019)](https://www.usenix.org/conference/atc19/presentation/kogias-lancet)
- [M/M/1 queue: response time distribution (Wikipedia)](https://en.wikipedia.org/wiki/M/M/1_queue)
- [Pollaczek-Khinchine formula (Wikipedia)](https://en.wikipedia.org/wiki/Pollaczek%E2%80%93Khinchine_formula)
