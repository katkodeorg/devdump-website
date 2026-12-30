# MVCC and transaction isolation levels

How MVCC keeps row versions and snapshots so readers never block writers, what each isolation level really guarantees in PostgreSQL and other databases, row locks, SSI, VACUUM and undo-log designs.

Storage, I/O and distributed · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/mvcc-isolation-levels

Why it matters: MVCC stores row versions inside the storage engine.

Prerequisites: [B-trees vs LSM-trees and compaction](https://devdump.katkode.com/courses/btree-vs-lsm-compaction.md)

## What you will learn

- Decide whether a tuple is visible from its xmin, xmax and a snapshot written as xmin:xmax:xip_list
- Explain how Read Committed and Repeatable Read differ in snapshot timing and in concurrent updates
- Spot lost updates and write skew in transaction code and choose a fix: atomic UPDATE, FOR UPDATE, or Serializable
- Choose a row-lock mode, NOWAIT or SKIP LOCKED, and materialize a conflict that row locks alone cannot cover
- Explain how SSI detects dangerous structures of rw edges, build it in a toy store, and retry on SQLSTATE 40001
- Classify anomalies with Adya's G-classes and predict what a level name gives in PostgreSQL, MySQL, Oracle and SQL Server
- Compute how much bloat a long-lived snapshot pins and explain why VACUUM must freeze XIDs and MultiXact IDs
- Compare append-only heaps with undo-log designs such as InnoDB and Oracle in update, old-read and cleanup cost

## Lesson 1: Why a database keeps old copies of rows

Picture a bank database. A report sums every account balance and takes 80 ms. Meanwhile a transfer moves 100 from account A to account B. If the report reads A before the transfer and B after it, the total is off by 100 even though no money was created. The report needs a *consistent* view: every row as of one moment.

A **transaction** is a group of reads and writes that should act as one unit. **Isolation** is the property that concurrent transactions do not see each other's half-finished work.

The classic fix is locking. Readers take shared locks, writers take exclusive locks, and a writer must wait until every reader of that row lets go. It is correct, but a long reader now stalls every writer it touches, and a writer stalls every reader.

**Multiversion concurrency control (MVCC)** takes a different route: an update does not overwrite the row. It writes a *new version* and leaves the old one in place. A reader that started earlier keeps reading the old version; the writer never waits for it.

**Animation: An 80 ms report and a 10 ms transfer, with and without MVCC**
1. Simplified locking model: the report holds shared locks from 0 to 80 ms. The transfer arrives at 10 ms, needs an exclusive lock and waits 70 ms, finishing at 90 ms.
2. With MVCC the transfer writes new versions at 10 to 20 ms and commits. The report keeps reading the old versions, so neither waits and the report still sees one consistent moment.

The PostgreSQL docs state the payoff directly: under MVCC, locks taken for reading do not conflict with locks taken for writing, so *reading never blocks writing and writing never blocks reading*. Writers still conflict with other writers of the same row; MVCC removes only the reader versus writer conflict.

How does PostgreSQL store the versions? Every row version (a **tuple**) sits in a heap page. The **heap** is PostgreSQL's name for a table's main data file: rows in no particular order, split into fixed-size pages of usually 8 kB. Its 23-byte header holds two transaction IDs:

- `xmin`: the ID of the transaction that inserted this version.
- `xmax`: the ID of the transaction that deleted or replaced it, or 0 if none has.

An UPDATE is in effect a delete plus an insert: it sets `xmax` on the old tuple and writes a new tuple with a new `xmin`. The header field `t_ctid` (ctid is short for current tuple identifier, an address made of a page number and a slot number within that page) on the old tuple points to its newer version, forming a chain. Old versions are removed later by **VACUUM**, PostgreSQL's cleanup command, once no reader can still need them; lesson 8 covers it.

**Animation: One row, several versions on a heap page**
1. Transaction 100 inserted account A with balance 500 and committed. One tuple, xmax 0 means nobody has deleted it.
2. Transaction 105 runs UPDATE balance = 400. It stamps xmax = 105 on the old tuple and writes a new tuple with xmin = 105. Both versions now exist side by side.
3. A reader whose view predates 105's commit still picks slot 0 (500). A reader that starts after 105 commits picks slot 1 (400). Same row, different answers, no waiting.
4. Transaction 107 updates again to 450. Slot 0 is now dead to anyone who starts later, but it stays on the page until VACUUM proves no transaction can still see it (lesson 8).

> **warn:** MVCC is not the same as no locking. Two transactions that update the *same* row still conflict: the second one waits for the first to commit or roll back. MVCC only stops readers and writers from blocking each other.

PostgreSQL keeps old versions in the table itself. The Serializable Snapshot Isolation (SSI) paper by Ports and Grittner, the design behind PostgreSQL's Serializable level that lesson 6 covers, notes this differs from designs such as Oracle's, which update rows in place and keep the old values in a separate rollback log. In that design the table holds only the newest version, and a reader whose snapshot is older starts from it and applies the logged old values backward, one step per later update, until it reaches the version its snapshot allows. MySQL's InnoDB works the same way with its undo log. Either way a reader can reconstruct the row as it was at an earlier moment; lesson 9 compares the two families.

> **key:** MVCC trades space for concurrency: every update leaves an old version behind so that readers already in flight can keep a consistent view without blocking writers.

**Quiz:** Under PostgreSQL MVCC, transaction W runs UPDATE on row R and has not committed yet. Transaction X now runs UPDATE on the same row R. What happens to X?
A. X proceeds immediately and writes its own version next to W's
B. X waits until W commits or rolls back
C. X reads W's uncommitted value and overwrites it
D. X fails instantly with a serialization error

*Answer:* B. X waits until W commits or rolls back. MVCC removes reader versus writer blocking only. Two writers on the same row still conflict, so X waits for W to finish. What X does afterward depends on the isolation level, which lesson 3 covers.

**Quiz:** A table has 1 row that has been updated 3 times since it was inserted, and no VACUUM has run; its page has plenty of free space. How many tuples for that row are on disk?
A. 1
B. 3
C. 4
D. 2

*Answer:* C. 4. The insert created one tuple and each of the 3 updates wrote another, so there are 4 tuples. Only the newest has xmax = 0; the other 3 wait for VACUUM.

## Lesson 2: Snapshots: how each transaction picks its version

Every tuple carries `xmin` and `xmax`. To decide which versions to show, a transaction needs to know which other transactions count as *already happened* from its point of view. That knowledge is a **snapshot**.

Transaction IDs (**XIDs**) come from one global 32-bit counter. PostgreSQL assigns one lazily, when a transaction first writes, so a read-only transaction may never get one. Commit or abort status for each XID is recorded in the `pg_xact` directory.

A PostgreSQL snapshot has three parts, printed as `xmin:xmax:xip_list`:

- `xmin`: the lowest XID still running. Every XID below it has finished (committed or aborted).
- `xmax`: one past the highest finished XID. Every XID at or above it had not finished, so it is invisible.
- `xip_list`: the XIDs between the two that were still in progress.

Careful: these snapshot fields reuse the names of the tuple header fields but mean something else. A tuple's `xmin` is the one transaction that inserted it; a snapshot's `xmin` and `xmax` are the bounds of a range of XIDs. The docs' example `10:20:10,14,15` means xmin 10, xmax 20, with 10, 14 and 15 in progress.

The rule then has two halves. A tuple is visible when its **inserter** counts as committed for this snapshot, and its **deleter** does not. An XID counts as committed for the snapshot when it is below `xmax`, not in `xip_list`, and `pg_xact` says it committed. A transaction also sees its own inserts and not its own deletes.

```
def finished_and_committed(xid, snap):
    if xid >= snap.xmax:        # not finished at snapshot
        return False
    if xid in snap.xip:         # still running at snapshot time
        return False
    return status[xid] == "committed"  # done: committed or aborted

def visible(t, snap, me):
    if t.xmin == me:            # my own insert
        created = True
    else:
        created = finished_and_committed(t.xmin, snap)
    if not created:
        return False
    if t.xmax == 0:             # never deleted
        return True
    if t.xmax == me:            # I deleted it myself
        return False
    return not finished_and_committed(t.xmax, snap)
```
*Simplified from HeapTupleSatisfiesMVCC in PostgreSQL's heapam_visibility.c. The real code also handles subtransactions, command IDs within a transaction, frozen tuples (lesson 8) and hint bits: flags cached in the tuple header once a commit or abort is known, saving pg_xact lookups.*

Now a worked example. Our snapshot is `100:104:100,102`. Status in `pg_xact`: 99 and 101 committed, 103 aborted, 100 and 102 still running at snapshot time, and 104 committed later, after the snapshot was taken. We are a read-only query with no XID of our own. Below are 8 tuples; work out which ones we see.

**Animation: Snapshot 100:104:100,102 judging 8 tuples**
1. Eight tuples. Inserters 99 and 101 are below xmax, not in the in-progress list, and committed. 102 is in the list, 103 aborted, 104 is at or above xmax.
2. v1 and v3: committed inserter, never deleted, so visible. v2: inserted by 99 but deleted by 101, which committed before our snapshot, so hidden.
3. v4: the deleter 102 was still running when we took the snapshot, so its delete does not count for us. We still see v4, even if 102 has committed since.
4. v5 (inserter 102 in progress), v6 (inserter 103 aborted) and v7 (inserter 104 at or above xmax) all fail the inserter test: hidden.
5. v8: inserted by committed 101; its deleter 103 aborted, so the delete never happened. Visible. Final answer: v1, v3, v4 and v8.

**Animation: Tracing visible() for v4 and v8**
1. v4 has xmin 99, xmax 102. We have no XID, so me is None and the first branch is skipped.
2. 99 is below xmax 104 and not in xip, and pg_xact says committed. The tuple was created as far as we are concerned.
3. The tuple has a deleter, 102. Since 102 is in xip, finished_and_committed returns False, so the delete is invisible and visible() returns True.
4. v8 has xmin 101, xmax 103. 101 passes. 103 is below 104 and not in xip, but its status is aborted, so the delete does not count.

**Predict:** A second query takes its snapshot after 102 commits, while 104 has still not committed and nothing else has changed. Which of v4 and v5 does it see?

*Answer:* It sees **v5 but not v4**. The new snapshot is `100:104:100` (only 100 is still running). Now 102 counts as committed: v5's inserter is visible, and v4's deleter is visible, so v4 disappears. Nothing on the page changed; only the snapshot did. This is exactly the lever that isolation levels pull in the next lesson.

> **key:** Visibility is decided at read time by comparing tuple stamps against the reader's snapshot. Changing *when* the snapshot is taken changes what a transaction sees, without touching the data.

> **tip:** You can watch this live: `SELECT xmin, xmax, * FROM accounts;` shows the system columns, and `SELECT pg_current_snapshot();` prints your snapshot in the `xmin:xmax:xip_list` form.

**Quiz:** Snapshot is 200:210:203,207. A tuple has xmin 205 (committed) and xmax 207 (committed after the snapshot was taken). Is it visible?
A. No, because 207 committed
B. No, because 205 is above the snapshot xmin
C. Yes, because 207 was in progress at snapshot time so its delete is not seen
D. Yes, but only if the reader is 207 itself

*Answer:* C. Yes, because 207 was in progress at snapshot time so its delete is not seen. 205 is below xmax 210, not in xip and committed, so the insert counts. 207 is in xip, so its delete is invisible to this snapshot regardless of what happened later. Being above snapshot xmin (200) does not matter; only xmax and xip decide.

**Quiz:** Why does a tuple with xmin 104 count as invisible for snapshot 100:104:100,102 even though 104 has since committed?
A. Because 104 is greater than or equal to the snapshot xmax, so it had not finished when the snapshot was taken
B. Because 104 is not in pg_xact yet
C. Because aborted and committed are treated the same
D. Because the reader has no XID

*Answer:* A. Because 104 is greater than or equal to the snapshot xmax, so it had not finished when the snapshot was taken. Snapshot xmax is one past the highest finished XID. Anything at or above it was still running or not yet started when the snapshot was taken, so its work is invisible for the life of that snapshot.

## Lesson 3: Read Committed vs Repeatable Read: when the snapshot is taken

First, the yardstick every level is measured against. A set of concurrent transactions runs **serializably** when the outcome (every value each transaction read, plus the final database) equals the outcome of running the same transactions one at a time in *some* order. That one-at-a-time order is called a **serial order**.

Tiny example: x = 100, T1 adds 30 and T2 adds 20. Both serial orders end at 150, and in each the second transaction reads the first one's result. An interleaving that ends at 130 matches neither order, so it is not serializable, even though each transaction was correct on its own.

The SQL standard defines four isolation levels by which of three **phenomena** they forbid; PostgreSQL's docs add a fourth row:

- **Dirty read**: reading data written by a concurrent transaction that has not committed.
- **Nonrepeatable read**: re-reading a row and finding another transaction changed it and committed in between.
- **Phantom read**: re-running a search and finding a different *set* of matching rows.
- **Serialization anomaly**: a committed result that matches no serial order of the transactions, that is, a non-serializable outcome.

PostgreSQL implements three distinct levels. Read Uncommitted behaves like Read Committed; the docs call this the only sensible mapping onto MVCC, where every read goes through a snapshot. Repeatable Read is stronger than the standard demands: it also blocks phantoms. Only Serializable blocks serialization anomalies.

The difference between Read Committed and Repeatable Read is just *when the snapshot is taken*:

- **Read Committed** (the PostgreSQL default): a fresh snapshot at the start of **each statement**.
- **Repeatable Read**: one snapshot at the first statement of the **transaction**, reused until commit.

**Animation: A nonrepeatable read under Read Committed**
1. T1 starts and reads account A. Its statement snapshot sees balance 500.
2. T2 withdraws 100 and commits. Under MVCC this did not wait for T1 and T1 did not wait for it.
3. Read Committed: T1's second SELECT takes a new snapshot, which includes T2's commit, so it now sees 400. Same transaction, same query, different answer.
4. Under Repeatable Read, T1 would reuse snap 1 for the second SELECT and see 500 again: a stable view of the database until T1 commits.

Reads are the easy part. The hard part is two transactions **writing** the same row. The **lost update** is an anomaly the SQL standard's phenomena leave out; Berenson, Bernstein, Gray and colleagues named it in their 1995 critique of the standard's levels. It goes like this: x = 100, T1 reads 100, T2 reads 100 and writes 120 (+20) and commits, then T1 writes 130 (+30) from its stale read. Final x is 130; any serial order would give 150. T2's update is lost.

PostgreSQL's two lower levels handle a write to an already-changed row differently.

**Read Committed:** the UPDATE waits for the other writer, then, if it committed, re-reads the *newest* version of that row, re-checks the WHERE clause and applies itself to that version. So `UPDATE ... SET x = x + 30` gives 150. But if the application read x into a variable earlier and writes `SET x = 130`, the database cannot know, and 130 wins.

**Repeatable Read:** if the row was changed by a transaction that committed after our snapshot, our UPDATE fails with `could not serialize access due to concurrent update` (SQLSTATE 40001). SQLSTATE is the five-character error code defined by the SQL standard: its first two characters give the class, and class 40 means the transaction was rolled back, with 40001 meaning a serialization failure. The application must retry the whole transaction, which then starts from a snapshot that includes 120.

PostgreSQL's source code names this re-check **EvalPlanQual**, in the executor README section titled [READ COMMITTED Update Checking](https://github.com/postgres/postgres/blob/master/src/backend/executor/README). It applies to UPDATE, DELETE, MERGE and SELECT FOR UPDATE or FOR SHARE. When a target row was changed by a concurrent transaction, the executor waits for it, takes the newest committed version and re-runs the query's conditions on just that row. If the row still qualifies, an UPDATE is recomputed from the new version and a locking SELECT locks and returns it.

A plain SELECT never re-checks; it only reads its snapshot. At Repeatable Read the docs say the same situation rolls the transaction back with error 40001 instead, unless the other transaction only locked the row.

**Animation: Final x after T1 (+30) and T2 (+20) race, starting from 100**
1. Any serial order adds both increments: 100 + 20 + 30 = 150. This is the correct answer.
2. Read Committed with read-then-write in the application: T1 writes the 130 it computed from a stale 100. T2's +20 is lost.
3. Read Committed with the increment inside the UPDATE: T1 waits for T2, then re-applies x + 30 to the new version 120, giving 150.
4. Repeatable Read: T1's write fails with 40001 because x changed after its snapshot. The retry reads 120 and writes 150. Correct, at the price of a retry.

Read Committed's re-check can surprise you. The PostgreSQL docs give this case: table `website` has two rows with `hits` 9 and 10. One session runs `UPDATE website SET hits = hits + 1`; concurrently another runs `DELETE FROM website WHERE hits = 10`.

**Predict:** Under Read Committed, how many rows does the DELETE remove? For comparison, running the two statements one after the other in either order deletes exactly one row.

*Answer:* **Zero.** The DELETE's snapshot sees 9 and 10. Row 9 does not match, so it is skipped. Row 10 matches but is locked by the UPDATE; the DELETE waits, then re-checks the *new* version, which is now 11, and skips it too. The final table is 10 and 11. Serial orders give either one row with 10 (DELETE first) or one row with 11 (UPDATE first). Read Committed produced a result that no serial order produces.

> **warn:** Read Committed is not a weaker form of a single consistent view. Each statement sees one snapshot, but an updating statement can also see newer versions of the rows it is about to change, so a single UPDATE or DELETE can mix two moments in time. The docs call it unsuitable for commands with complex search conditions.

> **key:** Read Committed: new snapshot per statement, writers re-apply on top of concurrent commits. Repeatable Read: one snapshot per transaction, writers that hit a concurrent commit get error 40001 and must retry.

**Quiz:** Your app does `SELECT stock FROM items WHERE id = 7`, computes stock minus 1 in code, then `UPDATE items SET stock = <computed>` in the same Read Committed transaction. Two requests run this concurrently on stock = 5. What can happen?
A. Both requests block forever in a deadlock
B. Final stock is 3, because Read Committed serializes the updates
C. The second UPDATE fails with error 40001
D. Final stock is 4: one decrement is lost

*Answer:* D. Final stock is 4: one decrement is lost. Both SELECTs can see 5, both compute 4. The second UPDATE waits for the first, then writes the constant 4 onto the new version. Fixes: write `SET stock = stock - 1`, lock the row with `SELECT ... FOR UPDATE` (lesson 5), use Repeatable Read and retry on 40001, or add a version column, update `WHERE id = 7 AND version = 3`, and retry when zero rows change.

**Quiz:** A Repeatable Read transaction only runs plain SELECT statements (no FOR UPDATE or FOR SHARE). Can it fail with a serialization error in PostgreSQL?
A. Yes, whenever another transaction updates a row it read
B. No, the docs say read-only Repeatable Read transactions never have serialization conflicts
C. Yes, if it reads more than one table
D. Only if it runs longer than the statement timeout

*Answer:* B. No, the docs say read-only Repeatable Read transactions never have serialization conflicts. The 40001 at Repeatable Read comes from trying to modify or lock a row changed after the snapshot. A transaction that only reads never does that, so it never needs a retry at this level.

## Lesson 4: Write skew: the bug that snapshot isolation lets through

PostgreSQL's Repeatable Read is an implementation of **snapshot isolation (SI)**, a level formalized by Berenson, Bernstein, Gray and colleagues in 1995. Under SI each transaction reads from the snapshot at its start, and a transaction may commit only if no concurrent transaction that committed first wrote the same data (they call this **first-committer-wins**). PostgreSQL checks at write time instead, **first-updater-wins**: the second writer of a row waits for the first and fails if the first commits. That prevents dirty reads, nonrepeatable reads and lost updates, and in PostgreSQL also phantom reads.

So is SI serializable? No. Its reads happen at one instant and its writes at another, and the write-write check only looks at transactions writing the *same* row. Two transactions that each read the same data and then write *different* rows never trip it. Berenson et al. name this **write skew**, labeled A5B in their paper, where the A5 family covers anomalies that break a constraint between two items. Its pattern is: T1 reads x, T2 reads y, T1 writes y, T2 writes x, and both commit. They write it as $r_1[x] \ldots r_2[y] \ldots w_1[y] \ldots w_2[x]$, where r or w means read or write, the subscript names the transaction, and the bracket names the item.

The standard example, from Cahill et al. and repeated by Ports and Grittner: a hospital rule says at least one doctor must be on call. Alice and Bob are both on call and both feel ill. Each runs the same transaction: count doctors on call; if the count is at least 2, take *myself* off call. Run alone, either order leaves one doctor on call.

**Animation: Write skew: both doctors go off call**
1. Both transactions start under Repeatable Read and count on-call doctors from their own snapshots. Each sees 2.
2. 2 is at least 2, so each updates a different row: Alice's row and Bob's row. No row is written by both, so there is no write conflict and no waiting.
3. The write-write check only looks at overlapping writes. There are none, so both commit. Nobody is on call: an invariant that each transaction kept alone is broken.

The PostgreSQL docs give the same shape with sums. Table `mytab` has class 1 rows with values 10 and 20, and class 2 rows with 100 and 200. Transaction A computes `SUM(value) WHERE class = 1` and inserts the result as a new class 2 row. Transaction B computes the class 2 sum and inserts it as a new class 1 row.

**Predict:** Under Repeatable Read, both run concurrently and commit. What do A and B insert, and could any serial order have produced that?

*Answer:* A inserts **30** (10 + 20) and B inserts **300** (100 + 200). If A had run first, B would have summed 100 + 200 + 30 = **330**. If B had run first, A would have summed 10 + 20 + 300 = **330**. Neither serial order yields the pair (30, 300), so this is a serialization anomaly, even though no row was written twice.

Write skew needs a pattern: each transaction **reads something the other one writes**, and neither writes what the other writes. In serializability theory that is a **read-write antidependency** (rw-conflict): if T1 reads a version of an object and T2 writes the next version, T1 must come before T2 in any equivalent serial order, because T1 did not see T2's write. In the doctors case T1 must precede T2 *and* T2 must precede T1: a cycle, so no serial order exists.

Fekete and colleagues showed even a **read-only** transaction can take part in an SI anomaly. Ports and Grittner's batch example: T3 increments the current batch number, T2 inserts a receipt tagged with the batch number it read (the old one), and T1, a read-only report, reads the new batch number and totals the previous batch. If T3 commits before T1 starts but T2 commits later, the report misses T2's receipt. Without T1, the history is serializable.

> **warn:** Repeatable Read in PostgreSQL is not serializable. The docs warn that business rules enforced by transactions at this level are not likely to work correctly without explicit locks or the Serializable level.

> **key:** Snapshot isolation prevents conflicts between writes to the same row. Write skew slips through because the conflicting pair is a read and a write to *different* rows.

**Quiz:** Which change makes the doctors example safe while staying at Repeatable Read?
A. Run both transactions with a shorter timeout
B. Add an index on the on_call column
C. Lock the rows being counted, for example SELECT ... FOR UPDATE on all on-call doctors, so the second transaction waits and then fails or sees the change
D. Switch to Read Committed so each statement sees fresh data

*Answer:* C. Lock the rows being counted, for example SELECT ... FOR UPDATE on all on-call doctors, so the second transaction waits and then fails or sees the change. Write skew comes from reads that do not conflict with the other transaction's write. Turning the reads into row locks (FOR UPDATE) creates a write-write conflict: the second transaction blocks, then hits a concurrent update error at Repeatable Read. Read Committed does not help; both counts can still run before either update. Lesson 5 shows this run on a real server.

**Quiz:** T1 reads x and y, then writes x. T2 reads x and y, then writes x. Both run concurrently under PostgreSQL Repeatable Read. Is this write skew?
A. No: both write x, so the second to write fails or waits, and one gets error 40001 if the first commits
B. Yes: they read the same data and write after reading
C. Yes, but only if x and y are in different tables
D. No, because Repeatable Read blocks all concurrent reads of x

*Answer:* A. No: both write x, so the second to write fails or waits, and one gets error 40001 if the first commits. Write skew requires disjoint write sets. Here both write x, which SI forbids. PostgreSQL enforces this as first-updater-wins: the later writer waits and then fails with could not serialize access due to concurrent update.

## Lesson 5: Locking reads: FOR UPDATE, FOR SHARE, SKIP LOCKED and conflicts

Lesson 3 showed a lost update: T1 read x = 100, T2 added 20 and committed, and T1 wrote 130 from its stale read. Lesson 4 showed write skew. Both bugs share a shape: a plain read promises nothing, so another transaction may change the row between the read and the write.

The direct fix is to make the read itself claim the row. `SELECT ... FOR UPDATE` reads the row *and* takes a **row lock** on it, so a second transaction that wants to change or lock that row must wait until the first one ends. Plain SELECTs are unaffected: the docs state that row-level locks block only writers and lockers of the same row, never queries.

**Animation: The lost update fixed with SELECT ... FOR UPDATE**
1. Read Committed. T2 reads x with FOR UPDATE and gets 100 plus a row lock that lasts until T2 ends.
2. T1 runs the same locking read. It does not get a stale 100: it blocks, because T2 holds a conflicting lock on the row.
3. T2 writes 120 and commits, releasing the lock. T1 wakes up, and the Read Committed re-check from lesson 3 returns the newest version: 120.
4. T1 computes 120 + 30 and writes 150, the serial answer. Under Repeatable Read the woken SELECT instead fails with 40001, since x changed after T1's snapshot, and T1 retries.

```
-- Read Committed, two sessions
T2: SELECT x FROM acct WHERE id=1 FOR UPDATE;  -> 100
T1: SELECT x FROM acct WHERE id=1 FOR UPDATE;  -> (blocks)
T2: UPDATE acct SET x = 120 WHERE id=1; COMMIT;
T1:                                            -> 120
T1: UPDATE acct SET x = 150 WHERE id=1; COMMIT;   final x = 150

-- Repeatable Read, same steps
T1:  -> ERROR 40001: could not serialize access due to concurrent update
     final x = 120, and T1 must retry
```
*Run on PostgreSQL 17, in a throwaway cluster driven by two psycopg connections. Output trimmed to the result of each statement.*

PostgreSQL has four row-lock strengths, from strongest to weakest:

- **FOR UPDATE**: blocks every other lock and every UPDATE or DELETE of the row. DELETE takes it implicitly, as does an UPDATE that changes a column covered by a unique index usable by a foreign key.
- **FOR NO KEY UPDATE**: the same, except it lets FOR KEY SHARE through. Every other UPDATE takes this one implicitly.
- **FOR SHARE**: a shared lock. Other sharers are fine; any UPDATE, DELETE or exclusive lock waits.
- **FOR KEY SHARE**: blocks only FOR UPDATE, so DELETE, key-changing updates and SELECT FOR UPDATE. PostgreSQL's locking notes call it just strong enough for foreign-key checks, so that a referenced row cannot vanish under a check while ordinary updates of it proceed.

**Animation: Which row locks conflict (1 = the request waits)**
1. Rows are the lock requested, columns the lock already held by another transaction (Table 13.3 in the PostgreSQL docs). A 1 means the request waits.
2. FOR UPDATE conflicts with everything, so a DELETE or a key-changing UPDATE waits even for a foreign-key check's FOR KEY SHARE.
3. The common case: a plain UPDATE takes FOR NO KEY UPDATE and a foreign-key check takes FOR KEY SHARE. That cell is 0, so inserting a child row does not stall updates of the parent's other columns.
4. Shared modes do not conflict with each other: many transactions can hold FOR SHARE on one row at once. The next figure shows where PostgreSQL records that.

Where does a row lock live? Not in a lock table in memory: the docs say PostgreSQL remembers nothing about locked rows in memory, so there is no limit on how many one transaction locks. Its [tuple-locking notes](https://github.com/postgres/postgres/blob/master/src/backend/access/heap/README.tuplock) explain that the locker writes its XID into the tuple's `xmax` and sets **infomask** bits (flag bits in the tuple header) saying this `xmax` only locks the row. That is why the docs warn that SELECT FOR UPDATE causes disk writes.

Visibility checks know to ignore a lock-only `xmax`. When a second transaction share-locks the same row, one XID no longer fits, so PostgreSQL replaces it with a **MultiXact ID** that names a member list stored in `pg_multixact`. MultiXact IDs need freezing too (lesson 8).

**Animation: One tuple header as locks come and go (real pageinspect output)**
1. PostgreSQL 17, inspected with the pageinspect extension. A fresh tuple: xmax 0 and t_infomask 0x0800, the HEAP_XMAX_INVALID bit, meaning no deleter or locker.
2. XID 776 runs SELECT ... FOR UPDATE. xmax becomes 776 and the mask 0x01c0: LOCK_ONLY (0x80) plus EXCL_LOCK (0x40), on top of the xmin-committed hint bit (0x100). The row's value is untouched.
3. 776 rolls back. XIDs 777 and 778 each take FOR SHARE. One xmax cannot hold two lockers, so it becomes MultiXact 1, mask 0x11d0 (IS_MULTI 0x1000, LOCK_ONLY, SHR_LOCK).
4. pg_get_multixact_members(1) lists two members, (777, sh) and (778, sh). A plain SELECT in either session still reads the row normally; only writers would wait.

Waiting is not always what you want. The locking clause takes one of two options:

- `NOWAIT`: if a row cannot be locked immediately, raise an error instead of waiting (SQLSTATE 55P03, `could not obtain lock on row`).
- `SKIP LOCKED`: silently skip rows that cannot be locked immediately.

The docs call SKIP LOCKED's view of the data inconsistent, unsuitable for general work, but right for many consumers pulling from a queue-like table. The classic job-queue claim is:

`SELECT id FROM jobs WHERE status = 'new' ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED`

**Animation: Three workers claim jobs with SKIP LOCKED**
1. Five new jobs. Workers W1, W2 and W3 each open a transaction and run the claim query above, one after another, without committing.
2. W1 locks job 1. W2 skips the locked job 1 and gets job 2; W3 gets job 3. Nobody waited. A fourth session asking for job 1 with NOWAIT got error 55P03 at once.
3. W1 marks job 1 done and commits, then claims again: jobs 2 and 3 are still locked, so it gets job 4.
4. A fifth worker runs the same query without SKIP LOCKED. Job 2 is the first new row, so it blocks on W2's lock and got job 2 only when W2 rolled back. SKIP LOCKED is what keeps workers apart.

Now write skew. Lesson 4's doctors each counted on-call doctors and then took themselves off call. From here the `doctors` table has columns name, on_call and shift. The fix is to lock the rows being counted. One catch: the docs say locking clauses cannot be used with aggregates, and indeed `SELECT count(*) ... FOR UPDATE` fails with `FOR UPDATE is not allowed with aggregate functions`. Lock the rows and count them in the application:

`SELECT name FROM doctors WHERE on_call AND shift = 1 FOR UPDATE`

Run on PostgreSQL 17 with Alice committing first: under Repeatable Read, Bob's locking read waits for Alice, then fails with 40001. Under Read Committed it waits, then the re-check drops Alice's row (no longer on call) and returns only Bob's, so Bob counts 1 and stays on call. Either way one doctor remains.

Locking the rows you read works only if those rows exist. A rule like *at most 3 bookings per room per hour* is broken by **inserts**, and a row lock cannot cover a row that has not been written yet. That is the phantom problem from lesson 3.

The cure is to **materialize the conflict**: create a row that every competing transaction must update. Give each shift a row in a `shifts` table holding its on-call count, and have each doctor run `UPDATE shifts SET on_call_count = on_call_count - 1 WHERE id = 1 AND on_call_count >= 2` before going off call. The two transactions now write the *same* row. Run here, Bob's UPDATE waited for Alice; under Repeatable Read it then failed with 40001, and under Read Committed the re-check found a count of 1 and updated zero rows; Bob's code checks the row count and stays on call.

**Predict:** Under Read Committed, Alice holds `FOR UPDATE` locks on every on-call doctor in shift 1. Before Alice commits, another session runs `INSERT INTO doctors VALUES ('carol', true, 1)`. Does the insert wait for Alice?

*Answer:* **No.** On PostgreSQL 17 the insert returned immediately. Alice's locks sit in the `xmax` of the two tuples Alice's query read; Carol's row is a brand-new tuple that no lock covers. Row locks protect rows that exist, not the predicate `on_call AND shift = 1`. Stopping that insert needs a materialized conflict or a constraint. Serializable does not block it either: with both transactions at Serializable, it aborts one of them if the insert would make the result non-serializable (lesson 6).

Row locks bring back the classic locking problem: **deadlock**. The docs' example has T1 update account 11111 while T2 updates 22222; then T2 wants 11111 and T1 wants 22222. Each waits for the other. A waiting backend checks for a deadlock only after `deadlock_timeout` (1 second by default), because the check is relatively expensive; it then aborts one transaction with SQLSTATE 40P01, and which one is hard to predict. Here T2 was the one aborted. The best defence is to lock rows in a consistent order, for example by primary key.

For locks that do not map onto rows, PostgreSQL offers **advisory locks**: locks on application-chosen numbers, taken with functions such as `pg_advisory_xact_lock`. The database never takes them on its own; their meaning is up to the application.

> **warn:** Two traps from the docs. Under Repeatable Read the snapshot is frozen at the first query, so a table lock (LOCK TABLE) taken later cannot hide changes that committed before it: take such locks first. A locking read of a row changed since the snapshot fails with 40001 instead. And FOR UPDATE only delays a concurrent UPDATE until you finish: if your transaction only locked the row and never changed it, the waiting UPDATE goes ahead once you commit.

> **key:** A locking read turns a read-then-write race into a write-write conflict that MVCC already handles: the second transaction waits, then re-reads (Read Committed) or fails with 40001 (Repeatable Read). It covers rows that exist; phantoms need a materialized conflict or Serializable.

**Quiz:** Four workers poll a jobs table with `SELECT ... ORDER BY id LIMIT 1 FOR UPDATE` (no option) inside a transaction, then do one second of work. What happens?
A. Each worker gets a different job, because FOR UPDATE skips rows already locked
B. All four process job 1 at the same time, since row locks do not block reads
C. Workers queue up on the same first row, so jobs run one at a time; SKIP LOCKED would let them claim different jobs in parallel
D. The second worker gets error 55P03 immediately

*Answer:* C. Workers queue up on the same first row, so jobs run one at a time; SKIP LOCKED would let them claim different jobs in parallel. Without an option, a locking read waits for the lock. All four find the same first new row, and three of them wait behind the one holding it. Skipping locked rows is what SKIP LOCKED adds, and error 55P03 is what NOWAIT would give. Plain reads are not blocked, but these are locking reads.

**Quiz:** To stop two bookings of the same room and hour, a Repeatable Read transaction runs `SELECT ... FROM bookings WHERE room = 5 AND hour = 9 FOR UPDATE`, sees no rows, then inserts one. Two such transactions run at once. Is it safe?
A. No. With no existing row there is nothing to lock, so both inserts succeed; add a unique constraint, lock a per-room row, or use Serializable
B. Yes. FOR UPDATE locks the empty result range, so the second transaction waits
C. Yes. Repeatable Read prevents phantoms, so the second insert fails
D. No, but only under Read Committed

*Answer:* A. No. With no existing row there is nothing to lock, so both inserts succeed; add a unique constraint, lock a per-room row, or use Serializable. PostgreSQL row locks live in existing tuples, so an empty result locks nothing, and Repeatable Read's phantom protection concerns what the transaction reads, not what others insert. A unique constraint on (room, hour), a materialized per-room row both must update, or Serializable, whose SIRead locks on index gaps make one of the two fail with 40001 (lesson 6), closes the hole.

## Lesson 6: Serializable Snapshot Isolation: catching dangerous structures

PostgreSQL's Serializable level (since version 9.1) uses **Serializable Snapshot Isolation (SSI)**, introduced by Cahill, Röhm and Fekete in 2008 and implemented in PostgreSQL by Ports and Grittner. The docs put it simply: it works exactly like Repeatable Read, plus it monitors for conditions that could make the result differ from every serial order, and aborts a transaction when it finds one.

To decide whether an execution is serializable, theory draws a **serialization graph** (also called a dependency graph): one node per committed transaction, and an arrow from T1 to T2 whenever T1 must come before T2 in any equivalent serial order. There are three kinds of edge, named by the operation pair:

- **wr**: T1 writes a version, T2 reads it. T1 must come first.
- **ww**: T1 writes a version, T2 overwrites it. T1 must come first.
- **rw** (antidependency): T1 reads a version, T2 writes the next one. T1 must come first, because it did not see T2.

A non-serializable execution is exactly a cycle in this graph. Under SI, wr and ww edges only run from a transaction that committed before the other started, so the troublemakers are rw edges between *concurrent* transactions.

Why can only rw edges link concurrent transactions? Under SI a transaction reads only versions committed before its snapshot, so a wr edge T1 to T2 (T2 read what T1 wrote) means T1 committed before T2 started. A ww edge says the same thing, because first-updater-wins aborts one of two concurrent writers of a row. Both kinds therefore point forward in time, from an earlier commit to a later start.

A cycle made only of forward-pointing edges would need a transaction to commit before it started, which is impossible. So every SI cycle contains an rw edge, the only kind that can join two concurrent transactions and so point back to one that committed earlier, as Bob's edge to Alice does in the doctors example. The theorem below sharpens this to two rw edges in a row.

**Animation: Building the serialization graph for a 3-transaction history**
1. History under SI: T1 reads x. T2 writes x and commits. T3 starts, reads x, writes y and commits. T1 then reads y and commits. One node per committed transaction, no edges yet.
2. T1 read the version of x that T2 replaced, so T1 did not see T2's write: rw edge T1 to T2. In any equivalent serial order T1 must come before T2.
3. T3 started after T2 committed and read T2's x: wr edge T2 to T3. T2 must come before T3.
4. T1 reads y from its old snapshot and misses T3's write: rw edge T1 to T3. Two rw edges, but both leave T1, so no transaction has an rw edge in and another out.
5. No cycle, so the history is serializable: sorting the graph gives T1, T2, T3, and running them in that order reproduces every read. There is no dangerous structure, so SSI lets all three commit.

Fekete et al. proved the key theorem: **every cycle under SI contains two adjacent rw edges** $T_1 \xrightarrow{rw} T_2 \xrightarrow{rw} T_3$, that is, an rw edge from T1 to T2 followed by an rw edge from T2 to T3, and, as Ports and Grittner sharpen it, $T_3$ is the first transaction in the cycle to commit. $T_1$ and $T_3$ may be the same transaction. SSI therefore does not search for cycles. It watches for this **dangerous structure**, a transaction with both an incoming and an outgoing rw edge, which is far cheaper to check.

**Animation: Dangerous structures in the doctors and batch examples**
1. Doctors: Alice's T1 read Bob's row, which Bob's T2 then wrote. T1 did not see that write, so T1 must precede T2: an rw edge.
2. Symmetrically, T2 read Alice's row, which T1 wrote: T2 must precede T1. Two adjacent rw edges form a cycle; here T1 and T3 are the same transaction.
3. Batch example: T1 is the read-only REPORT, T2 is NEW-RECEIPT, T3 is CLOSE-BATCH. T1 missed T2's receipt (rw); T2 read the batch number T3 then changed (rw).
4. T1 read T3's new batch number, a wr edge back to T1, closing the cycle. T3 committed first, as the theorem requires. SSI would abort one transaction, preferring T2.

How does PostgreSQL see an rw edge at runtime? Reads under Serializable take **SIRead locks** (the name stands for snapshot isolation read; the docs also call them predicate locks), visible in the `pg_locks` system view with mode `SIReadLock`. They are taken on what the read actually accessed: tuples, pages or whole relations (PostgreSQL's word for a table or an index). An SIRead lock is not a real lock but a note that says this transaction read this data. They never block anyone and cannot cause deadlocks. When a later write touches something covered by a concurrent transaction's SIRead lock, PostgreSQL records an rw edge. That covers a read that happens before the write; the opposite order needs no lock at all, as the figure below shows. SIRead locks must outlive their transaction until every overlapping transaction finishes.

**Animation: Two ways PostgreSQL notices the same rw edge**
1. Read first: T1 reads row 7 and leaves an SIRead lock. When T2 later updates row 7, the write checks the SIRead lock table, finds T1 and records rw edge T1 to T2. Nobody waits.
2. Write first: T2 (XID 205) has written a new row 7 but not committed when T1 reads. T1's visibility check skips it because 205 had not committed when T1 took its snapshot. That skip is itself the evidence of rw edge T1 to T2; no lock lookup is needed.

Ports and Grittner describe both halves. When the write comes first, the conflict can be read off the MVCC data during the reader's ordinary visibility check. Two cases count: a version the reader cannot see because its creator had not committed when the reader took its snapshot, and a version the reader still sees although it has an `xmax`, because the deleting transaction had not committed then. Either places the reader before the writer in the serial order.

When the read comes first, MVCC data cannot show it, which is why PostgreSQL added the separate SSI lock manager holding the SIRead locks above, plus locks on index gaps to catch phantoms.

When a dangerous structure appears, Ports and Grittner's **safe retry** rules choose a victim. Wait until $T_3$ commits, then abort $T_2$ if possible, since after $T_3$ has committed a retried $T_2$ is no longer concurrent with it and cannot form the same edge. Only if $T_2$ and $T_3$ both committed is $T_1$ aborted. The client sees `could not serialize access due to read/write dependencies among transactions`, SQLSTATE 40001.

> **warn:** SSI has **false positives**. Not every dangerous structure is part of a real cycle, so some aborted transactions would have been fine. The paper reports serialization failure rates well under 1% on its benchmarks and an overall cost under 7% versus plain snapshot isolation, but your workload may differ.

```
import random, time
from psycopg import IsolationLevel
from psycopg.errors import SerializationFailure, DeadlockDetected

def run_serializable(conn, work, max_tries=5):
    conn.isolation_level = IsolationLevel.SERIALIZABLE  # set while idle
    for attempt in range(max_tries):
        try:
            with conn.transaction():
                return work(conn)    # all reads AND decisions inside, no outside side effects
        except (SerializationFailure, DeadlockDetected):  # 40001, 40P01
            time.sleep(random.uniform(0, 0.05 * 2 ** attempt))  # jittered backoff
    raise RuntimeError("gave up after retries")
```
*A generic retry wrapper with psycopg 3, the current version of the most widely used Python driver for PostgreSQL. The whole function reruns, including every read that fed a decision, as the PostgreSQL docs require; it also retries deadlocks, waits a random moment between tries, and work must have no side effects outside the database.*

Practical rules from the docs:

- Declare transactions `READ ONLY` when possible. A read-only transaction can often prove at start that it cannot be part of an anomaly and skip SIRead locks.
- For long reports, `SERIALIZABLE READ ONLY DEFERRABLE` waits for a **safe snapshot**, one taken at a moment when no concurrent read-write transaction can still drag this reader into a dangerous structure, then runs without SIRead locks and can never be aborted.
- A sequential scan, which reads every page of the table, takes a relation-level SIRead lock, which raises false positives; index scans lock less.
- When lock memory runs short, fine locks are combined into coarser ones and failures rise. The limits, named after predicate locks, are `max_pred_locks_per_transaction`, `max_pred_locks_per_relation` and `max_pred_locks_per_page`.
- Do not trust data read in a transaction that later aborted.

> **key:** SSI = snapshot isolation plus non-blocking tracking of rw edges. It aborts a transaction in any dangerous structure, so every committed set is serializable; the application's job is to retry on 40001. The guarantee covers only transactions that all run at Serializable, so set `default_transaction_isolation` rather than raising the level for one transaction.

**Quiz:** Two Serializable transactions each run SELECT ... FROM accounts WHERE id = <own id> on a table with no index on id, then UPDATE their own, different row. PostgreSQL aborts one even though no serial order would differ. Why?
A. SSI blocked on an SIRead lock and the lock timed out
B. A deadlock between the two updates
C. Read Committed was used by mistake
D. A false positive: each sequential scan took a relation-level SIRead lock, so each update formed an rw edge with the other's read

*Answer:* D. A false positive: each sequential scan took a relation-level SIRead lock, so each update formed an rw edge with the other's read. SIRead locks never block, so there is no timeout or deadlock. Without an index the SELECT uses a sequential scan, which locks the whole relation, so the other transaction's update of a different row still looks like an rw conflict. Edges both ways form a dangerous structure even though neither read cared about the other row. An index on id would avoid it.

**Quiz:** In a dangerous structure T1 rw T2 rw T3, T3 has committed and T1 and T2 are still running. Which one does PostgreSQL prefer to abort, and why?
A. T1, because it started first
B. T2, because once retried it no longer overlaps the committed T3 and cannot form the same structure
C. T3, by rolling back its commit
D. None; it waits until all three commit

*Answer:* B. T2, because once retried it no longer overlaps the committed T3 and cannot form the same structure. Committed transactions cannot be undone. Aborting T1 would leave it concurrent with T2 on retry, so the same structure could reappear. Aborting T2 satisfies the safe retry property.

## Lesson 7: Same names, different guarantees: isolation across databases

Take one script. Table `test` holds rows (1, 10) and (2, 20). Two sessions start at **REPEATABLE READ**, both read row 1, T1 sets its value to 11, T2 does the same and blocks, then T1 commits. On PostgreSQL, T2 fails with *could not serialize access due to concurrent update*. On MySQL with InnoDB, T2 simply proceeds and commits over T1's write.

Same level name, same statements, different outcome. This test comes from **Hermitage**, Martin Kleppmann's suite that runs such scripts by hand against many databases to pin down what each level actually prevents. To read its results you need a vocabulary for anomalies that does not depend on any one vendor.

The SQL standard's phenomena (lesson 3) are written in English and turn out to be ambiguous. Berenson, Bernstein, Gray and colleagues showed this in 1995 with their history H1, a transfer of 40 from x to y that T2 reads halfway:

$r_1[x{=}50]\,w_1[x{=}10]\,r_2[x{=}10]\,r_2[y{=}50]\,c_2\,r_1[y{=}50]\,w_1[y{=}90]\,c_1$

T2 sees a total of 60 instead of 100, yet the strict reading of *dirty read* (T1 must abort) does not match, because everyone commits. Only the broad reading, any read of uncommitted data, catches it. They also added phenomena the standard left out, including dirty write (P0), lost update (P4) and read skew (A5A).

Atul Adya's 1999 MIT thesis, and a 2000 paper with Barbara Liskov and Patrick O'Neil, replaced the English with graphs. Build the **direct serialization graph** of the committed transactions with the ww, wr and rw edges of lesson 6, then name each anomaly by the cycle it forms:

- **G0** write cycles: a cycle of ww edges only (dirty writes).
- **G1a** aborted read: a committed transaction read a write of one that aborted.
- **G1b** intermediate read: it read a version that was not the writer's final one.
- **G1c** circular information flow: a cycle of ww and wr edges only.
- **G-single**: a cycle with exactly one rw edge. Read skew is the example.
- **G2-item**: a cycle with rw edges on items. The doctors' write skew is the example.
- **G2**: a cycle with rw edges where reads may use predicates, which covers phantoms such as the `mytab` sums of lesson 4.

Serializability is exactly *no G1 and no G2*. Adya's PL-2.99, the graph form of locking REPEATABLE READ (long read locks on items, short ones on predicates), forbids G1 and G2-item: it stops item write skew but not phantoms.

**Animation: Adya's anomalies are cycle shapes**
1. G0: T1 and T2 each overwrite the other's uncommitted write, on x in one order and on y in the other. A cycle of ww edges only. Even Read Uncommitted must forbid this.
2. G1c: T2 read T1's x, and T1 overwrote a value T2 wrote. ww and wr edges only. Every level from Read Committed up forbids it.
3. G-single, read skew: T2 committed new x and y, T1 read its x but the old y, missing T2. One rw edge plus one wr edge. Snapshot isolation forbids it; PostgreSQL Read Committed does not.
4. G2-item, write skew: each doctor read the row the other then changed. Two rw edges, the dangerous structure of lesson 6. Snapshot isolation allows it; serializable levels forbid it, and so does locking REPEATABLE READ (Adya's PL-2.99).

Read skew is easy to reproduce. With Hermitage's table, T1 reads row 1 (10). T2 changes row 1 to 12 and row 2 to 18, keeping the sum at 30, and commits. T1 now reads row 2. On PostgreSQL 17 here, Read Committed returned **18**, so T1 saw a total of 28 that never existed; Repeatable Read returned **20**, a consistent 30.

**Animation: Hermitage results: does the level prevent the anomaly?**
1. Hermitage's results, coded here as 1 = prevented, 0 = can occur, 0.5 = only in some cases or read-only contexts. G1 here means G1a, G1b and G1c, which every level shown prevents. Results are from manual probes, not proofs.
2. PostgreSQL: Read Committed stops at G1. Repeatable Read is snapshot isolation: it also stops lost updates and read skew but allows write skew. Serializable (SSI) prevents everything.
3. MySQL's default REPEATABLE READ allows lost updates (P4) and prevents read skew only for read-only transactions. Hermitage files it with PostgreSQL's Read Committed as monotonic atomic view: no half-seen transactions, nothing more.
4. Oracle's SERIALIZABLE and SQL Server's SNAPSHOT are snapshot isolation: write skew (G2-item) gets through. Oracle prevents predicate G2 only in some cases. The SERIALIZABLE levels of PostgreSQL, MySQL and SQL Server prevent all five.

**Predict:** Back to the opening script on MySQL REPEATABLE READ: T1 and T2 both read value 10 for row 1, both run `UPDATE test SET value = 11 WHERE id = 1`, and T2's UPDATE blocks until T1 commits. Why does T2 not get an error the way PostgreSQL's does?

*Answer:* Because InnoDB's snapshot covers only plain SELECTs. The MySQL docs say the snapshot applies to SELECT statements, *not necessarily to DML*: an UPDATE or DELETE from a REPEATABLE READ transaction acts on the latest committed rows, even ones its SELECTs cannot see. So T2 waits for T1's row lock, then updates T1's committed version with no check that it changed since T2's snapshot. If both computed 10 + 1 in the application, one increment is lost, which is P4. PostgreSQL instead raises 40001 when the row changed after the snapshot (lesson 3).

**MySQL InnoDB** in more detail. The default level is REPEATABLE READ. Plain SELECTs are **consistent reads** from a snapshot set by the transaction's first read; READ COMMITTED takes a fresh one per read. Locking reads (`FOR SHARE`, `FOR UPDATE`), UPDATE and DELETE read the newest committed data instead and lock what they touch.

At REPEATABLE READ those locks are **next-key locks**: a lock on an index record plus the gap before it, so other sessions cannot insert into a range a locking read scanned. That blocks phantoms for locking reads, something PostgreSQL row locks cannot do. READ COMMITTED drops gap locks except for foreign-key and duplicate-key checks. SERIALIZABLE turns every plain SELECT into `SELECT ... FOR SHARE` when autocommit is off; Hermitage shows it preventing write skew by deadlock, error 1213 (SQLSTATE 40001), and the client must retry.

**Oracle** offers READ COMMITTED (the default) and SERIALIZABLE, both built on undo data: a query sees data as of a **system change number (SCN)**, Oracle's internal ordering counter for transactions, rebuilding older block versions from undo. Its SERIALIZABLE is transaction-level read consistency, which is snapshot isolation; a write to a row changed after the transaction began fails with ORA-08177, *can't serialize access for this transaction*. Write skew still commits.

**SQL Server** defaults to a *locking* READ COMMITTED: readers take shared locks unless the database option READ_COMMITTED_SNAPSHOT is ON (the default on Azure SQL Database), which gives each statement a row-versioned snapshot. SNAPSHOT isolation, enabled with ALLOW_SNAPSHOT_ISOLATION, is snapshot isolation. SERIALIZABLE uses key-range locks held to the end, so others cannot insert rows into a range the transaction read.

> **warn:** Do not carry an isolation level's guarantees from one database to another by name. The same REPEATABLE READ is snapshot isolation in PostgreSQL and something weaker in MySQL, and SERIALIZABLE is snapshot isolation in Oracle. Read the vendor's docs, then test the level you actually run with scripts like Hermitage's. Tools such as Elle go further and check long random histories automatically.

> **key:** Adya's definitions name anomalies by cycle shape: G0 and G1 need no rw edge, G-single has exactly one, G2-item and G2 have one or more. Snapshot isolation stops everything up to G-single and lost updates, but not G2-item; only a level that stops G2 is serializable.

**Quiz:** An app moves money between two rows with the transfer in one transaction. A dashboard at PostgreSQL Read Committed reads row 1, then row 2, and sometimes shows a total that never existed. Which anomaly is this, and what is the smallest fix?
A. Write skew (G2-item); the dashboard needs Serializable
B. Read skew (G-single); run the dashboard's two reads in one Repeatable Read transaction or one statement
C. A dirty read (G1a); the dashboard needs Read Committed
D. A lost update (P4); use SELECT ... FOR UPDATE

*Answer:* B. Read skew (G-single); run the dashboard's two reads in one Repeatable Read transaction or one statement. The dashboard saw the transfer's write to one row but not the other: a cycle with one rw edge, G-single. It writes nothing, so it cannot cause write skew or lose an update, and PostgreSQL never shows uncommitted data. One snapshot for both reads (Repeatable Read, or a single SELECT reading both rows) removes it.

**Quiz:** A team ports code that relies on PostgreSQL REPEATABLE READ raising 40001 when two transactions do read-modify-write on the same counter. They move to MySQL InnoDB at its default level. What changes?
A. Nothing: REPEATABLE READ means the same in both
B. MySQL raises the error earlier, at the SELECT
C. MySQL blocks the second reader until the first commits
D. The second UPDATE waits, then overwrites the first one's committed value with no error, so increments computed in the application can be lost

*Answer:* D. The second UPDATE waits, then overwrites the first one's committed value with no error, so increments computed in the application can be lost. Hermitage's P4 test shows InnoDB REPEATABLE READ does not prevent lost updates: its UPDATE acts on the latest committed row once the first writer commits. In Hermitage's script the second SELECT returns at once; only the UPDATE waits. Fixes on MySQL: `SET value = value + 1`, `SELECT ... FOR UPDATE`, or SERIALIZABLE with retries.

## Lesson 8: Paying for versions: VACUUM, HOT updates and XID wraparound

Old versions cannot stay forever. Once no running transaction's snapshot can see a version, it is **dead**, and its space should be reused. In PostgreSQL that is the job of **VACUUM**, usually run by the **autovacuum** daemon. Plain VACUUM marks dead space reusable but rarely shrinks the file; `VACUUM FULL` rewrites the table compactly but takes an ACCESS EXCLUSIVE lock, the strongest table lock, which blocks even plain reads, and needs extra disk for a full new copy of the table while it runs.

The catch is the word *can*. A version stays needed as long as **any** snapshot that predates its deletion is alive. A single long-running Repeatable Read report, or a session left idle in a transaction after it wrote something, pins every version deleted after its snapshot was taken.

A simple model: if a table sees $u$ updates per second and the oldest snapshot is $T$ seconds old, about $u \cdot T$ dead versions are unremovable: each update leaves one dead version, every one created during those $T$ seconds is still visible to the old snapshot, and $u$ per second for $T$ seconds is $u$ times $T$. The wasted space such dead versions take up is called **bloat**.

$$
\text{unremovable versions} \approx u \cdot T = 1000\,\tfrac{\text{updates}}{\text{s}} \times 3600\,\text{s} = 3{,}600{,}000
$$
*One hour of an open snapshot at 1,000 updates per second. At an assumed 100 bytes per tuple that is about 360 MB of bloat that VACUUM cannot touch until the snapshot ends.*

**Animation: Dead versions pinned by one long-lived snapshot**
1. Simplified model: every update creates one version that becomes dead but cannot be removed. At 1,000 updates per second, a 60-minute snapshot pins 3.6 million versions.
2. Double the update rate and the same hour pins 7.2 million. Bloat scales with both rate and snapshot age, so kill idle-in-transaction sessions.
3. A quiet table at 100 updates per second pins only 0.36 million in an hour. The danger is a busy table plus one forgotten session.

> **tip:** Find the culprit with `pg_stat_activity`: sessions whose `backend_xmin` age is large hold back cleanup. A backend is the server process serving one connection, and its `backend_xmin` is the oldest XID its snapshot still needs, so a large age means an old snapshot. The `idle_in_transaction_session_timeout` setting disconnects sessions left idle inside a transaction.

Updates also cost index work: a new tuple normally needs new entries in every index. **Heap-only tuples (HOT)** avoid that when two conditions hold: the update changes no indexed column (since PostgreSQL 16, summarizing indexes such as BRIN, block range indexes, do not count, since they store only a summary per range of pages), and the old tuple's page has room for the new version. Then indexes keep pointing at the original item, the chain is followed within the page, and intermediate dead versions can be pruned during normal page access, even by a SELECT, without waiting for VACUUM. A table's `fillfactor` is the percentage of each page that inserts may fill, 100 by default; lowering it leaves room for more HOT updates.

Indexes carry no visibility information: an index entry points at a heap tuple but says nothing about its `xmin` or `xmax`. A normal index scan therefore visits the heap for every match. An **index-only scan**, which answers from the index alone when the index holds every column the query needs, first consults the **visibility map**: two bits per heap page, one meaning *all-visible* (every tuple on the page is visible to all current and future transactions) and one meaning *all-frozen*.

If the page's all-visible bit is set, the heap visit is skipped; otherwise the scan falls back to the heap. VACUUM sets the bits and any change to the page clears them. The docs note the map is about four orders of magnitude smaller than the heap, so it usually stays cached.

**Animation: Heap fetches in one index-only scan of 50,000 rows**
1. Measured on PostgreSQL 17: 100,000 rows loaded with autovacuum off, then COUNT over ids 1 to 50,000 by index-only scan. No page is marked all-visible yet, so all 50,000 matches visit the heap.
2. VACUUM marked all 443 pages all-visible. The same plan now reports Heap Fetches: 0; every row is answered from the index and the map.
3. Updating ids 1 to 1,000 (none HOT: the pages were full) left dead versions on the first 5 pages and new ones on the last 5. Those 10 pages lost their bit, and 2,130 in-range index entries point into them.

A related shortcut lives in the tuple itself. The first reader that learns from `pg_xact` that a tuple's inserter committed sets the **hint bit** `HEAP_XMIN_COMMITTED` (0x0100) in the tuple's `t_infomask` field, so later readers skip the lookup. Here a freshly inserted tuple showed `t_infomask` 0x0800 (only *xmax invalid*: no deleter); after one plain SELECT it showed 0x0900. Setting a hint bit modifies the page, so the first read after a bulk load changes pages it only meant to read.

VACUUM has a second, non-optional job. XIDs are 32 bits and compared with modulo $2^{32}$ arithmetic: for any XID, about $2^{31}$ (2,147,483,648) XIDs are in the past and $2^{31}$ in the future. A tuple that keeps a normal `xmin` for more than about 2 billion transactions would suddenly appear to be *in the future* and vanish. To prevent this, VACUUM **freezes** old tuples, setting a flag that marks them as older than every normal XID.

**Animation: How old an unfrozen XID may get (millions of transactions)**
1. The default autovacuum_freeze_max_age is 200 million. Past that age, autovacuum is forced on the table to freeze it, even if autovacuum is otherwise disabled.
2. If freezing keeps failing, warnings begin 40 million transactions before wraparound, at an age of about 2,107 million (2^31 minus 40M).
3. With 3 million left (about 2,144 million), the database refuses commands that assign new XIDs until a VACUUM runs. The wraparound point itself is about 2,147 million.

The same long-running transaction that causes bloat also blocks freezing. The docs' recovery steps for a wraparound emergency are: resolve old prepared transactions, end long-running open transactions, drop stale replication slots, then VACUUM. A prepared transaction is one parked halfway through two-phase commit, waiting for an outside coordinator to commit or roll it back; a replication slot makes the server keep data a replica or change-stream consumer has not received yet. Both can hold back the oldest XID that cleanup must respect. Raising `autovacuum_freeze_max_age` costs commit-status storage: 2 bits per transaction in `pg_xact`, so 200 million transactions need about 50 MB and the maximum of 2 billion about 500 MB.

XIDs are not the only counter that must be frozen. When more than one transaction locks a row (lesson 5), its `xmax` holds a **MultiXact ID** whose member list lives in `pg_multixact`. MultiXact IDs are also a 32-bit counter with wraparound handling: VACUUM replaces those older than `vacuum_multixact_freeze_min_age` (5 million by default), each table records its oldest in `pg_class.relminmxid`, and an aggressive vacuum is forced once that age passes `autovacuum_multixact_freeze_max_age` (400 million by default), even with autovacuum off.

Foreign-key checks during updates, concurrent SELECT FOR SHARE and savepoints are typical sources of heavy MultiXact use. Unlike XID wraparound, replication slots do not hold MultiXact cleanup back.

**Predict:** A 2 TB table only ever receives INSERTs, never UPDATEs or DELETEs. It has no dead tuples. Does it ever need VACUUM?

*Answer:* **Yes.** It has no dead space to reclaim, but every row still carries a normal `xmin`. Without freezing, those rows would appear to be in the future after about 2 billion transactions. Autovacuum will force an anti-wraparound vacuum when the table's oldest unfrozen XID passes `autovacuum_freeze_max_age`, and the docs note that this run is not cancelled automatically by conflicting locks. Insert-triggered autovacuum also exists to freeze such tables gradually.

> **key:** MVCC moves the cost of concurrency into the storage engine: dead versions to clean, index entries to maintain, and XIDs to freeze. Long-lived snapshots make all three worse.

**Quiz:** Autovacuum runs every few minutes on a busy table, yet the table keeps growing and its dead-tuple count never drops. What is the most likely cause?
A. autovacuum_freeze_max_age is set too low
B. HOT updates are disabled by the fillfactor
C. A session that opened a transaction hours ago and is still idle in it
D. The table has too many indexes

*Answer:* C. A session that opened a transaction hours ago and is still idle in it. Dead tuples are removable only when no snapshot can see them. An old open transaction holds back that horizon for the whole database, so VACUUM runs but has to keep the versions. End the session and the next VACUUM can clean up.

**Quiz:** An UPDATE changes only a non-indexed `last_seen` column, and the page has free space. What does HOT save compared with a normal update?
A. It avoids writing a new tuple version at all
B. It avoids new index entries, and lets old versions be pruned without VACUUM
C. It skips writing to the WAL
D. It makes the update visible to concurrent snapshots

*Answer:* B. It avoids new index entries, and lets old versions be pruned without VACUUM. HOT still writes a new tuple version (MVCC requires it), but on the same page and without new index entries. Intermediate versions can be pruned during normal page access.

**Quiz:** A table was bulk-loaded a minute ago. `EXPLAIN ANALYZE` shows an Index Only Scan with Heap Fetches equal to the number of rows returned. What makes later runs skip the heap?
A. REINDEX the index so it stores visibility
B. ANALYZE the table so the planner knows the rows are visible
C. Run VACUUM, which sets the all-visible bits in the visibility map
D. Raise work_mem so the heap pages stay in memory

*Answer:* C. Run VACUUM, which sets the all-visible bits in the visibility map. Index entries never store visibility, and REINDEX does not change that. ANALYZE only gathers statistics. An index-only scan skips the heap only for pages whose all-visible bit is set, and VACUUM is what sets it. Autovacuum would do so eventually; running VACUUM after a bulk load does it now.

## Lesson 9: Other ways to keep versions: undo logs, deltas and version chains

Recall account A from lesson 1: transaction 100 inserted it with balance 500, 105 changed it to 400 and 107 to 450. PostgreSQL now holds three full tuples in the heap, and VACUUM (lesson 8) must later find and remove the two dead ones. Is that the only way? No. MySQL's InnoDB would hold *one* row, 450, plus two small records saying what it used to be.

Wu, Arulraj, Lin, Xian and Pavlo's 2017 study of MVCC splits every design into four decisions: the **concurrency control protocol** (how conflicts are detected, such as the snapshot isolation and SSI of earlier lessons), **version storage** (where old versions live), **garbage collection** (how dead versions are found and removed) and **index management** (what an index entry points at).

Version storage comes in three families:

- **Append-only**: every version is a full tuple in the same table, linked into a **version chain**. The chain runs **oldest-to-newest (O2N)**, as in PostgreSQL, whose `t_ctid` points to the next newer version, or **newest-to-oldest (N2O)**. O2N need not repoint an index at a new chain head but makes readers of the newest version walk the chain (PostgreSQL still adds index entries per version unless HOT applies); N2O puts the newest first but must repoint indexes on every update.
- **Time-travel**: the main table holds one master version and older full copies move to a separate time-travel table.
- **Delta storage**: the main table holds the newest version, updated in place, and a separate store keeps only the changed attributes. MySQL and Oracle call this store the rollback segment. Updates touching a few columns are cheap; reading an old version means applying deltas one by one.

**Animation: Account A's three versions under each storage scheme**
1. Append-only, oldest-to-newest (PostgreSQL's heap): three full tuples in the table. With HOT, the index entry reaches the oldest and a reader wanting 450 walks the chain; a non-HOT update adds index entries instead.
2. Append-only, newest-to-oldest: the chain head is 450, so current reads stop at once, but every update must change the index entry to point at the new head.
3. Time-travel: the main table keeps the current 450 in place; full copies of 400 and 500 move to a separate time-travel table. Indexes always point at the master version.
4. Delta storage (InnoDB, Oracle): the row is updated in place to 450 and the old values sit in undo records holding only the changed column. Readers of old snapshots apply them backward.

**InnoDB** is the main delta-storage contrast. Every clustered-index row carries hidden fields: a 6-byte `DB_TRX_ID` (the last transaction that inserted or updated it; a delete is an update that sets a deleted bit) and a 7-byte `DB_ROLL_PTR`, the **roll pointer** to an undo record holding what is needed to rebuild the row as it was before that update. A consistent read whose snapshot cannot see `DB_TRX_ID` follows the roll pointers back to a version it can see.

Undo comes in two kinds. Insert undo is needed only for rollback and is discarded at commit. Update undo serves consistent reads too, so it can go only when no snapshot could still need it. **Purge** then removes it, and physically removes delete-marked rows and index records. The backlog is the **history list length** in `SHOW ENGINE INNODB STATUS`, InnoDB's analogue of PostgreSQL bloat; `innodb_max_purge_lag` can slow writes when it grows, but its default of 0 means no limit.

**Animation: Same row, two layouts, and what an old snapshot costs**
1. PostgreSQL stores three full tuples. InnoDB stores one row, 450 with DB_TRX_ID 107, and two update-undo records reached by roll pointers: the value before 107 (400, by 105) and before 105 (500, by 100).
2. A reader whose snapshot sees 107: InnoDB reads the row and stops. PostgreSQL finds the tuple whose xmin and xmax pass its snapshot check, here slot 2.
3. A reader whose snapshot sees only 100: InnoDB rejects trx 107, applies undo to get 400, rejects 105, applies undo again to get 500. Cost grows with the k updates made since the snapshot.
4. Cleanup differs too. PostgreSQL's VACUUM must scan heap pages for dead tuples 500 and 400. InnoDB's purge discards the two undo records once no snapshot needs them, and the row never moved.

**Oracle** works the same way at block granularity. Changes write undo entries to undo segments; a query notes the SCN at which it began, and for each block changed after that SCN the database copies the current block and applies undo to rebuild a **consistent read (CR) clone** as of the query's SCN.

The danger is the reverse of PostgreSQL's. Oracle reuses undo segments in a circular fashion, so the undo a long report needs may be overwritten, and the report fails with **snapshot too old**. An undo retention period, the minimum time undo is kept before reuse, set long enough and backed by enough undo space avoids it. PostgreSQL never overwrites a version a snapshot needs; it grows instead.

**Garbage collection** splits two ways in Wu et al. *Tuple-level* GC examines individual versions: background vacuuming (PostgreSQL's VACUUM, InnoDB's purge) or *cooperative cleaning*, where transactions walking a chain remove expired versions themselves, as in Hekaton, SQL Server's in-memory OLTP engine, which then needs an occasional full pass for rows nobody reads. *Transaction-level* GC reclaims everything a finished transaction wrote once no active transaction can see it, tracked in **epochs**, groups of transactions counted in and out.

**Index management**: *physical pointers* name one exact version, so every new version needs an entry in every index, as in PostgreSQL without HOT. *Logical pointers* name the row (InnoDB uses the primary key, Oracle a tuple id) and stay put when versions change; readers then walk the chain. InnoDB secondary indexes delete-mark old entries and insert new ones only when an indexed column changes.

Indexes in either design carry no visibility, so the study notes index-only scans are impossible unless versioning information reaches the index. PostgreSQL's answer is the visibility map from lesson 8. InnoDB's docs say a covering-index read falls back to the clustered index when a secondary index record is delete-marked or its page was updated by a newer transaction, and from there to the undo chain.

In summary:

- **Update cost**: append-only writes a full tuple (plus index entries without HOT); delta writes a small undo record and updates in place.
- **Old-snapshot read**: append-only checks tuples in place; delta walks k undo records.
- **Cleanup**: VACUUM scans heap pages; purge works through the undo logs.
- **Long transaction**: PostgreSQL bloats the table, InnoDB grows the history list and undo tablespace, Oracle risks snapshot too old.

> **warn:** Every design pays for long-running transactions, only differently. The InnoDB docs ask you to commit regularly, even transactions that only read, because otherwise update undo cannot be discarded and the rollback segment can fill its undo tablespace.

> **key:** MVCC is four choices: a concurrency protocol, version storage (append-only, time-travel or delta), garbage collection (tuple-level or transaction-level) and index pointers (physical or logical). PostgreSQL's heap, VACUUM and HOT follow from append-only storage with physical pointers; InnoDB's undo, purge and history list follow from deltas with logical ones.

**Quiz:** A table has 8 secondary indexes, and the workload mostly updates one non-indexed column of hot rows. Which storage design minimizes index work per update?
A. Append-only with physical pointers, because each version gets its own index entries
B. Delta storage with logical pointers: the row is updated in place and secondary indexes change only when an indexed column does
C. Append-only newest-to-oldest, because the chain head is always current
D. All the same: every MVCC update must touch every index

*Answer:* B. Delta storage with logical pointers: the row is updated in place and secondary indexes change only when an indexed column does. Physical pointers need an entry per version in every index, and newest-to-oldest must repoint indexes at each new head. With logical pointers, an index names the row, not a version, so updating a non-indexed column leaves all 8 indexes untouched. PostgreSQL gets close only when HOT applies, which needs free space on the page.

**Quiz:** A 6-hour report runs on Oracle while a batch job updates the same table heavily. On PostgreSQL the same pair would bloat the table. What is the Oracle-specific failure to expect?
A. The report waits for the batch job's row locks
B. The report silently returns current data
C. The report fails with snapshot too old once undo it needs is overwritten; set a long enough undo retention period
D. The batch job fails with ORA-08177

*Answer:* C. The report fails with snapshot too old once undo it needs is overwritten; set a long enough undo retention period. Oracle readers never wait for writers and never see data newer than their SCN. They rebuild old blocks from undo, which is reused circularly, so a long report can find its undo gone and fail with snapshot too old. ORA-08177 is a SERIALIZABLE write conflict, unrelated to a read-only report.

## Lesson 10: Lab: build a toy MVCC store with snapshot isolation and SSI

Time to build it. The lab is a toy MVCC store in about 160 lines of standard-library Python, with a 60-line fuzzer:

- an XID counter and a status table standing in for `pg_xact`;
- versions with `xmin` and `xmax`, appended oldest-first per key, as in PostgreSQL's heap;
- snapshots as `xmin:xmax:xip` and the `visible()` rule from lesson 2;
- first-updater-wins writes that raise a serialization failure;
- SSI: SIRead sets, rw edges found both ways (lesson 6), dangerous-structure checks and Ports and Grittner's safe-retry victim rule;
- a vacuum that removes versions older than the oldest running snapshot.

```
def begin(s, ssi=False, read_only=False):
    running = [x for x, st in s.status.items() if st == "running"]
    xid = s.next_xid; s.next_xid += 1
    s.status[xid] = "running"
    snap = Snap(min(running + [xid]), xid, running)   # xmin:xmax:xip
    t = s.txs[xid] = Tx(xid, snap, ssi, read_only)
    return t

def committed_for(s, xid, snap):
    return xid < snap.xmax and xid not in snap.xip and s.status[xid] == "committed"

def visible(s, v, t):                      # lesson 2, unchanged
    created = v.xmin == t.xid or s.committed_for(v.xmin, t.snap)
    if not created: return False
    if v.xmax == 0: return True
    if v.xmax == t.xid: return False
    return not s.committed_for(v.xmax, t.snap)

def concurrent(s, a, b):  # b had not committed when a took its snapshot
    return a is not b and s.status[b.xid] != "aborted" and \
        (b.xid >= a.snap.xmax or b.xid in a.snap.xip)
```
*Snapshots and visibility. Simplified: XIDs are assigned at begin and the snapshot is taken then; PostgreSQL assigns XIDs at the first write and takes the snapshot at the first statement.*

```
def write(s, t, key, val, pred=None):
    s._check(t)
    chain = s.data.setdefault(key, [])
    live = [v for v in chain if s.status[v.xmin] != "aborted"]
    if live:
        head = live[-1]                       # newest version of the row
        newer = head.xmin != t.xid and not s.committed_for(head.xmin, t.snap)
        taken = head.xmax not in (0, t.xid) and s.status[head.xmax] != "aborted"
        if newer or taken:                    # someone else got there first
            s._abort(t)
            raise SerializationFailure("could not serialize access due to concurrent update")
        head.xmax = t.xid
    chain.append(V(t.xid, val)); t.wrote = True
    if t.ssi:                                 # read came first: SIRead check
        for r in list(s.txs.values()):
            if r is not t and r.ssi and s.status[r.xid] != "aborted" \
               and (key in r.reads or (pred and pred in r.reads)) \
               and s.concurrent(t, r):
                s._edge(r, t)                 # rw edge r to t
    s._dangerous(t)
```
*First-updater-wins and the read-first half of rw detection. A `pred` names a predicate such as `pred:on_call`, standing in for PostgreSQL's SIRead locks on index gaps, so inserts into a range someone read also form edges.*

```
def _structures(s):  # T1 -rw-> T2 -rw-> T3 with T3 the first to commit
    for t2 in s.txs.values():
        if s.status[t2.xid] == "aborted": continue
        for x3 in t2.out:
            t3 = s.txs[x3]
            if s.status[x3] != "committed": continue   # rule 1: wait for T3
            if t2.commit_seq and t2.commit_seq < t3.commit_seq: continue
            for x1 in t2.inc:
                t1 = s.txs[x1]
                if s.status[x1] == "aborted": continue
                if t1.commit_seq and t1.commit_seq < t3.commit_seq: continue
                if t1.ro and not (x3 < t1.snap.xmax and x3 not in t1.snap.xip):
                    continue   # read-only T1: T3 must commit before T1's snapshot
                yield t1, t2, t3

def _dangerous(s, me, mark_only=False):
    for t1, t2, t3 in list(s._structures()):
        victim = t2 if s.status[t2.xid] == "running" else t1  # rules 2 and 3
        if s.status[victim.xid] != "running": continue
        if victim is me and not mark_only:
            s._abort(me)
            raise SerializationFailure("... read/write dependencies ...")
        victim.doomed = True                  # fails at its next statement
```
*Dangerous structures with the commit-ordering rule, Ports and Grittner's read-only rule (a read-only T1 counts only if T3 committed before T1's snapshot) and the safe-retry victim choice. Like PostgreSQL, the toy keeps lists of rw edges in and out per transaction, not the original paper's two flags.*

The write-first half lives in `read()`: while scanning a key's versions, a version skipped because its creator is concurrent, or a visible version whose `xmax` belongs to a concurrent transaction, adds the edge reader to writer, exactly the two MVCC signals of lesson 6. Then three scenarios from this course run twice, under plain SI and under SSI: the doctors (lesson 4), the docs' `mytab` sums (lesson 4) and the read-only batch report (lesson 4, with the abort choice of lesson 6).

```
$ python3 lab.py
doctors  SI : (2, 2, ['Alice commits', 'Bob commits'], [])
doctors  SSI: (2, 2, ['Alice commits', '40001 could not serialize access due to read/write dependencies among transactions'], ['bob'])
mytab    SI : ('A inserts 30', 'B inserts 300')
mytab    SSI: ('A inserts 30', '40001 could not serialize access due to read/write dependencies among transactions')
batch    SI : ('report: batch 1 has 0 receipts', 'receipt added to batch 1')
batch    SSI: ('report: batch 1 has 0 receipts', '40001 could not serialize access due to read/write dependencies among transactions')
```
*Real output. Under SI every anomaly commits: nobody on call, the pair (30, 300), and a report on batch 1 that misses a receipt added to batch 1 afterwards. Under SSI the pivot T2 is aborted each time, as the safe-retry rule prefers.*

**Animation: The toy catches the doctors, step by step (SSI)**
1. Both read alice and bob with predicate pred:on_call and count 2. Each read adds the keys and the predicate to that transaction's SIRead set.
2. Alice writes alice. Bob's SIRead set holds alice and Bob is concurrent, so the write records rw edge Bob to Alice. Alice commits: one edge is not a cycle.
3. Bob writes bob. Alice, though committed, still holds SIRead on bob, so edge Alice to Bob is added. Bob now has an rw edge in and out, and T3 (Alice) committed first.
4. The victim rule picks the running pivot, Bob: 40001 at the write, where PostgreSQL 17 also failed Bob when these steps ran at Serializable here. Bob stays on call; a retry would count 1.

Now the fuzzer: 20,000 random schedules of 3 transactions over keys x, y and z. Each transaction reads 2 random keys, writes 1 random key with a value computed from its reads, and commits; aborted transactions are not retried. A checker replays every serial order of the committed transactions and calls a run anomalous if none reproduces both the values read and the final state.

**Predict:** Guess before the numbers: what share of the 20,000 schedules commit a non-serializable result under SI, and how many under SSI?

*Answer:* **SI: 9,358 of 20,000 (46.8%) were not serializable.** **SSI: 0.** This workload is deliberately hostile, three keys and heavy overlap, so the SI share says nothing about real applications; the zero is the point. SSI paid in aborts: 25,616 aborted transactions out of 60,000 against 15,572 under SI, because rw-dependency failures come on top of the write-write ones.

**Animation: Toy fuzzer: 20,000 schedules, 3 transactions, 3 keys**
1. A real run of fuzz.py. Under SI 9,358 schedules committed a result that no serial order produces, each with two rw edges in a row; every transaction writes, so none is a read-only anomaly.
2. Under SSI not one committed result was non-serializable, across all 20,000 schedules.
3. The price is aborts. SI aborted 15,572 of 60,000 transactions on first-updater-wins; SSI aborted 25,616, adding rw-dependency failures on top.

Some of those extra aborts were unnecessary. SSI aborted a transaction with an rw-dependency failure in 10,246 schedules. In 472 of them (4.6%), the same schedule under plain SI committed at least those transactions and still produced a serializable result, so the abort was not needed. Those are **false positives**: a dangerous structure without a real cycle, as lesson 6 warned. A checker that tested the full graph for cycles, as Precisely Serializable Snapshot Isolation (PSSI) does, would avoid them at the cost of tracking wr and ww edges too.

Last, the cost side from lesson 8. `vac.py` loads 100 rows, opens one long-lived snapshot, then runs 10 single-row update transactions per tick and calls `vacuum()` after each tick. Vacuum removes a version only when its deleter committed and is older than the oldest running snapshot's `xmin`. At tick 40 the old snapshot finally commits.

**Animation: Dead versions kept with one long-lived snapshot (u = 10 per tick)**
1. Real output: vacuum runs every tick but keeps every dead version, because the old snapshot could still need each one. 10 per tick for 10 ticks: 100.
2. 200 at tick 20 and 300 at tick 30: exactly u x T, the model from lesson 8, since each update leaves one dead version.
3. At tick 40 the snapshot ends and that tick's vacuum removes all 400 dead versions at once. From then on each pass removes only the 10 made since the previous pass.

> **warn:** Toy caveats: a transaction that meets a concurrent uncommitted writer fails at once instead of waiting for it as PostgreSQL does; SIRead locks are exact keys and named predicates, never coarsened to pages or relations; there is no memory limit, no summarization of old transactions, no subtransactions and no freezing. The rules are PostgreSQL's; the costs are not.

> **key:** Snapshot isolation is a visibility rule plus one write-write check, and SSI adds only rw-edge bookkeeping and a test for two edges in a row. The fuzzer shows both halves of the bargain: zero anomalies, paid for with extra aborts, some of them false positives.

**Quiz:** In the toy, Alice commits before Bob writes, yet Bob's write still forms the edge Alice to Bob. What would break if SIRead entries were dropped when their transaction commits?
A. Nothing, because committed transactions cannot be in a cycle
B. Bob would block instead of aborting
C. Lost updates would reappear under SSI
D. The edge Alice to Bob would never be recorded, both doctors would go off call, and write skew would commit under SSI

*Answer:* D. The edge Alice to Bob would never be recorded, both doctors would go off call, and write skew would commit under SSI. The rw edge from Alice to Bob is formed by Bob's later write meeting Alice's read. If Alice's SIRead entry vanished at commit, only the edge Bob to Alice would exist, no pivot would appear and Bob would commit. This is why Ports and Grittner keep SIRead locks until every concurrent transaction has finished. Lost updates are still caught by first-updater-wins.

## Sources

- [PostgreSQL docs: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL docs: Concurrency Control introduction](https://www.postgresql.org/docs/current/mvcc-intro.html)
- [PostgreSQL docs: Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html)
- [PostgreSQL docs: Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [PostgreSQL docs: Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [PostgreSQL docs: Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html)
- [PostgreSQL docs: Snapshot information functions](https://www.postgresql.org/docs/current/functions-info.html)
- [PostgreSQL docs: Transactions and Identifiers](https://www.postgresql.org/docs/current/transaction-id.html)
- [PostgreSQL source: heapam_visibility.c](https://github.com/postgres/postgres/blob/master/src/backend/access/heap/heapam_visibility.c)
- [Berenson et al., A Critique of ANSI SQL Isolation Levels (1995)](https://arxiv.org/abs/cs/0701157)
- [Ports and Grittner, Serializable Snapshot Isolation in PostgreSQL (2012)](https://arxiv.org/abs/1208.4179)
- [psycopg 3 docs: errors and SQLSTATE classes](https://www.psycopg.org/psycopg3/docs/api/errors.html)
- [PostgreSQL docs: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL docs: SELECT, the locking clause](https://www.postgresql.org/docs/current/sql-select.html)
- [PostgreSQL docs: Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
- [Hermitage: testing transaction isolation levels (Kleppmann)](https://github.com/ept/hermitage)
- [Adya, Weak Consistency: A Generalized Theory (MIT thesis, 1999)](https://publications.csail.mit.edu/lcs/pubs/pdf/MIT-LCS-TR-786.pdf)
- [MySQL docs: Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html)
- [MySQL docs: InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html)
- [MySQL docs: Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [MySQL docs: Purge Configuration](https://dev.mysql.com/doc/refman/8.4/en/innodb-purge-configuration.html)
- [SQL Server docs: SET TRANSACTION ISOLATION LEVEL](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql)
- [Oracle Database Concepts: Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Wu et al., An Empirical Evaluation of In-Memory MVCC (VLDB 2017)](https://www.vldb.org/pvldb/vol10/p781-Wu.pdf)
