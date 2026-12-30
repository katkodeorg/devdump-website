# CRDTs and eventual consistency

How replicas that accept writes independently still converge: semilattice merges, state, op and delta CRDTs, counters, sets, maps, text, trees, garbage collection, and what still needs coordination.

Storage, I/O and distributed · Advanced · 19 lessons · about 210 minutes · https://devdump.katkode.com/courses/crdts-eventual-consistency

Why it matters: CRDTs let replicas accept writes independently and still converge, powering local-first and collaborative apps.

Prerequisites: [Replication and quorums: N, R, W and what they really buy you](https://devdump.katkode.com/courses/replication-quorums.md), [Clocks: Lamport, vector and hybrid logical clocks](https://devdump.katkode.com/courses/lamport-hybrid-logical-clocks.md)

## What you will learn

- Explain strong eventual consistency and why a join-semilattice merge with inflationary updates guarantees it
- Compare state-based, operation-based and delta-state CRDTs by what each needs from the network
- Choose counter, register and set semantics (LWW, multi-value, add-wins, remove-wins) for a given field
- Trace how dots, causal contexts and version vectors replace tombstones in sets, registers and maps
- Explain how RGA and Fugue order concurrent text inserts and what interleaving is
- Apply the replicated tree move algorithm and causal stability for garbage collection
- Decide with I-confluence when an invariant needs coordination or an escrow type like the Bounded Counter

## Lesson 1: Two offline replicas and the merge problem

Ana and Ben share a grocery list that lives on both phones: [milk]. On a plane, Ana adds eggs. In a tunnel, Ben adds bread. Neither phone can reach the other or any server.

When both reconnect, a person knows the answer at once: milk, eggs, bread. A replicated system has to produce that answer by itself, on every device, whatever order the sync messages arrive in, and however many times they are retried. This course is about data types that do exactly that.

You already know three ways to handle concurrent writes from *Replication and quorums: N, R, W and what they really buy you*. Each falls short here:

- **Last-writer-wins (LWW)**: keep the copy with the larger timestamp. Either eggs or bread silently disappears.
- **Siblings**: keep both versions and hand them to the application, as Dynamo and Riak do. Nothing is lost, but every application must write its own merge, and naive merges bring deleted items back.
- **Consensus**: make every write wait for a majority of replicas (Raft, Paxos). Nothing is lost and nothing conflicts, but a phone on a plane cannot reach a majority, so it cannot write at all.

**Animation: Offline edits, then sync with last-writer-wins**
1. Both phones start with the list [milk] and lose their network connection.
2. Ana adds eggs locally. Ana's phone stamps the whole list with its clock time, 10.
3. Ben adds bread locally, stamped 12. Both edits are valid and neither phone knows about the other.
4. Back online, each phone sends its whole list with its timestamp.
5. LWW keeps the list with the larger timestamp on both phones. They agree, but Ana's eggs are gone and nobody was told.
6. A merge that understands the data type (here: union of items) keeps both edits, and gives the same result in either direction.

Two consistency definitions frame the rest of the course. Kleppmann's Cambridge notes quote Vogels' **eventual consistency**: "if no new updates are made to an object, eventually all reads will return the last updated value". That is weak: it promises nothing while updates keep arriving, and it does not say what "last" means when two writes were concurrent.

**Strong eventual consistency** (SEC), from Shapiro and colleagues, adds two precise properties:

- **Eventual delivery**: every update made at one non-faulty replica is eventually processed by every non-faulty replica.
- **Convergence**: any two replicas that have processed the same set of updates are in the same state, even if they processed them in different orders.

$$
U_p = U_q \;\Longrightarrow\; S_p = S_q
$$
*Convergence in one line: if replicas p and q have applied the same set of updates U, their states S are equal. No waiting for a quiet period, and no agreement on an order.*

A **conflict-free replicated data type** (CRDT) is how you get SEC without coordination. Preguiça, Baquero and Shapiro define it as an abstract data type, replicated at several processes, where (i) any replica can be modified without coordinating with other replicas, and (ii) replicas that have received the same set of updates reach the same state, deterministically.

Designing one means answering two separate questions. The **concurrency semantics** says what result concurrent operations produce: should a concurrent add and remove leave the item in the set? The **synchronization model** says what the network must provide: whole states, operations, or something in between. The first half of this course builds the theory and the simple types; the second half covers sets, maps, text, trees, garbage collection, the limits of CRDTs, and how real systems use them.

> **key:** SEC promises that replicas which saw the same updates agree. It does not promise that the agreed state is what users meant: a text CRDT that sorted every character alphabetically would also converge. Each data type therefore needs semantics chosen on purpose, which is most of what this course is about.

> **warn:** CRDTs do not make a system linearizable. A replica answers from its local state, so reads can be stale, and some rules, such as "usernames are unique" or "stock never goes negative", cannot be enforced by merging alone. Lesson 17 returns to what still needs coordination.

**Quiz:** Which approach lets both phones keep writing offline and also keeps both Ana's and Ben's additions?
A. Last-writer-wins on the whole list, with synchronized clocks
B. Writes that wait for a Raft majority
C. A merge function that takes the union of the two lists' items
D. Siblings returned to the app, with no merge function written

*Answer:* C. A merge function that takes the union of the two lists' items. Union never drops an item that either side added and works in any order, so both phones converge to milk, eggs, bread. LWW drops one list even with perfect clocks. A Raft majority is unreachable offline. Siblings keep both but leave the merge undone.

**Quiz:** Replica P applies updates u1, u2, u3 in that order. Replica Q applies u3, u1, u2. What does strong eventual consistency require right now?
A. Nothing, until updates stop for a while
B. P and Q are already in the same state
C. Q must roll back and reapply in P's order
D. Only that P and Q agree after one more sync round

*Answer:* B. P and Q are already in the same state. Convergence says replicas that have processed the same set of updates are in the same state, whatever the order. P and Q have both processed {u1, u2, u3}, so they must already be equal. Plain eventual consistency would only promise agreement after updates stop.

## Lesson 2: Merge as a join: partial orders and the three laws

Start with the smallest CRDT there is: a register that only remembers the largest number ever written. Replica A holds 3, replica B holds 5. Merging with max gives 5 on both, in either direction, and merging 5 with 5 again changes nothing.

Why does max work so well? Because the states can be **ordered by how much they know**: 5 "contains" 3. CRDT theory makes that idea precise, and once it is precise you can check any merge function, not just max.

A **partial order** $\sqsubseteq$ says when one state carries at least the information of another. For sets it is $\subseteq$. For a map from replica ids to counts it is entry by entry: $\{A{:}1, B{:}0\} \sqsubseteq \{A{:}2, B{:}1\}$. It is *partial* because some pairs are incomparable: $\{A{:}2, B{:}0\}$ and $\{A{:}0, B{:}1\}$ each know something the other does not.

The **join** $s \sqcup t$ (also called least upper bound) is the smallest state that is above both. For sets it is union; for count maps it is the entry-wise maximum. A set of states in which every pair has a join is a **join semilattice**. Almeida, Shoker and Baquero define a state-based CRDT as a join semilattice of states, a set of query functions, and a set of **mutators** (update operations), where merge is the join.

$$
s \sqcup t = t \sqcup s \qquad (s \sqcup t) \sqcup u = s \sqcup (t \sqcup u) \qquad s \sqcup s = s \qquad s \sqsubseteq m(s)
$$
*The first three laws (commutative, associative, idempotent) hold for any join. The fourth asks every mutator m to be an inflation: an update never moves the state down the order.*

**Animation: The states of a two-replica counter, ordered by information**
1. Every state of a G-Counter with replicas A and B, up to two increments each. A2 B1 means A counted 2 and B counted 1. A line means the upper state knows strictly more. Enes and colleagues draw the same diagram.
2. A increments twice from the empty state, moving up the left edge. Each increment is an inflation: the new state is above the old one.
3. Meanwhile B increments once. A2 and B1 are incomparable: neither is above the other. That is what concurrent updates look like in the order.
4. The join of A2 and B1 is A2 B1, the lowest state above both. Taking the entry-wise maximum finds it. Any other common upper bound, such as A2 B2, claims increments nobody made.
5. If B now increments again, its state rises from A2 B1 to A2 B2, and the next merge carries that to A too. Whatever order replicas merge in, and however often, they climb to the join of everything anyone did. That is why join-based merges converge.

Each law answers a network problem. **Commutative**: arrival order does not matter. **Associative**: it does not matter who merged with whom first. **Idempotent**: a duplicated or re-sent state changes nothing.

Checking the laws is mechanical, so let a script do it. The test below tries every pair and triple from a small sample of states for five candidate merges.

```
from itertools import product

def laws(merge, samples):
    c = all(merge(a, b) == merge(b, a) for a, b in product(samples, repeat=2))
    a = all(merge(merge(x, y), z) == merge(x, merge(y, z))
            for x, y, z in product(samples, repeat=3))
    i = all(merge(x, x) == x for x in samples)
    return c, a, i

ints = [0, 1, 2, 5]
sets = [frozenset(), frozenset("a"), frozenset("b"), frozenset("ab")]
strs = ["", "ab", "cd", "xyz"]
print("max      ", laws(max, ints))
print("sum      ", laws(lambda x, y: x + y, ints))
print("union    ", laws(lambda x, y: x | y, sets))
print("intersect", laws(lambda x, y: x & y, sets))
print("longer   ", laws(lambda x, y: x if len(x) >= len(y) else y, strs))
```
*Output when run (commutative, associative, idempotent): max (True, True, True); sum (True, True, False); union (True, True, True); intersect (True, True, True); longer (False, True, True). Sum double-counts a re-sent state; 'keep the longer string' depends on argument order when lengths tie.*

**Predict:** Intersection passes all three laws. Suppose a set type adds elements with union locally but merges replicas with intersection. Both phones hold {milk}; Ana adds eggs and Ben adds bread. What does each phone hold after merging?

*Answer:* **{milk}**: both additions vanish, and both phones agree on it. Intersection is a join, but for the *reversed* order, in which a set with fewer elements counts as larger. In that order an add moves the state down, so it is not an inflation, and the merge erases it.

The three laws guarantee convergence, but only the fourth condition, inflation, guarantees that convergence keeps the updates. The survey by Preguiça et al. lists all three requirements: states form a join semilattice, every operation is an inflation, and merge computes the join.

> **key:** A valid state-based merge is the join of a semilattice in which every update moves the state up. Check the three laws and inflation together: the laws alone allow a merge that converges by throwing updates away.

**Quiz:** Two replicas use 'keep the longer string' as their merge. One holds "ab" and the other holds "cd". Which law breaks, and what goes wrong?
A. Commutativity: A keeps its own "ab", B keeps its own "cd", and they never agree
B. Idempotence: merging "ab" with itself gives "abab"
C. Associativity: three-way merges give a different length
D. None: equal lengths make it safe

*Answer:* A. Commutativity: A keeps its own "ab", B keeps its own "cd", and they never agree. With a tie the function returns its first argument, so merge(ab, cd) = ab on one side and merge(cd, ab) = cd on the other. The replicas diverge forever. A deterministic tie-break (say, the lexicographically larger string) would restore commutativity.

**Quiz:** What is the join of the count maps {A: 2, B: 0} and {A: 1, B: 3}?
A. {A: 3, B: 3}
B. {A: 2, B: 3}
C. {A: 3, B: 0}
D. There is none, because neither map is larger

*Answer:* B. {A: 2, B: 3}. The join is the entry-wise maximum: 2 for A and 3 for B. It is above both inputs and below every other common upper bound. {A: 3, B: 3} is above both too, but it is not the least one: it adds an increment nobody made. Incomparable states still have a join.

## Lesson 3: Why a join converges over a lossy, duplicating network

Five replicas count likes. Locally they have seen 3, 1, 0, 2 and 4, so the true total is 10. Every round, each replica sends its whole state to one random peer. The network is bad on purpose: 30% of messages are lost and 20% arrive twice.

No acknowledgements, no retries, no ordering. Will the replicas still end up agreeing on 10?

**Animation: Gossip rounds of a G-Counter on five replicas**
1. Round 0: each replica knows only its own increments. Values shown are the counter value (the sum of the replica's map).
2. Round 1: A to C delivered, B to A lost, C to E delivered, D to E delivered twice, E to A delivered. E and A now know A, D and E: 9.
3. Round 2: A to B delivered, B to C delivered twice, C to D lost, D to A twice, E to D. B and C reach 10; the duplicates changed nothing.
4. Round 3: one message lost (E to A). E learns B's count from B and reaches 10.
5. Round 4: A to D is lost; D hears from B and E and reaches 10.
6. Round 5: D sends to A. Every replica holds the same map and the value 10, after 25 messages of which 4 were lost.

The argument is short. A replica's state is always the join of the updates it has seen: it starts as the join of its own updates, and merging another state joins in that state's updates. Because the join is associative, commutative and idempotent, the result depends only on *which* updates were seen, not on their order or how often each arrived.

So once two replicas have seen the same updates, they are equal. Almeida, Shoker and Baquero state this as their convergence proposition and call the proof trivial given the three laws. The network needs only one property: messages may be lost, duplicated or reordered, but if a node keeps sending, some messages eventually get through, so every replica is eventually reached by some path.

$$
X_i = \bigsqcup_{u \in U_i} u
$$
*The state of replica i is the join of the set U_i of updates it has received, directly or inside merged states. Equal sets give equal states.*

```
import random

def merge(a, b):                       # G-Counter join: pointwise max
    return {k: max(a.get(k, 0), b.get(k, 0)) for k in a.keys() | b.keys()}

def run(seed, loss=0.3, dup=0.2):
    rnd = random.Random(seed)
    incs = {"A": 3, "B": 1, "C": 0, "D": 2, "E": 4}
    st = {r: ({r: n} if n else {}) for r, n in incs.items()}
    for rounds in range(1, 100):
        for i in st:                   # each replica gossips to one random peer
            j = rnd.choice([r for r in st if r != i])
            if rnd.random() < loss:
                continue               # message lost
            st[j] = merge(st[j], st[i])
            if rnd.random() < dup:
                st[j] = merge(st[j], st[i])   # duplicate delivery
        if all(sum(s.values()) == 10 for s in st.values()):
            return rounds

r = [run(s) for s in range(1000)]
print("converged in all 1000 runs:", None not in r)
print("rounds: mean", sum(r) / len(r), "min", min(r), "max", max(r))
```
*Output when run: converged in all 1000 runs: True; rounds: mean 6.13 min 2 max 14. Lost and duplicated messages slow convergence down but never corrupt the result.*

This is why state-based merges fit the replication machinery you already know. Kleppmann's notes point out that a state-based CRDT does not even need broadcast: the same merge works inside quorum replication and background anti-entropy, the repair process from *Replication and quorums*. Riak's data types are built this way.

The price is size. Every message carries the whole state, which for a set of a million items is a million items. Lesson 7 fixes that with deltas, without giving up any of the guarantees shown here.

> **warn:** Two assumptions hide in the argument. Every replica must eventually be reachable: a replica partitioned forever never converges. And a replica must not lose its state while keeping its identity, because then it stops being the join of what it has seen. The next lesson shows what that breaks.

Proving convergence for richer types is harder than this argument suggests. Gomes, Kleppmann, Mulligan and Beresford report that several published replication algorithms were later shown to violate their guarantees, including some with machine-checked proofs, because the proofs assumed things about the network that real networks do not provide. Their framework, written in the Isabelle/HOL proof assistant, models the network explicitly and gave the first machine-checked convergence proofs for RGA (a text CRDT you will meet in lesson 12), the OR-Set and a counter. Randomized tests like the one above are the cheap first line of defence; proofs are the strong one.

**Quiz:** A state-based replica receives the same state message three times, and also receives an old state after a newer one from the same peer. What is its final state?
A. It must deduplicate by message id first, or it will double-count
B. The old state overwrites the newer one, losing updates
C. The join of everything received, exactly as if each state had arrived once in order
D. Undefined unless messages arrive in causal order

*Answer:* C. The join of everything received, exactly as if each state had arrived once in order. Idempotence makes repeats harmless, and the old state is already below the newer one in the order, so joining it changes nothing. That is the whole appeal of state-based CRDTs: the network may lose, duplicate and reorder.

**Quiz:** Which network assumption does state-based convergence actually need?
A. Exactly-once delivery
B. FIFO delivery on every link
C. Synchronized clocks
D. Every replica eventually reachable through messages that sometimes get through

*Answer:* D. Every replica eventually reachable through messages that sometimes get through. Loss, duplication and reordering are all tolerated. What cannot be tolerated is a replica that never receives anything: it never learns the other updates. Clocks play no part in a G-Counter's merge.

## Lesson 4: Counters: one entry per replica, and what breaks it

A like button runs on three replicas. Storing one integer fails both ways: merging with max loses likes counted elsewhere, and merging with sum counts a re-sent state twice.

The **G-Counter** (grow-only counter) keeps one count per replica instead. Replica i only ever increments its own entry, the value is the sum of the entries, and merge takes the maximum of each entry. Taking the maximum is safe because entry i is written by replica i alone and only grows, so the larger number is simply the newer one. A **PN-Counter** pairs two G-Counters, one for increments and one for decrements, and reports their difference.

$$
\mathrm{inc}_i(m) = m\{i \mapsto m(i) + 1\} \qquad \mathrm{value}(m) = \sum_{j} m(j) \qquad m \sqcup m' = \{\, j \mapsto \max(m(j), m'(j)) \,\}
$$
*The G-Counter as written by Almeida, Shoker and Baquero, for replica i. Missing entries count as 0.*

Production systems expose exactly this. Redis Software (formerly Redis Enterprise) Active-Active databases replicate a key across regions, and their docs show what happens to `INCRBY`: region 1 adds 7 while region 2 adds 3; after a sync both read 10. Then region 1 subtracts 3 and region 2 adds 6, and after the next sync both read 13. Strings that are not used as counters are resolved differently, by last-writer-wins (next lesson).

Automerge, a CRDT library for applications, warns against a plain number for the same reason. If the value is 3 and one user increments twice while another increments three times before syncing, a plain field ends up with conflicting values 5 and 6, while its `Counter` type gives 8.

**Animation: Redis Active-Active counter, as shown in its docs**
1. t1 to t3: region 1 runs INCRBY 7 and region 2 runs INCRBY 3. Each region reads only its own increments.
2. t4 to t5: after a sync both regions read 10. Each keeps its own increments in its own entry, so nothing is double-counted.
3. t6 to t7: region 1 runs DECRBY 3 (reads 7) while region 2 runs INCRBY 6 (reads 16).
4. t8 to t9: after the next sync both read 13 = 7 + 3 - 3 + 6. Our PN-Counter script reproduces 10 and then 13 for this history.

Production history shows it is easy to get counters wrong. The delta-state paper notes that the PN-Counter was one of the first CRDTs added to a production database, in Riak 1.4, while Cassandra's early counters were built on last-writer-wins and proved hard to keep free of anomalies; Cassandra 2.1 introduced a new counter design.

The cost of a G-Counter is its size: one entry for every replica that ever incremented. If every phone of a million users were a replica, every counter state would carry up to a million entries. Systems therefore make the servers the replicas and let clients send increments to a server, which is the same choice *Replication and quorums* described for Riak's per-vnode version vectors.

The other failure is about identity. The max rule assumes entry i is written only by replica i, and that replica i never goes backwards. Suppose replica A loses its disk but restarts under the same id.

```
def merge(a, b):
    return {k: max(a.get(k, 0), b.get(k, 0)) for k in a.keys() | b.keys()}

def value(c):
    return sum(c.values())

a = {"A": 5, "B": 2}       # A and B synced: 7 increments so far
b = dict(a)

a = {}                     # A's disk is wiped; it restarts with id "A"
a["A"] = 3                 # and counts 3 new increments
print("same id   :", value(merge(a, b)))

a = {"A2": 3}              # the same 3 increments under a fresh id
print("fresh id  :", value(merge(a, b)))
```
*Output when run: same id: 7, fresh id: 10. Restarted with an empty state, A's new entry 3 is smaller than the 5 everyone else remembers, so the max hides all three new increments until A counts past 5.*

> **warn:** Never let a replica that lost its state come back with its old id. Either keep the state durable (the delta-state paper's system model assumes nodes recover with their durable state) or generate a fresh id on restart. Yjs, for example, gives each client a random 53-bit id.

**Quiz:** The value is 3. Offline, Ana increments twice and Ben increments three times, each on a plain number field whose concurrent writes are resolved by picking one. After they sync, what can the value be?
A. 8
B. 5 or 6, depending on which write is picked
C. 11
D. 3, because the writes cancel

*Answer:* B. 5 or 6, depending on which write is picked. Each user wrote an absolute value: Ana 5, Ben 6. Picking one loses the other user's increments. A counter type records increments instead of results, so the merge can add them: 3 + 2 + 3 = 8. This is the example from Automerge's docs.

**Quiz:** Entry A = 5 has reached every replica. A's disk dies, it restarts empty under id A, counts 2 increments and syncs. What do the other replicas now hold for entry A?
A. 7
B. 2
C. 5
D. An error, because the entry went backwards

*Answer:* C. 5. The others merge max(5, 2) = 5. The two new increments are invisible, and will stay invisible until A's entry exceeds 5 again. The merge has no way to tell a stale old A from a new one sharing its id.

## Lesson 5: Registers: last-writer-wins versus multi-value

A profile has a city field. Ana sets it to Lisbon while Ben, concurrently, sets it to Porto. Unlike increments, two assignments do not combine into one meaningful value. The survey by Preguiça et al. gives the two standard answers:

- **Last-writer-wins (LWW) register**: order all writes by a total order that approximates real time, and keep only the last.
- **Multi-value (MV) register**: keep every value whose write was not overwritten by a write that saw it, and let the reader see all of them.

$$
\text{MV} = \{\, v \mid wr(v) \in O,\ \nexists\, wr(u) \in O : wr(v) \prec wr(u) \,\} \qquad \text{LWW} = \{\, v \mid wr(v) \in O,\ \nexists\, wr(u) \in O : wr(v) < wr(u) \,\}
$$
*O is the set of writes. The MV register drops a value only when a write happened after it (the causal order, written with a curly less-than). LWW drops every value except the largest under a total order.*

An LWW register stores the value with a tag (timestamp, replica id) and merges by keeping the larger tag. Tags are compared as pairs, so ties on the timestamp are broken by replica id. A total order is a semilattice with max as its join, so this is a valid CRDT.

Where do timestamps come from? Redis Active-Active strings store a wall-clock (OS) timestamp with every operation, and its docs say this is the only place it uses OS time to resolve a conflict. Wall clocks drift, as *Clocks: Lamport, vector and hybrid logical clocks* showed, and with skew LWW can let an older write beat a newer one.

**Animation: A slow clock makes an older write win**
1. True time runs along the axis (in ms, from 900). B's clock is correct; A's clock runs 100 ms slow.
2. At true time 1000, B writes draft and tags it with its clock: 1000.
3. At 1020, A receives draft. At 1050, A writes final, a later edit made after reading draft. A's clock says 950, so final is tagged 950.
4. Merge keeps the larger tag: 1000 beats 950, so draft wins everywhere and the newer edit is silently lost.
5. With hybrid logical clocks, A's clock jumps to at least 1000 when it receives draft, so final is tagged (1000, 2) and correctly beats (1000, 0).

```
skew = {"A": -100, "B": 0}            # A's clock runs 100 ms slow
wall = lambda r, t: t + skew[r]       # what replica r's clock reads at true time t
lww_merge = max                       # keep the larger (timestamp, replica, value)

# true time 1000: B writes "draft". A syncs it at 1020, then at 1050 writes "final".
draft = (wall("B", 1000), "B", "draft")
final = (wall("A", 1050), "A", "final")
print("wall tags:", draft[:2], final[:2], " LWW keeps:", lww_merge(draft, final)[2])

def hlc_send(h, pt):                  # h = (l, c), pt = local physical time
    l = max(h[0], pt)
    return (l, h[1] + 1 if l == h[0] else 0)

def hlc_recv(h, m, pt):
    l = max(h[0], m[0], pt)
    if l == h[0] == m[0]: c = max(h[1], m[1]) + 1
    elif l == h[0]: c = h[1] + 1
    elif l == m[0]: c = m[1] + 1
    else: c = 0
    return (l, c)

hb = hlc_send((0, 0), wall("B", 1000))
ha = hlc_recv((0, 0), hb, wall("A", 1020))
ha = hlc_send(ha, wall("A", 1050))
print("HLC tags:", hb, ha, " LWW keeps:", lww_merge((hb, "B", "draft"), (ha, "A", "final"))[2])
```
*Output when run: wall tags: (1000, 'B') (950, 'A') LWW keeps: draft, then HLC tags: (1000, 0) (1000, 2) LWW keeps: final. The HLC functions follow the rules from the clocks course.*

The survey notes that Hybrid Logical Clocks give timestamps that stay close to physical time and still respect causality, which is what an LWW register wants. Truly concurrent writes still lose all but one value, by design.

The MV register keeps them instead. Dynamo's siblings are MV-register semantics, and Kleppmann and Beresford's JSON CRDT uses an MV register for every primitive value: if p sets a key to B while q sets it to C, both replicas read {B, C}. A later write that has seen both replaces both. Automerge takes a middle path: it picks one concurrent value as the visible winner, the same on every replica, but keeps the others available through `getConflicts` until the property is assigned again.

**Predict:** Ana writes city = Lisbon while Ben concurrently writes city = Porto; then they sync an MV register. Is there any order of the two writes, run one after another on a single machine, that produces what the register now shows?

*Answer:* **No.** Run sequentially, a read returns one value, Lisbon or Porto. The MV register returns {Lisbon, Porto}, a state that only concurrency can produce. The survey uses this as its example of a CRDT that extends sequential behaviour rather than imitating some sequential order: used sequentially it behaves like an ordinary register, and the next write overwrites both values.

> **tip:** Use LWW for values that are opaque and where losing a concurrent write is acceptable; Redis applies it to strings because their merge semantics are undefined. Prefer hybrid or logical timestamps over raw wall time. Use an MV register when a person or the app can resolve the conflict, and make the next write carry the context it read.

**Quiz:** Two Redis Active-Active regions run SET text on the same key at nearly the same moment, with different values. Which value survives once both sync?
A. The one whose operation carries the later OS wall-clock timestamp
B. Both, returned together as a set
C. Whichever region's sync message arrives first
D. Neither: the key is marked conflicted until a client resolves it

*Answer:* A. The one whose operation carries the later OS wall-clock timestamp. Redis docs: strings and bitfields replicate with last-write-wins on a wall-clock timestamp stored in each operation's metadata, the only place Active-Active uses OS time for conflicts. String counters are the exception and merge semantically.

**Quiz:** An MV register holds {Lisbon, Porto}. Ana reads both and writes Faro. Concurrently Ben, who has only seen Porto, writes Braga. What does the register hold after everyone syncs?
A. {Faro}
B. {Faro, Braga}
C. {Lisbon, Faro, Braga}
D. {Braga}

*Answer:* B. {Faro, Braga}. Faro's write saw Lisbon and Porto, so it overwrites both. Braga's write saw Porto only. Faro and Braga did not see each other, so both stay. Our dot-based check gives ['Braga', 'Faro']. Lisbon is gone because Faro overwrote it, even though Ben never saw it.

## Lesson 6: Operation-based CRDTs: what the network must guarantee

Instead of shipping the whole state, a replica can ship the operation: "add milk with tag a1". Messages become tiny. The survey describes the structure: each operation has a **generator**, which runs only at the replica where the user acted, reads the local state and produces an **effector**; the effector is then applied at every replica, including the origin.

Shapiro and colleagues showed the condition for convergence: if effectors are delivered in causal order, replicas converge when concurrent effectors commute; if causal order is not guaranteed, all effectors must commute. Most designs assume reliable causal delivery.

Each part of that requirement exists for a reason, and a short script shows what happens when one is missing. An OR-Set remove carries the tags it observed, and a counter increment is just +1.

```
# Op-based OR-Set effectors: add one (element, tag) pair, or remove the
# pairs the origin replica had observed.
def apply(state, op):
    kind, arg = op
    if kind == "add":
        return state | {arg}
    return state - arg

add = ("add", ("milk", "a1"))
rem = ("rmv", {("milk", "a1")})          # generated after seeing the add
in_order = apply(apply(set(), add), rem)
rem_first = apply(apply(set(), rem), add)
print("causal order:", sorted(in_order), " remove first:", sorted(rem_first))

# Op-based counter: increments commute, but a duplicate counts twice
ops = [+1, +1, -1]
print("exactly once:", sum(ops), " with one duplicate delivery:", sum(ops + [+1]))
```
*Output when run: causal order: [] remove first: [('milk', 'a1')], then exactly once: 1 with one duplicate delivery: 2. A replica that applies a remove before the add it refers to keeps the element forever, while the others removed it. A duplicated increment is counted twice.*

So an operation-based CRDT needs **reliable broadcast** (every effector reaches every replica), usually **exactly once**, and often **causal delivery** (an effector is delivered only after every effector that happened before it). Kleppmann's notes give a standard causal broadcast. Each message carries a vector `deps` copied from the sender's `delivered` counts, with the sender's own entry set to its send sequence number. A receiver buffers every message until `deps` is less than or equal to its own `delivered` vector entry by entry, then delivers it and increments `delivered[sender]`.

**Animation: A remove that overtakes its add is held back**
1. A adds milk with tag a1 and broadcasts the effector. It reaches B quickly; the copy to C is slow.
2. B delivers m1, then removes milk. Its effector names the observed tag a1 and depends on A's first message.
3. m2 reaches C first. C has delivered nothing from A, so deps A:1 is not yet satisfied: m2 waits in the buffer instead of being applied.
4. m1 finally arrives. C delivers m1 (milk#a1 added), then finds m2 ready and delivers it (milk#a1 removed). C ends in the same state as A and B.

**Animation: Causal broadcast receive loop at node C**
1. m2 from B arrives first and goes into the buffer.
2. m2's deps say A:1, but C has delivered 0 messages from A. The condition fails, nothing is delivered.
3. m1 from A arrives. Its deps are all zero, so it is ready.
4. m1 is delivered to the CRDT and delivered[A] becomes 1.
5. The loop runs again. Now m2's deps are satisfied, so it is delivered too.

These guarantees cost something. Almeida, Shoker and Baquero list the limits: exactly-once causal broadcast is hard to maintain, because large logs must be kept to prevent duplicates even over TCP; membership is hard to manage as nodes come and go; and every operation must be executed individually at every node. In return, messages are small. Kleppmann's notes summarise the trade: operation-based CRDTs typically have smaller messages, state-based ones tolerate message loss and duplication.

Baquero, Almeida and Shoker's **pure operation-based** CRDTs go further and send only the operation's name and arguments, keeping a partially ordered log at each replica that is compacted once operations become causally stable (lesson 16).

> **key:** State-based CRDTs ask almost nothing of the network and send big messages. Operation-based CRDTs send small messages and ask for reliable, exactly-once, usually causal delivery. Delta-state CRDTs, next, try to get small messages with state-based tolerance.

**Quiz:** An operation-based OR-Set runs over a broadcast that is reliable and exactly-once but does not preserve causal order. What can go wrong?
A. Nothing: OR-Set effectors always commute
B. A remove can arrive before the add it refers to, find nothing to remove, and leave that replica holding the element forever
C. Two adds of the same element create two copies in the visible set
D. Removes are lost because they carry no tag

*Answer:* B. A remove can arrive before the add it refers to, find nothing to remove, and leave that replica holding the element forever. The remove effector names the observed tags. Delivered first, it removes nothing, and the later add inserts the tag for good, while replicas that saw add then remove do not have it. Causal delivery would have held the remove back.

**Quiz:** Which of these operation-based designs converges over reliable broadcast with no ordering guarantee at all?
A. An OR-Set whose remove names observed tags
B. An RGA text sequence whose inserts name an anchor character
C. A counter whose operations are increments and decrements
D. An enable-wins flag whose disable forgets the observed dots

*Answer:* C. A counter whose operations are increments and decrements. Increments and decrements commute with each other in any order, so ordering is not needed (exactly-once still is). The others each have an operation that refers to an earlier one: a remove to its add, an insert to its anchor, a disable to the enables it saw.

## Lesson 7: Delta-state CRDTs: ship the change, keep state-based safety

A G-Counter on 100 replicas has 100 entries. When replica i increments, a state-based replica ships all 100 entries even though only one changed. Almeida, Shoker and Baquero's **delta-state CRDTs** ship just the change: the delta mutator for increment returns the single entry $\{i \mapsto m(i)+1\}$.

The trick is that a **delta** is itself a state of the same semilattice, so it is merged with the same join. Joining it twice is harmless, joining it late is harmless, and joining a full state instead also works. A delta is not an operation like "increment by one", which would be counted twice if repeated.

$$
m(X) = X \sqcup m^{\delta}(X)
$$
*A delta-state decomposition: applying the delta mutator and joining its result into the current state must equal applying the ordinary mutator m. Good delta mutators return a delta much smaller than the state.*

Deltas produced between syncs can be joined into a **delta-group** and buffered. In the paper's basic algorithm, each replica periodically sends its buffered delta-group, or occasionally its full state, to its neighbours, then clears the buffer. In *transitive* mode a replica also adds received delta-groups to its buffer, so changes travel further. Over a network that loses, duplicates and reorders, this already gives convergence: every delta reaches everyone by some path, and joins do the rest.

Causal consistency needs more care. A delta is a fragment, so joining a later fragment before an earlier one can expose a state that no replica ever had. The paper's fix is the **causal delta-merging condition**: replica i joins a delta-interval from replica j, the join of j's deltas a up to b, only if i's state already includes j's state at point a.

**Animation: Causal delta propagation with sequence numbers and acks**
1. Replica i numbers each delta it joins: 0, 1, 2 so far. It knows from acks that j has everything before 0.
2. i sends the interval of deltas 0 to 2 joined into one delta-group, tagged with the next number, 3. j joins it and acks 3.
3. i joins deltas 3 and 4 and sends them. The message is lost, so no ack comes back.
4. i joins delta 5. Its record for j still says 3, so it sends everything from 3: deltas 3 to 5. Nothing is skipped, which keeps the merging condition true.
5. Every neighbour has acked 6, so i garbage-collects deltas below 6. If a neighbour later asks for an older delta, for example after a crash, i sends its full state instead.

The paper's causal algorithm stores deltas in a map keyed by a sequence counter that is kept on durable storage, so a delayed ack from before a crash cannot make the node skip deltas created after it. Each node remembers, per neighbour, the highest acked number, and sends the join of all deltas from there.

Enes, Almeida, Baquero and Leitão then measured classic delta propagation and found a surprise: when updates keep happening between sync rounds, it can send as much as state-based synchronization. They named two sources of waste. **Back-propagation**: a replica sends a neighbour the delta it just received from that neighbour. **Redundant state**: in topologies with cycles, the same delta arrives by two paths and is forwarded twice. Their fixes, BP (tag buffered deltas with their origin and skip them for that neighbour) and RR (strip from a received delta-group whatever is already known before buffering it), change only a few lines.

**Animation: Elements sent to sync a grow-only set on a 4-node ring, 10 rounds**
1. Full state every round: each message repeats everything the sender has ever seen.
2. Classic delta propagation sends less but still forwards deltas back to where they came from and twice around the cycle.
3. BP alone removes the echo back to the sender. RR also strips what arrived twice. Simplified model from our script: synchronous rounds, one add per node per round.

```
# Grow-only set on a 4-node ring. Each round every node adds one element,
# then sends to both neighbours. Count the elements put on the wire.
def simulate(mode, n=4, rounds=10):
    nb = {i: [(i - 1) % n, (i + 1) % n] for i in range(n)}
    state = {i: set() for i in range(n)}
    buf = {i: [] for i in range(n)}             # (delta, origin) pairs
    sent = 0
    for r in range(rounds):
        for i in range(n):
            state[i].add((i, r)); buf[i].append(({(i, r)}, i))
        msgs = []
        for i in range(n):
            for j in nb[i]:
                if mode == "state":
                    d = set(state[i])
                else:                           # BP: skip deltas j sent us
                    d = set().union(*[s for s, o in buf[i]
                                      if mode == "classic" or o != j])
                if d:
                    msgs.append((i, j, d)); sent += len(d)
            buf[i] = []
        for i, j, d in msgs:
            new = d - state[j]
            if new:                             # RR: buffer only what is new
                state[j] |= new
                buf[j].append((new if mode == "bp+rr" else d, i))
    return sent

for mode in ["state", "classic", "bp", "bp+rr"]:
    print(f"{mode:8}", simulate(mode))
```
*Output when run: state 1448, classic 800, bp 440, bp+rr 184. In Enes et al.'s experiments BP was enough on tree topologies, while topologies with cycles needed RR.*

> **warn:** These numbers come from a toy model chosen to make the waste visible. Real savings depend on topology, update rate and state size. The ordering is the robust lesson: ship deltas, never echo them back, and drop what the receiver already has.

Delta-state CRDTs are deployed: Enes and colleagues mention Akka Distributed Data (the replicated key-value store of the Akka cluster toolkit for the JVM) and IPFS (a peer-to-peer file system). The [Akka docs](https://doc.akka.io/libraries/akka-core/current/typed/distributed-data.html) also show the causality point above in practice: their G-Counter, PN-Counter and G-Set deltas do not need causal delivery, while OR-Set deltas do. The idea also explains a library design you will meet in lesson 14: Yjs document updates are described in its docs as commutative, associative and idempotent, so they can be applied in any order and any number of times. That is precisely the delta property.

**Quiz:** Why can a G-Counter delta travel over a channel that duplicates messages, while an operation-based "increment" cannot?
A. Deltas are signed, so duplicates are detected
B. A delta is a state such as {i: 7}; joining it twice gives the same result, while applying +1 twice adds two
C. Deltas are smaller, so the channel duplicates them less
D. Delta channels guarantee exactly-once delivery

*Answer:* B. A delta is a state such as {i: 7}; joining it twice gives the same result, while applying +1 twice adds two. The delta for an increment carries the new value of entry i, not the change. Max with 7 is idempotent; adding 1 is not. That is how delta-state CRDTs keep the tolerance of state-based ones with messages close to the size of operations.

**Quiz:** In the causal delta algorithm, neighbour j's last ack says 7, but after a crash replica i only kept deltas numbered 9 and up. What does i send to j?
A. Deltas 9 onward, since 7 and 8 are probably already there
B. Nothing until j asks for a full resync
C. Its full state, because the interval j needs is no longer available
D. Deltas 7 and 8, rebuilt from the operation log

*Answer:* C. Its full state, because the interval j needs is no longer available. Sending from 9 would violate the causal delta-merging condition: j's state does not yet include i's state at point 9. A full state is the extreme case of a delta-group and is always safe to join, so the algorithm falls back to it.

## Lesson 8: Sets: deciding what a concurrent add and remove mean

Both phones hold {milk}. Ana removes milk. At the same moment Ben, who just finished the last carton, adds milk again. After sync, should milk be on the list?

The ordinary definition of a set cannot answer, because add then remove differs from remove then add. Bieniusa and colleagues turn this into a principle, **permutation equivalence**: if every sequential order of some updates gives the same result, a concurrent execution must give that result too. For sets, that settles everything except one case, add(e) concurrent with remove(e). Any rule for that case is a design choice: add wins, remove wins, last writer wins, or an error mark.

**Animation: One history, four set designs**
1. The history: both replicas hold milk; Ana removes it while Ben concurrently re-adds it. Each column is a different set CRDT (last-writer-wins appears twice, with two timestamps). Results come from our script.
2. 2P-Set: a removed element can never come back, so milk is gone (our script also shows add, remove, add on one replica ending empty).
3. LWW-element-set: each element carries the timestamp of its last add or remove. With the remove at 20 and the add at 15, milk is gone; with the add at 25, it stays. Clocks decide.
4. Add-wins (the OR-Set): the remove only covers the adds Ana had seen, and Ben's add is new, so milk stays.
5. Remove-wins: an element stays only if every remove of it happened before some add. Ana's remove is concurrent with Ben's add, so milk is gone.

The simple designs, as specified in the delta-state paper:

- **G-Set**: union only, no removes.
- **2P-Set**: a set of added elements and a set of removed ones (tombstones), both merged by union; elements shown are added minus removed. Once removed, an element cannot be re-added, which the survey points out breaks ordinary sequential set behaviour.
- **LWW-element-set**: every element maps to (timestamp, present?) and merges by keeping the larger timestamp; the add-wins variant orders False below True so adds win ties. Clients must supply growing timestamps. A remove-wins variant was deployed in SoundCloud's system.

The causal designs define the result from the happened-before order instead of clocks:

$$
\text{add-wins} = \{\, e \mid add(e) \in O,\ \nexists\, rmv(e) \in O : add(e) \prec rmv(e) \,\} \qquad \text{remove-wins} = \{\, e \mid add(e) \in O,\ \forall\, rmv(e) \in O : rmv(e) \prec add(e) \,\}
$$
*From the survey by Preguiça et al. Add-wins keeps e if some add was not followed by a remove that saw it. Remove-wins keeps e only if every remove was followed by an add that saw it.*

Ad hoc sets fail in instructive ways. Bieniusa et al. recall that Amazon's Dynamo cart merged concurrent versions by union, so a remove concurrent with an unrelated update could be undone, as the Dynamo authors themselves noted. They also analyse the C-Set, which counts adds and removes per element: in their example, the counts end up equal and the element is absent, even though the last update at each replica was an add.

**Predict:** Start from an empty add-wins set. Replica A runs add(a) then rmv(b). Concurrently replica B runs add(b) then rmv(a). After they sync, what does the set hold? And can any one-after-another order of the four operations (keeping each replica's own order) produce it?

*Answer:* **{a, b}.** Each remove covers only what its replica had observed, and neither replica had seen the other's add, so both removes remove nothing.

No sequential order explains it: in any order that respects each replica's order, the last operation is a remove, so at least one element must be missing. Our script enumerated the six such orders and got only {}, {a} and {b}. The survey uses this example to show that add-wins sets extend sequential behaviour rather than simulating some order.

> **key:** Choosing the set is choosing what users mean. Add-wins treats a concurrent add as fresh intent and fits carts, tags and membership lists. Remove-wins fits cases where a removal must not be silently undone. LWW is simple but lets clocks decide, and a 2P-Set only suits elements that are never re-added, such as unique ids.

**Quiz:** A note-taking app stores tags in a 2P-Set. A user removes the tag "urgent" from a note, and a week later, on the same device, adds "urgent" again. What do all replicas show?
A. "urgent" is absent, now and forever
B. "urgent" is present, since the add came later
C. "urgent" flickers until clocks agree
D. It depends on which replica merges first

*Answer:* A. "urgent" is absent, now and forever. A 2P-Set keeps removed elements in a grow-only tombstone set, and an element is shown only if it is added and not removed. Once "urgent" is in the tombstones, no later add can bring it back. This is the sequential-semantics violation the survey points out.

**Quiz:** Which set design guarantees that an add survives a concurrent remove of the same element, whatever the replicas' clocks say?
A. LWW-element-set with add-wins tie-breaking
B. 2P-Set
C. Remove-wins set
D. Add-wins set (OR-Set)

*Answer:* D. Add-wins set (OR-Set). The add-wins rule is defined on happened-before, not on time: a remove can only cancel adds it observed. The LWW set lets the later timestamp win, which can be the remove; add-wins tie-breaking only matters on exactly equal timestamps.

## Lesson 9: The OR-Set: tags, tombstones and a version vector

How do you build add-wins? Bieniusa et al. give the **observed-remove set** (OR-Set). Each add of e creates a pair (e, n) with a fresh unique tag n. A remove of e moves every pair for e *that this replica has observed* into a tombstone set T. A concurrent add made a tag the remove never saw, so it survives.

Merging state B into the local state:

$$
E := (E \setminus B.T) \cup (B.E \setminus T) \qquad T := T \cup B.T
$$
*Drop pairs the other side has tombstoned, keep pairs neither side has tombstoned, and remember all tombstones.*

Why keep tombstones at all? Because merge must tell two situations apart: replica A lacks (milk, a1) because A *removed* it, or because A *never received* it. Without tombstones, merging with a replica that still has the pair would bring it back. The cost is that the paper bounds the OR-Set's size only by the number of adds ever applied. Wuu's 2P-Set collects tombstones once every process has acknowledged them to every other process, which adds traffic and needs every process to be correct.

Bieniusa et al.'s **optimized OR-Set** removes tombstones entirely. Tags become (n, i): the i-th replica's own counter. Each replica keeps a **version vector** v, where v[j] = n means it has seen tags 1 to n from replica j. Now the vector answers the question the tombstones answered: a pair that is missing locally but covered by v was removed here.

**Animation: Optimized OR-Set: a concurrent remove and re-add**
1. A added milk with tag (1, A) and B merged it. Both vectors say they have seen one tag from A and none from B.
2. A removes milk by simply deleting the triple; its vector still remembers (1, A). B adds milk again with a fresh tag (1, B) and bumps its own entry.
3. A merges B. m1A is only on B's side and A's vector covers it (A:1 >= 1), so A saw it and removed it: drop. m1B is only on B's side and A's vector does not cover it (B:0 < 1): keep.
4. B merges A. m1A is only on B's side and A's vector covers it, so it goes; m1B stays. Both now hold milk tagged (1, B) and no tombstone anywhere.

```
class OptORSet:          # Bieniusa et al.: no tombstones, one version vector
    def __init__(s, me, ids):
        s.me, s.E, s.v = me, set(), {i: 0 for i in ids}   # E: (elem, n, replica)

    def add(s, e):
        s.v[s.me] += 1                  # keep only the newest add of e from me
        s.E = {t for t in s.E if t[0] != e or t[2] != s.me}
        s.E.add((e, s.v[s.me], s.me))

    def remove(s, e):                   # just drop it: v still remembers it
        s.E = {t for t in s.E if t[0] != e}

    def merge(s, o):
        keep = s.E & o.E
        keep |= {t for t in s.E - o.E if t[1] > o.v[t[2]]}  # o has not seen it
        keep |= {t for t in o.E - s.E if t[1] > s.v[t[2]]}  # we have not seen it
        s.E = {t for t in keep if not any(u[0] == t[0] and u[2] == t[2]
                                          and u[1] > t[1] for u in keep)}
        s.v = {i: max(s.v[i], o.v[i]) for i in s.v}

    def value(s):
        return sorted({t[0] for t in s.E})

A, B = OptORSet("A", "AB"), OptORSet("B", "AB")
A.add("milk"); B.merge(A)
A.remove("milk"); B.add("milk")         # concurrent remove and re-add
print("A:", sorted(A.E), A.v)
print("B:", sorted(B.E), B.v)
A.merge(B); B.merge(A)
print("merged:", A.value(), B.value(), sorted(A.E))

C = OptORSet("A", "AB")
for _ in range(1000):
    C.add("x"); C.remove("x")
print("after 1000 add/remove cycles:", len(C.E), "triples,", C.v)
```
*Output when run: A: [] {'A': 1, 'B': 0}; B: [('milk', 1, 'A'), ('milk', 1, 'B')] {'A': 1, 'B': 1}; merged: ['milk'] ['milk'] [('milk', 1, 'B')]; after 1000 add/remove cycles: 0 triples, {'A': 1000, 'B': 0}. A separate run matched the tombstone OR-Set on 2000 random histories.*

Two more details from the paper. **Coalescing repeated adds**: for each element and source replica only the newest tag matters, so older ones are dropped (the set O in the paper's merge). And the summary only works if each replica's tags are seen contiguously, which causal delivery of updates guarantees; with gaps, the paper points to a version vector with exceptions, which also lists the missing numbers.

The payoff is size. The optimized design is bounded by $O(|elements| \cdot n + n)$ for n replicas, and in the common case where few replicas keep adding, $O(|elements| + n)$. The 1000-cycle run above ends with no element metadata at all, where the tombstone design keeps 1000 tombstones. [Redis Active-Active sets](https://redis.io/docs/latest/operate/rs/databases/active-active/develop/data-types/sets/) document the same observed-remove rule: a remove only removes instances it has already seen, and in all other cases the add wins.

> **warn:** The vector has one entry per replica that ever added, and a replica that leaves still occupies its entry. The survey notes that causality metadata grows linearly with the number of replicas and can limit CRDTs beyond a few hundred replicas. Keep the set of replicas, the actors, small and stable.

**Quiz:** In an optimized OR-Set, replica A has vector {A: 3, B: 2} and no triple (x, 2, B). Replica B still has (x, 2, B). After A merges B's state, is x present at A?
A. Yes, because B has it and A does not
B. Only if B's vector is also {A: 3, B: 2}
C. No: A's vector covers (2, B), so A saw that add and removed it
D. It depends on the order of the merge

*Answer:* C. No: A's vector covers (2, B), so A saw that add and removed it. A triple present on one side only is kept if the other side's vector does not cover it. A's v[B] = 2 covers tag 2, so A has seen this add; its absence means A removed it. Merge is commutative, so order does not matter.

**Quiz:** Why can't the original OR-Set simply delete removed pairs instead of tombstoning them?
A. Deleting would break idempotence of add
B. Tags would no longer be unique
C. Removes would then need consensus
D. A later merge with a replica that still has the pair could not tell 'removed here' from 'newly added there', and the element would come back

*Answer:* D. A later merge with a replica that still has the pair could not tell 'removed here' from 'newly added there', and the element would come back. Merge sees a pair on one side only. With a tombstone the answer is clear; without one, the merge must guess. The optimized version replaces per-pair tombstones with a version vector that encodes the same information compactly.

## Lesson 10: Dots and causal contexts: one recipe for many CRDTs

The optimized OR-Set hides a general idea. Almeida, Shoker and Baquero name its parts. A **dot** is a unique event id (replica, n), such as (A, 3). A **causal context** is the set of dots a replica has seen. A **dot store** holds the dots of the data that is currently live.

Read a state like this: a dot in the context but not in the store means "this existed here and was removed". That one rule replaces per-item tombstones. The join of two states keeps the dots both stores share, plus each side's dots that the other side has never seen, and unions the contexts.

$$
(s, c) \sqcup (s', c') = \big((s \cap s') \cup (s \setminus c') \cup (s' \setminus c),\; c \cup c'\big)
$$
*Join for the simplest dot store, a set of dots (DotSet). A dot that one side has and the other side's context contains, but not its store, was removed there: it is dropped.*

The paper defines three dot stores and builds every causal type from them:

- **DotSet**: a set of dots. An **enable-wins flag** is one: enable replaces the current dots with one new dot, disable removes the current dots, and the flag reads true if any dot is left.
- **DotFun**: a map from dots to values. A **multi-value register** is one: write replaces the current dots with one new dot mapped to the value; read returns all values.
- **DotMap**: a map from keys to dot stores. An **add-wins set** is a DotMap from elements to DotSets; a **remove-wins set** nests one level deeper, mapping each element to dots tagged True (add) or False (remove), and shows an element only if no False dot survives.

Every mutator follows the same pattern: its delta puts *new* dots in the store and *replaced* dots in the context.

**Animation: An add-wins set built from dots: remove versus re-add**
1. A added milk with dot A1; B has merged it. Both stores map milk to {A1}, and both contexts contain A1.
2. A removes milk. The delta has an empty store and context {A1}: 'A1 is gone'. A's own store becomes empty while its context keeps A1.
3. B re-adds milk. The delta maps milk to a new dot B1 and puts the old dot A1 in its context, replacing it.
4. Each side joins the other's delta. A1 is in both contexts and in neither store: gone. B1 is in B's store and not in A's context: kept. Both read {milk}, so the add won.

```
# Add-wins set as a causal delta-CRDT (Almeida, Shoker and Baquero).
# State: (store, ctx). store maps each element to a set of dots; ctx = dots ever seen.
def next_dot(ctx, me):
    return (me, 1 + max([n for r, n in ctx if r == me], default=0))

def join(x, y):
    (m, c), (n, d) = x, y
    out = {}
    for e in m.keys() | n.keys():
        s, t = m.get(e, set()), n.get(e, set())
        dots = (s & t) | (s - d) | (t - c)   # keep a dot unless the other side
        if dots:                             # saw it and dropped it
            out[e] = dots
    return out, c | d

def add(state, me, e):                       # returns a delta
    m, c = state
    dot = next_dot(c, me)
    return {e: {dot}}, {dot} | m.get(e, set())

def remove(state, e):                        # delta: forget the observed dots
    m, c = state
    return {}, set(m.get(e, set()))

empty = ({}, set())
A = join(empty, add(empty, "A", "milk"))
B = A
dA = remove(A, "milk");      A = join(A, dA)
dB = add(B, "B", "milk");    B = join(B, dB)
print("A's delta:", dA)
print("B's delta:", ({k: sorted(v) for k, v in dB[0].items()}, sorted(dB[1])))
A2, B2 = join(A, dB), join(B, dA)
print("A after B's delta:", A2[0], " B after A's delta:", B2[0])
print("A's context:", sorted(A2[1]))
```
*Output when run: A's delta: ({}, {('A', 1)}); B's delta: ({'milk': [('B', 1)]}, [('A', 1), ('B', 1)]); A after B's delta: {'milk': {('B', 1)}} B after A's delta: {'milk': {('B', 1)}}; A's context: [('A', 1), ('B', 1)].*

Contexts stay small in practice. With causal anti-entropy, every replica sees each other replica's dots without gaps, so a context is just a version vector holding the highest number per replica. Without causal delivery, the paper keeps a version vector for the contiguous prefix plus a small set of dots beyond it.

This is the dotted version vector idea from *Replication and quorums*, generalized: the paper's multi-value register tags each value with a single dot instead of a full version vector, and the shared context decides which values a write has overwritten.

**Predict:** With these definitions, replica A disables an enable-wins flag while replica B concurrently enables it. What do they read after syncing? And a remove-wins set under a concurrent remove and add?

*Answer:* **The flag reads true.** A's disable put A's observed dots in the context; B's enable created a new dot that A never saw, so it survives the join. **The remove-wins set does not contain the element**: the concurrent remove created a False dot that the add never saw, and any surviving False dot hides the element. Our script prints True and [] for these two cases.

> **key:** One join rule, many types. What distinguishes a flag, a register, an add-wins set and a remove-wins set is only which new dots each mutator puts in its delta and which old dots it lists as replaced.

**Quiz:** Replica A's add-wins set maps milk to dots {(A,1), (B,2)} with context {(A,1), (A,2), (B,1), (B,2)}. Replica B maps milk to {(B,2), (B,3)} with context {(A,1), (B,1), (B,2), (B,3)}. Which dots does the join keep for milk?
A. {(A,1), (B,2), (B,3)}
B. {(B,2)}
C. {} because the contexts disagree
D. {(B,2), (B,3)}

*Answer:* D. {(B,2), (B,3)}. (B,2) is in both stores: kept. (A,1) is in A's store, and B's context has it while B's store does not, so B removed it: dropped. (B,3) is in B's store and not in A's context, so A never saw it: kept. Our join code prints [('B', 2), ('B', 3)].

## Lesson 11: Maps and JSON documents: composing CRDTs

Real application state is a document: a map whose values are counters, sets, registers, lists and more maps. Grow-only maps are easy. Maps that also let you remove keys and nest CRDTs inside each other are not.

The delta-state paper's **OR-Map** maps keys to causal CRDTs. Updating a key applies the nested type's delta mutator to that key's value; removing a key puts all dots of its value into the context; any key without dots is simply absent. The crucial design choice is that the whole map shares *one* causal context, and nested values do not get contexts of their own. A short experiment shows why.

```
# A map key holds a multi-value register: {dot: value}. What happens when a
# key is removed and re-created, with per-key contexts versus one shared one?
def next_dot(ctx, me):
    return (me, 1 + max([n for r, n in ctx if r == me], default=0))

def join_reg(m, c, n, d):
    out = {k: v for k, v in m.items() if k in n or k not in d}
    for k, v in n.items():
        if k not in c:
            out[k] = v
        elif k in m and m[k] != v:
            out[k] = ("CLASH", m[k], v)     # one dot, two different values
    return out

# Per-key context: removing the key throws its context away.
B_reg, B_ctx = {("A", 1): "v1"}, {("A", 1)}      # B already has title = v1
ctx = set()                                      # A removed title, re-creates it
dot = next_dot(ctx, "A")
print("per-key: new dot", dot, "gives", join_reg(B_reg, B_ctx, {dot: "v2"}, {dot}))

# Shared map context: the removed key's dots stay in the map's context.
A_ctx = {("A", 1)}
dot = next_dot(A_ctx, "A")
A_ctx.add(dot)
print("shared:  new dot", dot, "gives", join_reg(B_reg, B_ctx, {dot: "v2"}, A_ctx))
```
*Output when run: per-key: new dot ('A', 1) gives {('A', 1): ('CLASH', 'v1', 'v2')}, then shared: new dot ('A', 2) gives {('A', 2): 'v2'}. With per-key contexts, removing and re-creating a key restarts its dot counter, so the new value reuses an old dot.*

The paper puts it this way: if each key carried its own causal context, re-created keys would start again from the bottom state, and old versions held by other replicas could look more recent than the new ones. With one context that is never reset, a removed key's dots are remembered, so a re-created key gets fresh dots.

Riak shipped such maps in Riak 2.0. Its docs list five CRDT-based types: flags, registers, counters, sets and maps, plus a HyperLogLog type (a probabilistic distinct-count sketch), and note that flags and registers can only be used embedded in maps.

Kleppmann and Beresford's **JSON CRDT** goes all the way to arbitrarily nested maps and lists, with an MV register at every leaf, and the paper works through cases that show what "preserve every user's input" means:

- Replica p adds red to a map of colors {blue} while replica q replaces the whole map with {} and then adds green. Result: {red, green}. Blue was removed by the reset; red and green were explicitly added.
- Two replicas concurrently create a key "grocery" holding a new list. Both lists merge into one, each replica's items staying adjacent.
- Two replicas assign different types to the same key, a map and a list. Both are kept, in separate namespaces per type.

**Animation: A deleted to-do item comes back without its title**
1. The document: a to-do list holding one item, a map with a title and a done flag.
2. Replica p deletes the item from the list, which removes the item and everything in it.
3. Concurrently, replica q marks the item done: it assigns true to the done key inside the item map.
4. Merged: the assignment to done is input the delete never saw, so it is preserved, and it resurrects the item. The title was deleted, so the item reappears as {done: true} with no title.

Automerge documents follow the same philosophy, and its docs spell out the rules. In a map: if one side deletes a key and the other sets it, the set wins; if both set the same key, one value is chosen arbitrarily but identically on every replica. In a list: if one side deletes an element and the other updates it, the update wins; concurrent inserts after the same element are both kept, one placed immediately after the other.

> **warn:** "Never lose input" can break an implicit schema, as the to-do item without a title shows; the JSON CRDT paper leaves a schema language to future work. Model documents so that independent edits touch independent keys, give entities stable ids rather than list positions, and treat 'delete versus concurrent edit' as a case your UI must expect.

**Quiz:** A colors map holds {blue}. Replica p adds red. Concurrently replica q replaces the map with an empty map and then adds green. What does the JSON CRDT produce?
A. {red, green}
B. {green}
C. {blue, red, green}
D. {red}

*Answer:* A. {red, green}. Blue was present when q reset the map, so q's reset removes it. Red and green were explicitly added and neither change saw the other, so both survive. A rule where the higher-level reset overrides edits inside the subtree would give {green} and lose p's input.

**Quiz:** Why does the OR-Map use one causal context for all keys instead of one per key?
A. To save memory
B. Because a key removed and re-created would restart its own dot counter, reusing old dots so stale values could look new
C. Because nested maps cannot have dots
D. Because version vectors cannot be nested

*Answer:* B. Because a key removed and re-created would restart its own dot counter, reusing old dots so stale values could look new. A per-key context is thrown away with the key. The re-created key then issues dots like (A, 1) again, colliding with dots that other replicas still hold for the old value. A map-wide context that is never reset remembers those dots.

## Lesson 12: Sequence CRDTs: stable ids and RGA

Text is a list of characters, and lists are where index-based edits break: user 1's "insert at 3" means a different place once user 2 has deleted a character before it. **Operational transformation** (OT), used by Google Docs, rewrites the indices of incoming operations against concurrent ones; the form Google Docs uses relies on a central server to put all operations in one order. A **sequence CRDT** avoids indices entirely by giving every element a permanent, unique id.

Two families exist. Treedoc, Logoot and LSEQ give each element an id from a dense ordered space and sort by it. **RGA**, the Replicated Growable Array of Roh and colleagues, instead records for each new element the element it was inserted after, its **anchor**.

RGA in three rules:

1. Every insert gets an id that is a Lamport timestamp (counter, replica id), so ids are unique and a later insert at a replica always has a larger id than anything that replica had seen.
2. To apply "insert x with id n after anchor a", find a, then move right past every element whose id is larger than n, and insert there.
3. A delete marks the element as a **tombstone** and leaves it in place.

Rule 2 orders concurrent inserts at the same anchor by descending id, and it skips their descendants too: an element inserted after a newer sibling was created after that sibling, so its id is even larger. The first element with a smaller id ends the skip.

**Animation: RGA merges two edits to "cat"**
1. Both replicas hold cat with ids 1A, 2A, 3A (counter, replica).
2. Replica A deletes c: it becomes a tombstone that stays in the list. Then A appends s after t with id 4A. A shows ats.
3. Replica B inserts h after c (id 4B) and a after h (id 5B): B shows chaat. B's clock had reached 3, so its inserts are numbered 4 and 5.
4. A applies 4B: find anchor c (a tombstone, still there), look right: 2A is smaller than 4B, so stop and insert. Then 5B goes after 4B the same way.
5. Both replicas read haats in both delivery orders. Without the tombstone for c, replica A could not have placed h, whose anchor is c.

```
class RGA:                    # Roh et al.: each element = [id, char, deleted]
    def __init__(s, me):
        s.me, s.clock, s.seq = me, 0, []

    def text(s):
        return "".join(ch for _, ch, dead in s.seq if not dead)

    def insert(s, i, ch):     # insert at visible index i; returns the op
        live = [x for x in s.seq if not x[2]]
        anchor = live[i - 1][0] if i > 0 else None
        s.clock += 1
        op = ("ins", (s.clock, s.me), anchor, ch)
        s.apply(op)
        return op

    def delete(s, i):
        op = ("del", [x for x in s.seq if not x[2]][i][0])
        s.apply(op)
        return op

    def apply(s, op):
        if op[0] == "del":    # tombstone: keep the element, mark it
            next(x for x in s.seq if x[0] == op[1])[2] = True
            return
        _, nid, anchor, ch = op
        s.clock = max(s.clock, nid[0])          # Lamport clock update
        k = 0 if anchor is None else [x[0] for x in s.seq].index(anchor) + 1
        while k < len(s.seq) and s.seq[k][0] > nid:
            k += 1            # skip elements with larger ids
        s.seq.insert(k, [nid, ch, False])

a, b = RGA("A"), RGA("B")
for op in [a.insert(i, c) for i, c in enumerate("cat")]:
    b.apply(op)
ops_a = [a.delete(0), a.insert(2, "s")]          # A: "at", then "ats"
ops_b = [b.insert(1, "h"), b.insert(2, "a")]     # B: "chaat"
for op in ops_b: a.apply(op)
for op in ops_a: b.apply(op)
print(a.text(), b.text())
print([(x[0], x[1], x[2]) for x in a.seq])
```
*Output when run: haats haats, then the internal list [((1, 'A'), 'c', True), ((4, 'B'), 'h', False), ((5, 'B'), 'a', False), ((2, 'A'), 'a', False), ((3, 'A'), 't', False), ((4, 'A'), 's', False)]. The True marks c as a tombstone.*

The tombstone requirement is fundamental, not an implementation shortcut: an insert anchored to a character must still be placeable after that character is deleted, and a concurrent insert can arrive at any time. Causal delivery guarantees that the anchor's own insert arrives first.

RGA has strong guarantees on record. Gomes et al. machine-checked its convergence in Isabelle/HOL, and Kleppmann and colleagues proved that it never interleaves concurrent runs of text typed forwards. The Automerge version benchmarked in the Fugue paper also used an RGA-based list.

> **key:** A sequence CRDT replaces positions with permanent ids. In RGA an element is placed after its anchor, concurrent siblings are ordered by descending Lamport id, and deleted elements stay as tombstones so anchors never disappear.

**Quiz:** Two users concurrently insert a character right after the same anchor, with ids (7, A) and (7, B). Ids compare by counter, then replica id. In RGA, which appears first after the anchor?
A. (7, A), because A sorts first alphabetically
B. Whichever arrives first at each replica
C. (7, B), because siblings are ordered by descending id and (7, B) > (7, A)
D. Neither: equal counters are rejected

*Answer:* C. (7, B), because siblings are ordered by descending id and (7, B) > (7, A). RGA skips past larger ids before inserting, so the larger id ends up closer to the anchor. The pair comparison breaks the counter tie by replica id, so every replica reaches the same order regardless of arrival order.

**Quiz:** RGA delivers operations in causal order. What would break if an insert could be delivered before the insert of its anchor?
A. The receiver could not find the anchor, so it would have nowhere to place the new element
B. Nothing, inserts commute
C. Tombstones would be collected too early
D. Lamport ids would stop being unique

*Answer:* A. The receiver could not find the anchor, so it would have nowhere to place the new element. The insert names its anchor's id. If that element has not arrived, the position is undefined. Causal delivery holds the insert back until its anchor exists, the same reason the OR-Set needed it for removes.

## Lesson 13: Interleaving: keeping concurrent runs of text intact

Convergence is not enough for text. If Ana types "eggs" and Ben types "bread" at the same spot, a merge to "ebrgegasd" converges but is garbage. Weidner and Kleppmann call this **interleaving** and separate two kinds:

- **Forward**: both users type left to right, as people normally do.
- **Backward**: both users insert in reverse order, such as adding items one by one at the top of a shared list.

Their survey of algorithms (Table 1 of the Fugue paper) finds that Logoot, LSEQ and Treedoc can interleave in every case. RGA is proven not to interleave forward runs, but can interleave backward ones. Yjs has a forward proof in an in-progress paper and can interleave backward insertions when several replicas take part. The table has three columns: forward by one replica, backward by one replica, and backward with several replicas taking part. Their own algorithms, **Fugue** and **FugueMax**, are proven non-interleaving in all three.

Some interleaving is unavoidable for any algorithm: if four replicas each insert one element into an empty list, any final order like abcd interleaves {a, c} with {b, d}. The paper therefore defines **maximal non-interleaving**, which FugueMax satisfies.

Fugue's data structure is a tree. Each element is a node that is a left child or a right child of its parent, and a parent may have several children on the same side. The list is the in-order traversal: left children (sorted by id), then the node, then right children (sorted by id). To insert at index i, let *left* be the element at i - 1. If *left* has no right children, the new node becomes its right child. Otherwise the new node becomes a left child of the next element in the traversal, its *right origin*. Deletes leave tombstones.

**Animation: Fugue keeps each user's prepended items in one subtree**
1. Ana prepends apples, then bananas, then the header Fruit:, each at index 0. apples becomes a right child of the root.
2. bananas at index 0: the root already has a right child, so bananas becomes a left child of the next element, apples. Fruit: becomes a left child of bananas the same way.
3. Ben, concurrently, builds the same shape: bread under the root, rolls left of bread, Bakery: left of rolls.
4. Merged: apples and bread are right children of the root, sorted by id. The in-order walk visits Ana's whole subtree, then Ben's: Fruit:, bananas, apples, Bakery:, rolls, bread.

```
class Fugue:          # Weidner and Kleppmann, Algorithm 1 (no deletes here)
    def __init__(s, me):
        s.me, s.n = me, 0
        s.kids = {None: ([], [])}        # node id: (left kids, right kids)
        s.val = {}

    def order(s, node=None):             # in-order walk; siblings sorted by id
        left, right = s.kids[node]
        out = [x for k in left for x in s.order(k)]
        out += [node] if node is not None else []
        return out + [x for k in right for x in s.order(k)]

    def insert(s, i, v):
        nid = (s.me, s.n); s.n += 1
        seq = s.order()
        left = seq[i - 1] if i > 0 else None
        if not s.kids[left][1]:           # left has no right child:
            op = (nid, v, left, 1)        #   become its right child
        else:                             # else: left child of the next node
            op = (nid, v, seq[i] if i < len(seq) else None, 0)
        s.apply(op)
        return op

    def apply(s, op):
        nid, v, parent, side = op
        s.kids[parent][side].append(nid)
        s.kids[parent][side].sort()
        s.kids[nid], s.val[nid] = ([], []), v

    def items(s):
        return [s.val[x] for x in s.order()]

a, b = Fugue("A"), Fugue("B")
ops_a = [a.insert(0, v) for v in ["apples", "bananas", "Fruit:"]]
ops_b = [b.insert(0, v) for v in ["bread", "rolls", "Bakery:"]]
for op in ops_b: a.apply(op)
for op in ops_a: b.apply(op)
print(a.items())
print(b.items() == a.items())
```
*Output when run: ['Fruit:', 'bananas', 'apples', 'Bakery:', 'rolls', 'bread'], then True (both replicas agree). Deletes are omitted, so the next element in the traversal is simply the element at index i.*

**Predict:** Run the same six prepends through the RGA class from the previous lesson. Every item is inserted at index 0, so every item's anchor is the start of the list. What order comes out?

*Answer:* **Bakery:, Fruit:, rolls, bananas, bread, apples.** All six are siblings of the start, and RGA orders siblings by descending id: (3,B), (3,A), (2,B), (2,A), (1,B), (1,A). The two lists are interleaved item by item. This is backward interleaving, which RGA permits. On forward typing RGA is fine: our run of two users typing " Alice" and " Charlie" after "Hello" gives "Hello Charlie Alice!", and Fugue gives "Hello Alice Charlie!". Either order keeps each name whole.

Yjs, a JavaScript CRDT library based on the YATA algorithm, stores two references per item, its `origin` (left neighbour at insert time) and `originRight` (right neighbour). Its internals doc says the right origin was added to improve performance when many concurrent inserts happen after the same character. FugueMax borrows a technique from a modification of Yjs proposed by Seph Gentle. Fugue's own left and right origins play the same role. The paper proves Fugue and FugueMax non-interleaving, while YjsMod has no published proof.

> **warn:** A convergence proof says nothing about interleaving. If your app stores text or ordered lists, test concurrent runs typed forwards and backwards, by one replica and by several, because Table 1 shows algorithms that pass one case and fail another.

**Quiz:** In RGA, which situation can make two users' concurrent insertions interleave?
A. Both type a word left to right at the same position
B. Both add several items one at a time at the top of a shared list
C. One types while the other deletes
D. Both edit different paragraphs

*Answer:* B. Both add several items one at a time at the top of a shared list. Prepending is backward insertion: every new item is anchored to the start, so all items become siblings ordered by id alone and the two users' items alternate. Forward typing anchors each character to the previous one, keeping each run together; that case is proven safe for RGA.

**Quiz:** In Fugue, a user inserts at index i, and the element at i - 1 already has a right child. Where does the new node go?
A. As another right child of the element at i - 1
B. As a new root
C. As a left child of the next element in the traversal (the right origin)
D. At the end of the list

*Answer:* C. As a left child of the next element in the traversal (the right origin). If the left neighbour had no right children, the new node would become its right child. Since it has one, the node is attached as a left child of the element that follows in the traversal, which places it exactly between the two. This keeps backward runs inside one subtree.

## Lesson 14: Text CRDTs in practice: runs, sync and rich text

A common objection to sequence CRDTs is metadata: every character carries an id, an anchor and maybe a tombstone flag. How bad is it in practice?

Weidner and Kleppmann replayed a real editing trace, every keystroke of writing the LaTeX source of a 17-page paper: 182,315 single-character inserts and 77,463 deletes, ending with 104,852 characters. Their optimized Fugue saved the final document, with all CRDT metadata and tombstones, in 168 kB, against 105 kB for the plain text. In memory it used about 2.4 MB, roughly 23 bytes per visible character, and processed about 94,000 operations per second. A direct, unoptimized Fugue needed 64.8 MB, about 618 bytes per character.

Newer designs go further. [Eg-walker](https://arxiv.org/abs/2409.14252) by Gentle and Kleppmann (EuroSys 2025) keeps only the text and an event graph of index-based operations, builds CRDT state only while merging concurrent edits, then throws it away; the authors report an order of magnitude less steady-state memory than existing CRDTs.

**Animation: Saved size of the same document (Fugue paper, Table 2)**
1. Final saved document in kB, including all CRDT metadata. Plain text is the literal text alone. Fugue Simple stores one object per node as gzipped JSON.
2. The same numbers minus the plain text: what the CRDT adds. For the optimized implementations the metadata is a fraction of the text itself; 63 kB for Fugue is 60% of the text size, the figure the paper reports.

The optimizations are the same across libraries. The Yjs internals doc describes them:

- **Runs**: characters typed in order by one client become a single item instead of one object each, split only if the run is interrupted, for example by a deletion in the middle. Fugue's optimized version does the same with what it calls waypoints.
- **Ids**: an item id is (clientID, clock), the clock counting inserted characters. Deletes do not advance the clock.
- **Deletes as state**: insertions are an operation-based CRDT, but deletions are a state-based one, a set of deleted id ranges (clientID, clock, length) with no record of who deleted what or when. Deletions come in runs, so the set stays small.
- **Position cache**: mapping an index to an item would need a linear scan of a linked list, so Yjs caches the 80 most recently looked-up positions.

**Animation: How two Yjs peers sync with state vectors**
1. A state vector maps each client id to the next clock expected from it: in effect, how many items from that client this peer has (example values). Peer 1 sends it (sync step 1).
2. Peer 2 compares clocks and replies with only what Peer 1 lacks, encoded as one update (sync step 2), including its delete set.
3. The same exchange runs the other way, so each side ends with the other's missing items.
4. After that, each local transaction is broadcast as an incremental update. Updates commute and are idempotent, so order and repeats do not matter.

Automerge exposes the same model with a version-control flavour: its docs compare it to Git, with every document carrying its change history, and stress that it is network-agnostic, working over client-server, peer-to-peer, or even a file sent by email or on a USB drive.

Rich text adds formatting. Ink and Switch's **Peritext** shows why storing Markdown-style control characters in a plain text CRDT fails: two users bolding overlapping words can merge into control characters that interleave. Peritext stores each formatting mark as an operation anchored to character ids, attached either before or after a character. A bold mark ends anchored before the next character, so text typed at the end of a bold word is bold too, while a link ends anchored after its last character, so the link does not grow when text is appended.

> **tip:** Use the library's text type for text. A string stored in an LWW register field loses one user's typing whenever two people edit at once, and a plain list of characters loses runs, compact deletes and fast position lookup.

**Quiz:** Fugue's optimized implementation used about 2.4 MB of heap for the 104,852-character final document. Roughly how many bytes per visible character is that?
A. About 23
B. About 2
C. About 230
D. About 2,400

*Answer:* A. About 23. 2.4 MB divided by 104,852 characters is about 22.9 bytes, which the paper rounds to 23 (13 bytes if the 182,315 characters including tombstones are counted). Runs and compact encodings keep it far below the 618 bytes per character of the unoptimized version.

**Quiz:** In the Yjs sync protocol, what does a peer send in sync step 1?
A. Its entire document
B. A hash of its document
C. The list of operations it sent since the last sync
D. Its state vector: the clock it expects next from each client

*Answer:* D. Its state vector: the clock it expects next from each client. The state vector is a compact summary, one clock per client. The other peer uses it to compute and send only the missing items plus the delete set (step 2). The Yjs docs describe it as holding the number of modifications created by each client.

## Lesson 15: Trees and the move operation

File systems, outlines, scene graphs and rich-text documents are trees, and users constantly **move** subtrees: drag a folder, indent a bullet, group shapes. Kleppmann, Mulligan, Gomes and Beresford show why a replicated move is hard, with two cases.

**Same node, two destinations.** Replica 1 moves A under B while replica 2 moves A under C. Implemented as delete plus re-create, both copies survive and later edits go to only one of them. **Two moves that form a cycle.** Replica 1 moves B under A while replica 2 moves A under B. Each move is legal locally (neither node was the other's ancestor), but applying both makes A and B each other's parent, a cycle detached from the root. The authors tried these on Dropbox and Google Drive: Dropbox duplicated the moved directories, and one Google Drive client failed with an unknown error.

**Animation: Two concurrent moves that would form a cycle**
1. Start: A and B are both children of the root.
2. Replica 1 moves B under A. Locally legal: B is not an ancestor of A.
3. Replica 2, concurrently, moves A under B. Also locally legal.
4. Naively applying both: A's parent is B and B's parent is A. Neither reaches the root, so both subtrees vanish into a cycle.
5. The algorithm applies moves in timestamp order. Replica 1's move (1, r1) comes first; replica 2's move (1, r2) would create a cycle, so every replica skips it. Result: B under A.

Their algorithm keeps the tree as a set of (parent, metadata, child) triples and every replica keeps a log of move operations, each with a unique timestamp such as a Lamport timestamp. Applying the moves in timestamp order on every replica gives the same tree, so the work is in handling an operation that arrives late:

1. Undo every logged move with a larger timestamp (the log stores each move's old parent for this).
2. Apply the new move, unless it would make a node its own ancestor, in which case the tree is left unchanged.
3. Redo the undone moves, re-checking each one.

A skipped move must stay in the log: the paper notes that a move regarded as unsafe can become safe once an earlier operation arrives and is applied before it. Creating a node is a move of a fresh id, and deleting is a move into a trash node outside the tree.

```
# Kleppmann et al.: replicated tree move. tree maps each child to its parent.
def is_ancestor(tree, a, c):
    while c in tree:
        c = tree[c]
        if c == a:
            return True
    return False

def do(op, tree):                     # op = (timestamp, new_parent, child)
    t, p, c = op
    entry = (t, tree.get(c), p, c)    # remember the old parent for undo
    if c != p and not is_ancestor(tree, c, p):
        tree = {**tree, c: p}         # else: skip, it would make a cycle
    return entry, tree

def undo(entry, tree):
    t, old, p, c = entry
    tree = dict(tree)
    if old is None: tree.pop(c)
    else: tree[c] = old
    return tree

def apply(op, log, tree):             # log: newest first
    if log and op[0] < log[0][0]:     # older op: undo, apply, redo
        head = log[0]
        log2, tree = apply(op, log[1:], undo(head, tree))
        entry, tree = do((head[0], head[2], head[3]), tree)
        return [entry] + log2, tree
    entry, tree = do(op, tree)
    return [entry] + log, tree

start = {"A": "root", "B": "root"}
op1 = ((1, "r1"), "A", "B")          # replica 1: move B under A
op2 = ((1, "r2"), "B", "A")          # replica 2: move A under B
for order in ([op1, op2], [op2, op1]):
    log, tree = [], start
    for op in order:
        log, tree = apply(op, log, tree)
    print(tree)
```
*Output when run: {'A': 'root', 'B': 'A'} for both delivery orders. Replica 2 first applies its own move, then undoes it when the older move arrives, applies that move, and finds on redo that its own move would now create a cycle.*

The authors proved in Isabelle/HOL that the algorithm converges and never creates a cycle or duplicates a node. The log need not grow forever: applying an operation only looks at logged operations with larger timestamps, so once every future operation is known to have a larger timestamp than t (t is causally stable, lesson 16), operations up to t can be discarded, and trashed nodes can be garbage-collected the same way.

> **key:** Never implement move as delete plus insert in a replicated tree: concurrent moves duplicate nodes. Treat move as its own operation, order all moves by a unique timestamp, and skip any move that would create a cycle at its position in that order.

**Quiz:** Replica 1 moves folder X into folder Y with timestamp 5. Concurrently replica 2 moves Y into X with timestamp 7. Both started with X and Y side by side. What does every replica end with?
A. Y inside X, because 7 is the later move
B. X inside Y; the move with timestamp 7 is skipped because it would create a cycle
C. A cycle that a repair process fixes later
D. Both moves undone

*Answer:* B. X inside Y; the move with timestamp 7 is skipped because it would create a cycle. Moves apply in timestamp order. Moving X into Y (timestamp 5) is fine. Moving Y into X (7) would now make Y its own ancestor, so it is skipped. Any replica that saw 7 first undoes it when 5 arrives and re-checks it on redo.

**Quiz:** Why must a move that was skipped as unsafe stay in the operation log?
A. Because an operation with an earlier timestamp may arrive later; after undo and redo the skipped move may become safe, and every replica must evaluate the same sequence
B. For auditing only
C. To let users undo it manually
D. Because logs can never be truncated

*Answer:* A. Because an operation with an earlier timestamp may arrive later; after undo and redo the skipped move may become safe, and every replica must evaluate the same sequence. The outcome depends on the whole timestamp-ordered sequence. If a late operation earlier in that order changes the tree, re-checking the skipped move on redo may now accept it, and all replicas must make the same decision.

## Lesson 16: Metadata and garbage collection

Almost every design so far keeps something it would rather drop: OR-Set tombstones, RGA and Fugue tombstones, dots and version vector entries for every replica, Redis keys that were deleted, operation logs for moves and for pure operation-based CRDTs. The survey by Preguiça et al. warns that causality metadata often grows linearly with the number of replicas, enough to limit CRDTs beyond a few hundred replicas.

When is it safe to drop metadata about an update? When no message that could still arrive needs it: nothing will refer to it, and nothing concurrent with it is still on its way.

Baquero, Almeida and Shoker make this precise. A message with timestamp $\tau$ is **causally stable** at node i when every message delivered at i from then on will have a timestamp greater than $\tau$. That means no message concurrent with $\tau$ can still be delivered at i. It is stronger than classic message stability ("received by all nodes"), and it is judged per node.

A node can detect it conservatively. Node i keeps, for every node j, the latest vector timestamp it has delivered from j. If every other node has already sent i a message that comes after $\tau$, then, because delivery is causal, anything concurrent with $\tau$ was sent before those messages and has already been delivered at i.

**Animation: A causal stability oracle at node A**
1. Rows: the latest vector timestamp A has delivered from each node (for A itself, its own delivered vector). Columns: how many messages from A, B and C that vector covers.
2. Messages from A: every row has at least 2. Every node has delivered A's messages 1 and 2 and then sent something A has delivered, so they are causally stable. A's message 3 is not: C's latest vector shows only 2.
3. Messages from B: the minimum is 4, from C's row. B's message 4 is stable; message 5 may still have concurrent messages on their way.
4. Messages from C: B's latest vector shows only 1 message from C, so only C's first message is stable. One slow node holds back stability for everyone's messages.

```
# Causal stability oracle at node A (Baquero, Almeida and Shoker).
# L[k] = the latest vector timestamp A has delivered from node k
# (for A itself: A's own delivered vector). Entries: messages from A, B, C.
L = {"A": [4, 5, 6],
     "B": [3, 5, 1],
     "C": [2, 4, 6]}
senders = ["A", "B", "C"]

low = {j: min(L[k][x] for k in L) for x, j in enumerate(senders)}
print("every node has delivered at least:", low)

def stable(sender, seq):
    return seq <= low[sender]

for msg in [("A", 2), ("A", 3), ("B", 4), ("B", 5), ("C", 1), ("C", 2)]:
    print(msg, "stable" if stable(*msg) else "not yet")
```
*Output when run: every node has delivered at least: {'A': 2, 'B': 4, 'C': 1}; then (A, 2) stable, (A, 3) not yet, (B, 4) stable, (B, 5) not yet, (C, 1) stable, (C, 2) not yet. The minimum of each column is the stability threshold for that sender.*

What stability lets you drop, in the designs from this course:

- In pure operation-based CRDTs, a causally stable operation no longer needs its timestamp in the partially ordered log, so the log is compacted.
- In the tree-move algorithm, logged operations up to a stable timestamp can be discarded, as can trashed nodes.
- The stability oracle in Baquero et al.'s paper follows the same strategy as Roh et al.'s tombstone deletion for RGA.

Systems describe the same rule in their own words. Redis Active-Active keeps a deleted key in memory as a tombstone and removes it only when all instances have observed the delete. Yjs, with garbage collection enabled, discards the content of deleted items and replaces deleted structures with a small object that records only their length.

> **warn:** Stability needs a newer message from every node in the set. A node that stays silent, crashed or offline, blocks collection of everything that might be concurrent with its old messages, and the oracle in the paper assumes a known, fixed set of nodes. Removing a dead node from that set is a membership change that the CRDT itself cannot decide.

**Quiz:** Using the oracle above (A's own row 4, 5, 6; B's latest 3, 5, 1; C's latest 2, 4, 6), is B's message number 5 causally stable at A?
A. Yes, because B's own row says 5
B. Yes, because A has delivered it
C. No: C's latest vector covers only 4 messages from B, so C may still send something concurrent with B's message 5
D. No, because only A's own messages can be stable

*Answer:* C. No: C's latest vector covers only 4 messages from B, so C may still send something concurrent with B's message 5. Stability needs every node's latest delivered vector to cover the message. Column B's minimum is 4, so messages up to 4 are stable and 5 is not until A delivers a message from C sent after C delivered B's message 5.

**Quiz:** A team runs an OR-Set across 50 replicas and finds that tombstones are never collected. Which explanation fits causal stability best?
A. Tombstones can only be collected on the replica that created them
B. One replica has been offline for weeks, so nothing newer than its last message can become stable
C. Version vectors overflowed
D. The set uses add-wins instead of remove-wins semantics

*Answer:* B. One replica has been offline for weeks, so nothing newer than its last message can become stable. Detecting stability requires a newer message from every replica in the set. A single silent replica stops the minimum from advancing, so nothing concurrent with its last messages can be ruled out, and the metadata must be kept.

## Lesson 17: What CRDTs cannot do alone: invariants and bounded counters

A flight has one seat left, and two replicas each sell it to a different customer before they sync. Both sales were valid locally; their merge oversells. No merge function can fix this afterwards, because two promises were already made.

The survey gives the general shape: some operations need global agreement. Bids in an auction can be collected without coordination, but closing the auction and picking a single winner cannot. Bailis and colleagues turn this into a test called **invariant confluence** (I-confluence).

Take an invariant I, such as "stock is not negative", and a set of transactions T. T is I-confluent if, for any two states that are each reachable by running transactions from T on valid states and share a common ancestor, their merge also satisfies I. The paper's theorem: a system can run T without coordination, staying available and convergent, **if and only if** T is I-confluent with respect to I.

**Animation: The I-confluence diamond: does the merge stay valid?**
1. Start from a valid shared state: stock = 1. Two replicas will each run a transaction without coordinating.
2. Each replica sells one item. Each result, stock = 0, is valid on its own.
3. Merging the two (a PN-Counter adds both decrements) gives stock = -1. The invariant breaks, so decrements are not I-confluent for stock >= 0.
4. Now the transactions are restocks of 2 and 1. Each branch is valid and the merge, 1 + 2 + 1 = 4, is valid too: increments are I-confluent for stock >= 0.

The paper's Table 2 classifies common invariants. Without coordination you can keep: per-record equality and inequality checks; uniqueness if the system may *choose some* unique value (such as a UUID); foreign keys under inserts and under cascading deletes; "greater than" with increments and "less than" with decrements; and set membership conditions. You cannot keep: uniqueness of a *specific* chosen value (a username); AUTO_INCREMENT ids; foreign keys under plain deletes; "greater than" with decrements; "less than" with increments. Automerge's docs give the practical form of the AUTO_INCREMENT result: do not use a counter to generate ids, use UUIDs.

Coordination need not be global or per operation. The **Bounded Counter** of Balegas and colleagues applies the old escrow idea: the slack between the value and its bound is a pool of *rights*, split among the replicas. A replica may decrement locally while it holds enough rights, and asks another replica for a transfer when it runs out. The state is a matrix R, where R[i][i] counts increments at replica i and R[i][j] the rights i transferred to j, and a vector U of decrements, all merged by entry-wise maximum.

$$
\mathrm{value} = K + \sum_i R_{ii} - \sum_i U_i \qquad \mathrm{rights}_i = R_{ii} + \sum_{j \ne i} R_{ji} - \sum_{j \ne i} R_{ij} - U_i
$$
*K is the lower bound. A replica's rights are its own increments plus rights received, minus rights given away and decrements made. Row i of R and entry i of U are written only by replica i, so its view of its own rights is never too high.*

```
# Bounded Counter (Balegas et al.): value >= K, rights split across replicas.
K, n = 10, 3
R = [[30, 10, 10],       # R[i][i]: increments at i; R[i][j]: rights i gave j
     [0, 1, 0],
     [0, 0, 0]]
U = [5, 4, 2]            # decrements done at each replica

def value():
    return K + sum(R[i][i] for i in range(n)) - sum(U)

def rights(i):
    got = sum(R[j][i] for j in range(n) if j != i)
    gave = sum(R[i][j] for j in range(n) if j != i)
    return R[i][i] + got - gave - U[i]

def decrement(i, k):
    if rights(i) < k:
        return False     # not enough local rights: ask a peer or fail
    U[i] += k
    return True

print("value", value(), "rights", [rights(i) for i in range(n)])
print("r0 decrements 6:", decrement(0, 6))
R[2][0] += 4             # r2 transfers 4 of its rights to r0
print("after transfer, rights", [rights(i) for i in range(n)])
print("r0 decrements 6:", decrement(0, 6), " value", value())
```
*Output when run: value 30 rights [5, 7, 8]; r0 decrements 6: False; after transfer, rights [9, 7, 4]; r0 decrements 6: True value 24. The first state is the example in Balegas et al. (invariant value >= 10, initial value 40).*

In that example the rights add up to 20, exactly the slack between the value 30 and the bound 10, so no combination of local decrements can push the merged value below 10. The authors checked the invariant with the TLA+ model checker for all cases it generated. The survey describes the broader pattern: build most of a system from coordination-free operations and fall back to agreement, or to escrow between pairs of replicas, only for the operations that need it.

> **key:** Before choosing a CRDT, list your invariants. If every pair of concurrently reachable valid states merges into a valid state, no coordination is needed. If not, coordinate for those operations, or split the slack into rights with an escrow structure like the Bounded Counter.

**Quiz:** Which pair of invariant and operation can run without any coordination, according to Bailis et al.'s analysis?
A. Usernames are unique; users register a chosen name
B. Balance stays at least 0; users withdraw money
C. Order ids come from AUTO_INCREMENT; users insert orders
D. A counter stays above 0; users only increment it

*Answer:* D. A counter stays above 0; users only increment it. Two increments from valid states merge into a larger value, still above 0. A chosen username can be taken twice concurrently, two withdrawals can each be valid and overdraw together, and two inserts can pick the same next AUTO_INCREMENT value.

**Quiz:** In a Bounded Counter, replica r1 holds 7 rights and a client asks it to decrement by 9. What happens?
A. r1 decrements anyway and the merge repairs the value later
B. r1 decrements by 7 and silently drops the rest
C. The decrement fails, or r1 first obtains at least 2 more rights from another replica
D. The counter switches to a global lock

*Answer:* C. The decrement fails, or r1 first obtains at least 2 more rights from another replica. A replica executes a decrement only if its local rights cover it; otherwise it fails or synchronizes with a replica that still has rights to spare. Because no replica overspends its own rights, the merged value can never cross the bound.

## Lesson 18: Untrusted peers: Byzantine faults and hash graphs

Every algorithm so far trusts each replica to follow the protocol. Peer-to-peer collaboration breaks that assumption: a buggy or malicious node can send malformed, contradictory or forged messages. Such a node is **Byzantine**. Byzantine consensus protocols tolerate fewer than a third of nodes being faulty, which, Kleppmann notes, is a problem in open systems where an attacker can create many identities (a **Sybil attack**).

Kleppmann's *Making CRDTs Byzantine Fault Tolerant* shows that strong eventual consistency is different: it can be kept with **any number** of Byzantine nodes, with modest changes to operation-based CRDTs. The only unavoidable assumption is that correct nodes can reach each other, directly or through other correct nodes.

Three things break. **Equivocation**: a Byzantine node sends two different updates with the same id to different peers, so version vectors that say "I have r's update 1" match even though the updates differ. **Duplicate ids**: many CRDTs assume ids such as dots are unique, and a node can reuse one. **State-dependent validity**: an update may reference an element that some replicas have and others do not, so one replica accepts it and another rejects it, and they diverge.

**Animation: Equivocation fools version vectors but not hash heads**
1. Byzantine node r sends update (r, 1) = add x to p, and a different update with the same id, add y, to q.
2. p and q compare version vectors. Both say r: 1, so they conclude they have the same updates and exchange nothing. They have diverged for good.
3. With a hash graph each update is named by its hash. p's head is d2f1d2b5 and q's is 00b92a05: they differ, so the peers know they must reconcile.
4. They exchange the missing updates. Both now hold both of r's updates, and the next update either of them makes names both hashes as predecessors.

```
import hashlib, json

def H(update):                        # an update's id is its hash
    raw = json.dumps(update, sort_keys=True).encode()
    return hashlib.sha256(raw).hexdigest()[:8]

# Byzantine node r sends two different updates with the same sequence number
uA = {"from": "r", "seq": 1, "op": "add x", "preds": []}
uB = {"from": "r", "seq": 1, "op": "add y", "preds": []}
p_vv, q_vv = {"r": 1}, {"r": 1}       # p got uA, q got uB
print("version vectors equal:", p_vv == q_vv)

p_heads, q_heads = {H(uA)}, {H(uB)}
print("heads:", p_heads, q_heads, "equal:", p_heads == q_heads)

# after exchanging the missing updates, the next update cites both heads
u3 = {"from": "p", "op": "add z", "preds": sorted(p_heads | q_heads)}
print("next update", H(u3), "with preds", u3["preds"])
```
*Output when run: version vectors equal: True; heads: {'d2f1d2b5'} {'00b92a05'} equal: False; next update a2b080e5 with preds ['00b92a05', 'd2f1d2b5']. Hashes are the first 8 hex digits of SHA-256.*

The paper's three fixes:

1. **Hash graph.** Each update carries the hashes of its direct causal predecessors, forming a directed acyclic graph like Git's history but with no merge commits. The **heads** are the updates nothing depends on yet. Equal heads imply equal histories, since the hashes cover everything before them; with up to three heads and 256-bit hashes the summary is under 100 bytes. An update whose predecessor never arrives is simply never delivered.
2. **Ids from hashes.** An operation's id is the hash of the update containing it (plus an index for several operations in one update), so a Byzantine node cannot mint duplicates without finding hash collisions.
3. **Validity from history only.** Decide whether update u is valid using only before(u), the updates reachable from its predecessor hashes. Every correct node computes the same before(u), so all accept or all reject.

> **warn:** Byzantine tolerance here protects convergence, not content. A Byzantine peer that is allowed to edit can still delete everything, and correct replicas will faithfully converge on the vandalized state. The survey lists security as an open problem: access control, malicious state in state-based merges, and merging encrypted data are separate questions.

**Quiz:** Why do matching version vectors fail to prove that two peers hold the same updates when a node is Byzantine?
A. A Byzantine node can send different updates with the same (node, sequence) id to different peers, so equal counters hide different contents
B. Version vectors cannot count above 1
C. Version vectors require synchronized clocks
D. Byzantine nodes cannot be given a vector entry

*Answer:* A. A Byzantine node can send different updates with the same (node, sequence) id to different peers, so equal counters hide different contents. A version vector records how many updates from each node a peer has, not which ones. Equivocation gives two peers different updates under the same number. Naming updates by their hash makes different contents visibly different.

**Quiz:** A Byzantine node broadcasts an update whose predecessor hash refers to an update that does not exist. What do correct nodes do?
A. They reject the whole hash graph
B. They deliver it immediately, since the hash is well formed
C. They hold it undelivered forever, because its dependency never arrives, which affects no correct state
D. They ask the sender to resend the dependency and trust the reply

*Answer:* C. They hold it undelivered forever, because its dependency never arrives, which affects no correct state. Delivery waits for predecessors. A hash that never resolves just means the update is never delivered, consistently on every correct node, so convergence is unaffected. A flood of such updates can waste resources but cannot cause divergence.

## Lesson 19: Choosing CRDTs for a real system

CRDTs show up in two very different places. On servers, they let geo-replicated databases accept writes in every region: Riak's data types, Redis Active-Active databases, and, according to Enes and colleagues, Microsoft Azure Cosmos DB; Akka Distributed Data replicates delta CRDTs between nodes of an Akka cluster. On devices, libraries such as Automerge and Yjs let applications keep a full replica locally and sync it in the background.

The second use has a name. Kleppmann and colleagues at Ink and Switch call it **local-first software** and list seven ideals: no spinners, your work is not trapped on one device, the network is optional, seamless collaboration with your colleagues, the long now (data stays accessible for a long time), security and privacy by default, and you retain ultimate ownership and control. CRDTs are the technology they propose for the collaboration and offline parts.

**Animation: Picking a CRDT for each piece of state**
1. Ask the invariant question first, then pick by data shape. Each leaf names the lesson's type.
2. A seat or stock count that must never go below a bound: the invariant is not I-confluent, so coordinate, or split the slack with an escrow type such as the Bounded Counter.
3. Likes across regions: no cross-replica invariant, and the state is a number changed by increments and decrements: a PN-Counter.
4. A cart or tag list: a set where a concurrent add should survive a remove: an add-wins OR-Set. A profile field: an LWW register with hybrid timestamps, or an MV register when users should resolve.
5. A shared document with text: a JSON-style document CRDT with a sequence type for text, from a library. An outline with drag-and-drop: a tree with a move operation.

A checklist that pulls the course together:

1. **Invariants first** (lesson 17). Anything that is not I-confluent needs coordination or escrow.
2. **Semantics per field** (lessons 4, 5, 8, 11). Decide what concurrent edits should mean for each piece of state: counters add, sets pick add-wins or remove-wins, registers pick LWW or multi-value.
3. **Sync model** (lessons 3, 6, 7). State-based or delta-state over unreliable gossip; operation-based only with reliable causal delivery.
4. **Identity** (lesson 4). Replica ids must be unique and never reused after state loss; keep the set of actors small.
5. **Metadata** (lessons 9, 16). Plan how tombstones and logs are collected, and what happens when a replica disappears.
6. **Text and trees** (lessons 12 to 15). Use a library's sequence type, check interleaving, and use a real move operation.
7. **Test** (lesson 3). Run random histories with random delivery orders, duplicates and losses, and assert that all replicas converge.

> **key:** A CRDT is a promise about merging, not about meaning. You get convergence for free once the merge is a join and every update inflates the state; you get the right result only by choosing, field by field, what concurrent edits should mean, and by coordinating where no merge can be right.

**Quiz:** A social app counts likes per post in three regions, and each region must accept likes during a network partition. What fits best?
A. A PN-Counter (or G-Counter if likes are never removed), one entry per region
B. An LWW register holding the count
C. A Raft-replicated integer
D. An add-wins set of like events with no ids

*Answer:* A. A PN-Counter (or G-Counter if likes are never removed), one entry per region. Increments commute and need no invariant, so a counter CRDT with one entry per region accepts likes everywhere and converges. An LWW register loses concurrent increments, Raft blocks the minority side of a partition, and a set without unique ids would merge two different likes into one.

**Quiz:** A collaborative outliner lets users drag bullets under other bullets. Two users drag concurrently. Which design avoids both duplicated subtrees and cycles?
A. Delete the bullet and re-insert it under its new parent
B. Store each bullet's parent in an LWW register
C. A tree CRDT with a timestamped move operation that skips moves creating a cycle
D. Store the outline as plain text with indentation

*Answer:* C. A tree CRDT with a timestamped move operation that skips moves creating a cycle. Delete plus re-insert duplicates a bullet dragged to two places. Independent LWW parent registers can each accept a different move and form a cycle (A under B, B under A). The move algorithm orders moves by timestamp and skips those that would create a cycle.

**Quiz:** An inventory service must never sell stock it does not have, across regions, and must keep selling during partitions as long as possible. Which design follows from this course?
A. A PN-Counter, since it converges
B. An add-wins set of sales
C. Last-writer-wins on the stock level
D. A Bounded Counter that splits the available stock into rights per region, with transfers when a region runs out

*Answer:* D. A Bounded Counter that splits the available stock into rights per region, with transfers when a region runs out. Stock at least 0 under decrements is not I-confluent, so plain CRDTs can oversell. Escrow keeps local sales coordination-free while each region holds rights, and needs a transfer only when a region runs out. A PN-Counter converges, but to a negative number.

## Sources

- [Preguiça, Baquero and Shapiro, Conflict-free Replicated Data Types (encyclopedia entry)](https://arxiv.org/abs/1805.06358)
- [Almeida, Shoker and Baquero, Delta State Replicated Data Types](https://arxiv.org/abs/1603.01529)
- [Bieniusa et al., An Optimized Conflict-free Replicated Set](https://arxiv.org/abs/1210.3368)
- [Enes, Almeida, Baquero and Leitão, Efficient Synchronization of State-based CRDTs](https://arxiv.org/abs/1803.02750)
- [Baquero, Almeida and Shoker, Pure Operation-Based Replicated Data Types](https://arxiv.org/abs/1710.04469)
- [Kleppmann and Beresford, A Conflict-Free Replicated JSON Datatype](https://arxiv.org/abs/1608.03960)
- [Weidner and Kleppmann, The Art of the Fugue: Minimizing Interleaving in Collaborative Text Editing](https://arxiv.org/abs/2305.00583)
- [Gomes, Kleppmann, Mulligan and Beresford, Verifying Strong Eventual Consistency in Distributed Systems](https://arxiv.org/abs/1707.01747)
- [Kleppmann, Mulligan, Gomes and Beresford, A highly-available move operation for replicated trees](https://martin.kleppmann.com/papers/move-op.pdf)
- [Kleppmann, Making CRDTs Byzantine Fault Tolerant (PaPoC 2022)](https://martin.kleppmann.com/papers/bft-crdt-papoc22.pdf)
- [Balegas et al., Extending Eventually Consistent Cloud Databases for Enforcing Numeric Invariants](https://arxiv.org/abs/1503.09052)
- [Bailis et al., Coordination Avoidance in Database Systems](https://arxiv.org/abs/1402.2237)
- [Kleppmann, Concurrent and Distributed Systems lecture notes (Cambridge)](https://www.cl.cam.ac.uk/teaching/2425/ConcDisSys/dist-sys-notes.pdf)
- [Kleppmann, Wiggins, van Hardenberg and McGranaghan, Local-first software (Ink and Switch)](https://www.inkandswitch.com/essay/local-first/)
- [Litt, Lim, Kleppmann and van Hardenberg, Peritext: A CRDT for Rich-Text Collaboration](https://www.inkandswitch.com/peritext/)
- [Yjs internals (INTERNALS.md)](https://github.com/yjs/yjs/blob/main/INTERNALS.md)
- [Yjs docs: Document Updates](https://docs.yjs.dev/api/document-updates)
- [Automerge docs: Welcome to Automerge](https://automerge.org/docs/hello/)
- [Automerge docs: Merge Rules](https://automerge.org/docs/reference/under-the-hood/merge-rules/)
- [Automerge docs: Conflicts](https://automerge.org/docs/reference/documents/conflicts/)
- [Automerge docs: Counters](https://automerge.org/docs/reference/documents/counters/)
- [Riak KV docs: Data Types](https://docs.riak.com/riak/kv/latest/developing/data-types/index.html)
- [Redis docs: Develop applications with Active-Active databases](https://redis.io/docs/latest/operate/rs/databases/active-active/develop/develop-for-aa/)
- [Redis docs: Strings and bitfields in Active-Active databases](https://redis.io/docs/latest/operate/rs/databases/active-active/develop/data-types/strings/)
