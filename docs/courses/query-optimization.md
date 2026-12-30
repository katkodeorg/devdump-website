# Query optimization: estimates, cost models and join ordering

How optimizers pick plans: C_out costs, query graphs, DPccp and Cascades search, greedy and adaptive enumeration, join size estimation and q-error, sampling, robust choices, cached plans and runtime adaptivity.

Storage, I/O and distributed · Advanced · 15 lessons · about 185 minutes · https://devdump.katkode.com/courses/query-optimization

Why it matters: The same SQL can run in milliseconds or hours depending on the plan; knowing how the optimizer chooses explains bad plans and how to fix them.

Prerequisites: [Relational operators: joins, aggregation and planning](https://devdump.katkode.com/courses/relational-operators.md)

## What you will learn

- Compute C_out for join plans and explain why small intermediate results make cheap plans
- Count connected subsets and csg-cmp pairs for chain, star and clique queries, and relate them to planning time
- Explain how DPsize, DPsub, DPccp and Cascades memo search enumerate plans, and when greedy or linearized search takes over
- Trace how independence, uniformity and containment produce join estimates, and why errors compound across joins
- Use the q-error to bound the cost of a plan chosen with wrong estimates
- Explain index-based join sampling, generic versus custom cached plans, adaptive joins and Spark AQE
- Judge a plan by its downside under misestimates, and work out when broadcasting a table beats shuffling it
- Diagnose a bad plan from EXPLAIN ANALYZE and choose between statistics fixes, rewrites and hints

## Lesson 1: Same query, 73x apart: what an optimizer decides

Take three tables from a small shop database we loaded into PostgreSQL 17: `country` (200 rows), `customer` (100,000 rows) and `orders` (1,000,000 rows). The question is: how many orders came from customers in country `c7` who signed up in 2006? The answer is 5,000 rows, whatever plan computes it.

We ran the query three ways and timed it with EXPLAIN ANALYZE (median of the last 5 of 7 runs on one processor core). The plan PostgreSQL chose took 1.75 ms. Forcing the joins to run in the order the query was written took 15.2 ms. Forcing that order and also banning nested-loop joins took 127 ms. Same SQL, same answer, a 73x spread.

**Animation: Execution time of three plans for the same query (ms)**
1. PostgreSQL's own plan: find the one country row, fetch its 500 customers through an index, then look up their 5,000 orders through another index. 1.75 ms.
2. SET join_collapse_limit = 1 makes PostgreSQL keep the written order: customer joined with orders first. That builds 40,000 intermediate rows before the country filter removes most of them. 15.2 ms.
3. Also turning off nested loops forces hash joins: all 1,000,000 orders are scanned to find the 40,000 that match. 127 ms, 73 times slower than the first plan.

```
-- 5,000 rows either way; only the plan differs
SELECT count(*)
FROM orders o
JOIN customer c ON c.id = o.customer_id
JOIN country  k ON k.id = c.country_id
WHERE k.name = 'c7' AND c.signup_year = 2006;

-- planner's choice (abridged EXPLAIN ANALYZE)
Nested Loop  (rows=193) (actual rows=5000)
  Nested Loop  (rows=19) (actual rows=500)
    Seq Scan on country k  (rows=1) (actual rows=1)
    Bitmap Heap Scan on customer c  (rows=24) (actual rows=500)
  Index Only Scan using orders_customer_id_idx on orders o

-- SET join_collapse_limit = 1: the written order
Hash Join  (rows=193) (actual rows=5000)
  Nested Loop  (rows=38530) (actual rows=40000)
    Seq Scan on customer c  (rows=3853) (actual rows=4000)
    Index Only Scan using orders_customer_id_idx on orders o
```
*Real output from our PostgreSQL 17 copy, costs and timings trimmed. rows= is the planner's estimate; actual rows= is what happened.*

The difference is the size of the **intermediate results**: the rows one join hands to the next. The good plan produces 1, then 500, then 5,000 rows. The written order produces 4,000, then 40,000, then 5,000. Every intermediate row has to be built, hashed, copied or looked up, so the plan that keeps intermediate results small wins.

Notice also that the planner's estimates were wrong. It expected 19 customers and got 500, and expected 193 final rows and got 5,000. It still picked the fastest of the three plans we tried, because even its wrong numbers made the good order look cheapest. That will not always be so, and much of this course is about when it is not.

**Animation: Inside a cost-based optimizer**
1. The query is parsed and rewritten first (subqueries flattened, filters pushed down), as covered in the prerequisite course. Then the cost-based part starts.
2. The plan enumerator decides which candidate plans to consider: join orders, tree shapes, join algorithms, access paths. It cannot try them all for big queries.
3. For each candidate, the cost model turns row counts into a cost number. It needs to know how many rows every operator will see.
4. The cardinality estimator answers 'how many rows?' for every intermediate result, from statistics gathered ahead of time. Its errors feed straight into the costs.
5. The cheapest candidate goes to the executor. If any of the three parts is wrong, the cheapest-looking plan may not be the fastest one.

Leis and colleagues split the problem the same way in *How Good Are Query Optimizers, Really?* (VLDB 2015): a **cardinality estimator** (predicts row counts), a **cost model** (turns row counts into a cost), and a **plan enumeration** algorithm (searches the space of equivalent plans). They then measured each part on their Join Order Benchmark, 113 queries over real data from the Internet Movie Database, and found that cardinality estimates matter far more than the cost model, and that exhaustive search beats heuristics only moderately.

The prerequisite course, *Relational operators: joins, aggregation and planning*, showed the basics of each: dynamic programming over table subsets, PostgreSQL's histograms and most-common-value lists, and a toy planner. This course goes one level deeper into all three.

The plan for the course:

1. Cost: the C_out model and why intermediate results dominate (lesson 2).
2. Search: query graphs, the dynamic programming variants DPsize, DPsub and DPccp, top-down Cascades search, and heuristics for huge queries (lessons 3 to 6).
3. Estimates: how join sizes are estimated, how errors grow and bound plan quality, and how sampling helps (lessons 7 to 9).
4. Cost models in practice and robust plan choice (lessons 10 and 11).
5. Real-world complications: cached plans, adaptive execution, and steering a bad plan by hand (lessons 12 to 14), then a lab (lesson 15).

> **key:** An optimizer is three parts: an enumerator that proposes plans, a cardinality estimator that predicts row counts for every intermediate result, and a cost model that turns those counts into a number. The plan is only as good as the weakest part, and in practice that is usually the row estimates.

**Quiz:** In Leis et al.'s study on real data, which component's errors had the largest effect on plan quality?
A. The plan enumeration algorithm, because heuristics miss the best plan
B. The cardinality estimator
C. The cost model, because its constants are tuned for disks
D. None: all three mattered equally

*Answer:* B. The cardinality estimator. They found estimation errors dominate. A trivially simple cost model did nearly as well as PostgreSQL's tuned one with true row counts, and exhaustive search beat heuristics only moderately, while wrong row counts caused the large slowdowns.

**Quiz:** In the demo, the planner estimated 19 customers where 500 arrived, yet its plan was the fastest of the three. What does this show?
A. A plan can be right despite wrong estimates, if the errors do not change which candidate looks cheapest
B. Estimates do not matter for join ordering
C. PostgreSQL corrected the estimate during execution
D. The planner used the true counts from a previous run

*Answer:* A. A plan can be right despite wrong estimates, if the errors do not change which candidate looks cheapest. Both the good and the bad orders were costed with the same wrong numbers, and the good one still came out cheaper. Estimates only hurt when the error flips the ranking of candidates, which later lessons quantify with the q-error.

## Lesson 2: Counting intermediate rows: the C_out cost model

A tiny example first. Four relations are joined in a chain, A to B to C to D: A has 10 rows, B 1,000, C 100,000 and D 1,000,000. Each join predicate has a **selectivity**, the fraction of all row pairs that satisfy it: 1/1,000 for A with B, 1/1,000 for B with C and 1/100,000 for C with D.

Under the usual independence assumption, the size of any joined set is the product of the table sizes times the product of the selectivities of the predicates inside it. So A joined with B has 10 x 1,000 x 1/1,000 = 10 rows, and B with C has 1,000 x 100,000 x 1/1,000 = 100,000 rows.

$$
|R \bowtie S| = |R|\cdot|S|\cdot \mathit{sel}(R,S), \qquad |A \bowtie B \bowtie C| = 10 \cdot 1000 \cdot 10^5 \cdot 10^{-3} \cdot 10^{-3} = 1000
$$
*Join size under independence: multiply the sizes and the selectivities of the predicates that connect the joined relations.*

**Animation: Size of every connected intermediate result**
1. The three two-way joins. A with B is tiny (10 rows) because A is tiny and its join with B is selective. C with D is the full million.
2. Three-way joins. Adding C to the 10-row AB result gives only 1,000 rows; joining B, C and D gives a million. Which three-way result a plan builds matters a lot.
3. The final result has 10,000 rows whatever the plan. Only the intermediate results differ between plans, so they are where the plans can differ in cost.

The simplest useful cost function counts those rows. **C_out** (Cluet and Moerkotte; used throughout the join-ordering literature) is the sum of the sizes of all intermediate results a plan produces, including the final one. A base table read costs 0 in this model; a join costs its output size plus the cost of its inputs.

C_out ignores which join algorithm runs and how the bytes are laid out. It captures the one thing that dominates in-memory join ordering: every intermediate row is work.

$$
C_{out}(T) = \begin{cases} 0 & T \text{ is a base relation} \\ |T| + C_{out}(T_1) + C_{out}(T_2) & T = T_1 \bowtie T_2 \end{cases}
$$

**Animation: C_out of every bushy plan without cross products**
1. Join A with B (10), add C (1,000), add D (10,000): C_out = 11,010. This is the cheapest plan: it keeps every intermediate result small.
2. Starting from B with C builds 100,000 rows first: 111,000 in total, 10 times the best. Joining (A B) with (C D) builds the million-row CD: 1,010,010.
3. Leaving A for last means carrying a million rows through two joins: 1,110,000 and 2,010,000. The worst of the 5 plans is 183 times the best.

```
from itertools import permutations
N = {'A': 10, 'B': 1000, 'C': 100000, 'D': 1000000}
SEL = {frozenset('AB'): 1e-3, frozenset('BC'): 1e-3, frozenset('CD'): 1e-5}

def card(S):
    v = 1.0
    for r in S: v *= N[r]
    for e, s in SEL.items():
        if e <= set(S): v *= s
    return v

def cout_left_deep(order):          # sum of intermediate sizes
    return sum(card(order[:k]) for k in range(2, len(order) + 1))

costs = sorted((cout_left_deep(p), ''.join(p)) for p in permutations('ABCD'))
print(costs[0], costs[-1], round(costs[-1][0] / costs[0][0]))

# output:
# (11010.0, 'ABCD') (1010010000.0, 'DBAC') 91736
```
*All 24 left-deep orders, including those with cross products. The worst order starts with D and B, which share no predicate: a cross product of a billion rows, before A and C bring it back down.*

Allowing **cross products** (joining two sets that share no predicate) makes the spread far larger: the worst of the 24 left-deep orders costs 1,010,010,000, about 91,736 times the best. This is why optimizers exclude cross products by default. Leis et al. report that virtually all optimizers ignore join orders with cross products, which cuts optimization time with negligible effect on query performance.

Leis et al. also used a slightly richer variant, **C_mm**, for main-memory systems: a table scan costs $\tau |R|$ with $\tau = 0.2$, a hash join costs its output plus the cost of its inputs, and an index nested-loop join costs $\lambda = 2$ per lookup, since an index probe is dearer than a hash probe.

$$
C_{mm}(T) = \begin{cases} \tau\,|R| & T = R \text{ or } \sigma(R) \\ |T| + C_{mm}(T_1) + C_{mm}(T_2) & T = T_1 \bowtie^{HJ} T_2 \\ C_{mm}(T_1) + \lambda\,|T_1| \max\!\left(\frac{|T_1 \bowtie R|}{|T_1|}, 1\right) & T = T_1 \bowtie^{INL} T_2,\ T_2 = R \text{ or } \sigma(R) \end{cases}
$$
*Leis et al. (2015), with tau = 0.2 and lambda = 2. With true row counts this trivial model made queries 34% faster (geometric mean) than PostgreSQL's built-in cost model; a tuned PostgreSQL model gave 41%.*

**Predict:** Cross products are usually excluded. Here is a case: a fact table F (1,000,000 rows) and two filtered dimensions D1 and D2 of 10 rows each, both joined to F with selectivity 1/1,000, and no predicate between D1 and D2. Under C_out, which wins: (F D1) D2 or (D1 x D2) F?

*Answer:* The cross product wins under C_out. (F D1) has 1,000,000 x 10 / 1,000 = 10,000 rows, then adding D2 gives 100: C_out = 10,100. The cross product D1 x D2 has only 100 rows, and joining F gives the same 100: C_out = 200.

Whether it wins in a real system depends on access paths: with an index on F's two foreign keys, 100 lookups beat scanning a million rows. This is the classic star-query case where cross products of small dimensions help, and why some systems allow them in narrow cases while most exclude them by default.

> **key:** C_out, the sum of intermediate result sizes, is a crude but surprisingly faithful cost for ranking join orders in memory. Its lesson carries over to every cost model: a plan is cheap when it makes its intermediate results small early.

> **warn:** C_out cannot choose between a hash join and a nested loop for the same pair, because both produce the same output. Real optimizers add per-algorithm terms, which is where the classic disk-oriented cost formulas of the prerequisite course come back in.

**Quiz:** In the chain above, what is C_out of the plan (A B) (C D)?
A. 10,000: only the final result counts
B. 1,110,000
C. 1,010,010: 10 for AB, 1,000,000 for CD and 10,000 for the result
D. 11,010

*Answer:* C. 1,010,010: 10 for AB, 1,000,000 for CD and 10,000 for the result. C_out sums every intermediate result including the final one: |AB| = 10, |CD| = 1,000,000 and |ABCD| = 10,000, giving 1,010,010.

**Quiz:** Why do all plans for the same query share one term of C_out?
A. Because the cost of reading base tables is the same
B. They do not share any term
C. Because selectivities are constant
D. Because the final result has the same size whatever the plan

*Answer:* D. Because the final result has the same size whatever the plan. The final join result is the query answer, so its size is identical across plans. Only the intermediate results distinguish plans, which is why some authors drop the final term.

## Lesson 3: Query graphs: why stars and cliques are hard to plan

Draw each relation as a node and each join predicate as an edge between the relations it mentions: this is the **query graph**. Our A, B, C, D example is a **chain**. A fact table with dimension tables around it is a **star**. A ring of predicates is a **cycle**, and a query where every relation is joined to every other is a **clique**.

Without cross products, a plan may only join two sets of relations if some edge connects them, and each set must itself be **connected** in the graph. So the shape of the graph decides how many sub-plans an optimizer has to consider.

Optimizers can also restrict the shape of the plan tree. In a **left-deep** tree every join has a base table as its right input; a **zig-zag** tree needs a base table on at least one side of every join; a **bushy** tree may join two composite results. With true cardinalities on the Join Order Benchmark, Leis et al. found the best zig-zag plan at worst 2.54x and the best left-deep plan at worst 4.50x the cost of the best bushy plan.

**Animation: Four query graph shapes on the same five relations**
1. Chain: R0-R1-R2-R3-R4. Only consecutive runs are connected, so there are just 15 connected subsets of 5 relations.
2. Cycle: close the ring with R4-R0. Runs can now wrap around: 21 connected subsets.
3. Star: R0 is a fact table joined to four dimensions. Any set that contains R0 is connected: 20 connected subsets, and the count doubles with every extra dimension.
4. Clique: every pair is joined, so every one of the 31 non-empty subsets is connected. This is the worst case, and it also arises when an equivalence class links many tables on one column.

Two counts measure the work. **#csg** is the number of connected subgraphs: one dynamic programming (DP) table entry each. **#ccp** is the number of **csg-cmp pairs**: pairs (S1, S2) of disjoint connected sets with an edge between them, each of which is one candidate join of two sub-plans. Moerkotte and Neumann (VLDB 2006) point out that #ccp is a lower bound on the work of any dynamic programming join enumerator (a result going back to Ono and Lohman), and list closed forms: for a chain of n relations #csg = n(n+1)/2 and #ccp = (n^3 - n)/6, while for a star #csg = 2^(n-1) + n - 1 and #ccp = (n-1) 2^(n-2), counting each unordered pair once.

**Animation: Connected subsets (#csg) and candidate joins (#ccp)**
1. Chains and cycles grow polynomially, about n cubed: a 20-relation chain has only 1,330 candidate joins. Values computed by brute force and equal to the paper's Figure 3.
2. Stars grow exponentially: 2,304 candidate joins at 10 relations, about 5 million at 20. A star with 20 tables is already a serious planning problem.
3. Cliques are worst: (3^n - 2^(n+1) + 1)/2 candidate joins, 1.7 billion at 20 relations. Exhaustive DP is out of reach well before that.

This is not only theory. We timed PostgreSQL 17's planner (EXPLAIN with planning time, genetic search off, collapse limits raised to 20, median of 5 runs) on the three shapes. A 14-relation chain planned in 1.2 ms. A 14-relation star (a fact table with 13 dimensions) took 207 ms. A clique, built by joining every table on the same column `a` so that equivalence classes connect all pairs, took 76 ms at 10 relations and 875 ms at 12.

**Animation: PostgreSQL planning time by query graph shape (ms)**
1. Chains plan in about a millisecond even at 14 relations: there are few connected subsets to fill.
2. Stars: 4.5 ms at 10 relations, 207 ms at 14. Every set containing the fact table is a valid sub-plan.
3. Cliques: 76 ms at 10 and 875 ms at 12. This is why PostgreSQL switches to genetic search at 12 FROM items by default (geqo_threshold).

> **key:** Planning cost depends on the query graph's shape, not just its size. A good enumerator does work proportional to the number of candidate joins (#ccp), which is polynomial for chains and exponential for stars and cliques.

> **warn:** A query written as a star can behave like a clique. If many tables are joined on the same column (t0.a = t1.a, t0.a = t2.a, ...), equivalence classes imply t1.a = t2.a too, and the planner sees edges between all of them.

**Quiz:** A star query joins a fact table with 9 dimensions (10 relations). How many csg-cmp pairs (unordered) must any DP enumerator consider at least?
A. 2,304
B. 165
C. 45
D. 28,501

*Answer:* A. 2,304. For a star, #ccp = (n-1) x 2^(n-2) = 9 x 256 = 2,304. 165 is the chain value and 28,501 the clique value for 10 relations; 45 is just the number of relation pairs.

**Quiz:** Why does the number of connected subsets matter even before costing any plan?
A. It decides how many indexes are used
B. It equals the number of rows the query returns
C. It is the number of entries in the dynamic programming table, so it sets memory and a floor on time
D. It is only relevant when cross products are allowed

*Answer:* C. It is the number of entries in the dynamic programming table, so it sets memory and a floor on time. Each connected subset needs its best plan stored. Neumann and Radke use exactly this count, capped at a budget, to decide whether exhaustive DP is affordable for a query.

## Lesson 4: Three ways to fill the DP table: DPsize, DPsub and DPccp

All exact bottom-up join enumerators share one idea from System R: the best plan for a set of relations is built from the best plans of two smaller sets. They differ in how they find the pairs to try. Moerkotte and Neumann named the two classic variants and measured their wasted work.

**DPsize** builds plans in order of size. For each target size s it loops over all stored plans of size s1 and all stored plans of size s - s1, and tests each pair: do they overlap, and is there a predicate between them? **DPsub** instead walks every subset S of the relations in increasing numeric order (as a bitmask), and for each connected S tries every way to split it into S1 and S - S1, testing that both halves are connected and linked.

**Animation: Inner-loop work vs useful pairs (Moerkotte and Neumann, Fig. 3)**
1. The useful work is #ccp: every iteration beyond it is a pair that fails the overlap or connectivity test. Our brute-force counts match the paper's table exactly.
2. DPsize wastes little on chains and cycles (about 7x and 5x the useful work) but tries 25x the useful pairs on stars and 11x on cliques.
3. DPsub is the opposite: 24x waste on chains and 27x on cycles, since most subsets are not connected, but only 2x on cliques. Neither variant is good on stars.

The gap widens with size. At 15 relations a chain has 560 useful pairs, DPsize loops 5,628 times and DPsub 130,798 times. A 15-relation star has 114,688 useful pairs; DPsub loops 9.5 million times and DPsize 57 million times.

**DPccp** removes the waste by generating exactly the csg-cmp pairs, each once, in an order that is valid for dynamic programming: every subset of S1 and S2 is finished before (S1, S2) is used. It needs the relations numbered in breadth-first order from some start node.

DPccp has two parts.

1. **Enumerate connected subsets.** For each node v_i, from the highest number down, emit {v_i}, then grow it: any connected set S stays connected when you add any subset of its **neighborhood** N(S), the nodes one edge away. To avoid duplicates, growth from v_i may never add nodes numbered below i, and each recursive step excludes the neighbors already considered.
2. **Enumerate complements.** For each connected S1, the partners S2 must be connected, disjoint, adjacent to S1, and contain only nodes numbered above min(S1). They are grown the same way, starting from each neighbor of S1.

The result: the inner loop runs exactly #ccp times, the theoretical minimum, for every graph shape.

**Animation: DPccp on the chain A-B-C-D (numbered 0 to 3)**
1. Enumeration starts from the highest-numbered node, D, which has no higher neighbors. Then C: its first pair is ({C}, {D}), giving the plan for CD (1,000,000 rows).
2. From B: ({B},{C}), then ({B},{CD}) and ({BC},{D}). Both pairs that build BCD come after BC and CD are stored, so the DP order is valid. BCD keeps the cheaper.
3. From A: ({A},{B}), ({A},{BC}), ({A},{BCD}), then ({AB},{C}), ({AB},{CD}) and ({ABC},{D}). The cheapest way to make ABCD is ((A B) C) D with C_out 11,010.
4. Ten pairs in total, which is #ccp for a 4-chain, (64 - 4)/6 = 10. Not a single wasted iteration, compared with 29 for DPsize and 32 for DPsub on this graph.

```
def enum_csg_rec(q, S, X, out):           # grow connected set S, never touching X
    N = q.nbr(S) & ~X
    for s in subsets(N): out.append(S | s)  # subsets in increasing order
    for s in subsets(N): enum_csg_rec(q, S | s, X | N, out)

def csg_cmp_pairs(q):
    for i in range(q.n - 1, -1, -1):
        csgs = [1 << i]
        enum_csg_rec(q, 1 << i, (1 << (i + 1)) - 1, csgs)
        for S1 in csgs:
            X = (((S1 & -S1) << 1) - 1) | S1    # nodes up to min(S1), plus S1
            N = q.nbr(S1) & ~X
            for v in sorted(bits(N), reverse=True):
                cmps = [1 << v]
                enum_csg_rec(q, 1 << v, X | (N & ((1 << (v + 1)) - 1)), cmps)
                for S2 in cmps:
                    yield S1, S2
```
*Our Python version, with sets as bitmasks. Checked against brute-force DP on 300 random connected graphs: same optimal cost every time, no duplicate pairs, and 2,304 pairs for a 10-relation star.*

Real systems extend this. DPhyp (Moerkotte and Neumann, SIGMOD 2008) extends graph-based enumeration to **hypergraphs**, where one predicate can mention three or more relations, and to non-inner joins such as outer joins, which cannot be reordered as freely as inner joins. PostgreSQL builds plans level by level, closer to DPsize, as the prerequisite course showed; its cost of trying pairs that fail is part of why it caps exhaustive search with join_collapse_limit and geqo_threshold.

> **key:** DPsize wastes work on dense graphs, DPsub on sparse ones. DPccp enumerates only connected, adjacent pairs, so its work equals #ccp, the lower bound for any DP enumerator, on every graph shape.

**Predict:** DPsub iterates over all subsets in increasing bitmask order. Why is that order automatically valid for dynamic programming?

*Answer:* Every proper subset of S has a smaller bitmask value than S, because it has a subset of S's bits set. So by the time DPsub reaches S, the best plans for all its subsets, including any S1 and S - S1, have already been computed. The cost is that it also visits all the subsets that are not connected and skips them.

**Quiz:** For a 15-relation chain, DPsize's inner loop runs 5,628 times and DPsub's 130,798 times. Why is DPsub so much worse here?
A. DPsub allows cross products
B. Most subsets of a chain are not connected, and DPsub still visits and splits them
C. DPsub sorts its plans by cost
D. DPsize uses memoization and DPsub does not

*Answer:* B. Most subsets of a chain are not connected, and DPsub still visits and splits them. A 15-chain has only 120 connected subsets out of 32,767. DPsub walks every subset and tries splits of each connected one, most of which produce disconnected halves. DPsize only pairs stored plans, which are always connected.

**Quiz:** What does DPccp need from the relation numbering?
A. A breadth-first numbering from some start node
B. Relations sorted by size
C. Relations sorted by selectivity
D. Nothing: any numbering works

*Answer:* A. A breadth-first numbering from some start node. The duplicate-avoidance rules (grow only to higher-numbered nodes, complements only above min(S1)) are proven correct for a breadth-first numbering of the query graph.

## Lesson 5: Top-down search: Volcano, Cascades and the memo

Bottom-up dynamic programming enumerates join orders directly. A second family of optimizers works top-down from the query, by applying **rules**. Goetz Graefe built this approach in the EXODUS and Volcano optimizer generators (Volcano is the same research system that gave the open/next/close iterator model of the prerequisite course; here the name means its optimizer generator) and then in **Cascades** (IEEE Data Engineering Bulletin, 1995), which the paper says was to serve as the foundation for new optimizers in Tandem's NonStop SQL and Microsoft SQL Server. CockroachDB's optimizer and Apache Calcite's VolcanoPlanner follow the same design.

The central data structure is the **memo**: a compact store of many plans at once. It holds **groups**, each an equivalence class of expressions that produce the same rows (in any order). An expression's children are groups, not concrete plans, so one memo represents every combination of choices.

**Animation: CockroachDB's memo for SELECT * FROM a, b WHERE a.x = b.x**
1. Example from the comments in CockroachDB's memo.go. The normalized query enters as six groups: two scans, two column references, the equality, and the inner join of groups 1 and 2 with filter group 5.
2. Exploration applies the join commutativity rule to G6. The new expression, join of G2 with G1, goes into the same group: it returns the same rows. Nothing below it is copied.
3. Expressions are interned: hashed by operator plus child group ids, so a rule that rediscovers an existing expression is detected in one lookup and dropped (Cascades does the same).

Rules come in two kinds. **Transformation rules** produce logically equivalent expressions: join commutativity (A join B equals B join A), associativity ((A B) C equals A (B C)), pushing a filter below a join. **Implementation rules** turn a logical operator into a physical algorithm: a logical join into a hash join, merge join or nested loop; a logical get into a sequential or index scan.

For joins, commutativity plus associativity can reach every bushy order. If the rules avoid cross products, a memo for an n-relation join ends up with one group per connected subset of relations: the same #csg entries as the DP table. The difference is how the space is explored and pruned.

**Animation: Cascades optimization tasks (Graefe 1995, Figure 1)**
1. Optimization starts with one task: optimize the root group, with a goal of required physical properties (say, sorted on a column) and a cost limit. If the same goal was already solved for that group, the stored answer is reused: that is the memoization.
2. Optimizing an expression applies rules to it. Before a rule like associativity can match, the child groups must be explored, on demand, only for the patterns that rule needs. Volcano instead generated all logical expressions in a first phase.
3. Apply Rule creates new expressions. A new logical expression is optimized with the same goal; a new physical one, such as a hash join, schedules Optimize Inputs.
4. Optimize Inputs optimizes each child group in turn and derives a tighter cost limit for the next child from the best cost found so far. A partial plan that already exceeds the limit is abandoned: branch-and-bound pruning.

Two more Cascades ideas matter in practice.

- **Required physical properties.** A goal includes properties the result must have, such as sort order. A merge join can require its inputs sorted on the join key, and an ORDER BY requires the root sorted. This generalizes the interesting orders of System R that the prerequisite course showed.
- **Enforcers.** Special rules insert operators whose only job is to provide a property, such as a Sort. The optimizer then compares 'already sorted plan' with 'cheapest unsorted plan plus a sort' within the same framework. Calcite models this with RelSubset: the subset of an equivalence class whose expressions share the same physical traits, such as collation.

Bottom-up DP and top-down Cascades search the same space and both rely on memoization; they differ in control. Top-down search knows the goal before it optimizes a subtree, so it can prune with cost limits and only explore groups for patterns that can be used. Bottom-up DP is simpler and very fast for join ordering alone. Rule-based frameworks shine when the optimizer must handle many operator kinds and rewrites uniformly, which is why extensible systems like Calcite adopt them.

> **key:** The memo stores many plans compactly: groups are equivalence classes, children point to groups, and duplicates are found by hashing. Transformation rules add logical alternatives, implementation rules add algorithms, enforcers add properties such as sort order, and cost limits prune top-down.

> **warn:** A memo must only group expressions that are truly equivalent. CockroachDB's comments note that wrongly merging two groups produces invalid plans, while failing to merge equivalent ones only wastes effort: when unsure, separate groups are the safe mistake.

**Quiz:** In a memo, why does adding 'join G2 G1' to group G6 not copy the scans of a and b?
A. Because scans are cached in the buffer pool
B. Because commutativity rules are not applied to scans
C. Because an expression's children are references to groups, which are shared
D. Because the copy happens only at execution time

*Answer:* C. Because an expression's children are references to groups, which are shared. Children are group ids. Every expression in every group can point at the same G1 and G2, so one memo represents all combinations without duplicating subplans.

**Quiz:** A query has ORDER BY x and a merge join on x is possible. How does a Cascades optimizer consider both 'sorted by the merge join' and 'hash join then Sort'?
A. It cannot; it picks one by a fixed rule
B. It always prefers the merge join because it avoids a sort
C. It runs both plans and keeps the faster
D. The root goal requires order on x; the merge join delivers it, and a Sort enforcer can provide it on top of the cheapest unordered plan; costs are compared

*Answer:* D. The root goal requires order on x; the merge join delivers it, and a Sort enforcer can provide it on top of the cheapest unordered plan; costs are compared. Required physical properties travel with the optimization goal, and enforcers give an alternative way to satisfy them. The cheaper of the two is chosen.

## Lesson 6: When DP is too expensive: greedy, randomized and adaptive search

Exhaustive DP is exact but its cost grows with the number of connected subsets, so very large queries need something cheaper. They are not rare: Neumann and Radke (SIGMOD 2018) report business-intelligence workloads where queries with several hundred relations are not uncommon, the Tableau Public query log has queries up to 369 relations, and the largest real query they knew of accessed more than 4,000 relations.

The simplest family is **greedy**. **Greedy Operator Ordering** (GOO), published by Fegaras in 1998, keeps a set of partial join trees, starting with one tree per relation, and repeatedly merges the pair of joinable trees whose join result is smallest, until one tree remains. It builds bushy trees and runs in polynomial time.

**Animation: GOO versus DP on a 4-relation chain**
1. Chain A-B-C-D with selectivities 0.1, 0.001 and 0.0001. Candidate first joins: AB = 50 rows, BC = 100, CD = 1,000. GOO takes the smallest, AB.
2. Next GOO compares (AB) with C, 500 rows, against C with D, 1,000 rows, and takes ABC = 500. Adding D gives the final 50 rows. C_out = 50 + 500 + 50 = 600.
3. The DP optimum starts with the larger BC (100 rows), because adding D shrinks it to BCD = 10 rows; A comes last for the final 50. C_out = 100 + 10 + 50 = 160, a quarter of GOO's.

Greedy is myopic: the smallest next step can lead to a larger result later, while a costlier step can enable a very selective one. Randomized methods instead sample the space: **Quickpick** picks join edges at random until the graph is connected, and Leis et al. used it 10,000 times per query to draw the distribution of random plan costs. PostgreSQL's **GEQO**, covered in the prerequisite course, evolves join orders with a genetic algorithm from 12 FROM items on by default.

How much do heuristics lose? Leis et al. compared exhaustive DP, the best of 1,000 Quickpick plans and GOO on the Join Order Benchmark, recosting each chosen plan with true cardinalities under their C_mm cost model.

**Animation: Plan cost relative to optimal, 95th percentile (Leis et al., Table 3)**
1. Primary-key indexes only, true cardinalities: DP is optimal by definition (1.00); Quickpick-1000 and GOO stay within 1.07x and 1.64x at the 95th percentile.
2. Same setup with PostgreSQL's estimates: DP's 95th percentile is 1.85x and GOO's 2.29x. Estimation errors cost more than the heuristic shortcut does.

With foreign-key indexes as well the spread is wider: with true cardinalities GOO's 95th percentile is 5.77x and Quickpick-1000's 4.72x, versus 1.00 for DP. Leis et al. concluded that exhaustive enumeration of bushy trees is worth it when affordable, and that fast exact algorithms make heuristics necessary only for large queries.

Neumann and Radke's **adaptive optimization** follows that advice with three tiers, instead of one cliff like a fixed GEQO threshold:

1. Under 14 relations, or if the query graph has at most 10,000 connected subsets (counted with a capped enumeration), run exact DP (their DPhyp).
2. Up to 100 relations, **linearized DP**: order the relations with IKKBZ, then run DP only over contiguous runs of that order: O(n^2) table entries instead of exponentially many.
3. Beyond that, build a plan with GOO, then repeatedly re-optimize its most expensive subtrees of up to 100 relations with linearized DP.

**Animation: Adaptive join ordering (Neumann and Radke 2018)**
1. Counting connected subgraphs, stopping as soon as the count passes the budget, is far cheaper than running DP. At 10,000 or fewer, DP is fast and exact whatever the relation count: a 100-relation chain qualifies, a 14-relation clique does not.
2. Linearized DP only considers sub-plans that are contiguous runs of one relation order, so the table has O(n^2) entries. IKKBZ provides that order: it finds the optimal left-deep tree for acyclic graphs under ASI cost functions such as C_out.
3. If the optimal tree is linear (left-deep, right-deep or zig-zag), linearized DP still finds it, so star queries stay optimal. For huge queries, GOO's plan is the starting point and DP repairs up to 100-relation pieces of it.

**IKKBZ** (Ibaraki and Kameda 1984; Krishnamurthy, Boral and Zaniolo 1986) deserves a sentence. For an acyclic query graph and a cost function with the **adjacent sequence interchange** (ASI) property, such as C_out, every join gets a **rank**, a cost-to-benefit ratio computed from its size and selectivity. Sorting joins by rank, while respecting the order the tree imposes, yields the optimal left-deep plan in polynomial time. Its limits are exactly those conditions: acyclic graphs, ASI costs, linear trees only. Neumann and Radke use it only to choose an order, running it on a minimum spanning tree when the graph has cycles.

> **key:** Heuristics trade plan quality for planning time. GOO greedily merges the pair with the smallest result; random sampling and genetic search explore broadly but blindly. The modern recipe is adaptive: exact DP when the connected-subset count is affordable, a restricted DP over a good linear order when not, and greedy plus local DP only for giant queries.

**Predict:** GOO picks AB first because it is the smallest result. Would a greedy rule that picks the join with the smallest *selectivity* instead have found the optimal plan in this chain?

*Answer:* Not reliably. The selectivities are 0.1 (A-B), 0.001 (B-C) and 0.0001 (C-D), so min-selectivity picks CD first, which builds 1,000 rows, worse than both AB (50) and BC (100). This min-sel heuristic is among the simplest greedy rules, and Neumann and Radke note its plans can be quite poor. The optimal plan needed BC first, which neither rule chooses.

**Quiz:** A 60-relation query has a chain-shaped graph. Under Neumann and Radke's scheme, which tier optimizes it?
A. Exact DP, since a 60-chain has 1,830 connected subsets, within the 10,000 budget
B. Linearized DP, since it has more than 14 relations
C. GOO, since it is larger than PostgreSQL's GEQO threshold
D. Random sampling

*Answer:* A. Exact DP, since a 60-chain has 1,830 connected subsets, within the 10,000 budget. A chain of n relations has n(n+1)/2 connected subsets: 60 x 61 / 2 = 1,830. That is under the 10,000 budget, so exact DP runs regardless of the relation count.

**Quiz:** Why does linearized DP still find the optimum for star queries?
A. Because stars have no cross products
B. Because stars have few connected subsets
C. Because the optimal plan of a star query is inherently linear, and linearized DP is optimal whenever the optimal tree is linear and the order comes from IKKBZ
D. Because GOO is optimal for stars

*Answer:* C. Because the optimal plan of a star query is inherently linear, and linearized DP is optimal whenever the optimal tree is linear and the order comes from IKKBZ. Every join in a star involves the fact table, so plans are linear. Neumann and Radke show that with the IKKBZ order, linearized DP is guaranteed optimal when the optimal tree is left-deep, right-deep or zig-zag.

## Lesson 7: Estimating join sizes: the four assumptions and how they break

Every number in lesson 2 came from one formula: multiply table sizes by selectivities. Real estimators work the same way and rest on a short list of assumptions. Microsoft's documentation states the four behind SQL Server's original 1998 estimator, and they describe most systems:

- **Independence**: predicates on different columns are unrelated, so selectivities multiply.
- **Uniformity**: distinct values are spread evenly and are equally frequent (within each histogram bucket).
- **Containment**: users query for data that exists; an equality join is estimated by combining the two columns' histograms after each side's filters.
- **Inclusion**: for column = constant, the constant is assumed to exist in the column.

Containment gives the join formula the prerequisite course showed. PostgreSQL's selfuncs.c explains it: a non-null row of relation 1 joins with either zero or about N2 / nd2 rows of relation 2, where nd2 is the number of distinct join values there, so the selectivity is at most 1 / nd2; by symmetry also at most 1 / nd1. PostgreSQL takes the smaller bound, 1 / max(nd1, nd2), assuming most rows of the side with fewer distinct values do find partners.

$$
\mathit{sel}(R.a = S.b) = \frac{(1 - \mathit{null}_R)(1 - \mathit{null}_S)}{\max(nd_R,\ nd_S)}
$$

Now watch each assumption fail on the shop database from lesson 1, where every fifth customer lives in country 1 and orders are paid in the customer's currency (countries 1 to 20 use EUR). The query asks for EUR orders by customers in country `c1`:

```
SELECT count(*) FROM orders o
JOIN customer c ON c.id = o.customer_id
JOIN country  k ON k.id = c.country_id
WHERE k.name = 'c1' AND o.currency = 'EUR';
```

**Animation: Estimated vs actual rows at each step (PostgreSQL 17)**
1. One country passes the filter: estimate 1, actual 1. Base-table estimates are usually good; the trouble starts at joins.
2. Joining customers: the planner knows country 1 is common, but not that the name c1 picks country 1, so it falls back to the average: 100,000 customers / 200 countries = 500 (uniformity). Actual: 20,000, a 40x underestimate.
3. Joining orders: about 500 customers x 10 orders each x P(EUR) 0.2748 gives 1,374. Actual: 200,000, since every order of a EUR-country customer is in EUR. 146x off; the estimates nearly vanish at this scale.

The second error is a **join-crossing correlation**, the term Leis et al. use for correlated predicates on columns of different tables connected by joins. Within one table, extended statistics or samples can catch correlation. Across a join, the filter on `country.name` and the filter on `orders.currency` live in different tables, so the planner multiplies their selectivities as if they were unrelated. Leis et al. give a real example from IMDB: actors born in Paris are likely to play in French movies. They found no tested system detected join-crossing correlations.

SQL Server changed its assumptions with the CE 120 estimator. Predicates on the same table are now assumed partially correlated and combined by a variant of **exponential backoff**: selectivities are sorted from most to least selective and each later one counts for less, a documented damping factor. A join is estimated from the base tables' histograms and the filters' selectivities are then multiplied in, so filters on different tables are still treated as unrelated.

```
Aggregate  (rows=1) (actual rows=1)
  ->  Nested Loop  (rows=1374) (actual rows=200000)
        ->  Nested Loop  (rows=500) (actual rows=20000)
              ->  Seq Scan on country k  (rows=1) (actual rows=1)
                    Filter: (name = 'c1'::text)
              ->  Bitmap Heap Scan on customer c  (rows=621) (actual rows=20000)
        ->  Index Scan using orders_customer_id_idx on orders o
              (rows=3) (actual rows=10 loops=20000)
              Filter: (currency = 'EUR'::text)
```
*EXPLAIN ANALYZE on our PostgreSQL 17 copy (costs trimmed). The plan is index nested loops all the way, chosen because the estimates promised few rows.*

Errors compound because each join multiplies the previous estimate by another factor. If every join's selectivity is off by a factor f in the same direction, k joins are off by f^k. Leis et al. measured the effect over more than 100,000 estimates on the Join Order Benchmark: for PostgreSQL, 16% of estimates were off by a factor of 10 or more with one join, 32% with two and 52% with three. They also found all tested systems tend to **underestimate** multi-join results: real intermediate results shrink less than independence predicts, and one commercial system often estimated 1 row once a query had more than two joins.

**Animation: How a per-join error factor compounds**
1. With a modest 3x error per join, the estimate is off by 9x after two joins, 27x after three and over 6,000x after eight.
2. A 10x error per join, like the 40x and 146x steps above, puts eight joins eight orders of magnitude off. The y axis is logarithmic.
3. Even 1.5x per join passes 10x by the sixth join. Simplified: real errors vary per join and can partly cancel, which is why Leis et al. see a spread rather than one curve.

Leis et al. also observed how brittle estimation is: in PostgreSQL, the same simple 2-join query got estimates of 3, 9, 128 or 310 rows (true answer 2,600) depending only on the order of relations in FROM and of predicates in WHERE. Some estimators soften independence with a **damping factor** that pushes combined selectivities up as more predicates are combined; Leis et al. speculate that the best estimator in their study did something like this, since its medians were much closer to the truth.

> **key:** Join estimates rest on independence, uniformity, containment and inclusion. Skewed keys break uniformity, correlated filters across tables break independence, and each join multiplies the error. Underestimates dominate, and they are the dangerous direction, because they make risky plans look cheap.

**Quiz:** The planner estimated 500 customers for country c1 but 20,000 arrived. Which assumption failed?
A. Inclusion: the value c1 did not exist
B. Uniformity: it assumed customers are spread evenly over countries
C. Containment: some customers have no country
D. Independence between currency and country

*Answer:* B. Uniformity: it assumed customers are spread evenly over countries. Without per-value statistics flowing through the join, the planner assumes each country has 100,000 / 200 customers. Country 1 holds 20% of them. Filtering on the key directly, country_id = 1, would let the per-value statistics apply. The later 146x error at the orders step adds the independence failure on top.

**Quiz:** Every join in a 5-join query underestimates by 4x. Roughly how far off is the final estimate?
A. 1,024x
B. 20x
C. 4x
D. It averages out to 1x

*Answer:* A. 1,024x. Errors in the same direction multiply: 4^5 = 1,024. They only cancel if they point in opposite directions, which is why systematic underestimation is so harmful.

## Lesson 8: The q-error: measuring estimates by what they do to plans

How should an estimation error be measured? If the truth is 100 rows, is an estimate of 10 as bad as an estimate of 1,000? For planning, yes: what matters is the ratio, because costs scale with row counts. Moerkotte, Neumann and Steidl (VLDB 2009) formalized this as the **q-error**: the factor by which an estimate differs from the truth, in whichever direction.

$$
q(\hat{c}, c) = \max\left(\frac{\hat{c}}{c},\ \frac{c}{\hat{c}}\right) \geq 1, \qquad q(10, 100) = q(1000, 100) = 10
$$
*A perfect estimate has q-error 1. Absolute or squared differences would call 1,000 vs 100 much worse than 10 vs 100; the q-error treats them alike.*

In lesson 7's query the customer step had q-error 20,000 / 500 = 40 and the final step 200,000 / 1,374 = 145.6. Leis et al. report the q-error of 629 base-table selections in the Join Order Benchmark: the median is close to 1 for all systems, but every system has some large misestimates, and systems that evaluate predicates on a sample (HyPer keeps 1,000 random rows per table) handle even LIKE predicates well.

The q-error's main virtue is a theorem. Let q be the largest q-error over **all** intermediate results of a query. Moerkotte et al. prove that if the cost function is a polynomial of degree two with non-negative coefficients in the input sizes (true for their sort-merge and grace hash join cost formulas), the plan chosen with the estimates costs at most $q^4$ times the optimal plan. The proof needs no independence assumption: only that every estimate is within a factor q.

$$
C(\hat{P}) \le q^2\,\hat{C}(\hat{P}) \le q^2\,\hat{C}(P) \le q^4\,C(P)
$$
*P is the true optimum and P-hat the plan optimal under estimated costs C-hat. Step 1 and 3: a degree-2 cost changes by at most q^2 when sizes change by q. Step 2: P-hat is optimal under C-hat.*

The same argument with a cost that is **linear** in the sizes, such as C_out, gives a tighter bound of $q^2$: each step loses at most one factor of q. So with a q-error of 2 everywhere, the chosen plan costs at most 4 times the optimum under C_out. The bound does not depend on the number of relations, but q itself tends to grow with the number of joins, as lesson 7 showed.

The bound is a worst case. We tested it with our lab planner: multiply every intermediate estimate by a random factor between 1/q and q, plan with DPccp under C_out, and recost the chosen plan with true sizes, 2,000 times per setting.

**Animation: Worst chosen plan / optimal over 2,000 random misestimates (C_out)**
1. Lesson 2's chain: with estimates within 2x or 10x, the planner always picked the optimal plan (ratio 1.00). At q = 100 the worst choice cost 100.8 times the optimum, against a bound of 10,000.
2. Lesson 6's trap chain: within 2x the planner is still always right; at q = 10 the worst plan is 6.88x the optimum. That is also the worst plan that exists for this query, so q = 100 cannot do more harm.

Two caveats. First, the theorem needs the error bounded on every intermediate result, including the ones the optimizer only considers, not just those in the chosen plan. Second, not all errors matter equally: an error on a sub-plan that no good plan uses is harmless. Han et al.'s benchmark of cardinality estimators inside PostgreSQL (2021) found that q-error does not distinguish the importance of different sub-plan queries, and proposed **P-Error**, which measures the cost of the plan an estimator leads to, as a better predictor of end-to-end performance.

> **key:** The q-error is max(estimate/truth, truth/estimate). If every intermediate result is within factor q, the chosen plan is within q^4 of optimal for degree-2 costs and within q^2 for linear costs like C_out. Small errors provably cannot cause large regressions; large ones on the wrong sub-plans can.

> **warn:** A low average q-error can hide disasters: a single 1,000x underestimate on the one sub-plan that tempts the optimizer into a nested loop matters more than many small errors on irrelevant sub-plans.

**Quiz:** The true size is 2,000 rows. Which estimate has the larger q-error: 250 or 12,000?
A. They are equal
B. 12,000 (q = 6)
C. 250 (q = 8)
D. 12,000, because it is further away in absolute terms

*Answer:* C. 250 (q = 8). q(250, 2000) = 2000/250 = 8 and q(12000, 2000) = 6. The q-error is symmetric in ratio, not in difference, so the underestimate is worse here.

**Quiz:** Every intermediate estimate of a query is within a factor 3 of the truth and the optimizer minimizes C_out. What is the most the chosen plan can cost relative to the optimum?
A. 3x
B. It depends on the number of joins
C. 81x
D. 9x

*Answer:* D. 9x. For a cost linear in the sizes, C(P-hat) is at most q x C-hat(P-hat), at most q x C-hat(P), at most q^2 x C(P): 3^2 = 9. The q^4 = 81 bound applies to degree-2 cost functions.

## Lesson 9: Sampling for estimates: table samples and index-based join sampling

Histograms summarize each column separately, so they cannot see correlations they were not built for. A **sample** keeps whole rows, so any predicate, however correlated or complicated, can simply be evaluated on it. Leis et al. found that systems keeping table samples (HyPer with 1,000 random rows per table, and presumably one commercial system) estimated single-table selections almost perfectly, even correlated ones.

Joins are harder. The naive approach joins independent random samples of each table. Leis et al. (CIDR 2017) show why that fails: for a key/foreign-key join A to B, getting n result rows in expectation needs about $\sqrt{n\,|A|}$ sampled rows from each side.

$$
\sqrt{n\,|A|} = \sqrt{1000 \cdot 10^{7}} = 10^{5}
$$
*To keep 1,000 rows after joining with a 10-million-row key table, sample about 100,000 rows from each side. Each further join shrinks the sample again.*

**Index-based join sampling** avoids that. Take a random sample of A, then use an existing index on B's join column to find the actual partners of the sampled rows. The partners of a uniform sample of A are a uniform (though clustered) sample of A joined with B, so the sample stays useful after every join. To keep it from growing, the operator first counts the matches of each sampled row (cheap with a hash index, or a B-tree that can count), then draws n of all those matches at random.

The estimate for each step is the previous estimate times the average number of matches per sampled row; predicates on the new table are evaluated directly on the sampled rows.

**Animation: Index-based join sampling, one step (after Leis et al., Figure 2)**
1. A sample of 4 rows from A. For each, the index on B's join column is asked only for the number of matching rows: 6, 1, 3 and 5. No join is materialized yet.
2. There are 15 candidate joined rows. The estimate of the join grows by 15 / 4 = 3.75 matches per sampled row: est(A join B) = est(A) x 3.75.
3. Draw 4 of the 15 candidates at random, without replacement, and fetch only those. The sample for the next join stays at the target size however many partners there are.

```
country 1 -> customers -> orders, filters applied to sampled orders

EUR                  true 200000  independence  1400
  samples n=10, 100, 1000 (3 runs each):
  [200000, 200000, 200000, 200000, 200000, 200000, 200000, 200000, 200000]
EUR and amount < 50  true  10090  independence    70
  [60000, 0, 0, 14000, 6000, 20000, 10800, 12400, 11200]
EUR and amount < 2   true    422  independence     3
  [0, 0, 0, 2000, 0, 0, 400, 800, 0]
```
*Output of our sampling.py, which rebuilds lesson 7's data in Python (amount is random from 0 to 999) and samples through hash indexes. The independence column mimics a histogram-based estimator.*

The output shows both sides of sampling. The join-crossing correlation that fooled independence by 146x is captured exactly: every sampled order of a country-1 customer is in EUR. With an extra 5% filter, n = 10 swings from 0 to 60,000, while n = 1,000 lands within 25% of the true 10,090. With a 0.2% filter, most samples contain no qualifying row at all and estimate 0, even though 422 rows qualify. This **empty-sample problem** is a known weakness. It is one motivation for learned estimators such as MSCN (multi-set convolutional network, Kipf et al.), a neural network that builds on sampling-based estimation and targets exactly the cases where no sampled row qualifies and where joins are correlated.

Which intermediate results should be sampled? A query with 13 joins in the Join Order Benchmark has 1,517 to 2,032 intermediate results, so sampling all of them is too slow; Leis et al. set a budget (for example 100,000 index lookups) and fall back to traditional estimates afterwards.

The order matters. If you sample greedily along one join path, the optimizer gets accurate (large) numbers for some sub-plans and traditional (under-)estimates for the rest, and then flees toward the underestimated ones because they look cheap. Markl et al. (VLDB 2005) called this **fleeing from knowledge to ignorance**: extra accurate information can make plans worse. Leis et al. instead sample bottom-up, all 2-way joins, then 3-way joins, so a budget cut leaves only the larger sub-plans estimated the old way.

> **key:** Samples capture correlations, including join-crossing ones, that independent histograms miss. Index-based join sampling keeps a fixed-size sample through each join by following indexes. Its limits are sampling cost, variance for selective predicates, and empty samples; partial knowledge must be added carefully or the optimizer flees to the estimates it knows least.

**Predict:** The sample estimate for 'EUR and amount < 2' was 0 in six of nine runs. If an optimizer injected that 0 (clamped to 1 row) into planning, which plan risk from earlier lessons appears?

*Answer:* A 1-row estimate makes a nested loop or a plan that does work per outer row look almost free, while 422 rows really arrive, and more after later joins. This is the same underestimate-driven risk as with histograms. Practical systems treat 'no sampled row qualified' specially, for example by falling back to traditional estimation or to a bound based on the sample size, instead of trusting a 0.

**Quiz:** Why does joining independent random samples of A and B give so few result rows for a key/foreign-key join?
A. Because a sampled B row's partner in A is unlikely to have been sampled too, so the expected output shrinks with the product of the sampling rates
B. Because random samples break the foreign keys
C. Because indexes cannot be used on samples
D. Because samples are taken before filters are applied

*Answer:* A. Because a sampled B row's partner in A is unlikely to have been sampled too, so the expected output shrinks with the product of the sampling rates. Each B row has one partner in A, which is in A's sample with probability equal to A's sampling rate. Output rows need both sides sampled, hence the square-root sample sizes.

**Quiz:** With a small budget, why sample all 2-way joins before any 3-way join?
A. Because 2-way joins are cheaper to execute
B. Because 3-way joins cannot be sampled with indexes
C. To avoid mixing accurate estimates for some sub-plans with underestimates for comparable ones, which would push the optimizer toward the underestimated sub-plans
D. Because 2-way estimates are never needed afterwards

*Answer:* C. To avoid mixing accurate estimates for some sub-plans with underestimates for comparable ones, which would push the optimizer toward the underestimated sub-plans. Leis et al. warn that the greedy alternative causes what Markl et al. named 'fleeing from knowledge to ignorance'. Bottom-up sampling keeps comparable sub-plans estimated the same way.

## Lesson 10: Cost models in practice: constants, calibration and the network

A cost model turns row counts into one number per plan. PostgreSQL's costs are in abstract units, relative to one sequential page read: `seq_page_cost` 1.0, `random_page_cost` 4.0, `cpu_tuple_cost` 0.01, `cpu_index_tuple_cost` 0.005 and `cpu_operator_cost` 0.0025, as the prerequisite course showed when it rebuilt EXPLAIN's numbers. Leis et al. note the cost model is over 4,000 lines of C and that its defaults imply processing a tuple is 400 times cheaper than reading it from a page: 4.0 / 0.01.

Those ratios were chosen for disks. On a server where the data fits in memory, page access still has some buffer-manager cost, but the gap to CPU work shrinks a lot, so the model overweights I/O.

Leis et al. tested what that costs, on PostgreSQL 9.4 in 2015; the default constants are unchanged today. With true row counts injected, PostgreSQL's cost predicted runtime with a median error of 38% under a fitted linear model. Multiplying the CPU cost parameters by 50, a main-memory tuning, cut the median error to 30%. In runtime terms (geometric mean over all queries, true cardinalities): the tuned model made queries 41% faster than the default model, and the trivial C_mm from lesson 2, which only counts tuples, made them 34% faster.

The headline is the comparison: switching from estimated to true cardinalities helped far more than any cost model change. CockroachDB's documentation says the same in one line: the most important factor in determining the quality of a plan is cardinality.

**Animation: Cost model changes, measured with true cardinalities (Leis et al.)**
1. Median error of predicted versus actual runtime: 38% for PostgreSQL's default model, 30% after multiplying the CPU constants by 50 for main memory.
2. Runtime gain over the default model, geometric mean: 41% for the tuned model, 34% for the trivial C_mm. Useful, but small next to estimates, which in the same paper caused timeouts and slowdowns above 10x.

Calibrating the constants per machine is possible: PostgreSQL lets you set the page costs per tablespace and all of them per session, and research systems fit them with microbenchmarks or learned models. The gain is real but bounded, because a perfectly calibrated model still multiplies wrong row counts.

In distributed engines the cost that dominates is often the **network**. A join of a big table R with a smaller S can **broadcast** S to every worker (each worker then joins its local part of R with a full copy of S) or **shuffle** both sides by the join key so matching rows meet on one worker.

**Animation: Broadcast versus shuffle: bytes sent over the network (simplified)**
1. Simplified model: broadcasting sends S to each of w workers; shuffling moves every row of R and S once. With 20 workers and a 50 GB (51,200 MB) R, broadcast is cheaper until S reaches R/(w-1), about 2.6 GB.
2. With 200 workers the break-even drops to about 257 MB: broadcast traffic grows with the cluster. Each worker must also hold all of S in memory, which this curve ignores.
3. That memory limit is why engines broadcast conservatively. Spark broadcasts a table automatically only if its size estimate is under spark.sql.autoBroadcastJoinThreshold, 10 MB by default, far below these network break-evens.

Real distributed cost models also count partitioning that already exists (a table already partitioned on the join key needs no shuffle), skew (one worker receiving most rows of a hot key), and memory per worker. Each term again depends on a size estimate, which is why lesson 13's runtime re-planning matters so much for distributed engines: a 10 MB threshold applied to a wrong estimate can broadcast a table that does not fit.

> **key:** Cost constants encode a hardware model. Tuning them helps, but Leis et al. found the gain small next to fixing cardinalities, and a simple tuple-counting model came close to a carefully tuned one. In distributed engines the network and memory terms dominate, and broadcast decisions hinge on one size estimate.

**Quiz:** A PostgreSQL database fits entirely in RAM. Which change to the default cost constants matches Leis et al.'s main-memory tuning?
A. Raise random_page_cost from 4 to 40
B. Make CPU costs relatively larger compared with page costs, as their CPU parameters x 50 did
C. Set all costs to zero
D. Lower cpu_tuple_cost to 0.0001

*Answer:* B. Make CPU costs relatively larger compared with page costs, as their CPU parameters x 50 did. In memory, reading a page is not 400 times dearer than processing a tuple. Increasing the CPU constants (or equivalently lowering the page costs) narrows that ratio; Leis et al. multiplied the CPU parameters by 50.

**Quiz:** With 100 workers and a 51,200 MB big table, at roughly what size of S does shuffling become cheaper than broadcasting in the simplified model?
A. About 517 MB
B. About 10 MB
C. About 5 GB
D. Never

*Answer:* A. About 517 MB. Break-even where w x S = R + S, so S = R/(w-1) = 51,200/99, about 517 MB. Real systems broadcast far smaller tables than this because every worker must also hold S in memory.

## Lesson 11: Choosing robustly: when the cheapest-looking plan is a bad bet

A cost-based optimizer picks the plan with the lowest estimated cost, full stop. Leis et al. show why that is risky with one example: if a nested-loop join is estimated at 1,000,000 and a hash join at 1,000,001, PostgreSQL always picks the nested loop, even when an equality predicate would allow hashing.

The two choices are not equally risky. A plain nested loop (no index on the inner side) does work proportional to outer rows times inner rows; a hash join does work proportional to outer plus inner rows. If the outer input really has one row, the nested loop saves almost nothing. If it has ten thousand, the nested loop is ten thousand times slower.

**Animation: Inner-side work as the true outer row count grows (toy units)**
1. Toy model from the prerequisite course's lab: one unit per row read, built or probed, 3 per index lookup. At the estimated 1 outer row, the nested loop costs 100,000 and the hash join 100,001: the nested loop wins by one unit.
2. If 1,000 rows really arrive, the nested loop costs 100 million units against 101,000 for the hash join: about 990 times worse. The possible gain was 1 unit; the possible loss is unbounded.
3. An index nested loop is different: it pays per outer row but never rescans the inner side, so it degrades gracefully. Leis et al. kept index nested loops and banned only the plain kind.

Leis et al. found that most PostgreSQL queries that timed out on the Join Order Benchmark had exactly this shape: a nested-loop join without an index lookup, introduced because of a very low cardinality estimate. They disabled non-index nested loops and reran everything with PostgreSQL's own estimates: no more timeouts, and none of the queries got slower.

The remaining slow queries mostly had a hash join whose build side was underestimated. PostgreSQL up to 9.4 sized its hash table from the estimate, so an underestimate produced long collision chains; 9.5 resizes the table at runtime from the rows actually inserted. With both fixes, fewer than 4% of queries were more than 2x slower than with true cardinalities.

**Animation: Share of random plans within 1.5x of the optimum (Leis et al.)**
1. Leis et al. drew 10,000 random plans per query with Quickpick. Without indexes, 44% of them cost at most 1.5x the optimum: many plans are good, so a misestimate rarely lands far off.
2. With primary-key indexes, 39%. With foreign-key indexes too, only 4%: good plans become rare, and the average worst-to-best ratio jumps from 115x to 48,120x.

The general lesson the paper draws: being purely cost-based, without accounting for the uncertainty of estimates and the asymptotic complexity of each algorithm, can produce very bad plans. Algorithms that rarely give a large benefit over robust ones should not be chosen, and operators should set their parameters (like hash table size) at runtime instead of from estimates. They also suggest optimizers could hedge their bets by considering the distribution of an estimate rather than its single value.

Memory makes things more forgiving. With all data cached, Leis et al. measured that a hash join beats an index nested loop by at most 5x in PostgreSQL and 2x in HyPer, so picking the index nested loop wrongly is never disastrous there. Random disk I/O would make that factor much larger.

More access paths make the optimizer's job harder, not easier. Leis et al. compared three physical designs on the Join Order Benchmark:

- Random plans' worst-to-best cost ratio averaged 101x with no indexes, 115x with primary-key indexes and 48,120x with primary- and foreign-key indexes.
- The share of plans within 1.5x of the optimum fell from 44% to 39% to 4%.
- With foreign-key indexes, 40% of queries ran at least 2x slower with PostgreSQL's estimates than with true ones.

Overall performance still improves with good indexes; it is the penalty for a wrong estimate that grows, because the good plans become rarer and sharper.

> **key:** Estimates are uncertain, so a plan should be judged by its downside as well as its expected cost. Prefer algorithms that degrade gracefully (hash joins, index nested loops) over ones whose cost multiplies when inputs grow (plain nested loops), and let operators size themselves at runtime.

> **warn:** Do not read 'disable nested loops' as a universal setting. Leis et al. disabled only nested loops without an index, in an experiment; production fixes usually target the estimate or the one query, as lesson 14 shows.

**Predict:** An optimizer estimates 2 outer rows for a join whose inner side has 50,000 rows and no usable index. A plain nested loop is estimated at 100,000 units, a hash join at 50,002. Which does a purely cost-based optimizer choose, and what happens if 5,000 rows really arrive?

*Answer:* It chooses the hash join here, since 50,002 is less than 100,000, and the hash join stays cheap: 55,000 units for 5,000 rows. Flip the estimate to 1 row and the nested loop wins by 1 unit; with 5,000 real rows it would then cost 250 million units, about 4,500 times the hash join's 55,000. The decision rests on whether the estimate is 1 or 2, a difference no estimator can be trusted with.

**Quiz:** Why did disabling non-index nested loops remove the timeouts without making any query slower in Leis et al.'s experiment?
A. Because nested loops are always slower than hash joins
B. Because PostgreSQL's nested loop implementation had a bug
C. Because their upside when estimates are right is tiny, while underestimates made them catastrophically slow
D. Because the benchmark had no small tables

*Answer:* C. Because their upside when estimates are right is tiny, while underestimates made them catastrophically slow. When a plain nested loop is right, it saves very little over a hash join; when the outer side is underestimated, it multiplies the inner side's cost. Removing a high-risk, low-reward option cost nothing on that workload.

**Quiz:** Adding foreign-key indexes made 40% of queries at least 2x slower than with true cardinalities. What does that show?
A. Indexes slow down queries
B. The optimizer ignores indexes
C. Foreign keys are estimated badly
D. More access paths create more plans whose quality depends on estimates, so the same estimation errors cost more

*Answer:* D. More access paths create more plans whose quality depends on estimates, so the same estimation errors cost more. Overall performance rises with the indexes, but good plans become rare (4% within 1.5x of optimal), so a misestimate is likelier to pick a bad one. The paper stresses this does not mean indexes hurt.

## Lesson 12: Cached plans and parameters: custom, generic and sniffed plans

Planning a join of many tables can take longer than running it, so applications reuse plans through prepared statements: parse and plan once, execute many times with different parameter values. The catch is that the best plan can depend on the value. A filter on status matches 1,000 rows for one value and 999,000 for another.

We built a `ticket` table in PostgreSQL 17: 1,000,000 rows, 999,000 with status 'closed' and 1,000 'open', with an index on status. ANALYZE knows the column has 2 distinct values and records both frequencies.

PostgreSQL's PREPARE documentation describes the rule. A **custom plan** is made for each execution with the actual values; a **generic plan** is made once with the parameter value unknown. In the default `plan_cache_mode = auto`, the first five executions use custom plans and their average estimated cost is recorded. Then a generic plan is built, and later executions use it if its estimated cost is below that average.

The source, plancache.c, adds one detail: each custom plan's cost includes a charge for planning itself, `1000 * cpu_operator_cost * (relations + 1)`, which is 1000 x 0.0025 x 2 = 5 units for this one-table query. For an unknown parameter, selfuncs.c estimates the selectivity as 1 / (number of distinct values), here 1/2: 500,000 rows.

**Animation: Which plan each EXECUTE uses (plan_cache_mode = auto)**
1. Executions 1 to 5 with 'closed': a custom plan each time, a sequential scan with estimated cost 20,402.84, plus 5 for planning: average 20,407.84.
2. Execution 6: the generic plan assumes the parameter matches half the rows and picks an index scan with cost 14,493.14 (pg_stats shows a correlation of 0.997 between status order and table order). That is below 20,407.84, so the generic plan is adopted.
3. From now on every execution reuses the generic index scan, whatever the value: 'closed' and 'open' alike. No more planning, and no more knowledge of the value.

```
PREPARE q(text) AS SELECT sum(amount) FROM ticket WHERE status = $1;
EXECUTE q('closed');   -- six times
SELECT generic_plans, custom_plans FROM pg_prepared_statements;
  1 | 5

EXPLAIN ANALYZE EXECUTE q('open');
  Index Scan using ticket_status_idx on ticket
    (cost=0.42..13243.13 rows=500000) (actual rows=1000)
    Index Cond: (status = $1)

EXPLAIN ANALYZE EXECUTE q('closed');      -- generic plan
  Index Scan using ticket_status_idx ... (actual rows=999000)
  Execution Time: 104.104 ms
SET plan_cache_mode = force_custom_plan;
EXPLAIN ANALYZE EXECUTE q('closed');      -- custom plan
  Seq Scan on ticket (cost=0.00..17906.00 rows=998733)
  Execution Time: 87.021 ms
```
*Real output, trimmed. A parameter symbol in the plan instead of a value marks a generic plan. Three runs each: generic 100.4 to 104.1 ms, custom 86.6 to 89.2 ms.*

The damage here is mild: the generic index scan is about 19% slower for 'closed' than the custom sequential scan, because the index happens to follow the table's physical order. Two things are worth noticing anyway. The generic plan estimated 500,000 rows for 'open', where 1,000 arrive: a 500x error that would mislead every join above this scan in a bigger query. And the decision to switch was made by comparing costs that were never validated against real runtimes.

The fixes are blunt but simple: `plan_cache_mode = force_custom_plan` for statements whose best plan depends on the value (paying planning time on every execution), or `force_generic_plan` when the generic plan is known to be fine and planning is the bottleneck.

SQL Server faces the same problem under the name **parameter sensitivity**, or **parameter sniffing**: when a stored procedure, `sp_executesql` batch or prepared query is compiled, the engine sniffs the current parameter values and optimizes for them, then caches that plan for later calls with different values. Workarounds include `OPTION (RECOMPILE)`, which plans each execution with the actual values.

SQL Server 2022 added **Parameter Sensitive Plan (PSP) optimization** (database compatibility level 160): at compile time it uses histograms to pick up to three at-risk predicates, builds a **dispatcher plan** that buckets each predicate's runtime cardinality into low, medium and high ranges, and keeps a separate cached plan, a **query variant**, per bucket.

**Animation: SQL Server PSP: one dispatcher, several cached variants**
1. The dispatcher evaluates the predicate's cardinality for the runtime value against boundaries computed from the column histogram at compile time.
2. A rare value lands in the low range and runs a plan compiled for few rows, such as index seeks and nested loops.
3. A common value lands in the high range and gets its own plan, compiled for many rows. Each variant is cached separately, so neither value is stuck with the other's plan.

> **key:** A cached plan freezes one set of estimates. PostgreSQL tries five custom plans and then switches to a generic plan if its estimated cost is below their average; SQL Server compiles for the first sniffed values, or with PSP keeps a variant per cardinality range. When the best plan depends on the value, force per-execution planning or make the plan choice value-aware.

**Quiz:** In plan_cache_mode = auto, why can the generic plan be chosen even when it is worse for some values?
A. Because the decision compares the generic plan's estimated cost with the average estimated cost of five custom plans, not with each value's best plan
B. Because PostgreSQL never compares plans
C. Because generic plans are always cheaper to execute
D. Because the first execution's plan is always kept

*Answer:* A. Because the decision compares the generic plan's estimated cost with the average estimated cost of five custom plans, not with each value's best plan. The rule averages estimated costs. A generic plan that is cheaper than that average on paper wins, even if it is slower than the custom plan for particular values, and its estimate for the parameter ignores which value arrives.

**Quiz:** With PostgreSQL defaults, what planning charge is added to each custom plan whose range table has 3 entries (for example, three tables listed in FROM with commas)?
A. 0: planning cost is not modelled
B. 3 units
C. 1000 x 0.0025 x (3 + 1) = 10 units
D. 1000 units

*Answer:* C. 1000 x 0.0025 x (3 + 1) = 10 units. plancache.c adds 1000 x cpu_operator_cost x (range-table entries + 1). With cpu_operator_cost 0.0025 and 3 entries: 1000 x 0.0025 x 4 = 10. Explicit JOIN syntax can add join entries to the range table.

## Lesson 13: Deciding at runtime: adaptive joins and Spark's AQE

If estimates are unreliable, one answer is to postpone decisions until real row counts are known. Four levels of this exist in real systems:

1. **Operators that size themselves**: PostgreSQL's hash join grows its hash table as rows arrive (since 9.5, per Leis et al.) and doubles its batch count when memory runs out, as the prerequisite course showed.
2. **Operators that choose their algorithm**: SQL Server's adaptive join picks hash join or nested loop after reading its first input.
3. **Re-planning between stages**: Spark's Adaptive Query Execution re-optimizes the rest of the plan using statistics from stages that already ran.
4. **Feedback across executions**: SQL Server 2022's cardinality estimation feedback compares estimated and actual rows of a repeating query, tries a different model assumption (correlation, join containment or row goal) on a later run, and keeps it as a Query Store hint only if the query got faster.

SQL Server's **batch mode adaptive join** starts like a hash join, reading the build input. (Batch mode is SQL Server's vectorized execution, which hands a batch of rows to each operator call instead of one row; it is enabled by a columnstore index or by batch mode on rowstore.) The optimizer has precomputed a **threshold**: the row count where the estimated costs of a hash join and an indexed nested loop cross. If the build input stays below the threshold, the operator switches to a nested loop that probes an index on the other table, reusing the rows already read; at or above it, the hash join continues.

Microsoft's example joins order facts with stock items for one quantity value. The threshold is 78 rows. With `Quantity = 360`, 336 rows qualify, so the hash join runs. With `Quantity = 361`, one row qualifies, so the plan switches to the nested loop and an index seek. The same cached plan serves both, without recompiling.

**Animation: Where the adaptive join threshold comes from (simplified)**
1. Simplified costs: a hash join pays a fixed amount (scanning and hashing the other side) plus a little per row; a nested loop pays an index seek per row. With these made-up constants the lines cross at 78 rows, the threshold in Microsoft's example.
2. Below the crossing the nested loop is cheaper, above it the hash join. The adaptive join waits until it has counted the build rows, then takes the cheaper side of the crossing for the actual count.
3. If the fixed hash cost were larger, the threshold would move right. The optimizer computes it from its cost model at compile time; only the row count is learned at runtime.

Adaptive joins have conditions and costs. Microsoft lists them: the database compatibility level must be 140 or higher, the statement must be a SELECT, the join must be executable as both an indexed nested loop and a hash join, the hash join must run in batch mode, and both alternatives must share the same outer input. Memory is requested as if for a hash join even when the nested loop is used, and the build phase blocks where a nested loop would stream.

Spark SQL's **Adaptive Query Execution** (AQE), enabled by default since Spark 3.2.0, works at a coarser grain. A Spark query runs as stages separated by shuffles. When a stage finishes, its exact output sizes are known, and AQE re-optimizes the remaining plan with these runtime statistics. The documentation lists the main rewrites:

- **Coalescing post-shuffle partitions**: merge many small shuffle partitions toward an advisory size (64 MB by default), so the initial partition count need not be tuned.
- **Converting sort-merge join to broadcast hash join** when a side's runtime size falls under the adaptive broadcast threshold (by default the same as `spark.sql.autoBroadcastJoinThreshold`, 10 MB), and, if a per-partition limit is configured, to shuffled hash join when all partitions fit under it.
- **Skew join handling**: split oversized partitions of a sort-merge join into smaller tasks, replicating the matching side as needed.

**Animation: AQE switches a join after the first stage (simplified)**
1. An illustration with made-up sizes. Static plan: S's filter was estimated to keep 2 GB, so the plan is a sort-merge join with both sides shuffled. Both shuffle stages start.
2. S's stage finishes first: its real output is 8 MB, under the 10 MB threshold. AQE re-plans the join with this runtime statistic.
3. The join becomes a broadcast hash join: S is sent to every task, R's shuffle output is read locally, and both sides skip sorting. The docs note this is not as efficient as planning a broadcast in the first place, but better than continuing the sort-merge join.

Skew detection is a rule on the measured partition sizes: a partition is skewed if it is larger than `skewedPartitionFactor` (5 by default) times the median partition size **and** larger than `skewedPartitionThresholdInBytes` (256 MB by default). Take five partitions of 90, 95, 100, 110 and 1,200 MB. The median is 100 MB, so the factor test needs more than 500 MB; only the 1,200 MB partition passes both tests and is split into roughly advisory-sized pieces, each joined with a copy of the matching partition from the other side.

**Animation: Which shuffle partitions AQE treats as skewed**
1. Measured sizes after the shuffle: 90, 95, 100, 110 and 1,200 MB. The median is 100 MB.
2. p4 is above 5 x 100 = 500 MB and above 256 MB, so it is skewed. Without splitting, one task would process 1.2 GB while the others finish in a fraction of the time.

> **key:** Adaptive execution moves decisions to the point where facts are known: hash tables that resize, joins that pick their algorithm after counting the build rows, and engines that re-plan after each stage. It does not remove the optimizer: thresholds, alternatives and stage boundaries are still chosen from estimates at compile time.

**Quiz:** An adaptive join has a threshold of 78 rows. The build input produces 40 rows. What happens?
A. The hash join continues as planned
B. The operator switches to the nested loop with index seeks, reusing the 40 rows already read
C. The query is recompiled
D. Both algorithms run and the faster result is kept

*Answer:* B. The operator switches to the nested loop with index seeks, reusing the 40 rows already read. Below the threshold the nested loop is estimated cheaper. Microsoft's documentation notes it uses the rows already read by the hash join build, without re-reading the outer input.

**Quiz:** Partition sizes after a shuffle are 200, 210, 220, 230 and 900 MB. Is the 900 MB partition skewed under Spark's default settings?
A. No: it is not more than 5 times the 220 MB median (1,100 MB)
B. Yes: it is over 256 MB
C. Yes: it is the largest
D. No: skew handling applies only to broadcast joins

*Answer:* A. No: it is not more than 5 times the 220 MB median (1,100 MB). Both tests must pass. 900 MB exceeds 256 MB, but 5 x 220 = 1,100 MB, so the factor test fails and the partition is not split.

## Lesson 14: Fixing a bad plan: estimates first, then hints and learned steering

When a query is slow because of its plan, the earlier lessons suggest an order of work.

1. **Find the first big misestimate.** Run EXPLAIN ANALYZE and compare estimated and actual rows bottom-up (multiplying by loops). The lowest node with a large q-error is usually the cause; everything above inherits it.
2. **Classify it.** Stale statistics (fix: ANALYZE), correlated columns in one table (fix: extended statistics, from the prerequisite course), a join-crossing correlation or skew seen through a join (no statistic fixes it), or a parameter that the cached plan did not see (lesson 12).
3. **Fix the estimate if you can; steer the plan if you cannot.**

**Animation: A triage path for a slow plan**
1. Start from measurements, not guesses. Errors propagate upward, so the lowest misestimated node is the one to explain.
2. Statistics fixes are the best kind: they correct the estimate for every query, not only this one, and survive data changes.
3. Join-crossing correlations and value-dependent plans have no statistics fix in most systems. Rewrite the query, correct the estimate with a hint, or control plan caching.
4. Forcing a join order or method is last because it freezes a decision that was right for today's data. Document it and revisit it.

Core PostgreSQL has no hint comments, but it offers several steering levers:

- `join_collapse_limit = 1` keeps explicit JOINs in the order written, which is how lesson 1 forced the bad plan; the docs suggest it for controlling join order.
- `enable_nestloop`, `enable_hashjoin` and friends discourage a method rather than forbid it: since PostgreSQL 18 the planner prefers any plan with fewer disabled nodes and uses a disabled method only when nothing else works. Set them per session or per transaction.
- A `WITH ... AS MATERIALIZED` subquery is computed separately and not merged into the outer query, so it acts as an optimization fence; `NOT MATERIALIZED` forces merging.
- PostgreSQL 19 ships the `pg_plan_advice` module: `EXPLAIN (PLAN_ADVICE)` prints the chosen plan as advice such as `JOIN_ORDER(f d) HASH_JOIN(d)`, and setting `pg_plan_advice.advice` enforces it.

The older pg_hint_plan extension adds hints in SQL comments. `Leading(...)` forces a join order, method hints force algorithms, and `Rows(...)` corrects a join's row estimate, absolutely or by a factor.

```
/*+ Leading(((k c) o)) HashJoin(k c) Rows(k c #20000) */
SELECT count(*)
FROM orders o
JOIN customer c ON c.id = o.customer_id
JOIN country  k ON k.id = c.country_id
WHERE k.name = 'c1' AND o.currency = 'EUR';
```
*pg_hint_plan syntax from its hint list (not run here: our test server does not have the extension). Rows(k c #20000) tells the planner the true size of lesson 7's customer join, so it costs the rest of the plan correctly.*

Correcting an estimate with `Rows` is usually better than forcing a plan: the optimizer still chooses join methods and orders, now from a right number. Other systems offer similar controls. CockroachDB reorders joins automatically only for subtrees of up to 8 joins by default (`reorder_joins_limit`), and a join hint such as `INNER HASH JOIN` disables reordering so the written order is kept. SQL Server's Query Store can capture a plan and force it, which Microsoft notes works even for adaptive join plans.

Every forced plan is a bet that the data will not change. A hint that saved a query today can become the cause of a slow plan after the data grows or the distribution shifts.

Learned optimizers attack the same problem from the other side. **Neo** (Marcus et al., 2019) generates plans with a neural network that bootstraps from an existing optimizer and learns from executed queries. **Bao** instead keeps the classic optimizer and learns which set of hints (such as disabling nested loops) to give it for each query; it is taught in depth in the lesson 'Steering instead of replacing: bandits, Bao and learned admission' of the course *ML for systems: learned indexes, caching and scheduling*. **Learned cardinality estimators** such as MSCN replace or augment histograms.

Han et al.'s benchmark inside PostgreSQL is a reality check: estimation accuracy measured as q-error does not reliably predict plan quality, and inference latency, model size, training time and update cost decide whether a method is usable.

> **key:** Fix the estimate before you fix the plan: statistics help every query and adapt as data changes; hints and forced plans freeze one decision. When you must steer, prefer correcting a row count (Rows) over dictating a join order, and record why the hint exists.

> **warn:** Settings such as `enable_nestloop = off` change every query in the session. Scope them to one transaction with SET LOCAL, or the fix for one query becomes a regression for the next.

**Predict:** Lesson 7's plan underestimated the customer join 40x but ran no slower than a hash plan in memory (about 90 ms both ways in our runs). Is it worth adding a Rows hint for it?

*Answer:* Probably not yet. The plan chosen with wrong estimates performed like the alternative, matching Leis et al.'s finding that in memory an index nested loop is at most a few times slower than a hash join. Hints have maintenance cost. The estimate error is still worth knowing about: if this query joins more tables later, or the data moves to slower storage, the same 146x underestimate could flip a decision, and that is when a fix pays.

**Quiz:** Which fix for a misestimate is the most durable?
A. A pg_hint_plan Leading hint forcing the current best order
B. SET enable_nestloop = off for the application's connection
C. Extended statistics that correct a same-table correlation
D. SET join_collapse_limit = 1 globally

*Answer:* C. Extended statistics that correct a same-table correlation. Statistics correct the estimate itself and are refreshed by ANALYZE as data changes, so every query benefits. Forced orders and global method switches freeze decisions and can hurt other queries.

**Quiz:** In CockroachDB, what happens to join reordering when a query uses an INNER HASH JOIN hint?
A. Reordering is unaffected
B. The hint is ignored if reorder_joins_limit is above 8
C. Only hash joins are reordered
D. Reordering is disabled and the plan keeps the join order written in the query

*Answer:* D. Reordering is disabled and the plan keeps the join order written in the query. CockroachDB's docs state that a join hint other than plain INNER disables join reordering for that join, so the written order is respected.

## Lesson 15: Lab: a DPccp planner, a greedy rival and injected errors

This lab puts lessons 2 to 8 into one standard-library Python file of about 95 lines, `qo_lab.py`. It represents a query graph with bitmasks, estimates cardinalities under independence, enumerates csg-cmp pairs with DPccp, runs GOO, and measures what estimation errors do to the chosen plan. It runs in under two seconds.

Relations are numbered 0 to n-1 in breadth-first order and a set of relations is an integer whose bit i is set when relation i is in the set. That makes union, intersection and the neighborhood of a set cheap bit operations.

```
class Query:
    def __init__(self, sizes, edges):
        self.n = len(sizes); self.size = sizes; self.edges = edges   # {(i, j): sel}
        self.adj = [0] * self.n
        for i, j in edges: self.adj[i] |= 1 << j; self.adj[j] |= 1 << i
    def card(self, S):                       # independence: sizes x selectivities
        v = 1.0
        for i in range(self.n):
            if S >> i & 1: v *= self.size[i]
        for (i, j), s in self.edges.items():
            if S >> i & 1 and S >> j & 1: v *= s
        return v
    def nbr(self, S):                        # neighborhood of a set
        r = 0
        for i in range(self.n):
            if S >> i & 1: r |= self.adj[i]
        return r & ~S

def subsets(N):                              # non-empty subsets, smaller first
    s = (0 - N) & N
    while s:
        yield s
        s = (s - N) & N
```
*Part 1: the query graph. subsets() walks the subsets of a bitmask in increasing order, which lesson 4's enumeration needs so that subsets come before supersets.*

```
def dpccp(q, est):                           # est(S) = estimated rows; cost = C_out
    best = {1 << i: (0.0, chr(65 + i)) for i in range(q.n)}
    pairs = 0
    for S1, S2 in csg_cmp_pairs(q):          # lesson 4's enumerator
        pairs += 1
        S = S1 | S2
        c = est(S) + best[S1][0] + best[S2][0]
        if S not in best or c < best[S][0]:
            best[S] = (c, '(%s %s)' % (best[S1][1], best[S2][1]))
    return best[(1 << q.n) - 1], pairs

def goo(q, est):                             # merge the joinable pair with smallest result
    T = [(1 << i, 0.0, chr(65 + i)) for i in range(q.n)]
    while len(T) > 1:
        sz, a, b = min((est(x[0] | y[0]), i, j)
                       for i, x in enumerate(T) for j, y in enumerate(T)
                       if i < j and q.nbr(x[0]) & y[0])
        x, y = T[a], T[b]
        T = [t for k, t in enumerate(T) if k not in (a, b)] + \
            [(x[0] | y[0], sz + x[1] + y[1], '(%s %s)' % (x[2], y[2]))]
    return T[0][1], T[0][2]
```
*Part 2: the two planners. Both take an est() function, so the same code plans with true or with corrupted cardinalities.*

**Animation: goo() on lesson 6's trap chain**
1. Start with four single-relation trees: A (50 rows), B (10), C (10,000), D (1,000). Joinable pairs: AB, BC, CD.
2. First iteration: the candidate results are AB = 50, BC = 100 and CD = 1,000. min() picks AB, and the cost so far is 50.
3. Second: C with D = 1,000, (A B) with C = 500. It takes 500, cost 550. The tiny BCD = 10 result is now out of reach.
4. Last: join D for the final 50 rows. Total C_out 600, against 160 for DPccp's (A ((B C) D)).

```
def true_cost(q, plan):          # recost a plan string with true cardinalities
    ...                          # (parses the nested parentheses)

random.seed(1)
for name, qq in [('chain', chain), ('trap', trap)]:
    opt = dpccp(qq, qq.card)[0][0]
    for q in [2, 10, 100]:
        worst = 1.0
        for trial in range(2000):
            f = {}
            def est(S):          # each intermediate off by a factor in [1/q, q]
                if S not in f: f[S] = q ** random.uniform(-1, 1)
                return qq.card(S) * f[S]
            worst = max(worst, true_cost(qq, dpccp(qq, est)[0][1]) / opt)
        print('%-5s q-error <= %-3d worst plan / optimal = %6.2f   bound q^2 = %d'
              % (name, q, worst, q * q))

$ python3 qo_lab.py
chain  DPccp (((A B) C) D) Cout 11010 pairs 10
chain  GOO   (D (C (A B))) Cout 11010
trap   DPccp (A ((B C) D)) Cout 160
trap   GOO   (D (C (A B))) Cout 600
star10 pairs 2304
chain q-error <= 2   worst plan / optimal =   1.00   bound q^2 = 4
chain q-error <= 10  worst plan / optimal =   1.00   bound q^2 = 100
chain q-error <= 100 worst plan / optimal = 100.82   bound q^2 = 10000
trap  q-error <= 2   worst plan / optimal =   1.00   bound q^2 = 4
trap  q-error <= 10  worst plan / optimal =   6.88   bound q^2 = 100
trap  q-error <= 100 worst plan / optimal =   6.88   bound q^2 = 10000
```
*Part 3: the error experiment from lesson 8, and the real output of the whole file. A separate test compared dpccp() with brute-force DP on 300 random connected graphs: identical optimal costs.*

What the output shows, line by line:

- On lesson 2's chain, DPccp finds C_out 11,010 with exactly 10 pairs, the #ccp of a 4-chain; GOO happens to find the same plan.
- On the trap chain, GOO's greedy first step costs it 3.75x (600 against 160).
- On a 10-relation star the enumerator yields 2,304 pairs, matching Moerkotte and Neumann's table.
- Bounded errors behave as lesson 8 promised: within 2x the plan never changed, and even the worst cases stayed far below the q^2 bound.

Extensions worth trying:

1. Count the inner-loop iterations of DPsize and DPsub on the same graphs and reproduce lesson 4's table.
2. Add a hash join versus plain nested loop choice with lesson 11's toy costs, then inject one underestimate and watch the nested loop appear.
3. Make errors grow with the number of joins, a factor f per join as in lesson 7, instead of uniform noise, and compare the regret.
4. Implement Neumann and Radke's budget check: count connected subsets with lesson 4's enumerator, stop at 10,000, and fall back to GOO beyond it.

> **key:** A complete exact join planner is small: bitmask sets, a connected-subgraph enumerator and a dictionary of best plans. Everything hard about real optimizers sits around it: the estimates it is fed, the cost terms per algorithm, and what to do when the search or the estimates cannot be trusted.

**Predict:** Extension 3 makes every join's estimate off by a factor of 3 in the same direction. Would you expect the regret to be larger or smaller than with uniform noise of the same maximum, and why?

*Answer:* Often larger. A fixed error per join does not cancel out: every 2-way result is 3x off and every 3-way result 9x off, so deep intermediate results are weighted differently from shallow ones. Underestimates make deep results look cheap, overestimates make them look expensive, and plans that differ in where their big results sit get reordered. That is lesson 7's systematic underestimation, and the extension is there to measure how much it costs.

**Quiz:** Why does dpccp() never need to check that S1 and S2 are disjoint and connected?
A. Because the enumerator only generates csg-cmp pairs, which are connected, disjoint and adjacent by construction
B. Because Python sets enforce it
C. Because GOO checks it first
D. Because cross products are allowed

*Answer:* A. Because the enumerator only generates csg-cmp pairs, which are connected, disjoint and adjacent by construction. This is the point of DPccp: all the tests that DPsize and DPsub perform in their inner loop are built into the enumeration, so every pair it yields is a valid join.

**Quiz:** In the error experiment, why can the trap query's regret never exceed 6.88 however large q gets?
A. Because the q^2 bound caps it
B. Because DPccp rejects bad plans
C. Because 6.88 is the ratio of the most expensive possible plan for that query to the optimum: no choice can be worse
D. Because the random factors average out

*Answer:* C. Because 6.88 is the ratio of the most expensive possible plan for that query to the optimum: no choice can be worse. Regret is the chosen plan's true cost over the optimum. The trap query has only a few plans; the worst costs 6.88 times the best, so once errors are large enough to pick it, they cannot do more harm.

## Sources

- [Leis et al., How Good Are Query Optimizers, Really? (VLDB 2015)](https://www.vldb.org/pvldb/vol9/p204-leis.pdf)
- [Moerkotte and Neumann, Analysis of Two Existing and One New DP Algorithm for Bushy Join Trees (VLDB 2006)](https://www.vldb.org/conf/2006/p930-moerkotte.pdf)
- [Moerkotte, Neumann and Steidl, Preventing Bad Plans by Bounding the Impact of Cardinality Estimation Errors (VLDB 2009)](https://www.vldb.org/pvldb/vol2/vldb09-657.pdf)
- [Neumann and Radke, Adaptive Optimization of Very Large Join Queries (SIGMOD 2018)](https://db.in.tum.de/~radke/papers/hugejoins.pdf)
- [Leis et al., Cardinality Estimation Done Right: Index-Based Join Sampling (CIDR 2017)](https://www.cidrdb.org/cidr2017/papers/p9-leis-cidr17.pdf)
- [Graefe, The Cascades Framework for Query Optimization (IEEE Data Eng. Bull., Sept 1995 issue)](http://sites.computer.org/debull/95SEP-CD.pdf)
- [CockroachDB source: memo.go (memo groups and interning)](https://github.com/cockroachdb/cockroach/blob/master/pkg/sql/opt/memo/memo.go)
- [CockroachDB docs: Cost-Based Optimizer](https://www.cockroachlabs.com/docs/stable/cost-based-optimizer)
- [Apache Calcite source: VolcanoPlanner](https://github.com/apache/calcite/blob/main/core/src/main/java/org/apache/calcite/plan/volcano/VolcanoPlanner.java)
- [PostgreSQL docs: PREPARE (generic and custom plans)](https://www.postgresql.org/docs/current/sql-prepare.html)
- [PostgreSQL source: plancache.c](https://github.com/postgres/postgres/blob/master/src/backend/utils/cache/plancache.c)
- [PostgreSQL source: selfuncs.c (join and parameter selectivity)](https://github.com/postgres/postgres/blob/master/src/backend/utils/adt/selfuncs.c)
- [PostgreSQL docs: Controlling the Planner with Explicit JOIN Clauses](https://www.postgresql.org/docs/current/explicit-joins.html)
- [PostgreSQL docs: Query Planning configuration](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL docs: WITH Queries (MATERIALIZED)](https://www.postgresql.org/docs/current/queries-with.html)
- [pg_hint_plan: hint list](https://github.com/ossc-db/pg_hint_plan/blob/master/docs/hint_list.md)
- [Apache Spark docs: SQL Performance Tuning (Adaptive Query Execution)](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
- [Microsoft docs: Joins (batch mode adaptive joins)](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins)
- [Microsoft docs: Parameter Sensitive Plan optimization](https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization)
- [Microsoft docs: Cardinality Estimation (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server)
- [Microsoft docs: Query processing architecture guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide)
- [Kipf et al., Learned Cardinalities: Estimating Correlated Joins with Deep Learning (arXiv)](https://arxiv.org/abs/1809.00677)
- [Han et al., Cardinality Estimation in DBMS: A Comprehensive Benchmark Evaluation (arXiv)](https://arxiv.org/abs/2109.05877)
- [Marcus et al., Neo: A Learned Query Optimizer (arXiv)](https://arxiv.org/abs/1904.03711)
