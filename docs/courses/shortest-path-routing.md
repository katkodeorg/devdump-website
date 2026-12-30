# Shortest-path routing on road graphs

How map engines find the fastest route: road graphs, Dijkstra, A* and ALT, contraction hierarchies, distance tables, CRP partitions, map matching, turns and time dependence, with labs on a synthetic city.

Applied AI · Core · 13 lessons · about 190 minutes · https://devdump.katkode.com/courses/shortest-path-routing

## What you will learn

- Model a road network as a directed graph and store it as adjacency arrays with travel-time weights
- Trace Dijkstra, bidirectional search and A*, and justify each stopping rule
- Compute ALT landmark bounds and explain why they survive slowdowns but not speedups
- Build a contraction hierarchy, argue why upward queries are exact, and unpack shortcuts
- Compute many-to-many tables with buckets and explain hub labels and PHAST
- Explain CRP/MLD customization and choose between CH and MLD for traffic and turn costs
- Snap coordinates to edges and match a GPS trace with an HMM and Viterbi
- Route with time-dependent travel times under FIFO and explain Pareto sets versus blended costs

## Lesson 1: Turning a road map into a weighted directed graph

A routing engine answers questions like "what is the fastest way from here to there?" for any two points on a map, in milliseconds. To make that a computer problem, the road network becomes a **directed graph**: a set of **vertices** (junctions) and **arcs** (one-way road pieces between them). Each arc has a nonnegative **weight**, such as its length in meters or the time to drive it.

The **length of a path** is the sum of its arc weights, and the **point-to-point shortest path problem** asks for a path from a source $s$ to a target $t$ of minimum length, written $\mathrm{dist}(s,t)$.

Most open routing starts from **OpenStreetMap (OSM)**. Its data model has three elements:

- a **node** is a point with latitude and longitude;
- a **way** is an ordered list of 1 to 2,000 nodes forming a polyline, used for roads;
- a **relation** ties elements together, for example a turn restriction saying you cannot turn from one way into another.

Elements can carry **tags**, key=value pairs such as `highway=residential` or `oneway=yes`.

**Animation: From OpenStreetMap ways to graph edges**
1. Raw OSM: nodes are points with latitude and longitude; a way is an ordered list of nodes with tags. Way 1 is a two-way street, way 2 is tagged one-way from n6 to n3.
2. Simplify: n2 and n4 only shape the curve, so they are removed and their geometry is kept on the edge. Graph nodes remain only at junctions and dead ends.
3. Direct the edges: a two-way street becomes two reciprocal arcs, the one-way street a single arc. Each arc gets a weight such as length or travel time.

Tools such as [OSMnx](https://osmnx.readthedocs.io/en/stable/getting-started.html), a Python library, automate this. OSMnx returns a graph from NetworkX, a Python graph library, of type `MultiDiGraph`: a directed graph that may hold several parallel edges between the same two nodes, since two different streets can join the same pair of junctions. In it, a one-way street is a single directed edge from u to v, and a two-way street is two reciprocal edges. Its simplification step removes nodes that are not intersections or dead ends, and `add_edge_speeds` plus `add_edge_travel_times` turn lengths and speed limits (often imputed: where a road has no speed tag, OSMnx fills in the average speed of roads of the same type) into a `travel_time` weight in seconds.

> **tip:** Choose the weight to match the question. Minimizing `length` gives the shortest route in meters; minimizing `travel_time` gives the fastest. They often differ: a motorway detour can be longer but quicker.

Most lessons use one tiny graph: 9 junctions and 14 two-way roads, with weights in minutes. S is the start, T the target. Every number in the figures was computed by a script running the algorithms on exactly this graph. The lab lessons add a second, larger graph: a generated city of about 1,700 junctions, introduced in lesson 3.

**Animation: The toy road graph used throughout the course**
1. Nine junctions, fourteen two-way roads, weights in minutes. We route from S (west) to T (east). Grid cells are 1.25 km apart.
2. Fewest roads is not fastest: S, D, F, T (9 min), S, D, G, T (10 min) and S, C, F, T (14 min) all use 3 roads.
3. The fastest route is S, D, F, T at 9 minutes. Even this tiny graph has 22 simple S to T paths (paths that never repeat a junction), from 9 to 28 minutes. Enumerating them does not scale.

Two naive ideas fail. **Breadth-first search (BFS)** finds the path with the fewest roads, but here three different 3-road routes take 9, 10 and 14 minutes, so hop count says nothing about time. **Trying every path** is hopeless: 22 simple paths already exist in 9 junctions, and the count grows exponentially with the size of the network.

Real inputs are huge. The standard research benchmark, the road network of Western Europe, has 18.0 million vertices and 42.5 million directed arcs. It comes from commercial map data released by the company PTV for the 9th DIMACS (Center for Discrete Mathematics and Theoretical Computer Science) Implementation Challenge on shortest paths (2006), and papers have compared routing algorithms on it ever since. 42.5 divided by 18.0 is about 2.4 arcs per vertex, because a junction joins only a few roads: the graph is **sparse**.

> **key:** A road network is a large, sparse, directed graph with **nonnegative** weights. Every fast routing algorithm in this course depends on the weights never being negative.

**Quiz:** An OSM way is tagged `oneway=yes` and runs from node u to node v. How does it appear in a directed road graph such as an OSMnx MultiDiGraph?
A. As two arcs, u to v and v to u, with the second marked as forbidden
B. As an undirected edge with a flag that routing code checks
C. As a single arc from u to v
D. It is dropped, because one-way streets cannot be routed

*Answer:* C. As a single arc from u to v. Direction is encoded in the graph itself: a one-way street contributes only the arc u to v, while a two-way street contributes two reciprocal arcs. The search then simply never finds a way to travel v to u on that street.

**Quiz:** In the toy graph, a planner picks the route with the fewest roads and breaks ties arbitrarily. What can go wrong?
A. Nothing; fewest roads always means fastest when weights are minutes
B. It may return S, C, F, T (14 min) even though S, D, F, T takes 9 min
C. It cannot find any route, because BFS ignores weights entirely
D. It always returns the slowest 3-road route

*Answer:* B. It may return S, C, F, T (14 min) even though S, D, F, T takes 9 min. Three routes tie at 3 roads (9, 10 and 14 minutes). Hop count ignores weights, so any of them can come out. We need an algorithm that compares accumulated minutes, which is exactly what Dijkstra's algorithm does.

## Lesson 2: Dijkstra's algorithm: settle nodes in order of distance

Edsger Wybe Dijkstra published the classic solution in 1959 in a three-page note. The key fact: if R lies on a shortest path from P to Q, the part from P to R is itself a shortest path. So shortest paths can be built **in order of increasing length**, nearest node first, until the target is reached.

The note splits nodes into three sets, which it calls A, B and C. Our junctions are also named A, B and C, so we will call the sets **settled** (minimum distance known), **frontier** (reached from a settled node but not yet final) and **unreached** (the rest). Each step moves the frontier node with the smallest distance into the settled set and updates its neighbors.

In modern terms:

- every node v has a **tentative distance** $d(v)$, starting at 0 for s and infinity elsewhere (this number is also called v's **label**);
- a **priority queue** holds the frontier, keyed by $d(v)$;
- the loop pops the minimum node u and **settles** it (moves it to the settled set);
- it then **relaxes** each arc $(u,v)$: if going through u is shorter, lower $d(v)$ and remember u as v's parent.

$$
d(v) \leftarrow \min\bigl(d(v),\; d(u) + \ell(u,v)\bigr)
$$
*Relaxing the arc (u, v), where l(u, v) is its weight.*

**Predict:** Our target T is 9 minutes from S. Before T is settled, how many of the other 8 junctions will Dijkstra settle?

*Answer:* **All 8.** Dijkstra settles nodes strictly in order of distance, and every other junction is closer than 9 minutes (A is 3, B is 4, E is 8). So it settles A and B, which lie behind S, before it ever settles T. The search is a ball around S, not a beam toward T.

**Animation: Dijkstra's queue and labels, one pop per scene**
1. Start: S has tentative distance 0, every other node infinity. The queue holds only S.
2. Pop S (0) and settle it. Relax its four roads: A=3, B=4, D=2, C=7. Each becomes a queue entry.
3. Pop D (2), the smallest key. Relaxing D improves C from 7 to 6 (2+4) and reaches E=8, F=5, G=7.
4. Pop A (3). Its only other neighbor C already has 6, and 3+4=7 is worse, so nothing changes. A is settled although it lies behind S.
5. Pop B (4). Reaching E through B costs 4+5=9, worse than 8, so the queue is unchanged.
6. Pop F (5). Relaxing F reaches T for the first time: 5+4=9. T is in the queue but not settled yet.
7. Pop C (6). Every neighbor is already settled or has a better label.
8. Pop G (7). Going to T through G costs 7+3=10, worse than 9.
9. Pop E (8). Still not T: every node closer than 9 minutes must be settled first.
10. Pop T (9) and stop. All 9 nodes were settled to answer one query. Shortest route S, D, F, T in 9 minutes.

**Animation: The settled set grows in every direction**
1. Settle S. Its neighbors A, B, C, D get tentative labels (badges); they form the frontier (blue).
2. Settle D at 2 minutes. C improves to 6 and the frontier spreads east to E, F and G.
3. A and B are settled next (3 and 4 minutes) although they lead away from T. Dijkstra knows nothing about direction.
4. F, C, G and E follow in distance order. The settled set is a growing ball around S.
5. T is settled last at 9 minutes, and the route is read back through parent pointers: S, D, F, T.

**Why the popped label is final.** When u has the smallest key in the queue, any other route to u must leave the settled set through some frontier node x with $d(x) \ge d(u)$, and the remaining arcs can only add nonnegative weight. So nothing can beat $d(u)$. That is why the search may **stop as soon as it pops t**, and why one negative weight breaks it. Algorithms like this, where a label is fixed for good once its node is settled, are called **label-setting**.

```
import heapq

def dijkstra(adj, s, t):
    dist = {s: 0}
    parent = {s: None}
    settled = set()
    pq = [(0, s)]
    while pq:
        d, u = heapq.heappop(pq)
        if u in settled:
            continue            # stale entry (lazy deletion)
        settled.add(u)
        if u == t:
            break               # label of t is now final
        for v, w in adj[u].items():
            nd = d + w
            if nd < dist.get(v, float("inf")):
                dist[v] = nd    # relax the arc (u, v)
                parent[v] = u
                heapq.heappush(pq, (nd, v))
    return dist.get(t), parent, len(settled)
```
*Dijkstra with a binary heap. Python's heapq cannot lower a key that is already in the heap, so it pushes a new entry instead, and when an older, larger entry for an already settled node comes out, it is stale and skipped; on the toy graph it returns 9 and settles 9 nodes.*

Here $|V|$ is the number of vertices and $|A|$ the number of arcs (A for arcs, not junction A). Each arc is relaxed at most once, when its tail is settled, so there are at most $|A| + 1$ pushes and as many pops, and each costs O(log n) on a heap of n entries. The heap never holds more than $|A| + 1$ entries, and $\log |A| \le \log |V|^2 = 2 \log |V|$, so with a binary heap the running time is $O((|V| + |A|)\log |V|)$.

That is fast, but on Western Europe a random query still scans (settles) about 9.3 million vertices on average, roughly 2.2 seconds on the reference server of the Bast et al. survey: "Route Planning in Transportation Networks" (2015) by Hannah Bast and seven coauthors ("et al." means "and others"), which measured the main methods on the same benchmark and the same machine. A web map needs answers thousands of times faster.

> **warn:** Common misconception: Dijkstra "heads toward" the target. It does not look at the target at all until it pops it. It settles every node closer than t, in all directions, which on a road map is a disc around s whose radius is the trip length.

**Quiz:** A teammate stops Dijkstra as soon as T is first inserted into the queue, to save time. Using the toy run, why is this a bug in general?
A. It is not a bug; the first label any node receives is final
B. It only matters when the graph has negative weights
C. Insertion happens after settling, so the check never fires
D. Tentative labels can still drop after insertion, as C did (7 from S, then 6 via D)

*Answer:* D. Tentative labels can still drop after insertion, as C did (7 from S, then 6 via D). A label is only final when its node is popped as the queue minimum. C first got 7 directly from S and later improved to 6 through D. The same can happen to t, so the stop test must be on the pop, not the push.

**Quiz:** Suppose one arc had weight -5 (say, a modeled time bonus). What breaks?
A. Correctness: a settled node's label might later be beaten through the negative arc
B. Only performance: the answer stays correct but slower
C. Nothing, as long as there is no negative cycle
D. The priority queue cannot store negative keys

*Answer:* A. Correctness: a settled node's label might later be beaten through the negative arc. The finality argument assumes the rest of any path adds nonnegative length. A negative arc can make a path through a far node cheaper than an already settled label. Label-correcting methods, which may lower a label many times, handle negative weights at higher cost: Bellman-Ford makes up to one round fewer than there are vertices, relaxing every arc in each round, so its time grows with vertices times arcs.

## Lesson 3: Lab: Dijkstra on a synthetic city, adjacency arrays and buckets

Nine junctions are enough to trace by hand, but not to see how a search behaves on a map. A real lab would download a city with OSMnx; this course generates one instead, so every number can be rerun offline. The generator builds a 40 by 40 grid of junctions 100 m apart, moves each junction up to 15 m at random, and stretches each street 0 to 15% beyond the straight line, as curves do.

Every 8th row and column is a 50 km/h **arterial** (a main through street); the rest are 30 km/h residential streets, and 20% of those are one-way in a random direction. Two 100 km/h highways run on their own junctions, joined to the streets by ramps only every 8th block.

One-way streets can strand a junction: you may be able to drive in but never out. So the generator keeps only the largest **strongly connected component**, the set of junctions that can all reach each other. Here that is all of them: **1,679 vertices and 5,824 arcs**, about 3.5 arcs per vertex, sparse like a real road graph. It also records 68 random **turn restrictions** (a banned movement from one street into another at a junction), which lesson 10 uses. Arc weights are travel times in seconds.

```
def street(u, v, kmh, kind, oneway=False):
    m = math.dist(xy[u], xy[v]) * rng.uniform(1.0, 1.15)   # curvy streets
    sec = m / (kmh / 3.6)                                   # km/h to m/s
    if oneway:
        if rng.random() < 0.5: u, v = v, u
        arcs[(u, v)] = (sec, kind)
    else:
        arcs[(u, v)] = (sec, kind); arcs[(v, u)] = (sec, kind)

for r in range(n):
    for c in range(n):
        for dr, dc in ((0, 1), (1, 0)):
            r2, c2 = r + dr, c + dc
            if r2 >= n or c2 >= n: continue
            art = (dr == 0 and r % 8 == 4) or (dc == 0 and c % 8 == 4)
            if art: street(idx[r, c], idx[r2, c2], 50, "arterial")
            else:   street(idx[r, c], idx[r2, c2], 30, "residential",
                           oneway=rng.random() < 0.2)
```
*The street part of the generator (seed 1). The full script also adds the highway layer with ramps, keeps the strongly connected component and samples turn restrictions.*

**Adjacency arrays.** A dict of dicts is easy to write but costly. The survey's implementations store graphs as **adjacency arrays**, also called CSR (compressed sparse row): sort arcs by tail, keep their targets in one array `head` and weights in another, and give each vertex v an entry `offsets[v]`, so its arcs sit at positions `offsets[v]` up to `offsets[v+1]`. Measured on the synthetic city (Python's tracemalloc): the dict of dicts takes 462,856 bytes, 79.5 per arc; CSR with 4-byte targets and 8-byte weights takes 76,608 bytes, 13.2 per arc. A vertex's arcs are also contiguous, so scanning them reads consecutive memory, which caches handle well.

**Animation: Adjacency arrays for a 6-node graph**
1. Six nodes S, A, B, C, D, E (positions 0 to 5) and eight arcs. offsets has one entry per node plus a final one; head and weight have one entry per arc.
2. Arcs of A: offsets[1] = 2 and offsets[2] = 4, so A's arcs are positions 2 and 3: A to C (1) and A to D (4).
3. E has no outgoing arcs: offsets[5] = offsets[6] = 8, an empty range. Scanning any vertex is two array reads and a loop over a contiguous slice.

```
def dijkstra(g, s, t=None):
    o, h, w = g.o, g.h, g.w          # offsets, head, weight as lists
    dist = {s: 0.0}; done = set(); pq = [(0.0, s)]
    while pq:
        d, u = heapq.heappop(pq)
        if u in done: continue        # stale entry
        done.add(u)
        if u == t: break
        for i in range(o[u], o[u + 1]):
            v = h[i]; nd = d + w[i]
            if nd < dist.get(v, math.inf):
                dist[v] = nd; heapq.heappush(pq, (nd, v))
    return dist, len(done)
```
*Lesson 2's Dijkstra over adjacency arrays. On 50 random pairs its distances match networkx.dijkstra_path_length exactly (largest difference 0.0).*

**Which priority queue?** The survey lists the options. A binary heap gives $O((|V| + |A|)\log |V|)$; Fibonacci heaps improve the bound in theory; for real-valued weights, 4-heaps or 8-heaps (each node has 4 or 8 children, so the tree is shallower) tend to work best in practice. If all weights are integers from 0 to C, **bucket queues** (Dial's algorithm, 1969) apply: keep one list (bucket) per possible key. The survey notes that a multilevel bucket queue gives about a 20% improvement over a 4-heap for Dijkstra on Western Europe.

The simplest version needs only C + 1 buckets used in a cycle: a node with label d goes into bucket d mod (C + 1).

**Predict:** Why are C + 1 buckets enough, even though labels in this city grow to hundreds of seconds?

*Answer:* While the search settles nodes with label `cur`, every label still waiting is at least `cur` (labels are settled in order) and at most `cur` + C (it was set as a settled label plus one arc of weight at most C). That window holds C + 1 consecutive values, so taking them mod C + 1 never puts two different live labels in the same bucket.

**Animation: A cyclic bucket queue, C = 5**
1. Same 6-node graph, largest weight C = 5, so 6 buckets. S has label 0 and sits in bucket 0.
2. Settle S: B gets 1 (bucket 1), A gets 2 (bucket 2). No heap, just appends to lists.
3. Settle B (1): C gets 4 and E gets 6. Bucket 6 mod 6 = 0 is reused for E, because 0 is already finished.
4. Settle A (2): C improves to 3 and moves to bucket 3; its old copy in bucket 4 becomes stale. D gets 6, also bucket 0.
5. Settle C (3): D improves to 4. At bucket 4 the old C entry is skipped (label no longer 4), then D is settled at 4.
6. Bucket 5 is empty; the cursor wraps to bucket 0 for key 6: E is settled at 6 and the stale D copy skipped. Order: S, B, A, C, D, E.

```
def dijkstra_buckets(g, s, t, C):
    o, h, w = g.o, g.h, g.w
    dist = {s: 0}; done = set()
    buckets = [[] for _ in range(C + 1)]; buckets[0].append(s)
    cur = 0; pending = 1
    while pending:
        b = buckets[cur % (C + 1)]
        while b:
            u = b.pop(); pending -= 1
            if u in done or dist[u] != cur: continue   # stale
            done.add(u)
            if u == t: return cur, len(done)
            for i in range(o[u], o[u + 1]):
                v = h[i]; nd = cur + w[i]
                if nd < dist.get(v, 1 << 60):
                    dist[v] = nd; buckets[nd % (C + 1)].append(v); pending += 1
        cur += 1
    return dist.get(t), len(done)
```
*Integer weights only (here travel times rounded to whole seconds, at least 1). With C = 18 s in the city it returns the same 200 answers as the heap version.*

**Measured on 200 random pairs** (seeded; one run each, CPython 3.9, so read the times as rough): the heap Dijkstra settles a median of 818 of the 1,679 vertices (90th percentile 1,531) and takes a median of 0.50 ms (90th percentile 0.96 ms). The median trip is 3.5 minutes. On the integer graph the bucket queue took 0.41 ms against 0.54 ms for the heap, with identical answers.

Random pairs are mostly long trips, which is how papers benchmark. Real traffic is mostly local, so the script also draws 200 pairs at most 5 blocks apart: they settle a median of 54 vertices (90th percentile 130) in 0.032 ms.

**Animation: Synthetic city: vertices settled per Dijkstra query**
1. Random pairs: half the queries settle at least 818 of 1,679 vertices; the slowest 10% settle 1,531 or more. Most of the city is scanned.
2. Pairs at most 5 blocks apart settle a median of 54 and a 90th percentile of 130: the ball around s stops early when t is close.

> **warn:** These timings are single runs of pure Python, where interpreter overhead dominates, so compare settled counts first and treat milliseconds as rough. For measuring well (warm-up, repeats, percentiles, noise), see the microbenchmarking-pitfalls course.

**Quiz:** Your router stores travel times as whole seconds, at most 600 s per arc. A colleague proposes a cyclic bucket queue. How many buckets does it need, and why does it work?
A. One per vertex, because each vertex needs its own bucket
B. 601: every live label lies between the current key and the current key plus 600
C. Exactly 600, the largest weight
D. It cannot work, because labels grow beyond 600

*Answer:* B. 601: every live label lies between the current key and the current key plus 600. Labels waiting in the queue lie in the window from cur to cur + C, which has C + 1 values. Taking labels mod 601 maps that window onto 601 buckets with no collisions, even though the labels themselves keep growing.

**Quiz:** Benchmark A reports Dijkstra on 1,000 random pairs; your product mostly serves trips inside one neighborhood. What should you expect?
A. The same work per query, since Dijkstra ignores the target
B. More work, because local streets are slower
C. Random pairs need more work only because of the heap
D. Much less work per query: Dijkstra stops when it settles t, and nearby targets are settled early

*Answer:* D. Much less work per query: Dijkstra stops when it settles t, and nearby targets are settled early. Dijkstra settles nodes in distance order and stops at t, so its work grows with trip length. In the synthetic city, local pairs settle a median of 54 vertices against 818 for random pairs. Benchmarks on random pairs are dominated by long trips.

## Lesson 4: A*: steering the search with a lower bound

Hart, Nilsson and Raphael (1968) asked how knowledge about the problem can cut down the search while keeping the answer optimal. Their running example is exactly ours: the road distance between two cities can never be less than the straight-line (airline) distance between them.

$\mathbf{A}^{*}$ is Dijkstra with a different queue key. Each node n gets an estimate $f(n) = g(n) + h(n)$, where $g(n)$ is the best cost found so far from the start and $h(n)$ estimates the remaining cost to the goal. Such an estimate is called a **heuristic** (from the Greek for "to find"): a rule of thumb that guides the search toward the goal.

$$
f(n) = g(n) + h(n), \qquad h(n) \le h^{*}(n)\ \text{for all } n
$$
*h star of n is the true remaining cost from n to the goal. The paper proves (Theorem 1) that if h never overestimates it, A* is admissible: it always returns an optimal path.*

For travel times we need a lower bound in **minutes**, so we divide straight-line distance by the fastest possible speed. In the toy, grid cells are 1.25 km apart and no road is faster than 60 km/h, so each straight-line kilometer is at least one minute: $h(S) = 5.0$, $h(D) = 3.75$, $h(A) = 6.73$. Every road weight in the graph is at least its straight-line length in minutes, so $h$ never overestimates.

The paper also states a **consistency assumption**, $h(m) \le \ell(m,n) + h(n)$ for every arc, a triangle inequality. Straight-line distance satisfies it, and then $A^*$ never has to reopen a closed node: a closed node is one already settled, and reopening means putting it back in the queue because a cheaper path to it turned up later.

An equivalent view: $A^*$ is Dijkstra on reduced weights $\ell(u,v) - h(u) + h(v)$. Along any path from s to t the h terms cancel in pairs, so its reduced length is its real length minus $h(s)$ plus $h(t)$, and $h(t)$ is 0. Every path shifts by the same amount, and the shortest path stays the same. Consistency, rearranged, says exactly that each reduced weight is at least 0. For S to D: $2 - 5.0 + 3.75 = 0.75$.

**Animation: A* orders the queue by f = g + h**
1. Start: g(S)=0 and h(S)=5.0, so f(S)=5.0. The bottom row is the fixed heuristic: straight-line minutes to T.
2. Pop S. A, B, D, C enter with f = g + h. A has g=3 but f=9.7, because it lies 6.7 straight-line minutes from T.
3. Pop D (f 5.8). F gets f=6.8 and G gets 8.8, while C (10.5), E (12.5) and the westward nodes sink in the queue.
4. Pop F (f 6.8). T is reached with g=9, and h(T)=0, so f(T)=9.0.
5. Pop G (f 8.8). G is not on the best route, but its f is below 9, so the heuristic cannot rule it out yet.
6. Pop T (f 9.0) and stop. Only 5 nodes settled instead of 9. A, B, C and E stay in the queue unsettled.

**Predict:** G is not on the fastest route (S, D, F, T), yet A* settles it. Using the numbers in the last scenes, why?

*Answer:* A* must settle every node whose f is below the optimal cost. G has $g = 7$ and $h = 1.77$, so $f(G) \approx 8.8 < 9$. The straight line from G to T is short, but the road G to T takes 3 minutes, more than the bound promised. A tighter heuristic would skip G; a looser one would settle more.

**Animation: A* settles a narrow band toward T**
1. Same graph, same query. Badges now show f = g + h for nodes in the queue.
2. After S and D: the eastward nodes F and G have the smallest f. A, B, C and E are reached but sit far back in the queue.
3. Settled set at the end: S, D, F, G, T. The westward nodes A and B were never settled because their f exceeds 9.

> **warn:** In practice the straight-line bound is weak on real road networks with travel times: it must divide by the top motorway speed, so it badly underestimates slow city streets. The Bast et al. survey reports the gain is small or nonexistent on continental networks. **ALT** (lesson 5) gets much better bounds from precomputed distances to a few landmarks plus the triangle inequality.

**The same idea on the synthetic city.** Lesson 3's city has arcs from 30 to 100 km/h, so the straight-line bound divides by 100 km/h. On the 200 random pairs it settles a median of 418 vertices against Dijkstra's 818 and every route is optimal. Tempted to divide by a slower speed? At 50 km/h it settles 176, but 12 of the 200 routes come back suboptimal, up to 8.93% slower; at 30 km/h it settles 56 and 114 routes are suboptimal, up to 62.12% slower. This small, uniform city flatters the straight line; on a continent with motorways the survey finds little gain.

**Animation: Synthetic city: A* with straight-line bounds**
1. Admissible bound (divide by 100 km/h, the top speed): median 418 settled versus 818 for Dijkstra, and all 200 answers are optimal.
2. Inadmissible bounds settle fewer vertices but give wrong answers: 50 km/h is suboptimal on 12 of 200 pairs, 30 km/h on 114 of 200 (up to 62% slower).

> **key:** A* is Dijkstra with key g + h. Never overestimate (admissible) and you keep optimality; satisfy the triangle inequality (consistent) and each node is settled once. The closer h is to the true remaining cost, the fewer nodes settle.

**Quiz:** What does A* do if h(n) = 0 for every node?
A. It settles exactly the nodes plain Dijkstra settles, since f = g
B. It fails, because 0 is not a valid lower bound
C. It settles only the nodes on the shortest path
D. It becomes breadth-first search

*Answer:* A. It settles exactly the nodes plain Dijkstra settles, since f = g. Zero never overestimates, so it is admissible, but it gives no guidance: f equals g and the queue order is Dijkstra's. This trivial estimate also satisfies the consistency assumption.

**Quiz:** To speed things up, someone divides straight-line km by 30 km/h instead of the network's top speed of 60 km/h. What is the risk?
A. None; any distance-based estimate keeps A* optimal
B. A* will settle more nodes than before
C. The heuristic may now overestimate on fast roads, so A* can return a slower route than the optimum
D. The algorithm may loop forever

*Answer:* C. The heuristic may now overestimate on fast roads, so A* can return a slower route than the optimum. At 30 km/h each kilometer is estimated at 2 minutes, but a 60 km/h road covers it in 1. Overestimating breaks Theorem 1's condition, so optimality is no longer guaranteed. The survey notes such aggressive bounds speed things up only by giving up correctness.

## Lesson 5: ALT: landmarks and the triangle inequality, worked by hand

Lesson 4 ended with a weak bound: straight-line distance divided by the top speed. **ALT** ($A^*$, landmarks and the triangle inequality), by Andrew Goldberg and Chris Harrelson (2005), replaces geometry with real road distances. In a preprocessing step it picks a few **landmark** vertices and stores exact distances between each landmark and every vertex.

Roads are directed, so dist(L, v) and dist(v, L) can differ. Each landmark needs two tables: a Dijkstra from L for distances **from** L, and a Dijkstra from L over reversed arcs for distances **to** L. In the toy every road is two-way, so the two tables coincide.

$$
\pi_t(v) = \max_{L}\ \max\bigl(\mathrm{dist}(L,t) - \mathrm{dist}(L,v),\ \ \mathrm{dist}(v,L) - \mathrm{dist}(t,L)\bigr)
$$
*The ALT potential: the best lower bound on dist(v, t) over all landmarks L. Both terms are triangle inequalities, so the bound never overestimates.*

Why each term is a lower bound: going from L to t can always be done by going to v first, so $\mathrm{dist}(L,t) \le \mathrm{dist}(L,v) + \mathrm{dist}(v,t)$; rearranged, $\mathrm{dist}(v,t) \ge \mathrm{dist}(L,t) - \mathrm{dist}(L,v)$. Likewise $\mathrm{dist}(v,L) \le \mathrm{dist}(v,t) + \mathrm{dist}(t,L)$ gives the second term. Each term is a **feasible potential**: a potential is the function h used to reduce arc weights in lesson 4, and feasible means every reduced weight is at least 0, and the paper's Lemma 2.1 shows that the maximum of feasible potentials is feasible. So $A^*$ with this h stays optimal.

**Worked on the toy.** Take landmarks A and B, the two west corners, both behind S for a trip east. Dijkstra from A gives S 3, C 4, D 5, F 7, B 7, G 10, E 11, T 11. From B: S 4, E 5, D 6, A 7, G 8, F 9, C 10, T 11.

For D, landmark A gives 11 - 5 = 6 and landmark B gives 11 - 6 = 5, so h(D) = 6, against a true distance of 7 and a straight-line 3.75. For G, landmark B gives 11 - 8 = 3, exactly the true distance.

**Animation: Straight-line versus landmark bounds to T**
1. Top: straight-line h from lesson 4. Bottom: the true remaining time. The straight line is far below the truth, especially behind S.
2. Landmark A alone: h = dist(A,T) - dist(A,v). Good where the route runs away from A (S 8, F 4) but useless at E (0) and G (1).
3. Add landmark B and take the maximum: E rises to 6 and G to 3. Now every bound beats the straight line, and E, F and G are exact.
4. Compare G: straight line 1.8, ALT 3, true 3. With f(G) = 7 + 3 = 10 above the optimum 9, A* can now skip G.

**Predict:** Lesson 4's A* with the straight-line bound settled 5 nodes (S, D, F, G, T). How many does it settle with the ALT bound from landmarks A and B?

*Answer:* **4: S, D, F and T.** The keys are f(S) = 0 + 8, f(D) = 2 + 6 = 8, f(F) = 5 + 4 = 9 and f(T) = 9. G gets f = 7 + 3 = 10, above the optimum, so it is never settled. A, B, C and E have keys 13 to 15. A tighter admissible bound settles no more nodes, and here one fewer.

**Animation: A* with the ALT bound on the toy**
1. Keys f = g + h with landmarks A and B. S and D have f = 8, below the optimum 9, so both are settled.
2. F (f 9) and then T (f 9) are settled and the search stops. G waits at f 10; A, B, C and E wait at 13 to 15.

> **warn:** One badly placed landmark can be worse than the straight line, while taking the maximum over more landmarks never hurts. Landmark A alone gives bounds of 0 and 1 at E and G, and $A^*$ with it settles 7 nodes, more than the straight line's 5. The paper's Theorem 4.1: if one feasible potential is at least another at every vertex (with the same tie-breaking), $A^*$ with it scans a subset of the vertices.

**Choosing landmarks.** Goldberg and Harrelson compare random choice; **farthest** selection (pick a vertex far from a start vertex, then repeatedly add the vertex farthest from the landmarks chosen so far); and **planar** selection (split the map into pie slices around the center and take the farthest vertex in each), plus optimized versions that swap landmarks to raise bounds on sampled pairs. For road maps a landmark lying behind the destination tends to give good bounds, and the survey reports that well-spaced landmarks near the boundary work best.

Memory is two distances per vertex per landmark. The paper used 16 landmarks and, per query, an **active** subset of a few (for example 4) with the highest bounds on dist(s, t), to make each bound cheaper to evaluate.

**Traffic.** The survey points out that ALT is resilient to arc costs that **increase**: the old tables still give lower bounds, so queries stay correct, only slower. On the toy, raise D to F from 3 to 10 minutes: the best route becomes S, D, G, T (10 min), and $A^*$ with the old bounds settles 4 nodes (S, D, G, T) while Dijkstra settles all 9. A **decrease** breaks it: set D to G to 1 minute and the true S to T time drops to 6, but the old h(S) is still 8, an overestimate, so optimality is no longer guaranteed.

**Going bidirectional.** Lesson 6 covers this in full; in short, bidirectional Dijkstra searches forward from s and backward from t, keeps $\mu$, the best s to t length seen where they touch, and stops once the two queue minimums add up to at least $\mu$, answering $\mu$. Running $A^*$ from both ends with independent potentials breaks that stop, even answering $\mu$: the two searches then use different reduced weights. Goldberg and Harrelson describe two fixes. The symmetric approach keeps the best potentials but needs a different stopping test. The consistent approach requires the forward and reverse potentials to sum to a constant, for example by averaging (due to Ikeda et al.). Valhalla, an open-source routing engine, uses a bidirectional $A^*$ for routes that are not time-dependent.

$$
p_f(v) = \frac{\pi_t(v) - \pi_s(v)}{2}, \qquad p_b(v) = -p_f(v)
$$
*The average potentials. pi_t bounds the distance to t, pi_s the distance from s. Both p_f and p_b are feasible, and they sum to 0, so the two searches agree on reduced weights.*

```
def farthest_landmarks(k):
    d, _ = dijkstra(g, 0); cur = max(d, key=d.get)
    L, dmin = [], None
    for _ in range(k):
        L.append(cur)
        f, _ = dijkstra(g, cur); b, _ = dijkstra(gb, cur)   # from / to L
        dd = [min(f[v], b[v]) for v in range(n)]
        dmin = dd if dmin is None else [min(x, y) for x, y in zip(dmin, dd)]
        cur = max(range(n), key=dmin.__getitem__)
    return L

L = farthest_landmarks(8)
FROM = [dijkstra(g, l)[0] for l in L]    # dist(L, v)
TO = [dijkstra(gb, l)[0] for l in L]     # dist(v, L), reversed graph

def alt(t):
    return lambda v: max(max(FROM[i][t] - FROM[i][v], TO[i][v] - TO[i][t])
                         for i in range(len(L)))

d, settled = astar(g, s, t, alt(t))
```
*ALT on the synthetic city: farthest selection, two tables per landmark, then lesson 4's A* with the landmark potential.*

**Lab results** on the same 200 pairs (all answers optimal): 1 landmark settles a median of 288 vertices, 2 settle 154, 4 settle 78 and 8 settle 59 (90th percentile 162), against 418 for the straight line and 818 for Dijkstra. At the source, the 8-landmark bound is a median of 0.89 of the true distance; the straight line reaches 0.33. Preprocessing took 0.04 s (one run) for 26,864 stored distances. An active subset of 2 of the 8 settles 87.

Traffic test: make every arterial 3 times slower and keep the old tables. All 200 answers stay correct (median 148 settled). Make the highways twice as fast instead, a decrease, and 31 of 200 answers come back wrong.

**Animation: Synthetic city: settled vertices, straight line versus landmarks**
1. Baselines: Dijkstra settles a median of 818 vertices, A* with the straight-line bound 418.
2. One landmark already beats the straight line (288). Each doubling helps: 154, 78, then 59 with 8 landmarks, 14 times fewer than Dijkstra.

> **key:** ALT turns a few precomputed shortest-path trees into a strong admissible bound through the triangle inequality. It needs no coordinates, works on directed graphs with two tables per landmark, and stays correct when traffic only makes arcs slower.

**Quiz:** A live-traffic feed reports two changes: an accident triples travel time on one arterial, and a new bypass opens that is faster than any old route. Which keeps ALT queries correct without recomputing the landmark tables?
A. Both, since landmark distances never change
B. Neither, since any change invalidates the tables
C. The accident: slower arcs keep old distances as lower bounds, but a faster bypass can make them overestimate
D. The bypass: faster arcs only tighten the bounds

*Answer:* C. The accident: slower arcs keep old distances as lower bounds, but a faster bypass can make them overestimate. Old distances are lower bounds on new distances only if no path got shorter. Increases keep the bound admissible (queries stay correct, maybe slower). A new faster route can make dist(L,t) - dist(L,v) larger than the new dist(v,t), which breaks optimality.

**Quiz:** A teammate runs $A^*$ forward with pi_t and $A^*$ backward with pi_s, both feasible, and stops as soon as some vertex is settled by both. Why can this return a suboptimal route?
A. The two searches use different reduced weights, so meeting proves nothing unless the potentials are made consistent or the stopping test changes
B. Landmark bounds are not admissible in the backward direction
C. A* cannot run on reversed arcs
D. It is always correct, as with plain bidirectional Dijkstra

*Answer:* A. The two searches use different reduced weights, so meeting proves nothing unless the potentials are made consistent or the stopping test changes. Each search is Dijkstra on its own reduced weights. If pi_t + pi_s is not constant those weights differ, and the meeting vertex need not lie on a shortest path. Averaging, p_f = (pi_t - pi_s)/2, makes them consistent; the symmetric approach keeps the potentials but uses a stronger stopping test.

**Quiz:** You may place one landmark for a query from S in the far west to T in the far east. Which position gives the strongest bounds along the route?
A. Next to S, in the middle of the route
B. Behind S (farther west) or beyond T (farther east), roughly in line with the trip
C. Exactly halfway between S and T
D. Anywhere: all landmarks give the same bound

*Answer:* B. Behind S (farther west) or beyond T (farther east), roughly in line with the trip. The bound dist(L,t) - dist(L,v) is tight when the shortest path from L to t passes through v, which happens when L lies behind the source along the direction of travel; the second term is tight when L lies beyond the target. A landmark off to the side gives weak bounds, as landmark A did for E.

## Lesson 6: Bidirectional search and contraction hierarchies

**Bidirectional Dijkstra** runs two searches at once: forward from s, and backward from t over reversed arcs. Each node v can get two labels: $d_f(v)$ from the forward search and $d_b(v)$ from the backward search. When v has both, their sum is the length of a real s to t route through v. The smallest such sum seen so far is called $\mu$, a Greek letter; it is updated whenever a node that already has the other side's label gets a new label.

On road networks it visits roughly half as many vertices, because if r is the trip length, two discs of radius r/2 cover $2 \cdot \pi (r/2)^2 = \pi r^2 / 2$, half the area of one disc of radius r.

**When to stop.** Let $\mathrm{top}_f$ and $\mathrm{top}_b$ be the two queue minimums. Stop once $\mathrm{top}_f + \mathrm{top}_b \ge \mu$ and answer $\mu$. Why that is safe: take any s to t path P shorter than $\mu$. At each node v of P, the part of P before v plus the part after v add up to len(P), which is below $\mathrm{top}_f + \mathrm{top}_b$, so the part before v is shorter than $\mathrm{top}_f$ or the part after v is shorter than $\mathrm{top}_b$. Every node closer than $\mathrm{top}_f$ to s is already forward-settled, and likewise backward.

Walk along P from s: let v be the first node whose prefix is at least $\mathrm{top}_f$, and u the node before it. Then u is forward-settled and v backward-settled; settling u relaxed (u, v), so v holds both labels with a sum of at most len(P), and $\mu \le$ len(P), a contradiction.

Goldberg and Harrelson stop once a node is settled by both searches and answer $\mu$ (their Theorem 3.2). That is the same safe rule: at that moment $\mathrm{top}_f + \mathrm{top}_b \ge \mu$ already holds. The wrong rule answers the meeting node's own sum.

**Animation: Where the searches meet is not where the route is**
1. Four nodes: s to t via x costs 6, via y costs 5. Forward settles s: x gets f3, y gets f1.
2. Backward settles t: x gets b3 and y gets b4. y now has both labels, so mu = 1 + 4 = 5, the true distance.
3. Forward settles y (1). Queue minimums: x at 3 forward, x at 3 backward. 3 + 3 = 6 is at least mu = 5, so stop and answer 5.
4. The bug is the answer, not the stop: backward settles x (3), then forward settles x (3), the first node settled by both. Returning x's own sum gives 6. Returning mu at this moment gives 5, which is correct.

**Animation: Bidirectional Dijkstra meets in the middle**
1. Forward search settles S (green); backward search settles T (purple) on reversed arcs. Badges: f = forward label, b = backward label.
2. Forward settles D. F now has both labels, 5 forward and 4 backward, so a 9-minute route through F exists: best so far = 9.
3. Backward settles G (3). Its route through D would cost 2 + 8 = 10, no better than 9.
4. Forward settles A (3), backward settles F (4). Now the two queue minimums are 4 (B) and 6 (E): 4 + 6 = 10 is at least 9, so stop. 6 nodes settled, answer 9.

On lesson 3's synthetic city, bidirectional Dijkstra settles a median of 396 vertices over both searches, against 818 for one search, and matches Dijkstra on all 200 pairs. Stopping at the first node settled by both sides and returning that node's sum was wrong on 15 of the 200 pairs, by up to 6.6 seconds. Stopping at the same moment and answering $\mu$ was right on all 200.

Halving is not enough. **Contraction Hierarchies (CH)**, by Geisberger, Sanders, Schultes and Delling (Workshop on Experimental Algorithms, 2008), use **preprocessing**: work done once per map so that every later query is fast.

Fix an order of nodes by "importance". A node's **rank** is its position in that order: the first node contracted has rank 1, the most important the highest rank. **Contract** them from least to most important: remove node v, and for each pair of its remaining neighbors u, w, add a **shortcut** arc (u, w) of weight $\ell(u,v) + \ell(v,w)$, but only if the path through v is the only shortest path from u to w.

$$
\text{add shortcut } (u,w) \iff \mathrm{dist}_{G \setminus v}(u,w) > \ell(u,v) + \ell(v,w)
$$
*Add the shortcut exactly when the shortest u to w distance in the graph with v removed is longer than the path through v. A path from u to w that avoids v and is no longer than the path through v is a witness; finding one means no shortcut is needed.*

The check is a small Dijkstra search called a **witness search**. Real implementations limit it and may add a few unnecessary shortcuts, which is safe. The order matters a lot. Geisberger's diploma thesis, on which the paper builds, orders nodes with a priority queue whose main term is the **edge difference**: shortcuts added minus arcs removed when contracting v. The goal is a graph with as few arcs as possible. All of this depends on the arc weights; routing papers call one complete set of arc weights, such as travel times or lengths, a **metric**.

**Animation: Contracting F and G adds three shortcuts**
1. Node order chosen for this toy (least important first): F, G, A, B, C, E, S, T, D. We contract F first.
2. Contract F: for each pair of its neighbors, is the path through F the only shortest one? C to D via F costs 3 + 3 = 6, but the direct road C-D costs 4. That is a witness: no shortcut.
3. C to T via F costs 7 and the best path avoiding F costs 12; D to T via F costs 7 versus 8 avoiding F. No witness, so add shortcuts C-T (7) and D-T (7).
4. Contract G. D to T via G costs 8, but the new shortcut D-T (7) is a witness. E to T via G costs 6 versus 13 without G: add shortcut E-T (6).
5. The remaining contractions (A, B, C, E, S, T, then D) all find witnesses, so the hierarchy has exactly 3 shortcuts. D, ranked last, is the most important node.

> **key:** Contraction removes nodes from least to most important and adds a shortcut only when no witness path exists. The result is the original graph plus shortcuts, with every distance preserved, and a rank for every node. Lesson 7 shows how queries use the ranks.

**Quiz:** While contracting v, the path u, v, w costs 8, and a witness search finds a path from u to w avoiding v that also costs 8. What should the preprocessing do?
A. Add the shortcut, because ties must be preserved
B. Add the shortcut with weight 7 to prefer it
C. Abort the contraction of v
D. Skip the shortcut; an equally short path survives without v

*Answer:* D. Skip the shortcut; an equally short path survives without v. A shortcut is only needed when the path through v is the unique shortest path. An equally short witness keeps dist(u, w) correct in the remaining graph. In the toy, contracting G found a witness for D to T that is even shorter (the shortcut of weight 7 beats 8), so no shortcut was added there either.

**Quiz:** After contraction, an important motorway is closed and its weight becomes very large. What happens to a plain CH built for the old weights?
A. Queries remain correct, since shortcuts are recomputed during each query
B. Shortcuts that include the motorway now carry stale weights, so the contraction (at least the weights) must be redone
C. Only the node order must change; shortcut weights update themselves
D. Nothing changes, because CH queries ignore original arc weights

*Answer:* B. Shortcuts that include the motorway now carry stale weights, so the contraction (at least the weights) must be redone. Shortcut weights are sums of original arc weights fixed at preprocessing time. The survey notes CH can keep its node order and rerun contraction for a new metric, but some recomputation is unavoidable. Handling frequent weight changes cheaply is what customizable methods target (lesson 9).

**Quiz:** In bidirectional Dijkstra, a node v is the first to be settled by both searches. What does that tell you?
A. You may stop now, but the answer is mu, the best sum seen so far; v itself need not be on a shortest path
B. The shortest path goes through v
C. d_f(v) + d_b(v) is a lower bound on dist(s, t)
D. The search must restart from v

*Answer:* A. You may stop now, but the answer is mu, the best sum seen so far; v itself need not be on a shortest path. In the 4-node example x is the first node settled by both sides, with sum 6, while mu already holds 5 from y. Stopping there and answering mu is correct for plain bidirectional Dijkstra (Goldberg and Harrelson, Theorem 3.2); answering x's own sum is the bug. Option C is backwards: a sum of two labels is the length of a real route, so it is an upper bound. CH queries are different (lesson 7).

## Lesson 7: Why the CH query is correct, stall-on-demand, and unpacking

**The query.** Run a bidirectional Dijkstra on the original graph plus shortcuts, but the forward search only follows arcs **to higher-ranked** nodes and the backward search only arcs **from higher-ranked** nodes. Each search therefore only climbs. The candidate answer is the minimum $d_f(v) + d_b(v)$ over nodes reached by both. This lesson shows why that minimum is exactly $\mathrm{dist}(s,t)$, how to stop, and how to turn shortcuts back into roads.

**Animation: The CH query only climbs to higher ranks**
1. Query S to T on the graph plus shortcuts. From S the only arc to a higher rank goes to D (rank 9). From T the only one is the shortcut T-D (7).
2. Forward settles S and labels D = 2. Backward settles T and labels D = 7. D now has both labels: best so far 2 + 7 = 9.
3. Each side then settles D, which has no higher neighbor, so both queues empty and the search ends: 4 settle operations on 3 distinct nodes.
4. Unpack: the shortcut D-T (7) was created when F was contracted, so it stands for D, F, T (3 + 4). The final route is S, D, F, T in 9 minutes.

**Why climbing is enough, on the toy.** The shortest S to T route is S, D, F, T, with ranks 7, 9, 1, 8. Neither upward search can follow it: going from D (9) down to F (1) is not allowed forward, and from T (8) down to F is not allowed backward. F is a **valley**, a node ranked below both of its neighbours on the path.

But F was contracted first, while D and T were still in the graph, and no witness existed, so the shortcut D to T of weight 3 + 4 = 7 was added. Replace D, F, T by that shortcut and the route becomes S, D, T with ranks 7, 9, 8: up, then down. The forward search reaches the peak D with label 2 and the backward search reaches D with label 7, both exact.

**Animation: Removing a valley turns the route into up then down**
1. The original route drawn by rank (higher is up). D to F goes down and F to T goes up again: F is a valley, so neither upward search can use it.
2. When F was contracted, D and T were both still present and no witness existed, so the shortcut D to T (7) was added. Same length as D, F, T.
3. Route S, D, T climbs from S (7) to D (9), then descends to T (8). Forward climbs S to D; backward climbs T to D. They meet at the peak with exact labels.

**The general argument** (Geisberger's thesis, Theorem 2). Take any shortest s to t path. If it has a valley, take the lowest-ranked valley u with neighbours x and y on the path. When u was contracted, x and y outranked it, so both arcs (x, u) and (u, y) were still present. The witness search then found either a path from x to y through higher nodes that is no longer, or it added a shortcut (x, y) of the same weight. Either replacement keeps the path shortest and removes u, and every node it adds outranks u.

Repeat: valleys only get higher, and there are finitely many nodes, so the process ends with a shortest path that rises to one peak and falls. The forward upward search finds the rising half and the backward one the falling half, so both reach the peak with exact labels.

> **warn:** A CH query must not stop the first time the two searches meet, not even if it answers $\mu$. That stop is safe for plain bidirectional Dijkstra, but upward searches skip every node below them, so the meeting node with the best sum may be found later. Each side stops only when its own queue minimum is at least $\mu$, the best sum found so far.

Each side may stop once its own queue minimum is at least $\mu$, the best sum found, because its labels only grow from there. Lesson 6's meeting tests do not carry over. On the synthetic city, stopping at the first node settled by both upward searches was wrong on **113 of 200** pairs when it returned that node's sum, and still wrong on **35 of 200** when it returned $\mu$. Plain bidirectional Dijkstra with the same stop was wrong on 15 of 200 with the node's sum and never with $\mu$ (Goldberg and Harrelson, Theorem 3.2).

The reason: lesson 6's proof needs every node closer to s than $\mathrm{top}_f$ to be forward-settled. An upward search never settles the nodes below it, so the two searches often meet low in the hierarchy, far below the peak of the best route.

**Stall-on-demand.** Upward searches skip downward arcs, so they can settle a node through a detour. On the toy, the upward search from F settles F (0), C (3), D (3) and T (4), then reaches S at 10 through the upward arc C to S. Yet D, settled at 3 and ranked above S, has a downward arc to S of weight 2: S is really 5 away, so the label 10 is not exact. **Stalling** S means not relaxing its arcs, since anything built on a wrong label cannot be part of a shortest path; a stalled node is unstalled if a better label arrives.

The thesis reports query times up to almost 3 times faster with stall-on-demand. In the synthetic city it cut the median settled count from 74 to 62.

**Unpacking.** The query returns a path that may contain shortcuts. Each CH shortcut stands for exactly two arcs, so store its **middle node** with it. Unpacking replaces a shortcut (u, w) with middle m by the arcs (u, m) and (m, w), recursively, since either may itself be a shortcut. Each step adds one arc to the path, so unpacking takes time linear in the length of the final route (thesis Section 3.5.1). On the toy, D to T has middle F, so it unpacks to D, F, T.

**Animation: Unpacking a nested shortcut**
1. Chain u, a, b, w with roads of 2, 3 and 4. Contracting a added u to b (5, middle a); contracting b then added u to w (9, middle b). Unpack u to w.
2. (u, w) is a shortcut with middle b. Recurse on the left half (u, b).
3. (u, b) is itself a shortcut, middle a. Its halves (u, a) and (a, b) are roads, so it returns [u, a, b].
4. Back at (u, w): right half (b, w) is a road. Join [u, a, b] without its last node to [b, w]: the full route u, a, b, w of 2 + 3 + 4 = 9.

**Ordering nodes in practice.** The thesis builds the order on the fly with a priority queue: each node's priority is a weighted sum of terms, the node with the smallest priority is contracted next, and contraction is simulated to compute the terms. The most important term is the **edge difference** (shortcuts added minus arcs removed). Others include the number of already contracted neighbours, which spreads contractions evenly (in a dead-end valley of k nodes it keeps the settled count logarithmic in k), the number of original roads the new shortcuts represent, and the size of the witness searches.

Contracting a node changes its neighbours' priorities. **Lazy updates** recompute the top node's priority just before contracting it and push it back if it is no longer the smallest. Witness searches are usually cut off by a settled-node or hop limit; a cut-off search may add a shortcut that a full search would avoid, which is safe.

```
def build_ch(n, arcs):
    ...  # out[u][v], inn[v][u]: remaining graph; up_out: all arcs
    def prio(v):   # edge difference + contracted neighbours
        return (len(shortcuts_for(out, inn, v)) - len(out[v])
                - len(inn[v]) + contracted_nb[v])
    pq = [(prio(v), v) for v in range(n)]; heapq.heapify(pq)
    r = 0
    while pq:
        p, v = heapq.heappop(pq)
        if rank[v] is not None: continue
        new = prio(v)
        if pq and new > pq[0][0]:          # lazy update
            heapq.heappush(pq, (new, v)); continue
        for u, w, wt in shortcuts_for(out, inn, v):
            if wt < out[u].get(w, math.inf):
                out[u][w] = wt; inn[w][u] = wt
                up_out[u][w] = wt; mid[(u, w)] = v
        for u in list(inn[v]): del out[u][v]; contracted_nb[u] += 1
        for w in list(out[v]): del inn[w][v]; contracted_nb[w] += 1
        out[v].clear(); inn[v].clear()
        rank[v] = r; r += 1
```
*The contraction loop from the lab (directed graph). shortcuts_for(v) runs a witness search from each in-neighbour of v, limited by distance and by 500 settled nodes, and returns the shortcuts v would need.*

**Lab: CH from scratch on the synthetic city** (one run, pure Python). Building the hierarchy took 0.58 s with 2,472 lazy updates and added 7,139 shortcuts to the 5,824 arcs. All 200 queries match Dijkstra. They settle a median of 74 vertices (90th percentile 120), or 62 (90th percentile 92) with stall-on-demand, against 818 for Dijkstra. Unpacked routes have a median of 26.5 original arcs for 6 CH arcs.

The order matters: a random order added 24,337 shortcuts, took 2.34 s and needed 162 settled vertices per query. Witness limits matter too: with at most 5 settled nodes per witness search the build added 35,467 shortcuts (110 settled per query); 50, 500 and 5,000 gave about 7,150 shortcuts and 62 to 66 settled.

**Animation: Nodes settled for the S to T query**
1. Plain Dijkstra settles all 9 nodes because T is the farthest node from S.
2. Bidirectional Dijkstra settles 6 (3 per side). A* settles 5: the heuristic pushed A, B, C and E out.
3. The CH query does 4 settles on 3 distinct nodes, after paying for preprocessing once. On a continent the gap is far larger (lesson 10).

**Animation: Synthetic city: median settled vertices per query**
1. Without preprocessing: Dijkstra 818 settled, bidirectional Dijkstra 396.
2. CH with a random node order: 162. With witness searches capped at 5 settled nodes: 110. Bad preprocessing still gives correct but slower queries.
3. Edge-difference order with lazy updates: 74, and 62 with stall-on-demand, 13 times fewer than Dijkstra. All 200 answers are exact in every CH variant.

> **key:** CH trades a one-time preprocessing pass (contract nodes, add shortcuts) for tiny queries: two upward searches that meet at the most important node of the route, then shortcuts are unpacked back into original roads.

**Quiz:** In the CH query, which node is guaranteed to be reached by both upward searches with exact labels?
A. The first node settled by both searches
B. The node with the lowest rank on the route
C. The source s, from both sides
D. The highest-ranked node of a suitable shortest path, its peak

*Answer:* D. The highest-ranked node of a suitable shortest path, its peak. After valleys are replaced by shortcuts or witnesses, some shortest path rises to a single peak and falls. The forward search climbs the rising part and the backward search the falling part, so both label the peak exactly. The first meeting node is often lower and not on the route.

**Quiz:** A witness search is cut off after 5 settled nodes and so misses a witness that exists. What happens?
A. The CH becomes incorrect for some queries
B. The contraction loops forever
C. An unnecessary shortcut is added: queries stay correct, the graph gets bigger and queries may slow down
D. The node is skipped and never contracted

*Answer:* C. An unnecessary shortcut is added: queries stay correct, the graph gets bigger and queries may slow down. A shortcut always has the length of a real path, so adding one never breaks distances. Missing witnesses only adds arcs: in the lab, a cap of 5 produced 35,467 shortcuts instead of about 7,150 and raised the median settled count from 62 to 110, with all answers still exact.

**Quiz:** Why does stall-on-demand never change the answer?
A. It only stalls nodes whose current label is provably not their distance, and no shortest path continues from a wrong label
B. It only stalls nodes with rank 1
C. It restarts the search whenever it stalls
D. It does change answers, but only by tiny amounts

*Answer:* A. It only stalls nodes whose current label is provably not their distance, and no shortest path continues from a wrong label. A node is stalled when a higher-ranked settled neighbour reaches it more cheaply through a downward arc, so its label is not exact. Extending a non-exact label cannot produce the shortest route, which is the argument in the thesis. A node gets unstalled if the search later reaches it with a better label.

## Lesson 8: Distance tables, one-to-all sweeps and hub labels

Logistics, ride matching and delivery planning rarely ask for one route. They ask for a **distance table**: the travel time from every source in a set S to every target in a set T. OSRM (Open Source Routing Machine, the open-source engine of lesson 10) has a table service that computes exactly this: the durations of the fastest routes between all pairs, in seconds; when it returns distances, they are the lengths of those fastest routes, not the shortest distances.

The naive way runs |S| x |T| point-to-point queries. The survey (Section 2.7.2) describes a bucket method on a hierarchy such as CH that costs about |S| + |T| queries in practice.

**The bucket method.** First run a backward upward search from each target t. At every vertex u it scans, store the pair (t, $d_t(u)$) in a **bucket** attached to u. Then run a forward upward search from each source s. At every scanned vertex v, read v's bucket: each entry (t, $d_t(v)$) gives a candidate $d_s(v) + d_t(v)$ for the cell (s, t), and the table keeps the minimum. It is the CH query of lesson 7 with the backward halves computed once and shared by all sources.

**Animation: Buckets for sources S, A and targets T, G on the toy**
1. Backward upward search from T (toy CH of lessons 6 and 7): it scans T (0) and D (7). Each scanned vertex records the pair in its bucket.
2. Backward upward search from G: G (0), E (3), T (3), D (5). D's bucket now holds T7 and G5.
3. Forward upward search from S scans S (0), D (2). At D: S to T is 2 + 7 = 9, S to G is 2 + 5 = 7. Row S done.
4. From A: A, S, C, D (5), T (11). At D: T 12, G 10. At T: T 11 + 0 = 11 wins, G 11 + 3 = 14 loses. Row A: T 11, G 10.

**Animation: The resulting 2 x 2 table (minutes)**
1. After the forward search from S: S to T 9 and S to G 7. Row A is still unknown.
2. After A: 11 and 10, both equal to Dijkstra's answers. 4 upward searches and 6 bucket entries read, instead of 4 queries of 2 searches each.

On the synthetic city, a 20 x 20 table with buckets took 3.8 ms against 35.3 ms for 400 separate CH queries (one run), with identical entries; the forward searches read 12,370 bucket entries and the upward searches from these 20 sources scanned about 70 vertices each on average. The survey notes that the same bucket idea works with hub labels, and with CRP only boundary vertices need buckets.

**One-to-all: PHAST.** Isochrones (everywhere reachable in 10 minutes) and some precomputations need distances from s to every vertex. Dijkstra does that in essentially linear time but has poor locality. **PHAST** (from the paper title "PHAST: Hardware-Accelerated Shortest Path Trees", survey Section 2.7.2) runs a forward upward search from s, then one linear sweep over all vertices from the highest rank down, setting $d(v) = \min(d(v),\ d(u) + \ell(u,v))$ over downward arcs (u, v) into v.

It is correct because every shortest path is up then down (lesson 7): the down part only visits lower ranks, which the sweep processes after their predecessors. The sweep order is the same for every source, which is what lets engineered versions exploit parallelism and locality; the survey reports more than an order of magnitude over Dijkstra even sequentially.

```
def phast(s):
    d = [math.inf] * n
    for v, x in upward_search(fwd, s): d[v] = x   # phase 1
    for v in order:              # phase 2: highest rank first
        best = d[v]
        for u, w in bwd[v].items():   # arc u to v, u ranked above v
            if d[u] + w < best: best = d[u] + w
        d[v] = best
    return d
```
*PHAST in the lab: on the synthetic city all 16,790 distances from 10 sources match Dijkstra. Pure Python, one run: 0.46 ms per full tree versus 1.14 ms for Dijkstra.*

**Hub labels.** Push the idea to the limit: store, for every vertex v, a **forward label** $L_f(v)$ of hubs with exact distances from v, and a **backward label** $L_b(v)$ with exact distances to v. The **cover property** requires that for every pair s, t some hub on a shortest s to t path appears in both $L_f(s)$ and $L_b(t)$. Then $\mathrm{dist}(s,t) = \min_h (d(s,h) + d(h,t))$ over common hubs, and if labels are sorted by hub id the query is a single merge of two arrays, as in mergesort.

The survey describes a good construction for roads (Abraham et al.): take v's label to be its CH upward search space with suboptimal entries removed. The cover property follows from lesson 7: the peak of an up-down shortest path is in both search spaces with exact labels.

**Animation: Hub labels built from the toy CH**
1. Labels of S and T are their upward search spaces: S reaches D (2), T reaches D (7). The common hub D gives 2 + 7 = 9, the true distance.
2. A to T: common hubs D (5 + 7 = 12) and T (11 + 0 = 11). The minimum, 11, is the true distance, found by merging two short sorted lists.
3. F's upward search also reaches S at 10, through C. The true F to S distance is 5 (F, D, S), so that entry is pruned: L(F) keeps 4 of its 5 entries.

**Why so fast and so big.** A query touches only two short arrays, so the survey measures Hub Labels on Western Europe at 0.56 microseconds, roughly the time of five main-memory accesses, but with 18.8 GiB (gibibytes, 2 to the 30 bytes each) of labels. In the toy, labels average 3.2 entries for 9 vertices. In the synthetic city, an upward search space averages 61 vertices over all 1,679 sources and pruning leaves 26 hubs per forward label and 26 per backward label: 87,360 entries in total, 15 times the 5,824 arcs. A query took a median of 0.0032 ms (one run), and all 200 matched Dijkstra. Compression (HLC in the survey) cuts space by an order of magnitude at higher query time.

**Animation: Synthetic city: stored entries per technique**
1. The graph itself: 5,824 arcs. CH adds 7,139 shortcuts, about doubling it.
2. Hub labels need 87,360 entries, 15 times the graph, in exchange for queries that are a merge of two short lists.

> **key:** Batched and labeled queries reuse the CH structure. Buckets share backward searches across sources (about |S| + |T| searches), PHAST sweeps the hierarchy once for one-to-all, and hub labels precompute the search spaces so a query is a merge of two lists.

**Quiz:** In the bucket method for a 1,000 x 1,000 table, what is stored, and when?
A. A full distance array per source, computed before any target is processed
B. During 1,000 backward upward searches, each scanned vertex stores (target, distance); 1,000 forward upward searches then read the buckets
C. Every shortcut stores the whole table
D. Nothing is stored; it runs 1,000,000 bidirectional queries

*Answer:* B. During 1,000 backward upward searches, each scanned vertex stores (target, distance); 1,000 forward upward searches then read the buckets. Backward halves are computed once per target and parked in buckets at scanned vertices. Each forward search reads the buckets it meets. That is 2,000 upward searches instead of 1,000,000 point queries of two searches each.

**Quiz:** Why does a hub label query take about the time of a few memory accesses, while hub labels need far more memory than CH?
A. Each vertex stores dozens or hundreds of hubs with distances, but a query only merges the two sorted labels of s and t
B. Hub labels store all pairs of distances
C. Queries run Dijkstra on a small graph of hubs
D. Labels are recomputed at query time from the CH

*Answer:* A. Each vertex stores dozens or hundreds of hubs with distances, but a query only merges the two sorted labels of s and t. Labels are precomputed search spaces: in the synthetic city 26 forward plus 26 backward entries per vertex, 87,360 in all against 5,824 arcs. A query reads two short contiguous arrays and finds the best common hub, which is why the survey's numbers are 0.56 microseconds and 18.8 GiB.

**Quiz:** You request an OSRM table with annotations for durations and distances. What do the distance entries mean?
A. The straight-line distance between each pair
B. The shortest possible driving distance between each pair
C. The length of the fastest route between each pair
D. The number of road segments on the route

*Answer:* C. The length of the fastest route between each pair. The OSRM API docs say the table service computes the durations of the fastest routes, and that its distances are the distances of those fastest routes, not the shortest distances. A shorter but slower route would not appear.

## Lesson 9: Partitions and customization: CRP and OSRM's MLD on the toy

A CH bakes the weights into its shortcuts, so new traffic weights mean redoing the contraction (lesson 6). **Customizable Route Planning (CRP)**, by Daniel Delling, Andrew Goldberg, Thomas Pajor and Renato Werneck, splits the work in three. A slow **metric-independent** phase partitions the map and fixes the overlay's shape. A fast **customization** phase takes one set of weights (one metric) and computes the overlay's arc costs. The **query** then uses the overlay.

The vocabulary. A **partition** splits the vertices into **cells**. A **cut arc** joins two different cells. A **boundary vertex** is an endpoint of a cut arc. The **overlay graph** keeps only boundary vertices, the cut arcs, and inside every cell a **clique**: one arc between each pair of the cell's boundary vertices, weighted with the shortest distance between them using only roads inside that cell.

**Animation: Three cells on the toy graph**
1. Partition: west cell S, A, B (blue), middle cell C, D, E, F, G (orange), east cell T (purple).
2. Cut arcs join different cells: A-C, S-C, S-D, B-E on the west side and F-T, G-T on the east side. Their endpoints are the boundary vertices.
3. On a toy this small every vertex touches a cut arc, so every vertex is a boundary vertex. Real cells have thousands of interior vertices that the overlay hides.

**Animation: Clique of the middle cell (minutes, roads inside the cell only)**
1. Customization runs Dijkstra from each of C, D, E, F, G using only middle-cell roads. C to G is 9 (C, D, G) and E to F is 9 (E, D, F): shortcuts, not roads.
2. Slow D-F to 30 minutes, a partial closure. Only this cell is recomputed: D to F becomes 7 (D, C, F), E to F 13 and F to G 12. The other cells and the partition do not change.

**The query.** For s to t, run Dijkstra on a graph made of the original roads inside the cells of s and t, plus the overlay everywhere else (clique arcs and cut arcs). Any route leaves s's cell through a cut arc, crosses other cells between boundary vertices, and enters t's cell, and the cliques already hold the best way across each cell, so the answer is exact. The survey describes CRP queries as bidirectional searches in the overlay graph.

On the toy, S to T comes out as 9 (S, D, then the clique arc D to F of 3, then F to T) with 9 settled vertices, no better than Dijkstra, because every vertex is a boundary vertex. On Western Europe, CRP scans 2,766 vertices per random query (survey Table 1).

**Predict:** After closing D-F (weight 30), what must be recomputed before the next query, and what is the new S to T time?

*Answer:* Only the **middle cell's clique**: 6 of its 20 entries change (D to F, E to F, F to G and their reverses). The partition, the cut arcs and the other two cells stay as they were. The next query returns 10 (S, D, G, T), the same as Dijkstra on the changed graph. That locality is why customization is fast: work is per cell, and cells are independent.

**Customization speed.** Processing a cell needs only one Dijkstra per boundary vertex inside the cell; cells are processed bottom-up and in parallel. The survey reports that a new metric is applied in roughly 370 ms on a 12-core server (using a faster variant with Bellman-Ford and contraction), about one second without that variant, and 36 ms on GPUs. CRP query times stay near 1.7 ms with or without turn costs (lesson 10), and the survey stresses that the partition does not depend on the cost function at all.

**Many levels.** One level of cells still leaves a big overlay. CRP and OSRM use a hierarchy: cells are grouped into bigger cells, each level with its own cliques, and a query uses fine cells near s and t and coarse cells in between. OSRM's **Multi-Level Dijkstra (MLD)** is this design. `osrm-partition` builds the cell hierarchy, by default with maximum cell sizes of 128, 4,096, 65,536 and 2,097,152 nodes, and `osrm-customize` computes the metric. The tools docs say to rerun customization to apply speed and turn-penalty updates without repartitioning, from CSV files with `nodeA,nodeB,speed` or `from_node,via_node,to_node,penalty` rows.

```
def customize_cell(c, out):
    B = [v for v in boundary if cell[v] == c]
    M = {}
    for x in B:                       # Dijkstra inside the cell
        dist = {x: 0.0}; pq = [(0.0, x)]
        while pq:
            d, u = heapq.heappop(pq)
            if d > dist[u]: continue
            for v, w in out[u].items():
                if cell[v] == c and d + w < dist.get(v, math.inf):
                    dist[v] = d + w; heapq.heappush(pq, (d + w, v))
        M[x] = {y: dist[y] for y in B if y in dist and y != x}
    return M                          # clique arcs of cell c

# query: original arcs inside the cells of s and t,
# clique arcs elsewhere, cut arcs between cells
```
*The customization step from the lab: one Dijkstra per boundary vertex, restricted to the cell. The query function then searches original arcs only inside the cells of s and t.*

**Lab: one level on the synthetic city.** A 4 x 4 grid of cells (about 1 km square each) has 440 cut arcs and 456 boundary vertices out of 1,679. Customizing all 16 cells took 24.4 ms and produced 13,217 clique arcs (one run, pure Python). Queries match Dijkstra on all 200 pairs and settle a median of 339 vertices against 818, a modest gain because one level of 100-vertex cells is shallow.

Then an incident: every road inside one cell becomes 5 times slower. Re-customizing that single cell took 2.28 ms (one run), all 200 answers matched Dijkstra on the changed graph, and 68 of the 200 distances changed.

**Animation: Synthetic city: settled vertices and update cost**
1. Median settled per query: Dijkstra 818, one-level overlay 339. More levels, as in MLD, would shrink the middle of the search further.

**The CH answer to changing weights.** Customizable Contraction Hierarchies (Dibbelt, Strasser and Wagner) also split the work: compute a metric-independent contraction order with nested dissection (recursively cutting the graph by small separators), then run a fast customization that fills in shortcut weights. The survey notes the same trick works for plain CH: keep the order and rerun only the contraction when weights change.

> **key:** CRP and MLD put the expensive, weight-free work into a partition and spend a fast, cell-local customization on each new metric. That is why they suit live traffic and turn costs. On a fixed metric CH queries are faster without turns (0.11 ms against CRP's 1.65 ms) or on an arc-based turn graph (0.20 ms), but with compact turn tables CH takes 2.27 ms and CRP 1.67 ms (survey Table 2).

**Quiz:** Which part of CRP must be redone when every speed in the city changes because of a new traffic snapshot?
A. The partition into cells
B. The cut arcs between cells
C. The list of boundary vertices
D. Only the clique arc costs (customization)

*Answer:* D. Only the clique arc costs (customization). Partition, cut arcs and boundary vertices depend only on the road topology, which is why that phase is called metric-independent. Customization recomputes the clique distances for the new weights, cell by cell, which is the fast phase OSRM runs with osrm-customize.

**Quiz:** Two partitions give cells of the same size, but one cuts twice as many roads. Why is it worse?
A. More cut arcs mean more boundary vertices, and a cell's clique grows with the square of its boundary count, so customization and queries both get slower
B. It is not worse; only cell size matters
C. Cut arcs are ignored by queries
D. It forces every vertex to be a boundary vertex

*Answer:* A. More cut arcs mean more boundary vertices, and a cell's clique grows with the square of its boundary count, so customization and queries both get slower. A cell with b boundary vertices has a clique of about b squared arcs, and customization runs a Dijkstra from each of them. The toy shows the extreme: every vertex is a boundary vertex and the overlay saves nothing. Partitioners aim for balanced cells with few cut arcs.

## Lesson 10: Real engines: turn costs, live traffic and time-dependent travel

The Bast et al. survey (2015) compares speedup techniques on the Western Europe benchmark, with random source and target pairs on one core. Plain Dijkstra averages 2.2 s per query, bidirectional Dijkstra 1.2 s. CH needs 5 minutes of preprocessing and 0.4 GiB (a gibibyte is 2 to the 30 bytes, about 1.07 billion) and then answers in 0.11 ms. The extremes show the trade space: Hub Labels (lesson 8) answer in 0.56 microseconds but need 18.8 GiB.

**Animation: Western Europe: vertices scanned per query (log10)**
1. Values are log10 of the average vertices scanned per random query on 18.0M vertices (Bast et al. survey, Table 1). Dijkstra: 9,326,696 (6.97).
2. Bidirectional search roughly halves the work: 4,914,804 (6.69). Still about 1.2 s per query on the survey's reference server.
3. With preprocessing: CRP (lesson 9) scans 2,766 vertices (1.65 ms) and CH scans 280 (0.11 ms). Each step down on this scale is a factor of 10.

Those numbers use a **simplified model** that ignores turns. Real directions need **turn costs** (a left turn across traffic takes time) and **turn restrictions** (no left turn here, often an OSM relation). The survey describes two encodings:

- **arc-based** (edge-based): road segments become vertices and allowed turns become arcs, so the search remembers how it arrived;
- **compact**: keep intersections as vertices and attach turn tables to them.

The **Open Source Routing Machine (OSRM)**, a widely used open-source routing engine, does this in its extractor step: it builds an edge-expanded graph, its name for the arc-based model. The rules come from a **profile** written in Lua, a small scripting language: the profile's `process_turn` function assigns a weight to every possible turn from its angle and road types.

**Predict:** In the toy, add a 4-minute penalty to the left turn S then D then F. Does the route still go through F?

*Answer:* No. S, D, F, T now costs 2 + 4 + 3 + 4 = 13 minutes, so the best route becomes S, D, G, T at 10 minutes. A node-based Dijkstra cannot see this: the cost of leaving D depends on which road you entered D from. The edge-based search tracks 28 directed road segments (14 two-way roads, each driven in two directions) instead of 9 junctions.

**Animation: A turn penalty changes the route**
1. Without turn costs the best route is S, D, F, T (9 minutes). Driving east into D, turning toward F (north) is a left turn.
2. Give the movement S then D then F a 4-minute penalty (waiting to cross oncoming traffic). That route now costs 13.
3. The best route becomes S, D, G, T (10 minutes). The search must now remember which road it arrived on, so it runs over the 28 directed road segments instead of the 9 junctions.

Turns hurt CH. In the survey's Table 2 (U-turns cost 100 s), CH on the compact turn model scans 1,998 vertices and takes 2.27 ms versus 280 and 0.11 ms without turns; on the arc-based model it scans 404 and takes 0.20 ms, but needs 3.14 GiB instead of 0.60 without turns (Table 2 counts path-unpacking data, hence 0.60 rather than Table 1's 0.4). OSRM's extractor builds the edge-expanded graph, so its CH is the arc-based row. CRP (lesson 9), measured only with compact turns, stays near 1.7 ms with or without turns, and applies a new metric in about 0.37 s on 12 cores.

**Lab: turn costs on the synthetic city.** Make every arc of lesson 3's city a vertex, and every allowed movement from one arc into the next an arc, weighted with the next street's time plus a turn cost: 15 s for a left turn, 5 s for a right turn, U-turns banned, and the 68 recorded turn restrictions removed. The edge-based graph has 5,824 vertices and 15,151 arcs, against 1,679 and 5,824.

Over the 200 random pairs, the node-based route breaks a turn restriction or the U-turn ban on 6, and on 106 the edge-based optimum differs from the node-based route priced with its turns. Turns add a median of 30 s per trip, and the search settles a median of 2,277 states instead of 818.

```
def turn_cost(u, v, w):          # entering v from u, leaving to w
    if w == u: return None          # no U-turns
    if (u, v, w) in banned: return None
    a = math.atan2(y[v] - y[u], x[v] - x[u])
    b = math.atan2(y[w] - y[v], x[w] - x[v])
    ang = math.degrees((b - a + math.pi) % (2 * math.pi) - math.pi)
    if ang > 45: return 15.0        # left: wait for a gap
    if ang < -45: return 5.0        # right: slow down
    return 0.0

arcs = list(W); aid = {a: i for i, a in enumerate(arcs)}
EA = {}                             # edge-based graph
for (u, v) in arcs:
    for w in out_nb[v]:
        c = turn_cost(u, v, w)
        if c is not None:
            EA[(aid[(u, v)], aid[(v, w)])] = W[(v, w)] + c
```
*Building the edge-based graph in the lab: a turn is legal unless it is a U-turn or a recorded restriction; the angle between the two segments decides left or right.*

**Animation: Synthetic city: node-based versus edge-based search**
1. The edge-based graph has one vertex per directed street segment: 5,824 instead of 1,679, and 15,151 turn arcs instead of 5,824 street arcs.
2. Dijkstra on it settles a median of 2,277 states per query against 818. That blow-up is why turn models matter for CH (see Table 2 above).

[OSRM](https://github.com/Project-OSRM/osrm-backend) ships both families. **CH**: `osrm-contract` builds the hierarchy. **Multi-Level Dijkstra (MLD)**: `osrm-partition` builds the cell hierarchy of lesson 9 and `osrm-customize` applies speed and turn-penalty files without re-partitioning. The README recommends MLD by default and keeps CH for special cases such as very large distance matrices (travel times between every pair in a large set of origins and destinations).

```
# CH pipeline: one preprocessing step, rerun it to change weights
osrm-extract -p profiles/car.lua map.osm.pbf
osrm-contract map.osrm
osrm-routed --algorithm ch map.osrm

# MLD pipeline (recommended default): partition once,
# then re-customize whenever speeds change
osrm-extract -p profiles/car.lua map.osm.pbf
osrm-partition map.osrm
osrm-customize map.osrm --segment-speed-file speeds.csv
osrm-routed --algorithm mld map.osrm
```
*The two OSRM pipelines, after the OSRM docs. Both start from an OSM extract and a Lua profile; file names here are placeholders.*

**Time-dependent routing**, where a road's travel time depends on when you enter it, has its own lesson (lesson 12): rush-hour functions, the FIFO property, and why shortcuts must then store whole functions.

> **warn:** No technique wins on every axis. Look at query time, preprocessing time, memory, how quickly new traffic weights can be applied, and whether turns and other metrics are supported. A static fastest-route server and a live-traffic service often choose differently.

> **key:** Production routing = a graph from OSM (directed, with turn costs) + a preprocessing technique. CH gives faster queries than CRP or MLD on a fixed metric when turns are ignored or the graph is edge-expanded, as OSRM's is; partition-based MLD or CRP accepts new weights in seconds without redoing the expensive phase.

**Quiz:** Your service ingests new traffic speeds every few minutes and must route with them right away. Which OSRM setup fits the docs' guidance?
A. MLD: partition once, rerun osrm-customize with the new speed file
B. CH, rerunning osrm-contract every few minutes
C. Plain Dijkstra with no preprocessing
D. CH with osrm-customize

*Answer:* A. MLD: partition once, rerun osrm-customize with the new speed file. osrm-customize applies speed and turn-penalty files to a partitioned MLD graph and can be rerun without re-partitioning. CH's contraction would have to be redone, and osrm-customize is not part of the CH pipeline. Plain Dijkstra is far too slow at continental scale.

**Quiz:** Why does an edge-based (arc-based) graph make turn costs routable with an unchanged Dijkstra?
A. It deletes all intersections, so turns no longer exist
B. It stores turn costs in the heuristic
C. It merges parallel roads into one vertex
D. Its vertices are road segments, so a turn is an ordinary weighted arc between two segments

*Answer:* D. Its vertices are road segments, so a turn is an ordinary weighted arc between two segments. Once a state is the road you are on, the cost of turning from it onto the next road is just an arc weight, and plain Dijkstra applies. The price is a larger graph: 28 directed segments instead of 9 junctions in the toy.

## Lesson 11: From coordinates to graph positions: snapping and map matching

A user sends a latitude and longitude, not a vertex. **Snapping** finds where that point lies on the road graph: look up the nearest road segments with a spatial index (R-trees and k-nearest-neighbour search are taught in the geospatial-indexing course), project the point onto the segment, and split that segment's arc into two partial arcs at the projected point.

$$
f = \mathrm{clamp}\Bigl(\frac{(P - u)\cdot(v - u)}{\lVert v - u \rVert^2},\ 0,\ 1\Bigr), \qquad w_{u\,x} = f\,w, \quad w_{x\,v} = (1 - f)\,w
$$
*Project point P onto segment u to v (in projected meters), giving fraction f along it; the arc of weight w splits into f w and (1 - f) w.*

**Animation: Snapping a GPS point to a segment**
1. A 200 m segment from u to v that takes 40 s. The GPS point is 12 m to the side of it.
2. Projection: (P - u) dotted with (v - u), over the squared length, gives f = 0.65. The snapped point sits 130 m along, 12 m from the GPS fix.
3. Split the arc: u to the snapped point gets 0.65 x 40 = 26 s and the rest 14 s. If the street is two-way, the reverse arc splits the same way.

**Both ends matter.** If the snapped segment is two-way, the source can start toward v (14 s) or toward u (26 s), so the search begins with both endpoints in the queue at those offsets. If it is one-way from u to v, only v (14 s) is a legal start, and a target on that segment can only be reached from u, 26 s before it. The nearest segment may be a one-way the wrong way for this trip, which is one reason routers consider several nearby candidates.

OSRM exposes this. The **nearest** service snaps a coordinate and returns the nearest n segments. General options on every service tune snapping: `radiuses` limits the search radius in meters, `bearings` limits it to segments heading a given direction, `approaches=curb` keeps waypoints on the curb side, and `snapping=any` allows snapping to edges the profile excludes by default. Responses can return a **hint**, a base64 handle to the snapped position for later requests, valid only until the data changes.

```
# Request shapes from the OSRM API docs.
curl 'http://router.project-osrm.org/nearest/v1/driving/13.388860,52.517037?number=3&bearings=0,20'

# route with a curb-side approach at the destination and a 50 m snapping radius
curl 'http://localhost:5000/route/v1/driving/13.38,52.51;13.42,52.50?approaches=unrestricted;curb&radiuses=50;50'
```
*The first request is the docs' example; the second shows how per-coordinate options are separated by semicolons, one element per location.*

**Map matching** asks a harder question: given a whole GPS trace, which roads did the vehicle drive? Snapping each point to its nearest road fails at parallel roads and junctions. Paul Newson and John Krumm (2009) model it as a **hidden Markov model (HMM)**: the hidden state at time t is the true position, one of several candidate points on nearby roads; the observation is the GPS fix. Two probabilities score a sequence of candidates, and the **Viterbi algorithm** (dynamic programming over the time steps) finds the most likely sequence.

$$
p(z_t \mid r_i) = \frac{1}{\sqrt{2\pi}\,\sigma_z} e^{-\frac{1}{2}\left(\frac{\lVert z_t - x_{t,i}\rVert}{\sigma_z}\right)^2}, \qquad p(d_t) = \frac{1}{\beta} e^{-d_t/\beta}
$$
*Emission: Gaussian in the distance from fix z_t to candidate x_t,i. Transition: exponential in d_t, the absolute difference between the great-circle distance of two fixes and the route distance between their candidates.*

The paper estimated $\sigma_z = 4.07$ m from its data with a robust estimator ($1.4826$ times the median distance from fixes to the true roads), ignored candidates more than 200 m away, and found that for correct matches the route distance between consecutive candidates is close to the straight-line distance between the fixes. Transitions therefore need a **shortest-path query between every pair of candidates** at consecutive steps, which is why the survey lists map matching among the applications that fast routing engines enable.

**Animation: Viterbi over 3 GPS fixes with 2 candidates each**
1. Candidate c0 is on the main road, c1 on a parallel service road. Nearest-road snapping picks c0, c1, c0: a zigzag. Fixes are 60 m then 58 m apart.
2. Step 0: log emission with sigma 4.07 m: c0 (3 m) scores -2.59, c1 (9 m) scores -4.77. Illustrative beta = 5 m for transitions.
3. Step 1: c0 to c0 drives 61 m for a 60 m move (log p -1.81); c0 to c1 needs 140 m (-17.61). Best into c1 comes from c1 (57 m, -2.21). Add emissions.
4. Step 2: c0 scores -12.07 and c1 -16.93. Backtracking gives c0, c0, c0: the vehicle stayed on the main road, although c1 was nearer at step 1.

Valhalla's map matcher, Meili, uses Newson and Krumm's HMM and notes that Viterbi can be run as a Dijkstra search: turn each probability into a cost with $-\log$, so emission becomes a node cost and transition an edge cost, and the most likely sequence becomes the cheapest path through the layered graph of candidates. Extracting the most likely candidate first means the search can stop once the last layer is reached, skipping unlikely candidates.

OSRM's **match** service takes `timestamps` and per-point `radiuses` (the standard deviation of GPS precision). It splits a trace at large gaps in time (over 60 s) or at improbable transitions, and removes outliers it cannot match.

```
# Five fixes with Unix timestamps and a GPS standard deviation of 5 m each.
curl 'http://localhost:5000/match/v1/driving/'\
'13.3881,52.5170;13.3889,52.5171;13.3897,52.5172;13.3905,52.5173;13.3913,52.5174'\
'?timestamps=1700000000;1700000005;1700000010;1700000015;1700000020'\
'&radiuses=5;5;5;5;5&gaps=split&overview=full'
```
*Request shape from the OSRM match service docs; the coordinates are made up.*

> **warn:** Snapping each GPS point independently is not map matching. Near parallel roads, overpasses and junctions the nearest road is often wrong; the HMM fixes this by scoring how plausible the driven route between consecutive points is.

**Quiz:** A pickup point snaps onto a one-way street running from u to v, 26 s from u and 14 s from v. How should the forward search start?
A. From u at 26 s and from v at 14 s
B. From u at 0 s, ignoring the offset
C. From v at 14 s only, since driving back toward u would break the one-way
D. From the nearest vertex by straight-line distance

*Answer:* C. From v at 14 s only, since driving back toward u would break the one-way. On a one-way segment the vehicle can only continue in the arc's direction, so only v is reachable, after the remaining 14 s. For a two-way segment both ends would be seeded with their offsets.

**Quiz:** In the Viterbi example, candidate c1 is nearer to the second GPS fix (4 m against 6 m), yet the match uses c0. Why?
A. The transition into c1 needs a 140 m drive for a 60 m move, and that implausibility costs more than the small emission gain
B. Emission probabilities ignore distance
C. Viterbi always picks the first candidate
D. c1 was more than 200 m away

*Answer:* A. The transition into c1 needs a 140 m drive for a 60 m move, and that implausibility costs more than the small emission gain. Viterbi multiplies emissions and transitions along the whole sequence. The exponential transition punishes a route distance that differs from the straight-line move by 80 m (log p -17.61), far more than c1's emission advantage (-2.81 against -3.41).

## Lesson 12: Time-dependent travel, alternative routes and multiple criteria

Congestion repeats daily, so an arc can carry a **travel time function** f(t): the time to traverse it when entering at time t. The survey notes that Dijkstra still works for earliest arrival as long as leaving later never means arriving earlier, the **FIFO** (first in, first out) property: t + f(t) never decreases. The search key is the arrival time, and relaxing (u, v) means $a(v) = a(u) + f_{uv}(a(u))$.

**Animation: Rush hour on one road: does FIFO hold?**
1. Simplified model: travel time is 10 minutes plus a rush-hour bump peaking at 30 minutes for departures at 08:00. Arrival time only rises: leaving later never gets you there earlier (FIFO).
2. Make the jam clear up abruptly (width 10). Leaving at 65 arrives at 90.6, leaving at 70 arrives at 87.4: waiting would overtake. That breaks FIFO, which Dijkstra-style search relies on.
3. For this bump FIFO fails exactly when the arrival curve slopes down, here when width drops below about 17.2 minutes. Real speed profiles are built so arrival times never decrease.

**A worked rush hour.** Four nodes, times in minutes after 07:00. S to X takes 10, S to Y 15, Y to T 12. X to T is piecewise linear: 10 at 07:00, rising to 30 at 08:00, back to 10 at 09:00. Its slopes are +1/3 and -1/3, so FIFO holds (the arrival time t + f(t) has slope 2/3 or 4/3).

Leave at 07:00: X is reached at 07:10, when X to T takes 10 + 20 x 10/60 = 13.3, so via X arrives after 23.3 minutes; via Y takes 27. Leave at 07:30: via X would take 10 + 23.3 = 33.3, so the route switches to Y (27). Leave at 08:30: via X takes 10 + 16.7 = 26.7 and wins again.

**Animation: The same trip at three departure times**
1. Departure 07:00 (minute 0). Via X arrives at minute 23.3 and beats via Y (27). Time-dependent Dijkstra picks S, X, T.
2. Departure 07:30. X to T is entered at 07:40, deep in the rush, and takes 23.3: via X needs 33.3 minutes, so via Y (27) wins.
3. Departure 08:30. X to T is entered at 08:40 as the jam clears (16.7 minutes): via X takes 26.7, just under via Y's 27.

```
def td_dijkstra(G, s, t, t0):     # G[u][v] is a travel time function
    arr = {s: t0}; pq = [(t0, s)]; done = set()
    while pq:
        a, u = heapq.heappop(pq)
        if u in done: continue
        done.add(u)
        if u == t: return a - t0
        for v, f in G[u].items():
            av = a + f(a)             # enter the road at time a
            if av < arr.get(v, math.inf):
                arr[v] = av; heapq.heappush(pq, (av, v))
```
*Time-dependent Dijkstra, as run on the toy: the key is the arrival time, and each arc is evaluated at the moment the search enters it. Correct only under FIFO.*

**Linking functions.** Driving S to X then X to T is the composition $g(t) = f_{SX}(t) + f_{XT}(t + f_{SX}(t))$. Here that is $10 + f_{XT}(t + 10)$: the same tent shape shifted 10 minutes earlier, with breakpoints at 06:50, 07:50 and 08:50 and values 20, 40, 20. A time-dependent CH shortcut must store such a function, and composing piecewise-linear functions accumulates breakpoints, which is why the survey notes that time-dependent shortcuts are space-consuming and motivate compression.

A **profile query** asks for the whole function: the best trip time for every departure. Here it is the minimum of $g$ and the constant 27: via X before 07:11, via Y from 07:11 to 08:29, via X again after.

**Animation: Profile S to T: trip time by departure time**
1. Via X (blue) is the shifted tent; via Y (orange) is a flat 27. The best trip (green) switches at 07:11 and 08:29, where the two meet.
2. With a milder rush (peak delay 10), via X peaks at 30 and the window for via Y shrinks to 07:32 to 08:08.
3. No rush (delay 0): via X takes 20 at every departure and via Y is never used. The profile is then a single number.

Bidirectional search gets harder: the backward search does not know when it will reach t, so the survey describes modified backward searches. Valhalla, for example, has separate forward and reverse time-dependent $A^*$ algorithms, used when a departure or an arrival time is given.

**Lab on the synthetic city:** scale each arc's time by 1 + p x bump(t), where bump rises from 0 at 07:00 to 1 at 08:00 and back to 0 at 09:00, with p = 3 on highways, 1.5 on arterials, 1 on ramps, 0 on residential streets. The steepest falling slope of any arc function is -0.0045, far above -1, so FIFO holds. Compared with leaving at 06:00, leaving at 08:00 changes the route on 189 of 200 pairs, the median trip takes 1.48 times as long (up to 3.58), and routes using a highway drop from 71 to 18.

**Quiz:** A travel time function says: leave at 08:05 and arrive at 08:30.6, or leave at 08:10 and arrive at 08:27.4. What does this violate, and why does it matter?
A. Admissibility; A* would overestimate
B. Nonnegative weights; travel times went negative
C. FIFO; waiting would beat leaving now, which breaks the label-setting search for earliest arrival
D. Turn restrictions; the profile is missing a penalty

*Answer:* C. FIFO; waiting would beat leaving now, which breaks the label-setting search for earliest arrival. Leaving later and arriving earlier violates FIFO. Then arriving at a node as early as possible no longer guarantees arriving as early as possible further along, so a settled earliest-arrival label can be wrong. Dijkstra-style time-dependent search assumes FIFO, and the survey notes that other settings are studied separately.

**Alternative routes.** Apps usually show more than the fastest route. The survey's criteria: alternatives should be short, smooth, and significantly different from the shortest path and from each other. They can be built by concatenating partial shortest paths through a via vertex, or represented compactly as a small graph; a related idea is a **corridor** of routes that absorbs a driver's deviations without a new query. OSRM's route service takes `alternatives=true`, `false` or a number n to search for up to n alternatives.

**Multiple criteria.** Minimize travel time and toll together, and there is usually no single best route. Route P **dominates** route Q if P is no worse in every criterion and better in one. The **Pareto set** holds the routes no other route dominates. The survey's **MLS** (multicriteria label-setting) algorithm generalizes Dijkstra: each vertex keeps a **bag** of nondominated labels such as (minutes, toll), the queue holds labels in lexicographic order, and a new label enters a bag only if no label there dominates it.

**Animation: Multicriteria labels on a 5-node toy**
1. Each arc has (minutes, toll). Five S to T routes exist; we want every route that is not beaten on both minutes and toll.
2. M keeps two labels: (4,1) direct from S and (6,0) via X. Neither dominates the other. Y likewise keeps (6,1) and (8,0).
3. T's bag: (7,4), (9,3), (10,1), (12,0). The fifth route S, X, Y, T at (15,0) is dominated by (12,0) and is dropped. MLS made 11 queue pops.

Pareto sets can be exponentially large even with two criteria, which limits speedups; the survey mentions relaxing dominance to (1 + epsilon)-Pareto sets of provably polynomial size. A common alternative is to optimize one blended cost, $\alpha c_1 + (1 - \alpha) c_2$, with $\alpha$ chosen per query. It is a single-criterion search, but it only finds routes on the lower convex hull of the Pareto points: in the toy, (9, 3) wins for no value of $\alpha$.

**Animation: Pareto routes and the blended cost**
1. The 4 Pareto routes (and the dominated one at 15, 0). With alpha 0.3 the cheapest blend is (12, 0): the line of equal cost touches it first.
2. alpha 0.45: the blend picks (10, 1). The equal-cost line rotates as alpha changes, always touching the hull of the points.
3. alpha 0.7: the blend picks (7, 4). No alpha ever picks (9, 3), which lies above the segment from (7, 4) to (10, 1): only full Pareto search finds it.

> **tip:** Public transit journey planning is a different problem: timetables, transfers and discrete departures, solved with algorithms such as Connection Scan and RAPTOR. It is taught in the gtfs-realtime course, not here.

> **key:** Time-dependent routing works with Dijkstra as long as FIFO holds; its shortcuts store whole functions. Alternatives must be short and different, and multiple criteria give a Pareto set that a blended cost only partly explores.

**Quiz:** A time-dependent CH contracts X between S and T. What does the new shortcut S to T have to store?
A. The minimum travel time over the day
B. The travel time at 08:00, the busiest hour
C. Two numbers: the free-flow time and the peak time
D. The linked function g(t) = f_SX(t) + f_XT(t + f_SX(t)), with all its breakpoints

*Answer:* D. The linked function g(t) = f_SX(t) + f_XT(t + f_SX(t)), with all its breakpoints. A shortcut must give the exact time for every departure, so it stores the composition of the two functions. Breakpoints of the parts carry over (shifted), which is why time-dependent shortcuts cost much more memory than scalar ones.

**Quiz:** A navigation app minimizes 0.5 x minutes + 0.5 x toll and never offers the S, X, M, T route (9 minutes, toll 3). Is that route useless?
A. Yes: the blend found the optimum, so every other route is dominated
B. No: it is Pareto-optimal (nothing beats it on both), but it lies above the convex hull, so no blend weight selects it
C. No: the blend would find it with alpha 0.5 exactly
D. Yes: Pareto sets never contain more than two routes

*Answer:* B. No: it is Pareto-optimal (nothing beats it on both), but it lies above the convex hull, so no blend weight selects it. (9, 3) is not dominated: (7, 4) has a higher toll and (10, 1) takes longer. But blended costs only reach points on the lower convex hull, and (9, 3) lies above the segment from (7, 4) to (10, 1). Only a Pareto search such as MLS finds it.

## Lesson 13: Lab: one synthetic city, every technique side by side

The earlier labs measured each technique on its own. This one runs them on the same 1,679-vertex city and the same 200 seeded random pairs, checks every answer against plain Dijkstra (bidirectional uses lesson 6's rule, stop once $\mathrm{top}_f + \mathrm{top}_b \ge \mu$; CH uses lesson 7's per-side rule; both answer $\mu$), and records the median number of settled vertices and the median query time. Settled counts are deterministic; times are one run of pure Python on a shared machine, so they move by tens of percent between runs (an earlier run timed Dijkstra at 0.50 ms instead of 0.70 ms).

```
xy, A, banned = make_city(); n = len(xy)
W = {k: v[0] for k, v in A.items()}
g, gb = CSR(n, W), CSR(n, W, reverse=True)
rng = random.Random(7)
pairs = [(rng.randrange(n), rng.randrange(n)) for _ in range(200)]
truth = [dijkstra(g, s, t)[0][t] for s, t in pairs]
# ... ALT tables (8 farthest landmarks) and build_ch(n, W) as before
runs = {
    "Dijkstra":      lambda s, t: (lambda r: (r[0][t], r[1]))(dijkstra(g, s, t)),
    "Bidirectional": lambda s, t: bidirectional(g, gb, s, t),
    "A* line":       lambda s, t: astar(g, s, t, line(t)),
    "ALT 8":         lambda s, t: astar(g, s, t, alt(t)),
    "CH + stall":    lambda s, t: ch_query(fwd, bwd, s, t, True),
}
for name, f in runs.items():
    ms, cnt, ok = [], [], True
    for (s, t), want in zip(pairs, truth):
        t1 = time.perf_counter(); d, k = f(s, t)
        ms.append((time.perf_counter() - t1) * 1e3)
        cnt.append(k); ok &= abs(d - want) < 1e-6
    print(f"{name:14s} ok={ok} settled={st.median(cnt):6.0f} ms={st.median(ms):.3f}")
```
*The comparison harness (helpers from the earlier labs). Everything is pure Python with NumPy only for the adjacency arrays.*

**Animation: Harness output**
1. All five methods return the exact distance on all 200 pairs (ok=True).

**Animation: Median vertices settled, 200 random pairs**
1. No preprocessing: Dijkstra 818, bidirectional 396, A* with the straight-line bound 418.
2. With preprocessing: the one-level overlay of lesson 9 settles 339, ALT with 8 landmarks 59, CH with stall-on-demand 62.

**Predict:** ALT settles 59 vertices and CH 62, yet CH answered in 0.112 ms and ALT in 0.294 ms. Why is CH faster with about the same count?

*Answer:* ALT evaluates its potential at every relaxed vertex: a maximum over 8 landmarks of two table differences, which in Python costs far more than the relaxation itself. CH does plain additions on small upward graphs. Settled counts measure search space, not cost per step, so report both. This small city also flatters ALT: on a continent its search still grows with the length of the trip, to thousands of vertices, while the hierarchy's stays at a few hundred.

**What each method stored** (same city): ALT 8 landmarks, 26,864 distances, built in 0.06 s in this run; CH 7,139 shortcuts on top of 5,824 arcs, built in 0.8 s in this run (0.58 s in lesson 7's run); the one-level overlay 13,217 clique arcs from a 24 ms customization (one run, lesson 9); hub labels 87,360 entries, built from the CH plus exact distances.

**What each method does when traffic changes.** Slower arterials: ALT stays correct with old tables (148 settled), CRP-style re-customization of one cell took 2.3 ms (one run, lesson 9), and CH must rerun contraction (here under a second, on a continent minutes). Faster highways: ALT with old tables was wrong on 31 of 200.

**Animation: Preprocessed data stored, synthetic city**
1. Extra entries beyond the 5,824 arcs. CH and ALT stay within a few times the graph size; hub labels are 15 times larger.

**The real-engine version of this lab** needs a regional OpenStreetMap extract and an OSRM build, so it is shown as commands only. With them, time `osrm-extract`, `osrm-contract`, `osrm-partition` and `osrm-customize` separately; send the same random route and table requests to `osrm-routed --algorithm ch` and `--algorithm mld`; then write a speeds file that slows one arterial, rerun only `osrm-customize`, and confirm that the route changes. The survey's Table 2 (CRP, the design MLD follows) says what to expect at continental scale: on an edge-based graph CH answers faster, while the partition-based method absorbs new weights far faster.

```
# Pipelines from the OSRM README and tools docs, on a regional extract.
osrm-extract -p profiles/car.lua region.osm.pbf

osrm-contract region.osrm                    # CH
osrm-routed --algorithm ch region.osrm

osrm-partition region.osrm                   # MLD
osrm-customize region.osrm
osrm-routed --algorithm mld region.osrm

# traffic update: CSV rows nodeA,nodeB,speed; rerun only customization
osrm-customize region.osrm --segment-speed-file speeds.csv

curl 'http://localhost:5000/route/v1/driving/LON1,LAT1;LON2,LAT2?alternatives=2'
curl 'http://localhost:5000/table/v1/driving/LON1,LAT1;LON2,LAT2;LON3,LAT3'
```
*Pipelines and file formats from the OSRM README and tools docs; LON and LAT are placeholders.*

> **warn:** Compare like with like: the same pairs, the same correctness check, settled counts next to times, and several repeats before trusting a time. Random pairs overstate trip length compared with real traffic. The microbenchmarking-pitfalls course covers the statistics.

> **key:** No method wins everything. CH gives tiny searches on a fixed metric; ALT needs only a few tables and tolerates slower traffic; partition-based overlays re-customize locally; hub labels buy the fastest queries with memory. Pick by query mix, update rate and memory.

**Quiz:** Your service routes with live traffic updated every minute, mostly slowdowns, and has little memory to spare. Which pairing from this lab fits best?
A. Hub labels rebuilt every minute
B. A partition-based overlay (CRP or MLD) re-customized each minute, or ALT whose old tables stay valid under slowdowns
C. CH, re-contracted every minute
D. Plain Dijkstra, since nothing else supports updates

*Answer:* B. A partition-based overlay (CRP or MLD) re-customized each minute, or ALT whose old tables stay valid under slowdowns. Customization is cell-local and fast (2.3 ms for one cell in one lab run, about 0.37 s for a continent on 12 cores in the survey). ALT stays correct when arcs only get slower. Hub labels are the largest structure and are built from a CH, so they are the worst fit for frequent updates.

**Quiz:** Two runs of the same harness timed Dijkstra at 0.50 ms and 0.70 ms, while settled counts were identical. What should you conclude?
A. The second run had a bug
B. Python's heap is nondeterministic
C. The settled counts must be wrong
D. Single-run times on a shared machine are noisy; repeat runs and compare distributions, and lean on deterministic counts

*Answer:* D. Single-run times on a shared machine are noisy; repeat runs and compare distributions, and lean on deterministic counts. The algorithm and inputs were identical, so the difference is measurement noise from the machine and interpreter. Report medians over repeats, ideally with spread, and keep the deterministic counts as the main comparison.

## Sources

- [Dijkstra (1959), A note on two problems in connexion with graphs](https://ir.cwi.nl/pub/9256/9256D.pdf)
- [Hart, Nilsson, Raphael (1968), A Formal Basis for the Heuristic Determination of Minimum Cost Paths](https://ai.stanford.edu/~nilsson/OnlinePubs-Nils/PublishedPapers/astar.pdf)
- [Geisberger, Sanders, Schultes, Delling (2008), Contraction Hierarchies, WEA](https://doi.org/10.1007/978-3-540-68552-4_24)
- [Geisberger (2008), Contraction Hierarchies, diploma thesis, Karlsruhe](https://ae.iti.kit.edu/download/diploma_thesis_geisberger.pdf)
- [Bast et al. (2015), Route Planning in Transportation Networks](https://arxiv.org/abs/1504.05140)
- [OSRM backend README (CH and MLD pipelines)](https://github.com/Project-OSRM/osrm-backend)
- [OSRM command-line tools docs](https://github.com/Project-OSRM/osrm-backend/blob/master/docs/tools.md)
- [OSRM profiles docs (process_turn)](https://github.com/Project-OSRM/osrm-backend/blob/master/docs/profiles.md)
- [OSMnx getting started (graph model)](https://osmnx.readthedocs.io/en/stable/getting-started.html)
- [OSMnx user reference (routing, speeds, simplification)](https://osmnx.readthedocs.io/en/stable/user-reference.html)
- [OpenStreetMap wiki: Elements](https://wiki.openstreetmap.org/wiki/Elements)
- [OpenStreetMap wiki: Relation:restriction](https://wiki.openstreetmap.org/wiki/Relation:restriction)
- [Goldberg and Harrelson (2005), Computing the Shortest Path: A* Search Meets Graph Theory (ALT)](https://www.cs.princeton.edu/courses/archive/spr06/cos423/Handouts/GH05.pdf)
- [Dibbelt, Strasser, Wagner, Customizable Contraction Hierarchies](https://arxiv.org/abs/1402.0402)
- [Newson and Krumm (2009), Hidden Markov Map Matching Through Noise and Sparseness](https://www.ismll.uni-hildesheim.de/lehre/semSpatial-10s/script/6.pdf)
- [OSRM HTTP API docs (nearest, route, table, match)](https://project-osrm.org/docs/v5.24.0/api/)
- [Valhalla docs: Thor path algorithms](https://valhalla.github.io/valhalla/contributing/architecture/thor/)
- [Valhalla docs: Meili map matching algorithms](https://valhalla.github.io/valhalla/contributing/architecture/meili/algorithms/)
- [NetworkX shortest path algorithms](https://networkx.org/documentation/stable/reference/algorithms/shortest_paths.html)
