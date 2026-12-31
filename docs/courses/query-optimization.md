# Query optimization: estimates, cost models and join ordering

How optimizers pick plans: C_out costs, query graphs, DPccp and Cascades search, greedy and adaptive enumeration, join size estimation, the q-error, sampling, robust choices, cached plans and run-time adaptivity.

Storage, I/O and distributed · Advanced · 15 lessons · about 185 minutes · https://devdump.katkode.com/courses/query-optimization

Why it matters: The same SQL can run in milliseconds or hours depending on the plan; knowing how the optimizer chooses explains bad plans and how to fix them.

Prerequisites: [Relational operators: joins, aggregation and planning](https://devdump.katkode.com/courses/relational-operators.md)

## What you will learn

- Compute C_out for join plans, and explain why small intermediate results make plans cheap
- Count connected subsets and csg-cmp pairs for chain, star and clique queries, and relate the counts to planning time
- Explain how DPsize, DPsub, DPccp and Cascades memo search enumerate plans, and when the optimizer switches to greedy or linearized search
- Trace how the independence, uniformity and containment assumptions produce join estimates, and why errors compound across joins
- Use the q-error to bound the cost of a plan that the optimizer chose with wrong estimates
- Explain index-based join sampling, generic versus custom cached plans, adaptive joins and Spark AQE
- Judge a plan by its downside when estimates are wrong, and calculate when broadcasting a table beats shuffling it
- Diagnose a bad plan from EXPLAIN ANALYZE, and choose between statistics fixes, rewrites and hints

## Lesson 1: Same query, 73x apart: what an optimizer decides

Take three tables from a small shop database that we loaded into PostgreSQL 17: `country` (200 rows), `customer` (100,000 rows) and `orders` (1,000,000 rows). The question is: how many orders came from customers in country `c7` who signed up in 2006? The answer is 5,000 rows, whatever plan computes it.

We ran the query three ways and timed each way with EXPLAIN ANALYZE. Each time is the median of the last 5 of 7 runs on one processor core. The plan that PostgreSQL chose took 1.75 ms. Next, we forced the joins to run in the order that the query lists them: 15.2 ms. Then we forced that order and also banned nested-loop joins: 127 ms. The SQL and the answer stayed the same, but the times differ by 73x.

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
*Real output from our PostgreSQL 17 copy, with costs and timings trimmed. rows= is the planner's estimate, and actual rows= is what happened.*

The difference is the size of the **intermediate results**: the rows that one join hands to the next. The good plan produces 1, then 500, then 5,000 rows. The written order produces 4,000, then 40,000, then 5,000 rows. The executor must build, hash, copy or look up every intermediate row. So the plan that keeps intermediate results small wins.

The planner's estimates were also wrong. It expected 19 customers and got 500. It expected 193 final rows and got 5,000. It still picked the fastest of the three plans that we tried, because even its wrong numbers made the good order look cheapest. That will not always happen, and much of this course is about the cases where it does not.

**Animation: Inside a cost-based optimizer**
1. The query is parsed and rewritten first (subqueries flattened, filters pushed down), as covered in the prerequisite course. Then the cost-based part starts.
2. The plan enumerator decides which candidate plans to consider: join orders, tree shapes, join algorithms, access paths. It cannot try them all for big queries.
3. For each candidate, the cost model turns row counts into a cost number. It needs to know how many rows every operator will see.
4. The cardinality estimator answers 'how many rows?' for every intermediate result, from statistics gathered ahead of time. Its errors feed straight into the costs.
5. The cheapest candidate goes to the executor. If any of the three parts is wrong, the cheapest-looking plan may not be the fastest one.

Leis and colleagues split the problem the same way in *How Good Are Query Optimizers, Really?* (VLDB 2015). Their three parts are:

- a **cardinality estimator**, which predicts row counts;
- a **cost model**, which turns row counts into a cost;
- a **plan enumeration** algorithm, which searches the space of equivalent plans.

They then measured each part on their Join Order Benchmark: 113 queries over real data from the Internet Movie Database. Cardinality estimates mattered far more than the cost model. Exhaustive search (trying every plan) beat heuristics (fast rules that skip most plans) only moderately.

The prerequisite course, *Relational operators: joins, aggregation and planning*, showed the basics of each part. It covered dynamic programming over table subsets, PostgreSQL's histograms and most-common-value lists, and a toy planner. This course goes one level deeper into all three parts.

The plan for the course:

1. Cost: the C_out model, and why intermediate results dominate (lesson 2).
2. Search: query graphs, the dynamic programming variants DPsize, DPsub and DPccp, top-down Cascades search, and heuristics for huge queries (lessons 3 to 6).
3. Estimates: how optimizers estimate join sizes, how errors grow and set a bound on plan quality, and how sampling helps (lessons 7 to 9).
4. Cost models in practice, and robust plan choice (lessons 10 and 11).
5. Real-world problems: cached plans, adaptive execution, and how to steer a bad plan by hand (lessons 12 to 14), then a lab (lesson 15).

> **key:** An optimizer has three parts. An enumerator proposes plans. A cardinality estimator predicts the row count of every intermediate result. A cost model turns those counts into a number. The plan is only as good as the weakest part, and in practice the weakest part is usually the row estimates.

**Quiz:** In the study by Leis et al. on real data, errors in which component had the largest effect on plan quality?
A. The plan enumeration algorithm, because heuristics miss the best plan
B. The cardinality estimator
C. The cost model, because its constants are tuned for disks
D. None: all three mattered equally

*Answer:* B. The cardinality estimator. Estimation errors dominated. With true row counts, a trivially simple cost model did nearly as well as PostgreSQL's tuned one. Exhaustive search beat heuristics only moderately. Wrong row counts caused the large slowdowns.

**Quiz:** In the demo, the planner estimated 19 customers, but 500 arrived. Its plan was still the fastest of the three. What does this result show?
A. A plan can be right despite wrong estimates, if the errors do not change which candidate looks cheapest
B. Estimates do not matter for join ordering
C. PostgreSQL corrected the estimate during execution
D. The planner used the true counts from a previous run

*Answer:* A. A plan can be right despite wrong estimates, if the errors do not change which candidate looks cheapest. The planner costed the good order and the bad order with the same wrong numbers, and the good order was still cheaper. Estimates hurt only when the error changes the ranking of the candidates. Later lessons measure that effect with the q-error.

## Lesson 2: Counting intermediate rows: the C_out cost model

We start with a tiny example. Four relations join in a chain, A to B to C to D. A has 10 rows, B has 1,000, C has 100,000 and D has 1,000,000. Each join predicate has a **selectivity**: the fraction of all row pairs that satisfy the predicate. The selectivity is 1/1,000 for A with B, 1/1,000 for B with C and 1/100,000 for C with D.

We use the usual independence assumption: each predicate filters rows independently of the others. Under this assumption, the size of a joined set is the product of its table sizes, times the selectivity of each predicate inside the set. So A joined with B has 10 x 1,000 x 1/1,000 = 10 rows. B joined with C has 1,000 x 100,000 x 1/1,000 = 100,000 rows.

$$
|R \bowtie S| = |R|\cdot|S|\cdot \mathit{sel}(R,S), \qquad |A \bowtie B \bowtie C| = 10 \cdot 1000 \cdot 10^5 \cdot 10^{-3} \cdot 10^{-3} = 1000
$$
*Join size under independence: multiply the sizes of the joined relations and the selectivities of the predicates that connect them.*

**Animation: Size of every connected intermediate result**
1. The three two-way joins. A with B is tiny (10 rows) because A is tiny and its join with B is selective. C with D is the full million.
2. Three-way joins. Adding C to the 10-row AB result gives only 1,000 rows; joining B, C and D gives a million. Which three-way result a plan builds matters a lot.
3. The final result has 10,000 rows whatever the plan. Only the intermediate results differ between plans, so they are where the plans can differ in cost.

The simplest useful cost function counts those rows. **C_out** is the sum of the sizes of all intermediate results that a plan produces. The measure comes from Cluet and Moerkotte, and the join-ordering literature uses it throughout. The sum includes the final result. In this model, a base table read costs 0. A join costs its output size plus the cost of its inputs.

C_out ignores which join algorithm runs and the layout of the bytes in memory. C_out captures the one thing that dominates in-memory join ordering: every intermediate row is work.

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
*All 24 left-deep orders (plans where every join adds one base table), including the orders with cross products. The worst order starts with D and B, which share no predicate. That first join is a cross product of a billion rows, and the later joins with A and C reduce the size again.*

Allowing **cross products** (joins of two sets that share no predicate) makes the spread far larger. The worst of the 24 left-deep orders costs 1,010,010,000, about 91,736 times the best. This large spread is why optimizers exclude cross products by default. Leis et al. report that virtually all optimizers ignore join orders with cross products. This choice cuts optimization time and has a negligible effect on query performance.

Leis et al. also used a slightly richer variant, **C_mm**, for main-memory systems. In C_mm:

- a table scan costs $\tau |R|$, with $\tau = 0.2$;
- a hash join costs its output plus the cost of its inputs;
- an index nested-loop join costs $\lambda = 2$ per lookup, because an index probe costs more than a hash probe.

$$
C_{mm}(T) = \begin{cases} \tau\,|R| & T = R \text{ or } \sigma(R) \\ |T| + C_{mm}(T_1) + C_{mm}(T_2) & T = T_1 \bowtie^{HJ} T_2 \\ C_{mm}(T_1) + \lambda\,|T_1| \max\!\left(\frac{|T_1 \bowtie R|}{|T_1|}, 1\right) & T = T_1 \bowtie^{INL} T_2,\ T_2 = R \text{ or } \sigma(R) \end{cases}
$$
*Leis et al. (2015), with tau = 0.2 and lambda = 2. With true row counts, this trivial model made queries 34% faster (geometric mean) than PostgreSQL's built-in cost model. A tuned PostgreSQL model gave 41%.*

**Predict:** Optimizers usually skip cross products. But take this case. Fact table F (the big central table) has 1,000,000 rows. Filtered dimensions D1 and D2 have 10 rows each. Both join F with selectivity 1/1,000. No predicate links D1 and D2. Under C_out, which plan wins: (F D1) D2 or (D1 x D2) F?

*Answer:* The cross product wins under C_out. (F D1) has 1,000,000 x 10 / 1,000 = 10,000 rows. Adding D2 then gives 100 rows, so C_out = 10,100. The cross product D1 x D2 has only 100 rows, and joining F gives the same 100 rows, so C_out = 200.

In a real system, the winner depends on access paths. With an index on F's two foreign keys, 100 lookups beat a scan of a million rows. This example is the classic star-query case where cross products of small dimensions help. The case explains why some systems allow cross products in narrow cases, while most exclude them by default.

> **key:** C_out, the sum of intermediate result sizes, is a crude cost. Still, C_out ranks in-memory join orders surprisingly faithfully. Its lesson applies to every cost model: a plan is cheap when it makes its intermediate results small early.

> **warn:** C_out cannot choose between a hash join and a nested loop for the same pair, because both produce the same output. Real optimizers add a cost term for each algorithm. Those terms bring back the classic disk-oriented cost formulas of the prerequisite course.

**Quiz:** In the chain above, what is C_out of the plan (A B) (C D)?
A. 10,000: only the final result counts
B. 1,110,000
C. 1,010,010: 10 for AB, 1,000,000 for CD and 10,000 for the result
D. 11,010

*Answer:* C. 1,010,010: 10 for AB, 1,000,000 for CD and 10,000 for the result. C_out sums every intermediate result, including the final one. |AB| = 10, |CD| = 1,000,000 and |ABCD| = 10,000, which gives 1,010,010.

**Quiz:** Why do all plans for the same query share one term of C_out?
A. Because the cost of reading base tables is the same
B. They do not share any term
C. Because selectivities are constant
D. Because the final result has the same size whatever the plan

*Answer:* D. Because the final result has the same size whatever the plan. The final join result is the query answer, so its size is the same in every plan. Only the intermediate results make plans differ. For this reason, some authors drop the final term.

## Lesson 3: Query graphs: why stars and cliques are hard to plan

Draw each relation as a node, and each join predicate as an edge between the relations that it mentions. The result is the **query graph**. Our A, B, C, D example is a **chain**. A fact table with dimension tables around it is a **star**. A ring of predicates is a **cycle**. A query that joins every relation to every other relation is a **clique**.

Without cross products, a plan may join two sets of relations only if an edge connects them. Also, each set must itself be **connected** in the graph. So the shape of the graph decides how many sub-plans an optimizer must consider.

Optimizers can also restrict the shape of the plan tree:

- In a **left-deep** tree, every join has a base table as its right input.
- In a **zig-zag** tree, every join has a base table on at least one side.
- In a **bushy** tree, a join may combine two composite results (results of earlier joins).

Leis et al. compared these shapes on the Join Order Benchmark with true row counts. The best zig-zag plan cost at worst 2.54x the best bushy plan. The best left-deep plan cost at worst 4.50x the best bushy plan.

**Animation: Four query graph shapes on the same five relations**
1. Chain: R0-R1-R2-R3-R4. Only consecutive runs are connected, so there are just 15 connected subsets of 5 relations.
2. Cycle: close the ring with R4-R0. Runs can now wrap around: 21 connected subsets.
3. Star: R0 is a fact table joined to four dimensions. Any set that contains R0 is connected: 20 connected subsets, and the count doubles with every extra dimension.
4. Clique: every pair is joined, so every one of the 31 non-empty subsets is connected. This is the worst case, and it also arises when an equivalence class links many tables on one column.

Two counts measure the work.

- **#csg** is the number of connected subgraphs. Each connected subgraph is one entry in the dynamic programming (DP) table.
- **#ccp** is the number of **csg-cmp pairs**. A csg-cmp pair (S1, S2) is two disjoint connected sets with an edge between them. Each pair is one candidate join of two sub-plans.

Moerkotte and Neumann (VLDB 2006) point out that #ccp is a lower bound on the work of any dynamic programming join enumerator. The result goes back to Ono and Lohman. The paper also lists closed forms, and counts each unordered pair once:

- For a chain of n relations, #csg = n(n+1)/2 and #ccp = (n^3 - n)/6.
- For a star, #csg = 2^(n-1) + n - 1 and #ccp = (n-1) 2^(n-2).

**Animation: Connected subsets (#csg) and candidate joins (#ccp)**
1. Chains and cycles grow polynomially, about n cubed: a 20-relation chain has only 1,330 candidate joins. Values computed by brute force and equal to the paper's Figure 3.
2. Stars grow exponentially: 2,304 candidate joins at 10 relations, about 5 million at 20. A star with 20 tables is already a serious planning problem.
3. Cliques are worst: (3^n - 2^(n+1) + 1)/2 candidate joins, 1.7 billion at 20 relations. Exhaustive DP is out of reach well before that.

These counts matter in practice. We timed the planner of PostgreSQL 17 on the three shapes. We used EXPLAIN with planning time, disabled genetic search, raised the collapse limits to 20, and took the median of 5 runs.

A 14-relation chain took 1.2 ms to plan. A 14-relation star (a fact table with 13 dimensions) took 207 ms. We built a clique by joining every table on the same column `a`. That way, equivalence classes (sets of columns that the planner knows are equal) connect all pairs. The clique took 76 ms at 10 relations and 875 ms at 12 relations.

**Animation: PostgreSQL planning time by query graph shape (ms)**
1. Chains plan in about a millisecond even at 14 relations: there are few connected subsets to fill.
2. Stars: 4.5 ms at 10 relations, 207 ms at 14. Every set containing the fact table is a valid sub-plan.
3. Cliques: 76 ms at 10 and 875 ms at 12. This is why PostgreSQL switches to genetic search at 12 FROM items by default (geqo_threshold).

> **key:** Planning cost depends on the shape of the query graph, not only on its size. A good enumerator does work in proportion to the number of candidate joins (#ccp). That number is polynomial for chains and exponential for stars and cliques.

> **warn:** A query written as a star can behave like a clique. Suppose many tables join on the same column (t0.a = t1.a, t0.a = t2.a, ...). Equivalence classes then imply t1.a = t2.a too, and the planner sees edges between all of the tables.

**Quiz:** A star query joins a fact table with 9 dimensions (10 relations). At least how many unordered csg-cmp pairs must any DP enumerator consider?
A. 2,304
B. 165
C. 45
D. 28,501

*Answer:* A. 2,304. For a star, #ccp = (n-1) x 2^(n-2) = 9 x 256 = 2,304. The value 165 is for a chain of 10 relations, and 28,501 is for a clique of 10 relations. The value 45 is only the number of relation pairs.

**Quiz:** Why does the number of connected subsets matter even before the optimizer costs any plan?
A. It decides how many indexes the plan uses
B. It equals the number of rows the query returns
C. It is the number of entries in the DP table, so it sets the memory use and a lower bound on time
D. It matters only when the optimizer allows cross products

*Answer:* C. It is the number of entries in the DP table, so it sets the memory use and a lower bound on time. The optimizer stores the best plan for each connected subset. Neumann and Radke use exactly this count, capped at a budget, to decide whether exhaustive DP is affordable for a query.

## Lesson 4: Three ways to fill the DP table: DPsize, DPsub and DPccp

All exact bottom-up join enumerators share one idea from System R. The optimizer builds the best plan for a set of relations from the best plans of two smaller sets. The enumerators differ in how they find the pairs to try. Moerkotte and Neumann named the two classic variants and measured their wasted work.

**DPsize** builds plans in order of size. For each target size s, it loops over all stored plans of size s1 and all stored plans of size s - s1. It tests each pair: do the two plans overlap, and is there a predicate between them? **DPsub** instead walks every subset S of the relations in increasing numeric order, as a bitmask. For each connected S, DPsub tries every way to split S into S1 and S - S1. It tests that both halves are connected and linked.

**Animation: Inner-loop work vs useful pairs (Moerkotte and Neumann, Fig. 3)**
1. The useful work is #ccp: every iteration beyond it is a pair that fails the overlap or connectivity test. Our brute-force counts match the paper's table exactly.
2. DPsize wastes little on chains and cycles (about 7x and 5x the useful work) but tries 25x the useful pairs on stars and 11x on cliques.
3. DPsub is the opposite: 24x waste on chains and 27x on cycles, since most subsets are not connected, but only 2x on cliques. Neither variant is good on stars.

The gap grows with size. At 15 relations, a chain has 560 useful pairs. There, DPsize loops 5,628 times and DPsub loops 130,798 times. A 15-relation star has 114,688 useful pairs. There, DPsub loops 9.5 million times and DPsize loops 57 million times.

**DPccp** removes the waste. It generates exactly the csg-cmp pairs, each one once, in an order that is valid for dynamic programming. DPccp finishes every subset of S1 and S2 before it uses the pair (S1, S2). DPccp needs the relations numbered in breadth-first order from some start node.

DPccp has two parts.

1. **Enumerate connected subsets.** Visit each node v_i, from the highest number down. Emit {v_i}, then grow that set. A connected set S stays connected when you add any subset of its **neighborhood** N(S): the nodes one edge away. To avoid duplicates, growth from v_i never adds nodes numbered below i. Also, each recursive step excludes the neighbors already considered.
2. **Enumerate complements.** For each connected S1, the partners S2 must be connected, disjoint and adjacent to S1. Each S2 must also contain only nodes numbered above min(S1). DPccp grows each S2 the same way, starting from each neighbor of S1.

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
*Our Python version, with sets as bitmasks. We checked it against brute-force DP on 300 random connected graphs. It found the same optimal cost every time, produced no duplicate pairs, and gave 2,304 pairs for a 10-relation star.*

Real systems extend DPccp. DPhyp (Moerkotte and Neumann, SIGMOD 2008) extends graph-based enumeration to **hypergraphs**, where one predicate can mention three or more relations. DPhyp also handles non-inner joins such as outer joins. Optimizers cannot reorder outer joins as freely as inner joins.

PostgreSQL builds plans level by level, closer to DPsize, as the prerequisite course showed. PostgreSQL pays a cost for the pairs that it tries and that fail. That cost is part of the reason why PostgreSQL caps exhaustive search with join_collapse_limit and geqo_threshold.

> **key:** DPsize wastes work on dense graphs, and DPsub wastes work on sparse graphs. DPccp enumerates only connected, adjacent pairs. So its work equals #ccp, the lower bound for any DP enumerator, on every graph shape.

**Predict:** DPsub visits all subsets in increasing bitmask order. Why is that order automatically valid for dynamic programming?

*Answer:* Every proper subset of S has a smaller bitmask value than S, because the subset has only some of the bits of S set. So when DPsub reaches S, it has already computed the best plans for all subsets of S, including any S1 and S - S1. The cost: DPsub also visits all the subsets that are not connected, and skips them.

**Quiz:** For a 15-relation chain, the inner loop of DPsize runs 5,628 times and the inner loop of DPsub runs 130,798 times. Why is DPsub so much worse here?
A. DPsub allows cross products
B. Most subsets of a chain are not connected, and DPsub still visits and splits them
C. DPsub sorts its plans by cost
D. DPsize uses memoization and DPsub does not

*Answer:* B. Most subsets of a chain are not connected, and DPsub still visits and splits them. A 15-relation chain has only 120 connected subsets out of 32,767. DPsub walks every subset and tries the splits of each connected one. Most of those splits produce disconnected halves. DPsize pairs only stored plans, which are always connected.

**Quiz:** What does DPccp need from the relation numbering?
A. A breadth-first numbering from some start node
B. Relations sorted by size
C. Relations sorted by selectivity
D. Nothing: any numbering works

*Answer:* A. A breadth-first numbering from some start node. The rules that avoid duplicates are proven correct for a breadth-first numbering of the query graph. The rules are: grow only to higher-numbered nodes, and take complements only above min(S1).

## Lesson 5: Top-down search: Volcano, Cascades and the memo

Bottom-up dynamic programming enumerates join orders directly. A second family of optimizers works top-down from the query, and applies **rules**. Goetz Graefe built this approach first in the EXODUS and Volcano optimizer generators. Volcano is the same research system that gave the open/next/close iterator model of the prerequisite course. Here the name means its optimizer generator.

Graefe then built **Cascades** (IEEE Data Engineering Bulletin, 1995). The paper says that Cascades was to serve as the foundation for new optimizers in Tandem's NonStop SQL and Microsoft SQL Server. CockroachDB's optimizer and Apache Calcite's VolcanoPlanner follow the same design.

The central data structure is the **memo**: a compact store of many plans at once. The memo holds **groups**. Each group is an equivalence class: a set of expressions that produce the same rows, in any order. The children of an expression are groups, not concrete plans. So one memo represents every combination of choices.

**Animation: CockroachDB's memo for SELECT * FROM a, b WHERE a.x = b.x**
1. Example from the comments in CockroachDB's memo.go. The normalized query enters as six groups: two scans, two column references, the equality, and the inner join of groups 1 and 2 with filter group 5.
2. Exploration applies the join commutativity rule to G6. The new expression, join of G2 with G1, goes into the same group: it returns the same rows. Nothing below it is copied.
3. Expressions are interned: hashed by operator plus child group ids, so a rule that rediscovers an existing expression is detected in one lookup and dropped (Cascades does the same).

Rules come in two kinds.

- **Transformation rules** produce logically equivalent expressions. Examples are join commutativity (A join B equals B join A) and associativity ((A B) C equals A (B C)). Pushing a filter below a join is another example.
- **Implementation rules** turn a logical operator into a physical algorithm. For example, a logical join becomes a hash join, merge join or nested loop. A logical get becomes a sequential or index scan.

For joins, commutativity plus associativity can reach every bushy order. Suppose the rules avoid cross products. Then a memo for an n-relation join has one group per connected subset of relations: the same #csg entries as the DP table. The difference is how each method explores and prunes the space.

**Animation: Cascades optimization tasks (Graefe 1995, Figure 1)**
1. Optimization starts with one task: optimize the root group, with a goal of required physical properties (say, sorted on a column) and a cost limit. If the same goal was already solved for that group, the stored answer is reused: that is the memoization.
2. Optimizing an expression applies rules to it. Before a rule like associativity can match, the child groups must be explored, on demand, only for the patterns that rule needs. Volcano instead generated all logical expressions in a first phase.
3. Apply Rule creates new expressions. A new logical expression is optimized with the same goal; a new physical one, such as a hash join, schedules Optimize Inputs.
4. Optimize Inputs optimizes each child group in turn and derives a tighter cost limit for the next child from the best cost found so far. A partial plan that already exceeds the limit is abandoned: branch-and-bound pruning.

Two more Cascades ideas matter in practice.

- **Required physical properties.** A goal includes properties that the result must have, such as sort order. A merge join can require its inputs sorted on the join key. An ORDER BY requires the root sorted. This idea generalizes the interesting orders (sort orders that later operators can use) of System R, which the prerequisite course showed.
- **Enforcers.** Special rules insert operators whose only job is to provide a property, such as a Sort. The optimizer then compares 'already sorted plan' with 'cheapest unsorted plan plus a sort' in the same framework. Calcite models physical properties with RelSubset: the subset of an equivalence class whose expressions share the same physical traits, such as collation.

Bottom-up DP and top-down Cascades search the same space. Both rely on memoization: they store each sub-result once and reuse it. They differ in control. Top-down search knows the goal before it optimizes a subtree. So top-down search can prune with cost limits, and it explores only the groups for usable patterns.

Bottom-up DP is simpler, and it is very fast for join ordering alone. Rule-based frameworks are strongest when the optimizer must handle many operator kinds and rewrites in the same way. For this reason, extensible systems like Calcite adopt rule-based frameworks.

> **key:** The memo stores many plans compactly. Groups are equivalence classes, children point to groups, and the memo finds duplicates by hashing. Transformation rules add logical alternatives. Implementation rules add algorithms. Enforcers add properties such as sort order. Cost limits prune the search top-down.

> **warn:** A memo must group only expressions that are truly equivalent. CockroachDB's comments note that a wrong merge of two groups produces invalid plans. A failure to merge equivalent groups only wastes effort. So when you are unsure, separate groups are the safe mistake.

**Quiz:** Why does the memo not copy the scans of a and b when it adds 'join G2 G1' to group G6?
A. Because the buffer pool caches the scans
B. Because commutativity rules do not apply to scans
C. Because the children of an expression are references to shared groups
D. Because the copy happens only at execution time

*Answer:* C. Because the children of an expression are references to shared groups. Children are group ids. Every expression in every group can point at the same G1 and G2. So one memo represents all combinations without duplicate subplans.

**Quiz:** A query has ORDER BY x, and a merge join on x is possible. How does a Cascades optimizer consider both 'sorted by the merge join' and 'hash join then Sort'?
A. It cannot, so it picks one by a fixed rule
B. It always prefers the merge join, because the merge join avoids a sort
C. It runs both plans and keeps the faster one
D. The root goal requires order on x. The merge join delivers that order, or a Sort enforcer adds it to the cheapest unordered plan. The optimizer compares the costs.

*Answer:* D. The root goal requires order on x. The merge join delivers that order, or a Sort enforcer adds it to the cheapest unordered plan. The optimizer compares the costs.. Required physical properties travel with the optimization goal. Enforcers give another way to satisfy them. The optimizer chooses the cheaper of the two plans.

## Lesson 6: When DP is too expensive: greedy, randomized and adaptive search

Exhaustive DP is exact, but its cost grows with the number of connected subsets. So huge queries need a cheaper method. Such queries are not rare. Neumann and Radke (SIGMOD 2018) report business-intelligence workloads where queries with several hundred relations are not rare. The Tableau Public query log has queries with up to 369 relations. The largest real query they knew of accessed more than 4,000 relations.

The simplest family of methods is **greedy**. Fegaras published **Greedy Operator Ordering** (GOO) in 1998. GOO keeps a set of partial join trees and starts with one tree per relation. In each step, GOO merges the pair of joinable trees whose join result is smallest. It stops when one tree remains. GOO builds bushy trees and runs in polynomial time.

**Animation: GOO versus DP on a 4-relation chain**
1. Chain A-B-C-D with selectivities 0.1, 0.001 and 0.0001. Candidate first joins: AB = 50 rows, BC = 100, CD = 1,000. GOO takes the smallest, AB.
2. Next GOO compares (AB) with C, 500 rows, against C with D, 1,000 rows, and takes ABC = 500. Adding D gives the final 50 rows. C_out = 50 + 500 + 50 = 600.
3. The DP optimum starts with the larger BC (100 rows), because adding D shrinks it to BCD = 10 rows; A comes last for the final 50. C_out = 100 + 10 + 50 = 160, a quarter of GOO's.

Greedy search looks only one step ahead. The smallest next step can lead to a larger result later. A more expensive step can instead make a highly selective join possible.

Randomized methods sample the space of plans instead. **Quickpick** picks join edges at random until the graph is connected. Leis et al. ran Quickpick 10,000 times per query to draw the distribution of random plan costs. PostgreSQL's **GEQO**, covered in the prerequisite course, uses a genetic algorithm to evolve join orders. By default, GEQO starts at 12 FROM items.

How much do heuristics lose? Leis et al. compared three methods on the Join Order Benchmark: exhaustive DP, the best of 1,000 Quickpick plans, and GOO. They recosted each chosen plan with true cardinalities under their C_mm cost model.

**Animation: Plan cost relative to optimal, 95th percentile (Leis et al., Table 3)**
1. Primary-key indexes only, true cardinalities: DP is optimal by definition (1.00); Quickpick-1000 and GOO stay within 1.07x and 1.64x at the 95th percentile.
2. Same setup with PostgreSQL's estimates: DP's 95th percentile is 1.85x and GOO's 2.29x. Estimation errors cost more than the heuristic shortcut does.

The spread is wider with foreign-key indexes as well. With true cardinalities, GOO's 95th percentile is 5.77x and Quickpick-1000's is 4.72x, while DP stays at 1.00. Leis et al. reached two conclusions. First, exhaustive enumeration of bushy trees is worth it when the system can afford it. Second, fast exact algorithms mean that only large queries need heuristics.

Neumann and Radke's **adaptive optimization** follows that advice. It uses three tiers, not one sudden cutoff like a fixed GEQO threshold:

1. Under 14 relations, run exact DP (their DPhyp). Also run exact DP if the query graph has at most 10,000 connected subsets. A capped enumeration counts the subsets.
2. Up to 100 relations, run **linearized DP**. First, order the relations with IKKBZ. Then run DP only over contiguous runs of that order. The DP table has O(n^2) entries instead of exponentially many.
3. Beyond 100 relations, build a plan with GOO. Then use linearized DP to re-optimize its most expensive subtrees of up to 100 relations. Repeat this step again and again.

**Animation: Adaptive join ordering (Neumann and Radke 2018)**
1. Counting connected subgraphs, stopping as soon as the count passes the budget, is far cheaper than running DP. At 10,000 or fewer, DP is fast and exact whatever the relation count: a 100-relation chain qualifies, a 14-relation clique does not.
2. Linearized DP only considers sub-plans that are contiguous runs of one relation order, so the table has O(n^2) entries. IKKBZ provides that order: it finds the optimal left-deep tree for acyclic graphs under ASI cost functions such as C_out.
3. If the optimal tree is linear (left-deep, right-deep or zig-zag), linearized DP still finds it, so star queries stay optimal. For huge queries, GOO's plan is the starting point and DP repairs up to 100-relation pieces of it.

**IKKBZ** (Ibaraki and Kameda 1984; Krishnamurthy, Boral and Zaniolo 1986) has two conditions. It needs an acyclic query graph and a cost function with the **adjacent sequence interchange** (ASI) property, such as C_out. Under those conditions, IKKBZ gives every join a **rank**: a cost-to-benefit ratio computed from its size and selectivity. IKKBZ sorts the joins by rank and respects the order that the tree imposes. This sort gives the optimal left-deep plan in polynomial time.

The limits of IKKBZ are exactly its conditions: acyclic graphs, ASI costs and linear trees only. Neumann and Radke use IKKBZ only to choose an order. When the graph has cycles, they run IKKBZ on a minimum spanning tree.

> **key:** Heuristics trade plan quality for planning time. GOO greedily merges the pair with the smallest result. Random sampling and genetic search explore broadly but blindly. The modern method is adaptive: it runs exact DP when the connected-subset count is affordable. When the count is too high, it runs a restricted DP over a good linear order. Only giant queries get greedy search plus local DP.

**Predict:** GOO picks AB first because AB is the smallest result. Suppose a greedy rule picks the join with the smallest *selectivity* instead. Would that rule have found the optimal plan in this chain?

*Answer:* Not reliably. The selectivities are 0.1 (A-B), 0.001 (B-C) and 0.0001 (C-D). So the min-selectivity rule picks CD first, but CD builds 1,000 rows, which is worse than both AB (50) and BC (100). This min-sel heuristic is one of the simplest greedy rules. Neumann and Radke note that its plans can be quite poor. The optimal plan needed BC first, and neither rule chooses BC first.

**Quiz:** A 60-relation query has a chain-shaped graph. Which tier of Neumann and Radke's scheme optimizes it?
A. Exact DP: a 60-chain has 1,830 connected subsets, within the 10,000 budget
B. Linearized DP: the query has more than 14 relations
C. GOO: the query is larger than PostgreSQL's GEQO threshold
D. Random sampling

*Answer:* A. Exact DP: a 60-chain has 1,830 connected subsets, within the 10,000 budget. A chain of n relations has n(n+1)/2 connected subsets: 60 x 61 / 2 = 1,830. That count is under the 10,000 budget. So exact DP runs, whatever the relation count. The 14-relation test is only one of two tests, and passing either test is enough.

**Quiz:** Why does linearized DP still find the optimum for star queries?
A. Because stars have no cross products
B. Because stars have few connected subsets
C. Because the optimal plan of a star query is always linear, and linearized DP with the IKKBZ order is optimal whenever the optimal tree is linear
D. Because GOO is optimal for stars

*Answer:* C. Because the optimal plan of a star query is always linear, and linearized DP with the IKKBZ order is optimal whenever the optimal tree is linear. Every join in a star involves the fact table at the center, so plans are linear. Neumann and Radke prove a guarantee for linearized DP with the IKKBZ order. Linearized DP is then optimal whenever the optimal tree is left-deep, right-deep or zig-zag.

## Lesson 7: Estimating join sizes: the four assumptions and how they break

Every number in lesson 2 came from one formula: multiply table sizes by selectivities. Real estimators work the same way. They rest on a short list of assumptions. Microsoft's documentation states the four assumptions behind SQL Server's original 1998 estimator. These four assumptions describe most systems:

- **Independence**: predicates on different columns are unrelated, so selectivities multiply.
- **Uniformity**: distinct values are spread evenly and are equally frequent (within each histogram bucket).
- **Containment**: users query for data that exists. To estimate an equality join, the estimator combines the two columns' histograms after it applies each side's filters.
- **Inclusion**: for column = constant, the estimator assumes that the constant exists in the column.

Containment gives the join formula from the prerequisite course. PostgreSQL's selfuncs.c explains the formula. Take a non-null row of relation 1. The row joins with either zero rows of relation 2 or about N2 / nd2 rows. Here nd2 is the number of distinct join values in relation 2.

So the selectivity is at most 1 / nd2. By symmetry, the selectivity is also at most 1 / nd1. PostgreSQL takes the smaller bound, 1 / max(nd1, nd2). This choice assumes that most rows on the side with fewer distinct values do find partners.

$$
\mathit{sel}(R.a = S.b) = \frac{(1 - \mathit{null}_R)(1 - \mathit{null}_S)}{\max(nd_R,\ nd_S)}
$$

Now watch each assumption fail on the shop database from lesson 1. In that database, every fifth customer lives in country 1. Orders are paid in the customer's currency, and countries 1 to 20 use EUR. The query asks for EUR orders by customers in country `c1`:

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

The second error is a **join-crossing correlation**. Leis et al. use this term for correlated predicates on columns of different tables that joins connect. Within one table, extended statistics or samples can catch a correlation. Across a join, the two filters live in different tables: one filter is on `country.name` and one is on `orders.currency`. So the planner multiplies their selectivities as if the filters were unrelated.

Leis et al. give a real example from IMDB: actors born in Paris are likely to play in French movies. They found that no tested system detected join-crossing correlations.

SQL Server changed its assumptions with the CE 120 estimator. CE 120 assumes that predicates on the same table are partially correlated. It combines them with a variant of **exponential backoff**. The estimator sorts the selectivities from most to least selective, and each later selectivity counts for less, by a documented damping factor. CE 120 estimates a join from the base tables' histograms, then multiplies in the filters' selectivities. So CE 120 still treats filters on different tables as unrelated.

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
*EXPLAIN ANALYZE on our PostgreSQL 17 copy (costs trimmed). The plan uses index nested loops all the way. The planner chose them because the estimates promised few rows.*

Errors compound because each join multiplies the previous estimate by another factor. Suppose every join's selectivity is off by a factor f in the same direction. Then k joins are off by f^k. Leis et al. measured the effect over more than 100,000 estimates on the Join Order Benchmark. For PostgreSQL, 16% of estimates were off by a factor of 10 or more with one join. The share was 32% with two joins and 52% with three.

Leis et al. also found that all tested systems tend to **underestimate** multi-join results. Real intermediate results shrink less than independence predicts. One commercial system often estimated 1 row once a query had more than two joins.

**Animation: How a per-join error factor compounds**
1. With a modest 3x error per join, the estimate is off by 9x after two joins, 27x after three and over 6,000x after eight.
2. A 10x error per join, like the 40x and 146x steps above, puts eight joins eight orders of magnitude off. The y axis is logarithmic.
3. Even 1.5x per join passes 10x by the sixth join. Simplified: real errors vary per join and can partly cancel, which is why Leis et al. see a spread rather than one curve.

Leis et al. also observed that estimation is brittle. In PostgreSQL, the same simple 2-join query got estimates of 3, 9, 128 or 310 rows, and the true answer was 2,600. The estimate changed only with the order of relations in FROM and of predicates in WHERE.

Some estimators soften independence with a **damping factor**. The damping factor pushes combined selectivities up as the estimator combines more predicates. Leis et al. speculate that the best estimator in their study did something like this, since its medians were much closer to the truth.

> **key:** Join estimates rest on four assumptions: independence, uniformity, containment and inclusion. Skewed keys break uniformity. Correlated filters across tables break independence. Each join multiplies the error. Underestimates are the most common error, and they are the dangerous direction, because they make risky plans look cheap.

**Quiz:** The planner estimated 500 customers for country c1, but 20,000 arrived. Which assumption failed?
A. Inclusion: the value c1 did not exist
B. Uniformity: the planner assumed customers are spread evenly over countries
C. Containment: some customers have no country
D. Independence between currency and country

*Answer:* B. Uniformity: the planner assumed customers are spread evenly over countries. The per-value statistics do not flow through the join. So the planner assumes that each country has 100,000 / 200 customers. In fact, country 1 holds 20% of them. A filter on the key itself, country_id = 1, would let the per-value statistics apply. The later 146x error at the orders step adds the independence failure on top.

**Quiz:** Every join in a 5-join query underestimates by 4x. Roughly how far off is the final estimate?
A. 1,024x
B. 20x
C. 4x
D. It averages out to 1x

*Answer:* A. 1,024x. Errors in the same direction multiply: 4^5 = 1,024. Errors cancel only if they point in opposite directions. That is why systematic underestimation is so harmful.

## Lesson 8: The q-error: measuring estimates by what they do to plans

How should we measure an estimation error? Suppose the truth is 100 rows. Is an estimate of 10 as bad as an estimate of 1,000? For planning, yes: the ratio is what matters, because costs scale with row counts. Moerkotte, Neumann and Steidl (VLDB 2009) formalized this idea as the **q-error**. The q-error is the factor by which an estimate differs from the truth, in either direction.

$$
q(\hat{c}, c) = \max\left(\frac{\hat{c}}{c},\ \frac{c}{\hat{c}}\right) \geq 1, \qquad q(10, 100) = q(1000, 100) = 10
$$
*A perfect estimate has q-error 1. Absolute or squared differences would call 1,000 vs 100 much worse than 10 vs 100. The q-error treats the two estimates alike.*

In lesson 7's query, the customer step had q-error 20,000 / 500 = 40. The final step had q-error 200,000 / 1,374 = 145.6. Leis et al. report the q-error of 629 base-table selections in the Join Order Benchmark. The median is close to 1 for all systems, but every system has some large misestimates. Some systems evaluate predicates on a sample (HyPer keeps 1,000 random rows per table). These systems handle even LIKE predicates well.

The main strength of the q-error is a theorem. Let q be the largest q-error over **all** intermediate results of a query. Moerkotte et al. prove that the plan chosen with the estimates then costs at most $q^4$ times the optimal plan. The condition is that the cost function is a polynomial of degree two in the input sizes, with non-negative coefficients. Their sort-merge and grace hash join cost formulas meet this condition. The proof needs no independence assumption, only that every estimate is within a factor q.

$$
C(\hat{P}) \le q^2\,\hat{C}(\hat{P}) \le q^2\,\hat{C}(P) \le q^4\,C(P)
$$
*P is the true optimum. P-hat is the plan that is optimal under the estimated costs C-hat. Steps 1 and 3: a degree-2 cost changes by at most q^2 when sizes change by a factor q. Step 2: P-hat is optimal under C-hat.*

The same argument gives a tighter bound of $q^2$ for a cost that is **linear** in the sizes, such as C_out. Each step loses at most one factor of q. So with a q-error of 2 everywhere, the chosen plan costs at most 4 times the optimum under C_out. The bound does not depend on the number of relations. But q itself tends to grow with the number of joins, as lesson 7 showed.

The bound is a worst case. We tested the bound with our lab planner, 2,000 times per setting. Each test has three steps:

1. Multiply every intermediate estimate by a random factor between 1/q and q.
2. Plan with DPccp under C_out.
3. Recost the chosen plan with true sizes.

**Animation: Worst chosen plan / optimal over 2,000 random misestimates (C_out)**
1. Lesson 2's chain: with estimates within 2x or 10x, the planner always picked the optimal plan (ratio 1.00). At q = 100 the worst choice cost 100.8 times the optimum, against a bound of 10,000.
2. Lesson 6's trap chain: within 2x the planner is still always right; at q = 10 the worst plan is 6.88x the optimum. That is also the worst plan that exists for this query, so q = 100 cannot do more harm.

There are two caveats. First, the theorem needs the error bounded on every intermediate result. That includes the results that the optimizer only considers, not only those in the chosen plan.

Second, not all errors matter equally. An error on a sub-plan that no good plan uses is harmless. Han et al. (2021) benchmarked cardinality estimators inside PostgreSQL. They found that the q-error does not distinguish the importance of different sub-plan queries. They proposed **P-Error** as a better predictor of end-to-end performance. P-Error measures the cost of the plan that an estimator leads to.

> **key:** The q-error is max(estimate/truth, truth/estimate). Suppose every intermediate result is within a factor q. Then the chosen plan is within q^4 of optimal for degree-2 costs, and within q^2 for linear costs like C_out. Small errors provably cannot cause large regressions. Large errors on the wrong sub-plans can.

> **warn:** A low average q-error can hide disasters. Picture a single 1,000x underestimate on the one sub-plan that tempts the optimizer into a nested loop. That one error matters more than many small errors on irrelevant sub-plans.

**Quiz:** The true size is 2,000 rows. Which estimate has the larger q-error: 250 or 12,000?
A. They are equal
B. 12,000 (q = 6)
C. 250 (q = 8)
D. 12,000, because it is further away in absolute terms

*Answer:* C. 250 (q = 8). q(250, 2000) = 2000/250 = 8, and q(12000, 2000) = 6. The q-error is symmetric in ratio, not in difference. So the underestimate is worse here, even though 12,000 is further away in absolute terms.

**Quiz:** Every intermediate estimate of a query is within a factor 3 of the truth. The optimizer minimizes C_out. What is the most that the chosen plan can cost, relative to the optimum?
A. 3x
B. It depends on the number of joins
C. 81x
D. 9x

*Answer:* D. 9x. Take a cost that is linear in the sizes. C(P-hat) is at most q x C-hat(P-hat), which is at most q x C-hat(P), which is at most q^2 x C(P). So the bound is 3^2 = 9. The q^4 = 81 bound applies to degree-2 cost functions.

## Lesson 9: Sampling for estimates: table samples and index-based join sampling

Histograms summarize each column separately. So histograms cannot see correlations that they were not built for. A **sample** keeps whole rows. So the system can evaluate any predicate on the sample, however correlated or complex. Leis et al. found that systems with table samples estimated single-table selections almost perfectly, even correlated ones. These systems were HyPer, with 1,000 random rows per table, and presumably one commercial system.

Joins are harder. The naive approach joins independent random samples of each table. Leis et al. (CIDR 2017) show why that approach fails. Take a key/foreign-key join of A to B. To get n result rows in expectation, you need about $\sqrt{n\,|A|}$ sampled rows from each side.

$$
\sqrt{n\,|A|} = \sqrt{1000 \cdot 10^{7}} = 10^{5}
$$
*To keep 1,000 rows after a join with a 10-million-row key table, sample about 100,000 rows from each side. Each further join shrinks the sample again.*

**Index-based join sampling** avoids that problem. The method has two steps:

1. Take a random sample of A.
2. Use an existing index on B's join column to find the actual partners of the sampled rows.

The partners of a uniform sample of A are a uniform (though clustered) sample of A joined with B. So the sample stays useful after every join. The operator also keeps the sample from growing. First, the operator counts the matches of each sampled row, which is cheap with a hash index or a B-tree that can count. Then the operator draws n of all those matches at random.

The estimate for each step is the previous estimate times the average number of matches per sampled row. The operator evaluates predicates on the new table directly on the sampled rows.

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
*Output of our sampling.py. The script rebuilds lesson 7's data in Python (amount is random from 0 to 999) and samples through hash indexes. The independence column mimics a histogram-based estimator.*

The output shows both sides of sampling. Sampling captures exactly the join-crossing correlation that fooled independence by 146x: every sampled order of a country-1 customer is in EUR. Now add an extra 5% filter. With n = 10 the estimates swing from 0 to 60,000, while n = 1,000 lands within 25% of the true 10,090. With a 0.2% filter, most samples contain no qualifying row at all. Those samples estimate 0, even though 422 rows qualify.

This **empty-sample problem** is a known weakness. The problem is one motivation for learned estimators such as MSCN (multi-set convolutional network, Kipf et al.). MSCN is a neural network that builds on sampling-based estimation. MSCN targets exactly the cases where no sampled row qualifies and where joins are correlated.

Which intermediate results should the system sample? A query with 13 joins in the Join Order Benchmark has 1,517 to 2,032 intermediate results. Sampling all of them is too slow. So Leis et al. set a budget, for example 100,000 index lookups, and use traditional estimates after the budget runs out.

The order matters. Suppose you sample greedily along one join path. The optimizer then gets accurate (large) numbers for some sub-plans and traditional (under-)estimates for the rest. The optimizer then flees toward the underestimated sub-plans, because they look cheap. Markl et al. (VLDB 2005) called this effect **fleeing from knowledge to ignorance**: extra accurate information can make plans worse.

Leis et al. instead sample bottom-up: all 2-way joins first, then 3-way joins. So a budget cut leaves only the larger sub-plans with the old estimates.

> **key:** Samples capture correlations that independent histograms miss, including join-crossing ones. Index-based join sampling follows indexes to keep a fixed-size sample through each join. Its limits are sampling cost, variance for selective predicates, and empty samples. Add partial knowledge carefully, or the optimizer flees to the estimates it knows least.

**Predict:** The sample estimate for 'EUR and amount < 2' was 0 in six of nine runs. Suppose an optimizer injected that 0 into planning, clamped to 1 row. Which plan risk from earlier lessons appears?

*Answer:* A 1-row estimate makes some plans look almost free: a nested loop, or any plan that does work per outer row. But 422 rows actually arrive, and more after later joins. This risk is the same one that underestimates cause with histograms. Practical systems treat 'no sampled row qualified' as a special case. For example, they use traditional estimation or a bound based on the sample size, instead of trusting a 0.

**Quiz:** Why does joining independent random samples of A and B give so few result rows for a key/foreign-key join?
A. Because a sampled B row's partner in A is unlikely to be sampled too, so the expected output shrinks with the product of the sampling rates
B. Because random samples break the foreign keys
C. Because indexes cannot be used on samples
D. Because samples are taken before filters are applied

*Answer:* A. Because a sampled B row's partner in A is unlikely to be sampled too, so the expected output shrinks with the product of the sampling rates. Each B row has one partner in A. That partner is in A's sample with a probability equal to A's sampling rate. An output row needs both sides sampled, which is why the sample sizes follow a square root.

**Quiz:** With a small budget, why sample all 2-way joins before any 3-way join?
A. Because 2-way joins are cheaper to execute
B. Because 3-way joins cannot be sampled with indexes
C. To avoid mixing accurate estimates for some sub-plans with underestimates for comparable ones, which would push the optimizer toward the underestimated sub-plans
D. Because 2-way estimates are never needed afterwards

*Answer:* C. To avoid mixing accurate estimates for some sub-plans with underestimates for comparable ones, which would push the optimizer toward the underestimated sub-plans. Leis et al. warn that the greedy alternative causes the effect that Markl et al. named 'fleeing from knowledge to ignorance'. Bottom-up sampling estimates comparable sub-plans in the same way.

## Lesson 10: Cost models in practice: constants, calibration and the network

A cost model turns row counts into one number per plan. PostgreSQL's costs use abstract units, relative to one sequential page read. The prerequisite course showed these constants when it rebuilt EXPLAIN's numbers:

- `seq_page_cost` 1.0
- `random_page_cost` 4.0
- `cpu_tuple_cost` 0.01
- `cpu_index_tuple_cost` 0.005
- `cpu_operator_cost` 0.0025

Leis et al. note that the cost model is over 4,000 lines of C. Its defaults imply that processing a tuple is 400 times cheaper than reading it from a page: 4.0 / 0.01.

Those ratios were chosen for disks. Take a server where the data fits in memory. There, page access still has some buffer-manager cost, but the gap to CPU work shrinks a lot. So the model gives too much weight to I/O.

Leis et al. tested what that mismatch costs, on PostgreSQL 9.4 in 2015. The default constants are unchanged today. With true row counts injected, PostgreSQL's cost predicted runtime with a median error of 38%, under a fitted linear model. A main-memory tuning multiplied the CPU cost parameters by 50. This tuning cut the median error to 30%.

The runtime results use the geometric mean over all queries, with true cardinalities. The tuned model made queries 41% faster than the default model. The trivial C_mm from lesson 2, which only counts tuples, made them 34% faster.

The comparison is the main result. A switch from estimated to true cardinalities helped far more than any change to the cost model. CockroachDB's documentation makes the same point in one line: the most important factor in determining the quality of a plan is cardinality.

**Animation: Cost model changes, measured with true cardinalities (Leis et al.)**
1. Median error of predicted versus actual runtime: 38% for PostgreSQL's default model, 30% after multiplying the CPU constants by 50 for main memory.
2. Runtime gain over the default model, geometric mean: 41% for the tuned model, 34% for the trivial C_mm. Useful, but small next to estimates, which in the same paper caused timeouts and slowdowns above 10x.

You can calibrate the constants per machine. PostgreSQL lets you set the page costs per tablespace, and all of the constants per session. Research systems fit the constants with microbenchmarks or learned models. The gain is real but bounded: a perfectly calibrated model still multiplies wrong row counts.

In distributed engines, the **network** is often the cost that dominates. Take a join of a big table R with a smaller table S. The engine can do one of two things:

- **Broadcast** S to every worker. Each worker then joins its local part of R with a full copy of S.
- **Shuffle** both sides by the join key, so matching rows meet on one worker.

**Animation: Broadcast versus shuffle: bytes sent over the network (simplified)**
1. Simplified model: broadcasting sends S to each of w workers; shuffling moves every row of R and S once. With 20 workers and a 50 GB (51,200 MB) R, broadcast is cheaper until S reaches R/(w-1), about 2.6 GB.
2. With 200 workers the break-even drops to about 257 MB: broadcast traffic grows with the cluster. Each worker must also hold all of S in memory, which this curve ignores.
3. That memory limit is why engines broadcast conservatively. Spark broadcasts a table automatically only if its size estimate is under spark.sql.autoBroadcastJoinThreshold, 10 MB by default, far below these network break-evens.

Real distributed cost models also count three more things:

- Existing partitioning: a table already partitioned on the join key needs no shuffle.
- Skew: one worker receives most rows of a hot key (a key value that occurs far more often than others).
- Memory per worker.

Each of these terms again depends on a size estimate. That is why lesson 13's runtime re-planning matters so much for distributed engines. A 10 MB threshold applied to a wrong estimate can broadcast a table that does not fit.

> **key:** Cost constants encode a hardware model. Tuning the constants helps. But Leis et al. found the gain small next to the gain from fixing cardinalities. A simple tuple-counting model came close to a carefully tuned one. In distributed engines, the network and memory terms dominate. Broadcast decisions depend on one size estimate.

**Quiz:** A PostgreSQL database fits entirely in RAM. Which change to the default cost constants matches Leis et al.'s main-memory tuning?
A. Raise random_page_cost from 4 to 40
B. Make CPU costs larger relative to page costs, as their CPU parameters x 50 did
C. Set all costs to zero
D. Lower cpu_tuple_cost to 0.0001

*Answer:* B. Make CPU costs larger relative to page costs, as their CPU parameters x 50 did. In memory, reading a page is not 400 times more expensive than processing a tuple. Higher CPU constants narrow that ratio, and lower page costs have the same effect. Leis et al. multiplied the CPU parameters by 50.

**Quiz:** There are 100 workers and a 51,200 MB big table. In the simplified model, at about what size of S does shuffling become cheaper than broadcasting?
A. About 517 MB
B. About 10 MB
C. About 5 GB
D. Never

*Answer:* A. About 517 MB. The break-even point is where w x S = R + S, so S = R/(w-1) = 51,200/99, about 517 MB. Real systems broadcast far smaller tables than this. The reason is that every worker must also hold S in memory.

## Lesson 11: Choosing robustly: when the cheapest-looking plan has the most risk

A cost-based optimizer always picks the plan with the lowest estimated cost. Leis et al. show the risk of that rule with one example. Suppose that a nested-loop join has an estimated cost of 1,000,000 and a hash join has 1,000,001. PostgreSQL always picks the nested loop, even when an equality predicate would allow hashing.

The two choices do not carry the same risk. A plain nested loop has no index on the inner side, so its work is proportional to outer rows times inner rows. A hash join does work proportional to outer rows plus inner rows. If the outer input truly has one row, the nested loop saves almost nothing. If the outer input has ten thousand rows, the nested loop is ten thousand times slower.

**Animation: Inner-side work as the true outer row count grows (toy units)**
1. Toy model from the prerequisite course's lab: one unit per row read, built or probed, 3 per index lookup. At the estimated 1 outer row, the nested loop costs 100,000 and the hash join 100,001: the nested loop wins by one unit.
2. If 1,000 rows really arrive, the nested loop costs 100 million units against 101,000 for the hash join: about 990 times worse. The possible gain was 1 unit; the possible loss is unbounded.
3. An index nested loop is different: it pays per outer row but never rescans the inner side, so it degrades gracefully. Leis et al. kept index nested loops and banned only the plain kind.

Leis et al. studied the PostgreSQL queries that timed out on the Join Order Benchmark. Most of them had exactly this shape: a nested-loop join without an index lookup. A very low cardinality estimate caused the optimizer to choose that join. The authors disabled non-index nested loops and reran everything with PostgreSQL's own estimates. The timeouts stopped, and none of the queries got slower.

Most of the remaining slow queries had a hash join with an underestimated build side. PostgreSQL up to 9.4 sized its hash table from the estimate. So an underestimate produced long collision chains. PostgreSQL 9.5 resizes the table at runtime from the real number of inserted rows. With both fixes, fewer than 4% of queries were more than 2x slower than with true cardinalities.

**Animation: Share of random plans within 1.5x of the optimum (Leis et al.)**
1. Leis et al. drew 10,000 random plans per query with Quickpick. Without indexes, 44% of them cost at most 1.5x the optimum: many plans are good, so a misestimate rarely lands far off.
2. With primary-key indexes, 39%. With foreign-key indexes too, only 4%: good plans become rare, and the average worst-to-best ratio jumps from 115x to 48,120x.

The paper draws a general lesson. A purely cost-based optimizer can produce very bad plans if it ignores two things: the uncertainty of estimates and the asymptotic complexity of each algorithm. An optimizer should not choose algorithms that rarely give a large benefit over robust ones. Operators should set their parameters (like hash table size) at runtime, not from estimates. The authors also suggest a way to reduce risk: optimizers could consider the distribution of an estimate, not only its single value.

Memory makes a wrong choice less harmful. Leis et al. measured this effect with all data cached. A hash join beat an index nested loop by at most 5x in PostgreSQL and 2x in HyPer. So a wrong choice of the index nested loop is never disastrous there. Random disk I/O would make that factor much larger.

More access paths make the optimizer's job harder, not easier. Leis et al. compared three physical designs on the Join Order Benchmark:

- The worst-to-best cost ratio of random plans averaged 101x with no indexes, 115x with primary-key indexes and 48,120x with primary-key and foreign-key indexes.
- The share of plans within 1.5x of the optimum fell from 44% to 39% to 4%.
- With foreign-key indexes, 40% of queries ran at least 2x slower with PostgreSQL's estimates than with true cardinalities.

Good indexes still improve overall performance. What grows is the penalty for a wrong estimate, because the good plans become rarer and sharper.

> **key:** Estimates are uncertain. So judge a plan by its downside as well as by its expected cost. Prefer algorithms that degrade gracefully, such as hash joins and index nested loops. Avoid algorithms whose cost multiplies when inputs grow, such as plain nested loops. Let operators size themselves at runtime.

> **warn:** Do not read 'disable nested loops' as a universal setting. Leis et al. disabled only nested loops without an index, and only in an experiment. Production fixes usually target the estimate or the one query, as lesson 14 shows.

**Predict:** An optimizer estimates 2 outer rows for a join. The inner side has 50,000 rows and no usable index. The estimated cost is 100,000 units for a plain nested loop and 50,002 for a hash join. Which plan does a purely cost-based optimizer choose? What happens if 5,000 rows truly arrive?

*Answer:* The optimizer chooses the hash join, because 50,002 is less than 100,000. The hash join stays cheap: 55,000 units for 5,000 rows. Now change the estimate to 1 row, and the nested loop wins by 1 unit. With 5,000 real rows, the nested loop would then cost 250 million units, about 4,500 times the hash join's 55,000. So the decision depends on whether the estimate is 1 or 2, and no estimator is reliable enough for a difference that small.

**Quiz:** In Leis et al.'s experiment, why did disabling non-index nested loops remove the timeouts without making any query slower?
A. Because nested loops are always slower than hash joins
B. Because PostgreSQL's nested loop implementation had a bug
C. Because their gain is tiny when estimates are right, but underestimates made them catastrophically slow
D. Because the benchmark had no small tables

*Answer:* C. Because their gain is tiny when estimates are right, but underestimates made them catastrophically slow. A plain nested loop saves only a little over a hash join when it is the right choice. When the optimizer underestimates the outer side, the nested loop multiplies the cost of the inner side. So the removal of a high-risk, low-reward option cost nothing on that workload.

**Quiz:** With foreign-key indexes, 40% of queries ran at least 2x slower than with true cardinalities. What does that show?
A. Indexes slow down queries
B. The optimizer ignores indexes
C. Foreign keys are estimated badly
D. More access paths create more plans whose quality depends on estimates, so the same estimation errors cost more

*Answer:* D. More access paths create more plans whose quality depends on estimates, so the same estimation errors cost more. The indexes raise overall performance. But good plans become rare (4% within 1.5x of optimal), so a misestimate is more likely to pick a bad plan. The paper stresses that this result does not mean indexes hurt.

## Lesson 12: Cached plans and parameters: custom, generic and sniffed plans

Planning a join of many tables can take longer than running it. So applications reuse plans through prepared statements. The database parses and plans a prepared statement once, then executes it many times with different parameter values. The problem is that the best plan can depend on the value. For example, a filter on status matches 1,000 rows for one value and 999,000 for another.

We built a `ticket` table in PostgreSQL 17. It has 1,000,000 rows: 999,000 with status 'closed' and 1,000 with status 'open'. The table has an index on status. ANALYZE knows that the column has 2 distinct values, and it records both frequencies.

PostgreSQL's PREPARE documentation describes the rule. PostgreSQL makes a **custom plan** for each execution, with the actual values. PostgreSQL makes a **generic plan** once, with the parameter value unknown. The default setting is `plan_cache_mode = auto`. In this mode, the first five executions use custom plans, and PostgreSQL records their average estimated cost. Then PostgreSQL builds a generic plan and uses it for later executions if its estimated cost is below that average.

The source file plancache.c adds one detail. Each custom plan's cost includes a charge for planning itself: `1000 * cpu_operator_cost * (relations + 1)`. For this one-table query, the charge is 1000 x 0.0025 x 2 = 5 units. For an unknown parameter, selfuncs.c estimates the selectivity as 1 / (number of distinct values). Here the selectivity is 1/2, which gives 500,000 rows.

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
*Real output, trimmed. A parameter symbol in the plan, in place of a value, marks a generic plan. We ran each plan three times: generic 100.4 to 104.1 ms, custom 86.6 to 89.2 ms.*

The damage here is mild. For 'closed', the generic index scan is about 19% slower than the custom sequential scan. The reason is that the index happens to follow the table's physical order.

Two points still matter. First, the generic plan estimated 500,000 rows for 'open', where 1,000 arrive. In a bigger query, that 500x error would mislead every join above this scan. Second, the decision to switch compared costs that nobody validated against real runtimes.

The fixes are blunt but simple:

- Use `plan_cache_mode = force_custom_plan` for statements whose best plan depends on the value. You then pay planning time on every execution.
- Use `force_generic_plan` when you know that the generic plan is fine and planning is the bottleneck.

SQL Server has the same problem, under the name **parameter sensitivity**, or **parameter sniffing**. SQL Server compiles a stored procedure, an `sp_executesql` batch or a prepared query with the current parameter values. It sniffs those values and optimizes for them. Then it caches that plan for later calls with different values. The workarounds include `OPTION (RECOMPILE)`, which plans each execution with the actual values.

SQL Server 2022 added **Parameter Sensitive Plan (PSP) optimization**, at database compatibility level 160. PSP works like this:

1. At compile time, PSP uses histograms to pick up to three at-risk predicates.
2. PSP builds a **dispatcher plan**. The dispatcher puts each predicate's runtime cardinality into a low, medium or high range (a bucket).
3. PSP keeps a separate cached plan, a **query variant**, for each bucket.

**Animation: SQL Server PSP: one dispatcher, several cached variants**
1. The dispatcher evaluates the predicate's cardinality for the runtime value against boundaries computed from the column histogram at compile time.
2. A rare value lands in the low range and runs a plan compiled for few rows, such as index seeks and nested loops.
3. A common value lands in the high range and gets its own plan, compiled for many rows. Each variant is cached separately, so neither value is stuck with the other's plan.

> **key:** A cached plan freezes one set of estimates. PostgreSQL tries five custom plans. Then PostgreSQL switches to a generic plan if the generic plan's estimated cost is below their average. SQL Server compiles for the first sniffed values, or with PSP keeps one variant per cardinality range. When the best plan depends on the value, force planning on every execution, or make the plan choice value-aware.

**Quiz:** With plan_cache_mode = auto, why can PostgreSQL choose the generic plan even when it is worse for some values?
A. Because the decision compares the generic plan's estimated cost with the average estimated cost of five custom plans, not with each value's best plan
B. Because PostgreSQL never compares plans
C. Because generic plans are always cheaper to execute
D. Because PostgreSQL always keeps the first execution's plan

*Answer:* A. Because the decision compares the generic plan's estimated cost with the average estimated cost of five custom plans, not with each value's best plan. The rule averages estimated costs. A generic plan that is cheaper than that average on paper wins. The generic plan wins even if it is slower than the custom plan for particular values. Also, its estimate for the parameter ignores which value arrives.

**Quiz:** PostgreSQL uses its default settings. A custom plan has 3 entries in its range table, for example three tables listed in FROM with commas. What planning charge does PostgreSQL add to that plan's cost?
A. 0: PostgreSQL does not model planning cost
B. 3 units
C. 1000 x 0.0025 x (3 + 1) = 10 units
D. 1000 units

*Answer:* C. 1000 x 0.0025 x (3 + 1) = 10 units. plancache.c adds 1000 x cpu_operator_cost x (range-table entries + 1). With cpu_operator_cost 0.0025 and 3 entries, the charge is 1000 x 0.0025 x 4 = 10. Explicit JOIN syntax can add join entries to the range table.

## Lesson 13: Deciding at runtime: adaptive joins and Spark's AQE

Estimates can be unreliable. One answer is to postpone decisions until the real row counts are known. Real systems do this at four levels:

1. **Operators that size themselves.** PostgreSQL's hash join grows its hash table as rows arrive (since 9.5, per Leis et al.). The hash join also doubles its batch count when memory runs out, as the prerequisite course showed.
2. **Operators that choose their algorithm.** SQL Server's adaptive join picks a hash join or a nested loop after it reads its first input.
3. **Re-planning between stages.** Spark's Adaptive Query Execution re-optimizes the rest of the plan. It uses statistics from stages that already ran.
4. **Feedback across executions.** SQL Server 2022 has cardinality estimation feedback. The feedback compares estimated and actual rows of a repeating query. On a later run, it tries a different model assumption: correlation, join containment or row goal. SQL Server keeps the new assumption as a Query Store hint only if the query got faster.

SQL Server's **batch mode adaptive join** starts like a hash join: it reads the build input. Batch mode is SQL Server's vectorized execution: it hands a batch of rows to each operator call, not one row. A columnstore index or batch mode on rowstore enables batch mode.

The optimizer has precomputed a **threshold**: the row count where the estimated costs of a hash join and an indexed nested loop cross. If the build input stays below the threshold, the operator switches to a nested loop that probes an index on the other table. The nested loop reuses the rows already read. At or above the threshold, the hash join continues.

Microsoft's example joins order facts with stock items for one quantity value. The threshold is 78 rows. With `Quantity = 360`, 336 rows qualify, so the hash join runs. With `Quantity = 361`, one row qualifies, so the plan switches to the nested loop and an index seek. The same cached plan serves both values, without recompiling.

**Animation: Where the adaptive join threshold comes from (simplified)**
1. Simplified costs: a hash join pays a fixed amount (scanning and hashing the other side) plus a little per row; a nested loop pays an index seek per row. With these made-up constants the lines cross at 78 rows, the threshold in Microsoft's example.
2. Below the crossing the nested loop is cheaper, above it the hash join. The adaptive join waits until it has counted the build rows, then takes the cheaper side of the crossing for the actual count.
3. If the fixed hash cost were larger, the threshold would move right. The optimizer computes it from its cost model at compile time; only the row count is learned at runtime.

Adaptive joins have conditions and costs. Microsoft lists the conditions:

- The database compatibility level must be 140 or higher.
- The statement must be a SELECT.
- The engine must be able to execute the join as both an indexed nested loop and a hash join.
- The hash join must run in batch mode.
- Both alternatives must share the same outer input.

Adaptive joins also have two costs. The operator requests memory as if for a hash join, even when it uses the nested loop. Also, the build phase blocks, where a nested loop would stream.

Spark SQL's **Adaptive Query Execution** (AQE) works at a coarser grain. Spark has enabled AQE by default since Spark 3.2.0. A Spark query runs as stages, and shuffles separate the stages. When a stage finishes, its exact output sizes are known. AQE then re-optimizes the remaining plan with these runtime statistics. The documentation lists the main rewrites:

- **Coalescing post-shuffle partitions**: AQE merges many small shuffle partitions toward an advisory size (64 MB by default). So you do not need to tune the initial partition count.
- **Converting sort-merge join to broadcast hash join**: AQE does this when one side's runtime size falls under the adaptive broadcast threshold. By default, that threshold is the same as `spark.sql.autoBroadcastJoinThreshold`, 10 MB. If you configure a per-partition limit, AQE converts to a shuffled hash join when all partitions fit under that limit.
- **Skew join handling**: AQE splits oversized partitions of a sort-merge join into smaller tasks. AQE replicates the matching side as needed.

**Animation: AQE switches a join after the first stage (simplified)**
1. An illustration with made-up sizes. Static plan: S's filter was estimated to keep 2 GB, so the plan is a sort-merge join with both sides shuffled. Both shuffle stages start.
2. S's stage finishes first: its real output is 8 MB, under the 10 MB threshold. AQE re-plans the join with this runtime statistic.
3. The join becomes a broadcast hash join: S is sent to every task, R's shuffle output is read locally, and both sides skip sorting. The docs note this is not as efficient as planning a broadcast in the first place, but better than continuing the sort-merge join.

Skew detection is a rule on the measured partition sizes. A partition is skewed only if it passes **both** tests:

- The partition is larger than `skewedPartitionFactor` (5 by default) times the median partition size.
- The partition is larger than `skewedPartitionThresholdInBytes` (256 MB by default).

Take five partitions of 90, 95, 100, 110 and 1,200 MB. The median is 100 MB, so the factor test needs more than 500 MB. Only the 1,200 MB partition passes both tests. AQE splits that partition into pieces of about the advisory size. AQE joins each piece with a copy of the matching partition from the other side.

**Animation: Which shuffle partitions AQE treats as skewed**
1. Measured sizes after the shuffle: 90, 95, 100, 110 and 1,200 MB. The median is 100 MB.
2. p4 is above 5 x 100 = 500 MB and above 256 MB, so it is skewed. Without splitting, one task would process 1.2 GB while the others finish in a fraction of the time.

> **key:** Adaptive execution moves decisions to the point where facts are known. Examples are hash tables that resize, joins that pick their algorithm after they count the build rows, and engines that re-plan after each stage. Adaptive execution does not remove the optimizer. The optimizer still chooses thresholds, alternatives and stage boundaries from estimates at compile time.

**Quiz:** An adaptive join has a threshold of 78 rows. The build input produces 40 rows. What happens?
A. The hash join continues as planned
B. The operator switches to the nested loop with index seeks, reusing the 40 rows already read
C. SQL Server recompiles the query
D. Both algorithms run, and SQL Server keeps the faster result

*Answer:* B. The operator switches to the nested loop with index seeks, reusing the 40 rows already read. Below the threshold, the nested loop has the lower estimated cost. Microsoft's documentation notes that the nested loop uses the rows that the hash join build already read. The operator does not re-read the outer input.

**Quiz:** Partition sizes after a shuffle are 200, 210, 220, 230 and 900 MB. Is the 900 MB partition skewed under Spark's default settings?
A. No: it is not more than 5 times the 220 MB median (1,100 MB)
B. Yes: it is over 256 MB
C. Yes: it is the largest
D. No: skew handling applies only to broadcast joins

*Answer:* A. No: it is not more than 5 times the 220 MB median (1,100 MB). Both tests must pass. 900 MB exceeds 256 MB. But 5 x 220 = 1,100 MB, so the factor test fails, and AQE does not split the partition.

## Lesson 14: Fixing a bad plan: estimates first, then hints and learned steering

When a query is slow because of its plan, the earlier lessons suggest an order of work.

1. **Find the first big misestimate.** Run EXPLAIN ANALYZE. Compare estimated and actual rows from the bottom up, and multiply by loops. The lowest node with a large q-error is usually the cause. Every node above that node inherits the error.
2. **Classify the misestimate.** Stale statistics: fix with ANALYZE. Correlated columns in one table: fix with extended statistics, from the prerequisite course. A join-crossing correlation, or skew seen through a join: no statistic fixes it. A parameter that the cached plan did not see: see lesson 12.
3. **Fix the estimate if you can. Steer the plan if you cannot.**

**Animation: A triage path for a slow plan**
1. Start from measurements, not guesses. Errors propagate upward, so the lowest misestimated node is the one to explain.
2. Statistics fixes are the best kind: they correct the estimate for every query, not only this one, and survive data changes.
3. Join-crossing correlations and value-dependent plans have no statistics fix in most systems. Rewrite the query, correct the estimate with a hint, or control plan caching.
4. Forcing a join order or method is last because it freezes a decision that was right for today's data. Document it and revisit it.

Core PostgreSQL has no hint comments, but it offers several ways to steer the plan:

- `join_collapse_limit = 1` keeps explicit JOINs in the order written. Lesson 1 used this setting to force the bad plan. The docs suggest it to control join order.
- `enable_nestloop`, `enable_hashjoin` and similar settings discourage a method; they do not forbid it. Since PostgreSQL 18, the planner prefers any plan with fewer disabled nodes. The planner uses a disabled method only when nothing else works. Set these settings per session or per transaction.
- PostgreSQL computes a `WITH ... AS MATERIALIZED` subquery separately and does not merge it into the outer query. So the subquery acts as an optimization fence. `NOT MATERIALIZED` forces merging.
- PostgreSQL 19 ships the `pg_plan_advice` module. `EXPLAIN (PLAN_ADVICE)` prints the chosen plan as advice, such as `JOIN_ORDER(f d) HASH_JOIN(d)`. Setting `pg_plan_advice.advice` enforces that advice.

The older pg_hint_plan extension adds hints in SQL comments. `Leading(...)` forces a join order, and method hints force algorithms. `Rows(...)` corrects a join's row estimate, either absolutely or by a factor.

```
/*+ Leading(((k c) o)) HashJoin(k c) Rows(k c #20000) */
SELECT count(*)
FROM orders o
JOIN customer c ON c.id = o.customer_id
JOIN country  k ON k.id = c.country_id
WHERE k.name = 'c1' AND o.currency = 'EUR';
```
*pg_hint_plan syntax from its hint list. We did not run it here: our test server does not have the extension. Rows(k c #20000) tells the planner the true size of lesson 7's customer join. The planner then costs the rest of the plan correctly.*

A `Rows` correction to an estimate is usually better than a forced plan. The optimizer still chooses join methods and orders, but now from a correct number. Other systems offer similar controls:

- By default, CockroachDB reorders joins automatically only for subtrees of up to 8 joins (`reorder_joins_limit`). A join hint such as `INNER HASH JOIN` disables reordering, so CockroachDB keeps the written order.
- SQL Server's Query Store can capture a plan and force it. Microsoft notes that plan forcing works even for adaptive join plans.

Every forced plan is a bet that the data will not change. A hint that saved a query today can cause a slow plan after the data grows or the distribution shifts.

Learned optimizers attack the same problem from the other side:

- **Neo** (Marcus et al., 2019) generates plans with a neural network. Neo bootstraps from an existing optimizer and learns from executed queries.
- **Bao** keeps the classic optimizer. Bao learns which set of hints (such as disabling nested loops) to give the optimizer for each query. The lesson 'Steering instead of replacing: bandits, Bao and learned admission' teaches Bao in depth. That lesson is in the course *ML for systems: learned indexes, caching and scheduling*.
- **Learned cardinality estimators** such as MSCN replace or augment histograms.

Han et al.'s benchmark inside PostgreSQL shows the practical limits. Estimation accuracy, measured as q-error, does not reliably predict plan quality. Inference latency, model size, training time and update cost decide whether a method is usable.

> **key:** Fix the estimate before you fix the plan. Statistics help every query and adapt as data changes. Hints and forced plans freeze one decision. When you must steer, prefer a corrected row count (Rows) over a dictated join order. Record why the hint exists.

> **warn:** Settings such as `enable_nestloop = off` change every query in the session. Scope them to one transaction with SET LOCAL. Otherwise, the fix for one query becomes a regression for the next query.

**Predict:** Lesson 7's plan underestimated the customer join 40x. But in memory, the plan ran no slower than a hash plan: about 90 ms both ways in our runs. Is a Rows hint worth adding for this join?

*Answer:* Probably not yet. The plan chosen with wrong estimates performed like the alternative. This result matches Leis et al.'s finding: in memory, an index nested loop is at most a few times slower than a hash join. Hints have a maintenance cost.

The estimate error is still worth knowing about. This query could join more tables later, or the data could move to slower storage. Then the same 146x underestimate could flip a decision, and a fix pays at that point.

**Quiz:** Which fix for a misestimate is the most durable?
A. A pg_hint_plan Leading hint forcing the current best order
B. SET enable_nestloop = off for the application's connection
C. Extended statistics that correct a same-table correlation
D. SET join_collapse_limit = 1 globally

*Answer:* C. Extended statistics that correct a same-table correlation. Statistics correct the estimate itself, and ANALYZE refreshes them as data changes, so every query benefits. Forced orders and global method switches freeze decisions and can hurt other queries.

**Quiz:** In CockroachDB, what happens to join reordering when a query uses an INNER HASH JOIN hint?
A. CockroachDB reorders joins as before
B. CockroachDB ignores the hint if reorder_joins_limit is above 8
C. CockroachDB reorders only hash joins
D. CockroachDB disables reordering and keeps the join order written in the query

*Answer:* D. CockroachDB disables reordering and keeps the join order written in the query. CockroachDB's docs state that a join hint other than plain INNER disables join reordering for that join. So CockroachDB respects the written order.

## Lesson 15: Lab: a DPccp planner, a greedy rival and injected errors

This lab puts lessons 2 to 8 into one Python file of about 95 lines, `qo_lab.py`. The file uses only the standard library. It does five things:

- It represents a query graph with bitmasks.
- It estimates cardinalities under independence.
- It enumerates csg-cmp pairs with DPccp.
- It runs GOO.
- It measures what estimation errors do to the chosen plan.

The whole file runs in under two seconds.

The lab numbers relations 0 to n-1 in breadth-first order. A set of relations is an integer: bit i is 1 when relation i is in the set. So union, intersection and the neighborhood of a set are cheap bit operations.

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
*Part 1: the query graph. subsets() walks the subsets of a bitmask in increasing order. Lesson 4's enumeration needs this order, so that subsets come before supersets.*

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
*Part 2: the two planners. Both take an est() function. So the same code plans with true cardinalities or with corrupted ones.*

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
*Part 3: the error experiment from lesson 8, and the real output of the whole file. A separate test compared dpccp() with brute-force DP on 300 random connected graphs. The optimal costs were identical.*

The output shows four results, line by line:

- On lesson 2's chain, DPccp finds C_out 11,010 with exactly 10 pairs. That count is the #ccp of a 4-chain. GOO happens to find the same plan.
- On the trap chain, GOO's greedy first step costs it 3.75x (600 against 160).
- On a 10-relation star, the enumerator yields 2,304 pairs. That number matches Moerkotte and Neumann's table.
- Bounded errors behave as lesson 8 promised. Within 2x, the plan never changed. Even the worst cases stayed far below the q^2 bound.

Extensions to try:

1. Count the inner-loop iterations of DPsize and DPsub on the same graphs. Reproduce lesson 4's table.
2. Add a choice between a hash join and a plain nested loop, with lesson 11's toy costs. Then inject one underestimate and watch the nested loop appear.
3. Make errors grow with the number of joins, a factor f per join as in lesson 7. Use this growth in place of uniform noise, and compare the regret.
4. Implement Neumann and Radke's budget check. Count connected subsets with lesson 4's enumerator, and stop at 10,000. Beyond that count, switch to GOO.

> **key:** A complete exact join planner is small. It needs bitmask sets, a connected-subgraph enumerator and a dictionary of best plans. Everything hard about real optimizers sits around that core. It includes the estimates that the planner receives and the cost terms per algorithm. It also includes what to do when the search or the estimates are not trustworthy.

**Predict:** Extension 3 makes every join's estimate off by a factor of 3 in the same direction. Do you expect the regret to be larger or smaller than with uniform noise of the same maximum? Why?

*Answer:* Often larger. A fixed error per join does not cancel out. Every 2-way result is 3x off, and every 3-way result is 9x off.

So the estimates weight deep intermediate results differently from shallow ones. Underestimates make deep results look cheap, and overestimates make them look expensive. So plans that differ in where their big results sit change places in the cost ranking. That effect is lesson 7's systematic underestimation, and the extension exists to measure its cost.

**Quiz:** Why does dpccp() never need to check that S1 and S2 are disjoint and connected?
A. Because the enumerator only generates csg-cmp pairs, which are connected, disjoint and adjacent by construction
B. Because Python sets enforce it
C. Because GOO checks it first
D. Because cross products are allowed

*Answer:* A. Because the enumerator only generates csg-cmp pairs, which are connected, disjoint and adjacent by construction. That is the point of DPccp. The enumeration has built in all the tests that DPsize and DPsub perform in their inner loop. So every pair that the enumerator yields is a valid join.

**Quiz:** In the error experiment, why can the trap query's regret never exceed 6.88, however large q gets?
A. Because the q^2 bound caps it
B. Because DPccp rejects bad plans
C. Because 6.88 is the ratio of the most expensive possible plan for that query to the optimum: no choice can be worse
D. Because the random factors average out

*Answer:* C. Because 6.88 is the ratio of the most expensive possible plan for that query to the optimum: no choice can be worse. Regret is the chosen plan's true cost divided by the optimum. The trap query has only a few plans, and the worst plan costs 6.88 times the best. Once errors are large enough to pick that plan, they cannot do more harm.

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
