# Online data migration (dual-write and backfill)

Moving live data with no downtime: the four phases, expand and contract under rolling deploys, dual-write races, CDC with idempotent apply, safe backfills, verification, lock-safe DDL, cut-over and reverse replication.

Storage, I/O and distributed · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/dual-write-migration

Why it matters: Dual writes are reasoned about with consistency guarantees.

Prerequisites: [Consistency models: from linearizable to eventual](https://devdump.katkode.com/courses/consistency-models.md)

## What you will learn

- Explain the four migration phases and why each one stays reversible until old data is deleted
- Sequence an expand and contract column change so every deploy works beside the version before it
- Explain how dual writes diverge through races and partial failures, and how CDC or a single source of truth contains it
- Build a CDC applier that stays correct under at-least-once replay, deletes and split transactions
- Design a backfill that never overwrites newer writes or resurrects deletes, and trace DBLog's watermark algorithm
- Compute how many compared reads are needed to catch a mismatch rate, and verify whole tables with chunked checksums
- Run DDL without stalling traffic: lock timeouts, NOT VALID, CONCURRENTLY and MySQL's INSTANT and INPLACE
- Plan a cut-over that drains lag, and keep reverse replication so rollback stays a routing change

## Lesson 1: Why a live data migration needs four careful phases

Sooner or later a data model stops fitting the product. At Stripe, each Customer record once held at most one subscription inline; when customers needed many subscriptions, the field became an array, and every subscription change meant rewriting the whole Customer record. The fix was to move subscriptions into their own table. There were hundreds of millions of Subscription objects, and the API had to stay up and correct the whole time.

An **online data migration** moves live data from an old store (a table, schema or database) to a new one while the service keeps serving traffic, with no maintenance window.

Stripe's post names three things that make this hard:

- **Scale**: touching every object is real work for the production database.
- **Uptime**: Stripe performs infrastructure upgrades online, so the service could not be paused.
- **Accuracy**: the data was used across thousands of lines of code, and changing them all at once would miss edge cases.

Each naive plan breaks one of these. A maintenance window breaks uptime. A single big-bang code change (switching every code path in one deploy) breaks accuracy. A simple sequential copy breaks on scale: Stripe's own illustration is that at one second per object, migrating one hundred million objects in sequence takes over three years.

$$
T = \frac{N\,t}{P} = \frac{10^8 \times 1\,\text{s}}{1} = 10^8\,\text{s} \approx 3.17\ \text{years}
$$
*Copy time T: the total work, N objects times t seconds each, split evenly across P parallel workers. Lesson 5 uses the same model for the backfill.*

In words, T equals N times t divided by P. With one hundred million objects at one second each and a single worker, that is one hundred million seconds. A year has 365.25 days of 86,400 seconds, about 31.56 million seconds, so the copy takes about 3.17 years. Every added worker divides that time, which is why the backfill in lesson 5 runs in parallel.

The standard answer is the **four-phase dual-write pattern** that Stripe describes:

1. **Dual write**: write every change to both the old and the new store, then **backfill** (copy) the existing objects so both hold the same data.
2. **Move reads**: change every read path to read from the new store.
3. **Move writes**: change every write path to write the new store (Stripe kept archiving to the old one: after each write to the new store, the same change was also written to the old store).
4. **Remove old data**: stop writing the old store and delete the old data and code.

A **read path** is any code that loads the data; a **write path** is any code that changes it. The **source of truth** is the store whose value wins when the two disagree. Each switch sits behind a **feature flag**: a setting the running code checks to choose which path to take, so turning a phase on or off is a configuration change (a *flag flip*), not a new deploy. Lesson 2 shows the same four phases shrunk to a single column change, and its rule for adjacent deploys holds for flags too: a flip reaches servers gradually, so adjacent flag states must be safe side by side.

**Predict:** Why not do phases 2 and 3 at the same time: switch reads and writes to the new store in one deploy?

*Answer:* Because then nothing is left to fall back on. While reads move (phase 2), writes still go to **both** stores, so the old store stays complete and up to date. If the new read path returns wrong answers, you flip reads back and lose nothing.

Switching writes at the same moment would make the old store stale from the first request. Any bug found afterwards would need a reverse migration instead of a flag flip. Splitting the phases means each step changes one thing and each step can be undone.

**Animation: The four phases, one store at a time**
1. Before the migration: every write and every read uses the old store. The new table exists but is empty and unused.
2. Phase 1, dual write: every write now also goes to the new store. New objects appear in both, but objects created earlier exist only in the old store.
3. Still phase 1, backfill: an offline job over a database snapshot lists the IDs still missing, and a fleet of workers copies them into the new store.
4. Phase 2, move reads: reads switch to the new store, verified first by comparing both answers in production. Writes still go to both, so switching back is a flag flip.
5. Phase 3, move writes: code paths are refactored one at a time to write the new store first and then archive to the old one. The new store becomes the source of truth.
6. Phase 4, remove old data: writes to the old store stop and the old field is deleted. Only now is rolling back no longer a flag flip.

> **key:** Until phase 4, at least one store is complete and current, and the other one is being kept in step with it. That is what makes every earlier step reversible. Plan each phase so it can be rolled out gradually (by percentage of objects or code paths) and rolled back with a flag.

> **warn:** Turning on dual writes does not make the stores identical. It only covers objects written *after* the switch. Objects that are never updated again stay only in the old store until the backfill copies them.

**Quiz:** Dual writes have been on for a week, but the backfill has not run. A read from the new Subscriptions table for a customer who subscribed two years ago and has not changed since returns nothing. What happened?
A. The dual write to the new table failed for this customer
B. Nothing went wrong: untouched old objects only reach the new store through the backfill
C. The new table needs a read replica before it can serve reads
D. Dual writes copy old rows lazily on the first read, so the next read will succeed

*Answer:* B. Nothing went wrong: untouched old objects only reach the new store through the backfill. Dual writes only cover writes made after they were turned on. Stripe also copied objects lazily whenever they were *updated*, but an object nobody touches is copied only by the backfill. This is why reads must not move until the backfill and a completeness check are done.

**Quiz:** Which step is the real point of no return, where undoing it needs more than flipping a flag back?
A. Starting dual writes
B. Switching reads to the new store
C. Switching writes to the new store while still archiving to the old one
D. Stopping writes to the old store and deleting its data

*Answer:* D. Stopping writes to the old store and deleting its data. As long as some code keeps the old store current (dual writes in phases 1 to 3, archiving in phase 3), you can point traffic back at it. Once old writes stop and its data is deleted, going back would mean a new migration in the other direction.

## Lesson 2: Expand and contract: schema changes under rolling deploys

Most migrations are much smaller than Stripe's. Take one column: rename `users.fullname` to `users.display_name`. In SQL that is a single statement, `ALTER TABLE users RENAME COLUMN fullname TO display_name`, and PostgreSQL's documentation says a rename has no effect on the stored data.

Yet the strong_migrations guide (a Ruby on Rails tool that blocks unsafe migrations; Rails reaches the database through Active Record, its ORM or object-relational mapper, the library that maps tables to classes) lists renaming a column that is in use as unsafe, because it will cause errors in your application. The data is fine. The problem is the code that is running while the name changes.

A **rolling deploy** replaces application servers (pods) a few at a time, so for minutes the old and the new version of the code serve traffic side by side against the same database. A schema migration runs before or after that window, never at the same instant.

Rename before the deploy and every old pod that selects `fullname` fails. Rename after it and every new pod that selects `display_name` fails until the migration runs. For a change that is incompatible in one step, no ordering works. Two code versions running at once against one schema is often called **version skew**.

The fix is **parallel change**, also known as **expand and contract** (described by Danilo Sato on Martin Fowler's site). It splits a backward-incompatible change into three phases:

1. **Expand**: add the new shape next to the old one, so both work.
2. **Migrate**: move every user of the old shape to the new one, incrementally.
3. **Contract**: remove the old shape once nothing uses it.

The article notes that most database refactorings follow this pattern, with the migrate phase being the transition period between the two schemas. It is lesson 1's four phases at the size of one column: expand is dual write plus backfill, migrate is moving reads then writes, contract is removing the old data.

**Animation: Renaming fullname to display_name in six steps**
1. Step 1, migration: add display_name as a nullable column with no default. No running code knows about it yet, so every version keeps working.
2. Step 2, deploy A: the code writes both columns but still reads fullname. While A rolls out, old pods write only fullname, so nothing may rely on display_name yet.
3. Step 3, backfill: only after every pod runs A, copy fullname into display_name in small batches. Rows written later are already covered by A's dual write.
4. Step 4, deploy B: reads move to display_name; writes still go to both. A pods still running beside B read fullname, which is still current, so mixing A and B is safe.
5. Step 5, deploy C: once no pod runs A, stop writing fullname and tell the ORM to ignore it. B pods beside C read display_name, which both versions write.
6. Step 6, migration: drop fullname (contract). Until this step, every deploy could be rolled back to the one before it, because that version still finds the columns it needs.

This is the same sequence strong_migrations gives for renaming a column safely: create a new column, write to both columns, backfill data from the old column to the new column, move reads, stop writing to the old column, drop the old column. The rule that orders the deploys is simple: every version that can be running at the same time must find populated every column it reads, and must write every column some other running version reads.

That is why each step waits for the previous rollout to finish everywhere, not just to start.

**Predict:** Suppose you skip deploy A: add the column, run the backfill at once, then roll out B (read display_name, write both). What goes wrong while B rolls out?

*Answer:* Pods still on the original code write only `fullname`. Any row they update after the backfill copied it keeps an old `display_name`, and the B pods read `display_name`, so users see stale names. Nothing ever repairs those rows.

It is lesson 1's warning at a smaller scale: dual writes must be live on every writer **before** the backfill starts, so the backfill only has to cover rows written before that moment.

Three practical details decide whether the contract step is safe:

- **ORM column caches.** strong_migrations warns that Active Record caches database columns at runtime, so dropping a column can cause exceptions until the app reboots. Its recipe: add the column to `ignored_columns`, deploy, and only then run the migration that removes it. That is why deploy C ignores `fullname` before step 6.
- **Backfill in batches, outside the migration's transaction.** Active Record wraps each migration in a transaction, and a backfill inside the transaction that altered the table keeps the table locked for the whole backfill. The guide's three keys: batching, throttling, and running outside a transaction.
- **Relax the old column before C.** If `fullname` is NOT NULL with no default, C's inserts fail once they stop setting it, so run `ALTER TABLE users ALTER COLUMN fullname DROP NOT NULL` before deploy C ships.

```
class User < ApplicationRecord
  self.ignored_columns += ["fullname"]   # ships with deploy C, before the drop
end

class BackfillDisplayName < ActiveRecord::Migration[8.1]
  disable_ddl_transaction!

  def up
    User.unscoped.in_batches(of: 10000) do |relation|
      relation.where(display_name: nil).update_all("display_name = fullname")
      sleep(0.01) # throttle
    end
  end
end
```
*Adapted from the strong_migrations README: the ignored-column step before a drop, and its batched, throttled backfill pattern. In the real sequence, ignored_columns ships with deploy C, after the backfill.*

A **default value** is not a backfill. PostgreSQL's docs say that adding a column with a non-volatile default stores the value in the table's metadata, so existing rows return it without the table being rewritten (lesson 9 measures this). That is perfect for a new column such as `plan text DEFAULT 'free'`. But a default is one constant for every row: it cannot copy each user's `fullname`. Anything derived from existing data needs the batched backfill.

> **key:** Every deploy must work with the schema before and after it, and beside the code version before it. Split any incompatible change into compatible steps: expand, migrate, contract. Wait for each rollout to finish everywhere before the next step.

> **warn:** A rename is not safe because it is fast. The statement itself takes milliseconds, but every running process that still names the old column breaks the moment it commits. And even a millisecond ALTER needs a table lock, which can stall all traffic while it waits (lesson 9).

**Quiz:** Which order leaves a window in which some writes never reach display_name?
A. Add column, deploy write-both, backfill, deploy read-new, deploy write-new-only, drop old
B. Add column, backfill, deploy write-both, deploy read-new, deploy write-new-only, drop old
C. Add column, deploy write-both, backfill, deploy read-new, wait a week, deploy write-new-only, drop old
D. Add column, deploy write-both, deploy read-new after the backfill finishes, deploy write-new-only, drop old

*Answer:* B. Add column, backfill, deploy write-both, deploy read-new, deploy write-new-only, drop old. With the backfill before write-both, old pods keep writing only fullname after their rows were copied, and those changes are never copied again. Waiting a week or naming the order differently does not hurt; what matters is that write-both is everywhere before the backfill starts.

**Quiz:** Deploy C stops setting fullname in code but ships without the ignored_columns line, and `DROP COLUMN fullname` runs in the same release. Some Rails processes start raising errors on inserts into users. Why?
A. The drop rewrote the table and corrupted rows
B. Deploy C still writes fullname
C. The backfill had not finished
D. Running processes cached the old column list, which still includes fullname, until they restart

*Answer:* D. Running processes cached the old column list, which still includes fullname, until they restart. strong_migrations notes that Active Record caches database columns at runtime, so a dropped column causes exceptions until the app reboots. Telling the ORM to ignore the column, deploying, and only then dropping it avoids the window.

## Lesson 3: How dual writes silently diverge, and how to contain it

From the consistency models course: a single store can give every write one place in one order, so all readers agree on the latest value. Two separate stores give you two independent orders. A dual write is the application, not a database, trying to keep those two orders the same, and it has no way to do so.

Martin Kleppmann's essay on dual writes shows the two failure modes that follow: **race conditions** and **partial failures**.

**Animation: Two clients dual-write the same key**
1. Client 1 sets X = A. It writes the old store first, as the dual-write code says.
2. Client 2 sets X = B. Its write to the old store lands after client 1's, so the old store ends at B.
3. Client 2 is faster on its second write: X = B reaches the new store first.
4. Client 1's delayed write arrives last. Every request succeeded, yet the old store holds B and the new store holds A, and they stay that way until X is written again.

**Predict:** In the scene above, every request returned success. How would you find out that X differs between the stores?

*Answer:* Usually you would not, until something else breaks. No error was raised anywhere. Kleppmann's point is exactly this: the stores stay inconsistent until X is overwritten again, and you may discover it months later with no trace of how it happened.

That is why a migration needs an **independent check** (lesson 7) and a **repair path** (the backfill), not just dual writes.

How often does the race bite? Take a deliberately simple model: two clients each write the old store then the new store, and the four writes happen in some global order. Each client's old-store write always comes before its own new-store write, so an order is fixed by choosing which 2 of the 4 positions hold client 1's writes. There are $\binom{4}{2} = 6$ such orders (4 times 3 divided by 2). A short script enumerates them and applies **last-writer-wins** at each store: each store keeps whichever value reached it last, no matter which client started first.

**Animation: All six orders of four writes (simplified model)**
1. Columns 1 to 6 are the six global orders: A1A2B1B2, A1B1A2B2, A1B1B2A2, B1A1A2B2, B1A1B2A2, B1B2A1A2. A1 and A2 are client 1's writes to old then new; B1 and B2 are client 2's.
2. Each store keeps the last value it received. Old store: whichever of A1 and B1 came later. New store: whichever of A2 and B2 came later.
3. Orders 3 and 4 leave the stores different: the clients' writes are ordered one way at the old store and the other way at the new store.

In this toy model 2 of 6 orders diverge. Real rates depend on how often the same key is written concurrently and how much the two write latencies vary, so do not read 1 in 3 as a prediction. The lesson is that **any** overlap between two writers to one key can produce it.

The second failure mode needs no concurrency at all. The write to the old store commits, then the write to the new store fails: a timeout, a crash, a deploy that kills the process. Worse, a timeout is ambiguous: the new store may or may not have applied the write. Without a transaction spanning both stores, one side can be left behind. A transaction makes a group of writes take effect all together or not at all (that property is called atomicity), but each store can only promise this for its own writes.

Migrations still use dual writes, so the job is to contain these failures:

- **Pick one source of truth per phase.** In phase 1 the old store is authoritative. A failed write to the new store is logged and repaired later, not shown to the user.
- **Copy whole objects, not deltas.** Rewriting the full current object is idempotent: running it twice does no harm, though running it late still can unless the write carries a version (lesson 5). Stripe also copied existing objects lazily whenever they were updated.
- **Ramp up gradually.** Stripe raised the percentage of duplicated objects slowly while watching operational metrics, because the extra write adds load.
- **Rerun the backfill and keep comparing.** Drift that slips through is found by the completeness job (a rerun of the job that lists every old object missing from the new store, lesson 5) and the read comparisons (lesson 7), then repaired.

**Animation: Application dual writes vs one ordered log**
1. Application dual write: the app sends two independent writes. Nothing orders client 1's pair against client 2's pair, and either write can fail on its own.
2. Log-based alternative: the app writes only the old store. The database's transaction log already records every committed change in one order.
3. A change-data-capture (CDC) reader tails that log and applies changes to the new store in commit order. If it crashes, it resumes from its last log position.

The structural fix is to stop making two independent writes. Kleppmann's answer is to put every write into one totally ordered, append-only log and have each store apply that log in order. Totally ordered means every entry has one fixed position before or after every other entry; append-only means entries are only ever added at the end. A database already keeps such a log: the MySQL binlog (short for binary log), which records every committed change so replicas can copy it, and the PostgreSQL write-ahead log, where each change is recorded before the data files are updated so a crash can be recovered by replaying it. **Change data capture (CDC)** reads it and replays changes elsewhere. Netflix's DBLog paper lists schema migration among the uses of its CDC framework. One caveat: delivery from such a log is at least once, not exactly once, so whatever applies it must be idempotent. Lesson 4 shows what that requires.

When the app must also emit events (messages that tell other services what changed), the **transactional outbox** pattern writes the event into an outbox table in the same database transaction as the data change, and a CDC connector such as Debezium's outbox event router publishes it. Debezium is an open-source change data capture platform that streams database changes as events. Lesson 4 covers the full mechanism, including the consumer-side deduplication and per-aggregate ordering that make it correct.

> **key:** Two independent writes have no shared order and no shared atomicity. Either keep one store authoritative and repair the other, or derive the second store from the first store's commit log.

**Quiz:** A dual write does `old.increment(counter, 1)` then `new.increment(counter, 1)`, retrying the second call on timeout. After a week the new counters are slightly *higher* than the old ones. What is the most likely cause?
A. Clock skew between the two stores
B. A timed-out increment had actually been applied, so the retry applied it twice
C. The backfill copied counters that were already migrated
D. Last-writer-wins dropped some increments in the old store

*Answer:* B. A timed-out increment had actually been applied, so the retry applied it twice. A timeout does not mean the write failed. Retrying a non-idempotent delta (add 1) after an ambiguous failure double-applies it. Writing the full current value read from the source of truth, or making the operation idempotent with a request ID, removes the problem.

**Quiz:** Why does reading changes from the old store's transaction log remove the two-client race?
A. The log is stored on faster disks
B. The log batches writes, so they arrive together
C. The new store receives changes in the single order in which the old store committed them
D. CDC takes a lock on each row while it copies it

*Answer:* C. The new store receives changes in the single order in which the old store committed them. The race happens because the two stores order the same writes differently. A log consumer replays one commit order, so the new store ends with the same last value as the old store for every key once it catches up.

## Lesson 4: CDC under the hood: slots, offsets and idempotent apply

Lesson 3 ended with: derive the new store from the old store's commit log. That sentence hides three questions. Where exactly does the stream come from? What happens when the reader crashes? In what order do events arrive?

A tiny example frames all three. A reader applies event 105 to the new store, then crashes before it records that it got that far. When it restarts, it is handed event 105 again. Is that a bug? Only if applying 105 twice gives a different result from applying it once.

In PostgreSQL the stream comes from **logical decoding**: the docs define it as decoding the write-ahead log, which describes changes at the storage level, into an application-specific form such as a stream of rows. A consumer reads it through a **replication slot**, which the docs describe as a stream of changes that can be replayed in the order they were made on the origin server. Slots persist independently of the connection using them and are crash-safe.

Here is what a consumer receives for three transactions, from a throwaway PostgreSQL 17 cluster using the built-in `test_decoding` output plugin:

```
select slot_name from pg_create_logical_replication_slot('migrate', 'test_decoding');
insert into subs values (1,'basic'), (2,'basic');
update subs set plan='pro' where id=1;
delete from subs where id=2;
select lsn, xid, data from pg_logical_slot_peek_changes('migrate', NULL, NULL);

    lsn    | xid |                            data
-----------+-----+------------------------------------------------------------
 0/3B45DE8 | 762 | BEGIN 762
 0/3B45DE8 | 762 | table public.subs: INSERT: id[integer]:1 plan[text]:'basic'
 0/3B45ED0 | 762 | table public.subs: INSERT: id[integer]:2 plan[text]:'basic'
 0/3B45F88 | 762 | COMMIT 762
 0/3B45F88 | 763 | BEGIN 763
 0/3B45F88 | 763 | table public.subs: UPDATE: id[integer]:1 plan[text]:'pro'
 0/3B46020 | 763 | COMMIT 763
 0/3B46020 | 764 | BEGIN 764
 0/3B46020 | 764 | table public.subs: DELETE: id[integer]:2
 0/3B46090 | 764 | COMMIT 764
```
*Run locally on a scratch cluster (wal_level = logical). LSN is the log sequence number, the byte position in the WAL; xid is the transaction id.*

Three things to notice. Each transaction arrives whole, between `BEGIN` and `COMMIT`, in commit order. The `UPDATE` carries the full new row, though large values that did not change can be left out (set `REPLICA IDENTITY FULL`, or merge with the stored row). The `DELETE` carries only the key `id`: with a table's default **replica identity** (the PostgreSQL setting that decides which old column values are logged for updates and deletes), only the primary key of the deleted row is known.

The slot also keeps WAL until the consumer confirms it. On the same cluster, inserting 200,000 rows without reading the slot left it holding 26 MB of WAL, and `max_slot_wal_keep_size` was at its default of -1 (no limit). How that retention works and how to cap it is covered in the replication-quorums course, lesson 2, along with MySQL's equivalent positions (binlog file and offset, or GTID).

Now the crash. The PostgreSQL docs are explicit: "A logical slot will emit each change just once in normal operation. The current position of each slot is persisted only at checkpoint, so in the case of a crash the slot might return to an earlier LSN, which will then cause recent changes to be sent again when the server restarts." Avoiding ill effects is the client's job, for example by recording the last LSN it saw and skipping anything at or below it.

The local run shows the same contract from the consumer's side. `pg_logical_slot_peek_changes` returned the 10 rows above, and a second peek returned the same 10. `pg_logical_slot_get_changes` consumed them; after it, a peek returned 0 rows and `confirmed_flush_lsn` had moved to 0/3B46090. A consumer that applies rows and dies before confirming is in the peek situation: it will see them again.

Connectors add one more layer. Debezium's PostgreSQL connector uses the LSN in each event as its **offset** (its saved position), and Kafka Connect (the connector framework of Apache Kafka, a distributed log service) records the latest offset periodically in a separate Kafka topic (a named log, explained under Ordering below). If the process crashes, tasks stop without recording their most recent offsets, so replacement tasks may produce some of the same events again; the docs say the number of duplicates depends on the offset flush period and the volume of changes just before the crash, and that consumers should always anticipate some duplicate events.

Kleppmann, Beresford and Svingen (CACM 2019) state the general rule: a log subscriber checkpoints the latest LSN it processed and resumes from there after a crash, so it may process some events twice but never skips one. That is **at-least-once** delivery, and it means state updates must be **idempotent**: applying an event again leaves the same result.

**Animation: A crash between applying event 105 and saving the offset**
1. Events 101 to 104 are applied and offset 104 is saved. Both appliers agree with the source: likes = 8.
2. Event 105 (likes = 9) is applied by both. The process crashes before the next save_offset, so the saved position is still 104.
3. On restart the reader loads offset 104, so the stream resends event 105.
4. The delta applier adds 1 again and drifts to 10. The guarded applier sees 105 is not newer than its stored 105 and skips it.
5. Event 106 (likes = 10) arrives. The source ends at 10; the delta applier ends at 11, one replay too high. Computed with a short script.

Idempotent appliers come in three shapes:

- **Apply the full after-image** (the whole row as it is after the change). Replaying a run of events in order ends at the same row; in the script above, a plain overwrite also ended at 10.
- **Guard by version or LSN**: write only if the event is newer than what is stored. You need this as soon as anything else writes the same rows, such as a backfill (lesson 5) or a second stream. A row copied by a plain `SELECT` has no LSN, so guarding against the backfill needs a version written by the source (or DBLog's windows).
- **Record processed event ids** in the same transaction as the effect, and skip ids already seen. This covers side effects that cannot be expressed as "set the row to X".

Deltas ("add 1"), appends ("insert a history row") and external actions ("send an email") are not idempotent on their own.

**Ordering.** One log gives one order, but logs are partitioned to scale, and the CACM article notes there is no ordering guarantee across partitions. Debezium by default sends each table's events to its own Kafka topic, in the order they were generated, with a message key built from the table's primary key; per-key order holds when all of a key's events land in one partition. A transaction that touches two tables arrives as events on two topics, with no order between them, so an applier may see an order's line items before the order. (A Kafka topic is a named log split into partitions; order holds only within one partition, and a message key always maps to the same partition.)

**Deletes** arrive as a delete event followed by a **tombstone**: an event with the same key and a null value, which lets Kafka's log compaction drop every earlier event for that key. A change to a primary key becomes a delete and tombstone for the old key plus a create for the new one.

**Schema changes** need a plan of their own. PostgreSQL logical replication does not replicate DDL (the replication-quorums course, lesson 2). Debezium's docs warn that while a primary key definition changes there is a short period in which events can carry an inconsistent key, and recommend putting the database or application into read-only mode, letting Debezium process all remaining events, stopping it, changing the key, and restarting. Treat DDL on the source as an explicit step of the migration, not something the stream will carry for you.

Lesson 3 introduced the **transactional outbox** in two sentences; here is the whole mechanism. The service writes its data change and an event row into an `outbox` table in **one** local transaction, so either both commit or neither does. Debezium's outbox event router expects columns `id` (a unique event id, emitted as a message header), `aggregatetype` (appended to the topic name, so `order` events go to `outbox.event.order`), `aggregateid` (used as the message key, which the docs call important for keeping order in Kafka partitions), `type` and `payload`.

Debezium's outbox write-up even deletes the outbox row right away in the same transaction: log-based CDC reads the INSERT from the log, not the table, and the router filters out DELETE operations on the outbox table.

```
-- in the service's own transaction (PostgreSQL)
BEGIN;
INSERT INTO orders (id, customer_id) VALUES (1, 123);
INSERT INTO outbox (id, aggregatetype, aggregateid, type, payload)
  VALUES ('4d47e190-0402-4048-bc2c-89dd54343cdc', 'order', '1', 'OrderCreated', '{"id": 1}');
DELETE FROM outbox WHERE id = '4d47e190-0402-4048-bc2c-89dd54343cdc'; -- optional: the log keeps the INSERT
COMMIT;

# Debezium connector settings (from the Debezium docs; not run here)
transforms=outbox
transforms.outbox.type=io.debezium.transforms.outbox.EventRouter
tombstones.on.delete=false
```
*Outbox write in PostgreSQL plus the connector settings from the Debezium outbox docs and blog (configuration not run here).*

**Animation: Transactional outbox with consumer deduplication**
1. One local transaction inserts the order and the outbox row (event id 4d47, aggregate id 1). Either both commit or neither does, so there is no partial failure to repair.
2. The connector reads the INSERT from the log and routes it to the topic outbox.event.order, keyed by aggregate id 1 so all events for order 1 stay in one partition, in order.
3. The consumer applies the event and records id 4d47 as processed in the same local transaction as its own change.
4. The connector crashed before its offset flush, so after restart it publishes the same event again: at-least-once delivery.
5. The consumer finds 4d47 in its processed-id table and ignores the copy. Delivery was at least once; the effect happened exactly once.

The consumer side is the part that makes the pattern correct. In Debezium's example, the shipping service's handler first checks whether the event id was already processed, then applies it, then records the id, all inside one transaction; the post says this is to prevent duplicate processing caused by the at-least-once semantics of the pipeline, since the connector or the consumer can fail before acknowledging an event.

> **key:** CDC gives one commit order per source and no lost events. It does not give exactly once. Make every apply idempotent: full after-images, a version or LSN guard, or processed event ids committed together with the effect.

> **warn:** Drop the slot when the migration ends. The PostgreSQL docs warn that a slot prevents removal of WAL and catalog rows even with no consumer connected, and that in extreme cases this can force the database to shut down to prevent transaction ID wraparound.

**Quiz:** A new-store applier must survive connector restarts and a backfill writing the same table. Which design is safe?
A. Run `UPDATE counters SET n = n + 1` for each increment event
B. Commit the offset first, then apply the event, so nothing is applied twice
C. Upsert the event's full row only if the event's LSN or version is newer than the stored one
D. Insert each event's row with a plain INSERT and stop on duplicate-key errors

*Answer:* C. Upsert the event's full row only if the event's LSN or version is newer than the stored one. A guarded upsert gives the same result however often an event is replayed, and refuses older data from the backfill. Increments double-apply on replay. Saving the offset before applying turns at-least-once into at-most-once: a crash in between loses the event. A plain INSERT halts the stream on the first replay.

**Quiz:** Orders and their line items are written in one source transaction. Debezium sends them to two topics, `orders` and `order_lines`, and the new-store applier consumes both. What must the applier tolerate?
A. Nothing: one source transaction is delivered as one unit across topics
B. Line items arriving before their order, because there is no ordering between topics
C. Events for the same order arriving out of order within the orders topic
D. Line items being dropped if the order event is late

*Answer:* B. Line items arriving before their order, because there is no ordering between topics. Order holds within a partition, and by key when a key always maps to one partition. Two topics are independent logs with no ordering between them, so the applier must accept a line item whose order has not arrived yet (or buffer it) instead of failing a foreign-key check.

## Lesson 5: Backfilling history without overwriting newer writes

Dual writes cover the future. The **backfill** covers the past: it copies every object that exists only in the old store. Stripe found that the costliest part was simply *finding* the objects to migrate, since scanning the production database would mean many expensive queries.

So they moved the search offline. Database snapshots (point-in-time copies of the data) were loaded into a Hadoop cluster, and a Scalding (a Scala library for MapReduce jobs) job listed every subscription ID that needed copying. Hadoop is open-source software for storing and processing very large datasets across many machines. MapReduce is its batch model: a map step processes every record in parallel, and a reduce step groups the results by key and combines them. A multi-threaded fleet of processes then copied those IDs in parallel. Finally they **ran the Scalding job again** to confirm that no subscription was missing from the new table.

**Animation: Backfill wall-clock time vs number of workers**
1. 100 million objects at 1 s each. One worker needs 27,778 hours (3.17 years), Stripe's 'over three years'.
2. Time falls as 1/P: 100 workers take 277.8 hours, 1,000 take 27.8 hours. Simplified: real speedup stops when the database, not the workers, is the bottleneck.
3. Cheaper per-object work moves the whole line down. Drag both sliders: the knobs are fewer seconds per object and more workers, both bounded by production load.

Parallelism solves the time problem but creates a correctness problem. A backfill worker does *read old, then write new*, and those two steps are not atomic. Any dual write that lands on the same object between them is newer than what the worker is holding.

**Predict:** A backfill worker reads subscription S, then pauses for 50 ms. During the pause, the app dual-writes a change to S. What should the worker's write do?

*Answer:* It must **not** replace the newer value. Anything the dual write put in the new store reflects a later state of S than the worker's copy.

The next figure shows the blind overwrite, and the simplest guard.

**Animation: A backfill overwrites a newer value**
1. The backfill reads subscription S from the old store: plan = basic.
2. Before the worker writes, a user upgrades. The app dual-writes plan = pro to both stores.
3. The worker now writes the stale copy it read earlier. A blind overwrite replaces pro with basic in the new store.
4. With insert-if-absent instead, the write finds S already present (the dual write put it there) and does nothing. The newer value survives.

Three ways to make a backfill write safe:

- **Insert if absent.** If the row is already in the new store, some newer write put it there (as long as the dual write upserts the whole object), so skip it. GitHub's gh-ost, a MySQL schema change tool covered in lesson 8, copies rows into its new (ghost) table with `INSERT IGNORE ... SELECT`. INSERT IGNORE skips any row whose key already exists instead of failing, so the copy never overwrites a row that gh-ost's stream of live changes already applied.
- **Version check.** Keep a version number or update counter on each object and write only if the incoming version is higher (a conditional or compare-and-set write).
- **Order against the log.** If the new store is fed from the old store's change log, interleave the backfill with that log so a copied row can never land after a newer event for the same key. That is DBLog's watermark algorithm, next.

**Quiz:** A backfill uses insert-if-absent. A user deletes subscription S: the dual write deletes it from both stores. A backfill worker had read S from the old store just before the delete, and writes it to the new store just after. What happens?
A. S comes back to life in the new store, because after the delete there is no row to block the insert
B. Nothing: insert-if-absent skips S because it already exists
C. The insert fails with a foreign-key error
D. The old store also gets S back

*Answer:* A. S comes back to life in the new store, because after the delete there is no row to block the insert. Insert-if-absent treats a missing row as never copied, but here it is missing because it was deleted. The fix is to remember deletes (a tombstone row or a version that marks deletion), or to order the copy against the change log so the delete is applied after the copied row.

The quiz is why the key callout below insists that deletes are remembered. There are two standard ways.

- **Soft deletes or tombstones.** Instead of removing the row, the source of truth marks it deleted and bumps its version, and the new store keeps a **tombstone**: a row that says "deleted at version 4" (a row in the table, not the null-valued Kafka message lesson 4 also calls a tombstone; both exist so a delete is not forgotten). The backfill's conditional write (apply only if the incoming version is newer) then refuses the stale copy. Tombstones can be purged after the migration, once no backfill can race with them.
- **Order the copy against the log.** A change stream carries the delete as an event. In DBLog's algorithm below, a delete inside the window removes that key from the chunk just as an update does, so the old row is never emitted after the delete.

**Animation: The delete quiz replayed with a tombstone**
1. The worker reads S from the old store: plan = basic, version 3.
2. The user deletes S. The old store marks S deleted at version 4 instead of removing it, and the dual write puts a version 4 tombstone in the new store.
3. The worker writes its copy conditionally: version 3 is not newer than 4, so the write does nothing.
4. S stays deleted in both stores. Without the tombstone the slot was empty and insert-if-absent brought S back; the lab in lesson 6 counts both cases.

```
INSERT INTO subs_new (id, plan, ver, deleted)
VALUES (%s, %s, %s, %s)
ON CONFLICT (id) DO UPDATE
  SET plan = EXCLUDED.plan, ver = EXCLUDED.ver, deleted = EXCLUDED.deleted
  WHERE subs_new.ver < EXCLUDED.ver;   -- older copies, including stale backfill rows, do nothing
```
*A versioned conditional write in PostgreSQL syntax, used by both the dual write and the backfill. Lesson 6 runs the SQLite equivalent.*

Netflix's **DBLog** (Andreakis and Papapanagiotou, 2020) captures a table's full state while it keeps streaming changes from the transaction log, without locks and without stalling the log for long. It selects rows in primary-key chunks and brackets each select with two **watermarks**: single-row updates to a dedicated watermark table, each writing a fresh universally unique identifier (UUID), which show up in the change log. The one written before the select is the low watermark, the one after is the high watermark, and the stretch of log between them is the window.

The select ran somewhere between the low and the high watermark, but the exact position is unknown. So any chunk row whose key also appears in the log *inside the window* is dropped from the chunk; the log event, which is at least as new, wins. The remaining chunk rows are emitted at the high watermark, before any later log event. For this to work the database must emit changes in commit order and the select must see everything committed before it runs (the paper calls these non-stale reads).

**Animation: DBLog watermark chunk selection on keys k1 to k6**
1. Steps 1 and 2: pause log processing and write a low watermark (a UUID update to a watermark table). It appears in the change log like any other row change.
2. Step 3: select the next chunk by primary key. The values are whatever was committed when the select ran, at some unknown point after the low watermark.
3. Steps 4 and 5: write a high watermark and resume reading the log. Between the two watermarks the log shows updates to k2 (now 21) and k4 (now 41).
4. Step 6: inside the window, every key that has a log event is dropped from the chunk, because we cannot tell whether the select saw the old or the new value. Log events go out as they arrive.
5. Step 7: at the high watermark, the remaining chunk rows k1, k3, k5, k6 are emitted. Every key now has its latest value and no old row overwrote a newer event.

```
pause log processing
lw, hw = uuid(), uuid()
update watermark_table set value = lw        # low watermark
chunk = select next chunk by primary key     # pk index scan with a LIMIT
update watermark_table set value = hw        # high watermark
resume log processing

in_window = False
for e in change_log:
    if e is watermark(lw): in_window = True
    elif e is watermark(hw):
        emit_all(chunk)                      # rows not touched in window
        in_window = False
    else:
        if in_window and e.key in chunk:
            chunk.remove(e.key)              # log event is newer: drop row
        emit(e)
```
*DBLog Algorithm 1, condensed from the paper (pseudocode).*

Debezium's incremental snapshots work the same way: they sort each table by primary key, read it in chunks (1,024 rows by default), and use a snapshot window to drop buffered snapshot rows that collide with streamed events for the same key. Progress is tracked, so an interrupted snapshot resumes where it stopped instead of starting over.

> **key:** A backfill copy is always an *old* view of a row. Whatever mechanism you use (insert-if-absent, versions, or watermarks), it must guarantee that a backfilled row can never land after a newer write for the same key, and that deletes are remembered.

**Quiz:** In DBLog, why drop a chunk row whose key changed inside the window, rather than keep the chunk's value?
A. The chunk value is always older than the log event
B. The select's exact log position is unknown, so its value may be older than the event; the event is at least as new, so emitting it alone is always safe
C. Dropping rows makes chunks smaller and faster to emit
D. Log events contain more columns than chunk rows

*Answer:* B. The select's exact log position is unknown, so its value may be older than the event; the event is at least as new, so emitting it alone is always safe. The select happened somewhere inside the window, so for a key changed in the window it may have read the value before or after that change. Keeping the log event, which is the latest committed change for that key up to that point, is correct either way; keeping the chunk row could reintroduce an older value.

## Lesson 6: Build it: a migration you can break, in SQLite

The last few lessons claimed that a blind backfill clobbers newer writes, that insert-if-absent resurrects deletes, that two dual-writers race, and that a crash between two writes leaves a hole. This lab makes each of those happen, counts it, and fixes it, in about 150 lines of Python using only the standard library's `sqlite3` module.

Two tables in one in-memory SQLite database, `old` and `new`, stand for the two stores. Every row has a key `k`, a value, a version `ver` and a `dead` flag. App writers and backfill workers are Python generators: each `yield` is a point where another actor may run next.

A **scheduler** picks which actor takes its next step, using a random generator seeded with the run's seed. The same seed always gives the same interleaving, so any divergence it finds can be replayed exactly. Each run starts with 200 keys, 150 of them already in the old store (the history the backfill must copy), then performs 300 app writes, 20 percent of them deletes, while two backfill workers each copy half of the keys. Every variant runs 1,000 seeds, and at the end the live rows of the two stores are compared key by key.

```
import random, sqlite3, sys, hashlib

def backfill(db, keys, mode):
    for k in keys:
        row = db.execute("select val, ver, dead from old where k=?", (k,)).fetchone()
        yield                          # the gap between reading old and writing new
        if row is None: continue
        val, v, dead = row
        if mode == "blind": new_write(db, "blind", k, val, v, dead)
        elif mode == "ifabsent":
            db.execute("insert or ignore into new values (?,?,?,0)", (k, val, v))
        else: new_write(db, "versioned", k, val, v, dead)
        yield

def run(seed, variant, nw=2):
    rng = random.Random(seed); db = setup(rng)   # 200 keys, 150 already in old
    actors = writers(db, rng, variant, nw) + [backfill(db, s, mode(variant))
                                             for s in (range(0, 200, 2), range(1, 200, 2))]
    while actors:                      # seeded scheduler: one step of one actor
        a = rng.choice(actors)
        try: next(a)
        except StopIteration: actors.remove(a)
    if variant == "crash+rerun":       # repair pass after the writers stop
        for _ in backfill(db, range(KEYS), "versioned"): pass
    return db, diff(db)                # missing / resurrected / stale keys
```
*Excerpt of lab.py: the backfill worker and the seeded scheduler. setup, writers, mode and diff are short helpers in the full file.*

**Step 1: naive.** One app writer dual-writes (old store, then new store), deletes are hard deletes, and the backfill blindly overwrites. Result: 62 of 1,000 seeds end with the stores different, 66 bad keys in total: 54 stale and 12 resurrected.

Seed 16 shows the clobber of lesson 5 exactly. Key 14 ends with `w671312` in the old store and `h14`, its original history value, in the new one: a backfill worker read `h14`, the writer then updated both stores, and the worker wrote its stale copy over the newer value.

**Predict:** Change only the backfill write to `INSERT OR IGNORE` (insert if absent). Of the 66 bad keys, how many remain, and of which kind?

*Answer:* **12, all resurrected.** The 54 stale keys disappear: a row the dual write already put in the new store now blocks the stale copy. But a delete leaves no row behind to block anything. In seed 28, key 92 is deleted from both stores while a worker holds an old copy, and the worker then inserts `h92` into the empty slot.

That is the delete quiz of lesson 5, now in code: the 12 resurrections were in the naive run too, untouched by the fix.

**Step 2: two writers.** Keep insert-if-absent but let two app writers run, so writes to the same key can overlap. Divergence jumps to 195 seeds and 215 bad keys: 127 stale, 68 resurrected, 20 missing. These are the races of lesson 3, where the two stores apply the same pair of writes in different orders, now adding to the backfill's resurrections.

```
def new_write(db, mode, k, val, v, dead):
    if mode == "blind":
        if dead: db.execute("delete from new where k=?", (k,))
        else: db.execute("insert or replace into new values (?,?,?,0)", (k, val, v))
    else:  # versioned upsert: apply only if strictly newer; deletes are tombstones
        db.execute("""insert into new values (?,?,?,?) on conflict(k) do update
            set val=excluded.val, ver=excluded.ver, dead=excluded.dead
            where excluded.ver > new.ver""", (k, val, v, dead))

def applier(db, rng, done):            # mini CDC over a change table
    offset, committed = 0, 0
    while True:
        batch = db.execute("select seq,k,val,ver,dead from changes where seq>? "
                           "order by seq limit 5", (offset,)).fetchall()
        if not batch:
            if all(done): return
            yield; continue
        for seq, k, val, v, dead in batch:
            new_write(db, "versioned", k, val, v, dead); offset = seq
            yield
        if rng.random() < 0.3:         # crash before saving the offset: replay
            offset = committed
        else:
            committed = offset
```
*Excerpt of lab.py: the versioned conditional write (SQLite upsert syntax) and the change-table applier used in step 5.*

**Step 3: versions and tombstones.** The old store now keeps deleted rows with `dead = 1` (a **soft delete**) and bumps `ver` on every write inside its own transaction. Every write to the new store, from the app or the backfill, is the conditional upsert above: it applies only if the incoming version is strictly newer. The backfill copies dead rows too, so a delete is a **tombstone** with a version, not an absence.

Result: **0 of 1,000 seeds**. Notice that the version check also removed the two-writer race. Versions are assigned by the source of truth, so a late write carrying an older version is simply rejected. Notion's sharding write-up puts the same rule in one line: a backfill should compare record versions before writing old data, skipping records with more recent updates.

**Step 4: crash between the two writes.** Same as step 3, but with a 2 percent chance that the process dies after the old store commits and before the new store write. Result: 902 seeds and 2,388 bad keys. Versions cannot help, because nothing ever arrives to be compared. That is lesson 3's partial failure.

The repair is the rerun from lesson 3: running the versioned backfill over all keys once more after the writers stop brings it back to **0 of 1,000**. A versioned backfill is safe to rerun at any time, which is what makes it a repair path.

**Step 5: a change table instead of dual writes.** The writer now inserts a row into a `changes` table in the **same transaction** as its old-store write, like a database trigger (code the database runs on every write, lesson 8) or the audit log table Notion used (lesson 10) would. An applier reads the table in `seq` order, five rows at a time, applies each with the versioned write, and after each batch crashes 30 percent of the time before saving its offset, so batches are replayed. Two writers, versioned backfill. Result: **0 of 1,000 seeds**, despite constant replays: the change row commits atomically with the data, and replaying is idempotent (lesson 4).

**Animation: Seeds with any divergence, out of 1,000**
1. Steps 1 and 2: insert-if-absent cuts 62 seeds to 12 (only resurrected deletes remain), but a second writer brings back the dual-write race: 195 seeds.
2. Step 3: versions assigned by the old store plus tombstones and conditional writes reach zero, even with two writers.
3. Step 4: a 2 percent crash between the two writes breaks 902 seeds; versions cannot fix writes that never arrive. A versioned rerun repairs them all.
4. Step 5: one atomic write plus an ordered change table and an idempotent applier: zero, with 30 percent of batches replayed.

```
$ python3 lab.py 1000
variant       seeds diverged  bad keys  missing  resurr  stale
naive w1             62/1000        66        0      12     54
ifabsent w1          12/1000        12        0      12      0
ifabsent w2         195/1000       215       20      68    127
versioned w2          0/1000         0        0       0      0
crash w2            902/1000      2388      422     401   1565
crash+rerun w2          0/1000         0        0       0      0
cdc w2                0/1000         0        0       0      0
compare seed 0 (crash variant): 2 divergent keys, found [30, 84]
  with 56 range hashes (vs 400 for row by row), key ranges hashed: 292
```
*Real output of the full lab (Python 3 with SQLite 3.54, under half a minute). The last line is wrapped and the list of drilled ranges that follows it is omitted.*

**Step 6: find the bad keys without comparing every row.** A **chunked checksum** hashes each primary-key range on both stores and compares only the hashes; a range whose hashes differ is split into smaller ranges and compared again, down to single keys. On seed 0 of the crash variant (2 bad keys), ranges of 25 keys found keys 30 and 84 with 28 range hashes per store, 56 in all, instead of 200 rows per store.

Be precise about the saving: every row was still read and hashed at the top level, plus 92 re-reads while drilling down. What shrinks is the comparison and the data sent between the stores, which is what matters when they sit on different machines. Lesson 7 scales this up.

```
def chunk_hash(db, t, lo, hi):
    h = hashlib.sha256()
    for row in db.execute(f"select k,val from {t} where k>=? and k<? and dead=0 order by k", (lo, hi)):
        h.update(repr(row).encode())
    return h.hexdigest()

def compare(db, lo=0, hi=KEYS, chunk=25, stats=None):
    """Hash each primary-key range on both stores; split mismatching ranges."""
    stats = stats if stats is not None else {"queries": 0, "bad": []}
    for a in range(lo, hi, chunk):
        b = min(a + chunk, hi); stats["queries"] += 2
        stats["keys"] = stats.get("keys", 0) + (b - a)
        stats.setdefault("trace", []).append((a, b))
        if chunk_hash(db, "old", a, b) != chunk_hash(db, "new", a, b):
            if b - a == 1: stats["bad"].append(a)
            else: compare(db, a, b, max(1, (b - a) // 2), stats)
    return stats
```
*Excerpt of lab.py: the recursive range comparer.*

> **key:** Each fix answers one failure: insert-if-absent stops clobbering, tombstones stop resurrection, versions from the source of truth stop races, and only a single atomic write (plus an ordered log) or a repair pass handles the crash between two writes.

**Quiz:** With insert-if-absent and one writer, 12 keys diverged, all resurrected deletes. Which change brings this to zero without adding a change table?
A. Go back to blind overwrites, so the backfill always writes the latest value it read
B. Add more backfill workers so the copy finishes sooner
C. Retry each failed write to the new store
D. Soft deletes with versions, and backfill and app writes that apply only if the version is newer

*Answer:* D. Soft deletes with versions, and backfill and app writes that apply only if the version is newer. Resurrection happens because a deleted row leaves nothing to block the stale insert. A versioned tombstone does block it. Blind overwrites made it worse (66 bad keys), more workers only change the timing, and there were no failed writes in that variant.

**Quiz:** In the crash variant, the versioned conditional write is still in place, yet 2,388 keys diverge. Why does the version guard not help?
A. The guard compares versions with the wrong operator
B. The crashes corrupt the version column
C. The guard only rejects older writes that arrive; a write lost between the two stores never arrives
D. SQLite does not support conditional upserts

*Answer:* C. The guard only rejects older writes that arrive; a write lost between the two stores never arrives. A version check decides between two values that both reach the new store. A crash after the old store commits means the new store never hears about the write, so there is nothing to compare. Only a repair pass or making the second write come from the same atomic commit (step 5) closes that hole.

## Lesson 7: Proving the new read path before trusting it

Once the stores are in sync, phase 2 moves reads to the new store. Stripe did not trust the backfill blindly: they used GitHub's **Scientist** library to read from both tables in production and alert when the results differed. Only after everything matched did they switch reads.

Scientist calls the existing code the **control** (a `use` block) and the new code the **candidate** (a `try` block). Running the two side by side on real traffic is often called a *shadow read*.

```
require "scientist"

class SubscriptionReader
  include Scientist

  def for_customer(customer)
    science "subscriptions-read-path" do |e|
      e.use { customer.subscriptions }                         # old store
      e.try { Subscription.where(customer_id: customer.id).to_a } # new store
      e.compare { |control, candidate| control.map(&:id).sort == candidate.map(&:id).sort }
    end # always returns the control value
  end
end
```
*Illustrative Scientist experiment for this migration (Ruby). The compare block decides what counts as equal. With the default experiment class the candidate never runs: define your own class with enabled? and publish first.*

**Animation: One read inside a Scientist experiment**
1. The read path calls the experiment. `enabled?` (for example a percentage) and `run_if` decide whether the candidate runs at all this time.
2. Both blocks run, in random order, and each one is timed. The `use` block reads the old store; the `try` block reads the new store.
3. The results differ, so the experiment publishes a mismatch with both values for an engineer to inspect.
4. The caller always gets the control value. Users never see the candidate's answer, and a candidate exception is recorded, not raised.

According to the Scientist README, `run` decides whether to run the candidate, randomizes the order of the two blocks, measures their wall and CPU time, compares the results (with `==` unless you give a `compare` block), swallows and records exceptions from the candidate, and publishes everything. It **always returns the control value**.

Three knobs matter during a migration:

- `enabled?` on your experiment class decides how often the experiment runs; the README's example is a percentage check. Ramp it up gradually, because the candidate adds load and latency.
- `run_if` disables the experiment for some requests, such as non-staff users.
- `ignore` blocks mark known, understood mismatches so they do not drown real ones.

> **warn:** Scientist is for code that only reads. Its README says that because the candidate may or may not run, it is only safe for wrapping methods that do not change data. Write paths need different checks, such as comparing stored rows after the fact.

How much comparison is enough? If each read independently has probability $p$ of exposing a bug, one read misses the bug with probability $1 - p$. Because the reads are independent, all $n$ compared reads miss it with probability equal to the quantity $1 - p$ raised to the power $n$. So the chance of seeing at least one mismatch is one minus that:

$$
P(\text{detect}) = 1 - (1-p)^{n}, \qquad n_{95} = \frac{\ln 0.05}{\ln(1-p)} \approx 299{,}572 \ \text{for}\ p = 10^{-5}
$$
*Simple model: independent reads, a fixed bug rate. Real bugs cluster on rare object shapes, which makes them harder to hit, not easier.*

To find how many reads give 95 percent confidence, set that chance of missing equal to 0.05 and take the natural log of both sides: $n$ times the natural log of the quantity $1 - p$ equals the natural log of 0.05. Dividing, $n$ equals the natural log of 0.05 divided by the natural log of the quantity $1 - p$. For $p = 10^{-5}$ that is about minus 2.996 divided by about minus 0.00001, roughly 299,572 reads.

**Animation: Chance of seeing at least one mismatch**
1. If 1 read in 100,000 disagrees, 20,000 clean comparisons are weak evidence: you would see no mismatch 81.9 percent of the time.
2. You need about 299,572 compared reads to see a 1e-5 bug with 95 percent probability (n = ln 0.05 / ln(1 - p)).
3. Every factor of 10 rarer needs 10 times more comparisons. Drag p: rare bugs are exactly the ones a short experiment misses. Simplified: assumes independent reads.

Turn that into a schedule. Suppose (a stated example, not Stripe's numbers) the read path serves 2,000 reads per second and the experiment runs on 1 percent of them. That is 20 compared reads per second, and a day has 86,400 seconds, so 1,728,000 compared reads per day. Multiplied by $p = 10^{-5}$, a bug would show up about 17 times a day, and you would be nearly certain to see it within a day. At the same rate, a quiet hour proves much less.

Shadow reads only test what users happen to read. To show the **whole** table was copied, compare the data in bulk. The lab in lesson 6 used **chunked checksums**: hash each primary-key range on both sides, compare the hashes, and split only the ranges that differ.

Percona's [pt-table-checksum](https://docs.percona.com/percona-toolkit/pt-table-checksum.html) does this for MySQL replicas. It divides each table into chunks along an index (preferably the primary key), checksums each chunk with a single `REPLACE..SELECT` query, and keeps resizing chunks so each checksum query takes about 0.5 s by default; it pauses when replicas fall behind.

**Animation: Drilling into mismatching ranges (lab seed 0, 200 keys)**
1. Eight ranges of 25 keys each; each store hashes its rows per range (first 4 hex digits of SHA-256 shown). Only hashes cross between stores.
2. Ranges starting at 25 and 75 differ; the other six match and are never looked at again.
3. Each bad range splits in three (25, 37, 49 and 75, 87, 99). Only the pieces starting at 25 and 75 still differ.
4. Two more splits narrow it to ranges 28 to 30 and 84 to 86.
5. Single keys: 30 and 84 are the divergent rows, found with 28 range hashes per store instead of 200 row comparisons. Both were writes lost between the two stores.

The hard part is comparing while writes continue: a row can differ only because one side has not applied its latest change yet. Real tools take one of three approaches:

- **Compare at the same point in the stream.** pt-table-checksum runs its checksum queries on the source and lets them flow through statement-based replication, so each replica computes the chunk at the same place in its change stream. Vitess's [VDiff](https://vitess.io/docs/reference/vreplication/vdiff/) (lesson 10) compares consistent snapshots of source and target.
- **Re-check after the lag drains.** [AWS DMS validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html) in a CDC validation-only task delays validation based on average latency and retries failures several times before reporting them.
- **Sample.** Notion verified contiguous ranges of the UUID space starting from random UUIDs, because a full table scan was too expensive.

Detection is half the job. A **reconciliation job** repairs what the comparison finds, and the safest repair is the versioned backfill itself, rerun over the bad keys (lesson 6 reran it over every key, which took the crash variant from 902 diverged seeds to 0). Percona pairs pt-table-checksum with pt-table-sync for the same reason. Notion added a human safeguard too: the migration logic and the verification logic were written by different people, so one misunderstanding could not hide in both.

> **warn:** Not every mismatch is a bug in the new store. If the new store is fed asynchronously, from a queue or a CDC stream, it is eventually consistent with the old one: a read right after a write can compare a fresh control with a candidate that is milliseconds behind. Measure that lag, and only `ignore` such cases after confirming they converge.

> **key:** Switch reads only when sustained, high-volume comparison shows zero unexplained mismatches, and keep dual writes running so the switch can be undone by a flag.

**Quiz:** An experiment compared 20,000 reads with zero mismatches. The new path actually returns wrong data on 1 read in 100,000. How likely was this clean result?
A. About 1.8 percent
B. About 18 percent
C. About 50 percent
D. About 82 percent

*Answer:* D. About 82 percent. The probability of no mismatch is (1 - 0.00001) to the power 20,000, which is about 0.819. A clean run that short says little about rare bugs; you need roughly 300,000 comparisons for 95 percent confidence at this rate.

**Quiz:** The candidate block raises an exception on 2 percent of reads during the experiment. What do users see?
A. Errors on 2 percent of requests
B. Errors only when the experiment is enabled
C. The normal control result; the exceptions are recorded as mismatches for engineers
D. A retry against the old store after a delay

*Answer:* C. The normal control result; the exceptions are recorded as mismatches for engineers. Scientist swallows and records exceptions raised in the try block and returns the control value. The README does warn that it does not protect against candidate timeouts, so slow candidates can still hurt users.

**Quiz:** A chunked comparison between the old store and a CDC-fed new store finds 40 mismatched keys at peak traffic. Re-checked an hour later, 3 still differ. What is the right reading?
A. All 40 are bugs, since any mismatch means the copy is broken
B. The comparison is unreliable during writes, so ignore all 40
C. 37 were replication lag that converged; the 3 that persist are real divergence to repair and explain
D. Run the comparison again at peak traffic until it reports zero

*Answer:* C. 37 were replication lag that converged; the 3 that persist are real divergence to repair and explain. A key that differs only because the new store is milliseconds behind will match once the lag drains, which is why tools re-check mismatches or compare at one stream position. Keys that still differ afterwards are real: repair them with the versioned backfill and find the cause.

## Lesson 8: Flipping writes, cutting over and deleting the old path

Phase 3 reverses the direction of the copy. Until now, data was written to the old store and copied to the new one. Stripe changed each write path to **write the new store first and then archive to the old one**, keeping the two consistent at every step so each change could be watched.

Stripe called this refactor arguably the most challenging part of the migration: subscription logic (updates, prorations, renewals; a proration charges a partial amount when a plan changes partway through a billing period) spanned thousands of lines across multiple services. They split it into the smallest code paths they could, never changed more than a few hundred lines at once, and ran more Scientist experiments along the way.

```
class Customer
  def subscriptions
    Opus::Error.hard("Accessing subscriptions array on customer")
  end
end
```
*From Stripe's post: the old field raises an error if anything still calls it, so a missed path fails loudly.*

Phase 4 removes the old path. When no code reads the old `subscriptions` field, the archive write is deleted and the new table becomes the only source of truth. Old data is removed the same way it was copied: lazily first (Stripe emptied the array whenever a subscription was loaded), then with a final Scalding job and migration that found every object still holding old data.

**Animation: Where rollback is a flag flip (illustrative, no real durations)**
1. Phase 1: dual writes ramp up, then the backfill runs and the completeness job is rerun. Reads still use the old store.
2. Phase 2: comparisons run, then reads move to the new store. Both stores still receive every write, so moving reads back is safe.
3. Phase 3: write paths flip one by one to new first, then archive to old. The old store is still current, so a broken path can be flipped back.
4. Phase 4: old writes stop and old data is deleted lazily, then by a final job. From the marker on, there is no cheap way back.

The same pattern shrinks to a single table when you change its schema in place, which is what online schema change tools do. GitHub's **gh-ost** creates an empty *ghost* table with the new schema, copies rows over in chunks along a unique key, and at the same time reads the MySQL binary log as if it were a replica, applying every change to the original table onto the ghost table. The part of gh-ost that applies those changes is called the applier. The final swap, when the ghost table takes the original's name and starts serving traffic, is the **cut-over**. It needs no triggers (code the database runs automatically on every insert, update or delete of a table), and it can throttle, pausing all of its writes, when replication lag (how far replicas trail the primary database) or load gets high.

Older tools used triggers instead. pt-online-schema-change, from the Percona Toolkit (hence the pt prefix), adds `AFTER INSERT`, `AFTER UPDATE` and `AFTER DELETE` triggers that apply each change to the new table in the same transaction: a synchronous dual write done by the database.

**Predict:** gh-ost has locked the original table for writes. Why can it not run the rename to the ghost table right away?

*Answer:* Because the copy is **asynchronous**: changes reach the ghost table through the binary log, so at the moment of locking there are still events in the pipeline that have not been applied. Swapping now would serve a table missing the last writes.

gh-ost first drains that backlog while writes are blocked: gh-ost writes a marker into its changelog table and waits for that marker to come back through the binary log, which proves every earlier event was applied. Only then does it swap the tables, and the swap itself needs a trick in MySQL (the sentry figure below). If a connection dies or a timeout fires, the rename does not happen and everything returns to the state before cut-over.

**Animation: gh-ost style cut-over: lock, drain, swap (simplified model)**
1. Before cut-over the applier trails the binary log. In this model it has 2,000 events left to apply when the cut-over starts at t = 100 ms.
2. The original table is locked for writes, so the backlog stops growing. Writes queue up and wait.
3. At 10,000 events per second the backlog drains in 2,000 / 10,000 s = 200 ms. Only then is the ghost table complete.
4. The atomic rename swaps the ghost table in and blocked writes proceed against it. If anything times out instead, the lock is released and the original stays in place.

The swap has a MySQL-specific catch. gh-ost's cut-over doc, written for older MySQL, says MySQL supports an atomic swap but does not allow a connection to swap tables it holds under lock (the MySQL 8.4 manual now permits renaming WRITE-locked tables). The older Facebook tool renamed in two steps, leaving a moment when the table does not exist and queries fail.

gh-ost's atomic cut-over (detailed in [issue 82](https://github.com/github/gh-ost/issues/82)) uses two connections and a **sentry table**: a placeholder created under the name the original table will be renamed to, so a premature RENAME cannot succeed. Connection 1 locks both tables; connection 2 issues the atomic `RENAME TABLE tbl TO tbl_old, ghost TO tbl`, which blocks. The issue notes that a blocked RENAME is always prioritized over blocked INSERT, UPDATE and DELETE statements, no matter who came first, and that replication sees only the RENAME: one atomic two-table swap.

**Animation: gh-ost atomic cut-over with a sentry table**
1. Connection 1 creates the sentry table tbl_old, then locks tbl and tbl_old for writes.
2. New app writes on tbl block behind the lock, and gh-ost waits until every binlog event up to the lock has reached the ghost table.
3. Connection 2 issues the atomic RENAME. It blocks too, and MySQL will run it before the queued DML. gh-ost confirms it is waiting in the process list.
4. Connection 1 drops the sentry and unlocks. The RENAME runs first, swapping the ghost in; the blocked writes then proceed on the new tbl.
5. Failure case: if connection 1 dies earlier, its lock is released and the RENAME fails because tbl_old still exists. The original table stays, and gh-ost can try again.

gh-ost's docs also show how to build trust in the copy itself: GitHub continuously ran "trivial" migrations (no real column change) on production replicas, stopped replication, cut over and back, and compared checksums of the original and ghost tables, expecting zero failures. That is the write-side counterpart of the read comparisons in lesson 7.

Choosing a mechanism:

- **Application dual writes**: work across any two stores and any data model change, but you own the races, partial failures and repair.
- **Triggers in the same database**: atomic with the original write, but add load and lock contention to every write on a hot table.
- **Log-based copy (gh-ost, CDC, DBLog)**: one commit order and pausable, but asynchronous, so a cut-over must drain the lag.
- **Native online DDL** (lesson 9): no copy at all, when the database can change the table in place.

> **warn:** Common failure modes: a write path nobody knew about keeps writing only the old store (find it with loud errors and comparisons); deletes resurrected by the backfill; reads switched before the completeness job is rerun; and deleting old data before every reader of the old field is gone.

> **key:** Move one thing at a time, keep one store complete until the very end, and measure agreement continuously. The deletion in phase 4 is the only step that should be hard to undo.

**Quiz:** Midway through phase 3, the new write path for prorations is found to compute the wrong amount. Most other paths already write the new store first and archive to the old one. What is the safest response?
A. Restore the new store from last night's backup
B. Pause all writes until the bug is fixed
C. Delete the old store so the two cannot disagree
D. Flip the prorations path back to the old write order; the old store is still current because every path still writes it

*Answer:* D. Flip the prorations path back to the old write order; the old store is still current because every path still writes it. In phase 3 every write still reaches the old store (as the primary or as an archive), so it is complete. Rolling one path back by a flag is cheap. That safety disappears in phase 4, which is why it comes last.

**Quiz:** A gh-ost migration's applier is 6,000 events behind and applies 10,000 events per second. Using the simplified model, roughly how long are writes blocked during cut-over?
A. About 6 ms
B. About 60 ms
C. About 600 ms
D. About 6 seconds

*Answer:* C. About 600 ms. 6,000 events at 10,000 events per second take 0.6 s. That is why tools throttle and wait for lag to be small before cutting over: the write pause grows with the backlog.

**Quiz:** During gh-ost's cut-over, the connection holding the table lock dies while the RENAME connection is still waiting. What happens?
A. The ghost table is swapped in without the last events applied
B. The lock is released, the RENAME fails because the sentry table still exists, and the app continues on the original table
C. The original table disappears until gh-ost is restarted
D. MySQL rolls back the whole migration, dropping the ghost table

*Answer:* B. The lock is released, the RENAME fails because the sentry table still exists, and the app continues on the original table. The sentry table is what makes failure safe. With the lock gone, blocked queries resume on the original table, and the RENAME cannot proceed because its target name tbl_old is taken. Nothing is half done; gh-ost retries the cut-over.

## Lesson 9: Lock-safe DDL in PostgreSQL and MySQL

Many schema changes need no copy at all: the database can do them in place, some in milliseconds. But even those have a trap that takes production down. A tiny example on a throwaway PostgreSQL 17 cluster, with a `users` table of 1,000 rows:

- Session 1 opens a transaction, reads `users`, and then sits idle for 4 seconds, like a request stuck in a slow handler.
- Session 2 runs `ALTER TABLE users ADD COLUMN display_name text`, a change that only touches the catalog.
- Session 3, an ordinary request, runs `SELECT count(*) FROM users`.

```
-- session 1: begin; select count(*) from users; select pg_sleep(4); commit;
-- session 2 (0.5 s later): alter table users add column display_name text;
-- session 3 (1.0 s later): select count(*) from users;
  pid  | blocked_by | wait_event_type |                       q
-------+------------+-----------------+-------------------------------------------
 23359 | {}         | Timeout         | begin; select count(*) from users; select
 23391 | {23359}    | Lock            |  alter table users add column display_name
 23410 | {23391}    | Lock            | select count(*) from users
reader: waited 2.99 s
DDL: ok after 3.52 s

-- same again, with  set lock_timeout = '200ms';  before the ALTER
DDL: ERROR:  canceling statement due to lock timeout after 0.27 s
reader: waited 0.06 s
```
*Real run: pg_stat_activity with pg_blocking_pids(pid) while all three sessions were open, then the measured waits (timings include starting psql).*

Session 3 waited 2.99 s for a read that takes milliseconds. Here is why. PostgreSQL's ALTER TABLE docs say an **ACCESS EXCLUSIVE** lock is acquired unless a subform says otherwise, and the locking chapter says that mode conflicts with every other mode and is the only one that blocks a plain SELECT. Session 1's read holds an ACCESS SHARE lock until its transaction ends, so the ALTER waits. Session 3's SELECT needs ACCESS SHARE too, which conflicts with the ALTER queued ahead of it, so it waits behind the ALTER: `blocked_by` shows 3 waiting on 2 and 2 waiting on 1.

Nikolay Samokhvalov's postgres.ai post describes exactly this: a DDL statement waiting for its lock starts blocking others, even read-only transactions, so any work with the table becomes impossible.

**Animation: The lock queue, measured on one run (seconds)**
1. Session 1 reads users at t = 0 and keeps its transaction open, holding ACCESS SHARE until it commits at about t = 4.
2. At t = 0.5 the ALTER asks for ACCESS EXCLUSIVE and waits in the lock queue.
3. At t = 1 a plain SELECT arrives. It conflicts with the queued ALTER, so it waits too: a millisecond read is stuck for about 3 s, and so is every request after it.
4. With lock_timeout = 200ms the ALTER gives up after about 0.2 s of waiting and leaves the queue; the SELECT then runs at once. Retry the ALTER later.

The fix has two parts. First, **`lock_timeout`**: the docs define it as aborting any statement that waits longer than the given time to acquire a lock (zero, the default, disables it). Second, **retries**, because a timed-out DDL simply has not happened yet. strong_migrations calls a short lock timeout extremely important for migrations and gives 10 seconds as its example, with a long statement timeout so the migration itself may run; with PgBouncer (a PostgreSQL connection pooler) in transaction mode it says to set both on the database user. The postgres.ai post adds a delay between attempts, with exponential backoff and jitter, so repeated attempts do not keep stalling the workload.

```
-- alter.sql
SET lock_timeout = '200ms';
ALTER TABLE users ADD COLUMN display_name text;

# retry until the lock is granted (a loop by the PostgreSQL blogger depesz, quoted in the postgres.ai post)
while true; do date; psql -qX -v ON_ERROR_STOP=1 -f alter.sql && break; sleep 1; done
```
*Set a short lock_timeout for the DDL only (the docs advise against setting it in postgresql.conf, since it would affect all sessions), then retry.*

MySQL has the same queue. Its [online DDL performance docs](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-performance.html) say the operation takes a shared upgradeable metadata lock at the start and upgrades it to exclusive, briefly, to commit the new table definition; so it may have to wait for transactions that hold metadata locks on the table, and a pending exclusive metadata lock blocks subsequent transactions on the table. The manual's example mirrors the PostgreSQL run above: an open transaction that read the table, an `ALTER TABLE ... ALGORITHM=INPLACE, LOCK=NONE` that waits, and a later SELECT stuck behind it. The guard there is `lock_wait_timeout`, which strong_migrations' MySQL example sets to 10 seconds.

The second question is how long the lock is **held**. A table rewrite holds ACCESS EXCLUSIVE for the whole rewrite. A rewrite gives the table a new data file, so comparing `pg_relation_filenode('users')` before and after each statement shows which ones rewrote a 100,000-row table:

```
-- users: 100,000 rows; a rewrite gives the table a new file (relfilenode)
                      step                       | filenode | rewritten
-------------------------------------------------+----------+-----------
 start                                           |    16391 |
 ADD COLUMN plan text DEFAULT 'free'             |    16391 | f
 ADD COLUMN created_at DEFAULT clock_timestamp() |    16407 | t
 ALTER fullname TYPE text (from varchar)         |    16407 | f
 ALTER id TYPE bigint (from int)                 |    16415 | t

create unique index concurrently users_email_key on users(email);
ERROR:  could not create unique index "users_email_key"
DETAIL:  Key (email)=(u3333@x.io) is duplicated.
   indexrelid    | indisvalid
-----------------+------------
 users_pkey      | t
 users_email_key | f
-- \d users:  "users_email_key" UNIQUE, btree (email) INVALID
```
*Real run on the scratch cluster. Second half: a unique index built concurrently over duplicate emails.*

The docs explain each line. A column with a **non-volatile default** stores the value in the catalog and needs no rewrite; a **volatile** default such as `clock_timestamp()` must compute a value per row, so the table and its indexes are rewritten. Changing a column's type normally rewrites the table, except when the old type is binary coercible to the new one, as `varchar` to `text` is. `int` to `bigint` changes the stored width, so it rewrites. On a large table, do a rewrite as expand and contract instead (new column, backfill, swap reads and writes), or with an online schema change tool that copies and swaps the same way (lesson 8's gh-ost works only for MySQL).

**PostgreSQL tools.** [pgroll](https://github.com/xataio/pgroll) automates expand and contract. It serves each schema version as views over the physical tables, so old and new clients run side by side. Starting a migration makes the additive changes; for a breaking change to a column it adds a new column, backfills it, and installs triggers that copy writes between the old and new columns while the migration is active. Completing it, once no client uses the old version, drops the old schema and columns and renames the new ones. [pg-osc](https://github.com/shayonj/pg-osc) (pg-online-schema-change) copies and swaps instead, inspired by pg_repack and MySQL's pt-online-schema-change: a trigger records every insert, update and delete in an audit table, the ALTER runs on an empty shadow table, rows are copied and the audit rows replayed, and when about 20 remain it swaps the table names. It needs a primary key and takes ACCESS EXCLUSIVE twice, at setup and at the swap, so the lock queue above still applies.

**Indexes.** A normal `CREATE INDEX` locks out writes (not reads) until it finishes. `CREATE INDEX CONCURRENTLY` does not block inserts, updates or deletes, at a price: two table scans, waiting for existing transactions, more total work, and it cannot run inside a transaction block. If it fails, the docs say it leaves an **invalid** index behind that is ignored for queries but still costs update overhead (and if a unique build failed in its second scan, the invalid index keeps enforcing uniqueness). The run above shows it: the build failed on a duplicate email, and `indisvalid` is false. Recovery is to fix the cause (here, remove the duplicate emails), then drop the index and build it again, or `REINDEX INDEX CONCURRENTLY`. strong_migrations also points out that Active Record wraps migrations in a transaction, so concurrent builds need `disable_ddl_transaction!`.

**Constraints.** Adding a CHECK normally scans the whole table under ACCESS EXCLUSIVE, blocking reads and writes; a foreign key takes SHARE ROW EXCLUSIVE on both tables, blocking writes. With `NOT VALID` the constraint is added without the scan (the ALTER still takes that lock briefly, so keep the lock_timeout) and enforced for new rows only; a later `VALIDATE CONSTRAINT` checks the old rows under a **SHARE UPDATE EXCLUSIVE** lock, which does not block reads or writes. For a foreign key it also takes a ROW SHARE lock on the referenced table.

**NOT NULL** follows from that. `SET NOT NULL` normally scans the whole table under ACCESS EXCLUSIVE, but the docs say the scan is skipped if a valid CHECK constraint proves no NULL can exist. The run below confirmed the lock modes with `pg_locks`.

```
ALTER TABLE users ADD CONSTRAINT plan_nn CHECK (plan IS NOT NULL) NOT VALID;  -- instant
ALTER TABLE users VALIDATE CONSTRAINT plan_nn;   -- scans; held ShareUpdateExclusiveLock
ALTER TABLE users ALTER COLUMN plan SET NOT NULL; -- scan skipped; AccessExclusiveLock, briefly
ALTER TABLE users DROP CONSTRAINT plan_nn;
```
*The four-step NOT NULL recipe (strong_migrations gives the same steps). Lock modes as reported by pg_locks on the scratch cluster (PostgreSQL 17). PostgreSQL 18 and later also accept a not-null constraint added NOT VALID and then validated, skipping the CHECK detour.*

**MySQL's algorithms.** InnoDB online DDL runs each operation with `ALGORITHM=INSTANT`, `INPLACE` or `COPY`, and the [online DDL operations tables](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html) say for each one whether it rebuilds the table and whether concurrent DML is permitted. From the MySQL 8.4 manual: `ADD COLUMN` can be instant at any position, but a table allows only 64 row versions from instant adds and drops (255 as of MySQL 9.1.0) before it must be rebuilt; renaming a column with the same type is instant; adding a secondary index is in place and permits concurrent DML; changing a column's data type is supported only with `ALGORITHM=COPY`, which does not permit concurrent DML. That last kind is where gh-ost (lesson 8) is still needed.

> **key:** Ask two questions of every DDL statement. How long will it **hold** its lock? (Catalog-only change, scan, or rewrite: use defaults, NOT VALID, CONCURRENTLY, INSTANT, or expand and contract to keep it short.) How long may it **wait** for the lock? (Always a short lock_timeout or lock_wait_timeout, with retries.)

> **warn:** Even a metadata-only ALTER needs the strongest lock for an instant. Without a lock timeout, one idle transaction holding a read on the table can turn that instant into an outage for every query behind it.

**Quiz:** On a 500 GB PostgreSQL table, which statement will rewrite the table and hold ACCESS EXCLUSIVE for a long time?
A. ALTER TABLE users ADD COLUMN plan text DEFAULT 'free'
B. ALTER TABLE users ALTER COLUMN fullname TYPE text (it was varchar(100))
C. ALTER TABLE users VALIDATE CONSTRAINT plan_nn
D. ALTER TABLE users ALTER COLUMN id TYPE bigint (it was int)

*Answer:* D. ALTER TABLE users ALTER COLUMN id TYPE bigint (it was int). int to bigint changes every row's stored size, so the table and its indexes are rewritten, as the filenode check showed. A constant default is stored in the catalog, varchar to text is binary coercible, and VALIDATE scans under SHARE UPDATE EXCLUSIVE, which lets reads and writes continue.

**Quiz:** A migration runs ALTER TABLE without a lock timeout while a reporting query has held a read transaction on the table for 10 minutes. What happens to the app's ordinary SELECTs on that table?
A. They queue behind the waiting ALTER until the report finishes and the ALTER completes
B. They run normally, since SELECT takes only ACCESS SHARE
C. They read the table without the new column
D. They fail immediately with a lock error

*Answer:* A. They queue behind the waiting ALTER until the report finishes and the ALTER completes. The ALTER waits for ACCESS EXCLUSIVE behind the report's ACCESS SHARE, and every later request that conflicts with the queued ALTER waits behind it. A short lock_timeout makes the ALTER give up and leave the queue, so traffic continues and the ALTER is retried.

## Lesson 10: Moving to another database: copy, catch up, diff, switch, reverse

So far the new store has lived next to the old one, and the application could write both. The biggest migrations move data to a **different database cluster**: splitting tables out of a monolith, or splitting one table across shards. Now the copy crosses machines, and so must the way back.

The Vitess docs give a tiny worked example. An online store keeps everything in one database (a **keyspace** named `commerce`); the `customer` and `corder` tables are growing fast, so they move to a new keyspace, `customer`, without downtime. Vitess is a sharding layer for MySQL: a proxy called vtgate routes each query to the right MySQL servers (tablets, which serve as PRIMARY, REPLICA or RDONLY).

The tool is **MoveTables**, a VReplication workflow. VReplication first copies the rows in a consistent fashion; the copy can be interrupted and resumed at a point consistent with the current replication position. After the copy it keeps replicating changes from the source's binlog. That is DBLog's idea from lesson 5: copy chunks while tailing the log, so the target ends up with the latest value for every key. Until you switch, routing rules send every query for those tables to the source.

**Animation: MoveTables: copy, catch up, diff, switch, reverse**
1. Create: VReplication copies customer and corder to the target, then keeps applying the source binlog. All queries still route to commerce.
2. VDiff compares the tables row by row from consistent snapshots of source and target, and reports missing, extra and unmatched rows.
3. SwitchTraffic, writes: the source is briefly made read-only, the target catches up to that point, routing flips, and a reverse stream starts copying the target's writes back.
4. ReverseTraffic, if needed: routing flips back to commerce, which the reverse stream kept current, so the writes made on the target are not lost.
5. Complete: routing rules and the reverse workflow are removed and, by default, the source tables are dropped. This is phase 4: the end of cheap rollback.

```
# Vitess MoveTables workflow (commands from the Vitess docs; not run here)
vtctldclient MoveTables --target-keyspace customer --workflow commerce2customer \
    create --source-keyspace commerce --tables 'customer,corder'
vtctldclient VDiff --target-keyspace customer --workflow commerce2customer create
vtctldclient MoveTables --target-keyspace customer --workflow commerce2customer \
    SwitchTraffic            # reads and writes; --tablet-types to do them separately
vtctldclient MoveTables --target-keyspace customer --workflow commerce2customer \
    ReverseTraffic           # undo: the _reverse workflow kept commerce current
vtctldclient MoveTables --target-keyspace customer --workflow commerce2customer \
    complete                 # drop source tables, routing rules, reverse workflow
```
*The steps of the Vitess MoveTables user guide and reference, condensed. The commands were not run for this course.*

**Verify.** VDiff does a row by row comparison of all tables in the workflow and reports counts of missing, extra and unmatched rows. The VReplication docs say it captures consistent snapshots of the source and target to compare. The user guide warns it can take a long time on very large tables (and a table with no primary key or unique non-NULL equivalent needs a full scan and a sort, repeated on every restart), so it can be stopped and resumed; `resume` compares only rows with a primary key greater than the last one processed, which gives rolling or differential checks. Optionally, **MirrorTraffic** sends a copy of a percentage of queries to the target and ignores its results: lesson 7's shadow reads, done in the proxy instead of the application.

**Switch.** SwitchTraffic can move replica and rdonly reads and primary traffic separately (`--tablet-types`), in any order. For writes, the reference says it first stops writes on the source primary and waits for replication to the target to catch up to the point where writes stopped; if that takes longer than `--timeout` (default 30 s) the switch is cancelled. It also refuses to start if VReplication lag exceeds `--max-replication-lag-allowed` (default 30 s), because the docs warn the application can effectively be partially down while writes are paused. This is gh-ost's cut-over from lesson 8 at cluster scale: the write pause is the time to drain the remaining lag.

$$
T_{copy} = \frac{2\times 10^{12}\ \text{B}}{10^{8}\ \text{B/s}} = 20{,}000\ \text{s} \approx 5.6\ \text{h}, \qquad T_{pause} \approx \frac{L}{r} = \frac{3{,}000}{10{,}000\ \text{/s}} = 0.3\ \text{s}
$$
*A stated example, not measured: copying 2 TB at 100 MB/s, and draining a lag of L = 3,000 events at r = 10,000 events/s once writes stop. Simplified: real copy rates fall when throttled for production load.*

The two numbers live on different scales, which is the whole design. The copy may take hours or days, and that is fine because nothing waits for it. The pause only covers the lag that remains when writes stop, so you switch when lag is small, not merely when the copy is done. Ghostferry and Vitess both encode this: wait until the stream is nearly caught up, then stop writes.

**Predict:** An hour after SwitchTraffic, a bug in the new keyspace's indexing makes some queries return wrong rows. Writes have gone to the target all hour. How do you go back without losing that hour?

*Answer:* Run **ReverseTraffic**. As part of SwitchTraffic, Vitess set up a reverse VReplication workflow (named after the original with `_reverse` appended) that copies every change applied on the target back to the source tables. The source is therefore current, and the docs say the cutover can be reverted without data loss even after writes started on the target.

If the switch had been run with `--enable-reverse-replication=false`, the docs say you would not be able to roll back once write traffic was switched. Reverse replication is phase 3's "archive to the old store", done by the log instead of by application code.

**Finish.** `Complete` removes the routing rules and the reverse workflow and by default drops the source tables; it errors if traffic has not been fully switched. The docs' reasoning is worth keeping: if something is later misrouted to the old keyspace, a "table not found" error is much better than stale data. `Cancel`, the opposite, is allowed only before any traffic has been switched.

**Ghostferry** (Shopify) does the same for plain MySQL. Its technical overview: record the source's binlog coordinates before reading any rows, copy tables in pagination-key order in batches while a binlog streamer applies changes, wait until the streamer is nearly caught up, then **stop writes** to the copied data (a read_only flag, or an application-level lock for a partial copy), apply events up to the source's final position, verify, and point the application at the target. It requires `binlog_format=ROW` and `binlog_row_image=FULL`, and the docs put the write downtime on the order of seconds to minutes.

Shopify uses it to move single shops between shards: batch copying with `SELECT ... FOR UPDATE`, a Redis-backed multi-reader single-writer lock that every unit of work for the shop must hold, so the mover can take the exclusive side at cutover, then a routing table update, and pruning of the old copy only after checking that no queries reach the old shard.

PostgreSQL teams describe the same skeleton. For its first sharding, [Notion](https://www.notion.com/blog/sharding-postgres-at-notion) double-wrote through an audit log table and a catch-up script, because logical replication struggled with its write volume during the initial snapshot; the backfill took about three days on a 96-CPU machine and compared record versions; verification sampled UUID ranges and dark reads (reading both and logging differences); and a reverse audit log was ready in case they had to switch back. The final switch took five minutes of scheduled maintenance.

For a later [re-shard](https://www.notion.com/blog/the-great-re-shard) they used logical replication, paused traffic in PgBouncer, verified replication had caught up, switched, and flipped the replication streams so the new databases replicated back to the old ones; at worst a user saw about a second of a saving spinner. [Figma](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/) avoided double writes entirely, copied the full dataset with logical replication, and reported ten seconds of partial availability on primaries for its first sharded table.

> **key:** Copy, catch up, diff, switch, keep reverse replication running, and only then complete. Reverse replication is what keeps the old store current after writes move, so that going back stays a routing change and not a second migration.

> **warn:** Some things do not travel with the rows: sequences and auto-increment counters (Vitess can initialize target sequences at switch time), DDL run during the workflow (PostgreSQL logical replication does not replicate it), and foreign keys (Ghostferry rejects tables with foreign key constraints by default). Plan each one explicitly.

**Quiz:** SwitchTraffic for primaries fails with a timeout during a busy period. What happened, and what is the state afterwards?
A. The target could not catch up within --timeout after source writes stopped, so the switch was cancelled and writes continue on the source
B. Half the shards switched and the rest did not, so writes are split
C. The reverse workflow failed, so the source is now stale
D. VDiff found mismatches and blocked the switch

*Answer:* A. The target could not catch up within --timeout after source writes stopped, so the switch was cancelled and writes continue on the source. For primaries, SwitchTraffic stops writes on the source and waits for the target to reach that point; past --timeout (default 30 s) it errors out instead of switching, and the docs suggest raising the value for high write rates. Retrying when lag is low, or with a larger timeout, is the fix.

**Quiz:** Which step makes rolling back a MoveTables migration require a new migration in the other direction?
A. Running VDiff
B. SwitchTraffic for replica reads
C. Complete, which removes the reverse workflow and drops the source tables
D. SwitchTraffic for writes, with reverse replication enabled

*Answer:* C. Complete, which removes the reverse workflow and drops the source tables. Until Complete, the reverse workflow keeps the source current and ReverseTraffic flips routing back. Complete deletes that path, exactly like phase 4 in lesson 1.

## Sources

- [Stripe: Online migrations at scale (Jacqueline Xu, 2017)](https://stripe.com/blog/online-migrations)
- [GitHub Scientist README](https://github.com/github/scientist)
- [Kleppmann: Using logs to build a solid data infrastructure (or: why dual writes are a bad idea)](https://martin.kleppmann.com/2015/05/27/logs-for-data-infrastructure.html)
- [Andreakis and Papapanagiotou: DBLog, a watermark based change-data-capture framework](https://arxiv.org/abs/2010.12597)
- [gh-ost: triggerless design](https://github.com/github/gh-ost/blob/master/doc/triggerless-design.md)
- [gh-ost: cut-over step](https://github.com/github/gh-ost/blob/master/doc/cut-over.md)
- [gh-ost source: row copy query builder](https://github.com/github/gh-ost/blob/master/go/sql/builder.go)
- [Debezium: Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [Debezium MySQL connector: incremental snapshots](https://debezium.io/documentation/reference/stable/connectors/mysql.html)
- [Danilo Sato: Parallel Change (expand and contract), martinfowler.com](https://martinfowler.com/bliki/ParallelChange.html)
- [strong_migrations README (safe migration recipes)](https://github.com/ankane/strong_migrations)
- [PostgreSQL docs: ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL docs: CREATE INDEX (building indexes concurrently)](https://www.postgresql.org/docs/current/sql-createindex.html)
- [PostgreSQL docs: explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL docs: logical decoding concepts (slots, delivery after a crash)](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)
- [Samokhvalov: Zero-downtime Postgres schema migrations need lock_timeout and retries](https://postgres.ai/blog/20210923-zero-downtime-postgres-schema-migrations-lock-timeout-and-retries)
- [MySQL 8.4 manual: online DDL operations](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html)
- [Debezium PostgreSQL connector (offsets, duplicates, tombstones)](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
- [Debezium blog: Reliable microservices data exchange with the outbox pattern](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/)
- [Kleppmann, Beresford, Svingen: Online event processing (CACM 2019)](https://martin.kleppmann.com/papers/olep-cacm.pdf)
- [Vitess user guide: MoveTables](https://vitess.io/docs/user-guides/migration/move-tables/)
- [Vitess reference: MoveTables (SwitchTraffic, ReverseTraffic, Complete)](https://vitess.io/docs/reference/vreplication/movetables/)
- [Ghostferry technical overview (Shopify)](https://shopify.github.io/ghostferry/main/technicaloverview.html)
- [Shopify: Shard balancing, moving shops with zero downtime at terabyte scale](https://shopify.engineering/mysql-database-shard-balancing-terabyte-scale)
