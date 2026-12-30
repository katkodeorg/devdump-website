# Crash recovery (ARIES)

How a steal, no-force database survives crashes: LSNs, physiological redo and logical undo, CLRs, savepoints, fuzzy checkpoints, the three restart passes, log truncation, and how PostgreSQL, InnoDB and SQL Server differ.

Storage, I/O and distributed · Advanced · 10 lessons · about 142 minutes · https://devdump.katkode.com/courses/aries-crash-recovery

Why it matters: ARIES replays the WAL against dirty buffer-pool pages.

Prerequisites: [fsync, write-ahead logs and group commit](https://devdump.katkode.com/courses/fsync-wal-group-commit.md), [Buffer pools and page eviction: CLOCK, LRU-K, 2Q, ARC and S3-FIFO](https://devdump.katkode.com/courses/buffer-pool-eviction.md)

## What you will learn

- Explain why steal requires undo and no-force requires redo, and how the WAL rule makes both possible
- Use pageLSN, recLSN, flushedLSN and lastLSN to decide whether a page may be written or an update must be redone
- Rebuild the transaction and dirty page tables in an analysis pass and compute where redo starts
- Trace undo with CLRs and UndoNextLSN, including a second crash during recovery
- Explain why ARIES repeats history for losers instead of redoing only committed work
- Explain why ARIES redo must be page-oriented while undo may be logical, using a B+tree page split
- Trace rollback to a savepoint and a nested top action through CLRs and UndoNextLSN
- Compute the log truncation point and explain how PostgreSQL, InnoDB and SQL Server ADR change the undo pass

## Lesson 1: Why a crash needs both undo and redo

From the prerequisite courses you know the two halves of the setup: a **buffer pool** caches disk pages in memory and evicts dirty ones, and a **write-ahead log (WAL)** records every change and is made durable with fsync. Database management systems (DBMSs) built this way update pages **in place**: a modified page goes back to the same disk location it was read from. (The main alternative, shadow paging, writes a modified page to a new location and switches a pointer to it at commit, which is how LMDB works.)

A crash (power loss, kernel panic, process kill) wipes the buffer pool. What survives is the disk copy of each page plus the part of the log that already reached stable storage. **Crash recovery** is the code that runs at restart to turn that leftover state into a correct one: every committed transaction fully present, every uncommitted one fully gone.

The classic design for this is **ARIES**, short for Algorithm for Recovery and Isolation Exploiting Semantics, published in 1992 by Mohan and colleagues at IBM. Most of its ideas live on in today's databases, so it is the model this course teaches.

How hard recovery is depends on two buffer pool rules, as defined in the ARIES paper (Mohan et al., 1992), which takes the terms from Haerder and Reuter (1983):

- **Steal**: the buffer pool may write a page to disk while it holds changes of a transaction that has not committed yet. **No-steal** forbids that.
- **Force**: a transaction may not commit until every page it modified is written to disk. **No-force** lets it commit with its pages still dirty in memory.

Steal means disk can hold uncommitted data, so recovery must be able to **undo**; SQLite's rollback journal is the undo-only case, since it may spill uncommitted pages to the database file but forces every page at commit. No-force means disk can miss committed data, so recovery must be able to **redo**; SQLite's WAL mode is the redo-only case, copying only committed changes from its log into the database file.

**Animation: Steal and no-force leave the disk wrong in both directions**
1. Both transactions update pages in the buffer pool. Each update also appends a log record to the in-memory log buffer.
2. Steal: memory is tight, so the buffer pool evicts a page that holds an uncommitted change of T2. Disk now contains data that may never commit.
3. No-force: T1 commits by forcing only its log records to disk. Its modified page stays dirty in memory, so the data pages on disk lack a committed change.
4. Crash: everything volatile is gone. Disk has T2 data that must be undone and misses T1 data that must be redone. Only the log can tell recovery which is which.

**Animation: What recovery must do under each buffer policy**
1. Each cell counts the recovery actions needed: undo, redo, both (2) or neither (0). No-steal plus force needs neither, provided the commit-time page writes are atomic (shadow paging gives that); otherwise a crash mid-commit still needs a log.
2. Steal alone forces undo; no-force alone forces redo. Each relaxation buys runtime freedom and costs one recovery mechanism.
3. ARIES targets the hardest cell, steal plus no-force, because it gives the buffer pool and commit path the most freedom at runtime.

Why accept the hard cell, as InnoDB, SQL Server and DB2 all do? No-steal means a transaction's whole write set (every page it has modified) must stay pinned in memory until commit. And with **record-level locking**, where transactions lock individual records instead of whole pages so that several of them can have uncommitted changes on the same page at once, the ARIES paper notes that a page that always holds some uncommitted update might then never be written at all. Force means every commit waits for random writes of every page it touched, instead of one sequential append to the log. The figure below is a deliberately simple cost model of that second point.

**Animation: Commit latency: force pages versus force only the log**
1. Simplified model: force pays one random write per modified page, done one after another, plus the commit log flush; no-force pays only the log flush. Both costs are illustrative slider values, not measurements.
2. Even with fast random writes the force line still grows with transaction size, while the no-force line stays flat. Real systems also batch commits (group commit), widening the gap.

Both rules lean on the WAL protocol, which ARIES keeps exactly:

1. **Log before data**: a dirty page may be written to disk only after the log records describing its changes are on stable storage. This makes undo possible after a steal.
2. **Log at commit**: a transaction counts as committed only once its commit record and everything before it are on stable storage. This makes redo possible under no-force.

The rest of this course is about the bookkeeping that lets recovery apply those log records precisely, and survive crashing again in the middle of recovery.

> **key:** Steal creates the need for **undo**, no-force creates the need for **redo**. ARIES allows both, so it must do both, using only the log and a little state stored on each page.

**Quiz:** A system uses no-steal and no-force. After a crash, which work can recovery skip entirely?
A. Redo of committed transactions, because their pages were written at commit
B. Undo of uncommitted transactions, because their changes never reached the data pages
C. Both, because the log already contains everything
D. Neither, because the log may be incomplete

*Answer:* B. Undo of uncommitted transactions, because their changes never reached the data pages. No-steal guarantees no uncommitted change was ever written to a data page, so there is nothing to undo. No-force means committed changes may still be missing on disk, so redo is still required.

**Quiz:** Under steal, the buffer pool wants to evict a page whose newest change is described by a log record still sitting in the in-memory log buffer. What must happen first?
A. Nothing, the page can be written right away
B. The transaction that made the change must commit
C. The log must be flushed at least up to that record
D. The page must be copied to a shadow location

*Answer:* C. The log must be flushed at least up to that record. Write-ahead logging: before a page goes to disk, the log records for its changes must be stable. Otherwise a crash could leave an uncommitted change on disk with no log record to undo it.

## Lesson 2: LSNs, pageLSN and the two tables recovery rebuilds

ARIES ties everything to the **log sequence number (LSN)**. Every log record gets one when it is appended, and LSNs only increase. In the paper an LSN is simply the address of the record's first byte in the ever-growing log, so comparing two LSNs tells you which record came first.

We will use round numbers (10, 20, 30, ...) so the examples are easy to follow.

An **update log record** carries these fields (ARIES paper, section 4.1):

- `LSN`, `Type` (update, compensation, prepare, end, ...) and `TransID`
- `PrevLSN`: the previous record written by the same transaction, so each transaction's records form a backward linked list (0 for its first record)
- `PageID`: the page the update touched
- `Data`: enough to redo the change and to undo it, for example the before and after values of a field

How the Data field describes the change (raw bytes, an operation, or something in between) decides what redo and undo may do with it; lesson 3 is about exactly that. Our examples use before and after values.

Four more LSN-valued fields connect the log to everything else:

- **pageLSN**, stored inside every data page: the LSN of the newest log record applied to that page; the change is logged and applied while the page's latch (a short-term lock) is held, so each page's changes enter the log in the order they were made.
- **flushedLSN**, in memory: the last LSN known to be on stable storage.
- **lastLSN**, per transaction: its newest log record.
- **recLSN**, per dirty page: roughly the first log record that dirtied the page since it was last written to disk. The paper records the end-of-log LSN at the moment the clean page is first fixed for update (fixed is the paper's word for pinned in the buffer pool), which is the same point.

The last two live in the **Active Transaction Table (ATT)** and the **Dirty Page Table (DPT)**.

The example below also contains a **checkpoint**: a pair of log records, BEGIN-CHECKPOINT and END-CHECKPOINT (drawn as BEGCK and ENDCK), whose second record stores a copy of both tables so restart can start reading the log there instead of at its beginning. Lesson 4 shows how one is written.

**Animation: The running example: ten log records and three pages**
1. Three transactions update pages P1, P2 and P3, which hold values A=100, B=50, C=7. A checkpoint (BEGCK, ENDCK) sits at LSN 30 and 40. T1 commits at 70 and ends at 90.
2. T1 changes A on P1 from 100 to 90. The update writes LSN 10 into P1, so P1 now says: I reflect the log up to 10.
3. T2 changes B on P2 from 50 to 60. P2 gets pageLSN 20.
4. T1 changes C on P3 from 7 to 8 at LSN 50. Its PrevLSN is 10, linking it to T1's earlier record.
5. T2 changes A on P1 from 90 to 95 at LSN 60; P1 pageLSN jumps from 10 to 60. Simplified: T1 locks A until it commits at 70, so a real T2 would wait or change another record on P1. Reusing A keeps the numbers small.
6. T3 changes B on P2 from 60 to 40 at LSN 80. Two uncommitted transactions have now touched P2 (the same simplification as for A: a real T3 would wait for T2's lock on B).
7. T2 changes C on P3 from 8 to 12 at LSN 100. Then the system crashes. Lesson 6 recovers from exactly this log.

$$
\text{write page } x \text{ to disk only if } \mathit{pageLSN}(x) \le \mathit{flushedLSN}
$$
*The WAL rule in LSN form. If it does not hold, the buffer pool first forces the log up to pageLSN(x).*

**Predict:** In our example the buffer pool stole P1 (writing T2's uncommitted A=95 to disk) at some moment after LSN 60 and before the crash. What is the smallest flushedLSN that the WAL rule allows at that moment?

*Answer:* **60.** P1's pageLSN is 60, so the log must be stable at least through LSN 60 before P1 can be written. That guarantees the record needed to undo T2's change (before value 90) survives any crash that follows.

The two tables summarize what is in flight:

- **ATT**: one entry per transaction that has not written its end record, with its status and lastLSN. lastLSN is where undo would start for that transaction.
- **DPT**: one entry per dirty page in the buffer pool, with its recLSN. The smallest recLSN is the oldest log position whose effect might be missing on disk.

Both tables live in memory, so a crash destroys them. Restart rebuilds them from the last checkpoint plus the log. A small **master record** at a fixed disk location stores the LSN of the last complete checkpoint so restart knows where to begin.

> **warn:** Do not mix up pageLSN and recLSN. In the example, P1 was first dirtied at LSN 10 and last changed at 60, so its recLSN is 10 while its pageLSN is 60. recLSN says where redo for the page might need to start; pageLSN says which changes the page already contains.

**Quiz:** flushedLSN is 40. The buffer pool picks P3 for eviction; its pageLSN is 50 and its recLSN is 50. What does a correct buffer pool do?
A. Write P3 now, since recLSN 50 is greater than flushedLSN
B. Force the log through at least LSN 50, then write P3
C. Refuse to evict P3 until the transaction that wrote LSN 50 commits
D. Write P3 and lower its pageLSN to 40

*Answer:* B. Force the log through at least LSN 50, then write P3. The WAL rule compares pageLSN with flushedLSN: 50 is greater than 40, so the log must be forced through 50 first. Waiting for commit is the no-steal rule, which ARIES does not need.

**Quiz:** Why does each page carry its own pageLSN instead of the DBMS just remembering which pages were flushed?
A. The pageLSN is written atomically with the page, so after a crash the disk copy itself says which logged updates it already contains
B. It saves memory in the buffer pool
C. It lets the log be deleted after every checkpoint
D. It replaces the need for the Dirty Page Table

*Answer:* A. The pageLSN is written atomically with the page, so after a crash the disk copy itself says which logged updates it already contains. Any in-memory record of flushes is lost in the crash, and logging every flush would cost extra writes. The pageLSN travels with the page, so redo can compare it with a log record's LSN and know for sure whether that update is present.

## Lesson 3: What a log record describes: physical, logical and physiological

Lesson 2 said an update record carries enough to redo and to undo its change. *How* the change is described decides what recovery can do with it. Take one tiny change: transaction T1 inserts the row (42, 'ada') into a table. The row lands on heap page P7, and key 42 goes into leaf page P5 of the table's index.

The logging notes of CMU 15-445, Carnegie Mellon University's database systems course, name three ways to write that down:

- **Physical**: the byte-level change at a specific location, like a diff. *P7, these bytes at this offset: before ..., after ...*
- **Logical**: the high-level operation. *INSERT (42, 'ada') INTO the table.* One record can cover many pages, here the heap page and the index leaf.
- **Physiological**: physical to one page, logical inside it (a name popularized by Gray and Reuter's 1993 textbook *Transaction Processing*). *P7: insert record (42, 'ada') in slot 3.* The record names exactly one page, but not the byte position inside it.

The notes call physiological logging the most common approach, and it buys two things at once. Naming one page keeps redo local and cheap. Naming a slot instead of a byte offset lets the page reorganize itself after the record was written, for example compacting free space inside a slotted page, without invalidating the record.

Logical logging writes the least, but the same notes warn that recovery with it is hard when transactions run concurrently, and slow, because it means re-executing operations.

**Animation: Which pages redo must touch for each record style**
1. Physical: redo overwrites a byte range of P7. It names one page and replays exactly, but every reorganization of the page must then be logged byte for byte too, and the record is useless for undo once other transactions move the bytes.
2. Physiological: redo opens P7 and inserts the record into slot 3; the page may lay its bytes out differently, so compaction never has to be logged byte by byte. Still exactly one page, so one pageLSN comparison decides whether to redo.
3. Logical: redo re-executes the INSERT, which writes the heap page and must search the index from its root to find a leaf. The pages it ends up modifying need not be the ones modified the first time.
4. After a crash P7 may be on disk with the row while P5 is not, or the reverse. No single pageLSN says whether a two-page operation is half applied, so the pageLSN test cannot decide.

ARIES therefore insists on **page-oriented redo**: the record names the page that was modified during normal processing, and redo modifies that same page without examining any other page or index descriptor (paper, section 1.1). That is exactly what the pageLSN test from lesson 2 needs: one record, one page, one comparison.

The paper contrasts this with System R, SQL/DS and AS/400, which redo index changes logically from the data page records, retraversing the index tree. It also names a bonus, **recovery independence**: one page can be recovered without reading any other page, which keeps media recovery simple.

Undo has a different problem: by the time a transaction rolls back, others may have moved its changes. The ARIES paper's example: a key inserted on page 10 of a B+tree by one transaction may be moved to page 20 by another transaction before the insert commits. If the first transaction rolls back, the key is located on page 20 by **retraversing the tree** and deleted there, and the CLR written (a **compensation log record**: a log record that describes an undo as a new change; lesson 4 covers them fully) describes the deletion **on page 20**.

So the undo is logical (find the key wherever it lives now), while the CLR it writes is an ordinary page-oriented record that redo can replay with the pageLSN test. The paper supports page-oriented redo for efficiency and logical undo for concurrency; its companion method ARIES/IM (ARIES for Index Management) applies this to B+tree indexes.

**Animation: Why a page-oriented undo breaks after a page split**
1. Leaf P5 holds keys 10, 20 and 30 and has room for one more. Page P9 is not in use yet.
2. T1 inserts key 42 into P5 and logs "P5: insert 42". T1 has not committed; with record locking it holds a lock on key 42 only, so others may still change P5.
3. T2 inserts 35. P5 is full, so it splits: P5 keeps 10 and 20, new page P9 gets 30, 35 and 42. Simplified: the parent page also gains a separator key. T1's uncommitted 42 now lives on P9.
4. T1 aborts. Undoing "P5: insert 42" on P5 finds no key 42 there; had other keys moved in, a positional undo could remove the wrong one. Page-oriented undo is wrong here.
5. Logical undo searches the index for 42, reaches P9, deletes it there and writes the CLR "P9: delete 42". The split itself stays, because 35 depends on it; lesson 5 shows how ARIES makes sure it is never undone.

> **key:** Redo is **page-oriented**: each record names one page, and pageLSN decides whether to apply it. Undo may be **logical**: re-find the data wherever it is now, then log what was actually done as a page-oriented CLR. Both halves rest on the same fact: CLRs describe the real undo action, so it need not be the exact inverse of the original.

One more property matters. A record like *add 5 to the counter in slot 2 of P3* is physiological but not **idempotent**, meaning that applying it twice gives a different result than applying it once: from 100, once gives 105 and twice gives 110. ARIES does not need idempotent records, because the pageLSN test applies each logged change to a page exactly once. Lesson 10 deletes that test from a working implementation and watches increments get applied twice.

The style also sets log volume: a byte image costs as many bytes as it covers, an operation is compact. The extreme physical record is a full page image, which engines log to survive torn pages; that belongs to the course on fsync, write-ahead logs and group commit (its lesson on checkpoints, torn pages and full-page writes).

**Quiz:** During redo, ARIES meets a record that says only "INSERT key 42 into index I", without naming a page. Why is that a problem?
A. The record is too large to fit in one log page
B. No single page's pageLSN can say whether the insert is already present, so redo cannot decide whether to apply it
C. Redo must skip it, because logical records always belong to losers
D. Logical records cannot be undone

*Answer:* B. No single page's pageLSN can say whether the insert is already present, so redo cannot decide whether to apply it. Redo's decision is a comparison between one page's pageLSN and the record's LSN. An index insert may touch several pages (the leaf, maybe a split), each at its own point in history after the crash. Page-oriented redo keeps the decision to one page.

**Quiz:** T1 inserted key 42 into leaf P5 and has not committed. T2's insert then split P5, moving 42 to P9. Now T1 aborts. What does ARIES write?
A. A CLR for P5 that removes the entry T1 added there
B. Nothing, since the split already removed 42 from P5
C. A CLR for P9 describing the deletion of 42, found by searching the index
D. CLRs that undo T2's split, then a CLR for P5

*Answer:* C. A CLR for P9 describing the deletion of 42, found by searching the index. Undo is logical: it re-finds key 42 by traversing the tree and deletes it from P9, where it is now. The CLR describes that page-oriented action on P9. T2's split must not be undone, since T2 and others may already depend on it.

## Lesson 4: Commit, abort with CLRs, and fuzzy checkpoints

Recovery is half restart code and half discipline during normal operation. Three normal-time actions matter.

**Commit.** The transaction appends a COMMIT record and the log is forced through it; only then is the client told the transaction committed. Later a TXN-END record (TXN is short for transaction) is appended to say the transaction will write nothing more. TXN-END does not need to be forced (CMU 15-445 notes). The data pages are not touched by commit at all: that is no-force.

**Animation: T1 commits while P1 waits in the buffer pool**
1. T1 updates C on P3. The log manager assigns LSN 50, and P3 gets pageLSN 50 while still only in memory.
2. T1 commits. Its COMMIT record (LSN 70) and everything before it are forced to disk in one sequential write. Then the client hears success.
3. TXN-END (LSN 90) is appended lazily; nobody waits for it. P3 is still dirty in memory, which is fine because the log can redo it.
4. Later the buffer pool evicts P1, whose pageLSN is 60. Since flushedLSN 70 is at least 60, the WAL rule allows the write even though T2 has not committed: a steal.

**Abort.** To roll back, the DBMS appends an ABORT record, then walks the transaction's PrevLSN chain backward, undoing each update. For every update it undoes, it writes a **compensation log record (CLR)** that describes the undo as a new change. A CLR has one extra field, **UndoNextLSN**: the PrevLSN of the record it compensates, meaning the next record still to be undone. When the chain reaches 0 it writes TXN-END.

CLRs are **redo-only**: they contain no undo information and are never undone themselves.

**Animation: Rolling back T5: each undo becomes a CLR**
1. T5 updated A, B and C at LSN 1 to 3, chained by PrevLSN (0, 1, 2). Then it decides to abort and appends ABORT at LSN 4.
2. Undo starts at the newest update, LSN 3. Restoring C writes CLR at LSN 5 whose UndoNextLSN is 2, the PrevLSN of record 3.
3. Next is LSN 2: restore B, write CLR at LSN 6 pointing to 1.
4. Then LSN 1: restore A, CLR at LSN 7 with UndoNextLSN 0, meaning nothing is left to undo. TXN-END at LSN 8 closes the transaction.

**Predict:** Suppose the system crashed right after CLR 6 reached disk, before CLR 7. At restart, how does ARIES know where T5's rollback should resume, and could it undo C a second time?

*Answer:* It reads T5's last record, CLR 6, and follows its **UndoNextLSN = 1**. Only record 1 is left to undo. Records 3 and 2 are skipped because the CLRs already account for them, so C and B are never undone twice. The paper's claim is that each update gets **at most one CLR**, no matter how many times restart is repeated.

**Checkpoints.** Without them, restart would have to scan the log from the very beginning. ARIES uses a **fuzzy checkpoint** that does not stop transactions. It is called fuzzy because the tables are copied while transactions keep changing them, so the copy describes no single instant exactly; analysis later corrects it by reading the log records that follow.

1. Write a BEGIN-CHECKPOINT record.
2. Build an END-CHECKPOINT record holding copies of the ATT and DPT, and append it. Transactions keep running meanwhile.
3. Once END-CHECKPOINT is on stable storage, store the BEGIN-CHECKPOINT LSN in the master record.

If the crash comes between steps 1 and 3, the checkpoint is incomplete and restart uses the previous one. ARIES does **not** flush dirty pages during a checkpoint; the buffer pool keeps writing them in the background, which is what lets redo start late in the log.

> **warn:** A checkpoint is not a point where the disk is consistent. A fuzzy checkpoint only records which transactions were active and which pages were dirty. Redo usually has to start **before** the checkpoint, at the smallest recLSN in the DPT, because a page dirtied long ago may still be unflushed.

**Quiz:** Why may a CLR never itself be undone?
A. CLRs are always forced to disk, so they are permanent
B. CLRs belong to the system, not to a transaction
C. CLRs are deleted at the next checkpoint
D. Undoing a CLR would reinstate the original change, and a rollback in progress must only move backward

*Answer:* D. Undoing a CLR would reinstate the original change, and a rollback in progress must only move backward. A CLR records progress of a rollback. Undoing it would reinstate an uncommitted change. Making CLRs redo-only and chaining them with UndoNextLSN guarantees rollbacks only move toward the start of the transaction.

**Quiz:** The last checkpoint began at LSN 30, and its DPT lists P1 with recLSN 10. Where must the redo pass start, at the latest?
A. LSN 30, the BEGIN-CHECKPOINT
B. LSN 40, the END-CHECKPOINT
C. LSN 10, the smallest recLSN
D. LSN 0, the start of the log

*Answer:* C. LSN 10, the smallest recLSN. P1 has been dirty since LSN 10 and may never have been written, so updates from LSN 10 onward might be missing on disk. Starting at 30 would lose them. Starting at 0 is safe but wasteful.

## Lesson 5: Partial rollback, savepoints and nested top actions

Not every rollback undoes a whole transaction. SQL's **SAVEPOINT** marks a point inside a transaction, and **ROLLBACK TO SAVEPOINT** undoes only the commands executed after it, after which the transaction carries on. The PostgreSQL docs give the tiny example: insert 1, set a savepoint, insert 2, roll back to the savepoint, insert 3, commit. The table ends up with 1 and 3, but not 2.

Engines also use savepoints internally. The ARIES paper notes that a system like DB2 establishes one before every SQL data manipulation command, to give **statement-level atomicity**: a statement that fails halfway is rolled back on its own, without aborting the transaction.

In ARIES a savepoint is just a remembered LSN (paper, section 5.2). When it is established, the transaction remembers its current lastLSN, called the **SaveLSN** (0 if it has logged nothing yet). Rolling back to it runs the same routine as an abort: walk the PrevLSN chain backward from lastLSN, undo each update and write a CLR whose UndoNextLSN is that update's PrevLSN, and stop at the SaveLSN. No locks are acquired during rollback.

Then the transaction goes forward again. Its next update is an ordinary record whose PrevLSN is the transaction's newest record, which is now the last CLR. That one link is what makes a later full rollback skip the work already undone.

**Animation: Roll back to a savepoint, continue, then abort**
1. One transaction logs updates U1 and U2 at 10 and 20, then sets a savepoint: SaveLSN = 20. It goes on with U3 and U4 at 30 and 40.
2. ROLLBACK TO SAVEPOINT: undo 40 and write CLR 50 (UndoNextLSN 30), undo 30 and write CLR 60 (UndoNextLSN 20). UndoNextLSN has reached the SaveLSN, so the rollback stops.
3. The transaction continues. U5 at 70 has PrevLSN 60, the last CLR, and U6 follows at 80. Records 30 and 40 stay in the log, already compensated.
4. Now it aborts fully: ABORT at 90, then undo 80 (CLR 100, UndoNextLSN 70) and 70 (CLR 110, UndoNextLSN 60). Following PrevLSN from 70 leads to record 60, a CLR.
5. CLR 60 is never undone; its UndoNextLSN sends undo straight to 20, skipping 30 and 40. Undo 20 (CLR 120) and 10 (CLR 130, UndoNextLSN 0), then END at 140. Six updates, six CLRs, none twice.

This is the shape of Fig. 13 in the ARIES paper, and of the restart quiz at the end of lesson 7, where the CLRs at 50 and 60 are called 4' and 3'. Restart undo for a loser follows exactly the same chain as a rollback during normal processing, so it gets the same skip.

**Predict:** Suppose the system crashes right after CLR 110 reaches disk, during the full rollback above. At restart, where does undo for this transaction begin, and how many CLRs will it write?

*Answer:* Its last record is CLR 110, whose **UndoNextLSN is 60**. Record 60 is itself a CLR, so undo jumps again to its UndoNextLSN, **20**. It undoes 20 and 10: **two CLRs**, then END. Across the rollback and the restart every update still has exactly one CLR.

> **tip:** Locks after a partial rollback: the ARIES paper says the locks acquired after the savepoint may be released once the rollback to it completes, because ARIES never undoes CLRs and never undoes the same update twice. It notes that DB2 cannot release them, since there a later rollback could undo the same updates again.

PostgreSQL implements savepoints differently: its transam README says savepoints are implemented using **subtransactions**, and ROLLBACK TO aborts the subtransactions back to the savepoint. A subtransaction's abort is recorded in pg_xact, the on-disk commit status log, instead of being undone with CLRs. Lesson 9 explains why that works there.

A harder case returns from lesson 3: T2's insert split leaf P5 into P5 and P9, and T1's key 42 moved to P9. What if **T2** now aborts? Undoing the split would pull 42 and every key inserted into P9 since then out from under other transactions. Yet the split cannot be a free-for-all either: if the system crashes halfway through it, the half-done split must be undone.

The ARIES paper (section 9) states the requirement with its own example, file extension: some updates of a transaction should become permanent once complete, whatever the transaction's outcome, while staying atomic themselves. The traditional answer runs them as an independent transaction, which the initiating transaction must wait for and which is vulnerable to lock conflicts with it.

ARIES calls such a sequence a **nested top action** and needs only three steps:

1. Remember the position of the transaction's last log record.
2. Log the actions as ordinary records with redo and undo information.
3. When they are done, write a **dummy CLR** whose UndoNextLSN points to the record remembered in step 1.

If the transaction rolls back later, undo reaches the dummy CLR and jumps over the whole sequence. If a crash interrupts the sequence before the dummy CLR, its records are plain undoable updates, so it is rolled back like any loser work. The paper calls the dummy CLR a kind of commit record for the nested top action: it has nothing to redo, and it normally need not be forced. A single-update action can simply be logged as one redo-only record.

**Animation: A page split logged as a nested top action**
1. A separate example with its own LSNs. T2 updated P3 at LSN 10. Now it must insert 35 into the full leaf P5, so it first splits P5 and remembers its lastLSN: 10.
2. The split is logged as ordinary undo-redo records: 20 formats new page P9 with 30 and 42, 30 removes them from P5, 40 adds a separator to parent P2. Simplified, one record per page.
3. The split is complete, so T2 writes the dummy CLR at 50 with UndoNextLSN 10, then inserts 35 into P9 at 60. Other transactions may now use P9 freely.
4. T2 aborts. Undo 60 (CLR at 80, UndoNextLSN 50). Next is 50, the dummy CLR: jump to 10. Records 20 to 40 are skipped and the split survives. Undo 10 (CLR at 90), then END.
5. Other ending: a crash right after LSN 30, before 40 and the dummy CLR. At restart T2 is a loser whose chain is 30, 20, 10, all ordinary updates, so undo removes the half-done split completely.

Many modern engines phrase the same idea as a separate, tiny **system transaction**. The SQL Server Constant Time Recovery paper (Antonopoulos et al., VLDB 2019) says system operations such as space allocation and B-tree page splits are always performed by short-lived system transactions that update the internal structures and immediately commit, so they are never undone as part of a long user transaction. ARIES avoids starting a transaction at all and the lock conflicts that come with an independent one; both make a structure change outlive the transaction that caused it.

**Quiz:** A transaction's log: update at 10, a completed page split logged as a nested top action at 20 to 40, the dummy CLR at 50 (UndoNextLSN 10), and an update at 60. It crashes before committing. Which records does restart undo?
A. 60 and 10
B. 60, 40, 30, 20 and 10
C. Only 60
D. 60, 50 and 10

*Answer:* A. 60 and 10. Undo starts at 60. Its PrevLSN leads to the dummy CLR at 50, which is never undone and points to 10, so the split records 20 to 40 are jumped over and the split stays. Then 10 is undone.

**Quiz:** After a ROLLBACK TO SAVEPOINT wrote CLRs at 50 and 60, the transaction logs an update at 70. Later it aborts fully. What stops undo from undoing 40 and 30 a second time?
A. The undo pass compares each page's pageLSN with the record's LSN
B. Following PrevLSN from 70 reaches CLR 60, whose UndoNextLSN jumps straight to the SaveLSN, 20
C. CLRs 50 and 60 are deleted once the partial rollback finishes
D. Records 30 and 40 are marked as undone inside the data pages

*Answer:* B. Following PrevLSN from 70 reaches CLR 60, whose UndoNextLSN jumps straight to the SaveLSN, 20. The new update's PrevLSN is the last CLR, and a CLR is never undone: undo follows its UndoNextLSN. Nothing is deleted from the log and undo does not consult pageLSNs.

## Lesson 6: Restart part 1: analysis, then redo that repeats history

ARIES restart runs three passes over the log, in this order:

1. **Analysis** scans forward from the last checkpoint and rebuilds the ATT and DPT as they were at the crash.
2. **Redo** scans forward from the smallest recLSN and reapplies every logged change that might be missing, for all transactions, including ones that will be rolled back. The paper calls this **repeating history**.
3. **Undo** walks backward and rolls back every transaction that was still active at the crash, the **losers**.

Each pass covers a different stretch of the log.

**Animation: Which part of the log each pass touches**
1. The log from the running example, LSN 10 to 100, with the checkpoint at 30 and 40. The crash happens right after LSN 100.
2. Analysis starts at BEGIN-CHECKPOINT (30) and reads to the end of the log.
3. Redo starts earlier, at the smallest recLSN (10), because P1 has been dirty since then. It also reads to the end.
4. Undo goes backward from the newest loser record (100) down to the oldest one (20, T2's first update). Its reach depends on how old the oldest loser is.

**Analysis rules** (CMU 15-445 notes; the paper's Fig. 10 pseudocode follows the same rules, but has no COMMIT case, because in the paper writing the end record is what commits a transaction). Scan forward from the BEGIN-CHECKPOINT record, and when END-CHECKPOINT arrives, merge in its tables. For each record:

- Any record of a transaction not in the ATT adds it with status U (undo candidate). Each record updates its lastLSN.
- COMMIT sets status C. TXN-END removes the transaction.
- ABORT leaves the status at U. A rollback that was in progress is simply finished by the undo pass, which resumes at the UndoNextLSN of the transaction's last CLR.
- An update or CLR for a page not in the DPT adds the page with recLSN equal to this record's LSN.

At the end, transactions still marked U are the losers, and RedoLSN is the smallest recLSN.

**Animation: Analysis pass on the running example**
1. Restart reads the master record: last complete checkpoint began at LSN 30. Analysis starts with empty tables and scans forward from there.
2. END-CHECKPOINT: copy its ATT (T1 lastLSN 10, T2 lastLSN 20) and DPT (P1 recLSN 10, P2 recLSN 20). Both transactions start with status U, a candidate for undo.
3. T1 updates P3. T1 lastLSN becomes 50. P3 is not in the DPT, so it is added with recLSN 50: it might be dirty and unflushed.
4. T2 updates P1, which is already in the DPT, so its recLSN stays 10. T2 lastLSN becomes 60.
5. COMMIT for T1: status becomes C. T1 will not be undone.
6. T3 was not in the checkpoint; its first record adds it to the ATT with lastLSN 80. P2 already has recLSN 20.
7. TXN-END for T1: remove it from the ATT. It is completely finished.
8. T2 updates P3: lastLSN 100. End of log. Losers are T2 and T3, and redo will start at the smallest recLSN, 10.

> **tip:** The DPT from analysis is conservative. It still lists P1 with recLSN 10 even though P1 was written to disk after LSN 60, because no log record mentions that write. Redo resolves such doubts by reading the page and checking its pageLSN.

Two details at the edges of the scan.

**Why start at BEGIN, not END?** The checkpoint copies the tables after BEGIN-CHECKPOINT is written, a little at a time, while transactions keep logging (paper, section 5.4). A record written in between may belong to a transaction or dirty a page that the copy missed, so analysis must read it. That is also why, at END-CHECKPOINT, the paper's analysis adds a checkpointed transaction only if it has not already seen one of its records.

**Loose ends.** A transaction marked C with no TXN-END gets its TXN-END written once redo is done (CMU notes). The paper's analysis also writes the missing end record of a transaction that had completely rolled back before the crash (its undo chain already reached 0), so the undo pass never sees it.

**Animation: A record that falls between BEGIN and END of a checkpoint**
1. A separate small example. BEGIN-CHECKPOINT at 200; the tables are copied right after it: the ATT holds T7 (lastLSN 190) and the DPT holds P4 (recLSN 150). Restart scans from here with empty tables.
2. While the END record is built, T4 writes its first update at 210, to page P5, which was clean. The copy taken at 200 contains neither T4 nor P5. Analysis reads 210 and adds both.
3. END-CHECKPOINT at 220: merge in T7 and P4, which analysis has not seen. Both tables are now complete.
4. Had analysis started at 220, T4 and P5 would be missing: T4 would never be undone, and if P5 was not written before the crash, redo would skip it and the change at 210 would be lost.

**Redo rules.** Scan forward from RedoLSN. For each update or CLR, reapply it unless one of these holds (CMU notes; paper Fig. 11):

- the page is not in the DPT (it was clean at the crash),
- the record's LSN is below the page's recLSN (that change was flushed before the page got dirty again),
- the page's on-disk pageLSN is at least the record's LSN (the change is already there; this check needs a page read).

A redone change sets pageLSN to the record's LSN. Redo writes **no** log records.

**Animation: Redo pass, record by record**
1. Disk state at the crash: P1 holds A=95 with pageLSN 60 (stolen), P2 holds B=60 with pageLSN 20 (written back after the checkpoint, before LSN 80), P3 was never written: C=7, pageLSN 0. Redo starts at RedoLSN 10.
2. LSN 10 (T1 on P1): P1 is in the DPT and 10 is at least recLSN 10, so fetch P1. Its pageLSN 60 is at least 10: the change is already on disk. Skip.
3. LSN 20 (T2 on P2): fetch P2. pageLSN 20 equals the record LSN, so the change is present. Skip.
4. LSN 50 (T1 on P3): P3 on disk has pageLSN 0, less than 50. Redo: C becomes 8, pageLSN 50.
5. LSN 60 (T2 on P1): P1 pageLSN is 60, so this change was in the stolen page. Skip. Note it belongs to a loser, and the check does not care.
6. LSN 80 (T3 on P2): pageLSN 20 is less than 80. Redo it, although T3 is a loser: B becomes 40, pageLSN 80.
7. LSN 100 (T2 on P3): pageLSN 50 is less than 100. Redo: C becomes 12. The database now matches the moment of the crash exactly.

> **key:** Redo is decided per page by LSN comparison alone, never by whether the transaction committed. Updates 80 and 100 belong to losers and are redone anyway. After redo the database is exactly as it was at the crash, and only then does undo begin.

Two refinements from the paper. If a page turns out to already hold the change, ARIES may raise that page's recLSN to pageLSN + 1, so later records for it are skipped without another page check. And because each page's updates are independent, redo can prefetch every DPT page with parallel I/O and replay per-page queues in parallel, as long as each page's records are applied in log order.

**Quiz:** Redo reaches LSN 60 (T2's update of P1). The DPT says P1 recLSN 10, and P1 read from disk has pageLSN 60. What happens?
A. Redo it, because 60 is at least recLSN 10
B. Skip it, because T2 is a loser
C. Skip it, because the page's pageLSN shows the change is already on disk
D. Undo it immediately, because the page holds uncommitted data

*Answer:* C. Skip it, because the page's pageLSN shows the change is already on disk. Passing the recLSN test only means the change might be missing. Reading the page settles it: pageLSN 60 means this update is already there. Loser status plays no role in redo, and undo waits for the undo pass.

**Quiz:** Which statement about the redo pass is true?
A. It may read pages whose changes turn out to be on disk already
B. It writes a log record for every update it reapplies
C. It only reapplies changes of committed transactions
D. It starts at the BEGIN-CHECKPOINT record

*Answer:* A. It may read pages whose changes turn out to be on disk already. The DPT over-approximates, so some fetched pages (P1 and P2 here) need nothing. Redo logs nothing, repeats loser changes too, and starts at the smallest recLSN, which can be before the checkpoint.

**Quiz:** Analysis finds T6's records: an update at 280 (PrevLSN 0), an update at 300 (PrevLSN 280), ABORT at 310 and a CLR at 320 that compensates 300 with UndoNextLSN 280. Then the log ends. What does restart do for T6?
A. Nothing: an aborted transaction is already rolled back
B. Undo 300 and 280 again, because ABORT means the rollback starts over
C. Redo only CLR 320, then write TXN-END
D. Redo whatever of 280, 300 and 320 is missing, undo only 280, then write TXN-END

*Answer:* D. Redo whatever of 280, 300 and 320 is missing, undo only 280, then write TXN-END. ABORT leaves T6 a loser (status U). Redo repeats history, CLR included. Undo starts at T6's last record, CLR 320, and jumps to its UndoNextLSN 280, so 300 is not undone a second time. After undoing 280 the chain reaches 0 and TXN-END is written.

## Lesson 7: Restart part 2: undo, CLRs, and crashing during recovery

The undo pass rolls back all losers together in **one backward sweep** of the log. Each loser has a next record to undo (its lastLSN, or a CLR's UndoNextLSN). At every step ARIES picks the **largest** of those LSNs, processes that record, and repeats until no loser is left (paper Fig. 12):

- an update: undo it on the page, write a CLR, set the page's pageLSN to the CLR's LSN, move to the record's PrevLSN;
- a CLR: just jump to its UndoNextLSN;
- when a transaction's chain reaches 0, write its TXN-END.

Undo does not consult the DPT or compare pageLSNs: thanks to redo, every logged change is known to be on the page.

**Animation: Undo pass on the running example**
1. After redo: A=95, B=40, C=12, the crash state. Losers T2 (undo next 100) and T3 (undo next 80). Undo always takes the largest pending LSN across all losers.
2. Largest pending LSN is 100 (T2). Restore C to 8 and write CLR 110 with UndoNextLSN 60. T2 now waits at 60, T3 at 80.
3. Largest is now 80 (T3). Restore B to 60, write CLR 120 with UndoNextLSN 0. T3 has nothing left, so TXN-END 130 is written for it.
4. Only T2 remains, at 60. Restore A to 90, CLR 140 with UndoNextLSN 20.
5. Finally LSN 20: restore B to 50, CLR 150 with UndoNextLSN 0, then TXN-END 160. Result: A=90 and C=8 from committed T1, B=50 as before any loser touched it.

**Predict:** Now suppose the machine crashes again during undo, right after CLR 140 reached disk (CLR 150 and END 160 never happened), and no page was written. On the second restart, how many CLRs will undo write?

*Answer:* **One.** Analysis sees CLR 110, CLR 120, T3's END at 130 and CLR 140, so only T2 is a loser, with UndoNextLSN = 20 taken from CLR 140. Redo repeats history again, now including the CLRs: it reapplies 6 records (50, 80, 100, 110, 120, 140), restoring A=90, B=60, C=8. Undo then handles only LSN 20 and writes a single CLR. Across both restarts each update got exactly one CLR, and the final state (A=90, B=50, C=8) is the same.

**Animation: Work done by each restart**
1. First restart: redo scans 10 records from LSN 10 and reapplies 3; undo writes 4 CLRs (and 2 TXN-END records).
2. Second restart after crashing at CLR 140: the log is longer, so redo scans 14 and reapplies 6, but undo writes only 1 CLR. Work already done in undo is never repeated.

**Why repeat history instead of redoing only winners** (the transactions that committed)? The paper (section 10.1) shows the failure of *selective redo* with fine-grained locking, the record-level locking from lesson 1 that lets two transactions change the same page. Take one page holding a counter, last written to disk at pageLSN 10 with value 100. Loser T2 logs add 5 at LSN 20, then committed T1 logs add 3 at LSN 30.

- Selective redo reapplies only LSN 30: value 103, pageLSN 30. Without repeated history, undo cannot assume a loser's change is on the page and must check the pageLSN, so undo of LSN 20 sees pageLSN 30, at least 20, assumes the add 5 is present and subtracts it: **98**. Wrong.
- Repeating history reapplies both: 108. Undo subtracts 5: **103**, the correct answer.

Once a page's pageLSN can run ahead of changes it does not contain, it stops being a true description of the page. Repeating history keeps it true.

> **key:** ARIES in one line: **repeat history, then undo the losers, logging every undo as a redo-only CLR whose UndoNextLSN skips what is already undone**. That makes recovery **idempotent**, meaning that running it again after a partial run ends in the same state as running it once: crash during analysis or redo and you simply start over; crash during undo and you resume where the CLRs say.

**In real systems.** Microsoft's documentation states that SQL Server's traditional recovery follows the ARIES model with analysis, redo and undo phases, and that recovery time is roughly proportional to the size of the longest transaction active at the crash, since undo must roll all of it back. Lesson 8 shows how its Accelerated Database Recovery removes that dependence, and lesson 9 how PostgreSQL and InnoDB arrange undo differently.

Redo's pageLSN test assumes a page on disk is either wholly old or wholly new. Torn pages, and the full-page images PostgreSQL logs to repair them, are covered in the fsync, write-ahead logs and group commit course (lesson 3 of this course pointed there).

> **warn:** Tuning tradeoffs follow directly from the passes. Rare checkpoints and slow background page writes make the smallest recLSN old, so redo scans more log. Long-running transactions make undo long and keep old log needed. Frequent checkpoints shorten redo but cost extra log and page writes at runtime. Lesson 8 computes how far back the log must be kept.

**Quiz:** One page, all records for it. Before the crash: updates 1 and 2, the page is written to disk, updates 3 and 4, a partial rollback writes CLRs 4' and 3', then updates 5 and 6. The transaction is a loser. What does ARIES do at restart?
A. Redo 3, 4, 5, 6 only; undo 6, 5, 4, 3, 2, 1
B. Redo 3, 4, 4', 3', 5, 6; undo 6, 5, 2, 1
C. Redo nothing, since the transaction is a loser; undo 6, 5, 2, 1
D. Redo 1 through 6; undo 6, 5, 4', 3'

*Answer:* B. Redo 3, 4, 4', 3', 5, 6; undo 6, 5, 2, 1. This is Fig. 13 of the ARIES paper. Redo repeats everything after the page write, CLRs included. Undo follows PrevLSN from 6 to 5, then reaches CLR 3', whose UndoNextLSN points at 2, so 4 and 3 are not undone again. Then 2 and 1. Lesson 5 builds this chain step by step.

**Quiz:** A database keeps very frequent fuzzy checkpoints, yet restart after a crash still takes an hour. Analysis and redo finish in seconds. What is the most likely cause?
A. The DPT was too large
B. Checkpoints were incomplete, so analysis started at the beginning of the log
C. Redo had to repeat history for loser transactions
D. A long-running transaction was active at the crash and undo must roll back all of its work

*Answer:* D. A long-running transaction was active at the crash and undo must roll back all of its work. Checkpoints bound analysis and, with good background flushing, redo. Undo is bounded only by how much work losers did. That is exactly the case Microsoft cites for long recovery and the motivation for Accelerated Database Recovery (lesson 8).

## Lesson 8: Log truncation, lock reacquisition and opening the database early

A log that only grows will eventually fill its disk, so engines recycle old log. Which prefix is safe to delete? A record must stay as long as some part of crash recovery might read it, and three parts can:

- **Redo** reads from the smallest recLSN in the DPT.
- **Undo**, at restart or in an ordinary rollback, may need every record of every active transaction, back to the first record of the oldest one.
- **Analysis** reads from the BEGIN-CHECKPOINT of the last complete checkpoint.

The SQL Server recovery paper (Antonopoulos et al., section 3.6) puts the undo part plainly: ARIES must keep the log from the begin LSN of the oldest active transaction, making log size proportional to transaction size.

$$
\mathit{TruncLSN} = \min\Big(\mathit{BeginCkpt},\ \min_{p \in \mathit{DPT}} \mathit{recLSN}(p),\ \min_{T \in \mathit{ATT}} \mathit{firstLSN}(T)\Big)
$$
*firstLSN is a transaction's first log record. Log below TruncLSN is not needed for crash recovery; backups, replication or change capture can still hold it longer.*

**Animation: Computing the truncation point on the running example**
1. Right after END-CHECKPOINT at 40: the checkpoint began at 30, P1 has been dirty since 10, and T1 started at 10. Both P1 and T1 pin LSN 10.
2. Just after LSN 100, with P1 written after 70 and P2 between 40 and 80 as in lessons 4 and 6. This is the live DPT, not the conservative one analysis rebuilds. T1 has ended; loser T2, which began at 20, pins the log.
3. Suppose no crash, and a new checkpoint begins at 110 while T2 is still running. A newer checkpoint does not help: the oldest active transaction still pins LSN 20.
4. T2 and T3 commit. Now the hot page P3, dirty since 50 and never written, sets the limit. Writing P3 would move it to 80.
5. P3 is written back. The oldest dirty page is P2 at 80, and the log below 80 can be recycled.

A pin costs log space in proportion to how long it lasts. In a simple model where the log grows at r MB/s and the oldest pin is m minutes old, at least r x 60 x m MB must be kept: at 10 MB/s a transaction open for 10 minutes pins 6 GB, for an hour 36 GB, and at 50 MB/s for an hour 180 GB. These rates are illustrative inputs, not measurements. Microsoft's documentation describes exactly this effect: the log cannot be truncated while long-running transactions are active, so it can grow very large.

The ARIES paper notes a related subtlety for hot pages: the buffer manager must write even frequently modified pages reasonably often to limit redo work, and can write them from a copy so updates are not blocked during the I/O.

**Animation: Log that one long-lived pin forces you to keep**
1. Simplified model with an illustrative rate of 10 MB/s: a transaction left open for an hour pins 36 GB of log, whatever the checkpoint frequency.
2. At 50 MB/s the same hour pins 180 GB. Checkpoints cannot release it; only ending the transaction, or a design like ADR below, can.

Restart time can be hidden as well as shortened. The ARIES paper (section 6.4) describes how to admit new transactions before the losers are rolled back: first repeat history and **reacquire, from their log records, the locks** for the uncommitted updates of the loser and in-doubt transactions, then start new transactions while the rollbacks run in parallel, releasing each loser's locks as its rollback completes. For that, RedoLSN must move back far enough that redo sees every loser record; for a loser that was already rolling back, only records up to its last CLR's UndoNextLSN need locks.

SQL Server does exactly this. Its recovery paper says redo processes the log from the beginning of the oldest active transaction to reacquire locks, so the database is available at the end of redo and a query blocks only if it touches data of a transaction still pending undo.

**In-doubt transactions** need one more state. In two-phase commit a participant first writes a **prepare** record, promising the coordinator it can commit, then waits for the decision. If it crashes in between, the transaction is neither a winner nor a loser: ARIES analysis gives it state P, the undo pass leaves it alone, and restart reacquires its locks until the coordinator decides (paper, Figs. 9 and 10). The paper suggests storing the update locks of long in-doubt transactions in the checkpoint record so they can be reacquired without reading their prepare records.

Real engines match. PostgreSQL's twophase.c reloads each prepared transaction's state at the end of recovery ("reacquire locks, etc"), and its PREPARE TRANSACTION docs warn that a prepared transaction keeps holding its locks. InnoDB's trx0roll.cc rolls back all non-PREPARED recovered transactions and leaves those in the XA PREPARED state (XA is the X/Open standard interface for two-phase commit, which MySQL supports) to the server.

**Animation: When new transactions may start (schematic)**
1. Schematic, not measured: lengths only show order. Textbook restart runs analysis, redo and undo, and admits new work only at the end. A long loser makes the undo block long.
2. Redo starts at the oldest loser and reacquires its locks, so it runs longer, but the database opens right after it while undo finishes in the background (ARIES section 6.4, SQL Server without ADR).
3. Instant restart (Graefe): open right after analysis and lock reacquisition. A page a new transaction needs is repaired on demand from its log records; a lock conflict with a loser rolls back that loser first.
4. ADR: redo starts at about the last checkpoint and undo is a constant-time marking step, so the open point no longer depends on the longest transaction. Row versions are reverted later in the background.

Goetz Graefe's **instant restart** (SIGMOD Record, 2015) goes furthest. New transactions are admitted immediately after log analysis, once locks for loser transactions have been reacquired. An access to a page that may be out of date triggers **single-page repair**, which replays just that page's log records, found through a per-page chain of log records; a lock conflict with a loser triggers rollback of that one transaction. The traditional redo and undo still run, as background work. This builds on the property from lesson 6: redo of different pages is independent, so it can be done page by page, in any order between pages.

SQL Server's **Accelerated Database Recovery** (ADR, described as Constant Time Recovery in Antonopoulos et al., VLDB 2019) attacks undo itself. Every row modification is versioned: the row is updated in place and its previous version is kept in a **persistent version store (PVS)** inside the database, either as a small diff in the row itself (in-row) or in an internal table (off-row). Each version carries the ID of the transaction that made it.

Aborting is then just bookkeeping: the transaction's ID goes into a hash table called the **Aborted Transaction Map** and an ABORT record is logged. Readers that meet a version made by an aborted transaction skip back along the version chain to the committed one. A background **logical revert** later copies committed versions back into the rows in short system transactions, and a FORGET record removes the transaction from the map.

Not everything can be versioned, so ADR sorts operations into three groups:

- **Row changes** (insert, update, delete): versioned, undone by marking the transaction aborted.
- **System operations** such as allocation and page splits: short system transactions that commit at once (lesson 5).
- **Logical and other non-versioned operations**, such as lock acquisitions and cache invalidations: logged as usual and also appended to the **SLog**, a small in-memory secondary log stream that is written into the transaction log at each checkpoint and trimmed as transactions end.

At restart, analysis rebuilds the Aborted Transaction Map and the SLog. Redo replays only SLog records from the oldest uncommitted transaction up to min(checkpoint begin, oldest dirty page), then does ordinary physical redo from there. Undo processes the SLog and marks every loser aborted, which takes constant time.

**Animation: The moving parts of Accelerated Database Recovery**
1. An update changes the row in place and pushes its old version into the PVS. Both are logged, so redo recovers versions along with data.
2. A non-versioned operation, for example a lock acquisition that recovery must redo, also goes into the SLog. Checkpoints serialize the SLog into the log, so restart can rebuild it.
3. Abort or crash: the transaction ID is added to the Aborted Transaction Map. Queries ignore its versions at once and read the committed version from the PVS. No log is walked backward.
4. Later the background cleaner logically reverts each affected row to its committed version and drops the transaction from the map with a FORGET record.

Because user transactions no longer need old log for undo, ADR can truncate the log up to the minimum of the last checkpoint's begin LSN, the oldest dirty page LSN and the begin LSN of the oldest active **system** transaction, which is always short (paper, section 3.6). The paper reports recovery under 3 minutes for 99.999% of recovery cases in Azure SQL Database production, against an earlier case where a crash during a load of hundreds of millions of rows in one transaction took 12 hours to recover.

The costs are real: versions are logged, so log volume can rise; in-row versions can cause more page splits; the PVS takes space and needs its cleaner. Microsoft's documentation describes the overhead for most workloads as ranging from not detectable to minor, and notes that replication and change data capture disable the aggressive truncation.

> **key:** The log can be cut at the **minimum** of the checkpoint begin, the oldest dirty page and the oldest transaction that might still be undone from the log. In ARIES that last term is every user transaction, so one long transaction pins the log and stretches restart. ADR moves row undo into versions, leaving only short system transactions in that term.

**Quiz:** The last complete checkpoint began at LSN 5,000, the smallest recLSN in the DPT is 4,200, and the oldest active transaction wrote its first record at 1,300. Below which LSN can the log be deleted, as far as crash recovery is concerned?
A. 5,000
B. 4,200
C. 1,300
D. None of it, until the next checkpoint completes

*Answer:* C. 1,300. TruncLSN is the minimum of the three: 1,300. Redo would only need 4,200 onward, but undo of the old transaction may need its records back to 1,300, so a long transaction pins the log even when checkpoints are frequent.

**Quiz:** With ADR enabled, a transaction that has inserted 100 million rows is active when the server crashes. Why does the undo phase finish almost instantly?
A. Its row changes were never written to the log
B. Redo skips its records, so there is nothing to undo
C. Its data pages were forced to disk at every insert
D. Undo only marks it aborted and undoes its few SLog operations; readers use older committed versions and a background process reverts rows later

*Answer:* D. Undo only marks it aborted and undoes its few SLog operations; readers use older committed versions and a background process reverts rows later. ADR still logs everything and still repeats history from the checkpoint. What changes is undo: row changes are versioned, so marking the transaction aborted in the Aborted Transaction Map hides them at once, and only the small set of non-versioned SLog operations is undone.

**Quiz:** At restart, analysis finds transaction T9 with a PREPARE record from two-phase commit and no COMMIT or ABORT. What should recovery do with T9?
A. Redo its changes, leave it out of undo, reacquire its locks and wait for the coordinator's decision
B. Undo it like any loser, since it never committed
C. Treat it as committed, since it promised to commit
D. Release its locks and let it be decided when the next checkpoint runs

*Answer:* A. Redo its changes, leave it out of undo, reacquire its locks and wait for the coordinator's decision. A prepared transaction is in doubt: only the coordinator knows the outcome. Undoing it would break a commit the coordinator may already have announced; committing it could break an abort. So it keeps its locks (ARIES state P; PostgreSQL and InnoDB both keep prepared transactions across restart) until the decision arrives.

## Lesson 9: ARIES in real engines: PostgreSQL, InnoDB and SQL Server

Real engines keep the core of ARIES: the WAL rule, an LSN on every page and redo decided by comparing them. Where they differ is where **before-images** live, the old values that undo needs, and that decides what their undo pass looks like.

Start with the most striking case. PostgreSQL's restart, as its WAL docs describe it, is roll-forward recovery: any changes that have not been applied to the data pages are redone from the WAL. From the checkpoint's redo point (covered in the fsync, write-ahead logs and group commit course) it replays to the end of the log, skipping a record when the page LSN shows it is already applied, then takes an end-of-recovery checkpoint and accepts connections. Nothing is rolled back.

How can that be correct, when steal put uncommitted data on disk? Recall from the fsync, write-ahead logs and group commit course that every PostgreSQL row version records the transaction that wrote it. PostgreSQL never overwrites a row's data in place: an UPDATE writes a new tuple version stamped with its transaction ID (xmin) and marks the old version's xmax, and readers decide visibility from each transaction's status in **pg_xact**.

A transaction that was running at the crash simply never gets marked committed. PostgreSQL's visibility code (heapam_visibility.c) treats a transaction that is neither in progress nor committed as aborted, "through process of elimination", with the comment *it must have aborted or crashed*. The transam README draws the conclusion for the log: there is never any need to flush an abort record, *since the presumption after a crash would be that the transaction aborted anyway*. The dead versions stay on their pages until VACUUM removes them.

**Animation: A crashed UPDATE in PostgreSQL, from a real run**
1. Table acct holds one committed row, id 1 with bal 100, written by transaction 738. Values come from the PostgreSQL 17 run shown below.
2. Transaction 739 runs UPDATE acct SET bal = 40 and stays open. PostgreSQL adds a new version at lp 2 and sets xmax 739 on the old one. A CHECKPOINT then writes the page: uncommitted data is on disk.
3. kill -9 on the postmaster. At restart the log says redo starts at 0/159D3C0 and redo done at 0/159E5C0, then an end-of-recovery checkpoint and ready to accept connections. There is no undo step.
4. After restart both versions are still on the page, but pg_xact_status(739) is aborted: never committed and no longer running. SELECT returns bal 100. VACUUM will later remove lp 2.

```
$ psql -c "create extension pageinspect; create table acct(id int primary key, bal int); insert into acct values (1,100);"
$ psql -At -c "select xmin, * from acct"
738|1|100
$ psql -At -c "begin; update acct set bal = 40 where id = 1; select 'xid', txid_current(); select pg_sleep(30);" &
$ psql -c "checkpoint;"
$ psql -At -c "select lp, t_xmin, t_xmax, t_ctid from heap_page_items(get_raw_page('acct', 0));"
1|738|739|(0,2)
2|739|0|(0,2)
$ kill -9 $(head -1 data/postmaster.pid); pg_ctl -D data start
LOG:  database system was not properly shut down; automatic recovery in progress
LOG:  redo starts at 0/159D3C0
LOG:  redo done at 0/159E5C0 ...
LOG:  checkpoint starting: end-of-recovery immediate wait
LOG:  database system is ready to accept connections
$ psql -At -c "select pg_xact_status('739'), pg_xact_status('738');"
aborted|committed
$ psql -At -c "select * from acct;"
1|100
$ psql -At -c "select lp, t_xmin, t_xmax, t_ctid from heap_page_items(get_raw_page('acct', 0));"
1|738|739|(0,2)
2|739|0|(0,2)
```
*Run on a throwaway PostgreSQL 17 cluster in a scratch directory (initdb, then pg_ctl start on port 55439). Output is real; the server log lines are trimmed to the message text.*

**InnoDB** (MySQL) is closer to textbook ARIES, and so is Oracle, which keeps before-images in undo segments and, after roll-forward, rolls back dead transactions while new work runs, in parallel when that is cheaper (fast-start parallel rollback). Its redo log encodes changes to table data and is replayed during initialization, before connections are accepted, starting at the latest checkpoint LSN. Old values go to **undo logs**: an undo log is the collection of undo records of one read-write transaction, and each record says how to undo the latest change to a clustered index record. They live in undo log segments inside rollback segments in **undo tablespaces**.

Undo pages are ordinary pages whose changes are themselves redo-logged (InnoDB's trx0undo.cc parses redo log entries for undo pages; the manual's one exception is undo for temporary tables, which is not redo-logged because crash recovery never needs it). So after redo, the undo logs of every incomplete transaction are back, ready to use.

The rest follows the early-availability recipe from lesson 8. The manual says that after redo InnoDB accepts connections as early as possible and rolls back incomplete transactions in a **background thread**, in parallel with new connections, which may hit lock conflicts with the recovered transactions until it finishes. The rollback cannot be cancelled and, depending on load, can take three or four times as long as the transaction was active before the crash. XA PREPARED transactions are not rolled back.

The same undo records also serve **multi-version concurrency control (MVCC)**, which lets a reader see an older version of a row instead of waiting: InnoDB uses them to build earlier row versions for consistent reads. Insert undo can be discarded at commit, update undo only once no snapshot can need it, and then **purge** removes delete-marked rows; the later MVCC and isolation levels course covers that side.

**SQL Server** without ADR is the closest to the paper: analysis, redo starting at the oldest active transaction so that locks are reacquired, the database opening at the end of redo, and undo with CLRs. With ADR (lesson 8) redo starts roughly at the checkpoint and undo becomes a constant-time marking step plus the SLog.

**Animation: Where each engine keeps the before-images undo needs**
1. PostgreSQL: old versions stay in the heap. Restart replays WAL from the redo point and undoes nothing; crashed transactions are invisible via pg_xact. Bound: WAL since the checkpoint. Cost moved to VACUUM.
2. InnoDB: before-images in redo-protected undo logs. Restart replays redo, opens, then rolls back incomplete transactions in the background. Bound before opening: redo since the checkpoint.
3. SQL Server: classic ARIES keeps undo information in the log, so undo time follows the longest loser. ADR keeps row versions in the PVS instead and makes undo constant time.

Side by side:

- **Redone at restart**: all three replay a page-oriented log, skipping records the page LSN shows are present.
- **Undone at restart**: PostgreSQL nothing; InnoDB incomplete transactions from undo logs, in the background; SQL Server losers with CLRs, or with ADR only SLog operations.
- **Before-images**: PostgreSQL in the table itself; InnoDB in undo tablespaces; SQL Server in the log, or the PVS with ADR.
- **What bounds time to open**: PostgreSQL and InnoDB the log since the last checkpoint; SQL Server without ADR the oldest active transaction, with ADR roughly the last checkpoint.
- **Tool to look at the log**: PostgreSQL pg_waldump prints WAL records; InnoDB shows its current and checkpoint LSNs in SHOW ENGINE INNODB STATUS; SQL Server lists its log's virtual log files in sys.dm_db_log_info.

> **warn:** "No undo pass" does not mean undo is free. PostgreSQL pays during normal operation instead: every update writes a whole new tuple version, and VACUUM must later remove dead versions, those of crashed transactions included. Torn pages still need full-page writes, as the fsync, write-ahead logs and group commit course explains.

**Quiz:** PostgreSQL crashed while a transaction that had updated a million rows was running, and some of those pages had already been written to disk. After restart, why do queries not see those updates?
A. Redo skips the records of transactions that have no commit record
B. A hidden undo pass rolls them back before connections are accepted
C. Full-page writes restore the page images from before the transaction
D. The new versions are still there, but their transaction was never marked committed in pg_xact, so visibility checks treat it as aborted

*Answer:* D. The new versions are still there, but their transaction was never marked committed in pg_xact, so visibility checks treat it as aborted. PostgreSQL redoes everything in the WAL, loser changes included, and has no undo pass. Visibility does the rest: a transaction neither running nor committed must have aborted or crashed, so its versions are invisible until VACUUM removes them.

**Quiz:** Right after a crash, InnoDB is accepting connections again, but a large transaction from before the crash is still being rolled back. A new query blocks. What is the most likely reason?
A. Redo is still running in the background
B. The query touches rows locked by the recovered transaction, whose rollback runs in a background thread in parallel with new connections
C. InnoDB blocks all reads until purge has finished
D. The undo tablespace stays offline until the rollback ends

*Answer:* B. The query touches rows locked by the recovered transaction, whose rollback runs in a background thread in parallel with new connections. Redo finishes before InnoDB accepts connections. Rollback of incomplete transactions then runs in the background, and the manual warns that new connections may hit locking conflicts with recovered transactions until it completes.

## Lesson 10: Lab: build a mini ARIES and crash it everywhere

ARIES is the kind of algorithm you only trust after implementing it and watching a crash-anywhere test pass, then fail when you break it. This lab builds one in about 100 lines of Python (standard library only) plus a 60-line test harness.

The model is deliberately small. A page is a dict of integer counters plus a pageLSN. Every update is *add d to key k on page p*: physiological and, on purpose, not idempotent (lesson 3). An LSN is simply a record's position in the log. A dict stands in for the disk, the buffer pool steals a random page after 30% of updates (always obeying the WAL rule), and the log is flushed at random moments. Simplified: one thread, so the fuzzy checkpoint has nothing between BEGIN and END.

```
import copy, random
from collections import Counter

class Crash(Exception): pass

class Log:                       # LSN = position in the log, starting at 1
    def __init__(s, recs=()): s.recs = list(recs); s.flushed = len(s.recs)
    def append(s, **r):
        r['lsn'] = len(s.recs) + 1; s.recs.append(r); return r['lsn']
    def flush(s, upto=None): s.flushed = max(s.flushed, upto or len(s.recs))
    def stable(s): return copy.deepcopy(s.recs[:s.flushed])

class DB:
    def __init__(s, disk, log, master=0, fuel=None, rng=None):
        s.disk, s.log, s.master = disk, log, master
        s.pool, s.att, s.dpt = {}, {}, {}
        s.fuel, s.rng, s.ticks, s.steal = fuel, rng, 0, 0.3
    def tick(s):                 # a crash can strike after any step
        s.ticks += 1
        if s.fuel is not None and s.ticks > s.fuel:
            c = Crash(); c.db = s; raise c
    def page(s, p):
        if p not in s.pool:
            s.pool[p] = copy.deepcopy(s.disk.get(p, {'lsn': 0, 'v': {}}))
        return s.pool[p]
```
*mini_aries.py, part 1: the log and the engine state. tick() is the crash point: the harness can make any step raise Crash. page() caches a disk page in the pool.*

```
    def write(s, p):             # steal any page, but obey the WAL rule
        s.log.flush(s.pool[p]['lsn']); s.tick()
        s.disk[p] = copy.deepcopy(s.pool[p]); s.dpt.pop(p, None)
    def logrec(s, t, **r):
        e = s.att.setdefault(t, {'last': 0, 'st': 'U'})
        lsn = s.log.append(txn=t, prev=e['last'], **r); e['last'] = lsn
        if s.rng and s.rng.random() < 0.2: s.log.flush()
        s.tick(); return lsn
    def apply(s, p, k, d, lsn):
        pg = s.page(p); pg['v'][k] = pg['v'].get(k, 0) + d; pg['lsn'] = lsn
        s.dpt.setdefault(p, lsn)
        if s.rng and s.rng.random() < s.steal: s.write(s.rng.choice(sorted(s.pool)))
    def update(s, t, p, k, d):
        s.apply(p, k, d, s.logrec(t, type='upd', page=p, key=k, d=d))
    def undo_one(s, t, r):       # compensate update r with a redo-only CLR
        c = s.logrec(t, type='clr', page=r['page'], key=r['key'], d=-r['d'],
                     unext=r['prev'], comp=r['lsn'])
        s.apply(r['page'], r['key'], -r['d'], c)
    def rollback(s, t, save=0):  # save=0: total abort; else back to SaveLSN
        if save == 0: s.logrec(t, type='abort')
        nxt = s.att[t]['last']
        while nxt > save:
            r = s.log.recs[nxt - 1]
            if r['type'] == 'upd': s.undo_one(t, r); nxt = r['prev']
            elif r['type'] == 'clr': nxt = r['unext']
            else: nxt = r['prev']
        if save == 0: s.end(t)
```
*Part 2: stealing a page under the WAL rule, logging, updates, CLRs and rollback, total or to a SaveLSN (lesson 5).*

Rollback is lesson 4 and lesson 5 in code: follow PrevLSN, compensate each update with a CLR whose UndoNextLSN is that update's PrevLSN, and jump through CLRs. Commit forces the log before anything else. crash_state returns exactly what survives a crash: the disk pages, the flushed prefix of the log and the master record.

```
    def commit(s, t):
        s.logrec(t, type='commit'); s.log.flush(); s.tick(); s.end(t)
    def end(s, t): s.logrec(t, type='end'); del s.att[t]
    def checkpoint(s):           # fuzzy: copies of the tables, no page flush
        b = s.log.append(type='begck'); s.tick()
        s.log.append(type='endck', att=copy.deepcopy(s.att), dpt=dict(s.dpt))
        s.log.flush(); s.tick(); s.master = b
    def crash_state(s):          # what survives: disk pages, stable log, master
        return copy.deepcopy(s.disk), s.log.stable(), s.master

def restart(disk, stable, master, fuel=None, rng=None,
            repeat_history=True, check_pagelsn=True, stats=None):
    db = DB(disk, Log(stable), master, fuel, rng); recs = db.log.recs
    st = stats if stats is not None else Counter()
    att, dpt = {}, {}                                    # 1. analysis
    for r in recs[max(master, 1) - 1:]:
        ty = r['type']
        st['analysis'] += 1
        if ty == 'endck':
            for t, e in r['att'].items(): att.setdefault(t, dict(e))
            for p, l in r['dpt'].items(): dpt[p] = l
        elif ty != 'begck':
            e = att.setdefault(r['txn'], {'last': 0, 'st': 'U'})
            e['last'] = r['lsn']
            if ty == 'commit': e['st'] = 'C'
            if ty == 'end': del att[r['txn']]
            if ty in ('upd', 'clr'): dpt.setdefault(r['page'], r['lsn'])
```
*Part 3: commit, a fuzzy checkpoint that copies the ATT and DPT but flushes no pages, what survives a crash, and the analysis pass of lesson 6. The two flags switch on the bugs used later.*

```
    db.att = att
    redo_lsn = min(dpt.values(), default=len(recs) + 1)  # 2. redo
    for r in recs[redo_lsn - 1:]:
        st['scanned'] += 1
        if r['type'] not in ('upd', 'clr'): continue
        p = r['page']
        if p not in dpt or r['lsn'] < dpt[p]: continue
        if not repeat_history and att.get(r['txn'], {}).get('st') == 'U':
            continue                                     # selective redo (bug)
        if check_pagelsn and db.page(p)['lsn'] >= r['lsn']: continue
        db.apply(p, r['key'], r['d'], r['lsn'])
        st['redone'] += 1
    for t in [t for t, e in att.items() if e['st'] == 'C']: db.end(t)
    nxt = {t: e['last'] for t, e in att.items() if e['st'] == 'U'}
    for t in [t for t, l in nxt.items() if l == 0]: db.end(t); del nxt[t]
    while nxt:                                           # 3. undo
        t = max(nxt, key=nxt.get); r = recs[nxt[t] - 1]
        if r['type'] == 'upd':
            if repeat_history or db.page(r['page'])['lsn'] >= r['lsn']:  # 2nd bug
                db.undo_one(t, r); st['clrs'] += 1
            nxt[t] = r['prev']
        elif r['type'] == 'clr': nxt[t] = r['unext']
        else: nxt[t] = r['prev']
        if nxt[t] == 0: db.end(t); del nxt[t]
    db.log.flush(); db.checkpoint()
    return db
```
*Part 4: redo with the three skip tests, then TXN-END for winners, then one backward undo sweep across all losers, largest LSN first.*

The harness generates a random workload of 40 operations over up to 8 transactions, 3 pages and 2 keys, with updates, savepoints, rollbacks to them, commits, aborts and checkpoints. It runs the workload once to count its steps, then once more for every possible crash point: after each log append, after each commit or checkpoint flush, and just before each page write (after its log flush).

Each crashed state is recovered, and recovery is itself crashed at a random step, up to twice in a row, before a final clean recovery. Two checks follow. The final contents must equal the sum of the updates of the transactions whose COMMIT reached disk, minus those rolled back to savepoints (adds commute, so order does not matter). And no update may have more than one CLR in the final log.

```
import random, sys
from collections import Counter
from mini_aries import DB, Log, Crash, restart

def workload(seed, n=40):        # random interleaving of up to 8 transactions
    rng = random.Random(seed); ops, live, nt = [], [], 1
    for _ in range(n):
        x = rng.random()
        if not live or (x < 0.55 and rng.random() < 0.3 and nt < 9):
            live.append(nt); nt += 1
        t = rng.choice(live)
        if x < 0.55: ops.append(('upd', t, rng.randrange(3), rng.randrange(2), rng.randint(1, 9)))
        elif x < 0.65: ops.append(('save', t))
        elif x < 0.72: ops.append(('rollto', t))
        elif x < 0.92: ops.append(('commit' if x < 0.85 else 'abort', t)); live.remove(t)
        else: ops.append(('ckpt',))
    return ops
```
*harness.py, part 1: a random workload.*

```
def run(ops, fuel, seed):        # run until the crash; return what survives
    db = DB({}, Log(), fuel=fuel, rng=random.Random(seed)); sp, eff = {}, {}
    try:
        for op, *a in ops:
            t = a[0] if a else None
            if op == 'upd':
                db.update(*a); eff.setdefault(t, []).append((db.att[t]['last'], *a[1:]))
            elif t not in db.att and op != 'ckpt': continue
            elif op == 'save': sp[t] = db.att[t]['last']
            elif op == 'rollto' and t in sp:
                db.rollback(t, sp[t]); eff[t] = [e for e in eff[t] if e[0] <= sp[t]]
            elif op == 'commit': db.commit(t)
            elif op == 'abort': db.rollback(t)
            elif op == 'ckpt': db.checkpoint()
    except Crash: pass
    disk, log, master = db.crash_state(); want = Counter()
    for t in {r['txn'] for r in log if r['type'] == 'commit'}:   # durable winners
        for _, p, k, d in eff.get(t, []): want[(p, k)] += d
    return (disk, log, master), +want, db.ticks
```
*Part 2: run until the crash, and compute what the committed transactions should have left behind.*

```
def state(db):                   # logical contents: pool copy if cached, else disk
    got = Counter()
    for p in set(db.disk) | set(db.pool):
        for k, v in db.pool.get(p, db.disk.get(p))['v'].items(): got[(p, k)] += v
    return +got

def recover(crashed, rng, depth, **kw):   # recovery may crash too, recursively
    try: return restart(*crashed, fuel=rng.randrange(60) if depth else None, rng=rng, **kw)
    except Crash as c: return recover(c.db.crash_state(), rng, depth - 1, **kw)

def check(seed, **kw):
    ops = workload(seed); bad = 0; steps = run(ops, None, seed)[2]
    for fuel in range(steps + 1):          # crash after every single step
        crashed, want, _ = run(ops, fuel, seed)
        db = recover(crashed, random.Random(seed * 1000 + fuel), 2, **kw)
        clrs = Counter(r['comp'] for r in db.log.recs if r['type'] == 'clr')
        bad += state(db) != want or max(clrs.values(), default=0) > 1
    return steps + 1, bad

if __name__ == '__main__':
    mode = sys.argv[1] if len(sys.argv) > 1 else 'aries'
    kw = {'aries': {}, 'selective': {'repeat_history': False},
          'no-pagelsn': {'check_pagelsn': False}}[mode]
    runs, bad = map(sum, zip(*(check(s, **kw) for s in range(50))))
    print(f'{mode}: {runs} crash-and-recover runs, {bad} wrong final states')
```
*Part 3: recover (possibly crashing again), check, and repeat over 50 seeds.*

**Predict:** Over 50 workloads the harness makes 2,998 crash-and-recover runs. How many end wrong with ARIES as written? With selective redo of committed work only (undo then trusts pageLSN, as in lesson 7's example)? With the pageLSN test deleted?

*Answer:* **0, 502 and 2,014** (output below). ARIES survives every crash point, including 584 recoveries that were themselves interrupted. When recovery runs uninterrupted, the smallest failing logs the harness found for the two bugs are only 7 and 1 records long. (Once recovery itself is crashed, selective redo can fail on a 1-record log too.)

```
$ python3 harness.py aries
aries: 2998 crash-and-recover runs, 0 wrong final states
$ python3 harness.py selective
selective: 2998 crash-and-recover runs, 502 wrong final states
$ python3 harness.py no-pagelsn
no-pagelsn: 2998 crash-and-recover runs, 2014 wrong final states
```
*Real output. Each command takes well under a second.*

**Animation: Wrong final states out of 2,998 crash-and-recover runs**
1. Repeating history plus the pageLSN test: zero wrong states. Either change breaks recovery in a sizable share of the crash points.

**Animation: Smallest failing log for selective redo, found by the harness**
1. The crash leaves these 7 records. P1 never reached disk (value 0, pageLSN 0); only P2 did, holding loser T3's +7 at pageLSN 6. Winners T1 and T2 added 8 and 1 to P1, so the right answer for P1 is 9.
2. Selective redo skips loser T3's records 4 and 6 and redoes only the winners' records 1 and 5: P1 becomes 8 + 1 = 9 with pageLSN 5.
3. After TXN-END 8 for winner T2, undo of T3 removes its +7 from P2 (CLR 9), then reaches record 4. P1's pageLSN 5 is at least 4, so the page claims to hold that add; undo subtracts 8 (CLR 10): P1 = 1. Wrong.
4. ARIES redoes 1, 4 and 5 (P1 = 17), then undoes 6 and 4 (P1 = 9, pageLSN 10 from CLR 10). This is the counter example from lesson 7, rediscovered by brute force.

The smallest failure without the pageLSN test is a single record: a loser's *add 8* that was stolen to disk. Redo applies it again (16), undo subtracts it once (8), and the page should hold nothing at all. That is lesson 3's warning about non-idempotent records, made concrete.

One last experiment reproduces the tuning tradeoff from lesson 7. A longer workload of 1,500 to 2,500 operations over 8 pages crashes at a random point, with a checkpoint every K operations; the script averages restart work over 20 seeds.

```
import random
from collections import Counter
from mini_aries import DB, Log, restart

for steal in (0.3, 0.02):
    print(f'steal={steal}  interval ckpts analysis redo_scan redone')
    for K in (25, 50, 100, 200, 400, 0):
        tot = Counter()
        for seed in range(20):
            rng = random.Random(seed); live, n = [], 1
            db = DB({}, Log(), rng=random.Random(seed + 99)); db.steal = steal
            for i in range(1, rng.randint(1500, 2500) + 1):   # crash point
                if not live or rng.random() < 0.05: live.append(n); n += 1
                t = rng.choice(live)
                if rng.random() < 0.08: db.commit(t); live.remove(t)
                else: db.update(t, rng.randrange(8), 0, 1)
                if K and i % K == 0: db.checkpoint()
            disk, log, master = db.crash_state()
            restart(disk, log, master, stats=tot)
            tot['ckpts'] += sum(r['type'] == 'begck' for r in log)
        a = {k: v / 20 for k, v in tot.items()}
        print(f"{K or 'none':>19} {a['ckpts']:6.1f} {a['analysis']:8.1f}"
              f" {a['scanned']:9.1f} {a['redone']:6.1f}")
```
*exp_ckpt.py: checkpoint every K operations, crash, restart with statistics. steal is the chance that an update is followed by a page write.*

```
steal=0.3  interval ckpts analysis redo_scan redone
                 25   78.8     14.1      84.7   23.2
                 50   39.0     31.6      99.0   23.2
                100   19.2     61.2     130.8   23.2
                200    9.3    119.9     206.1   23.2
                400    4.5    195.2     276.6   23.2
               none    0.0   2137.6    2137.4   23.2
steal=0.02  interval ckpts analysis redo_scan redone
                 25   78.8     13.1    1078.8  349.8
                 50   39.0     30.6    1048.1  349.7
                100   19.2     60.1    1067.6  349.7
                200    9.3    118.8    1071.0  349.7
                400    4.5    194.2    1179.8  349.7
               none    0.0   2136.4    2136.3  349.7
```
*Real output. Columns are averages over 20 seeds, in log records, for steal 0.3 (pages written often) and 0.02 (pages rarely written).*

**Animation: Restart work against checkpoint interval (mini ARIES)**
1. Checkpoints written before the crash, each a BEGCK and an ENDCK record. Frequent checkpoints cost more log at runtime.
2. Records scanned by analysis: about half the interval, since the crash lands at a random point after the last checkpoint. With no checkpoint at all it reads the whole log, about 2,137 records.
3. Records scanned by redo with frequent page writes: rare checkpoints leave an old, conservative DPT in the checkpoint, so redo starts earlier. Records actually redone stay at 23.2 throughout.
4. With rare page writes, redo scans about 1,050 to 1,180 records whatever the interval: the oldest dirty page, not the checkpoint, decides where redo starts. Checkpoints cannot replace background flushing.

> **key:** Three lines carry all the safety: redo **every** logged change (repeat history), redo a change **only if** pageLSN is older, and log each undo as a CLR whose UndoNextLSN skips what is done. Remove any one and a brute-force crash test finds a wrong answer within seconds.

**Quiz:** You change the undo pass so that, on meeting a CLR, it continues from the CLR's PrevLSN instead of its UndoNextLSN. Which harness check fails first, and why?
A. None: PrevLSN and UndoNextLSN always hold the same value
B. Analysis fails, because CLRs no longer update lastLSN
C. The at-most-one-CLR check: PrevLSN leads back into updates that were already compensated, so they are undone and compensated again
D. The redo check, because redo starts reading CLRs

*Answer:* C. The at-most-one-CLR check: PrevLSN leads back into updates that were already compensated, so they are undone and compensated again. A CLR's PrevLSN is just the transaction's previous record (the ABORT, the previous CLR, or the update it compensated). Following it after a crash during rollback leads back into updates that were already compensated, undoing them a second time, writing a second CLR for each and, for an add, subtracting twice. UndoNextLSN exists precisely to jump past finished work.

## Sources

- [Mohan et al., ARIES: A Transaction Recovery Method (ACM TODS 1992)](https://cs.stanford.edu/people/chrismre/cs345/rl/aries.pdf)
- [CMU 15-445 Fall 2024, Lecture 20 notes: Database Logging](https://15445.courses.cs.cmu.edu/fall2024/notes/20-logging.pdf)
- [CMU 15-445 Fall 2024, Lecture 21 notes: Database Crash Recovery](https://15445.courses.cs.cmu.edu/fall2024/notes/21-recovery.pdf)
- [Microsoft Learn: Accelerated database recovery concepts](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-concepts)
- [PostgreSQL docs: Write-Ahead Logging (WAL)](https://www.postgresql.org/docs/current/wal-intro.html)
- [PostgreSQL docs: WAL configuration (full_page_writes)](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [Antonopoulos et al., Constant Time Recovery in Azure SQL Database (PVLDB 12(12), 2019)](https://www.vldb.org/pvldb/vol12/p2143-antonopoulos.pdf)
- [Graefe, Instant recovery for data center savings (SIGMOD Record 44(2), 2015)](https://sigmodrecord.org/publications/sigmodRecord/1506/pdfs/07_vision_Graefe.pdf)
- [PostgreSQL docs: SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html)
- [PostgreSQL docs: PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)
- [PostgreSQL source: src/backend/access/transam/README](https://github.com/postgres/postgres/blob/master/src/backend/access/transam/README)
- [PostgreSQL source: heapam_visibility.c](https://github.com/postgres/postgres/blob/master/src/backend/access/heap/heapam_visibility.c)
- [PostgreSQL source: twophase.c](https://github.com/postgres/postgres/blob/master/src/backend/access/transam/twophase.c)
- [MySQL 8.4 manual: InnoDB undo logs](https://dev.mysql.com/doc/refman/8.4/en/innodb-undo-logs.html)
- [MySQL 8.4 manual: InnoDB redo log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html)
- [MySQL 8.4 manual: InnoDB recovery](https://dev.mysql.com/doc/refman/8.4/en/innodb-recovery.html)
- [MySQL 8.4 manual: InnoDB multi-versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html)
- [MySQL source: storage/innobase/trx/trx0roll.cc](https://github.com/mysql/mysql-server/blob/trunk/storage/innobase/trx/trx0roll.cc)
- [MySQL source: storage/innobase/trx/trx0undo.cc](https://github.com/mysql/mysql-server/blob/trunk/storage/innobase/trx/trx0undo.cc)
