# Consistency models: from linearizable to eventual

What replicated reads may return: linearizability, sequential and causal consistency and how causal order is enforced, CAP and PACELC, session guarantees, CRDTs and collaborative editing.

Storage, I/O and distributed · Core · 10 lessons · about 130 minutes · https://devdump.katkode.com/courses/consistency-models

Why it matters: Consistency models describe what replicated reads can return.

Prerequisites: [Replication and quorums: N, R, W and what they really buy you](https://devdump.katkode.com/courses/replication-quorums.md)

## What you will learn

- Explain a consistency model as a set of allowed histories and what makes one model stronger than another
- Decide whether a small history is linearizable or sequentially consistent by placing linearization points
- Explain why W + R > N quorums can still return older values and how ABD write-back fixes it
- Explain how COPS-style dependency checks and MongoDB cluster times enforce causal consistency
- Walk through the CAP proof, state what it does not cover, and classify systems with PACELC
- Choose a session-guarantee mechanism (sticky routing, position tokens, ConsistentRead) for a product need
- Explain why a CRDT merge must be commutative, associative and idempotent, and where strong eventual consistency sits
- Transform concurrent text edits with OT and contrast it with sequence CRDTs that need no ordering server

## Lesson 1: What a consistency model promises, and why replicas break it

From the replication course you know why we keep several copies of the data: to survive crashes and to spread read load. The price is that copies are updated at different moments. A client that reads from a copy that has not caught up sees an old value, called a **stale read**.

Whether a stale read is a bug depends on what the system promised. A **consistency model** is exactly that promise: a precise statement of which results reads are allowed to return when operations run concurrently on replicated or shared data.

**Animation: Alice tells Bob the score; Bob reads a lagging follower**
1. Simplified model: a writer sets score = 1 on the leader, which acknowledges at t = 10 ms. Replication to the follower takes 30 ms.
2. Alice reads from the leader at 12 to 14 ms and sees score = 1. Alice shouts the result across the room.
3. Bob reloads at 20 to 22 ms. The request hits the follower, which still has score = 0. Bob started after Alice finished, yet Bob sees an older state.
4. The follower applies the write at t = 10 + 30 = 40 ms. Any read there before 40 ms is stale. The gap is the inconsistency window.

This is the example Martin Kleppmann, author of the book Designing Data-Intensive Applications, uses to explain linearizability, the strongest model in this course, which lesson 2 defines. Bob knows their read started *after* Alice's read finished, because they heard Alice. The database cannot see that side channel, so if it wants to rule out Bob's surprise it must behave as if there were a single copy for everyone.

To talk about this precisely we need a small vocabulary, taken from the consistency reference of Jepsen, Kyle Kingsbury's project that tests real databases for consistency bugs:

- A **process** is a logically single-threaded client. It does one operation at a time.
- An **operation** (read, write, or compare-and-set, which writes a new value only if the current value equals an expected one) has an **invocation time** and, if it completes, a later **completion time**. Picture it as an interval.
- Two operations are **concurrent** if their intervals overlap.
- A **history** is the set of operations with their intervals and results.
- A **consistency model** is a set of histories: the ones the system is allowed to produce.

> **key:** Model A is **stronger** than model B when every history A allows is also allowed by B (A is a subset of B). Stronger models rule out more surprising results, and usually cost more coordination, latency or availability.

**Predict:** In the figure, suppose Bob had pressed reload at 12 ms, at the same moment as Alice, and got 0 while Alice got 1. Is that a surprise a single-copy system could also produce?

*Answer:* No. The write was acknowledged at 10 ms, so a read invoked at 12 ms starts after the write completed and must return 1, however it overlaps Alice's read. Overlapping another read gives no freedom; only overlapping the write does. Had Bob's read run during the write, say from 4 to 6 ms, a single copy could have served Bob just before the write took effect: the order Bob, write, Alice is legal. Concurrency with the write gives freedom; once the write has completed, it is gone.

> **tip:** Consistency models judge only what clients can observe: the values returned and when calls started and ended. They say nothing about how many replicas exist or how replication works inside.

**Quiz:** A system acknowledges a write, then a different client starts a read 5 seconds later and gets the old value. Which statement is correct?
A. This is always a bug in any replicated database
B. Whether it is allowed depends on the consistency model the system promises
C. It is allowed only if the two clients talk to the same replica
D. It cannot happen if the write was durably persisted

*Answer:* B. Whether it is allowed depends on the consistency model the system promises. A consistency model defines the allowed histories. Under eventual consistency (lesson 7), which only promises that replicas agree once writes stop, this stale read is legal. Under linearizability it is forbidden, because the read started after the write completed. Durability is a separate property: DynamoDB, for example, persists a write before acknowledging it, yet its default reads may still miss it.

**Quiz:** Model A allows histories {h1, h2}. Model B allows {h1, h2, h3}. Which is stronger?
A. B, because it accepts more behaviours
B. Neither; they are incomparable
C. A, because it is a subset of B
D. They are equivalent because both allow h1

*Answer:* C. A, because it is a subset of B. Stronger means fewer allowed histories. A is a subset of B, so every A history is also a B history and A rules out h3. Two models are incomparable only when neither set contains the other.

## Lesson 2: Linearizability: one copy, respecting real time

Herlihy and Wing defined **linearizability** in 1990. Informally: every operation appears to take effect atomically at a single instant, its **linearization point**, somewhere between its invocation and its completion. The results must match those of a single sequential copy executing the operations in the order of those points. Our examples use a **register**, the simplest shared object: a single variable that supports read and write.

Two consequences follow. Operations that overlap may be ordered either way. But if operation A completes before operation B is invoked, A must come before B.

$$
a.\text{end} < b.\text{start} \;\Longrightarrow\; a \prec_S b
$$
*In words: if a ends before b starts, then a must come before b in S, the single sequential order. So real-time precedence between non-overlapping operations is preserved, and S must obey the object's sequential rules (a read returns the latest write in S).*

Jepsen restates this with three constraints from Viotti and Vukolic's 2016 survey of consistency models: **SingleOrder** (one total order of all operations), **RealTime** (consistent with the real-time bound above) and **RVal** (return values obey the data type, for a register: a read returns the last write before it).

**Animation: Placing linearization points on a register x (starts at 0)**
1. Three overlapping operations: P1 writes 1 during [1, 4], P2 reads 1 during [2, 5], P3 reads 0 during [3, 6]. Is there a single order that explains both results?
2. P3's read returned 0, so its point must come before the write's. Put it at 3.2, just after P3 starts.
3. The write takes effect at 3.5, still inside its interval [1, 4].
4. P2's read takes effect at 4.5 and returns 1. Order rB, w1, rA is legal and every point lies in its interval: the history is linearizable. A script confirms it is the only valid order of the 6.
5. Now P3 reads again during [7, 9] and gets 0. P2 finished reading 1 at time 5, before 7, so this read must see 1 or newer. No order works: not linearizable.

> **warn:** A read that overlaps a write may return either the old or the new value. Once any read has returned the new value and completed, every later-starting read must return it too. Linearizability forbids the value from flickering back.

For small histories you can check linearizability by brute force: try every total order, keep those that respect real-time precedence and the register's rules. Real checkers prune this search heavily, because the number of orders grows factorially, but the definition is exactly this loop.

**Animation: A brute-force linearizability check**
1. The history from the figure: three overlapping operations. No operation ends before another starts, so real time constrains nothing here.
2. First order tried: w1, rA, rB. Real time is fine, so legal() replays it on a register starting at 0.
3. w1 sets x to 1. rA expects 1 and matches. rB expects 0 but x is 1, so legal() returns False.
4. Order rB, w1, rA: rB reads 0 from the initial state, w1 sets 1, rA reads 1. Both checks pass and the order is printed.
5. All 6 orders tried: only one is valid, matching the figure. Adding rC = 0 at [7, 9] would make real_time_ok reject every order where rC comes before rA or w1, and legal() rejects the rest, since rC would then have to read 1.

Herlihy and Wing proved two properties that make linearizability practical:

- **Locality**: a history is linearizable if and only if the operations on each individual object are linearizable. You can build and verify each object (each key, each queue) separately.
- **Nonblocking**: a pending call of a total operation (one defined in every state of the object, unlike a dequeue that must wait on an empty queue) never has to wait for another pending call to finish just to stay correct.

Jepsen notes that what counts as one object varies: some stores make single keys linearizable, others whole tables. For multi-object transactions with the same real-time guarantee, the term is **strict serializability**.

> **warn:** Linearizability is not serializability. Serializability is about transactions over many objects appearing in *some* serial order, with no real-time rule. Linearizability is about single operations on one object, *with* the real-time rule. Their combination is strict serializability. Transaction isolation levels are the subject of the mvcc-isolation-levels course.

**Quiz:** P1 writes x = 5 during [0, 10]. P2 reads x during [2, 3] and gets 5. P3 reads x during [4, 6] and gets the old value 0. Is this linearizable?
A. Yes, because all three operations overlap the write
B. No, because P2 completed reading 5 before P3 started, so P3 must see 5 or newer
C. Yes, because P3's read finished before the write finished
D. No, because P2 read 5 before the write had completed

*Answer:* B. No, because P2 completed reading 5 before P3 started, so P3 must see 5 or newer. P2's read ([2, 3]) completes before P3's read ([4, 6]) begins, so P2 precedes P3 in any valid order. P2 returned 5, so the write precedes P2, hence P3 too, and P3 must return 5. Reading a value before its write completes (P2) is fine: the write's point can be anywhere in [0, 10].

**Quiz:** Your service keeps each key linearizable on its own, using a separate replica group per key. A teammate worries that a history mixing single-key operations on many keys is therefore not linearizable as a whole. What does locality say?
A. Per-key linearizability implies the whole history of single-key operations is linearizable
B. The teammate is right; you need a global lock across groups
C. Locality only holds for sequential consistency
D. It depends on clock synchronization between groups

*Answer:* A. Per-key linearizability implies the whole history of single-key operations is linearizable. Herlihy and Wing's Theorem 1: a history is linearizable if and only if each object's sub-history is. This covers single-key operations. An atomic operation that touches two keys at once is a different object (or a transaction), which locality does not cover.

## Lesson 3: Weaker but useful: sequential and causal consistency

Linearizability ties the order of operations to the real-time clock. What if we drop that tie but keep a single order? Leslie Lamport defined **sequential consistency** in 1979 for multiprocessors: the result of any execution is the same as if all operations ran in *some* sequential order, and each processor's operations appear in that order in the order its program issued them.

So a sequentially consistent system may let a process lag far behind others, reading arbitrarily stale state. But all processes agree on one order, and once a process has seen some operation from another process, it never again sees a state before it.

**Predict:** P1 writes x = 1 during [1, 2]. Later, P2 reads x during [3, 4] and gets 0. Is the history linearizable? Is it sequentially consistent?

*Answer:* Not linearizable: the write completed before the read started, so the read must return 1. But it **is** sequentially consistent: the order r(x) = 0, then w(x,1) keeps each process's own program order (each did one operation) and obeys register rules. Our checker finds exactly that one order. Sequential consistency simply let P2 be behind.

A useful edge case: in lesson 2, P3 read 0 again during [7, 9] after P2 had read 1. That history fails linearizability, yet the order rB, rC, w1, rA is sequentially consistent: P3 is just slow. If instead **P2** itself read 0 after reading 1, it would fail sequential consistency too, because P2's own reads would go backwards.

**Animation: Sequential consistency is not local: two registers**
1. Each process writes one register, then reads the other, and both reads return the initial 0. Registers x and y start at 0.
2. Look at x alone: order P2 reads 0, then P1 writes 1. Legal and keeps program order. So the x sub-history is sequentially consistent.
3. y alone works the same way: P1 reads 0, then P2 writes 1. Each object on its own is sequentially consistent.
4. Combined: r(x)=0 must precede w(x,1), which precedes r(y)=0 in P1, which precedes w(y,1), which precedes r(x)=0 in P2. A cycle, so no single order exists. Checking all 24 orders confirms it.

> **key:** Herlihy and Wing showed sequential consistency is **not local**: every object can be sequentially consistent while the system as a whole is not. Linearizability is local, which is one reason it composes better.

**Causal consistency** relaxes further. It is built on Lamport's **happens-before** relation: operation a potentially caused b if a came earlier in the same process, or if b's process could have seen a's effect (for example by reading a value a wrote). Causal consistency requires that causally related operations appear in the same order everywhere. **Concurrent** operations, with no causal path between them, may be seen in different orders by different processes.

**Animation: The lunch chat: what each participant may see**
1. Attiya asks 'lunch?'. Barbarella and Cyrus each read it, then reply 'yes' and 'no' independently. Both replies causally follow the question, but not each other.
2. Allowed under causal consistency: participants see the two concurrent replies in different orders. Nobody sees a reply before the question.
3. Forbidden: Cyrus's replica shows 'yes' before 'lunch?'. That breaks happens-before, since Barbarella wrote 'yes' after reading the question.
4. A convergent causal system adds: once all replicas have the same operations, they agree on one order. Here everyone settles on lunch?, yes, no.

Why accept a weaker model? Availability. During a **partition**, a network fault that splits the nodes into groups that cannot reach each other, a causally consistent system can keep answering every client that stays with its server, while sequential consistency and linearizability cannot. Lesson 6 proves this and defines these availability levels precisely.

First, lesson 4 shows how a real store enforces causal order across data centers, and what that costs.

**Quiz:** Two users concurrently edit a shared document's title and description; neither saw the other's change. Under causal consistency, what is guaranteed about the order other readers see these edits in?
A. Readers may see them in different orders, since they are concurrent
B. Every reader sees them in the same order
C. The edit that was invoked first in real time is seen first
D. Each reader sees them in the order they reached the leader

*Answer:* A. Readers may see them in different orders, since they are concurrent. No causal path links the two edits, so causal consistency lets replicas apply them in either order. A single agreed order is what sequential consistency adds; real-time ordering is what linearizability adds. Convergent variants only require agreement eventually.

## Lesson 4: Implementing causal consistency: tracking dependencies

Lesson 3 defined causal consistency with the lunch chat: nobody may see a reply before the question it answers. This lesson shows how a store spread over several data centers actually enforces that.

The setting: three data centers A, B and C, each holding a full copy of the data. Clients talk only to their local data center, so reads and writes finish fast, and each write is copied to the other data centers in the background. Replication links have different delays, so copies can arrive in a different order from the one in which they were written.

**Predict:** Attiya writes 'lunch?' at A. Barbarella, at B, reads it and replies 'yes'. The link from A to C is slow (120 ms), the link from B to C is fast (30 ms). If C simply shows every write the moment it arrives, what can Cyrus at C see?

*Answer:* For a while Cyrus sees **'yes' with no question**. In the toy model 'yes' reaches C at 60 ms and 'lunch?' only at 120 ms, so for 60 ms C shows an answer to nothing. That breaks causal consistency: Barbarella wrote 'yes' after reading 'lunch?', so 'lunch?' happened before 'yes' and must be visible first everywhere. Nothing was lost; the copies merely arrived out of order.

**Animation: A reply that arrives before its question**
1. Toy model with fixed one-way delays: A to B 20 ms, B to C 30 ms, A to C 120 ms. Attiya writes 'lunch?' at A at t = 0.
2. 'lunch?' reaches B at 20 ms. Barbarella reads it at 25 ms and writes 'yes' at 30 ms. So 'yes' causally depends on 'lunch?'.
3. No checks: 'yes' arrives at C at 30 + 30 = 60 ms and is shown at once. 'lunch?' arrives at 120 ms. From 60 to 120 ms C shows a reply to a question it does not have.
4. With a dependency check, 'yes' carries 'depends on lunch?'. C holds it from 60 ms until 'lunch?' is visible at 120 ms, then shows both. Our script prints yes visible at 120 ms: a 60 ms visibility delay.

The fix is one rule. Each write carries its **dependencies**: the writes its client had already seen (read or written) when it issued this one. A replica may make a write that arrived from another data center visible only after all of that write's dependencies are visible locally.

Local writes need no check, because the client saw their dependencies in this very data center. And nobody waits for another data center to *answer*: the only thing delayed is the moment a replicated write becomes visible. That is why causal consistency can keep serving clients while links are slow or cut.

**COPS** (Clusters of Order-Preserving Servers, Lloyd and colleagues, SOSP 2011) is the classic system built this way. Each data center runs a cluster whose keys are spread over many nodes; within a cluster the store is linearizable. The client library keeps a **context**: the key-version pairs the client has read or written.

A put goes to the local cluster with the client's dependencies attached, then is copied to other clusters as `put_after(key, value, deps)`. The receiving node calls `dep_check(key, version)` on the local nodes that own each dependency; a check that finds the version missing blocks until it is written. Only when all checks succeed is the new version committed and readable.

Versions in COPS are **Lamport timestamps**: the high bits are a Lamport clock (a counter that respects happened-before, recalled from the clocks course), the low bits the node id. That gives every version of a key one global order, and so a built-in last-writer-wins rule for concurrent puts to the same key.

The paper names the result **causal+**: causal consistency plus **convergent conflict handling**, meaning concurrent writes to one key are resolved the same way at every replica, so replicas never stay permanently different. Lesson 3's 'convergent causal' scene is exactly this, and the paper notes that several earlier systems believed to be merely causal already gave causal+.

**Animation: Nearest dependencies: checking two writes instead of six**
1. A client context from the COPS paper (Figure 6). An arrow runs from a write to a later write that depends on it. Directly or through others, z4 depends on all six earlier writes.
2. Nearest dependencies are those with no other dependency of z4 in between. For z4 that is y1 and v6; a script that drops every dependency reachable through another one finds exactly these two.
3. If y1 is visible at C, then x3 and w1 already are, because y1 itself waited for them. v6 covers t2 and u1 the same way. So the node committing z4 issues two dep_check calls, not six.
4. The basic COPS client goes further: it stores only key-version pairs, and after a put it resets the context to that single put, since the new write already depends on everything before it.

```
# Toy model: when does DC C expose each replicated write?
delay = {("A", "C"): 120, ("B", "C"): 30}       # one-way ms
writes = {  # id: (origin DC, time written, nearest deps)
    "lunch?": ("A", 0, []),
    "yes":    ("B", 30, ["lunch?"]),  # Barbarella read lunch? at B first
}

def arrive(w):
    dc, t, _ = writes[w]
    return t + delay[(dc, "C")]

def visible(w, check_deps):
    if not check_deps:
        return arrive(w)
    # dep_check: hold the write until every dependency is visible at C
    deps = writes[w][2]
    return max([arrive(w)] + [visible(d, True) for d in deps])

for mode in (False, True):
    label = "dep checks" if mode else "no checks "
    print(label, {w: visible(w, mode) for w in writes})
```
*The timeline above as a toy model. Output when run: no checks {'lunch?': 120, 'yes': 60}; dep checks {'lunch?': 120, 'yes': 120}.*

Dependency tracking is not free:

- **Metadata.** Every write carries a dependency list. In COPS each get since the client's last put adds another nearest dependency, and the variant with multi-key read transactions (COPS-GT) stores full dependency lists with each value, so it adds garbage collection that drops dependencies once a write is committed in every data center.
- **Visibility delay.** A write becomes visible only as fast as its slowest dependency arrives: 60 ms of waiting in our toy model.
- **The alternative, vector clocks.** Earlier causal systems wrote every operation of a replica into one log stamped with a version vector and exchanged logs. COPS points out that this needs a single serialization point per replica, which limits scaling; explicit per-key dependencies let many nodes in a data center replicate independently. Vector clocks themselves are covered in the clocks course.

> **warn:** Causal reads of single keys can still combine badly. The COPS paper's example: Alice sets an album's access list to friends only, then adds private photos. Eve's get(ACL) may return the old public list and Eve's later get(album) the new private album. Each read is causally fine; together they leak. COPS-GT adds get transactions that return a causally consistent snapshot of several keys.

Production databases expose the same idea with less machinery. In MongoDB's [causally consistent sessions](https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/), the server returns an **operation time** and a **cluster time** with every read and acknowledged write in the session, and the session tracks them. On each later read the driver sets the `afterClusterTime` option of the read concern (MongoDB's per-read consistency setting); a server asked to read after time T waits until its oplog (MongoDB's replication log) has reached T.

Because a replica set's oplog is a single ordered log, one timestamp summarizes everything the session has seen, instead of a list of keys. The docs add a condition: all four session guarantees (read your writes and three relatives that lesson 7 defines) hold only for reads with `"majority"` read concern (return only data a majority of the replica set has acknowledged) and writes with `"majority"` write concern (acknowledged only once a majority has them).

> **key:** Causal consistency is enforced at the moment of **visibility**: a replica exposes a replicated write only after its dependencies are visible there. The client carries what it has seen, as a dependency list (COPS) or a single log position (MongoDB). No operation waits for a remote data center to reply.

**Quiz:** Data center C receives y1 from another data center. y1's nearest dependency is x3, which in turn depends on w1. When may C make y1 readable?
A. As soon as y1 arrives, since COPS reads never block
B. After a majority of data centers have acknowledged y1
C. Once x3 is visible at C; w1 must then already be visible too
D. Only after C has checked x3 and w1 separately

*Answer:* C. Once x3 is visible at C; w1 must then already be visible too. A replicated write is committed only after dep_check succeeds for its nearest dependencies. x3 itself was committed at C only after its own dependency w1, so checking x3 covers w1. No cross-data-center acknowledgement is needed, and reads never block because a write is not readable until its checks pass.

**Quiz:** A COPS client (the basic version, not COPS-GT) puts profile, getting version 4. It then gets photo (version 3) and album (version 5), and now puts a comment. Which nearest dependencies does the client library attach to the comment?
A. photo v3 and album v5 only, since the reads came last
B. profile v4 only, since the client's own put covers everything after it
C. None; servers work out dependencies on their own
D. profile v4, photo v3 and album v5

*Answer:* D. profile v4, photo v3 and album v5. After the put of profile the context holds just profile v4; each get adds its key-version pair, giving three entries. The basic client does not fetch the dependencies of what it reads, so it cannot know whether photo v3 already depends on profile v4. It sends all three as nearest dependencies, then resets the context to the comment alone.

## Lesson 5: Why quorum overlap alone is not linearizable, and the fix

In Dynamo-style replication, N replicas hold each key, a write waits for W acknowledgements and a read asks R replicas and keeps the value with the newest timestamp. Werner Vogels, Amazon's CTO, states the rule in their article *Eventually Consistent*: if W + R is greater than N, every read set overlaps every write set. It is tempting to conclude that overlapping quorums give linearizability. They do not, and the gap is instructive.

First, what overlap buys. Simplified model: a completed write sits on exactly W of N replicas and a read picks R replicas uniformly at random. The chance that the read misses every replica holding the write is the number of R-subsets drawn from the N minus W stale replicas over all R-subsets. N choose R counts the ways to pick R replicas out of N, so for N = 3, W = 1, R = 1 the chance is 2 choose 1 over 3 choose 1, which is 2 in 3.

$$
P(\text{miss}) = \binom{N-W}{R} \Big/ \binom{N}{R}
$$
*Ways to pick R replicas from the stale ones, over ways to pick R from all N. It is zero whenever R is greater than N minus W, because you cannot pick R replicas from fewer than R stale ones, and that is exactly W + R greater than N.*

**Animation: Chance a read misses a completed write (simplified model)**
1. Computed from the formula. N=3, W=1, R=1 misses 2 times in 3. Raising R or W lowers the miss rate.
2. Configurations with W + R greater than N (3,2,2 and 5,3,3) never miss a completed write. That is the overlap guarantee, and it is all quorums give on their own.

**Predict:** N = 3, W = 2, R = 2. A write of v1 is in flight: replica A has it, B and C do not yet. Reader R2 asks A and B and returns v1. After R2 finishes, reader R3 asks B and C. What can R3 return?

*Answer:* R3 gets v0 from both B and C and returns **v0**. The rule W + R greater than N held, but the write had not *completed* (it was on only one replica), so overlap promised nothing. R2's read finished before R3's started, and R2 saw v1, so linearizability required R3 to see v1 too. Kleppmann's Cambridge lecture notes use exactly this example.

**Animation: Quorum reads that go backwards (N=3, W=2, R=2)**
1. The writer sends set(x, v1) with timestamp t1 to all three. The copy to A arrives quickly; the copies to B and C are delayed in the network.
2. R2 reads from the quorum {A, B}. A answers (t1, v1), B answers (t0, v0). R2 keeps the newer timestamp and returns v1.
3. After R2 has finished, R3 reads from the quorum {B, C}. Both still hold v0, so R3 returns v0: a newer value was seen, then an older one. Not linearizable.

The fix is the **ABD algorithm** (Attiya, Bar-Noy and Dolev, 1995), as presented in Kleppmann's notes. Writes are unchanged. A read collects a quorum of replies, and if they disagree it **writes back** the newest value to the stale replicas, like read repair, and returns only once the newest value is stored on a quorum. Any later read's quorum then overlaps that quorum and must see the value.

**Animation: ABD: the reader writes back before returning**
1. Same start: only A has received (t1, v1).
2. R2 reads {A, B} and sees disagreement. Before returning, it sends (t1, v1) to B and waits for the ack. Now A and B, a quorum, hold v1.
3. R3 reads {B, C}. B now answers (t1, v1), so R3 returns v1 (and writes it back to C). The read can no longer go backwards.

> **key:** W + R greater than N guarantees that a read sees every *completed* write. Linearizability also needs reads to agree with each other while a write is in flight. ABD gets that by making each read finish only after its result sits on a quorum. This assumes strict quorums: sloppy quorums, which write to fallback nodes during failures, do not guarantee the overlap.

Limits worth knowing, from the same notes: ABD gives linearizable get and blind set, a write that ignores the old value (last writer wins). With several writers, each set first reads the highest timestamp from a quorum and uses one more than it, with client ids breaking ties. A linearizable **compare-and-set** is equivalent to **consensus**, getting replicas to agree on one value despite failures. The intuition: start with an empty register and let every process try CAS(empty, its own value); exactly one succeeds, and everyone then reads the same winner. The wait-free-algorithms course, outside this track, makes this precise with consensus numbers. It needs **total order broadcast**, where every replica delivers the same messages in the same order, for example the replicated log of Raft, a widely used consensus algorithm, built in the raft-paxos-consensus course. And in ABD every operation must hear from a quorum, so a node cut off from a majority cannot serve it; lesson 6 shows that some such refusal is unavoidable for any linearizable system.

**Quiz:** A Dynamo-style store uses N=3, W=2, R=2 with last-write-wins timestamps and no read write-back. Which anomaly can still occur?
A. A read missing a write that completed long ago
B. Two reads in sequence, the second returning an older value than the first while a write is in flight
C. A read returning a value that was never written
D. Writes being lost because W is not equal to N

*Answer:* B. Two reads in sequence, the second returning an older value than the first while a write is in flight. With W + R greater than N and strict quorums, every completed write is seen by later quorum reads. But during a write that has reached only some replicas, one read can see it and a later read can miss it, exactly the R2 then R3 pattern. ABD's write-back closes that gap.

**Quiz:** Why can't ABD alone implement a linearizable compare-and-set on a replicated register?
A. Because it uses timestamps instead of clocks
B. Because it requires W = N
C. Because ABD reads are not linearizable
D. Because replicas may apply concurrent CAS operations in different orders and disagree on which succeeded

*Answer:* D. Because replicas may apply concurrent CAS operations in different orders and disagree on which succeeded. ABD orders blind writes by timestamp, which is enough when a write ignores the old value. A CAS's outcome depends on the value it sees, so every replica must apply CAS operations in the same order. That is total order broadcast, which is equivalent to consensus.

## Lesson 6: CAP precisely: the proof, its limits and PACELC

Two replicas, one in Paris and one in Tokyo, and the cable between them is cut. A user in Paris sets x = 1 and gets an acknowledgement. A user in Tokyo then reads x. Tokyo can answer 0, which breaks linearizability because the read started after the write finished, or it can wait until the cable is repaired, which means not answering. There is no third option.

Eric Brewer stated this trade-off as a conjecture in 2000; Seth Gilbert and Nancy Lynch proved a precise version in 2002. This lesson walks through that proof, what it does and does not cover, and the more everyday trade-off that Daniel Abadi called PACELC.

Gilbert and Lynch's definitions are narrower than the slogan:

- **Consistency** means an **atomic** (linearizable) read/write object: one register, lesson 2's model.
- **Availability**: every request received by a non-failing node must result in a response. No time limit is set, but every such node must answer, even one cut off from all others.
- **Partition tolerance**: the network may lose arbitrarily many messages; during a partition every message between the two sides is lost.
- The **asynchronous network model**: there is no clock, and nodes decide only from the messages they receive and local computation. A node therefore cannot tell a slow message from a lost one.

> **key:** Theorem 1 (Gilbert and Lynch): it is impossible in the asynchronous network model to implement a read/write data object that guarantees both availability and atomic consistency in all fair executions (runs in which every non-failed node keeps getting to take steps), including those in which messages are lost.

**Animation: The CAP proof as a two-sided timeline**
1. Assume some algorithm gives both. Split the nodes into two non-empty groups G1 and G2 and lose every message between them. The register starts at v0.
2. Execution a1: Client 1 writes v1 at G1. Availability says the write must complete, so G1 acknowledges it even though it cannot reach G2.
3. Afterwards Client 2 reads x at G2. G2 has received nothing from G1, so this run looks to G2 exactly like run a2, in which no write ever happened. In a2 the read must return v0, and availability forces G2 to answer.
4. The read began after the write completed, so atomicity demands v1. Contradiction: no such algorithm exists. The only inputs were an asynchronous network, lost messages and the duty to answer.

Our brute-force checker from lesson 2 agrees with the last scene: the history 'write v1 during [0, 2], then a read returning v0 during [3, 4]' has no valid linearization. It *is* sequentially consistent, though, by ordering the read first, because the two operations come from different processes. The proof attacks linearizability's real-time rule; we will need a different history to rule out sequential consistency.

Two strengthenings in the same paper close the obvious escapes. Corollary 1.1: it does not help to demand linearizability only in runs where no message is lost while still answering in every run, because a node cannot tell a delayed message from a lost one, so such an algorithm would be linearizable in every run, which Theorem 1 forbids. Theorem 2: adding clocks (a partially synchronous network) does not help if messages can still be lost. What clocks do buy is a timeout: a system can be linearizable whenever no messages are lost and fall back to stale answers only when they are.

> **warn:** What CAP does not say. It covers one register and one model, linearizability. It says nothing about latency when there is no partition. Its availability is strict: Kleppmann notes that a leader-based database with excellent uptime is still 'unavailable' by this definition, since a node that cannot reach the leader cannot answer. And partition tolerance is an assumption about the network, not a feature you can drop: 'CA' only means assuming partitions never happen.

The impossibility is about *every* node answering. Peter Bailis and colleagues, in their work on highly available transactions, separate two levels of availability:

- **Total availability** (high availability in their paper): every client that can contact a correct server eventually gets an answer, whichever server that is, even during indefinitely long partitions.
- **Sticky availability**: a client gets an answer as long as it keeps talking to a server, or a set of servers, whose state reflects all of that client's own earlier operations.

Sticky is weaker, so anything achievable with total availability is achievable with sticky availability, but not the reverse. Jepsen's map colors every model by which level it can reach. Two guarantees used below are defined fully in lesson 7: **read your writes** (a client's reads reflect its own earlier writes) and **PRAM** (read your writes, plus no client ever sees an older state than it saw before, plus everyone sees each client's writes in the order issued).

**Animation: Two clients, one partition: what each availability level allows**
1. Client 1 writes x = 1 on S1, which is cut off from S2. With total availability S1 must accept the write and answer, without reaching S2.
2. Client 1's next request is routed to S2. S2 never saw the write and must answer anyway, so it returns x = 0. Read your writes fails, so it cannot be totally available (Bailis et al.).
3. Under sticky availability Client 1 keeps using S1, which reflects its own write, and reads 1. Read your writes, PRAM and causal consistency all fit this level: each client only needs its own history at hand.
4. Now Client 1 writes x on S1 and then reads y there; Client 2 writes y on S2 and then reads x there. Each server must answer from its own side, so both reads return 0.
5. That is lesson 3's history with no single order: our checker finds 0 valid orders out of 24. Stickiness cannot help, since each client already uses its own server. So sequential consistency is neither totally nor sticky available.

How far up can an always-available system go? Prince Mahajan, Lorenzo Alvisi and Mike Dahlin answered with a tight bound. Call a system **one-way convergent** if any two nodes can reach the same state with two one-way steps: s sends its updates to d, then d sends its updates to s, after which both return the same values for every object. Define **real-time causal** (RTC) consistency as causal consistency plus one rule: if u ends before v starts, v may not be ordered before u.

Their result: no model stronger than RTC can be provided by an always-available, one-way convergent system, and RTC can be. Their proof feeds any stronger system a workload under which it must block a read or write, fail to propagate updates between connected nodes, or produce an execution that RTC allows and the stronger model forbids. They also note that most systems advertised as causal already provide RTC.

**Quiz:** Which pair of guarantees can both be offered while staying sticky available during a network partition?
A. Linearizability and sequential consistency
B. Sequential consistency and causal consistency
C. Causal consistency and read your writes
D. Linearizability and read your writes

*Answer:* C. Causal consistency and read your writes. Per Jepsen and Bailis et al., causal consistency, PRAM (pipelined RAM, defined in lesson 7) and read your writes are sticky available. Sequential consistency and linearizability cannot be totally or sticky available: during a partition some nodes must refuse or block.

Abadi's 2012 article argues that CAP is the smaller of two trade-offs. CAP matters only during a partition, but replicating data forces a choice between consistency and latency *all the time*: waiting for other replicas before answering costs round trips, and over a wide-area network there is no way around it. Abadi folds both into **PACELC** (pronounced 'pass-elk'): if there is a **P**artition, choose **A**vailability or **C**onsistency; **E**lse, in normal operation, choose **L**atency or **C**onsistency.

PC does not mean 'fully consistent'. It means the system does not lower its consistency below its usual level when a partition happens, and gives up availability instead.

**Animation: Abadi's PACELC classification (2012)**
1. Default Dynamo, Cassandra and Riak give up consistency both ways: for availability in a partition and for latency otherwise. Raising R + W shifts the normal case toward consistency, though plain quorums never reach linearizability; Cassandra adds a Paxos path.
2. Fully ACID systems such as VoltDB/H-Store (an in-memory SQL database) and Google's Megastore, and also BigTable and HBase (wide-column stores), are PC/EC: they pay in availability and latency rather than weaken consistency.
3. PNUTS is PC/EL: reads may come from any replica, which is fast but possibly stale, yet during a partition a minority side refuses updates for data mastered elsewhere instead of accepting conflicts.
4. Abadi placed MongoDB (as of 2012) at PA/EC: consistent in normal operation, while an old primary cut off by a partition could hold writes that were later rolled back. Classifications describe defaults at the time, not laws.

The latency side has its own theorems, which Kleppmann surveys in *A Critique of the CAP Theorem*. With d the network delay:

- **Linearizable** reads and writes both take time proportional to d. Attiya and Welch proved a lower bound of u/2 for writes and u/4 for reads (Mavronicolas and Roth later raised reads to u/2), where u is the uncertainty in message delay, and in real networks u is close to d.
- **Sequential consistency** needs $|r| + |w| \ge d$ (Lipton and Sandberg), so one side can be instant: fast reads with slow writes, or the reverse.
- **Causal consistency** allows both to finish without waiting for the network at all.

The intuition for linearizability matches lesson 5: in a quorum algorithm such as ABD every operation hears from a majority, so it costs at least one round trip. Leader leases can answer reads locally, but only by relying on bounded clock skew, a timing assumption outside this model.

**Animation: Read latency as the network gets slower (simplified model)**
1. Simplified model: fixed delay d each way, plus local processing c. A local causal read ignores d. A read that must hear from a majority pays at least one round trip, 2d.
2. Lesson 5's ABD read writes back before returning when replicas disagree: two round trips, 4d. At d = 50 ms that is 200.5 ms against 0.5 ms for the local read.
3. Even with slow local work (c = 20 ms) the gap is set by the network. During a partition d is effectively unbounded, so delay-sensitive reads stop answering; that is CAP seen as latency.

**Quiz:** Which change to the setting makes Gilbert and Lynch's Theorem 1 argument stop applying?
A. Give every node a clock, while messages can still be lost
B. Allow nodes cut off from a majority to refuse requests
C. Use five nodes split three and two instead of two groups of one
D. Store a 64-bit integer instead of an arbitrary value

*Answer:* B. Allow nodes cut off from a majority to refuse requests. The proof needs G2 to answer the read; once an isolated node may refuse, a quorum system can stay linearizable (lesson 5's ABD does). Clocks do not help while messages can be lost (Theorem 2). Group sizes and value types are irrelevant: any split into two non-empty groups works.

**Quiz:** In normal operation your store serves reads from the nearest replica without contacting others, so they may be stale. During a partition, a side that cannot reach a key's master rejects updates to that key. Which PACELC class is this, and which system did Abadi put there?
A. PA/EL, like default Dynamo
B. PC/EC, like VoltDB
C. PA/EC, like MongoDB in 2012
D. PC/EL, like PNUTS

*Answer:* D. PC/EL, like PNUTS. Stale nearest-replica reads trade consistency for latency in normal operation (EL). Rejecting updates during a partition keeps consistency at its usual level and gives up availability (PC). Abadi describes exactly this for PNUTS and stresses that PC does not mean the system is fully consistent.

## Lesson 7: Eventual consistency, session guarantees and the model hierarchy

At the weak end sits **eventual consistency**, as Werner Vogels defined it: if no new updates are made to an object, eventually all accesses return the last updated value. The time until every observer is guaranteed to see an update is the **inconsistency window**. DNS is the classic example Vogels gives.

Kleppmann points out how weak this is: if updates never stop, the premise is never true. **Strong eventual consistency** (Marc Shapiro and colleagues, 2011) is more useful: every update eventually reaches every non-faulty replica, and any two replicas that have applied the same set of updates are in the same state, regardless of order. CRDTs, conflict-free replicated data types, are designed to give exactly that: counters, sets and other types whose concurrent updates merge to the same result in any order. Lesson 9 shows the idea with one example.

**Animation: How long the inconsistency window lasts (simplified model)**
1. Simplified model: each follower applies a write after an exponential delay with mean m, which exceeds t with probability e to the minus t over m. With m = 50 ms, a read 100 ms after the ack is stale with probability $e^{-2}$ = 0.135.
2. Asking two independent followers and keeping the newer value is stale only if both are: 0.018 at 100 ms. More replicas per read shrinks the window.
3. A slow link (m = 200 ms) stretches the window. Eventual consistency promises convergence, never a bound on how long it takes.

Between eventual and causal lie the four **session guarantees** introduced by Terry and colleagues in 1994 for Bayou, Xerox PARC's replicated storage system for often-disconnected mobile devices. A session is one client's sequence of operations:

- **Read your writes**: a read sees the session's own earlier writes.
- **Monotonic reads**: later reads never show an older state than earlier reads.
- **Writes follow reads**: a write is ordered after the writes the session had read.
- **Monotonic writes**: the session's writes are applied everywhere in the order issued.

PRAM (pipelined random access memory, from Lipton and Sandberg in 1988) is exactly the first two plus monotonic writes; causal consistency is all four together. Lesson 8 shows how real systems provide them.

**Animation: The single-object hierarchy and what survives a partition**
1. Arrows point from stronger to weaker models (adapted from the Jepsen map). Red cannot stay available under partition; pink is sticky available; green is totally available.
2. Linearizable implies sequential, which implies causal. Strict serializable adds multi-object transactions on top of linearizability.
3. Causal implies writes follow reads and PRAM; PRAM equals read your writes plus monotonic reads plus monotonic writes.
4. If every node must answer during a partition, Jepsen notes you keep writes follow reads, monotonic reads and monotonic writes, but lose read your writes and causal.

Two familiar systems sit at opposite ends:

- **Spanner**, Google's global database, by default (serializable isolation) provides external consistency for transactions (a transaction that commits before another starts is ordered first), which its docs describe as stronger than linearizability; default reads are strong, observing every transaction committed before the read started. How TrueTime's commit wait achieves this is covered in the clocks course (lamport-hybrid-logical-clocks).
- A relational database replicating asynchronously to a read replica gives eventual consistency on that replica, with an inconsistency window set by how often the log is shipped (Vogels). If the primary fails before shipping, the promoted backup returns old values: writes it never received were acknowledged, yet they are lost.

**Quiz:** A shopping cart service lets users add items while their phone is offline and syncs later. Which model fits, and what must you design for?
A. Strong eventual consistency; design how concurrent updates merge
B. Linearizability; design for leader failover
C. Sequential consistency; design a global order of carts
D. Read your writes only; no merging is needed

*Answer:* A. Strong eventual consistency; design how concurrent updates merge. Offline writes rule out any model that needs a quorum, so linearizable and sequential are out. With replicas accepting writes independently, concurrent edits will conflict, and convergence requires a deterministic merge (a CRDT or last-writer-wins, which can drop data).

**Quiz:** Which statement about consistency models is correct?
A. Eventual consistency bounds how stale a read can be
B. Sequential consistency forbids reading stale data
C. Causal consistency lets replicas show concurrent writes in different orders
D. Linearizability is the same as serializability

*Answer:* C. Causal consistency lets replicas show concurrent writes in different orders. Concurrent writes have no causal path, so causal replicas may order them differently. Eventual consistency gives no time bound; sequential consistency allows a process to lag arbitrarily; serializability concerns transactions with no real-time rule.

## Lesson 8: Session guarantees in production: tokens, stickiness and failover

Lesson 7 defined the four session guarantees. Each one rules out a specific surprise for a session S, and each is easiest to remember by one history that breaks it:

- **Read your writes** fails: S sets its bio on replica A, then reads from replica B, which has not received the write, and sees the old bio.
- **Monotonic reads** fails: S sees 5 likes on A, then 3 likes on B.
- **Writes follow reads** fails: S reads a post on A and replies; replica C applies the reply before the post, so C's readers see an answer to nothing.
- **Monotonic writes** fails: S sets its password to p1, then to p2; some replica applies p2 then p1 and keeps p1.

Bayou's answer, in Terry and colleagues' 1994 paper, was to let the client carry version vectors and pick a server that is far enough along:

**Animation: Read your writes with version vectors**
1. Index i counts writes first accepted by server i (S1, S2, S3). The session's writes were the 2nd write accepted at S1 and the 1st at S2, so its write vector is [2, 1, 0].
2. Before a read, the client checks that the server vector dominates the session vector (every entry at least as large). S1 has [3, 1, 2]: every entry is big enough, so S1 may serve the read.
3. S2 has [1, 3, 2]: it has seen only 1 write from S1, but the session needs 2. Reading there could hide the session's own write, so the client skips S2.
4. S3 has [2, 0, 4]: it has not yet received the session write that S2 accepted, so 0 < 1 fails. Only S1 qualifies; if S1 were unreachable the read would have to wait or fail.

That is Terry's practical implementation: the session manager keeps a write vector and a read vector, and picks any server whose vector dominates the ones the requested guarantees need. If no reachable server qualifies, the guarantee cannot be met right now, which is why Bailis et al. classify read your writes as only **sticky available**: you must keep using a server that has your writes.

Systems today mostly use three simpler mechanisms, aimed chiefly at read your writes and monotonic reads:

1. **Sticky routing.** Send every request of a session to the same replica. Its own writes are there, and its view only moves forward. Nothing extra is stored, but the guarantee lasts only while that replica stays up.
2. **A position token.** After each write the client keeps the position of that write in the replication log (a log sequence number, LSN, or a cluster time). A replica serves the read only once it has replayed up to the token; otherwise it waits, or the client tries another replica.
3. **Leader reads after a write.** In leader replication every write lands on the leader first, so the leader always has the session's writes. Reading from the leader for a while after writing gives read your writes, but the 'while' is a guess about replication lag: if lag exceeds it, the guarantee breaks.

**Animation: A position token: serve, wait or try elsewhere**
1. Toy model: log positions are small integers (real PostgreSQL LSNs look like 0/16B3748). The client's write commits at position 1200, and the client keeps 1200 as its token.
2. Replica A has replayed up to 1180, below the token, so it must not answer yet: an answer now could hide the client's own write.
3. Replica B is at 1250, past the token, so it can serve the read at once and the client sees its own bio.
4. Had the client stayed with A: replaying 0.5 positions per ms, A needs (1200 - 1180) / 0.5 = 40 ms to reach the token, then answers. Waiting costs latency, never correctness.

```
# Toy model: log positions as small integers; each replica replays
# 0.5 positions per ms. The client keeps the position of its last write.
replicas = {"A": 1180, "B": 1250}
RATE = 0.5

def route(token, max_wait_ms):
    ready = [r for r, pos in replicas.items() if pos >= token]
    if ready:
        return ready[0], 0.0              # can serve right now
    r = max(replicas, key=replicas.get)   # closest to the token
    wait = (token - replicas[r]) / RATE
    if wait <= max_wait_ms:
        return r, wait                    # wait for replay, then serve
    return "leader", None                 # give up: read from the leader

print(route(1200, 50))    # own write at 1200
print(route(1300, 50))
print(route(1300, 200))
print("A needs", (1200 - replicas["A"]) / RATE, "ms to reach 1200")
```
*A router for the token. Output when run: ('B', 0.0), ('leader', None), ('B', 100.0), A needs 40.0 ms to reach 1200. The 50 ms limit is a policy choice: past it, the read goes to the leader.*

Real systems expose these pieces directly:

- **MongoDB** builds the token into causally consistent sessions: the session carries the cluster time and the driver sends it as `afterClusterTime`, as lesson 4 showed.
- **PostgreSQL** gives you the two numbers to build one: `pg_current_wal_lsn()` on the primary returns the current write-ahead log write location, and `pg_last_wal_replay_lsn()` on a standby returns the last location it has replayed. An application can record the first after its commit and read from a standby only once the second has reached it.
- The server-side alternative is `synchronous_commit = remote_apply`, from the replication course: commits wait until the synchronous standbys have *applied* the change, so it is visible to queries there. The docs warn that this causes much larger commit delays, and every write pays it, not just the ones someone rereads.

Managed services expose the choice per request. **DynamoDB** reads are eventually consistent by default. Setting `ConsistentRead` to true on GetItem, Query or Scan returns data reflecting all prior successful writes; it is supported on tables and local secondary indexes, not on global secondary indexes or streams, and eventually consistent reads cost half as much. A secondary index lets you query by another attribute (a local one keeps the table's partition key, a global one uses another and updates asynchronously); a stream is the table's change log.

> **warn:** Stickiness breaks on failover. If a session's replica dies and the load balancer moves the session to a replica that is behind, the session can lose sight of its own writes and see time run backwards. Bailis et al. state it directly: read your writes requires stickiness. A token survives the move, because the new replica can compare its position with the token and wait or redirect.

Read your writes is about a **user**, not a device or a TCP connection. If someone posts from their phone and reloads on a laptop, the laptop's session has never seen the write. The token therefore has to travel with the user, for example stored with their server-side login session or account, and be attached to reads from any device.

MongoDB's documentation describes the same move between sessions: drivers can advance one session's operation time and cluster time to match another session's, so that the second session's reads are causally after the first's writes.

**Quiz:** Product requirement: after posting a comment, the author must see it on reload from any of their devices; other users may see it a few seconds later. Which mechanism meets this most cheaply?
A. Make every read linearizable by routing it through a consensus leader
B. Stick each device's connection to one replica
C. Set synchronous_commit = remote_apply so standbys have applied each commit before it returns
D. Store a per-user log position token with the account and make replicas wait for it

*Answer:* D. Store a per-user log position token with the account and make replicas wait for it. Only the author needs read your writes, across devices. A per-user token gives exactly that, costing a short wait on lagging replicas and only for that user. Per-device stickiness misses the other devices. remote_apply (if reads go only to the synchronous standbys) and linearizable reads also work, but they slow every commit or every read for everyone.

**Quiz:** A feed shows a post's like count, read from a random replica on every reload. A user sees 5 likes, reloads and sees 3, though nobody unliked. Which guarantee broke, and what is the cheapest fix?
A. Read your writes; route this user's reads to the leader
B. Monotonic reads; keep the highest log position this session has read and only read from replicas at or past it
C. Writes follow reads; delay the user's own likes until the post is replicated
D. Linearizability; nothing weaker can prevent this

*Answer:* B. Monotonic reads; keep the highest log position this session has read and only read from replicas at or past it. The user wrote nothing, so read your writes is not involved; the view went backwards, which is monotonic reads. A read position token, or sticking the session to one replica, prevents it without coordinating other users. Linearizability also prevents it, at far higher cost.

**Quiz:** A session sticks to replica A. A crashes and the load balancer moves the session to replica B, which is 2 seconds behind. With sticky routing as the only mechanism, what can go wrong?
A. Nothing: stickiness to any replica is enough
B. Only monotonic writes can break, because B reorders writes
C. Read your writes and monotonic reads can break; a position token would let B wait until it has caught up
D. The session must abort, since no replica has its writes

*Answer:* C. Read your writes and monotonic reads can break; a position token would let B wait until it has caught up. B may lack the session's latest writes (read your writes) and may show an older state than A did (monotonic reads). Writes still exist on the leader and will reach B. A token carried by the client lets B detect that it is behind and wait or redirect, which sticky routing alone cannot do.

## Lesson 9: CRDTs: merging without coordination

A like counter starts at 0 on two replicas that cannot talk for a while. Replica A records 2 likes, replica B records 1. When they reconnect, how should they merge?

Taking the larger value gives 2 and loses a like. Adding the values gives 3, but sync messages get retried: if B's state arrives twice, adding gives 4. We need a merge that gives the right answer whatever order states arrive in, and however many times. Data types built with such merges are **CRDTs**, conflict-free replicated data types.

Recall **strong eventual consistency** from lesson 7: replicas that have received the same updates are in the same state. Preguiça, Baquero and Shapiro define a CRDT as a data type that delivers this: any replica can be modified without coordinating with others, and replicas that have received the same updates reach the same state deterministically. In the **state-based** style, replicas send their whole state and the receiver combines it with its own using a merge function, written $\sqcup$ ('join'). (The other style, operation-based, sends operations instead and needs stronger delivery guarantees.)

$$
s_1 \sqcup s_2 = s_2 \sqcup s_1, \qquad (s_1 \sqcup s_2) \sqcup s_3 = s_1 \sqcup (s_2 \sqcup s_3), \qquad s \sqcup s = s
$$
*Commutative, associative, idempotent. With every update only growing the state, states form a join semilattice and merge returns the least upper bound (Shapiro et al., as summarized by Preguiça et al.).*

Each law answers a network problem. **Commutative**: the order in which states arrive does not matter. **Associative**: it does not matter which replicas merged with which first. **Idempotent**: merging the same state twice changes nothing, so duplicates are harmless.

That is why, as Kleppmann's notes put it, a state-based CRDT can use unreliable best-effort broadcast: lost or repeated messages do no harm as long as replicas eventually exchange their latest states. It is also why such merges fit replication that does not broadcast at all, such as the quorum writes of lesson 5 or background anti-entropy syncs between replicas.

**Animation: A G-Counter on three replicas**
1. Each replica holds one count per replica: the entries are A, B, C, and the last cell is the value, their sum. All start at 0.
2. Offline, A increments twice, B once, C three times. Each touches only its own entry.
3. A merges B's state by taking the larger of each entry: [2, 1, 0], value 3. If B's state arrives again, the maxima do not change, so the value stays 3.
4. A merges C: [2, 1, 3] = 6. C merges A's new state and B merges C's: everyone has [2, 1, 3]. Any of the 6 merge orders gives 6.

That is the **G-Counter** (grow-only counter), as written by Almeida, Shoker and Baquero: one entry per replica, increment touches only your own entry, the value is the sum, and merge takes the maximum of each entry. The maximum is safe because each entry is written by one replica and only grows, so the larger number is simply the newer one. Adding entries instead would count a re-sent state twice.

The same recipe gives counters that also decrement, registers and sets. The course CRDTs and eventual consistency builds them in depth, along with operation-based and delta-state CRDTs.

The simplest conflict policy fits this mold too. A **last-writer-wins (LWW) register** keeps the write with the larger (timestamp, replica id) pair: replicas converge, but concurrent writes silently lose all but one value, and a skewed clock can make an older write win. Keeping every concurrent value for the reader to resolve, as Dynamo's siblings do, avoids the loss.

Sets show why the merge semantics matter, not just convergence. Recall Dynamo's shopping cart from the replication course: merging sibling carts by plain union can bring deleted items back. An **add-wins** set (the observed-remove set, or OR-Set) defines a remove to cancel only the adds it has seen. With a cart holding a and b, replica A removes b while replica B concurrently adds c: the OR-Set merge gives {a, c}, while union of {a} and {a, b, c} gives {a, b, c}, so b resurfaces. Both converge; only one matches what users meant. How the OR-Set tracks this with tags and tombstones is covered in CRDTs and eventual consistency.

Some things cannot be merged, which ties CRDTs back to the hierarchy. Preguiça et al. give an auction: bids can be collected without coordination, but closing it and picking one winner needs global agreement. Invariants such as 'stock never goes negative' also need coordination, or an escrow split of the allowed decrements between replicas. CRDTs live at strong eventual consistency; anything that must rule out a concurrent action needs a stronger model.

The same survey lists Riak, Redis Enterprise and Akka among storage systems offering CRDTs.

**Quiz:** A teammate proposes a state-based counter whose merge adds the two states entry by entry, so merge({A: 2}, {A: 2}) = {A: 4}. What is wrong?
A. Nothing; addition is commutative and associative, so replicas converge
B. It is not idempotent: a duplicated or re-sent state is counted again
C. It is not commutative, so arrival order changes the result
D. It needs causal delivery, which state-based CRDTs never have

*Answer:* B. It is not idempotent: a duplicated or re-sent state is counted again. Addition is commutative and associative, but merging a state with itself must change nothing. Gossip and retries redeliver states, so this counter keeps growing past the true total. Taking the maximum of each entry, the G-Counter merge, is idempotent because each entry is written by one replica only.

**Quiz:** Which feature cannot be built as a CRDT alone, without any coordination between replicas?
A. Counting page views across regions
B. A set of tags that users add and remove
C. A per-user last-seen timestamp where the latest value should win
D. Ensuring that at most one user gets the last seat on a flight

*Answer:* D. Ensuring that at most one user gets the last seat on a flight. Two replicas could each sell the last seat before hearing from the other, and no merge can undo two promises. That needs agreement or an escrow split of the seats. Views are a G-Counter, tags an add-wins set, and last-seen an LWW register, all mergeable without coordination.

## Lesson 10: Collaborative editing: operational transformation and sequence CRDTs

Collaborative editors such as Google Docs apply your keystrokes to your local copy at once and sync later, so two users' copies briefly differ. Treat the text as a list of characters edited by index, and trouble appears fast.

The document is 'abc'. User 1 inserts X at index 1; at the same moment user 2 deletes index 2, the 'c'. Each applies their own edit, then the other's edit exactly as it was sent.

**Animation: Index-based edits diverge, transformed edits converge**
1. Both start from 'abc'.
2. Local edits: user 1 inserts X at index 1 and has 'aXbc'; user 2 deletes index 2 and has 'ab'.
3. Raw remote edits: user 1 deletes index 2, which is now 'b', giving 'aXc'. User 2 inserts X at 1: 'aXb'. Same edits, different documents.
4. Transformed: user 1 shifts the delete past its own insert, to index 3, and deletes the 'c'. User 2's insert at 1 needs no change. Both have 'aXb'.

**Operational transformation** (OT) fixes this by rewriting incoming operations. Kleppmann's notes define a function $T(op_1, op_2)$: given an incoming operation $op_1$ and a concurrent local operation $op_2$ that has already been applied, it returns an operation with the effect $op_1$ intended. The notes work through inserts only and skip deletes; for plain inserts and deletes the usual rules, which our script checks, are:

- Insert after an insert at a lower index: shift right by one. Equal indices need a tie-break, such as site id, that both sides apply the same way.
- Insert after a delete at a lower index: shift left by one.
- Delete after an insert at the same or a lower index: shift right by one.
- Delete after a delete: shift left if the other was lower; if both deleted the same character, do nothing.

```
def apply(doc, op):
    if op[0] == "ins":
        _, i, ch, site = op
        return doc[:i] + ch + doc[i:]
    _, i, site = op
    return doc[:i] + doc[i + 1:]

def T(op, other):
    """Rewrite op so it can run after the concurrent op `other`."""
    i, j = op[1], other[1]
    if op[0] == "ins" and other[0] == "ins":
        keep = i < j or (i == j and op[-1] < other[-1])  # site id breaks ties
        return op if keep else ("ins", i + 1, op[2], op[3])
    if op[0] == "ins":                       # other is a delete
        return op if i <= j else ("ins", i - 1, op[2], op[3])
    if other[0] == "ins":                    # op is a delete
        return op if i < j else ("del", i + 1, op[2])
    if i == j:
        return None                          # both deleted the same char
    return op if i < j else ("del", i - 1, op[2])

doc = "abc"
o1 = ("ins", 1, "X", 1)    # user 1
o2 = ("del", 2, 2)         # user 2 deletes 'c'
print("raw:        ", apply(apply(doc, o1), o2), apply(apply(doc, o2), o1))
print("transformed:", apply(apply(doc, o1), T(o2, o1)),
      apply(apply(doc, o2), T(o1, o2)))
print(T(o2, o1))
print(T(("ins", 3, "s", 2), ("del", 0, 1)))
```
*Output when run: raw: aXc aXb, transformed: aXb aXb, then ('del', 3, 2) and ('ins', 2, 's', 2). A separate check of every pair of single edits on 'abc' (49 pairs) found no divergence.*

Real editors also transform formatting and many concurrent operations, which is where OT gets complicated. Kleppmann's notes name its structural limit: OT relies on communication through **total order broadcast**, so in practice a designated server sequences all operations, or a consensus algorithm does. Google Docs resolves conflicts with OT, and Google Wave's version of it was based on Jupiter, a Xerox PARC research system with the same central-server design.

The alternative avoids indexes altogether. A **sequence CRDT** gives every character a unique identifier that never changes as text is inserted or deleted around it, so concurrent edits can be applied in any order without a sequencer.

**Animation: A sequence CRDT with dense positions**
1. Kleppmann's notes: each character gets a number strictly between 0 (document start) and 1 (end). 'BC' has B at 0.5 and C at 0.75; start and end markers are internal.
2. User A inserts 'A' before B: the midpoint of 0.0 and 0.5 is 0.25. Concurrently user B appends 'D' after C: the midpoint of 0.75 and 1.0 is 0.875.
3. Each replica adds the other's character and sorts by position: both read 'ABCD'. Two inserts at the same number are ordered by node id. Deletes name (position, node id) and travel by causal broadcast, so an insert is delivered before its delete.

Convergence alone is not the whole story. Kleppmann, Gomes, Mulligan and Beresford point out that strong eventual consistency is necessary but not sufficient for an editor: a replica that sorted all characters alphabetically would converge too. With dense positions, two users typing at the same spot can have their characters **interleaved** letter by letter, and they found this in open-source Logoot and LSEQ implementations. Designs such as RGA, which anchor each character to the one typed before it and keep deleted characters as tombstones, avoid the worst of it; CRDTs and eventual consistency walks through RGA, interleaving and production text CRDTs.

Applications rarely implement this themselves. Libraries such as [Automerge](https://automerge.org/docs/hello/) and [Yjs](https://docs.yjs.dev/) package CRDTs as shared data structures: each device edits a local copy, even offline, and concurrent changes merge so every copy ends up the same without a central server resolving conflicts. Kleppmann and colleagues call software built this way, data stored first on the user's own device and synced in the background, **local-first** software.

> **key:** Index positions shift under concurrent edits. OT rewrites the indices of incoming operations, which is simple per pair but in practice relies on one server to order all operations. Sequence CRDTs give characters permanent ids and need no ordering service, at the cost of extra metadata. Both converge; avoiding interleaving is an extra property to check.

**Quiz:** The document is 'cat'. User 1 deletes index 0 ('c'). Concurrently user 2 appends 's' with insert at index 3. User 1 now receives user 2's insert. Under the transformation rules above, what should user 1 apply?
A. Insert 's' at index 3, unchanged
B. Insert 's' at index 4
C. Insert 's' at index 2
D. Nothing, because the delete cancels the insert

*Answer:* C. Insert 's' at index 2. A delete at a lower index (0) removed one character before the insert's position, so the insert shifts left: index 3 becomes 2, and 'at' becomes 'ats'. User 2 transforms user 1's delete against its own insert at a higher index, leaves it at 0, and also gets 'ats'.

**Quiz:** In the dense-position example, 'BC' has B at 0.5 and C at 0.75. One user inserts X between B and C while another concurrently inserts Y there, and both pick 0.625. How do the replicas still converge?
A. A server rejects one of the inserts and the user retries
B. Each replica applies inserts in arrival order, which is the same everywhere
C. Ties at the same position are broken by node id, so every replica sorts X and Y the same way
D. The second insert is transformed to a new index, as in OT

*Answer:* C. Ties at the same position are broken by node id, so every replica sorts X and Y the same way. Characters are ordered by (position, node id), a fixed total order that does not depend on arrival order, so every replica that has both inserts reads the same text. No server or transformation is involved; that independence from delivery order is what separates sequence CRDTs from OT.

**Quiz:** Which statement about OT and sequence CRDTs is correct?
A. OT as used in practice relies on a server or consensus to put operations in one order; sequence CRDTs do not
B. Sequence CRDTs need total order broadcast; OT works with any delivery order
C. Both rule out interleaving of concurrent insertions by construction
D. OT needs unique ids for every character

*Answer:* A. OT as used in practice relies on a server or consensus to put operations in one order; sequence CRDTs do not. Kleppmann's notes: OT requires total order broadcast, which in practice means a central sequencer or consensus, while a sequence CRDT's unique ids let operations be applied as they arrive. Interleaving is a separate property: Logoot and LSEQ converge yet interleave.

## Sources

- [Herlihy and Wing, Linearizability: A Correctness Condition for Concurrent Objects (1990)](https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf)
- [Lamport, How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs (1979)](https://lamport.azurewebsites.net/pubs/multi.pdf)
- [Jepsen: Consistency Models](https://jepsen.io/consistency/models)
- [Kleppmann, Concurrent and Distributed Systems lecture notes (Cambridge)](https://www.cl.cam.ac.uk/teaching/2425/ConcDisSys/dist-sys-notes.pdf)
- [Vogels, Eventually Consistent (2008)](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)
- [Terry et al., Session Guarantees for Weakly Consistent Replicated Data (1994)](https://www.cs.cornell.edu/courses/cs734/2000FA/cached%20papers/SessionGuaranteesPDIS_1.html)
- [Bailis et al., Highly Available Transactions: Virtues and Limitations](https://arxiv.org/abs/1302.0309)
- [Viotti and Vukolic, Consistency in Non-Transactional Distributed Storage Systems](https://arxiv.org/abs/1512.00168)
- [Gilbert and Lynch, Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://www.comp.nus.edu.sg/~gilbert/pubs/BrewersConjecture-SigAct.pdf)
- [Kleppmann, Please stop calling databases CP or AP](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html)
- [Amazon DynamoDB: read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
- [Google Cloud Spanner: TrueTime and external consistency](https://cloud.google.com/spanner/docs/true-time-external-consistency)
- [Lloyd et al., Don't Settle for Eventual: Scalable Causal Consistency for Wide-Area Storage with COPS (SOSP 2011)](https://www.cs.cmu.edu/~dga/papers/cops-sosp2011.pdf)
- [MongoDB: Causal Consistency and Read and Write Concerns](https://www.mongodb.com/docs/manual/core/causal-consistency-read-write-concerns/)
- [MongoDB: Read Concern (afterClusterTime)](https://www.mongodb.com/docs/manual/reference/read-concern/)
- [Mahajan, Alvisi and Dahlin, Consistency, Availability, and Convergence (UTCS TR-11-22)](https://www.cs.cornell.edu/lorenzo/papers/cac-tr.pdf)
- [Abadi, Consistency Tradeoffs in Modern Distributed Database System Design (IEEE Computer 2012)](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)
- [Kleppmann, A Critique of the CAP Theorem](https://arxiv.org/abs/1509.05393)
- [PostgreSQL documentation: Write Ahead Log settings (synchronous_commit)](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [PostgreSQL documentation: System Administration Functions (WAL LSNs)](https://www.postgresql.org/docs/current/functions-admin.html)
- [Preguiça, Baquero and Shapiro, Conflict-free Replicated Data Types (CRDTs)](https://arxiv.org/abs/1805.06358)
- [Almeida, Shoker and Baquero, Delta State Replicated Data Types](https://arxiv.org/abs/1603.01529)
- [Kleppmann, Gomes, Mulligan and Beresford, Interleaving Anomalies in Collaborative Text Editors (PaPoC 2019)](https://martin.kleppmann.com/papers/interleaving-papoc19.pdf)
