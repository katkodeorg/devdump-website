# Relational operators: joins, aggregation and planning

How a database runs SQL: access paths, pull-based operator trees, joins including semi, anti and outer, sorting and aggregation that spill, query rewrites, join search, row estimates and parallel plans.

Storage, I/O and distributed · Core · 12 lessons · about 170 minutes · https://devdump.katkode.com/courses/relational-operators

Why it matters: Joins and scans run over the index structures of a storage engine.

Prerequisites: [B-trees vs LSM-trees and compaction](https://devdump.katkode.com/courses/btree-vs-lsm-compaction.md)

## What you will learn

- Read an EXPLAIN plan tree and explain startup cost, total cost, rows and loops
- Explain how correlation, caching and visibility decide between sequential, index, bitmap and index-only scans
- Trace nested loop, merge and hash joins, including semi, anti and outer variants, on small inputs
- Explain why the best join flips with row counts and compute I/O costs of block nested loop, sort-merge and Grace hash
- Compute external sort passes and choose between hash and sort for aggregation, DISTINCT and set operations
- Explain how pushdown, subquery flattening, equivalence classes and join removal reshape a query before costing
- Estimate selectivity from histograms and MCV lists, and fix correlated-column misestimates with extended statistics
- Explain DP join search, GEQO and parallel plans, and why row misestimates cause slow plans

## Lesson 1: A query plan is a tree of operators that pull rows

SQL says *what* rows you want, not *how* to find them. The same query can be answered by reading a whole table, by walking a B-tree index (from the previous course), or by joining tables in different orders with different algorithms. Every choice returns the same rows, but run times can differ by orders of magnitude.

The **planner** (also called the optimizer) picks one way to run the query. The **executor** then runs it. This course is about the pieces the executor runs, called **relational operators**, and how the planner chooses between them. We use PostgreSQL as the running example because its docs and source explain every step. Its **EXPLAIN** command prints the plan the planner chose, without running the query, and we will read its output throughout.

A plan is a tree of **plan nodes**. The leaves are **scan nodes** that return raw rows from a table: a sequential scan reads every page, an index scan walks an index, a bitmap scan collects row locations from an index and then reads the pages in physical order. Lesson 2 explains and costs each one.

Above the scans sit nodes for joins, sorting and aggregation. Most nodes can also do **selection** (drop rows that fail a condition, shown as `Filter:` in EXPLAIN) and **projection** (compute only the output columns needed).

A join node has two children. By convention the first is called the **outer** input and the second the **inner** input; lesson 3 shows why the names fit. Our examples use `tenk1` and `tenk2`, two tables from PostgreSQL's regression test database that the docs use throughout. Each has 10000 rows (hence "ten k"), and its column `unique1` holds every number from 0 to 9999 exactly once.

**Animation: One plan tree, pulled from the top**
1. The plan for a two-table join with ORDER BY, from the PostgreSQL EXPLAIN docs. Leaves read tables, the middle joins, the top sorts. Rows flow up the arrows.
2. The client asks the top node for a row. Sort cannot answer yet: it must see every input row before it knows which one is first, so it asks the Hash Join below it.
3. Hash Join first drains its inner child. The bitmap scans find the 100 rows of tenk1 with unique1 < 100, and Hash loads them into an in-memory hash table.
4. Now Hash Join pulls tenk2 one row at a time from the Seq Scan and looks each one up in the hash table. 10000 rows are scanned, 100 match and go up.
5. Only after the join reports it is done can Sort sort its 100 rows and hand the first one to the client. Sort is a blocking node; the scans and the probe were pipelined.

PostgreSQL's docs call the executor a **demand-pull pipeline**: each time a node is called it must deliver one more row or report that it is done. A parent pulls from its children only when it needs a row.

This gives two kinds of node. **Pipelined** nodes such as a scan with a filter pass each row up as soon as they have it. **Blocking** nodes such as Sort, or the Hash that builds a hash table, must consume their whole input before producing anything.

This design is the **iterator model** of Goetz Graefe's Volcano system (IEEE TKDE, 1994). Every operator is an iterator with three procedures. `open` prepares its state, for example allocating a hash table, and opens its inputs, so opening the top operator initializes the whole tree recursively. `next` is called repeatedly and returns one row, calling its inputs' next only when it needs more input, until it reports end of stream. `close` shuts the tree down recursively. An operator never knows what kind of operator feeds it.

PostgreSQL's executor has the same shape, plus calls to restart a child from the beginning (`ExecReScan`, which a nested loop uses on its inner side) and to mark and restore a position (used by merge join), both in execAmi.c. Batch-at-a-time and compiled alternatives to this model are covered in columnar-vectorized-execution.

```
EXPLAIN SELECT * FROM tenk1 ORDER BY unique1;

 Sort  (cost=1109.39..1134.39 rows=10000 width=244)
   Sort Key: unique1
   ->  Seq Scan on tenk1  (cost=0.00..445.00 rows=10000 width=244)
```
*From the PostgreSQL docs (Using EXPLAIN). Indentation shows the tree: Seq Scan is the child of Sort.*

Each EXPLAIN line shows four estimates: **startup cost** (work before the first row can come out), **total cost** (work to return all rows), **rows** (rows this node *emits*, not rows it reads) and **width** (average bytes per row).

Costs are in arbitrary units where one sequential page read costs `seq_page_cost` = 1.0 by default (a planner setting). Two more settings price CPU work: `cpu_tuple_cost` = 0.01 is charged for each row a node processes, and `cpu_operator_cost` = 0.0025 for each operator or function it evaluates, such as one comparison in a WHERE condition. So a sequential scan is estimated as its pages times seq_page_cost plus its rows times cpu_tuple_cost. A parent's cost includes all of its children. Look at the Sort above: its startup cost 1109.39 is almost its total 1134.39, because nearly all its work happens before the first row.

$$
\text{cost}_{\text{seq scan}} = \text{pages} \times \texttt{seq\_page\_cost} + \text{rows} \times \texttt{cpu\_tuple\_cost} = 345 \times 1.0 + 10000 \times 0.01 = 445
$$
*The docs' tenk1 table has 345 pages and 10000 rows. Defaults: seq_page_cost 1.0, cpu_tuple_cost 0.01.*

**Predict:** Now run `EXPLAIN SELECT * FROM tenk1 WHERE unique1 < 7000`. About 7000 of 10000 rows pass. Does the estimated cost of the Seq Scan go up, go down, or stay at 445?

*Answer:* It goes **up**, to 470. The scan still has to read all 345 pages and look at all 10000 rows; it just emits fewer (rows=7000). Checking the condition costs one `cpu_operator_cost` (0.0025) per row, so 10000 x 0.0025 = 25 is added. A filter on a sequential scan never saves reading; only an index can skip pages.

**Animation: Where the 445 and 470 come from**
1. SELECT * FROM tenk1: 345 sequential page reads at seq_page_cost 1.0 plus 10000 rows at cpu_tuple_cost 0.01. Total 445, matching EXPLAIN.
2. Add WHERE unique1 < 7000: every row is still read, and each one now costs one operator call (cpu_operator_cost 0.0025). The total rises by 25 to 470 even though fewer rows come out.

> **key:** A plan is a tree of operators. Leaves scan, inner nodes join, sort and aggregate, and rows are pulled upward one at a time. The `rows` number is what a node emits, and a node's cost includes everything below it.

> **warn:** Cost units are not milliseconds. They are relative estimates the planner uses to compare plans. To see real time, use EXPLAIN ANALYZE, which actually runs the query.

**Quiz:** A plan shows `Sort (cost=1109.39..1134.39 rows=10000)` above a Seq Scan costing 445. Why is the Sort's startup cost so close to its total cost?
A. Sorting 10000 rows is cheap, so both numbers are small
B. Sort must read and sort all of its input before it can return the first row
C. The startup cost counts only the time to send rows to the client
D. The planner charges the Seq Scan twice

*Answer:* B. Sort must read and sort all of its input before it can return the first row. Sort is a blocking node. Its first output row is the smallest key, which it cannot know until it has seen every input row. So almost all the work (the child scan plus the sort) lands in the startup cost, and returning the rows afterwards adds only 25 units.

**Quiz:** An Index Scan below a LIMIT 2 shows `cost=0.29..70.27 rows=10`. The planner assumes rows are spread evenly over the scan. About what total cost does it give the Limit node?
A. 70.27, the child's full cost
B. 0.29, only the startup cost
C. About 14.3
D. About 7.0, one tenth of the child

*Answer:* C. About 14.3. The Limit stops after 2 of the expected 10 rows, so it pays the startup cost plus 2/10 of the rest: 0.29 + (70.27 - 0.29) x 0.2 = 14.29. The docs show this exact plan with Limit cost 0.29..14.28. This is why LIMIT can change which plan wins: plans with a low startup cost become attractive.

## Lesson 2: Access paths: sequential, index, bitmap and index-only scans

Before any join, the planner must decide how to read each table. Take `SELECT * FROM tenk1 WHERE unique1 < N`. It can read all 345 pages and test every row (a **sequential scan**). It can walk the B-tree on `unique1` and fetch only the matching rows (an **index scan**). Or it can collect the matching row locations from the index first and then read their pages in page order (a **bitmap scan**). Each way of reading one table is an **access path**.

The rows themselves live in the table's main storage, which PostgreSQL calls the **heap**. Every index entry points to a row by its **TID** (tuple ID): a page number plus a slot within that page. All PostgreSQL indexes are secondary in this sense, so an ordinary index scan reads index pages and then heap pages.

The planner prices pages with two settings. `seq_page_cost` = 1.0 is a page read as part of a sequential series; `random_page_cost` = 4.0 is a page fetched out of order. The docs note that random reads from durable storage really cost much more than four sequential ones, but the default is 4.0 because most random accesses, such as indexed reads, are assumed to hit cache.

A third setting, `effective_cache_size` (default 4 GB), is not memory the server allocates. It only tells the planner how much cache one query can expect, which feeds its estimate of how many index-driven page fetches will really go to storage.

Start with one row. EXPLAIN in the docs shows `Index Scan using tenk1_unique1` for `unique1 = 42` with cost 0.29..8.30. PostgreSQL's B-tree costing (`btcostestimate` and `genericcostestimate` in selfuncs.c) gives the pieces: the startup 0.29 is CPU for the descent, about $\lceil \log_2 10000 \rceil = 14$ comparisons plus 50 cpu_operator_cost per tree level; then one index leaf page and one heap page, each at random_page_cost; then a little CPU per index entry and per row.

This is the per-probe price that lesson 4 builds on. There the docs show 7.90 instead of 8.30 for the same lookup inside a nested loop, because the planner expects repeated probes to find some pages already cached.

$$
\underbrace{0.29}_{\text{descent CPU}} + \underbrace{1 \times 4.0}_{\text{index leaf page}} + \underbrace{1 \times 4.0}_{\text{heap page}} + \underbrace{0.01 + 0.005 + 0.0025}_{\text{row, index entry, operator}} \approx 8.30
$$
*Cost of fetching one row through tenk1_unique1, decomposed with PostgreSQL's default cost settings. It matches the docs' 0.29..8.30.*

With many rows, everything depends on where the matching rows sit in the heap. The **correlation** statistic, gathered by ANALYZE (the command that samples a table and stores per-column statistics, lesson 10), runs from -1 to +1 and measures how well the physical row order follows the column's sorted order. In tenk1, `unique2` was loaded in order (correlation 1.0 in our ANALYZE) while `unique1` is scattered (0.009).

`cost_index` in costsize.c brackets the heap I/O between two cases. Uncorrelated: estimate the distinct pages touched with the Mackert and Lohman formula, which accounts for revisiting pages in a buffer, and charge each at random_page_cost. Perfectly correlated: the matching rows are packed into about selectivity x pages consecutive pages (selectivity is the fraction of rows that pass the condition), so charge the first at random_page_cost and the rest at seq_page_cost. It then interpolates between them using the correlation squared.

$$
\text{IO} = \text{IO}_{\max} + c^2\,(\text{IO}_{\min} - \text{IO}_{\max}),\qquad \text{IO}_{\max} = \text{PF}_{ML} \times 4.0,\quad \text{IO}_{\min} = 4.0 + (\lceil s\,T \rceil - 1) \times 1.0
$$
*c is the index correlation, s the selectivity, T the table's pages. For a table smaller than the cache share, the Mackert and Lohman page count is PF = min(2TNs / (2T + Ns), T), where N is the row count, so Ns is the rows fetched.*

**Animation: Index scan heap cost vs sequential scan on tenk1 (simplified)**
1. Correlation 0 (unique1). The model's heap cost climbs to 345 pages x 4.0 = 1380 within about 1000 rows and passes the seq scan's 470 at about 140 rows. Points are real PostgreSQL index scan costs, forced with the other scans disabled.
2. Correlation 1 (unique2). Matching rows share pages in order, so the line stays below 470 until about 8970 rows. PostgreSQL chose an index scan for unique2 < 7000 (451.79) and a seq scan for unique2 < 9000.
3. Correlation 0.5 counts only a quarter of the way, because the interpolation uses c squared. Simplified model: it leaves out index page reads and their CPU, which is why the real points sit a little above the line.

```
EXPLAIN SELECT * FROM tenk1 WHERE unique1 < 5000;
 Seq Scan on tenk1  (cost=0.00..470.00 rows=5000 width=244)

EXPLAIN SELECT * FROM tenk1 WHERE unique2 < 5000;
 Index Scan using tenk1_unique2 on tenk1  (cost=0.29..323.79 rows=5000 width=244)

-- unique1 again, with enable_seqscan and enable_bitmapscan off
 Index Scan using tenk1_unique1 on tenk1  (cost=0.29..1527.69 rows=5000 width=244)
```
*Run here on PostgreSQL 17 with the regression suite's tenk1 data loaded (345 pages, as in the docs). Same predicate, same selectivity, opposite choice: only the correlation differs.*

A **bitmap scan** sits between the two. A Bitmap Index Scan walks the index and records each matching TID in an in-memory bitmap organized by heap page. Several bitmaps can be combined with BitmapAnd or BitmapOr, which is how one query can use separate indexes on two columns. The Bitmap Heap Scan above it then visits the pages in physical order, each page once, so any index order is lost.

Its cost per page slides from random_page_cost toward seq_page_cost as the fraction of the table it touches grows (by the square root of that fraction, in `cost_bitmap_heap_scan`). That is why the planner uses it for the middle range: in our runs, unique1 < 100 up to unique1 < 3000 chose a bitmap scan, and unique1 < 5000 a sequential scan.

**Animation: Index order vs bitmap page order**
1. Six matching index entries in key order, written page.slot. A plain index scan follows this order: pages 3, 0, 3, 1, 0, 2. Pages 3 and 0 are visited twice, and each jump is a random read.
2. A Bitmap Index Scan instead records each TID under its page. No heap page has been read yet; the bitmap lives in memory.
3. The Bitmap Heap Scan reads pages 0, 1, 2, 3 in physical order, each exactly once: 4 page reads instead of 6. The rows now come out in page order, not key order.
4. Lossy mode: if the bitmap would exceed work_mem (the memory one sort, hash or bitmap may use, 4 MB by default), tidbitmap.c keeps one bit per page. Every row on those pages is rechecked: EXPLAIN ANALYZE counts Rows Removed by Index Recheck.

```
-- 1,000,000 rows on 8334 pages (file 8384 blocks, last 50 empty); random a
SET work_mem = '64kB';
EXPLAIN (ANALYZE, TIMING OFF) SELECT count(pad) FROM big WHERE a < 200000;
   ->  Bitmap Heap Scan on big  (... rows=187232) (actual rows=190647 loops=1)
         Recheck Cond: (a < 200000)
         Rows Removed by Index Recheck: 752475
         Heap Blocks: exact=575 lossy=7759

SET work_mem = '4MB';
         Heap Blocks: exact=8334
```
*Run here on PostgreSQL 17 on a separate 1,000,000-row table, big (abridged; parallel query and other scan types off). Heap Blocks counts pages visited: 575 + 7759 = 8334, every page holding rows, since each holds about 120. With 64 kB, 7759 went lossy and 752475 rows were fetched only to fail the recheck.*

An **index-only scan** answers the query from the index alone when every column it needs is in the index, for example `SELECT unique1 FROM tenk1 WHERE unique1 < 1000`. The catch is visibility: whether a row version is visible to this transaction is recorded only in the heap. PostgreSQL keeps a **visibility map** with an all-visible bit per heap page, set when every row on it is visible to all transactions (a second bit marks all-frozen pages). If the bit is set, the heap is skipped; if not, the scan fetches the heap row anyway. Why recently changed pages lose the bit is covered in mvcc-isolation-levels.

EXPLAIN ANALYZE counts the misses as `Heap Fetches`. In our run on a copy of tenk1 it showed 0, then 619 after updating 300 rows (every row on the touched pages now needs a check), then 0 again after VACUUM set the bits back.

> **key:** An access path is chosen by cost, and the cost of an index scan is dominated by heap pages: how many distinct pages the matching rows touch, and whether they are read in order. Selectivity alone does not decide it; physical order (correlation), cache assumptions and visibility do too.

> **warn:** Do not read `Index Scan` as always better than `Seq Scan`. Past a few percent of an uncorrelated table, random heap fetches cost more than reading every page once. On tenk1 a plain index scan already lost at about 1%, and by unique1 < 5000 even the page-ordered bitmap scan lost to a sequential scan.

**Quiz:** On a copy of tenk1, `unique1 < 5000` used a Seq Scan (cost 470). After `CLUSTER tenk3 USING tenk3_unique1` and ANALYZE, the same query uses an Index Scan costing 323.79. What changed?
A. CLUSTER built a new index that is smaller and cheaper to read
B. The selectivity estimate dropped, so fewer rows are expected
C. The table was rewritten in unique1 order, so correlation went from about 0.009 to 1 and heap fetches became nearly sequential
D. CLUSTER marked every page all-visible, which enabled an index-only scan

*Answer:* C. The table was rewritten in unique1 order, so correlation went from about 0.009 to 1 and heap fetches became nearly sequential. CLUSTER physically reorders the heap by the index. ANALYZE then measures correlation 1, and cost_index charges the matching pages (173 of 345) mostly at seq_page_cost instead of 4.0 each. The estimate stayed at 5000 rows and the plan is a plain Index Scan, not index-only.

**Quiz:** EXPLAIN ANALYZE shows `Heap Blocks: exact=575 lossy=7759` and `Rows Removed by Index Recheck: 752475` on a Bitmap Heap Scan. What is the most direct fix?
A. Give the query more work_mem so the bitmap can keep exact row slots for every page
B. Raise random_page_cost so the planner avoids bitmap scans
C. Run VACUUM so the visibility map is up to date
D. Add a second index so BitmapAnd can be used

*Answer:* A. Give the query more work_mem so the bitmap can keep exact row slots for every page. Lossy pages appear when the TID bitmap would exceed work_mem, so it keeps only a bit per page and every row on those pages is rechecked. In our run, 4 MB instead of 64 kB gave exact=8334 and no recheck losses. Visibility and extra indexes do not change bitmap memory.

## Lesson 3: Three ways to join two tables

All PostgreSQL joins combine exactly two inputs; bigger joins are trees of two-input joins. The docs list three algorithms: **nested loop**, **merge join** and **hash join**. We will run all three on the same tiny inputs.

R has join keys 7, 2, 9, 5 (4 rows). S has keys 5, 9, 1, 7, 5, 3 (6 rows). The correct answer is 4 rows: 7 with 7, 9 with 9, and 5 with each of the two 5s in S.

**Nested loop**: for each row of the *outer* input, scan the whole *inner* input and keep the pairs that satisfy the join condition. It is the simplest algorithm and the only one that works for any condition, such as `t1.hundred < t2.hundred`. Its cost is roughly outer rows times the cost of one inner scan.

**Animation: Nested loop: every outer row against every inner row**
1. Outer row 7 is compared with all 6 inner rows. One match, at the fourth inner row. 6 comparisons so far.
2. Outer row 2: all 6 inner rows are scanned again and none match. The work is wasted but still paid. 12 comparisons.
3. Outer row 9 matches the second inner row. 18 comparisons.
4. Outer row 5 matches two inner rows. Done: 4 x 6 = 24 comparisons to find 4 result rows.

Nested loop becomes good when the inner scan is an **index scan**. The executor plugs the current outer row's key into the inner index lookup (`Index Cond: (unique2 = t1.unique2)` in EXPLAIN), so each loop costs one B-tree descent instead of a full scan (lesson 2 prices one such lookup at about 8 cost units). With few outer rows this is often the cheapest plan of all.

**Merge join**: sort both inputs on the join key, then walk them together with one pointer each, always advancing the pointer at the smaller key. Each input is scanned once. The sort can be an explicit Sort node, or free if an index already returns rows in key order. If the outer side has duplicate keys, the executor *marks* the first matching inner row and *restores* to it for the next outer row.

**Animation: Merge join: two sorted inputs, two pointers**
1. Both inputs are sorted. Compare 2 with 1: the inner key is smaller, so 1 cannot match anything later in R. Advance the inner pointer.
2. Compare 2 with 3: now the outer key is smaller, so 2 has no partner anywhere in S. Advance the outer pointer.
3. Compare 5 with 3: inner is smaller. Advance the inner pointer.
4. 5 equals 5: emit a joined row. The executor marks this inner position, because the next outer row might also be 5 and need to rescan from here.
5. The next inner row is also 5: emit a second row. Duplicates on the inner side are simply walked over.
6. Inner 7 ended the run of 5s. Advance outer to 7. It is not 5, so no restore to the mark is needed. 7 equals 7: emit.
7. Advance both to 9: emit. Either input is now exhausted, so the join ends. Each input was walked once: 4 outer steps and 6 inner steps.

**Hash join**: first read the inner input and load it into an in-memory hash table keyed on the join columns (the **build** phase). Then stream the outer input and look up each row's key in the table (the **probe** phase). Both inputs are read once, and neither needs to be sorted. The figure uses key mod 4 as a toy hash; PostgreSQL uses a real hash function and many more buckets.

**Animation: Hash join: build a table on R, probe it with S**
1. Build phase starts. Simplified hash function: bucket = key mod 4. The hash table has 4 empty buckets.
2. Insert build rows 7 (7 mod 4 = 3) and 2 (bucket 2). Each insert is one hash plus one append.
3. Insert 9 and 5: both land in bucket 1, a collision. The build side is done after 4 inserts, one pass over R.
4. Probe phase: stream S. Row 5 hashes to bucket 1, which holds 9 and 5. Two key checks, one match, emitted at once.
5. Row 9 also goes to bucket 1: two checks, one match. Running total: 4 checks.
6. Row 1 goes to bucket 1 too. Two checks, no match. Collisions cost extra checks but never wrong answers, because keys are compared exactly.
7. Row 7 goes to bucket 3, holding only 7: one check, one match. Total 7 checks.
8. The second 5 goes to bucket 1: two checks, one match. Total 9 checks.
9. Row 3 goes to bucket 3: one check, no match. Done: 10 key checks plus 4 inserts, versus 24 comparisons for the nested loop. Same 4 result rows.

> **key:** Nested loop: cost about outer x inner-scan, works for any condition, great with an inner index and few outer rows. Merge join: one pass over each sorted input, needs sorted inputs and an equality key. Hash join: one pass over each input, needs an equality key and memory for the build side.

> **tip:** In EXPLAIN, the first child of a join is the outer input and the second is the inner. For a hash join the inner child is wrapped in a `Hash` node: that is the side being built into the table.

**Quiz:** A query joins on `t1.hundred < t2.hundred` (an inequality). Which join algorithm can PostgreSQL use for this condition?
A. Hash join, because it is the fastest
B. Merge join, because both sides can be sorted
C. Nested loop, checking the condition for each pair
D. None; inequality joins are not supported

*Answer:* C. Nested loop, checking the condition for each pair. Hash join needs equal keys to land in the same bucket, and PostgreSQL's merge join works on equality clauses of the form outerKey = innerKey. Only nested loop can evaluate an arbitrary condition, which EXPLAIN shows as a `Join Filter` on the Nested Loop node (the docs show this condition in an example plan).

**Quiz:** The outer side of a join yields 10 rows after a filter. The inner table has 10000 rows and a B-tree index on the join key. Which plan is most likely cheapest?
A. Nested loop with an index scan on the inner side
B. Hash join, building on the 10000-row table
C. Merge join after sorting both sides
D. Nested loop with a sequential scan of the inner side

*Answer:* A. Nested loop with an index scan on the inner side. Ten index lookups touch only a few pages each, while a hash join must read all 10000 inner rows once. The PostgreSQL docs show exactly this case (unique1 < 10) choosing Nested Loop with an inner Index Scan. A nested loop with a sequential inner scan would read the 10000-row table 10 times.

## Lesson 4: When each join wins: row counts, probes and memory

The planner does not pick a join algorithm by rule of thumb. It estimates a cost for every applicable algorithm and keeps the cheapest. The PostgreSQL docs show how sharply the winner changes with the number of outer rows, using the same two 10000-row tables.

```
WHERE t1.unique1 < 10 AND t1.unique2 = t2.unique2
 Nested Loop  (cost=4.65..118.50 rows=10 width=488)
   ->  Bitmap Heap Scan on tenk1 t1  (cost=4.36..39.38 rows=10 width=244)
   ->  Index Scan using tenk2_unique2 on tenk2 t2  (cost=0.29..7.90 rows=1 width=244)

WHERE t1.unique1 < 100 AND t1.unique2 = t2.unique2
 Hash Join  (cost=226.23..709.73 rows=100 width=488)
   ->  Seq Scan on tenk2 t2  (cost=0.00..445.00 rows=10000 width=244)
   ->  Hash  (cost=224.98..224.98 rows=100 width=244)
```
*Abridged from the PostgreSQL docs. Same tables, ten times more outer rows, different algorithm.*

The 7.90 per probe is lesson 2's single-row index lookup (8.30 on its own), a little cheaper here because the planner expects repeated probes to find some pages cached. The docs explain the first total: the outer scan (39.38) plus one inner index scan per outer row (10 x 7.90 = 79.0), plus a little CPU for the join itself. That is 118.38 before the small join CPU, against the reported 118.50.

With 100 outer rows, 100 probes would cost about 790, more than simply reading tenk2 once (445) and probing a hash table built from the 100 rows.

**Animation: Inner-side cost: index nested loop vs hash join**
1. Simplified model using the docs' numbers: each inner index probe costs 7.90, while a hash join reads tenk2 once for 445. The lines cross near 56 outer rows. Real costing also adds CPU per row and the hash build.
2. At 10 outer rows the loop costs 79, far below 445: the docs' plan for unique1 < 10 is a Nested Loop. At 100 rows it would cost 790, and the docs' plan for unique1 < 100 is a Hash Join.
3. If probes were cheaper (say 3.0, more pages cached), the crossover moves out to about 148 rows. The best algorithm depends on both the row estimate and the per-probe cost.

**Predict:** The planner estimated 10 outer rows and chose the nested loop. At run time the filter actually passes 5000 rows. Using the 7.90 per probe from the docs, roughly how does the loop's inner cost compare with the hash join's one scan of 445?

*Answer:* 5000 x 7.90 = 39,500 units, about 89 times the 445 a single scan of tenk2 would cost. The plan was optimal *for the estimate* and badly wrong for reality. This is why wrong row estimates, not wrong algorithms, are the usual cause of slow plans, and why lesson 10 is about estimates.

Hash join has its own risk: memory. The hash table may use up to `work_mem` x `hash_mem_multiplier`, which is 4 MB x 2.0 = 8 MB with PostgreSQL's defaults. `work_mem` (lesson 2) caps the memory of one sort, hash or bitmap before it writes to temporary files, and `hash_mem_multiplier` lets hash-based operations use that many times more, because, as the docs put it, hash-based operations are more sensitive to memory availability than sort-based ones. If the build side is bigger, the join splits both inputs into **batches** by hash value, following the hybrid hash join (DeWitt and colleagues, 1984), in the adaptive form of Zeller and Gray (1990) that PostgreSQL's source cites. It is called hybrid because it combines two methods: a plain in-memory hash join for the first batch and disk partitioning for the rest.

Batch 0 is joined in memory while the others are written to temporary files and joined later, one batch at a time. Matching keys always share a batch because they have the same hash. The number of batches is a power of two, and the executor doubles it if a batch still turns out too big.

**Animation: Hash join in two batches when memory runs out**
1. Suppose R does not fit in memory, so the join uses nbatch = 2. Each key gets a batch number from hash bits above the bucket bits. With our toy hash that is floor(key / 4) mod 2: R keys 2 and 9 fall in batch 0, and 7 and 5 in batch 1.
2. Build: batch 0 rows (2, 9) go into the in-memory hash table. Batch 1 rows (7, 5) are written to a temporary file for later. Memory now holds only half of R.
3. Probe: S rows are hashed the same way. Batch 0 rows (9, 1, 3) probe the table now; 9 finds its match. Batch 1 rows (5, 7, 5) are written to their own temp file instead.
4. Batch 1: reload R's 7 and 5 from disk into a fresh hash table, then read S's 5, 7, 5 back and probe. Three more matches. Total: the same 4 rows, at the price of writing and rereading part of both inputs.

> **warn:** `work_mem` is a limit per sort or hash operation, not per query. A plan with three hash joins and a sort can use several multiples of it, and many sessions can do so at once. Raising it globally to fix one query can exhaust memory.

> **tip:** EXPLAIN ANALYZE prints `Buckets: 1024  Batches: 1  Memory Usage: 35kB` on a Hash node. `Batches` above 1 means the build side spilled to disk. Also watch for a Memoize node in nested loops: it caches inner results for repeated parameter values.

Cost units hide the classic textbook analysis, which counts only page I/Os. Let the outer table R have M pages and m rows, the inner table S have N pages, and give the join B buffer pages. The CMU 15-445 notes work an example with M = 1000, m = 100,000, N = 500 and B = 100:

- **Simple nested loop**, reading S once per R row: M + m x N = 50,001,000 I/Os.
- **Block nested loop**: hold B - 2 pages of R at a time, use one buffer to read S and one for output, so S is read once per chunk: M + ceil(M / (B - 2)) x N = 1000 + 11 x 500 = 6500.
- **Index nested loop**: M + m x C, where C is the cost of one index probe.
- **Sort-merge**: externally sort both (lesson 7) and merge once: 4000 + 2000 + (1000 + 500) = 7500.
- **Grace hash join**: 3 x (M + N) = 4500.

Grace hash join first reads both tables and writes each into B - 1 partitions on disk by a hash of the join key, 2(M + N) I/Os; then it reads each pair of matching partitions once, building a table on one and probing with the other, M + N more. It works in one partitioning pass only if each build partition fits in memory, about N / (B - 1) pages in B - 2 buffers, which means B must be a little above the square root of the smaller table: here B of at least 24 pages for N = 500 (the square root is 22.4). With fewer buffers, partitions must be split again recursively.

This is the batching of PostgreSQL's hash join above: its batches are Grace partitions, and the hybrid hash join keeps batch 0 in memory instead of writing it out, which saves that batch's I/O.

**Animation: Page I/Os for R (1000 pages) join S (500 pages)**
1. B = 100 buffers: block nested loop 6500, sort-merge 7500 (two-pass sorts), Grace hash 4500. Computed from the CMU 15-445 formulas; simple nested loop would be 50,001,000 and is left off the scale.
2. B = 25: block nested loop jumps to 22,500 (S as the smaller outer table, read in 22 chunks), sort-merge needs a third pass for R (9500), and Grace hash stays at 4500 because 25 buffers still exceed its square-root threshold.

**Quiz:** R has 1000 pages and S has 500. Building on S, what is roughly the fewest buffer pages B that lets Grace hash join finish with a single partitioning pass?
A. About 24, since each of the B - 1 partitions of S must fit in about B - 2 buffers
B. About 10, since 10 partitions of 50 pages are small
C. At least 501, so all of S fits in memory
D. About 1000, the size of the larger table

*Answer:* A. About 24, since each of the B - 1 partitions of S must fit in about B - 2 buffers. With B buffers, S is split into B - 1 partitions of about 500 / (B - 1) pages, and each must fit in memory during the build. B = 24 gives 22 pages per partition in 22 buffers; B = 23 gives 23 pages for only 21 buffers, too many. That is close to the square root of 500 (22.4). Needing all of S in memory would be a plain in-memory hash join.

**Quiz:** EXPLAIN ANALYZE shows a Hash node with `Batches: 16`. What does that tell you?
A. The hash table had 16 buckets
B. The build side did not fit in hash memory, so both inputs were split and partly written to temp files
C. The join ran on 16 parallel workers
D. The planner tried 16 join orders

*Answer:* B. The build side did not fit in hash memory, so both inputs were split and partly written to temp files. Batches count partitions of the hash join. More than one means the inner input exceeded work_mem x hash_mem_multiplier, so rows of later batches were written to and reread from disk. Remedies: give the operation more memory, build on a smaller input, or filter rows earlier.

**Quiz:** Which input should a hash join normally build its hash table on?
A. The larger input, so probing is cheaper
B. Whichever comes first in the FROM clause
C. The input that is already sorted
D. The smaller input, so the table fits in memory

*Answer:* D. The smaller input, so the table fits in memory. Build cost and memory grow with the build side, while each probe is a constant-time lookup either way. Building on the smaller input keeps the table in memory and avoids batching. In the docs' plan the Hash node sits over the 100-row tenk1 scan, not the 10000-row tenk2.

## Lesson 5: Semi-joins, anti-joins and outer joins

Back to R = 7, 2, 9, 5 and S = 5, 9, 1, 7, 5, 3. The inner join returned 4 rows, with 5 twice because S holds two 5s. Now ask a different question: *which R rows have a partner in S?* `SELECT k FROM r WHERE EXISTS (SELECT 1 FROM s WHERE s.k = r.k)` returns 5, 7, 9, each once. And *which R rows have no partner?* `NOT EXISTS` returns just 2.

The first is a **semi-join**: emit an outer row once, as soon as one match is found, and stop looking. The second is an **anti-join**: emit an outer row only when no match exists. Both emit each outer row at most once, with only its own columns. That is not the same as an inner join followed by DISTINCT, which would also merge rows that were already duplicates in R.

**Animation: Hash semi-join and anti-join: probe R into a table built on S**
1. S is built into a hash table with the toy hash key mod 4: 5, 9, 1, 5 land in bucket 1 and 7, 3 in bucket 3; buckets 0 and 2 stay empty. Now each R row probes once.
2. R row 7 goes to bucket 3. The first entry is 7: a match after 1 check. The semi-join emits 7 and stops scanning the bucket.
3. R row 2 goes to bucket 2, which is empty. No match is possible, so an anti-join emits 2 right away. The semi-join emits nothing.
4. R row 9 goes to bucket 1: 5 fails, 9 matches on the 2nd check. Emit 9 and skip the rest of the bucket.
5. R row 5 matches the first entry of bucket 1 and is emitted once. An inner join would keep scanning to find the second 5. Semi total: 4 key checks, versus 10 for the inner join probing every entry of each bucket.

PostgreSQL turns `EXISTS` and `IN (subquery)` into semi-joins and `NOT EXISTS` into an anti-join during planning, and then any join algorithm can run them: EXPLAIN shows nodes such as Merge Semi Join, Hash Semi Join or Hash Anti Join. Once the subquery is a join, the join-order search can place it anywhere a semi-join is legal and pick the cheapest method, as the real plans below show.

```
EXPLAIN SELECT * FROM tenk1 t
  WHERE EXISTS (SELECT 1 FROM onek o WHERE o.unique1 = t.unique1);
 Merge Semi Join  (cost=0.56..215.55 rows=1000 width=244)
   Merge Cond: (t.unique1 = o.unique1)

-- WHERE t.unique1 IN (SELECT o.unique1 FROM onek o): the same plan

EXPLAIN SELECT * FROM tenk1 t
  WHERE NOT EXISTS (SELECT 1 FROM onek o WHERE o.unique1 = t.unique1);
 Hash Anti Join  (cost=47.77..610.15 rows=9000 width=244)
   Hash Cond: (t.unique1 = o.unique1)
   ->  Seq Scan on tenk1 t  (cost=0.00..445.00 rows=10000 width=244)
   ->  Hash  (cost=35.27..35.27 rows=1000 width=4)
```
*Run here on PostgreSQL 17 with the regression tables (abridged). The anti-join builds the small onek side into a hash table and streams all 10000 tenk1 rows past it.*

`NOT IN` looks like `NOT EXISTS` but is not. SQL uses three-valued logic: a comparison with NULL is *unknown*, neither true nor false. `x NOT IN (a, b, c)` means `x <> a AND x <> b AND x <> c`. If any list value is NULL, that term is unknown, so the whole condition can be false or unknown but never true, and the row is dropped.

We inserted a NULL into S. `SELECT k FROM r WHERE k NOT IN (SELECT k FROM s)` then returned **0 rows**, while the NOT EXISTS form still returned 2. Because the two forms disagree whenever NULLs can appear, PostgreSQL 17, which we ran, never rewrites NOT IN as an anti-join. Since PostgreSQL 19 the planner does so only when it can prove that neither side can be NULL, as the comment in subselect.c explains.

**Predict:** Two queries return the same rows here (no NULLs): `t.unique1 NOT IN (SELECT a FROM big)` and `NOT EXISTS (SELECT 1 FROM big WHERE big.a = t.unique1)`, where big has 1,000,000 rows and a nullable column a. Guess how their estimated costs compare.

*Answer:* Real EXPLAIN on PostgreSQL 17: NOT EXISTS became a **Merge Anti Join** costing 719.71. NOT IN stayed a filter on the tenk1 scan with a **SubPlan** (a subquery planned on its own and run from the filter) costing **148,955,482.51**. A NOT IN subplan can be hashed only if its estimated result fits in hash memory, work_mem x hash_mem_multiplier = 8 MB; 1,000,000 rows at about 32 bytes each did not, so the SubPlan is a Materialize node, which keeps its child's rows for rereading, scanned again for every outer row. Write NOT EXISTS unless you really want the NULL behavior.

An **outer join** keeps unmatched rows. `r LEFT JOIN s ON s.k = r.k` returns every row of r; where no s row matches, the s columns are NULL (the row is **null-extended**). Our run returned 5 rows: (2, NULL), the two (5, 5) rows, (7, 7) and (9, 9). FULL JOIN also keeps unmatched s rows, here 1, 3 and the NULL.

Each algorithm handles this with one extra flag. Nested loop and merge join note whether the current outer row found any match and emit a null-extended row if it did not. A hash join whose preserved side is the probe side does the same per probe (Hash Left Join). When the preserved side is the hashed side, it marks each hash entry when it matches, and after the probe input ends it scans the table and emits the unmarked entries null-extended (Hash Right Join; nodeHashjoin.c's fill-inner states). Hash Full Join does both.

**Animation: Hash Right Join: mark matched build rows, emit the rest at the end**
1. Query: r LEFT JOIN s, with r (the side to preserve) built into the hash table. PostgreSQL calls this a Hash Right Join because the preserved side is the inner, hashed input. Every build row starts unmarked.
2. Probe S rows 5 and 9: 5 matches R's 5 and 9 matches R's 9. Emit (5,5) and (9,9) and set the matched flag on those build entries.
3. Probe 1 (no match, and S is not preserved, so nothing is emitted), 7 (match, mark R's 7), 5 again (second (5,5) row) and 3 (no match).
4. The probe input is exhausted. Now scan the hash table for unmarked entries: R's 2 never matched, so emit (2, NULL). Result: 5 rows, the same as the LEFT JOIN we ran.

```
EXPLAIN SELECT * FROM tenk1 t LEFT JOIN onek o ON t.unique1 = o.unique1;
 Hash Left Join  (cost=57.50..550.00 rows=10000 width=488)

SET enable_mergejoin = off;
EXPLAIN SELECT * FROM onek o LEFT JOIN tenk1 t ON t.unique1 = o.unique1;
 Hash Right Join  (cost=57.50..550.00 rows=1000 width=488)
   ->  Seq Scan on tenk1 t  (cost=0.00..445.00 rows=10000 width=244)
   ->  Hash  (cost=45.00..45.00 rows=1000 width=244)
         ->  Seq Scan on onek o  (cost=0.00..45.00 rows=1000 width=244)

EXPLAIN SELECT * FROM tenk1 t FULL JOIN onek o ON t.unique1 = o.unique1;
 Hash Full Join  (cost=57.50..550.00 rows=10000 width=488)
```
*Run here on PostgreSQL 17 (abridged). In the second query the preserved onek side is hashed, so the node is a Right join even though the SQL says LEFT.*

Outer joins also limit join reordering. Inner joins can be regrouped freely; outer joins cannot. The optimizer README lists the identities PostgreSQL relies on and a case that fails: moving an inner join into or out of the nullable side of a left join.

Concrete check, run here: a = {1, 2}, b = {(x 1, y 10)}, c empty. `a LEFT JOIN (b JOIN c ON b.y = c.y) ON a.x = b.x` returns 2 rows, (1, NULLs) and (2, NULLs), because b JOIN c is empty and both a rows are kept. `(a LEFT JOIN b ON a.x = b.x) JOIN c ON b.y = c.y` returns 0 rows: the inner join with c removes everything. To stop the search from producing such wrong orders, the planner records the minimum set of relations each outer join needs on each side and rejects joins that cross that boundary.

For the same reason, a condition in an outer join's ON clause behaves differently from one in WHERE. In ON, it only decides which rows match; failing rows are still emitted null-extended. In WHERE, it removes rows after the join. EXPLAIN reflects this with `Join Filter` (from ON) versus `Filter` (applied after null-extension).

On r and s: `LEFT JOIN s ON s.k = r.k AND s.k > 6` returned 4 rows, (2, NULL), (5, NULL), (7, 7), (9, 9). Moving `s.k > 6` to WHERE returned 2 rows, and EXPLAIN showed a plain Hash Join: a WHERE condition that rejects NULLs on the nullable side means no null-extended row can survive, so the planner turned the outer join into an inner join.

> **key:** Semi-joins stop at the first match and anti-joins emit only when there is none; outer joins add one matched flag per row. All three run on the same nested loop, merge and hash algorithms, but they constrain which join orders are legal.

> **warn:** `NOT IN (subquery)` returns no rows at all if the subquery yields a single NULL, and before PostgreSQL 19 it never becomes an anti-join. Prefer `NOT EXISTS`; declaring both sides NOT NULL avoids the trap and, from PostgreSQL 19, allows the anti-join.

**Quiz:** S contains 5, 9, 1, 7, 5, 3 and one NULL. How many rows does `SELECT k FROM r WHERE k NOT IN (SELECT k FROM s)` return for r = 7, 2, 9, 5?
A. 1 row, the value 2
B. 4 rows, because NULL never matches anything
C. An error, because NULL cannot be compared
D. 0 rows

*Answer:* D. 0 rows. For k = 2 the condition is 2 <> 5 AND ... AND 2 <> NULL. The last term is unknown, so the AND is unknown, which WHERE treats as not true. The other keys have a real match and are false. We ran this: 0 rows. NOT EXISTS ignores the NULL and returns 2.

**Quiz:** A Hash Right Join builds on the preserved side. When can it emit the null-extended rows for build rows that never matched?
A. As soon as each build row is inserted into the hash table
B. Only after the whole probe input has been read, by scanning the table for unmarked entries
C. When the first probe row misses that bucket
D. Never; only a merge join can emit unmatched rows

*Answer:* B. Only after the whole probe input has been read, by scanning the table for unmarked entries. A build row can match any probe row, including the very last one, so its unmatched status is known only at the end of the probe input. The executor then scans the hash table for entries whose matched flag is unset. This is also why a hash right or full join cannot emit those rows early.

**Quiz:** Which query returns all 4 rows of r (7, 2, 9, 5) with s columns NULL where s has no k above 6 matching?
A. r LEFT JOIN s ON s.k = r.k WHERE s.k > 6
B. r JOIN s ON s.k = r.k AND s.k > 6
C. r LEFT JOIN s ON s.k = r.k AND s.k > 6
D. r LEFT JOIN s ON s.k = r.k WHERE s.k > 6 OR r.k > 6

*Answer:* C. r LEFT JOIN s ON s.k = r.k AND s.k > 6. In the ON clause, s.k > 6 only restricts which s rows can match; unmatched r rows are still null-extended, giving (2, NULL), (5, NULL), (7, 7), (9, 9). In WHERE it runs after the join and drops the null-extended rows; the inner join drops them too.

## Lesson 6: Aggregation and sorting: running state, hash tables and spills

An aggregate such as `count`, `sum` or `avg` folds many rows into one value. PostgreSQL's executor does it with a **transition state**: start from an initial value, update it with a *transition function* for each input row, and at the end apply an optional *final function*.

$$
s_0 = \text{init}, \qquad s_i = f(s_{i-1}, x_i), \qquad \text{result} = \text{final}(s_n)
$$
*Here s is the running state, x sub i is the value from the i-th input row, f is the transition function and final is the final function. For avg the state is the pair (count, sum), and the final function divides sum by count.*

With `GROUP BY` there is one state per group, and the executor needs to find the right state for each row. PostgreSQL has two main strategies, named in EXPLAIN:

- **HashAggregate**: keep a hash table from group key to state. Any input order works; groups come out only at the end.
- **GroupAggregate**: require input sorted by the group key, keep a single state, and emit a group whenever the key changes.

A query with aggregates but no GROUP BY uses a plain `Aggregate` node with a single state. Our example: `SELECT model, avg(latency_ms) FROM runs GROUP BY model` over six rows.

**Animation: HashAggregate: one state per group in a hash table**
1. Row (a, 30): group a is new, so a state is created with count 1 and sum 30. The state is shown as count/sum.
2. Row (b, 10): new group b. The table now holds two states.
3. Row (a, 50): the hash lookup finds group a and the transition function updates it to 2/80. Nothing is emitted yet.
4. Row (c, 20): third group. Memory grows with the number of distinct groups, not the number of rows.
5. Row (b, 30): b becomes 2/40.
6. Row (a, 40): a becomes 3/120. The input is done, so only now can any group be finished.
7. Final function: avg = sum / count, giving a 40, b 20, c 20. A HashAggregate returns groups in hash table order, so they are not sorted.

**Animation: GroupAggregate: sorted input, one state at a time**
1. The same rows, sorted by model. Only one state is kept: after the three a rows it is 3/120.
2. The first b row changes the key, so group a is complete: emit a = 120/3 = 40 and reset the state. Output starts streaming before the input ends.
3. c changes the key again: emit b = 40/2 = 20. End of input: emit c = 20. Same answer as the hash version, in sorted order, using one state of memory.

The tradeoff mirrors hash join versus merge join. HashAggregate needs no sort, but its memory grows with the number of distinct groups. GroupAggregate needs sorted input, from a Sort node or an index in key order, but uses almost no memory, streams results, and its output is already ordered for a matching ORDER BY.

If the hash table outgrows its memory limit (work_mem x hash_mem_multiplier), PostgreSQL's HashAggregate enters **spill mode**: rows for groups already in the table keep updating their states, while rows that would create a new group are written to disk in hash partitions. Each partition is aggregated later; one that is still too big is spilled again recursively.

**Sort** has the same memory question. EXPLAIN ANALYZE prints the method: `quicksort` when everything fit in memory, `external sort` or `external merge` when it had to use temp files, or `top-N heapsort` when a LIMIT means only the first N rows are needed; lesson 7 shows the algorithms behind these names. An **Incremental Sort** can reuse an order that a child already provides on a prefix of the keys, and so can return rows before all input is sorted.

**Predict:** Two queries over the same 100 million rows: `GROUP BY country` (about 200 distinct values) and `GROUP BY user_id` (about 50 million distinct values). Which one is more likely to make a HashAggregate spill?

*Answer:* `GROUP BY user_id`. HashAggregate memory is roughly the number of groups times the state size, not the number of input rows. 200 states fit easily; 50 million states probably do not fit in a few MB, so the planner may prefer sorting (or an index on user_id) and a GroupAggregate, or the hash aggregate will spill partitions to disk.

> **key:** Aggregation keeps a small state per group. Hashing finds the state with a table (memory grows with groups); sorting brings each group together so one state suffices (needs ordered input). Sort and hash nodes both spill to disk when they exceed their memory limit.

> **warn:** A GROUP BY result from a HashAggregate has no defined order. If you need sorted output, write ORDER BY; do not rely on the order you happened to see.

**Quiz:** For parallel aggregation, two workers compute partial results for group a. Worker 1 saw 30; worker 2 saw 50 and 40. What should the final step combine to get avg = 40?
A. The two averages, 30 and 45, averaged to 37.5
B. The two states (1, 30) and (2, 90), added to (3, 120), then 120 / 3
C. Only the larger worker's average, 45
D. The two averages weighted equally, then rounded

*Answer:* B. The two states (1, 30) and (2, 90), added to (3, 120), then 120 / 3. Averaging averages gives 37.5, which is wrong. The correct merge combines transition states: counts add and sums add, then the final function divides once. PostgreSQL supports this with combine functions for partial aggregation; the merge works on states, not on finished results. Lesson 11 shows the parallel plan that does this.

**Quiz:** A query has `GROUP BY model ORDER BY model` and there is a B-tree index on model. Which plan shape avoids both a hash table and an explicit Sort?
A. Seq Scan, then HashAggregate, then Sort
B. Seq Scan, then Sort, then HashAggregate
C. Bitmap Heap Scan, then HashAggregate
D. Index Scan in model order, then GroupAggregate

*Answer:* D. Index Scan in model order, then GroupAggregate. An index scan returns rows already ordered by model, which is exactly what GroupAggregate needs, and its output stays in model order so the ORDER BY is free. Whether this beats a seq scan plus HashAggregate depends on the cost of random index access versus sequential reading, which the planner estimates.

## Lesson 7: External merge sort: runs, merge passes and I/O cost

Merge joins, GroupAggregate, ORDER BY and window functions all need sorted input, and the input may be far bigger than the memory a sort may use. The standard answer is **external merge sort**, in two phases. First, read as much as fits in memory, sort it, and write it out as a sorted **run**. Repeat until the input is used up. Then **merge** runs, many at a time, into longer runs until one remains.

Tiny example, the textbook way: a file of N = 108 pages and B = 5 buffer pages. Pass 0 reads 5 pages at a time and writes $\lceil 108/5 \rceil$ = 22 runs (21 of 5 pages and one of 3). Each merge pass uses 4 buffers for input runs and 1 for output, so it merges 4 runs into one.

$$
\text{passes} = 1 + \left\lceil \log_{B-1} \left\lceil \tfrac{N}{B} \right\rceil \right\rceil, \qquad \text{I/O} = 2N \times \text{passes}
$$
*From the CMU 15-445 notes: one pass to make runs, then (B-1)-way merges. Every pass reads and writes every page once, hence 2N per pass. For N = 108, B = 5: 1 + ceil(log4 22) = 4 passes and 864 page I/Os.*

**Animation: Sorting 108 pages with 5 buffers**
1. Pass 0: read 5 pages, sort them in memory, write a run. 22 runs of 5 pages (the last has 3). Every page is read once and written once: 216 I/Os.
2. Pass 1: 4-way merges turn 22 runs into ceil(22/4) = 6 runs of up to 20 pages. Another full read and write: 432 I/Os so far.
3. Pass 2: 6 runs become 2 (one of up to 80 pages, one of 28). 648 I/Os.
4. Pass 3: the last 2 runs merge into one sorted file of 108 pages. 4 passes, 864 I/Os, matching the formula. With B = 100 buffers the same file needs only 2 passes (432 I/Os).

Merging k runs needs only the smallest remaining row of each run at any moment. A **min-heap** of k entries, one per run, does this: pop the smallest, output it, and push the next row from the run it came from. Each output row costs about $\log_2 k$ comparisons, so even a 15-way merge needs only a handful of comparisons per row. PostgreSQL's tuplesort.c describes its merge exactly this way: a heap holding just the frontmost tuple of each source run.

**Animation: A 3-way merge with a heap of run heads**
1. Load the head of each run into the heap: 1, 2, 4. The heap's top is always the smallest remaining value overall, because each run is already sorted.
2. Pop 1 and output it. Run 1 supplies its next value, 5, which goes into the heap. Heap: 2, 4, 5.
3. Pop 2 (run 2 then supplies 3), then pop 3 (run 2 supplies 8). Heap: 4, 5, 8. Run 2 is being drained faster because its values are smaller.
4. Pop 4, 5, 6, 7 in turn, refilling from runs 3 and 1. When run 3 is exhausted the heap shrinks to two entries: 8 and 9.
5. Pop 8 and 9. All 9 values came out in order after reading each run once, start to finish. On disk that is one sequential read per run and one sequential write.

Fewer, longer runs mean fewer merge passes. **Replacement selection** generates runs with a heap instead of sorting memory-sized chunks: keep M rows in a heap, output the smallest one that is at least the last value written, and replace it with the next input row. An incoming row smaller than the last output cannot join the current run, so it is tagged for the next run.

We simulated it on 200 x M random values. With M = 100 and with M = 1000 it produced 101 runs averaging 1.98 x M rows, against 200 runs for sort-each-chunk; on already sorted input it produced one single run. PostgreSQL used this, with a heap (Knuth's Algorithm 5.2.3H, per tuplesort.c), for many years, but now generates runs by quicksort (newer source adds radix sort); its comments add that with modern hardware a simple balanced merge beats the old polyphase merge.

```
def repl_sel(data, M):
    it = iter(data); heap = [(0, next(it)) for _ in range(M)]
    heapq.heapify(heap); runs = []; cur = -1; length = 0
    while heap:
        run, x = heapq.heappop(heap)       # smallest (run, value)
        if run != cur:
            if length: runs.append(length)
            cur, length = run, 0
        length += 1
        y = next(it, None)
        if y is not None:                 # y < x must wait for the next run
            heapq.heappush(heap, (run if y >= x else run + 1, y))
    runs.append(length); return runs

# random.seed(1); 200*M random floats
# M=100  runs=101 mean run=198.0  (1.98 x M)
# M=1000 runs=101 mean run=1980.2 (1.98 x M)
# sorted input: runs 1
```
*Replacement selection in Python (simplified; assumes at least M input rows), run here with its real output.*

PostgreSQL's **tuplesort** works like this. Rows are collected unsorted while they fit in `work_mem`; if the input ends first, it quicksorts in memory (EXPLAIN ANALYZE: `Sort Method: quicksort`). Otherwise it writes sorted runs to temporary files, called tapes, and does a balanced k-way merge (before PostgreSQL 15 it used polyphase merge, which spreads runs unevenly over a few tapes so that each pass leaves one tape empty). The merge order M comes from work_mem: `tuplesort_merge_order` divides the memory by one 8 KB tape buffer per input and output plus 256 KB of read-ahead per input, then clamps the result to between 6 and 500. The last merge is done on the fly as the parent pulls rows, so the final result is never written out.

Two shortcuts: with a LIMIT, a **bounded** sort keeps only the top N rows in a heap (`top-N heapsort`). For some data types, **abbreviated keys** compare a short fixed-size prefix first and fall back to the full comparison only on ties.

```
SET work_mem = '4MB';  SET trace_sort = on;
-- sort of SELECT * FROM (SELECT id, a FROM big ORDER BY a+0) s OFFSET 1000000
LOG:  switching to external sort with 15 tapes
LOG:  starting merge pass of 15 input runs on 15 tapes, 263 KB of memory for each input tape
LOG:  performsort done (except 15-way final merge)
LOG:  external sort ended, 2702 disk blocks used

SET work_mem = '256kB';
LOG:  switching to external sort with 6 tapes
LOG:  starting merge pass of 318 input runs on 6 tapes, 25 KB of memory for each input tape
LOG:  starting merge pass of 53 input runs on 6 tapes, 25 KB ...
LOG:  starting merge pass of 9 input runs on 6 tapes, 30 KB ...
LOG:  starting merge pass of 2 input runs on 2 tapes, 96 KB ...
LOG:  performsort done (except 2-way final merge)
```
*Run here on PostgreSQL 17 with trace_sort and parallel query off (abridged; worker numbers and timings removed). The same sort as the EXPLAIN lines below: 2702 blocks x 8 kB = 21616 kB. 4 MB / (2 x 8 KB + 256 KB) = 15 tapes; with work_mem at 256 kB the formula gives less than 1, so the merge order is clamped up to the minimum of 6.*

**Animation: Runs left before each merge pass (1,000,000 rows)**
1. work_mem 256 kB: 318 initial runs, merged 6 at a time (the minimum merge order): 53, then 9, then 2, and a final 2-way merge on the fly. The data is written and reread three extra times.
2. work_mem 4 MB: 15 runs, exactly the merge order of 15, so a single 15-way merge runs on the fly while rows are returned. No intermediate merge pass at all.

```
work_mem 4MB:    Sort Method: external merge  Disk: 21616kB
work_mem 256MB:  Sort Method: quicksort  Memory: 55827kB
work_mem 4MB, ORDER BY a+0 LIMIT 10:
                 Sort Method: top-N heapsort  Memory: 25kB
```
*EXPLAIN ANALYZE Sort Method lines from the same 1,000,000-row sort, run here. In memory the rows took 55.8 MB with per-tuple overhead, more than the 21.6 MB written to disk.*

Sorting is one of two ways to bring equal values together; hashing is the other. Several SQL operations have both forms, and the planner costs both:

- `DISTINCT`: Unique over sorted input, or HashAggregate.
- `UNION`: Unique over sorted or merged input, or HashAggregate.
- `INTERSECT` and `EXCEPT`: SetOp over sorted input, or HashSetOp.
- `GROUP BY`: GroupAggregate or HashAggregate (lesson 6).
- Window functions: `WindowAgg` reads its input sorted by the PARTITION BY columns, then the ORDER BY columns.

In our runs, `SELECT DISTINCT hundred FROM tenk1` used Unique over an index-only scan already in order, `DISTINCT ten FROM onek` and a UNION of onek's ten and four columns used HashAggregate, and `rank() OVER (PARTITION BY ten ORDER BY unique1)` sat on a Sort by ten, unique1.

> **key:** External sort cost is passes x 2N page I/Os, and the number of passes is a logarithm whose base is the merge order. More memory means longer runs and wider merges, which usually removes whole passes; it does not change the algorithm.

> **tip:** `Sort Method: external merge  Disk: ...` on a sort you run often is a signal to raise work_mem for that query (SET LOCAL in a transaction), add an index that already delivers the order, or sort fewer or narrower rows.

**Quiz:** A file of N = 250 pages is sorted with B = 11 buffer pages, the textbook way. How many passes and page I/Os does it take?
A. 3 passes, 1500 I/Os
B. 2 passes, 1000 I/Os
C. 4 passes, 2000 I/Os
D. 23 passes, one per run

*Answer:* A. 3 passes, 1500 I/Os. Pass 0 makes ceil(250/11) = 23 runs. Each merge pass is 10-way: 23 runs become 3, then 1. That is 1 + 2 = 3 passes, and each pass reads and writes all 250 pages: 2 x 250 x 3 = 1500.

**Quiz:** `ORDER BY a+0 LIMIT 10` over 1,000,000 rows reported `top-N heapsort  Memory: 25kB` while the full sort needed 21.6 MB of disk. Why so little memory?
A. The LIMIT made the planner sample 10 rows at random
B. The sort ran in parallel workers, each using a small share
C. A bounded sort keeps only the 10 best rows seen so far in a heap and discards the rest as they arrive
D. Abbreviated keys compressed the rows to 25 kB

*Answer:* C. A bounded sort keeps only the 10 best rows seen so far in a heap and discards the rest as they arrive. With a known bound N, tuplesort switches to a bounded heap: each new row is compared with the worst of the current top N and either replaces it or is dropped. Every row is still read once (the Seq Scan returned all 1,000,000), but memory holds only N rows.

## Lesson 8: Rewriting before costing: pushdown, flattening, equivalence classes

Here is a query that looks like it must run in two steps: `SELECT * FROM (SELECT * FROM tenk1 WHERE ten = 3) sub JOIN tenk2 t2 ON t2.unique2 = sub.unique2 WHERE sub.unique1 < 10`. Read literally, it builds the 1000-row subquery result first, then filters it to unique1 < 10, then joins.

PostgreSQL never plans it that way. Before any cost is computed, the planner rewrites the query tree so that the join search sees more choices. The optimizer README lists these steps at the top of `subquery_planner`: pull up sublinks (subqueries in WHERE, such as EXISTS) and subqueries in FROM, canonicalize and simplify the WHERE clause, and fold constant expressions. Only then are the base tables found, the conditions split into restrictions and join clauses, and the join order searched.

**Animation: Where rewriting happens in planning**
1. The planner receives a parsed query tree. Everything on the right side of this figure changes the tree's logic without looking at costs; the left side is the cost-based part covered in lessons 2 to 7 and 9.
2. Simple subqueries and views in FROM are merged into the parent's join list, and EXISTS or IN subqueries become semi-joins (lesson 5). Now the subquery's table can be joined in any order.
3. The WHERE clause is simplified: nested AND and OR lists are flattened, duplicate clauses across OR branches detected, and constant expressions evaluated once.
4. Equality clauses are grouped into equivalence classes, and every condition is attached to the lowest scan or join that has all its columns. Joins that cannot change the result are removed.
5. Only now are scan paths built and the join order searched. Every rewrite above enlarged or simplified that search.

**Predicate pushdown** is the rule from the README's section on qual placement: a condition from WHERE or ON can be enforced at the lowest scan or join level that includes all relations it mentions. After the subquery above is pulled up, both `ten = 3` and `unique1 < 10` mention only tenk1, so they go into its scan, and `unique1 < 10` becomes an index condition.

You can see the difference by blocking the pull-up. `OFFSET 0` in a subquery is a common way to do it, since a subquery with OFFSET cannot be merged into its parent. The planner then must produce the subquery's rows first and filter them afterwards.

```
-- flattened: both conditions pushed into the tenk1 scan
 Nested Loop  (cost=4.65..47.72 rows=1 width=488)
   ->  Bitmap Heap Scan on tenk1  (cost=4.36..39.40 rows=1 width=244)
         Recheck Cond: (unique1 < 10)
         Filter: (ten = 3)
   ->  Index Scan using tenk2_unique2 on tenk2 t2  (cost=0.29..8.30 rows=1 width=244)

-- same query with OFFSET 0 inside the subquery
 Nested Loop  (cost=0.29..490.81 rows=1 width=488)
   ->  Subquery Scan on sub  (cost=0.00..482.50 rows=1 width=244)
         Filter: (sub.unique1 < 10)
         ->  Seq Scan on tenk1  (cost=0.00..470.00 rows=1000 width=244)
               Filter: (ten = 3)
```
*Run here on PostgreSQL 17 with the regression tables (abridged). The fence stops unique1 < 10 at the Subquery Scan, so tenk1 is read in full: 490.81 instead of 47.72.*

**Equivalence classes** come next. The README describes it: while scanning the WHERE clause, every mergejoinable equality A = B creates a set {A, B}; a later B = C adds C to the same set. The members are known to be equal in every output row, so the planner can test any pair of them, wherever both are available, and needs to test only one pair.

Two consequences. First, new join clauses appear: from a.x = b.x and b.x = c.x the planner may join a directly to c on a.x = c.x, avoiding what looked like a Cartesian product (the simplification noted in the join-search figure of lesson 9). Second, if the set contains a constant, every member gets a restriction: a = b and b = 42 become a = 42 and b = 42 at the scans, and the join clause need not be checked at all.

**Animation: One equivalence class, three tables**
1. Query: t1.unique1 = t2.unique1 AND o.unique1 = t2.unique1. Two clauses are written, so a naive planner could join t1 with o only through t2.
2. Both clauses share t2.unique1, so all three columns form one class. The planner may now generate t1.unique1 = o.unique1. Our real plan did exactly that: a Merge Join of t1 and o first, then tenk2 by index.
3. Different query: t1.unique1 = t2.unique1 AND t1.unique1 = 42. The class now holds a constant, so each table gets its own restriction unique1 = 42, and both scans use their index with Index Cond (unique1 = 42).

Outer joins complicate this. In `a LEFT JOIN b ON (a.x = b.y AND a.x = 42)`, the README notes that b.y = 42 may be applied at b's scan, but a.x = 42 may not be applied at a's scan, because a's rows must survive (null-extended) even when they fail it. So equivalence classes are formed within *join domains*, sets of tables that are inner-joined to each other.

**Join removal** is the most dramatic rewrite. If a LEFT JOIN's nullable side is joined on a unique key and none of its columns are used, the join cannot change the result: each left row matches at most one row and comes out exactly once either way. With a primary key on `onek.unique1`, `SELECT t.unique1 FROM tenk1 t LEFT JOIN onek o ON o.unique1 = t.unique1` planned to a lone `Index Only Scan` on tenk1; selecting `o.ten` as well brought back the Hash Left Join. For partitioned tables, **partition pruning** similarly drops partitions whose bounds contradict the WHERE clause, at plan time or, for values known only later, during execution.

The biggest wins come from **correlated subqueries**: a subquery that references the outer row must, read literally, be re-run for every outer row. Neumann and Kemper (Unnesting Arbitrary Queries, BTW 2015) call this a dependent join and note it leads to at least quadratic run time; their example finds each student's best exam with `e.grade = (SELECT min(e2.grade) FROM exams e2 WHERE s.id = e2.sid)`. The fix is to **decorrelate**: compute the aggregate once per key with GROUP BY, then join on that key.

PostgreSQL pulls up EXISTS and IN sublinks but did not decorrelate this scalar aggregate form in our test, so writing the join yourself still pays off. The paper describes a general unnesting that its authors implemented in HyPer.

```
-- correlated: SubPlan re-run per outer row
SELECT t.unique1 FROM tenk1 t WHERE t.unique1 < 1000
  AND t.unique2 = (SELECT min(o.unique2) FROM tenk2 o WHERE o.thousand = t.thousand);
 Bitmap Heap Scan on tenk1 t  (cost=19.79..67474.79 rows=5) (actual ... rows=92 loops=1)
   Filter: (unique2 = (SubPlan 2))
   SubPlan 2  ... (actual ... rows=1 loops=1000)
 Execution Time: 38.740 ms

-- decorrelated by hand: aggregate once, then hash join
SELECT t.unique1 FROM tenk1 t
  JOIN (SELECT thousand, min(unique2) AS m FROM tenk2 GROUP BY thousand) g
    ON g.thousand = t.thousand AND t.unique2 = g.m
 WHERE t.unique1 < 1000;
 Hash Join  (cost=540.03..902.78 rows=1) (actual ... rows=92 loops=1)
   ->  HashAggregate ... Group Key: tenk2.thousand
 Execution Time: 2.130 ms
```
*Run here on PostgreSQL 17 with parallel query off (abridged). Same 92 rows. The SubPlan ran 1000 times; the rewrite aggregates tenk2 once. Timings are from single runs.*

**Predict:** A view `v` is defined as `SELECT * FROM orders WHERE status = 'open'`, and you run `SELECT * FROM v WHERE customer_id = 7`, with an index on orders(customer_id). Will PostgreSQL scan all open orders and then filter for customer 7?

*Answer:* No. A simple view is just a subquery in FROM, and the planner pulls simple subqueries up into the parent query before costing. Both conditions then sit on the orders scan, and customer_id = 7 can be used as an index condition. The README notes that a subquery with features such as aggregates, GROUP BY or DISTINCT is planned separately instead, and OFFSET has the same effect, as the OFFSET 0 version above showed.

> **key:** Rewrites run before costing and change what the cost-based search can see: flattened subqueries join in any order, conditions sit at the lowest node that has their columns, equivalence classes add join clauses and constants, and removable joins vanish. A plan that looks wrong often means one of these rewrites was blocked.

**Quiz:** A query has `a.id = b.a_id AND b.a_id = c.ref AND c.ref = 5`. Which conditions can PostgreSQL apply directly in the scans of a, b and c?
A. Only c.ref = 5, since that is the only constant written
B. a.id = 5, b.a_id = 5 and c.ref = 5, because all four members are in one equivalence class with the constant 5
C. None; constants are applied only after all joins
D. c.ref = 5 and b.a_id = 5, but never a.id = 5 because a has no written constant

*Answer:* B. a.id = 5, b.a_id = 5 and c.ref = 5, because all four members are in one equivalence class with the constant 5. The three equalities form one equivalence class {a.id, b.a_id, c.ref, 5}. With a constant in the class, the README says the planner generates var = const at the scan of each member, and the join clauses themselves no longer need checking. This holds for inner joins; outer joins limit it to each join domain.

**Quiz:** `SELECT t.unique1 FROM tenk1 t LEFT JOIN onek o ON o.unique1 = t.unique1` planned to a single Index Only Scan on tenk1 once onek.unique1 became a primary key. Why is dropping the join correct?
A. onek is small enough to ignore
B. A left join can never change the number of rows
C. The join on a unique key matches each tenk1 row at most once and no onek column is used, so the result is the same with or without it
D. Index-only scans already include the onek rows

*Answer:* C. The join on a unique key matches each tenk1 row at most once and no onek column is used, so the result is the same with or without it. A left join keeps every left row; it could only add rows if a left row matched several right rows. A unique key rules that out, and with no onek column in the output the join contributes nothing. Without the unique key, or when o.ten is selected, the join must stay.

## Lesson 9: How the planner searches join orders: dynamic programming and GEQO

With three tables a, b, c and conditions a.id = b.id and b.ref = c.id, the planner can join (a, b) then c, or (b, c) then a. Joining a with c first is legal but has no join condition, so it forms the full Cartesian product. All orders give the same result; their costs can differ enormously.

Counting the plans shows why. A **left-deep** plan adds one new table at each join, so it is just an ordering of the n tables: n! plans. If both inputs of a join may themselves be joins (a **bushy** tree), a plan is any binary tree with the n tables as leaves. There are (2n-2)! / (n! (n-1)!) such tree shapes (the Catalan number C(n-1), the standard count of binary trees with n leaves), and n! ways to place the tables on the leaves, giving (2n-2)!/(n-1)! plans. For 4 tables that is 5 shapes x 24 orders = 120.

The PostgreSQL docs say the number of orders grows exponentially, and that beyond about ten tables exhaustive search is no longer practical.

**Animation: How many ways to join n tables?**
1. Left-deep plans join one new table at a time, so each is an ordering of the n tables: n! of them. 4 tables give 24, 12 tables give about 479 million.
2. Allowing bushy trees, where both inputs of a join can be joins, gives (2n-2)!/(n-1)! ordered trees: 120 for 4 tables and about 2.8e13 for 12. Listing them one by one is hopeless.
3. Dynamic programming instead stores the cheapest plan for each subset of tables and builds bigger subsets from smaller ones. There are only 2^n - 1 subsets: 4095 for 12 tables, though the work per level still grows quickly.

PostgreSQL's standard search uses **dynamic programming**, the classic cost-based approach that dates back to IBM's System R, a 1970s research relational database whose optimizer, described by Selinger and colleagues in 1979, introduced cost-based join-order search. A set of n tables has 2^n - 1 non-empty subsets, since each table is either in a subset or not. For each set of tables it keeps the best ways found to produce that set, then builds the next level from them. It considers left-deep, right-deep (the mirror image, where each join's other input is the single table) and bushy shapes, and tries every join algorithm for each pair.

PostgreSQL calls each candidate way to produce a set a **path**, and it keeps more than one path per set: a path survives if it is cheaper in total cost, cheaper in startup cost, emits fewer rows (for parameterized paths), or has a more useful **sort order**. A pricier path that is already sorted can win later by enabling a merge join or a free ORDER BY.

**Animation: Join search level by level (PostgreSQL optimizer README)**
1. Query: tab1.col = tab2.col AND tab2.col = tab3.col AND tab3.col = tab4.col. Level 1: the cheapest scan path for each table.
2. Level 2: join pairs that share a join clause: {1 2}, {2 3}, {3 4}. Simplified as in the README: real PostgreSQL also derives tab1.col = tab3.col through an equivalence class (lesson 8), so {1 3} would not really be a Cartesian product.
3. Level 3: {1 2 3} and {2 3 4}. Each is built from the stored best plans of smaller sets, with every join algorithm tried. All ways of making the same set compete, and only the useful paths survive.
4. Level 4: the final set can come from {1 2 3} plus 4, 1 plus {2 3 4}, or the bushy {1 2} joined with {3 4} (dashed). The cheapest total becomes the plan.

A worked example shows what survives at each level. Toy cost model, in the same units as the lab in lesson 12: one unit per row read, built, probed or produced; an index lookup costs 3; a sort of n rows costs 0.3 n log2 n. Tables: A (1000 rows), B (1000 rows, joined by A.id = B.a_id), C (10 rows, joined by B.c_id = C.id), with indexes on A.id, B.a_id and C.id, and the query ends with ORDER BY A.id.

For A there are two paths: a sequential scan (1000) and an index scan in A.id order (1500, an assumed 1.5 units per row for its random heap visits). The index scan is dearer but is kept, because its sort order is useful later. This is Selinger's **interesting order** rule: keep the cheapest plan for each subset and for each useful ordering, not just the cheapest overall.

**Animation: Paths kept per subset (toy costs; * = sorted on A.id)**
1. Level 1: A keeps both its seq scan (1000) and its sorted index scan (1500*). B (1000) and C (10) have one path each.
2. Level 2, {A B}: a hash join of the two seq scans costs 5000. An index nested loop from the sorted scan of A into B costs 5500* and stays in A.id order. Nested loops without an index (over 2 million) are pruned.
3. {B C}: hash join 3020; the plain nested loop (22,000) is pruned. {A C} has no join clause and is not built at all.
4. Level 3: the cheapest unordered plan joins the {A B} hash result to C by hash: 7020. The cheapest ordered one extends the sorted `5500*` path by index lookups into C: `9500*`. Four other candidates were pruned.
5. ORDER BY A.id: the unordered plan needs a sort of 1000 rows (2990), giving 10010; the ordered one needs none, 9500. The path that lost at every level wins at the end, which is why it was kept.

Beyond a threshold PostgreSQL switches to the **Genetic Query Optimizer** (GEQO). It treats join order like a traveling salesman problem: a plan is encoded as a string such as `4-1-3-2` (join 4 and 1, then 3, then 2), and a genetic algorithm evolves good strings: it keeps a population of candidate strings, combines pieces of the cheaper ones into new strings, and keeps the best over many generations. It plans faster but may miss the best plan.

Defaults: `geqo_threshold` = 12 FROM items. `from_collapse_limit` and `join_collapse_limit` are 8, so larger subqueries and explicit JOIN lists are not flattened into a single search.

> **key:** Join search is dynamic programming over subsets of tables: build each subset from two smaller ones that share a join clause, keep the cheapest path per subset and per useful sort order, and switch to GEQO when there are too many tables. The search is exact only relative to its cost estimates.

**Quiz:** In the worked example, {A B} has a 5000 hash-join path and a 5500 index-nested-loop path. Why does dynamic programming keep the dearer one?
A. Because it has fewer output rows
B. Because PostgreSQL keeps every path it builds
C. Because index scans are always preferred for small tables
D. Because it delivers rows sorted on A.id, which can save a later sort or enable a merge join

*Answer:* D. Because it delivers rows sorted on A.id, which can save a later sort or enable a merge join. Both paths produce the same 1000 rows, so only cost and order differ. A path survives if it is cheapest overall or cheapest for a useful order. Here the order pays off: 9500 for the ordered plan against 10010 for the cheapest unordered plan plus a sort.

**Quiz:** A query joins 14 tables listed in FROM with default settings. How does PostgreSQL search for a join order?
A. With the Genetic Query Optimizer, since 14 is at least geqo_threshold (12)
B. Exhaustive dynamic programming over all 14 tables
C. It joins them in the order written
D. It refuses to plan queries over 12 tables

*Answer:* A. With the Genetic Query Optimizer, since 14 is at least geqo_threshold (12). GEQO is used for queries with at least geqo_threshold FROM items, 12 by default. It finds a reasonable order quickly but not necessarily the best. Exhaustive search would cost too much planning time at this size. Written as 14 explicit JOINs instead, join_collapse_limit (8) would split the search into smaller problems and GEQO would not be reached.

## Lesson 10: Cardinality estimation: histograms, MCVs and extended statistics

Every cost in this course is rows times something, so every plan rests on row estimates. They come from **ANALYZE**, which reads a random sample of each table. The sample is 300 x the statistics target rows (`minrows = 300 * attstattarget` in analyze.c), so with `default_statistics_target` = 100 it reads 30,000 rows; tenk1 has only 10,000, so ANALYZE saw all of it. The **selectivity** of a condition is the fraction of rows that satisfy it, and estimated rows = input rows x selectivity.

Per column it stores several statistics, visible in the `pg_stats` view. `null_frac` is the fraction of NULLs. `n_distinct` is the number of distinct values, or a negative fraction of the row count when ANALYZE expects it to grow with the table (-1 means every value is unique). `most_common_vals` and `most_common_freqs` form the **MCV** list. `histogram_bounds` is an **equi-depth histogram** whose buckets each hold the same share of the non-MCV values. And `correlation` is the one from lesson 2. The statistics target also caps the MCV list and the number of histogram buckets, 100 by default.

**Animation: Range selectivity from an equi-depth histogram**
1. The docs' tenk1.unique1 histogram with 10 buckets. Equi-depth: each bucket, such as 0 to 993 or 993 to 1997, holds one tenth of the rows, however wide its value range.
2. Estimate unique1 < 1000. The value 1000 falls in bucket 2, between 993 and 1997. Bucket 1 is entirely below it, so it counts fully: 1 of 10 buckets.
3. Assume values spread evenly inside bucket 2: 1000 is (1000 - 993) / (1997 - 993) = 0.00697 of the way through it. Selectivity (1 + 0.00697) / 10 = 0.100697, so 10000 x 0.100697 = 1007 rows, as EXPLAIN shows.

$$
\text{sel}(x < v) = \frac{i - 1 + \dfrac{v - b_{i-1}}{b_i - b_{i-1}}}{n_{\text{buckets}}} = \frac{1 + \frac{1000 - 993}{1997 - 993}}{10} = 0.100697
$$
*v falls in bucket i, which runs from bound b sub i-1 to b sub i. Full buckets below count 1 each, the partial bucket counts linearly. From the docs' row estimation examples.*

Equality uses the MCV list instead. In the docs, `stringu1 = 'CRAAAA'` is in the list with frequency 0.003, so the estimate is 10000 x 0.003 = 30 rows. For a value *not* in the list, such as 'xxx', the planner assumes the rows not covered by MCVs are spread evenly over the remaining distinct values: 676 distinct values, 10 MCVs covering 0.03033 of the rows, giving 0.0014559 and 15 rows.

Our ANALYZE on PostgreSQL 17 stored 100 MCVs of 0.0015 each instead of the docs' 10 (the docs' sample differs), yet gave the same answer: (1 - 0.15) / (676 - 100) = 0.0014757, again 15 rows. For a range on a non-unique column, the planner sums the MCV frequencies that satisfy the condition exactly and uses the histogram only for the rest of the population.

$$
\text{sel}(x = v \notin \text{MCV}) = \frac{1 - \text{null\_frac} - \sum \text{mcv\_freqs}}{n_{\text{distinct}} - n_{\text{mcv}}} = \frac{1 - 0.03033}{676 - 10} = 0.0014559
$$
*The docs' stringu1 = 'xxx' example (no NULLs, so null_frac is 0). Estimated rows: 10000 x 0.0014559 = 15.*

Two conditions on different columns are combined with the **independence assumption**: multiply the selectivities. For `unique1 < 1000 AND stringu1 = 'xxx'` that gives 0.100697 x 0.0014559 = 0.0001466, about 1 row, which is fine because those columns really are unrelated.

It fails for correlated columns. We built a 200,000-row table where `zip` has 2000 values and `city = zip / 20` (integer division), so a zip determines its city. `zip = 1234` alone is estimated at 99 rows (actual 100). Adding the redundant `AND city = 61` multiplies by another 1/100 and the estimate drops to 1 row, a 100x underestimate. Feed a 1-row estimate into a join and you get exactly the nested-loop disaster of lesson 4.

**Extended statistics** fix this for column groups you name with `CREATE STATISTICS`; ANALYZE then gathers them from the same sample. There are three kinds:

- `dependencies`: how strongly one column determines another (here zip determines city with degree 1.0), used for equality conditions;
- `ndistinct`: distinct counts of column combinations, used for GROUP BY estimates;
- `mcv`: a multi-column MCV list of the most common value combinations, which also handles ranges and contradictions such as a = 1 AND b = 10.

The docs warn that dependencies assume the conditions are compatible: `city = 'San Francisco' AND zip = '90210'` is still estimated as if the city clause were redundant, though the real answer is zero rows.

```
-- addr: 200,000 rows, zip = g % 2000, city = zip / 20
EXPLAIN ANALYZE SELECT * FROM addr WHERE zip = 1234 AND city = 61;
  (rows=1) (actual rows=100)        -- independence: 200000 x 1/2000 x 1/100

CREATE STATISTICS addr_dep (dependencies) ON zip, city FROM addr; ANALYZE addr;
  (rows=99) (actual rows=100)       -- dependency "2 => 3": 1.000000 (zip => city)

EXPLAIN ANALYZE SELECT count(*) FROM addr GROUP BY zip, city;
  HashAggregate (rows=20000) (actual rows=2000)   -- 2000 x 100 = 200,000, clamped to rows / 10
  HashAggregate (rows=2000)  (actual rows=2000)   -- with an (ndistinct) object

-- (mcv) object: its list held 86 of the 2000 zip/city pairs; when (1234, 61)
-- was not among them the estimate stayed at rows=1
```
*Run here on PostgreSQL 17 (abridged, parallel query off). We re-ran ANALYZE five times per setting: dependencies gave 99 or 100 every time, mcv alone gave 1 in four runs, and one object with all three kinds also gave 1.*

**Animation: Estimated vs actual rows for zip = 1234 AND city = 61**
1. Per-column statistics multiply 1/2000 by 1/100 and predict 1 row; 100 rows match. The mcv object keeps only the most common pairs (86 here), and when this pair was missing it also predicted 1.
2. With a dependencies object the planner learns that zip fully determines city, treats the city condition as redundant, and predicts 99 rows, within 1% of the actual 100.

Joins use the same statistics. For a join, the selectivity is the fraction of all row pairs that satisfy the condition, so estimated join rows = outer rows x inner rows x selectivity.

In the docs' equality join example both columns are unique and have no most-common-values list. If every key is unique, each row of the smaller table matches at most one row of the larger, so at most min(N1, N2) of the N1 x N2 pairs match: a fraction of 1 / max(N1, N2). Nulls never match, so this is multiplied by the non-null fraction of each side. For non-unique columns the planner divides by the larger number of distinct values instead.

$$
\text{sel} = \frac{(1-\text{null}_1)(1-\text{null}_2)}{\max(N_1, N_2)} = \frac{1}{\max(10000, 10000)} = 0.0001, \qquad \text{rows} = 50 \times 10000 \times 0.0001 = 50
$$
*The docs' example: 50 outer rows (from unique1 < 50) joined with the 10000-row tenk2. In words: selectivity is the non-null share of both sides over the larger row count, here 1 in 10000, and the estimate is 50 x 10000 x 0.0001 = 50 rows.*

The docs add two details for joins. If both join columns have MCV lists, `eqjoinsel` matches the two lists value by value to get the selectivity exactly for that part of the population, and uses the formula above only for the rest. And the join's row estimate is computed once for the join relation, before any join method is chosen, from the full sizes of both inputs: it is 50 x 10000 x 0.0001, not 50 outer rows x 1 row per inner probe. Usually the two views agree, but rounding and other effects can make them diverge.

Errors in these estimates multiply up the tree. Leis et al. measured this in How Good Are Query Optimizers, Really? (Proceedings of the VLDB Endowment, 2015). They built the **Join Order Benchmark**: 113 multi-join queries over real data from IMDB, the Internet Movie Database. Besides PostgreSQL they tested HyPer and three commercial systems whose names the paper hides, calling them DBMS A, B and C. The main cause is the **independence assumption**: estimators multiply selectivities as if predicates were unrelated, while real columns are correlated.

**Animation: Share of join estimates off by 10x or more (Leis et al.)**
1. PostgreSQL's estimates on the Join Order Benchmark (real IMDB data): 16% are off by at least 10x with one join, 32% with two and 52% with three. Errors compound up the tree.
2. DBMS A, the best estimator in the study, does only somewhat better: 15%, 25% and 36%. The paper finds all systems tend to underestimate multi-join results.

> **warn:** The same study found that most of PostgreSQL's timeouts came from a nested-loop join without an index, chosen because a tiny row estimate made it look cheapest. When the real input was large, its rows x rows work exploded. A cost-only choice ignores how risky a plan is if the estimate is wrong.

So the practical loop is: run `EXPLAIN ANALYZE`, and compare each node's estimated `rows` with its actual rows. A node executed many times shows `loops`; its actual time and rows are averages per loop, so multiply by loops. The first node where estimate and reality diverge by orders of magnitude is usually the root cause. Fixes include running ANALYZE, extended statistics for correlated columns (CREATE STATISTICS), an index on the join key, or rewriting the query.

```
->  Index Scan using tenk2_unique2 on tenk2 t2
      (cost=0.29..7.90 rows=1 width=244)
      (actual time=0.003..0.003 rows=1.00 loops=10)
      Index Cond: (unique2 = t1.unique2)
```
*The inner side of the docs' nested loop under EXPLAIN ANALYZE: 10 loops, one row each.*

> **key:** The planner is only as good as its row estimates. It searches join orders exhaustively by dynamic programming up to a limit, then genetically; but a 100x row misestimate can turn the cheapest-looking plan into the slowest. Read EXPLAIN ANALYZE estimates against actuals first.

**Quiz:** In the snippet above, the inner Index Scan shows `actual time=0.003..0.003 rows=1.00 loops=10`. About how much total time was spent in that node?
A. 0.003 ms
B. 0.030 ms
C. 0.3 ms
D. It cannot be known from this line

*Answer:* B. 0.030 ms. Actual time and rows are averages per loop. Multiply by loops: 0.003 ms x 10 = 0.030 ms, the figure the docs give. Forgetting loops is a common way to misread where time goes in nested loops.

**Quiz:** A plan estimates `rows=1` for a nested loop's outer input, but EXPLAIN ANALYZE shows 200,000 actual rows and the query is slow. What is the best first fix?
A. Set enable_nestloop = off for the whole server
B. Raise work_mem so the nested loop fits in memory
C. Fix the estimate: run ANALYZE, add extended statistics for correlated columns, or add an index
D. Raise geqo_threshold so more join orders are searched

*Answer:* C. Fix the estimate: run ANALYZE, add extended statistics for correlated columns, or add an index. The nested loop was chosen because of the 1-row estimate; the algorithm is a symptom. Correcting statistics lets the planner cost the alternatives honestly. Disabling nested loops globally hurts the many queries where an index nested loop is best, and work_mem and GEQO do not affect this estimate.

## Lesson 11: Parallel query: Gather, partial plans and parallel joins

`SELECT count(*) FROM big` over 1,000,000 rows (8384 pages) gets a plan that runs on three processes at once. A **Gather** node near the top launches background **worker** processes, each of which runs a copy of the plan below Gather; the session's own process, the **leader**, runs a copy too by default and also reads the rows the workers send up.

Copies of an ordinary plan would each produce the full result, so the part below Gather must be a **partial plan**: one where every output row is produced by exactly one process. The docs say this usually means the scan of the driving table is **parallel-aware**. A Parallel Seq Scan hands out ranges of blocks; each process scans its range and asks for another. The optimizer README calls this partitioning parallelism; it does not try pipelined parallelism, where different processes run different operators, because its gains are often small.

**Animation: count(*) as a partial plan under Gather**
1. The plan EXPLAIN printed for count(*) on big. One Gather, one child plan, executed three times: by two launched workers and by the leader.
2. Each process runs its own copy. The parallel-aware scan gives each process different block ranges, so every row is counted by exactly one process: about 333,333 rows each in our EXPLAIN ANALYZE runs.
3. Each Partial Aggregate keeps one transition state and sends only that state through Gather: 3 rows in total, not 1,000,000.
4. Finalize Aggregate in the leader combines the three states into one count. Anything above Gather runs only in the leader.

The costs show how the planner prices this. Rows are divided by a **parallel divisor**: the number of workers plus the leader's share, which `get_parallel_divisor` in costsize.c estimates as 1 - 0.3 x workers (the leader spends time servicing workers). With 2 workers that is 2.4, so each process is expected to handle 1,000,000 / 2.4 = 416,667 rows. Only CPU cost is divided; the planner still charges all 8384 pages for the Parallel Seq Scan.

Gather then adds `parallel_setup_cost` = 1000 for launching workers and `parallel_tuple_cost` = 0.1 for each row passed up. Here only 2 estimated rows cross Gather, so the parallel plan wins: 14592.56 against 20884.01 for the serial plan.

$$
\underbrace{8384 + \tfrac{1{,}000{,}000 \times 0.01}{2.4}}_{\text{Parallel Seq Scan} \,=\, 12550.67} + \underbrace{416{,}667 \times 0.0025}_{\text{Partial Aggregate}} + \underbrace{1000 + 2 \times 0.1}_{\text{Gather}} \approx 14592.54
$$
*Reconstructing the real EXPLAIN costs for count(*) on big (Gather total 14592.54, Finalize Aggregate 14592.56) with defaults and relpages 8384; after autovacuum trimmed the 50 empty tail blocks (lesson 2), 8334 pages gave a Parallel Seq Scan cost of 12500.67. The serial Seq Scan plus Aggregate costs 20884.01.*

Aggregates with groups work the same way. Each process builds its own partial groups, and the leader re-aggregates them, which is only correct because PostgreSQL combines **transition states**, as in the avg quiz of lesson 6. The docs require every aggregate in such a plan to be parallel safe (allowed to run in a worker, as explained below) and to have a combine function, and they exclude aggregates with DISTINCT or ORDER BY, ordered-set aggregates and GROUPING SETS.

For `SELECT grp, avg(a) FROM big GROUP BY grp` (1000 groups), our run showed a Partial HashAggregate in each of 3 processes, a Sort per process, a **Gather Merge** (which merges sorted streams from the workers and so preserves order, unlike Gather), and a Finalize GroupAggregate that turned 3000 partial rows into 1000. The docs note that parallel aggregation does not pay when there are almost as many groups as rows, since the leader then redoes nearly all the work.

**Animation: Combining partial avg states from three processes**
1. One group's values happen to be split across three processes by the block ranges each one scanned.
2. Each Partial Aggregate keeps the avg state (count, sum): 1/30, 2/90 and 3/120. These states, not averages, travel through Gather.
3. Finalize Aggregate combines states by adding counts and sums: 6/240, then applies the final function once: 240 / 6 = 40. Averaging the three averages (30, 45, 40) would give 38.3, which is wrong.

Joins below Gather follow the docs' rules. The driving table is scanned in parallel; the other input usually is not:

- **Nested loop**: the inner side is a normal plan run in full by each process; with an inner index scan that is cheap, since the outer rows are what get divided.
- **Merge join**: the inner side is also run in full by each process, so an inner Sort is repeated in every process.
- **Hash join**: each process builds its own identical copy of the hash table.
- **Parallel Hash join**: the processes build one shared hash table together, each inserting part of the inner input.

We joined big to a 1,000,000-row copy of itself on id. With Parallel Hash each process inserted about 333,333 rows into one shared table; without it, each process hashed all 1,000,000 rows of big2.

```
-- SELECT count(*) FROM big JOIN big2 USING (id); EXPLAIN (ANALYZE, TIMING OFF)
Parallel Hash Join (actual rows=333333 loops=3)
  ->  Parallel Seq Scan on big   (actual rows=333333 loops=3)
  ->  Parallel Hash              (actual rows=333333 loops=3)
        Buckets: 262144  Batches: 8  Memory Usage: 7008kB
Execution Time: 84.799 ms

-- SET enable_parallel_hash = off
Hash Join (actual rows=333333 loops=3)
  ->  Hash                       (actual rows=1000000 loops=3)
        ->  Seq Scan on big2     (actual rows=1000000 loops=3)
Execution Time: 155.056 ms

-- SET max_parallel_workers_per_gather = 0 (serial)
Execution Time: 177.814 ms
```
*Run here on PostgreSQL 17, default work_mem 4 MB (abridged, single runs). rows=1000000 loops=3 means every process read and hashed all of big2.*

**Animation: Rows each process builds and probes (thousands, from EXPLAIN ANALYZE)**
1. Hash join without the parallel prefix: every process builds the whole 1,000-thousand-row table for itself, then probes its third of big. The build work is done three times over.
2. Parallel Hash: the three processes each insert about 333 thousand rows into one shared table, wait until it is complete, then probe their own third. Total build work drops from 3,000 to 1,000 thousand rows.

When does the planner stay serial? A table smaller than `min_parallel_table_scan_size` (8 MB) is not considered for a parallel sequential scan: tenk1, at 345 pages of 8 KB, is about 2.8 MB, and its count(*) plan has no Gather. `max_parallel_workers_per_gather` (default 2) caps workers per Gather, and the pools `max_worker_processes` and `max_parallel_workers` can leave a query with fewer workers than planned at run time.

Some queries cannot go parallel at all: those that write data or lock rows, cursors, and any query calling a function marked PARALLEL UNSAFE, which is the default for user-defined functions. **Parallel restricted** operations, such as `random()` or scans of temporary tables and CTEs, may run only in the leader, above Gather. And resource limits like work_mem apply per process: the docs warn that a query with 4 workers may use up to 5 times the CPU and memory of a serial one.

Graefe's Volcano work (SIGMOD 1990, summarized in the 1994 paper from lesson 1) also introduced the idea of putting all parallelism into one operator, the **exchange** operator: an iterator with the usual open, next and close that moves rows between processes, possibly repartitioning them, so that every other operator can stay single-process code. Gather follows the same pattern in a narrower form: it only collects rows from worker copies of one subplan into the leader. Modern analytic engines schedule small chunks of input across a thread pool instead (morsel-driven parallelism), which columnar-vectorized-execution covers.

> **key:** A parallel plan is a partial plan copied into several processes and stitched together by Gather or Gather Merge. Only the driving scan is split; aggregates combine transition states in the leader; and every non-parallel inner input, including a hash table without Parallel Hash, is paid once per process.

**Quiz:** Under a Gather with 2 workers, a Hash node shows `actual rows=1000000 loops=3` while its table has 1,000,000 rows. What does that mean?
A. The hash table held 3,000,000 rows because of duplicates
B. Each of the three processes built its own full copy of the hash table, so the build work was done three times
C. The join ran three batches of 1,000,000 rows
D. The estimate was off by a factor of 3

*Answer:* B. Each of the three processes built its own full copy of the hash table, so the build work was done three times. Per-node rows are averages per loop, and loops counts executions: here one per process (2 workers plus the leader). A non-parallel Hash below Gather is built separately in each process. Parallel Hash would show about 333,333 rows per loop for one shared table.

**Quiz:** Why did `SELECT count(*) FROM tenk1` get no parallel plan with default settings, while the same query on big did?
A. tenk1 (about 2.8 MB) is below min_parallel_table_scan_size (8 MB), so a parallel scan of it is not considered
B. count(*) has no combine function
C. tenk1 has indexes, and index scans can never be parallel
D. Parallel query is only used for joins

*Answer:* A. tenk1 (about 2.8 MB) is below min_parallel_table_scan_size (8 MB), so a parallel scan of it is not considered. The planner only considers a parallel sequential scan when the table data scanned is at least min_parallel_table_scan_size. count(*) does have a combine function (the big plan used Partial and Finalize Aggregate), and B-tree index scans can be parallel.

**Quiz:** max_parallel_workers_per_gather is 4 and each worker runs a hash join with work_mem = 64 MB. Roughly how much hash memory could this one join use?
A. 64 MB in total, shared by all workers
B. 4 x 64 MB, since the leader never runs the plan
C. Nothing extra; parallel queries use shared buffers instead
D. Up to about 64 MB x hash_mem_multiplier per process, for up to 5 processes (4 workers plus the leader)

*Answer:* D. Up to about 64 MB x hash_mem_multiplier per process, for up to 5 processes (4 workers plus the leader). The docs state that resource limits such as work_mem are applied individually to each worker, and the leader also runs the plan by default. Each non-parallel hash join builds its own table, up to work_mem x hash_mem_multiplier (2.0 by default) per process.

## Lesson 12: Lab: build a Volcano engine and a Selinger join planner

Two small Python programs make the course's ideas concrete; both use only the standard library and run in well under a second. `volcano.py` (about 100 lines) implements operators with `open()`, `next()` and `close()`: Scan, Filter, NestedLoopJoin, HashJoin, Sort with external runs, and HashAggregate. `planner.py` (about 90 lines) is a dynamic-programming join planner over table subsets, with a deliberately simple cost model, in the spirit of Selinger et al. (1979).

Every operator follows lesson 1's protocol: `open` prepares state and opens children, each `next` returns one row or None at end of stream, `close` releases state. Blocking operators such as HashJoin's build and Sort do their work inside `open`.

```
class Scan:
    def __init__(self, rows): self.rows = rows
    def open(self): self.i = 0
    def next(self):
        if self.i == len(self.rows): return None
        self.i += 1
        return self.rows[self.i - 1]
    def close(self): pass

class NestedLoopJoin:            # rescans the inner input for every outer row
    def __init__(self, outer, inner, ok, ik):
        self.o, self.i, self.ok, self.ik = outer, inner, ok, ik
    def open(self):
        self.o.open(); self.cur = self.o.next(); self.i.open()
    def next(self):
        while self.cur is not None:
            while (s := self.i.next()) is not None:
                Stats.checks += 1
                if self.cur[self.ok] == s[self.ik]: return {**self.cur, **s}
            self.i.close(); self.i.open()      # rescan inner
            self.cur = self.o.next()
        return None
    def close(self): self.o.close(); self.i.close()

def run(plan):
    plan.open(); out = []
    while (r := plan.next()) is not None: out.append(r)
    plan.close(); return out
```
*From volcano.py. The nested loop keeps its place between next() calls: the current outer row and the inner scan's position live in the operator's state.*

**Animation: HashJoin.next() on lesson 3's R and S**
1. open() drains the inner input R into 4 buckets by key mod 4, the same toy hash as lesson 3. In the code, s holds build (R) rows and r probe (S) rows. This is the blocking part: no row is returned until the build is done.
2. The first next() pulls S's first row, 5, and scans bucket 1 (9 and 5): two checks, one match, which is queued and returned.
3. Each later next() pulls one more probe row. Row 1 also hashes to bucket 1, finds nothing after two checks, so the while loop pulls the next row (7) without returning.
4. When the outer input returns None, next() returns None and the join is finished: 4 rows and 10 key checks in total, exactly the count from lesson 3's figure.

```
$ python3 volcano.py
nested loop rows 4 checks 24
hash join rows 4 checks 10
hash agg [('a', 40.0), ('b', 20.0), ('c', 20.0)]
sorted [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] runs 4
```
*Real output. The counts match lesson 3 (24 comparisons versus 10 checks), the aggregate matches lesson 6's averages, and the 10-row sort with 3-row runs made 4 runs merged by a heap (heapq.merge), as in lesson 7.*

The planner keeps, for every subset of tables, the cheapest plan found so far, and builds each subset from two smaller ones that share a join condition, just as lesson 9 describes. Its cost model counts one unit per row read, built, probed or produced; a nested loop pays a full rescan of its inner input per outer row, an index nested loop pays 3 units per lookup, and estimated row counts are clamped to at least 1, as PostgreSQL's `clamp_row_est` does.

The query is a star: a fact table F with 1,000,000 rows joined by foreign keys to dimensions D1 (1000 rows, filter keeps 1%), D2 (100, keeps 50%), D3 (10,000, keeps 0.1%) and D4 (50, no filter). Each dimension has a primary-key index; the join selectivity of each foreign key is 1 / (dimension size).

```
def dp(tables):
    best = {frozenset([t]): ('scan', t) for t in tables}
    for size in range(2, len(tables) + 1):
        for subset in map(frozenset, combinations(tables, size)):
            cands = []
            for k in range(1, size):
                for L in map(frozenset, combinations(sorted(subset), k)):
                    R = subset - L
                    if L not in best or R not in best or not connected(L, R):
                        continue                      # no join clause: skip
                    for alg in ('hash', 'nl', 'inl'):
                        if alg == 'inl' and not (len(R) == 1 and next(iter(R)) in INDEXED):
                            continue
                        p = ('join', alg, best[L], best[R])
                        cands.append((plan_cost(p), p))
            if cands:
                best[subset] = min(cands, key=lambda c: c[0])[1]
    return best[frozenset(tables)]

$ python3 planner.py
dp     INL(INL(HASH(D1, HASH(D3, F)), D2), D4)  est 2,013,085  true 2,013,085
greedy INL(HASH(HASH(HASH(F, D1), D2), D4), D3)  est 2,051,265  true 2,051,265
misest INL(INL(INL(NL(D3, F), D1), D2), D4)  est 2,010,049  true 20,014,065
```
*The DP core of planner.py and its real output. greedy() loops over sorted(left), so cost ties break by table name and every run prints these lines. In HASH(L, R) the right input is built; in NL and INL the left input is outer.*

With correct estimates the DP and a greedy left-deep order (from F, add the dimension that looks cheapest next) land within 2% of each other, as scanning F dominates every plan. Greedy's first step is an exact tie at 2,011,010: hashing D1 reads 1,000 rows and outputs 10,000, hashing D3 reads 10,000 and outputs 1,000. The script breaks ties by name, so greedy takes D1, carries 10,000 rows, not 1,000, and ends at 2,051,265, about 38,000 (under 2%) above the dynamic-programming plan's 2,013,085. The third line matters most. We told the planner that D3's filter keeps 0.001% of rows instead of the true 0.1%, a 100x underestimate: about 0.1 rows, clamped to 1.

With one D3 row expected, a plain nested loop that rescans F once per D3 row looks like one scan of F, and slightly cheaper than building a hash table, so the DP picks it. In reality 10 D3 rows pass, F is scanned 10 times, and the true cost is 20.0 million against 2.0 million for the plan chosen with correct statistics. This is the pattern Leis et al. found behind most of PostgreSQL's timeouts on the Join Order Benchmark (lesson 10): a nested loop chosen on a tiny estimate.

**Animation: Estimated vs true cost of the chosen plan (planner.py)**
1. With correct statistics the planner's estimate is exact, because the toy model's true and estimated cardinalities agree: 2.01 million units for the hash-and-index plan.
2. After the injected underestimate, the chosen plan looks slightly cheaper (2.010 million) but really costs 20.01 million: ten times worse than the plan it displaced. The optimizer was right about the estimate and wrong about the world.

**Predict:** In planner.py, make PROBE (the cost of one index lookup) 30 instead of 3 and rerun the misestimated case. Will the dangerous NL(D3, F) plan still be chosen?

*Answer:* Yes. The NL(D3, F) step does not use PROBE at all: it is a plain nested loop that rescans F, and with D3 estimated at 1 row it looks like a single scan of F whatever an index lookup costs. Raising PROBE only makes the later index lookups into D1, D2 and D4 look pricier. The fix for this plan is the estimate, not the cost constants, which is why lesson 10 starts debugging from estimated versus actual rows.

Extensions worth trying: add a Merge Join with a `sorted_on` property to each plan and keep one best plan per (subset, order), as lesson 9's worked table does; add a hash join batch count that doubles when the build side exceeds a memory limit, as in lesson 4; and print every pruned candidate per subset.

To compare with a real optimizer, load PostgreSQL's regression data, as we did for this course: create tenk1 with the column list in the source tree's `src/test/regress/sql/test_setup.sql`, `\copy tenk1 FROM 'tenk.data'` from `src/test/regress/data/`, copy it into tenk2, load onek from `onek.data` the same way, create the indexes listed in `create_index.sql`, and run `VACUUM ANALYZE`. Our copy reproduced the docs' 345 pages and costs such as 5.06..224.98 for `unique1 < 100`.

> **key:** An executor is a tree of objects with open, next and close; a planner is a search over subsets that keeps the cheapest way to build each one. Both are short programs. What makes real optimizers hard is the estimates fed into them, which this lab can corrupt with a single number.

**Quiz:** In volcano.py, HashJoin does its build inside open() but returns rows from next(). What would break if the build were moved into the first call to next() instead?
A. Nothing about the results; only when the build cost is paid moves, from open to the first next
B. The join would return wrong rows, because the probe side would be read first
C. The hash table would be rebuilt on every next() call
D. Python generators cannot be used for joins

*Answer:* A. Nothing about the results; only when the build cost is paid moves, from open to the first next. Either way the build happens before the first probe row is processed, so results are identical. The difference is only accounting: startup cost lands in open or in the first next. Real executors do vary here; what matters is that a hash join is blocking on its build input and pipelined on its probe input.

**Quiz:** planner.py skips pairs (L, R) with no join condition between them. With the star query, which subsets therefore never get a plan?
A. Every subset that contains F
B. Subsets of two or more dimensions without F, such as {D1, D2}, since dimensions join only through F
C. Only the full set of five tables
D. None; every subset gets a plan

*Answer:* B. Subsets of two or more dimensions without F, such as {D1, D2}, since dimensions join only through F. Every join clause connects F to one dimension, so two dimensions alone have nothing to join on and would need a Cartesian product. Selinger et al. likewise delay Cartesian products as late as possible, and the PostgreSQL README's search also prefers joins that have join clauses.

## Sources

- [PostgreSQL docs: Planner/Optimizer](https://www.postgresql.org/docs/current/planner-optimizer.html)
- [PostgreSQL docs: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL docs: Executor](https://www.postgresql.org/docs/current/executor.html)
- [PostgreSQL docs: Query planning settings (costs, GEQO, collapse limits)](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL docs: Resource consumption (work_mem, hash_mem_multiplier)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL docs: Row estimation examples](https://www.postgresql.org/docs/current/row-estimation-examples.html)
- [PostgreSQL docs: Controlling the planner with explicit JOIN clauses](https://www.postgresql.org/docs/current/explicit-joins.html)
- [PostgreSQL docs: GEQO in PostgreSQL](https://www.postgresql.org/docs/current/geqo-pg-intro.html)
- [PostgreSQL source: nodeHashjoin.c (hybrid hash join, batches)](https://github.com/postgres/postgres/blob/master/src/backend/executor/nodeHashjoin.c)
- [PostgreSQL source: nodeAgg.c (transition states, hash agg spilling)](https://github.com/postgres/postgres/blob/master/src/backend/executor/nodeAgg.c)
- [PostgreSQL source: optimizer README (dynamic programming join search)](https://github.com/postgres/postgres/blob/master/src/backend/optimizer/README)
- [Leis et al., How Good Are Query Optimizers, Really? (VLDB 2015)](https://www.vldb.org/pvldb/vol9/p204-leis.pdf)
- [PostgreSQL docs: Index-only scans and covering indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
- [PostgreSQL docs: Statistics used by the planner (extended statistics)](https://www.postgresql.org/docs/current/planner-stats.html)
- [PostgreSQL docs: Multivariate statistics examples](https://www.postgresql.org/docs/current/multivariate-statistics-examples.html)
- [PostgreSQL docs: How parallel query works](https://www.postgresql.org/docs/current/how-parallel-query-works.html)
- [PostgreSQL docs: Parallel plans](https://www.postgresql.org/docs/current/parallel-plans.html)
- [PostgreSQL source: costsize.c (index, bitmap and parallel costing)](https://github.com/postgres/postgres/blob/master/src/backend/optimizer/path/costsize.c)
- [PostgreSQL source: tuplesort.c (external sort, merge order)](https://github.com/postgres/postgres/blob/master/src/backend/utils/sort/tuplesort.c)
- [CMU 15-445 Fall 2024 notes: Sorting and aggregation algorithms](https://15445.courses.cs.cmu.edu/fall2024/notes/11-sorting.pdf)
- [CMU 15-445 Fall 2024 notes: Join algorithms](https://15445.courses.cs.cmu.edu/fall2024/notes/12-joins.pdf)
- [Selinger et al., Access Path Selection in a Relational DBMS (SIGMOD 1979)](https://courses.cs.duke.edu/compsci516/cps216/spring03/papers/selinger-etal-1979.pdf)
- [Graefe, Volcano: An Extensible and Parallel Query Evaluation System (IEEE TKDE 1994)](https://15721.courses.cs.cmu.edu/spring2016/papers/graefe-ieee1994.pdf)
- [Neumann and Kemper, Unnesting Arbitrary Queries (BTW 2015)](https://btw-2015.informatik.uni-hamburg.de/res/proceedings/Hauptband/Wiss/Neumann-Unnesting_Arbitrary_Querie.pdf)
