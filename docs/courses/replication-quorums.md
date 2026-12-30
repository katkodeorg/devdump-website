# Replication and quorums: N, R, W and what they really buy you

How copies of data stay useful when machines fail: log shipping and new followers, failover and fencing, R + W > N, quorum latency, sloppy quorums and repair, siblings and DVVs, multi-leader and chains.

Storage, I/O and distributed · Core · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/replication-quorums

Why it matters: Replicas ship logs and order writes with clocks.

Prerequisites: [fsync, write-ahead logs and group commit](https://devdump.katkode.com/courses/fsync-wal-group-commit.md), [Clocks: Lamport, vector and hybrid logical clocks](https://devdump.katkode.com/courses/lamport-hybrid-logical-clocks.md)

## What you will learn

- Explain what an asynchronous follower can lose on failover and what synchronous or quorum commit costs in latency
- Compare statement, physical and logical replication records, and plan how a new follower catches up from a base backup
- Trace a failover and use epochs, fencing tokens and log truncation to prevent split brain
- Use R + W > N to decide whether a read must overlap the latest write, and compute stale-read odds when it does not
- Compute how waiting for the k-th fastest of N replicas shapes tail latency
- Trace sloppy quorums, hinted handoff, read repair and tombstones, and say when they break the overlap guarantee
- Choose between last-write-wins, version vectors and dotted version vectors, and predict when siblings pile up
- Compare single-leader, leaderless, multi-leader and chain replication by who orders writes and what failures cost

## Lesson 1: Leader replication: when is a commit really safe?

**Replication** means keeping a copy of the same data on several machines, called **replicas**. You do it for three reasons: to survive a machine dying (durability), to keep serving when one is unreachable (availability), and to spread reads over more machines (read scaling).

The simplest design is **leader-based replication**: one replica, the **leader** (or primary), accepts all writes. It appends each change to its write-ahead log, flushes it (you know this from the fsync and WAL course), and streams the log records to the **followers** (standbys), which replay them in the same order.

The key design question is *when the leader tells the client "committed"*.

- **Asynchronous**: as soon as its own WAL is flushed. Followers catch up later.
- **Synchronous**: only after one or more followers confirm they also have the record.

PostgreSQL streaming replication is asynchronous by default. Its docs are blunt about the cost: if the primary crashes, transactions that committed but were not yet replicated are lost, and the amount lost is proportional to the replication delay at failover.

**Animation: An asynchronous follower loses an acknowledged commit**
1. The client inserts order 42. The leader appends it to its WAL and flushes the WAL to its own disk.
2. Asynchronous mode: the leader replies right away. The client now believes order 42 is durable.
3. The leader starts streaming the record, but it crashes before the follower receives it.
4. The follower is promoted to leader. It never saw order 42, so an acknowledged commit is gone. Synchronous mode exists to close exactly this window.

PostgreSQL lets you choose how many standbys a commit waits for with `synchronous_standby_names`:

- `FIRST 2 (s1, s2, s3)` waits for the two highest-priority connected standbys in list order.
- `ANY 2 (s1, s2, s3)` waits for **any** two of the three to reply. This is a **quorum commit**: the fastest replies win.

A second setting, `synchronous_commit`, says *how far* each standby must get: `remote_write` (written to the standby's OS, not yet flushed), `on` (flushed to the standby's disk, the default) or `remote_apply` (replayed, so the change is visible to queries on the standby).

**Predict:** Simplified model: the leader flushes its WAL in 0.5 ms, then ships it. A near follower F1 is 0.5 ms away one way, a far follower F2 is 2 ms away, and each follower flushes in 0.5 ms. When does a commit return under async, ANY 1 and ANY 2?

*Answer:* Async returns at **0.5 ms** (local flush only). F1's ack arrives at 0.5 + 0.5 + 0.5 + 0.5 = **2.0 ms**, F2's at 0.5 + 2 + 0.5 + 2 = **5.0 ms**. So ANY 1 commits at 2.0 ms and ANY 2 at 5.0 ms. Waiting for more copies means waiting for slower ones.

**Animation: Commit latency: async vs ANY 1 vs ANY 2 (simplified model)**
1. Async: the leader flushes its WAL (0 to 0.5 ms) and acknowledges. The followers receive the record later; a crash before then loses it.
2. ANY 1 (F1, F2): commit waits for the first standby flush to be acknowledged. F1's ack lands at 2.0 ms, so commit takes 2.0 ms and the record now survives losing the leader, as long as failover promotes F1.
3. ANY 2: commit waits for both acks, so the far follower sets the pace at 5.0 ms. You survive losing the leader plus one follower, at 2.5 times the ANY 1 latency.
4. F1 is down and the policy is ANY 1. The commit still succeeds, but now it waits for F2: 5.0 ms. Quorum commit keeps you available, and latency jumps to the next-fastest replica. Simplified: real WAL streaming is continuous, not one record at a time.

> **warn:** Synchronous does not mean "followers are always up to date for reads". With `synchronous_commit = on` the standby has *flushed* the record but may not have *replayed* it yet, so a query on that standby can still miss it. Only `remote_apply` waits until the change is visible on the standby, and the docs warn it causes much larger commit delays.

> **key:** A commit is only as safe as the set of machines that had it when the client was told "ok". Every replication knob is a choice of *how many* and *which* machines that set must include, paid for in commit latency.

Two things this lesson treated as a black box come next. Lesson 2 opens the log itself: what a replication record contains and how a brand-new follower is built from a running leader. Lesson 3 covers promotion: someone, whether an operator, an external failover tool or a consensus protocol, has to decide that the leader is dead, pick which follower takes over, and stop the old leader from accepting writes.

**Quiz:** A team runs PostgreSQL with `synchronous_standby_names = 'ANY 1 (s1, s2)'` and `synchronous_commit = on`. Which failure can still lose an acknowledged commit?
A. The primary crashes and the standby that acknowledged is promoted
B. The primary and the one standby that acknowledged both lose their disks at the same time
C. One standby is down for maintenance while the primary keeps running
D. The primary crashes before replying, after both standbys flushed the record

*Answer:* B. The primary and the one standby that acknowledged both lose their disks at the same time. With `on`, the commit returns only after one standby flushed the record. Losing the primary alone is survivable if you promote that standby. Losing both machines that held the record loses it. A down standby just makes commits wait for the other one, and a commit that never got its reply was never acknowledged.

**Quiz:** A web app writes a profile update to the primary, then immediately reads it from a synchronous standby configured with `synchronous_commit = on`. Users sometimes see the old profile. Why?
A. The standby is asynchronous despite the setting
B. Synchronous replication only applies to DDL (data definition language: schema-changing) statements
C. The standby flushed the WAL record but had not yet replayed it when the read arrived
D. The primary acknowledged before flushing its own WAL

*Answer:* C. The standby flushed the WAL record but had not yet replayed it when the read arrived. `on` waits for the standby to flush the commit record to disk, not to apply it. Replay is a separate step, so a read can arrive in between. `remote_apply` closes that gap at a higher commit latency, or the app can read its own writes from the primary.

## Lesson 2: What travels down the wire: log formats and building a new follower

Lesson 1 said the leader streams its log and followers replay it. But what exactly is in a replication record? Take one statement:

`UPDATE coupons SET code = UUID() WHERE id = 7`

There are three ways to ship it, and they differ in what the follower must recompute:

- **Statement-based**: send the SQL text and let the follower run it again.
- **Physical** (WAL shipping): send the bytes the leader changed on its disk pages.
- **Logical** (row-based): send the resulting row change, such as "row with id 7: code is now 'f3a9...'".

**Animation: One UPDATE, three kinds of replication record**
1. The leader executes one UPDATE. Its UUID() call produced the value 'f3a9' (shortened). What it ships to followers depends on the replication format.
2. Statement-based: ship the SQL text. The follower calls UUID() itself and gets a different value, so the copies silently diverge. MySQL lists UUID() and RAND() as unsafe for this format.
3. Physical: ship the changed bytes of the heap and index pages. Replay is exact, but the follower must have an identical on-disk layout: same PostgreSQL major version and hardware architecture. Page numbers here are illustrative.
4. Logical: ship the final row values, keyed by the row's identity (usually the primary key). Deterministic like physical, but readable by a different version, a different platform, or a change-data-capture (CDC) program that feeds row changes to other systems.

**Statement-based** replication is compact, but any nondeterminism breaks it. MySQL's manual lists functions that cannot be replicated correctly this way, including `UUID()`, `RAND()`, `USER()` and `SYSDATE()`, and calls `UPDATE` or `DELETE` with `LIMIT` but no `ORDER BY` nondeterministic, since the follower may pick different rows. `NOW()` is a common guess but is *not* on the list: the manual says it replicates correctly.

**Row-based** replication (MySQL's name for logical) writes each changed row to the binary log. The manual calls it the safest form, at the cost of more logged data when one statement touches many rows; `binlog_row_image=minimal` reduces that.

PostgreSQL offers the other two. **Streaming replication** is physical: the standby receives WAL records as they are generated and replays them byte for byte. The docs say shipping between different major release levels is in general not possible, and that the hardware architecture must match (32-bit to 64-bit will not work).

**Logical replication** uses a publish and subscribe model. The primary decodes its WAL into row changes with the `pgoutput` plugin, filters them by the **publication** (the set of tables to send), and a **subscription** on the other server applies them in commit order. Its listed uses include replicating between different major versions and different platforms. The cost: schema changes (DDL) and ongoing sequence changes are not replicated, so the subscriber's schema is kept in sync by hand.

**Quiz:** A team replicates `INSERT INTO tokens VALUES (RAND())` and `DELETE FROM jobs LIMIT 100` (no ORDER BY). Which format keeps the replica identical to the source?
A. Row-based (logical), because it ships the resulting rows rather than re-running the statements
B. Statement-based, because both statements are short
C. Statement-based, as long as both servers run the same MySQL version
D. Neither: no format can replicate RAND()

*Answer:* A. Row-based (logical), because it ships the resulting rows rather than re-running the statements. Re-running RAND() on the replica draws a new number, and a LIMIT without ORDER BY may delete a different 100 rows. Same version does not fix that. Row-based replication ships the values and rows the source actually produced, so the replica applies exactly the same change.

To talk about lag you need a **replication position**. In PostgreSQL that is a **log sequence number** (LSN): a 64-bit byte offset into the WAL stream, printed as two hexadecimal halves like `16/B374D848`. Subtracting two LSNs gives the bytes of WAL between them (`pg_wal_lsn_diff`). MySQL names a position by binary log file and offset, or by a **GTID** (global transaction identifier) of the form `source_id:transaction_id`.

Lag can also be measured as time. The [pg_stat_replication view](https://www.postgresql.org/docs/current/monitoring-stats.html) reports `write_lag`, `flush_lag` and `replay_lag`: the time from the primary flushing recent WAL locally until it hears the standby has written, flushed, or applied it. These map onto the `remote_write`, `on` and `remote_apply` levels of lesson 1.

```
def lsn_to_int(lsn):
    # PostgreSQL prints a 64-bit WAL byte position as two hex halves: "hi/lo"
    hi, lo = lsn.split("/")
    return (int(hi, 16) << 32) + int(lo, 16)

primary = "16/B374D848"   # pg_current_wal_lsn() on the primary
replica = "16/B2F0A000"   # replay_lsn of the standby in pg_stat_replication
lag = lsn_to_int(primary) - lsn_to_int(replica)
print(lag, "bytes =", round(lag / 2**20, 2), "MiB of WAL not yet replayed")
```
*Byte lag from two LSNs. Output: 8665160 bytes = 8.26 MiB of WAL not yet replayed. Inside PostgreSQL the same number is pg_wal_lsn_diff(primary, replica).*

Now the operational question: how do you add a follower to a leader that never stops taking writes? You cannot copy the data directory and hope, because files change while you copy them. PostgreSQL's answer is a **base backup** plus the WAL from its start:

1. `pg_basebackup` copies the running cluster over a replication connection without affecting other clients. Online backups always start at a checkpoint, and the backup records its starting WAL location (in the `backup_label` file).
2. The copy is internally inconsistent, since pages changed mid-copy. That is fine: replaying WAL from the starting location repairs it, as in crash recovery.
3. With `-X stream` (the default) it streams WAL in parallel through a second connection, using a temporary replication slot so the primary keeps the needed WAL. `-R` writes `standby.signal` and the connection settings so the copy starts as a standby.
4. The standby replays from the start location, then keeps streaming.

**Predict:** Simplified model: the leader writes 10 MB/s of WAL and the base backup takes 60 minutes, so 36,000 MB of WAL piles up for the new follower to replay. How long does catching up take if it replays at 30 MB/s, at 15 MB/s, and at 8 MB/s?

*Answer:* The backlog shrinks at (replay rate minus write rate), because new WAL keeps arriving. At 30 MB/s it shrinks 20 MB/s: 36,000 / 20 = **1,800 s, 30 minutes**. At 15 MB/s it shrinks 5 MB/s: **7,200 s, 2 hours**. At 8 MB/s it *grows* 2 MB/s and the follower **never catches up**: an hour later it is 43,200 MB behind. A follower must replay faster than the leader writes, with headroom.

**Animation: New follower's replay backlog over time (simplified model)**
1. During the 60-minute copy the follower replays nothing, so WAL piles up: 10 MB/s for 3,600 s is 36 GB. Replay at 30 MB/s then drains it in 30 minutes, caught up at minute 90.
2. Replay at 15 MB/s: the backlog only shrinks by 5 MB/s, so catch-up ends at minute 180. Halving the replay rate quadrupled the catch-up time.
3. Replay at 8 MB/s is slower than the 10 MB/s write rate: the backlog grows forever. Simplified: real write rates vary, and a busy follower serving queries replays more slowly.

> **warn:** The primary must keep the WAL a lagging follower still needs. Without a replication slot or `wal_keep_size`, it may recycle old segments, and the docs say the standby must then be reinitialized from a new base backup. With a slot, the opposite risk appears: a dead follower makes the primary retain WAL until `pg_wal` fills, which `max_slot_wal_keep_size` caps.

**Quiz:** A base backup starts at 10:00, when the primary's WAL position is 5/1000000, and finishes at 11:00, when the position is 5/9000000. From which position must the new standby start replaying WAL?
A. 5/9000000, the position when the backup finished
B. Whatever the primary's position is when the standby first connects
C. Only the WAL written after 11:00
D. 5/1000000, the starting location recorded with the backup

*Answer:* D. 5/1000000, the starting location recorded with the backup. Files were copied over an hour while they changed, so the copy is only consistent once WAL from the backup's starting checkpoint is replayed over it. That starting location is recorded in backup_label. Starting later would skip changes that some copied pages never received.

**Quiz:** Which replication format lets you upgrade from PostgreSQL major version 17 to 18 by replicating into a new server and then switching over?
A. Physical streaming replication, since it is exact
B. Logical replication, since it ships row changes rather than on-disk pages
C. Either one, since both read the same WAL
D. Neither: major upgrades always need downtime for a dump and restore

*Answer:* B. Logical replication, since it ships row changes rather than on-disk pages. Physical WAL describes page bytes in one major version's on-disk format, and the docs say shipping between major versions is in general not possible. Logical replication decodes the WAL into row changes, and replicating between major versions is one of its documented uses. Schema and sequences need care, since those are not replicated.

## Lesson 3: Failover: detecting a dead leader, split brain, epochs and fencing

Lesson 1 said "the follower is promoted". Here is what that sentence hides. A leader L has followers F1 and F2, and L stops answering. Someone must decide three things:

1. **Is L really dead?** Or just slow, or cut off from the person asking?
2. **Who replaces it?** Ideally the follower with the most of L's log.
3. **How is L stopped** if it comes back still believing it is the leader?

PostgreSQL's docs are explicit that the database does not provide the software to detect a primary failure and notify the standby; external tools do it, typically with a **heartbeat** (a periodic "I am alive" message) between the servers.

**Detection** uses timeouts, because in an asynchronous network a message can be delayed by any amount: no timeout can tell a dead node from a slow one. A short timeout fails over a leader that was only stalled by a load spike or a long garbage-collection pause, and every needless failover risks the data loss and split brain described below. A long timeout means minutes of no writes after a real crash.

**Choosing** the new leader means picking the follower with the highest received or replayed LSN (lesson 2). With asynchronous replication, whatever that follower had not received is lost, as lesson 1 showed for one commit.

**Predict:** An asynchronous follower runs 300 ms behind a leader that commits 2,000 transactions per second at a steady rate. The leader's disk dies and that follower is promoted. Roughly how many acknowledged commits disappear?

*Answer:* About **600**: 0.3 s x 2,000 commits/s. Every one of them was acknowledged to a client. Lag is usually reported in time (`replay_lag`) or bytes, so this multiplication is how you turn a lag graph into a data-loss budget. Synchronous or quorum commit from lesson 1 is what shrinks this number to zero, paid for in commit latency.

The dangerous case is a leader that was *not* dead. Suppose L was paused or partitioned, F1 was promoted, and then L resumes. Now two nodes accept writes: **split brain**. PostgreSQL's failover docs require a way to tell the old primary it is no longer primary, sometimes called STONITH (shoot the other node in the head), and warn that otherwise both systems think they are primary, which leads to data loss.

The robust fix does not trust the old leader to notice. Each leadership period gets an **epoch** number (Raft, a consensus protocol taught in a later course, calls it a term; Kafka calls it a leader epoch) that only ever increases. Every write carries it, and the storage or followers reject any write with an epoch lower than one they have already seen. Martin Kleppmann's article on distributed locking calls such a number a **fencing token**.

**Animation: Fencing tokens stop a leader that does not know it was replaced**
1. The old leader holds leadership with token 33 and writes with it. Storage remembers the highest token it has accepted: 33.
2. The old leader stalls (a long garbage-collection pause, say). Its lease (leadership granted for a fixed time) expires, and the coordinator makes another node leader with the next token, 34.
3. The new leader writes with token 34. Storage accepts it and now remembers 34.
4. The old leader wakes up still believing it leads and sends a write with token 33. Storage has already seen 34, so it rejects the stale write. Without the check, x=1 would silently overwrite x=2.

> **warn:** Fencing only works if the *receiver* checks the token. Kleppmann's article stresses that the storage service must take an active role, remembering the highest token and rejecting lower ones. A lock or lease alone does not help: the paused leader cannot know its lease expired while it was paused.

A deposed leader can also hold log records nobody else has: writes it accepted after the others stopped hearing from it. Before it rejoins as a follower, those records must be **truncated**, or its log disagrees with the new leader's forever.

Apache Kafka is a replicated log: each partition is a sequence of messages numbered by **offset**, copied from a leader **broker** (server) to follower brokers. Kafka first truncated a restarting follower to its **high watermark** (the last offset it knew was committed). KIP-101 describes how that lost data: a follower that restarted truncated an entry that was in fact committed, then was elected leader before refetching it. The fix stamps every message with the 4-byte **leader epoch**; a returning replica asks the leader where its last epoch ended and truncates only past that point.

**Animation: Truncating a divergent log with leader epochs (KIP-101, scenario 2)**
1. Two brokers, offsets 0 and 1. A has m1 and m2 from leader epoch 0; B's copy of m2 was never flushed. A power outage takes down both.
2. B restarts first and becomes leader in a new epoch, 1. It accepts m3 at offset 1. A's offset 1 now holds a different message: the logs have diverged.
3. A returns as a follower and asks: where does epoch 0 end in your log? B answers offset 1, the first offset of epoch 1. A truncates its orphaned m2 at offset 1.
4. A fetches from offset 1 and the logs match. m2 is gone, which Kafka's contract allows here because every replica crashed. The point is that the replicas agree again rather than holding two lineages.

PostgreSQL has the same problem under a different name. A promotion starts a new **timeline**, and the old primary may have WAL past the point where the timelines forked. [pg_rewind](https://www.postgresql.org/docs/current/app-pgrewind.html) finds the divergence point from the timeline histories and copies only the changed blocks of existing relation files (other files are copied whole), which is much faster than a new base backup for a large cluster. It needs data checksums (the initdb default since PostgreSQL 18) or `wal_log_hints`, and afterwards the old primary replays WAL from the new primary and runs as its standby.

**Animation: GitHub, October 2018: a 43-second partition, a cross-region failover**
1. Normal operation: writes go to primaries in the US East data center and replicate to US West. Orchestrator manages MySQL topologies and failover, and is itself built on Raft.
2. Replacing optical equipment cut the East data center off from the East network hub for 43 seconds. Orchestrator nodes in US West and in an East Coast public cloud formed a Raft quorum and failed clusters over to US West.
3. Connectivity returned and the application sent writes to the new West primaries. East held a few seconds of writes never replicated West, so failing back safely was impossible: two lineages.
4. Service was degraded for 24 hours and 11 minutes. One of the busiest clusters had 954 unreplicated writes to reconcile from binary logs. GitHub's fix: forbid promoting primaries across regions.

Kafka shows that the commit rule and the election rule must be designed together. A message commits once every replica in the **in-sync replica set (ISR)** has it; a producer with `acks=all` waits for that, and `min.insync.replicas` is the smallest ISR allowed to accept such writes. By default, only ISR members can be elected leader. So f + 1 replicas tolerate f failures: any survivor in the ISR holds every committed message.

A majority scheme needs 2f + 1 replicas: commit after f + 1 copies, and elect from any f + 1 survivors, which must include one holding every commit. In return, Kafka's docs note, a majority scheme's latency depends only on the fastest replicas, while the ISR waits for its slowest member. The ISR's catch is that someone must agree on *who is in the ISR*. Kafka's **controller** tracks membership, persists every ISR change in cluster metadata, and elects the next leader from the ISR; if the controller fails, another is elected.

```
# failover.sh, run by a monitor on the standby's host
if ! pg_isready -h primary -t 5; then     # no answer within 5 s
    pg_ctl promote -D /var/lib/pg/data     # standby becomes primary
    ip addr add 10.0.0.10/24 dev eth0      # take over the service IP
fi
```
*A failover script of the kind many teams start with. Read it before the next quiz.*

**Quiz:** What is the most dangerous flaw in the failover script above?
A. Nothing fences the old primary: if it was only slow or cut off from this host, it keeps accepting writes and both servers act as primary
B. The 5-second timeout is too long, so failover is slow
C. pg_ctl promote should run before pg_isready
D. It should use a replication slot

*Answer:* A. Nothing fences the old primary: if it was only slow or cut off from this host, it keeps accepting writes and both servers act as primary. A missed health check from one host cannot distinguish a dead primary from a partition between the two hosts. The script promotes anyway and never stops the old primary or makes its writes fail, which is split brain. Real tools fence (power off, revoke storage access, epoch checks) and decide by quorum rather than from a single observer.

**Quiz:** A Kafka topic has replication factor 3 and `min.insync.replicas=2`, and producers use `acks=all`. Two brokers die at once. What happens to new writes?
A. They succeed on the one remaining broker, since acks=all means all live replicas
B. They succeed, because the producer quietly falls back to waiting for one replica
C. The controller picks a majority of the dead brokers' data
D. They are rejected until a second replica is back in sync, because the ISR is below the floor of 2

*Answer:* D. They are rejected until a second replica is back in sync, because the ISR is below the floor of 2. acks=all waits for every current ISR member, which alone could be just one broker. min.insync.replicas is the floor that refuses such writes, choosing durability over availability. The producer does not quietly lower its acks setting: it gets an error and must retry or give up.

> **key:** Failover is three decisions: detect, choose, fence. Timeouts can only guess at detection, the choice decides what data survives, and fencing with ever-increasing epochs is what makes a wrong guess survivable. Doing all three safely, with a majority agreeing on each new epoch, is the job of consensus: see the *Raft and Paxos consensus* course, which builds leader election on exactly these terms.

## Lesson 4: Leaderless quorums: why R + W > N makes reads overlap writes

Amazon's Dynamo, a key-value store described at SOSP 2007 (the Symposium on Operating Systems Principles) and not the same system as Amazon's later DynamoDB service, took a different route: **no leader**. Each key is stored on **N** replicas, and any of them can take writes. A node handling a request, the **coordinator**, sends it to the replicas and waits for only some replies:

- a write succeeds once **W** replicas acknowledge it;
- a read returns once **R** replicas reply, and the coordinator picks the newest version among them (by version number or timestamp; lesson 7 shows why that choice matters).

The paper calls $R + W > N$ (read size plus write size larger than the replica count) a "quorum-like system". Cassandra, Riak and Voldemort, open-source databases, copied this design, so you will see N, R and W everywhere. Cassandra sets R and W per request with a **consistency level**: `ONE` waits for one replica, `QUORUM` for a majority (2 of 3 when N = 3), `ALL` for all N.

Start tiny. N = 5 replicas hold key `x` at version v1. A write of v2 reaches W = 3 of them. A later read asks R = 3 replicas. Is it possible for all 3 read replicas to have missed the write? There are only 5 replicas, 3 have v2, so only 2 still hold v1. A read of 3 cannot fit inside those 2. It **must** touch at least one replica with v2.

**Animation: N = 5: which reads are forced to see the write?**
1. Five replicas of key x, all at version v1.
2. A write of v2 succeeds after W = 3 acknowledgements (r1, r2, r3). r4 and r5 have not received it yet.
3. Read with R = 3 from r3, r4, r5. $R + W = 6 > 5$, so the sets share r3. The coordinator sees v1 and v2 and returns the newer v2.
4. Read with R = 2 from r4, r5. R + W = 5 is not greater than N, so the read can land entirely on replicas that missed the write. It returns stale v1.

$$
|R \cap W| \;\ge\; R + W - N \qquad\text{so}\qquad R + W > N \;\Rightarrow\; |R \cap W| \ge 1
$$
*Pigeonhole: the read and write sets fill R + W slots, but only N distinct replicas exist, so at least R + W - N replicas must sit in both. If $R + W > N$, that is at least one shared replica.*

The same counting gives two more rules:

- **Fault tolerance.** A write needs W answers, so writes keep working while at most $N - W$ replicas are down, reads while at most $N - R$ are down. With N = 3 and W = 3, one dead replica blocks every write (an example from Werner Vogels, Amazon's CTO, in the 2008 article Eventually Consistent).
- **Two writes must overlap too.** Werner Vogels notes that if $W < (N+1)/2$, two concurrent writes can land on disjoint sets, so neither sees the other. It is the same pigeonhole count with two write sets of size W: they must share a replica when $2W > N$. Majority writes ($W > N/2$) force any two writes to share a replica.

**Animation: Failures tolerated for N = 5, by configuration**
1. Every configuration here has $R + W = 6 > 5$, so every read overlaps the last successful write. What changes is who pays. Bars show writes: N - W replicas may be down.
2. Now reads: N - R replicas may be down. R = 1, W = N is Dynamo's "high performance read engine" pattern: cheap, available reads, but one dead replica blocks writes.

What if you deliberately pick $R + W \le N$ (a **partial quorum**) for speed? Peter Bailis and colleagues at UC Berkeley, in their 2012 Probabilistically Bounded Staleness (PBS) paper, give the odds for the simplest model: the write lands on W random replicas, the read asks R random replicas, and nothing spreads the write further (no **anti-entropy**, the background syncing between replicas that lesson 6 covers).

$$
p_s = \frac{\binom{N-W}{R}}{\binom{N}{R}}
$$
*Of the $\binom{N}{R}$ equally likely read sets, $\binom{N-W}{R}$ use only replicas that missed the write. For N = 3, R = W = 1 that is 2 out of 3. It is zero whenever $R + W > N$, because then fewer than R replicas lack the write.*

**Animation: Stale-read probability p_s (no anti-entropy model)**
1. N = 3, R = W = 1 (Cassandra's ONE/ONE): the read misses the write 2 times in 3. Raising either side to 2 drops it to 1 in 3, and R = W = 2 makes it 0.
2. This model is pessimistic: real systems send every write to all N replicas, so the write set keeps growing after the client is told "ok". Lesson 5 measures how fast that happens.

> **key:** $R + W > N$ is a counting argument, nothing more: if the write really sits on W of the N designated replicas and the read really asks R of those same N, they share a replica. Lesson 6 shows how failures quietly break the "same N" part.

**Quiz:** N = 3. A service needs reads to see the latest completed write and must keep accepting writes when one replica is down. Which (R, W) fits?
A. R = 1, W = 3
B. R = 1, W = 2
C. R = 2, W = 2
D. R = 1, W = 1

*Answer:* C. R = 2, W = 2. R + W must exceed 3, and W must be at most 3 - 1 = 2 to tolerate one dead replica. Only R = 2, W = 2 satisfies both. R = 1, W = 3 overlaps but blocks writes on any failure; the other two do not overlap.

**Quiz:** N = 5 with R = 4, W = 2. Reads always overlap the last write, yet two clients writing the same key at the same time can both succeed without either write reaching a replica that has the other. Why?
A. Because R + W = 6 is too close to N
B. Because W = 2 is not a majority of 5, so two write sets can be disjoint
C. Because reads with R = 4 cannot tolerate failures
D. Because coordinators send writes to only W replicas

*Answer:* B. Because W = 2 is not a majority of 5, so two write sets can be disjoint. Read/write overlap needs $R + W > N$. Write/write overlap needs $2W > N$. Two sets of 2 fit disjointly inside 5 replicas, so concurrent writers cannot detect each other through a shared replica.

## Lesson 5: Latency: you wait for the slowest replica you need

Dynamo's paper states the latency rule plainly: a get or put is dictated by the slowest of the R (or W) replicas it waits for, which is why R and W are usually set below N. The coordinator sends to all replicas and returns at the **k-th fastest** reply, where k is R or W.

That is an **order statistic** (the k-th smallest value in a sample), and it matters most in the tail. Dynamo states its latency targets at the 99.9th percentile (the latency that 999 of every 1,000 requests stay under), so the tail is what counts.

**Predict:** Simplified model: each of N = 3 replicas replies after an independent, exponentially distributed delay with mean 1 ms. Roughly how do the 99th percentile latencies compare for W = 1, 2 and 3?

*Answer:* With an exponential delay of mean 1 ms, one replica has replied by time t with probability $F = 1 - e^{-t}$. Solving F = 0.99 gives t = ln 100 = 4.6 ms. The fastest of three is late only if all three are, so it is done with probability $1 - e^{-3t}$ and its 99th percentile is 4.6 / 3 = 1.5 ms. All three done is $F^3 = 0.99$, which gives 5.7 ms, and at least two of three is $3F^2 - 2F^3 = 0.99$, which gives 2.8 ms. In short: **1.5 ms** for W = 1, **2.8 ms** for W = 2 and **5.7 ms** for W = 3. A single replica alone has a 99th percentile of 4.6 ms, so W = 1 *beats* any one replica (you get the best of three draws) while W = 3 is worse than any one replica (you get the worst of three).

**Animation: How long until W of 3 replicas have replied?**
1. One replica alone: a plain exponential with mean 1 ms. Its 99th percentile is 4.6 ms. Simplified: real replica latencies are not exponential or independent.
2. W = 1 waits for the fastest of three replies; W = 3 waits for the slowest. Points mark the 99th percentiles (for mean 1 ms): 1.5, 2.8 and 5.7 ms.
3. Double every replica's mean delay to 2 ms and all curves stretch by 2. Drag the slider: the ordering never changes, only the scale.

$$
P(T_{(k)} \le t) = \sum_{j=k}^{N} \binom{N}{j} F(t)^j \bigl(1 - F(t)\bigr)^{N-j}, \qquad F(t) = 1 - e^{-t/\mu}
$$
*F(t) is the chance one replica has replied by time t, with mean delay $\mu$. Each term is the chance exactly j of the N replies are done. For N = 3, k = 2: $3F^2(1 - F) + F^3 = 3F^2 - 2F^3$, the curve above.*

Small R or W is fast, but how stale are the reads? PBS answers with the **WARS model**, named after four one-way delays: the **W**rite reaching a replica, its **A**ck coming back, the **R**ead request reaching a replica, and the read re**S**ponse. A read is stale only if *every* reply it uses came from a replica that the read reached *before* the write did. Because the coordinator keeps sending the write to all N replicas, the odds of staleness fall fast with time after commit. The next figure walks through one read; then a **Monte Carlo** simulation (draw random delays many times and count how often the read is fresh) gives the odds.

**Animation: One WARS trial: N = 3, R = W = 1 (delays chosen by hand)**
1. The write is sent to all three at time 0. It reaches replica 1 at 0.6 ms, whose ack is back at 1.0 ms; with W = 1 that first ack commits the write. Replicas 2 and 3 get it only at 2.0 and 1.5 ms.
2. A read is issued right at commit, 1.0 ms. Its request reaches replica 2 at 1.3 ms, before the write does (2.0), and replica 2's response is the first back, at 1.5 ms (replicas 1 and 3 reply later; not drawn). With R = 1 that single reply is used: stale.
3. Same delays, but the read waits 1 ms after commit. Its request reaches replica 2 at 2.3 ms, after the write (2.0), so the reply is fresh. That is why the odds of freshness climb with t.

```
import random

def p_fresh(N, R, W, t, trials=400_000, mean=1.0, seed=1):
    rng = random.Random(seed)
    exp = lambda: rng.expovariate(1 / mean)
    fresh = 0
    for _ in range(trials):
        w = [exp() for _ in range(N)]             # write reaches replica i
        a = [exp() for _ in range(N)]             # ack travels back
        commit = sorted(w[i] + a[i] for i in range(N))[W - 1]
        start = commit + t                        # read issued t ms after commit
        r = [exp() for _ in range(N)]             # read request reaches replica i
        s = [exp() for _ in range(N)]             # response travels back
        used = sorted(range(N), key=lambda i: r[i] + s[i])[:R]
        # fresh if at least one used replica had the write when the read arrived
        if any(start + r[i] >= w[i] for i in used):
            fresh += 1
    return fresh / trials

for (R, W) in [(1, 1), (1, 2), (2, 2)]:
    print(f"N=3 R={R} W={W}:",
          [round(p_fresh(3, R, W, t), 3) for t in (0, 1, 2, 5, 10)])
```
*The WARS Monte Carlo behind the next figure (about 10 s in CPython). Output:
N=3 R=1 W=1: [0.752, 0.909, 0.966, 0.998, 1.0]
N=3 R=1 W=2: [0.913, 0.968, 0.988, 0.999, 1.0]
N=3 R=2 W=2: [1.0, 1.0, 1.0, 1.0, 1.0]*

**Animation: Monte Carlo of WARS: P(read is fresh) by wait after commit**
1. N = 3, R = W = 1, all four delays exponential with mean 1 ms (the code above, 400,000 trials). A read issued right at commit is fresh 75% of the time; 5 ms later, 99.8%.
2. N = 3, R = 1, W = 2: still a partial quorum, but fresh 91% of the time at commit. Far better than the 67% predicted by the static 1 - p_s = 2/3 model, because the write keeps spreading.
3. N = 3, R = W = 2: $R + W > N$, so every read is fresh at every t. Partial quorums trade a short, measurable staleness window for lower latency.

PBS ran the same model on production latency fits from LinkedIn and Yammer. Two findings stand out:

- In one LinkedIn environment, moving from spinning disks to SSDs cut the wait for a 99.9% chance of a consistent read from **45.5 ms to 1.85 ms**, because the write delay's mean and variance shrank.
- In the Yammer environment, partial quorums gave an **81.1%** combined read and write latency improvement at the 99.9th percentile (230 ms to 43.3 ms) in exchange for a **202 ms** window to reach 99.9% consistent reads.

The paper also finds that, when writes are slower than reads and acks, the *variance* of write delay matters more than its mean for staleness.

> **tip:** Cassandra sends writes to all replicas regardless of consistency level, but for reads it usually contacts only as many replicas as the level needs. Its **speculative retry** sends a redundant read to one more replica if the first ones are slow, buying back some tail latency.

**Quiz:** N = 5, replica delays independent with the same distribution. Which choice gives the lowest 99.9th percentile write latency while still overlapping reads done with R = 3?
A. W = 1
B. W = 2
C. W = 3
D. W = 5

*Answer:* C. W = 3. Overlap needs $R + W > 5$, so with R = 3 the smallest valid W is 3. Latency only grows with W (you wait for a later order statistic), so W = 3 is the fastest correct choice. W = 1 or 2 is faster but breaks the overlap.

**Quiz:** Under the WARS model, which change most reduces how long partial-quorum reads stay stale after a write commits?
A. Lowering the variance of the one-way write delay to replicas
B. Increasing the number of client threads issuing reads
C. Making read responses travel faster than read requests
D. Raising N while keeping R = W = 1

*Answer:* A. Lowering the variance of the one-way write delay to replicas. Staleness comes from a read reaching replicas before the write does. PBS shows that long-tailed, high-variance write delays dominate that window, which is why the SSD environment saw 1.85 ms instead of 45.5 ms. Raising N with R = W = 1 makes the odds worse, not better.

## Lesson 6: Failures: sloppy quorums, hinted handoff and repair

In Dynamo, a key's replicas are the first N distinct nodes clockwise from the key on the hash ring (consistent hashing: nodes and keys are hashed onto the same circle; the later *Consistent hashing and hot-key mitigation* course covers the ring in depth), its **preference list**; the list actually holds more than N nodes so there are spares. With a strict quorum, a write needs W of *those exact* N nodes. If enough of them are down or partitioned away (cut off by a network partition, a failure that splits the network into groups that cannot reach each other), the write fails.

The paper notes a traditional quorum would make Dynamo unavailable during server failures and partitions, so it uses a **sloppy quorum**: reads and writes go to the **first N healthy nodes** on the preference list, which may include spares further down the ring.

**Animation: Sloppy quorum and hinted handoff (Dynamo, N = 3)**
1. Healthy case: key k's preference list starts A, B, C, D. The coordinator writes to the top N = 3 nodes and succeeds after W acknowledgements.
2. A is down. A strict quorum would count only A, B, C and might fail. The sloppy quorum takes the first 3 healthy nodes: B, C and D.
3. D's copy carries a hint naming A as the intended owner. D keeps hinted replicas in a separate local store that it scans periodically.
4. A recovers. D notices and delivers the replica to A. Once the transfer succeeds D may delete its copy, and the key is back on A, B, C.

**Predict:** N = 3, R = W = 2, sloppy quorum. During a partition, the coordinator can reach only C and D, so a write of v2 is acknowledged by C and the stand-in D (hint for A). The partition flips: a reader reaches only A and B. What does it see?

*Answer:* **v1, from both A and B.** Neither got the write: C had it but was not asked, and D's hinted copy has not been handed off. $R + W = 4 > 3$, yet the read and write sets {A, B} and {C, D} are disjoint, because they were drawn from *different* groups of nodes. A sloppy quorum is a durability and availability mechanism; it does not give the overlap guarantee while it is in use.

Hints only help if the stand-in survives and the owner comes back soon. Dynamo's paper notes hinted handoff works best when membership churn (nodes joining, leaving or failing) is low, so it also runs background **anti-entropy**: each node keeps a **Merkle tree** (a hash tree whose leaves hash individual keys) per key range. Two replicas compare roots; if they match, nothing to do, otherwise they walk down only the differing branches to find out-of-sync keys.

The third tool is **read repair**: when a read collects replies and some are stale, the coordinator writes the newest version back to the stale replicas.

**Animation: Read repair on a quorum read (N = 3, R = 2)**
1. An earlier write of v2 reached A and C; B missed it (perhaps it was restarting).
2. A read with R = 2 gets replies from A and B. They disagree: v2 vs v1.
3. The coordinator returns the newer v2 and writes v2 back to B. Cassandra does this repair in the foreground by default (BLOCKING) before answering the client.

Cassandra keeps these ideas but changes details, so read the docs for your system:

- The **coordinator** stores the hint on its own disk for a down replica, for up to `max_hint_window` (default 3 hours), and replays it when it learns through **gossip** (nodes periodically swapping who-is-up information) that the node is back. Past that window only read repair or anti-entropy repair (`nodetool repair`, run from Cassandra's admin command-line tool, using Merkle trees) brings the replica back in sync.
- Only the write level `ANY` lets a stored hint count as success; `ONE`, `QUORUM` and the rest need real replica replies.
- Read repair is `BLOCKING` by default, which gives **monotonic quorum reads**: two successive quorum reads never go backwards, even after a write that failed and reached only a minority.

> **warn:** A write that *fails* (fewer than W acks before the timeout) is not rolled back. It may sit on a minority of replicas and later spread through repair or hints. The Cassandra docs warn that without blocking read repair such a write "may be visible in one read, and then disappear in a subsequent read". "Failed" means "outcome unknown", not "did not happen".

**Quiz:** A Cassandra replica was down for 5 hours with default settings, then rejoins. Some writes it missed were never read since. What brings it up to date?
A. Hint replay, since hints are kept until delivered
B. Nothing ever; the data is lost on that replica forever
C. Gossip automatically copies all missed rows on rejoin
D. Anti-entropy repair, because hints stop being generated after the 3 hour window and no reads triggered read repair

*Answer:* D. Anti-entropy repair, because hints stop being generated after the 3 hour window and no reads triggered read repair. Hints are generated only for the first `max_hint_window` (3 hours by default) of downtime. Writes after that are not hinted, and read repair only fixes keys that get read. A Merkle-tree repair (`nodetool repair`) is what restores those keys.

**Quiz:** Why does Dynamo accept the risk that a sloppy quorum's read and write sets may not overlap?
A. Because vector clocks make overlap unnecessary
B. Because it prefers accepting writes (an always-writeable cart) and reconciles divergent versions later
C. Because $R + W > N$ still holds, so overlap is guaranteed anyway
D. Because hinted replicas are counted twice

*Answer:* B. Because it prefers accepting writes (an always-writeable cart) and reconciles divergent versions later. Dynamo is designed to be always writeable: rejecting an add-to-cart is worse than briefly reading an old cart. It pays for that with possible divergence, which it detects with vector clocks and resolves at read time. That is the next lesson.

## Lesson 7: Concurrent writes, conflict resolution and what quorums do not promise

With no leader, two clients can write the same key through different coordinators at nearly the same time. Replicas may then hold different versions, and a read collects several. The system needs a rule for which version wins, or for keeping both.

Two families exist:

- **Last-write-wins (LWW)**: attach a timestamp to every write and keep the largest. Cassandra does this per column, with timestamps from the client or the coordinator's clock.
- **Version vectors**: Dynamo attaches a **vector clock**, a list of (node, counter) pairs, to each version, so it can tell "this replaced that" from "these two happened concurrently".

**Animation: Last-write-wins with a skewed clock drops an acknowledged write**
1. Coordinator 1's clock runs 10 ms ahead. Client P writes cart = [a, b]; it is stamped 1010 although true time is 1000.
2. At true time 1005, client Q reads [a, b], adds c, and writes through coordinator 2, whose clock is correct: timestamp 1005.
3. Every replica compares timestamps and keeps 1010. Q's later, acknowledged write silently loses. Both clients were told "ok" and no quorum setting helps, because the order comes from clocks.

Cassandra's docs say its correctness depends on these clocks and tell you to run NTP (Network Time Protocol, which keeps machine clocks in sync over the network). Jepsen, Kyle Kingsbury's project that tests databases by cutting the network and checking what clients saw, published a 2013 Cassandra analysis that showed the same family of problem in practice: repeatedly updating one cell lost acknowledged writes even at QUORUM with synchronized clocks and a lock service, because the lock orders the writes in real time but LWW orders them by timestamp: a write that timed out during a partition could still land later, and skewed or coarse timestamps let an older write win.

Vector clocks avoid silent loss by detecting concurrency. Version A **descends from** version B if every counter in B is less than or equal to the matching counter in A; then B can be forgotten. If neither descends from the other, they are **concurrent siblings** and both are kept.

**Animation: Dynamo's vector clock example (Figure 3 of the paper)**
1. A client writes a new object; node Sx handles it and creates version D1 with clock [(Sx,1)]. A second update, also on Sx, gives D2 with [(Sx,2)]. D2 descends from D1, so D1 can be discarded.
2. Two updates based on D2 go through different nodes: Sy produces D3, Sz produces D4. Neither clock is less than or equal to the other in every entry, so they are concurrent siblings.
3. A read returns both. The client reconciles them (for a cart, by merging) and writes back through Sx, with the context [(Sx,2),(Sy,1),(Sz,1)]. Sx bumps its counter: D5 = [(Sx,3),(Sy,1),(Sz,1)] descends from both.

```
def descends(a, b):
    # True if version with clock a supersedes (or equals) clock b
    return all(a.get(node, 0) >= n for node, n in b.items())

def compare(a, b):
    if descends(a, b) and descends(b, a): return "equal"
    if descends(a, b): return "a replaces b"
    if descends(b, a): return "b replaces a"
    return "concurrent: keep both"

D3 = {"Sx": 2, "Sy": 1}
D4 = {"Sx": 2, "Sz": 1}
D5 = {"Sx": 3, "Sy": 1, "Sz": 1}
print(compare(D3, D4))  # concurrent: keep both
print(compare(D5, D3))  # a replaces b
```
*Comparing vector clocks. Missing entries count as 0.*

Merging has costs too: deletes, clocks that grow with every coordinator, and siblings that pile up. Lesson 8 takes those one at a time.

Leader-based systems avoid sibling versions altogether, because one leader orders all writes to a key. Lesson 3 showed what it takes to keep that true across failovers: epochs, fencing and truncating divergent logs.

A leader-based log is one way to get a single agreed order. The general tool is **consensus**: a protocol in which a majority of replicas agree on one order of operations before any takes effect, so the order survives any minority failing, and electing a leader is itself agreed by a majority so two leaders cannot both commit. Paxos and Raft are the best-known consensus protocols. The *Consistency models: from linearizable to eventual* course shows why quorum overlap alone is not linearizable and how read write-back fixes it. Consensus is not assumed here: the *Raft and Paxos consensus* course teaches them after the consistency models course, starting from the failover problems of lesson 3.

> **warn:** "$R + W > N$, so we are strongly consistent" is the most common misreading. The overlap holds only for completed writes, with strict (not sloppy) quorums, no concurrent writers and no read running while a write is unfinished. Failed partial writes, LWW clock skew and sloppy quorums all produce anomalies. When you need linearizable operations (each takes effect at one instant: a compare-and-set, a unique username), you need consensus, such as Cassandra's Paxos-based lightweight transactions (conditional writes) or a Raft-replicated log.

> **key:** Pick the knobs by the question each one answers: **N** sets how many copies survive, **W** how many machines must hold a write before "ok", **R** how many you ask on a read, and **the conflict rule** decides what happens when copies disagree. Real configs: Dynamo's common (N, R, W) of (3, 2, 2); R = 1, W = N for read-heavy catalogs; Cassandra QUORUM with QUORUM.

**Quiz:** Two users add different items to the same cart at the same moment, through different coordinators, in a Cassandra table with a single cart column written at QUORUM. What is the likely outcome?
A. Both items are kept because QUORUM writes overlap
B. The second write is rejected with a conflict error
C. One user's item is silently lost, decided by whichever write has the larger timestamp
D. The read returns both versions as siblings for the app to merge

*Answer:* C. One user's item is silently lost, decided by whichever write has the larger timestamp. Cassandra resolves concurrent writes to the same column by last-write-wins on timestamps. Overlapping quorums make the winner visible, but they do not merge. Siblings are Dynamo-style behavior. Store each item as its own row or cell (or use a set column) so concurrent adds do not conflict.

**Quiz:** Vector clocks: version X = [(Sx,3),(Sy,1)] and version Y = [(Sx,2),(Sy,2)]. What should a Dynamo-style store do on a read that finds both?
A. Return both as concurrent siblings
B. Keep X, since Sx's counter is larger
C. Keep Y, since it has the larger total
D. Keep whichever has the later wall-clock timestamp

*Answer:* A. Return both as concurrent siblings. X is ahead on Sx (3 vs 2) but behind on Sy (1 vs 2), so neither descends from the other. They are concurrent, and the store returns both for reconciliation. Picking by one counter, a sum or a wall clock would silently drop an update.

## Lesson 8: Tombstones, sibling explosion and dotted version vectors

Lesson 7 kept concurrent versions as siblings. Running such a store raises three practical problems: how to delete, why siblings can pile up, and what clients must do.

Start with deletes. Value A sits on three replicas: [A], [A], [A]. One replica is down while you delete A, and the delete simply removes the value where it can: [], [], [A]. Later, anti-entropy repair (lesson 6) compares the replicas, sees A on one and nothing on the others, and copies A back. The deleted value is resurrected. Cassandra's docs use exactly this example and call the result a **zombie**.

**Animation: Deleting without and with a tombstone (N = 3)**
1. Value A is on all three replicas.
2. r3 is down. A delete that just erases data leaves r1 and r2 empty and r3 still holding A.
3. Repair sees A on r3 and nothing elsewhere. Nothing records that A was deleted, so A looks like a write r1 and r2 missed, and it is copied back: a zombie.
4. With a tombstone the delete is itself a write: a marker with its own timestamp or version (shown as del). Repair now sees del as newer than A and spreads the delete instead.
5. After repair every replica holds the tombstone. Only once all replicas have it is it safe to purge it.

A **tombstone** is that delete marker. It costs space and slows reads until it is purged, so systems expire it. Cassandra keeps each tombstone at least `gc_grace_seconds`, by default 864,000 seconds (ten days), and removes it only during a later compaction. The docs spell out the trap: if a node stays down longer than `gc_grace_seconds`, its deleted data is repaired back to the other nodes and reappears. So repair must run on every node more often than the grace period, or `only_purge_repaired_tombstones` can be enabled.

In a version-vector store, a delete is a write of a special value with a vector clock, so it can be a sibling like any other. Dynamo's cart shows the other side: because a merge takes the union of siblings, an item removed on one branch but present on another reappears after reconciliation.

**Quiz:** A Cassandra node with default settings is powered off for 14 days, then rejoins and a full repair runs. A row deleted on day 2 is visible again. Why?
A. Hints for the delete expired after 3 hours
B. Repair always prefers the oldest timestamp
C. Deletes are never replicated in Cassandra
D. The tombstone was purged on the live nodes after ten days, so repair saw only the old row on the returning node and copied it back

*Answer:* D. The tombstone was purged on the live nodes after ten days, so repair saw only the old row on the returning node and copied it back. After gc_grace_seconds (ten days by default) compaction may drop tombstones. The returning node still had the row and had never seen the delete; with the tombstone gone there is no evidence the row was deleted, so repair treats it as data the others are missing. Missed hints are why the node needs repair, not why the row came back.

The second problem is clock size. Dynamo bounds each vector clock: when it reaches a threshold (the paper says, for example, 10 pairs), the oldest pair is dropped. The paper admits this can make descendant relationships impossible to derive accurately, though it had not surfaced in production.

Riak avoided growth differently: each clock entry belongs to the **vnode** (the virtual node that coordinates a write) rather than to each client, so clocks stay as small as the replica count. Recall from the *Clocks: Lamport, vector and hybrid logical clocks* course that a vector needs one entry per actor that can act concurrently. A vnode is a proxy for many clients, so one entry cannot record which client saw what. Russell Brown's [Riak post on dotted version vectors](https://riak.com/posts/technical/vector-clocks-revisited-part-2-dotted-version-vectors/index.html) walks through the result, **sibling explosion**, with two clients and one vnode.

The trace, where each PUT returns the stored clock to its client, which uses it as its next context:

1. Y puts "Bob" with an empty context. Stored clock [a:1].
2. X puts "Sue" with an empty context. That does not cover [a:1], so it is concurrent: siblings Bob and Sue, clock [a:2].
3. Y puts "Rita" with context [a:1]. Y had seen Bob, so Rita should replace Bob. But [a:1] does not cover [a:2], so Rita is just added.
4. X puts "Michelle" with context [a:2], meaning to replace Bob and Sue. [a:2] does not cover [a:3], so Michelle is just added too.

**Predict:** How many siblings are stored after step 4 with one plain version vector for the whole sibling set? And how many are truly concurrent?

*Answer:* Plain vector: **4** (Bob, Sue, Rita, Michelle). Every interleaved write adds one, so siblings grow without bound under steady concurrent writers. Truly concurrent: **2**. Rita replaced only Bob, and Michelle replaced Bob and Sue but never saw Rita, so the honest answer is Rita and Michelle. The vnode lost that information at step 2, when Bob and Sue came to share the single clock [a:2].

**Dotted version vectors** (DVV), proposed by Nuno Preguiça, Carlos Baquero and colleagues, fix this by tagging each stored value with its **dot**: the single event that created it, a (node, counter) pair such as a:3. A DVV component can say "all events of r up to m, plus the single event n", written (r, m, n); the paper's example {(a,2), (b,1), (c,3,7)} stands for a1, a2, b1, c1, c2, c3 and c7, a history an ordinary version vector cannot express.

On a PUT the coordinator drops every sibling whose dot is covered by the client's context and keeps the rest as genuine siblings. Entries remain one per server, bounded by the replication degree, never one per client.

```
# One vnode "a" coordinates every PUT. Each PUT returns the new clock
# (Riak's return-body), and the client sends it back as its next context.
def plain_vv(store, val, ctx):
    if ctx.get("a", 0) >= store["n"]:    # context has seen the whole set
        store["vals"] = []
    store["n"] += 1
    store["vals"].append(val)            # otherwise: just add a sibling
    return {"a": store["n"]}

def dotted(store, val, ctx):
    store["n"] += 1
    seen = ctx.get("a", 0)               # drop siblings whose dot was seen
    store["vals"] = [(d, v) for d, v in store["vals"] if d > seen]
    store["vals"].append((store["n"], val))   # tag the new value with its dot
    return {"a": store["n"]}

trace = [("Y", "Bob"), ("X", "Sue"), ("Y", "Rita"), ("X", "Michelle")]
for put in (plain_vv, dotted):
    store, ctx = {"n": 0, "vals": []}, {"X": {}, "Y": {}}
    counts = []
    for client, val in trace:
        ctx[client] = put(store, val, ctx[client])
        counts.append(len(store["vals"]))
    print(put.__name__, counts, store["vals"])
```
*The trace above, against one plain vector for the whole sibling set and against per-value dots. Output:
plain_vv [1, 2, 3, 4] ['Bob', 'Sue', 'Rita', 'Michelle']
dotted [1, 2, 2, 2] [(3, 'Rita'), (4, 'Michelle')]*

**Animation: Siblings stored after each PUT in the trace**
1. One vector clock for the whole set (Riak vnode clocks without dots): every write whose context is a step behind is added as a sibling. Four values after four writes.
2. Dotted version vectors: at step 3 Y's context covers Bob's dot a:1, so Bob is dropped; at step 4 X's context covers Sue's dot a:2. Only truly concurrent values remain: 2.

Riak's docs recommend DVVs over vector clocks for this reason: with dots, duplicate values can always be identified and removed, and the number of siblings is proportional to the number of concurrent updates rather than unbounded. Riak made DVVs the default logical clock for bucket types from version 2.0.

The client still has a duty. The docs' advice against sibling explosion is to always update in a **read-modify-write** cycle: fetch the object, keep its opaque causal context, and send that context back with the PUT. A blind write (no context) claims to have seen nothing, so even with DVVs it is correctly kept as a sibling of every stored value.

> **tip:** If every sibling merge is the same function (union of sets, maximum of counters), the data type can do it for you and siblings need never reach the application. Such merge-friendly types are CRDTs, covered in the *Consistency models: from linearizable to eventual* course.

**Quiz:** With dotted version vectors, a stored key has siblings tagged with dots a:4 and b:2. A client PUTs with context {a:4, b:1}. Which values remain?
A. Only the new value
B. The new value and the a:4 sibling
C. The new value and the b:2 sibling
D. All three, since a PUT never removes siblings

*Answer:* C. The new value and the b:2 sibling. A sibling is dropped when its dot is covered by the context. a:4 is covered (the context has a up to 4), so the client saw it and its new value replaces it. b:2 is not covered (the context has b only up to 1), so that sibling is genuinely concurrent with the new write and stays.

## Lesson 9: Other topologies: multi-leader and chain replication

So far there was either one leader or none. Two other designs are common.

**Multi-leader** replication puts a leader in each data center (or on each offline device). Each accepts local writes at local latency and replicates them asynchronously to the others. [Amazon DynamoDB global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html) work this way in their default multi-Region eventual consistency mode: changes replicate to the other Regions typically within a second, and if the same item is modified in several Regions at once, the write with the latest internal timestamp wins per item, a last-write-wins rule.

**Predict:** Two data centers each hold row x = 0. At t = 0 ms DC1 sets x = A; at t = 50 ms DC2 sets x = B. Replication takes 80 ms one way, and each side simply applies changes in the order they arrive. What does each data center hold at t = 200 ms?

*Answer:* DC1 applies A at 0 and B when it arrives at 50 + 80 = 130, so it ends with **B**. DC2 applies B at 50 and A when it arrives at 0 + 80 = 80, so it ends with **A**. The two sides have swapped values and will never agree on their own. Applying in arrival order is not a conflict rule; both sides need the same deterministic rule, such as comparing the writes' timestamps.

**Animation: Two leaders, one row, 80 ms of replication lag**
1. t = 0: a client in DC1 writes x = A. DC1 commits locally and starts replicating; the change will reach DC2 at t = 80.
2. t = 50: DC2 has not yet heard about A, so a client there writes x = B and DC2 commits it locally. Neither write could have seen the other: they conflict.
3. A arrives at DC2 at t = 80 and B arrives at DC1 at t = 130. Applied in arrival order, DC1 ends with B and DC2 with A: permanent divergence.
4. With last-write-wins on the write timestamps, both sides keep B (t = 50 beats t = 0) and converge. A is silently lost, though both clients were told ok.

Real systems show both behaviors. PostgreSQL's logical replication can run in both directions (a [subscription](https://www.postgresql.org/docs/current/sql-createsubscription.html) with `origin = none` asks the publisher to send only changes that did not themselves arrive by replication, so changes do not echo back). Its [conflict docs](https://www.postgresql.org/docs/current/logical-replication-conflicts.html) say that for an `update_origin_differs` conflict the incoming update is currently always applied: exactly the arrival-order behavior that diverged above.

The usual resolutions:

- **Avoid conflicts**: home each record in one leader (a user's region), so concurrent writes to it never happen in two places.
- **Last-write-wins**: converge by timestamp and accept that one write is lost, as in lesson 7.
- **Merge**: keep both and combine them in the application, or use a CRDT that merges automatically.

With more than two leaders, the **topology** is which leader forwards to which. The tradeoffs below follow from the shape of each topology itself, not from one product's docs:

- **All-to-all**: every leader sends to every other. No single relay, but changes travel on different paths, so a write and a later write that depends on it can reach a third leader in the wrong order if one link is slower.
- **Star**: one hub relays between the others.
- **Ring**: each leader forwards to the next. Every change must pass through every node, so one failed node stops propagation past it until the ring is reconfigured.

Star and ring also need each change to carry the leaders it has already visited, so a node can ignore changes that come back to it.

**Animation: Multi-leader topologies with four leaders**
1. Ring: A forwards to B, B to C, C to D, D back to A. A change from A reaches D only after passing through B and C.
2. C fails. A's changes still reach B, but nothing passes C, so D stops receiving A's and B's writes until an operator or tool reconfigures the ring.
3. All-to-all: every leader sends directly to every other, so losing C cuts only C. The cost is more links and changes arriving by different paths, so ordering needs care.

**Quiz:** Four leaders replicate to each other. Which topology still delivers every surviving leader's writes to every other surviving leader when any single leader fails, without reconfiguration?
A. Ring
B. Star, whichever node is the hub
C. All-to-all
D. None of them: multi-leader replication stops on any failure

*Answer:* C. All-to-all. In all-to-all each pair of survivors has a direct link. A ring loses every path that passed through the failed node, and a star loses everything if the hub is the one that fails.

**Chain replication** (Robbert van Renesse and Fred Schneider, OSDI 2004) arranges a key's t replicas in a line. Updates enter at the **head**, which computes the new value once and forwards it down reliable FIFO (first in, first out) links; the **tail** sends the reply. Queries go to the tail only.

Because every query and every completed update is processed at one server, the tail, the result is strong consistency, and t servers tolerate t - 1 failures. Failures are handled by a separate **master** that detects fail-stop crashes and reconfigures the chain; in the authors' prototype the master is itself replicated with Paxos. Because the head decides the value once, updates may even be nondeterministic.

**Animation: Chain replication: write at the head, read and reply at the tail**
1. A write goes to the head, which applies it and forwards the new value to its successor.
2. The middle server applies it and forwards. Until the tail has it, the write is not committed, and reads (which only the tail serves) still return the old value.
3. The tail applies the write, which is now committed, and replies to the client. Any later read at the tail returns 5.
4. Reads go only to the tail, which has seen exactly the committed prefix of updates. Cheap and consistent, but one server carries all the read load.

The paper's failure cases follow from one invariant: each server's update history is a prefix of its predecessor's.

- **Head fails**: its successor becomes head. Updates the old head had not forwarded are lost, which looks to clients like an ignored request they retry.
- **Tail fails**: its predecessor becomes tail. It has seen at least everything the tail saw, so nothing committed is lost.
- **Middle server S fails**: the master links S's predecessor to S's successor, and the predecessor first resends its **Sent** list (updates forwarded but not yet known to have reached the tail), so nothing in flight is skipped.

A chain shortened by failures is extended by adding a new server at the tail, which copies the current tail's state before taking over.

**Animation: Write and read latency vs chain length (simplified model)**
1. Simplified: every hop costs h = 0.5 ms and processing is free. A write needs one hop in, t - 1 hops down the chain and one back: (t + 1) x 0.5 ms, so 2.0 ms for t = 3 and 4.0 ms for t = 7.
2. A read costs one round trip to the tail, 1.0 ms, whatever the length. Longer chains buy failure tolerance with write latency. Real chains pipeline many writes, so throughput need not drop.

Sending every read to the tail wastes the other replicas. **CRAQ** (chain replication with apportioned queries; Jeff Terrace and Michael Freedman, USENIX ATC 2009) lets any node serve reads. Each node keeps versions marked **clean** or **dirty**. A write is dirty on each node until the tail commits it and an acknowledgement travels back up, which marks it clean.

- A read of a clean object is answered locally.
- A read of a dirty object asks the tail only for its latest committed version number, then returns that version from local storage.

Reads stay strongly consistent, and the paper measured read throughput scaling with chain length.

**Animation: CRAQ vs chain replication: median reads/s, 3-node chain**
1. CRAQ paper, 500-byte object, ten reading clients and few writes: CRAQ reads from all three nodes, a median of 59,882 reads/s versus 20,552 for chain replication, about three times.
2. As one client raises its write rate, more nodes are dirty and must query the tail. CRAQ flattens to 39,873 reads/s versus 20,430, still about twice chain replication.

**Quiz:** In CRAQ, a middle node holds version 7 of x as clean and version 8 as dirty. The tail has committed version 7 only. What does a read at the middle node return?
A. Version 8, because it is the newest the node has
B. Version 7, after asking the tail which version is committed
C. An error, because dirty objects cannot be read
D. Version 7 without contacting anyone, because it is clean

*Answer:* B. Version 7, after asking the tail which version is committed. The latest local version is dirty, so the node sends a version query to the tail, learns that 7 is the last committed version, and returns its stored version 7. Returning 8 could show a write that later reads at the tail would not see. Answering locally is only allowed when the newest version is clean.

**Quiz:** Why are chain replication's reads strongly consistent even though writes reach the head first?
A. Because the head waits for every replica before applying a write
B. Because reads take a majority vote across the chain
C. Because the master serializes all reads
D. Because reads and write replies both come only from the tail, which has seen exactly the committed updates in one order

*Answer:* D. Because reads and write replies both come only from the tail, which has seen exactly the committed updates in one order. A write counts as done only when the tail has it, and only the tail answers reads, so one server orders every read against every committed write. The master only reconfigures the chain on failures; it is not on the request path.

> **key:** Each topology answers "who orders the writes" differently. Single leader: one node, plus failover. Leaderless and multi-leader: nobody, so conflicts are resolved after the fact (LWW, siblings, merges). Chain: the head orders and the tail commits, with an external master, itself replicated by consensus, handling membership.

## Sources

- [DeCandia et al., Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Vogels, Eventually Consistent - Revisited](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)
- [Bailis et al., Probabilistically Bounded Staleness for Practical Partial Quorums](https://arxiv.org/abs/1204.6082)
- [Apache Cassandra docs: Dynamo architecture and tunable consistency](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- [Apache Cassandra docs: Hints](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/hints.html)
- [Apache Cassandra docs: Read repair](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/read_repair.html)
- [PostgreSQL docs: Log-shipping standby servers and synchronous replication](https://www.postgresql.org/docs/current/warm-standby.html)
- [PostgreSQL docs: Replication settings (synchronous_standby_names)](https://www.postgresql.org/docs/current/runtime-config-replication.html)
- [PostgreSQL docs: WAL settings (synchronous_commit)](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [Apache Kafka docs: Design, replication and ISR](https://kafka.apache.org/43/design/design/)
- [Kingsbury, Jepsen: Cassandra (2013)](https://aphyr.com/posts/294-call-me-maybe-cassandra)
- [PostgreSQL docs: Logical replication](https://www.postgresql.org/docs/current/logical-replication.html)
- [PostgreSQL docs: pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
- [MySQL 8.4 manual: Advantages and disadvantages of statement-based and row-based replication](https://dev.mysql.com/doc/refman/8.4/en/replication-sbr-rbr.html)
- [PostgreSQL docs: Failover](https://www.postgresql.org/docs/current/warm-standby-failover.html)
- [PostgreSQL docs: pg_rewind](https://www.postgresql.org/docs/current/app-pgrewind.html)
- [Kleppmann, How to do distributed locking (fencing tokens)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Apache Kafka KIP-101: Leader epoch rather than high watermark for truncation](https://cwiki.apache.org/confluence/display/KAFKA/KIP-101+-+Alter+Replication+Protocol+to+use+Leader+Epoch+rather+than+High+Watermark+for+Truncation)
- [GitHub, October 21 post-incident analysis (2018)](https://github.blog/2018-10-30-oct21-post-incident-analysis/)
- [Preguiça et al., Dotted Version Vectors: Logical Clocks for Optimistic Replication](https://arxiv.org/abs/1011.5808)
- [Riak KV docs: Causal context, siblings and dotted version vectors](https://docs.riak.com/riak/kv/latest/learn/concepts/causal-context/index.html)
- [Apache Cassandra docs: Tombstones and gc_grace_seconds](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/tombstones.html)
- [van Renesse and Schneider, Chain Replication for Supporting High Throughput and Availability (OSDI 2004)](https://www.cs.cornell.edu/home/rvr/papers/OSDI04.pdf)
- [Terrace and Freedman, Object Storage on CRAQ (USENIX 2009)](https://www.usenix.org/legacy/event/usenix09/tech/full_papers/terrace/terrace.pdf)
