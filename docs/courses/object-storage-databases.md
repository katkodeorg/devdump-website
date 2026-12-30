# Object storage-backed databases: S3-native and tiered storage

How databases, logs and tables keep durable data in S3: batching writes, CAS commits and fencing, LSM compaction and GC, Iceberg and Delta, caching and hedged reads, Aurora and Neon, and warehouse pruning.

Storage, I/O and distributed · Advanced · 10 lessons · about 140 minutes · https://devdump.katkode.com/courses/object-storage-databases

Why it matters: S3-native databases rework LSM files and WAL durability for object storage.

Prerequisites: [B-trees vs LSM-trees and compaction](https://devdump.katkode.com/courses/btree-vs-lsm-compaction.md), [fsync, write-ahead logs and group commit](https://devdump.katkode.com/courses/fsync-wal-group-commit.md)

## What you will learn

- Explain why per-request pricing and 100 ms latency force object storage-backed systems to batch writes into few large objects
- Compute the monthly PUT bill and average ack latency for a given flush interval and number of writers
- Build a log on a fake bucket with data-then-commit, conditional-write fencing and grace-period orphan cleanup
- Explain how SlateDB compacts and garbage-collects an LSM in a bucket, and why compaction is bound by network bandwidth
- Explain how Iceberg and Delta commit with one atomic conditional write, retry optimistically and keep snapshot reads consistent
- Estimate read latency and cost from cache hit rate, request size and hedging, and size concurrency for a target throughput
- Explain Aurora's 4 of 6 quorum log storage and Neon's branches, and choose between tiered, S3-native and quorum-log designs
- Compute a warehouse scan's GET bill with and without min-max pruning, and find where cross-AZ charges arise

## Lesson 1: Object storage is a strange kind of disk

**Kafka** is a distributed log: producers append records to named **topics**, each topic is split into **partitions** (ordered, append-only logs in which every record gets a sequence number called its **offset**), and a **broker** is a server that stores partitions and answers Produce (write) and Fetch (read) requests. A classic database or Kafka broker keeps its data on the local disks of the machine that serves it, and replicates that data to other machines for safety. The data and the server are welded together. When a broker dies, a replacement must copy everything the dead one held, and the authors of KIP-405 (Kafka Improvement Proposal 405, the design document that added tiered storage to Kafka) note that recovery and rebalancing time is proportional to the amount of data stored locally on the broker.

**Object storage-backed databases** cut that weld. The durable copy of the data lives in an object store such as Amazon S3, and the servers become mostly **stateless compute**: they hold caches and in-flight buffers, but losing one loses nothing that was acknowledged. Any node can serve any request, so scaling out means starting a process, not moving terabytes.

**Animation: From stateful brokers to stateless compute over S3**
1. Shared-nothing: each node owns the data on its own disk and replicates it to peers over the network. Data and server are tied together.
2. Node C fails. Its replacement must re-copy everything Disk C held from the surviving replicas before it is fully useful. The bigger the disk, the longer this takes.
3. Object storage-backed: the durable copy lives in S3, and a small metadata store records which objects make up the database. Nodes keep only caches.
4. Now losing Node C loses only a cache. A fresh node starts, reads the metadata, and can serve any request at once. Scaling out moves no data.

What S3 gives you, per the AWS docs:

- **Durability and availability**: S3 Standard is designed for 99.999999999% durability (eleven nines) and 99.99% availability, with data stored in at least 3 Availability Zones. An **Availability Zone (AZ)** is one or more separate data centers inside an AWS region, with its own power and networking, so one zone can fail without taking down the others.
- **Strong read-after-write consistency**: after a successful PUT or DELETE, any later GET or LIST sees it. Updates to a single key are atomic: a reader gets the old object or the new one, never a mix.
- **Low storage price**: USD 0.023 per GB-month (storing one gigabyte for one month) for S3 Standard in us-east-1, the AWS region in Northern Virginia (first 50 TB). Prices in this course are from AWS's [price list for S3 in us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/us-east-1/index.json) as read on 2026-11-29.

What it does not give you:

- **No append or in-place update** in S3 Standard (general purpose buckets). A PUT writes a whole object. Changing one byte means writing a new object. Only the S3 Express One Zone class allows appending to an object.
- **No atomic multi-key update.** The docs say updates are key-based, and two concurrent PUTs to one key resolve by last writer wins.
- **Every request costs money and time.** In us-east-1 a PUT costs USD 0.005 per 1,000 and a GET USD 0.0004 per 1,000. AWS cites roughly 100 to 200 ms for small objects, and supports at least 3,500 writes or 11,000 reads per second per partitioned **prefix**, scaling up gradually beyond that (with 503 Slow Down errors meanwhile). A prefix is the set of leading characters of an object's key, such as `logs/2024/` in `logs/2024/file-1`. The slash is not special, so folder-like names alone add no capacity. S3 scales request capacity per prefix, so spreading keys over many prefixes, for example by starting names with a character taken from a hash of the key, raises the total rate.

**S3 Express One Zone** is the exception worth knowing. It keeps objects in a *directory bucket* inside one AZ that you choose, next to your compute, and AWS describes it as consistent single-digit millisecond access, up to 10 times faster than S3 Standard. The trade-offs: data is stored on multiple devices in that one zone, not across zones, and it is designed for 99.95% availability rather than 99.99%; storage costs USD 0.11 per GB-month instead of 0.023; requests are cheaper (USD 0.00113 per 1,000 PUTs, 0.00003 per 1,000 GETs) but uploads and retrievals add per-GB charges. It is also the class that supports [appends](https://docs.aws.amazon.com/AmazonS3/latest/userguide/directory-buckets-objects-append.html), up to 10,000 per object. Lesson 10 weighs it for a real query.

**Predict:** A B-tree engine writes dirty 4 KiB pages. Suppose you map each page to its own S3 object and write 1 GiB of data that way. Compare the PUT bill to the cost of simply storing that 1 GiB for a month.

*Answer:* 1 GiB is 262,144 pages, so 262,144 PUTs at USD 0.005 per 1,000 costs about **USD 1.31**. Storing 1 GiB for a month costs USD 0.023. Writing it once in 4 KiB pieces costs about **57 months of storage**, and each PUT also takes on the order of 100 ms. Written as sixteen 64 MiB objects it costs USD 0.00008.

**Animation: Writing 1 GiB to S3: object size decides the bill**
1. Baseline: one GiB in S3 Standard for one month costs USD 0.023.
2. Writing it as 16 objects of 64 MiB is 16 PUTs: USD 0.00008, too small to see. Large objects make request cost negligible.
3. Writing it as 262,144 objects of 4 KiB costs USD 1.31, about 57 times the monthly storage price. Per-request pricing punishes small writes.

> **warn:** S3 is not just a slow disk. A disk charges nothing per write and lets you overwrite 4 KiB in place. S3 charges per request, writes whole immutable objects, and takes tens to a couple of hundred milliseconds per request. Every design in this course reshapes writes into **few, large, immutable objects**.

Real systems fall into four families, and we will study each:

1. **S3-native**: an acknowledged write is already in object storage. WarpStream (Kafka protocol), SlateDB (an LSM key-value store) and turbopuffer (vector and full-text search) work this way.
2. **Tables on object storage**: immutable columnar files plus one atomically advanced commit point, shared by many engines. Iceberg and Delta Lake tables and the Snowflake warehouse work this way.
3. **Fast log plus a storage service**: commits go to a small replicated log and pages are built behind it. Neon keeps its pages in S3; Amazon Aurora keeps them on its own storage fleet and backs up to S3.
4. **Tiered storage**: local disks stay primary, and old data moves to S3. Kafka's KIP-405 works this way.

> **key:** Object storage is cheap, durable and shared, which makes compute stateless. The price is high per-request latency and a per-request fee. Everything else follows from batching writes and caching reads to pay that price rarely.

**Quiz:** Which S3 guarantee is what lets a brand-new node read a file that another node wrote a moment ago, without any coordination between the two nodes?
A. Eleven nines of durability
B. Strong read-after-write consistency for PUTs
C. Storage across at least 3 Availability Zones
D. Per-prefix request rate scaling

*Answer:* B. Strong read-after-write consistency for PUTs. Durability and multiple AZs keep data safe, but a reader could still see a stale or missing object if S3 were eventually consistent. Strong read-after-write consistency means any GET or LIST that starts after a successful PUT returns the new object, so a fresh node can trust what it reads.

**Quiz:** A team builds a Kafka-like log by writing every produced record as its own S3 object. Traffic is 20,000 small records per second into one prefix. What breaks first?
A. Durability, because small objects are stored in one AZ
B. Nothing, S3 scales automatically and instantly
C. Request rate and cost: 20,000 PUTs per second is far above the 3,500 per prefix guideline and costs about USD 259,200 a month
D. Consistency, because LIST will miss new objects

*Answer:* C. Request rate and cost: 20,000 PUTs per second is far above the 3,500 per prefix guideline and costs about USD 259,200 a month. 20,000 PUT/s x 2,592,000 s per month x USD 0.000005 = USD 259,200 a month. S3 guides at least 3,500 writes per second per prefix and returns 503 Slow Down while scaling. Durability and LIST consistency are not the problem.

## Lesson 2: Batching writes: the cost versus latency dial

Recall **group commit** from the write-ahead log (WAL) course: many transactions share one fsync, so the cost of the slow operation is split across them. Object storage-backed systems apply the same idea to PUTs. A writer buffers incoming requests for a **flush interval** $T$, then writes everything as one object. Every request in the batch waits for that PUT before it is acknowledged. To price this, count PUTs: a writer that flushes every $T$ seconds makes $1/T$ PUTs per second, and $W$ such writers make $W/T$. A 30-day month has 30 x 86,400 = 2,592,000 seconds, and USD 0.005 per 1,000 PUTs (S3 Standard, us-east-1, read 2026-11-29) is USD 0.000005 per PUT. Multiply the three.

$$
\text{PUT cost per month} = \underbrace{\frac{W}{T}}_{\text{PUTs per second}} \times 2{,}592{,}000\ \text{s} \times \text{price}_{\text{PUT}}
$$
*W is the number of independent object streams (writers, or partitions if each gets its own file). At USD 0.005 per 1,000 PUTs, one PUT per second costs USD 12.96 a month.*

WarpStream's architecture docs give the naive case: one file per Kafka partition every 100 ms gives Kafka-like latency, but costs roughly USD 130 per partition per month in PUTs alone. Check it: 10 PUT/s x 2,592,000 s x USD 0.000005 = **USD 129.60**. One file every 30 seconds costs only USD 0.432, but 30 seconds of latency is not acceptable for a streaming system.

**Animation: Monthly PUT bill versus flush interval**
1. One partition, one file per flush. At T = 100 ms the bill is USD 129.60 a month, matching the WarpStream docs. Cost falls as 1/T: ten times longer buffering, ten times cheaper.
2. Now 1,000 partitions, each with its own file. At T = 250 ms that is 4,000 PUT/s and USD 51,840 a month, above the 3,500 PUT/s per prefix guideline too.
3. Pack all partitions into one file per agent. Three agents at T = 250 ms make 12 PUT/s: USD 155.52 a month. Cost now scales with agents, not partitions.
4. Drag A, the number of agents, or P, the number of partitions. The gap between the curves is the factor P/A, here more than 300 times, at the same latency.

That is WarpStream's design. Its stateless **Agents** (WarpStream's name for its broker processes) buffer Produce requests from many clients and partitions, and by default flush after **250 ms or 4 MiB (configurable from 1 to 64 MiB), whichever comes first**. Each file holds records from many topic-partitions (a topic-partition is one partition of one topic). Only after the file is in object storage *and* its metadata is committed does the Agent acknowledge the batch. Compaction in the background later merges these mixed files so that each partition's data sits together for efficient replay, much like LSM compaction merges small sorted runs.

Why compact at all? A consumer replaying one partition from mixed files must read a slice of every file written in that period. Take 3 Agents flushing every 250 ms: 3 x 4 x 3,600 = 43,200 files an hour. If partition 7 receives 1 MiB/s, its 3,600 MiB for the hour is spread as about 85 KiB per file, so replay costs 43,200 byte-range GETs, each one mostly waiting for its first byte. After compaction groups partition 7's records together, the same hour is 225 reads of 16 MiB. Lesson 5 shows how an LSM on object storage organizes exactly this kind of background merging.

**Animation: Replaying one hour of partition 7 (model)**
1. Mixed files: partition 7's hour is a small slice of each of 43,200 files, so replay needs 43,200 GETs of about 85 KiB: USD 0.0173 at USD 0.0004 per 1,000, and a first-byte wait per GET.
2. Compacted: the same 3,600 MiB sits together and is read in 16 MiB ranges, 225 GETs and USD 0.00009. 192 times fewer requests. Simplified: real compaction targets and sizes vary.

**Animation: One flush cycle (simplified latency model)**
1. Three producers send records at 10, 120 and 240 ms. The Agent holds them in one in-memory buffer. Simplified model: PUT takes 150 ms (mid-range of AWS's 100 to 200 ms), metadata commit 10 ms.
2. At 250 ms the time trigger fires. The whole buffer becomes one object and is PUT to S3. A new buffer starts collecting the next batch.
3. The PUT succeeds at 400 ms; the Agent commits the file's metadata, done at 410 ms, then acks all three. Latencies: r1 400 ms, r2 290 ms, r3 170 ms.

$$
\bar t_{\text{ack}} \approx \frac{T}{2} + t_{\text{PUT}} + t_{\text{commit}} = 125 + 150 + 10 = 285\ \text{ms}
$$
*t bar ack is the average time from arrival to acknowledgement. A request arriving at a random moment in the window waits between T and 0, so T/2 on average. Numbers are this lesson's simplified model, not a benchmark.*

**Predict:** Ingest grows to 64 MiB/s on one Agent configured with 250 ms / 8 MiB limits. How often does it flush now, and what happens to the average buffer wait?

*Answer:* 8 MiB fills in 8 / 64 = 0.125 s, so the **size trigger** fires first: the Agent flushes every 125 ms, 8 PUT/s, each object 8 MiB. The average buffer wait halves to about 62.5 ms. Below 32 MiB/s (8 MiB per 250 ms) the time trigger wins and objects are smaller. Busy writers get both lower latency and a fixed number of bytes per PUT.

> **tip:** The time limit bounds latency for a quiet writer. The size limit bounds memory and object size for a busy one. Tuning both is the main knob of every S3-native write path.

**Quiz:** In the model above (T = 250 ms, PUT 150 ms, commit 10 ms) average latency is 285 ms. You halve T to 125 ms. What happens?
A. Latency falls to about 222.5 ms and PUT cost doubles
B. Latency halves to about 142 ms and PUT cost is unchanged
C. Latency is unchanged because the PUT dominates
D. Latency falls to about 222.5 ms and PUT cost halves

*Answer:* A. Latency falls to about 222.5 ms and PUT cost doubles. Only the buffer wait T/2 shrinks, from 125 to 62.5 ms, so the average becomes 222.5 ms; the PUT and commit times do not change. Flushing twice as often makes twice as many PUTs, so the request bill doubles. That is the dial: you trade money for latency, and the PUT time is a floor you cannot buffer away.

**Quiz:** To cut latency further, an engineer changes the Agent to acknowledge a Produce request as soon as it lands in the in-memory buffer. What does this break?
A. Ordering within a partition
B. Nothing, since S3 is durable
C. Compaction, because files get smaller
D. Durability: if the Agent crashes before the PUT, acknowledged records are lost

*Answer:* D. Durability: if the Agent crashes before the PUT, acknowledged records are lost. The buffer is memory in a stateless process. WarpStream never acknowledges a write until it is in object storage and committed to the metadata store, which is what lets it lose every Agent without losing acknowledged data. Acking from memory turns a crash into data loss.

## Lesson 3: Committing to object storage: metadata, CAS and fencing

A database is many objects, but S3 is atomic only per key. So every design keeps a small **source of truth** that says which objects make up the database right now. WarpStream uses a separate metadata store (each Virtual Cluster, WarpStream's name for the metadata of one cluster, is a **replicated state machine**: several copies apply the same operations in the same order, so they all hold the same state, and every operation is journaled to a strongly consistent log; how such a log gets its copies to agree on one order, by majority acknowledgement under an elected leader, is the subject of the Raft and Paxos course, and here we only need that each commit is atomic and totally ordered). SlateDB, an LSM tree that writes everything to object storage, keeps a **manifest** object in the bucket, much like RocksDB's MANIFEST file: a small file that lists which SST files currently make up the database (SSTs are the sorted, immutable files an LSM tree is made of).

The write protocol is then always two steps:

1. **PUT the data** under a fresh, unique object name. Nobody references it yet, so nobody can see it.
2. **Commit** by atomically adding a reference to it in the metadata. Only now acknowledge the client.

In WarpStream the commit step is also where ordering is decided: files may reach S3 out of order, but the metadata store assigns offsets when it commits each batch, so any Agent can write any partition and Kafka ordering still holds.

**Animation: The two-step write: data first, then metadata**
1. The producer sends records for partition 7. The Agent batches them with other partitions' records into one file.
2. Step 1: the file is written under a unique name. It is durable now, but no metadata points to it, so no reader can see it.
3. Step 2: the commit records which offset ranges of which partitions live in file-42. The metadata store assigns the offsets, which fixes the order.
4. Only after both steps does the producer get its ack. Acknowledged means durable in S3 and visible through the metadata.

**Predict:** The Agent crashes right after S3 returns 200 OK for file-42, before the metadata commit. Is any acknowledged data lost? Can consumers see file-42?

*Answer:* No acknowledged data is lost, because the producer never received an ack; it will retry through another Agent. Consumers never see file-42 either, because readers find data only through the metadata. File-42 is an **orphan**: durable but unreferenced garbage. A background cleaner may delete it only once it is unreferenced *and* older than a grace period, because an unreferenced file may also belong to a slow writer that is about to commit it; lesson 4 shows what goes wrong without that rule. Writing data first and committing second makes crashes leave garbage, never corruption.

The harder problem is a **zombie writer**. Single-writer designs such as SlateDB assume exactly one process writes the database. Suppose writer A stalls in a long GC (garbage collection) pause, during which the runtime freezes the whole process, an orchestrator decides it is dead, and starts writer B. Then A wakes up and, unaware, keeps writing. Without protection both write WAL files and the manifest, and S3's default rule for concurrent PUTs to one key is last writer wins.

The fix needs an atomic **create if absent**. S3 added conditional writes in August 2024 (create-if-absent) and November 2024 (If-Match): with the header `If-None-Match: *`, a PUT succeeds only if no object has that key. If several conditional writes race for the same key, the first to finish wins and the rest get `412 Precondition Failed`. S3 returns an **ETag** (entity tag) with every object: an identifier of that version of its content, which changes whenever the content changes. With `If-Match: <ETag>`, a PUT succeeds only if the object still has that ETag, that is, it is unchanged since you read it, which gives compare-and-swap (CAS) on a mutable object. Other stores offer the same create-if-absent: Google Cloud Storage with the precondition `ifGenerationMatch=0` ([request preconditions](https://cloud.google.com/storage/docs/request-preconditions)) and Azure Blob Storage with `If-None-Match: *`.

```
aws s3api put-object --bucket my-db --key wal/00000000000000000002.sst \
    --body fence.sst --if-none-match "*"
# 200 OK                    -> we own slot 2
# 412 Precondition Failed   -> someone else wrote slot 2 first
```
*Conditional create with the AWS CLI, as in the S3 docs. The key is a WAL slot named by a zero-padded 20-digit ID, as SlateDB names its WAL files.*

SlateDB's manifest design (RFC-0001, its first numbered design document, or request for comments) builds **fencing** on top of that. Fencing means making sure that once a new writer takes over, the old one can no longer change anything, even if it is still running. The manifest holds a `writer_epoch`, a counter that goes up by one each time a new writer starts, and SlateDB stores its WAL as SST files too, so every WAL SST is stamped with the epoch of the writer that wrote it.

1. On startup a writer reads the latest manifest, increments `writer_epoch`, and writes the next numbered manifest with CAS.
2. It then writes an empty **fencing SST** with its new epoch at the next WAL ID, again with CAS.
3. If that CAS fails, it reads the winner's epoch. Older epoch: move to the next ID and retry. Newer epoch: it has been fenced and must halt.

**Animation: Fencing a zombie writer in the WAL (RFC-0001 example)**
1. Writer A runs with epoch 1 and writes WAL SSTs 0 and 1. Each SST records the writer epoch e1.
2. Writer B starts, bumps the manifest epoch to 2, then writes an empty fencing SST at slot 2 with If-None-Match. It wins. Writer A is now fenced, but does not know it yet.
3. Zombie A wakes and tries to write its next SST at slot 2. The conditional PUT returns 412. A reads slot 2, sees epoch 2 is newer than its own, and halts.
4. Writer B continues at slot 3. WAL IDs stay contiguous and every slot was written exactly once, so readers replaying the WAL never see two histories.

> **warn:** Leases and timeouts alone do not fence. A paused process cannot notice that its lease expired while it was paused, so its next write happens anyway. Safety comes from the **storage rejecting** the stale writer: a conditional PUT on a slot the new writer already claimed.

> **key:** Write data under fresh names, then commit a reference atomically. Use a create-if-absent or compare-and-swap on the commit point so that exactly one writer can ever extend the history.

**Quiz:** New writer B (epoch 2) tries its fencing write at WAL slot 2 and gets 412. Reading slot 2, it finds an SST from old writer A with epoch 1. What should B do?
A. Halt, because it lost the race
B. Overwrite slot 2 without a condition, since its epoch is higher
C. Retry the fencing write at slot 3
D. Wait for A's lease to expire, then retry slot 2

*Answer:* C. Retry the fencing write at slot 3. This is RFC-0001's second example. A simply got one more SST in before B's fence. Because the winner's epoch is older, B moves to the next ID and retries; once its fence lands, A will hit B's SST and halt. Halting is only right when the winner's epoch is newer. Overwriting would destroy A's acknowledged data.

**Quiz:** Why does SlateDB write each manifest version as a new numbered object (00...02.manifest, 00...03.manifest) instead of overwriting one manifest key?
A. S3 cannot overwrite objects
B. With create-if-absent on the next number, two writers cannot both install version N+1; a plain overwrite of one key is last writer wins
C. Numbered objects are cheaper to PUT
D. LIST is only consistent for new keys

*Answer:* B. With create-if-absent on the next number, two writers cannot both install version N+1; a plain overwrite of one key is last writer wins. S3 can overwrite, and LIST is strongly consistent, but concurrent unconditional PUTs to one key resolve as last writer wins, silently losing an update. A conditional create on the next ID means exactly one of two racing writers succeeds, which is a compare-and-swap on the database state.

## Lesson 4: Build it: a tiny S3-native log with conditional writes

The last two lessons gave you the pieces: batch records into few large objects, PUT data under a fresh name, commit with a create-if-absent, fence a zombie with an epoch, and clean up orphans. Here you assemble them into one small working log, about 100 lines of Python, and watch each piece earn its place.

No cloud account is needed. `FakeS3` is a Python dict that behaves like a bucket for the four calls we use: a PUT that replaces the whole object, GET, LIST in key order, and DELETE. Its `put` takes `if_none_match=True`, which mimics S3's `If-None-Match: *` header: if the key already exists, it raises `PreconditionFailed`, the stand-in for S3's `412 Precondition Failed`. A clock field `now` lets us move time by hand, so every run is deterministic.

```
import json, itertools

class PreconditionFailed(Exception): pass          # S3 answers 412

class FakeS3:
    """A dict standing in for a bucket: whole-object PUT, GET, LIST, DELETE."""
    def __init__(self): self.objs, self.now, self.puts = {}, 0.0, 0
    def put(self, key, body, if_none_match=False):
        self.puts += 1
        if if_none_match and key in self.objs: raise PreconditionFailed(key)
        self.objs[key] = (body, self.now)             # (bytes, time written)
    def get(self, key): return self.objs[key][0]
    def list(self, prefix): return sorted(k for k in self.objs if k.startswith(prefix))
    def delete(self, key): self.objs.pop(key, None)
    def age(self, key): return self.now - self.objs[key][1]
```
*Part 1, the fake bucket (s3log.py). It also counts PUTs, since each one is billed, and records when each object was written so that a cleaner can ask how old it is.*

The log keeps its source of truth in numbered **manifest slots**: `manifest/00000000000000000000`, then `...0001`, and so on, each created with a conditional PUT. A manifest records the writer's epoch and the data objects it adds. Reading the log means replaying the slots in order.

A writer starts by listing the slots, taking the latest epoch plus one, and writing a fencing manifest into the next free slot, much like SlateDB's fencing write in the last lesson. Then it buffers records and flushes when the oldest buffered record is 250 ms old or the buffer reaches a size limit (64 bytes here, so a toy run trips it; WarpStream's default is 4 MiB). Simplified: SlateDB keeps WAL SSTs and manifests as separate objects, while this toy uses one numbered sequence for both.

```
class Writer:
    def __init__(self, s3, name, max_ms=250, max_bytes=64):
        self.s3, self.name, self.max_ms, self.max_bytes = s3, name, max_ms, max_bytes
        self.buf, self.first, self.seq = [], None, itertools.count()
        slots = s3.list("manifest/")
        self.next = len(slots)                       # next manifest slot to try
        self.epoch = 1 + (json.loads(s3.get(slots[-1]))["epoch"] if slots else 0)
        self.commit([])                              # fencing commit with the new epoch
    def append(self, rec):
        if self.first is None: self.first = self.s3.now
        self.buf.append(rec); self.tick()
    def tick(self):                                  # called on every record and by a timer
        full = sum(len(r) for r in self.buf) >= self.max_bytes
        old = self.buf and (self.s3.now - self.first) * 1000 >= self.max_ms
        if full or old: self.flush()
    def flush(self, commit=True):
        key = f"data/{self.name}-e{self.epoch}-{next(self.seq):03d}"
        self.s3.put(key, json.dumps(self.buf).encode())   # 1. data under a fresh name
        self.buf, self.first = [], None
        if commit: self.commit([key])                      # 2. commit, then ack
        return key
```
*Part 2, the writer (s3log.py). `flush` is the two-step write: PUT the data under a fresh name, then commit a reference to it. With `commit=False` it simulates a crash between the two steps.*

```
    def commit(self, keys):
        while True:
            slot = f"manifest/{self.next:020d}"
            body = json.dumps({"epoch": self.epoch, "data": keys}).encode()
            try:
                self.s3.put(slot, body, if_none_match=True); self.next += 1; return slot
            except PreconditionFailed:
                winner = json.loads(self.s3.get(slot))["epoch"]
                if winner > self.epoch: raise RuntimeError(f"{self.name} fenced by epoch {winner} at {slot[-3:]}")
                self.next += 1                       # an older epoch won: try the next slot

def replay(s3):
    out = []
    for m in s3.list("manifest/"):
        for key in json.loads(s3.get(m))["data"]:
            out += json.loads(s3.get(key))           # KeyError if a cleaner deleted it
    return out

def clean(s3, grace_s):
    live = {k for m in s3.list("manifest/") for k in json.loads(s3.get(m))["data"]}
    doomed = [k for k in s3.list("data/") if k not in live and s3.age(k) > grace_s]
    for k in doomed: s3.delete(k)
    return doomed
```
*Part 3, the commit loop, the reader and the cleaner (s3log.py). A 412 on a slot means someone else filled it: halt if their epoch is newer, otherwise try the next slot. The cleaner deletes data objects that no manifest references and that are older than a grace period.*

**Predict:** In step 2 of the run below, writer A has paused. Writer B starts, gets epoch 2 and fences slot 3. Then A wakes up, buffers one more record, `late`, and flushes. Predict: does A's data PUT succeed? Does its commit? Is `late` ever acknowledged or visible?

*Answer:* A's data PUT **succeeds**: it is a fresh name, and nothing stops anyone writing an unreferenced object. Its commit tries slot 3, gets a 412, reads B's epoch 2, which is newer than A's epoch 1, and halts. So `late` is never acknowledged and never visible to readers; the object `data/A-e1-002` is left behind as an **orphan**. Fencing protects the history, not the bucket: a zombie can still create garbage, which is why a cleaner exists.

**Animation: Running the five scenarios (run.py, real output)**
1. Step 1. A fences slot 0, then r1 to r4 flush together once the oldest is 260 ms old (time trigger), and the 70-byte record flushes alone (size trigger). Two data PUTs plus three manifest PUTs.
2. Step 2. B fences slot 3. Zombie A flushes `late`: its data PUT works, its commit on slot 3 gets 412, it sees epoch 2 and halts. B keeps writing at slot 4. Readers never see `late`.
3. Step 3. B writes `b2` as data and crashes before committing. The object is durable but no manifest points to it, so the reader cannot see it and no client was acked. Crashes leave garbage, never corruption.
4. Step 4. Writer C has PUT `c1` and is about to commit when a cleaner with no grace period runs. C's object is unreferenced too, so it is deleted with the real orphans. C's commit then succeeds and points at nothing.
5. Step 5. Same race with a 300 s grace period: at t = 3 nothing young is touched, C commits safely, and the true orphan Z is deleted once it is 398 s old. Slow writers are safe as long as the PUT-to-commit gap stays under the grace.

What the run shows:

- **Batching** is what keeps the bill sane: four records cost one data PUT, not four. Each commit is also a PUT, so a real log commits once per flush, as lesson 2 priced.
- **The conditional create on the commit slot** is the whole safety argument. Remove `if_none_match=True` and zombie A would silently overwrite B's fencing manifest in step 2.
- **Orphans are normal.** Zombies and crashes both make them. They cost storage, not correctness.
- **Cleaning is the dangerous part.** In step 4 the cleaner could not tell an orphan from an object whose commit is still in flight, because both are unreferenced. Age is the only signal it has.

> **warn:** Never delete an unreferenced object just because it is unreferenced. A writer may have PUT it and still be about to commit. Delete only objects that are unreferenced *and* older than a grace period longer than any writer's PUT-to-commit gap. SlateDB's collector deletes files older than `min_age` that no active manifest or checkpoint references; the default `min_age` for compacted SSTs is 300 seconds.

Moving to real S3. Each `FakeS3` call maps to one S3 API call: `put` with `if_none_match=True` becomes PutObject with the `If-None-Match: *` header, whose SDK parameter is `IfNoneMatch` in the [PutObject API reference](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html), and a 412 arrives as a client error to catch. The S3 docs add one case the toy lacks: a `409 Conflict` if a DELETE of the same key succeeds while the conditional write is in flight, after which a PutObject may simply be retried. Two costs also change: every `replay` here LISTs all slots, which a real reader avoids by remembering the last slot it read, and every GET and LIST is billed.

**Quiz:** In step 4 the cleaner deleted `data/C-e3-000`, and C's commit still returned success. Why did the commit not fail?
A. Because S3 is eventually consistent for DELETE
B. Because the commit only creates the next manifest slot; nothing checks that the data objects it references still exist
C. Because C had the highest epoch, which overrides the 412
D. Because the cleaner also deleted the manifest slot

*Answer:* B. Because the commit only creates the next manifest slot; nothing checks that the data objects it references still exist. The commit's only condition is that its manifest slot is empty, which it was. It writes a reference without re-checking the data. That is why the grace period must be enforced by the cleaner: by the time a writer commits, it is too late for the writer to notice the deletion, and the reader is the first to find the hole.

**Quiz:** A cleaner in this toy finds two unreferenced objects: `data/A-e1-002` (epoch 1) and `data/C-e3-000` (epoch 3). The newest manifest was written by epoch 3. Which may it delete right away, without waiting out the grace period?
A. Both, since neither is referenced
B. Neither, since only age is a safe signal
C. Only `data/A-e1-002`
D. Only `data/C-e3-000`

*Answer:* C. Only `data/A-e1-002`. Epoch 3 has a committed manifest, so every slot an epoch 1 writer could try is already filled: its commit must hit a 412 and halt, and its object can never become referenced. An epoch 3 object may belong to the live writer mid-commit, as in step 4, so it needs the grace period. SlateDB keeps one simpler rule, age plus references, which also covers compactor outputs.

## Lesson 5: LSM trees on object storage: compaction, compactors and GC

Recall the LSM tree from the B-tree versus LSM course: writes go to an in-memory **memtable**, full memtables are written out as sorted, immutable **SST** files, and **compaction** merges SSTs so reads check fewer files and overwritten or deleted keys are dropped. Immutable sorted files are exactly what object storage wants, which is why SlateDB puts the whole tree in a bucket. This lesson follows SlateDB's design documents, because they spell out what changes when every file is an S3 object: who compacts, what the bottleneck is, and when a file may be deleted.

SlateDB's write path, per its design docs and RFC-0002 (the compaction design):

1. `put` adds the key to an in-memory WAL buffer and to the memtable.
2. A WAL flusher writes the buffer as a **WAL SST** when it is full or a flush interval passes. That PUT is what makes the write durable.
3. When the memtable reaches `l0_sst_size_bytes`, the writer freezes it and writes it as an **L0 SST**, straight from memory, without reading the WAL back from S3.
4. The writer adds the new L0 SSTs to the manifest with a CAS (the conditional write from lesson 3).
5. A **compactor** merges L0 SSTs into **sorted runs** (SRs). Each SR covers the whole key space as an ordered series of SSTs with disjoint key ranges, which keeps each SST's index small enough to page in and out of cache.

A point lookup checks the memtable, the immutable memtables, the L0 SSTs newest first, then the SRs newest first, and stops at the first hit.

**Animation: SlateDB: every file in the bucket, one manifest**
1. A put lands in the writer's memtable and in-memory WAL buffer. Nothing is durable yet: the client waits if it asked for durability.
2. The WAL flusher PUTs the buffer as a WAL SST. Now the write is durable in object storage, and readers can recover it after a crash.
3. The memtable is full, so the writer PUTs it as an L0 SST directly from memory, then lists it in the manifest with a CAS stamped with its writer epoch.
4. A separate compactor reads L0 SSTs and runs, sort-merges them into a new sorted run under fresh names, then swaps the manifest by CAS: new SR in, sources out. It is fenced by its own compactor epoch.
5. The sources are now unreferenced by the latest manifest, but nothing deletes them yet. Only the garbage collector deletes, and only by the rule later in this lesson.

Two processes now change the manifest, so each is fenced separately. The writer bumps `writer_epoch`; on startup the compactor bumps `compactor_epoch` with a CAS. When a compaction's output is fully written, the compactor reads the manifest, exits if the compactor epoch is no longer its own, builds a manifest with the new SR added and the sources removed, and writes it with CAS, re-reading and retrying if the CAS fails. A compaction names its **sources** (consecutive L0 SSTs or SRs) and a **destination** SR, and the RFC requires them to be logically consecutive so the age order of data is preserved.

**Quiz:** RFC-0002's example: `l0: [SST-4, SST-3, SST-2, SST-1]` (newest first) and `compacted: [100, 50, 3, 1, 0]` (sorted runs, newest first). Which compaction is valid?
A. [SST-4, SST-3] to new run 101
B. [100, 50] to run 2
C. [SST-3, SST-1] to new run 101
D. [SST-1, 100] to run 100

*Answer:* D. [SST-1, 100] to run 100. Sources must be consecutive in age order and the destination must sit next to them. SST-1 is the oldest L0 SST and run 100 is the newest run, so they are adjacent, and writing the result back as 100 keeps the order. [SST-4, SST-3] skips the older SST-1 and SST-2; [100, 50] into 2 lands out of place (3 comes right after 50); [SST-3, SST-1] skips SST-2.

What does compaction cost on object storage? RFC-0002 argues that **write amplification** (how many times each ingested byte gets written in total, counting the first write) is not a request-cost problem, because transfers between EC2 (Amazon Elastic Compute Cloud, AWS's virtual machines) and S3 Standard in the same region are free and compaction writes large SSTs. It is a **network bandwidth** problem: every compacted byte is read from S3 and written back over the compactor's network card. If the writer's own L0 flush is the first write, the compactor moves the rest.

$$
B_{\text{in}} = B_{\text{out}} = I \times (W - 1)
$$
*I is the ingest rate, W the write amplification. Simplified model: the compactor reads and rewrites each byte W minus 1 times, and ignores compression and dropped duplicates.*

**Animation: Compactor network needed versus ingest**
1. W = 5. At 20 MB/s of ingest the compactor reads 80 MB/s and writes 80 MB/s, half of an m5d.xlarge's 160 MB/s full-duplex baseline from the RFC's appendix table.
2. At 40 MB/s the compactor needs the whole 160 MB/s baseline. The RFC notes instances can burst (this one to 1,280 MB/s) but only briefly; sustained ingest above this line falls behind.
3. Drag W. Tiered compaction keeps W low, which raises the break-even ingest 160 / (W - 1). Each extra rewrite of the data lowers the ingest one compactor can sustain.

**Predict:** Ingest jumps to 50 MB/s with W = 5 on that compactor, so it needs 200 MB/s each way. What happens to writers over the next minutes?

*Answer:* The compactor falls behind and L0 SSTs pile up. SlateDB applies **back-pressure**: in RFC-0002 the writer pauses new writes when L0 holds more than `l0_max_ssts` (16 in the RFC; current SlateDB defaults to 8) uncompacted SSTs, and compactions into a level wait when that level already has too many runs. So ingest is throttled to what compaction sustains, about 40 MB/s here, instead of read amplification growing without bound. Fixes: a bigger network card, a dedicated compactor node (SlateDB can run it as a separate process), or a lower W.

SlateDB starts with **tiered** compaction: recall from the B-tree versus LSM course that tiered lets several runs pile up per level before merging, so it writes less than leveled compaction but leaves more runs to search and more duplicate space. RFC-0002 accepts that trade on object storage because space is cheap; its main worry is that more runs need a bigger cache to keep reads off S3, which is lesson 7's subject. This is also what WarpStream's background compaction is for: lesson 2 showed that mixed files make one partition's replay touch every file.

**Garbage collection** is the last piece, and it follows lesson 4's rule. A [checkpoint](https://slatedb.io/docs/design/checkpoints/) in SlateDB is a durable entry in the manifest that pins one manifest version, so its SSTs stay readable; readers and clones use them, and the compactor writes a short-lived checkpoint (default lifetime 15 minutes) before publishing a manifest that drops SST references, so in-flight reads can finish. The collector then deletes an SST only if:

1. no active manifest or checkpoint references it, and
2. it is older than `min_age`, because an SST that was just uploaded may not be in a manifest yet.

Simplified: SlateDB's real cutoff for compacted SSTs also stays below the oldest running compaction and the newest L0, and each file type has its own configurable min_age.

**Animation: One garbage-collection pass (min_age 300 s)**
1. Nine SST objects in the bucket. Manifest m5 is the latest; m3 is pinned by checkpoint cp1 for a long-running reader; m4 was superseded by a compaction. S7 was uploaded 40 s ago; S8 is the output of a compaction that crashed.
2. Step 1, references: m5 lists S6 and cp1's manifest m3 lists S0 to S3. Nothing active lists S4 and S5 (only superseded m4 did), S7 or S8.
3. Step 2, age: S7 is unreferenced but only 40 s old. It may be an L0 SST whose manifest commit is still in flight, so it is kept.
4. Delete S4, S5 and S8: unreferenced and older than 300 s. S8 shows why: a crashed compaction leaves garbage only GC can clear.
5. Later cp1 expires and is removed from the manifest. On the next pass S0 to S3 are unreferenced and old, so they go too. A checkpoint holds space for exactly as long as it lives.

> **key:** On object storage an LSM is a set of immutable objects plus one CAS-updated manifest. Writers and compactors each fence through their own epoch, compaction is bounded by network bandwidth rather than request cost, and GC deletes only what no manifest or checkpoint references and what is old enough not to be in flight.

**Quiz:** GC runs with `min_age` 300 s. The latest manifest lists S10 and S11; checkpoint cp2 pins a manifest listing S8 and S9. The bucket also holds S7 (2 hours old, unreferenced) and S12 (30 s old, unreferenced). Which SSTs does this pass delete?
A. S7 only
B. S7 and S12
C. S7, S8 and S9
D. Nothing, while any checkpoint exists

*Answer:* A. S7 only. S8 and S9 are pinned by cp2 and S10, S11 by the latest manifest. S12 is unreferenced but younger than min_age, so it might be an upload whose commit has not landed. Only S7 is both unreferenced and old. A checkpoint pins only the SSTs its own manifest lists, not the whole bucket.

## Lesson 6: Open table formats: Iceberg and Delta Lake commit protocols

The most widely used databases on object storage are not key-value stores but **tables**: thousands of columnar files (usually Parquet; how those files are laid out inside is the subject of the columnar execution course) that engines such as Spark, Trino or Flink read and write together. The old convention, from Apache Hive (an early SQL engine on Hadoop, whose metastore is a database of table and partition names), is that a table *is* a directory: each partition is a subdirectory such as `date=2024-06-01/`, and the table's contents are whatever files a LIST finds there.

[Apache Iceberg's reliability docs](https://iceberg.apache.org/docs/latest/reliability/) list what breaks: tracking partitions in a metastore and files in the file system makes an atomic change across many files impossible; readers rebuild state by listing, which was wrong on eventually consistent stores; and planning a query needs O(n) slow LIST calls for n partitions.

**Animation: Requests to plan one query over 10,000 partitions (model)**
1. Hive-style planning issues at least one LIST per partition directory: 10,000 LISTs, USD 0.05 per query at USD 0.005 per 1,000 LISTs (2026-11-29), and 1,500 s if run one after another at this course's 150 ms model.
2. Iceberg reads a pointer, one metadata file, one manifest list and only the manifests whose partition stats match, say 3: about 6 requests. Simplified: real counts depend on the catalog and the filter.

**Iceberg** replaces the directory with a tree of immutable metadata files. A **catalog** holds one pointer per table, to the current **table metadata file**; that file lists the table's **snapshots** (a snapshot is the complete set of data files at one moment); each snapshot reaches its data files through a manifest list and **manifests**, which record every file with per-column lower and upper bounds. (Not SlateDB's manifest: the commit point here is the catalog pointer.) What each level holds, and how planners use it, is the subject of the course **Lakehouse table formats: Parquet, Iceberg, Delta Lake and Hudi**; here only the commit matters.

Nothing is ever modified in place. A commit writes new files, then **atomically swaps** the catalog pointer from the metadata file it started from to the new one, with a check-and-put. The spec's older scheme, rename to `v<V+1>.metadata.json`, is deprecated because it is unsafe on object stores.

**Animation: An Iceberg append: write a new tree, then swap one pointer**
1. Current state: the catalog points to metadata v10, whose current snapshot reaches every live data file through one manifest list and its manifests.
2. An append writes a new data file and a new manifest for it, then a manifest list for snapshot 11 that reuses manifest A, then metadata v11. All are invisible: nothing points to them yet.
3. Commit: the catalog swaps its pointer from v10 to v11 only if it still points to v10. Readers that loaded v10 keep reading snapshot 10; new readers see 11. One atomic step publishes every file.
4. Snapshot 10 is still described by v10, so a query can read the table as it was (time travel) until the snapshot is expired. Shared files are stored once.

Concurrency is **optimistic**: each writer assumes no one else is committing, builds its new metadata, and tries the swap. If the table moved on, the swap fails and the writer retries on top of the new current state. The retry is cheap on object storage: the data files and the writer's new manifest are already written under fresh names, so it rewrites only the manifest list and the metadata file, never data. Before retrying, the writer checks that the winning commit did not invalidate what it read; those conflict rules are covered in **Lakehouse table formats: Parquet, Iceberg, Delta Lake and Hudi**.

**Animation: Two concurrent appends, one retry**
1. Both writers load metadata v10 and write their data files and manifests under fresh names. All of it is invisible so far.
2. A writes its manifest list and metadata v11, then asks the catalog to swap v10 for v11. The pointer still says v10, so the swap succeeds.
3. B also built a v11 on top of v10. Its swap fails: the pointer no longer says v10. B's data and manifest are not wasted.
4. B reads v11, checks that its assumptions still hold (an append conflicts with nothing), writes a new manifest list with A2 and B2 plus metadata v12, and swaps v11 for v12.

**Delta Lake** reaches the same place with a log. Next to the data files sits `_delta_log/`, holding JSON files named by contiguous version numbers, zero-padded to 20 digits: `00000000000000000000.json`, `...01.json`, and so on. Each file is an atomic set of actions, such as add this file and remove that one. Version v of the table is the result of replaying versions 0 to v.

A write puts new data files under unique names, then commits by creating the next version file **only if it does not exist**. The protocol says writers must never overwrite a log entry. To keep replay short, writers periodically write a Parquet **checkpoint** of the whole state (a summary of the log, not SlateDB's checkpoint from lesson 5, which pins a manifest); how readers use it is covered in **Lakehouse table formats: Parquet, Iceberg, Delta Lake and Hudi**.

```
# Writer A and writer B both read version 10 and race for 11
aws s3api put-object --bucket lake --key sales/_delta_log/00000000000000000011.json \
    --body commit-a.json --if-none-match "*"     # 200 OK: A is version 11
aws s3api put-object --bucket lake --key sales/_delta_log/00000000000000000011.json \
    --body commit-b.json --if-none-match "*"     # 412: B re-reads 11, checks for
                                                 # conflicts, then tries 12
```
*Illustration: S3's conditional create used as Delta's put-if-absent. This is the same move as the manifest slots in lesson 4.*

History matters here. When the Delta paper was written in 2020, S3 had no put-if-absent, so Databricks ran a separate lightweight coordination service to hand out log record IDs, and the open-source connector made writes through one Spark driver get distinct IDs from in-memory state, with a pluggable `LogStore` for other coordination. S3's `If-None-Match` (lesson 3) is the primitive the paper said was missing. Open-source Delta still documents a DynamoDB-backed log store for safe writes to S3 from more than one cluster, so check your version's docs. The paper also states the cost of this design: commits run at the speed of an object-store write, tens to hundreds of milliseconds, which limits a table to several write transactions per second. Streaming jobs live with that by batching many files into each commit, which is lesson 2's dial again.

**Predict:** A long query starts reading an Iceberg table at snapshot 11. Halfway through, another job commits snapshot 12, which removes two files the query has not read yet. Does the query fail, return a mix, or return snapshot 11 exactly?

*Answer:* It returns **snapshot 11 exactly**. The query planned its file list from v11's metadata, and commits never modify or delete files: snapshot 12 is a new tree, and the removed files are merely unreferenced by it. Readers use the snapshot that was current when they loaded the table until they refresh. The files disappear only later, when snapshot 11 is expired and cleanup runs, which is why expiry must outlast your longest query.

What the formats buy, and what they cost on object storage:

- **Snapshot reads without locks**, and serializable writes in a linear history. Old snapshots also give **time travel**.
- **Safe file-level maintenance**: compacting small files is just another commit that removes the inputs and adds the output.
- **Metadata and old files grow** with every commit until history is trimmed (Iceberg snapshot expiry, Delta VACUUM after a retention period), and a data file may be deleted only when no retained snapshot still uses it.
- **Orphans** from failed writers appear exactly as in lesson 4 and need the same age-based cleanup.

Table maintenance in depth is in **Lakehouse table formats: Parquet, Iceberg, Delta Lake and Hudi**.

> **warn:** Shortening retention to save storage can break readers. A file removed by commit 12 is still live in snapshot 11; deleting it while a query or a time-travel read still uses snapshot 11 makes that read fail. Retention must exceed your longest query and any history you promise users.

> **key:** A table on object storage is immutable files plus one atomically advanced commit point: a catalog pointer swapped by check-and-put (Iceberg) or the next log file created if absent (Delta). Write first, commit by CAS, retry optimistically, and delete only what no retained snapshot needs.

**Quiz:** Two Delta writers both read version 10. Writer A appends new files; writer B deletes one file that A did not touch. Both try to create version 11 with put-if-absent. What happens?
A. One wins version 11; the other gets a failure, re-reads 11, finds no conflict with its own change, and commits as 12
B. Both succeed; the later write overwrites the earlier one
C. Both fail and must restart from version 10
D. The table is corrupted until VACUUM runs

*Answer:* A. One wins version 11; the other gets a failure, re-reads 11, finds no conflict with its own change, and commits as 12. Exactly one conditional create of 00000000000000000011.json can succeed. The loser learns that version 11 exists, reads it, and checks whether the winner's actions conflict with its own assumptions. An append and a delete of an unrelated file do not conflict, so it retries as version 12 and reuses its data files. Versions stay contiguous and nothing is overwritten.

**Quiz:** Before S3 had conditional writes, why did several Spark clusters writing one Delta table on S3 need an extra service such as a DynamoDB-backed log store?
A. S3 could not store JSON log files
B. Unconditional PUTs to the next log file are last writer wins, so two clusters could both write version N+1 and one commit would be silently lost
C. LIST was too slow to find the latest version
D. Parquet checkpoints could only be written by DynamoDB

*Answer:* B. Unconditional PUTs to the next log file are last writer wins, so two clusters could both write version N+1 and one commit would be silently lost. Delta commits by creating the next version file only if it does not exist. Without put-if-absent on S3, two writers racing for version N+1 would both get 200 and one overwrites the other. A coordination service (or now S3's If-None-Match) makes exactly one of them win, as with the manifest slots in lesson 4.

## Lesson 7: Keeping object storage off the hot read path

Writes can hide S3 latency behind batching, but a read must answer one specific question now. If every read paid 100 to 200 ms, nobody would use these systems. So every design puts a **cache hierarchy** in front of S3: memory, then local NVMe SSD, then sometimes a caching tier of other nodes, and only on a full miss, object storage. The question is how good the hit rate must be.

$$
\mathbb{E}[t] = h\, t_{\text{hit}} + (1-h)\, t_{\text{miss}}
$$
*h is the cache hit rate. Simplified model for this lesson: a hit costs 1 ms and a miss (one S3 GET) costs 150 ms.*

**Animation: Expected read latency versus cache hit rate**
1. With a 1 ms hit and a 150 ms miss, a 90% hit rate gives 15.9 ms on average. Misses are 10% of reads but contribute 15 of those ms.
2. At 99% the average is 2.49 ms. Going from 90% to 99% cuts latency more than 6 times: the curve is steepest near h = 1.
3. Raise the miss latency to 300 ms (a slow tail GET). The whole line steepens; only a very high hit rate keeps the average low.

LSM trees make this worse. A point lookup may check every sorted run that could hold the key. With 5 runs and the key in the last one, five sequential GETs cost 750 ms in our model. **Bloom filters**, kept in the cache, let the reader skip runs that surely lack the key. At a 1% false-positive rate the expected number of GETs is $1 + 4 \times 0.01 = 1.04$, about 156 ms: one GET for the run that really holds the key, plus the other 4 runs, each of whose filters wrongly says maybe with probability 0.01. And 1.04 x 150 ms is 156 ms. Readers also fetch only the needed blocks with byte-range GETs, which the S3 docs recommend for large objects.

**Animation: One LSM point lookup on S3, 5 sorted runs (model)**
1. Without filters, a key in the oldest run costs a GET per run: 5 x 150 = 750 ms.
2. Cached Bloom filters rule out runs without the key, so on average 1.04 GETs: 156 ms.
3. If the data block is also cached, the lookup never touches S3: about 1 ms in this model. Cache filters and index blocks first; they are small and every read needs them.

Caches work best when the same node sees the same data again. A common way to arrange that is **consistent hashing**: hash both the data and the nodes onto one ring and give each piece of data to the next node around the ring, so adding or removing a node moves only the data next to it instead of reshuffling everything.

> **tip:** Route repeat reads to the node whose cache already holds the data. WarpStream assigns file ranges to Agents with consistent hashing inside each Availability Zone, so each chunk is fetched from S3 about once per zone. turbopuffer routes a namespace's queries (a namespace is one separate index) to the same node; its docs report a cold first vector query at p50 (the median) 874 ms and cached queries at p50 14 ms, and suggest a pre-flight query to warm the cache.

Some misses always remain, so the next question is how to make each GET cheap and fast. Durner, Leis and Neumann measured S3 from EC2 for analytics (VLDB 2023). For small requests the **time to first byte** dominates; for large ones the bandwidth of a single request does, and they observed single-request bandwidth topping out near 95 MiB/s, with a median around 55 to 60 MiB/s. They fit a simple model from their medians: a base latency of about 30 ms plus about 20 ms per MiB transferred.

$$
t(s) \approx 30\ \text{ms} + s \times 20\ \tfrac{\text{ms}}{\text{MiB}}, \qquad \text{requests in flight} = \text{throughput} \times \frac{t(s)}{s}
$$
*s is the request size. The second formula is Little's law: to sustain a throughput you must keep throughput times latency worth of bytes in flight, divided into requests of size s.*

**Animation: Throughput of one GET versus its size (Durner et al. model)**
1. A 64 KiB GET takes about 31 ms, almost all of it waiting for the first byte, so it moves only 2 MiB/s. Small requests waste the connection.
2. At 16 MiB the same model gives 350 ms and 45.7 MiB/s, close to the 50 MiB/s ceiling set by 20 ms per MiB. Beyond that, bigger requests barely help.
3. Drag the base latency. A slower first byte pushes the knee to larger sizes. The paper found 8 to 16 MiB requests cost-throughput optimal for analytics on S3.

Size also sets the bill, because S3 Standard charges per request, not per byte, for reads inside a region (Express One Zone adds a per-GB charge, lesson 10). Reading 1 GiB as 64 KiB ranges is 16,384 GETs, USD 0.0066 at USD 0.0004 per 1,000 (us-east-1, 2026-11-29); as 16 MiB ranges it is 64 GETs, USD 0.000026. And one request is slow, so fast scans need many at once: to fill a 100 Gbit/s link (11,921 MiB/s) with 16 MiB requests of 350 ms, the model needs 11,921 x 0.35 / 16 = about 261 in flight. The paper reports that saturating such an instance takes about 200 to 250 concurrent requests.

The last problem is the **tail**. Durner et al. saw that a typical 16 MiB GET finished in under 600 ms, yet a few percent had not finished by then, and some requests were lost without notice. AWS's guidance for latency-sensitive applications is to track and aggressively retry slow requests on a new connection: for fixed-size requests, identify and retry the slowest 1 percent. Sending a second copy of a slow request and taking whichever answers first is called **hedging**. (Why tails form under load, and hedging's general rules such as the load it adds to busy servers, are covered in the tail latency course.)

```
import random, statistics
random.seed(7)
def one_get():
    t = 350 * random.lognormvariate(0, 0.25)   # typical 16 MiB GET, ms
    if random.random() < 0.03:                  # synthetic: 3% of requests stall
        t += random.uniform(2000, 10000)
    return t
def pct(xs, p): xs = sorted(xs); return xs[int(p / 100 * (len(xs) - 1))]
N = 200_000
plain = [one_get() for _ in range(N)]
hedged, extra = [], 0
for t in plain:
    if t > 600:                                 # not done at 600 ms: send a second GET
        extra += 1
        t = min(t, 600 + one_get())
    hedged.append(t)
for name, xs in (("plain", plain), ("hedged", hedged)):
    print(name, " ".join(f"p{p}={pct(xs, p):.0f}" for p in (50, 95, 99, 99.9)), f"mean={statistics.mean(xs):.0f}")
print(f"extra GETs: {100 * extra / N:.1f}%")
```
*A synthetic latency model, not a measurement: medians follow the Durner model for 16 MiB, plus an assumed 3% of requests that stall for 2 to 10 s. Requests not done at 600 ms get one hedge.*

Real output of that script:

```
plain p50=354 p95=581 p99=7580 p99.9=10088 mean=538
hedged p50=354 p95=581 p99=993 p99.9=1250 mean=383
extra GETs: 4.4%
```

The median does not move, but p99 falls from 7.6 s to under 1 s for 4.4% more GET requests, which at USD 0.0004 per 1,000 (us-east-1, 2026-11-29) is almost free. That matches the paper's conclusion that hedging slow S3 requests adds no significant cost. The threshold matters: in the same script, hedging at the median (354 ms) sends 49.9% extra GETs, 11 times as many as hedging at 600 ms, and cuts p99 only from 993 to 752 ms. Only hedging at time zero, sending every request twice, doubles the bill.

Hybrid designs go one step further and keep object storage off the query path entirely: Neon's compute asks a pageserver for pages and never reads S3 itself. Lesson 8 studies that design next to Amazon Aurora.

**Quiz:** A scan issues fixed-size 16 MiB GETs. Which hedging policy fits AWS's guidance and keeps cost low?
A. Send every GET twice and keep the first answer
B. Never hedge; rely on the SDK's exponential backoff for 503 errors
C. Re-issue only requests still unfinished past a high percentile of normal latency, such as the slowest 1 percent, on a new connection
D. Wait 30 seconds, then re-issue every unfinished request

*Answer:* C. Re-issue only requests still unfinished past a high percentile of normal latency, such as the slowest 1 percent, on a new connection. Duplicating every request doubles GETs and load. Backoff on 503 handles throttling, not a stalled request that never errors. Waiting 30 s leaves the tail in place. AWS suggests retrying the slowest 1 percent of fixed-size requests on a fresh connection, and in the simulation hedging at 600 ms cut p99 from 7.6 s to under 1 s for 4.4% extra GETs.

**Quiz:** A service runs at a 99% cache hit rate. During a deploy, all nodes restart with empty caches. What do users see, and what is the best mitigation?
A. Nothing, S3 is fast enough
B. Writes fail until caches refill
C. A latency spike toward S3 GET latency until caches warm; pre-warm hot data and roll restarts so routing keeps most caches warm
D. Stale reads, because caches were cleared

*Answer:* C. A latency spike toward S3 GET latency until caches warm; pre-warm hot data and roll restarts so routing keeps most caches warm. With h near 0 every read is a miss, so latency jumps from about 2.5 ms toward 150 ms in our model. Data is never stale or lost, since S3 holds it. Rolling restarts and pre-warming the hottest objects keep the hit rate high while nodes come back.

## Lesson 8: Disaggregated OLTP storage: Aurora's log and Neon's branches

S3-native designs make every commit wait for an object-store PUT, which on S3 Standard is far too slow for an OLTP database: a payment or an order needs a commit in milliseconds. The designs in this lesson still separate compute from storage, but put a fast replicated **log service** on the commit path and keep pages, history and backups behind it.

Amazon Aurora's SIGMOD 2017 paper is the classic description of this design. Its argument: once storage is a fleet of networked nodes, the bottleneck is the **network**, and a traditional database floods it. In mirrored MySQL every write becomes a redo log write, a binlog write, a data page write, a double-write of the page to prevent torn pages, and metadata writes, each mirrored across machines. Aurora's answer is that **the log is the database**: the only writes that cross the network are redo log records. No pages are ever written from the database tier; storage nodes apply the log and build pages themselves.

Durability comes from quorums (a quorum system keeps $N$ copies, waits for $W$ of them to acknowledge a write and reads $R$ of them; if $R + W > N$, every read set overlaps the latest write set). Aurora splits a volume into 10 GB **segments**, each copied 6 ways into a **protection group**: two copies in each of three AZs. With $V = 6$ votes, a write quorum $V_w = 4$ and a read quorum $V_r = 3$, the two rules hold: $V_r + V_w > V$ (every read overlaps the latest write) and $V_w > V/2$ (two writes cannot both succeed without overlapping). In normal operation Aurora does not read a quorum: it knows which copies hold each log record and reads one of them. The read quorum matters when it must rebuild that knowledge after a failure. The paper's design point: lose a whole AZ and one more node (AZ+1) without losing data, and lose a whole AZ without losing the ability to write. Small segments keep repair fast: a 10 GB segment can be repaired in 10 seconds on a 10 Gbps link.

**Animation: Aurora: one log record, six copies, quorum 4 of 6**
1. A commit ships only redo log records, to all six copies of the segment's protection group, two per AZ. The first four acks make the write durable; slow copies do not hold up the commit.
2. AZ 3 fails. Four copies remain, which is still a write quorum, so writes continue. This is the paper's goal (b): lose an AZ without losing write availability.
3. AZ 3 plus one more copy fail (AZ+1). Three copies remain: not enough to write (4), enough to read (3), so no data is lost and the read quorum is used to rebuild new copies.
4. Normally, in the background, storage nodes coalesce log records into pages, gossip to fill gaps and stage log and pages to S3 for backups. None of this is on the commit path.

**Predict:** Using the quorum numbers above: AZ 2 is down and one copy in AZ 1 has also failed. Can the primary still commit writes? Can it still recover every committed write?

*Answer:* Three copies are left. Writes need 4 acks, so **writes stop** until the system adds new copies. A read quorum needs 3, and any 3 copies overlap every 4-copy write quorum (3 + 4 > 6), so **every committed write is still recoverable**, and the 3 survivors are enough to rebuild a full write quorum by copying segments. This is exactly the AZ+1 case the paper designs for.

The paper measured the effect with SysBench write-only on a 100 GB data set for 30 minutes, on r3.8xlarge instances, mirrored MySQL across AZs against Aurora with replicas across AZs. Aurora ran **35 times more transactions** (27,378,000 versus 780,000) with **7.7 times fewer I/Os per transaction** on the database node (0.95 versus 7.4), even though it sends every log record six ways.

On each storage node only two steps are in the foreground: receive the record and add it to a queue, then persist it and acknowledge. Sorting records, gossiping with peers to fill gaps, coalescing records into pages, staging log and pages to S3, garbage-collecting old versions and checking CRCs all happen in the background. So in Aurora, S3 holds **backups**, continuously, and is never on the commit path.

**Animation: Mirrored MySQL versus Aurora (SIGMOD 2017, Table 1)**
1. I/Os per transaction on the database node: 7.4 for mirrored MySQL, 0.95 for Aurora. Only redo records leave the database, so far fewer network I/Os per transaction.
2. Transactions completed in the same 30 minutes, in millions: 0.78 versus 27.378, 35 times more. Fewer, smaller writes let Aurora issue them in parallel and tolerate slow nodes.

**Neon** (now also branded Lakebase Postgres) applies the same split to Postgres, but keeps the bulk of the data in object storage. Postgres, with a small patch to its storage layer, runs on a compute node, but instead of flushing WAL to a local disk it streams WAL to several **safekeepers**, small Neon services whose only job is to store WAL durably ([WAL service design](https://github.com/neondatabase/neon/blob/main/docs/walservice.md)). A transaction commits once a majority of safekeepers have stored the record, using a Paxos-based protocol. Paxos, from Leslie Lamport, is a consensus protocol: it lets a group agree on one order of records as long as a majority of members is up, which is why a majority is enough. A **pageserver** consumes the WAL, materializes page versions (it keeps full page images, called base images, and replays later WAL records on top of them) and uploads them to object storage asynchronously. Compute reads RAM, then its local NVMe cache, then asks the pageserver for a page at a given LSN (log sequence number). Compute never reads object storage directly.

**Animation: Neon: object storage behind the pageserver, never in front of a query**
1. Commit: compute streams WAL to three safekeepers. Two acks make a majority, so the transaction commits even though safekeeper 3 is slow. No S3 request is on this path.
2. In the background the pageserver ingests WAL, builds page versions and uploads them to object storage. This is asynchronous: commits never wait for it.
3. Read, cache hit: the page is in RAM or on local NVMe. Memory or microsecond-level latency, no network round trip.
4. Read, cache miss: compute asks the pageserver for the page at an LSN. If needed the pageserver loads a base image from object storage and replays WAL. Only the pageserver ever pays S3 latency.

The **pageserver** is where object storage enters. Its design doc describes the format: incoming WAL is sliced per page and written as immutable **layer files**, each covering a range of keys and either one LSN or a range of LSNs. An **image layer** is a snapshot of all keys in a range at one LSN; a **delta layer** holds the WAL records for a key range over an LSN range. GetPage@LSN finds the newest image at or below the requested LSN and replays the delta records up to it. Layers are uploaded to object storage, which keeps the long-term history, and old layers are removed by garbage collection once no read needs them.

That history is what makes **branching** cheap. Neon's docs define a branch as a copy-on-write clone of the data, from the current state or a past one. In the pageserver a branch is a new **timeline** whose metadata records its parent and the LSN where it starts. Creating one copies no data and puts no load on the parent; writes to the branch are saved as its own deltas, and any page it has not changed is read from the parent's layers at the branch LSN. Branching at a past LSN is how Neon offers point-in-time restore. The **history window** bounds how far back you can go: per the docs, 6 hours by default on the Free plan and 1 day on paid plans.

**Animation: Pageserver layers for one table, branching and GC (LSN axis)**
1. Layers for the `orders` table on main, from Neon's pageserver docs: image layers (full page images at one LSN) and delta layers (WAL records over an LSN range). GetPage@250 loads image 200 and replays delta 200-300 up to 250.
2. Create a child branch at LSN 250. No layer is copied: the child is a new timeline whose metadata says start at 250 on main. Any page the child has not changed is read from main's layers below 250.
3. The child is updated and gets its own layers from 250 on. GetPage@275 on the child reads child delta 250-300, rebuilding the page at 250 from main's image 200 and delta 200-300; main's records after 250 are ignored.
4. GC on main with its tip at 525 and a GC horizon (history kept) of 150 (the docs' toy units): layers wholly older than 375 with newer data can go. Image 100 and delta 100-200 are deleted; image 200 and delta 200-300 stay because the child needs them.

**What a branch costs** (a simplified model, not Neon's billing). Take a 50 GiB database and branch it for a test run.

- At creation: zero bytes copied, just timeline metadata. The branch is ready at once whatever the size.
- While the test writes 2 GiB of changed pages: about 2 GiB of new layers on the child, since only changed pages get new versions.
- The hidden cost: the parent's layers at the branch point stay pinned. As main moves on, GC would normally delete its old layers once they fall outside the history window; layers the child still reads cannot be deleted. A long-lived branch of a busy database holds on to the old version of every page main has since rewritten.

> **key:** Disaggregated OLTP keeps a small, fast, replicated log on the commit path and moves everything else behind it. Aurora replicates redo records to 6 copies with a 4 of 6 quorum and keeps S3 for backups; Neon commits on a safekeeper majority and keeps its page history in object storage, which makes branches and point-in-time reads cheap.

**Quiz:** Aurora writes each log record to 6 copies with a write quorum of 4 and a read quorum of 3. Why can it lose a whole AZ plus one more node and still recover every committed write?
A. Because S3 backups are read synchronously when nodes fail
B. Because the primary keeps every page in memory
C. Because each AZ holds a full copy that is promoted automatically
D. Because 3 copies remain, and any 3 copies must include at least one copy from every 4-copy write quorum (3 + 4 > 6)

*Answer:* D. Because 3 copies remain, and any 3 copies must include at least one copy from every 4-copy write quorum (3 + 4 > 6). Losing an AZ removes 2 copies and the extra failure a third, leaving 3. Every committed write reached 4 of the 6, so at most 2 copies lack it, and any 3 survivors include at least one copy that has it. Writes need 4, so they pause until repair re-creates copies from the read quorum.

**Quiz:** You create a Neon branch of a 500 GiB production database. What does creation cost in data copied, and what grows later?
A. Nothing copied; storage grows with the branch's own writes, and the parent's old layers it depends on are kept from GC while it lives
B. 500 GiB copied up front; nothing grows later
C. Nothing copied and nothing ever grows, because branches are read-only
D. Only the WAL since the last checkpoint is copied

*Answer:* A. Nothing copied; storage grows with the branch's own writes, and the parent's old layers it depends on are kept from GC while it lives. A branch is a new timeline pointing at the parent at an LSN, so creation copies no data and puts no load on the parent. Its writes become its own delta and image layers, and the parent's layers at the branch point stay pinned against garbage collection for as long as the branch exists.

**Quiz:** In Neon, why does a COMMIT not include the latency of an object storage PUT?
A. Postgres batches commits for up to a second
B. Durability comes from a majority of safekeepers storing the WAL; pages reach object storage later, off the commit path
C. The compute node's local NVMe is replicated
D. Object storage writes are done with S3 Express One Zone

*Answer:* B. Durability comes from a majority of safekeepers storing the WAL; pages reach object storage later, off the commit path. Neon defines commit as WAL acknowledged by a quorum of safekeepers. The pageserver materializes pages and uploads them to object storage asynchronously. If a safekeeper dies, the quorum continues; if the pageserver dies, its state is rebuilt from WAL and object storage.

## Lesson 9: Tiered storage versus S3-native: choosing a design

**Tiered storage** is the conservative design. Kafka's KIP-405 keeps brokers, local disks and replication exactly as before, and adds a second, remote tier such as S3 or HDFS (the Hadoop Distributed File System). Recall how replication works there: each partition has a **leader** replica on one broker that takes writes and **follower** replicas on other brokers that copy them; followers that are caught up are the **in-sync replicas**, and with the producer setting acks=all a write is acknowledged once all of them have it. Most Kafka reads are **tail reads** of fresh data served from the OS page cache; older data is read rarely, for backfill or recovery. On disk, each partition's log is split into **segment** files. New records are appended to the one **active** segment; when it reaches a size (`segment.bytes`) or age limit it is closed, or **rolled**, and a new active segment starts. So recent segments stay local and completed segments move to the remote tier.

The mechanism, per KIP-405 and the [Kafka topic configs](https://kafka.apache.org/41/generated/topic_config.html):

- A topic opts in with `remote.storage.enable=true` (brokers need `remote.log.storage.system.enable=true`).
- The partition leader copies **rolled** segments (never the active one) with their indexes (small files that map offsets and timestamps to positions in the segment) to remote storage through a pluggable `RemoteStorageManager`. Segment metadata goes through `RemoteLogMetadataManager`, by default the internal topic `__remote_log_metadata`.
- Two retention limits: `retention.ms` for the whole log (default 7 days) and `local.retention.ms` for local disks (default -2, meaning the same as `retention.ms`).
- A local segment is not deleted until its copy to remote storage has succeeded.
- A fetch for an offset no longer local is served from the remote tier.

**Animation: Segments moving from broker disk to the remote tier**
1. Six segments on the leader's disk. s5 is active (being appended). s0 to s4 are rolled. Nothing is remote yet.
2. The leader copies rolled segments s0 to s4 to the remote tier with their indexes. The active segment s5 is never copied until it rolls.
3. Local retention expires for s0 to s2, which are safely remote, so they are deleted locally. Disk now holds only recent data; tail reads still hit the page cache.
4. A backfill consumer asks for an offset in s1. It is not local, so the broker reads it from the remote tier. Slower, but the same Kafka API and the same topic.

**Worked example.** One partition ingests 5 MiB/s with `retention.ms` of 7 days and replication factor 3 (three copies on three brokers). Seven days is 7 x 86,400 = 604,800 seconds, and dividing MiB by 1,024 gives GiB.

- Without tiering each replica holds 5 x 604,800 / 1,024 = **2,953.1 GiB**, so 8,859.4 GiB across three brokers.
- With `local.retention.ms` at 6 hours (6 x 3,600 = 21,600 seconds) each replica holds 5 x 21,600 / 1,024 = **105.5 GiB** plus the active segment, 28 times less (7 days over 6 hours is 168 / 6 = 28).
- The remote tier stores one logical copy, which S3 Standard spreads over at least 3 AZs itself: 2,953.1 GiB x USD 0.023 per GB-month (us-east-1, 2026-11-29) = about USD 67.92 a month.
- At the default `segment.bytes` of 1 GiB, a segment rolls every 1,024 / 5 = 204.8 s.

**Animation: Local disk per replica for one 5 MiB/s partition**
1. No tiering: every replica keeps all 7 days, 2,953.1 GiB. Replacing a broker means re-copying this much per partition.
2. Tiered: 105.5 GiB per replica plus the active segment. Broker replacement and rebalancing copy 28 times less data.

**S3-native** goes further. WarpStream's docs stress that it is *not* tiered storage: Agents have no local disks, there is no broker-to-broker replication, and a write is acknowledged once it is in S3 and committed to metadata. That removes cross-AZ replication traffic (AWS bills data that crosses between Availability Zones, and a replicated broker sends every byte to followers in other zones), which WarpStream estimates at about USD 0.05 per GB at AWS retail prices (0.053 by the arithmetic that follows), and makes Agents fully stateless. The cost is produce latency of hundreds of milliseconds instead of a few, because every acknowledged byte waits for a PUT.

$$
\underbrace{0.02 \times \tfrac{2}{3}}_{\text{producer to leader}} + \underbrace{0.02 \times 2}_{\text{leader to 2 followers}} \approx 0.053\ \text{USD per GB}
$$
*A cross-AZ GB costs USD 0.01 to send plus 0.01 to receive (AWS price list, 2026-11-29). With 3 replicas in 3 AZs a producer's leader is in another AZ 2/3 of the time, and it sends to 2 followers in other AZs. Consumers without follower fetching add more.*

How to choose:

- **Write latency budget.** Need single-digit milliseconds? Keep a fast replicated log on the commit path (Kafka with tiering, or Neon's safekeepers). Hundreds of milliseconds fine? S3-native is simplest.
- **Where durability comes from.** Tiered and Neon: your own replicated disks first, S3 later. S3-native: S3 alone.
- **What must scale.** Long retention with small hot data favours tiering. Elastic, bursty compute favours stateless nodes over S3.
- **Read pattern.** Tail reads are served from memory in any design; backfills and cold queries pay S3 latency in all of them.

> **key:** Tiered storage moves *old* data to S3 and leaves the write path alone. S3-native moves the *write path itself* to S3, trading commit latency for stateless compute. Hybrids like Neon put a small quorum log in front so commits stay fast while object storage holds the bulk.

**Quiz:** A topic has segment.bytes = 1 GiB, ingest of 5 MiB/s, tiered storage on, and local.retention.ms set to 1 minute. How much data can still be on the leader's local disk?
A. About 300 MiB, one minute of data
B. Zero, everything goes to S3 within a minute
C. At least the active segment, up to 1 GiB, because only rolled segments are copied and deleted
D. The full 7 days, because local retention is ignored

*Answer:* C. At least the active segment, up to 1 GiB, because only rolled segments are copied and deleted. Only rolled segments are copied to the remote tier, and local segments are not deleted until their copy succeeds. The active segment rolls only after 1 GiB (about 205 s at 5 MiB/s), so it always stays local. Retention works per segment, not per byte.

**Quiz:** Which workload is the best fit for S3-native (diskless) rather than tiered Kafka?
A. Log and telemetry pipelines with high throughput, bursty load, and an end-to-end latency budget of about a second
B. Payment authorization needing 5 ms produce latency
C. A small cluster with 1 hour of retention and steady load
D. A compacted topic used as a key-value changelog with sub-millisecond reads

*Answer:* A. Log and telemetry pipelines with high throughput, bursty load, and an end-to-end latency budget of about a second. S3-native systems acknowledge after a PUT and a metadata commit, so produce latency is hundreds of milliseconds, fine for telemetry but not a 5 ms payment path. Their payoff, stateless scaling and no cross-AZ replication, matters most for large, bursty, high-throughput streams. A small steady cluster gains little.

**Quiz:** A team enables tiered storage and expects produce latency to drop because brokers now have less data on disk. What actually happens to produce latency?
A. It drops, since disks are less full
B. It rises to S3 PUT latency
C. It becomes unpredictable because acks wait for remote copies
D. It is essentially unchanged: produce still goes through the leader and in-sync replicas; remote copying happens later, for rolled segments only

*Answer:* D. It is essentially unchanged: produce still goes through the leader and in-sync replicas; remote copying happens later, for rolled segments only. Tiering changes what happens to data after a segment rolls. The produce path, leader append plus replication to in-sync replicas, is the same as without tiering, so latency does not drop or rise because of it. The wins are smaller disks and faster broker replacement and rebalancing.

## Lesson 10: Cloud warehouses on object storage: pruning and the read bill

Analytic warehouses are the other big class of object storage-backed databases, and their problem is the mirror image of a log's: writes are bulk loads, but a query may scan terabytes. The Snowflake paper (SIGMOD 2016) is the canonical design, in three layers:

- **Data storage** in S3. Tables are horizontally partitioned into large, immutable files. Inside each file the values of each column are grouped together and compressed (a layout called PAX), and a header records where each column starts, so a query GETs the header and then byte ranges for just the columns it needs. Snowflake's docs call these files [micro-partitions](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions), each holding 50 to 500 MB of uncompressed data.
- **Virtual warehouses**: clusters of EC2 worker nodes that are pure compute, created, resized and dropped at will, each caching table files on local disk.
- **Cloud services**: the optimizer, transactions and metadata, kept in a transactional key-value store that records which files make up each table version.

**Animation: Snowflake's three layers (SIGMOD 2016)**
1. A query arrives at cloud services, which reads table metadata, including per-file statistics, from its key-value store and plans which files to scan.
2. The plan goes to a virtual warehouse, which fetches file headers and the needed column ranges from S3, unless its local SSD cache already holds them.
3. A second warehouse for another team reads the same tables with no data copied and no interference. Storage and compute scale separately.

Caching follows the read-path lesson (lesson 7). Each worker keeps an LRU cache of table files on local disk, and the optimizer assigns files to workers by **consistent hashing** over file names, so repeat queries over a file land on the node that cached it. The hashing is lazy: when a warehouse is resized, no data is reshuffled, and LRU eviction slowly replaces cache contents. Stragglers are handled by **file stealing**: a worker that finishes early asks peers for files, and the requester downloads a stolen file directly from S3 rather than from the slow peer.

The biggest saving is not reading at all. Instead of indexes, Snowflake uses **min-max pruning** (also called zone maps or small materialized aggregates): for every file it keeps the minimum and maximum of each column, and the optimizer skips files whose range cannot match the predicate. The paper's example: file f1 holds x from 3 to 5, file f2 from 4 to 6; for `WHERE x >= 6` only f2 can match. The metadata is orders of magnitude smaller than the data. Iceberg manifests carry the same per-file bounds, so engines reading open tables prune the same way.

**Animation: One day out of 100: 10,000 files, 3 GETs per file (model)**
1. A table of 10,000 files clustered by date, 100 files per day. A query on one day reads 2 columns: a header GET plus 2 column-range GETs per file. Without pruning: 30,000 GETs, USD 0.012, 156.25 GiB at 8 MiB per column chunk.
2. Each file's date range covers one day, so 9,900 files are skipped: 300 GETs, USD 0.00012, 1.56 GiB. 99% fewer requests and bytes from metadata alone.

**Predict:** Same table, same query, but the data was loaded in random order, so every file holds rows from nearly every day. How many files does min-max pruning skip now?

*Answer:* Almost **none**. Each file's minimum date is near the first day and its maximum near the last, so every range overlaps the one queried day and all 10,000 files, 30,000 GETs, must be read. Pruning only works when the data is **clustered** on the filtered column. That is why warehouses sort or recluster on common filter columns, and why Snowflake's docs track how much micro-partitions overlap.

The read-side bill has three parts in AWS's pricing (us-east-1, read 2026-11-29):

1. **Requests.** USD 0.0004 per 1,000 GETs and USD 0.005 per 1,000 LISTs on S3 Standard. Small or unpruned reads multiply this.
2. **Transfer from S3.** Free from a bucket to any AWS service in the same region, so a warehouse in the bucket's region pays nothing per byte read.
3. **Cross-AZ transfer between your own machines.** USD 0.01 per GB in [AWS's data transfer price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/us-east-1/index.json), charged on each side, when bytes move between instances in different AZs: workers of one cluster exchanging data during a join, a cache tier in another zone, replicas. This is why Snowflake keeps each virtual warehouse inside one AZ: the paper cites much higher network throughput within an AZ, and the same choice avoids per-GB transfer charges.

Lesson 1 introduced **S3 Express One Zone**: a directory bucket in one AZ with single-digit millisecond access, appends and 99.95% availability. For a warehouse what matters is its price shape (us-east-1, 2026-11-29). GETs are cheaper, USD 0.00003 per 1,000 against 0.0004, but every GB retrieved costs USD 0.0006 and every GB uploaded 0.0032, which S3 Standard does not charge inside a region, and storage costs USD 0.11 per GB-month against 0.023. Its data sits in one zone, not across at least 3 AZs like S3 Standard, so a zone-wide failure reaches it. It suits hot, small, latency-bound data such as caches, staging and logs, not the only copy of a warehouse.

**Animation: Read bill per query (us-east-1 prices, 2026-11-29)**
1. 30,000 GETs at USD 0.0004 per 1,000 cost USD 0.012 per query. At a million such queries a month that is USD 12,000 in GETs alone.
2. Pruning to 300 GETs makes it USD 0.00012. Pruning is the first lever on the read bill, before any storage-class choice.
3. Zoomed in on the pruned query. On Express its 300 GETs cost only USD 0.000009, 13 times less than on Standard. Judged by request prices alone, Express wins.
4. Add retrieval: 1.56 GiB at USD 0.0006 per GB is about USD 0.00094, so the Express query costs about USD 0.00095, 8 times the Standard one, and Express storage costs 4.8 times more. Request prices alone do not decide it.

Streaming is moving the same way. KIP-1150, **Diskless Topics**, has been accepted in Apache Kafka: topics whose data is written through to object storage, with local disks used for caching instead of durable storage. Its motivation is lesson 9's: tiered storage does not remove replication and durable storage of active segments, which the KIP calls the most substantial infrastructure cost for Kafka operators on hyperscalers, and it quotes AWS inter-zone traffic at USD 0.02 per GiB, the same USD 0.01 each way that lesson 9 used from the 2026-11-29 price list. The implementation is split into follow-up KIPs: KIP-1163, Diskless Core, and KIP-1164, Diskless Coordinator, which manages batch metadata much as WarpStream's metadata store does in lesson 3.

> **key:** Warehouses on object storage win by not reading: immutable columnar files with per-file min-max stats let the planner skip most GETs, local SSD caches with consistent hashing absorb repeats, and compute stays in one AZ because S3 reads in-region are free while cross-AZ bytes are not.

**Quiz:** Using the model above (10,000 files clustered by date, 100 per day, header GET plus one GET per column), a query covers 2 days and reads 4 columns. How many GETs, and what is the request bill on S3 Standard?
A. 300 GETs, USD 0.00012
B. 1,000 GETs, USD 0.0004
C. 50,000 GETs, USD 0.02
D. 1,000 GETs, USD 0.005

*Answer:* B. 1,000 GETs, USD 0.0004. Pruning keeps 2 x 100 = 200 files. Each needs 1 header GET plus 4 column GETs, 5 in all, so 1,000 GETs, and 1,000 x USD 0.0004 per 1,000 = USD 0.0004. USD 0.005 per 1,000 is the PUT and LIST price, not GET. Without pruning it would be 50,000 GETs.

**Quiz:** A team runs a warehouse's worker nodes across three AZs for resilience, reading from an S3 Standard bucket in the same region. Where do per-GB transfer charges appear?
A. On every byte read from S3, since the bucket spans three AZs
B. Nowhere; all traffic inside a region is free
C. On data the workers exchange with each other across AZs, such as join shuffles, at USD 0.01 per GB on each side
D. Only when results are returned to clients in the same region

*Answer:* C. On data the workers exchange with each other across AZs, such as join shuffles, at USD 0.01 per GB on each side. S3 to EC2 in the same region is free, whichever AZ the instance is in. Instance-to-instance traffic between AZs is billed at USD 0.01 per GB in and out. A distributed join that shuffles data across zones pays that on every shuffled byte, which is why Snowflake keeps a warehouse inside one AZ.

## Sources

- [Amazon S3: Best practices design patterns for performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- [Amazon S3: Performance design patterns (timeouts, retries, byte ranges)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance-design-patterns.html)
- [Amazon S3 User Guide: data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon S3: Preventing overwrites with conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- [Amazon S3 pricing (read 2026-11-29)](https://aws.amazon.com/s3/pricing/)
- [Amazon S3 Express One Zone](https://docs.aws.amazon.com/AmazonS3/latest/userguide/directory-bucket-high-performance.html)
- [WarpStream docs: Architecture](https://docs.warpstream.com/warpstream/overview/architecture)
- [WarpStream docs: Write path](https://docs.warpstream.com/warpstream/overview/architecture/write-path)
- [WarpStream blog: Kafka is dead, long live Kafka (inter-zone cost)](https://www.warpstream.com/blog/kafka-is-dead-long-live-kafka)
- [KIP-405: Kafka Tiered Storage](https://cwiki.apache.org/confluence/display/KAFKA/KIP-405%3A+Kafka+Tiered+Storage)
- [KIP-1150: Diskless Topics](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1150%3A+Diskless+Topics)
- [SlateDB RFC-0001: Manifest design and writer fencing](https://slatedb.io/rfcs/0001-manifest/)
- [SlateDB RFC-0002: Compaction](https://slatedb.io/rfcs/0002-compaction/)
- [SlateDB docs: Garbage collection](https://slatedb.io/docs/design/gc/)
- [Apache Iceberg table spec](https://iceberg.apache.org/spec/)
- [Delta Lake transaction log protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md)
- [Armbrust et al., Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores (VLDB 2020)](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf)
- [Verbitski et al., Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases (SIGMOD 2017)](https://www.amazon.science/publications/amazon-aurora-design-considerations-for-high-throughput-cloud-native-relational-databases)
- [Neon docs: Architecture overview](https://neon.com/docs/introduction/architecture-overview)
- [Neon docs: Branching](https://neon.com/docs/introduction/branching)
- [Neon source: Pageserver storage (layers, branches, GC)](https://github.com/neondatabase/neon/blob/main/docs/pageserver-storage.md)
- [Dageville et al., The Snowflake Elastic Data Warehouse (SIGMOD 2016)](https://info.snowflake.net/rs/252-RFO-227/images/Snowflake_SIGMOD.pdf)
- [Durner, Leis, Neumann: Exploiting Cloud Object Storage for High-Performance Analytics (VLDB 2023)](https://www.vldb.org/pvldb/vol16/p2769-durner.pdf)
- [turbopuffer docs: Architecture](https://turbopuffer.com/docs/architecture)
