# Consistent hashing and hot-key mitigation

Why hash mod N reshuffles everything, how rings, rendezvous, jump and Maglev hashing move only a fair share of keys, how range shards and rebalancing work, and how to find and tame hot keys.

Storage, I/O and distributed · Core · 10 lessons · about 135 minutes · https://devdump.katkode.com/courses/consistent-hashing-hot-keys

Why it matters: Consistent hashing decides which replicas own a key.

Prerequisites: [Replication and quorums: N, R, W and what they really buy you](https://devdump.katkode.com/courses/replication-quorums.md)

## What you will learn

- Compute the fraction of keys that move when a cluster grows under hash mod N versus a consistent hash ring.
- Trace a key to its owner and its N-replica preference list on a ring with virtual nodes.
- Explain why load spread improves like 1 over the square root of the number of tokens per node.
- Compare rendezvous, jump, multi-probe and Maglev hashing on balance, memory, lookup cost and disruption.
- Choose between hash and range partitioning, and explain load-based splits, fixed partitions and directories.
- Explain how a range moves (snapshot, catch-up, cutover) and estimate rebalancing time from data size and stream rate.
- Explain why no scheme splits one hot key, find hot keys with Space-Saving or Count-Min, and pick replication, splitting or coalescing.
- Apply bounded loads and the power of two choices, and reason about the balance factor c.

## Lesson 1: Why hash mod N reshuffles almost every key

You have more data or traffic than one machine can hold, so you **partition** (shard) it: each key lives on exactly one server, or on one small group of replicas. In the previous course on replication and quorums, we assumed every client already knew which N replicas own a key. This course is about how that decision is made, and how it survives servers joining, leaving and crashing.

The obvious rule is `server = hash(key) mod N`. A good hash spreads keys evenly, every client can compute the answer with no lookup table, and with a fixed N it works well.

The trouble starts when N changes. Adding a server to grow capacity, or losing one to a crash, changes the divisor for *every* key.

**Predict:** You have 3 cache servers and add a fourth. Under hash mod N, roughly what fraction of keys now map to a different server: about 1/4, about 1/2, or about 3/4?

*Answer:* About **3/4**. Only keys whose hash gives the same remainder mod 3 and mod 4 stay put, and that is just 1 in 4 of them. For a cache, that means three quarters of the cache goes cold at the moment you added capacity, and the database behind it takes the misses.

**Animation: Eight keys under hash mod 3, then hash mod 4**
1. Eight user keys (u1 is user:1, and so on). To keep numbers short, our hash h is the MD5 of the key taken mod 1000 (MD5 is a standard hash function that turns any string into a 128-bit number). With 3 servers, each key goes to server h mod 3.
2. Traffic grows and we add a fourth server. Now the rule is h mod 4. Watch the server row.
3. 7 of the 8 keys changed server (only u6, h = 300, stays on S0). Theory says 3 of 4 keys move on average; this sample is a bit unlucky. Every moved key is a cache miss or a data transfer.

Why 3/4? Remainders mod $N$ repeat every $N$ values and remainders mod $N+1$ repeat every $N+1$ values. Because $N$ and $N+1$ share no common factor, the pair of remainders repeats only every $N$ times $(N+1)$ values: 12 values for 3 and 4. Write a hash in that window as $r$. Within the window every possible pair of remainders occurs exactly once (this is the Chinese remainder theorem). The matching pairs are (0, 0), (1, 1), up to $(N-1, N-1)$, so there are $N$ of them, and they are taken by $r = 0$ to $N-1$, where both remainders simply equal $r$. So every larger $r$ has two different remainders, and exactly $N$ of the $N(N+1)$ values stay put.

$$
\Pr[\,h \bmod N = h \bmod (N+1)\,] = \frac{N}{N(N+1)} = \frac{1}{N+1}
$$
*Fraction of keys that keep their server when going from N to N+1 servers under mod hashing: N matching values out of every N times (N+1), which simplifies to 1 over (N+1). The other N/(N+1) move: 75% for 3 to 4, about 91% for 10 to 11, 99% for 100 to 101.*

The minimum possible is very different. Going from N to N+1 equal servers, the new server should end up with $1/(N+1)$ of the keys, and *only those* need to move. From 10 to 11 servers that is about 9% of keys instead of 91%. John Lamping and Eric Veach of Google, in their 2014 paper on jump consistent hashing (which lesson 4 covers), give the same kind of example: going from 10 to 12 shards only needs to move 1/6 of the data, where mod hashing would rearrange almost all of it (5/6 by our count; our script measures 83.3%).

Karger and colleagues at MIT named the fix in 1997: a **consistent hash function** is one that "changes minimally as the range of the function changes". Their motivation was web caching. Many browsers had to agree on which cache holds a page, even though different clients had slightly different, out-of-date views of which caches were alive. Mod hashing fails badly there too: two clients that disagree on N disagree on almost every key.

> **key:** The goal of consistent hashing: when the set of servers changes, move only the keys that must move, which is about $K/N$ keys for $K$ keys and $N$ servers, and never shuffle keys between servers that did not change.

> **warn:** A central lookup table (key range to server) also gives minimal movement, and many databases use one. The catch is that every client must fetch and agree on the table. Consistent hashing lets each client compute the owner from the key and the server list alone.

**Quiz:** A cache tier uses hash mod N with 10 servers. One server crashes and clients switch to mod 9. Roughly what fraction of cache lookups now go to a server that does not hold the key?
A. About 10%, only the dead server's keys
B. About 50%
C. About 90%
D. None, because the hash function did not change

*Answer:* C. About 90%. Going from 10 to 9 has the same structure as 9 to 10: only 1 in 10 hash values gives the same remainder mod 9 and mod 10, so about 90% of keys move. Losing one server makes nearly the whole cache miss at once, which is exactly the kind of stampede that knocks over the database behind it.

**Quiz:** Which property does a consistent hash give that hash mod N does not?
A. Keys are spread evenly when the server set is fixed
B. Adding a server moves keys only onto the new server, never between existing servers
C. Every key is stored on more than one server
D. Lookups need no hash function at all

*Answer:* B. Adding a server moves keys only onto the new server, never between existing servers. Mod hashing spreads keys evenly; a ring needs virtual nodes to match it (lesson 3). What consistent hashing adds is monotonicity: when a server is added, the only keys that move are those that now belong to it. Replication is a separate choice layered on top.

## Lesson 2: The hash ring: each key goes to the next node clockwise

Picture the output range of a hash function bent into a circle, so the largest value wraps around to the smallest. This is the **ring**. Hash every server's name onto the ring too; that position is the server's **token**.

To find a key's owner, hash the key onto the ring and walk clockwise until you hit the first token. That server owns the key. Equivalently, each server owns the **arc** between the previous token and its own.

This is the formulation used by Dynamo and most systems since. Karger's original paper phrased it slightly differently (each item goes to the bucket point *closest* to it on the unit interval), but the key property is the same: a server's arrival or departure only affects the arc next to its own points. Dynamo hashes keys with MD5 to a 128-bit position; our toy ring below has just 24 slots.

**Animation: A 24-slot hash ring: add node D, then remove node B**
1. Positions 0 to 23 wrap around (23 is followed by 0). Nodes sit at hashed positions (picked for illustration): C at 7, B at 20, A at 21. Each slot is owned by the first node at or after it, walking clockwise (rightwards, wrapping).
2. Seven keys hash onto the ring. Each walks right to the next node: k1, k2 and k7 (which wraps past 23) go to C; k3 to k6 go to B. A owns one slot and gets nothing: random positions give very unequal arcs.
3. Add node D at slot 12. It takes over slots 8 to 12, which used to belong to B. Only k3 and k4 move (red), both from B to D. No key moves between old nodes.
4. Remove node B. Its slots 13 to 20 fall to the next node clockwise, A. Only B's keys k5 and k6 move. Everything owned by C and D stays put.

Why only those keys moved:

- **Join.** The new token splits exactly one arc. Keys in the part before the new token switch to the new node; every other arc is untouched.
- **Leave.** The departed node's arc merges into its clockwise successor's arc. Only its keys move, and they all go to one place.

So with $K$ keys and $N$ nodes owning equal arcs, adding a node moves only the keys in the arc its token takes, all from one neighbour (about $K/(2N)$ if it halves an arc): never more than necessary, but the new node gets a fair $K/(N+1)$ share only if it takes a little from every node, which needs many tokens per node (lesson 3).

$$
\text{keys moved} \le \frac{K}{N}
$$
*Assumes the arcs are equal in size. A token that halves an arc takes half of one node's keys, about half a fair share; a fair share for every newcomer needs many tokens per node. In the toy ring the arcs are far from equal: the new node D took 2 of 7 keys, and before it arrived A owned 1 slot of 24 while B owned 13.*

```
import bisect, hashlib

def h(s):
    return int(hashlib.md5(s.encode()).hexdigest(), 16)

class Ring:
    def __init__(self, nodes):
        self.points = sorted((h(n), n) for n in nodes)

    def owner(self, key):
        hashes = [p for p, _ in self.points]
        i = bisect.bisect_left(hashes, h(key))  # first token >= key
        return self.points[i % len(self.points)][1]  # wrap around

ring = Ring(["cache-a", "cache-b", "cache-c"])
print(ring.owner("user:42"))
```
*A minimal ring: tokens kept sorted, lookup is a binary search, so O(log T) for T tokens. Production code keeps the sorted hash list instead of rebuilding it per lookup.*

Replication fits on the ring naturally. In Dynamo, the node that owns a key (the **coordinator**) stores it and also replicates it to the next $N-1$ nodes clockwise. Note that from here $N$ means the replication factor from the previous course, the number of copies of each key, not the number of servers as in lesson 1. The list of nodes responsible for a key is its **preference list**, and that list is what the N, R and W quorum rules from the previous course operate on. A side effect: each node holds the keys of the ring region between itself and its N-th predecessor (the figure below traces it).

**Animation: Which slots does node B store? N = 2, then N = 3**
1. The toy ring after D joined: C at 7, D at 12, B at 20, A at 21. Each slot's coordinator is the first token clockwise. B coordinates slots 13 to 20.
2. N = 2: every key also goes to the next node clockwise. Keys in D's arc (8 to 12) have preference list D, B, so B stores them too: slots 8 to 20, everything after its 2nd predecessor C.
3. N = 3: C's arc (22, 23 and 0 to 7) has list C, D, B, so B stores it as well. B now holds every slot except 21, the arc of its 3rd predecessor A. A node stores the ring between its N-th predecessor and itself.

> **warn:** Consistent hashing minimises *movement*. It does not by itself give *balance*. With one random token per node, arcs vary wildly in size, as the toy ring shows. The next lesson fixes that.

**Quiz:** On a ring with tokens at A = 10, B = 40, C = 70 (positions 0 to 99, clockwise means increasing), where do keys at positions 55 and 95 go, and which keys move if node B is removed?
A. 55 to C, 95 to A; removing B moves keys in 11 to 40 to C
B. 55 to B, 95 to C; removing B moves keys in 41 to 70 to C
C. 55 to C, 95 to C; removing B moves every key
D. 55 to C, 95 to A; removing B moves keys in 11 to 40 to A

*Answer:* A. 55 to C, 95 to A; removing B moves keys in 11 to 40 to C. 55 walks clockwise to the first token at or after it, C at 70. 95 finds no token above it, wraps to 0 and reaches A at 10. B owns the arc 11 to 40; when B leaves, those keys continue clockwise to C. A's and C's existing keys do not move.

**Quiz:** A ring has 9 equal arcs, one token per node, holding 900,000 keys. You add a 10th node whose single token splits one arc exactly in half. How many keys move, and is the result balanced?
A. 90,000, and every node now holds 90,000
B. 50,000, all taken from one neighbour, so the new node and that neighbour hold 50,000 each while the others keep 100,000
C. 810,000, because every key is rehashed
D. 100,000, taken evenly from all nine nodes

*Answer:* B. 50,000, all taken from one neighbour, so the new node and that neighbour hold 50,000 each while the others keep 100,000. Each arc holds 900,000 / 9 = 100,000 keys. The new token takes half of one arc: 50,000 keys, all from a single neighbour. Movement is minimal, but the new node gets half a fair share and the eight untouched nodes stay at 100,000. One token per node cannot take load evenly from everyone; virtual nodes fix that.

## Lesson 3: Virtual nodes: many tokens per server smooth out the load

With one random token per node, arc sizes are wildly uneven. Mirrokni, Thorup and Zadimoghaddam, whose bounded-loads scheme is lesson 9, point out that with $n$ randomly placed nodes, some arcs are expected to be about $\log n$ times the average, so the busiest node can carry several times its share. There is a subtler effect too: a random key's arc is expected to be almost twice the average size, because big arcs catch more keys.

Dynamo's fix, borrowed from Karger's paper, is **virtual nodes**: each physical node gets $T$ tokens at independent random positions. A node's share is now the sum of $T$ small arcs scattered around the ring, and sums of many random pieces are much more even than one random piece.

**Animation: Share of the ring per node (8 nodes) as tokens per node grow**
1. T = 1 token per node (MD5 positions, computed). Fair share is 12.5%. node3 owns 27.3% and node1 owns 1.9%: a 14x spread.
2. T = 16 tokens per node: the largest share falls to 15.6% (1.25x fair), the smallest is 8.6%.
3. T = 256 tokens per node: every node is between 11.6% and 13.1%. Balance improves slowly but steadily with more tokens.

How fast does it improve? Each of a node's $T$ arcs has a size with standard deviation roughly equal to its mean: the gaps between random points on a circle behave like exponential random variables, and an exponential variable's standard deviation equals its mean. Adding $T$ independent arcs multiplies the mean by $T$ but the standard deviation only by $\sqrt{T}$, because variances add: $T$ arcs have $T$ times the variance, and the standard deviation is the square root of the variance. So the spread relative to the mean is $\sqrt{T}$ divided by $T$, which is $1/\sqrt{T}$.

$$
\frac{\sigma}{\mu}\Big(\text{share of one node}\Big) \approx \frac{1}{\sqrt{T}}
$$
*Relative spread of node shares with T tokens per node: sigma, the standard deviation of one node's share, divided by mu, the mean share, is about 1 over the square root of T. 100 tokens gives about 10% spread; 10,000 tokens would be needed for 1%.*

**Animation: Spread of node shares versus tokens per node**
1. Points: our simulation, 10 nodes, average over 20 random rings. Lamping and Veach report a similar trend: 0.998, 0.315, 0.0997 and 0.0316 for 1, 10, 100 and 1000 points per bucket.
2. Even with 1000 tokens per node, Lamping and Veach found about 1% of buckets at least 8% above or below average. Balance from tokens is cheap to start and expensive to finish.

Dynamo lists three further benefits of virtual nodes:

- When a node fails, its load spreads across many survivors instead of landing on one successor.
- A new node takes a roughly equal slice from every existing node.
- A bigger machine can simply get more tokens, so capacity can be weighted.

**Animation: Removing node3: who absorbs its load?**
1. T = 1. Before: node3 owns 27.3% of the ring.
2. node3 leaves. Its whole arc goes to its single clockwise successor, node2, which jumps from 8.1% to 35.4%. A failure can cascade if that neighbour was already busy.
3. T = 64. Before: node3 owns 12.0%.
4. node3 leaves. Its 64 small arcs are scattered, so all 7 survivors gain between 0.8 and 2.8 points. No single node takes the hit.

Virtual nodes complicate replication: the next $N$ tokens clockwise might belong to fewer than $N$ machines. Dynamo builds the preference list by **skipping** tokens whose physical node is already in the list.

**Animation: Building a preference list with virtual nodes (N = 3)**
1. Toy ring, read clockwise from the top: 3 physical nodes A, B, C with 2 tokens each. Key k hashes to the marked position.
2. Walk clockwise. The first token is A, so A is the coordinator: replica 1.
3. Next token is B: replica 2.
4. Next token belongs to A again. A already holds a copy, so Dynamo skips it: two copies on one machine would die together.
5. Next is C: replica 3. The preference list is A, B, C, three distinct machines, which is what N = 3 in the quorum rules assumes.

Tokens are not free. Every client or router stores all of them ($S$ nodes times $T$ tokens), and Dynamo nodes gossip this membership: every second each node swaps its view of the token list with a randomly chosen peer, so a change spreads through the cluster in a few rounds. Dynamo's paper describes moving from **strategy 1** (T random tokens per node, ranges defined by token values) to **strategy 3**: split the hash space into $Q$ fixed, equal partitions and give each of $S$ nodes $Q/S$ of them. Strategy 3 balanced load best and cut membership metadata by three orders of magnitude. Many random tokens have a second cost: Cassandra's docs say its old default of 256 per node coupled many physical nodes together, raising the risk of unavailability, so Cassandra 3.x added a deterministic token allocator that balances the ring with far fewer tokens (the default is now 16, lesson 6). Lesson 5 shows how fixed partitions are handed over when nodes join and leave.

Virtual nodes are the ring's answer to balance: spend memory on tokens. The next lesson looks at consistent hashes that need no tokens at all, and at the one Google built for its load balancers.

**Quiz:** You run 20 nodes with 1 token each and see one node at 3x average load. Which change reduces the spread of per-node load most directly?
A. Switch the key hash from MD5 to a faster hash
B. Give each node about 100 tokens (virtual nodes)
C. Add 5 more nodes with 1 token each
D. Replicate every key to 3 nodes

*Answer:* B. Give each node about 100 tokens (virtual nodes). Spread comes from uneven arc sizes. With T tokens per node the relative spread falls roughly like 1/sqrt(T), so 100 tokens cuts it to around 10%. A different hash function does not change the geometry, more single-token nodes stay just as uneven, and replication multiplies storage without evening out arcs.

**Quiz:** With 64 tokens per node, a node fails. Compared with 1 token per node, what happens to its load?
A. It all moves to one successor either way
B. It is lost until the node returns
C. It moves to the node with the most tokens
D. It spreads across many survivors in small pieces

*Answer:* D. It spreads across many survivors in small pieces. Each of the failed node's 64 arcs is absorbed by whichever node holds the next token after it, and those are scattered across the cluster. In the simulation every survivor gained 0.8 to 2.8 points instead of one neighbour gaining 27.

## Lesson 4: Rendezvous, jump and Maglev: consistent hashing without a ring

The ring is not the only consistent hash. Several others are in wide use, and each trades the same four things differently: how evenly load spreads, how much memory a client keeps, how long a lookup takes, and how many keys move when the set of servers changes. Start with the simplest one, which needs no ring and no tokens at all.

**Rendezvous hashing**, also called **highest random weight (HRW)** hashing, comes from David Thaler and Chinya Ravishankar at the University of Michigan (a 1996 technical report, published in IEEE/ACM Transactions on Networking in 1998). For a key $k$, compute a pseudo-random **weight** from the key and each server's name together, $w(k, S_i)$, and send the key to the server with the highest weight. Every client with the same server list computes the same answer, with no shared table and no tokens.

**Animation: Rendezvous hashing: 4 keys, 3 servers, then C leaves**
1. Every server scores every key: here the MD5 of key and server name together, mod 1000 (computed). The scores for one key are unrelated, so each server is equally likely to win.
2. The highest score wins: user:1 goes to A (932 beats 921), user:2 to B (886), user:3 and user:4 to C (582 and 856).
3. C leaves. Only C's two keys move, each to its second-highest score: user:3 to A (367), user:4 to B (36). user:1 and user:2 keep their servers, because their maximum never involved C.
4. C returns, and exactly its old keys come back to it. Sorting a key's scores also gives a ready-made preference list: take the top N servers for N replicas.

Why so little moves: removing a server changes the maximum only for keys whose maximum *was* that server, so only its keys move, and they spread over all survivors according to their second-best scores. The authors prove that any mapping that splits objects evenly over $n$ servers must remap at least $1/n$ of them when a server leaves or returns, and HRW meets that bound.

The price is lookup time: every lookup computes $n$ scores, $O(n)$ for $n$ servers. With a few dozen servers that is nothing; with thousands it is why packet load balancers precompute a table instead, as Maglev does below.

**Weighted servers.** To give server $i$ a share proportional to a capacity weight $w_i$ (not the per-key score above), turn each key-server hash into a uniform number $u$ strictly between 0 and 1 and score with $w_i / (-\ln u)$. This is the logarithmic method of Christian Schindelhauer and Gunnar Schomaker (Weighted Distributed Hash Tables, SPAA 2005), and Ceph's CRUSH straw2 buckets use the same rule; we checked the argument below by simulation. The value $-\ln u$ is exponentially distributed, so $(-\ln u)/w_i$ is an exponential with rate $w_i$. The highest score $w_i/(-\ln u)$ belongs to the server with the smallest $(-\ln u)/w_i$, and among independent exponentials the smallest is server $i$'s with probability $w_i / \sum_j w_j$. Our simulation with weights 1, 2 and 1 over 200,000 keys gave shares of 25.0%, 50.3% and 24.8%.

**Jump consistent hash** (John Lamping and Eric Veach, Google, 2014) goes to the other extreme: no memory at all and near-perfect balance, but buckets must be numbered $0$ to $n-1$, so you can add or remove only at the end. It suits numbered shards that are each backed by replicas, not a fleet where any machine may die.

Jump hash needs a stream of random-looking numbers that depends only on the key. It gets them from a **linear congruential generator** (LCG), the classic cheap pseudo-random generator: multiply the state (which starts as the key) by a fixed large constant, add 1, and let the result wrap around at $2^{64}$. The top 31 bits of the new state, plus 1, divided by $2^{31}$, give a random number $r$ between 0 and 1, and the next jump point is $(b+1)/r$, rounded down.

**Animation: Jump consistent hash for key 42 with 5 buckets**
1. Start before bucket 0. b is the current answer, j is the next bucket count at which this key would jump.
2. First pass: b = 0. A step of a 64-bit linear congruential generator gives a fresh pseudo-random number; shifting the state right by 33 bits keeps its top 31 bits.
3. Next jump point: j = 1. So this key would move to bucket 1 as soon as there are 2 buckets. 1 < 5, so loop.
4. Second pass: b = 1, and the next jump point is j = 2 (it moves to bucket 2 once there are 3 buckets). Still below 5.
5. Third pass: b = 2 and the next jump is at j = 22. That is past 5 buckets, so the loop ends.
6. Answer: bucket 2. Key 42 stays in bucket 2 for every bucket count from 3 to 22, and only moves when the 23rd bucket is added.

The idea: as the bucket count grows from $n$ to $n+1$, a key must jump to the new bucket with probability $1/(n+1)$ and otherwise stay. Why $(b+1)/r$: a key in bucket $b$ survives each growth step from $k$ to $k+1$ buckets with probability $k/(k+1)$, and these chances multiply and cancel, so it is still in bucket $b$ at $n$ buckets with probability $(b+1)/n$. The chance that $(b+1)/r$ is at least $n$ is the chance that $r$ is at most $(b+1)/n$, which is exactly $(b+1)/n$. The loop skips straight from one jump to the next using a pseudo-random sequence seeded by the key, so the expected number of iterations is less than $\ln n + 1$.

A fourth design keeps the ring but spends its effort on lookups instead of tokens. **Multi-probe consistent hashing** (Ben Appleton and Michael O'Reilly, Google, 2015) puts each server on the ring once and hashes each *key* $p$ ways ($p$ probes; lessons 1 and 2 used $K$ for the number of keys). For each probe it finds the next server clockwise and keeps the server that lies closest after its probe. The expected peak-to-average load is about $p/(p-1)$, so $p = 21$ gives about 1.05, which their experiments confirm, while storing only $n$ tokens.

**Maglev** is Google's software network load balancer, described by Daniel Eisenbud and colleagues at NSDI 2016. Every packet of a TCP connection must reach the same backend. Maglev records each connection's backend in a local connection-tracking table, but packets of one connection can reach different Maglev machines and the tables can fill, so it also needs a consistent hash that every Maglev machine computes the same way. Its designers wanted near-perfect balance, since otherwise backends must be over-provisioned for the peak, and accepted slightly more than minimal disruption, because connection tracking already protects most live connections.

Maglev builds a **lookup table** of prime size $M$, and a lookup is one array access: the packet's hash mod $M$. To fill the table, each backend gets its own **preference list**, a permutation of all $M$ slots built from two hashes of its name. Backends then take turns: each claims its most preferred slot that is still empty, until the table is full.

$$
\text{offset} = h_1(\text{name}) \bmod M,\quad \text{skip} = h_2(\text{name}) \bmod (M-1) + 1,\quad \text{perm}[j] = (\text{offset} + j\cdot\text{skip}) \bmod M
$$
*M must be prime so that every skip from 1 to M-1 is coprime to M; that makes each preference list visit every slot exactly once. The paper uses M = 65,537 by default.*

**Animation: Filling a Maglev lookup table: M = 7, three backends**
1. Preference rows list slots in the order each backend wants them, from (offset, skip) = (3, 4), (0, 2) and (3, 1), the pairs in the paper's Table 1. The bottom row is the table itself, slots 0 to 6.
2. Round 1. B1 takes its first choice, slot 3. B2 takes slot 0. B3 also wants slot 3, finds it taken, and takes its next choice, slot 4.
3. Round 2. B1's next choices 0 and 4 are taken, so it takes 1. B2 takes 2. B3 takes 5.
4. Round 3. B1 skips 5 and 2 (taken) and takes 6. The table is full: B1 has 3 slots, B2 and B3 have 2 each. With n backends, each always gets floor(M/n) or ceil(M/n) slots.
5. Remove B2 and rebuild with B1 and B3. B2's slots 0 and 2 must change. Slot 6 also flips from B1 to B3: one key range moves between survivors, the extra disruption Maglev accepts to stay balanced (4 and 3 slots).

At realistic sizes, our simulation with 100 backends and $M$ = 65,537 gave every backend between 0.9994 and 1.001 times its fair share of slots. Removing one backend changed 1.57% of slots on average over 10 removals, against an unavoidable 1.0%. With only 1,009 slots (about 10 per backend), the fullest backend was 9% above average, which is why the paper picks $M$ larger than 100 times the number of backends, keeping shares within 1%. In the paper's own comparison, filling a 65,537-entry table for 1,000 backends with the ring or with rendezvous needed backends over-provisioned by 29.7% and 49.5%; at 655,373 entries, 10.3% and 12.3%. Those tables give each backend only about 65 or 655 entries, so random placement is uneven; the rendezvous bar below looks far better only because it places 10,000 keys per backend. Building a Maglev table took 1.8 ms at 65,537 entries and 22.9 ms at 655,373.

**Animation: 100 backends: balance and disruption (simulated)**
1. Busiest backend's share divided by the average. Ring: mean over 20 random rings. Rendezvous: 1M sampled keys, so about 0.02 of its 1.02 is sampling noise. Maglev: exact slot counts.
2. Percent of keys or slots that change owner when 1 of the 100 leaves; the minimum is 1%. Ring: the leaver's share (1% expected). Rendezvous: 0.99% measured. Maglev, M = 1,009: 4.86% (one removal); M = 65,537: 1.57% (mean of 10).

Where each one fits:

- **Ring with virtual nodes:** storage systems that need arbitrary joins and leaves plus preference lists (Dynamo, Cassandra).
- **Rendezvous:** a modest number of servers, or whenever a ranked list of replicas per key is handy. The PIM version 2 multicast routing protocol adopted it to pick rendezvous points.
- **Jump hash:** numbered shards, each itself replicated, that grow or shrink only at the end.
- **Multi-probe:** ring-like flexibility with little memory, paying $p$ probes per lookup.
- **Maglev:** packet load balancers, where a lookup must be one memory access and balance must be near perfect.

> **key:** All of these keep the core promise that a departing server's keys are the ones that move (Maglev adds a small extra). They differ in what they spend: tokens in memory (ring), CPU per lookup (rendezvous, multi-probe), freedom of membership (jump), or a little disruption (Maglev).

**Quiz:** A Maglev table with M = 7 reads B2, B1, B2, B1, B3, B3, B1 for slots 0 to 6. B2 is removed and the table rebuilt. Which statement holds?
A. Only slots 0 and 2 change, as on a ring
B. Every slot is reassigned at random, since the table is rebuilt from scratch
C. No slot changes until existing connections close
D. Slots 0 and 2 change, and a few other slots may change too

*Answer:* D. Slots 0 and 2 change, and a few other slots may change too. B2's slots must get a new owner. The rebuild lets the survivors claim slots in preference order, so a few slots can flip between survivors: in the paper's example slot 6 moves from B1 to B3. Most slots keep their owner because each backend's preference list is unchanged, so the rebuild is far from random.

**Quiz:** You must place 3 replicas per key on 40 storage nodes. Any node can fail at any time, and clients must compute placement without a shared table. Which scheme fits worst?
A. Rendezvous hashing, taking the 3 highest scores
B. A ring with virtual nodes and a preference list
C. Jump consistent hash over node numbers 0 to 39

*Answer:* C. Jump consistent hash over node numbers 0 to 39. Jump hash can only remove the highest-numbered bucket. If node 17 dies you must renumber, and renumbering moves keys between many healthy nodes. Rendezvous gives a ranked list of servers for free, and the ring builds one by walking clockwise and skipping repeated machines.

## Lesson 5: Range partitioning and directories: the other way to shard

Hashing scatters neighbouring keys on purpose. That is exactly wrong when queries read *ranges*: all orders between 10:00 and 10:05, every event of user 42 in time order, a prefix scan. **Range partitioning** keeps keys sorted and gives each shard a contiguous slice of the key space, so a range scan touches one or a few shards. Bigtable splits each table into **tablets** of about 100 to 200 MB; CockroachDB stores all data as one sorted map cut into **ranges**.

Range boundaries are not computed from a hash, so they must be written down: a **directory** maps each key range to the nodes that hold it. Bigtable keeps tablet locations in a three-level hierarchy, much like the levels of a B+ tree index: a file in the Chubby lock service points to a root tablet, which points to METADATA tablets. CockroachDB keeps a two-level index of **meta ranges**: meta1 addresses meta2, and meta2 addresses the data ranges. Each node caches the meta2 entries it has used and refreshes a stale one with an ordinary read.

**Predict:** An orders table is keyed by an auto-increment id, and 1,000 new orders arrive per second. Compare 4 range shards (ids cut into 4 contiguous intervals) with 4 hash shards. How many inserts per second does the busiest shard take in each layout?

*Answer:* Range: **all 1,000**. A new id is always the largest so far, so every insert lands in the last range and the other three take none. Hash: our script (MD5 of 'order:' plus the id, mod 4, for ids 5,000,000 to 5,000,999) gives 254, 245, 267 and 234, so the busiest takes 267. Sequential keys turn range partitioning into one hot shard.

**Animation: 1,000 sequential inserts per second: range versus hash shards**
1. Range shards on ids: shard 3 owns everything above the last boundary, so it takes every new insert. The other three only serve reads of old orders.
2. Hash shards: the same 1,000 ids spread 254, 245, 267, 234 (computed). The price is that a scan over 'the last 1,000 orders' now visits all 4 shards.

Ranges change shape as data and traffic change. CockroachDB splits a range in two when it grows past the default range size, and merges small neighbouring ranges back together, which its docs say improves both query latency and survivability. A split is mostly bookkeeping: the new range starts as a new Raft group (the set of replicas that agree on a range's writes using Raft, the consensus protocol named in the previous course) with the same members as the old one, and one transaction updates meta2 with the new boundaries.

Size is not the only trigger. With **load-based splitting**, on by default, a range whose load passes a threshold becomes eligible to split: in current versions load is CPU time by default (`kv.range_split.load_cpu_threshold`, 500 milliseconds of CPU per second), or queries per second in QPS mode (`kv.range_split.load_qps_threshold`, 2,500 by default). CockroachDB then gathers per-key statistics and looks for a point that divides the traffic evenly, judged by two heuristics: **balance** (if 99% of the traffic is on one key, isolating it barely helps; at 60% it probably does) and **split crossing** (how many queries would now span two ranges and pay the overhead of both).

**Animation: A load-based split, and the case it cannot fix**
1. In QPS mode: one range holds keys a to h and serves 4,000 queries per second in total (illustrative numbers), above the 2,500 default, so it becomes eligible to split.
2. Running total reaches half the traffic, 2,000, right after key e. Splitting between e and f gives two ranges of 2,000 each, both under the threshold, and each can live on a different node.
3. Now the traffic is inserts of ever-increasing keys: all 3,000 per second land past the last key. No split point helps; the right-hand side always gets every write. CockroachDB's docs describe exactly this hot spot.

The fix is to put a hash back in front. A CockroachDB **hash-sharded index** adds a hidden computed **shard column** derived from a hash of the sequential column, and orders rows by shard first. The docs' example table gets a shard column named `crdb_internal_ts_shard_16`, one of 16 buckets, so inserts spread over 16 places, each still sequential inside its bucket. The cost is on reads: a scan over the original column must now visit every bucket and merge, the same fan-out as DynamoDB's suffixed keys in lesson 7. The docs also warn that more buckets than nodes gives diminishing returns.

A directory does not have to hold ranges of *keys*. Dynamo's final design, **strategy 3** from lesson 3, still hashes keys but cuts the hash space into $Q$ fixed, equal partitions and assigns each of $S$ nodes $Q/S$ of them. When a node joins it steals partitions from the others, and when one leaves its partitions are handed out at random to the rest, always keeping about $Q/S$ each. Because partitions never change shape, each can be stored as its own file and moved by transferring that file.

**Animation: Fixed partitions: Q = 12, a node joins, then one leaves**
1. 12 fixed partitions on 3 nodes, 4 each. A key's hash picks its partition (for example hash mod 12); the table picks the node.
2. Node D joins and steals one partition from each node: p9, p10 and p11. 3 of 12 partitions move, 25%, exactly the minimum for a fourth node. Nothing moves between A, B and C.
3. Node B leaves. Its partitions p1, p4 and p7 go one each to A, C and D (Dynamo picks at random; here by hand). Every node is back to 4, and only B's partitions moved.

Vitess, which shards MySQL, mixes the two ideas. It computes a **keyspace ID** for each row from its sharding key, using a function you choose per table (its primary vindex), and each shard owns a contiguous key range of keyspace IDs: with two shards, keyspace IDs whose first byte is below 0x80 go to the first. The function decides whether neighbouring keys stay together, and the shard map is a directory, so resharding is splitting key ranges.

Computed placement versus a directory:

- **Computed (ring, rendezvous, jump, Maglev):** any client places any key from the server list alone. No lookup, nothing to keep consistent beyond membership. But placement follows the hash, so you cannot move one hot range by itself or keep related keys together.
- **Directory (ranges, fixed partitions):** any assignment is allowed, so a hot range can be split and moved and data can follow locality rules. The price is a lookup (cached in practice) and a source of truth that must itself be replicated and agreed on, usually with a consensus protocol such as Raft or Paxos, in which a majority of replicas must agree on each change.

> **key:** Hash placement balances by construction and needs no lookup. Range placement keeps order for scans but must split, merge and track ranges in a directory, and sequential keys defeat it unless a hash prefix spreads them.

> **warn:** Load-based splitting cannot split one key. If a single key is over the threshold, the best a split can do is give it a range of its own; the hot-key tools of lesson 7 still apply.

**Quiz:** A metrics store ingests readings keyed by (sensor_id, timestamp) from thousands of sensors, and the main query is 'all readings of one sensor in the last hour'. Which layout fits best?
A. Range-partition by (sensor_id, timestamp): each sensor's readings are contiguous, and concurrent writes from many sensors land all over the key space
B. Hash the whole (sensor_id, timestamp) key
C. Range-partition by (timestamp, sensor_id)
D. Hash only the timestamp

*Answer:* A. Range-partition by (sensor_id, timestamp): each sensor's readings are contiguous, and concurrent writes from many sensors land all over the key space. Ordering by sensor, then time makes the main query one short scan, and because thousands of sensors write at once, inserts spread across ranges instead of piling onto the end. Timestamp first sends every new reading to the last range; hashing the full key scatters one sensor's hour across every shard.

**Quiz:** Why did Dynamo move from random tokens (strategy 1) to Q fixed partitions (strategy 3)?
A. Fixed partitions removed the need for replication
B. Fixed partitions keep keys sorted, enabling range scans
C. Fixed partitions let clients skip the hash function
D. Q/S partitions per node balanced load best, cut membership data by about a thousandfold, and let a partition move as one file

*Answer:* D. Q/S partitions per node balanced load best, cut membership data by about a thousandfold, and let a partition move as one file. Keys are still hashed into partitions, so order is not preserved and replication still applies. What changed is that partitioning and placement became independent: the load balanced better for the same metadata, the gossiped membership shrank by three orders of magnitude, and bootstrapping became a file transfer instead of a scan.

## Lesson 6: Moving the data: rebalancing when ownership changes

The earlier lessons count which keys change owner. Someone then has to copy those keys while the cluster keeps serving reads and writes, without losing a write that arrives halfway through, and without the copy itself overloading the cluster. Real rebalancing incidents happen here: overloaded senders, half-finished moves, writes lost at the switch.

Dynamo's paper gives the tiny case. On a ring whose nodes run A, B, C, D, E, F, G clockwise (the paper's Figure 2), with $N = 3$, node X joins between A and B. X becomes responsible for the ranges (F, G], (G, A] and (A, X], so nodes B, C and D no longer need to store those ranges. B, C and D *offer* the keys to X, X *confirms*, and only then do they transfer. The confirmation round guarantees X never receives the same range twice. Removing a node runs the same process in reverse.

**Animation: Moving range R from node P to node Q without losing writes**
1. Range R is moving from P to Q. The directory (or gossiped membership) marks Q as pending. P is still the owner and serves every read and write.
2. P sends a snapshot: R's data as of one moment t0. Meanwhile a client writes key k. P is still the owner, so P accepts the write.
3. Q catches up by applying every change made after t0, including the write to k. CockroachDB replays the range's Raft log after loading the snapshot.
4. Cutover: writes to R pause briefly (Vitess documents a few seconds of read-only), the last changes drain, and one recorded update makes Q the owner.
5. Clients now go to Q. P deletes its copy only after the switch; until then it was the safe fallback if Q failed mid-copy.

This is the shape you met when building a new follower in the previous course, and CockroachDB and Vitess both use it. A CockroachDB replica being added receives a **snapshot**, a copy of the range's data as of one timestamp, and then replays every Raft log entry written since the snapshot until it is current ([replication layer docs](https://www.cockroachlabs.com/docs/stable/architecture/replication-layer)). Vitess resharding copies data to the new shards, verifies it and keeps it up to date while the old shards keep serving all reads and writes; switching over costs a few seconds in which existing data can be read but nothing new written. The rule in both: the old owner stays authoritative until the new one has caught up, and ownership flips in one recorded step.

**Quiz:** Range R is moving from node P to node Q. Q has loaded a snapshot and is applying newer changes, but the cutover has not happened. A client writes key k in R. What should happen?
A. Q accepts the write, since it will own R soon
B. The write fails until the move completes
C. P accepts it as the current owner, and the change reaches Q through the catch-up stream
D. P and Q both accept it independently and reconcile later

*Answer:* C. P accepts it as the current owner, and the change reaches Q through the catch-up stream. Until the cutover is recorded, P is the only owner, so there is exactly one place where writes are ordered. The catch-up stream carries the write to Q. Letting Q accept early, or both accept, creates two histories that must be merged; failing writes for the whole copy would be an outage.

Who decides that ownership changed? In Dynamo an administrator issues the join or leave explicitly, the change is written to persistent storage, and gossip spreads it: each node contacts a random peer every second, as in lesson 3, and **seed** nodes known to everyone keep separate groups from forming. Cassandra gossips versioned state, a (generation, version) pair per node, so newer information wins. Until gossip converges, nodes can briefly disagree about an owner, and the replication and quorum rules of the previous course absorb that. A directory instead records ownership in a store replicated by consensus, giving one answer at any moment.

Cassandra shows the operational details. A joining node picks its tokens (`num_tokens`, 16 in the current default configuration), then streams each range it will own from that range's current primary replica, so it starts consistent. If a needed replica is down, the bootstrap fails rather than risk missing data. A failed bootstrap can be resumed, but the docs warn that resuming over an earlier partial attempt can skip or duplicate data unless its files are cleaned up first. `nodetool decommission` streams a live node's data away; `removenode` rebuilds a dead node's ranges from the surviving replicas.

Streaming is bulk sequential I/O that competes with live traffic, so it is throttled. Cassandra's [`stream_throughput_outbound`](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html) defaults to 24 MiB/s per node, because unthrottled streaming during bootstrap or repair can saturate the network and slow requests. Dynamo's first design had the opposite problem: handing off a range meant scanning a node's whole local store, so it ran at the lowest priority, and in busy season bootstrapping took almost a day.

$$
\text{time} = \frac{D}{S \cdot r}
$$
*Transfer time for D bytes sent by S senders at r bytes per second each. 2 TB from 10 senders at 50 MB/s: 2,000,000 MB / 500 MB/s = 4,000 s, about 67 minutes. From one sender at 40 MB/s, the rate Cassandra's 2009 paper reported: 50,000 s, about 13.9 hours.*

**Animation: Time to move data versus number of senders**
1. 2 TB at 50 MB/s per sender: one sender needs 11.1 hours, 10 senders 67 minutes. Drag the sliders to try your own cluster.
2. Cassandra's default throttle is 24 MiB/s, about 25 MB/s, per node. Then 10 senders need about 2.2 hours for 2 TB and a single sender about 22 hours.
3. This is the payoff of virtual nodes and small partitions: a joining node takes small pieces from many senders at once. With one token per node, a single neighbour sends everything.

A failure halfway through is survivable precisely because the old owner stays authoritative. If the new node crashes mid-copy, nothing is lost; the copy restarts or resumes. If a sender crashes, the remaining ranges can be streamed from another replica. The dangerous bugs sit at the switch: two nodes that both believe they own a range (fence the old owner with a version or epoch in the directory, as in the failover lesson of the previous course), or a write the old owner accepted after the final changes were sent.

Caches are the easy case: nothing must be copied, because a moved key simply misses once and is refetched from the database. The danger is many misses at once. Facebook's memcache paper describes **Cold Cluster Warmup**: clients of a new, empty cache cluster fetch misses from a warm cluster instead of the databases, which brings the cold cluster to full capacity in a few hours instead of a few days. Deletes to the cold cluster carry a two-second hold-off so that a stale value from the warm cluster cannot be added back right after an invalidation.

> **key:** Rebalancing is: copy a snapshot, catch up on changes, then switch ownership in one recorded step. The old owner serves until the switch, the copy is throttled, and many senders (virtual nodes, small partitions) make it fast.

**Quiz:** A new node must receive 1.5 TB. Every sender is throttled to 25 MB/s. Roughly how long does the transfer take with 1 sender, and with 30 senders?
A. About 16.7 hours, and about 33 minutes
B. About 1.7 hours, and about 3 minutes
C. About 16.7 hours either way, since the receiver is the limit
D. About 60 hours, and about 2 hours

*Answer:* A. About 16.7 hours, and about 33 minutes. 1.5 TB is 1,500,000 MB; at 25 MB/s that is 60,000 s, about 16.7 hours. 30 senders give 750 MB/s, so 2,000 s, about 33 minutes, as long as the receiver's network and disk can absorb 750 MB/s. If they cannot, the receiver becomes the bottleneck, so check both ends.

## Lesson 7: Hot keys: perfect key balance, unbalanced traffic

Everything so far balances **keys**. Servers actually carry **requests**, and real request streams are skewed: a viral post, a celebrity profile, today's date as a partition key. A key's traffic cannot be divided by any partitioning scheme, because a key lives in exactly one place. If one key gets more traffic than one server can serve, no ring, however smooth, will save you.

A common model for skew is a **Zipf** distribution: the $i$-th most popular key gets traffic proportional to $1/i^{s}$. Our worked example uses $s = 1$, one million keys and 1,000,000 requests per second, spread over 10 servers. Keys are placed by hash, so each server holds almost exactly 100,000 keys. To find the hottest key's share, add up the weights 1, 1/2, 1/3, and so on up to one millionth: the total, called the harmonic number, is about 14.39 (close to the natural log of a million, 13.82, plus 0.577). The top key has weight 1, so it gets 1 over 14.39 of all traffic.

$$
p_1 = \frac{1}{\sum_{i=1}^{10^6} 1/i} = \frac{1}{14.39} \approx 6.95\%
$$
*Share of all traffic going to the single hottest key under Zipf with s = 1 over a million keys: about 69,500 requests per second. The top 10 keys together get 20.4%.*

**Animation: Requests per server under Zipf traffic (thousands per second)**
1. Plain hashing. Average is 100k/s, but S1 serves 182.6k/s (1.83x): it happens to hold the 1st, 4th and 6th hottest keys. S0 holds the 2nd and 5th.
2. Replicate the 10 hottest keys onto 4 consecutive servers each and spread their reads evenly. Max drops to 123.1k/s (1.23x).
3. Replicate the 10 hottest keys to all 10 servers (or serve them from a cache in every client). Max is 107.5k/s, about 1.08x average. Simplified model: reads only, no cost for keeping copies fresh.

**Predict:** Same Zipf workload. Instead of replicating, you keep adding servers: 10, 20, 40, 80. The average per server halves each time. What happens to the busiest server?

*Answer:* It stops improving. Our script gives a busiest server of 182.6k, 125.1k, 91.1k and 82.3k requests per second, while the average falls to 12.5k. At 80 servers the hottest one is 6.6x average, because it still serves the top key's 69.5k/s on its own. **The hottest key's rate is a floor no amount of partitioning removes.**

Real systems hit exactly this. Facebook runs memcached, an open-source in-memory key-value cache, on many servers in front of its databases, and its memcache paper notes that a single key can account for 20% of a server's requests. DynamoDB, Amazon's managed key-value database service, documents a hard per-partition limit (3,000 read units or 1,000 write units per second, where a read unit is one strongly consistent read of an item up to 4 KB and a write unit is one write of an item up to 1 KB): its adaptive capacity can isolate a very hot item onto its own partition, but cannot give one item more than that partition maximum. Dynamo's paper even saw *worse* imbalance at low traffic, when fewer popular keys dominated.

The toolbox for hot keys:

1. **Replicate the hot key** to several servers and spread reads. Memcache at Facebook replicates some key families within a pool, and each client picks a replica based on its own IP address. Cost: every write or invalidation must reach every copy.
2. **Split the key** (write sharding). Append a suffix: `2014-07-09.1` to `2014-07-09.200` in DynamoDB's own example. Writes spread across 200 partition keys, but reading the whole day now takes 200 queries plus a merge.
3. **Cache close to the client.** A small in-process cache absorbs the hottest reads before they reach the shard, at the price of staleness or an invalidation channel.
4. **Coalesce misses.** When a hot key expires, thousands of clients miss at once (a **thundering herd**). Let one refill it while the rest wait.

**Animation: Memcache leases stop a thundering herd on a hot key**
1. A hot key was just invalidated. Web server 1 misses, and memcached hands it a lease: a 64-bit token that grants the right to refill this key.
2. Web server 2 misses moments later. memcached issues at most one token per key every 10 seconds by default, so it tells server 2 to wait briefly instead of hitting the database.
3. Only the lease holder queries the database and sets the value, presenting its token.
4. Server 2 retries a few milliseconds later and hits. On a set of herd-prone keys, Facebook measured peak database queries fall from 17K/s to 1.3K/s with leases.

```
import random, zlib

SUFFIXES = 20   # 10,000 writes/s / 1,000 per partition = 10, doubled for headroom

def write_key(day):
    # random suffix: best spread, but a reader cannot find one item by id
    return f"{day}.{random.randint(1, SUFFIXES)}"

def write_key_for(day, order_id):
    # calculated suffix: same spread, and a GetItem can recompute it
    return f"{day}.{zlib.crc32(order_id.encode()) % SUFFIXES + 1}"

def keys_to_read_whole_day(day):
    return [f"{day}.{n}" for n in range(1, SUFFIXES + 1)]  # fan-out + merge
```
*Key splitting in the style of DynamoDB's write-sharding guide. This sketch sizes it for a stated load of 10,000 one-unit writes per second against a 1,000 write units per second partition limit: each suffix gets about 500/s.*

> **warn:** Splitting or replicating every key is wasteful: reads fan out or memory multiplies. Detect the few hot keys (sampling, per-key counters, or top-k sketches: small fixed-size summaries that estimate the most frequent keys in a stream without keeping a counter for every key) and treat only them specially. Facebook replicates only when a key family is small, fetched in big batches, and requested faster than one server can serve. The next lesson shows two such detectors.

> **key:** Consistent hashing balances keys. Hot keys need a different tool: copies (replication, client caches) for read-hot keys, splitting for write-hot keys, and miss coalescing for keys that expire under load.

**Quiz:** A counter key receives 50,000 increments per second; a shard can absorb 8,000 writes per second. Which fix actually works?
A. Add more shards to the ring
B. Give the shard more virtual nodes
C. Split the counter into 10 sub-counters with suffixes and sum them on read
D. Put a client-side read cache in front of it

*Answer:* C. Split the counter into 10 sub-counters with suffixes and sum them on read. A single key lives on one shard, so more shards or tokens cannot divide its traffic. A read cache does nothing for writes. Splitting into 10 sub-keys spreads about 5,000 writes per second to each (if they hash to different shards), and the price is that a read must fetch and add all 10.

**Quiz:** You replicate a read-hot key to 4 servers. What new cost did you take on?
A. Writes and invalidations must reach all 4 copies, or readers may see stale data
B. Reads must now contact all 4 servers and merge
C. The ring must be rebuilt
D. Nothing, replication is free for reads

*Answer:* A. Writes and invalidations must reach all 4 copies, or readers may see stale data. Replication spreads reads, since any copy can answer, but every update must be applied to every copy. Facebook's memcache notes that replicating within a pool requires delivering invalidations to all replicas. Fan-out on read is the cost of key splitting, not replication.

## Lesson 8: Finding hot keys: Space-Saving and Count-Min sketches

Lesson 7's toolbox only works if you know *which* keys are hot, and the hot set changes by the minute. The obvious method, a counter per key, needs memory for every key ever seen: millions of entries per server for a busy key-value store. What you actually need is the few heaviest keys and roughly how heavy they are, and two classic summaries give exactly that in fixed memory.

**Space-Saving** (Metwally, Agrawal and El Abbadi, 2005) keeps exactly $k$ counters, each tied to one key. For each request: if the key has a counter, add 1. If not and a counter is free, take it with count 1. Otherwise **evict the key with the smallest count**, give its counter to the new key and add 1, and record the inherited amount as the new key's possible **overestimation error**. The newcomer may have occurred anywhere from 1 to min + 1 times; the algorithm gives it the benefit of the doubt so that it never misses a frequent key.

**Animation: Space-Saving with k = 3 counters on 12 requests**
1. First four requests: a, a, b, c. Three counters are free, so the counts are exact: a 2, b 1, c 1, all with error 0.
2. a rises to 3. Then d arrives with no free counter. The minimum is 1 (b and c tie; we evict b). d takes b's counter at 1 + 1 = 2 and records error 1: it may have occurred only once.
3. a reaches 4. b returns but lost its counter, so it evicts the new minimum, c (1): b gets 2 with error 1. b's true count is 2, so this estimate happens to be exact.
4. e arrives. d and b tie at 2; we evict b. e starts at 3 with error 2, though it has occurred once. Space-Saving only ever overestimates.
5. a reaches 5, then f evicts d (2) and starts at 3 with error 2.
6. Final: a 6 with error 0 (exact); e and f 3 each, true count 1. The counters sum to 12, the stream length, so the minimum is at most 12 / 3 = 4. Any key seen more often than the minimum is guaranteed a counter.

$$
\text{count}_i - \text{err}_i \;\le\; f_i \;\le\; \text{count}_i \;\le\; f_i + \min, \qquad \min \le \frac{N}{k}
$$
*For a key holding a counter, with true frequency f: the count never falls below the truth and overshoots by at most the current minimum counter, which is at most N (stream length) over k. Count minus recorded error is a guaranteed lower bound.*

Two facts from the paper make this work. The counters always sum to the stream length $N$ (in this lesson $N$ counts requests, not replicas), so the smallest is at most $N/k$. And any key whose true frequency exceeds the current minimum must hold a counter. Together: $k$ counters catch every key with more than $N/k$ occurrences, whatever the number of distinct keys. To catch every key above 0.1% of traffic, 1,000 counters suffice. The paper's Stream-Summary structure groups counters with equal values into buckets so that lookups and increments take constant time.

**Count-Min sketch** (Graham Cormode and S. Muthukrishnan, 2004) answers a different question: an estimate of *any* key's count, not just a top list. It is a table of $d$ rows by $w$ columns of counters with one hash function per row. To add a key, increment one counter per row, at column $h_j(\text{key})$. To query, read those $d$ counters and take the **minimum**. Other keys that collide can only add to a counter, so every row overestimates and the minimum is the least wrong.

**Animation: Count-Min sketch, 3 rows by 8 columns, same 12 requests**
1. The 12 requests (a six times, b twice, c, d, e and f once) were each added to one cell per row, chosen by that row's hash (MD5 here, computed). Every row sums to 12.
2. Query a: its cells read 7, 6 and 6. Row 1 says 7 because d hashed into the same column. The minimum, 6, is a's true count.
3. Query g, never seen: its cells read 7, 2 and 0, so the minimum says 0. With heavier traffic every row can collide, and the minimum is then an overestimate, never an underestimate.

$$
w = \left\lceil \frac{e}{\varepsilon} \right\rceil,\qquad d = \left\lceil \ln \frac{1}{\delta} \right\rceil,\qquad a_i \le \hat a_i \le a_i + \varepsilon N \;\text{ with probability at least } 1-\delta
$$
*Width from the error epsilon, depth from the failure probability delta. For error at most 0.1% of all N requests with 99% confidence: w = 2,719 and d = 5, about 13,600 counters, whatever the number of keys.*

Space-Saving produces a ranked top-k list directly. Count-Min gives an estimate for any key and needs a small heap beside it to remember which keys looked heavy. Both err only upward, the safe direction for spotting hot keys. Count-Min is also linear: sketches with the same hash functions built on different servers can be added cell by cell into one sketch of the combined traffic. Reset either one per time window so it reports 'hot in the last 10 seconds', not 'hot since boot'.

Where to run the detector:

- **Client or proxy:** sees requests before they reach a shard and can serve a hot key from a local cache at once.
- **Server:** sees all traffic for its shard and can report hot keys to whatever replicates or splits them.

Acting on it means **promoting** a key (replicate it, cache it near clients, split it) when it crosses a threshold and **demoting** it when it cools. Use a lower threshold to demote than to promote, so a key hovering near the line does not flap.

How big must a front-end cache of hot keys be? Bin Fan, Hyeontaek Lim, David Andersen and Michael Kaminsky (SoCC 2011) proved that caching the $O(n \log n)$ most popular items, where $n$ is the number of back-end nodes, keeps back-end load balanced even against an adversary choosing the query pattern, independent of the total number of items. They validated it on an 85-node cluster. Such a cache is small enough to fit in a fast CPU's L3 cache.

> **warn:** Size k from the threshold you care about, not from how many hot keys you expect. In the lab (lesson 10), k = 64 counters on 200,000 requests put 2 wrong keys in its top 10 and overestimated some by up to 1,786, because the minimum counter could reach 200,000 / 64 = 3,125. k = 256 found the exact top 10.

> **tip:** Space-Saving and Count-Min find heavy keys. Quantile sketches such as DDSketch and t-digest answer a different question, such as the p99 latency; a separate course on observability covers them, and nothing here depends on it.

**Quiz:** Space-Saving with k = 100 counters has processed N = 50,000 requests. A key's counter reads 900 with recorded error 400. What do you know about its true count f?
A. f is exactly 900
B. f is at least 900
C. f is between 400 and 900
D. f is between 500 and 900

*Answer:* D. f is between 500 and 900. The counter never underestimates, so f is at most 900, and at most 400 of it was inherited from an evicted key, so f is at least 900 - 400 = 500. The minimum counter is at most 50,000 / 100 = 500, which is consistent with an inherited error of 400.

**Quiz:** A Count-Min sketch returns 1,200 for key x. What can you conclude?
A. x occurred at most 1,200 times; collisions may have inflated the estimate
B. x occurred exactly 1,200 times
C. x occurred at least 1,200 times
D. The estimate is unbiased, so the truth is equally likely to be above or below

*Answer:* A. x occurred at most 1,200 times; collisions may have inflated the estimate. Every counter holds x's count plus whatever colliding keys added, so each row, and therefore the minimum, is at least the true count. The guarantee bounds the excess: with probability at least 1 - delta it is at most epsilon times N.

## Lesson 9: Bounded loads and two choices: capping the load per server

Virtual nodes even out arcs, but load can still bunch up: when there are few requests per server, random placement alone leaves some servers with several times the average. Mirrokni, Thorup and Zadimoghaddam (Google Research and the University of Copenhagen, 2016) asked for a hard guarantee: no server ever above $c$ times the average, while still moving few items when servers or clients come and go.

Their scheme keeps the ring and adds a **capacity**. With $m$ items (requests, connections, clients) and $n$ servers, each server may hold at most

$$
\text{capacity} = \left\lceil c \cdot \frac{m}{n} \right\rceil, \qquad c = 1 + \varepsilon > 1
$$
*c is the balance factor you choose; epsilon is its slack above perfect balance (c = 1.25 means epsilon 0.25). HAProxy, an open-source load balancer, expresses it as hash-balance-factor in percent: 150 means no server above 1.5x average, and its docs call 125 to 200 reasonable.*

An item goes to its usual clockwise owner if that server is below capacity. If the server is full, the item is **forwarded** clockwise to the next server that has room, like linear probing in a hash table. Items that hash to a quiet part of the ring never notice; items in a crowded part spill over to the neighbours.

**Animation: Bounded loads: 8 requests, 4 servers, c = 1.25**
1. Same ring as before: C at 7, D at 12, B at 20, A at 21 (clockwise order C, D, B, A). Plain consistent hashing would send 6 of the 8 requests to C, because C owns 10 of the 24 slots.
2. Bounded loads with c = 1.25: capacity is ceil(1.25 x 8 / 4) = 3 per server. Requests q1 to q5 fit at their first choice.
3. q6 wants C, but C is full (3). Forward clockwise to the next server, D, which has room.
4. q7 also wants C: forwarded to D, which is now full too.
5. q8 wants C, skips full D and lands on B (two hops). Final loads C 3, D 3, B 2, A 0: the max fell from 6 to 3 while 3 of 8 requests left their first choice.
6. Push to c = 1.0 (the limit; the paper needs c above 1): capacity 2. Loads are perfectly even (2, 2, 2, 2), but q7 and q8 each probe 3 full servers before reaching A. Lower c buys balance with more forwarding.

The paper proves that the cap costs little movement. For $c \le 2$, the expected number of items moved when a server is added or removed is within a factor $O(1/\varepsilon^2)$ of the unavoidable minimum (the server's own items); for larger $c$ the overhead shrinks toward zero. With as many items as servers ($m = n$) and $c = 2$, every server holds at most 2 items, whereas plain consistent hashing would leave many servers with about $\log n / \log\log n$.

**Animation: Choosing c: 10 servers, 100 requests, average load 10**
1. Average of the busiest server's load over 2,000 random single-token rings (simulated). With no cap it carries 30 requests, 3x average. A cap holds it at or below ceil(10c).
2. Percentage of requests forwarded away from their first choice in the same simulation. Tight caps buy balance with more hops and less cache affinity: 30% move at c = 1.25, 3% at c = 3.

In practice: Google deployed the algorithm in Cloud Pub/Sub, its managed messaging service, and Andrew Rodland at Vimeo implemented it in HAProxy for video caching. Google's blog reports that this cut their cache bandwidth by a factor of almost 8. In HAProxy, `hash-type consistent` with `hash-balance-factor` applies the cap to concurrent requests per server, so a burst on one hot URL spills to neighbours instead of overloading one cache.

A classic load-aware rule predates bounded loads: the **power of two choices**. Hash each item with two functions to get two candidate servers and put it on the less loaded one. Throw $n$ items into $n$ servers at random and the fullest ends up with about $\ln n / \ln\ln n$ items, up to lower-order terms that still matter at practical sizes: at $n$ = 1,000 the formula gives 3.6 while the simulation below averages 5.5. With two choices, placed one after another, it drops to $\ln\ln n / \ln 2 + O(1)$, an exponential improvement shown by Azar, Broder, Karlin and Upfal and surveyed by Mitzenmacher, Richa and Sitaraman. A third choice only improves it by a further constant factor.

**Animation: Busiest of 1,000 servers: one choice, two choices, bounded loads**
1. 1,000 items on 1,000 servers, average 1 (mean of 200 simulated trials). One random choice: busiest holds 5.5. Two choices: 3.0. Bounded loads on a single-token ring: exactly its cap, 2.
2. 10,000 items, average 10 (50 trials). One choice: 21.7. Two choices: 12.0, average plus 2. Bounded loads: its cap, ceil(12.5) = 13.
3. Percent of items that did not land on their first candidate, 1,000 items: none for one choice, 23% for two choices (their second hash), 28% for bounded loads (forwarded along the ring).

Two choices is not a consistent hash by itself: where an item went depends on the loads at the moment it arrived, so a later lookup must check both candidates. That is fine for **stateless routing**, where any backend can serve a request and you only want short queues: sample two backends per request and send it to the one with fewer requests in flight. It is awkward for **caches and storage**, where a key should have one predictable home. Bounded loads keeps that home for most keys and moves only the overflow.

> **warn:** Bounded loads caps *load per server*, not *load per key*. If one key alone exceeds a server's capacity, forwarding spreads its requests across servers only when any server can answer for it, as with a cache that can fetch from the origin. A database shard that alone holds the data still needs the replication or splitting tools from lesson 7.

Putting it together for a real design:

- **Placement:** a ring with many virtual nodes; rendezvous for a ranked replica list over a modest number of servers; jump hash for numbered shards; a Maglev table for packet load balancers; ranges or fixed partitions in a directory when you need scans or explicit moves.
- **Replication:** a preference list of $N$ distinct physical nodes, then quorums as before.
- **Moving data:** snapshot, catch up, switch ownership in one step; throttle the copy and spread it over many senders.
- **Skew:** detect hot keys with Space-Saving or Count-Min and replicate, split or cache them; bounded loads or two choices for routing requests; leases or request coalescing for misses.

> **key:** The balance factor c is a dial between two goods: low c gives tight balance but forwards more requests away from their natural owner (more misses for caches); high c keeps affinity but tolerates more imbalance.

**Quiz:** A cache tier uses bounded loads with c = 1.25 across 8 servers and 400 concurrent requests. What is each server's capacity, and what happens to a request whose first-choice server is already at capacity?
A. 50; it is dropped
B. 63; it waits in a queue on that server
C. 63; it is forwarded clockwise to the next server with room
D. 50; it is forwarded clockwise to the next server with room

*Answer:* C. 63; it is forwarded clockwise to the next server with room. Average load is 400 / 8 = 50, and capacity is ceil(1.25 x 50) = ceil(62.5) = 63. A full server never queues extra work under this scheme: the request walks clockwise to the next server below capacity, exactly as in the q6 to q8 example.

**Quiz:** Your bounded-load cache tier shows a low hit rate and you find 35% of requests are forwarded. Which change most directly helps?
A. Lower c from 1.25 to 1.1
B. Raise c, say from 1.1 to 1.5 or 2
C. Remove virtual nodes
D. Switch to hash mod N

*Answer:* B. Raise c, say from 1.1 to 1.5 or 2. Forwarded requests land on servers that are not their natural owner, so they miss more often. Raising c lets servers hold more before spilling, which keeps more requests at their home cache; in the simulation forwarding fell from 39% at c = 1.1 to 12.5% at c = 2. The price is a higher allowed peak load per server.

**Quiz:** A proxy spreads stateless API calls over 50 identical backends and wants to avoid piling requests onto one slow backend. Which rule fits best?
A. A ring with bounded loads, c = 1.25, keyed by request id
B. Jump hash on the request id
C. Sample two backends per request and send it to the one with fewer requests in flight
D. Rendezvous hashing on the client IP

*Answer:* C. Sample two backends per request and send it to the one with fewer requests in flight. Stateless calls need no key affinity, so the predictable home that consistent hashing provides buys nothing. Two random choices using live load information keep queues short with almost no coordination. Hash-based rules ignore which backend is slow right now.

## Lesson 10: Lab: a ring under Zipf traffic, a hot-key detector and two fixes

Time to put the pieces together in about 80 lines of Python, with NumPy for the Zipf sampler. You will build the ring with virtual nodes from lesson 3, drive it with Zipf traffic like lesson 7's example, detect hot keys with Space-Saving from lesson 8, then compare replication with bounded loads from lesson 9. Every number below comes from running this code; the three parts run in sequence as one script.

```
import bisect, hashlib, itertools, math
import numpy as np

def h(s):
    return int(hashlib.md5(s.encode()).hexdigest()[:16], 16)

SERVERS = [f"s{i}" for i in range(10)]
TOKENS = sorted((h(f"{s}#{t}"), s) for s in SERVERS for t in range(100))
POS = [p for p, _ in TOKENS]
_walk = {}

def walk(k):          # distinct servers clockwise from the key: a preference list
    if k not in _walk:
        i, seen = bisect.bisect_left(POS, h(f"key:{k}")), []
        while len(seen) < len(SERVERS):
            s = TOKENS[i % len(TOKENS)][1]
            if s not in seen:
                seen.append(s)
            i += 1
        _walk[k] = seen
    return _walk[k]

rng = np.random.default_rng(42)
w = 1.0 / np.arange(1, 1_000_001)               # Zipf s = 1 over a million keys
stream = rng.choice(len(w), size=200_000, p=w / w.sum()).tolist()

def max_over_avg(route):
    load = dict.fromkeys(SERVERS, 0)
    for k in stream:
        load[route(k)] += 1
    return round(max(load.values()) / (len(stream) / len(SERVERS)), 3)

print("plain ring:", max_over_avg(lambda k: walk(k)[0]))
```
*Part 1: 10 servers with 100 tokens each, a preference list per key, and 200,000 requests drawn from Zipf (s = 1) over a million keys. Output: plain ring: 1.637*

The busiest server carries 1.64 times the average even with 100 tokens per server. The *keys* are spread almost evenly; the *requests* are not. Key 0 alone gets 13,736 of the 200,000 requests (6.9%, matching the 6.95% computed in lesson 7), and its home, s6, also holds a share of ordinary keys. Lesson 7 showed 1.83x with a different placement and exact rates; which server collects which top keys is luck of the hash.

```
def space_saving(stream, k):
    count, err = {}, {}
    for x in stream:
        if x in count:
            count[x] += 1
        elif len(count) < k:
            count[x], err[x] = 1, 0
        else:                                # evict the minimum, inherit its count
            victim = min(count, key=count.get)
            m = count.pop(victim)
            err.pop(victim)
            count[x], err[x] = m + 1, m
    return count, err

true = np.bincount(stream)
for k in (64, 256):
    count, err = space_saving(stream, k)
    top = sorted(count, key=count.get, reverse=True)[:10]
    print(f"k={k}: top 10 =", top)
    print("  overestimate:", [count[x] - int(true[x]) for x in top])
```
*Part 2: Space-Saving over the same stream. Output for k = 64: top 10 = [0, 1, 2, 3, 4, 7, 12, 5, 10, 9], overestimates [0, 0, 0, 0, 1, 1148, 1786, 472, 1565, 1439]. For k = 256: top 10 = [0, 1, ..., 9], every overestimate 0.*

With 64 counters the minimum can reach 200,000 / 64 = 3,125, which is more than the true count of key 4 (2,894 requests) and of every key after it. Keys that were evicted and re-entered carry inflated counts, so keys 12 and 10 push out true top-10 keys 6 and 8. With 256 counters the bound drops to 781, well under the 10th key's 1,415, and the top 10 is exact.

```
hot = set(top)                       # from the k = 256 detector
turn = itertools.count()

def replicate(copies):
    def route(k):
        if k in hot:                 # spread a hot key's reads over its replicas
            return walk(k)[next(turn) % copies]
        return walk(k)[0]
    return route

print("hot keys on 4 replicas:", max_over_avg(replicate(4)))
print("hot keys on all 10:", max_over_avg(replicate(10)))

def bounded(c):                      # treat the whole sample as one window
    cap = math.ceil(c * len(stream) / len(SERVERS))
    load, moved = dict.fromkeys(SERVERS, 0), 0
    for k in stream:
        for i, s in enumerate(walk(k)):
            if load[s] < cap:
                load[s] += 1
                moved += i > 0
                break
    avg = len(stream) / len(SERVERS)
    return round(max(load.values()) / avg, 3), round(moved / len(stream), 3)

for c in (1.1, 1.25, 1.5):
    print(f"bounded loads c={c}: (max/avg, share forwarded) =", bounded(c))
```
*Part 3: two mitigations. Output: hot keys on 4 replicas: 1.217; hot keys on all 10: 1.055; bounded loads c=1.1: (1.1, 0.097); c=1.25: (1.25, 0.052); c=1.5: (1.5, 0.014).*

**Animation: Lab: requests per server (thousands of 200,000)**
1. Plain ring with 100 tokens per server. Average 20k. s6 carries 32.7k (1.64x): it owns key 0, the hottest key, with 13,736 requests.
2. The detected top 10 keys spread over their 4-server preference lists. The peak falls to 24.3k (1.22x).
3. Top 10 keys spread over all 10 servers: the peak is 21.1k (1.06x).
4. No detector, bounded loads with c = 1.25: three servers sit exactly at the cap of 25.0k, and 5.2% of requests were forwarded along the ring.

What the numbers say:

- Replicating just 10 keys, 0.001% of the key space, onto 4 servers cut the peak from 1.64x to 1.22x; onto all 10 servers, to 1.06x.
- Bounded loads holds the peak exactly at its cap (1.10, 1.25, 1.50) while forwarding only 9.7%, 5.2% and 1.4% of requests, and it needs no detector. Simplified: the lab treats all 200,000 requests as one window, while real bounded loads counts requests in flight.
- Bounded loads only works where any server can answer for a key, such as a cache that can fetch from the origin. A shard holding the only copy needs the replicate-or-split route.

**Predict:** Make the traffic more skewed: Zipf s = 1.2 instead of 1. What happens to the plain ring, to 'top 10 on 4 replicas', and to bounded loads at c = 1.25?

*Answer:* We reran it. Key 0 now gets 19.0% of all requests. Plain ring: 2.70x. Top 10 on 4 replicas: 1.45x, because a quarter of 19% is still almost half a server's average load. Top 10 on all 10: 1.09x. Bounded loads still caps at 1.25x but now forwards 22.7% of requests instead of 5.2%. More skew also made detection easier: k = 64 found the exact top 10.

Exercises to try next:

1. Remove s3 and count how many keys change their first server, with 100 tokens per server and with 1.
2. Replace the ring with rendezvous or a Maglev table from lesson 4 and compare max/avg.
3. Run Space-Saving per window of 20,000 requests and swap the hot set halfway through the stream; how many windows does the detector need to notice?

**Quiz:** In the lab, replicating the top 10 keys to 4 servers left the peak at 1.22x, not 1.0x. What is the main reason?
A. The detector missed several hot keys
B. Space-Saving overestimated, so the wrong keys were replicated
C. Virtual nodes were turned off
D. Each hot key is spread over only 4 servers, and keys below rank 10 are still placed by the ring alone

*Answer:* D. Each hot key is spread over only 4 servers, and keys below rank 10 are still placed by the ring alone. With k = 256 the detected top 10 was exact. But key 0's 6.9% split four ways still adds about 1.7% of all traffic to each of its 4 servers, which is 17% of a server's average share, and the many keys ranked 11 and below still land unevenly. Spreading the top 10 over all 10 servers brought the peak to 1.06x.

## Sources

- [Karger et al.: Consistent Hashing and Random Trees (STOC 1997)](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf)
- [DeCandia et al.: Dynamo, Amazon's Highly Available Key-value Store (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Lamping and Veach: A Fast, Minimal Memory, Consistent Hash Algorithm](https://arxiv.org/abs/1406.2294)
- [Mirrokni, Thorup, Zadimoghaddam: Consistent Hashing with Bounded Loads](https://arxiv.org/abs/1608.01350)
- [Google Research blog: Consistent Hashing with Bounded Loads (2017)](https://research.google/blog/consistent-hashing-with-bounded-loads/)
- [Nishtala et al.: Scaling Memcache at Facebook (NSDI 2013)](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf)
- [Amazon DynamoDB docs: Using write sharding to distribute workloads evenly](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-sharding.html)
- [Amazon DynamoDB docs: Burst and adaptive capacity](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/burst-adaptive-capacity.html)
- [HAProxy configuration manual: hash-type and hash-balance-factor](https://docs.haproxy.org/2.8/configuration.html)
- [Thaler and Ravishankar: A Name-Based Mapping Scheme for Rendezvous (HRW), U. Michigan CSE-TR-316-96](https://www.eecs.umich.edu/techreports/cse/96/CSE-TR-316-96.pdf)
- [Eisenbud et al.: Maglev, A Fast and Reliable Software Network Load Balancer (NSDI 2016)](https://www.usenix.org/conference/nsdi16/technical-sessions/presentation/eisenbud)
- [Appleton and O'Reilly: Multi-probe consistent hashing (2015)](https://arxiv.org/abs/1505.00062)
- [Mitzenmacher, Richa, Sitaraman: The Power of Two Random Choices, A Survey of Techniques and Results](https://www.eecs.harvard.edu/~michaelm/postscripts/handbook2001.pdf)
- [Metwally, Agrawal, El Abbadi: Efficient Computation of Frequent and Top-k Elements in Data Streams (Space-Saving)](https://www.cs.ucsb.edu/sites/default/files/documents/2005-23.pdf)
- [Cormode and Muthukrishnan: An Improved Data Stream Summary, the Count-Min Sketch](https://dsf.berkeley.edu/cs286/papers/countmin-latin2004.pdf)
- [Fan, Lim, Andersen, Kaminsky: Small Cache, Big Effect (SoCC 2011)](https://www.pdl.cmu.edu/ftp/HECStorage/socc11_caching.pdf)
- [Chang et al.: Bigtable, A Distributed Storage System for Structured Data (OSDI 2006)](https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf)
- [CockroachDB docs: Load-based splitting](https://www.cockroachlabs.com/docs/stable/load-based-splitting)
- [CockroachDB docs: Distribution layer (ranges, meta ranges, splits and merges)](https://www.cockroachlabs.com/docs/stable/architecture/distribution-layer)
- [CockroachDB docs: Index sequential keys with hash-sharded indexes](https://www.cockroachlabs.com/docs/stable/hash-sharded-indexes)
- [Vitess docs: Sharding (keyspace IDs, key ranges, resharding)](https://vitess.io/docs/reference/features/sharding/)
- [Apache Cassandra docs: Dynamo architecture (virtual nodes, gossip)](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- [Apache Cassandra docs: Adding, replacing, moving and removing nodes](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/topo_changes.html)
- [Lakshman and Malik: Cassandra, A Decentralized Structured Storage System (LADIS 2009)](https://www.cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf)
- [Schindelhauer and Schomaker: Weighted Distributed Hash Tables (SPAA 2005)](https://doi.org/10.1145/1073970.1074008)
