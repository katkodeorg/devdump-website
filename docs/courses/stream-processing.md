# Stream processing: logs, Kafka, Flink and exactly-once

How an append-only log like Kafka stores and replays events. How Flink, Kafka Streams and streaming SQL compute correct windowed results: watermarks, triggers, checkpoints, exactly-once.

Storage, I/O and distributed · Advanced · 18 lessons · about 235 minutes · https://devdump.katkode.com/courses/stream-processing

Why it matters: Event logs and stream processors move most real-time data; windows, watermarks and exactly-once decide correctness.

Prerequisites: [Replication and quorums: N, R, W and what they really buy you](https://devdump.katkode.com/courses/replication-quorums.md)

## What you will learn

- Explain how Kafka stores a partition as segments with sparse indexes, and why retention and compaction work per segment
- Predict the partition for a key, and what happens to per-key order when the partition count changes
- Explain how idempotent producers, consumer offsets and rebalancing give at-most-once or at-least-once delivery
- Compute watermarks across partitions, and pick triggers and accumulation modes that match the sink
- Trace a checkpoint barrier through a job, with alignment, backpressure and unaligned checkpoints
- Explain Kafka transactions (coordinator, markers, last stable offset, zombie fencing) and Flink two-phase commit sinks
- Choose between transactional and idempotent sinks, and size the state of windowed and interval joins
- Explain Flink SQL changelogs (+I, -U, +U, -D) and join state, and how Kafka Streams runs tasks, standbys and restores

## Lesson 1: Why an append-only log sits between your services

Picture a small online shop. Every time a customer pays, the order service learns "order o1 was placed". Three other programs need that fact. One sends the receipt email, one tells the warehouse to pack, and one updates the sales dashboard.

The obvious design is for the order service to call all three. Then a slow warehouse API slows down checkout, and a crashed email service loses receipts. Also, every new consumer means a change to the order service. A classic message queue helps a little. But the queue deletes a message after a reader consumes it. So a reader added later cannot see the message again, and neither can the same reader after a bug fix.

A **log** solves the problem in a different way. A log is an append-only, ordered sequence of records. Writers only add records at the end. Each record gets the next **offset**, a sequence number (0, 1, 2, ...).

Reading a record does not remove it. Each reader only remembers its own position: "I have handled everything before offset 4."

That one change gives three properties at once:

- Readers are independent. A slow reader falls behind and does not slow the others.
- Readers can arrive late. A brand-new service can start at offset 0 and replay history.
- A reader with a bug can rewind and redo its work. Kafka's design docs list exactly this rewind as "an essential feature for many consumers".

**Animation: One log, three readers at their own offsets**
1. The order service appends four records. Each gets the next offset: o1 is at offset 0, o4 at offset 3. Nothing has been read yet, and nothing will be deleted by reading.
2. The email service is caught up: its next offset is 4. The dashboard is slower and has only handled offsets 0 and 1, so its next offset is 2. Neither affects the other.
3. Two more orders arrive. A new fraud checker deploys today and starts at offset 0: it replays all six orders, then keeps up with new ones.
4. Retention, not reading, removes old data. Here a time limit has passed for the oldest records, so offsets 0 and 1 are gone. A reader still needing them would have to reset to the oldest offset that remains.

**Apache Kafka** is the most widely used implementation of the log idea. The rest of the course uses its vocabulary:

- A **topic** is a named log, such as `orders`. Kafka splits a topic into **partitions**. Each partition is an independent log with its own offsets (lesson 2 opens one).
- **Brokers** are the Kafka servers that store partitions. Kafka copies each partition to several brokers.
- **Producers** append records. **Consumers** read records: they ask a broker for "records starting at offset N". Kafka chose this pull model so that a consumer "simply falls behind and catches up when it can". In a push model, the broker could flood the consumer.
- Records stay until a **retention** limit removes them. By default, the limit is 7 days (`retention.ms` = 604800000).

You have seen this shape before. In the *Replication and quorums* course, a database leader ships its write-ahead log to followers. The followers replay the log to build the same state. Kafka's docs call a partition "a replicated log" for the same reason.

A log replayed in order builds the same result every time. So one log can feed a search index, a cache, a warehouse table and a fraud model. Each of these is a different *view* derived from one history.

**Stream processing** is the work of programs that read logs continuously and write results as they go. Examples are counts per minute, joins of orders with payments, and alerts. The Dataflow paper (Akidau et al., 2015) prefers the word **unbounded** for such data. Unbounded data never ends, so you can never wait for "all of it" before you compute.

The course has three parts:

1. Lessons 2 to 6 open up Kafka: storage, partitioning, producers, consumers, compaction.
2. Lessons 7 to 12 build a stream processor, with Apache Flink as the example: event time, watermarks, triggers, state, checkpoints, backpressure.
3. Lessons 13 to 18 put exactly-once together. They also cover joins, Kafka Streams as an engine and streaming SQL, and build a crash-and-replay simulator.

The *Streaming sensor pipelines* course applies these ideas to IoT data (MQTT, silent devices, resampling). It points back here for the general machinery.

> **key:** A log separates writing from reading. Writers append once. Every reader keeps a single number, its offset. A reader can fall behind, catch up, or rewind, and no other reader notices.

> **warn:** Misconception: "Kafka is a queue, so a message is gone once someone reads it." In fact, reading never deletes a record. Retention (time or size) or compaction (lesson 6) removes data, and neither depends on who has read it.

**Quiz:** A bug in the dashboard service double-counted yesterday's revenue. The `orders` topic keeps 7 days of data. What is the cleanest fix?
A. Ask the order service to resend yesterday's orders
B. Restore the dashboard database from a backup from before yesterday
C. Fix the bug, reset the dashboard's offset to the first record of yesterday, and recompute
D. Do nothing, because the dashboard already consumed the records

*Answer:* C. Fix the bug, reset the dashboard's offset to the first record of yesterday, and recompute. The records are still in the log, because reading does not delete them. After you fix the bug, rewind the dashboard's position and replay. A resend from the producer would create duplicate records for every other reader. A backup loses everything since the time of the backup.

**Quiz:** Why can Kafka store a consumer's progress in a partition as a single integer? Why does Kafka not track an acknowledgment for every message?
A. Because Kafka deletes each message after the consumer acknowledges it
B. Because one consumer of a group reads a partition in order, so 'next offset N' means everything before N is done
C. Because offsets are timestamps, so one number covers a time range
D. Because brokers push messages and know what they sent

*Answer:* B. Because one consumer of a group reads a partition in order, so 'next offset N' means everything before N is done. Kafka's design docs make this point. Exactly one consumer in a group reads each partition, in order. So the position is "just a single integer, the offset of the next message to consume". Progress tracking is cheap as a result, and rewinding is trivial.

## Lesson 2: Inside a partition: segments, sparse indexes and retention

On a broker's disk, partition 0 of topic `orders` is only a directory, `orders-0`. Inside are **segment** files. Each segment holds a contiguous run of records. Kafka names each segment after the first offset it contains, zero-padded to 20 digits: `00000000000000000000.log`, then `00000000000000004000.log`, and so on. Next to each `.log` file sit two small indexes:

- `.index` maps an offset to a file position.
- `.timeindex` maps a timestamp to an offset.

Only the newest segment, the **active segment**, receives writes, always at its end. Kafka **rolls** the active segment: it closes the segment and starts a new one. A roll happens when the segment reaches `segment.bytes` (default 1 GiB) or after it has been open for `segment.ms` (default 7 days).

Why files and appends? Kafka's design docs argue from disk physics, with figures from older hardware. Their example array has six 7200 rpm SATA drives. On that array, linear writes ran at about 600 MB/s, but random writes ran at about 100 kB/s.

A structure that only appends turns every write into a linear one. It also turns every consumer read of recent data into a linear read. Kafka also relies on the operating system's page cache instead of its own in-memory cache. So the broker usually serves a caught-up consumer from memory.

Records travel in **batches**. The producer, broker and consumer share one binary format, so the broker can send stored bytes to a consumer without a conversion. On Linux, the broker uses `sendfile` to copy from the page cache to the socket without a pass through user space. (The *Zero-copy I/O* course covers this call.) The docs note that Kafka does not use `sendfile` when TLS is on.

**Animation: A partition is a directory of segments**
1. Three segments. The first two are closed and never change again. All new records go to the end of the active segment, which starts at offset 8000.
2. Each segment has its own small index files, filled as records are appended. They map offsets and timestamps to byte positions inside that segment's .log file.
3. The active segment hits segment.bytes or segment.ms, so it is rolled: it becomes read-only and a new active segment starts at the next offset. Toy numbers; real segments default to 1 GiB.
4. Retention deletes whole closed segments, oldest first. Segment 0 is past retention, so its files are removed in one step. No record inside a segment is ever rewritten for retention.

A consumer asks for offset 8075. The broker finds the record in three steps.

1. **Pick the segment.** The broker keeps the segments' base offsets in memory and does a binary search over them. Offset 8075 falls in the segment that starts at 8000.
2. **Consult the offset index.** The index is **sparse**: Kafka indexes only about one batch per `index.interval.bytes` (default 4096 bytes), not every record. Each 8-byte entry holds two 4-byte fields: an offset *relative* to the segment's base (8069 becomes 69) and a byte position in the `.log` file. The source ([`LogSegment.append`](https://github.com/apache/kafka/blob/trunk/storage/src/main/java/org/apache/kafka/storage/internals/log/LogSegment.java)) adds an entry when more than 4096 bytes were written since the last entry. Each entry stores the last offset and the starting position of a batch. A binary search finds the largest entry at or below 8075.
3. **Scan forward** through batches from that position, until the batch that contains 8075.

**Animation: Finding offset 8075 with a sparse index (toy segment)**
1. A toy segment: batches of 10 records, 1,500 bytes each. Batch 3 holds offsets 8030 to 8039 and starts at byte 4500.
2. Index entries are added when more than 4,096 bytes were written since the last entry: before batches 3, 6 and 9. The index holds (8039, 4500), (8069, 9000), (8099, 13500), one per 4,500 bytes.
3. Lookup 8075: binary search in the index finds the largest entry not above 8075, which is (8069, 9000). Reading starts at byte 9000 instead of byte 0.
4. The broker scans: batch 6 (8060 to 8069) is too early, batch 7 (8070 to 8079) contains 8075. Two batch headers read, no full-file search.

**Predict:** How large is the offset index of one full 1 GiB segment with the default settings?

*Answer:* The index has about one entry per 4,096 bytes: 1 GiB / 4,096 = 262,144 entries. At 8 bytes each, that is **2 MiB**. The time index has 12-byte entries (8-byte timestamp, 4-byte relative offset), so at most 3 MiB.

In practice the time index is smaller, because Kafka adds a time entry only when the timestamp grows. Both indexes are well under 1% of the data. Kafka preallocates index files (`segment.index.bytes`, default 10 MiB) and memory-maps them, so lookups are binary searches in memory.

**Retention** also works per segment. With the default `cleanup.policy=delete`, Kafka's docs describe two rules:

- Time: a segment becomes eligible for deletion when its *largest* record timestamp is older than `retention.ms`.
- Size: `retention.bytes` (default -1, meaning no limit) caps the partition's size. Kafka deletes the oldest segments to stay under the cap.

Kafka does not delete the active segment while it still receives data.

So retention is a minimum, not an exact age. **Tiered storage** (`remote.storage.enable`) also copies closed segments to object storage. Then `local.retention.ms` bounds the copy on broker disks, and `retention.ms` bounds the total.

**Predict:** A low-traffic topic gets one record per hour. `retention.ms` and `segment.ms` are both 7 days. About how old can a record be when Kafka finally deletes it?

*Answer:* About **14 days**. The active segment collects records for up to 7 days before `segment.ms` rolls it. Kafka then deletes the segment only when its *newest* record is older than 7 days. So the first record in that segment waits up to 7 days for the roll. Then it waits another 7 days for the newest record to age out.

Do you need to delete data sooner, for privacy for example? Lower `segment.ms`, or use a compacted topic with tombstones (lesson 6).

Durability works differently from a database. Kafka writes into the page cache and does not `fsync` each write by default. Its docs say that an fsync on every write "can reduce performance by two to three orders of magnitude". So Kafka relies on replication instead. A committed record is on every in-sync replica. (The *Replication and quorums* course covers ISR, `acks=all` and `min.insync.replicas`.)

After a crash, a broker checks the records at the end of its log with their CRC. It truncates the log at the first invalid record. Each record batch carries a header ([message format docs](https://kafka.apache.org/44/implementation/message-format/)). The header holds the base offset, a CRC-32C checksum, and producer fields (producer id, epoch, base sequence). Lesson 4 uses the producer fields.

> **key:** A partition is a list of append-only segment files. Appends are sequential. A lookup is a segment search, then a sparse index search, then a short scan. Retention deletes whole segments, based on their newest timestamp.

**Quiz:** In the toy segment, a consumer asks for offset 8005. That offset is before the first index entry (8039). Where does the scan start?
A. At byte 0, the start of the segment
B. At byte 4500, the first index entry
C. At the end of the previous segment
D. The broker returns an error

*Answer:* A. At byte 0, the start of the segment. No index entry is at or below the target. So the lookup falls back to the segment's base offset and position 0. Batch 0 (8000 to 8009) contains 8005, so the scan stops at once.

**Quiz:** Why does Kafka delete data a whole segment at a time? Why does it not remove individual expired records?
A. Deleting a closed segment is a file removal, with no rewriting of data and no random writes
B. Records inside a segment have no timestamps
C. Consumers lock individual records while reading them
D. Segments are always exactly one hour of data

*Answer:* A. Deleting a closed segment is a file removal, with no rewriting of data and no random writes. Closed segments are immutable, so a segment delete only unlinks files. That operation is cheap and suits sequential disk access. A removal of single records would mean a rewrite of files. The cost is granularity: data lives a little past retention.ms, until its whole segment qualifies.

## Lesson 3: Keys, partitions and the only ordering you get

Customer user-1 clicks "add to cart" and then "checkout". Kafka orders records **only within a partition**. There is no order across partitions. So if those two events land in different partitions, a consumer that reads both partitions may see the checkout first.

So the producer chooses the partition with intent. It gives both events the same **key**, here the customer id. Kafka sends every record with that key to the same partition. One partition gives one order, per customer.

The default rule comes from Kafka's producer docs and source (`BuiltInPartitioner`):

1. If the record names a partition explicitly, use that partition.
2. Else, if the record has a key, hash the key's bytes with **murmur2** (a fast non-cryptographic hash). Clear the sign bit. Take the remainder modulo the number of partitions.
3. Else (no key), use a **sticky** partition. Keep sending to one partition until about `batch.size` bytes have gone to it, then switch. KIP-480 introduced this sticky behavior because it fills batches faster than round-robin. (A KIP, Kafka Improvement Proposal, is the design document behind each Kafka change.) Since KIP-794, the switch also favors faster brokers by default (`partitioner.adaptive.partitioning.enable` = true).

Here is rule 2, ported from Kafka's Java source to Python. The port reproduces Kafka's own unit-test hash values.

```
# Kafka's default key partitioner, ported from Utils.murmur2
M, MASK = 0x5bd1e995, 0xffffffff

def murmur2(data):
    h = (0x9747b28c ^ len(data)) & MASK
    n4 = len(data) // 4
    for i in range(n4):
        k = int.from_bytes(data[4*i:4*i+4], "little")
        k = (k * M) & MASK
        k ^= k >> 24
        k = (k * M) & MASK
        h = ((h * M) & MASK) ^ k
    tail = data[4*n4:]
    if len(tail) == 3: h ^= tail[2] << 16
    if len(tail) >= 2: h ^= tail[1] << 8
    if len(tail) >= 1: h = ((h ^ tail[0]) * M) & MASK
    h ^= h >> 13
    h = (h * M) & MASK
    return h ^ (h >> 15)

def partition(key, n):            # toPositive(murmur2(key)) % n
    return (murmur2(key.encode()) & 0x7fffffff) % n

for k in ["user-1", "user-2", "user-3", "user-4"]:
    print(k, "6 partitions:", partition(k, 6), " 8 partitions:", partition(k, 8))

keys = ["user-%d" % i for i in range(100000)]
for n in (8, 12):
    moved = sum(partition(k, 6) != partition(k, n) for k in keys)
    print("6 to", n, "partitions: %.1f%% of keys move" % (100 * moved / len(keys)))
```
*Output:
user-1 6 partitions: 2  8 partitions: 4
user-2 6 partitions: 2  8 partitions: 0
user-3 6 partitions: 5  8 partitions: 3
user-4 6 partitions: 1  8 partitions: 7
6 to 8 partitions: 75.1% of keys move
6 to 12 partitions: 50.1% of keys move*

**Animation: Where four keys land with 6 and with 8 partitions**
1. With 6 partitions (indexes 0 to 5), user-1 and user-2 both hash to partition 2, user-3 to 5, user-4 to 1. The values come from the murmur2 port above. Cells 6 and 7 do not exist yet.
2. Someone adds two partitions. The modulus changes from 6 to 8, so the same hashes now give user-1 partition 4, user-2 0, user-3 3, user-4 7. All four keys moved.
3. Old records for user-1 stay in partition 2; new ones go to 4. A consumer that reads partition 4 first sees user-1's new events before the old unread ones. Order per key is broken across the change.

Why 75% and 50%? A key stays in its partition only if its hash gives the same remainder for both counts. From 6 to 8 partitions, that happens for one hash in four, so three quarters of keys move. From 6 to 12, a hash's remainder mod 12 is either the same as mod 6 or 6 more. So half of the keys move.

Kafka's operations docs warn about exactly this case. After you add partitions, "messages with the same key may be routed to different partitions". Kafka does not move existing data. Kafka also cannot reduce a topic's partition count.

The practical rule: choose the partition count up front, with room to grow, because the partition count caps how many consumers in a group can work in parallel (lesson 5). Must you change the count on a keyed topic? A common approach is to create a new topic and migrate readers deliberately.

**Animation: Share of traffic per partition (100,000 keys, 6 partitions)**
1. 100,000 distinct keys, equal traffic each: murmur2 spreads them almost evenly, between 16.5% and 16.8% per partition (computed with the port above).
2. Now one key, user-1, carries 30% of all traffic. Every one of its records must go to partition 2, which jumps to 41.6% while the rest sit near 11.7%. More partitions cannot help a single hot key.

A **hot key** is the limit of key-based partitioning. One key's records must stay in one partition to stay ordered. So that partition's broker and its consumer carry the load alone. The usual escape is to split the key (for example `user-1#0` to `user-1#3`) and merge results downstream. This split gives up per-key order for that key. The *Consistent hashing and hot-key mitigation* course covers detection and splitting strategies.

> **warn:** "Kafka guarantees ordering" is true only per partition. For records with the same key, it is true only if the partition count never changes. Producer retries can also reorder records unless idempotence is on. Lesson 4 explains idempotence.

**Quiz:** A live topic keyed by account id goes from 6 to 12 partitions. Consumers process events per account in order. What happens?
A. Nothing changes, because Kafka moves existing records to their new partitions
B. About half of the accounts start to write to a new partition, so a consumer may see an account's new events before its older unread ones
C. Every account moves, because all hashes change
D. Kafka rejects the change for keyed topics

*Answer:* B. About half of the accounts start to write to a new partition, so a consumer may see an account's new events before its older unread ones. The hash of each key stays the same. Only the modulus changes. From 6 to 12, half of the keys get a new partition. Existing records stay where they were. So for those keys, the old and new events sit in different partitions, with no order between them.

**Quiz:** A producer sends records with no key to a 6-partition topic, with default settings. How does the producer spread them?
A. One record per partition in strict rotation
B. All records go to partition 0
C. Records stick to one partition until about batch.size bytes go there, then the producer switches and favors faster brokers
D. By a hash of the record value

*Answer:* C. Records stick to one partition until about batch.size bytes go there, then the producer switches and favors faster brokers. Keyless records use the built-in sticky partitioner. It fills a batch for one partition, then moves on. Over time the spread is even. Each request also carries fuller batches than strict round-robin would give.

## Lesson 4: Producing safely: batching, acks and idempotent retries

An application calls `send(record)`, but the Kafka producer does not send that record over the network right away. The producer appends the record to an in-memory **batch** for the record's partition and returns. A background thread sends a batch in one of two cases:

- The batch is full (`batch.size`, default 16,384 bytes).
- The batch has waited `linger.ms` (default 5 ms since Kafka 4.0, previously 0).

Batches for several partitions on the same broker share one request. When compression is on, it applies to whole batches.

Batching is the main lever for throughput. One request carries many records, and the broker appends them in one operation. The producer docs compare `linger.ms` to Nagle's algorithm in TCP: a small delay in exchange for fewer, larger sends.

**Animation: Batching with linger.ms = 5 (one partition, simplified)**
1. Records arrive at 0, 1 and 3 ms. The first one opens a batch for partition 0, and the 5 ms linger timer starts.
2. At 5 ms the timer expires: one request carries r1, r2 and r3. Without lingering, r1 would likely have gone alone, followed by more small requests.
3. Under load, a burst fills batch 2 to batch.size at 9.5 ms, so it is sent at once without waiting for the timer. Linger only bounds the wait; a full batch never waits.

Each request also says how much durability to wait for. This is the **acks** setting. The *Replication and quorums* course covered the replication side. The producer's view is:

- `acks=0`: do not wait at all. The producer cannot even retry, because it never learns of failures.
- `acks=1`: wait until the partition leader has written the record. If the leader fails before followers copy the record, the record is lost.
- `acks=all` (the default): wait until every replica currently in the **ISR** (in-sync replica set) has the record. With `min.insync.replicas` set on the topic, the write fails and does not succeed on too few copies.

Whatever `acks` you choose, consumers see only records that are fully committed to the ISR.

Networks lose replies, so the producer **retries**. It resends a failed batch until the batch succeeds or `delivery.timeout.ms` (default 120,000 ms, two minutes) expires. Retries cause two problems.

1. **Duplicates.** Suppose the broker wrote the batch but the reply got lost. Then the retry writes the batch again.
2. **Reordering.** The producer allows up to `max.in.flight.requests.per.connection` (default 5) unacknowledged requests. Suppose batch A fails while a later batch B succeeds. Then a plain retry puts A after B.

The **idempotent producer** (Kafka 0.11, KIP-98) fixes both problems inside Kafka. The broker gives each producer a **producer id**. For every partition, the producer numbers its records with a **sequence number** that starts at 0. Each batch header carries the sequence number.

KIP-98 describes the broker rule. The broker accepts a batch only if its sequence number is exactly one greater than the last one stored for that producer and partition. A lower number is a duplicate, and the broker does not append it again. A gap means data loss, so the broker rejects the batch.

**Animation: A lost acknowledgment, without and with idempotence**
1. The producer (id 7) sends a batch with sequence numbers 0 to 4. The leader appends it at offsets 100 to 104 and records 'producer 7, last sequence 4'.
2. The acknowledgment is lost on the way back. The producer cannot tell 'write failed' from 'reply lost', so it must retry.
3. Without idempotence the leader cannot recognize the retry and appends the same five records again at 105 to 109: a duplicate every reader will see.
4. With idempotence the retry carries pid 7, seq 0 to 4. The leader has already stored sequence 4 for this producer, so it does not append again and replies with success.

**Predict:** Idempotence is off, retries are on, and up to 5 requests are in flight. Batch A (records 1 to 5) times out. Batch B (records 6 to 10) succeeds. Then the producer retries A, and A succeeds. What order does the log hold? What changes with idempotence on?

*Answer:* Without idempotence: **6 to 10, then 1 to 5**. The retry lands after B.

With idempotence, B's first sequence number does not follow the last one the broker stored. So the broker rejects B until A is in place, and the producer resends in order. The producer docs state two facts. With idempotence, ordering holds for any allowed in-flight value. The limit is 5 because the broker keeps state for at most 5 batches per producer.

In the Java client, idempotence is on by default since Kafka 3.0. Clients based on librdkafka still default to off, so set idempotence explicitly there. The docs contain a catch: "If conflicting configurations are set and idempotence is not explicitly enabled, idempotence is disabled." Idempotence requires `acks=all`, retries above 0 and at most 5 in-flight requests. So a config that only says `acks=1` quietly turns idempotence off.

The scope of idempotence is narrow on purpose. Deduplication is per producer id, and a restarted producer gets a new producer id. So idempotence does not remove duplicates across application restarts. It also does not remove a second `send()` that your own code makes for the same event. Lesson 13 adds `transactional.id`, which survives restarts.

> **key:** Batching buys throughput with a few milliseconds of delay. The acks setting decides when a write counts as safe. Idempotence turns the producer's own retries into exactly-once writes into one partition. It uses a producer id and per-partition sequence numbers.

> **warn:** The idempotent producer removes duplicates that its own network retries cause. It cannot remove a duplicate that your application creates with two calls to send. For example, the application may crash and restart before it records its progress. Such duplicates need keys that you can deduplicate on, or transactions.

**Quiz:** A team sets only `acks=1` to cut latency, and leaves everything else at defaults. What else changed?
A. Nothing else
B. The producer no longer retries
C. The producer silently turns idempotence off, so retries can now create duplicates and reorder batches
D. Consumers can now read records before replication

*Answer:* C. The producer silently turns idempotence off, so retries can now create duplicates and reorder batches. Idempotence requires acks=all. The team did not enable idempotence explicitly, so the conflicting setting disables idempotence and does not raise an error. Consumers see no change: they still see only records committed to the ISR.

**Quiz:** With `acks=1`, the leader writes a record, replies, and crashes before any follower copies the record. A follower becomes leader. What happened to the record?
A. It is lost, even though the producer got a success reply
B. It is safe, because the producer retries
C. It is safe, because consumers already read it
D. It moves to the new leader when the old one restarts

*Answer:* A. It is lost, even though the producer got a success reply. With acks=1, the producer waits only for the leader's own write. The new leader never had the record. When the old leader returns as a follower, it truncates its log to match. Consumers could not have read the record, because only records committed to the ISR are visible.

## Lesson 5: Consumer groups: offsets, lag and rebalancing

The `orders` topic has 6 partitions, and a billing service runs 3 copies. The copies join a **consumer group** with the same `group.id`, `billing`. Kafka splits the partitions among the members, so exactly one member of the group reads each partition. Here, each member gets two partitions. A separate group, `analytics`, reads the same 6 partitions independently, with its own offsets.

So the partition is the unit of parallelism. A group can use at most as many active consumers as there are partitions. A seventh member of `billing` would sit idle.

(Kafka 4.2 made **share groups** production-ready, KIP-932's "queues for Kafka". Members of a share group take records from shared partitions and acknowledge each record. So they can outnumber partitions, at the cost of per-partition order. This course uses ordinary consumer groups.)

Each member runs a **poll loop**. `poll()` fetches records from the member's partitions, from its current position, and the application processes them. A member saves progress when it **commits** offsets to the **group coordinator**. The group coordinator is a broker that stores the offsets in the internal compacted topic `__consumer_offsets`. A committed offset means "the next record to process is here". So after a crash, the partition's new owner resumes there.

By default, the consumer commits automatically every 5 seconds (`enable.auto.commit=true`, `auto.commit.interval.ms=5000`). When a group has no committed offset yet, `auto.offset.reset` decides where to start. The default is `latest`, which skips existing data.

**When** you commit decides the delivery guarantee, as Kafka's design docs explain:

- Commit, then process: a crash after the commit skips the unprocessed records. **At most once.**
- Process, then commit: a crash before the commit reprocesses the records. **At least once**, Kafka's default behavior. This holds as long as the consumer fully processes each batch before the next poll. With auto-commit, a hand-off of records to a worker pool can commit records that no worker processed.

**Consumer lag** is how far a group is behind. For each partition, lag is the log end offset minus the committed offset. Partition 3 ends at offset 1,050, and billing committed 1,000, so its lag is 50 records. Lag that keeps growing means that consumers process more slowly than producers write.

**Animation: One group splits partitions; a failure moves them**
1. Six partitions, three members: two partitions each. Within the group, no partition has two readers, so per-partition order is preserved.
2. billing-3 crashes. It stops heartbeating, and after the session timeout the coordinator removes it. Partitions p4 and p5 now have no reader, and their lag starts to grow.
3. A rebalance gives p4 to billing-1 and p5 to billing-2. Each resumes from the last committed offset, so records processed after billing-3's last commit are processed again: at least once.

**Rebalancing** is how a group agrees on a new assignment after a member joins, leaves or fails. The **classic** protocol works like this:

1. Members join through the coordinator.
2. One member computes the assignment with a client-side **assignor**.
3. The coordinator hands out the assignment.

Assignors differ. The range assignor works per topic. It gives each consumer a contiguous block, and the first few consumers get one extra. So 7 partitions over 3 consumers become 3, 2 and 2. Sticky assignors try to keep partitions where they were.

The original **eager** rebalance is stop-the-world. Every member revokes *all* its partitions before the new assignment, because a partition must never have two owners. [KIP-429](https://cwiki.apache.org/confluence/display/KAFKA/KIP-429%3A+Kafka+Consumer+Incremental+Rebalance+Protocol) added **cooperative incremental** rebalancing. Members keep the partitions that stay with them, and they revoke only the partitions that move. The cost is a second, short rebalance round to hand the moved partitions over.

**Animation: Eager vs cooperative rebalance when billing-4 joins (illustrative)**
1. Eager: when billing-4 joins at t = 4, everyone revokes everything. Nobody processes until the new assignment arrives at t = 7, even for partitions that end up with the same owner. Durations are illustrative.
2. Cooperative: billing-1 keeps p0 and p1 and billing-2 keeps p3 and p4 throughout. Only p2 and p5 are revoked, then handed to billing-4 in a second round. Processing never stops for the partitions that do not move.

Kafka 4.0 made a new protocol generally available, **KIP-848**. You enable it per consumer with `group.protocol=consumer`. The coordinator computes assignments on the server (assignors `uniform` and `range`). Each member converges to its target through its regular heartbeats. So there is no group-wide synchronization barrier. Group, assignment and member **epochs** (counters that increase on every change) let the coordinator reject commits from a member that missed an update.

Two more settings matter in practice. Liveness has two timers:

- Heartbeats (session timeout, 45 s by default in the classic protocol).
- `max.poll.interval.ms` (default 5 minutes). If a member does not call `poll()` within this interval, the group treats the member as failed.

Also, **static membership** (`group.instance.id`, KIP-345) lets a restarting member come back with the same identity, with no rebalance.

**Predict:** Each `poll()` returns up to 500 records (`max.poll.records` default). A slow external call makes each record take 1 second to process. What happens with default settings?

*Answer:* One batch takes about 500 seconds, more than `max.poll.interval.ms` (300,000 ms, 5 minutes). The group treats the member as failed and reassigns its partitions. So another member reprocesses the same records. The coordinator rejects the slow member's later commit, because the member no longer owns those partitions. The cycle can repeat forever. Fixes: fewer records per poll, faster processing, or a longer poll interval.

> **key:** A group shares partitions, one owner at a time. Committed offsets mark progress, and a commit after processing gives at least once. Rebalances move ownership. The newer protocols move only what has to move.

**Quiz:** Partition 3 of `orders` has a log end offset of 1,050. Group billing committed 1,000, and group analytics committed 820. What are the lags?
A. 50 for both groups
B. billing 1,000, analytics 820
C. 230 for both groups
D. billing 50, analytics 230

*Answer:* D. billing 50, analytics 230. Lag is per group and per partition: the log end offset minus the committed offset. 1,050 minus 1,000 is 50. 1,050 minus 820 is 230. Groups are independent.

**Quiz:** A consumer commits the offsets of a batch right after `poll()` returns. Then it writes the records to a database, and it crashes halfway through the writes. After restart, what happens to the unwritten records?
A. The consumer processes them again: at least once
B. The consumer skips them forever: at most once
C. Kafka detects the crash and rewinds automatically
D. The consumer writes them exactly once because offsets are atomic

*Answer:* B. The consumer skips them forever: at most once. The committed offset already points past the batch, so the restarted consumer begins after the batch. A commit before processing is the at-most-once pattern in Kafka's docs.

## Lesson 6: Log compaction and the stream-table duality

A topic `customer-emails` gets a record every time a customer changes their email. The key is the customer id, and the value is the new address. Readers want the *current* email of every customer.

Time-based retention is wrong here. A customer who has not changed their email for 8 days would vanish from a 7-day topic. A customer who changed it 50 times keeps 50 records nobody needs.

**Log compaction** keeps, per partition, at least the latest record for every key and removes older ones. You turn it on per topic with `cleanup.policy=compact` (or `compact,delete` for both).

Kafka's design docs describe the shape of a compacted log. The **head**, the recently written part, looks like a normal log with every record. In the **tail**, the cleaner has done its work: older records whose key appears again later are gone.

Offsets never change. A record keeps the offset that Kafka gave it, so a cleaned log has gaps. A read from a removed offset starts at the next offset that exists.

To delete a key, write a **tombstone**: the key with a null value. Cleaning removes the older records for that key. The cleaner removes the tombstone itself later, after `delete.retention.ms` (default 1 day). The delay gives readers time to see the deletion.

The **log cleaner** is a pool of background threads. For each partition, the cleaner does two steps:

1. It scans the dirty part and builds an **offset map**. The map is a compact hash table of key to latest offset (the docs give 24 bytes per entry).
2. It recopies the segments from the start and drops each record whose key has a later offset in the map. Then it swaps in the clean segments.

The cleaner never cleans the active segment.

When does the cleaner run? By default, it runs once dirty (uncleaned) records exceed half the log: `min.cleanable.dirty.ratio` = 0.5. So up to half of a compacted log can be duplicates. `min.compaction.lag.ms` keeps new records uncompacted for a while. `max.compaction.lag.ms` forces cleaning of slow topics eventually.

Here is one cleaner pass on a toy partition.

```
# One cleaner pass over a toy compacted partition (simplified).
# (offset, key, value); value None is a tombstone (delete marker)
log = [(0, "a", "a@x"), (1, "b", "b@x"), (2, "a", "a2@x"),
       (3, "c", "c@x"), (4, "b", None), (5, "d", "d@x"),
       (6, "a", "a3@x"), (7, "c", "c2@x"),
       (8, "e", "e@x"), (9, "d", "d2@x")]   # 8, 9: active segment
active_start = 8

# 1. Offset map: latest offset per key, built from the cleanable part
latest = {}
for off, key, _ in log:
    if off < active_start:
        latest[key] = off

# 2. Recopy: keep a cleanable record only if it is the latest for its key
cleaned = [r for r in log if r[0] >= active_start or latest[r[1]] == r[0]]
for r in cleaned:
    print(r)
print("removed", len(log) - len(cleaned), "records; offsets never change")
```
*Output:
(4, 'b', None)
(5, 'd', 'd@x')
(6, 'a', 'a3@x')
(7, 'c', 'c2@x')
(8, 'e', 'e@x')
(9, 'd', 'd2@x')
removed 4 records; offsets never change*

**Animation: One cleaner pass, then tombstone expiry**
1. Ten records. Offsets 8 and 9 sit in the active segment, which is never cleaned. Customer b was deleted at offset 4 with a tombstone (null value).
2. The offset map from offsets 0 to 7 says: a at 6, b at 4, c at 7, d at 5. Records 0, 1, 2 and 3 are superseded by later records with the same key.
3. After recopying, offsets 0 to 3 are gone, the rest keep their offsets. d@x at 5 survives even though d2@x exists at 9: the active segment was not part of the map. It goes in a later pass.
4. Once delete.retention.ms (1 day by default) has passed, the tombstone for b is also removed. A reader that starts from offset 0 after that never learns b existed.

Why bother? Because a compacted topic *is* a table. **Kafka Streams** is Kafka's Java library for stream processing. Its docs call this idea the **stream-table duality**:

- You can turn a table into a stream by emitting every change. That stream is the table's **changelog**.
- You can turn a stream of changes back into a table by replaying the stream from the beginning.

Compaction keeps that replay short. The cost of the replay grows with the number of keys, not with the number of updates ever made.

Kafka itself relies on the stream-table duality. Committed consumer offsets live in the compacted `__consumer_offsets` topic. In that topic, only the latest offset per group and partition matters.

Kafka Streams backs every local state store with a compacted **changelog topic**. After a crash, Kafka Streams rebuilds the store by replaying that topic. **Standby replicas** (`num.standby.replicas`, default 0) keep warm copies to make the rebuild faster.

Change data capture (CDC) from databases produces the same shape: row changes keyed by primary key. The *Online data migration (dual-write and backfill)* course covers CDC delivery and deletes.

**Animation: A table and its changelog are two views of the same history**
1. Table to stream: a table counting page views per user changes three times. Each change is emitted as a keyed record. This stream is the table's changelog.
2. Stream to table: replaying the changelog in order, upserting by key, rebuilds every version of the table. The final state is alice 3, bob 1.
3. Compaction may drop (alice, 2) because (alice, 3) supersedes it. Replay then skips table v1, but the final table is identical, which is all a restoring reader needs.

**Predict:** A new service reads a compacted topic from offset 0 to build its table. The service is slow: the full read takes 2 days. `delete.retention.ms` is 1 day. What can go wrong?

*Answer:* The service can keep deleted keys. Suppose it reads customer b's old value early in its scan. While the service is still reading, a producer deletes b with a tombstone. A day later, the cleaner removes the tombstone. When the reader reaches that part of the log, the log has no tombstone left. So b stays in its table forever.

The topic docs state this bound directly: `delete.retention.ms` is also the time within which a consumer starting from offset 0 must finish to get a valid snapshot.

> **warn:** Compaction is lazy and partial. It never touches the active segment, and it waits for the dirty ratio. It guarantees "at least the last value", not "only the last value". Readers must handle multiple values per key. A deletion is not instant.

> **key:** A compacted topic stores a table as its changelog: the latest value per key, plus tombstones for deletes, with offsets unchanged. Replaying the topic rebuilds the table. Kafka stores consumer offsets this way, and Kafka Streams restores state this way.

**Quiz:** A compacted partition holds (0, x, 1), (1, y, 1), (2, x, 2), (3, y, null), (4, z, 1). The active segment starts at offset 4. After one cleaner pass, which records remain?
A. (2, x, 2), (3, y, null), (4, z, 1)
B. (2, x, 2), (4, z, 1)
C. (0, x, 1), (1, y, 1), (4, z, 1)
D. Only (4, z, 1)

*Answer:* A. (2, x, 2), (3, y, null), (4, z, 1). For offsets 0 to 3, the latest record per key is x at 2 and y at 3, so offsets 0 and 1 go. The tombstone at 3 stays until delete.retention.ms passes. Offset 4 is in the active segment, so the cleaner does not touch it.

**Quiz:** Why does Kafka Streams back its state stores with compacted changelog topics rather than topics with 7-day time retention?
A. Time retention would eventually delete the latest value of keys that have not changed recently, so restored state would be missing them
B. Compaction is faster to write
C. Kafka cannot replicate compacted topics
D. Time retention does not allow keys

*Answer:* A. Time retention would eventually delete the latest value of keys that have not changed recently, so restored state would be missing them. A restore must recover the current value of every key, however old its last update is. Compaction keeps at least the latest value per key indefinitely. Time retention would drop quiet keys.

## Lesson 7: Event time, windows and the four questions of the Dataflow model

A video app sends a "play" event every time someone starts a video. You want plays per minute. The phone of one viewer is in a tunnel. An event that happened at 12:00:50 only reaches your servers at 12:01:20.

Should that play count for 12:00 or 12:01? The answer depends on which clock you use:

- **Processing time** is the clock of the machine that processes the event. By processing time, the play counts for 12:01.
- **Event time** is when the play happened, as recorded in the event. By event time, the play counts for 12:00.

Flink's docs define both terms this way. The Dataflow paper builds its whole model on the difference.

**Animation: Plays per minute: by arrival vs by when they happened**
1. Six plays happened at 12:00:10, 12:00:40, 12:00:50, 12:01:05, 12:01:30 and 12:01:55. Two were delayed: 12:00:50 arrived at 12:01:20, and 12:01:55 at 12:02:10.
2. Counted by processing time: 2, 3, 1. The delayed events moved into the next minute. Rerun the same data tomorrow with different delays and you get different numbers.
3. Counted by event time: 3, 3, 0, the true per-minute counts. They do not depend on delays, so a replay of the log gives the same answer. The price: you must decide when a minute is complete.

Where does event time come from? Ideally, from a field that the device sets when the event happens. Kafka records also carry a timestamp. By default, it is the producer's creation time (`message.timestamp.type=CreateTime`). The other option is the broker's append time (`LogAppendTime`), which is closer to processing time. Order in a partition is append order, so a partition can hold an older event after newer ones.

To aggregate an endless stream, you cut it into finite **windows**. The Dataflow paper names three common shapes:

- **Fixed** (also called tumbling): non-overlapping, same size, for example every 20 seconds.
- **Sliding**: a size and a slide, for example 20-second windows starting every 10 seconds. Sliding windows overlap, so an event belongs to size / slide windows.
- **Sessions**: per key, a burst of activity that ends after a gap of inactivity. The length of a session depends on the data.

Flink aligns fixed and sliding windows to the epoch: window starts are multiples of the size from 1970-01-01 UTC. A window [0,20) includes 0 and excludes 20.

**Animation: Seven clicks by one user, three window shapes**
1. One user clicks at event times 3, 7, 12, 14, 31, 33 and 58 seconds.
2. Tumbling windows of 20 s: [0,20) holds 4 clicks, [20,40) holds 2, [40,60) holds 1. Each click is in exactly one window.
3. Sliding windows, size 20 s, slide 10 s, drawn on two lanes because they overlap. [0,20) has 4 clicks, [10,30) has 2 (12 and 14), [20,40) and [30,50) both have 2. Each click counts in 2 windows (3 and 7 are also in [-10,10), not drawn).
4. Session windows with a 15 s gap: 3 to 14 is one session (gaps of at most 5 s), 31 starts a new one (17 s after 14), and 58 another (25 s after 33). Each session ends 15 s after its last click.

$$
\text{windows per event} = \frac{\text{size}}{\text{slide}}, \qquad \text{e.g. } \frac{60\text{ min}}{5\text{ min}} = 12
$$
*For sliding windows whose size is a multiple of the slide. The engine adds each event to every window that covers it, so state and output grow with this ratio.*

The Dataflow paper organizes every streaming computation around four questions:

1. **What** results does the job compute? The aggregation: sum, count, a trained model.
2. **Where** in event time? The windowing: fixed, sliding, sessions.
3. **When** in processing time does the job emit results? Triggers decide, usually driven by **watermarks**. A watermark is the system's estimate of how far event time has progressed (next lesson).
4. **How** do later results relate to earlier ones? A window can fire again after late data. The new result can replace the old one (accumulating) or add to it (discarding: only the new part). It can also retract the old value and send the new one (lesson 9).

The paper's point is that these four choices are separate from the engine. A batch job, a micro-batch engine and a record-at-a-time engine can compute the same event-time answer. They differ in latency and cost. The paper uses the same point to argue against the Lambda Architecture: a separate batch pipeline and streaming pipeline, run side by side.

> **key:** Use event time for anything that should give the same answer on replay. Windows turn an endless stream into finite groups. The hard part is to decide when a window has all its data, and watermarks exist for that job.

> **warn:** Kafka's record order is not event-time order. Even one partition can hold a 12:00:50 event after a 12:01:05 event if the producer sent it later. Windowing must look at timestamps, never at offsets.

**Quiz:** A dashboard shows sales per hour with sliding windows of 1 hour that slide every 5 minutes. How many window aggregates does a single sale update?
A. 1
B. 5
C. 12
D. 60

*Answer:* C. 12. Every window that covers the sale's timestamp includes the sale: size / slide = 60 / 5 = 12. Sliding windows multiply state and output by that ratio. So big ratios get expensive.

**Quiz:** With a 15 s session gap, the user above makes one more click at event time 22 s, arriving late. What happens to sessions 1 and 2?
A. Nothing: the click starts its own session
B. Session 1 ends at 22 s
C. They merge into one session covering 3 to 48 s, because 22 is within 15 s of both 14 and 31
D. The engine deletes session 2

*Answer:* C. They merge into one session covering 3 to 48 s, because 22 is within 15 s of both 14 and 31. Sessions grow and merge. 22 is 8 s after 14 and 9 s before 31, and both gaps are within 15 s. So the click bridges the two sessions into one session that ends 15 s after 33. Engines implement sessions as merging windows for exactly this reason.

## Lesson 8: Watermarks across partitions: minimums, idleness and lateness

You count events in 10-second event-time windows. When is the window [0,10) complete? An event stamped 9 seconds might still be on its way. A stream processor answers with a **watermark**. In Flink's words, a watermark with timestamp t declares that event time has reached t. So the processor expects no more elements with a timestamp at or below t.

For most sources, the watermark is a guess. The Dataflow paper explains why: the system cannot know when an offline phone will reconnect. So the system sets the watermark with a **heuristic**, and the watermark can be wrong in both directions.

The most common heuristic is **bounded out-of-orderness**. It assumes that no event arrives more than B seconds of event time behind the newest event seen. If the largest timestamp seen so far is m, the watermark is m minus B. Flink's `forBoundedOutOfOrderness(Duration)` does this. Its documented generator subtracts one more millisecond; this lesson uses whole seconds. Flink emits watermarks periodically, every 200 ms by default (`pipeline.auto-watermark-interval`).

A window [s, s+10) **fires** (computes and emits its result) once the watermark reaches s+10. An event that arrives after its window fired is **late**.

Now the part that confuses people: a Flink job that reads Kafka usually has several partitions. Flink's docs explain the problem. Events from different partitions interleave in the consumer, and the interleaving destroys each partition's own pattern. So Flink can generate watermarks **per Kafka partition** inside the source.

An operator then takes the **minimum** of its inputs' watermarks. The reason: an operator may only claim event time t when every input has reached t. The same minimum applies to operators with two inputs, such as joins.

The table below runs a toy job: two partitions, B = 3 s, 10 s windows. Every number comes from a small simulation script.

**Animation: Per-partition watermarks and their minimum (B = 3 s)**
1. First five events. p1's t6 arrives after t8 but is ahead of p1's watermark (5), so it simply joins window [0,10). The combined watermark is the smaller of p0's and p1's: 2.
2. p0 moves fast: after t14, p0's watermark is 11, past the end of [0,10). But p1 is still at 5, and the minimum is 5. Window [0,10) must wait for p1.
3. p1 sends t12 at 16.0 s and then goes silent. p0 keeps going (t21, t24), but the minimum is stuck at 9 forever. Not even window [0,10) ever fires.
4. With withIdleness(5 s), p1 is marked idle a little over 5 s after its last record and leaves the minimum (p0, silent from 14.2 to 21.8 s, briefly idles too). At 21.8 s the minimum jumps to 18: [0,10) fires with 5 events. At 24.1 s, 21: [10,20) fires with 3.

**Predict:** In the idle version, p1 wakes up at 30.0 s and sends an event stamped t = 9. What happens to the event with Flink's default settings?

*Answer:* Flink **drops** the event. The combined watermark is 21, past the end of [0,10). That window already fired with 5 events, and Flink cleaned up its state. Flink's default allowed lateness is 0, so Flink discards an element whose window has already fired.

Idleness is a trade. It unblocks progress for everyone. But a partition that was only slow, not dead, turns its delayed data into late data.

Flink's watermark docs add two details.

First, Flink checks idleness only when it emits watermarks. So Flink marks an input idle more than the timeout after its last record, late by up to a few emission intervals.

Second, the opposite problem has its own fix. One partition can run far *ahead*. Then downstream operators must buffer all of its data while they wait for the slow partitions. **Watermark alignment** (`withWatermarkAlignment(group, maxDrift, updateInterval)`) fixes this. It works for sources built on the newer source interface from FLIP-27 (a Flink Improvement Proposal). It pauses reading from splits whose watermark gets more than `maxDrift` ahead of the group's minimum.

The Dataflow paper names both failure modes. A watermark can be **too fast**, so late data arrives behind it. Or it can be **too slow**, because one straggler holds back the whole pipeline.

Three settings decide what happens around the watermark, and people often confuse them:

- The bound **B** moves the watermark itself. A larger B waits longer before the first result.
- **Allowed lateness** L keeps a fired window's state until the watermark passes the window's end plus L. A late event within L makes the window fire again with a corrected result. The default is 0.
- A **side output** collects events that are later than that, instead of silently dropping them.

The repeated firings bring back the Dataflow "how" question from the last lesson: is the second result a replacement or an increment? The next lesson answers that question, together with early results before the watermark.

```
WatermarkStrategy<Click> strategy = WatermarkStrategy
    .<Click>forBoundedOutOfOrderness(Duration.ofSeconds(3))
    .withTimestampAssigner((click, kafkaTs) -> click.eventTimeMillis())
    .withIdleness(Duration.ofSeconds(5));

KafkaSource<Click> source = KafkaSource.<Click>builder()
    .setBootstrapServers("broker:9092")
    .setTopics("clicks")
    .setGroupId("click-counts")
    .setValueOnlyDeserializer(new ClickSchema())
    .build();

// Watermarks are generated per Kafka partition inside the source
DataStream<Click> clicks = env.fromSource(source, strategy, "clicks");
```
*Flink DataStream API: the strategy of the toy job (ClickSchema is the application's deserializer).*

> **warn:** One event with a clock far in the future (a phone set to next year) pushes m far ahead, and the watermark with it. Every window up to that time fires and closes at once. All correct data behind it becomes late. Clamp or reject timestamps far ahead of ingestion time before they reach the watermark generator.

> **key:** Watermark = max timestamp seen minus B, per partition. Operators use the minimum over inputs. A silent input freezes the minimum unless you mark it idle. A fast input inflates buffered state unless you align it. Windows fire when the watermark passes their end.

**Quiz:** B = 3 s. An event with t = 20 arrives, then one with t = 16. Is the t = 16 event late for window [10,20)?
A. Yes, because 16 is less than 20
B. No: after t = 20 the watermark is 17, which has not reached 20, so [10,20) has not fired yet
C. Yes, because events must arrive in timestamp order
D. It depends on the processing time

*Answer:* B. No: after t = 20 the watermark is 17, which has not reached 20, so [10,20) has not fired yet. Flink judges lateness by comparing the window's end with the watermark. It does not use the event's own timestamp or the newest event. With m = 20 and B = 3, W = 17. Window [10,20) fires only when W reaches 20, so the t = 16 event is on time.

**Quiz:** A Flink job reads a Kafka topic with 8 partitions. After a producer change, partition 5 receives no data. Hourly windows stop producing results for all keys. What is the most likely fix?
A. Increase the window size
B. Raise allowed lateness
C. Mark idle inputs with withIdleness, or make sure every partition receives data
D. Switch to processing time

*Answer:* C. Mark idle inputs with withIdleness, or make sure every partition receives data. The combined watermark is the minimum over partitions, and a silent partition never advances. Idleness detection removes the silent partition from the minimum. Raising lateness does nothing when windows never fire in the first place. Processing time would change the meaning of the results.

## Lesson 9: Triggers and accumulation: early, on-time and late results

A live game shows each team's points per minute. With the rules of the last two lessons, the job reports the minute [0,60) once, when the watermark passes 60. Then it reports the minute again for each late event. Viewers stare at an empty tile for over a minute. The dashboard receives several different numbers for the same minute, and it does not know how to combine them.

The last two questions of the Dataflow paper fix this problem. **When** in processing time does the job emit a result? The **trigger** decides. **How** do several results for the same window relate? The **accumulation mode** decides.

Each result that a trigger emits is a **pane**. In the Beam docs' words, the trigger "emits the current contents of the window as a pane".

A window can emit three kinds of pane:

- **Early** (speculative) panes come before the watermark passes the window's end, for example every 20 s of processing time. They are fast but incomplete.
- One **on-time** pane comes when the watermark passes the end. It is complete as far as the watermark heuristic knows.
- **Late** panes come after that, while allowed lateness keeps the window's state. The job emits one per late element, or a batch.

The [Beam programming guide](https://beam.apache.org/documentation/programming-guide/) builds exactly this from a composite trigger. It uses `AfterWatermark.pastEndOfWindow()` with `.withEarlyFirings(...)` for estimates during a billing month. It adds `.withLateFirings(...)` so that the job can correct the bill.

In Flink's DataStream API, a `Trigger` decides per element or timer to CONTINUE, FIRE, PURGE or FIRE_AND_PURGE. The default `EventTimeTrigger` fires when the watermark passes the window's end. It fires again for each late element within allowed lateness. Early panes need another trigger. One option is the built-in `ContinuousProcessingTimeTrigger`. Another is a custom trigger that registers a processing-time timer.

**Animation: One window, four panes (proc time in seconds, B = 10 s, L = 60 s)**
1. Four events for [0,60) arrive at 8, 18, 33 and 52 s with 3, 4, 5 and 2 points. An early trigger fires at 20 s and 40 s of processing time: panes with 7 and then 12 points so far.
2. e5, stamped 72 s, arrives at 74 s and moves the watermark to 72 minus 10 = 62. It has passed 60, so the on-time pane fires with all four events: 14 points.
3. e6, stamped 40 s with 6 points, arrives at 90 s, behind the watermark: late. Allowed lateness keeps the state until W reaches 120, so the window fires a late pane: 20 points.
4. e7 (t = 130) moves W to 120, so the window's state is deleted. e8, stamped 20 s, arrives at 140 s and is dropped (or side-output). The window emitted four panes in all.

**Predict:** The window's running totals at its four panes were 7, 12, 14 and 20. A downstream table adds up every value it receives for the window. What total does it show if each pane carries the running total? What if each pane carries only what arrived since the previous one?

*Answer:* Running totals: 7 + 12 + 14 + 20 = **53**, more than double the true 20. Only-what-is-new: 7 + 5 + 2 + 6 = **20**, correct.

Neither format is right or wrong on its own. The pane format must match what the consumer does with it. That pairing is the accumulation mode.

The Dataflow paper defines three accumulation modes:

- **Discarding**: "upon triggering, window contents are discarded, and later results bear no relation to previous results". Our panes: 7, 5, 2, 6. Discarding is right for a consumer that sums what it receives, and it is the cheapest to buffer.
- **Accumulating**: contents "are left intact in persistent state, and later results become a refinement of previous results". Panes: 7, 12, 14, 20. Accumulating is right for a consumer that overwrites the old value.
- **Accumulating and retracting**: accumulating, plus the engine keeps a copy of each emitted value. The next firing first sends a **retraction** of that value, then the new value. Panes: 7, then -7 and 12, then -12 and 14, then -14 and 20.

The paper notes that a simple implementation of retractions needs deterministic operations. A retraction must cancel exactly the value that the job sent.

**Animation: The same four firings in three accumulation modes**
1. Four firings of window [0,60): two early, one on time, one late. The rows below show what a consumer receives at each firing in each mode.
2. Discarding: each pane holds only the points added since the last firing. The four panes add up to the true total, 20, but no single pane is the answer.
3. Accumulating: each pane is the full total so far. The last one, 20, is the answer; a consumer must replace the previous value, never add to it.
4. Accumulating and retracting: before each new total, the old one is withdrawn. Summing everything received gives 20, and so does keeping the latest value.

Now the sinks. An **add-up sink** applies each record as an increment. Examples are a counter, a running sum in a downstream aggregation, or an append-only table that a report sums. An **upsert sink** writes by key, here (team, window), and replaces the old row.

- Discarding into add-up: 20. Correct.
- Accumulating into add-up: 53. Wrong: the sink counts every refinement again.
- Retracting into add-up: 7 minus 7 plus 12 minus 12 plus 14 minus 14 plus 20 = 20. Correct.
- Accumulating into upsert: the last write wins, 20. Correct.
- Discarding into upsert: the last write wins, 6. Wrong: the sink keeps only the late increment.

Then add failures. After a crash, the replay from the last checkpoint (lesson 11) can send the last pane again. Accumulating into upsert overwrites 20 with 20, so it is idempotent. Discarding into add-up counts the 6 twice and shows 26, unless the sink is transactional.

**Animation: What each sink shows for the window (true total 20)**
1. Add-up sinks: discarding and retracting both reach 20; accumulating double counts every refinement and shows 53.
2. Upsert sinks keep the last value per key: accumulating ends at 20, discarding at 6, the late increment alone.
3. A crash replays the late pane once more. Upsert of the accumulating total still shows 20; the add-up sink fed by discarding panes now shows 26.

```
# Panes of window [0,60) for one key: early at proc time 20 and 40,
# on-time when the watermark (max event time - 10) reaches 60,
# late per late element until the watermark reaches 60 + 60.
EVENTS = [(5, 8, 3), (15, 18, 4), (30, 33, 5), (50, 52, 2),
          (72, 74, 1), (40, 90, 6), (130, 131, 1), (20, 140, 9)]
# (event time, arrival, points)
wm, total, panes, on_time = -1e9, 0, [], False
timeline = sorted([(t, None) for t in (20, 40)] + [(a, (t, v)) for t, a, v in EVENTS])
for now, ev in timeline:
    if ev is None:                                   # early timer
        if not on_time and total != (panes[-1][1] if panes else 0):
            panes.append(("EARLY", total))
        continue
    t, v = ev
    if t < 60:
        if wm >= 120: print("dropped: event time", t, "at", now); continue
        total += v
        if on_time: panes.append(("LATE", total))
    wm = max(wm, t - 10)
    if not on_time and wm >= 60:
        on_time = True; panes.append(("ON_TIME", total))

acc = [p[1] for p in panes]
disc = [b - a for a, b in zip([0] + acc, acc)]
retr = [x for a, b in zip([0] + acc, acc) for x in ([-a] if a else []) + [b]]
print("timing      ", [p[0] for p in panes])
print("accumulating", acc)
print("discarding  ", disc)
print("retracting  ", retr)
print("add-up sink : disc", sum(disc), " acc", sum(acc), " retr", sum(retr))
print("upsert sink : disc", disc[-1], " acc", acc[-1])
```
*The window above in about 30 lines of Python 3: a watermark, two early timers, an on-time and a late firing, and the three modes.*

Output:

```
dropped: event time 20 at 140
timing       ['EARLY', 'EARLY', 'ON_TIME', 'LATE']
accumulating [7, 12, 14, 20]
discarding   [7, 5, 2, 6]
retracting   [7, -7, 12, -12, 14, -14, 20]
add-up sink : disc 20  acc 53  retr 20
upsert sink : disc 6  acc 20
```

Simplified: one key, one window, a watermark per record instead of a periodic one.

Why would anyone pay for retractions when accumulating plus upsert works? Because a later step often **groups results again by a different key**. The Dataflow paper says that the panes of one window "may end up on separate keys when grouped downstream". The second grouping is then wrong "unless it is informed via a retraction".

Say a second step counts windows per tier: low (under 10 points) or high (10 or more). Take accumulating panes with no retractions. The early 7 lands in low, and 12, 14 and 20 land in high. The result is low 1, high 3: four windows where there is one.

With retractions, -7 removes the low entry, and each -12, -14 removes the previous high entry. The result is high 1. Flink SQL works exactly this way, with -U and +U rows (lesson 17).

What engines offer:

- **Beam**: `accumulatingFiredPanes()` or `discardingFiredPanes()` on every trigger.
- **Flink DataStream**: FIRE keeps the window's contents, so the next firing is accumulating. FIRE_AND_PURGE, or a trigger wrapped in `PurgingTrigger`, clears the contents, which is discarding. There is no built-in retraction; your function must emit one itself.
- **Flink SQL**: a regular GROUP BY updates its result and emits retractions (lesson 17). A windowing table-valued function (TVF) aggregation emits only a final result per window.
- **Kafka Streams**: windowed aggregations emit an update as results change. This behavior is in effect accumulating, thinned by record caches. `suppress(Suppressed.untilWindowCloses(...))` holds results until the window's grace period ends, then emits one final value. Newer versions also offer an on-window-close emit strategy (KIP-825). Table re-aggregations use an adder and a **subtractor**, which is a retraction.

> **warn:** Flink's window docs say elements emitted by a late firing "should be treated as updated results of a previous computation". The stream contains several results for one window, and you must deduplicate or overwrite them. Some sinks cannot update: an email, an alert, an append-only file. Such a sink needs a single final pane. The price is a wait for the watermark plus lateness.

> **key:** The trigger decides when panes go out: early for speed, on-time at the watermark, late for corrections. The accumulation mode decides what a pane means: an increment (discarding), a replacement (accumulating) or a replacement with an undo (retracting). Match the mode to the sink. Add-up sinks take increments or retractions. Upsert sinks take accumulating totals.

**Quiz:** A per-minute revenue job uses early firings every 10 s and writes each pane as a new row. The report sums all rows per minute, and revenue shows about 3 times too high. Which change fixes the report and keeps early results?
A. Remove allowed lateness
B. Switch to accumulating panes and upsert by (shop, minute), or keep the append sink and use discarding panes
C. Raise the watermark bound B
D. Use processing-time windows

*Answer:* B. Switch to accumulating panes and upsert by (shop, minute), or keep the append sink and use discarding panes. When the job appends accumulating panes to a summed table, the table counts each refinement again. One fix: make the sink overwrite by window key. The other fix: make the panes increments (discarding), so that summing them is correct. Lateness and B change when panes fire, not how they combine.

**Quiz:** A Kafka Streams job counts failed logins per user in 1 hour windows with a 10 minute grace period. It sends an alert email when a count exceeds 5. Users get several emails for the same hour. What fixes it?
A. A longer grace period
B. Disabling record caches
C. suppress(Suppressed.untilWindowCloses(...)) before the alert, so each window emits one final count after its grace period
D. exactly_once_v2

*Answer:* C. suppress(Suppressed.untilWindowCloses(...)) before the alert, so each window emits one final count after its grace period. Windowed aggregations emit updates as counts change, so the count crosses 5 and keeps updating. Suppression until the window closes emits exactly one final result per window. The cost is a wait for window end plus grace. Exactly-once does not merge updates; caches only thin them.

**Quiz:** Job 1 emits accumulating per-user totals per window. Job 2 counts users per spending band from those totals. Why are Job 2's counts too high, and what does Job 1 need?
A. Each refined total lands in a band, and nothing removes the earlier total; Job 1 must emit retractions (or Job 2 must keep the latest total per user and window)
B. Job 2 needs a larger window
C. Job 1 should use processing time
D. Job 2 must use discarding mode

*Answer:* A. Each refined total lands in a band, and nothing removes the earlier total; Job 1 must emit retractions (or Job 2 must keep the latest total per user and window). A refinement can move a user to a different band key downstream. Without a retraction, the old band keeps its count, as the Dataflow paper explains. Retractions fix the counts. So does an upsert keyed by (user, window) inside Job 2.

## Lesson 10: Keyed state: backends, key groups and rescaling

Counting clicks per user needs memory: a map from user to count that survives from one event to the next. That memory is **state**. On one machine, state is a dictionary. Now take 3 parallel copies of the counting step. Flink calls these copies **subtasks**, and they run inside Flink's worker processes, the **TaskManagers**. Every click for user-1 must reach the subtask that holds user-1's count.

`keyBy(user)` does that. It **shuffles** records over the network so all records with the same key reach the same subtask. Flink's docs describe the payoff: Flink partitions state together with the stream, so every state update is local, "guaranteeing consistency without transaction overhead". No locks, no remote calls.

Flink offers typed **keyed state**, always scoped to the key of the current record:

- `ValueState` (one value)
- `ListState`
- `MapState`
- `ReducingState` or `AggregatingState`, which fold each added element into one running value

Any of them can have a **time-to-live** (TTL). With a TTL, entries for keys that stopped appearing expire instead of accumulating forever. Window operators keep their contents in the same kind of state. They clean up that state once the watermark passes the window's end plus allowed lateness.

The **state backend** decides where the state physically lives:

- **HashMapStateBackend** (the default): Java objects on the heap. Access is fastest, but state must fit in memory. Every checkpoint copies all of the state, since this backend has no incremental checkpoints.
- **EmbeddedRocksDBStateBackend**: serialized bytes in RocksDB, an LSM-tree key-value store on local disk (the *B-trees vs LSM-trees and compaction* course explains LSM trees). State can exceed memory, and every access pays for serialization. It supports **incremental checkpoints** that upload only changes since the last checkpoint.
- **ForStStateBackend**: an LSM store built on RocksDB that keeps its files on remote storage such as S3. The docs still mark it experimental.

Now rescale: the job grows from 3 subtasks to 4. Suppose Flink assigned keys by `hash(key) mod parallelism`. Then about three quarters of all keys would move (the same arithmetic as Kafka partitions in lesson 3). Every new subtask would have to read the state of every old subtask to find its keys.

Flink adds a layer instead: **key groups**. Flink hashes every key into one of a fixed number of key groups. That number equals the job's **max parallelism**. Each subtask owns a *contiguous range* of key groups. Rescaling reassigns whole ranges, so a subtask restores by reading a few contiguous chunks of the checkpoint. The arithmetic, from Flink's `KeyGroupRangeAssignment`:

```
# Flink's key group arithmetic (KeyGroupRangeAssignment.java)
def key_group_range(max_par, par, i):      # groups owned by subtask i
    start = (i * max_par + par - 1) // par
    end = ((i + 1) * max_par - 1) // par
    return start, end

def owner(max_par, par, key_group):        # subtask that owns a group
    return key_group * par // max_par

MAX = 128
for par in (3, 4):
    print(par, "subtasks:", [key_group_range(MAX, par, i) for i in range(par)])

moved = sum(owner(MAX, 3, g) != owner(MAX, 4, g) for g in range(MAX))
print("3 to 4 subtasks:", moved, "of", MAX, "key groups change owner")
```
*Output:
3 subtasks: [(0, 42), (43, 85), (86, 127)]
4 subtasks: [(0, 31), (32, 63), (64, 95), (96, 127)]
3 to 4 subtasks: 65 of 128 key groups change owner*

**Animation: Twelve key groups owned by 2, 3 and 4 subtasks (max parallelism 12)**
1. Max parallelism 12 (tiny, for the picture; the default is at least 128). With 2 subtasks, subtask 0 owns key groups 0 to 5 and subtask 1 owns 6 to 11.
2. Rescale to 3: ranges become 0 to 3, 4 to 7, 8 to 11. Groups 4 and 5 move to subtask 1, groups 8 to 11 to subtask 2: 6 of 12. Each subtask reads contiguous ranges.
3. Rescale to 4: ranges of 3. You can never go above 12 subtasks for this operator, because a key group is the smallest unit Flink can move. That is why max parallelism is a ceiling.

Choose max parallelism once. Flink's production checklist says two things about it:

- After a job has started, there is no way to change max parallelism without discarding that operator's state. The only other path is to rewrite a savepoint offline with the State Processor API.
- Rescaling metadata grows linearly with max parallelism.

If you do not set max parallelism, Flink's source computes it from the first parallelism. The formula is parallelism plus half, rounded up to a power of two, at least 128 and at most 32,768. So any job started with parallelism up to 85 gets 128. That value caps the job at 128 subtasks forever unless you set max parallelism explicitly.

Note also that 128 groups over 3 subtasks give ranges of 43, 43 and 42 groups. The ranges are slightly uneven. With fewer groups per subtask, the unevenness grows.

**Predict:** A job's state grows to 500 GB, spread over 20 TaskManagers with 8 GB of heap each. Checkpoints take longer every week. Which backend change helps most, and why?

*Answer:* Move to **EmbeddedRocksDBStateBackend** with incremental checkpoints. 500 GB does not fit in 160 GB of total heap, and the HashMap backend copies the full state at every checkpoint. RocksDB keeps state on local disk, so disk size limits the state, not heap size. Incremental checkpoints upload only the files changed since the previous checkpoint. The cost is slower state access, since RocksDB serializes every read and write.

> **warn:** State that only grows is the most common way a streaming job dies slowly. Keys that stop appearing (old sessions, departed users, one-off ids) stay forever, unless windows clean them or a TTL expires them.

> **key:** keyBy makes state local and lock-free. The backend decides speed versus size. Key groups, fixed by max parallelism, are the unit of rescaling. So pick a max parallelism above any parallelism you will ever need.

**Quiz:** Max parallelism is 128 and the operator runs with parallelism 3. Which key groups does subtask 1 own?
A. 0 to 42
B. 86 to 127
C. Every third key group: 1, 4, 7, ...
D. 43 to 85

*Answer:* D. 43 to 85. start = (1 x 128 + 3 - 1) / 3 = 43 with integer division, end = (2 x 128 - 1) / 3 = 85. Ranges are contiguous, not interleaved, so restores read contiguous chunks.

**Quiz:** You started a job with parallelism 10 and no explicit max parallelism. A year later, the job needs 200 subtasks. What happens?
A. It cannot exceed 128 subtasks without discarding state, because Flink fixed max parallelism at 128 when the job first started
B. It scales to 200 normally
C. Flink doubles max parallelism automatically
D. It can scale, but only by restarting from Kafka offsets

*Answer:* A. It cannot exceed 128 subtasks without discarding state, because Flink fixed max parallelism at 128 when the job first started. For parallelism 10, the default max parallelism is 128: 15 rounded up to 16, then raised to the minimum of 128. Max parallelism is the number of key groups, and it cannot change for existing state. So 128 is a hard ceiling.

## Lesson 11: Checkpoints with barriers: a consistent snapshot without stopping

A job counts clicks per user. It reads two Kafka partitions. Then the machine that runs the counter dies. To recover, you need the counts *and* the exact Kafka offsets that match them. Suppose you restore counts from after offset 500, but the source restarts at 400. The job then counts 100 clicks twice.

The naive fix is to stop the world:

1. Pause all sources.
2. Wait until the job processes every in-flight record (a record that is still moving between operators).
3. Save the state of every operator, and the offsets.
4. Resume.

This fix is correct, but it stalls everything.

The ABS paper (Carbone et al., 2015) lists the two drawbacks of earlier snapshot schemes. They "often stall the overall computation" or "eagerly persist all records in transit". The second drawback makes snapshots larger than needed. The classic Chandy-Lamport algorithm also saves in-flight messages. The *Clocks: Lamport, vector and hybrid logical clocks* course covers consistent cuts and that algorithm.

Flink's answer is **asynchronous barrier snapshotting**. It uses **checkpoint barriers**: special markers that the coordinator (the **JobManager**) injects into the stream of each source. A barrier carries a checkpoint id n. The barrier flows in line with the records and never overtakes them. So it splits each stream into "before n" and "after n". Each source records its position when it emits barrier n (for Kafka, the partition offsets).

An operator with one input snapshots its state when barrier n arrives, then forwards the barrier.

An operator with several inputs must **align**, for example after a `keyBy` shuffle. Barrier n arrives on one input first. The operator then stops processing that input and buffers its records. It waits until barrier n has arrived on every input. Without this wait, the operator would mix records from after n into the snapshot of n. When all barriers are in, it snapshots, forwards the barrier and resumes.

**Animation: Barrier n flows through a job with two sources**
1. The JobManager triggers checkpoint n. Each source records its offset (p0 at 400, p1 at 650) and emits barrier n into its output, in line with the records.
2. Barrier n from p0 reaches the counter first. The counter blocks its p0 input and buffers p0's newer records, but keeps processing p1, whose barrier is still on the way.
3. Barrier n from p1 arrives. Now the counts reflect exactly the records before both barriers. The counter forwards barrier n and starts an asynchronous copy of its state to durable storage.
4. The sink receives barrier n, snapshots, and acknowledges. Once all tasks have acknowledged, checkpoint n is complete: offsets {400, 650} plus a pointer to every operator's state.

**Animation: Alignment at the counter (illustrative times)**
1. Both inputs deliver records; the counter processes them as they come.
2. Barrier n arrives on input p0 at 2 ms. From 2 to 5 ms, p0's new records are buffered, not processed. p1's records before its barrier are still processed.
3. Barrier n arrives on p1 at 5 ms. The counter takes its snapshot (a short synchronous step), forwards barrier n, and then processes the buffered p0 records before new input.

**Recovery** follows directly from this design, as Flink's docs describe. On a failure, Flink takes these steps:

1. Pick the latest *completed* checkpoint k.
2. Redeploy the job.
3. Give every operator its state from k.
4. Set every source to its position in k (for Kafka, seek to the stored offsets).

The job reads the records after those offsets again. But none of those records had affected the restored state. So each record affects the state exactly once, even though the job processed some records twice.

The snapshot itself is cheap for the running job. An operator needs only a short synchronous step to capture its state. Then it writes the state to durable storage (a distributed file system or object store) asynchronously, while processing continues. The ABS paper's evaluation reports that this design keeps overhead low, even with frequent snapshots.

**Predict:** A job runs in at-least-once checkpoint mode, which skips alignment. The counter keeps processing p0's records after barrier n arrived. It snapshots only when the barrier from p1 comes. After a failure, what happens to those p0 records?

*Answer:* The job counts them **twice**. Snapshot n already reflects them. They also come after p0's offset in checkpoint n, so the source replays them and the counter counts them again. Flink's docs describe exactly this case.

The docs also note a special case. A job with no shuffles and no multi-input operators (only map, filter, flatMap) never needs alignment. So it gets exactly-once state even in at-least-once mode.

Practical settings:

- Checkpointing is off until you set `execution.checkpointing.interval`.
- The interval trades overhead against recovery time. A failure replays everything since the last completed checkpoint.
- Flink discards a checkpoint that takes longer than `execution.checkpointing.timeout` (default 10 minutes).
- **Savepoints** use the same mechanism, with three differences: you trigger them, they never expire, and they are always aligned. You use them to upgrade your code or Flink, or to change parallelism.

> **key:** Barriers cut every stream at a recorded position. Aligned operators snapshot exactly the effect of the records before the cut. Restore the snapshot and rewind the sources to the cut. The state is then as if the job processed each record once.

> **warn:** Exactly-once *state* is not exactly-once *output*. A sink may already have written results that the job computed after the last checkpoint. During replay, the sink writes those results again. Lesson 14 covers the sink side.

**Quiz:** Checkpoints run every 60 s and take about 5 s. The job fails 50 s after the last completed checkpoint. About how much input does the job process again?
A. None: checkpoints prevent reprocessing
B. About 50 s of input: everything since the offsets of the completed checkpoint
C. About 60 s: always one full interval
D. Only the record that was in process at the failure

*Answer:* B. About 50 s of input: everything since the offsets of the completed checkpoint. Recovery rewinds the sources to the offsets of the last completed checkpoint. So the job reads and processes again everything it read since then, about 50 s here. Shorter intervals reduce replay, but they cost more checkpoint work.

**Quiz:** Why does this design need a source like Kafka, and not, for example, a socket that delivers each message once?
A. Because Kafka is faster
B. Because barriers work only with Kafka
C. Because recovery must rewind the source to the checkpointed position and read the same records again
D. Because sockets do not have keys

*Answer:* C. Because recovery must rewind the source to the checkpointed position and read the same records again. Checkpoints store positions, not the data. Recovery works only if the source can replay from a stored position. Flink's docs say the source "needs to be able to rewind the stream to a defined recent point". The docs name Kafka as an example.

## Lesson 12: Backpressure, and why it slows checkpoints

A job reads 5,000 orders per second from Kafka. It enriches them and writes them to a database that accepts only 1,000 writes per second. Some part of the job must slow down or fail. Suppose each stage queued whatever it received. Memory would then grow by 4,000 records every second until a process crashed.

Flink instead lets the slowdown travel backwards. This behavior is **backpressure**. Records move between subtasks in fixed-size **network buffers** (`taskmanager.memory.segment-size`, default 32 KiB). Each subtask has only a limited number of these buffers. When the sink is slow, the slowdown moves back one step at a time:

1. The input buffers of the sink fill.
2. The operator before the sink cannot send, so it stops.
3. The inputs of that operator fill, and so on.
4. Finally, the Kafka source reads more slowly.

Flink drops nothing. Unread records wait in Kafka, and **consumer lag** (lesson 5) grows instead of memory.

How does a sender know that the receiver has room? Since Flink 1.5, it uses **credit-based flow control**, described in Flink's [network stack deep dive](https://flink.apache.org/2019/06/05/a-deep-dive-into-flinks-network-stack/). Each receiving channel announces its free buffers to the sender as **credits**, one credit per buffer. The sender sends a buffer only when it holds a credit. With each buffer, the sender also reports its **backlog**: how many more buffers are waiting. The receiver can then ask for extra buffers from a shared pool.

The blog's key point is about isolation. When one receiver runs out of credit, only that logical channel stops. Other channels that share the same TCP connection keep flowing. The whole connection does not block.

**Animation: Credit-based flow control between two subtasks**
1. The receiver has 2 free buffers on this channel, so it grants 2 credits.
2. The sender ships two buffers, each reporting the backlog still waiting. Its credit is now 0, so it must stop, even though it has more data.
3. The receiver is slow. Only after it finishes buffer 1 and frees it does it grant 1 more credit. The sender's output fills up meanwhile, which slows its own input: backpressure moving upstream.
4. One more buffer goes out. The sending rate now equals the receiver's processing rate, which is exactly what flow control is for.

How many buffers does a subtask get? Flink's [network tuning guide](https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/memory/network_mem_tuning/) gives the numbers:

- Each input gate (all channels of one input) gets 2 **exclusive** buffers per channel, plus 8 **floating** buffers that the gate shares. The total is `channels x 2 + 8`. Since Flink 2.0, you can no longer configure this number.
- Flink caps output queues at 10 buffers per subpartition.
- Flink flushes partly filled buffers at least every 100 ms (`execution.buffer-timeout.interval`). So low traffic does not wait for a full buffer.

Flink calls this buffered data **in-flight data**. Here is the connection to the last lesson. An aligned checkpoint barrier travels *in line* with records. Under backpressure, the barrier sits behind every buffered record on the slowest path. It moves only as fast as the operator drains those records.

A simplified model makes the delay concrete. Take a keyed operator that reads from 50 upstream subtasks. It has 50 x 2 + 8 = 108 input buffers of 32 KiB, so about 3.4 MiB is in flight in front of it. Suppose backpressure lets it drain only 1 MiB/s. A barrier that enters that queue then waits about 3.4 s to get through.

With three shuffles in a row, the wait is about 10 s. That time only moves the barrier, before Flink writes any state. The model is a simplification: it ignores output-side buffers and assumes every queue is full, which is the backpressured case.

**Animation: Barrier delay across 3 backpressured shuffles (simplified model)**
1. Full buffers, 50 channels: 3.375 MiB per gate, so the delay is 3 x 3.375 / rate. At 1 MiB/s the barrier needs about 10 s; at 0.5 MiB/s about 20 s. The slower the drain, the longer the checkpoint.
2. Twice the channels means twice the buffers in front of each barrier. Wide shuffles make backpressured checkpoints worse.
3. Buffer debloating sizes in-flight data so it drains in a target time, 1 s by default. The barrier delay then stays near 1 s per stage, whatever the throughput. Simplified: the real mechanism adapts with a lag.

Flink's docs on checkpointing under backpressure give three remedies. You can combine them:

1. **Remove the bottleneck**: optimize or scale the slow operator. This remedy is always the real fix.
2. **Buffer debloating** (Flink 1.14+, `taskmanager.network.memory.buffer-debloat.enabled`): Flink measures the throughput of each subtask. It shrinks buffers so that in-flight data takes about `buffer-debloat.target` (default 1 s) to consume.
3. **Unaligned checkpoints** (Flink 1.11+, `execution.checkpointing.unaligned.enabled`): the barrier no longer waits. An operator reacts to the first barrier in its input buffers. It forwards the barrier at once to the front of its output buffers. It saves the records that the barrier overtook as part of the checkpoint. Checkpoint time then becomes independent of throughput.

With `aligned-checkpoint-timeout`, each checkpoint starts aligned. It switches to unaligned only if alignment takes too long.

**Animation: An unaligned barrier overtakes buffered records**
1. Queues drain to the right. Barrier n sits behind r5, r6 and r7 in the input queue. An aligned checkpoint would wait until those three are processed and r1 to r4 have left the output.
2. Unaligned: as soon as barrier n is in the input buffers, the operator forwards it to the front of the downstream path, ahead of r1 to r4.
3. The overtaken records, r5 to r7 before it in the input and r1 to r4 in the output, are written into checkpoint n with the operator state. On recovery they are restored first, then processing resumes.

**Predict:** The checkpoints of a job are slow. Metrics show that alignment time is low. The slow part is the asynchronous upload of state to S3, which takes minutes. Will unaligned checkpoints help?

*Answer:* No. Unaligned checkpoints remove the time for *barrier travel and alignment*. They do this by storing in-flight data, which adds more data to write. Flink's docs say they do not help when I/O to the state storage is the bottleneck. Here the fixes are on the state side: incremental checkpoints (RocksDB), less state, or faster storage.

The same docs list these limitations:

- Unaligned checkpoints cannot run concurrently with each other.
- Savepoints are always aligned.
- On recovery, Flink regenerates watermarks instead of restoring them. This change affects jobs that depend on watermark timing right after a restart.

> **key:** Bounded buffers plus credits turn overload into backpressure. With Kafka in front, backpressure becomes lag, not loss. The price is that aligned barriers queue behind in-flight data. Debloating shrinks the queue, and unaligned checkpoints let the barrier skip the queue.

> **warn:** Backpressure is a symptom. The bottleneck is the busy operator at the front of a backpressured chain. The operators upstream of it look idle or blocked. Tuning checkpoints hides the problem, but it does not raise throughput.

**Quiz:** A receiving channel has 0 credits. What does the sender do with its next full buffer for that channel?
A. Sends it anyway and lets TCP buffer it
B. Drops it
C. Holds it until the receiver announces a new credit, while other channels on the same connection keep flowing
D. Sends it to another subtask

*Answer:* C. Holds it until the receiver announces a new credit, while other channels on the same connection keep flowing. With credit-based flow control, the sender sends a buffer only if the receiver has announced room for it. So backpressure applies to that logical channel alone. It does not block a TCP connection that other channels share.

**Quiz:** Under heavy backpressure, aligned checkpoints take 10 minutes and time out. Which change most directly targets barrier travel time?
A. Increasing the checkpoint interval
B. Switching to the HashMap state backend
C. Increasing allowed lateness
D. Enabling unaligned checkpoints (or an aligned-checkpoint timeout) and buffer debloating

*Answer:* D. Enabling unaligned checkpoints (or an aligned-checkpoint timeout) and buffer debloating. The time goes into moving barriers through full buffers. Unaligned checkpoints let barriers overtake in-flight data. Debloating reduces the amount of in-flight data. A longer interval only makes checkpoints rarer. The state backend does not change barrier travel.

## Lesson 13: Kafka transactions: coordinators, markers and zombie fencing

A service reads `payments`, computes ledger entries and writes them to `ledger`. Then it commits its input offsets. Suppose it crashes after the write but before the commit. The restarted service reads the same payments again and writes the same entries again. The idempotent producer from lesson 4 cannot help here. The restart is a new producer with a new id, and the duplicates are new `send()` calls.

The service needs atomicity across topics: "these output records *and* these input offsets" become visible together or not at all. Kafka's design docs point out why this is possible. Consumer offsets are themselves records, in `__consumer_offsets`. So an offset commit is only another write, and it can join a transaction. Kafka added **transactions** in 0.11 (KIP-98).

The pieces, from KIP-98:

- **transactional.id**: a stable name that you configure. It stays the same across restarts of one logical producer.
- **Transaction coordinator**: a broker module that manages transactions. Its state lives in the internal, replicated topic `__transaction_state`, the **transaction log**.
- **Producer epoch**: a counter per transactional.id. A call to `initTransactions()` sends an InitProducerId request (called InitPid in the KIP). The request returns the producer id and *bumps the epoch*, which fences (blocks) any older instance. It also completes or aborts any transaction that the previous instance left open.
- **Control records**, also called **transaction markers**: special COMMIT or ABORT records in every partition that the transaction touched. Applications never receive them. Consumers use them to filter.

**Animation: One consume-transform-produce transaction (simplified)**
1. On startup, initTransactions: the coordinator maps transactional.id to producer id 9, bumps the epoch from 4 to 5 (fencing older instances) and settles anything the old instance left open.
2. Before the first write to a partition in this transaction, the producer registers it with the coordinator, which logs it. That list is where markers will go later.
3. Records go to the partition leader as usual, tagged with pid, epoch and sequence numbers and flagged transactional. read_committed consumers do not return them yet.
4. sendOffsetsToTransaction: the producer tells the coordinator a group's offsets join the transaction, then sends the offsets to the group coordinator, which holds them as pending.
5. commitTransaction: the coordinator first writes PREPARE_COMMIT to its transaction log. From this point the outcome is decided and survives a coordinator crash.
6. It then writes COMMIT markers into every partition involved, including the offsets partition, and finally logs COMMITTED. Output and offsets became visible together.

This protocol is a two-phase commit. The transaction log is the single place where the coordinator records the decision. Once PREPARE_COMMIT is in the log, the coordinator will finish writing markers in all cases. After a failover, its successor does the same. The *Raft and Paxos consensus* course explains why a single replicated decision record makes such protocols safe.

On the reading side, `isolation.level` decides what a consumer sees:

- With the default `read_uncommitted`, `poll()` returns everything. That includes records of aborted and still-open transactions.
- With `read_committed`, the consumer docs say it returns only committed transactional records (plus non-transactional ones), in offset order. It returns them up to the **last stable offset (LSO)**: the position right before the first record of the oldest transaction that is still open.

The consumer withholds records after that point, even non-transactional ones. The reason is that it returns records strictly in offset order.

**Animation: What a read_committed consumer can see in ledger-0**
1. Two producers have open transactions: T1 at offsets 1, 3 and 6, T2 at 2 and 5. Offsets 0 and 4 are ordinary records. The LSO stops at the first open record, offset 1.
2. So read_committed returns only offset 0. Even b at offset 4, which is not transactional, waits: records come back in offset order, and offset 1 is undecided. read_uncommitted would return all seven.
3. T2's producer aborts: an ABORT marker lands at offset 7. T1 is still open, so the LSO stays at offset 1.
4. T1 commits at offset 9 after an ordinary record at 8. No transaction is open, so the LSO reaches the end. read_committed returns a, T1, T1, b, T1, c and skips T2's aborted records and both markers.

**Zombies** are the reason for epochs. A zombie is an old instance that the cluster thinks is dead, but that still runs.

Picture instance A of the ledger service in a long garbage-collection pause. The cluster decides that A is dead. Instance B starts with the same transactional.id. The InitProducerId of B bumps the epoch to 6 and aborts the open transaction of A.

Then A wakes up and tries to write or commit with epoch 5. The broker rejects the request with a fencing error (`ProducerFencedException`). A cannot corrupt the output.

The first design had a scaling problem. Fencing by transactional.id works only if each id always handles the same input partitions. So early Kafka Streams used one producer per input partition.

KIP-447 fixed this problem by also fencing on the **generation** of the consumer group (a counter that the group coordinator increases on each rebalance). The call `sendOffsetsToTransaction(offsets, consumer.groupMetadata())` passes the group generation of the member. The group coordinator then rejects offset commits from a member that a rebalance has replaced. Kafka Streams' `exactly_once_v2` uses this check to run one producer per thread. Kafka added it in 2.6 as `exactly_once_beta` and renamed it in 3.0. It needs brokers 2.5+.

Since Kafka 4.0, the strengthened protocol of KIP-890 also bumps the epoch on every transaction. So a stale write from a previous transaction cannot enter the next one. This protocol needs 4.0 or newer clients and transaction version 2 on the brokers (the default for new 4.0 clusters).

```
producer.initTransactions();                 // fence older instances
consumer.subscribe(List.of("payments"));
while (true) {
    ConsumerRecords<String, Payment> batch = consumer.poll(Duration.ofMillis(200));
    if (batch.isEmpty()) continue;
    producer.beginTransaction();
    try {
        for (ConsumerRecord<String, Payment> r : batch) {
            producer.send(new ProducerRecord<>("ledger", r.key(), toEntry(r.value())));
        }
        producer.sendOffsetsToTransaction(nextOffsets(batch), consumer.groupMetadata());
        producer.commitTransaction();
    } catch (ProducerFencedException e) {
        producer.close();                    // a newer instance owns this id: stop
        break;
    } catch (KafkaException e) {
        producer.abortTransaction();         // outputs and offsets both discarded
        rewindToCommitted(consumer);         // seek back, then reprocess
    }
}
```
*Java: transactional consume-transform-produce. Consumer: isolation.level=read_committed, enable.auto.commit=false. Producer: transactional.id set. toEntry, nextOffsets and rewindToCommitted are application helpers.*

Kafka's docs stress the rewind in that `catch` block. After an abort, the in-memory position of the consumer does not move back on its own. So the application must seek to the committed offsets before it reprocesses. Costs to know:

- `transaction.timeout.ms` (producer, default 60 s): the coordinator aborts a transaction that stays open longer than this. Brokers cap it with `transaction.max.timeout.ms` (default 15 minutes).
- Each commit writes one marker per involved partition. Also, `read_committed` readers wait until the commit. So transactions favor batching. Kafka Streams with `exactly_once_v2` commits every 100 ms by default (`commit.interval.ms`), versus 30 s under at-least-once.
- The transaction log has replication factor 3 by default. So exactly-once in Kafka Streams needs at least three brokers, unless you lower that factor.

**Predict:** The lag of a read_committed consumer suddenly stops shrinking. Producers keep writing, and the consumer is healthy. One producer process froze in the middle of a transaction. What causes the stall, and when does it end?

*Answer:* The open transaction of the frozen producer holds the **last stable offset** in place. Nothing after its first record can reach read_committed consumers, whoever wrote it. The stall ends when the transaction ends, in one of two ways:

- The coordinator aborts it after `transaction.timeout.ms` (60 s by default).
- A new instance with the same transactional.id calls initTransactions.

KIP-98 gives the 60 s default for exactly this reason: a transaction cannot block downstream consumption for more than a minute. KIP-98 also caps client timeouts with a broker maximum.

> **warn:** Kafka transactions make *Kafka-to-Kafka* processing exactly-once. They cover input offsets, output records and Kafka Streams state changelogs. They do nothing for side effects in your code, such as HTTP calls, emails or database writes. When a transaction aborts and the app reprocesses the batch, those side effects run again.

> **key:** A transaction bundles output records and input offsets. The coordinator records the decision in its log, then writes markers. Consumers in read_committed mode stop at the last stable offset and skip aborted records. Epochs (and group generations) fence zombie instances.

**Quiz:** Instance A of a transactional app pauses for 2 minutes. Instance B starts with the same transactional.id and begins work. A resumes and tries to commit its old transaction. What happens?
A. Both commits succeed and the outputs appear twice
B. The broker rejects A's commit: B's InitProducerId bumped the epoch and already aborted A's open transaction
C. The broker fences B because A started first
D. The broker merges both transactions

*Answer:* B. The broker rejects A's commit: B's InitProducerId bumped the epoch and already aborted A's open transaction. B called initTransactions. That call bumped the producer epoch and aborted the unfinished transaction of A. Requests with the old epoch fail with a fencing error. So only the work of B becomes visible.

**Quiz:** A downstream service consumes `ledger` with default consumer settings. An upstream crash causes an abort. What can the downstream service see?
A. Records from the aborted transaction too, because the default isolation level is read_uncommitted
B. Only committed records
C. Nothing until the next commit
D. Only control records

*Answer:* A. Records from the aborted transaction too, because the default isolation level is read_uncommitted. The default isolation.level is read_uncommitted. This level returns all records, including those of aborted and open transactions. Exactly-once output holds only for readers that set read_committed.

## Lesson 14: End-to-end exactly-once: what it covers and what it costs

"Exactly-once" does not mean that your code runs once per record. After a failure, the job processes records again; recovery works that way. Exactly-once means that the **effect** on state and on output is as if the job had processed each record once. Kafka's design docs warn readers to "read the fine print" of such claims.

Here is a small example of the fine print. A payment job checkpoints its state, sends a receipt email for each payment, and writes a ledger row. The job crashes and replays the last 30 seconds. With the right setup, the ledger has each row once. But every customer from those 30 seconds still gets a second email. The email server is not part of any checkpoint or transaction.

End-to-end exactly-once needs three parts. Each part comes from an earlier lesson:

1. A **replayable source** whose position the job stores with the state: Kafka offsets (lessons 1 and 5).
2. **Consistent state snapshots**: Flink checkpoints with barriers (lesson 11), or Kafka Streams' changelogs inside transactions (lessons 6 and 13).
3. An **output that cannot double-apply**. The output is either *transactional* or *idempotent*. Transactional means that writes become visible only when the checkpoint or transaction that produced them completes. Idempotent means that writing the same result twice leaves the same outcome as writing it once.

If any one part is missing, replays become duplicates (or, if you commit early, losses).

For a Flink job that writes to Kafka, the transactional sink is `KafkaSink` with `DeliveryGuarantee.EXACTLY_ONCE`. It uses a **two-phase commit** tied to checkpoints:

1. Barrier n reaches the sink. The sink flushes and *pre-commits* the Kafka transaction that holds everything written since the last checkpoint.
2. The sink stores the handle of that transaction in the checkpoint and opens a new transaction.
3. The JobManager reports checkpoint n complete. The sink then *commits* transaction n.

Recovery covers two failure cases. If checkpoint n never completes, the job restores checkpoint n minus one, and transaction n is aborted. If checkpoint n completed but the commit had not happened yet, recovery commits transaction n. For this commit, recovery uses the handle stored in the checkpoint. This case is why the sink saves the handle.

The Flink Kafka connector docs list the three guarantees:

- `NONE` (the default): loss and duplicates are possible.
- `AT_LEAST_ONCE`: the sink waits for Kafka to acknowledge outstanding records at each checkpoint. Duplicates are possible after a restart.
- `EXACTLY_ONCE`: the sink commits transactions on checkpoints.

**Animation: Two-phase commit tied to a Flink checkpoint**
1. Between checkpoints, the sink writes results into open Kafka transaction n. read_committed readers of the output topic cannot see them yet.
2. The JobManager triggers checkpoint n. The source stores its offsets and emits barrier n, which flows through the job to the sink.
3. Phase 1: the sink flushes and pre-commits txn n, saves its handle in its snapshot, opens txn n+1, and acknowledges the checkpoint.
4. Phase 2: every task acknowledged, so checkpoint n is complete. The JobManager notifies the tasks and the sink commits txn n. Its records become visible all at once.
5. A failure during interval n+1: the job restores checkpoint n and the source rewinds to its offsets. Txn n+1 is aborted, so readers never see the half-finished interval twice.

The cost is **latency of visibility**. The connector docs say that exactly-once "delays record visibility effectively until a checkpoint is written".

Take a simple model. A result produced at a random moment waits for Flink to trigger the next checkpoint: on average, half the interval. Then it waits for the duration of the checkpoint. With a 60 s interval and 2 s checkpoints, results appear about 32 s after the job produces them on average. At worst, they appear up to 62 s later.

The docs add two operational rules:

- Use a unique `transactionalIdPrefix` per application on a cluster.
- Set the producer's `transaction.timeout.ms` well above the maximum checkpoint duration plus the maximum restart time, "or data loss may happen when Kafka expires an uncommitted transaction".

**Animation: When do exactly-once results become visible? (simplified model)**
1. A result waits for the next checkpoint to start (half an interval on average, a full one at worst) and then for that checkpoint to finish. At 60 s with 2 s checkpoints: 32 s on average, 62 s at worst.
2. A 10 s interval cuts the average to 7 s, at the cost of six times as many checkpoints and transactions per minute. Simplified: real triggering can also be delayed by min-pause settings and slow checkpoints.
3. Slow checkpoints add directly to every result's delay. With 20 s checkpoints, even short intervals cannot get visibility below about 20 s.

The other choice is an **idempotent sink**. The job writes each result with a deterministic key, as an upsert (update or insert by key) into a database or a compacted topic. A replay recomputes the same value for the same key and overwrites the old value. So an at-least-once pipeline converges to one correct row per key. Results are also visible immediately.

Kafka's design docs make the same point (with a primary key, "updates are idempotent"). They also give a third option for external systems: store the consumer's offsets in the same database transaction as the output.

Idempotence needs determinism. Some results depend on processing time, on arrival order across partitions, or on a random number. Such a result can come out different on replay. Then "overwrite with the same value" overwrites with a *different* value.

Other engines combine the same three parts in different ways. **Kafka Streams** keeps state in local stores with compacted changelogs. It wraps output records, changelog writes and input offsets in one Kafka transaction (`processing.guarantee=exactly_once_v2`).

**Spark Structured Streaming** works in micro-batches (small batches of records). Its SIGMOD 2018 paper describes the method:

- Before Spark runs each epoch (one micro-batch), it writes the start and end offsets of the epoch to a write-ahead log.
- Spark saves state.
- Spark relies on idempotent sinks, so it can safely rerun the last epoch after a failure.

A detail of Flink's Kafka source is worth knowing. The source does **not** rely on offsets committed to Kafka for recovery; the offsets live in its checkpoints. It commits them to Kafka on checkpoint completion only so that monitoring tools can show progress. So consumer-lag dashboards for a Flink job lag by up to a checkpoint interval.

**Predict:** A Flink job writes to Kafka with `EXACTLY_ONCE`. A downstream consumer uses default settings. It reports duplicates after every job restart. Why?

*Answer:* The default `isolation.level` is `read_uncommitted`. So the consumer also reads records from transactions that the restart aborted. Then it reads the committed replay of the same results. It also sees results before the sink commits them. Set `isolation.level=read_committed` to fix the problem. Exactly-once output exists only for readers that honor transactions.

> **warn:** Exactly-once covers state, and outputs that join the commit protocol. It does not cover emails, payment API calls, metrics pushes or random numbers inside the job. Make external calls idempotent: send an idempotency key derived from the input record. Or move the calls downstream of a committed output topic.

> **key:** You need all three parts: a replayable source, consistent snapshots, and a transactional or idempotent sink. Without all three, replays become duplicates. Transactional sinks delay visibility by about half a checkpoint interval plus checkpoint time. Idempotent sinks are immediate, but they need deterministic results.

**Quiz:** A job's checkpoints take up to 5 minutes, and restarts take up to 2 minutes. Its KafkaSink uses EXACTLY_ONCE with the producer default `transaction.timeout.ms` of 60 s. What is the risk, and what is the fix?
A. No risk: Flink manages transactions itself
B. Duplicates; switch to AT_LEAST_ONCE
C. Kafka may abort a pre-committed transaction before Flink commits it, and the job loses that interval's output; raise transaction.timeout.ms well above 7 minutes, within the broker's maximum
D. Records may be reordered; set max.in.flight to 1

*Answer:* C. Kafka may abort a pre-committed transaction before Flink commits it, and the job loses that interval's output; raise transaction.timeout.ms well above 7 minutes, within the broker's maximum. A transaction stays open from its first write until Flink commits it after checkpoint completion, possibly after a restart. If that time exceeds the timeout, the coordinator aborts the transaction. The job then loses that data. The connector docs ask for a timeout well above the maximum checkpoint duration plus restart time. Brokers cap the timeout with transaction.max.timeout.ms (15 minutes by default).

**Quiz:** Which pipeline gives exactly-once *effects* in a Postgres table of per-minute revenue?
A. At-least-once Kafka source, checkpoints, and plain INSERTs of each window result
B. Checkpoints, and an upsert keyed by (shop, minute) with a deterministic revenue value
C. No checkpoints, auto-commit of offsets every 5 s, and upserts
D. Checkpoints, and INSERTs with the current processing time as the key

*Answer:* B. Checkpoints, and an upsert keyed by (shop, minute) with a deterministic revenue value. Checkpoints give consistent state and replayable offsets. A deterministic upsert key makes replays overwrite rows instead of adding rows. Plain INSERTs add duplicates on replay. Without checkpoints, the job loses state on failure. Processing-time keys change on replay and create new rows.

## Lesson 15: Joining streams: windows, intervals and tables

We have an `orders` stream and a `payments` stream. Both use the order id as the key. Finance wants a stream of paid orders: each order joined with its payment. The payment usually arrives within 15 minutes.

In a database, a join reads two finite tables. Here both inputs are unbounded. To join an order with a payment that has not arrived yet, the job must *remember* the order. To never forget anything, the job would have to remember every order forever. So every streaming join needs a **bound**: a time window, a time interval, or a table that keeps only the latest value per key.

The common kinds, with Flink and Kafka Streams names:

- **Window join** (Flink): the job pairs elements of both streams with the same key in the same window. It works like an inner join per window. It is simple, but a pair split across a window boundary never meets.
- **Interval join** (Flink): pair a and b with the same key when the timestamp of b lies in the timestamp of a plus an interval. Flink's docs give the rules: bounds can be negative or positive, inclusive by default, event time only. The DataStream API offers inner joins only. Flink SQL interval joins and Kafka Streams stream-stream joins also offer outer joins. Kafka Streams' KStream-KStream join with `JoinWindows` plays this role.
- **Stream-table join** (enrichment): each event looks up the current value for its key in a table. For example, an order looks up the tier of the customer. Kafka Streams models the table as a **KTable** (from a compacted topic, lesson 6) or a **GlobalKTable**, fully copied to every instance. Flink uses keyed or **broadcast** state.

$$
a.\text{ts} + \text{lower} \;\le\; b.\text{ts} \;\le\; a.\text{ts} + \text{upper}, \qquad \text{here: lower} = 0,\ \text{upper} = 15\text{ min}
$$
*The interval join condition from Flink's documentation. Here a = order and b = payment, and they share a key.*

**Animation: Window join vs interval join for three orders**
1. Order A at 2 min is paid at 6; order B at 9 is paid at 14; order C at 20 is paid at 37, 17 minutes later.
2. Tumbling 10-minute window join: A and its payment are both in [0,10) and match. B is in [0,10) but its payment is in [10,20): no match, though it was paid 5 minutes later.
3. Interval join, payment within [0, 15] minutes after the order: A matches (4 min), B matches (5 min), C does not (17 min). The bound follows each order instead of the clock.

The bound sets the **state size**. An interval join must keep each order until the watermark passes the order's timestamp plus 15 minutes. Until then, a payment might still match the order. The join buffers payments too: until the watermark passes their timestamp, plus the size of a negative lower bound if there is one.

A simplified estimate: buffered records = rate x bound. At 2,000 orders per second and a 15-minute bound, the join holds 2,000 x 900 = 1.8 million orders. At 200 bytes each, they take about 360 MB. That figure is before per-entry overhead, and before any watermark delay. Watermark delay adds to how long the join keeps each entry.

**Animation: Interval join state for one side (simplified: rate x bound x size)**
1. 2,000 orders/s, 200 bytes each: state grows linearly with the bound, 360 MB at 15 minutes and 1.44 GB at 60.
2. Half the traffic, or half the record size, halves the state. Projecting only the fields the join needs is often the cheapest saving.
3. Larger records quickly need gigabytes per side: at 400 bytes each, a 30-minute bound already holds about 1.44 GB. A case for the RocksDB backend (lesson 10) or a tighter bound.

A join also needs both sides **co-located**: records with the same key must reach the same task. Flink does this by shuffling both inputs with `keyBy`.

Kafka Streams reads partitions directly. So its docs require **co-partitioning** for key-based joins. Both input topics must have the same number of partitions, and producers must write them with the same partitioning strategy. If the topics do not match, you repartition one side first. GlobalKTable joins are the exception, since every instance holds the whole table.

Stream-table joins have a time question of their own: which version of the table does an event see? Kafka Streams' docs describe the case without **versioned stores**. Kafka Streams then processes records in offset order and joins each event against the current value of the table. So an out-of-order event can see a newer table value than existed at its event time. With versioned stores, the stream side does a timestamp-based lookup in the table instead.

**Predict:** Payments sometimes arrive *before* the system records their order (the payment service is faster). An interval join `between(0, 15 min)` uses the order id as the key. Does the join find those pairs?

*Answer:* No. The condition requires the payment timestamp to be at or after the order timestamp. To catch payments up to 2 minutes early, use a negative lower bound: `between(-2 min, 15 min)`.

Flink's interval join always buffers both sides. With a lower bound of 0, the join drops a payment once the watermark passes the payment's own timestamp. With -2 min, the join keeps the payment 2 minutes longer, waiting for a late order. So state grows slightly.

> **warn:** A join on processing time gives different results on every replay. An example is "whatever arrived in the last 15 minutes of wall-clock time". So such a join breaks idempotent sinks and backfills. Join on event time with a watermark.

> **key:** Every streaming join has a bound: a window, an interval or a latest-value table. The bound times the input rate is the state you pay for. You must partition the inputs by the join key. Only event-time joins give the same result on replay.

**Quiz:** A tumbling 10-minute window join misses about 8% of order-payment pairs. All the missed pairs have an order near the end of a window. What is the best fix?
A. Use bigger tumbling windows
B. Raise allowed lateness
C. Join on processing time
D. Use an interval join relative to each order's timestamp

*Answer:* D. Use an interval join relative to each order's timestamp. Window joins pair only elements in the same window. So the join loses pairs that cross a boundary, whatever the window size. An interval join puts the window around each order. So a payment 5 minutes later always matches.

**Quiz:** A Kafka Streams app joins a KStream with a KTable, both keyed by customer id. The KStream comes from a 12-partition topic, and the KTable from a 6-partition topic. What happens?
A. It works; Kafka Streams aligns partitions automatically
B. Kafka Streams detects the different partition counts at runtime and throws; you must repartition one side to match (or use a GlobalKTable)
C. It works but joins only half the keys
D. It works if both topics are compacted

*Answer:* B. Kafka Streams detects the different partition counts at runtime and throws; you must repartition one side to match (or use a GlobalKTable). Key-based joins need co-partitioned inputs. The Kafka Streams docs say that it verifies partition counts at assignment time and throws if they differ. Matching the partitioners is the user's job. Repartition one side, or use a GlobalKTable, which every instance holds in full.

## Lesson 16: Kafka Streams as an engine: tasks, threads, standbys and restores

So far, Kafka Streams appeared only as a contrast: compacted changelogs (lesson 6), transactions (lesson 13) and co-partitioned joins (lesson 15). But Kafka Streams is a full engine. Its shape is very different from Flink. Flink is a cluster that you submit jobs to. A JobManager coordinates the work, and TaskManagers run it. Kafka Streams, in its docs' words, is "a library that 'runs' anywhere its stream processing application runs".

In practice, Kafka Streams is a JAR inside your own Java service. It has no coordinator process. Every copy of the service that starts with the same `application.id` joins one consumer group. Kafka's group protocol then splits the work among the copies. To scale, you start another copy.

The unit of work is the **task**. Your code defines a **topology**: a graph of processors. Kafka Streams cuts the topology into **sub-topologies** at each point where it must redistribute records through Kafka. Then it creates one task per input partition of each sub-topology. [KIP-441](https://cwiki.apache.org/confluence/display/KAFKA/KIP-441%3A+Smooth+Scaling+Out+for+Kafka+Streams) puts it as "each partition of a subtopology is a 'task'".

The docs stress that "the assignment of partitions to tasks never changes". So a task is a fixed unit of parallelism. A task owns its partitions, a buffer for each partition and its own state stores. A task processes records one at a time.

Example: count page views per page from a `clicks` topic with 4 partitions, keyed by user. The key must change from user to page, so the topology splits in two. The result is 4 + 4 = 8 tasks, named sub-topology_partition: 0_0 to 0_3 and 1_0 to 1_3.

**Animation: Counting views per page: two sub-topologies around a repartition topic**
1. Sub-topology 0 reads clicks, keyed by user, and re-keys each record by page. Records for one page now sit in all 4 input partitions.
2. So it writes them to an internal repartition topic, partitioned by the new key. This topic is where the topology is cut: 4 tasks on each side of it.
3. Sub-topology 1 reads the repartition topic, so all records of one page reach one task, which counts them in its local store and emits updated counts.
4. Every store update is also written to the store's changelog topic, one partition per task. That topic, not the local disk, is the durable copy of the state.

**Repartition topics** are the price of changing the key. The DSL docs say that `map`, `flatMap` and `selectKey` mark a stream "for data re-partitioning". The next grouping or join on that stream then goes through a repartition topic. `mapValues` keeps the key, so it avoids the repartition topic. `groupByKey` repartitions only if an earlier operation marked the stream.

Repartition topics are internal topics. Their names follow the pattern `<application.id>-<operatorName>-<suffix>`, but the [topic docs](https://kafka.apache.org/44/streams/developer-guide/manage-topics/) do not guarantee this convention. They use delete cleanup and infinite retention.

Kafka Streams purges records that it has already consumed, every 30 s by default (`repartition.purge.interval.ms`). Each record crosses the brokers twice, once as a write and once as a read. The double trip adds latency and broker load. Flink's `keyBy` instead shuffles records directly between TaskManagers (lesson 10).

Tasks run on **stream threads**. `num.stream.threads` (default 1) sets how many threads one instance runs. Each thread executes one or more tasks. Threads share no state, so they need no coordination. Since Kafka 2.8, an instance can add or remove threads while it runs.

So total parallelism is the number of tasks, not the number of input partitions. Our 8 tasks keep up to 8 threads busy across all instances. A ninth thread gets no work. But the docs point out that an idle instance takes over when a busy one dies. With the default classic rebalance protocol, Kafka Streams uses its own partition assignor. The assignor balances tasks and tries to keep stateful tasks where their state already is.

**Animation: Eight tasks on two instances with two threads each**
1. One balanced assignment: each thread runs 2 tasks, and each instance holds tasks of both sub-topologies, as KIP-441 prefers (spread a sub-topology's partitions across instances).
2. Instance B dies. Its four tasks move to A, which now runs 4 tasks per thread. The stateful ones, 1_1 and 1_3, cannot start until their stores are rebuilt on A.

**State stores** are local. The default DSL store is a persistent RocksDB key-value store on local disk. The [Processor API docs](https://kafka.apache.org/44/streams/developer-guide/processor-api/) call it the recommended type. A compacted **changelog topic** backs each store, with one partition per task.

Sometimes a task starts on an instance that does not have its state. For that case, Kafka Streams "guarantees to restore their associated state stores to the content before the failure by replaying the corresponding changelog topics prior to resuming the processing". The docs add that the cost of task initialization "typically depends primarily on the time for restoring the state".

The arithmetic is simple and unforgiving. Suppose task 1_1's store is 6 GB, and assume that restoring runs at 50 MB/s. Then the task is down for 6,000 / 50 = 120 s. Every key that the task owns stalls with it. Compaction keeps the changelog near the size of the store, not the size of its history.

**Standby replicas** remove most of that wait. Set `num.standby.replicas` (default 0) to n. Then each stateful task gets n shadow copies on other instances, and these copies keep reading its changelog. On failover, the task moves to an instance with a standby. That instance only has to catch up a small lag.

The [config docs](https://kafka.apache.org/44/streams/developer-guide/config-streams/) recommend 1 standby for instant failover. They note that this standby doubles the local disk needed. They also note that n standbys need n + 1 instances. Since 2.6, a task goes only to an instance with a caught-up copy, if one exists.

Scaling out has the same problem in reverse: a new instance has no state. KIP-441 lets the old owner keep the task while a **warmup replica** restores the state on the new instance. At most `max.warmup.replicas` = 2 warmup replicas run at once. A **probing rebalance** moves the task once its lag is within `acceptable.recovery.lag` (10,000 offsets). By default, Kafka Streams triggers a probing rebalance within 10 minutes (`probing.rebalance.interval.ms`).

**Animation: Failover of task 1_1 (6 GB store, simplified)**
1. Instance B fails at 0 s and task 1_1 moves to A. Without a standby, A replays the whole changelog: 6 GB at an assumed 50 MB/s is 120 s before the first record is processed.
2. With a standby on A that is 10,000 offsets behind (the acceptable.recovery.lag default), catching up at an assumed 20,000 records/s takes 0.5 s. Simplified: rebalance and failure-detection time come on top in both cases.

**Predict:** A stateful app runs on 3 instances with num.standby.replicas = 0. You add a 4th instance to handle more load. Without KIP-441, Kafka Streams assigns some stateful tasks to the new instance at once. What do users see, and what does KIP-441 change?

*Answer:* Without KIP-441, the moved tasks stop until the new instance has replayed their changelogs. KIP-441's motivation mentions tasks "hung up for hours" rebuilding stores after a rebalance. With KIP-441, the old owners keep processing. Meanwhile, the new instance builds warmup replicas in the background. A later probing rebalance gives each task to the new instance once its warmup lag is under acceptable.recovery.lag. Scaling out no longer causes a pause, but the extra capacity arrives gradually.

Time works differently too. Kafka Streams has no watermarks. Instead, each task tracks **stream time**: data-driven time that, per the core concepts docs, "will only advance when a new record arrives". Kafka Streams discards a windowed record if "the current stream time is greater than the end of the window plus the grace period". So a task that receives no records keeps its windows open. An idle input holds a Flink watermark in much the same way (lesson 8).

But stream time is a per-task maximum, not a minimum over partitions. So one quiet partition does not stall the rest of the application. Exactly-once uses the transactions of lesson 13, with `processing.guarantee=exactly_once_v2`. This mode commits every 100 ms by default. Exactly-once in Kafka Streams covers Kafka-to-Kafka processing only.

Here are Flink and Kafka Streams side by side, from an operations view:

- **Deployment**: Flink runs as a cluster (JobManager, TaskManagers). Kafka Streams is a library inside your service, deployed like any other service.
- **Parallelism cap**: in Flink, the cap is the max parallelism, which is the number of key groups (lesson 10). In Kafka Streams, the cap is the number of tasks, set by input partition counts.
- **Recovery**: Flink restores from the last completed checkpoint in durable storage and rewinds its sources (lesson 11). Kafka Streams replays changelog topics, or switches to a standby.
- **Exactly-once scope**: Flink adds two-phase-commit sinks to other systems (lesson 14). Kafka Streams covers Kafka to Kafka.
- **Sources and sinks**: Flink has many connectors. Kafka Streams reads and writes Kafka only (other systems go through Kafka Connect).
- **Time**: Flink uses watermarks with idleness. Kafka Streams uses per-task stream time and grace periods.

> **warn:** Kafka Streams derives internal topic and store names from `application.id`. Unless you name operators, it also uses generated operator names. The config docs advise you to change `application.id` on an update, unless you want to reuse existing internal topics and state. The setting `ensure.explicit.internal.resource.naming` makes the app refuse to start with generated names. So a topology change cannot silently orphan state.

> **key:** Kafka Streams is a library. Instances with one application.id share work as one consumer group. Tasks (one per sub-topology partition) are the unit of parallelism, and threads run them. Repartition topics cut the topology where keys change. Each store is a local RocksDB store, and a compacted changelog backs it. Standby replicas turn a long changelog replay into a short catch-up.

**Quiz:** An app reads a 6-partition topic. It re-keys records with selectKey and aggregates them through a repartition topic of 6 partitions. The app runs on 4 instances with 4 threads each. How many threads have work?
A. 6, one per input partition
B. 12: there are 2 sub-topologies with 6 tasks each, and 16 threads to run them
C. 16, every thread
D. 4, one per instance

*Answer:* B. 12: there are 2 sub-topologies with 6 tasks each, and 16 threads to run them. The repartition topic splits the topology into two sub-topologies. Each sub-topology has one task per partition, so there are 12 tasks. With 16 threads, 4 stay idle. The number of tasks caps parallelism, not the input topic alone.

**Quiz:** An instance crashes. One stateful task of a Kafka Streams app is then down for 20 minutes, while processing continues elsewhere. What most directly shortens this outage?
A. Raise commit.interval.ms
B. Add input partitions
C. Use mapValues instead of map
D. Set num.standby.replicas to 1 so the task fails over to an instance that keeps a near caught-up copy of its store

*Answer:* D. Set num.standby.replicas to 1 so the task fails over to an instance that keeps a near caught-up copy of its store. The 20 minutes are changelog replay to rebuild the store. A standby reads the changelog continuously, so its copy stays current. Failover then needs only a short catch-up. The standby doubles local disk and needs an extra instance.

**Quiz:** Which change removes a repartition topic from a topology that does `stream.map((k, v) -> KeyValue.pair(k, v.trim())).groupByKey().count()`?
A. Replace map with mapValues, since the key does not change
B. Replace groupByKey with groupBy
C. Add a standby replica
D. Raise repartition.purge.interval.ms

*Answer:* A. Replace map with mapValues, since the key does not change. The map operation may change the key. So Kafka Streams marks the stream for repartitioning, and groupByKey then goes through a repartition topic. The mapValues operation guarantees that the key does not change, so Kafka Streams needs no repartition. The groupBy operation always re-keys.

## Lesson 17: Streaming SQL: dynamic tables, changelogs and joins

Many Flink jobs do not use the DataStream API at all. They use SQL, or the Table API, which is the SQL equivalent embedded in Java and Python. Take this query on a `clicks` table that a Kafka topic feeds:

```
SELECT user, COUNT(url) AS cnt FROM clicks GROUP BY user;
```

In a database, the query reads a finite table and stops. On a stream, the input never ends, so the query never ends either. Flink's docs explain the trick with an old database idea, the **materialized view**. A materialized view is a stored query result that stays up to date as its base tables change. A table is the result of a stream of INSERT, UPDATE and DELETE changes, called a **changelog**. A streaming query is a view that Flink maintains from the changelogs of its inputs.

Flink calls the moving inputs and outputs **dynamic tables**. A query over dynamic tables is a **continuous query**: it "never terminates and produces dynamic results - another dynamic table". One guarantee makes this real SQL and not an approximation. A continuous query's output "is always semantically equivalent to the result of the same query executed in batch mode on a snapshot of the input tables".

The [dynamic tables docs](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/sql-table-concepts/dynamic_tables/) describe three steps:

1. A stream becomes a dynamic table, with each record as an INSERT.
2. The continuous query turns that table into a result table.
3. The result table becomes a stream again, by encoding its changes.

Dynamic tables are logical. Flink keeps only the state that the query needs, not every row.

**Animation: Stream to table, continuous query, table to stream**
1. Each Kafka record becomes an INSERT into the dynamic table clicks. Nothing is materialized: the table is a way to read the stream.
2. The continuous query updates its result for every change. To do so it keeps state, here one count per user, which grows with the number of users.
3. The result table is turned back into a stream of changes for a sink: inserts, and updates that withdraw an old row and add a new one.

A change carries a **row kind**, printed as a prefix. The [changelog docs](https://nightlies.apache.org/flink/flink-docs-stable/docs/sql/reference/queries/changelog/) list four row kinds: INSERT (+I), UPDATE_BEFORE (-U), UPDATE_AFTER (+U) and DELETE (-D).

Take the clicks Mary, Bob, Mary, Liz. The count query emits +I[Mary,1], then +I[Bob,1]. Next it emits -U[Mary,1] +U[Mary,2] to replace Mary's row, and then +I[Liz,1]. A -U is a retraction, as in the accumulating-and-retracting mode of lesson 9.

It matters whether a query updates its results. A plain GROUP BY is an **update query**. A windowed aggregation with a windowing table-valued function (TVF), such as TUMBLE, is an **append query**. The [window aggregation docs](https://nightlies.apache.org/flink/flink-docs-stable/docs/sql/reference/queries/window-agg/) say it emits no intermediate results, "only a final result", at the window's end. Then it purges the state of that window.

**Animation: Changelog of two stacked GROUP BY queries**
1. q1 counts clicks per user; q2 reads q1 and counts users per cnt value. Mary clicks: q1 inserts [Mary,1], q2 inserts [1,1].
2. Bob clicks: q1 inserts [Bob,1], and q2 replaces its row for cnt 1, sending -U[1,1] +U[1,2] downstream.
3. Mary clicks again. q1 retracts [Mary,1] and adds [Mary,2]. q2 applies both: cnt 1 goes from 2 to 1 users, and cnt 2 gets its first user.
4. Liz clicks: +I[Liz,1]. Final q2: two users with 1 click, one with 2, three in all, which is what a batch query on the same four clicks returns.

**Predict:** Suppose q2 ignored -U rows and applied only the +I and +U rows from q1. What would q2 report for the four clicks?

*Answer:* cnt 1: 3 users (Mary, Bob, Liz) and cnt 2: 1 user (Mary). That is **4 users where there are 3**. q2 counts Mary in both buckets, because q2 never withdrew their old row. This is the tier example of lesson 9, in SQL. When a query groups an updated result again by a different key, the retraction is what keeps the downstream aggregate correct.

```
from collections import defaultdict
# q1: SELECT user, COUNT(*) AS cnt FROM clicks GROUP BY user
counts, q1 = {}, []
for u in ["Mary", "Bob", "Mary", "Liz"]:
    if u in counts:
        q1.append(("-U", u, counts[u])); counts[u] += 1
        q1.append(("+U", u, counts[u]))
    else:
        counts[u] = 1; q1.append(("+I", u, 1))
print("q1:", " ".join(f"{k}[{u},{c}]" for k, u, c in q1))

# q2: SELECT cnt, COUNT(*) AS users FROM q1 GROUP BY cnt
def q2(changes, honor_retractions=True):
    users, out = defaultdict(int), []
    for kind, u, c in changes:
        if kind == "-U" and not honor_retractions:
            continue
        old = users[c]
        users[c] += -1 if kind in ("-U", "-D") else 1
        new = users[c]
        if old == 0: out.append(f"+I[{c},{new}]")
        elif new == 0: out.append(f"-D[{c},{old}]")
        else: out += [f"-U[{c},{old}]", f"+U[{c},{new}]"]
    return {k: v for k, v in users.items() if v}, out

final, out = q2(q1)
print("q2:", " ".join(out))
print("final:", final, "| ignoring -U:", q2(q1, False)[0])
```
*Here are the two queries as plain Python. q1 emits a retract changelog, and q2 applies it twice: once honoring -U rows and once ignoring them.*

Output:

```
q1: +I[Mary,1] +I[Bob,1] -U[Mary,1] +U[Mary,2] +I[Liz,1]
q2: +I[1,1] -U[1,1] +U[1,2] -U[1,2] +U[1,1] +I[2,1] -U[1,1] +U[1,2]
final: {1: 2, 2: 1} | ignoring -U: {1: 3, 2: 1}
```

The dynamic tables docs name two encodings for a sink. A **retract stream** sends an update as a retraction plus an addition, as above. An **upsert stream** needs a unique key. It sends an update as one message, so q1 becomes (Mary,1), (Bob,1), (Mary,2), (Liz,1), keyed by user.

The [upsert-kafka connector](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/table/upsert-kafka/) writes inserts and updates as normal records. It writes deletes as **tombstones**, and it partitions records by the primary key. The result is a compacted topic: the stream-table duality of lesson 6, made concrete.

Updates cost state. To emit -U[Mary,1], the query must remember Mary's count forever. The docs warn that with unregistered users, the number of counts to keep can grow without bound. They also warn that some queries, such as a RANK over all users, would rewrite many result rows for each input row.

The guard is **idle state retention**: `table.exec.state.ttl` drops state that has had no update for a given time. Its default, 0, means never. The [config docs](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/config/) say clearing happens "at some time after" the state became idle. The SQL joins docs warn that a TTL "might affect the correctness of the query result". A user whose count expired starts again at 1.

Joins feel this cost most. A **regular join**, such as `Orders JOIN Product ON ...`, accepts inputs that update. In the docs' words, "any new record, or changes to either side of the join, are visible and affect the entirety of the join result". The price: the join must "keep both sides of the join input in Flink state forever".

Take the 2,000 orders/s at 200 bytes from lesson 15. They add 2,000 x 200 x 86,400 = 34.56 GB of order state per day. That is about 1.04 TB after 30 days.

Here are the remedies, in order of preference:

1. An **interval join**. It works only on append-only inputs with time attributes. These limits let Flink drop rows once the watermark passes their bound (360 MB at a 15 minute bound).
2. A TTL, globally or per input with the `STATE_TTL` hint (for example `/*+ STATE_TTL('o'='3d', 'l'='1d') */`).
3. A temporal join.

**Animation: Order-side join state at 2,000 orders/s, 200 bytes each (GB)**
1. After one day, a regular join without TTL holds every order seen: 34.56 GB. With a 1 day TTL it holds the same, then stops growing. The interval join holds 15 minutes: 0.36 GB.
2. After 30 days the regular join without TTL holds 1,036.8 GB and is still growing; the other two are unchanged. Simplified: raw row bytes only, no per-entry overhead.

A **temporal join** answers the question "what was the value then?". The probe side (orders) looks up the version of a **versioned table** (currency rates) that was valid at the order's time. The join uses SQL:2011 syntax:

```
SELECT o.id, o.price * r.rate
FROM orders AS o
JOIN rates FOR SYSTEM_TIME AS OF o.order_time AS r
  ON o.currency = r.currency;
```

For an event-time temporal join, the docs require two things. The versioned table needs a primary key inside the join condition, and both sides need watermarks. Flink drops probe rows that arrive behind the watermark.

Unlike a regular join, earlier results "will not be affected despite the changes on the build side". Flink keeps only the versions that it still needs, so it cleans up old ones. A processing-time temporal join uses the latest value instead, and its result "is not deterministic".

**Animation: EUR rate versions and two orders (minutes after 11:45)**
1. The EUR rate is 1.14 from 11:50 and 1.10 from 12:05. Order o1 (11.11 EUR) is placed at 12:00, order o2 (12.51 EUR) at 12:06.
2. Temporal join: each order uses the version valid at its own time. o1: 11.11 x 1.14 = 12.67 USD; o2: 12.51 x 1.10 = 13.76 USD. The 12:05 update does not touch o1's result.
3. Regular join on currency: when the rate changes at 12:05, o1 is joined again with the new row and restated: -U[o1, 12.67] +U[o1, 12.22]. Right for "value at today's rate", wrong for an invoice.

> **warn:** A TTL on a regular join is a correctness trade, not a performance setting. Flink drops a product row that stays idle longer than the TTL. A later order for that product finds no match. An inner join silently drops the order, and an outer join pads it with nulls. Prefer an interval join or a temporal join when the business question has a time bound.

> **key:** Streaming SQL maintains a materialized view. The inputs are dynamic tables, a continuous query processes them, and the output is a changelog (+I, -U, +U, -D). Window TVF aggregations append final rows. Regular aggregations and joins emit updates, and they keep state until a TTL drops it. Temporal joins read the version that was valid at the time of each row. Sinks need either retraction support or a unique key for upserts.

**Quiz:** Which query produces an append-only changelog (only +I rows) on an unbounded clicks stream?
A. SELECT user, COUNT(*) FROM clicks GROUP BY user
B. A regular join of clicks with an updating users table
C. SELECT user, MAX(cTime) FROM clicks GROUP BY user
D. SELECT window_start, user, COUNT(*) FROM TABLE(TUMBLE(TABLE clicks, DESCRIPTOR(cTime), INTERVAL '1' HOUR)) GROUP BY window_start, window_end, user

*Answer:* D. SELECT window_start, user, COUNT(*) FROM TABLE(TUMBLE(TABLE clicks, DESCRIPTOR(cTime), INTERVAL '1' HOUR)) GROUP BY window_start, window_end, user. A window TVF aggregation emits one final row per window and key when the window ends. Then it purges its state. Plain GROUP BY aggregates update earlier rows (-U, +U). A regular join with an updating input restates its results.

**Quiz:** Invoices must convert each order at the exchange rate that was valid at the order's time. The invoices must never change afterwards. Which join fits?
A. A regular join on currency
B. An event-time temporal join with FOR SYSTEM_TIME AS OF o.order_time against a versioned rates table
C. A processing-time temporal join against a lookup table
D. An interval join with a 1 hour bound

*Answer:* B. An event-time temporal join with FOR SYSTEM_TIME AS OF o.order_time against a versioned rates table. The event-time temporal join picks the version that was valid at the order's time. It does not restate results when rates change. A regular join restates results (-U, +U) on every rate change. A processing-time lookup depends on arrival time. An interval join pairs rows by time distance, not by validity.

**Quiz:** A Flink SQL job with a regular join of orders and shipments has run for months. Its state keeps growing, and checkpoints slow down. What is the most targeted fix?
A. Raise parallelism only
B. Switch to processing time
C. Rewrite as an interval join on order and ship time (shipments arrive within a known bound), or set a STATE_TTL per input, accepting that very late matches are lost
D. Use an upsert sink

*Answer:* C. Rewrite as an interval join on order and ship time (shipments arrive within a known bound), or set a STATE_TTL per input, accepting that very late matches are lost. A regular join keeps both inputs forever. An interval join lets the watermark clean the state. A TTL bounds the state, at a correctness cost. More parallelism spreads the same growing state, and the sink does not change join state.

## Lesson 18: Build it: crash, replay and three sinks in Python

Now we put the pieces into one small program that you can run. Ten orders sit in a log. Each order has an order id, the minute it happened and an amount. A stateful operator sums revenue per minute. It emits the total for a minute when the first order of a later minute arrives.

This is an event-time window with a perfect watermark, because the toy log is in order. Every 4 records, the operator checkpoints: it saves its position and its state. Then the operator crashes once, immediately before it reads offset 7. It recovers from the last checkpoint.

We run the program against three sinks:

- a plain append sink
- an idempotent upsert sink
- a two-phase commit sink that publishes only at checkpoints

```
import copy
# offset -> (order id, minute, amount)
LOG = [("o1",0,5),("o2",0,7),("o3",0,3),("o4",1,4),("o5",1,6),
       ("o6",1,2),("o7",2,8),("o8",2,1),("o9",3,9),("o10",3,4)]

class Append:                 # plain INSERT: every emit is a new row
    def __init__(s): s.rows = []
    def emit(s, k, v): s.rows.append((k, v))
    def view(s): return s.rows

class Upsert:                 # write by key: replay overwrites
    def __init__(s): s.rows = {}
    def emit(s, k, v): s.rows[k] = v
    def view(s): return sorted(s.rows.items())

class TwoPhase:               # stage writes, publish on checkpoint
    def __init__(s): s.done, s.open = [], []
    def emit(s, k, v): s.open.append((k, v))
    def pre_commit(s): s.ready, s.open = s.open, []
    def commit(s): s.done += s.ready; s.ready = []
    def abort(s): s.open = []
    def view(s): return s.done
```
*sinks.py: the log and three sink strategies.*

The run loop below is the whole engine. The loop processes each record and maybe emits a finished minute. Every 4 records, it checkpoints by deep-copying the state. A crash does three things:

1. It throws away everything in memory.
2. It tells the sink to abort its open transaction.
3. It restores the snapshot, which rewinds the read position.

The rewind works exactly like a Flink restore that rewinds Kafka offsets. At the end of input, the loop emits the last open minute and takes a final checkpoint. Flink does the same when a bounded input ends.

```
from sinks import *

def run(sink, crash_at=None, every=4):
    snap = {"next": 0, "state": {}, "cur": None}
    st = copy.deepcopy(snap)
    off = 0
    while off < len(LOG):
        if off == crash_at:                     # crash: lose memory
            crash_at = None
            if isinstance(sink, TwoPhase): sink.abort()
            st = copy.deepcopy(snap); off = st["next"]
            continue
        oid, minute, amt = LOG[off]
        if st["cur"] is not None and minute > st["cur"]:
            sink.emit(st["cur"], st["state"].pop(st["cur"]))
        st["cur"] = minute
        st["state"][minute] = st["state"].get(minute, 0) + amt
        off += 1
        if off % every == 0:                    # checkpoint
            st["next"] = off
            if isinstance(sink, TwoPhase): sink.pre_commit()
            snap = copy.deepcopy(st)
            if isinstance(sink, TwoPhase): sink.commit()
    sink.emit(st["cur"], st["state"].pop(st["cur"]))  # end of input
    if isinstance(sink, TwoPhase): sink.pre_commit(); sink.commit()
    return sink.view()

for S in (Append, Upsert, TwoPhase):
    print(S.__name__.ljust(8), "no crash:", run(S()))
    print(S.__name__.ljust(8), "crash@7: ", run(S(), crash_at=7))
```
*run.py: the engine loop, with checkpoints and one injected crash.*

```
Append   no crash: [(0, 15), (1, 12), (2, 9), (3, 13)]
Append   crash@7:  [(0, 15), (1, 12), (1, 12), (2, 9), (3, 13)]
Upsert   no crash: [(0, 15), (1, 12), (2, 9), (3, 13)]
Upsert   crash@7:  [(0, 15), (1, 12), (2, 9), (3, 13)]
TwoPhase no crash: [(0, 15), (1, 12), (2, 9), (3, 13)]
TwoPhase crash@7:  [(0, 15), (1, 12), (2, 9), (3, 13)]
```
*Output of python3 run.py.*

**Animation: What happened in the crash@7 run**
1. Offsets 0 to 3 are read. Reading offset 3 (minute 1) closes minute 0, so (0, 15) is emitted. The checkpoint after 4 records stores position 4 and minute 1's partial sum, 4.
2. Offsets 4 to 6. Reading offset 6 (minute 2) closes minute 1: the Append sink writes (1, 12) at once; TwoPhase holds it in its open transaction. Then, before offset 7, the crash.
3. Recovery restores position 4 and replays offsets 4 to 6, so minute 1 closes again. Append writes (1, 12) a second time. TwoPhase had aborted its open copy, so it holds only the new one.
4. Offset 7, then the checkpoint at position 8 commits TwoPhase's (1, 12). Offsets 8 and 9 close minute 2, and the end of input closes minute 3 with a final commit. Append ends with 5 rows, TwoPhase with 4.

Read the output against the lessons:

- **Append** is an at-least-once sink. The restore brought back the correct state (minute 1 is still 12). But the sink wrote the output from after the checkpoint twice.
- **Upsert** is the idempotent sink. The replay produced the same value for the same key, and the sink overwrote the old value. Upsert also showed each result as soon as the operator computed it.
- **TwoPhase** is the transactional sink, like `KafkaSink` with `EXACTLY_ONCE`. Its output is correct, but each result waits for the next checkpoint. Instrument the no-crash run to see the delay. Minute 1 becomes visible after offset 7 instead of offset 6. Minute 2 becomes visible at the end of input instead of after offset 8.

We simplified the example on purpose:

- one operator, no parallelism and no barriers
- an in-order log
- state saved in memory instead of durable storage
- a commit that cannot fail between pre-commit and commit

**Predict:** Rerun with `crash_at=9` instead of 7. Which sinks finish with wrong output?

*Answer:* Only **Append**.

The last checkpoint before offset 9 is at position 8, which the operator took immediately before it read offset 8. Reading offset 8 (minute 3) closed minute 2 and emitted (2, 9). The crash rewinds to position 8, so the operator reads offset 8 again and emits (2, 9) a second time. Append ends with `[(0, 15), (1, 12), (2, 9), (2, 9), (3, 13)]`. Upsert overwrites, and TwoPhase had aborted the first copy, so both still show four correct rows.

**Predict:** Suppose the operator stamped each result with the wall-clock time of emission, and the Upsert key were (minute, emit_time). What would the crash@7 run produce?

*Answer:* Two rows for minute 1 again. The replayed result gets a new emit_time, so the key differs. The upsert then inserts a new row instead of overwriting the old one. Idempotent sinks need **deterministic keys**: keys derived from event data (here, the minute), never from processing time.

> **key:** The whole course fits in one loop. The loop needs a replayable log, and state snapshotted together with the read position. It also needs a sink that either commits with the snapshot or overwrites by a deterministic key. Remove any one of these parts, and a single crash shows up in the output.

**Quiz:** In the no-crash run, minute 1's total is visible in the Upsert sink right after the operator reads offset 6. In the TwoPhase sink, the total is visible only after offset 7. Why?
A. TwoPhase recomputes the total
B. TwoPhase publishes only when a checkpoint covering the result completes, and the next checkpoint comes after 8 records, that is after offset 7
C. Upsert skips the checkpoint
D. The log delivers offset 6 twice

*Answer:* B. TwoPhase publishes only when a checkpoint covering the result completes, and the next checkpoint comes after 8 records, that is after offset 7. A transactional sink trades latency for correctness. Output produced between checkpoints stays in the open transaction until the next checkpoint completes. The exactly-once lesson modeled the same visibility delay as half an interval plus checkpoint time.

## Sources

- [Apache Kafka documentation: Design](https://kafka.apache.org/44/design/design/)
- [Apache Kafka documentation: Log (implementation)](https://kafka.apache.org/44/implementation/log/)
- [Apache Kafka documentation: Topic configs](https://kafka.apache.org/44/configuration/topic-configs/)
- [Apache Kafka documentation: Producer configs](https://kafka.apache.org/44/configuration/producer-configs/)
- [Apache Kafka documentation: Consumer configs](https://kafka.apache.org/44/configuration/consumer-configs/)
- [Apache Kafka documentation: Consumer rebalance protocol](https://kafka.apache.org/44/operations/consumer-rebalance-protocol/)
- [Apache Kafka source: Utils.murmur2 and BuiltInPartitioner](https://github.com/apache/kafka/blob/trunk/clients/src/main/java/org/apache/kafka/clients/producer/internals/BuiltInPartitioner.java)
- [KIP-98: Exactly Once Delivery and Transactional Messaging](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging)
- [KIP-447: Producer scalability for exactly once semantics](https://cwiki.apache.org/confluence/display/KAFKA/KIP-447%3A+Producer+scalability+for+exactly+once+semantics)
- [KIP-848: The Next Generation of the Consumer Rebalance Protocol](https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol)
- [Kafka Streams: core concepts (stream-table duality, processing guarantees)](https://kafka.apache.org/44/streams/core-concepts/)
- [Kafka Streams DSL: joins and co-partitioning](https://kafka.apache.org/44/streams/developer-guide/dsl-api/)
- [Akidau et al., The Dataflow Model (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf)
- [Carbone et al., Lightweight Asynchronous Snapshots for Distributed Dataflows (arXiv 1506.08603)](https://arxiv.org/abs/1506.08603)
- [Apache Flink: Stateful stream processing (barriers, alignment, key groups)](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/)
- [Apache Flink: Generating watermarks (idleness, alignment, Kafka)](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/event-time/generating_watermarks/)
- [Apache Flink: State backends](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/state_backends/)
- [Apache Flink: Checkpointing under backpressure](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/checkpointing_under_backpressure/)
- [Apache Flink: Kafka connector (delivery guarantees)](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/kafka/)
- [Armbrust et al., Structured Streaming (SIGMOD 2018)](https://people.eecs.berkeley.edu/~matei/papers/2018/sigmod_structured_streaming.pdf)
- [Apache Flink: Windows (triggers, allowed lateness, late firings)](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/)
- [Apache Flink: Dynamic tables and continuous queries](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/sql-table-concepts/dynamic_tables/)
- [Apache Flink SQL: Joins (regular, interval, temporal)](https://nightlies.apache.org/flink/flink-docs-stable/docs/sql/reference/queries/joins/)
- [Kafka Streams: Architecture (tasks, threads, state, fault tolerance)](https://kafka.apache.org/44/streams/architecture/)
