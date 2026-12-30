# Distributed transactions: 2PC, Percolator and Spanner

How a sharded database commits atomically across machines: two-phase commit and its blocking problem, presumed abort, Paxos Commit, Percolator's lock columns, Spanner's 2PC over Paxos, parallel commits and sagas.

Storage, I/O and distributed · Advanced · 14 lessons · about 170 minutes · https://devdump.katkode.com/courses/distributed-transactions

Why it matters: Atomic commits across shards are what make a sharded database behave like one database.

Prerequisites: [MVCC and transaction isolation levels](https://devdump.katkode.com/courses/mvcc-isolation-levels.md), [Raft and Paxos consensus](https://devdump.katkode.com/courses/raft-paxos-consensus.md)

## What you will learn

- Explain why atomic commit needs every participant's vote while replication needs only a majority
- Trace two-phase commit's messages and forced log writes, and compute its latency and lock hold time
- Explain when 2PC blocks and how Paxos Commit and 2PC over replicated groups remove the block
- Step through Percolator's prewrite, primary-lock commit and lazy roll-forward or roll-back
- Compute a Spanner commit timestamp from prepare timestamps and TrueTime, and a replica's safe time
- Choose between distributed transactions, one-phase or parallel commits, XA and sagas for a workload

## Lesson 1: One transfer, two shards: why commit gets hard

Ana's account lives on shard A with a balance of 100. Ben's account lives on shard B with 50. Ana sends Ben 30. On one machine this is easy: both updates go into one transaction, and the transaction commits when its commit record reaches the write-ahead log (the *fsync, write-ahead logs and group commit* course showed how). One durable log record decides everything.

With two shards there are two logs on two machines, and no single record can be written to both at once. Something has to decide, for both machines, whether the transfer happened.

**Animation: The naive way: commit on each shard in turn**
1. Before the transfer the two shards hold 100 + 50 = 150 in total. The application server talks to each shard's database separately.
2. The application debits Ana on shard A and shard A commits locally: Ana now has 70. Shard B has not heard anything yet.
3. The application crashes before it reaches shard B. Ana has 70, Ben still has 50: the total is now 120 and 30 has vanished.
4. Reversing the order does not help. If shard B credits Ben first (80) and shard A then refuses the debit, say because Ana's account was frozen, the total becomes 180.

**Predict:** The application restarts after the crash in scene 3. Could it simply send the credit to shard B again and be done?

*Answer:* Only if it remembers that it owed shard B a credit, which means the application itself must have written its intention durably before starting: it has quietly become a coordinator with a log.

Even then, shard B might refuse (the account was closed). Shard A's debit is already committed and other transactions may have read Ana's new balance and acted on it, so it cannot be silently undone. The fix is to make sure **no shard commits until every shard is able to commit**. That is the job of an atomic commit protocol.

Some vocabulary used for the rest of the course. A **distributed transaction** reads and writes data held by more than one server. Each server that holds part of it is a **participant** (Jim Gray and Leslie Lamport call it a *resource manager*, RM). One process, the **coordinator** (or *transaction manager*, TM), drives the decision.

Gray and Lamport's paper *Consensus on Transaction Commit* states what a correct protocol must guarantee:

- **Stability:** once a participant has committed or aborted, it never changes its mind.
- **Consistency:** it is impossible for one participant to commit while another aborts.
- A participant may commit only after **every** participant has entered a *prepared* state, a durable promise to commit if asked.

They also name two liveness wishes:

- **Non-triviality:** if nothing fails, the transaction commits once every participant has prepared, and if any participant aborts, all of them abort (always aborting would satisfy the safety rules, but uselessly).
- **Non-blocking:** if enough of the system is working for long enough, every participant eventually learns the outcome, even if some process has crashed.

The classic two-phase commit protocol in the next lesson meets the first three conditions and non-triviality, but not non-blocking. Most of this course is about closing that gap and making the protocol cheap.

This problem looks like consensus from the *Raft and Paxos consensus* course, but it is a different problem. In Raft every replica stores the **same** log, so a majority is enough: the minority catches up later. In atomic commit each participant does a **different** part of the work, and every one of them has a veto. MIT's 6.5840 notes put it plainly: use Raft to stay available by replicating, use two-phase commit when each participant does something different and all of them must do their part. Real systems combine both (lessons 5 and 10).

> **key:** A distributed transaction needs two things: **atomic commit** (every participant commits or every participant aborts, despite crashes) and **concurrency control** (concurrent transactions do not see each other's half-done work). Lessons 2 to 5 build atomic commit, lesson 6 adds isolation, and lessons 7 to 12 show how Percolator and Spanner do both and how CockroachDB cuts commit latency.

> **warn:** Replicating each shard with Raft does not make a cross-shard transfer atomic. Replication keeps each shard's own data alive through crashes, but shard A's group and shard B's group can still reach different decisions about the same transfer.

**Quiz:** Why can't a cross-shard transaction commit as soon as a majority of the participating shards vote yes?
A. The shards in the minority hold writes of this transaction; committing without them loses those writes or applies only part of the transaction
B. It can: a majority always overlaps any later majority, so the result is safe
C. Majorities only work with an odd number of shards
D. Because voting takes too long when there are many shards

*Answer:* A. The shards in the minority hold writes of this transaction; committing without them loses those writes or applies only part of the transaction. Majority quorums work for replication because every replica holds the same data. In atomic commit each participant holds a different part of the transaction, so every one of them must agree, and any one may veto.

**Quiz:** In scene 3 Ana's debit committed and Ben's credit never happened. Which of Gray and Lamport's conditions does that break?
A. Non-triviality
B. Stability
C. Consistency: one participant committed while the other effectively aborted
D. None, because the application crashed

*Answer:* C. Consistency: one participant committed while the other effectively aborted. Shard A committed while shard B's part never happened, which is the same as one participant committing and another aborting. An atomic commit protocol must make that state unreachable.

## Lesson 2: Two-phase commit: prepare, vote, decide

The idea in one sentence: before anyone commits, the coordinator asks every participant to *promise* that it can commit, and only when all of them have promised does it decide to commit.

For Ana's transfer: the coordinator asks shard A "can you debit 30 and guarantee you will be able to finish, whatever happens?" and asks shard B the same about the credit. If both say yes, it decides commit and tells them. If either says no, or does not answer, it decides abort.

Here is the protocol as IBM's R* system described it (Mohan, Lindsay and Obermarck, 1986), still the textbook version.

**Phase 1 (voting).** The coordinator sends PREPARE to all participants in parallel. A participant willing to commit **force-writes** a *prepare* record to its log (forcing means waiting until the record is on stable storage), then replies YES. It is now **prepared**: it can no longer commit or abort on its own. A participant that wants to abort force-writes an abort record, replies NO, releases its locks and forgets the transaction, because a NO is a veto.

**Phase 2 (decision).** If every vote is YES, the coordinator force-writes a *commit* record. That write is the **commit point**: from then on the user can be told the transaction committed. The coordinator then sends COMMIT. If any vote is NO, it writes abort and sends ABORT to the participants that are prepared or have not answered.

**Animation: Two-phase commit for Ana's transfer, failure-free**
1. The client has finished its reads and writes and asks the coordinator to commit. Both shards are holding locks on the rows they changed.
2. Phase 1: the coordinator sends PREPARE to both shards at once.
3. Each shard force-writes a prepare record (with its locks and changes) before answering. Once the YES is sent, the shard is prepared and must wait for the decision.
4. With every vote YES, the coordinator force-writes its commit record. That write is the commit point, so it can answer the client now.
5. Phase 2: COMMIT goes to both shards. Each force-writes a commit record, applies the change, releases its locks and acknowledges.
6. After every ACK the coordinator writes an end record (not forced) and forgets the transaction: no participant will ever ask about it again.

The **prepared state** is the heart of the protocol. Before voting YES the participant has durably stored everything it needs to finish either way: the changes (so it can redo them after a crash) and the information to undo them, plus the list of locks it holds. It keeps those locks, because another transaction must not change or read the rows while the outcome is unknown. A YES vote is a promise that survives crashes.

The coordinator's commit record is the other half: the decision exists from the moment it is on disk, even if the coordinator crashes before telling anyone.

**Animation: The protocol in a dozen lines (from this course's lab)**
1. The coordinator asks each participant to prepare. Shard A takes its locks and logs a prepare record, then votes YES.
2. Shard B does the same. The list of votes is complete.
3. All YES: the coordinator records commit in its stable log. This assignment stands for the forced write that is the commit point.
4. Phase 2 tells every participant the outcome. They log it and release their locks.

**What it costs.** In the R* form, each participant receives PREPARE and COMMIT and sends a vote and an ACK: 4 messages per participant. Each participant forces 2 log records (prepare, commit) and the coordinator forces 1 (commit). Gray and Lamport count a slightly different variant in which the first participant to prepare starts the protocol: 3N - 1 messages for N participants and **4 message delays** before the participants learn the outcome.

A simple latency model, with the client next to the coordinator, a network round trip of RTT and a log force of f milliseconds: the client hears "committed" after one round trip and two forces in a row (prepare, then the coordinator's commit). A participant holds its locks through its prepare force, a full round trip, the coordinator's force and its own commit force.

$$
T_{\text{commit}} = \text{RTT} + 2f \qquad T_{\text{prepared hold}} = \text{RTT} + 3f
$$
*Simplified model: parallel prepares, no queueing, client co-located with the coordinator.*

**Animation: 2PC latency grows with the round trip between shards**
1. Same datacenter: with RTT 0.5 ms and a 1 ms log force, the client waits 2.5 ms and a participant holds its locks for 3.5 ms after PREPARE arrives.
2. Across regions the round trip dominates: at RTT 70 ms the client waits 72 ms. Faster disks barely help; only fewer round trips do.
3. With slow forces (f = 10 ms) the force terms matter again at small RTT: 3f is 30 ms of lock hold before any network time. Drag f to see both effects.

> **tip:** The *Formal verification of systems code (TLA+, Verus)* course model-checks Lamport's `TwoPhase.tla` specification of exactly this protocol, with messages that can be lost or duplicated.

**Quiz:** When may the coordinator tell the client that the transaction committed?
A. As soon as it has sent PREPARE to every participant
B. When every YES vote has arrived, before writing anything
C. When its commit record is on stable storage
D. Only after every participant has acknowledged COMMIT

*Answer:* C. When its commit record is on stable storage. The forced commit record is the commit point. Before it, a crash would leave no trace of the decision and recovery would abort. After it, the decision survives any crash, so waiting for ACKs would add latency without adding safety.

**Quiz:** Using the model above, the shards are in two regions 70 ms apart and a log force takes 1 ms. Roughly how long does a participant hold its locks after PREPARE arrives in a failure-free commit?
A. About 1 ms
B. About 35 ms
C. About 73 ms
D. About 140 ms

*Answer:* C. About 73 ms. RTT + 3f = 70 + 3 = 73 ms: its own prepare force, the vote's trip to the coordinator, the coordinator's force, the COMMIT's trip back and its own commit force.

## Lesson 3: What each side writes to disk: forced records and presumed abort

A **forced** log write is one the process waits for: it does not continue until the record is on stable storage, so the record survives a crash. A non-forced write goes into an in-memory log buffer and reaches disk later. R* did "rudimentary batching" of forces, the group commit idea from the fsync, write-ahead logs and group commit course.

Forces are where 2PC's disk cost comes from, so the question is: which records must be forced, and which can be lazy?

> **key:** R*'s rule: if a participant acknowledges a message, it must first force a log record holding that message's information, so that it will **never** need to ask the coordinator about it again. Break the rule and a crash can make a participant forget an outcome the coordinator has already discarded.

Applying the rule to basic 2PC gives the cost per committing transaction: each participant forces a prepare record (before voting YES) and a commit record (before sending its ACK) and sends 2 messages. The coordinator sends 2 messages per participant, forces its commit record, and writes a non-forced end record once all ACKs are in.

Now consider a recovering coordinator that is asked about a transaction it has **no record of**. How can that happen? Commits and aborts are both acknowledged, so the participant is asking because it never got an answer. The only way: the coordinator sent PREPAREs, crashed before deciding, and on restart aborted the transaction without telling anyone. So the correct answer to "no information" is ABORT.

**Presumed abort (PA)** turns that observation into a rule. Since "no information" already means abort:

- abort records need not be forced, by the coordinator or by participants;
- participants do not acknowledge an ABORT, and the coordinator forgets an aborted transaction immediately.

PA also adds a **read-only optimization**. A participant that receives PREPARE and finds it made no updates replies with a READ vote, releases its locks and forgets the transaction, writing no log records at all. The outcome does not matter to it, so it gets no phase 2 message. A fully read-only transaction writes nothing anywhere.

**Animation: Log records under presumed abort (star = forced)**
1. Three participants: A and B updated rows, C only read. Before the commit protocol starts, no commit-protocol records exist anywhere.
2. Phase 1: A and B force a prepare record and vote YES. C sends a READ vote, releases its locks and is done: no log record, no phase 2.
3. The coordinator forces its commit record, naming only the YES voters A and B. This is the commit point.
4. Phase 2: A and B force commit records before acknowledging. After both ACKs the coordinator writes a lazy end record. Totals: 10 messages, 5 forced writes.

**Predict:** Under presumed abort, the coordinator sends PREPARE to A and B and crashes before any vote arrives. On restart it has no record of the transaction. Prepared participant B asks what happened. What is the answer, and why is it safe?

*Answer:* **ABORT.** The coordinator never forced a commit record, so it never decided commit and never told anyone commit. Every participant that asks must be prepared or still working, and aborting is consistent for all of them. A participant that already voted NO aborted on its own. Nobody can have committed, because committing requires the coordinator's forced commit record.

**Presumed commit (PC)** tries the opposite bet, since most transactions commit: acknowledge aborts instead of commits, and let participants write commit records without forcing them. Then "no information" would have to mean COMMIT. The R* paper shows the trap: the coordinator sends PREPAREs, crashes before deciding, restarts, aborts and forgets. A prepared participant then asks, finds no information, and is told COMMIT, while the transaction was aborted.

The fix is a forced **collecting** record, written before any PREPARE is sent, that names all the participants. A restarted coordinator that finds a collecting record and nothing after it knows to abort and to tell (and collect ACKs from) everyone listed.

**Animation: Cost of one committing transaction: 3 updating + 1 read-only**
1. Messages, now with 3 updating participants and 1 read-only. Basic 2P sends 4 per participant (16). PA saves the read-only participant's phase 2 (14). PC drops the ACK for commits (11). Computed from the rules in the R* paper.
2. Forced log writes. 2P: 2 per participant plus the coordinator's commit (9). PA: the read-only participant writes nothing (7). PC: participants force only prepare; the coordinator forces collecting and commit (5).

**Quiz:** Under presumed commit, why must the coordinator force a collecting record before sending any PREPARE?
A. To make the PREPARE messages faster
B. So that after a crash before deciding, it knows whom to tell about the abort; otherwise an inquiry would find no information and be told COMMIT
C. Because participants refuse PREPARE without one
D. To store the data the participants will write

*Answer:* B. So that after a crash before deciding, it knows whom to tell about the abort; otherwise an inquiry would find no information and be told COMMIT. PC answers COMMIT when it has no information. A coordinator that crashed before deciding must therefore leave a durable trace (the participant list) so recovery can actively abort and inform everyone, instead of falling into the no-information case.

**Quiz:** In a presumed-abort transaction, participant C only read data. What does C write to its log during commit?
A. A forced prepare record
B. A forced prepare record and a non-forced commit record
C. Nothing at all
D. A forced abort record

*Answer:* C. Nothing at all. A read-only participant answers PREPARE with a READ vote, releases its locks and forgets the transaction without writing any log record; the coordinator leaves it out of phase 2.

## Lesson 4: When 2PC blocks: timeouts, in-doubt participants and stuck locks

Two-phase commit is safe whatever crashes, but it is not always live. Walk through the failure cases one at a time, using R*'s rules and the MIT 6.5840 notes:

1. **A participant is silent before voting.** The coordinator times out and aborts. It has sent no COMMIT, so this is safe.
2. **A participant waits for PREPARE and the coordinator seems dead.** It has not voted YES, so the coordinator cannot have decided commit. It may abort on its own (R* calls this "unilateral abort") and vote NO later.
3. **The coordinator crashes after forcing its decision.** On restart it reads the decision from its log and resends it. Participants ignore duplicates by transaction id.
4. **A participant crashes after voting YES.** On restart its log shows a prepare record with no outcome. It must reacquire the locks listed in that record and ask the coordinator.

The bad case is the fifth one:

5. **The coordinator crashes after participants voted YES, before they learn the decision.** A prepared participant cannot abort, because the coordinator may have decided commit and told someone else, who committed. It cannot commit either, because another participant may have voted NO. It must **block**: hold its locks and wait. A participant in this state is called **in doubt**.

Dale Skeen's 1981 paper explains why in terms of states: the prepared (wait) state is adjacent to both the commit state and the abort state, so a participant there cannot tell which way the protocol went.

**Animation: A coordinator crash keeps locks held (illustrative times)**
1. Both shards prepared and voted YES at about t = 2 s. The coordinator crashes at t = 3 s, before shard A learns the decision.
2. Shard A is in doubt. It keeps the locks on Ana's row, so another client that wants to update Ana waits behind them.
3. The coordinator restarts at t = 40 s, reads its commit record and resends COMMIT. Only now are the locks released and the waiting client proceeds.

Participants can sometimes finish without the coordinator by asking each other. The textbook *Database System Concepts* (Silberschatz, Korth and Sudarshan) gives the rules for the surviving participants:

- if any of them has a **commit** record, commit;
- if any has an **abort** record, abort;
- if any has **no prepare record**, the coordinator cannot have decided commit (commit needs every YES); that participant aborts on its own right away, so it can never vote YES later, and then everyone aborts;
- if every survivor is prepared and none knows the outcome, **wait** for the coordinator.

**Animation: Asking the other participants: when it helps and when it does not**
1. A is in doubt and asks B and C. B has a commit record, so the coordinator decided commit before crashing. Everyone commits.
2. B has an abort record: the decision was abort (or B vetoed). Everyone aborts.
3. B never prepared, so it never voted YES and the coordinator cannot have decided commit. B aborts on its own first, so a late PREPARE gets NO. Abort is safe.
4. Everyone is prepared and nobody knows the decision. Only the coordinator does. All three must keep their locks and wait.

You can watch this happen in PostgreSQL, which implements the participant side of 2PC with `PREPARE TRANSACTION`, `COMMIT PREPARED` and `ROLLBACK PREPARED`. The script below plays coordinator for two databases on one throwaway server (PostgreSQL 17, started with `max_prepared_transactions=10`, because the default of 0 disables the feature). It prepares on both, "crashes", even kills the server with an immediate stop, and restarts it.

```
-- shard_a                               -- shard_b
BEGIN;                                    BEGIN;
UPDATE acct SET bal = bal - 30            UPDATE acct SET bal = bal + 30
  WHERE name = 'ana';                       WHERE name = 'ben';
PREPARE TRANSACTION 'xfer-42-a';          PREPARE TRANSACTION 'xfer-42-b';

-- coordinator dies; server is killed (pg_ctl stop -m immediate) and restarted
SELECT gid, database FROM pg_prepared_xacts ORDER BY gid;
SELECT name, bal FROM acct;                         -- in shard_a
SET lock_timeout = '2s';
UPDATE acct SET bal = bal + 1 WHERE name = 'ana';   -- another client

-- the coordinator comes back and finishes phase 2
COMMIT PREPARED 'xfer-42-a';              COMMIT PREPARED 'xfer-42-b';
SELECT name, bal FROM acct;               SELECT name, bal FROM acct;
```
*The commands, side by side for the two databases (the runnable script is a few lines of psql calls).*

```
    gid    | database
-----------+----------
 xfer-42-a | shard_a
 xfer-42-b | shard_b
(2 rows)

 name | bal
------+-----
 ana  | 100
(1 row)

ERROR:  canceling statement due to lock timeout
CONTEXT:  while updating tuple (0,1) in relation "acct"
 name | bal
------+-----
 ana  |  70
(1 row)

 name | bal
------+-----
 ben  |  80
(1 row)
```
*Real output, in order: the prepared transactions survived the server crash; Ana's row still reads 100 because the prepared change is invisible; the other writer is blocked by the in-doubt locks; after both COMMIT PREPARED calls the balances are 70 and 80.*

> **warn:** PostgreSQL's docs warn that a prepared transaction left behind keeps its locks, stops VACUUM from reclaiming storage and in extreme cases can force a shutdown to prevent transaction ID wraparound (the *MVCC and transaction isolation levels* course covers wraparound). One more trap we hit writing this demo: the gid must be unique across the whole server, so two databases on one server cannot both use 'xfer-42'.

**Quiz:** A is prepared and the coordinator is unreachable. A asks B and C: B is prepared, and C says it never received a PREPARE for this transaction. What should the participants do?
A. Wait for the coordinator, since A and B are prepared
B. Commit, since two of the three are prepared
C. Abort: C never voted YES, so the coordinator cannot have decided commit
D. Let C decide on its own

*Answer:* C. Abort: C never voted YES, so the coordinator cannot have decided commit. Commit requires a YES from every participant. C never voted, so no commit decision can exist and abort is safe for everyone. C aborts on its own before answering, so a late PREPARE gets NO.

**Quiz:** Why can't an in-doubt participant simply commit after waiting, say, 30 seconds?
A. It can; 30 seconds is long enough for any coordinator to finish
B. Its prepare record does not contain the changes
C. Committing would require a new PREPARE
D. Another participant may have voted NO and the coordinator may have decided abort, so committing could break atomicity

*Answer:* D. Another participant may have voted NO and the coordinator may have decided abort, so committing could break atomicity. A participant's own YES says nothing about the others' votes. Only the coordinator (or a peer holding an outcome record) knows the decision. Timeouts are safe only before voting YES.

## Lesson 5: Removing the block: three-phase commit and Paxos Commit

Gray and Lamport locate the problem precisely: in 2PC the coordinator both **makes** the decision and **stores** it on its own disk, and that disk is unreachable while the coordinator is down. Two families of fixes exist. Add a phase so participants can work out the decision themselves (three-phase commit), or keep the decision on several machines with a consensus protocol (Paxos Commit, and in practice, 2PC over replicated groups).

**Three-phase commit (3PC).** Skeen's 1981 paper proves that a protocol of this kind is non-blocking exactly when no state is adjacent to both commit and abort, and no state that cannot yet commit is adjacent to commit. 2PC's wait state breaks both rules. The fix is a buffer state, *prepared to commit*, between waiting and committing. The coordinator first moves everyone to prepared-to-commit, and only then to commit. A participant that sees anyone in prepared-to-commit knows every vote was YES; a participant that sees everyone still waiting knows nobody committed.

**Animation: Participant states: 2PC versus 3PC**
1. 2PC: from working (q) a participant votes and moves to wait (w). From w it can go to commit (c) or abort (a). Because w touches both outcomes, a participant stuck in w cannot guess.
2. 3PC inserts prepared-to-commit (p). Now no state touches both commit and abort, and the only state next to commit is one that is allowed to commit.
3. The catch: Skeen assumes the network never fails and that a timeout reliably means a site has crashed. Real networks partition, and a partitioned site looks exactly like a crashed one, so the proof's premises no longer hold.

> **warn:** 3PC is not the standard fix. Its safety relies on synchrony assumptions that ordinary networks break: the *Database System Concepts* slides note that network partitions and site failures are generally indistinguishable. Systems that need non-blocking commit replicate the decision with consensus instead.

**Paxos Commit** (Gray and Lamport) replicates the decision. There are 2F + 1 *acceptors* (F failures tolerated), a **leader** that runs the protocol (normally one of the acceptors), and one Paxos instance **per participant**, deciding that participant's vote: Prepared or Aborted. Each participant sends its vote straight to the acceptors as a "phase 2a" message in ballot 0 (a ballot is a proposal number, and phase 2a is the accept request from the *Raft and Paxos consensus* course's Paxos lesson). Once F + 1 acceptors accept, that vote is chosen and can never change. The transaction commits if and only if every instance chooses Prepared.

If a participant falls silent, the leader starts a higher ballot in that participant's instance and proposes Aborted, so one dead participant cannot block the rest. If the leader dies, another acceptor takes over, because the votes live on a majority of acceptors and not on one disk.

**Animation: Paxos Commit, F = 1, two participants, failure-free**
1. RM1 is ready to commit and tells the leader, which asks RM2 to prepare. The leader is also one of the three acceptors.
2. Each RM sends its vote as a ballot 0 accept request (phase 2a) to F + 1 = 2 acceptors: the leader and acceptor 2. RM1's vote to the leader rode along with BeginCommit. Acceptor 3 is a spare used only if one fails.
3. Acceptor 2 records both votes with one stable write and replies with one bundled phase 2b message. The leader now has F + 1 acceptances for each instance.
4. Both instances chose Prepared, so the transaction is committed. The leader sends one Commit message to each RM. Five message delays in all.

**Animation: N = 5 participants, F = 1: cost (Gray and Lamport, Figure 4)**
1. Messages with co-location: 2PC 3N - 3 = 12, Paxos Commit N(F + 3) - 3 = 17, Faster Paxos Commit (N - 1)(2F + 3) = 20.
2. Message delays before the participants learn the outcome: 4, 5 and 4. Faster Paxos Commit skips one phase by having acceptors message the RMs directly.
3. Writes to stable storage: 2PC N + 1 = 6, both Paxos variants N + F + 1 = 7. The write delay on the critical path is the same for all three.

With F = 0 there is one acceptor, and Paxos Commit becomes 2PC: Gray and Lamport show the two are isomorphic, with the acceptor playing the coordinator's stable storage. So 2PC is the special case that tolerates no coordinator failure.

Production systems usually take a structurally similar route that is easier to build: **replicate every participant and the coordinator with Raft or Paxos, then run ordinary 2PC between the replicated groups.** A group survives the loss of a minority of its machines, so the coordinator's decision, written into its group's log, survives a crash and a new leader finishes the protocol. Spanner works this way (lesson 10).

> **key:** 2PC blocks because one machine holds the decision. Every practical non-blocking design puts the decision, and the votes it depends on, into a majority-replicated log.

**Quiz:** What is Paxos Commit with F = 0 equivalent to?
A. Three-phase commit
B. Two-phase commit, with the single acceptor acting as the coordinator's stable storage
C. A protocol that never blocks
D. Raft

*Answer:* B. Two-phase commit, with the single acceptor acting as the coordinator's stable storage. With one acceptor there is nothing to replicate: the acceptor's write is the coordinator's commit record, and its failure blocks the protocol exactly as in 2PC.

**Quiz:** Why do real systems not adopt three-phase commit to avoid blocking?
A. Its correctness assumes failures are detected reliably and the network does not partition; in real networks a slow or partitioned site looks like a crashed one
B. It needs more disk writes than any database can afford
C. It cannot abort transactions
D. It requires synchronized atomic clocks

*Answer:* A. Its correctness assumes failures are detected reliably and the network does not partition; in real networks a slow or partitioned site looks like a crashed one. Skeen's model assumes the network never fails and timeouts reliably signal crashes. Partitions and slow sites break both premises, so the non-blocking guarantee no longer comes with a safety proof; consensus-based designs tolerate partitions by needing a majority.

## Lesson 6: Atomic is not isolated: locks, deadlocks and wound-wait

Two-phase commit makes a transaction all-or-nothing. It says nothing about what *other* transactions see while it runs. MIT's 6.5840 notes use a tiny example: balances x and y both start at 10. T1 moves 1 from y to x. T2, an audit, prints x and y.

Run serially, the only correct outputs are "11, 9" (T1 then T2) or "10, 10" (T2 then T1). If T2 reads x after T1's update and y before it, T2 prints "11, 10" and the bank seems to have created money. Atomic commit cannot prevent that; **concurrency control** must.

The classic answer, used by R*, Spanner's read-write transactions and many others, is **strict two-phase locking (2PL)** spread across the shards. Each shard locks the records it serves: a transaction takes a record's lock before using it and keeps every lock until **after** it commits or aborts. (Two-phase *locking* and two-phase *commit* are different ideas that happen to share a name.) In Spanner, every Paxos leader keeps a lock table of key ranges for exactly this purpose.

The consequence ties the two halves together: a participant's locks stay held across the whole commit protocol, from PREPARE until the outcome arrives. Commit latency becomes **lock hold time**.

**Animation: Hot-row ceiling: at most 1000 / h updates/s for an h ms lock**
1. One shard, no 2PC: 1 ms of work plus a 1 ms commit force holds the row for 2 ms, so at most 500 updates per second can touch it, one after another.
2. Same-datacenter 2PC (RTT 0.5 ms): the hold becomes 1 + 0.5 + 3 = 4.5 ms and the ceiling drops to about 222 per second.
3. Cross-region 2PC (RTT 70 ms): hold 74 ms, ceiling about 13.5 updates per second on that row. Uncontended rows are unaffected; contended ones collapse.

Locking across shards brings back an old problem in a harder form: **deadlock**. T3 locks x on shard A and then asks for y on shard B; T4 locks y on shard B and then asks for x on shard A. Each waits for the other. Shard A sees only "T4 waits for T3" and shard B only "T3 waits for T4"; neither sees a cycle.

Three ways out: **timeouts** (abort whatever waits too long), **global detection** (gather the waits-for graph across sites; R* did distributed deadlock detection) or **prevention** with timestamps, which needs no cross-shard graph at all.

**Animation: A deadlock that no single shard can see**
1. T3 holds x on shard A; T4 holds y on shard B.
2. T3 asks for y and waits on shard B. T4 asks for x and waits on shard A. Shard A only sees T4 waiting on T3, and shard B only sees T3 waiting on T4.

**Wound-wait** gives each transaction a timestamp when it starts; smaller means older. When a transaction requests a lock held by another:

- if the requester is **older**, it *wounds* the holder: the younger transaction is rolled back;
- if the requester is **younger**, it waits.

Waits only ever go from younger to older, so no cycle can form. A rolled-back transaction restarts with its **original** timestamp, so it eventually becomes the oldest and cannot starve. (The mirror scheme, *wait-die*, lets older ones wait and makes younger ones die.) Spanner's paper says reads within read-write transactions use wound-wait to avoid deadlocks.

**Animation: Wound-wait breaks the T3/T4 deadlock**
1. T3 started at timestamp 5 (older), T4 at 9 (younger). T3 locks x on shard A, T4 locks y on shard B.
2. T4 (younger) requests x, held by the older T3. Younger requesters wait.
3. T3 (older) requests y, held by the younger T4. Older requesters wound: T4 is aborted and its locks released, and T3 gets y.
4. T4 restarts later with its original timestamp 9, so as older transactions finish it moves up the queue instead of starving.

Locking is not the only option. The *MVCC and transaction isolation levels* course showed snapshot reads: a transaction reads the versions visible at one timestamp, without read locks. Across shards that requires every shard to agree on what "timestamp t" means. The next three lessons get those timestamps from a central oracle (Percolator) and the two after that from tightly bounded clocks (Spanner).

> **warn:** "We use two-phase commit, so our transactions are isolated" is a common mistake. 2PC only guarantees that all participants reach the same outcome. Without locks or MVCC timestamps held through the commit, another transaction can read one shard's new value and the other shard's old value.

**Quiz:** Under wound-wait, T7 (timestamp 7) holds a lock and T3 (timestamp 3) requests it. What happens?
A. T3 waits for T7 to finish
B. T3 is aborted and restarts with a new timestamp
C. T7 is wounded (rolled back) and T3 gets the lock
D. Both are aborted

*Answer:* C. T7 is wounded (rolled back) and T3 gets the lock. T3 is older (smaller timestamp). An older requester wounds the younger holder. Had T7 requested a lock held by T3, T7 would have waited.

**Quiz:** Using the plot's model with 1 ms of work and a 1 ms log force, roughly how many updates per second can one hot row take when its transactions need cross-region 2PC with a 70 ms round trip?
A. About 500
B. About 222
C. About 13
D. About 1

*Answer:* C. About 13. The lock is held for e + RTT + 3f = 1 + 70 + 3 = 74 ms, so at most 1000 / 74, about 13.5 updates per second, can touch that row in sequence.

## Lesson 7: Percolator's data model: locks stored next to the data

Google built **Percolator** (Daniel Peng and Frank Dabek, OSDI 2010) to update the web search index incrementally instead of rerunning huge batch jobs; the paper reports it cut the average age of documents in search results by 50%. Its storage is **Bigtable**, which offers atomic transactions on a **single row** only. Percolator adds cross-row, cross-table ACID transactions with **snapshot isolation**.

The unusual part: Percolator is a client library. There is no database server that sees every request, so there is no natural place to keep a lock table. Locks must survive machine failures, too, or two conflicting transactions could both commit. So Percolator stores its locks **in Bigtable itself**, in extra columns next to the data.

Each Percolator column `c` is stored as several Bigtable columns, all versioned by Bigtable's timestamp dimension:

- `c:data` holds the values, at the writing transaction's *start* timestamp;
- `c:lock` is non-empty while an uncommitted transaction is writing the cell, and holds the location of that transaction's **primary** lock;
- `c:write` marks committed data: a record at the *commit* timestamp that points to the start timestamp where the data lives.

(Two more, `c:notify` and `c:ack_O`, drive Percolator's observers, the incremental-processing triggers; this course skips them.) A row transaction in Bigtable can read and modify all of a row's columns atomically, which is all the protocol needs.

Timestamps come from the **timestamp oracle**, a server that hands out strictly increasing numbers. A transaction gets a **start timestamp** when it begins; it reads the snapshot as of that time. When it commits it gets a later **commit timestamp**, at which its writes become visible. As in the MVCC course's snapshot isolation, two concurrent transactions that write the same cell cannot both commit, and write skew is still possible: Percolator's paper says plainly that it does not provide serializability.

**Animation: Bob and Joe in Percolator's columns (paper Figure 4, step 1)**
1. Each column of this grid is one key at one Bigtable timestamp. Bob's balance 10 and Joe's 2 were written at timestamp 5 and committed at 6: the write records at 6 point to data at 5.
2. A reader with start timestamp 6 reading Bob: no lock at or below 6, latest write record at or below 6 is at 6 and points to 5, so it reads data at 5: 10.
3. A reader with start timestamp 5 sees no write record at or below 5, so to it Bob has no balance yet. Data at 5 exists but was not committed until 6.

Reading a cell, `Get(row, c)` at start timestamp $T_s$, follows the paper's pseudocode:

1. In one Bigtable row transaction, look for a lock in $[0, T_s]$. If there is one, some transaction is writing a version this snapshot might include, so back off (and maybe clean it up, lesson 9) and retry.
2. Otherwise find the latest `c:write` record in $[0, T_s]$; if there is none, the cell has no data in this snapshot.
3. Read `c:data` at the start timestamp that write record points to.

Locks above $T_s$ are ignored: they belong to transactions that will commit after this snapshot.

**Predict:** A transaction with start timestamp 9 reads Bob's balance and finds a lock at timestamp 7. Why can't it just ignore the lock and read the latest committed version at or below 9?

*Answer:* The lock belongs to a transaction that started at 7 and has not finished committing. If it commits, its commit timestamp will be some number above 7, possibly 8, which is below 9. Then its write belongs in this reader's snapshot. Ignoring the lock could return the old value now and the new value to a later read at the same snapshot. So the reader waits until the lock resolves, one way or the other.

> **key:** Percolator never needs a lock server: a lock is just a cell in the same row as the data, so a Bigtable row transaction can check for conflicts and write data, lock and commit marker atomically.

**Quiz:** Why does a `c:write` record store a start timestamp instead of the value itself?
A. To save space, because values are large
B. Data is written at the start timestamp during prewrite; the write record, added at commit, just points readers to that already-written version
C. Because Bigtable cannot store values at commit timestamps
D. So that readers can find the transaction's primary lock

*Answer:* B. Data is written at the start timestamp during prewrite; the write record, added at commit, just points readers to that already-written version. Prewrite stores the value at the start timestamp while the cell is locked. Committing then only needs a small write record at the commit timestamp that says where the committed data is.

**Quiz:** Which anomaly can still happen under Percolator's transactions?
A. Dirty reads of uncommitted data
B. Two concurrent transactions both overwriting the same cell
C. Write skew
D. Reading half of another transaction's writes

*Answer:* C. Write skew. Percolator implements snapshot isolation, which prevents write-write conflicts and partial reads but allows write skew; its paper says it does not provide serializability.

## Lesson 8: Percolator's commit: prewrite, the primary lock and the commit point

A Percolator transaction buffers its writes in the client until `Commit()`. Commit is two-phase commit, coordinated by the client itself.

**Prewrite (phase 1).** Pick one written cell as the **primary**; the rest are secondaries. For each cell, primary first, run one Bigtable row transaction that checks for conflicts and then writes the data and a lock at the start timestamp. Two kinds of conflict abort the transaction:

- a `write` record **at or after** the start timestamp: someone committed to this cell since our snapshot (the write-write conflict snapshot isolation forbids);
- a `lock` at **any** timestamp: someone is writing it right now. The holder might already have committed and just be slow to clean up, but the paper considers that unlikely and aborts anyway.

Each secondary's lock records where the primary lock is.

**Commit (phase 2).** Get a commit timestamp from the oracle. Then, in one row transaction on the primary's row: check the primary lock is still there (a cleaner may have removed it), write a `write` record at the commit timestamp pointing to the start timestamp, and erase the lock. **That row transaction is the commit point.** Finally replace each secondary lock with a write record the same way. If the client dies during this last step, readers will finish the job (lesson 9).

**Animation: Bob sends Joe 7: the paper's Figure 4, step by step**
1. Start: Bob 10, Joe 2, both committed at 6. The transfer gets start timestamp 7 from the oracle.
2. Prewrite the primary, Bob: no write after 7 and no lock, so write data 3 at 7 and a lock at 7 that says it is the primary.
3. Prewrite the secondary, Joe: write 9 at 7 and a lock that points to the primary at Bob's bal column.
4. Commit point. The commit timestamp is 8. One row transaction on Bob erases the primary lock and writes a write record at 8 pointing to data at 7. From now on readers see Bob = 3.
5. Finish: Joe's lock is replaced by a write record at 8 pointing to 7. Total money is 3 + 9 = 12, as before (10 + 2).

**Animation: Commit(), adapted from the paper's pseudocode**
1. Writes are [Bob, Joe]; Bob becomes the primary. Prewrite on Bob checks for newer write records and any lock, then writes data and lock at 7.
2. Each secondary is prewritten with a pointer to the primary. Any conflict returns False and the transaction aborts.
3. All locks are in place. Only now does the client ask the oracle for the commit timestamp.
4. One row transaction on the primary: if the lock is gone, a cleaner rolled us back. Otherwise write the commit record and erase the lock. This is the commit point.
5. Secondaries are committed with plain writes. A crash here is harmless: the transaction is already committed and readers roll the rest forward.

Why must the commit timestamp be requested **after** every lock is written? The paper's argument: take a reader R with start timestamp $T_R$ and a writer W that commits at $T_W < T_R$. The oracle hands out increasing numbers, so W requested $T_W$ before R received $T_R$. W wrote all its locks before requesting $T_W$, and R reads only after receiving $T_R$. So by the time R reads, each of W's cells holds either W's lock or W's write record. R either sees the committed value or waits on the lock. Either way it cannot miss W's write.

**Predict:** After step 4 (Bob committed, Joe's lock still present), a reader with start timestamp 9 reads Joe. What does it find, and what does it do?

*Answer:* It finds Joe's lock at 7, which is at or below 9, so it cannot simply read. The lock points to the primary, Bob's bal. The reader checks the primary: the lock there is gone and a write record with start timestamp 7 exists at 8. So the transaction committed, and the reader **rolls Joe forward**: it writes Joe's write record at 8 pointing to 7 and erases the lock, exactly what the crashed client would have done. Then it reads Joe = 9.

**Quiz:** During prewrite of Joe, the transfer (start timestamp 7) finds a lock on Joe left at timestamp 3 by another transaction. What does Percolator do?
A. Waits for the older transaction to finish
B. Aborts the transfer: prewrite fails on a lock at any timestamp
C. Ignores it, because 3 is below the start timestamp
D. Overwrites the lock

*Answer:* B. Aborts the transfer: prewrite fails on a lock at any timestamp. Prewrite aborts on any lock regardless of its timestamp. The holder might already have committed and just be slow to clean up, but the paper considers that unlikely and aborts; the transfer can retry later.

**Quiz:** At which moment is the Bob-to-Joe transaction committed?
A. When Joe's prewrite succeeds
B. When the oracle returns commit timestamp 8
C. When the row transaction that writes Bob's write record and erases Bob's lock succeeds
D. When Joe's write record is written

*Answer:* C. When the row transaction that writes Bob's write record and erases Bob's lock succeeds. The primary's write record is the single point everyone agrees on. Before it, a cleaner may roll the transaction back; after it, the transaction must be completed.

## Lesson 9: Percolator under failure: lazy cleanup and the timestamp oracle

Workers crash in the middle of commits, leaving locks behind that would make later transactions hang forever. Percolator cleans up **lazily**: there is no recovery process. When transaction A runs into a lock left by transaction B, A may decide B has failed and remove its locks.

The danger is a race: A decides B is dead and rolls it back, while B is actually alive and about to commit. Percolator resolves it with the **primary lock**. Both actions must modify the primary cell, and each happens inside a Bigtable row transaction on that one row, so exactly one wins:

- B, before committing, checks that it still holds the primary lock and replaces it with a write record;
- A, before erasing B's locks, checks the primary: if the primary lock is still there, A erases it first.

What A does depends on the primary:

- **Primary replaced by a write record:** B committed. A **rolls forward** the stranded lock it found, replacing it with a write record at B's commit timestamp.
- **Primary lock still present:** B had not committed. A **rolls back**: erases the primary lock, then the one it found. This is safe because B always commits the primary first.

Cleaning up a live transaction forces it to abort, so A does this only when it suspects B is dead or stuck. Running workers hold a token in Chubby (Google's lock service); a missing token means the worker died. Locks also carry a wall-clock time, and a lock that is too old is cleaned even if the token exists. Workers refresh that time during long commits.

**Animation: A slow client and a reader race on the primary lock**
1. Client B prewrites both cells: a primary lock on Bob, a secondary on Joe pointing to Bob.
2. B stalls (a long pause, or its machine died). Its Chubby token vanishes or its lock's wall time gets old.
3. Reader A hits Joe's lock and follows the pointer to the primary. The primary lock is still there and B looks dead.
4. A rolls back: in one row transaction it erases Bob's primary lock, then erases Joe's lock.
5. B wakes and tries to commit. Its row transaction finds no primary lock, so it fails: B is aborted. Only one of the two outcomes could win.

**The timestamp oracle.** Every transaction contacts the oracle twice (start and commit), so it must be fast. It periodically reserves a range of timestamps by writing the highest allocated value to stable storage, then serves requests from memory. After a restart it jumps ahead to the stored maximum, so timestamps never go backwards. Each worker keeps only one oracle request in flight and batches the timestamps its transactions need into it, which raises latency a little but scales. The paper reports about **2 million timestamps per second from a single machine**.

Percolator's design lives on in open-source systems. TiKV, the storage layer of TiDB, documents its transaction model as inspired by Percolator, with the same lock, write and data columns (stored as RocksDB column families) and the same Bob-and-Joe example. TiKV also documents changes the paper does not have, such as prewriting a transaction's keys in parallel batches without putting the primary first, and leaving a **rollback record** in the write column when it rolls a key back, so that a prewrite delayed in the network cannot succeed afterwards. Since TiDB 5.0 there are also **async commit**, which runs the second phase of two-phase commit in the background to cut commit latency, and **one-phase commit** for transactions that touch a single Region (TiKV's shard); both are on by default in new clusters.

> **warn:** Lazy cleanup trades latency for simplicity. The paper says it can delay a commit by tens of seconds, which would not be acceptable in a database running OLTP (online transaction processing) work but is tolerable for building a web index. Percolator also has no global deadlock detector. Interactive databases add heartbeats so live transactions are recognized quickly, as CockroachDB does (lesson 12).

**Quiz:** A reader finds a secondary lock left by a crashed transaction. The primary cell has no lock and has a write record pointing to this transaction's start timestamp. What should the reader do?
A. Roll the secondary back, since its owner crashed
B. Roll the secondary forward: write its write record at the same commit timestamp and erase the lock
C. Wait forever for the owner to come back
D. Abort the reader's own transaction

*Answer:* B. Roll the secondary forward: write its write record at the same commit timestamp and erase the lock. The primary's write record is the commit point, so the crashed transaction committed. Every secondary must be completed with the same commit timestamp.

**Quiz:** Why does TiKV write a rollback record when it rolls back a key?
A. To save disk space
B. Because RocksDB cannot delete keys
C. To tell the oracle to reuse the timestamp
D. So that a prewrite of the same transaction that arrives late, for example after a network delay, is rejected instead of re-creating a lock

*Answer:* D. So that a prewrite of the same transaction that arrives late, for example after a network delay, is rejected instead of re-creating a lock. Without a marker, a delayed prewrite could arrive after the rollback and lock the key again. The rollback record records that this start timestamp was rolled back, so the late prewrite fails.

## Lesson 10: Spanner: two-phase commit between Paxos groups

Google's **Spanner** (Corbett et al., OSDI 2012) shards data into tablets and replicates each with Paxos across datacenters; the replicas of one tablet form a **Paxos group**. At each group's leader replica sit two things: a **lock table** for two-phase locking over key ranges, and a **transaction manager** for distributed transactions. The transaction manager's state is stored in the group's Paxos log, so it is replicated too.

A transaction that touches **one** group, which the paper says is most of them, skips the transaction manager entirely: the lock table plus Paxos already make it atomic. Only a transaction that spans groups runs two-phase commit, between the groups' leaders.

**Animation: A read-write transaction across three Paxos groups (simplified)**
1. Each group has a leader (lock table, transaction manager) and followers in other datacenters. The client reads from the leaders of G2 and G3, taking read locks. Writes are buffered at the client.
2. The client picks G1 as coordinator and sends a commit message, with its buffered writes and the coordinator's identity, to every participant leader. Sending writes once from the client avoids shipping them twice across wide-area links.
3. G2 and G3 take write locks, pick prepare timestamps and log a prepare record through Paxos to their followers. Then each tells G1 its prepare timestamp.
4. The coordinator skips its own prepare. It takes write locks, picks the commit timestamp s = 1006 and logs a commit record through Paxos in G1. That replicated record is the decision.
5. After commit wait, G1 sends the timestamp to the client and the participants. Each logs the outcome through Paxos, applies the writes at 1006 and releases its locks.

The detailed rules from the paper's section 4.2.1:

- Reads in read-write transactions go to the group leader, take read locks and use **wound-wait** (lesson 6). Writes are buffered at the client, so a transaction's reads do not see its own writes.
- While the transaction is open, the client sends **keepalive** messages so participant leaders do not time it out.
- A non-coordinator participant leader takes write locks, chooses a **prepare timestamp** larger than any timestamp it has already assigned, logs a prepare record through Paxos and sends the timestamp to the coordinator.
- The coordinator leader takes write locks but **skips the prepare phase**: its commit record does that job. After hearing from all participants it picks the commit timestamp, logs a commit record through Paxos (or an abort if it timed out waiting), waits out commit wait, then informs the client and participants, who log the outcome through Paxos, apply at that timestamp and release locks.

Why doesn't Spanner block when the coordinator fails? The prepare records and the commit decision are entries in Paxos logs, not files on one machine. If G1's leader dies after logging the commit, a follower becomes leader with the commit record (and the transaction manager's state) in its log and finishes phase 2. Blocking now needs a group to lose a majority of its replicas, the same condition that would stop the group serving anything at all. This is lesson 5's "2PC over replicated groups", in production.

**Animation: Spanner 2PC latency vs participants (paper, Table 4)**
1. Mean latency in ms, measured across 3 zones with 25 spanservers (Spanner's data servers) each. From 1 to 50 participants the mean only rises from 17.0 to 42.7 ms.
2. 99th percentile latency in ms. The paper calls scaling to 50 participants reasonable in both mean and tail; at 100 and especially 200 participants latency rises noticeably.

> **key:** Spanner keeps 2PC but removes its two classic weaknesses: the coordinator and every participant are Paxos groups, so no single crash blocks the protocol, and single-group transactions skip 2PC altogether.

**Quiz:** In Spanner, why does the coordinator leader not write a prepare record of its own?
A. Its commit record, logged through Paxos after it hears from every participant, already records both its readiness and the decision
B. Because the coordinator never holds locks
C. Because Spanner's coordinator is always read-only
D. Prepare records are written only by the client

*Answer:* A. Its commit record, logged through Paxos after it hears from every participant, already records both its readiness and the decision. A participant prepares so it can promise without knowing the outcome. The coordinator decides the outcome, so it can go straight to logging the commit (or abort) record through its group's Paxos log.

**Quiz:** Spanner's G1 leader crashes right after the commit record is replicated in G1, before telling the participants. What happens?
A. The participants stay in doubt until that machine is repaired
B. The participants abort after a timeout
C. A G1 follower becomes leader, finds the commit record in its Paxos log and completes phase 2
D. The client must resend the commit request

*Answer:* C. A G1 follower becomes leader, finds the commit record in its Paxos log and completes phase 2. The decision is in G1's replicated log. Leadership moves to another replica (after the old leader's lease expires) and the new leader has everything it needs to finish.

## Lesson 11: Spanner's timestamps: prepare times, commit wait and safe time

The *Clocks (Lamport, hybrid logical clocks)* course (its last lesson) covered TrueTime: `TT.now()` returns an interval [earliest, latest] that contains the true time, and two rules give **external consistency** (if T1 commits before T2 starts, T1's timestamp is smaller). **Start:** the coordinator leader picks a commit timestamp no less than `TT.now().latest`, read after the commit request arrives. **Commit wait:** nobody may see the data until `TT.after(s)` is true, which costs about twice the clock error bound.

This lesson adds what that course left out: how two-phase commit's participants feed into the timestamp, and how replicas know when they may answer a read.

For a multi-group transaction the coordinator's commit timestamp $s$ must satisfy three conditions at once (paper, section 4.2.1):

1. $s \ge$ every participant's **prepare timestamp**;
2. $s >$ `TT.now().latest` at the moment the coordinator received the client's commit message;
3. $s >$ any timestamp this leader has already assigned (timestamps grow monotonically within a group, even across leader changes).

Each participant's prepare timestamp must in turn exceed every timestamp that participant has assigned before. Condition 1 is what lets a participant reason about a transaction whose outcome it does not know yet: its commit timestamp will be **at least** the prepare timestamp.

$$
s = \max\!\Big(\max_g s^{\text{prepare}}_{g},\ \ \texttt{TT.now().latest} + 1,\ \ s_{\text{last}} + 1\Big)
$$
*One way to satisfy all three rules with integer timestamps. Commit wait then lasts until TT.after(s).*

**Animation: Commit timestamp example: epsilon 4 ms, clock 1 ms fast**
1. Axis: true time minus 990 ms. At true time 1000 the coordinator (G1) receives the commit message and reads TT.now() = [997, 1005]: its clock says 1001, plus or minus 4. G2 and G3 start preparing.
2. G2 logs its prepare record through Paxos with prepare timestamp 1002; G3 uses 1004. Both send their timestamps to G1, which has them all by 1005.
3. G1 picks s = max(1004, 1005 + 1, previous + 1) = 1006 and logs the commit record through Paxos, overlapped with commit wait.
4. TT.after(1006) needs earliest = clock - 4 > 1006. The clock is 1 ms fast, so that is true just after true time 1009: 9 ms after the commit message arrived. Then everyone applies at 1006.

**Safe time.** Any replica, not just the leader, may serve a read at timestamp $t$ if it is up to date at $t$. Each replica tracks

$t_{\text{safe}} = \min(t^{\text{Paxos}}_{\text{safe}},\ t^{\text{TM}}_{\text{safe}})$

- $t^{\text{Paxos}}_{\text{safe}}$ is the timestamp of the highest-applied Paxos write. Writes arrive in timestamp order, so nothing new will appear at or below it.
- $t^{\text{TM}}_{\text{safe}}$ is infinite if no transaction is prepared in this group. Otherwise it is the smallest prepare timestamp among prepared transactions, minus 1: such a transaction may still commit at its prepare timestamp, so the replica cannot vouch for that timestamp or anything later.

**Predict:** In the example, between 1004 and 1009 a replica of G3 has applied everything up to 1004 and holds the transfer as prepared at 1004. A snapshot read arrives at timestamp 1005. Can the replica answer, and will the answer include the transfer?

*Answer:* Not yet. $t^{\text{TM}}_{\text{safe}} = 1004 - 1 = 1003$, so $t_{\text{safe}} = \min(1004, 1003) = 1003 < 1005$ and the read waits. While the transfer is prepared it could still commit at 1004 or 1005, which would belong in the read's snapshot.

Once G3 applies the commit at 1006, the prepared transaction is gone and $t_{\text{safe}}$ moves past 1005. The read proceeds and does **not** include the transfer, because 1006 > 1005.

**Read-only transactions** take no locks. A read-only transaction gets one timestamp $s_{\text{read}}$ and reads at it, at any replica that is up to date. Within a single group, the leader can use $s_{\text{read}}$ = LastTS(), the timestamp of the group's last committed write, if no transaction is prepared there. Across groups Spanner simply uses $s_{\text{read}}$ = `TT.now().latest`, which may wait for safe time to catch up. **Snapshot reads** at a timestamp in the past also run lock-free at any sufficiently up-to-date replica.

The paper also notes a weakness: one prepared transaction holds back $t_{\text{safe}}$ for the whole group, even for reads of unrelated keys. The refinement is to track prepared timestamps per key range in the lock table.

How much does commit wait cost in practice? Spanner's microbenchmarks (paper, Table 3) measured a one-replica write at 14.4 ms with commit wait and 9.4 ms with commit wait disabled, while a read-only transaction took about 1.4 ms. Reads stay cheap because they wait for neither locks nor commit wait.

> **key:** Prepare timestamps are lower bounds on the final commit timestamp. That single fact lets the coordinator pick a timestamp everyone can accept, and lets any replica compute up to which time it may serve reads while a 2PC is still in flight.

**Quiz:** Participants prepared at 2010 and 2017. The coordinator read TT.now() = [2012, 2020] when the commit message arrived, and the last timestamp it assigned was 2015. With integer timestamps, what is the smallest valid commit timestamp?
A. 2017
B. 2018
C. 2020
D. 2021

*Answer:* D. 2021. s must be at least 2017 (the largest prepare timestamp), greater than 2020 (TT.now().latest) and greater than 2015. The smallest integer meeting all three is 2021.

**Quiz:** A replica's highest applied Paxos write is at 3050, and two transactions are prepared in its group with prepare timestamps 3040 and 3047. What is its safe time?
A. 3050
B. 3046
C. 3039
D. 3040

*Answer:* C. 3039. t_TM_safe = min(3040, 3047) - 1 = 3039 and t_Paxos_safe = 3050, so t_safe = min(3050, 3039) = 3039. Reads above 3039 must wait until the transaction prepared at 3040 resolves.

## Lesson 12: Cutting commit latency: one-phase commit and parallel commits

Layer 2PC on top of consensus groups and a commit costs **two rounds of consensus in a row**. CockroachDB's engineering blog spells it out: the writes to each range (CockroachDB's name for a shard, each a Raft group) reach consensus in parallel, but the transaction must wait for all of them before it writes its transaction record as committed, and that record write is a second round of consensus. Their latency model: a transaction takes about twice one consensus write.

The cheapest fix is to avoid 2PC when you can. If all of a transaction's writes land in **one** range, there is nothing to coordinate. CockroachDB calls this the **one-phase commit (1PC) fast path**; Spanner's single-group transactions skip the transaction manager for the same reason.

The blog gives a concrete example of falling off that path. Adding the **first secondary index** to a table used to double insert latency, because the index lives in different ranges than the table, so every insert became a cross-range transaction and lost 1PC. CockroachDB now also buffers a transaction's writes at the gateway node (the node the SQL client is connected to) until commit by default (for explicit transactions at SERIALIZABLE isolation), and the docs note this lets more transactions use the 1PC path, since their writes are sent together.

For transactions that really span ranges, two further ideas remove the second round.

**Transaction pipelining.** Each write creates a **write intent** in its range: a provisional MVCC value that doubles as an exclusive lock, and that points to the transaction's record. Intents are replicated through Raft in the background while the client keeps going; the waiting happens once, at commit.

**Parallel commits.** At COMMIT the coordinator writes the **transaction record** (kept in the range of the first key written) in a new state, **STAGING**, together with the list of writes still in flight. It does not wait for those writes first: the record and the remaining intents replicate in parallel. A transaction counts as committed if either

- its record is STAGING **and** every listed write has succeeded (*implicitly committed*), or
- its record is COMMITTED (*explicitly committed*).

As soon as the coordinator sees every write succeed it tells the client "committed", then marks the record COMMITTED and resolves the intents asynchronously.

**Animation: Parallel commits: one consensus round on the critical path**
1. The client writes Apple and Berry. Each write lays down an intent in its range; replication runs in the background (pipelining), so the client does not wait.
2. At COMMIT the coordinator immediately writes the transaction record as STAGING, listing the in-flight writes. It does not wait for the intents first.
3. All three Raft writes replicate in parallel. Once every one has succeeded the transaction is implicitly committed, so the client is told right away.
4. Asynchronously the coordinator flips the record to COMMITTED and resolves the intents into ordinary values, so later readers need not check anything.

What if the coordinator dies while the record says STAGING? Another transaction that runs into one of its intents looks up the record. The coordinator heartbeats its record, so if the heartbeats are recent the other transaction just waits. If they have stopped, it runs the **transaction status recovery procedure**: check each in-flight write listed in the record. If all of them succeeded, the transaction is committed. If any is missing, CockroachDB uses its **timestamp cache** (an in-memory record of the latest timestamp at which each key was read; a later write to that key is pushed above it) to make sure that write can never succeed later, and then treats the transaction as aborted. Either way it rewrites the record with the result. The team specified the protocol in TLA+ and model-checked it, including coordinator failures.

**Animation: Commit latency vs round trip time: two consensus rounds versus one**
1. Model: one consensus round costs about one round trip. 2PC over Raft waits for two rounds; parallel commits waits for one.
2. CockroachDB measured this with TPC-C's New Order transaction (a standard order-entry benchmark) on three VMs with injected delay: latency grew at twice the rate of the round trip without parallel commits and at the same rate with it.

> **warn:** Parallel commits shortens what the *client* waits for, not how long the locks last. CockroachDB's docs note that resolving intents still takes two rounds of consensus, so heavily contended workloads gain less: the next transaction on a hot key still waits for the intent to be resolved.

**Quiz:** Another transaction finds a STAGING record whose coordinator stopped heartbeating. One of the two listed writes was never replicated. What happens?
A. The transaction is committed, since its record exists
B. The recovering transaction prevents the missing write from ever succeeding (via the timestamp cache) and marks the transaction aborted
C. It waits until the coordinator returns
D. It replays the missing write itself, then commits

*Answer:* B. The recovering transaction prevents the missing write from ever succeeding (via the timestamp cache) and marks the transaction aborted. Implicit commit requires every in-flight write to have succeeded. A missing write means not committed, but the recovery must also make sure that write cannot land later and flip the answer, which is what the timestamp cache is used for.

**Quiz:** Why can a transaction whose writes all fall in one range skip two-phase commit?
A. One range is one Raft group, so a single replicated write can make all of the transaction's changes atomic
B. Because a single range never fails
C. Because single-range transactions are read-only
D. Because the transaction record is optional

*Answer:* A. One range is one Raft group, so a single replicated write can make all of the transaction's changes atomic. Atomic commit is only needed when several independent logs must agree. Within one range there is one log, and one consensus write can commit everything at once.

## Lesson 13: Across systems: XA, prepared transactions and sagas

Everything so far happened inside one database product. Sometimes a transaction spans two **different** systems, say two PostgreSQL servers, or a database and a message broker. The standard answer is **X/Open XA**, an interface between an external *transaction manager* and *resource managers*. PostgreSQL's docs say it follows the XA model (without some less used parts) and provides the participant side: `PREPARE TRANSACTION`, `COMMIT PREPARED`, `ROLLBACK PREPARED`, and the `pg_prepared_xacts` view.

The same docs are blunt: `PREPARE TRANSACTION` is not meant for applications; unless you are writing a transaction manager you probably should not use it, and the feature is disabled by default (`max_prepared_transactions = 0`). All the blocking from lesson 4 applies, now with the coordinator living in some other product.

And sometimes you cannot or should not use 2PC at all: the steps belong to different companies or teams, an external payment API offers no prepare step, or the work lasts minutes or days and nobody can hold locks that long. MIT's 6.5840 notes observe that 2PC is usually used only within a single small domain: not between banks, not between airlines, not over the wide area.

Hector Garcia-Molina and Kenneth Salem's **sagas** (SIGMOD 1987) were designed for such long-lived transactions. A saga is a sequence of ordinary local transactions $T_1, T_2, \dots, T_n$, each with a **compensating transaction** $C_i$ that semantically undoes $T_i$. The system guarantees that either all of $T_1 \dots T_n$ run, or $T_1 \dots T_j$ run followed by $C_j \dots C_1$.

**Animation: An order saga whose third step fails**
1. T1: the payment service charges the card in its own local transaction, which commits immediately.
2. T2: the inventory service reserves the items and commits. Other orders can already see the lower stock.
3. T3: shipping cannot book a courier for this address and fails.
4. Compensate in reverse order: C2 releases the reservation, C1 refunds the card. Each compensation is a new forward transaction, not a rollback.

Sagas give up **isolation**. The paper says so directly: other transactions may see the effects of a partial saga, and when a compensation runs, nothing notifies or aborts the transactions that saw $T_i$'s results. In the order example, another customer may have been told an item was out of stock while it was only reserved for an order that later failed.

Compensation is also *semantic*, not physical. The paper's airline example: if $T_i$ reserved a seat, $C_i$ cancels it by subtracting one from the reservation count and running its checks. It cannot write back the old seat count, because other transactions may have changed it in between.

A saga runner must not lose track of where it is, so each step's local commit and the record of "send the next step" must be atomic. The usual building block is the **transactional outbox**: write the business change and an outgoing event row in one local transaction, and let a relay publish the event. The *Online data migration (dual-write and backfill)* course covers the outbox mechanism. The *Database System Concepts* slides describe the same idea as persistent messaging and note the same tradeoff: no blocking, but intermediate states are visible.

> **key:** Choose by the guarantee you need. Inside one distributed database, real distributed transactions (2PC over replicated groups) give atomicity and isolation. Across ownership boundaries, sagas give eventual all-or-compensated outcomes, without isolation, and every step must be designed so its partial results are acceptable to others.

**Quiz:** A saga books a flight seat (T1), then fails to book the hotel (T2). Which of these does the saga model guarantee?
A. Nobody else ever saw the seat as taken
B. T1's effects are undone by running the compensation C1, which cancels the seat
C. The seat count is restored to exactly its old value
D. The hotel booking is retried until it succeeds

*Answer:* B. T1's effects are undone by running the compensation C1, which cancels the seat. A saga guarantees that a partial run is followed by compensations in reverse order. It does not hide the partial state from others, and compensation is a semantic undo (cancel the seat), not a restore of the old value.

**Quiz:** A team enables `max_prepared_transactions` and calls `PREPARE TRANSACTION` from their application, without any transaction manager tracking the prepared ids. What is the main risk?
A. Forgotten prepared transactions keep their locks and block VACUUM until someone commits or rolls them back
B. The prepared transactions are lost on restart
C. PostgreSQL rejects the command inside a BEGIN block
D. Other sessions can read the uncommitted changes

*Answer:* A. Forgotten prepared transactions keep their locks and block VACUUM until someone commits or rolls them back. Prepared transactions survive restarts by design (lesson 4 showed it). Without a manager that finishes them, they sit holding locks and the oldest transaction horizon, which is why PostgreSQL disables the feature by default.

## Lesson 14: Lab: crash a toy 2PC and a toy Percolator

Time to break things. This lab has two small Python programs (standard library only, Python 3.10 or later). The first is a 2PC coordinator and two participants with crash points injected at the two interesting moments. The second is a Percolator store in dictionaries, with a client that dies mid-commit and readers that clean up after it.

Both are simplifications: there is no network or disk, a dictionary assignment stands for a forced log write or a Bigtable row transaction, and the Percolator readers clean up immediately instead of first checking that the lock's owner is dead.

```
class Crash(Exception): pass

class Participant:
    def __init__(s, name):
        s.name, s.log, s.locked = name, [], False
    def prepare(s, tid):
        s.locked = True                       # keep locks until the outcome
        s.log.append(("prepare", tid))        # forced before voting YES
        return "YES"
    def finish(s, tid, outcome):
        s.log.append((outcome, tid)); s.locked = False
    def state(s):
        return s.log[-1][0] if s.log else "working"

class Coordinator:
    def __init__(s): s.log = {}               # tid -> decision (stable storage)
    def run(s, tid, parts, crash_at=None):
        votes = [p.prepare(tid) for p in parts]
        if crash_at == "after_votes": raise Crash
        s.log[tid] = "commit" if all(v == "YES" for v in votes) else "abort"
        if crash_at == "after_decision": raise Crash
        for p in parts: p.finish(tid, s.log[tid])
    def inquire(s, tid):                      # presumed abort: no record means abort
        return s.log.get(tid, "abort")
```
*lab_2pc.py: participants log a prepare record and keep locks; the coordinator logs its decision and answers inquiries with presumed abort.*

```
from lab_2pc import Participant, Coordinator, Crash

for crash_at in [None, "after_votes", "after_decision"]:
    a, b, tc = Participant("A"), Participant("B"), Coordinator()
    try:
        tc.run("t1", [a, b], crash_at)
    except Crash:
        print(f"{crash_at}: coordinator down, A={a.state()} B={b.state()},"
              f" locks held={a.locked and b.locked}")
        # The coordinator restarts with its log; prepared participants ask it.
        for p in (a, b):
            if p.state() == "prepare":
                p.finish("t1", tc.inquire("t1"))
    print(f"{crash_at}: final A={a.state()} B={b.state()}")
```
*lab_2pc_run.py: run the protocol three times, crashing the coordinator at a different point each time.*

**Predict:** Before running it: for `after_votes` (both voted YES, no decision logged) and `after_decision` (commit logged, nobody told), what will each participant end up with once the coordinator restarts?

*Answer:* `after_votes`: both participants sit prepared with locks held. On restart the coordinator has no record of t1, so under presumed abort it answers **abort**, and both abort. Safe: nobody can have committed.

`after_decision`: also both prepared and blocked, but now the coordinator's log says commit, so both **commit**. In both cases the participants could do nothing useful while the coordinator was down.

```
None: final A=commit B=commit
after_votes: coordinator down, A=prepare B=prepare, locks held=True
after_votes: final A=abort B=abort
after_decision: coordinator down, A=prepare B=prepare, locks held=True
after_decision: final A=commit B=commit
```
*Real output of python3 lab_2pc_run.py.*

Now Percolator. `lab_perc.py` holds the three columns as dictionaries keyed by (key, timestamp), plus `get` and `prewrite` following the paper's pseudocode. `lab_perc2.py` adds lazy cleanup and a `transfer` that can crash right after committing the primary. The oracle starts at 5, so the timestamps come out exactly as in the paper's Figure 4.

```
import itertools
oracle = itertools.count(5)                    # strictly increasing timestamps
data, lock, write = {}, {}, {}                 # (key, ts) -> value; each op on one key is "a row txn"

def latest(col, key, lo, hi):
    ts = [t for (k, t) in col if k == key and lo <= t <= hi]
    return max(ts) if ts else None

def get(key, start):
    while True:
        lt = latest(lock, key, 0, start)
        if lt is None: break
        cleanup(key, lt)                       # assume the lock owner died
    wt = latest(write, key, 0, start)
    return None if wt is None else data[(key, write[(key, wt)])]

def prewrite(key, val, start, primary):
    if latest(write, key, start, 10**9) is not None: return False
    if latest(lock, key, 0, 10**9) is not None: return False
    data[(key, start)] = val; lock[(key, start)] = primary
    return True

def commit_key(key, start, commit):
    write[(key, commit)] = start; del lock[(key, start)]
```
*lab_perc.py: storage, reads and prewrite.*

```
from lab_perc import *
import lab_perc as P

def cleanup(key, start):
    pk = lock[(key, start)]
    committed = [c for (k, c), s in write.items() if k == pk and s == start]
    if committed:                              # primary has a write record: roll forward
        commit_key(key, start, committed[0]); print(f"  roll forward {key}@{start}")
    else:                                      # primary still locked (or gone): roll back
        lock.pop((pk, start), None)            # erase the primary first
        lock.pop((key, start), None); print(f"  roll back {key}@{start}")
P.cleanup = cleanup

def transfer(writes, crash_after_primary=False):
    start = next(oracle); (pk, _), *rest = writes
    for k, v in writes:
        if not prewrite(k, v, start, pk): return "conflict"
    c = next(oracle)
    if (pk, start) not in lock: return "aborted by cleanup"
    commit_key(pk, start, c)                   # the commit point
    if crash_after_primary: return f"crashed after primary, start={start} commit={c}"
    for k, _ in rest: commit_key(k, start, c)
    return f"committed start={start} commit={c}"
```
*lab_perc2.py: cleanup decides roll forward or roll back by looking at the primary; transfer is the client side of commit.*

**Animation: lab_perc_run.py, with its real output**
1. Load Bob 10 and Joe 2 with start timestamp 5 and commit timestamp 6, as in the paper.
2. The transfer prewrites both keys at 7, commits the primary at 8 and crashes. Joe's lock is stranded, but the transaction is committed.
3. A reader at 9 finds Joe's lock, sees the primary's write record and rolls Joe forward. It reads the new balances.
4. A second client prewrites both keys at 10, then dies before committing anything.
5. The reader at 11 finds Bob's primary lock still there: not committed, so roll back. Joe's lock then points at a primary with no lock and no write record: roll back too. The old balances survive.

Exercises, in rising difficulty:

1. Add a third participant to the 2PC toy that votes NO, and check that nobody commits whatever the crash point.
2. Add a `wall_time` to each Percolator lock and make `cleanup` skip locks younger than a threshold. Show that a live but slow client can still commit.
3. In the toy, prewrite a secondary before the primary and crash in between. What does a reader that finds the secondary lock do? This is the case TiKV's parallel prewrite must handle.
4. Make `transfer` request its commit timestamp *before* prewriting. Construct a reader whose snapshot then misses a committed write (lesson 8's argument, broken).

**Quiz:** In the second Percolator scenario, why are both locks rolled back rather than rolled forward?
A. Because the reader's timestamp 11 is larger than the lock's 10
B. Because the primary (Bob) still had its lock and no write record, so the transaction had not reached its commit point
C. Because rolling forward is only allowed for the primary
D. Because the oracle restarted

*Answer:* B. Because the primary (Bob) still had its lock and no write record, so the transaction had not reached its commit point. The decision always comes from the primary. A lock still on the primary means the commit point was never reached, so every lock of that transaction must be rolled back.

**Quiz:** Setting aside the missing network and disk, which simplification in the toy Percolator would cause real harm in production?
A. Using dictionaries instead of Bigtable
B. Starting the oracle at 5
C. Printing each cleanup
D. Cleaning up any lock immediately, without checking that its owner is dead, which would abort live transactions constantly

*Answer:* D. Cleaning up any lock immediately, without checking that its owner is dead, which would abort live transactions constantly. Cleanup of a live transaction's lock is safe (the primary decides the race) but forces that transaction to abort. Percolator only cleans locks whose owner seems dead (no Chubby token) or stuck (old wall time).

## Sources

- [Gray and Lamport: Consensus on Transaction Commit (arXiv cs/0408036)](https://arxiv.org/abs/cs/0408036)
- [Mohan, Lindsay, Obermarck: Transaction Management in the R* Distributed DBMS (TODS 1986)](https://www.cs.cmu.edu/~natassa/courses/15-823/F02/papers/p378-mohan.pdf)
- [Skeen: Nonblocking Commit Protocols (SIGMOD 1981)](https://www.cs.cornell.edu/courses/cs614/2004sp/papers/Ske81.pdf)
- [Peng and Dabek: Large-scale Incremental Processing Using Distributed Transactions and Notifications (OSDI 2010)](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Peng.pdf)
- [Corbett et al.: Spanner, Google's Globally-Distributed Database (OSDI 2012)](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf)
- [Garcia-Molina and Salem: Sagas (SIGMOD 1987)](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
- [MIT 6.5840 lecture notes: Distributed Transactions](https://pdos.csail.mit.edu/6.824/notes/l-2pc.txt)
- [Database System Concepts slides, ch. 18: Concurrency Control](https://www.db-book.com/slides-dir/PDF-dir/ch18.pdf)
- [Database System Concepts slides, ch. 23: Parallel and Distributed Transaction Processing](https://www.db-book.com/slides-dir/PDF-dir/ch23.pdf)
- [CockroachDB docs: Transaction Layer](https://www.cockroachlabs.com/docs/stable/architecture/transaction-layer)
- [Cockroach Labs blog: Parallel Commits](https://www.cockroachlabs.com/blog/parallel-commits/)
- [TiKV deep dive: Percolator](https://tikv.org/deep-dive/distributed-transaction/percolator/)
- [TiKV deep dive: Optimized Percolator](https://tikv.org/deep-dive/distributed-transaction/optimized-percolator/)
- [PostgreSQL docs: PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)
- [PostgreSQL docs: Two-Phase Transactions](https://www.postgresql.org/docs/current/two-phase.html)
- [PostgreSQL docs: Resource Consumption (max_prepared_transactions)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [TiDB docs: System variables (tidb_enable_async_commit, tidb_enable_1pc)](https://docs.pingcap.com/tidb/stable/system-variables/)
