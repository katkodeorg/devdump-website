# Distributed caching: cache-aside, invalidation and stampedes

How large systems put memcached and Redis in front of databases: cache-aside, delete-on-write, leases against stale sets, TTLs, stampede control with XFetch, invalidation pipelines, sharding, near caches and failures.

Storage, I/O and distributed · Core · 15 lessons · about 170 minutes · https://devdump.katkode.com/courses/distributed-caching

Why it matters: Caches carry most read traffic in large systems, and stale data, thundering herds and cold restarts are classic outage causes.

Prerequisites: [Consistent hashing and hot-key mitigation](https://devdump.katkode.com/courses/consistent-hashing-hot-keys.md)

## What you will learn

- Compute database load and latency from hit ratio, and explain why caches become load-bearing.
- Compare cache-aside, read-through, write-through and write-behind, and explain why writers delete keys.
- Trace the stale-set race and show how leases, CAS-gated meta commands or versions prevent it.
- Estimate stampede size as rate times recompute time and apply locks, leases, stale serving or XFetch.
- Explain commit-log invalidation pipelines, remote markers and why invalidations must follow replication.
- Explain memcached slab classes and segmented LRU, and Redis maxmemory policies, sampled LRU and LFU.
- Route keys with client hashing or Redis Cluster slots, and handle incast, MOVED and ASK.
- Plan for failures: Gutter pools, cold-cluster warmup, near-cache invalidation and warm-restart risks.

## Lesson 1: Why a cache sits in front of the database

Start with one page. A profile page needs the row for `user:42`, and the database answers that query in about 10 ms. Now 100,000 people a second open profiles, and most of them open the same few popular ones. The database does the same work over and over for answers that have not changed.

A **cache** keeps a copy of recent answers in memory, keyed by a string such as `user:42`, so a repeated question is answered without the database. The two classic distributed caches are **memcached**, an in-memory hash table server, and **Redis**, an in-memory data structure server that is often used the same way.

Three words carry the whole course:

- A **hit**: the key is in the cache and the value comes back from memory.
- A **miss**: the key is absent (never stored, expired or evicted), so the application must go to the database.
- The **hit ratio** $h$: hits divided by all lookups. Redis reports `keyspace_hits` and `keyspace_misses` in its INFO command, and the hit ratio is `keyspace_hits / (keyspace_hits + keyspace_misses)`.

The **miss ratio** is $1 - h$, and it is the only part of the traffic the database sees.

Large sites lean on this hard. Facebook's 2013 paper *Scaling Memcache at Facebook* explains why: users consume an order of magnitude more content than they create, so the workload is dominated by reads. One popular page fetched on average 521 distinct items from memcache. The authors note that a feature issuing hundreds of database queries per page would likely never leave the prototype stage, because it would be too slow and expensive.

**Predict:** A service takes 100,000 reads per second and its cache hit ratio is 98%. An engineer improves it to 99%. By how much does the read load on the database fall: about 1%, about 10%, or about half?

*Answer:* **About half.** The database sees only misses: 2% of 100,000 is 2,000 reads/s, and 1% is 1,000 reads/s. One point of hit ratio near the top halves the database load. Going the other way, from 99% to 98%, doubles it, which is why a small drop in hit ratio can overload a database that was sized for the cached load.

$$
\text{DB reads/s} = (1-h)\,Q \qquad \bar{t} = t_c + (1-h)\,t_d
$$
*Q is total reads per second, t_c the cache lookup time and t_d the extra database time on a miss (a miss pays the cache lookup and then the database). Simplified model: it ignores the time to write the value back into the cache.*

**Animation: Database reads per second against cache hit ratio**
1. At 100,000 reads/s the database sees 10,000 reads/s at a 90% hit ratio and 1,000 reads/s at 99%. The curve is a straight line, but the right end is where production caches live.
2. Double the traffic to 200,000 reads/s. Holding the database at 2,000 reads/s now needs a 99% hit ratio instead of 98%. The marked points stay at the 100,000 reads/s values.

**Animation: Same traffic, different hit ratios (Q = 100,000 reads/s)**
1. Database reads per second from the formula. Each step to the right halves or more the load the database must be provisioned for.
2. Mean read latency with a 0.5 ms cache and a 10 ms database (a stated model, not a measurement): 1.5 ms at 90%, 0.6 ms at 99%. Latency improves too, but the database load is the number that causes outages.

This creates the central tension of the course. Once a database is sized for the miss traffic, the cache is no longer an optional speed-up: it is **load-bearing**. Anything that drops the hit ratio at once (an empty new cache server, a popular key expiring, a cache node crashing) sends traffic the database cannot absorb. Facebook says it outright: they provision databases for peak load and treat reading slightly stale data as a parameter to tune, accepting it in exchange for protecting the backend.

Not every cache is read-heavy. A 2020 study of 153 in-memory cache clusters at Twitter by Juncheng Yang, Yao Yue and K. V. Rashmi found that more than 35% of them were write-heavy, defined as more than 30% writes. Caches also hold computed results (Facebook stores precomputed machine-learning outputs in memcache), not only database rows.

This course assumes the consistent hashing course: you know how keys map onto many servers and how hot keys appear. Eviction algorithms (LRU, ARC, TinyLFU, S3-FIFO) are taught in *Buffer pools and page eviction*; here we only use them.

> **key:** The database sees $(1-h)Q$. Near the top of the range, every point of hit ratio is a large fraction of the database load, so without a cache that is usually 99% effective, the database would see 100 times its sized load.

> **warn:** Misconception: "if the cache dies we just get slower". At a 99% hit ratio, losing the cache multiplies database reads by 100. Most cache outages are really database overloads caused by a sudden hit ratio drop.

**Quiz:** A database can serve at most 4,000 reads/s. The service handles 200,000 reads/s. What is the lowest cache hit ratio that keeps the database within its limit?
A. 98%
B. 90%
C. 95%
D. 99.5%

*Answer:* A. 98%. The database sees (1 minus h) times 200,000. Setting that to 4,000 gives 1 minus h = 0.02, so h = 98%. At 95% the database would get 10,000 reads/s, two and a half times its limit.

**Quiz:** Hit ratio drops from 99% to 97% during an incident while traffic is unchanged. What happens to database read load?
A. It rises by about 2%
B. It triples
C. It roughly doubles
D. It stays the same, since hits are still the majority

*Answer:* B. It triples. Misses go from 1% to 3% of the same traffic, so database reads triple. Thinking in hit ratio hides this; always convert to miss ratio, which is what the backend sees.

## Lesson 2: Cache-aside, read-through, write-through and write-behind

There are only a few ways to wire a cache to a database, and each answers two questions: who fills the cache on a miss, and what happens to the cache on a write.

The most common answer is **cache-aside**, which Facebook's paper calls a *demand-filled look-aside cache* and AWS's ElastiCache guide calls *lazy loading*. The application talks to both systems. On a read it asks the cache first; on a miss it queries the database and puts the result into the cache. On a write it updates the database and then deletes the cached key.

**Animation: Cache-aside: the application talks to the cache and the database**
1. Read hit: the web server asks the cache for user:42 and gets the value back. The database is not involved.
2. Read miss: the cache returns nothing, so the web server runs the SQL query itself and then sets the key in the cache. The next reader will hit.
3. Write: the web server updates the database first, then deletes the key. It does not write the new value into the cache; the next read refills it.

**Animation: Cache-aside in code**
1. First request for user 42. The key is built from the table and id.
2. Miss. The application goes to the database itself and stores the row with a TTL (time to live, the seconds before the cache drops it).
3. A second request a moment later hits and returns at line 5 without touching the database.
4. A rename commits in the database, then deletes the key. The next get misses and refills the new name.

The alternatives move work into the cache layer. Oracle's Coherence documentation defines them precisely:

- **Read-through**: the application asks only the cache. On a miss the cache itself calls a loader to fetch the value from the data source, stores it and returns it.
- **Write-through**: a write to the cache does not return until the cache has written it to the data source.
- **Write-behind** (also called write-back): the cache acknowledges the write at once and writes the data source later from a queue, after a configured delay. Several updates to one entry within the delay become one database write.
- **Refresh-ahead**: the cache reloads a recently read entry asynchronously before it expires.

Cache-aside dominates large web deployments because the cache stays a dumb, fast key-value store and any data source works behind it: Facebook's reads come from MySQL, HDFS and backend services. Read-through and write-through need the cache to know how to talk to the database, which products like Coherence provide.

Write-behind is the dangerous one. Coherence's own requirements section says it makes the cache the system of record until the queue reaches the database, that database updates happen outside the cache transaction and must never fail, and that updates may be reordered.

> **warn:** Write-behind trades durability for speed. A write the user saw succeed lives only in cache memory until it is flushed; Coherence protects it with backup copies in the cluster, but the business must accept cluster-durable rather than disk-durable storage. Never put write-behind in front of data you cannot lose without that analysis.

Application-level write-through has a subtler problem. AWS's guide shows it as "update the database, then `cache.set` the new record" and says the cache is never stale. That holds for one writer at a time. With two concurrent writers the two sets can arrive at the cache in the opposite order from the database commits, which the next lesson shows. A cache product that owns the write path, such as Coherence, can order writes per entry and avoid this, at the cost of coupling the cache to the database. Cache-aside sidesteps that by deleting instead of setting.

> **key:** Pick a pattern by answering two questions: who fills on a miss (the application in cache-aside, the cache in read-through) and what a write does to the cache (delete, update synchronously, or update first and persist later).

**Quiz:** A shopping cart service must never lose an item the user added, and the database is the source of truth. Which pattern is the wrong choice?
A. Cache-aside with delete on write
B. Write-through
C. Write-behind with a 30 second delay
D. Read-through with delete on write

*Answer:* C. Write-behind with a 30 second delay. Write-behind acknowledges the add before the database has it. If the cache nodes holding that entry fail inside the 30 second window, an acknowledged item is lost. The other three only acknowledge after the database write.

**Quiz:** In cache-aside, which component runs the database query after a miss?
A. The cache server, through a loader callback
B. A background refresh-ahead thread
C. The database pushes the row into the cache
D. The application (web server)

*Answer:* D. The application (web server). That is the defining property of look-aside caching: the cache is a passive key-value store and the application fills it. A cache server calling a loader is read-through.

## Lesson 3: Writes: why you delete the key instead of updating it

Tiny example: the key `price:7` holds 100. Two admins change the price at almost the same moment, one to 110 and one to 120. Each request does the obvious thing: update the database row, then write the new value into the cache. The database ends with whichever commit came last. What does the cache end with?

**Predict:** The database commits 110 and then 120, so 120 is correct. The two `set` calls travel over different connections. Can the cache end up holding 110 indefinitely?

*Answer:* **Yes.** Nothing orders the two cache writes. If writer A (110) is delayed between its commit and its `set`, writer B commits 120 and sets 120 first, then A's late `set` overwrites it with 110. The database says 120, the cache says 110, and no later event fixes it until the key expires or is written again.

**Animation: Two writers that update the cache: the sets arrive out of order**
1. Writer A commits price = 110 in the database. Before it can update the cache, it is delayed (a garbage collection pause, a slow network path).
2. Writer B commits price = 120. The database is now correct at 120.
3. B sets the cache to 120 promptly.
4. A finally sends its set and overwrites the cache with 110. Every reader now sees 110 while the database holds 120, until the TTL ends or someone writes again.

Facebook's answer is to never write values on the write path: "We choose to delete cached data instead of updating it because deletes are idempotent." **Idempotent** means doing it twice, or in any order, gives the same result. Two deletes in either order leave the key absent, and the next read refills it from the database, which already has the final value.

The same reasoning lets deletes be retried freely after a timeout, and replayed from a log after an outage, which lesson 8 relies on.

**Animation: The same race with deletes: order no longer matters**
1. A commits 110, B commits 120. Both then delete the key, here in the reverse order of their commits.
2. The key is absent either way. The next reader misses, reads 120 from the database and fills the cache with the correct value.

Order relative to the database still matters. Delete **after** the commit. If you delete first, a reader can miss in the window before your commit, read the old row and fill the cache with it, and your later commit leaves that old value cached. If your cache is filled from a read replica, deleting after the primary commits is not enough: a reader can refill from a replica that has not caught up. Fill recently written keys from the primary, delete again after the replication lag, or drive deletes from the replica's log, as the lesson on regions shows.

Deleting always costs one extra miss per write. For a key that is written constantly and read rarely, it may be cheaper not to cache it at all, which is one reason Facebook splits keys into separate pools by churn and miss cost.

To invalidate many related keys at once, memcached's docs describe **namespacing**: keep a version number in one key (say `user_ns:42`), build every related key with it, and bump that one key. The old keys are never requested again and age out of the LRU, at the price of one extra lookup per read.

> **key:** A cache is not the source of truth, so removing an entry is always safe for correctness; it only costs load. Facebook's paper states this directly: deleting or evicting keys "may induce more load on databases, but does not impair consistency." Design write paths so the only thing they do to the cache is remove.

> **warn:** Deletes are not a complete fix. A *reader* that fills the cache can still race with a writer and leave a stale value behind. That race needs a different tool, which is the next lesson.

**Quiz:** A team changes its write path from "update DB, then delete key" to "delete key, then update DB" to make the cache drop the old value sooner. What new failure can this cause?
A. Deletes become non-idempotent
B. A reader can miss between the delete and the commit, read the old row, and cache it after the commit
C. The database will reject the update because the key is locked
D. Nothing changes, the two orders are equivalent

*Answer:* B. A reader can miss between the delete and the commit, read the old row, and cache it after the commit. With the delete first, the key is absent while the transaction is still running. A concurrent reader refills it from the pre-commit database state, and that old value then sits in the cache after the commit, until its TTL ends.

**Quiz:** Why can a delete be safely retried after a timeout, while retrying a set of a computed value can be harmful?
A. Deletes are smaller messages
B. memcached processes deletes before sets
C. A delete is idempotent: applying it again or late still leaves the key absent, while a late set can overwrite a newer value
D. Sets require a lease and deletes do not

*Answer:* C. A delete is idempotent: applying it again or late still leaves the key absent, while a late set can overwrite a newer value. Idempotence is the property. A retried set carries a value computed at an earlier time, so if it lands after a newer write it reintroduces old data. A late delete can only cause one extra miss.

## Lesson 4: The stale-set race: leases, CAS and versions

Even with delete-on-write, one race remains, and it involves a reader. Facebook's paper calls it a **stale set**: a web server sets a value in the cache that no longer reflects the latest value, because concurrent updates reached the cache reordered.

The tiny version: the key `feed:42` is absent. A reader misses and reads version v1 from the database. Before it sets the cache, a writer commits v2 and deletes the key, which is already absent, so the delete does nothing. Then the reader sets v1.

**Animation: The stale set: a slow reader fills the cache after a write**
1. The reader misses on feed:42 and queries the database, which still holds v1.
2. Before the reader sets, a writer commits v2 and deletes the key. The key was already absent, so the delete changes nothing.
3. The reader's set arrives last and installs v1. The cache now holds an old value with no pending invalidation, and it stays until the TTL ends.

Facebook's fix is the **lease**. When a client misses, memcached hands it a lease: a 64-bit token bound to that key. The client must present the token when it sets the value. If memcached received a delete for the key in the meantime, it invalidated the token, so the late set is rejected. The paper compares it to load-link/store-conditional, the CPU instruction pair where a store succeeds only if nobody wrote the location since the load.

**Animation: The same race with a lease: the stale set is refused**
1. The reader misses and receives lease token 17 along with the miss. It reads v1 from the database.
2. The writer commits v2 and deletes the key. The delete also invalidates lease 17.
3. The reader's set carries token 17, which is no longer valid, so memcached refuses it. The key stays absent and the next reader fills it with v2.

The same tokens fight thundering herds, which the consistent hashing course showed on a hot key: Facebook configured its memcached servers by default to return a token at most once every 10 seconds per key, and other missers are told to wait briefly and retry. Facebook measured peak database queries on herd-prone keys fall from 17K/s to 1.3K/s.

Leases also enable **stale reads on purpose**. On delete, Facebook's memcached moved the value into a short-lived structure of recently deleted items, and a get could return a lease token or data marked as stale. Applications that can make progress on slightly old data use it instead of waiting.

Open-source memcached reached the same place through its **meta protocol**. `mg foo c v N30` fetches with the CAS value (`c`), a number memcached changes on every write to the item (CAS stands for compare-and-swap, a store that succeeds only if that number still matches), and, on a miss, creates an empty placeholder with a 30 second TTL (`N30`); the first client gets a `W` flag ("won" the right to recache), later ones get `Z`. The winner stores with `ms foo C<cas>`, which succeeds only if the CAS still matches.

A writer runs `md foo I`, which marks the item stale and bumps its CAS. That is what kills the stale set: the slow reader's `ms ... C<old cas>` no longer matches. (Older memcached offered `gets` and `cas`, but CAS on a key that does not exist yet cannot detect the race above.)

**Predict:** Without leases, someone proposes using memcached's `add` command for the fill, which stores only if the key is absent. Does that fix the stale set in the first diagram?

*Answer:* **No.** The writer's delete leaves the key absent, so the reader's late `add` of v1 succeeds exactly as `set` did. `add` stops two fillers from overwriting each other, but it cannot tell that the value it carries is older than a write that already happened. Something must remember the delete: a lease, a bumped CAS from `md ... I`, or a version number.

A third approach attaches a **version** from the database to each cached value and refuses to replace a newer version with an older one. Meta's 2022 engineering post *Cache made consistent* shows why this is harder than it looks: the cache can evict the entry holding version 2, after which it no longer knows that a late version 1 is old.

The same post describes a real bug where an invalidation hit a rare transient error and its error handler ran `drop_cache(key, version)`, meaning drop only if the cached version is older. After a rare interleaving the cache held the right version number with the wrong metadata, so the drop did nothing and stale data stayed indefinitely. Meta built a checker, Polaris, that reads caches as a client after each invalidation; it measured TAO, Meta's graph cache, improving from 99.9999% to 99.99999999% of writes consistent within five minutes.

> **key:** A stale set needs the cache to remember that a write happened while a fill was in flight. Leases (Facebook), CAS bumped by a stale-marking delete (memcached meta commands) and version checks all do that; plain set, add and delete do not.

> **warn:** Every cache fill is a write racing with invalidations. TTLs remain the backstop: even with leases, a lost delete leaves data stale until the TTL, so pick a TTL you could tolerate as the worst-case staleness.

**Quiz:** A reader got lease token 9 on a miss. Before it sets, a writer deletes the key. What does memcached do with the reader's set carrying token 9?
A. Refuses it, because the delete invalidated token 9
B. Stores it, since the key is absent
C. Stores it but marks it stale
D. Queues it until a new lease is issued

*Answer:* A. Refuses it, because the delete invalidated token 9. The delete invalidates outstanding leases for the key. A set with an invalidated token is rejected, so the value read before the write never enters the cache.

**Quiz:** With memcached meta commands, what makes the slow reader's set fail after a write?
A. `mg` with N refuses sets for 30 seconds
B. The writer used `add`, which locks the key
C. The reader's TTL had expired
D. The writer's `md foo I` bumped the item's CAS, so `ms foo C<old cas>` no longer matches

*Answer:* D. The writer's `md foo I` bumped the item's CAS, so `ms foo C<old cas>` no longer matches. Marking stale with the I flag gives the item a new CAS value. The reader's set is gated on the CAS it saw at miss time, which no longer matches, so the old value is not stored.

## Lesson 5: TTLs: bounding staleness and avoiding synchronized expiry

A **TTL** (time to live) tells the cache to stop returning an item a fixed time after it was stored. It does three jobs. It bounds staleness: if an invalidation is lost, wrong data lives at most one TTL. It frees memory held by items nobody reads. And it can delete on purpose: Twitter made TTLs mandatory in its caches to enforce data retention rules after the EU's General Data Protection Regulation (GDPR).

The details differ by server. In memcached's protocol an expiration of 0 means never expire (the item can still be evicted). A nonzero value is either seconds from now or an absolute Unix time; any number larger than 30 days of seconds (2,592,000) is read as a Unix time. memcached's clock ticks on second boundaries, so the docs warn that a TTL of 1 can expire immediately.

Redis sets TTLs with commands such as `EXPIRE key seconds` or `SET key value EX seconds`.

Neither server scans every item at its exact expiry moment. Redis expires keys **passively**, when a client touches an expired key, and **actively**, by periodically testing a few random keys among those with a TTL and deleting the expired ones. memcached checks expiry on access and when items reach the tail of the LRU, and a background **LRU crawler** can scan for expired items.

Facebook found lazy expiry wasted memory on short-lived keys that saw one burst of traffic, so it added a Transient Item Cache: a circular buffer of lists indexed by seconds until expiry, whose head bucket is evicted every second. For one key family this cut its share of the pool from 6% to 0.3% with no hit ratio change.

How long are real TTLs? In the Twitter study, more than 25% of workloads used a mean TTL shorter than 20 minutes, fewer than 25% used one longer than two days, and only 20% of workloads used a single TTL value. The authors conclude TTL bounds the useful working set, so removing expired objects should take priority over eviction.

**Predict:** A deploy restarts every application server at 12:00:00, and each one warms 10,000 popular keys from the database with the same TTL of 300 seconds. What happens at 12:05:00?

*Answer:* **All 10,000 keys expire in the same second**, and the next request for each misses at once. The database sees 10,000 extra queries in one second, five minutes after the deploy, and then again every time the keys are refilled together. Anything that stamps many keys at the same moment with the same TTL creates this synchronized expiry.

**Animation: Misses per 10 s bucket: fixed TTL against jittered TTL**
1. Fixed TTL of 300 s: all 10,000 keys expire in the bucket that starts at 300 s. In that single second the database takes 10,000 misses.
2. TTL drawn uniformly from 270 s to 330 s (plus or minus 10%): our script spreads the same 10,000 expiries over a minute, about 1,670 per bucket. The busiest single second had 195 misses instead of 10,000.

The fix is **TTL jitter**: add a random amount to each TTL so items stored together expire apart. It costs nothing and keeps the average lifetime unchanged.

Jitter helps many keys expiring together. It does nothing for *one* very popular key expiring, where thousands of requests miss the same key in the same instant; that is a stampede, and the next two lessons handle it.

Short TTLs also suit results that are expensive to compute and safe to be slightly old (a trending list, a count). The same idea works for **negative caching**: storing a marker for "no such row" with a short TTL, so repeated lookups of a missing id do not reach the database every time. DNS resolvers cache negative answers for the same reason, as the *DNS, anycast and load balancing* course explains.

> **key:** Choose a TTL as the longest staleness you can accept if an invalidation is lost, then jitter it. Use expiry for correctness bounds and memory hygiene, not as your main invalidation mechanism for data users edit.

> **tip:** In memcached, a relative TTL above 30 days silently becomes an absolute Unix timestamp in the past (in 1970 for anything under a year), so the item expires immediately. Use an absolute timestamp for long lifetimes.

**Quiz:** Why does adding random jitter to TTLs not prevent a stampede on one very hot key?
A. Jitter only works in Redis
B. Jitter makes TTLs shorter on average
C. A single key has a single expiry moment, and all its concurrent readers miss at that moment no matter how its TTL was chosen
D. Hot keys are never expired

*Answer:* C. A single key has a single expiry moment, and all its concurrent readers miss at that moment no matter how its TTL was chosen. Jitter spreads different keys apart in time. One key still expires at one instant, and every request for it arriving during the refill misses. That needs leases, locks or early refresh.

**Quiz:** A memcached client sets a key with exptime = 3,000,000 meaning about 35 days from now. What happens?
A. It expires in 35 days
B. It is treated as an absolute Unix time in February 1970, so it is already expired
C. It is capped at 30 days
D. It never expires

*Answer:* B. It is treated as an absolute Unix time in February 1970, so it is already expired. Values above 30 days of seconds (2,592,000) are interpreted as Unix timestamps. 3,000,000 seconds after the 1970 epoch is in the past, so the item expires immediately.

## Lesson 6: Cache stampedes: when one popular key expires

A **cache stampede** (also called dog-piling or a thundering herd) happens when a popular key disappears and many requests miss it at once, each one recomputing the same value. Vattani, Chierichetti and Lowenstein give the arithmetic in their 2015 VLDB paper: if the item is read 10 times per second and recomputing it takes 3 seconds, 30 requests recompute it.

$$
\text{duplicate recomputes} \approx r \times \Delta
$$
*r is the request rate for the key and Delta the recompute time. Every request that arrives before the first recompute finishes also misses.*

It gets worse under load. The paper notes stampedes are often called a cascading failure: the concurrent recomputations slow the database, which makes each recompute take longer, which widens the window and pulls in even more requests. A key read 1,000 times a second with a 3 second query would launch about 3,000 identical queries.

**Animation: Hot key expires at t = 2 s: every request in the refill misses**
1. The key is cached until t = 2 s; requests hit (small green blocks).
2. At t = 2 s the key expires. The first request misses and starts a 3 s recompute against the database.
3. Requests keep arriving during the 3 s window and each misses, so each starts its own identical recompute. At 10 requests/s that is about 30 recomputes, and they slow each other down.
4. Only when the first recompute stores the value at t = 5 s do requests hit again. Simplified: real stampedes stretch the recompute time as the database saturates.

The paper lists the standard defenses, each with a cost:

1. **External recomputation**: a background job refreshes the key before it expires. No stampede at all, but you must run and monitor that job and know which keys to refresh.
2. **Locking**: on a miss, a request tries to take a lock for the key and recomputes only if it gets it. The losers have nothing to return, so they wait, fail, or use a stale copy. The lock costs an extra write and needs its own TTL, and if the holder dies, nobody refreshes until the lock expires.
3. **Probabilistic early expiration**: each request independently decides, with a probability that rises near expiry, to recompute early. The next lesson covers it.

Leases are locking built into the cache: the token is the lock and its 10 second rate limit is the lock's TTL. memcached's meta protocol does the same with `N` (placeholder on miss, one `W` winner). Its `R` flag adds early refresh: `mg foo v t R30` returns `W` to one client once the remaining TTL drops below 30 seconds, and `Z` to the rest, who keep using the current value.

Inside a single process the same idea is called **single-flight** (one in-flight load per key, everyone else awaits it); the *Calling LLM APIs at scale* course builds one and covers its error handling.

**Serve stale while refreshing** removes the waiting. HTTP defines it in RFC 5861: `Cache-Control: max-age=600, stale-while-revalidate=30` means the response is fresh for 600 seconds, and for 30 more a cache may serve it stale while it revalidates in the background. The memcached meta protocol supports the same pattern: `md foo I T30` marks an item stale and lets it be served for at most 30 more seconds while one client, the `W` winner, refreshes it.

> **key:** A stampede costs about rate times recompute time in duplicate work. Every defense reduces it to one recompute by electing a single refresher (lock, lease, `W` flag, single-flight) and deciding what everyone else does meanwhile: wait, or serve the stale value.

> **warn:** A lock without a stale value just moves the pain: thousands of waiters pile up and retry. Pair election with a stale copy, or with short bounded waits followed by a fallback.

**Quiz:** A key gets 400 requests per second and recomputing it takes 0.5 s. Roughly how many duplicate recomputes does one expiry cause with no protection?
A. 200
B. 2
C. 20
D. 800

*Answer:* A. 200. r times Delta = 400 times 0.5 = 200. Each request in the half-second refill window misses and recomputes.

**Quiz:** The lock-holder crashes halfway through a recompute. With a plain lock and no stale value, what do other requests see?
A. The old value, served stale
B. Misses until the lock's own TTL expires and someone else takes it
C. An immediate recompute by the next request
D. The database pushes the value to the cache

*Answer:* B. Misses until the lock's own TTL expires and someone else takes it. The paper points out locking is not fault-tolerant: until the lock expires, no one else may recompute, and with no stale copy there is nothing to return. That is why lock TTLs must be short and stale values are kept.

## Lesson 7: Probabilistic early expiration with XFetch

Locks need coordination. Probabilistic early expiration needs none: each request pretends it is slightly in the future, and if the item would be expired at that future time, it recomputes now. Since requests jump by different random amounts, usually one or a few requests refresh the key a little before it expires, and everyone else keeps hitting the old value.

The question is how far to jump. Perl's CHI caching module jumped by a uniform random amount. Vattani and colleagues proved that an **exponential** jump is optimal and called the algorithm **XFetch**.

$$
\text{recompute if}\quad t_{\text{now}} - \Delta\,\beta\,\ln(U) \;\ge\; t_{\text{expiry}},\qquad U \sim \text{Uniform}(0,1)
$$
*Delta is how long the last recompute took (stored with the value), beta is a tuning knob with default 1, and ln is the natural log. Because ln(U) is negative, minus Delta beta ln(U) is a positive jump into the future with an exponential distribution of mean Delta times beta.*

Read the rule for one request arriving $x$ seconds before expiry. It recomputes if its random jump is at least $x$. For an exponential jump with mean $\Delta\beta$, that probability is $e^{-x/(\Delta\beta)}$. Far from expiry it is almost zero; at expiry it reaches 1; in between it rises smoothly, with a scale set by how slow the recompute is.

**Animation: Chance that one request recomputes early**
1. Recompute takes 3 s, beta = 1. A request 3 s before expiry recomputes with probability e to the minus 1, about 37%; 9 s before, about 5%; 15 s before, under 1%.
2. Raise beta to 2: the curve stretches, so refreshes happen earlier. Fewer requests are left racing near expiry, at the cost of recomputing a little sooner.
3. A fast recompute (0.5 s) needs only a short head start, so the curve hugs the expiry time. Scaling by Delta is what makes one beta work for fast and slow keys.

The paper's key result is that the stampede size does not depend on the request rate. A busier key has more requests, each with a tiny chance of jumping far enough, and the first lucky one refreshes the key long before the crowd near expiry arrives. Higher traffic makes the refresh happen earlier, but only slowly, roughly with the logarithm of the rate.

**Predict:** Simulate a key with a 3 s recompute. Requests arrive at random (Poisson) at 10, 100 or 1,000 per second. Without protection the number of recomputes per expiry is about 30, 300 and 3,000. What do you expect with XFetch and beta = 1?

*Answer:* **About 2.7 every time.** Our simulation (1,000 expiries per setting) measured an average of 2.69, 2.84 and 2.62 recomputes per expiry at 10, 100 and 1,000 requests/s. What changed with traffic was timing: the refresh happened on average 11.9, 18.6 and 25.9 seconds before expiry. With beta = 2 the average fell to about 1.6 recomputes, refreshing 28 to 56 seconds early.

**Animation: Recomputes per expiry, simulated (3 s recompute, Poisson requests)**
1. No protection: duplicate recomputes grow with the request rate, about rate times 3 s plus the first one.
2. XFetch, beta = 1: about 2.7 recomputes per expiry at every rate. The extras come from requests that also jumped past expiry during the 3 s while the first refresh was running.
3. XFetch, beta = 2: about 1.6 per expiry, with refreshes 28 to 56 s early. Beta trades a little freshness for fewer duplicates.

**Animation: XFetch around a plain key-value cache**
1. Read the entry. XFetch stores the recompute time Delta and the expiry next to the value, since many caches do not return the expiry.
2. This request draws U = 0.2, so the jump is 3 times 1.61, about 4.8 s. Now plus 4.8 is 1004.8, before expiry 1012, so it serves the cached value.
3. A later request at now = 1009 draws U = 0.3, a jump of 3.6 s: 1012.6 is past expiry, so it recomputes early while others still hit.
4. It stores the new value with the measured Delta and an expiry one TTL (300 s here) after the recompute finished. No lock, no coordination, no waiting clients.

Practical notes from the paper: if the cache cannot return an item's expiry, store it inside the value as the code does. Measuring $\Delta$ on every recompute adapts automatically when the database slows. Because XFetch only acts on keys that are being read, cold keys simply expire, unlike a background refresher that recomputes everything.

XFetch handles expiry. It cannot help when a key vanishes because of a delete or eviction, since there is no cached entry to jump ahead of; leases or locks cover those.

> **key:** XFetch: recompute when now minus Delta times beta times ln(rand) reaches the expiry. The stampede stays at a couple of recomputes regardless of traffic, with no locks, using only a stored Delta and expiry.

**Quiz:** Key A takes 0.2 s to recompute, key B takes 8 s. Both use XFetch with beta = 1. Which statement is right?
A. Both refresh at the same time before expiry
B. A refreshes earlier because it is faster
C. B starts refreshing much earlier, because the jump is scaled by its longer Delta
D. XFetch only works if all keys have the same Delta

*Answer:* C. B starts refreshing much earlier, because the jump is scaled by its longer Delta. The jump is exponential with mean Delta times beta, so the slow key looks 40 times further ahead. That gives a slow recompute time to finish before the old value expires.

**Quiz:** A key is deleted by an invalidation, and 500 requests miss it at once. Does XFetch prevent this stampede?
A. Yes, it always prevents stampedes
B. Yes, if beta is set high enough
C. Only if the TTL is jittered
D. No: there is no cached entry left to expire early, so every request takes the miss path; this needs a lease, lock or single-flight

*Answer:* D. No: there is no cached entry left to expire early, so every request takes the miss path; this needs a lease, lock or single-flight. XFetch acts before a known expiry. Deletes and evictions remove the entry outright. Facebook's leases handle exactly this case, since they rate-limit tokens on any miss.

## Lesson 8: Invalidation at scale: deletes from the database commit log

With one cache cluster, the web server that writes can delete the key itself. Facebook grew past that: a **region** holds one storage cluster (the databases) and several **frontend clusters**, each with its own web servers and memcached servers. A popular key can be cached in every frontend cluster, so a write must delete it in all of them.

The naive plan is for each web server to broadcast its deletes to every cluster. Facebook's paper lists two problems: web servers batch deletes poorly, so packet rates are high, and when a systemic problem happens, such as deletes misrouted by a configuration error, there is no record to replay. That used to require a rolling restart of the whole memcache fleet.

Their fix moves invalidation to the database. SQL statements that change data are amended with the memcache keys to invalidate once the transaction commits. A daemon called **mcsqueal** runs on every database, reads the statements its database commits, extracts the deletes, and broadcasts them to every frontend cluster in the region. Because the deletes ride in the database's own reliable commit log, they can be replayed if lost or misrouted.

**Animation: Facebook's invalidation pipeline (simplified)**
1. A web server writes to MySQL. The SQL statement carries the keys to delete, and the transaction commits to the log.
2. mcsqueal tails the commit log and extracts the deletes. Nothing is sent before the commit, so no delete can arrive ahead of the data it invalidates.
3. Deletes are batched into few packets and sent to dedicated mcrouter instances in each frontend cluster, which unpack them and route each delete to the memcached server that owns the key.
4. The writing web server also deletes in its own cluster right away, so the same user sees their write on the next page load (read-after-write) without waiting for the pipeline.

Two numbers from the paper show the economics. Batching gave an 18 times improvement in the median number of deletes per packet. And only 4% of all deletes issued actually removed a cached item: most deleted keys were not cached in that cluster at the time. Invalidation traffic is mostly wasted work, which is why it has to be cheap per delete.

When downstream components are unresponsive, databases and mcrouters buffer deletes and replay them later. Meanwhile the chance of reading stale data rises, a trade Facebook accepted over taking clusters offline.

The general pattern is **change data capture** (CDC): treat the database's commit log as the stream of truth and derive cache invalidations from it, instead of trusting every application path to remember its deletes. It also covers a writer that crashes between the commit and its delete, which would otherwise leave stale data until the TTL ends. The *Online data migration (dual-write and backfill)* course covers CDC delivery semantics and the transactional outbox; this course only needs the idea that the log orders and retains the invalidations.

**Predict:** Why is it important that mcsqueal sends deletes only after reading them from the commit log, rather than the web server sending them at the moment it issues the UPDATE?

*Answer:* A delete sent before commit can arrive while the transaction is still running. A reader in another cluster then misses, reads the old row and refills the cache, and the old value stays after the commit (the delete-first bug from lesson 3, now across clusters). Reading from the commit log guarantees every delete follows its commit, and the log makes lost deletes replayable.

> **key:** Derive invalidations from the database commit log: they arrive after the commit, they cover every write path, and they can be replayed. Keep a direct local delete from the writer for read-your-writes.

> **warn:** Invalidation pipelines lag. Between commit and delivery, other clusters serve the old value; a stalled pipeline turns that window into minutes. Monitor pipeline lag the way you monitor replication lag.

**Quiz:** Facebook observed that only 4% of deletes actually removed a cached item. What does that imply for design?
A. Most deletes can be dropped safely
B. Deletes are cheap but numerous, so they must be batched and routed efficiently; the sender cannot know which clusters hold the key
C. The cache hit ratio is 4%
D. Most keys are never written

*Answer:* B. Deletes are cheap but numerous, so they must be batched and routed efficiently; the sender cannot know which clusters hold the key. The database cannot cheaply know which frontend clusters currently hold a key, so it must send every delete everywhere. Since 96% are no-ops, the cost per delete has to be low, hence batching (18 times more deletes per packet).

## Lesson 9: Inside memcached: slab classes, segmented LRU and rebalancing

memcached is deliberately simple: a multithreaded in-memory hash table that speaks get, set, delete and friends, with no server-to-server communication. Facebook kept it that way and put the distributed logic into clients and the mcrouter proxy. What is inside one server still matters, because memory layout decides how many items fit and which ones get evicted.

memcached avoids calling `malloc` per item. Its **slab allocator** splits memory into 1 MiB **pages**, and assigns each page to a **slab class**. Every class cuts its pages into equal **chunks** of one size, and an item goes into the smallest class whose chunk fits its header, key and value. Chunk sizes grow by a **growth factor**, 1.25 by default (the `-f` option), and are rounded up to multiples of 8 bytes.

The first chunk is the 48-byte item header plus the default 48 bytes of room for a small key and value: 96 bytes.

**Animation: Default memcached slab classes (first 8 of 39)**
1. From the default settings in memcached's source (factor 1.25, 1 MiB pages, 8-byte alignment), our script reproduces the class table that memcached -vv prints. Class 1 fits 10,922 chunks of 96 bytes in one page.
2. A 130-byte item (header, key and value together) does not fit class 2 (120 bytes), so it takes a 152-byte chunk in class 3. The other 22 bytes, 14.5%, are wasted.
3. Worst case: an item 1 byte larger than a chunk lands in the next class and wastes about 20% (a 385-byte item in the 480-byte chunk wastes 95 bytes, 19.8%). A smaller factor wastes less per item but needs more classes.

Slabs create a second problem. Each class has its own LRU list and evicts from its own tail, and pages handed to a class early stay there. If the workload shifts from small to large items, the large class evicts hot items while the small class holds pages full of cold ones. The Twitter study saw object sizes shift over time, both daily and in sudden short bursts, and named this a challenge for slab-based caches.

The fix is **slab rebalancing**: move pages between classes. Facebook's version moves a page to a class that is evicting items used at least 20% more recently than the average of other classes' least recently used items, approximating one global LRU. Open-source memcached has slab reassignment and an automove background thread, both on by default in current source.

**Animation: memcached's segmented LRU per slab class**
1. New items enter HOT. In memcached's default segmented mode, HOT is capped at 20% and WARM at 40% of the class's memory; COLD has no cap.
2. Items flow from HOT and WARM down into COLD as limits are reached. Items never read again pass through COLD and are evicted from its tail.
3. An item read while in COLD is moved to WARM, where it is protected (active HOT items also go to WARM, an edge not drawn). A scan of one-time keys therefore cannot flush the items that are read repeatedly.

This **segmented LRU** came with the `lru_maintainer` background thread and is the default in current memcached (`lru_segmented = true`, `hot_lru_pct = 20`, `warm_lru_pct = 40` in the source). memcached's notes give its two goals: protect active items from scans, and keep LRU locks off most reads, since items are only moved when they reach the bottom of a list. The idea is the same family as 2Q and segmented LRU taught in *Buffer pools and page eviction*.

The Twitter study adds a caution: under reasonable cache sizes, plain FIFO often performed about as well as LRU on their production traces.

> **key:** In memcached an item's size picks its slab class, and eviction happens within that class. Hit ratio problems can be memory layout problems: check per-class evictions and item ages, not just the global numbers.

> **tip:** The largest normal chunk is half a page (512 KiB by default). Bigger items, up to the 1 MiB item size limit, are stored as chains of chunks.

**Quiz:** A memcached server has free memory in its 192-byte class but keeps evicting recently used items from its 4,544-byte class. What is the likely cause?
A. The hash table is full
B. The growth factor is too large
C. Pages were assigned to small classes earlier and the workload shifted toward larger items; the large class has too few pages
D. The LRU crawler is disabled

*Answer:* C. Pages were assigned to small classes earlier and the workload shifted toward larger items; the large class has too few pages. Each class evicts only from its own LRU. Without page rebalancing, memory stays where it was first assigned. Slab reassignment and automove exist to move pages to the class that is evicting younger items.

**Quiz:** Why does a segmented LRU keep a one-time scan of a million keys from flushing the hot set?
A. Scanned keys enter HOT and age into COLD without ever being read again, so they are evicted from COLD while repeatedly read items sit protected in WARM
B. Scanned keys are rejected
C. Scans are limited to 20% of memory by the hash table
D. It uses random eviction

*Answer:* A. Scanned keys enter HOT and age into COLD without ever being read again, so they are evicted from COLD while repeatedly read items sit protected in WARM. Only items hit while in COLD (or active in HOT) are promoted to WARM. One-time keys flow HOT to COLD to out, which is exactly the scan resistance memcached's notes describe.

## Lesson 10: Redis as a cache: maxmemory, sampled LRU and LFU counters

Redis is a data structure server, not only a cache, so cache behavior is opt-in. You set a memory limit with `maxmemory` (for example `maxmemory 100mb`); 0 means no limit, the default on 64-bit systems. When a write pushes memory over the limit, Redis evicts keys by the `maxmemory-policy` until it is back under.

In 2024, after a Redis license change, the Linux Foundation launched **Valkey**, a BSD-licensed project that continues from Redis 7.2.4; Redis 8 (2025) then added AGPLv3 as a license option. The maxmemory settings below come from that shared code base. Newer policies are release specific, so check your server's docs.

The docs note that one command adding a lot of data, such as storing a big set intersection, can temporarily exceed the limit by a large amount.

The long-standing policies:

- `noeviction`: refuse writes that would add data; reads still work.
- `allkeys-lru`, `allkeys-lfu`, `allkeys-random`: choose victims among all keys.
- `volatile-lru`, `volatile-lfu`, `volatile-random`: choose only among keys with a TTL; with no such keys they behave like `noeviction`.
- `volatile-ttl`: evict the key with the shortest remaining TTL.

The docs recommend `allkeys-lru` as the default when some keys are much more popular than others, and running separate instances rather than mixing cache keys and persistent keys under a `volatile-*` policy. Redis 8.6 added `allkeys-lrm` and `volatile-lrm` (least recently *modified*: only writes refresh the timestamp), and newer releases can protect individual keys from eviction, so check the docs for your version.

Redis does not keep an exact LRU list, because that costs memory per key. It **samples**: to evict, it picks a few random keys (`maxmemory-samples`, default 5), and evicts the one idle longest. Since Redis 3.0 it also keeps a small pool of good candidates across rounds (16 entries in `evict.c`), which brings the result close to true LRU. The docs report that 10 samples approximate theoretical LRU very closely, at some extra CPU.

**Animation: Sampled eviction in a toy keyspace (idle seconds per key)**
1. Twelve keys and their idle times. True LRU would evict k7, idle 90 s. Redis does not look at all of them.
2. It samples 5 keys at random (k1, k4, k6, k9, k11) and adds them to the candidate pool ranked by idle time.
3. The most idle candidate, k9 at 70 s, is evicted. Not the global oldest, but close; the pool keeps k4 (55 s) for the next round. With a power-law workload the docs found almost no difference from true LRU.

**LFU** (least frequently used) evicts keys with the fewest accesses, and Redis packs it into 8 bits per key. The counter is logarithmic and probabilistic, a Morris-style counter: an approximate counter that stores roughly the logarithm of the count by incrementing with a probability that falls as the count grows. In `evict.c`, each access increments it with probability $1/(\max(c-5,0)\cdot f + 1)$, where $c$ is the current value, 5 is the starting value given to new keys (so young keys almost always count up), and $f$ is `lfu-log-factor` (default 10). The counter saturates at 255. A **decay** step lowers it by one for every `lfu-decay-time` minutes (default 1) the key was not accessed, so old popularity fades.

**Animation: Redis LFU counter after N hits (table from the Redis docs)**
1. lfu-log-factor 10, the default: 10 after 100 hits, 18 after 1,000, 142 after 100K, and saturated at 255 by 1M. It separates keys from about 100 up to roughly 1M hits.
2. Factor 1: fine resolution for rarely read keys, but everything above about 100K hits looks the same (255).
3. Factor 100: coarse at the low end but still separates keys with millions of hits. Our own simulation of the evict.c rule matched these within a few counts.

Expiry and eviction are separate. A key with a TTL is removed when it expires (passively on access or by the active sampler), whether or not memory is tight; eviction only runs above `maxmemory`. The docs suggest checking `evicted_keys` and `expired_keys` in INFO when the hit ratio is low: many evictions suggest the wrong policy or too little memory, many expirations suggest TTLs that are too short.

With replication or persistence, Redis buffers updates for replicas and the append-only file outside the `maxmemory` count, so the docs advise leaving RAM headroom below the machine's total.

> **key:** Redis eviction is sampled, not exact: LRU from a random sample plus a small candidate pool, LFU from an 8-bit logarithmic counter with decay. Pick `allkeys-lru` or `allkeys-lfu` for a pure cache, and tune samples or the LFU factor only after measuring hit ratio.

**Quiz:** A Redis instance used purely as a cache is set to `volatile-lru`, but the application never sets TTLs. What happens when memory reaches maxmemory?
A. Redis evicts least recently used keys anyway
B. Redis deletes random keys
C. Redis raises maxmemory automatically
D. Writes that add data start failing, because volatile policies behave like noeviction when no keys have a TTL

*Answer:* D. Writes that add data start failing, because volatile policies behave like noeviction when no keys have a TTL. volatile-* policies only consider keys with an expiration. With none, there is nothing to evict, so Redis returns errors on commands that would add memory, as with noeviction.

**Quiz:** With lfu-log-factor 10, why can a key accessed 2 million times and one accessed 50 million times not be told apart by LFU?
A. Counters are reset every minute
B. LFU only counts writes
C. Both counters have saturated at 255, the 8-bit maximum
D. The decay time is too long

*Answer:* C. Both counters have saturated at 255, the 8-bit maximum. At factor 10 the counter reaches 255 by about 1M hits per the docs' table. Above that, all keys look equally hot; a higher factor extends the range at the cost of low-end resolution.

## Lesson 11: Spreading keys: client hashing, mcrouter and Redis Cluster slots

A memcached server knows nothing about the others. At Facebook, clients map each key to a server with consistent hashing (the ring from the prerequisite course), using a server list pushed by a configuration system. That client logic ships two ways: as a library inside the application, or as **mcrouter**, a proxy that speaks the memcached protocol and routes requests for the application. Its wiki lists connection pooling, prefix routing, replicated pools, cold cache warm-up and a reliable delete stream among its features. Since version 1.6.23, memcached also ships a **built-in proxy** (enabled at build time) that routes each key to a backend pool by consistent hash, configured in Lua, so new deployments can get the same routing without a separate project.

Spreading keys creates a fan-out problem. A page needs hundreds of keys, and those keys live on many servers, so every web server talks to every memcached server within a short time. Facebook calls this the **all-to-all** pattern. When responses from many servers arrive at once they can overflow switch buffers, which is called **incast congestion**.

Facebook's client builds a directed acyclic graph (DAG) of data dependencies and fetches everything independent in parallel batches, averaging 24 keys per request. A sliding window caps outstanding requests: it grows slowly on success and shrinks when a request goes unanswered, like TCP's congestion window but across all destinations.

Two more choices from the paper. Gets travel over **UDP**, connectionless and directly from each web thread, cutting latency about 20% against TCP through mcrouter; at peak 0.25% of gets were discarded and simply treated as misses. Sets and deletes go over **TCP** through a local mcrouter, because a state change must be confirmed.

And sometimes splitting further is the wrong move. The consistent hashing course showed that Facebook replicates some hot key families within a pool; the paper's arithmetic shows why. Take a server holding 100 items that serves 500k requests/s, each request asking for 100 keys. To reach 1M requests/s, splitting the keys across two servers means every request now goes to both, so each still sees 1M requests/s. Replicating all 100 items to two servers sends each request to one replica: 500k each.

**Animation: Per-server load at 1M requests/s of 100 keys each**
1. One server: 1M requests/s, double what it can handle (500k).
2. Split the keys over two servers: each request needs keys from both, so each server still receives all 1M requests (with about 50 keys each). Splitting did not help.
3. Replicate all keys to two servers: each request goes to one replica, 500k each. The cost is double memory and every invalidation must reach both replicas.

**Redis Cluster** moves the map into the servers. The keyspace is split into 16,384 **hash slots**, and each primary node owns a subset. A key's slot is `CRC16(key) mod 16384`, where CRC16 is a 16-bit cyclic redundancy check (a cheap checksum used here as a hash), in its XMODEM variant; the spec gives its check value for the string 123456789 as 31C3 in hex, which our implementation reproduces.

Multi-key commands need all keys in one slot. **Hash tags** force that: if a key contains `{...}` with at least one character inside, only that substring is hashed.

**Animation: Hash slots computed with the cluster spec's CRC16**
1. user:1000 and user:1001 hash to slots 1649 and 5712: unrelated keys land in unrelated slots, probably on different nodes.
2. {user1000}.following and {user1000}.followers hash only the tag user1000, so both land in slot 3443 and can be used together in one multi-key command.
3. foo{}{bar}: the first braces are empty, so the whole key is hashed (slot 8363). The rule uses the first opening brace and the first closing brace after it.

Cells are abbreviated: u:1000 is user:1000, {u}.fg is {user1000}.following, {u}.fs is {user1000}.followers and foo{} is foo{}{bar}.

Clients cache the slot map. If a node receives a key whose slot it does not own, it replies `-MOVED 3999 127.0.0.1:6381`: the slot lives there now, update your map. During a slot migration the reply is `-ASK`: send only this one query to the target node, prefixed by the `ASKING` command, and keep using the old node for later queries, because some keys of the slot are still there.

**Animation: Redirects in Redis Cluster**
1. The client's map says slot 3999 is on node A, but it was moved to node B. A answers MOVED, and the client updates its map and retries on B.
2. Slot 8 is migrating from A to B. This key was already moved, so A answers ASK. The client sends ASKING then the query to B, but does not change its map: other keys of slot 8 may still be on A.

> **key:** Client-side hashing (memcached with consistent hashing, often through mcrouter) keeps servers simple and puts routing, batching and flow control in the client. Redis Cluster puts a 16,384-slot map in the servers and corrects stale client maps with MOVED and ASK.

**Quiz:** A Redis Cluster client runs `MGET cart:42:items cart:42:total` and gets a CROSSSLOT error. What is the standard fix?
A. Increase the number of slots
B. Rename the keys with a hash tag, such as {cart:42}:items and {cart:42}:total, so both hash to one slot
C. Send the MGET to every node
D. Use ASKING before the command

*Answer:* B. Rename the keys with a hash tag, such as {cart:42}:items and {cart:42}:total, so both hash to one slot. Multi-key commands need every key in one slot. A hash tag makes only the braced part count for slot selection, so related keys are placed together.

**Quiz:** Why did Facebook replicate some small, hot key families within a pool instead of splitting them over more servers?
A. Requests fetch many of those keys at once, so splitting sends every request to every server and does not lower per-server request rate; replicas each take a share of whole requests
B. Replication uses less memory
C. Splitting breaks consistent hashing
D. memcached cannot store more than 100 items

*Answer:* A. Requests fetch many of those keys at once, so splitting sends every request to every server and does not lower per-server request rate; replicas each take a share of whole requests. Per-request overhead dominates for multigets. Splitting divides the keys but not the requests; replication divides the requests. The price is extra memory and delivering invalidations to all replicas.

## Lesson 12: Near caches: a cache inside the application process

Even a sub-millisecond network hop is slow next to reading local memory. A **near cache** (or client-side cache) keeps the hottest values inside each application process. The Redis docs describe the pattern's two wins: data is available with very small latency, and the remote system receives fewer queries.

The cost is that there are now hundreds of copies, one per application server, and every one must learn about writes.

The simple answer is a short TTL on local copies and accepting staleness up to that TTL. Publishing invalidations over pub/sub (publish/subscribe channels, where every subscriber gets every message) works but, the docs note, sends every invalidation to every client whether or not it holds the key.

Redis 6 added server-assisted client-side caching, called **tracking**. In the default mode the server remembers which keys each client read, and when one of them is modified, expires or is evicted, it sends that client an invalidation message. Clients must then drop the key.

**Animation: Redis tracking: the server tells clients which local copies to drop**
1. Client 1 turns tracking on and reads foo. The server records that client 1 may now have foo cached locally.
2. Client 1 serves foo from its own memory for later requests, with no network round trip.
3. Client 2 changes foo. The server sends INVALIDATE foo to client 1 only, because only client 1 was tracked for that key.
4. Client 1 drops foo. Its next read goes to the server, gets baz, and is tracked again.

Tracking state costs server memory, so Redis bounds it. All tracking lives in one global **invalidation table** with a maximum size; when it is full, Redis evicts an entry by pretending that key was modified and sending the invalidation, which makes clients drop a copy that was still valid. The table stores client IDs, not pointers, and ignores database numbers to stay small.

**Broadcasting mode** (`BCAST`) keeps no per-client state: clients subscribe to key prefixes such as `user:` and receive an invalidation for every matching key that changes. `OPTIN` caches only keys the client marks, and `NOLOOP` skips invalidations for a client's own writes.

**Predict:** A client uses two connections: one for data, one for invalidations. It sends GET foo on the data connection. Another client changes foo. The invalidation arrives on the second connection before the GET reply arrives on the first. What goes wrong, and how do the Redis docs suggest fixing it?

*Answer:* The client applies the invalidation (nothing to drop yet), then receives the old value and caches it, and keeps serving it: a stale set, exactly like lesson 4 but inside the client. The docs' fix: before sending the GET, put a placeholder ("caching-in-progress") in the local cache. An invalidation deletes the placeholder, and when the reply arrives the client stores it only if the placeholder is still there. With one connection carrying both, ordering is known and the race cannot happen.

Two more rules from the docs. If the invalidation connection is lost, flush the local cache, since invalidations may have been missed; ping that connection periodically and treat silence as a lost connection. And put a maximum TTL on every locally cached key, even keys with no TTL on the server, as a backstop against bugs and connection problems.

Near caches also blunt hot keys: a key read 100,000 times a second by 500 application servers costs the remote cache roughly one fetch per server per refresh, instead of every read.

> **key:** A near cache is the same cache-aside problem multiplied by every application process. Use a short max TTL as the bound, server-driven invalidation (tracking) to stay fresh, placeholders to avoid the fill race, and a full flush whenever invalidations might have been missed.

> **warn:** Only cache locally what is read often and changes at a reasonable rate. The Redis docs give a counter that is incremented continuously as a bad example: it would be invalidated constantly.

**Quiz:** A client's invalidation connection drops for 20 seconds and then reconnects. What should the client do with its local cache?
A. Keep it; tracking resumes on reconnect
B. Flush it, because invalidations sent during the outage were lost
C. Flush only keys with a TTL
D. Ask Redis to resend missed invalidations

*Answer:* B. Flush it, because invalidations sent during the outage were lost. Invalidation messages are not queued for a disconnected client. Any key changed during the gap may be stale locally, and the client cannot know which, so the docs say to flush the local cache.

## Lesson 13: When cache servers fail: Gutter, cold clusters and warm restarts

Lesson 1 showed that losing a 99% cache sends the database 100 times its sized load. Failures expose that load. Facebook distinguishes two scales: a few hosts unreachable (a network glitch or a dead server), and a widespread outage of a large part of a cluster. For a whole cluster they divert user traffic to other clusters; for a few hosts, automated remediation can take up to a few minutes, long enough for a cascading failure.

**Predict:** One memcached server out of 100 dies. The obvious fix is to remove it from the hash ring so its keys move to the remaining servers. Why might that cause a second failure?

*Answer:* Key popularity is not uniform. Facebook notes a single key can account for 20% of a server's requests. Rehashing moves the dead server's hot keys onto a neighbor, which may be overloaded and fail too, moving its keys again: a cascade. Also, every moved key misses once, so the database sees that server's full load until the new owners warm up.

Facebook's answer is **Gutter**: a small pool of idle machines, about 1% of a cluster's memcached servers. When a get gets no response, the client assumes the server failed and retries against Gutter. If Gutter misses, the client queries the database and inserts the result into Gutter. Gutter entries expire quickly, so Gutter needs no invalidations, at the cost of slightly stale data.

The results: client-visible failures fell by 99%, 10% to 25% of failures became hits each day, and when a server fails entirely, Gutter hit rates exceed 35% in under 4 minutes and often approach 50%.

**Animation: Gutter: failed gets go to a spare pool, not a rehashed neighbor**
1. Normal path: the client hashes the key to memcached server 2 and gets a hit.
2. Server 2 stops answering. The client does not rehash the key onto server 1 or 3, which could overload them with server 2's hot keys.
3. Instead it retries on the Gutter pool. On a Gutter miss it reads the database and stores the value in Gutter with a short TTL, so later readers of that key hit Gutter.

An empty cache is a slower failure of the same kind. When a new cluster comes online, a cluster fails, or maintenance empties caches, hit rates are very poor. Our toy model shows the shape: an LRU cache holding 20% of 100,000 keys, under Zipf-distributed requests (a few keys are very popular, most are rare), reaches a steady miss ratio of about 10.7%, but in its first 5,000 requests it misses 35.5% of the time.

**Animation: Cold start in a toy model: miss ratio per window of 5,000 requests**
1. Simulated LRU cache of 20,000 entries, 100,000 keys with Zipf exponent 1.1. The first window misses 35.5%: the database sees 3.3 times its steady load.
2. The miss ratio decays toward the steady 10.7% (average of windows 41 to 60). In a real cluster the same curve stretches over hours: Facebook says a memcached server reaches 90% of its peak hit rate within a few hours.

**Cold Cluster Warmup**, recalled from the consistent hashing course, lets clients in the cold cluster fetch misses from a warm cluster instead of the databases, bringing cold clusters to full capacity in a few hours instead of a few days.

It has a race: a client in the cold cluster updates the database, and another client fetches the old value from the warm cluster before the warm cluster received the delete, then stores it in the cold cluster indefinitely. The fix uses delete **hold-off**: deletes in the cold cluster carry a two second hold-off during which `add` is rejected. The client fills the cold cluster with `add`, and a failed add means newer data exists, so it refetches from the database. The paper admits deletes delayed beyond two seconds could still slip through, and turns warmup off once the hit rate stabilizes.

Planned restarts are a third case. Facebook found upgrading a set of memcached servers could take over 12 hours, because database load had to be managed while each one warmed up, so they kept cached data in System V shared memory across upgrades. Open-source memcached 1.5.18 and newer offers **warm restart**: start with `-e /tmpfs_mount/memory_file`, send SIGUSR1 to shut down cleanly, and item memory is recovered on restart.

The docs carry a warning that matters for correctness: while the instance is stopped it misses deletes and sets, so restart only if updates are paused or buffered, or you will serve data invalidated during the gap. Redis can reload an RDB snapshot (a point-in-time dump of the dataset) or its AOF (append-only file of write commands) on startup, and its docs note persistence is sometimes disabled entirely for pure caches.

> **key:** Failures are hit-ratio events. Route failed gets to a small short-TTL spare pool instead of rehashing hot keys onto neighbors, warm empty caches from warm peers rather than the database, and remember that any cache that was down missed its invalidations.

**Quiz:** Why do Gutter entries use a short TTL instead of receiving invalidations?
A. Gutter servers cannot process deletes
B. Short TTLs raise Gutter's hit rate
C. It keeps Gutter simple: no invalidation routing for a temporary pool, with staleness bounded by the short TTL
D. Invalidations would go to the failed server anyway

*Answer:* C. It keeps Gutter simple: no invalidation routing for a temporary pool, with staleness bounded by the short TTL. Gutter stands in for arbitrary failed servers, so routing every delete there too would be complex. A short expiry bounds how stale a Gutter value can be, which Facebook accepted for the failure window.

**Quiz:** A memcached warm restart takes 90 seconds. During that time, 300 keys on that server are updated in the database and their deletes fail. What happens after the restart?
A. The deletes are replayed automatically by memcached
B. The restart detects the changes and discards those items
C. The cache comes up empty
D. The restarted server serves the old values for those 300 keys until their TTLs end or they are invalidated again

*Answer:* D. The restarted server serves the old values for those 300 keys until their TTLs end or they are invalidated again. Warm restart restores memory, not missed traffic. The docs warn that deletes and sets during the stop are lost, so the old values are served. Pair restarts with paused or replayable invalidations, such as a commit-log pipeline that buffers and replays.

## Lesson 14: Across regions: replica lag and remote markers

Facebook runs several **regions** (geographic sites). One region holds the master databases; the others hold read-only replicas kept current by MySQL replication. Web servers in every region read their local memcached and local replica, which keeps latency low. The cost is that replicas lag the master, and the cache can be filled from a replica that has not seen a write yet.

**Writes from the master region.** A web server there must not delete keys in replica regions directly: the delete could arrive before replication brings the new row, a reader there misses, reads the old row from the lagging replica, and caches it. This is why Facebook's invalidations come from mcsqueal: in each replica region the daemon reads deletes from *that region's* replica database, so a key is deleted only after the local replica has applied the change. The paper notes they built mcsqueal after scaling to multiple regions.

**Writes from a non-master region** are harder. A user updates their profile in a replica region; the write goes to the master, but their next page load reads the local replica, which may not have it yet, and could cache the old value.

Facebook uses a **remote marker** $r_k$. To update data behind key $k$, the web server (1) sets $r_k$ in a regional pool, (2) writes to the master, embedding $k$ and $r_k$ in the SQL statement to be invalidated, and (3) deletes $k$ in its local cluster. A later miss on $k$ checks for $r_k$: if present, it reads from the master region; if absent, from the local replica.

**Animation: Remote marker: a write from a replica region**
1. The web server in the replica region sets the remote marker r:k, sends the write to the master database across regions, and deletes k locally.
2. A read misses on k. The marker is present, so the local replica may be behind: read from the master region instead, paying cross-region latency.
3. Replication delivers the write to the local replica, and the local invalidation daemon deletes k and r:k. Later misses read the local replica again, which is now current.

The paper is candid about the limits. A remote marker is not a normal cache entry: evicting a cache entry is always safe, but evicting a marker removes the signal that the replica is stale. Concurrent modifications of one key can delete a marker another in-flight operation still needed. In practice both were rare. Facebook describes the overall model as best-effort eventual consistency with an emphasis on performance and availability, which they built because stricter semantics proved too expensive at their scale.

The delete stream shares the inter-region channel with database replication, which saves bandwidth on expensive long-distance links.

**Predict:** Why does Facebook trade extra latency for correctness only on misses for keys with a marker, rather than reading the master on every miss after any write?

*Answer:* Because the marker narrows the expensive path to the keys and time window where staleness is possible. Most misses are for keys nobody just wrote, and they keep reading the nearby replica. Only a recently written key, between the write and its replication, pays the cross-region round trip.

> **key:** With lagging replicas, invalidate a region's cache only after that region's database has the change (invalidations from the local replica's log), and mark recently written keys so misses read the master until replication catches up.

> **warn:** A marker stored in a cache can be evicted, and then its protection silently disappears. Anything whose loss changes correctness, not just load, is not really cache data; Facebook kept markers in a regional pool and accepted rare failures.

**Quiz:** A web server in the master region deletes key k in a replica region's cache immediately after committing. What can go wrong?
A. Nothing, the delete is idempotent
B. A reader in the replica region misses, reads the old row from the lagging replica, and caches it after the delete, leaving stale data
C. The master database rejects the delete
D. The replica region's memcached crashes

*Answer:* B. A reader in the replica region misses, reads the old row from the lagging replica, and caches it after the delete, leaving stale data. The delete raced ahead of replication. Driving deletes from each region's own replica stream ensures k is deleted only after the local database holds the new value.

## Lesson 15: Lab: a cache-aside client with leases, under a race and a stampede

Time to run the two central failure modes and fix them with one mechanism. The toy below is a single-process model built with Python's asyncio: `LeaseCache` imitates memcached with Facebook-style leases (a token on miss, wait if someone else holds it, set only with a valid token, delete voids the token), `DB` counts queries and takes 50 ms per read, and `fetch` is the cache-aside read path.

```
import asyncio, itertools

class LeaseCache:
    """Toy memcached with leases (after Nishtala et al., NSDI 2013)."""
    def __init__(self, use_leases=True):
        self.data, self.leases = {}, {}
        self.use_leases, self.tok = use_leases, itertools.count(1)
    def get(self, k):
        if k in self.data: return ('hit', self.data[k])
        if not self.use_leases: return ('miss', None)
        if k in self.leases: return ('wait', None)   # someone else refills
        t = next(self.tok); self.leases[k] = t
        return ('lease', t)
    def set(self, k, v, token=None):
        if self.use_leases and self.leases.get(k) != token:
            return False                              # lease gone: stale set
        self.leases.pop(k, None); self.data[k] = v
        return True
    def delete(self, k):
        self.data.pop(k, None); self.leases.pop(k, None)

class DB:
    def __init__(self): self.rows, self.queries = {'feed:42': 'v1'}, 0
    async def read(self, k):
        self.queries += 1; v = self.rows[k]
        await asyncio.sleep(0.05); return v           # 50 ms query

async def fetch(cache, db, k):
    while True:
        state, x = cache.get(k)
        if state == 'hit': return x
        if state == 'wait': await asyncio.sleep(0.01); continue
        v = await db.read(k)
        cache.set(k, v, token=x)
        return v

```
*lab.py: a toy memcached with leases, a slow database, and the cache-aside read loop. With use_leases=False, get returns a plain miss and set always succeeds. Unlike Facebook's, this toy has no 10-second token rate limit: a lease ends only on set or delete.*

```
import asyncio
from lab import LeaseCache, DB, fetch

async def stale_set(use_leases):
    c, db = LeaseCache(use_leases), DB()
    reader = asyncio.create_task(fetch(c, db, 'feed:42'))  # misses, reads v1
    await asyncio.sleep(0.01)
    db.rows['feed:42'] = 'v2'; c.delete('feed:42')        # writer: DB then delete
    await reader
    return c.data.get('feed:42')

async def stampede(use_leases, n=200):
    c, db = LeaseCache(use_leases), DB()
    await asyncio.gather(*(fetch(c, db, 'feed:42') for _ in range(n)))
    return db.queries

for L in (False, True):
    print(f"leases={L}: cached after race = {asyncio.run(stale_set(L))}, "
          f"DB queries for 200 concurrent misses = {asyncio.run(stampede(L))}")

```
*lab_run.py: experiment 1 replays the stale-set race of lesson 4; experiment 2 sends 200 concurrent requests for a missing key.*

**Predict:** Before running: without leases, what will the cache hold after the race, and how many database queries will 200 concurrent misses make? With leases?

*Answer:* The program prints (real output, Python 3):

```
leases=False: cached after race = v1, DB queries for 200 concurrent misses = 200
leases=True: cached after race = None, DB queries for 200 concurrent misses = 1
```

Without leases the slow reader installed v1 after the writer's delete, and every concurrent miss hit the database. With leases the stale set was refused (the key is empty, so the next read fetches v2), and 199 requests waited while one refilled.

**Animation: Experiment 1 with leases, step by step**
1. The reader calls get, misses, and receives lease token 1. It starts the 50 ms database read and gets v1.
2. 10 ms later the writer commits v2 in the database and calls delete, which removes the item (absent anyway) and the lease.
3. The reader's read returns v1 and it calls set with token 1. leases.get(k) is now None, not 1, so set returns False and nothing is stored.
4. The cache is empty. The next reader gets a fresh lease, reads v2 and stores it: correct, with no TTL wait.

Things to try (we ran each; the results are real):

1. Call `stampede(True, 1000)`. Still exactly 1 database query: the lease, not the request count, decides how many fills happen.
2. Make `delete` remove only the item and keep the lease. The race now ends with v1 cached again, even with leases on: the protection comes from the delete voiding the token.
3. Make `DB.read` take 0.5 s. Still 1 query, but the 199 waiters received thousands of wait replies while polling every 10 ms (8,000 to 9,000 in our reruns; the count depends on timer resolution). That polling load is one reason Facebook also let applications that can tolerate it take a stale value instead of waiting.

The whole course in one checklist:

- Size the database for the miss traffic you will see on a bad day, not the average.
- Cache-aside with delete-after-commit; never write values into the cache from the write path.
- Protect fills from stale sets with leases, a stale-marking delete with CAS, or versions.
- Jitter TTLs; choose TTL as the staleness you accept if an invalidation is lost.
- Elect one refresher for hot keys (leases, `W` flag, single-flight) or refresh early (XFetch), and serve stale meanwhile when you can.
- Drive invalidations from the commit log (the replica's log if you fill from a replica); monitor its lag.
- Plan for failures as hit-ratio events: Gutter-style spares, warm peers, and caution with warm restarts that missed deletes.

> **key:** One cache-side mechanism, a token that a delete invalidates and that is handed out once per key, fixes both the stale-set race and the stampede. That is why Facebook built leases into memcached rather than into every client.

**Quiz:** In the lab's `LeaseCache`, a second client calls get while the first holds the lease. What does it receive, and why does that cut database queries from 200 to 1?
A. A hit with the old value
B. A second lease token
C. ('wait', None): it sleeps 10 ms and retries, so only the lease holder queries the database and the rest hit once it sets
D. An exception

*Answer:* C. ('wait', None): it sleeps 10 ms and retries, so only the lease holder queries the database and the rest hit once it sets. get returns 'wait' when a lease for the key exists. The waiting clients loop until the lease holder's set lands and then hit. Facebook's servers hand out a new token at most once every 10 seconds per key, so a crashed holder does not block the key forever.

**Quiz:** Which change to the lab would reintroduce the stale-set bug while keeping leases?
A. Removing the line in delete that pops the lease
B. Making DB.read slower
C. Raising the request count to 1,000
D. Using a different key name

*Answer:* A. Removing the line in delete that pops the lease. The protection comes from the delete voiding the outstanding token. Without that, the slow reader's token stays valid and its old value is stored after the write.

## Sources

- [Nishtala et al.: Scaling Memcache at Facebook (NSDI 2013)](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf)
- [Vattani, Chierichetti, Lowenstein: Optimal Probabilistic Cache Stampede Prevention (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf)
- [Yang, Yue, Rashmi: A large scale analysis of hundreds of in-memory cache clusters at Twitter (OSDI 2020)](https://www.usenix.org/conference/osdi20/presentation/yang)
- [Meta Engineering: Cache made consistent (2022)](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)
- [memcached protocol.txt](https://github.com/memcached/memcached/blob/master/doc/protocol.txt)
- [memcached docs: meta protocol (stampede handling, serve stale)](https://docs.memcached.org/protocols/meta/)
- [memcached doc/new_lru.txt: segmented LRU](https://github.com/memcached/memcached/blob/master/doc/new_lru.txt)
- [memcached source: slabs.c (slab class sizing)](https://github.com/memcached/memcached/blob/master/slabs.c)
- [memcached source: memcached.c (default settings)](https://github.com/memcached/memcached/blob/master/memcached.c)
- [memcached docs: Warm Restart](https://docs.memcached.org/features/restart/)
- [mcrouter wiki](https://github.com/facebook/mcrouter/wiki)
- [Redis docs: Key eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- [Redis source: evict.c (eviction pool, LFU counter)](https://github.com/redis/redis/blob/unstable/src/evict.c)
- [Redis docs: EXPIRE (how Redis expires keys)](https://redis.io/docs/latest/commands/expire/)
- [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Redis docs: client-side caching reference](https://redis.io/docs/latest/develop/reference/client-side-caching/)
- [Redis docs: persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861)
- [Amazon ElastiCache: caching strategies for Memcached](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html)
- [Oracle Coherence: caching data sources (read-through, write-through, write-behind, refresh-ahead)](https://docs.oracle.com/en/middleware/fusion-middleware/coherence/14.1.2/develop-applications/caching-data-sources.html)
- [Linux Foundation: Linux Foundation Launches Open Source Valkey Community (2024)](https://www.linuxfoundation.org/press/linux-foundation-launches-open-source-valkey-community)
- [memcached docs: Built-in proxy](https://docs.memcached.org/features/proxy/)
- [memcached docs: Use Cases (namespacing)](https://docs.memcached.org/userguide/usecases/)
