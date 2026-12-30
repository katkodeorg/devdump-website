# Calling LLM APIs at scale: concurrency, rate limits, retries, caching

Run thousands of LLM calls fast without tripping limits: bounded concurrency, RPM and TPM limiters, backoff with jitter, timeouts, breakers and failover, caching, batch jobs, idempotent pipelines, measured on a mock API.

Applied AI · Core · 10 lessons · about 165 minutes · https://devdump.katkode.com/courses/async-batching-caching

Why it matters: Batching and caching apply to calling LLM APIs at volume.

Prerequisites: [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md)

## What you will learn

- Explain why a sequential loop is too slow and an unbounded gather too fast, and size a semaphore or worker pool from latency and a limit
- Trace a token bucket admitting, throttling and refilling, and contrast rejecting with waiting on the client
- Build an RPM plus TPM limiter with token estimates, header feedback and adaptive throttling, and share a limit across workers
- Write a retry loop that honors Retry-After and otherwise uses capped exponential backoff with full jitter, under a retry budget
- Choose timeouts for long and streamed calls, add a circuit breaker, and decide when to fail over or hedge and what it costs
- Compute how cache hit rate changes cost and latency, and build a versioned persistent cache with single-flight dedupe
- Run a batch job end to end: submit, poll, sort result types, resubmit and reconcile by custom_id
- Measure a full client against a simulated API: throughput versus concurrency, 429s, retries, cost and safe restarts

## Lesson 1: Why a plain loop is too slow and a plain gather is too fast

Suppose you must label 1,000 support tickets with an LLM, using the structured output prompts from the prerequisite course. Each call spends almost all of its time waiting: the request travels to the provider, the model generates tokens, the response travels back. Your program does a few milliseconds of work per call and then sits idle.

Python's standard library for this kind of waiting is `asyncio`. A function written with `async def` is a coroutine: at each `await` it pauses while its request is on the network, and the **event loop**, a scheduler running on one thread, resumes another coroutine that is ready. Anything you can `await` is an **awaitable**; a **task** is a coroutine handed to the event loop so it runs concurrently with the others.

A plain `for` loop that awaits each call in turn wastes that idle time, because nothing else is running while it waits. With a mean latency of about 1.68 s (the six simulated calls below total 10.1 s, and 10.1 / 6 is about 1.683 s), 1,000 calls take about 1,683 s, roughly 28 minutes.

The opposite mistake is to fire all 1,000 at once with `asyncio.gather`. `gather` runs every awaitable concurrently and returns results in the same order as the inputs. Nothing limits how many are in flight, so the provider sees a sudden spike, rejects most of it with HTTP **429 Too Many Requests**, and you pay for the rejected attempts in wasted time and retries.

What you want is **bounded concurrency**: keep a fixed number $C$ of requests in flight, starting a new one as soon as one finishes.

The standard tool is `asyncio.Semaphore`. The Python docs describe it as an internal counter: `acquire()` decrements it, `release()` increments it, and when `acquire()` finds the counter at zero it blocks until some other task releases. Each unit of that counter is a **permit**: `Semaphore(C)` starts with C permits, so at most C tasks can hold one at a time. Writing `async with sem:` acquires on entry and releases on exit, even if the body raises.

Create one task per item, but put the semaphore *inside* the task around the API call. All tasks exist, yet only $C$ of them are past the gate at any moment.

**Animation: Six calls: one at a time versus a semaphore of 3**
1. Sequential loop: each call waits for the previous one. Latencies 1.6, 1.3, 2.3, 1.1, 2.1 and 1.7 s add up to 10.1 s, and the CPU is idle almost the whole time.
2. Semaphore(3): calls 1 to 3 acquire the three permits at t = 0. Calls 4 to 6 are already created as tasks but block in acquire because the counter is zero.
3. At 1.3 s call 2 finishes and releases its permit, so call 4 starts in that slot. A permit is handed over the moment one frees up.
4. Call 1 frees a slot at 1.6 s (call 5 starts) and call 3 at 2.3 s (call 6 starts). Everything is done at 4.0 s instead of 10.1 s, and never more than 3 requests were in flight.

```
import asyncio

sem = asyncio.Semaphore(3)          # at most 3 calls in flight

async def label(client, ticket):
    async with sem:                  # acquire, release on exit
        async with asyncio.timeout(60):   # Python 3.11+
            return await client.classify(ticket)

async def label_all(client, tickets):
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(label(client, t)) for t in tickets]
    return [t.result() for t in tasks]   # same order as tickets
```
*client.classify stands in for your SDK call. TaskGroup and asyncio.timeout were added in Python 3.11.*

Two details in that code matter. `asyncio.timeout(60)` cancels the call if it takes too long and raises `TimeoutError` outside the block, so one hung connection cannot hold a permit forever. `asyncio.TaskGroup` (Python 3.11) awaits every task when the block exits; if one task raises, the docs say the remaining tasks are cancelled and the errors surface together as an `ExceptionGroup`.

> **warn:** `gather` does not cancel siblings on failure. With the default `return_exceptions=False`, the first exception propagates to the caller but the docs state the other awaitables "won't be cancelled and will continue to run". If you want per-item errors without losing the batch, pass `return_exceptions=True` and inspect each result; if one failure should stop everything, use a `TaskGroup`.

How large should $C$ be? **Little's law** from queueing theory (John Little proved it in 1961) says that in steady state, when work arrives and finishes at the same average rate, the number in the system equals the throughput times the time each item spends there. Rearranged, throughput equals the number in flight divided by the time each spends in the system. The intuition: write $\bar L$, read L-bar, for the mean latency, the average time one request spends in flight. Each of the $C$ slots finishes one request every $\bar L$ seconds on average, so together they finish $C / \bar L$ requests per second. A limit of R requests per minute allows R / 60 per second; setting $C / \bar L$ equal to that and solving for $C$ gives the largest safe concurrency, R times $\bar L$ over 60:

$$
\text{throughput} = \frac{C}{\bar{L}} \quad\Longrightarrow\quad C_{\max} = \text{RPM}_{\text{limit}} \cdot \frac{\bar{L}}{60}
$$
*In words: throughput is concurrency C divided by mean latency L-bar in seconds, so the largest C under a requests per minute limit is that limit times L-bar over 60. Requests per minute is one of several limits; the next lesson adds token limits.*

With $\bar L = 1.68$ s and $C = 20$, throughput is 20 / 1.68, about 11.9 requests per second (about 714 per minute) and 1,000 calls take about 84 s instead of 28 minutes. If your allowed rate were an illustrative 600 requests per minute, 600 x 1.68 / 60 is 16.8, so $C$ should stay at 16 or below; a bigger semaphore only produces 429s faster.

> **key:** A semaphore limits **how many** requests are in flight, not **how fast** they start. Concurrency times the inverse of latency gives your request rate, so when latency drops (short prompts, short outputs) the same semaphore sends requests faster. Pair it with a rate limiter, covered next.

Creating one task per item is fine for 1,000 tickets. For a million it is not: every pending task is a live coroutine object waiting on the semaphore. Measured with Python 3.15 and `tracemalloc`: 100,000 tasks blocked on a `Semaphore(20)` held 134.4 MB, about 1,344 bytes each, so a million would need about 1.3 GB before a single call finished.

The alternative is a **worker pool**: a fixed number of worker coroutines pull items from an `asyncio.Queue`. The Python docs describe `Queue(maxsize)`: `put()` waits when the queue is full, `task_done()` marks an item finished and `join()` waits until every item is done. Twenty workers feeding from a queue capped at 1,000 items held 0.03 MB in the same measurement.

```
import asyncio

async def worker(q, client, db):
    while True:
        ticket_id, text = await q.get()
        try:
            label = await client.classify(text)
            db.upsert(ticket_id, label)      # keyed by item id
        except Exception as e:               # one bad item must not
            db.record_error(ticket_id, e)    # kill the worker
        finally:
            q.task_done()

async def run(tickets, client, db, n_workers=20):
    q = asyncio.Queue(maxsize=1000)          # bounded: producer waits
    workers = [asyncio.create_task(worker(q, client, db))
               for _ in range(n_workers)]
    for item in tickets:                      # can be a lazy generator
        await q.put(item)
    await q.join()                            # every item processed
    for w in workers:
        w.cancel()
```
*The number of workers is the concurrency limit, so no semaphore is needed. Results finish out of order, so each one is written with its item id rather than collected into a list by position.*

A third limit hides in your HTTP client: its **connection pool**. [httpx](https://www.python-httpx.org/advanced/resource-limits/) defaults to `max_connections` 100 and `max_keepalive_connections` 20, and raises `PoolTimeout` when a request waits too long for a free connection; [aiohttp](https://docs.aiohttp.org/en/stable/client_advanced.html)'s `TCPConnector` defaults to `limit=100`. A semaphore of 200 over a pool of 100 means half your permits wait inside the client, where their timers may already be running. Keep the pool at least as large as $C$, or let the pool be the limit.

**Quiz:** You wrap 5,000 calls in `asyncio.gather(*[call(x) for x in items])` with no semaphore. Call 37 raises an exception after 0.4 s. What happens to the other calls?
A. They keep running in the background; gather re-raises the first exception to the awaiting code
B. All other calls are cancelled immediately and an ExceptionGroup is raised
C. gather waits for every call to finish, then raises the first exception
D. The event loop stops and the program exits

*Answer:* A. They keep running in the background; gather re-raises the first exception to the awaiting code. With return_exceptions=False, gather propagates the first exception immediately, and the Python docs say the other awaitables are not cancelled. They continue, so you can lose their results and still be throttled by them. Cancelling siblings and raising an ExceptionGroup is TaskGroup behavior.

**Quiz:** Your semaphore is 20 and mean latency is 2.0 s, giving about 600 requests per minute. You add a response cache and 60% of calls now return in 5 ms. What happens to the request rate seen by the provider if you keep the semaphore at 20?
A. It drops to 40% of before, because 60% of calls never reach the provider
B. It stays about the same; the 20 permits now cycle mostly through slow misses, so misses still go out at roughly 20 per 2 s
C. It doubles, because the semaphore is released faster
D. It becomes unpredictable, because cache hits hold permits

*Answer:* B. It stays about the same; the 20 permits now cycle mostly through slow misses, so misses still go out at roughly 20 per 2 s. Hits take 5 ms, so their permits free up almost immediately and are reused by misses. In steady state nearly all 20 permits are held by misses, which still arrive at about C / L = 10 per second. The semaphore caps in-flight work, not rate, so the provider sees about the same rate while total throughput rises. Check the cache before acquiring the semaphore so hits do not consume permits at all.

**Quiz:** You must label 5 million records. Version A creates one task per record behind a Semaphore(50); version B runs 50 workers that pull from an asyncio.Queue(maxsize=2000). Both send at most 50 calls at once. What is the practical difference?
A. None: both keep 50 requests in flight, so memory and speed are the same
B. A is faster because all 5 million tasks are ready to run immediately
C. B is unsafe because workers may process the same record twice
D. A holds millions of pending coroutines in memory (about 1.3 KB each measured here, several GB in total); B holds 50 workers plus at most 2,000 queued items

*Answer:* D. A holds millions of pending coroutines in memory (about 1.3 KB each measured here, several GB in total); B holds 50 workers plus at most 2,000 queued items. Concurrency is the same, but A materializes every pending call as a task waiting on the semaphore. The measurement in this lesson found about 1,344 bytes per pending task, so 5 million is roughly 6.7 GB. B's memory is bounded by the queue size. Each queue item is taken by exactly one get(), so workers do not share records.

## Lesson 2: Rate limits as token buckets: RPM, token limits and headers

Providers limit how much you can send. Both Anthropic and OpenAI measure **requests per minute** (RPM) and **tokens per minute** (TPM). Anthropic splits tokens into input tokens per minute (ITPM) and output tokens per minute (OTPM), per model class; OpenAI documents TPM plus daily limits, requests per day (RPD) and tokens per day (TPD), and others. Limits depend on your account tier and change over time, so read your current values from the console or the response headers rather than hard-coding them.

Exceeding any one of these limits returns **429**, which RFC 6585 defines (RFCs, short for Requests for Comments, are the numbered documents that define Internet standards such as HTTP) as "the user has sent too many requests in a given amount of time".

A per-minute limit does not mean "anything goes within the minute". Anthropic's docs say the API uses the **token bucket** algorithm, so capacity is "continuously replenished up to your maximum limit, rather than being reset at fixed intervals", and they warn that 60 RPM might be enforced as 1 request per second, so a short burst can be rejected.

The bucket's tokens are permission slips, not text tokens: for a requests per minute limit each request takes one, and for a tokens per minute limit each text token in the request takes one. A token bucket has two parameters: a refill rate $r$ (tokens per second) and a capacity $b$. Tokens drip in at rate $r$ and overflow is discarded. A request that needs $n$ tokens is admitted only if at least $n$ are present, and then they are removed.

**Animation: Token bucket: capacity 5, refill 1 token per second**
1. The bucket starts full with 5 tokens. Each request must take one token. Twelve requests will arrive: 8 at t = 0, 3 at t = 2 s, 1 at t = 4.5 s.
2. t = 0: a burst of 8. Requests 1 to 5 each take a token and are admitted, emptying the bucket. Requests 6 to 8 find no token and are rejected with 429.
3. Between 0 and 2 s the bucket refills continuously at 1 token per second, so it holds 2 tokens. Capacity is replenished smoothly, not reset at the top of each minute.
4. t = 2 s: 3 requests arrive. Two take the 2 tokens; request 11 is rejected. Even a modest burst fails when the bucket has not had time to refill.
5. t = 4.5 s: 2.5 seconds of refill gave 2.5 tokens. Request 12 takes one and 1.5 remain. Result: 8 admitted, 4 rejected.
6. Same arrivals with a client-side limiter that waits for a token instead of sending. Start times in seconds: all 12 succeed, the last starts at 7.0 s, and the provider never sees a 429.

$$
\text{admitted}(0,t) \le b + r\,t
$$
*Over any window of length t, a bucket that starts full admits at most its capacity b plus r t one-token requests: it holds at most b tokens when the window opens, at most r t more drip in during the window, and each admission removes one. The capacity is the burst allowance; r is the long-run rate.*

**Animation: Burst allowance: maximum admitted requests over time**
1. With b = 5 and r = 1, you can send 5 immediately, then one per second. The gap between the curves is the burst the bucket absorbs.
2. A larger capacity allows a bigger initial burst but the same long-run slope. Over a long job, only r matters.

The **leaky bucket** is the mirror image. Used as a meter, each request pours fluid into a bucket that drains at a constant rate and a request that would overflow is non-conforming, meaning it breaks the rate and is rejected; implemented with the same parameters this is equivalent to a token bucket. Used as a **queue**, requests wait in the bucket and leave at a fixed rate, which smooths output completely. The client-side limiter in the last scene above behaves like that queue: it delays instead of rejecting.

Token limits are buckets too, but a request draws many tokens at once, so the client must know roughly how many before it sends; lesson 3 shows how (a token counting endpoint or a local estimate, corrected after the call). The providers count differently, and the details matter:

- Anthropic: OTPM counts output tokens actually generated, and the docs say `max_tokens`, the request setting that caps how many output tokens the model may generate, does not factor into OTPM. Only uncached input tokens count toward ITPM, so prompt caching (lesson 7: the provider reuses its work on a repeated start of the prompt) raises effective throughput.
- OpenAI: the limit is based on the larger of `max_tokens` and an estimate from the request size, so an inflated `max_tokens` reserves capacity you never use. Failed requests also count toward the per-minute limit.

Both providers return headers you can use to steer a client-side limiter. Anthropic sends `anthropic-ratelimit-requests-remaining`, `anthropic-ratelimit-input-tokens-remaining` and matching `-limit` and `-reset` headers (reset is an RFC 3339 time, a timestamp written like 2026-11-09T12:00:30Z). OpenAI sends `x-ratelimit-remaining-requests`, `x-ratelimit-remaining-tokens` and `x-ratelimit-reset-*`. A 429 may also carry `retry-after`, the subject of lesson 4. Lesson 3 turns these headers and buckets into code.

> **warn:** Do not cache or replay a 429 as if it were an answer. RFC 6585 says responses with status 429 "MUST NOT be stored by a cache". Also note that a 429 is not always temporary: Anthropic returns 429 without a `retry-after` header when an organization reaches its monthly spend cap, and retrying keeps failing until access resumes.

**Predict:** Your job sends 1,000 short requests. It is far below your token limits, and you run a client-side token bucket set exactly to your RPM. Yet you still see occasional 429s. Name two plausible reasons.

*Answer:* Several things outside your bucket draw on the same server-side bucket. Other processes or workers sharing the organization or workspace limit consume tokens you do not see. Your SDK may be retrying on its own (the Anthropic SDK retries twice by default), so one logical call can be several requests. Anthropic also documents **ramp limits** that can return 429 after a sharp increase in usage, even under your per-minute limits, and recommends ramping traffic up gradually. Finally, if your bucket starts full while the server bucket is partly drained, your first burst can overshoot. Running slightly below the limit and reading the remaining-headers helps.

**Quiz:** An API allows 60 requests per minute using a token bucket with a small capacity. At 12:00:00 you send 60 requests at once. What is the most likely outcome?
A. All 60 succeed because the minute has just started
B. About half succeed because limits are checked every 30 seconds
C. A few succeed (up to the bucket capacity) and the rest get 429, even though you sent only 60 in that minute
D. None succeed because bursts are always rejected

*Answer:* C. A few succeed (up to the bucket capacity) and the rest get 429, even though you sent only 60 in that minute. A token bucket does not reset at the top of the minute. It holds at most b tokens and refills at 1 per second here. A burst larger than b is rejected beyond the capacity. Anthropic explicitly notes that 60 RPM may be enforced as 1 request per second.

**Quiz:** On OpenAI you set `max_tokens` to a very large value "just in case", though responses average 200 tokens. What is the rate-limit effect?
A. None, only generated tokens are counted
B. Each request is counted against the token limit using the larger of max_tokens and the estimated size, so you hit TPM much sooner than your real usage implies
C. The request is rejected with 400 because max_tokens exceeds the response
D. Output becomes slower but the limit is unaffected

*Answer:* B. Each request is counted against the token limit using the larger of max_tokens and the estimated size, so you hit TPM much sooner than your real usage implies. OpenAI's rate-limit guide says the limit is based on the larger of max_tokens and the token count estimated from the request, and advises setting max_tokens close to the expected size. Anthropic documents the opposite for OTPM: max_tokens is not counted, only generated tokens.

## Lesson 3: Build the limiter: RPM and TPM buckets, header feedback, throttling

Lesson 2 described the bucket; now we write it. Start with a tiny case. Your limits are 50 requests per minute and 40,000 input tokens per minute, and you have 10 requests of 5,000 tokens each. The request limit is nowhere near binding, yet the 10 requests carry 50,000 tokens, so a client that only counts requests gets 429s on the last few.

So every call draws from two buckets: one token from a **request bucket** and $n$ tokens from a **token bucket**, where $n$ is the size of that request. The variable size is the hard part: the client has to know $n$ before it sends.

Where does $n$ come from?

- **A counting endpoint.** Anthropic's `messages/count_tokens` takes the same input as a message and returns a count, which its docs call an estimate that can differ slightly from the real usage. They also note that newer models use a tokenizer that produces roughly 30 percent more tokens for the same text, so count against the model you will call.
- **A local estimate.** OpenAI's rate-limit guide says its own limiter estimates tokens from the character count of the request. The lab in this course uses 4 characters per token as its estimate.

Either way, reconcile after the call: the response's usage fields say what was really consumed, and the bucket is corrected by the difference.

Output tokens differ by provider, which changes when you charge them:

- **Anthropic** counts output tokens as they are generated and ignores `max_tokens` for OTPM, so the client debits the actual `output_tokens` after the response.
- **OpenAI** counts the larger of `max_tokens` and the input estimate when the request is admitted, so the client must reserve that amount up front.

Anthropic also says input tokens are estimated at the start of each request and adjusted during it, and that only uncached input counts toward ITPM, so prompt cache reads (lesson 7) cost nothing against ITPM or ramp limits; the request still counts toward RPM.

```
import asyncio, time

class TokenBucket:
    def __init__(self, rate, capacity):
        self.rate, self.capacity = rate, capacity   # tokens/s, max
        self.level, self.t = capacity, time.monotonic()
        self.lock = asyncio.Lock()        # waiters queue in order

    def _refill(self):
        now = time.monotonic()
        self.level = min(self.capacity,
                         self.level + (now - self.t) * self.rate)
        self.t = now

    async def acquire(self, n=1):
        if n > self.capacity:             # could never be admitted
            raise ValueError(f'needs {n}, bucket holds {self.capacity}')
        async with self.lock:
            self._refill()
            if self.level < n:            # sleep exactly the deficit
                await asyncio.sleep((n - self.level) / self.rate)
                self._refill()
            self.level -= n

    def debit(self, n):                   # post-hoc charge or refund
        self._refill(); self.level -= n   # may go negative

    def observe_remaining(self, remaining):
        self._refill()                    # server sees other workers
        self.level = min(self.level, remaining)
```
*Run in this course's lab. acquire computes the wait as deficit / rate instead of polling. The lock makes waiters line up, so the bucket behaves like the queueing limiter from lesson 2's last scene.*

```
rpm  = TokenBucket(rate=1000 / 60, capacity=20)      # illustrative limits
itpm = TokenBucket(rate=400_000 / 60, capacity=40_000)
otpm = TokenBucket(rate=80_000 / 60, capacity=8_000)

async def send(req):
    est = estimate_input_tokens(req)    # count_tokens or chars / 4
    await rpm.acquire(1)
    await itpm.acquire(est)
    await otpm.acquire(0)               # waits only if a debit left it negative
    resp = await api_call(req)
    u = resp.usage
    # cache writes count toward ITPM, cache reads do not (lesson 7)
    itpm.debit(u.input_tokens + u.cache_creation_input_tokens - est)
    otpm.debit(u.output_tokens)         # Anthropic: actual output counts
    return resp
```
*Anthropic-style accounting: reconcile the input estimate and charge output after the call. For OpenAI, acquire the larger of est and max_tokens up front instead. estimate_input_tokens and api_call are placeholders.*

**Animation: Measured: request-only limiter versus request plus token limiter**
1. Mock server: 100 requests/s and 60,000 input tokens/s (time-scaled). 300 requests of 100 to 1,500 tokens, 249,343 tokens in all. Counting only requests drew 43 429s (42 in two reruns).
2. Seconds to finish. The 429s were not just noise: each cost at least the 1 s Retry-After, so the run that respected the token limit finished first, 4.47 s against 4.99 s.

**Shared limits.** Limits are per organization (and optionally per workspace), not per process. In the lab, 4 workers each ran a local bucket at 95 requests/s against one server limit of 100/s, 600 requests in all. Over three runs:

- each bucket at the full 95/s: 187 to 210 429s, 7.1 to 7.4 s;
- each at a quarter, 23.75/s: 10 429s every run, 6.65 to 6.66 s;
- full rate, but lowering the bucket level to the server's `remaining` header after each response: 184 to 197 429s, 6.4 to 7.4 s;
- full rate that halves on every 429 and adds 0.5/s on every success: 20 to 23 429s, 7.8 to 8.7 s.

The header fix failed because it corrects the bucket's *level* once, while each bucket keeps *refilling* at 95/s: four of them still offer 380/s. Feedback has to change the rate. Halving on rejection adapts without knowing the worker count, but it probes and backs off, so it was slower than a known split.

**Animation: Measured: four workers sharing one 100 req/s limit**
1. 429s for 600 requests, one run (three runs: 187 to 210, 10, 184 to 197, 20 to 23). Four buckets that each believe they own the limit send four times too much; the remaining header fixed the level, not the refill rate.
2. Wall time in seconds, same run. Only the quarter split was steady (6.65 to 6.66 s over three runs); the full-rate runs swung between 6.4 and 7.4 s. The adaptive rate needs no coordination but pays for probing (7.8 to 8.7 s).

Several processes or machines can coordinate in two ways. Split the limit: each of $W$ workers gets a bucket at rate $r / W$, simple and correct while $W$ is fixed. Or share one bucket in a central store such as Redis, updated atomically on every acquire, which adapts to any number of workers at the cost of a network round trip per call. Libraries exist for the single-process part: [aiolimiter](https://aiolimiter.readthedocs.io/en/latest/) implements a leaky bucket as `AsyncLimiter(max_rate, time_period=60)`, and `acquire(amount)` takes a weighted amount.

When the server keeps rejecting anyway, Google's SRE book (chapter *Handling Overload*) describes **adaptive throttling** on the client. Each client keeps two counts over the last two minutes: **requests**, everything the application attempted, and **accepts**, the ones the backend accepted. While they are about equal nothing happens. Once requests exceed $K$ times accepts, the client rejects new requests itself, without sending them, with this probability:

$$
p_{\text{reject}} = \max\left(0,\ \frac{\text{requests} - K \cdot \text{accepts}}{\text{requests} + 1}\right)
$$
*From the SRE book. With K = 2, clients keep sending until they make twice as many requests as the backend accepts. A smaller K throttles harder: with K = 1.1 the backend rejects only about one request for every 10 it accepts.*

```
import collections, random, time

class AdaptiveThrottle:
    def __init__(self, K=2.0, window=120.0):
        self.K, self.window = K, window
        self.events = collections.deque()      # (time, accepted 0/1)

    def allow(self):
        now = time.monotonic()
        while self.events and self.events[0][0] < now - self.window:
            self.events.popleft()
        req = len(self.events)
        acc = sum(a for _, a in self.events)
        p = max(0.0, (req - self.K * acc) / (req + 1))
        return random.random() >= p, now

    def record(self, now, accepted):           # call for every attempt,
        self.events.append((now, int(accepted)))   # local rejects too
```
*Local rejections are recorded as attempts that were not accepted, as the book prescribes: as demand grows relative to what the backend accepts, the rejection probability rises.*

**Animation: Measured: backend rejections per second, 4 workers at 4x capacity**
1. No throttling: 4 workers each try 40 requests/s against a backend that accepts 40/s. It rejects 120 every second, and rejecting still costs it work.
2. Adaptive throttling, K = 2 (window shortened to 2 s for a 10 s run). Backend rejections fall to 7 to 15 per second in this run (6 to 19 over three runs) while it still accepts 39 to 41; the clients fail about 110 requests/s locally, at no cost to the server.

The SRE book reports that in large overloads with this scheme, backends end up rejecting about one request for each request they process; this toy run landed below that, so treat the ratio as an order of magnitude, not a law. For an LLM batch job a local rejection should mean *requeue for later*, not *drop*; for interactive traffic it means fail fast with a clear error instead of adding to the overload.

> **key:** A client-side limiter needs two buckets per model (requests and tokens), an input estimate before the call and a correction after it, and a plan for limits shared with other workers: split the rate, share the bucket, or adapt the rate to 429s. Fixing the bucket's level from headers is not enough.

**Quiz:** Your local input-token bucket has capacity 8,000 and refills at 8,000 per minute. A single request arrives with an estimated 9,000 input tokens. What must the limiter do?
A. Wait about 68 seconds until 9,000 tokens have accumulated, then send
B. Take 8,000 tokens now and the remaining 1,000 next minute
C. Send it without acquiring, since the server makes the final decision
D. Fail fast with a clear error (or route it elsewhere, such as splitting the input or a batch job): the bucket can never hold 9,000 tokens, so waiting would never end

*Answer:* D. Fail fast with a clear error (or route it elsewhere, such as splitting the input or a batch job): the bucket can never hold 9,000 tokens, so waiting would never end. The level is capped at capacity, so it never reaches 9,000 and a naive wait loops forever. The lab's TokenBucket raises immediately for that reason. Taking tokens in two parts admits a request the limit cannot hold, and bypassing the limiter just converts the problem into a 429 at the server.

**Quiz:** Three workers share an organization limit of 300 requests per minute. Each runs a local token bucket at 300 per minute and, after every response, sets its bucket level to the `requests-remaining` header if that is lower. 429s barely drop. Why?
A. The remaining header is rounded, so the correction is too small
B. Each bucket still refills at 300 per minute, so together they offer up to 900; correcting the level once does not change the rate
C. Headers are only sent on 429 responses
D. The workers should read the reset header instead, which fixes the problem

*Answer:* B. Each bucket still refills at 300 per minute, so together they offer up to 900; correcting the level once does not change the rate. This is what the lab measured over three runs: 184 to 197 429s with header feedback versus 187 to 210 without, no real change. The level drops, then refills at the full rate. Give each worker a third of the rate, share one bucket, or cut the rate on 429s.

## Lesson 4: Retries that do not stampede: backoff, jitter and Retry-After

A 429, a 5xx server error (a status code from 500 to 599, meaning the server failed; Anthropic uses 529 when its API is temporarily overloaded) or a timeout is often temporary, so retrying is the right reaction. The question is **when**. Retrying immediately adds load exactly when the server is saturated. Retrying after a fixed delay is not much better: if many clients failed at the same moment, they all come back at the same moment.

That synchronized return is a **thundering herd**. It is common with LLM jobs because a single batch run starts hundreds of identical workers at once.

**Retry-After** first. RFC 9110 defines this header as telling the client how long to wait before a follow-up request, as either an HTTP-date or a number of seconds (`Retry-After: 120` means 2 minutes). RFC 6585 says a 429 "MAY include" it. Anthropic's docs say to wait that many seconds when the header is present, and OpenAI's guide treats it as a minimum wait; adding a small random delay on top keeps clients told the same number from returning together.

When there is no header, use **capped exponential backoff**. Marc Brooker's AWS Architecture Blog post defines it as:

$$
\text{sleep} = \min(\text{cap},\ \text{base}\cdot 2^{\text{attempt}})
$$
*Plain capped exponential backoff, from the AWS post: sleep is the smaller of cap and base times 2 to the power attempt. It spaces retries out but every client that failed together computes the same sleep.*

Here attempt counts from 0, base is the first wait and cap is the longest allowed wait. Each failure doubles the wait, which is what makes it exponential: with base 0.1 s it goes 0.1, 0.2, 0.4, 0.8 s, and the cap stops the growth so no client waits unboundedly long.

The fix is **jitter**: add randomness so that clients spread out. The AWS post compares three versions, with `random_between(a, b)` meaning a uniform draw:

- **Full jitter**: sleep = random_between(0, min(cap, base x 2^attempt)).
- **Equal jitter**: temp = min(cap, base x 2^attempt); sleep = temp / 2 + random_between(0, temp / 2).
- **Decorrelated jitter**: sleep = min(cap, random_between(base, previous sleep x 3)).

**Animation: Backoff ceiling and the mean sleep of each scheme**
1. With base 0.1 s and cap 6.4 s the ceiling doubles until attempt 6, then stays flat. Full jitter waits half the ceiling on average, equal jitter three quarters.
2. A lower cap bounds the worst wait. Without jitter, every client still sleeps the exact same amount, so the cap alone cannot break up a herd.

**Predict:** 100 clients hit a server that admits 10 requests per 100 ms window, and all fail at t = 0. With plain exponential backoff (base 0.1 s, cap 6.4 s, no jitter), how many total calls do they make before all succeed, and roughly how long does it take?

*Answer:* Every failed client sleeps the same amount, so the 90 losers come back together at 0.1 s, the 80 losers at 0.3 s, and so on: 10 succeed per round. That is 100 + 90 + 80 + ... + 10 = **550 calls** over 10 rounds. Because the sleeps reach the 6.4 s cap, the last round lands at 25.5 s and the job finishes at **25.6 s**, though the server could have served everyone in 1 s.

**Animation: Arrivals per 100 ms window (server admits 10 per window)**
1. No jitter: 100 clients fail at t = 0 and all sleep exactly 0.1, 0.2, 0.4 s. They return together, 90 then 80 then 70, and each time only 10 fit. The herd stays a herd.
2. Full jitter: each client sleeps a random time in [0, ceiling]. Early retries still collide (some land in the same window), but the load spreads out and quickly falls toward the capacity of 10.
3. Equal jitter keeps half the ceiling fixed and randomizes the other half, so retries still clump in bands (note the empty windows at 0.3 and 0.7 s).
4. Decorrelated jitter draws each sleep from [base, 3 x previous sleep], capped. Its first retries already spread over several windows.

**Animation: Same herd, mean of 50 random runs: total calls and time to finish**
1. Total calls including retries for 100 clients (100 is the minimum). No jitter makes 550, every client retrying in lockstep. Simplified model: one 100 ms fixed window admitting 10 calls, base 0.1 s, cap 6.4 s.
2. Seconds until the last client succeeds. Capacity is 100 per second, so 1.0 s is the floor. No jitter takes 25.6 s because the sleeps grow to the cap while 10 clients at a time drain; jittered schemes finish in about 2 s.

This simplified model uses a fixed-window limiter, which counts calls in fixed 100 ms windows and admits the first 10 in each. It is not the AWS post's simulation, where clients each read a shared record and try to write it back, failing and retrying if another client wrote first, a pattern called optimistic concurrency. In this model all three jittered schemes cut calls by a quarter to a half and finish more than ten times sooner. The AWS post found that full and equal jitter did similar work, equal jitter took noticeably longer, and full versus decorrelated was a close call. The exact ranking depends on the workload; the robust conclusion is **always add jitter**.

**Animation: One client retrying: backoff, then Retry-After**
1. Attempt 0 gets a 429 with no retry-after header, so the client falls back to backoff.
2. Ceiling is min(6.4, 0.1 x 2^0) = 0.1 s. Full jitter picks a uniform sleep in [0, 0.1]: this draw is 0.024 s.
3. Attempt 1 fails again. The ceiling doubles to 0.2 s and the draw is 0.109 s. The ceiling grows exponentially; the actual sleep is random below it.
4. Attempt 2: the 429 now carries retry-after: 3. The server knows when capacity returns, so the client waits 3 s plus a small random 0.311 s so that clients told the same number do not return in sync.
5. Attempt 3 succeeds and is returned. Total waiting was 0.024 + 0.109 + 3.311 = 3.444 s. If all 6 attempts had failed, the loop would stop and raise instead of retrying forever.

> **key:** Retry with: honor Retry-After when present (plus a little randomness); otherwise capped exponential backoff with full jitter; a maximum number of attempts and a total time budget; and retries only for retryable errors (429, 5xx, timeouts), never for billing or quota errors or the other 4xx codes that mean the request itself is wrong (400 Bad Request, 401, 403, 404, 413), which fail the same way again.

> **warn:** Retries nest and multiply. The Anthropic SDK already retries transient failures twice by default with exponential backoff and honors retry-after; OpenAI's guide warns that if you retry yourself, you should disable SDK retries or account for them. Three layers of 3 retries is up to 64 requests for one logical call: each layer makes 1 try plus 3 retries, 4 tries, and every outer try runs the whole inner layer again, so 4 x 4 x 4 = 64.

**Quiz:** A 429 arrives with `Retry-After: 30`. Your backoff ceiling for this attempt would be 0.8 s. What should the client do?
A. Sleep a random time in [0, 0.8] s, since full jitter is best
B. Sleep 0.8 s, then 30 s if the next attempt fails
C. Wait at least 30 s, with a little added randomness, before retrying
D. Ignore the header; it is only used with 503

*Answer:* C. Wait at least 30 s, with a little added randomness, before retrying. Retry-After is the server telling you when capacity will be back. RFC 6585 allows it on 429, Anthropic says to wait that many seconds, and OpenAI treats it as a minimum; a small random delay on top keeps clients from returning in sync. Retrying after 0.8 s just produces another 429 and spends request budget.

**Quiz:** Your 200 workers retry with `sleep = min(cap, base * 2 ** attempt)`. During an incident, graphs show request spikes every few seconds with silence in between. What is the best fix?
A. Lower base so retries happen sooner
B. Raise cap so later retries wait longer
C. Replace the fixed sleep with full jitter: a uniform draw between 0 and that value
D. Add more workers so the backlog clears faster

*Answer:* C. Replace the fixed sleep with full jitter: a uniform draw between 0 and that value. Spikes with silence in between are the signature of synchronized retries. Changing base or cap shifts the spikes but keeps every worker in lockstep. Jitter breaks the synchronization, which is what the AWS post and OpenAI's rate-limit guide recommend. More workers make the herd larger.

## Lesson 5: Timeouts, streaming, circuit breakers and failover

Lesson 1's code wraps every call in `asyncio.timeout(60)`. Picture two calls. One asks for a 3,000-token report; at an illustrative 40 output tokens per second it needs 75 s of honest work, so the timeout kills it at 60 s and a retry pays for it again. The other hit a dead connection and will never answer; it holds a permit for the full 60 s. One total timeout is too short for the first and too long for the second.

The fix is to time different things separately, and for long outputs to stream so that progress is visible.

HTTP clients distinguish several timeouts. The httpx docs define four: **connect** (establishing the socket), **read** (the longest wait for the next chunk of the response), **write** (the longest wait to send a chunk) and **pool** (waiting for a free connection from the pool); by default httpx raises after 5 s of network inactivity. On top of those sits a **total deadline** for the whole call, which `asyncio.timeout` gives you.

AWS's Builders' Library article on timeouts, retries and backoff recommends setting a connection timeout and a request timeout on every remote call, choosing the value from the downstream latency distribution: pick an acceptable rate of false timeouts, such as 0.1 percent, and use that percentile, p99.9 (the latency that 99.9 percent of calls beat), plus a reasonable worst-case network latency for clients across the internet. For LLM calls that percentile depends on output length, so size the deadline from `max_tokens`, not from a typical short call.

Anthropic's errors guide recommends streaming or the Message Batches API for long-running requests, especially those over 10 minutes, and warns against a large `max_tokens` without streaming because some networks drop idle connections. Its SDK checks that a non-streaming request is not expected to exceed a 10-minute timeout and sets TCP keep-alive.

With **streaming**, the response arrives as server-sent events (SSE): `message_start`, content deltas, `message_stop`, with `ping` events possibly in between. Two health signals appear: **time to first token** (TTFT) and the **gap between events**. A read timeout of, say, 30 s between events catches a stall within 30 s whatever the total length. Errors can also arrive *inside* a stream that already returned 200, for example an `overloaded_error` event; the Anthropic SDK does not retry those, and OpenAI's guide says not to replay automatically after consuming output.

```
import asyncio

async def consume(stream_lines, idle=30.0, deadline=900.0):
    # stream_lines: an async iterator of SSE lines from your client
    it = stream_lines.__aiter__()
    events = 0
    async with asyncio.timeout(deadline):        # whole call
        while True:
            try:
                line = await asyncio.wait_for(it.__anext__(), idle)
            except StopAsyncIteration:
                return events                     # stream ended
            if line.startswith(b'event: content_block_delta'):
                events += 1
```
*A total deadline plus an idle timeout between events. Both raise TimeoutError. The lab version reads lines from a raw socket against the mock's /v1/stream endpoint.*

**Animation: Measured: which timeout fires on a long stream and a stalled one**
1. Mock stream: first token at 0.25 s, then a delta every 0.05 s, 60 deltas in all (time-scaled). A total timeout of 1.0 s kills a healthy stream after 15 deltas.
2. Same stream with an idle timeout of 0.5 s between events and a 30 s deadline: no gap exceeds 0.5 s, so all 60 deltas arrive and the call completes at 3.32 s.
3. A stream that stalls for 9 s after 5 deltas: the idle timeout fires at 0.97 s instead of waiting for the deadline. The client can retry now rather than 30 s later.

Timeouts handle one slow call. A provider that is down for minutes needs a different tool. Martin Fowler describes the **circuit breaker**: wrap the protected call in an object that counts failures. While **closed**, calls pass through. When failures reach a threshold the breaker **opens** and every call fails immediately without touching the network. After a reset timeout it becomes **half-open** and lets one trial call through: success closes it, failure opens it again. Fowler's example uses a failure threshold of 5.

**Animation: Circuit breaker states**
1. Closed: every call goes to the provider and successes reset the failure count to zero.
2. Five failures in a row: the breaker opens. Calls now fail in microseconds, so callers stop holding permits and the sick provider stops receiving traffic.
3. After the reset timeout, half-open: exactly one trial call is allowed through while the others keep failing fast.
4. The trial succeeds and the breaker closes; had it failed, the breaker would reopen and restart the reset timer.

```
import time

class CircuitOpen(Exception): pass

class CircuitBreaker:
    def __init__(self, threshold=5, reset_timeout=30.0):
        self.threshold, self.reset_timeout = threshold, reset_timeout
        self.failures, self.opened_at, self.trial = 0, None, False

    def state(self):
        if self.opened_at is None: return 'closed'
        if time.monotonic() - self.opened_at >= self.reset_timeout:
            return 'half_open'
        return 'open'

    async def call(self, fn):
        st = self.state()
        if st == 'open' or (st == 'half_open' and self.trial):
            raise CircuitOpen()                 # fail fast
        if st == 'half_open': self.trial = True # one trial call
        try:
            res = await fn()
        except BaseException:               # cancelled trials too
            self.failures += 1; self.trial = False
            if self.failures >= self.threshold or st == 'half_open':
                self.opened_at = time.monotonic()
            raise
        self.failures, self.opened_at, self.trial = 0, None, False
        return res
```
*Run in the lab with threshold 5 and reset_timeout 0.5 s (time-scaled). Counting consecutive failures is the simplest policy; production breakers often use a failure rate over a time window.*

Behind an open breaker you can **fail over** to a second model or provider. Lesson 6 covers when to do it, how to route, health-check and hedge, and what the switch costs: different outputs and request shapes, cold caches, the fallback's own rate limits and paying twice for one request.

AWS's article adds a caution: circuit breakers introduce modal behavior that is hard to test and can add time to recovery; AWS limits retries locally with a token bucket instead. Breakers suit a hard outage with a fallback; budgets suit partial overload.

**Retry budgets** cap how much an outage can multiply traffic. The SRE book uses two: a per-request budget of at most three attempts (1 try plus 2 retries), and a per-client budget that allows a retry only while retries are below 10 percent of requests. In its worst case, when a backend rejects nearly everything, retries grow load to just under 3X with the per-request budget alone and to about 1.1X with both. AWS's article shows why layers matter: AWS calls it "three retries at each layer" but counts 3 tries per layer (first three, then nine), so five layers multiply load on the bottom one by 243 ($3^5$). In this course's convention that is 2 retries per layer; with 3 retries (4 tries) five layers give $4^5$ = 1,024, as in lesson 4's 4 x 4 x 4. Retry at one point in the stack. Retry storms that keep a system down after the trigger is gone, called metastable failures, are taught in depth in the root-cause-analysis course.

**Animation: Measured: a 3 s outage at 100 logical requests per second**
1. Calls reaching provider A during its outage (every call returns 503 from t = 1 s to 4 s). About 300 logical requests arrived; in this run three retries each sent 518 (482 to 518 over three runs), the budget 342, the breaker 39.
2. Requests that finally failed, out of 600. Retries rescue requests that outlast the outage (111 to 120 failed over three runs, versus 302), the budget alone rescues few (301), and the breaker with a healthy fallback rescued all 600: B served 334.

The lab ran each policy for 6 s against two mock providers on 127.0.0.1, sending 100 logical requests per second with a semaphore of 16 and full-jitter backoff (base 0.1 s, cap 1.6 s); "3 retries" means 1 try plus up to 3 retries, at most 4 tries, as in lesson 4. Counts are from one run; reruns moved them by a few percent. The numbers show the tradeoff, not a winner: per-request retries buy success after a short outage by nearly doubling load on a sick provider; a budget protects the provider but gives up on most requests; only a fallback both protects the provider and serves the users, and only if the fallback is healthy and acceptable.

> **warn:** Before retrying, check what the server says about retrying. Anthropic's errors guide says its SDK follows an `x-should-retry` header when present (true or false), and that a 500 should be retried only if that header is not `false`. Without the SDK, honor `x-should-retry` and `retry-after` yourself.

**Quiz:** A streaming call is configured with connect timeout 10 s, idle (read) timeout 30 s between events, and a total deadline of 600 s. The first token arrives after 2 s, then the stream sends nothing for 90 s. What happens?
A. The connect timeout fires, because the server stopped responding
B. Nothing until 600 s, because the stream is still open
C. The idle timeout fires about 32 s after the request started (30 s after the last event)
D. The call succeeds, because a stream that produced a token cannot time out

*Answer:* C. The idle timeout fires about 32 s after the request started (30 s after the last event). The connection was established, so connect is done. The read timeout limits the gap between chunks: 30 s after the last event at 2 s, it raises. That is the point of an idle timeout: a stall is detected in 30 s, not at the 600 s deadline, and the total deadline still protects against a stream that trickles forever.

**Quiz:** Your job sends 50 requests per second to one provider. It goes down for 5 minutes. Each call already retries up to 3 times with jitter, and you have a second provider whose outputs pass your validators. What do you add?
A. A circuit breaker on the first provider that fails over to the second while open
B. More retries per call, since the outage will end eventually
C. A longer total timeout, so calls wait out the outage
D. Remove jitter, so retries line up with the recovery

*Answer:* A. A circuit breaker on the first provider that fails over to the second while open. More retries multiply load on a provider that is down (the lab measured 482 to 518 calls during a 3 s outage from about 300 requests). Longer timeouts just hold permits. A breaker stops sending to the dead provider within a few failures and the fallback serves users; the half-open trial detects recovery.

## Lesson 6: Provider failover: when to switch, hedged requests, what it costs

Lesson 5's breaker diagram ended with an arrow to a **fallback provider**. This lesson is about that arrow. **Failover** means sending the same logical request to a different provider, model or region because the first one cannot answer right now. It is an availability decision: the request was already going to the model you wanted, and you accept a substitute so the user still gets an answer. Choosing a model by how hard the prompt is, a quality and cost decision, is the llm-routing-cascades course; the end of this lesson compares the two.

Failover has four parts: deciding which failures justify it, routing between a primary and a secondary with some signal of health, optionally racing the two to cut slow tails, and paying for the switch: different outputs, prompt and schema changes, cold caches, a second set of rate limits and the risk of paying twice. One trap for the first part: Anthropic's errors page says a 400 `invalid_request_error` also comes back when usage reaches an organization or workspace spend limit you set (the organization's monthly cap from lesson 2 is a 429 instead), so a "400 means fix the request" rule must special-case it.

**Which failures.** Sort each failure into lesson 4's classes, then ask: would a *different provider* do better than *waiting*?

- **Wait, same provider**: a 429 with `retry-after`. A healthy provider is pacing your account; failing over only moves the burst.
- **Fail over**: errors that say the provider is in trouble: 5xx such as Anthropic's 500 `api_error` and 529 `overloaded_error` or OpenAI's 503 `server_is_overloaded`, connection errors, timeouts. One of these is still a retry (lesson 4); fail over once that provider's breaker is open (lesson 5) or the deadline cannot absorb another backoff.
- **Fix, do not fail over**: 400 `invalid_request_error`, 413 `request_too_large` and other 4xx mistakes. The secondary rejects them too.
- **Quota**: Anthropic's spend-cap 429 has no `retry-after` and fails until access resumes (error code `enforced_spend_limit_reached`); [OpenAI's quota 429s](https://developers.openai.com/api/docs/guides/error-codes) (codes such as `credit_balance_exhausted`) say retrying will not help. A second provider bills another account, so fail over and alert.

**Primary and secondary.** The simplest routing is an ordered list: send to the primary, and go to the secondary only when the primary's breaker is open or this attempt failed in a failover class. Keep one breaker per provider (per model and region, if those fail separately), so a sick primary is skipped in microseconds instead of costing every request a timeout. Count failures after any SDK retries, or turn those off (lesson 4): the Anthropic SDK retries 429 and 5xx on its own by default.

The breaker is a **passive** health check, built from real traffic. An **active** check sends a probe on a timer. The SRE book's chapter on cascading failures separates process health checking, which matters to the scheduler, from service health checking, which matters to the load balancer: a probe that only proves the host answers can pass while real generations time out. A realistic probe for an LLM API is a tiny real request, which costs tokens, so many clients use the breaker's half-open trial as the probe. When it succeeds, traffic returns to the primary: **failback**.

**The secondary has limits too.** Failover moves load; it does not remove it. The SRE book's example: cluster A handles 1,000 requests per second; when cluster B fails, requests to A rise to 1,200 per second, which A cannot handle, so its frontends run out of resources, crash or miss deadlines, and successful requests in A dip well below 1,000. The failure spreads instead of being absorbed.

With LLM APIs the secondary's limits are your account's limits there: request and token buckets sized for its normal share, plus guards against sudden jumps (Anthropic's ramp limits from lesson 2; OpenAI documents a 429 with code `slow_down` for a request rate that "increased too quickly"). Anthropic's ramp limit follows your recent peak use of that model, so a secondary that usually idles starts near the floor, and a sudden failover is the jump it rejects. Give each provider its own limiter from lesson 3, sized to that provider's limits, and decide in advance what happens when both are full: queue, shed or degrade. Failback is a sudden jump as well, so bring traffic back gradually.

The lab puts these pieces together against two fake providers on 127.0.0.1, written with the standard library only. Provider A answers its first three requests with 529, stalls for 1.0 s on the next one, then recovers. B is healthy. The client gives each call a 0.3 s timeout, keeps lesson 5's `CircuitBreaker` per provider with threshold 3 and reset timeout 0.5 s, and sends 12 requests one after another; r09 has an empty text, which both mocks reject with 400. Each mock counts the requests it received and the answers it produced, which is what a provider would bill. To keep the log short there is no retry layer: each 529 goes straight to B, as when the deadline cannot absorb another backoff.

```
import asyncio, json

class Provider:                        # fake LLM API on 127.0.0.1
    def __init__(self, name, script=()):
        self.name, self.script = name, list(script)
        self.seen = self.billed = 0     # requests in, answers made

    async def handle(self, reader, writer):
        head = await reader.readuntil(b'\r\n\r\n')
        n = int(head.split(b'content-length: ')[1].split(b'\r\n')[0])
        body = json.loads(await reader.readexactly(n))
        self.seen += 1
        step = self.script.pop(0) if self.script else 'ok'
        if body['text'] == '':                 # malformed request
            status, out = 400, {'type': 'invalid_request_error'}
        elif step == '529':                    # overloaded
            status, out = 529, {'type': 'overloaded_error'}
        else:                                  # 'ok' or 'slow'
            await asyncio.sleep(1.0 if step == 'slow' else 0.05)
            self.billed += 1                   # the work is done: billed
            status, out = 200, {'label': f'{self.name}:{len(body["text"])}'}
        data = json.dumps(out).encode()
        try:
            writer.write(b'HTTP/1.1 %d X\r\ncontent-length: %d\r\n\r\n'
                         % (status, len(data)) + data)
            await writer.drain()
        except ConnectionError:
            pass                               # client left
        writer.close()

async def serve(p):                    # port 0: the OS picks a free one
    srv = await asyncio.start_server(p.handle, '127.0.0.1', 0)
    return srv, srv.sockets[0].getsockname()[1]
```
*mock_providers.py. Each Provider follows a script of behaviors, then answers 'ok'. It counts an answer as billed once the work is done, whether or not the client is still listening.*

```
import asyncio, json
from breaker import CircuitOpen          # lesson 5's breaker

FAILOVER = {500, 502, 503, 504, 529}  # 429: wait (lesson 4); 4xx: fix
class ProviderDown(Exception): pass

async def attempt(port, body, timeout=0.3):
    async with asyncio.timeout(timeout):
        r, w = await asyncio.open_connection('127.0.0.1', port)
        data = json.dumps(body).encode()
        w.write(b'POST /v1/messages HTTP/1.1\r\n'
                b'content-length: %d\r\n\r\n' % len(data) + data)
        status = int((await r.readline()).split()[1])
        await r.readuntil(b'\r\n\r\n')
        out = json.loads(await r.read()); w.close()
    if status in FAILOVER: raise ProviderDown(status)
    return status, out                  # 200, or a 4xx to report

async def route(body, chain):           # primary first, then secondary
    tried = []
    for name, port, brk in chain:
        try:
            st, out = await brk.call(lambda: attempt(port, body))
            return tried, name, st, out
        except CircuitOpen: tried.append(f'{name}:open')
        except ProviderDown as e: tried.append(f'{name}:{e}')
        except TimeoutError: tried.append(f'{name}:timeout')
        except OSError: tried.append(f'{name}:conn')  # refused, reset
    raise RuntimeError(f'all providers failed {tried}')
```
*failover.py. 5xx, timeouts and connection errors raise inside the breaker, so it counts them. A 400 is returned, so it neither moves to the next provider nor trips the breaker (lesson 5's breaker treats any returned call as a success).*

```
import asyncio, time
from breaker import CircuitBreaker      # lesson 5's class
from failover import route
from mock_providers import Provider, serve

async def main():
    a, b = Provider('A', ['529'] * 3 + ['slow']), Provider('B')
    (sa, pa), (sb, pb) = await serve(a), await serve(b)
    chain = [('A', pa, CircuitBreaker(3, 0.5)),
             ('B', pb, CircuitBreaker(3, 0.5))]
    t0 = time.monotonic()
    for i in range(12):
        body = {'text': '' if i == 9 else 'ticket ' * (i + 1)}
        tried, name, st, out = await route(body, chain)
        print(f'{time.monotonic()-t0:.2f}s r{i:02} {tried} {name} {st} {out}')
        await asyncio.sleep(0.1)
    await asyncio.sleep(1.0)            # A finishes the abandoned call
    for p in (a, b): print(f'{p.name}: {p.seen} requests, {p.billed} billed')

asyncio.run(main())
```
*run_demo.py, the scenario. breaker.py is lesson 5's CircuitBreaker class, unchanged. Needs Python 3.11 or later for asyncio.timeout (3.9 fails); tested with 3.15.*

```
0.05s r00 ['A:529'] B 200 {'label': 'B:7'}
0.21s r01 ['A:529'] B 200 {'label': 'B:14'}
0.36s r02 ['A:529'] B 200 {'label': 'B:21'}
0.52s r03 ['A:open'] B 200 {'label': 'B:28'}
0.67s r04 ['A:open'] B 200 {'label': 'B:35'}
0.83s r05 ['A:open'] B 200 {'label': 'B:42'}
1.28s r06 ['A:timeout'] B 200 {'label': 'B:49'}
1.44s r07 ['A:open'] B 200 {'label': 'B:56'}
1.59s r08 ['A:open'] B 200 {'label': 'B:63'}
1.70s r09 ['A:open'] B 400 {'type': 'invalid_request_error'}
1.85s r10 [] A 200 {'label': 'A:77'}
2.00s r11 [] A 200 {'label': 'A:84'}
A: 6 requests, 3 billed
B: 10 requests, 9 billed
```
*One run on a mock, real output. Each line is printed when the request finishes. A second run printed the same lines apart from the times.*

Reading the log: r00 to r02 each got a 529 from A and were served by B. The third 529 opened A's breaker, so r03 to r05 skipped A without touching the network. r06, the first request after the 0.5 s reset timeout, was the half-open trial: it hit A's stall, timed out after 0.3 s, the breaker reopened and B served it. r09, the malformed request, came back 400 from B (A was skipped only because its breaker was open again); failing over cannot fix a bad request. The next trial, r10, succeeded, the breaker closed and A served the rest.

Now the bill: 11 requests got an answer, but the mocks produced 12. The mock bills any finished work by design, so this shows the accounting, not a provider's policy. A finished r06 after the client had given up, and B answered it too. A timeout does not mean the provider did no work.

**Hedged requests.** Failover reacts to errors, but some calls fail quietly: they are just slow. Jeffrey Dean and Luiz André Barroso's *The Tail at Scale* (Communications of the ACM, 2013) describes **hedged requests**: send the request to the replica believed most appropriate, and if it has not answered after a brief delay, send a second copy to another replica, use whichever answers first and cancel the rest. Naive hedging adds unacceptable load, so one variant waits until the first request has been outstanding longer than the 95th-percentile expected latency for its class, which limits extra load to about 5 percent but helps only that slowest small fraction of requests. In a Google benchmark reading 1,000 keys spread over 100 BigTable servers, hedging after a 10 ms delay cut the 99.9th-percentile latency from 1,800 ms to 74 ms while sending just 2 percent more requests. It works because the slowness often comes from interference, such as queueing behind other work, not from the request itself.

Three differences from the paper matter for LLM calls.

- **Answers differ.** Its replicas served the same read-only data. Two providers, or two samples from one, give different answers, so the caller must accept either one.
- **Both may bill.** Cancelling saves work on a server you run, but cancelling an HTTP request cannot undo what a provider already processed, and none of the error pages read for this lesson promises not to bill an abandoned call. Count every hedge that was sent as a billed call, as the lab's r06 was.
- **Latency depends on length.** Set the hedge delay from the p95 (95th percentile) of a class of similar calls, same model and similar `max_tokens`, measured on your own traffic.

Hedge short, latency-critical calls, such as a classifier on a user's request path; cap hedges with a budget, like lesson 5's retry budget; and never hedge a call whose side effects you cannot deduplicate.

**Animation: Failover, failback and a hedge between two providers**
1. Healthy: A is the primary and its breaker is closed, so requests go there.
2. A answers 529, a provider-side error. After the retries lesson 4 allows, the client sends the same request to B and logs that B answered it.
3. Enough failures open A's breaker. New requests skip A without a network call and go to B, through B's own rate limiter.
4. After the reset timeout, one half-open trial goes to A. It succeeds, the breaker closes and traffic fails back to A, ramped up gradually.
5. A hedge: r5 has not answered after the p95 latency of its class, so a copy goes to B. B answers first, the client uses it and cancels A. A may still bill for r5.

**What the switch costs**, even when the secondary is healthy:

- **Different outputs.** Another model may answer differently or break your schema: run the validation loop from the llm-prompting-structured-output course on its answers, and test it on your eval set before an outage forces it on you.
- **Different request shapes.** Anthropic takes the system prompt as a top-level `system` parameter and defines a tool with an [`input_schema`](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools); OpenAI's Responses API defines a function tool with [`parameters`](https://developers.openai.com/api/docs/guides/function-calling). Keep one adapter per provider and test both, or the failover path breaks when you need it.
- **Cold caches.** The response cache key includes the model (lesson 7), so B's first answers are misses. Prefixes cached at A are not cached at B, so B bills them as full input, or at the cache-write price.
- **Token counts.** Each provider tokenizes differently, so estimate input tokens for B's bucket (lesson 3) with B's count.

**Idempotency and duplicate billing.** A generation call is a POST (lesson 9). After a timeout you cannot tell whether the provider dropped the call or is still working; in the lab's r06 it was working, so failover got the user an answer and paid for two. Each hedge sent pays for two. That waste is money, bounded by your timeout and hedge policy. The real danger is side effects: if an answer triggers an email, a write or a tool call, key that step by the logical request id, not the provider attempt, so two answers cannot both act (lesson 9's upserts and sent markers).

AWS's Builders' Library article on [making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) describes the server side: the caller sends a unique client request token, and a repeat with different parameters gets a validation error. The provider error pages read for this lesson document no such token for generation calls, so log each provider's request id (Anthropic's `request-id` header) next to your logical id and reconcile usage per logical request.

> **key:** Fail over on provider-side failures (5xx, 529, connection errors, timeouts) once the breaker opens or the deadline runs short; wait out rate-limit 429s; fix 4xx requests; alert on quota errors. Give every provider its own breaker, limiter, adapter and cache key, log which model answered, and key side effects by the logical request so a second answer cannot act twice.

**Failover versus routing.** The llm-routing-cascades course routes for **quality and cost**: before anything fails, it decides which model should answer a prompt, judged by how hard the prompt is. Failover routes for **availability**: the chosen model cannot answer now, so which substitute is acceptable? The two stack. The cost router picks a model and the failover layer underneath handles that model's errors, which is how that course's LiteLLM example uses `fallbacks` after `num_retries`. Its diagram falls back after repeated 429s, which fits this lesson's rule only once waiting would miss the deadline and B has room under its own limits.

Two habits carry across. A fallback answer is a separate route with its own cost and quality, so track the fallback rate alongside the routing share. And a failover target should be one the router would accept for that prompt: falling back from a strong model to a weak one trades an outage for exactly the quality loss the router exists to avoid.

**Quiz:** Four requests to provider A fail: (1) 429 with `retry-after: 2`; (2) a third 529 in a row, which opens A's breaker (threshold 3); (3) 400 `invalid_request_error`; (4) 429 with no `retry-after` because the organization hit its monthly spend cap. Which should go to provider B?
A. All four: any error from A is a reason to try B
B. (2) and (4): A is failing or will not serve this account, while (1) should wait about 2 s for A and (3) must be fixed first
C. (1) and (2): both are temporary, so B can absorb them
D. Only (3): a different provider may accept the request

*Answer:* B. (2) and (4): A is failing or will not serve this account, while (1) should wait about 2 s for A and (3) must be fixed first. A 429 with retry-after means your account is briefly over its limit on a healthy provider: wait, or the burst lands on B's limits instead. An open breaker means A is failing, so B should serve. A spend-cap 429 will not clear by retrying, but B bills a different account (and someone should be alerted). A malformed request fails on B too, as the lab's r09 did.

## Lesson 7: Caching: skip repeated calls, and reuse repeated prefixes

The cheapest LLM call is the one you never make. There are two very different caches, and you usually want both:

1. An **application-level response cache**, in your code: if an identical request was answered before, return the stored answer without calling the API.
2. **Provider prompt caching**, on the provider's side: when many requests start with the same long prefix (instructions, tool definitions, a document), the provider reuses its processing of that prefix: before writing anything the model computes internal state for every input token, and the provider stores that state for the prefix and loads it on later requests instead of recomputing it, so input costs less and the response starts sooner. The model still generates a fresh answer every time.

A response cache needs a **key** that is equal exactly when the answer would be interchangeable. Hash a canonical serialization (one fixed way of turning the inputs into bytes, such as JSON with sorted keys, so equal inputs always give identical bytes) of every input that changes the output: model, system prompt, messages, temperature and other sampling settings, tools, output schema. Then normalize what does not matter, such as case and whitespace for a classification prompt, so that trivially different requests share a key. The hash below is SHA-256, a standard cryptographic hash that turns any byte string into a 256-bit fingerprint: equal payloads give equal keys and different payloads practically never collide.

**Animation: Normalizing before hashing makes two variants share a key**
1. Request A has prompt "Summarize ticket 17". Normalizing lowercases and collapses whitespace.
2. Everything that changes the output goes in the payload: model, prompt, sampling settings, output schema. json.dumps with sort_keys gives a stable byte string.
3. SHA-256 of that string (with schema_id "ticket_summary_v1"). The key for A starts 3b352af977d7.
4. Request B is "summarize  ticket 17 " (lowercase, double space, trailing space). After normalization the payload is identical, so the key is the same 3b352af977d7: a cache hit.
5. Putting the raw prompt in the payload instead gives a48d0b9a8d68 for A and 88b3064858ff for B: two misses for the same question. Normalize only what cannot change the answer.

**Animation: Simulated hit rate: raw keys versus normalized keys**
1. 10,000 requests over 2,000 distinct questions with Zipf popularity (exponent 1: the k-th most popular is asked in proportion to 1/k), each written in one of 3 surface variants. Raw keys produce 2,555 distinct entries and a 74.5% hit rate.
2. Normalizing collapses the variants: 1,443 distinct entries and an 85.6% hit rate. About 44% of the raw-key misses (1,112 of 2,555) were not real misses at all.

Hit rate $h$, the fraction of requests answered from the cache, drives both cost and latency. A hit costs zero API tokens and takes as long as a cache lookup, $L_h$; a miss costs a full call, $c_{\text{miss}}$, and takes $L_m$. Averaging over requests, a share $h$ pays nothing and waits $L_h$, and a share $1 - h$ pays $c_{\text{miss}}$ and waits $L_m$:

$$
\text{cost} = (1-h)\,c_{\text{miss}}, \qquad \bar{L} = h\,L_h + (1-h)\,L_m
$$
*Cost is the miss rate 1 - h times the cost of a call; mean latency is the hit share times lookup time plus the miss share times call time, so both are linear in 1 - h. Going from 80% to 90% hits halves the API bill and roughly halves the mean latency (0.404 s to 0.2045 s in the example below).*

**Animation: Mean latency versus cache hit rate**
1. Miss 2.0 s, hit 5 ms (illustrative). At 80% hits the mean is 0.404 s and the cost is 20% of uncached; at 90% it is about 0.20 s and 10%. The last points of hit rate are worth the most.

> **warn:** A response cache freezes one sample. With temperature above zero, the uncached model would give varied answers; the cache always returns the first one. That is usually fine for labeling and extraction, wrong for "generate 5 different ideas". Include anything that should produce a different answer in the key, give entries an expiry, and never cache errors.

Where does the response cache live? A dict dies with the process and is not shared between workers. A **persistent cache** keeps one row per key in SQLite (one file, one machine) or a shared store such as Redis (many machines, per-key expiry). Store the answer plus what you need to audit and expire it: the model, a prompt version and `created_at`.

Size is modest. We inserted 100,000 rows with a SHA-256 key, model, prompt version, label and the usage JSON into SQLite: 30.3 MB after VACUUM, about 303 bytes per row, so a million entries is roughly 300 MB.

```
import hashlib, json, sqlite3, time

PROMPT_VERSION = 'label-v3'   # bump when the prompt or schema changes

def cache_key(model, text):
    payload = {'v': PROMPT_VERSION, 'model': model,
               'text': ' '.join(text.split())}
    blob = json.dumps(payload, sort_keys=True)
    return hashlib.sha256(blob.encode()).hexdigest()

db = sqlite3.connect('cache.db')
db.execute('''CREATE TABLE IF NOT EXISTS cache (
  ckey TEXT PRIMARY KEY, model TEXT, label TEXT,
  usage TEXT, created_at REAL)''')

def get(ckey, ttl=30 * 86400):
    row = db.execute('SELECT label, created_at FROM cache WHERE ckey=?',
                     (ckey,)).fetchone()
    return row[0] if row and time.time() - row[1] < ttl else None
```
*The prompt version is part of the key, so editing the prompt invalidates every old entry without deleting anything. Writes use INSERT ... ON CONFLICT so two workers racing on one key cannot fail.*

Exact-match keys miss paraphrases: "refund my order" and "I want my money back" hash differently. Matching by meaning with embeddings, and compressing prompts, is the subject of the semantic-caching-prompt-compression course; its risk is returning an answer to a question that only looks similar.

**Prompt caching** works on prefixes. Anthropic's version is opt-in with `cache_control: {"type": "ephemeral"}` on a content block (or once at the top level for automatic placement); the cached prefix covers tools, then system, then messages, up to that block. Entries have a short default lifetime refreshed on each hit, with a longer option. Usage reports `cache_creation_input_tokens` and `cache_read_input_tokens`. [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching) caches prompts above a minimum length; from GPT-5.6 you can also place cache breakpoints explicitly instead of letting it choose, and usage reports `cached_tokens`.

Prefixes below a minimum length are not cached at all, with no error: on Anthropic 512 to 4,096 tokens depending on the model (4,096 for Haiku 4.5), on OpenAI 1,024 for GPT-5.6 and later. Both require an **exact prefix match**: change one character early in the prompt and everything after it misses. Put stable content first and per-request content (the ticket, a timestamp) last.

Pricing details change, but the shape is stable: a cache **write** can cost somewhat more than normal input and a cache **read** costs much less. The plot uses a 3,000-token shared prefix, above the minimum on most current models though not Haiku 4.5's 4,096, and a 200-token per-request suffix. Plug in your provider's current multipliers; the defaults are illustrative: a write at 1.25 times the normal input price and a read at 0.1 times. One request alone pays 3,000 x 1.25 + 200 = 3,950 token units instead of 3,200, which is 1.234 times. Every later request within the lifetime pays 3,000 x 0.1 + 200 = 500 instead of 3,200, so the average falls toward 500 / 3,200, about 0.16 times.

**Animation: Prompt caching: input cost relative to no caching**
1. One request alone pays the write premium: 1.234x. Two requests already cost 0.695x, ten cost 0.264x, fifty 0.178x. Caching pays off when the prefix is reused within its lifetime.
2. A short prefix relative to the suffix leaves little to save, and 500 tokens is below every provider minimum, so in practice it would not be cached at all. Caching helps most for long shared instructions or documents.

> **tip:** On Anthropic, cache reads also help with rate limits (lessons 2 and 3): they count toward neither ITPM nor ramp limits, while cache writes count toward both, so a high hit rate raises effective input throughput without a limit increase.

Current numbers, read on the providers' pages on 2026-11-29 (they change; check before relying on them):

- **Anthropic** pricing: a 5-minute cache write costs 1.25 times the base input price, a 1-hour write 2 times, and a cache read 0.1 times on most models, 0.05 times on Claude Opus 5.5 and Sonnet 5.5 and 0.025 times on the Fable and Mythos 5.1 and 5.2 models. The page says 5-minute caching pays off after one read and 1-hour caching after two, and that these multipliers stack with the Batch API discount. Its cache lifetime is refreshed each time the entry is used.
- **OpenAI** prompt caching guide: for GPT-5.6 and later, writes cost 1.25 times the input rate for the default 30-minute lifetime, 2.5 times for a 12-hour lifetime, and reads 0.1 times on most of these models; the minimum cacheable prefix is 1,024 tokens.

```
import anthropic

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    system=[{
        "type": "text",
        "text": LONG_LABELING_INSTRUCTIONS,      # stable prefix
        "cache_control": {"type": "ephemeral"},  # or add "ttl": "1h"
    }],
    messages=[{"role": "user", "content": ticket_text}],  # varies
)
print(response.usage)   # cache_creation_input_tokens, cache_read_input_tokens
```
*A sketch, not run in the lab (it needs real API calls). Adapted from Anthropic's prompt caching docs: the breakpoint marks the end of the cached prefix. The docs also show a single top-level cache_control for automatic placement.*

**Quiz:** You put the current timestamp at the top of the system prompt "for context", followed by 6,000 tokens of fixed instructions, and mark the instructions for prompt caching. Cache reads stay at zero. Why?
A. Timestamps are filtered out before caching
B. The prefix differs on every request because it starts with a new timestamp, so no request ever matches a previous prefix exactly
C. Prompt caching only works for the messages part, not the system prompt
D. The cache needs at least 10 identical requests before it activates

*Answer:* B. The prefix differs on every request because it starts with a new timestamp, so no request ever matches a previous prefix exactly. Prompt caching matches exact prefixes from the start of the request. Anything that varies, placed before the cached content, makes every prefix unique. Anthropic's docs warn about this trap: content that changes every request, such as a timestamp, must not sit inside the cached prefix. Move the timestamp after the cached block, at the end of the prompt.

**Quiz:** Your response cache hit rate rises from 80% to 90%. Misses take 2 s and cost 1 unit; hits take 5 ms and are free. What happens to API cost and mean latency?
A. Both drop by about 10%
B. Cost halves but latency barely changes
C. Latency halves but cost barely changes
D. Both roughly halve: cost from 0.2 to 0.1 units per request, latency from about 0.40 s to about 0.20 s

*Answer:* D. Both roughly halve: cost from 0.2 to 0.1 units per request, latency from about 0.40 s to about 0.20 s. Both are proportional to the miss rate, which falls from 0.2 to 0.1. Cost per request goes 0.2 to 0.1 units; mean latency goes 0.8 x 0.005 + 0.2 x 2 = 0.404 s to 0.9 x 0.005 + 0.1 x 2 = 0.2045 s.

**Quiz:** You change the labeling prompt to add a new category, but your persistent cache keeps returning labels from the old prompt for repeated tickets. What is the cleanest fix?
A. Delete the cache file every time the prompt changes
B. Lower the TTL to one hour
C. Include a prompt version in the hashed key and bump it with each prompt change, so old entries simply stop matching
D. Normalize text more aggressively so the keys change

*Answer:* C. Include a prompt version in the hashed key and bump it with each prompt change, so old entries simply stop matching. The key must include everything that changes the answer, and the prompt does. A version string in the key invalidates old entries instantly and keeps them available if you roll back. Deleting works but is manual and loses rollback; a short TTL still serves stale answers until expiry and wastes hits.

## Lesson 8: Batch APIs end to end: submit, poll, sort results, resubmit

Many LLM workloads do not need an answer within seconds: nightly labeling, evaluations, backfilling embeddings or summaries (computing them for every record already stored; an embedding is a vector of numbers that represents a text's meaning for search). For those, both providers offer an **asynchronous batch** interface: Anthropic's **Message Batches API** and OpenAI's **Batch API**. You submit many requests at once, the provider processes them on its own schedule, and you collect results later.

The trade is latency for cost and throughput. Both providers price batch requests well below real-time calls (see their current pricing pages) and give batches their own rate-limit pool, so a big backfill does not starve your interactive traffic.

A different, client-side kind of batching packs several items into one call (label 20 tickets, return 20 labels by id). It divides the request count and shares the instructions, so it helps when RPM binds, but one malformed reply now fails all 20, so validate that every id came back.

The shape is the same on both. Every request carries a **custom_id** you choose. Anthropic says most batches finish in less than an hour and results become available when all requests are done or after 24 hours, whichever comes first; requests not processed in that window **expire** and are not billed. OpenAI uses a JSONL (JSON Lines) input file, one JSON request per line, and a 24-hour completion window. Both warn that **results can come back in any order**, so you must match them by custom_id.

The limits and prices, read on 2026-11-29:

- **Anthropic Message Batches**: at most 100,000 requests or 256 MB per batch, whichever comes first, so split bigger jobs into chunks. `custom_id` is 1 to 64 letters, digits, hyphens or underscores. Results stay downloadable for 29 days. All usage is charged at 50 percent of standard prices, and errored, canceled and expired requests are not billed. Batches have their own rate limits (on the Start tier 1,000 requests per minute and 200,000 batch requests waiting in the queue) and are not subject to ramp limits. Request parameters are validated asynchronously, so a malformed request only shows up when the batch ends: test the shape with one normal call first.
- **OpenAI Batch API**: 50 percent discount, up to 50,000 requests and a 200 MB input file per batch, a completion window of `24h`, and up to 2,000 batch creations per hour. Batch jobs do not count toward the standard per-model limits; they draw on a separate queued-token limit.

The result types decide what happens next. Anthropic returns one of four per request: **succeeded** (store it), **errored**, **canceled** or **expired**. Its docs split errored in two: an `invalid_request_error` means the body must be fixed before sending again, while other errors such as server errors can be retried as they are. Expired requests were never run and can go into a new batch.

OpenAI writes successes to an output file and failures to a separate error file; requests still unfinished when the window closes are written to the error file with code `batch_expired`, while completed requests are delivered and charged.

```
import time
import anthropic
from anthropic.types.message_create_params import MessageCreateParamsNonStreaming
from anthropic.types.messages.batch_create_params import Request

client = anthropic.Anthropic()
batch = client.messages.batches.create(requests=[
    Request(custom_id=t.id, params=MessageCreateParamsNonStreaming(
        model="claude-opus-5-5", max_tokens=16,
        messages=[{"role": "user", "content": t.text}]))
    for t in chunk])                          # chunk: <= 100,000 requests and 256 MB
save_batch_id(batch.id)                       # before anything else

while client.messages.batches.retrieve(batch.id).processing_status != "ended":
    time.sleep(60)

for result in client.messages.batches.results(batch.id):   # streamed
    r = result.result
    if r.type == "succeeded":
        upsert(result.custom_id, r.message)
    elif r.type == "errored" and r.error.error.type == "invalid_request_error":
        fix_queue.append(result.custom_id)    # would fail again
    else:                                     # other errors, expired
        resubmit.append(result.custom_id)
```
*A sketch, not run in the lab (it needs real API calls). Adapted from Anthropic's batch processing docs: create, poll every 60 s until ended, stream results and branch on the type. save_batch_id, upsert and the queues are your code.*

```
# batchinput.jsonl, one request per line:
# {"custom_id": "tkt-00017", "method": "POST", "url": "/v1/responses",
#  "body": {"model": "...", "input": "...", "max_output_tokens": 16}}
from openai import OpenAI

client = OpenAI()
f = client.files.create(file=open("batchinput.jsonl", "rb"), purpose="batch")
batch = client.batches.create(input_file_id=f.id, endpoint="/v1/responses",
                              completion_window="24h")
save_batch_id(batch.id)
# poll client.batches.retrieve(batch.id).status until "completed" or "expired",
# then read output_file_id (successes) and error_file_id (failures,
# including batch_expired), joining every line on custom_id
```
*A sketch, not run in the lab. Adapted from OpenAI's Batch API guide. Statuses include validating, failed, in_progress, finalizing, completed, expired, cancelling and cancelled.*

**Animation: An asynchronous batch job, with the resubmit loop**
1. Build one request per item, each with a unique custom_id (here the ticket id). Submit them together in one call.
2. The API returns a batch id immediately with status in_progress. Save the id before doing anything else, so a crash cannot make you submit the same batch twice.
3. Poll at a relaxed interval. Most batches finish well within the maximum window, but no individual result is guaranteed sooner.
4. Stream the results. They can arrive in any order, so join on custom_id, never on position. Each result is succeeded, errored, canceled or expired.
5. Upsert each succeeded result keyed by custom_id (update the row if that key exists, insert it otherwise). Re-running the whole job writes the same rows again instead of duplicating them.
6. Sort the failures: invalid requests go to a fix queue because they would fail again; transient errors and expired requests go into a new, smaller batch.
7. Batch 2 ends with all 24 succeeded. Reconcile: 2,482 stored plus 18 to fix is 2,500, every custom_id accounted for exactly once.

The lab runs this loop against the mock server's batch endpoint. 2,500 tickets go in one batch (well under the 100,000 cap; the chunking code still runs). The mock is told to fail 30 requests, 18 with `invalid_request_error` and 12 with a server error, and to expire 12. Results come back shuffled: every one of the 2,500 lines was out of its input position, so a join by line number would have mislabeled the whole job.

Sorting gives 2,458 succeeded, 18 to the fix queue and 24 (12 transient plus 12 expired) to a second batch, which all succeed. The final reconciliation checks that the 2,482 stored labels plus the 18 to fix cover all 2,500 custom_ids, each exactly once.

**Animation: Measured in the lab: one batch of 2,500, then a resubmit of 24**
1. Batch 1: 2,458 succeeded, 18 invalid requests, 12 server errors, 12 expired. Only the last two groups are worth sending again.
2. After batch 2 (24 requests, all succeeded): 2,482 stored, 18 waiting for a human or a fixed prompt, nothing lost and nothing double-counted.

What does the discount buy? Take Claude Haiku 4.5 at its list price read on 2026-11-29, USD 1 per million input tokens and USD 5 per million output tokens, and USD 0.50 and USD 2.50 in a batch. With 300 input and 12 output tokens per ticket, the 2,482 billed successes cost about USD 0.89 as real-time calls and about USD 0.45 as batches (errored and expired attempts are not billed). Prompt caching stacks with the discount (see the tip below).

> **tip:** Prompt caching and batches combine, but Anthropic notes that batch requests are processed concurrently and in any order, so cache hits are best effort, and suggests the longer cache lifetime because a batch can take longer than the default lifetime.

**Quiz:** Your script reads the batch results file and assigns the i-th result line to the i-th ticket you submitted. Tests on 10 requests passed. In production, labels look shuffled. Why?
A. The provider dropped some results, shifting all later lines
B. Both providers state results can come back in any order; only custom_id links a result to its request
C. The results file is sorted alphabetically by label
D. Results are reversed for batches over 1,000 requests

*Answer:* B. Both providers state results can come back in any order; only custom_id links a result to its request. Anthropic and OpenAI both document that output order may not match input order. Small tests can happen to come back in order, which hides the bug. In the lab all 2,500 results were out of position. Join on custom_id, and check that every custom_id appears exactly once.

**Quiz:** You must classify 2 million archived documents by next week, and your interactive product shares the same API account. Which plan fits best?
A. A batch job with a custom_id per document, results upserted by custom_id
B. Real-time calls with a semaphore of 500 and aggressive retries
C. Real-time calls one at a time to stay under the limits
D. Real-time calls with temperature 0 so the response cache absorbs most of the load

*Answer:* A. A batch job with a custom_id per document, results upserted by custom_id. Nothing here needs an answer in seconds. Batches cost less, run on a separate rate-limit pool so the product keeps its real-time capacity, and custom_id plus upserts make partial failures and re-runs safe. A huge semaphore competes with your own product for the shared limit, and distinct documents give the response cache nothing to reuse.

**Quiz:** A batch ends with these failures: 40 `invalid_request_error`, 25 `api_error`, 60 expired. Which should go into the next batch unchanged?
A. All 125, since every request in a batch can be retried
B. Only the 60 expired; errored requests are final
C. The 25 api_error and the 60 expired; the 40 invalid requests need their bodies fixed first
D. None; resubmitting risks double billing

*Answer:* C. The 25 api_error and the 60 expired; the 40 invalid requests need their bodies fixed first. Anthropic's docs separate invalid requests, which must be fixed before resending, from other errors that can be retried directly, and expired requests were never processed. None of these were billed, and a new batch with only the 85 retryable custom_ids cannot duplicate the 2,000-odd successes you already stored.

## Lesson 9: Idempotent pipelines, in-flight dedupe and the whole client

Real pipelines crash halfway and get re-run, and retries mean a request may be sent more than once. A step is **idempotent** if doing it twice has the same effect as doing it once. RFC 9110 uses this to decide what can be retried automatically: PUT, DELETE and safe methods (read-only ones such as GET and HEAD) are idempotent, while a client "SHOULD NOT automatically retry" a non-idempotent request unless it knows the request is actually idempotent.

An LLM generation call is a POST, but a stateless one (no stored conversation, no server-side tools) changes nothing on the provider except your bill. Retrying it costs money and may give a different answer; it does not corrupt anything. The danger is in **your side effects**: inserting a row, sending an email, charging a card, calling a tool.

Make side effects idempotent with a stable key per logical operation: the custom_id, the cache key, or a ticket id plus a step name.

- Write results with an **upsert** keyed by that id, not an insert.
- Record the batch id or "done" marker before moving on, and check it on restart.
- For external APIs that support it, pass an **idempotency key**. Stripe's docs describe the pattern: the server saves the result of the first request with a given key and returns it for retries, and errors if the parameters differ.

One stage of the diagram at the end of this lesson needs its own explanation: **in-flight dedupe**. Two tickets with identical text arrive 3 ms apart. The first is a cache miss and goes to the API. The second checks the cache too, but the first call has not returned yet, so it also misses and pays for an identical call.

The fix is **single-flight**, a name Go's `singleflight` package uses for "duplicate function call suppression": keep a dict from cache key to an `asyncio.Future`. The first caller with a key, the leader, makes the call; anyone arriving while it runs awaits the same future instead of calling.

```
import asyncio

class SingleFlight:
    def __init__(self):
        self.inflight = {}                    # key -> Future of the leader's call

    async def do(self, key, fn):
        fut = self.inflight.get(key)
        if fut is not None:                   # follower: wait for the leader
            return await asyncio.shield(fut)
        fut = asyncio.get_running_loop().create_future()
        self.inflight[key] = fut
        try:
            result = await fn()               # leader: the only real call
        except asyncio.CancelledError:          # leader cancelled: followers
            fut.set_exception(RuntimeError('leader cancelled'))  # get a
            fut.exception(); raise              # normal error, not a cancel
        except Exception as e:
            fut.set_exception(e)              # every follower sees the error
            fut.exception()                   # mark it retrieved
            raise
        else:
            fut.set_result(result)
            return result
        finally:
            del self.inflight[key]            # nothing is remembered afterwards
```
*Run in the lab: 5 concurrent callers of a failing function made 1 call and all 5 got the RuntimeError; the next 5 callers made 1 fresh call and all got the answer. shield stops one follower's cancellation from cancelling the shared future.*

> **warn:** The failure case is where single-flight goes wrong. When the leader's call raises, every follower must receive that error, and the entry must be removed so the next caller tries again. Never keep a failed future in the dict or write the error to the response cache: one transient 503 would then be served to every later identical request.

**Animation: Measured: API calls for 1,000 requests with 700 distinct texts**
1. Every request calls the API: 1,000 calls. Of the 300 duplicates, half arrive within 4 positions of their original, half anywhere later.
2. With gather over all 1,000 tasks, each checks the empty cache before any call returns, so the cache saves nothing. With 16 queue workers it catches the late duplicates (849 calls); single-flight also merges in-flight ones, reaching the minimum of 700.

**Animation: One request through a well-behaved client**
1. Hit path: the item is normalized and hashed, the key is found in the cache, and the answer returns in milliseconds without touching any limit.
2. Miss path: if an identical request is already in flight, wait for it instead of sending a duplicate. Otherwise take a semaphore permit and a rate-limit token before calling the API.
3. Throttled: a 429 or 5xx goes to the retry step, which waits (Retry-After or jittered backoff) and must get a new token before trying again.
4. Success: store the answer under its key (never store errors), then return it. The next identical item will take the hit path.

> **key:** Order of checks for each call: cache first (free, instant), then dedupe in-flight duplicates, then a concurrency limit and a rate limiter, then the API with bounded jittered retries. Anything that is not latency-sensitive goes to a batch job. Every side effect is keyed so that re-running the job is safe.

**Quiz:** Your worker calls the LLM to draft a reply, then inserts the draft into `replies` and emails the customer. A timeout after the email triggers a retry of the whole step. What is the bug and the fix?
A. No bug, because LLM calls are idempotent
B. The retry inserts a second row and sends a second email; key the step by ticket id, upsert the row, and record that the email was sent before retrying
C. The retry should use a higher temperature to avoid duplicate drafts
D. The timeout should be removed so the step never retries

*Answer:* B. The retry inserts a second row and sends a second email; key the step by ticket id, upsert the row, and record that the email was sent before retrying. Generating twice only wastes tokens, but the insert and the email are non-idempotent side effects that happen again. Keying by ticket id with an upsert and an idempotency key at the email provider makes the retry harmless (a sent marker alone narrows the window between sending and recording but does not close it). Removing timeouts trades duplicates for hung workers.

**Quiz:** After a crash, your batch script restarts and immediately submits a new batch for all items. What risk did it create, and what prevents it?
A. None; the provider deduplicates batches automatically
B. Results of the old batch will overwrite the new one
C. If the first batch was already submitted, every item is processed and billed twice; persist the batch id right after creation and resume polling it on restart
D. The new batch will be rejected because custom_ids must be globally unique

*Answer:* C. If the first batch was already submitted, every item is processed and billed twice; persist the batch id right after creation and resume polling it on restart. Nothing in the docs says batches are deduplicated across submissions; custom_id only needs to be unique within a batch. Saving the batch id before polling makes the submission step idempotent: on restart, look up the stored id and resume.

**Quiz:** Your client checks a response cache, then a SingleFlight keyed by the same hash, then calls the API. The leader's call for key k times out. Three followers were waiting on k. What should each follower see, and what happens to the next request for k?
A. The followers get the timeout error; the entry for k is removed, so the next request makes a fresh call
B. The followers wait for the leader's retry; the next request reuses the failed result
C. The followers each start their own call immediately; the next request hits the cache
D. The timeout is cached so that later requests fail fast

*Answer:* A. The followers get the timeout error; the entry for k is removed, so the next request makes a fresh call. A follower is waiting for exactly the leader's outcome, so it sees the same exception (and can apply its own retry policy). Removing the entry in finally means nothing about the failure is remembered: the next request becomes a new leader. Caching errors turns one transient failure into many.

## Lesson 10: Capstone: label 3,000 tickets against a simulated API and measure it

Time to run every piece together and measure it, without spending money or needing a key. The lab is a mock LLM API written with only Python's standard library: an `asyncio` HTTP/1.1 server on 127.0.0.1 and a small keep-alive client. The mock enforces a token bucket of 100 requests/s with a burst of 10, draws latency from a lognormal distribution (skewed, with a long tail of slow calls) with mean 0.17 s, fails 1 percent of calls with a 500, answers excess calls with 429 and an integer `Retry-After`, and treats a repeated system prompt as a prompt-cache hit that halves latency and is reported in the usage fields.

The numbers are **time-scaled**: 100 requests/s and 0.17 s are lesson 1's 600 requests per minute and about 1.7 s, sped up 10 times, so concurrency $C$ = rate x latency is the same, about 17.

```
async def messages(self, body, writer):
    t = self.now()
    system, prompt = body.get('system', ''), body.get('prompt', '')
    key = hashlib.sha256(system.encode()).hexdigest()
    hit = len(system) > 0 and self.cache.get(key, -1) > t   # prompt cache
    wait = self.req.take(1)                     # server-side token bucket
    if wait:
        self.send(writer, 429, {'type': 'error'},
                  {'retry-after': max(1, math.ceil(wait))})
        return
    if self.rng.random() < self.p5xx:           # random 5xx
        self.send(writer, 500, {'type': 'error'}); return
    lat = self.rng.lognormvariate(self.mu, self.sigma)
    if hit: lat *= self.cached_speedup          # simulated prefill saving
    await asyncio.sleep(lat)
    if system: self.cache[key] = self.now() + self.cache_ttl
    usage = {'input_tokens': len(prompt) // 4,
             'cache_read_input_tokens': len(system) // 4 if hit else 0,
             'cache_creation_input_tokens': 0 if hit else len(system) // 4,
             'output_tokens': out_tokens}
    self.send(writer, 200, {'label': label, 'usage': usage})
```
*Core of the mock's message handler (trimmed: the real one also has an input-token bucket, outage windows, streaming and batch endpoints). Token counts use 4 characters per token.*

**Predict:** The first experiment sends 600 requests with a semaphore of C and no rate limiter, retrying 429s after Retry-After. Server limit 100/s, mean latency 0.17 s. At what C does throughput stop rising, and what happens beyond it?

*Answer:* Little's law predicts the knee at C = 100 x 0.17 = **17**. Measured: throughput climbed from 22.8/s at C = 4 to 86.1/s at C = 20, then **fell back** to about 76 to 84/s (two runs) while 429s rose from 25 to 250 at C = 64. Beyond the knee extra permits only buy rejections, and each 429 parks its slot for at least the 1 s Retry-After.

**Animation: Measured: throughput and 429s versus concurrency C**
1. Semaphore only, requests per second. Linear up to the knee near C = 17 (4 to 16 slots give 22.8 to 82.0), then flat or slightly worse.
2. Semaphore only, 429 responses for 600 requests: 0, 0, 2, 6, 25, 46, 92, 169, 250. Past the knee every extra permit is mostly a rejected request.
3. Semaphore plus a client token bucket at 95/s: zero 429s at every C, and throughput settles at 90 to 92/s past the knee, higher than without it.

```
async def label(tid, text):
    ck = key(text)                                   # versioned SHA-256
    row = db.execute('SELECT label FROM cache WHERE ckey=?', (ck,)).fetchone()
    if row is None:                                  # cache before any limit
        b = await sf.do(ck, lambda: call(ck, text))  # single-flight
        db.execute('INSERT INTO cache VALUES (?,?,?) '
                   'ON CONFLICT(ckey) DO NOTHING', (ck, b['label'], json.dumps(b['usage'])))
        lab = b['label']
    else:
        lab = row[0]
    db.execute('INSERT INTO labels VALUES (?,?,?) ON CONFLICT(ticket_id) '
               'DO UPDATE SET label=excluded.label', (tid, lab, ck))
    db.commit()                                      # checkpoint per ticket

# call(): async with sem, await bucket.acquire(), POST, log one JSON line,
# retry 429 after Retry-After plus jitter, other failures with full jitter,
# give up after 6 attempts. On start, tickets already in labels are skipped.
```
*The per-ticket path of the capstone client: cache, single-flight, semaphore and limiter inside call(), retries, then upserts keyed by ticket id. 40 workers pull tickets from an asyncio.Queue. The cache table is trimmed to key, label and usage; a real one adds lesson 7's model and created_at.*

The full run: 3,000 tickets in which 900 repeat the text of an earlier one (a 30 percent duplicate rate), C = 20, a 95/s limiter, against the mock with 1 percent 500s.

- **With cache and single-flight**: 2,118 API calls (2,100 distinct texts plus 18 retries after 500s), 0 429s, 0 gave up, 22.3 s, median latency 0.075 s and p95 0.174 s (the shared system prompt was a prompt-cache hit on 2,090 calls).
- **Without dedupe**: 3,028 calls, 32.0 s.

Cost from the logged usage fields, priced at Claude Haiku 4.5's list prices read on 2026-11-29 as a stand-in (USD 1 input, 1.25 for 5-minute cache writes, 0.10 for cache reads, 5 output, per million tokens): USD 0.698 with dedupe and USD 0.990 without, 29.5 percent less. These figures treat the 675-token system prompt as cached, as the mock does; real Haiku 4.5 caches only prefixes of at least 4,096 tokens, so it would bill that prompt as normal input: about USD 1.97 against 2.80, the same 30 percent saving. The client's throughput was the limiter's 95/s, not C: with typical latency under 0.1 s, about 10 permits would have done.

**Animation: Measured: the same 3,000 tickets with and without dedupe**
1. Without dedupe: 3,028 calls (shown as 30.3 hundreds), 32.0 s, 99.0 cents at the stand-in cached prices (about 280 on real Haiku 4.5, which would not cache this 675-token prompt).
2. With the cache and single-flight: 2,118 calls, 22.3 s, 69.8 cents (about 197 billed uncached). Duplicates cost a SQLite lookup instead of a call, so time and money both fall by about 30 percent.

Is the pipeline safe to re-run? The lab started the client, sent it `SIGKILL` (kill -9, no cleanup) after 12 s, and started it again. At the kill, 1,312 labels were committed. The restart skipped those, processed the remaining 1,688 tickets with 986 API calls, and ended with all 3,000 labeled.

The mock counted 2,110 successful calls for 2,100 distinct texts across both runs: 10 texts were paid for twice. Those were calls in flight at the kill, answered by the server but never committed, so the waste is bounded by the concurrency, at most C = 20 calls. The client already commits after every ticket, so committing more often cannot help; a smaller C shrinks the bound, and side effects need the idempotency keys from lesson 9.

```
{"model": "mock-1", "status": 200, "attempt": 0, "latency_s": 0.06, "usage": {"input_tokens": 238, "cache_read_input_tokens": 0, "cache_creation_input_tokens": 675, "output_tokens": 6}}
{"model": "mock-1", "status": 500, "attempt": 0, "latency_s": 0.021, "usage": null}
```
*Two real lines from the capstone log: one per attempt, with model, status, attempt number, latency and usage. Those fields are enough to recompute cost, retry rate and latency percentiles after the fact.*

Latency percentiles from a closed-loop client like this one are optimistic: the client waits before sending, so slow periods produce fewer samples. Measuring tails properly, and why queueing makes them grow, is the subject of the tail-latency-coordinated-omission course.

Finally, one real server. The local Ollama server ran `qwen3:8b` (Q4_K_M quantization, thinking off, temperature 0, at most 64 output tokens) on a shared developer laptop. Six short reply requests took 3.91 s one at a time, about 0.62 s each after the first. Sent 3 at a time they took 3.75 s, but calls now took 0.7 to 1.9 s each (mean 1.57 s): this server worked through them essentially one after another, so client concurrency added waiting, not throughput. Little's law again: same throughput, more in flight, so more time in the system; servers that batch requests continuously, such as vLLM, do gain throughput from concurrency up to their memory limit, so sweep C on whatever server you use.

**Animation: Measured on local Ollama (qwen3:8b): 6 requests at C = 1 and C = 3**
1. C = 1: 3.91 s in total, mean 0.65 s per call (the first call 0.79 s).
2. C = 3: 3.75 s in total, almost no gain, while mean latency rose to 1.57 s. The server was the bottleneck; more client concurrency only queued requests at it.

> **key:** Measure before tuning: sweep C and find where throughput stops rising, count 429s and retries, and log model, tokens, latency, status and attempt for every call. Then pull the levers in order: a limiter to remove 429s, cache and single-flight to remove duplicate calls, prompt caching for shared prefixes, and batches for anything that can wait.

**Quiz:** In your own sweep, throughput stops rising at C = 18 while 429s climb steeply above it. Latency is unchanged. What is the binding constraint, and what is the next lever?
A. Concurrency: raise C further until throughput rises again
B. The provider's rate limit: add a client-side limiter just under it, then cut demand with caching and dedupe or move work to a batch job (or request a higher limit)
C. Your network: add more connections to the pool
D. Latency: switch to streaming so each call finishes sooner

*Answer:* B. The provider's rate limit: add a client-side limiter just under it, then cut demand with caching and dedupe or move work to a batch job (or request a higher limit). A knee with flat latency and rising 429s is the rate limit, exactly what Little's law predicts at C = rate x latency. The lab showed more C past the knee lowered throughput. A limiter turns 429s into orderly waiting; cache, dedupe, prompt caching (for ITPM) and batches reduce what must pass through the limit.

**Quiz:** A labeling job with C = 32 is killed with kill -9 and restarted; it skips tickets already in the database. At most how many API calls can be paid for twice?
A. None, because the database upserts are idempotent
B. All calls made since the last full backup
C. About 32: calls in flight at the kill whose answers were never committed
D. Half the job, because the cache is lost

*Answer:* C. About 32: calls in flight at the kill whose answers were never committed. Upserts make re-writing safe but cannot recover an answer that never reached the database. Only calls in flight at the kill are lost, and the semaphore bounds those at C. The lab saw 10 duplicates at C = 20. The persistent cache survives the kill, so nothing committed is redone.

## Sources

- [Python docs: asyncio Coroutines and Tasks (gather, TaskGroup, timeout)](https://docs.python.org/3/library/asyncio-task.html)
- [Python docs: asyncio Synchronization Primitives (Semaphore)](https://docs.python.org/3/library/asyncio-sync.html)
- [RFC 6585: Additional HTTP Status Codes (429)](https://www.rfc-editor.org/rfc/rfc6585.html)
- [RFC 9110: HTTP Semantics (Retry-After, idempotent methods)](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Marc Brooker, AWS Architecture Blog: Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Anthropic: Rate limits](https://platform.claude.com/docs/en/api/rate-limits)
- [Anthropic: API errors](https://platform.claude.com/docs/en/api/errors)
- [Anthropic: Batch processing (Message Batches API)](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [OpenAI: Rate limits guide](https://developers.openai.com/api/docs/guides/rate-limits)
- [OpenAI: Batch API guide](https://developers.openai.com/api/docs/guides/batch)
- [Stripe API: Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Python docs: asyncio Queues](https://docs.python.org/3/library/asyncio-queue.html)
- [Anthropic: Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting)
- [Anthropic: Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)
- [Anthropic: Pricing (read 2026-11-29)](https://platform.claude.com/docs/en/about-claude/pricing)
- [OpenAI: Prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Google SRE book: Handling Overload (adaptive throttling, retry budgets)](https://sre.google/sre-book/handling-overload/)
- [Marc Brooker, Amazon Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Martin Fowler: CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- [HTTPX docs: Timeouts (connect, read, write, pool)](https://www.python-httpx.org/advanced/timeouts/)
- [Jeffrey Dean and Luiz André Barroso: The Tail at Scale (CACM 2013, hedged requests)](https://research.google/pubs/the-tail-at-scale/)
- [Google SRE book: Addressing Cascading Failures (failover load, health checks)](https://sre.google/sre-book/addressing-cascading-failures/)
- [Go x/sync singleflight package](https://pkg.go.dev/golang.org/x/sync/singleflight)
