# Sharding and resharding: partitioning, rebalancing, moving data online

Pick a shard key, live with scatter-gather, indexes and IDs across shards, route with versioned maps, and move data online the way Redis Cluster, MongoDB, Vitess and CockroachDB do.

Storage, I/O and distributed · Advanced · 16 lessons · about 195 minutes · https://devdump.katkode.com/courses/sharding-resharding

Why it matters: Every database that outgrows one machine must split data and later move it without downtime; the partitioning choice is hard to undo.

Prerequisites: [Replication and quorums: N, R, W and what they really buy you](https://devdump.katkode.com/courses/replication-quorums.md), [Consistent hashing and hot-key mitigation](https://devdump.katkode.com/courses/consistent-hashing-hot-keys.md)

## What you will learn

- Choose a shard key by checking cardinality, frequency, monotonic growth and which queries it keeps targeted
- Compute how scatter-gather queries cap cluster capacity, and merge partial aggregates correctly
- Design co-location, reference tables, local or global indexes and shard-safe unique IDs
- Explain how routers cache shard maps and how shard versioning rejects stale routes
- Plan logical shard counts so a cluster grows by moving whole shards, never rehashing keys
- Trace online moves in Redis Cluster, MongoDB, Vitess and CockroachDB step by step
- Tune balancer thresholds and throttles, and spot the cutover bugs that lose acknowledged writes

## Lesson 1: One database is full: what sharding buys and what it takes away

Picture a photo app whose `users`, `photos` and `likes` tables live in one MySQL primary with two replicas. As you saw in *Replication and quorums*, replicas can take reads, but every write still goes to the one primary. One day the primary's disk is 90% full and its write queue never drains. A bigger machine buys a year. After that, the only way to add write capacity and storage is to put different rows on different machines.

That split is **sharding**. A **shard** (also called a partition) is one subset of the rows, stored and served by its own database server or replica group. The **shard key** is the column whose value decides which shard a row belongs to, for example `user_id`. A **shard map** records which shard owns which keys, and a **router** uses it to send each query to the right place.

Every system has its own word for a shard: MongoDB **chunk** (a key range) on a **shard** (a replica set), Vitess **shard**, CockroachDB **range**, TiKV **Region**, Bigtable **tablet**, DynamoDB **partition**. They are all units of placement.

**Animation: From one primary to three shards**
1. One primary takes every write. The replicas copy its log and can serve reads, but they add no write capacity and no extra disk for new data.
2. Sharding: a router sends user 7 to the shard that owns user 7. Each shard holds about a third of the rows and takes about a third of the writes.
3. Sharding and replication are orthogonal. Each shard is still a primary with its own replicas, so a shard survives a machine failure exactly as the single database did.

Two neighbouring ideas are easy to confuse with sharding. **Partitioning inside one server**, such as PostgreSQL's declarative partitioning, splits [what is logically one large table into smaller physical pieces](https://www.postgresql.org/docs/current/ddl-partitioning.html) on the same machine. It helps pruning and bulk deletes but adds no machines. **Vertical splitting** moves whole tables to another database: Vitess calls moving tables from an unsharded keyspace (a Vitess logical database) to a different keyspace *vertical sharding*, and splitting the rows of one table *horizontal sharding*. Vertical splits are cheaper and usually come first.

The previous course, *Consistent hashing and hot-key mitigation*, covered how keys map to owners (rings, jump hash, ranges and directories) and the basic copy, catch up, switch shape of moving data. This course is about everything around that mapping: picking the key, the queries and constraints that break, routers and stale maps, and how real systems move data online: Redis Cluster, MongoDB, Vitess, CockroachDB and TiKV.

What you give up when rows live on different machines:

- **Queries without the shard key** must ask every shard and merge the answers.
- **Joins and foreign keys** across shards are no longer local.
- **Transactions** that touch two shards need a distributed commit protocol.
- **Unique constraints and auto-increment IDs** only hold within one shard.
- **Rebalancing**: data must move when shards fill up or machines are added, while traffic continues.

The rest of the course takes these one at a time.

> **warn:** Read replicas are not shards. Replicas copy *all* the data and scale reads; shards divide the data and scale writes and storage. Large systems use both: every shard is itself a replicated group.

**Predict:** The `users` table is split across 3 shards by `user_id`. The login page looks a user up by `email`. With no extra index structure, how many shards does that one lookup have to contact?

*Answer:* **All 3.** The router can only compute a shard from the shard key. An email says nothing about the user_id, so the router must ask every shard and wait for all of them. That is a *scatter-gather* query, and lesson 3 measures what it costs. Lesson 5 shows the fix: a global index from email to user_id.

> **key:** Sharding splits rows across machines by a shard key, so writes and storage scale with the number of shards. Everything that used to be local (joins, unique constraints, transactions, queries by other columns) now depends on whether the shard key is in the request.

**Quiz:** A team's single PostgreSQL primary is at 95% CPU from writes; reads are already served by 4 replicas. Which change adds write capacity?
A. Add four more read replicas
B. Split the rows across several primaries by a shard key
C. Use declarative partitioning to split the table into 16 partitions on the same server
D. Move reads from replicas back to the primary

*Answer:* B. Split the rows across several primaries by a shard key. Only sharding gives each write a different machine to go to. Replicas replay every write, so they add read capacity but no write capacity. Partitions on the same server still share its CPU and disk. Moving reads to the primary makes things worse.

## Lesson 2: Choosing the shard key: cardinality, frequency and monotonic growth

Start with a tiny case. A user table spread over 8 shards could use any of three keys: `continent`, `created_at` (sign-up time) or `user_id`. The data is the same; only the key changes. Which shards end up doing the work?

MongoDB's documentation names three properties to check, and they apply to every sharded database:

- **Cardinality**: how many distinct values the key can take.
- **Frequency**: how often each value occurs.
- **Monotonicity**: whether new values always increase (or decrease).

**Animation: Where 1,000,000 new users land on 8 shards**
1. Key = continent. Only 7 values exist, so at most 7 shards can ever hold data, and the busiest takes the largest continent's share: 40% instead of 12.5%. Shares are an illustrative user mix.
2. Key = created_at, range sharded. Every new sign-up is later than all earlier ones, so all inserts land in the last range: one shard takes 100% of the writes.
3. Key = hash of user_id. Computed with MD5 of ids 1 to 1,000,000, mod 8: every shard gets between 12.47% and 12.53%. High cardinality, low frequency, no monotonic hot spot.

**Cardinality caps the number of useful shards.** MongoDB's docs use exactly this example: sharding on a `continent` field gives a cardinality of 7, so there can be no more than 7 chunks and *adding more than seven shards would not provide any benefit*. Citus gives the same warning about an order `status` column with values new, paid and shipped.

**Frequency creates chunks that cannot split.** A chunk is a range of shard key values, and one value can never be divided. If a single value is very common, its chunk grows past the size limit and becomes what MongoDB calls a **jumbo chunk**: too big to move, stuck on one shard.

**Monotonic keys funnel inserts to one end.** In MongoDB the last chunk has an upper bound of `MaxKey`, which compares higher than every value, so if the key always increases, *all new inserts are routed to the chunk with maxKey as the upper bound*. Timestamps, auto-increment IDs and MongoDB ObjectIds all behave this way. The docs note that when that chunk splits, MongoDB places the new maxKey chunk on a different shard, which spreads the pain over time but does not remove it.

The usual fix is **hashed sharding**: shard on a hash of the value. Writes spread evenly, but neighbouring values scatter, so MongoDB can target an equality match to one shard while a *range* query on the hashed field must go to every shard.

A shard key also decides which queries are cheap. MongoDB's docs: when a query contains the shard key, `mongos` (MongoDB's query router) routes it only to the shards holding the relevant data; when it does not, the query is broadcast to all shards. So the best key is usually the one in the `WHERE` clause of your most frequent queries, provided it also has high cardinality, low frequency and no monotonic growth.

A **compound key** often satisfies both. `{tenant_id: 1, order_id: "hashed"}` keeps one tenant's queries targeted by the prefix while the hashed suffix spreads a large tenant's rows. MongoDB supports compound shard keys with one hashed field, and its docs suggest them for monotonically increasing fields.

Changing a shard key later is expensive (lesson 11 shows what it takes), so measure before you choose. Since version 7.0 MongoDB's `analyzeShardKey` command reports a candidate key's cardinality, frequency and monotonicity, plus how sampled real queries would be routed, before you commit to it.

> **warn:** High cardinality alone is not enough. A key with millions of values can still be monotonic (a timestamp) or dominated by one value (a default like `country = 'US'`). Check all three properties, against your real query mix.

> **key:** A good shard key has many distinct values, no single value that dominates, and no steady increase, and it appears in your most common queries. Hashing fixes monotonic growth but gives up range queries on that field.

**Quiz:** An IoT service ingests 50,000 readings per second and the main query is 'readings of one device over the last day'. Which shard key fits best?
A. `timestamp`, range sharded, so recent data stays together
B. `device_type`, which has 12 values
C. `{device_id: hashed, timestamp: 1}`-style: hash of device_id first, then time
D. A random UUID per reading

*Answer:* C. `{device_id: hashed, timestamp: 1}`-style: hash of device_id first, then time. Hashing device_id spreads devices evenly and keeps each device's readings together, sorted by time, so the main query hits one shard. A timestamp key sends every insert to the last range. 12 device types cap you at 12 useful shards. A random UUID spreads writes but scatters each device's readings over every shard.

**Quiz:** A MongoDB collection is sharded on `country`, and 70% of documents have `country: 'US'`. What problem appears first as the data grows?
A. The balancer cannot split the US chunk, so it grows into a jumbo chunk stuck on one shard
B. Queries for `country: 'US'` become scatter-gather
C. The shard key index becomes unusable
D. Hashing the key would make it worse

*Answer:* A. The balancer cannot split the US chunk, so it grows into a jumbo chunk stuck on one shard. One shard key value can never be split across chunks, so a very frequent value becomes a jumbo chunk that keeps growing on one shard. Queries on country are still targeted. Hashing a single value does not split it either; the fix is a key with higher cardinality, such as adding a suffix field (MongoDB's refineCollectionShardKey).

## Lesson 3: Targeted queries and scatter-gather: what the router can skip

Take an `orders` table sharded by `user_id` over 16 shards. `SELECT * FROM orders WHERE user_id = 42` names the shard key, so the router computes one shard and sends the query there: a **targeted** query. `SELECT * FROM orders WHERE status = 'unpaid'` does not, so the router sends it to all 16 shards and merges what comes back: a **scatter-gather** (or broadcast) query.

MongoDB's router follows exactly these rules. With a compound shard key `{a, b, c}`, it can target queries that include the full key or a prefix (`{a}` or `{a, b}`). Queries without the key go to every shard, and so do `updateMany()` and `deleteMany()` unless they specify the full shard key.

Scatter-gather costs twice. First, **latency**: the answer waits for the slowest shard. If each shard is independently slow 1% of the time, a request that waits for all $N$ is slow with probability $1-(1-p)^N$: 3.9% for 4 shards, 14.9% for 16, 47.4% for 64 (computed).

Second, **capacity**, and this one is easy to miss. A targeted query uses one shard. A scatter query uses *every* shard. Adding shards multiplies targeted capacity but adds nothing for scatter queries, because every new shard must also answer every one of them.

$$
\frac{q_{\max}}{C} = \frac{1}{f + \dfrac{1-f}{N}}
$$
*Maximum query rate, in units of one shard's capacity C, when a fraction f of queries are scatter-gather and the rest are targeted, over N equal shards. Each scatter query costs every shard one unit; a targeted one costs one shard.*

**Animation: Cluster capacity versus shard count, by scatter share**
1. f = 1%: 16 shards give 13.9 times one shard's capacity instead of 16. With 64 shards, 39.3 times instead of 64 (computed from the formula).
2. f = 10%: the curve flattens toward 1/f = 10. 16 shards give 6.4x, 64 shards only 8.8x. Most of the hardware now answers queries that found nothing on it.
3. f = 50%: 64 shards give 1.97x. Scatter queries cap the cluster near 1/f no matter how many shards you add.

The router also has to **merge** results correctly. MongoDB's docs describe how `mongos` handles query modifiers: sorting is done on each shard and merged; a `limit()` is passed to every shard and applied again to the merged result; a `skip()` cannot be pushed down, so `mongos` asks each shard for `limit + skip` rows and skips while merging. Deep pagination with large skips therefore gets slower with every page and every shard.

Aggregates need **partial aggregates** that combine correctly. A count is the sum of per-shard counts. An average is not the average of per-shard averages, because shards hold different numbers of rows:

```
shards = {"s1": [8, 12], "s2": [40], "s3": [18, 19, 20, 21, 22]}

# Wrong: each shard returns AVG(x), the router averages the averages
avgs = [sum(v) / len(v) for v in shards.values()]
print("average of averages:", round(sum(avgs) / len(avgs), 2))

# Right: each shard returns (SUM(x), COUNT(x)), the router divides once
parts = [(sum(v), len(v)) for v in shards.values()]
total, n = map(sum, zip(*parts))
print("sum/count partials:", parts, "->", total / n)

# Top 3 overall: each shard sends only its own top 3, router merges
top = sorted((x for v in shards.values() for x in sorted(v)[-3:]), reverse=True)[:3]
print("top 3:", top)
```
*Run with python3. Output:
average of averages: 23.33
sum/count partials: [(20, 2), (40, 1), (100, 5)] -> 20.0
top 3: [40, 22, 21]*

The correct pattern is for each shard to return a small, mergeable summary (sum and count, per-shard top k, per-group partial sums) and for the router to finish the job. That is how MongoDB splits an aggregation pipeline into a shard part and a merge part; `explain` shows the split as `splitPipeline` and where the merge ran as `mergeType`. Medians and distinct counts do not merge exactly from small summaries, which is one reason sketches such as HyperLogLog (a fixed-size summary that estimates a distinct count and can be merged across shards) exist.

> **warn:** Scatter-gather is not always bad. Large analytical aggregations benefit from running in parallel on all shards. The problem is high-rate, small, user-facing queries that lack the shard key: they cost every shard and wait on the slowest.

> **key:** A query that names the shard key costs one shard; one that does not costs every shard and waits for the slowest. With a scatter share f, cluster capacity can never exceed about 1/f shards' worth, however many shards you add.

**Quiz:** Three shards hold 2, 1 and 5 rows. Each shard returns `AVG(price)`: 10, 40 and 20. The router reports their mean, 23.33. What should it have done?
A. Reported the median of the three averages, 20
B. Asked each shard for SUM and COUNT, then divided the totals: 160 / 8 = 20
C. Weighted each average by the shard's disk size
D. Nothing; the mean of the averages is correct when shards are balanced

*Answer:* B. Asked each shard for SUM and COUNT, then divided the totals: 160 / 8 = 20. An average must be merged from sums and counts: (20 + 40 + 100) / (2 + 1 + 5) = 20. The median of averages happening to be 20 is a coincidence. Disk size is not a row count. Even balanced shards give the wrong mean whenever their row counts differ, which they always do a little.

**Quiz:** Through `mongos`, a query on 8 shards asks for `skip(1000).limit(10)` sorted by date. How many rows does each shard have to return at most?
A. 10
B. 1000
C. 1010 divided by 8
D. 1010

*Answer:* D. 1010. The skip cannot be pushed down, because no shard knows which of its rows fall in the first 1000 overall. So mongos passes limit plus skip, 1010, to every shard and skips while merging. Up to 8,080 rows travel to return 10. Keyset pagination (WHERE date > last seen) avoids this.

## Lesson 4: Keeping related rows together: co-location and reference tables

A web analytics SaaS has two tables, `page(tenant_id, page_id, path)` and `event(tenant_id, event_id, page_id, payload)`. The dashboard query joins them: *events per page path for tenant 42*. If `page` were sharded by `page_id` and `event` by `event_id`, every join would pull rows across the network from many machines. If both are sharded by `tenant_id`, all of tenant 42's pages and events sit on one machine and the join is a local join.

That is **co-location**. In the Citus docs' words, all tables share a common distribution column and are sharded the same way, *such that rows with the same distribution column value are always on the same machine, even across different tables*. Citus guarantees it by always placing shards with the same hash range on the same node, *even after rebalance operations*.

**Animation: Co-located shards, a reference table and an isolated tenant**
1. page and event are both distributed by tenant_id. Shards covering the same hash range live on the same worker, so tenant 42's join runs entirely on worker 1.
2. A query that does not filter on tenant_id (events per path across all tenants) runs on every worker, and the coordinator merges partial results.
3. A small shared table such as country codes becomes a reference table: a full copy on every worker, so any shard can join with it locally.
4. One tenant grows to dominate worker 2. Citus's isolate_tenant_to_new_shard moves rows with that single value into a shard of its own, which can then move to its own node.

Co-location is a modelling decision you make once per schema. Citus's guidance for multi-tenant apps: put a common `tenant_id` column on every table and distribute by it, filter every application query by tenant, and turn small cross-tenant tables into **reference tables**. For analytical (real-time) apps it suggests distributing fact and dimension tables on their common column; since a fact table has only one distribution key, pick the most frequently joined dimension to co-locate and make the others reference tables.

The same idea appears everywhere under other names. Vitess lets tables share a vindex so related rows land in the same shard. Google Spanner's **interleaved tables** [physically colocate child rows with parent rows](https://cloud.google.com/spanner/docs/schema-and-data-model), so a customer and their invoices stay in the same split. Redis Cluster's hash tags (lesson 9) force related keys into one slot.

Notion's first sharding shows the stakes ([Herding elephants](https://www.notion.com/blog/sharding-postgres-at-notion)). Its block table was the target, but blocks reference workspaces, discussions and comments. Notion decided to shard *every table reachable from block through a foreign key*, partitioned by workspace ID. Its reason: if a block lived on one shard and its comments on another, deleting the block could succeed while updating the comments failed, because transactions only cover one datastore.

Co-location has a cost. Tenants are not equal, and a key that keeps a tenant together also keeps a huge tenant together. Citus's `isolate_tenant_to_new_shard(table, value)` creates a new shard holding only rows with one distribution column value, so a large tenant can sit alone on its own shard and eventually its own node.

Two more placement tools fill the gaps co-location leaves. When a join cannot be co-located and neither table is small, Citus can run a **repartition join**: for that one query it reshuffles rows by the join column across workers, paying for moving data over the network. It is off by default (`citus.enable_repartition_joins`); without it such a query fails with an error.

Placement can also follow geography or hardware. MongoDB **zones** tie a range of shard key values to a chosen set of shards, and the balancer then moves those ranges only among that set. The [docs](https://www.mongodb.com/docs/manual/core/zone-sharding/) list keeping data on shards geographically close to its users and routing data by shard hardware as common uses; a shard key that starts with a region field makes such ranges easy to state.

> **warn:** Citus will not check uniqueness constraints or foreign keys across workers. A foreign key between co-located distributed tables must include the distribution column, which often means making keys compound, such as `primary key (tenant_id, event_id)`.

> **key:** Shard related tables by the same key so that the rows a transaction or join needs live on one machine. Copy small shared tables everywhere as reference tables, and give a giant tenant its own shard instead of changing the key for everyone.

**Quiz:** A Citus cluster distributes `orders` by `customer_id` and `products` (2,000 rows, joined by almost every query) by `product_id`. Order-product joins are slow. What is the usual fix?
A. Redistribute orders by product_id
B. Add more workers
C. Distribute products by customer_id
D. Make products a reference table so every worker has a full copy

*Answer:* D. Make products a reference table so every worker has a full copy. A small dimension table that cannot share the fact table's distribution column is copied to every node as a reference table, making the join local everywhere. Redistributing orders by product_id breaks per-customer queries. More workers do not remove network joins. Products have no customer_id to distribute by.

## Lesson 5: Secondary indexes: local to each shard, or global by the indexed value

Six users are sharded by `user_id` over two shards: even ids on shard 0, odd ids on shard 1 (a toy rule). Login needs to find a user by name. There are two places the name index can live.

A **local index** is built by each shard over its own rows only. Writes stay on one shard, but a lookup by name must ask every shard, because any shard might hold the match. A **global index** is itself sharded by the *indexed value*: names a to m on one index shard, n to z on another. A lookup reads one index shard, learns the user_id, then reads one data shard. The price moves to the write path: inserting a user now changes a data shard and an index shard that may be on different machines.

**Animation: Looking up 'raj' with a local index versus a global index**
1. Rows are placed by user_id: even ids on shard 0, odd on shard 1. Each shard also keeps a local index of the names it holds.
2. Local index: the router cannot know where 'raj' lives, so it asks both shards. Shard 0 finds nothing; shard 1 finds u5. Two shards did work for one row.
3. Global index sharded by name: 'raj' falls in n to z, which says u5. Then one read of shard 1. Two targeted reads instead of a broadcast.
4. Insert u7 'eli': the row goes to shard 1 (odd id) but its index entry goes to the a to m index shard. One logical write, two shards: commit both atomically, or accept an index that lags. Rows now show their last 3 entries.

Sharding layers over single-node stores default to the local kind. A MongoDB secondary index lives on each shard and covers only its documents. In Elasticsearch, a search without a routing value [fans out to all the shards in an index](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/mapping-routing-field); custom routing can target one shard. Citus and plain sharded MySQL work the same way. CockroachDB, TiDB and Spanner default to global indexes, updated in the row's transaction.

DynamoDB offers both and documents the tradeoff. A **local secondary index** (LSI) keeps the table's partition key and adds an alternative sort key, so it lives with the base partition; it can be queried with strongly consistent reads, but a table with LSIs has a **10 GB limit per partition key value**, counting table items and their index entries. A **global secondary index** (GSI) can use any key. It is *updated asynchronously, using an eventually consistent model*: changes normally propagate within a fraction of a second, but a read from a GSI may miss a write that just succeeded.

A global index also couples throughput. DynamoDB's docs warn that if a GSI lacks write capacity, *the write activity on the table will be throttled*: the base table slows down because its index cannot keep up.

Vitess builds global indexes as ordinary tables called **lookup vindexes**: a lookup table maps a column value to the keyspace ID of the row, and VTGate (Vitess's query router) uses it to route a query that does not contain the primary vindex. Keeping the lookup table in step with the owner table is a cross-shard write. Vitess's `consistent_lookup` vindexes avoid two-phase commit (2PC: a coordinator first asks every shard to prepare, and only when all agree tells them to commit) with careful locking and ordering of three sessions (pre, normal and post), and the docs still advise against using a lookup vindex as the primary vindex because it is too slow for resharding.

> **warn:** A global index read can be stale. With DynamoDB GSIs, or any index maintained asynchronously, 'insert user, then look them up by email' can return nothing for a moment. Either read through the primary key after a write, or use an index that commits atomically with the row.

> **key:** Local indexes make writes cheap and reads by that column scatter to every shard. Global indexes make those reads targeted but turn each write into a two-shard write, which is either atomic and slower, or asynchronous and briefly stale.

**Quiz:** A table is sharded by `order_id`. 95% of traffic is 'show my orders' (by customer_id) at 20,000 queries per second; order writes are 500 per second. Which index design fits?
A. A global index on customer_id (or co-locate orders by customer_id)
B. Local index on customer_id on every shard
C. No index; scan all shards
D. A global index on order_id

*Answer:* A. A global index on customer_id (or co-locate orders by customer_id). The read path dominates by 40 to 1, so paying an extra index write on each of 500 writes per second to make 20,000 reads targeted is a good trade. A local index would turn every read into a broadcast to all shards. Better still if possible: shard orders by customer_id, so the reads are targeted without any index. order_id is already the shard key.

## Lesson 6: Unique keys, ID generation and writes that span shards

Two shards each run MySQL with an `auto_increment` id. The first order on shard 0 gets id 1. So does the first order on shard 1. Each shard enforces uniqueness perfectly, and the system as a whole now has two orders numbered 1.

Uniqueness is a property of the whole table, but each shard only sees its own rows. MongoDB states the rule directly: a sharded cluster enforces a unique constraint across shards [only when the unique index is on the shard key or has the shard key as a prefix](https://www.mongodb.com/docs/manual/core/index-unique/). Citus says it *will not cross-reference uniqueness constraints* between workers. If `email` must be unique but the table is sharded by `user_id`, the usual answer is a global index keyed by email (lesson 5): inserting into it first acts as the uniqueness check.

**Animation: Per-shard counters collide; a Snowflake ID cannot**
1. Each shard has its own auto_increment counter. Both hand out 1, 2, 3, so ids 1 to 3 each exist twice across the table.
2. Snowflake layout (Twitter, 2010): 1 unused sign bit, 41 bits of milliseconds since a custom epoch, 10 bits of machine id, 12 bits of sequence.
3. Two generators with different machine ids can never produce the same id, with no coordination. Ids from one generator increase over time, so they sort roughly by creation time.

Three common ways out of colliding counters:

1. **Random IDs**, such as UUIDs. No coordination at all, but 128 bits, and random keys scatter inserts across an index.
2. **Structured IDs** like Twitter's Snowflake. The README specifies 41 bits of time with millisecond precision and a custom epoch (*69 years*), a 10-bit machine id (*up to 1024 machines*; the source splits it into 5 datacenter and 5 worker bits) and a 12-bit sequence that *rolls over every 4096 per machine*. That is up to 4,096,000 ids per second per generator, all under 64 bits.
3. **A central sequence with block allocation.** Vitess Sequences keep one row in a table in an unsharded keyspace. To avoid a round trip per id, the serving tablet reserves blocks of N values and hands them out from memory, so the table is updated only once every N ids.

```
EPOCH_MS = 1288834974657          # Twitter's custom epoch (Nov 2010)

def make_id(ms, machine, seq):
    assert machine < 1024 and seq < 4096
    return ((ms - EPOCH_MS) << 22) | (machine << 12) | seq

def split_id(i):
    return (i >> 22) + EPOCH_MS, (i >> 12) & 1023, i & 4095

a = make_id(1767225600000, machine=7, seq=0)   # 2026-01-01 00:00 UTC
b = make_id(1767225600000, machine=7, seq=1)
c = make_id(1767225600001, machine=3, seq=0)
print(a, b, c)
print(a < b < c, split_id(c))
print("bits used:", a.bit_length())
```
*Run with python3. Output:
2006515713438674944 2006515713438674945 2006515713442852864
True (1767225600001, 3, 0)
bits used: 61*

The last problem is writes that must change rows on two shards together, such as moving credit between two users. *Distributed transactions: 2PC, Percolator and Spanner* covers the protocols; what matters here is what your sharding layer actually does by default. Vitess documents three modes: `single` (transactions limited to one shard), `multi` (may span shards with *best-effort commits* and no atomicity), and `twopc` (atomic commits across shards). The default is `multi`. Even `twopc` guarantees atomicity but not isolation: the docs warn that applications might observe *fractured reads*, seeing one shard's half of a transaction before the other's.

> **warn:** Check your router's default transaction mode. A multi-shard transaction that 'succeeds' in Vitess's default multi mode can commit on one shard and fail on another. Either keep each transaction's rows co-located, or turn on two-phase commit for the paths that need atomicity.

> **key:** Per-shard uniqueness is free, global uniqueness is not: put the shard key in unique keys, or check uniqueness in a global index. Generate ids without a shared counter (Snowflake-style or block-allocated sequences), and know whether a cross-shard transaction is atomic.

**Quiz:** A Snowflake-style generator is deployed on 1,500 application servers, each using its hostname hash mod 1024 as the machine id. What can go wrong?
A. Ids stop being roughly time ordered
B. The 41-bit timestamp overflows immediately
C. Nothing, because the sequence number makes ids unique
D. Two servers share a machine id, and if both issue an id in the same millisecond with the same sequence number, the ids collide

*Answer:* D. Two servers share a machine id, and if both issue an id in the same millisecond with the same sequence number, the ids collide. With 1,500 servers and only 1,024 machine ids, at least 476 servers must reuse a machine id already taken, and hashing makes collisions likely even with fewer servers. Two generators with the same machine id in the same millisecond both start at sequence 0. Machine ids must be assigned uniquely, for example from a coordination service. Ordering and the 69-year timestamp range are unaffected.

## Lesson 7: Routing: who knows where each key lives, and what if they are wrong

A request for user 42 arrives. Something must turn '42' into 'shard 3 at 10.0.0.7'. Systems put that knowledge in one of three places:

- **In the client.** Notion's application code maps a workspace ID to a physical database and logical schema itself. Redis Cluster clients cache the map from hash slot to node.
- **In a router tier.** MongoDB's `mongos`, Vitess's VTGate and the Citus coordinator receive every query and forward it. MongoDB's docs: applications never connect to the shards directly, and `mongos` keeps no persistent state.
- **In every node.** Any CockroachDB node accepts a query and forwards each part to the right range. A Redis Cluster node that does not own a key answers with a redirect instead of forwarding.

Wherever the cache lives, the **authoritative map** lives in one replicated place: MongoDB's config servers (a replica set, the CSRS), Vitess's [topology service](https://vitess.io/docs/reference/features/topology-service/) (a plugin over etcd, ZooKeeper or Consul, used both as a lock manager and as the store for topology metadata), CockroachDB's meta ranges. Asking that store on every request would make it the bottleneck, so routers cache the map, and caches go stale whenever data moves.

MongoDB's answer is the **shard versioning protocol**, documented in its source tree. Routing is *optimistic*: a router uses whatever it has cached, attaches the version of that cached information to each request, and relies on the shard to reject a mismatch.

**Animation: MongoDB's shard versioning: a stale router corrects itself**
1. The router loads routing info from the config servers: all data is on shard 1, whose version is S1V1.
2. Meanwhile a range moves to shard 2. Shard 1's version becomes S1V2 and shard 2 gets S2V2. The router has not heard.
3. The router sends a query tagged with its cached version S1V1. Shard 1 sees that its own version is newer and rejects the request with StaleConfig instead of answering from a partial range.
4. The router refreshes from the config servers, learns the new layout, and retries against both shards with matching versions. Both accept.

The version is more than a counter. MongoDB's shard version has four parts, written SV<E, T, M, m>: an **epoch** and **timestamp** that identify this incarnation of the collection (they change if it is dropped and recreated, so an old map can never be mistaken for a new one), a **major version** that changes when data moves between shards, and a **minor version** for splits and merges that change boundaries within a shard. The shard is the one that knows the truth about what it owns, so the shard does the checking.

Redis Cluster does the same check with a different reply. A node that receives a key it does not serve answers `-MOVED 3999 127.0.0.1:6381`, giving the slot and the right node, and the spec suggests that clients then refresh the whole slot map, since a redirect usually means several slots were reconfigured at once.

> **warn:** A router that only refreshes on a timer will send writes to the wrong owner until the timer fires. Safety must come from the owner rejecting requests made under an old map; refreshing the cache is just how the router recovers afterwards.

> **key:** Keep one authoritative, replicated shard map; let routers and clients cache it; tag each request with the version it was routed under; and have the shard reject a stale version so the router refreshes and retries.

**Quiz:** A MongoDB chunk splits into two chunks that both stay on shard 1, and nothing moves. Which part of shard 1's version changes?
A. The epoch, because the collection's layout changed
B. The major version, because ownership changed
C. The minor version, because boundaries within the shard changed
D. Nothing, because no data moved

*Answer:* C. The minor version, because boundaries within the shard changed. Per MongoDB's versioning README, the minor version records changes to boundaries within a shard, such as a split or merge. The major version is for placement changes like a migration. The epoch and timestamp change only when the collection gets a new incarnation, for example when it is dropped and recreated or resharded.

## Lesson 8: Many small shards on few machines: planning for growth

Suppose 4 databases hold users by `hash(user_id) mod 4`, and you need a fifth. Rehashing mod 5 moves about 80% of rows (the first lesson of *Consistent hashing and hot-key mitigation*). The fix you saw there, Dynamo's fixed partitions, is the standard production answer: create many more **logical shards** than machines up front, place several on each machine, and grow by moving whole logical shards. The key-to-logical-shard mapping never changes; only the logical-shard-to-machine map does.

Notion did exactly this when it first sharded PostgreSQL: **480 logical shards** (each a Postgres schema with its own copy of every sharded table) spread over **32 physical databases**, 15 per database.

Why 480 and not 512? As Notion's post points out, 480 is divisible by a lot of numbers: 24 in all (1, 2, 3, 4, 5, 6, 8, 10, 12, 15, 16, 20, 24, 30, 32, 40, 48, 60, 80, 96, 120, 160, 240, 480), while 512 has only the 10 powers of two. With 480 you can run 32, 40, 48 or 60 hosts and keep every host exactly equal; with 512, staying even means doubling the fleet. Their advice: *pick values with a lot of factors*.

Going from 32 to 40 hosts with 480 shards, every host drops from 15 to 12 shards: 32 x 3 = 96 shards move, 20% of the data, which is exactly the minimum (the new 8 hosts must end up with 8/40 of everything).

**Animation: Busiest host relative to average, by host count**
1. With 480 logical shards (computed): exact balance at 32, 40, 48 and 60 hosts; 36 hosts gives 14 on the busiest versus 13.33 average, 5% over.
2. 512 logical shards are only exactly even at powers of two. At 48 hosts the busiest host holds 11 against an average of 10.67, and the gaps grow as hosts approach the shard count.
3. Fewer logical shards make it worse: with only 64, a 48-host cluster has hosts with 2 shards next to hosts with 1, so the busiest carries 50% more than average. More, smaller shards balance more finely.

Real systems fix the logical count in different ways:

- **Redis Cluster**: always 16384 hash slots; resharding means moving slots between nodes (lesson 9).
- **Citus**: [`citus.shard_count`](https://docs.citusdata.com/en/stable/develop/api_guc.html) defaults to 32 shards per distributed table; the rebalancer moves whole shards (and the shards co-located with them) between workers, and a move can avoid blocking writes by using PostgreSQL logical replication.
- **Elasticsearch**: primaries are fixed at index creation. The [split API](https://www.elastic.co/docs/api/elasticsearch/operation/operation-indices-split) makes a new index with a multiple of the shards that divides `index.number_of_routing_shards`; the source must be read-only, and segments are hard-linked, then rehashed to drop documents that belong elsewhere.
- **Kafka**: you can add partitions but [not remove them](https://kafka.apache.org/42/operations/basic-kafka-operations/), and adding partitions does not move existing data, so keys partitioned by `hash(key) % number_of_partitions` land somewhere new from then on.

Managed stores hide this but cannot repeal it. DynamoDB allocates partitions automatically and adds more when a partition fills or throughput rises, and each partition [is designed to deliver at most 3,000 read units and 1,000 write units per second](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html). Your keys still have to spread traffic over many partitions; one hot partition key value is capped no matter how big the table is.

**Predict:** A service starts with 12 logical shards on 3 hosts (4 each) and grows to 4 hosts, then to 6. What fraction of the logical shards moves at each step, if each host must stay exactly balanced?

*Answer:* **3 to 4 hosts: 25%.** Each host goes from 4 shards to 3, so 3 shards move to the new host: 3 of 12. **4 to 6 hosts: 33%.** Each of the 4 hosts goes from 3 to 2, so 4 shards move, 2 to each new host: 4 of 12. Both are the minimum possible (new hosts must own 1/4 and then 2/6 of the data). Nothing is rehashed.

> **key:** Choose the logical shard count once, much larger than your machine count, and preferably with many divisors. Growth then means moving whole logical shards between machines, never rehashing keys.

**Quiz:** A Kafka topic keyed by user_id has 12 partitions, and a consumer keeps per-user state in memory, assuming each user always maps to the same partition. The team increases the topic to 16 partitions. What happens?
A. Kafka rehashes existing messages into the 16 partitions
B. Nothing changes for existing users
C. New messages for many users go to a different partition than their old messages, breaking the per-user state assumption
D. The change is rejected because partition counts are fixed

*Answer:* C. New messages for many users go to a different partition than their old messages, breaking the per-user state assumption. Adding partitions does not move existing data, but new messages are placed by hash(key) mod 16 instead of mod 12, so most users' new events land on a different partition from their history. The Kafka docs warn exactly about this. Partitions can be added but never removed.

## Lesson 9: Moving one hash slot live: Redis Cluster's ASK and MOVED

Redis Cluster is the smallest complete resharding protocol in production, so it is a good one to learn first. Every key belongs to one of **16384 hash slots**: `HASH_SLOT = CRC16(key) mod 16384`, using the XMODEM variant of CRC16 (the spec's test vector: `123456789` gives 0x31C3). Each master node serves a subset of the slots. Adding or removing a node, or rebalancing, is always the same operation: *moving a hash slot from one node to another*.

**Hash tags** give co-location. If a key contains `{...}` with at least one character inside, only that substring is hashed, so `{user1000}.following` and `{user1000}.followers` share a slot and can be used together in one multi-key command.

```
def crc16(data: bytes) -> int:          # CRC-16/XMODEM, as in the spec
    crc = 0
    for byte in data:
        crc ^= byte << 8
        for _ in range(8):
            crc = ((crc << 1) ^ 0x1021) if crc & 0x8000 else crc << 1
            crc &= 0xFFFF
    return crc

def hash_slot(key: str) -> int:
    s = key.find("{")
    if s != -1:
        e = key.find("}", s + 1)
        if e != -1 and e != s + 1:      # non-empty {tag}: hash only the tag
            key = key[s + 1:e]
    return crc16(key.encode()) % 16384

print(hex(crc16(b"123456789")))         # spec test vector: 0x31c3
for k in ["user:1000", "user:1001", "{user1000}.following",
          "{user1000}.followers", "foo{}{bar}"]:
    print(f"{k:22s} slot {hash_slot(k)}")
```
*Run with python3. Output:
0x31c3
user:1000              slot 1649
user:1001              slot 5712
{user1000}.following   slot 3443
{user1000}.followers   slot 3443
foo{}{bar}             slot 8363*

To move slot 8 from node A to node B, the spec's example first tells B `CLUSTER SETSLOT 8 IMPORTING A` (B will import slot 8 from A), then tells A `CLUSTER SETSLOT 8 MIGRATING B` (A is handing slot 8 to B). The two states mean:

- **MIGRATING (on A):** A still answers queries for slot 8 *if the key exists on A*. For a key it does not have, it replies `-ASK` pointing at B. So new keys are created on B from now on.
- **IMPORTING (on B):** B answers a query for slot 8 only if the client sent `ASKING` just before it. Otherwise B replies `-MOVED` back to A, the official owner.

Meanwhile a tool such as `redis-cli` lists keys in the slot and moves them with `MIGRATE`, which serializes a key, sends it to B and deletes it from A once B says OK, locking both for the short time needed so there is no race. Finally `CLUSTER SETSLOT 8 NODE B` makes B the owner.

**Animation: A client during the migration of slot 8 from A to B**
1. The operator marks the slot IMPORTING on B and MIGRATING on A. Other nodes still point every slot 8 request at A.
2. A key that has not moved yet is still on A, so A simply answers.
3. A key that A no longer has (already migrated, or new) gets -ASK. The client sends ASKING then the command to B, for this one request only.
4. The tool moves the remaining keys with MIGRATE, then assigns slot 8 to B. From now on A answers slot 8 requests with MOVED, and the client updates its slot map.

Why two redirects? The spec explains: **MOVED** means the slot is now permanently served elsewhere, so the client should update its map and send all future queries there. **ASK** means *send only the next query* to B, because the next key in slot 8 might still be on A; the client must keep trying A first and must not update its table. The `ASKING` flag exists so that B serves a slot it does not yet own only for clients that A sent there.

Single-key commands stay available throughout. Multi-key commands on a slot being migrated can fail with `-TRYAGAIN` when their keys are split between A and B, until the migration finishes. And the spec warns that resharding while very large keys exist is *not considered a wise procedure* if the application has latency limits, because `MIGRATE` blocks both nodes while it moves each key.

The protocol above is the classic one, and every Redis and Valkey cluster still supports it. Newer releases add a one-shot alternative. Valkey 9.0's [atomic slot migration](https://valkey.io/blog/atomic-slot-migration/) (`CLUSTER MIGRATESLOTS`) has the source send a point-in-time snapshot of the slots, then stream the changes made meanwhile, then briefly pause writes; only when the target has applied everything does it take ownership and announce it to the cluster. Because the source keeps serving the slots until the switch, clients no longer follow ASK redirects or retry multi-key commands. Redis 8.4 added its own atomic slot migration command, [`CLUSTER MIGRATION`](https://redis.io/docs/latest/commands/cluster-migration/). It is the same snapshot, catch up, brief pause, flip skeleton that the rest of this course follows.

> **warn:** A client that treats ASK like MOVED, and remaps slot 8 to B early, keeps working only because B rejects its queries without ASKING and sends MOVED back to A. Correctness comes from the servers' checks, not from client politeness.

> **key:** Redis Cluster moves one slot at a time. During the move the old owner serves keys it still has and redirects the rest with ASK, the new owner serves only clients that say ASKING, and MOVED is sent only once ownership has really changed.

**Quiz:** During the migration of slot 8 from A to B, a client sends `SET newkey 1` (newkey hashes to slot 8 and exists nowhere) to A. What happens?
A. A replies -ASK pointing at B; the client sends ASKING then SET to B, and B creates the key
B. A creates newkey, since A still owns slot 8
C. A replies -MOVED, and the client remaps slot 8 to B permanently
D. The command fails with TRYAGAIN until the migration ends

*Answer:* A. A replies -ASK pointing at B; the client sends ASKING then SET to B, and B creates the key. A MIGRATING node only answers for keys that exist on it, so a new key is redirected with ASK and created on B. That is what keeps A from accumulating new keys in a slot it is emptying. MOVED is used only after the slot is reassigned. TRYAGAIN applies to multi-key commands whose keys are split.

## Lesson 10: MongoDB range migration: clone, catch up, commit, clean up later

MongoDB moves data in ranges of shard key values (128 MB by default). The **balancer**, a background process on the config server primary, watches how much of each sharded collection lives on each shard. A collection counts as balanced while the difference between the shards with the most and least data is *less than three times the configured range size*: with the default, two shards must differ by at least 384 MB before anything moves. Example: shards holding 1,200, 900 and 700 MB of a collection differ by 500 MB, so the balancer starts migrating.

The balancer limits its own impact. A shard takes part in at most one migration at a time, so a cluster of $n$ shards runs at most $n/2$ (rounded down) migrations in parallel, and you can restrict balancing to a time window.

One migration, as the manual and the server's internal design notes describe it:

1. The config server sends `moveRange` to the **donor** shard, which keeps serving every read and write for the range.
2. The **recipient** builds any indexes it is missing, then pulls the range's documents in batches (the clone phase).
3. While cloning, the donor records changes to the range. The recipient then pulls those modifications in batches until it has nearly caught up.
4. The donor enters a **critical section**: it blocks writes to the range, the recipient applies the last changes, then the donor blocks reads too and asks the config server to commit the new owner.
5. The config server updates the metadata, both shards release their critical sections, and the donor deletes its copy *later*.

**Animation: One range migration (simplified, not to scale)**
1. The donor serves all reads and writes for the range while the recipient clones the documents in batches.
2. Writes keep arriving at the donor during the copy, so the recipient repeatedly pulls the changes it missed until little is left.
3. Critical section: the donor blocks writes, the last changes are applied, then reads are blocked too while the config server commits the new owner. This is the only pause.
4. The recipient now serves the range. The donor's old copy is orphaned and deleted in batches by the range deleter, after open queries finish and a configurable delay (orphanCleanupDelaySecs: 60 minutes by default since MongoDB 8.2, 15 before).

Deleting later creates **orphaned documents**: documents physically present on a shard that does not own them. They exist on the donor after a commit, on the recipient during a migration, and on the recipient after an aborted one. Each shard keeps *filtering metadata* (what it owns) and filters orphans out of normal queries.

The filter has edges you should know about. `db.collection.count()` without a query predicate reads collection metadata, so on a sharded cluster it can be inaccurate if orphans exist or a migration is running; the docs recommend an aggregation with `$count` instead. Reads with read concern (the consistency level a MongoDB read asks for) `"available"` do not check ownership and can return orphans. Range deletion itself is I/O heavy, so it runs in batches with a delay between them (`rangeDeleterBatchDelayMS`, default 20 ms).

Failures are handled with persisted decisions. Donor and recipient each register the migration in a document written with majority write concern (acknowledged only once a majority of the replica set has it), which also stops a second migration from starting. If a shard's primary fails over mid-migration, the new primary reads that document: if it holds a decision it finishes accordingly, otherwise it asks the config server whether the migration committed, and aborts if not. Ranges to delete are also persisted, marked pending until the outcome is known, so orphan cleanup survives a crash too.

> **warn:** After you add a shard, range migrations move data one range at a time and leave range deletions behind on every donor. Since 8.0, MongoDB's docs suggest resharding the collection to the same key instead when adding shards (next lesson), which they call much faster than range migration: resharding clones all the data first and builds indexes afterwards.

> **key:** MongoDB copies a range, replays the changes made during the copy, blocks the range briefly to apply the last ones, commits the new owner on the config servers, and deletes the old copy asynchronously, hiding orphans behind each shard's ownership filter.

**Quiz:** A collection uses a 128 MB range size. Shard A holds 2,000 MB of it, shard B 1,700 MB and shard C 1,650 MB. Will the balancer migrate data?
A. No, the largest difference is 350 MB, below the 384 MB threshold
B. Yes, any difference above one range size (128 MB) triggers a migration
C. Yes, because A holds more than a third of the data
D. No, balancing only happens when a shard is added

*Answer:* A. No, the largest difference is 350 MB, below the 384 MB threshold. The threshold is three times the range size: 3 x 128 = 384 MB. The gap between the largest and smallest shard is 2,000 minus 1,650 = 350 MB, so the collection counts as balanced. The threshold exists to avoid moving data for small, temporary differences.

**Quiz:** Right after a migration commits, an analyst runs `db.orders.count()` with no filter on a sharded cluster and gets a number larger than the true count. Why?
A. The recipient has not finished copying
B. Count without a predicate uses metadata, which still includes orphaned documents left on the donor
C. Counts are always approximate in MongoDB
D. The router double-sends the count to two shards

*Answer:* B. Count without a predicate uses metadata, which still includes orphaned documents left on the donor. The donor's old copy is deleted asynchronously, and count() without a predicate reads metadata that does not filter orphans, so they are counted twice. An aggregation with $count applies the ownership filter. The copy had already finished before the commit.

## Lesson 11: Changing the shard key: rewriting every row while serving traffic

Range migration moves data between shards under the *same* key. If the key itself is wrong (monotonic, low cardinality, or missing from the main queries), every document's placement must change at once. Since 5.0, MongoDB does this online with `reshardCollection`; since 8.0 it can also reshard to the *same* key (`forceRedistribution: true`) just to spread a collection over newly added shards, which the docs call much faster than range migrations.

The idea: build a complete second copy of the collection, laid out by the new key, from a consistent snapshot plus the oplog (MongoDB's replication log), then swap it in during a short write block. Every shard can be a **donor** (holds old data), a **recipient** (will hold new data), or both; the config server primary acts as the **coordinator**.

**Animation: reshardCollection, following MongoDB's internal design notes**
1. Each donor does a no-op write and reports its optime as minFetchTimestamp: from then on its oplog entries also say which recipient each change belongs to.
2. The coordinator picks the highest minFetchTimestamp as cloneTimestamp. Recipients create a temporary collection and clone, from a snapshot at that timestamp, the documents the new key assigns to them.
3. Recipients fetch and apply donor oplog entries written after the snapshot. They build secondary indexes only after cloning, which avoids extra writes during the copy.
4. Donors block writes (the docs tell you to plan for about two seconds), recipients apply the final entries and report strict consistency, and the coordinator commits: recipients swap the temporary collection in for the old one.

The docs list what it costs before you start:

- The application must tolerate the affected collection **blocking writes for up to two seconds**.
- Each recipient needs free storage of at least twice the collection's storage size plus its index size, divided by the number of shards.
- I/O capacity should be below 50% and CPU below 80%; the database does not enforce these, and ignoring them can mean running out of disk or a much longer operation.
- Only one collection can be resharded at a time, a resharding operation always takes at least 5 minutes, and indexes cannot be created or dropped meanwhile.

$$
\text{storage per shard} = \frac{2\,(\text{collection} + \text{indexes})}{\text{shards}} = \frac{2\,(2\text{ TB} + 0.4\text{ TB})}{4} = 1.2\text{ TB}
$$
*The docs' own example: a 2 TB collection with a 400 GB index, resharded across four shards, needs 1.2 TB free on each shard.*

Two effects reach the application. **Retryable writes** started before or during resharding can be retried for up to 5 minutes afterwards; after that the result may be unknown and a retry fails with `IncompleteTransactionHistory`. And single-document operations that filter on the *old* key instead of the new one may need the **two-phase write protocol**, which broadcasts to several shards; the docs recommend updating queries to use the new key as soon as resharding completes.

If the real problem is only low cardinality, there is a cheaper fix: `refineCollectionShardKey` adds suffix fields to the existing key (country becomes country plus user_id), which can split jumbo chunks without rewriting the collection.

The pattern is general. Vitess can materialize a table into a new keyspace with a different primary vindex, and the move between databases follows the same copy, catch up, verify, switch steps (the *Online data migration (dual-write and backfill)* course, outside this course's prerequisites, covers that workflow in depth). In every system, changing the key is a full copy of the data, sized for double the storage, ending in a short write pause.

> **key:** Changing the shard key means building a second copy of the whole collection under the new key from a snapshot plus the replication log, then a brief write block to swap. Budget twice the storage, low load, and update queries to the new key right after.

**Quiz:** A 3 TB collection with 600 GB of indexes is resharded across 6 shards. Following MongoDB's formula, how much free storage does each recipient shard need?
A. 0.6 TB
B. 1.2 TB
C. 3.6 TB
D. 7.2 TB

*Answer:* B. 1.2 TB. Twice the collection plus index size, divided by the shard count: 2 x (3 + 0.6) / 6 = 7.2 / 6 = 1.2 TB per shard. 7.2 TB is the cluster-wide total; 0.6 TB forgets the factor of two (old and new copies coexist until the commit).

## Lesson 12: Splitting shards by key range: Vitess Reshard

Vitess shards MySQL. Each row's sharding column is turned into a **keyspace ID** (a byte string) by the table's **primary vindex**, and each shard owns a contiguous **key range** of keyspace IDs, including the start and excluding the end. Shard names are the range in hex: `-80` holds IDs below 0x80, `80-` holds 0x80 and above, and `-40 40-80 80-c0 c0-` is a valid four-way split. Shards need not be equal: `-80 80-c0 c0-dc00 dc00-dc80 dc80-` is also valid, which lets you split just one hot range finely.

The common `hash` vindex encrypts the 64-bit value with DES under an all-zero key (we checked the Vitess source) and uses the 8 bytes as the keyspace ID. That makes it reversible and uniformly spread. Running it for user ids 1 to 12 gives the first bytes below.

**Animation: Keyspace IDs from the hash vindex, and the shard of each user**
1. First byte of each keyspace ID (computed with DES, zero key, as in Vitess's hash.go). User 1 is 0x16..., user 4 is 0xd2...
2. Two shards: bytes below 0x80 go to -80, the rest to 80-. Here 6 users land on each.
3. Split both into four. Each old shard's rows go to exactly two new shards: -80 feeds -40 and 40-80, 80- feeds 80-c0 and c0-. No row crosses the 0x80 boundary.
4. Small samples are lumpy: 5 of these 12 users fall in c0- and only 1 in 80-c0. Over millions of ids a quarter of the key space holds about a quarter of the rows.

A **Reshard** workflow moves the data. Its lifecycle in the docs: `create` (name the source and target shards), monitor with `show` or `status`, verify with **VDiff** (which compares the rows on the source and target shards), cut over with **SwitchTraffic**, and finish with **Complete**, which removes the source shards from the topology and by default drops their tables. **Cancel** is possible only before any traffic has switched; **ReverseTraffic** sends traffic back after a switch.

Underneath is **VReplication**. Each target shard's primary runs one stream *for each source shard that the target's key range overlaps*, and each stream filters rows to its target's range. In the split above, every target overlaps exactly one source, so there are 4 streams. A stream first copies tables in primary-key order in chunks, while the source's binlog (MySQL's replication log) keeps moving; between copy cycles it runs a **catchup** and a **fast-forward** to apply changes, and when the copy is done it simply replicates.

Switching is where the brief pause happens. The docs describe resharding as copying, verifying and keeping data current on the new shards while the old ones serve all traffic, then switching with *only a few seconds of read-only downtime*, and VTGate can buffer queries during the switch so applications barely notice. Reads (served by replica and rdonly *tablets*, Vitess's name for a MySQL server plus its managing process) and writes (primaries) can be switched separately. For writes, SwitchTraffic stops writes on the source and waits for the targets to catch up, erroring out after `--timeout` (30 s by default); by default it then starts reverse replication so ReverseTraffic can roll back.

Two practical notes from the docs. `status` estimates copy progress from `information_schema` statistics, which *can be significantly off (up to 50-60%)*. And the copy phase loads the source tablets, which are often production primaries, so it can be throttled with the `--vreplication-copy-phase-max-*` flags.

> **warn:** The primary vindex is the shard key, so it must be cheap to compute during resharding. Vitess's docs advise against a lookup vindex as a primary vindex because it is too slow for resharding; if you need that control, store the keyspace ID in a column of the table.

> **key:** Vitess shards own hex key ranges of keyspace IDs, so resharding is splitting or merging ranges. Each new shard pulls from every old shard its range overlaps, copies then streams the binlog, and traffic switches with a few seconds of read-only time.

**Quiz:** A keyspace has shards `-80` and `80-`. You reshard into three uneven shards: `-55`, `55-aa` and `aa-`. How many VReplication streams run?
A. 2
B. 3
C. 4
D. 6

*Answer:* C. 4. One stream per (target, overlapping source) pair. -55 overlaps only -80 (1 stream). 55-aa spans 0x80, so it overlaps both -80 and 80- (2 streams). aa- overlaps only 80- (1 stream). Total 4. Splits that respect old boundaries need one stream per target.

**Predict:** User 11's keyspace ID starts with 0xae. After a later split of `80-c0` into `80-a0` and `a0-c0`, which shard holds user 11?

*Answer:* **a0-c0.** 0xae is at least 0xa0 and below 0xc0. Key ranges include the start and exclude the end, and only the first bytes matter here because Vitess compares keyspace IDs as left-justified byte strings.

## Lesson 13: Moving replicas of Raft-replicated ranges: CockroachDB and TiKV

In CockroachDB and TiKV every range (TiKV calls it a Region) is its own Raft group of usually three replicas: a set of copies that accept a write once a majority have it, with one leader ordering the writes. *Consistent hashing and hot-key mitigation* showed that splitting a range is mostly bookkeeping: the two halves start on the same replicas. Rebalancing is the part that moves bytes. Moving a range from stores s1 and s2 to new stores s4 and s5 means changing the *membership* of a Raft group, which Raft handles with **joint consensus**: a transitional configuration in which every decision needs a majority of both the old and the new voter sets (the *Raft and Paxos consensus* course covers it in depth). Here is how a real database strings those pieces together.

A tiny case first. Range R has voters on s1, s2 and s3; we want s3, s4 and s5. Why not just add s4 as a voter? With 4 voters a majority is 3. s4 is empty and cannot acknowledge anything until it has caught up, so every write needs all three old voters. If one of them fails during the catch-up, the range stops.

CockroachDB's `ChangeReplicas`, as its source code describes it, avoids that:

1. A distributed transaction adds each new replica as a **learner**: it receives the Raft log but has no vote, so it does not change the majority. The transaction updates both copies of the range descriptor (on the range and in the meta ranges).
2. The leader sends each learner a **snapshot**, a copy of the range as of one timestamp, subject to bandwidth rate limiting and throttling. The learner then replays the log since the snapshot.
3. A second transaction atomically promotes the learners and demotes the leaving voters. Adding one voter can use Raft's simple one-at-a-time change; anything more goes through a **joint configuration** in which decisions need a majority of both the old and the new voter sets. A final step leaves the joint state and removes the demoted replicas.

**Animation: Range descriptor during an atomic move from s1, s2 to s4, s5**
1. Start: voters on s1, s2 and s3. Majority is 2 of 3.
2. s4 is added as a learner. It gets the log and a snapshot but no vote, so the majority is still 2 of the 3 old voters.
3. s5 is added as a learner too (learners are added one by one). Both catch up from snapshots while s1, s2 and s3 keep serving.
4. Joint configuration: s4 and s5 are VOTER_INCOMING, s1 and s2 VOTER_DEMOTING_LEARNER. Every decision now needs a majority of {s1, s2, s3} and of {s3, s4, s5}.
5. The final configuration takes effect: s3, s4 and s5 are voters. s1 and s2 were demoted to learners rather than removed outright, a detail that sidesteps a bug in etcd/raft.
6. The demoted learners are removed one at a time. A removed replica that learns it was removed queues itself for garbage collection.
7. Done: the range lives on s3, s4 and s5, and it was never without a working majority.

Snapshots are the expensive part, so both systems manage them. CockroachDB (v23.1 and later) can send **delegated snapshots**: a follower near the recipient sends the snapshot on the leader's behalf, which is faster and uses less cross-region bandwidth. It can also apply admission control to snapshot ingestion based on disk bandwidth.

Data is not the only thing to balance. CockroachDB routes all reads and writes for a range through its **leaseholder** replica, and moving the lease to another existing replica moves load without copying any data. CockroachDB does this on its own: periodically each leaseholder considers moving the lease, weighing requests per locality, leases per node and latency (its docs call this Follow-the-Workload).

TiKV puts the decisions in a separate service, the **Placement Driver** (PD). Every store and every Region leader sends PD heartbeats with disk space, Region counts, read and write rates and snapshot activity. PD's scheduling plans are sequences of three basic operators, *add a replica*, *remove a replica* and *transfer a Region leader*, delivered in the response to a Region's next heartbeat. PD limits how many scheduling tasks run at once, because moving data uses network, disk and CPU that online traffic needs.

Failure handling follows the same path. A store whose heartbeats stop for 20 seconds is *Disconnect*; after `max-store-down-time` (30 minutes by default) it is *Down*, and PD starts adding replicas elsewhere for every Region that lost one.

> **warn:** Adding a new replica directly as a voter enlarges the majority before the replica can vote usefully. Always catch a new replica up as a non-voting learner first, then promote it.

> **key:** Moving a replica of a Raft group is: add it as a learner, ship a rate-limited snapshot, then atomically promote and demote through a joint configuration, and remove the leftovers. Moving a leaseholder or leader is the cheap way to shift load.

**Quiz:** A range has voters on s1, s2 and s3. An operator adds an empty s4 directly as a voter, and while s4 is still receiving its snapshot, s2 crashes. What happens to writes?
A. They continue: 3 of 4 replicas are up
B. They continue on s1 and s3, since s4 does not count yet
C. They stop: a majority of 4 is 3, and only s1 and s3 can acknowledge
D. s4 takes over as leader

*Answer:* C. They stop: a majority of 4 is 3, and only s1 and s3 can acknowledge. With four voters a majority is 3. s4 cannot acknowledge entries until it has the data, so only s1 and s3 can, and the range is unavailable until s4 catches up or s2 returns. Adding s4 as a learner first keeps the majority at 2 of 3 during the copy, which is why CockroachDB does it.

## Lesson 14: Deciding when to move: thresholds, throttles and churn

Every move costs network, disk, a brief pause and cleanup. A balancer that moves data at the first sign of imbalance can spend more effort moving data than it saves, and can even move the same data back and forth. So every real balancer has a **threshold** (how much imbalance to tolerate), a **throttle** (how much moving at once) and a **cost model** (what 'balanced' means).

Here is the threshold effect in a small simulation. Four shards of one collection grow by a random 0 to 20 MB each per tick (a hashed key: even on average, noisy in practice). The balancer moves one 128 MB chunk from the largest to the smallest shard whenever their difference reaches a threshold.

```
import random

def run(threshold, ticks=1000, chunk=128, seed=7):
    rng = random.Random(seed)
    size = [10_000.0] * 4          # MB of one collection on 4 shards
    moves = undo = 0
    last = None
    for _ in range(ticks):
        for s in range(4):         # hashed key: ~10 MB per tick each, noisy
            size[s] += rng.uniform(0, 20)
        hi = max(range(4), key=size.__getitem__)
        lo = min(range(4), key=size.__getitem__)
        if size[hi] - size[lo] >= threshold:
            undo += last == (lo, hi)   # reverses the previous move
            size[hi] -= chunk
            size[lo] += chunk
            moves += 1
            last = (hi, lo)
    return moves, undo, round(max(size) - min(size))

for t in (128, 384, 1024):
    m, u, gap = run(t)
    print(f"threshold {t:4d} MB: {m:2d} moves, {u:2d} undo the "
          f"previous one, final gap {gap} MB")
```
*Run with python3. Output:
threshold  128 MB: 71 moves, 45 undo the previous one, final gap 125 MB
threshold  384 MB:  3 moves,  0 undo the previous one, final gap 125 MB
threshold 1024 MB:  0 moves,  0 undo the previous one, final gap 451 MB*

**Animation: 1,000 ticks of growth, three thresholds (simulated)**
1. Migrations performed. A threshold of one chunk (128 MB) triggers 71 moves; three chunks (384 MB, MongoDB's rule) needs 3.
2. Moves that reverse the previous move. Moving 128 MB when the gap is just over 128 MB overshoots, so the smallest shard becomes the largest: 45 of the 71 moves undo the one before.
3. Final gap between largest and smallest shard, in MB. 384 MB stays within its threshold with 3 moves instead of 71, none undoing the one before (here it even ends as balanced as 128 MB); 1024 MB never acts and drifts to 451 MB.

That is why MongoDB waits for a difference of three range sizes, and why its docs say that for most deployments *a slightly uneven data distribution is preferable to frequent migrations*. Smaller ranges give finer balance but more migrations and more overhead at the routers. And metadata is not free: when chunks move, split or merge, every shard refreshes its metadata, CRUD operations on the collection are briefly blocked, and the pause grows with the size of the routing table, which is why MongoDB can defragment a collection by merging chunks.

Citus states its rule as a band around the average: with `threshold` 0.1, the rebalancer tries to bring every worker within 10% of average utilization, that is between 0.9 and 1.1 times the average. What 'utilization' means is a strategy: `by_shard_count` gives every shard a cost of 1, and `by_disk_size` uses shard sizes. The docs warn that counting shards is a bad plan when shards differ in size or traffic, or nodes differ in size, and suggest previewing moves with `get_rebalance_table_shards_plan` first.

Throttles limit how much moves at once:

- **MongoDB**: one migration per shard at a time, at most $n/2$ in a cluster of $n$ shards, optionally only inside a balancing window.
- **TiKV PD**: limits the number of concurrent scheduling tasks, so balancing never takes over the cluster.
- **CockroachDB**: snapshots are rate limited, and ingestion can be admission controlled by disk bandwidth.
- **Cassandra** (previous course): streaming throughput capped per node.

The cost model is the hardest part. Balancing bytes, shard counts, request rates and leaders can disagree: TiKV PD balances Region replicas, leaders and hot spots as separate goals. A shard that is small but very busy is a traffic problem, not a size problem, and moving it moves the problem.

> **warn:** A threshold no larger than the unit you move causes oscillation: moving one chunk across a gap of about one chunk just flips which shard is bigger. Make the threshold several move units wide.

> **key:** Balancers trade evenness against movement. Tolerate imbalance of a few move units, cap concurrent moves per node and per cluster, and decide explicitly whether you are balancing bytes, counts or traffic.

**Quiz:** A Citus cluster uses the `by_shard_count` strategy. One worker holds 8 small shards and another holds 8 shards that are each 10 times larger and busier. What will the rebalancer do?
A. Nothing, because each worker has the same shard count and so looks balanced
B. Move large shards off the busy worker
C. Split the large shards
D. Move small shards onto the busy worker

*Answer:* A. Nothing, because each worker has the same shard count and so looks balanced. by_shard_count gives every shard cost 1, so 8 and 8 count as balanced. The docs warn that this strategy gives bad plans when shards differ in size or traffic. by_disk_size, or a custom cost, would see the difference.

## Lesson 15: What goes wrong during a move: stale routers, orphans and lost writes

Every system in this course moves data with the same skeleton: copy a snapshot, catch up on changes, pause briefly, flip ownership in one recorded step, clean up later. The bugs live at the seams between those steps. Here they are as a checklist, each paired with the mechanism a real system uses against it.

Start with the classic. A range moved from shard P to shard Q a second ago. A router whose cached map still says P sends a write there. If P accepts it, the write is acknowledged and then lost, because Q is now the owner and P's copy will be deleted.

**Animation: Five ways a data move loses or duplicates data**
1. Stale router: the write goes to the old owner after the switch. Fix: the owner checks the routing version on every request and rejects a stale one (MongoDB StaleConfig, Redis MOVED).
2. Late write: the old owner accepts a write after the final batch of changes was shipped. Fix: stop writes on the source, drain to that exact point, then switch (critical section, Vitess stopping source writes).
3. Orphans: the old copy still sits on the donor after commit. Unfiltered reads and metadata counts see rows twice. Fix: per-shard ownership filters and deferred, rate-limited deletion.
4. Crash mid-move: a shard fails over halfway. Fix: persist the migration and its decision, keep the old owner authoritative until commit, and let the new primary finish or abort from the record.
5. Side structures: a global index, sequence or cache still points at the old shard. Fix: move or rebuild them as part of the workflow, and verify before completing.

**Stale routing.** Safety must come from the shard, not from cache refresh speed. MongoDB shards compare the request's shard version with their own and throw StaleConfig on a mismatch. Redis nodes reply MOVED for slots they no longer own, and an IMPORTING node refuses a slot's queries unless the client sent ASKING. The lab in the next lesson removes this check and watches a write disappear.

**Late writes.** The final catch-up must end at a point after which the source accepts nothing. MongoDB's donor blocks writes, then reads, before committing. Vitess's SwitchTraffic [first stops writes on the source primary](https://vitess.io/docs/reference/vreplication/movetables/) and waits for replication to the target to catch up to that point; if that takes longer than `--timeout` (default 30 s), the switch errors out instead of risking divergence.

**Orphans.** Deferred deletion is a performance choice, so readers must filter. MongoDB filters orphans in normal queries but documents two leaks: `count()` without a predicate, and read concern `"available"`. Since 5.3, change streams also skip updates to orphaned documents during range migrations, so consumers do not see phantom changes.

**Crashes.** Recovery needs a durable record of what was decided. MongoDB persists a migration document on both shards with majority write concern; a new primary finishes with the recorded decision or asks the config server, and aborts if the commit never happened. The rule from the previous course holds: until the commit, the old owner is authoritative, so an aborted move loses nothing.

**Side structures.** Data is not only rows. A Vitess lookup vindex is a table that must move with, or be rebuilt for, its owner table. Sequences and auto-increment counters, caches keyed by shard, search indexes built from the old layout (MongoDB notes that a MongoDB Search index becomes unavailable after resharding and must be rebuilt by hand) and retry state all need explicit steps. MongoDB keeps retryable writes working across a reshard for only 5 minutes.

**Capacity during the move.** A move temporarily needs room for two copies and steals I/O from live traffic. MongoDB's resharding prerequisites (twice the data in free space, I/O under 50%, CPU under 80%) exist because running out of disk mid-move can shut a node down.

**Predict:** A team writes its own shard mover: copy rows, tail the change log until lag is under 100 ms, update the routing table, then stop tailing. Under load, a few writes per move vanish. Which step is missing?

*Answer:* **Stopping writes on the source before the last drain.** Between 'lag is under 100 ms' and 'routing table updated', the source keeps accepting writes, and any that arrive after the final tailed change, or from routers that have not seen the new table, are never copied. The fix is a short write block (or an owner-side version check) on the source, a drain to that exact position, and then the switch.

> **key:** Make the owner reject requests made under an old map, freeze the source before the final drain, filter orphans until cleanup finishes, record migration decisions durably, and move every side structure (indexes, sequences, caches) as part of the same workflow.

**Quiz:** A sharded MongoDB cluster's nightly report runs `db.events.count()` without a filter, while the balancer is active. Some nights the total is higher than the true number of events. What is the right fix?
A. Disable the balancer permanently
B. Run the count against one shard only
C. Count with an aggregation using $count (or countDocuments), which applies the shards' ownership filters
D. Use read concern available for a faster count

*Answer:* C. Count with an aggregation using $count (or countDocuments), which applies the shards' ownership filters. count() without a predicate uses metadata and does not filter orphaned documents, which exist during and after migrations. An aggregation with $count, like countDocuments, runs a real query that applies each shard's ownership filter. Disabling the balancer for long periods degrades the cluster; read concern available can return orphans too.

## Lesson 16: Build it: move a key range in a live store without losing a write

Time to build the skeleton yourself and break it. The toy below has two shards and two key ranges: A is keys 0 to 49, B is keys 50 to 99. Shard s1 starts as the owner of both. We move range B to s2 while writes continue, and then a router that cached the map *before* the move writes key 70.

Each shard records which ranges it owns and at which version, logs every write, and can block a range. The router tags each request with the version from its cache and, if the shard says STALE, refreshes the map and retries once: the same loop as MongoDB's shard versioning protocol from lesson 7. The `check` flag turns the owner's version check on or off.

```
# Toy resharding: move key range B = [50, 100) from shard s1 to shard s2
# while a router with a cached (possibly stale) map keeps writing.
CONFIG = {"A": ("s1", 1), "B": ("s1", 1)}        # range -> (owner, version)

def rng(key): return "A" if key < 50 else "B"

class Shard:
    def __init__(self, name, check):
        self.name, self.check = name, check
        self.data, self.log, self.owned, self.blocked = {}, [], {}, set()
    def write(self, key, val, ver):
        r = rng(key)
        if r in self.blocked: return "BLOCKED"
        if self.check and self.owned.get(r) != ver: return "STALE"
        self.data[key] = val; self.log.append((key, val)); return "OK"

class Router:
    def __init__(self): self.cache = dict(CONFIG)   # copied once, then stale
    def write(self, shards, key, val):
        owner, ver = self.cache[rng(key)]
        res = shards[owner].write(key, val, ver)
        if res == "STALE":                           # refresh, retry once
            self.cache = dict(CONFIG)
            owner, ver = self.cache[rng(key)]
            res = shards[owner].write(key, val, ver) + " after refresh"
        return f"{owner}: {res}"
```
*Part 1: the configuration, shards and router.*

```
def run(check):
    s1, s2 = Shard("s1", check), Shard("s2", check)
    shards = {"s1": s1, "s2": s2}
    s1.owned = {"A": 1, "B": 1}
    r_new, r_old = Router(), Router()
    for k in (10, 60, 70): r_new.write(shards, k, "v1")
    # 1. snapshot of B, remembering the log position
    pos = len(s1.log)
    s2.data.update({k: v for k, v in s1.data.items() if rng(k) == "B"})
    # 2. writes keep going to the old owner during the copy
    r_new.write(shards, 60, "v2")
    # 3. critical section: block B on s1, drain the log, flip ownership
    s1.blocked.add("B")
    for k, v in s1.log[pos:]:
        if rng(k) == "B": s2.data[k] = v
    CONFIG["B"] = ("s2", 2); s2.owned["B"] = 2
    del s1.owned["B"]; s1.blocked.discard("B")
    # 4. a router that never saw the change writes key 70
    print("  stale router write:", r_old.write(shards, 70, "v3"))
    CONFIG["B"] = ("s1", 1)                          # reset for the next run
    return s2.data

for check in (False, True):
    print("version check" if check else "no version check")
    print("  s2 owns B and holds:", run(check))
```
*Part 2: the move. Run the whole file with python3.*

**Animation: Tracing the move with the version check on**
1. Three writes land on s1, the owner of both ranges. r_old copied the map at creation, so it holds version 1 of B forever.
2. Snapshot: copy B's rows to s2 and remember the log position, so we know which later changes to replay.
3. A write during the copy still goes to s1, the authoritative owner. s2 is now behind by one change.
4. Critical section: block B on s1 so nothing new arrives, then replay every logged change after pos. s2 catches up.
5. Flip ownership in one step: the map and both shards now say s2 owns B at version 2, and s1 unblocks.
6. With the check on: s1 no longer owns B, so it answers STALE; the router refreshes and the write lands on s2.

Running the file prints both variants:

```
no version check
  stale router write: s1: OK
  s2 owns B and holds: {60: 'v2', 70: 'v1'}
version check
  stale router write: s2: OK after refresh
  s2 owns B and holds: {60: 'v2', 70: 'v3'}
```

Without the check, s1 happily stores key 70 = v3 and replies OK. The client believes the write succeeded, but the owner s2 still has v1, and s1's copy of range B is exactly what a range deleter would remove. That is a **lost acknowledged write**, the worst outcome a database can have. With the check, the same stale router is corrected on its first attempt.

Things to try, each mirroring a real failure from lesson 15:

1. Add `r_new.write(shards, 60, "v4")` between the replay loop and the ownership flip. With the block in place s1 answers BLOCKED; delete `s1.blocked.add("B")` and s1 answers OK, yet s2 ends with 60 = v2. The late write is never copied.
2. Skip the replay loop. The write of 60 = v2 made during the copy is lost: snapshot alone is not enough.
3. Make the stale router write key 10 (range A). Nothing changed for A, so the old version is still correct and the write succeeds directly: versions only reject what actually moved.
4. Crash between the snapshot and the flip by returning early. s1 still owns B at version 1, so nothing is lost; the move just has to start again.

> **key:** The three lines that make the move safe are the replay of changes made during the copy, the write block before the final drain, and the owner's version check. Remove any one and an acknowledged write can vanish.

**Quiz:** In the lab, you keep the version check but remove `s1.blocked.add("B")`, and a write of key 60 from an up-to-date router arrives after the replay loop but before `CONFIG["B"] = ("s2", 2)`. What happens?
A. s1 rejects it as STALE
B. The router sends it to s2
C. It is replayed automatically when ownership flips
D. s1 accepts it (it still owns B at version 1), but the replay already ran, so s2 never gets it: the write is lost

*Answer:* D. s1 accepts it (it still owns B at version 1), but the replay already ran, so s2 never gets it: the write is lost. The router's version 1 still matches s1's ownership, so the version check passes and s1 accepts the write. The replay loop has already finished, so the change never reaches s2, and the flip makes s2 the owner without it. The write block is what closes this window; the version check only protects against stale maps.

## Sources

- [MongoDB Manual: Choose a Shard Key](https://www.mongodb.com/docs/manual/core/sharding-choose-a-shard-key/)
- [MongoDB Manual: Sharded Cluster Balancer (migration procedure and thresholds)](https://www.mongodb.com/docs/manual/core/sharding-balancer-administration/)
- [MongoDB Manual: Data Partitioning with Chunks](https://www.mongodb.com/docs/manual/core/sharding-data-partitioning/)
- [MongoDB Manual: Reshard a Collection](https://www.mongodb.com/docs/manual/core/sharding-reshard-a-collection/)
- [MongoDB Manual: Routing with mongos](https://www.mongodb.com/docs/manual/core/sharded-cluster-query-router/)
- [MongoDB source: migrations, ownership filter and range deletion (README_migrations.md)](https://github.com/mongodb/mongo/blob/master/src/mongo/db/s/README_migrations.md)
- [MongoDB source: shard versioning protocols](https://github.com/mongodb/mongo/blob/master/src/mongo/db/versioning_protocol/README_versioning_protocols.md)
- [MongoDB source: resharding internals](https://github.com/mongodb/mongo/blob/master/src/mongo/db/s/resharding/README.md)
- [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Vitess docs: Sharding (key ranges, shard names, resharding)](https://vitess.io/docs/reference/features/sharding/)
- [Vitess docs: Vindexes](https://vitess.io/docs/reference/features/vindexes/)
- [Vitess docs: Reshard](https://vitess.io/docs/reference/vreplication/reshard/)
- [Vitess docs: VReplication, life of a stream](https://vitess.io/docs/reference/vreplication/internal/life-of-a-stream/)
- [Vitess docs: Sequences](https://vitess.io/docs/reference/features/vitess-sequences/)
- [Vitess docs: Distributed transactions](https://vitess.io/docs/reference/features/distributed-transaction/)
- [Citus docs: Choosing distribution column and table co-location](https://docs.citusdata.com/en/stable/sharding/data_modeling.html)
- [Citus docs: function reference (rebalancer, shard moves, tenant isolation)](https://docs.citusdata.com/en/stable/develop/api_udf.html)
- [Amazon DynamoDB docs: Global secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
- [Amazon DynamoDB docs: Local secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html)
- [CockroachDB source: ChangeReplicas with learners and joint configurations (replica_command.go)](https://github.com/cockroachdb/cockroach/blob/master/pkg/kv/kvserver/replica_command.go)
- [CockroachDB docs: Replication layer (snapshots, leases)](https://www.cockroachlabs.com/docs/stable/architecture/replication-layer)
- [TiDB docs: Scheduling with the Placement Driver](https://docs.pingcap.com/tidb/stable/tidb-scheduling/)
- [Notion engineering: Herding elephants, sharding Postgres at Notion](https://www.notion.com/blog/sharding-postgres-at-notion)
- [Twitter Snowflake README (ID layout)](https://github.com/twitter-archive/snowflake/tree/snowflake-2010)
