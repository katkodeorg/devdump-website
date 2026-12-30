# Raft and Paxos consensus

How replicas agree on one log: majority quorums, Paxos, Raft elections, replication and safety, a Raft you build, snapshots, reads, membership, performance, and the wider Paxos family.

Storage, I/O and distributed · Advanced · 12 lessons · about 168 minutes · https://devdump.katkode.com/courses/raft-paxos-consensus

Why it matters: Consensus is how replicas achieve linearizable logs.

Prerequisites: [Consistency models: from linearizable to eventual](https://devdump.katkode.com/courses/consistency-models.md)

## What you will learn

- Explain why any two majorities overlap and how many failures a cluster of n servers tolerates
- Trace a Paxos run, name the value a proposer must adopt after phase 1, and argue why a chosen value never changes
- Walk through a Raft election and explain why randomized timeouts prevent repeated split votes
- Compute a Raft leader's commitIndex from matchIndex values and spot the older-term commit trap
- Build a small Raft simulation and show which persisted state and commit rule its safety checker depends on
- Decide when a leader sends InstallSnapshot and compute a safe lease expiry for lease-based reads
- Explain the single-server membership bug and its fix, and why Pre-Vote needs CheckQuorum under partial partitions
- Check a Flexible Paxos quorum pair and say how EPaxos and Viewstamped Replication differ from Raft

## Lesson 1: Why replicas need consensus, and why majorities work

From the consistency models course you know the goal: a replicated service that looks **linearizable**, as if one copy executed each operation at a single instant. The standard way to build that is a **replicated state machine**: every server keeps a **log** (an ordered list of commands) and feeds it to a deterministic **state machine**. If every log holds the same commands in the same order, every replica computes the same state and the same outputs.

Keeping those logs identical while servers crash and messages get lost is the job of a **consensus algorithm**. This course covers the two you will meet most: Paxos and Raft.

**Animation: A replicated state machine on three servers**
1. Each server has three parts: a consensus module, a log of commands, and a deterministic state machine (for example a key-value map). A client sends the command SET x=5 to the server acting as leader.
2. The consensus module appends the command to its own log and sends it to the other servers, which append it to theirs. The goal: every log holds the same commands in the same order.
3. Once the entry is safely stored on a majority it is committed, and each server applies it to its state machine in log order. Same inputs in the same order give the same state everywhere.
4. If S3 crashes, S1 and S2 are still a majority (2 of 3), so the cluster keeps accepting commands. When S3 comes back, the leader brings its log up to date.

Why not something simpler?

- **One server.** It is consistent, but when it fails the service stops (Leslie Lamport, who invented Paxos, starts the section on choosing a value in Paxos Made Simple with exactly this single acceptor, one server that decides alone, and rejects it for this reason).
- **Write to every replica.** Safe, but one crashed replica blocks every write.
- **Primary plus backup with a failover timeout.** The backup cannot tell a crashed primary from a slow network. If it takes over while the old primary is alive but cut off, both accept writes.

**Predict:** A primary and its backup lose contact. After 3 seconds the backup promotes itself. The old primary was not dead: a switch had failed and two clients can still reach it. What happens to the data?

*Answer:* You get **split brain**, as in the *Replication and quorums* course: two primaries each accept writes that the other never sees, so the replicas diverge and no ordering of the two histories is linearizable. A timeout can only *suspect* a failure, never prove one. A correct protocol must stay safe even when its failure guesses are wrong.

The fix used by both Paxos and Raft is the **majority quorum**: a decision counts only once more than half of the servers have recorded it. Any two majorities of the same set share at least one server, so two conflicting decisions can never both collect a majority. The reason is counting: each majority has more than half of the n servers, so two of them together name more than n servers, and with only n to go around at least one server must be in both. That shared server acts as a witness that carries information from one decision to the next.

$$
q = \left\lfloor \tfrac{n}{2} \right\rfloor + 1, \qquad f = n - q = \left\lfloor \tfrac{n-1}{2} \right\rfloor, \qquad n = 2f + 1
$$
*Quorum size q is half of n rounded down, plus 1: the smallest count above half. Two quorums hold 2q servers, more than n, so they overlap. f is n minus q, the servers that may fail while a quorum is still up. So tolerating f failures takes at least 2f plus 1 servers, and an even count never helps.*

**Animation: Majority size and failures tolerated by cluster size**
1. Majority (quorum) size $q = \lfloor n/2 \rfloor + 1$. Every decision needs this many servers to answer, so q grows by one every two servers.
2. Failures tolerated $f = n - q$: the cluster keeps working as long as a majority is up. Going from 3 to 4 or from 5 to 6 servers adds cost but no extra fault tolerance.

> **warn:** An even cluster is not more fault tolerant than the odd one below it. Four servers need 3 for a majority and still survive only 1 failure, and a 2 to 2 network split leaves neither side able to decide. The Raft paper calls five servers typical: it tolerates two failures.

The model both algorithms assume (Lamport states it explicitly): servers may run at any speed, crash, and restart with their stable storage (disk or flash that survives a crash) intact; messages may be delayed, duplicated, or lost, but not corrupted. There are no malicious (Byzantine) servers. The name comes from Lamport's Byzantine Generals problem, in which some generals may lie; tolerating liars needs other protocols with more servers (3f plus 1 instead of 2f plus 1).

In that model, *safety*, meaning nothing bad ever happens (no two servers decide differently), must never depend on timing. Timeouts are allowed to decide only *liveness*, meaning whether the system makes progress. The Fischer, Lynch and Paterson impossibility result (1985, named after its three authors) proves that when messages can take arbitrarily long, no deterministic algorithm can guarantee to reach agreement if even one process may crash, because a slow server cannot be told apart from a dead one. So, as Lamport notes, reliably electing a leader needs randomness or real time such as timeouts.

> **key:** Majorities intersect. Every safety argument in Paxos and Raft comes down to one server that sat in both quorums and remembered what it saw.

**Quiz:** A 5-server cluster is split by a network failure into a group of 2 servers and a group of 3. Which side can still commit new commands?
A. Both sides, and they reconcile later
B. Only the side with 3 servers
C. Only the side that holds the current leader
D. Neither side until the network heals

*Answer:* B. Only the side with 3 servers. Committing needs a majority of the full cluster, which is 3 of 5. Only the 3-server side has one. If the old leader is on the 2-server side, it can keep accepting requests but can never commit them; the 3-server side elects a new leader and keeps going.

**Quiz:** You run a 3-server cluster and add a fourth server for extra safety. How many simultaneous server failures can the cluster now survive while staying available?
A. 1, the same as before
B. 2, one more than before
C. 3, since one server is enough to serve reads
D. 0, because 4 cannot form a majority

*Answer:* A. 1, the same as before. With n = 4 the majority is 3, so only 1 server may be down. You added replication cost (one more copy on every write) without improving availability. Go to 5 servers to tolerate 2 failures.

## Lesson 2: Paxos: choosing one value with prepare and accept

Lamport's **Paxos** (described plainly in *Paxos Made Simple*, 2001) first solves a narrower problem: a group must **choose a single value**. This one-decision version is called single-decree Paxos: Lamport's original paper told the algorithm as the story of a parliament on the Greek island of Paxos passing decrees. The safety rules are: only a proposed value can be chosen, only one value is chosen, and no one learns a value unless it really was chosen.

There are three roles. **Proposers** suggest values, **acceptors** vote on them, and **learners** find out the result (unrelated to etcd's learners in lesson 9). One process usually plays all three. A **proposal** is a pair (number n, value v); proposers draw numbers from disjoint sets (for example, one proposer uses only odd numbers and another only even ones) so no two proposals share a number. A value is **chosen** when one proposal carrying it has been accepted by a majority of acceptors.

Why two phases? If an acceptor simply accepted the first value it heard, two proposers could split the acceptors and nothing would reach a majority. So acceptors must be able to accept several proposals, and then the danger is that a later proposal carries a different value after one was already chosen.

Lamport's key invariant: **if a proposal with value v is chosen, every higher-numbered proposal that is issued also has value v.** To keep it, a proposer first asks a majority what they have accepted (phase 1, prepare) and extracts a promise that they will not accept anything numbered lower. Only then does it ask them to accept (phase 2). Each phase is a request and its replies, labeled a and b: 1a is the prepare request, 1b the promises, 2a the accept request and 2b the acceptances.

**Animation: Single-decree Paxos: a second proposer must adopt X**
1. Phase 1a. P1 picks proposal number 1 and sends prepare(1) to a majority, A1 and A2. It is asking: promise to ignore anything numbered below 1, and tell me what you already accepted.
2. Phase 1b. Neither acceptor has accepted anything, so both promise and report none. A majority of promises lets P1 propose any value it likes.
3. Phase 2a/2b. P1 sends accept(1, X). A1 and A2 accept it. Proposal 1 is now accepted by a majority of 3 acceptors, so the value X is chosen, even though no one has been told yet.
4. P2 wakes up wanting value Y. It picks a higher number, 2, and sends prepare(2) to A2 and A3, a different majority.
5. A2 promises but reports that it accepted (1, X). A3 reports none. The two majorities {A1, A2} and {A2, A3} overlap in A2, and A2 carries the news.
6. The rule forces P2 to propose the value of the highest-numbered accepted proposal it heard about, which is X, not its own Y. Proposal 2 is accepted with value X, so the chosen value never changes.
7. A late accept(1, X) from P1 reaches A3. A3 promised not to accept anything below 2, so it ignores it. Promises are what make old, delayed messages harmless.

**Predict:** Pause at the scene where P2 sends prepare(2). P2 wants value Y and has never heard of X. After the promises from A2 and A3 arrive, which value is P2 allowed to propose?

*Answer:* **X.** A2's promise reports that it accepted (1, X). The rule says: propose the value of the highest-numbered accepted proposal among the promises, and only if none was reported may you pick your own. Because the majority P2 contacted must overlap the majority that chose X, P2 is guaranteed to hear about X.

**Animation: Acceptor state during the same run**
1. Each acceptor stores just two things on stable storage: the highest prepare number it has answered, and the highest-numbered proposal it has accepted. All start empty.
2. After prepare(1): A1 and A2 have promised 1. A3 never heard from P1.
3. After accept(1, X): A1 and A2 hold 1:X. Two of three acceptors means X is chosen.
4. After prepare(2): A2 and A3 promise 2. A2 still holds 1:X and reports it in its promise.
5. After accept(2, X): A2 and A3 hold 2:X. Different proposal numbers, same value. A3 later ignores accept(1, X) because 1 is below its promise of 2.

```
promised = 0        # highest prepare number answered
accepted = None     # (n, v) of highest accepted proposal

def on_prepare(n):
    global promised
    if n > promised:
        promised = n
        return ("promise", n, accepted)
    return None     # ignore; may tell the proposer to give up

def on_accept(n, v):
    global promised, accepted
    if n >= promised:   # not promised to a higher number
        promised = n
        accepted = (n, v)
        return ("accepted", n, v)
    return None

def choose_value(promises, my_value):
    # proposer, after promises from a majority
    prior = [a for (_, _, a) in promises if a is not None]
    if prior:
        return max(prior)[1]   # value of highest-numbered one
    return my_value
```
*An acceptor in single-decree Paxos (Python sketch). Both variables must be written to stable storage before replying.*

> **key:** A Paxos proposer is not free to pick its value. After phase 1 it must adopt the value of the highest-numbered proposal any acceptor in its majority reports. That single rule is what keeps a chosen value from ever changing.

**Why the rule keeps a chosen value fixed.** Lamport proves the invariant by induction on proposal numbers. Suppose value v was chosen with number m, so some majority C accepted (m, v). Take a later proposal n, and assume every proposal numbered m to n minus 1 that was issued carries v. Proposal n's proposer collected promises from a majority S. S and C share an acceptor. That acceptor accepted (m, v) while its promise was still at most m, so it promised n afterwards and reported an accepted proposal numbered at least m. Every proposal any member of S reports is numbered below n, so the highest one reported lies between m and n minus 1 and, by the assumption, carries v. The proposer must adopt it, so proposal n carries v as well.

In the run above: m = 1, v = X, C = {A1, A2}, S = {A2, A3}. The shared acceptor A2 reports 1:X, so proposal 2 carries X. A proposal 3 is covered by the same step, now using both 1 and 2.

**Predict:** A third proposer P3 sends prepare(3) after the run above. A2 is down, so P3 hears from A1 (accepted 1:X) and A3 (accepted 2:X). Which promise decides P3's value, and could P3 propose its own value Z?

*Answer:* **A3's report (2, X) decides it**, being the highest-numbered, and A1's 1:X agrees anyway. P3 could pick Z only if no acceptor in its majority reported an accepted proposal. That cannot happen here: every majority of three acceptors overlaps {A1, A2}, the majority that chose X, and any member of that set that answers prepare(3) had already accepted X.

A randomized check agrees. A small simulation (5 acceptors, 3 dueling proposers, random loss and reordering of messages) ran 2000 seeds. With the adoption rule, 1989 runs chose a value and none chose two different values. With the rule removed, so that each proposer always sends its own value, 1030 of the 2000 runs chose two different values.

Safety holds no matter how messages are lost or reordered, but **progress is not guaranteed**. Two proposers can keep pre-empting each other with ever higher numbers, as below. This is called livelock: both keep working, but nothing is ever decided. Lamport's remedy is to elect one **distinguished proposer** (a leader) that alone issues proposals; the election can use timeouts because a wrong election only costs progress, never safety.

**Animation: Dueling proposers can livelock forever**
1. P1 completes phase 1 with number 1. Before its accept requests arrive, P2 completes phase 1 with number 2.
2. P1's accept(1) is ignored because acceptors promised 2. P1 retries with prepare(3), which makes P2's accept(2) fail in turn.
3. The pattern can repeat forever: nothing unsafe happens, but nothing is ever chosen. Simplified: blocks show order, not exact timing; a real duel needs uneven message delays. Lamport's fix is a single distinguished proposer.

**Multi-Paxos** turns this into a replicated log: run one Paxos instance per log slot, with the leader as the only proposer. A new leader runs phase 1 once for all unfinished slots with a single message. After that, each new command needs only phase 2, a single round trip to a majority, which Lamport notes is the minimum possible cost. Because the leader may have several slots in flight, a crash can leave **gaps**, which the next leader fills with no-ops: commands that do nothing to the state.

**Animation: Multi-Paxos: a new leader fills the gaps (Lamport's example)**
1. One Paxos instance per log slot. A new leader knows the commands chosen in instances 1 to 134, 138 and 139. Slots 135 to 137 and 140 onward are unknown to it.
2. It runs phase 1 for 135 to 137 and every instance above 139 at once, with one short message using one proposal number. Replies pin down values for 135 and 140; the rest are unconstrained.
3. It runs phase 2 for 135 and 140, and fills 136 and 137 with no-op commands that leave the state unchanged, so 138 to 140 do not wait for future client commands.
4. Commands 1 to 140 are chosen and can be executed in order. The next client command becomes 141 and needs only phase 2: one round trip to a majority.

**Quiz:** An acceptor has promised 5 and has accepted proposal (3, X). It now receives accept(4, Y). What does it do?
A. Accepts (4, Y) because 4 is greater than 3
B. Replaces its value with Y but keeps number 3
C. Ignores the request because it promised not to accept anything numbered below 5
D. Accepts it only if Y equals X

*Answer:* C. Ignores the request because it promised not to accept anything numbered below 5. The acceptor may accept proposal n only if it has not answered a prepare with a number greater than n. It answered prepare(5), so any proposal numbered below 5 is ignored, whatever its value. The comparison is with the promise, not with the last accepted number.

**Quiz:** A proposer finished phase 1 with number 7. Promises: A1 accepted (2, X), A2 accepted (4, Y), A3 accepted nothing. Which value must it send in accept(7, ?)
A. X, because it was accepted first
B. Its own value, because no value had a majority
C. Either X or Y, whichever it prefers
D. Y, the value of the highest-numbered accepted proposal

*Answer:* D. Y, the value of the highest-numbered accepted proposal. The rule picks the value of the highest-numbered proposal among the replies, here (4, Y). Y might already be chosen through a majority this proposer did not contact; (2, X) was never chosen: if it had been, every higher-numbered proposal issued, including (4, Y), would carry X.

## Lesson 3: Raft leader election: terms, votes and randomized timeouts

**Raft** (Ongaro and Ousterhout, 2014) was designed with understandability as the main goal. It splits consensus into three parts: **leader election**, **log replication**, and **safety**. It also uses a *strong leader*: log entries only flow from the leader to the others, and the leader decides where each command goes. Paxos treats leadership as an optimization; in Raft it is part of the protocol.

Time is divided into **terms**, numbered with consecutive integers. Each term starts with an election and has at most one leader. A term is the epoch of the replication course, and acts as a logical clock, a counter that orders events without reading real time: every server stores `currentTerm`, every RPC (remote procedure call: a request message that expects a reply) carries the sender's term, and:

- if a server sees a higher term, it adopts it and becomes a follower;
- if it receives a request with a lower term, it rejects it.

Raft needs only two RPCs for its core: **RequestVote** (sent by candidates) and **AppendEntries** (sent by leaders, both to replicate entries and, when empty, as a heartbeat, a periodic message that tells followers the leader is still alive).

**Animation: Raft server states and transitions**
1. Every server starts as a follower. Followers are passive: they only answer RPCs from leaders and candidates.
2. If a follower hears nothing from a leader for an election timeout, it becomes a candidate: it increments its term, votes for itself, and asks everyone else for votes.
3. A candidate with votes from a majority of the full cluster becomes leader and starts sending heartbeats. If its timeout expires with no winner, it stays candidate and starts a new election in a new term.
4. Any server that sees a higher term in any message adopts that term and becomes a follower. This is how a stale leader or candidate steps down.

**Election rules.** A follower resets its election timer whenever it gets AppendEntries from the current leader or grants a vote. If the timer expires, it increments `currentTerm`, becomes a candidate, votes for itself, and sends RequestVote to every other server in parallel. Then one of three things happens: it gets votes from a majority and becomes leader; it receives AppendEntries from a leader whose term is at least its own and steps back to follower; or the timeout passes with no winner and it starts another election in the next term.

Each server grants at most one vote per term, first come first served (lesson 5 adds one more condition).

**Animation: A leader election in a 5-server cluster**
1. S1, leader of term 1, crashes. Heartbeats stop. Each follower's randomized election timer keeps running.
2. S3's timer fires first. It increments its term to 2, votes for itself, persists that vote, and sends RequestVote(term 2) to all four others. The one to S1 is lost.
3. S2 and S4 have not voted in term 2 and S3's log is at least as up to date as theirs, so each grants its vote and resets its own timer. With its own vote S3 has 3 of 5: a majority.
4. S5's vote arrives later. It changes nothing: S3 already won. At most one server can win term 2, because each server votes once per term and two majorities would need a shared voter.
5. S3 immediately sends heartbeats (AppendEntries with no entries) to assert its authority and keep the followers' timers from firing.
6. When S1 restarts, its first contact carries term 2. S1 sees a higher term than its own, adopts term 2, and becomes a follower of S3.

> **warn:** `currentTerm`, `votedFor` (the candidate this server voted for in the current term) and the log must reach stable storage *before* a server answers an RPC. If a server voted, crashed, and forgot its vote, it could vote again in the same term for a different candidate, and two leaders could be elected for one term.

**What must survive a crash.** Figure 2 of the paper splits a server's state in two.

- **Persistent** on every server, written to stable storage before answering any RPC: `currentTerm`, `votedFor` and the log.
- **Volatile** on every server: `commitIndex` (highest entry known to be committed) and `lastApplied` (highest entry applied to the state machine). Both restart at 0.
- **Volatile on leaders**, rebuilt after every election: `nextIndex` and `matchIndex` for each follower (lesson 4).

**Predict:** A server restarts with its persistent state intact but with commitIndex and lastApplied reset to 0. Can it apply a wrong command or lose a committed entry?

*Answer:* **No.** It simply does not know yet which entries are committed, so it applies nothing new. The next AppendEntries carries `leaderCommit` and it catches up; if it becomes leader itself, it learns the commit point by committing an entry from its own term. Forgetting `votedFor` or log entries is different: those are promises other servers already relied on, as the lab in lesson 6 demonstrates.

**Predict:** With 5 servers and a fixed (not random) election timeout, the leader dies. What usually happens next, and why?

*Answer:* All followers last heard the same heartbeat, so their timers expire at nearly the same moment. Several become candidates, each votes for itself, and the votes split so nobody reaches 3. The next election starts in lockstep too, so the split can repeat. **Randomness breaks the symmetry.**

**Animation: Fixed timeouts split the vote; random ones do not**
1. Leader S1 dies at t = 0. With the same fixed 150 ms timeout, S2 to S5 all become candidates at once, each votes for itself, and no one reaches 3 votes. The term ends with no leader.
2. With fixed timeouts the next round fires in lockstep again, so the split can repeat. The Raft authors measured elections taking over 10 seconds with no randomness.
3. Now each timer is drawn from 150 to 300 ms: here 210, 162, 245 and 281. S3 fires first, and its RequestVotes arrive long before anyone else's timer ends.
4. S3 wins with 3 votes by about 172 ms and starts heartbeats, which reset the other timers before they fire. Simplified: one round trip assumed to take about 10 ms.

Raft picks each election timeout at random from a fixed interval, for example 150 to 300 ms, and draws a fresh one at the start of each election. Usually one server times out alone, wins, and sends heartbeats before anyone else fires. In the paper's measurements on a 5-server cluster, adding just 5 ms of randomness cut the median downtime to 287 ms; with 50 ms of randomness the worst case over 1000 trials was 513 ms; and with 12 to 24 ms timeouts a leader was elected in 35 ms on average.

**Quiz:** Server S2 is a follower with currentTerm 4. It receives RequestVote from S4 for term 3. What does S2 do?
A. Grants the vote if it has not voted yet in term 3
B. Rejects it and replies with term 4, so S4 learns it is behind
C. Becomes a candidate for term 5
D. Adopts term 3 and grants the vote

*Answer:* B. Rejects it and replies with term 4, so S4 learns it is behind. Any request with a stale term is rejected, and the reply carries the responder's current term. When S4 sees term 4 it updates its term and returns to follower. Terms never go backward.

**Quiz:** Candidate S3 (term 7) is waiting for votes when it receives AppendEntries from S5 claiming to be leader of term 7. What should S3 do?
A. Recognize S5 as leader and return to follower state
B. Reject it, since S3 started its election first
C. Increment to term 8 and continue the election
D. Keep collecting votes; the server with more votes wins

*Answer:* A. Recognize S5 as leader and return to follower state. If the leader's term is at least as large as the candidate's term, the candidate accepts the leader as legitimate and steps down. S5 must already have a majority for term 7, so S3 cannot also win term 7.

## Lesson 4: Raft log replication: AppendEntries, nextIndex and commit

Once elected, the leader serves clients. For each command it appends a **log entry** holding the command, the **term** in which the leader received it, and its **index** (position, starting at 1). It then sends AppendEntries to every follower in parallel. An entry is **committed** once the leader that created it has stored it on a majority; committed entries are durable and will eventually be applied by every available state machine. The leader then applies the entry and replies to the client. It keeps retrying followers that did not answer, indefinitely. Every server tracks **commitIndex**, the highest log index it knows is committed, and the leader puts its own in every AppendEntries as the **leaderCommit** field, which is how followers learn what they may apply.

**Animation: Replicating one command in a 3-server cluster**
1. The client sends SET x=5 to the leader. S1 appends it to its log as entry 4 with term 2. Nothing is committed yet: the entry exists on one server only.
2. S1 sends AppendEntries to both followers in parallel. Each carries prevLogIndex 3 and prevLogTerm 2 (the index and term of the entry just before the new one), the new entry, and leaderCommit 3.
3. S2 finds an entry at index 3 with term 2, so the check passes. It appends entry 4, persists it, and replies success. S3's reply is lost in the network.
4. Entry 4 is now stored on S1 and S2: 2 of 3 is a majority and the entry is from the current term, so S1 sets commitIndex to 4, applies x=5, and answers the client.
5. The next AppendEntries tells followers leaderCommit 4, so they apply entry 4 too. S1 keeps retrying S3 until it confirms; the retry is harmless because AppendEntries is idempotent: receiving it twice has the same effect as once.

Raft keeps logs coherent with the **Log Matching Property**: if two logs have an entry with the same index and term, they hold the same command, and they are identical in all earlier entries.

The first half holds because a leader creates at most one entry per index in a term, and entries never move. The second half comes from a **consistency check**: each AppendEntries names the index and term of the entry just before the new ones (`prevLogIndex`, `prevLogTerm`). A follower without a matching entry refuses. By induction, a successful AppendEntries means the follower's log equals the leader's up to the new entries.

Leader crashes can leave followers missing entries, holding extra uncommitted entries, or both. Raft's repair rule is blunt: **the leader forces followers' logs to match its own.** It keeps a `nextIndex` per follower, starting one past its own last entry, and decrements it after each rejection. When the check finally succeeds, the follower deletes everything after the matching point that conflicts and appends the leader's entries. The leader itself never deletes or overwrites its own entries.

**Animation: Repairing a follower's log by walking nextIndex back**
1. Numbers are the term of each entry. The follower holds two uncommitted term-2 entries from a leader that crashed. The new leader of term 3 starts with nextIndex = 7, one past its last entry.
2. AppendEntries with prev = (6, t3): the follower has no entry 6, so it rejects. The leader sets nextIndex to 6.
3. prev = (5, t3): the follower's entry 5 has term 2, not 3. Reject again; nextIndex becomes 5.
4. prev = (4, t3): entry 4 also has term 2. Reject; nextIndex becomes 4.
5. prev = (3, t2): match. By the Log Matching Property the follower now agrees with the leader on entries 1 to 3, so it deletes its conflicting entries 4 and 5 and appends the leader's 4 to 6.

> **tip:** The paper describes an optional speed-up: on rejection the follower returns the term of the conflicting entry and the first index it stores for that term, so the leader skips a whole term per round trip instead of one entry. The authors doubt it matters much in practice, since failures are rare.

The leader also tracks `matchIndex` per follower: the highest index known to be replicated there. The commit rule from the paper's Figure 2: if some index N greater than commitIndex is stored on a majority (counting the leader) **and** the entry at N is from the current term, set commitIndex to N. Because the leader's entry terms never decrease along its log, it is enough to test the majority index, as the code below does: sort the matchIndex values from highest to lowest and take the one at position n divided by 2, rounded down, counting from 0. That server and every server before it in the list hold at least that index, which is n divided by 2 rounded down, plus 1 servers: a majority. With 5 servers that is position 2, the third-highest value. Followers learn the commit point from the `leaderCommit` field and set their commitIndex to min(leaderCommit, index of their last new entry).

**Animation: How a leader advances commitIndex**
1. The leader's log has 7 entries: indexes 1 and 2 from term 1, 3 and 4 from term 2, 5 to 7 from term 3. It is leader of term 3 with commitIndex 2.
2. First call: matchIndex values of the 5 servers. Sorting in descending order puts the value held by a majority at position 2: 5 divided by 2, rounded down, counting from 0.
3. s[2] = 5: servers holding 7, 7 and 5 all store index 5, which is 3 of 5. Entry 5 has term 3, the current term, so commitIndex jumps from 2 to 5, committing 3 and 4 along with it.
4. Second call: index 4 is stored on 3 of 5 servers, but entry 4 is from term 2. Counting replicas of an older-term entry is not allowed (lesson 5 shows why), so commitIndex stays 2.

> **warn:** Stored on a majority is not the same as committed. An entry from an *earlier* term can sit on a majority and still be erased by a later leader. Commitment is only decided by counting replicas of an entry from the leader's *current* term, which then commits everything before it.

**Quiz:** A 5-server cluster's leader is in term 3 with commitIndex 5. Its entries 6 to 9 all have term 3. The matchIndex values (leader included) are 9, 9, 8, 6, 5. What is the new commitIndex?
A. 6
B. 9
C. 5
D. 8

*Answer:* D. 8. Sorted descending: 9, 9, 8, 6, 5. The middle value 8 is stored on three servers (two with 9, one with 8), a majority of 5, and entry 8 has the current term. Index 9 is on only two servers. So commitIndex becomes 8, which also commits 6 and 7.

**Quiz:** A follower's log has entries with terms [1, 1, 2] at indexes 1 to 3. It receives AppendEntries with prevLogIndex = 3, prevLogTerm = 3 and one new entry. What happens?
A. It appends the entry at index 4
B. It overwrites entry 3 with term 3 and appends
C. It rejects; the leader will retry with a smaller nextIndex
D. It starts an election because the leader looks stale

*Answer:* C. It rejects; the leader will retry with a smaller nextIndex. The follower's entry 3 has term 2, not 3, so the consistency check fails and it refuses the request. The leader decrements nextIndex and retries until it finds the last index where both logs agree; only then are conflicting entries replaced.

## Lesson 5: Raft safety: the election restriction and the Figure 8 trap

Elections plus replication are not yet enough. Imagine a follower that was offline while the leader committed several entries. If it could become leader, it would force everyone's log to match its own and erase committed entries, and two state machines would apply different commands at the same index.

Raft prevents this with the **election restriction**: RequestVote carries the candidate's last log index and term, and a voter refuses its vote if its own log is **more up to date** than the candidate's.

$$
\text{grant} \iff \text{term}_c > \text{term}_v \;\lor\; \big(\text{term}_c = \text{term}_v \land \text{index}_c \ge \text{index}_v\big)
$$
*Compare the last entries: the later last term wins; with equal last terms, the longer log wins. Subscript c is the candidate, v the voter. The voter must also not have voted for someone else this term.*

**Animation: Why a new leader must hold every committed entry**
1. S1, leader of term T, commits an entry by storing it on S1, S2 and S3: a majority.
2. Later S5 runs for leader in some later term U, greater than T. It needs votes from a majority too, here S3, S4 and itself.
3. The two majorities must share a server, here S3. S3 holds the committed entry and only votes for a candidate whose log is at least as up to date as its own, so S5 cannot win unless it holds the entry too.

This gives the **Leader Completeness Property**: a committed entry is present in the log of every later leader. The paper proves it by contradiction: take the first later leader missing the entry, and look at the voter shared by the commit majority and the vote majority. That voter held the entry and still voted, so the candidate's log was at least as up to date, which in both cases of the comparison above forces the candidate to hold the entry after all.

**Predict:** The next figure redraws Figure 8 of the Raft paper. Look at its state (c) before playing it. S1 is leader of term 4 and its term-2 entry at index 2 is now stored on 3 of 5 servers. Is that entry committed?

*Answer:* **No.** In state (d) S5 can still be elected (its last term, 3, beats the voters' last terms, 2 or 1) and overwrite index 2. Being on a majority protects an entry only if it is from the current leader's term, because only then do the voters' logs end in a term no older candidate can beat.

**Animation: The Figure 8 trap: a majority is not enough**
1. (a) S1 is leader in term 2 and has replicated its index-2 entry (term 2) only to S2. Cell values are entry terms.
2. (b) S1 crashes. S5 wins term 3 with votes from S3, S4 and itself (their logs end in term 1, not newer than S5's) and accepts a different entry at index 2.
3. (c) S5 crashes. S1 restarts, wins term 4, and resumes replication: its term-2 entry now sits on S1, S2 and S3, a majority. S1 also has a new term-4 entry at index 3.
4. (d) If S1 crashes now, S5 can win term 5 with votes from S2, S3, S4: its last term 3 beats their last term 2 or 1. It overwrites index 2 everywhere. The entry that sat on a majority is gone.
5. (e) Instead, suppose S1 first gets its term-4 entry onto S2 and S3. That entry is from S1's current term and on a majority, so it is committed, and index 2 commits with it.
6. In (e) S5 can no longer win: S1, S2 and S3 end in term 4, newer than S5's term 3, so they refuse their votes and S5 can gather at most 2.

> **key:** A Raft leader commits by counting replicas **only** for entries from its own current term. Older entries become committed indirectly, when a later current-term entry after them commits. Entries keep their original term number forever, which is why this rule is needed.

Together these rules give Raft's five guarantees (Figure 3 of the paper):

1. **Election Safety**: at most one leader per term.
2. **Leader Append-Only**: a leader never overwrites or deletes its own entries.
3. **Log Matching**: same index and term means identical logs up to that point.
4. **Leader Completeness**: committed entries appear in all later leaders' logs.
5. **State Machine Safety**: no two servers apply different commands at the same index.

**The no-op at the start of a term.** The current-term rule leaves a gap. A new leader holds every committed entry, but it cannot tell which of its older entries are committed until it commits something from its own term, and with idle clients that could take a long time. Section 8 of the paper closes the gap: every leader appends a blank **no-op** entry as soon as it is elected. When the no-op commits, every entry before it is committed too, and the leader's commitIndex is current.

**Quiz:** A voter's last log entry is (index 7, term 3). A candidate's last entry is (index 9, term 2). Does the voter grant its vote?
A. Yes, because the candidate's log is longer
B. No, because the voter's last term is higher
C. Yes, if the candidate's term number is higher than the voter's current term
D. Only if a majority already voted for the candidate

*Answer:* B. No, because the voter's last term is higher. Up to date is decided first by the last entry's term, and only by length when the terms are equal. Term 3 beats term 2, so the voter's log is more up to date and it refuses, however long the candidate's log is. A higher election term does not override this check.

**Quiz:** A new leader is elected in term 6. Its log ends with entries from term 5 that are on a majority but not known to be committed, and no client requests arrive. What lets it learn which of those entries are committed?
A. Nothing: it must wait for the next client write
B. Counting replicas of the term-5 entries, since they are on a majority
C. Asking followers for their commitIndex and taking the maximum
D. Appending and committing a no-op entry in term 6

*Answer:* D. Appending and committing a no-op entry in term 6. Older-term entries cannot be committed by counting replicas. The paper has each new leader commit a blank no-op entry at the start of its term; once that term-6 entry commits, every entry before it is committed too. This matters for reads, as lesson 8 shows.

## Lesson 6: Build it: a minimal Raft in one Python process

Lessons 3 to 5 gave the rules one at a time. Here they are assembled into one program you can run and break. The design keeps every source of randomness under control:

- each server is a Python object, the network is a list of pending messages, and time is an integer tick;
- no threads and no sockets, so a run with the same seed repeats exactly;
- each server keeps a `disk` dict that survives `crash()`, while everything else is rebuilt on restart.

The code blocks below are the whole program. Paste the six parts of `raftsim.py` in order into one file (about 190 lines) and put the drivers `chaos.py`, `fig8.py` and `vote.py` next to it. Every output in this lesson comes from exactly this code.

```
# raftsim.py, part 1 of 6: one server, its disk and its crashes
import random

class Node:
    def __init__(self, nid, peers, cfg):
        self.id, self.peers, self.cfg = nid, peers, cfg
        # persistent: survives crash(); log[0] is a sentinel
        self.disk = {"term": 0, "voted_for": None, "log": [(0, None)]}
        self.up = True
        self.reset_volatile()

    def reset_volatile(self):           # lost on every crash
        self.state, self.commit, self.applied = "follower", 0, 0
        self.votes, self.next, self.match = set(), {}, {}
        self.timer, self.hb = self.new_timeout(), 0

    term = property(lambda self: self.disk["term"])
    log = property(lambda self: self.disk["log"])
    def last(self): return len(self.log) - 1, self.log[-1][0]
    def new_timeout(self):              # elect to 2 x elect ticks
        e = self.cfg["elect"]
        return self.cfg["rng"].randint(e, 2 * e)

    def crash(self):
        self.up = False
        if not self.cfg["persist_vote"]:
            self.disk["voted_for"] = None    # the bug, on purpose
    def restart(self):
        self.up = True
        self.reset_volatile()

    def step_down(self, term):
        if term > self.term:
            self.disk["term"], self.disk["voted_for"] = term, None
        self.state = "follower"
```
*raftsim.py, part 1. self.disk holds Figure 2's persistent state (currentTerm, votedFor, log) and survives crash(); reset_volatile rebuilds commitIndex, lastApplied, nextIndex and matchIndex, the volatile state of lesson 3. persist_vote=False wipes votedFor on crash to show the bug.*

```
    # raftsim.py, part 2 of 6 (inside class Node): elections, leading
    def start_election(self):
        self.disk["term"] += 1
        self.disk["voted_for"] = self.id
        self.state, self.votes = "candidate", {self.id}
        self.timer = self.new_timeout()
        li, lt = self.last()
        return [(p, ("RV", self.term, self.id, li, lt)) for p in self.peers]

    def tick(self):
        if not self.up: return []
        if self.state == "leader":
            self.hb -= 1
            if self.hb > 0: return []
            self.hb = self.cfg["heartbeat"]
            return self.broadcast()
        self.timer -= 1
        return self.start_election() if self.timer <= 0 else []

    def broadcast(self): return [self.append_to(p) for p in self.peers]

    def append_to(self, p):             # entries from nextIndex on
        prev = self.next[p] - 1
        ents = self.log[prev + 1:prev + 1 + self.cfg["batch"]]
        return (p, ("AE", self.term, self.id, prev, self.log[prev][0],
                    ents, self.commit))

    def propose(self, cmd):
        if self.state != "leader": return []
        self.log.append((self.term, cmd))
        self.match[self.id] = len(self.log) - 1
        return self.broadcast()

    def become_leader(self):
        self.state, self.hb = "leader", self.cfg["heartbeat"]
        n = len(self.log)
        self.next = {p: n for p in self.peers}
        self.match = {p: 0 for p in self.peers}
        self.match[self.id] = n - 1
        if self.cfg["noop"]: return self.propose("noop")
        return self.broadcast()
```
*Part 2, inside class Node. start_election is lesson 3's rule: new term, vote for itself, persist, ask everyone. append_to builds AppendEntries from each follower's nextIndex with prevLogIndex and prevLogTerm (lesson 4), one entry each (batch 1). No leader no-op unless noop=True.*

**Animation: A vote in the lab: S2 answers S5 in state (d)**
1. S2 is a follower in term 4 that voted for S1. Its log ends with index 2, term 2. S5's RequestVote arrives: term 5, last index 2, last term 3.
2. The message carries a higher term, so S2 adopts term 5 and clears votedFor. That is why a vote in term 4 does not block a vote in term 5.
3. Up-to-date check: the candidate's last term 3 is greater than S2's last term 2, so S5's log counts as at least as up to date whatever the lengths.
4. Same term, up to date, no vote yet in term 5: S2 records the vote (persisted in disk) and resets its timer. S1 would refuse the same request: its last term 4 beats 3.

```
    # raftsim.py, part 3 of 6 (inside class Node): votes and replies
    def handle(self, m):
        if not self.up: return []
        kind, term = m[0], m[1]
        if term > self.term: self.step_down(term)
        if kind == "AE": return self.on_append(m)
        if kind == "RV":
            _, _, cand, li, lt = m
            mli, mlt = self.last()
            uptodate = lt > mlt or (lt == mlt and li >= mli)
            ok = (term == self.term and uptodate
                  and self.disk["voted_for"] in (None, cand))
            if ok:
                self.disk["voted_for"] = cand
                self.timer = self.new_timeout()
            return [(cand, ("RVR", self.term, self.id, ok))]
        if self.state == "candidate" and kind == "RVR":
            if term == self.term and m[3]:
                self.votes.add(m[2])
                if len(self.votes) * 2 > len(self.peers) + 1:
                    return self.become_leader()
        if self.state == "leader" and kind == "AER" and term == self.term:
            return self.on_reply(*m[2:])
        return []

    def on_reply(self, frm, ok, idx):   # leader: AppendEntries reply
        if ok:
            self.match[frm] = max(self.match[frm], idx)
            self.next[frm] = self.match[frm] + 1
            self.advance_commit()
            if self.next[frm] >= len(self.log): return []
        else:
            self.next[frm] = max(1, self.next[frm] - 1)
        return [self.append_to(frm)]
```
*Part 3, inside class Node. A higher term makes any server step down first. A vote needs the same term, lesson 5's up-to-date check and no other vote this term; a strict majority makes a candidate leader. On a reply the leader raises matchIndex, or steps nextIndex back by one.*

```
    # raftsim.py, part 4 of 6 (inside class Node): log and commit rules
    def on_append(self, m):             # follower: AppendEntries
        _, term, ldr, prev, pterm, ents, lcommit = m
        if term < self.term:
            return [(ldr, ("AER", self.term, self.id, False, 0))]
        self.state, self.timer = "follower", self.new_timeout()
        if prev >= len(self.log) or self.log[prev][0] != pterm:
            return [(ldr, ("AER", self.term, self.id, False, prev))]
        i = prev + 1
        for e in ents:                  # truncate only on conflict
            if i < len(self.log) and self.log[i][0] != e[0]:
                del self.log[i:]
            if i >= len(self.log): self.log.append(e)
            i += 1
        last_new = prev + len(ents)
        if lcommit > self.commit:
            self.commit = max(self.commit, min(lcommit, last_new))
        return [(ldr, ("AER", self.term, self.id, True, last_new))]

    def advance_commit(self):           # leader, after each success
        s = sorted(self.match.values(), reverse=True)
        n = s[len(s) // 2]              # stored on a majority
        if n > self.commit and (self.log[n][0] == self.term
                                or not self.cfg["current_term_only"]):
            self.commit = n
```
*Part 4, inside class Node. The follower rejects unless it holds prevLogIndex with prevLogTerm, truncates only at a real conflict, and takes min(leaderCommit, last new index). The leader commits the majority index only if it is from its own term; current_term_only=False removes that check.*

A **safety checker** watches every tick. It records the leader of each term, and it records the first command applied at each index by any server, crashed or not. Two leaders in one term breaks Election Safety; two different commands at one index breaks State Machine Safety. Checking applied commands across servers matters more than checking logs, because logs may legitimately disagree on uncommitted entries.

```
# raftsim.py, part 5 of 6: the safety checker
class Checker:                          # runs after every tick
    def __init__(self):
        self.leader_of, self.chosen, self.bad = {}, {}, []

    def check(self, nodes, t):
        for n in nodes:
            if n.up and n.state == "leader":        # Election Safety
                prev = self.leader_of.setdefault(n.term, n.id)
                if prev != n.id:
                    self.bad.append(f"t={t} Election Safety: S{prev} "
                                    f"and S{n.id} both lead term {n.term}")
            while n.up and n.applied < n.commit:    # apply, then compare
                n.applied += 1
                e = n.log[n.applied]
                prev = self.chosen.setdefault(n.applied, e)
                if prev != e:                       # State Machine Safety
                    self.bad.append(f"t={t} State Machine Safety: index "
                                    f"{n.applied} applied as {prev} and {e}")
```
*Part 5: the checker. It also applies committed entries (lastApplied moves here), keeps the first entry applied at each index, and flags any different entry applied at that index later, on any server.*

```
# raftsim.py, part 6 of 6: the simulated cluster and network
class Cluster:
    def __init__(self, n=5, seed=1, **kw):
        cfg = dict(elect=10, heartbeat=3, batch=1, persist_vote=True,
                   current_term_only=True, noop=False,
                   rng=random.Random(seed))
        cfg.update(kw)
        self.cfg, self.rng = cfg, cfg["rng"]
        ids = list(range(1, n + 1))
        self.nodes = {i: Node(i, [p for p in ids if p != i], cfg)
                      for i in ids}
        self.net, self.cut, self.t, self.chk = [], set(), 0, Checker()

    def send(self, frm, msgs):          # each message takes 1 to 3 ticks
        for to, m in msgs:
            self.net.append((self.t + self.rng.randint(1, 3), frm, to, m))

    def tick(self, drop=0.0):           # deliver due messages, run timers
        self.t += 1
        due = [x for x in self.net if x[0] <= self.t]
        self.net = [x for x in self.net if x[0] > self.t]
        for _, frm, to, m in due:
            cut = (frm, to) in self.cut or (to, frm) in self.cut
            if not cut and self.rng.random() >= drop:
                self.send(to, self.nodes[to].handle(m))
        for n in self.nodes.values():
            self.send(n.id, n.tick())
        self.chk.check(self.nodes.values(), self.t)

    def leader(self):                   # newest-term live leader
        ls = [n for n in self.nodes.values() if n.up and n.state == "leader"]
        return max(ls, key=lambda n: n.term) if ls else None
```
*Part 6: messages wait in a list for 1 to 3 ticks, and cut links or random loss drop them. All randomness comes from one seeded generator, so a seed replays exactly.*

The chaos driver (`chaos.py`) runs 5 servers for 3000 ticks per seed. Election timeouts are 10 to 20 ticks, heartbeats every 3 ticks, one entry per AppendEntries. On each tick it may crash a server (0.4% chance, keeping at least 3 up), restart one (0.6%), cut a random link (0.3%) or heal every link (0.3%). Each message takes 1 to 3 ticks and is lost with probability 5%, and the leader gets a new command with probability 0.2 per tick. The output below is real; leaders seen counts distinct (term, leader) pairs.

```
import sys
from raftsim import Cluster

def run(seed, ticks=3000, **kw):
    c = Cluster(n=5, seed=seed, **kw)
    rng, cmd, leaders = c.rng, 0, set()
    for _ in range(ticks):
        r, ids = rng.random(), list(c.nodes)
        if r < 0.004:                       # crash one, keep 3 up
            n = c.nodes[rng.choice(ids)]
            if n.up and sum(x.up for x in c.nodes.values()) > 3: n.crash()
        elif r < 0.010:                     # restart a crashed one
            down = [n for n in c.nodes.values() if not n.up]
            if down: rng.choice(down).restart()
        elif r < 0.013:                     # cut one link
            c.cut.add(tuple(rng.sample(ids, 2)))
        elif r < 0.016:                     # heal every link
            c.cut.clear()
        L = c.leader()
        if L and rng.random() < 0.2:        # new client command
            cmd += 1; c.send(L.id, L.propose(f"c{cmd}"))
        if L: leaders.add((L.term, L.id))
        c.tick(drop=0.05)
    return c, len(leaders)

kw = {k: v == "True" for k, v in (a.split("=") for a in sys.argv[1:])}
bad, seen, applied, first = 0, 0, 0, None
for seed in range(200):
    c, nl = run(seed, **kw)
    seen, applied = seen + nl, applied + len(c.chk.chosen)
    if c.chk.bad:
        bad += 1
        first = first or (seed, c.chk.bad[0])
print("settings", kw or "default")
print(f"200 seeds x 3000 ticks: {seen} leaders seen, {applied} "
      "entries applied")
print("runs with a safety violation:", bad)
if first: print(f"first: seed {first[0]}: {first[1]}")
```
*chaos.py. Run it as is, then with current_term_only=False or persist_vote=False on the command line.*

```
$ python3 chaos.py
settings default
200 seeds x 3000 ticks: 3019 leaders seen, 101984 entries applied
runs with a safety violation: 0
$ python3 chaos.py current_term_only=False
settings {'current_term_only': False}
200 seeds x 3000 ticks: 3019 leaders seen, 102407 entries applied
runs with a safety violation: 5
first: seed 41: t=2139 State Machine Safety: index 268 applied as (2, 'c270') and (1, 'c268')
$ python3 chaos.py persist_vote=False
settings {'persist_vote': False}
200 seeds x 3000 ticks: 3019 leaders seen, 101984 entries applied
runs with a safety violation: 0
```
*Real output, 200 seeds per setting.*

**Animation: Runs with a safety violation, out of 200 chaos seeds**
1. Full Raft: 0 of 200 runs break a safety property, across 3019 elected (term, leader) pairs and about 102,000 applied entries.
2. Remove the current-term restriction from the commit rule and 5 runs apply two different commands at the same index: Figure 8 happens on its own under random faults.
3. Forget votedFor on crash and random chaos finds nothing in 200 seeds. That does not make the bug harmless, as the next scripted run shows.

**Predict:** Not persisting votedFor is a real bug, yet 200 random seeds found no violation. Why is it so hard to hit by chance?

*Answer:* It needs a precise sequence inside **one term**: a server votes, crashes and restarts before the term ends, and a second candidate of the same term asks it for a vote and also gathers a majority. Random crashes rarely land in that window, and most elections finish in a few ticks. Paxos Made Live reports the same lesson from Google: some bugs took weeks of simulated execution at very high failure rates to find. So pair random runs with **scripted schedules** for the cases you know are dangerous.

```
from raftsim import Cluster

def only(c, g):                 # only links inside g work
    c.cut = {(a, b) for a in c.nodes for b in c.nodes
             if a != b and not (a in g and b in g)}
def settle(c, n=10):
    for _ in range(n): c.tick()
def elect(c, i, g):
    only(c, g); c.send(i, c.nodes[i].start_election()); settle(c)
def put(c, i, cmd): c.send(i, c.nodes[i].propose(cmd))
def logs(c): return "  ".join(f"S{i}:" + ",".join(str(t) for t, _
                              in n.log[1:]) for i, n in c.nodes.items())

def figure8(rule):
    c = Cluster(5, 0, elect=10**9, heartbeat=10**9, current_term_only=rule)
    S = c.nodes
    elect(c, 1, S); put(c, 1, "a"); settle(c)
    elect(c, 1, S)
    only(c, {1, 2}); put(c, 1, "b"); settle(c)
    print("(a)", logs(c))
    S[1].crash(); elect(c, 5, {3, 4, 5})
    only(c, {5}); put(c, 5, "c"); settle(c)
    print("(b)", logs(c))
    S[5].crash(); S[1].restart(); S[1].disk["term"] = 3
    elect(c, 1, {1, 2, 3, 4})           # repair copies 2 to S3, S4
    only(c, {1}); put(c, 1, "d"); c.net.clear()   # d never sent
    print("(c)", logs(c), "| S1 commitIndex =", S[1].commit)
    S[1].crash(); S[5].restart()
    elect(c, 5, {2, 3, 4, 5})           # loses: term 4 taken
    elect(c, 5, {2, 3, 4, 5})           # term 5: last term 3 beats 2
    print("    S5 state:", S[5].state, "term", S[5].term)
    put(c, 5, "e"); settle(c, 30)
    print("(d)", logs(c))
    print("violations:", c.chk.bad or "none")

if __name__ == "__main__":
    for rule in (False, True):
        print("--- current-term-only commit rule =", rule); figure8(rule)
```
*fig8.py turns election timers off and picks which links work at each step, replaying Figure 8 from lesson 5 twice: with the current-term restriction removed, then restored. It sets S1's term to 3 by hand so that its next election is term 4. vote.py reuses two of its helpers: only, which picks the working links, and settle, which lets messages flow for a few ticks.*

**Animation: Figure 8 replayed by the lab, commit rule removed**
1. (a) Real output of fig8.py. S1 leads term 2 and its entry b (term 2) at index 2 reaches only S2. Cells are entry terms.
2. (b) S1 crashes. S5 wins term 3 with votes from S3 and S4 and appends its own entry c at index 2, which reaches nobody.
3. (c) S5 crashes; S1 restarts and wins term 4 with S2, S3 and S4. Its log repair copies entry 2 to S3 and S4, so entry 2 sits on 4 of 5 servers. With the rule removed, S1 sets commitIndex = 2 and applies b. Its term-4 entry d is never sent.
4. (d) S1 crashes, S5 restarts and wins term 5 (its last term 3 beats their 2). It overwrites index 2 with c and commits. The checker fires: index 2 applied as b on S1 and as c elsewhere.
5. Same script with the rule restored: in (c) S1 keeps commitIndex at 0 because entry 2 is from term 2, so b is never applied, and the overwrite in (d) breaks nothing.

```
$ python3 fig8.py
--- current-term-only commit rule = False
(a) S1:1,2  S2:1,2  S3:1  S4:1  S5:1
(b) S1:1,2  S2:1,2  S3:1  S4:1  S5:1,3
(c) S1:1,2,4  S2:1,2  S3:1,2  S4:1,2  S5:1,3 | S1 commitIndex = 2
    S5 state: leader term 5
(d) S1:1,2,4  S2:1,3,5  S3:1,3,5  S4:1,3,5  S5:1,3,5
violations: ["t=92 State Machine Safety: index 2 applied as (2, 'b') and (3, 'c')", "t=93 State Machine Safety: index 2 applied as (2, 'b') and (3, 'c')", "t=95 State Machine Safety: index 2 applied as (2, 'b') and (3, 'c')"]
--- current-term-only commit rule = True
(a) S1:1,2  S2:1,2  S3:1  S4:1  S5:1
(b) S1:1,2  S2:1,2  S3:1  S4:1  S5:1,3
(c) S1:1,2,4  S2:1,2  S3:1,2  S4:1,2  S5:1,3 | S1 commitIndex = 0
    S5 state: leader term 5
(d) S1:1,2,4  S2:1,3,5  S3:1,3,5  S4:1,3,5  S5:1,3,5
violations: none
```
*Real output of fig8.py. Each list is one server's log, written as entry terms.*

```
$ cat vote.py
from raftsim import Cluster
from fig8 import only, settle

for persist in (True, False):
    c = Cluster(n=3, seed=0, elect=10**9, heartbeat=10**9,
                persist_vote=persist)
    S = c.nodes
    only(c, {1, 2}); c.send(1, S[1].start_election()); settle(c)
    c.send(3, S[3].start_election())    # S3 also times out in term 1
    S[2].crash(); S[2].restart()
    only(c, {2, 3}); settle(c)
    print(f"persist votedFor={persist}:",
          {f"S{i}": (n.state, n.term) for i, n in S.items()},
          c.chk.bad or "no violation")
$ python3 vote.py
persist votedFor=True: {'S1': ('leader', 1), 'S2': ('follower', 1), 'S3': ('candidate', 1)} no violation
persist votedFor=False: {'S1': ('leader', 1), 'S2': ('follower', 1), 'S3': ('leader', 1)} ['t=14 Election Safety: S1 and S3 both lead term 1', ...]
```
*vote.py on 3 servers: S1 and S3 both time out in term 1; S2 votes for S1, crashes, restarts and then gets S3's request. Persisted, S2 refuses and S3 stays a candidate; forgotten, S2 votes again and both lead term 1. Real output, repeated checker lines shortened.*

> **key:** Every safety rule in Raft can be switched off in a few characters and the program still elects leaders and commits entries. Only a checker that compares applied commands across servers, fed by random and scripted faults, tells you it is wrong.

**Quiz:** Your Raft passes 200 random chaos seeds with zero violations. What may you conclude?
A. It is correct, since 200 seeds cover every interleaving
B. Only that these runs found no violation: rare schedules such as a crash between a vote and a second request in one term need scripted tests or far more runs
C. It is correct for 5 servers but may fail for 3
D. Its liveness is proven, but not its safety

*Answer:* B. Only that these runs found no violation: rare schedules such as a crash between a vote and a second request in one term need scripted tests or far more runs. The lab shows a real bug (votedFor not persisted) that 200 random seeds missed and a 14-line script exposed at once. Random testing samples schedules; it does not enumerate them. Model checkers such as TLC, run on Raft's published TLA+ specification, do enumerate them for small clusters.

**Quiz:** In fig8.py with the current-term rule removed, which single event is the first wrong step?
A. S5 winning term 3 with votes from S3 and S4
B. S1's log repair copying entry 2 to S3 and S4 in state (c)
C. S1 setting commitIndex to 2 in state (c) because entry 2 sat on 4 of 5 servers
D. S5 overwriting index 2 in state (d)

*Answer:* C. S1 setting commitIndex to 2 in state (c) because entry 2 sat on 4 of 5 servers. The elections, the log repair and the overwrite are all legal Raft behavior: entry 2 was never committed by a current-term entry. The bug is counting replicas of a term-2 entry while leading term 4, which let S1 apply b. With the rule restored, S1 keeps commitIndex 0 and nothing breaks.

For a larger version, MIT's 6.5840 [Lab 3](https://pdos.csail.mit.edu/6.824/labs/lab-raft1.html) builds Raft in Go in four parts (leader election, log, persistence, log compaction), and the [Maelstrom guide](https://github.com/jepsen-io/maelstrom/blob/main/doc/06-raft/index.md) builds a Raft key-value store tested by Jepsen; the *Jepsen-style fault testing* course covers that tool. The *Deterministic simulation testing* course turns this seeded, single-threaded style into a general method. Next, lesson 7 adds what this lab leaves out: snapshots.

## Lesson 7: Log compaction: snapshots and InstallSnapshot

A Raft log only grows. A key that is set a thousand times leaves a thousand entries, although only the last one matters. A longer log takes more space and, after a restart, more time to replay, so without some way to discard obsolete entries a server eventually runs out of disk or takes too long to start.

**Snapshotting** is the simplest fix and the one the paper describes: write the whole current state to stable storage, then delete the log up to that point. Chubby (Google's lock service) and ZooKeeper (a coordination service) use it, as does LogCabin, the authors' implementation.

Each server snapshots **independently** and only its **committed, applied** prefix, so no decision is involved: consensus on those entries is already reached. Besides the state, Raft keeps three facts about the discarded prefix:

- **lastIncludedIndex**, the last entry the snapshot replaces;
- **lastIncludedTerm**, that entry's term, kept so the consistency check still works for the entry right after the snapshot;
- the **latest configuration** (the set of servers whose votes count) as of that index, needed for membership changes (lesson 9).

The state machine must also include its client session table (lesson 8: the per-client record of the last command executed and its reply), or retried commands would run twice after a restart.

**Animation: Snapshotting the committed prefix of one server's log**
1. A toy key-value log of 7 entries. Entries 1 to 5 are committed and applied; 6 and 7 are not yet committed. The state after applying 1 to 5 is just x = 0, y = 9.
2. Entries 1 to 4 are obsolete: x=3 and x=2 are overwritten by x=0, y=1 by y=9. A snapshot stores only the current state, plus where it sits in the log.
3. Snapshot: state {x: 0, y: 9}, lastIncludedIndex 5, lastIncludedTerm 3, and the latest configuration as of index 5. Once it is durable, entries 1 to 5 are deleted.
4. The next AppendEntries for entry 6 carries prevLogIndex 5, prevLogTerm 3. The entry itself is gone, but the saved last included index and term still answer the consistency check.

A follower that kept up never needs anything special. But a follower that was down for a long time, or a brand new server, may need entries the leader has already discarded. The leader then sends its snapshot with a third RPC, **InstallSnapshot**: term, leaderId, lastIncludedIndex, lastIncludedTerm, a byte offset, a chunk of data, and a done flag. Chunks go in order, and each one is a sign of life that resets the follower's election timer.

**Animation: A follower too far behind receives a snapshot**
1. S1 has snapshotted through index 100 (term 3) and holds entries 101 to 130. S3 comes back with a log ending at index 40. S1's AppendEntries names prev entry 129, which S3 lacks.
2. S3 rejects and reports that its log ends at 40 (a common form of the thesis's faster-backup hint). nextIndex for S3 becomes 41, which is below S1's first log entry: entries 41 to 100 no longer exist.
3. S1 switches to InstallSnapshot, sent in order in chunks. Each chunk names lastIncludedIndex 100, lastIncludedTerm 3 and a byte offset; every chunk also resets S3's election timer.
4. S3's log ends at 40, far before index 100, so the snapshot supersedes all of it: S3 discards its whole log, resets its state machine from the snapshot and loads its configuration.
5. Normal replication resumes: prev = (100, t3) matches the snapshot's last included entry, and entries 101 to 130 follow. S2 was never affected. Simplified: chunk count and sizes are illustrative.

**What the follower keeps.** Usually the snapshot is newer than anything in the follower's log, and the follower discards its **entire** log: it is superseded and may even hold uncommitted entries that conflict with the snapshot. If instead the follower already has an entry with the snapshot's last included index and term (a retransmitted or late snapshot), it deletes only the entries the snapshot covers and **keeps** the ones after it, which are still valid. Either way it then resets its state machine from the snapshot.

**Quiz:** A 3-server cluster's leader has snapshotted through index 100 and its log now starts at 101. A follower that was down returns with a log ending at index 40. What happens?
A. The leader sends AppendEntries with entries 41 to 100 from its log
B. The follower is removed from the configuration and re-added
C. The leader sends InstallSnapshot; the follower discards its whole log, loads the snapshot, then receives 101 onward by AppendEntries
D. The follower keeps entries 1 to 40 and appends the snapshot after them

*Answer:* C. The leader sends InstallSnapshot; the follower discards its whole log, loads the snapshot, then receives 101 onward by AppendEntries. Entries 41 to 100 were discarded by the leader, so AppendEntries cannot supply them. The snapshot (through 100) supersedes the follower's whole log, which ends far earlier. After loading it, the consistency check for entry 101 uses lastIncludedIndex 100 and lastIncludedTerm.

**Quiz:** A follower holds entries 1 to 120 and its entry 100 has term 3. A delayed InstallSnapshot arrives with lastIncludedIndex 100, lastIncludedTerm 3. What should it keep?
A. Entries 101 to 120, discarding only what the snapshot covers
B. Nothing: any snapshot replaces the entire log
C. Entries 1 to 120, ignoring the snapshot entirely
D. Only the snapshot and entry 120

*Answer:* A. Entries 101 to 120, discarding only what the snapshot covers. Its entry at the snapshot's last included index has the same term, so by the Log Matching Property the follower's log already agrees with the snapshot up to 100, and entries 101 to 120 are still valid. Deleting them would throw away entries that may already be committed, with this server one of the majority that stores them.

**Snapshotting without stalling.** Writing a snapshot can take a long time; the thesis notes that copying 10 GB of memory takes about a second and an SSD of the time wrote about 500 MB per second. So snapshots are written concurrently with normal operation using **copy-on-write**: either state built from immutable data structures, or the operating system's `fork`, which gives a child process a frozen copy of memory to serialize while the parent keeps serving (LogCabin does this). Copy-on-write costs extra memory in proportion to what changes during the snapshot, more with `fork` because whole pages are copied.

**When and in what order.** A simple policy snapshots when the log reaches a fixed size. The thesis prefers comparing with the previous snapshot: snapshot once the log exceeds the last snapshot's size times an expansion factor. With a factor of 4, about 20% of disk bandwidth goes to snapshots and disk use is about 6 times one copy of the state (old snapshot, a log 4 times bigger, the new snapshot being written).

Order matters for crashes. LogCabin writes the snapshot to a temporary file, flushes it, then renames it, so a half-written snapshot is never loaded; only after the snapshot and its index, term and configuration are durable may the log prefix be deleted. etcd's library states a related rule: persist entries first, then the HardState (term, vote, commit) and any snapshot, and send no message before the latest HardState is durable.

**Predict:** A buggy server deletes its log through index 100 first, then crashes while the snapshot through 100 is still only partly written. What does it have after restarting?

*Answer:* **A log that starts at 101 and no usable state for 1 to 100.** It cannot replay the prefix and has no snapshot, so its state machine cannot be rebuilt locally; it must get a snapshot from the leader, and if this happened on a majority the cluster would have lost committed state. That is why the snapshot (written to a temporary file, flushed, renamed) must be durable before the prefix is discarded.

**Other ways to compact.** State machines that live on disk already hold a copy of the state, so the log can be dropped once applied writes reach disk, and a snapshot is only needed to ship state to a slow follower. Incremental schemes spread the work over time: an LSM tree (a log-structured merge tree, which keeps sorted files on disk and merges them in the background) can use the same interface as snapshots, and log cleaning is best done on the state machine's own log rather than on Raft's, which would get holes. Storing a snapshot inside the Raft log works only for very small state machines, around a megabyte per the thesis.

> **key:** A snapshot is the state machine's state plus the index and term of the last entry it replaces. Those two numbers keep the AppendEntries check working; InstallSnapshot is only for followers that need entries the leader has already deleted.

## Lesson 8: Linearizable clients and reads: sessions, ReadIndex, leases

The log makes writes linearizable among servers, but clients sit outside it. This lesson covers the two places where a correct log still gives clients wrong answers: retried commands and reads. (The *Consistency models* course defines linearizability itself; here we only need its rule that each operation takes effect once, at one instant between its call and its reply.)

**Clients.** Clients send every request to the leader; a follower that gets one replies with the address of the leader it last heard from. A leader may crash after committing a command but before replying, so the client retries and the command could run twice. The paper's fix: clients tag each command with a unique serial number, and the state machine remembers the latest serial number and response per client, answering duplicates without re-executing them.

**Client sessions** make that fix precise (thesis section 6.3). Each client gets a unique id and numbers its commands. The state machine keeps a **session** per client: the latest serial number executed and its response. A command whose serial number was already executed is answered from the session, not run again. A client with several requests in flight sends the lowest serial number it has not yet seen answered, so older responses can be discarded.

The session table must be **part of the replicated state**, updated only by applying log entries and saved in snapshots: if any server filtered duplicates differently, the replicas would diverge.

**Animation: A retried command applied once, thanks to the session table**
1. Client c7 sends INC x with serial number 5. S1 appends it, replicates it to S3, commits it at index 30 and applies it: x goes from 5 to 6, and c7's session records serial 5 with reply 6.
2. S1 crashes before its reply leaves. The client sees a timeout and cannot tell whether the command ran.
3. S2 is elected and the client retries the same command with the same serial number. S2 appends it again, at index 32: the log now holds the command twice.
4. When index 32 is applied, every state machine finds serial 5 already done for c7 and returns the saved reply 6 without incrementing again. Because the table is replicated state, all servers decide alike.

Sessions cannot live forever, and expiry is itself a state change that must be **deterministic**. Two options from the thesis: cap the number of sessions and evict the least recently used, or expire by a time that the servers agree on. LogCabin has the leader stamp each entry with its current time, so every state machine expires sessions at the same log position; idle clients send keep-alive entries. A client whose session was expired gets an error rather than a fresh session, since re-running its old commands could repeat them.

**Predict:** Why not let each server expire a session when its own clock says the client has been idle for 10 minutes?

*Answer:* **The replicas would diverge.** Server A might expire the session just before a duplicate arrives and execute it, while server B still holds the session and filters it, so the two state machines now hold different values. Anything that changes state, expiry included, must be decided by the log, for example with a leader timestamp committed in an entry.

**Reads.** A leader cannot just read its local state: a newer leader may have been elected without it knowing, and it would return stale data, breaking linearizability. Options:

- send the read through the log like a write (simple but costs a disk write);
- **ReadIndex**: confirm leadership with one round of heartbeats, then read (below);
- **leases**: trust that no new leader can exist until an election timeout after the last acknowledged heartbeat. This saves the round trip but relies on bounded clock drift (how much faster or slower one server's clock runs than another's) for safety.

**ReadIndex** answers reads without writing the log (thesis section 6.4):

1. If the leader has not yet committed an entry in its current term, it waits for its **no-op** (lesson 5) to commit, so its commitIndex is current.
2. It saves commitIndex as `readIndex`.
3. It sends a round of heartbeats and waits for a majority to acknowledge, proving no newer leader existed when it sent them.
4. It waits until its state machine has applied up to `readIndex`.
5. It runs the query locally and replies.

One heartbeat round can cover any number of queued reads. etcd's library holds ReadIndex requests until the leader has committed an entry in its term, exactly as step 1 requires.

**Animation: A linearizable read with ReadIndex**
1. The client asks the leader to read x. The leader has already committed its term's no-op, so its commitIndex is current. It records readIndex = commitIndex, here 42.
2. The leader might have been deposed without knowing it. So it sends a round of heartbeats and waits for a majority to acknowledge.
3. F1 acknowledges. With itself, the leader has 2 of 3: no newer leader existed when it sent the heartbeats, so 42 was the highest commit index in the cluster.
4. Once its state machine has applied at least index 42, the leader reads x locally and replies. No log write and no disk sync were needed.

**Follower reads** spread the load. A follower asks the leader for a read index (the leader runs steps 1 to 3), waits until its own state machine has applied that index, and answers from its own state. A follower cannot simply read locally: it may be partitioned, or its leader may be deposed without knowing it.

These steps are easy to skip. Jepsen, Kyle Kingsbury's project that tests databases under injected faults, found in 2014 that etcd 0.4 allowed stale reads: even its reads marked consistent were answered locally by any server that believed it was leader, and Consul's consistent reads had the same flaw; etcd's 3.0 API made linearizable reads the default. These are the two third-party Raft implementations whose stale-read bugs the thesis cites.

**Lease reads** skip even the heartbeat round by trusting time. The thesis's rule: after a majority acknowledges heartbeats that the leader **sent** at time `start`, it may serve reads locally until $\text{start} + \text{electionTimeout} / \text{driftBound}$, where the drift bound is the largest factor by which any server's clock can advance relative to another's over that period (1.05 means up to 5% faster). The clock course (*Clocks: Lamport, vector and hybrid logical clocks*) covers drift and clock adjustments; the thesis adds that scheduling and garbage collection pauses and virtual machine migrations also break the bound. A leader must also let its lease expire before transferring leadership. Google's Chubby relied on a similar master lease, as Paxos Made Live describes.

**Animation: Computing a safe lease from the heartbeat send time**
1. Election timeout 1000 ms; assume no follower's clock runs more than 1.05 times the leader's. The leader sends heartbeats at 1000 (its clock); acks arrive by 1004.
2. A follower restarts its timer on receipt, at 1000 or later. On a clock 1.05 times fast, 1000 of its ms can pass in 1000 / 1.05 = 952.4 of the leader's. So no follower can time out before 1952.4.
3. Safe lease: from the send time, 1000 + 1000 / 1.05 = 1952.4. Starting it at the last ack (1004) would give 1956.4, past the moment a follower that received at 1000 might time out.

**Quiz:** A leader sends heartbeats at 500 ms on its clock and the majority's acks arrive at 503 ms. Election timeout is 300 ms and the drift bound is 1.2. Until when may it serve lease reads?
A. 750 ms
B. 753 ms
C. 800 ms
D. 803 ms

*Answer:* A. 750 ms. The lease starts at the send time and lasts electionTimeout / driftBound = 300 / 1.2 = 250 ms, ending at 750 ms. Starting at the ack (753) is unsafe, because a follower may have restarted its timer as early as 500; ignoring drift (800) assumes every clock runs at exactly the same rate.

etcd's Raft library (used by etcd, the key-value store where Kubernetes keeps its cluster state, and by the distributed SQL database CockroachDB, among others; the distributed key-value store TiKV uses raft-rs, a Rust port of it) exposes exactly this choice: `ReadOnlySafe`, the default and suggested option, communicates with a quorum; `ReadOnlyLeaseBased` relies on the leader lease, can be affected by clock drift, and requires `CheckQuorum`, which makes a leader step down when it has not heard from a quorum for an election timeout. The lease also needs followers that heard from the leader to refuse votes until their election timeout passes (lesson 10), or a server whose own timer fired could win their votes at once; in etcd, `CheckQuorum` turns on that refusal, which is why lease-based reads require it.

**Quiz:** A team switches to lease-based reads to cut read latency. Under which condition can a client now see stale data?
A. When a follower's disk is slow
B. When the old leader's clock runs slow, so it keeps serving reads after a new leader has been elected
C. When two clients read the same key at once
D. Never; leases are as safe as ReadIndex

*Answer:* B. When the old leader's clock runs slow, so it keeps serving reads after a new leader has been elected. A lease assumes the leader's sense of elapsed time matches the followers'. If its clock is slow or the process pauses, it may believe the lease is still valid after followers have timed out and elected someone else, and serve stale data. ReadIndex avoids this by checking with a majority on every batch of reads.

> **key:** A correct log is not yet a correct service. Deduplicate retries with replicated sessions, never answer a read from local state without proof of leadership, and treat a lease as a bet on clocks, computed from when the heartbeat was sent.

## Lesson 9: Membership changes done safely

Servers fail and get replaced, and clusters grow or shrink. Changing the **configuration**, the set of servers whose votes count, changes what a majority means, so it is a consensus problem in its own right. Raft stores configurations as special entries in the log, and every server uses the **latest configuration in its log**, whether or not that entry is committed. Servers still answer RPCs from servers outside their configuration; otherwise a new server could never receive the entries that add it.

**Membership changes.** Replacing servers must not create a moment where two majorities do not overlap. Switching every server from the old configuration to the new one directly is unsafe, because servers switch at different times:

**Animation: Switching configurations directly allows two leaders**
1. The cluster grows from {S1, S2, S3} to {S1 to S5}. Servers learn the new configuration at different times: right now S3, S4 and S5 use the new one, while S1 and S2 still use the old one.
2. S1 is elected with votes from S1 and S2: a majority (2 of 3) of the old configuration as S1 sees it.
3. In the same term S5 is elected with votes from S3, S4 and S5: a majority (3 of 5) of the new configuration. The two majorities do not overlap, so there are two leaders. Raft's fixes: joint consensus, or one server at a time.

**Joint consensus** (the Raft paper's method) handles any change at once through a transitional configuration $C_{old,new}$:

1. The leader appends $C_{old,new}$. From then on, elections and commitment need separate majorities of **both** sets: going from 3 servers to a different 9 needs 2 of the 3 and 5 of the 9.
2. Once $C_{old,new}$ is committed, the leader appends $C_{new}$.
3. When $C_{new}$ commits under its own rules, servers outside it can shut down.

If the leader crashes before $C_{old,new}$ commits, the next leader is chosen under $C_{old}$ or $C_{old,new}$, and $C_{new}$ cannot decide alone either way. After it commits, only servers holding it can win.

**Animation: Joint consensus: who can decide alone at each moment**
1. Before the change only C_old decides. At step 1 the leader appends the C_old,new entry and starts using its rules at once.
2. From 1 to 3, C_old,new is logged but not committed. A new leader may use C_old or C_old,new rules, but C_new can never decide on its own.
3. At 3 C_old,new commits: no decision is possible without majorities of both sets. At 4 the leader appends C_new, which takes effect at once and commits at 5 under C_new's rules alone; only then is C_old irrelevant.

Ongaro's thesis recommends a simpler rule: add or remove **one server at a time**. Then any majority of the old set overlaps any majority of the new set, so the server switches straight to $C_{new}$ with no joint phase, and bigger changes become a series of single steps. A change is complete when its entry commits, and the leader starts no new change before that. Prefer adding before removing: replacing a server in a 3-server cluster by adding first keeps one failure tolerable throughout.

**Animation: Servers every old majority shares with every new majority**
1. Minimum overlap = old majority + new majority - servers in either set. For 3 to 4: 2 + 3 - 4 = 1. Every single-server change keeps at least one shared server, the voter of the safety proof.
2. Changing by two servers at once can give 0: for 3 to 5, {S1, S2} is a majority of the old set and {S3, S4, S5} of the new, with nobody in both. That is the two-leader picture above.

**The bug and its fix.** In July 2015 Ongaro announced on the raft-dev list a bug in the thesis's single-server algorithm, found by Huanchen Zhang and Brandon Amos in a CMU class project formalizing it. Within one term a leader keeps successive configurations one server apart, but two leaders in different terms can each start a different change from the same configuration. It needs an even-sized starting cluster, concurrent changes and a lost leadership, and it can lose committed data. The fix: **a leader may not append a configuration entry until it has committed an entry from its current term**, in practice its no-op. Joint consensus is not affected.

**Animation: The 2015 single-server bug: two competing changes**
1. C = {S1, S2, S3, S4}; S1 leads term 1. It catches up S5 and appends D = C plus S5, replicating D only to S5 before going offline. Cells are configuration entries in each log.
2. S2 wins term 2 with votes from S2, S3 and S4 (3 of the 4 in C) and appends E = {S2, S3, S4}, removing S1.
3. S2 replicates E to S3. Under E (3 servers), S2 and S3 are a majority, so E is committed.
4. S1 returns and wins term 3 using D (5 servers): votes from S1, S4 and S5. Majority {S1, S4, S5} of D and majority {S2, S3} of E share no server.
5. S1 replicates D to everyone, overwriting the committed entry E: a safety violation. The fix: S2 may append E only after committing a term-2 entry on a majority of C; those servers then refuse S1, so D never commits.

**Quiz:** Starting from C = {S1, S2, S3, S4}, which interleaving can lose a committed configuration entry if leaders do not wait to commit an entry of their own term?
A. Leader S1 adds S5, waits for that entry to commit, then removes S4
B. Leader S1 adds S5 and loses leadership before that entry commits; new leader S2 immediately appends a removal of S1
C. Leader S1 removes S4 and the cluster stays stable until it commits
D. S1 adds S5 using joint consensus, then crashes

*Answer:* B. Leader S1 adds S5 and loses leadership before that entry commits; new leader S2 immediately appends a removal of S1. Two changes from C started in different terms differ from each other by two servers, so their majorities ({S1, S4, S5} of D, {S2, S3} of E) need not overlap. With the fix, S2 first commits its term-2 no-op on a majority of C. Every majority of D then includes a server whose log ends in term 2, which refuses S1, so D can never commit.

Why the fix works, in Ousterhout's words quoted in the announcement: a leader must not start a new configuration while an older one is *incompletely replicated*, stored somewhere but uncommitted and still able to commit later. Committing an entry of its own term makes any such older entry impossible to commit, because servers holding the new entry will not vote for a candidate whose log ends in the older one. etcd's library follows the same spirit: a new leader appends an empty entry and rejects configuration changes until the entries already in its log at election time are applied.

**Catching up first.** A new server with an empty log can hurt availability: add a fourth server to three and lose one original, and commits need 3 of 4 with the newcomer far behind. The thesis therefore adds new servers as **non-voting** members first and copies the log in rounds; after a fixed number of rounds (such as 10), if the last round took less than an election timeout, the server is promoted, otherwise the change is aborted. etcd calls these **learners** (since v3.4): `member add --learner`, promoted only once caught up, at most one learner at a time, never a leadership-transfer target, and rejecting client requests other than serializable reads (etcd's name for a local read that may be stale) and member status.

**Removing the leader, and leadership transfer.** A leader removed from the configuration keeps managing the cluster without counting itself until $C_{new}$ commits, then steps down. Cleaner is **leadership transfer** (thesis section 3.10), also used for rolling restarts: the leader stops taking requests, brings the target's log fully up to date, and sends it **TimeoutNow**, which makes it start an election at once. etcd's library implements this.

**Animation: Leadership transfer with TimeoutNow**
1. S1 must restart for maintenance. It stops accepting new client requests, so its log stops growing.
2. S1 brings S2's log fully up to date with normal AppendEntries, so S2 holds every committed entry.
3. S1 sends TimeoutNow. It has the same effect as S2's election timer firing: S2 increments to term 8 and asks for votes at once, flagged as a transfer, so servers that heard from S1 recently still answer (lesson 10 shows why they otherwise ignore it).
4. S3 and S1 grant their votes (S2's log is up to date). S2 leads term 8; its higher term makes S1 step down. If no transfer completes within about an election timeout, S1 aborts and resumes service.

**Quiz:** A 3-server etcd cluster has one server that is down for good. You want to replace it. The thesis advises adding before removing; etcd's learner design recommends removing the unhealthy member first. Why does etcd's advice fit this case?
A. Adding a fourth voter raises the quorum to 3 while only 2 servers work, so the cluster loses quorum; removing the dead one first leaves 2 of 2
B. etcd does not support single-server changes
C. Removing first is always safer than adding first
D. Learners cannot be added to a 3-server cluster

*Answer:* A. Adding a fourth voter raises the quorum to 3 while only 2 servers work, so the cluster loses quorum; removing the dead one first leaves 2 of 2. The thesis's advice assumes healthy servers: add first and you can survive a failure during the swap. With one server already dead, adding a voter makes 4 members needing 3 votes with only 2 up. Removing the dead member gives a 2-server cluster that is fully up, then add the replacement (ideally as a learner).

> **key:** Every membership rule protects one thing: the overlap between the majority that made the last decision and the majority that makes the next. One server at a time keeps it within a term; committing a current-term entry before a change keeps it across terms.

## Lesson 10: Timing, disruptive servers and Pre-Vote

Lessons 8 and 9 covered reads and membership changes. This one is about timing: how long to wait before suspecting the leader, and how to stop a server that suspected wrongly, alone, from disrupting everyone else.

**Timeouts.** The paper's timing requirement is broadcastTime much smaller than electionTimeout, which is much smaller than MTBF (mean time between failures of one server). Broadcast time is the average time to send RPCs to every server in parallel and get their replies. It must be well below the election timeout so heartbeats arrive before followers give up on the leader, and the election timeout well below MTBF so elections are rare. Broadcast time is about 0.5 to 20 ms depending on storage, so the election timeout is likely 10 to 500 ms. In etcd's library time is counted in ticks, a unit the application advances by calling the library's Tick method from its own timer: it suggests setting `ElectionTick` to 10 times `HeartbeatTick` and randomizes each election timeout between `ElectionTick` and 2 times `ElectionTick` minus 1 ticks.

**Animation: How randomization range affects election collisions**
1. Simplified: n followers draw timeouts evenly over a range of width R; a collision is a second timer firing within d of the first, before its vote request lands. Each timer misses that window with chance about 1 minus d/R; risk is 1 minus that to the power n.
2. When R is smaller than d, timers always collide, which is the fixed-timeout case. Widening R from 50 to 150 ms cuts the risk from about 0.59 to 0.24. A collision only risks a split vote; it is not always one.
3. Slower disks or networks (larger d) push the curve up. That is why the election timeout must be much larger than the broadcast time.
4. More racing followers (a 9-server cluster has 8) also raise the risk. Randomness keeps it bounded rather than at 1.

**Disruptive servers.** A server cut off from the others keeps timing out and raising its term. When it reconnects, its high term forces the healthy leader to step down. The **Pre-Vote** extension from Ongaro's thesis (etcd: `PreVote`, whose recent-leader check needs `CheckQuorum` on) has a would-be candidate first ask whether a majority would vote for it; servers that recently heard from a leader say no, so the isolated server never increments its term.

**Animation: A partitioned server returns, with Pre-Vote**
1. S3 was cut off for minutes. With Pre-Vote, each timeout made it ask for pre-votes, which never reached a majority, so it never raised its term above 5.
2. The network heals. S3 times out again and sends PreVote for term 6. Pre-votes do not change anyone's term.
3. S2 heard from leader S1 within the election timeout, so it refuses; S1 is the leader and refuses too. S3 stays in term 5.
4. S1's next heartbeat reaches S3, which becomes a follower in the same term. Without Pre-Vote, S3 would return with a much higher term and force S1 to step down.

**CheckQuorum**, met with lease reads in lesson 8, is the matching rule for leaders: a leader steps down if an election timeout passes without a successful round of heartbeats to a majority (thesis section 6.2), so clients stop waiting on a leader that cannot commit. The thesis also has followers ignore RequestVote messages that arrive within the minimum election timeout of hearing from a leader (section 4.2.3), the rule lesson 8's lease reads rely on; etcd's library applies that rule when CheckQuorum is enabled, skipping it only for a sanctioned leadership transfer. Lesson 11 shows why Pre-Vote is not enough without CheckQuorum.

**Quiz:** With Pre-Vote enabled, a server returns after 10 minutes in a network partition. What happens to the current leader?
A. It steps down because the returning server has a much higher term
B. It must run a new election to admit the server
C. Nothing: the server never raised its term while isolated, and returns to follower when the leader's heartbeat reaches it
D. It is removed from the cluster configuration

*Answer:* C. Nothing: the server never raised its term while isolated, and returns to follower when the leader's heartbeat reaches it. While partitioned, the server could not get pre-votes from a majority, so it never incremented its term. On reconnecting, the other servers are still hearing heartbeats and refuse its pre-vote; once the leader's heartbeat reaches it, it settles as a follower in the same term.

> **key:** Timeouts only suspect failures. Pre-Vote stops a server that suspected wrongly, alone, from raising the term; CheckQuorum stops a leader that lost its majority from lingering. Neither touches safety, only who gets to lead.

## Lesson 11: Raft in production: commit latency and liveness under partial failures

In steady state Raft already uses the minimum number of messages: one round trip from the leader to half the cluster per entry. What is left to engineer is where the time goes. The thesis measures the spread: a disk write takes from about 100 microseconds on a fast SSD to 10 ms on a slow magnetic disk, and a round trip from 5 microseconds in an optimized datacenter network to 400 ms across the globe. Usually the disk flush or the network dominates; the *fsync, write-ahead logs and group commit* course covers what a flush costs and why.

**Write the leader's disk in parallel.** A naive leader flushes the new entry before sending it, then waits for followers to flush theirs: two flushes in series. The leader can instead send AppendEntries while its own write is in progress, using its own matchIndex to mean durably on its disk. It may even commit before its own write finishes if a majority of followers already flushed the entry, which is still safe. The etcd library lists this optimization and describes how applications enable it.

$$
T_{commit} \approx \max\Big(d_L,\; \big(\mathrm{RTT}_i + d_i\big)_{(k)}\Big), \qquad k = \lfloor n/2 \rfloor
$$
*A simple model, parallel write: d_L is the leader's flush, RTT_i + d_i is follower i's round trip plus flush, and the subscript (k) picks the k-th smallest: the leader plus the k fastest followers form a majority.*

**Animation: Commit latency: leader disk write in series or in parallel**
1. Model: 5 servers, every fsync 2 ms, follower round trips 0.5, 0.6, 30 and 32 ms. Naive order: the leader flushes its entry first, then sends AppendEntries.
2. Each follower needs RTT plus fsync after the send: F1 done at 2 + 2.5 = 4.5, F2 at 2 + 2.6 = 4.6. Commit needs the leader plus 2 followers, so it waits for F2: 4.6 ms.
3. Thesis section 10.2.1: the leader writes its disk in parallel with replication. Commit = max(2, 2.6) = 2.6 ms; the leader's own write left the critical path. Simplified: CPU and queueing ignored.

**Quiz:** Same model, 5 servers: leader flush 1 ms; followers' round trip plus flush are 1.2, 1.3, 41 and 46 ms, with the leader writing in parallel. Follower 2 (1.3 ms) crashes. What is the commit latency now?
A. 1.3 ms
B. 41 ms
C. 2.3 ms
D. 46 ms

*Answer:* B. 41 ms. A majority of 5 is the leader plus 2 followers. With follower 2 gone, the second-fastest live follower takes 41 ms, so commit = max(1, 41) = 41 ms. Losing one nearby replica can move a geo-distributed cluster's latency from local to cross-region even though it stays available.

**Batching and pipelining** (thesis section 10.2.2). Batching sends many entries in one AppendEntries and flushes them together, which raises throughput under load; LogCabin sends up to 1 MB per request, small enough to keep heartbeats frequent. Pipelining sends the next request before the previous one is acknowledged, by advancing nextIndex optimistically; the consistency check keeps this safe even if requests arrive out of order, and on a failure the leader falls back to the old nextIndex. One TCP connection per follower keeps reordering rare. Batching at the leader is the same idea as group commit in a database log.

etcd's library exposes these as knobs: `MaxSizePerMsg` limits each append message, `MaxInflightMsgs` limits how many append messages may be in flight to one follower, and `MaxInflightBytes` limits in-flight bytes. That last one caps throughput by Little's law (data in flight equals throughput times round trip), as the library's own comment works out: with a 1 MB limit, a follower 100 ms away is limited to 10 MB per second, and at 400 ms to 2.5 MB per second.

**Animation: In-flight limit caps replication throughput**
1. At most w bytes can be unacknowledged, and each byte waits one round trip, so throughput is at most w / RTT. With w = 1 MB this matches the etcd source: 10 MB/s at 100 ms, 2.5 MB/s at 400 ms.
2. Raising the limit to 4 MB lifts the cap fourfold for distant followers, at the cost of more memory and more data to resend after a failure.

**Liveness under partial failures.** On 2 November 2020 a partially failed switch at Cloudflare left one etcd member unable to reach the leader while both could still reach the third. Raft's model assumes servers are either reachable or not; here they disagreed. Cloudflare first called this a Byzantine failure and later added that it is better described as an omission fault. The etcd episode lasted until the switch recovered six minutes after it began misbehaving, but it set off a database failover that turned into a 6 hour 33 minute API and dashboard incident.

**Animation: Cloudflare, 2 November 2020: one degraded link**
1. A partially failed switch broke traffic between node 1 and leader node 3. Node 1 still reached node 2, and node 2 still reached node 3: the nodes disagreed about who was up.
2. Node 1 stopped hearing heartbeats and repeatedly started elections, voting for itself. Node 2 kept voting for node 3, which it could still reach.
3. The ties never produced a leader that node 1 could reach, and the repeated elections blocked writes: etcd was effectively read-only until the switch recovered, about six minutes after it began misbehaving.

Heidi Howard and Ittai Abraham analyzed the incident's lesson. Plain Raft cannot guarantee a stable leader under such faults: a server that reaches only part of the cluster keeps timing out and its higher terms depose the leader. **Pre-Vote** stops that, but alone it creates a new trap, shown below: an old leader that reaches only one follower keeps that follower refusing pre-votes, so nobody else can win. Adding **CheckQuorum** removes the trap, and with both, they argue, a server connected to a majority can always be elected and then kept. In etcd both are options in the library's Config (`PreVote`, `CheckQuorum`).

**Animation: Why Pre-Vote needs CheckQuorum (Howard and Abraham)**
1. S4 was elected leader, then lost every link except the one to S2; S5 has failed. S1, S2 and S3 are fully connected: a majority that could elect a leader.
2. S4 cannot commit (it reaches only S2) but keeps sending heartbeats to S2. S1 and S3 time out and start Pre-Vote; S2 refuses because it hears from its leader. Nobody can win.
3. With CheckQuorum, S4 steps down after an election timeout without a majority of responses. S2 stops hearing a leader, grants pre-votes, and S1, S2, S3 elect a stable leader.

**Quiz:** A cluster runs Raft with Pre-Vote but without CheckQuorum. A leader keeps a working link to exactly one follower and loses all others; the rest of the cluster is a connected majority. What happens?
A. The majority elects a new leader within one election timeout
B. The old leader keeps committing through its one follower
C. The cluster may be stuck: the follower still hearing heartbeats refuses pre-votes, so no candidate reaches a majority, and the old leader cannot commit
D. The follower that hears the leader starts its own election

*Answer:* C. The cluster may be stuck: the follower still hearing heartbeats refuses pre-votes, so no candidate reaches a majority, and the old leader cannot commit. This is Howard and Abraham's second example. Pre-Vote makes a voter refuse while it hears a leader; CheckQuorum would make that leader step down after an election timeout without majority responses, freeing its follower to vote.

Such faults are common enough to plan for. Alquraan and colleagues (OSDI 2018) studied 136 failures caused by network partitions in 25 widely used systems; most had catastrophic effects such as data loss or broken locks, and 29% needed only a **partial** partition, where some nodes can reach a server that others cannot. Their tool, NEAT, found 32 more failures in seven systems. The *Jepsen-style fault testing* course shows how to inject partial partitions yourself.

**Faults outside the model.** Raft and Paxos assume stable storage survives a crash intact. Paxos Made Live (Google, Chubby's Paxos log) reports that disks do get corrupted or wiped, and a replica that loses its state may renege on promises. Their fix: store a checksum in each file, leave a marker in GFS (the Google File System) so that a restart with an empty disk is detected, and have such a replica rejoin as a non-voting member until it has seen one complete Paxos instance that started after it began rebuilding. The *Deterministic simulation testing* course goes further into simulating storage faults.

> **key:** Commit latency is set by the majority's slowest member that you must wait for, not by the leader. Liveness under partial partitions needs both Pre-Vote and CheckQuorum, and storage that lies breaks the model entirely, so detect it.

## Lesson 12: The Paxos family: Flexible Paxos, EPaxos and Viewstamped Replication

Raft and Multi-Paxos are two members of a larger family. Each member keeps the same core, a quorum that must hear about earlier decisions, and changes one assumption: which quorums must overlap, whether there must be a leader, or whether replicas must write to disk. This lesson covers three members you will meet in papers and production, then settles how Raft and Paxos themselves differ.

**Flexible Paxos** (Howard, Malkhi and Spiegelman, 2016) observes that Paxos is conservative: phase-1 quorums need not overlap each other, nor phase-2 quorums each other. Only every phase-1 quorum must overlap every phase-2 quorum, which for counting quorums means $|Q_1| + |Q_2| > N$. Since phase 2 runs for every command and phase 1 only when the leader changes, you can shrink $Q_2$ and pay with a larger $Q_1$.

With N = 6, $|Q_2| = 3$ and $|Q_1| = 4$: replication waits for 3 acceptors instead of 4. Up to $|Q_2| - 1 = 2$ failures are always tolerated, as with majorities; with 3 failures the current leader can keep replicating but a new leader cannot be elected until someone recovers. TigerBeetle (a database for financial transactions) lists in its documentation exactly this pair for 6 replicas: replication quorum 3, view-change quorum 4.

**Animation: Flexible Paxos with 6 acceptors: phase-2 quorum 3, phase-1 quorum 4**
1. Six acceptors. Majority quorums would need 4 in both phases. Flexible Paxos only requires every phase-1 quorum to intersect every phase-2 quorum: 4 + 3 > 6.
2. Steady state: each command needs a phase-2 quorum of just 3, for example {A1, A2, A3}. Fewer acceptors per command means lower latency and tolerance of slow ones.
3. A new leader needs a phase-1 quorum of 4, for example {A3, A4, A5, A6}. Even this worst choice shares A3 with the last Q2, and A3 reports what was accepted.
4. Shrink Q1 to 3 and {A4, A5, A6} misses {A1, A2, A3} entirely: 3 + 3 is not more than 6, so a new leader could miss a chosen value. That pair is unsafe.

**Quiz:** Five acceptors. Which (phase-1 quorum, phase-2 quorum) size pair is safe under Flexible Paxos?
A. (3, 2)
B. (2, 3)
C. (4, 2)
D. (2, 2)

*Answer:* C. (4, 2). Safety needs every Q1 to meet every Q2, so |Q1| + |Q2| must exceed 5. Only (4, 2) gives 6. (3, 2) and (2, 3) sum to 5, so a 3-set and a disjoint 2-set can cover all five acceptors with no overlap. The price of (4, 2) is that electing a leader needs 4 of 5 acceptors up.

**EPaxos** (Moraru, Andersen and Kaminsky, SOSP 2013) removes the single leader. Any replica can lead a command. Commands that do not **interfere** (do not touch the same state) need no common order: with $N = 2F + 1$ replicas tolerating $F$ failures, the command leader sends PreAccept to a fast-path quorum of $F + \lfloor (F+1)/2 \rfloor$ replicas including itself, and if their replies agree the command commits in one round trip. If replies disagree because of an interfering command, a second, Paxos-style accept round with $F + 1$ replicas (the **slow path**) fixes the dependencies. Replicas then execute in an order built from the dependency graph: groups of commands that depend on each other in a cycle (strongly connected components) run in reverse dependency order, ordered inside each group by a sequence number. The paper's goals are optimal commit latency across datacenters, even load across replicas, and graceful slowdown when replicas are slow, which pays off most when commands rarely conflict. Leaderless protocols are harder to get right: a bug in EPaxos's recovery procedure was found years later (Sutra, 2020), and a 2021 re-evaluation, EPaxos Revisited, found that its gains depend strongly on how often commands conflict.

**Animation: EPaxos on 5 replicas: fast path and slow path**
1. Any replica can lead a command. R1 leads C1 and sends PreAccept to R2 and R3: with F = 2, the fast-path quorum is F + floor((F+1)/2) = 3 replicas, counting R1.
2. Neither saw an interfering command, so both reply with the same (empty) dependencies. Matching replies from a fast-path quorum: C1 commits after one round trip.
3. R5 leads C3, which writes the same key as C4 that R4 has seen. R4 replies with an extra dependency on C4; R3 does not. The replies disagree.
4. Slow path: R5 takes the union of dependencies and runs a Paxos accept round with a classic quorum of F + 1 = 3 replicas, then commits C3 with its dependency on C4.

**Viewstamped Replication** (VR) was first developed in the 1980s, at about the same time as Paxos and without knowledge of it; *Viewstamped Replication Revisited* (Liskov and Cowling, 2012) is the version to read. It maps closely onto Raft:

- A **view** is a term. The primary is not elected but computed: replicas take turns, round-robin by view number.
- Normal case: the primary assigns an **op-number**, sends Prepare, and an operation commits once f backups reply PrepareOK; the **commit-number** rides on later messages.
- **View change**: replicas exchange StartViewChange and send DoViewChange (with their log) to the next primary. It waits for f + 1, picks the log from the latest view in which its sender was normal, ties broken by largest op-number, and sends StartView.
- A **client table** deduplicates retries, like Raft's sessions.

Unlike Raft, VR Revisited needs no disk writes on the normal path: it relies on replicas failing independently, and a restarted replica recovers its state from f + 1 others. TigerBeetle's consensus (VSR in its docs) builds on it, adding durable storage and recovery from disk faults.

**Quiz:** In a VR view change the new primary receives DoViewChange from three replicas: (last normal view 4, op-number 17), (view 5, op 12), (view 5, op 14). Whose log does it adopt?
A. (view 4, op 17), the longest log
B. (view 5, op 12)
C. It merges all three logs
D. (view 5, op 14), latest normal view, then largest op-number

*Answer:* D. (view 5, op 14), latest normal view, then largest op-number. VR picks the log from the largest view in which the replica's status was normal, and only among those the largest op-number. The view-4 log may hold operations that never committed and were superseded in view 5, like Raft's preference for the later last term over a longer log.

**Two more names.** **Zab**, ZooKeeper's atomic broadcast ([Junqueira, Reed and Serafini, DSN 2011](https://www.cs.cornell.edu/courses/cs6452/2012sp/papers/zab-ieee.pdf)), is leader-based too; its transaction id (zxid) is an epoch plus a counter, like a term plus an index. It differs in how a leader takes over. Election may pick any live process, which then runs **discovery**: it gets a quorum to accept a new epoch and adopts the history of the follower with the latest epoch and highest zxid, copying any missing transactions. In **synchronization** a quorum accepts that history; only then does the leader broadcast. Raft lets only an up-to-date candidate win, so no entries move (Zab's paper lists that as an optimization). **Multi-Raft** is not to Raft what Multi-Paxos is to Paxos: it means one node hosts many Raft groups, one per shard ([CockroachDB](https://www.cockroachlabs.com/docs/stable/architecture/replication-layer) ranges, TiKV Regions). TiKV splits and merges Regions, persists all ready groups' appends in one RocksDB write batch and shares one connection per node pair.

**How different are Raft and Paxos, really?** Both rely on overlapping majorities and both cost one round trip to a majority per command in steady state. Howard and Mortier (2020) restated Multi-Paxos in Raft's terms and found the two differ **only in leader election**:

1. Their Paxos assigns terms to servers (server s may stand only in terms t with t mod n = s); Raft lets anyone stand in any term and relies on one vote per server per term.
2. Paxos voters vote for any candidate and send it their log entries, so the new leader updates its log; Raft voters only vote for an up-to-date candidate, so no entries move during the election.
3. A Paxos leader re-proposes uncommitted entries from earlier terms in its own term; Raft keeps their original term and needs the current-term commit rule of lesson 5.

Ongaro's user study found 33 of 41 participants rated Raft easier to implement and explain; Howard and Mortier conclude that much of that comes from the paper's presentation rather than from the algorithm.

**Quiz:** A Paxos leader and a Raft leader each find an uncommitted entry from an earlier term in their log after election. How do they treat it, according to Howard and Mortier?
A. Both discard it
B. Paxos re-proposes it with the leader's current term; Raft replicates it with its original term and commits it only via a later current-term entry
C. Raft re-proposes it with the current term; Paxos keeps the original term
D. Both commit it once it is on a majority

*Answer:* B. Paxos re-proposes it with the leader's current term; Raft replicates it with its original term and commits it only via a later current-term entry. This is difference 3 above. Because a Paxos leader re-tags the entry with its own term, counting replicas is enough; Raft keeps the old term forever, so a majority of copies is not proof of commitment (Figure 8).

> **key:** Consensus is safe without any timing assumptions; timing only buys availability (lease reads are the deliberate exception, trading a clock assumption for latency). Every production feature here (reads, reconfiguration, Pre-Vote) is checked against the same question: can two majorities that do not overlap make conflicting decisions?

## Sources

- [Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (Raft paper)](https://raft.github.io/raft.pdf)
- [Ongaro, Consensus: Bridging Theory and Practice (PhD thesis)](https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf)
- [Lamport, Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
- [The Raft Consensus Algorithm (raft.github.io)](https://raft.github.io/)
- [etcd-io/raft library README](https://github.com/etcd-io/raft)
- [etcd-io/raft source: Config (PreVote, CheckQuorum, ReadOnlyOption)](https://github.com/etcd-io/raft/blob/main/raft.go)
- [Raft paper talk, USENIX ATC 2014](https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro)
- [Ongaro, bug in single-server membership changes (raft-dev, 2015)](https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E)
- [etcd learner design](https://etcd.io/docs/v3.5/learning/design-learner/)
- [Howard, Malkhi and Spiegelman, Flexible Paxos: Quorum intersection revisited](https://arxiv.org/abs/1608.06696)
- [Moraru, Andersen and Kaminsky, There Is More Consensus in Egalitarian Parliaments (EPaxos)](https://www.cs.cmu.edu/~dga/papers/epaxos-sosp2013.pdf)
- [Liskov and Cowling, Viewstamped Replication Revisited](https://dspace.mit.edu/handle/1721.1/71763)
- [Howard and Mortier, Paxos vs Raft: Have we reached consensus on distributed consensus?](https://arxiv.org/abs/2004.05074)
- [Chandra, Griesemer and Redstone, Paxos Made Live](https://www.cs.utexas.edu/users/lorenzo/corsi/cs380d/papers/paper2-1.pdf)
- [Cloudflare, A Byzantine failure in the real world (2020 incident)](https://blog.cloudflare.com/a-byzantine-failure-in-the-real-world/)
- [Howard and Abraham, Raft does not Guarantee Liveness in the face of Network Faults](https://decentralizedthoughts.github.io/2020-12-12-raft-liveness-full-omission/)
- [Alquraan et al., An Analysis of Network-Partitioning Failures in Cloud Systems (OSDI 2018)](https://www.usenix.org/system/files/osdi18-alquraan.pdf)
- [Jepsen: etcd 3.4.3](https://jepsen.io/analyses/etcd-3.4.3)
- [Jepsen: etcd and Consul (2014)](https://aphyr.com/posts/316-call-me-maybe-etcd-and-consul)
- [MIT 6.5840 Lab 3: Raft](https://pdos.csail.mit.edu/6.824/labs/lab-raft1.html)
- [Maelstrom guide, chapter 6: Raft](https://github.com/jepsen-io/maelstrom/blob/main/doc/06-raft/index.md)
- [TigerBeetle internals: VSR](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/internals/vsr.md)
- [Junqueira, Reed and Serafini, Zab: High-performance broadcast for primary-backup systems (DSN 2011)](https://www.cs.cornell.edu/courses/cs6452/2012sp/papers/zab-ieee.pdf)
- [TiKV deep dive: Multi-raft](https://tikv.org/deep-dive/scalability/multi-raft/)
